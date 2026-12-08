# GitHub Copilot Fusionの公開費用比を完了件数で読む

元記事: [本文を読む](../../../../../articles/github-copilot-fusion-github-p4_20261208.md)

## ひとことで言うと

Fusion Maxの課題あたりは、IndexでClaude Code上のOpus 5.5 (max)の約3分の1です。

## 核心ポイント

- 利用者が努力レベル（このターンの手数）のMaxを選んだ構成が、Fusion Maxです。モデルと推論の強さはFusionが選びます。
- ほとんどのターンは1つのモデルです。複数を呼ぶときも、会話の本文は1つのモデルが持ちます。
- 請求は、使った各モデルの標準料金です。Fusionの追加料金はありません。
- (max)は、Copilotの努力レベルMaxとは別の指定です。
- 自社の見積もりに残す単位は、完了条件を満たした件数あたりの総費用です。分子には、失敗と再試行の費用を入れます。

## メンタルモデル

![費用の単位](images/structure.png)

左が呼び出し単価、中央のリストAPI費用は公開の課題あたりの額、右が完了件数あたりの総費用です。左の矢印は評価の平均、右の矢印は単位だけを右へ移します。

## 具体例

| 比較 | 課題あたり |
|---|---|
| Fusion Max 対 Claude Code上の Opus 5.5 (max) | $4.13 対 $12.61 |
| Fusion Max 対 Gemini 4 Neon (xhigh) | $4.13 対 $6.86 |
| Index v2.0 の Fusion Max 対 Claude Code上の Opus 5.5 (max) | $5.59 対 $11.42 |

## 適用と判断

向く場面:
- 公開の約3分の1は、自社の削減率には使いません。
- 代表チケットの完了単価を残すときです。

確認項目:
- 2026-12-31の前と後で、30%引きを分けましたか。
- その努力レベルは契約で選べますか。
- 検証できるターミナル作業、複数ターンの会話、リポジトリの質問に分けましたか。

## 限界・注意点

- 費用対品質の最適は、課題の種類で変わります。長い検証可能なターミナル作業では複数モデル、複数ターンの会話では単一モデルが、測った範囲の最適でした。
- Terminal-Bench 4.1では、品質が下でも評価の総費用がより小さい行があります。
- Copilot Proでは、HighとMaxを選べません。
- 自社の完了単価は、まだ測っていません。
- 失敗、時間切れ、安全拒否の費用は、Indexの平均に残ります。

## 参考

- [元記事](../../../../../articles/github-copilot-fusion-github-p4_20261208.md)
- [GitHub Blog, Copilot Fusion（2026-12-07）](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)
- [GitHub Docs, About GitHub Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion)
- [Artificial Analysis, Coding Agent Index Methodology](https://artificialanalysis.ai/methodology/coding-agents-benchmarking)
- [GitHub Changelog, Route and orchestrate models（2026-10-28）](https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/)
