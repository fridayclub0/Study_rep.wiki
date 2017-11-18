- Cygwinのダウンロード
    - ダウンロードは```http://www.cygwin.com```からsetup-x86_64.exeをダウンロード
    - パッケージ
        - c,c++,fortran
        - wget: Utility to retreave ...(略)```、
        - git :(Devel/git、Devel/git-completion、Devel/git-cvs、Debug/git-debuginfo、Devel/git-email、Devel/git-gui、Devel/git-svn、Devel/gitk
        - curl
        - vim
        - make
### cygwinを入れよう
[Windows10にcygwinをいれる](http://digitalbox.jp/cygwin-on-windows10/)
#### セットアップの時点で入れるもの
- gccコンパイラ c,c++,fortran
- lynx
- 
### cygwin入れたらまずやること
[cygwin環境設定](http://www.yc.tcu.ac.jp/~yamada/doc/cygwin/0102.html)  
[rubyの環境開発を構築](http://seeku.hateblo.jp/entry/2013/06/14/092539)
### apt-cygを入れよう

### rbenv、rubyを入れる

- rbenvでrubyを入れるまで⇒```http://seeku.hateblo.jp/entry/2013/06/14/092539```
### つまりどころその２(rbenvにopensslを入れる)

#### まずmakefileについて  
[Makefileことはじめ](https://qiita.com/kasei-san/items/ad25df63260e86c5cc71)

makeとは:
```
make(メイク) は、プログラムのビルド作業を自動化するツール。
コンパイル、リンク、インストール等のルールを記述したテキストファイル (Makefile) に従って、これらの作業を自動的に行う。
複雑に関連し合ったファイルの依存関係を解決するのが make の長所である。
```

```
make の処理の流れ

make は上記の Makefile を読んで、以下の様な処理を行う

実行ファイル test を生成するのに、test.o が必要と理解
test.o は、test.c からコンパイルされるはずと考えて、test.c をリンカなしでコンパイル
test.o を使って、実行ファイル test を生成
```

[library mkmf](https://docs.ruby-lang.org/ja/latest/library/mkmf.html)
```
Ruby の拡張ライブラリのための Makefile を作成するライブラリです。

このライブラリは通常、extconf.rb という名前の ruby スクリプトから require されます。 この extconf.rb を実行して Makefile を作成するのが慣習です。
```
[rubyビルドガイド](http://i.loveruby.net/ja/rhg/cd/build.html)
```
configureでシステムの環境を検出し、makeで実際に構築、 make install でインストール。オプションとして、 install の前に make test をやってもいい。
% ./configure --prefix=/home/aamine
上記のようにすると /home/aamine/bin に ruby が入り、 /home/aamine/lib/ruby 以下にライブラリが入る。
```




[パラツリ紀](http://paralleltree.hatenablog.com/entry/2015/05/30/091627)

.../ext/openssl内のMakefileだが編集してもなぜかmake時なのか元に戻る。もう一回編集したら問題なかった  
メモ：arch_hdrの値が「""」がついていておかしいので直してみたら治った  
## ・・・逐次追加します