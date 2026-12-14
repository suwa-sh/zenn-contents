# Claude Code 2.1.346のOpenTelemetry変更と設定・エラー集計の判断基準

元記事: [本文を読む](../../../../../articles/claude-code-2-1-346-coding-p3_20261214.md)

## ひとことで言うと

Claude Code 2.1.346のトレース変更では、新フラグはオフのまま失敗1件を実測後にエラー集計を調整します。

## 核心ポイント

- `OTEL_LOG_SYSTEM_PROMPTS` で、利用者が渡したシステムプロンプトをトレースへ載せられます。既定はオフです。
- 失敗ターンが `ERROR` になり、spanへ `error.type` やリクエスト設定、ツール名が追加されました。
- 失敗ステータスの変更は新フラグと無関係に効きます。フラグを使わない環境でもエラー集計の確認が要ります。
- API本文やユーザー入力の既存記録変数がオンなら、新フラグがオフでも本文は出力されます。

## メンタルモデル

![Claude Code 2.1.346のトレース出力と運用確認点](images/structure.png)

左の実行元から中央の3経路を通り、右の監視環境へ届く流れです。青枠は既定オフの経路、赤は設定なしで効く経路を示します。

## 具体例

| 方針 | プロンプト記録 | エラー集計の扱い |
|---|---|---|
| A（推奨） | 未設定を維持します。 | span名別に失敗1件を実測後に調整します。 |
| B | 保存方針を決めて有効化します。 | Aと同じく先に実測します。 |
| C（非推奨） | フラグとは独立です。 | 対象span名不明のまま閾値を緩めます。 |

## 適用と判断

向く場面:
- 自前のOpenTelemetry収集先へトレースを送るときです。
- spanのステータスでエラー率アラートを組むときです。
- システムプロンプトに顧客指示や秘密情報が入るときです。

確認項目:
- フラグ有効化前に、保存先と保持期間、閲覧者を決めましたか。
- API本文やユーザー入力の既存記録変数がオフか確かめましたか。
- エラー集計をspan名ごとに分けて見られるようにしましたか。
- フラグを試すとき、短い目印を足した指示で出力を確認しましたか。

## 限界・注意点

- 2026年12月14日時点の公式ドキュメントに新フラグ名や追加属性の記載がありません。
- 失敗ターンで `ERROR` が付くspan名は明記されず、既存の集計前提と食い違う可能性があります。
- span上の `error.type` の値一覧は公式ドキュメントに未掲載のため、自環境で確認が必要です。
- リポジトリ内の設定ファイルでの有効化や、長文プロンプトの切り詰め挙動は未確認です。

## 参考

- [元記事: Claude Code 2.1.346のOpenTelemetry変更と設定・エラー集計の判断基準](../../../../../articles/claude-code-2-1-346-coding-p3_20261214.md)
- [Claude Code v2.1.346 Release Notes](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)
- [Claude Code Docs: Monitoring](https://code.claude.com/docs/en/monitoring-usage.md)
- [Claude Code Docs: Environment variables](https://code.claude.com/docs/en/env-vars.md)
- [OpenTelemetry Semantic Conventions: GenAI Spans](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-spans.md)
