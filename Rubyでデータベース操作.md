環境
---
ここでは以下のライブラリを用いている
- Sinatra-rails
- Active-record
- sqlite3

## Active-recordを使う上で注意すること
- Active-recordではテーブル名の一文字目を大文字に変え、末尾から's'を取ったものをテーブル名として認識する。sqliteでテーブルを定義する際はそのことに留意する(つまり一文字目は半角小文字、末尾に's'をつけたテーブルを定義すれば良い)
- カラム名がシステムの予約語と被らないように気をつける。カラム名'id'とかはアウト
## サーバープログラムの記述
まずは利用するための準備
```
require 'sinatra'
require 'sqlite3'
require 'active_record'

ActiveRecord::Base.establish_connection(　# データベースの読み込み
  "adapter" => "sqlite3",
  "database" => "./example.db"
)

class Test < ActiveRecord::Base  # テーブルの読み込み
end
```

## よく使う操作
### レコードの検索
```
data = Member.where(:mail=>mail)
```
### レコードの挿入
```
Member.create(:sysid=>id, :mail=>mail)
```
### レコードの修正
```
Profile.where(:sysid=>sysid).update(:profile=>selfinfo)
```




