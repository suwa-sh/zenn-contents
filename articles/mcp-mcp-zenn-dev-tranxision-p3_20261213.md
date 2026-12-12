---
title: "社内MCPサーバーの所有者と権限を管理する台帳の設計と運用"
emoji: "📋"
type: "tech"
topics: ["MCP", "OAuth", "Security", "Architecture", "IAM"]
published: false
---

社内で AI エージェントが利用する MCP（Model Context Protocol）サーバーが増え始めると、どのサーバーが誰の責任で動き、どの範囲の操作や本番資格情報へ繋がっているかを把握しにくくなります。

本記事では、[Model Context Protocol 2026-07-28 リビジョン](https://modelcontextprotocol.io/specification/2026-07-28)の認可仕様と拡張仕様、および [社内の MCP サーバーが増えたら、誰が統制するのか](https://zenn.dev/tranxision_miku/articles/mcp-governance-problem) で示された実務上の論点を踏まえ、**所有者と権限の台帳**を中心とした構造・データモデル・構築手順・運用方法を整理します。読み終えることで、社内 MCP サーバーを接続する前に押さえるべき台帳スキーマ、HTTP と stdio の認可境界、ツール単位の許可と監査の設計を自社の環境へ適用できるようになります。

![記事の全体像](/images/mcp-mcp-zenn-dev-tranxision-p3_20261213/overview.png)
*この記事の全体像。以下、順に解説します。*

## 社内MCPの所有者と権限の台帳とは

社内 MCP の所有者と権限の台帳とは、組織が「どの MCP サーバーを、誰の責任で、どの範囲の操作に、どの資格情報で繋いでいるか」を 1 行ずつ記録・管理するための台帳です。たとえば「請求チームが所有し、`list_invoices` だけを許可する。社員は EMA で接続し、上流にはチームの共有鍵を使う」といった単位で 1 行を管理します。MCP（Model Context Protocol）は AI エージェントが外部のツールやデータ源と連携するための標準プロトコルであり、本記事では 2026-07-28 リビジョンを基準とします。

[社内の MCP サーバーが増えたら、誰が統制するのか](https://zenn.dev/tranxision_miku/articles/mcp-governance-problem) では、開発者が個人のクライアントへ MCP サーバーを追加し、それがチームへ広がった結果として誰も全体図を持たない状態を SaaS のシャドー IT と同型の課題として挙げています。MCP サーバー固有の事情として、データの読み取りに留まらず、データベースの更新、チケットの起票、コードの push まで実行できる点があります。エージェントに渡した権限が、そのままエージェントの行動範囲になります。

プロトコル自身はこの台帳を持ちません。2026-07-28 の認可仕様は HTTP トランスポート（Streamable HTTP）向けの任意機能として定義されており、MCP サーバーは OAuth 2.1 のリソースサーバー、MCP クライアントは OAuth クライアント、トークンを発行する主体は認可サーバーとして振る舞います。一方、ローカルプロセスと標準入出力で通信する stdio トランスポートでは、この認可仕様に従わないことが推奨され（SHOULD NOT）、資格情報はプロセス環境から取得します。

ツールが外部環境を変更するかどうかをサーバーが伝える仕組みとして、仕様には `ToolAnnotations`（ツール注釈）という任意のヒントがあります。既定では `readOnlyHint` が `false`、`destructiveHint` が `true` と解釈されます。また、クライアントは信頼できないサーバーから返された注釈をツール利用の判断材料にしてはなりません。そのため、台帳における「読取」か「実行」かの区分は、注釈の自動転記ではなく、人が確認した値で決めます。

組織の入口を企業 IdP（Identity Provider、社員の SSO 認証とポリシー管理を担う基盤）へ寄せる公式拡張として、Enterprise-Managed Authorization（識別子 `io.modelcontextprotocol/enterprise-managed-authorization`、以下 **EMA**）があります。EMA では社員がクライアントへ企業 SSO でサインインし、IdP がポリシーを評価して Identity Assertion JWT Authorization Grant（以下 **ID-JAG**、IdP が発行する JWT 形式の認可グラント）を発行します。クライアントは ID-JAG を MCP 側の認可サーバーへ渡してアクセストークンに交換します。なお、IdP が確認できる範囲はトークン発行までであり、その後の MCP 通信本文そのものは IdP の視野の外にあります。

関連する製品アプローチの例として、tranxision 社の公開製品ページが紹介する [MCP Forge](https://mcp-forge.tranxision.com) があります。OpenAPI 3.0 / 3.1 定義から型付き MCP ツールを生成するソース一式で、購入者の Cloudflare アカウントまたはコンテナ基盤上で稼働させます。1 つのデプロイに複数の社内 API を登録でき、認証・資格情報の構成として共有トークン、接続者ごとの API キー登録を伴う OAuth 2.1、EMA のいずれかを選択できます（EMA は接続の認可方式であり、上流 API の鍵の置き場とは分けて扱います）。

台帳とその周辺の主要要素を整理すると次のとおりです。

| 要素名 | 説明 |
|---|---|
| 台帳 | 導入前に置く、サーバー単位の所有者・操作範囲・資格情報の置き場の記録 |
| MCP サーバー | ツール、リソース、プロンプトを公開するプロセス。HTTP のときは OAuth リソースサーバーになれる |
| MCP クライアント | エージェントホスト（MCP クライアントを内蔵し、ツール呼び出しをモデルへ渡すプロセス）の中でサーバーを呼び出す OAuth クライアント。stdio では環境の資格情報を使う |
| 認可サーバー | HTTP サーバー向けにアクセストークンを発行する主体。MCP サーバーと同居しても別でもよい |
| IdP | EMA において、どの利用者とどのクライアントへどのサーバー向け ID-JAG を発行するかを決める基盤 |
| 上流 API | ツールの実処理先。MCP 用アクセストークンの中継は仕様が禁止する |

## 特徴

所有者と権限の台帳、およびそれを支える MCP 2026-07-28 の認可・拡張仕様の主な特徴は次のとおりです。

- **最小限の台帳列から開始できる**: サーバー名、所有者、読取と実行の別、本番資格情報の有無を最初の列として設計します。[社内の MCP サーバーが増えたら、誰が統制するのか](https://zenn.dev/tranxision_miku/articles/mcp-governance-problem) が整理する 4 つの問いは「入口」「ツール単位の権限」「資格情報の置き場」「監査」です。
- **トランスポートごとに認可境界が分かれる**: 認可はプロトコル全体の必須機能ではありません。HTTP は 2026-07-28 の OAuth 2.1 認可仕様へ寄せ、stdio は環境変数へ寄せます。
- **ツール注釈はヒントに過ぎない**: `ToolAnnotations` の既定値は `readOnlyHint: false`、`destructiveHint: true`、`idempotentHint: false`、`openWorldHint: true`（外部の開かれた対象とやり取りし得ることを示すヒント）です。クライアントは信頼済みサーバー以外の注釈をツール利用の判断材料にしません。
- **トークンの宛先（audience）と上流転送禁止が厳格**: MCP サーバーは、自身を audience（トークンの宛先識別子）とするアクセストークンだけを受理します。他サービス向けトークンの受理や、受け取ったトークンの上流 API への転送（パススルー）は禁止されています。
- **RFC 8707 の `resource` パラメータを明示する**: クライアントは [RFC 8707](https://www.rfc-editor.org/rfc/rfc8707.html) の `resource` パラメータ（利用先リソースの正規 URI）を、認可リクエストとトークンリクエストの両方に付与します。
- **クライアント登録の優先順位が整理された**: 2026-07-28 では Dynamic Client Registration（DCR、動的なクライアント登録を行う RFC 7591 の仕組み）が非推奨になりました。全方式に対応するクライアントの優先順位は、①使える事前登録、②認可サーバーが `client_id_metadata_document_supported` を示すときの Client ID Metadata Documents（URL 上のメタデータ文書でクライアント情報を公開する方式）、③`registration_endpoint` があるときの DCR、④いずれも無い場合の利用者による手入力、の順です。
- **プロトコルレベルのセッションを持たない**: 2026-07-28 ではプロトコルレベルのセッション管理と接続開始時の `initialize` ハンドシェイクが廃止されました。呼び出しをまたぐ状態が必要な場合は、サーバーが発行する状態ハンドル（呼び出し間で状態を引き継ぐ識別子）を通常のツール引数でやり取りします。
- **EMA はメタデータで発見する拡張機能**: EMA はコアの必須フローではなく拡張仕様です。認可サーバーメタデータの `authorization_grant_profiles_supported` に `urn:ietf:params:oauth:grant-profile:id-jag` が含まれることで対応を発見します。なお、仕様の例示レスポンスにある `expires_in: 300` はあくまで例示値であり、固定寿命を仕様が 1 つに定めたものではありません。
- **自社ホスト型ツールのテレメトリ方針**: MCP Forge の公開ページでは、テレメトリ・更新確認・ライセンスの phone-home を外部へ送信せず、呼び出しログもメタデータのみを残すと説明されています。

社内での代表的な置き方を比較すると、台帳の役割が明確になります。

| 置き方 | 誰がサーバーを許可するか | 資格情報の置き場 | 操作範囲の線 | 向く場面 |
|---|---|---|---|---|
| ローカル stdio | 各開発者のクライアント設定 | プロセス環境 | 起動設定・環境の下でサーバーが返すツール | 個人の試行。台帳が無いと組織から見えない |
| リモート HTTP と OAuth 2.1 | 利用者の同意と、サーバーが示す scope | クライアントが保持する、そのサーバー向けトークン | `WWW-Authenticate` の scope とツール実装 | サーバーが単体で公開されるとき |
| EMA | 企業 IdP のポリシー | IdP が発行する ID-JAG を、MCP 認可サーバーがアクセストークンへ交換 | IdP が許可した scope。通信本文は IdP の外 | サーバーごとの OAuth 同意画面を出したくないとき |
| 自社ホストの OpenAPI 変換 | そのデプロイの管理画面と IdP | 共有モードは専用トークン（`endpoint_token`）または EMA で接続し上流は共有鍵、接続者別モードは OAuth 2.1 で接続し上流は本人の鍵（公開ページは環境の外へ出さないと記述） | 公開する OpenAPI operation の選択 | 既存 API を 1 つの管理画面にまとめたいとき |
| 台帳だけ | 台帳の承認者 | 台帳は置き場の種類を記録し、秘密そのものは持たない | 人が宣言した読取 / 実行 | 複数ベンダーが混在し、1 製品の RBAC が組織全体を覆えないとき |

## 構造

ここからは、組織の統制面とプロトコルの実行面を 3 段階の図（システムコンテキスト、コンテナ、コンポーネント）で整理します。

### システムコンテキスト図

組織の登場人物（開発者・承認者・監査人）と、台帳・認証基盤・MCP 実行系との境界を示します。

```mermaid
flowchart LR
  dev["開発者"]
  approver["承認者"]
  auditor["監査人"]
  host["エージェントホスト"]
  ledger["台帳"]
  idp["IdP"]
  authz["認可サーバ"]
  mcp["MCPサーバ"]
  upstream["上流API"]
  dev -->|"登録候補を出す"| ledger
  approver -->|"行を承認する"| ledger
  auditor -->|"行と記録を読む"| ledger
  host -->|"許可された行だけ接続する"| mcp
  host -->|"EMA のとき ID-JAG を得る"| idp
  host -->|"HTTP のとき<br/>アクセストークンを得る"| authz
  mcp -->|"audience を分けた呼び出し"| upstream
  ledger -->|"許可の写し"| host
```

| 要素名 | 説明 |
|---|---|
| 開発者 | サーバー候補を見つける人。台帳の行を提案する |
| 承認者 | 入口を開く人。所有者、操作範囲、本番資格情報の有無を確定する |
| 監査人 | 呼び出しと拒否の記録を読む人。上流の実行権限とは分ける |
| エージェントホスト | MCP クライアントを内蔵し、ツール呼び出しをモデルへ渡すプロセス |
| 台帳 | 組織の許可一覧。プロトコル上のオブジェクトではない |
| IdP | EMA を使うとき、ID-JAG の発行判断を持つ |
| 認可サーバ | HTTP の認可でアクセストークンを発行する。EMA では ID-JAG を交換する側 |
| MCPサーバ | ツールを公開する相手。HTTP ではリソースサーバー |
| 上流API | ツールの実体。MCP 用トークンとは別の資格情報で呼ぶ |

### コンテナ図

組織側の統制面（台帳、認可チョークポイント、資格情報保管、監査記録）と、実行面（MCP クライアント、MCP サーバー、認可サーバー）の責務分担を示します。

```mermaid
flowchart TB
  subgraph org["組織の統制面"]
    ledger["台帳"]
    choke["認可チョークポイント"]
    vault["資格情報保管"]
    audit["監査記録"]
  end
  subgraph runtime["実行面"]
    client["MCPクライアント"]
    server["MCPサーバ"]
    as["認可サーバ"]
  end
  ledger --> choke
  choke --> vault
  choke --> audit
  client --> choke
  choke --> as
  client --> server
  server --> audit
```

| 要素名 | 説明 |
|---|---|
| 台帳 | サーバー名、所有者、操作クラス、資格情報の置き場種別、正規リソース URI |
| 認可チョークポイント | 台帳と一致する接続だけを通す関所。1 デプロイの管理画面でも、IdP のポリシーでもよい |
| 資格情報保管 | 秘密の実体。台帳は種別だけを持つ |
| 監査記録 | いつ、誰が、どのツールを呼んだか、または拒否されたかの記録 |
| MCPクライアント | ホスト内の呼び出し側 |
| MCPサーバ | ツールの公開側 |
| 認可サーバ | Protected Resource Metadata（RFC 9728 の保護リソースメタデータ）が指すトークン発行側 |

### コンポーネント図

保護された HTTP の MCP サーバーへ最初のリクエストがトークン無しで届いてから、認可の発見を経て、台帳に定義したツール単位の許可（`ToolGrant`）と照合し `tools/call` に至るまでの手続きを示します。手順の根拠は [MCP Authorization 仕様（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) です。

```mermaid
flowchart TD
  req["トークン無しの<br/>MCP リクエスト"]
  unauth["401 と<br/>WWW-Authenticate"]
  prm["ヘッダーの<br/>resource_metadata"]
  wellKnown["well-known URI"]
  meta["認可サーバメタデータ"]
  reg["クライアント登録"]
  pkce["PKCE と resource と<br/>iss 記録"]
  code["認可コードと<br/>iss 検証"]
  token["アクセストークン"]
  listTools["tools/list"]
  filterList["ToolGrant で<br/>表示を絞り込む"]
  dropUnknown["未登録名は渡さない"]
  toolCall["tools/call"]
  enforce["ゲートウェイ/サーバで<br/>最新承認と照合"]
  allowCall["実行"]
  denyCall["拒否と監査記録"]
  req --> unauth
  unauth -->|"resource_metadata がある"| prm
  unauth -->|"無いとき"| wellKnown
  prm --> meta
  wellKnown --> meta
  meta --> reg
  reg --> pkce
  pkce --> code
  code --> token
  token --> listTools
  listTools --> filterList
  filterList -->|"台帳にある名前"| toolCall
  filterList -->|"台帳に無い名前"| dropUnknown
  toolCall --> enforce
  enforce -->|"承認済み"| allowCall
  enforce -->|"失効・未承認"| denyCall
```

| 要素名 | 説明 |
|---|---|
| トークン無しの MCP リクエスト | クライアントが保護された HTTP エンドポイントへ最初に送る要求 |
| 401 と WWW-Authenticate | `resource_metadata` と、必要なら `scope` を返す。クライアントは両方の発見経路に対応する |
| ヘッダーの resource_metadata | ヘッダーにあれば、その URL から Protected Resource Metadata を取得する |
| well-known URI | ヘッダーが無いとき。パス付きの well-known、次にルートの well-known を試す |
| 認可サーバメタデータ | RFC 8414 または OpenID Connect Discovery 1.0。クライアントは両方を読める必要がある |
| クライアント登録 | 事前登録、対応表明がある Client ID Metadata Documents、登録エンドポイントがある非推奨の DCR、手入力の順 |
| PKCE と resource と iss 記録 | 認可コード横取り対策（PKCE）の `code_verifier` を issuer と同じ要求記録へ残す。技術的に可能なら `code_challenge_method` は `S256` |
| 認可コードと iss 検証 | RFC 9207 に基づく発行元検証。メタデータが `iss` 対応を宣言しているとき、欠落は拒否する |
| アクセストークン | その MCP サーバー向け。クエリ文字列には載せない |
| tools/list | サーバーが公開中のツール一覧を取得する |
| ToolGrant で表示を絞り込む | 台帳に定義された許可（ToolGrant）に無い名前はホストのモデルへ渡さない |
| 未登録名は渡さない | 新しい名前は未承認の許可として棚卸しへ戻す |
| tools/call | モデルが要求したツール名と引数を送る独立したリクエスト |
| ゲートウェイ/サーバで最新承認と照合 | 現在の承認状態・利用者・対象サーバー・ツール名を照合し、`tools/list` 後の失効も確実に止める |
| 実行 / 拒否と監査記録 | 注釈ではなく台帳の操作クラスと最新の承認状態で可否を決め、許可も拒否も監査へ残す |

## データ

台帳が管理するデータと、プロトコルが扱うオブジェクトを分離してモデル化します。

### 概念モデル

台帳の行とツール許可（ToolGrant）は組織側の統制データであり、プロトコルが返すツールやツール注釈とは独立させます。注釈はサーバーが宣言するヒントであり、台帳の操作クラスを所有しません。

```mermaid
flowchart TB
  subgraph ledgerBox["台帳"]
    row["台帳行"]
    grant["ツール許可"]
  end
  subgraph credBox["資格情報の置き場"]
    placement["置き場種別"]
  end
  subgraph proto["プロトコルオブジェクト"]
    tool["ツール"]
    hint["ツール注釈"]
    token["アクセストークン"]
  end
  subgraph obs["観測"]
    event["監査事象"]
  end
  row --> grant
  row --> placement
  grant --> tool
  tool -->|"ヒント"| hint
  row -->|"利用"| token
  grant --> event
```

| 要素名 | 説明 |
|---|---|
| 台帳行 | 1 つの MCP サーバー登録。所有者を 1 人または 1 チームに寄せる |
| ツール許可 | 行の中のツールごとの読取または実行。サーバー一括の全部入りにしない |
| 置き場種別 | 環境変数、接続者キー、共有トークンなどの配置分類。秘密の値そのものは持たない |
| ツール | `tools/list` が返す名前と入力スキーマ |
| ツール注釈 | `readOnlyHint` ほか。台帳の許可とは別物 |
| アクセストークン | HTTP のとき、そのサーバーの audience に束縛された資格 |
| 監査事象 | 呼び出しまたは拒否。引数を残すかは保管側の設計 |

### 情報モデル

属性のうち、プロトコル仕様が名前を持つもの（`ToolAnnotations` の各ヒントなど）は仕様名を使います。台帳側（`LedgerRow`、`ToolGrant`、`AuditEvent` 等）の属性は本方法論の実装例であり、MCP 仕様の必須フィールドではありません。

```mermaid
classDiagram
  class LedgerRow {
    string ledgerId
    string serverName
    string owner
    string status
    string entryPoint
    string transport
    string canonicalResource
    string command
    string args
    string accessClass
    string credentialScope
    string credentialStorage
    string mcpAuthorization
    boolean productionCredentials
  }
  class ToolGrant {
    string toolName
    string effect
    string source
  }
  class ToolAnnotations {
    string title
    boolean readOnlyHint
    boolean destructiveHint
    boolean idempotentHint
    boolean openWorldHint
  }
  class AccessTokenUse {
    string audience
    string scope
    string headerName
  }
  class AuditEvent {
    string ledgerId
    string serverName
    string actor
    string toolName
    string outcome
    string enforcedBy
    string reason
    string recordedAt
  }
  LedgerRow "1" --> "many" ToolGrant : owns
  ToolGrant "many" --> "0..1" ToolAnnotations : hintOnly
  LedgerRow "1" --> "0..1" AccessTokenUse : uses
  ToolGrant "0..1" --> "many" AuditEvent : matchedBy
```

| 要素名 | 説明 |
|---|---|
| LedgerRow.ledgerId | HTTP・stdio を問わず台帳全体で一意な識別子。グループ割り当てや監査ログの参照キーに使う |
| LedgerRow.serverName | 人が読むサーバー名。`ledgerId` や正規 URI とは別に持つ |
| LedgerRow.status | 実装例の状態。`proposed`、`approved`、`revoked` |
| LedgerRow.entryPoint | この行を通す関所。実装例では `idp` または `admin_ui` |
| LedgerRow.owner | 失効とレビューの責任者 |
| LedgerRow.transport | `stdio` または `http`。認可仕様の適用がここで割れる |
| LedgerRow.canonicalResource | HTTP 行で必須の RFC 8707 resource。例は `https://mcp.example.com/mcp` |
| LedgerRow.command / args | stdio 行で必須の起動コマンドと引数配列。棚卸しで実際のクライアント設定と照合する |
| LedgerRow.accessClass | 行全体の要約。値は `read` または `execute`。`execute` のツールを 1 件でも含むなら `execute` とする |
| LedgerRow.credentialScope | 上流資格情報の共有範囲。実装例では `shared`、`per_user`、`local` |
| LedgerRow.credentialStorage | 上流またはローカル資格情報の保存場所。実装例では `vault`（保管庫）または `env`（環境変数） |
| LedgerRow.mcpAuthorization | MCP 接続の認可方式。HTTP は `oauth`、`ema`、`endpoint_token`、stdio は `none`。上流の鍵とは分ける |
| LedgerRow.productionCredentials | 本番資格情報を伴うなら `true`、伴わないなら `false`（YAML の真偽値） |
| ToolGrant.effect | `read` または `execute`。人がレビューして書く |
| ToolGrant.source | `human_review` または `annotation`。後者だけで許可しない |
| ToolAnnotations | 仕様のヒント。既定は readOnly false、destructive true、idempotent false、openWorld true |
| AccessTokenUse.headerName | 仕様の例はヘッダー名 `Authorization`。`Bearer` は値のスキーム |
| AuditEvent.outcome | `allow` または `deny`。許可だけでなく拒否も記録する。未承認ツール拒否では対応する `ToolGrant` が 0 件になり得る |
| AuditEvent.enforcedBy | 判定した層。実装例では `host_filter`、`gateway`、`mcp_server` |

## 構築方法

ここからのコード例は、MCP 仕様からの引用と、台帳運用の実装例を見出しごとに区別して示します。

### 台帳を先に置く

接続の便利さを確かめる疎通試験より前に、台帳の行を 1 件作成します。次は YAML で台帳行を表現する実装例です。

```yaml
ledgerId: billing-readonly-prod
serverName: billing-readonly
owner: team-finance
status: approved
entryPoint: idp
transport: http
canonicalResource: https://mcp.example.com/mcp
accessClass: read
credentialScope: shared
credentialStorage: vault
mcpAuthorization: ema
productionCredentials: false
tools:
  - toolName: list_invoices
    effect: read
    source: human_review
```

- 所有者は個人名でもチーム名でも構いませんが、空のまま接続試験へ進みません。
- `productionCredentials` が `true` の行は、`transport: stdio` や `credentialStorage: env` のまま承認しません。
- `status: approved` の行では `tools` 配列が空のまま承認しません（申請中の `proposed` や廃止後の `revoked` では空配列を許容します）。fail-closed な照合では空リストは全件拒否となります。
- ツール識別子のキーは情報モデルと揃えて `toolName` とし、MCP の `tools/list` が返す `result.tools[].name` と照合します。

### 置き場を3つに分ける

プロトコル仕様と製品公開仕様を踏まえると、資格情報の保存場所（`credentialStorage`）、共有範囲（`credentialScope`）、接続の認可方式（`mcpAuthorization`）は次の 3 系統で整理します。

| 系統 | 仕様または製品ページの記述 | 台帳の値 |
|---|---|---|
| stdio | 認可仕様には従わず、資格情報は環境から取る | `credentialStorage: env`、`credentialScope: local`、`mcpAuthorization: none` |
| HTTP のサーバー向けトークン | クライアントはそのサーバーの認可サーバーが出したトークン、またはエンドポイント専用トークンを送る | `mcpAuthorization: oauth`、`ema`、または `endpoint_token`（共有モードのエンドポイントトークン） |
| 上流 API の鍵 | 接続者ごとの鍵、共有トークンなどを保管庫や管理画面で保持する | `credentialScope: per_user` または `shared`、`credentialStorage: vault`（環境変数読み出しなら `env`） |

共有の上流鍵を使う場合でも、製品側が呼び出しログへ社員識別子を記録することがあります。本番の行で `shared` を選ぶときは、監査の `actor` をどのログから埋めるかを注記します。たとえば [MCP Forge の OAuth 仕様](https://mcp-forge.tranxision.com/docs/reference/oauth) では、EMA を有効にした共有モードのツール呼び出しはサーバーの共有上流資格情報を使い、社員は `email` または `sub` として `call_logs` に残ると説明されています。

### HTTP サーバーの認可を発見する

保護された HTTP の MCP サーバーが返す 401 レスポンスの仕様例です。

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource",
                         scope="files:read"
```

クライアントは、ヘッダーに `resource_metadata` があればその URL から Protected Resource Metadata を取得します。無ければ、MCP エンドポイントのパスを含む well-known URI、次にルートの well-known URI を試します。仕様は、クライアントがこの両方の発見経路に対応することを MUST としています。

取得した Protected Resource Metadata の `authorization_servers` から認可サーバーを特定し、RFC 8414 と OpenID Connect Discovery 1.0 の両方を読めるようにします。スコープの決定優先順位は次のとおりです。

1. 401 の `scope` があれば、それを現在の操作に必要な集合として扱います。
2. `scope` が無いとき、メタデータの `scopes_supported` を使います。それも無いときは `scope` パラメータを省略します。

クライアントは、チャレンジの `scope` と `scopes_supported` の包含関係を仮定しません。

### ゲートウェイを1箇所に寄せる

権限判定は単一のチョークポイントへ集約し、未登録や判定不能の呼び出しを拒否する fail-closed（安全側へ倒す設計）にします。たとえば [MCP Forge](https://mcp-forge.tranxision.com) は、複数の社内 API を 1 デプロイの管理画面へ登録する構成をとっています。構築時は次の点を満たします。

- 台帳の `canonicalResource` と、実際にクライアントへ配布する URL を一致させます。
- デモ用の公開インスタンス（`https://demo.mcp-forge.tranxision.com/mcp/open-meteo` など）を本番の行へ書きません。公開ページでは、デモの管理画面が読み取り専用であり、上流は読み取り専用の公開 API のみ、レート制限付きで毎日リセットされると案内されています。
- 自社環境に配置する本体が外部へテレメトリを送らない構成の場合、台帳の監査ログも自社環境側で完結して保持します。

### IdP のグループを行へ写す

[EMA 仕様](https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/stable/enterprise-managed-authorization/2026-07-28/enterprise-managed-authorization.mdx) のセキュリティ考慮事項では、engineering グループにはソース管理 MCP の読み取り、marketing グループには社内文書の読み書き、という分け方が例示されています。これを台帳側の設定へ写像する実装例は次のとおりです。

```yaml
groupGrants:
  - idpGroup: engineering
    ledgerId: source-control-prod
    effect: read
  - idpGroup: marketing
    ledgerId: internal-docs-prod
    effect: execute
fallbackRole: none
```

- フォールバックに広い権限を置くと、どのグループにも属さない利用者が実行側へ落ちてしまいます。実装例では `fallbackRole: none` に固定します。
- IdP グループ、個別割り当て、フォールバックの合成や、自分の管理権限を誤って剥がす操作の拒否といった制御は、管理画面を持つ製品側の設計として [社内の MCP サーバーが増えたら、誰が統制するのか](https://zenn.dev/tranxision_miku/articles/mcp-governance-problem) で紹介されています。

### 投入前に行を検査する

台帳ファイルへ新しい行を投入する前に、必須列の欠落や禁止された組み合わせを機械的に検査する実装例です。

```bash
python3 check_ledger.py ledger.yaml
```

`check_ledger.py` は複数文書（`---` 区切り）の台帳ファイルを読み込み、`ledgerId` と HTTP `canonicalResource` の一意性、トランスポート別の必須項目（HTTP は `canonicalResource` と認可方式、stdio は `command` / `args`）、`accessClass` とツール `effect` の整合、本番資格情報の禁止条件を検証します。

```python
import sys
import yaml

required = [
    "ledgerId",
    "serverName",
    "owner",
    "status",
    "entryPoint",
    "transport",
    "accessClass",
    "credentialScope",
    "credentialStorage",
    "mcpAuthorization",
    "productionCredentials",
]
valid_status = ("proposed", "approved", "revoked")
valid_authz = {
    "http": ("oauth", "ema", "endpoint_token"),
    "stdio": ("none",),
}

with open(sys.argv[1], encoding="utf-8") as f:
    docs = [d for d in yaml.safe_load_all(f) if d is not None]

if not docs:
    raise SystemExit("ledger is empty")

seen_ids = set()
seen_resources = set()

for i, doc in enumerate(docs, 1):
    if not isinstance(doc, dict):
        raise SystemExit(f"row {i}: must be a mapping")
    for key in required:
        if key not in doc or doc[key] in ("", None):
            raise SystemExit(f"row {i}: missing {key}")
    if doc["ledgerId"] in seen_ids:
        raise SystemExit(f"row {i}: duplicate ledgerId {doc['ledgerId']}")
    seen_ids.add(doc["ledgerId"])
    if not isinstance(doc["productionCredentials"], bool):
        raise SystemExit(f"row {i}: productionCredentials must be boolean")
    if doc["status"] not in valid_status:
        raise SystemExit(f"row {i}: status is outside the example set")
    transport = doc["transport"]
    if transport not in valid_authz:
        raise SystemExit(f"row {i}: invalid transport")
    if doc["mcpAuthorization"] not in valid_authz[transport]:
        raise SystemExit(f"row {i}: invalid mcpAuthorization for {transport}")
    if transport == "http":
        res = doc.get("canonicalResource")
        if not res:
            raise SystemExit(f"row {i}: http row requires canonicalResource")
        if res in seen_resources:
            raise SystemExit(f"row {i}: duplicate canonicalResource {res}")
        seen_resources.add(res)
    if transport == "stdio":
        if not doc.get("command") or not isinstance(doc.get("args"), list):
            raise SystemExit(f"row {i}: stdio row requires command and args list")
    if doc["productionCredentials"] and (
        transport == "stdio" or doc["credentialStorage"] == "env"
    ):
        raise SystemExit(f"row {i}: production credentials forbidden on stdio/env")
    tools = doc.get("tools", [])
    if not isinstance(tools, list):
        raise SystemExit(f"row {i}: tools must be a list")
    if doc["status"] == "approved" and not tools:
        raise SystemExit(f"row {i}: approved row requires at least one tool")
    for t in tools:
        if not isinstance(t, dict) or not t.get("toolName"):
            raise SystemExit(f"row {i}: tool entry missing toolName")
        if t.get("effect") not in ("read", "execute"):
            raise SystemExit(f"row {i}: invalid tool effect")
        if doc["accessClass"] == "read" and t["effect"] == "execute":
            raise SystemExit(f"row {i}: read row cannot include execute tool")
        if doc["status"] == "approved" and t.get("source") != "human_review":
            raise SystemExit(f"row {i}: approved tool requires human_review")

print(f"ok ({len(docs)} rows)")
```

PyYAML が入っていない環境では、同等のキー検証を別のパーサーや CI スクリプトで代替します。後述の棚卸し手順では、このファイル内の `status: approved` を参照します。

## 利用方法

台帳を置いたあと、承認・ツール公開・資格情報モード選択・監査・段階的昇格をどう進めるかを整理します。

### 行を登録する

承認者は、候補となるサーバーのツール一覧を確認したあとで行を承認します。クライアントの設定ファイルへ URL を記述する作業は、行の `status` が `approved` になったあとに行います。実装例の状態遷移は `proposed` → `approved` → `revoked` です。

```yaml
serverName: billing-readonly
status: approved
approvedBy: owner-finance
canonicalResource: https://mcp.example.com/mcp
```

### 読取と実行を人が宣言する

MCP 仕様のツールオブジェクト（`tools/list` の `result.tools[]` 要素）は、必須の `name` と `inputSchema` に加えて、任意の注釈（`annotations`）を持てます。ただし `annotations` の値はあくまでヒントです。

```json
{
  "name": "list_invoices",
  "inputSchema": {
    "type": "object",
    "properties": {
      "customerId": {
        "type": "string"
      }
    },
    "required": ["customerId"]
  },
  "annotations": {
    "readOnlyHint": true,
    "destructiveHint": false,
    "idempotentHint": true,
    "openWorldHint": false
  }
}
```

- 台帳の `effect: read` は、この JSON の値を写した印ではありません。レビュー担当者が、実装上外部環境を変更しないことを確認した印です。
- 注釈が欠けているツールは、既定の解釈では読み取り専用になりません（`readOnlyHint` の既定は `false`、`destructiveHint` の既定は `true`）。
- クライアントは、信頼済みサーバー以外の注釈で実行可否を判断しません。

### ツール単位で公開する

サーバーが公開しているツール一覧の取得には `tools/list` を使います。2026-07-28 の [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) では各リクエストに `Mcp-Method` ヘッダーが必須です。`Mcp-Name` ヘッダーは `tools/call` のように対象名を持つリクエストに限られるため、`tools/list` には付けません。`_meta` にはプロトコル版とクライアント能力を載せます。

```http
POST /mcp HTTP/1.1
Host: mcp.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/list

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

返却された `result.tools[].name` のうち、台帳の `ToolGrant.toolName` に含まれないものはホストのモデルへ渡しません。ただし、`tools/list` の表示絞り込みだけでは一覧取得後に承認を取り消したケースを防げないため、`tools/call` を受けるゲートウェイまたはサーバー側でも、現在の承認状態・利用者・対象サーバー・ツール名を毎回照合してアクセス制御を実施します。たとえば MCP Forge では OpenAPI の operation のうち公開したいものだけを選べるため、その選定結果を台帳の `ToolGrant.toolName` と一致させます。

### 資格情報モードを選ぶ

EMA を使う場合、クライアントはまず IdP へトークン交換（[RFC 8693](https://datatracker.ietf.org/doc/html/rfc8693)）を送信して ID-JAG を取得します。次は拡張仕様の例から秘密の値を除いた形です。`audience` にはリソース認可サーバーの issuer、`resource` を付ける場合は MCP サーバーのリソース識別子、`subject_token` には交換対象の ID トークンを指定します。SSO でクライアント認証を求めた IdP は、この交換でも同じ認証を求めます。

```http
POST /oauth2/token HTTP/1.1
Host: acme.idp.example
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&requested_token_type=urn:ietf:params:oauth:token-type:id-jag
&audience=https://auth.chat.example/
&resource=https://mcp.chat.example/
&scope=chat.read+chat.history
&subject_token=<id_token>
&subject_token_type=urn:ietf:params:oauth:token-type:id_token
&client_id=<client_id>
&client_secret=<redacted>
```

続けて、取得した ID-JAG をリソース認可サーバーへ渡し、JWT Bearer Grant（[RFC 7523](https://datatracker.ietf.org/doc/html/rfc7523)）でアクセストークンに交換します。

```http
POST /oauth2/token HTTP/1.1
Host: auth.chat.example
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer
&assertion=eyJhbGciOiJIUzI1NiIsI...
&client_id=https://client.example.com/client.json
```

発行されたアクセストークンの audience は、ID-JAG の `resource` が示す MCP サーバーに制限されます。ID-JAG 自体は MCP サーバーへ直接送信しません。

上流 API に対する資格情報として接続者ごとの API キーを使うモード（同意画面で本人のキーを登録する経路）や、共有トークンモードを選ぶ場合は、台帳の `credentialScope` を `per_user` または `shared`、`credentialStorage` を `vault` などに揃えます。

### 呼び出しを記録する

監査の観点では「いつ、誰が、どのツールを、何の引数で呼んだか」と「拒否された呼び出し」の追跡が重要になります。一方、公開製品の中にはメタデータのみを記録し、引数全文を常設保存しない設計もあります。次は台帳方式における監査レコードの実装例です。

```json
{
  "ledgerId": "billing-readonly-prod",
  "serverName": "billing-readonly",
  "actor": "user@example.com",
  "toolName": "list_invoices",
  "outcome": "allow",
  "enforcedBy": "gateway",
  "reason": "matched_tool_grant",
  "argumentKeys": ["customerId"],
  "recordedAt": "2026-12-13T00:00:00Z"
}
```

- `ledgerId` と `serverName`、`enforcedBy`（`host_filter` / `gateway` / `mcp_server`）、`reason`（許可時は `matched_tool_grant`、未承認ツール拒否時は `unapproved_tool` など）を含めることで、複数サーバーのログを集約したあとでも、どの台帳行でどの層が許可または拒否したかを追跡できます。
- `argumentKeys` は引数の名前だけを残す実装例です。引数の値まで保存する場合は、資格情報や個人情報が混入する前提で別の保管期限とアクセス制御を設計します。
- 拒否された呼び出しも同じスキーマで `outcome` を `deny` として残します。
- EMA の IdP ログが記録するのはトークン発行までです。どのツールが呼ばれたかは MCP サーバー側またはゲートウェイ側の監査ログへ残します。

### 権限不足を段階的に上げる

既にトークンを持っていても、特定の操作に対して scope が不足している場合、サーバーは `403 Forbidden` を返します。仕様の例は次のとおりです。

```http
HTTP/1.1 403 Forbidden
WWW-Authenticate: Bearer error="insufficient_scope",
                         scope="files:write",
                         resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource",
                         error_description="File write permission required for this operation"
```

クライアントは、これまでに要求した scope と今回のチャレンジに含まれる scope の和で再認可します。サーバーは、その操作に必要な scope を 1 回のチャレンジへまとめることが推奨されます（SHOULD）。再試行は数回で打ち切ります。呼び出されたツールの `ToolGrant.effect` が `read` の場合、`files:write` のような書き込み権限への昇格をホスト側が自動で開始しないようにします。

## 運用

台帳を一度作って終わりにせず、棚卸し・失効・監査確認・複数製品混在・ツール定義変更の検知を継続します。

### 定期的に棚卸しする

週次などで、実稼働しているクライアント設定と台帳の差分を確認します。次は台帳から承認済みリソース URI を抜き出す実装例です。

```bash
python3 -c 'import sys,yaml
for doc in yaml.safe_load_all(open(sys.argv[1], encoding="utf-8")):
    if isinstance(doc, dict) and doc.get("status") == "approved":
        if doc["transport"] == "http":
            target = doc["canonicalResource"]
        else:
            target = " ".join([doc["command"], *doc.get("args", [])])
        print(doc["ledgerId"], doc["transport"], target, sep="\t")' ledger.yaml
```

- HTTP の行は `canonicalResource`、stdio の行は `command` と `args` を結合した実際の起動コマンドでクライアント設定と突き合わせます（同じ `npx` でもパッケージ名やバージョンが変われば再承認対象として検知できます）。
- クライアント設定にあり台帳に無い URL や起動コマンドは未承認の入口です。接続を外してから申請・承認プロセスへ回します。
- 台帳にありクライアント設定に無い行は退役候補です。所有者に確認してから `revoked` にします。
- `tools/list` はページ分割される場合があるため、利用者・権限の条件を揃えて `nextCursor` が無くなるまで全ページを取得して突き合わせます。増えたツール名は未承認の `ToolGrant` として扱い、レビューが終わるまでモデルへ渡しません。

### 失効する

失効は「利用者単位の停止（退職・異動）」と「サーバー単位の廃止（組織全体での利用停止）」を分けて扱います。

- **利用者単位の失効（退職・異動）**: EMA 構成では IdP 側で対象利用者の無効化やグループ割り当て解除を行います。次のトークン交換から新しいアクセストークン発行が止まりますが、既にクライアントが保持しているアクセストークンの残り寿命（たとえば最大 1 時間）の間は有効なまま残り得る点に注意します。共有サーバー自体の台帳行は閉じません。
- **サーバー単位の失効（廃止・利用停止）**: サーバー自体を組織全体で止める場合は、台帳の既存行（同一 `ledgerId`）を重複追記せず、`status: revoked` に更新します。

```yaml
ledgerId: billing-readonly-prod
serverName: billing-readonly
status: revoked
revokedAt: "2026-12-13"
```

stdio の行にはトークン交換が存在しません。接続を止めるには、環境変数とクライアント設定の削除に加えて、起動済みプロセスを停止します。資格情報自体の失効には、発行元でのトークン失効、API キーの無効化、または共有鍵のローテーションを行います。

### 監査の読み方を固定する

監査ログ（JSONL の実装例）から拒否された呼び出しだけを抽出するコマンド例です。

```bash
jq -c 'select(.outcome=="deny") | {ledgerId,serverName,actor,toolName,enforcedBy,reason,recordedAt}' audit.jsonl
```

- `actor` が空の行は、共有トークンまたはローカル stdio で動いている可能性が高いです。`ledgerId` から台帳の `credentialScope`・`credentialStorage` と突き合わせます。
- `enforcedBy` が `host_filter` の拒否はホスト側のフィルタが先に遮断した記録、`gateway` や `mcp_server` の拒否は呼び出し到達時に 403 や未承認（`reason: "unapproved_tool"` など）で遮断した記録として区別します。
- 主体名の追跡可否は台帳の `credentialScope` と `mcpAuthorization` を併せて確認します。仕様が禁止しているのは MCP クライアントから受け取ったトークンを上流へ再送することであり、共有の上流鍵や接続者自身の上流鍵を使う構成自体はトークン中継には該当しません。

### 複数製品が混在するとき

1 つのゲートウェイ製品配下の権限管理はその配下で完結しますが、社内には別ベンダーや自前の MCP サーバーも混在します。別ベンダーのサーバーも同じ台帳ファイルへ別の行として追加します。

- 行の `canonicalResource` を製品をまたいで一意に保ちます。
- 認可チョークポイントが複数ある場合、監査事象の出力先を 1 つの保管先へ集約・複製します。
- 行動予算（呼び出し回数やトークン消費の上限）は、2026-07-28 のコア仕様にも EMA 拡張にも含まれません。予算制御を置く場合は台帳の外側の制御層で実装します。

### ツール定義の変化を見る

一度承認したサーバーでも、後からツール名や説明文が書き換わり、モデルへ意図しない操作を誘導する問題（Rug-Pull、ツール定義の改竄）が起き得ます。運用の実装例として、公開中のツール名と説明文のダイジェストを控えて差分を検知します。

```json
{
  "toolName": "list_invoices",
  "descriptionDigest": "sha256:example"
}
```

ダイジェストが変わったツールは、注釈が `readOnlyHint: true` のままでも再レビュー対象にします。説明文はモデルへの指示面になり得るため、権限の本体はあくまで `ToolGrant` の `effect` 側に残します。

## ベストプラクティス

### 便利さの確認は台帳の後にする

- 疎通試験の前に、所有者、操作クラス、本番資格情報の有無を台帳へ埋めます。
- デモ用エンドポイントは本番の行へ昇格させません。
- サーバー名の重複は正規 URI（`canonicalResource`）で解消します。

### 注釈を権限にしない

- `readOnlyHint` が `true` でも、`ToolGrant` が `execute` なら実行側として扱います。
- 注釈が無いツールは破壊的更新の既定側に置き、人が読取と確認するまで実行許可を出しません。
- 信頼の境界は「そのサーバーを台帳で承認したか」に置きます。

### トークンを中継しない

- MCP サーバーは、自分向けに発行されたトークンだけを受理します。
- 上流 API には、上流の認可サーバーが発行した別の資格情報を使います。
- クライアントは、別の資源向けトークンを MCP サーバーへ送信しません。
- クエリ文字列にアクセストークンを含めません。

### 拒否も残す

- サーバーが返した 403 と、ホストが `ToolGrant` で止めた呼び出しを、同じ監査スキーマで残します。
- 引数は値ではなく鍵名（`argumentKeys`）から始め、値を残す場合は別の保管期限とアクセス制御を設けます。
- EMA を有効にしても、IdP のログだけでツール監査を完了扱いにしません。

### 広いフォールバックを置かない

- グループ未一致の利用者を Viewer や実行ロールへ落とすフォールバックは置かず、台帳の設計例では `none` にします。
- 管理画面を持つ製品で「自分の管理権限を外してロックアウトする操作を拒否する」制御があるように、台帳運用でも承認者がゼロ人にならない体制と対にします。
- Dynamic Client Registration（DCR）を残すプロキシでは、第三者 API への静的クライアント ID と同意クッキーの組み合わせによって confused deputy（混乱した代理人、中継側が別クライアントの代理として誤って権限を行使してしまう脆弱性）が成立し得ます。2026-07-28 でも、DCR を残す場合はクライアントごとの同意を先に取得します。

## 注意点

公開資料や記事の記述と、プロトコル仕様・公開製品ドキュメントの実態との間には、導入判断に影響する差異があります。

| 対象 | 資料や一般的な印象 | 仕様・公開ドキュメントの実態 | 読者への影響 |
|---|---|---|---|
| 権限カタログの件数 | [解説記事](https://zenn.dev/tranxision_miku/articles/mcp-governance-problem)では、13 のリソースと 27 の権限、既定ロール Admin / Editor / Viewer / Auditor を実装したと記述 | [MCP Forge の公開トップページ](https://mcp-forge.tranxision.com)にはこの件数とロール名の記載がない。公開機能は OpenAPI 変換、OAuth 2.1、EMA、管理画面、メタデータのみのログ | 件数とロール名は記事の記述であり、公開製品トップページの仕様表としてはそのまま引用できない |
| 失効のタイミング | 日本語の製品ページでは、IdP で退職・権限変更すれば即座に利用停止と記述 | 同ページの英語表記は "Offboarding in your IdP stops access on the next token exchange"。[OAuth 仕様ページ](https://mcp-forge.tranxision.com/docs/reference/oauth)では EMA のアクセストークン寿命を 1 時間（リフレッシュ無し）、通常 OAuth を 1 時間（リフレッシュ 30 日）と記述 | 「即座」と「次のトークン交換」は同一時刻ではない。EMA でも発行済みトークンは最大 1 時間有効なまま残り得る |
| 監査の中身 | 誰がどのツールを何の引数で呼んだかを問う文脈が多い | MCP Forge のトップは metadata-only と記述。機能ガイドでは通常呼び出しで引数と応答本文を保存せず、管理者が有効にした期間限定デバッグ記録のみが資格情報を除いた引数を一時保存する | 通常ログに引数の値は残らない。デバッグ記録を常設監査と同一視しない |
| EMA と上流の鍵 | 認証の選択肢として EMA が並ぶため、上流も個人鍵に見えやすい | MCP Forge の OAuth 文書では、EMA は共有モードの任意機能であり、ツール呼び出しはサーバーの共有上流資格情報を使う | 接続認可と上流の鍵を 1 列に混ぜると誤解される。接続の認可（`mcpAuthorization`）と上流の鍵の共有範囲・保存場所（`credentialScope` / `credentialStorage`）を分ける |
| ツール注釈 | 画面上は読み取り専用に見えることがある | `readOnlyHint` 既定は `false`、`destructiveHint` 既定は `true`。クライアントは信頼できないサーバーの注釈を判断に使ってはならない | 「読むだけに見える」は台帳の読取行の根拠にならない |
| 認可の必須度 | 組織運用では認可が必須に見える | 仕様は Authorization を OPTIONAL とし、stdio はこの認可仕様に従わないことが推奨される | 台帳の `transport` を見ずに OAuth 手順を一律適用すると、stdio の環境変数が統制外に残る |
| EMA の視野 | IdP でサーバー利用全体を見られるように見える | [EMA 仕様 7.2](https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/stable/enterprise-managed-authorization/2026-07-28/enterprise-managed-authorization.mdx#72-scope-of-enterprise-visibility-and-policy-enforcement) は、IdP の視野がトークン発行までで、MCP の通信本文には及ばないと明記 | ツール引数の監査を IdP ログだけで満たしたことにしない |
| セッション | 接続単位で「誰が繋いでいるか」を追えるように見える | 2026-07-28 でプロトコルセッションとセッション識別ヘッダー `Mcp-Session-Id`、接続初期化の `initialize` は削除された | 台帳の主キーをセッション ID にしない。サーバー発行の状態ハンドルを認証の代わりにしない |
| 同名の別プロジェクト | 検索語「MCP Forge」は複数ヒットする | `achetronic/mcp-forge` は Go 製のサーバー雛形であり、tranxision 社の製品とは別物 | 導入手順や前提を取り違えない |
| ID-JAG の寿命 | 300 秒が仕様上の固定値のように紹介されることがある | 拡張仕様の例示レスポンスが `expires_in: 300` であり、必須の固定値とは書かれていない | 300 秒を保証寿命として台帳へ固定記載しない |
| DCR（Dynamic Client Registration） | 旧手順書では DCR が標準手順になっている | 2026-07-28 で DCR は非推奨。事前登録、対応表明がある Client ID Metadata Documents、登録エンドポイントがある DCR、手入力の順。confused deputy のリスクが残る | 使える事前登録を優先し、無いときに Client ID Metadata Documents を使う |
| コアの同意と EMA | EMA を入れれば同意の設計が不要に見える | 仕様の原則はツール呼び出し前の利用者同意をホストに求める。EMA が省くのはサーバーごとの OAuth 同意画面のみ | 台帳には接続を許可する主体と、ホストがツール実行の同意をどう得るかを分けて記録する |

## トラブルシューティング

実際に台帳運用と MCP 接続を動かす場面で起きやすい症状と対処を整理します。

- 認証の発見に失敗する症状 → 「401 が続く」
- 権限不足のエラー → 「403 insufficient_scope になる」
- 読み取り想定で更新が走る症状 → 「読取に見えて更新が走る」
- 監査に実行者が出ない症状 → 「監査に人が残らない」
- 同意画面が想定どおりに出ない症状 → 「同意画面が飛ばされる」

### 401 が続く

| 症状 | 原因 | 対処 |
|---|---|---|
| 接続のたびに 401 になる | `resource` が正規 URI と違う、またはトークンの audience がそのサーバーを含まない | 台帳の `canonicalResource` と認可リクエストの `resource` を、フラグメント無しの絶対 URI で揃える |
| メタデータ取得先が内網やクラウドのメタデータ IP になる | 悪意あるサーバーが `resource_metadata` に私的アドレスを入れている | OAuth 関連 URL は HTTPS を基本とする（平文 HTTP のループバックはローカル開発で明示したときのみ）。私的 IPv4、ループバック、リンクローカル `169.254.0.0/16`、私的 IPv6 を拒否対象にする |
| stdio サーバーで OAuth 発見を始める | トランスポートの取り違え | 台帳が `stdio` の行は環境変数を確認し、HTTP 認可仕様の 401 手順へ進まない |

### 403 insufficient_scope になる

| 症状 | 原因 | 対処 |
|---|---|---|
| 読み取りの直後に書き込みツールだけ 403 | サーバーが操作ごとの scope をチャレンジしている | チャレンジの scope を一度に受け取り、既存 scope との和で再認可する。台帳が `read` の行は昇格を自動実行しない |
| 何度も同意画面が出る | scope を 1 つずつ要求している | サーバー側は、その操作に必要な scope を 1 つの `WWW-Authenticate` にまとめる |
| `scopes_supported` だけを見て scope を決めた | チャレンジとの包含関係を仮定した | 現在の 401 / 403 レスポンスに含まれる `scope` を優先する |

### 読取に見えて更新が走る

| 症状 | 原因 | 対処 |
|---|---|---|
| 注釈は `readOnlyHint: true` なのに上流が更新される | 注釈はヒントに過ぎず、サーバーが信頼境界の外にある | `ToolGrant` を `execute` に直し、本番資格情報の行なら一旦 `revoked` にする |
| 注釈自体が無い | 既定の `readOnlyHint` は `false`、`destructiveHint` は `true` | 未レビューのツールをホストのツール一覧から外す |
| 状態ハンドルだけで他人の処理が進む | サーバーがハンドル所持を認証の代わりにしている | ハンドルを検証済みトークンの利用者 ID に束縛する（仕様は `<user_id>:<handle>` の例を示す） |

### 監査に人が残らない

| 症状 | 原因 | 対処 |
|---|---|---|
| ログの主体がサーバー自身だけ | 共有の上流鍵で、社員識別子を別ログへ残していない | 台帳の `credentialScope` と `mcpAuthorization` を照合し、`actor` の出所を決める。MCP クライアントのトークンを上流へ再送している実装は止める |
| IdP には発行記録があり、ツール名が無い | EMA の視野がトークン発行まで | MCP サーバー側またはゲートウェイ側の監査ログを別途残す |
| 引数が空 | 製品がメタデータのみを保存している | 鍵名（`argumentKeys`）だけ残す実装に切り替えるか、値の保管設計を明示的に追加する |

### 同意画面が飛ばされる

| 症状 | 原因 | 対処 |
|---|---|---|
| 第三者 API の同意が 2 回目から出ない | 静的クライアント ID の同意クッキーと、DCR の組み合わせによる confused deputy | プロキシ側でクライアントごとの同意を先に取得し、`redirect_uri` は完全一致で検証する |
| 社員にサーバーごとの OAuth 同意が出ない | EMA がポリシー許可後にその同意画面を省く仕様 | 接続の許可は台帳と IdP に残し、ツール実行前のホスト側同意は別に残す |
| ローカルサーバーの起動コマンドを確認できない | ワンクリック設定がコマンド全文を表示していない | クライアントは実行するコマンドを省略せず表示し、明示の承認を取る（仕様のローカルサーバー節が求める要件） |

## まとめ

社内の MCP サーバーが増えたときに先に置くべきものは、個別の接続設定ではなく、**サーバー単位の所有者・操作範囲（ツール単位の `ToolGrant`）・資格情報の置き場・本番資格情報の有無を管理する台帳**です。

MCP 2026-07-28 は HTTP 向けの OAuth 2.1 認可と EMA 拡張を提供しますが、stdio は対象外であり、`ToolAnnotations` もヒントに留まります。また、EMA を使っても IdP の視野はトークン発行までであり、ツール呼び出しの監査はサーバーやゲートウェイ側で補う必要があります。疎通試験の前に台帳の行を起こし、接続認可と上流の鍵を分離し、許可と拒否の双方を記録する運用へ揃えることで、複数製品が混在する社内環境でも安全な統制を維持できます。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

### 記事・論点

- [社内の MCP サーバーが増えたら、誰が統制するのか](https://zenn.dev/tranxision_miku/articles/mcp-governance-problem)

### プロトコル一次仕様

- [Model Context Protocol Specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)
- [Authorization（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
- [Client Registration（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration)
- [Security Best Practices（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices)
- [Tools（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [Schema の ToolAnnotations（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/schema)
- [Changelog（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [Streamable HTTP（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)
- [Authorization（2025-11-25）](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)

### 拡張と関連規格

- [Enterprise-Managed Authorization 2026-07-28](https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/stable/enterprise-managed-authorization/2026-07-28/enterprise-managed-authorization.mdx)
- [EMA 7.2 Scope of Enterprise Visibility and Policy Enforcement](https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/stable/enterprise-managed-authorization/2026-07-28/enterprise-managed-authorization.mdx#72-scope-of-enterprise-visibility-and-policy-enforcement)
- [MCP ブログ Enterprise-Managed Authorization](https://blog.modelcontextprotocol.io/posts/enterprise-managed-auth/)
- [RFC 8707 Resource Indicators](https://www.rfc-editor.org/rfc/rfc8707.html)
- [RFC 9728 Protected Resource Metadata](https://datatracker.ietf.org/doc/html/rfc9728)
- [RFC 9700 OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/rfc9700)
- [OAuth 2.1 draft-13](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-13)
- [RFC 8414 Authorization Server Metadata](https://datatracker.ietf.org/doc/html/rfc8414)
- [RFC 9207 Authorization Server Issuer Identification](https://datatracker.ietf.org/doc/html/rfc9207)
- [RFC 8693 Token Exchange](https://datatracker.ietf.org/doc/html/rfc8693)
- [RFC 7523 JWT Bearer Grant](https://datatracker.ietf.org/doc/html/rfc7523)
- [RFC 7636 PKCE](https://www.rfc-editor.org/rfc/rfc7636)
- [RFC 7591 Dynamic Client Registration](https://www.rfc-editor.org/rfc/rfc7591)
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html)

### 製品の公開ページ

- [MCP Forge](https://mcp-forge.tranxision.com)
- [MCP Forge docs](https://mcp-forge.tranxision.com/docs/)
- [MCP Forge の OAuth 仕様](https://mcp-forge.tranxision.com/docs/reference/oauth)
- [公開デモの Open-Meteo エンドポイント](https://demo.mcp-forge.tranxision.com/mcp/open-meteo)
