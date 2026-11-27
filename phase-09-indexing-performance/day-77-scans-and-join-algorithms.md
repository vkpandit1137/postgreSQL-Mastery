# Day 77 — Scans and Join Algorithms

> **Phase** 9 · Indexing & Performance
> **Level** Advanced
> **Time** 150 minutes
> **Prerequisites** Days 01–76
> **New concepts** how each scan works and what it costs: `Seq Scan`, `Index Scan`, `Index Only Scan`, `Bitmap Index Scan` + `Bitmap Heap Scan` (`Recheck Cond`, `Heap Blocks`, exact vs lossy) · `BitmapAnd` / `BitmapOr`: combining indexes · physical **correlation** and why it changes the choice · join algorithms: `Nested Loop` (and `Memoize`), `Hash Join`, `Merge Join`: how they work, their costs, when each wins · non-equi joins · sorting: quicksort, top-N heapsort, external merge, `Incremental Sort` · parallel query: `Gather`, workers, parallel-aware nodes, `Parallel Hash Join`, the settings that control it · `enable_*` switches as a diagnostic tool

---

## Why this matters

Days 75–76 taught you to read plans. Today you learn what the nodes actually **do**, so a plan
stops being a list of names and becomes a prediction: "this nested loop will do 5 million index
lookups", "this hash join needs the smaller table to fit in memory", "this bitmap scan reads 638
pages instead of 14,000". With that, you can tell **why** the planner chose a plan, whether it
was right, and what change would let it do better.

> 👀 Several examples use the planner's `enable_*` switches (`SET enable_hashjoin = off`) to see the
> alternative plans and their costs. They're a **diagnostic tool** for exploring (Day 78), never a
> fix for production. Timings are `norun` examples from the verification machine; costs and row
> counts are reproducible.

---

## Part 1 — The scans

### Sequential scan

Reads every page in order. Cost ≈ pages × `seq_page_cost` + rows × `cpu_tuple_cost` (Day 75).
Sequential reads are the cheapest kind of I/O, and the OS reads ahead. It's the right plan when a
large share of rows is needed, or the table is small.

### Index scan

Walks the index to each matching entry and fetches the row from the table, **one row at a time,
in index order**. Every fetch may land on a different page: a **random** read (`random_page_cost`
= 4). Fine for a few rows, expensive for many, **unless** the table's physical order matches the
index order, so consecutive index entries point at the same or neighbouring pages.

That match is the column's **correlation** (−1 to +1), from the statistics (Day 78):

```sql
CREATE INDEX big_users_signup_idx ON big_users (signup_at);
CREATE INDEX big_events_time_idx ON big_events (occurred_at);
SELECT tablename, attname, round(correlation::numeric, 3) AS correlation FROM pg_stats
WHERE  (tablename, attname) IN (('big_users', 'signup_at'), ('big_users', 'user_id'), ('big_events', 'occurred_at'))
ORDER  BY tablename, attname;
```

```
CREATE INDEX
CREATE INDEX
 tablename  |   attname   | correlation
------------+-------------+-------------
 big_events | occurred_at |       1.000
 big_users  | signup_at   |       0.006
 big_users  | user_id     |       1.000
(3 rows)
```

`big_events` was inserted in time order: correlation 1. `big_users.signup_at` is scattered
(Day 73's generator wraps every 2,100 users): correlation ≈ 0. Watch what that does to a range of
29,000 events vs 14,000 users:

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN SELECT * FROM big_events WHERE occurred_at >= '2024-02-01' AND occurred_at < '2024-02-02';
EXPLAIN SELECT * FROM big_users WHERE signup_at >= '2024-03-10' AND signup_at < '2024-04-10';
RESET max_parallel_workers_per_gather;
```

```
SET
                                                                         QUERY PLAN
------------------------------------------------------------------------------------------------------------------------------------------------------------
 Index Scan using big_events_time_idx on big_events  (cost=0.43..1392.62 rows=29159 width=100)
   Index Cond: ((occurred_at >= '2024-02-01 00:00:00+00'::timestamp with time zone) AND (occurred_at < '2024-02-02 00:00:00+00'::timestamp with time zone))
(2 rows)

                                                                          QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_users  (cost=296.00..12605.87 rows=14398 width=53)
   Recheck Cond: ((signup_at >= '2024-03-10 00:00:00+00'::timestamp with time zone) AND (signup_at < '2024-04-10 00:00:00+00'::timestamp with time zone))
   ->  Bitmap Index Scan on big_users_signup_idx  (cost=0.00..292.41 rows=14398 width=0)
         Index Cond: ((signup_at >= '2024-03-10 00:00:00+00'::timestamp with time zone) AND (signup_at < '2024-04-10 00:00:00+00'::timestamp with time zone))
(4 rows)

RESET
```

The correlated column gets a plain `Index Scan` (consecutive entries hit the same pages, so the
planner costs them as nearly sequential). The scattered one gets a **bitmap** scan.

### Bitmap scans

A bitmap scan runs in two steps:

1. `Bitmap Index Scan`: walk the index and build an in-memory **bitmap** of the pages (and row
   positions) that contain matches. No table access yet.
2. `Bitmap Heap Scan`: visit those pages **in physical order**, each **once**, and return the
   matching rows.

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT avg(lifetime_value) FROM big_users WHERE signup_at >= '2024-03-10' AND signup_at < '2024-04-10';
```

```
                                                                             QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate (actual rows=1 loops=1)
   ->  Bitmap Heap Scan on big_users (actual rows=14756 loops=1)
         Recheck Cond: ((signup_at >= '2024-03-10 00:00:00+00'::timestamp with time zone) AND (signup_at < '2024-04-10 00:00:00+00'::timestamp with time zone))
         Heap Blocks: exact=638
         ->  Bitmap Index Scan on big_users_signup_idx (actual rows=14756 loops=1)
               Index Cond: ((signup_at >= '2024-03-10 00:00:00+00'::timestamp with time zone) AND (signup_at < '2024-04-10 00:00:00+00'::timestamp with time zone))
(6 rows)
```

14,756 rows, but only **638 pages** (`Heap Blocks: exact=638`), each read once in order. A plain
index scan would have jumped back and forth to fetch the same pages many times. Bitmaps are the
middle ground between "few rows: index scan" and "most rows: seq scan".

`Recheck Cond`: if the bitmap grows beyond `work_mem`, it stops remembering individual rows and
keeps only whole pages (`Heap Blocks: lossy=…`); then every row on those pages must be re-checked
against the condition. Exact bitmaps (as here) don't need the recheck, but the line is always
shown.

### Combining indexes: `BitmapAnd` and `BitmapOr`

Bitmaps can be combined before touching the table, so **two single-column indexes** can serve one
query:

```sql
CREATE INDEX big_users_country_idx ON big_users (country);
EXPLAIN SELECT * FROM big_users WHERE country = 'SE' AND signup_at >= '2024-03-10' AND signup_at < '2024-04-10';
```

```
CREATE INDEX
                                                                                     QUERY PLAN
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_users  (cost=853.45..3191.15 rows=737 width=53)
   Recheck Cond: ((signup_at >= '2024-03-10 00:00:00+00'::timestamp with time zone) AND (signup_at < '2024-04-10 00:00:00+00'::timestamp with time zone) AND (country = 'SE'::text))
   ->  BitmapAnd  (cost=853.45..853.45 rows=737 width=0)
         ->  Bitmap Index Scan on big_users_signup_idx  (cost=0.00..292.41 rows=14398 width=0)
               Index Cond: ((signup_at >= '2024-03-10 00:00:00+00'::timestamp with time zone) AND (signup_at < '2024-04-10 00:00:00+00'::timestamp with time zone))
         ->  Bitmap Index Scan on big_users_country_idx  (cost=0.00..560.42 rows=51200 width=0)
               Index Cond: (country = 'SE'::text)
(7 rows)
```

```sql
EXPLAIN SELECT * FROM big_users WHERE country = 'SE' OR signup_at < '2020-01-05';
```

```
                                                  QUERY PLAN
--------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_users  (cost=621.74..12903.49 rows=53019 width=53)
   Recheck Cond: ((country = 'SE'::text) OR (signup_at < '2020-01-05 00:00:00+00'::timestamp with time zone))
   ->  BitmapOr  (cost=621.74..621.74 rows=53117 width=0)
         ->  Bitmap Index Scan on big_users_country_idx  (cost=0.00..560.42 rows=51200 width=0)
               Index Cond: (country = 'SE'::text)
         ->  Bitmap Index Scan on big_users_signup_idx  (cost=0.00..34.80 rows=1917 width=0)
               Index Cond: (signup_at < '2020-01-05 00:00:00+00'::timestamp with time zone)
(7 rows)
```

`BitmapAnd` intersects the two page sets; `BitmapOr` unions them, which is how an `OR` across
different columns can use indexes at all. A composite index (Day 74) is usually faster for a
query you run constantly; bitmap combination is what makes ad-hoc combinations workable.

| Scan | Reads | Best when |
|---|---|---|
| `Seq Scan` | every page, in order | large share of rows; small tables |
| `Index Scan` | index entries + one table fetch per row, in index order | few rows; or many rows on a well-correlated column; `ORDER BY … LIMIT` |
| `Index Only Scan` | index entries only (plus heap for not-all-visible pages) | all needed columns in the index, table mostly vacuumed |
| `Bitmap Heap Scan` | index entries, then each needed page once, in physical order | medium selectivity; uncorrelated columns; combining indexes |

---

## Part 2 — Join algorithms

Every join is done by one of three algorithms, chosen per pair of inputs.

### Nested loop

```
for each row r in outer:
    for each row s in inner matching r:      ← ideally an index lookup
        emit (r, s)
```

Cost ≈ outer rows × (cost of one inner lookup). Brilliant when the outer side is **small** and the
inner side has an **index** on the join key; disastrous when the outer side is large (Day 75's
480,000-loop example). It's also the **only** algorithm for joins without an equality condition:

```sql
EXPLAIN SELECT count(*) FROM big_users a JOIN big_users b ON b.user_id BETWEEN a.user_id - 1 AND a.user_id + 1
WHERE  a.user_id <= 10;
```

```
                                                      QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------
 Finalize Aggregate  (cost=35323.60..35323.61 rows=1 width=8)
   ->  Gather  (cost=35323.38..35323.59 rows=2 width=8)
         Workers Planned: 2
         ->  Partial Aggregate  (cost=34323.38..34323.39 rows=1 width=8)
               ->  Nested Loop  (cost=0.43..33165.97 rows=462963 width=0)
                     ->  Parallel Seq Scan on big_users a  (cost=0.00..16693.33 rows=4 width=8)
                           Filter: (user_id <= 10)
                     ->  Index Only Scan using big_users_pkey on big_users b  (cost=0.43..3007.05 rows=111111 width=8)
                           Index Cond: ((user_id >= (a.user_id - 1)) AND (user_id <= (a.user_id + 1)))
(9 rows)
```

(A non-equi join, Day 32: `BETWEEN` can't be hashed or merged.)

### Hash join

```
build:  read the inner (smaller) input, put each row in a hash table keyed on the join column
probe:  read the outer input; for each row, look up its key in the hash table
```

Cost ≈ read both inputs once: **linear** in their sizes. Needs an **equality** join condition and
memory for the hash table (`work_mem`, or it splits into batches on disk, Day 76). The default
choice for joining large sets:

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN SELECT count(*) FROM big_orders o JOIN big_users u ON u.user_id = o.user_id;
RESET max_parallel_workers_per_gather;
```

```
SET
                                      QUERY PLAN
---------------------------------------------------------------------------------------
 Aggregate  (cost=204151.25..204151.26 rows=1 width=8)
   ->  Hash Join  (cost=37892.00..191651.39 rows=4999947 width=0)
         Hash Cond: (o.user_id = u.user_id)
         ->  Seq Scan on big_orders o  (cost=0.00..97663.47 rows=4999947 width=8)
         ->  Hash  (cost=21485.00..21485.00 rows=1000000 width=8)
               ->  Seq Scan on big_users u  (cost=0.00..21485.00 rows=1000000 width=8)
(6 rows)

RESET
```

The planner hashed `big_users` (the smaller side) and streamed all 5 million orders past it.

### Merge join

```
both inputs sorted on the join key:
walk them side by side, like merging two sorted lists, emitting matches
```

Cost ≈ read both inputs once **if they're already sorted** (e.g. by an index), plus the cost of
sorting them if not. Equality joins only. It appears when both sides come out of indexes on the
join keys:

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN SELECT count(*) FROM big_users u JOIN big_orders o ON o.order_id = u.user_id;
RESET max_parallel_workers_per_gather;
```

```
SET
                                                   QUERY PLAN
----------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=69527.36..69527.37 rows=1 width=8)
   ->  Merge Join  (cost=8.75..67027.36 rows=1000000 width=0)
         Merge Cond: (u.user_id = o.order_id)
         ->  Index Only Scan using big_users_pkey on big_users u  (cost=0.42..25980.42 rows=1000000 width=8)
         ->  Index Only Scan using big_orders_pkey on big_orders o  (cost=0.43..129847.64 rows=4999947 width=8)
(5 rows)

RESET
```

Both primary-key indexes deliver their rows in key order, so the join just walks them together. (A
nonsense join, users to orders by matching numbers, but it shows the algorithm.)

### The same join, three ways

With the `enable_*` switches you can see what the alternatives would have cost:

```sql
SET max_parallel_workers_per_gather = 0;
SET enable_hashjoin = off;
EXPLAIN SELECT count(*) FROM big_orders o JOIN big_users u ON u.user_id = o.user_id;
SET enable_memoize = off;
EXPLAIN SELECT count(*) FROM big_orders o JOIN big_users u ON u.user_id = o.user_id;
RESET enable_hashjoin;
RESET enable_memoize;
RESET max_parallel_workers_per_gather;
```

```
SET
SET
                                               QUERY PLAN
---------------------------------------------------------------------------------------------------------
 Aggregate  (cost=843848.29..843848.30 rows=1 width=8)
   ->  Nested Loop  (cost=0.43..831348.42 rows=4999947 width=0)
         ->  Seq Scan on big_orders o  (cost=0.00..97663.47 rows=4999947 width=8)
         ->  Memoize  (cost=0.43..0.45 rows=1 width=8)
               Cache Key: o.user_id
               Cache Mode: logical
               ->  Index Only Scan using big_users_pkey on big_users u  (cost=0.42..0.44 rows=1 width=8)
                     Index Cond: (user_id = o.user_id)
(8 rows)

SET
                                                 QUERY PLAN
-------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=919194.65..919194.66 rows=1 width=8)
   ->  Merge Join  (cost=791098.44..906694.78 rows=4999947 width=0)
         Merge Cond: (u.user_id = o.user_id)
         ->  Index Only Scan using big_users_pkey on big_users u  (cost=0.42..25980.42 rows=1000000 width=8)
         ->  Materialize  (cost=790718.61..815718.34 rows=4999947 width=8)
               ->  Sort  (cost=790718.61..803218.47 rows=4999947 width=8)
                     Sort Key: o.user_id
                     ->  Seq Scan on big_orders o  (cost=0.00..97663.47 rows=4999947 width=8)
(8 rows)

RESET
RESET
RESET
```

Without hash joins, the planner's next best is a **nested loop with `Memoize`** (PostgreSQL 14+): a
small cache in front of the inner index lookup, so a user who appears in many orders is looked up
once. Without that, a merge join that must first **sort** 5 million orders. The planner ranks them
hash join ≈ 204,000, nested loop ≈ 844,000, merge join ≈ 919,000 units. Real timings:

```sql
-- norun: real timings from the verification machine (single process, warm cache)
-- Hash Join                          1,369 ms
-- Nested Loop + Memoize              4,403 ms
-- Merge Join (with a 5M-row sort)    2,278 ms
-- Parallel Hash Join (3 processes)     702 ms
```

Reality agrees that the hash join is best by far, but puts the other two the **other way round**:
the merge join ran in half the nested loop's time, although its estimate was higher. Costs are a
**model** of the hardware (Day 75), and models are approximate: they're reliable for big
differences, not for close calls. That's why you measure with `EXPLAIN ANALYZE`.

| Algorithm | Cost shape | Needs | Wins when |
|---|---|---|---|
| Nested loop | outer rows × inner lookup | an index on the inner join key (or a tiny inner side) | small outer side; any join condition |
| Hash join | read both once (+ build) | `=` condition; memory for the smaller side | large, unsorted inputs |
| Merge join | read both once, if sorted | `=` condition; sorted inputs | inputs already sorted (indexes, or sorted for another reason) |

> **Rule:** when a plan is slow, check that the join algorithm matches the **actual** row counts.
> A nested loop over thousands of outer rows, or a hash join that builds a table of millions to
> join a handful, usually means the planner's estimate of a row count was wrong (Day 78).

---

## Part 3 — Sorting

| `Sort Method` | When |
|---|---|
| `quicksort` | everything fits in `work_mem` |
| `top-N heapsort` | `ORDER BY … LIMIT n`: keep only the best n |
| `external merge` | too big for `work_mem`: sorted runs on disk, merged (Day 76) |

PostgreSQL 13 added **Incremental Sort**: when the input is already sorted by a **prefix** of the
sort keys, it sorts only within each group of equal prefix values:

```sql
CREATE INDEX big_orders_user_idx ON big_orders (user_id);
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT order_id FROM big_orders WHERE user_id <= 20 ORDER BY user_id, placed_at LIMIT 5;
RESET max_parallel_workers_per_gather;
DROP INDEX big_orders_user_idx;
```

```
CREATE INDEX
SET
                                             QUERY PLAN
----------------------------------------------------------------------------------------------------
 Limit (actual rows=5 loops=1)
   ->  Incremental Sort (actual rows=5 loops=1)
         Sort Key: user_id, placed_at
         Presorted Key: user_id
         Full-sort Groups: 1  Sort Method: top-N heapsort  Average Memory: 25kB  Peak Memory: 25kB
         Pre-sorted Groups: 1  Sort Method: top-N heapsort  Average Memory: 25kB  Peak Memory: 25kB
         ->  Index Scan using big_orders_user_idx on big_orders (actual rows=5001 loops=1)
               Index Cond: (user_id <= 20)
(8 rows)

RESET
DROP INDEX
```

`Presorted Key: user_id`: the index delivers rows by `user_id`, so only `placed_at` within each
user needs sorting, and with `LIMIT 5`, only the first group or two. The index scan stopped after
about 5,000 rows instead of reading all 20 users' orders.

---

## Part 4 — Parallel query

One query can use several processes. The plan shows it as a `Gather` (or `Gather Merge`, which
keeps sort order) above **parallel-aware** nodes:

```sql
EXPLAIN SELECT count(*) FROM big_orders o JOIN big_users u ON u.user_id = o.user_id;
```

```
                                                QUERY PLAN
-----------------------------------------------------------------------------------------------------------
 Finalize Aggregate  (cost=120568.66..120568.67 rows=1 width=8)
   ->  Gather  (cost=120568.44..120568.65 rows=2 width=8)
         Workers Planned: 2
         ->  Partial Aggregate  (cost=119568.44..119568.45 rows=1 width=8)
               ->  Parallel Hash Join  (cost=22488.00..114360.11 rows=2083333 width=0)
                     Hash Cond: (o.user_id = u.user_id)
                     ->  Parallel Seq Scan on big_orders o  (cost=0.00..68497.33 rows=2083333 width=8)
                     ->  Parallel Hash  (cost=15651.67..15651.67 rows=416667 width=8)
                           ->  Parallel Seq Scan on big_users u  (cost=0.00..15651.67 rows=416667 width=8)
(9 rows)
```

```
Finalize Aggregate            ← leader: add the partial counts
  ->  Gather                  ← leader collects from the workers
        ->  Partial Aggregate ← each process counts its share
              ->  Parallel Hash Join
                    ->  Parallel Seq Scan on big_orders   ← processes split the pages between them
                    ->  Parallel Hash                     ← they build ONE shared hash table together
                          ->  Parallel Seq Scan on big_users
```

The `rows` estimates of parallel nodes are **per process** (5,000,000 / 2.4 ≈ 2,083,333: the leader
counts as a partial process). The settings:

```sql
SELECT name, setting, unit FROM pg_settings
WHERE  name IN ('max_parallel_workers_per_gather', 'max_parallel_workers', 'max_worker_processes',
                'parallel_setup_cost', 'parallel_tuple_cost', 'min_parallel_table_scan_size')
ORDER  BY name;
```

```
              name               | setting | unit
---------------------------------+---------+------
 max_parallel_workers            | 8       | ␀
 max_parallel_workers_per_gather | 2       | ␀
 max_worker_processes            | 8       | ␀
 min_parallel_table_scan_size    | 1024    | 8kB
 parallel_setup_cost             | 1000    | ␀
 parallel_tuple_cost             | 0.1     | ␀
(6 rows)
```

| Setting | Effect |
|---|---|
| `max_parallel_workers_per_gather` | workers one `Gather` may use (2 by default) |
| `max_parallel_workers`, `max_worker_processes` | caps for the whole server |
| `parallel_setup_cost`, `parallel_tuple_cost` | the planner's price for starting workers and passing rows to the leader |
| `min_parallel_table_scan_size` | tables smaller than this (8 MB = 1,024 pages) aren't scanned in parallel |

Small tables never get parallel plans:

```sql
EXPLAIN SELECT count(*) FROM orders;
```

```
                         QUERY PLAN
-------------------------------------------------------------
 Aggregate  (cost=1.75..1.76 rows=1 width=8)
   ->  Seq Scan on orders  (cost=0.00..1.60 rows=60 width=0)
(2 rows)
```

Parallelism isn't free: workers take CPU from other queries, `Workers Launched` can be fewer than
`Workers Planned` when the server is busy, and some things never run in parallel (most writes,
queries that call functions marked unsafe for parallel use, Day 91). It's a big win for large
analytical queries on an otherwise quiet server; under heavy concurrent load (Day 99), more
parallelism can make the whole system slower.

```sql
DROP INDEX big_users_signup_idx, big_events_time_idx, big_users_country_idx;
```

```
DROP INDEX
```

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Expecting an index scan for every indexed condition | Bitmap or seq scan chosen | Check selectivity and correlation |
| 2 | Ignoring correlation | Surprising plan choices | `pg_stats.correlation`; `CLUSTER` reorders once (Day 79) |
| 3 | Lossy bitmaps from tiny `work_mem` | Every row on many pages rechecked | Enough `work_mem` for the query |
| 4 | Nested loop with a large outer side | Millions of index lookups | Fix the row estimate; let a hash join happen |
| 5 | Hash join on a huge build side | Batches spill to disk | Filter the build side earlier; more `work_mem` for that query |
| 6 | Non-equi joins on big tables | Only nested loops are possible | Rewrite as ranges + indexes, or pre-bucket |
| 7 | Using `enable_* = off` in production | Every query loses that option | Diagnose with it; fix estimates/indexes instead |
| 8 | Expecting parallelism on small tables | Single process | Below `min_parallel_table_scan_size` it isn't worth it |
| 9 | Reading parallel `rows` as totals | Underestimating by the process count | Multiply by `loops` (Day 76) |

---

## Interview angles

- **Junior**: "Name the three join algorithms." → Nested loop, hash join, merge join.
- **Mid**: "When does PostgreSQL choose a hash join over a nested loop?" → Large inputs with an
  equality condition; nested loop when one side is small and the other indexed.
- **Mid**: "What's a bitmap heap scan, and why use it?" → Index → bitmap of pages → read each page
  once in physical order; medium selectivity, poorly correlated columns, combining indexes.
- **Senior**: "Explain the costs of the three join algorithms." → NL: O(outer × inner lookup); hash:
  O(N + M) with memory for the build side; merge: O(N + M) if sorted, plus sort cost otherwise.
- **Senior**: "A query got slower after the table doubled: the plan switched from hash join to nested
  loop. Why?" → Probably a misestimate (stale statistics or correlated predicates) making one side
  look tiny; check estimated vs actual rows, then `ANALYZE` or extended statistics (Day 78).

### 🏢 Reported in real interviews

- **Oracle, Microsoft, Google** (widely reported, DBMS theory): "explain nested loop, hash and merge
  joins and their complexity". Part 2.
- **Snowflake, Databricks** (reported, query engines): "how would you parallelise a hash join?" Part 4
  (a shared hash table built by several workers, as PostgreSQL's `Parallel Hash` does).

---

### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| statistics (`pg_stats`) | The sampled facts about each column (distinct values, common values, correlation) the planner estimates from. | `SELECT attname, n_distinct, correlation FROM pg_stats WHERE tablename = 'big_orders' AND attname = 'status';` | Day 78 |
| `CLUSTER` | A one-off rewrite of a table in the order of an index, raising that column's correlation; not maintained afterwards. | — | Day 79 |
| expression index | An index on a computed value such as `lower(email)`. | — | Day 79 |
| parallel-safe functions | Functions marked as safe to run inside parallel workers; unsafe ones prevent parallel plans. | `SELECT proname, proparallel FROM pg_proc WHERE proname = 'random';` | Day 91 |
| connection pooling / load | How many sessions run at once, and tools that share connections between clients. | `SHOW max_connections;` | Day 99 |
| materialized view | A stored query result, refreshed on demand, e.g. a precomputed dashboard. | — | Day 90 |

## Practice

> **Available:** everything from Days 1–76, plus `enable_hashjoin`, `enable_mergejoin`,
> `enable_nestloop`, `enable_memoize`, `enable_seqscan`, `enable_bitmapscan`, `enable_indexscan`
> **as diagnostic tools in your own session** (always `RESET` them).
>
> Drop every index you create.

### Section A — Drill (new concept only)

1. Show the correlation of `big_orders.placed_at` and `big_orders.order_id`. Predict which gets
   index scans for date ranges.
2. With an index on `big_orders (placed_at)`, `EXPLAIN` one day and one month of orders. Which
   scans?
3. `EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)` a bitmap scan and read `Heap Blocks`.
4. Create indexes on `big_users (plan)` and `big_users (country)` and show a `BitmapAnd` for
   `plan = 'enterprise' AND country = 'SE'`.
5. Show a `BitmapOr` for `plan = 'enterprise' OR country = 'SE'`.
6. Show a hash join between `big_orders` and `big_users` and name the build side.
7. Turn off hash joins and show the alternative plan and its estimated cost.
8. Show a merge join without changing any setting.
9. Show that a non-equi join uses a nested loop.
10. Find a query that produces an `Incremental Sort`.
11. Show `Workers Planned` for a `count(*)` of `big_events`, then make it run in one process.
12. Why does `EXPLAIN SELECT count(*) FROM customers` never show `Gather`?

### Section B — Combination (with Days 01–76)

13. For "the 10 most recent orders of user 6", design an index and show the plan is an index scan
    with no sort.
14. "Revenue per country for enterprise users": `EXPLAIN` it and explain each join and aggregate
    node.
15. With an index on `big_orders (placed_at)`, check the plan for 1 day, 1 month, 1 year (2024) and
    3 years (2022–2024) of orders. Where does it switch to a sequential scan?
16. Show, with costs, that a nested loop is the best plan for joining **10** specific orders to their
    users, and a hash join for joining **all** of them.
17. `EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)` a join where `Memoize` appears, and read
    its `Hits` and `Misses`.
18. Compare the estimated cost of `count(*)` of `big_orders` with `max_parallel_workers_per_gather`
    = 0, 2 and 4.

### Section C — Recall (Days 62, 70, 74, 76)

19. (Day 76) What does `Sort Method: external merge Disk: …` tell you, and one fix?
20. (Day 74) Which index serves `WHERE country = 'SE' ORDER BY signup_at LIMIT 10`?
21. (Day 70) Show that `[2025-01-01,2025-02-01)` and `[2025-02-01,2025-03-01)` are adjacent.
22. (Day 62) Why does `ALTER TABLE … ADD COLUMN x int DEFAULT 0` not rewrite the table?

### Section D — Challenge

23. Explain, with the cost formulas, why a hash join of 5 million orders to 1 million users is
    cheaper than a nested loop with an index lookup per order.
24. A query joins `orders` to `customers` with `ON lower(o.email) = lower(c.email)`. What join
    algorithms are possible, and what would make it fast?
25. A dashboard runs 200 copies of the same parallel query at once and the server's CPUs are pegged.
    Why might reducing `max_parallel_workers_per_gather` make it faster overall?

---

## Solutions

### Section A

**1.**
```sql
SELECT attname, round(correlation::numeric, 3) AS correlation FROM pg_stats
WHERE  tablename = 'big_orders' AND attname IN ('placed_at', 'order_id') ORDER BY attname;
```

```
  attname  | correlation
-----------+-------------
 order_id  |       1.000
 placed_at |       0.003
(2 rows)
```

`order_id` is in insertion order (1.0). `placed_at` wraps every 1,300 orders (Day 73's generator),
so it's nearly uncorrelated: expect bitmap scans for date ranges.

**2.**
```sql
CREATE INDEX big_orders_placed_idx ON big_orders (placed_at);
EXPLAIN (COSTS OFF) SELECT * FROM big_orders WHERE placed_at >= '2024-03-10' AND placed_at < '2024-03-11';
EXPLAIN (COSTS OFF) SELECT * FROM big_orders WHERE placed_at >= '2024-03-01' AND placed_at < '2024-04-01';
DROP INDEX big_orders_placed_idx;
```

```
CREATE INDEX
                                                                          QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_orders
   Recheck Cond: ((placed_at >= '2024-03-10 00:00:00+00'::timestamp with time zone) AND (placed_at < '2024-03-11 00:00:00+00'::timestamp with time zone))
   ->  Bitmap Index Scan on big_orders_placed_idx
         Index Cond: ((placed_at >= '2024-03-10 00:00:00+00'::timestamp with time zone) AND (placed_at < '2024-03-11 00:00:00+00'::timestamp with time zone))
(4 rows)

                                                                          QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_orders
   Recheck Cond: ((placed_at >= '2024-03-01 00:00:00+00'::timestamp with time zone) AND (placed_at < '2024-04-01 00:00:00+00'::timestamp with time zone))
   ->  Bitmap Index Scan on big_orders_placed_idx
         Index Cond: ((placed_at >= '2024-03-01 00:00:00+00'::timestamp with time zone) AND (placed_at < '2024-04-01 00:00:00+00'::timestamp with time zone))
(4 rows)

DROP INDEX
```

**3.**
```sql
CREATE INDEX big_users_signup_idx ON big_users (signup_at);
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT * FROM big_users WHERE signup_at >= '2021-06-01' AND signup_at < '2021-06-08';
DROP INDEX big_users_signup_idx;
```

```
CREATE INDEX
                                                                          QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_users (actual rows=3332 loops=1)
   Recheck Cond: ((signup_at >= '2021-06-01 00:00:00+00'::timestamp with time zone) AND (signup_at < '2021-06-08 00:00:00+00'::timestamp with time zone))
   Heap Blocks: exact=509
   ->  Bitmap Index Scan on big_users_signup_idx (actual rows=3332 loops=1)
         Index Cond: ((signup_at >= '2021-06-01 00:00:00+00'::timestamp with time zone) AND (signup_at < '2021-06-08 00:00:00+00'::timestamp with time zone))
(5 rows)

DROP INDEX
```

**4.**
```sql
CREATE INDEX big_users_plan_idx ON big_users (plan);
CREATE INDEX big_users_country_idx ON big_users (country);
EXPLAIN (COSTS OFF) SELECT * FROM big_users WHERE plan = 'enterprise' AND country = 'SE';
```

```
CREATE INDEX
CREATE INDEX
                    QUERY PLAN
--------------------------------------------------
 Bitmap Heap Scan on big_users
   Recheck Cond: (country = 'SE'::text)
   Filter: (plan = 'enterprise'::text)
   ->  Bitmap Index Scan on big_users_country_idx
         Index Cond: (country = 'SE'::text)
(5 rows)
```

If the planner prefers one index plus a `Filter`, that's its estimate that intersecting isn't worth
it: compare the costs with and without `country_idx`.

**5.**
```sql
EXPLAIN (COSTS OFF) SELECT * FROM big_users WHERE plan = 'enterprise' OR country = 'SE';
DROP INDEX big_users_plan_idx, big_users_country_idx;
```

```
                               QUERY PLAN
-------------------------------------------------------------------------
 Bitmap Heap Scan on big_users
   Recheck Cond: ((plan = 'enterprise'::text) OR (country = 'SE'::text))
   ->  BitmapOr
         ->  Bitmap Index Scan on big_users_plan_idx
               Index Cond: (plan = 'enterprise'::text)
         ->  Bitmap Index Scan on big_users_country_idx
               Index Cond: (country = 'SE'::text)
(7 rows)

DROP INDEX
```

**6.**
```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN (COSTS OFF) SELECT o.order_id, u.email FROM big_orders o JOIN big_users u ON u.user_id = o.user_id;
RESET max_parallel_workers_per_gather;
```

```
SET
              QUERY PLAN
--------------------------------------
 Hash Join
   Hash Cond: (o.user_id = u.user_id)
   ->  Seq Scan on big_orders o
   ->  Hash
         ->  Seq Scan on big_users u
(5 rows)

RESET
```

The build side is the input under `Hash`: `big_users`.

**7.**
```sql
SET max_parallel_workers_per_gather = 0;
SET enable_hashjoin = off;
EXPLAIN SELECT o.order_id, u.email FROM big_orders o JOIN big_users u ON u.user_id = o.user_id;
RESET enable_hashjoin;
RESET max_parallel_workers_per_gather;
```

```
SET
SET
                                            QUERY PLAN
---------------------------------------------------------------------------------------------------
 Merge Join  (cost=825286.26..952371.52 rows=5000000 width=30)
   Merge Cond: (u.user_id = o.user_id)
   ->  Index Scan using big_users_pkey on big_users u  (cost=0.42..37468.43 rows=1000000 width=30)
   ->  Materialize  (cost=824906.42..849906.42 rows=5000000 width=16)
         ->  Sort  (cost=824906.42..837406.42 rows=5000000 width=16)
               Sort Key: o.user_id
               ->  Seq Scan on big_orders o  (cost=0.00..97664.00 rows=5000000 width=16)
(7 rows)

RESET
RESET
```

**8.** Part 2's `big_users` ⋈ `big_orders` on `o.order_id = u.user_id`, or any join of two inputs
that both come out of indexes sorted on the join key.

**9.**
```sql
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_users a JOIN big_users b ON b.user_id > a.user_id AND b.user_id <= a.user_id + 2 WHERE a.user_id <= 5;
```

```
                                     QUERY PLAN
------------------------------------------------------------------------------------
 Aggregate
   ->  Nested Loop
         ->  Index Only Scan using big_users_pkey on big_users a
               Index Cond: (user_id <= 5)
         ->  Index Only Scan using big_users_pkey on big_users b
               Index Cond: ((user_id > a.user_id) AND (user_id <= (a.user_id + 2)))
(6 rows)
```

**10.** Part 3's query: an index on the first sort key, `ORDER BY` two keys, preferably with a
`LIMIT`.

**11.**
```sql
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_events;
SET max_parallel_workers_per_gather = 0;
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_events;
RESET max_parallel_workers_per_gather;
```

```
                                   QUERY PLAN
--------------------------------------------------------------------------------
 Finalize Aggregate
   ->  Gather
         Workers Planned: 2
         ->  Partial Aggregate
               ->  Parallel Index Only Scan using big_events_pkey on big_events
(5 rows)

SET
                        QUERY PLAN
-----------------------------------------------------------
 Aggregate
   ->  Index Only Scan using big_events_pkey on big_events
(2 rows)

RESET
```

**12.** `customers` is one page, far below `min_parallel_table_scan_size` (8 MB): starting workers
would cost far more than the scan.

### Section B

**13.**
```sql
CREATE INDEX big_orders_user_placed_idx ON big_orders (user_id, placed_at);
EXPLAIN (COSTS OFF) SELECT order_id, placed_at FROM big_orders WHERE user_id = 6 ORDER BY placed_at DESC LIMIT 10;
DROP INDEX big_orders_user_placed_idx;
```

```
CREATE INDEX
                                QUERY PLAN
--------------------------------------------------------------------------
 Limit
   ->  Index Scan Backward using big_orders_user_placed_idx on big_orders
         Index Cond: (user_id = 6)
(3 rows)

DROP INDEX
```

User 6 is one of the heavy users (about 5,000 orders), yet the query reads only 10 index entries.

**14.**
```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN (COSTS OFF)
SELECT u.country, sum(o.amount) FROM big_orders o JOIN big_users u ON u.user_id = o.user_id
WHERE  u.plan = 'enterprise' GROUP BY u.country;
RESET max_parallel_workers_per_gather;
```

```
SET
                       QUERY PLAN
---------------------------------------------------------
 HashAggregate
   Group Key: u.country
   ->  Hash Join
         Hash Cond: (o.user_id = u.user_id)
         ->  Seq Scan on big_orders o
         ->  Hash
               ->  Seq Scan on big_users u
                     Filter: (plan = 'enterprise'::text)
(8 rows)

RESET
```

Inside out: scan `big_users` keeping enterprise users and hash them (the build side); scan all
orders and probe the hash (the join); group the joined rows by country in a hash table
(`HashAggregate`).

**15.**
```sql
CREATE INDEX big_orders_placed_idx ON big_orders (placed_at);
SET max_parallel_workers_per_gather = 0;
EXPLAIN (COSTS OFF) SELECT avg(amount) FROM big_orders WHERE placed_at >= '2024-03-10' AND placed_at < '2024-03-11';
EXPLAIN (COSTS OFF) SELECT avg(amount) FROM big_orders WHERE placed_at >= '2024-03-01' AND placed_at < '2024-04-01';
EXPLAIN (COSTS OFF) SELECT avg(amount) FROM big_orders WHERE placed_at >= '2024-01-01' AND placed_at < '2025-01-01';
EXPLAIN (COSTS OFF) SELECT avg(amount) FROM big_orders WHERE placed_at >= '2022-01-01' AND placed_at < '2025-01-01';
RESET max_parallel_workers_per_gather;
DROP INDEX big_orders_placed_idx;
```

```
CREATE INDEX
SET
                                                                             QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate
   ->  Bitmap Heap Scan on big_orders
         Recheck Cond: ((placed_at >= '2024-03-10 00:00:00+00'::timestamp with time zone) AND (placed_at < '2024-03-11 00:00:00+00'::timestamp with time zone))
         ->  Bitmap Index Scan on big_orders_placed_idx
               Index Cond: ((placed_at >= '2024-03-10 00:00:00+00'::timestamp with time zone) AND (placed_at < '2024-03-11 00:00:00+00'::timestamp with time zone))
(5 rows)

                                                                             QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate
   ->  Bitmap Heap Scan on big_orders
         Recheck Cond: ((placed_at >= '2024-03-01 00:00:00+00'::timestamp with time zone) AND (placed_at < '2024-04-01 00:00:00+00'::timestamp with time zone))
         ->  Bitmap Index Scan on big_orders_placed_idx
               Index Cond: ((placed_at >= '2024-03-01 00:00:00+00'::timestamp with time zone) AND (placed_at < '2024-04-01 00:00:00+00'::timestamp with time zone))
(5 rows)

                                                                             QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate
   ->  Bitmap Heap Scan on big_orders
         Recheck Cond: ((placed_at >= '2024-01-01 00:00:00+00'::timestamp with time zone) AND (placed_at < '2025-01-01 00:00:00+00'::timestamp with time zone))
         ->  Bitmap Index Scan on big_orders_placed_idx
               Index Cond: ((placed_at >= '2024-01-01 00:00:00+00'::timestamp with time zone) AND (placed_at < '2025-01-01 00:00:00+00'::timestamp with time zone))
(5 rows)

                                                                        QUERY PLAN
----------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate
   ->  Seq Scan on big_orders
         Filter: ((placed_at >= '2022-01-01 00:00:00+00'::timestamp with time zone) AND (placed_at < '2025-01-01 00:00:00+00'::timestamp with time zone))
(3 rows)

RESET
DROP INDEX
```

Bitmap scans all the way up to a full year (28% of the orders); only the three-year range (about
84%) switches to a sequential scan. A bitmap scan reads each page at most once and in physical order,
so even for large fractions it's nearly as cheap as a sequential scan, until it would need almost
every page anyway. (A plain index scan on this uncorrelated column would have lost long before.)

**16.**
```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN SELECT o.order_id, u.email FROM big_orders o JOIN big_users u ON u.user_id = o.user_id WHERE o.order_id <= 10;
EXPLAIN SELECT count(u.email) FROM big_orders o JOIN big_users u ON u.user_id = o.user_id;
RESET max_parallel_workers_per_gather;
```

```
SET
                                         QUERY PLAN
--------------------------------------------------------------------------------------------
 Nested Loop  (cost=0.86..101.49 rows=11 width=30)
   ->  Index Scan using big_orders_pkey on big_orders o  (cost=0.43..8.62 rows=11 width=16)
         Index Cond: (order_id <= 10)
   ->  Index Scan using big_users_pkey on big_users u  (cost=0.42..8.44 rows=1 width=30)
         Index Cond: (user_id = o.user_id)
(5 rows)

                                       QUERY PLAN
----------------------------------------------------------------------------------------
 Aggregate  (cost=210010.06..210010.07 rows=1 width=8)
   ->  Hash Join  (cost=40821.00..197510.06 rows=5000000 width=22)
         Hash Cond: (o.user_id = u.user_id)
         ->  Seq Scan on big_orders o  (cost=0.00..97664.00 rows=5000000 width=8)
         ->  Hash  (cost=21485.00..21485.00 rows=1000000 width=30)
               ->  Seq Scan on big_users u  (cost=0.00..21485.00 rows=1000000 width=30)
(6 rows)

RESET
```

**17.**
```sql
SET max_parallel_workers_per_gather = 0;
SET enable_hashjoin = off;
SET enable_mergejoin = off;
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT count(*) FROM big_orders o JOIN big_users u ON u.user_id = o.user_id WHERE o.order_id <= 100000;
RESET enable_hashjoin;
RESET enable_mergejoin;
RESET max_parallel_workers_per_gather;
```

```
SET
SET
SET
                                            QUERY PLAN
---------------------------------------------------------------------------------------------------
 Aggregate (actual rows=1 loops=1)
   ->  Nested Loop (actual rows=100000 loops=1)
         ->  Index Scan using big_orders_pkey on big_orders o (actual rows=100000 loops=1)
               Index Cond: (order_id <= 100000)
         ->  Memoize (actual rows=1 loops=100000)
               Cache Key: o.user_id
               Cache Mode: logical
               Hits: 19800  Misses: 80200  Evictions: 5302  Overflows: 0  Memory Usage: 8193kB
               ->  Index Only Scan using big_users_pkey on big_users u (actual rows=1 loops=80200)
                     Index Cond: (user_id = o.user_id)
                     Heap Fetches: 0
(11 rows)

RESET
RESET
RESET
```

(With merge joins allowed, the planner preferred a merge join here; turning both off leaves the
nested loop.) `Hits: 19800` lookups were answered from the cache, a user already seen: the heavy users
(Day 76) who appear in many orders; `Misses: 80200` went to the index (`loops=80200` below it).
`Evictions` mean the cache filled its memory and dropped old entries.

**18.**
```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN SELECT count(*) FROM big_orders;
SET max_parallel_workers_per_gather = 2;
EXPLAIN SELECT count(*) FROM big_orders;
SET max_parallel_workers_per_gather = 4;
EXPLAIN SELECT count(*) FROM big_orders;
RESET max_parallel_workers_per_gather;
```

```
SET
                                QUERY PLAN
--------------------------------------------------------------------------
 Aggregate  (cost=110164.00..110164.01 rows=1 width=8)
   ->  Seq Scan on big_orders  (cost=0.00..97664.00 rows=5000000 width=0)
(2 rows)

SET
                                          QUERY PLAN
-----------------------------------------------------------------------------------------------
 Finalize Aggregate  (cost=74705.88..74705.89 rows=1 width=8)
   ->  Gather  (cost=74705.67..74705.88 rows=2 width=8)
         Workers Planned: 2
         ->  Partial Aggregate  (cost=73705.67..73705.68 rows=1 width=8)
               ->  Parallel Seq Scan on big_orders  (cost=0.00..68497.33 rows=2083333 width=0)
(5 rows)

SET
                                          QUERY PLAN
-----------------------------------------------------------------------------------------------
 Finalize Aggregate  (cost=64289.42..64289.43 rows=1 width=8)
   ->  Gather  (cost=64289.00..64289.41 rows=4 width=8)
         Workers Planned: 4
         ->  Partial Aggregate  (cost=63289.00..63289.01 rows=1 width=8)
               ->  Parallel Seq Scan on big_orders  (cost=0.00..60164.00 rows=1250000 width=0)
(5 rows)

RESET
```

More workers lower the estimated cost, until the per-worker setup cost outweighs the saving (and the
planner may decide to use fewer than allowed).

### Section C

**19.** The sort didn't fit in `work_mem` and wrote temporary files. Fixes: sort fewer or narrower
rows, an index that delivers the order, or more `work_mem` for that session (Day 76).

**20.** A composite index `(country, signup_at)`: equality column first, sort column second
(Day 74).

**21.**
```sql
SELECT daterange('2025-01-01', '2025-02-01') -|- daterange('2025-02-01', '2025-03-01') AS adjacent;
```

```
 adjacent
----------
 t
(1 row)
```

**22.** A non-volatile default is evaluated once and stored in the catalog; existing rows return it
without being rewritten (PostgreSQL 11+, Day 62).

### Section D

**23.** Hash join: read `big_users` once to build (11,485 pages + 1M rows of CPU), read `big_orders`
once to probe (47,664 pages + 5M rows), roughly 59,000 page reads, all sequential, plus per-row CPU:
about 200,000 cost units. Nested loop: 5 million inner lookups, each descending a 3-level B-tree
(~4 random page accesses in the worst case, at `random_page_cost` 4) plus per-row CPU: millions of
page accesses. Most are cached in practice (which is why its estimate is "only" 840,000, and why
`Memoize` helps), but it's still far more work than reading both tables once.

**24.** An equality on expressions is still an equality, so hash and merge joins are possible:
PostgreSQL computes `lower(email)` for both sides as it reads them. A nested loop with an index
lookup is possible only with an **expression index** on `lower(email)` (Day 79) on the inner table.
For speed: normalize emails on write (Day 66) so the join is on plain columns, index the inner
side's join column, and make sure both sides are filtered as early as possible.

**25.** Each query may start 2 workers, so 200 queries want 600 processes competing for the same CPU
cores, plus coordination overhead and contention for memory and I/O. Parallelism speeds up **one**
query on an idle machine; under full load it adds overhead without adding capacity. Lowering
parallelism (or `max_parallel_workers`) lets each query run single-process efficiently; better still,
cache or precompute the dashboard (Day 90) so 200 copies don't run at all.

---

## Day 77 Checklist

- [ ] I can explain how a seq scan, index scan, index-only scan and bitmap scan read data
- [ ] I can use `pg_stats.correlation` to explain index vs bitmap choices
- [ ] I can read `Heap Blocks` and `Recheck Cond`, and know what a lossy bitmap is
- [ ] I can explain `BitmapAnd`/`BitmapOr` combining indexes
- [ ] I can explain nested loop, hash join and merge join, their costs, and when each wins
- [ ] I know `Memoize`, and why non-equi joins need nested loops
- [ ] I can recognise `Incremental Sort`
- [ ] I can read parallel plans and name the settings that control them
- [ ] I use `enable_*` switches only to explore, never as a fix

---

## What's next

**Day 78 — Statistics and the planner.** Every choice today depended on **estimates**. Tomorrow:
where they come from (`ANALYZE`, `pg_stats`: most-common values, histograms, `n_distinct`,
correlation), how the planner turns them into selectivity, why correlated columns fool it, extended
statistics, join ordering, and a method for debugging bad estimates.
