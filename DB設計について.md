# Database Design

`maintenance-recorder` のデータベース設計メモです。

この設計では、以下の3階層でデータを管理します。

```text
機器
↓
その機器に必要なメンテナンス設定
↓
実際に行ったメンテナンス履歴
```

---

# 1. テーブル構成

```mermaid
erDiagram
    devices ||--o{ maintenance_plans : has
    maintenance_plans ||--o{ maintenance_records : has

    devices {
        INTEGER id PK
        TEXT name
        TEXT manufacturer
        TEXT model_number
        TEXT location
        TEXT purchase_date
    }

    maintenance_plans {
        INTEGER id PK
        INTEGER device_id FK
        TEXT name
        TEXT description
        INTEGER interval_value
        TEXT interval_unit
        TEXT priority
    }

    maintenance_records {
        INTEGER id PK
        INTEGER maintenance_plan_id FK
        TEXT performed_at
        REAL meter_value
        TEXT note
    }
```

---

# 2. 全体の関係

```text
devices
   1
   │
   └─── 多
maintenance_plans
   1
   │
   └─── 多
maintenance_records
```

意味としては、

```text
1台の機器
↓
複数のメンテナンス項目を持つ
↓
それぞれのメンテナンス項目に複数の実施履歴を持つ
```

という関係です。

---

# 3. devices

## 役割

実際に所有している機器・設備・車などを管理するテーブルです。

## カラム

| カラム名 | 型 | 必須 | 内容 |
|---|---|---:|---|
| id | INTEGER | ○ | 機器を識別するID |
| name | TEXT | ○ | 機器名 |
| manufacturer | TEXT |  | メーカー |
| model_number | TEXT |  | 型番 |
| location | TEXT |  | 設置場所 |
| purchase_date | TEXT |  | 購入日 |

## SQL案

```sql
CREATE TABLE devices (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    manufacturer TEXT,
    model_number TEXT,
    location TEXT,
    purchase_date TEXT
);
```

---

# 4. maintenance_plans

## 役割

各機器に対して、どんなメンテナンスをどのくらいの頻度で行うかを管理します。

| カラム名 | 型 | 必須 | 内容 |
|---|---|---:|---|
| id | INTEGER | ○ | メンテナンス設定ID |
| device_id | INTEGER | ○ | 対象機器のID |
| name | TEXT | ○ | メンテナンス項目名 |
| description | TEXT |  | 作業内容 |
| interval_value | INTEGER |  | 頻度の数値 |
| interval_unit | TEXT |  | 頻度の単位 |
| priority | TEXT |  | 重要度 |

頻度は以下のように表現します。

```text
3 month
5000 km
100 hour
10 count
```

## SQL案

```sql
CREATE TABLE maintenance_plans (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    device_id INTEGER NOT NULL,
    name TEXT NOT NULL,
    description TEXT,
    interval_value INTEGER,
    interval_unit TEXT,
    priority TEXT,
    FOREIGN KEY (device_id) REFERENCES devices(id)
);
```

---

# 5. maintenance_records

## 役割

実際に行ったメンテナンス履歴を保存します。

| カラム名 | 型 | 必須 | 内容 |
|---|---|---:|---|
| id | INTEGER | ○ | 実施履歴ID |
| maintenance_plan_id | INTEGER | ○ | 対象メンテナンス設定ID |
| performed_at | TEXT | ○ | 実施日 |
| meter_value | REAL |  | 距離・時間・回数など |
| note | TEXT |  | 備考 |

## SQL案

```sql
CREATE TABLE maintenance_records (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    maintenance_plan_id INTEGER NOT NULL,
    performed_at TEXT NOT NULL,
    meter_value REAL,
    note TEXT,
    FOREIGN KEY (maintenance_plan_id)
        REFERENCES maintenance_plans(id)
);
```

---

# 6. データ例

```text
devices
1 | エアコン | ダイキン | ABC-123 | リビング | 2024-05-01

maintenance_plans
1 | device_id=1 | フィルター清掃 | 3  | month | 中
2 | device_id=1 | 内部洗浄       | 12 | month | 高

maintenance_records
1 | plan_id=1 | 2026-03-01
2 | plan_id=1 | 2026-06-01
3 | plan_id=1 | 2026-09-01
4 | plan_id=2 | 2026-05-01
```

関係は、

```text
エアコン
│
├─ フィルター清掃
│  ├─ 2026-03-01
│  ├─ 2026-06-01
│  └─ 2026-09-01
│
└─ 内部洗浄
   └─ 2026-05-01
```

となります。

---

# 7. Web画面との対応

## 機器登録

```text
GET /devices/new
↓
機器登録画面
↓
POST /devices/new
↓
devices に INSERT
```

## メンテナンス設定登録

```text
GET /devices/{device_id}/maintenance/new
↓
メンテナンス設定画面
↓
POST
↓
maintenance_plans に INSERT
```

## 実施履歴登録

```text
GET /maintenance/{plan_id}/records/new
↓
実施履歴画面
↓
POST
↓
maintenance_records に INSERT
```

---

# 8. トップ画面の集計

登録機器数は `devices` テーブルを数えます。

```sql
SELECT COUNT(*) FROM devices;
```

将来的なメンテナンス予定は、

```text
maintenance_plans
+
maintenance_records
```

から、

```text
最終実施日 + メンテナンス頻度
```

を使って次回予定を求めます。

---

# 9. 現時点での設計方針

```text
devices
→ 物そのもの

maintenance_plans
→ その物に必要なメンテナンス設定

maintenance_records
→ 実際に行った作業履歴
```

これにより、

- 1台の機器に複数のメンテナンス項目を登録できる
- メンテナンス履歴を何件でも残せる
- 機器情報と作業履歴が混ざらない
- 将来の通知機能に使いやすい
- km / hour / count などにも拡張しやすい

という構造になります。

---

# 10. 今後検討する項目

- 次回予定日の自動計算
- `interval_unit` の選択肢
- km / hour / count の現在値の管理
- メンテナンス完了時の次回予定更新
- QRコードとの連携
- 通知方法
- 編集・削除機能
- 外部キー制約の有効化
- 日付・日時の扱い

まずは、

```text
devices
↓
maintenance_plans
↓
maintenance_records
```

の3階層を基本構造として実装します。
