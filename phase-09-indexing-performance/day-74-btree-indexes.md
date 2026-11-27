# Day 74 — B-tree Indexes

> **Phase** 9 · Indexing & Performance
> **Level** Intermediate → Advanced
> **Time** 150 minutes
> **Prerequisites** Days 01–73 (the big tables loaded on Day 73)
> **New concepts** `CREATE INDEX` / `DROP INDEX` · what an index stores (keys + row addresses) · B+-tree structure: root, internal and leaf pages, the leaf chain · fan-out and height (`bt_metap`, `bt_page_stats`) · lookup cost = height + heap · page splits and insertion order · what a B-tree can answer: `=`, ranges, `IN`, prefix `LIKE`, `ORDER BY … LIMIT`, `IS NULL` · selectivity: when an index isn't worth it · **sargability**: functions, casts and arithmetic on the column · multi-column indexes and the leftmost-prefix rule · index-only scans and the visibility map · `INCLUDE` (covering indexes) · the costs of indexes (space, write amplification, lost HOT updates) · indexing foreign keys · `CREATE INDEX` locks writes

---

## Why this matters

Yesterday: `big_users` is 11,485 pages, and finding one email means reading all of them. An
**index** is a separate, sorted structure that maps values to row addresses (`ctid`s), so
PostgreSQL can jump to the few pages that matter. It's the single biggest performance tool you
have, and the most misused: indexes that are never used, indexes the query can't use because
of how the `WHERE` is written, multi-column indexes in the wrong column order, and tables so
over-indexed that writes crawl.

Today: the B-tree, PostgreSQL's default index type, from the inside: how it's shaped, what
it can and can't answer, and the rules for writing queries and choosing columns so that it
actually helps.

> 👀 **About the plans in this file.** To *see* whether a query used an index you need `EXPLAIN`,
> which is tomorrow's topic. Today it appears as labelled peeks: read only the first line or two
> (`Index Scan`, `Seq Scan`, …). `Gather` and `Parallel` mean PostgreSQL split the work across
> several processes. `COSTS OFF` hides the cost estimates you'll learn to read on Day 75.

---

## Part 1 — The first index

Finding a user by email, before and after:

```sql
-- norun: timings, so your numbers will differ. These are from the machine this file was verified on.
\timing on
SELECT user_id FROM big_users WHERE email = 'user777777@example.com';
CREATE INDEX big_users_email_idx ON big_users (email);
SELECT user_id FROM big_users WHERE email = 'user777777@example.com';
\timing off
```

```
 user_id
---------
  777777
(1 row)

Time: 237.735 ms
CREATE INDEX
Time: 1106.559 ms (00:01.107)
 user_id
---------
  777777
(1 row)

Time: 1.455 ms
```

From about 240 ms to about 1.5 ms: over 150 times faster, for one second of index building.
Run it yourself: the ratio is what matters. If you didn't run the timing block, create the index
now (`IF NOT EXISTS` makes this safe either way):

```sql
CREATE INDEX IF NOT EXISTS big_users_email_idx ON big_users (email);
SELECT pg_size_pretty(pg_relation_size('big_users_email_idx')) AS index_size,
       pg_size_pretty(pg_relation_size('big_users')) AS table_size;
```

```
CREATE INDEX
 index_size | table_size
------------+------------
 39 MB      | 90 MB
(1 row)
```

👀 Peek: the plan before and after is the difference between reading the table and using the
index:

```sql
EXPLAIN (COSTS OFF) SELECT user_id FROM big_users WHERE email = 'user777777@example.com';
```

```
                       QUERY PLAN
--------------------------------------------------------
 Index Scan using big_users_email_idx on big_users
   Index Cond: (email = 'user777777@example.com'::text)
(2 rows)
```

`Index Scan using big_users_email_idx`: walk the index to the matching entry, then fetch that
row from the table. (`\di` lists a database's indexes; `\d big_users` shows a table's.)

---

## Part 2 — Inside a B+-tree

PostgreSQL's "B-tree" is a **B+-tree**: a balanced tree of 8 kB pages.

```
                         ┌──────────────────────────┐
             root        │ … | user5… | user8… | …  │          level 2
                         └────┬───────────┬─────────┘
                ┌─────────────┘           └─────────────┐
       ┌────────▼─────────┐                   ┌─────────▼────────┐
       │ … | user5… | …   │   internal pages  │ … | user8… | …   │  level 1
       └──┬───────┬───────┘                   └──┬───────┬───────┘
     ┌────▼───┐ ┌─▼──────┐                  ┌────▼───┐ ┌─▼──────┐
     │ keys + │→│ keys + │→ …  leaf pages … │ keys + │→│ keys + │   level 0
     │ ctids  │ │ ctids  │                  │ ctids  │ │ ctids  │
     └────────┘ └────────┘                  └────────┘ └────────┘
                       leaves are linked in key order →
```

- **Leaf pages** hold every key, **sorted**, each with the `ctid` of its row. They're linked
  left to right, so a range is "find the first key, then walk along the leaves".
- **Internal pages** hold separator keys that say which child to descend into.
- The tree is **balanced**: every leaf is the same distance from the root.

The `pageinspect` extension (Day 73) reports the shape:

```sql
CREATE EXTENSION pageinspect;
SELECT level AS root_level FROM bt_metap('big_users_email_idx');
SELECT live_items, avg_item_size, free_size FROM bt_page_stats('big_users_email_idx', 1);
```

```
CREATE EXTENSION
 root_level
------------
          2
(1 row)

 live_items | avg_item_size | free_size
------------+---------------+-----------
        204 |            32 |       804
(1 row)
```

The root is at **level 2**: three levels in all (root, one internal level, leaves). A leaf page
holds about 200 email keys of ~32 bytes. How many keys fit per page (the **fan-out**) decides the
height:

| Levels | Keys reachable with fan-out 200 | with fan-out 367 (a `bigint` key) |
|---|---|---|
| 1 (root is a leaf) | 200 | 367 |
| 2 | 40,000 | ~135,000 |
| 3 | 8,000,000 | ~49,000,000 |
| 4 | 1.6 billion | ~18 billion |

```sql
SELECT 'big_users_pkey' AS index, level FROM bt_metap('big_users_pkey')
UNION ALL SELECT 'big_events_pkey', level FROM bt_metap('big_events_pkey');
SELECT live_items, avg_item_size FROM bt_page_stats('big_events_pkey', 1);
```

```
      index      | level
-----------------+-------
 big_users_pkey  |     2
 big_events_pkey |     2
(2 rows)

 live_items | avg_item_size
------------+---------------
        367 |            16
(1 row)
```

Ten times more rows, same height: `big_events_pkey`'s 16-byte entries give a fan-out of about
367. So a lookup reads **3 index pages + 1 table page**, whether the table has a million rows or
ten million, and the top levels are almost always cached. That logarithmic growth is why B-trees
scale: a 4-level tree covers billions of rows.

### Page splits and insertion order

When a key must go into a full leaf, PostgreSQL **splits** it into two half-full pages. Keys that
arrive in order always go to the rightmost leaf, which PostgreSQL splits so the left page stays
full; random keys split pages in the middle of the tree and leave them half empty:

```sql
CREATE TABLE lab_built (k integer);
INSERT INTO lab_built SELECT g FROM generate_series(1, 200000) AS g(g);
CREATE INDEX lab_built_k ON lab_built (k);
CREATE TABLE lab_ordered (k integer);
CREATE INDEX lab_ordered_k ON lab_ordered (k);
INSERT INTO lab_ordered SELECT g FROM generate_series(1, 200000) AS g(g);
CREATE TABLE lab_shuffled (k integer);
CREATE INDEX lab_shuffled_k ON lab_shuffled (k);
INSERT INTO lab_shuffled SELECT g FROM generate_series(1, 200000) AS g(g) ORDER BY md5(g::text);
SELECT pg_relation_size('lab_built_k') / 8192    AS built_on_full_table,
       pg_relation_size('lab_ordered_k') / 8192  AS ordered_inserts,
       pg_relation_size('lab_shuffled_k') / 8192 AS random_inserts;
DROP TABLE lab_built, lab_ordered, lab_shuffled;
DROP EXTENSION pageinspect;
```

```
CREATE TABLE
INSERT 0 200000
CREATE INDEX
CREATE TABLE
CREATE INDEX
INSERT 0 200000
CREATE TABLE
CREATE INDEX
INSERT 0 200000
 built_on_full_table | ordered_inserts | random_inserts
---------------------+-----------------+----------------
                 551 |             551 |            683
(1 row)

DROP TABLE
DROP EXTENSION
```

The same 200,000 keys: random insertion order made the index 24% bigger, and on a large table
each of those inserts also touched a random, possibly uncached page. That's Day 71's "random UUID
primary keys" problem, measured.

---

## Part 3 — What a B-tree can answer

A B-tree knows how to **compare** keys, so it helps with:

| Condition | Uses the index? |
|---|---|
| `col = x`, `col IN (…)`, `col = ANY ($1)` | ✅ |
| `col < x`, `col BETWEEN x AND y` | ✅ (a range walk along the leaves) |
| `ORDER BY col [DESC] LIMIT n` | ✅ (read the first n entries; no sort) |
| `col IS NULL` | ✅ (NULLs are stored in the index) |
| `col LIKE 'abc%'` | ✅ with the `C` collation (as in `shopdb`); with other collations only with a `text_pattern_ops` index (Day 79) |
| `col LIKE '%abc'` | ❌ no fixed prefix to look up |
| `col <> x` | ❌ (almost everything matches) |
| `f(col) = x`, `col + 1 = x`, `col::text = x` | ❌ (Part 4) |

👀 Peeks:

```sql
EXPLAIN (COSTS OFF) SELECT user_id FROM big_users WHERE email LIKE 'user77777%';
```

```
                                  QUERY PLAN
------------------------------------------------------------------------------
 Index Scan using big_users_email_idx on big_users
   Index Cond: ((email >= 'user77777'::text) AND (email < 'user77778'::text))
   Filter: (email ~~ 'user77777%'::text)
(3 rows)
```

The prefix became a range: `email >= 'user77777' AND email < 'user77778'`.

```sql
EXPLAIN (COSTS OFF) SELECT user_id FROM big_users WHERE email LIKE '%77777@example.com';
```

```
                      QUERY PLAN
-------------------------------------------------------
 Gather
   Workers Planned: 2
   ->  Parallel Seq Scan on big_users
         Filter: (email ~~ '%77777@example.com'::text)
(4 rows)
```

A leading wildcard means "anywhere in the sorted order": back to reading the whole table.

### Selectivity: when an index isn't worth it

An index lookup is a **random** read per row; a sequential scan reads pages in order, far
faster per page. So when a condition matches a large fraction of the table, scanning wins:

```sql
CREATE INDEX big_orders_status_idx ON big_orders (status);
SELECT status, count(*), round(100.0 * count(*) / 5000000, 1) AS pct FROM big_orders GROUP BY status ORDER BY count(*) DESC;
```

```
CREATE INDEX
  status   |  count  | pct
-----------+---------+------
 delivered | 3500000 | 70.0
 cancelled |  500000 | 10.0
 pending   |  500000 | 10.0
 shipped   |  500000 | 10.0
(4 rows)
```

```sql
EXPLAIN (COSTS OFF) SELECT avg(amount) FROM big_orders WHERE status = 'delivered';
```

```
                        QUERY PLAN
----------------------------------------------------------
 Finalize Aggregate
   ->  Gather
         Workers Planned: 2
         ->  Partial Aggregate
               ->  Parallel Seq Scan on big_orders
                     Filter: (status = 'delivered'::text)
(6 rows)
```

70% of the rows: PostgreSQL ignores the index and scans. The planner decides from **statistics**
about the data (Day 78); an index that exists isn't an index that's used. A column with a few
common values is a poor B-tree candidate on its own (partial indexes, Day 79, are often the
answer: index only the rare value).

---

## Part 4 — Sargability: write the condition so the index can be used

A condition is **sargable** (from "Search ARGument ABLE") when it compares the **bare indexed
column** with a value. Wrapping the column in a function, a cast or arithmetic hides it from the
index:

```sql
EXPLAIN (COSTS OFF) SELECT user_id FROM big_users WHERE lower(email) = 'user777777@example.com';
```

```
                           QUERY PLAN
-----------------------------------------------------------------
 Gather
   Workers Planned: 2
   ->  Parallel Seq Scan on big_users
         Filter: (lower(email) = 'user777777@example.com'::text)
(4 rows)
```

The index stores `email`, not `lower(email)`, so it can't answer this. Dates are the classic
case:

```sql
CREATE INDEX big_users_signup_idx ON big_users (signup_at);
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_users WHERE signup_at::date = '2024-03-10';
```

```
CREATE INDEX
                              QUERY PLAN
----------------------------------------------------------------------
 Finalize Aggregate
   ->  Gather
         Workers Planned: 2
         ->  Partial Aggregate
               ->  Parallel Seq Scan on big_users
                     Filter: ((signup_at)::date = '2024-03-10'::date)
(6 rows)
```

```sql
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_users WHERE signup_at >= '2024-03-10' AND signup_at < '2024-03-11';
```

```
                                                                          QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate
   ->  Index Only Scan using big_users_signup_idx on big_users
         Index Cond: ((signup_at >= '2024-03-10 00:00:00+00'::timestamp with time zone) AND (signup_at < '2024-03-11 00:00:00+00'::timestamp with time zone))
(3 rows)
```

The half-open range (Days 15 and 70) asks the same question and walks the index. Both count the
same rows:

```sql
SELECT (SELECT count(*) FROM big_users WHERE signup_at::date = '2024-03-10') AS with_cast,
       (SELECT count(*) FROM big_users WHERE signup_at >= '2024-03-10' AND signup_at < '2024-03-11') AS with_range;
```

```
 with_cast | with_range
-----------+------------
       476 |        476
(1 row)
```

More hidden columns:

```sql
EXPLAIN (COSTS OFF) SELECT user_id FROM big_users WHERE user_id + 0 = 5;
```

```
              QUERY PLAN
--------------------------------------
 Gather
   Workers Planned: 2
   ->  Parallel Seq Scan on big_users
         Filter: ((user_id + 0) = 5)
(4 rows)
```

```sql
EXPLAIN (COSTS OFF) SELECT user_id FROM big_users WHERE user_id::text = '5';
```

```
                  QUERY PLAN
-----------------------------------------------
 Gather
   Workers Planned: 2
   ->  Parallel Seq Scan on big_users
         Filter: ((user_id)::text = '5'::text)
(4 rows)
```

```sql
EXPLAIN (COSTS OFF) SELECT user_id FROM big_users WHERE user_id = '5';
```

```
                    QUERY PLAN
---------------------------------------------------
 Index Only Scan using big_users_pkey on big_users
   Index Cond: (user_id = '5'::bigint)
(2 rows)
```

The last one is fine: the **literal** `'5'` is converted to `bigint`, and the column stays bare.
The rule: **transform the value, never the column.**

| Not sargable | Sargable rewrite |
|---|---|
| `WHERE date(created_at) = '2024-03-10'` | `WHERE created_at >= '2024-03-10' AND created_at < '2024-03-11'` |
| `WHERE extract(year FROM d) = 2024` | `WHERE d >= '2024-01-01' AND d < '2025-01-01'` |
| `WHERE amount * 1.2 > 100` | `WHERE amount > 100 / 1.2` |
| `WHERE lower(email) = $1` | normalize on write (Day 66), or an **expression index** on `lower(email)` (Day 79) |
| `WHERE id::text = $1` | `WHERE id = $1::bigint` |
| `WHERE coalesce(deleted_at, 'infinity') > now()` | `WHERE deleted_at IS NULL OR deleted_at > now()` |

---

## Part 5 — Multi-column indexes

An index on `(a, b)` is sorted by `a`, and **within each `a`** by `b`, like a phone book sorted by
last name, then first name:

```sql
CREATE INDEX big_orders_user_placed_idx ON big_orders (user_id, placed_at);
EXPLAIN (COSTS OFF) SELECT order_id FROM big_orders WHERE user_id = 4242 AND placed_at >= '2024-01-01';
```

```
CREATE INDEX
                                               QUERY PLAN
--------------------------------------------------------------------------------------------------------
 Index Scan using big_orders_user_placed_idx on big_orders
   Index Cond: ((user_id = 4242) AND (placed_at >= '2024-01-01 00:00:00+00'::timestamp with time zone))
(2 rows)
```

Both conditions are `Index Cond`s: jump to user 4242, then to their 2024 entries.

```sql
EXPLAIN (COSTS OFF) SELECT order_id FROM big_orders WHERE user_id = 4242;
```

```
                      QUERY PLAN
-------------------------------------------------------
 Bitmap Heap Scan on big_orders
   Recheck Cond: (user_id = 4242)
   ->  Bitmap Index Scan on big_orders_user_placed_idx
         Index Cond: (user_id = 4242)
(4 rows)
```

The **leading** column alone also works (this plan reads index entries first, then the table rows
in page order: a *bitmap* scan, Day 77).

```sql
EXPLAIN (COSTS OFF) SELECT order_id FROM big_orders WHERE placed_at >= '2025-07-01' AND placed_at < '2025-07-02';
```

```
                                                                        QUERY PLAN
----------------------------------------------------------------------------------------------------------------------------------------------------------
 Gather
   Workers Planned: 2
   ->  Parallel Seq Scan on big_orders
         Filter: ((placed_at >= '2025-07-01 00:00:00+00'::timestamp with time zone) AND (placed_at < '2025-07-02 00:00:00+00'::timestamp with time zone))
(4 rows)
```

The **second** column alone doesn't: the dates are scattered across every user's section of the
index. That's the **leftmost-prefix rule**: an index on `(a, b, c)` serves conditions on `a`, on
`a` and `b`, or on all three, but not on `b` or `c` alone.

It also serves sorting within the leading column:

```sql
EXPLAIN (COSTS OFF) SELECT placed_at FROM big_orders WHERE user_id = 4242 ORDER BY placed_at DESC LIMIT 3;
```

```
                                  QUERY PLAN
-------------------------------------------------------------------------------
 Limit
   ->  Index Only Scan Backward using big_orders_user_placed_idx on big_orders
         Index Cond: (user_id = 4242)
(3 rows)
```

`Index Only Scan Backward`: no sort at all, just read user 4242's entries from the end.

> **Column-order rules of thumb:** (1) columns compared with `=` first, then the one used for a
> range or `ORDER BY`; (2) among equality columns, put the one that appears in the most queries
> first, so the index serves them too; (3) one index on `(a, b)` usually beats two indexes on `a`
> and `b`.

---

## Part 6 — Index-only scans and `INCLUDE`

Normally an index scan visits the table for every match, to fetch other columns **and** to check
the row version is visible (Day 84). If the index contains every column the query needs, and the
**visibility map** says the page holds only rows visible to everyone, PostgreSQL can skip the
table: an **index-only scan**.

👀 Peek with `ANALYZE` (it runs the query; `TIMING OFF, SUMMARY OFF` keep only the
reproducible numbers):

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT user_id, placed_at FROM big_orders WHERE user_id = 4242;
```

```
                                       QUERY PLAN
----------------------------------------------------------------------------------------
 Index Only Scan using big_orders_user_placed_idx on big_orders (actual rows=5 loops=1)
   Index Cond: (user_id = 4242)
   Heap Fetches: 0
(3 rows)
```

`Heap Fetches: 0`: the table wasn't touched. The visibility map was set by the `VACUUM` at the end
of `90_bigdata.sql`; on a table with many recent changes, heap fetches go up until vacuum runs
(Day 85).

What if a query also needs `amount`, which you never filter on? Adding it as a key column makes
the index bigger and changes its sort order. **`INCLUDE`** adds it as a payload, stored in the
leaves only:

```sql
DROP INDEX big_orders_user_placed_idx;
CREATE INDEX big_orders_user_incl_idx ON big_orders (user_id) INCLUDE (amount);
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT sum(amount) FROM big_orders WHERE user_id = 4242;
```

```
DROP INDEX
CREATE INDEX
                                         QUERY PLAN
--------------------------------------------------------------------------------------------
 Aggregate (actual rows=1 loops=1)
   ->  Index Only Scan using big_orders_user_incl_idx on big_orders (actual rows=5 loops=1)
         Index Cond: (user_id = 4242)
         Heap Fetches: 0
(4 rows)
```

A **covering index**: the whole query is answered from the index.

```sql
-- norun: timings from the verification machine
\timing on
SELECT sum(amount) FROM big_orders WHERE user_id = 4242;   -- with the covering index
DROP INDEX big_orders_user_incl_idx;
SELECT sum(amount) FROM big_orders WHERE user_id = 4242;   -- without any index on user_id
\timing off
```

```
   sum
---------
 2004.45
(1 row)

Time: 0.218 ms
DROP INDEX
   sum
---------
 2004.45
(1 row)

Time: 558.570 ms
```

---

## Part 7 — What indexes cost

| Cost | Why |
|---|---|
| **Space** | Every index is its own file; the indexes you created today total more than `big_users` itself |
| **Slower writes** | Every `INSERT` adds an entry to **every** index; an `UPDATE` that moves a row updates every index |
| **Lost HOT updates** | Updating an **indexed** column can never be a heap-only update (Day 73); an index on a frequently updated column makes every such update more expensive |
| **More to vacuum and cache** | Dead entries must be cleaned; indexes compete for shared buffers |
| **Locks while building** | `CREATE INDEX` blocks writes (not reads) to the table until it finishes; on a live table use `CREATE INDEX CONCURRENTLY` (Day 79) |

```sql
SELECT indexrelid::regclass AS index, pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM   pg_index WHERE indrelid IN ('big_users'::regclass, 'big_orders'::regclass) ORDER BY indexrelid::regclass::text;
```

```
          index           |  size
--------------------------+--------
 big_orders_pkey          | 107 MB
 big_orders_status_idx    | 34 MB
 big_orders_user_incl_idx | 150 MB
 big_users_email_idx      | 39 MB
 big_users_pkey           | 21 MB
 big_users_signup_idx     | 20 MB
(6 rows)
```

### Indexes you almost always want

- **Primary keys and unique constraints** create one automatically (Day 56).
- **Foreign-key columns**: PostgreSQL doesn't index them (Day 57). Without an index on
  `orders.customer_id`, every "orders of this customer" is a full scan, and every delete of a
  customer scans `orders` to check for references.
- **Columns in frequent `WHERE`, `JOIN` and `ORDER BY … LIMIT`** on large tables, after checking the
  query is sargable.

Indexes you don't want: on tiny tables (a seq scan of 1 page wins), on low-selectivity columns by
themselves, duplicates (`(a)` is redundant next to `(a, b)`), and indexes no query uses (finding
them: Day 104).

Clean up, so tomorrow starts from the original tables:

```sql
DROP INDEX IF EXISTS big_users_email_idx, big_users_signup_idx, big_orders_status_idx, big_orders_user_incl_idx;
SELECT count(*) AS extra_indexes FROM pg_index
WHERE  indrelid IN ('big_users'::regclass, 'big_orders'::regclass, 'big_events'::regclass) AND NOT indisprimary;
```

```
DROP INDEX
 extra_indexes
---------------
             0
(1 row)
```

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Function or cast on the indexed column | Index ignored, full scan | Transform the value, not the column; or an expression index |
| 2 | `LIKE '%x'` | Can't use a B-tree | `pg_trgm` (Day 79) or full-text search (Day 67) |
| 3 | `LIKE 'x%'` in a non-`C` collation | Plain index unusable | `text_pattern_ops` index (Day 79) |
| 4 | Multi-column index in the wrong order | Queries on the second column scan | Equality columns first, leftmost prefix |
| 5 | Indexing a low-selectivity column alone | Never used | Partial index on the rare value (Day 79) |
| 6 | Expecting an index to be used because it exists | The planner chose a scan | Check with `EXPLAIN` (Day 75) |
| 7 | Indexing every column "just in case" | Slow writes, bloat, no HOT updates | Index for real queries; drop unused ones |
| 8 | Unindexed foreign keys | Slow joins and parent deletes | Index the referencing column |
| 9 | `CREATE INDEX` on a live table | Writes blocked until done | `CONCURRENTLY` (Day 79) |
| 10 | Index-only scan expected, many heap fetches | Visibility map not set | Vacuum (Day 85) |

---

## Interview angles

- **Junior**: "What's an index and why does it speed things up?" → A sorted structure mapping
  values to rows: a few page reads instead of a full scan. Costs space and write time.
- **Mid**: "Why isn't my index being used?" → Non-sargable condition (function/cast/arithmetic on
  the column), leading wildcard, wrong column order in a composite index, low selectivity, type
  mismatch, or a tiny table.
- **Mid**: "Index on `(a, b)`: which queries can use it?" → `a`, `a AND b`, `a` + `ORDER BY b`;
  not `b` alone (leftmost prefix).
- **Senior**: "Explain B+-tree height and why lookups stay fast at a billion rows." → Fan-out of
  hundreds per page; height grows with log base fan-out; 3–4 levels for billions of keys; top
  levels cached.
- **Senior**: "What's a covering index and an index-only scan? When doesn't it work?" →
  `INCLUDE` columns let the index answer the query; requires all-visible pages in the visibility
  map, so recently changed tables fall back to heap fetches.

### 🏢 Reported in real interviews

- **Amazon, Microsoft, Google** (widely reported, backend and DBMS rounds): "how does a B-tree
  index work, and why B+-trees for databases?" Part 2.
- **Meta, Uber** (reported): "here's a slow query with `WHERE DATE(created_at) = …`; why is it slow
  and how do you fix it?" Part 4. **LeetCode-style SQL** rounds increasingly ask "which index would
  you add for this query?" Part 5.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| partial index | An index (or unique index) over only the rows that match a condition, e.g. uniqueness among active rows only. | — | Day 79 |
| expression index | An index on a computed value such as `lower(email)`, so queries that filter on that expression can use it. | — | Day 79 |
| planner / query plan | The part of PostgreSQL that decides *how* to run a query; its decision is the **plan**. | 👀 Peek: `EXPLAIN SELECT * FROM products ORDER BY price LIMIT 5;` — read the small tree bottom-up. | Day 75 |
| EXPLAIN | A command that shows the plan PostgreSQL would use for a query, without running it. | 👀 Peek: put `EXPLAIN` in front of any `SELECT` you know and look at the output. | Day 75 |
| VACUUM / autovacuum | PostgreSQL’s clean-up process: it reclaims the space left by updated and deleted rows; autovacuum runs it automatically. | `SELECT relname, last_autovacuum FROM pg_stat_user_tables;` | Day 85 |
| bitmap scan | A plan that first collects matching row addresses from an index, then reads the table pages in physical order. | — | Day 77 |
| `CREATE INDEX CONCURRENTLY` | Builds an index without blocking writes, at the cost of a slower build. | — | Day 79 |
| `text_pattern_ops` | An index operator class that makes prefix `LIKE` indexable under non-`C` collations. | — | Day 79 |
| `pg_trgm` | An extension with indexes that support `LIKE '%x%'` and similarity search. | — | Day 79 |
| `pg_stat_user_indexes` | A statistics view showing how often each index has been used. | `SELECT relname, indexrelname FROM pg_stat_user_indexes LIMIT 3;` | Day 104 |
| replica | A second server continuously copying the primary's changes; often used for reporting. | — | Day 101 |

---

## Practice

> **Available:** everything from Days 1–73, plus `CREATE INDEX`, `DROP INDEX`, `INCLUDE`, the
> `pageinspect` B-tree functions, and `EXPLAIN (COSTS OFF)` / `EXPLAIN (ANALYZE, COSTS OFF, TIMING
> OFF, SUMMARY OFF)` as peeks (read only the node names).
>
> **Not available:** reading costs in `EXPLAIN` (Day 75), other index types (Day 79).
>
> **Drop every index you create** at the end, so tomorrow starts clean.

### Section A — Drill (new concept only)

1. Create an index on `big_users (country)`. How big is it?
2. 👀 Does `WHERE country = 'SE'` (5% of users) use it when you select `email`? And `WHERE
   country IN ('SE', 'NL')`?
3. With `pageinspect`, find the height (`level`) of `big_orders_pkey` and the average number of
   items on a leaf page.
4. Write two queries on `big_users.email` that **can** use an email index, and two that can't.
5. Rewrite `WHERE extract(year FROM signup_at) = 2021` to be sargable, and check the counts match.
6. Rewrite `WHERE user_id - 1 = 999` to be sargable.
7. Create an index on `big_events (user_id, occurred_at)`. 👀 Which of these use it: `user_id = 7`;
   `occurred_at > '2024-06-01'`; `user_id = 7 AND occurred_at > '2024-06-01'`?
8. 👀 Get user 7's 5 most recent events using that index, with no sort node.
9. 👀 Show an index-only scan on it (select only indexed columns).
10. Replace it with an index on `(user_id) INCLUDE (event_type)` and 👀 show an index-only scan
    for user 7's event types.
11. Compare the sizes of an index on `big_users (user_id, email)` and one on `big_users (user_id)
    INCLUDE (email)`.
12. Drop every index you created in Section A.

### Section B — Combination (with Days 01–73)

13. 👀 "Orders of user 4242 in March 2024, newest first": design the index, check the plan, then
    drop it.
14. Rewrite `WHERE to_char(placed_at, 'YYYY-MM') = '2024-03'` as a sargable range and check the
    counts are equal.
15. Which `shopdb` foreign-key columns have no index? (Day 57's question, now that you can fix it:
    list the `CREATE INDEX` statements you'd write, but don't create them on `shopdb`.)
16. 👀 Does `ORDER BY email LIMIT 10` use an email index? And `ORDER BY lower(email) LIMIT 10`?
17. Measure (with `pg_relation_size`) how much bigger `big_users` + its indexes would be with
    indexes on `email`, `country`, `signup_at` and `plan`, compared with the table alone.
18. Prove that a B-tree index stores `NULL`s: create a lab table with some `NULL`s, index it, and
    👀 show `WHERE x IS NULL` using the index.

### Section C — Recall (Days 59, 67, 71, 73)

19. (Day 73) Rows per page and bytes per row of `big_events`.
20. (Day 71) Why do random UUID keys make bigger, slower indexes? Use today's Part 2 numbers.
21. (Day 67) Which full-text search query can use a GIN index on `to_tsvector('english', body)`?
22. (Day 59) Bulk-insert 10,000 rows into a lab table with one `INSERT … SELECT` and return how many.

### Section D — Challenge

23. A 300-million-row `orders` table has single-column indexes on `customer_id`, `status`,
    `created_at` and `region`, and the dashboard query `WHERE customer_id = $1 AND status = 'open'
    ORDER BY created_at DESC LIMIT 20` is slow. Design a better index and explain why it beats the
    four.
24. Inserts into an `events` table slowed down after a team added six indexes "for analytics".
    Explain, and propose what to do.
25. Why does PostgreSQL sometimes prefer a full table scan even when a usable index exists?

---

## Solutions

### Section A

**1.**
```sql
CREATE INDEX big_users_country_idx ON big_users (country);
SELECT pg_size_pretty(pg_relation_size('big_users_country_idx')) AS size;
```

```
CREATE INDEX
  size
---------
 6800 kB
(1 row)
```

Only 7 MB for a million rows: B-tree **deduplication** (PostgreSQL 13+) stores each repeated key
once with a list of row addresses.

**2.**
```sql
EXPLAIN (COSTS OFF) SELECT email FROM big_users WHERE country = 'SE';
```

```
                    QUERY PLAN
--------------------------------------------------
 Bitmap Heap Scan on big_users
   Recheck Cond: (country = 'SE'::text)
   ->  Bitmap Index Scan on big_users_country_idx
         Index Cond: (country = 'SE'::text)
(4 rows)
```

```sql
EXPLAIN (COSTS OFF) SELECT email FROM big_users WHERE country IN ('SE', 'NL');
```

```
                       QUERY PLAN
---------------------------------------------------------
 Bitmap Heap Scan on big_users
   Recheck Cond: (country = ANY ('{SE,NL}'::text[]))
   ->  Bitmap Index Scan on big_users_country_idx
         Index Cond: (country = ANY ('{SE,NL}'::text[]))
(4 rows)
```

5% and 10% of the table: matching rows are spread over most pages, so even then the planner
reads index entries first and visits pages in order (a bitmap scan) or scans; the exact choice
comes from statistics (Day 78).

**3.**
```sql
CREATE EXTENSION pageinspect;
SELECT level FROM bt_metap('big_orders_pkey');
SELECT live_items, avg_item_size FROM bt_page_stats('big_orders_pkey', 1);
DROP EXTENSION pageinspect;
```

```
CREATE EXTENSION
 level
-------
     2
(1 row)

 live_items | avg_item_size
------------+---------------
        367 |            16
(1 row)

DROP EXTENSION
```

**4.** Can: `WHERE email = 'user5@example.com'`, `WHERE email LIKE 'user5%'`,
`WHERE email IN (…)`, `ORDER BY email LIMIT 10`. Can't: `WHERE lower(email) = …`,
`WHERE email LIKE '%@example.com'`, `WHERE email || '' = …`, `WHERE length(email) = 20`.

**5.**
```sql
SELECT (SELECT count(*) FROM big_users WHERE extract(year FROM signup_at) = 2021) AS with_extract,
       (SELECT count(*) FROM big_users WHERE signup_at >= '2021-01-01' AND signup_at < '2022-01-01') AS with_range;
```

```
 with_extract | with_range
--------------+------------
       173775 |     173775
(1 row)
```

The timestamps were generated in UTC, and this file runs with the session time zone UTC; in
another zone, the year boundaries (and so both counts) shift together.

**6.** `WHERE user_id = 1000`: move the arithmetic to the constant side.

**7.**
```sql
CREATE INDEX big_events_user_time_idx ON big_events (user_id, occurred_at);
EXPLAIN (COSTS OFF) SELECT event_id FROM big_events WHERE user_id = 7;
```

```
CREATE INDEX
                       QUERY PLAN
---------------------------------------------------------
 Index Scan using big_events_user_time_idx on big_events
   Index Cond: (user_id = 7)
(2 rows)
```

```sql
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_events WHERE occurred_at > '2024-06-01';
```

```
                                           QUERY PLAN
------------------------------------------------------------------------------------------------
 Finalize Aggregate
   ->  Gather
         Workers Planned: 2
         ->  Partial Aggregate
               ->  Parallel Seq Scan on big_events
                     Filter: (occurred_at > '2024-06-01 00:00:00+00'::timestamp with time zone)
(6 rows)
```

```sql
EXPLAIN (COSTS OFF) SELECT event_id FROM big_events WHERE user_id = 7 AND occurred_at > '2024-06-01';
```

```
                                              QUERY PLAN
------------------------------------------------------------------------------------------------------
 Index Scan using big_events_user_time_idx on big_events
   Index Cond: ((user_id = 7) AND (occurred_at > '2024-06-01 00:00:00+00'::timestamp with time zone))
(2 rows)
```

The first and third use it; `occurred_at` alone isn't a leftmost prefix.

**8.**
```sql
EXPLAIN (COSTS OFF) SELECT event_id, occurred_at FROM big_events WHERE user_id = 7 ORDER BY occurred_at DESC LIMIT 5;
```

```
                               QUERY PLAN
------------------------------------------------------------------------
 Limit
   ->  Index Scan Backward using big_events_user_time_idx on big_events
         Index Cond: (user_id = 7)
(3 rows)
```

**9.**
```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT user_id, occurred_at FROM big_events WHERE user_id = 7;
```

```
                                      QUERY PLAN
---------------------------------------------------------------------------------------
 Index Only Scan using big_events_user_time_idx on big_events (actual rows=10 loops=1)
   Index Cond: (user_id = 7)
   Heap Fetches: 0
(3 rows)
```

**10.**
```sql
DROP INDEX big_events_user_time_idx;
CREATE INDEX big_events_user_incl_idx ON big_events (user_id) INCLUDE (event_type);
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT event_type FROM big_events WHERE user_id = 7;
```

```
DROP INDEX
CREATE INDEX
                                      QUERY PLAN
---------------------------------------------------------------------------------------
 Index Only Scan using big_events_user_incl_idx on big_events (actual rows=10 loops=1)
   Index Cond: (user_id = 7)
   Heap Fetches: 0
(3 rows)
```

**11.**
```sql
CREATE INDEX big_users_id_email_idx ON big_users (user_id, email);
CREATE INDEX big_users_id_incl_idx ON big_users (user_id) INCLUDE (email);
SELECT pg_size_pretty(pg_relation_size('big_users_id_email_idx')) AS two_keys,
       pg_size_pretty(pg_relation_size('big_users_id_incl_idx')) AS with_include;
```

```
CREATE INDEX
CREATE INDEX
 two_keys | with_include
----------+--------------
 47 MB    | 47 MB
(1 row)
```

The same size here: both store `user_id` and `email` in every leaf entry. `INCLUDE` saves space in
the **internal** pages (which hold only key columns) and avoids constraining sort order, which
matters more for wide included columns and for unique indexes (`UNIQUE (a) INCLUDE (b)` stays unique
on `a` alone).

**12.**
```sql
DROP INDEX big_users_country_idx, big_events_user_incl_idx, big_users_id_email_idx, big_users_id_incl_idx;
```

```
DROP INDEX
```

### Section B

**13.**
```sql
CREATE INDEX big_orders_user_time_idx ON big_orders (user_id, placed_at);
EXPLAIN (COSTS OFF)
SELECT order_id, placed_at FROM big_orders
WHERE  user_id = 4242 AND placed_at >= '2024-03-01' AND placed_at < '2024-04-01'
ORDER  BY placed_at DESC;
DROP INDEX big_orders_user_time_idx;
```

```
CREATE INDEX
                                                                                 QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Index Scan Backward using big_orders_user_time_idx on big_orders
   Index Cond: ((user_id = 4242) AND (placed_at >= '2024-03-01 00:00:00+00'::timestamp with time zone) AND (placed_at < '2024-04-01 00:00:00+00'::timestamp with time zone))
(2 rows)

DROP INDEX
```

Equality column first, range-and-sort column second: one index walk, no sort.

**14.**
```sql
SELECT (SELECT count(*) FROM big_orders WHERE to_char(placed_at, 'YYYY-MM') = '2024-03') AS with_to_char,
       (SELECT count(*) FROM big_orders WHERE placed_at >= '2024-03-01' AND placed_at < '2024-04-01') AS with_range;
```

```
 with_to_char | with_range
--------------+------------
       119226 |     119226
(1 row)
```

**15.**
```sql
SELECT c.conrelid::regclass AS table_name, a.attname AS fk_column
FROM   pg_constraint c
JOIN   pg_attribute a ON a.attrelid = c.conrelid AND a.attnum = c.conkey[1]
WHERE  c.contype = 'f'
  AND  NOT EXISTS (SELECT 1 FROM pg_index i WHERE i.indrelid = c.conrelid AND i.indkey[0] = c.conkey[1])
ORDER  BY 1, 2;
```

```
 table_name  |     fk_column
-------------+--------------------
 categories  | parent_category_id
 products    | category_id
 products    | supplier_id
 employees   | manager_id
 orders      | customer_id
 orders      | employee_id
 order_items | product_id
 payments    | order_id
 reviews     | customer_id
(9 rows)
```

(`conkey[1]` and `indkey[0]` are the first column of the constraint and of the index; all of
`shopdb`'s foreign keys are single-column.) For each row: `CREATE INDEX ON table (column);`. On
`shopdb`'s tiny tables they wouldn't be used, which is why the demonstration lives on the big
tables.

**16.**
```sql
CREATE INDEX big_users_email_idx ON big_users (email);
EXPLAIN (COSTS OFF) SELECT email FROM big_users ORDER BY email LIMIT 10;
```

```
CREATE INDEX
                          QUERY PLAN
--------------------------------------------------------------
 Limit
   ->  Index Only Scan using big_users_email_idx on big_users
(2 rows)
```

```sql
EXPLAIN (COSTS OFF) SELECT email FROM big_users ORDER BY lower(email) LIMIT 10;
DROP INDEX big_users_email_idx;
```

```
                    QUERY PLAN
--------------------------------------------------
 Limit
   ->  Gather Merge
         Workers Planned: 2
         ->  Sort
               Sort Key: (lower(email))
               ->  Parallel Seq Scan on big_users
(6 rows)

DROP INDEX
```

The second must compute `lower(email)` for every row and sort (a "top-N" sort keeping the best 10).

**17.**
```sql
CREATE INDEX lab_ix1 ON big_users (email);
CREATE INDEX lab_ix2 ON big_users (country);
CREATE INDEX lab_ix3 ON big_users (signup_at);
CREATE INDEX lab_ix4 ON big_users (plan);
SELECT pg_size_pretty(pg_relation_size('big_users')) AS table_only,
       pg_size_pretty(pg_indexes_size('big_users')) AS all_indexes,
       round(100.0 * pg_indexes_size('big_users') / pg_relation_size('big_users')) AS indexes_pct_of_table;
DROP INDEX lab_ix1, lab_ix2, lab_ix3, lab_ix4;
```

```
CREATE INDEX
CREATE INDEX
CREATE INDEX
CREATE INDEX
 table_only | all_indexes | indexes_pct_of_table
------------+-------------+----------------------
 90 MB      | 93 MB       |                  104
(1 row)

DROP INDEX
```

The four indexes plus the primary key (21 MB of the 93 MB) are **bigger than the table**. Every
one of them is updated on every insert.

**18.**
```sql
CREATE TABLE lab_nulls (id integer PRIMARY KEY, x integer);
INSERT INTO lab_nulls SELECT g, CASE WHEN g % 1000 = 0 THEN NULL ELSE g END FROM generate_series(1, 100000) AS g(g);
CREATE INDEX lab_nulls_x ON lab_nulls (x);
ANALYZE lab_nulls;
EXPLAIN (COSTS OFF) SELECT id FROM lab_nulls WHERE x IS NULL;
DROP TABLE lab_nulls;
```

```
CREATE TABLE
INSERT 0 100000
CREATE INDEX
ANALYZE
                QUERY PLAN
-------------------------------------------
 Index Scan using lab_nulls_x on lab_nulls
   Index Cond: (x IS NULL)
(2 rows)

DROP TABLE
```

(`ANALYZE`, Day 78, gives the planner fresh statistics about the new table.)

### Section C

**19.**
```sql
SELECT round(10000000::numeric / (pg_relation_size('big_events') / 8192), 1) AS rows_per_page,
       round(pg_relation_size('big_events')::numeric / 10000000, 1) AS bytes_per_row;
```

```
 rows_per_page | bytes_per_row
---------------+---------------
          60.0 |         136.5
(1 row)
```

**20.** Part 2's experiment: the same 200,000 integer keys made a 551-page index when inserted in
order and a 683-page one (24% bigger) when inserted randomly, because random keys split pages in
the middle and leave them half empty. With UUIDv4 keys every insert lands in a random leaf, so on a
big table it also reads a random (often uncached) page and writes more WAL.

**21.** One that repeats the indexed expression exactly, including the configuration:
`WHERE to_tsvector('english', body) @@ websearch_to_tsquery('english', $1)` (Day 67).

**22.**
```sql
CREATE TABLE lab_bulk (id integer PRIMARY KEY, label text NOT NULL);
INSERT INTO lab_bulk SELECT g, 'row ' || g FROM generate_series(1, 10000) AS g(g);
SELECT count(*) FROM lab_bulk;
DROP TABLE lab_bulk;
```

```
CREATE TABLE
INSERT 0 10000
 count
-------
 10000
(1 row)

DROP TABLE
```

### Section D

**23.** One composite index **`(customer_id, status, created_at DESC)`**, or, if `'open'` is the only
status queried, a partial index `(customer_id, created_at DESC) WHERE status = 'open'` (Day 79).
With it, PostgreSQL jumps to `(customer_id, 'open')`, reads the first 20 entries already in
`created_at` order and stops: about 25 page reads. With four single-column indexes, the best it can
do is use one of them (or combine two as bitmaps, Day 77), fetch **all** of that customer's (or all
open) rows, filter, sort, and then take 20. And the four indexes cost space and writes for every
insert, while helping this query little. The `status` and `region` indexes are probably useless on
their own (low selectivity).

**24.** Every insert must now add an entry to seven B-trees instead of one: seven times the index
writes, more WAL, more pages competing for cache, and if any indexed column is updated, those
updates can no longer be HOT. Ask which queries the indexes were for; check which are actually used
(`pg_stat_user_indexes`, Day 104) and drop the rest; combine overlapping ones into composites; and
consider moving analytics to a replica or a separate reporting store (Days 101, 108), or using BRIN
indexes on time columns (tiny and cheap to maintain, Day 79).

**25.** When the condition matches a large share of the rows (an index scan means a random page read
per row, while a scan reads pages sequentially and can use parallel workers); when the table is
small (a few pages); when the condition isn't sargable or doesn't match the index's leading column;
or when statistics are stale or misleading, so the planner misjudges how many rows match (Day 78).

---

## Day 74 Checklist

- [ ] I can create and drop B-tree indexes and measure their size
- [ ] I can describe a B+-tree: root, internal and leaf pages, the linked leaves
- [ ] I can explain fan-out and height, and why lookups stay fast at billions of rows
- [ ] I know random insertion order causes page splits and bigger indexes
- [ ] I know which conditions a B-tree can answer, including prefix `LIKE` and `ORDER BY … LIMIT`
- [ ] I write sargable conditions: transform the value, never the column
- [ ] I can choose column order for a multi-column index (equality first, leftmost prefix)
- [ ] I can get index-only scans with `INCLUDE`, and know they need the visibility map
- [ ] I can name the costs of an index and the indexes I almost always want

---

## What's next

**Day 75 — `EXPLAIN` basics.** Today you peeked at plans; tomorrow you read them: the tree of plan
nodes, what each node type means, PostgreSQL's cost units, estimated vs actual rows, and how to spot
in seconds where a query spends its time.
