---
title: "BigQueryの文書解析とチャンク化をSQL検索に載せる条件"
emoji: "📄"
type: "tech"
topics: ["BigQuery", "GoogleCloud", "RAG", "SQL"]
published: false
---

2026年12月、BigQuery の `AI.PARSE_DOCUMENT` と `AI.CHUNK_DOCUMENT` が一般提供になった。二つの関数は、Document AI のレイアウトパーサーを標準 SQL から呼ぶ。レイアウトパーサーは、ページの見た目と階層から見出し、段落、表、図を取り出すプロセッサである。切った本文に生成埋め込み列を付ける。生成埋め込み列は、文章を数値のベクトルにして格納する列である。`AI.SEARCH` で近い行を返すと、検索の前処理を SQL ジョブとして置ける。

この記事では、その配置がアプリ側の検索インデックスの代わりになる条件を、関数リファレンスと価格表から切り分ける。Google Cloud Blog の告知は製品の説明であり、検索が正解箇所をどれだけ拾うかを測った実験報告ではない。

![記事の全体像](/images/bigquery-pdf-sql-rag-cloud-p9_20261202/overview.png)
*この記事の全体像。以下、順に解説します。*

## BigQueryの文書解析とチャンク化とは

`AI.PARSE_DOCUMENT` は、文書 1 件を JSON にするスカラー関数である。スカラー関数は、入力 1 件に対して値を 1 つ返す。

`AI.CHUNK_DOCUMENT` は、文書をトークン数の目安で切り、1 チャンクを 1 行にするテーブル関数である。トークンは、ここではページ数や文字数とは別の長さの単位である。テーブル関数は、複数行を返す。

一般提供の対象は、解析とチャンク化である。検索関数の一部の引数は、あとの節で別に書く。

初回の実行で、プロジェクトにプロセッサ `bq-created-layout-parser` が作られ、次回以降はそれを再利用する。削除しても、次の実行で作り直す。アイドル時間の料金は、関数ページでは取らない、と書かれている。

前提 API は `documentai.googleapis.com` である。

### 入力と認証

`AI.PARSE_DOCUMENT` の入力は、Cloud Storage の URI 文字列、またはオブジェクト参照（`ObjectRef`）である。`ObjectRef` は、URI 文字列ではなく、ストレージ上のオブジェクトを指す参照値である。Drive のファイルはオブジェクト参照として渡す。Drive の URI 文字列は入力にならない。オブジェクト参照の authorizer（その参照を認可する接続）は、この関数では使わない。使うのは `connection_id` か、Google アカウントの利用者認証情報である。`connection_id` は、BigQuery の Cloud リソース接続を指す。接続は、サービスアカウントで Document AI とストレージを呼ぶ経路である。

文書が NULL のとき、戻り値も NULL である。

`AI.CHUNK_DOCUMENT` の入力は次の四つである。

1. Cloud Storage の URI。末尾の `*`、または `*.pdf` のようなワイルドカードを一つ置ける。
2. オブジェクトテーブル。オブジェクトテーブルは、Cloud Storage のオブジェクトを行として見せる外部テーブルである。`connection_id` が必須で、テーブルの接続と一致させる。
3. 列名 `ref` のオブジェクト参照を含むサブクエリ。参照の authorizer があるときは、それと `connection_id` を一致させる。authorizer が無ければ接続を省略できる。
4. `AI.PARSE_DOCUMENT` の `raw-docai` を入れた `parsed_document` 列。`raw-docai` は解析結果のスキーマ名で、中身は次の節で書く。

URI を文字列で渡す経路は、Google アカウントのエンドユーザー認証が必須である。エンドユーザー認証は、クエリを実行した人の Google アカウントでストレージを読む方式である。

作成時のロールは Document AI Editor である。既存プロセッサを見るだけなら Document AI Viewer である。Cloud Storage のオブジェクトを読むロールは、Storage Object Viewer または Storage Object User である。接続を使うときは、接続のサービスアカウントに同じロールを付け、呼び出し元には BigQuery Connection User が要る。

構文は次のとおりである。

```sql
AI.PARSE_DOCUMENT(
  [ document => ] DOCUMENT
  [, connection_id => 'CONNECTION_ID' ]
  [, options => OPTIONS ]
)
```

```sql
AI.CHUNK_DOCUMENT(
  { 'STORAGE_URI' | TABLE INPUT_TABLE | (QUERY_STATEMENT) }
  [, connection_id => 'CONNECTION_ID' ]
  [, chunk_size => CHUNK_SIZE ]
)
```

`chunk_size` はトークン数の INT64 で、1 以上 2000 以下、既定は 1000 である。告知の例は 500 を指定している。

関数リファレンスの単一 PDF の例は、次の形である。

```sql
SELECT
  AI.PARSE_DOCUMENT(
    'gs://cloud-samples-data/bigquery/tutorials/cymbal-pets/documents/crittercuisine_5000_user_manual.pdf'
  ) AS parsed_doc;
```

```sql
SELECT
  chunk_id,
  start_page,
  end_page,
  content
FROM
  AI.CHUNK_DOCUMENT(
    'gs://cloud-samples-data/bigquery/tutorials/cymbal-pets/documents/crittercuisine_5000_user_manual.pdf'
  );
```

### 解析 JSON の二つのスキーマ

`options` で選ぶのはスキーマである。既定は `layout-v1` である。もう一つは `raw-docai` である。

`layout-v1` のブロックはフラットである。列の中身は、`id`、`type`、`content`、`page_number`（1 始まり）、`bbox` である。`type` は `title`、`heading`、`text`、`table`、`image`、`list_item`、`page_header`、`page_footer` のいずれかである。`bbox` は `[min_y, min_x, max_y, max_x]` で、各成分は 0.0 から 1.0 である。表の `content` は HTML である。

`raw-docai` は、入れ子の `DocumentLayoutBlock`（camelCase）である。`AI.CHUNK_DOCUMENT` の列 `parsed_document` に渡せるのは、`raw-docai` だけである。`layout-v1` の JSON は、チャンク化関数へ繋げない。見出しや表を SQL で選ぶ経路には、`layout-v1` が残る。

失敗時の JSON には `errors` があり、要素は `code` と `message` である。例は `INVALID_ARGUMENT` と、非対応 MIME である。`blocks` は空配列でも常にある。リファレンスの失敗例では、クエリ自体は失敗していない。

`raw-docai` を保存してからチャンク化する公式例は、次の形である。`parsed_document` という列名が要る。`OBJ.LIST` は、Cloud Storage の URI からオブジェクト参照の行を返すテーブル関数である。

```sql
SELECT
  uri,
  chunk_id,
  start_page,
  end_page,
  content
FROM
  AI.CHUNK_DOCUMENT(
    (
      SELECT
        uri,
        AI.PARSE_DOCUMENT(
          ref,
          options => JSON '{"schema": "raw-docai"}'
        ) AS parsed_document
      FROM
        OBJ.LIST(
          'gs://cloud-samples-data/bigquery/tutorials/cymbal-pets/document_chunks/*.pdf'
        )
    )
  );
```

### チャンク行

出力列は、`chunk_id`（文書内で 1 始まり）、`start_page`、`end_page`、`content`、`status`、`uri`、`generation`、`content_type`、`size`、`md5_hash`、`updated`、`metadata`、`ref` である。

`chunk_id` は、その文書の中の通番である。`generation` は、オブジェクトの版を表す一意な識別子である。`md5_hash` は、オブジェクトの MD5 である。関数ページは、この二つを冪等キーとは書いていない。

`status` が空文字の行は成功である。失敗時の `status` には、`INVALID_ARGUMENT` や `PERMISSION_DENIED` のようなコードとメッセージが入る。関数ページは、`status` を文書またはチャンクの状態、と書く。失敗理由の例は、読めない、壊れている、大きすぎる、である。

### 埋め込みと検索

告知が示す検索の形は、チャンク本文に対する生成列と、`AI.SEARCH` である。生成列は、他の列から式で値が決まる列である。ここでの式は埋め込みで、文章を数値のベクトルに変える。例のモデルは、BigQuery の SQL から名前で指定できる組み込みの `embeddinggemma-300m` である。

生成埋め込み列の型は `STRUCT<result ARRAY<FLOAT64>, status STRING>` である。行単位の失敗では `result` が NULL になり、`status` に理由が入る。ソースが NULL のときの例は、`NULL value is not supported for embedding generation` である。

告知のテーブルが保存するのは、`uri`、`chunk_id`、`start_page`、`end_page`、`content`、埋め込み列である。次の文は、その列に告知のモデルと非同期オプションを合わせたものである。

```sql
CREATE SCHEMA IF NOT EXISTS rag_demo;

CREATE TABLE rag_demo.doc_chunks (
  uri STRING,
  chunk_id INT64,
  start_page INT64,
  end_page INT64,
  content STRING,
  content_embedding STRUCT<result ARRAY<FLOAT64>, status STRING>
    GENERATED ALWAYS AS (
      AI.EMBED(content, model => 'embeddinggemma-300m')
    ) STORED OPTIONS (asynchronous = TRUE)
);
```

埋め込み列は、INSERT や UPDATE などの行の書き込み、ストリーミング、`bq load`、`bq insert`、コピーでは書けない。テーブルあたり生成埋め込み列は一つである。組み込みモデルの経路は、データを Agent Platform へ送らない。Agent Platform は、BigQuery の外のモデルエンドポイントを呼ぶ経路である。そちらのモデルを使うときは、接続と、接続サービスアカウントの `roles/aiplatform.user` と、そのモデルの毎分リクエスト数が要る。告知は、エンドポイントの例として `text-embedding-005` をコメントに置いている。

バックグラウンドジョブは、名前付きの計算枠（予約）が無ければ、オンデマンドの計算枠を使う。`job_type` が `BACKGROUND` の予約があれば、そちらを使う。ジョブ全体を止める障害は、`INFORMATION_SCHEMA.COLUMNS` の `async_generation_status` と、ジョブ ID が `gc_` で始まるバックグラウンドジョブの `error_result` に出る。進捗の公式クエリは、埋め込み列の `status` が空文字で、埋め込みがある行数を、総行数で割る。

`AI.SEARCH` には、基底表（または論理ビューではない絞り込んだサブクエリ）、埋め込みの元になった列の名前、検索文字列を渡す。渡す列は STRING またはオブジェクト参照であり、埋め込みベクトルそのものではない。検索文字列は、基底列と同じモデルで埋め込まれる。基底の `task_type` が `RETRIEVAL_DOCUMENT` のとき、検索側は `RETRIEVAL_QUERY` になる。`RETRIEVAL_DOCUMENT` は文書側、`RETRIEVAL_QUERY` は問い合わせ側、という埋め込みの用途区分である。組み込みモデルの既定の `task_type` は、確認したページには無かった。

戻り値は `base`（STRUCT）と `distance`（FLOAT64）である。`top_k` の既定は 10、距離の既定は `EUCLIDEAN` である。`COSINE` と `DOT_PRODUCT` も指定できる。`mode` は `VECTOR`、`HYBRID`、`AUTO` で、既定は `AUTO` である。`VECTOR` はベクトルの近さだけを使う。`HYBRID` は、キーワード一致とベクトルの近さを組み合わせる。`AUTO` は、ハイブリッド索引があるときだけ組み合わせ検索をし、無いときはベクトルの近さだけを使う。ハイブリッド索引は、キーワード一致とベクトルの近さを組み合わせるための索引である。これを作る文が `CREATE AI INDEX` と同じかは、確認したページには書かれていない。この `mode` 引数はプレビューである。

告知の検索例は、次の形である。

```sql
SELECT
  base.uri,
  base.start_page,
  base.end_page,
  base.content,
  distance
FROM AI.SEARCH(
  TABLE rag_demo.doc_chunks,
  'content',
  'What were the main drivers of revenue growth in 2025?',
  top_k => 5
)
ORDER BY distance;
```

告知は、チャンク表の `uri` と、財務表の `report_gcs_uri` を結合する例も置いている。

### 扱える文書とリージョン

レイアウトパーサーが一般提供で扱うファイル種別は、PDF、HTML、DOCX、PPTX、XLSX、XLSM である。二つの SQL 関数は、このパーサーの制限に従う、と関数ページが書く。

`AI.PARSE_DOCUMENT` の文書長の上限は 130 ページである。ページ範囲を入力時に選ぶ機能は、サポートされない。

リージョンは、US と EU のマルチリージョンと、US と EU の単一リージョンである。例外は `europe-west2` と `europe-west6` である。

処理の並びは、次の三つである。

1. `AI.CHUNK_DOCUMENT` でチャンク行を作る。解析 JSON が要るときは、先に `AI.PARSE_DOCUMENT` を `raw-docai` で実行し、その JSON を渡す。
2. チャンク本文の生成埋め込み列が、バックグラウンドでベクトルを埋める。
3. `AI.SEARCH` が、検索文字列を同じモデルで埋め、近い行を返す。業務表とは `uri` などで結合する。

```mermaid
flowchart TD
  gcs["Cloud Storage<br/>の文書"] --> chunk["AI.CHUNK_DOCUMENT"]
  gcs --> parse["AI.PARSE_DOCUMENT"]
  parse -->|"raw-docai"| chunk
  parse -->|"layout-v1"| blocks["blocks の JSON"]
  chunk --> rows["チャンク行"]
  rows --> embed["生成埋め込み列"]
  embed --> search["AI.SEARCH"]
  search --> joined["uri で結合"]
  biz["業務テーブル"] --> joined
```

## 注意点

### ページ数

告知は、200 ページの提出書類を動機の例にしている。同じ記事のページ抽出は、解析済み `blocks` を展開したあとの `BETWEEN 1 AND 5` である。130 ページを超える単一 PDF は、`AI.PARSE_DOCUMENT` では解析できない。先頭数ページだけが必要でも、元ファイルが上限を超えていれば、解析後の WHERE では救えない。

`AI.CHUNK_DOCUMENT` のリファレンスに、130 ページという文は無い。同関数はレイアウトパーサーの制限を参照する。130 ページは `AI.PARSE_DOCUMENT` の関数ページに書かれた上限である。レイアウトパーサーのオンライン処理は、すべてのファイル種別で 20 MB までである。PDF のページ上限は、オンラインで 15 ページである。バッチ処理は、PDF あたり 1 GB、500 ページである。15 ページと 500 ページはパーサーの経路別の上限であり、解析関数の 130 ページとは別の数字である。BigQuery がどちらの経路でチャンク化するかは、関数ページに無い。CHUNK のページ上限を 130 とも 500 とも、ここでは断定しない。

### 告知の到達と図

「数分で本番」「数百万ファイル」は、告知の表現である。再現した所要時間とファイル数は、確認した関数リファレンスと告知には無かった。

個人情報のマスキングについて、告知は解析後にマスクしてから LLM へ渡す用途を挙げている。`AI.PARSE_DOCUMENT` の OPTIONS はスキーマの選択である。マスキング専用のオプションは、関数ページには無かった。マスクするなら、呼び出し側の SQL で書く。

Document AI の図 1 と図 2 は、Alphabet の提出書類の抜粋について、競合パーサーとの抽出結果を Google が並べたものである。測っているのはページからの抜き出しであり、BigQuery の `AI.SEARCH` の再現率ではない。確認した告知、関数リファレンス、レイアウトパーサーのページに、正解箇所付き PDF での検索再現率は無かった。再現率は、正解のうち検索が拾えた割合である。

`AI.SEARCH` の `mode` はプレビューである。リリースノートには、ハイブリッド検索の一時停止と復旧がある。一般提供の宣言が覆うのは、解析とチャンク化である。

ベクトル索引を使う近傍探索は近似であり、公式は再現率を下げるトレードオフ、と書く。ベクトル索引は、近い行を速く探すための索引である。総当たり（`use_brute_force`）なら、距離の意味での厳密な最近傍になる。個別 PDF の正解箇所の取りこぼし率は、確認したページには無かった。

複数ページにまたがる表は、二つの表に分かれ得る、とレイアウトパーサーが書く。必ず分かれる、とは書いていない。

### 料金とプロセッサの版

価格表の Layout Parser（初期チャンクを含む）は、2026-12-02 時点で 1,000 ページあたり 10 USD である。同じページの再チャンクは、1,000 ページあたり 0.02 USD である。失敗リクエスト（HTTP の 4xx または 5xx）は課金しない、と価格ページが書く。この非課金が、BigQuery 経由の失敗行に同じように乗るかは、関数ページには無い。

告知は、保存した `raw-docai` を `AI.CHUNK_DOCUMENT` に渡すとプロセッサを二度呼ばない、と書く。その経路が 0.02 USD の再チャンク料金である、とは関数ページに無い。

自動作成プロセッサが、どのレイアウトパーサー版を使うかも、関数ページに無い。レイアウトパーサーの既定の安定版識別子は `pretrained-layout-parser-v1.0-2024-06-03` である。`pretrained-layout-parser-v3.5-2026-07-09` は、2026-11-18 に Stable として一般提供された、と版表が書く。v1.6 系は Vertex AI Gemini のグローバルエンドポイントを使う。レイアウトパーサーのページは、データを指定リージョンに置く要件を DMZ と書き、この版はその要件に非準拠だと書く。これは、その版を選んだ場合の話である。BigQuery が v1.6 を選ぶ、とは書かれていない。

### 埋め込みモデルと長さ

`embeddinggemma-300m` の出力は 768 次元、最大入力は 2048 トークンである。同じ表は、短い文字列（128 トークン以下）向け、と書く。128 は入力を拒む境界ではない。既定の `chunk_size` 1000 と、告知の 500 は、この「短い文字列」より長いチャンクを許す。128 を超えたときの検索精度の低下幅は、確認したページには無かった。300m が 2048 トークンちょうどでどう切るかは、確認したモデル表の範囲では書き切られていない。

`AI.EMBED` のモデル表では、`embeddinggemma-2` は 768 次元、最大 8192 トークンで、長文とコード向け、と書かれている。このモデルを直接呼ぶときの課金は、入力トークンと BigQuery の計算である。8192 を超えて切り捨てられたトークンは課金されない。生成列の `embeddinggemma-300m` が同じ入力トークン課金かは、確認したモデル表には無かった。Assured Workloads では `embeddinggemma-2` を使わず、`embeddinggemma-300m` を使う、とモデル表が書く。Assured Workloads は、データ所在地などの制約を組織にかける Google Cloud の仕組みである。`embeddinggemma-2` の非決定性は、コサイン距離で最大 1e-4、と書かれている。これは `AI.EMBED` を直接呼ぶときの仕様である。

自律埋め込みは、生成埋め込み列がバックグラウンドでベクトルを埋める仕組みである。その `model` 引数で、公式が組み込みモデルとして書く値は `embeddinggemma-300m` だけである。同じページの代替は、接続とエンドポイント（例は `text-embedding-005`）である。`embeddinggemma-2` を生成列の `model` に書ける、とは書かれていない。

### まだページに無いこと

次は、2026-12-02 に確認した関数ページ、価格表、クォータページ、リリースノートの範囲で、文が無かった項目である。

- `bq-created-layout-parser` の版。
- `AI.CHUNK_DOCUMENT` がオンラインかバッチか。130 ページを CHUNK が拒むか。
- 保存済み `raw-docai` の再チャンクが 0.02 USD / 1,000 ページか。
- BigQuery 経由の失敗が、価格ページの 4xx / 5xx 非課金と同じか。
- `embeddinggemma-300m` の 2048 トークンでの切り捨て。128 超の精度。
- `AI.SEARCH` と行アクセスポリシーの適用順。行アクセスポリシーは、クエリを実行した主体ごとに見える行を絞る仕組みである。
- PARSE と CHUNK の専用の毎分リクエスト数、同時実行、サービス水準の数値。
- 検索の再現率と適合率。適合率は、検索が返した行のうち正解だった割合である。
- `chunk_size` だけを変えた再取り込みを、`generation` と `md5_hash` だけで同一視してよいか。

関数名と BigQuery で公開 Issue を 2026-12-02 に検索した範囲では、これらの挙動を BigQuery 本体で観測した障害報告は特定できなかった。リリースノートの転載と、互換実装の機能要望は除いている。公開脆弱性データベースの NVD を関数名でキーワード検索した範囲に、該当する CVE は無かった。この二つの否定は、検索したクエリの範囲に限る。

## 実行主体を取り込みと検索で揃える

解析とチャンク化の主体は、URI 文字列のときは Google アカウントの利用者、接続を使うときは接続のサービスアカウントである。スケジュールされたクエリは、そのクエリの実行主体の認証情報で動く。したがって、サービスアカウントで回す定期ジョブは、告知の `gs://.../*.pdf` という URI 引数を、そのままでは使えない。

定期実行の入力は、オブジェクトテーブルと一致する `connection_id`、または authorizer が接続と一致するオブジェクト参照である。オブジェクトテーブルだけが唯一の入力、とは関数ページは書いていない。

接続を使うオブジェクトテーブルの公式例は、次の形である。`AI.CHUNK_DOCUMENT` の `connection_id` は、テーブル作成時の接続と一致させる。

```sql
CREATE OR REPLACE EXTERNAL TABLE cymbal_pets.product_manual
WITH CONNECTION us.example_connection
OPTIONS (
  object_metadata = 'SIMPLE',
  uris = ['gs://cloud-samples-data/bigquery/tutorials/cymbal-pets/document_chunks/*.pdf']
);

SELECT *
FROM AI.CHUNK_DOCUMENT(
  TABLE cymbal_pets.product_manual,
  connection_id => 'us.example_connection'
);
```

検索の主体は、`AI.SEARCH` を実行する人またはサービスアカウントである。その主体には、基底表の読み取りが要る。リモートの埋め込みモデルを使うときは、BigQuery Connection User も要る。

`AI.SEARCH` のリファレンスに、「近傍を選ぶ前に行ポリシーを適用する」という文は無かった。行ポリシーを無視して全件を探す、とも書かれていない。正本の条件が言うのは、検索の主体が行ポリシーの対象であることまでである。近い行を選ぶ前に行が絞られるかは、関数ページに無い。`FILTER USING (TRUE)` を付与された主体は、そのテーブルの全行を読める。サービスアカウントも付与対象になる。これは、検索に TRUE フィルタが必須、という意味ではない。全行を読める共通アカウントで検索すると、利用者ごとの行制限はそのアカウントの権限に従う。

生成埋め込み列を持つテーブルは、列レベルのポリシータグ（列ごとに閲覧者を分ける印）をサポートしない。制約は生成列だけではなく、テーブルに対する列レベルセキュリティである。本文だけを一部の読者から隠す要件は、このテーブルの列ポリシーでは満たせない。

行アクセスポリシーがあるテーブルでは、ベクトル索引の `STORING` 列は使われない。使われなくなるのは索引に格納した列であり、行ポリシーそのものが消える、とは書かれていない。ベクトル索引の作成は任意である。索引の学習は、行の 80% 以上で埋め込みが生成されたあと、と自律埋め込みの制限が書く。同じテーブルに、自律埋め込みと `CREATE AI INDEX`（ベクトル索引を作る文）は共存できない。パーティションしたベクトル索引も、自律埋め込みのテーブルには作れない。

## 版とチャンク番号を同じ行に残す

`AI.CHUNK_DOCUMENT` は、オブジェクトの版 `generation` と、内容の `md5_hash` と、チャンク番号 `chunk_id` を同じ行で返す。呼び出し側がこれらを保存すれば、一つの SELECT で「どのオブジェクト版の、何番目のチャンクか」を読める。

告知の `CREATE TABLE` が保存するのは、`uri`、`chunk_id`、`start_page`、`end_page`、`content`、埋め込み列である。`generation`、`md5_hash`、`updated`、`status`、`content_type`、`metadata`、`chunk_size` は、例のテーブルに無い。

`chunk_id` は文書内の通番であり、チャンク本文の安定したハッシュではない。同じ URI でオブジェクトを上書きすると、Cloud Storage の generation は変わる。`chunk_size` だけを変えて再実行しても、オブジェクトの generation と MD5 は変わらない。これは、オブジェクトが同じである、という仕様からの推論である。チャンク化条件の版を残す列は、関数の出力には無い。残すなら、呼び出し側が `chunk_size` と埋め込みモデル名を列として書く。

告知の `INSERT ... SELECT` には、既存行との照合が無い。標準 SQL の `INSERT` は行を追加する。同じ入力で取り込み文を再実行すると、同じチャンクが追記され得る。これは仕様からの推論であり、同じ入力の再実行結果は確認した関数仕様には無い。同じ入力の再実行で同じ行を指す公式のキーも、確認した関数仕様には無かった。

## 失敗を検索ゼロ件と分けて残す

失敗の残り方は、関数ごとに違う。

| 状態 | どこに出るか | 検索結果だけの見え方 |
|---|---|---|
| チャンク化の失敗 | `AI.CHUNK_DOCUMENT.status` が空文字以外 | 告知の `WHERE status = ''` は、挿入前にその行を捨てる |
| 解析の失敗 | `AI.PARSE_DOCUMENT` の JSON。`errors` は失敗時だけ。`blocks` は空配列でも常にある | 成功チャンク表には行が残らない |
| 埋め込みの行エラー | 生成列の `result` が NULL、`status` に理由 | 埋め込みが欠損した行は、`AI.SEARCH` がスキップする |
| 埋め込みの生成待ち | バックグラウンドジョブ。進捗は `status = ''` の割合 | 対象行の埋め込みがまだ無いとき、検索クエリは成功したまま 0 件になり得る |
| 検索文字列の埋め込み失敗 | クエリ全体が失敗する | 0 件の成功ではない |
| 近傍が無い | スキップ後の候補が空 | これが検索ゼロ件である |

生成待ちの 0 件は、仕様からの推論である。待機時間の保証文は無い。`AI.SEARCH` が、埋め込み STRUCT の `status` 文字列自体を見ている、という文はリファレンスに無かった。スキップ条件として書かれているのは、埋め込みが欠損していることである。

ページを指定して失敗箇所だけを再実行する引数は、確認した構文には無かった。再実行の単位は、関数に渡した URI、オブジェクト、または `parsed_document` である。

失敗行を別テーブルへ残し、成功行だけを検索表へ入れると、ゼロ件のあとに失敗の有無をクエリで分けられる。成功行だけを検索表に置き、失敗を捨てると、後から「見つからない」と「解析していない」を区別できない。

## 定義と計算と操作のどれを正本にするか

検索結果を後段の処理へ渡すとき、業務上の語を定義、計算、操作に分けると、今回の関数が担うのは計算の一部である。

| 置き場 | この機能での中身 | 正本にできる条件 |
|---|---|---|
| 定義 | 文書の版（`generation`、`md5_hash`）、チャンク番号、ページ範囲。表の HTML は `layout-v1` の表ブロックの `content` であり、チャンク行の列ではない | 取り込み SQL がこれらの列を残す |
| 計算 | レイアウト解析、トークン目安での分割、埋め込み、近傍 | 入力が関数の上限とリージョンに収まる。品質は別テスト |
| 操作 | どの主体が解析し、どの主体が検索するか。失敗行を残すか | 定期ジョブの主体が接続経由である。検索主体が行ポリシーの対象である |

アプリの検索インデックスを正本にしない、と判断できるのは、上の表の定義、計算、操作が、いずれも BigQuery のクエリと、そのクエリを実行する主体の権限で説明できるときである。操作の行が求めるのは、定期ジョブの主体が接続経由であることと、検索の主体が行ポリシーの対象であることの両方である。この二つが同じアカウントである必要は、表には書かれていない。説明できないときは、インデックス側に版と失敗が残っている方が、検索結果の説明に使える。

## 既存の文書処理関数とどこが違うか

| 経路 | 入力の形 | 公式に書かれた上限 | 検索 |
|---|---|---|---|
| `AI.PARSE_DOCUMENT` と `AI.CHUNK_DOCUMENT` | URI、オブジェクトテーブル、オブジェクト参照、または `raw-docai` | PARSE は 130 ページ。ページ範囲は非対応。CHUNK のページ数は関数ページに無い | 生成埋め込みと `AI.SEARCH` |
| `ML.PROCESS_DOCUMENT` | 利用者が作った `LAYOUT_PARSER` リモートモデルとオブジェクトテーブル | 130 ページを超える行はエラー。リクエストあたり 120 秒 | チュートリアルの旧来の形は `ML.GENERATE_EMBEDDING` と `VECTOR_SEARCH` |
| アプリ側のインデックス | アプリのバッチ | この記事の範囲外 | アプリが持つ索引 |

`ML.PROCESS_DOCUMENT` は、利用者が用意した Document AI のリモートモデルを SQL から呼ぶ既存の関数である。`ML.GENERATE_EMBEDDING` は、埋め込みベクトルを作る既存の SQL 関数である。`VECTOR_SEARCH` は、埋め込み列に対する近傍探索である。

関数選定ガイド（2026-12-02 に取得）の比較表は、`AI.GENERATE_TEXT` と `ML.PROCESS_DOCUMENT` だけを比べている。`AI.PARSE_DOCUMENT` と `AI.CHUNK_DOCUMENT` の行は、その表には無かった。`ML.PROCESS_DOCUMENT` を廃止する文は、確認した関数ページ、選定ガイド、リリースノートの検索範囲には無かった。

2024年11月8日の告知は、レイアウトパーサーと BigQuery での前処理を扱っている。今回の一般提供は、`AI.PARSE_DOCUMENT` と `AI.CHUNK_DOCUMENT` を標準 SQL の関数として置くものである。

Cloud AI 関数のクォータ表では、`ML.PROCESS_DOCUMENT` は平均 50 ページの文書で毎分 600 リクエスト、ジョブあたり 100,000 行、同時実行 5 である。選定ガイドは、同じ関数を「プロセッサ種別あたり毎分 120、プロジェクト全体で毎分 600」と書く。二つのページの数は、ここでは一つにしない。

`AI.PARSE_DOCUMENT` と `AI.CHUNK_DOCUMENT` の専用行は、2026-12-02 にクォータページを検索した範囲では見つからなかった。Document AI のオンライン処理は、US と EU でプロセッサ種別あたり毎分 120、単一リージョンで毎分 6、とクォータページが書く。同時バッチは、US、EU、単一リージョンの各枠が、プロジェクトあたり 5 である。一つのグローバル上限としては書かれていない。ベストエフォート枠にサービス水準の約束は無い、とも書く。新しい SQL 関数がこの枠を消費するかは、確認したページには無かった。二つの関数ページに、サービス水準の数値は無かった。

## チャンク行を BigQuery に置く条件

チャンク行の正本を BigQuery に置くのは、次を満たす文書の集まりに限る。

- 解析関数を使う文書が、1 ファイル 130 ページ以内である。CHUNK だけの経路でそれより長い PDF を渡すときは、ページ上限が関数ページに無いことを受け入れ条件に書く。
- 取り込みが、`uri`、`generation`、`md5_hash`、`chunk_id`、`chunk_size`、埋め込みモデル名、`status` を残す。
- `status` が空文字以外の行を、検索表とは別の表に残す。PARSE を使うなら `errors` も残す。
- 文書版ごとに、埋め込みの `status` が空文字である行の割合を数えてから検索する。
- 定期取り込みは、接続のサービスアカウントと、オブジェクトテーブルまたはオブジェクト参照を使う。
- 検索を実行する主体は、行ポリシーが想定する業務上の主体である。全行を読める TRUE フィルタのサービスアカウントを、利用者の検索主体にしない。
- チャンク長と埋め込みモデルを揃える。生成列の組み込みモデルとして公式が書くのは `embeddinggemma-300m` だけで、短い文字列（128 トークン以下）向けである。長いチャンクを主にするなら、同じ生成列が認める Agent Platform のテキスト埋め込みエンドポイント（ページの例は `text-embedding-005`）を候補にする。この例の入力長は、確認した生成列のページには書かれていない。`embeddinggemma-2` は `AI.EMBED` の直接呼び出しの表にあり、生成列の `model` には書かれていない。品質の数値は公式に無いので、正解付きの文書で別に測る。

次のときは、アプリ側のインデックス、または BigQuery に入れる前のファイル分割を残す。

- 単一 PDF が PARSE の 130 ページを超え、ページ単位で再処理したい。
- 検索の前に、埋め込みが同期的に揃っている必要がある。
- 同じテーブルで、本文列を一部の読者から隠す必要がある。
- 検索主体を、行ポリシーの対象者にできない。
- データ所在地が必須で、自動プロセッサの版がグローバル Gemini である。版は関数ページに無いので、作成後に確認する。

告知に載っている呼び出し例は、関数の呼び出し方を示すものである。受け入れ条件を満たす設計図としては完結していない。

判断を戻す条件は、次のいずれかである。

- 自動プロセッサの版が、必要なデータ所在地を満たさない。
- 選んだチャンク長での検索が、自前の正解セットで受け入れを外れる。
- CHUNK の実経路がオンラインの 15 ページ上限であり、対象 PDF がそれに収まらない。
- 請求上、再チャンクや失敗が想定と違う料金項目になる。どの料金項目に乗るかは、関数ページに無い。

## まとめ

`AI.PARSE_DOCUMENT` は文書を JSON にし、`AI.CHUNK_DOCUMENT` はレイアウトに沿ってチャンク行を作る。どちらも 2026年12月に一般提供され、Document AI のレイアウトパーサーを標準 SQL から呼ぶ。生成埋め込みと `AI.SEARCH` を足すと、近いチャンクを SQL で返せる。

その表を検索の正本にできるのは、版と失敗がクエリで読め、定期取り込みの主体が接続経由で、検索の主体が行ポリシーの対象である文書の集まりに限る。130 ページを超える単一 PDF、同期的に揃った埋め込み、列ポリシーで隠す本文、行ポリシーの対象にできない検索主体は、アプリ側の索引か、入れる前の分割を残す条件である。告知のテーブル例は `generation` と失敗行を保存しない。定期ジョブは、URI 文字列ではなく接続経由にする。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Document intelligence in BigQuery: Parse, chunk, and search（Google Cloud Blog、2026年12月）](https://cloud.google.com/blog/products/data-analytics/document-intelligence-in-bigquery-with-parse-chunk-and-search/)
- [AI.PARSE_DOCUMENT](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-parse-document)
- [AI.CHUNK_DOCUMENT](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-chunk-document)
- [AI.SEARCH](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-search)
- [AI.EMBED](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-embed)
- [自律埋め込み](https://docs.cloud.google.com/bigquery/docs/autonomous-embedding-generation)
- [ベクトル索引](https://docs.cloud.google.com/bigquery/docs/vector-index)
- [レイアウトパーサー](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk)
- [Document AI の価格（2026-12-02 に確認）](https://cloud.google.com/document-ai/pricing)
- [Document AI のクォータ](https://docs.cloud.google.com/document-ai/quotas)
- [BigQuery のクォータ](https://docs.cloud.google.com/bigquery/quotas)
- [文書処理関数の選定](https://docs.cloud.google.com/bigquery/docs/choose-document-processing-function)
- [ML.PROCESS_DOCUMENT](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-process-document)
- [PDF の RAG チュートリアル](https://docs.cloud.google.com/bigquery/docs/rag-pipeline-pdf)
- [EmbeddingGemma のモデルカード](https://ai.google.dev/gemma/docs/embeddinggemma/model_card)
- [行アクセスポリシー](https://docs.cloud.google.com/bigquery/docs/using-row-level-security-with-features)
- [先行告知（2024-11-08、レイアウトパーサーと BigQuery）](https://cloud.google.com/blog/products/data-analytics/bigquery-and-document-ai-layout-parser-for-document-preprocessing)
