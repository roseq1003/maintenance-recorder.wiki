構造はこんな感じ
---
```
maintenance_list = [
    {
        "id": 1,
        "device": "エアコン",
        "task": "フィルター清掃"
    },
    {
        "id": 2,
        "device": "洗濯機",
        "task": "洗濯槽清掃"
    }
]

```
```
maintenance_list
│
├─ 0番目の要素
│   └─ 辞書
│      ├─ id
│      ├─ device
│      └─ task
│
└─ 1番目の要素
    └─ 辞書
       ├─ id
       ├─ device
       └─ task
```

普通にPython記法で各値とりたいならこんな感じになる
```
maintenance_list[0]["device"]
```

でも、Jinja2ならこういう感じで取れる(こんかいのmaintenace_listをitemで回すとき)
```
{{ item.device }} ← Jinja
item["device"] ← Python
```



