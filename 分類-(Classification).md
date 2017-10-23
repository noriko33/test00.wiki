分類とは、既存のデータを元として、各レコードをターゲットとなるカテゴリもしくはクラスに割り当て(分類し)ます。例えば、既存の顧客データから、顧客が会員になるのかならないのかを分類し、その確率がどれくらいなのかを出力します。

![classification](https://github.com/noriko33/test00/blob/master/classification/classification_1.JPG)

上図の例では、「契約」列にYes/Noが入力されており、これをターゲットとして「分類モデル」を構築します。結果として、Yes/Noになるであろう条件群がモデルとして作成されます。このモデルに新規顧客データをあわせることで、その顧客が契約をしてくれるかどうかを判別することができます。

Oracle Data Miningは、この分類のためのアルゴリズムとして以下の4つのアルゴリズムを提供しています。

* [ディシジョン・ツリー](http://docs.oracle.com/cd/E82638_01/DMCON/decision-tree.htm)
* [Naive Bayes(NB)](http://docs.oracle.com/cd/E82638_01/DMCON/naive-bayes.htm)
* [一般化線型モデル(GLM)](http://docs.oracle.com/cd/E82638_01/DMCON/generalized-linear-models.htm)
* [サポート・ベクター・マシン(SVM)](http://docs.oracle.com/cd/E82638_01/DMCON/support-vector-machines.htm)
----
## 分類モデルの活用例
* ロイヤルカスタマーの予測
* 稼働会員から外れる会員の予測
* 優良商品へ成長する製品の予測
* インバウンドニーズのある店舗の予測
など
----
## 分類モデルのサンプル
* シナリオ
* 環境およびデータの準備
* [ハンズオン資料](http://)　// 五十嵐さんの公開まち
