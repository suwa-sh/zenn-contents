# CodexとAntigravityで共有できる指示と二重管理になる指示

元記事: [本文を読む](../../../../../articles/codex-antigravity-cli-zenn-p8_20261207.md)

## ひとことで言うと

OpenAIのCodexとGoogleのAntigravityで、共有できる指示と別管理の設定を公式仕様で分けます。

## 核心ポイント

- 共有の正本は、開いたフォルダからルートまでの `AGENTS.md` と `.agents/skills`（手順書）です。
- 開いたフォルダより下の指示は自動で読みません。そのフォルダか子孫を開いたときだけ経路に入ります。
- 同じ段に `AGENTS.override.md` があると Codex は `AGENTS.md` を無視します。Antigravity は上書き側を読みません。
- MCP（外部ツール接続）・個人ホームの指示・実行許可は分けます。RulesもCodexはコマンド許可、Antigravityは条件付き指示で別物です。
- `.agents/skills` の起動記号は Codex が `$`、Antigravity が `/` です。同名時の扱いも両者で異なります。

## メンタルモデル

![設定の切り分け](images/structure.png)

上段の両ツールから、共有と別管理の読込経路を2枠で示します。図中の `GEMINI.md` は Antigravity 専用の指示ファイルです。

## 具体例

`repo/` ルートを開いたときの扱いです。

| ファイル | 扱い |
|---|---|
| `AGENTS.md` / `.agents/skills/review/SKILL.md` | 経路に入り両方が読む |
| `src/routes/AGENTS.md` | 自動では読まない。そこを開くと読む |

## 適用と判断

向く場面:
- 同じリポジトリで両ツールを併用するときです。
- 指示や手順書の配置を決めるときです。

確認項目:
- 共通指示を開いたフォルダか祖先に置きましたか。
- 同じ段に `AGENTS.override.md` がありませんか。
- 子フォルダの指示を使うとき、そこを開いていますか。
- MCP・Rules・実行許可を別ファイルにしましたか。

## 限界・注意点

- 根拠は2026-12-07時点の公式文書です。実測検証は含みません。
- 共有ファイル内の見出し単位で片方だけ読み飛ばす保証はありません。
- サイズ上限は両ツールで単位が異なり、残る量が変わります。
- Antigravity の Rules は発火条件の定義が無いと捨てられます。
- Antigravity のプロジェクト内同名順は未記載で、個人スキルは公式頁間でパスが割れます。

## 参考

- [元記事: CodexとAntigravityで共有できる指示と二重管理になる指示](../../../../../articles/codex-antigravity-cli-zenn-p8_20261207.md)
- [Codex, Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md.md)
- [Codex, Build skills](https://learn.chatgpt.com/docs/build-skills.md)
- [Antigravity, Customization discovery](https://antigravity.google/docs/customization-discovery)
- [Antigravity, Migrate from Codex](https://antigravity.google/docs/migration/codex)
