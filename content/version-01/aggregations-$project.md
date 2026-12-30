---
date: 2026-12-29T09:00:00+07:00
title: "Aggregations $project"
group: "MongoDB"
sorts: 11
terms: "database"
owner: Annisa Putri
description: "Cara memilih field pada aggregation di MongoDB"
---

## General
Stage $project hanya meneruskan field yang ditentukan ke tahap berikutnya, sama seperti projection pada find(). Field _id selalu ikut ditampilkan kecuali disembunyikan. Angka 1 untuk menampilkan dan 0 untuk menyembunyikan. Keduanya tidak boleh dicampur, kecuali untuk _id.

## Attribute
- `$project` : memilih field
- `1` : menampilkan field
- `0` : menyembunyikan field

## Example

###  code snipet 1
```js
db.restaurants.aggregate([
  {
    $project: {
      "name": 1,
      "cuisine": 1,
      "address": 1
    }
  },
  {
    $limit: 5
  }
])
```

###  code snipet 2

```js
db.restaurants.aggregate([ { $project: { "name": 1 } } ])
```

###  code snipet 3

```js
db.restaurants.aggregate([ { $project: { "_id": 0, "name": 1, "cuisine": 1 } } ])
```

###  code snipet 4

```js
db.restaurants.aggregate([ { $project: { "address": 0 } } ])
```

###  code snipet 5

```js
db.restaurants.aggregate([ { $project: { "name": 1, "borough": 1 } }, { $limit: 3 } ])
```

## Security and Privacy
Gunakan $project untuk tidak menampilkan data sensitif.

## Technical Summary
$project mengatur bentuk document yang diteruskan dalam pipeline.

## Spesifications
Dijalankan lewat mongosh.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Sesuai contoh |
| Node.js | Lewat driver MongoDB |

## Reference
- W3Schools. (n.d.). *MongoDB aggregation $project*. https://www.w3schools.com/mongodb/mongodb_aggregations_project.php
