分類とは、リレーショナル・データベースに格納されているデータを元に、各レコードをターゲットとなるカテゴリもしくはクラスに割り当てます。例えば、既存の顧客データから、顧客が会員になるのかならないのかを判別し、その確率がどれくらいなのかを出力します。

図を入れる

上図の例では、「契約」列にYes/Noが入力されており、これをターゲットとして「分類モデル」を構築します。結果として、Yes/Noになるであろう条件群とその確率が出力されます。


Oracle Data Mining は、分類のためのアルゴリズムとして以下の4つのアルゴリズムを提供しています。ドキュメントのリンクも入れてみる

* [ディシジョン・ツリー](http://docs.oracle.com/cd/E82638_01/DMCON/decision-tree.htm)
* [Naive Bayes(NB)](http://docs.oracle.com/cd/E82638_01/DMCON/naive-bayes.htm)
* [一般化線型モデル(GLM)](http://docs.oracle.com/cd/E82638_01/DMCON/generalized-linear-models.htm)
* [サポート・ベクター・マシン(SVM)](http://docs.oracle.com/cd/E82638_01/DMCON/support-vector-machines.htm)
----
