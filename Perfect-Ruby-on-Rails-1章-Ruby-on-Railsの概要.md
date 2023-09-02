## Ruby開発環境

### Ruby

最新verは3.2.2。

### rbenv

Rubyのバージョン管理ツール。

導入：  
- rbenvのリポジトリーをgit clone
- rbenvのbinにPATHを通す
- ruby-buildをgit clone
- Rubyのインストール

```shell
% rbenv install {バージョン識別子}
```

### gem

Rubyで扱う配布用ライブラリ。gemコマンドでパッケージを管理できる。

railsのインストール
```shell
% gem install rails
```
`-v {バージョン名}`でバージョンを指定できる。未指定だとコマンド実行時の最新になる。

不要なパッケージのアンインストール
```shell
% gem uninstall {不要なパッケージ名}
```

### Rakeタスク

リリース作業などの定型処理をタスクとして定義しておける。タスクとして実行するタスクランナーをRakeコマンドと呼ぶ。

`Rakefile`
```rake
desc 'Hello, Rake Task'  # リストした時に表示される説明。
task :hello do  # task名。
  puts 'Hello, Rake!'
end
```

タスクのリスト表示
```shell
% rake -T
rake hello  # Hello, Rake Task
```

タスクの実行
```shell
% rake hello
Hello, Rake!
```

### bundleコマンド

bundlerコマンドは開発中のプロジェクトでどのgemパッケージを使っているかを明示する仕組みを提供する。
`Gemfile`にパッケージ名を記載する。`Gemfile.lock`にバージョンと依存関係を解決した結果を保存する。

- bundle install: Gemfile(.lock)に書かれているgemパッケージをインストールする
- bundle update {ライブラリ名}： インストール済みのgemパッケージを更新する
- bundle list： インストール済みのgemパッケージを一覧表示する
- bundle init： Gemfileを作成する
- bundle exec {コマンド名}: Bundlerでインストールされているgemパッケージを使用してコマンドを実行する

プロジェクト構成の流れ

1. bundle initで`Gemfile`を生成
2. `Gemfile`にgemパッケージを記載する
3. bundle installを実行
4. bundle exec {コマンド} でインストールしたgemパッケージを使ってコマンド実行する

パッケージ追加する場合は2.〜4.の流れ

## Railsの思想
David Heinemeier Hansson (DHH) 氏により、2004年デンマークで発表された。

- CoC(Convention over Configuration)
- DRY(Dont Repeat Yourself)
- REST(Representational State Transfer)
- 自動テスト

### CoC(Convention Over Configuration)

**設定より規約**。  

- DBテーブル名はモデルの複数形にする（モデルが`Employee`ならDBテーブル名は`Employees`）
- `/employees`というURLは社員一覧を表す
- 社員ID：1の社員情報のURLは`/employees/1`

以下のようなメリットを享受できる。

- コンポーネントの紐付け作業を省略できる
- 他のエンジニアとスムーズなコミュニケーションを取れる

### DRY(Dont Repeat Yourself)

**同じことを繰り返さない**。1つのことは1箇所だけに記述する。  
モデルが参照すべきカラム名を手動で定義する必要がない。  
変更が生じた際に何箇所もコードの変更をする必要がなくなる。

### REST(Representational State Transfer)

RESTfull API と同じ。
全てのリソースに一意となる識別子（URI）がある。  
URIを使ってリソースの操作をする。

### 自動テスト

Rubyやrailsは自動テストを重要視している。デフォルトのテスティングフレームワークはMinitest。他にはRSpecが選択肢としてある。

## Railsを始める

### プロジェクトを作成する

```shell
% rails new hello_rails
```

雛形となるファイルの生成、Bundlerによるgemパッケージのインストール、フロントエンド関連のnpmパッケージのインストールがされる。  
hello_railsディレクトリ以下にディレクトリが生成される。

- .ruby-version: rbenvで利用するRubyのバージョン
- Gemfile: このプロジエクトで利用するgemパッケージを定義したファイル
- Gemfile.lock: Gemfileの依存関係を解決した結果を保存したファイル
- app/: アプリケーションのソースを保持する
- bin/: 実行コマンドを保持する
- config/: 設定ファイルを保持する
- db/: DBに関する設定ファイルを保持する
- lib/: Rakeタスクなどアプリケーションから独立したコードを保持する
- public/: 静的コンテンツを配置する
- test/: テストコードを保持する

### サーバーを起動する

```shell
# デフォルトだとlocalhostの3000ポートで起動する。
# http://localhost:3000/
% rails s
```

### 開発をサポートするrailsコマンド

`rails -h`コマンドで利用可能なコマンドを確認できる。

- rails generate(g): テンプレート機能を使ってソースの雛形を作る
- rails console(c): 
- rails server(s): 開発用アプリサーバーを起動する
- rails test(t): 自動テストを実行する
- rails dbconsole(db): 設定ファイルの接続情報を使ってDBへ接続し、コンソールを起動する
- rails new: Railsアプリケーションを作成する

### generate scaffold コマンド

データの更新や削除などのテンプレートを一通り生成するscaffoldコマンド。  
例として、以下の**Taskモデル＝tasksテーブル**を生成する。

|列名|型|
|----|----|
|content|text|

```shell
{project_root} % rails generate scaffold task content:text
```

雛形となるファイルが多数生成される。以下はMVCと、DB定義に関するファイル。

- app/controllers/tasks_controller.tb: エンドポイント
- app/views/task/*.erb: ビュー
- app/models/task.rb: モデル
- db/migrate/{実行日時}_create_tasks.rb: DBマイグレーション用のファイル。create_tableメソッドが書かれている。

### DBの変更をmigrationファイルで管理する

scaffoldで作成されたmigrageファイルを使って、データベースに反映する。

```shell
# データベースを生成するRakeタスク
{project_root} % rails db:create
# db/migrate/配下のmigrationファイルをデータベースに反映するRakeタスク
{project_root} % rails db:migrate
# コンソールでDBの内容を確認する
{project_root} % rails dbconsole
# sqlliteが立ち上がる。.schemaコマンドでDDLを確認する
sqllite> .schema tasks
```

### migrationの実行管理

schema_migrationsというテーブルを参照し、migrationIDを確認する。実行されていないmigrationがあれば実行する仕組み。  
そのため2回目以降のdb:migrateコマンドの実行で、db/migrate/配下のmigrationファイルが複数回実行されることはない。  
実行履歴を確認するためには、db:migrate:statusを実行する

```shell

{project_root} % rails db:migrate:status

database: db/development.sqlite3

 Status   Migration ID    Migration Name
--------------------------------------------------
   up     20230902021804  Create tasks

# upが適用済み、downは未適応。
```

###　URL設計の確認

確認する方法は以下の2つ。

1. http://localhost:3000/rails/info/routes にアクセスする
2. railsタスク`routes`を実行する

ルーティングは`config/routes.rb`に定義されている。

```ruby
Rails.application.routes.draw do
  resources :tasks
  # Define your application routes per the DSL in https://guides.rubyonrails.org/routing.html

  # Defines the root path route ("/")
  # root "articles#index"
end
```

### scaffoldで生成されたコントローラーとルーティング

**app/controllers/task_controller.tb**
```ruby
class TasksController < ApplicationController
  before_action :set_task, only: %i[ show edit update destroy ]

  # GET /tasks or /tasks.json
  def index # ①
    @tasks = Task.all # ②
  end

  略
end

# ① アクション名indexでアクションを定義する
# ② @tasks変数にtasksテーブルのデータを全件読み込む
```
Viewの解決は、コントローラー名とアクション名からテンプレートが選択される。  
今回は`app/views/tasks/index.html.erb`が選択される。  
`erb`はRailsがデフォルトで利用するERBテンプレートエンジンを使うことを示している。

**app/views/tasks/index.html.erb**
```erb
<p style="color: green"><%= notice %></p>

<h1>Tasks</h1>

<div id="tasks">
  <% @tasks.each do |task| %>
    <%= render task %>
    <p>
      <%= link_to "Show this task", task %>
    </p>
  <% end %>
</div>

<%= link_to "New task", new_task_path %>
```

viewファイル側では、インスタンス変数`@tasks`のforeachを呼んでリスト表示している。  
link_to はaタグを出力するヘルパー関数。

### ルーティングのまとめ

ブラウザ  
→  
リクエスト（GET/tasks）  
→  
route  
config/routes.rb  
tasks#index  
→  
controller  
app/controller/tasks_controller.rb  
index  
→  
model  
app/models/task.rb  
Taskクラス  
→  
view  
app/view/tasks/index.html.erb  
→  
レスポンス  
テンプレートのレンダリング結果  
→  
ブラウザ