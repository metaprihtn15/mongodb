---
date: 2026-12-29T09:00:00+07:00
title: "Aggregations $limit"
group: "MongoDB"
sorts: 10
terms: "database"
owner: Annisa Putri
description: "Cara membatasi jumlah document di MongoDB"
---

## General
Stage $limit membatasi jumlah document yang diteruskan ke tahap berikutnya. Contohnya memakai database sample_mflix, dan hasilnya hanya 1 film dari collection movies.

## Attribute
- `$limit` : membatasi jumlah document, diisi angka bulat positif

## Example

###  code snipet 1
```js
db.movies.aggregate([ { $limit: 1 } ])
```

###  code snipet 2

```js
db.movies.aggregate([ { $limit: 3 } ])
```

###  code snipet 3

```js
db.movies.aggregate([ { $limit: 10 } ])
```

###  code snipet 4

```js
db.movies.aggregate([ { $match: { year: 1990 } }, { $limit: 5 } ])
```

###  code snipet 5

```js
db.movies.aggregate([ { $sort: { year: -1 } }, { $limit: 5 } ])
```

## Security and Privacy
Membatasi hasil bisa mengurangi data yang tampil, tetapi hak akses tetap perlu diatur.

## Technical Summary
$limit tidak mengubah isi document, hanya membatasi jumlahnya.

## Spesifications
Dijalankan lewat mongosh.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Sesuai contoh |
| Node.js | Lewat driver MongoDB |

## Reference
- W3Schools. (n.d.). *MongoDB aggregation $limit*. https://www.w3schools.com/mongodb/mongodb_aggregations_limit.php
