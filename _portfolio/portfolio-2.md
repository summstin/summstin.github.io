---
title: "Weight Tracker: Algorithms and data structures enhancements"
excerpt: "I added goal-crossing detection, a rolling average and date-range summaries to my Android weight tracker, then measured two ways to answer range queries."
collection: portfolio
---

## Overview

The Weight Tracker is an Android app that lets users track their weight, set a goal weight, and receive a text message when they reach their goal. I originally created it for CS-360. For the second enhancement of my CS-499 capstone, I built on my software design version to improve the algorithms and data structures behind it. My code review found that the app only noticed a goal if a new entry matched it exactly, never looked at a user's history, and rebuilt everything from the database on every action.

## What I did

- Wrote a **data cleaning step** that skips and reports invalid entries, keeps only the most recently added entry when a date repeats (using a HashMap), and sorts by real dates in O(n log n)
- Added a **rolling average** that keeps a running sum instead of recalculating each window, so it runs in O(n) instead of O(n·k)
- Built **goal-crossing detection** that compares each pair of consecutive entries to the goal, so a user who goes from 152 to 148 is now detected when the goal is 150. It handles starting at the goal, staying at it, and crossing more than once
- Added **date-range summaries** using a sorted list and **binary search**, which takes O(log n + k) per query
- Added a summary line to the main screen showing the 7-entry average and the last 30 days
- Wrote 14 unit tests for the analytics component, covering empty data, repeated dates, invalid values, rolling averages, and goal crossings, plus service-level tests that check how it works with the rest of the app
- Wrote an instrumented **benchmark** comparing the in-memory binary search with an indexed SQLite query at 1,000, 10,000 and 100,000 entries

## Benchmark results

| Entries | Memory setup | Memory per query | SQLite per query |
|---|---|---|---|
| 1,000 | 69.3 ms | 50.5 µs | 91.9 µs |
| 10,000 | 45.7 ms | 17.5 µs | 70.6 µs |
| 100,000 | 403.1 ms | 15.3 µs | 77.8 µs |

Each figure is the average of three runs of `RangeBenchmarkTest` on the same Android emulator. The per-query ranges across runs were narrow: 49.2 to 51.5 µs and 86.5 to 95.0 µs at 1,000 entries, 17.1 to 18.1 µs and 70.0 to 71.1 µs at 10,000, and 14.9 to 16.1 µs and 74.0 to 81.9 µs at 100,000. Setup time varied more at 100,000 entries, from 361.3 to 464.0 ms. The test confirms both approaches return the same number of entries. Because this is one emulator, the ratios matter more than the exact times. The in-memory approach was faster per query, but its setup cost only pays off after roughly 860 to 6,450 queries. The app rebuilds its data on each reload and asks one question, so SQLite's indexed query is the better fit for how the app is actually used.

## What I learned

The biggest lesson was that a faster algorithm is not always the better choice. Binary search won every per-query comparison, but the benchmark showed its setup cost matters when the data is rebuilt each time. I also learned that edge cases are design questions: deciding what "reaching the goal" means for a first entry, or an entry added for an older date, changed how I wrote the logic and my tests. Keeping the analytics code free of Android classes made it quick to test on its own.

## Security

I kept the protections from the software design branch and checked that the new analytics work with them:

- **Password storage:** passwords are never stored. Each one is hashed with PBKDF2-HMAC-SHA256 (600,000 iterations) and a unique random salt, so identical passwords produce different hashes and a copied database is expensive to attack.
- **Account separation:** every weight query includes the user's `user_id`, and updates and deletes require both the entry id and the user id, so one account cannot change another account's records.
- **Injection:** all queries use parameter placeholders instead of string building.
- **Analytics:** `WeightAnalytics` only receives the list returned for the logged-in user.
- **Limit:** the SQLite file is not encrypted, so these measures do not protect against someone with full access to an unlocked device.

## Feedback and revisions

- Early feedback on my plan led me to name the specific hashing algorithm and tie each course outcome to specific files and tests.
- My Milestone One code review checklist identified the exact-match goal check and unused history that this enhancement fixes.
- After instructor feedback on this milestone, I added benchmark methodology, a clearer security explanation, and this feedback record.
- I documented design decisions in writing, such as why a backdated entry does not trigger a goal notification and why range summaries stay on SQLite.

**Code:** [View on GitHub](https://github.com/summstin/weight-tracker-android/tree/algorithms-data-structures)
