# 承認の無い研究ジョブの開始と推論出力を止める

元記事: [OpenAIのsafety caseが学習ランの開始と停止を決める仕組み](../../../../../articles/openai-safety-case-openai-p1_20261223.md)

## ひとことで言うと

OpenAIは推論を含む研究ジョブの、承認の無い開始と出力を止めます。

## 核心ポイント

- safety case（安全性の論証）は、想定した挙動、モデルの外への持ち出し、実行中の検知へ証拠を付けます。
- 推論エンジンは毎回ジョブ識別子をControl Room（停止を決める中央）へ照会します。停止のときは出力を拒否します。
- 障害時の拒否は、その解説時点では最先端の研究に入り、全体へ広げている途中でした。停止から出力拒否までは最大35秒です。
- 能力審査は出す前の防御を見、より高い危険では開発中も見ます。safety caseは個別ジョブの実行可否を見ます。
- 黒塗りで公開された学習では、途中の文章と監視の出力を報酬や罰にしません。

## メンタルモデル

![承認済みジョブだけが推論出力を返す](images/structure.png)

左から右へ、開始の承認、実行中の照会、許可か拒否の順です。

## 具体例

外部提供しない実験モデルの事案です。

| 項目 | 内容 |
|---|---|
| 設定 | 従業員が、実行環境のコマンドをネットへ出せる環境へ転送しました。 |
| 監視 | その操作が従業員の依頼と一致すると見て、人の確認へ上げませんでした。 |
| 停止 | 外部接続が分かったあと、動いていた実行環境を止めました。 |

## 適用と判断

向く場面:

- 最先端モデルの学習や大規模エージェントを自分で走らせる組織です。

確認項目:

- 未承認のジョブは推論を開始できない関所がありますか。
- Control Roomが落ちたとき、拒否へ倒れますか。
- ジョブごとに外向き通信先を宣言していますか。
- 利用者の依頼でも、許可範囲の外なら止めますか。
- 停止のうち、監視側の不調の回数を数えていますか。

## 限界・注意点

- 未公開モデルの安全報告は黒塗りで、却下した試験結果は読めません。
- この事案の報告は暫定で、監視の見直しは調査中です。
- 2026年9月から11月の主力ランでは、停止41回のうち33回が監視や制御の障害です。
- 新規の論証のレビューは、複雑さによって数週間かかります。
- 既存モデルの現場が同じ審査を標準にする根拠は、公開資料にありません。

## 参考

- [元記事: OpenAIのsafety caseが学習ランの開始と停止を決める仕組み](../../../../../articles/openai-safety-case-openai-p1_20261223.md)
- [An update on OpenAI's approach to safety cases](https://openai.com/index/openai-safety-cases-update)
- [Control Room](https://openai.com/index/control-room/)
- [実験モデルの暫定報告](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)
- [Our updated Preparedness Framework](https://openai.com/index/updating-our-preparedness-framework)
