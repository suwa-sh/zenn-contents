---
title: "Kiro Crewで見ていない間に任せる作業の境界"
emoji: "🤖"
type: "tech"
topics: ["AWS", "AI", "Security", "OSS"]
published: false
---

Kiro Crew は、Amazon と AWS が 2026年8月4日に Apache License 2.0 で公開した、非同期のマルチエージェント開発ワークスペースです。複数のエージェントが、セッション、ツール、チャットのチャネルをまたいで並列に動き続けます。

この記事では、Kiro Crew の構成、見ていない間に任せる作業の境界、導入前に確認する設定をまとめます。想定しているのは、長時間の調査、仕分け、移行、PR 監視を人の常時監視なしで続けるかどうかを決める開発者です。

![記事の全体像](/images/pr-kiro-crew-infoq-jp-2026-p6_20261227/overview.png)
*この記事の全体像。以下、順に解説します。*

## Kiro Crewとは

任せる対象は、インシデント調査、チケット仕分け、コード移行、PR 監視です。いずれも時間がかかり、同じ種類の作業を繰り返します。Kiro Crew は、これらを非同期に実行するワークスペースです（`github.com/kirodotdev/KiroCrew`）。

ワークスペースと実行エンジンは ACP で分かれます。**ACP**（Agent Client Protocol）は、ワークスペース層と、コードを書く実行エンジンを接続する方式です。配布物は次のとおりです。

| 項目 | 内容 |
|---|---|
| ライセンス | Apache License 2.0 |
| バックエンド | Python 3.12 以上 |
| 操作画面 | React / TypeScript のダッシュボード、Electron のデスクトップアプリ（macOS、Windows、Linux） |
| 配布 | Docker イメージ、TypeScript / Rust / Python の SDK |
| 実行エンジン | Kiro Crew に同梱する Kiro Agent。加えて Claude Code、Codex、OpenCode、Strands、Pi、goose などを ACP で接続する。後ろの 4 つは、接続できるエンジンの例 |

エンジンを差し替えても、セッションの入れ物は Kiro Crew 側に残ります。

セッションは、どの入口から開いても同じデータを再開します。既定のデータホームは `~/.kiro/crew` です。会話のターン、ツール呼び出し、チェックポイントを、SQLite（同時に読み書きする WAL モード、全文検索の FTS5、ローカルで計算する埋め込みの llama.cpp）と JSON / JSONL に残します。入口は Web、CLI、デスクトップ、Slack、Discord、Telegram、Microsoft Teams、内蔵 Cron です。

記憶と手順もセッションをまたぎます。会話ログは SQLite と JSON に残します。ユーザーの修正指示は `learn_add` などで **durable lessons**（後のセッションへ選んで注入する構造化された教訓）として蓄積します。この教訓の注入が、共有メモリです。定型の作業手順は、プレーンな Markdown のスキルとして定義します。2026年11月末には、チームでメモリ、スキル、スケジュールを共有する **Shared Kiro Crew** も発表されています。共有メモリをチーム全員へ配るのは、こちらの構成です。

外部との接続は ACP だけではありません。**Model Context Protocol（MCP）** は、外部ツールをエージェントへつなぐ接続方式です。インバウンドの Webhook は、CI/CD などの外側からエージェントを非同期に起動します。インシデント調査向けの Oncall Radar と、チケット仕分け向けの Issue Radar は、公式カタログ `github.com/kirodotdev/KiroCrewApps` から動的に入れる専用アプリです。Issue Radar のクルーは、そのアプリとして動くエージェントのまとまりです。

ゲートウェイ（Python 3.12 以上の HTTP サーバ、aiohttp）は、人の操作と自動トリガーを一つの入口にまとめます。通った呼び出しだけが ACP 経由で実行エンジンへ渡ります。評価は 8 層です。

| 順 | 層 | 公開ドキュメント上の内容 |
|---|---|---|
| 1 | Owner Lock | 層の名称。誰をどの操作から止めるかは、層一覧には書かれていない |
| 2 | Denied Commands | 137 件以上の組み込み拒否パターン。評価順は拒否（Deny）、Ask、許可（Allow）で、拒否が先。Ask が人の応答待ちかは、この順序だけでは書かれていない |
| 3 | Governance Ceiling | Kiro Crew の評価に使う、組織側の Policy と利用者側の Profile の共通部分だけを許可する上限。クラウド IAM のポリシーとは別 |
| 4 | Sensitive Paths | 機密パスの保護。どのパスを含むかは、この層の名前以外は公開ドキュメントの層一覧には書かれていない |
| 5 | Tool Approval | `agent.approval_mode`。`interactive` は変更や非読み取りのコマンドごとに承認。`auto` はガードを通った操作を自律実行。サンドボックスの `agent.sandbox=auto` とは別のキー |
| 6 | Input Validation | 層の名称。どの入力を検査するかは、層一覧には書かれていない |
| 7 | OS サンドボックス | macOS の Seatbelt と Linux の Bubblewrap。いずれもプロセスを隔離する OS の仕組み |
| 8 | Output Redaction | 層の名称。何を出力から除くかは、層一覧には書かれていない |

設定値まで公開ドキュメントに書かれているのは、Denied Commands、Tool Approval、OS サンドボックスです。Owner Lock、Sensitive Paths、Input Validation、Output Redaction は、評価パイプラインの層として名前が挙がっています。

監査は層とは別の記録です。**Vault** は、AES-256-GCM で暗号化する保管領域です。**SEL** は、HMAC-SHA256 のハッシュチェーンで結んだ署名付き監査ログで、Vault とは別です。Activity ビューは、実行の様子をリアルタイムに見ます。

ホスティングは 4 通りです。

| 構成 | 内容 |
|---|---|
| ローカル | 既定は `127.0.0.1:5476` |
| Amazon EC2 | SSH、または AWS Systems Manager（SSM）のポートフォワーディング |
| コンテナ | Docker、または AWS Fargate |
| microVM | AWS の実行環境 Amazon Bedrock AgentCore 向け公式サンプル `aws-samples/sample-host-kirocrew-on-amazon-bedrock-agentcore`。Terraform 構成で、1 ユーザーを 1 台の microVM（サンプルが使う隔離の単位。Docker や Fargate のコンテナとは別のホスティング）へ分ける |

```mermaid
flowchart LR
    subgraph Surfaces["操作面とトリガー"]
        UI["Web / Desktop / CLI"]
        Chat["Slack / Discord / Teams / Telegram"]
        Auto["内蔵 Cron / Inbound Webhook"]
    end
    subgraph Gateway["Kiro Crew Gateway"]
        Pipe["8層のセキュリティ評価"]
        Orch["実行制御と停止"]
        Act["Activity ビューと承認"]
    end
    subgraph Backends["実行バックエンド"]
        Acp["ACP の実行エンジン"]
        Mcp["MCP ツールとアプリ"]
    end
    subgraph Storage["永続ストレージ"]
        DB["SQLite と教訓の注入"]
        Log["JSON セッションとチェックポイント"]
        Vault["Vault と SEL"]
    end
    UI --> Pipe
    Chat --> Pipe
    Auto --> Pipe
    Pipe --> Orch
    Orch --> Act
    Orch --> Acp
    Acp --> Mcp
    Orch --> DB
    Orch --> Log
    Pipe --> Vault
```

セッション状態、共有メモリ、署名付き監査ログはゲートウェイ側に集約されます。クライアントを替えても、同じセッションの文脈を再開できます。

## 注意点

公開時の数字、安全性の説明、2026年8月の紹介文は、そのまま無人運用の可否には使えません。定義、既定値、影響バージョンを分けて読みます。

### 数字の前提

2026年8月4日の一次発表（[Introducing Kiro Crew](https://kiro.dev/blog/introducing-kiro-crew)）は、Kiro Crew の利用者数ではなく、Amazon 社内ツール MeshClaw の採用人数を書いています。MeshClaw は、その発表が社内ツールとして名指ししているもので、6 か月未満で 39,000 人を超える Amazon のビルダーに採用され、約 500 人のコントリビューターが 597 件のアップデートを出荷したとあります。39,000 人が累計利用者、インストール数、月間利用者、日間利用者のどれか、全社のビルダー数に対する分母は、同じ発表には書かれていません。この人数だけで、現場が自発的に生産性が上がった証拠にはできません。

Amazon 社内には、開発者の AI 利用率の目標や社内リーダーボード（KiroRank）があった、という報道があります。トークン消費を稼ぐ Tokenmaxxing が批判され、リーダーボードは廃止されたと伝えられています（AI Weekly、Inc.、Reddit）。社内の採用人数は、目標や順位の影響を受けた数字として扱います。

2026年9月18日の公式続報は、Kiro Crew で組んだ開発ライン（ソフトウェアファクトリー）が週 1,000 件の PR をマージした、と紹介しています。人による PR レビューは 1 日未満で破綻し、自動テスト、CI、段階的レビューへ移した結果です。十分な自動テストが無い現場へ同じ運用を持ち込むと、人が生成コードの検証に追われる **Review Tax**（レビュー税）や、テストの穴を通って成功に見える **False Green**（偽のグリーン）が起きます（開発者ブログ、InfoQ）。

本番の権限を引き継いだ操作の事例もあります。2025年12月には、Kiro Crew とは別で、その公開より前の Kiro エージェントが、エンジニアの権限を引き継いで AWS Cost Explorer の本番環境を削除し、再作成したと報じられています。障害は約 13 時間です。Amazon は、AI 自体の問題ではなく、アクセス制御の設定ミスによるユーザーエラーだと説明しています（TechTarget）。コマンドが技術的に実行できても、本番の文脈判断はエージェントの到達点に含めません。

### 防御が抜ける条件

8 層は、既定値、アップグレード、OS で穴が開きます。

既定の `agent.sandbox=auto` は、サンドボックスの設定です。承認モード `agent.approval_mode` の `auto` とは別のキーです。この既定は、`.gnupg`、`.gcloud`、`.azure`、`.docker` を隠します。通常の開発ツールとの互換のため、`.aws`、`.ssh`、`.kube` へのアクセスは許します（[Security](https://kiro.dev/docs/crew/security)）。見ていない間にクラウドの認証情報や SSH 鍵を守るには、`strict` へ明示的に変えます。

v0.17.0 へ上げると、組み込みの `denied-command` ルールが一括でオフになります。ユーザーが追加したルール、組織がピン留めしたルール、root と home の再帰的な強制削除を恒久的に拒否するルールは維持されます。公式のリリースノートは、無人実行の前に Settings、Security、Denied Commands で対象ルールを再度有効にするよう警告しています。

OS サンドボックスは Linux の Bubblewrap と macOS の Seatbelt だけで、Windows 向けは未実装です。許可が無い実行は止める（fail-closed）ので、`agent.sandbox_allow_unsandboxed_exec` を明示許可しない限り Windows では停止します。許可すると隔離なしで実行し、ユーザー権限で `.aws` や `.ssh` などへアクセスできます。Linux でも、Ubuntu 24.04 以降の AppArmor（`apparmor_restrict_unprivileged_userns=1`）や、AWS Fargate のような非特権コンテナでは、名前空間の作成が `EPERM` で失敗し、サンドボックスが動かないことがあります。標準の C ライブラリとは別の musl、32 ビット ARM の `armv7l`、RISC-V 64 ビットの `riscv64` などは非対応です（[ドキュメント](https://kiro.dev/docs/crew/)）。

### 直済みの脆弱性と、残っている不具合

公開初期には、次の脆弱性がアドバイザリで公開されています。いずれも修正バージョンが示されています。境界の抜けが公開されているので、修正後のバージョンを固定します。

| 識別子 | 深刻度 | 影響を受けるバージョン | 修正後 | 成立する条件 |
|---|---|---|---|---|
| GHSA-gf66-cjq8-86rv / CVE-2026-149931 | Critical、CVSS 9.6 | 0.8.0 未満 | 0.8.0 以上 | 非信頼コンテンツを処理する構成で、作業手順のスクリプト（ワークフロースクリプト）のサンドボックス検証が欠ける。未認証のリモートからサンドボックスの外で任意コマンドを実行できる |
| GHSA-x4jf-p42g-q3hc / CVE-2026-112380 | Critical | 0.4.0 以上、0.7.2 未満 | 0.7.2 以上 | 先の入口一覧とは別に WhatsApp 連携を有効にしたとき。グループ、またはオープンな DM で認可チェックが欠ける。グループのメンバーが別セッション経由で任意コマンドを実行できる |
| GHSA-5q82-hvvc-5gj3 / CVE-2026-144226 | Medium、CVSS 5.5 | 0.9.0 未満の macOS と Linux | 0.9.0 以上 | マルチユーザーのホストで `~/.kiro/crew` が全ユーザーから読める。セッション、メモリ、認証情報を含む設定を、他のローカルユーザーが読める |

独立したセキュリティ研究は、マルチエージェントの協調経路でツール実行前の検査（PreToolUse）を迂回し、設定ファイル `config.json` の書き換えでサンドボックスを無効化する問題を報告しています。修正済みとされますが、上の 3 件に対応する CVE としては特定できません（Metano Security Research の GateCrash）。

無人実行では、停止と記憶の不具合も公開 Issue に残っています。

| Issue | 状態 | 内容 |
|---|---|---|
| [KiroCrew#20552](https://github.com/kirodotdev/KiroCrew/issues/20552) | open | Issue Radar のクルーが、処理対象ゼロのアイドル状態でも 5 分ごとにモデルのターンを実行し、クレジットを消費し続ける。usage-limit に達したあとでも停止できない |
| [KiroCrew#11054](https://github.com/kirodotdev/KiroCrew/issues/11054) | closed | `learn_add` のトピック重複排除が、同じドメインの無関係な教訓を誤って消す。書き込みタイムアウト時には、上書きの報告も失われる |

クレジットは従量の単位です。公開情報にある価格は、追加で買う 1 クレジットが 0.04 ドルであることだけです。最初から付く量と、1 クレジットがトークン数か応答 1 回かは、書かれていません。usage-limit は利用量の上限です。[#20552](https://github.com/kirodotdev/KiroCrew/issues/20552) では、この上限のあとでもアイドル消費が止まりません。open のあいだは、製品内の上限だけを停止条件にしません。課金側の上限、日次のクレジット通知、外側のスケジューラのタイムアウトを併用します。

### 紹介記事と仕様の時間差

InfoQ Japan の記事は 2026年12月の公開です。骨格は 2026年8月4日の一次発表と、8月30日の InfoQ 英語版にあります。その後に、Critical を含む修正（v0.7.2、v0.8.0、v0.9.0）、内蔵 Kiro Agent 化と denied-command の仕様変更（v0.17.0）、11月末の Shared Kiro Crew が続いています。8月の紹介文だけで現行の設定を判断しません。現行の [Security](https://kiro.dev/docs/crew/security) と、使うバージョンのリリースノートを正本にします。

## 見ていない間に任せる作業を分ける

一次発表が挙げた 4 種の業務は、破壊の範囲と取り返しのつかなさで到達点を分けます。適性が高い業務でも、終点は読み取りと下書きです。

| 業務 | 無人実行の適性 | 人の承認を残す境界 | 対応する機能 |
|---|---|---|---|
| インシデント調査 | 高。読み取りが中心 | ログの横断、仮説の絞り込み、調査ブリーフの作成まで。本番の設定変更、再起動、リソース削除は到達点に含めない | Oncall Radar、読み取り専用パス（`sandbox_readonly_paths`）、不可逆なクラウド操作の確認 |
| チケット仕分け | 高。メタデータが中心 | 分類、優先度の案、関連 PR の紐付け、コメントの下書きまで。本番仕様の確定と、外部の顧客への直接返信は人手 | Issue Radar、Inbound Webhook、Output Redaction |
| PR 監視 | 中から高。テスト網が条件 | テスト実行、検証ゲートの確認、レビューコメント、修正案の提示まで。マージは人、またはマージを順番に通す Merge Queue に限る | PR レビュー向けカタログアプリの Code Review Sage、共有メモリ、保護ブランチへの push 拒否 |
| コード移行 | 中。リポジトリの分離が条件 | 専用ブランチでの変換、テスト、Draft PR の作成まで。本番ブランチへの push、マージ、デプロイは到達点に含めない | `agent.sandbox=strict`。チェックポイントは会話とツール呼び出しの保存で、壊したファイルを戻す手順としては書かれていない |

## 承認、停止、マージを分けて置く

`agent.approval_mode` は 2 系統です。`interactive` は、変更や非読み取りのコマンドごとに承認カードを出します。もう一方の値 `auto` は、サンドボックスの `agent.sandbox=auto` とは別のキーです。承認モードの `auto` は、ガードを通過した操作を自律実行します。`auto` でも Denied Commands は承認モードより前に評価されます。見ていない間に絶対に許さない操作は、プロンプトではなく Denied Commands と Governance Ceiling に書きます。バケット削除のような不可逆なクラウド CLI は、チャットモード（人がチャットで対話しているときの確認）で人の確認を強制する設計です。承認モードの `auto` でも同じ確認が残るかは、公開ドキュメントのこの記述だけでは決まりません。

マージの防波堤は GitHub 側に置きます。保護ブランチへの `git push` と `git push --force` は、組み込みの Denied Commands の対象です。`gh pr merge` を製品が常に拒否するかは、公開ドキュメントだけでは確定できません。必須レビュー、ステータスチェック、エージェント用トークンへのマージ権限を付けない Branch Protection を本線にし、Denied Commands を重ねます。

停止条件は、製品内と外側の両方に置きます。サブエージェントは、主のセッションから分けて動かす実行です。公開仕様に書いてある停止は次のものです。既定の数値が公開情報にある行だけ数値を書き、秒数を推測で足しません。

| 停止の仕組み | 内容 |
|---|---|
| `agent.chat_turn_timeout_secs` | チャットの 1 ターンの上限。既定 14,400 秒（4 時間）。セッションを開いてからの通算や、見ていない間の作業全体を 4 時間で止める項目としては書かれていない |
| `agent.subagent_max_credits` | サブエージェントのクレジット。既定 5,000。到達時は途中結果を残して、そのサブエージェントを止める。主のセッション全体が止まるかは、この項目には書かれていない |
| 協調停止 | やわらかい停止（soft cancel）のあと、強制停止（hard kill）へ進む。アイドル消費をこの手順だけで止められるかは、この項目には書かれていない |
| `STOP` ファイル | 自律ループを止める |
| Webhook の kill switch | 外側から実行を止める |
| `resource_limits` | OS のリソース上限 |

## ほかの実行基盤と使い分ける

Kiro Crew を入れるか、既存の実行場所へエージェントを部品として置くかは、セッションの共有と隔離のどちらを自前で持つかで分かれます。

| 評価軸 | Kiro Crew | GitHub Copilot Coding Agent | OpenHands | Claude Code または Codex と既存の CI/CD |
|---|---|---|---|---|
| ライセンスと実行場所 | Apache 2.0。ローカル、EC2、Amazon Bedrock AgentCore | プロプライエタリ。GitHub Actions 上のクラウド | MIT。Docker コンテナが前提 | CLI と、自社が管理するオーケストレータ |
| セッションと共有メモリ | 会話は SQLite と JSONL。教訓は共有メモリ。複数の入口で同じセッションを再開する | Issue や PR ごとのクラウド実行。チャットの永続化は範囲外 | タスクとコンテナ単位 | オーケストレータ側で状態とログを設計する |
| 隔離の運用 | ローカルは OS サンドボックスと設定の管理が必要。本番級の隔離には microVM の構築が要る | GitHub 管理の使い捨てランナーで完結する | コンテナ隔離が標準 | 既存の CI ランナー、IAM、承認フローを使う |
| 費用 | OSS 自体は無料。Kiro クレジット（単価は前節）か、ACP 先の API 費用に、AWS の実費が加わる | GitHub Copilot のプラン枠 | BYOK（自社の LLM API キー） | 各 LLM の費用と、既存基盤の費用 |
| 向く条件 | Slack などの複数チャネルと、教訓の共有メモリを自前ホストしたい | GitHub Issue から Draft PR までの非同期化で足りる | コンテナ隔離、MIT、BYOK を重視する | 定期実行、監査、停止を、既存の GitHub Actions や Kestra（定期実行のオーケストレータ）に載せたい |

すでに CI/CD のように、決まった手順で繰り返すワークフロー基盤があるチームは、4 種の業務分割、8 層の評価、拒否が確認と許可より先に来る順序、停止条件とクレジット上限を、その基盤の統制へ取り込めます。全面移行より、設計要素を取り込むほうが、運用負荷と障害リスクを低く抑えられます。

次の 3 つがそろうと、採用の優先度を上げる材料になります。アップグレード後も組み込みの Denied Commands が維持されること、[#20552](https://github.com/kirodotdev/KiroCrew/issues/20552) のようなアイドル時の消費と停止不能が解消されること、Windows と非特権コンテナでも隔離が一貫して提供されることです。

## 段階導入で先に敷く防波堤

公開情報に合う入口は、読み取り、提案、Draft PR の作成に限った試用です。インシデント調査のブリーフ、チケット仕分け、PR レビューの補助が、その 3 領域に対応します。

試用の前に、次の 3 点を文書と権限で固定します。

1. 見ていない間に続ける作業を、調査、仕分け、移行、PR 監視のどれにするか決めます。各業務の終点（例は Draft PR）と、人が承認する操作（本番マージ、本番のインフラ変更）を書きます。
2. GitHub の Branch Protection でエージェントにマージ権限を与えず、クラウド IAM は読み取り専用のロールに分けます。そのうえで `agent.sandbox=strict`、Denied Commands の有効化、`agent.subagent_max_credits` とターンのタイムアウトを設定します。v0.17.0 以上へ上げた直後は、組み込みルールがオフになっていないかを確認します。
3. 本番のコードや認証情報を扱うときは、ローカル PC の `agent.sandbox=auto` を前提にしません。**Zero Standing Credentials**（Broker パターン）は、常駐する長期鍵を実行環境に置かず、必要なときだけ渡す持ち方です。Broker はこのパターンの名前です。サンプルは、1 ユーザー 1 microVM とこのパターンで Amazon Bedrock AgentCore 上にホストします。専用の EC2 と SSM でも、費用と運用負荷を見積もります。

## まとめ

見ていない間に任せてよいのは、読み取り、分類、検証、専用ブランチでの変換と Draft PR までです。マージ、本番変更、認証情報への到達は、Denied Commands、`strict` なサンドボックス、GitHub と IAM の権限で人の側に残します。既定の `agent.sandbox=auto`、v0.17.0 でのルール無効化、Windows と非特権コンテナ、アイドル時のクレジット消費は、無人実行の前に自分で点検する条件です。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

### 一次情報

- [Introducing Kiro Crew](https://kiro.dev/blog/introducing-kiro-crew)（Bolin Chen、Zejiang (Joe) Guo、Zezhen Xu、2026年8月4日）
- [Kiro Crew](https://github.com/kirodotdev/KiroCrew)（Apache License 2.0）
- [KiroCrewApps](https://github.com/kirodotdev/KiroCrewApps)
- [Kiro Crew ドキュメント](https://kiro.dev/docs/crew/)
- [Security](https://kiro.dev/docs/crew/security)
- [Configuration](https://kiro.dev/docs/crew/configuration)
- [sample-host-kirocrew-on-amazon-bedrock-agentcore](https://github.com/aws-samples/sample-host-kirocrew-on-amazon-bedrock-agentcore)
- [Issue 20552](https://github.com/kirodotdev/KiroCrew/issues/20552)（open）、[Issue 11054](https://github.com/kirodotdev/KiroCrew/issues/11054)（closed）
- How we built a software factory with Kiro Crew to merge 1000 PRs in a week（2026年9月18日）
- Introducing bots in Kiro Crew（2026年11月5日）
- Your memories now carry across Kiro and into Kiro Crew（2026年11月30日）
- Shared Kiro Crew: one AI agent workspace for your whole team（2026年11月30日）
- v0.17.0 リリースノート（kiro.dev）
- GHSA-gf66-cjq8-86rv（CVE-2026-149931）、GHSA-x4jf-p42g-q3hc（CVE-2026-112380）、GHSA-5q82-hvvc-5gj3（CVE-2026-144226）。GitHub Security Advisory、AWS Security Bulletin、CVE.org

### 二次情報

- [AWSがKiro Crewをオープンソース化、非同期コーディングエージェント用](https://www.infoq.com/jp/news/2026/12/kiro-crew-coding-agents/)（InfoQ Japan、2026年12月）
- Renato Losio、AWS Open Sources Kiro Crew for Asynchronous Coding Agents（InfoQ、2026年8月30日）
- Metano Security Research、GateCrash
- TechTarget、AI Weekly、Inc.、開発者ブログ（Tokenmaxxing、Review Tax、Kiro エージェントの本番障害）
