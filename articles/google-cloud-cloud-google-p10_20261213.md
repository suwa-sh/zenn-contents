---
title: "機械速度のアカウント乗っ取りに備えるGoogle Cloudの防御手順と制御範囲"
emoji: "🔒"
type: "tech"
topics: ["GoogleCloud", "Security", "IAM", "CloudSecurity", "AIAgent"]
published: false
---

Google CloudのCISOであるChris Betz氏は2026年12月12日、クラウドとSaaSのアカウント乗っ取りに対して機械速度の操作を前提とした防御手順を整理した公式ブログを公開しました。本記事では、この公式ブログと関連するGoogle Cloud公式ドキュメント、および同ブログが参照するCloud Threat Horizons Report H1 2026にもとづき、提示された防御手順の全体像、各制御の到達範囲と注意点、そして人間の承認ゲートや開発環境・AIエージェントの資格情報分離をどう設計すべきかを整理します。

![記事の全体像](/images/google-cloud-cloud-google-p10_20261213/overview.png)
*この記事の全体像。以下、順に解説します。*

## 機械速度のアカウント乗っ取りに対するGoogle Cloudの防御手順とは

[2026年12月12日のGoogle Cloud公式ブログ](https://cloud.google.com/blog/products/identity-security/practical-steps-to-harden-your-cloud-against-machine-speed-account-takeover/)は、攻撃者がスクリプトやエージェントを使って人間の対応速度を上回るスピードで操作する状況を前提に、防御手順を体系化した記事です。手順は、Google Cloudが段階的なセキュリティ基盤の成熟度を示す枠組みである**Google Cloud Minimum Viable Secure Platform（GCMVSP）**に沿ってBasicとIntermediateの2段階に分かれ、次の4つの侵入・侵害の入口を起点に制御を対応づけています。

1. 第三者が持つ長寿命の資格情報
2. 長寿命で権限の広い鍵
3. 開発環境からの漏えい
4. シークレットストアの侵害と、エージェントを使う攻撃

また、侵害が発生した際の封じ込め手順としては、侵害された資格情報への対応プレイブックに従うことを共通前提としています。具体的には、調査中はアカウントや鍵を削除せず無効化にとどめ、プロジェクトも削除しません。加えて、鍵以外の残留経路として、スケジューラ、ビルドトリガー、起動スクリプト、SSHメタデータ、Cloud Storage互換アクセス等に使われるHMAC鍵、バケットACL、Google Workspaceの委任設定、OAuth、フェデレーションプール、ログフィルタまで確認する方針が示されています。

### 4つの入口と対応する制御

4つの入口それぞれに対して、ブログと関連公式ドキュメントでは以下の制御が置かれています。

#### 1. 第三者が持つ長寿命の資格情報

- **Workload Identity Federation（WIF）**: 長寿命の静的鍵を発行せず、外部IDプロバイダ（IdP）などの資格情報からGoogle Cloudの短寿命トークンを得る仕組みです。接続先のプロバイダと、受け入れる外部IDを絞る属性条件を固定します。
- **CIの第三者アクションの固定**: CIワークフローで参照する第三者アクションをタグではなく不変のコミットSHAに固定します。
- **Security Token Service（STS）の監査**: フェデレーション等で短寿命トークンを発行するSTSの呼び出しを、データアクセスやトークン交換を記録する**Data Access監査ログ**で追跡します。
- **ドメイン制限の共有（Domain Restricted Sharing）**: IAM権限を付与できるドメインを制限する組織ポリシーです。グループを指定した場合はグループ自体のドメインを見る仕様であり、メンバー個人のドメインまでは検査しません。
- **外部IdP側での多要素認証**: 外部IdPでフェデレーションしている環境では、フィッシングに耐える多要素認証を上流のIdP側で強制することが顧客側の責任として挙げられています。

#### 2. 長寿命で権限の広い鍵

Google Cloudの**組織ポリシー（Organization Policy）**は、組織・フォルダ・プロジェクト単位でリソースやIAMの使い方を制約する機能です。サービスアカウント鍵に対しては以下の制約が対応づけられています。

- **鍵の作成・アップロード停止とベースライン適用**: 2024年5月3日以降に作成された組織（および2024年2月〜4月の一部組織）では、サービスアカウント鍵の作成・アップロードの無効化と、サービス有効化時に自動生成される**デフォルトサービスアカウント**へのEditorロール自動付与の停止が、セキュリティベースラインとして既定で適用されます。
- **デフォルトサービスアカウントの強い権限の抑制**: `iam.managed.preventPrivilegedBasicRolesForDefaultServiceAccounts`は、デフォルトサービスアカウントへの基本ロール（プロジェクト全体に広い権限を持つOwnerとEditor）の付与を、作成時の自動付与とその後の手動付与の両方で止めます。従来の`iam.automaticIamGrantsForDefaultServiceAccounts`は作成時のEditor自動付与だけを止める制約です。一方、サービスアカウントの作成自体を止める`iam.disableServiceAccountCreation`を強制すると、Compute Engine、GKE、App Engine、Dataflowの有効化がデフォルトサービスアカウントの自動作成に失敗して止まる場合があり、鍵の作成を止める制約とは役割が異なります。
- **鍵の有効期限**: `constraints/iam.serviceAccountKeyExpiryHours`は新しく作る鍵に有効期限を課す制約で、許容値は1時間、8時間、24時間、168時間、336時間、720時間、1440時間、2160時間（90日）です。既存の鍵は既定で期限を持たず、この制約は新規作成の鍵が対象です。親ポリシーとはマージできず置き換えまたは継承となり、設定によって既存処理が停止し得る点も公式ドキュメントで注意されています。
- **露出した鍵への自動応答**: `iam.serviceAccountKeyExposureResponse`は、公開リポジトリ等で露出した鍵への応答を定める制約で、2024年6月16日以降は未設定でも`DISABLE_KEY`（自動無効化）が既定です。監視対象は長寿命のサービスアカウント鍵とサービスアカウントに紐づくAPIキーですが、Google Cloudは検出自体を保証していません。
- **サービスアカウント紐づきAPIキーの作成制限**: `iam.managed.disableServiceAccountApiKeyCreation`はサービスアカウントに束ねたAPIキーの作成を制限します。強制時の既定ではGemini API（`generativelanguage.googleapis.com`）の作成が許可されます。
- **アクセストークンの寿命とクロスプロジェクト利用**: サービスアカウントのOAuthアクセストークンの既定最大寿命は1時間（3600秒）です。`constraints/iam.allowServiceAccountCredentialLifetimeExtension`を使うと列挙したサービスアカウントのみ12時間（43200秒）まで延長できますが、gcloud CLIからはこの寿命を指定できません。また、`iam.disableCrossProjectServiceAccountUsage`は、あるプロジェクトのサービスアカウントを別プロジェクトのリソースへアタッチすることを止める制約です。

#### 3. 開発環境からの漏えい

- **Application Default Credentials（ADC）**: ローカル開発環境やアプリがGoogle Cloud APIを呼ぶ際に自動で資格情報を参照する仕組みです。`gcloud auth application-default login`を実行すると、`$HOME/.config/gcloud/application_default_credentials.json`にアクセストークンを再発行するための更新用トークン（OAuth refresh token）を含む平文JSONが書き出されます。ADCとgcloud CLIの資格情報は別のストアとして管理されます。
- **Device Bound Session Credentials（DBSC）**: Cookie窃取によるなりすましを防ぐため、ブラウザの認証セッションを端末へ暗号的に束ねる仕組みです。[2025年7月のGoogle Cloud CISOブログ](https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-adding-new-layered-protections-to-2fa)でWorkspace顧客への導入が推奨されています。一方、2026年12月12日のブログでは、DBSCはgcloud CLIのOAuth refresh tokenとローカルの平文ADCは覆わないと明記されています。
- **ユーザーセッション長の制限**: アクセス条件を定義する**Access Context Manager**では、ユーザーセッション長を0、または1時間以上24時間以下（上限24時間）で設定できます。再認証方法は`LOGIN`、`PASSWORD`、`SECURITY_KEY`から選び、アプリ別セッション設定の対象名として例に挙がるGoogle Cloud SDKも対象に含められます。公式ドキュメントには、2023年からコンソールとGoogle Cloud SDKに16時間の既定を入れ始めた旨と、2026年6月から一部の組織に16時間の既定が入った旨の双方が記載されています。2026年6月以降に適用された組織では管理コンソールに既定が表示されず、上書きはAccess Context Manager APIで行います。`sessionLength`を`0s`、`sessionLengthEnabled`を`false`にすると制限を外せます。なお、従業員などの外部IdPアカウントを連携する**Workforce Identity Federation**の延長セッション上限は90日です。

#### 4. シークレットストアの侵害とエージェントを使う攻撃

- **エージェント専用の最小権限ID**: コーディングエージェント、AIエージェントから外部ツールへ接続する**MCPサーバ**、デプロイされたエージェントには、専用の最小権限IDを割り当てます。開発者のローカルADCや`roles/editor`は渡しません。
- **高影響操作の直前承認と鍵レス経路**: エージェントがIAM、課金、破壊的操作を行う直前には明示的な人間の承認を要求します。長寿命の鍵を置かないエージェント実行経路の例として、ブログではGoogle Cloudのエージェント向け基盤（Agent RegistryのSPIFFE、Agent Gateway、Model Armor）が挙げられています。
- **Privileged Access Manager（PAM）**: 常設の管理者権限の代わりに、選んだプリンシパルへ期間付きのロールを一時的に昇格・付与する機能です。対象リソースはプロジェクト、フォルダ、組織で、事前定義ロール、カスタムロール、Admin / Writer / Readerロールに対応します（Owner、Editor、Viewerの基本ロールは対象外）。承認が必要な申請は、24時間以内または予定有効化時刻までに承認・拒否されないと期限切れになります。緊急アクセスは承認を待たずに権限を渡す用途として用意されています。承認者としてサービスアカウントやエージェントIDを指定する機能と、多段承認（最大2段、各段の要求承認数は最大5）はいずれもPreview機能です。エンタイトルメント（一時付与の条件定義）で列挙できる承認者は各段最大20、付与期間の上限は7日（168時間）です。

### 費用・モデル制御と検知・周辺動向

#### 費用とモデルの制御

- **spend cap**: 月次予算の100%を総額の定価見積（割引とクレジットを除く）が超えたときに、指定した1プロジェクト・1サービスの新規利用をその予算期間の終わりまで停止する課金制御です。対象は次の4サービスに限られます。

| サービス | API | SKU（課金識別子） |
|---|---|---|
| Gemini API | `generativelanguage.googleapis.com` | AEFD-7695-64FA |
| Gemini Enterprise Agent Platform（旧Vertex AI） | `aiplatform.googleapis.com` | C7E2-9256-1C43 |
| Cloud Run | `run.googleapis.com` | 152E-C115-5142 |
| Cloud Run functions | `cloudfunctions.googleapis.com` | 29E7-DA93-CA13 |

spend capの設定権限は`billing.budgets.configureSpendCap`またはプロジェクト単位の`billing.resourcebudgets.configureSpendCap`です。翌予算期間に自動解除され、手動解除後のサービス復帰には最大1時間かかる場合があります。通知のみの予算をspend capへ変換することはできず作り直しが必要で、強制中の編集・削除も先に手動解除が要ります。一方、Cloud Billingの**異常検知**はメールやPub/Subで調査を促す通知機能であり、利用を自動停止する仕組みではありません。

- **モデルとAPIのアクセス制限**: `vertexai.allowedModels`は、Vertex AI（Gemini Enterprise Agent Platform）上のモデルカタログである**Model Garden**のモデル操作を、組織・フォルダ・プロジェクトの全プリンシパルに対して許可リストで制限する制約です（未設定の既定は全許可）。一方、`gcp.restrictServiceUsage`は対象内リソースへのAPI実行時アクセスを制限する制約で、ポリシー更新後に結果整合性（eventual consistency、反映までわずかな時間差が生じ得る性質）で適用されます。IAM、Cloud Logging、Cloud Monitoringはこの制約の対象外です。

#### 脅威検知と周辺プラットフォームの動向

- **Security Command Center（SCC）**: Google Cloudの脅威検知・セキュリティ管理サービスです。ログから脅威を検知する**Event Threat Detection**はPremiumとEnterpriseのtierに含まれ、StandardとStandard-legacyには含まれません。Event Threat Detectionの休眠ルールは、180日を超えて非活動だった利用者が管理する（user-managed）サービスアカウントが操作したケースを検知します。重要操作を検知する**Sensitive Actions**と、漏えい資格情報や暗号資産マイニング等を検知する**Anomaly Detection**（組織単位で有効化）は4つのtierすべてに含まれます。コンプライアンス統制を扱う**Compliance Manager**はStandardでは限定機能です。なお、Enterprise tierは2027年5月21日に終了し、それ以降はPremiumへ移行する予定です。
- **Google WorkspaceのAIエージェント経路変更**: [2026年11月25日のGoogle Workspace公式ブログ](https://workspace.google.com/blog/product-announcements/built-for-trust-and-control-new-ai-agent-protections-and-developer-tools-in-google-workspace)では、AIエージェントやその実行基盤（ハーネス）が従来のREST APIではなくWorkspaceのMCPまたはCLIを使うよう技術的に強制する開始日を2027年2月1日と案内しています。
- **他プラットフォームの同時期動向**: 同じ週の別ベンダー動向として、[Vercelのchangelog（2026年12月11日公開）](https://vercel.com/changelog/two-factor-authentication-required-for-all-vercel-accounts-by-january-20-2027)は2027年1月20日から全アカウントに二要素認証を必須化すると発表しています（Enterpriseから段階導入）。Vercelの二要素認証ドキュメントでは、パスキーを使っていてもauthenticator appが必要とされています。

### 資格情報と制御の全体像

4つの入口と、それぞれに届く主な制御の対応関係は次のとおりです。

```mermaid
flowchart TD
  entry["2026-12-12の4つの入口"] --> thirdParty["第三者の長寿命資格情報"]
  entry --> longKey["長寿命で広い鍵"]
  entry --> devLeak["開発環境の漏えい"]
  entry --> agentPath["シークレットストアと<br/>エージェント"]
  thirdParty --> wif["Workload Identity<br/>Federation"]
  longKey --> saPolicy["サービスアカウントの<br/>組織ポリシー"]
  saPolicy --> newOnly["新規の鍵と新規の設定"]
  longKey --> inventory["既存の鍵と既存の権限<br/>（棚卸し・無効化）"]
  devLeak --> browser["ブラウザのCookieとDBSC"]
  devLeak --> userSession["ユーザーセッション<br/>1時間から24時間"]
  devLeak --> adcStore["ADCの平文JSONと<br/>refresh token"]
  agentPath --> dedicatedId["専用の最小権限ID"]
  agentPath --> pamGate["PAMの一時昇格"]
  longKey --> spendCap["4 APIのspend cap"]
  longKey --> modelList["Model Gardenの<br/>許可リスト"]
  longKey --> restrictApi["restrictServiceUsageの<br/>実行時アクセス制限"]
```

## 注意点と読み違いやすいポイント

公式ブログと各製品ドキュメントを突き合わせると、適用範囲や数値の前提を読み違いやすい箇所がいくつもあります。設計判断の前に、次の境界を押さえておく必要があります。

### 統計数値の母集団と因果の扱い

ブログ冒頭で引用される「83%」と、後半で言及される「47.1%から27.2%への低下」は、同じ母集団ではありません。

- **83%の母集団**: [Cloud Threat Horizons Report H1 2026](https://cloud.google.com/security/report/resources/cloud-threat-horizons-report-h1-2026)のMandiantインシデント対応（IR）およびマネージド脅威検知（MTD）による2025年下半期（H2 2025）のデータで、プラットフォームを問わない主要クラウドとSaaS環境が対象です。インシデントの83%で初期アクセスにアイデンティティの問題が使われたと報告されています。同節が別に挙げる初期アクセスの傾向（音声フィッシング［ビッシング］17%、メールフィッシング12%、信頼された第三者関係21%、ソフトウェアサプライチェーン3%、盗まれた資格情報21%、悪意のある内部者7%［いずれもGoogle Cloud以外］、設定不備7%、脆弱性の悪用2%）は足して100%にする表ではなく、設定不備や脆弱性の悪用はアイデンティティ問題の構成要素ではありません。なお、クラウド関連インシデントでデータが標的だった割合は73%、即座の恐喝を伴わない静かなデータ窃取は45%、目的は恐喝28%、金融詐欺または収益10%、ランサムウェア3%、資源の転用5%と報告されています。
- **47.1%→27.2%の母集団**: 同レポート別節のGoogle Cloud固有の初期アクセス観測であり、「観測した活動の部分集合であり、全顧客を代表しない場合がある」と注記されています。件数は非公開です。弱い・欠ける資格情報はH1 2025の47.1%からH2 2025の27.2%へ下がった一方、同じ期間の最大区分は第三者ソフトウェアの44.5%（H1 2025は2.9%）です。設定不備は29.4%から21%、露出したUIまたはAPIは11.8%から4.9%、ソフトウェア脆弱性の中のリモートコード実行（RCE）は2.9%から13.6%（約5倍）と報告されています。レポート本文は低下要因を「potentially due to Google's secure-by-default strategy and enhanced credential protections」と評価にとどめており、対照実験で因果を証明した数値ではありません。

なお、同レポートが脆弱性の例として挙げるCVE-2025-55182は、米国CISAが2025年12月5日のアラート（最終改訂2025年12月9日）で悪用が確認された脆弱性カタログ（Known Exploited Vulnerabilities：KEV）へ「Meta React Server ComponentsのRCE」として追加した実在の事例ですが、本記事では影響バージョンや前提条件には踏み込みません。

### 組織ポリシーの遡及性と既定適用の範囲

- **「組織ポリシーは遡及しない」の主語**: 公式ドキュメントが遡及しないと明示しているのは、サービスアカウント利用制限ページの多くの制約です。新しく作る鍵や設定を止める仕組みであるため、既に発行済みの鍵や既に付与された広いロールは自動では閉じません。一方、`gcp.restrictServiceUsage`は対象内リソースの実行時アクセスに更新後eventual consistencyで効きます。ただし有効化済みのAPIフラグ自体を消すとは書かれておらず、IAM・Logging・Monitoringは対象外です。
- **セキュア・バイ・デフォルトの適用対象**: 鍵作成停止などの既定適用は2024年5月3日以降に作られた組織（および2024年2〜4月の一部組織）が対象であり、組織ポリシー管理者は制約を外せます。既存の全組織に自動で入っているわけではありません。

### 「短命セッション」とDBSCの境界

- **セッション長は一様ではない**: ユーザーセッション長の既定は1時間ではなく、公式ページでは2023年開始と2026年6月の一部組織への適用として16時間が記載されています。上限は24時間で、0を設定すれば制限を外せます。サービスアカウントのアクセストークンは既定1時間（延長で最大12時間）ですが、サービスアカウント鍵自体は期限を付けない限り無期限であり、期限制約の最長2160時間（90日）もセッション制御の代替にはなりません。
- **DBSCの除外範囲**: DBSCがgcloudのrefresh tokenとローカルの平文ADCを覆わないという点は、2026年12月12日のブログで明記されている除外です（2025年7月のDBSC解説ブログにはこの除外記載はありません）。

### 費用・モデル制御と検知の適用境界

- **spend capの対象外**: spend capは前述の4サービスかつ「1プロジェクト × 1サービス」単位のみが対象です。Compute EngineのGPU VM、フォルダ・組織・ラベル単位、複数プロジェクト・複数サービス横断、リセラー経由、サブスクリプション費用は対象外です。実行中のリクエストは完了して課金され得ますし、永続するcomputeやstorageの課金も止まりません。発動は即時ではなく、超過分は通常どおり請求されます。GPUの費用封じ込めには、ブログでもカスタムクォータが併記されています。
- **モデル許可リストの境界**: `vertexai.allowedModels`はModel Gardenの制約であり、Gemini Developer API（前出のspend cap表のGemini API、`generativelanguage.googleapis.com`）やモデルレジストリは含まれません。Gemini Developer APIの利用を止めたい場合は、`gcp.restrictServiceUsage`の対象に`generativelanguage.googleapis.com`を明示する別対応が必要です。
- **SCCのtier差と休眠ルールの対象外**: Event Threat Detectionと180日休眠ルールはPremiumとEnterpriseのみにあり、Standard系には含まれません。また、180日未満のuser-managedサービスアカウントや、利用者が管理する（user-managed）区分に当たらないサービスアカウントは休眠ルールの対象外です。

### 外部IdP連携・ブログ独自記述・期限の混同

- **外部IdP利用時のGoogle側二段階認証**: [Google Workspaceのヘルプ（表示更新2026年12月10日）](https://knowledge.workspace.google.com/admin/security/how-2-step-verification-works-with-third-party-idps)によると、第三者IdPと最上位組織のSSOでは既定でGoogleの二段階認証がSSO経由のサインインに掛かりませんが、スーパー管理者の管理者アカウントはSSOを使いません。また、サインイン時の追加確認（ログインチャレンジ）と二段階認証は、旧式のレガシーSSOプロファイルでは既定でバイパスされる一方、その他のSSOプロファイルでは既定で適用されます。「外部IdP利用者は常にGoogle側MFAが掛からない」と一律に読むのは広すぎます。
- **個別の製品ドキュメントで裏付けを確認できていないブログ記述**: 以下の項目は2026年12月12日の公式ブログに記載があるものの、個別の製品ドキュメント側では同一の数値や条件の裏付けを確認できていないため、実環境へ適用する前に各機能の現行仕様を確認する必要があります。
  - GCMVSPを「60コントロールの段階的ベースライン」とする件数表現と、大規模言語モデルの不正利用で高額課金を生む**LLMJacking**を「数時間で6桁の請求」とする被害規模の表現
  - `iam.disableCrossProjectServiceAccountUsage`（別プロジェクトのリソースへのアタッチ禁止）ではトークンのなりすまし自体は止められない点や、デフォルトサービスアカウント制約の対象外となるCloud Buildのレガシーサービスアカウント・基本ロール以外の管理者ロールの扱い
  - 緊急時アクセス用アカウント（**break-glass**）の推奨人数と自己回復の無効化、Google Workspaceの複数人承認（Multi-Party Approval）、Gemini Developer APIにおけるData Access監査ログの有無
  - なお、PAMで申請者自身が自分の申請を承認できない制約も、公式の概要・作成・申請ページでは明示が確認できないため、実際の運用設定で動作を確かめる必要があります。
- **他製品・未到来期限との混同**: Vercelの2027年1月20日は別製品の二要素認証必須化期限であり、認証因子もauthenticator appであって、ブログが勧めるフィッシング耐性の高い認証方式（FIDO2やTitan）と同じ強度ではありません。Google Cloudの手順の期限とは無関係です。また、Google WorkspaceのAIエージェント向けMCP/CLI技術的強制（2027年2月1日）も、2026年12月13日時点では未到来です。

## 人間の承認をどこに置くべきか

機械速度の攻撃に対して、人間の承認キューを「すでに盗まれた長寿命鍵の封じ込め」の主防御に置く設計は成り立ちません。2026年12月12日のブログ自身がチケット駆動の手動防御より攻撃が速い点を前提としており、PAMの未承認申請が24時間で期限切れになる仕様も待ち時間の上限を示すだけで、すでに手元にある盗まれた鍵の使用を止めるものではないためです。

### 主防御は「操作開始前に届く資格情報」の縮小

主防御として優先すべき対象は、操作が始まる前から手元にある資格情報の到達範囲を狭めることです。具体的には次の組み合わせになります。

- 既存の鍵と既存の広いロール（Editor / Owner）の棚卸し（公式では既存の権限・鍵を棚卸しするためのツールとして**Policy Analyzer**と**IAM Recommender**の利用を推奨しています）
- 新規のサービスアカウント鍵作成の停止
- サービスアカウントのアクセストークン寿命を1時間の既定に留める運用
- 特権操作に関わるユーザーセッションの短縮（1時間〜24時間の範囲）とGoogle Cloud SDKの対象化
- ローカルADCとgcloudのrefresh tokenを別ストアとして扱う管理
- 回復経路の堅牢化（フィッシングに耐える多要素認証、ヘルプデスク確認、自己回復を無効化したbreak-glass）

### 人間の承認を残す2つの門

人間の承認が機能するのは、次の2箇所です。

1. **新しい高影響権限の発行直前**: エージェントがIAM、課金、または破壊的操作の権限を新たに受け取る直前に人間の承認を置きます。これは盗まれたセッションの封じ込めではなく、高影響権限を発行するための門です。
2. **ヘルプデスクによるアカウント回復**: 長寿命鍵を減らしたあとの第二の門として置きます。Cloud Threat Horizons Report H1 2026の83%母集団でビッシング（17%）が初期アクセスの一角を占めているため、速度の主防御をヘルプデスクへ移すのではなく、回復時の本人確認を強固にする位置づけが妥当です。

PAMで承認ゲートを実装する場合は、「PAMを入れれば承認者が自動的に人間になる」と思い込まないことが重要です。Preview機能ではサービスアカウントやエージェントIDを承認者に設定でき、緊急アクセスは承認を待たずに権限を付与します。エンタイトルメント定義で**承認者の種別を人間に固定すること**、**高影響操作が緊急アクセスで承認なしに開かないこと**、そして**常設の`roles/editor`やOwnerを残したまま承認キューだけを置かないこと**を確認してください。

## 開発環境とエージェントの資格情報をどう分離するか

開発端末上のADCは、クラウド側のアカウント境界の外に平文のrefresh tokenとして存在するファイル（`$HOME/.config/gcloud/application_default_credentials.json`）です。このファイルがあれば`gcloud auth application-default print-access-token`でアクセストークンを取り出せます。gcloud CLIの資格情報ストアはADCとは別であり、2026年12月12日のブログの整理では、どちらもDBSCの保護範囲に含まれません。

この状態でコーディングエージェントやMCPサーバに開発者のローカルADCや`roles/editor`を渡すと、「開発環境の漏えい」と「シークレットストア・エージェント経路」が同一の資格情報で直結してしまいます。分離の原則は次の3点です。

- **エージェント専用の最小権限IDを割り当てる**: 開発者個人のADCやEditorロールを共有せず、エージェント・MCPサーバごとに必要な権限だけを持つ専用IDを分けます。
- **長寿命鍵とADC JSONをリポジトリや実行環境に置かない**: ソースコードや設定ファイルにサービスアカウント鍵やADCのJSONを残すと、分離の外側に無期限に近い資格情報が増えます。
- **Workspace連携経路の変化を見込む**: Google Workspaceをエージェントから操作する経路については、2027年2月1日から従来のREST APIではなくMCPまたはCLIの利用を技術的に強制する予定が予告されています（2026年12月13日時点では未到来）。コードに残る権限を棚卸しする際は、現行のREST利用と移行後のMCP/CLI経路の両方を視野に入れておくと手戻りを減らせます。

## 実務で着手する優先順序と設計チェックリスト

ここまで整理した制御と境界を踏まえ、実務で着手する順序を4段階にまとめます。

### 1. 資格情報と既存権限の棚卸し・制限

- 2024年5月3日より前に作成した組織を中心に、サービスアカウント鍵の作成・アップロード停止とデフォルトサービスアカウントへのEditor/Owner付与停止の適用状況を確認する。
- 組織ポリシーは既存の鍵や権限に遡及しないため、Policy AnalyzerとIAM Recommenderで既存鍵と既存の広いロールを棚卸しして無効化・縮小する。
- サービスアカウントのアクセストークンは1時間の既定を維持し、12時間延長は列挙したアカウントだけに限定する。
- Access Context Managerで特権操作のユーザーセッションを1時間〜24時間の範囲で短縮し、Google Cloud SDKを対象アプリに含める（`0`設定による無効化が残っていないかも確認する）。
- DBSCはブラウザのCookie窃取対策として導入し、ローカルADCやgcloud refresh tokenの代替とは見なさない。

### 2. 費用とモデル利用の暴走止め

- Gemini API、Gemini Enterprise Agent Platform、Cloud Run、Cloud Run functionsの4サービスについて、プロジェクト単位でspend capを設定する。
- Compute EngineのGPU VMなどspend cap対象外のリソースは、カスタムクォータで上限を設ける。
- Cloud Billingの異常検知は停止機能ではなく早期調査用の通知として残す。
- Model Gardenのモデル制限は`vertexai.allowedModels`で行い、Gemini Developer APIを制限する場合は`gcp.restrictServiceUsage`にサービス名を明示する（IAM等の対象外サービスと、有効化フラグの掃除は別に管理する）。

### 3. エージェント権限と承認ゲートの設計

- コーディングエージェント、MCPサーバ、デプロイ済みエージェントへ専用の最小権限IDを割り当て、開発者のADCと`roles/editor`の受け渡しを禁止する。
- IAM、課金、破壊的操作の権限発行直前だけPAMで人間の承認を必須とし、エンタイトルメント定義で承認者が人間であることと緊急アクセス経路でバイパスされないことを確認する。

### 4. 侵害発生時の封じ込め初動の確認

- 侵害された資格情報への対応プレイブックを事前に整備し、「調査中はアカウントや鍵を削除せず無効化する」「プロジェクトを削除しない」手順を周知する。
- 鍵の無効化だけで終わらせず、スケジューラ、ビルドトリガー、起動スクリプト、SSHメタデータ、HMAC鍵、バケットACL、Workspace委任、OAuth、フェデレーションプール、ログフィルタの残留確認を初動チェックリストに組み込む。

## まとめ

機械速度のアカウント乗っ取りに対するGoogle Cloudの防御手順は、4つの入口（第三者の長寿命資格情報、長寿命で広い鍵、開発環境の漏えい、シークレットストアとエージェント）に対して、組織ポリシー、セッション制御、PAM、spend cap、モデル・API制限、SCCを組み合わせています。

実務で設計する際の要点は次の3点です。

1. **主防御は事前に届く資格情報の縮小に置く**: サービスアカウントの組織ポリシーは新規作成が対象であり遡及しないため、既存鍵と既存権限の棚卸しを対で実施する必要があります。DBSCはCookie保護であり、平文ADCとgcloudのrefresh tokenは別に管理します。
2. **費用・検知・モデルの制御境界を誤認しない**: spend capは4 API・1プロジェクト・1サービス単位のみであり、GPU VMはカスタムクォータで扱います。`vertexai.allowedModels`はModel Garden対象であり、SCCのEvent Threat Detection（180日休眠ルール含む）はPremium / Enterprise限定です。
3. **人間の承認は新しい高影響権限の発行直前と回復経路に残す**: 盗まれた鍵の封じ込めを承認キューに頼らず、エージェントへ専用の最小権限IDを割り当てたうえで、PAMの承認者を人間に固定して緊急アクセス経路まで点検します。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Practical steps to harden your cloud against machine-speed account takeover（Google Cloud Blog、Chris Betz、2026年12月12日）](https://cloud.google.com/blog/products/identity-security/practical-steps-to-harden-your-cloud-against-machine-speed-account-takeover/)
- [Cloud Threat Horizons Report H1 2026（Google Cloud）](https://cloud.google.com/security/report/resources/cloud-threat-horizons-report-h1-2026)
- [Google Cloud Minimum Viable Secure Platform（GCMVSP）](https://docs.cloud.google.com/docs/security/gcmvsp)
- [Restricting service account usage（Organization Policy）](https://docs.cloud.google.com/organization-policy/restrict-service-accounts)
- [Restricting service usage（Organization Policy）](https://docs.cloud.google.com/organization-policy/restrict-services)
- [Manage baseline organization policy constraints（Resource Manager）](https://docs.cloud.google.com/resource-manager/docs/manage-baseline-constraints)
- [Session controls for reauthentication（Access Context Manager）](https://docs.cloud.google.com/access-context-manager/docs/session-controls-for-reauthentication)
- [Best practices for protecting developer credentials（Google Cloud Security）](https://docs.cloud.google.com/docs/security/bps-for-protecting-developer-credentials)
- [Adding new layered protections to 2FA（Google Cloud Blog、2025年7月30日）](https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-adding-new-layered-protections-to-2fa)
- [Spend caps（Cloud Billing）](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps)
- [Anomaly detection（Cloud Billing）](https://docs.cloud.google.com/billing/docs/how-to/manage-anomalies)
- [Control model access（Gemini Enterprise Agent Platform）](https://docs.cloud.google.com/gemini/platform/models/control-model-access)
- [Privileged Access Manager overview（IAM）](https://docs.cloud.google.com/iam/docs/pam-overview)
- [Create entitlements in Privileged Access Manager（IAM）](https://docs.cloud.google.com/iam/docs/pam-create-entitlements)
- [Service tiers（Security Command Center）](https://docs.cloud.google.com/security-command-center/docs/service-tiers)
- [Event Threat Detection overview（Security Command Center）](https://docs.cloud.google.com/security-command-center/docs/concepts-event-threat-detection-overview)
- [How 2-Step Verification works with third-party IdPs（Google Workspace ヘルプ）](https://knowledge.workspace.google.com/admin/security/how-2-step-verification-works-with-third-party-idps)
- [Built for trust and control: New AI agent protections and developer tools in Google Workspace（Google Workspace Blog、2026年11月25日）](https://workspace.google.com/blog/product-announcements/built-for-trust-and-control-new-ai-agent-protections-and-developer-tools-in-google-workspace)
- [AI Tools Addendum（Google Workspace）](https://workspace.google.com/terms/ai-tools/)
- [Two-factor authentication required for all Vercel accounts by January 20, 2027（Vercel changelog、2026年12月11日）](https://vercel.com/changelog/two-factor-authentication-required-for-all-vercel-accounts-by-january-20-2027)
- [Two-factor authentication（Vercel docs）](https://vercel.com/docs/two-factor-authentication)
- [CISA Adds One Known Exploited Vulnerability to Catalog（CISA、2025年12月5日）](https://www.cisa.gov/news-events/alerts/2025/12/05/cisa-adds-one-known-exploited-vulnerability-catalog)
