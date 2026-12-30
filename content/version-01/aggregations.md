---
date: 2026-12-29T09:00:00+07:00
title: "Aggregations"
group: "MongoDB"
sorts: 8
terms: "database"
owner: Annisa Putri
description: "Pengenalan aggregation pipeline di MongoDB"
---

## General
Operasi aggregation dipakai untuk mengelompokkan, mengurutkan, menghitung, dan menganalisis data. Aggregation pipeline bisa terdiri dari satu atau lebih tahap (stage). Urutannya penting karena setiap tahap mengolah hasil tahap sebelumnya.

## Attribute
- `aggregate()` : menjalankan pipeline
- `$match` : menyaring document
- `$group` : mengelompokkan document
- `$sum` : menjumlahkan nilai

## Example

###  code snipet 1
```js
db.posts.aggregate([
  // Stage 1: Only find documents that have more than 1 like
  {
    $match: { likes: { $gt: 1 } }
  },
  // Stage 2: Group documents by category and sum each categories likes
  {
    $group: { _id: "$category", totalLikes: { $sum: "$likes" } }
  }
])
```

###  code snipet 2

```js
db.posts.aggregate([{ $match: { category: "News" } }])
```

###  code snipet 3

```js
db.posts.aggregate([{ $group: { _id: "$category" } }])
```

###  code snipet 4

```js
db.posts.aggregate([{ $sort: { likes: -1 } }])
```

###  code snipet 5

```js
db.posts.aggregate([{ $limit: 2 }])
```

## Security and Privacy
Pastikan hasil pengolahan tidak menampilkan data sensitif kepada yang tidak berhak.

## Technical Summary
aggregate() menerima array berisi stage yang dijalankan berurutan.

## Spesifications
Dijalankan lewat mongosh.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Sesuai contoh |
| Node.js | Lewat driver MongoDB |

## Reference
- W3Schools. (n.d.). *MongoDB aggregation pipelines*. https://www.w3schools.com/mongodb/mongodb_aggregations_intro.php
