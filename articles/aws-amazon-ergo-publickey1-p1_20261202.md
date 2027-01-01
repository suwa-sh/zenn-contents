---
title: "Amazon Ergo-1.0の仕様と注意点、推論先3パターンの選び方"
emoji: "⚙️"
type: "tech"
topics: ["AWS", "Bedrock", "LLM", "AIAgent", "OpenWeight"]
published: true
published_at: 2026-12-05
---

AWS は 2026 年 12 月 1 日、ソフトウェア開発とエージェント作業向けのオープンウェイト基盤モデル **Amazon Ergo-1.0** の提供開始を告知しました。Amazon Bedrock からのマネージド API 利用に加えて、Hugging Face 上で公開されている重みを自前の計算機やクラウド環境で動かすこともできます。

この記事では、Amazon Ergo-1.0 の仕様と全体構成を整理したうえで、ベンチマークや価格表現を読むときの注意点、さらに「Bedrock（外部 API）」「オープンウェイトをクラウドで自前サーブ」「閉域での自前実行」という 3 つの推論先をどう切り分けるかの判断基準をまとめます。記載している仕様・単価・契約条件は、2026 年 12 月 2 日時点で公開されている AWS および Hugging Face の一次資料に基づきます。

![記事の全体像](/images/aws-amazon-ergo-publickey1-p1_20261202/overview.png)
*この記事の全体像。以下、順に解説します。*

## Amazon Ergo-1.0 とは

Amazon Ergo-1.0 は、開発元 Amazon FMR が提供するソフトウェア開発およびエージェントタスク向けの**オープンウェイト基盤モデル**です。オープンウェイトとは、学習済みのモデルパラメータ（重み）が公開されており、利用者が自前の環境へダウンロードして実行や微調整を行える配布形態を指します（学習データや学習コードまで公開されるオープンソースとは区別されます）。

Amazon は 2026 年 12 月 1 日に [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/) で Amazon Bedrock 上での提供開始を発表し、重みは [Hugging Face の Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) から取得できます。ライセンスは 2026 年 12 月 1 日発効の [Amazon Ergo Open-Weights License](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html) です。Bedrock での API 配信だけでなく、重みを自前の計算機で動かすことや、AWS の機械学習基盤である Amazon SageMaker AI で微調整することも想定されています。

### 主な仕様と提供形態

[製品ページ](https://aws.amazon.com/products/ergo/)、[About Amazon](https://www.aboutamazon.com/amazon-ergo)、[Bedrock モデルカード](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)、[Hugging Face README](https://huggingface.co/Amazon-FMR/Ergo/raw/main/README.md) で公開されている主な仕様は次のとおりです。

| 項目 | 内容 |
|---|---|
| アーキテクチャ | Mixture of Experts（MoE。複数の専門サブネットワークを持ち、トークンごとに一部だけを使う構造） |
| パラメータ数 | 総パラメータ 1.1T、トークンあたりの活性パラメータ 55B（ルーティング対象 256 エキスパートのうち 8 が活性、共有エキスパート 1） |
| コンテキスト / 出力長 | コンテキスト長 100 万トークン、最大出力 128K（131,072）トークン |
| モダリティ | テキスト入力・テキスト出力（画像・スクリーンショット・図は非対応） |
| オープンウェイトの精度とサイズ | 数値精度ごとに MXFP4（既定、626 GB）、MXFP8（1.17 TB）、BF16（2.22 TB）。公開の MXFP4 は `Amazon-FMR/Ergo-bf16` を量子化したもの |
| 知識カットオフ | Bedrock モデルカードは May 2026、Hugging Face カードは June 2026 |
| Bedrock モデル ID | ベース ID は `amazon.ergo-1.0` |
| Bedrock 推論プロファイル | US Geo（`us.amazon.ergo-1.0`）と Global（`global.amazon.ergo-1.0`） |
| 対応 API | Responses、Chat Completions、Converse、InvokeModel |
| 対応ハーネス | モデルカードは Claude Code（LiteLLM プロキシが必要）、Codex、Kiro、OpenCode を記載 |
| ライフサイクル | Active。EOL（提供終了）の告知は少なくとも 45 日前 |

**推論プロファイル（Inference Profile / CRIS: Cross-Region Inference）**は、Amazon Bedrock でモデルを呼び出す際にリクエストのルーティング範囲を指定する識別子です。また、**対応ハーネス**とは、モデルを呼び出しながらファイル編集やコマンド実行などを進めるコーディングエージェント実行環境を指します。

Bedrock 上での公開単価（100 万トークンあたり、2026 年 12 月 2 日時点のモデルカード）は次のとおりです。Bedrock の提供ティア（Standard、Flex、Batch）による単価差はありません。

| プロファイル | 入力 | 出力 | キャッシュ読み | キャッシュ書き（TTL 30 分） |
|---|---|---|---|---|
| Global (`global.amazon.ergo-1.0`) | $1.00 | $3.00 | $0.03 | $1.25 |
| US Geo (`us.amazon.ergo-1.0`) | $1.10 | $3.30 | $0.033 | $1.375 |

スループットについて、[About Amazon](https://www.aboutamazon.com/amazon-ergo) は Bedrock 上で AWS 独自アクセラレータの Trainium3 を用い、毎秒 400 出力トークン超で動作するとしています。また、限定プレビューの高速提供オプションである **Turbo** は、Trainium3SR 上で通常の Trainium3 構成の約 5 倍となる毎秒 2,200 出力トークンと説明されています（価格は後日発表）。

同日にプレビュー公開された [AWS Greenlight for Agents](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/) は、エージェントのツール呼び出しに対する制御規則を作成・検査するサービスです。実際の呼び出し拒否はモデル本体ではなく、外側の **Amazon Bedrock AgentCore Gateway**（ツール接続を中継するゲートウェイ）または **Strands Box**（エージェント実行環境）が担います（[Greenlight とは](https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html)）。

### 全体構造

Amazon Ergo-1.0 をめぐる構成では、重み・配信・ログ・ツール制御がそれぞれ別の層に分かれています。

```mermaid
flowchart TD
    weights["オープンウェイト<br/>Hugging Face Amazon-FMR/Ergo"]
    license["ライセンス<br/>Amazon Ergo Open-Weights License"]
    selfhost["自前実行<br/>SGLang または vLLM"]
    sagemaker["SageMaker AI<br/>微調整とホスト"]
    bedrock["Amazon Bedrock"]
    globalP["Global プロファイル<br/>global.amazon.ergo-1.0"]
    usP["US Geo プロファイル<br/>us.amazon.ergo-1.0"]
    zdr["Bedrock 側の主張<br/>ZDR と ZOA"]
    custlog["顧客側の設定<br/>invocation logging"]
    vercel["Vercel AI Gateway<br/>amazon/ergo-1.0"]
    green["AWS Greenlight<br/>規則の作成と検査"]
    enforce["拒否の実行<br/>AgentCore Gateway または Strands Box"]
    tools["ツール呼び出し<br/>ゲートウェイやボックス経由"]

    weights --> license
    weights --> selfhost
    weights --> sagemaker
    weights --> bedrock
    bedrock --> globalP
    bedrock --> usP
    bedrock --> zdr
    bedrock --> custlog
    vercel --> bedrock
    green --> enforce
    enforce --> tools
```

自前実行では、SGLang や vLLM などのオープンソース推論エンジンを用い、利用者が重みファイルとランタイムデータの双方を管理します。Bedrock では Amazon が配信を担い、利用者は推論プロファイル ID で呼び出します。なお、**ZDR（Zero Data Retention）**と **ZOA（Zero Operator Access）**は、AWS 側がプロンプトや出力を耐久ストレージへ保存せず、AWS 人員もアクセスできないとするデータ保護方針です。一方、利用者が **invocation logging**（モデル呼び出しログ記録機能）を有効にすると、リクエストと応答の全文の写しが自身の同一アカウント・同一リージョンの S3 または CloudWatch Logs に保存されます（[invocation logging](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html)）。

また、サードパーティのゲートウェイである [Vercel AI Gateway](https://vercel.com/changelog/ergo-1-0-now-available-on-ai-gateway) も `amazon/ergo-1.0` を提供していますが、これは Bedrock の前に 1 段入る仲介経路です。

## 注意点

公式発表や二次報道には、導入判断の前提として押さえておくべき条件差や未確認事項が含まれています。ここでは性能・費用・データ保管・契約の 4 点に整理します。

### ベンチマークと性能・価格表現の読み方

[Publickey の紹介記事](https://www.publickey1.jp/blog/26/awsamazon_ergoai.html)（2026 年 12 月 2 日）は二次情報であり、速度や単価の骨格は Amazon の自己申告と一致する一方、順位や倍率の表現は公式表の記載より広くなっています。

| 二次報道の表現 | 公式一次資料で確認できる範囲 |
|---|---|
| 毎秒 400 トークン、入力 $1、出力 $3 | About Amazon は Bedrock で毎秒 400 出力トークン超、入力 $1、出力 $3、キャッシュ入力 $0.03 と記載。モデルカード上、$1 / $3 は Global 単価であり、US Geo は 1.1 倍 |
| Kimi K3.1 Pro より 50% 速く 10% 安い | [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/) の自己申告。About Amazon の AI SWE 表では Ergo が 14.3 分・$1.41/タスク、Kimi K3.1 Pro が 21.7 分・$1.58 |
| Opus 5.5 より 3.5 倍速くコスト 10 分の 1 | AWS News Blog の自己申告。対応する一次の比較表は News Blog 本文に見当たらない |
| Turbo は毎秒 2,200 トークンで 4 倍以上（「Tubo」と表記） | 正しい綴りは Turbo。About Amazon は 2,200 トークン/秒、Trainium3SR、約 5 倍（nearly 5x）と記載。AWS News Blog は 2,200・限定プレビュー・価格後報までで倍率記載なし。価格は未発表 |
| オープンウェイトで最も高く、Opus 5.5 と GPT-6 Astra に遜色がない | About Amazon は「報告した 7 つのコーディングベンチマークで米国オープンウェイト首位、比較した全オープンウェイトでは首位または 2 位」と記載。全体首位とも現世代クローズドと同等ともしていない |

About Amazon と Hugging Face の比較表では、無印が自社計測、`†` 付きが独立リーダーボードの結果です。主なスコアを比べると、ベンチマークごとに順位が分かれます。

- **DeepSWE pass@1（About Amazon）**: Kimi K3.1 Pro 77.9、Ergo 74.2（オープンウェイト内 2 位・米国オープンウェイト首位）、Opus 5.5 71.3、GPT-6 Astra 71.2
- **Terminal-Bench Science 0.1 pass@1（About Amazon）**: GPT-6 Astra 67.9、Opus 5.5 61.2、Kimi K3.1 Pro 35.7、Ergo 21.3（4 位）
- **Terminal-Bench 4.0 pass@1（Hugging Face 表）**: Kimi K3.1 Pro 63.3、Ergo 46.2（About Amazon は米国オープンウェイト首位と要約）
- **AutomationBench-AA（`†`、About Amazon）**: Kimi 73.3、Ergo 70.0、Opus 5.5 69.5
- **FrontierSWE v2（About Amazon / Hugging Face）**: Ergo 31.5、Kimi 29.3（About Amazon はオープンウェイト首位と要約）
- **AI SWE FMR-Bench pass@1（About Amazon。Amazon の内部タスク）**: Opus 5.5 85.3、GPT-6 Astra 80.8、Ergo 65.4、Kimi K3.1 Pro 58.6、GPT-5.5 55.3、Opus 4.8 40.8。比較したオープンウェイト内では高いものの、現世代クローズドとは約 15〜20 ポイントの差がある

Hugging Face のモデルカード自体も、初回正答率では最も強いクローズドモデルに及ばない旨を明記しています。また、事前学習の効率や損失に関する公表値（goodput 96% やコード・文書の効率倍率、コード損失 0.1559 など）は、いずれも Amazon が非公開のホールドアウトデータで計測した自己申告であり、第三者が再現する手順は公開されていません。

### 常時推論と単価見積もりの落とし穴

`$1 / $3` は 100 万トークンあたりの単価であり、1 タスクあたりの総費用ではありません。

- **推論をオフにできない**: Hugging Face および [coding-tools ドキュメント](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html) は、Ergo-1.0 が常に推論（always reasons）を行うと明記しています。推論の深さを指定するパラメータ `reasoning_effort` は `low`、`medium`、`high`、`xhigh`、`max` から選べますが、`"none"` を渡すと HTTP 400 エラーになります。簡単なタスクでも出力トークンが増えやすく、出力単価 $3 がタスク費用の主因になりえます
- **プロファイルとキャッシュの単価差**: US Geo プロファイルは Global の 1.1 倍です。キャッシュ書き込み（Global $1.25 / US Geo $1.375）は通常の入力単価より高くなります
- **トークン計測と丸め単位**: Count tokens API はモデルカードの非対応一覧に入っています。また、2026 年 12 月 2 日に確認したモデルカードおよび[公式料金フィード](https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/bedrock/USD/current/cHVibGljL2Q4MzNkZDAyLWRiOWYtNGNmMy1iYzUzLWIxZGE2NDQzMmEyYy8y.json)（33 リージョン × 3 ティア同額）には課金の丸め単位の記載がありません
- **Turbo と $1.41/タスクの扱い**: Turbo の価格は未発表です。$1.41/タスクは About Amazon の AI SWE 計測結果であり、固定料金表ではありません

### ZDR・クロスリージョン・配信バイトの境界

データ保管や処理場所については、公式ページごとに文言が異なるため、1 つの言い方にまとめず条件ごとに確認する必要があります。

- **ZDR と不正利用検知の関係**: モデルカードと About Amazon はプロンプトと出力を保存せず学習に使わない（ZDR / ZOA）と説明する一方、What's New は「ZDR と ZOA は自動の不正利用検知に従う」と付記しています。[abuse detection](https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html) は Bedrock 全般について限定的な保存・レビューの可能性を書き（30 日保管の名指し対象に Ergo は無いものの、非保存の証明ではない）、[data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html) にも Ergo の名は未掲載です。また、ZDR は AWS 側の非保存の主張であり、顧客が invocation logging を有効にすれば顧客アカウント内に全文が残ります
- **単一リージョン固定（In-Region）は非対応**: Bedrock でベース ID `amazon.ergo-1.0` を In-Region 呼び出しすると 400 エラーになります。東京（`ap-northeast-1`）と大阪（`ap-northeast-3`）は Global プロファイルの呼び出し元に含まれますが、Global は EU や Asia Pacific を含む有効リージョンへルーティングされうるため、東京から呼ぶと処理が日本国外へ出ます（香港 `ap-east-1` や中東の一部リージョンは Global 非対応）
- **US Geo の宛先表記の差**: What's New は US クロスリージョンが `us-east-1`、`us-west-2`、`us-west-1`、`us-east-2` の 4 リージョン間を通ると書く一方、モデルカードの Geo US 表は 4 送信元すべての宛先を `us-east-2`（Ohio）のみとしています。現行経路は送信元リージョンから `GetInferenceProfile` API で確認するようモデルカード自身が案内しています
- **オープンウェイトと Bedrock 配信バイトの同一性**: 2026 年 12 月 2 日時点で Hugging Face リポジトリの git コミットは `5700ec7df58ec686f71aff5705e640c03aa530f9` でしたが、AWS がそのコミットを Bedrock に載せているという公式文書はありません。Bedrock が MXFP4 / MXFP8 / BF16 のどれを配信しているかもモデルカードに記載がなく、知識カットオフにも 1 か月差（May 2026 vs June 2026）があります。公開ファイルを検査できることと、API 応答がそのバイト列から生成されていることを確認することは別問題です

### ライセンス・IP 補償・契約上の未確認事項

- **ライセンスは Apache-2.0 ではない**: [Amazon Ergo Open-Weights License](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html) は利用・実行・複製・微調整・再配布・販売を許諾する一方、次の制約を課します
  - ライセンス同梱、法令および Exhibit A の利用規定（AUP）遵守
  - **MaaS（Model-as-a-Service）条項**: 第三者が入力や学習データを支配し、API やホスト型エンドポイントで出力を受け取る事業をライセンシーと関係会社が営み、連続 12 か月の総売上が 2,000 万米ドルを超える場合、提供前に Amazon との別契約が必要（内部利用・研究・MaaS 以外の製品機能は除外）
  - 学習データの復元を試みる行為の禁止
  - 無保証（AS IS）であり、非侵害の保証も否認
  - 18 歳未満非対象。EU AI Act 第 6 条の高リスク・禁止行為向けではないとの Amazon 自己申告（規制当局の認定文ではない）。重大な決定には人間の監督を要求
  - 契約主体は EEA・スイス・英国が Amazon Media EU S.à r.l.、それ以外が Amazon.com Services LLC（苦情先は `gpai-models@amazon.com`）
- **Service Terms 50.11 との区別**: [AWS Service Terms](https://aws.amazon.com/service-terms/) 50.11 は AI Services 経由の重み抽出や学習データ再現を禁じていますが、これはサービス経由の抽出に関する規定であり、ライセンスに従って Hugging Face からオープンウェイトをダウンロードする行為とは別です
- **IP 補償の記載差**: What's New は Bedrock 上の一般提供（GA）Amazon モデルの出力について Ergo を含めて知的財産（IP）補償を提供するとしています。しかし、2026 年 12 月 2 日に確認した Service Terms（Last Updated November 30, 2026）の 50.10 補償対象一覧には Amazon Ergo が掲載されていません。掲載されるまで契約上の補償対象として確定扱いしない方が安全です。オープンウェイトのライセンス側には補償条項がなく、限定プレビューである Turbo が一般提供補償の対象に含まれる旨の記載もありません
- **クォータ・SLA・ライフサイクル**: 公開ドキュメント（[quotas](https://docs.aws.amazon.com/bedrock/latest/userguide/quotas.html) / [Service Quotas Bedrock](https://docs.aws.amazon.com/general/latest/gr/bedrock.html)）に Ergo 固有の RPM・TPM・同時接続数の数値はありません。Ergo 固有の SLA もなく、一般の [Bedrock SLA](https://aws.amazon.com/bedrock/sla/)（Last Updated October 4, 2023、Availability エラーは 500、月間稼働率 99.9% 未満で 10%・99.0% 未満で 25%・95.0% 未満で 100% クレジット）にも Ergo の名は載っていません。[model lifecycle](https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html) の一般方針（2026-09-07 以降のモデルで、提供終了前の移行期間にあたる Legacy 期間は 6 か月または 45 日、多くは 6 か月）にも Ergo 名と後継 ID は未記載です
- **モダリティとセキュリティ**: テキスト専用のため、画面や図を読み取るエージェント用途にはそのまま使えません。なお、2026 年 12 月 2 日時点で NVD CVE API 2.0 の `keywordSearch=Amazon Ergo` は 0 件ですが、これは将来の脆弱性が無いことを意味しません

## 推論先 3 パターンの比較と判断基準

コーディングエージェントの推論先として Amazon Ergo-1.0 を採用するか検討するときは、次の 3 つの軸で供給元を切り分けます。

1. **重みを自分で検査できるか**
2. **入出力データの保管主体は誰か**
3. **トークンあたり活性 55B（全体 1.1T / 最小 626 GB）の計算費用を誰が持つか**

| 基準 | Bedrock（外部 API） | オープンウェイトをクラウドで自前サーブ | 閉域での自前実行 |
|---|---|---|---|
| 検査できるもの | 公開リポジトリのファイルのみ（配信バイトの同一性照合手順はなし） | ダウンロードしたチェックポイント実体 | 同左（持ち出したファイル実体） |
| 保管の既定 | ZDR / ZOA を主張しつつ自動不正利用検知が関与。顧客がログ有効化すれば顧客側へ保存 | About Amazon はランタイムデータ保護を顧客責任と明記 | 同左（顧客がログ保管主体） |
| 処理場所 | In-Region 非対応。Global は国外へ回りうる。US Geo は米国内 | 顧客が選んだリージョンに固定可能 | 顧客の閉域環境 |
| 費用の形 | トークン単価（常時推論で出力増。Turbo は価格未発表） | GPU・ホスト常駐費用（最小 626 GB 展開） | 同左 + 閉域設備費 |
| 出力の IP 補償 | What's New は補償対象と記載するが、Service Terms 50.10 一覧には未掲載 | ライセンスは AS IS（補償なし） | 同左 |

### 自前サーブとハードウェア規模感

「活性 55B」はトークンあたりの計算量であり、メモリ上に配置するパラメータは 1.1T 側です。公式の最小チェックポイントでも MXFP4 で 626 GB あるため、オープンウェイトであっても手元の小規模 GPU で手軽に動くサイズではありません。

二次情報である [SGLang cookbook](https://docs.sglang.io/cookbook/autoregressive/Amazon/Ergo) では、MXFP4 構成の例として 1 ノード 4× GB300 や、ホストメモリに一部を退避する 2× DGX Station が挙げられています。2 台の DGX Station 構成では、1 ランク（1 GPU 分の担当領域）あたりの MXFP4 ルーティング対象エキスパートの重みだけで約 290 GiB となり、1 GPU の HBM（250 GiB）を超えるためホストメモリ併用になる旨が書かれています（なお、必要台数の記載は Amazon のモデルカードにはありません）。

微調整を行う場合、What's New は SageMaker AI のレシピ対応に言及しており、SageMaker 向けの公式レシピ集（[SageMaker HyperPod recipes リポジトリ](https://github.com/aws/sagemaker-hyperpod-recipes/blob/main/recipes_collection/recipes/fine-tuning/ergo-0_9_0/verl-sft-ergo-1-dot-0-p6-b200-48xl-16k-tt-lora.yaml)）には Ergo 1.0 向けの LoRA 微調整レシピ（`Ergo 1.0 SFT LoRA Fine-Tuning (verl 0.9) (16k)`）の YAML が公開されています（SageMaker ユーザーガイドの recipes ページ本文には `ergo` の記載はありません）。

### Vercel AI Gateway を挟む場合の位置づけ

[Vercel AI Gateway の `amazon/ergo-1.0`](https://vercel.com/changelog/ergo-1-0-now-available-on-ai-gateway) は第 4 の推論元ではなく、Bedrock の手前に仲介主体を 1 つ増やす構成です。[Vercel の ZDR 文書](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr)（最終更新 2026-09-22、Ergo 公開前）では、既定ではプロバイダの保持方針で経路を選ばず、チーム全体の ZDR は 1,000 リクエストあたり $0.10、リクエスト単位の ZDR は追加料金なしとしています。AI Gateway 自体はプロンプトと応答を完了後に削除し、モデル・プロバイダ・トークン使用量・費用・所要時間などのメタデータを記録します。また、プロンプトキャッシュは保持に数えずプロバイダ側で最大 24 時間残りうること、さらに [Logs ページ](https://vercel.com/docs/ai-gateway/observability-and-spend/logs) の仕様としてルーティング試行の詳細を 30 日保持する点が挙げられます。

## AWS Greenlight for Agents との役割分担

Amazon Ergo-1.0 と同日にプレビュー公開された [AWS Greenlight for Agents](https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html) は、推論モデルの選択とは独立した**ツール呼び出し制御の層**です。Ergo のモデルカードにも Greenlight は機能一覧として含まれていません。

- **動作と役割**: 規則の作成と検査は Kiro、Claude Code、Codex の中で動き、実際の拒否は AgentCore Gateway のポリシーエンジンまたは Strands Box が実行します。Greenlight のサービス自体が停止してもエージェントは動作を継続すると公式に記載されています
- **モードと素通し制御**: `log only` モードは拒否を行わず、拒否対象になったであろう呼び出しを記録するだけです。`enforce` は利用者の承認後にエンジン全体へ適用する設定です。なお、ゲートウェイ越しに外部の HTTP エンドポイントへそのまま通す呼び出しに対して Greenlight は規則を自動生成しませんが、`enforce` 後は利用者自身が許可ポリシーを用意していない呼び出しをゲートウェイが拒否し、事前に警告する仕様です
- **制約と適用範囲**:
  - AWS Service Terms 上の Preview であり仕様変更の可能性がある
  - Strands Box は呼び出し履歴を約 1 秒ごとにまとめて保存するため、停止すると直近の履歴を失う（[limitations](https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html)）
  - 検査結果には判定不能を意味する `Inconclusive` がある
  - 提供リージョンは `us-east-1`、`us-east-2`、`us-west-2`、`eu-central-1`、`eu-west-1`、`eu-north-1`、`ap-southeast-2` の 7 リージョンで、東京リージョンはない
  - 適用先は AgentCore Gateway の背後または Strands Box 内のエージェントに限定される（[getting started](https://docs.aws.amazon.com/greenlight/latest/userguide/getting-started.html)）。自前ホストの Ergo がローカルのシェルやツールを直接叩く経路は対象外

ツール実行の拒否をモデルの外側へ分離したい場合に別途検討する仕組みであり、推論先（Bedrock か自前か）の判断を代行するものではありません。

## 導入前の実務チェックリストと確認手順

ここまでの仕様と制約を踏まえ、実務で Amazon Ergo-1.0 を採用する際の指針と事前確認項目を整理します。

### 構成別の選択指針

- **重みの検査・保管主体の自己完結・単一リージョン固定が必須の場合**:
  - Bedrock は Global / US Geo いずれも単一リージョン固定を満たさないため、公開チェックポイントを閉域環境、または処理リージョンを自分で固定できるクラウド環境へ配置する
  - 費用はトークン単価ではなく、626 GB 以上のチェックポイントを常駐させる GPU インフラ費用で見積もる
  - 第三者へ API 提供する MaaS 事業で関係会社込みの連続 12 か月総売上が 2,000 万米ドルを超える見込みなら、提供前に Amazon と別契約を結ぶ
- **Amazon Bedrock を選ぶ場合**:
  - 先に推論プロファイルを決める。米国内に処理を留めたいなら `us.amazon.ergo-1.0`、単価を優先するなら `global.amazon.ergo-1.0`（東京からの Global 利用は国外処理を許容する前提）
  - 監査要件に応じて invocation logging の有効・無効を設計する
  - コスト見積もりでは常時推論による出力トークン増を見込み、US Geo は 1.1 倍、キャッシュ書きは入力より高い単価で計算する。Turbo は価格発表まで本番試算に含めない
- **画面認識が必要なエージェントの場合**:
  - テキスト専用のため、このリリースの Ergo-1.0 単体は割り当てない

### Bedrock 実装時の主な注意点

[coding-tools](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html) および [aws-samples/amazon-ai-samples の Ergo サンプル](https://github.com/aws-samples/amazon-ai-samples/tree/main/Ergo) によると、呼び出し実装時は次の点に注意が必要です（なお、モデルカードがリンクしている小文字パスの `.../ergo` は 404 であり、大文字の `Ergo` が実在パスです）。

- **エラーコードの切り分け**:
  - `400`: ベース ID `amazon.ergo-1.0` の In-Region 呼び出し、無効なモデル ID、または `reasoning_effort` への `"none"` 指定
  - `403`: `AccessDeniedException`、`UnrecognizedClientException`
  - `429`: クォータ枯渇による `ThrottlingException`（推奨バックオフ秒数の記載なし）
- **IAM 権限とリソース**:
  - アクションは `bedrock:InvokeModel`（Converse の認可にも使用）と `bedrock:InvokeModelWithResponseStream`（ConverseStream の認可にも使用）
  - リソースには利用する推論プロファイル 2 種と `foundation-model/amazon.ergo-1.0` を含める
- **AgentCore harness を使う場合の対応リージョン**:
  - Bedrock API を直接呼ぶ場合とは別に、Amazon Bedrock AgentCore 上で Ergo を Bedrock Converse と推論プロファイル経由で動かすマネージド実行機能（[AgentCore harness](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/)）を US Geo で使う場合、実行リージョンは `us-east-1`、`us-east-2`、`us-west-2` が対象です。[AgentCore リージョン表](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-regions.html)では `us-west-1` の harness が非対応となっているため、Bedrock 推論プロファイルの送信元リージョンと混同しないようにします

### 着手前に実行すべき 3 つの確認

1. **実環境のルーティング確認**: 送信元リージョンから Bedrock の `GetInferenceProfile` API を呼び出し、実際の宛先 `modelArn` がどう返るか確認する
2. **クォータ実数値の確認**: 自分の AWS アカウントの Service Quotas を開き、Amazon Ergo-1.0 の RPM・TPM・同時接続数の割り当てを確認する
3. **契約レビュー**: 法務・調達確認では、最新の AWS Service Terms 50.10（IP 補償対象一覧）に Ergo が掲載されているかと、自前運用時の Amazon Ergo Open-Weights License の MaaS 条項を並べて確認する

## まとめ

- **Amazon Ergo-1.0** は、総パラメータ 1.1T・活性 55B（MoE）、100 万トークンコンテキスト、テキスト専用のオープンウェイト推論モデルであり、Bedrock・クラウド自前サーブ・閉域実行の 3 経路で選べる
- 性能・費用の判断では、ベンチマークごとの順位差、常時推論（`reasoning_effort: "none"` 不可）による出力トークン増、US Geo の 1.1 倍単価、Turbo 価格未発表、In-Region 非対応を前提に置く必要がある
- 推論先の切り分けは「重みの検査可否」「入出力の保管主体」「626 GB 以上の常駐コスト対トークン単価」の 3 軸で行い、ツール実行の拒否制御（AWS Greenlight for Agents）はモデル選択とは別の層として設計する
- 導入前に `GetInferenceProfile` での宛先確認、Service Quotas の実測確認、Service Terms 50.10 およびライセンスの MaaS 条項の確認を済ませておくと手戻りを防げる

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [AWS What's New: Amazon Ergo open-weight foundation model on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)
- [Amazon Ergo 製品ページ](https://aws.amazon.com/products/ergo/)
- [About Amazon: Amazon Ergo](https://www.aboutamazon.com/amazon-ergo)
- [About Amazon News: Amazon Ergo](https://www.aboutamazon.com/news/aws/amazon-ergo)
- [AWS News Blog: AWS builds for more ambitious agents](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)
- [Amazon Bedrock モデルカード: Amazon Ergo 1.0](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
- [Amazon Ergo Open-Weights License](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html)
- [Amazon Bedrock ドキュメント: Coding tools for Amazon Ergo 1.0](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html)
- [Hugging Face: Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)
- [Amazon Bedrock: Abuse detection](https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html)
- [Amazon Bedrock: Data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)
- [Amazon Bedrock: Model invocation logging](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html)
- [AWS Service Terms](https://aws.amazon.com/service-terms/)
- [Amazon Bedrock SLA](https://aws.amazon.com/bedrock/sla/)
- [Amazon Bedrock: Model lifecycle](https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html)
- [Amazon Bedrock: Quotas](https://docs.aws.amazon.com/bedrock/latest/userguide/quotas.html)
- [SageMaker HyperPod Recipes: Ergo 1.0 SFT LoRA Fine-Tuning YAML](https://github.com/aws/sagemaker-hyperpod-recipes/blob/main/recipes_collection/recipes/fine-tuning/ergo-0_9_0/verl-sft-ergo-1-dot-0-p6-b200-48xl-16k-tt-lora.yaml)
- [aws-samples/amazon-ai-samples: Ergo](https://github.com/aws-samples/amazon-ai-samples/tree/main/Ergo)
- [AWS What's New: AgentCore harness for Amazon Ergo](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/)
- [Amazon Bedrock AgentCore Regions](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-regions.html)
- [AWS What's New: AWS Greenlight for Agents Preview](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/)
- [AWS Greenlight ドキュメント: What is Greenlight](https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html)
- [AWS Greenlight ドキュメント: Limitations](https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html)
- [AWS Greenlight ドキュメント: Getting started](https://docs.aws.amazon.com/greenlight/latest/userguide/getting-started.html)
- [Vercel Changelog: Ergo 1.0 now available on AI Gateway](https://vercel.com/changelog/ergo-1-0-now-available-on-ai-gateway)
- [Vercel AI Gateway: Zero Data Retention](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr)
- [Vercel AI Gateway: Logs](https://vercel.com/docs/ai-gateway/observability-and-spend/logs)
- [SGLang Cookbook: Amazon Ergo](https://docs.sglang.io/cookbook/autoregressive/Amazon/Ergo)
- [Publickey: AWS、開発とエージェント向けのオープンウェイト推論モデル Amazon Ergo を公開](https://www.publickey1.jp/blog/26/awsamazon_ergoai.html)
