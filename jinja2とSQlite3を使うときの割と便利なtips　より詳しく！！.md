# `with database() as db` と `yield` の仕組み

`with database() as db:` は見た目だけ見ると、

```python
db = database()
```

のように「関数の戻り値を `db` に入れている」ように見える。

ただし、`@contextmanager` が付いた関数では少し違う。

---

## 1. 一番大事なこと

次のコードでは、

```python
@contextmanager
def database():
    connection = sqlite3.connect(DB_PATH)

    try:
        with connection:
            yield connection
    finally:
        connection.close()
```

呼び出し側が

```python
with database() as db:
    db.execute(...)
```

となっている。

ここで `db` に入るのは、

```python
yield connection
```

の右側にある `connection`。

つまり対応関係は、

```text
yield connection
      ↓
with database() as db:
                   ↑
```

ということ。

---

## 2. `as db` の名前は自由

`db` という名前である必要はない。

例えば、

```python
with database() as connection:
    ...
```

でも、

```python
with database() as db:
    ...
```

でも、

```python
with database() as conn:
    ...
```

でも動く。

極端に言えば、

```python
with database() as hoge:
    ...
```

でもよい。

`database()` 関数の中の変数名と、`as` の後ろの変数名を同じにする必要はない。

---

## 3. なぜ `connection` が渡されるのか

理由は単純で、

```python
yield connection
```

と書いているから。

例えば、

```python
from contextlib import contextmanager

@contextmanager
def test():
    yield 100
```

なら、

```python
with test() as x:
    print(x)
```

の `x` には `100` が入る。

同じように、

```python
@contextmanager
def test():
    yield "こんにちは"
```

なら、

```python
with test() as x:
    print(x)
```

の `x` には `"こんにちは"` が入る。

SQLiteだから `connection` が自動的に入るわけではない。

**`yield` した値が `as ○○` に入る。**

---

## 4. 普通の関数との違い

普通の関数では、

```python
def get_number():
    return 100

x = get_number()
```

とすると、

```python
return 100
```

の値が `x` に入る。

`@contextmanager` を使った場合は、

```python
@contextmanager
def get_number():
    yield 100

with get_number() as x:
    print(x)
```

となり、

```python
yield 100
```

の値が `x` に入る。

似ているが、`return` と `yield` には大きな違いがある。

---

## 5. `return` と `yield` の違い

`return` は、その時点で関数が終了する。

```python
def sample():
    print("前")
    return 100
    print("後")  # 実行されない
```

一方 `yield` は、

**一旦そこで処理を止めて、値を外に渡す。**

そして後で続きを再開できる。

```python
@contextmanager
def sample():
    print("前")
    yield 100
    print("後")
```

これを、

```python
with sample() as x:
    print(x)
```

とすると、

```text
前
100
後
```

となる。

流れは、

```text
sample()開始
↓
print("前")
↓
yield 100
↓
一旦停止
↓
100が as x に入る
↓
with の中を実行
↓
with が終わる
↓
yield の次から再開
↓
print("後")
```

となる。

---

## 6. `database()` では何が起きているか

このコードの場合、

```python
@contextmanager
def database():
    connection = sqlite3.connect(DB_PATH)

    try:
        with connection:
            yield connection
    finally:
        connection.close()
```

呼び出し側が、

```python
with database() as db:
    db.execute(...)
```

だとすると、流れは次の通り。

```text
1. database() を開始
2. sqlite3.connect() でDB接続を作る
3. with connection: に入る
4. yield connection まで進む
5. connection が db に渡される
6. with database() の中を実行する
7. with の中が終わる
8. yield の次から database() が再開する
9. 正常なら commit、例外なら rollback
10. finally で connection.close()
```

つまり、

```python
with database() as db:
```

は感覚的には、

```text
DBを準備して
↓
使える状態のconnectionをdbとして受け取って
↓
withの中で使って
↓
終わったら後片付けしてもらう
```

というもの。

---

## 7. 「with の中でだけ適用」という感覚

これはかなり近い。

```python
with database() as db:
    # この範囲でDBを使う
```

という範囲を作っているイメージ。

より正確には、

```text
withに入る
↓
準備処理
↓
withの中を実行
↓
withを抜ける
↓
後片付け処理
```

となる。

なので、

```python
with database() as db:
    ...
```

は、

**「このブロックの間だけ、安全にDB接続を借りる」**

と考えると分かりやすい。

---

## 8. `try` は `except` とセットとは限らない

`try` は、

```python
try:
    ...
except:
    ...
```

だけではない。

次のようにも使える。

```python
try:
    ...
finally:
    ...
```

`finally` は、

**成功しても、エラーになっても、必ず最後に実行する処理**

を書く場所。

例えば、

```python
try:
    print("処理開始")
    1 / 0
finally:
    print("後片付け")
```

なら、途中でエラーになっても、

```text
処理開始
後片付け
```

までは実行される。

その後、`ZeroDivisionError` 自体は外に伝わる。

つまり `finally` はエラーを処理するものではない。

**何が起きても後片付けだけはやるための仕組み。**

---

## 9. 今回 `finally` を使う理由

今回の、

```python
try:
    with connection:
        yield connection
finally:
    connection.close()
```

では、

```python
connection.close()
```

を絶対に実行したい。

例えば呼び出し側で、

```python
with database() as db:
    device = db.execute(...).fetchone()

    if device is None:
        raise HTTPException(status_code=404)
```

となったとしても、

```python
raise HTTPException(...)
```

で途中終了したあと、

```python
finally:
    connection.close()
```

が実行される。

だからDB接続を閉じ忘れない。

---

## 10. `with` が二重になっている

このコードには `with` が2種類ある。

### 呼び出し側

```python
with database() as db:
```

これは、自分で作った `database()` のコンテキストマネージャ。

主な役割は、

```text
DB接続を準備する
↓
呼び出し側へ渡す
↓
最後に接続を閉じる
```

### `database()` の中

```python
with connection:
```

これは `sqlite3.Connection` 自身が持つ仕組み。

主な役割は、

```text
正常終了 → commit
例外発生 → rollback
```

となる。

この2つは役割が違う。

---

## 11. 最終的なイメージ

```python
with database() as db:
    db.execute(...)
```

を頭の中では、

```text
database()を開始
↓
DBを開く
↓
yield connection
↓
そのconnectionをdbという名前で受け取る
↓
withの中でSQLを実行
↓
withを抜ける
↓
commit または rollback
↓
close
```

と読めばよい。

---

## 12. 一言でまとめると

```python
with database() as db:
```

は、

> `database()` が `yield` した値を `db` という名前で受け取り、withブロックが終わるまで使う。

という意味。

そして、

```python
yield connection
```

は、

> 「この `connection` を呼び出し側に一旦貸します。withの処理が終わったら、ここから続きを再開します。」

というイメージ。

`try/finally` は、

> 「途中で何が起きても、最後に `close()` だけは必ず実行する。」

ために使っている。
