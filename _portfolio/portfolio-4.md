---
title: "Animal Shelter Dashboard: Databases enhancements"
excerpt: "I moved my MongoDB dashboard's credentials out of the code, added an index and input validation, and let the database do the breed counting."
collection: portfolio
---

## Overview

The Animal Shelter Dashboard is a Python web dashboard that helps Grazioso Salvare find shelter dogs that fit three rescue training profiles: water rescue, mountain and wilderness rescue, and disaster tracking. It reads Austin Animal Center outcome data from MongoDB and shows it in a filterable table, a breed chart and a map. I originally created it for CS-340. For the third enhancement of my CS-499 capstone, I improved how the app works with its database. My code review found that the database password was written into the source code, nothing was indexed, the rescue queries were built inside the dashboard instead of the data layer, and errors were hidden by bare `except` blocks that only printed a message.

## What I did

- Replaced the hardcoded credentials with **environment variables** for the host, port, user, password, database and collection, and made the app check the connection on startup so it fails fast with a clear error when MongoDB is down
- Created a **compound index** on breed, sex and age in weeks, the three fields every rescue filter uses, so the filters no longer have to scan the whole collection
- Moved the three rescue profiles and their queries into the **data layer**, so the dashboard asks for a profile by name instead of building MongoDB queries itself
- Added **input validation** to create and update: only known fields are accepted, numeric fields must be numbers, and updates cannot use arbitrary MongoDB operators
- Made delete refuse an empty query, so a mistake cannot wipe the whole collection
- Replaced bare `except` blocks with specific **PyMongo error handling and logging**
- Extended `read()` to support projection, limit and sort, and to leave out `_id` by default, so the dashboard no longer has to drop it from every DataFrame
- Moved the breed chart's counting into a MongoDB **aggregation pipeline** (`$match`, `$group`, `$sort`), so the app no longer pulls every document just to count breeds
- Fixed `update()` so it applies new values with `$set` itself instead of requiring the caller to remember it

## What I learned

The biggest lesson was that database work is more than getting queries to return the right data. The decisions around the queries matter just as much: where credentials live, which fields are allowed in, and what happens when something fails. I also learned to design an index around how the app actually filters, with equality, `$in` and range fields, instead of indexing columns at random. Moving the queries into the data layer made the dashboard code much shorter and meant the rescue rules lived in only one place.

**Code:** [View on GitHub](https://github.com/summstin/animal-shelter-dashboard)
