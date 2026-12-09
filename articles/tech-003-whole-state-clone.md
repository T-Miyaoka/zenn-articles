---
title: "C# のゲームで、状態全体の複製をやめて 1 日の計算を 10.38 秒から 4.78 秒にした話"
emoji: "🎮"
type: "tech"
topics: ["csharp", "dotnet", "performance"]
published: false
---

> この記事は [Happa 技術ブログ](https://www.happa.bz/article.php?story=tech-003-whole-state-clone_ja) に掲載した記事を、手順とコードを中心に再構成したものです。

## 前提

- C# / .NET 10。個人開発の経済シミュレーションゲームで、ゲーム内の 1 日が終わるたびに国・地域・設備・家計の経済をまとめて計算する
- 目標は、最低動作環境の PC（Core i5-8250U、メモリ 8GB）で 1 日あたり 6 秒以内。毎晩その PC で 90 日分を計算して確かめている
- 新しい機能が、失敗したら戻せるように「ゲームの状態全体」を複製してから試す作りになっていて、90 日の平均が 5.32 秒/日から 11.14 秒/日に倍増した

| 版 | 平均（秒/日） | 最大 | 6 秒超の日 | 状態全体の複製（回/日） |
|---|---|---|---|---|
| 対策前 | 10.38 | 17.8 | 69 日 | 11.1 |
| 対策 1 | 6.78 | 9.0 | 67 日 | 11.5 |
| 対策 1＋2 | 6.36 | 8.9 | 53 日 | 10.7 |
| 対策 1＋2＋3 | 4.78 | 5.9 | 0 日 | 0.5 |

同じ開始状態から 90 日を計算した、日中の計測です（2026-12-05）。経済の結果のハッシュは、全日で対策前と一致しています。

## 手順 0：遅くなった日と、そうでない日に分ける

計測は、1 日ごとに処理の段階別の時間と回数を記録しています。時間が倍になったら、その記録を「新しく出てきた段階がある日」と「無い日」に分けます。条件つきの経路の費用と、毎日かかる費用が一度に分かります。

- 計画のある日（90 日中 40 日）：生産と給与の段が 10.5 秒（無い日は 0.55 秒）。署名（状態全体のハッシュ）3 回で 5.3 秒、JSON での取り出しと復元 2.1 秒、複製と公開 1.1 秒
- 毎日：引当の試し（材料を確保できるかの確認）のたびに状態全体を複製していて 約 1.5 秒。引当そのものは 0.2 秒
- 状態全体の複製は、前夜の 1 日 0.1 回から 11.4 回に増えていた

## 手順 1：作ってすぐ公開する候補には署名を付けない

候補は同じ呼び出しの中で作り、直後に公開していました。間に誰も触らないので、公開前の署名の照合は必ず通ります。一括処理の中では署名を付けず、公開の時も JSON の往復ではなく写しだけを作ります。

→ 10.38 → 6.78 秒/日（複製の回数はまだ減らない）

## 手順 2：失敗が起きる段だけを、写しで先に試す

「試して、失敗したら戻す」を軽くする時、最初に考えたのは、書き換わる範囲だけを記録して取り消す方法でした。しかし失敗が分かる時点では、資金の同期などが既に済んでいて、戻す範囲が広くなります。

そこで、失敗がどの段で起きるかを調べました。計画の失敗（予約できない）は、準備（予約）の段でしか起きません。

- その段だけを写しの上で先に試す（下見）
- 通らない計画は、ふだんの状態の上で、元の順番・元の理由で取り下げる
- 通った計画だけを、作業用の状態の上で 1 回だけ本番として実行する

下見の費用は 1 日平均 126 ms でした。

→ 6.78 → 6.36 秒/日

## 手順 3：「一覧ごと差し替える」処理は、参照を覚えて戻す

毎日の引当の試しが書き換えるものを洗い出すと、次のものだけでした。

- ロットの引当の一覧
- 買い手の口座の予約の一覧
- 当日の控えの「残りのロット」「予定の現金」「予算の残り」

一覧はどれも、要素を書き換えるのではなく「一覧ごと差し替える」書き方でした。試す前に参照を覚えておき、試した後に差し戻せば元に戻ります。

```csharp
// 実際のコードから、計測の区間と切り分け用の分岐を省いたもの
var savedOpening = document.DailyProductionOpening;          // 当日の控え
var lots = document.Provinces.SelectMany(p => p.Facilities).SelectMany(f => f.GoodsLots).ToArray();
var savedAllocations = new RevisionList<FacilityGoodsAllocationInfo>[lots.Length];
for (int i = 0; i < lots.Length; i++) savedAllocations[i] = lots[i].Allocations;
var accounts = document.CurrencyMoneyAccounts.ToArray();
var savedReservations = new RevisionList<CurrencyCashReservationInfo>[accounts.Length];
for (int i = 0; i < accounts.Length; i++) savedReservations[i] = accounts[i].Reservations;
int conversions = document.CurrencyConversions.Count;
bool intact = true;
try
{
    // 試しが書き換える表（残量・予定の現金・予算の残り）だけを写した控えに差し替える
    document.DailyProductionOpening = TrialOpening(savedOpening);
    return ReserveMixOnCandidate(document, context, outputs, domesticUnitPrices);   // 文書の上で試す
}
finally
{
    for (int i = 0; i < lots.Length; i++)
        if (!ReferenceEquals(lots[i].Allocations, savedAllocations[i])) lots[i].Allocations = savedAllocations[i];
    for (int i = 0; i < accounts.Length; i++)
        if (!ReferenceEquals(accounts[i].Reservations, savedReservations[i])) accounts[i].Reservations = savedReservations[i];
    document.DailyProductionOpening = savedOpening;
    intact = document.CurrencyConversions.Count == conversions && document.CurrencyMoneyAccounts.Count == accounts.Length &&
        document.Provinces.Sum(p => p.Facilities.Sum(f => f.GoodsLots.Count)) == lots.Length;
    // 取引記録・口座・ロットの数が変わっていたら戻し切れていない。黙って続けない
    if (!intact) throw new InvalidOperationException("SupplyContinuityTrialLeftChanges");
}
```

- 最後の件数の確認は保険。試しの処理が想定外のものを書き換えるようになったら、結果を静かに壊す代わりに例外で止まる
- 試験では、試しの前後で一覧の参照が同じこと（`Assert.Same`）と、状態全体を書き出した JSON が一致することを確かめている

→ 6.36 → 4.78 秒/日、最大 5.9 秒、6 秒超 0 日。複製は 1 日 0.5 回

## 手順 4：結果が変わっていないことを確かめる

- 90 日・31 日の計算で、毎日の経済の結果のハッシュが対策前と全日一致
- 31 日の計算で、監査 6 件がすべて成功し、保存と読み込みの往復も成功
- 対象の試験 222 件のうち 221 件が合格（残る 1 件は対策前の版でも落ちる既存の失敗）

## 手順 5：再発を防ぐ

- 回帰試験で、状態全体の複製の回数を数える（計画が 1 件通らない準備で 2 回、引当の試しでは 0 回）
- 夜間の計測で、複製が 1 日 1 回を超えるか、署名が 1 回でもあれば、報告の先頭に警告を出す

## 採らなかった案

- 試す順番を変えて複製を減らす：拒否の理由が監査の記録に残るので、結果が変わる
- 計画の頻度を下げる：仕様の変更になる
- 署名だけを外す：公開の照合の仕組みそのものを外すことになる

## 残っている注意点

下見は写しの上、本番は作業用の状態の上で行います。引当の判断に「保存されない値」を使う変更が入ると、下見で通った計画が本番で通らず、1 日の計算が失敗するおそれがあります。切り分け用に、下見と複製の方式を環境変数で以前の動きに戻せるようにしてあります。

## まとめ

- 時間が倍になったら、新しく出た段階の「ある日・無い日」に分けて読む
- 「失敗したら戻す」を軽くする時は、戻す範囲を狭める前に、失敗がどの段でしか起きないかを調べる
- 一覧を「複製して差し替える」書き方の処理は、差し替え前の参照を覚えるだけで元に戻せる
- 速さの指標（複製と署名の回数）を、試験と夜間の計測の両方で数え続ける

---

筆者は個人開発のゲーム「[Ashwind Chronicle](https://www.happa.bz/)」を C# で作っています。
