# HTMLフォーム → FastAPI → SQLite のデータの流れ

このページでは、HTMLフォームに入力した値が、FastAPIを経由してSQLiteへ保存されるまでの流れを整理します。

## 1. 全体像

```text
<input name="date">
        ↓
POST /maintenance/new
        ↓
date: str = Form(...)
        ↓
Python変数 date
        ↓
SQLiteへINSERT
```

---

## 2. HTML側の入力欄

```html
<input type="date" name="date" required>
```

意味は次の通りです。

```text
input
→ 入力欄

type="date"
→ 日付入力欄

name="date"
→ POSTするときに date という名前で送る

required
→ 必須入力
```

特に重要なのは、

```html
name="date"
```

です。

この名前がFastAPI側の受け取り名と対応します。

---

## 3. formタグで送信方法と送信先を決める

```html
<form method="post" action="/maintenance/new">
```

これは、

```text
method="post"
→ POSTで送る

action="/maintenance/new"
→ /maintenance/new に送る
```

という意味です。

つまり、

```text
フォームの入力内容を
POST /maintenance/new
として送信する
```

という指定です。

---

## 4. FastAPI側で受け取る

FastAPI側では、

```python
@app.post("/maintenance/new")
def create_maintenance(
    date: str = Form(...)
):
    ...
```

のように受け取ります。

対応関係は、

```text
HTML
name="date"

        ↓ POST

FastAPI
date: str = Form(...)
```

です。

---

## 5. `date: str = Form(...)` の意味

```python
date: str = Form(...)
```

を分解すると、

```text
date
→ Pythonの変数名

str
→ 文字列として扱う

Form(...)
→ HTMLフォームから値を受け取る

...
→ 必須
```

となります。

つまり、

> HTMLフォームから `date` という値を必須で受け取り、文字列としてPython変数 `date` に入れる

という意味です。

---

## 6. Python変数になる

ユーザーが、

```text
2026-10-01
```

を入力して送信すると、FastAPI側では概念的に、

```python
date = "2026-10-01"
```

のような状態になります。

---

## 7. SQLiteへINSERTする

受け取ったPython変数をSQLへ渡します。

```python
cursor.execute("""
    INSERT INTO maintenance (
        date
    )
    VALUES (?)
""", (
    date,
))
```

これで、

```text
Python変数 date
        ↓
SQLの ?
        ↓
SQLiteへ保存
```

となります。

---

## 8. 複数項目の場合

HTML側：

```html
<form method="post" action="/maintenance/new">

    <input type="date" name="date">
    <input type="text" name="device">
    <input type="text" name="task">
    <input type="text" name="location">

    <select name="priority">
        <option value="低">低</option>
        <option value="中">中</option>
        <option value="高">高</option>
    </select>

    <button type="submit">登録する</button>

</form>
```

FastAPI側：

```python
@app.post("/maintenance/new")
def create_maintenance(
    date: str = Form(...),
    device: str = Form(...),
    task: str = Form(...),
    location: str = Form(...),
    priority: str = Form(...)
):
    ...
```

対応関係は、

```text
name="date"       → date: str = Form(...)
name="device"     → device: str = Form(...)
name="task"       → task: str = Form(...)
name="location"   → location: str = Form(...)
name="priority"   → priority: str = Form(...)
```

です。

---

## 9. SQLiteへまとめて保存

```python
cursor.execute("""
    INSERT INTO maintenance (
        date,
        device,
        task,
        location,
        priority
    )
    VALUES (?, ?, ?, ?, ?)
""", (
    date,
    device,
    task,
    location,
    priority
))
```

SQLの `?` とPython変数は順番に対応します。

```text
1つ目の ? → date
2つ目の ? → device
3つ目の ? → task
4つ目の ? → location
5つ目の ? → priority
```

---

## 10. 一連の流れ

```text
HTMLフォーム
│
├─ name="date"
├─ name="device"
├─ name="task"
├─ name="location"
└─ name="priority"
        ↓
「登録する」をクリック
        ↓
POST /maintenance/new
        ↓
@app.post("/maintenance/new")
        ↓
Form(...) で受け取る
        ↓
Python変数
│
├─ date
├─ device
├─ task
├─ location
└─ priority
        ↓
INSERT INTO maintenance
        ↓
SQLite
```

---

## 11. 一番重要なポイント

HTMLとFastAPIをつないでいるのは、

```text
HTMLの name
```

と、

```text
FastAPIの引数名
```

です。

例えば、

```html
<input name="device">
```

なら、

```python
device: str = Form(...)
```

で受け取ります。

つまり、

```text
name="device"
        ↓
device: str = Form(...)
        ↓
Python変数 device
        ↓
SQLiteへINSERT
```

という流れです。
