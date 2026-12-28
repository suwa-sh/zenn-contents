# Skills over MCPで手順をサーバーから配る

元記事: [Skills over MCPで手順をサーバーから配る](../../../../../articles/mcp-skills-over-mcp-zenn-p4_20261228.md)

## ひとことで言うと

サーバーは手順書を配り、ホスト（受け取るアプリ）が照合してから使います。

## 核心ポイント

- サーバーの関数はそのまま残し、複数手順は手順ファイルのディレクトリで配ります。
- 識別子は、ホストがサーバーに付けた識別と、手順ファイルのURIの組です。
- 一覧はURI、名前、説明、digest（照合用の値）を返します。
- digestの一致は、読んだ中身と一覧が同じことです。
- 保存した承認は、URIとdigestの集合が変わると失効します。

## メンタルモデル

![一覧を配り、照合と承認のあとで本文を渡す](images/structure.png)

図の本文は手順の中身です。図の「ロード時に読む」は、本文の「使うとき」です。

## 具体例

例として、返品の手順を `skills/refunds/` に置きます。公式の Python 例では、AIへ先に出すのは名前、URI、説明だけです。

## 適用と判断

向く場面:

- サーバーの使い方を一緒に配るときです。
- 複数の呼び出しにまたがる手順を配るときです。
- サーバー説明に収まらない手順を配るときです。

確認項目:

- 識別キーにサーバーの識別を含めていますか。
- 保存する承認をURIとdigestの集合に結んでいますか。
- 手順ファイルは使うときだけ読んでいますか。
- 同名の手順を区別して残していますか。
- digest一致のあと、安全性を別に見ていますか。

## 限界・注意点

- この配り方はまだ試験段階で、Pythonから使う部品は変わり得ます。
- 一覧と中身を揃えて書き換えると、照合は成功します。
- Claude Codeでは、届いた手順が権限を広げる指定は対象外です。
- サーバーにつながっていても、手順の中身の正しさは別に確かめます。
- Codexがこの配り方に対応するかは、公開の対応表からは分かりません。

## 参考

- [元記事: Skills over MCPで手順をサーバーから配る](../../../../../articles/mcp-skills-over-mcp-zenn-p4_20261228.md)
- [仕様 specification/beta/skills.mdx](https://github.com/modelcontextprotocol/ext-skills/blob/main/specification/beta/skills.mdx)
- [SEP-2640: Skills Extension](https://modelcontextprotocol.io/seps/2640-skills-extension)
- [Agent Skills 仕様](https://agentskills.io/specification)
- [Python SDK: Serve and use Skills over MCP](https://py.sdk.modelcontextprotocol.io/advanced/skills/)
- [Claude Code: Use skills from MCP servers](https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers)
