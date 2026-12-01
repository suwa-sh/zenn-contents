---
title: "Falcoの実行時アラートをKyvernoの修正マージリクエストへつなぐエージェント"
emoji: "🛡️"
type: "tech"
topics: ["Falco", "Kyverno", "Kubernetes", "GitOps", "Security"]
published: false
---

Falco が上げた実行時のアラートを、Kyverno のポリシーと硬化したワークロードのマニフェストにし、GitLab のマージリクエストとして渡す構成を説明します。検知からマージまでの流れと、各段を誰が閉じるかを追います。ここで使うライブテストの数値は、[Anna Cyganik 氏（Software Mind）の CNCF Blog](https://www.cncf.io/blog/2026/11/30/from-runtime-alert-to-merge-request-an-ai-agent-that-mitigates-kubernetes-threats-with-falco-and-kyverno/)（2026-11-30）が、1 つの試験シナリオとして自己申告したものです。

![記事の全体像](/images/falco-kyverno-cncf-io-2026-p7_20261201/overview.png)
*この記事の全体像。以下、順に解説します。*

## Falco の実行時アラートを Kyverno のマージリクエストへつなぐ構成とは

この構成は、実行時に上がったアラートを、クラスタへ直接適用せず、人がレビューできる Git の差分にします。

Falco は、システムコールと Kubernetes の監査イベントを、Falco が配るルールと、それに対する例外へ当ててアラートにする仕組みです。システムコールは、プログラムがカーネルへ出す処理の依頼です。疑わしいかどうかは、Falco のルールが決めます。ブログは、この判断に AI を入れないと書いています。

ブログは Falcosidekick と k8saudit プラグインを併記しています。Falcosidekick は、Falco が HTTP で出したイベントを、設定した通知やログの先へ転送する仕組みです。k8saudit は、API サーバが記録した監査イベントを、Falco の入力に足すプラグインです。検知から採点までの矢印のどこに入るかは、ブログが書いていません。

ノイズを落とすのは、決定的なコードです。プラットフォームの例外、同じアラートの重複、ルールと資源ごとのノイズ予算で、大規模言語モデルを呼ぶ前に落とします。プラットフォーム例外は、その呼び出し前にコードが落とす除外です。あとに出る、緩和へ進むときのプラットフォーム名前空間の除外とは、段が別です。ノイズ予算は、同じルールや同じ資源からの繰り返しに掛ける上限です。資源は、クラスタに置かれる名前付きの対象です。

同じワークロードのアラートは、1 件のインシデントにまとまります。インシデントは、その束ねた 1 件です。ワークロードがどの大きさの対象かは、ブログが書いていません。攻撃 1 件につき、マージリクエストは 1 件です。インシデント 1 件と攻撃 1 件が同じものかは、ブログが書いていません。マージリクエストは、GitLab 上で差分をレビューし、取り込んでもらう依頼です。残ったインシデントを採点するのは、FastAPI と LangGraph で組んだエージェントです。FastAPI は、Python で HTTP の API を書くフレームワークです。LangGraph は、状態を持つエージェントを組むためのオーケストレーションのフレームワークです。モデルは Azure OpenAI です。

risk は危険の度合いです。confidence は確からしさです。二つは別の値です。文脈が足りないときは confidence を下げ、risk は下げません。ブログは、不確実なものは一段深く見て、リスクが高いものは票を足す、と書いています。一段深く見ることと、票を足すことの手順は、ブログが書いていません。

緩和へ進むかも、コードが決めます。条件は四つです。risk が 0.8 以上であることです。confidence が 0.7 以上であることです。偽陽性らしいものを除くことです。何をもって偽陽性らしいとするかは、ブログが書いていません。対象がプラットフォーム名前空間の外であることです。偽陽性は、脅威ではないのにアラートが鳴ることです。プラットフォーム名前空間は、ブログがクラスタ基盤側として常に除外する範囲です。

閾値を超えたインシデントだけ、エージェントが修正案を書きます。中身は、攻撃手順に紐づく Kyverno の検証と、ワークロードを硬くしたマニフェストです。硬化したマニフェストは、攻撃手順に紐づく権限や書き込みを狭くした版です。Kyverno は、Kubernetes の資源にポリシーを当てて違反を検証する仕組みです。

ガイドラインには、Pod Security Standards の Restricted と、NIST SP 800-190 を使います。Pod は、Kubernetes でコンテナを動かす最小の単位です。Restricted は、Kubernetes が定める Pod のセキュリティ基準の一区分です。非 root での実行を含みます。NIST SP 800-190 は、ルートファイルシステムを読み取り専用にし、書き込みを定義済みのディレクトリへ隔離する、と書いています。

書いた案は、Kyverno CLI が、動いているクラスタの資源へ当てます。Kyverno CLI は、ポリシーを資源へ適用して結果を見るコマンドです。合格は三条件です。今のワークロードは、ポリシー検証で失敗します。ここでの失敗は、そのワークロードがポリシーに合わない、という意味です。硬化した版は成功します。Deny でも、他のワークロードを拒否しません。三条件を満たさないときは、モデルへ戻り、試行は最大 3 回です。

Deny は要求を拒む動作です。Audit は拒まず記録する動作です。ブログはこの二つを使い分けます。他のワークロードに影響がないときだけ Deny を選びます。影響があるときは、範囲を狭めるか、Audit にします。

人はレビューし、コメントできます。エージェントは答え、再検証し、新しいコミットを push します。マージするのは人です。人がマージすると、いつもの CI、または Argo CD や Flux が、ほかの変更と同じ経路で適用します。Argo CD と Flux は、Git の内容をクラスタへ合わせる経路として、ブログが挙げているものです。

適用後、Kyverno は非準拠のワークロードを拒否するか、エージェントへ報告する、とブログは書いています。拒否と報告が同時か、どちらか一方かは、ブログが書いていません。エージェントの ServiceAccount は読み取り専用です。ServiceAccount は、Pod 内の処理が Kubernetes API を呼ぶときに使うアカウントです。ブログは、クラスタへの書き込みは Git、人のマージ、既存のパイプラインを通る、と書いています。

統合層は、Python（FastAPI と LangGraph）、Azure OpenAI、PostgreSQL、GitLab です。PostgreSQL は関係データベースです。ブログの原則は、AI が提案し、決定的なコードが検証し、人が決める、です。

CNCF のプロジェクトページでは、Falco は 2018-10-10 に受理、2020-01-08 に Incubating、2024-02-29 に Graduated です。Kyverno は 2020-11-10 に受理、2022-07-13 に Incubating、2026-03-16 に Graduated です。受理、Incubating、Graduated は、そのページがこの順で載せる成熟段階の名前です。

一周は、検知から Git への差分、人のマージ、そのあとの適用です。エージェントは採点と修正案を受け持ち、クラスタ API への書き込みは受け持たない、とブログは書いています。

```mermaid
flowchart TD
  falco["Falco がシステムコールと<br/>監査イベントを送る"] --> filter["コードがノイズと<br/>予算で落とす"]
  filter --> triage["エージェントが risk と<br/>confidence を分ける"]
  triage --> gate["コードが閾値と<br/>名前空間除外で通す"]
  gate --> draft["エージェントがポリシーと<br/>硬化マニフェストを書く"]
  draft --> cli["Kyverno CLI が<br/>三条件をライブ資源へ当てる"]
  cli --> mr["GitLab の<br/>マージリクエスト"]
  mr --> human["人がレビューして<br/>マージする"]
  human --> ship["CI または Argo CD や<br/>Flux が適用する"]
  ship --> adm["Kyverno の admission が<br/>Deny または Audit で効く"]
```

admission は、資源を保存する前の作成と更新のリクエストを検査する入口です。

決定の所有者は、ブログの表では次のとおりです。

| 決定 | 所有者 | 作り方 |
| --- | --- | --- |
| このイベントは疑わしいか | コード（Falco のルール） | Falco が配るルールと例外を、カーネルのイベントへ当てる |
| 大規模言語モデルを呼ぶ価値があるか | コード | プラットフォーム例外、重複排除、ルールと資源ごとのノイズ予算 |
| どれだけ危険で、どれだけ確かか | エージェント | risk と confidence は別。不確実なら一段深く、高リスクは票を足す |
| 緩和が要るか | コード | risk が 0.8 以上、confidence が 0.7 以上、偽陽性らしくない、プラットフォーム名前空間の外 |
| 修正の中身は何か | エージェント | 攻撃手順に紐づく Kyverno の検証と、ワークロードの硬化 |
| 効き、他を壊さないか | コード（Kyverno CLI） | 現行はポリシー検証で失敗、硬化版は成功、他のワークロードは拒否されない |
| 拒否するか、記録するか | エージェントが提案し、コードが強制する | 他に影響がなければ Deny。あれば狭めるか Audit |
| 載せるか | 人 | レビュー、コメントでの差し戻し、マージ |

## 注意点

ライブテストの数値は、1 シナリオの自己申告です。対象は 3 ノードの試験クラスタと、OS コマンドインジェクションを持つ demo-shop です。OS コマンドインジェクションは、外部入力を OS のコマンドとして実行させてしまう欠陥です。同じ秒にアラートが 2 件、risk は 0.98 と 0.99、初回のマージリクエストまで 1 分 45 秒、他ワークロードへの影響は 0、コメントから再検証のコミットまで約 50 秒、適用後に同じ exploit を再実行した残存アラートは 0、とブログは書いています。アラート 2 件と risk の二つの値が、1 件のインシデントへ束ねる前のものかは、ブログが書いていません。書いているのは、初回のマージリクエストまでの時間です。exploit は、その欠陥を突く手順を実行することです。ブログ自身が、これは可能であることの提示であり、本番の平均ではない、と書いています。

2026-12-01 時点で、このエージェントの公開リポジトリは確認できませんでした。ブログは merge request と書くので、GitLab 上の公開されていないプロジェクトに置かれている可能性は残ります。0.8 と 0.7 を較正した混同行列や、偽陽性率はブログの外にありません。混同行列は、予測と実結果の対応表です。本番ではその率と、無修正で採用されたマージリクエストの割合を追え、とブログは書いています。値は載せていません。不確実なものを一段深く見ることと、高リスクに票を足すことの手順も、ブログにはありません。

NIS2 と DORA への言及は、決定が Git とアプリケーションのデータベースに残る、という記録の話です。条文との対応表ではありません。

「人と同じ承認規則を通る」は、GitOps の一般論として書かれています。GitOps は、変更を Git に載せてからクラスタへ適用する運用の呼び方です。ライブテストが示したのは、レビューコメントと、そのあとの push と、マージ後の適用です。保護ブランチや必須承認の設定は、ブログにありません。

再試験のコマンド結果も自己申告です。admission は `runAsNonRoot must be true` で拒否しました。`runAsNonRoot` は、非 root で実行することを求める設定です。同じ exploit は uid 10001 で動きました。`/etc/shadow` は Permission denied でした。`/tmp/kworker` への書き込みは Read-only file system でした。拒否されたリクエストと、uid 10001 で動いたプロセスが同じ Pod かは、ブログが書いていません。コードの欠陥は残り、開発者が直す、とも書いています。Falco の残存アラート 0 は、その自己申告の成功指標です。ルールが鳴らなかったことは、欠陥が消えたことと同じではありません。これは、この試験で起きた結果ではなく、Falco 一般の注意です。ドロップしたシステムコールは、カーネル側のバッファが満杯で、ユーザ空間へ渡しきれなかったイベントです。落ちると、Falco がプロセス、ファイル、コンテナのメタデータを組むのに失敗し得ます。そのメタデータに依存するルールにも影響し得ます。公式ドキュメントがそう書いています。

CLI の三条件は、ブログが合格と定めた条件です。[`kyverno apply --cluster`](https://kyverno.io/docs/kyverno-cli/reference/kyverno_apply/) の公式の定義は、現在の kubeconfig が指すクラスタの資源へポリシーを当てることです。kubeconfig は、接続先のクラスタを書く設定ファイルです。このコマンドは、admission webhook そのものではありません。admission webhook は、API サーバが保存前に呼ぶ検査の入口です。

ブログの Deny と Audit は、classic ポリシーの Enforce より、CEL の `validationActions` にある Deny と Audit に語が近いです。語が近いことは、試験の方式が CEL だったという特定ではありません。classic は、Kyverno が以前から使うポリシーの書き方です。Enforce は、その classic で、違反する作成と更新を拒否する動作の名前です。CEL は、式で検証を書く方式で、Kyverno の移行資料がこの名前を使っています。`validationActions` は、CEL のポリシーで Deny や Audit を指定する欄です。Warn は、その欄に書ける、拒否せず警告する指定です。Warn はブログにありません。

確認した Kyverno の説明では、Enforce も Deny も、書く効果は作成と更新の admission です。実行中の Pod を落とすとは書いていません。既存の違反リソースへの、違反が続く更新は、classic では `validate.allowExistingViolations` を false にしたときだけ拒みます。このフィールドは、既存の違反を、その後の更新でも許すかどうかの設定です。CEL 側の移行表は、このフィールドを非対応とし、例外ポリシーを使え、と書いています。例外ポリシーは、指定したポリシーを、特定の資源だけ通すための資源です。ブログはこのフィールドを出していません。ブログは Kyverno の版も書いていません。

v1.18.0 の CLI ソースは、classic の operation を Create から始めます。operation は、Create や UPDATE などのリクエストの種類です。values で `request.operation` を渡したときだけ UPDATE にします。values は、CLI に渡す入力値です。CEL 経路は Create 固定で、他の operation は TODO と書いています。2026-12-01 の main では、UPDATE の oldObject はその資源自身です。API サーバが見た更新前のオブジェクトではありません。

公開の報告として、[kyverno/kyverno#18255](https://github.com/kyverno/kyverno/issues/18255)（未クローズ）は、`--cluster` が API group の違う同名資源を落として exit 0 になり得る、と書いています。API group は、資源の種類を分けるグループ名です。名前が同じでもグループが違う資源は別物です。exit 0 は、コマンドが成功として終了することです。起票者は webhook のバイパスとは主張せず、実クラスタは未試験と書いています。[kyverno/kyverno#18916](https://github.com/kyverno/kyverno/issues/18916)（未クローズ）は、到達不能なクラスタで exit 0 になる、と書いています。報告バイナリは v1.20.0-rc.1 です。どちらも、このライブテストのバイナリで起きた、とは確認できません。

読み取り専用のルートファイルシステムは、Restricted の公式表（dateModified 2026-10-16）にありません。非 root は Restricted にあります。NIST SP 800-190 の読み取り専用と書き込みの隔離は、Restricted の要求そのものではありません。読み取り専用ルートは、ネットワークや環境変数や、Restricted が許す emptyDir への書き込みを止めません。emptyDir は、Pod がいる間だけ存在する空のボリュームです。NIST の文は、書き込みの隔離であり、欠陥の消滅ではありません。

Falco 本体の出力は、標準出力、ファイル、syslog、起動したプログラム、HTTP または HTTPS です。クラスタへの修復は、その一覧にありません。Pod の停止や削除を含む修復の action は、Falco Talon 側にあります。Falco Talon は、Falco のアラートの次に応答を実行する別の仕組みです。ブログの経路は Talon ではありません。Talon が Incubating の応答エンジンであることは、マージリクエスト方式が公式の標準応答だという意味にはなりません。

クラスタの ServiceAccount が読み取り専用でも、エージェントはマージリクエストのブランチへコミットを push しています。開く権限と、ブランチへ書く権限は別です。トークンの権限一覧はブログにありません。

GitLab の承認設定のページは、有料プランの Premium と Ultimate 向けです。そのページは、既定では各コミットの Git author と committer がマージリクエストを承認できる、と書いています。コミットを足した利用者の承認を禁じる設定と、コミット追加で承認を全部外す設定は、そこに並ぶ項目です。ライブテストは、どちらが有効だったかを示していません。Developer は、GitLab のロールの名前です。その公式説明は、非保護ブランチへの push と、マージリクエストの作成と、CI の実行です。試験のエージェントがそのロールだったかは、ブログが書いていません。保護ブランチへの push を誰に許すかは、試験の設定からは読めません。

コミュニティの名指し批判は、2026-12-01 の Issue 検索、Hacker News の story 検索、実装リポジトリの検索では見つかりませんでした。Hacker News は、技術の話題を扱う掲示板です。公開実装が無いので、反論の置き場もありません。見つからないことは、数値の正しさではありません。

ブログからまだ読めないことは、次のとおりです。

- 0.8 と 0.7 は、どのデータで決めたか。偽陽性をどの率で通すか。
- 試験の Kyverno は classic の Enforce か、CEL の Deny か。版は何か。
- GitLab はどの版で、ブランチは保護されていたか。コミット追加で承認は落ちるか。エージェントにマージ権限は無いか。
- 「Kyverno がエージェントへ報告する」は、常に報告が戻る仕組みか、ブログの一文か。
- ソース、プロンプト、生成された ClusterPolicy は公開されるか。ClusterPolicy は、クラスタ全体に効く Kyverno のポリシー資源です。
- 適用後に、動いている侵害済みの Pod を誰が再起動するか。ポリシーはそれをしません。

## エージェントが閉じてよい段

上の決定表のうち、ブログがエージェントに閉じさせているのは、採点、起草、検証のやり直し、マージリクエストの作成、コメント後の再検証コミットです。マージリクエストを開くときは、経緯、理由、限界、検証結果を添えます。人が必須なのはマージです。コメントは人が使ってよい段です。使わなければ、エージェントはその段を開きません。

この分け方は、クラスタへ書かないことと、Git のブランチへ書かないことを同じにしません。コメント後の push はブログにあります。承認が自動で落ちるかは、注意点で見た GitLab の有料設定であり、試験では未記載です。

採用する境界は、出力を検知、ポリシー差分、マージに分けることです。マージはセキュリティ側に残します。エージェントのクラスタ権限は読み取りに限ります。成果物はクラスタへの直接適用ではなく、レビューできる差分です。決定の表は、自動で検査できる段をコードに、検査できない最終の掲載を人に分けています。Falco 公式の出力はアラートの送出までです。Talon は別経路でクラスタへ書きます。マージリクエスト方式は、その経路より書き込み先が狭いです。これは公式の標準応答だという意味ではありません。

## 影響範囲は今ある他のワークロードで切る

ブログが実装している単位は、脅威の種類でも、名前空間でもありません。検証の時点で、提案したポリシーが拒否する、ほかの実行中ワークロードの集合です。この集合は、その時点でクラスタにある資源の一覧、つまりインベントリに対する評価です。名前空間は、プラットフォーム名前空間を常に除外する粗いフィルタとしてだけ出ます。MITRE の技法は採点の説明です。マージしてよいかの条件には出てきません。MITRE の技法は、攻撃手順につける分類ラベルです。インシデントの束ね方も別です。同じワークロードのアラートを 1 件にまとめるのであって、同じ技法のクラスタ全体を 1 件にはしません。

脅威の種類を単位にすると、技法のラベルを、ポリシーをどこへ効かせるかの境界にしてしまいます。同じ技法でも、一致するワークロードの数はポリシーの `match` 次第で変わります。`match` は、ポリシーをどの資源へ当てるかを書く条件です。イメージは、コンテナを作るもとになる成果物です。名前空間を単位にすると、緩和へ進めるかの判定は次の二つを区別しません。その名前空間の中で広く一致するポリシーと、名前空間の外にある同じイメージです。

「他が 0」であることは、次を示しません。

- ポリシーが攻撃手順を表していること。発火した Pod の名前だけに一致させれば、ほかの実行中ワークロードは構造上 0 件になります。
- これから作られる同種のワークロードや、別の名前空間にある同じイメージを拒むこと。評価対象は今ある資源です。
- 偽陽性ではないこと。新しいポリシーが今のオブジェクトを拒否すれば、三条件のうち「現行は失敗」は満たせます。失敗は脅威の確認ではなく、そのオブジェクトがポリシーに合わない、という意味です。
- 動いているプロセスが止まること。admission は保存前のリクエストを拒みます。侵害済みの Pod は、ポリシーを適用しても残り得ます。classic の既定の説明では、違反が続く更新も許します。

影響範囲を決めるときは、ブログの単位を採ったうえで、レビューで `match` の広さを見ます。見る対象は、Pod 名やその場の引数ではなく、攻撃手順に紐づくイメージ、capability、securityContext です。capability は、コンテナに足す Linux の権限です。securityContext は、実行ユーザや特権の設定です。名前空間の除外は残してよいです。それだけで Deny を許す単位にはしません。

## 採用するなら足す条件

ブログが閉じていない条件は、採用側で足します。

1. コメント後の push は、新しい差分として人が見ないうちにマージしません。GitLab の Premium または Ultimate なら、コミット追加で承認を外すか、コミットを足した利用者の承認を禁じます。
2. CLI の合格を、admission webhook の合格と同一視しません。更新の operation と oldObject、API group、リクエストの主体を、別の確認に残します。リクエストの主体は、そのリクエストを出した利用者です。利用者には、ユーザ名、グループ、ロールが含まれます。Kyverno CLI では、これらを user-info として別に渡せます。CLI の合格は、webhook が同じ主体を見ることの確認にはなりません。ライブテストが user-info を渡したかは、ブログが書いていません。
3. 動いている Pod は、このポリシーでは落ちません。再起動が要るなら、マージの外で人が決めます。
4. 読み取り専用ルートを、Restricted の要求として書きません。非 root とは分けてレビューします。
5. 0.8 と 0.7 は、未較正の設計値としてレビュー項目に残します。公開の較正が無い間は、本番の期待値にしません。

適用後の確認は、脆弱な設定の admission 拒否と、意図したコントロールの再試験にします。コントロールは、非 root や読み取り専用のように、入れた制限です。Falco の残存アラート 0 だけを、欠陥が消えた証拠にしません。実行時のログを見ることは、admission の外を見るので要ります。見る中身は、意図したコントロールが効いたかであり、アラートが無いことだけではありません。

硬化は exploit の余地を狭くし、コードの欠陥は残る、とブログは書いています。

この条件をやめるのは、次のどちらかのときです。公開実装で、0.8 と 0.7 の較正と GitLab の権限と、CLI と webhook の差を埋めた試験が読めるようになったときは、数値の扱いだけを見直します。エージェントにマージ権限、またはクラスタへの書き込みを渡す設計なら、この境界は採用しません。Talon のように、検知の次で Pod を止める方式は、別の権限判断です。

## まとめ

検知、ポリシー差分、マージの三段に分けます。マージ権限はセキュリティ側に残し、エージェントのクラスタ権限は読み取りに限ります。影響範囲の単位は、提案ポリシーが検証時点のインベントリで拒否する他のワークロードにします。脅威の種類はレビュー用の説明に留め、名前空間はプラットフォームの除外に使います。適用後は、脆弱な設定が admission で拒否されることと、意図したコントロールの再試験で確認します。Falco が黙ったことだけを、欠陥が消えた証拠にはしません。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Anna Cyganik, Software Mind. "From runtime alert to merge request." CNCF Blog. 2026-11-30.](https://www.cncf.io/blog/2026/11/30/from-runtime-alert-to-merge-request-an-ai-agent-that-mitigates-kubernetes-threats-with-falco-and-kyverno/)
- [CNCF. Falco project page.](https://www.cncf.io/projects/falco/)
- [CNCF. Kyverno project page.](https://www.cncf.io/projects/kyverno/)
- [Falco. Outputs.](https://falco.org/docs/concepts/outputs/)
- [Falco. falco.yaml on master.](https://github.com/falcosecurity/falco/blob/master/falco.yaml)
- [Falco. Dropped events.](https://falco.org/docs/concepts/event-sources/kernel/dropped-events/)
- [Falcosidekick. README.](https://github.com/falcosecurity/falcosidekick)
- [Falco. Kubernetes Audit Events plugin.](https://github.com/falcosecurity/plugins/blob/main/plugins/k8saudit/README.md)
- [LangGraph. README.](https://github.com/langchain-ai/langgraph)
- [Falco Talon. README.](https://github.com/falcosecurity/falco-talon)
- [Falco Talon. Actionners.](https://falco-talon.github.io/docs/actionners/list/)
- [Kubernetes. Pod Security Standards.](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Kubernetes. Validating admission policy.](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)
- [Kyverno. Validate rules（1.18）.](https://release-1-18-0.kyverno.io/docs/policy-types/cluster-policy/validate/)
- [Kyverno. Applying policies.](https://kyverno.io/docs/guides/applying-policies/)
- [Kyverno. kyverno apply reference.](https://kyverno.io/docs/kyverno-cli/reference/kyverno_apply/)
- [Kyverno. Migration to CEL.](https://kyverno.io/docs/guides/migration-to-cel/)
- [Kyverno. Policy Exceptions.](https://kyverno.io/docs/guides/exceptions/)
- [Kyverno CLI. kyverno create user-info.](https://kyverno.io/docs/kyverno-cli/reference/kyverno_create_user-info/)
- [Kyverno CLI source, tag v1.18.0, policy_processor.go.](https://github.com/kyverno/kyverno/blob/v1.18.0/cmd/cli/kubectl-kyverno/processor/policy_processor.go)
- [Kyverno CLI source, main の operation.](https://github.com/kyverno/kyverno/blob/main/cmd/cli/kubectl-kyverno/processor/operation.go)
- [kyverno/kyverno#18255.](https://github.com/kyverno/kyverno/issues/18255)
- [kyverno/kyverno#18916.](https://github.com/kyverno/kyverno/issues/18916)
- [NIST. SP 800-190.](https://doi.org/10.6028/NIST.SP.800-190)
- [GitLab. Merge request approval settings.](https://docs.gitlab.com/user/project/merge_requests/approvals/settings/)
- [GitLab. Permissions.](https://docs.gitlab.com/user/permissions/)
