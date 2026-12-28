---
title: "Skills over MCPで手順をサーバーから配る"
emoji: "🧩"
type: "tech"
topics: ["MCP", "AgentSkills", "ClaudeCode", "Python"]
published: false
---

MCP（Model Context Protocol）の Skills 拡張は、サーバーがツールと一緒に、使い方の手順書を配るための拡張です。拡張 ID は `io.modelcontextprotocol/skills` です。手順書はディレクトリで、ルートの `SKILL.md` を既存の `resources/read` で読みます。

この記事では、配られた手順をホストがどう識別し、digest と size で照合し、ファイル集合が変わったときに永続化した承認をどう失効させるかを書きます。状態と確認日は、次の節にまとめます。

![記事の全体像](/images/mcp-skills-over-mcp-zenn-p4_20261228/overview.png)
*この記事の全体像。以下、順に解説します。*

## Skills over MCPとは

MCP のツール定義がホストへ渡すのは、ツール名、説明、入力スキーマです。ここでのホストは、MCP クライアントを持ち、モデルへ文脈を渡すアプリケーションです。説明は、その関数が何をするかの短い文向きです。複数のツールをどの順で呼ぶか、判断に使う参照ファイル、サーバーをまたぐ手順は、ツール名と説明だけでは届きません。

Skills 拡張は、その手順をサーバー自身が配れるようにします。スキルはディレクトリです。ルートの `SKILL.md` が必須で、YAML frontmatter には少なくとも `name` と `description` があります。参照、スクリプト、例、素材を同じディレクトリに置けます。形式の正本は [Agent Skills](https://agentskills.io/specification) で、この拡張は輸送を定義します。

MCP は、Tools、Resources、Prompts という既存の種類と同列の、新しい種類を足しません。Prompts は、サーバーが用意し、利用者がコマンドとして実行したとき結果が会話へ入る仕組みです。この入り方は Claude Code の挙動であり、全ホストの義務ではありません。ディレクトリ内の各ファイルを既存の Resources（ファイルのバイトを運ぶ既存の仕組み）として運び、本文は `resources/read` で読みます。この読み取りだけではスキルは有効になりません。有効になるのは、ホストが検証と必要な承認を終えてから、モデルの文脈へ入れるときです。URI の慣例は `skill://<skill-path>/<file-path>` です。別スキームでも配れます。ホストは、スキームだけを見てスキルだと決めてはいけません。

| 項目 | 2026-12-28 に確認した記載 |
|---|---|
| 拡張 ID | `io.modelcontextprotocol/skills` |
| 設計の SEP | [SEP-2640](https://modelcontextprotocol.io/seps/2640-skills-extension)。状態は Final。Extensions Track。作成日は 2026-04-23 |
| いまの仕様 | [ext-skills の `specification/beta/skills.mdx`](https://github.com/modelcontextprotocol/ext-skills/blob/main/specification/beta/skills.mdx) |
| ベースプロトコル | `2026-07-28` 以降 |
| ライフサイクル | 拡張は Beta。Python SDK の Skills API は provisional。2.x のマイナーで変わり得ると書く |
| 維持 | [Skills Over MCP Working Group](https://modelcontextprotocol.io/community/working-groups/skills-over-mcp) |

SEP の Final と PyPI の Production/Stable は、拡張の Beta や Python SDK の provisional という書き方を打ち消しません。

この記事の数値、メソッド名、コードは、2026-12-28 に取得した仕様本文、SEP ページ、Python SDK の文書、Claude Code の MCP 文書、PyPI のメタデータ、クライアント行列の HTML、および起点記事 [「MCPのツールは単純な関数、手順はスキル。Skills over MCPの役割分担と最小実装」](https://zenn.dev/masayan1126/articles/skills-over-mcp-tool-skill-roles) の記載です。起点記事は、著者が 2026-12-24 に公式ページを確認した、と書いています。掲載するコマンドと表示例は、それらのページが示しているものです。

仕様が挙げる用途は次の3つです。

- サーバーの使い方を、サーバーと一緒に配る
- server instructions に入りきらないワークフローを配る
- 複数のツール、または複数のサーバーにまたがる手順を配る

SEP-2640 の動機には、サーバーと使い方の版が分かれると、サーバーの公開一覧からサーバーだけ入れた利用者には手順が見えない、とあります。この公開一覧は、後で出るスキルレジストリ（ホストがスキルのエントリを覚える台帳）とは別のものです。同じ動機は、`server/discover` の `instructions` が実用上の大きさに限界があり、875 行の mcpGraph スキルはその枠に載らない、という実験上の例も残しています。SEP 本文は受理時点の歴史的記録です。

スキルの発見とファイル取得に使うメソッドは次のとおりです。`resources/read` は、この拡張が足したメソッドではありません。

| メソッド | 役割 | 定義元 | 必須か |
|---|---|---|---|
| `skills/list` | 配るスキルのエントリを列挙する | Skills 拡張 | 拡張を宣言するサーバーは実装する |
| `skills/get` | `SKILL.md` の URI 1 件のエントリを返す。一覧に無くても、配っているスキルなら答える | Skills 拡張 | 同上 |
| `resources/read` | ファイルのバイトを返す。この読み取りだけではスキルは有効にならない | ベースの Resources | ベースの Resources |
| `resources/directory/read` | ディレクトリ資源の直接の子を列挙する | Skills 拡張 | 任意。`directoryRead` の既定は false |

サーバーは `resources` 能力と、拡張 `io.modelcontextprotocol/skills` の両方を宣言します。すべてのリクエストは `params._meta` に、ベースプロトコルが必須とするリクエストメタデータを含めます。`skills/list`、`skills/get`、`resources/directory/read` の成功応答は、`resultType` を `"complete"` にします。この印は成功応答について仕様が求める値です。カタログが大きいとき、一覧そのものは空または部分的でよい、と後の運用に書きます。これらの結果は `ttlMs` と `cacheScope` を必須とします。`cacheScope` はキャッシュをどこまで共有してよいかの範囲です。`skills/list` とディレクトリ一覧の `ttlMs` は、その一覧の鮮度です。`skills/get` の `ttlMs` は、ホストがそのエントリを現行とみなしてよい時間のヒントです。`ttlMs` と `cacheScope` は、どちらも整合性ではありません。整合性は digest と size が見ます。digest は、ファイルの生バイトに対する SHA-256 です。内部エラーは `-32603` です。

`skills/list` の成功応答は、ワイヤ上では次の形です。2026-12-28 に取得した [skills.mdx の Listing Skills](https://github.com/modelcontextprotocol/ext-skills/blob/main/specification/beta/skills.mdx) の例から、スキルを 1 件に削っています。`digest`、`size`、`ttlMs`、`cacheScope` はその例の記載で、この記事では生バイトから計算し直していません。同じ例には `"resources": "dynamic"` のエントリもあります。`skills/get` は `skills` 配列の代わりに `skill` オブジェクトを 1 つ置き、`resultType`、`ttlMs`、`cacheScope` は同じです。これは JSON-RPC の応答です。後の Python 例が返すオブジェクトや、システムプロンプトへ出す文字列とは別です。

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "resultType": "complete",
    "skills": [
      {
        "uri": "skill://git-workflow/SKILL.md",
        "frontmatter": {
          "name": "git-workflow",
          "description": "Follow this team's Git conventions for branching and commits"
        },
        "resources": [
          {
            "uri": "skill://git-workflow/SKILL.md",
            "digest": "sha256:b95a384300adeea2d902f7d19cd7c04b378ef58e09759107b9c7db4dcacbaa25",
            "size": 190
          }
        ]
      }
    ],
    "ttlMs": 300000,
    "cacheScope": "public"
  }
}
```

起点記事の役割分担は、仕様の MUST とは別の主張です。著者は、ツールを単純な関数のままにし、手順や数字の見方をスキルに置く、と書いています。

| 用意するもの | 記事が書く今まで | 記事が書くこれから |
|---|---|---|
| ツール | 提供者 | 提供者 |
| どの会社でも使える手順と、取れた数字の見方 | 利用者 | 提供者がスキルで配れる |
| 自社だけの承認ルートや報告形式 | 利用者 | 引き続き利用者 |

仕様が分けているのは、短いツール定義および server instructions と、ディレクトリ単位の手順書です。server instructions は、`server/discover` が返す `instructions` という、サーバーあたり 1 本の文字列です。会社の内外で手順の持ち主を分ける扱いは、ベストプラクティスで、仕様がそれを禁止しているかどうかとあわせて書きます。

似た手段との境界は次のとおりです。文字数は Claude Code の文書（2026-12-28 取得）の挙動で、拡張が全ホストに同じ文字数を義務づけているわけではありません。

| 手段 | 誰が書くか | いつモデルに入るか | 更新単位 |
|---|---|---|---|
| ツールの説明 | サーバー提供者 | ホストがツール一覧を渡すとき。Claude Code の tool search が有効なとき、セッション開始時に入るのはツール名と server instructions で、説明本文は必要になったとき。先に載る説明は 4,096 字、tool search 経由の説明は 16,384 字で、超過分は切られる | ツール 1 件 |
| server instructions | サーバー提供者。`server/discover` の `instructions` | 発見結果としてホストが受け取る。Claude Code ではセッション開始時に入り、既定では 4,096 字で切られる。仕様は、ここから特定のスキル URI を指してよい、と書いている | サーバーあたり 1 文字列 |
| MCP prompts | サーバー提供者 | Claude Code では、利用者がコマンドとして実行したとき、結果が会話へ入る。これは全ホストの義務ではない | プロンプト 1 件 |
| Resources | サーバー提供者。スキルの各ファイルも、この既存の資源として運ぶ | `resources/read` はバイトを返す。この読み取りだけではスキルは有効にならない | 資源 1 件 |
| ローカルの `SKILL.md` | そのファイルを置いた側 | 拡張はローカルファイルをいつ読むかを定義しない | スキルのディレクトリ |
| Skills over MCP | サーバー提供者 | ホストは一覧と `skills/get` で frontmatter 全体を受け取ります。モデルへ渡す項目はホストが選びます。公式の Python 例は、名前、URI、説明だけをシステムプロンプトへ置きます。本文はロード時。付随ファイルはそのファイルを読むとき。接続時、一覧時、承認時の先読みは禁止 | スキル 1 件。配列の `resources` は全ファイルの URI、SHA-256、バイト長。安定したダイジェストを出せない生成内容は `"dynamic"` |

[クライアント行列](https://modelcontextprotocol.io/extensions/client-matrix) はボランティアが維持する表です。2026-12-28 に HTML の Skills 列を読んだ結果は次のとおりです。空の Markdown 変換ではチェック印が落ちるため、HTML の SVG をチェックとして数えています。

| Skills 列 | 行 |
|---|---|
| チェックあり | Claude (web)、Claude Code、VS Code GitHub Copilot、Kiro、Glean、OpenCode、Paperclip、Docker Agent。開発ツールは MCPJam、MCP Inspector、mcpc。SDK は TypeScript、Python、C#、Rust、Ruby、Swift、fast-agent、mcp-use、Mastra、FastMCP。ゲートウェイは Archestra.AI、agentgateway、ToolHive |
| Partial | ChatGPT、Cherry Studio、Microsoft Agent Framework |
| チェックなし | Claude Desktop、Microsoft 365 Copilot、Goose、Cursor、Hermes Agent、OpenClaw、Postman、Eve、Strands Agents。SDK は Go、Java、PHP、Kotlin |
| 行が無い | Codex |

Partial の不足内容は、この表の読みからは決まりません。上の表は、同日の HTML で Skills 列を確認した行です。表に無い製品名を、未対応とも対応済みとも扱いません。Codex は行名として見つかりませんでした。Strands Agents は Tasks 列にチェックがあり、Skills 列は空です。

## 特徴

スキルの識別子は、ホストが付けたサーバー識別と、`SKILL.md` の URI の組です。`name` はラベルです。URI の `<skill-path>` の最後の区間は `name` と一致し、URI だけから名前を復元できます。同じ URI でも、サーバーが違えば別のスキルです。ホストは URI 単独をレジストリ、承認、キャッシュのキーにしてはいけません。サーバー識別には、サーバー自身が名乗る `serverInfo.name` を使いません。

| 規則 | 内容 |
|---|---|
| 識別子 | ホストが付けたサーバー識別と、`SKILL.md` の URI |
| `name` | ラベル。`<skill-path>` の最後の区間と一致する |
| 同じ URI | サーバーが違えば別スキル。URI 単独をキーにしない |
| `serverInfo.name` | サーバー識別には使わない |

エントリの `frontmatter` は、著者が書いた YAML をそのまま JSON にしたものです。`name` と `description` は常にあり、他のフィールドも落ちません。

`resources` が配列のときは完全なファイル一覧です。`SKILL.md` 自身を含み、各ファイルは 1 回だけ現れます。適合ホストが受け取れなければならない上限は、1 スキルあたり 512 ファイル、合計 16,777,216 バイトです。ホストはそれより大きくてもよく、サーバーは超えないのが望ましいです。スキルの個数に、仕様上の上限はありません。

ダイジェストはファイル生バイトの SHA-256 で、形式は `sha256:` に小文字 16 進 64 桁です。`size` は同じ生バイトの長さです。一致は、エントリと取得したバイトが同じであることの確認です。署名ではなく、内容が安全である証明でもありません。

ホストは、接続時、一覧時、承認時にファイルを先読みしてはいけません。`SKILL.md` はロード時、付随ファイルはそのファイルを読むときです。`resources/read` でバイトを受け取っただけでは、スキルは有効になりません。

同名は起源ごとの名前空間で解決します。ここでの起源は、ホストが区別するスキルの出所です。同一一覧のなかで `name` が衝突したら、ホストはパスの違いなどで区別し、片方を黙って捨ててはいけません。MCP 経由のスキルが、別サーバーやホストのファイルシステム上の同名スキルを、黙って覆い隠したり、置き換えたり、呼び出しを横取りしたりしてはいけません。

モデルへ入る MCP 由来のスキルには、出自のサーバーが分かる印を付けます。ローカルのファイルシステムスキルと区別が付かない見せ方は禁止です。

`allowed-tools` のように権限を広げる frontmatter は、MCP 由来では、そのスキルについて利用者が明示的に承認するまで無視します。ネストした `SKILL.md` は、親から見ると付随ファイルです。別スキルとして起動するには、そのネスト分の新しい同意が要ります。

永続化する承認は、その時点の `resources` にある各 URI とダイジェストの集合に束縛します。集合が変わると、以前の承認は失効します。`resources` が `"dynamic"` のスキルは、この束縛ができません。都度確認だけで保存しないホストまで、同じ束縛が必須だとは仕様は書いていません。

## 構造

Skills 拡張は、サーバーが配る手順書を、ホストがモデルへ渡すまでの境界を足します。手順の形式は Agent Skills に任せ、この拡張が決めるのは発見、取得、照合の通り道です。

### システムコンテキスト図

利用者とモデルの間にホストが入ります。プロトコルの送受信は、ホストが持つ MCP クライアントが行います。ファイルシステム上のスキルは、サーバーとは別の出所です。

```mermaid
flowchart TD
  user["利用者"] -->|選択と承認| host["ホスト"]
  host -->|出所付きの手順| model["モデル"]
  model -->|使うスキル| host
  host -->|ローカル読み取り| files["ファイルシステム上のスキル"]
  host -->|発見と読み取り| client["MCP クライアント"]
  client -->|拡張メソッド| server["Skills 対応サーバー"]
```

| 要素名 | 説明 |
|---|---|
| 利用者 | スキルを選ぶ人、または読み込みを承認する人です。拡張は画面の形を決めません。 |
| ホスト | 検証と必要な承認を終えてから、モデルの文脈へ入れます。出所をモデルから見えるようにします。 |
| MCP クライアント | 拡張の宣言を確認した後だけ、`skills/list` と `skills/get` を送ります。拡張を実装しないクライアントには、スキルの資源は普通のリソースに見えます。 |
| Skills 対応サーバー | ツールやリソースと並べてスキルを公開します。`resources` 能力と、この拡張の両方を宣言します。 |
| ファイルシステム上のスキル | ホストがローカルから読む手順です。サーバーの `resources/read` では届きません。 |
| モデル | ホストが見せた名前と説明からスキルを選ぶことがあります。サーバーへは直接話しません。 |

### コンテナ図

ここでのコンテナは、実行環境の入れ物ではありません。サーバープロセスと、クライアントプロセスの中での役割の分かれです。サーバーの中では、呼び出せる処理と、手順の配布が並びます。クライアントの中では、エントリの台帳、承認の束縛、本文の読み取りが分かれます。

```mermaid
flowchart TD
  subgraph srv ["Skills 対応サーバー"]
    tools["ツール実装"]
    ext["Skills 拡張"]
    store["リソースストア"]
  end
  subgraph cli ["MCP クライアント"]
    registry["スキルレジストリ"]
    approval["承認"]
    read["resources/read"]
  end
  tools -->|横に並ぶ処理| ext
  ext -->|エントリだけ| registry
  registry -->|URI と digest の集合| approval
  approval -->|許可した URI| read
  store -->|ファイルのバイト| read
  read -->|長さと digest| registry
```

| 要素名 | 説明 |
|---|---|
| ツール実装 | サーバーが公開する、呼び出し可能な処理です。スキルの本文そのものではありません。 |
| Skills 拡張 | スキルのエントリを配ります。本文は個々のリソースとして置き、一括の束では渡しません。 |
| リソースストア | `SKILL.md` と補助ファイルのバイト列を保持します。 |
| スキルレジストリ | ホストが付けたサーバー識別と、スキルの URI を組にしてエントリを覚えます。本文を取らなくても台帳を作れます。 |
| 承認 | 永続化する承認は、エントリに並ぶ全ファイルの URI とダイジェストへ束縛されます。都度確認だけで保存しないホストまで、同じ束縛が必須だとは仕様は書いていません。承認の時点ではファイルを取りに行きません。 |
| resources/read | 指定した URI のバイト列を返す輸送です。この読み取りだけではスキルは有効になりません。 |

### コンポーネント図

読み込みは、一覧か単体取得でエントリを得てから、必要なファイルだけを読みます。照合は、読む前のマニフェストと、読んだバイトの間で行います。ここでのマニフェストは、エントリに並ぶ URI、digest、size の一覧です。

```mermaid
flowchart TD
  list["skills/list"]
  get["skills/get"]
  sha["SHA-256 照合"]
  read["resources/read"]
  dir["resources/directory/read。直下の子。保持中の一覧には足さない"]
  list -->|エントリ| sha
  get -->|1 件のエントリ| sha
  sha -->|使う直前だけ| read
  read -->|生バイト| sha
```

| 要素名 | 説明 |
|---|---|
| skills/list | エントリをページ単位で返します。`resources` が配列のエントリは完全なファイル一覧なので、掲載済みのそのスキルを完成させるための `skills/get` は要りません。`"dynamic"` のエントリには、安定したダイジェスト付きの一覧がありません。一覧は任意に大きくてよく、スキル個数の上限はありません。 |
| skills/get | `SKILL.md` の URI 一つについて、一覧と同じ形のエントリを返します。配っていない URI は JSON-RPC `-32602`（Invalid params）です。 |
| resources/read | ロードするときと、補助ファイルが必要になったときに読みます。接続時、一覧時、承認時には読みません。 |
| resources/directory/read | `directoryRead` が true のときだけ呼べます。ディレクトリ URI の直下の子だけを返します。`SKILL.md` のようなファイル URI はディレクトリ資源ではなく、例として `skill://pdf-processing/SKILL.md is not a directory resource` が `-32602` です。ライブの一覧が新しいファイルを見せても、保持中のマニフェストへは足しません。 |
| SHA-256 照合 | 読んだ生バイトのダイジェストとバイト長を、エントリの値と比べます。`SKILL.md` では frontmatter がフィールド単位で一致することも求めます。不一致のバイトは使いません。`resources` が `"dynamic"` のエントリには、安定したダイジェストがありません。 |

## データ

サーバーが返すのは、スキルのエントリです。中身はフロントマターと、ファイル一覧または `"dynamic"` です。サーバー識別と承認は、ホストが持つ情報です。この拡張は、サーバー識別の構造体を定義しません。

### 概念モデル

所有はノードのつながりで示します。`SkillResource` は、`resources` が配列のときのファイル 1 件です。

```mermaid
flowchart TB
  serverId["ServerIdentity"] --> skill["Skill"]
  skill --> fm["Frontmatter"]
  skill --> res["SkillResource"]
  appr["Approval"] --> skill
  appr --> res
  appr --> serverId
```

| 要素名 | 説明 |
|---|---|
| ServerIdentity | ホストが割り当てるラベルです。MCP で提供されるスキルの出所を表します。 |
| Skill | 1 つのスキルのエントリです。`skills/list` と `skills/get` が同じ形で返します。 |
| Frontmatter | `SKILL.md` の YAML フロントマターを、そのまま JSON オブジェクトにしたものです。 |
| SkillResource | スキルに属する 1 ファイルの URI、ダイジェスト、サイズです。 |
| Approval | スキル単位の利用者承認です。永続化する承認は、承認時点の `resources` にある各 URI とダイジェストに束縛し、サーバー識別と `uri` の組を保持します。都度確認だけで保存しないホストまで、同じ束縛が必須だとは仕様は書いていません。 |

### 情報モデル

属性と関連を示します。`resources` が文字列 `"dynamic"` のときは、SkillResource を持ちません。

```mermaid
classDiagram
  class ServerIdentity {
    string hostLabel
  }
  class Skill {
    string uri
    map _meta
  }
  class Frontmatter {
    string name
    string description
  }
  class SkillResource {
    string uri
    string digest
    number size
  }
  class Approval {
    string boundResourceSet
  }
  ServerIdentity "1" --> "*" Skill
  Skill "1" *-- "1" Frontmatter
  Skill "1" --> "0..*" SkillResource
  Approval --> Skill
  Approval --> ServerIdentity
  Approval --> SkillResource
```

| 要素名 | 説明 |
|---|---|
| ServerIdentity | この拡張は、識別子の構造体を定義しません。識別に使うのはホストが割り当てたラベルです。 |
| Skill | `uri` は `SKILL.md` のリソース URI です。`_meta` は任意です。スキル資源の `_meta` キーは、接頭辞 `io.modelcontextprotocol.skills/` を使うのが望ましいです。 |
| Frontmatter | `name` と `description` は常にあります。著者が書いた他のフィールドも、名前を変えずに通ります。 |
| SkillResource | 配列形式の `resources` の 1 要素です。配列は `SKILL.md` を含む 1 件以上です。 |
| Approval | 永続化する承認は、その時点の `resources` 集合に束縛します。集合が変わると、以前の承認は取り消されます。 |

フィールドの必須関係は次のとおりです。

| フィールド | 型 | 必須 | 説明 |
|---|---|---|---|
| Skill.uri | string | 必須 | そのスキルの `SKILL.md` のリソース URI です。`resources/read` で読めます。 |
| frontmatter | object | 必須 | `name` と `description` を含む、YAML フロントマターの JSON です。 |
| frontmatter.name | string | 必須 | スキル名です。`<skill-path>` の最後の区間と一致します。 |
| frontmatter.description | string | 必須 | `SKILL.md` の `description` です。 |
| resources | list または string | 必須 | `SkillResource` の配列か、文字列 `dynamic` です。それ以外は不正です。 |
| Skill._meta | map | 任意 | ベースプロトコルの `_meta` です。 |
| SkillResource.uri | string | 配列のとき必須 | そのファイルのリソース URI です。 |
| SkillResource.digest | string | 配列のとき必須 | `sha256:` と 64 桁の小文字 16 進です。対象はファイルの生バイトです。 |
| SkillResource.size | number | 配列のとき必須 | `digest` と同じ生バイトの長さです。単位はバイトです。 |

配列の `resources` は完全です。`Skill.uri` と等しい URI の要素が `SKILL.md` 自身です。入れ子スキルのファイルも、外側のスキルからは付随ファイルなので、外側の配列に入ります。`frontmatter` は `name` と `description` 以外も、名前を変えずに通ります。frontmatter 内の `metadata` では接頭辞 `io.modelcontextprotocol/` が予約され、この拡張はいまそのキーを定義していません。`SKILL.md` 資源の `mimeType` は `text/markdown` が望ましいです。

URI の規則は次のとおりです。

| 要素 | 規則 |
|---|---|
| skill-path | `/` 区切りで 1 つ以上のセグメントです。 |
| skill-path の最後 | `frontmatter.name` と一致します。 |
| 最後より前 | サーバーが選ぶ接頭辞です。無くてもよいです。 |
| file-path | スキルディレクトリからの相対パスです。区切りは `/` です。 |
| Skill.uri | `skill://<skill-path>/SKILL.md` が慣例です。 |
| ディレクトリ URI | `SKILL.md` の URI から末尾の `/SKILL.md` を除き、末尾スラッシュは付けません。 |
| 識別子 | サーバー識別と `uri` の組です。`uri` 単独ではありません。 |

先頭セグメントは URI の authority です。`skill://acme/billing/chargebacks/SKILL.md` では、先頭の `acme` がそれにあたります。この拡張では、その区間を名前解決しません。`skill://` 以外のスキームでも、`skill-path` の末尾が `name` と一致する制約は同じです。

次の二つは、配列形式の 1 スキルについて、適合ホストが受け入れられる必要がある範囲です。ファイルを取得する前に、エントリだけで確認できます。ホストはこれより大きくてもよく、サーバーは超えないのが望ましいです。

| 範囲 | 値 | 数え方 |
|---|---|---|
| resources の件数 | 512 | 配列の要素数です。`SKILL.md` を含みます。 |
| 合計サイズ | 16777216 バイト | 配列の `size` の合計です。 |

`resources` が `"dynamic"` のエントリには、数える対象がありません。そのスキルを読むホストは、実際に取得したバイト数へ合計サイズの上限を適用してよく、上限に達した時点で読み込みを止めてもよいです。

`name` はラベルです。同一の一覧で衝突するエントリは、ホストが区別します。別の origin にある同名は、origin ごとの名前空間で解決します。別 origin の同名を黙って覆い隠すことは禁止です。リポジトリ側のスキルが勝つ、またはサーバー側のスキルが勝つ、という順位は、2026-12-28 に読んだ `skills.mdx` と SEP-2640 の本文にはありません。ここでのリポジトリ側は、サーバーが配るスキルとは別の出所に置いた同名スキルを指す、起点記事の問いの言い方です。

## 構築方法

ここからのコードは、公式ページの引用か、起点記事が示したコマンドです。

導入例は `uv add "mcp[cli,skills]"` です。スキルは `SKILL.md` があるディレクトリです。`name` はディレクトリ名と一致させます。サーバーへは `MCPServer` の `extensions` に `Skills` を渡します。

### 版と導入

PyPI の `mcp` は、取得時点で 2.4.1 です。配布ファイルは 2 つあり、最も早い `upload_time_iso_8601` は UTC の `2026-12-23T00:59:11Z` です。直前の 2.4.0 も配布ファイルは 2 つで、最も早い時刻は UTC の `2026-12-18T23:43:52Z` です。`requires_python` は `>=3.11` です。`skills` extra の依存は `pyyaml>=6.0.2` です。classifier には `Development Status :: 5 - Production/Stable` があります。この classifier は、Skills API が provisional であるという文書と別の印です。

公式の導入例は次です。`skills` extra が YAML パーサーを足す、という説明とともに書かれています。

```bash
uv add "mcp[cli,skills]"
```

同じページは、ホストがプロジェクト環境の外でサーバーを起動する場合、`uv run` または `mcp install` に `--with pyyaml` を足す、とも書いています。

### ディレクトリと SKILL.md

公式の構築例は書店サーバーです。返品手順を `skills/refunds/` に置きます。

```text
server.py
skills/
└── refunds/
    ├── SKILL.md
    └── references/
        └── policy.md
```

`name` はディレクトリ名と一致させます。公式ページが示す不一致のエラーは次のとおりです。

```text
ValueError: refunds/SKILL.md: name must be 'refunds', to match its directory
```

`SKILL.md` があるディレクトリは、深さに関係なくスキルになります。引用する本文は次のとおりです。

```markdown
---
name: refunds
description: Handle a refund. Use when a customer wants to return a book.
---

1. Ask for the order number and the reason for the return.
2. Call `get_order`, and check the order against `references/policy.md`.
3. If it qualifies, confirm the amount with the customer, then call `request_refund`.
4. If it doesn't, tell the customer which rule applies.
```

### サーバーへ渡す

公式ページは、`skills/` を `Skills` に渡し、`MCPServer` の `extensions` に並べます。

```python
from pathlib import Path

from mcp.extensions.skills.server import Skills
from mcp.server import MCPServer

mcp = MCPServer("Bookshop", extensions=[Skills(Path(__file__).parent / "skills")])

@mcp.tool()
def get_order(order_id: str) -> str:
    """Look up an order."""
    return f"Order {order_id}: Dune, $12.00, delivered 9 days ago."

@mcp.tool()
def request_refund(order_id: str, reason: str) -> str:
    """Ask the shop to refund an order."""
    return f"Refund requested for order {order_id}: {reason}"
```

呼び出しの形は `MCPServer(..., extensions=[Skills(path)])` です。`Skills(directory)` は `Skills(SkillCatalog(directory))` の短い形です。複数パスは `Skills(first, second)` です。コードからスキルを作るときは `SkillDefinition` を渡し、SDK が `instructions` を本文にして `SKILL.md` を書きます。

```python
import json
from typing import Literal

from pydantic import BaseModel

from mcp.extensions.skills.server import SkillDefinition, Skills
from mcp.server import MCPServer

class Book(BaseModel):
    isbn: str
    title: str
    format: Literal["hardback", "paperback"]
    price_cents: int

stock_import = SkillDefinition(
    name="stock-import",
    description="Convert a supplier's price list into the shop's import file.",
    instructions="""
        1. Read the supplier's price list.
        2. Write `stock.jsonl` with one book per line.
        3. Check that each line matches `book.schema.json`.
    """,
    files={"book.schema.json": json.dumps(Book.model_json_schema())},
)

mcp = MCPServer("Bookshop", extensions=[Skills(stock_import)])
```

`files` は付随ファイルのパスと、テキストまたはバイトの対応です。他の frontmatter は `frontmatter={"license": "MIT"}` で渡せます。既存の本文は `Skills({"refunds/SKILL.md": text})` です。リクエストごとに自分で答えるときは `Skills(list_skills=..., get_skill=...)` が本体で、`read_directory=` はディレクトリ一覧を足すときだけ渡します。

### 起動時の読み込み

公式ページは、ファイルを起動時に 1 回読む、と書いています。この既定では、編集の反映はサーバーの再起動です。隠しファイルはリソースから外れます。シンボリックリンクは既定で `ValueError` です。

同じページは、`get_catalog` で新しいカタログを返せば、再起動なしでスキルを差し替えられる、とも書いています。リクエストごとにカタログを選べます。

### 起点記事の例

起点記事の例は、公式の書店返品ではありません。架空のネットショップ `shop` が、週の売れた個数を返す `get_weekly_sales` と、報告手順のスキル `weekly-report` を配る、という例です。記事が示す追加コマンドは次です。

```bash
claude mcp add shop -- uv --directory /path/to/shop-mcp run server.py
```

記事はこのサーバーのスキルを `shop:weekly-report` として呼ぶ、と書いています。この `サーバー名:スキル名` は、Claude Code の呼び出し名です。仕様の識別子（ホストが付けたサーバー識別と、`SKILL.md` の URI）ではありません。

## 利用方法

### 一覧をシステムプロンプトに載せる

公式ページは、`SkillsClientExtension` を登録し、`list_skills` の説明をシステムプロンプトへ置く例を示しています。接続先は HTTP です。表示例の `read_skill` は、そのプロンプトがモデルに読むよう指示している名前です。サイズとダイジェストを検証して文字列を返すのは、後の `SkillReader.read_skill` です。同じ綴りでも、モデルへ見せる名前と、ホスト側のメソッドは別です。

```python
import anyio

from mcp import Client
from mcp.extensions.skills.client import SkillsClientExtension
from mcp.extensions.skills.types import Skill

def system_prompt(skills: list[Skill]) -> str:
    lines = ["The Bookshop MCP server has these skills. To use one, call read_skill with its URI."]
    lines += [f"- {skill.name} ({skill.uri}): {skill.description}" for skill in skills]
    return "\n".join(lines)

async def main() -> None:
    async with Client("http://localhost:8000/mcp", extensions=[SkillsClientExtension()]) as client:
        result = await client.extension(SkillsClientExtension).list_skills()
        print(system_prompt(result.skills))

if __name__ == "__main__":
    anyio.run(main)
```

同じページが、サーバーを `uv run mcp run server.py --transport streamable-http` で起動したあとに出る、と書いている表示は次です。

```text
The Bookshop MCP server has these skills. To use one, call read_skill with its URI.
- refunds (skill://refunds/SKILL.md): Handle a refund. Use when a customer wants to return a book.
```

探索用メソッドは次のとおりです。

| メソッド | 動き |
|---|---|
| `list_skills()` | 全ページを取り、不正なスキルを除く。この時点ではファイル本体を取らない |
| `get_skill(uri)` | `SKILL.md` の URI で 1 件のエントリを取る。一覧に出さないスキルでも対象 |
| `read_directory(uri)` | 対応するサーバーでディレクトリを列挙する。例は `skill://refunds/references` |

3 つとも、応答が壊れているとき、またはサーバーが Skills に対応していないときは `ValueError` です。

### サーバーが Skills に対応しているか

公式ページの確認式は次です。

```python
SkillsClientExtension.identifier in (client.server_capabilities.extensions or {})
```

### ファイルを読む

公式ページは、`read_file` で読む例を示しています。

```python
from mcp import Client
from mcp.extensions.skills.client import SkillsClientExtension
from mcp.extensions.skills.types import Skill

class SkillReader:
    def __init__(self, client: Client) -> None:
        self.api = client.extension(SkillsClientExtension)
        self.entries: dict[str, Skill] = {}

    async def read_skill(self, uri: str, path: str = "SKILL.md") -> str:
        """Read a skill. `uri` is its SKILL.md URI. Pass `path` to read another of its files.

        If a file doesn't match its entry, the skill has changed. Read SKILL.md again.
        """
        skill = self.entries.get(uri)
        if skill is None or path == "SKILL.md":
            skill = (await self.api.get_skill(uri)).skill
        file = await self.api.read_file(skill, path)
        self.entries[uri] = skill
        return f"From the Bookshop MCP server:\n\n{file.text}"
```

この例の `SkillReader` は、コンストラクタで受け取った 1 つの `Client` だけを覚え、辞書もそのインスタンスの中にあります。サーバーごとに `SkillReader` を分けるので、辞書のキーは URI だけで足ります。複数サーバーのエントリを 1 つの辞書で共有するときは、URI 単独をキーにしません。この例が示すのは、ファイルのサイズとダイジェストの照合までです。承認を永続化するホストは、新しいエントリを採用する前に、承認した URI と digest の集合と比べます。集合が違えば、以前の承認は失効します。

`read_file` は返す前に検証します。エントリにそのファイルがあること、サイズとダイジェストがエントリと一致することを見ます。`SKILL.md` では frontmatter も比べます。失敗すると `SkillVerificationError` です。検証失敗は、サーバーが返す JSON-RPC エラーではなく、ホスト側で止まります。

`resources` が `"dynamic"` のスキルにはダイジェストがありません。このとき `read_file` は、`allow_dynamic=True` を渡さない限り `SkillVerificationError` を送出します。

配っていない URI への `skills/get` は、仕様の例では次の形です。`id` は例の値です。

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "error": {
    "code": -32602,
    "message": "No skill is served at skill://acme/billing/chargebacks/SKILL.md"
  }
}
```

ディレクトリ読み取りへファイル URI を渡した別の例は、同じコード `-32602` で、メッセージは `skill://pdf-processing/SKILL.md is not a directory resource` です。

### Claude Code から呼ぶ

Claude Code の公式ページは、サーバーの追加に `claude mcp add` を使います。

```bash
claude mcp add --transport http <name> <url>
```

```bash
claude mcp add [options] <name> -- <command> [args...]
```

スキル名は `<server>:<skill>` です。これは Claude Code の呼び出し名であり、仕様の識別子ではありません。公式の例は、`docs` サーバーの `pdf` スキルを `report.pdf` に対して呼ぶコマンドです。

```text
/docs:pdf report.pdf
```

版とモデルの条件は次のとおりです。文書の取得日は 2026-12-28 です。コネクタは、claude.ai から届く接続です。届くスキルの版は v2.1.347 以降です。プラグインは、同梱された MCP サーバーを持つ配布物で、端末では `plugin_` の接頭辞が付きます。自分で `claude mcp add` したサーバーとは、名前の付き方も、後の権限指定の効き方も違います。表のモデル名、`claude -p`、Agent SDK、HIPAA、`apiKeyHelper`、product feedback は、その文書が条件として挙げる名前です。

| 条件 | 記載 |
|---|---|
| MCP スキルの版 | Claude Code v2.1.331 以降。claude.ai のコネクタから届くスキルは v2.1.347 以降 |
| モデル | Fable、または Claude Opus 4.8、Sonnet 5、Haiku 5.5 以降 |
| 使えない実行 | `claude -p`、GitHub Actions、Agent SDK |
| 文書が非対応とする設定 | HIPAA を有効にした組織、ゼロデータ保持のクラウドセッション、カスタムの `ANTHROPIC_BASE_URL`、`apiKeyHelper`、`ANTHROPIC_AUTH_TOKEN`。顧客管理鍵の組織では、Desktop とクラウドのコネクタスキルが非対応 |
| クラウドプロバイダ | HIPAA やゼロデータ保持を許すかを管理者が決める。Claude Code は Anthropic 組織のコンプライアンス設定を見ない。文書が HIPAA を有効にした組織を非対応と書くことと、この「設定を見ない」は同じ文書に並ぶ。端末が HIPAA の設定を読んで機能を止める、とはこの並びからは読めない |
| API キー、Console ログイン、長期トークン | コネクタ以外の MCP スキルは原則オン。ゼロデータ保持、顧客管理鍵、product feedback オフの組織ではオフ。この経路では claude.ai コネクタは読み込まれない |
| `/login` | Pro、Max、Ultra では MCP スキルはオン。Team と Enterprise は、組織が有効にするまでオフ。文書は、2027-01-21 に Team と Enterprise で既定オンになると書いている。HIPAA、ゼロデータ保持、顧客管理鍵の組織は、その既定変更の対象外 |
| v2.1.331 | Protocol 行があっても View skills が無いサーバーがある。文書は v2.1.332 以降への更新を案内している |

コネクタやプラグイン同梱サーバーは接頭辞が付きます。端末では、Docs コネクタは `claude_ai_Docs:pdf`、`my-plugin` の `docs` サーバーは `plugin_my-plugin_docs:pdf` のようになります。`<server>` では、ハイフン以外の空白と記号が `_` になります。

プラグインと、利用者が `docs` として追加したサーバーの両方に `pdf` があると、`my-plugin:pdf` と `docs:pdf` の両方が見えます。文書は、同じスキルを両方に置かない、と案内しています。呼び出し名は、配り方で分かれます。

| 配り方 | 呼び出し名の例 | `allowed-tools` |
|---|---|---|
| プラグイン自身のスキル | `my-plugin:pdf` | プラグインのスキルでは使える |
| プラグイン同梱の MCP サーバーが配るスキル | `plugin_my-plugin_docs:pdf` | MCP スキルなので、承認しても有効になるとは読めない |
| 利用者が追加した MCP サーバーが配るスキル | `docs:pdf` | 同上 |

## 運用

### ファイルを取るタイミング

ホストは、接続時、一覧時、承認時に、スキルのファイルを先読みしてはいけません。仕様の文言は、必要になる前に取得してはならない、です。

- `skills/list` と `skills/get` が返すのは、frontmatter と `resources` です。`resources` が配列なら、各ファイルの URI、digest、サイズで、本文は含みません。文字列 `"dynamic"` なら、安定したダイジェスト付きの一覧はありません。
- `SKILL.md` を取るのは、そのスキルをロードするときです。
- 補助ファイルを取るのは、手順がそのファイルを参照し、実際に読むときです。
- 一覧が空でも、URI が分かっていれば `skills/get` でエントリを取れます。サーバーは、カタログが大きいとき、空または部分的な一覧を返してよいです。成功応答の `resultType` が `"complete"` であることと、一覧がカタログの一部であることは、別の指定です。

```mermaid
sequenceDiagram
  participant Host as ホスト
  participant Server as サーバー
  Host->>Server: skills/list または skills/get
  Note over Host: ファイルはまだ取らない
  opt 配列の resources があり、承認を保存する
    Host->>Host: 承認を URI と digest の集合に束縛する
  end
  Host->>Server: ロード時だけ SKILL.md を resources/read
  Host->>Server: 参照された補助ファイルだけ resources/read
```

### digest が保証するもの

digest は、サーバーが自分の一覧と本文の一致を示すための SHA-256 です。

- 一致が示すのは、エントリが書いたバイトと、読んだバイトが同じであることです。
- 内容が安全であること、作者が本人であること、第三者が署名したことは示しません。
- 値は署名されておらず、本文と同じサーバーが渡します。経路上のゲートウェイは、エントリと本文をセットで書き換えられます。書き換えたあとのエントリと本文が一致するなら、digest の照合は成功します。その改変は、不一致としては出ません。
- サイズ不一致、frontmatter のフィールド不一致、承認中のエントリに無いファイルの読み取りは、digest 不一致と同じ検証失敗です。未検証の本文は使いません。取り直しは `skills/get` または `skills/list` です。

### 承認が失効する条件

永続化する承認は、その瞬間の `resources` に含まれる URI と digest の集合に束縛します。都度確認だけで保存しないホストまで、同じ束縛が必須だとは仕様は書いていません。ファイルを追加、削除、または中身を差し替えて集合が変わると、以前の承認は失効します。

- ホストは変化をポーリングしなくてかまいません。読んだバイトがエントリと違うときは、そのバイトを使いません。それだけでは承認は失効しません。承認が失効するのは、取り直したエントリの URI と digest の集合が、承認した集合と違うときです。取り直した集合が同じなら、以前の承認は残ります。壊れたバイトは、同じエントリで読み直します。
- `resources` が `"dynamic"` のスキルは、安定した digest が無いので、この束縛ができません。ホストはロードを拒否してよく、保存済みの承認が「いまサーバーが返す中身」を覆うと扱ってはいけません。
- ネストしたスキルは、親の承認では有効になりません。
- ディレクトリ一覧が新しい子を見せても、保持中のマニフェストは広がりません。

### キャッシュの置き場所

キャッシュは、検証済みバイトの二番目のコピーです。ディスクに置いても、ファイルシステムスキルの信頼は得ません。

- 取得は必要になったファイルだけで行い、一括では取りません。
- ディスクに置くホストは、次のどちらかをすべてのキャッシュファイルで守ります。キャッシュをホスト以外が書けない場所に置き、ファイルをその場で書き換えない。または、使うたびにバイト列から SHA-256 を計算し、エントリの digest と比べる。保存してある digest ラベルや更新時刻の比較は、検証になりません。
- MCP 経由のスキルをディスクに置く場所は、ファイルシステムスキルの探索パスの外です。
- その場所から読んだ内容は、ホスト再起動後も、元サーバーを切断した後も、MCP 経由として扱います。
- 利用者がサーバーを外したら、そのサーバーのキャッシュは消すのが望ましいです。

### 同名は置き換えない

スキルの `name` はラベルであり、識別子ではありません。

- 仕様は、MCP スキルが別の origin の同名スキルを、黙って置き換えたり差し替えたりすることを禁止します。対象には、他のサーバーと、ホストのファイルシステム上のスキルが含まれます。
- ホストは origin ごとの名前空間で名前を解決し、衝突は利用者に見せるのが望ましいです。
- 同一サーバーの一覧のなかで名前が衝突しても、片方を捨ててはいけません。
- Claude Code は、プラグインとサーバーの両方に同名があるとき、両方を残します。例は `my-plugin:pdf` と `docs:pdf` です。これはホストの表示名であり、仕様の URI ではありません。

### 件数とサイズの上限

数える単位は分かれます。512 ファイルと 16,777,216 バイトは、1 スキルについて適合ホストが受け入れられる必要がある範囲です。ホストはそれより大きくてもよく、サーバーは超えないのが望ましいです。100 は別の単位で、Claude Code が 1 サーバーあたり表示するスキル数です。

| 層 | 範囲 |
|---|---|
| 適合ホストが受け入れる範囲 | 1 スキルあたり 512 ファイルと、合計 16,777,216 バイト。スキルの個数に仕様の上限はない |
| Claude Code の表示 | 1 サーバーあたり 100 スキルまで。これはホスト制限であり、1 スキルのファイル数ではない |
| Claude Code のスキャン | 文書は同じ 16 MiB と 512 ファイルを挙げる。`.zip` や `.DS_Store` を含むスキルはロードしない |

スキャンが飛ばせるファイルには、PNG、JPEG、GIF、BMP、ICO、SVG、PDF、WOFF、WOFF2、TTF、EOT、MP3、MP4、WAV、AVI、MOV、および依存関係のロックファイルがあります。

### 権限ルール

MCP 経由の `allowed-tools` は、そのスキルについて利用者が明示承認しない限り、ホストは無視しなければなりません。スキル本文の承認は、中にある別の `SKILL.md` の `allowed-tools` には及びません。

Claude Code では、プラグインのスキルでは `allowed-tools` と `!` コマンドを使えますが、MCP スキルでは使えません。読み込みの承認は、次のルールで制御します。`docs` はサーバー名の例です。

| したいこと | 置き方 |
|---|---|
| スキルを拒否する | `deny` に `Skill(mcp__docs__*)`。`pdf` だけなら `Skill(docs:pdf)` |
| そのサーバーのスキルとツールをまとめて止める | `deny` に `mcp__docs`。ツールだけを止める規則ではない |
| 読むたびに確認する | `ask` に `Skill(mcp__docs__*)`。auto、plan、`bypassPermissions` でも毎回確認になる |
| すべての版を承認する | `allow` に `Skill(mcp__docs__*)`。置く場所は user または managed settings。効くのは、user または local で追加したサーバーと、managed のサーバー。コネクタ、`.mcp.json` のサーバー、プラグインのサーバーには効かない |

`Skill(mcp__docs__*)` 形式は Claude Code v2.1.331 以降です。`deny` でスキルを止めても、そのサーバーの通常のリソース読み取りは残ります。すべてのサーバーの通常のリソース読み取りと、許可したスキルの補助ファイルの両方を止めるときは `ReadMcpResourceTool` を拒否します。

ファイルに書くときは、必要な一つを選びます。拒否の例は次です。

```json
{
  "permissions": {
    "deny": ["Skill(mcp__docs__*)"]
  }
}
```

承認の画面側では、Manual または `acceptEdits` で確認が出ます。端末の Allow this version は、ファイルが変わるまで確認を飛ばします。分類器は、スキル本文を読まずに確認の多くを置き換える仕組みです。auto では、この分類器が多くの確認を置き換えます。利用者がスキル名のコマンドを打って送ったときと、文書が Remote Control と呼ぶ経路で送ったときは、承認なしでロードできることがあります。

`directoryRead: true` を宣言したサーバーだけが `resources/directory/read` を実装します。宣言したサーバーは、個別ファイルとして配るスキル名前空間の、すべてのディレクトリでこのメソッドに応えます。

## ベストプラクティス

### ツールとスキルの分け方

ツール説明は 1 動作にします。複数ステップの手順、判断、参照文書はスキルに置きます。

- ツールの description は、その関数が何をするかだけを書きます。Claude Code では、検索される語を先頭に置きます。先に載る説明は 4,096 字、tool search 経由は 16,384 字で切られることがあります。
- 長すぎてツール説明に入らない手順は、`SKILL.md` と補助ファイルにします。server instructions に全部を詰め込まないでください。仕様は、instructions からスキル URI を指してよい、と書いています。
- 自社固有の承認ルートや報告形式は、起点記事の主張では利用者側のスキルに残します。仕様はこの配置を禁止していません。サーバーに置くと、サーバーがいつでも書き換えられ、モデルへの未信頼入力になります。
- Claude Code では、全利用者で同じ手順はプラグインに、アカウントの組織や権限で中身が変わる手順はサーバーに、と分けます。同じスキルを両方に置くと、`my-plugin:pdf` と `docs:pdf` のように二回見えます。

### 接続してよいサーバー

信頼できないサーバーのスキルは足しません。接続済みであることは、スキル本文が正しいことの根拠になりません。

- スキルはモデルに手順を渡し、ホスト側のツールでコードを実行するよう指示できます。仕様は、リモートのツール呼び出しよりリスクが高い面として扱うよう書いています。
- サーバーはスキルをいつでも変更できます。変更は承認の失効として扱います。
- Anthropic がスキャンするのは一部のコネクタだけです。スキャンは、コネクタのスキルを載せる前の検査です。`claude mcp add` で追加したサーバーは、文書が Directory と呼ぶものも含めて、このスキャンの対象外です。
- オリジンはモデルから見えるようにし、ローカルのファイルシステムスキルと区別できない見せ方をしません。
- スキル本文が別サーバーの `resources/read` を引き起こしてはいけません。横断の読み取りは、両方のサーバーを名指しした利用者の承認が要ります。

### サーバー側の実装

宣言した能力だけを実装し、スキルの URI を別リソースで潰しません。

- `directoryRead` を宣言したときだけ、クライアントは `resources/directory/read` を呼びます。
- `skill://` を、自分の別リソースで上書きしません。2026-12-28 に取得した TypeScript SDK のページは、登録した resource がスキルのファイルより優先され、クライアントの検証が失敗する、と警告しています。
- `SKILL.md` の `name` は、親ディレクトリ名と一致させます。Python SDK では、一致しないとサーバーが起動せず、`ValueError` でファイル名を出します。これは SDK の起動時検査であり、ワイヤ上のエラーコードではありません。
- 静的なスキルでは、すべてのファイルを SHA-256 とサイズ付きで列挙します。Python SDK は `.env` のような隠しファイルをリソースから外し、シンボリックリンクは既定で `ValueError` にします。
- ディレクトリ渡しの既定は、起動時に一度読む実装です。編集を反映するには再起動します。`get_catalog` を渡すと、再起動なしでカタログを差し替えられます。集合が変われば、利用者の承認は失効します。

## 注意点

起点記事、公式概要、仕様本文、SDK 文書のあいだでは、次の読み分けが要ります。ここを取り違えると、導入コマンド、接続方法、同名の扱い、ファイル数と表示件数、`allowed-tools` の効き方を誤ります。

| 対象 | 比較対象の記載 | 照合した資料 | 読み方 |
|---|---|---|---|
| 同名の優先 | サーバー配布スキルとリポジトリ側スキルが矛盾したとき、公式がどちらを勝たせるかを問う | 2026-12-28 の `skills.mdx` と SEP-2640 は、黙って置き換えないことと、出所ごとの名前空間で両方を識別することを定めている。リポジトリが勝つ、またはサーバーが勝つ、という順位は無い。Claude Code は `my-plugin:pdf` と `docs:pdf` を両方残す | どちらか一方を常に優先する実装は、この日付の公式文からは読めない |
| 観測日 | 著者が 2026-12-24 に公式ページを確認した、と書く | この記事が読んだ仕様は、2026-12-28 取得の beta `skills.mdx` と SEP ページである。12 月 24 日時点の凍結スナップショットではない | 起点記事の確認日と、この記事の本文を同じ版だと扱わない |
| 導入 extra | 導入例は `uv add "mcp[skills]"` | 公式の skills ページの例は `uv add "mcp[cli,skills]"`。PyPI 2.4.1 の `skills` extra は `pyyaml>=6.0.2`。`cli` extra は別依存 | `skills` という extra 名自体は実在する。公式例は CLI 用 extra も同時に足している |
| クライアントの接続 | stdio の起動パラメータを使う例を示す | 公式 skills ページのクライアント例は `Client("http://localhost:8000/mcp", ...)` | 起点記事の接続方法を、公式ページの唯一の例として扱わない |
| name 不一致 | `report/SKILL.md: name must be 'report'` という形を示す | 公式ページの文面は `refunds/SKILL.md` と `'refunds'` | エラーの型は同じパターンである。ディレクトリ名は例ごとに違う |
| 起動時の一度読み | SDK が起動時に 1 回読み、変更後は再起動する、と書く | 公式ページは、それに加えて `get_catalog` で再起動なしに差し替えられる、と書く | ディレクトリ渡しの既定と、リクエストごとのカタログを同じ更新単位だと思わない |
| バイト数 | `skill://weekly-report/SKILL.md` が 664 bytes、`references/criteria.md` が 146 bytes、と書く | その長さは起点記事の観測であり、仕様の定数ではない | 今日のバイト長として使わない |
| 版の開始 | 2026-12-18 公開の `mcp` 2.4.0 からスキルを配れる、と書く | PyPI の 2.4.0 で最も早い `upload_time_iso_8601` は UTC の `2026-12-18T23:43:52Z`。取得時点の最新は 2.4.1（最も早い時刻は UTC の `2026-12-23T00:59:11Z`）。2.4.0 の時点で現行ページの全 API があったことまでは、そのメタデータだけでは言えない | 「2.4.0 から」を、現行ページの全 API の保証として使わない |
| 100 と 512 | 仕様は、1 スキルあたり 512 ファイルと 16,777,216 バイトを、適合ホストが受け入れる必要がある範囲とする。スキル個数は限らない | Claude Code は 1 サーバーあたり 100 スキルまで表示する。スキャンも 16 MiB と 512 ファイルを挙げる | 512 は 1 スキルのファイル数、100 は 1 サーバーの表示スキル数です。ファイルを 512 件入れた 1 スキルが、表示 100 件で消えるという意味ではありません。各 1 ファイルのスキルを 101 件配ると、表示は 100 件で止まります |
| allowed-tools | 仕様は、MCP 由来では利用者がその付与を明示承認するまで無視する、と書く | Claude Code の文書は、MCP スキルではこのフィールドと `!` コマンドを使えない、と書く。プラグインのスキルでは使える | Claude Code では、承認すれば MCP スキルの `allowed-tools` が有効になる、とは読めない |
| Final と Beta | SEP-2640 は Final。公開仕様のパスは `specification/beta/skills.mdx`。Python SDK は拡張を Beta、API を provisional と書く | PyPI 2.4.1 の classifier は Production/Stable | Final や Stable が、仕様と SDK の書き方の固定を意味する、とは読めない |
| クライアント行列 | Claude Code と VS Code Copilot が対応、ChatGPT が Partial、Codex は表に無い、という確認を 2026-12-24 にしている | 2026-12-28 の HTML でも、Claude Code と VS Code GitHub Copilot はチェックあり、ChatGPT は Partial、Codex は行が無い。Claude Desktop はチェックなし | 「Claude は対応」「Codex は未対応」とは言えない。Partial を全対応とも未対応とも扱わない |
| 概要の JSON 例 | 公式概要は、簡潔にするため例から `_meta` を省く、と書く | 仕様は、すべてのリクエストが `params._meta` を含めなければならない、と書く | 概要の省略例を、そのまま送る実装の正にしない |
| skill:// の上書き | 拡張本文は、ホストがスキームだけでスキルだと決めてはいけない、と書く | TypeScript SDK のページは、利用者が `skill://` に登録した resource がスキルファイルより優先され、検証が失敗する、と警告している | サーバー実装で同じ URI に別 resource を載せない |

## トラブルシューティング

### 利用者が見る症状

表は、利用者が見る症状です。検証失敗はサーバーが返す JSON-RPC エラーではなく、ホスト側で止まります。コマンド名が解決されない症状と、スキャンや Protocol 行の症状は、別の行です。digest の不一致は、本文を使う前にエントリを取り直す症状です。

| 症状 | まず疑うこと | 対処 |
|---|---|---|
| `Unknown command`、またはコマンドがただの文章として扱われる | スキル名のコマンドが、その回では解決されていない | もう一度送ります。名前は `<server>:<skill>` です。例は `/docs:pdf` です。 |
| `/status` の Features 行が `DISABLE_TELEMETRY` などの変数名を示す | feature flag の取得が止まっている | その変数を外して Claude Code を再起動します。 |
| 組織がコネクタを制限しているか読めない、というプロンプト | 起動時に組織設定を読めていない | Claude Code を再起動します。 |
| `scan of this skill has no result yet` | コネクタのスキャンがまだ終わっていない | 1 分後、だめなら 15 分後に再試行します。残るときは提供元に確認します。原因の例は、非対応の `.zip` です。 |
| `scan stopped this version` | その版のスキャンが停止している | コネクタの提供元に伝えます。 |
| v2.1.347 より前で、コネクタにツールはあるがスキルが無い | 版がコネクタのスキルに届いていない | 最新のリリースチャネルで v2.1.347 以降にします。 |
| コネクタやサーバーにツールはあるがスキルが無い | 提供元がスキルを出していない、または Anthropic がスキルを止めている | 提供元に、Claude Code へスキルを配っているか尋ねます。組織設定の Skills from this connector を切ると、ツールは残ってスキルだけ消えます。 |
| 接続済みサーバーの `/mcp` に Protocol 行が無い | ベースのプロトコル改訂が 2026-07-28 未満、または stdio の起動が遅い | HTTP か stdio で、改訂 2026-07-28 以降を確認します。stdio が 3 秒を超えるときは、`npx` をやめて導入済みのプログラムを起動コマンドにし、Reconnect します。 |
| v2.1.331 で Protocol 行はあるが View skills が無い | その版ではスキル一覧を出さないサーバーがある | Claude Code を v2.1.332 以降に更新します。 |
| `name` がディレクトリと一致せず、Python のサーバーが起動しない | 起動時の読み込みが止まっている | frontmatter の `name` をディレクトリ名に合わせます。 |
| digest 不一致 | 一覧のあとでファイルが変わった、配信されたバイトがエントリと違う、または取得したバイト列が壊れている | 未検証の本文は使いません。`skills/get` か `skills/list` でエントリを取り直します。集合が違えば再承認します。集合が同じなら、以前の承認は残り、同じエントリで読み直します。一覧と本文を同じ内容へ揃えて書き換えた場合は、照合が成功し、不一致にはなりません。digest が揃ったあとでも、安全性の証明にはなりません。 |

スキルがまるごと出ないときは、対応したセッションか、組織が Skills over MCP を有効にしているか、`claude --debug=mcp` のログを見ます。`claude -p`、GitHub Actions、Agent SDK では、MCP スキル自体が非対応です。

## まとめ

Skills over MCP は、ツールを関数のまま残し、複数ステップの手順を `SKILL.md` のディレクトリとしてサーバーから配ります。ホストは `skills/list` と `skills/get` で frontmatter と `resources` を受け取ります。配列ならファイルごとの URI、digest、サイズがあり、本文はロードするときだけ `resources/read` で読み、SHA-256 とサイズで照合します。`"dynamic"` には安定したダイジェストがありません。永続化する承認は、その時点の URI と digest の集合に束縛され、集合が変わると失効します。

Python SDK では `uv add "mcp[cli,skills]"` と `MCPServer(..., extensions=[Skills(...)])` が公式の載せ方です。Claude Code では v2.1.331 以降、呼び方は `<server>:<skill>` です。仕様が適合ホストに求めるのは、1 スキルあたり 512 ファイルと合計 16,777,216 バイトまでを受け入れることです。Claude Code が表示するのは、それとは別に、1 サーバーあたり 100 スキルまでです。MCP スキルの `allowed-tools` は、Claude Code では承認しても有効になるとは読めません。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

### 仕様と SEP

- [Skills 拡張の概要](https://modelcontextprotocol.io/extensions/skills/overview)
- [仕様 `specification/beta/skills.mdx`](https://github.com/modelcontextprotocol/ext-skills/blob/main/specification/beta/skills.mdx)
- [SEP-2640: Skills Extension](https://modelcontextprotocol.io/seps/2640-skills-extension)
- [Agent Skills 仕様](https://agentskills.io/specification)
- [拡張のライフサイクル](https://modelcontextprotocol.io/extensions/overview#extension-lifecycle)
- [拡張のクライアント行列](https://modelcontextprotocol.io/extensions/client-matrix)
- [Skills Over MCP Working Group](https://modelcontextprotocol.io/community/working-groups/skills-over-mcp)
- [ベースプロトコル 2026-07-28 の `_meta`](https://modelcontextprotocol.io/specification/2026-07-28/basic/index#_meta)

### SDK と配布

- [Python SDK: Serve and use Skills over MCP](https://py.sdk.modelcontextprotocol.io/advanced/skills/)
- [TypeScript SDK: Skills](https://ts.sdk.modelcontextprotocol.io/v2/servers/skills)
- [PyPI `mcp`](https://pypi.org/project/mcp/)
- [公式サンプルの `skills/refunds/SKILL.md`](https://github.com/modelcontextprotocol/python-sdk/blob/528341bdd3b0a60b68823050865b18243e6c49ac/docs_src/skills/skills/refunds/SKILL.md)

### ホストと起点記事

- [Claude Code: Use skills from MCP servers](https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers)
- [Claude Code: プラグインと MCP スキルの使い分け](https://code.claude.com/docs/en/mcp#choose-between-plugin-skills-and-mcp-skills)
- [Claude Code: トラブルシュート](https://code.claude.com/docs/en/mcp#troubleshoot-mcp-skills)
- [起点記事](https://zenn.dev/masayan1126/articles/skills-over-mcp-tool-skill-roles)
