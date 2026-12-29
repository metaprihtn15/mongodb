---
date: 2026-12-29T09:00:00+07:00
title: "Delete"
group: "MongoDB"
sorts: 5
terms: "database"
owner: Annisa Putri
description: "Cara menghapus document di MongoDB"
---

## General
Document bisa dihapus dengan deleteOne() atau deleteMany(). Keduanya menerima query, lalu document yang cocok akan dihapus. deleteOne() menghapus document pertama yang cocok, sedangkan deleteMany() menghapus semua yang cocok.

## Attribute
- `deleteOne()` : menghapus satu document
- `deleteMany()` : menghapus banyak document
- `query` : syarat document yang dihapus

## Example

###  code snipet 1
```js
db.posts.deleteOne({ title: "Post Title 5" })
```

###  code snipet 2
```js
db.posts.deleteMany({ category: "Technology" })
```

###  code snipet 3
Contoh tambahan
```js
db.posts.deleteOne({ likes: 1 })
```

###  code snipet 4

```js
db.posts.deleteMany({ category: "Event" })
```

###  code snipet 5

```js
db.posts.deleteMany({ likes: { $lt: 3 } })
```

## Security and Privacy
Periksa query sebelum menghapus karena data yang terhapus sulit dikembalikan tanpa cadangan.

## Technical Summary
deleteOne() dan deleteMany() menerima query untuk menentukan document yang dihapus.

## Spesifications
Dijalankan lewat mongosh.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Sesuai contoh |
| Node.js | Lewat driver MongoDB |

## Reference
- W3Schools. (n.d.). *MongoDB mongosh delete*. https://www.w3schools.com/mongodb/mongodb_mongosh_delete.php
