---
title: "CodexとAntigravityで共有できる指示と二重管理になる指示"
emoji: "📁"
type: "tech"
topics: ["Codex", "AIAgent", "AgentSkills", "MCP"]
published: false
---

同じリポジトリを OpenAI の Codex と Google の Antigravity に開くとき、どの指示が両方に渡り、どの指示をファイルごと分けるかを整理します。読み終えると、普段開くフォルダに置くもの、祖先に置くもの、ホームやリポジトリ内の別ファイルに分けるものが決まります。

根拠は、2026-12-07 に読んだ公式の発見ページです。発見ページは、どのファイルを自動で読むかを書く説明です。手元のセッションログで読込を再現した記録ではありません。

![記事の全体像](/images/codex-antigravity-cli-zenn-p8_20261207/overview.png)
*この記事の全体像。以下、順に解説します。*

## CodexとAntigravityの指示の読み方とは

Codex は OpenAI のコーディングエージェントです。Antigravity は Google のコーディングエージェントで、App と CLI があります。

両方とも、開いている場所とリポジトリルートの間から、指示ファイルとスキルを読みます。`AGENTS.md` は、その経路に置く指示ファイルです。スキルは、名前を指定して呼び出す手順書で、実体は `SKILL.md` です。指示ファイルについて、Codex は Git ルートから作業ディレクトリへ降り、各段で 1 ファイルを取ります。Antigravity は開いたフォルダから親へ上がります。スキルは、どちらも開いた場所からリポジトリルートへ向かって探します。

### 自動で探す範囲

作業ディレクトリ、開いているフォルダ、起動フォルダは、セッションの起点にしたフォルダです。作業対象は、その起点か、経路に入れたい子フォルダを開くことです。

開いているフォルダを基準にすると、自動で探す範囲は、そのフォルダからリポジトリルートまでの経路です。経路より下のサブフォルダは、発見の対象に入りません。

```mermaid
flowchart TB
  openFolder["開いているフォルダ"]
  ancestors["親からリポジトリルート"]
  descendants["開いたフォルダより下"]
  onPath["経路上の指示とスキル"]
  offPath["下は自動の発見対象外"]
  openFolder --> ancestors
  openFolder --> descendants
  ancestors --> onPath
  descendants --> offPath
```

ルートだけを開いた例です。

```text
repo/
  AGENTS.md
  .agents/skills/review/SKILL.md
  src/routes/AGENTS.md
```

この状態で `repo/` だけを開くと、ルートの `AGENTS.md` と `.agents/skills/review/SKILL.md` は経路に入ります。`src/routes/AGENTS.md` は、Codex も Antigravity も自動では読みません。そのファイルが経路に入るのは、`src/routes` 自身か、さらに下のフォルダを作業対象として開いたときです。

Codex は、Git ルートから今の作業ディレクトリまで降ります。各ディレクトリで指示ファイルを 1 つ選び、選んだファイルを連結します。優先は `AGENTS.override.md`、無ければ `AGENTS.md`、それも無ければ `project_doc_fallback_filenames` です。`project_doc_fallback_filenames` は、その段の代替ファイル名を指定する設定です。探索は今の作業ディレクトリで止まります。作業ディレクトリより下は発見しません。

Antigravity は、開いたフォルダとその親をリポジトリルートまで上がります。見つけた `AGENTS.md` と `GEMINI.md` と `.agents/` を、置換せず累積します。`GEMINI.md` は、Antigravity が同じ段で追加して読む指示ファイルです。同じ段の対象には、`AGENTS.md`、`GEMINI.md`、`.agents/AGENTS.md`、`.agents/GEMINI.md` が含まれます。`.agents/rules/*.md` も発見しますが、中身を入れるかは後述の `trigger` によります。開いたフォルダより下は探しません。

Antigravity CLI は、起動フォルダに加え、`--add-dir` または `/add-dir` で足したフォルダも、開いているフォルダに数えます。

### プロジェクトスキル

両方のプロジェクトスキルの置き場は `.agents/skills/<名前>/SKILL.md` です。探す範囲は、開いた場所からリポジトリルートへ向かう点で一致します。

Codex は、作業ディレクトリからリポジトリルートまでの `.agents/skills` を見ます。同名はマージしません。選択一覧に両方が出得ます。明示呼び出しは `$名前` です。

Antigravity は、開いたフォルダと祖先の `.agents/skills` を見ます。同名は優先順で 1 つ残します。どの段が勝つかは、発見の説明には書いてありません。明示呼び出しは `/名前` です。

### MCP、Rules、承認

MCP（Model Context Protocol）は、ツールサーバーをエージェントへ接続する設定です。サーバーそのものは同じでも、設定ファイルは別です。

Codex の MCP は TOML です。表は `[mcp_servers.<名前>]` です。HTTP の宛先キーは `url` です。読む場所は `~/.codex/config.toml` と、信頼済みプロジェクトの `.codex/config.toml` です。未信頼のプロジェクト設定は、Codex も有効にしません。

Antigravity の MCP は JSON です。オブジェクト名は `mcpServers` です。リモートの宛先キーは `serverUrl` で、`url` も使えます。読む場所は `~/.gemini/config/mcp_config.json` と `.agents/mcp_config.json` です。

TOML を Antigravity は読みません。JSON を Codex は読みません。

Rules は、同じ名前で別の仕組みです。Codex の Rules は、サンドボックスの外で実行してよいコマンドの許可です。中身は Starlark の `prefix_rule` です。置く場所は `~/.codex/rules/*.rules` と、信頼された `<repo>/.codex/rules/` です。この `.rules` は指示書になりません。

Antigravity の Rules は、条件付きで注入する Markdown 指示です。`trigger` の frontmatter が必須です。`trigger` は、その指示をいつ文脈へ入れるかを書く欄です。置く場所は `.agents/rules/*.md` と `~/.gemini/config/rules/*.md` です。frontmatter の無い `rules/*.md` は、黙って捨てられます。

承認モードとサンドボックスも、ファイルを共有しません。Codex は `~/.codex/config.toml` の `approval_policy` と `sandbox_mode` です。Antigravity の App と IDE はそれぞれの設定です。CLI は `~/.gemini/antigravity-cli/settings.json` の `toolPermission` です。片方の承認設定は、もう片方の実行許可になりません。

### 個人の指示と個人スキル

個人の共通指示は、中身を Markdown で書けます。読むパスは別です。

Codex は `~/.codex/AGENTS.md` を読みます。そこに `AGENTS.override.md` があると、そちらだけを読みます。Antigravity は `~/.gemini/AGENTS.md`、`~/.gemini/GEMINI.md`、`~/.gemini/config/AGENTS.md`、`~/.gemini/config/GEMINI.md` を読みます。もう片方のホームディレクトリは、既定では読みません。

個人スキルの形式も `SKILL.md` です。発見表に載るパスは分かれます。Codex の発見表（Build skills）のユーザー置き場は `$HOME/.agents/skills` です。管理者向けは `/etc/codex/skills` です。Antigravity の発見表で、App と CLI の共通グローバルは `~/.gemini/config/skills/` です。CLI だけが、`~/.gemini/antigravity-cli/skills/` と `~/.gemini/skills/` を追加で読みます。

発見表だけを正本にすると、ホーム直下の `.agents/skills` は Codex 用、`~/.gemini/config/skills` は Antigravity 用です。

## 注意点

公式が保証している範囲と、公開された比較、公式の頁同士の食い違いを分けて置きます。比較の対象は、2026-12-06 公開の [Codex と Antigravity の設定共有の記事](https://zenn.dev/kenchg/articles/codex_google_antigravity) です。本文の更新時刻は、API 上 2026-12-05 です。

### ルートに集約しても完全共有にはならない

比較記事の表は、ルートの `AGENTS.md` に集約すれば完全共有可能、と書きます。公式が保証しているのは、開いたフォルダとその祖先にある `AGENTS.md` を、その段に優先ファイルが無いときに両方が読むことまでです。

同じディレクトリに `AGENTS.override.md` があると、Codex はその段の `AGENTS.md` を読みません。ガイドの配置例は、override がある `AGENTS.md` に "Ignored because an override exists" と注記します。Antigravity は `AGENTS.override.md` を発見対象にしません。

共通指示を Codex にも残すには、次のどちらかにします。override の本文へ共通指示を含める。または、共通指示を祖先に置き、override を子ディレクトリに置く。

読んだファイルの中の節を、片方の製品だけが無視する、という記述は、確認した公式資料にありません。共有ファイルに Codex 専用の手順を書くと、Antigravity もその節を文脈として受け取ります。見出し単位で読み飛ばす保証はありません。実装の全件を調べた結果として、未実装だと断定はしません。

「完全」には、節の無視、サイズ上限、`GEMINI.md` の同時読込は含まれません。Antigravity は同じ段の `AGENTS.md` と `GEMINI.md` を重ねて読みます。Codex はその段から 1 ファイルだけを取ります。

### サイズ上限の単位が公式の中で割れている

Codex の AGENTS.md ガイドは、結合サイズが `project_doc_max_bytes` に達したらファイルの追加を止める、と書きます。既定は 32 KiB です。`project_doc_max_bytes` は、`AGENTS.md` から読む量の上限です。

同じ公式の詳細設定は、このキーを「各 `AGENTS.md` から読む量」と書きます。設定リファレンスは「`AGENTS.md` から読む最大バイト」とだけ書き、合計か各ファイルかを指定しません。32 KiB という既定値はガイドにあります。適用単位は、ガイドが結合、詳細設定が各ファイル、です。

Codex CLI 0.174.0（公開 2026-12-04）のテスト `total_byte_limit_truncates_later_project_docs` は、上限 7 byte でルートの `root` 4 byte と子の `abc` 3 byte を残します。この版では、プロジェクト指示全体の予算として扱います。ガイド本文の文言差は残ります。

Antigravity は、規則ファイルが 1 つ 24,000 byte を超えると、そのファイルを切り詰めます。`AGENTS.md` と `GEMINI.md` は frontmatter を持たず、毎ターン全文を入れる `always_on` として扱います。全プロジェクトで読むホームの指示と、この `always_on` の合計は 20,000 token です。超えると、大きいファイルをパスと説明だけのポインタに落とします。共有するプロジェクトの `AGENTS.md` も、この 24,000 byte と 20,000 token の対象です。

組み込みスキル `/migrate-agent-settings` は、取り込んだ設定を `~/.gemini/config/plugins/<プラグイン名>/` にまとめます。`~/.codex/AGENTS.md` は、その中の `rules/codex.md` へ写ります。移行が `trigger: always_on` を付けます。このパスは、`.agents/rules/*.md` とも `~/.gemini/config/rules/*.md` とも別です。プラグインを有効にすると、Antigravity が読みます。1 ファイル上限は同じ 24 KB です。取り込み元の `~/.codex/AGENTS.md` が 24 KB を超えるときは、切り詰めずに分割を知らせます。

同じ `AGENTS.md` でも、Codex の `project_doc_max_bytes` と、Antigravity の 24,000 byte および 20,000 token では、残る量が変わります。

### 比較記事が Antigravity をルートだけに限っている

比較記事の図は、ルートの `AGENTS.md` を両方が読むとし、子の `AGENTS.md` には「Antigravityは自動では読まない」とだけ注記します。比較記事の表は、Codex の範囲を「ルートから作業フォルダ」、Antigravity を「ルートのみ自動読込」とします。

公式とのずれは、Antigravity をルートだけに限った点です。発見ページは、開いたフォルダとその親をリポジトリルートまで読みます。ルートを開いた Antigravity が下を読まない、という図の注記は公式と合います。開いたフォルダと祖先も対象になる、という点が表から落ちています。

ルートだけを開いた Codex も、その下の `AGENTS.md` を発見対象に入れません。子ファイルを「Antigravity だけが読まない」と読むと、Codex の停止位置が抜けます。`--add-dir` で足したフォルダの親まで読むかは、確認した発見の説明には書いてありません。

### 個人スキルのパスが公式の頁同士で一致しない

Codex の発見表に、`~/.codex/skills` はありません。同じサイトのユースケースは、「`~/.codex/skills` のスキルはどのリポジトリからでも使える」と書きます。Codex CLI 0.174.0 のスキル探索テストは、既定の Codex ホームの `skills` と `$HOME/.agents/skills` の両方を、ユーザー向けの探索先に期待します。発見表がこのパスを載せるかは、未解決です。ユースケースにだけ残る `~/.codex/skills` を、発見表の共有前提にはしません。

Antigravity の changelog は、CLI v1.5.16（2026-11-24）と App v2.36.0（2026-11-27）で `~/.agents/skills` の発見を追加した、と書きます。2026-12-07 に読んだ発見ページの表に、このホーム直下のパスはありません。changelog の版を使う前提なら共有候補です。発見頁だけを正本にすると、Codex 側に残ります。ホームの同名のときは、changelog が `~/.gemini` 側を優先すると書きます。これは `~/.agents/skills` と `~/.gemini` 配下の話です。プロジェクト内の段の勝敗とは別です。`~/.agents/skills` を Antigravity の発見頁が載せるかは、Codex CLI のテストの範囲外です。

Antigravity の移行表が取り込むスキルは `~/.codex/skills/*/SKILL.md` です。`$HOME/.agents/skills` は移行表にありません。

個人指示を両ホームで相互にシンボリックリンクする手順は、確認した公式頁にありません。Antigravity CLI v1.2.15（2026-10-02）は、`~/.gemini` の個人指示が同一ファイルへのリンクだと二重注入する不具合を直しています。その範囲ではリンクをたどります。Codex CLI 0.174.0 のプロジェクト探索のソース注記は "Symlinks are allowed." です。比較記事が勧める相互リンクの全体は、この 2 点だけでは保証されません。

### 比較記事の行を公式に合わせて読む

割れた行は、比較記事の文言を公式の発見仕様に合わせて読み替えます。

| 比較記事の行 | 公式で維持できる部分 | 公式とずれる部分 |
| --- | --- | --- |
| ルートの `AGENTS.md` は完全共有 | ルートを開いたとき、ルートの `AGENTS.md` は両方の発見対象 | 「完全」は、節の無視、サイズ上限、`GEMINI.md` の同時読込を含まない |
| サブフォルダの `AGENTS.md` は Antigravity だけが読まない | 図は、子ファイルに「Antigravityは自動では読まない」とだけ書く。ルートを開いた Antigravity は下を読まない | 表は Antigravity を「ルートのみ自動読込」とする。公式は、開いたフォルダと祖先も対象にする。ルートだけを開いた Codex も下は発見しない |
| プロジェクトスキルはパスも形式も一致 | `.agents/skills/<名前>/SKILL.md` と、開いた場所からルートへたどる点は一致 | 明示記号、同名の残し方、`name` の必須、説明文の予算は一致しない |
| 個人指示はパス違いで、シンボリックリンクなら一元化できる | パスは `~/.codex/AGENTS.md` と `~/.gemini/AGENTS.md` で違う | 両ホームを相互にリンクする手順は、確認した公式頁に無い。リンクをたどる確認は、Antigravity CLI v1.2.15 の `~/.gemini` 側と、Codex CLI 0.174.0 のプロジェクト探索注記まで |
| 個人スキルは `~/.agents/skills` と `~/.gemini/config/skills`、CLI は `~/.gemini/skills` も見る | 発見表の主パスはこの対比に合う。CLI の追加パスもある | CLI の追加は `~/.gemini/skills` に加え `~/.gemini/antigravity-cli/skills`。changelog はさらに `~/.agents/skills` を追加したと書く |
| MCP は別形式で、`/migrate-agent-settings` で取り込める | 形式は TOML と JSON で別。App の組み込みスキルが `~/.codex/config.toml` の MCP をプラグインの JSON へ写す | 移行表にあるのはホームの `~/.codex/config.toml`。プロジェクトの `.codex/config.toml` は表に無い |
| Rules は同名で別物 | Codex はコマンド許可、Antigravity は条件付き指示 | 比較記事の Antigravity 側「特定ファイル編集時」は `trigger: glob` の一例。`always_on`、`model_decision`、`manual` もある |

`/migrate-agent-settings` の MCP の写し先は、`~/.gemini/config/plugins/<プラグイン名>/mcp_config.json` です。既定のプラグイン名は `migrated-settings` です。発見で読む `~/.gemini/config/mcp_config.json` と `.agents/mcp_config.json` とは別ファイルです。

`name` は `SKILL.md` 先頭の識別子です。説明文の予算は、その説明がスキル一覧に占める量です。どちらを必須にするかは、両製品で一致しません。この差は、`.agents/skills/<名前>/SKILL.md` を両方に置くことを妨げません。`always_on` は毎ターン全文を入れます。`model_decision` は説明に合うときだけ本文を読みます。`manual` は `@` で名指ししたときだけ入れます。`glob` は、パターンに合うファイルを触ったときです。

2026 年 12 月に、両製品の読込差が解消された、という changelog は見つかりませんでした。

## 共有の正本は経路上の指示とスキルである

発見頁の表が両方に載せる共有先は、次の 2 つです。開いたフォルダからリポジトリルートまでの `AGENTS.md`。同じ範囲の `.agents/skills`。

`$HOME/.agents/skills` は、その範囲に含めません。Codex の発見表にはあります。Antigravity 側の根拠は 2026 年 11 月の changelog であり、2026-12-07 の発見頁の表には無いからです。

MCP、Rules、個人ホームの指示、承認モードは、ファイルを分けたままにします。

この切り分けの根拠は、次のとおりです。

- Codex の AGENTS.md ガイドは、ルートから作業ディレクトリまで歩き、ディレクトリあたり 1 ファイルだと書きます。
- Antigravity の発見ページは、開いたフォルダと親を読み、開いたフォルダより下は探さないと書きます。
- 両方のスキル頁が、プロジェクトスキルの置き場として `.agents/skills` を書きます。
- Codex の Rules 頁は Starlark の `prefix_rule`、Antigravity の Rules 頁は Markdown の `trigger` であり、対象が違います。
- 移行頁は、プロジェクトの `AGENTS.md` は移行不要で、ホームの Codex 設定はプラグインへ写す、と分けます。

この切り分けを覆す公式文は、2026-12-07 に確認した範囲にはありません。`project_doc_max_bytes` の適用単位、Codex の `~/.codex/skills`、Antigravity の `~/.agents/skills` は、公式の頁同士が一致しません。この 3 件があるので、発見頁の表だけを共有の正本にします。

「読まれない」は、2026-12-07 に読んだ発見仕様の既定です。changelog と発見表が割れている個人スキルは、備考に分離しています。

| 置くもの | 共有 | Codex が読むパス | Antigravity が読むパス | 片方にしか無いとき |
| --- | --- | --- | --- | --- |
| プロジェクトの共通指示 | 開いたフォルダと祖先の `AGENTS.md` は両方 | Git ルートから作業ディレクトリまでの各段で 1 ファイル。優先は `AGENTS.override.md`、`AGENTS.md`、`project_doc_fallback_filenames` | 開いたフォルダと祖先の `AGENTS.md`、`GEMINI.md`、`.agents/AGENTS.md`、`.agents/GEMINI.md` | 代替ファイル名と `AGENTS.override.md` は Codex 側。`GEMINI.md` と `.agents/AGENTS.md` は Antigravity 側 |
| 開いたフォルダより下の `AGENTS.md` | 自動では共有されない | 作業ディレクトリより下は発見しない | 開いたフォルダより下は発見しない | そのフォルダ自身か、その子孫を作業対象にしたときだけ経路に入る。Antigravity CLI は `--add-dir` と `/add-dir` でも足せる |
| プロジェクトスキル | `.agents/skills/<名前>/SKILL.md` は両方 | 作業ディレクトリからリポジトリルートまでの `.agents/skills`。同名はマージせず、選択一覧に両方が出得る。明示は `$名前` | 開いたフォルダと祖先の `.agents/skills`。同名は優先順で 1 つ。明示は `/名前` | 呼び出し記号と、同名が両方出るか 1 つに残るかは別 |
| 個人の共通指示 | 中身は Markdown として書けるが、パスは別 | `~/.codex/AGENTS.md`。`AGENTS.override.md` があるとそちらだけ | `~/.gemini/AGENTS.md`、`~/.gemini/GEMINI.md`、`~/.gemini/config/AGENTS.md`、`~/.gemini/config/GEMINI.md` | もう片方のホームディレクトリは、既定では読まない |
| 個人スキル | 形式は `SKILL.md`。発見表のパスは別 | 発見表は `$HOME/.agents/skills`。管理者は `/etc/codex/skills` | 発見表の共通パスは `~/.gemini/config/skills/`。CLI だけ `~/.gemini/antigravity-cli/skills/` と `~/.gemini/skills/` | 発見表だけを正にすると、ホームの `.agents/skills` は Codex 用、`.gemini/config/skills` は Antigravity 用 |
| MCP | サーバーそのものは同じでも、設定ファイルは別 | `~/.codex/config.toml` と、信頼済みプロジェクトの `.codex/config.toml`。表は `[mcp_servers.<名前>]`。HTTP は `url` | `~/.gemini/config/mcp_config.json` と `.agents/mcp_config.json`。オブジェクトは `mcpServers`。リモートは `serverUrl`（`url` も可） | TOML を Antigravity は読まない。JSON を Codex は読まない。未信頼のプロジェクト設定は Codex も有効にしない |
| Rules という名前 | 共有しない | `~/.codex/rules/*.rules` と、信頼された `<repo>/.codex/rules/`。中身は Starlark の `prefix_rule` | `.agents/rules/*.md` と `~/.gemini/config/rules/*.md`。`trigger` の frontmatter が必須 | Codex の `.rules` は指示書にならない。frontmatter の無い Antigravity の `rules/*.md` は黙って捨てられる |
| 承認モードとサンドボックス | 共有しない | `~/.codex/config.toml` の `approval_policy` と `sandbox_mode` | App と IDE の設定、CLI は `~/.gemini/antigravity-cli/settings.json` の `toolPermission` | 片方の承認設定は、もう片方の実行許可にならない |

個人スキルの備考は、次のとおりです。

- Antigravity の changelog は `~/.agents/skills` を App と CLI の両方で発見すると書きます。発見ページの表には、このパスがありません。
- Codex のユースケースは `~/.codex/skills` を個人スキルの置き場として残します。発見表にはありません。
- Antigravity の移行表が取り込むスキルは `~/.codex/skills/*/SKILL.md` です。`$HOME/.agents/skills` は移行表にありません。

判断の基準は 1 つです。発見頁の表に、両方のパスとして載っているものだけを共有ファイルにします。表に無いパス、頁同士が割れているパス、同名で中身が違う設定は、ファイルを分けます。

## 置き方

1. 両方に守らせる条件は、普段開くフォルダの `AGENTS.md` に書きます。同じフォルダに `AGENTS.override.md` を置くと、Codex はその段の `AGENTS.md` を読みません。Codex だけの上書きを override にするときは、共通指示も override に書くか、共通指示を祖先に置いて override を子に置きます。Antigravity は `AGENTS.override.md` を発見対象にしません。
2. Antigravity だけの補足は、`GEMINI.md` か、`trigger` 付きの `.agents/rules/*.md` に置きます。frontmatter の無い `rules/*.md` は捨てられます。`trigger: glob` は、特定ファイルの編集時に入れる一例です。`always_on`、`model_decision`、`manual` もあります。
3. サブフォルダの `AGENTS.md` は、そのフォルダ自身か、その子孫を作業対象にしたときに経路へ入ります。ルートだけを開く運用では、存在しない指示として扱います。Antigravity CLI は `--add-dir` と `/add-dir` で対象フォルダを足せます。
4. 手順書は `.agents/skills` に置きます。起動記号だけ、Codex は `$`、Antigravity は `/` と分けます。同名スキルは、Codex では一覧に複数出得ます。Antigravity では 1 つに残ります。プロジェクト内のどの段が勝つかは、発見の説明に書いてありません。
5. MCP とコマンド許可は、ファイルを共有しません。ホームの Codex MCP だけを移すなら、Antigravity App で `/migrate-agent-settings` を使います。写し先は `~/.gemini/config/plugins/<プラグイン名>/mcp_config.json` です。既定のプラグイン名は `migrated-settings` です。プロジェクトの `.codex/config.toml` は、信頼済みのときだけ Codex が読みます。この移行表の対象外なので、別途 JSON を書きます。手で書く先を、ホームの `~/.gemini/config/mcp_config.json` とリポジトリの `.agents/mcp_config.json` のどちらにするかは、確認した移行の説明にはありません。
6. 個人スキルを発見頁の表だけで揃えるなら、Antigravity は `~/.gemini/config/skills` に置きます。Codex の発見表は `$HOME/.agents/skills` です。このホーム直下を Antigravity にも届かせる根拠は、2026 年 11 月の changelog（CLI v1.5.16、App v2.36.0）です。2026-12-07 の発見頁の表にはありません。ユースケースにだけ残る `~/.codex/skills` は、発見表の共有前提にしません。Codex CLI 0.174.0 のテストは、そのパスも探索対象に含みます。

## まとめ

共有してよいのは、普段開くフォルダからリポジトリルートまでの `AGENTS.md` と、同じ範囲の `.agents/skills` です。override を同じ段に置くと、Codex はその段の `AGENTS.md` を読みません。見出しで片方だけを読み飛ばす保証もありません。

MCP、Rules、個人ホームの指示、承認モードは、パスも中身も別です。個人スキルのホーム直下 `.agents/skills` と `~/.codex/skills` は、発見頁の表と changelog やユースケースが割れているので、共有の正本にしません。子フォルダの指示は、そのフォルダを開くまで両方とも自動では入りません。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Codex, Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md.md)
- [Codex, Build skills](https://learn.chatgpt.com/docs/build-skills.md)
- [Codex, Rules](https://learn.chatgpt.com/docs/agent-configuration/rules.md)
- [Codex, Config advanced](https://learn.chatgpt.com/docs/config-file/config-advanced.md)
- [Codex, Config reference](https://learn.chatgpt.com/docs/config-file/config-reference.md)
- [Codex, Reusable Codex skills](https://learn.chatgpt.com/use-cases/reusable-codex-skills.md)
- [Codex, Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp.md)
- [Codex CLI 0.174.0（2026-12-04）](https://github.com/openai/codex/releases/tag/rust-v0.174.0)
- [Codex CLI 0.174.0, プロジェクト指示のバイト上限テスト](https://github.com/openai/codex/blob/rust-v0.174.0/codex-rs/core/src/agents_md_tests.rs)
- [Codex CLI 0.174.0, プロジェクト指示の symlink 注記](https://github.com/openai/codex/blob/rust-v0.174.0/codex-rs/core/src/agents_md.rs)
- [Codex CLI 0.174.0, スキル探索先テスト](https://github.com/openai/codex/blob/rust-v0.174.0/codex-rs/ext/skills/src/host_roots_tests.rs)
- [Antigravity, Customization discovery](https://antigravity.google/docs/customization-discovery)
- [Antigravity, Rules](https://antigravity.google/docs/rules)
- [Antigravity, Agent skills](https://antigravity.google/docs/skills)
- [Antigravity, MCP](https://antigravity.google/docs/mcp)
- [Antigravity, Migrate from Codex](https://antigravity.google/docs/migration/codex)
- [Antigravity, Changelog](https://antigravity.google/docs/changelog)
- [CodexユーザーがGoogle Antigravityを併用するときに知っておきたい設定の共有と違いまとめ](https://zenn.dev/kenchg/articles/codex_google_antigravity)
