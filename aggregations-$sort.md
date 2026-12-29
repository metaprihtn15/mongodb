---
date: 2026-12-29T209:00:00+07:00
title: "Aggregations $sort"
group: "MongoDB"
sorts: 12
terms: "database"
owner: Annisa Putri
description: "Cara mengurutkan document di MongoDB"
---

## General
Stage $sort mengurutkan semua document sesuai urutan yang ditentukan. Angka 1 untuk urut naik dan -1 untuk urut turun. Urutan stage berpengaruh karena tiap stage hanya mengolah document dari stage sebelumnya. Contohnya mengurutkan field accommodates dari yang terbesar.

## Attribute
- `$sort` : mengurutkan document
- `1` : urut naik
- `-1` : urut turun

## Example

###  code snipet 1
```js
db.listingsAndReviews.aggregate([
  {
    $sort: { "accommodates": -1 }
  },
  {
    $project: {
      "name": 1,
      "accommodates": 1
    }
  },
  {
    $limit: 5
  }
])
```

###  code snipet 2

```js
db.listingsAndReviews.aggregate([ { $sort: { "accommodates": 1 } } ])
```

###  code snipet 3

```js
db.listingsAndReviews.aggregate([ { $sort: { "name": 1 } } ])
```

###  code snipet 4

```js
db.listingsAndReviews.aggregate([ { $sort: { "bedrooms": -1 } }, { $limit: 3 } ])
```

###  code snipet 5

```js
db.listingsAndReviews.aggregate([ { $sort: { "accommodates": -1, "name": 1 } } ])
```

## Security and Privacy
Pastikan data yang diurutkan hanya ditampilkan kepada yang berhak.

## Technical Summary
$sort menerima nama field dengan nilai 1 atau -1.

## Spesifications
Dijalankan lewat mongosh.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Sesuai contoh |
| Node.js | Lewat driver MongoDB |

## Reference
- W3Schools. (n.d.). *MongoDB aggregation $sort*. https://www.w3schools.com/mongodb/mongodb_aggregations_sort.php
