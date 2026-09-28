# `database()` と `sqlite3.Row` の意味

このプロジェクトでは、SQLite を扱うために次のような `database()` を使っている。

```python
@contextmanager
def database():
    """処理ごとに接続し、成功時は確定、例外時は取り消して必ず接続を閉じる。"""
    connection = sqlite3.connect(DB_PATH)
    connection.row_factory = sqlite3.Row

    try:
        with connection:
            yield connection
    finally:
        connection.close()
```

## 1. `database()` を作る理由

目的は、DB接続まわりの処理を毎回書かなくてよくすること。

以前は各処理で、

```python
connection = sqlite3.connect(DB_PATH)
cursor = connection.cursor()

# SQLを実行

connection.commit()
connection.close()
```

のような処理を何度も書く必要があった。

`database()` を使えば、

```python
with database() as connection:
    connection.execute(...)
```

だけで済む。

### `with connection:` が担当すること

```python
with connection:
```

は接続を閉じるためのものではなく、主にトランザクションを管理する。

- 正常終了した場合 → `commit`
- 例外が発生した場合 → `rollback`

接続自体は閉じないので、最後に

```python
finally:
    connection.close()
```

を使って必ず接続を閉じている。

つまり役割は次のようになる。

| 処理 | 役割 |
|---|---|
| `sqlite3.connect()` | DBへ接続する |
| `with connection:` | `commit` / `rollback` を管理する |
| `yield connection` | 呼び出し側へDB接続を渡す |
| `finally:` | 成功・失敗に関係なく最後に実行する |
| `connection.close()` | DB接続を閉じる |

---

## 2. `connection.row_factory = sqlite3.Row` の意味

こっちはDB接続管理とは別の機能。

```python
connection.row_factory = sqlite3.Row
```

を設定すると、SQLの取得結果を列番号だけでなく、列名でも扱えるようになる。

通常のSQLiteでは、例えば

```python
row = connection.execute("""
    SELECT id, name, manufacturer
    FROM devices
""").fetchone()
```

の結果は、イメージとして

```python
(1, "エアコン", "ダイキン")
```

のようなタプルになる。

そのため、

```python
row[0]
row[1]
row[2]
```

のように列番号で取り出すことになる。

`sqlite3.Row` を設定すると、

```python
row["id"]
row["name"]
row["manufacturer"]
```

のように列名でもアクセスできる。

---

## 3. 一番大きいメリット：辞書への詰め直しが不要になる

以前は、DBから取得した結果をJinja2で扱いやすくするために、わざわざ辞書へ変換していた。

```python
rows = cursor.fetchall()

maintenance_list = []

for row in rows:
    maintenance_list.append({
        "id": row[0],
        "date": row[1],
        "device": row[2],
        "task": row[3],
        "location": row[4],
        "priority": row[5]
    })
```

この処理は、

1. DBから行を取得する
2. 空のリストを作る
3. 1行ずつループする
4. `row[0]` などを辞書へ詰め直す
5. `append()` する

ということをしている。

`sqlite3.Row` を使えば、この変換作業が不要になる。

```python
maintenance_list = connection.execute("""
    SELECT id, date, device, task, location, priority
    FROM maintenance
""").fetchall()
```

これだけでよい。

Jinja2側でも、そのまま

```html
{{ maintenance.id }}
{{ maintenance.date }}
{{ maintenance.device }}
```

のように参照できる。

つまり、

```python
maintenance_list.append({
    ...
})
```

のような「DBの結果を辞書に作り直すコード」を消せるのが大きなメリット。

---

## 4. `device` の場合も同じ

以前は、

```python
device = {
    "id": row[0],
    "name": row[1],
    "manufacturer": row[2],
    "model_number": row[3],
    "location": row[4],
    "purchase_date": row[5]
}
```

のように辞書を作っていた。

今は、

```python
device = connection.execute("""
    SELECT id, name, manufacturer, model_number, location, purchase_date
    FROM devices
    WHERE id = ?
""", (device_id,)).fetchone()
```

だけでよい。

そしてそのまま、

```python
context={"device": device}
```

としてJinja2へ渡せる。

HTMLでは、

```html
{{ device.id }}
{{ device.name }}
{{ device.manufacturer }}
```

のように扱える。

---

## 5. まとめ

今回の変更には、大きく2つの目的がある。

### `database()`

DB接続まわりの後始末をまとめる。

- 接続する
- 正常時は `commit`
- 例外時は `rollback`
- 最後は必ず `close`

これを毎回手書きしなくてよくなる。

### `sqlite3.Row`

DBから取得した結果を扱いやすくする。

- `row[0]` ではなく列名で扱える
- Jinja2へそのまま渡せる
- 辞書への詰め直しが不要になる

特にこのプロジェクトでは、

```python
maintenance_list.append({
    ...
})
```

のような処理を丸ごと消せるのが分かりやすいメリット。

一言でまとめると、

> `database()` は「DBの接続・後始末をまとめるもの」、`sqlite3.Row` は「取得したデータをわざわざ辞書へ作り直さなくてよくするもの」。
