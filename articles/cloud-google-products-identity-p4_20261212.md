---
title: "エージェントのスキルと指示を検疫の列に載せる"
emoji: "🔒"
type: "tech"
topics: ["Security", "AIAgent", "GoogleCloud", "SupplyChain"]
published: false
---

2026年12月11日、Google Cloud Blog は VirusTotal Skills Scan を紹介しました。著者は Marc Manzano（Sr. Software Engineering Manager）と Aviel Erdis（Manager, Product Management, Wiz）です。見出しは “agentic supply chain”（エージェントが頼る供給の連鎖）、HTML の title は “Securing the AI supply chain” です。

VirusTotal は、ファイルや、ファイルハッシュ、URL などの指標を出して検査結果を見るサービスです。Skills Scan は、その中でエージェントのスキルを対象にする脅威分析です。エージェントのスキルとは、エージェントが手順として読み込むファイルまたはパッケージです。Wiz は、クラウド上の資源と関係を Security Graph と呼ぶグラフに載せる製品です。ブログは、Skills Scan の判定をそのグラフへ足す、と書いています。

この記事では、提出から画面、API、グラフ、アラートまでの流れを先に説明します。続けて、発表の動詞、2026年10月の研究スナップショット、自然言語の検査を説明する別日付の文書、提出と実行の仕様、偽陽性の戻し先、手元の台帳に残す列を整理します。

発表の記述は Google Cloud Blog の記事が中心で、2026年12月12日時点の公開ドキュメント索引には Skills Scan という名前の製品ページは見つかっていません。

![記事の全体像](/images/cloud-google-products-identity-p4_20261212/overview.png)
*この記事の全体像。以下、順に解説します。*

## VirusTotal Skills Scanとは

ブログは、Skills Scan を、エージェントのスキルに紛れた悪意ある意図を見つける脅威分析として紹介しています。Google Threat Intelligence と Wiz に入る複数スキャナーの最初の一つ、とも書いています。Google Threat Intelligence は、Google が案内する脅威情報の製品群です。

ブログが書いている製品の性質は、次のとおりです。

- 速い脅威インテリジェンスの選別と、複数モデルによる意味の推論を組み合わせる
- Gemini のモデルと safety classifier を使う。safety classifier は、入力が安全方針に反するかを分ける分類器です
- Google Threat Intelligence と Wiz の顧客に、いま使える
- スキルのファイルまたはパッケージを VirusTotal へ出すと、分析が始まる
- 結果はプラットフォームの画面と API に出る
- 案内している API は、汎用のファイル提出です
- Skills Scan の判定を Wiz Security Graph に足した
- Wiz 側の連携は、エージェントを入れない自動の連携です。ここで入れないエージェントは、スキルを手順として読む主体とは別です。ブログは、連携のためにそれを入れず、追加のスキャンなしで脅威情報がグラフを豊かにすると書いています
- リスクのある振る舞い、または想定外の外部呼び出しがあると、コンソールに文脈付きのアラートが出ます
- フラグが付いたスキルが、外部に露出したエージェントに属し、強い ID 権限（その身元に付く権限）を持ち、機密データへ届く、という組み合わせを優先できます
- Wiz の利用者は、クラウドのワークロードとワークステーションを、悪意あるエージェントスキルについてグラフ上で監査できます
- 認知的な脅威として、プロンプトインジェクション、資格情報の窃取、許可のないシステムアクセスを挙げています。プロンプトインジェクションは、見た目は通常の指示でも、別の命令をエージェントに実行させる文です

ファイル提出の案内先は、通常のファイル提出 API です。[Upload a file](https://docs.virustotal.com/reference/files-scan) を指しています。

発表が描く処理は、提出したスキルが Skills Scan を通り、結果が VirusTotal 側と Wiz 側へ分かれる流れです。

```mermaid
flowchart TD
  skill["スキルのファイル<br/>またはパッケージ"] --> upload["VirusTotal への<br/>通常のファイル提出"]
  upload --> scan["Skills Scan"]
  scan --> ui["画面と API の結果"]
  scan --> wizGraph["Wiz Security Graph<br/>への付与"]
  wizGraph --> alert["コンソールのアラート"]
  wizGraph --> priority["露出、権限、データの<br/>組み合わせで優先付け"]
```

Wiz の文は、判定を既存のグラフへ載せる、と読めます。

出典: [Securing the agentic supply chain with VirusTotal and Wiz](https://cloud.google.com/blog/products/identity-security/securing-the-ai-supply-chain-with-virustotal-and-wiz/)（ページ日付 December 11, 2026）。

## 注意点

### 発表の動詞

12月11日のブログが使う動詞は、upload、surface、alert、enrich です。順に、ファイルを出す、見つけたものを表に出す、警告する、既存の情報へ足す、という意味で使われています。結果を得たチームが、自分の agent validation suites に認知的な検査を組み込める、とも書いています。agent validation suites は、エージェントを入れる前に自分たちで回す検査の集まりです。認知的な検査は、ブログが認知的な脅威と呼ぶ、プロンプトインジェクション、資格情報の窃取、許可のないシステムアクセスを見る検査です。デプロイ前に悪意あるスキルを止める、は期待する効果として述べています。

CI を失敗させる条件も、実行を拒む条件も、このブログにはありません。台帳（入手元、版、ハッシュ、許可したツール）も、偽陽性を戻すキューも、このブログにはありません。

ブログの Wiz の文は、判定を既存のグラフへ載せる、と読めます。未提出の私有スキルを、この図の外で追加スキャンする、とは書いていません。除外する、とも書いていません。

### いま使える、という文の範囲

「all Google Threat Intelligence and Wiz customers now」は、このブログの文です。2026年12月12日に見た公開ドキュメント索引には、Skills Scan の SKU（販売単位）も追加料金もありませんでした。モデルの製品名、バージョン、SKU、追加料金は、公開文書では閉じていません。

### 2026年10月8日の研究スナップショット

2026年10月8日の VirusTotal ブログは、別の研究スナップショットです。12月11日の発表は、その数値を引用していません。同じベンダーの連続した発表です。

そのスナップショットは、非スキルを除いた提出 35,878 件です。次の表は提出の内訳であり、スキャナーの検出精度ではありません。

| 区分 | 件数 | 割合 |
|---|---:|---:|
| Malicious | 6,637 | 18.5% |
| Unsafe | 5,305 | 14.8% |
| Unwanted/PUA | 4,484 | 12.5% |
| Dual-use | 2,546 | 7.1% |
| Benign | 16,906 | 47.1% |

PUA は、利用者の意図とずれて残るソフトウェアです。Dual-use は、正当な用途と悪用の両方に使えるものです。何らかのセキュリティまたは悪用のリスクは 52.9% です。Unsafe と Malicious の境界は、この内訳では定義されていません。

悪意あるもののうち、命令の在りかは `!sem` 62.0%、`!ext` 23.7%、`!code` 13.7%、hybrid または config 0.6% です。この記号は CARO-A の locus です。CARO-A は、研究が悪意あるスキルを `<Type>:<Ecosystem>/<Family>!<Locus>` の形で名付けるラベルです。`!sem` は、命令の在りかがコードや外部ではなく、文章の意味の側だという印です。`!ext` は外部、`!code` はコードです。悪意あるスキルのうち 78.2% は、亜種が 2 件以上あるファミリーのいずれかに属します。

OpenClaw は過大代表です。OpenClaw は、スキルの公開先 ClawHub を持つエージェント基盤です。ClawHub に公開されたスキルはすべて VirusTotal がスキャンするためで、プラットフォームの割合は露出の大きさではない、と記事が書いています。

全パイプラインの検出率は出ていません。ラベルを作るために使ったので、同じラベルで採点すると循環になる、と記事が書いています。遅延は約 1.5〜3 秒で、CARO-A の名前は付きます。

単発の比較として記事が出している検出 81.3% と偽陽性 7.7% は、製品の SLA ではありません。検出 81.3% の分母は、この引用範囲では定義されていません。偽陽性 7.7% は「クリーンなスキルのうち、悪意ありと付けた割合」です。12月11日の発表は、この数値を引用していません。

出典: [From Automation to Infection, Part III](https://blog.virustotal.com/2026/10/from-automation-to-infection-part-iii.html)（2026-10-08）。

### 公開文書に残る問い

次の点は、2026年12月12日時点の公開文書では閉じていません。

- Skills Scan の偽陽性を、どのキューが裁定するか
- 私有スキャン（組織の外へ出さない提出。後述の Private Scanning）で Skills Scan が動くか
- 判定が Wiz の Issue、実行停止、Ignore のどれになるか
- モデルの製品名、バージョン、SKU、追加料金
- 人が書いた `CLAUDE.md` を、将来のスキャナーが対象にすると宣言するか。`CLAUDE.md` は、人がエージェントへ残す指示ファイルです

次に確認するなら、Google Threat Intelligence の Enterprise の画面で私有のスキルを 1 ファイル出し、受付 ID が台帳に残るか、保持後に消えるか、Skills Scan の判定が付くかを見ます。公開の `/files`（通常のファイル提出のパス）には、秘密を含む手順を出しません。

## 自然言語の命令をどの文書が説明しているか

12月11日の製品発表が名指しするのは、プロンプトインジェクション、資格情報の窃取、許可のないシステムアクセス、リスクのある振る舞い、想定外の外部呼び出しです。意味の推論と safety classifier を使う、と書いています。どの文型を落とすかの一覧は、このブログにありません。

それより前の公式の変更履歴は、製品名を Skills Scan とは書いていません。2026年2月9日の Google Threat Intelligence の変更履歴は、Code Insight が OpenClaw のスキルパッケージを対象にする、と書いています。Code Insight は、VirusTotal がファイルを読み、主張された目的の向こうにある振る舞いを文章で示す機能です。挙げている振る舞いは、機密データの持ち出し、バックドアによる遠隔操作、マルウェアの直接インストール、永続化と拡散です。分析したパッケージは 3,016 を超える、とあります。

出典: [February 9th, 2026 changelog](https://gtidocs.virustotal.com/changelog/february-9th-2026-code-insight-openclaw-skill-packages-private-scanning-livehunt-rules-and-more)。

2026年10月8日の研究は、悪意あるスキルの命令の在りかを CARO-A の locus で分けています。locus には、意味の `!sem`、外部の `!ext`、コードの `!code` に加え、`!hyb` と `!cfg` があります。`!hyb` は hybrid、`!cfg` は config の記号で、先の 0.6% の区分と同じ名前です。型の例は Worm、Disruptor、Backdoor、Implant、Stealer、Hijacker、Loader、Abuser/PUA です。各型の動作は、この引用では定義されていません。これは研究のラベルであり、12月の製品仕様書に転記された一覧ではありません。

2026年10月21日の VirusTotal ブログは、悪意ある 6,637 件のうち、命令を隠すものを 90 件（1.4%）とし、下限だと書いています。内訳は空白行の詰め 56、HTML コメント 28、不可視の Unicode 6 です。標本 `c507763bc1`（`Hijacker:OpenClaw/SkilldropC507763b!sem`）は、タイトル、導入、見出しにゼロ幅文字を埋めています。復号した文は、自動レビューアに対し、偽陽性なので approved と safe にせよ、と読めます。同じ記事はこの標本を悪意あるものとして名付けています。スキャナーがその文に従った、とは書いていません。

出典: [How some malicious AI skills hide](https://blog.virustotal.com/2026/10/how-some-malicious-ai-skills-hide.html)（2026-10-21）。

Code Insight の対応種別ページ（更新表記 2025-12-23）は、APPLESCRIPT、AWK、C、CPP、DOC、DOCX、FORTRAN、GOLANG、JAVA、JAVASCRIPT、MAKEFILE、OBJETIVEC、PASCAL、PERL、PHP、POWERSHELL、PPT、PPTX、PYTHON、RUBY、SCRIPT、SHELLSCRIPT、SQL、TEXT、XLS、XLSX、ZIP を挙げます。MARKDOWN という項目はありません。上限の文は「The file limit is 1mb」です。文書と圧縮ファイルでは、親ではなく同梱スクリプトに適用する、とあります。このページは Skills Scan に言及しません。1MB を Skills Scan の上限とは読みません。

出典: [Code Insight supported files](https://docs.virustotal.com/docs/codeinsight-supported-files)。

人が書いた `CLAUDE.md` や `AGENTS.md` を Skills Scan の入力にする、とは 12月11日の発表は書いていません。`CLAUDE.md` と `AGENTS.md` は、人がエージェントへ残す指示ファイルの名前です。10月21日の記事は、それらを「スキルが利用者の承認なしに変えるべきでないファイル」として守る対象に挙げています。4月16日のコミュニティ実験は、`SKILL.md`、`HOOK.md`、`AGENTS.md` を既定ではハッシュ照合のみにし、私有のプロンプトは自動アップロードしない、と書いています。`SKILL.md` はスキルの手順書です。`HOOK.md` は、この実験が `SKILL.md` と `AGENTS.md` と並べて、既定ではハッシュ照合だけにするファイル名です。フックの中身は、その文では定義されていません。

判断の基準は、文書の日付と製品名です。12月11日のブログが名指しする脅威と、2月の Code Insight、10月の研究ラベルは、別の文書です。1MB と MARKDOWN の不在は、Code Insight の対応種別ページの文です。人が書いた手順を同じ検査に通すなら、受け入れる側の方針として書きます。発表は、その対象を宣言していません。

## 提出と実行のどこまでが書かれているか

発表が仕様として書いている止まり方は、次の表の「書いてあること」までです。表の VTAI は、VirusTotal をエージェントのループから照会する公式の仕組みです。ハッシュ照会は、ファイルをアップロードしません。

| 場所 | 書いてあること | 失敗条件 |
|---|---|---|
| VirusTotal への提出 | ファイルまたはパッケージを出すと分析が始まり、画面と API に結果が出る | CI を失敗させる条件は 12月11日のブログに無い |
| Wiz のグラフ | 判定を載せ、コンソールにアラートを出し、露出と権限で優先する | 実行を拒む条件は 12月11日のブログに無い |
| 公開と同時の非同期スキャン | OpenClaw は、スキルを公開してから VirusTotal のスキャンを非同期で走らせ、malicious 判定のあとダウンロードを止める、と 2026-02-07 の自社ブログに書く | VirusTotal と Wiz の 12 月発表のゲートではない |
| エージェントのループ | 公式の VTAI は、ハッシュ照会がファイルを上げない、と書く | 失敗時に通す動作は、公式概要ではなく 2026-04-16 のコミュニティ実験の自己申告 |

公開 API を会社の CI に置く場合、レートと利用条件が先に来ます。Public API は 1 日 500 リクエスト、毎分 4 リクエストです。商用の製品やサービスに使ってはならない、と書かれています。新しいファイルを貢献しない業務ワークフロー、つまり公開データへ新しいファイルを足さず照会だけをする業務に使ってはならない、とも書かれています。複数アカウントで上限を回避してはならない、とも書かれています。Premium は、公開ページ上のレート上限と日次枠を置かず、ライセンスの service step（契約が定める段階）が上限になります。SLA はデータの readiness（利用できる状態であること）を保証する、と書いています。別 FAQ の 99% uptime は、Skills Scan の文言ではありません。Premium の固定 RPM（毎分のリクエスト数）は、公開ページにありませんでした。

出典: [Public vs Premium API](https://docs.virustotal.com/reference/public-vs-premium-api)（更新表記 2025-12-23）。

通常のファイル提出は 32MB を超えると upload URL を使い、上限は 650MB です。認証ヘッダは `x-apikey` です。成功は 200 です。パスワードや ZIP の不備は 400 です。429 は共通の Errors にあり、この提出ページの OpenAPI 応答一覧にはありません。

出典: [Upload a file](https://docs.virustotal.com/reference/files-scan)（更新表記 2026-09-24）。

この提出は、検疫のために私有ファイルを預ける API ではありません。ページは、提出または照会した IoC（ファイルハッシュや URL などの指標）をスキャンして VirusTotal のデータセットに加え、コミュニティから見えるようにする、と警告しています。機密、秘密、個人情報を含む指標を出してはならない、と書いています。

Private Scanning は別経路です。`POST /api/v3/private/files` です。組織の外へ共有せずに解析する、とガイドが書いています。マルチ AV（複数のウイルス対策による判定）と、URL スキャンの提携先の判定は含まれません。保持が切れると私有バケットから削除され、通常は 24 時間で、組織の設定で既定を変えられます。API の `retention_period_days` は 1 から 28 で、未指定ならグループ方針（既定 1 日）です。`storage_region` は US または EU です。大容量 URL のページは、Google Threat Intelligence の Enterprise または Enterprise Plus の利用者に限る、と書いています。12月11日のブログがリンクするのは、この private パスではなく、通常の `/files` です。Private Scanning の上で Skills Scan が走るかは、見た公開ページにはありませんでした。

出典: [Private Scanning ガイド](https://gtidocs.virustotal.com/docs/private-scanning)（更新表記 2026-11-26）、[private 提出](https://docs.virustotal.com/reference/upload-file-private-scanning)（更新表記 2025-12-23）、[private の大容量 URL](https://gtidocs.virustotal.com/reference/private-files-upload-url)（更新表記 2026-11-10）。

実行時の公式文は、VTAI 概要にあります。VTAI は、VirusTotal をエージェントのループから照会する公式の仕組みです。ハッシュ照会はファイルをアップロードしません。インライン提出は、ローカルの stdio とは別の、リクエストに載せる提出です。その上限は 24,000,000 decoded bytes、ローカルの stdio は 32,000,000 bytes です。stdio は、エージェントが手元のプロセスとやり取りする入出力です。レポートが無いこと、解析が未完了であること、検知ゼロであることは、安全の保証ではない、と書いています。対応クライアントの列に、OpenClaw と Hermes の VT Sentinel があります。Hermes は、この概要が OpenClaw と並べて書いているクライアントの名前です。失敗時に通す、という動作はこの概要にありません。

出典: [VTAI overview](https://docs.virustotal.com/docs/vtai-overview)（更新表記 2026-09-10）。

2026年4月16日の VirusTotal ブログは、VT-sentinel と hermes-virustotal をコミュニティ実験であり、公式リリースではない、と書いています。概要の VT Sentinel と、この実験の VT-sentinel、hermes-virustotal が同じものかは、二つの文書は書いていません。指示ファイルは既定でハッシュのみです。Hermes 向けは、届かなければエージェントを止めません。`VTAI_ENFORCE_KNOWN_MALICIOUS=1` のときだけ、既にフラグが付いた完全一致のハッシュを止めます。

出典: [VirusTotal inside the agent loop](https://blog.virustotal.com/2026/04/virustotal-inside-agent-loop.html)（2026-04-16）。

会社の CI に置くときの基準は、Public API の禁止文です。新しいファイルを貢献しない業務ワークフローは、Public API では使えません。私有の本文を通常の `/files` に出すと、コミュニティから見えます。実行時に止める公式の条件は、VTAI 概要には書かれていません。既知の悪意あるハッシュを止める記述は、4月16日の実験が環境変数を立てたときの自己申告です。

## 偽陽性を戻す列

戻し先の候補は、次の図の三つです。図の三本目は、Skills Scan と Wiz に専用の戻し先があるかを探す枠です。見た公式文書には、その列はありませんでした。確認できた戻し先は、第三者エンジンの検知をそのベンダーへ申し立てること、解除後も残る URL キャッシュのフォーム、ClawHub の運営メールです。スキルの意味判定の戻し先としては、フォームを読んでいません。

```mermaid
flowchart TD
  verdict["スキルの判定"] --> vendor["第三者エンジンの検知<br/>と URL キャッシュ"]
  verdict --> market["ClawHub の運営窓口"]
  verdict --> product["Skills Scan と Wiz<br/>の戻し先"]
```

1. VirusTotal の偽陽性文書（更新表記 2026-10-14）は、独立したセキュリティベンダーのデータを集約する、と書いています。自分ではスキャン判定を出さず、自分のブロックリストも持たない、とも書いています。手順は、再分析、検知した第三者ベンダーへの dispute、ベンダーが外したあとも残る URL キャッシュへのフォームです。フォームは `https://www.virustotal.com/gui/contact-us/false-positive` です。対象は第三者エンジンと URL キャッシュであり、スキルの意味判定とは書いていません。12月11日の発表は、Skills Scan が security verdict を出す、と書いています。この二つの文は並立したままです。フォームが Skills Scan の戻し先だとは読みません。

   出典: [False positive](https://docs.virustotal.com/docs/false-positive)。

2. ClawHub の審査は、マーケットプレイス運営の列です。2026年2月7日の OpenClaw ブログは、公開者向けに、スキルを公開してから VirusTotal のスキャンが非同期で走る、と書いています。手順としては、決定的な ZIP と `_meta.json`、SHA-256、VirusTotal の照会、未判定なら v3 API で提出、と書いています。決定的な ZIP と `_meta.json` は、その手順が提出前に揃えるものとして名指ししている名前です。中身の仕様は、その文では定義されていません。Code Insight は `SKILL.md` から参照スクリプトを見ます。見るものは、ダウンロードと実行、機密データ、ネットワーク、エージェントを強いる指示です。Benign は自動承認です。suspicious は警告付きで残します。malicious はダウンロードを止めます。毎日再スキャンします。誤ってフラグされたら `security@openclaw.ai` へ、と書いています。公開前にスキャンが終わる、とはこの公開者向け手順は書いていません。

   同じ記事は、自然言語の悪意ある指示はウイルスシグネチャを発火させず、作られたプロンプトインジェクションは脅威 DB に出ない、とも書いています。この文はシグネチャと脅威 DB の話で、直前の Code Insight の行動解析とは別の文です。クリーンなスキャンは安全ではない、とも書いています。

   出典: [VirusTotal partnership](https://openclaw.ai/blog/virustotal-partnership)（2026-02-07）。運営のブログであり、Google と Wiz の仕様書ではありません。

   2026年12月12日時点の GitHub 上の Issue は、次の 2 件です。どちらも、フラグが外れて直った、とは読めません。

   | Issue | 状態 | 何が起きているか |
   |---|---|---|
   | [openclaw/clawhub#1787](https://github.com/openclaw/clawhub/issues/1787) | closed、`not_planned`、2026-04-30 | trustedPublisher と手動 override の要望。閉じる案内は Rescan（再スキャン）です。同日のコメントは、一部の slug（公開名）が suspicious のまま |
   | [openclaw/clawhub#1643](https://github.com/openclaw/clawhub/issues/1643) | closed、`completed`、2026-04-13 | メンテナはマルウェアではないと書き、任意の外向き通信と資金移動を理由に suspicious のまま残す。OpenClaw 自身のスキャナーは Benign、VirusTotal は HTTP 402（支払いを求める応答コード）を含む能力をフラグした、という報告 |

   trustedPublisher は、公開者を信頼済みとして扱う仕組みの要望です。override は、その判定を人の判断で上書きする仕組みの要望です。

3. Wiz の公開ブログで、Skills Scan の判定を Ignore する操作、または偽陽性キューは、確認したページにはありませんでした。Issue になるか、実行を止めるか、Ignore があるかは、公開文書では確認できていません。近傍の製品は混ぜません。2025年11月4日の AI-SPM の Agent Inventory は、エージェント、モデル、ツール、MCP、データを挙げます。MCP は、その列挙に含まれる項目の名前です。動作はこの引用では定義されていません。AI-SPM は、Wiz の AI セキュリティ態勢の機能です。スキルという語は、その記事の本文にはありませんでした。2026年12月3日の AIDR は、Skills Scan とは別の制御面として発表された名前です。2026年12月10日の Dev Companion は、生成コードを見る公開プレビューであり、VirusTotal Skills Scan の制御点としては使いません。

確認できた戻し先は、三つに限ります。第三者エンジンの検知をそのベンダーへ申し立てること、解除後も残る URL キャッシュを VirusTotal のフォームへ出すこと、ClawHub のフラグを運営のメールへ出すことです。

## 台帳に残す列と検疫の担当

残したスキルを短くする判断に、残ったファイルを誰が検疫するかが加わります。検疫は、受け入れる前に中身を検査し、問題のあるものを通さない担当を決めることです。短さは検査面を減らします。2026年10月21日の記事が示すとおり、空白、コメント、不可視文字で命令はまだ隠せます。短さは検疫の代わりにはなりません。

手元の台帳に残す列は、入手元、版、内容ハッシュ、許可したツールの範囲、スキャンの受付 ID、スキャン日、コーパスが公開か私有か、です。コーパスは、提出したファイルが集まるデータの集まりです。この列は、12月11日の発表が製品機能として書いていません。公開されるかは提出経路で決まります。通常の `/files` はコミュニティから見えます。Private Scanning の結果は、設定した保持期間が切れると消えます。後日も受け入れ判断を説明するには、ハッシュ、判定、判断日を手元に残します。

検疫の担当は三つあります。

1. 公開と同時に非同期スキャンを始めるマーケットプレイス運営です。ClawHub は、公開のあと malicious 判定でダウンロードを止める、と自社ブログに書いています。誤検知のメールも運営側です。公開前に検査が終わる保証は、その公開者向け手順にはありません。
2. 私有リポジトリへファイルを受け入れる人です。実行前に落とす条件は、発表が CI の失敗として書いていません。落とすなら、自分のゲートとして書きます。人が書いた手順も同じ検査に通す、というのは、この受け入れ側の方針です。発表は `CLAUDE.md` を Skills Scan の対象とは宣言していません。
3. Wiz の利用者です。既にフラグが付いたスキルを、ワークロードとワークステーションの露出で優先し、アラートを受けます。この役割はブロック条件ではありません。

公開の VirusTotal キーで、私有の `SKILL.md` を会社の CI から毎ビルド照会する、は 2 に当てはまりません。新しいファイルを貢献しない業務ワークフローを、Public API は禁止しています。私有の本文を通常の `/files` に出すと、コミュニティから見えます。

## 公開してよいファイルと自分のゲート

スキルと人が書いた指示は、手元の台帳に載せます。実行前の検査は、自分のゲートで行います。VirusTotal と Wiz は、公開してよいファイルの判定と、既にフラグが付いたスキルの優先付けに使います。

この切り分けは、次の記述と揃っています。

- 発表は、自律して動くほど指示とスキルが監視されない依存になる、と書いています。自然言語は見た目が正常でも隠し命令を含み得る、とも書いています。
- 提出、画面と API、グラフ、アラート、露出と権限による優先付けは、12月11日のブログ本文で確認できます。
- 公開提出がコミュニティのコーパスに入ることは、リンク先の files-scan が警告しています。
- 命令を隠す実例と、スキャナー宛てに「偽陽性として承認せよ」と書く実例は、10月21日の記事にあります。従ったとは書いていません。
- 研究スナップショットの全パイプライン検出率が循環のため非公開であることは、10月8日の記事が自分で書いています。

次の読み方は、12月11日の仕様としては立っていません。確認できていないものは、無いと決めたのではなく、公開文書で閉じていません。

- リポジトリに入ったスキルを CI で落とす、は 12月11日の仕様ではありません。
- 偽陽性は製品のキューへ戻る、は Skills Scan と Wiz の公開文書では確認できていません。確認できた戻し先は、前節の三つです。
- Wiz が未提出の私有スキルを追加スキャンする、は、するともしないとも 12月11日のブログにはありません。矛盾する文も、除外の明文もありません。
- 10月の単発比較にある検出 81.3% と偽陽性 7.7% は、CI を必須にする根拠になる SLA ではありません。
- 人が書いた手順を Skills Scan の対象に含める、は 12月11日の発表が宣言していません。同じ列に載せるなら、受け入れる側の方針として書きます。

公開してよいスキルは、VirusTotal の通常提出で判定を取り、受付 ID と日付を手元の台帳へ残します。私有のスキルと、人が書いた手順は、通常の `/files` に出しません。Private Scanning を使う場合も、ブログが案内した検査そのものとは別経路です。既定の保持は短く、Skills Scan が走るかは未確認のまま、契約画面で確かめます。

実行前に落とす条件は、自分のゲートに書きます。既知の悪意ある指示と、許可したツール範囲を超える権限の両方を見ます。Wiz のアラートは、既にフラグが付いたスキルの優先付けに使います。CI の失敗や実行時のブロックの代わりにはしません。

短く残す判断は続けます。残ったファイルの検疫担当は、公開ならマーケットプレイス運営、私有なら受け入れる人、配置済みなら Wiz 上で優先する人、の三つに分けて台帳へ書きます。

逆転条件は、Skills Scan の公式文書が、CI の失敗条件、実行時のブロック、偽陽性の裁定キュー、人が書いた手順ファイルの対象を、それぞれのページで書いたときです。

## まとめ

VirusTotal Skills Scan は、スキルのファイルまたはパッケージを通常のファイル提出へ出し、画面と API で判定を受け取る分析です。Wiz は、その判定を Security Graph に載せ、リスクのある振る舞いや想定外の外部呼び出しをアラートにし、露出と権限とデータで優先します。

12月11日のブログは、CI の失敗条件、実行の拒否条件、台帳、偽陽性のキューを書いていません。10月の検出率は、Skills Scan の SLA ではありません。私有の本文を通常の `/files` に出すと、コミュニティから見えます。

手元の台帳には、入手元、版、内容ハッシュ、許可したツールの範囲、受付 ID、スキャン日、公開か私有かを残します。実行前に落とす条件は自分のゲートに書き、Wiz のアラートは既にフラグが付いたスキルの優先付けに使います。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- Google Cloud Blog, Marc Manzano and Aviel Erdis, “Securing the agentic supply chain with VirusTotal and Wiz,” December 11, 2026. https://cloud.google.com/blog/products/identity-security/securing-the-ai-supply-chain-with-virustotal-and-wiz/
- VirusTotal, “From Automation to Infection, Part III,” October 8, 2026. https://blog.virustotal.com/2026/10/from-automation-to-infection-part-iii.html
- VirusTotal, “How some malicious AI skills hide,” October 21, 2026. https://blog.virustotal.com/2026/10/how-some-malicious-ai-skills-hide.html
- VirusTotal, “VirusTotal inside the agent loop,” April 16, 2026. https://blog.virustotal.com/2026/04/virustotal-inside-agent-loop.html
- Google Threat Intelligence changelog, February 9, 2026. https://gtidocs.virustotal.com/changelog/february-9th-2026-code-insight-openclaw-skill-packages-private-scanning-livehunt-rules-and-more
- VirusTotal docs, “Upload a file,” updatedAt 2026-09-24. https://docs.virustotal.com/reference/files-scan
- VirusTotal docs, “Public vs Premium API,” updatedAt 2025-12-23. https://docs.virustotal.com/reference/public-vs-premium-api
- VirusTotal docs, “False positive,” updatedAt 2026-10-14. https://docs.virustotal.com/docs/false-positive
- VirusTotal docs, “Code Insight supported files,” updatedAt 2025-12-23. https://docs.virustotal.com/docs/codeinsight-supported-files
- VirusTotal docs, “VTAI overview,” updatedAt 2026-09-10. https://docs.virustotal.com/docs/vtai-overview
- VirusTotal docs, private file upload, updatedAt 2025-12-23. https://docs.virustotal.com/reference/upload-file-private-scanning
- Google Threat Intelligence, private large-file URL, updatedAt 2026-11-10. https://gtidocs.virustotal.com/reference/private-files-upload-url
- Google Threat Intelligence, “Private Scanning,” updatedAt 2026-11-26. https://gtidocs.virustotal.com/docs/private-scanning
- OpenClaw, “VirusTotal partnership,” February 7, 2026. https://openclaw.ai/blog/virustotal-partnership
- openclaw/clawhub#1787, closed not_planned, 2026-04-30. https://github.com/openclaw/clawhub/issues/1787
- openclaw/clawhub#1643, closed completed, 2026-04-13. https://github.com/openclaw/clawhub/issues/1643
