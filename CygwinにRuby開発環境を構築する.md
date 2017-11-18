- Cygwinのダウンロード
    - ダウンロードは```http://www.cygwin.com```からsetup-x86_64.exeをダウンロード
    - パッケージ
        - c,c++,fortran
        - wget: Utility to retreave ...(略)```、
        - git :(Devel/git、Devel/git-completion、Devel/git-cvs、Debug/git-debuginfo、Devel/git-email、Devel/git-gui、Devel/git-svn、Devel/gitk
        - curl
        - vim
        - make
 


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


[パラツリ紀](http://paralleltree.hatenablog.com/entry/2015/05/30/091627)

.../ext/openssl内のMakefileだが編集してもなぜかmake時なのか元に戻る。もう一回編集したら問題なかった



## ・・・逐次追加します