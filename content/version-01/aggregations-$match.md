---
date: 2026-12-29T09:00:00+07:00
title: "Aggregations $match"
group: "MongoDB"
sorts: 13
terms: "database"
owner: Annisa Putri
description: "Cara menyaring document pada aggregation di MongoDB"
---

## General
Stage $match bekerja seperti find(), yaitu menyaring document yang cocok dengan query. Memakai $match di awal pipeline bisa meningkatkan performa karena jumlah document yang harus diproses tahap berikutnya berkurang.

## Attribute
- `$match` : menyaring document
- `query` : syarat penyaringan

## Example

###  code snipet 1
```js
db.listingsAndReviews.aggregate([
  { $match : { property_type : "House" } },
  { $limit: 2 },
  { $project: {
    "name": 1,
    "bedrooms": 1,
    "price": 1
  }}
])
```

###  code snipet 2

```js
db.listingsAndReviews.aggregate([ { $match: { property_type: "Apartment" } } ])
```

###  code snipet 3

```js
db.listingsAndReviews.aggregate([ { $match: { bedrooms: 2 } } ])
```

###  code snipet 4

```js
db.listingsAndReviews.aggregate([ { $match: { accommodates: { $gt: 4 } } } ])
```

###  code snipet 5

```js
db.listingsAndReviews.aggregate([ { $match: { property_type: "House", bedrooms: 3 } }, { $limit: 3 } ])
```

## Security and Privacy
Jangan memasukkan input pengguna langsung ke dalam query.

## Technical Summary
$match menerima query yang penulisannya sama seperti pada find().

## Spesifications
Dijalankan lewat mongosh.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Sesuai contoh |
| Node.js | Lewat driver MongoDB |

## Reference
- W3Schools. (n.d.). *MongoDB aggregation $match*. https://www.w3schools.com/mongodb/mongodb_aggregations_match.php
