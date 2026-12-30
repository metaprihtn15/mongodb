---
date: 2026-12-24T09:00:00+07:00
title: "Get Started"
group: "MongoDB"
sorts: 14
terms: "query language"
owner: Ainun Naila Nafhat 
description: "penjelan awal tentang bahasa mongodb"
---

## General
MongoDB merupakan basis data dokumen. Datanya disimpan dalam format mirip JSON yang disebut BSON. Satu rekaman disebut dokumen, tersusun dari pasangan kunci dan nilai. untuk basis data SQL, dia menyimpan data terkait dalam tabel terpisah, lalu menggabungkannya saat diambil. MongoDB sendiri dapat menyimpan data terkait bersama dalam dokumen yang fleksibel sehingga cepat dibaca. ini di kenal dengan istilah collection, bukan tabel.
MongoDB juga dapat dipasang di perangkat sendiri dengan Community Server gratis, tetapi server dan pemeliharaannya dikelola sendiri. Pilihan yang lebih mudah adalah layanan cloud MongoDB Atlas.

## Attribute
db merujuk ke basis data yang sedang dipakai, posts adalah collection, dan find() mencari dokumen. { } memuat kriteria pencarian, sedangkan category, title, likes, dan body adalah nama field.

## Example

###  Example 1
```
db.posts.find({ category: "News" })
```
###  Example 2
```
db.posts.find({ title: "Post Title 1" })
```
###  Example 3
```
db.posts.find({ likes: 1 })
```
###  Example 4
```
db.posts.find({ body: "Body of post." })
```
###  Example 5
```
db.posts.find({ category: "News", likes: 1 })
```
## Security and Privacy
Akses dibuka dengan membuat pengguna database dan mendaftarkan alamat IP. Sebaiknya daftarkan hanya IP yang diperlukan, gunakan kata sandi kuat, dan jangan menaruh kredensial di kode yang dibagikan. Dokumen yang memuat data pribadi perlu dibatasi aksesnya.

## Technical Summary
MongoDB berbasis dokumen, berformat BSON, mengelompokkan data dalam collection, dan dapat dijalankan secara lokal atau di cloud.

## Spesifications

tidak berlaku untuk pembahasan ini

## Compability
|Struktur dokumennya serupa objek JSON. W3Schools juga mencantumkan materi driver MongoDB, termasuk Node.js, dan menyebut Amazon DocumentDB sebagai layanan yang kompatibel dengan MongoDB|
|---|

## Reference
W3Schools. (n.d.). MongoDB tutorial. https://www.w3schools.com/mongodb/index.php
