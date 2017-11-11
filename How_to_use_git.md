クローンするリポジトリのURLを記入  
```git clone "リポジトリのURL"```
- git add "追加するファイルの名前"	:コミットの要素（ファイル、ディレクトリ）を追加する
- git commit -m "commit massage（コメント）"	:コミットを確定する
- git push 			:コミットをpushする
- git pull 			:
    - origin 	:pushする先のリポジトリ
    - clone	:リモートリポジトリを複製してPCないに新たなローカルリポジトリを作製すること
    - push	:ローカルリポジトリのコミットをuploadしてgithub上のリモートリポジトリに反映させること
    - pull	:リモートリポジトリのコミットをdownloadしてgithub上のローカルリポジトリに反映させるこ
    - commit	:変更されたファイルやディレクトリの記録をひとまとまりにしてリポジトリに登録（バージョン管理）すること
	　また、変更内容その物のこと

    - add commit push

- 作業ディレクトリ	：作業中
- git add
- ステージングエリア	：確認中
- git commit
- git ディレクトリ	：出荷前
- git push
- 出荷（反映）

# branch（えだ）
## git checkout -b <branchname> :ブランチを作りながら移動
