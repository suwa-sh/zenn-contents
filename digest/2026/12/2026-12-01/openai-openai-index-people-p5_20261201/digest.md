# OpenAIが公開した、人が制御を残す共通安全基準の起点

元記事: [OpenAIが公開した、人が制御を残す共通安全基準の起点](../../../../../articles/openai-openai-index-people-p5_20261201.md)

## ひとことで言うと

OpenAIの11月30日投稿は共通安全基準の提案です。数値や停止手順は別文書のため、自社の運用と分けて使います。

## 核心ポイント

- 本文は2原則、基準の設計条件、能力指標の候補、最初の能力基準を越える際の思考過程の監視方針だけです。署名や罰則、合格点は含まれません。
- 2原則は、人に対する相対能力の見直せる上限と、能力の基準を越える前の安全策実証です。慎重な側が競争で不利になるのを防ぎます。
- 能力指標の候補は予測の難しさを測る指標（perplexity）です。具体値は11月22日の別投稿にある社内評価の自己申告です。
- 本文が例に挙げる11日間の学習停止は自社判断です。強化学習と社内でのモデル実行はその後再開しています。

## メンタルモデル

![11月30日の共通提案と別文書の境界](images/structure.png)

左が11月30日の提案、右が別文書の数値・自社運用・他社や政府との別合意です。左下の「物差しと重視点」は能力指標と監視方針で、矢印が切り離された領域を示します。

## 具体例

AI学習の停止ルールを社内で作るときは、共通提案と自社の上乗せを2枚の表に分けます。

| 表の役割 | 載せる内容 |
|---|---|
| 共通提案の表 | 2原則、基準の設計条件、能力指標の候補 |
| 自社の上乗せ表 | 学習の停止条件、拒否権の役職、出力を止める停止機構 |

## 適用と判断

向く場面:

- AI開発の安全基準を社内で設計するときに使います。
- OpenAIの安全提案を経営や監査へ説明するときに使います。
- 業界標準と自社の停止権限を切り分けたいときに向きます。

確認項目:

- 業界共通の原則と自社の停止手順を別表で分けましたか。
- 学習や配備を止める条件と責任者を自社で決めましたか。
- モデルの思考過程を監視する合格点を自社基準で補いましたか。

## 限界・注意点

- 本文は提案と推奨にとどまります。引用するだけでは学習を止める根拠や手順になりません。
- perplexityは社外再現が未確認です。ラボ横断比較が難しく、事前学習外の進歩も測れません。
- モデルの思考過程を監視する測り方と合格点はありません。能力向上や強化学習で監視は難しくなる傾向があります。
- 他社の非公開採択の有無、社内評価値の他社換算精度、政府や他社との別合意の法令化は未解決です。

## 参考

- [OpenAIが公開した、人が制御を残す共通安全基準の起点](../../../../../articles/openai-openai-index-people-p5_20261201.md)（元記事）
- [People must remain in control of the future](https://openai.com/index/people-must-remain-in-control-of-the-future)（OpenAI, 2026-11-30）
- [Perplexity and Intelligence](https://openai.com/index/perplexity-and-intelligence/)（Jakub Pachocki, 2026-11-22）
- [Managing frontier AI risk: From training to deployment](https://openai.com/index/managing-frontier-ai-risk/)（OpenAI, 2026-11-18）
- [White House Accord on Super Intelligence](https://www.presidency.ucsb.edu/documents/white-house-accord-super-intelligence)（2026-09-29）
