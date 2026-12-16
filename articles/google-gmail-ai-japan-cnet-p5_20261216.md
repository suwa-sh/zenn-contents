---
title: "Google Workspaceの外部AI接続をGoogle MCPへ寄せる新方針と例外管理"
emoji: "🔐"
type: "tech"
topics: ["GoogleWorkspace", "MCP", "AIAgent", "OAuth", "Security"]
published: false
---

Googleは、GmailやGoogle DriveなどのGoogle Workspaceデータへ外部のAIエージェントがアクセスする際の接続方式として、Google提供のMCPサーバー（Google MCP）または公式CLI（`gwscli`）を指定する方針を打ち出しました。社内で外部SaaSとの接続台帳を管理している担当者にとっては、既存のREST API連携をどう分類し、どの条件なら例外として残せるのかを整理する必要があります。

本記事では、2026年12月16日時点で公開されているGoogleの公式規約・開発者ドキュメント・管理者向けヘルプをもとに、Google MCPの仕組みと利用枠・権限管理の仕様、資料間の差異や未確認事項、そして2027年2月1日の強制日に向けた社内接続台帳の分類・例外管理の実務手順を解説します。なお、対象のMCPサーバーおよび`gwscli`の導入・実行は行わず、公開資料の静的照合にもとづいています。

![記事の全体像](/images/google-gmail-ai-japan-cnet-p5_20261216/overview.png)
*この記事の全体像。以下、順に解説します。*

## Google Workspaceの外部AI接続ルールとGoogle MCPとは

Googleは、外部のAIエージェントがGoogle WorkspaceのGmailやGoogle Driveなどへアクセスするとき、Googleが用意したMCPサーバー（Model Context Protocolにもとづき、AIエージェント向けに操作をツールとして提供し、操作確認などの制御を挟めるサーバー）、またはそのサーバーを呼び出す公式のコマンドラインツール（コマンド名は`gwscli`）を使うよう定めています。

ルールの本体は2026年11月24日に最終更新された[Workspace AI Tools Addendum](https://workspace.google.com/terms/ai-tools/)（追加規約）です。発効と技術的な強制の日付は、開発者向けの[Usage tiers and quotas](https://developers.google.com/workspace/guides/quota-usage-tiers)（利用枠ガイド）に2027年2月1日と記載されています。

接続までの流れでは、開発者がOAuthクライアントをAIエージェント用として申告し、エンドユーザーが同意し、Workspace管理者がそのクライアントを信頼・制限・ブロックで制御する多層の仕組みが用意されています。

### 対象製品とエンドポイント

Googleが指定する接続先の総称は**Google MCP**です。Googleが提供するMCPサーバー、エンドポイント、ツールインターフェースを指し、公式CLIである**Google Workspace CLI（`gwscli`）**も含まれます。`gwscli`は内部でGoogle MCPサーバーを呼び出します。

主なエンドポイントの例は次のとおりです。

- Gmail: `https://gmailmcp.googleapis.com/mcp/v1`
- Drive: `https://drivemcp.googleapis.com/mcp/v1`
- People API: `https://people.googleapis.com/mcp/v1`

対象製品の提供状況は、公式文書によって次のように整理されています。

- 2026年11月24日の[Workspace Updates](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html)が一般提供（GA: Generally Available）として挙げているのは、**Gmail、Drive、Docs、Sheets、Slides、Calendar、Chat、Tasks**の8製品です（Keepは提供予定）。
- 2026年12月15日更新の[設定ガイド](https://developers.google.com/workspace/guides/configure-mcp-servers)では、上記8製品に**People API**を加えた9製品を一般提供とし、**Classroom**と**Universal Search**をDeveloper Preview（Google Workspace Developer Preview Program経由で提供されるプレビュー段階）としています。

### 利用枠（Standard / Scaled）とレート制限

Google WorkspaceのAPIおよびMCPサーバーには、請求アカウント不要の無償区分である**Standard**と、上位の枠を利用する有償区分である**Scaled**の利用枠が設けられています。

- **Standardの日次上限**: 利用枠ガイドが列挙するGAのMCP（8製品）は、1日あたり**5,000リクエスト / プロジェクト / プロダクト**です。Standardでは追加のクォータ引き上げ申請はできません（後述の同一組織の内部利用例外を満たすプロジェクトを除く）。上限に達した場合は、太平洋時間の午前0時（midnight Pacific Time）のリセットまで待機する必要があります。
- **複数リクエストを消費するツール**: 料金ガイド（[Quota pricing](https://developers.google.com/workspace/guides/quota-pricing)）が一般提供ツールの中で複数リクエスト扱いとして挙げているのは2つだけです。Gmailの`list_drafts`と`search_threads`で、日次コストはいずれも10リクエスト相当として計算されます。
- **分次上限（query cost units）**: Gmail MCPの1分あたり上限はリクエスト件数ではなく、操作ごとの重みを示す**query cost units**で管理されます。上限はプロジェクトあたり1,200,000、ユーザーあたりプロジェクトあたり15,000です。`list_drafts`の分次コストは600、`search_threads`は700です。
- **超過時の挙動とエラー扱い**: 分次上限を超過するとHTTP 429 Too Many Requestsが返り、再試行間隔を指数的に延ばして上限で打ち切る**truncated exponential backoff**が推奨されています。一方、HTTP 200で応答しつつ本体に`isError: true`を含む失敗は、Scaledの課金対象には入りませんが、1分あたりの枠とStandardの日次5,000枠には計上されます。このエラーに対する自動バックオフは推奨されていません。

### 開発者の申告・管理者制御・ユーザー確認

外部AIエージェントのアクセス管理は、開発者・エンドユーザー・管理者の3者による設定で構成されます。

1. **開発者によるエージェント用OAuthクライアントの申告**: 開発者はOAuthクライアント設定で「Use this client for an AI-powered agent」を選択します。これは自己申告であり、追加のOAuthスコープは付与されません。従来のユーザー同意とOAuthアプリ検証はそのまま残ります。[OAuth clients for AI agents](https://support.google.com/cloud/answer/15549257)では、人間向けの機能とAIエージェントではクライアントIDを分けること、またWorkspaceの一部MCPはエージェント用クライアントIDで認可された呼び出しのみを受け付けることが案内されています。
2. **管理者によるクライアントID制御**: Workspace管理者は、管理コンソールの`Security > Access and data control > API controls`から、クライアントID単位で**Trusted（信頼）**、**Limited（制限）**、**Specific Google data（特定データのみ許可）**、**Blocked（ブロック）**を設定できます。
3. **MCP / CLI外部エージェント向けの操作確認（ユーザー承認）**: MCPまたは`gwscli`で接続する外部エージェントには、操作の種類に応じた確認ルールが適用されます。設定場所は管理コンソールの`Agents > Agent access management`で、Security administrator権限が必要です。設定は組織部門（OU）または構成グループ（設定の割り当て対象として指定するグループ）単位で行い、反映には最大24時間かかります。

操作確認の4分類と既定値は以下のとおりです。管理者は各分類について、**Allow（許可）**、**Require user approval（ユーザー承認必須）**、**Block（ブロック）**の3つから選択できます。

| 分類 | 対象となる操作の例 | 既定値 |
|---|---|---|
| External collaboration | 組織外への作成、編集、共有（社外メール送信、外部ゲスト招待など） | Require user approval |
| Internal collaboration | 組織内への作成、編集、共有 | Require user approval |
| External data access | 組織外アカウントが所有または共有するファイル・メッセージ・予定の読み取り | Require user approval |
| Internal data access | 組織内アカウントが共有するファイル・メッセージ・予定の読み取り | Allow |

この確認ルールには次の細かい仕様があります。

- **Always allowの保存**: `Require user approval`で「Except when user always allows」を有効にしておくと、ツール・受信者・リソース・所有者の単位で最大90日間の常時許可（Always allow）を保存できます。チェックを外すと毎回確認が求められます。
- **私的操作と削除の扱い**: サインイン中のユーザーのみに影響する私的操作（下書き作成や非公開ファイルの編集）は確認なしで実行されます。ゴミ箱への移動は毎回確認が必要で、外部エージェントによる完全削除はできません。
- **ドメイン全体の委任**: サービスアカウントが組織内ユーザーを装ってアクセスする「ドメイン全体の委任（Domain-wide delegation）」を使っていても、承認が必要なMCPツールを呼び出す場合はユーザー確認が表示されます。
- **監査ログ**: 管理者向けヘルプ（[Control which apps access Google Workspace data](https://knowledge.workspace.google.com/admin/apps/control-which-apps-access-google-workspace-data)）によると、監査ログには`By an agent`、`Agent ID`、`User approved`が記録されます。

### 内部利用の例外・データ保護・Driveのファイル適格性

- **同一組織の内部利用例外**: 同一のGoogle Workspace組織内だけで完結する内部利用は、Google MCPが必須ではありません。所定の条件を満たすプロジェクトでは、REST API、MCP、`gwscli`のいずれかを選択できます。条件の宣誓を行えるのはGoogle Workspaceの特権管理者（Super Admin）です。対象となるGoogle Cloudプロジェクトは組織階層の下にあり、外部オーディエンス（組織外のGoogleアカウントも利用対象とする設定）のOAuth同意画面や外部OAuthクライアントを持たず、内部オーディエンス（同一組織内のアカウントのみを対象とする設定）、サービスアカウント、またはその両方のみで構成し、受信移行（外部サービスからWorkspaceへデータを取り込む用途）を除いてAPIまたはMCPアクセスを第三者サービスと直接共有しないことが求められます。
- **追加規約のデータ取り扱い（条項2）**: 追加規約の条項2では、ユーザーデータを実行中のユーザー認可タスク以外に使用しないこと、追加規約上の定義語であるGoogle Technical Information（技術情報。具体範囲は追加規約本文を参照）を30日を超えて保存しないこと、接続切断または認可取消後にユーザーデータと技術情報を保持しないこと、および学習・ファインチューニング・評価データセット作成・蒸留に使用しないことが定められています。
- **Drive MCPで扱えないファイル**: [Drive MCP server file eligibility](https://developers.google.com/workspace/drive/api/guides/drive-mcp-server-file-eligibility)によると、ダウンロード・コピー＆ペースト・印刷のいずれか1つでも制限する**IRM**（Information Rights Management、権限管理機能。管理者のDLP＝Data Loss Preventionポリシーにより自動付与される場合を含む）が付いた項目はDrive MCPで扱えません。クライアントサイド暗号化、迷惑メール、マルウェアも不適格です。さらに、端末や接続元などの文脈でアクセスを制御する**CAA**（Context-Aware Access）によりクライアント文脈でのダウンロードが遮断される場合や、オフライン・バックグラウンド実行で評価に必要な文脈が無い場合も不適格となります。不適格な項目は検索・一覧の結果から除外され、単体操作を行うと「generative AI contexts」に使用できない旨のエラーが返ります。
- **個人アカウント向けモード**: 個人のGoogleアカウント向けには、設定ガイドとCLIガイドに**personal mode**が用意されています。そのアカウント専用に動くOAuthクライアントを作成し、同じWorkspace MCPサーバーへ接続する方式です。
- **Claudeマーケットプレイスの掲載状況**: 2026年12月16日時点で、Claudeのマーケットプレイスに掲載されている[Gmailコネクタ](https://claude.com/marketplace/connectors/gmail)と[Google Driveコネクタ](https://claude.com/marketplace/connectors/google-drive)は、いずれもMade byがGoogle（`https://cloud.google.com/`）、AddedがMarch 2026と表示され、Connector URLは上記のGmailおよびDriveのGoogle MCPエンドポイントと一致しています。

### 接続と制御の全体構造

外部のAIエージェントがGmailやDriveのデータへ届くまでには、開発者の申告、ユーザーの同意、管理者のクライアント制御、そしてMCP / CLI向けの操作確認という層が存在します。条件を満たす同一組織の内部プロジェクトだけは、MCPとREST APIの双方を選択できます。

```mermaid
flowchart TD
  dev["開発者"]
  user["エンドユーザー"]
  admin["Workspace 管理者"]
  agent["外部の AI エージェント"]
  mcp["Google MCP または<br/>gwscli"]
  rest["Workspace の<br/>REST API"]
  data["Gmail や Drive などの<br/>データ"]
  review["操作の確認<br/>(4分類の承認ルール)"]
  inside["同一組織の<br/>内部プロジェクト"]

  dev -->|"エージェント用クライアントを申告"| agent
  user -->|"OAuth で同意"| agent
  admin -->|"API controls で<br/>信頼・制限・ブロック"| agent
  agent -->|"指定方式"| mcp
  agent -.->|"直接REST<br/>(2027年2月以降は<br/>Standard上限)"| rest
  mcp --> data
  rest --> data
  admin --> review
  review --> mcp
  inside -->|"選択可"| mcp
  inside -->|"選択可"| rest
```

操作の確認（4分類の承認ルール）はMCPまたは`gwscli`で接続する外部エージェントに適用されます。一方、API controlsによるクライアントIDの信頼・制限・ブロックは、クライアントID単位で適用される別レイヤーの制御です。

## 注意点と未確認事項

公式文書と報道記事を突き合わせると、実務の判断で誤解しやすい点や、2026年12月16日時点で公式記述が確認できない事項が複数あります。

### 報道と一次情報のギャップ（マーケットプレイス掲載コネクタ）

[CNET Japanの記事](https://japan.cnet.com/article/35256400/)では、Anthropicの公式マーケットプレイスに新ルールに沿うGoogle製コネクタが掲載されていると報じられています。しかし、2026年12月16日時点でマーケットプレイスページから直接確認できた事実は、製作者がGoogleであることと、Connector URLがGoogleのMCPエンドポイントであることまでです。

ページ上には2026年11月24日の追加規約への適合を示す記載はなく、Anthropicは開発者のツールを制御しておらず意図どおり動くことも検証できないと明記しています。また、掲載日として表示されている「March 2026」は追加規約の最終更新日より前であり、その時点からURLがMCPエンドポイントだったかは確認できていません。

### 2027年2月1日の「強制」の実装と規約適合の違い

開発者向けの利用枠ガイドでは、2027年2月1日について「外部のAIエージェントがREST APIを直接呼び出すと、選択した利用枠にかかわらずStandardの上限に制限される」と説明しています。Workspace Updates、公式ブログ、利用枠ガイドの範囲では、同日にREST呼び出しを一律にHTTPエラーで拒否する旨の記述は見当たりません。

ただし、追加規約の条項1は分類の回避やGoogle MCP要件の迂回を禁じています。したがって、日次5,000リクエストの上限内に収まって応答が返るからといって、規約に適合しているとはみなせません。

### 許可レイヤーの分離と既存REST連携への適用範囲

接続の許可は一枚のスイッチではなく、接続方式の指定（Google）、エージェント申告（開発者）、同意（ユーザー）、クライアントID制御および操作確認（管理者）に分かれています。特に、4分類の操作確認ルールはMCPまたは`gwscli`経由の外部エージェント専用であり、通常のアプリ接続や2027年2月1日以前から残るREST連携にはそのまま適用されません。既存REST連携を止めたい場合は、2027年2月1日を待たずにAPI controlsのBlocked（クライアントIDのブロック）やGoogleサービス単位のアクセス制限を使う仕組みが管理者ヘルプに用意されています。

### 公式文書間の記述差と自己申告値

- **日付と内外区分の記載箇所**: 追加規約の本文自体には「2027年2月1日」という発効日も、外部利用と組織内利用の区別も記載されていません。日付と内部利用例外の説明は、利用枠ガイドが追加規約の内容を要約する形で記載しており、Workspace Updatesや[公式ブログ](https://workspace.google.com/blog/product-announcements/built-for-trust-and-control-new-ai-agent-protections-and-developer-tools-in-google-workspace)（2026年11月25日）は技術的強制日を2027年2月1日としつつ、内外の線引きは利用枠ガイドの方が詳細です。
- **GA製品数の違い**: Workspace Updatesと利用枠ガイドの日次5,000枠は8製品を挙げていますが、設定ガイドはPeople APIを9番目のGAとして含めています。People APIのMCPが日次5,000枠の対象かどうかは、Peopleのクォータ記述に記載がなく未確認です。
- **公式ブログの規模数値**: 公式ブログに記載されている「4 billion users」「13 million organizations」「blocking >99.9% of spam, phishing, and malware」といった数値は提供元の自己申告であり、社内判断の根拠には含めません。

### Scaled課金の出方とDrive検索の欠落

- **Scaledの課金開始と対象**: Scaledの課金開始は**2027年4月1日**です。REST APIは日次の無償枠を超えた成功リクエストから課金されますが、Scaledにおける**Gmail、Calendar、DriveのMCPには日次無償枠がなく、最初の成功（2xx）リクエストから課金**されます。料金ガイドが従量課金の対象として名指ししているのはこの3製品のみであり、Docs、Sheets、Slides、Chat、TasksのMCPは対比上、対象外と読めます。なお、Standardのままでは課金されず上限到達時に絞られるだけであり、Scaledへ移行しても上限が自動で上がるわけではなく別途の引き上げ申請が必要です。
- **Driveの画面とエージェント検索の不一致**: Driveの画面上でユーザーに見えているファイルでも、IRM（ダウンロード禁止だけでなくコピー＆ペースト禁止・印刷禁止を含む）、CAA、クライアントサイド暗号化、迷惑メール、マルウェアのいずれかに該当すると、エージェントの検索結果には現れません。

### 2026年12月16日時点の未確認事項

以下の項目は、公開されている公式資料の範囲では確定できていません。

- Workspace組織外の個人Googleアカウント（`@gmail.com`）が、2027年2月1日のMCP要件の対象に含まれるか（personal modeの手順はあるものの、追加規約に個人アカウントの適用除外規定はなく、内部利用例外も「same Google Workspace organization」に限定されている）
- Google自身のGeminiが、追加規約におけるMCP義務の対象か対象外か
- 日本の個別テナントで、2026年12月16日時点で管理コンソールのエージェント関連項目が出揃っているか（展開期間2週間は過ぎているが、実機テナントでは未確認）
- SLA、リージョン、データ所在地の公式記述（Workspace Updates、利用枠ガイド、管理者ヘルプの本文には記載なし）
- People APIのMCPが日次5,000枠の対象か、および内部例外で申請できるクォータ引き上げ幅の具体数値
- ClaudeマーケットプレイスのConnector URLが2026年3月の掲載当初からMCPエンドポイントだったか
- 本主題に関する既知の脆弱性（CVE）の有無（2026年12月16日時点の脆弱性データベースNVD API 2.0で`Google Workspace MCP`を検索した結果は0件）

## タイムラインと日本テナントへの適用時期

Googleの公式文書に示されているマイルストーンを時系列で整理すると、次のとおりです。

| 日付・時期 | 公式資料に記載されている内容 |
|---|---|
| 2026年5月1日 | 新規Cloudプロジェクトへの基準クォータ適用。既存の活動プロジェクトは2025年11月〜2026年4月のクォータを維持 |
| 2026年11月24日 | Standard / Scaledの開始。GAのMCPはStandardで1日5,000リクエスト/プロジェクト/プロダクト。追加規約の最終更新日。MCP・CLI・管理機能の一般提供を発表 |
| 発表から2週間 | 先行展開のRapid Releaseと段階展開のScheduled Releaseの双方へ、MCP・CLI・エージェントアクセス・ユーザー確認・監査ログ・利用ダッシュボード・Scaled選択を展開 |
| 2027年2月1日 | 利用枠ガイドが示す追加規約の発効およびMCP要件の技術的強制日。外部AIの直接REST呼び出しはStandard上限に制限 |
| 2027年4月1日 | 課金およびクォータの強制開始。ScaledのGmail・Calendar・Drive MCPは最初の成功リクエストから課金 |
| 少なくとも2027年12月まで | Workspace APIの利用額をGoogle Cloud Supportの従量連動の変動料金計算から除外（変更時は90日以上前に通知） |

日本のテナントにおける扱いについては、2026年11月24日のWorkspace Updatesが提供先をすべてのGoogle Workspace顧客と開発者とし、Rapid ReleaseとScheduled Releaseの両方へ2週間で展開すると記しています。2027年2月1日の技術的強制日もリリースチャンネル別の日付設定にはなっていません。

Updates、利用枠ガイド（日本語版系統を含む）、管理者ヘルプのいずれにも、日本・EEA（欧州経済領域）・教育機関・政府機関だけ強制日を後ろ倒しする注記は見当たりませんでした（教育機関向けの別制限はアプリ制御一般にあり、今回の強制日例外ではありません）。したがって、**日本テナントであることを理由に強制日を遅く見積もる前提は避け、管理画面の項目が自社テナントに現れているかを実機で確認する**のが妥当です。

## 社内接続台帳の4区分と例外の残し方

社内の外部SaaS接続台帳を棚卸しする際は、すべてのWorkspace連携を次の4区分に振り分け、例外も含めて必ず台帳の行として残します。

| 区分 | 該当条件 | 台帳に記録する項目 |
|---|---|---|
| A. 指定方式の上にある | Google MCPまたは`gwscli`を使い、エージェント用OAuthクライアントで接続している | 接続先URL、クライアントID、所有者 |
| B. 2027年2月1日前にAへ移せる | 業務に必要な機能がGoogle MCPのツールで足りる | 2027年2月1日前の移行期限、所有者 |
| C. 同一組織の内部例外 | 下述の5条件をすべて満たす | 宣誓した特権管理者、Cloudプロジェクト、例外の根拠 |
| D. 移せない | BもCも満たさない | 期限、所有者、残す理由、期限到来時の移行先（A・C・停止のいずれか） |

### C（同一組織の内部例外）に入れてよい5条件

区分CとしてREST API利用を残せるのは、次の5条件を**すべて同時に満たす場合のみ**です。

1. 利用者が同一のGoogle Workspace組織内にいること
2. Google Workspaceの特権管理者が、第三者はこのプロジェクトでWorkspaceデータへアクセスしないと宣誓すること
3. 対象のGoogle Cloudプロジェクトが、その組織のGoogle Cloud組織階層の下にあること（階層外の「No organization」などに置かれた古いプロジェクトは、先に組織配下へ移す）
4. OAuth設定が内部オーディエンス、サービスアカウント、またはその両方のみであり、外部向け同意画面も外部OAuthクライアントも持たないこと（[Quota dashboard](https://developers.google.com/workspace/guides/quota-dashboard)の記載では、外部クライアントが無ければドメイン全体の委任のみのサービスアカウントもこの条件に入る）
5. 受信移行を除き、APIまたはMCPのアクセスを第三者サービスと直接共有しないこと

### 例外判断で外してはいけない境界線

- **外部AIサービスへのトークン共有はCに入れない**: ChatGPTやClaudeのような外部サービスへトークンやAPIアクセスを渡す連携は「第三者サービスとの直接共有」に該当するため、Cの内部例外として台帳に載せてはいけません。例外が認められるのは受信移行のみであり、自社で利用している製品が受信移行と継続的な外部共有のどちらに当たるかは製品ごとの一次資料と照合して判定します。
- **「Standard上限内だから適合」はDの正当化にならない**: 2027年2月1日以降もStandard上限内であればREST APIから応答が返る可能性はありますが、追加規約は要件の迂回を禁じています。Dの行には「5,000リクエスト以内なので適合」とは書かず、期限・所有者・最終方針（A移行、C化、停止）を明記します。
- **クォータ引き上げと課金の選択**: Cの条件を満たす内部プロジェクトは、Scaledへ切り替えずにプロジェクト単位のクォータ引き上げを申請できる別の無償経路が用意されており、Quota dashboardの記述上はこの利用枠はGoogle Cloudの請求に出ません（引き上げ幅の具体数値は公開本文に記載なし）。一方、日次5,000リクエストを超える外部エージェントはGoogle MCPまたは`gwscli`へ移行したうえでプロジェクト全体をScaledへ切り替える必要があり、2027年4月1日以降はGmail・Calendar・DriveのMCPが最初の成功リクエストから課金される点を台帳の費用欄へ織り込みます。

## 移行前に揃える運用確認と実務チェックリスト

接続方式の載せ替えとあわせて、管理画面の挙動と現場の期待値を事前に突き合わせておかないと、移行直後に業務が止まったり想定外の承認負荷が発生したりします。

### 確認ルールとDriveの可視性ギャップを先に合わせる

- **ユーザー承認（操作確認）の既定値の確認**: 外部エージェントをGoogle MCPへ載せた直後、管理者が設定を変更していなければ「組織内データの読み取り」だけがAllowで、社外送信・組織内の作成共有・組織外データの読み取りはすべてユーザー承認が必要です。Always allow（最大90日）を許可するか、毎回承認にするかを組織部門・グループ単位で決め、反映に最大24時間かかることもスケジュールに組み込みます。
- **既存REST連携の即時遮断手段**: レガシーなREST連携にはこの4分類の承認ルールが掛かりません。2027年2月1日を待たずに非公式REST連携を止めたい場合は、API controlsのBlocked（クライアントIDのブロック）やGoogleサービス単位のアクセス制限で遮断できます。
- **提供予定機能を前提にしない**: 2026年11月25日の公式ブログで挙げられている「Gmailの個別メッセージやDriveの特定ファイルを外部エージェントから遮断する機能」「時間制限付き承認」「ユーザー自身によるアクセス取消機能」は、いずれもcoming soon扱いです。棚卸し時点で利用可能な前提で例外ルールを組んではいけません。
- **DriveのIRM対象を台帳に注記する**: ダウンロード・コピー＆ペースト・印刷のいずれかを止めるIRMやCAAが掛かったファイルは、エージェントの検索結果から静かに除外されます。現場から「DriveにあるはずのファイルがAIに見つからない」という問い合わせが起きないよう、台帳と運用案内に明記しておきます。

### 担当者が次に進める6ステップ

1. 既存のWorkspace連携をA・B・C・Dの4区分へ振り分け、漏れなく社内接続台帳の行にする（Dには必ず期限と所有者を付ける）。
2. 外部SaaSへトークンやAPIアクセスを渡している連携はCから外し、受信移行に該当する候補だけを一次資料と照合する。
3. Bの移行先はGoogle MCPまたは`gwscli`とし、人間向け機能とは別にエージェント用OAuthクライアントを分ける。Claudeマーケットプレイスの掲載コネクタを使う場合は、「March 2026」の追加日ではなく、棚卸し当日のConnector URLが`gmailmcp.googleapis.com`または`drivemcp.googleapis.com`であることを台帳に残す。
4. 移行前に、4分類の承認既定（組織内読み取りのみAllow）とDriveのIRM除外仕様を、利用部門の業務期待と突き合わせる。
5. 日次5,000リクエストを超える外部利用は、Scaled移行と2027年4月1日以降の課金条件（Gmail・Calendar・Drive MCPは初回成功リクエストから課金）を台帳に記録する。
6. 自社の管理コンソール（`API controls`および`Agents > Agent access management`）、Google Cloudプロジェクトの組織階層所属、各連携のOAuthクライアントのエージェント申告有無を実機で点検する。

なお、Googleが追加規約または利用枠ガイドを改定して外部AIの直接REST利用を適合と明記した場合、日本や特定エディション向けに別の強制日を設定した場合、あるいは内部例外の「第三者と直接共有しない」条件から外部SaaSへの継続利用を除外した場合は、上記の方針を見直す必要があります。

## まとめ

Google Workspaceにおける外部AIエージェントの接続は、2027年2月1日に向けてGoogle MCPまたは公式CLI（`gwscli`）へ集約され、開発者のエージェント申告・ユーザー同意・管理者のクライアント制御と4分類の操作確認という多層構造で運用される方針が示されています。

社内接続台帳を持つ担当者は、既存連携を「指定方式済み（A）」「期限前移行（B）」「同一組織の内部例外（C）」「未移行例外（D）」の4区分へ整理し、外部サービスへトークンを渡す連携を内部例外へ混ぜないこと、Standard上限内のREST継続を適合と誤認しないことが実務上の要になります。あわせて、2027年4月1日からのScaled課金ルール、4分類の承認既定、DriveのIRMによる検索除外を事前に現場へ共有し、自社テナントの管理画面を実機確認したうえで移行を進めてください。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Workspace AI Tools Addendum](https://workspace.google.com/terms/ai-tools/)（Last modified: November 24, 2026）
- [Usage tiers and quotas](https://developers.google.com/workspace/guides/quota-usage-tiers)
- [API and MCP server quotas overview](https://developers.google.com/workspace/guides/quota-overview)
- [Quota pricing](https://developers.google.com/workspace/guides/quota-pricing)
- [Quota dashboard](https://developers.google.com/workspace/guides/quota-dashboard)
- [Configure the Google Workspace MCP servers](https://developers.google.com/workspace/guides/configure-mcp-servers)
- [Google Workspace CLI](https://developers.google.com/workspace/guides/workspace-cli)
- [Gmail API and MCP server quotas](https://developers.google.com/workspace/gmail/api/guides/quotas)
- [Drive MCP server file eligibility](https://developers.google.com/workspace/drive/api/guides/drive-mcp-server-file-eligibility)
- [Workspace Updates（2026-11-24）](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html)
- [Google Workspace 公式ブログ（2026-11-25）](https://workspace.google.com/blog/product-announcements/built-for-trust-and-control-new-ai-agent-protections-and-developer-tools-in-google-workspace)
- [OAuth clients for AI agents](https://support.google.com/cloud/answer/15549257)
- [Control which apps access Google Workspace data](https://knowledge.workspace.google.com/admin/apps/control-which-apps-access-google-workspace-data)
- [Claude marketplace: Gmail](https://claude.com/marketplace/connectors/gmail)
- [Claude marketplace: Google Drive](https://claude.com/marketplace/connectors/google-drive)
- [CNET Japan「Google、Gmailなどへの他社AIのアクセスを規制 指定の接続方法を義務化」（2026-12-15）](https://japan.cnet.com/article/35256400/)
