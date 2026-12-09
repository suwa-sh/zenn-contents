# モデルが上がったら、周りの指示をいつ外すか

元記事: [本文を読む](../../../../../articles/claude-dev-unhobbling-agent-p1_20261209.md)

## ひとことで言うと

外す候補は、退役したモデルの失敗にだけ結び付く指示です。失敗が再現しなくても、測ってから外します。

## 核心ポイント

- 指示の置き場所は三層です。判断はモデルへ返し、境界は環境に残し、時間とトークン残量はモデルに見せます。
- 強調の語を足す前に、残量の表示とは別の effort（使うトークン量）を上げます。
- 対象のモデル、防いだ失敗、外す条件を一行で残します。
- 権限、安全方針、テスト、スキーマ、完成物の検査、越えられない停止、壊れやすい操作は残します。今のモデルで測って勝った指示も残します。
- 差が繰り返しの範囲の中なら、外したことの結果にしません。

## メンタルモデル

![三層の置き場所](images/structure.png)

上の目的と手順は返す判断、中央は残す境界の一部です。下は見せる信号で、effort は枠の外です。

## 具体例

Claude のモデル Opus 5 では、検査の中身を名指ししない確かめ指示を外します。外すのは、モデルがすでに自分で行う検証と重なる指示だけです。

## 適用と判断

向く場面:

- モデル更新で、自分の指示を外すか残すか決めるときです。
- 無人の実行で、環境側の停止を残すときです。
- 安全の検査が仕事そのものであるレビューを残すときです。

確認項目:

- 元の失敗を含む課題を、外す前に足しましたか。
- 手を抜くと不合格の課題を、外す前に足しましたか。
- 外した版と残した版の課題は、同じですか。
- 外した版と残した版は、同じモデルですか。
- 範囲の外まで悪化したら、失った働きを一文で足して再試験しましたか。

## 限界・注意点

- 他社のモデルでの同じ置き場所は、公開された手順の外です。手順は Claude の経路だけを見ます。
- 小さい標本は、節約を示して精度の低下を見逃し得ます。
- モデルに要否を聞くことは、測定ではありません。
- 比較では週も揃えます。週を揃える理由は、公開された手順には書かれていません。

## 参考

- [元記事](../../../../../articles/claude-dev-unhobbling-agent-p1_20261209.md)
- [Lance Martin, Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)
- [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5)
- [harness-audit](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/harness-audit.md)
- [prompt-audit](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md)
