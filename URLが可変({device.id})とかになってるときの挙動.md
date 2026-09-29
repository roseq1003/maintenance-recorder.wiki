# FastAPIで「URL → DB → Jinja2 → HTML」までの流れ

このコードでは、ブラウザから機器詳細ページへアクセスすると、

```text
URL
↓
FastAPIの関数
↓
SQLiteからデータ取得
↓
context に入れる
↓
Jinja2へ渡す
↓
HTMLに埋め込む
↓
ブラウザへ返す
```

という流れになっている。

## 1. ブラウザからURLへアクセスする

例えば、

```text
/devices/3
```

へアクセスしたとする。

すると FastAPI は、

```python
@app.get("/devices/{device_id}")
def device_detail(request: Request, device_id: int) -> HTMLResponse:
```

にマッチさせる。

`{device_id}` の部分には、URLの `3` が入る。

つまりイメージとして、

```python
device_id = 3
```

になる。

## 2. `device_id` を使ってDBを検索する

次に、

```python
cursor: sqlite3.Cursor = connection.execute("""
    SELECT id, name, manufacturer, model_number, location, purchase_date
    FROM devices
    WHERE id = ?
""", (device_id,))
```

を実行する。

今回 `device_id = 3` なら、イメージとしては、

```sql
SELECT id, name, manufacturer, model_number, location, purchase_date
FROM devices
WHERE id = 3
```

という検索をしている。

`connection.execute(...)` の戻り値は `sqlite3.Cursor`。

この Cursor は、

> SELECTした結果を読み取るための窓口

になる。

## 3. `fetchone()` で1件取り出す

```python
device: Optional[sqlite3.Row] = cursor.fetchone()
```

で、検索結果から1行だけ取り出す。

もし機器が見つかれば、`device` は `sqlite3.Row` になる。

イメージとしては、

```text
device
├─ id = 3
├─ name = "エアコン"
├─ manufacturer = "ダイキン"
├─ model_number = "ABC-123"
├─ location = "事務所"
└─ purchase_date = "2025-01-01"
```

のような1件分のデータ。

`connection.row_factory = sqlite3.Row` を設定しているため、

```python
device["id"]
device["name"]
```

のように列名でアクセスできる。

Jinja2でも、

```html
{{ device.id }}
{{ device.name }}
```

のように使える。

## 4. 見つからなければ404

```python
if device is None:
    raise HTTPException(status_code=404, detail="機器が見つかりません")
```

`fetchone()` は、対象データが存在しない場合 `None` を返す。

そのため、

```python
device is None
```

なら処理を終了して404を返す。

ここを通過した後は、

```text
device は必ず sqlite3.Row
```

と考えられる。

## 5. メンテナンス項目も取得する

次に、

```python
cursor = connection.execute("""
    SELECT id, device_id, name, description, interval_value, interval_unit, priority
    FROM maintenance_plans
    WHERE device_id = ?
    ORDER BY id
""", (device_id,))
```

で、その機器に紐づいているメンテナンス項目を取得する。

今回は複数件ある可能性があるため、

```python
maintenance_plans: list[sqlite3.Row] = cursor.fetchall()
```

とする。

`fetchall()` は全行をリストで返す。

イメージとしては、

```python
[
    Row(...),
    Row(...),
    Row(...)
]
```

という形。

つまり、

```text
device
= 1件の機器データ
= sqlite3.Row

maintenance_plans
= 複数のメンテナンス項目
= list[sqlite3.Row]
```

という違い。

## 6. Python側のデータをJinja2へ渡す

最後に、

```python
return templates.TemplateResponse(
    request=request,
    name="device_detail.html",
    context={
        "device": device,
        "maintenance_plans": maintenance_plans
    }
)
```

とする。

ここで重要なのが、

```python
context={
    "device": device,
    "maintenance_plans": maintenance_plans
}
```

の部分。

これは、

> Python側の変数を、HTML側で使える名前として渡している

という意味。

対応関係は、

```text
Python側の device
↓
context の "device"
↓
Jinja2側の device
```

となる。

つまり、

```python
context={"device": device}
```

と書けば、HTMLで、

```html
{{ device }}
```

という名前が使える。

## 7. Jinja2で列を取り出す

HTML側では、

```html
<tr>
    <td>{{ device.id }}</td>
    <td>
        <a href="/devices/{{ device.id }}">{{ device.name }}</a>
    </td>
    <td>{{ device.manufacturer }}</td>
    <td>{{ device.model_number }}</td>
    <td>{{ device.location }}</td>
    <td>{{ device.purchase_date }}</td>
</tr>
```

のように書ける。

例えば、

```text
device.id = 3
device.name = "エアコン"
```

なら、

```html
<a href="/devices/{{ device.id }}">{{ device.name }}</a>
```

は最終的に、

```html
<a href="/devices/3">エアコン</a>
```

になる。

つまり Jinja2 は、

```html
{{ ... }}
```

の部分をPythonから渡された値に置き換えている。

## 8. `maintenance_plans` は複数件なのでループする

`maintenance_plans` は、

```python
list[sqlite3.Row]
```

なので、HTMLでは通常、

```html
{% for plan in maintenance_plans %}
    {{ plan.name }}
{% endfor %}
```

のようにループして使う。

イメージとして、

```python
maintenance_plans = [
    Row(name="フィルタ交換"),
    Row(name="内部清掃"),
    Row(name="動作確認"),
]
```

なら、

```html
{% for plan in maintenance_plans %}
    {{ plan.name }}
{% endfor %}
```

で3件を順番に表示できる。

## 9. 全体の流れ

今回の `/devices/3` なら、全体はこうなる。

```text
ブラウザ
/devices/3
    ↓

FastAPI
@app.get("/devices/{device_id}")
    ↓

device_id = 3
    ↓

SQLite
SELECT ...
FROM devices
WHERE id = 3
    ↓

fetchone()
    ↓

device = sqlite3.Row
    ↓

SQLite
SELECT ...
FROM maintenance_plans
WHERE device_id = 3
    ↓

fetchall()
    ↓

maintenance_plans = list[sqlite3.Row]
    ↓

context={
    "device": device,
    "maintenance_plans": maintenance_plans
}
    ↓

device_detail.html
    ↓

Jinja2

{{ device.id }}
{{ device.name }}

{% for plan in maintenance_plans %}
    {{ plan.name }}
{% endfor %}
    ↓

完成したHTML
    ↓

ブラウザへ返す
```

## 10. 一言でまとめると

この流れは、

> **URLからIDを受け取って、そのIDでDBを検索し、取得したデータをcontext経由でJinja2へ渡し、HTMLに埋め込んでブラウザへ返している。**

ということ。

特に、

```python
context={"device": device}
```

が、

```html
{{ device.id }}
{{ device.name }}
```

へつながる橋渡しになっている。
