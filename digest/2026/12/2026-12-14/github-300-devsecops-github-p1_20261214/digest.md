# GitHub社内約4,300リポジトリ複製事案から見る開発端末の資格情報と監査ログの設計

元記事: [GitHub社内約4,300リポジトリ複製事案から見る開発端末の資格情報と監査ログの設計](../../../../../articles/github-300-devsecops-github-p1_20261214.md)

## ひとことで言うと

GitHubの社内リポジトリ複製事案から、端末トークンの権限分離と監査ログの外部保全設計を解説しています。

## 核心ポイント

- 悪意あるエディタ拡張の自動更新からGitHub CLIトークンが流出し、約4,300件の社内リポジトリが複製されました。
- 流出したトークンでCIの自動処理が追加され、秘密情報が出力された直後に実行履歴ごと削除されました。
- 実行履歴はリポジトリの書込権限で消せますが、渡された秘密情報名は別の監査ログに残ります。

## メンタルモデル

![端末トークン流出からCI秘密情報・監査ログまでの経路](images/behavior.png)

左の開発者端末から右のGitHub社内環境へ侵害が広がる経路です。中央の自動処理は、実行履歴と監査ログに分かれるほか、取得したbot資格情報で複製も広げます。

## 具体例

11リポジトリで実行履歴が消されましたが、GitHubは監査イベントから渡された秘密情報名の一覧を特定しました。この記録はWebの監査画面に出ないため、APIや外部転送で取得します。

## 適用と判断

向く場面:
- 開発端末でGitHub CLIとエディタ拡張を使う組織の権限設計です。
- CIの実行履歴が消されても侵害範囲を追える監査体制の設計です。
- 社内リポジトリに置く機微情報の分類を見直すときです。

確認項目:
- 監査ログをリポジトリの書込権限から独立した保存先へ外部転送していますか。
- 監査ログの外部転送に、渡された秘密情報名のイベントを含めていますか。
- 開発者トークンから重要秘密情報のある自動処理への書込を制限していますか。
- 開発端末でエディタ拡張の自動更新を制限していますか。

## 限界・注意点

- 監査ログに残るのは秘密情報の名前だけです。対象になった秘密情報は悪用の確認を待たずに更新します。
- 複製などのGit操作イベントの保持期間は7日間のため、長期追跡には事前の外部転送が必要です。
- 顧客リポジトリのデータへの侵入は未確認ですが、社内リポジトリに顧客の運用・管理情報が一部含まれていました。
- 通知された顧客数、複製リポジトリの詳細一覧、マルウェアのトークン読取経路は未公表です。

## 参考

- [元記事: GitHub社内約4,300リポジトリ複製事案から見る開発端末の資格情報と監査ログの設計](../../../../../articles/github-300-devsecops-github-p1_20261214.md)
- [Update on the May 2026 GitHub security incident — GitHub Blog (2026-12-10)](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)
- [Investigation update: GitHub Enterprise Server signing key rotation — GitHub Blog (2026-05-20, updated 2026-05-26)](https://blog.github.com/security/investigating-unauthorized-access-to-githubs-internal-repositories/)
- [Postmortem: Nx Console v18.95.0 supply-chain compromise — Nx Blog (2026-05-21)](https://nx.dev/blog/nx-console-v18-95-0-postmortem)
- [GHSA-c9j4-9m59-847w — GitHub Security Advisories](https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w)
