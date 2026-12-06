# BigQueryの文書解析とチャンク化をSQL検索に載せる条件

元記事: [BigQueryの文書解析とチャンク化をSQL検索に載せる条件](../../../../../articles/bigquery-pdf-sql-rag-cloud-p9_20261202.md)

## ひとことで言うと

BigQuery の文書解析と SQL 検索は、版・失敗・実行主体を SQL で説明できる文書群だけ正本にできます。

## 核心ポイント

- 文書解析とチャンク化が一般提供されました。本文を自動ベクトル化する非同期列と SQL 検索を組み合わせられます。
- URI を直接渡す方式は実行者の個人認証が必須です。定期ジョブは外部テーブル等でサービスアカウント接続を使います。
- チャンク番号は文書内の通番で、公式例は版を残しません。版・MD5・チャンク長・モデル名を同じ行に保存します。
- 埋め込みが欠損した行は検索時にスキップされます。失敗行は別表へ残し、埋め込み完了率を確かめて検索します。

## メンタルモデル

![BigQuery文書検索で版・失敗・主体を揃える流れ](images/behavior.png)

左の入力から右の検索へ進む流れを示します。図中の status や errors は解析・チャンク化のエラー出力です。

## 具体例

| 状態 | 表への残り方 | 検索結果の見え方 |
|---|---|---|
| チャンク化失敗 | 出力の `status` 列に理由が入ります | 失敗行を捨てると未処理が消えます |
| 埋め込み待ち・行エラー | 埋め込みが欠損します | スキップされ 0 件になり得ます |
| 近いチャンクが無い | 埋め込み済みの候補が空です | これが本来のゼロ件です |

## 適用と判断

向く場面:

- 検索結果と業務テーブルを SQL で直接結合したい場面です。
- 埋め込みの非同期完了を待ってから検索できる業務です。

確認項目:

- 検索主体を行アクセスポリシーの対象にできますか。
- 自前の正解データで検索精度を測れますか。

## 限界・注意点

- 文書解析の上限は 130 ページで、ページ範囲は指定できません。
- 対象リージョンは US・EU のマルチリージョンと、一部を除く US・EU の単一リージョンです。
- 埋め込みを自動生成する表は、列単位の閲覧制限に対応していません。
- 組み込みの `embeddinggemma-300m` は 128 トークン以下の短文向けです。長文チャンクの精度低下幅は未記載です。
- 自動作成される解析器の版、チャンク化のページ上限、失敗時の課金扱い、検索再現率の公式値は未記載です。

## 参考

- [元記事: BigQueryの文書解析とチャンク化をSQL検索に載せる条件](../../../../../articles/bigquery-pdf-sql-rag-cloud-p9_20261202.md)
- [Document intelligence in BigQuery: Parse, chunk, and search（Google Cloud Blog、2026年12月）](https://cloud.google.com/blog/products/data-analytics/document-intelligence-in-bigquery-with-parse-chunk-and-search/)
- [AI.PARSE_DOCUMENT](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-parse-document)
- [AI.CHUNK_DOCUMENT](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-chunk-document)
- [AI.SEARCH](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-search)
