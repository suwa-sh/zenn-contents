---
title: "Fairwindsの事例に見るKubernetesのCVE対応と更新単位"
emoji: "🔐"
type: "tech"
topics: ["Kubernetes", "Security", "DevOps", "SRE"]
published: false
---

2026年12月23日、Fairwinds の Director of Engineering（SRE 担当）である Munib Ali 氏が、CNCF Blog に [Remediating CVEs across the stack](https://www.cncf.io/blog/2026/12/23/remediating-cves-across-the-stack/) を公開しました。マネージド Kubernetes のフリートで、2026年9月から11月に公開された脆弱性を、データプレーン、クラスターアドオン、ノード OS、周辺ツールにまたがって直した記録です。この記事では、その記録から、CVE の件数と実際の更新作業がずれる仕組み、修正を待つ時間と展開を待つ時間の分け方、AI が作る修正プルリクエストの受け入れ方を整理します。掲載元は Fairwinds による CNCF Member Post です。

![記事の全体像](/images/fairwinds-kubernetes-devops-p6_20261225/overview.png)
*この記事の全体像。以下、順に解説します。*

## Fairwindsの複数レイヤー脆弱性対応とは

Fairwinds はマネージド Kubernetes を提供する事業者です。同じ期間に、次の層を同時に直しています。

| 層 | 報告された対象 |
|---|---|
| データプレーン | Envoy、kgateway（Envoy とは別の成果物） |
| クラスターアドオン | cert-manager、metrics-server、Argo CD、Amazon EFS CSI Driver、Amazon EKS network policy agent、AWS Private CA Connector for Kubernetes、Kyverno |
| ノード OS | GKE Container-Optimized OS、Bottlerocket、Ubuntu、Linux カーネル |
| 周辺ツール | AWS SSM Agent、AWS SDK for Go v2、GitLab CE/EE |

**更新単位**は、CVE の件数ではなく、実際に展開するリリースや成果物です。イメージ、Helm chart、AMI がこれに当たります。1 つの更新単位に複数の CVE が入り、1 つの CVE が複数の更新単位に分かれることがあります。

完了した 21 件の CVE 修正のうち 13 件は、2026年9月21日公開の Envoy セキュリティリリースに入っていました。1.36.10、1.37.6、1.38.4、1.39.1 は、併存する保守系列ごとの修正版です。走っている系列ごとに、その系列の修正版へ上げます。Fairwinds は、このリリースに含まれる修正をマネージドフリートの 92% に適用したと報告しています。CVE ID は `CVE-2026-73511` から `CVE-2026-73513`、`CVE-2026-73546` から `CVE-2026-73553`、`CVE-2026-50572`、`CVE-2026-48521` です。中身は HTTP/3 の use-after-free と NULL 参照、共有バックエンドのレスポンス汚染、RBAC の迂回、管理用の統計画面（Admin Stats）の XSS などです。

逆に、1 つの事象が複数の層へ分かれた例が eMudhra の中間 CA です。**eMudhra 中間 CA の鍵危殆化**は、中間認証局の鍵が信頼できなくなった事象で、識別子は `CVE-2026-111943`（2026年10月21日公開、Mozilla Bugzilla [2083449](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449)）です。対応先は GKE ノード、cert-manager、metrics-server、Bottlerocket ノード、Ubuntu ノードの 5 系統に分かれました。Go の `crypto/x509` は、この 5 系統の追加ではなく、cert-manager と metrics-server のコンテナイメージを再ビルドする理由です。ノードの入れ替えと、コンテナイメージの再ビルドの両方が必要になります。

同じ OS でも、配布経路で修正版の出る時刻がずれます。Bottlerocket では、Karpenter 向けの更新 AMI（報告例は `v1.68.0`）が、EKS Managed Node Group 向けの公式イメージより先に使えました。**Karpenter** はノードを需要に応じて起動するオートスケーラー、**EKS Managed Node Group** は EKS がノード群の入れ替えを管理する機能です。待ち時間を見るときは、OS 名ではなく経路ごとに行を分けます。

段階的な展開の実例は、Brotli デコンプレッサの脆弱性です。通称は http2shell、識別子は `CVE-2026-111497`（2026年10月22日公開）です。攻撃の主な経路は、Brotli のデコンプレッサフィルタを有効にしているときです。Envoy の修正系列は 1.36.12 から 1.40.0 です。これは kgateway の版ではありません。kgateway は別の成果物で、その展開は 2026年10月26日の午前に非本番へ着手して同日午後に終え、翌 10月27日の夕方までに全本番への適用を終えています。

展開の広さもコンポーネントごとに違います。EKS network policy agent、SSM Agent、EFS CSI Driver、AWS Private CA Connector for Kubernetes は、影響を受けるクラスタの全体へ展開しました。AWS SDK for Go v2 の DoS（`CVE-2026-89090`、2026年9月11日公開）と GitLab CE/EE の 2 件（`CVE-2026-15723`、`CVE-2026-110264`）は、一部の顧客クラスタだけが対象です。Argo CD（`CVE-2026-55797`、2026年10月9日）は SSH リポジトリ向けプロキシ設定（HTTP、HTTPS、SOCKS5）に、EFS CSI Driver（`CVE-2026-85781`）は既定ではない `--delete-access-point-root-dir=true` に、露出が寄っています。Kyverno（`CVE-2026-122313`、2026年11月5日）もフリート全体が一律の対象ではありません。

CVE と更新作業の関係は、次の 3 層で表せます。

```mermaid
flowchart LR
    subgraph detect ["1. 検知"]
        CVE["CVE と勧告"]
        COMP["依存コンポーネント"]
    end
    subgraph unit ["2. 更新単位"]
        UP["修正待ち"]
        ART["修正版"]
    end
    subgraph deploy ["3. 展開"]
        WAIT["展開待ち"]
        TARGET["対象クラスタ"]
        DONE["適用済み"]
    end
    CVE -->|"複数件が 1 リリース"| ART
    CVE -->|"1 事象が複数系統"| COMP
    COMP -->|"修正版が未公開"| UP
    UP -->|"上流が公開"| ART
    ART -->|"非本番から展開"| WAIT
    WAIT -->|"デプロイ"| TARGET
    TARGET --> DONE
```

**修正待ち**は、上流が修正版を出すまで、または自分の配布経路に成果物が届くまでの時間です。**展開待ち**は、修正版を入手したあと、検証、メンテナンス枠、プルリクエストの承認で止まっている時間です。件数の列とは別に、この 2 つの待ちを記録します。

## 注意点

CNCF Blog の記録は、件数と作業量がずれる具体例として読めます。フリート運用の達成水準や、他社が同じ比率を再現できる証拠としては読めません。

会員企業による寄稿であり、CNCF の独立監査ではありません。記事の末尾には自社サービスへの誘導があります。成功した展開が中心で、展開中の障害、顧客合意の難航、緊急ロールバックの詳細は書かれていません。

開示された比率には分母がありません。記事は「21 件完了」「17 件が展開率 80% 超」「Envoy は 92%」と述べます。フリートのクラスタ数、顧客数、ノード数、ダウンタイム、ロールバック件数、公開から展開完了までの時間、SLA の遵守率、投入工数は書かれていません。比率だけでは成熟度を比べられません。

本文の「21 件完了」と、表「CVEs Covered by the Response」の件数は定義がずれています。表は 12 コンポーネント行に、合計 25 件の CVE ID を並べています。これらの ID は [MITRE CVE API](https://cveawg.mitre.org/) 上に登録があります。差分の 4 件が未完了なのか、重複や対象外なのかは、記事の中で定義されていません。公開日の幅は 2026年9月4日から 11月5日です。

未適用の残りも残っています。Envoy のリリースでも 8% のクラスタは未展開です。完了した 21 件のうち 4 件（約 19%）は展開率 80% 未満です。侵害は、顧客固有の設定、バージョン固定、メンテナンス枠の制約がある環境から起きやすいものです。平均の展開率は、残りの環境の危険の低さを保証しません。

## CVEの件数と更新作業がずれる形

2026年9月4日から 11月5日に公開されたこの一群を、件数と更新作業で並べると、ずれ方は 4 つに分かれます。

| 形 | 代表 | 作業として何が起きるか |
|---|---|---|
| 多対一 | Envoy の 13 CVE。すべて 2026年9月21日公開。修正版は 1.36.10、1.37.6、1.38.4、1.39.1 | 13 件は 1 つのセキュリティリリースに入る。中に系列ごとの修正版が 4 つあり、各クラスタは今の系列の版へ上げる。件数を数える作業行は 1 つに束ねる。件数だけ数えると作業量が約 13 倍に見える |
| 一対多 | eMudhra。`CVE-2026-111943`、2026年10月21日公開 | 1 件が GKE COS、cert-manager、metrics-server、Bottlerocket、Ubuntu の 5 系統に分かれる。ノード更新とイメージ再ビルドの両方がある |
| 経路差 | Bottlerocket の eMudhra 対応 | 同じ OS でも Karpenter 用 AMI と Managed Node Group の公式版で、修正版の出る時刻がずれる。設定による露出の差とは別である |
| 環境が限られる | Go SDK `CVE-2026-89090`（9月11日）、GitLab `CVE-2026-15723`（10月21日）と `CVE-2026-110264`（10月22日）、Argo CD `CVE-2026-55797`（10月9日）、Kyverno `CVE-2026-122313`（11月5日）、Brotli の `CVE-2026-111497`（10月22日） | 一部クラスタ、特定機能、有効にしたフィルタだけが対象になる。Brotli はデコンプレッサフィルタが有効なときが主な攻撃経路である。全件を同じ作業規模で数えると、優先度が歪む |

件数を監査の時計として残しつつ、作業の行は更新単位に寄せます。次節の表が、その分け方です。

## 修正待ちと展開待ちを分ける

CVE だけの表では作業量も詰まりも見えません。更新単位だけに寄せると、CVE 単位の期限を監査に示せません。両方を別の行として持ち、同じデータ源から結びます。

| 軸 | 主な項目 | 持つ理由 |
|---|---|---|
| 脆弱性 | `cve_id`、公開日、深刻度、**KEV**（CISA が悪用を確認した脆弱性の一覧）への掲載、期限、到達条件 | PCI DSS、FedRAMP、CISA の指令は CVE 単位で時計が進む。特定フィルタが有効なときだけ到達する、といった前提も残す |
| 更新単位 | `update_unit_id`、コンポーネント、層、上流の状態、修正版、成果物の参照 | 複数 CVE を `envoy-1.39.1` のような 1 つの作業に束ね、展開の回数を数える |
| 待ち | `blocking_stage` | 上流が未公開の待ちと、手元にあるのに検証や枠で止まっている待ちを混ぜない |
| 展開先 | 非本番か本番か、ノードの種類、展開率、未適用の一覧、例外番号 | 92% の残り 8% を、クラスタ名と例外理由まで追う |

`blocking_stage` は次の 5 つに分けます。

| 値 | 意味 |
|---|---|
| `waiting_upstream` | 上流が修正版をまだ出していない |
| `waiting_distribution` | 修正版はあるが、自分の配布経路にまだ載っていない |
| `waiting_validation` | 成果物はあるが、検証が終わっていない |
| `waiting_rollout` | 検証は済み、メンテナンス枠や承認で展開が止まっている |
| `deployed` | 対象への展開が終わっている |

次の表は、開示された更新単位だけの記入例です。CVE ごとの期限は前の表の「脆弱性」の行に残し、ここには畳んで載せていません。GKE ノードと Ubuntu は 5 系統の一部ですが、経路ごとの待ちが記事に無いので行にしていません。展開率は開示された数値だけを書き、未開示の分母は空欄です。

| 更新単位 | 紐づく CVE | 対象と経路 | `blocking_stage` と開示された結果 |
|---|---|---|---|
| `UU-2026-09-envoy` | Envoy の 13 件 | 該当クラスタ。1.39.1 は 4 つの修正版の例であり、全クラスタをこの版にする意味ではない | 開示された 92% は `deployed`。残り 8% の `blocking_stage` も理由も記事に無い |
| `UU-2026-10-kgw-br` | `CVE-2026-111497` | kgateway。非本番のあと本番 | `deployed`。10月26日に非本番、10月27日夕方までに本番 |
| `UU-2026-10-emudhra-br-karp` | `CVE-2026-111943` | Bottlerocket。Karpenter 向け AMI `v1.68.0` | `waiting_rollout` のあと `deployed`。公式の Managed Node Group より先に展開できる |
| `UU-2026-10-emudhra-br-mng` | 同じ CVE | Bottlerocket。Managed Node Group の公式イメージ | 先に `waiting_distribution`、そのあと `deployed` |
| `UU-2026-10-emudhra-addon` | 同じ CVE | cert-manager と metrics-server | `deployed`。非本番のあと、該当クラスタへ展開完了 |

この表を手入力のスプレッドシートにすると、Pod、ノード、イメージが変わるたびに古くなります。スキャナが持つ CVE と、人が書く表が二重になります。実運用では、SBOM とコンテナスキャナ（Trivy や Grype など）と、GitOps の稼働リビジョン（Argo CD や Flux）から、`cve_id`、成果物、対象環境の組を自動で作ります。`blocking_stage` の 5 つの値のどれにするかは、スキャナの出力だけでは決まらないので、人が選びます。例外や是正計画の番号（`exception_or_poam_id`）も人が入れます。

監査の期限は、更新単位へ寄せたあとも CVE の行に残します。PCI DSS v4.0.1 の要件 6.3.3 は、Critical のパッチをリリースから 1 か月以内に適用するよう求めています。High 以下の期限は要件 6.3.1 に基づく組織の定義です。v4.0 の当初は High も 1 か月の対象でした。FedRAMP の RA-5 は、High を 30 日、Moderate を 90 日、Low を 180 日とし、間に合わないものは是正計画（POA&M）に載せます。CISA の [BOD 26-04](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk)（2026年6月10日発出。BOD 22-01 と 19-02 を置き換え）は、米国連邦文民行政機関に対し、高リスクに露出した資産上の KEV について、最短 3 暦日での対応と、フォレンジックの切り分けを求めています。3 暦日が切り分けにもかかるかは、この記事では区切りません。詳細は [実装ガイダンス](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk) にあります。この指令が、2027年以降の民間の監査（SOC 2、PCI DSS、顧客の点検表）で同じ日数になるかは未確定です。

**VEX** は、その脆弱性が自組織の成果物で悪用できるかを機械可読で示す表明です。**Reachability** は、脆弱なコードまで実行経路が届くかを見る解析です。どちらも優先度の補助に使えます。パッチを省く単独の根拠にはしません。OASIS Open の報告書 *Signal in the Noise*（2025年12月22日）は、年間約 4 万件規模の CVE に対し、VEX の出し方が規格ごとに割れたままだと述べています。規格は CSAF、OpenVEX、CycloneDX、SPDX 3.0 の 4 つで、配り方と見つけ方も揃っていません。Reachability は、コンテナの OS 層で偽陰性を起こしやすいです。実行時にライブラリを読む `dlopen`、サブプロセスやプロセス間通信、他言語の関数を呼ぶ FFI、実行時の設定分岐が理由です。悪用できるのに到達不能と判定し、OS のパッチを省く判断には使えません。ノード OS は、黄金イメージを週次や隔週で全面的に入れ替える **Image Age**（イメージを焼いてからの経過）と組み合わせます。

## AIが作る修正をどの単位で受け入れるか

依存関係の更新ツールや、修正を提案するコーディングエージェントは、CVE ごとにプルリクエストを作ります。未マージのまま通知だけが増えると、人が見なくなります。Envoy の 1 リリースに 13 件が入っていた事実は、束ねる価値を示します。ただし、種類の違う変更を 1 つにまとめ、そのまま自動マージすると、別の事故になります。受け入れは 3 層に分けます。

通常の更新と、緊急のセキュリティ更新はレーンを分けます。通常レーンの 1 つのプルリクエストは、同じエコシステムの同じパッケージだけにします。新しいリリースをすぐ取り込まず、**cooldown**（意図的な待機）を 3 日から 7 日入れます。Dependabot の設定名は `cooldown`、Renovate の設定名は `minimumReleaseAge` です。サプライチェーンの汚染に気づくまでの時間を、この待機に使います。緊急レーンは、KEV に載っている、インターネットへ露出している、悪用手順が公開されている、といったものに限って待機を外します。外しても無条件の自動マージにはしません。署名と来歴の検証（Sigstore、SLSA、公式リリースとの照合）、回帰テスト、非本番への先行展開をゲートにします。

2025年3月15日公開の `CVE-2025-30066` は、`tj-actions/changed-files` の v46 未満で、タグの改ざんにより GitHub Actions のログへ秘密情報が漏れた事例です。2025年から 2026年にかけては、Nx を狙った `s1ngularity` や、npm の `Shai-Hulud` のように、パッケージの配布そのものが侵害される事例が続いています。即時の自動更新は、修正の配送路であると同時に、悪意ある版の配送路にもなります。

ここでいうグループは、複数の依存更新を 1 つのプルリクエストにまとめる設定です。通常更新では、そのまとまりも同じパッケージの中に限るので、別パッケージは入れません。セキュリティ更新も、そのプルリクエストには混ぜません。1 パッケージのテスト失敗が、セキュリティ修正ごと止めるためです。Dependabot と Renovate のグループでは、この停止が放置の原因になります。AI が作った差分を束ねるときは、1 リクエストあたりの変更ファイル数と差分行数に上限を置き、人が差分を読める大きさにします。

上流が 1 リリースに複数の修正を束ねているとき、1 件の非互換で残りまで戻すことになります。Envoy では、v1.37.0 で HTTP の外部認証フィルタ `ext_authz` が拒否レスポンスから `Location` ヘッダを除く退行が報告されています（[envoyproxy/envoy#43475](https://github.com/envoyproxy/envoy/issues/43475)、2026年2月13日報告、close 済み）。v1.40 以降では、プロセスを入れ替えながら接続を維持するホットリスタートの最中に、親プロセスが keep-alive 上で admin の応答を続け、監視のメトリクスが凍る退行が報告されています（[envoyproxy/envoy#49395](https://github.com/envoyproxy/envoy/issues/49395)、2026年11月18日報告、open）。**契約テスト**は、更新の前後で次の振る舞いが同じかを非本番で自動確認することです。確認する項目は、認証ヘッダ、パス正規化、監視メトリクスの取得です。`Location` ヘッダの欠落はヘッダの確認で、メトリクスの凍結は監視メトリクスの取得で見ます。パス正規化は、この 2 つの退行とは別の確認項目です。戻す境界をリリース単位で決めてから本番へ出します。

バッチを大きくすると、レビューはさらに形だけになりやすくなります。ここからの数値は各社の要約経由であり、原集計の再計算結果ではありません。Faros AI の *The AI Productivity Paradox* は、AI 活用の高いチームで平均プルリクエストのサイズが 154% 増、レビュー時間が 91% 増と報告しています。同社の *The AI Engineering Report: The Acceleration Whiplash*（2026）は、レビュー無しのマージが 31.3% 増と報告しています。CodeRabbit の要約では、AI が共作したプルリクエストは、人だけのものと比べてレビュー指摘が約 1.7 倍です。LeadDev と CodeRabbit の *The AI Code Review Report 2026* では、AI が生成したコードを人のコードと同じ深さで理解していると強く確信するエンジニアは 26% でした。この数値を、さらに大きなバッチの安全性の根拠には使いません。

依存更新を束ねる実務は、GitHub の [dependabot.yml](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file) と Renovate の [設定項目](https://docs.renovatebot.com/configuration-options/) に、グループ、待機、脆弱性アラートの項目としてあります。

## この分け方が重い場合

コンポーネントが少なく、更新経路が 1 本の小さなクラスタでは、前節の 4 つの軸を自動で組むより、スキャナの画面と週次の確認で足りることがあります。

ノードを不変にし、週次や隔週で最新の黄金 AMI へ全台を入れ替えられる組織では、OS の CVE を 1 件ずつ追うより、Image Age の期限のほうが負荷は小さくなります。アドオンとデータプレーンは、この入れ替えだけでは閉じません。Envoy や cert-manager の行は残します。

VEX を Kubernetes のアドオンや CNCF プロジェクトがどの規格で添付するか、AI が作る差分の上限とテストの範囲のどの組がレビューの形骸化を防ぐかは、定量の基準がまだありません。未適用が残った理由、ロールバックの発生率、本文の 21 件と表の 25 件の差分定義も、Fairwinds の記事からは分かりません。

直近で手を付けるなら、次の 3 つです。

1. Ingress と Gateway、主要なアドオン、ノード OS の経路を棚卸しし、`update_unit_id` をスキャナと GitOps の出力から作る試行を、1 つのクラスタ群で行う。`blocking_stage` は、その出力に無い事実を人が判定する。
2. Renovate または Dependabot を点検し、通常更新へ 3 日から 7 日の待機を入れる。1 つのプルリクエストは同じパッケージに閉じ、セキュリティ更新と通常更新を混ぜない。差分サイズに上限を付ける。
3. Envoy などの更新手順に、非本番での認証ヘッダ、パス正規化、監視メトリクスの取得を確認する契約テストを入れ、バンドルを戻すときの境界を決める。

## まとめ

Fairwinds が 2026年9月から 11月に実施した対応は、Envoy の 1 リリースに 13 件の CVE が入り、eMudhra の 1 件が 5 系統へ分かれ、Bottlerocket では配布経路ごとに修正版の到着がずれました。件数の増減だけでは、上流が止まっているのか、自組織の展開が止まっているのかは分かりません。

監査用の CVE の行と、作業用の更新単位の行を同じデータ源から作り、待ちを `waiting_upstream` から `deployed` までに分け、未適用の一覧を残します。通常の依存更新は 3 日から 7 日待ち、小さく束ねます。緊急のセキュリティ更新だけ待機を外し、署名、テスト、非本番をゲートにします。VEX と Reachability は優先度の補助にとどめ、ノード OS はイメージの鮮度と組み合わせます。開示された 92% や 80% は、分母と残り 8% の中身が無い限り、他組織の目標値にはしません。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- Munib Ali（Fairwinds）, *Remediating CVEs across the stack*, CNCF Blog, 2026-12-23: https://www.cncf.io/blog/2026/12/23/remediating-cves-across-the-stack/
- MITRE CVE Services API: https://cveawg.mitre.org/
- Envoy Proxy Security Advisories: https://github.com/envoyproxy/envoy/security/advisories
- Envoy の `ext_authz` が `Location` を除く退行: https://github.com/envoyproxy/envoy/issues/43475
- Envoy のホットリスタートで admin のメトリクスが凍る退行: https://github.com/envoyproxy/envoy/issues/49395
- Mozilla Bugzilla 2083449（eMudhra の中間 CA）: https://bugzilla.mozilla.org/show_bug.cgi?id=2083449
- CISA BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk
- CISA BOD 26-04 Implementation Guidance: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk
- OASIS Open, *Signal in the Noise*（2025-12-22）: https://www.oasis-open.org/
- Dependabot の設定（groups と cooldown）: https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file
- Renovate の設定（`minimumReleaseAge` と `vulnerabilityAlerts`）: https://docs.renovatebot.com/configuration-options/
- NVD `CVE-2025-30066`: https://nvd.nist.gov/vuln/detail/CVE-2025-30066
- FedRAMP: https://www.fedramp.gov/
- Faros AI: https://www.faros.ai/
- CodeRabbit: https://www.coderabbit.ai/
- LeadDev: https://leaddev.com/
