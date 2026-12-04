---
title: "ChatGPTの常時稼働エージェントdotsのPlus拡大と権限・操作記録の設計"
emoji: "🧭"
type: "tech"
topics: ["ChatGPT", "OpenAI", "AIAgent", "Security", "Salesforce"]
published: false
---

OpenAIは2026年12月2日、ChatGPT内で会話の合間も作業を継続する個人向けエージェント「dots」をChatGPT Plusへ拡大し、あわせて欧州経済領域（EEA）・英国・スイスへの提供拡大やSalesforceプラグインの拡張を発表しました。

本記事では、dotsの仕組みと提供範囲を整理したうえで、発表や評価数値を読む際の注意点、不在時間にエージェントへ任せてよい操作の条件、操作の種類ごとに分ける権限と事後記録の設計方法を解説します。なお、本記事の提供範囲・権限・記録に関する記述は、2026年12月4日時点で公開されているOpenAI・Salesforce・1Passwordの一次ドキュメントに基づいています。

![記事の全体像](/images/chatgpt-dots-plus-openai-p6_20261204/overview.png)
*この記事の全体像。以下、順に解説します。*

## ChatGPT dotsとは

dotsは、ChatGPTの中で会話と会話の合間も委任された作業を継続する個人向けエージェントです（個々のエージェントインスタンスを「dot」と呼びます）。2026年12月2日のリリースノートでは「keep working between conversations」と表現されています。

dotは利用者自身の端末とは別に、専用のクラウドコンピュータとクラウドブラウザを持ちます。利用者のローカル端末上で作業を扱うのは、利用者が端末を明示的に接続している間だけです。

### 提供の経緯と対象プラン

dotsは2026年9月29日にPro、Business Premium、および管理者が有効にしたEnterpriseのベータ機能として導入されました。その後、2026年12月2日の発表でChatGPT Plusへ拡大され、EEA・英国・スイスでもプラン横断で提供が広がっています。

- **対象プラン**: Plus、Pro、Business Standard、Business Premiumでグローバルに提供され、ChatGPT Enterpriseでは既定で有効です。
- **利用条件と開始方法**: 対応地域にいる18歳以上の利用者が対象です。デスクトップブラウザで `chatgpt.com/dots` を開くか、デスクトップアプリまたはモバイルアプリから自分のdotを開いて開始します。
- **同時発表の連携**: 販売・マーケティング・収益運用の作業をChatGPTとdotsへつなぐSalesforceプラグイン（ベータ）の拡大も同日に発表されました。

### 主な機能と料金の扱い

dotsの主要機能は、作業の可視化、権限の分離、外部サービス連携、決済・資格情報の保護で構成されています。

- **Activityによる可視化**: Activityは、dotの作業状況を確認する利用者向け画面です。進行中、完了、予定（スケジュール）、バックグラウンド監視、直近の結果、タスクの削除が一覧表示されます。クラウドコンピュータを使用している間は、会話の中でも作業を追えます。
- **アプリごとの読取・送信の分離**: 接続したアプリごとに「読めること」と「送れること」を分けて設定できます。OpenAI Privacy Centerでは、メールを読めても送れない設定例が示されています。パスワード変更や送金のような敏感な操作では、処理を利用者へ返します。
- **先回り調査の制約**: 先回り調査（proactive background research）は、dotがバックグラウンドで情報を調べて利用者へ知らせる機能です。この調査では、メール送信、接続アプリ内の変更、コンピュータやブラウザの操作を行いません。
- **パスワードマネージャ連携**: サイトへのサインインは、利用者の承認のもとでChatGPT Password Manager、接続した1Password、またはiOS・Androidのローカルパスワードマネージャを利用できます。パスワード自体はモデルに表示されません。
- **ChatGPT Wallet**: 米国の対象Plus・Pro利用者は、dotとの会話内で決済を行う際にChatGPT Walletを利用できます。購入のたびに利用者が確認して承認し、カード番号はdotと加盟店の両方から隠されます。提携ブランドとしてAmerican Express、Chase、Mastercard、Visaが挙がっています。
- **連絡の入口**: テキストや指示の入口はChatGPTとSlack、通話はChatGPTまたはApple CarPlayです。メッセージ送信（iMessageまたはRCS）は、対象のPro利用者向けに提供されます。dot自身のメールアドレスと会議支援は、2026年12月2日時点のブログでは今後の予定とされています。
- **料金と利用枠**: Plusではdotの利用がプランに含まれます。ただし、dotが別スレッドで起動するChatGPT Work（ChatGPT内の作業環境）やCodex（開発エージェント）のスレッドは、既存の利用枠を消費するか既存の料金で請求されます。Enterpriseではdot自体は2027年1月13日まで追加料金なしで試用でき、有効なdotsへの課金開始は2027年1月14日です（別スレッドのChatGPT WorkとCodexはその間も既存の利用枠または標準料金を使用します）。作業の種類に応じた定額という説明はあるものの、具体的な金額表は公開ページに掲載されていません。

### 概念構造と承認の流れ

dotsの基本構造は、人が事前に許可した操作の種類だけを不在時間に進め、結果をActivityへ戻し、送信・購入・資格情報のようにリスクの高い操作は人の承認へ返す仕組みです。

```mermaid
flowchart TD
  permit["人が操作の種類と条件を<br/>事前に許可する"]
  away["人が会話していない時間"]
  cloud["dotのクラウドコンピュータ"]
  look["先回り調査は<br/>読取と私的メモに限定"]
  work["委任またはスケジュール<br/>された作業"]
  kind{"操作の条件"}
  recur["指定した宛先と内容の<br/>定期送信"]
  wallet["購入はWalletで<br/>毎回承認"]
  self["パスワード変更は<br/>本人が実行"]
  run["許可した範囲で<br/>実行する"]
  view["Activityに状態と<br/>結果を表示"]

  permit --> away
  away --> cloud
  cloud --> look
  cloud --> work
  look --> view
  work --> kind
  kind --> recur
  kind --> wallet
  kind --> self
  kind --> run
  recur --> view
  wallet --> view
  self --> view
  run --> view
```

図の各要素に対応する公式ドキュメント上の位置づけは次のとおりです。

| 要素 | 公式ドキュメント上の内容 |
|---|---|
| 事前許可 | アプリの読取と送信の分離、Salesforceの参照ツールと更新ツール、ワークスペース管理者によるクラウド利用の制御、1Passwordの接続。定期送信は宛先・内容・条件を指定した範囲に限る |
| 不在の時間 | 会話の合間の継続作業、スケジュール、背景の監視。先回り調査はこの時間に送信も変更も行わない |
| 承認の戻り方 | 購入はWalletで毎回確認。パスワード変更や送金は利用者へ返す。Salesforceの更新は確認あり・確認なし・拒否の設定で分かれる |
| Activity | 進行中、完了、予定、バックグラウンド監視、タイムライン、利用者に必要なもの、結果、削除、スケジュールの一時停止と再開 |

## 注意点

dotsの拡大発表や関連プレスリリースには、実務導入の前に定義・対象範囲・計測条件を確認すべき点が複数あります。一次ドキュメント上の記述と、見かけの印象との差分を整理します。

### 発表内容・数値の読み分け

| 見かけの印象 | 2026年12月4日時点の一次ドキュメントでの読み方 |
|---|---|
| Plus全域・全世界の有料プランですぐ使える | ブログは「Plus worldwide」「対象プランでglobally」と書くが、リリースノートは「18歳以上・対応地域」、開始ガイドはPlusについて「Rolling out gradually」（段階展開）と記載。Freeプランは提供対象に含まれない |
| 常時稼働で不在中に何でも進む | 継続するのは委任した作業、スケジュール、先回り調査。先回り調査は送信、アプリ変更、コンピュータ・ブラウザ操作をしない |
| Activityが監査ログとして使える | Activityは利用者向けの作業ビューとして説明されており、改ざん不可能なエクスポートや全操作の台帳とは書かれていない |
| 1Passwordをつなげば不在中に自由にログインできる | 対象はクラウドブラウザでのLogin（ログイン情報）の自動入力のみ。承認は30日で失効し、切断で既存承認は消える。対象ボルト（保管庫）はPersonalまたはPrivateに限る |
| SalesforceをつなげばCRMを自動更新できる | ベータ機能。対象はChatGPT BusinessまたはEnterprise。参照ツールと更新ツールは別で、作成・更新は既定オフ。削除は不可 |
| 顧客の時短効果・売上インパクトが実証された | ブログの引用（ZendeskのChinmay Jaju氏の「probably saves me over an hour a day」、LegoraのShane Swanson氏の朝のブリーフ言及）はいずれも自己申告であり、OpenAIが計測した勤務時間ではない。Salesforceの2026年12月2日プレスリリースにあるWest Monroe CIOのKevin Rooney氏の発言（週次報告の自動化で年13,000時間超の削減、1つのプロンプトで2,400万ドルの既存パイプラインを可視化）も、dots利用開始の文とは別であり、2,400万ドルは新規売上ではなく既存パイプラインの可視化（自己申告）。測定手順の開示はない |
| 高い重大度の不適切操作0.41%が本番事故率 | 安全性評価報告書（System card）の職場タスク節で、GPT-6.2 Solを使ったdotsの実行基盤（ハーネス）における高い重大度の不適切操作が、評価試行（ロールアウト）の0.41%と記載。ただし指示の曖昧さや権限の複雑さを置いた意図的に敵対的な評価の結果であり、本番事故率ではない（同節は「extremely infrequent」とも記載）。約120の消費者向けアプリは別節の消費者評価の説明であり、0.41%の分母ではない。また、GPT-6.2 Solのdots上の監視しやすさは直接測定しておらず、先行モデルGPT-6 Astraの30分シミュレーション結果を参照している |
| プラグイン数は10,000超で確定 | 2026年9月29日の導入記事は「4,000超のアプリ」、2026年12月2日のブログは「10,000超のプラグイン」と表記が異なる。日付を添えて読み分ける必要がある |
| ChatGPT WalletはPlus全体の機能 | 現行のChatGPT Walletヘルプでは、米国在住の18歳以上の対象Plus・Pro利用者がdotとの会話内でのみ利用可能。Chat、Work、単体のCodexでは使えない。対象の米国発行カード（American Express、Chase、Mastercard、Visa）と米国請求先が必要で、Chaseは本人カード会員に限る。承認には対応端末のFace IDまたはTouch IDが必要（2026年11月13日のリリースノートはProから始まった段階を記載） |

また、使用モデルの表記にも注意が必要です。2026年12月2日のsystem cardでは、Plusのdotは当初主にGPT-6.2 Solで動かすと記載されています。一方、2026年9月29日の導入時はGPT-6 Astra、2026年11月3日の更新ではGPT-6.1 Terraを含むと導入記事側にあります。モデル名は日付と対象面（Plusのdotsなど）をセットで読む必要があります。

### プラン・地域・コンプライアンスの制約

提供条件と組織向けコンプライアンス要件の制約は次のとおりです。

| 項目 | 一次ドキュメントの記述 | 実務上の読み方 |
|---|---|---|
| Plus | ブログはworldwide、リリースノートは対応地域の18歳以上、開始ガイドは段階展開 | 2026年12月4日時点で全Plusアカウントに即時出現するとは限らない |
| Pro | 18歳以上。EEA、英国、スイスでも利用可能 | ブログのグローバル提供と整合 |
| Business Standard / Premium | ブログの対象プランに含まれる | ワークスペース管理者による設定が効く |
| Enterprise | 2026年11月18日から既定で有効。dot自体は2027年1月13日まで追加料金なし、課金開始は2027年1月14日 | 有効化してもdotは自動作成されない。Work・Codexは既存枠または標準料金。金額表は未掲載 |
| Free / ChatGPT Go（別プラン） | Freeは提供文に記載なし。ChatGPT Goは収録機能の説明にdotsの記載なし | Freeは対象外。ChatGPT Goでの利用可否は明示文がなく未確認 |
| テキスト（iMessage / RCS） | 開始ガイドでは米国・カナダ・メキシコの限られたPro向けベータ。Plus・Business・Enterpriseワークスペースは対象外。SMS非対応 | 2026年10月28日リリースノートは米国Proベータと記載。国拡大は開始ガイドを優先 |
| モバイルWeb | 開始ガイドで非対応 | セットアップはデスクトップブラウザ、デスクトップアプリ、iOS・Androidアプリから行う |
| データ居住地（保存場所）・推論居住地（処理実行場所） | 対象Enterpriseワークスペースの新しい個人dotは長期データの保存場所をリージョン全体でサポート。推論の実行場所は欧州（EEA・スイス）と米国。保存一覧にはUAEがあるが、dotsの推論はUAEを除外 | 開始ガイドは「UAE data or inference residency」不可、管理ヘルプは「UAE inference residency」のみ不可と記述が割れている（2026年11月4日Enterpriseリリースノートは両方記載）。少なくともUAE推論居住地は非対応 |
| FedRAMP | OpenAIの公式ドキュメントサイト（ChatGPT Learn）の適格表でFedRAMPワークスペースは不可 | 米国連邦政府向けセキュリティ基準（FedRAMP）準拠環境では導入不可 |
| 厳格なゼロデータ保持 | 同適格表でdotsは厳格なゼロデータ保持を提供しない | 入出力データをサーバーに保持しない厳格なゼロデータ保持（Zero Data Retention）が必須の業務には使えない |

なお、ChatGPT Learnにはプラグイン経由のアプリ利用が他のChatGPT体験と共有される旨の記載があります。また、会話外で作業を継続し、送信や購入の前に承認を求める設計自体はOpenAI固有ではなく、Metaも2026年11月23日に英国で同様のコンセプトを持つ「Muse」を発表しています。ただし記録の粒度や1Password・Salesforceとの連携構造まで同一とは扱えません。

### 公開情報で未確認の事項

2026年12月4日時点で一次ドキュメントに明示されておらず、導入検証時に確認が必要な項目は次のとおりです。

- Plus段階展開の地域別・アカウント別の展開率
- Plusの日次上限（超過すると別スレッドの新規作業が開始できなくなる制限）の具体的な整数とリセット時刻
- 1Passwordの30日承認が、期間中の都度確認か継続付与か（1Passwordのエージェント連携向け共通セキュリティ説明「1Password for Agents」には「限られた期間、再プロンプトなしで再利用可能」とある一方、dots専用記事の手順にはサインイン時の承認確認が書かれており、クラウドブラウザでの30日以内の挙動が一文で確定しない）
- UAEにデータを置くワークスペースで、dots全体が停止するのか推論居住地のみ非対応なのか
- ChatGPT Goでのdots利用可否
- Enterprise・Edu向けの監査用エクスポートAPI（Compliance API）で詳細が欠け得るクラウド操作の具体的な項目一覧
- 2027年1月14日以降のEnterprise向けdots料金表の金額

## 不在時間の操作を承認してよい条件

不在時間をエージェントの操作区間として業務上承認できるのは、次の6条件を同時に満たす作業です。

1. **委任または事前設定された範囲であること**: 利用者が明示的に委任した継続作業、スケジュール、または先回り調査であること。
2. **先回り調査は読取と通知にとどめること**: 先回り調査に限る作業は調べて知らせるまでとし、送信・アプリ変更・コンピュータおよびブラウザ操作を期待しないこと。
3. **日次上限と停止手段を混同しないこと**: Plusの日次上限に達すると別スレッドの新規作業は開始できなくなるが、会話自体は続く。進行中の背景調査や監視が上限だけで止まるとは開始ガイドに書かれておらず、止めるには明示的な一時停止操作が必要。
4. **関連ツールの利用枠を把握していること**: PlusではdotがChatGPT WorkやCodexで開始した作業がそのツールの利用枠に入るため、枠消費を前提に運用すること。
5. **ローカル端末とクラウドの境界を分けていること**: ローカルコンピュータ上の作業は、メンバーが端末を接続しオンラインを保ちChatGPTアプリを開いている間のみ動く。一方、クラウドコンピュータは端末のVPN、ブラウザのサインイン状態、端末ポリシーを引き継がない。
6. **停止・削除時の残存経路を把握していること**: Enterpriseで管理者がdotを一時停止しても保存情報は消えず、完了済み操作は戻らない。別のWork・Codexスレッドや独立したスケジュールは継続し得るため、アクセス削除だけで委任済み作業がすべて止まる前提を置かないこと。

### Enterpriseの既定値・カスタムルール・Auto-review

Enterprise、Edu、対象のヘルスケア向けワークスペースでは、2026年11月18日から管理者が外さない限りdotsが既定で有効になっています。ただし、有効化してもdotは自動作成されません。2026年12月4日時点の管理ヘルプには、先回り調査だけを切る独立スイッチの記載はありません。

- **既定オフの機能**: カスタムルールとローカルコンピュータの利用は、Enterpriseでは既定オフです。
- **カスタムルールの4段階**: カスタムルールはdotの動作を「聞かないで実行する」「指示したとき実行する」「実行前に尋ねる」「利用者へ渡す」の4段階で指定できます。ただし、カスタムルールは組み込みの安全条件を上書きせず、アプリやコンピュータへの新たなアクセス権も与えず、保存ログインの確認も外せません。また、カスタムルールを切ってもすべての操作が承認必須になるわけではありません。
- **Auto-review**: メール送信やファイル変更などの前に、別のレビューアが予定手順を指示・カスタムルール・安全要件と照合し、「進める」「承認が必要」「利用者自身が行う（例：パスワード変更）」へ振り分けます。Enterpriseでdotsを使うには、ワークスペースのセキュリティ管理設定（Agent Security）で許可する承認ポリシーに `on-request`（必要時に承認を求める方式）、承認レビューアに `auto-review` を含める必要があります。

### 学習とメモリの扱い

OpenAI Privacy Centerによると、背景調査のスレッドとそのメモはモデルの学習に直接は使われません。ただし、dotがその内容を学習対象になり得る会話や作業へ持ち込んだ場合は、モデル学習への利用設定（Improve the model for everyone）に従い得ます。

ChatGPTのメモリ機能を切ると、ChatGPTとdotの間で新しく共有される記憶は止まりますが、dotが既に持っている知識は引き続き使えます。dotを削除するとそのdotの保存記憶の削除が始まりますが、別のWork・Codexの会話や別に組んだスケジュールは続き得るため、停止操作は別に行う必要があります。

## 操作の種類ごとに分ける権限と事後記録

実務で承認の単位にすべきなのは「不在の時間」ではなく「操作の種類」です。操作の種類ごとに、事前許可、失効・手戻りの仕組み、事後に確認できる記録を同じ表で管理します。

| 操作の種類 | 事前許可 | 失効・手戻り | 事後に見えるもの |
|---|---|---|---|
| 先回り調査 | 背景での調査を許可。調査ツールは送信、接続アプリ経由の変更、ブラウザ・コンピュータ操作を行わず、指示のない先回り書き込みもしない | 利用者が停止、方向修正、一時停止。日次上限は別スレッドの新規作業開始を止めるが、進行中の監視停止は保証されない | Activityの進行、完了、予定、バックグラウンド監視 |
| アプリの読取 | アプリ接続と読取側の許可 | 接続の解除。読取許可は変更や送信を含まない | タスクのタイムライン、実行内容、利用者に必要なもの |
| アプリの更新・送信 | 変更や送信を含む許可（高リスク例：メール・メッセージ・コメント・招待の送信、ファイル・レコードの作成・編集・削除、アカウント・共有・セキュリティ変更、購入、敏感な個人情報の共有） | Auto-review、カスタムルール。定期送信は宛先・内容・時刻または条件を指定して事前承認でき、1回の承認は範囲を超える継続許可にならない。恒久削除やソフトウェア導入は依頼ごとの承認が必要になる場合がある | Activity上の記録。ただし送信済みの取り消しはActivity削除では戻らず、Slack投稿後は相手が既読の場合がある |
| 購入 | ChatGPT Wallet（米国在住18歳以上の対象Plus・Pro、米国発行カード・米国請求先、dot会話のみ） | 購入ごとの生体認証。承認してもサイト側がエージェント購入に非対応なら注文は成立しない | 会話とActivity上の作業。カード番号は安全な入力欄に入りチャットには出ない |
| 資格情報の充填 | 1Password、ChatGPT Password Manager、またはモバイルのローカルパスワードマネージャ。Enterpriseは「Use password manager」がクラウドブラウザとは別トグル | 1Password承認は30日で失効。切断で既存承認は消える。パスワード変更は利用者へ返す | 接続状態は設定に表示。充填ごとの詳細記録はActivity説明に記載なし |
| Salesforceの参照 | 参照専用ツール権限（`dispatch_readonly`）。Salesforce側の権限セットと接続アカウント権限 | プラグインアクセスの取り消し | タスクの結果。レコードの正本はSalesforce側 |
| Salesforceの更新 | 更新用ツール権限（`dispatch`）有効時のみ。新規ツールは「Only enable new read tools」で読取専用に抑制可。作成・更新は既定オフ | Needs approval（変更前確認）、Always allowed（確認なし）、Deny（参照のみ）。削除不可。Salesforceの検証ルールと接続ユーザー権限は残る | 結果が不明なときは再試行前にSalesforce上のレコードを確認 |
| スケジュール | 利用者が作成 | ActivityからPause / Resume | 実行予定の確認、一時停止の状態 |
| ローカルPC | Enterpriseでは既定オフ。メンバーが接続しオンラインかつアプリ起動中 | 接続解除（クラウド作業はこれでは止まらない） | 管理者は接続済みコンピュータを閲覧可（オンライン状態は非表示） |

### 個人のActivityとEnterpriseの監査経路の違い

個人のPlus環境で事後に確認できる中心はActivityです。デスクトップ版ではプロフィールまたは上部アバターからActivityを開き、タスクごとに進捗・ファイル・結果の確認やスケジュールの一時停止・再開を行います。

一方、Enterpriseでは所有者の画面と管理者の画面が明確に分かれています。

- **管理者が見られる範囲**: 作成者、稼働中か一時停止か、サービスアカウントまたはdot ID（各dotの識別子）、Slack接続、接続済みコンピュータのみ。所有者のActivity、Pause、Scheduledの個人画面は閲覧できません。
- **管理者の監査ログ**: 一時停止、再開、削除、管理設定などの管理者操作を捉え、dot IDで突き合わせます。
- **DAUの定義とアカウント運用**: DAU（日次アクティブユーザー）は、その日に利用者がdotへ少なくとも1通送信した場合に計上され、利用者メッセージのないバックグラウンド作業は入りません。接続状態の表示は情報提供にとどまり、Slackや端末のアクセスを自動では取り消しません。メンバーを削除しても、その人のdotが自動で消えるとは書かれていません。アプリの認可とサイトのセッションは別管理です。
- **Compliance API（別経路のエクスポート）**: ChatGPT Learn（dotsセキュリティ）によると、Enterprise・EduのCompliance APIエクスポートには、利用者のプロンプト、dotの返信、ツール呼び出しの要求と応答、バックグラウンド作業が含まれ、イベントは作成から30日間保持されます（追記のみ・不変。dot削除後も既出イベントは消えず保持期間もリセットされません）。ただし、これは所有者のActivity画面の書き出しではなく、一部のリンクや結果が欠けるほか、クラウドブラウザやクラウドコンピュータの操作イベント（`TOOL_CALL_SUGGESTED`）ではstatusがcompletedでも詳細出力が欠けることがあります。外部への影響は接続先サービス側で突き合わせる必要があり、個人のPlus・Proに同じエクスポートがあるとは書かれていません。

## 認証情報と業務システムを接続する前の確認項目

資格情報（1Password）と業務システム（Salesforce）は、不在時間の操作リスクが直接外部へ及ぶため、接続前に許可範囲を固定しておく必要があります。

### 1Password接続で決める範囲

1Passwordサポート記事（2026年12月1日公開）とOpenAIの2026年12月2日発表に基づくと、1Password連携の仕様は次の範囲に限定されます。

- **対象アカウントとアプリ**: `1password.com` のIndividualまたはFamiliesのみ。Team、Business、`1password.ca`、`1password.eu` は非対応です。Businessワークスペースから使う場合でも、接続先は個人の `1password.com` アカウントになります。アプリは8.12.42以降が必要で、Web版ChatGPTにはデスクトップアプリ、iOS版ChatGPTにはiOS版1Passwordアプリを同じ端末上で使います。
- **接続の紐づけ**: サインイン時またはSettingsのPasswordsから接続でき、いつでも切断可能です。使えるのは接続したワークスペースのdotsのみで、1Passwordアカウント1つにつきChatGPTアカウント1つに紐づきます。Enterpriseでは「Use password manager」がクラウドブラウザ利用とは別のトグルです。
- **充填の対象と非対象**: 充填はクラウドブラウザのみで行われます。利用者が「Fill with 1Password」を選び、承認画面でChatGPTからの要求と提案されたLoginを確認して承認すると、PersonalまたはPrivateボルトのLoginにあるユーザー名・パスワード・ワンタイムパスワードを充填し、フォーム送信まで実行します。パスキー、外部サインインプロバイダ依存のLogin、他のアイテム種別、共有ボルトは非対応です。
- **失効とサイト側の制御**: パスワードはモデルに表示されません。承認は30日で失効し、失効後は再度承認が必要です。切断すると既存の承認済みログイン要求は削除され、以後のサインインが止まります。なお、セッションの長さはサイト側が決めるため、追加の多要素認証や自動化を止めるサイト側制御は残り得ます（dotへサインアウトを依頼することは可能）。

### Salesforce連携で読取と更新を分ける設定

Salesforce連携（ベータ）は、Sales Cloudに加えてMarketing CloudとRevenue Cloudの作業をプラグインへ統合し、チャット・音声・dot（ChatGPTおよび共有チャンネルを含むSlack）から利用できます。

発表上の業務分担は次のとおりです。

- **営業（Sales Cloud）**: パイプラインのリスク把握、会議準備、フォローの下書き、案件更新の準備。サポート案件が発生した際にSalesforceの最新情報を取得し、ブリーフィングを更新してSlackへ通知する例が挙げられています。
- **マーケティング（Marketing Cloud）**: 対象を絞ったキャンペーンをレビュー用に準備（自動送信とは書かれていません）。
- **収益運用（Revenue Cloud）**: 見積の作成や改訂を行い、Salesforceの承認プロセスへ回す。

導入と権限分離の要件は次のとおりです。

- **対象プランとエディション**: ChatGPT BusinessまたはEnterpriseが必要（個人アカウントには導入不可）。Salesforce側はEnterprise、Performance、Unlimited、Developerエディションが対象です（Tableauプラグインは別）。
- **セットアップと移行**: Salesforce管理者がSetup内の機能有効化メニュー（Salesforce Go）で「Salesforce in ChatGPT (Beta)」を有効化し、権限セット「Salesforce in ChatGPT User」を割り当てます。以前のAgentforce Sales ChatGPT Appから移行する場合、ChatGPT側の管理者設定は自動で引き継がれますが、Salesforce管理者はセットアップをやり直し、新しい権限セットを割り当てる必要があります。
- **参照と更新の分離**: 参照には `dispatch_readonly`、レコード変更を許す場合のみ `dispatch` を有効にします。レコードの作成と更新は既定オフで、書き込みのオン・オフはSalesforce側ではなくChatGPTワークスペース管理者が制御します。新規ツールに対しては「Only enable new read tools」（新規書き込みツールをオフ維持）や「Disable new tools」（新規ツールを無効維持）を選べます。
- **更新時の承認モード**: `dispatch` の設定は **Needs approval**（推奨：変更前に画面確認）、**Always allowed**（確認なしで作成・更新）、**Deny**（参照のみ）の3択です。削除はできません。Needs approvalでもSalesforce側の検証ルールと接続ユーザーの権限は維持されます。結果が不明な場合は、再試行する前にSalesforce上のレコードを確認します。

なお、広告主がSalesforce Data 360からChatGPT Adsへコンバージョンイベントを共有する隣接発表は、dotsの操作権限とは別の仕組みです。

## 業務導入に向けた設計チェックリスト

dotsのような常時稼働エージェントを業務へ組み込む際は、「不在時間をまとめて許可する」のではなく、次の4点を事前に1枚の管理表へ落としてから有効化します。

1. **操作種別の許可・記録マトリクスを作る**
   列に「操作の種類」「事前許可」「失効」「事後に残る記録」を置き、行は少なくとも「読取」「更新」「送信」「購入」「資格情報の充填」「スケジュール」に分けます。承認してよいのは、この表で許可した操作の種類だけです。
2. **個人PlusとEnterpriseの監査境界を分けて書く**
   個人PlusではActivityの記載項目（作業状態、タイムライン、利用者への依頼、スケジュール、バックグラウンド監視、結果、削除・一時停止）を記録の単位とし、全操作の監査台帳とは見なしません。Enterpriseでは個人のActivityとは別に、管理者のdot一覧（作成者・稼働状況・dot ID・Slack接続・接続済みコンピュータ）・管理者監査ログ・Compliance API（30日保持、一部詳細の欠損あり、接続先サービスでの突合が必要）を行として分け、FedRAMP非対応および厳格なゼロデータ保持非提供を明記します。
3. **1Password接続前に資格情報ポリシーを確定する**
   接続ボタンを押す前に、対象アカウント（個人1password.com）、対象ボルト（Personal / Private）、対象外（Team・Business・共有ボルト・パスキー）、実行場所（クラウドブラウザ）、失効（30日）、切断時の挙動、パスワード非表示、サイト側のセッションと追加認証の残存を同じ表に記録します。
4. **Salesforceは読取と更新の許可を分離する**
   `dispatch_readonly` と `dispatch` の開放を分け、新規ツールを「Only enable new read tools」で抑えるかを決めます。更新を開く場合はNeeds approval・Always allowed・Denyのいずれかを明示し、Always allowedは不在中の確認なし更新を許す設定であることを合意したうえで適用します。

エージェントの稼働量をトークン消費量だけで捉えるのではなく、「許可した操作の種類」と「その種類についてActivityや接続先サービスに残る記録」を管理単位に置くことで、不在時間の作業を統制可能な範囲に保てます。

## まとめ

- OpenAIは2026年12月2日にChatGPT dotsをPlusおよびEEA・英国・スイスへ拡大し、Salesforceプラグイン（ベータ）の拡張や1Password連携とあわせて、会話の合間も作業を継続できる範囲を広げました。
- 一方で、Plusは段階展開であり、Activityは全操作の改ざん不可能な監査台帳ではなく、0.41%の不適切操作率も敵対的評価の数値であるなど、一次ドキュメント上の条件や制限を正確に読み分ける必要があります。
- 業務導入では不在時間を一括承認せず、操作の種類ごとに事前許可・失効・事後記録を分離し、1Passwordの30日承認やSalesforceの `dispatch_readonly` / `dispatch` などの境界を先に設計しておくことが実務上の鍵になります。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [OpenAI - Bringing dots to more people in ChatGPT (2026-12-02)](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt)
- [OpenAI - Expanding our Salesforce partnership (2026-12-02)](https://openai.com/index/expanding-our-salesforce-partnership/)
- [OpenAI - Introducing dots (2026-09-29)](https://openai.com/index/introducing-dots/)
- [OpenAI - How we build safety, security, and privacy into dots (2026-11-03)](https://openai.com/index/how-we-build-safety-security-and-privacy-into-dots/)
- [OpenAI - ChatGPT release notes (December 2, 2026)](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- [OpenAI Help - Getting started with your dot (記事 20001530)](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot)
- [OpenAI Help - Manage dots in ChatGPT workspaces (記事 20001554)](https://help.openai.com/en/articles/20001554-manage-dots-in-chatgpt-workspaces)
- [OpenAI - Privacy Center: dots](https://openai.com/security-and-privacy/dots-privacy/)
- [OpenAI Help - Salesforce plugin in ChatGPT (記事 20001727)](https://help.openai.com/en/articles/20001727-salesforce-plugin-in-chatgpt)
- [OpenAI Help - Data residency and inference residency for ChatGPT (記事 9903489)](https://help.openai.com/en/articles/9903489-data-residency-and-inference-residency-for-chatgpt)
- [OpenAI Help - ChatGPT Enterprise and Edu release notes (記事 10128477)](https://help.openai.com/en/articles/10128477-chatgpt-enterprise-and-edu-release-notes)
- [OpenAI Help - OpenAI Compliance Platform for Enterprise and Edu customers (記事 9261474)](https://help.openai.com/en/articles/9261474-openai-compliance-platform-for-enterprise-and-edu-customers)
- [OpenAI - System card: Expanding Dots to ChatGPT Plus](https://deploymentsafety.openai.com/expanding-dots-to-chatgpt-plus)
- [OpenAI Help - Making purchases with ChatGPT Wallet (記事 20001654)](https://help.openai.com/en/articles/20001654-making-purchases-with-chatgpt-wallet)
- [OpenAI Help - Pricing and billing for dots in ChatGPT Enterprise (記事 20001641)](https://help.openai.com/en/articles/20001641-pricing-and-billing-for-dots-in-chatgpt-enterprise)
- [OpenAI Help - Dots privacy, security, and safety FAQs (記事 20001529)](https://help.openai.com/en/articles/20001529-dots-privacy-security-and-safety-faqs)
- [ChatGPT Learn - Safety and security in dots](https://learn.chatgpt.com/docs/enterprise/dots-security)
- [1Password Support - Connect 1Password to Dots (2026-12-01)](https://support.1password.com/1password-dots/)
- [1Password Support - About the security of 1Password for Agents (2026-11-03)](https://support.1password.com/1password-for-agents-security/)
- [Salesforce - Press Release (2026-12-02)](https://www.salesforce.com/news/press-releases/2026/12/02/chatgptforce-announcement/)
- [Salesforce Help - Turn On Record Creation and Updates (2026-12-01)](https://help.salesforce.com/s/articleView?id=platform.chatgpt_write_setup.htm)
- [Salesforce Help - Security, Permissions, and Data Handling](https://help.salesforce.com/s/articleView?id=platform.chatgpt_security.htm)
- [Meta Newsroom - Introducing Muse in the UK (2026-11-23)](https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/)
