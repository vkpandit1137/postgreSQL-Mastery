# Day 76 — `EXPLAIN ANALYZE` in Depth: Time, Loops, Buffers and Spills

> **Phase** 9 · Indexing & Performance
> **Level** Advanced
> **Time** 120–150 minutes
> **Prerequisites** Days 01–75
> **New concepts** `actual time=startup..total` (milliseconds, per loop) · `Planning Time`, `Execution Time` · timing overhead and `TIMING OFF` · loops: per-loop numbers, total work = per-loop × loops · `BUFFERS`: `shared hit`, `read`, `dirtied`, `written`, `temp read/written` · cold vs warm cache, and "read" isn't always the disk · the ring buffer for large sequential scans · `work_mem` and spills: `Sort Method` (quicksort, top-N heapsort, external merge), hash `Batches`, `HashAggregate` disk usage · `VERBOSE`, `SETTINGS`, `FORMAT JSON`, `WAL` · a method for reading slow plans · `auto_explain` (preview)

---

## Why this matters

Yesterday's estimates told you what PostgreSQL **expected**. Today's numbers tell you what it
**did**: how long each node took, how many times it ran, how many pages it found in memory and
how many it had to fetch, and whether a sort or hash ran out of memory and spilled to disk.
Those four things explain almost every slow query.

> **About the numbers in this file.** Timings and buffer counts differ on every machine and every
> run. Blocks that show them are marked `norun`: their output is a real run on the machine this file
> was verified on, shown as an example. Everything else (rows, loops, sort methods, memory and disk
> sizes) is reproducible and was checked exactly.

---

## Part 1 — Timing

```sql
-- norun: timings vary; real output from the verification machine
SET max_parallel_workers_per_gather = 0;
EXPLAIN ANALYZE SELECT count(*) FROM big_users WHERE country = 'SE';
```

```
 Aggregate  (cost=24113.00..24113.01 rows=1 width=8) (actual time=64.089..64.090 rows=1 loops=1)
   ->  Seq Scan on big_users  (cost=0.00..23985.00 rows=51200 width=0) (actual time=0.006..62.874 rows=50000 loops=1)
         Filter: (country = 'SE'::text)
         Rows Removed by Filter: 950000
 Planning Time: 0.032 ms
 Execution Time: 64.099 ms
```

- `actual time=0.006..62.874`: milliseconds until this node produced its **first** row, and until
  it produced its **last**. Like costs, a node's time **includes** its children's.
- `Planning Time`: choosing the plan. `Execution Time`: running it.
- Read where time **jumps**: the scan took 62.9 ms of the 64.1 ms, so the scan is the query.

(Parallel query is turned off in these examples so each node runs once; `SET` lasts for your
session.)

Measuring costs something: `EXPLAIN ANALYZE` reads the clock twice per row per node, which can make
a query with millions of fast rows look slower than it is. `TIMING OFF` keeps the row counts and
drops per-node times (the total `Execution Time` is still measured); that's why Day 75 used it.

---

## Part 2 — Loops

```sql
CREATE INDEX big_orders_user_idx ON big_orders (user_id);
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF)
SELECT u.user_id, o.order_id
FROM   big_users u JOIN big_orders o ON o.user_id = u.user_id
WHERE  u.user_id BETWEEN 2 AND 5;
RESET max_parallel_workers_per_gather;
DROP INDEX big_orders_user_idx;
```

```
CREATE INDEX
SET
                                                        QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------
 Nested Loop  (cost=0.86..751.89 rows=20 width=16) (actual rows=20 loops=1)
   ->  Index Only Scan using big_users_pkey on big_users u  (cost=0.42..4.50 rows=4 width=8) (actual rows=4 loops=1)
         Index Cond: ((user_id >= 2) AND (user_id <= 5))
         Heap Fetches: 0
   ->  Index Scan using big_orders_user_idx on big_orders o  (cost=0.43..186.39 rows=46 width=16) (actual rows=5 loops=4)
         Index Cond: (user_id = u.user_id)
(6 rows)

RESET
DROP INDEX
```

The inner `Index Scan` ran **4 times** (`loops=4`), once per user from the outer side, and returned
`actual rows=5` **each time**: 20 rows in total, matching the `Nested Loop`'s 20. Every per-node
number (`rows`, `time`, rows removed) is an **average per loop**. A line saying `actual time=0.05
rows=1 loops=200000` is 200,000 index lookups and about 10 seconds of work, not 0.05 ms.

> **Rule:** total work of a node ≈ its per-loop numbers × `loops`. A small inner node with a huge
> `loops` is the classic slow nested loop (Day 75, problem 23).

---

## Part 3 — `BUFFERS`: where the pages came from

`BUFFERS` reports the pages each node touched:

| Counter | Meaning |
|---|---|
| `shared hit` | page found in PostgreSQL's cache (shared buffers): no I/O |
| `shared read` | page not in shared buffers: requested from the operating system (its file cache, or the disk) |
| `shared dirtied` | page modified by this query (or hint bits set, Day 84) |
| `shared written` | page this query had to write out itself to free a buffer |
| `temp read/written` | pages of temporary files: sorts and hashes that spilled (Part 4) |

Run a query twice:

```sql
-- norun: buffer counts depend on what's already cached; real output from the verification machine
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, BUFFERS) SELECT count(*) FROM big_users WHERE country = 'SE';   -- first run
EXPLAIN (ANALYZE, BUFFERS) SELECT count(*) FROM big_users WHERE country = 'SE';   -- second run
```

```
 Aggregate  (…) (actual time=138.769..138.770 rows=1 loops=1)
   Buffers: shared read=11485
   ->  Seq Scan on big_users  (…) (actual time=0.190..136.516 rows=50000 loops=1)
         Buffers: shared read=11485
 Execution Time: 138.847 ms

 Aggregate  (…) (actual time=64.089..64.090 rows=1 loops=1)
   Buffers: shared hit=32 read=11453
   ->  Seq Scan on big_users  (…) (actual time=0.006..62.874 rows=50000 loops=1)
         Buffers: shared hit=32 read=11453
 Execution Time: 64.099 ms
```

What to take from it:

1. **hit + read = 11,485 both times**: exactly the table's page count (Day 73). The *total* pages a
   query touches is a property of the plan; how they split between hit and read depends on what was
   cached. That's what makes buffer counts so useful: they measure the work independently of
   timing noise.
2. The second run was twice as fast, yet still says `read`. A `read` is a request to the operating
   system, which may answer from **its** file cache in microseconds, not from disk. PostgreSQL can't
   tell the difference; the time can.
3. Why weren't the pages in shared buffers after the first run? A sequential scan of a table bigger
   than **a quarter of `shared_buffers`** (here 90 MB > 32 MB) uses a small **256 kB ring** of
   buffers instead, so one big scan can't evict everything else from the cache. Only 32 pages
   survived from the ring.

In practice: high `read` counts on a node that should touch few pages point to a missing index or
a bad plan; high counts on a node that *must* read a lot (a big scan) point to memory sizing
(Day 98).

---

## Part 4 — Memory and spills

Sorts and hash tables use memory up to **`work_mem`** (per sort or hash, per process):

```sql
SHOW work_mem;
```

```
 work_mem
----------
 4MB
(1 row)
```

### Sorts

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF) SELECT user_id FROM big_users WHERE country = 'SE' ORDER BY email;
RESET max_parallel_workers_per_gather;
```

```
SET
                                             QUERY PLAN
----------------------------------------------------------------------------------------------------
 Sort  (cost=27989.83..28117.83 rows=51200 width=30) (actual rows=50000 loops=1)
   Sort Key: email
   Sort Method: quicksort  Memory: 3964kB
   ->  Seq Scan on big_users  (cost=0.00..23985.00 rows=51200 width=30) (actual rows=50000 loops=1)
         Filter: (country = 'SE'::text)
         Rows Removed by Filter: 950000
(6 rows)

RESET
```

`Sort Method: quicksort Memory: 3964kB`: 50,000 rows sorted entirely in memory. Now give it less:

```sql
SET max_parallel_workers_per_gather = 0;
SET work_mem = '64kB';
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF) SELECT user_id FROM big_users WHERE country = 'SE' ORDER BY email;
RESET work_mem;
RESET max_parallel_workers_per_gather;
```

```
SET
SET
                                             QUERY PLAN
----------------------------------------------------------------------------------------------------
 Sort  (cost=31664.83..31792.83 rows=51200 width=30) (actual rows=50000 loops=1)
   Sort Key: email
   Sort Method: external merge  Disk: 2056kB
   ->  Seq Scan on big_users  (cost=0.00..23985.00 rows=51200 width=30) (actual rows=50000 loops=1)
         Filter: (country = 'SE'::text)
         Rows Removed by Filter: 950000
(6 rows)

RESET
RESET
```

`Sort Method: external merge Disk: 2056kB`: the data didn't fit, so PostgreSQL sorted chunks,
wrote them to **temporary files**, and merged them: the same result, much slower on large data.
(With `BUFFERS`, those files show up as `temp read`/`temp written`.)

When only the first few rows are needed, a third method appears:

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF) SELECT user_id FROM big_users WHERE country = 'SE' ORDER BY email LIMIT 10;
RESET max_parallel_workers_per_gather;
```

```
SET
                                                QUERY PLAN
----------------------------------------------------------------------------------------------------------
 Limit  (cost=25091.41..25091.44 rows=10 width=30) (actual rows=10 loops=1)
   ->  Sort  (cost=25091.41..25219.41 rows=51200 width=30) (actual rows=10 loops=1)
         Sort Key: email
         Sort Method: top-N heapsort  Memory: 25kB
         ->  Seq Scan on big_users  (cost=0.00..23985.00 rows=51200 width=30) (actual rows=50000 loops=1)
               Filter: (country = 'SE'::text)
               Rows Removed by Filter: 950000
(7 rows)

RESET
```

`top-N heapsort`: keep only the best 10 seen so far: tiny memory, no matter how many rows.

### Hashes

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF)
SELECT u.user_id, count(*) FROM big_users u JOIN big_orders o ON o.user_id = u.user_id
WHERE  u.country = 'SE' GROUP BY u.user_id;
RESET max_parallel_workers_per_gather;
```

```
SET
                                                   QUERY PLAN
-----------------------------------------------------------------------------------------------------------------
 HashAggregate  (cost=136694.06..137206.06 rows=51200 width=16) (actual rows=50000 loops=1)
   Group Key: u.user_id
   Batches: 1  Memory Usage: 4881kB
   ->  Hash Join  (cost=24625.00..135414.06 rows=256000 width=8) (actual rows=250000 loops=1)
         Hash Cond: (o.user_id = u.user_id)
         ->  Seq Scan on big_orders o  (cost=0.00..97664.00 rows=5000000 width=8) (actual rows=5000000 loops=1)
         ->  Hash  (cost=23985.00..23985.00 rows=51200 width=8) (actual rows=50000 loops=1)
               Buckets: 65536  Batches: 1  Memory Usage: 2466kB
               ->  Seq Scan on big_users u  (cost=0.00..23985.00 rows=51200 width=8) (actual rows=50000 loops=1)
                     Filter: (country = 'SE'::text)
                     Rows Removed by Filter: 950000
(11 rows)

RESET
```

`Hash … Batches: 1`: the hash table of Swedish users fit in memory. `HashAggregate … Batches: 1`:
so did the grouping. Squeeze `work_mem` again:

```sql
-- norun: the aggregate's "Disk Usage" varies by a few kB between runs; real output from the verification machine
SET max_parallel_workers_per_gather = 0;
SET work_mem = '1MB';
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF)
SELECT u.user_id, count(*) FROM big_users u JOIN big_orders o ON o.user_id = u.user_id
WHERE  u.country = 'SE' GROUP BY u.user_id;
RESET work_mem;
RESET max_parallel_workers_per_gather;
```

```
SET
SET
                                                   QUERY PLAN
-----------------------------------------------------------------------------------------------------------------
 HashAggregate  (cost=189278.06..191790.06 rows=51200 width=16) (actual rows=50000 loops=1)
   Group Key: u.user_id
   Planned Partitions: 4  Batches: 5  Memory Usage: 2097kB  Disk Usage: 7000kB
   ->  Hash Join  (cost=24825.00..174878.06 rows=256000 width=8) (actual rows=250000 loops=1)
         Hash Cond: (o.user_id = u.user_id)
         ->  Seq Scan on big_orders o  (cost=0.00..97664.00 rows=5000000 width=8) (actual rows=5000000 loops=1)
         ->  Hash  (cost=23985.00..23985.00 rows=51200 width=8) (actual rows=50000 loops=1)
               Buckets: 65536  Batches: 2  Memory Usage: 1497kB
               ->  Seq Scan on big_users u  (cost=0.00..23985.00 rows=51200 width=8) (actual rows=50000 loops=1)
                     Filter: (country = 'SE'::text)
                     Rows Removed by Filter: 950000
(11 rows)

RESET
RESET
```

`Batches: 2` on the hash: the join split its input into batches processed one at a time, writing
the rest to disk. `HashAggregate … Batches: 5 … Disk Usage`: the aggregate spilled too.

> **Reading spills:** `external merge`, `Disk:`, `Batches:` greater than 1, `Disk Usage`, `temp
> written`. Each means "this step didn't fit in `work_mem`". Fixes: fewer rows reaching the step
> (filter earlier, an index), or more `work_mem` **for that query** (`SET work_mem` in the session
> before it). Raising it globally is dangerous: every sort and hash in every connection may use that
> much (Day 98).

---

## Part 5 — More `EXPLAIN` options

### `VERBOSE`: the columns each node outputs

```sql
EXPLAIN (VERBOSE, COSTS OFF)
SELECT u.email, o.amount FROM big_users u JOIN big_orders o ON o.user_id = u.user_id WHERE o.order_id = 5;
```

```
                                            QUERY PLAN
---------------------------------------------------------------------------------------------------
 Nested Loop
   Output: u.email, o.amount
   Inner Unique: true
   ->  Index Scan using big_orders_pkey on public.big_orders o
         Output: o.order_id, o.user_id, o.placed_at, o.status, o.amount, o.currency, o.note
         Index Cond: (o.order_id = 5)
   ->  Index Scan using big_users_pkey on public.big_users u
         Output: u.user_id, u.email, u.country, u.signup_at, u.is_active, u.plan, u.lifetime_value
         Index Cond: (u.user_id = o.user_id)
(9 rows)
```

`Output:` lists the columns each node passes up, with schema-qualified table names. Useful for
spotting a node that carries wide columns it doesn't need (e.g. a big `jsonb` or TOASTed `text`,
Day 73).

### `SETTINGS`: which non-default settings shaped the plan

```sql
SET random_page_cost = 1.1;
EXPLAIN (SETTINGS, COSTS OFF) SELECT * FROM big_users WHERE user_id = 5;
RESET random_page_cost;
```

```
SET
                  QUERY PLAN
----------------------------------------------
 Index Scan using big_users_pkey on big_users
   Index Cond: (user_id = 5)
 Settings: random_page_cost = '1.1'
(3 rows)

RESET
```

Essential when someone sends you a plan from another server: a changed `work_mem` or
`random_page_cost` explains a lot.

### `FORMAT JSON` (and `YAML`, `XML`)

```sql
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF, FORMAT JSON) SELECT count(*) FROM big_users WHERE user_id < 100;
```

```
                  QUERY PLAN
-----------------------------------------------
 [                                            +
   {                                          +
     "Plan": {                                +
       "Node Type": "Aggregate",              +
       "Strategy": "Plain",                   +
       "Partial Mode": "Simple",              +
       "Parallel Aware": false,               +
       "Async Capable": false,                +
       "Startup Cost": 6.34,                  +
       "Total Cost": 6.35,                    +
       "Plan Rows": 1,                        +
       "Plan Width": 8,                       +
       "Actual Rows": 1,                      +
       "Actual Loops": 1,                     +
       "Plans": [                             +
         {                                    +
           "Node Type": "Index Only Scan",    +
           "Parent Relationship": "Outer",    +
           "Parallel Aware": false,           +
           "Async Capable": false,            +
           "Scan Direction": "Forward",       +
           "Index Name": "big_users_pkey",    +
           "Relation Name": "big_users",      +
           "Alias": "big_users",              +
           "Startup Cost": 0.42,              +
           "Total Cost": 6.10,                +
           "Plan Rows": 96,                   +
           "Plan Width": 0,                   +
           "Actual Rows": 99,                 +
           "Actual Loops": 1,                 +
           "Index Cond": "(user_id < 100)",   +
           "Rows Removed by Index Recheck": 0,+
           "Heap Fetches": 0                  +
         }                                    +
       ]                                      +
     },                                       +
     "Triggers": [                            +
     ]                                        +
   }                                          +
 ]
(1 row)
```

The same information, machine-readable: what plan-visualisation tools (such as explain.depesz.com
or explain.dalibo.com) take as input, and what you'd store when collecting plans automatically.

### Others

| Option | Shows |
|---|---|
| `WAL` (with `ANALYZE`) | write-ahead log records and bytes generated (Day 100), for writes |
| `SUMMARY` | planning and execution time (on by default with `ANALYZE`) |
| `COSTS`, `TIMING` | turn estimates / per-node times off |
| `GENERIC_PLAN` (PostgreSQL 16) | the plan for a query with `$1` parameters, without values |

PostgreSQL 18 adds `BUFFERS` to `EXPLAIN ANALYZE` automatically. The `auto_explain` extension logs
the plans of slow queries as they run in production (Days 103–104).

---

## Part 6 — A method for slow plans

1. **Run `EXPLAIN (ANALYZE, BUFFERS)`** on realistic data, on the real server if possible (inside
   `BEGIN … ROLLBACK` for writes, Day 82).
2. **Find where the time goes.** Walk the tree; the node whose own time (its time minus its
   children's) is largest, multiplied by `loops`, is the hot spot.
3. **Compare estimated and actual rows** at that node and below. A 10× or larger miss means the
   planner chose blind: fix the estimate (Day 78) before anything else.
4. **Look at the access path**: a `Seq Scan` with a big `Rows Removed by Filter` (missing index or
   non-sargable condition, Day 74); an index scan with huge `loops` (should have been a hash join).
5. **Look at memory**: spills (`external merge`, `Batches` > 1, `temp written`).
6. **Look at buffers**: total pages touched vs what the result needs.
7. Change **one** thing, re-run, compare.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Reading per-loop times as totals | Missing the expensive node | Multiply by `loops` |
| 2 | Timing on a cold cache vs a warm one | Contradictory results | Run twice; compare buffers, not just time |
| 3 | Assuming `read` means disk | Misjudging I/O | It's an OS request: OS cache or disk |
| 4 | Ignoring `external merge` / `Batches` > 1 | Slow spills | Fewer rows, or more `work_mem` for that query |
| 5 | Raising `work_mem` globally | Memory exhaustion under load | Per session or per query (Day 98) |
| 6 | Timing overhead on huge row counts | `ANALYZE` slower than the real query | `TIMING OFF` |
| 7 | `EXPLAIN ANALYZE` of writes on real data | The changes happen | `BEGIN … ROLLBACK` |
| 8 | Plans from another server without `SETTINGS` | Wrong conclusions | Include `SETTINGS` |
| 9 | Optimising the query that's slow once | Wasted effort | Find the queries that cost most in total (`pg_stat_statements`, Day 80) |

---

## Interview angles

- **Junior**: "`EXPLAIN` vs `EXPLAIN ANALYZE`?" → Estimated plan vs actually running it and reporting
  real rows and times.
- **Mid**: "What does `Buffers: shared hit=… read=…` tell you?" → Pages from PostgreSQL's cache vs
  requested from the OS; the total is the I/O work of the plan.
- **Mid**: "What does `Sort Method: external merge` mean?" → The sort didn't fit in `work_mem` and
  spilled to temporary files.
- **Senior**: "A query is fast in the morning and slow in the afternoon." → Cache state (buffers),
  concurrent load, parameter-dependent plans, autovacuum/statistics timing, lock waits (Day 86).
  Collect `EXPLAIN (ANALYZE, BUFFERS)` in both states and compare.
- **Senior**: "How do you capture bad plans in production?" → `auto_explain` with a duration
  threshold, `pg_stat_statements` to find heavy queries, then reproduce with `EXPLAIN (ANALYZE,
  BUFFERS)`.

### 🏢 Reported in real interviews

- **GitLab, Atlassian, Shopify** (reported, backend/SRE; GitLab's public handbook documents its
  query-review process with `EXPLAIN (ANALYZE, BUFFERS)`): "walk me through this `EXPLAIN ANALYZE`
  output". Parts 1–4 and 6.
- **Amazon (RDS), Microsoft (Azure Database)** (reported, database support engineering): "what does
  `work_mem` control and what happens when a sort exceeds it?" Part 4.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| `pg_stat_statements` | An optional extension that records every query run, how often and how long it took. | `SELECT * FROM pg_stat_statements;` → `relation "pg_stat_statements" does not exist` — it has to be installed first. | Day 80 |
| lock | A marker a session places on a row or table so that others can't change it at the same moment. | — | Day 86 |
| VACUUM / autovacuum | PostgreSQL’s clean-up process: it reclaims the space left by updated and deleted rows; autovacuum runs it automatically. | `SELECT relname, last_autovacuum FROM pg_stat_user_tables;` | Day 85 |
| transaction (`BEGIN … ROLLBACK`) | A group of statements that succeed or fail as one unit; `ROLLBACK` undoes them. | — | Day 82 |
| `auto_explain` | An extension that logs the plans of queries slower than a threshold, in production. | — | Day 104 |
| write-ahead log (WAL) | The journal of every change, written before the change itself. | `SELECT pg_current_wal_lsn();` | Day 100 |
| statistics (`pg_stats`) | The sampled value distributions the planner estimates rows from. | `SELECT attname, n_distinct FROM pg_stats WHERE tablename = 'big_orders' AND attname = 'status';` | Day 78 |
| materialized view | A query whose result is stored and refreshed on demand, e.g. a precomputed report. | — | Day 90 |

---

## Practice

> **Available:** everything from Days 1–75, plus all `EXPLAIN` options above, and `SET`/`RESET` of
> `work_mem`, `max_parallel_workers_per_gather` and the cost settings in your own session.
>
> Your timings and buffer counts will differ from anyone else's: answer from **your** output. Drop
> any index you create.

### Section A — Drill (new concept only)

1. `EXPLAIN ANALYZE` a full `count(*)` of `big_orders`. Which node took the time?
2. Run it twice with `BUFFERS`. Do hit + read stay the same? Does the split change?
3. Find a query where `Planning Time` is larger than `Execution Time`. (Hint: a primary-key lookup.)
4. With `TIMING OFF`, run the query of Part 2. Which node has `loops` > 1?
5. Show `Sort Method: quicksort` for sorting 1,000 users by email.
6. Make the same sort spill with a small `work_mem`.
7. Show `top-N heapsort` for the 5 latest `big_orders` by `placed_at` (no index on `placed_at`).
8. Show a hash join's `Buckets`, `Batches` and `Memory Usage`.
9. `EXPLAIN (VERBOSE, COSTS OFF)` a query and list the output columns of each node.
10. Set `work_mem = '8MB'` and show it in `EXPLAIN (SETTINGS)`. Reset it.
11. Get a plan in `FORMAT JSON` and find `"Actual Rows"` of the top node.
12. Explain why `EXPLAIN (ANALYZE, TIMING OFF)` can be faster than `EXPLAIN ANALYZE` of the same query.

### Section B — Combination (with Days 01–75)

13. "Total amount per currency over `big_orders`": `EXPLAIN (ANALYZE, BUFFERS)`, then say which node
    dominates and whether anything spilled.
14. Compare buffers for `SELECT * FROM big_users WHERE user_id = 777` and `... WHERE email =
    'user777@example.com'` (no email index). What does the difference mean?
15. Same email lookup after creating an index on `email`: how many buffers now? Drop the index.
16. Find the smallest `work_mem` (try 4MB, 2MB, 1MB, 512kB) at which Part 4's sort still uses
    quicksort.
17. A nested loop with 100 outer rows and an inner index scan of 5 rows per loop: what's the total
    number of inner rows? Check with `EXPLAIN ANALYZE` on `big_users` ⋈ `big_orders` for users 1–100
    (with an index on `big_orders (user_id)`, dropped afterwards).
18. Use `EXPLAIN (ANALYZE, BUFFERS)` inside `BEGIN … ROLLBACK` on an `UPDATE` of one `big_orders`
    row, and show the row is unchanged afterwards. (Transactions are Day 82; for this you only need
    to know that `ROLLBACK` undoes the statement.)

### Section C — Recall (Days 61, 69, 73, 75)

19. (Day 75) Compute the cost of a full scan of `big_events` from `pg_class`.
20. (Day 73) Why does `VACUUM` not shrink a table file?
21. (Day 69) Users 10, 20 and 30 with `= ANY`, passing the IDs as one array.
22. (Day 61) Why does `INSERT … ON CONFLICT DO UPDATE` fail if the same key appears twice in one
    statement?

### Section D — Challenge

23. A report query takes 40 s. `EXPLAIN (ANALYZE, BUFFERS)` shows a `Sort` with `external merge
    Disk: 3500000kB` and a `Hash Join` with `Batches: 64`. What's happening, and what are three ways to
    fix it?
24. Two runs of the same query: 12 s with `shared read=900000`, 0.8 s with `shared hit=900000`.
    Which number would you optimise against, and how?
25. Explain why a `Nested Loop` whose inner side shows `actual time=0.004..0.004 rows=1
    loops=2000000` can be the slowest part of a plan.

---

## Solutions

Answers with timings or buffers show the **shape** to look for; your numbers will differ.

### Section A

**1.** `EXPLAIN ANALYZE SELECT count(*) FROM big_orders;` The scan (sequential, or a parallel
index-only scan of the primary key, Day 75) takes almost all the time; the aggregate on top adds
little.

**2.** `EXPLAIN (ANALYZE, BUFFERS) SELECT count(*) FROM big_orders;` twice: hit + read is the same
(the plan touches the same pages); the split moves toward `hit` if pages stayed in shared buffers,
and stays mostly `read` for a big sequential scan (the ring buffer, Part 3).

**3.** `EXPLAIN ANALYZE SELECT * FROM big_users WHERE user_id = 5;` Execution is a few hundredths of a
millisecond; planning (choosing among indexes, looking up statistics) can take longer, especially on
the first run in a session.

**4.**
```sql
CREATE INDEX big_orders_user_idx ON big_orders (user_id);
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF)
SELECT u.user_id, o.order_id FROM big_users u JOIN big_orders o ON o.user_id = u.user_id WHERE u.user_id BETWEEN 2 AND 5;
RESET max_parallel_workers_per_gather;
DROP INDEX big_orders_user_idx;
```

```
CREATE INDEX
SET
                                                        QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------
 Nested Loop  (cost=0.86..751.89 rows=20 width=16) (actual rows=20 loops=1)
   ->  Index Only Scan using big_users_pkey on big_users u  (cost=0.42..4.50 rows=4 width=8) (actual rows=4 loops=1)
         Index Cond: ((user_id >= 2) AND (user_id <= 5))
         Heap Fetches: 0
   ->  Index Scan using big_orders_user_idx on big_orders o  (cost=0.43..186.39 rows=46 width=16) (actual rows=5 loops=4)
         Index Cond: (user_id = u.user_id)
(6 rows)

RESET
DROP INDEX
```

The inner index scan on `big_orders`: `loops=4`.

**5.**
```sql
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF) SELECT user_id FROM big_users WHERE user_id <= 1000 ORDER BY email;
```

```
                                                     QUERY PLAN
---------------------------------------------------------------------------------------------------------------------
 Sort  (cost=92.52..94.95 rows=970 width=30) (actual rows=1000 loops=1)
   Sort Key: email
   Sort Method: quicksort  Memory: 79kB
   ->  Index Scan using big_users_pkey on big_users  (cost=0.42..44.40 rows=970 width=30) (actual rows=1000 loops=1)
         Index Cond: (user_id <= 1000)
(5 rows)
```

**6.**
```sql
SET work_mem = '64kB';
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF) SELECT user_id, email, country, plan FROM big_users WHERE user_id <= 5000 ORDER BY email;
RESET work_mem;
```

```
SET
                                                      QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------
 Sort  (cost=630.04..642.16 rows=4848 width=38) (actual rows=5000 loops=1)
   Sort Key: email
   Sort Method: external merge  Disk: 256kB
   ->  Index Scan using big_users_pkey on big_users  (cost=0.42..200.27 rows=4848 width=38) (actual rows=5000 loops=1)
         Index Cond: (user_id <= 5000)
(5 rows)

RESET
```

(1,000 narrow rows fit in even 64 kB; 5,000 wider ones don't.)

**7.**
```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF) SELECT order_id, placed_at FROM big_orders ORDER BY placed_at DESC LIMIT 5;
RESET max_parallel_workers_per_gather;
```

```
SET
                                                  QUERY PLAN
---------------------------------------------------------------------------------------------------------------
 Limit  (cost=180712.20..180712.21 rows=5 width=16) (actual rows=5 loops=1)
   ->  Sort  (cost=180712.20..193212.20 rows=5000000 width=16) (actual rows=5 loops=1)
         Sort Key: placed_at DESC
         Sort Method: top-N heapsort  Memory: 25kB
         ->  Seq Scan on big_orders  (cost=0.00..97664.00 rows=5000000 width=16) (actual rows=5000000 loops=1)
(5 rows)

RESET
```

**8.**
```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF)
SELECT count(*) FROM big_orders o JOIN big_users u ON u.user_id = o.user_id WHERE u.plan = 'enterprise';
RESET max_parallel_workers_per_gather;
```

```
SET
                                                    QUERY PLAN
-------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=138344.06..138344.07 rows=1 width=8) (actual rows=1 loops=1)
   ->  Hash Join  (cost=25770.00..136559.06 rows=714000 width=0) (actual rows=716425 loops=1)
         Hash Cond: (o.user_id = u.user_id)
         ->  Seq Scan on big_orders o  (cost=0.00..97664.00 rows=5000000 width=8) (actual rows=5000000 loops=1)
         ->  Hash  (cost=23985.00..23985.00 rows=142800 width=8) (actual rows=142857 loops=1)
               Buckets: 262144  Batches: 1  Memory Usage: 7629kB
               ->  Seq Scan on big_users u  (cost=0.00..23985.00 rows=142800 width=8) (actual rows=142857 loops=1)
                     Filter: (plan = 'enterprise'::text)
                     Rows Removed by Filter: 857143
(9 rows)

RESET
```

**9.**
```sql
EXPLAIN (VERBOSE, COSTS OFF) SELECT country, count(*) FROM big_users WHERE is_active GROUP BY country;
```

```
                                              QUERY PLAN
-------------------------------------------------------------------------------------------------------
 Finalize GroupAggregate
   Output: country, count(*)
   Group Key: big_users.country
   ->  Gather Merge
         Output: country, (PARTIAL count(*))
         Workers Planned: 2
         ->  Sort
               Output: country, (PARTIAL count(*))
               Sort Key: big_users.country
               ->  Partial HashAggregate
                     Output: country, PARTIAL count(*)
                     Group Key: big_users.country
                     ->  Parallel Seq Scan on public.big_users
                           Output: user_id, email, country, signup_at, is_active, plan, lifetime_value
                           Filter: big_users.is_active
(15 rows)
```

The aggregates output only `country` and the (partial) count, but the scan outputs **every**
column: passing a whole row up unchanged is cheaper than building a new, narrower one, so scans skip
that step when the parent doesn't need it. `VERBOSE` shows exactly this kind of detail.

**10.**
```sql
SET work_mem = '8MB';
EXPLAIN (SETTINGS, COSTS OFF) SELECT count(*) FROM big_users;
RESET work_mem;
```

```
SET
                    QUERY PLAN
--------------------------------------------------
 Finalize Aggregate
   ->  Gather
         Workers Planned: 2
         ->  Partial Aggregate
               ->  Parallel Seq Scan on big_users
 Settings: work_mem = '8MB'
(6 rows)

RESET
```

**11.**
```sql
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF, FORMAT JSON) SELECT * FROM big_users WHERE user_id <= 3;
```

```
                QUERY PLAN
------------------------------------------
 [                                       +
   {                                     +
     "Plan": {                           +
       "Node Type": "Index Scan",        +
       "Parallel Aware": false,          +
       "Async Capable": false,           +
       "Scan Direction": "Forward",      +
       "Index Name": "big_users_pkey",   +
       "Relation Name": "big_users",     +
       "Alias": "big_users",             +
       "Startup Cost": 0.42,             +
       "Total Cost": 8.48,               +
       "Plan Rows": 3,                   +
       "Plan Width": 53,                 +
       "Actual Rows": 3,                 +
       "Actual Loops": 1,                +
       "Index Cond": "(user_id <= 3)",   +
       "Rows Removed by Index Recheck": 0+
     },                                  +
     "Triggers": [                       +
     ]                                   +
   }                                     +
 ]
(1 row)
```

**12.** Per-node timing reads the system clock twice for every row passing through every node; with
millions of rows that adds real overhead. `TIMING OFF` counts rows without clock calls.

### Section B

**13.** `EXPLAIN (ANALYZE, BUFFERS) SELECT currency, sum(amount) FROM big_orders GROUP BY currency;`
The scan of `big_orders` (≈47,664 pages, hit + read) dominates; the aggregate has 4 groups, so its
hash table is tiny: `Batches: 1`, nothing spills.

**14.** The primary-key lookup touches about 4 pages (3 index levels + 1 heap page, Day 74); the email
search touches all 11,485 table pages. The difference **is** the value of an index for that query.

**15.**
```sql
CREATE INDEX big_users_email_idx ON big_users (email);
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT * FROM big_users WHERE email = 'user777@example.com';
DROP INDEX big_users_email_idx;
```

```
CREATE INDEX
                                QUERY PLAN
---------------------------------------------------------------------------
 Index Scan using big_users_email_idx on big_users (actual rows=1 loops=1)
   Index Cond: (email = 'user777@example.com'::text)
(2 rows)

DROP INDEX
```

With `BUFFERS` you'd see about 4 pages again (3 for the index, 1 for the row).

**16.**
```sql
SET max_parallel_workers_per_gather = 0;
SET work_mem = '4MB';
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT user_id FROM big_users WHERE country = 'SE' ORDER BY email;
SET work_mem = '2MB';
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT user_id FROM big_users WHERE country = 'SE' ORDER BY email;
RESET work_mem;
RESET max_parallel_workers_per_gather;
```

```
SET
SET
                       QUERY PLAN
---------------------------------------------------------
 Sort (actual rows=50000 loops=1)
   Sort Key: email
   Sort Method: quicksort  Memory: 3964kB
   ->  Seq Scan on big_users (actual rows=50000 loops=1)
         Filter: (country = 'SE'::text)
         Rows Removed by Filter: 950000
(6 rows)

SET
                       QUERY PLAN
---------------------------------------------------------
 Sort (actual rows=50000 loops=1)
   Sort Key: email
   Sort Method: external merge  Disk: 2008kB
   ->  Seq Scan on big_users (actual rows=50000 loops=1)
         Filter: (country = 'SE'::text)
         Rows Removed by Filter: 950000
(6 rows)

RESET
RESET
```

The in-memory sort needed 3,964 kB (Part 4), so 4 MB is just enough and 2 MB spills.

**17.**
```sql
CREATE INDEX big_orders_user_idx ON big_orders (user_id);
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT u.user_id, o.order_id FROM big_users u JOIN big_orders o ON o.user_id = u.user_id WHERE u.user_id BETWEEN 1 AND 100;
RESET max_parallel_workers_per_gather;
DROP INDEX big_orders_user_idx;
```

```
CREATE INDEX
SET
                                       QUERY PLAN
-----------------------------------------------------------------------------------------
 Nested Loop (actual rows=100400 loops=1)
   ->  Index Only Scan using big_users_pkey on big_users u (actual rows=100 loops=1)
         Index Cond: ((user_id >= 1) AND (user_id <= 100))
         Heap Fetches: 0
   ->  Index Scan using big_orders_user_idx on big_orders o (actual rows=1004 loops=100)
         Index Cond: (user_id = u.user_id)
(6 rows)

RESET
DROP INDEX
```

`loops=100` and an average per loop above 5: users 1, 6, 11, … are the heavy users of the skewed
data (about 5,000 orders each), so the per-loop average is far from typical. **Per-loop averages
hide skew**; this is why the total matters.

**18.**
```sql
BEGIN;
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) UPDATE big_orders SET status = 'cancelled' WHERE order_id = 2;
ROLLBACK;
SELECT order_id, status FROM big_orders WHERE order_id = 2;
```

```
BEGIN
                                  QUERY PLAN
------------------------------------------------------------------------------
 Update on big_orders (actual rows=0 loops=1)
   ->  Index Scan using big_orders_pkey on big_orders (actual rows=1 loops=1)
         Index Cond: (order_id = 2)
(3 rows)

ROLLBACK
 order_id |  status
----------+-----------
        2 | delivered
(1 row)
```

### Section C

**19.**
```sql
SELECT relpages, reltuples, round((relpages * 1.0 + reltuples * 0.01)::numeric, 2) AS computed FROM pg_class WHERE relname = 'big_events';
```

```
 relpages |  reltuples   | computed
----------+--------------+-----------
   166667 | 1.000002e+07 | 266667.20
(1 row)
```

**20.** `VACUUM` marks dead tuples' space as reusable within the existing pages; it only truncates
completely empty pages at the very **end** of the file. Shrinking needs a rewrite (`VACUUM FULL`,
Day 73).

**21.**
```sql
SELECT user_id, country FROM big_users WHERE user_id = ANY ('{10,20,30}'::bigint[]) ORDER BY user_id;
```

```
 user_id | country
---------+---------
      10 | ES
      20 | US
      30 | ES
(3 rows)
```

**22.** One `DO UPDATE` statement may not change the same row twice: which of the two values should
win would depend on processing order, so PostgreSQL raises *cannot affect row a second time*.
Deduplicate the input first (Day 61).

### Section D

**23.** Both the sort (3.5 GB of temporary files) and the hash join (64 batches) ran far beyond
`work_mem`: the query moves a huge amount of data through memory-limited steps, and most of the 40 s
is temp-file I/O. Fixes: (1) **reduce the rows** reaching those nodes: filter or aggregate earlier,
select fewer columns (narrower rows), join on pre-aggregated data (Day 34); (2) an **index** that
delivers rows already sorted, or makes the join a cheap lookup; (3) raise `work_mem` **for this
report's session only** (`SET work_mem = '512MB'` before running it), if the server has the memory.
Also check estimates: a hash join with 64 batches often means the planner expected far fewer rows.

**24.** Optimise against **work** (pages touched: hit + read = 900,000 in both runs), not the warm
time. The warm 0.8 s depends on luck (the data was cached); in production it may well run cold, or
evict other data. Reduce the pages the plan touches: an index, a more selective plan, fewer columns,
or a precomputed summary (Day 90).

**25.** The per-loop time is tiny (4 µs) but it ran **2 million** times: about 8 s in total, plus the
overhead of each loop. Two million index lookups are random page accesses. A hash join reading both
sides once would almost certainly be faster; the nested loop was probably chosen because the planner
expected far fewer outer rows (compare the outer node's estimated and actual rows, Day 78).

---

## Day 76 Checklist

- [ ] I can read `actual time=startup..total` and find where time jumps
- [ ] I multiply per-loop numbers by `loops`
- [ ] I can explain `shared hit` vs `read`, and why `read` isn't always the disk
- [ ] I use hit + read as a stable measure of a plan's work
- [ ] I know large sequential scans use a ring buffer
- [ ] I can recognise sort and hash spills, and fix them without raising `work_mem` globally
- [ ] I can use `VERBOSE`, `SETTINGS` and `FORMAT JSON`
- [ ] I have a step-by-step method for reading a slow plan

---

## What's next

**Day 77 — Scans and join algorithms.** You've seen `Seq Scan`, `Index Scan`, `Bitmap Heap Scan`,
`Nested Loop` and `Hash Join` appear; tomorrow you learn exactly how each works, what it costs, when
the planner picks it, and how parallel query divides the work.
