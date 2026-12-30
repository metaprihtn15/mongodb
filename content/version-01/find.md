---
date: 2026-12-29T09:00:00+07:00
title: "Find"
group: "MongoDB"
sorts: 3
terms: "database"
owner: Annisa Putri
description: "Cara mengambil data di MongoDB"
---

## General
Ada 2 method untuk mengambil data dari collection. find() mengambil data, dan jika query dikosongkan semua document ditampilkan. findOne() hanya mengambil satu document, yaitu yang pertama cocok. Data bisa disaring dengan query. Parameter kedua, projection, bersifat opsional untuk mengatur field yang ditampilkan: 1 untuk menampilkan, 0 untuk menyembunyikan. Keduanya tidak boleh dicampur, kecuali untuk _id.

## Attribute
- `find()` : mengambil banyak document
- `findOne()` : mengambil satu document
- `query` : syarat pencarian
- `projection` : mengatur field yang ditampilkan

## Example

###  code snipet 1
```js
db.posts.find()
```

###  code snipet 2
```js
db.posts.findOne()
```

###  code snipet 3
```js
db.posts.find( {category: "News"} )
```

###  code snipet 4
```js
db.posts.find({}, {title: 1, date: 1})
```

###  code snipet 5
```js
db.posts.find({}, {_id: 0, title: 1, date: 1})
```

## Security and Privacy
Gunakan projection agar data sensitif tidak ikut ditampilkan.

## Technical Summary
find() dan findOne() menerima query dan projection.

## Spesifications
Dijalankan lewat mongosh.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Sesuai contoh |
| Node.js | Lewat driver MongoDB |

## Reference
- W3Schools. (n.d.). *MongoDB mongosh find*. https://www.w3schools.com/mongodb/mongodb_mongosh_find.php
