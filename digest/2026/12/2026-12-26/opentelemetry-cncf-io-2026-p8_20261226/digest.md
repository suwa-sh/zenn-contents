# 成功で終わる差し戻しをOpenTelemetryの子スパンに残す

元記事: [成功で終わる差し戻しをOpenTelemetryの子スパンに残す](../../../../../articles/opentelemetry-cncf-io-2026-p8_20261226.md)

## ひとことで言うと

この記事は、差し戻しをエラーにせず新しい子スパンへ残します。

## 核心ポイント

- サンプルでは、1回の実行は、ワークフローを親、段階の試行を子、ツールを孫にした1本のトレースです。
- レビューが差し戻すと、1回目の記録は再開せず、同じ段階の2回目を新しい子として始めます。
- 差し戻しはエラーにしません。ツールが例外を投げたときだけ、その実行がERRORになります。
- トークンの使用量と、差し戻しの回数は、別々に見ます。
- 別プロセスのレビューを同じトレースに残すには、送り側が親を載せ、受け側がそれを親に使います。

## メンタルモデル

![差し戻しは新しい子スパンに残す](images/structure.png)

図の左の枠は差し戻し前、右の枠は差し戻し後です。レビュー1回目から実装2回目への矢印が差し戻しです。

## 具体例

差し戻しがある実行では、実装の1回目と2回目が同じ親の下に並びます。

## 適用と判断

向く場面:

- 計画、実装、レビューを繰り返す実行を追うときです。
- 成功したジョブのやり直し回数を見たいときです。

確認項目:

- 差し戻しをERRORにしていませんか。
- 2回目の実装を新しい子スパンにしていますか。
- トークン集計と差し戻し回数を分けていますか。
- ERRORだけ残す設定で、差し戻し付きの記録まで捨てていませんか。
- 実行の記録を外へ送れたことと、ワークフロー自体が成功したことを分けていますか。

## 限界・注意点

- 示された実装は、決まった待ち時間と決まった結果を返すデモです。モデル呼び出しはありません。
- 差し戻しの回数が上限を超えると、実行は止まります。人への通知ではありません。
- 完了したジョブのうち差し戻しがあった割合は、示された実装では数えていません。

## 参考

- [元記事: 成功で終わる差し戻しをOpenTelemetryの子スパンに残す](../../../../../articles/opentelemetry-cncf-io-2026-p8_20261226.md)
- [CNCF Blog: How to trace multi-stage AI agent workflows with OpenTelemetry](https://www.cncf.io/blog/2026/12/11/how-to-trace-multi-stage-ai-agent-workflows-with-opentelemetry/)
- [サンプル examples/otel-agent-workflows](https://github.com/atlassian-labs/agentic-development-starter-kit/tree/main/examples/otel-agent-workflows)
- [ADR-011](https://github.com/atlassian-labs/agentic-development-starter-kit/blob/main/docs/adr/ADR-011-opentelemetry-workflow-tracing.md)
