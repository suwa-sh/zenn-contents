---
title: "HashiCorpのCI事案で自動更新を止めて再開する判断"
emoji: "🔐"
type: "tech"
topics: ["Terraform", "HashiCorp", "Security", "GitHubActions"]
published: false
---

2026-12-05（UTC）、HashiCorp の自動化用 bot が同社の GitHub リポジトリへブランチを push し、GitHub Actions がリポジトリの秘密を読みました。秘密とは、GitHub がリポジトリに保管し、ワークフローが名前を指定してジョブの環境へ渡す値です。2026-12-07 に Aikido Security が実行ログの調査を公開し、HashiCorp は同日、セキュリティ掲示 [HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) で、CI 上に不正の可能性がある活動を検知して調査を始めたと公表しました。掲示の調査対象には、ビルド、署名、配布に使う認証情報が含まれます。

この記事は、Terraform プロバイダーや HashiCorp 製品の更新を自動化している担当者が、どの版をそのまま使い、どの版から人の判断に戻すかを決める材料です。

件数と秘密の名前は、研究者の記事と、公式の文章と、公開ログとで、指している範囲が違います。

![記事の全体像](/images/hashicorp-ci-ci-cd-aikido-p1_20261208/overview.png)
*この記事の全体像。以下、順に解説します。*

## HashiCorpのCI事案とは

ここでの bot は、HashiCorp の自動化用アカウントです。公開ログに残った実行の実行者は `hc-github-team-secure-vault-core` です。動くのは、その bot が push したブランチ上の GitHub Actions です。保護されたデフォルトブランチへマージされるより前に、秘密の名前がジョブへ渡ります。

### 公式の掲示が書いていること

HCSEC は、HashiCorp がコミュニティフォーラム Discuss に出すセキュリティ掲示の識別子です。HCSEC-2026-64 の投稿は 2026-12-07 18:51 UTC、投稿者は james.warren です。

公式は、2026-12-05 に CI 上で不正である可能性のある活動を検知し、調査を開始し、封じ込めの措置を取った、と書いています。認証情報の特定とローテーション、および調査は、掲示の時点でも続いています。新規のソフトウェアリリースは、調査と検証と認証情報の是正が終わるまで制限する、とも書いています。

調査時点で、公開済みのコミュニティ版とエンタープライズ版のリリースが侵害された証拠は見つかっていない、とも書いています。

利用者向けの推奨は 4 つです。

- ログを見ます。
- Terraform の dependency lock file で、プロバイダーの版を固定します。dependency lock file は、プロバイダーの選択とチェックサムを記録する `.terraform.lock.hcl` です。
- プロバイダーは、Terraform Registry などの公式の配布元から取ります。
- Terraform、プロバイダー、その他の HashiCorp ソフトウェアの自動アップグレードは、調査が終わり、署名用認証情報のローテーションが終わるまで、一時的に避けます。

### 公開ログに残った実行

署名・リリース系として公開ログで確認できる実行は、`hashicorp/terraform-provider-google` の Actions run `47535520042` です。開始は 2026-12-05T15:19:21Z、結果は成功、ログに書かれた workflow 名は `t3`、実行者は `hc-github-team-secure-vault-core` です。`t3` は、そのログに残った workflow の名前です。ジョブログは [run 47535520042](https://github.com/hashicorp/terraform-provider-google/actions/runs/47535520042/job/145721935194)、実行メタデータは [Actions API](https://api.github.com/repos/hashicorp/terraform-provider-google/actions/runs/47535520042) です。

この実行がアップロードした artifact 名は `t3-out` です。artifact は、ジョブが成果物としてアップロードするファイルで、ここでは zip です。upload-artifact が報告したサイズは 642 byte、保持日数は 1 日です。

その workflow が環境変数へ写した秘密の名前は、次の 6 つです。ログでは 6 つとも値が `***` と表示されました。`***` は、GitHub Actions が秘密の値を隠した表示です。

- `HASHI_RELEASES_GITHUB_TOKEN`
- `HASHI_SIGNORE_GITHUB_TOKEN`
- `HC_RELEASES_KEY_PROD`
- `HC_RELEASES_KEY_STAGING`
- `SIGNORE_CLIENT_ID`
- `SIGNORE_CLIENT_SECRET`

この 6 つは、ジョブへ渡した秘密の名前です。署名ファイル名用の公開鍵 ID `72D7468F` は、この 6 つには入りません。`HASHI_RELEASES_GITHUB_TOKEN` と `HASHI_SIGNORE_GITHUB_TOKEN` は、名前が示す GitHub のトークンです。

同じ 6 名前は、この実行より前のコミット `a589d8c`（2026-12-05T00:48:40Z）にある正規の [`.github/workflows/release.yml`](https://github.com/hashicorp/terraform-provider-google/blob/a589d8c78643b16b58473c0a50a2ada0abf086b7/.github/workflows/release.yml) も参照します。

HashiCorp の action [`actions-hc-releases-promote`](https://github.com/hashicorp/actions-hc-releases-promote) の README は、`hc-releases-key` を「hc releases api key」と書いています。プロバイダーのリリース action [`ghaction-terraform-provider-release` v4.2.1](https://github.com/hashicorp/ghaction-terraform-provider-release/blob/534d9c97a43a6782305f0c05a52a6a2715de816b/.github/workflows/hashicorp.yml)（コミット `534d9c97`）は、次の 3 つを別々の入力にしています。

- 署名ファイル名に使う GPG 公開鍵 ID。既定は `72D7468F` です。利用者が `gpg --verify` するとき見る公開鍵 ID で、上の 6 名前ではありません。
- Signore のクライアント資格情報。Signore は、この action が GPG 公開鍵 ID とも hc-releases の key とも別に受け取る資格情報の名前です。ログの `SIGNORE_CLIENT_ID` と `SIGNORE_CLIENT_SECRET` が、この資格情報です。
- hc-releases の key。ログの `HC_RELEASES_KEY_PROD` がこれです。`HC_RELEASES_KEY_STAGING` は、同じ一覧に並ぶもう一つの key 名です。公開 action は、prod の key と公開鍵 ID が別だと書くところまでです。

### すでに持っている版と、これから取り込む版

利用者がすでに持っている版と、これから取り込む版では、信頼を置く場所が違います。

dependency lock file が記録するのは、プロバイダーの選択です。リモートモジュールの版は、ロックファイルの外です。まだ入っていないモジュールは、制約を満たすものの中から選ばれます。レジストリのモジュールは `version` で版を決めます。Git などの直指定は、`ref` にブランチ名、タグ名、またはコミットの SHA-1 を書けます。`source` に `depth` を付けると、`ref` はリモートにあるブランチ名かタグ名に限られ、コミット ID は使えません。

すでに入っているモジュールは、通常の `terraform init` の再実行だけでは入れ替わりません。`terraform init -upgrade` は、記録済みのプロバイダー選択を無視し、モジュールも更新します。仕様は [dependency lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock) と [module block](https://developer.hashicorp.com/terraform/language/block/module) にあります。

bot の push のあと、秘密の名前が出ていき得る先は三つに分かれます。分かれ方はリポジトリごとです。上の google の実行について公開ログが示しているのは、642 byte の artifact のアップロードまでです。

```mermaid
flowchart TD
  bot["bot による push"] --> branch["その bot のブランチ"]
  branch --> job["ブランチ上の<br/>GitHub Actions"]
  job --> names["名前を指定した<br/>リポジトリ秘密"]
  names --> artifact["保持 1 日の<br/>artifact"]
  names --> remote["外部の受信点"]
  names --> joblog["ジョブログ"]
```

版をどこで信じるかは、次のとおりです。

```mermaid
flowchart TD
  locked["事件前のロック<br/>か承認済みの記録"] --> checksum["記録済みチェックサムに<br/>一致するパッケージ"]
  before["2026-12-05 より前の<br/>まだ入っていない版"] --> owner["責任者が配布元と<br/>照合して版を指定"]
  auto["対象製品の<br/>自動アップグレード"] --> bulletin["調査とローテーション完了<br/>または勧告の撤回"]
```

## 注意点

「署名用の認証情報が流出した」という言い方は、3 つの層が重なっています。層を分けると、どこまで信じてよいかが変わります。

| 層 | 公開情報で言えること | まだ言えないこと |
|---|---|---|
| 公式 | ビルド、署名、配布の認証情報を調査している。調査と、署名用認証情報のローテーションが終わるまで、自動アップグレードを避けるよう書いている | どの秘密名がローテーション対象か。取得されたか。悪用されたか |
| 公開ログ（google の t3） | 正規のリリース workflow と同じ 6 秘密名がジョブに渡った。642 byte の zip artifact のアップロードは成功した。値は `***` でマスクされている | 誰が artifact をダウンロードしたか。中身が鍵そのものか |
| 研究者の記事 | Aikido は、認証情報が CI から出たリポジトリを少なくとも 6 つと書き、リリース鍵と Signore が含まれるように見える、と書いている | 公式の件数ではない |

642 byte は、upload-artifact が報告した zip のサイズです。中身が空である、という一次資料はありません。このサイズだけでは、本番の署名鍵の実体が攻撃者の手に渡った、とは言えません。workflow が参照した 6 つの秘密名と、ログの `***` と、artifact の中身は、別の観察です。秘密が有効だったか、artifact にその値が入っていたかは、公開ログでは確認できません。

[SafeDep](https://safedep.io/blog/hashicorp-ci-bot-secret-theft) は、公開情報から artifact のダウンロード者は分からず、認証情報がその後使われたかは HashiCorp の内部ログでないと分からない、と書いています。2026-12-08 の artifacts API では、この run の artifact 件数は 0 でした。保持日数 1 日の期限のあとです。

`HC_RELEASES_KEY_PROD` を、利用者が `gpg --verify` する公開鍵 `72D7468F` と同じものとして読まないでください。公開 action では、前者は hc-releases の key、後者は署名ファイル名用の公開鍵 ID です。プラグイン署名の説明は [Plugin signatures](https://developer.hashicorp.com/terraform/cli/plugins/signing) にあります。Signore のクライアント資格情報は、そのどちらとも別の入力です。Signore のクライアント秘密だけで、`72D7468F` 向けの新しい署名を作れるかは、公開ソースでは確認できませんでした。公式が「署名用認証情報」と書いているので、利用者側の扱いは、署名が付いているから新しい版を自動で入れる、を止める、で足ります。

2026-09-10 の [HCSEC-2026-33](https://discuss.hashicorp.com/t/hcsec-2026-33-hashicorp-linux-signing-gpg-key-update-ca026560/77734) は、別の掲示です。対象は Linux の APT / RPM 用 GPG で、指紋は `D55C 0D1A C78A 8D81 26CB 631C FC9C A96A CA02 6560` です。指紋の掲載は [HashiCorp Trust](https://www.hashicorp.com/en/trust/security) にあります。12 月 5 日の CI 事案のローテーション完了を、9 月の鍵交換で代用しないでください。

「少なくとも 6」と「12」は、[Aikido の記事](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)の中の、別の数え方です。

- 12 は、不正なブランチが入った `hashicorp` 組織のリポジトリ数、という Aikido の数え方です。記事が触れる内訳は、vault、consul、hcp、enos、go-discover、Terraform provider の aws / google / google-beta / azurerm / hcp、packer、dev-portal です。
- 少なくとも 6 は、実行ログ上で認証情報が CI 環境から出た、と Aikido が書いたリポジトリです。名前は `terraform-provider-azurerm`、`vault`、`terraform-provider-google`、`terraform-provider-aws`、`dev-portal`、`packer` です。`terraform-provider-hcp` は「highly likely」で、6 には入っていません。
- [GMO Flatt Security](https://blog.flatt.tech/entry/hashicorp_repo_compromise) は、bot 3 つ、公開リポジトリ 13 件と数えます。13 件目に当たる [`hashicorp-forge/terraform-provider-enos` の PR 58](https://github.com/hashicorp-forge/terraform-provider-enos/pull/58) は、2026-12-08 も open、未マージでした。作成者は `hc-github-team-secure-quality`、作成時刻は 2026-12-05T14:57:00Z です。組織が `hashicorp` ではないので、Aikido の 12 と食い違うのではなく、数えている母集団が違います。

SafeDep は、攻撃者側の受信点が応答した例（vault、azurerm、go-discover、enos）と、artifact に書いた例（google のリリース系、aws）と、ジョブログに書いた例（packer）を分けています。この分け方の対象は、Aikido の 6 件と一致しません。go-discover と enos は Aikido の 6 件に無く、Aikido の 6 件にある dev-portal は、SafeDep のこの 3 分類の例にありません。一方の列挙から、もう一方の件数を作り直すことはできません。

公式の「侵害された証拠は見つかっていない」の主語は、公開済みのコミュニティ版とエンタープライズ版のリリースです。Terraform Registry 上のプロバイダーと、developer.hashicorp.com のインストール手順を、その文はクリアした対象として名指ししていません。自動アップグレードを避ける文は、Terraform とプロバイダーを名指ししています。

Aikido は、デフォルトブランチ、リリースブランチ、リリース、開発者サイトの本番デプロイに、悪意あるコードは見つからなかった、と書いています。これは公式の文より、見たと書く範囲が広いです。公式の文より強い保証にはしません。

この CI 事案に紐づく CVE 番号は、公開資料からは確認できませんでした。

公開情報のまま残っている問いは、次のとおりです。

- 642 byte の中身を誰がダウンロードしたかは、公式の続報待ちです。
- Signore のクライアント資格情報で、公開鍵 `72D7468F` の検証を通る署名を新しく作れるかは、未確認です。
- 開発者サイトの本番のインストール手順が、事件のあとで変わっていないかは、公式がそこを「未侵害」と名指ししていないため、分かりません。
- ローテーション完了の掲示が、全製品一括か、製品ごとかは、まだ書かれていません。

## 自動更新を止めて戻す条件

止めるかは、依存関係の取り込み責任者が決めます。止める対象は、HCSEC-2026-64 が書いた Terraform、プロバイダー、その他の HashiCorp ソフトウェアの自動アップグレードです。Renovate や Dependabot は、依存の更新を自動で提案・取り込む仕組みです。`terraform init -upgrade` も、記録済みの選択を無視して取り直す実行です。止める主体はこれらの仕組みではなく、それらの設定を変える責任者です。

自動更新を戻す証拠は、次のどちらかです。

1. HCSEC-2026-64 のスレッドか、それに代わる公式のセキュリティ掲示が、調査の完了と、対象にした署名用認証情報のローテーションの完了を、戻す製品の範囲とともに書いている。
2. 同じ種類の公式の文が、自動アップグレードを避ける勧告を取り下げている。

署名の検証が成功したことは、このどちらの代わりにもしません。公式がまだ調査中だと書いた対象を、利用者の `gpg --verify` が上書きしないためです。公開情報は、「鍵が空だった」とも「公開鍵そのものが盗まれた」とも、そこまでは言っていません。

特定の版だけを安全だと名指しした公式の文は、その版を責任者が指定して入れる根拠です。自動更新の再開にはしません。名指しされた版は、HashiCorp の通常の配布元にあり、タグと changelog が一致することを見ます。

2026-12-08（JST）時点では、18:51 UTC の掲示以降に「再開してよい」という公式更新は、同じスレッド（返信 0、更新時刻は投稿時刻のまま）、status.hashicorp.com の新しい incident、ブログ Atom の先頭には見当たりませんでした。再開の公式更新が無いことは、停止を緩める材料にはなりません。

## 人が版を指定して入れるとき

事件より前の公開日は、候補を選ぶ根拠です。ファイルを照合した結果ではありません。

GitHub Releases の安定版の先頭として照会できたものは、次のとおりです。いずれも 2026-12-05 より前です。

| 製品 | 安定版の先頭 | 公開日 |
|---|---|---|
| Terraform | v1.17.3 | 2026-12-02 |
| terraform-provider-aws | v6.75.0 | 2026-12-03 |
| terraform-provider-azurerm | v5.16.0 | 2026-12-03 |
| terraform-provider-google | v8.12.0 | 2026-11-17 |
| Vault | v2.2.2 | 2026-11-12 |
| Packer | v1.16.3 | 2026-11-25 |
| Consul | v2.1.1 | 2026-12-01 |

自動更新を一律に止めると、事件より前に出た修正の取り込みは遅れます。遅らせない経路は、責任者が版を指定する手動の手順です。自動更新の再開ではありません。

- 事件より前からロックに記録されているプロバイダー版、またはこの節の手順で責任者が承認した記録は、そのチェックサムに一致するパッケージを使い続けてよいです。事件のあとに初めて作ったロックは、それだけでは承認にしません。`-upgrade` は実行しません。
- まだ入っていない修正で、公開時刻が 2026-12-05 より前のものは、公式の配布元から取ります。事件より前に信頼したチェックサムか、保管してある成果物と照合してから、責任者が版を指定して入れます。照合する材料が無いときは、修正の緊急性と、調査中に新しいチェックサムを初めて信頼することを、責任者が合わせて判断します。
- リモートモジュールはロックファイルの外です。レジストリ経由で新しく選ぶときは、厳密な `version` 制約を固定します。Git から直接取るときは、確認したコミットの SHA-1 を `ref` に指定します。`source` に `depth` があるときは、`ref` はブランチ名かタグ名に限られるので、SHA-1 を使うときは `depth` を外します。すでに入っているモジュールは、通常の `terraform init` の再実行だけでは入れ替わりません。

[HCSEC-2026-63](https://discuss.hashicorp.com/t/hcsec-2026-63-consul-vulnerable-to-unauthorized-modification-of-peer-imported-catalog-data/78818)（[CVE-2026-135251](https://nvd.nist.gov/vuln/detail/CVE-2026-135251)）は、影響を Consul と Consul Enterprise の 2.1.0 までとし、修正版を Community の 2.1.1、Enterprise の 2.1.1 と 1.21.20 としています。この範囲に Consul を置いているなら、候補はその修正版です。途中の版で一度影響がなくなり、その次から再び影響を受ける、という区間は、135251 には書いてありません。どの候補を指定するかは、影響範囲に置いた責任者が決めます。Community の v2.1.1 は、GitHub Release の 2026-12-01 です。Enterprise の 2.1.1+ent は [HashiCorp Releases](https://api.releases.hashicorp.com/v1/releases/consul/2.1.1+ent) の 2026-12-01T16:53:26Z、1.21.20+ent は [1.21.20+ent](https://api.releases.hashicorp.com/v1/releases/consul/1.21.20+ent) の 2026-12-01T10:13:28Z です。どちらも事件の日より前です。

135251 は、transaction API の認可回避です。対応する掲示は [HCSEC-2026-63](https://discuss.hashicorp.com/t/hcsec-2026-63-consul-vulnerable-to-unauthorized-modification-of-peer-imported-catalog-data/78818) です。使うには、呼び出し元から Consul の HTTP API または RPC に届くこと、ACL が有効であること、インポート済みのピアリングデータがあること、インポート済みのノードまたはサービスと同じ名前への `node:write` または `service:write` を持つローカル ACL トークンがあることが要ります。`node:write` と `service:write` は、その名前に対する ACL の権限です。ACL は Consul のアクセス制御です。ピアリングは、別クラスタのカタログをインポートする機能です。カタログは、サービス発見に使うノードとサービスの一覧です。エクスポート元の正本は変わりません。ピアリングを使っていなければ、インポートされたカタログはありません。

[CVE-2026-135255](https://nvd.nist.gov/vuln/detail/CVE-2026-135255) は、`block_endpoints` と `allow_write_http_from` が HTTP resource API に効かない、というものです。HTTP resource API は、Consul の HTTP API のうち、この二つの設定が効かないと書かれた面です。`block_endpoints` と `allow_write_http_from` は、Consul が HTTP API への到達を絞る設定名です。NVD の公開は 135251 と同じく 2026-12-02 です。HashiCorp が CVE に登録した範囲では、Community は 1.17.0 以上 2.1.1 未満が影響を受け、修正版は 2.1.1 です。Enterprise も 1.17.0 以上 2.1.1 未満が範囲です。Enterprise の 1.21.20 以上 1.22.0 未満は影響を受けません。Enterprise の 1.22.0 以上 2.1.1 未満は再び影響を受けます。1.17.0 以上 1.21.20 未満の Enterprise の修正版は、1.21.20 または 2.1.1 です。1.22.0 以上 2.1.1 未満の Enterprise の修正版は 2.1.1 です。登録範囲の機械可読な affected は [MITRE の CVE レコード](https://cveawg.mitre.org/api/cve/CVE-2026-135255) にあります。

HCSEC-2026-64 が、自社のログと照合するために書いた接続先は、`154.192.25[.]245`、`32.197.127[.]15`、`84.75.40[.]249`、`euploading[.]com`、`app.lhr[.]life` です。Consul の CVE の条件ではありません。角括弧は、掲示の表記のままです。自社ログにこれらの接続先が無いかを見るための値です。

上記の再開条件を満たすまでは、公開日にかかわらず、対象製品の自動アップグレードは止めたままにします。事件より前の版を入れるときは、この節の手動の手順に限ります。特定の版だけを安全だと名指しされたときは、その版の手動取り込みに限ります。

## まとめ

HCSEC-2026-64 は、ビルド、署名、配布の認証情報を調査中だと書き、Terraform、プロバイダー、その他の HashiCorp ソフトウェアの自動アップグレードを、調査と署名用認証情報のローテーションが終わるまで避けるよう書いています。止めるのは、取り込みの責任者です。

戻してよいのは、調査の完了とローテーションの完了が、戻す製品の範囲とともに公式に書かれたときか、回避の勧告が公式に取り下げられたときです。署名検証の成功や、特定の版だけを安全だと名指しした文は、自動更新の再開にはしません。事件より前の版は、公式の配布元と、事件より前から信頼できる照合材料で、責任者が指定して入れます。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- HashiCorp, HCSEC-2026-64, 2026-12-07. https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844
- HashiCorp, HCSEC-2026-33, 2026-09-10. https://discuss.hashicorp.com/t/hcsec-2026-33-hashicorp-linux-signing-gpg-key-update-ca026560/77734
- HashiCorp, Trust / security. https://www.hashicorp.com/en/trust/security
- HashiCorp, Dependency lock file. https://developer.hashicorp.com/terraform/language/files/dependency-lock
- HashiCorp, Plugin signatures. https://developer.hashicorp.com/terraform/cli/plugins/signing
- HashiCorp, Module block. https://developer.hashicorp.com/terraform/language/block/module
- GitHub Actions run 47535520042 のジョブログ. https://github.com/hashicorp/terraform-provider-google/actions/runs/47535520042/job/145721935194
- 同 run の実行メタデータ. https://api.github.com/repos/hashicorp/terraform-provider-google/actions/runs/47535520042
- コミット a589d8c の release.yml. https://github.com/hashicorp/terraform-provider-google/blob/a589d8c78643b16b58473c0a50a2ada0abf086b7/.github/workflows/release.yml
- ghaction-terraform-provider-release v4.2.1. https://github.com/hashicorp/ghaction-terraform-provider-release/blob/534d9c97a43a6782305f0c05a52a6a2715de816b/.github/workflows/hashicorp.yml
- actions-hc-releases-promote. https://github.com/hashicorp/actions-hc-releases-promote
- hashicorp-forge/terraform-provider-enos PR 58. https://github.com/hashicorp-forge/terraform-provider-enos/pull/58
- HashiCorp, HCSEC-2026-63. https://discuss.hashicorp.com/t/hcsec-2026-63-consul-vulnerable-to-unauthorized-modification-of-peer-imported-catalog-data/78818
- HashiCorp Releases, Consul Enterprise 2.1.1+ent. https://api.releases.hashicorp.com/v1/releases/consul/2.1.1+ent
- HashiCorp Releases, Consul Enterprise 1.21.20+ent. https://api.releases.hashicorp.com/v1/releases/consul/1.21.20+ent
- NVD, CVE-2026-135251. https://nvd.nist.gov/vuln/detail/CVE-2026-135251
- NVD, CVE-2026-135255. https://nvd.nist.gov/vuln/detail/CVE-2026-135255
- MITRE, CVE-2026-135255. https://cveawg.mitre.org/api/cve/CVE-2026-135255
- Aikido Security, 2026-12-07. https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk
- SafeDep, 2026-12-07. https://safedep.io/blog/hashicorp-ci-bot-secret-theft
- GMO Flatt Security. https://blog.flatt.tech/entry/hashicorp_repo_compromise
