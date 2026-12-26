---
title: "九州電力の事例に見るCopilotエージェント共有とSharePoint権限"
emoji: "🔐"
type: "tech"
topics: ["Microsoft365", "Copilot", "SharePoint", "Security"]
published: false
---

九州電力は、社員が Microsoft 365 Copilot の Agent Builder でエージェントを作れるようにする前に、共有操作で SharePoint のアクセス権が広がるリスクを検証しました。この記事では、エージェントを開ける権限と参照データのアクセス権が別々に動く仕組み、権限が広がる操作、全社展開の前に分ける境界を説明します。利用者数、サイト数、作業時間は [AvePoint Japan の導入事例](https://www.avepoint.co.jp/case-studies/kyushuelectricpower/) に基づきます。

![記事の全体像](/images/copilot-kn-itmedia-co-jp-p2_20261226/overview.png)
*この記事の全体像。以下、順に解説します。*

## Copilotエージェントの共有とは

Agent Builder は、Microsoft 365 Copilot の中でエージェントを作る機能です。作成者は、指示とナレッジを指定します。ナレッジは、応答の根拠にする参照データです。作成直後のエージェントは、作成者だけが使えます。

共有ダイアログの役割は次の2つです。

| 役割 | できること |
| --- | --- |
| Can edit | エージェントの所有者として、編集、共有、管理ができる |
| Can chat | チャット利用者として、エージェントとの対話だけができる |

グループを所有者にはできません。グループに付けられるのは Can chat だけです。テナント全員がチャットできる全社共有と、管理者の承認を経て組織カタログ（Built by your org）へ載せる申請は、別の経路です。承認後のエージェントは、組織内の利用者が自分で見つけて追加できる一覧に載ります。全社共有のように、テナント全員へチャット権限を配るものではありません。

エージェントを開けることと、ナレッジの中身を読めることは別です。SharePoint や OneDrive を参照している場合、既存のファイル権限と秘密度ラベルが応答に適用されます。エージェントを共有しただけでは、参照先のすべてが共有先に見えるわけではありません。エージェントの所有者は、自分に共有権限があるときに限り、エージェントへ明示した SharePoint のファイルとフォルダを同時に共有できます。この自動共有で、サイト全体のアクセス権は付きません。サイト権限が必要なら、サイト管理者がサイト設定で付与します。ファイルの共有に失敗しても、エージェント自体の共有は完了します。

端末からアップロードしたファイルは、別の扱いになります。ファイルはエージェントへ埋め込まれ、テナントの既定の地域にある SharePoint Embedded に保存されます。SharePoint Embedded は、サイトのドキュメントライブラリとは別の、テナントが所有する保存先です。保存分は、テナントの OneDrive と SharePoint の容量を消費します。エージェントにアクセスできる利用者は、秘密度ラベルが許す範囲で、その内容に基づく応答を受け取れます。Microsoft Purview の Information Barriers（情報バリア。部門間の通信と共有を制限する機能）は、埋め込みファイルには適用されません。1つのエージェントに埋め込めるのは 20 ファイルまでです。

権限が通過する位置は、次の3層です。図の「作成者資格情報のコネクタ」は、SharePoint のファイル参照とは別です。Copilot Studio（Agent Builder とは別の、コネクタを接続できる作成環境）で、接続先をエンドユーザーではなく作成者の資格情報で実行する設定を指します。Power Platform は、その実行と管理の基盤です。

```mermaid
flowchart TD
    subgraph shareLayer ["1. エージェントの共有"]
        maker["作成者"]
        agentBox["Copilotエージェント"]
        recipient["共有先"]
        maker -->|"ナレッジを結ぶ"| agentBox
        maker -->|"Can chat を渡す"| recipient
    end
    subgraph driftLayer ["2. 権限がずれる操作"]
        pathFile["指定ファイルの同時共有"]
        pathEmbed["端末からの埋め込み"]
        pathCred["作成者資格情報のコネクタ"]
        pathWide["元から広いサイト権限"]
    end
    subgraph dataLayer ["3. 参照データ"]
        sp["SharePointのファイル"]
    end
    agentBox --> pathFile
    agentBox --> pathEmbed
    agentBox --> pathCred
    agentBox --> pathWide
    pathFile -->|"共有権限があるとき付与"| sp
    recipient -->|"権限の範囲で応答を受け取る"| agentBox
```

作成者がナレッジを結び、共有先へ Can chat を渡します。権限がずれる操作は、指定ファイルの同時共有、端末からの埋め込み、作成者資格情報のコネクタ、もとから広いサイト権限の4つです。SharePoint や OneDrive へのリンク参照では、ファイルのアクセス権、秘密度ラベル、サイトの共有設定が、応答と直接閲覧の両方に効きます。埋め込みファイルには、このサイトの共有設定は効きません。

## 注意点

事例の記述と、現行の Microsoft Learn は、サイト権限の自動付与について違います。

九州電力の導入事例では、SharePoint サイトをナレッジに指定したエージェントを共有すると、サイトの閲覧権限がない相手にもサイトのアクセス権が付いた、と情報システム部門が検証結果を述べています。現行の Microsoft Learn（2026年11月16日更新）は、自動共有できるのはエージェントに明示したファイルとフォルダだけで、サイト全体のアクセスは自動では付かないと書いています。自テナントでは、サイトを指定した場合とファイルを指定した場合で、共有後に相手の権限が増えるかを分けて確認してください。サイト全体が見えるときは、同時共有に加えて、次の状態が重なっていることがあります。Everyone except external users（EEEU）は、外部ユーザーを除く全社員へアクセス権を付ける状態です。権限継承の解除は、親サイトのアクセス権を引き継がず、その場所だけのアクセス権を別に持つ状態です。個別のアクセス権が広いと、見える範囲が広がります。メンバーによる共有許可は、サイトのメンバーがファイルやフォルダを自分で共有できる設定です。

作業時間とエージェント数は、Copilot のリスク低減量ではありません。公開事例では、Excel の申請と個別台帳を、AvePoint Cloud Governance の申請画面 MyHub へ一本化した結果、管理者作業が月80時間から月20時間になり、申請から利用開始までが最大11日から即時対応になりました。展開開始から約1カ月半で、エージェントは約2,000個作られました。Microsoft 365 の利用者は約1万6,000人、Teams は約3,200、SharePoint サイトは約4,400（2026年8月20日時点）です。ライセンス費用、構築費、第三者監査は事例に含まれていません。約2,000個は作成数であり、情報漏えいがなかったことや、各エージェントの所有者と利用状況を示す数ではありません。

公開事例で手順が確認できる対策は、Teams と SharePoint のライフサイクル管理です。ここで使う AvePoint Policies と AvePoint Cloud Governance は、Microsoft 365 の標準機能ではありません。AvePoint Policies は2026年3月から5月前半に段階導入し、長期間アクセスのないゲストの削除と、チームのプライバシー設定が変わったときの自動復元を行いました。AvePoint Cloud Governance は2026年6月15日にリリースし、申請、承認、作成、棚卸、廃止準備を MyHub にまとめ、プロジェクトは2026年6月30日に完了しています。事例は、共有時のアクセス権拡大をこの導入で解消できると判断してから全社展開した、と書いています。公開されている中身はサイトとチームの運用自動化であり、埋め込みファイルや作成者資格情報の制御ではありません。秘密度ラベル、Copilot 向け DLP、SharePoint Advanced Management をどの範囲で併用したかは、事例の本文からは確定できません。Copilot 向け DLP は、秘密度ラベルが条件に合うファイルを、Copilot が応答の根拠にする処理から外す機能です。SharePoint Advanced Management は、SharePoint の権限を可視化し、露出とアクセスを制限する Microsoft の管理機能です。その中の Restricted Content Discovery（RCD）は、検索結果への露出を一時的に制限します。Restricted Access Control（RAC）は、指定したセキュリティグループ以外のアクセスを制限します。併用の有無は、自テナントの管理センターで確認してください。

## 権限がずれる4つの操作

展開前に、次の4操作を分けて見てください。

| 操作 | 共有先に起きること | 共有を外したあとに残ること |
| --- | --- | --- |
| ファイルとフォルダの同時共有 | エージェントの所有者に共有権限があるとき、指定したファイルとフォルダの閲覧権が付く。共有に失敗してもエージェント自体は共有される | エージェントのアクセスを外しても、付いたファイルとフォルダの権限は残る。SharePoint 側で回収する |
| 端末からのファイル埋め込み | 秘密度ラベルが許す範囲で、エージェント利用者への応答に内容が使われる | サイトのアクセス権を直しても、埋め込み済みの内容はエージェントのアクセス権に従う。Information Barriers は適用されない |
| 作成者資格情報のコネクタ | 共有先の操作が、作成者の権限でバックエンドに届く。Agent Builder のファイル共有とは別の、Copilot Studio 側の設定 | SharePoint の権限棚卸では見えない。Copilot Studio と Power Platform の設定で止める |
| もとから広いサイト権限 | Security Trimming（応答を、その利用者のアクセス権の範囲に絞る動作）は効く。最初から閲覧できる文書は、エージェント経由で検索され、要約される | サイトの棚卸と、SharePoint サイトの所有者だけが共有できる設定に戻すまで残る |

エージェントを更新したあとに同じ利用者へ共有し直すと、ファイルとフォルダの共有が再度走ります。管理者が全社共有をオフにしても、既存の共有は自動では外されず、特定の個人への直接共有も残ります。設定変更は、新しい共有操作から適用されます。

## 展開前に分ける2つの境界

データ基盤の権限と、エージェント共有の境界は同時に置きます。サイトとチームを自動化しても、埋め込みファイル、作成者資格情報、Agent Builder からの直接共有は残ります。Managed Environments は、Power Platform の環境単位で、共有できる人数や作成者資格情報を制限できる管理機能です。認証なしのエージェントは、Copilot Studio でサインインなしに公開したエージェントです。Agent Builder で組織内の利用者へ共有するエージェントは、これには当たりません。共有リンクは、ファイルやフォルダの URL を渡して、リンクを受け取った人や組織内の人にアクセス権を付ける共有方法です。

| 境界 | 見ること | 主な手段 |
| --- | --- | --- |
| サイトとチーム | EEEU、共有リンク、サイト所有者の乱立、ゲスト、プライバシー設定 | SharePoint Advanced Management の権限レポート、RCD、RAC、サイトの共有設定。申請と棚卸が人手で回らない規模では、九州電力が使った AvePoint Cloud Governance と AvePoint Policies のような運用自動化 |
| エージェント | 誰が全社共有できるか、ファイルの同時共有、埋め込み、コネクタの認証 | Microsoft 365 管理センターの共有設定、組織カタログの承認、Managed Environments の共有上限と作成者資格情報の制限、社内の審査台帳 |

各手段には、次の限界があります。

| 手段 | 止まるもの | 止まらないもの |
| --- | --- | --- |
| RCD | 検索や Copilot の結果への一時的な露出 | 既存のアクセス権そのもの。URL を知る相手の直接アクセス。OneDrive |
| RAC | 指定したセキュリティグループ以外からのサイトアクセス | Teams のプライベートチャネル（一部のメンバーだけの会話）と共有チャネル（ほかのチームと共有する会話）のサイトへの自動適用 |
| Copilot 向け DLP | 秘密度ラベルが条件に合うファイルを、Copilot が応答の根拠にする処理から外す | ラベルのないファイル。プロンプトへ直接添付したファイルの中身の即時スキャン |
| Managed Environments の共有制限 | ルール適用後の新しい共有 | 適用前からある共有の遡及剥奪。認証なしのエージェント。反映までの最大1時間 |

サイトのアクセス権を締めても、Copilot と Copilot Studio の製品欠陥は別です。次の表は、Agent Builder の不具合の一覧ではありません。Microsoft 365 Copilot または Copilot Studio に公開された例です。CNA は、脆弱性を採番した組織です。ここでは Microsoft です。表の CNA の点数は、その組織が出した CVSS（深刻度を 0 から 10 で示すスコア）です。NVD の点数は、米国 NIST の National Vulnerability Database が出した同じ種類のスコアです。同じ ID でも点数が違うことがあるため、両方を併記します。対応状況は各レコードの参照先で確認してください。

| ID | 対象 | 内容 | スコア |
| --- | --- | --- | --- |
| [CVE-2025-32711](https://www.cve.org/CVERecord?id=CVE-2025-32711) | Microsoft 365 Copilot | AI コマンドインジェクションによる情報漏えい | CVSS 3.1 で 9.3 |
| [CVE-2026-21520](https://nvd.nist.gov/vuln/detail/CVE-2026-21520) | Copilot Studio | 未認証の攻撃者による情報露出 | CVSS 3.1 で 7.5 |
| [CVE-2026-80098](https://nvd.nist.gov/vuln/detail/CVE-2026-80098) | Copilot Studio | 暗号署名の検証不備による権限昇格 | CNA は 9.3、NVD は 10.0 |
| [CVE-2024-38206](https://nvd.nist.gov/vuln/detail/CVE-2024-38206) | Copilot Studio | 認証済み攻撃者による SSRF 保護の迂回 | NVD は 6.5、CNA は 8.5 |

社内に MCP サーバーの台帳や、チャット利用は許可して CLI 利用は禁止する審査がある場合も、見る境界は別です。MCP と CLI の審査は、どの実行環境がどのツールを呼べるかを見ます。Copilot エージェントの審査は、業務ユーザーが作ったエージェントを通じて、どのデータの閲覧権が誰へ渡るかを見ます。台帳には次の4列を足します。

| 列 | 記録すること |
| --- | --- |
| 共有できる人 | 作成者だけか、指定したセキュリティグループの管理者か、組織カタログの承認が必要か |
| ナレッジの結び方 | SharePoint のリンク参照か、端末からの埋め込みか |
| コネクタの認証 | エンドユーザーの資格情報か、作成者の資格情報か |
| 解除時の回収 | 共有解除と廃止のときに、付いた SharePoint 権限を回収する担当 |

直近では、次の3点を確認してください。

1. SharePoint 管理センターで、EEEU が付いたサイトと共有リンクの多いサイトを洗い出す。
2. Microsoft 365 管理センターのエージェント共有設定と、Managed Environments の共有上限、作成者資格情報の現行値を控える。
3. 既存の AI 審査台帳へ、上の4列を追加する。

## まとめ

Copilot エージェントの全社展開では、SharePoint と Teams の権限を縮める作業と、エージェントの共有境界を閉じる作業を分けます。九州電力の公開事例が整えたのは、申請、棚卸、設定の自動復元を含むデータ基盤側です。ファイルとフォルダの同時共有で残る権限、端末からの埋め込み、作成者の資格情報は、管理センターの設定と審査台帳で別に扱います。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [AvePoint Japan: 九州電力の導入事例](https://www.avepoint.co.jp/case-studies/kyushuelectricpower/)
- [ITmedia キーマンズネット: 九州電力が Copilot エージェントを全社展開](https://kn.itmedia.co.jp/kn/article/2612/25/2000004367/)
- [Share and manage agents built in Agent Builder](https://learn.microsoft.com/en-us/plugins/agent-builder-share-manage-agents)
- [Add knowledge sources to an agent in Agent Builder](https://learn.microsoft.com/en-us/plugins/agent-builder-add-knowledge)
- [埋め込みファイルの保存先 SharePoint Embedded の説明](https://learn.microsoft.com/en-us/plugins/knowledge-sources)
- [Control how agents are shared](https://learn.microsoft.com/en-us/copilot-studio/admin-share-agents)
- [Limit sharing for Power Platform Managed Environments](https://learn.microsoft.com/en-us/power-platform/admin/managed-environment-sharing-limits)
- [Restricted Content Discovery](https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery)
- [Restricted Access Control for SharePoint sites](https://learn.microsoft.com/en-us/sharepoint/restricted-access-control)
- [Manage sharing settings in SharePoint](https://learn.microsoft.com/en-us/sharepoint/manage-sharing-settings)
- [Microsoft Purview DLP for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot)
- [CVE-2025-32711](https://www.cve.org/CVERecord?id=CVE-2025-32711)
- [CVE-2026-21520](https://nvd.nist.gov/vuln/detail/CVE-2026-21520)
- [CVE-2026-80098](https://nvd.nist.gov/vuln/detail/CVE-2026-80098)
- [CVE-2024-38206](https://nvd.nist.gov/vuln/detail/CVE-2024-38206)
