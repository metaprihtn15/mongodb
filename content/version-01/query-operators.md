---
date: 2026-12-29T09:00:00+07:00
title: "Query Operators"
group: "MongoDB"
sorts: 6
terms: "database"
owner: Annisa Putri
description: "Operator untuk mencari data di MongoDB"
---

## General
Query operator dipakai untuk membandingkan dan merujuk field pada document. Ada tiga kelompok: perbandingan untuk membandingkan nilai, logika untuk menggabungkan beberapa query, dan evaluasi untuk memeriksa document.

## Attribute
- Perbandingan : `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`
- Logika : `$and`, `$or`, `$nor`, `$not`
- Evaluasi : `$regex`, `$text`, `$where`

## Example

###  code snipet 1
```js
db.posts.find({ category: { $eq: "News" } })
```

###  code snipet 2
```js
db.posts.find({ likes: { $gt: 2 } })
```

###  code snipet 3
```js
db.posts.find({ category: { $in: ["News", "Event"] } })
```

###  code snipet 4
```js
db.posts.find({ $or: [{ category: "News" }, { likes: { $lt: 3 } }] })
```

###  code snipet 5
```js
db.posts.find({ title: { $regex: "Post" } })
```

## Security and Privacy
Jangan memasukkan input pengguna langsung ke query karena berisiko disalahgunakan, terutama pada $where.

## Technical Summary
Query operator ditulis di dalam query, misalnya pada find().

## Spesifications
Dijalankan lewat mongosh.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Sesuai contoh |
| Node.js | Lewat driver MongoDB |

## Reference
- W3Schools. (n.d.). *MongoDB query operators*. https://www.w3schools.com/mongodb/mongodb_query_operators.php
