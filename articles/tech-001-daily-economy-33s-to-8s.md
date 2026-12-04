---
title: "C# の経済シミュレーションで、1 日分の計算を 33 秒から 8 秒にした話"
emoji: "🎮"
type: "tech"
topics: ["csharp", "dotnet", "performance"]
published: false
---

> この記事は [Happa 技術ブログ](https://www.happa.bz/article.php?story=tech-001-daily-economy-33s-to-8s_ja) に掲載した記事を、手順とコードを中心に再構成したものです。

個人で開発している戦略シミュレーションゲーム『Ashwind Chronicle』（C# / .NET / WinForms）では、地域ごとの市場・雇用・価格・輸送を、ゲーム内の 0 時に 1 日分まとめて計算します。この日次処理が、ゲームを進めるほど遅くなっていました。新しく始めて 31 日目には、1 日分の計算に 33 秒かかっていました。

この記事では、効いた対策を 4 つ、実際のコードと計測値で紹介します。どれも「細かな最適化」ではなく、「同じことを何度もしていないか」を探して消したものです。

![](https://www.happa.bz/images/articles/tech-001-daily-economy-33s-to-8s_ja_1.png)

_図：対策ごとの改善前・改善後（2026 年 10 月の開発用 PC での計測。実行ごとに 2〜3 割ぶれます）。_

## 1. 1 件ごとに文書を丸ごと複製しない

軍の食糧を手配する一括処理は、候補を試すたびにゲームの文書（数百 MB の JSON に相当するオブジェクト）を丸ごと複製していました。さらに、受け取りの状態や枠の割り当てが前回と変わっていなくても、到着・消費の計画を毎回計算し直していました。

対策は 2 つです。

- 候補は一括処理の始めに 1 回だけ複製し、その写しの上で全件を処理する。
- 「入力が前回と同じなら計算し直さない」という記憶（メモ）を持つ。

記憶の考え方を簡略化すると、次のようになります（実際のコードは対象ごとに鍵を決めています）。

```csharp
// 簡略化した例: 入力の状態を表す鍵が前回と同じなら、計画を作り直さない
private readonly Dictionary<string, string> lastReceiptState = new();

bool ReceiptStateChanged(string requestId, string stateKey)
{
    if (lastReceiptState.TryGetValue(requestId, out var previous) && previous == stateKey)
        return false;               // 前回と同じ入力: 計画をそのまま使う
    lastReceiptState[requestId] = stateKey;
    return true;                    // 入力が変わった: 計画を作り直す
}
```

これで 31 日目の計算は 33.2 秒から 7.9 秒に、家計の購入の段階は 23.7 秒から 3.6 秒になりました。

## 2. 署名は JSON の DOM を作らずにストリームで求める

計算は別プロセスで裏で進め、結果を受け入れてよいかを入力の SHA-256 で確かめています。この署名を JsonDocument（DOM）にしてから求めていたため、31 日分の文書で約 3 秒・2GB を確保していました。

直列化の出力をそのまま SHA-256 に流し込む形にしました。除外したい項目は、型情報の Modifier で直列化の契約から外します。

```csharp
using var hash = SHA256.Create();
using (var stream = new CryptoStream(Stream.Null, hash, CryptoStreamMode.Write))
{
    JsonSerializer.Serialize(stream, mapped, SignatureOptions);
    stream.FlushFinalBlock();
}
return Convert.ToHexString(hash.Hash!);

// SignatureOptions: 署名に含めない項目を契約から外す
TypeInfoResolver = new DefaultJsonTypeInfoResolver
{
    Modifiers =
    {
        typeInfo =>
        {
            if (typeInfo.Kind != JsonTypeInfoKind.Object) return;
            for (int i = typeInfo.Properties.Count - 1; i >= 0; i--)
                if (excluded.Contains((typeInfo.Type, typeInfo.Properties[i].Name)))
                    typeInfo.Properties.RemoveAt(i);
        }
    }
}
```

辞書は鍵の順に書く変換器を足して、挿入順の違いで署名が変わらないようにしています。約 3 秒・2GB が、約 0.5 秒・5MB になりました。

## 3. 毎日 2 日分計算していたのを、差分の適用で直す

受け入れ判定の署名が文書全体だったため、毎時の処理（建設の進み・移動・戦闘）で必ず不一致になっていました。24 時間分の結果を捨てて、毎日 48 時間分を計算し直していたのです。0 時の待ちは 1 日 70〜90 秒ありました。

- 日次計算に関係のない項目（移動命令・部隊配置・建設の進み具合など）を署名から外す。
- 結果は丸ごと差し替えず、「計算開始時の基準」「計算結果」「現在」の 3 つを比べて差分だけを適用する。同じ要素を両方が変えた時だけ、結果を捨てて計算し直す。

```csharp
internal static List<T> Merge<T>(IReadOnlyList<T> current, IReadOnlyList<T> baseline, IReadOnlyList<T> result, string collection)
{
    var currentKeys = current.Select(Key).ToList();
    var baselineKeys = baseline.Select(Key).ToList();
    if (currentKeys.SequenceEqual(baselineKeys)) return CloneAll(result);   // 裏計算の間に変化なし
    var resultKeys = result.Select(Key).ToList();
    if (currentKeys.SequenceEqual(resultKeys)) return CloneAll(result);    // 同じ結果の再適用

    var merged = current.Select((item, i) => (Key: currentKeys[i], Item: item)).ToList();
    var resultCounts = CountKeys(resultKeys);
    foreach (string key in baselineKeys)                    // 裏計算が消した・変えた要素を外す
    {
        if (TakeOne(resultCounts, key)) continue;
        int index = merged.FindIndex(e => e.Key == key);
        if (index < 0) throw new MergeConflictException(collection);  // 両方が変えた → 計算し直す
        merged.RemoveAt(index);
    }
    var baselineCounts = CountKeys(baselineKeys);
    for (int i = 0; i < result.Count; i++)                  // 裏計算が足した・変えた要素を入れる
        if (!TakeOne(baselineCounts, resultKeys[i]))
            merged.Insert(Math.Min(i, merged.Count), (resultKeys[i], Clone(result[i])));
    return merged.Select(e => e.Item).ToList();
}
```

要素の同一性は、要素を直列化した JSON を鍵にして判定しています。建設の完了を 0 時にまとめる変更とあわせて、計算のやり直しは 0 回になり、1 回の最大の待ちは 49 秒から 22 秒になりました。

## 4. 大きな文書の受け渡しを区分ごとに並列化する

文書も結果も 160〜190MB あり、プロセス間の受け渡しだけで数秒かかっていました。型のプロパティごとに「その 1 プロパティだけを持つ同じ型の殻」を作り、並列に直列化しています。各区分は通常の契約（変換器・無視属性）のまま書けるので、全区分を合わせた内容は 1 本の JSON と同じになります。

```csharp
var sections = new JsonSection[properties.Length];
Parallel.For(0, properties.Length, index =>
{
    var property = properties[index];
    object shell = typeInfo.CreateObject();          // 同じ型の空の殻
    property.Set!(shell, property.Get!(value));      // 1 プロパティだけ写す
    sections[index] = new JsonSection(property.Name,
        ImmutableCollectionsMarshal.AsImmutableArray(JsonSerializer.SerializeToUtf8Bytes(shell, typeInfo)));
});
```

文書は 211 区分になりました。文書の送信は 1.9〜3.5 秒から 0.4〜0.9 秒に、計算用プロセス側の結果の直列化は 1.1〜1.9 秒から 0.24〜0.5 秒になりました。なお、起動直後のまだ一度も使っていない JsonSerializerOptions では GetTypeInfo が NotSupportedException を投げるため、先に `options.MakeReadOnly(populateMissingResolver: true)` で確定させています。

## 正しさの確かめ方

速くなっても結果が変わっては意味がありません。新しいゲームを 31 日進める計測用の仕組みで、毎日の経済結果のハッシュが変更前と全部一致すること、台帳の監査、保存と読込の往復を、対策ごとに確かめています。区分ごとの直列化は、往復のテストで 1 本の JSON と一致することも確かめています。

## まとめ

- まず「同じことを何度もしていないか」（複製・再計算・二重計算）を探す。
- DOM を作らずにストリームで済む処理は、ストリームで済ませる。
- 丸ごと差し替えではなく差分を適用すると、裏の計算と表の変更を両立できる。
- 速さと同時に、結果が変わらないことを毎回機械的に確かめる。

ゲームの開発の様子は [開発者ブログ](https://www.happa.bz/) でほぼ毎日書いています。

---

筆者は個人開発のゲーム「[Ashwind Chronicle](https://www.happa.bz/)」を C# で作っています。
