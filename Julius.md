# Juliusについて
知識の共有
juliusを今回の実験での用法に合わせて簡単に説明すると
特定の単語を集めた辞書ファイルを指定して起動→認識の結果単語などの情報が返ってくる というもの
使おうと思えばn-gramを指定して文法を考えることもできる
単語辞書の書き方　https://julius.osdn.jp/juliusbook/ja/desc_lm.html#id2533466
プログラムは認識方法や使う辞書ファイルをしていするオプションを記述した.jconfを指定して起動
例 $./julius -C fast.jconf
設定(指定する辞書ファイル)を変えたいならjconfの中を編集する
オプション一覧　https://julius.osdn.jp/juliusbook/ja/desc_options.html
## 想定される使い方
1.APIを使ってモジュールとしてjuliusを組み込む
APIを使ってjuliusを本体に組み込む。認識が終わるとjuliusにコールバック登録した関数が呼び出されるので、その関数の中であらかじめ関数ポインタホに入っているストプログラムの関数を呼び出す。
Julius API　http://www.sp.nitech.ac.jp/~ri/julius-dev/doxygen/julius/4.0/ja/group__jfunc.html
外部との通信でないためにraspiに処理の負荷がかかる。
2.モジュールモード
モジュールモードとしてデフォルトで入っているjuliusのプログラムを立てて、認識結果を返させる。デフォのポート番号10500を指定して結果をTCP/IP通信で取ってくる。この方式では認識結果に入る余計な文字を取り除くためにパーサとしてpythonによるプログラムなのでサーバープログラムを立てておく必要がある。そことホストを通信させる。
参考資料　http://lang.sist.chukyo-u.ac.jp/classes/seminar/2015/HowToControlRobotWithJulius.pdf
上記は類似したロボット実験の資料なのでかなり参考になる
### 