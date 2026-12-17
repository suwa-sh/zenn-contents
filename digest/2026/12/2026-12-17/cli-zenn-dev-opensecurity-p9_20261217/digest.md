# チャット許可とCLI型エージェント禁止の差をデータ経路・実行権限・監査記録で審査する

元記事: [元記事を読む](../../../../../articles/cli-zenn-dev-opensecurity-p9_20261217.md)

## ひとことで言うと

AI 開発ツールの導入審査は、利用経路ごとにデータ経路・実行権限・監査記録の 3 列で判定します。

## 核心ポイント

- 審査票の 1 行は、クライアント・契約・起動方法が揃った利用経路にします。同じ製品でも経路で仕様が変わります。
- データ経路・実行権限・監査記録の 3 列を確認します。情報の欠落、設定の固定不可、迂回経路、記録の発行者しか検証できない構成は不合格です。
- 端末管理設定や権限モードだけでは統制が抜けます。クラウド実行環境や環境変数、間接アクセスで効かない例があります。
- 監査ログに本文を残すと保管先が新たなデータ経路になります。閲覧権限と保存期間も同じ行に書きます。

## メンタルモデル

![AI 開発ツールの経路別 3 列審査](images/structure.png)

左の利用経路から中央の 3 列を確認し、右端の許否へ振り分ける構造です。

## 具体例

| 利用経路 | 審査で見つかる差 |
|---|---|
| Claude Code のローカル実行 | 端末管理設定が効きますが、ローカルに平文記録が残ります。 |
| Claude Code のクラウド実行 | 端末設定や MDM が届かず、記録はサーバー側に残ります。 |
| OpenSecurity Code（国内推論製品）の API 直結 | 仮名化ツールを通さないと、元のコードがそのまま送信されます。 |

## 適用と判断

向く場面:

- チャット許可と CLI 禁止の差を整理したいときに使えます。
- AI 開発ツールの導入審査票を設計したいときに使えます。

確認項目:

- 許可済みチャットが周辺ファイルや外部ツールを呼ばないか確認しましたか。
- 端末設定が届かないクラウド経路を別行に分けましたか。
- 監査ログの検証の限界を審査票に書きましたか。

## 限界・注意点

- 参考の OpenSecurity ガイドにある仕様は事業者の自己申告で、独立した第三者の測定報告書は未確認です。
- OpenSecurity の仮名化は識別子やコメントの置換で、暗号化ではありません。予約語は残り、画像や PDF は対象外です。
- 共有秘密鍵の署名を使う監査記録は、第三者による公開鍵検証とは異なります。
- プロンプト本文を保存しない監査記録では、事後の全文追跡ができません。
- 3 列審査の効果の実測は未確認です。社内規程との突合は各組織で行います。

## 参考

- [元記事（チャット許可とCLI型エージェント禁止の差をデータ経路・実行権限・監査記録で審査する）](../../../../../articles/cli-zenn-dev-opensecurity-p9_20261217.md)
- [OpenSecurity Guide #E1（2026-12-16）](https://opensecurity.jp/guides/ai-coding-agent-enterprise-governance.html)
- [OpenSecurity Guide #E2（2026-12-16）](https://opensecurity.jp/guides/zdr-source-code-encryption-gateway.html)
- [Anthropic: Claude Code data usage](https://code.claude.com/docs/en/data-usage)
- [GitHub: Session data](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/session-data)
