---
title: "DEVELOPMENT SNAPSHOT #198 — Modで自然災害を作り変える：頻度・季節から被害・画像まで"
emoji: "🎮"
type: "idea"
topics: ["gamedev", "csharp"]
published: false
---

「秋に世界のどこかで平均1回、港やドックを襲う嵐」を作りたいとき、各地域に同じ発生確率を設定すると、地図を細かく分けるほど嵐が増えてしまいます。Ashwind Chronicle のMod編集では、頻度を数える範囲を選べるようにしました。

## 世界全体での頻度を保つ

「世界全体」を選ぶと、まず世界での1日あたりの見込み回数を決めます。次に海岸や地形などによる起こりやすさの比で各リージョンに配分します。地域数が変わっても世界での発生頻度は変わりません。「リージョン」を選ぶと、地域ごとに頻度を指定できます。

## 嵐を秋だけに絞る

「通常イベント」で嵐を選び、頻度を「年に1回程度」、時期を秋だけにします。これは秋に平均1回という意味で、毎年必ず1回起こる保証はありません。画像のテスト用Modでは、対象設備を港とドック、規模を7/10、期間を15〜30日に設定しました。被害の内容と画像も変更できます。未編集の項目には本体の設定が残ります。

![DEVELOPMENT SNAPSHOT #198 — Modで自然災害を作り変える：頻度・季節から被害・画像まで](https://www.happa.bz/images/articles/devblog-198-mod-natural-disasters_ja_1.jpg)

開発者ブログの記事: [DEVELOPMENT SNAPSHOT #198 — Modで自然災害を作り変える：頻度・季節から被害・画像まで](https://www.happa.bz/article.php?story=devblog-198-mod-natural-disasters_ja)
