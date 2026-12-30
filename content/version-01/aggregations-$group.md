---
date: 2026-12-29T09:00:00+07:00
title: "Aggregations $group"
group: "MongoDB"
sorts: 9
terms: "database"
owner: Annisa Putri
description: "Cara mengelompokkan document di MongoDB"
---

## General
Stage $group mengelompokkan document berdasarkan ekspresi _id yang diberikan. _id di sini berbeda dengan _id ObjectId milik tiap document. Contohnya memakai database sample_airbnb, dan hasilnya berupa nilai unik dari field property_type.

## Attribute
- `$group` : mengelompokkan document
- `_id` : dasar pengelompokan

## Example

###  code snipet 1
```js
db.listingsAndReviews.aggregate(
    [ { $group : { _id : "$property_type" } } ]
)
```

###  code snipet 2

```js
db.listingsAndReviews.aggregate([ { $group: { _id: "$room_type" } } ])
```

###  code snipet 3

```js
db.listingsAndReviews.aggregate([ { $group: { _id: "$property_type", total: { $sum: 1 } } } ])
```

###  code snipet 4

```js
db.listingsAndReviews.aggregate([ { $group: { _id: "$property_type", average: { $avg: "$accommodates" } } } ])
```

###  code snipet 5

```js
db.listingsAndReviews.aggregate([ { $group: { _id: "$property_type", biggest: { $max: "$accommodates" } } } ])
```

## Security and Privacy
Pastikan hasil pengelompokan tidak membuka data sensitif.

## Technical Summary
$group menghasilkan satu document untuk setiap nilai _id yang unik.

## Spesifications
Dijalankan lewat mongosh.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Sesuai contoh |
| Node.js | Lewat driver MongoDB |

## Reference
- W3Schools. (n.d.). *MongoDB aggregation $group*. https://www.w3schools.com/mongodb/mongodb_aggregations_group.php
