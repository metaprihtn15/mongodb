---
date: 2026-12-29T09:00:00+07:00
title: "Insert"
group: "MongoDB"
sorts: 2
terms: "database"
owner: Annisa Putri
description: "Cara memasukkan document di MongoDB"
---

## General
Ada 2 method untuk memasukkan document. insertOne() memasukkan satu objek, sedangkan insertMany() memasukkan banyak objek sekaligus dalam bentuk array. Jika collection belum ada, MongoDB membuatnya otomatis. Di shell, setelah membuka kurung kurawal, Enter hanya membuat baris baru sampai kurungnya ditutup.

## Attribute
- `insertOne()` : memasukkan satu document
- `insertMany()` : memasukkan banyak document

## Example

###  code snipet 1
```js
db.posts.insertOne({
  title: "Post Title 1",
  body: "Body of post.",
  category: "News",
  likes: 1,
  tags: ["news", "events"],
  date: Date()
})
```

###  code snipet 2
```js
db.posts.insertMany([
  { title: "Post Title 2", body: "Body of post.", category: "Event", likes: 2, tags: ["news", "events"], date: Date() },
  { title: "Post Title 3", body: "Body of post.", category: "Technology", likes: 3, tags: ["news", "events"], date: Date() },
  { title: "Post Title 4", body: "Body of post.", category: "Event", likes: 4, tags: ["news", "events"], date: Date() }
])
```

###  code snipet 3

```js
db.posts.insertOne({ title: "Post Title 5", likes: 5 })
```

###  code snipet 4

```js
db.posts.insertMany([{ title: "Post Title 6" }, { title: "Post Title 7" }])
```

###  code snipet 5

```js
db.users.insertOne({ name: "Sari" })
```

## Security and Privacy
Periksa data sebelum disimpan, terutama data pribadi.

## Technical Summary
Data disimpan sebagai document berformat BSON.

## Spesifications
Dijalankan lewat mongosh.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Sesuai contoh |
| Node.js | Lewat driver MongoDB |

## Reference
- W3Schools. (n.d.). *MongoDB mongosh insert*. https://www.w3schools.com/mongodb/mongodb_mongosh_insert.php
