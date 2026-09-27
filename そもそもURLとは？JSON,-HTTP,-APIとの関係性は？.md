# URL・HTTP・API・JSONの関係まとめ

## 1. URLとは何か

Webアプリでは、ブラウザとFastAPIは別のプログラムです。

```text
ブラウザ
   ↓ HTTP
FastAPI
   ↓
SQLite
```

同じPythonプログラム内部なら `device_id = 3` のように変数で値を渡せますが、ブラウザからFastAPI内部の変数を直接読むことはできません。

そのため、外部から「どの機能・どのデータを対象にするのか」を指定するためにURLを使います。

---

## 2. URLは「住所」に近い

```text
http://localhost:8000/devices/3
```

は大きく分けると、

```text
http://localhost:8000
→ どのサーバーか

/devices/3
→ そのサーバーのどの対象・機能か
```

という構造です。

イメージとしては、

```text
localhost:8000
→ 建物の住所

/devices/3
→ 建物の中の窓口
```

です。

---

## 3. URLと変数の違い

```text
変数
→ 同じプログラム内部で値を扱うための名前

URL
→ 別プログラムから対象を指定するための識別子
```

例えば、

```python
@app.get("/devices/{device_id}")
def device_detail(device_id: int):
    ...
```

に対して、

```text
GET /devices/3
```

が来ると、

```text
device_id = 3
```

として扱えます。

---

## 4. URLだけでは「何をしたいか」は決まらない

例えば、

```text
/devices/3/maintenance-plans
```

だけでは、

- 見たい
- 登録したい
- 更新したい
- 削除したい

のどれかは分かりません。

そこでHTTPメソッドを組み合わせます。

```text
GET
POST
PUT
DELETE
```

---

## 5. URL + HTTPメソッドで意味が決まる

```text
GET /devices/3/maintenance-plans
→ 機器3のメンテナンス設定を取得する

POST /devices/3/maintenance-plans
→ 機器3に新しいメンテナンス設定を追加する
```

つまり、

```text
URL
→ どの対象か

HTTPメソッド
→ その対象に何をするか
```

です。

同じURLでも、

```python
@app.get("/devices/{device_id}/maintenance-plans")
```

と、

```python
@app.post("/devices/{device_id}/maintenance-plans")
```

は別の処理として定義できます。

---

## 6. 新規登録画面とPOST登録

例えば、

```text
GET /devices/3/maintenance-plans/new
```

は、

> 新規登録フォームを表示してください

という用途に使えます。

そのHTMLに、

```html
<form method="post" action="/devices/3/maintenance-plans">
```

と書いておけば、ユーザーが登録ボタンを押したとき、ブラウザが、

```text
POST /devices/3/maintenance-plans
```

を送ります。

流れは、

```text
GET /devices/3/maintenance-plans/new
↓
FastAPIが登録フォームHTMLを返す
↓
ユーザーが入力
↓
登録ボタンを押す
↓
ブラウザが POST /devices/3/maintenance-plans
↓
FastAPIがDBへINSERT
```

です。

---

## 7. Jinja2がPOSTしているわけではない

役割はこうです。

```text
Jinja2
→ HTMLを作る

ブラウザ
→ GET / POSTを送る

FastAPI
→ GET / POSTを受け取って処理する

SQLite
→ データを保存する
```

Jinja2は `<form method="post" ...>` を含むHTMLを作りますが、実際にPOSTするのはブラウザです。

---

## 8. APIとは何か

APIは、

> 別のプログラムから機能やデータを利用するための、決められた入口

と考えると分かりやすいです。

Web APIでは、

```text
URL
HTTPメソッド
送受信データ
```

などを組み合わせて通信します。

---

## 9. JSONはAPIそのものではない

JSONは、

> API通信でよく使われるデータ形式

です。

例えば、

```text
POST /devices/3/maintenance-plans
```

に、

```json
{
  "name": "フィルター清掃",
  "description": "フィルターを水洗い",
  "interval_value": 3,
  "interval_unit": "month",
  "priority": "中"
}
```

というJSONを送ることができます。

役割は、

```text
URL
→ どこに送る？

HTTPメソッド
→ 何をしたい？

JSON
→ 何を渡す？
```

です。

---

## 10. JSONだけでは通信先が決まらない

例えば、

```json
{
  "device_id": 3,
  "name": "フィルター清掃"
}
```

だけあっても、

> どのサーバーの、どの処理に渡すのか

は分かりません。

たとえると、

```text
URL
→ 宛先住所

POST
→ 用件

JSON
→ 荷物の中身
```

です。

---

## 11. 今回のアプリではフォームデータを使っている

現在のアプリではJSONではなくHTMLフォームを使っています。

```html
<form method="post" action="/devices/3/maintenance-plans">
    <input type="text" name="name">
</form>
```

FastAPI側では、

```python
name: str = Form(...)
```

で受け取ります。

つまり今は、

```text
ブラウザ
↓
フォームデータ
↓
FastAPI
```

という構成です。

API中心なら、

```text
別アプリ / JavaScript
↓
JSON
↓
FastAPI
```

という構成にもできます。

---

## 12. URLの階層は実際のフォルダ構造ではない

```text
/devices/3/maintenance-plans
```

と書いても、

```text
devices/
    3/
        maintenance-plans/
```

という実フォルダがあるわけではありません。

FastAPIにとっては、

```python
@app.get("/devices/{device_id}/maintenance-plans")
```

というルート定義があるだけです。

極端に言えば、

```python
@app.get("/banana/{device_id}")
```

と書けば、

```text
/banana/3
```

でも動きます。

---

## 13. URL階層そのものに親子関係はない

```text
/devices/3/maintenance-plans
```

は人間には、

> 機器3に属するメンテナンス設定

と読めます。

しかしFastAPIが自動的に親子関係を理解するわけではありません。

実際の親子関係は、例えばDBで、

```text
devices.id = 3
```

と、

```text
maintenance_plans.device_id = 3
```

を対応させて作ります。

つまり、

```text
URL上の親子関係
```

と、

```text
DB上の親子関係
```

は、開発者が対応させています。

---

## 14. それでもURL階層を揃える意味

一番大きいのは、

> 人間にもシステムにも整理しやすくするため

です。

例えば、

```text
/devices
/devices/1
/devices/2
/devices/3/maintenance-plans
```

なら、

> `/devices` 以下は機器関連

と分かります。

将来的にも、

```text
/devices/3/edit
/devices/3/maintenance-plans
/devices/3/maintenance-plans/new
```

のように整理できます。

---

## 15. URL階層は名前空間としても使える

例えば、

```text
/admin/*
```

だけ管理者限定にする、

```text
/api/*
```

だけAPI用にする、

```text
/devices/*
```

だけ機器関連としてまとめる、

といった設計がしやすくなります。

そのためURL階層は、単なる見た目ではなく、

> 論理的な名前空間

としても使えます。

---

## 16. URL・DB・Pythonの構造は別物

重要なのは、

```text
URL
≠ フォルダ構造

URL
≠ Python変数の構造

URL
≠ DB構造
```

ということです。

ただし、

```text
URL
≈ 外部から見たときの分かりやすい整理図
```

として設計します。

---

## 17. 今回のアプリでの例

```text
/devices
→ 機器一覧

/devices/new
→ 機器登録画面

/devices/3
→ ID=3の機器詳細

/devices/3/maintenance-plans
→ ID=3の機器に属するメンテナンス設定

/devices/3/maintenance-plans/new
→ ID=3の機器にメンテナンス設定を追加する画面
```

---

## 18. 最終整理

```text
どこに？
→ URL

何をする？
→ GET / POST / PUT / DELETE

何を渡す？
→ Form / JSON

誰が送る？
→ ブラウザや別アプリ

誰が受け取る？
→ FastAPI

どこに保存する？
→ SQLite
```

今回の重要ポイントは、

```text
URL
→ 外部から対象を指定するための名前・住所

HTTPメソッド
→ その対象に何をするか

JSON / Form
→ その処理に渡すデータ
```

です。

URLは実際のフォルダ構造ではなく、

> サーバーが外部へ公開する世界を整理するための論理的な住所

と考えると理解しやすくなります。
