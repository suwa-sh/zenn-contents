---
title: "BigQueryを自然言語で集計すると日付と金額がずれるとき"
emoji: "🕒"
type: "tech"
topics: ["BigQuery", "GoogleCloud", "SQL", "Gemini"]
published: false
---

BigQuery を自然言語で集計すると、クエリは成功するのに日付や金額が合わないことがあります。gyahury 氏の記事は、注文日時の切り方と、税込の注文金額を売上として合計した読み違いを、社内の運用として報告しています。この記事では、その二つのずれを型、日付関数、列の説明、費用制御の公式説明と突き合わせ、意味をどの層に置くかを整理します。運用結果の報告は、一人の著者の観察です。

![記事の全体像](/images/bigquery-utc-zenn-dev-gyahury-p7_20261218/overview.png)
*この記事の全体像。以下、順に解説します。*

## BigQueryの自然言語参照とは

BigQuery は、Google Cloud 上で SQL を使って大規模な表を集計するデータウェアハウスです。gyahury 氏の記事「AIがBigQueryを参照するときに見ているもの」は、2026-12-17 18:45 JST に公開されています。社内で自然言語から BigQuery を集計すると、クエリは成功するのに数字が合わないことがあった、と著者は書いています。

ずれは二つです。どちらもクエリのエラーは出ていない、と著者は書いています。

- 注文日時を、タイムゾーンを指定せずに切った日付
- 税込の注文金額を、税抜の売上として合計した金額

注文日時の列は `TIMESTAMP` です。人間向けの表示形式は実装に依存します。記事の列説明は、日単位の集計に `DATE(ordered_at, "Asia/Tokyo")` を使う、と書いています。タイムゾーンを付けて日付を切れるのは、`TIMESTAMP` を渡す形です。

| 型 | 表すもの | タイムゾーン |
|---|---|---|
| `TIMESTAMP` | 世界で一つの瞬間。保存値自体はタイムゾーンを持たない | 省略したリテラルは、既定では UTC として解釈される |
| `DATE` | 暦の日付 | 持たない |
| `DATETIME` | 暦の日付と時刻 | 持たない。この型を渡す形には、タイムゾーンの引数がない |

注文金額の列は税込です。売上は `tax_rate` で税抜にしてから合計する、と列説明の例に書いています。

| 名前 | 型 | 意味 |
|---|---|---|
| 注文金額の列 | `INT64`（整数） | 税込 |
| `tax_rate` | `NUMERIC`（小数を正確に持つ数値型） | 注文時点の税率 |

`DATE(timestamp)` と `CURRENT_DATE()` は、タイムゾーン引数を省略すると既定のタイムゾーンを使います。日付関数のリファレンスは、その既定を UTC と書いています。タイムゾーン名は IANA の tz database の名前で、BigQuery はこれを断続的に同期します。IANA の tz database は、地域ごとの標準時と夏時間の履歴を持つタイムゾーンのデータベースです。

データセットは、表とビューをまとめ、アクセスを制御する単位です。Gemini in BigQuery は、BigQuery の画面で SQL の作成を助ける機能です。公式は、SQL を生成するとき列の説明を考慮する、と書いています。

| 対象 | 内容 | 最大文字数 |
|---|---|---|
| 列の `description` | スキーマに付ける説明文 | 1,024 |
| 表の `description` | 表に付ける説明文 | 16,384 |
| データセットの `description` | データセットに付ける説明文 | 16,384 |

記事では、列に収まらない規則を、データセットごとのマニュアルにまとめて AI に読ませています。マニュアルには、表の一覧、結合キー、集計ルール、クエリ例、使わない表が入ります。

スキャン量を止める側には、次の三つがあります。

| 設定 | 役割 |
|---|---|
| `maximum_bytes_billed` | そのクエリが課金対象として見積もるバイト数の上限 |
| 日次カスタムクォータ | 1 日に処理できるクエリ使用量の上限 |
| `require_partition_filter` | パーティション分割した表に対して、パーティション除去に使える条件が無いクエリを拒む設定 |

自然言語の質問は、SQL になる前にいくつかの層を通ります。瞬間としての `TIMESTAMP`、日本の暦日、税込金額、税抜の売上は、別の層に置けます。

```mermaid
flowchart TD
  q["自然言語の質問"] --> bind["相対日付を暦日に固定"]
  bind --> gen["SQLの生成"]
  col["列の説明"] --> gen
  doc["表やデータセットの説明"] --> gen
  manual["運用者が渡すマニュアル"] --> gen
  raw["生のTIMESTAMPと<br/>税込金額"] --> view["業務日付と<br/>税抜金額のビュー"]
  view --> gen
  gen --> bq["型と既定の<br/>タイムゾーンで実行"]
```

## 注意点

記事の「説明とマニュアルを整えてからは、同じ種類の集計ミスは出ていません」は、著者の自己申告です。この文には件数、期間、質問の総数、ツール名、誤りの判定基準が無いため、誤りが減ったことと、同じ質問が来なかったことを分けられません。

「AI が見られるのはテーブル名、カラム名、データ型、説明である」は、その運用についての著者の説明です。Gemini in BigQuery の公式が書いているのは、SQL 生成時に列の説明を考慮する、という点までです。

タイムゾーン引数を省略した `DATE` や `CURRENT_DATE()` が UTC の暦日になるのは、`@@time_zone` を変えておらず、`default_time_zone` も無いときです。省略した引数から「UTC の日で集計された」と診断する前に、上書きが無いかを見ます。

日付関数のリファレンスは、引数を省略したときの既定を UTC と書いています。別のページでは、次の設定が既定を上書きすると書いています。

- 組織またはプロジェクトの `region-REGION.default_time_zone`。`REGION` は、`us` や `europe-west6` のようなロケーション名の置き場所です。`default_time_zone` は、タイムゾーン引数を省略した日付関数に使う既定タイムゾーンです。設定している場合、引数を省略したタイムゾーン依存関数の既定はこちらになります。
- スクリプトのシステム変数 `@@time_zone`。スクリプトは、複数の文をまとめて実行する単位です。各スクリプトの開始時は UTC です。途中で `SET` すると、その値になります。

`@@time_zone` を `SET` していないとき、過去との互換のため、`OPTIONS` 句と `FOR SYSTEM TIME AS OF` の中の日時だけが `America/Los_Angeles` になります。`OPTIONS` 句は、表の説明などの設定を書く句です。`FOR SYSTEM TIME AS OF` は、過去の時点の表を読む句です。それ以外の日時は UTC です。スクリプトの途中で `@@time_zone` を変えると、`OPTIONS` 句と `FOR SYSTEM TIME AS OF` も含めて、その値になります。`default_time_zone` と `@@time_zone` を同時に設定したときの優先は、公開されている説明だけでは一意になりません。

日付や時刻の単位の列でパーティション分割した表のパーティション境界は、UTC のままです。パーティションは、表を日付などの単位で物理的に分けたものです。`default_time_zone` は、この境界には適用されません。

既定が UTC のままだと、記事の「日本時間の午前9時から翌日の午前9時」の幅になります。日本標準時の現行オフセットは UTC+09:00 で、IANA 名は `Asia/Tokyo` です。現在、日本は夏時間を採用していません。BigQuery は、固定オフセットと地域名が夏時間をまたぐと交換できない、と注意しています。

取り込み時に、日本時間のローカル時刻を UTC の瞬間として `TIMESTAMP` に入れていると、`DATE(ts, 'Asia/Tokyo')` はローカル時刻からさらに 9 時間進んだ日付を切ります。ローカル時刻は、その場所の時計が指していた日付と時刻です。`TIMESTAMP` はタイムゾーンを保存しないので、保存値と列説明からは、取り込み時の解釈を検証できません。

`DATE(timestamp, time_zone)` がパーティションをプルーニングするかは、公式のプルーニングページだけでは確定できません。プルーニングは、条件に合わないパーティションを読まずに済ませることです。プルーニングできると公式の一覧にある関数の箇条書きに、この形はありません。同じ節の例は、列 `datehour` を引数 1 個の `DATE(datehour)` に渡しています。一覧に無いことは、全パーティションを読むことの根拠にはなりません。

日次のカスタムクォータは、太平洋時間の午前 0 時にリセットされます。リセット時刻は日本の暦日の切り替わりとは別です。クエリ使用量のクォータは、on-demand の料金体系にだけ適用されます。on-demand は、処理したバイト数に応じて課金する料金体系です。`QueryUsagePerDay` の既定はプロジェクトあたり 1 日 200 TiB で、`QueryUsagePerUserPerDay` の既定は無制限です。上限を設定したあとの超過メッセージは、次のとおりです。

```text
Custom quota exceeded: Your usage exceeded the custom quota for QueryUsagePerDay, which is set by your administrator.
```

ユーザー単位では、名前が `QueryUsagePerUserPerDay` になります。

`maximumBytesBilled` は、同じ上限を API で表す名前です。見積もりが上限を超えると課金せずに失敗します。クラスタ化した表では見積もりが実際より大きく、実際のバイト数が上限未満でも失敗しえます。クラスタ化は、列の値でデータをまとめ、読む範囲を狭める配置です。maximum bytes billed の節は on-demand の料金モデルを対象にしています。capacity と editions は、処理量に応じた課金とは別の、枠を確保する料金の仕組みです。capacity や editions でこの上限が無効かどうかは、この節と REST のフィールド説明からは決まりません。

Gemini for Google Cloud は、Gemini in BigQuery や Gemini Code Assist を含む、Google Cloud 上の Gemini 機能の総称です。Gemini Code Assist は、その中のコード支援です。クォータは、プロジェクト内のユーザーあたり毎秒 2 リクエストです。1 日 6,000 リクエストの枠は、Gemini Code Assist または Gemini in BigQuery のコード生成とコード補完をまとめたものです。

データセット単位の既定タイムゾーンの有無は、照合した公開資料では未確認です。記事の AI の製品名は不明なので、Gemini の公式説明がそのまま当てはまるかは、使っているツールの資料で確かめます。

## 日付はどの暦日で切られたか

「昨日の注文件数」は、質問の暦と SQL の暦がずれると件数が合いません。記事は、注文日時が UTC で保存され、「昨日の注文件数」でタイムゾーンを指定せずに日付を切った、と書いています。既定が UTC のとき、`DATE(timestamp)` は UTC の暦日を返します。`CURRENT_DATE()` も引数を省略すると、そのときの既定タイムゾーンの「今日」になります。

列説明に `DATE(ordered_at, "Asia/Tokyo")` と書いても、比較相手の `CURRENT_DATE()` のタイムゾーンは列説明では決まりません。「昨日」は列ではなく、質問の語です。質問を SQL にする前に利用者の地域の暦日へ固定するのは、ツール側の仕事です。

## 金額は税込と税抜のどちらを合計したか

記事の二つ目は、`amount` が税込で、報告する売上が税抜だった、という読み違いです。AI は `amount` を売上として合計した、と著者は書いています。クエリも体裁も自然だったため、数字だけを見て気づきにくい、とも書いています。

列説明の例は「`tax_rate` で税抜にした金額を使用」までで、割り算の式、端数、返品の扱いは含みません。この文は 1,024 文字に収まります。文字数に収まることと、モデルが毎回その式で計算することは、別の話です。

## 意味をどの層に置くか

日付と金額の意味は、層ごとに閉じる範囲が違います。承認済みビューは、共有されたデータへはクエリできる一方、元のデータセットには直接アクセスできないビューです。

| 層 | 公式上の位置 | 日付と金額に対して閉じること | 閉じないこと |
|---|---|---|---|
| 列の `description` | スキーマの文字列。最大 1,024 文字。Gemini は SQL 生成時に考慮する | 短い規則。記事の `Asia/Tokyo` と税抜の一文はここ | 「昨日」の束縛。遵守の保証。長い指標定義 |
| 表・データセットの `description` | 最大 16,384 文字 | 指標の定義、結合、使わない表 | モデルが読まない場合。記事のマニュアルは、これとは別の手渡し文書でもありうる |
| ツール側の展開 | SQL の外 | 「昨日」を明示の暦日にする | 列の税込・税抜 |
| 計算済みの列またはビュー | `DATE` 列、税抜の金額列。承認済みビューなら元データセットを直接は問合せできない | モデルが生の `TIMESTAMP` や税込 `amount` を足せない | ビューを足すだけで元表も見せている場合。元表を隠して初めて強制になる |
| 費用の上限 | バイト数、日次クォータ、パーティション必須 | 広すぎる走査を止める | 成功したクエリの数字の意味 |

`INFORMATION_SCHEMA.COLUMNS` は、列のメタデータを示すビューです。公式ドキュメントに載っている、このビューの列一覧に、列説明の列はありません。列説明の有無は、このビューだけでは監査できません。

業務の暦日と税抜金額だけを出したビューを承認し、エージェントの権限をそのビューに限ると、説明文より強い制約になります。`DATE` 列を元の表に足すだけでは、元の `TIMESTAMP` は残ります。

Conversational Analytics は、会話でデータへ質問する Google Cloud の機能です。公式の authored context は、表や列の説明、同義語、例示クエリなどの構造化フィールドを持ちます。`system_instruction` は、構造化フィールドで足りない指示に使う、と別ページが説明しています。相対日付の例示クエリを、その構造化フィールドに置くのは、列説明の補足になります。記事の社内ツールの製品名は不明なので、Conversational Analytics の authored context をそのツールへそのまま移せるかは、使っているツールの資料で確かめます。

パーティションを切った表では、パーティション列を定数の境界で囲む形の方が、文書にあるプルーニングの説明に近いです。次の比較は、日単位の集計式を残したまま、パーティション列をそのまま比較する書き方の例です。日本の暦日に合わせた境界を、列を `DATE` で包まずに書きます。

```sql
ordered_at >= TIMESTAMP("2026-12-17", "Asia/Tokyo")
AND ordered_at < TIMESTAMP("2026-12-18", "Asia/Tokyo")
```

この形がプルーニングされるかは、公式の説明だけでは確定できません。`DATE(ts, 'Asia/Tokyo')` がプルーニングされるかも、同じく未確認です。

## 費用の上限は数字の意味を見ない

記事が挙げている四つの制限は、読む量を止めます。成功したクエリの日付や金額が、業務の定義と一致するかは見ません。

- `bq` は BigQuery のコマンドラインツールです。`bq query --maximum_bytes_billed` は、見積もりが上限を超えると失敗します。公式例のエラーは `Error: Query exceeded limit for bytes billed: 1000000. 10485760 or higher required.` です。
- ユーザーごとの 1 日の処理量は、カスタムクォータです。既定のユーザー枠は無制限で、設定した枠の 1 日は太平洋時間です。
- `require_partition_filter` は、パーティション除去に使えるフィルタが無いクエリを拒みます。記事の `TRUE` は `CREATE` 例と同じ表記です。`ALTER` 例の `true` との差は、真偽値の大文字と小文字による動作の差ではありません。拒むのは、パーティション除去に使える述語の有無です。その境界が日本の暦日かは見ません。
- マニュアルの「期間を必ず入れる」「`SELECT *` を避ける」「集計表を先に使う」は、実行エンジンの制約ではなく、渡した文章です。

税込の合計も、UTC の日の件数も、バイト数が上限未満なら成功します。

## 自然言語で集計するときの置き方

自然言語で BigQuery を集計するときは、列説明だけに意味を寄せません。

1. エージェントに見せる表を、業務の暦日（`DATE`）と、報告に使う金額（税抜なら税抜）にそろえます。生の `TIMESTAMP` と税込金額を足せてはいけないなら、承認済みビューで元のデータセットを隠します。
2. 列説明には、Gemini が考慮する短い規則だけを置きます。記事の「`DATE(ordered_at, "Asia/Tokyo")`」「売上は `tax_rate` で税抜」はこの長さに収まります。端数、返品、適用期間は、表の説明（16,384 文字まで）か、手渡しのマニュアルか、例示クエリに置きます。
3. 「昨日」「今月」は、ツールが利用者の暦日へ展開してから SQL に渡します。列説明では束縛できません。
4. 数字がずれたときは、タイムゾーン引数の有無だけで UTC の日と決めません。`default_time_zone` と `@@time_zone` を見ます。パーティション境界は、既定タイムゾーンを変えても UTC のままです。
5. 取り込みがローカル時刻なのか絶対時刻なのかを、列説明とは別に決めます。ローカル時刻を UTC として入れた列に `Asia/Tokyo` を適用すると、日付はもう 9 時間ずれます。
6. `maximum_bytes_billed`、日次クォータ、`require_partition_filter` は、意味が合ったあとのスキャン量の制限として残します。日次クォータの日付は太平洋時間です。

## まとめ

自然言語から生成した SQL が成功しても、切った日付と合計した金額が業務の定義とずれることがあります。`TIMESTAMP` は瞬間で、日本の暦日はタイムゾーンを明示したときに初めて切れます。税込の整数を売上として足すと、税抜の報告とは別の数になります。

短い規則は列の説明に置き、相対的な「昨日」は質問を SQL にする前に暦日へ固定します。生の列を足せてはいけないなら、承認済みビューで元の表を隠します。費用の上限は、そのあとにはみ出したスキャンを止める層です。省略したタイムゾーンが UTC かどうかは、`default_time_zone` と `@@time_zone` を見てから判断します。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [AIがBigQueryを参照するときに見ているもの](https://zenn.dev/gyahury/articles/bigquery-ai-query-context)（gyahury、2026-12-17）
- [GoogleSQL data types](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-types)
- [Date functions](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/date_functions)
- [System variables](https://docs.cloud.google.com/bigquery/docs/reference/system-variables)
- [Default configuration](https://docs.cloud.google.com/bigquery/docs/default-configuration)
- [Quotas](https://docs.cloud.google.com/bigquery/quotas)
- [Write queries with Gemini assistance](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini)
- [Gemini for Google Cloud quotas](https://docs.cloud.google.com/gemini/docs/quotas)
- [Query partitioned tables](https://docs.cloud.google.com/bigquery/docs/querying-partitioned-tables)
- [Create custom query quotas](https://docs.cloud.google.com/bigquery/docs/custom-quotas)
- [Estimate and control costs](https://docs.cloud.google.com/bigquery/docs/best-practices-costs)
- [Authorized views](https://docs.cloud.google.com/bigquery/docs/authorized-views)
- [COLUMNS view](https://docs.cloud.google.com/bigquery/docs/information-schema-columns)
- [Conversational Analytics authored context](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/data-agent-authored-context-bq)
- [Japan Standard Time](https://en.wikipedia.org/wiki/Japan_Standard_Time)
