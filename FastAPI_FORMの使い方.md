# FastAPIの引数・パスパラメータ・Formの仕組み

このページでは、次のようなFastAPIコードについて整理します。

```python
@app.post("/devices/{device_id}/maintenance/new")
def create_maintenance_plan(
    device_id: int,
    name: str = Form(...),
    description: str = Form(""),
    interval_value: int = Form(...),
    interval_unit: str = Form(...),
    priority: str = Form(...)
):
```

## 1. この関数は何をしている？

この関数は、

```text
POST /devices/{device_id}/maintenance/new
```

に送られてきたリクエストを受け取ります。

例えば、

```text
POST /devices/3/maintenance/new
```

が来た場合、URLの中から、

```text
device_id = 3
```

を取得します。

さらにフォームから、

```text
name
description
interval_value
interval_unit
priority
```

を取得します。

---

## 2. FastAPIが値の取得元を判断している

FastAPIは関数の引数を見て、

```text
これはURLから取る値か？
これはフォームから取る値か？
```

を判断します。

```python
device_id: int
```

は、

```python
@app.post("/devices/{device_id}/maintenance/new")
```

の `{device_id}` と名前が一致しているため、URLから取得されます。

一方、

```python
name: str = Form(...)
```

は `Form(...)` が付いているため、HTMLフォームから取得されます。

---

## 3. 実際のリクエストのイメージ

例えばブラウザから、

```text
POST /devices/3/maintenance/new
```

が送られ、フォームデータが、

```text
name=フィルター清掃
description=水洗い
interval_value=3
interval_unit=month
priority=中
```

だった場合、FastAPIは概念的には、

```python
create_maintenance_plan(
    device_id=3,
    name="フィルター清掃",
    description="水洗い",
    interval_value=3,
    interval_unit="month",
    priority="中"
)
```

のように関数を呼び出します。

---

## 4. `device_id: int` はURLから取る

```python
@app.post("/devices/{device_id}/maintenance/new")
```

と、

```python
device_id: int
```

は対応しています。

```text
/devices/3/maintenance/new
↓
device_id = 3
```

となります。

---

## 5. `Form(...)` はフォームから取る

HTML側が、

```html
<input type="text" name="name">
```

なら、FastAPI側で、

```python
name: str = Form(...)
```

と書けば、その値を受け取れます。

つまり、

```text
HTMLの name="name"
↓
FastAPIの name: str = Form(...)
```

という対応です。

---

## 6. `Form(...)` の `...` は何？

```python
name: str = Form(...)
```

の `...` は、

> 必須項目

という意味です。

つまり、`name` が送られてこなければエラーになります。

---

## 7. `Form("")` の `""` は何？

```python
description: str = Form("")
```

の `""` は、

> 値が送られてこなかったら空文字を使う

という意味です。

```text
description がない
↓
description = ""
```

となります。

---

## 8. デフォルト値として考える

`Form()` の中身は基本的に、

> 値がなかった場合のデフォルト値

として考えられます。

例えば、

```python
priority: str = Form("中")
```

なら、

```text
priority が送られてこなかった
↓
priority = "中"
```

となります。

整理すると、

```text
Form(...)
→ 必須

Form("")
→ なければ空文字

Form("中")
→ なければ "中"
```

です。

---

## 9. `...` は特別な値

`...` は文字列ではなく、Pythonの `Ellipsis` という特別な値です。

FastAPIではこれを、

```text
デフォルト値なし
↓
必須項目
```

として扱います。

---

## 10. 今回の関数を分解すると

```python
def create_maintenance_plan(
    device_id: int,
    name: str = Form(...),
    description: str = Form(""),
    interval_value: int = Form(...),
    interval_unit: str = Form(...),
    priority: str = Form(...)
):
```

は、

```text
device_id
→ URLから取得

name
→ フォームから取得・必須

description
→ フォームから取得・任意

interval_value
→ フォームから取得・必須

interval_unit
→ フォームから取得・必須

priority
→ フォームから取得・必須
```

という意味です。

---

## 11. 最終整理

```text
URLの {device_id}
↓
device_id: int

HTMLの name="name"
↓
name: str = Form(...)

HTMLの name="description"
↓
description: str = Form("")
```

そして、

```text
Form(...)
→ 必須

Form("")
→ 任意、なければ空文字

Form("中")
→ 任意、なければ "中"
```

です。

FastAPIが、

> URLとフォームデータを解析して、関数の引数へ自動で値を入れてくれる

と考えると理解しやすいです。
