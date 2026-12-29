---
date: 2026-12-29T09:00:00+07:00
title: "Aggregations $count"
group: "MongoDB"
sorts: 15
terms: "database"
owner: Annisa Putri
description: "Cara menghitung document di MongoDB"
---

## General
Stage $count menghitung jumlah document yang sampai ke tahap tersebut, lalu menyimpannya di field yang kita beri nama. Contohnya menghitung restoran dengan jenis masakan Chinese.

## Attribute
- `$count` : menghitung jumlah document
- `$match` : menyaring document sebelum dihitung

## Example

###  code snipet 1
```js
db.restaurants.aggregate([
  {
    $match: { "cuisine": "Chinese" }
  },
  {
    $count: "totalChinese"
  }
])
```

###  code snipet 2

```js
db.restaurants.aggregate([ { $count: "total" } ])
```

###  code snipet 3

```js
db.restaurants.aggregate([ { $match: { "cuisine": "Italian" } }, { $count: "totalItalian" } ])
```

###  code snipet 4

```js
db.restaurants.aggregate([ { $match: { "borough": "Queens" } }, { $count: "totalQueens" } ])
```

###  code snipet 5

```js
db.restaurants.aggregate([ { $group: { _id: "$cuisine" } }, { $count: "totalCuisine" } ])
```

## Security and Privacy
Hasil hitungan tetap bisa bersifat sensitif, jadi atur hak aksesnya.

## Technical Summary
$count menghasilkan satu document berisi jumlah hitungan.

## Spesifications
Dijalankan lewat mongosh.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Sesuai contoh |
| Node.js | Lewat driver MongoDB |

## Reference
- W3Schools. (n.d.). *MongoDB aggregation $count*. https://www.w3schools.com/mongodb/mongodb_aggregations_count.php
