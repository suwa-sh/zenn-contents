---
title: "KyvernoのPR洪水対策は自動化を先に、AIは隔離サンドボックスに置く"
emoji: "🧰"
type: "tech"
topics: ["Kyverno", "OpenSource", "GitHubActions", "Security", "AI"]
published: false
---

Kyverno は、Kubernetes 向けのポリシーエンジンで、CNCF の Graduated プロジェクトです。Graduated は CNCF のプロジェクト段階の名前で、この記事でいう隔離サンドボックスとは別です。2026年12月23日、メンテナ疲労への運用基盤を [CNCF 公式ブログ](https://www.cncf.io/blog/2026/12/23/fighting-maintainer-fatigue-in-kyverno-automation-first-ai-second-and-an-openshell-sandbox-around-it-all/) が公開しました。公開の位置づけは LFX Mentorship の実装報告で、セキュリティ報告の隔離再現など一部は探索と計画の段階です。提案の起点は [`kyverno/kyverno#16665`](https://github.com/kyverno/kyverno/issues/16665) です。

この記事では、その基盤が PR と Issue をどの順で処理するか、各層が何を計算して何を決める権限を持たないか、どの規模ならどこまで採るかを整理します。

![記事の全体像](/images/kyverno-pr-ai-oss-cncf-io-p5_20261224/overview.png)
*この記事の全体像。以下、順に解説します。*

## KyvernoのPR洪水対策とは

公開された基盤は、処理の順を3層に固定しています。先に自動化し、次に AI を使います。メンテナ端末のアシスタントの実行は、隔離サンドボックスの中に閉じます。

**Layer 0** は、コントリビュータ側の品質の下限です。Kyverno 組織では CodeRabbit と GitHub Copilot のコードレビューを使い、各リポジトリに `AGENTS.md` を置きます。コントリビュータが使う AI が、プロジェクトの規約に沿った PR を出しやすい前提を作ります。

**Layer 1** は、GitHub 上の決定論的な仕分けです。PR 側は AI モデルもシークレットも使いません。再利用できるアクションは [`kyverno/assistant`](https://github.com/kyverno/assistant) の `.github/actions/pr-management` です。状態ラベルを付け、催促し、一定日数で閉じ、インフラ起因の CI 失敗を見分けます。

**Layer 2** は、メンテナの端末で動くアシスタントです。Python の決定論エンジンがリポジトリの事実を先に計算し、**Hermes Agent**（サンドボックス内で判断を提案する AI アシスタント）が優先度や要約を出します。実行環境は CNCF Sandbox の **OpenShell**（`ai-openshell/openshell`。サンドボックスの外にあるプロキシが境界を強制する実行基盤）です。CNCF Sandbox もプロジェクト段階の名前で、隔離に使う技術そのものではありません。

設計が置いている原則は、「コードが事実を計算し、モデルが判断し、メンテナが決定する」です。

### 各層の置き場所

| 層 | 動く場所 | 担うこと |
|---|---|---|
| Layer 0 | GitHub 上の組織設定 | `AGENTS.md`、CodeRabbit、Copilot のコードレビュー |
| Layer 1 | GitHub Actions | PR はモデルを使わない状態ラベルと催促。Issue は収集のあと gh-aw が分類 |
| Layer 2 | メンテナ端末の Docker | 事実の事前計算と、OpenShell 内の Hermes Agent |

### PRに付く状態

Layer 1 は、次のラベルを自動で付けます。

| ラベル | 意味 |
|---|---|
| `ready-for-review` | レビューに回せる状態 |
| `needs-author-action` | 投稿者の修正を待っている状態 |
| `workflow-approval-required` | 外部フォークの GitHub Actions を、人が承認するまで待っている状態 |
| `merge-conflicts` | マージコンフリクトがある状態 |
| `stale` | 放置。7日で警告し、14日で閉じる |
| `milestone-pr` | マイルストーンに紐づく PR |
| 領域ラベル | 変更領域に応じた分類 |

公開例では、PR [`#18818`](https://github.com/kyverno/kyverno/pull/18818) に自動の readiness コメントが付いています。

Issue 側は、決定論のジョブが関連 PR、修正リリース、類似 Issue を先に集めます。そのあと **GitHub Agentic Workflow**（`github/gh-aw`。シェルを持たず、権限は読み取り専用のワークフロー）が、5つのレビューキュー（メンテナが見る5つの待ち行列）へ、1行の根拠付きで分類します。この段の説明は、シェルが無く、読み取り専用であることです。公開例は、Issue [`#18947`](https://github.com/kyverno/kyverno/issues/18947) の `triage:critical-review` です。別ジョブが分類を再検証し、脅威として検知したものをラベルに反映します。この検査は Issue のラベル付けであり、セキュリティ報告をクラスタで再現する設計とは別です。本番有効化は 2026年12月1日の [`kyverno/kyverno#18978`](https://github.com/kyverno/kyverno/pull/18978) です。

### 事実を先に計算するエンジン

`kyverno/assistant` の Python エンジンは、次を事前計算します。

- PR 間のファイルと関数の衝突
- スタックブランチ（先行する変更の上に、次の変更を積んだブランチ）
- `depends on #N` の参照
- 生成ファイルの入力と出力の組
- ブランチゲート（リリース用ブランチへ進めてよいかのチェック）
- CODEOWNERS（レビュアーの担当パスを決める GitHub のファイル）
- 過去の判断のメモリ（これまでの判断を、事前計算の入力にする記録）

結果は、モデルへ渡すテキスト量にして数千トークンまで圧縮し、**MCP サーバ**（モデルが外部ツールを呼ぶための窓口）経由でモデルへ渡します。ここでのトークンは、GitHub の資格情報ではなく、モデルが読む分量の単位です。モデルはこの計算結果の上で優先度や要約を提案します。マージそのものは、モデルの判断では通りません。

### OpenShellが外から止めるもの

OpenShell は、サンドボックスの外のプロキシとスーパーバイザで境界を強制します。ホストのファイル、SSH 鍵、クラウド資格情報、ブラウザセッションはマウントしません。コードとフックは **Landlock**（Linux カーネルが、プロセスのファイルアクセスを制限する仕組み）で読み取り専用にします。

GitHub トークンの実体はサンドボックスに置きません。中に置くのはプレースホルダだけで、プロキシの出口で、許可した GitHub のエンドポイントかつ許可したバイナリに対してだけ実トークンへ差し替えます。

ネットワークは、既定ではすべて拒否します（deny-by-default）。許可は、ホスト、ポート、パス、HTTP メソッド、実行バイナリの組で切ります。GitHub 向け REST API は読み取り専用です。確認付きで行えるのは、コメント、ラベル、レビューです。プロキシが `policy_denied` で拒否するのは、GraphQL の `mergePullRequest` と、名前が merge、delete、force_push に当たる MCP ツールです。バッチ要求の中でも拒否します。監査ログは `openshell logs` として、エージェントが書き換えられない側に残します。ローカルダッシュボードは `127.0.0.1` へ転送して見ます。

プロンプトインジェクション（公開された PR や Issue の文面が、モデルの指示をすり替える攻撃）でモデルが誤っても、境界ルール自体はモデルから書き換えられません。ルールを持っているのはサンドボックスの外だからです。

### メンテナとコントリビュータで箱を分ける

| プロファイル | 主な作業 | 分離の単位 |
|---|---|---|
| メンテナ | 優先順位の付いたマージ候補の一覧、ローカルダッシュボード、平日の Slack 要約、確認付きのコメントとラベルとレビュー | サンドボックス、GitHub の資格情報、過去の判断の記録、ツール一覧 |
| コントリビュータ | Issue の選定、コード解説、サンドボックス内の再現とテスト、フォーク PR の下書き | 上と同じ単位で、メンテナ側とは独立 |

### セキュリティ報告の再現は設計に含まれる

次の段階として、`github/gh-aw` と **Agent Workflow Firewall**（AWF。エージェントの出力を、あらかじめ固定したツールへ通すファイアウォール）の上で、サンドボックス外に固定した `kind`（使い捨て Kubernetes クラスタを作るコマンド）、Helm、`kubectl` から、使い捨てクラスタへ報告を再現する構成が設計されています。検証と、その結果を出す投稿は、**CVSS 3.1**（脆弱性の深刻度を点数にする共通指標）を付ける決定論のジョブが担います。セキュリティアドバイザリの公開は、この投稿とは別に、決定論の検証ジョブか人間に固定します。

```mermaid
flowchart TD
    PR["Pull Request"] --> L0["Layer 0<br/>入口の品質"]
    L0 --> L1P["Layer 1<br/>PR の状態"]
    ISS["Issue"] --> L1I["Layer 1<br/>5つのキュー"]
    L1P --> ENG["Repo Engine<br/>事実を先に計算"]
    L1I --> ENG
    ENG --> HM["Hermes Agent<br/>判断を提案"]
    HM --> DASH["ダッシュボード<br/>127.0.0.1"]
    HM --> PX["Policy Proxy<br/>merge は拒否"]
    PX -->|"確認付きの書込"| GH["GitHub"]
    SEC["セキュリティ報告"] -.-> NEXT["計画中の再現<br/>固定ツールのみ"]
```

Issue の分類は GitHub 上で終わり、その結果と PR の状態が、メンテナ端末のエンジンの入力になります。Layer 0 と Layer 1 は GitHub 側で状態を構造化します。Layer 2 は、メンテナのローカル端末上の Docker コンテナに閉じます。

README が動作環境として挙げているのは、Apple Silicon の Mac（Docker Desktop 4.60 以上、メモリ 4 GB 以上、空きディスク約 20 GB）と、Linux amd64（カーネル 5.13 以上、Landlock が必須）です。`kyverno/assistant` の応答は、1 リポジトリあたり約 30 秒です。

## 注意点

ここからは、公開時点の件数、2026年12月24日の公開リポジトリの件数、リポジトリ自身が未検証と書いている範囲です。件数は「減った時間」ではありません。

### 時間の削減量は公開されていない

[CNCF ブログ](https://www.cncf.io/blog/2026/12/23/fighting-maintainer-fatigue-in-kyverno-automation-first-ai-second-and-an-openshell-sandbox-around-it-all/) の定量値は、執筆時点のスナップショットです。

| 項目 | 執筆時点 |
|---|---|
| オープン PR | 333 |
| `ready-for-review` | 133 |
| `needs-author-action` | 91 |
| `workflow-approval-required` | 97 |
| `merge-conflicts` | 51 |
| `milestone-pr` | 5 |
| 自動コメントを付けた PR の累計 | 815 |
| オープン Issue | 534 |
| 5キューへ分類した Issue | 519 |

メンテナ時間の削減量、マージまでのリードタイム、コントリビュータ離脱率の前後比較は公開されていません。Issue の自動分類は 2026年12月1日の本番化なので、ブログ公開時点では稼働およそ 3 週間です。

`ready-for-review` の 133 は、オープン PR 333 件のうちレビュー対象に残った件数です。残りのラベルは重複して付くため、91、97、51 を足して 333 から引く読み方はできません。

### セキュリティ報告の隔離再現は探索段階

ブログは、この再現ボットを探索中であり、まだ早いと書いています。`kyverno/assistant` の `docs/openshell-architecture.md` でも、一時再現用の `sandbox-runner` と、HTTP ボディ単位のポリシー強制は後続フェーズです。再現成功率は、運用実績としてはまだありません。

### 承認待ちがオープンPRの大半を占める日がある

2026年12月24日の `kyverno/kyverno` は、次の件数でした。変動の直接原因は公開されていません。

| 項目 | ブログ執筆時点 | 2026-12-24 |
|---|---|---|
| オープン PR | 333 | 288 |
| `ready-for-review` | 133 | 10 |
| `needs-author-action` | 91 | 60 |
| `merge-conflicts` | 51 | 40 |
| `workflow-approval-required` | 97 | 230（オープン PR の約 80%） |
| オープン Issue | 534 | 601 |

外部フォークの GitHub Actions には、人間の承認が要ります。Layer 1 のラベルは、その待ち行列を見えるようにします。待ちそのものは残ります。

### assistant 自身は初期のプロダクト

`kyverno/assistant` は 2026年9月30日の作成で、2026年12月24日時点では件数の小さいリポジトリです。ライセンスは Apache-2.0 です。[README](https://github.com/kyverno/assistant/blob/main/README.md) が未検証、または限界と書いている範囲は次です。

| 範囲 | README の扱い |
|---|---|
| Kyverno 以外のリポジトリでのフル会話 | 未検証 |
| Anthropic、OpenAI、NVIDIA のキーでの実応答 | 未検証 |
| 実際の Slack 投稿と、モデルが書いたダイジェスト全文 | 未検証 |
| 他プロジェクトでの Contributor Assistant | 未検証 |
| 人間の Approve と Requested Reviewers | 構造化データとして取得できない。読むのは未解決スレッド、Bot の承認、チェック結果。取得はロードマップ |
| ファイルをまたぐ意味的な依存 | 検知しない。扱うのはファイル、ブランチ、参照の構造的な依存 |

### サンドボックスが止めないものと、基盤の既知の穴

サンドボックスが狭めるのは、到達できる範囲です。許可した経路の中での誤判断は残ります。[`docs/sandbox-security.md`](https://github.com/kyverno/assistant/blob/main/docs/sandbox-security.md) は、エージェントの発言の正しさを保証しないと書いています。悪意ある Issue や PR が、誤分類、誤レビュー、重要バグの優先度引き下げを誘う余地は残ります。このすり替わりは **Confused Deputy**（権限を持つ側が、信頼できない入力に従って、意図しない操作をしてしまう問題）です。

GitHub トークンは OpenShell 側へ隔離されます。一方、GitHub Copilot のトークンは、サンドボックス内の書き込み可能な `/opt/hermes-home` に置かれ、流出の抑止はネットワークの allowlist に依存します。[`container/policy.yaml`](https://github.com/kyverno/assistant/blob/main/container/policy.yaml) は、`api.githubcopilot.com` が推論 API と GitHub の MCP（パス `/mcp/`）を同じホストで出すと注記しています。パス指定を誤ると、MCP のツール制限ごと迂回する設定になります。

[`SECURITY.md`](https://github.com/kyverno/assistant/blob/main/SECURITY.md) は、コンテナイメージの署名と、ビルドの来歴（provenance）の検証を推奨しています。公式の [`install.sh`](https://github.com/kyverno/assistant/blob/main/install.sh) は `ghcr.io/kyverno/assistant:latest` を、イメージの内容を指す識別子（ダイジェスト）の固定も署名検証もなしに取得し、中のランチャーをホストで実行します。ダイジェストは、動くタグ `:latest` とは別の固定値です。導入するなら、このワンライナーをそのまま実行する手順にはしません。

依存基盤の境界脆弱性は、記録上は修正済みです。追従は運用に残ります。

| 対象 | 識別子 | 内容 | 影響範囲 | 公開日 |
|---|---|---|---|---|
| OpenShell for Linux | [CVE-2026-65093](https://www.cve.org/CVERecord?id=CVE-2026-65093) | サンドボックス脱出 | 影響版は 0 から 0.0.33。修正済みと記録されている。直った版の番号は、この影響範囲の行には無い | 2026-08-25 |
| OpenShell for Linux | [CVE-2026-65086](https://www.cve.org/CVERecord?id=CVE-2026-65086) | コマンド実行を受ける処理への、OS コマンドインジェクション | 影響版は 0 から 0.0.33。修正済みと記録されている。直った版の番号は、この影響範囲の行には無い | 2026-08-25 |
| `github/gh-aw` | [GHSA-x78f-wrrj-4h24](https://github.com/github/gh-aw/security/advisories/GHSA-x78f-wrrj-4h24) | TLS の SNI（握手時に伝える接続先名）を使い、別のドメインを装って HTTPS の出口 allowlist を迂回する。深刻度は High。既存の生成ワークフローは再コンパイルが要る | 直った版は 0.89.17。機械可読の表記は 0.89.17 以下で、直った版まで影響に含めて見える | 2026-09-23 |
| `github/gh-aw` | [GHSA-8h78-hpm7-29gg](https://github.com/github/gh-aw/security/advisories/GHSA-8h78-hpm7-29gg) | safe-output（ワークフローが残す成果物）経由で、CI を起動するトークンが露出する。深刻度は Critical | 影響は 0.83.3 以上かつ 0.85.4 未満。直った版は 0.85.4 | 2026-08-27 |

OpenShell の記録は [NVIDIA Product Security 5872](https://github.com/NVIDIA/product-security/tree/main/2026/5872) にもあります。OpenShell のリポジトリは [`ai-openshell/openshell`](https://github.com/ai-openshell/openshell)、エージェントワークフローのリポジトリは [`github/gh-aw`](https://github.com/github/gh-aw) です。

## 状態の切り分けはどこまで進んでいるか

実証されている絞り込みは Layer 1 です。執筆時点では、オープン PR のうち `ready-for-review` に残ったのは約 40%（333 件中 133 件）でした。Issue は約 97%（534 件中 519 件）が、5 つのキューのいずれかへ割り当てられていました。この割合は割り当てた件数であり、分類の質を測った値ではありません。

サンドボックスの中で初めて見えた不具合の件数は公開されていません。セキュリティ報告を `kind` で再現する部分も、サンドボックス内テストの実運用の統計も、まだ出ていません。

いまのサンドボックスの役割は、不具合の発見率を上げた実績ではありません。非信頼の入力を読む AI を、メンテナの端末へ載せるときの到達範囲の封じ込めです。

## 機械が引き取る作業と人が残す作業

削減時間（週あたりの時間）は公開されていません。確認できるのは、どの反復作業が機械へ移ったかです。根拠は CNCF ブログと `#16665` です。

Layer 1 が引き取る作業は次です。

- **DCO**（Developer Certificate of Origin。コミットに署名し、投稿の出自を宣言する仕組み）の署名、CI の失敗、リベース、未解決スレッドの解消を求める定型コメント
- 放置 PR への 7 日の催促と 14 日のクローズ
- レビューされずに放置された PR への、レビュアーへの催促
- インフラ起因の CI 失敗の切り分け
- 新規 Issue について、過去の PR、修正版、類似 Issue を調べてキューへ振り分けること

Layer 2 が、設計とデモの時点で引き取る作業は、リリースに向けた横断の把握です。ブランチゲートの失敗、マイルストーンの PR 群、ファイルの衝突、生成ファイルの更新漏れ、同じ Issue に対する競合 PR を、1 回の回答とダッシュボードへ集めます。

新しい作業も残ります。`.github/assistant-org.yaml` と `assistant-org-facts.md` の更新、`workflow-approval-required` の手動承認、OpenShell と `gh-aw` のセキュリティ更新です。これらが、浮いた時間をどれだけ食うかは測られていません。正味がプラスかは、まだ判断できません。

## 外部の入力を高権限の環境へ入れる前の4段

外部の指示を AI に読ませるときの検疫と、OSS の受信箱（PR、Issue、セキュリティ報告）は、同じ問いになります。第三者が書いたテキストとコードを、権限の強い環境へ入れる前に、どこで選別するかです。

Kyverno の設計から取り出せる最小の契約は、4段です。

| 段 | 置くもの |
|---|---|
| 1. 決定論のゲートを先に置く | 形式、CI、DCO、衝突、再現コマンドの有無など、機械で落とせる欠格を、AI の起動前に落とす。この段は AI を使わず、シークレットを持たない |
| 2. 事実の計算と推論を分ける | 依存、ファイル衝突、過去の履歴は決定論のコードが計算する。LLM に渡すのは要約と優先度の判断だけ |
| 3. 隔離をインフラで強制する | 非信頼の入力を読むエージェントを、ホストの資産、実資格情報、マージ権限から切り離す。手段は外部プロキシ、Landlock、**Seccomp**（プロセスが呼べるシステムコールを絞る Linux の仕組み）、AWF。監査ログはエージェントが届かない場所に残す |
| 4. 書き込みとマージを分ける | AI は提案、下書き、限定されたラベルまで。マージや、セキュリティアドバイザリの公開は、決定論の検証ジョブか人間に固定する |

この 4 段は、`kyverno/assistant` 一式を入れる契約ではありません。第 1 段だけでも、未整備の PR にモデルの利用枠とメンテナの注意を割かない、という効果は取り出せます。

## 規模で選ぶ3つの型

同じ受信箱に対する型は、Kyverno の 3 層だけではありません。

| 観点 | Kyverno の 3 層 | 入口の規約で止める型 | 単発の AI レビュー |
|---|---|---|---|
| 主目的 | 大量の PR と Issue の状態を見せ、横断の優先順位を付け、AI の補助を隔離する | AI による低品質な投稿の発生源と、報奨そのものを規約で抑える | 1 本の PR のコード品質を見る |
| プロンプトインジェクションへの耐性 | PR のラベル付けはモデルを通さない。アシスタントの merge はプロキシが拒否する。Issue 分類の gh-aw は、シェルなしと読み取り専用までが明示 | 高い。受信箱の処理へ AI を入れない | 低から中。ホスト直結のエージェントは、端末内の資格情報や広い権限のトークンへ届き得る |
| リポジトリを横断する文脈 | 高い。ファイル衝突、スタックブランチ、ブランチゲート、競合 PR を事前計算する | 低い。人手か、既存の CI にとどまる | 低い。1 本の diff が単位 |
| 導入と保守のコスト | 高い。組織の設定、CI、ディスク約 20 GB、OpenShell と `gh-aw` の脆弱性追従 | 低い。方針の文書、バグバウンティの見直し、PR テンプレートの厳格化 | 低から中。GitHub App、または既存の CLI |
| コミュニティとの摩擦 | 中。7 日警告と 14 日クローズは、下記の論文が離脱との相関を報告している | 中から高。禁止や締め出しは、善意の AI 利用も弾き得る | 低い。コメントの多さがノイズになる程度 |
| 向く前提 | オープン PR が 100 件を超え、専任のメンテナか、無償のモデル枠がある大規模 OSS | 規模を問わない。保守の余力が小さく、低品質な AI 投稿の比率が高いとき | 小規模から中規模。Kyverno 型の Layer 0 としても併用できる |

入口の規約の実例は 2 つあります。[Ghostty の `AI_POLICY.md`](https://github.com/ghostty-org/ghostty/blob/main/AI_POLICY.md) は、AI 利用の開示と、理解できないコードの即時クローズを明文化しています。curl は、Daniel Stenberg のブログによれば、2025 年に有効な報告の比率が 15% 超から 5% 未満へ下がり、[2026年1月に HackerOne のバグバウンティを終了](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/) しています。低品質な報告の増加は [2025年7月の記事](https://daniel.haxx.se/blog/2025/07/14/death-by-a-thousand-slops/) に書かれています。

7 日と 14 日の自動クローズを「摩擦は中」と見るときの外部根拠は、Khatoonabadi と Costa の論文です。20 の大規模 OSS を調べ、stale bot の自動クローズとコントリビュータの離脱に相関があると報告し、[arXiv:2305.18150](https://arxiv.org/abs/2305.18150) として公開されています。これは Kyverno 自身の離脱率の計測ではありません。

## 段階的に採るときの順番

処理の順（決定論の仕分けを先に置き、非信頼の入力を読む AI はインフラの境界で隔離する）は、外部からの PR と Issue を捌く型として成立しています。根拠は、本番リポジトリで Layer 1 の件数が出ていること、README と `docs/sandbox-security.md` が実サンドボックスと実トークンで merge 系の操作を `policy_denied` にしたと書いていること、事実の事前計算が、モデルの誤りと、モデルへ渡すテキスト量の両方を狭める設計であることです。

`kyverno/assistant` のフルスタックは、初期段階でコストが高いです。多くのプロジェクトは、Layer 0 と Layer 1 からで足ります。OpenShell と `gh-aw` まで含む一式は、大規模な CNCF プロジェクトでの先行実験と見るのが、公開されている範囲に合います。

採る順は次の 3 段階です。

1. **入口の規約と Layer 0 から Layer 1。** どのプロジェクトでも先に固めます。マージ権限や AI レビューの前に、AI 利用の開示、再現コマンドと検証結果の明記、DCO とテストと衝突の自動チェックを必須にします。AI レビューは、決定論のチェックを通過した PR にだけ走らせます。最初の導入物は、シークレット不要のラベル付けで、ラベルを本番に付けない試し（preview または dry-run）から始められます。
2. **Layer 1 の可視化。** 中規模以上で足します。状態ラベルで待ち行列を見えるようにします。stale の日数は、コントリビュータが平日にいるか、週末ボランティアが多いかで変えます。自動クローズの前に、`no-stale` のような免除ラベルを用意します。
3. **Layer 2 の隔離アシスタント。** 大規模で、専任の保守余力があるときだけ検討します。公開された Issue と PR を読む AI を入れるなら、ホスト直結にはしません。プレースホルダの資格情報、出口のプロキシ、merge 不可をインフラで強制します。資格情報は権限を細かく切ったもの（fine-grained token）にし、Contents の書き込み権限と Admin は付けません。イメージはダイジェストで固定し、署名を検証します。OpenShell と `gh-aw` の勧告監視を、運用手順に入れます。

第 3 段階の前に、上の注意点にある未検証項目と、Copilot トークンの置き場所と、`install.sh` の `:latest` を、導入条件として読みます。ここを飛ばすと、隔離したつもりで別の資格情報がサンドボックス内に残ります。

## まだ数字が無い問い

採用の判断を、次の 4 つが埋まるまで「時間は減る」に寄せる根拠はありません。

1. Layer 1 と Layer 2 で浮く時間から、設定ファイルの保守、CI の承認、サンドボックス基盤のセキュリティ更新を引いた正味はプラスか。
2. 2026年12月24日に `ready-for-review` が 133 件から 10 件へ減り、`workflow-approval-required` が 97 件から 230 件へ増えた直接原因は、ワークフローの再評価か、新しいフォーク PR の流入か。
3. AWF と `kind`（使い捨てクラスタを作るコマンド）による再現が本番へ進んだとき、再現の成功率、偽陰性、CI の課金はどの水準か。
4. 7 日の警告と 14 日のクローズは、週末に作業する初回コントリビュータの定着を下げるか。

## まとめ

Kyverno が公開した対策は、PR と Issue の状態を AI の前に決定論で分け、AI には事実の計算結果だけを渡し、実行と資格情報とマージ権限は OpenShell の外で止める、という順です。時間削減の前後比較は無く、2026年12月24日の公開状態では承認待ちがオープン PR の約 80% を占めていました。

判断の基準は、オープン PR が 100 件を超えて専任の余力があるなら第 3 段階まで検討し、それ以外は入口の規約と Layer 1 の決定論ゲートで止める、です。フルスタックの導入は、イメージのダイジェスト固定と、既知の境界脆弱性への追従が手順に入ってからにします。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- Suhaani Agarwal, CNCF Blog (2026-12-23): [Fighting maintainer fatigue in Kyverno](https://www.cncf.io/blog/2026/12/23/fighting-maintainer-fatigue-in-kyverno-automation-first-ai-second-and-an-openshell-sandbox-around-it-all/)
- [kyverno/assistant README](https://github.com/kyverno/assistant/blob/main/README.md)
- [docs/sandbox-security.md](https://github.com/kyverno/assistant/blob/main/docs/sandbox-security.md)
- [container/policy.yaml](https://github.com/kyverno/assistant/blob/main/container/policy.yaml)
- [install.sh](https://github.com/kyverno/assistant/blob/main/install.sh)
- [SECURITY.md](https://github.com/kyverno/assistant/blob/main/SECURITY.md)
- [kyverno/kyverno#16665](https://github.com/kyverno/kyverno/issues/16665)
- [kyverno/kyverno#18978](https://github.com/kyverno/kyverno/pull/18978)
- [kyverno/kyverno#18818](https://github.com/kyverno/kyverno/pull/18818)
- [kyverno/kyverno#18947](https://github.com/kyverno/kyverno/issues/18947)
- [ai-openshell/openshell](https://github.com/ai-openshell/openshell)
- [github/gh-aw](https://github.com/github/gh-aw)
- [CVE-2026-65093](https://www.cve.org/CVERecord?id=CVE-2026-65093)
- [CVE-2026-65086](https://www.cve.org/CVERecord?id=CVE-2026-65086)
- [NVIDIA Product Security 5872](https://github.com/NVIDIA/product-security/tree/main/2026/5872)
- [GHSA-x78f-wrrj-4h24](https://github.com/github/gh-aw/security/advisories/GHSA-x78f-wrrj-4h24)
- [GHSA-8h78-hpm7-29gg](https://github.com/github/gh-aw/security/advisories/GHSA-8h78-hpm7-29gg)
- Daniel Stenberg: [Death by a thousand slops](https://daniel.haxx.se/blog/2025/07/14/death-by-a-thousand-slops/)
- Daniel Stenberg: [The end of the curl bug-bounty](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/)
- [ghostty-org/ghostty AI_POLICY.md](https://github.com/ghostty-org/ghostty/blob/main/AI_POLICY.md)
- Khatoonabadi and Costa: [arXiv:2305.18150](https://arxiv.org/abs/2305.18150)
