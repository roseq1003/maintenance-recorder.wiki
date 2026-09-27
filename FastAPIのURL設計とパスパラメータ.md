# FastAPIのURL設計とパスパラメータ

このページでは、FastAPIでのURL設計について、

- `/devices`
- `/devices/new`
- `/devices/{device_id}`

の関係を中心に整理します。

---

## 1. 基本のURL構成

```text
/devices
→ 登録機器一覧

/devices/new
→ 機器登録画面

/devices/{device_id}
→ 特定の機器の詳細画面
```

すべて `/devices` 配下にまとめることで、

> 「機器に関係するURL」

であることが分かりやすくなります。

---

## 2. `/devices/{device_id}` とは？

```python
@app.get("/devices/{device_id}")
```

の `{device_id}` は、

> URLのその部分を値として受け取る場所

です。

例えば、

```text
GET /devices/3
```

が来ると、

```text
/devices/3
         ↑
         device_id として取得
```

となり、

```text
device_id = 3
```

として扱えます。

---

## 3. 関数の引数へ渡される

```python
@app.get("/devices/{device_id}")
def device_detail(
    request: Request,
    device_id: int
):
    ...
```

の場合、

```text
GET /devices/3
```

が来ると、イメージとしてはFastAPIが、

```python
device_detail(
    request=現在のリクエスト,
    device_id=3
)
```

のように関数を呼び出します。

---

## 4. `{device_id}` と `device_id: int` の違い

```text
{device_id}
→ URLから値を取り出す場所

device_id: int
→ 取り出した値を整数として扱う
```

流れは、

```text
/devices/3
    ↓
{device_id}
    ↓
"3"
    ↓
device_id: int
    ↓
3
```

というイメージです。

この `{device_id}` のようなものを、

> パスパラメータ（Path Parameter）

と呼びます。

---

## 5. 1つのルートで複数の機器を扱える

```python
@app.get("/devices/{device_id}")
```

という1つのルートで、

```text
/devices/1
/devices/2
/devices/3
/devices/100
```

などを処理できます。

それぞれ、

```text
/devices/1   → device_id = 1
/devices/2   → device_id = 2
/devices/100 → device_id = 100
```

となります。

---

## 6. SQLと組み合わせる

取得した `device_id` はSQL検索に使えます。

```python
cursor.execute("""
    SELECT
        id,
        name,
        manufacturer,
        model_number,
        location,
        purchase_date
    FROM devices
    WHERE id = ?
""", (
    device_id,
))
```

例えば、

```text
GET /devices/3
```

なら、

```text
device_id = 3
```

なので、概念的には、

```sql
SELECT ...
FROM devices
WHERE id = 3
```

という検索になります。

IDは1件を特定するための値なので、

```python
row = cursor.fetchone()
```

で1件取得します。

---

## 7. `/devices/new` と `/devices/{device_id}`

この2つがあるとします。

```python
@app.get("/devices/new")
```

```python
@app.get("/devices/{device_id}")
```

`{device_id}` は、

> `/devices/` の後ろにある1区間を受け取る場所

なので、URLの形だけ見ると、

```text
/devices/new
         ↑
         {device_id}
```

として、

```text
device_id = "new"
```

のように受け取れそうな形になっています。

---

## 8. `{device_id}` は最初から数字専用ではない

重要なのは、

```text
{device_id}
```

自体は最初から「数字専用」ではないことです。

数字として扱う指定は、

```python
device_id: int
```

です。

つまり、

```text
URLから値を取得
↓
device_id: int で整数として検証
```

という二段階です。

もし `"new"` を可変ルート側で受け取ろうとすると、

```text
"new"
↓
intへ変換
↓
変換できない
```

となります。

---

## 9. 固定ルートを先に書く

そのため、固定URLは可変URLより先に書いておくのが分かりやすく安全です。

```python
@app.get("/devices")
def device_list():
    ...


@app.get("/devices/new")
def device_new():
    ...


@app.post("/devices/new")
def create_device():
    ...


@app.get("/devices/{device_id}")
def device_detail(device_id: int):
    ...
```

考え方としては、

```text
固定URL
↓
先に判定

可変URL
↓
後で判定
```

です。

---

## 10. URLを完全に分けることもできる

例えば、

```text
/devices/new
/devices_list/{device_id}
```

のように分けることもできます。

技術的には問題ありません。

ただし、同じ「機器」に関するURLが、

```text
/devices
/devices_list
```

に分散するため、今回のアプリでは、

```text
/devices
/devices/new
/devices/{device_id}
```

とまとめる方が自然です。

---

## 11. `/devices` 配下にまとめるメリット

例えば、

```text
/devices
→ 機器一覧

/devices/new
→ 機器登録

/devices/3
→ ID=3の機器詳細
```

とすると、

URLを見ただけで、

> これは機器に関する処理

と分かります。

将来的にも、

```text
/devices/3/edit
→ 機器編集

/devices/3/maintenance
→ 機器3のメンテナンス一覧

/devices/3/maintenance/new
→ 機器3のメンテナンス設定追加
```

のように整理できます。

---

## 12. 企業システムでも使われる？

はい。

例えばWeb APIでは、

```text
/users/123
/orders/987
/products/42
```

のように、

```text
/resources/{id}
```

という形で特定データを表す構成は一般的です。

例えば、

```text
GET    /devices
→ 機器一覧

GET    /devices/3
→ ID=3の機器取得

POST   /devices
→ 新規機器登録

PUT    /devices/3
→ ID=3の機器更新

DELETE /devices/3
→ ID=3の機器削除
```

のような設計もよく使われます。

今回の、

```text
/devices/new
```

は、

> HTMLの登録フォーム画面を表示する

ために使っているURLです。

---

## 13. 今回のアプリでの基本形

```text
/
→ トップ画面

/devices
→ 登録機器一覧

/devices/new
→ 機器登録画面

/devices/{device_id}
→ 機器詳細画面
```

今後は、

```text
/devices/{device_id}/maintenance/new
```

などを追加して、

```text
devices
↓
maintenance_plans
↓
maintenance_records
```

というDBの親子関係をURLにも反映していく予定です。

---

## 14. まとめ

```text
{device_id}
→ URLの一部分をPython側へ渡すための場所
```

例えば、

```text
/devices/3
↓
device_id = 3
```

となります。

今回のURL設計は、

```text
/devices
→ 一覧

/devices/new
→ 登録

/devices/{device_id}
→ 詳細
```

という形で進めます。

同じ種類の機能を同じURL階層へまとめることで、機器関連の処理だと分かりやすくなります。
