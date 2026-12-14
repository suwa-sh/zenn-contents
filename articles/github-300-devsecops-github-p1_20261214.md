---
title: "GitHub社内約4,300リポジトリ複製事案から見る開発端末の資格情報と監査ログの設計"
emoji: "🔐"
type: "tech"
topics: ["GitHub", "Security", "GitHubActions", "DevSecOps", "AuditLog"]
published: false
---

2026年5月に発生したGitHubの社内リポジトリ複製事案について、GitHubは2026年12月10日に調査完了を報告しました。発端は開発者端末に入っていたサードパーティ製VS Code拡張機能の自動更新であり、そこからGitHub CLIの認証トークンが流出し、社内リポジトリの複製とGitHub Actionsのsecret抽出へと連鎖しました。

この記事では、[GitHubの2026年12月10日および5月の公式報告](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)、[Nxの事後報告書](https://nx.dev/blog/nx-console-v18-95-0-postmortem)、各種脆弱性データベースおよびGitHub公式ドキュメントの一次情報をもとに、開発端末の資格情報がCIのsecretまで届く経路、実行ログが削除されたあとに残る監査記録の仕組み、読み違いやすい注意点、そして自組織で確認すべき実務上の対策を整理します。

![記事の全体像](/images/github-300-devsecops-github-p1_20261214/overview.png)
*この記事の全体像。以下、順に解説します。*

## 2026年5月のGitHub社内リポジトリ複製事案とは

2026年5月18日、GitHub従業員の端末に入っていたサードパーティ製VS Code拡張機能「Nx Console」（識別子 `nrwl.angular-console`、モノレポ向けビルドツールNxの公式エディタ拡張）が、悪意のあるコードを含むバージョン `18.95.0` へ自動更新されました。約15:21 UTCにこの拡張機能が従業員のGitHub CLI（`gh` コマンド）用OAuth tokenを攻撃者側へ送信しました。OAuth tokenとは、CLIや外部アプリがユーザーに代わってGitHub APIやリポジトリへアクセスするための認証トークンです。

攻撃者は奪取したtokenと、そこからさらに得た資格情報を使い、GitHubの社内privateリポジトリを複製しました。あわせて、11の社内リポジトリでGitHub Actionsのworkflowを実行し、そのjobが参照できるsecretを出力させました。GitHubは2026年12月10日の報告（著者表示: Alexis Wales）で、複製された社内privateリポジトリは約4,300件（5月時点の約3,800件から追加調査で更新）とし、調査の完了を発表しています。

### 発生から調査完了までの時系列

公式報告およびNxの事後報告書に基づく主な経過は次のとおりです。

| 日時 (UTC) | 出来事 |
|---|---|
| 2026-05-18 12:30 | Visual Studio Marketplaceに悪意のあるNx Console `18.95.0` のアップロードが登録 |
| 2026-05-18 12:33 | Open VSX（VS Code互換エディタ向けのオープンな拡張機能レジストリ）でも公開 |
| 2026-05-18 12:36 | Nx側へ発行者メールが到着 |
| 2026-05-18 12:47–12:48 | Nxがunpublishを実施（Marketplace登録上は12:48 UTC、公開時間は約18分） |
| 2026-05-18 13:09 | Open VSXでの公開を停止（公開時間は約36分） |
| 2026-05-18 約15:21 | GitHub従業員端末の拡張機能からGitHub CLI OAuth tokenが外部送信される |
| 2026-05-18 16:45 | workflow run（Actionsの実行履歴）の削除とarchive（ZIP等によるリポジトリの一括取得）の連続downloadの組み合わせにより自動検知 |
| 2026-05-18 16:48–17:47 | 盗んだtokenで社内privateリポジトリ3,566件をarchiveとしてdownload、さらに数件をclone |
| 2026-05-18 17:58 / 18:03 | インシデント対応へ引き継ぎ（17:58）、起票（18:03） |
| 2026-05-18 19:58 | 盗んだOAuth tokenを失効（bot資格情報での追加workflowは19:57–22:55 UTCまで継続） |
| 2026-05-19〜20 | 内部の自動化アカウントtokenと複数のSlack bot tokenによる社内GitHub API・Slack照会をCanary token（不正な照会を検知する囮の認証情報）が検知し失効・削除 |
| 2026-05-23 | 封じ込めを確認 |
| 2026-05-26 | GHES（GitHub Enterprise Server、企業向けセルフホスト版GitHub）管理者向けにGPG公開鍵のローテーション手順を公開 |
| 2026-12-10 | 第三者による複製データのレビューを経て、影響のあったEnterprise顧客へ直接通知し調査完了を報告 |

入り口はGitHub製品の不具合ではなく、サードパーティ製拡張機能の特定バージョン `18.95.0` のみです。GitHubの脆弱性アドバイザリ（GHSA: [GHSA-c9j4-9m59-847w](https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w)）では影響範囲を `18.95.0`、修正済みバージョンを `18.100.0` としています。Nxは `nx` 本体、公式 `@nx/*` パッケージ、Nx Cloudはいずれも対象外と説明しています。

### 資格情報からCI secretと社内リポジトリへ至る経路

端末上のユーザープロセスから流出したtokenは、そのtokenが書き込めるリポジトリのActionsへ渡り、jobに紐づくsecretとリポジトリ本体の双方へ到達しました。このとき、Actionsの実行ログと監査ログのイベントは別の記録として扱われます。

```mermaid
flowchart TD
    ext["Nx Console 18.95.0 の<br/>自動更新"] --> tok["従業員の GitHub CLI<br/>OAuth token"]
    tok --> wf["社内リポジトリへ<br/>workflow を push"]
    wf --> job["11 リポジトリで job が<br/>secret を受け取る"]
    job --> runlog["実行ログに出力し<br/>run を削除"]
    job --> audit["監査イベント<br/>prepared_workflow_job<br/>(渡されたsecret記録)"]
    job --> bot["bot や自動化アカウントの<br/>資格情報"]
    tok --> arc["archive download<br/>3,566 件"]
    tok --> few["最初の token による<br/>数件の clone"]
    bot --> more["bot 資格情報による<br/>追加 clone"]
    bot --> slack["Slack bot token で<br/>社内を照会"]
    arc --> copied["複製された社内 private<br/>リポジトリ 約 4,300 件"]
    few --> copied
    more --> copied
    copied --> ghes["GHES 更新パッケージの<br/>署名秘密鍵"]
    copied --> cust["顧客が提供した<br/>運用・管理情報"]
```

攻撃の流れには次の特徴があります。

- **workflow経由のsecret抽出とログ削除**: 盗まれたtokenは数分以内に社内リポジトリへworkflowをpushするために使われました。workflowはrepository secretおよびorganization secretを出力し、攻撃者はその直後にworkflow runを削除して実行ログを消しています。最初のworkflowから得たbot資格情報でも同じ手口が繰り返され、対象は社内11リポジトリに及びました。
- **リポジトリの大量複製**: 最初のtokenによるarchive download 3,566件と数件のcloneに加え、bot資格情報による追加cloneを合わせて約4,300リポジトリが複製されました。
- **Canary tokenによる後続照会の検知**: 5月19日〜20日にかけて、攻撃者は内部の自動化アカウントtokenと複数のSlack bot tokenで社内GitHub APIとSlack workspaceから追加のsecretを探りました。ここで反応したのがCanary token（不正な照会や利用を検知するために仕込んでおく囮の認証情報）であり、GitHubは対象資格情報を失効し、該当Slack appを外しました。
- **複製物に含まれていた機微情報**: 複製された社内リポジトリの1つには、GHESの更新パッケージ署名に使う秘密鍵が含まれていました（クラウド版のGitHub Enterprise Cloud向けには、この鍵のローテーション作業は不要と5月の報告に明記されています）。また、顧客がサポート対応などで提供した運用・管理情報も限られた量含まれており、一部に氏名と業務連絡先がありました。

### 実行ログ削除後に残る監査イベントと権限の仕様

GitHubは、攻撃者がworkflow runを削除して実行ログを消したあとでも、監査ログに各workflow runへ渡されたsecretの記録が残っていたため、どのsecretが露出したかを特定できたと説明しています。関連するGitHubの製品仕様は次のとおりです。

| 要素 | 仕様と参照条件 |
|---|---|
| `workflows.prepared_workflow_job` | Actionsのjob開始時に記録される監査イベント。そのjobへ渡されたsecret名のリストを `secrets_passed` フィールドに保持する。**Webの監査画面には表示されず**、REST API、監査ログのストリーミング、JSONまたはCSVの書き出しでのみ取得できる |
| `workflows.delete_workflow_run` | workflow runが削除された事実を別イベントとして記録する監査イベント |
| workflow runの削除権限 | リポジトリへの `write` 権限で削除できる。privateリポジトリではOAuth token・classic PAT（従来の個人アクセストークン）に `repo` scope（privateリポジトリへの読み書き全般を許す権限）、fine-grained token（リポジトリ単位で権限を絞れるトークン）ではActionsのrepository permissionで `write` が必要 |
| 監査ログの閲覧権限と保持期間 | 組織の監査ログをWebで見られるのはowner。GitHub Enterprise Cloudの監査ログ保持期間は180日、Git events（clone等のGit操作イベント）は7日。外部へストリーミングした場合の保持期間は受け側ポリシーに従い、ストリーム有効化以降のイベントのみ転送される |

### GitHubが進めている対策

GitHubは事案を受け、次の変更を進めていると公表しています。

- 従業員端末におけるVS Code拡張機能のallowlist化と自動更新の制御
- 新しい場所からの一括cloneなど異常な挙動を示すtokenの自動失効
- workflow runを削除しても消えないフォレンジック記録の導入
- 第三者Actionsのfull commit SHA固定（workflow内で外部から呼び出す処理部品をバージョンタグではなく完全なコミットハッシュで指定して差し替えを防ぐ設定。約1,950の社内リポジトリに対し、2026年6月10日からポリシー適用）
- GitHub所有Slack appへの信頼ネットワーク制限
- 社内リポジトリに配置する情報の分類

## 注意点

公式報告や脆弱性データベースの記述には、隣の強い表現へ読み替えてしまいやすい箇所がいくつかあります。事実の境界と未確認事項を整理します。

### 「顧客データへのアクセスなし」と社内リポジトリ内の顧客情報は別

2026年12月10日の報告には「顧客のenterprise、organization、repositoryにホストされたデータへのアクセスは見つかっていない」とあります。一方で同じ報告の中で、複製されたGitHub自身の社内リポジトリには、顧客が提供した運用・管理情報（一部に氏名と業務連絡先を含む）が限られた量含まれていたことも明記されています。5月20日の報告でも、社内リポジトリにサポートの抜粋などが入ることがあり影響が見つかれば通知すると予告しており、12月10日に該当するEnterprise顧客への直接通知が行われました。

通知した組織数や個人情報の件数は公表されていません。また、第三者レビューの対象は「複製されたデータの中身」であり、攻撃者の手元に残った複製やGitHub外部での再配布状況までは確認したとも確認していないとも書かれていません。

### 約4,300件の概数とタイムラインの細部

複製件数の「約4,300」（5月時点は「約3,800」）はいずれも概数（approximately）です。同じ報告内で確定件数として示されているのはarchive downloadの3,566件とworkflow実行先の11リポジトリであり、残りは「最初のtokenによる数件のclone」と「bot資格情報による追加clone」のままで、リポジトリ名の一覧は公開されていません。GitHubは追加の影響は見込んでいないとしつつも、状況が変われば通知して報告を更新すると留保を残しています。

タイムラインの読み方にも注意が必要です。

- **「約85分」の内訳**: 15:21 UTCのtoken流出から16:45 UTCの検知までをGitHubは "about 85 minutes" と表現していますが、時刻差としては84分です。また年表上の一括downloadは16:48–17:47 UTCで検知の3分後に始まっていますが、報告本文では「workflow runの削除と一括downloadの組み合わせを一括download開始とほぼ同時に検知した」と説明しており、この3分差の理由は公表されていません。
- **初動検知とCanary検知の区別**: 15:21〜16:45 UTCの間にsecret抽出workflowはすでに走っています。Canary tokenが検知したのは5月19〜20日の後続照会であり、初動の検知ではありません。
- **失効後の継続**: OAuth tokenの失効は19:58 UTCですが、bot資格情報を使った追加workflowは19:57–22:55 UTCまで続いています。封じ込め確認は5月23日、顧客通知は12月10日です。

### `secrets_passed` の限界と監査ログの扱い

`workflows.prepared_workflow_job` の `secrets_passed` に記録されるのは「jobに渡されたsecret名のリスト」であり、secretの値そのものではありません。Actionsのsecret一覧APIも暗号化された値は返しません。GitHubが特定したのは「どのsecretが露出したか」であり、露出対象には影響を受けたworkflowに渡ったsecretに加えて、複製リポジトリ内に存在したsecretも含まれます。

値が出力された実行ログ自体はworkflow runの削除で消えます。GitHubは削除してもフォレンジック記録が残る仕組みへ改めるとしていますが、現行仕様ではrun削除で実行ログが消える前提が残ります。また、公開ドキュメントの範囲ではリポジトリの `write` や `repo` scopeで監査ログのイベント行を消すAPIは確認できませんが、「誰にも消せない」と保証する明文もありません。さらにWeb UIだけでは `secrets_passed` が見えないこと、Git eventsは7日で消えること、そしてarchive downloadがGit eventsと別イベントのどちらで記録されるか公式報告にイベント名の記載がないことにも留意が必要です。

### 脆弱性情報・計測値・報道上の解釈の食い違い

一次資料の間にも、そのまま同一視してはいけない差分があります。

- **CVE-2026-48027の日付とCVSSスコア**: 米国脆弱性データベース（[NVD](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-48027)）の説明文は公開日を「19 May 2026」としていますが、GHSA・Nx・GitHubの事案日は「18 May 2026」で時刻（12:30 / 12:48 UTC）は一致しており、日付だけが1日ずれています。脆弱性の深刻度スコア（CVSS）はGitHub側の評価（v4.0）が `9.3`、NVD側の評価（v3.1）が `9.8` で、どちらも `UI:N`（操作不要）・`PR:N`（権限不要）ですが、実際の事案の前提は「すでに導入されている拡張機能の自動更新と起動時実行」であり、CVSSの指標をそのまま侵入条件の説明に使わないほうが正確です。
- **CISA KEVのランサムウェア表記**: 米国CISAの悪用済み脆弱性カタログ（[CISA KEV](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json)、2026-05-27追加、対応期限2026-06-10）では2026.12.11版でランサムウェア悪用フラグ（`knownRansomwareCampaignUse`）が `Known` になっていますが、GitHubの12月報告はランサムウェアに言及していません。KEVのフラグをGitHub事案の手口と同一視すべきではありません。
- **install数とactivation数、および追加端末**: Marketplace上のinstall数「28」と、Nx自社計測のactivation数（エディタ上で拡張機能が起動・有効化された件数）「約6,000」は別の指標です。Nxはactivationはinstallではなく、Marketplaceのinstall数が自動更新を含むかどうかも未確認（"we are unsure"）と明記しています。またGHSAの2026-05-22更新ではVS Code互換エディタのCursorからのactivation 1件が追記されています。GitHub従業員端末について公表されている時刻は送信時刻の約15:21 UTCのみで、更新時刻は非公表です。なお影響端末はtokenが抜かれた1台だけではなく、GitHubは社内の管理端末群を検索して見つかった追加の1台にも対処したと書いています（持ち出しへの使用有無や対処内容は非公表）。
- **カナダCyber Centreの勧告との差分**: カナダのサイバーセキュリティ機関による勧告（[AL26-013](https://www.cyber.gc.ca/en/alerts-advisories/al26-013-security-incident-impacting-github-internal-repositories)、2026-05-29）は複製件数を5月時点の約3,800とし、既知の安全なバージョンを `18.94.0` または `18.96.0` 以降としています。18.95.0以外が悪意ある版ではないことと、ベンダー（GHSA）が更新先の床として `18.100.0` を示すことは両立しますが、参照する基準が2つある点に注意が必要です。
- **コードスキャン結果とGHES鍵の切り分け**: GitHubはコードスキャンの結果、未認証の攻撃者に本番サービスへの直接侵入経路を与えるものは無かったと判断していますが、これは第三者レビューやGHES署名秘密鍵の流出とは別の話です。「顧客ホストデータへのアクセス未確認」を理由にGHESの公開鍵ローテーションを省くと、将来の更新パッケージ検証が `Error: The file provided is not a valid GitHub Enterprise Server package.` で失敗します。
- **攻撃者名とAIエージェント原因説**: 公式の5月・12月報告のいずれも攻撃者グループ名を記載しておらず（5月19日01:25 UTCに攻撃者が公に責任を主張したとあるのみ）、原因をAIエージェントとも書いていません。公式が挙げた学びは「開発者ツールやエディタ拡張は開発者と同じ権限で動くこと」と「Slack appのtokenローテーション手順」です。

### まだ公表・特定されていない事項

2026年12月14日時点で、一次資料から確認できない未解決の点は次のとおりです。

- 通知を受けたEnterprise顧客の件数と、含まれていた個人情報の件数
- 3,566件以外の複製リポジトリ一覧、および「約4,300」が今後さらに変動する可能性
- 従業員端末が `18.95.0` を受け取った正確な時刻
- マルウェアがOAuth tokenを読み取った具体的な経路（Nxはファイル、`gh auth token` コマンド、プロセスメモリのいずれか特定していない）
- 社内の管理端末群の検索で見つかった追加の1台からtokenが送信されたか
- archive downloadを記録する監査イベント名と、その保持期間が7日か180日か
- 公開ドキュメント上で確認した範囲以外の製品面に、監査ログ行を削除できる手段が残っていないか

## 開発端末の資格情報からCIと監査ログまでをどう守るか

この事案が示す構造は明確です。開発端末上でユーザー権限で動くプロセス（エディタ拡張や開発ツール、ローカルで動かすエージェントなど）は、同じユーザーのGitHub CLI tokenに届きうる位置にあります。そのtokenがリポジトリへworkflowをpushできるなら、侵害の影響範囲は端末にとどまらず、jobに渡るrepository secret・organization secret、さらにtokenがarchiveやcloneできるリポジトリ全体へ広がります。

自組織で棚卸しと見直しを進めるなら、次の5つの順に確認します。

### 1. 端末上でユーザープロセスが読める資格情報と拡張機能を棚卸しする

まず、開発端末でユーザー権限のプロセスから参照できる資格情報を列挙します。GitHub CLIのtoken、npm、クラウドCLI、SSH鍵、起動中のパスワードマネージャセッションが代表例です。

GitHub CLIの公式マニュアル（[`gh auth login`](https://cli.github.com/manual/gh_auth_login)）では、tokenの標準保存先はOSの資格情報ストアであり、ストアが使えない場合のみ平文ファイルへフォールバックするとされています。一方、Nxの事後報告書では、侵害された端末の `~/.config/gh/hosts.yml` にtokenが残っていたこと、また起動時だけ資格情報を渡すラッパー運用がNx社内にあったものの侵害端末では強制されていなかったことが記されています。エディタ拡張の自動更新と未許可の発行元を入り口として管理し、万一 `18.95.0` を導入した端末があれば、GHSAの手順に従い `18.100.0` 以降へ更新したうえで、残存プロセス・永続化設定の除去と、その端末から到達できた全資格情報のローテーションを行います。

### 2. tokenの権限とActions secretの到達範囲を分離する

次に、開発者tokenがどのリポジトリへworkflowを追加・変更でき、そのjobにどのorganization secretやrepository secretが渡るかを切り分けます。

GitHubのOAuth権限では、Actionsのworkflowファイルを追加・更新する権限（`workflow` scope）がリポジトリへの `write` 権限とは別に定義されています。ただし公式ドキュメントには、同じ内容のworkflowファイルが別ブランチにすでに存在する場合、`workflow` scopeがなくてもcommitできる例外も記されています。また、workflow runの削除に必要なのはリポジトリへの `write` 権限であり、workflowファイルの変更権限とは別物です。GitHub自身が従業員端末と社内リポジトリへ導入している「拡張のallowlist化」「新しい場所からの一括clone時のtoken自動失効」「第三者Actionsのcommit SHA固定」は、この層を締める具体的な実装例になります。

### 3. 実行ログと切り離して監査ログを外部へ保全する

実行ログはリポジトリへの `write` 権限があれば消せるため、インシデント調査の証跡を実行ログやWebの監査画面だけに依存させません。

- 監査ログの外部ストリーミングを有効にし、`workflows.prepared_workflow_job`（`secrets_passed`）と `workflows.delete_workflow_run` が取得対象に含まれることを確認する
- ストリーミング先は、リポジトリの `write` 権限を持つtokenでは改ざん・削除できない独立した保存先にする
- `secrets_passed` は名前のリストであり値の控えではないため、影響を受けたworkflowに渡ったsecretは悪用の有無を待たずにローテーションする（GitHub自身の対応方針と同じ扱い）
- Git eventsの保持期間は7日間のため、cloneなどの痕跡を長期で追う必要があるなら事前に外部ストリーミングを設定しておく

### 4. 社内リポジトリの保管情報とGHES署名鍵を確認する

「顧客ホスト環境へのアクセス未確認」という文言だけを見て、社内リポジトリに機微な顧客情報や鍵類が無いと早合点しない設計が要ります。サポートメモ、運用情報、署名秘密鍵、bot tokenなど、社内リポジトリへ置かれがちな資産の分類を見直します。

なおGHESを運用している組織は、[2026年5月26日のGitHub公式手順](https://blog.github.com/security/investigating-unauthorized-access-to-githubs-internal-repositories/)に沿った公開鍵ローテーションが完了しているかを確認してください。公式が提示しているローテーションスクリプトのSHA256ハッシュは次の値です。

```text
3009bf5cdef034e153008cc375a05ac0bdbb1a2a325b22adb300c028e3766b43
```

### 5. Slack appのtokenは完全uninstallと再インストールで回す

侵害対応でSlack appのOAuth tokenをローテーションする際、アプリをdeactivateするだけ、あるいは設定画面からreinstallするだけではtokenは変わりません。GitHubの報告にあるとおり、workspaceから完全にuninstallしたうえで入れ直す手順を運用ランブックへ明記しておく必要があります。

## 自組織で今すぐ確認すべき3つのポイントと判断の見直し条件

最初の一歩として確認すべき項目は、次の3点に絞れます。

1. **監査ログの外部ストリーミング**: 自組織のGitHub監査ログが、リポジトリの `write` 権限から独立した保存先へストリーミングされているか
2. **`prepared_workflow_job` の取得可否**: ストリーミングやエクスポートの設定に `workflows.prepared_workflow_job`（`secrets_passed`）が含まれているか
3. **開発者tokenからCI secretへの到達性**: 開発者のGitHub CLI tokenが持つscopeで、重要なorganization secret・repository secretが渡るリポジトリへworkflowをpushできる状態になっていないか

また、今後以下のいずれかが公式に発表された場合は、前提が変わるため本記事の判断と影響評価を見直す必要があります。

- GitHubが報告を更新し、顧客のEnterprise側ホストデータへのアクセスがあったと発表したとき
- 約4,300リポジトリの内訳が公開され、社内privateリポジトリ以外の対象が含まれていたとき
- `secrets_passed` が露出secretの識別に使えないと公式が訂正したとき

## まとめ

2026年5月のGitHub社内リポジトリ複製事案は、サードパーティ製VS Code拡張機能の自動更新を起点に、開発者端末のGitHub CLI OAuth tokenが流出し、社内11リポジトリでのActions secret抽出と約4,300の社内privateリポジトリ複製へつながった事例です。

実務で押さえるべき要点は次の3つです。

- **境界の認識**: 端末上でユーザー権限で動く拡張やツールはCLI tokenに届きうるため、tokenの権限設計とActions secretの到達範囲を切り離して管理する
- **監査ログの分離と保全**: 実行ログは `write` 権限で消せる前提に立ち、Web UIに出ない `workflows.prepared_workflow_job`（`secrets_passed`）や保持7日のGit eventsを含めて外部へストリーミングする
- **公式発表の正確な読み分け**: 顧客ホストデータ未侵害と社内リポジトリ内情報の切り分け、GHES署名鍵のローテーション要否、Slack appの完全uninstallによるtoken更新など、細部の仕様を踏まえて対応する

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Update on the May 2026 GitHub security incident — GitHub Blog (2026-12-10)](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)
- [Investigation update: GitHub Enterprise Server signing key rotation — GitHub Blog (2026-05-20, updated 2026-05-26)](https://blog.github.com/security/investigating-unauthorized-access-to-githubs-internal-repositories/)
- [Postmortem: Nx Console v18.95.0 supply-chain compromise — Nx Blog (2026-05-21)](https://nx.dev/blog/nx-console-v18-95-0-postmortem)
- [GHSA-c9j4-9m59-847w — GitHub Security Advisories](https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w)
- [nrwl/nx-console#3139 — GitHub Issues](https://github.com/nrwl/nx-console/issues/3139)
- [NVD CVE-2026-48027 JSON — National Vulnerability Database](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-48027)
- [CISA Known Exploited Vulnerabilities catalog (JSON)](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json)
- [Audit log events for your organization — GitHub Docs](https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/audit-log-events-for-your-organization)
- [Deleting a workflow run — GitHub Docs](https://docs.github.com/en/actions/managing-workflow-runs/deleting-a-workflow-run)
- [REST API: Delete a workflow run — GitHub Docs](https://docs.github.com/en/rest/actions/workflow-runs#delete-a-workflow-run)
- [Scopes for OAuth apps — GitHub Docs](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps)
- [gh auth login — GitHub CLI Manual](https://cli.github.com/manual/gh_auth_login)
- [Audit log for an enterprise — GitHub Docs](https://docs.github.com/en/enterprise-cloud@latest/admin/concepts/security-and-compliance/audit-log-for-an-enterprise)
- [AL26-013: Security incident impacting GitHub internal repositories — Canadian Centre for Cyber Security (2026-05-29)](https://www.cyber.gc.ca/en/alerts-advisories/al26-013-security-incident-impacting-github-internal-repositories)
