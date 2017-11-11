## 用語の確認
- テーブル
- カラム
- レコード
## sqlite3の起動
```
$ bundle exec sqlite3 データベース名
```

※ データベースが存在しない時は新規に作成する

起動すると以下のように表示される
```
SQLite version 3.13.0 2016-05-18 10:57:30
Enter ".help" for usage hints.
sqlite> 
```
## sqlite3の操作
### 終了コマンド
```
sqlite> .exit
```
### テーブル一覧
```
sqlite> .tables
```
### テーブルの作成(今回はテーブル名「tests」とした)
```
sqlite> create table tests(
      > my_id integer primary key,
      > my_str text,
      > my_time timestamp default current_timestamp
      > );
```
### 作ったテーブルの構造確認
```
sqlite> pragma table_info('作ったテーブル名');
```
### 作ったテーブルにデータを入れてみる
```
sqlite> insert into tests(my_id, my_str) values(123, 'test string');
```
### 作ったテーブルの中身を確認
```
sqlite> select * from tests;
```
### テーブルを削除
```
sqlite> drop table tests;
```