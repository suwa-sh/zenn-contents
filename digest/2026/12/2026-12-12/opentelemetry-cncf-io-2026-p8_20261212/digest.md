# 成功した作業の差戻しは新しい段階スパンに残す

元記事: [成功したエージェント作業に残る二重実行をOpenTelemetryで追う](../../../../../articles/opentelemetry-cncf-io-2026-p8_20261212.md)

## ひとことで言うと

CNCFのサンプルは、成功した作業の差戻しを新しい段階スパンに残します。

## 核心ポイント

- 1回の実行の親はワークフロー、子は段階の試行です。
- 差戻しは、同じ親の下の新しい段階スパンに残ります。
- 上限を超えない差戻しの実行は、成功のままです。上限を超えると、成功にせず止まります。
- やり直しとして数えるのは、レビューが差戻しを返したときだけです。
- トークンの使用量カウンタには、差戻しや試行の属性がありません。

## メンタルモデル

![成功した1本のトレース](images/structure.png)

親は上、子は下に左から時間順です。矢印はすべて親から子へ向きます。

## 具体例

差戻しが1回ある実行では、実装の段階スパンが2本並びます。

## 適用と判断

向く場面:

- 1つのプログラムの中で、複数の段階を1本のトレースで追うときに向きます。
- 成功した作業の差戻し頻度を見るときに向きます。

確認項目:

- 親をワークフロー1回の実行にしましたか。
- 差戻しの段階を、エラー以外の状態のままにしましたか。
- トークンと差戻しを、別の信号にしましたか。
- 完了した実行の差戻しの有無を、終了時に1回だけ記録しましたか。

## 限界・注意点

- トークンの計測と、差戻しの有無の集計は、このサンプルの外で足します。
- このサンプルの記録の名前は、生成AIの標準の名前とは別です。
- エラーのトレースだけ残すと、成功した差戻しは消えます。
- 段階の結果の印は、成功と失敗を分けません。
- 差戻しをどの閾値で警告するかは、決まっていません。

## 参考

- [元記事: 成功したエージェント作業に残る二重実行をOpenTelemetryで追う](../../../../../articles/opentelemetry-cncf-io-2026-p8_20261212.md)
- [CNCF Blog: How to trace multi-stage AI agent workflows with OpenTelemetry](https://www.cncf.io/blog/2026/12/11/how-to-trace-multi-stage-ai-agent-workflows-with-opentelemetry/)
- [Atlassian Labs: examples/otel-agent-workflows](https://github.com/atlassian-labs/agentic-development-starter-kit/tree/main/examples/otel-agent-workflows)
- [OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai)
- [semantic-conventions-genai#37 Generative AI Tasks](https://github.com/open-telemetry/semantic-conventions-genai/issues/37)
