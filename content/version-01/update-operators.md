---
date: 2026-12-29T09:00:00+07:00
title: "Update Operators"
group: "MongoDB"
sorts: 7
terms: "database"
owner: Annisa Putri
description: "Operator untuk mengubah document di MongoDB"
---

## General
Update operator dipakai saat mengubah document. Ada operator untuk field, yaitu mengatur, menambah, mengganti nama, atau menghapus field. Ada juga operator untuk array, yaitu menambah atau menghapus isinya.

## Attribute
- `$currentDate` : mengisi field dengan tanggal sekarang
- `$inc` : menambah nilai field
- `$rename` : mengganti nama field
- `$set` : mengatur nilai field
- `$unset` : menghapus field
- `$addToSet` : menambah isi array tanpa duplikat
- `$pop` : menghapus isi pertama atau terakhir array
- `$pull` : menghapus isi array yang cocok dengan query
- `$push` : menambah isi array

## Example

###  code snipet 1

```js
db.posts.updateOne({ title: "Post Title 1" }, { $set: { likes: 10 } })
```

###  code snipet 2

```js
db.posts.updateOne({ title: "Post Title 1" }, { $inc: { likes: 1 } })
```

###  code snipet 3

```js
db.posts.updateMany({}, { $rename: { body: "content" } })
```

###  code snipet 4

```js
db.posts.updateOne({ title: "Post Title 1" }, { $push: { tags: "tech" } })
```

###  code snipet 5

```js
db.posts.updateOne({ title: "Post Title 1" }, { $pull: { tags: "tech" } })
```

## Security and Privacy
Periksa query sebelum mengubah data, terutama saat memakai updateMany().

## Technical Summary
Update operator ditulis di parameter kedua updateOne() atau updateMany().

## Spesifications
Dijalankan lewat mongosh.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Sesuai contoh |
| Node.js | Lewat driver MongoDB |

## Reference
- W3Schools. (n.d.). *MongoDB update operators*. https://www.w3schools.com/mongodb/mongodb_update_operators.php
