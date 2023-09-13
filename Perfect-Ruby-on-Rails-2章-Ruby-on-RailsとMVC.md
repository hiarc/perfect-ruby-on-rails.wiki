## 前提

題材となるアプリケーションと、モデリング

### 題材

書籍管理アプリ

### モデル

- 書籍
  - 書名
  - 発売日
  - 価格
  - 著者
  - 出版社
- 出版社
  - 出版社名
  - 住所
- 著者
  - 著者名
  - ペンネーム
- 管理者

作業用プロジェクトをrailsコマンドで生成しておく。

```rb
% rails new book_admin --skip-action-mailer --skip-action-mailbox --skip-action-text --skip-action-storage --skip-action-cable
```

## ActiveRecordでモデルを実装する

書籍モデルとその属性を定義するために、プロジェクトのルートフォルダでrails generateコマンドを実行する。

```rb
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
```rb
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

```rb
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

### データベース操作（CRUD）とActiveModelメソッドの対応関係

|動詞|ActiveRecordの対応メソッド|
|----|----|
|Create|Book.create, Book#save|
|Read|Book.find, Bool.all|
|Update|Book#save, Book#update_attributes|
|Delete|Book#delete, Book#destroy|

### データの登録：create()

前提となるデータをコンソールから登録する。

```rb
{project_root} % rails console

Loading development environment (Rails 7.0.7.2)
irb(main):001* (1..5).each do |i|
irb(main):002*   Book.create(
irb(main):003*     name: "Book #{i}",
irb(main):004*     published_on: Time.parse("20230902").ago(i.months),
irb(main):005*     price: (i * 1000),
irb(main):006*   )
irb(main):007> end
```

#### データの参照: find(id)

`id: 1`のBookを参照する。  
存在しない場合は`ActiveRecord::RecordNotFound`が発生する。

```rb
irb(main):008> Book.find(1)
  Book Load (0.4ms)  SELECT "books".* FROM "books" WHERE "books"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
=> 略
```

#### データの参照: find_by(key: value)

name: `Book 3`を参照する。  
存在しない場合は`nil`が返る。

```rb
irb(main):009> Book.find_by(name: "Book 3")
  Book Load (0.3ms)  SELECT "books".* FROM "books" WHERE "books"."name" = ? LIMIT ?  [["name", "Book 3"], ["LIMIT", 1]]
=> 略
```

#### データの参照： where(criteria, value)

条件を与えて複数件取得する。

```rb
irb(main):014> Book.where("price > ?", 3000)
  Book Load (0.3ms)  SELECT "books".* FROM "books" WHERE (price > 3000)
=> 
[#<Book:0x000000010b7aba50
  id: 4,
  name: "Book 4",
  published_on: Tue, 02 May 2023,
  price: 4000,
  created_at: Sat, 02 Sep 2023 05:27:31.986142000 UTC +00:00,
  updated_at: Sat, 02 Sep 2023 05:27:31.986142000 UTC +00:00>,
 #<Book:0x000000010b7ab910
  id: 5,
  name: "Book 5",
  published_on: Sun, 02 Apr 2023,
  price: 5000,
  created_at: Sat, 02 Sep 2023 05:27:31.990736000 UTC +00:00,
  updated_at: Sat, 02 Sep 2023 05:27:31.990736000 UTC +00:00>]
```

この戻り値は`AcriveRecord::Relation`クラスのインスタンスで、検索結果を保持した配列風のオブジェクト。  
さらにwhereやorder, limitなどのメソッドを重ねることができる。

```rb
Book.where("price > ?", 3000).limit(2).order(:published_on)
  Book Load (0.3ms)  SELECT "books".* FROM "books" WHERE (price > 3000) ORDER BY "books"."published_on" ASC LIMIT ?  [["LIMIT", 2]]
=> 略
```

与えた条件に対してデータが存在しない場合は空のAcriveRecord::Relationインスタンスが返る。

```rb
irb(main):023> Book.where("price > ?", 10000)
  Book Load (0.4ms)  SELECT "books".* FROM "books" WHERE (price > 10000)
=> []
```

#### QueryInterfaceとSQLの対応

|AcriveRecordのメソッド|SQL|説明|
|----|----|----|
|select|SELECT句|引数なしだと seect * と同等|
|where|WHERE句||
|limit|LIMIT句|件数を指定|
|offset|OFFSET句/LIMIT句|上から数えた場合のオフセット。ページングなどで使う|
|order|ORDER BY句|降順を指定する場合は {モデル}.order("{列名} desc")|
|group|GROUP BY句||
|joins|INNER JOIN句||
|left_outer_join|LEFT OUTER JOIN句||
|includes|-|関連先のモデルを、参照元の情報を元にして先読み取得する|
|not|WHERE句|WHEREの否定条件|

#### QueryInterfaceを使ったSQLの発行

AcriveRecord::Relationは、QueryInterfaceのメソッド呼び出しを通してActiveRecord::RelationがどのようなSQLを発行するか、という情報だけをもつ。  
実際にSQLの実行結果が必要になるまでDBアクセスは発生しない。

- ActiveRecordのQueryInterfaceが呼ばれるとAcriveRecord::Relationインスタンスが生成される
- QUeryInterfaceのメソッドチェーンによって、どんなSQLを発行するかがAcriveRecord::Relationインスタンスに溜まる
- データが必要になったらSQLを発行し、データを取得する

これにより以下のメリットがある
- 複雑な条件を指定したい時に可読性を高く保てる
- 必要以上にクエリが実行されてしまうことを防ぐためにある

to_aメソッドを使えば即時に実行できる。

#### AcriveRecord::Relationの結果

配列と同様のアクセスのためのインターフェースを持つ。SQLの実行結果のデータを普通の配列と同じような感覚で扱うことができる。

#### モデルにscopeを定義する

よく利用する検索条件に名前をつけてひとまとめにできる。  

**app/model/book.rb**

```rb
class Book < ApplicationRecord
  # 高価な本だけを取得する
  scope :costly, -> {where("price > ?", 3000)}
  # タイトルをLIKE検索する
  scope :written_about, ->(theme) {where("name like ?", "%#{theme}%")}
end
```

rails consoleコマンド
```rb
irb(main):002> Book.costly
  Book Load (0.3ms)  SELECT "books".* FROM "books" WHERE (price > 3000)
=> 略
```

これにより、
- 繰り返し利用するクエリの再利用性が上がる
- クエリに名前をつけることで可読性を上げる

Scopeをメソッドチェーンで呼び出すこともできる。

```rb
irb(main):002> Book.costly.written_about('ruby')
  Book Load (0.3ms)  SELECT "books".* FROM "books" WHERE (price > 10000) AND (name like '%ruby%')
=> 略
```

#### scopeのはまりポイント：条件にnilになる値を入れない

```rb
class Book < ApplicationRecord
  # scopeの中にQueryInterfaceを記載
  scope :costly, ->(price) {where('price = ?', price)}
  # scopeの中にfind_byを記載。find_byの結果がnilになり、検索条件なし＝全取得になる例
  scope :costly_nilable, ->(price) {find_by(price: price)}
end
```

```rb
# where条件不一致のため0件
irb(main):001> Book.costly(10)
  Book Load (0.2ms)  SELECT "books".* FROM "books" WHERE (price = 10)
=> []

# find_by条件不一致=nilになり、scopeの検索条件なし＝全取得になる
irb(main):002> Book.costly_nilable(10)
  Book Load (0.2ms)  SELECT "books".* FROM "books" WHERE "books"."price" = ? LIMIT ?  [["price", 10], ["LIMIT", 1]]
  Book Load (0.2ms)  SELECT "books".* FROM "books"
=> 
[#<Book:0x0000000107618688
  id: 1,
  name: "Book 1",
  published_on: Wed, 02 Aug 2023,
  price: 1000,
  created_at: Sat, 02 Sep 2023 05:27:31.956591000 UTC +00:00,
  updated_at: Sat, 02 Sep 2023 05:27:31.956591000 UTC +00:00>,
 #<Book:0x0000000104a71408
  id: 2,
  name: "Book 2",
  published_on: Sun, 02 Jul 2023,
  price: 2000,
  created_at: Sat, 02 Sep 2023 05:27:31.970860000 UTC +00:00,
  updated_at: Sat, 02 Sep 2023 05:27:31.970860000 UTC +00:00>,
  略
```

#### default scope

デフォルトで特定のScopeが適用された状態にすることができる。

```rb
# 発売日の降順で並び替える
default_scope -> {order("puhlished_on desc")}
```

そのモデルの全ての操作に影響を与えるため、意図しない挙動をすることがある。  
`Book.unscoped.where(...)`のようにdefault scopeを使わないこともできるが、暗黙的になってしまうため利用には注意が必要。

## リレーション

出版社モデルと著者モデルをBookモデルに関連付けする。  
モデルの作成をする。

```rb
% rails g model Publisher name:string address:text
% rails g model Author name:string penname:string        
% rails db:migrate
```

### リレーションの作成

モデル同士にリレーションを張るために、マイグレーションファイルを作成する。

```rb
% rails generate migration AddPublisherIdToBooks publisher:references
```

**db/migrate/{日時}_add_publisher_id_to_books.rb**
```rb
class AddPublisherIdToBooks < ActiveRecord::Migration[7.0]
  def change
    add_reference :books, :publisher, null: false, foreign_key: true
  end
end
```

booksに対する外部キー参照とnot null制約がついている。

SQLite3で動作するように、カラムの追加とnot null制約を別々にする。

**db/migrate/{日時}_add_publisher_id_to_books.rb**
```rb
class AddPublisherIdToBooks < ActiveRecord::Migration[7.0]
  def change
    add_reference :books, :publisher, foreign_key: true
    change_column :books, :publisher_id, :integer, null: false
  end
end
```

```rb
# データを削除してからマイグレーションファイルを適用する
% rails db:reset
% rails db:migrate
```

外部キーを張るマイグレーションファイルを実行するだけで、必要な列・制約・INDEXが追加されている。

```shell
sqlite> .schema books
CREATE TABLE IF NOT EXISTS "books" (
  "id" integer NOT NULL PRIMARY KEY,
  "name" varchar DEFAULT NULL,
  "published_on" date DEFAULT NULL,
  "price" integer DEFAULT NULL,
  "created_at" datetime(6) NOT NULL,
  "updated_at" datetime(6) NOT NULL,
  # 追加された列と制約
  "publisher_id" integer NOT NULL,
  CONSTRAINT "fk_rails_d7ae2b039e" FOREIGN KEY ("publisher_id") REFERENCES "publishers" ("id")
);
# 追加されたインデックス
CREATE INDEX "index_books_on_publisher_id" ON "books" ("publisher_id");
```

ソース上ではPublisher:Bookを1:Nにするために、**has_many**と**belongs_to**クラスメソッドを利用する。  

|関係|クラスメソッド|例|
|----|----|----|
|1⇨N|has_many|出版社から見た書籍|
|N⇨1|belongs_to|書籍から見た出版社|
|1⇨1|has_one|個人から見たマイナンバー|

**app/model/publisher.rb**
```rb
class Publisher < ApplicationRecord
  # Publisher:Bookを1:Nにする。Booksから外部参照される
  has_many :books
end
```

**app/model/book.rb**
```rb
class Book < ApplicationRecord
  # scopeの中にQueryInterfaceを記載
  scope :costly, ->(price) {where('price = ?', price)}
  # scopeの中にfind_byを記載。find_byの結果がnilになり、検索条件なし＝全取得になる例
  scope :costly_nilable, ->(price) {find_by(price: price)}
  # タイトルをLIKE検索する
  scope :written_about, ->(theme) {where("name like ?", "%#{theme}%")}

  # Publisher:Bookを1:他にする。Publisherに外部参照する
  belongs_to :publisher
end
```

1:Nのレコードを足す。

```rb
% rails c

# 出版社レコードの登録
irb(main):001> publisher = Publisher.create(name: "Gihyo inc.", address: "Ichigaya",)
# 書籍1の登録
irb(main):004> publisher.books << Book.create(name: "Book 1", published_on: Time.current, price: 1000)
# 書籍2の登録
irb(main):005> publisher.books << Book.create(name: "Book 2", published_on: Time.current, price: 2000)
# 全参照
irb(main):006> publisher.books.to_a
=> 
[#<Book:0x000000010b61d990
  id: 1,
  name: "Book 1",
  published_on: Sun, 03 Sep 2023,
  price: 1000,
  created_at: Sun, 03 Sep 2023 05:13:06.538340000 UTC +00:00,
  updated_at: Sun, 03 Sep 2023 05:13:06.538340000 UTC +00:00,
  publisher_id: 1>,
 #<Book:0x000000010b8ba518
  id: 2,
  name: "Book 2",
  published_on: Sun, 03 Sep 2023,
  price: 2000,
  created_at: Sun, 03 Sep 2023 05:13:24.940248000 UTC +00:00,
  updated_at: Sun, 03 Sep 2023 05:13:24.940248000 UTC +00:00,
  publisher_id: 1>]
# IDで参照
irb(main):007> publisher.books.find(1)
  Book Load (0.7ms)  SELECT "books".* FROM "books" WHERE "books"."publisher_id" = ? AND "books"."id" = ? LIMIT ?  [["publisher_id", 1], ["id", 1], ["LIMIT", 1]]
=> 
#<Book:0x000000010b9d0f10
 id: 1,
 name: "Book 1",
 published_on: Sun, 03 Sep 2023,
 price: 1000,
 created_at: Sun, 03 Sep 2023 05:13:06.538340000 UTC +00:00,
 updated_at: Sun, 03 Sep 2023 05:13:06.538340000 UTC +00:00,
 publisher_id: 1>
```

### 多対多のリレーション

書籍：著者の例。共著となることがあるため。

モデルの作成
```
# book, authorに対して外部参照を持つ中間モデルを生成するマイグレーションファイルを生成
% rails g model BookAuthor book:references author:references
# マイグレーションを適用
% rails db:migrate
```

ソース側に多対多の関係付けをする。

**app/model/book.rb**
```rb
class Book < ApplicationRecord
  略

  # (多:多) BookAuthorを中間モデルにする
  has_many :book_authors
  # (多:多) 中間モデルを使って、Book:AuthorをN：Nにする。
  has_many :authors, through: :book_authors
end
```

**app/model/author.rb**
```rb
class Author < ApplicationRecord
  # (多:多) BookAuthorを中間モデルにする
  has_many :book_authors
  # (多:多) 中間モデルを使って、Book:AuthorをN：Nにする。
  has_many :books, through: :book_authors
end
```

N：Nのレコードを足す。
```rb
% rails c

# 著者の登録
irb(main):001> mats = Author.create(name: "松本", penname:"mats")
irb(main):003> dhh = Author.create(name: "David Heinemeier Hansson", penname: "DHH")

# 著者(松本)に書籍ID:1を関連付ける
irb(main):004> mats.books << Book.find(1)
  # 中間テーブルbook_authorsに書籍ID:1、著者ID:1が登録される
  BookAuthor Create (0.7ms)  INSERT INTO "book_authors" ("book_id", "author_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["book_id", 1], ["author_id", 1], ["created_at", "2023-09-03 05:52:10.913004"], ["updated_at", "2023-09-03 05:52:10.913004"]]

# 著者(松本)に書籍ID:2を関連付ける
irb(main):005> mats.books << Book.find(2)
  # 中間テーブルbook_authorsに書籍ID:2、著者ID:1が登録される
  BookAuthor Create (0.8ms)  INSERT INTO "book_authors" ("book_id", "author_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["book_id", 2], ["author_id", 1], ["created_at", "2023-09-03 05:52:36.257550"], ["updated_at", "2023-09-03 05:52:36.257550"]]
# 著者の書籍情報をオブジェクト参照せずにDBデータを引き直す
irb(main):007> mats.reload.books.count

# 書籍ID:1を変数に保持
irb(main):008> book1 = Book.find(1)
# 著者(DHH)に書籍ID:1を関連付ける
irb(main):009> book1.authors << dhh
# (中間テーブルbook_authorsに書籍ID:1、著者ID:2が登録される)

# DBから情報を引き直して、書籍ID:1の著者を参照する
irb(main):010> book1.reload.authors.pluck(:name)
=> ["松本", "David Heinemeier Hansson"]
```

## モデルのデータ更新

createメソッドは値の設定やDB保存を一括処理する。
```rb
% rails console

irb(main):001* Book.create(
irb(main):002*   name: "RailsBook",
irb(main):003*   published_on: Time.parse("20230903").ago(2.months),
irb(main):005*   price: 4000,
irb(main):006*   publisher: Publisher.find(1),
irb(main):007> )
```

1行ずつ書くこともできる。
```rb
% rails console

irb(main):001> book = Book.new
irb(main):002> book.name = 'JavascriptBook'
irb(main):005> book.published_on = Time.current()
irb(main):006> book.price = 1500
irb(main):009> book.publisher = Publisher.find(1)
irb(main):010> book.save
```

既存のデータを更新する時は、find()でデータを取得し、フィールドに代入してsaveを呼ぶ。  
既存のデータの削除はレコードに対してdelete, destroyを呼ぶ。

### モデルのバリデーション

バリデーションヘルパーという仕組みでルールをモデルに持たせる。

**app/model/book.rb**
```rb
class Book < ApplicationRecord
  略

  #（バリデーション）名前は必ず存在する
  validates :name, presence: true
  #（バリデーション）名前は最大25文字
  validates :name, length: { maximun: 25 }
  #（バリデーション）価格は0円以上
  validates :price, numericality: { greater_than_or_equal_to: 0 }
end
```

バリデーション違反のデータを登録するとfalseが返る。

```rb
% rails c

irb(main):001> book = Book.new
irb(main):003> book.price = 1000
irb(main):004> book.name = 'a' * 30
irb(main):006> book.publisher = Publisher.find(1)
irb(main):007> book.save
=> false
```

#### バリデーション違反時の挙動

バリデーション違反になった原因がmodel.errorsに保持されている。  
model.errors.full_messagesで読みやすい形で表示できる。

```rb
# (続き)
irb(main):008> book.errors
=> #<ActiveModel::Errors [#<ActiveModel::Error attribute=name, type=too_long, options={:count=>25}>]>
irb(main):009> book.errors.full_messages
=> ["Name is too long (maximum is 25 characters)"]
```

通常のsaveの呼び出しではバリデーション違反をしても例外にならないが、`!`をつけると違反時に例外を起こすことができる。
- `create`, `save`, `update`：違反時に例外にならない
- `create!`, `save!`, `update!`：違反時に例外を発生させる

例外をrescueしてから処理をする場合、そうでない場合で使い分けできる。

#### さまざまなバリデーションヘルパー

Rails組み込みのバリデーション。  
https://railsguides.jp/active_record_validations.html

|バリデーション|内容|
|----|----|
|validates_associated|関連先のレコードがvalidである|
|confirmation|確認フィールドと内容が一致すること。emalなど|
|exclusion|特定の値が含まれていないこと|
|format|特定のフォーマットを満たすこと|
|inclusion|特定の値が含まれていること|
|length|最長、最短など特定の長さを満たす|
|numericality|数値であること。オプションで、ゼロ以上であること、偶数・奇数かなどを満たすこと|
|presence|値が空ではない（空文字・nil・空白のみ）こと|
|absence|値が空である（空文字・nil・空白のみ）こと|
|uniqueness|値が一意であること。scopeオプションで一意性の範囲を指定できる。|

#### カスタムバリデーション

validateブロックを使う方法が簡単。

**app/model/book.rb**
```rb
class Book < ApplicationRecord
  略

  #（バリデーション）カスタムバリデーション。名前にexericseを含むと特定のメッセージを持ったエラーを追加する。
  validate do |book|
    if book.name.include?("exercise")
      book.errors[:name] << "I don't like exercise."
    end
  end
end
```

## コールバックによる制御

特定の処理に引っ掛けて別の処理を呼ぶことをコールバックと呼ぶ。  
ActiveRecordでは、レコード作成から保存までの間のさまざまな箇所で任意の処理を差し込める。  

これにより以下のメリットがある。
- 前処理・後処理などを宣言的に書ける
- 保存後に必ず行う処理がある時に、実装漏れを防ぐことができる

### 基本的な使い方

例1：書籍の名前を保存する前に以下の処理をする。

> 名前に`Cat`が含まれていたら`lovely Cat`に置き換える

**app/model/book.rb**
```rb
class Book < ApplicationRecord
  略

  #（コールバック）バリデーション前に自動実行するコールバック。Catをlovely Catに置き換える。
  before_validation :make_cat_lovely

  def make_cat_lovely
    self.name = self.name.gsub(/Cat/) do |matched|
      "lovely #{matched}"
    end
  end
end
```

例2：書籍を削除した時にログ出力する

**app/model/book.rb**
```rb
class Book < ApplicationRecord
  略

  #（コールバック）モデル削除時に書籍の情報を出力する
  after_destroy do
    Rails.logger.info "Book is deleted: #{self.attributes}"
  end
end
```

### コールバックポイント

`タイミング`+`処理`で表されるコールバックポイントが用意されている。

タイミング
- before_
- around_
- after_

処理
- validation
- save
- create
- update
- destory

その他
- after_initialize: ActiveRecord(::Base)を継承したモデルがインスタンス化したタイミング
- after_find: find系のメソッド（first, last, find, find_by）によってインスタンス化したタイミング

#### コールバックを起動する条件

オプションを渡してコールバックを起動する条件を定義することもできる。

**app/model/book.rb**
```rb
class Book < ApplicationRecord
  略

  #（コールバック）高価な書籍が削除されたら確認を促す。
  after_destory :if => :high_price? do
    Rails.logger.warn "高価な書籍が削除された。確認してください。: #{self.attributes}"
  end
  
  def high_price?
    price >= 500
  end
end
```

#### コールバックが実行されない操作

特に`delete`や`update_xxxx`ではコールバックを起こさないことに気をつけること。

- decrement(_counter)
- delete(_all)
- increment(_counter)
- toggle
- touch
- update_column(s)
- update_all
- update_counter

## ActiveRecord::Enum

準備として、書籍モデルに販売状況を表す属性sales_statusを追加する。

```shell
% rails g migration AddStatusToBooks sales_status:integer
% rails db:migrate
```

BookモデルにEnumを定義する。

```rb
class Book < ApplicationRecord
  # 販売状況を表す列挙型。
  enum sales_status: {
    reservation: 0, # 予約受付
    now_on_sale: 1, # 販売中
    end_of_print: 2, # 販売終了
  }

  略
}
```

### Enumの値を設定する

ActiveModelのインスタンスにEnumの値を設定する。  
数値、文字列、Enumのシンボルいずれでも参照できる。  
コード上ではわかりやすいシンボルで指定しつつ、ActiveRecordはDBの定義に合わせて保存できる。

また、定義していない値を設定しようとすると、ArgumentErrorが発生する。  
事前準備していない値を保存できないようになっている。

```rb
% rails c

irb(main):001> book = Book.new
irb(main):002> book.name = "enum test"
# 数値でアクセス
irb(main):003> book.sales_status = 0
irb(main):004> book.sales_status
=> "now_on_sale"
# 文字列でアクセス
irb(main):003> book.sales_status = "reservation"
irb(main):004> book.sales_status
=> "reservation"
# シンボルでアクセス
irb(main):003> book.sales_status = :end_of_print
irb(main):004> book.sales_status
=> "end_of_print"
```

### Enumの値を確認する

```rb
% rails c

irb(main):001> book = Book.new
# 設定の有無を確認する。設定があればtrueを返す。nilならfalse
irb(main):002> book.sales_status?
=> false
irb(main):003> book.sales_status = 2
# 属性にアクセスするとEnum文字列を返す
irb(main):004> book.sales_status
=> "end_of_print"
# ?付きでその値かどうかを返す
irb(main):005> book.reservation?
=> false
# !付きでその値に設定する
irb(main):006> book.now_on_sale!
irb(main):007> book.sales_status
=> "now_on_sale"

# DB保存前の値を確認する
irb(main):008> book.sales_status_before_type_cast
=> 1
# Bookクラスのstaticメソッドにアクセスすると、全てのEnumを取得できる
irb(main):009> Book.sales_statuses
=> {"reservation"=>0, "now_on_sale"=>1, "end_of_print"=>2}
```

### Enumを使うと導入できるScope

クラスメソッドとしてEnum名のScopeと、否定＋Enum名のScopeが追加される。
特定の値を持つ/持たないモデルに絞り込みをすることができる。

```rb
# 販売中のモデルを抽出
irb(main):010> Book.now_on_sale
# 販売中以外のモデルを抽出
irb(main):011> Book.not_now_on_sale
```

### enumerize

ActiveRecord::Enumより以前からあり、より高機能なEnumを提供するgem。  
https://github.com/brainspec/enumerize

## コントローラー

### ルーティングの設定

**GETメソッド**で`/books/:id`というパターンにマッチするパスへアクセスした時に、Booksコントローラーのshowアクションを実行する。  
同様にDELETEメソッドでdestroyアクションを実行する。

config/routes.rb
```rb
Rails.application.routes.draw do
  get "/books/:id" => "books#show"
  delete "/books/:id" => "books#destroy"
end

```

### コントローラーの作成

```shell
% rails g controller books
```

app/controllers/books_controller.rb
```rb
class BooksController < ApplicationController
  # 検証しやすくするため、CRLF対策を無効にする
  protect_from_forgery except: [:destroy]

  def show
    # paramsでリクエストパラメーターにアクセスする
    @id = params[:id]
    @book = Book.find(@id)

    # フォーマットに対応するレスポンスを定義する
    respond_to do |format|
      format.html
      format.json
    end
  end

  def destroy
    @book = Book.find(params[:id])
    @book.destroy
    respond_to do |format|
      format.html { redirect_to "/" }
      format.json { head :no_content }
    end
  end
end
```

### コントローラーとフック

以下のように、共通処理を切り出してフックとすることができる。  
各アクション実行前にset_bookメソッドを呼び出す。

```rb
class BooksController < ApplicationController
  protect_from_forgery except: [:destroy]
  before_action :set_book, only: [:show, :destroy]
  
  def show
    respond_to do |format|
      format.html
      format.json
    end
  end

  def destroy
    @book.destroy
    respond_to do |format|
      format.html { redirect_to "/" }
      format.json { head :no_content }
    end
  end

  private

  def set_book
    @book = Book.find(param[:id])
  end
end

```

以下のフックが存在する。

|フック名|タイミング|
|----|----|
|before_action|Action実行前|
|after_action|Action実行後|
|around_action|Actionの前後|

`around_action`フックは**before相当の処理の後にyieldを使ってアクション側に処理を戻す**必要がある。

参考 yieldとは：https://qiita.com/taraka/items/487e1f00e91e94de1b13

```rb
class BooksController < ApplicationController
  protect_from_forgery except: [:destroy]
  before_action :set_book, only: [:show, :destroy]
  around_action :action_logger, obly: [:destroy]

  略

  def action_logger
    logger.info "around_before"
    yield
    logger.info "around_after"
  end
end

```

### フックのスキップ

フックをスキップするためのクラスメソッドが用意されている。  
継承したクラスにおいて、親クラスで定義したフックを適用したくないアクションがある場合などに使う。

|クラスメソッド名|スキップするフック|
|----|----|
|skip_before_action|Action実行前のフックをスキップする|
|skip_after_action|Action実行後のフックをスキップする|
|skip_around_action|Actionの前後のフックをスキップする|

親クラス
```rb
class ApplicationController < ActionController::Base
  # Action実行前にログインを要求する
  before_action :require_login
  def require_login
    # ログインとリダイレクト処理
  end
end
```

子クラス
```rb
class LoginController < ApplicationController
  skip_before_action :require_login, only: [:new, :create]
end
```

## ルーティング

routes.rbにエンドポイントを個別に定義することもできるが、resources :publishersのように1行で定義できる。  
scaffoldで生成するアクションと、resourcesで定義できるルーティングを基本的なアプリケーションの振る舞いと捉え、要件に応じて追加や削除を検討すると良い。

config/routes.rb
```rb
Rails.application.routes.draw do
  get "/books/:id" => "books#show"
  delete "/books/:id" => "books#destroy"

  # publishersのエンドポイントを一括追加する
  resources :publishers
end
```

rails routesで追加されたエンドポイントを確認できる。
```shell
% rails routes
Prefix Verb   URI Pattern            Controller#Action
GET    /books/:id(.:format)          books#show
DELETE /books/:id(.:format)          books#destroy
                       publishers GET    /publishers(.:format)         publishers#index
POST   /publishers(.:format)         publishers#create
                    new_publisher GET    /publishers/new(.:format)     publishers#new
                   edit_publisher GET    /publishers/:id/edit(.:format)publishers#edit
                        publisher GET    /publishers/:id(.:format)     publishers#show
PATCH  /publishers/:id(.:format)     publishers#update
PUT    /publishers/:id(.:format)     publishers#update
DELETE /publishers/:id(.:format)     publishers#destroy
```

### ルーティングの拡張

複雑なルーティングの設定例。  
階層構造、単一リソース、複数リソースへのエンドポイントの追加。

config/routes.rb
```rb
Rails.application.routes.draw do
  get "/books/:id" => "books#show"
  delete "/books/:id" => "books#destroy"

  # publishers エンドポイントの追加
  resources :publishers do

    # publishers/:id/ 配下にbooksエンドポイントを追加する
    resources :books

    # member(単一リソース)に publishers/:id/detail を追加する
    member do
      get 'detail'
    end

    # collection(複数リソース)に publishers/search を追加する
    collection do
      get 'search'
    end

  end
end
```

### 単一リソースへのルーティング

resource（単数系）ヘルパーメソッド。  
アプリケーション上で1つのみ存在するリソースに対しRESTのルーティングをしたい場合。

例：ログインユーザーのプロファイルを参照するエンドポイント。

```sh
% rails g model User name:string password:string email:string
% rails g controller Profiles show edit update
% rails db:migrate
```

config/routes.rb
```rb
Rails.application.routes.draw do
  略
  resource :profile
end
```

```shell
% rails routes
略
new_profile GET    /profile/new(.:format)              profiles#new
edit_profile GET    /profile/edit(.:format)            profiles#edit
     profile GET    /profile(.:format)                 profiles#show
             PATCH  /profile(.:format)                 profiles#update
             PUT    /profile(.:format)                 profiles#update
             DELETE /profile(.:format)                 profiles#destroy
             POST   /profile(.:format)                 profiles#create
略
```

**resources**による指定は一覧表示のindexが追加されていたが、**resource**による指定では追加されない。  
また、ログインユーザーのプロファイルは必ず一意であるため **/profile/:id** など固有リソースを絞り込む必要がない。  

### :onlyによるアクションの指定

「表示と更新のみのアクションにしたい」といった場面で使える。  
resources, resourceどちらでも指定可能。

config/routes.rb
```rb
Rails.application.routes.draw do
  略
  resource :profile, only: %i{show edit update}
end
```

```shell
% bin/rails routes | grep profile
edit_profile GET   /profile/edit(.:format)            profiles#edit
     profile GET   /profile(.:format)                 profiles#show
             PATCH /profile(.:format)                 profiles#update
             PUT   /profile(.:format)                 profiles#update
```

## 例外処理

ユーザーに通知する例外処理はコントローラーが担当する。  

### 例外とステータスコードの紐付け

例外時に500ステータスコードを返すコントローラーの例。
```rb
class FooController < ApplicationController
  def index
    raise ArgumentError, 'some error.'
  end
end
```

代表的なApplicationController（コントローラーの基底クラス）に定義されている動作。
|ステータスコード|英語名|代表的な例外の種類|
|-----|----|-----|
|400|Bad Request|ActionController::BadRequest|
|404|Not Found|ActiveRecord::RecordNotFound, ActionController::RoutingError|
|405|Method Not Allowed|ActionController::MethodNotAllowed|
|422|Unprocessable Entity|ActiveRecord::RecordInvalidなど|
|500|Internal Server Error|DB接続障害など多くの例外|

### アプリケーション全体の振る舞いを定義する

Railsのコントローラーが特別扱いしている、前項までの例外とは別に、特定の例外に対する挙動を指定したい場合。  
rescue_fromというクラスメソッドを使う。

```rb
# コントローラーの基底クラス。
class ApplicationController < ActionController::Base
  # 例外LoginFailedが発生したらlogin_failedで処理する。
  rescue_from LoginFailed, with: :login_failed

  def login_failed
    render template: "shared/login_failed", status: 401
  end
end

# ログイン失敗を表す例外クラス。
class LoginFailed < StandardError
end
```

各アクションで例外をraiseすれば、共通のlogin_failedの処理へ移譲できる。
```rb
class LoginController < ApplicationController
  def create
    @user = User.where(name: parames[:name], password: params[:password]).find

    # リクエストパラメーターのnameとpasswordに一致するユーザーが存在しなければ例外をraiseする。
    raise LoginFailed unless @user
  end
end
```

以下のような用途で使える。
- 認証（ユーザーのログイン失敗によるアクセス制御）
- 認可（ユーザーの権限が不足している事によるアクセス制御）

### 不正なリクエストパラメーターを制限する

モデルの値を設定する時に、Rubyの**ハッシュを使って属性を一括設定する機能（MasAssignment）**の脆弱性を突いた攻撃への対策として`StrongParameters`という機能がある。  
MassAssignmentで利用しても良いhashのキーを許可リストとして定義することで、想定していないパラメーターを利用しないようにできる。  

例：mass assignmentを使った値の設定と更新
```rb
% rails c
irb(main):001> attr = {name: "Book1", price: 100, publisher_id: 1}
irb(main):002> book = Book.new
irb(main):003> book.update(attr)
```

同じことをコントローラーで記載した例。
```rb
class ProfilesController < ApplicationController
  def update
    # リクエストパラメーターをそのまま使って更新する例
    user = current_user
    user.update(params[:user])
  end
end
```

例えば攻撃者が**admin=true**というパラメーターをリクエストに加えて送信してきた場合に、そのまま管理権限を更新してしまう。  
これを、StrongParametersを使って**アプリケーションが想定していないパラメーターを利用しないように制限する**。

```rb
class ProfilesController < ApplicationController
  def update
    user = current_user
    user.update(user_params)
  end

  private

  # リクエストパラメーターを信用せず、明示的に許可したキーのみ使う。
  def user_params
    params.require(:user).permit(:name, :email)
  end
end
```

リクエストに以下の制限をつけることができる。
- userというキーが必要
- userにはname,emailというキーのみ受け付ける

#### リクエストパラメーターの制限を動的にする

例：管理者権限であるユーザーは自分のadminを変更できる(=リクエストにadminを含めて送る必要がある)、といった要件がある場合

```rb
class ProfilesController < ApplicationController
  略

  private

  def user_params
    if current_user.admin?
      params.require(:user).permit(:name, :email, :admin)
    else
      params.require(:user).permit(:name, :email)
    end
  end
end
```