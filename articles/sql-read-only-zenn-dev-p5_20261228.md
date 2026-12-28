---
title: "エージェントのSQL接続をRead-Onlyユーザーだけでは閉じない"
emoji: "🔐"
type: "tech"
topics: ["PostgreSQL", "BigQuery", "Snowflake", "Security"]
published: false
---

AI エージェント、BI ツール、ノートブックを PostgreSQL、BigQuery、Snowflake へ接続するとき、最初の対策として **Read-Only ユーザー**（`SELECT` などの読み取りだけを許し、`DROP` や `DELETE` を拒否するデータベースユーザー）を用意することがあります。この記事では、その接続を「誰の資格情報で、何を実行でき、どの行まで読め、どの量で止めるか」の4層に分け、データベース自身の機能で閉じる範囲と、生 SQL を渡すかどうかを選ぶ材料を示します。4つの残課題と5つの防御策の整理は、DataHashi の公開記事を各製品の公式資料で裏づけたものです。

![記事の全体像](/images/sql-read-only-zenn-dev-p5_20261228/overview.png)
*この記事の全体像。以下、順に解説します。*

## Read-OnlyユーザーのSQL接続とは

Read-Only ユーザーは、書き込みやオブジェクト削除を権限で拒否します。エージェントが自由な `SELECT` を実行できる接続では、更新を止めたあとも次の4つが残ります。整理の出典は DataHashi の公開記事です。

| 残る現象 | 何が起きるか |
|---|---|
| クラウドのデータウェアハウスの高額スキャン | BigQuery や Snowflake で、**パーティション**（日付などの列でテーブルを区画に分ける仕組み）の条件が無い `SELECT` や大きな結合が数 TB から数十 TB を読む。自動リトライが短時間に課金を押し上げる |
| 業務トランザクション用データベースのリードレプリカ圧迫 | PostgreSQL の **リードレプリカ**（プライマリの更新を追従する読み取り用の複製）でも、索引のない大規模な結合やソートが一時ディスクと IOPS を使い切る。長いスキャンは **WAL**（更新を先に書くログ）の適用と競合し、クエリが中断する。プライマリ側の `VACUUM`（不要行を回収する処理）が遅れると、不要行が残る **テーブル肥大化**（bloat）につながる |
| 共有資格情報の拡散 | 同じ Read-Only 資格情報がローカルの `.env`、外部 SaaS、CI のシークレットへ散らばると、監査ログから実行元を分けられない。パスワードを無効にすると、無関係なバッチやダッシュボードも止まる |
| マルチテナントの越境閲覧 | 生 SQL を実行できるセッションでは、`app.current_tenant_id` のようなセッション変数（例であり、製品の予約名ではない）の書き換えや、アプリ層のアクセス制御の迂回で、他テナントの行が見える余地が残る |

公開記事が挙げる防御策は次の5つです。

1. タイムアウトとスキャン上限
2. 整備済みビューだけを公開し、ベーステーブルの直接参照を避ける
3. **行レベルセキュリティ**（**RLS**。見える行をデータベース側のポリシーで制限する仕組み）と、セッション変数の扱い
4. 統合先ごとの資格情報分離と、クエリへのタグ付け
5. その接続だけを止められる独立した停止点（**キルスイッチ**）

製品側には、層ごとのネイティブな制御があります。

| 製品 | 資格情報と停止 | 実行量 | 読める範囲 |
|---|---|---|---|
| PostgreSQL | `ALTER ROLE ... SET` で、ロールの既定値を固定する。`default_transaction_read_only` は、そのロールが始めるトランザクションを既定で読み取り専用にする | `statement_timeout`。`temp_file_limit` は、既定ではスーパーユーザーだけが変更でき、一般ロールからは外せない | 最小権限。`pg_read_all_data` は全テーブルの読み取りを足しても RLS はバイパスしない。`CREATE POLICY`（どの行を見せるかを書く文）と `FORCE ROW LEVEL SECURITY`（テーブル所有者にも行ポリシーを適用する。未設定だと所有者は RLS を通らない）。ビューは `security_invoker = true`（利用者の権限で評価する） |
| BigQuery | エージェント専用のクエリ実行プロジェクト | **オンデマンド**（処理したバイト量への課金）では、1日に処理できるバイト量の上限 `QueryUsagePerDay` と `QueryUsagePerUserPerDay`。ジョブの `maximum_bytes_billed`（実行前の見積もりが上限を超えると、課金前に失敗する。サーバの既定では強制されない）。テーブルの `require_partition_filter`（有効にすると、パーティション列の条件が無いクエリは実行前に失敗する）。**Editions**（スロット時間で払うキャパシティ課金）は専用 **Reservation**（スロットのプール）の `max_slots` | **Authorized Views**（ベーステーブルの権限を渡さず、ビュー経由だけを許す仕組み。人が列を絞って公開する承認済みビューとは別）、`CREATE ROW ACCESS POLICY`、列レベルのアクセス制御 |
| Snowflake | 専用ロールと `QUERY_TAG`（クエリに付ける識別文字列。最大 2000 文字。停止スイッチではない） | `STATEMENT_TIMEOUT_IN_SECONDS`。Resource Monitor の `CREDIT_QUOTA` と `SUSPEND_IMMEDIATE`。専用 **Virtual Warehouse**（クエリを実行する計算資源。データの保管場所ではない） | Row Access Policy、Dynamic Data Masking（権限に応じて列の値を伏せる） |

**スロット**は、BigQuery がクエリ処理に割り当てる仮想 CPU です。Snowflake の **クレジット**は、Virtual Warehouse が計算に消費する量です。**Resource Monitor** は、その消費が `CREDIT_QUOTA` に達したときウェアハウスを止めます。`SUSPEND_IMMEDIATE` は、実行中のクエリも止めます。

接続は、書き込み不可の一点ではなく4層に分けます。

```mermaid
flowchart TD
    Agent["AIエージェント<br/>ノートブック"] --> Auth["1. 資格情報<br/>統合先ごとの専用ロール"]
    Auth --> Iface["2. インターフェース<br/>定型ツールか生SQL"]
    Iface --> Scope["3. データ境界<br/>権限、ビュー、RLS"]
    Scope --> Quota["4. 実行量<br/>タイムアウトと上限"]
    Quota --> DB[("PostgreSQL<br/>BigQuery<br/>Snowflake")]
    Kill["緊急停止と監査"] -.-> Auth
    Kill -.-> Quota
```

どの層をデータベースの機能で閉じ、どの層をツール側の制約に置くかは、データの機密性、テナントの有無、課金モデル、定型業務か探索分析かで選びます。

## 注意点

防御策は、前提が崩れるとチェックリストだけが残ります。採用前に次を確認します。

DataHashi は、指標名と **次元**（地域や日のような集計の切り口）を受け取り、生 SQL を渡させないセマンティックレイヤを提供しています。公開記事が勧める独立した **実行ランナー**（クライアントへ資格情報を渡さず SQL を中継し、その入口だけを止められる層）とキルスイッチは、その製品の置き方と重なります。この記事ではプロキシ、Query Runner、SQL ゲートウェイも同じ層を指します。小規模で単一テナントなら、実行ランナーを最初から必須にしなくてよいです。

アプリ層や **MCP**（AI ツールが外部機能を呼ぶ接続方式）のサーバが SQL 文字列を解析して Read-Only を守る方式は、パーサとデータベースの解釈差で破られた例があります。境界はデータベースの権限に置きます。

| 勧告 | 対象と条件 | 破られ方 |
|---|---|---|
| [CVE-2026-85620](https://nvd.nist.gov/vuln/detail/CVE-2026-85620) | `postgres-mcp` 0.3.0 以下。CVSS v4.0 は 9.2。接続ロールがファイル読取権限を持つとき | `FROM` 句に書いた関数呼び出しへ関数名の検査が及ばず、restricted mode でも `pg_read_file()` などを実行できた |
| [CVE-2026-87911](https://github.com/advisories/GHSA-fph8-pg5w-78fv) と [CVE-2026-85787](https://github.com/advisories/GHSA-pwr4-hmph-gqgc) | `awslabs.postgres-mcp-server` 1.1.7 未満（1.1.7 で修正）。87911 はセルフマネージド PostgreSQL かつスーパーユーザー、または `pg_execute_server_program`（サーバ上でプログラムを実行できる権限）を持つロール | 拒否リストの不備から Read-Only 制限を迂回できた。`COPY ... TO PROGRAM` は結果をサーバ上のプログラムへ渡す文で、87911 では OS コマンド実行まで進む |
| [CVE-2026-126196](https://www.cve.org/CVERecord?id=CVE-2026-126196) と [CVE-2026-126197](https://nvd.nist.gov/vuln/detail/CVE-2026-126197) | `pgedge-postgres-mcp` 1.1.0 未満（1.1.0 で修正） | 1回の送信に複数の SQL を載せる方法、またはドル記号でクエリ文字列を区切る書き方で、読み取り専用の検査をすり抜けた |

AWS の勧告も、アプリ層の文字列フィルタに頼らず、データベースの最小権限ロールを境界にするよう書いています。`pg_execute_server_program` とファイル読取関数の権限は、エージェント用ロールに付けません。

BigQuery の `maximum_bytes_billed` は、実行前の見積もりが上限を超えると課金前にジョブを失敗させる設定です。公式はオンデマンド課金で使うものとしています。**クラスタ化テーブル**（列の値で保管ブロックをまとめたテーブル）では見積もりが実際より大きく、上限内に収まるクエリを拒否することがあります。ジョブ設定なので、エージェントや SDK が省略するとサーバ側の強制にはなりません。Editions の上限は、Reservation の `max_slots` に置きます。`QueryUsagePerUserPerDay` はプロジェクト内のユーザー一律なので、エージェント専用プロジェクトに分けると他の利用者を巻き込みません。

PostgreSQL の RLS には、次の運用条件があります。

- 情報を漏らさないと印の付いた関数以外は、行ポリシーより前に評価できません。その結果、索引を使った結合が選ばれず、テーブルを端から読む計画になりやすいです。
- `CREATE VIEW` の既定は `security_invoker = false` です。ベーステーブルと RLS はビュー所有者の権限で評価されます。所有者がテーブル所有者や `BYPASSRLS`（行ポリシーを無視できる属性）だと、RLS を意図せず迂回します。PostgreSQL 15 以降で利用者側の権限とポリシーを使うには、`security_invoker = true` を明示します。
- **PgBouncer**（接続を使い回すプール）の **Transaction Pooling**（トランザクションが終わるたびに、その接続を別の利用者へ渡す方式）では、トランザクション終了時に `DISCARD ALL`（セッション状態を消すコマンド）が走りません。セッションレベルの `SET app.current_tenant_id`（前節と同じ例）が物理接続に残り、次の利用者へ別テナントの行が見えます。auto-commit の `SET LOCAL`（そのトランザクションだけに効く設定）は警告のあとすぐに破棄されるため、テナント設定は明示的な `BEGIN` から `COMMIT` の中で `SET LOCAL` します。
- 実行計画の使い回しと、ロールを切り替えたあとの追跡不備は、利用者が設定で避ける項目ではなく、エンジン側で修正された不具合です。[CVE-2023-2455](https://www.postgresql.org/support/security/CVE-2023-2455/)（15.3 など）、[CVE-2024-10976](https://www.postgresql.org/support/security/CVE-2024-10976/)（17.1 など）、[CVE-2026-14666](https://www.postgresql.org/support/security/CVE-2026-14666/)（18.6、17.11 など。CVSS 4.2）。

加えて、Read-Only の4点に名前がなくても境界になるものがあります。`pg_read_file()`、所有者の権限で動く `SECURITY DEFINER` 関数、`COPY ... TO PROGRAM` は、読み取り専用の想定を破る起点になります。`SECURITY DEFINER` では、オブジェクト名をどのスキーマから探すかを決める `search_path` を固定します。固定しないと、呼び出し側が先に置いた同名のオブジェクトを所有者が実行する余地が残ります。`pg_catalog`（テーブルやロールの定義が入るシステムカタログ）は、標準では疑似ロール `PUBLIC`（ログインできるユーザー全員）が読めます。`information_schema` は、そのユーザーが権限を持つオブジェクトだけを出します。スキーマ構造や、行数と値の分布のようなカタログ上の統計の露出も権限に含めます。

社内限定、単一テナント、データ量が GB 程度、専用レプリカか専用ウェアハウス（Snowflake では Virtual Warehouse）がある環境では、実行ランナー（単一障害点、可用性の運用、SQL 方言への追従）や RLS の導入が、便益より運用負荷になることがあります。採算が合う接続数、頻度、月額課金の一般的な線はなく、組織ごとに違います。MCP のデータベースサーバは 2026 年に Read-Only 迂回の修正が続いたため、使うなら版を固定し、データベース側の最小権限と併用します。

## 生SQLを許す範囲を決める

権限、時間、スキャン量をすべて通しても、結合の誤りや指標定義の取り違えで誤った業務数値が返る失敗は止まりません。この失敗はエラーにならないため、ログの異常だけでは気づきにくいです。

定型の集計や、本番の業務エージェントでは、自由な `SELECT` を渡して多層防御で縛るより、次のどちらかに限定する方が、権限、コスト、数値の一致を同時に満たします。

- **Parameterized Tools**。引数だけを受け取り、SQL 本文は事前にレビューした固定クエリか API にする
- **セマンティックレイヤ**。指標名と次元から、決まった手順で SQL を組み立てる

探索的な分析だけを整備済みビューや固定ツールに閉じると、必要な列や結合が足りず、現場が CSV の手動書き出しや管理外アカウントへ迂回します。これを **Shadow IT** と呼びます。用途でインターフェースを分けます。

| 評価軸 | Read-Only ユーザーだけ | データベースの多層制御 | 多層制御に専用ランナーを足す | 生 SQL を渡さない |
|---|---|---|---|---|
| データ破壊 | 更新権限がなければ防げる | 同じ | 同じ | 同じ |
| 高額課金と負荷 | 読み取り量は残る | クォータ、ウェアハウス、タイムアウトで抑える | 事前検査と強制遮断を足せる | レビュー済みクエリだけが走る |
| 越境閲覧と持ち出し | テーブル単位まで | ビューと RLS で行と列を狭められる | 資格情報をクライアントへ渡さない | 出力を定義済みの列に限る |
| 異常時の停止 | 共有ロールを止めると周囲も止まる | 統合先ごとのロールかウェアハウスを止める | その入口だけを止めるスイッチを置ける | ツールや API 単位で止める |
| 探索の自由度 | 広い | 権限の範囲で広い | 権限の範囲で広い | 定義済みの範囲に限る |
| 誤った数値 | 止まらない | 止まらない | ランナーだけでは止まらない。セマンティックレイヤを併用すると減る | 定義済みの指標に寄る |
| 運用と新しい攻撃面 | 小さい | 権限と RLS の保守 | 単一障害点、パーサ追従、勧告の監視 | ツールと指標定義の保守 |

選び方は次のとおりです。

- 生 SQL を渡さない。本番の業務自動化、経営指標、顧客向けレポート、外部へ送信するツール（HTTP やメール）を同じエージェントに置く場合。
- データベースの多層制御で足りる。単一テナントの社内探索で、接続する AI ツールが数本まで、専用レプリカ、専用ウェアハウス、または BigQuery の専用プロジェクトとカスタムクォータを組める場合。
- 専用ランナーを上乗せする。複数の外部ツールやノートブックが同じデータベースへ接続し、資格情報をクライアントへ渡さず、横断の監査と即時停止が要る場合。データベースの最小権限の代わりにはしません。

OWASP の LLM および Agentic 向け Top 10 は、データベース内の文章を `SELECT` で読み、別ツールで外部へ送る連鎖を脅威として扱っています。機密の読み取りと外部送信は、同じエージェントに同居させません。

## データベースごとの上限

生 SQL を許す場合の上限は、課金の単位に合わせます。Snowflake の `STATEMENT_TIMEOUT_IN_SECONDS` は、セッション階層（アカウント、その次にユーザー、その次にセッション。より具体的な指定が優先される）とウェアハウスの両方にあるとき、**0 以外のいちばん短い側**が適用されます。0 は無制限ではなく、最大の 604800 秒（7日）を適用する指定です。Resource Monitor は累積クレジット到達後のウェアハウス停止なので、1本のクエリの打ち切りにはタイムアウトを併用します。

| 製品 | 読者側で固定するもの |
|---|---|
| PostgreSQL | 専用リードレプリカ。`ALTER ROLE` で `statement_timeout` と `temp_file_limit` をロールに固定する。`hot_standby_feedback` をオンにすると、レプリカがまだ参照している行の断面が残り、そのあいだプライマリの `VACUUM` が遅れて、冒頭のテーブル肥大化が起きやすくなる |
| BigQuery オンデマンド | 管理者が強制する、1日の処理バイト量の上限 `QueryUsagePerDay` と `QueryUsagePerUserPerDay`。パーティションテーブルでは `require_partition_filter`（パーティション列の条件が無いクエリを実行前に失敗させる）。`maximum_bytes_billed` だけに頼らない |
| BigQuery Editions | 専用 Reservation と `max_slots`（スロット数の上限）。バイト上限のジョブ設定は、この課金モデルのコスト制御に使わない |
| Snowflake | 専用 Virtual Warehouse。`STATEMENT_TIMEOUT_IN_SECONDS`。Resource Monitor の `SUSPEND_IMMEDIATE` |

PostgreSQL でビューと RLS を併用するときの確認は2点です。ビューは `security_invoker = true`、テーブルは `FORCE ROW LEVEL SECURITY`。Transaction Pooling を使うなら、セッション変数が次のトランザクションへ残らないことを接続試験で見ます。

## 接続審査の4点

審査を「書き込みできない」で終わらせず、次の4点を接続ごとに記録します。

1. 生 SQL を渡すか。定型や本番なら Parameterized Tools かセマンティックレイヤへ寄せ、外部送信と機密の読み取りを分ける。
2. 誰の資格情報か。共有の Read-Only ロールをやめ、AI ツール、ノートブック、バッチごとに専用ロールかサービスアカウントを払う。監査のラベルは Snowflake の `QUERY_TAG` に付ける。止める単位は、Snowflake なら専用ロールか Virtual Warehouse、BigQuery ならエージェント専用プロジェクトに分ける。
3. どの範囲か。ベーステーブルへの直接 `SELECT` を避ける。BigQuery は Authorized Views を使う。それ以外は、人が列を絞ったビューを別スキーマに置き、ベースのスキーマの権限をエージェントへ付けない。ファイル読取と `pg_execute_server_program` は付与しない。
4. どの量までか。前節の表を、使っている課金モデルの行だけ採用する。

方針を見直すサインは2つです。

- AI ツールやノートブックが複数チームへ広がり、ロール管理だけでは緊急停止と横断監査が追いつかない。データベースの最小権限は残したまま、実行ランナーを足す検討に入る。
- 整備済みビューに閉じたことで探索が滞り、CSV の手動書き出しが始まった。本番と隔離した、匿名化またはサンプリング済みのサンドボックスを別に用意する。

## まとめ

Read-Only ユーザーは更新を止めます。課金、レプリカ負荷、共有資格情報、テナント越境は、読み取りのまま残ります。定型業務は生 SQL を渡さず、探索で生 SQL を許すときだけ、資格情報、データ境界、実行量をデータベース側で必須にします。複数ツールを横断して止める必要がある規模で、ランナーとキルスイッチを上乗せします。文字列フィルタを信頼境界にはしません。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [AIツールをSQLに繋ぐとき「Read-Only権限のDBユーザー」だけでは不十分な4つの理由と5つの防御策](https://zenn.dev/datahashi/articles/1bbe3af5961383)（DataHashi、2026-12-25）
- [Agents & API](https://datahashi.com/agents/)（DataHashi。指標名で問い合わせ、生 SQL を渡さないインターフェース）
- [Hot Standby](https://www.postgresql.org/docs/current/hot-standby.html)（`hot_standby_feedback`、`max_standby_streaming_delay`）
- [Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [CREATE VIEW](https://www.postgresql.org/docs/current/sql-createview.html)（`security_invoker`）
- [Predefined Roles](https://www.postgresql.org/docs/current/predefined-roles.html)（`pg_read_all_data`）
- [Resource Consumption](https://www.postgresql.org/docs/current/runtime-config-resource.html)（`temp_file_limit`）
- [Client Connection Defaults](https://www.postgresql.org/docs/current/runtime-config-client.html)（`statement_timeout`、`default_transaction_read_only`）
- [Estimate and control costs](https://cloud.google.com/bigquery/docs/best-practices-costs)（`maximum_bytes_billed` はオンデマンド向け）
- [Custom quotas](https://cloud.google.com/bigquery/docs/custom-quotas)
- [Managing partitioned tables](https://cloud.google.com/bigquery/docs/managing-partitioned-tables)（`require_partition_filter`）
- [Authorized views](https://cloud.google.com/bigquery/docs/authorized-views)
- [Introduction to row-level security](https://cloud.google.com/bigquery/docs/row-level-security-intro)
- [Snowflake parameters](https://docs.snowflake.com/en/sql-reference/parameters)（`STATEMENT_TIMEOUT_IN_SECONDS`、`QUERY_TAG`）
- [Resource monitors](https://docs.snowflake.com/en/user-guide/resource-monitors)
- [Understanding row access policies](https://docs.snowflake.com/en/user-guide/security-row-intro)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [CVE-2026-85620](https://nvd.nist.gov/vuln/detail/CVE-2026-85620)
- [GHSA-fph8-pg5w-78fv](https://github.com/advisories/GHSA-fph8-pg5w-78fv)（CVE-2026-87911）
- [GHSA-pwr4-hmph-gqgc](https://github.com/advisories/GHSA-pwr4-hmph-gqgc)（CVE-2026-85787）
- [CVE-2026-126196](https://www.cve.org/CVERecord?id=CVE-2026-126196)
- [CVE-2026-126197](https://nvd.nist.gov/vuln/detail/CVE-2026-126197)
- [CVE-2023-2455](https://www.postgresql.org/support/security/CVE-2023-2455/)
- [CVE-2024-10976](https://www.postgresql.org/support/security/CVE-2024-10976/)
- [CVE-2026-14666](https://www.postgresql.org/support/security/CVE-2026-14666/)
