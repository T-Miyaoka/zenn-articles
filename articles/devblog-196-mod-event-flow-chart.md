---
title: "DEVELOPMENT SNAPSHOT #196 — Modのイベントを流れ図に：線を引いてつなぎ、完了を待たせる"
emoji: "🎮"
type: "idea"
topics: ["gamedev", "csharp"]
published: false
---

Mod編集画面で、シナリオイベントを左から右へ並べた流れ図を実装しました。選択の結果と、イベントが始まるための条件は、似ていても意味が異なります。

## 線の起点で意味を分ける

選択肢の●から引く実線は、選択後に次のイベントを起こします。日数を指定すれば、例えば30日後に続きます。◆から引く点線は、別のイベントの完了を待つ条件です。本体の物語が決める分岐は破線で示し、直接編集できないようにしました。

空白に線を引くと新規イベントを作成して接続します。配置は自動で、戻り線はイベントの下を通ります。こうして図で編集しても従来のイベントデータをそのまま使えます。

![DEVELOPMENT SNAPSHOT #196 — Modのイベントを流れ図に：線を引いてつなぎ、完了を待たせる](https://www.happa.bz/images/articles/devblog-196-mod-event-flow-chart_ja_1.jpg)

開発者ブログの記事: [DEVELOPMENT SNAPSHOT #196 — Modのイベントを流れ図に：線を引いてつなぎ、完了を待たせる](https://www.happa.bz/article.php?story=devblog-196-mod-event-flow-chart_ja)
