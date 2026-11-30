---
title: "MCP仕様の3月・9月定期リリースサイクルと実装追従の仕組み"
emoji: "📅"
type: "tech"
topics: ["MCP", "AI", "Protocol", "Architecture"]
published: false
---

Model Context Protocol（MCP）の仕様改訂を、原則として毎年 3 月と 9 月の半年ごとに定期公開する運用が [MCP 公式ブログ（2026-11-11）](https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/)、[SEP-3398](https://modelcontextprotocol.io/seps/3398-release-cycle-updates)、および [Release Cycle ページ](https://modelcontextprotocol.io/community/release-cycle) で示されました。

この記事では、MCP の定期リリースサイクルの構造とデータモデル、本番環境でプロトコル版を固定する構築・利用手順、互換試験や非推奨移行を含む運用方法、そして報道記事と一次資料の差異を含む注意点までを整理します。MCP クライアント・サーバや SDK を運用するエンジニアが、仕様更新への追従計画と検証窓口を設計するための実務リファレンスとして活用できます。

![記事の全体像](/images/mcp-mcp-publickey1-jp-mcp39-p1_20261130/overview.png)
*この記事の全体像。以下、順に解説します。*

## MCP仕様の定期リリースサイクルとは

MCP の仕様改訂は、公開日を表す日付形式 `YYYY-MM-DD` を版識別子として管理します。プロトコル改訂には、消費向けではない作業中の草案である `Draft`、利用可能で後方互換の変更を受け続け得る現行版の `Current`、過去の完成版で変更されない `Final` の 3 状態があります。2026-11-30 時点の現行 `Current` は `2026-07-28` です。

2026-11-11 の MCP 公式ブログは、以後の仕様公開を原則として 3 月と 9 月の最終火曜日、6 か月間隔に揃えると発表しました。次の目標公開日は `2027-03-30` であり、公式ブログではその公開で版 `2027-03-30` を見込んでいます。[Release Cycle ページ](https://modelcontextprotocol.io/community/release-cycle) は仕様の版に公開日の `YYYY-MM-DD` を用いると記述しており、[Versioning ページ](https://modelcontextprotocol.io/docs/learn/versioning) では後方非互換の変更があった日付で版識別子を更新し、後方互換の変更のみの場合は既存の版識別子を維持する仕組みとしています。

各リリースの作業は 8 か月のサイクルで進行します。公開間隔が 6 か月であるため、あるリリースの終盤 2 か月は、次のリリースの計画期間と並行して重なります。仕様変更の提案文書である SEP（Specification Enhancement Proposal）のうち、期限までに準備が整っていないものは、リリース日を延期せず次のサイクルへ送られます。

この運用変更において、メッセージ形式やプロトコル版の合意手順は現行のまま維持されます。日付付きの版識別子も継続するため、既存のクライアントとサーバは現行の通信方式をそのまま使い続けられます。

定期リリースの追従単位は「中核仕様の `Current` 改訂」です。作業部会（Working Group）の草案、中核仕様とは別の拡張リポジトリで管理される拡張（Extensions）の公開ライフサイクル、SDK や公式の参照サーバのセキュリティ修正は、中核仕様の 3 月・9 月の暦とは別の周期で管理されます。これらの境界と細かな差異は後述の「注意点」で整理します。

## 特徴

MCP の定期リリースサイクルは、公開日固定（Time-based Release）と段階的な凍結ゲートを組み合わせた点に特徴があります。主なルールは次のとおりです。

- **半年ごとの定期公開**: 公開は 6 か月ごとで、原則として 3 月と 9 月の最終火曜日です。2027 年 3 月の最終火曜日は `2027-03-30`、2027 年 9 月の最終火曜日は `2027-09-28` です。公式ブログの時系列図の代替テキストでも、目標として `2027-03-30` と `2027-09-28` が示されています。
- **8 か月サイクルの 7 つの区切り**: 計画開始は公開の 8 か月前、コアメンテナ（仕様の受理やフリーズ例外を決定する権限者）のレビュー開始は 6 か月前、ソフトフリーズ（対象リリースに含める新機能を確定し以後は不具合修正と明確化に絞る区切り）は 2.5 か月前、次サイクルの計画開始は 2 か月前、Tier 1 SDK（対象仕様版の必須適合試験合格率 100% などの基準を満たす公式主要 SDK 群）のベータ公開は 1.5 か月前、ハードフリーズ（重大な欠陥以外の変更を止める最終凍結点）は 1 か月前です。
- **ソフトフリーズの完了条件**: ソフトフリーズまでに、そのリリースへ含める SEP は状態が `Final`（仕様文・スキーマ・変更履歴・参照実装・適合試験などの要件が揃った最終状態。冒頭のプロトコル改訂の `Final` とは別の SEP 側の状態）であり、かつプルリクエストがマージ済みである必要があります。提案として受理されただけの `Accepted` 状態では条件を満たしません。ソフトフリーズからハードフリーズまでの期間は、凍結した範囲の不具合修正、表現の磨き込み、仕様の明確化に限定されます。
- **ハードフリーズ後の緊急例外**: ハードフリーズ後に仕様へ取り込めるのは、重大なセキュリティ脆弱性、またはリリースを止める正しさ（correctness）や相互運用（interoperability）の欠陥に限られます。承認には、投票資格を持つ適格なコアメンテナ全員の過半数による記録投票が必要です。
- **未完成提案の次サイクル送り**: 期限に間に合わなかった提案は、次以降のリリースで再検討します。受理済みの状態は取り消されずに維持されますが、実質的な再設計を伴う場合は再レビューの対象になります。公開日は未完成の提案のために延期されません。
- **リリースマネージャの引継ぎ体制**: 各リリースには主担当と副担当のリリースマネージャ（公開暦やレビュー順、凍結範囲、SDK 準備状況を進行管理する担当者）を置きます。副担当は次のサイクルの主担当を兼ねることで、重なる 2 か月を引き継ぎます。公式ブログの説明文では、次サイクルの公開に向けて Luca Chang が Den Delimarsky と David Soria Parra に加わると記載されています。
- **SEP 種別と拡張の扱い**: 仕様本文ではなく運用手続きや情報提供を扱う Process 種別および Informational 種別の SEP は、受理と実装要件の完了後、中核仕様の公開日とは独立して効力を持ちます。拡張は独自の公開ライフサイクルに従います。一方で、レビュー窓（公開 6 か月前からソフトフリーズまでの審査期間）自体はすべての SEP 種別に適用されます。
- **移行期のスケジュール**: 以前の目標だった 2026 年 12 月のリリースは `2027-03-30` へ移行します。直前の仕様公開は `2026-07-28` です。最初のサイクルは 2026 年 8 月に完了した計画を用います。2027 年 9 月リリースの計画は 2027 年 1 月下旬、2028 年 3 月リリースの計画は 2027 年 7 月下旬に開始されます。
- **版識別子と機能ライフサイクルの分離**: 仕様の版識別子は後方非互換の変更があった公開日で更新され、後方互換の変更だけでは増えません。個々の機能はこれとは別に `Active`、`Deprecated`、`Removed` の状態を持ちます。

中核仕様・拡張・実装セキュリティ修正の違いを整理すると、次の表のようになります。

| 比べるもの | 中核仕様の定期リリース | 拡張の公開 | 実装のセキュリティ修正 |
|---|---|---|---|
| 暦と変更時期 | 原則 3 月・9 月の最終火曜 | 段階遷移は拡張独自のライフサイクル。ただし Experimental / Beta は同一中核改訂内でも変更でき、Stable 拡張のプロトコル上の振る舞いは中核改訂内で固定（変更は次の新中核改訂公開時） | 対象リポジトリの GHSA。仕様の公開日を待たない |
| 入るもの | ソフトフリーズまでに Final でマージされた SEP | 拡張リポジトリの公開段階（Experimental / Beta / Stable 等）。段階が変わっても拡張識別子は維持 | その実装の欠陥。仕様が原因なら仕様メンテナと協議 |
| 日付が動く条件 | 未完成提案では動かない | 中核のフリーズとは別手続きで段階を管理 | 仕様改訂の日付は動かさない |
| 実装者が固定するもの | 本番が話す Current の `YYYY-MM-DD` | Stable は拡張識別子と対応する中核改訂。Experimental / Beta は拡張識別子に加え、拡張が公開する `revision`（未提供なら試験対象の仕様コミットや実装版） | パッチを当てた SDK とサーバの版 |

ここで GHSA（GitHub Security Advisories）とは、GitHub リポジトリ上でセキュリティ脆弱性を非公開で報告・調整・公開するための仕組みです。

MCP 公式ブログが公開している時系列図を以下に示します。図の日付は目標の並びを表しており、各サイクルの正確な締切日時はリリースマネージャが公開する暦が正本となります。

![2027-03-30 と 2027-09-28 を目標にした MCP 仕様リリースの時系列](/images/mcp-mcp-publickey1-jp-mcp39-p1_20261130/01_timeline.png)

各マイルストーンの公開前月数と成果物は次のとおりです。

| マイルストーン | 公開の何か月前か | 結果 |
|---|---|---|
| 計画開始 | 8 | ロードマップ案と、メンテナ・作業部会からの依存関係 |
| コアメンテナレビュー開始 | 6 | 優先順位の公開と、予定された SEP レビュー |
| ソフトフリーズ | 2.5 | レビュー終了。入れる SEP は Final かつマージ済み |
| 次サイクルの計画開始 | 2 | 次の公開に向けた計画が始まる |
| SDK ベータ | 1.5 | Tier 1 SDK が凍結仕様に対応したベータを出す |
| ハードフリーズ | 1 | 重大なセキュリティ脆弱性か、リリースを止める正しさまたは相互運用の欠陥に限る。承認は適格なコアメンテナの過半数の記録投票 |
| 公開 | 0 | 仕様、リリースノート、実装と移行の案内、SDK 準備状況 |

## 構造

MCP の仕様リリース暦は、変更提案を作成する役割、それを仕様改訂として審査・公開する手続き、そして公開された改訂を実装して通信するクライアント・サーバ群の 3 層に分かれています。以下では規格・プロセスの論理構造を C4 の 3 階層に見立て、関係者全体の文脈（システムコンテキスト）、フェーズ構成（コンテナ）、フリーズ後の例外処理（コンポーネント）の順で整理します。

### システムコンテキスト図

```mermaid
flowchart LR
    author["提案者"]
    wg["作業部会"]
    cm["コアメンテナ"]
    rm["リリースマネージャ"]
    sdk["SDK メンテナ"]
    impl["クライアントとサーバ"]
    cycle["仕様リリース暦"]
    spec["日付付き仕様"]
    disclose["セキュリティ開示"]
    author --> wg
    wg --> cycle
    cm --> cycle
    rm --> cycle
    cycle --> spec
    spec --> sdk
    spec --> impl
    impl --> rm
    disclose --> cm
```

| 要素名 | 説明 |
|---|---|
| 提案者 | SEP の本文、仕様差分、参照実装、必要な適合試験（仕様準拠を検証する試験スイート）を用意する |
| 作業部会 | ドメインのレビューと、正式レビュー前のスポンサーシップを行う |
| コアメンテナ | 受理、フリーズ例外、非推奨と撤去の時期を決める |
| リリースマネージャ | 暦、レビュー順、凍結範囲、SDK 準備状況、公開を追う |
| SDK メンテナ | 受理後に実装を始め、Tier 1 はベータと安定版の期限を持つ |
| クライアントとサーバ | 公開された改訂を話し、ベータ期間に不具合を返す |
| 仕様リリース暦 | 8 か月サイクルと 6 か月公開を結ぶ手続き |
| 日付付き仕様 | `YYYY-MM-DD` の Current または Final |
| セキュリティ開示 | 実装の GHSA。仕様欠陥なら仕様メンテナとの協議に進む |

### コンテナ図

8 か月サイクルの内部は「計画」「レビュー窓」「安定化」「公開」の 4 段階で構成されます。

```mermaid
flowchart TB
    subgraph planBox ["計画"]
        roadmap["ロードマップ"]
        intake["通年の受付"]
    end
    subgraph reviewBox ["レビュー窓"]
        agenda["会議の 2 週間前に議題"]
        comment["会議前週のコメント"]
        vote["提示後 7 日の投票"]
    end
    subgraph stabBox ["安定化"]
        soft["ソフトフリーズ"]
        beta["Tier 1 のベータ"]
        hard["ハードフリーズ"]
    end
    subgraph pubBox ["公開"]
        dated["仕様本文"]
        notes["リリースノート"]
        ready["準備状況の要約"]
    end
    planBox --> reviewBox
    reviewBox --> stabBox
    stabBox --> pubBox
```

| 要素名 | 説明 |
|---|---|
| 計画 | 公開の 8 か月前から 6 か月前まで。優先順位は受理も収録も保証しない |
| 通年の受付 | SEP レビューキューは年中受け付ける。受付はレビュー時間を予約しない |
| レビュー窓 | 公開の 6 か月前からソフトフリーズまで。正式レビューは定例のコアメンテナ会議で行う |
| 議題 | 準備できた正式レビューが事前レビューより先。ロードマップに沿うものが先。同じなら readiness（正式レビュー準備完了状態）が古いものが先 |
| 投票 | 適格コアメンテナの過半数が賛成で受理。出席者だけの過半数では足りない。棄権は賛成に数えない |
| 安定化 | ソフトフリーズで範囲が固まり、ハードフリーズで緊急修正以外が止まる |
| 公開 | 日付付き仕様と案内を出す。Tier 1 の安定版が遅れても仕様の日付は動かない |

### コンポーネント図

ソフトフリーズ以降の境界条件と、ハードフリーズ後の緊急修正フローは次のとおりです。ハードフリーズ後の緊急修正には SEP もスポンサーも会議発表も不要であり、主担当リリースマネージャが通常のプルリクエストで手続きを進めます。

```mermaid
flowchart TD
    softIn["ソフトフリーズ時点の提案"]
    unmerged["未マージは次サイクル"]
    stay["受理済みは受理のまま"]
    dateHold["日付は動かない"]
    defect["欠陥の記録"]
    gate{"緊急基準に合うか"}
    vote["全員対象の記録投票"]
    check["実装レビューと適合試験"]
    merge["マージとノート更新"]
    later["次のサイクルへ送る"]
    dropPr["撤去差分を提示"]
    dropVote["撤去案の記録投票と検証"]
    drop["残りを予定どおり公開"]
    softIn --> unmerged
    softIn --> stay
    unmerged --> dateHold
    stay --> dateHold
    defect --> gate
    gate -->|"合う"| vote
    gate -->|"合わない"| later
    vote --> check
    check --> merge
    check -->|"安全に直せない"| dropPr
    dropPr --> dropVote
    dropVote --> drop
```

| 要素名 | 説明 |
|---|---|
| ソフトフリーズ時点の提案 | そのリリースへ入れる SEP は Final かつマージ済みである。受理だけでは足りない |
| 未マージは次サイクル | フリーズ開始時に未マージのものは、受理済みでも投票中でも次のサイクルで再び検討する |
| 受理済みは受理のまま | 未完成でも、受理という状態は取り消さない。実質的な再設計は再レビューになる |
| 日付は動かない | 未完成の提案があっても、公開日は動かない |
| 欠陥の記録 | 何が壊れているか、なぜ次のリリースまで待てないか、最小の差分か、SDK と成果物への影響かをプルリクエストに書く |
| 緊急基準 | 重大なセキュリティ脆弱性か、リリースを止める正しさまたは相互運用の欠陥である |
| 記録投票 | 投票期間は原則 7 日。主担当は理由を知らせて短縮できる。賛成は適格者の過半数のままである |
| 実装レビュー | 影響する実装のメンテナが見る。観測できる振る舞いが変わるなら適合試験も更新する |
| 機能を外す | 間に合わない欠陥は、その新機能と依存変更を外す撤去差分を提示し、同じ緊急基準と全員対象の記録投票・検証を経て外せる。残りの仕様は予定日に出る |
| 開示中の記録 | セキュリティの機微は、開示が許されるまで制限付きチャネルに置く |

## データ

リリース運用で扱う主要なエンティティは、サイクル・提案・仕様改訂・SDK の 4 領域に整理できます。

### 概念モデル

```mermaid
flowchart TB
    subgraph cycleBox ["リリースサイクル"]
        milestone["マイルストーン"]
        manager["リリースマネージャ"]
    end
    subgraph proposalBox ["提案"]
        sep["SEP"]
        sponsor["スポンサー"]
        recordedVote["記録投票"]
    end
    subgraph revBox ["仕様改訂"]
        revision["プロトコル改訂"]
        deprecation["非推奨記録"]
    end
    subgraph sdkBox ["SDK"]
        readiness["準備状況"]
    end
    sponsor --> sep
    sep --> recordedVote
    sep --> milestone
    manager --> milestone
    milestone --> revision
    revision --> deprecation
    revision --> readiness
```

| 要素名 | 説明 |
|---|---|
| リリースサイクル | 1 つの目標公開日に対する 8 か月の作業 |
| マイルストーン | 公開からの月数で表す区切り。半か月を含む。正確な日時は公開暦が持つ |
| リリースマネージャ | 主担当と副担当。副担当は次サイクルの主担当を兼ね、重なる 2 か月をまたぐ |
| SEP | 仕様変更の提案。作業状態の一例が Accepted である。SEP-3398 は Accepted であり、Final とは別の状態である |
| 後援グループ（Sponsoring Group） | 提案を後援して正式レビューのキューへ出す作業部会またはコアメンテナ集団 |
| 担当スポンサー（Sponsor） | 後援グループから指名され、SEP の状態更新や `Final` 要件の確認を担う個人 |
| 記録投票 | 投票対象の改訂、締切、および投票開始時に確定した有権者一覧（Lead Maintainer を含み、引退した emeritus を除く Core Maintainer 全員）を残す |
| プロトコル改訂 | `YYYY-MM-DD`。Draft、Current、Final のいずれか |
| 非推奨記録 | 機能名、非推奨になった改訂、移行先、最早撤去（撤去可能になる最初の改訂）、緊急短縮時の最短猶予（下限） |
| 準備状況 | SDK の版、適合結果、欠け、担当、見込日 |

### 情報モデル

以下のクラス図における属性名は、公式ドキュメント群の概念を整理するために付与した名称であり、MCP 公式の JSON スキーマフィールド名ではありません。`2027-03-30` サイクルの具体的な日付は [投票サイトの 2027-03-30 リリースページ](https://voting.modelcontextprotocol.io/p/releases/2027-03-30) の掲載内容に基づいています。

```mermaid
classDiagram
    class ReleaseCycle {
        targetDate date
        cadenceMonths int
        cycleMonths int
        overlapMonths int
    }
    class Milestone {
        name string
        monthsBefore number
        outcome string
    }
    class SepProposal {
        number int
        title string
        status string
        sepType string
        createdOn date
        acceptedOn date
    }
    class ReleaseManager {
        role string
        duty string
    }
    class ProtocolRevision {
        versionId string
        revisionState string
    }
    class DeprecationRecord {
        featureName string
        deprecatedIn string
        migrationTarget string
        minimumWindowMonths int
        earliestRemovalRule string
        expeditedFloorDays int
    }
    class SdkReadiness {
        sdkVersion string
        conformanceResult string
        gap string
        owner string
        expectedOn date
    }
    class RecordedVote {
        targetRevision string
        votingDays int
        approvalRule string
        mayShorten boolean
        outcome string
    }
    class EmergencyCorrection {
        kind string
        recordedWithoutSep boolean
    }
    ReleaseCycle "1" --> "many" Milestone
    ReleaseCycle "1" --> "many" SepProposal
    ReleaseCycle "1" --> "2" ReleaseManager
    ReleaseCycle "1" --> "1" ProtocolRevision
    ProtocolRevision "1" --> "many" DeprecationRecord
    ProtocolRevision "1" --> "many" SdkReadiness
    SepProposal "1" --> "0..*" RecordedVote
    EmergencyCorrection "1" --> "1" RecordedVote
```

| 要素名 | 説明 |
|---|---|
| ReleaseCycle.targetDate | 次の目標公開日は 2027-03-30。公式ブログはその版を見込む |
| ReleaseCycle.cadenceMonths | 公開間隔。6 |
| ReleaseCycle.cycleMonths | 1 サイクルの長さ。8 |
| ReleaseCycle.overlapMonths | 連続サイクルの重なり。2 |
| Milestone.monthsBefore | 8、6、2.5、2、1.5、1、0 |
| SepProposal.status | SEP-3398 は 2026-11-30 時点の SEP ページで Accepted。Created は 2026-09-17、Accepted は 2026-10-14 |
| SepProposal.sepType | SEP-3398 は Process |
| ProtocolRevision.versionId | 現行 Current は 2026-07-28。接続時の初期化握手（initialize）を行うレガシー方式は 2025-11-25 以前（詳細は後述の「利用方法」を参照） |
| ProtocolRevision.revisionState | Draft は消費向けではない。Current は利用でき、後方互換の変更を受け続け得る。Final は過去の完成版で変わらない |
| DeprecationRecord.migrationTarget | 台帳が示す移行先。Dynamic Client Registration は Client ID Metadata Documents、旧トランスポートの HTTP+SSE は現行の HTTP ベース方式である Streamable HTTP |
| DeprecationRecord.minimumWindowMonths | 新規の非推奨は 12 以上。起算は SEP が Final になった日ではなく、非推奨を載せた改訂が Current になった日 |
| DeprecationRecord.earliestRemovalRule | 窓が経過した日以降に Current として出る最初の改訂。実際の削除はその時点のコアメンテナ判断で、さらに後でもよい |
| DeprecationRecord.expeditedFloorDays | 公開済みアドバイザリ、または実環境での悪用が記録され、その場の緩和が無いとき、最短 90 日まで短縮できる |
| SdkReadiness | 準備状況は SDK の版、適合結果、欠け、担当、見込日を持つ。ベータの 1.5 か月は Milestone 側の区切り |
| RecordedVote.approvalRule | 適格コアメンテナの過半数の賛成。会議出席者の過半数ではない。SEP の受理票に加え、SEP を要しない緊急修正も記録投票を持つ |

[Deprecated Features（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/deprecated) の非推奨台帳が示す最早撤去の一覧は次のとおりです。2026-11-30 時点で Removed の節は空です。

| 機能 | 非推奨になった改訂 | 最早撤去の書き方 |
|---|---|---|
| Roots | 2026-07-28 | 2027-07-28 以降に出る最初の改訂 |
| Sampling | 2026-07-28 | 2027-07-28 以降に出る最初の改訂 |
| Logging | 2026-07-28 | 2027-07-28 以降に出る最初の改訂 |
| Dynamic Client Registration | 2026-07-28 | 2027-07-28 以降に出る最初の改訂 |
| includeContext の thisServer と allServers | 2025-11-25 | Sampling に従う |
| HTTP+SSE トランスポート | 2025-03-26 | 政策導入前の非推奨を再分類した SEP-2596 が Final になってから 3 か月（2026-06-03 UTC に Final 化、猶予は 2026-09-03 に満了。実際の撤去はリリース準備時の判断） |

## 構築方法

ここでの構築とは、MCP サーバ自体のインストール手順ではなく、本番環境が通信に使うプロトコル改訂をリリース暦に合わせて固定・検証する仕組みの整備を指します。以下ではローカル宣言ファイルや日付計算の実装例を用いて、環境分離と計画目標の確認手順を示します。

### 本番が話す改訂を宣言する

2026-11-30 時点の現行 `Current` は `2026-07-28` です。草案ディレクトリ（`schema/draft`）の仕様は `Draft` であり、消費向けではありません。次の JSON は MCP 公式の設定ファイル形式ではなく、本番環境が固定する公開済み改訂（本番ピン）と検証チャネルを分離するためのローカル宣言の例です。

- `productionRevision` には、`Current` として公開済みの日付だけを置きます。
- `verificationRevisions` には、ベータ期間に検証する次の目標日を置きます。本番ゲートはここを参照しません。
- `draftChannel` は公式が草案を置く場所の識別であり、本番ピンには含めません。

```json
{
  "productionRevision": "2026-07-28",
  "releasedRevisions": ["2025-11-25", "2026-07-28"],
  "verificationRevisions": ["2027-03-30"],
  "draftChannel": "schema/draft"
}
```

### 公開からの月数を計画目標に戻す

SEP-3398 では、公開前月数（8、6、2.5 など）はあくまで計画目標であり、正確な締切は公開されたリリース暦が正本であるとされています。次の Python コードは、端数 0.5 を 15 日として公開日から計画目標日を逆算するローカル点検用の実装例です。逆算した日付をそのまま本番の確定締切として固定しないようにします。

```python
import datetime as dt


def shift_calendar_months(day: dt.date, months: int) -> dt.date:
    index = day.month - 1 - months
    year = day.year + index // 12
    month = index % 12 + 1
    if month == 12:
        next_month = dt.date(year + 1, 1, 1)
    else:
        next_month = dt.date(year, month + 1, 1)
    last = (next_month - dt.timedelta(days=1)).day
    return dt.date(year, month, min(day.day, last))


def planning_target(release: dt.date, months_before: float) -> dt.date:
    whole = int(months_before)
    shifted = shift_calendar_months(release, whole)
    if months_before != whole:
        shifted -= dt.timedelta(days=15)
    return shifted


if __name__ == "__main__":
    release = dt.date(2027, 3, 30)
    offsets = (8, 6, 2.5, 2, 1.5, 1, 0)
    for offset in offsets:
        print(offset, planning_target(release, offset).isoformat())
```

`2027-03-30` を入力して実行すると、計画目標は `2026-07-30`、`2026-09-30`、`2027-01-15`、`2027-01-30`、`2027-02-13`、`2027-02-28`、`2027-03-30` になります。2026-11-30 時点の [投票サイトの 2027-03-30 リリースページ](https://voting.modelcontextprotocol.io/p/releases/2027-03-30) では、計画開始 `2026-07-30`、レビュー開始 `2026-09-30`、ソフトフリーズ `2027-01-15`、SDK ベータ `2027-02-13`、ハードフリーズ `2027-02-28`、公開 `2027-03-30` が掲載されています。2 か月前の次サイクル計画開始にあたる `2027-01-30` はそのページの行に含まれていません。また、SEP-3398 が最初のサイクルは 2026 年 8 月に完了した計画を使うと書く一方、投票ページは計画開始を `2026-07-30`（到達済み）と表示しています。この差の扱いは「注意点」で整理します。

### Tier 1 の期限を同じオフセットで見る

Tier 1 SDK のベータおよび安定版の期限が対象とするのは、ティア方針が必須とする機能です。実験的機能と拡張は必須範囲に入りません。[SDK Tiers ページ](https://modelcontextprotocol.io/community/sdk-tiers) はこれとは別に、Tier 1 に対して次の基準を求めています。

- 対象仕様版に適用される必須適合試験の合格率 100%（`pending`、`skipped`、`disputed`、実験的機能、対応を表明していないレガシー互換試験は分母から除外）
- issue は 2 営業日以内にトリアージ（解決ではなくラベル付けと妥当性判断）
- 重大バグ（P0）はラベル付与から 7 日以内に解決（クローズ）

リリース暦に対する SDK の期限と遅延時の扱いは次のとおりです。

- ベータは公開の 1.5 か月前が目標です。クライアントとサーバの開発者は、ハードフリーズまでの約半月間で不具合を報告します。
- 安定版は仕様の公開前に出す計画です。ベータまたは安定版の期限に遅れた場合は、リリースマネージャが Core Maintainers と SDK Working Group の双方へエスカレーションし、遅延をリリース案内にも明記します。仕様の公開日は予定どおり維持され、遅れによって自動的にティアが降格することはありません。
- SDK 側の実装は SEP が受理された時点で開始することが推奨されます。SDK 実装の完了は SEP が `Final` になる必須条件ではありません。

```text
公開日の目標: 2027-03-30
ベータの計画目標: 公開の 1.5 か月前
安定版: 仕様公開より前
ベータのノートに書くもの: 目標の仕様版、使える機能、既知の欠け、報告先
```

### キューに出す前の成果物

正式レビューのキュー項目は、仕様リポジトリの SEP プルリクエストを指します。事前レビュー（Pre-review）の段階では、作業部会や拡張リポジトリの初期提案でも構わず、SEP 番号やグループ承認はまだ不要です。

- 後援グループは作業部会またはコアメンテナ集団であり、そこから指名された個人の担当スポンサーが状態更新や `Final` 要件の確認を担います。
- ソフトフリーズまでに揃える成果物は、仕様文、必要なスキーマ、変更履歴、完了した参照実装、および適合試験（SEP-2484 が定める要件）です。
- フリーズ開始時に未マージの提案は、受理済みであっても投票中であってもフリーズ規則に従い次サイクル送りとなります。

## 利用方法

`2026-07-28` 以降の MCP 通信では、接続時の握手（`initialize`）を廃止し、1 リクエストごとに自分のプロトコル版を明示して通信します。この改訂の標準トランスポートは `stdio` と HTTP ベースの `Streamable HTTP` の 2 つであり、リクエストごとの版宣言は両者に共通です。HTTP ヘッダへの複製は `Streamable HTTP` に固有の規定であり、以下では `Streamable HTTP` を例に版宣言と検証ゲートを確認します。

- Streamable HTTP では、プロトコル版を HTTP ヘッダ `MCP-Protocol-Version` と本文 `_meta` の両方に載せます。
- サーバが未対応の版を受け取った場合はエラーコード `-32022` を返し、クライアントは共通の版を選んで再送します。
- ヘッダと本文の値が一致しない場合は、Streamable HTTP の規定によりエラーコード `-32020` で拒否されます。
- 本番ピンには公開済みの改訂だけを通し、草案チャネルを混ぜません。

### リクエストに版を載せる

[Streamable HTTP（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) では、各 POST リクエストに `MCP-Protocol-Version` ヘッダを付与し、本文 `_meta` 内の `io.modelcontextprotocol/protocolVersion` と一致させます。`Mcp-Method` ヘッダは全リクエストで必須です。`tools/call`、`resources/read`、`prompts/get` の各メソッドでは `Mcp-Name` ヘッダも必須となります。`Accept` ヘッダには `application/json` と `text/event-stream` の両方を含めます。

公式仕様の `tools/call` リクエスト例を簡潔に示すと次のとおりです。

```http
POST /mcp HTTP/1.1
Host: example.com
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: get_weather

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "get_weather",
    "arguments": {"location": "Seattle, WA"},
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "ExampleClient",
        "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

| ヘッダ | 本文の対応 | 必須になるリクエスト |
|---|---|---|
| MCP-Protocol-Version | `_meta` の `io.modelcontextprotocol/protocolVersion` | すべての POST |
| Mcp-Method | `method` | すべてのリクエスト |
| Mcp-Name | `params.name` または `params.uri` | `tools/call`、`resources/read`、`prompts/get` |

### 版が合わないときの戻り

サーバが要求されたプロトコル版を実装していない場合、HTTP ステータス `400 Bad Request` とともに、JSON-RPC の `UnsupportedProtocolVersionError`（コード `-32022`）を返します。`data.supported` にサーバの対応版一覧、`data.requested` にクライアントが要求した版が入ります。クライアントは返却された `data.supported` と自側の許可リストを突き合わせ、次の 3 パターンで分岐します。

1. **許可済みのモダン版（`2026-07-28` 以降）が共通で存在する場合**: 共通版を選び、HTTP ヘッダと本文 `_meta` を揃えて同じリクエストを再送する。
2. **レガシー版（`2025-11-25` 以前）だけが共通で、双方の運用がレガシー対応を許可している場合**: 業務 RPC を直接再送せず、`initialize` 握手を行ってから業務 RPC を送信する。
3. **共通の許可版が存在しない場合**: 再送を行わず処理を停止し、利用者へ版不一致エラーを通知する。

[Versioning and Compatibility（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) の公式例は次のとおりです。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32022,
    "message": "Unsupported protocol version",
    "data": {
      "supported": ["2026-07-28", "2025-11-25"],
      "requested": "1900-01-01"
    }
  }
}
```

サーバには `server/discover` の実装が必須です。クライアントは他のリクエストを送る前に `server/discover` を呼んで対応版を確認してもよく、呼ばずに任意の RPC を送って `-32022` を処理する方式も選べます。

### ヘッダと本文が割れたとき

本文を処理するサーバは、ヘッダと本文の値が一致しないリクエストを拒否します。HTTP ステータスは `400 Bad Request`、JSON-RPC コードは `-32020`、エラー名は `HeaderMismatch` です。必須ヘッダの欠落もこのエラーに含まれます。

公式仕様のエラー形式は次のとおりです。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32020,
    "message": "Header mismatch: Mcp-Name header value 'foo' does not match body value 'bar'"
  }
}
```

要求したメソッドが存在しない場合は HTTP `404 Not Found` と JSON-RPC コード `-32601` を返します。この JSON-RPC 本文の有無によって、レガシーの HTTP+SSE サーバがモダンなエンドポイントを持たないために返す通常の `404` と区別します。

### 本番ピンを外すゲート

次の Python コードは、前述のローカル宣言 JSON を標準入力から読み込み、`productionRevision` が公開済み一覧に含まれ、リリース確認時に承認した現行 `Current`（`approved_current`）と完全一致し、かつ草案チャネルの文字列を含まないことを検証するゲート実装例です。`approved_current` を別引数で渡すことで、旧版（例: `2025-11-25`）への設定変更も検出できます。検証環境のジョブは `verificationRevisions` を参照し、この本番ゲートとは分けて運用します。

```python
import json
import sys


def production_pin_ok(document: dict, approved_current: str) -> list[str]:
    errors = []
    pin = document["productionRevision"]
    released = set(document["releasedRevisions"])
    if pin not in released:
        errors.append(f"{pin} は releasedRevisions に無い")
    if pin != approved_current:
        errors.append(f"{pin} は承認済みの現行 Current ({approved_current}) と一致しない")
    draft = document.get("draftChannel") or ""
    if draft and draft in pin:
        errors.append("本番ピンに草案チャネルが混ざっている")
    return errors


if __name__ == "__main__":
    if len(sys.argv) != 2 or not sys.argv[1].strip():
        print("usage: pin_gate.py <approved_current>", file=sys.stderr)
        sys.exit(2)
    approved_current = sys.argv[1].strip()
    document = json.load(sys.stdin)
    found = production_pin_ok(document, approved_current)
    if found:
        print("\n".join(found))
        sys.exit(1)
```

承認版は必須引数とし、渡し忘れた場合は終了コード `2` で停止します。例えば `python3 pin_gate.py 2026-07-28 < revisions.json` のように実行した場合、`productionRevision` が `"2026-07-28"` であればエラーなしで通過し、旧版の `"2025-11-25"` に変更された場合は不一致エラーで停止します。

## 運用

定期リリース体制下での運用は、本番環境を公開済みの組み合わせに固定したまま、次の凍結仕様を検証環境で先行検証するサイクルを回す作業になります。

### 窓の置き方

互換試験の本番判定は、公開済みの `Current` に対して実施します。次の改訂に対する試験は、Tier 1 SDK のベータ公開からハードフリーズまでの期間に検証環境へ配置します。ソフトフリーズ前の草案は、検証環境であっても「凍結済み」として扱いません。

- 2026-11-30 時点の本番ピンは `2026-07-28` です。
- 次の目標 `2027-03-30` は、実際に `Current` として公開されるまで本番ピンに昇格させません。
- ベータの計画目標は、投票サイトの 2027-03-30 リリースページでは `2027-02-13` です。前述の計算例とも一致しますが、公開暦が更新された場合は常に公開暦を優先します。
- ハードフリーズ後に仕様へ取り込まれる差分は、緊急基準と記録投票を満たしたものだけです。検証環境での合格を理由に、その差分を別日付の仕様版として扱うことはしません。

次の Python コードは、ハードフリーズ中の差分を「緊急基準」「投票期間の終了と Lead Maintainer 拒否権を含む最終記録決定」「投票開始時に確定した有権者数（`eligible`）の過半数」「実装レビューと必要な試験の完了」の条件で分類するローカル判定例です。公式の投票 CLI ではありませんが、投票途中での早計なマージや検証未了のマージを防ぎ、新しい公開日を増やさず判定するルールを確認できます。

```python
def hard_freeze_admission(
    kind: str,
    votes_yes: int,
    eligible: int,
    vote_closed: bool,
    lead_vetoed: bool,
    impl_reviewed: bool,
    tests_passed: bool,
) -> str:
    allowed = {
        "critical-security",
        "release-blocking-correctness",
        "release-blocking-interop",
    }
    if kind not in allowed:
        return "next-cycle"
    if eligible <= 0 or not (0 <= votes_yes <= eligible):
        return "invalid-tally"
    if not vote_closed:
        return "voting-open"
    if lead_vetoed or votes_yes * 2 <= eligible:
        return "rejected"
    if not (impl_reviewed and tests_passed):
        return "awaiting-verification"
    return "may-merge"
```

`eligible` は投票開始時に確定した有権者一覧（Lead Maintainer を含み emeritus を除く Core Maintainer）の人数です。投票期間（原則 7 暦日。短縮する場合は主担当から全有権者へ期限と理由を通知）が終了するまでは、途中集計が過半数に達していても `voting-open`（未決）として扱います。投票終了後に Lead Maintainer の拒否権が行使された場合や `votes_yes * 2 <= eligible`（同数以下）の場合は `rejected` となり、承認されても影響する実装のレビューと回帰・適合試験が完了するまでは `awaiting-verification` に留まります。

### 非推奨が撤去可能になる日

[Feature Lifecycle and Deprecation](https://modelcontextprotocol.io/community/feature-lifecycle) では、非推奨機能の最早撤去は「猶予窓の経過日以降に `Current` として出る最初の改訂」と定義されています。新規の非推奨における最短 12 か月の窓は、非推奨を載せた改訂が `Current` として公開された日から起算します。

次の実装例は、月加算で経過日を算出し、既知の公開日一覧から最早撤去の候補を選びます。候補が無い場合は、まだ撤去可能な改訂が予定されていません。

```python
import datetime as dt


def add_months(day: dt.date, months: int) -> dt.date:
    index = day.month - 1 + months
    year = day.year + index // 12
    month = index % 12 + 1
    if month == 12:
        next_month = dt.date(year + 1, 1, 1)
    else:
        next_month = dt.date(year, month + 1, 1)
    last = (next_month - dt.timedelta(days=1)).day
    return dt.date(year, month, min(day.day, last))


def earliest_removal(deprecated_on: dt.date, window_months: int, releases: list[dt.date]):
    threshold = add_months(deprecated_on, window_months)
    later = [item for item in releases if item >= threshold]
    return threshold, (min(later) if later else None)


releases = [dt.date(2027, 3, 30), dt.date(2027, 9, 28)]
threshold, first = earliest_removal(dt.date(2026, 7, 28), 12, releases)
print(threshold.isoformat(), None if first is None else first.isoformat())
```

`2026-07-28` に非推奨となった機能を入力すると、経過日は `2027-07-28`、最初の撤去候補は `2027-09-28` になります。`2027-03-30` は経過日より前のため候補に入りません。これは非推奨台帳の「2027-07-28 以降の最初の改訂」という記載と一致します。実際に削除するかどうかは、そのリリース準備時のコアメンテナ判断で決まります。

### 90 日の短縮が仕様版を増やさないこと

早期撤去は、公開済みのセキュリティアドバイザリ、または実環境での悪用が記録されており、その場で緩和できない場合に限って認められます。短縮する場合でも、`Deprecated` になってから最早撤去まで最短 90 日の間隔（床）を空けます。承認はガバナンスの決定手続きで行い、非推奨 SEP、またはリスクが `Final` 後に判明した場合はそれを参照する短い SEP に記録します。

次の実装例は、短縮後の経過日と次の定期公開日の関係を分類するものです。ここでも新しい仕様公開日は生成しません。

```python
import datetime as dt


def removal_slot(deprecated_on: dt.date, floor_days: int, releases: list[dt.date]):
    threshold = deprecated_on + dt.timedelta(days=floor_days)
    later = [item for item in releases if item >= threshold]
    return threshold, (min(later) if later else None)
```

例えば `2027-03-30` に `Deprecated` となり床が 90 日の場合、経過日は `2027-06-28` です。次の定期公開が `2027-09-28` であれば、最早撤去の候補はその日になります。6 月に臨時で別の仕様版を増やす手続きは公式文書に記載されていません。

### 実装の修正と仕様の修正を分ける

[Security Policy](https://modelcontextprotocol.io/community/security) は、セキュリティ問題の報告先を対象リポジトリの GitHub Security Advisories（GHSA）と定めており、公開の issue や pull request での報告を避けるよう求めています。SDK の脆弱性報告では同じパターンを持つ他言語 SDK とも調整し、原因が仕様にある場合は調整担当メンテナが仕様メンテナと協議します。CVE の採番には GitHub の CNA（CVE Numbering Authority：脆弱性識別子を採番する権限機関）を使います。

- 参照サーバや SDK のセキュリティパッチは、3 月と 9 月の定期公開を待たず随時リリースできます。
- その実装パッチは、新しい `YYYY-MM-DD` の仕様改訂を意味しません。
- 仕様本文の修正が必要な場合は、まず変更内容から手続きを選びます。不具合修正・明確化・編集上の訂正・振る舞いを変えないスキーマ修正は通常の PR、機能やメッセージ形式の変更を伴うものは SEP で扱います。そのうえでフリーズ段階に応じて収録可否を判断します（ソフトフリーズ後の凍結範囲内の修正・明確化は通常レビュー、ハードフリーズ後は緊急基準と記録投票）。
- 開示が許されるまで、機微な記録は制限付きチャネルに留めます。

### 重なる 2 か月の担当

公開の 2 か月前から、現サイクルの副担当リリースマネージャが次サイクルの主担当を兼務します。現サイクルの主担当は、その公開が完了するまで現リリースに責任を持ちます。

- 現リリース側では、凍結範囲の不具合修正と SDK の準備状況を追跡します。
- 次リリース側では、ロードマップとレビューキューの優先順位を整備します。
- 現リリースの公開日に、次サイクルのレビュー窓が開きます。
- 最初の 1 サイクルに限り、主担当は前サイクルの副担当を経験していなくても就任できます。

## ベストプラクティス

### 本番ピンは Current の日付だけにする

本番のクライアント、サーバ、およびこれらを呼び出す実行環境は、同じ `Current` の `YYYY-MM-DD` を話すように揃えます。次の目標日は仕様が `Current` になるまで検証環境のピンに留め、草案スキーマを本番の許可リストへ入れません。

- ピンの検査では、HTTP ヘッダと本文 `_meta` の両方が対象日付であることを確認します。
- 許可リストの更新は、リリースノートと SDK 準備状況を確認してから実施します。
- 安定版 SDK が遅れている組み合わせは準備状況の欠けとして記録し、仕様公開日の到来だけを理由に本番へ昇格させません。

### 互換試験はベータからハードフリーズまでに置く

Tier 1 SDK のベータは、凍結仕様に対する互換試験の開始点です。ハードフリーズまでの約半月が、まだ仕様側へ修正を取り込める実用的なフィードバック期間になります。

- 試験の対象機能は、ティア方針が必須とする範囲に合わせます。
- 実験的機能と拡張は別の試験マトリクスで管理し、中核仕様の合格判定に混ぜません。
- 失敗した試験結果は、マージが許可されている期間内に SEP の著者とスポンサーへ報告します。

### 未完成の提案で日付を動かさない

自社のサーバやクライアントが依存する SEP がソフトフリーズに間に合わなかった場合でも、本番環境は現行 `Current` のまま運用を継続します。提案側は次のサイクルの通常の変更として扱い、必要に応じてレビューキューへ戻します。

- 受理済み提案の実質的な再設計でなければ、受理投票をやり直す必要はありません。
- 会議議題が満杯だったために送られた提案は、既存の readiness の日付を保持します。
- 実質的な修正のために差し戻され、内容を直して再提出した提案は、新しい readiness の日付を持ちます。

### 非推奨機能は最早撤去の前に移行する

新規実装では `Deprecated` の機能を採用せず、既存実装は最早撤去より前に移行を進めます。最早撤去は自動削除の日ではなく、削除が許可される最初の改訂を指します。

- Roots、Sampling、Logging、Dynamic Client Registration は、`2027-03-30` のリリース時点では 12 か月の猶予窓が満了していません。
- これらの機能を `2027-09-28` 以降も残すかは、そのリリース準備時の決定を待ちます。
- 非推奨を含む改訂が `Current` になった後、Tier 1 SDK は自身の次のリリースで言語標準の非推奨機構を付与する義務があります（機構が許す場合は非推奨 SEP と最早撤去日を参照）。実行時警告の追加も推奨されますが、仕様の次の公開日を待つ必要はありません。また、仕様から削除された場合でも、SDK がその API を直ちに落とす義務はありません。

### 拡張と中核の暦を同じ表にしない

レビュー窓はすべての SEP 種別に適用されますが、仕様フリーズが縛るのは準備中の中核仕様の範囲です。Process SEP は受理と実装の後に中核の公開日と独立して効力を持ち、拡張の段階遷移も独自の公開ライフサイクルで管理されます。ただし、拡張のうち Experimental / Beta は同一の中核改訂期間内でも変更できる一方、Stable 拡張のプロトコル上の振る舞いは中核改訂内で固定され、変更は次の新中核改訂の公開時に合わせて行われます。

- 中核仕様以外の拡張機能（スキル等の個別拡張を含む）は、中核仕様の `YYYY-MM-DD` とは別の列で管理します。Stable 拡張は拡張識別子と交渉した中核改訂で特定し、Experimental / Beta 拡張は同一識別子のまま破壊的変更が入り得るため、拡張が公開する `revision`（未提供の場合は試験対象の仕様コミットや実装版）も併せて記録します。
- 中核のピン更新と拡張の公開段階引き上げを、同じ変更単位にまとめません。
- 権限と手順を分離する設計では、中核改訂・拡張識別子と公開段階・実行環境の許可の 3 列で管理します。

## 注意点

定期リリースに関する日本語報道（[Publickey 記事](https://www.publickey1.jp/blog/26/mcp39.html)）と MCP の一次資料群の間、および公式ドキュメント群の内部には、運用判断に影響する細かな差異があります。追従設計の前に次の対応関係を押さえておく必要があります。

| 対象 | 二次資料や一部ページの記載 | 一次資料の実態 | 読者への影響 |
|---|---|---|---|
| 発表主体 | Publickey は Linux Foundation 傘下の Agentic AI Foundation が発表したと記載 | 原文は MCP 公式ブログ（2026-11-11 公開、著者メタデータは Den Delimarsky と David Soria Parra）。Publickey の公開日は 2026-11-30 | 追従先を財団のプレスだけにすると、SEP と Release Cycle ページを見落とす |
| SDK の範囲 | Publickey は凍結提案に基づく仕様の全機能を含む Tier 1 SDK と記載 | 公式はティア方針が要求する機能が対象であり、実験的機能と拡張は必須ではないと明記 | ベータに拡張まで含まれると期待すると、試験範囲がずれる |
| ハードフリーズの入場券 | Publickey は重要なセキュリティ修正とリリースを止めるバグだけと記載 | 公式は重大なセキュリティ脆弱性か、リリースを止める正しさまたは相互運用の欠陥とし、承認は適格コアメンテナの過半数の記録投票 | 投票要件と相互運用の欠陥を落とすと、緊急手順の把握が足りない |
| 日付の硬さ | Publickey は毎年 3 月と 9 月の最終火曜日に行われると記載 | 公式は `generally`（原則）と記載し、正確な日はサイクルごとに公開。次の目標は 2027-03-30、2027 年 9 月の最終火曜は 2027-09-28（ブログ図の代替テキストにも記載） | 最終火曜の計算だけを締切にすると、公開暦の日時とずれる |
| SEP-3398 の状態 | 公式ブログは以後のリリース案内の事実上の正本と記載 | SEP ページの状態は `Accepted`（受理日 2026-10-14）で `Final` ではない。Release Cycle ページは Process SEP が受理と実装のあと仕様公開と独立して効くと記載 | `Accepted` を仕様本文の `Final` と混同すると、完了条件を誤る |
| 窓の外の仕様版 | 半年ごとの窓の外でセキュリティ修正を別仕様版として出せるかという疑問が生じやすい | 公式文書ではハードフリーズ中の緊急修正を当該リリースへ入れる。半年の途中に別の `YYYY-MM-DD` を公開する手続きは記載がない。実装の GHSA は随時出せる | 実装パッチと仕様改訂を同じ「窓の外リリース」と呼ぶと、本番ピンの更新条件が壊れる |
| 非推奨の猶予 | 12 か月後に自動削除されると誤解されやすい | 新規は Current 化から最短 12 か月。早期撤去は最短 90 日で別の承認と記録が必要。撤去可能になるのは窓経過後の最初の Current であり、実施はさらに後でもよい。機能は `Deprecated` のまま残り得る | 12 か月後に自動削除される前提で組むと計画がずれる |
| HTTP+SSE の時計 | 同じ非推奨台帳の他行は「2027-07-28 以降の最初の改訂」と記載 | HTTP+SSE の行は「SEP-2596 が Final になってから 3 か月」と記載（政策導入前の非推奨を SEP-2596 が再分類）。SEP-2596 の元 PR マージは 2026-05-18 UTC、Status の Final 化は 2026-06-03 UTC のため猶予は 2026-09-03 に満了しているが、実際の撤去はリリース準備時の判断であり 2026-11-30 時点でも Removed は空 | 12 か月ルールを全行へ一律適用すると時計がずれ、猶予満了即削除と読むと実態とずれる |
| 正確なマイルストーン日 | ロードマップの検索結果には `modelcontextprotocol.io/development/releases/2027-03-30` が現れることがある | `https://modelcontextprotocol.io/development/releases/2027-03-30` は 2026-11-30 時点で 404。同日の `https://voting.modelcontextprotocol.io/p/releases/2027-03-30` が計画開始 2026-07-30、レビュー開始 2026-09-30、ソフトフリーズ 2027-01-15、SDK ベータ 2027-02-13、ハードフリーズ 2027-02-28、公開 2027-03-30 を掲載（次サイクル計画の 2027-01-30 は未掲載） | 404 の URL を締切表の参照先にしない。日付は投票サイトのリリースページを読む |
| 8 か月と 6 か月 | Publickey は 8 か月前の計画開始を記載 | 公式と一致するが、加えて終盤 2 か月は次サイクルの計画と重なる。最初のサイクルは 2026 年 8 月の計画を使い、汎用の 8 か月前とは異なる | 重なりを落とすと、3 月の安定化中に 9 月の計画が始まる人員配置を見落とす |
| Versioning ページの版 | 検索スニペットに現行 Current を `2025-11-25` と表示する古い結果が残ることがある | 2026-11-30 時点の `https://modelcontextprotocol.io/docs/learn/versioning` は Current を `2026-07-28` と記載。日付付きページもモダンな改訂を `2026-07-28` 以降とする | 検索スニペットの古い Current を本番ピンにしない |
| 版識別子と公開日 | 公式ブログは次リリースで版 `2027-03-30` を見込み、Release Cycle ページは公開日の `YYYY-MM-DD` を使うと記載 | Versioning ページは版識別子を後方非互換の変更があった日付とし、後方互換の変更だけでは増やさないと記載 | 次の定期リリースでは版 `2027-03-30` を見込む一方、現行改訂内の後方互換修正では別の日付が作られない |
| ソフトフリーズの完了条件 | Publickey はアップデートの提案すべてがマージされ、以後は修正や明確化を受け付けると記載 | 公式は入れる SEP が `Final` かつマージ済みであることを要求。受理だけでは足りない | 受理済みで未マージの提案を凍結範囲に数えない |
| Publickey に記載がない運用 | Publickey には未完成提案で日付を動かさないことと、公開 2 か月前の次サイクル計画開始の記載がない | 公式は未完成でも日付を動かさず、終盤 2 か月は次サイクルの計画と重なると規定 | 報道記事だけを読むと、延期しない原則と 3 月安定化中の 9 月計画開始を見落とす |

### ドキュメントと実装の乖離

SEP-3398 が挙げる参照実装は、貢献者向け文書、最初の暦、レビューキュー、SDK 準備状況、リリース担当の任命、およびチェックリストです。Release Cycle ページは公開されていますが、SEP-3398 ページ自体の状態は 2026-11-30 時点で `Accepted` のままです。プロセス文書の公開と SEP 状態の `Final` 遷移は同時ではありません。

また、非推奨台帳（Deprecated Features ページ）は派生ビューであり、規範となる正本は各機能ページの非推奨注記と変更履歴であると明記されています。台帳と個別注記が食い違った場合は、注記と変更履歴を優先して確認します。

### 資料間の食い違い

Publickey 記事は公式ブログのマイルストーンを要約しており、6 か月前のレビュー、2.5 か月前のソフトフリーズ、1.5 か月前の SDK、1 か月前のハードフリーズ、`2027-03-30` という数字は公式と一致します。一方で、発表主体、Tier 1 の機能範囲、ハードフリーズの入場条件、日付の硬さ、ソフトフリーズの完了条件、および未完成提案の扱いと重なり期間には上表の差があります。

担当者情報にも記載差があります。公式ブログ本文は「David と私」と書き、HTML の著者メタデータは Den Delimarsky と David Soria Parra の 2 名です。説明文では Luca Chang が次サイクルのリリースマネージャとして加わると書かれていますが、記事の著者メタデータには含まれていません。2026-11-30 時点の投票サイトの `2027-03-30` リリースページでは、主担当が David Soria Parra と Den Delimarsky の 2 名、副担当が無しと表示されており、Luca Chang の名前はどちらの欄にもありません。空いている副担当が Luca Chang であるとは、投票ページには明記されていません。

最初のサイクルの計画時期についても、SEP-3398 は「2026 年 8 月に完了した計画を使う」と記載する一方、投票ページは同じサイクルの計画開始を `2026-07-30`（到達済み）と表示しています。開始日と完了月という異なる時点の記述であるため、両方を区別して読みます。

### 2026-11-30 時点の未確認事項

- SEP レビューキュー（`https://voting.modelcontextprotocol.io/p/seps`）は公式文書に URL が示されていますが、個別のキュー項目本文までは 2026-11-30 時点で未確認です。
- 投票サイトの `2027-03-30` リリースページには暦日が掲載されていますが、締切の正確な時刻（UTC）は記載されていません。

## トラブルシューティング

リリース暦に合わせて MCP クライアントとサーバを運用する際に遭遇しやすい症状と対処を整理します。

| 症状 | 原因 | 対処 |
|---|---|---|
| HTTP 400 とコード `-32022` | サーバが要求した `YYYY-MM-DD` を実装していない | ①許可済みのモダン版が共通ならヘッダと `_meta` を揃えて再送、②レガシー版だけが共通で双方の運用が許可するなら `initialize` 握手後に業務 RPC を送信、③共通の許可版がなければ停止してエラー通知する |
| HTTP 400 とコード `-32020` | `MCP-Protocol-Version`、`Mcp-Method`、`Mcp-Name` が欠けるか、本文と一致しない | `MCP-Protocol-Version` は `_meta`、`Mcp-Method` は `method`、`Mcp-Name` は `tools/call` と `prompts/get` なら `params.name`、`resources/read` なら `params.uri` と照合し、プレーンな ASCII で表せない値は仕様規定どおり符号化する。パラメータ用ヘッダ（`Mcp-Param-*`）の不一致なら、`tools/list` の応答に含まれるヘッダ定義（`x-mcp-header`）の変化を見て再送する |
| HTTP 404 とコード `-32601` | モダンなサーバが、そのメソッドを実装していない | レガシーの HTTP+SSE の 404 と本文で区別する。メソッド名をその改訂の仕様に合わせる |
| HTTP 400 だが本文がモダンなエラーではない | 両世代対応クライアントが 400 の本文から相手の世代を判定する際、相手が握手時代のサーバである可能性 | 空の本文や未知の本文なら `initialize` へ戻す。応答本文で `-32022` を認識できた場合は上段の `-32022` 手順に従う |
| モダンなサーバへの `initialize` が失敗する | `2026-07-28` 以降に握手が無い。レガシー専用クライアントには前方互換の手続きが無い | クライアントを、リクエストごとの `_meta` を話せる版にする。サーバが両時代対応なら、`initialize` はレガシーとして扱われる |
| ベータ SDK が公開日に間に合わない | 仕様の日付は SDK の遅れで動かない | 準備状況の欠けを読み、その SDK の組み合わせを本番ピンから外す。仕様日だけを見て昇格しない |
| 次の目標日を本番が話し始める | `2027-03-30` は目標であり、2026-11-30 時点の Current ではない | 本番ピンを `2026-07-28` に戻す。目標日は検証環境に置く |
| 非推奨機能が次の 3 月リリースで消えると想定して移行を急ぐ | Roots などの 12 か月は `2027-07-28` に満了する。`2027-03-30` はその前である | 最早撤去の行を見て、`2027-09-28` 以降の判断を待つ。自動削除とは扱わない |
| セキュリティパッチを仕様版の更新と同時にしか入れない | 実装の GHSA は定期公開を待たない | SDK と参照サーバは随時更新する。仕様本文の変更だけを次の凍結規則に載せる |
| 旧仕様の GET リクエストやセッションヘッダ（`Mcp-Session-Id`）が `2026-07-28` のサーバで効かない | `2026-07-28` 改訂は旧来の GET ストリームとプロトコルレベルのセッション管理を外した | `2026-07-28` だけのサーバでは POST 以外の GET・DELETE に 405 を期待する。セッションヘッダは無視される。両時代対応の相手とは、話す版を先に決める |

### 版不一致を再送で解消する

- `data.supported` に本番ピンが含まれる場合は、その日付で HTTP ヘッダと `_meta` を揃えて再送します。
- `data.supported` に検証用の日付しか含まれない場合は、そのサーバを本番の経路から外します。
- 再送のたびに別の日付へ機械的に降格しないようにします。許可リストの先頭だけを無条件に選ぶと、意図した `Current` から外れます。

### フリーズ中の修正が拒否される

- ソフトフリーズ後の新機能は、同じリリースの範囲を広げようとせず、次サイクルの提案として残します。
- ハードフリーズ後の修正は、緊急基準を満たす根拠をプルリクエストに記載してから記録投票へ出します。
- 緊急基準に合わない修正は、次サイクルで通常の変更として扱います。実質的な修正を伴う再提出になった場合だけ、readiness の日付を更新します。

### 非推奨の警告と削除を分ける

- Tier 1 SDK が出す非推奨警告は、機能がまだ仕様に残っている間の移行案内です。
- 警告が出始めた日付を、最早撤去の日付として記録しないようにします。
- 改訂別の変更履歴は直前版からの差分のみを載せるため、ある改訂の変更履歴に削除記載が無いだけでは現行残存の証明になりません。機能の存否は、利用対象の改訂の機能本文と非推奨台帳で状態を確認し、撤去を記録した改訂の変更履歴で裏づけます。

## まとめ

MCP の仕様リリースは、原則として 3 月と 9 月の最終火曜日に公開する 6 か月間隔と、終盤 2 か月が重なる 8 か月サイクルの組み合わせへ整理されました。未完成の提案や SDK の遅れで公開日を動かさず、ソフトフリーズ（Final かつマージ済み）とハードフリーズ（緊急基準＋適格コアメンテナ過半数の記録投票）で範囲を固定する設計です。

実装・運用側では、本番ピンを現行の `Current`（2026-11-30 時点は `2026-07-28`）に固定し、次の目標改訂（`2027-03-30`）は Tier 1 SDK ベータからハードフリーズまでの検証窓で先行確認するのが現実的です。また、実装のセキュリティ修正（GHSA）や拡張のライフサイクル、非推奨機能の最早撤去（最短 12 か月・緊急短縮時でも最短 90 日）を中核仕様の定期公開日と切り分けて管理することで、不要な駆け込み移行や更新漏れを防げます。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

### 一次資料

- [A More Predictable Release Cycle for MCP](https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/)
- [SEP-3398: Release Cycle Updates](https://modelcontextprotocol.io/seps/3398-release-cycle-updates)
- [Release Cycle](https://modelcontextprotocol.io/community/release-cycle)
- [Feature Lifecycle and Deprecation](https://modelcontextprotocol.io/community/feature-lifecycle)
- [Deprecated Features（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/deprecated)
- [Versioning](https://modelcontextprotocol.io/docs/learn/versioning)
- [Versioning and Compatibility（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning)
- [Streamable HTTP（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)
- [Transports（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)
- [Extensions Overview](https://modelcontextprotocol.io/extensions/overview)
- [SEP-3392: Extension Lifecycle](https://modelcontextprotocol.io/seps/3392-extension-lifecycle)
- [SEP-2596](https://modelcontextprotocol.io/seps/2596)
- [SEP Guidelines](https://modelcontextprotocol.io/community/sep-guidelines)
- [Security Policy](https://modelcontextprotocol.io/community/security)

### 関連資料と公開暦

- [Publickey: MCP仕様、今後のアップデートは3月と9月の半年ごとに](https://www.publickey1.jp/blog/26/mcp39.html)
- [SDK Tiers](https://modelcontextprotocol.io/community/sdk-tiers)
- [Roadmap](https://modelcontextprotocol.io/development/roadmap)
- [Specification Enhancement Proposals](https://modelcontextprotocol.io/seps)
- [Releases（公開暦）](https://voting.modelcontextprotocol.io/p/releases)
- [Release 2027-03-30（公開暦）](https://voting.modelcontextprotocol.io/p/releases/2027-03-30)
- [SEP review queue](https://voting.modelcontextprotocol.io/p/seps)
