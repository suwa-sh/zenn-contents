# Google Workspaceの外部AI接続をGoogle MCPへ寄せる新方針と例外管理

元記事: [Google Workspaceの外部AI接続をGoogle MCPへ寄せる新方針と例外管理](../../../../../articles/google-gmail-ai-japan-cnet-p5_20261216.md)

## ひとことで言うと

GoogleはWorkspaceの外部AI接続を公式窓口Google MCPへ寄せます。例外と台帳整理を解説します。

## 核心ポイント

- 2027年2月1日から、外部AIはGoogle MCPか公式CLIでWorkspaceへ接続します。
- 許可は開発者のAI用申告、ユーザー同意、クライアント制御、操作確認（既定は組織内読取のみ許可）の多層です。
- 同一組織の内部連携は、特権管理者の宣誓や外部非共有など5条件を全て満たせばREST APIを残せます。
- 日次5,000回超の外部利用は有償枠が必要です。有償枠のGmail・Calendar・DriveのMCPは2027年4月から初回成功分から課金されます。
- Driveでダウンロード・コピー・印刷が制限されたファイルは、AI検索から除外されます。

## メンタルモデル

![外部AI接続の制御構造と例外経路](images/structure.png)

上の枠が制御主体、下の枠が接続経路です。外部AIと内部連携の経路の違いを上から下へ辿れます。

## 具体例

社内連携を「MCP移行済み」「期限前移行可」「内部例外」「移行不可」の4区分で管理します。ChatGPTやClaudeへトークンを渡す連携は第三者共有のため、移行対象として扱います。移行不可に残す連携は、期限・所有者・最終方針を台帳へ明記します。

## 適用と判断

向く場面:

- Workspaceと外部AIの接続台帳を管理するときです。
- 2027年2月前に既存REST連携を仕分けるときです。
- 社内連携を例外で残すか判断するときです。

確認項目:

- 既存連携を4区分へ仕分けましたか。
- 人間向けとAI用のOAuthクライアントを分けましたか。
- 操作確認の既定値を部門へ伝えましたか。
- 日次5,000回超の外部利用に有償枠を計画しましたか。
- 自社管理画面の展開状況を実機で確認しましたか。

## 限界・注意点

- 2027年2月の強制は直接RESTを無償枠へ絞る仕様です。上限内でも規約の迂回は禁止です。
- 操作確認はMCPと公式CLI経由の外部AI専用で、既存のREST連携には掛かりません。
- 特定ファイル遮断などの提供予定機能は例外設計の前提にできません。
- 日本テナントでの管理画面展開状況は実機で未確認です。
- 個人アカウントやGeminiが対象か、一部APIの無償枠は未確定です。

## 参考

- [元記事: Google Workspaceの外部AI接続をGoogle MCPへ寄せる新方針と例外管理](../../../../../articles/google-gmail-ai-japan-cnet-p5_20261216.md)
- [Workspace AI Tools Addendum](https://workspace.google.com/terms/ai-tools/)
- [Usage tiers and quotas](https://developers.google.com/workspace/guides/quota-usage-tiers)
- [Quota pricing](https://developers.google.com/workspace/guides/quota-pricing)
- [Drive MCP server file eligibility](https://developers.google.com/workspace/drive/api/guides/drive-mcp-server-file-eligibility)
