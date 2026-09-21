# Maintenance App

設備・機器などのメンテナンス情報を管理するためのWebアプリ。

FastAPI / SQLite / Jinja2 を使いながら、Webアプリがどのような仕組みで動いているのかを理解することを目的として開発している。

単に完成したコードを作るのではなく、

* なぜこの処理が必要なのか
* ブラウザ・FastAPI・データベースがどうつながっているのか
* データがどのような流れで画面に表示されるのか

を確認しながら、少しずつ機能を追加していく。

---

## プロジェクトの進め方

このプロジェクトでは、一気に多くの機能を追加するのではなく、

1. 小さな機能を追加する
2. コードの意味を確認する
3. 実際に動かす
4. データの流れを理解する
5. 次の機能へ進む

という流れで開発する。

最終的にコードを書けるだけではなく、

「この処理はなぜ必要なのか」

を自分で説明できる状態を目指す。

---

# 現在の構成

現在はおおよそ以下の構成。

```text
project/
│
├─ main.py
├─ maintenance.db
│
├─ templates/
│   └─ index.html
│
└─ static/
    ├─ CSS
    └─ JavaScript
```

使用している主な技術は以下。

* Python
* FastAPI
* SQLite
* Jinja2
* HTML
* CSS
* JavaScript

---

# 今までにやったこと

## 1. FastAPIアプリの作成

FastAPIを使ってWebアプリを起動できる状態を作成した。

```python
app = FastAPI()
```

また、

```python
@app.get("/")
```

を使って、トップページ `/` にアクセスされたときの処理を作成した。

これによって、

```text
ブラウザ
    ↓
FastAPI
    ↓
Pythonの処理
```

という基本的なWebアプリの流れを作った。

---

## 2. HTMLテンプレートの利用

Jinja2を使って、

```text
templates/index.html
```

をFastAPIから表示できるようにした。

これによって、Python側で取得したデータをHTMLへ渡して表示できるようになった。

---

## 3. staticファイルの利用

FastAPIの `StaticFiles` を使って、

```text
static/
```

フォルダを公開できるようにした。

これによってHTMLから、

* CSS
* JavaScript
* 画像など

を読み込める構成を作った。

---

## 4. SQLiteデータベースとの接続

Python標準の `sqlite3` を使い、

```text
maintenance.db
```

へ接続できるようにした。

FastAPIからSQLiteのデータを取得できる状態になっている。

---

## 5. maintenanceテーブルからデータ取得

現在は `maintenance` テーブルから、

```text
id
date
device
task
location
priority
```

を取得している。

SQLとしては、

```sql
SELECT
    id,
    date,
    device,
    task,
    location,
    priority
FROM maintenance
```

を実行している。

---

## 6. DBのデータをPythonで扱える形へ変換

SQLiteから取得したデータはタプル形式なので、

```python
(1, "2026-09-20", "PC-01", "点検", "1F", "高")
```

のような状態になっている。

それをPython側で、

```python
{
    "id": 1,
    "date": "2026-09-20",
    "device": "PC-01",
    "task": "点検",
    "location": "1F",
    "priority": "高"
}
```

のような辞書へ変換している。

これによってJinja2側でも、

```html
{{ item.device }}
{{ item.task }}
{{ item.priority }}
```

のように意味の分かりやすい形で扱えるようにした。

---

## 7. 登録データ件数の取得

取得したメンテナンスデータについて、

```python
len(maintenance_list)
```

を使って登録件数を取得している。

この値もJinja2へ渡して、画面上で件数を表示できるようにしている。

---

# 現在できていること

現在のアプリでは、

```text
maintenance.db
        ↓
SQLite
        ↓
FastAPI / Python
        ↓
maintenance_list
        ↓
Jinja2
        ↓
index.html
        ↓
ブラウザ
```

というデータの流れができている。

つまり現在は、

**データベースに登録済みのメンテナンス情報をWeb画面に表示する**

ところまで実装できている。

現時点では、CRUDでいうところの主に

```text
Read
```

の部分。

CRUDとは、

```text
Create  登録
Read    表示
Update  更新
Delete  削除
```

の4つの基本操作のこと。

現在はこのうち、

```text
Read
```

を実装している段階。

---

# 現在理解している・確認している内容

このプロジェクトを通して、現在は以下の流れを確認している。

### FastAPI

URLへアクセスされたときに、どのPython処理を実行するかを決める。

```python
@app.get("/")
```

---

### SQLite

アプリで使用するデータを保存する。

```text
maintenance.db
```

---

### Python

SQLiteからデータを取得し、HTMLで扱いやすい形へ加工する。

---

### Jinja2

Pythonから渡されたデータをHTMLへ埋め込む。

---

### HTML

ユーザーが実際に見る画面を作る。

---

### CSS / JavaScript

画面のデザインや操作を担当する。

---

# 次にやること

ここからは、現在の「一覧表示」機能をベースにして少しずつ機能を追加する。

## STEP 1：現在の一覧表示を完全に理解する

まずは現在動いている、

```text
GET /
↓
DB接続
↓
SELECT
↓
fetchall()
↓
Pythonでデータ変換
↓
Jinja2へ渡す
↓
HTML表示
```

という流れを理解する。

特に、

```python
@app.get("/")
```

```python
sqlite3.connect()
```

```python
cursor.execute()
```

```python
cursor.fetchall()
```

```python
TemplateResponse()
```

の役割を説明できる状態にする。

---

## STEP 2：新規登録機能

次にメンテナンス情報を画面から登録できるようにする。

イメージとしては、

```text
入力フォーム
    ↓
POST
    ↓
FastAPI
    ↓
INSERT
    ↓
SQLite
```

という流れ。

ここで新しく、

* HTMLフォーム
* POST
* Formデータ
* SQLのINSERT

を学ぶ。

CRUDでは、

```text
Create
```

にあたる。

---

## STEP 3：詳細表示

一覧に表示されているデータについて、

```text
/maintenance/1
/maintenance/2
```

のようなURLを使い、1件の詳細情報を表示できるようにする。

ここでは、

* URLパラメータ
* IDによるデータ検索
* SQLのWHERE

などを学ぶ。

例：

```sql
SELECT *
FROM maintenance
WHERE id = ?
```

---

## STEP 4：編集機能

登録済みのメンテナンス情報を変更できるようにする。

流れとしては、

```text
一覧
↓
編集ボタン
↓
編集画面
↓
変更
↓
UPDATE
↓
SQLite
```

となる。

CRUDでは、

```text
Update
```

にあたる。

---

## STEP 5：削除機能

登録済みデータを削除できるようにする。

SQLでは、

```sql
DELETE FROM maintenance
WHERE id = ?
```

のような処理を使う。

CRUDでは、

```text
Delete
```

にあたる。

ここまでできると、

```text
Create
Read
Update
Delete
```

が一通りそろう。

---

# CRUD完成後にやりたいこと

基本的なCRUDが理解できたら、次の改善を行う。

## 入力チェック

例えば、

* 日付が入力されているか
* deviceが空欄ではないか
* priorityが正しい値か

などをチェックする。

---

## 並び替え

現在は単純に全件取得しているため、

```sql
ORDER BY date
```

などを使って日付順に表示できるようにする。

---

## 絞り込み・検索

例えば、

```text
設備名
場所
優先度
日付
```

などで検索できるようにする。

SQLでは、

```sql
WHERE
```

を使う。

---

## 優先度による表示変更

例えば、

```text
高 → 目立たせる
中 → 通常
低 → 控えめ
```

など、priorityによってCSSを変更する。

DBのデータとフロント側の表示を組み合わせる練習にもなる。

---

## DB処理の整理

現在は `home()` の中に、

```text
DB接続
SQL
データ加工
HTML表示
```

がすべて入っている。

最初は処理の流れが分かりやすいのでこの形で進める。

仕組みを理解したあとで、

```text
DB操作
画面処理
データ処理
```

などに分割して、コードを整理する。

---

## DBパスの改善

現在は、

```python
sqlite3.connect("maintenance.db")
```

としている。

今後は、

```python
DB_PATH = BASE_DIR / "maintenance.db"
```

として、

```python
sqlite3.connect(DB_PATH)
```

のように変更する。

これによってFastAPIを起動する場所が変わっても、正しいDBを参照しやすくなる。

---

# 将来的に検討すること

基本機能を理解したあとで、必要に応じて以下も試す。

* SQLAlchemyなどのORM
* FastAPIのRouterによるファイル分割
* Pydanticによるデータ検証
* Bootstrapなどを使ったUI改善
* ログイン機能
* ユーザー管理
* API化
* JavaScriptからFastAPI APIを呼び出す構成
* テストコード
* Docker
* 本番環境へのデプロイ

ただし、これらは現在すぐに導入せず、

**まずSQLite・SQL・FastAPI・HTTPの基本的な仕組みを理解してから進む。**

---

# 現在地

現在の進捗をまとめると、

```text
[完了] FastAPI起動
[完了] HTML表示
[完了] CSS / JavaScriptを読み込める構成
[完了] SQLite接続
[完了] maintenanceテーブルからSELECT
[完了] DBデータをPythonへ取得
[完了] Jinja2へデータを渡す
[完了] maintenance一覧表示
[完了] 登録件数表示

[次]   現在の処理の理解を固める
[次]   新規登録フォーム
[次]   POST処理
[次]   INSERT
[予定] 詳細表示
[予定] 編集 / UPDATE
[予定] 削除 / DELETE
[予定] 検索・絞り込み
[予定] バリデーション
[予定] コード整理
```

---

# このプロジェクトで一番重視すること

このプロジェクトでは、機能を早く増やすことよりも、

```text
ブラウザで操作する
↓
どんなHTTPリクエストが飛ぶのか
↓
FastAPIのどこが動くのか
↓
Pythonが何をするのか
↓
どんなSQLが実行されるのか
↓
SQLiteのデータがどう変わるのか
↓
その結果をどうHTMLへ返すのか
```

という一連の流れを理解することを優先する。

最終的にはコードを見たときに、

**「これは何をしているコードか」だけではなく「なぜこの処理が必要なのか」まで説明できる状態**

を目標とする。
