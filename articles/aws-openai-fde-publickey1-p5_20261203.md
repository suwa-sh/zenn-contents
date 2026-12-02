---
title: "AWSとOpenAIの共同FDEで発注側が確認すべき4つの契約と境界"
emoji: "🤝"
type: "tech"
topics: ["AWS", "OpenAI", "Bedrock", "AI", "Enterprise"]
published: false
---

2026年12月1日、AWS と OpenAI は AWS re:Invent で、企業の AI システムを本番環境へ導入する共同のフォワードデプロイドエンジニアリング（FDE）を発表しました。本記事では、この共同 FDE の構成と提供範囲を整理したうえで、公表資料間の差異や未確定事項、発注側が署名前に確認すべき契約の切り分けと見積依頼のチェック項目をまとめます。

なお、本記事の内容は 2026年12月3日時点で取得した公式発表、利用条件、製品ページ、AWS CEO キーノートの自動字幕、および報道に基づいています。

![記事の全体像](/images/aws-openai-fde-publickey1-p5_20261203/overview.png)
*この記事の全体像。以下、順に解説します。*

## AWSとOpenAIの共同FDEとは

**FDE（Forward Deployed Engineering）**とは、技術者が顧客自身の環境に入り、顧客のデータ・システム・統制を使いながら、アプリケーションの設計・構築、既存業務へのモデルの組み込み、企業向けのセキュリティやコンプライアンス対応までを本番導入へ進める取り組みです。

2026年12月1日の共同発表では、AWS と OpenAI が共同で FDE を展開し、顧客の AWS 環境上で本番稼働まで伴走することが示されました。この発表には、人員配置に加えて、Amazon Bedrock（AWS が提供する基盤モデル利用サービス）上でサイバーセキュリティ向けモデルを利用する経路、対象顧客向けの AWS クレジット、および顧客データセンター向けの構成が含まれています。

### 関わる組織と提供要素

公表資料に現れる主な組織と構成要素は次のとおりです。

- **関わる組織**: Amazon News と AWS の日本語訳は、AWS Forward Deployed Engineering、**AWS Professional Services（ProServe）**（AWS のプロフェッショナルサービス組織）、OpenAI、**OpenAI Deployment Company**（OpenAI が過半数を所有・支配し、顧客組織の内側で設計・構築・テスト・配備を担う会社）の 4 組織を挙げています。OpenAI の同日記事と AWS FDE 製品ページの OpenAI 向け FAQ は、AWS・OpenAI・OpenAI Deployment Company の 3 組織を挙げています。
- **OpenAI Deployment Company の規模**: 2026年5月11日の OpenAI 発表によると、初期投資は 40億ドル超で、Tomoro の買収合意により約 150 人の FDE と Deployment Specialist が加わるとされています。
- **作業場所と終了後の稼働**: 作業場所は顧客自身の環境（顧客自身の AWS 環境）とされています。Amazon News は「共同で構築したものはすべて顧客の AWS アカウントで稼働し続ける」、AWS FDE 製品ページの OpenAI 向け FAQ は「両チームが下がったあともエージェントとスタック（agents and the stack）が顧客自身のアカウントで動き続ける」と説明しています。
- **Daybreak（Bedrock 上のサイバー向けモデル経路）**: 対象顧客は Amazon Bedrock 上の **Daybreak** を通じて、サイバー向けモデルの提供経路である Daybreak Red で `GPT-6 Cyber`、Daybreak Blue で `GPT-6 Sol` と `GPT-6 Luna` を利用できます。`GPT-6.2 Cyber` は OpenAI 記事、Amazon News、AWS 日本語訳のいずれでも「間もなく（coming soon）」と記載されています。
- **OpenAI 資金の AWS クレジット**: 社会に不可欠なサービスを提供する業界で条件を満たす顧客を対象に、OpenAI が資金を拠出する AWS クレジットが用意されています。OpenAI 記事は 1 社あたり 5万ドル、総額 2500万ドル、期限 2027年3月31日と記載しています。申込ページでは、選ばれた組織がクレジットを受け取る前に AWS と OpenAI の共同ワークショップを完了することが条件とされ、オファーおよび発行済みクレジットの期限も 2027年3月31日とされています。
- **AI Factories**: 顧客のデータセンター内に AWS がインフラを配置し、推論処理を顧客のセキュリティ境界の内側に残す仕組みとして、発表内の別段落で言及されています。
- **一般の AWS FDE の枠組み**: AWS FDE 製品ページでは、一般の AWS FDE について 45 日のスプリント、**FDE Terms**（公開文書名は **AWS FDE Preview Terms**）の適用、作業範囲記述書（SOW）の交渉なし、拠点に応じた定額、スプリント開始からの AWS アカウント請求と説明されています。提供国 15 か国には日本が含まれています。

背景として、OpenAI と AWS の間には、2025年11月3日の 380億ドルの計算契約や、2026年2月27日の 500億ドルの投資および 8 年・1000億ドル・約 2GW の計算基盤（Trainium）拡大といった、OpenAI が AWS の計算資源を利用する大型取引が先行しています。

### 全体構造

2026年12月1日の Amazon News が示す人員配置と 3 つの流れ（人員の配置、Daybreak のサイバーモデル、AI Factories）を整理すると、次の構造になります。

```mermaid
flowchart TD
  announce["2026-12-01 の共同発表"]
  staff["人員の配置"]
  cyber["Daybreak のサイバーモデル"]
  factory["AI Factories"]
  awsFde["AWS Forward Deployed<br/>Engineering"]
  proserve["AWS ProServe"]
  oai["OpenAI"]
  deployco["OpenAI Deployment<br/>Company"]
  cust["顧客チーム"]
  acct["顧客の AWS アカウント"]
  credits["OpenAI 資金の<br/>AWS クレジット"]
  models["Bedrock 上の対象モデル"]
  dc["顧客データセンター内の<br/>Bedrock"]

  announce --> staff
  announce --> cyber
  announce --> factory
  staff --> awsFde
  staff --> proserve
  staff --> oai
  staff --> deployco
  awsFde --> cust
  proserve --> cust
  oai --> cust
  deployco --> cust
  cust --> acct
  cyber --> credits
  cyber --> models
  models --> acct
  factory --> dc
```

人員は顧客の環境で顧客の統制を使って構築し、終了後の稼働場所は顧客の AWS アカウントと説明されています。クレジットは Daybreak の対象モデルの利用に向き、AI Factories は顧客データセンター内で推論を完結させる別の流れとして位置づけられています。

## 注意点

公式発表や報道を実務の判断材料として読む際は、自己申告の範囲、資料間の食い違い、別商品の条件との混同、および公開情報では未確定のまま残っている事項を切り分けておく必要があります。

### 自己申告と数値の根拠範囲

- **「業界初の共同配置」**: OpenAI 記事、Amazon News、AWS FDE 製品ページの OpenAI FAQ はいずれも「クラウド事業者と AI ラボとして初めて、顧客自身の環境で共同配置する」と述べています。これに先立つ共同配置の一次資料は確認されていませんが、見つからないこと自体は自己申告の証明にはなりません。
- **Bedrock 上の成長速度**: OpenAI 記事は「Bedrock 上で 6 か月未満、他のどの提供者よりも速く伸びた」と述べていますが、比較対象の分子・分母・期間の切り方は同じ記事に記載されていません。

### 発表文・製品ページ・報道・自動字幕の食い違い

同じ発表でも、出典ごとに組織名、作業形態、終了後の扱い、モデルの提供時期に差があります。

| 項目 | Publickey（2026-12-03・二次情報） | OpenAI 記事（2026-12-01） | Amazon News（2026-12-01／更新 12-02）と日本語訳 | AWS FDE 製品ページの OpenAI FAQ | CEO キーノート（英語自動字幕） |
|---|---|---|---|---|---|
| 人員 | OpenAI と AWS | AWS、OpenAI、Deployment Company | 上記に ProServe を加えた 4 組織 | AWS、OpenAI、Deployment Company | モデル側・AWS 側・顧客側の 3 チーム（ProServe と Deployment Company の名はなし） |
| 作業場所・形態 | 顧客とコードベースに向き合い、顧客の AWS アカウントで本番まで | 顧客自身の AWS 環境（データ・システム・統制） | 顧客自身の環境（データ・システム・統制） | 顧客チームの内側に入り、顧客自身の環境で作業 | 3 チームが揃ってコード上で動かし、顧客の AWS アカウントで本番化 |
| 終了後 | 記載なし | 記載なし | 共同で構築したものはすべて顧客の AWS アカウントで稼働し続ける | 両チームが下がったあと、agents and the stack が顧客自身のアカウントで稼働し続ける | 記載なし |
| GPT-6.2 Cyber | 発表と同日に Bedrock で利用可能 | coming soon | coming soon／間もなく | 共同 FAQ ではモデル名を繰り返さない | soon（今後のサイバーモデルは同日提供と発言） |

特に取り違えやすい点は次のとおりです。

- **`GPT-6.2 Cyber` の提供時期**: Publickey の報道では発表と同日に Bedrock で利用可能になるように読めますが、公式 3 本（OpenAI 記事、Amazon News、AWS 日本語訳）はいずれも「間もなく（coming soon）」としています。CEO キーノートの英語自動字幕でも「今後のサイバーモデルを OpenAI と Bedrock で同日に出す」としつつ、`GPT-6.2 Cyber` 自体は `soon` と述べています（自動字幕は人手の書き起こしではない点にも留意が必要です）。また、Amazon News に引用されている AlphaSense のコメントは「`GPT-6.2` が Bedrock 上で SuperAnalyst を動かしている」と現在形で述べていますが、引用文に `Cyber` の語はなく、`GPT-6.2 Cyber` の提供開始とは読めません。
- **「現場常駐」の有無**: 「現場常駐」という表現は公式の共同発表段落にはありません。キーノート自動字幕に `on the ground` や `sit down` の表現があり、製品ページの OpenAI FAQ は「顧客チームの内側に入る」「顧客自身の環境で作業する」と続けています。AWS FDE Preview Terms が適用される場合、作業場所は本番環境・オンサイト・リモートから合意で選ぶと第 1 条に定められていますが、共同発表自体はこの Terms のスプリントであるとは明記していません。
- **「稼働し続ける」の対象**: Amazon News は「共同で構築したものすべて」、製品ページの OpenAI FAQ は `agents and the stack` と書いています。モデルを呼び続ける権利、後述する Delivery Tools の利用期間、第三者へのサイバー製品の提供可否までは、この 2 文に含まれていません。
- **ProServe の有無**: ProServe の名は Amazon News と AWS 日本語訳にはありますが、OpenAI の同日記事、製品ページの OpenAI FAQ、確認したキーノート自動字幕には登場しません。

### クレジットや別商品の条件との混同

- **クレジットの性質と条件**: Publickey は「最大で 2500万ドル」のみを伝えています。1 社 5万ドル、対象業界、2027年3月31日の期限は OpenAI 記事に記載があり、Amazon News は金額と対象業界のみを記載しています。AWS と OpenAI の共同ワークショップ完了が受領条件であることは申込ページにあり、申込ページには金額の数字がありません。また、このクレジットは対象モデルの利用補助であり、FDE の人件費の料金表としては書かれていません。
- **一般の AWS FDE・パートナー Competency との区別**: 「45 日、定額、FDE Terms、SOW なし」は一般の AWS FDE の購入 FAQ にある記述であり、同じページの OpenAI 共同 FAQ では繰り返されていません。同様に、2026年11月29日発表のパートナー向け **AWS FDE Competency**（認定パートナーの技術者が 45 日から 90 日で本番導入し、顧客が自分で運用・拡張できるようにする仕組み）や、同記事の「FDE への 10億ドルの投資」も別の商品・文脈の記述です。共同発表がパートナー Competency の経路を置き換えるとは書かれていません。

### 公開情報における限界と未解決事項

本記事の整理は公開文書に基づくものであり、非公開の契約書や個別合意書（Sprint Letter や SOW）が人員・期間・権利帰属・IAM 権限を 1 枚にまとめている可能性は残ります。現時点で公開資料から確認できない未解決事項は次のとおりです。

- 共同案件が **FDE Sprint Letter**（AWS FDE のスプリント適用条件を定める個別合意書）を使うか、また使う場合に FDE Terms と Sprint Letter のどちらが優先する例外があるか。
- OpenAI および OpenAI Deployment Company の人員の雇用主体、触るシステム範囲、書いたコードの権利帰属、アカウント権限の付与と解除手順。
- 共同案件の期間、人数、料金（一般の AWS FDE の定額も製品 FAQ には金額の記載がない）。
- 物理的にオフィスへ席を置く日数（キーノート発話の `on the ground` を常駐条項として扱えるか）。
- 共同 FDE 案件自体の SLA（AI Factories のインフラが SLA 付きであることは、人員配置の SLA を兼ねない）。
- `GPT-6.2` のうち Cyber 以外が、AlphaSense の引用時点でどの契約区分のもとで呼び出せるか。
- Amazon Bedrock 上で OpenAI モデルを利用するための契約（**OpenAI Services Agreement - Amazon Bedrock**）第 9.4 条の残存条項リストと本文の見出し番号のずれ（本文では支払が第 4 条であるのに残存リストでは 5 を Payment と呼ぶなど、番号の対応を書面で確認する必要がある）。

## 発注前に確認すべき4つの契約と役割分担

今回の共同発表は、費用・権限・成果物を 1 枚の契約書にまとめていません。公開されている利用条件から整理すると、発注側が署名前に向き合うのは、確認すべき 4 つの契約文書と、別枠の Daybreak クレジットです。

```mermaid
flowchart LR
  buyer["発注側"]
  awsPaper["AWS のアカウント契約"]
  oaiPaper["OpenAI の Bedrock 契約<br/>2026年6月版"]
  sprint["FDE Sprint Letter"]
  people["OpenAI と Deployment<br/>Company の人員契約"]
  credit["Daybreak クレジット"]
  acct["顧客の AWS アカウント"]
  right["モデルの利用権"]
  built["AWS が顧客専用に<br/>作った成果物"]

  buyer --> awsPaper
  buyer --> oaiPaper
  buyer --> sprint
  buyer --> people
  buyer --> credit
  awsPaper --> acct
  oaiPaper --> right
  sprint --> built
  credit --> right
```

このうち `FDE Sprint Letter` と `OpenAI と Deployment Company の人員契約` は、2026年12月1日の発表本文には添付されておらず、公開文が空欄のまま残している確認先です。各文書の販売主体、費用、終了後に残る範囲は次のとおり整理できます。

| 文書 | 販売・提供主体 | 費用の位置づけ | 終了後に残ると書かれているもの |
|---|---|---|---|
| AWS のアカウント契約 | AWS | アカウントの請求の器 | アカウントと、その上の権限。OpenAI の Bedrock 契約 1.2 は、OpenAI が AWS のアカウント・セキュリティ統制・請求システム・サポート手続きを支配しないと明記 |
| OpenAI Services Agreement - Amazon Bedrock（2026年6月版） | OpenAI（オープンウェイトモデルの一部は AWS 販売で別のモデルカード・利用条件を適用） | 顧客は OpenAI に AWS 経由で支払う（4.1） | Input は顧客に残り、Output は顧客が持つ（3.1）。Services 本体の所有は移らず、契約終了時は Services にアクセスできない（9.3） |
| AWS FDE Preview Terms（2026-11-25 更新） | AWS の人員（Sprint Letter での受諾、またはアクセス付与とスプリント開始で適用） | Terms に料金表なし。一般製品 FAQ は拠点ごとの定額でスプリント開始から AWS アカウント請求と記載 | AWS が顧客専用に作った **Developed Content** は顧客が持つ（3.3）。**Delivery Tools**（AWS が元々保有するツールや汎用の作り方などの Background IP）のライセンスは契約期間中のみ（3.4.2） |
| OpenAI Deployment Company 側の人員の契約 | OpenAI が過半数を所有し支配 | 2026-05-11 の発表記事に顧客向け料金の記載なし | 顧客組織の内側で設計・構築・テスト・配備すると記載。成果物の帰属と終了後の権限は同記事に記載なし |
| Daybreak クレジット | OpenAI が資金を拠出する AWS クレジット | FDE 人件費の対価としては書かれていない | 対象モデルの利用補助（2027-03-31 まで）。モデル利用可否とクレジット可否は別審査 |

### Bedrock 契約で押さえるべき停止権限と用途制限

OpenAI Services Agreement - Amazon Bedrock（2026年6月版）には、アカウント契約とは別の当事者がモデル利用を止められる規定と、用途の制限が置かれています。

- **利用停止の経路**: OpenAI は料金の滞納、法令、規約違反、またはセキュリティ上の緊急事態（Security Emergency）を理由に、AWS へ利用の停止を求め得ます（4.2、6.2）。顧客が違反エンドユーザーを止めない場合も、OpenAI は AWS に停止を求め得ます（6.1）。つまり、AWS アカウントの権限を持つ契約と、モデルを止められる契約は同じ当事者に属していません。
- **用途制限と承認窓口**: 第 2.3 条は、OpenAI または AWS の書面承認がなければ、第三者向けのオープンな自動コーディング、モデルの再販売や第三者へそのまま経由させる利用（通過）、第三者向けのサイバーセキュリティ製品・サービス、生命科学の研究開発（内部利用を含む）に Service を組み込めないと定めています。一方で、内部のコーディング、ソフトウェア開発、サイバーセキュリティ利用は許されるとされています。承認の窓口は AWS のアカウントチームです。

### AWS FDE Preview Terms が適用される場合の実務条項

共同案件に AWS FDE Preview Terms が適用される場合、発注側の運用と権利に直接効く条項は次のとおりです。

- **Security Plan の相互承認（4.1）**: アクセス付与の前に、最小権限、記録、監視、暗号化、変更管理、着任・離任を含む **Security Plan** を相互に承認します。
- **本番アクセスの指示と速やかな取消（4.2、4.2.1）**: 本番へのアクセスは Security Plan の範囲で顧客が AWS に明示して指示し、最小権限を維持します。作業終了後、顧客は AWS の FDE の本番アクセスを速やかに取り消します（ここでの対象は AWS の人員です）。
- **顧客側の責任範囲（6.2）**: 配備の準備、アカウント、パイプライン、ゲート、ログ、アクセス権限、および Developed Content のテストと運用は顧客の責任です。
- **顧客側条件への署名無効（6.4）**: 顧客は AWS の人員に顧客側の条件へ署名させることはできず、署名しても無効とされます（建物や機器への立入りや安全上の合理的な条件を除く）。OpenAI の人員はこの条項に名指しされていません。
- **特許の返しライセンス（3.5）**: Developed Content に含まれる発明を顧客が特許にする場合、AWS は永続的・取り消し不能・再許諾可能なライセンスを返す方向で取得します。Sprint Letter の料金はそのライセンスの対価ではないと明記されています。
- **Developed Content の利用制限（7）**: 重大な傷害や環境・財産損害を起こし得る危険なシステムでの利用、第三者へのセキュリティ助言や投資助言、取引の媒介、完成した医療機器としての単体利用が制限されています。これは Daybreak で自社の防御を試す発表段落とは別の文書にある制限であり、Sprint Letter でどちらが優先するかを確認する余地があります。
- **独立請負人の位置づけ（9）**: AWS は独立の請負人であり、人材派遣業として行為せず、パートナーシップ・代理関係・合弁（partnership・agency・joint venture）を作らないと定めています。

## 単一FDE事業者への発注確認項目との違い

2026年11月に実施された、FDE を公式サイトで案内している国内企業 40 社の公開ページ調査（契約書の実施率ではなく公開ページ上の記載数を 10 項目で集計したもの）では、発注前に書面で決めるべき核として「終わりの基準を数値で書くこと」「段階ごとの継続・中止基準を決めること」「作った物の権利と終了後に発注側で直せる状態を組で決めること」が挙げられていました。

AWS と OpenAI の共同 FDE では、この 10 項目の問いかけ先が単一事業者の見積から複数の契約文書へ分散します。

| # | 国内 40 社の公開ページ確認項目 | 公開ページに記載していた社数 | AWS × OpenAI 共同 FDE で問いが向く先 |
|---|---|---|---|
| 1 | 何を作るか | 31 社 | Amazon News は新規アプリからサイバーセキュリティ態勢までと範囲を記載。納品物一覧は未記載 |
| 2 | 誰が聞き、誰が作るか | 28 社 | キーノート自動字幕はモデル側・AWS 側・顧客側の 3 チームと言及。誰の所属の人がどのファイルを書くかは未記載 |
| 3 | 週何日、どこで入るか | 週 1 日以上は 10 社（別に「現場に入る」は 37 社） | 公式は顧客自身の環境。日数は未記載。「常駐」の語は公式の共同段落になし |
| 4 | 頼む側が用意する人とデータ | 7 社 | Terms 適用時はアカウント・権限・テスト・Security Plan が顧客側（4.1、6.2）。共同段落では未反復 |
| 5 | 何人がどの役割か | 20 社 | 人数は未記載。関わる組織名は記事により 3 つまたは 4 つ |
| 6 | 何をもって終わりとするか | 20 社 | 成功の数値基準は未記載。終了文は「どこで動き続けるか」であり、効果の定義ではない |
| 7 | データをどこで誰が扱うか | 18 社 | 顧客の環境で顧客の統制を使うと記載。規制データは Terms 適用時に Security Plan の外へ出さない（5.1） |
| 8 | 最低期間か、続けるかやめるかの区切り | 14 社 | 共同案件の期間は未記載。一般 FDE の 45 日と段階ごとの品質確認（品質ゲート）は購入 FAQ 側。クレジット期限はモデル側 |
| 9 | 権利と、終わったあとの持ち出し | 5 社（うち発注側に残ると書くのは 3 社） | Terms 適用時、AWS が顧客専用に作った物は顧客、Delivery Tools は AWS に残る。OpenAI 側の人が書いた物の帰属は未記載。モデルの Output は Bedrock 契約 3.1 で顧客 |
| 10 | 誰が動かし、抜けたあと頼む側で直せるか | 引き継ぎ 21 社（運用・保守は別カウントで 19 社） | アカウント上で動き続けると記載。モデルは利用権が生きている間のみ呼べる。AWS 人員の本番権限は Terms 適用時に顧客が取消。OpenAI 側の人の権限取消は未記載 |

項目 9（権利と持ち出し）と項目 10（運用と修正権限）は、国内 40 社調査でも別の問いでした。置き場の管理権限と著作権の帰属は同じ文では決まりません。共同型ではさらに、AWS アカウントにファイルが残ること、Bedrock 契約上の Output の帰属、Delivery Tools の期間限定ライセンス、OpenAI が AWS に停止を求められることの 4 つが別々の文書に分かれて残ります。

## 実務での確認手順と見積依頼に盛るべき項目

発注側は、今回の共同案件を国内 FDE 企業 1 社への発注と同じ確認表だけで閉じず、署名前に次の 4 枚が揃っているかを確認します。

1. **AWS のアカウント契約**: 本番の IAM、請求の器、セキュリティ統制がここにあるか。
2. **OpenAI の Bedrock 契約（オープンウェイトを除く Services は 2026年6月版）**: 誰が OpenAI に支払うか、誰がモデルの利用を止められるか、Input・Output・Services 本体の帰属はどうなっているか。第三者へサイバーセキュリティ製品として提供する計画があるなら、2.3 条の書面承認が必要か。
3. **AWS の人員が入る場合の Sprint Letter**: 45 日・定額・FDE Terms が、共同発表の文ではなくこの Letter で採用されているか。採用されているなら、Security Plan、本番権限の取消、Developed Content と Delivery Tools の切り分け、6.4 条の顧客側条件への署名無効、3.5 条の特許返しライセンスを確認する。
4. **OpenAI と OpenAI Deployment Company の人員が入る場合の契約書**: 発表文には付いていないため、成果物の帰属、期間、終了後の権限解除が 3 の Letter の外に残っていないかを確認する。

確認する順番は、**費用を払う紙、本番権限を持つ紙、終わったあとに残る物の帰属と修正権限を持つ紙が分裂していないか**の 3 点です。Daybreak クレジットの申込はこれら 4 枚の代わりにはなりません。なお、AWS FDE Competency の認定パートナー経由の経路は今回の発表で閉じたとは書かれていないため、国内パートナー事業者への見積確認では従来どおり 10 項目の確認表を使えます。

見積依頼（RFP）や事前確認の段階では、次の 4 項目を明示的に盛り込んで回答を取るのが実務的です。

1. 上記 4 枚の契約文書の有無と適用関係を記入する欄を設ける。
2. 終わりの基準を「アカウントで稼働する」という配置の記述とは別に、数値目標で書かせる。
3. 権限の終了手順を、AWS の人員、OpenAI の人員、OpenAI Deployment Company の人員、モデルの API キーの 4 つに分けて書かせる。
4. 「45 日」または「45 日から 90 日」といった期間が出た場合、一般の AWS FDE、パートナー Competency、今回の共同案件のどれに基づく条件かを明記させる。

なお、公開された Sprint Letter や顧客向け契約によって、今回の共同案件が 1 つの当事者・1 つの料金・1 つの権利帰属に統合された場合は、この前提を見直す必要があります。

## まとめ

AWS と OpenAI の共同 FDE は、顧客自身の AWS 環境で本番導入まで伴走し、終了後も顧客の AWS アカウント上で稼働し続ける構成を打ち出しています。一方で、2026年12月3日時点の公開資料を追うと、アカウント契約、Bedrock のモデル契約、AWS FDE Preview Terms（および Sprint Letter）、OpenAI・Deployment Company 側の人員契約、Daybreak クレジットが別々の文書に分かれており、権限・利用停止・成果物の帰属・修正権限が 1 枚にはまとまっていません。発注側は、発表文の「稼働し続ける」という表現だけで判断せず、4 枚の契約文書の揃い方と、終わりの数値基準・人員ごとの権限解除手順を署名前に書面で確定させておくことが重要です。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [OpenAI “OpenAI and AWS expand partnership at re:Invent”（2026-12-01）](https://openai.com/index/openai-aws-reinvent-2026)
- [Amazon News “AWS and OpenAI partner to help enterprises secure, build, and scale AI”（2026-12-01／更新 2026-12-02）](https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai)
- [AWS 日本語ブログ（中島章博訳、2026-12-02）](https://aws.amazon.com/jp/blogs/news/aws-openai-partnership-enterprise-ai/)
- [Publickey「AWSとOpenAIが協力してFDE（Forward Deployed Engineering）を展開へ」（2026-12-03）](https://www.publickey1.jp/blog/26/awsopenaifdeforward_deployed_engineering.html)
- [AWS Forward Deployed Engineering 製品ページ](https://aws.amazon.com/professional-services/forward-deployed-engineering/)
- [AWS FDE Preview Terms](https://aws.amazon.com/legal/fde_terms/)
- [Amazon Bedrock 第三者モデル規約（OpenAI Services Agreement - Amazon Bedrock, Version June 2026）](https://aws.amazon.com/legal/bedrock/third-party-models/)
- [OpenAI の AWS パートナーページ（Daybreak クレジット）](https://openai.com/business/partners/aws/)
- [OpenAI “OpenAI launches the OpenAI Deployment Company”（2026-05-11）](https://openai.com/index/openai-launches-the-deployment-company/)
- [AWS APN Blog “Move agentic AI into production with AWS Forward Deployed Engineering Competency Partners”（2026-11-29）](https://aws.amazon.com/blogs/apn/aws-forward-deployed-engineering-competency/)
- [OpenAI “AWS and OpenAI announce multi-year strategic partnership”（2025-11-03）](https://openai.com/index/aws-and-openai-partnership/)
- [Amazon News（2026-02-27：500億ドルの投資と Trainium 拡大）](https://www.aboutamazon.com/news/aws/amazon-open-ai-strategic-partnership-investment)
- [AWS 公式 CEO キーノート（YouTube）](https://www.youtube.com/watch?v=Q4zmoZfJdEs)
- [ITmedia エンタープライズ（国内 FDE 関連参考記事）](https://www.itmedia.co.jp/enterprise/articles/2611/20/news028.html)
