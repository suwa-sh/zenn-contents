---
title: "Aurora PostgreSQLデータベースブランチの仕組みとプレビュー版の制約"
emoji: "🌿"
type: "tech"
topics: ["AWS", "Aurora", "PostgreSQL", "Database"]
published: false
---

2026年12月2日、AWS は Amazon Aurora PostgreSQL の新機能「データベースブランチ（database branch）」をプレビューとして公開しました（[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/)）。本記事は 2026年12月4日時点の AWS 公式ドキュメントおよび公開価格表に基づき、データベースブランチの基本構造、プレビュー版ならではの制約と注意点、既存のクローンや Blue/Green デプロイとの使い分け、そして実務で安全に扱うための運用設計を整理します。

![記事の全体像](/images/aurora-postgresql-publickey1-p10_20261204/overview.png)
*この記事の全体像。以下、順に解説します。*

## Amazon Aurora PostgreSQLのデータベースブランチとは

Amazon Aurora PostgreSQL のデータベースブランチは、既存の Aurora PostgreSQL クラスタのデータを**コピーオンライト（copy-on-write）**で切り出し、読み書き可能な別環境として提供する機能です。コピーオンライトとは、作成直後は親クラスタのデータページをそのまま共有し、ブランチ側で書き込みや更新が発生した差分データだけを別に保持する仕組みです。物理的なフルコピーを行わないため、ストレージ消費を抑えながら別環境を用意できます（[How database branches work](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-how-it-works.html)）。

各ブランチは独自の **Aurora Serverless** コンピュートと、読み書き兼用のエンドポイントを 1 つ持ちます。Aurora Serverless は負荷に応じてコンピュート容量を自動伸縮させ、アクセスがないアイドル時には 0 まで縮小できるサーバーレス実行形態です。ブランチ上で行ったデータの変更は、本番クラスタや他のブランチには影響しません（[Using database branches](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching.html)）。

AWS が公式に想定している利用場面は、開発者や AI コーディングエージェントが、過去の特定時点を指定せずに `available`（利用可能）な状態のクラスタから短命なテスト環境を作成するケースです。操作経路としては AWS マネジメントコンソール、AWS CLI、AWS SDK、および **AWS MCP Server**（AI エージェントなどが Model Context Protocol 経由で AWS 操作を行う公式サーバー）が挙げられています。

### 基本構造と引き継ぐ設定

ブランチは親クラスタのデータページを出発点としながら、変更分のデータ・コンピュート・エンドポイント・有効期限をブランチ側に持つ構造です。

```mermaid
flowchart TD
    cluster["親の Aurora PostgreSQL<br/>クラスタ"]
    pages["作成直後に共有する<br/>データページ"]
    branch["データベースブランチ"]
    compute["ブランチ固有の<br/>Serverless コンピュート"]
    endpoint["ブランチ固有の<br/>読み書きエンドポイント"]
    delta["ブランチ上で<br/>変更されたデータ"]
    inherit["親から引き継ぐ設定<br/>暗号化・ロール・<br/>マスキング・パラメータ"]
    ttl["作成時の TTL<br/>期限到達で自動削除"]
    cluster --> pages
    pages --> branch
    cluster --> inherit
    inherit --> branch
    branch --> compute
    branch --> endpoint
    branch --> delta
    branch --> ttl
```

ブランチが親クラスタから引き継ぐ主な要素と、ブランチ固有の仕様は次のとおりです。

- **ネットワークとセキュリティの継承**: 接続設定（親の VPC とセキュリティグループなど）、保存時および通信時の暗号化、データベースユーザーとロール、および**動的データマスキング**（ストレージ上の実データを変えずにクエリ結果の見え方だけをマスクする機能）の方針を親から継承します。
- **パラメータとエンジンバージョン**: データベースパラメータは作成後も親クラスタの更新に追随します。一方、エンジンバージョンは Aurora が管理し、ブランチ単独では変更できません。なお、親クラスタで後日エンジン更新を行った際にブランチが追随するかについては、制限事項ページに記載がありません。
- **コンピュートとスケーリング**: 親クラスタがプロビジョンド（インスタンスタイプ固定）であっても、ブランチのコンピュートは常に Aurora Serverless となり、インスタンスタイプは選べません。容量の単位は **ACU（Aurora Capacity Unit）** で、最大容量（`MaxCapacity`）は 1〜64 ACU の範囲を 0.5 刻みで指定でき、既定は 16 ACU です。AWS の無料プラン（free plan）では API 上 1〜4 ACU（既定 4 ACU）とされています。アイドル状態から一時停止（0 ACU）へ移行するまでの秒数は 300〜86,400 秒（既定 300 秒）です。最小値の 0 ACU はアイドル時の下限であり、`MaxCapacity` に 0 は指定できません（[BranchScalingConfiguration](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_BranchScalingConfiguration.html)）。
- **有効期限（TTL）**: すべてのブランチには有効期限（TTL: Time to Live）が設定され、期限に達すると Aurora がブランチを自動削除します。クラスタ直下のブランチでは `TtlSeconds` パラメータは任意で、省略時は 86,400 秒（24 時間）、指定する場合は 3,600〜7,776,000 秒（1 時間〜90 日）の範囲で設定します（[CreateBranch](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_CreateBranch.html)）。
- **対象バージョン・リージョン・上限**: 対象は Aurora PostgreSQL 17 以上、プレビュー提供リージョンは米国東部オハイオ（`us-east-2`）、欧州フランクフルト（`eu-central-1`）、アジアパシフィック ムンバイ（`ap-south-1`）の 3 リージョンです（[Branch capabilities, limitations, and quotas](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-limitations.html)）。クラスタあたりの作成上限は AWS Free Tier で 10、それ以外で 50、アカウントあたり 2,000 です。ブランチから子ブランチを作る階層は 1 段までで、削除中のブランチもクラスタ上限にカウントされます。
- **管理 API と料金の枠組み**: 管理アクションは `rds:CreateBranch`（作成）、`rds:DeleteBranch`（削除）、`rds:DescribeBranches`（参照）の 3 つです。作成時の必須引数はブランチ名とソースクラスタであり、過去の特定時点を選ぶ `RestoreToTime` パラメータは `CreateBranch` のリクエストパラメータに存在しません。分岐機能そのものに対する追加料金はなく、ブランチが消費した Serverless コンピュートとブランチ内で変更されたデータに対して、既存の Aurora Serverless 料金体系で課金されます。

## 注意点とプレビュー版の制約

データベースブランチは便利な仕組みですが、2026年12月4日時点ではプレビュー公開であり、運用前提を狭める制約やドキュメント間の食い違いが複数確認されています。導入判断の前に以下の点を押さえておく必要があります。

### プレビュー版としての機能制限

AWS のユーザーガイドは、一般提供（GA）の前に挙動・既定値・上限が変わり得ること、および本番ワークロードへの利用は推奨しないことを明記しています。具体的な制限事項は次のとおりです。

- 単一コンピュート構成であり、リードレプリカを追加できない
- **Multi-AZ フェイルオーバー**（複数のアベイラビリティゾーン間で障害時に自動切り替えを行う機能）がない
- 自動バックアップがなく、**SLA**（稼働率などのサービス品質保証）の対象外である
- プレビュー中は、ブランチ作成後に設定を変更できない
- 入門ドキュメント（[Getting started](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-getting-started.html)）のコンソール手順に「Placeholder: step-by-step console instructions for viewing branches will be added here.」という未完成の文言が残っている
- プレビュー終了日は、分岐関連のユーザーガイド・What's New・Service Terms のいずれにも記載されていない

### 二次報道での表現と一次資料の差分

2026年12月4日の Publickey の記事（[AWS、PostgreSQLのデータベースブランチ機能をプレビュー公開](https://www.publickey1.jp/blog/26/awspostgresql.html)）などでは、ブランチの利点が簡潔に紹介されています。実務で誤解しないためには、一次資料の記載範囲と照らし合わせて限定条件を補う必要があります。

| 二次報道での表現 | 2026年12月4日時点の AWS 公式資料による限定 |
| --- | --- |
| 作成時に見かけ上全く同じデータを持つ | 作成直後にページを共有し物理コピーしない点は記載がある。一方、一貫性の種類（詳細は後述）は未記載。親の後続書き込みが追随するとも書かれていない |
| 作成は非常に迅速 | 公式ガイドも「fast and space-efficient」と定性的に表現するのみで、所要時間の秒数や分の目安は記載がない |
| 独立したサーバレス環境 | コンピュートとエンドポイントはブランチ固有だが、暗号化・ユーザーとロール・VPC・セキュリティグループ・パラメータは親を継承する。コンピュートは 1 つでリードレプリカ不可 |

### 一貫性モデルとドキュメント間の食い違い

データの一貫性と CLI/API 仕様には、公式ドキュメント内で未記載や不整合が見られます。

- **一貫性の種類が未記載**: 分岐のユーザーガイド、`CreateBranch` API リファレンス、What's New の範囲では、ブランチ作成時のスナップショットがトランザクション一貫（整合したトランザクション境界での状態）なのか、クラッシュ一貫（異常終了直後と同等の状態）なのか、また進行中のトランザクションを含むのかが明記されていません。
- **子ブランチの TTL 指定の食い違い**: `CreateBranch` の API 仕様では、親ブランチを指定する `SourceBranchName` と `TtlSeconds` は同時指定できず、子ブランチはソースブランチの期限と同時に削除されるとされています（これは制限事項ページの「子の TTL はソースの残り TTL を超えない」とも整合します）。しかし、入門ドキュメントの CLI 例では `--source-branch-name` と `--ttl-seconds 604800` を同時に渡しています。実際に API 仕様どおり拒否されるかは未検証です。
- **削除・参照 CLI の引数とフィルタ名の食い違い**: 入門ドキュメントでは削除に `aws rds delete-branch --branch-arn <branch-arn>`、参照に `describe-branches --branch-arn` およびフィルタ名 `source-db-cluster-identifier` を記載しています。一方、2026年12月4日時点の CLI リファレンス（[delete-branch](https://docs.aws.amazon.com/cli/latest/reference/rds/delete-branch.html) / [describe-branches](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-branches.html)）に `--branch-arn` オプションはありません。`delete-branch` では `--branch-name`（ARN: AWS のリソース識別子も指定可）と `--db-cluster-identifier` の 2 つが必須です。`describe-branches` でも ARN は `--branch-name` に渡し（ARN 指定時はクラスタ ID 非必須）、正式なフィルタ名は `root-db-cluster-identifier`、`source-branch`、`status` です（[DescribeBranches](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_DescribeBranches.html)）。

### 料金の前提と未記載事項

What's New では「既存の Aurora Serverless 料金」と記載されていますが、一律の単価ではありません。2026年12月4日時点の Amazon RDS 公開 Price List にはブランチ用コンピュートの行（`BranchServerless`、EffectiveDate は 2026-11-01）が存在し、リージョンとストレージ構成（標準構成か、I/O 負荷が高い環境向けの **I/O 最適化（Aurora I/O-Optimized）** 構成か）によって単価が異なります。

| リージョン | 標準構成 | I/O 最適化構成 |
| --- | --- | --- |
| Ohio（`us-east-2`） | 0.12 USD / ACU-Hr | 0.16 USD / ACU-Hr |
| Frankfurt（`eu-central-1`） | 0.14 USD / ACU-Hr | 0.19 USD / ACU-Hr |
| Mumbai（`ap-south-1`） | 0.18 USD / ACU-Hr | 0.24 USD / ACU-Hr |

一般の Aurora 料金ページに例示される $0.12 はバージニア北部（`us-east-1`）の通常 Serverless の計算例であり、プレビュー対象リージョン全体の共通単価ではない点に注意が必要です。また、変更されたデータに対する GB-month などの課金単位は、同じ Price List の `BranchServerless` 行や What's New の記載からは確認できていません。東京（`ap-northeast-1`）とバージニア北部の公開 Price List には、2026年12月4日時点で `BranchServerless` の行がありません（将来の提供を否定するものではありません）。

### AWS MCP Server のツール名と API スロットリング

- **AWS MCP Server での操作**: What's New には「AWS MCP Server で作成できる」とありますが、[AWS MCP Server の公開ツール一覧](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/understanding-mcp-server-tools.html)（`aws___retrieve_skill`、`aws___search_documentation`、`aws___read_documentation`、`aws___list_regions`、`aws___get_regional_availability`、`aws___run_script`、`aws___get_presigned_url`、`aws___get_tasks`）に `CreateBranch` という専用ツールは存在しません。`aws___run_script` を通じて AWS API を実行する形とは両立しますが、専用ツール名を前提に設計しないよう注意が必要です。
- **API スロットリング**: `CreateBranch` 専用のリクエスト上限（RPM）はクォータ表に記載がありません。RDS API 全体ではアカウント・リージョンごとに 1 つのトークンバケットを全アクションで共有しており、既定はバースト 300 リクエスト、補充 12 リクエスト/秒です。超過すると `ThrottlingException`（メッセージ `Rate exceeded`）が返ります（[Request throttling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-api-throttling.html)）。AI エージェントが短時間に多数のブランチを並列作成する場合は、他の RDS API 呼び出しと枠を奪い合う可能性があります。

### 2026年12月4日時点で公式資料から未確認の事項

プレビュー告知から日が浅く（2026年12月4日時点）、以下の挙動は公式資料の記載や公開事例から確認できていません。

- 親クラスタの障害や削除が、データページを共有するブランチの可用性やデータにどこまで影響するか
- ぶら下がるブランチが存在する状態で、ブランチ階層の最上位にある元のクラスタ（ルートクラスタ）を先に削除できるか
- 別アカウントへのブランチ作成を禁止する明文があるか（`CreateBranch` にはソースクラスタ ARN は自アカウントかつ同一リージョンである旨の記載はあるが、クロスアカウント禁止の明文や手順は未確認）
- 2026年12月4日時点で標準サポート中の Aurora PostgreSQL 17.5 で実機ブランチ作成が可能か（リリースカレンダー上、17.4 の標準サポートは 2026-11-30 に終了し、17.5 は 2026-12-31 終了予定）
- IAM データベース認証（IAM ロールやユーザーの権限で DB 接続を認証する仕組み）で、後述するブランチ単位のリソース ID 指定やタグ条件による接続制限が実動作するか

## クローンやBlue/Greenデプロイとの使い分け

Aurora には既存のコピー機能として **CoW クローン**（既存クラスタのボリュームを copy-on-write で複製して別クラスタを作る機能）、**PITR（Point-in-Time Recovery）**（過去の指定時刻の状態へ復元する機能）、および **Blue/Green デプロイ**（本番環境と並行してステージング環境を用意し、検証後に本番を切り替える機能）があります。AWS の選択ガイド（[Choosing among branches, Blue/Green Deployments, and clones](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-choosing.html)）では、用途に応じて次のように整理されています。

| 判断基準 | データベースブランチ | クローン（CoW / PITR） | Blue/Green デプロイ |
| --- | --- | --- | --- |
| 公式の想定用途 | CI/CD や AI エージェントによる短命なテスト | 長期の QA 環境やデータ分析 | メジャーバージョンアップなど本番切替のステージング |
| 基準となる時点 | 時点指定パラメータなし。ソースが `available` であることが条件（一貫性点は未記載） | CoW クローンは `--restore-type copy-on-write` と `--use-latest-restorable-time` を使用。`RestoreToTime` は CoW と同時指定不可のため、指定時刻は full-copy の PITR | 本番切替先の環境として同期 |
| コンピュート | Serverless のみ（本番と構成が異なるため、負荷試験やベンチマーク用途には不向き） | プロビジョンドを選択でき、リードレプリカも追加可能 | 本番切替に合わせた構成 |
| 寿命管理 | 全ブランチに TTL あり（クラスタ直下は 1 時間〜90 日、既定 24 時間。子はソースの残り期限） | 明示的に削除するまで存続 | 切替手続きに従う |
| バックアップ | 自動バックアップなし | 独立したバックアップとアップグレードが可能 | 本番側の手続きに従う |
| 作成上限の一例 | クラスタ 50（Free Tier 10）、アカウント 2,000、子は 1 段まで | 同一ソースの CoW クローンが 15 個ある間、次からは full copy になる | ブランチ枠とは別 |

なお、CoW クローンはドキュメント上で「separate and independent volume（独立した別ボリューム）」と明記されていますが、データベースブランチのドキュメントには同一ボリュームとも別ボリュームとも書かれていません。ブランチをクローンと同じボリューム独立性を持つものとして前提化しないほうが安全です。

また、リージョンとバージョンの条件も明確な境界になります。東京（`ap-northeast-1`）やバージニア北部（`us-east-1`）は Aurora PostgreSQL 自体の提供リージョンですが、2026年12月4日時点でプレビューの 3 リージョン（Ohio・Frankfurt・Mumbai）には含まれていません。入門ドキュメントの例示 ARN に `us-east-1` が書かれていても、提供範囲の根拠にはなりません。PostgreSQL 16 以下も対象外です。

実務で環境を選ぶ際の判断フローは次のようになります。

```mermaid
flowchart TD
    purpose["欲しい環境はどれか"]
    q1["親は Aurora PostgreSQL<br/>17 以上か"]
    q2["リージョンは Ohio・<br/>Frankfurt・Mumbai か"]
    useBranch["クラスタ直下に<br/>TTL 付きのブランチを作る"]
    useClone["最新復元可能時点の長期 QA は<br/>CoW クローンを使う"]
    usePitr["指定した過去時刻の復元は<br/>full-copy の PITR を使う"]
    useBlue["本番切替の予行は<br/>Blue/Green デプロイを使う"]
    skip["このプレビューの<br/>ブランチ元にはしない"]
    purpose -->|"時点を指定しない短命テスト"| q1
    purpose -->|"最新の復元可能時点"| useClone
    purpose -->|"指定した過去時刻"| usePitr
    purpose -->|"本番切替"| useBlue
    q1 -->|"はい"| q2
    q1 -->|"いいえ"| skip
    q2 -->|"はい"| useBranch
    q2 -->|"いいえ"| skip
```

## 権限・時点・破棄・マスキングの運用設計

データベースブランチは、誰が作れるか（権限）、どの状態から作るか（時点）、どう消すか（破棄）、個人情報をどう扱うか（マスキング）を製品側がまとめて強制する仕組みではありません。開発者や AI エージェントへ渡す前に、4 つの領域を個別に設計する必要があります。

### 1. 権限と接続先の分離

- **管理アクションの絞り込み**: 入門ドキュメントは、Aurora のフルアクセス権限を持つロールが分岐アクションを自動で持つと説明しています。実際、AWS マネージドポリシー [AmazonRDSFullAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonRDSFullAccess.html) の JSON には `rds:*` が含まれるため、`rds:CreateBranch`・`rds:DeleteBranch`・`rds:DescribeBranches` の 3 アクションが自動的に許可されます（任意のカスタムロールについては個別に確認が必要です）。公式の [IAM ガイド](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-iam.html) に載っているサンプルポリシーも、最初のステートメントではタグ条件なしでアカウント内クラスタへの作成・削除・参照を許可しています。対象クラスタや実行者の絞り込みは追加設計として組み込む必要があります。
- **IAM データベース認証の例にある食い違い**: 公式の IAM ガイドの散文では「ユーザー名が `br-` で始まる」と読める説明がありますが、同じページのポリシー例にある ARN `arn:aws:rds-db:*:ACCOUNT:dbuser:br-*/*` は、[IAM データベース認証の書式](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.IAMPolicy.html) `dbuser:DbClusterResourceId/db-user-name` に照らすと、スラッシュ前の `br-*` がリソース ID（JavaScript SDK の応答例でも `BranchResourceId` は `br-` 始まり）、スラッシュ後の `*` がデータベースユーザー名に該当します。また、`aws:ResourceTag/branch-owner` を接続条件に付けた場合の実動作は未検証です。なお、管理者権限を持つユーザーは明示的な許可がなくてもクラスタへ接続できる旨が認証ページに記載されています。
- **本番エンドポイントと認証情報の遮断**: ブランチが別のエンドポイントを持つこと自体は、AI エージェントの実行環境から本番ホスト名や本番パスワードを取り除く機能ではありません。本番へ到達でき書き込み権限のある認証情報が環境に残っていれば、エージェントが本番へ直接書き込むリスクが残ります。ブランチ利用時は、エージェントの環境変数や設定にブランチ専用エンドポイントと本番より弱いデータベースロールだけを渡し、本番の接続情報を置かない運用ルールとセットにする必要があります。

### 2. 作成時点の前提と代替手段

ブランチ作成では、ブランチ階層の最上位にあるルートクラスタと、その書き込み担当インスタンス（writer）が `available` である必要があります。子ブランチを作る場合は、さらにソースブランチが `available` であり、自身は子ブランチではなく（1 段制限）、かつ残り TTL が 3,600 秒以上残っていることが条件です。

過去の特定時刻へ戻した環境が必要な場合は、ブランチではなく full-copy の PITR（[RestoreDBClusterToPointInTime](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_RestoreDBClusterToPointInTime.html)）を使います。`RestoreToTime` は `RestoreType=copy-on-write` と同時指定できないためです。最新の復元可能時点から長期の QA 環境を作りたい場合は、CoW クローンを選びます。

### 3. 破棄とライフサイクル管理

既定の TTL は 24 時間、上限は 90 日です。プレビュー中は作成後に設定変更ができないため、TTL を誤って作成したブランチは作り直すしかありません。

- **完了条件に明示的な削除を組み込む**: TTL 任せにせず、テストや CI ジョブの完了時に削除する設計にします。CLI はリファレンスどおり `--branch-name` と `--db-cluster-identifier` の 2 引数を指定します。
- **子ブランチと削除中の枠消費**: 子ブランチが残っている親ブランチは削除できないため、必ず子から先に削除します。また、削除処理中（`deleting`）のブランチもクラスタ上限（50 / Free Tier 10）を消費し続けます。
- **成果物の退避**: ブランチの削除はデータを含めて恒久的に消去され、取り消せません（ソースクラスタや他のブランチには影響しません）。自動バックアップもないため、テスト結果や検証データなど残すべき成果物は、削除や TTL 到達の前に必ずブランチの外へ書き出します。
- **監視すべきステータス**: ブランチの状態には `creating`、`available`、`deleting`、`failed`、`insufficient-capacity`、`incompatible-network` があります。自動化パイプラインでは異常系ステータスを検知してクリーンアップできる構成が望まれます。

### 4. 動的データマスキングと個人情報の扱い

親クラスタの動的データマスキング方針はブランチへ継承されますが、動的データマスキングを実現する **`pg_columnmask` 拡張**の仕様上、個人情報保護の境界を誤解しやすい点が複数あります（[Using dynamic masking](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Security.DynamicMasking.html)）。

- **ストレージ上の実データは変わらない**: 動的マスキングはクエリ実行時の見え方を変えるだけで、ストレージ上の元データはそのまま残ります。書き込み時にもマスクは適用されずそのまま保存されます。
- **バージョン要件とサポート期限**: `pg_columnmask` 拡張本体の対象は Aurora PostgreSQL 16.10 以上および 17.6 以上です（ブランチの公称条件は 17 以上）。さらに、マスク対象ロールでマスク列を `WHERE` 句などの述語に使うための `predicate_allow_list`（未指定だと述語利用がエラーになり、許可した場合はマスク後の値で評価される）は、拡張 1.1 以上かつ Aurora PostgreSQL 16.11 以上または 17.7 以上が必要です（[Dynamic masking procedures](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Security.DynamicMasking.Procedures.html)）。
- **適用外となるケース**: テーブル所有者と **`rds_superuser`**（Aurora PostgreSQL の最上位データベース管理ロール）にはマスキングが掛かりません。拡張導入前から張られているセッションは再接続するまでマスクされず、設定はデータベース単位です。親クラスタにマスキング方針が未設定であれば、ブランチへ継承しても保護は増えません。

したがって、個人情報をストレージ層から切り離す必要がある要件では動的マスキングだけでは不十分です。ブランチを作成する前に静的に匿名化したデータセットを用意し、それをブランチの元にするかを事前に決める必要があります。なお、ブランチ作成が法令上の「複製」に該当するかといった法務判断は AWS の公式文書には記載されていません。

### 導入時の完了条件チェックリストと再評価の基準

プレビュー版のデータベースブランチを検証・開発フローへ組み込む際は、次の 6 項目を完了条件として確認します。

1. `rds:CreateBranch`・`rds:DeleteBranch`・`rds:DescribeBranches` を実行できる IAM 主体を絞り込む（`AmazonRDSFullAccess` のような `rds:*` は分岐操作を含む点に注意）。
2. クラスタ直下の 1 段構成に限定し、実験時間より少し長く 90 日以内の短い TTL を明示する（子ブランチへの TTL 同時指定は、入門例と API 仕様の食い違いが実機確認できるまで使わない）。
3. AI エージェントや検証環境には、ブランチのエンドポイントと本番より弱いデータベースロールだけを渡し、本番のホスト名とパスワードを環境に残さない。
4. 個人情報をストレージから離す必要がある場合は、ブランチ作成前に静的匿名化を済ませる（動的マスキングを使う場合は 17.6 以上・所有者および `rds_superuser` 以外のロール・必要に応じ 17.7 以上と拡張 1.1 の前提を満たす）。
5. 実験完了時の手順に削除を組み込み、CLI では `--branch-name` と `--db-cluster-identifier` を指定する。
6. 自動バックアップと SLA がないため、ブランチ上にしか存在しない成果物は削除や TTL 到達前に外部へ退避する。

なお、一般提供（GA）に向けて「時点指定の作成」「東京を含む提供リージョンの拡大」「作成後の設定変更」「自動バックアップ」のいずれかが追加された場合は、本記事で整理したプレビュー版の境界条件を見直すタイミングになります。

## まとめ

Amazon Aurora PostgreSQL のデータベースブランチは、既存クラスタからコピーオンライトで独立した Serverless 環境を立ち上げられる、短命テスト向けの機能です。2026年12月4日時点のプレビュー版では、対象が Aurora PostgreSQL 17 以上かつ 3 リージョン（Ohio・Frankfurt・Mumbai）に限られ、自動バックアップや Multi-AZ フェイルオーバー、SLA、作成後の設定変更がない点に注意が必要です。

実務では、時点指定が不要な短命の CI/CD や AI エージェント検証に用途を絞り、長期 QA は CoW クローン、指定時刻の復元は full-copy の PITR、本番切替は Blue/Green デプロイと使い分けるのが現実的です。あわせて、IAM 権限の最小化、本番接続情報の分離、TTL 設定と明示的な削除、および個人情報に対する静的匿名化の要否を事前に設計しておくことで、プレビュー版の制約を踏まえた安全な検証運用が可能になります。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [AWS What's New: Announcing database branching for Amazon Aurora PostgreSQL (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/)
- [Using database branches - Amazon Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching.html)
- [How database branches work - Amazon Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-how-it-works.html)
- [Getting started with database branches - Amazon Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-getting-started.html)
- [Branch capabilities, limitations, and quotas - Amazon Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-limitations.html)
- [Choosing among branches, Blue/Green Deployments, and clones - Amazon Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-choosing.html)
- [IAM for database branches - Amazon Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-iam.html)
- [CreateBranch - Amazon RDS API Reference](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_CreateBranch.html)
- [BranchScalingConfiguration - Amazon RDS API Reference](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_BranchScalingConfiguration.html)
- [DescribeBranches - Amazon RDS API Reference](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_DescribeBranches.html)
- [delete-branch - AWS CLI Command Reference](https://docs.aws.amazon.com/cli/latest/reference/rds/delete-branch.html)
- [describe-branches - AWS CLI Command Reference](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-branches.html)
- [RestoreDBClusterToPointInTime - Amazon RDS API Reference](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_RestoreDBClusterToPointInTime.html)
- [Cloning a volume for an Amazon Aurora DB cluster - Amazon Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html)
- [Using dynamic masking with Aurora PostgreSQL - Amazon Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Security.DynamicMasking.html)
- [Dynamic masking procedures - Amazon Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Security.DynamicMasking.Procedures.html)
- [IAM policy for IAM database access - Amazon Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.IAMPolicy.html)
- [AmazonRDSFullAccess - AWS Managed Policy Reference](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonRDSFullAccess.html)
- [Request throttling for the Amazon RDS API - Amazon Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-api-throttling.html)
- [AWS MCP Server tools - AWS Agent Toolkit User Guide](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/understanding-mcp-server-tools.html)
- [Aurora PostgreSQL release calendar](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraPostgreSQLReleaseNotes/aurorapostgresql-release-calendar.html)
- [Amazon RDS Public Price List (Ohio current)](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/us-east-2/index.csv)
- [Amazon RDS Public Price List (Frankfurt current)](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/eu-central-1/index.csv)
- [Amazon RDS Public Price List (Mumbai current)](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/ap-south-1/index.csv)
- [Publickey: AWS、PostgreSQLのデータベースブランチ機能をプレビュー公開（2026年12月4日）](https://www.publickey1.jp/blog/26/awspostgresql.html)
