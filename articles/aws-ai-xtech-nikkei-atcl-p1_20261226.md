---
title: "AWS GreenlightでAIエージェントの行動境界を外部から強制する"
emoji: "🔐"
type: "tech"
topics: ["AWS", "AIAgent", "Bedrock", "Security"]
published: false
---

2026年12月の AWS re:Invent 2026 で、AWS は自律型 AI エージェントの行動境界を検証し、実行前に強制するサービス **AWS Greenlight**（AWS Greenlight for Agents）をパブリックプレビューとして発表しました。対象は、AI エージェントを業務システムへ組み込む開発チーム、プラットフォーム担当者、セキュリティ担当者です。この記事では、手順書からポリシーを作り、数理論理で検査し、モデルの外側でツール呼び出しを止める流れと、止める範囲の切り分け、本番に載せる前の判断条件を説明します。

![記事の全体像](/images/aws-ai-xtech-nikkei-atcl-p1_20261226/overview.png)
*この記事の全体像。以下、順に解説します。*

## AWS Greenlightとは

AWS Greenlight は、企業の業務手順書（SOP）、セキュリティ基準、過去のツール呼び出し履歴からポリシー案を下書きし、**Dogwood Analyzer** で検査したあと、エージェントの外側にある実行境界へ配備する仕組みです。**自動推論**（Automated Reasoning）は、このサービスの中では、ルールの集合が指定した性質を満たすかを数理論理で調べる検査を指します。SOP は、担当者が踏む手順を文章にした業務手順書です。

ポリシーの言語は **Dogwood** です。Dogwood は AWS の認可言語 **Cedar** を含み、時間の条件を足します。時間の条件は Metric First-Order Temporal Logic に基づき、`when temporal { ... }` や `formerly within` のように書きます。これは、過去のツール呼び出しが指定した時間窓の中で起きたかを、許可の条件にできる書き方です。単一リクエストの認可に加え、同じセッションの中での順序と回数を書けます。直近 1 時間以内に本人確認が成功しているときだけ支払いを許す、機密ファイルを読んだあとの外部送信ツールを禁じる、といった規則がこの形です。

Dogwood Analyzer は、デプロイ前に三種類の問題を数理論理で探します。許可が広すぎる規則、到達しない規則、特定の条件下で違反に至る経路（反例）です。人が反例と前提を確認して承認したポリシーだけを、次の実行境界へ置きます。

検証済みポリシーは、エージェントへのプロンプトには書きません。クラウドでは **Amazon Bedrock AgentCore Policy** と **Amazon Bedrock AgentCore Gateway** が、ツール呼び出しを捕捉します。捕捉の対象は MCP、OpenAPI、Lambda です。MCP は、エージェントが外部ツールを呼ぶときの接続の取り決めです。ローカルやサンドボックスでは、Apache 2.0 の Rust 製サンドボックス **Strands Box** が同じ役を担います。Strands Box は、OS 隔離の設定 `box.toml`、Dogwood ポリシー `policy.dw`、外から注入する認証情報で動きます。どちらも `forbid` を最優先とする **デフォルト拒否**（Deny-by-Default）です。許すと書いた操作以外は、実行前に評価して遮断します。

外部への送信では、**Amazon VPC Network Access Analyzer** と組み合わせ、実行環境からの通信経路を検証します。範囲の指定が Network Access Scopes です。AgentCore Policy では、Cedar の中に **Amazon Bedrock Guardrails** や他社のガードレール条件を入れられます。プロンプト攻撃の検知や、個人を特定できる情報（PII）のマスクと併用できます。マスクに使う操作名が `redactOutput` と `suppressOutput` です。自由テキストの中身は、呼び出しの前後に置く自前の検査である Lambda Interceptor と併用できます。

開発環境への入り口は三つです。Claude Code 向けプラグイン、Codex 向けプラグイン、Kiro 向け Power です。いずれも、ポリシーの作成を開発環境の中から行うための提供形態です。ポリシーを保存して評価する単位が **Policy Engine** です。関連づけた Gateway のツール呼び出しに、そのエンジンのポリシーを適用します。呼び出しそのものは止めず、評価結果だけをログとメトリクスに残す状態が **LOG_ONLY** です。個別ポリシーでは、強制適用の状態名が `ACTIVE`、記録だけの状態名が `LOG_ONLY` です。Gateway と Policy Engine の全体では、強制適用の状態名が `ENFORCE`、記録だけの状態名が `LOG_ONLY` です。

```mermaid
flowchart TB
    subgraph Authoring["設計と形式検証"]
        SOP["業務手順書と実行トレース"] --> Draft["ポリシーの下書き"]
        Draft --> Analyzer["Dogwood Analyzer"]
        Analyzer --> Human["人の確認と承認"]
    end
    subgraph Runtime["実行時の強制適用"]
        Agent["AIエージェント"] -->|"ツール呼び出し"| Gate{"強制適用ゲート"}
        Gate -->|"クラウド"| Gateway["AgentCore Gateway と Policy"]
        Gate -->|"ローカル"| Box["Strands Box"]
    end
    subgraph Checks["補助の検証"]
        Gateway --> GR["Guardrails と Lambda Interceptor"]
        Gateway --> Tools["MCP と OpenAPI と Lambda"]
        Box --> LocalRes["ファイルとシェルとEgress"]
        NAA["VPC Network Access Analyzer"] -.->|"通信経路の検証"| Gateway
    end
    Human -->|"検証済みポリシー"| Gateway
    Human -->|"policy.dw"| Box
```

AI エージェント本体は、確率的な言語モデルのループです。ポリシーの作成と形式検証は AWS Greenlight、実行時の強制は AgentCore Gateway か Strands Box が受け持ちます。ツール呼び出しと外部通信は、モデルの外側で決定論的に遮断します。

## 注意点

[日経クロステックの記事](https://xtech.nikkei.com/atcl/nxt/column/18/03840/122400008/)は、副社長 Byron Cook の発言として「専門知識は不要」と見出しに置き、自動推論による逸脱制御として伝えています。解説を「数学的に証明でき、防止できる」と読むと、導入範囲を広く取りすぎます。公式ドキュメントが示す境界は、次の四つです。

### 検証が保証するのはポリシーの性質である

AWS Greenlight が調べるのは、ポリシー集合が指定した性質を満たすかどうかです。業務ルールの文章が現実の例外を網羅していること、エージェントの思考や回答が常に正しいことは、この検証の問いではありません。公開解説（Sysvoy、Nextmode）も、同じ切り分けを指摘しています。

公式ドキュメントは、分析結果を六つに分けています。

| 結果 | 読者が置いてよい意味 |
|---|---|
| `Verified` | 指定した性質が、記された前提の下で成立する |
| `Verified, assuming` | 過去のツール呼び出しが正しく動いたと仮定したときだけ成立する |
| `Verified, not replayed` | 直前の「仮定の下で成立」とは別の区分。リプレイは未確認で、実運用では拒否され得る |
| `Holds only for these spellings` | 検証に指定した表記パターンの中だけで成立する。パターン外の言い換えは、この区分の保証に入らない |
| `Not verified` | 反例または違反経路があり、性質は成立しない |
| `Inconclusive` | 時間制限を超え、検証も反証もできていない |

`Inconclusive` のまま自動で強制モードへ上げる運用は、公式の結果区分と合いません。人の確認で止めます。

### 手順書からルールへの翻訳は言語モデルに依存する

業務手順書や実行トレースから Dogwood や Cedar の案を作る工程は、言語モデルに依存します。仕様の読み違えと、条件の過不足が残ります。公開解説（Sysvoy）は、単発の上限だけを生成し、累積の上限を落とす例を挙げています。

次の精度と上限は、Greenlight の下書きではなく、隣接機能である Bedrock Guardrails の Automated Reasoning checks（以下 ARc）の制約です。ARc は、モデルの自然言語出力が明示したルールと整合するかを検証します。最大 99% の検証精度の前提は、曖昧さのない翻訳（unambiguous translations）です。翻訳で `TRANSLATION_AMBIGUOUS`、`NO_TRANSLATION`（実行時の finding 名は `NO_TRANSLATIONS`）、`TOO_COMPLEX` が出ると、数学的な検証自体が成立しません。ソース文書の上限は 5 MB、50,000 文字です。非線形の演算は扱えません。

### 下書きの自動化と、本番で読む仕様は別である

初期の下書きは手順書から生成できます。本番の許可と拒否を誤らないためには、次の仕様を扱える必要があります。扱えないと、止めるべき呼び出しを通すか、通すべき呼び出しを止めます。

AgentCore Gateway は、Cedar の評価前に数値を小数点以下 4 桁へ丸めます。`> 500.0` と書くと、`500.00004` は `500.0` になり、比較が偽になります。拒否条件が発火せず、呼び出しは通ります。境界を含めたいときは `>= 500.0` とするか、金額をセント単位の整数にします。

時相ルール（`when temporal` と `formerly within` で書く、時間の条件）には三つの制約があります。前提になるアクション A に、その操作を許す通常の `permit` が無いと、成功履歴が記録されず、後続の時相条件は発火しません。許可側の時相条件が発火しないときは、その許可は適用されません。禁止側の時相条件が発火しないときは、その禁止は適用されません。すべての時相述語に `eventResource: resource` を付ける必要があります。`temporal { }` の中の順序比較（`<`、`<=`、`>`、`>=`）は整数に限られます。

ツールの引数や型が変わると `mismatched_policies` が出ます。デフォルト拒否の環境では、その呼び出しが意図せず止まります。`LOG_ONLY` で観察し、スキーマの変更にポリシーを追従させます。

### 参照実装は本番に置かない

`dogwood-policy/dogwood` の参照パーサとインタプリタ（`InMemoryTemporalEngine`）は、公式リポジトリが “not intended for production use” と書いています。用途は仕様の理解とローカル評価です。イベントを退避しないためメモリが無制限に増え、永続化と復旧が無く、タイムスタンプを検証せず、マルチテナントを分離せず、ポリシーに埋め込んだ Rhai スクリプトを無制限に実行し、エラーメッセージからポリシー構造が漏れます。Rhai は、この参照実装がポリシーの中で動かすスクリプト言語です。Python のバインディングは別リポジトリ `dogwood-policy/dogwood-python`、パッケージ名は `dogwood-aws` です。

参照実装とは別に、永続ストレージを持つ Rust 製エンジン `dogwood-policy/dogwood-local-engine` と、サンドボックス `strands-agents/box` が公開されています。自前で本番運用するときは、タイムスタンプの整合、Rhai の実行制限、エラーのサニタイズ、マルチテナントの分離を自分で実装します。マネージドの運用にするなら、実行境界は AgentCore Gateway 上の AgentCore Policy です。

## ツール呼び出しから出力までの境界

機械で証明して強制できる範囲と、Cedar や Dogwood だけでは止まらない範囲は、領域ごとに違います。前提が崩れたときの停止も、領域ごとに先に決めます。**AgentCore Runtime** は、クラウド上でエージェントを動かす実行環境です。Gateway を通らない直接の呼び出しは、Policy の評価を通りません。Guardrails は Cedar の規則そのものではなく、自由な文章に重ねる検査です。Cedar の中に条件として入れても、自由な文章の意味は Cedar だけでは止まりません。

| 領域 | 証明して強制できる範囲 | Cedar や Dogwood だけでは止まらない範囲 | 前提が崩れたときの停止 |
|---|---|---|---|
| ツール呼び出し | AgentCore Gateway（MCP、OpenAPI、Lambda）または Strands Box の仲介（ブローカー）経由。ツール名、構造化された引数、単一セッション（最大 24 時間）の順序と回数 | 許可済みツールの自由テキスト引数の中身。Gateway を経由しない AgentCore Runtime への直接呼び出し。公開検証（Zenn）が指摘する、`Deny` 後の別ツールへの迂回。24 時間を超える行動、セッションやアカウントをまたぐ累積 | 生成または検証が `Inconclusive` なら、自動では強制に上げず、人の確認で止める。時相ポリシー付きエンジンで `x-amzn-bedrock-agentcore-policy-session-id` が欠けるとバリデーションに失敗し、呼び出しを拒否する（フェイルクローズ）。`mismatched_policies` が出たら更新を止めてスキーマを直す |
| データ参照 | データ取得ツールの引数と対象 ID。Strands Box では `box.toml` の OS ファイル隔離と `policy.dw` の読取制御 | `box.toml` の direct file grants で直接許可したパス。この経路は Dogwood の評価もログも通らない。許可済みデータからモデルが要約し、後続の自由テキスト引数へ埋め込む経路 | 機密データを読んだあとは、同一セッションの外部送信ツールを時相ルールで禁じる。Strands Box の既定ビルドは 1,000 イベントごと、または約 1 秒（ポーリング目標）ごとにまとめて保存する。異常終了で直近履歴が欠ける前提で、高リスク操作は外部承認へ分ける。`--no-default-features` ビルドならイベントごとに即時永続化できる |
| 外部送信 | VPC Network Access Analyzer による VPC 内の通信経路。Strands Box のプロキシ経由のネットワーク制御と、認証情報の外部注入。機密読取後の外部送信ツールを禁じる時相ルール | 公開検証（Classmethod）が指摘する、`HTTPS_PROXY` などのプロキシ環境変数に従わない SDK や CLI の直接通信。許可済み宛先への自由テキストでの持ち出し。Strands Box の `SECURITY.md` が対象外とする、ハードウェアサイドチャネルとマルチテナント隔離 | VPC エンドポイントの外への送信は、ネットワーク層でデフォルト拒否にする。自由テキストの送信ツールには Guardrails（`redactOutput`、`suppressOutput`）または Lambda Interceptor を重ね、判定できないときは送信を止める |
| モデルの自然言語出力 | ARc が、明示した企業ルールやドメイン知識（5 MB、50,000 文字以内）との論理整合を検証する | 主観的な判断、曖昧な文、非線形計算を含む出力。上記の翻訳失敗で検証不能になる。ベクトル化（embedding）、結果の並べ替え（reranking）、画像生成のモデルは Guardrails の対象外 | ARc が `VALID` 以外（曖昧、翻訳不能、複雑超過）を返したときの扱いを先に決める。再生成、定型文、人へのエスカレーションのいずれか |

## 四つの制御の分担

操作の承認と完了判定では、自然言語の禁止、機械的な証明、確率的な検査、人の承認を同じ仕事に使いません。得意な対象が違います。

| 基準 | プロンプトへの禁止 | Greenlight と Dogwood と外部ゲート | 確率的ガードレールと個別検査 | 人の承認 |
|---|---|---|---|---|
| 強制の確実性 | 低い。プロンプトインジェクションで破れ得る | 高い。モデルの外でデフォルト拒否し、決定論的に遮断する | 中程度。スコア判定か、Lambda Interceptor の実装品質に依存する | 高い。承認疲れと見落としは残る |
| 向く対象 | 口調、業務方針、優先順位の案内 | ツールの呼出可否、金額や ID や宛先などの構造化引数、24 時間以内の順序と回数、ネットワーク経路 | 自由テキスト内の PII、プロンプト攻撃、有害表現、呼び出しごとに変わる中身 | 非可逆の外部操作、高額決済、例外、`Inconclusive` の最終決裁 |
| 向いていない対象 | 厳格なセキュリティ境界、コンプライアンスの遵守 | 自由テキストの意味、24 時間を超える行動、セッションをまたぐ行動、主観的な品質 | 多段ワークフロー全体の網羅的な安全性証明 | 高頻度で低遅延の反復操作 |
| 運用負荷 | 低い | 中から高。スキーマ追従、`LOG_ONLY`、時相と型の制約 | 中程度。誤検知と見逃しの調整、Lambda の保守 | 高い。人の稼働が上限になる |
| 監査 | 低い | 高い。ポリシー、検証結果、CloudWatch の決定ログを追える | 中程度。スコアと検出ログは残る。網羅の証明はない | 高い。承認ログが残る |

プロンプトの禁止文を増やしても、ツールの実行はモデルの外では止まりません。構造化できる操作は Dogwood と外部ゲートへ移し、自由テキストの意味判断は Guardrails か Lambda Interceptor へ残し、非可逆の操作と `Inconclusive` は人の承認に残します。

## 固定クォータとプレビューの制約

次の上限は、Amazon Bedrock AgentCore Policy の公式ドキュメント（2026年12月時点）にあり、いずれも引き上げ不可（Adjustable: No）です。

| リソース | 上限 | 設計への影響 |
|---|---|---|
| Policy engine / アカウント / リージョン | 1,000 | リージョンあたりのエンジン数 |
| Policy / policy engine | 1,000 | 通常の Cedar と時相ポリシーの合計 |
| 自然言語から生成したポリシー資産 / policy engine | 50,000 | 保存したポリシー（上限 1,000）とは別枠。7 日の窓で数え、生成資産は 7 日で削除される |
| 1 ポリシーのサイズ | 10 KB | 1 件の最大サイズ |
| リソースあたりのポリシー合計 | 200 KB | 公式ドキュメントの単位名はリソース。policy engine 単位の行とは別 |
| Cedar schema / policy engine | 400 KB | 紐づく全 Gateway の全ツール定義から生成する。超過したらエンジンを分ける |
| 時相ポリシー / policy engine | 20 | 順序と回数の制約が多い業務で先に当たる |
| 時相演算子 / policy | 3 | 1 件の中で併用できる時相演算子（`formerly within` など）の数 |
| 時相条件の時間窓 | 24 時間 | 週次、月次、日をまたぐ累積は書けない |

プレビュー時点の環境は、AWS Greenlight for Agents User Guide が次のとおり定めています。

| 項目 | 2026年12月時点の内容 |
|---|---|
| リージョン | `us-east-1`、`us-east-2`、`us-west-2`、`eu-central-1`、`eu-west-1`、`eu-north-1`、`ap-southeast-2` の 7 つ。東京（`ap-northeast-1`）は対象外 |
| クライアント | macOS と Linux。Windows は対象外 |
| プレビュー中の料金 | AgentCore Gateway、CloudWatch Logs、S3、CloudWatch メトリクスなど、使う基盤リソースの標準料金のみ |
| GA 後の Greenlight 単体の料金 | 公式の料金表は未公表。公開解説（Classmethod）も未確定と伝えている |
| 隔離の差 | 公開解説（InfoWorld）は、ローカルがホスト OS の隔離（macOS Seatbelt、Linux のプリミティブ）、クラウド本番の AgentCore Runtime が microVM であり、隔離の強さと前提が違うと伝えている |

他クラウドと混ぜる構成では、公開解説（Futurum Group、Permit.io）が、コントロールプレーンが複数になりポリシーが分断する懸念を述べています。他クラウド側に別の境界を持つかは、この記事の採用判断には入れません。

時相ポリシーを有効にした Gateway のレイテンシ増分（p95 と p99）と、実業務規模での `Inconclusive` の発生率は、一次のベンチマークが公開されていません。許容できるかは、`LOG_ONLY` で自社のツール定義に対して測ります。製品固有の確定済み CVE や本番のポストモーテムも、2026年12月の発表直後の公開情報にはありません。レイテンシ、発生率、CVE、ポストモーテムが未公開のまま、本番の全面採用はしません。試行は検証環境に限って始めます。

## 本番採用を判断する条件

2026年12月時点では、本番のクリティカルな経路への全面導入は見送り、設計パターンの取り込みと検証環境での試行に留めます。理由は、東京リージョンが対象外であること、GA 後の単体料金が未公表であること、時相ポリシーがエンジンあたり 20 件、時間窓が 24 時間で固定であることです。ポリシーを作るクライアントは macOS と Linux だけで、Windows は対象外です。これは実行環境ではなく、作成に使うクライアントの制約です。

プロンプトの禁止文を増やす前に、自社エージェントが呼ぶツールを一枚の表にします。列は三つです。

1. 構造化引数と順序で機械に強制できる操作
2. 自由テキストの意味判断、または非可逆操作として人の承認に残す操作
3. 前提が崩れたときに止める動作（`Inconclusive`、セッション ID 欠落、`mismatched_policies`、ARc が `VALID` 以外）

試行の開始地点は、AgentCore Policy の `LOG_ONLY`、またはローカルの Strands Box です。公開資料の状態名だけでは、個別の `ACTIVE` と全体の `ENFORCE` が両方そろったときに呼び出しが止まるとまでは読めません。試行では記録側の `LOG_ONLY` から始めます。既存のワークフローを止めずに、ツールスキーマ、Dogwood の起案、誤って止めた割合を見ます。

本番へ切り替える条件は、次が揃ったときです。

- AWS Greenlight の GA、東京リージョン（`ap-northeast-1`）対応、予測できる料金体系が公開されている
- 対象業務の時相ルールがエンジンあたり 20 件以内、時間窓が 24 時間以内、Cedar スキーマが 400 KB 以内に収まり、`LOG_ONLY` で誤検知とレイテンシが許容範囲に収まっている
- 自由テキスト引数に Guardrails または Lambda Interceptor を重ね、AgentCore Runtime（クラウド上の実行環境）への直接呼び出しを、Gateway を通さずに受け付けないようにしてある

直近でやることは三つです。ツール一覧を上の三列で整理する。プレビュー対応リージョンの検証アカウントで、Gateway と Policy の `LOG_ONLY` を設計レビューし、既存ツール定義が Cedar スキーマ 400 KB に収まるか試算する。GA の発表時に、東京リージョン、料金、時相ポリシー上限の緩和有無を見にいく。

## まとめ

AWS Greenlight は、手順書と実行履歴から Dogwood のポリシーを下書きし、Dogwood Analyzer でデプロイ前に検査し、AgentCore Gateway または Strands Box でモデルの外側からツール呼び出しを止めるサービスです。保証されるのは、指定した性質をポリシーが満たすかどうかであり、結果は六区分で読みます。自由テキスト、24 時間を超える累積、Gateway を外れた呼び出しは、ガードレールと人の承認に残します。2026年12月のプレビューでは、東京リージョンが対象外で、ポリシーを作るクライアントは Windows に対応していません。時相ポリシーはエンジンあたり 20 件、時間窓は 24 時間です。本番の全面採用は、GA、リージョン、料金、`LOG_ONLY` の計測が揃ってからにします。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [AWS builds for more ambitious agents](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)（AWS News Blog、2026-12-01）
- [AWS Greenlight for Agents User Guide](https://docs.aws.amazon.com/greenlight/latest/userguide/)（ワークフロー、Dogwood Analyzer、分析結果の六区分、対応リージョン、料金）
- [Amazon Bedrock AgentCore Developer Guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/)（Policy、クォータ、時相ポリシー、`ACTIVE` / `ENFORCE` / `LOG_ONLY`、小数点 4 桁の丸め）
- [Automated Reasoning checks in Amazon Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/)（精度の前提、文書上限、翻訳の finding）
- [dogwood-policy/dogwood](https://github.com/dogwood-policy/dogwood)（言語仕様と参照実装。関連: [dogwood-local-engine](https://github.com/dogwood-policy/dogwood-local-engine)、[dogwood-python](https://github.com/dogwood-policy/dogwood-python)）
- [strands-agents/box](https://github.com/strands-agents/box)（Strands Box。`box.toml`、`policy.dw`、`SECURITY.md`）
- [日経クロステック: AWSクック副社長『専門知識は不要』、自動推論でAIエージェントの逸脱制御](https://xtech.nikkei.com/atcl/nxt/column/18/03840/122400008/)（2026-12-24）
