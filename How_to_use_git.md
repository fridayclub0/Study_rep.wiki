クローンするリポジトリのURLを記入  
```git clone "リポジトリのURL"```

コミットの要素（ファイル、ディレクトリ）を追加する  
``` git add "追加するファイルの名前"```

コミットを確定する  
```git commit -m "commit massage（コメント）"```

コミットをpushする  
```git push "リポジトリ名" "ブランチ名"```  
```git pull "リポジトリ名" "ブランチ名"```  
    
- origin 	:pushする先のリポジトリ
- clone	:リモートリポジトリを複製してPCないに新たなローカルリポジトリを作製すること
- push	:ローカルリポジトリのコミットをuploadしてgithub上のリモートリポジトリに反映させること
- pull	:リモートリポジトリのコミットをdownloadしてgithub上のローカルリポジトリに反映させるこ
- commit	:変更されたファイルやディレクトリの記録をひとまとまりにしてリポジトリに登録（バージョン管理）すること
	　また、変更内容その物のこと
- 保存する際は  add→commit→push

- 作業ディレクトリ	：作業中
  - git add
- ステージングエリア	：確認中
  - git commit
- git ディレクトリ	：出荷前
  - git push
- 出荷（反映）

# branch（えだ）
## git checkout -b <branchname> :ブランチを作りながら移動
---
# git push した際にrejectされたときの対処  
```
$ git push origin master
Username for 'https://github.com':
Password for 'https://teckawa@github.com':
To https://github.com/fridayclub0/Study_rep.git
 ! [rejected]        master -> master (fetch first)
error: failed to push some refs to 'https://github.com/fridayclub0/Study_rep.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

他の人がpushしていたなどでリモートが変更されていた場合に起きるらしい  
一度git pullするとpushがうまくいく模様  

[git pushがrejectされたときの解決方法URLまとめ](https://qiita.com/kaw/items/767deb773223fe013ada)
