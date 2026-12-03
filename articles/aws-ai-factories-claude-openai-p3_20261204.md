---
title: "AWS AI FactoriesでClaudeとOpenAIを施設内推論する仕組みと発注前の確認事項"
emoji: "🏭"
type: "tech"
topics: ["AWS", "AmazonBedrock", "Claude", "OpenAI", "AI"]
published: false
---

AWSは2026年12月2日、顧客のデータセンター内でAnthropicのClaudeやOpenAIのモデルを推論できる提供形態として、AWS AI Factoriesにおける両社モデルへの対応を発表しました。本記事では、2026年12月4日時点で公開されているAWS、Amazon、Anthropic、OpenAIの一次資料をもとに、AWS AI Factoriesの仕組みと構成、公開資料を読む際の注意点、リージョンのAmazon BedrockやChatGPT Enterpriseとの違い、そして発注前に文書で確認すべき項目と判断基準を整理します。

![記事の全体像](/images/aws-ai-factories-claude-openai-p3_20261204/overview.png)
*この記事の全体像。以下、順に解説します。*

## AWS AI Factoriesとは

AWS AI Factoriesは、顧客が建屋と電力を提供し、AWSがその施設内にAI基盤を構築して運用する提供形態です。規制や機密保持の要件によりパブリッククラウドへデータを出せない組織が、自社の施設内にある装置でフロンティアモデルを推論するための選択肢として位置づけられています。

2025年12月2日の初出時点で、工場内のAI基盤にはAWSのAI向け専用チップであるTrainiumやNVIDIAのGPU、ネットワーク、ストレージ、基盤モデルのAPIサービスであるAmazon Bedrock、機械学習基盤のAmazon SageMakerが含まれるとされています。2026年12月2日の発表では、この工場内のAmazon BedrockでAnthropicのClaudeとOpenAIのモデルを実行できることが明示されました。

### 主な特徴

公開資料に記載されているAWS AI Factoriesの特徴は次のとおりです。

- **設置場所と役割分担**: 設置場所は顧客が所有するデータセンター、またはコロケーション（外部データセンターの貸出区画）です。顧客は建屋と電力を提供し、AWSがその施設内のAI基盤を構築・運用します。
- **施設内での推論とデータ処理**: AWS What's Newは、推論は顧客自身のデータセンター内で行うと記載しています。プロンプトと入出力の所在について、Anthropicはオンプレミスに残ると述べ、About AmazonとOpenAIは顧客のセキュリティ境界内で処理すると説明しています。
- **リージョンと同じAPIと呼び出し入口**: モデルの呼び出し方はリージョンのAmazon Bedrockと同じAPIであると各社が記載しています。管理の入口は**親リージョン**（工場を紐づけて管理する、顧客が選んだAWSリージョン）のコンソールとAPIであり、管理者が許可したアカウントからは他のアベイラビリティゾーン（AZ）と並んで見えます。
- **ネットワーク接続**: 工場はAWSの各拠点間を結ぶAWS Global Networkで親リージョンへ接続され、そのリージョンで動くDynamoDBやAuroraなど大多数のAWSサービスへ到達できます。同じ施設内には専用接続サービスであるAWS Direct Connectの接続点も置かれ、公衆インターネットを経由せずに構内網から工場へ接続できます。
- **複数アカウント・複数組織での共有**: 複数のAWSアカウントでの利用に加え、信頼できるコミュニティによる複数組織での共有にも対応しています。共有時もテナント分離とアクセス制御を保つとFAQに記載されています。
- **構築期間と料金体系**: 構築期間は、データセンターが準備できてAWSへ引き渡されてからおよそ3か月から6か月です（構成の複雑さと部品の入手性に依存します）。インフラ料金は、場所・規模・アクセラレータ・サービス・既存設備を確認する初期評価のあとに個別見積で提示されます。モデルの商用条件はインフラとは別に、Anthropic・OpenAIまたはアカウントチームへ問い合わせる形とFAQに記載されています。
- **対象モデルと周辺ツール**: ClaudeについてはOpus、Sonnet、Haikuの名前が挙げられており、別のモデル系統であるFable（Claude Fable 5、5.1、5.2など）は地理によって提供条件が異なります。新しいClaudeモデルはAWSリージョンで提供されたタイミングで工場でも提供されるとAnthropicが述べています。OpenAIについては工場の節で「OpenAIのモデル」と記載されています。また、Anthropicの開発・業務支援ツールであるClaude Code、Claude Cowork、チャットは、Bedrock経由のClaudeを使う設定にすることで推論先を工場にできます。
- **SLAとデータ保護方針**: 工場内のAWSサービスはサービスごとのSLA（サービスレベル合意）の対象です。また、TrainiumとNVIDIAのGPUについては、AWSの運用者やモデル提供者を含む誰も顧客データへアクセスできないようにする設計方針として**Zero Operator Access**が説明されており、AWSも第三者のモデル提供者も顧客データをモデルの学習に使わないとFAQに記載されています。

### 構成と主体の関係

公開資料が描く各主体と接続の関係は次のとおりです。

```mermaid
flowchart TB
  customer["顧客"]
  facility["施設"]
  factory["工場"]
  aws["AWS"]
  anthropic["Anthropic"]
  openai["OpenAI"]
  parent["親リージョン"]
  customer -->|"建屋と電力を出す"| facility
  facility -->|"中に工場を置く"| factory
  aws -->|"基盤を構築し運用する"| factory
  anthropic -->|"Claude を提供する"| factory
  openai -->|"モデルを提供する"| factory
  parent -->|"コンソールと API を見せる"| factory
  factory -->|"Global Network でつなぐ"| parent
```

顧客、AWS、Anthropic、OpenAIはそれぞれ別の主体です。施設は顧客側にあり、その中の工場装置はAWSが運用します。管理の入口は親リージョン側に置かれ、推論処理は工場側で行われます。モデルを提供する主体はAnthropicとOpenAIであり、建屋を提供する顧客や基盤を運用するAWSとは分かれています。

## 注意点

AWS AI Factoriesに関する報道や複数の公開資料を読み比べる際には、提供ステータス・データ境界・データ保持規則・モデル寿命・運用範囲の記述に注意が必要です。

### 報道と一次資料におけるステータス・製品名の違い

二次報道と一次資料の間で、提供ステータスを示す語と対象製品名にずれがあります。

- **プレビュー表記のずれ**: Publickey（2026年12月4日）は、このモデル提供を「プレビュー」と報じ、見出しに「ChatGPT」と記載しています。しかし、一次資料で「プレビュー」と明記されているのは、別のマネージドエージェント機能であるClaude Managed Agents for Amazon BedrockとAmazon Bedrock Managed Agentsです。工場内のClaudeおよびOpenAIモデルの提供について一次資料が使っている語は「available」「now available」であり、「プレビュー」とも「一般提供（GA）」とも明記されていません。
- **対象製品の切り分け**: ChatGPT Enterpriseは2026年11月9日にAWS Marketplace向けに別途発表された製品であり、OpenAIはこれをAmazon Bedrock上のOpenAIモデルを補完するものと位置づけています。工場の節が名指ししているのはBedrock上のOpenAIモデルであり、ChatGPTの画面やChatGPT Enterpriseが顧客施設内で動くとは記載されていません。同じOpenAIの発表記事の別の節で扱われているDaybreakやGPT-6 Cyber（後述のとおりリージョン文書でデータ保持が必須とされるモデル）も、工場の節で名指しされている対象ではありません。

### 「機密情報が外へ出ない」の適用範囲と未確認事項

Gigazine（2026年12月3日）は「機密情報を外部に送信することなく」と報じていますが、一次資料の記述はそれより限定的です。

一次資料が明言しているのは、推論を顧客のデータセンター内の装置で行い、プロンプトと入出力をその施設またはセキュリティ境界の中で処理するという点までです。ログ、管理API、不正利用（abuse）判定用のコピーまで施設内に残るとは書かれていません。

また、FAQでは管理の入口を親リージョンのコンソールとAPIとし、工場を親リージョンへAWS Global Networkで接続する構成が示されています。構内のAWS Direct Connectも公衆インターネットを経由しない接続手段であり、施設を外部から完全に切り離す約束としては書かれていません。親リージョンとの接続が切れたときに推論が継続するかどうかも、公開ページには記載がありません。CloudWatchはリージョン側で使えるサービスの例に挙げられていますが、工場のテレメトリがリージョンのCloudWatchへ送信されるかどうかも明記されていません。さらに、信頼できるコミュニティによる複数組織での共有利用ではテナント分離とアクセス制御を保つとされていますが、物理的に他組織と分離されるとは記載されていません。

### 顧客事例の読み方

公開資料に登場する企業名は、いずれも稼働済みの導入実績件数としては読めません。

- About Amazonの見出しは「looking to（検討・予定）」であり、Petrobrasの引用は「exploring（模索中）」です。一方、製品ページのPetrobrasの引用は、自社データセンターへクラウドの利点を持ち込めるという現在形で記載されています。
- Forlexの引用は「a natural next step（自然な次の一歩）」、Akbankの引用は「significant potential（大きな可能性）」です。
- 製品ページのHUMAINは、AWSが建設しているAI factoryとして建設中と記載されています。

### 学習不使用と契約終了時のデータ消去は別問題

FAQには、AWSも第三者のモデル提供者も顧客データをモデルの学習に使わないと記載されています。しかし、契約終了時の装置撤去、モデルの重みの削除、消去証明の出し方を書いた記述はFAQやWhat's Newに見当たりません。推論ログや管理ログの保管場所も工場の公式文書からは特定できず、AWSの既存オンプレミス向けサービスであるAWS Outpostsの期限終了手順を工場へ転用できるとする根拠も公開資料にはありません。

### リージョン版Bedrockのデータ保持規則・モデル寿命の適用有無

リージョンのAmazon Bedrockユーザーガイドには、不正利用検知（abuse detection）に伴うデータ保持やモデル寿命に関する規則がありますが、これらの文書はAWS AI Factoriesを名指ししていません。工場内の推論に同じ規則が適用されるか、除外されるかは公開資料から確認できません。

リージョン向け文書に記載されている主な規則は次のとおりです。

- **トラフィック保持と人間レビュー**: OpenAIモデルのうちOSS系の例外4種を除き、分類器がフラグを立てたトラフィックを最大30日保持します。GPT-6 Cyberは保持が必須で、ゼロデータ保持は使えません。Claude Fable 5、5.1、5.2は全トラフィックを最大30日保持し、フラグされたトラフィックはAWSによる人間レビューの対象になりえます。レビュー場所は米国処理分が米国、EU処理分がEUとされ、複数リージョンをまたぐグローバルなCross-Region Inference Profileで処理されたフラグ分も米国でレビューされると書かれています（顧客データセンターはレビュー場所に挙がっていません）。
- **顧客レビュー向けプログラム（EFS・EDC）とアクセス停止**: 未加入時のレビュー主体はAWSですが、リージョン文書に記載された顧客レビュー向けの専用プログラム（文書上はEFS・EDCと表記。ストレージサービスのAmazon EFSとは別）に加入すると、フラグされたトラフィックのレビューは顧客が行いAWSのレビュアーは閲覧しないとされています。保持先は既定がAmazon管理のストレージ（リージョン単位の設定）で、EFS加入時は顧客のS3、EDC加入時はAmazon管理のストレージとなります。違反の疑いがある場合はAWSがモデルまたはBedrockへのアクセスを停止しうると記載されています。また、Anthropicは安全対策プログラムであるEnterprise Frontier Safeguardsがパブリックベータで工場でも使えるようになると書いていますが、有効化時の保持先は工場の記事に記載がありません。
- **モデル寿命（Active / Legacy / EOL）**: 2026年9月7日以降にリージョンのBedrockで提供されたモデルは、通常提供のActive、移行期間のLegacy（ほとんどのモデルは6か月、一部は45日）、提供終了のEOLの段階をたどります。Legacy期間中は15日間操作がないとアクセスを失う可能性があり、EOL後は提供者との個別取り決めがある場合を除き全リージョンから除去されます（移行は自動ではありません）。Anthropicはリージョンで出た新モデルが工場でも出るという「出現側」のみ書いており、工場で稼働中の版を誰が上げ、誰が止めるかは未記載です。

### 設計主張と文書間の記述のずれ

一次資料の間でも、実装の根拠や運用範囲・仕様の記述に複数のずれがあります。

- **Zero Operator Accessの根拠**: Zero Operator AccessはWhat's NewとAbout Amazonの設計主張です。EC2のセキュリティ基盤であるAWS Nitroシステムの設計白皮書は、EC2ホストへの運用者ログイン禁止と限定された管理APIについて述べていますが、工場のTrainiumとGPUに同制限が実装済みであることの証明にはなりません。第三者による検証も公開情報では確認できません。
- **運用範囲と要員条件のずれ**: Anthropicは「AWSが顧客のデータセンターを配置し運用する」と書き、冷却も顧客提供に含めています。一方、FAQとAbout Amazonは「顧客の施設の中の工場をAWSが配置し運用する」とより狭い範囲で記載しています。また、オペレーターの国籍とセキュリティクリアランスを顧客とAWSが共同で決めるという記述はAnthropicの記事にありますが、AWSのFAQには見当たりません。
- **アクセラレータ型番の不一致**: FAQではTrn3 UltraServers、Trn4 UltraServers、P6-B300、P7-Rubin、P6e-GB200、P6e-GB300、P7-VeraRubinが挙げられていますが、製品ページではTrainium2、Trainium3、NVIDIA B200、GB200、およびupcomingとしてB300とGB300が挙げられており、一覧が一致していません。
- **モデル契約の優先関係**: 現行FAQと2025年12月2日のWhat's Newには「モデル提供者との個別契約なしに基盤モデルへアクセスできる」という記述が残る一方、同じFAQのモデル価格の項目には「商用条件についてAnthropicまたはOpenAIへ直接連絡する」と書かれています。工場のClaude・OpenAIモデルでどちらが優先されるかは明記されていません。
- **リンク先の不一致**: FAQが推論基盤の名称として挙げる「Bedrock distributed inference engine」の説明リンク先ページには、2026年12月4日時点でAI Factoriesもdistributed inference engineも記載されていません。

## リージョンのBedrock・ChatGPT Enterpriseとの違い

公開一次資料から確実に言えることと、公開資料だけでは根拠にできないことを切り分けると、検討の軸が明確になります。

一次資料で裏付けられるのは、「顧客施設内の装置でClaudeとOpenAIのモデルを推論し、プロンプトと入出力も施設内またはセキュリティ境界内で処理する」という提供形態の主張、顧客が建屋と電力を出す役割分担、および顧客データを学習に使わない方針までです。一方で、ログ・管理API・abuse判定用コピーまで施設外へ出ないことや、モデルの更新・停止・撤去の主体が顧客に移ることは、公開資料だけでは根拠にできません。

なお、自前のGPUにClaudeやOpenAIのクローズドな重みを直接配置する形態は公開資料に記載がないため、実務上の比較対象は次の3つになります。

| 基準 | リージョンのBedrock | 工場のBedrock（AWS AI Factories） | AWS MarketplaceのChatGPT Enterprise |
|---|---|---|---|
| 推論の場所 | 選んだAWSリージョン | 顧客施設内（プロンプトと入出力も境界内と各社が記載） | 工場の節には記載なし（2026年11月9日の別発表） |
| 製品 | ClaudeとOpenAIのモデルAPI | 同じAPIと各社が記載（工場に入るOpenAIのモデルIDは未掲載） | ChatGPT Enterprise（Bedrock上のモデルを補完する製品） |
| 管理の入口 | そのリージョンのコンソールとAPI | 親リージョンのコンソールとAPI（AZと並んで表示） | 工場文書には手順の記載なし |
| 顧客が出すもの | リージョンのアカウント | 建屋と電力（冷却を明記するのはAnthropicのみ） | 工場の設備は不要 |
| 終了時の消去 | リージョンのモデル寿命文書あり（工場の記載なし） | FAQとWhat's Newに撤去・消去手順の記載なし | 工場の撤去手順は対象外 |
| ステータスの語 | モデルごとのBedrock提供 | available（一般提供ともプレビューとも未記載） | 工場のモデル提供とは別扱い |
| 向く条件 | リージョンへデータを出せる | 施設内推論の一次主張の範囲に要件が収まる | チャット製品をMarketplaceで購入したい |

工場のBedrockがリージョン版と異なるのは、推論とプロンプト・入出力の処理を顧客施設内で行う点です。管理の入口、リージョン側サービスへの接続、新モデルの出現追随はリージョン側に残る構造になっています。ChatGPT Enterpriseは工場の代替ではなく、別の購入形態です。

## 発注前に文書で確認すべき15項目と採用判断の基準

2026年12月2日の発表内容だけを根拠にAWS AI Factoriesを採用することはできません。公開資料には運用・契約・データ境界に関する欠落が残っているため、検討を進める場合は次の15項目を発注仕様の独立した項目として置き、文書での回答を求める必要があります。

### 発注仕様に含めるべき15の確認項目

1. **承認地理とモデル制約**: 承認された地理の一覧と、Claude Fable系モデルを配置できない条件は何か。
2. **回線断時の挙動とネットワーク分界**: 親リージョンとの接続が切れたときに推論は継続するか。AWS Direct Connectの接続点は必須か。構内網との責任分界点はどこか。
3. **契約終了時の撤去と消去**: 契約終了時に装置・モデルの重み・ログのどれが残るか。誰が消去し、消去の証明として何が提供されるか。
4. **バージョン管理とモデル寿命**: 稼働中のモデル版を上げる主体は誰か。版の固定は可能か。セキュリティ修正はどう扱うか。リージョン版のLegacy期間（6か月・45日）、15日無操作でのアクセス失効、EOL後の除去が工場にも適用されるか。
5. **ログと管理通信の保管場所**: 推論ログと管理ログの保管場所と国はどこか。CloudWatch、請求情報、管理APIの通信は親リージョンへ出るか。
6. **データ保持と人間レビューの適用**: リージョン文書にある最大30日保持、Fableの全トラフィック保持と人間レビュー、GPT-6 Cyberの保持必須は工場の推論に適用されるか。適用される場合の保管国と、人間レビューを行う要員の所在国はどこか。
7. **OpenAIモデルの具体範囲**: 工場に入るOpenAIの実体はBedrock上のどのモデルIDか。ChatGPT、ChatGPT Enterprise、および同発表記事の別節で言及されたDaybreakやGPT-6 Cyberは含まない前提でよいか。
8. **正式な提供ステータス**: 工場のモデル提供にプレビューか一般提供かという正式な区分はあるか。Claude Managed Agentsのプレビューとは別扱いか。
9. **SLAの版と稼働率**: 適用されるSLAの版と、数値としての稼働率目標は何か（FAQには稼働率の数値がない）。
10. **クォータ（RPM・TPM）**: 1分あたりのリクエスト数（RPM）とトークン数（TPM）の上限はいくらか。親リージョンのクォータを共有するか。
11. **発注対象のアクセラレータ型番**: 実際に発注するアクセラレータの型番は、FAQの列挙と製品ページの列挙のどちらを正とするか。
12. **オペレーターの国籍・クリアランス**: オペレーターの国籍とセキュリティクリアランスは誰と誰の契約で決まり、顧客に拒否権はあるか。
13. **インフラとモデルの契約構造**: インフラ契約とモデルの商用条件は別契約か。現行FAQに残る「個別契約なし」と「提供者へ直接連絡」のどちらが優先されるか。
14. **構築期間の起算点**: およそ3か月から6か月とされる構築期間の起算は、施設引き渡しのどの時点か。
15. **API互換の範囲**: リージョン版と「同じAPI」の範囲はどこまでか（ホスト、署名方式、モデルID、ストリーミング、バッチ処理を含むか）。

### 採用判断の基準

上記の15項目を仕様書に並べるだけでは、更新・停止・撤去の主体が顧客へ移るわけではありません。また、OpenAIの記事にある共同のforward deployed engineering（顧客のAWS環境で協働し、終了後も成果物が顧客のAWSアカウントで動き続けるという記述）は、人の派遣と成果物に関する説明であり、工場の装置や重みの撤去手順とは切り分けて確認する必要があります。推論の所在、親リージョンに残る管理・接続、人の派遣はそれぞれ別の表で管理してください。

文書での回答が次の3条件をすべて満たしたときだけ、施設内推論の主張を自社の要件と突き合わせて採用を検討します。

1. **閉域要件との一致**: 承認地理と、親リージョンとの接続断時の推論継続可否が、自社の閉域要件と一致していること。
2. **終了時契約の明文化**: 終了時に残る装置・重み・ログの扱い、消去主体、消去証明が、工場向けの契約文として提示されていること。
3. **工場向け運用規則の明記**: 版の更新主体、停止主体、ログの保管国、abuse判定用コピーの工場への適用有無が、リージョン向け文書の転記ではなく工場向けの仕様として書かれていること。

これら3条件のうち1つでも欠けている間は、AWS AI Factoriesの採用を見送り、要件の置き場所に応じてリージョンのAmazon BedrockかAWS MarketplaceのChatGPT Enterpriseを選択します。モデルの精度比較は、この配置と統制の判断を済ませた後に置くべきです。

## まとめ

AWS AI Factoriesは、顧客が用意した建屋と電力の中にAWSがAI基盤を構築・運用し、その上のAmazon BedrockでClaudeやOpenAIのモデルを施設内推論できる仕組みです。プロンプトと入出力を顧客のセキュリティ境界内で処理できる点がリージョン版との違いですが、管理の入口やネットワーク接続は親リージョン側に残り、ログの保管場所・abuse判定用コピーの扱い・モデル寿命の適用・契約終了時の消去手順などは公開資料だけでは確認できません。

導入を検討する際は、発表内容だけで判断せず、閉域性・終了時の消去・運用主体と保持規則に関する15項目を発注仕様として切り出し、工場向けの文書回答が揃ってから要件と突き合わせることが現実的な進め方です。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

### 一次資料

- [AWS What's New: AWS AI Factories now offers frontier models from Anthropic and OpenAI on premises (2026-12-02)](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/)
- [AWS What's New: AWS AI Factories (2025-12-02)](https://aws.amazon.com/about-aws/whats-new/2025/12/aws-ai-factories/)
- [AWS AI Factories FAQ](https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/)
- [AWS AI Factories 製品ページ](https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/)
- [About Amazon: AWS and Anthropic (2026-12-02)](https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents)
- [About Amazon: AWS and OpenAI (2026-12-01 / Updated 2026-12-02)](https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai)
- [Anthropic: Run Claude on-premises via AWS AI Factories (2026-12-02)](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories)
- [OpenAI: OpenAI and AWS re:Invent 2026 (2026-12-01)](https://openai.com/index/openai-aws-reinvent-2026/)
- [OpenAI: ChatGPT Enterprise on AWS Marketplace (2026-11-09)](https://openai.com/index/chatgpt-enterprise-aws-marketplace/)
- [Amazon Bedrock User Guide: Abuse detection](https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html)
- [Amazon Bedrock User Guide: Data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)
- [Amazon Bedrock User Guide: Model lifecycle](https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html)
- [Amazon Bedrock User Guide: Automated review and human review](https://docs.aws.amazon.com/bedrock/latest/userguide/automated-review-human-review.html)
- [Amazon Bedrock User Guide: Models endpoint availability（FAQのdistributed inference engineリンク先）](https://docs.aws.amazon.com/bedrock/latest/userguide/models-endpoint-availability.html)
- [AWS Whitepaper: Security Design of the AWS Nitro System - No AWS Operator Access](https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/no-aws-operator-access.md)

### 二次資料

- [Publickey: AWS AI Factoriesが顧客データセンターでClaudeとOpenAIモデルの実行に対応 (2026-12-04)](https://www.publickey1.jp/blog/26/aws_ai_factoriesclaudeopenai_chatgpt.html)
- [Gigazine (2026-12-03)](https://gigazine.net/news/20261203-anthropic-openai-aws-ai-factories/)
- [DevelopersIO (2026-12-03)](https://dev.classmethod.jp/articles/aws-ai-factories-claude-openai-on-premises/)
