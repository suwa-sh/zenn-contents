---
title: "OWASP Secure Agent Playbookの使い方を依存関係の監査から読み解く"
emoji: "📋"
type: "tech"
topics: ["OWASP", "ClaudeCode", "Security", "AI"]
published: false
---

OWASP Secure Agent Playbook は、AI エージェント向けのセキュリティレビュー手順書集です。Claude Code 用プラグインとしても配布されています。

AI エージェントに依存関係の監査を頼み、指摘が 0 件だったとします。どのファイルを調べ、どの深刻度から報告したのでしょうか。そもそもスキャナは最後まで動いたのでしょうか。

この記事では [v0.2.11](https://github.com/OWASP/secure-agent-playbook/releases/tag/v0.2.11) の公開ファイルをもとに、依頼時に決める条件と、結果を受け取った開発者が確認する項目を整理します。プラグインの動作は実行未確認です。

![記事の全体像](/images/secure-agent-playbook_20261227/overview.png)
*この記事の全体像。以下、順に解説します。*

## OWASP Secure Agent Playbook とは

[OWASP Secure Agent Playbook](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/README.md) は、ソフトウェアの安全性向上に取り組む OWASP のプロジェクトです。コーディングエージェントの Claude Code では、コードのレビューや AI アプリケーションの評価を会話で依頼できます。人が Markdown を開いてレビュー用のチェックリストとして使うこともできます。

たとえば、依存パッケージに関する指摘を受け取ったとき、開発者はどのバージョンが対象で、何を根拠に更新を勧められたのかを知りたいはずです。プレイブックでは、問題を一件ずつ記録したものを**所見**と呼びます。所見には該当箇所、影響、証拠、修正案を書く欄があります。

## 特徴

プレイブックを読むときは、作業を担当するエージェントから具体的な手順までを次の順にたどれます。

| 名称 | 役割 | 依存関係の監査での例 |
| --- | --- | --- |
| **agent** | 担当する仕事と利用できるツールを定めたエージェント | `dependency-auditor` |
| **skill** | どんな依頼に応じるかを定めた作業の入口 | `sca-audit` |
| **play** | 入力、判断の順序、出力を記した手順書 | `plays/sca-audit.md` |

SCA は Software Composition Analysis の略です。ソフトウェアを構成する依存パッケージなどを調べる作業で、この play では既知の脆弱性に加えて、保守の停止やライセンスの変更も確認します。結果だけを受け取った人も、[監査の play](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/plugins/code-security-skills/plays/sca-audit.md) を開けば報告対象を絞る条件を確認できます。

## 構造

### システムコンテキスト図

依存関係の監査では、既存のスキャナがパッケージの情報を照合します。エージェントはその出力を読み、開発者が修正を判断できる形にまとめます。

```mermaid
flowchart TB
    dev["開発者"] -->|範囲と報告条件| agent["Claude Code の担当エージェント"]
    play["監査の手順書"] --> agent
    agent -->|照合を依頼| scanner["依存関係スキャナ"]
    lock["依存関係の定義ファイル<br/>またはロックファイル"] --> scanner
    scanner -->|検出結果| agent
    agent -->|所見と報告書| dev
```

### コンテナ図

配布単位は [マーケットプレイスの定義](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/.claude-plugin/marketplace.json) にある 2 つのプラグインです。依存関係を担当するのはコード側です。AI アプリケーションで使うライブラリを調べる場合も、依頼内容から選べます。

```mermaid
flowchart TB
    market["マーケットプレイス<br/>agent-security-playbook"] --> code["code-security-skills"]
    market --> ai["ai-security-skills"]
    code --> c["コードと依存関係など<br/>11 skills"]
    ai --> a["AI アプリとエージェントなど<br/>7 skills"]
```

### コンポーネント図

コード側のプラグインでは、担当者の定義からスキルの定義ファイル `SKILL.md` をたどると、作業手順を記した play に着きます。play には SCA 専用の報告書式があります。破線は、チームが複数の評価を共通書式にまとめる場合の例です。

```mermaid
flowchart LR
    agent["dependency-auditor"] --> skill["sca-audit<br/>SKILL.md"]
    skill --> play["sca-audit.md"]
    play --> finding["個別の所見"]
    ft["finding.md"] --> finding
    play --> report["SCA 専用の報告書"]
    finding --> report
    report -.-> team["チームの統合報告書"]
    rt["report.md"] -.-> team
```

## データ

### 概念モデル

以下はプレイブック共通の報告書と所見の関係です。監査の対象範囲は、個々の所見からは復元できません。たとえば複数のサービスを含むリポジトリで、あるサービスだけが所見に登場しても、残りのサービスを調べたかは報告書の範囲欄で確認する必要があります。

```mermaid
flowchart TB
    scope["対象範囲"] --> report["監査報告書"]
    criteria["報告条件"] --> select["報告する項目の選定"]
    evidence["スキャナの検出結果"] --> analysis["実際の利用状況を分析"]
    env["対象コードと配置環境"] --> analysis
    analysis --> select
    select --> finding["所見 0 件以上"]
    finding --> report
```

たとえば、問題のあるバージョンがロックファイルにあっても、対象サービスから該当の関数を呼び出せるかどうかで修正の優先度が変わります。

### 情報モデル

[所見のテンプレート](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/plugins/code-security-skills/templates/finding.md) には、深刻度と確信度という別々の尺度があります。図は監査結果を読むために項目を抜き出したものです。

```mermaid
classDiagram
    class Report {
        評価日
        対象範囲
        使用したスキル
    }
    class Finding {
        識別子
        深刻度
        該当箇所
        影響
        証拠
        修正案
        確信度
    }
    Report "1" --> "0..*" Finding : 掲載
```

| 項目 | 答える問い | 値の読み方 |
| --- | --- | --- |
| 深刻度（Severity） | 影響と悪用の条件を踏まえるとどれほど重大か | CRITICAL、HIGH、MEDIUM、LOW、INFORMATIONAL の 5 段階 |
| 確信度（Confidence） | その指摘をどこまで裏付けられるか | HIGH はツールの出力などで確認済み、MEDIUM は強い兆候あり、LOW は推定段階 |

たとえば深刻度が HIGH で確信度が LOW なら、問題が実際に存在するかを優先して確認します。担当者は証拠欄と対象バージョンを突き合わせ、指摘が自分の環境に当てはまるかを確認します。

### 参照データの件数

所見には、弱点の種類を表す **CWE** と、複数の標準を共通の要件で結ぶ **OpenCRE** の参照欄があります。[リポジトリ直下の対応表](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/data/opencre/README.md#cwe-mapping-index) には 13 種類の CWE が載っています。表にない弱点については、所見テンプレートにある照会先で関連する要件を確認できます。

### カタログ

同じ AI サービスのレビューでも、対象によって使うスキルが変わります。以下は 18 個のうち、依頼内容から選べる 3 例です。

| 確認したいこと | スキル | プラグイン |
| --- | --- | --- |
| 依存パッケージに既知の脆弱性があるか | `sca-audit` | コード側 |
| API のアクセス制御は適切か | `api-security-review` | コード側 |
| AI エージェントに与えた権限は適切か | `agent-security-audit` | AI 側 |

## 導入方法

[README の配布手順](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/README.md) では、導入先に応じて次のように配布物を選びます。

| 導入先 | 依存関係の監査に使うもの |
| --- | --- |
| Claude Code のマーケットプレイス | 登録元は `OWASP/secure-agent-playbook`、選ぶプラグインは `code-security-skills@agent-security-playbook` |
| README が案内する組織向けの全体 ZIP | [Upload a plugin](https://support.claude.com/en/articles/13837433-manage-plugins-for-your-organization) でリリースに添付された `secure-agent-playbook.zip` |
| Claude の組織管理者が監査スキルだけを配布 | [Upload a skill](https://support.claude.com/en/articles/13119606-provision-and-manage-skills-for-your-organization) で同じリリースの `sca-audit.zip`（担当エージェントは含まない） |

Claude の組織管理画面では Organization settings → Plugins & skills → Add からアップロードの種類を選びます。Team または Enterprise でスキルを配布する場合は、Policy タブでクラウドでのコード実行とファイル作成、およびスキルの利用が有効かを確認します。

マーケットプレイスの登録元には GitHub のリポジトリ名を使います。プラグイン名の `@` に続く文字列は、配布元の設定ファイルで定義されたマーケットプレイス名です。

## 利用方法

依頼時には対象のディレクトリを指定します。報告する深刻度の下限と除外する脆弱性は任意です。既知の脆弱性を識別する番号を **CVE ID** と呼びます。除外するときはこの番号と理由を記録します。

次は Claude Code にコード側のプラグインを導入したチーム向けの記入例です。

```text
担当    dependency-auditor
対象    注文サービスのディレクトリ（リリース候補のコミット ID を指定）
報告    深刻度 MEDIUM 以上
除外    なし
確認    実際に調べたコミット ID、検出した言語環境と対象ファイルごとの完了状況
集計    報告対象の脆弱性を深刻度別に数え、個別の所見や一覧表と照合する
```

監査の play は、依存関係の指定範囲を書いたファイルより、実際に解決したバージョンを記録したロックファイルを優先します。間接的に取り込まれたパッケージのバージョンも特定できるためです。ロックファイルがない場合も、依存関係の定義ファイルを対象に含めます。その場合は実際に使われるバージョンをどこまで確認できたかも記録します。

報告下限の既定値は MEDIUM です。LOW も対象にする場合は下限を LOW にします。監査専用の[出力書式](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/plugins/code-security-skills/plays/sca-audit.md#output-format)では、CRITICAL と HIGH は個別の所見、MEDIUM と LOW は一覧表に分けます。個別の所見が空でも、一覧表に MEDIUM の指摘が残っていることがあります。

## 運用

同じサービスの監査結果を前回と比べるには、[報告書のひな型](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/plugins/code-security-skills/templates/report.md) にある評価日と対象範囲に加えて、次の情報をチームで残すと便利です。

| 残す情報 | 前回と結果が違うときに確認できること |
| --- | --- |
| プレイブックのタグとスキャナの版 | 手順や検出ツールの変更 |
| 対象コミットと依存関係の各ファイルのパス | 依存バージョンや対象サービスの変更 |
| 深刻度の下限と除外理由 | 報告する条件の変更 |
| スキャナの完了状況 | 未評価の範囲の有無 |

## ベストプラクティス

チームの集計では、監査の完了状況と指摘件数を別々に記録することを勧めます。たとえば集計表に言語環境と対象ファイルごとに「完了」「中断」を選べる欄を設け、中断した行の件数は空欄にします。一部のファイルだけ評価できたサービスは「一部完了」とします。サービス全体を 0 件とするのは、予定した全ファイルの監査が完了し、報告対象の脆弱性が 0 件だった場合です。

## 注意点

全体 ZIP をアップロードした後、両プラグインのスキルと担当エージェントがすべて使えるかは実行未確認です。マーケットプレイスの名前だけでは版を固定できません。この記事と照合するときは導入した版が v0.2.11 かを確認してください。

[担当エージェントの出力指定](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/plugins/code-security-skills/agents/dependency-auditor.md#output) はすべての CVE 所見に共通テンプレートを指定しています。一方、[スキル](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/plugins/code-security-skills/skills/sca-audit/SKILL.md#output) と play は MEDIUM と LOW に簡略表を指定しています。[公式のサンプル](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/examples/sca-audit-sample.md) では、MEDIUM の semver にも個別の所見があります。実行時にどちらが優先されるかは未確認です。報告を受け取ったら個別の所見と一覧表の両方を確認し、同じ指摘を二重に数えないようにします。

監査の集計欄（Scan Summary）の件数が下限や除外条件を適用する前か後かは、手順書からは判別できません。チームではスキャナが検出した件数と、条件を適用して報告した件数を分けて記録すると、0 件の意味を判断できます。

担当エージェントは `isolation: worktree` を指定しています。これは [Git の別の作業ツリーで処理する設定](https://code.claude.com/docs/en/worktrees#isolate-subagents-with-worktrees) です。既定の作成元はリポジトリのデフォルトブランチです。`worktree.baseRef` が `"head"` ならローカルの HEAD が起点です。手元の未コミットの変更まで含まれると想定せず、依頼したコミットと実際に評価したコミットを照合してください。

権限は担当エージェントとスキルの両方で確認します。[dependency-auditor の定義](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/plugins/code-security-skills/agents/dependency-auditor.md) は、利用できるツール（`tools`）にシェルコマンドを実行する `Bash` を含みます。監査スキル `sca-audit` 自体には、ツールを事前承認する `allowed-tools` の指定がありません。実際に承認を求められるかは[利用環境の権限設定](https://code.claude.com/docs/en/skills#pre-approve-tools-for-a-skill)にも依存します。

[貢献ガイド](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/CONTRIBUTING.md) はシェル実行などの事前承認を避ける方針を示しています。一方、大規模言語モデルを使うアプリのリスクを評価する [llm-risk-assess の定義](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/plugins/ai-security-skills/skills/llm-risk-assess/SKILL.md) には、事前に利用を許可するツールの欄（`allowed-tools`）に `Bash`、`WebFetch`、`Agent` が含まれます。ここでの `Agent` は別のエージェントに作業を委任するツールで、`WebFetch` はウェブページを取得するツールです。採用前に[各ツールの役割](https://code.claude.com/docs/en/tools-reference)と組織の権限設定を照らし合わせてください。

## トラブルシューティング

| 症状 | 確認先と対処 |
| --- | --- |
| スキャナが見つからず監査が止まる | play はここで中断し、利用者にスキャナの用意を求めます。チームで利用を認めたスキャナの有無を確認します |
| 組織のプラグイン登録で ZIP が拒否される | GitHub の Download ZIP は外側にディレクトリが 1 つ増えます。リリース添付の全体 ZIP かを確認します |
| 所見から OpenCRE の対応表をたどれない | マーケットプレイスの配布範囲は各プラグインのディレクトリです。対応表はリポジトリ直下の `data/opencre/` にあります |

## まとめ

「指摘 0 件」を受け取ったら、対象の依存関係ファイル、スキャナの完了状況、報告下限と除外条件を確認します。たとえば「注文サービスで監査が完了し、除外なしで MEDIUM 以上の脆弱性の報告が 0 件」と書けば、次の担当者にも判断の範囲が伝わります。保守が止まったパッケージなどの警告は、依存関係の健全性をまとめた欄で別途確認します。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [OWASP Secure Agent Playbook の配布物と使い方](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/README.md)
- [依存関係の監査手順](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/plugins/code-security-skills/plays/sca-audit.md)
- [所見の書式と評価基準](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/plugins/code-security-skills/templates/finding.md)
- [監査報告書の書式](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/plugins/code-security-skills/templates/report.md)
