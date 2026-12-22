---
title: "KubernetesでエージェントをPodに固定しない実行基盤 Agent Substrate"
emoji: "🧱"
type: "tech"
topics: ["Kubernetes", "AIAgent", "MCP", "Sandbox"]
published: false
---

CNCF Blog（Abdel Sghiouar、2026-12-21）は、コーディング支援、調査ワークフロー、状態を持つ Model Context Protocol（MCP）のツールサーバを、待ち時間の長いワークロードとして挙げています。推論、外部ツール、人の返事を待っているあいだも、メモリとファイルを残したい、という説明です。Agent Substrate は、そのセッションを少数の温かい Worker Pod で運ぶために、Kubernetes の上に置く実行基盤です。

この記事では、Pod とセッションの分け方、スナップショットに残る層、出口と権限の台帳、採用前に見る条件を、同ブログと substrate の main `f9d30e4`（2026-12-21）、リリース [v1.1.0](https://github.com/agent-substrate/substrate/releases/tag/v1.1.0)（2026-12-15）に沿って整理します。main は v1.1.0 より新しいコミットです。

![記事の全体像](/images/cncf-pod-agent-substrate-p3_20261222/overview.png)
*この記事の全体像。以下、順に解説します。*

## Agent Substrateとは

Agent Substrate では、計算の器とセッションの台帳が別のストアに分かれます。温かい Worker Pod のプールは Kubernetes の Deployment として残ります。待ちを含むセッションは Actor として、別の制御プレーンに置きます。Worker Pod は計算の器です。Actor は、その器を間借りするセッションです。

CNCF には 2026-09-28 に Sandbox として入っています（[landscape.yml](https://github.com/cncf/landscape/blob/master/landscape.yml)）。ここでの Sandbox は、プロジェクトの段階の名前です。後述の実行時サンドボックス（gVisor や microVM）とは別です。ライセンスは Apache-2.0 です。公開 API は 1.0 以降、major まで互換を保つと README が宣言しています。最新の GitHub リリースは v1.1.0 です。

ブログは、この基盤を、複数のセッションを少数の温かい Worker Pod で運ぶランタイムとして書いています。挙げるワークロードは、コーディング支援、調査ワークフロー、状態を持つ MCP のツールサーバです。

### インフラの API とセッションの API

インフラの API は Kubernetes です。カスタムリソースは次の二つで、API グループは `ate.dev/v1` です。

| リソース | スコープ | 役割 |
|---|---|---|
| WorkerPool | 名前空間 | コントローラ `atecontroller` が、あらかじめ起動した worker Pod の Deployment に合わせる |
| SandboxConfig | クラスタ | サンドボックスランタイムの設定 |

高頻度の API は `ate-api-server` の gRPC です。主なリソースは、Actor を束ねる `Atespace`、雛形の `ActorTemplate`、セッションである `Actor`、Actor のメモリとディスクの複製である `Tag`、Worker Pod に対応する制御プレーンのレコード `Worker`、Actor の子で名前が `default` の `EgressPolicy` です。`kubectl get actor` では取れず、`kubectl ate` が gRPC を呼びます。

`CreateActor` はスケジューラを呼びません。PostgreSQL に `ACTOR_STATE_SUSPENDED` と、テンプレートの golden snapshot（Version 0）への参照を書きます。golden snapshot は、そのテンプレートの初期スナップショットです。作成直後の Actor は、Pod を持たない休止状態です。

### スナップショットに含める層

スナップショットの層は `preferredFidelity` で選びます。未指定は `MEMORY` です。保存先は、運用者が指定する GCS または S3 です。kind（ローカルに Kubernetes を立てるツール）向けの手順では、クラスタ内の S3 互換ストアを使います。

| 層 | 含むもの | 次の resume |
|---|---|---|
| `VOLUMES` | DurableDir の中身。テンプレートを suspended のまま差し替えても、この層は残る | 保存したプロセスは戻さず、DurableDir だけを持って起動し直す |
| `ROOTFS` | `VOLUMES` に加え、起動後にコンテナの writable overlay へ書いたファイル | ファイルまで戻す |
| `MEMORY` | `ROOTFS` に加え、プロセス木と RAM。捕捉した sandbox runtime の版に結び付く | その版の worker に空きが無いと `ROOTFS` の層へ落ち、デフォルトランタイムでプロセスを持たずに起動し直す |

DurableDir は、`VOLUMES` として残すディレクトリです。`MEMORY` はプロセスごと戻す層なので、捕捉したランタイムの版とセットです。上の表の起動し直しは、保存したプロセスを戻さない resume です。落ち先のデフォルトランタイムを、後述の既定 gVisor と同じだとは書いていません。

### サンドボックスと身元

サンドボックスは、gVisor（既定の `runsc`）か、Kata Containers のゲストを Cloud Hypervisor で動かす microVM です。gVisor は、アプリケーションカーネルでシステムコールを受けるサンドボックスです。Kata の経路は、ゲストを microVM として動かします。

各 Actor は、短い寿命の SPIFFE X.509 を受け取ります。SPIFFE は、ワークロードに短命な X.509 身元を渡す枠組みです。security.md はその寿命を 1 時間としています。出口の資格情報は、`atenet-egress` がサンドボックスの外で差し込みます。制御プレーンの権限は、Atespace 単位の OpenFGA（AccessPolicy）です。OpenFGA は、関係をタプルで書く認可エンジンです。

main の導入文書（2026-12-21）は、Kubernetes 1.36 以降と PodCertificate API を要求します。

### 休止中の Actor にリクエストが届くまで

入口は `atenet-router`、制御プレーンは `ate-api-server`、ノード上の監督は `atelet`、Worker Pod の中でワークロードを戻すプロセスは `ateworker` です。クライアントは HTTP ヘッダ `ate-target-actor` で、戻したい Actor を指定します。

```mermaid
flowchart LR
  subgraph kube["Kubernetes API と etcd"]
    WP["WorkerPool"]
    SC["SandboxConfig"]
    DEP["Deployment"]
    POD["Worker Pod"]
    NP["NetworkPolicy"]
  end
  subgraph grpc["ate-api-server"]
    SPACE["Atespace"]
    AP["AccessPolicy"]
    TMPL["ActorTemplate"]
    ACT["Actor"]
    EG["EgressPolicy"]
    WK["Worker レコード"]
  end
  WP --> DEP
  DEP --> POD
  WP --> NP
  WP --> SC
  SPACE --> AP
  SPACE --> TMPL
  SPACE --> ACT
  ACT --> EG
  TMPL -.-> WP
  WK -.-> POD
```

公式の sequence を、ブログの構成要素名に合わせて短縮すると、休止中の Actor への経路は次のとおりです。

```mermaid
sequenceDiagram
  participant Client
  participant Router as atenet-router
  participant API as ate-api-server
  participant Node as atelet
  participant Worker as ateworker
  Client->>Router: HTTP と ate-target-actor
  Router->>API: ResumeActor
  API->>Node: 温かい Worker へ復元
  Node->>Worker: RestoreWorkload
  Worker-->>API: Pod の IP
  API-->>Router: 割り当て
  Router->>Worker: mTLS の CONNECT
  Worker-->>Client: 応答
```

Actor の状態は `SUSPENDED` から `RESUMING`、`RUNNING`、`SUSPENDING` を経て、再び `SUSPENDED` に戻ります。削除はどの状態からでも、制御プレーンの手順に入ります。`RevertActor` は、最後にオブジェクトストレージへ書き終えたスナップショットへ戻します。

## 注意点

概要に並ぶ整数と、サンドボックスという言葉は、そのまま本番の保証には読めません。入れる版の文書と、ピンされたランタイムの勧告を別に見る必要があります。

### 密度と resume の整数

| 文書 | 書いてある内容 | その節での位置 |
|---|---|---|
| 公式 Overview と README | 標準コンテナより 10 倍高い密度。500ms 未満の resume。毎秒 500 を超える活性化（休止した Actor を再び動かす回数） | この概要節では、計測表の結果としては出てこない |
| architecture.md の North Star | 活性化レイテンシの p95 は 100ms。単一クラスタで 10 億 Actor。毎秒 1000 ウェイクアップ（休止した Actor を起こす回数。上の活性化と同一の計測だとは書いていない） | 上の整数とは別枠の目標 |
| `docs/guides/slos-and-alerts.md` | 開発側は SLO を defend せず、合理的な条件で P0 と P1 を満たせると示す。詳細は TBD | 達成を引き受ける SLO の表ではない |
| README の Counter デモ | 約 250 Actor を 8 Pod。10 倍から 30 倍のオーバーサブスクライブ | ブログは "multiplexing demos" と書く。密度の測定結果ではない |

kagent のブログは、North Star の 100ms を "sub-100ms resume guarantee" と書いています（[The future of kagent](https://kagent.dev/blog/the-future-of-kagent)）。公開日は HTML から確定していません。公式の文言は target です。

CNCF の Sandbox は、プロジェクト一覧で "not yet widely tested in production" と説明されています。Sandbox への採録は、本番で広く試されたことの証明にはなりません。

性能と密度の整数は、採用判断の根拠にしません。

### デモの API キー

「サンドボックスは資格情報を持たない」は、security.md の原則です。名は Zero Ambient Credentials で、Status は Met です。出口の資格情報は、サンドボックスの外の `atenet-egress` が差し込む設計です。

同じリポジトリの Claude Code デモテンプレートは、適用時に `ANTHROPIC_API_KEY` をコンテナ環境変数へ平文で入れる、とコメントしています（`demos/claude-code-multiplex/agent-luna-template.yaml.tmpl`）。原則と、このデモの置き方は揃っていません。ブログは、本番の前に生の API キーを egress gateway へ出せるかを、確認項目にしています。security.md が資格情報を差し込む先として書く名前は `atenet-egress` です。

### 導入文書の Kubernetes の版

上の Kubernetes 1.36 と PodCertificate API は、main の導入文書の要求です。リリース v1.1.0 の導入文書は、対応 Kubernetes を latest stable とその一つ前、と書いています。v1.1.0 タグの operator-install には、1.36 と PodCertificate の節がありません。ここに書いた差は、その二つの導入文書の該当節の違いです。入れるコミットの導入文書を見て、要求する Kubernetes の版を決めてください。

### ランタイムのピンと Worker の権限

Worker は `privileged: false` ですが、UID 0 で、`SYS_ADMIN` と `NET_ADMIN`（ホストに近い操作を許す Linux capability）を残します。外側の seccomp と AppArmor は Unconfined で、追加の制限プロファイルは掛かっていません。api-guide の Worker security がそう書いています。user namespace（コンテナのユーザー ID をホストの別 ID にずらす仕組み）は、security.md で未完了です。Delete Guarantee（worker を再利用する前の残留消去）は In Progress です。

main の microVM コメントは、Kata 4.4.0 と Cloud Hypervisor v53.1 です。

| 対象 | ピンと勧告 | 公開文書から言えること |
|---|---|---|
| Kata Containers | ピン 4.4.0。[GHSA-f27r-c5mr-vg69](https://github.com/kata-containers/kata-containers/security/advisories/GHSA-f27r-c5mr-vg69)（2026-12-18、high、CVE 番号は advisory 上 null）は `<= 4.4.0`、修正 4.5.0 | ゲスト内から kata-agent の vsock API を認証なしで呼べる、という内容で、ホスト脱出とは書いていない。agent policy（ゲストから kata-agent への呼び出しを制限する設定）を使っていれば影響しない、とも書く。このピンが agent policy を有効にしているかは、公開文書から決まらない |
| Cloud Hypervisor | ピン v53.1。[GHSA-v7p5-939x-236r](https://github.com/cloud-hypervisor/cloud-hypervisor/security/advisories/GHSA-v7p5-939x-236r)（CVE-2026-149223、2026-12-15、high）は `<= v54.1` | 条件は writable QCOW2（ディスクイメージの形式）かつ `backing_files=on`（v50 以降は既定オフ）。文書化したディスクは virtio-fs（ディレクトリをゲストへ見せる方式）であり、QCOW2 とは書いていない。この構成に当たるかは決まらない |
| gVisor | 既定ピン `20261207.3`。ひとつ前の `20261102.0` は "security fixes" を理由に無効、と manifest がコメントし、CVE 番号は書いていない | gVisor の SECURITY.md は、サンドボックス境界を越えない問題には原則 CVE を付けない、と書く。CVE 番号がコメントに無いことは、境界が完全だという意味ではない |

microVM を選ぶ前に、Kata の agent policy の有効化と、ディスクが勧告の前提に当たるかを、入れるコミットで確認してください。

## 待ち時間の状態はどこに残るか

既存のワークロードと Actor では、アイドル中に課金と枠が残る場所が違います。

| ワークロード | 計算の単位 | 状態の置き場 | 待ち時間のコスト |
|---|---|---|---|
| ステートレスなサービス | 常時動く Pod | 原則として Pod の外 | Pod を止めなければ、課金とスロットが残る |
| 長寿命のデータベース | 常時動く Pod とボリューム | PersistentVolume。付け外しは低頻度 | ボリュームはサービスに紐づく |
| セッションごとの Pod | そのセッションの Pod | emptyDir か、その Pod に付けたボリューム | アイドル中もメモリと Pod 枠を使う |
| Agent Substrate の Actor | 温かい Worker Pod を間借り | オブジェクトストレージのスナップショット。ノードには一時コピー | 休止中の Actor は Worker のメモリを使わない。Worker Pod 自体は残る |

休止中の Actor がメモリを使わないことと、プールの Pod が残ることは別です。全員が忙しいと、温かい Worker のメモリは払ったまま多重化できません。architecture.md は、アイドル Pod の無駄を、大量のスナップショット管理と交換した、と書いています。ブログ自身も、常に忙しいサービスは Deployment の方が単純だ、と書いています。

### オブジェクトストレージへ届く前に失う条件

非同期の `SuspendActor` が既定です。ローカルに checkpoint を書いた時点で呼び出しが返り、オブジェクトストレージへのアップロードは後です。api-guide は、アップロード開始の目安を `--snapshot-upload-delay` の既定 5 分とし、開始も完了も約束しない、と書きます。ノード上にスナップショットを残す時間は `--snapshot-detach-delay` の既定 30 分です。アップロード前にノードが無くなると、そのスナップショットは消えます。同期モードは、オブジェクトストレージで完了してから返ります。

Worker Pod が `SIGTERM` を受けると、各 Actor のメインプロセスにも `SIGTERM` が届きます。ateworker のシャットダウン予算は固定の 30 分で、Pod の termination grace は 1 時間、と api-guide が書きます。この 30 分のあいだに、Substrate を呼ぶ側が同期 suspend を呼ばないと、Actor は `ACTOR_STATE_CRASHED` になり、最後のスナップショット以降は失われます。GKE の Spot VM は既定 15 秒、最大 2 分で Pod を切ります。Substrate は Actor を自動では suspend しません。予告が 30 分より短いノードでは、同期 `SuspendActor` をその窓の中で呼べる呼び出し側が必要です。

S3 の Actor 単位トークンは、security.md で Future です。今の S3 の資格情報がどこまで絞られているかは、その Future の行からは読み取りません。GCS は、ノード監督が Actor の範囲に絞った資格情報でスナップショットを動かします。ローカルキャッシュの Actor 単位暗号化は Future です。

Tag は、Actor のメモリとディスクの複製で、Actor より長生きします。atespace editor は、Atespace の AccessPolicy 上の権限名です。この権限は tag、publish、clone ができます。秘密がスナップショットに入っていれば、Tag の複製にも入ります。

## 出口の許可はどの台帳で書くか

Kubernetes の NetworkPolicy と、Actor の EgressPolicy は別の台帳です。Pod に付くネットワーク方針を変えても、Actor がどのホストへ出るかは変わりません。

Worker 側の NetworkPolicy は、`atecontroller` が WorkerPool ごとに作ります。`podSelector` は `ate.dev/worker-pool` です。

| 方向 | 相手 | ポート |
|---|---|---|
| ingress | システム名前空間の `atenet-router` | TCP 443 と 8443 |
| egress | `atenet-egress` | TCP 443 と 8443 |
| egress | DNS | UDP/TCP 53 |

v1.1.0 のリリースノートは、この egress 制限を Breaking Change として書いています。`ate-system` には ingress の default deny があり、必要な流れだけを足します（`manifests/ate-install/ate-system-networkpolicies.yaml`）。この default deny は egress までではありません。port-forward は NetworkPolicy の対象外です。CNI（Pod のネットワークを実装するプラグイン）の種類によっては、この NetworkPolicy は効きません。

Actor 側の EgressPolicy は CRD ではありません。resource-model.md では Actor の子リソースで、名前は `default`、親と一緒に消えます。ルールは許可の集合で、一致が無ければ拒否です。proto の `rules` は最大 256 件、1 ルールの hostnames も最大 256 件です。Actor の TCP は、プライベート網 `169.254.17.0/30` から atunnel に向き、egress gateway の CONNECT になります。Worker の NetworkPolicy が許可する出口の名前は `atenet-egress` です。atunnel と `atenet-egress` が同じ部品だとは、この二つの記述は書いていません。DNS は、ポリシーの hostname に合う名前だけが上流へ進み、それ以外は NXDOMAIN（その名前は存在しない、という応答）です。

出口ルールの反映は、一律 5 秒ではありません。実行中の変更が DNS に効くまで約 5 秒です。gateway のポリシーキャッシュは既定 10 秒です。HTTPS の評価時間は、文書が effect 無しと MITM の二つに分けています。effect 無しの既定は 5 秒です。MITM（経路上で TLS を復号して見る評価）の既定は、文書の文言どおり合わせて 15 秒です。effect 無しが復号しない HTTPS かどうかは、その文は指定していません。平文 TCP を hostname とポートで許可する `tcp` ルールは、preview `EgressTCPHostnameRules` の向こうにあります。この文書と機能は 2026-12-21 の main にあり、v1.1.0 タグの preview 一覧には名前がありません。この `tcp` ルールを適用しないのは `agentgateway`（その平文 TCP ルールを見ないコンポーネント）です。EgressPolicy の許可リスト全体が無効、という意味ではありません。

Actor から Actor への直接通信はありません。identity.md では、egress が Actor JWT を差し込み、呼び出し先アプリケーションの入口が認可してから ingress へ戻します。許可リストに入った ingress クライアントは、現状すべての Actor に届きます。Atespace 単位の ingress 認可は [issue #3589](https://github.com/agent-substrate/substrate/issues/3589) が open です（2026-12-22 確認）。security.md の Actor-to-Actor 認可は Future です。

### 同じ名前をすぐ再利用したとき

Actor を削除して同じ名前で作り直した場合、UID で区別できます。security.md はそう書いています。出口のキャッシュは別です。egress-traffic.md は、キャッシュのキーが Atespace と Actor の名前であり、削除後の同名 Actor に最大でキャッシュ期間だけ旧ポリシーが当たり得る、と警告します。Actor の名前をすぐに再利用すると、その期間は出口ルールが古い Actor のまま残り得ます。

[issue #3267](https://github.com/agent-substrate/substrate/issues/3267) は 2026-11-30 に closed / completed です。閉じた [PR #4022](https://github.com/agent-substrate/substrate/pull/4022) は文書だけで、本文に "The gateway's behavior is unchanged." とあります。closed は、gateway の挙動が変わったことにはなりません。Atespace という名前の再利用は、Actor の出口キャッシュとは別の制限です。authorization.md の Known limitations に残り、削除と再作成のあいだに飛んでいる要求が、新しい Atespace への権限付与や削除になり得ます。

## 権限の台帳に載るもの

MCP やコーディングエージェントの「誰がどのツールを呼んでよいか」は、resource-model.md の階層には入りません。公式が台帳にしているのは、次の四つです。

| 台帳 | 単位 | 何を決めるか | ストア |
|---|---|---|---|
| WorkerPool と SandboxConfig | 計算の器とランタイムの版 | 何台の温かい Pod を、どのサンドボックスで置くか | etcd の CRD |
| AccessPolicy | Atespace（global もある） | 誰が Actor を作り、止め、EgressPolicy を書き換えられるか | ate-api の OpenFGA。atespace editor が Actor の作成、resume、suspend、egress の更新を持つ。Actor 単位の grant は無い |
| EgressPolicy | Actor あたり 1 件 | どのホストへ出るか。資格情報を外で差し込むか | gRPC の子リソース。CRD ではない |
| Actor の身元 | Actor の UID と SPIFFE、JWT | 削除後の同名と、出口で使う短い資格情報 | 制御プレーンと egress。人間の SSO トークンは Substrate に届かない |

security.md は、人間から Actor への認証認可、エージェントの登録簿、子 Actor の系統を、Substrate を呼ぶ側の仕事としています。Sub-Actor Provenance の行は Out of Scope で、"recorded in the system that calls substrate" と書きます。README の MCP の行は、MCP サーバを Actor として載せ、Actor ごとの身元と egress を付ける、という文です。Claude Code と Codex の行は、ファイル状態を残す高密度の実行環境、という文です。ツール名の許可オブジェクトは出てきません。

コーディングエージェントの権限をこの実行基盤の言葉で書くなら、載るのは寿命（Actor の状態）、状態（スナップショットの層）、出口（EgressPolicy）、制御プレーンの権限（Atespace の AccessPolicy）、身元（UID と SPIFFE）です。ツール呼び出しの許可、人からセッションへの許可、子エージェントの系統は、呼ぶ側の台帳に残ります。デモが API キーを環境変数に置くことは、egress 台帳へ移す前の形です。

OpenFGA は API の認可です。security.md は、Atespace 間のネットワークポリシーとリソースクォータはまだ強制しない、と書きます。Comprehensive Quotas は Future です。グループのメンバー指定も未対応です。複数の JWT 発行者を信頼すると、同じ `sub`（トークンが示す主体の識別子）を出せる別の発行者を、Substrate が同じ principal（同一の利用者）として扱うことがあります。

[issue #1564](https://github.com/agent-substrate/substrate/issues/1564) は 2026-12-22 時点で open です。atelet 側の権限を絞る作業で、authorization.md は、この番号を限界の参照にしています。atelet ができるのは、自ノードの Actor に限ることです。同じノードのどの worker が聞いているかは見ません。[issue #3715](https://github.com/agent-substrate/substrate/issues/3715) の On-Behalf-Of（どのエージェントが誰の代わりか）は未実装です。[issue #3714](https://github.com/agent-substrate/substrate/issues/3714) の ID-JAG は設計中です。identity.md がこの二つを設計中と案内しています。

Actor 単位の grant、Actor 間認可、ツール許可リソースが resource model に入ったとき、上の分け方は変わります。2026-12-21 の main では、それらは Future か、階層にありません。

## 採用前に確かめること

アイドルが長く、モデルが生成したコードを信頼できないセッションを多数置くなら、デプロイの単位は WorkerPool に置き、監査の単位は Actor の UID、スナップショットの層、EgressPolicy、Atespace の AccessPolicy に置きます。Pod の一覧をセッションの台帳には使いません。この分け方は、ブログと resource-model.md と security.md で同じ形をしています。

次のサービスは、Deployment のままにします。ブログが、採用前の条件としてこの確認を置いています。

- 常に CPU を使うサービス
- Pod の ServiceAccount と Pod 単位のログで、監査が足りるサービス
- 30 分より短い予告でノードが消えるスポットの上で、同期 suspend を呼べない呼び出し側

直近の確認は、次の三つです。

1. 対象のエージェントが、待ち時間にメモリとファイルを残したいか。残さないなら、スナップショット層は過剰になります。
2. Substrate を呼ぶ側が、ノードの終了予告のあいだに同期 `SuspendActor` を呼べるか。
3. モデルの API キーを、コンテナ環境変数ではなく、EgressPolicy の credential injection に置けるか。

## まとめ

Agent Substrate は、温かい Worker Pod を Deployment として残し、待ちを含むセッションを Actor として別の台帳に置きます。休止中の Actor は Worker のメモリを使いません。プールの Pod と、オブジェクトストレージへ届く前のスナップショットは残ります。

監査に載るのは、寿命、スナップショットの層、出口、Atespace の AccessPolicy、UID と SPIFFE です。ツール名の許可、人の SSO、子エージェントの系統は、呼ぶ側の台帳です。密度と resume の整数は目標かデモであり、概要節の計測結果ではありません。

採用前は、待ち時間に状態を残すか、終了予告の中で同期 suspend を呼べるか、API キーを出口へ出せるかを見てください。常に忙しいサービスと、短い予告のスポットで同期 suspend を呼べない呼び出し側は、Deployment のままにします。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- Abdel Sghiouar, "Beyond one Pod per Agent: Inside Agent Substrate on Kubernetes", CNCF Blog, 2026-12-21. https://www.cncf.io/blog/2026/12/21/beyond-one-pod-per-agent-inside-agent-substrate-on-kubernetes/
- Agent Substrate architecture（main `f9d30e4`、resource model、security、identity、authorization、egress、api-guide と同じツリー）. https://github.com/agent-substrate/substrate/blob/f9d30e4cc289e514b3de056df72ab76fa82bae7f/docs/concepts/architecture.md
- リリース v1.1.0. https://github.com/agent-substrate/substrate/releases/tag/v1.1.0
- CNCF landscape の採録. https://github.com/cncf/landscape/blob/master/landscape.yml
- kagent, "The future of kagent". https://kagent.dev/blog/the-future-of-kagent
- Kata GHSA-f27r-c5mr-vg69. https://github.com/kata-containers/kata-containers/security/advisories/GHSA-f27r-c5mr-vg69
- Cloud Hypervisor GHSA-v7p5-939x-236r（CVE-2026-149223）. https://github.com/cloud-hypervisor/cloud-hypervisor/security/advisories/GHSA-v7p5-939x-236r
- Issue #3267（名前再利用）. https://github.com/agent-substrate/substrate/issues/3267
- PR #4022. https://github.com/agent-substrate/substrate/pull/4022
- Issue #3589（ingress の許可リスト）. https://github.com/agent-substrate/substrate/issues/3589
- Issue #1564（atelet の権限）. https://github.com/agent-substrate/substrate/issues/1564
- Issue #3715（On-Behalf-Of）. https://github.com/agent-substrate/substrate/issues/3715
- Issue #3714（ID-JAG）. https://github.com/agent-substrate/substrate/issues/3714
