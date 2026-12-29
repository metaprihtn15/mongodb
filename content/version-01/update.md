---
date: 2026-12-29T09:00:00+07:00
title: "Update"
group: "MongoDB"
sorts: 4
terms: "database"
owner: Annisa Putri
description: "Cara mengubah document di MongoDB"
---

## General
Untuk mengubah document yang sudah ada, gunakan updateOne() atau updateMany(). Parameter pertama adalah query untuk menentukan document yang diubah, parameter kedua berisi data barunya. updateOne() mengubah document pertama yang cocok, sedangkan updateMany() mengubah semua yang cocok. Dengan opsi upsert, document akan dimasukkan jika tidak ditemukan.

## Attribute
- `updateOne()` : mengubah satu document
- `updateMany()` : mengubah banyak document
- `$set` : mengisi nilai field
- `$inc` : menambah nilai angka
- `upsert` : memasukkan document jika tidak ditemukan

## Example

###  code snipet 1
```js
db.posts.find( { title: "Post Title 1" } )
```

###  code snipet 2
```js
db.posts.updateOne( { title: "Post Title 1" }, { $set: { likes: 2 } } )
```

###  code snipet 3
```js
db.posts.find( { title: "Post Title 1" } )
```

###  code snipet 4
```js
db.posts.updateOne(
  { title: "Post Title 5" },
  {
    $set: {
      title: "Post Title 5",
      body: "Body of post.",
      category: "Event",
      likes: 5,
      tags: ["news", "events"],
      date: Date()
    }
  },
  { upsert: true }
)
```

###  code snipet 5
```js
db.posts.updateMany({}, { $inc: { likes: 1 } })
```

## Security and Privacy
Periksa query sebelum menjalankan update, terutama updateMany(), agar data lain tidak ikut berubah.

## Technical Summary
updateOne() dan updateMany() menerima query dan data perubahan, serta bisa memakai opsi upsert.

## Spesifications
Dijalankan lewat mongosh.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Sesuai contoh |
| Node.js | Lewat driver MongoDB |

## Reference
- W3Schools. (n.d.). *MongoDB mongosh update*. https://www.w3schools.com/mongodb/mongodb_mongosh_update.php
