---
date: 2026-12-29T09:00:00+07:00
title: "Aggregations $addFields"
group: "MongoDB"
sorts: 14
terms: "database"
owner: Annisa Putri
description: "Cara menambah field pada aggregation di MongoDB"
---

## General
Stage $addFields menambahkan field baru ke document. Contohnya memakai database sample_restaurants, dengan field baru avgGrade yang berisi rata-rata grades.score tiap restoran.

## Attribute
- `$addFields` : menambah field baru
- `$avg` : menghitung rata-rata

## Example

###  code snipet 1
```js
db.restaurants.aggregate([
  {
    $addFields: {
      avgGrade: { $avg: "$grades.score" }
    }
  },
  {
    $project: {
      "name": 1,
      "avgGrade": 1
    }
  },
  {
    $limit: 5
  }
])
```

###  code snipet 2

```js
db.restaurants.aggregate([ { $addFields: { maxGrade: { $max: "$grades.score" } } } ])
```

###  code snipet 3

```js
db.restaurants.aggregate([ { $addFields: { minGrade: { $min: "$grades.score" } } } ])
```

###  code snipet 4

```js
db.restaurants.aggregate([ { $addFields: { totalScore: { $sum: "$grades.score" } } } ])
```

###  code snipet 5

```js
db.restaurants.aggregate([ { $addFields: { status: "checked" } }, { $limit: 3 } ])
```

## Security and Privacy
Pastikan field tambahan tidak membuka informasi sensitif.

## Technical Summary
$addFields menambah field pada hasil pipeline.

## Spesifications
Dijalankan lewat mongosh.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Sesuai contoh |
| Node.js | Lewat driver MongoDB |

## Reference
- W3Schools. (n.d.). *MongoDB aggregation $addFields*. https://www.w3schools.com/mongodb/mongodb_aggregations_addfields.php
