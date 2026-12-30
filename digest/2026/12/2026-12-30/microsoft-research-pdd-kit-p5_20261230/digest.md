# PDD Kitの証明が届く範囲

元記事: [Microsoft ResearchのPDD Kitは生成コードの何を証明するか](../../../../../articles/microsoft-research-pdd-kit-p5_20261230.md)

## ひとことで言うと

Microsoft ResearchのPDD Kitは、人が承認した仕様が覆う入力について、仮定の下で証明します。

## 核心ポイント

- PDD Kitでは、コーディングエージェントが仕様と証明を書きます。検証ツールが、コードがその仕様を満たすかを検査します。
- 証明は、明記した仮定が正しいことを前提に成り立ちます。仮定の例は「クーポンサービスが妥当な割引を返す」です。
- 検証ツールの検査後、別系統のエージェントが仕様の誤りなどの穴を探します。実際に試して穴を突けなかったときだけ、証明の作業が完了します。
- 検証ツールの検査は既存のCIに追加でき、失敗するとジョブが止まります。
- 検査できる言語はRust、TypeScript、Go、C、C#、Leanです。

## メンタルモデル

![PDD Kitの検査報告の4区分](images/structure.png)

検査の報告は右の4区分に分かれ、各行の右側がその意味です。

## 具体例

送料の例では、人が「50ドル以上は無料」と承認し、コードもその条件どおりに直されました。ところが、割引前の金額で判定する実装を、穴を探すエージェントが見つけました。そこで仕様を「割引後の金額で判定する」と直し、再承認しました。

## 適用と判断

向く場面:

- エージェントが書いたコードのマージ条件に証明を加えるときです。

確認項目:

- 仕様を人が確かめて記録しましたか。
- 仮定を信頼する理由を人が確かめて記録しましたか。
- 証明の対象外のコードが、想定外の入力を渡さないか確かめましたか。
- 証明の失敗を、テストの失敗と分けて扱う担当者がいますか。
- PDD Kitの更新時に、CIの検査も新しい版に合わせましたか。

## 限界・注意点

- CIの検査が通っても、仕様が承認時のままとは限りません。承認後に仕様を書き換えて条件を緩めても検査が通る、という未解決の問題があります。
- 状態機械などをコードと別のモデルに書いて検査する使い方では、合格しても実装の証明にはなりません。実装との一致はテストで確かめます。
- PDD Kitは研究プロトタイプで、版が上がると検査の条件が変わり、以前通った証明が失敗し得ます。
- 各言語の検査には、Goで浮動小数点を扱えないなどの境界があります。
- PDD Kitの作者らのデモで見つかったバグの件数は不明です。

## 参考

- [元記事: Microsoft ResearchのPDD Kitは生成コードの何を証明するか](../../../../../articles/microsoft-research-pdd-kit-p5_20261230.md)
- [PDD Kit README](https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/README.md)
- [PDD Kit proof-backends](https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/packages/core/docs/proof-backends.md)
- [PDD Kit CHANGELOG](https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/CHANGELOG.md)
- [GitHub Next: PDD Kit](https://githubnext.com/projects/pdd-kit/)
