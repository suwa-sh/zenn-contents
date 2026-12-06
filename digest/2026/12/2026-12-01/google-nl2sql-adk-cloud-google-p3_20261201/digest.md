# NL2SQLデータエージェントをADKの3つの指標で採点する

元記事: [NL2SQLデータエージェントをADKの3つの指標で採点する](../../../../../articles/google-nl2sql-adk-cloud-google-p3_20261201.md)

## ひとことで言うと

GoogleのADK（エージェント開発基盤）で、自然言語からSQLを作るエージェントを3指標で採点する構成です。

## 核心ポイント

- SQL文字列の一致や素朴な表差分は、列の別名や行順の違いで正しい答えを落とします。
- この構成のツール軌跡指標は、引数を無視して必須ツール名が期待した順に並んだかだけを採点します。
- 自作の結果表指標は、最後のSQL結果から列名・余分な列・行順を除き、数値化などで正規化した行を比べます。
- 応答品質指標は、別モデルが「返った行を正確に要約したか」を採点基準に照らして判定します。
- 各指標が保証する範囲は1つずつです。参照表や集計粒度、業務上の正解は別の検査が要ります。

## メンタルモデル

![ADKによるNL2SQLエージェントの3層採点](images/structure.png)

左の評価ケースから必要な情報だけを3つの指標へ渡し、右で指標ごとの合否を個別に出します。

## 具体例

北米の売上を尋ねる例では、列名が別名に変わっても結果表の採点は合格します。文字列一致や素朴な表差分では、同じ値でも列名の違いで不合格になります。そのうえで別モデルが、返った行を最終回答が正しく要約したかを判定します。

## 適用と判断

向く場面:

- SQLの書き方の違いで正しい回答を落としたくないときです。
- 列の別名や余分な列、行順の違いを許容して採点したいときです。
- ツール手順・結果表・要約のどこで失敗したか切り分けたいときです。

確認項目:

- 順位が重要な問いだけ、行順を検査する別条件を用意しましたか。
- 先頭ゼロや64ビットIDを数値化しない例外を足しましたか。
- 未指定時は既定の採点になるため、3指標の設定ファイルを渡しましたか。

## 限界・注意点

- 期待する結果が空のとき、SQLの実行エラー応答も空扱いになり合格し得ます。
- 単一DBでの結果一致は、意味の違うSQLが偶然一致する偽陽性を防げません。
- 正解データ自体に誤りがある場合、結果表の一致だけでは検知できません。
- ADKの公開文書にはツール軌跡の引数無視の記載がなく、実装コードでの確認が要ります。
- 指標や正解データの改訂担当は公式文書に割り当てがなく未確認です。

## 参考

- [元記事: NL2SQLデータエージェントをADKの3つの指標で採点する](../../../../../articles/google-nl2sql-adk-cloud-google-p3_20261201.md)
- [Designing Custom Evaluation Metrics in ADK for NL2SQL Data Agents (Google Cloud Blog)](https://cloud.google.com/blog/topics/developers-practitioners/designing-custom-evaluation-metrics-in-adk-for-nl2sql-data-agents/)
- [ADK Evaluation Criteria](https://adk.dev/evaluate/criteria/)
- [ADK Custom metrics](https://adk.dev/evaluate/custom_metrics/)
- [Pervasive Annotation Errors Break Text-to-SQL Benchmarks and Leaderboards (PVLDB)](https://dl.acm.org/doi/abs/10.14778/3796195.3796206)
