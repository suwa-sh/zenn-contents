# Falco の警告を Kyverno 修正案にするエージェント

元記事: [本文へ](../../../../../articles/falco-kyverno-cncf-io-2026-p7_20261201.md)

## ひとことで言うと

CNCF Blog の解説です。Falco の実行時警告から AI がポリシーと設定の修正案を作り、人がマージします。

## 核心ポイント

- AI が採点と修正案を担い、コードがノイズ除去と検証を担います。
- 危険度 0.8 以上かつ確度 0.7 以上で、基盤の名前空間外かつ偽陽性らしくない件だけ起草します。
- Kyverno（ポリシー検査）CLI が現行違反・修正後合格・他へ影響なしの 3 条件を検証します。影響があれば範囲を狭めるか、拒否せず記録する設定にします。
- エージェントはクラスタ読み取り専用で、Git の差分提出までを担います。
- 影響範囲は、検証時に拒否される他の実行中ワークロードの集合で判定します。

## メンタルモデル

![検知から人のマージ経由で適用する流れ](images/behavior.png)

左から右へ提案・検証、人の承認、既存経路での適用へ進みます。図の硬化案は権限を狭めた設定案で、検証不合格なら AI が最大 3 回書き直します。

## 具体例

| 段階 | 試験結果（自己申告） |
|---|---|
| 提案 | 攻撃検知から 1 分 45 秒で初回修正案を提出しました。 |
| 検証 | 他のワークロードへの拒否影響は 0 件でした。 |
| 適用後 | 非 root 強制と読み取り専用化が効きました。 |

## 適用と判断

向く場面:
- 実行時の検知から設定修正までを Git の審査に載せたいときです。
- AI にクラスタ変更権限を渡さず、採点と提案だけ任せたいときです。

確認項目:
- エージェントの修正コミット追加時に、既存の承認を外す設定を入れましたか。
- CLI 検証と実クラスタの動作差を、別の確認で補えますか。
- 適用後に残る侵害済み Pod を、人が再起動する手順はありますか。
- 適用後に、警告 0 だけでなく制限が効くか再試験できますか。

## 限界・注意点

- 実装や閾値 0.8・0.7 の較正データは未公開です。数値は 1 事例の自己申告で、本番の平均ではありません。
- ポリシーは作成と更新を検査するため、侵害済みの実行中 Pod は止まりません。アプリのコード欠陥も残ります。
- Kyverno CLI の合格は実クラスタの検査と同一ではありません。更新時の挙動や実行者情報などの差が残ります。
- クラスタは読み取り専用でも Git へ push します。コミット追加で承認を外す設定は GitLab 有料機能です。
- Kyverno の版や記法、GitLab の保護設定は不明です。

## 参考

- [元記事: Falcoの実行時アラートをKyvernoの修正マージリクエストへつなぐエージェント](../../../../../articles/falco-kyverno-cncf-io-2026-p7_20261201.md)
- [Anna Cyganik (Software Mind), CNCF Blog (2026-11-30)](https://www.cncf.io/blog/2026/11/30/from-runtime-alert-to-merge-request-an-ai-agent-that-mitigates-kubernetes-threats-with-falco-and-kyverno/)
- [Kyverno CLI: kyverno apply reference](https://kyverno.io/docs/kyverno-cli/reference/kyverno_apply/)
- [Kubernetes: Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [GitLab: Merge request approval settings](https://docs.gitlab.com/user/project/merge_requests/approvals/settings/)
