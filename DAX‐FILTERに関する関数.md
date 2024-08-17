DAXでFILTERに関する関数は沢山ある[https://learn.microsoft.com/ja-jp/dax/filter-functions-dax](https://learn.microsoft.com/ja-jp/dax/filter-functions-dax)

## CALCULATE(式,フィルタ1,フィルタ2,…)

* 指定したフィルタを掛けて、指定した式を評価
* スライサーやフィルタ等のUIを使ったり、グラフやテーブル内の項目を選択することでフィルターをかけることができる。それ以外にも、CALCULATE()を使うことで、DAX式でフィルターをかけることができる
* なお、複数のテーブルがある場合、行コンテキストはリレーションシップをフォローされないことがある。そのため、フィルターが掛からない。このような場合にフィルターをかけるにはCALCULATE(式のみ)を使い、行コンテキストでフィルタを反映させることができる。また、メジャーを使うことで、CALCULATE()を記載しなくても、行コンテキストでフィルターをかけることができる（メジャーではCALCULATE()関数が自動的に付与されている・・・？）。
* 詳細は[https://learn.microsoft.com/ja-jp/dax/calculate-function-dax](https://learn.microsoft.com/ja-jp/dax/calculate-function-dax)