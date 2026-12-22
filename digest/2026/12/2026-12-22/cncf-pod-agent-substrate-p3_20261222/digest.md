# KubernetesでエージェントをPodに固定しない実行基盤 Agent Substrate

元記事: [KubernetesでエージェントをPodに固定しない実行基盤 Agent Substrate](../../../../../articles/cncf-pod-agent-substrate-p3_20261222.md)

## ひとことで言うと

Agent Substrateは、起動済みの計算用Podを残し、待ちのセッションを別の記録に置きます。

## 核心ポイント

- 計算用のPodは起動したまま残ります。待ちのセッションはActorとして、Podとは別の場所に置きます。
- 休止中のActorは、そのPodのメモリを使いません。Podの集まり自体は残ります。
- Podに付く通信制限と、セッションが出てよいホストの決まりは別です。
- 監査に載るのはセッションの寿命、保存した状態、出てよいホスト、誰が操作できるか、識別子です。
- ツールの許可、人のログイン、子が誰の下で動いたかは、この基盤の外で持ちます。

## メンタルモデル

![計算の器とセッションの台帳を分ける](images/structure.png)

左の温かいWorker Podは、起動済みの計算用Podです。右の台帳はセッションの記録で、出口ルールは出てよいホストの決まりです。

## 具体例

クライアントはヘッダで、戻したいセッションを指定します。止まっていたセッションを、起動済みのPodで動かし直します。

## 適用と判断

向く場面:

- アイドルが長く、生成コードを信頼できず、セッションが多数のときです。

確認項目:

- 待ち時間にメモリとファイルを残しますか。
- ノードの終了予告のあいだに、同期で休止できますか。
- APIキーを出口で差し込めますか。
- 監査をセッションの記録で見ますか。

## 限界・注意点

- 密度や再開の速さの数字は、目標かデモです。
- 既定の休止は保存先への到達を待たず、届く前にノードが消えると記録を失います。
- 同じセッション名をすぐ再利用すると、出てよいホストの決まりが古いまま残り得ます。
- デモはAPIキーをコンテナの環境変数へ平文で入れます。
- 常にCPUを使うサービスは、通常のDeploymentのままにします。

## 参考

- [元記事: KubernetesでエージェントをPodに固定しない実行基盤 Agent Substrate](../../../../../articles/cncf-pod-agent-substrate-p3_20261222.md)
- [CNCF Blog, Beyond one Pod per Agent](https://www.cncf.io/blog/2026/12/21/beyond-one-pod-per-agent-inside-agent-substrate-on-kubernetes/)
- [Agent Substrate architecture](https://github.com/agent-substrate/substrate/blob/f9d30e4cc289e514b3de056df72ab76fa82bae7f/docs/concepts/architecture.md)
- [Agent Substrate v1.1.0](https://github.com/agent-substrate/substrate/releases/tag/v1.1.0)
