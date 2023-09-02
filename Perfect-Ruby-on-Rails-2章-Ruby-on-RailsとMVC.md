## 前提

題材となるアプリケーションと、モデリング

### 題材：

書籍管理アプリ

### モデル：

- 書籍
  - 書名
  - 発売日
  - 価格
  - 著者
  - 出版社
- 出版社
- 著者
- 管理者

作業用プロジェクトをrailsコマンドで生成しておく。

```
% rails new book_admin --skip-action-mailer --skip-action-mailbox --skip-action-text --skip-action-storage --skip-action-cable
```

### ActiveRecordでモデルを実装する

書籍モデルとその属性を定義するために、プロジェクトのルートフォルダでrails generateコマンドを実行する。

```shell
{project_root} % rails g model Book name:string published_on:date price:integer
```

AcriveRecord::MigrationのDSLで記述されたマイグレーションファイルを確認する。

**db/migrate/{datetime}_create_books.rb**
```rb
class CreateBooks < ActiveRecord::Migration[7.0]
  def change
    create_table :books do |t|
      t.string :name
      t.date :published_on
      t.integer :price

      t.timestamps
    end
  end
end
```

DBへ反映させる。
```shell
{project_root} % rails db:create
{project_root} % rails db:migrate
```

モデルクラスを確認する。

**app/models/book.rb**
```rb
class Book < ApplicationRecord
end
```

実装は空っぽに見えるが、コンソールで操作するとフィールドの定義が確認できる。

```shell
{project_root} % rails console

# コンストラクタを参照する
irb(main):001> Book.new
=> #<Book:0x0000000104de76f0 id: nil, name: nil, published_on: nil, price: nil, created_at: nil, updated_at: nil>

# クラス定義を参照する
irb(main):002> Book
=> Book(id: integer, name: string, published_on: date, price: integer, created_at: datetime, updated_at: datetime)
```

Active Recordによるモデルは以下２つの特徴をもつ
1. データベースと接続し、データベースのレコードとActiveModelオブジェクトを紐付ける
  - モデルに何も実装しなくても、テーブルの列情報を取得し、モデルのフィールドに自動反映する
  - SQLの構築を抽象化する機能や、コネクションプールなど接続情報を隠蔽する機能
2. ビジネスロジックの実装的な振る舞い
  - バリデーションやレコード保存時のコールバックなど
  - ActiveRecordの内部で利用しているActiveModelというモジュールが担っている

### ActiveModelとCRUD

データベース操作（CRUD）と、AcriveRecordのメソッドの対応関係。

|動詞|ActiveRecordの対応メソッド|
|Create|Book.create, Book#save|
|Read|Book.find, Bool.all|
|Update|Book#save, Book#update_attributes|
|Delete|Book#delete, Book#destroy|

