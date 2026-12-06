---
title: "MCPサーバーを読み取り専用ファイルシステムにするOpenAI mcpfsの構造と運用"
emoji: "📁"
type: "tech"
topics: ["MCP", "OpenAI", "FUSE", "Rust", "Linux"]
published: false
---

OpenAI が公開した `mcpfs` は、1 つ以上の MCP（Model Context Protocol）サーバーを読み取り専用のファイルシステムとして公開する Rust 製の開発者向けデモです。ローカル環境では Linux FUSE でマウントし、仮想マシンへは vhost-user virtio-fs で配布できます。本記事では、[openai/mcpfs](https://github.com/openai/mcpfs) のコミット `48b359f`（2026-12-01 公開）時点の README とソースコードに基づき、構造・データモデル・構築手順に加えて、MCP の応答がシェルの標準出力と終了コードへ変換される仕組みや運用上の制約までを解説します。

![記事の全体像](/images/openai-mcp-mcpfs-mcp-github-p1_20261206/overview.png)
*この記事の全体像。以下、順に解説します。*

## OpenAI mcpfsとは

mcpfs は、AI モデルやクライアントが外部ツールやデータへ接続する標準プロトコル MCP を実装した MCP サーバーを、Unix のファイルと実行可能スクリプトとして扱うための仕組みです。ローカルホスト上ではユーザー空間でファイルシステムを実装する Linux の **FUSE（Filesystem in Userspace）** でマウントし、仮想マシン（ゲスト）へはホスト側の QEMU などを経由して **vhost-user virtio-fs** のデバイスとして配布します。

マウントしたディレクトリ上では、MCP のリソースやスキル（`SKILL.md` と関連ファイルをマニフェスト付きで配布する MCP Skills 拡張のファイル群）は通常の読み取り専用ファイルとして見えます。一方、各ツールは名前付きオプションまたは JSON を受け取る実行可能な Bash スクリプトとして生成されます。これにより、MCP の利用単位はクライアントによるセッション操作から、ファイルのオープンとプロセスの実行へ移ります。マウントを担うデーモンプロセスが MCP セッションを保持し、利用者やゲスト内のプロセスはファイル記述子（fd）への制御命令である Linux の **ioctl** を経由してそのセッションを利用します。

リポジトリのライセンスは Apache-2.0、ワークスペースのバージョンは `0.1.0` で `publish = false` に設定されています。2026-12-06 時点の GitHub リポジトリは、作成日時 `2026-12-01T22:52:12Z`、最終 push `2026-12-01T22:52:24Z`、主要言語 Rust で、公開コミットは初期リリース（`48b359f59fb58b7d679594d42dadaa205fd2e62c`）の 1 件です。

ローカルディレクトリを MCP ツールとして公開する一般的な MCP filesystem サーバーと比べると、mcpfs は逆の向きに位置します。既存の MCP サーバーを Unix のファイル階層とプロセス実行へ写像します。

| 方式 | 実行方式 | 資源の消費場所 | 対応する MCP の面 | 起動時の挙動 |
|---|---|---|---|---|
| mcpfs | FUSE または virtio-fs 上のファイルと Bash スクリプト | ホストのデーモンが MCP セッションとキャッシュを保持 | `resources`、`skills`、`tools`、`search`（カタログ検索スクリプト） | カタログ取得後にマウント可能。コマンドはフォアグラウンドで待機し、準備完了は `mountpoint -q` で確認 |
| MCP filesystem サーバー | MCP のツール呼び出し（`tools/call`） | サーバープロセスがローカルファイルを読み書き | ローカルファイルの読み書き | クライアントがセッションを確立してからツールを呼び出す |
| 通常の MCP クライアント | JSON-RPC セッション | クライアントプロセス | `prompts`（プロンプトテンプレート）など双方が対応する機能 | プロトコル版に応じて機能を発見・初期化（例: `2025-11-25` の `initialize` や `2026-07-28` の `server/discover`）し、呼び出しを実行 |

用途ごとの構成の選び方は次のとおりです。

| 場面 | 適した構成 |
|---|---|
| 信頼できる HTTP MCP サーバーの文書を、シェルや通常のファイル読み取りで扱いたい | 単一サーバーの FUSE マウント |
| 複数サーバーを 1 つの木に束ね、名前衝突を接頭辞で分離したい | 名前付き `--server` 指定の FUSE マウント |
| ゲスト VM にはファイルとヘルパーだけを渡し、MCP の資格情報はホスト側に留めたい | virtio-fs。`--uid` を実行許可する所有者に合わせ、`--gid` は表示上のグループにする |
| プロンプト、サンプリング（サーバーから LLM への推論依頼）、対話的な elicitation（サーバーからの追加質問）、対話的 OAuth を扱いたい | mcpfs のマウントには対応する面がないため、通常の MCP クライアントを使う |

## 主な特徴

- **マウント全体が読み取り専用**: FUSE では `MountOption::RO` に加え `DefaultPermissions`、`NoDev`、`NoSuid`、`Exec` を付与します。FUSE の open 処理は `flags & O_ACCMODE` が `O_RDONLY` 以外のとき `EROFS` を返します。virtio-fs の open 検査は `flags & (O_ACCMODE | O_TRUNC)` が `O_RDONLY` 以外のとき `EROFS` を返します。
- **ツールは実行可能なスクリプト**: FUSE に `Exec` を付けており、ツールスクリプトを実行できます。実行時はファイルへの書き込みではなく、デーモンへの ioctl 経由で MCP ツールを呼び出します。
- **スキルは非実行の通常ファイル**: MCP Skills 拡張のファイルは通常の非実行データです。`resources/` と `skills/` で同じ実体を指すファイルは 1 つの **inode**（ファイルシステム上で実体を一意に識別する番号）へハードリンクされます。
- **パス文字列ではなく inode でツールを特定**: デーモンはオープン中のファイルハンドルと inode がツールであることを確認し、カタログ（マウント時に取得したツール・リソース・スキル一覧のスナップショット）に記録されたツール名で `tools/call` を実行します。
- **本文は標準出力、成否は終了コード**: ツール呼び出しの結果本文は標準出力へ出力され、成否は終了コードで示されます（ioctl の戻り値と終了コードの対応は後述）。
- **起動時に 1 回だけカタログを発見**: 一覧取得はサーバーごとに起動時 1 回だけページングに従って実行されます。名前やスキーマの更新を反映するには再マウントが必要です。
- **非対応の MCP 機能**: プロンプト、サンプリング、対話的 elicitation、対話的 OAuth はファイルシステム上の表現を持ちません。
- **起動時のカタログ同期読み込み**: マウント処理は即座に全サーバーのカタログを読み込みます。応答が遅いサーバーや故障したサーバーが混ざると、同じマウント内の全サーバーの起動が遅れます。
- **開発者向けデモの位置づけ**: [README](https://github.com/openai/mcpfs) では、信頼できる MCP サーバーのみを対象とした開発者向けデモであり、本番環境向けとはしていない旨が明記されています。

## 構造

### システムコンテキスト図

mcpfs は、利用者またはゲスト VM のファイル操作・スクリプト実行を受け取り、バックエンドの MCP サーバーへ中継します。通信方式は、HTTP 上で JSON-RPC とリクエスト単位の SSE（Server-Sent Events）を扱う **Streamable HTTP** と、子プロセスの標準入出力で JSON-RPC をやり取りする **stdio** の 2 種類です。

```mermaid
flowchart LR
  user["利用者またはゲスト"]
  mcpfs["mcpfs マウント"]
  http["Streamable HTTP の MCP"]
  stdio["stdio の MCP 子プロセス"]
  user -->|"読み取りと実行"| mcpfs
  mcpfs -->|"JSON-RPC"| http
  mcpfs -->|"起動と stdio"| stdio
```

| 要素名 | 説明 |
|---|---|
| 利用者またはゲスト | FUSE の場合はマウントを参照するホスト上のプロセス、virtio-fs の場合はゲスト VM 内のプロセス |
| mcpfs マウント | カタログ、内容キャッシュ、ツール呼び出し機能を持つ読み取り専用ファイルシステム |
| Streamable HTTP の MCP | `https://` または `http://` のエンドポイント。リクエスト単位の SSE を含む |
| stdio の MCP 子プロセス | `stdio://` の後ろ、または `--command` で指定したプログラム |

### コンテナ図

ワークスペースはアダプタ層（FUSE / virtio-fs）と共有コア層（VFS / ioctl / ヘルパー）に分かれています。

```mermaid
flowchart TB
  subgraph adapters["アダプタ"]
    fusefs["mcpfs-fusefs"]
    virtio["mcpfs-virtiofs"]
  end
  subgraph core["共有"]
    vfs["mcpfs-vfs"]
    ioctl["mcpfs-ioctl"]
    helper["mcpfs ヘルパー"]
  end
  fusefs --> vfs
  virtio --> vfs
  helper --> ioctl
  ioctl --> vfs
```

| 要素名 | 説明 |
|---|---|
| `mcpfs-fusefs` | ローカル Linux FUSE アダプタ。`mount` コマンドと、生成スクリプトが呼ぶ `invoke` サブコマンドの両方を単一バイナリで処理する |
| `mcpfs-virtiofs` | vhost-user ソケット経由でゲストのファイル操作を受けるバックエンド。1 デーモンにつき VMM（仮想マシン管理ソフトウェア）接続は 1 つ |
| `mcpfs-vfs` | MCP セッション管理、名前空間構築、リソース・スキルのキャッシュ、オープンハンドル、ツール結果の選択を担う共有コア |
| `mcpfs-ioctl` | 引数追記（`APPEND`）、実行（`RUN`）、結果読み出し（`NEXT`）の Linux ioctl 番号定義と、ヘルパー側の入出力処理 |
| `mcpfs` ヘルパー | ゲストまたはローカルで動作する `mcpfs invoke` と `mcpfs search` の実行バイナリ。virtio-fs ではゲスト内の絶対パスが生成スクリプトへ埋め込まれる |

### コンポーネント図

単一サーバーの FUSE マウントで `tools/do_stuff` を実行する際の流れです。同梱のデモフィクスチャでは、`do_stuff --foo 7` を実行するとシェルの標準出力として `{"foo":7}` が返ります。

```mermaid
flowchart TB
  script["tools/do_stuff<br/>Bash スクリプト"]
  bash["tool.sh の引数分割"]
  driver["driver に焼いたバイナリ<br/>FUSE では mcpfs-fusefs"]
  run["ioctl RUN"]
  inode["inode から Tool 名"]
  mcpCall["mcp call"]
  script --> bash
  bash -->|"exec invoke"| driver
  driver --> run
  run --> inode
  inode --> mcpCall
```

| 要素名 | 説明 |
|---|---|
| `tools/do_stuff` | 発見時に生成された Bash スクリプト。先頭コメントにツール名・説明・スキーマを保持する |
| スクリプトの引数分割 | 生成スクリプト（テンプレート `tool.sh`）が `--help`、`--pretty`、`--name VALUE`、位置引数の JSON、stdin を振り分ける |
| `driver` に焼いたバイナリ | スクリプト内の `driver=` 変数に固定されるバイナリ絶対パス。FUSE ではマウント時の実行バイナリ（`mcpfs-fusefs`）、virtio-fs ではゲスト内ヘルパー指定（`--guest-helper`）の絶対パス |
| `ioctl RUN` | `APPEND` で送った引数を確定し、1 回の MCP 呼び出しを実行する。ファイルの読み取りや `--help` だけでは呼ばれない |
| inode から Tool 名 | 対象がツールであることを検証した後、カタログ上のツール名を参照する。ゲスト側が見せるパス文字列は使用しない |
| `mcp call` | `CallToolRequest` を送信し、エラー状態（`is_error`）、構造化データ（`structured_content`）、コンテンツ配列（`content`）の優先順で本文を選択する |

## データ

### 概念モデル

1 つのマウント配下では、接続する各サーバーの `tools`・`resources`・`skills` が、カタログ検索用スクリプト `search` とともに統合ビューへ束ねられます。複数サーバー間で名前が衝突した場合は、接頭辞を付けて分離します。

```mermaid
flowchart TB
  subgraph mount["マウント"]
    subgraph server["サーバ"]
      tools["tools"]
      resources["resources"]
      skills["skills"]
    end
    search["search"]
    merged["同名を接頭辞で分けた統合ビュー"]
  end
  tools --> merged
  resources --> merged
  skills --> merged
  search --> merged
```

| 要素名 | 説明 |
|---|---|
| マウント | 全サーバーで投影ノード（ファイルシステムへ展開したディレクトリ・ファイル）数の上限とカタログのバイト予算を共有する |
| サーバ | エンドポイント URI、任意の追加 `--resource`、HTTP 時の bearer トークン用環境変数名を持つ |
| `tools` | 実行可能な生成 Bash スクリプト群。1 ツールが 1 ファイルに対応する |
| `resources` | リソース URI をディレクトリ階層へ分解した読み取り専用ファイル群 |
| `skills` | MCP Skills 拡張のファイル群。対応する `resources/` 配下のファイルと inode を共有する |
| `search` | ローカルのカタログスナップショットを部分一致検索する実行可能スクリプト |
| 同名を接頭辞で分けた統合ビュー | 衝突したツールは `tools/<サーバ>:<ツール>` になる。スキルのディレクトリ衝突は `skills/` 内でディレクトリ名に接頭辞を付ける |

### 情報モデル

マウント・サーバー・各ファイル種別・ツール実行結果の主要な属性と関係は次のとおりです。

```mermaid
classDiagram
  class Mount {
    string adapter
    int projected_node_limit
    int catalog_byte_limit
  }
  class Server {
    string name
    string uri
    string bearer_env
  }
  class ToolFile {
    string name
    string description
    string input_schema
    string output_schema
    string driver_path
  }
  class ResourceFile {
    string uri
    string mime_type
    int size
    string body
  }
  class SkillFile {
    string uri
    string digest
    string frontmatter
  }
  class ToolResult {
    string stdout_body
    int exit_code
    int ioctl_status
  }
  Mount "1" --> "many" Server
  Server "1" --> "many" ToolFile
  Server "1" --> "many" ResourceFile
  Server "1" --> "many" SkillFile
  ToolFile "1" --> "many" ToolResult
```

| 要素名 | 説明 |
|---|---|
| `Mount` | 投影ノード上限は `262144`（`tree.rs` の `MAX_PROJECTED_NODES`）、カタログ予算は `64 MiB`（`catalog_budget.rs` の `MAX_CATALOG_BYTES`） |
| `Server` | 単一サーバーの HTTP bearer トークンはマウントプロセスの `MCPFS_BEARER_TOKEN`。名前付きマウントではサーバーごとの `--bearer-token-env` を使用 |
| `ToolFile` | 拡張属性（xattr: ファイルへ付加するキー・値メタデータ）として `user.mcp.name`、`user.mcp.description`、`user.mcp.input_schema`、出力スキーマがある場合は `user.mcp.output_schema` を持つ |
| `ResourceFile` | xattr は `user.mcp.uri` と `user.mcp.mime_type`。オープンした fd はシークや部分読み取りの間、同一のバイト列スナップショットを保持する |
| `SkillFile` | スキル入口（`SKILL.md`）に `user.mcp.frontmatter`、マニフェストで告知されたファイルに `user.mcp.digest` を持つ。ダイジェストとサイズはマニフェストで告知されたファイルについてオープン時に検証する |
| `ToolResult` | 本文は標準出力。`ioctl_status` は `1`・`2`・`3` で、ヘルパーが終了コードへ変換する。後方互換の戻り値 `0` を受けた場合は JSON 内の `isError` と `error` キーから成否を判定する |

パスへの写像規則は README の Files and names と `vfs/src/tree.rs` で一致しています。たとえばリソース `foo://a/b/c`、スキル `demo`、ツール `do_stuff` は次のように配置されます。

```text
search
resources/foo/a/b/c
resources/skill/demo/SKILL.md
skills/demo/SKILL.md
skills/demo/references/guide.txt
tools/do_stuff
```

特殊な URI や名前衝突・長さ制限に対しては、次の予約名ルールが適用されます。

- **親ディレクトリを兼ねるリソース**: 本体を子ファイル `~value` に配置します。
- **空のパス要素・非階層 URI・クエリ/フラグメント**: 空要素は `~empty`、非階層 URI は `~opaque`、クエリとフラグメントは最終要素の `~suffix` になります。
- **長すぎる要素名**: 元の要素またはパーセント符号化後が 255 バイトを超える場合、`~sha256-` 接頭辞付きのハッシュ名へ短縮します。
- **長すぎる全体パス**: パスの見積もりが 3000 バイトを超える URI は、スキーム直下を `~uri-` へ畳みます。
- **別スキームのスキル・予約名のサーバー**: `skill://` 以外のスキームを持つスキルは `skills/~scheme/<scheme>/` に置かれます。サーバー名が `search`、`tools`、`resources`、`skills` と重なる場合、そのサーバーのトップディレクトリには `~server-` が付きます。

## 構築方法

### 前提環境

- **OS**: FUSE および virtio-fs の実マウントは Linux が前提です。README でもリポジトリ直下でのビルドは Linux に限定されています。
- **Rust / Cargo**: ワークスペースは Rust edition `2024` を使用しています（`rust-toolchain` ファイルは同梱されていません）。
- **TLS ビルド依存**: C コンパイラ、`pkg-config`、OpenSSL の開発ヘッダが必要です。`mcpfs-vfs` 側の `reqwest`（宣言は `0.13.2`、`--locked` ビルドで使用する版は `0.13.5`）は `json` と `stream` のみを有効にしており、TLS 機能は `rmcp` `=3.6.0` の `reqwest-native-tls` feature が追加します。
- **FUSE 実行環境**: 非特権ユーザーで FUSE マウントを行うには `/dev/fuse` と FUSE 3 の `fusermount3` が必要です。生成されるツールスクリプトの実行には Bash が必要です。
- **virtio-fs 実行環境**: ゲスト VM 側には `mcpfs` バイナリと Bash を配置します。同梱の QEMU デモは x86-64、`vhost-user-fs-pci`、共有メモリを使用します。

ワークスペース内の主要クレートと依存バージョンは次のとおりです。

| クレート | 役割 | 主な宣言・依存 |
|---|---|---|
| `mcpfs` | ヘルパーの共通コマンド | ワークスペース直下。edition 2024、Apache-2.0、version `0.1.0` |
| `mcpfs-fusefs` | ローカル FUSE アダプタ | `fuser` 0.16（feature `abi-7-31`） |
| `mcpfs-virtiofs` | vhost-user virtio-fs バックエンド | `vhost` 0.15、`vhost-user-backend` 0.21 |
| `mcpfs-ioctl` | Linux ioctl ABI | `nix` 0.29（feature `ioctl`） |
| `mcpfs-vfs` | セッション管理と名前空間 | `rmcp` `=3.6.0`、`reqwest` 宣言 `0.13.2`（`--locked` では `0.13.5`） |

### ワークスペースのビルド

リリースビルドを実行すると、`mcpfs-fusefs`（ローカルマウント）、`mcpfs-virtiofs`（VM バックエンド）、`mcpfs`（ゲストヘルパー）の 3 バイナリが生成されます。

```sh
cargo build --workspace --locked --release
```

テストと静的検査のコマンドは次のとおりです。ライブ FUSE テストは `/dev/fuse` と `fusermount3` が使えるホスト上で `--ignored` を付けて別途実行します。virtio-fs の統合テストは VM を起動せず、共有メモリと vhost-user キューを用いてツール呼び出しまで検証します。

```sh
cargo test --workspace --locked
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --locked -p mcpfs-fusefs --test linux_mount -- --ignored
```

### FUSEでマウントする

公開されている [OpenAI Docs MCP](https://developers.openai.com/learn/docs-mcp) を単一サーバーとしてマウントする例です。`mount` コマンドはフォアグラウンドで動作し続けます。

```sh
mkdir -p /tmp/openai-docs
target/release/mcpfs-fusefs mount https://developers.openai.com/mcp /tmp/openai-docs
```

別の端末からツール一覧の確認、ヘルプ表示、実行、アンマウントを行います。

```sh
ls /tmp/openai-docs/tools
/tmp/openai-docs/tools/list_api_endpoints --help
/tmp/openai-docs/tools/list_api_endpoints
/tmp/openai-docs/tools/search_openai_docs --pretty --query 'Responses API streaming' --limit=1
fusermount3 -u -- /tmp/openai-docs
```

単一サーバーの引数形式は 3 パターンあります。stdio 接続では `--` 以降の argv をそのまま起動します。URI テンプレートから展開される具体リソースや一覧未掲載の URI を追加したい場合は `--resource` を繰り返し指定します。

| サーバー種別 | `mount` に続く引数 |
|---|---|
| Streamable HTTP | `https://host.example/mcp /tmp/mcp` |
| ローカル stdio | `stdio:// /tmp/mcp -- program arg1 arg2` |
| 追加の具体リソース | `https://host.example/mcp /tmp/mcp --resource 'records://team/42'` |

複数サーバーを名前付きで束ねる場合は、マウントポイントを先頭に置きます。`--command` は次の `--server` が現れるまでをプログラム引数として消費するため、`--resource` と `--bearer-token-env` は `--command` より前に記述します。

```sh
mkdir -p /tmp/mcp
target/release/mcpfs-fusefs mount /tmp/mcp \
  --server docs https://developers.openai.com/mcp \
  --server local stdio:// --command /path/to/mcp-server
```

HTTP の bearer トークン（`Authorization: Bearer` ヘッダで渡す認証トークン）は、単一サーバー構成ではマウントプロセスの環境変数 `MCPFS_BEARER_TOKEN` から読み込みます。トークンの取得と更新は外部の認証クライアント側で行い、更新後に再マウントします。

```sh
MCPFS_BEARER_TOKEN='token-from-auth-client' \
  target/release/mcpfs-fusefs mount https://host.example/mcp /tmp/mcp
```

名前付き HTTP サーバーでは、`--bearer-token-env` でトークンを格納した環境変数名を指定します。このフラグも `--command` より前に置きます。

```sh
DOCS_TOKEN='token-from-auth-client' \
  target/release/mcpfs-fusefs mount /tmp/mcp \
  --server docs https://host.example/mcp \
  --bearer-token-env DOCS_TOKEN
```

同梱の単一 FUSE デモは、Python 3 のフィクスチャを stdio でマウントします。実行には Cargo、Python 3、Bash、`mountpoint`、`fusermount3`、`/dev/fuse` が必要です。

```sh
./examples/fuse-single/run.sh
```

### virtio-fsで配る

ホスト側では、ゲスト内ヘルパーの絶対パス（`--guest-helper`）、所有者にする `--uid`、表示上の `--gid`、vhost-user ソケットパスを指定して `mcpfs-virtiofs` を起動します。`--uid`・`--gid` を省略するとデーモンの実効 UID・GID が使われます。ツールファイルのパーミッションは `0o500` のため、実行できるのは指定した UID のユーザーとゲストの root のみです。ソケットファイルは umask `0177` で作成されます。

```sh
socket="$XDG_RUNTIME_DIR/mcpfs.sock"
target/release/mcpfs-virtiofs \
  --guest-helper /usr/local/bin/mcpfs --uid 1000 --gid 1000 \
  https://developers.openai.com/mcp "$socket"
```

QEMU へ渡すデバイス指定の例です（メモリサイズは VM に合わせて調整します）。

```text
-object memory-backend-memfd,id=mem,size=2G,share=on
-machine memory-backend=mem
-chardev socket,id=mcpfs,path=/path/to/mcpfs.sock
-device vhost-user-fs-pci,chardev=mcpfs,tag=mcpfs
```

ゲスト VM 内では読み取り専用でマウントします。

```sh
mount -t virtiofs -o ro mcpfs /mnt/mcp
```

デーモンは高優先キュー 1 本とリクエストキュー 1 本を使い、VMM からの接続を 1 つだけ受け付けます。次の VM 接続には新しいデーモンプロセスを起動します。同梱の `examples/qemu-single/run.sh` は、Linux カーネル起動時の一時ルートファイルシステムである initramfs に `mcpfs` ヘルパーを組み込み、ゲスト側ネットワーク無しで `do_stuff --foo 7` の実行まで検証します。成功時はゲストの init がシリアル出力へ `MCPFS_DEMO_PASSED` を出力し（失敗時は `MCPFS_DEMO_FAILED`）、ホスト側の `examples/qemu.sh` が `tee` で呼び出し元へ流しつつ一時 `guest.log` から成否を判定します（一時ディレクトリは終了時に削除されます）。

## 利用方法

### マウント直下の名前

- `tools/`、`resources/`、`skills/` の各ディレクトリは、該当するエントリが存在するときだけ現れます。
- リソースはキャッシュ済みであればオープン時にそのバイト列を返します。テキストは UTF-8、blob はデコード後のバイト列、マルチパート応答は内容ブロックを保った JSON 配列になります。
- オープン前のファイルサイズは一覧取得時の告知値です。サーバーがサイズを返さないファイルは `0` と表示されます。
- スキルは MCP Skills 拡張のページングされたマニフェストに従います。マニフェスト以外にサーバーが動的に列挙するスキル（動的スキル）は利用可能な場合にディレクトリ読み取り用の MCP メソッド `resources/directory/read` で取得され、`skill://` スキームのリソースも `skills/` に現れます。
- 元の URI やツール名は xattr に格納されます。Linux の仕様上、個別の xattr には 64 KiB の上限があります。カタログが告知した MIME タイプは `vfs/src/tree.rs` が長さを検査せず格納しますが、読み取り応答の MIME タイプは `vfs/src/mcp.rs` が 64 KiB を超える値を除外します（ちょうど 65536 バイトは保持）。
- FUSE の `xattr` 処理（`fusefs/src/fs.rs`）では、値が 65536 バイトを超えると `E2BIG` を返します。サイズ 0 の問い合わせでは長さを返し、読み取りバッファが値より短い場合は `ERANGE` を返します。
- スキル入口の URI は `/SKILL.md` で終わり、ルートは `:` を含み末尾に `/` を持ちません。`user.mcp.frontmatter` はスキル入口に付与されます。マニフェストでダイジェスト（`sha256:` に続く 64 桁の小文字 16 進文字列）やサイズ（`u64`）が告知されたファイルでは、オープン時に本体から算出した値と照合します（動的スキルなど完全性情報が省略されたファイルでは告知値がある項目のみ検証します）。

### ツールへ引数を渡す

生成スクリプト内の埋め込みヘルプと名前付きオプション表には、それぞれ 64 KiB の上限があります。詳細ヘルプが上限を超えた場合、`--help` は短い使い方のみを表示します。名前付きオプション表が収まらない場合は表を生成せず、全フィールドが **json-only**（名前付き CLI オプションを生成せず JSON オブジェクト入力のみを受け付ける状態）になります。

次の 3 通りの呼び出しは同じ入力を表します。

```sh
tool=/tmp/openai-docs/tools/search_openai_docs
"$tool" --query 'Responses API streaming' --limit=1
printf '%s\n' '{"query":"Responses API streaming","limit":1}' | "$tool"
"$tool" '{"query":"Responses API streaming","limit":1}'
```

引数パースの主なルールは次のとおりです。

- `--name VALUE` と `--name=VALUE` の両方を利用できます。文字列型フィールドは先頭のゼロを含めテキストのまま渡されます。
- 数値・真偽値・null・配列・オブジェクトは JSON 値として渡します（例: `--items '[1,2]'`）。
- 値が `--` で始まる場合は `--name=--literal` のように `=` 形式で渡します。
- 型指定の無いフィールドは、妥当な JSON であれば JSON 値として、そうでなければ文字列として解釈されます。
- スキーマの `pattern`、参照（`$ref`）、条件分岐などで型が分かれるフィールドは、ヘルプに名前付きオプションが無い場合に JSON オブジェクトで渡します。
- 引数を省略すると標準入力から JSON オブジェクトを読み込みます。端末から直接実行した場合は入力と Ctrl-D を促します。
- パラメータ宣言の無いオブジェクトスキーマ（例: `{"type":"object","properties":{}}`）では、端末実行または空の標準入力で `{}` を送信します（ただし `minProperties` や `$ref` がある場合は、フィールド宣言が空でも入力を求めます）。明示的に `-` を渡した場合は常に標準入力の JSON を要求します。
- フィールド名が `help` や `pretty` と衝突する場合は `--` の後ろに置きます。たとえば `--pretty -- --pretty=false` は出力を整形しつつ、ツール引数として `{"pretty":false}` を送ります。

Bash 側の引数チェック（`usage_error`）は標準エラーへメッセージを出力して終了コード `2` で終了し、MCP を呼び出しません。ヘルパー側が重複オプション・型不一致・不正 JSON を検出した場合は、MCP を呼ぶ前にエラーを返し、終了コード `1` になります。

### 結果を標準出力と終了コードで読む

結果本文の正は標準出力、成否の正は終了コードです。`vfs/src/mcp.rs` の `call` は次の優先順で本文を決定します（カッコ内は通信上の JSON キー）。

1. エラー状態（`isError`）が真であれば、`CallToolResult` 全体を JSON 化し、状態を失敗にする。
2. それ以外で構造化データ（`structuredContent`）が存在すれば、その値を JSON 化する（明示的な `null` も対象）。
3. `content` が注釈（MCP の content ブロックに付く追加メタデータ）の無いテキスト 1 個のみであれば、その文字列を JSON 文字列として運び、ヘルパーが元のテキストバイト列をそのまま標準出力へ書き出す（終了コード `0`）。
4. それ以外は `content` 配列を JSON 化する。

ioctl `RUN` の戻り値は `ioctl/src/lib.rs` の定数で定義されています。

| 戻り値 | 定数 | ヘルパーの動作 |
|---|---|---|
| `1` | `RUN_SUCCEEDED` | コンパクト JSON を標準出力へ書き、末尾改行を足して終了コード `0` |
| `2` | `RUN_FAILED` | 診断 JSON を標準出力へ書いたうえで終了コード `1` |
| `3` | `RUN_TEXT` | JSON 文字列をほどいた元のバイト列をそのまま書く（改行は足さない）。終了コード `0` |
| `0` | 後方互換パス | 返却 JSON を検査し、`isError` が真でなく `error` キーも無い場合に成功と判定 |

プロトコルレベルの失敗では、mcpfs 側が標準出力向けの診断 JSON として `{"error":{"message":...}}` を組み立てて失敗状態で返します。通信上の JSON-RPC 応答とシェルの標準出力・終了コードの対応例（同梱フィクスチャ）は次のとおりです。

| ケース | 通信上の JSON-RPC 応答（`jsonrpc`・`id` を省略） | 標準出力 | 終了コード |
|---|---|---|---|
| 成功（`do_stuff --foo 7`） | `{"result":{"resultType":"complete","isError":false,"content":[{"type":"text","text":"do_stuff"}],"structuredContent":{"foo":7}}}` | `{"foo":7}` | `0` |
| RPC エラー（`rpc_error`） | `{"error":{"code":-32601,"message":"..."}}` | `{"error":{"message":"..."}}` | `1` |

JSON 出力の既定は 1 行で、`--pretty` でインデント整形、`--pretty=false` で 1 行へ戻せます。JSON モードは文字列内の改行をエスケープし末尾に改行を付けますが、プレーンテキスト（`RUN_TEXT`）は元の改行をそのまま保持します。

終了コード `1` には 2 つの経路があります。ioctl `RUN` が `2` を返した場合は、ヘルパー（`ioctl/src/lib.rs`）が診断 JSON を標準出力へ出力して終了コード `1` で終了します。一方、ヘルパーが入力検証で失敗した場合や、`RUN` / `NEXT` の ioctl 実行・結果読み出し・標準出力への書き込みでエラーになった場合は標準エラーへ出力して終了コード `1` になります（ゲストヘルパー `src/main.rs` の接頭辞は `mcpfs:`、FUSE ドライバ `fusefs/src/main.rs` の接頭辞は `mcpfs-fusefs:`）。使い方エラーの終了コード `2` は生成スクリプト側（`vfs/src/tool.sh`）によるもので、標準エラーへ出力し MCP を呼び出しません。

シェルスクリプトで扱う際は、成功時だけ本文を下流へ渡すようにします。Bash の既定では `tool | jq .` の直後の `$?` は末尾の `jq` の終了コードになり、失敗時の診断 JSON もそのまま下流へ流れます（`set -o pipefail` を有効にするとパイプライン全体の失敗は検出できますが、下流への診断 JSON 流入自体は止まりません）。JSON 出力を安全に処理するには、一度変数で受けて終了コードを確認します。

```sh
if body=$(/tmp/openai-docs/tools/search_openai_docs --query 'Responses API streaming' --limit=1); then
  printf '%s\n' "$body" | jq .
fi
```

### カタログを検索する

マウント直下の `search` スクリプトは、大文字・小文字を区別しないリテラル部分一致でカタログを検索します。検索対象は名前と告知された説明で、一致ごとにマウントルートからの相対パスを 1 行ずつ出力します。一致が無い場合は空出力で正常終了します。スキルは `SKILL.md` のパスに解決され、複数サーバー構成では統合ビューのパスが出力されます。検索はローカルのカタログスナップショットのみを参照するため、実行時の MCP リクエストは発生しません。

```sh
/tmp/mcp/search 'streaming'
/tmp/mcp/search --tools 'OpenAPI'
/tmp/mcp/search --resources --skills 'reference'
```

### 拡張属性を読む

各ファイルのメタデータは `getfattr` などで参照できます。

```sh
getfattr -d -m '^user\.mcp\.' /tmp/mcp/tools/do_stuff
```

| 属性 | 格納される値 |
|---|---|
| `user.mcp.uri` | リソースまたはスキルファイルの元 URI |
| `user.mcp.mime_type` | 告知された MIME タイプ（読み取り応答に MIME が含まれれば更新） |
| `user.mcp.name` | 告知されたツール名またはリソース名 |
| `user.mcp.description` | 任意の説明文 |
| `user.mcp.input_schema` | 入力 JSON Schema |
| `user.mcp.output_schema` | 告知されている場合の出力 JSON Schema |
| `user.mcp.frontmatter` | スキルの告知メタデータ |
| `user.mcp.digest` | スキルファイルのダイジェスト |

### 複数サーバを束ねる

- 一意な名前は、サーバー別ディレクトリ（例: `docs/tools/`）と統合ディレクトリ（例: `tools/`）の両方に現れます。
- 複数サーバーが同名のツール（例: `search`）を持つ場合、統合ビューでは `tools/docs:search` と `tools/local:search` に分離されます。
- 衝突したファイルおよび URI 属性（`user.mcp.uri`）を持つノード（それ自体がリソースに対応するノード。単なる中間ディレクトリは除く）には、統合処理（`vfs/src/tree.rs`）が 255 バイト上限に収まる形で `サーバ名:要素名` の接頭辞を付与します（例: `resources/notes/shared/alpha:~value`）。`SKILL.md` を持つディレクトリへの接頭辞付与は `skills` 名前空間のみで行われます。サーバー別ディレクトリ側は接頭辞なしの元パスのまま維持され、URI 属性を持たない `resources/` 配下の中間ディレクトリは中に `SKILL.md` があっても接頭辞なしで統合されます。
- サーバー名が予約語（`search`、`tools`、`resources`、`skills`）と重なる場合、そのサーバーのトップディレクトリには `~server-` が付きます。

## 運用

### プロセスの起動と停止

- FUSE の `mcpfs-fusefs mount` はフォアグラウンドで稼働します。停止には `fusermount3 -u` を使用します（同梱デモの終了処理では `fusermount3 -uz` とプロセス停止を実行）。

```sh
fusermount3 -u -- /tmp/openai-docs
```

- virtio-fs デーモンは `SIGINT` / `SIGTERM` を受けるとソケットパスを削除し、続けて MCP セッションの shutdown へ進みます。実装コメントによれば、セッション終了中やゲスト接続中であってもソケット名自体は解放されます。既存接続の終了完了を確認するにはデーモンプロセスの終了を待ちます。ソケットファイルは bind 時と同じデバイス番号・inode の場合にのみ削除されます。
- 生成されたツールスクリプトの `driver=` パスはマウント中も変更されません。マウント中にバイナリを移動すると、ツールスクリプトがヘルパーを見つけられなくなります。
- ツールを実行できるプロセスは、バックエンドが保持する MCP 資格情報でサーバーを呼び出せます。virtio-fs の `--uid` はその実行権限を持つ所有者を指定し、省略時はデーモンの実効 UID・GID になります。
- virtio-fs の権限検査は書き込み要求（`W_OK`）を常に `EROFS` にします。UID 0 は読み取りを許可し、対象がディレクトリか実行ビット `0o111` のいずれかがあれば実行も許可します。それ以外のユーザーは所有者 UID、設定された単一 GID、その他のモードビットのみで判定され、補助グループは参照されません。ツール・`search`・ディレクトリのモードは `0o500`（グループビット 0）のため、`--gid` が一致するだけの他ユーザーは実行できません。

### セッションとプロトコル版

`vfs/src/mcp.rs` の `connect` は `ClientLifecycleMode::Auto` で接続し、優先版に `ProtocolVersion::V_2026_07_28`、レガシー版に `ProtocolVersion::V_2025_11_25` を指定します。セッション確立は定数 `TIMEOUT`（120 秒）で制限されます。HTTP では `reinit_on_expired_session = false` に設定されており、応答消失時に副作用を伴うツール呼び出しを自動再送しません。また `vfs/src/http.rs` の HTTP クライアントは `redirect(Policy::none())` でリダイレクトを拒否します。

```text
ClientLifecycleMode::Auto {
    preferred_versions: vec![ProtocolVersion::V_2026_07_28],
    legacy_version: Some(ProtocolVersion::V_2025_11_25),
}
```

リソース更新の購読は同じファイル（`vfs/src/mcp.rs`）でプロトコル版に応じて分岐します。合意版が `V_2026_07_28` で `resources.list_changed` が真なら `client.listen` と `SubscriptionFilter` で一覧変化を監視し、`resources.subscribe` が真なら URI ごとのストリーム監視を張ります。それ以外の版で `subscribe` が真なら、非推奨（`deprecated`）扱いの従来方式である `resources/subscribe` と `resources/unsubscribe` を使用します。

1 回の `list()` 呼び出しは全ページ合計 `100000` 件までを上限とします（ディレクトリ列挙はディレクトリごとに `list()` を呼び出します）。ページングカーソルは同一 `list()` 内で `4096` 個まで受け入れ、4097 個目または重複カーソルで発見が失敗します。発見処理全体も `vfs/src/session.rs` の `start_server` により `timeout(mcp::TIMEOUT, mcp::catalog(...))` で 120 秒に制限されます。

### キャッシュと再マウント

- 各サーバーの内容キャッシュは `cache.rs` の定数により、最大 `256` エントリ、合計 `16 MiB`、TTL 最大 `30` 秒に制限されます。
- リソース読み取り応答（JSON-RPC の `result` 直下）の `result.resultType` が省略または `"complete"` のときは、`result.ttlMs`（ミリ秒単位の有効期限。30 秒より短い場合は `0` を含めその値）または既定の 30 秒を採用します。`result.resultType` が `"complete"` 以外の未完了応答は TTL `0` 扱いでキャッシュに保存されません。
- 属性参照（`stat` 等）は最後に観測したメタデータを返し、その場でリソースを再取得しません。オープン時の観測処理はダイジェストが変わったときのみサイズと更新時刻を更新し（応答 MIME があればそれも更新）、同じダイジェストなら更新時刻を保持します。
- ツール呼び出しは毎回独立した MCP リクエストとして実行され、完了すると該当サーバーのリソース・スキル内容キャッシュをすべて破棄します。
- 購読対応サーバーでは、直近に読み取ったキャッシュ可能な URI をサーバーあたり最大 `8` 個監視します。更新通知を受け取ると該当 URI を追い出し、一覧変化通知でサーバーのキャッシュ全体を消去します。購読が無い場合の鮮度は TTL に依存します。
- ツールやリソースの名前・スキーマ変更は再マウントするまで反映されません。

### 同時実行とバイト予算

- **投影ノード上限**: マウント全体で `262144` ノード。親ディレクトリや統合ビューの分も予約するため、見積もりは最終 inode 数より大きくなり得ます。超過すると発見段階でマウントが失敗します。
- **カタログ予算**: マウント全体で `64 MiB`。デコード済みエントリ、ページングカーソル、ファイルエントリ、生成スクリプト、検索索引が同一予算を消費します（応答受信中の一時的なプロセスメモリはこれを超え得ます）。
- **ツール引数上限**: `8 MiB`。`MAX_TOOL_INPUT` を超える `APPEND` は `E2BIG` を返します。
- **Streamable HTTP 制限**: JSON 本文および SSE イベントは各 `16 MiB` が上限です。
- **virtio-fs の 1 接続上限**: 同時に進行できるオープン処理 `8`（`virtiofs/src/transport.rs` の `IN_FLIGHT_OPENS`）、同時ツール呼び出し `8`（`IN_FLIGHT_CALLS`）、キュー長 `1024`（`QUEUE_SIZE`）、オープンファイル数 `1024`、オープン中リソーススナップショット合計 `64 MiB`、ツール入出力用別予算 `64 MiB`（`virtiofs/src/fs.rs` の `IOCTL_BYTES`）。スナップショットはハンドルごとに予算へ計上されます。
- **上限超過時のエラー**: 同時実行枠が埋まるとゲストへ `EAGAIN`、オープンファイル上限は `EMFILE`、スナップショット予算超過は `ENOSPC` が返ります。`RUN` 実行後に結果を `IOCTL_BYTES` へ格納できない場合の `ENOSPC` は virtio-fs バックエンド固有の制限であり、FUSE 側の ioctl 処理にはこのバイト予算がありません。
- **非ブロッキング読み取り**: ツール呼び出しやリソース取得の待機中も、FUSE のディレクトリ一覧やオープン済みファイルの読み取りはブロックされません。並行リクエストの制御はバックエンドの MCP サーバー側に委ねられます。

### タイムアウトと遠隔副作用

- セッション確立およびカタログ発見は `TIMEOUT`（120 秒）です。一方、`resources/read` と `tools/call` は `REQUEST_TIMEOUT`（5 秒）の間応答が無いとキャンセルを開始します。
- タイムアウトして失敗扱いとなったツール呼び出しであっても、遠隔サーバー側ではすでに状態が変更されている可能性があります。失敗した呼び出し後にも内容キャッシュを破棄する実装は、この前提に基づいています。
- 購読操作のタイムアウトも 5 秒です。購読対象 URI の入れ替えは 250 ミリ秒待ってまとめ、受信した更新通知はその場でキャッシュへ反映します。

### 監査に残る単位

このリビジョンのホスト側デーモンには、成功したツール呼び出しのツール名を監査ログとして書き出す実装はありません。標準エラーへの `eprintln!` 出力は、起動失敗、stdio デコード失敗、リソース購読失敗、`vfs/src/lib.rs` の `mcpfs: resources/read:`、ioctl 引数デコード失敗、virtio-fs キュー処理失敗などの失敗経路に限られます。

virtio-fs 構成では、ゲストがスクリプトを実行し、ゲスト内ヘルパーがオープン済み fd へ ioctl を送ります。デーモンは inode から `tool.name` を引いて MCP の JSON-RPC へ載せます。ホスト側のカーネル監査が virtio-fs ペイロードからツール名を復元できるかはリポジトリ外の環境依存であり、デーモンの標準エラーだけでは成功呼び出しを追跡できません。

ツール名をホスト側で観測するには、MCP トランスポートの外側（HTTP であればリクエストボディの `tools/call`、stdio であれば子プロセスの標準入力）を監視する必要があります。ゲスト内で `auditd` を動かした場合に記録されるのはゲスト内の exec パスであり、ホスト側の監査ログではありません。

権限の境界は MCP ツール一覧のフィルタリングではなく、読み取り専用マウント、ツール実行を許す所有者 UID、ホスト側でアクセス制限した vhost-user ソケット、ゲスト側へ提示する virtio-fs デバイスとヘルパー、デーモンが保持する bearer トークンの組み合わせで決まります。ファイルシステムへの直接の書き戻し口はなく、遠隔状態の変更はすべてツール呼び出し経由に限定されます。

## ベストプラクティス

### 信頼できるサーバだけを載せる

- README の方針どおり、信頼できる MCP サーバーだけをマウントします。カタログ取得は利用者がファイルを開く前に自動実行されます。
- バージョン `0.1.0`（`publish = false`）の開発者向けデモであるため、本番のマルチテナント分離境界としては使用しません。

### 資格情報をHTTPSと環境変数に閉じる

- bearer トークンを使う HTTP エンドポイントは必ず `https://` にします（`http://` ではトークンが平文送信されます）。
- 単一サーバーでは `MCPFS_BEARER_TOKEN`、名前付きサーバーでは `--bearer-token-env` を使用します。stdio の子プロセスを起動する際、mcpfs はその環境変数を取り除いて起動します。
- トークンを更新したら再マウントします。稼働中のデーモンプロセスは起動時の環境変数を保持し続けます。

### ゲストの実行ユーザーを分ける

- virtio-fs では `--uid` をツール実行を許可するゲストユーザーに合わせます。`--gid` は表示上のグループであり、モード `0o500` のため同グループの別ユーザーには実行権限が渡りません。
- ゲスト側には `mcpfs` ヘルパーと virtio-fs のタグだけを渡し、bearer トークンと stdio 子プロセスはホスト側に留めます。
- vhost-user ソケットは所有者のみがアクセスできるランタイムディレクトリに配置します（bind 時の umask は `0177`）。

### 名前とスキーマは再マウントで更新する

- ツールの増減やスキーマ変更を反映するには再マウントを行います。購読通知が無効化するのはリソースの内容キャッシュのみです。
- 複数サーバー構成で統合ビューのパス変化を避けるには、サーバー別ディレクトリのパス（例: `docs/tools/search`）をスクリプトから指定します。統合ビューの `tools/docs:search` は他サーバーとの衝突時にだけ現れるため、サーバーの追加・削除でパスが変わります。
- 生成スクリプトの `driver=` 参照を壊さないよう、マウント中は `mcpfs-fusefs` や `mcpfs` バイナリの配置パスを動かさないようにします。

### 成否は終了コード、本文は標準出力で取る

- 成功本文も失敗時の診断 JSON も標準出力へ出ます。シェルスクリプトやパイプラインでの分岐は必ず終了コードで行います。
- 注釈なしテキスト 1 個の成功時は終了コード `0` で、JSON に包まれない生バイト列が出力されます。配列や `structured_content` は JSON 出力になります。
- `--pretty` 無しの JSON 成功時は 1 行のコンパクト JSON に末尾改行が付きますが、`RUN_TEXT` は元のバイト列そのまま（複数行や末尾改行なしを含む）で出力されます。
- 終了コード `2` は Bash 側の `usage_error`、ヘルパー側の入力検証エラー（`duplicate option`、`expected a JSON object on stdin`、`tool arguments exceed 8 MiB` 等）は終了コード `1` であり、この 2 つは MCP サーバーへリクエストが飛んでいません。一方、標準エラーに `invoking mounted tool` や `reading ioctl result` が出る場合、または結果の標準出力書き込みに失敗した終了コード `1` は、遠隔側で処理が完了している可能性があるため、再実行前に状態を確認します。

## 注意点

| 対象 | ドキュメントや外部表記 | 実装・実態 | 利用時の影響 |
|---|---|---|---|
| リポジトリの一行説明 | GitHub の description は "MCP Filesystem Tools" | README 第 1 文は「MCP サーバーを読み取り専用ファイルシステムとして公開する」 | ローカルファイルを MCP で公開するサーバーと逆向きのため、役割を取り違えやすい |
| Rust コンパイラの版 | README は Rust と Cargo が必要とだけ記載 | `edition = "2024"` を使用し、`rust-toolchain` や GitHub Actions 設定は未同梱 | 最小 rustc バージョンは明記されていない。edition 2024 対応の Cargo が必要 |
| ツール結果と終了コード | README は結果を標準出力へ書き、エラー時は非ゼロ終了と記載 | ioctl `RUN` は `1`/`2`/`3` を返し、失敗時の診断 JSON も標準出力へ出る。後方互換の戻り値 `0` は JSON の `isError`/`error` で判定 | 標準出力だけを見て成功扱いすると、失敗 JSON を正常データとして誤処理する |
| ホスト側の監査ログ | virtio-fs でツール実行をホスト側へ集約できる | デーモンの成功経路にツール名のログ出力はない。ホストのカーネル監査が virtio-fs ペイロードからツール名を復元できるかは環境依存 | デーモンの標準エラーへ成功呼び出しの監査ログを期待すると欠落する |
| タイムアウトと副作用 | README は 5 秒でキャンセル開始し、遠隔状態が変わり得ると記載 | `REQUEST_TIMEOUT` は 5 秒（`resources/read` と `tools/call`）、セッション確立と発見は `TIMEOUT` 120 秒。virtio-fs では遠隔実行後にも `IOCTL_BYTES` 不足の `ENOSPC` が返り得る | 非ゼロ終了やタイムアウトでも、遠隔側で副作用が完了していることがある |
| プロトコル版と購読経路 | README にはプロトコル版番号の記載がない | 優先版 `2026-07-28`、レガシー版 `2025-11-25`。合意版が `2026-07-28` の購読は `listen`、それ以外は `resources/subscribe`。`reinit_on_expired_session = false`、HTTP リダイレクトは拒否 | サーバーが複数方式に対応していても、ネゴシエーションされた版で監視経路が変わる |
| 統合ビューの衝突規則 | README は "Resources collide at the same relative path" と記載 | `merge` は衝突ファイルと URI 属性付きノードへ `サーバ名:` を付与。`SKILL.md` を持つディレクトリへの接頭辞は `skills` 名前空間のみ。サーバー別ディレクトリは元パスのまま | `resources/` 配下のディレクトリ名に接頭辞を足したり、実在しない `~value` を決め打ちするとパスが一致しない |
| QEMU の装置指定 | README の例は `-machine memory-backend=mem` とタグ `mcpfs` | 同梱の `examples/qemu.sh` は `-numa node,memdev=mem` とタグ `mcp` を使用 | README の例とデモスクリプトを混在させると、ゲスト側のマウントタグがずれて失敗する |
| GitHub 統計値 | 2026-12-06 時点で公開直後のため短時間で変動（同日観測でスター数 1,543 → 1,578、フォーク数 74 → 76） | リポジトリの統計は時点値 | 時点の数値として参照し、固定仕様とは区別する |
| 対象リビジョン | 本記事の仕様・定数はコミット `48b359f59fb58b7d679594d42dadaa205fd2e62c`（2026-12-01）の README とソースに基づく | 今後のリリースで CLI や定数が変わる可能性がある | 新しいコミットを使う場合は対象リビジョンのソース・README を再確認する |

## トラブルシューティング

### マウントが始まらない

| 症状 | 原因 | 対処 |
|---|---|---|
| マウントコマンドがプロンプトへ戻らない | カタログ取得後、`fuser::mount2` がアンマウントまでフォアグラウンドで動作する | 別端末から `mountpoint -q` で準備完了を確認する。停止は `fusermount3 -u` |
| `mountpoint -q` がいつまでも偽のまま | 応答の遅いサーバーがカタログ取得中に同じマウント全体を止めている | 信頼できるサーバーだけを載せ、不安定なサーバーは別マウントへ分離する |
| 発見中に失敗する | 投影ノード数が `262144` を超えた、またはカタログが `64 MiB` を超えた | 同時マウントするサーバー数を減らし、`--resource` の具体 URI を必要なものへ絞る |
| `mountpoint must be an existing directory` | 指定したマウントポイントディレクトリが存在しない | `mkdir -p` で作成してから `mount` を実行する |
| 非特権マウントがデバイスを開けない | `/dev/fuse` または `fusermount3` が利用できない | FUSE 3 の実行権限とパッケージを整えてから再実行する |
| stdio が起動直後に落ちる | `stdio://` の実行ファイルが存在しない、または単一サーバー構文で `--` が抜けている | `stdio:// /tmp/mcp -- program arg` または名前付きの `--command` 構文に合わせる |
| TLS 付きビルドでリンクエラーになる | OpenSSL 開発ヘッダまたは `pkg-config` が不足している | C コンパイラ・`pkg-config`・OpenSSL 開発ヘッダを導入し `--locked` で再ビルドする |

同梱デモで `FUSE mount did not become ready` が出た場合、`examples/fuse.sh` は 0.1 秒間隔で 100 回 `mountpoint -q` を確認しています。100 回の間子プロセスが生きていればデーモン終了前でもこのメッセージのみが表示されます。子プロセスが先に終了している場合は `wait` 後に標準エラーの `mcpfs-fusefs:` 行を確認します。名前付きマウントで `--command` が隣のサーバーの引数を吸収してしまった場合は、次の `--server` の位置を見直します。

### ツールが非ゼロで終わる

| 症状 | 原因 | 対処 |
|---|---|---|
| 終了コード `2` と `--help` への誘導 | Bash スクリプトがオプション形式を拒否した（MCP は未呼び出し） | `--name VALUE` か JSON オブジェクトのどちらか一方に統一する。`help`/`pretty` フィールドは `--` の後ろに置く |
| 終了コード `1` で標準出力に JSON | ioctl `RUN` が `2`（ツールの `is_error` またはプロトコル失敗の `error.message`） | 標準出力の JSON を診断メッセージとして読み、終了コードでエラー分岐する |
| 終了コード `1` で標準エラーに `duplicate option --...` や `expected a JSON object on stdin` などの入力検証メッセージ | ヘルパーが MCP 呼び出し前の入力検証で失敗した（重複オプション、型不一致、不正 JSON） | 標準エラーのメッセージに従って入力を修正する（MCP は未呼び出し） |
| 終了コード `1` で標準エラーに `invoking mounted tool`、`reading ioctl result`、または標準出力への書き込みエラー | `RUN` 実行、`NEXT` による結果読み出し、または取得済み結果の標準出力書き込みで失敗した | 遠隔側でツールが実行済みの可能性があるため、再実行前に遠隔状態とエラー原因を確認する |
| `Cannot infer the type` | 名前付きオプションの型が `json-only` になっている | JSON オブジェクトを引数または標準入力から渡す |
| `expected a JSON object on stdin`（ioctl 直接利用時は `EINVAL`） | 渡した入力が JSON オブジェクトではない | 単一の JSON オブジェクトとして渡す |
| `tool arguments exceed 8 MiB`（ioctl 直接利用時は `E2BIG`） | ツール引数が上限の `8 MiB` を超えた | 入力を分割するか、サーバー側のインターフェースを見直す |
| 5 秒で失敗したが遠隔側だけ変化している | タイムアウトによるキャンセル開始後も、遠隔サーバーが処理を完了した | ツールの冪等性を確認してから再実行を判断する |
| virtio-fs で `ENOSPC` なのに遠隔は実行済み | virtio-fs バックエンドの ioctl 結果バッファ予算 `IOCTL_BYTES`（64 MiB）を超過した（FUSE にはこの制限なし） | 出力サイズが収まるツール・条件を使う。クローズすれば未読出力バッファは解放される |
| バイナリが見つからない | スクリプト内の `driver=` が指すバイナリをマウント後に移動した | 元のパスへ戻すか、再マウントしてスクリプトを再生成する |

後方互換パスとして `RUN` が `0` を返す場合は、終了コードは返却 JSON の `isError` と `error` キーから再計算されますが、現行の `1`・`2` では再計算されません。`--help` が短い使い方しか出さない場合は、埋め込みヘルプかオプション表が 64 KiB を超えているため JSON 入力形式で呼び出します。

### ゲストから中身が空に見える

| 症状 | 原因 | 対処 |
|---|---|---|
| `sendfile` で 0 バイトに見える | オープン時にサイズを確定するファイルは、カーネルが属性を更新するまで初期サイズ 0 のことがある | `dd if=/mnt/mcp/resources/example` のように直接読み取る |
| 書き込みオープンが `EROFS` | FUSE は `O_ACCMODE != O_RDONLY`、virtio-fs は `(O_ACCMODE \| O_TRUNC) != O_RDONLY` の open を拒否する | 読み取りと実行のみを行い、変更操作はツール呼び出し経由にする |
| `tools/` や `resources/` が存在しない | その名前空間にエントリが無いとディレクトリ自体を生成しない | `search` スクリプトで登録されているパスを確認する |
| スキルのダイジェスト不一致 | オープン時に告知 SHA-256 とサイズを検証している | サーバー側のマニフェストとファイル本体を揃え、再マウントする |
| 内容が 30 秒より古い | 購読が無いリソースは TTL（最大 30 秒）が鮮度上限。ツール呼び出し後は内容キャッシュが破棄される | ファイルを開き直す。名前や一覧の変化は再マウントで反映する |
| ゲストのヘルパーが動かない | `--guest-helper` がゲスト内から見える絶対パスになっていない | `/usr/local/bin/mcpfs` など、スクリプトに埋め込んだ絶対パスへバイナリを配置する |
| 2 台目の VM が接続できない | 1 つの `mcpfs-virtiofs` デーモンは VMM 接続 1 つのみを受け付ける | VM ごとにソケットとデーモンをもう 1 組起動する |

ゲストでのマウントコマンドは `mount -t virtiofs -o ro mcpfs /mnt/mcp` です。タグ名（ここでは `mcpfs`）は QEMU の `vhost-user-fs-pci` で指定した `tag` と一致させる必要があります。同梱の QEMU デモの成否は、実行端末へ流れるシリアル出力に `MCPFS_DEMO_PASSED` または `MCPFS_DEMO_FAILED` が出ているかで確認します（`examples/qemu.sh` の一時 `guest.log` は終了時に削除されるため、事後調査が必要な場合は実行時に出力を保存します）。

## まとめ

OpenAI の `mcpfs` は、MCP サーバーの `resources`・`skills`・`tools` を読み取り専用ファイルシステムと実行可能 Bash スクリプトへ写像し、さらに mcpfs 自身がカタログ検索用の `search` スクリプトを追加する Rust 製デモ実装です。ローカルでは FUSE、仮想マシンへは vhost-user virtio-fs を使い、MCP セッションと資格情報をホスト側デーモンへ閉じ込めたまま、利用者やゲストから標準的なファイル操作とプロセス実行（ioctl 経由）で MCP 機能を利用できます。

導入・運用時は、カタログが起動時 1 回限りのスナップショットであること、投影ノード上限（262144）やカタログ・ioctl のバイト予算（64 MiB）、5 秒のツールタイムアウトと遠隔副作用の非一致、そして成否を必ず終了コードで判定する点（失敗診断 JSON も標準出力へ出る）を押さえておくことが重要です。本番マルチテナント用途ではなく開発者向けデモという位置づけを踏まえ、信頼できる MCP サーバーの検証やエージェント実行環境の試作に活用してください。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

### リポジトリ

- [openai/mcpfs](https://github.com/openai/mcpfs)
- [対象コミット 48b359f](https://github.com/openai/mcpfs/commit/48b359f59fb58b7d679594d42dadaa205fd2e62c)
- [README.md（48b359f）](https://raw.githubusercontent.com/openai/mcpfs/48b359f59fb58b7d679594d42dadaa205fd2e62c/README.md)
- [vfs/src/mcp.rs](https://github.com/openai/mcpfs/blob/48b359f59fb58b7d679594d42dadaa205fd2e62c/vfs/src/mcp.rs)
- [ioctl/src/lib.rs](https://github.com/openai/mcpfs/blob/48b359f59fb58b7d679594d42dadaa205fd2e62c/ioctl/src/lib.rs)
- [vfs/src/http.rs](https://github.com/openai/mcpfs/blob/48b359f59fb58b7d679594d42dadaa205fd2e62c/vfs/src/http.rs)
- [virtiofs/src/transport.rs](https://github.com/openai/mcpfs/blob/48b359f59fb58b7d679594d42dadaa205fd2e62c/virtiofs/src/transport.rs)
- [virtiofs/src/fs.rs](https://github.com/openai/mcpfs/blob/48b359f59fb58b7d679594d42dadaa205fd2e62c/virtiofs/src/fs.rs)
- [fusefs/src/main.rs](https://github.com/openai/mcpfs/blob/48b359f59fb58b7d679594d42dadaa205fd2e62c/fusefs/src/main.rs)
- [virtiofs/src/main.rs](https://github.com/openai/mcpfs/blob/48b359f59fb58b7d679594d42dadaa205fd2e62c/virtiofs/src/main.rs)
- [examples/fuse-single/README.md](https://github.com/openai/mcpfs/blob/48b359f59fb58b7d679594d42dadaa205fd2e62c/examples/fuse-single/README.md)
- [examples/qemu-single/README.md](https://github.com/openai/mcpfs/blob/48b359f59fb58b7d679594d42dadaa205fd2e62c/examples/qemu-single/README.md)

### 仕様と関連文書

- [OpenAI Docs MCP](https://developers.openai.com/learn/docs-mcp)
- [MCP Skills 拡張](https://skills.extensions.modelcontextprotocol.io/)
- [QEMU vhost-user backends](https://www.qemu.org/docs/master/system/devices/virtio/vhost-user.html)
- [Apache License 2.0](https://github.com/openai/mcpfs/blob/48b359f59fb58b7d679594d42dadaa205fd2e62c/LICENSE)
