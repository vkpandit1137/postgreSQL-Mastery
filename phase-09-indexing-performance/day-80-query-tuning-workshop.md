# Day 80 — Query Tuning Workshop

> **Phase** 9 · Indexing & Performance
> **Level** Advanced
> **Time** 180 minutes
> **Prerequisites** Days 01–79
> **New concepts** a tuning routine · `statement_timeout` as a safety net · `pg_stat_statements`: finding the queries that matter (normalized queries, `calls`, `total_exec_time`, `mean_exec_time`, `rows`, buffers), enabling it (`shared_preload_libraries`) · twelve anti-patterns and their fixes: deep `OFFSET` → keyset pagination · `count(*)` for existence → `EXISTS` · `NOT IN (subquery)` → `NOT EXISTS` · correlated subqueries (when they're fine) · type mismatch with literals · functions on indexed columns · "latest N for X" without a composite index · `OR` across columns · recomputing dashboards → summary tables · `DISTINCT` to undo a join → `EXISTS` · fan-out from joining two children → pre-aggregate · correlated-column misestimates → extended statistics

---

## Why this matters

Days 73–79 gave you the tools. Today you use them the way you will at work: a query is slow,
someone asks why, and you have to find out and fix it **without guessing**. Each of the twelve
cases below is a pattern that shows up in real code reviews and incident post-mortems, measured
on the big tables: the slow version, the plan that explains it, the fix, and the plan after.

But first, the question that comes before any of them: **which** query should you tune?

> **About the numbers.** Plans (with `TIMING OFF`) and row counts were checked against real runs and
> match yours. Times are from the machine this file was verified on (`norun` notes); your times will
> differ, the ratios won't by much.
> A few plans run with `SET max_parallel_workers_per_gather = 0` (one process) because the way work
> splits between parallel workers, and so some of their per-worker numbers, changes on every run.

---

## Part 1 — The routine, and a safety net

1. **Find** the queries that cost the most in **total** (`pg_stat_statements`, Part 2), not the one
   someone complained about.
2. **Reproduce** with `EXPLAIN (ANALYZE, BUFFERS)` on realistic data (Day 76).
3. **Locate** the expensive node; compare estimated and actual rows (Days 75, 78).
4. **Name the cause**: non-sargable condition, missing or wrong index, misestimate, spill, fan-out,
   doing work nobody needs.
5. **Change one thing**, measure again, and check the **result** is still correct.

While experimenting with slow queries, protect yourself:

```sql
SET statement_timeout = '30s';
SHOW statement_timeout;
RESET statement_timeout;
```

```
SET
 statement_timeout
-------------------
 30s
(1 row)

RESET
```

`statement_timeout` cancels any statement running longer than the limit (the default, 0, means
never). One of today's slow queries runs for **over ten minutes**; with a timeout you get an error
instead of a frozen terminal. (In production it's commonly set per application role, Day 96.)

---

## Part 2 — `pg_stat_statements`: which queries matter

`pg_stat_statements` is an extension that records statistics for every query the server runs,
**normalized**: constants become `$1`, `$2`, so the same query with different values counts as one.
It must be loaded when the server **starts**:

```sql
-- norun: changes your server configuration; needs a restart (Day 98 covers configuration)
ALTER SYSTEM SET shared_preload_libraries = 'pg_stat_statements';
-- restart PostgreSQL, e.g. on macOS with Homebrew:  brew services restart postgresql@16
-- (Linux: sudo systemctl restart postgresql; Windows: restart the service)
CREATE EXTENSION pg_stat_statements;
```

Without the restart:

```sql
-- norun: what you'll see if the library isn't preloaded (as on a default install)
SELECT count(*) FROM pg_stat_statements;
```

```
ERROR:  pg_stat_statements must be loaded via shared_preload_libraries
```

Once it's on, run some queries and look. This is real output from a server with `shopdb` loaded,
after 24 lookups of orders by customer, 10 product lookups and 3 runs of a report:

```sql
-- norun: from a separate server with pg_stat_statements enabled
SELECT calls, rows, query FROM pg_stat_statements WHERE query NOT ILIKE '%pg_stat_statements%' ORDER BY calls DESC, query;
```

```
 calls | rows |                       query
-------+------+---------------------------------------------------------------------------
    24 |   60 | SELECT order_id, status FROM orders WHERE customer_id = $1
    10 |   10 | SELECT * FROM products WHERE product_id = $1
     3 |   51 | SELECT c.country, sum(oi.quantity * oi.unit_price) FROM customers c JOIN …
```

The 24 lookups with 24 different constants are **one** entry. The columns you'll use most:

| Column | Meaning |
|---|---|
| `calls` | how many times it ran |
| `total_exec_time`, `mean_exec_time`, `max_exec_time` | milliseconds in total, per call, worst call |
| `rows` | rows returned or affected, in total |
| `shared_blks_hit`, `shared_blks_read`, `temp_blks_written` | buffers (Day 76), and spills |
| `queryid`, `query` | the normalized query |

The query that finds what to tune:

```sql
-- norun: requires pg_stat_statements
SELECT round(total_exec_time) AS total_ms, calls, round(mean_exec_time::numeric, 2) AS mean_ms,
       round(100 * total_exec_time / sum(total_exec_time) OVER (), 1) AS pct_of_all, left(query, 60) AS query
FROM   pg_stat_statements
ORDER  BY total_exec_time DESC
LIMIT  10;
```

A 2 ms query called 5 million times a day costs more than a 10-second report run once. **Tune by
total time** (and by `mean` for latency-critical paths). `SELECT pg_stat_statements_reset();` starts
a fresh measurement period.

---

## Part 3 — Twelve slow queries

Make sure the big tables have only their primary keys (each case creates and drops its own indexes):

```sql
SELECT count(*) AS extra_indexes FROM pg_index
WHERE  indrelid IN ('big_users'::regclass, 'big_orders'::regclass, 'big_events'::regclass) AND NOT indisprimary;
```

```
 extra_indexes
---------------
             0
(1 row)
```

### Case 1 — Deep `OFFSET` pagination

"Page 250,000 of the event log, 20 per page":

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT event_id, occurred_at FROM big_events ORDER BY event_id LIMIT 20 OFFSET 5000000;
```

```
                                     QUERY PLAN
------------------------------------------------------------------------------------
 Limit (actual rows=20 loops=1)
   ->  Index Scan using big_events_pkey on big_events (actual rows=5000020 loops=1)
(2 rows)
```

`OFFSET` doesn't skip rows; it **reads and discards** them: 5,000,020 rows read to return 20, and
every later page is slower. **Keyset pagination** remembers the last key of the previous page:

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT event_id, occurred_at FROM big_events WHERE event_id > 5000000 ORDER BY event_id LIMIT 20;
```

```
                                  QUERY PLAN
-------------------------------------------------------------------------------
 Limit (actual rows=20 loops=1)
   ->  Index Scan using big_events_pkey on big_events (actual rows=20 loops=1)
         Index Cond: (event_id > 5000000)
(3 rows)
```

20 rows read. *(Time: 923 ms → 0.8 ms.)* The trade-off: no "jump to page 4,812", only next/previous,
which is what infinite scroll and APIs need anyway. With non-unique sort keys, page by a tuple:
`WHERE (created_at, id) > ($1, $2) ORDER BY created_at, id`.

### Case 2 — `count(*)` to test existence

"Are there any pending orders?":

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT count(*) > 0 FROM big_orders WHERE status = 'pending';
```

```
                                   QUERY PLAN
--------------------------------------------------------------------------------
 Finalize Aggregate (actual rows=1 loops=1)
   ->  Gather (actual rows=3 loops=1)
         Workers Planned: 2
         Workers Launched: 2
         ->  Partial Aggregate (actual rows=1 loops=3)
               ->  Parallel Seq Scan on big_orders (actual rows=166667 loops=3)
                     Filter: (status = 'pending'::text)
                     Rows Removed by Filter: 1500000
(8 rows)
```

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT EXISTS (SELECT 1 FROM big_orders WHERE status = 'pending');
```

```
                       QUERY PLAN
--------------------------------------------------------
 Result (actual rows=1 loops=1)
   InitPlan 1 (returns $0)
     ->  Seq Scan on big_orders (actual rows=1 loops=1)
           Filter: (status = 'pending'::text)
           Rows Removed by Filter: 7
(5 rows)
```

`count` must find **all** 500,000; `EXISTS` stops at the **first** match (here after 9 rows).
*(Time: 1,128 ms → 0.03 ms.)* The same applies in application code: `if count > 0` should be `EXISTS`
or `LIMIT 1`.

### Case 3 — `NOT IN (subquery)`

"Users who never ordered". ⚠️ **Don't run this one with `ANALYZE`**: on the verification machine it
was cancelled after 11 minutes.

```sql
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_users u WHERE u.user_id NOT IN (SELECT o.user_id FROM big_orders o);
```

```
                        QUERY PLAN
----------------------------------------------------------
 Finalize Aggregate
   ->  Gather
         Workers Planned: 2
         ->  Partial Aggregate
               ->  Parallel Seq Scan on big_users u
                     Filter: (NOT (SubPlan 1))
                     SubPlan 1
                       ->  Materialize
                             ->  Seq Scan on big_orders o
(9 rows)
```

`NOT (SubPlan 1)` with a plain (not hashed) subplan: the 5 million `user_id`s don't fit in
`work_mem`, so for **each** of the million users PostgreSQL rescans the subquery's result. That's
up to 5 × 10¹² comparisons. And Day 37's other problem: if the subquery could return a `NULL`, `NOT
IN` would return no rows at all. `NOT EXISTS` has neither problem:

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT count(*) FROM big_users u WHERE NOT EXISTS (SELECT 1 FROM big_orders o WHERE o.user_id = u.user_id);
RESET max_parallel_workers_per_gather;
```

```
SET
                               QUERY PLAN
-------------------------------------------------------------------------
 Aggregate (actual rows=1 loops=1)
   ->  Hash Right Anti Join (actual rows=199800 loops=1)
         Hash Cond: (o.user_id = u.user_id)
         ->  Seq Scan on big_orders o (actual rows=5000000 loops=1)
         ->  Hash (actual rows=1000000 loops=1)
               Buckets: 262144  Batches: 8  Memory Usage: 6944kB
               ->  Seq Scan on big_users u (actual rows=1000000 loops=1)
(7 rows)

RESET
```

A **hash anti join**: read each table once. *(Time: > 11 minutes → 1.8 s.)*

### Case 4 — Correlated subqueries (a myth, partly)

"Order count for each Swedish enterprise user". It's often said correlated subqueries are always
slow. With an index, it's a nested loop of cheap lookups:

```sql
CREATE INDEX big_orders_user_idx ON big_orders (user_id);
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT u.user_id, (SELECT count(*) FROM big_orders o WHERE o.user_id = u.user_id) AS orders
FROM   big_users u WHERE u.country = 'SE' AND u.plan = 'enterprise';
```

```
CREATE INDEX
                                             QUERY PLAN
----------------------------------------------------------------------------------------------------
 Gather (actual rows=7143 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   ->  Parallel Seq Scan on big_users u (actual rows=2381 loops=3)
         Filter: ((country = 'SE'::text) AND (plan = 'enterprise'::text))
         Rows Removed by Filter: 330952
   SubPlan 1
     ->  Aggregate (actual rows=1 loops=7143)
           ->  Index Only Scan using big_orders_user_idx on big_orders o (actual rows=5 loops=7143)
                 Index Cond: (user_id = u.user_id)
                 Heap Fetches: 0
(11 rows)
```

7,143 index lookups of about 5 entries each. The "fix" people reach for, a join + `GROUP BY`:

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT u.user_id, count(o.order_id) AS orders
FROM   big_users u LEFT JOIN big_orders o ON o.user_id = u.user_id
WHERE  u.country = 'SE' AND u.plan = 'enterprise' GROUP BY u.user_id;
RESET max_parallel_workers_per_gather;
DROP INDEX big_orders_user_idx;
```

```
SET
                                      QUERY PLAN
--------------------------------------------------------------------------------------
 HashAggregate (actual rows=7143 loops=1)
   Group Key: u.user_id
   Batches: 1  Memory Usage: 913kB
   ->  Hash Right Join (actual rows=35715 loops=1)
         Hash Cond: (o.user_id = u.user_id)
         ->  Seq Scan on big_orders o (actual rows=5000000 loops=1)
         ->  Hash (actual rows=7143 loops=1)
               Buckets: 8192  Batches: 1  Memory Usage: 344kB
               ->  Seq Scan on big_users u (actual rows=7143 loops=1)
                     Filter: ((country = 'SE'::text) AND (plan = 'enterprise'::text))
                     Rows Removed by Filter: 992857
(11 rows)

RESET
DROP INDEX
```

The planner chose a hash join that reads all 5 million orders. *(Time: correlated subquery 257 ms,
join 930 ms.)* The lesson isn't "subqueries good" or "joins good": a correlated subquery is a nested
loop, fast with an index on the inner side and few outer rows, catastrophic without the index (each
loop a full scan). **Measure.**

### Case 5 — A literal of the wrong type

```sql
EXPLAIN (COSTS OFF) SELECT * FROM big_users WHERE user_id = 42.0;
```

```
                 QUERY PLAN
---------------------------------------------
 Gather
   Workers Planned: 2
   ->  Parallel Seq Scan on big_users
         Filter: ((user_id)::numeric = 42.0)
(4 rows)
```

`42.0` is a `numeric`. To compare, PostgreSQL converts the **column** (`user_id::numeric`), so the
`bigint` primary key can't be used (Day 74, Part 4). With `42` (or a parameter of the right type) it's
an index lookup. *(Time: 339 ms → 0.1 ms.)* Watch for this in ORMs and drivers that send every number
as a decimal or every parameter as text.

### Case 6 — A function on an indexed column

"Orders placed on 10 March 2025":

```sql
CREATE INDEX big_orders_placed_idx ON big_orders (placed_at);
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT count(*) FROM big_orders WHERE date_trunc('day', placed_at) = '2025-03-10';
```

```
CREATE INDEX
                                                      QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------
 Finalize Aggregate (actual rows=1 loops=1)
   ->  Gather (actual rows=3 loops=1)
         Workers Planned: 2
         Workers Launched: 2
         ->  Partial Aggregate (actual rows=1 loops=3)
               ->  Parallel Seq Scan on big_orders (actual rows=1282 loops=3)
                     Filter: (date_trunc('day'::text, placed_at) = '2025-03-10 00:00:00+00'::timestamp with time zone)
                     Rows Removed by Filter: 1665385
(8 rows)
```

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT count(*) FROM big_orders WHERE placed_at >= '2025-03-10' AND placed_at < '2025-03-11';
DROP INDEX big_orders_placed_idx;
```

```
                                                                          QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate (actual rows=1 loops=1)
   ->  Index Only Scan using big_orders_placed_idx on big_orders (actual rows=3846 loops=1)
         Index Cond: ((placed_at >= '2025-03-10 00:00:00+00'::timestamp with time zone) AND (placed_at < '2025-03-11 00:00:00+00'::timestamp with time zone))
         Heap Fetches: 0
(4 rows)

DROP INDEX
```

The half-open range is sargable: an index-only scan of the day's 3,846 entries. *(Time: 917 ms →
0.7 ms.)*

### Case 7 — "Latest N for X" without the right index

"User 6's 10 most recent orders" (user 6 has 5,000):

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT order_id, placed_at, amount FROM big_orders WHERE user_id = 6 ORDER BY placed_at DESC LIMIT 10;
RESET max_parallel_workers_per_gather;
```

```
SET
                          QUERY PLAN
---------------------------------------------------------------
 Limit (actual rows=10 loops=1)
   ->  Sort (actual rows=10 loops=1)
         Sort Key: placed_at DESC
         Sort Method: top-N heapsort  Memory: 26kB
         ->  Seq Scan on big_orders (actual rows=5000 loops=1)
               Filter: (user_id = 6)
               Rows Removed by Filter: 4995000
(7 rows)

RESET
```

Scan everything, keep the top 10 (`top-N heapsort`). A composite index in the query's order (Day 74):
equality column first, sort column second, with the same direction:

```sql
CREATE INDEX big_orders_user_placed_idx ON big_orders (user_id, placed_at DESC);
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT order_id, placed_at, amount FROM big_orders WHERE user_id = 6 ORDER BY placed_at DESC LIMIT 10;
DROP INDEX big_orders_user_placed_idx;
```

```
CREATE INDEX
                                        QUERY PLAN
------------------------------------------------------------------------------------------
 Limit (actual rows=10 loops=1)
   ->  Index Scan using big_orders_user_placed_idx on big_orders (actual rows=10 loops=1)
         Index Cond: (user_id = 6)
(3 rows)

DROP INDEX
```

10 index entries, no sort. *(Time: 1,019 ms → 0.4 ms.)* This is the most common shape of query in
web applications (a feed, a history, a timeline) and the most common missing index.

### Case 8 — `OR` across different columns

```sql
CREATE INDEX big_users_email_idx ON big_users (email);
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT user_id FROM big_users WHERE email = 'user5@example.com' OR lifetime_value = 1234.56;
```

```
CREATE INDEX
                                     QUERY PLAN
-------------------------------------------------------------------------------------
 Gather (actual rows=4 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   ->  Parallel Seq Scan on big_users (actual rows=1 loops=3)
         Filter: ((email = 'user5@example.com'::text) OR (lifetime_value = 1234.56))
         Rows Removed by Filter: 333332
(6 rows)
```

One side of the `OR` has no index, so the whole condition must be checked on every row. Every
branch of an `OR` needs an index for the planner to combine them with `BitmapOr` (Day 77):

```sql
CREATE INDEX big_users_ltv_idx ON big_users (lifetime_value);
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT user_id FROM big_users WHERE email = 'user5@example.com' OR lifetime_value = 1234.56;
DROP INDEX big_users_email_idx, big_users_ltv_idx;
```

```
CREATE INDEX
                                     QUERY PLAN
-------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_users (actual rows=4 loops=1)
   Recheck Cond: ((email = 'user5@example.com'::text) OR (lifetime_value = 1234.56))
   Heap Blocks: exact=4
   ->  BitmapOr (actual rows=0 loops=1)
         ->  Bitmap Index Scan on big_users_email_idx (actual rows=1 loops=1)
               Index Cond: (email = 'user5@example.com'::text)
         ->  Bitmap Index Scan on big_users_ltv_idx (actual rows=3 loops=1)
               Index Cond: (lifetime_value = 1234.56)
(8 rows)

DROP INDEX
```

*(Time: 40 ms → 0.04 ms.)* The other classic rewrite is a `UNION` of two indexed queries (each branch
on its own index; `UNION`, not `UNION ALL`, removes rows matching both).

### Case 9 — Recomputing the same aggregate on every page load

A dashboard tile, "events per type", recomputed for every visitor:

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT event_type, count(*) FROM big_events GROUP BY event_type;
```

```
                                      QUERY PLAN
---------------------------------------------------------------------------------------
 Finalize GroupAggregate (actual rows=8 loops=1)
   Group Key: event_type
   ->  Gather Merge (actual rows=24 loops=1)
         Workers Planned: 2
         Workers Launched: 2
         ->  Sort (actual rows=8 loops=3)
               Sort Key: event_type
               Sort Method: quicksort  Memory: 25kB
               Worker 0:  Sort Method: quicksort  Memory: 25kB
               Worker 1:  Sort Method: quicksort  Memory: 25kB
               ->  Partial HashAggregate (actual rows=8 loops=3)
                     Group Key: event_type
                     Batches: 1  Memory Usage: 24kB
                     Worker 0:  Batches: 1  Memory Usage: 24kB
                     Worker 1:  Batches: 1  Memory Usage: 24kB
                     ->  Parallel Seq Scan on big_events (actual rows=3333333 loops=3)
(16 rows)
```

Ten million rows read for an answer of 8 rows. No index fixes "read everything". The fix is to
**compute it once** and read the result:

```sql
CREATE TABLE lab_event_type_counts (event_type text PRIMARY KEY, events bigint NOT NULL);
INSERT INTO lab_event_type_counts SELECT event_type, count(*) FROM big_events GROUP BY event_type;
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT event_type, events FROM lab_event_type_counts;
SELECT event_type, events FROM lab_event_type_counts ORDER BY event_type;
DROP TABLE lab_event_type_counts;
```

```
CREATE TABLE
INSERT 0 8
                        QUERY PLAN
-----------------------------------------------------------
 Seq Scan on lab_event_type_counts (actual rows=8 loops=1)
(1 row)

 event_type  | events
-------------+---------
 add_to_cart | 1250000
 checkout    | 1250000
 click       | 1250000
 login       | 1250000
 logout      | 1250000
 page_view   | 1250000
 search      | 1250000
 share       | 1250000
(8 rows)

DROP TABLE
```

*(Time: 2,842 ms → 0.005 ms.)* The summary must be refreshed (every few minutes by a job, or
incrementally), so it's slightly stale: decide how fresh the tile must be. Materialized views
(Day 90) package exactly this.

### Case 10 — `DISTINCT` to remove duplicates a join created

"Users 1–2,000 who have ever ordered":

```sql
CREATE INDEX big_orders_user_idx ON big_orders (user_id);
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT DISTINCT u.user_id, u.email FROM big_users u JOIN big_orders o ON o.user_id = u.user_id WHERE u.user_id <= 2000;
```

```
CREATE INDEX
                                             QUERY PLAN
----------------------------------------------------------------------------------------------------
 HashAggregate (actual rows=1800 loops=1)
   Group Key: u.user_id, u.email
   Batches: 1  Memory Usage: 241kB
   ->  Nested Loop (actual rows=1008000 loops=1)
         ->  Index Scan using big_users_pkey on big_users u (actual rows=2000 loops=1)
               Index Cond: (user_id <= 2000)
         ->  Index Only Scan using big_orders_user_idx on big_orders o (actual rows=504 loops=2000)
               Index Cond: (user_id = u.user_id)
               Heap Fetches: 0
(9 rows)
```

The join produced **1,008,000** rows (one per order) and `DISTINCT` threw almost all of them away.
The question is "has at least one order", a **semi-join** (Day 38):

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT u.user_id, u.email FROM big_users u WHERE u.user_id <= 2000 AND EXISTS (SELECT 1 FROM big_orders o WHERE o.user_id = u.user_id);
```

```
                                         QUERY PLAN
--------------------------------------------------------------------------------------------
 Nested Loop Semi Join (actual rows=1800 loops=1)
   ->  Index Scan using big_users_pkey on big_users u (actual rows=2000 loops=1)
         Index Cond: (user_id <= 2000)
   ->  Index Only Scan using big_orders_user_idx on big_orders o (actual rows=1 loops=2000)
         Index Cond: (user_id = u.user_id)
         Heap Fetches: 0
(6 rows)
```

One index probe per user, stopping at the first order. *(Time: 154 ms → 1.6 ms.)* A `DISTINCT` right
after a join is a code smell: ask what question the join was meant to answer.

### Case 11 — Fan-out from joining two child tables

"For users 1–50: number of orders and number of events":

```sql
CREATE INDEX big_events_user_idx ON big_events (user_id);
SELECT u.user_id, count(o.order_id) AS orders, count(e.event_id) AS events
FROM   big_users u
LEFT   JOIN big_orders o ON o.user_id = u.user_id
LEFT   JOIN big_events e ON e.user_id = u.user_id
WHERE  u.user_id BETWEEN 1 AND 3
GROUP  BY u.user_id ORDER BY u.user_id;
```

```
CREATE INDEX
 user_id | orders | events
---------+--------+--------
       1 |  50000 |  50000
       2 |     50 |     50
       3 |     50 |     50
(3 rows)
```

**Wrong**: user 1 has 5,000 orders and 10 events, and the join paired every order with every event
(Day 30's fan-out). The usual "fix", `count(DISTINCT …)`, gives the right numbers but still builds
all 50,000 combinations per heavy user. Aggregate each child **separately** (Day 34):

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT u.user_id,
       (SELECT count(*) FROM big_orders o WHERE o.user_id = u.user_id) AS orders,
       (SELECT count(*) FROM big_events e WHERE e.user_id = u.user_id) AS events
FROM   big_users u WHERE u.user_id BETWEEN 1 AND 50;
```

```
                                             QUERY PLAN
-----------------------------------------------------------------------------------------------------
 Index Only Scan using big_users_pkey on big_users u (actual rows=50 loops=1)
   Index Cond: ((user_id >= 1) AND (user_id <= 50))
   Heap Fetches: 0
   SubPlan 1
     ->  Aggregate (actual rows=1 loops=50)
           ->  Index Only Scan using big_orders_user_idx on big_orders o (actual rows=1004 loops=50)
                 Index Cond: (user_id = u.user_id)
                 Heap Fetches: 0
   SubPlan 2
     ->  Aggregate (actual rows=1 loops=50)
           ->  Index Only Scan using big_events_user_idx on big_events e (actual rows=10 loops=50)
                 Index Cond: (user_id = u.user_id)
                 Heap Fetches: 0
(13 rows)
```

```sql
SELECT u.user_id,
       (SELECT count(*) FROM big_orders o WHERE o.user_id = u.user_id) AS orders,
       (SELECT count(*) FROM big_events e WHERE e.user_id = u.user_id) AS events
FROM   big_users u WHERE u.user_id BETWEEN 1 AND 3 ORDER BY u.user_id;
DROP INDEX big_orders_user_idx, big_events_user_idx;
```

```
 user_id | orders | events
---------+--------+--------
       1 |   5000 |     10
       2 |      5 |     10
       3 |      5 |     10
(3 rows)

DROP INDEX
```

Correct, and *(time for 50 users: 4,560 ms with `count(DISTINCT)` → 2.7 ms)*.

### Case 12 — A misestimate that picks the wrong plan

"Pending orders in EUR, with the user's email" (Days 75 and 78: these columns are correlated and the
combination never occurs):

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT u.email, o.amount FROM big_orders o JOIN big_users u ON u.user_id = o.user_id
WHERE  o.status = 'pending' AND o.currency = 'EUR';
```

```
                                    QUERY PLAN
-----------------------------------------------------------------------------------
 Gather (actual rows=0 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   ->  Parallel Hash Join (actual rows=0 loops=3)
         Hash Cond: (o.user_id = u.user_id)
         ->  Parallel Seq Scan on big_orders o (actual rows=0 loops=3)
               Filter: ((status = 'pending'::text) AND (currency = 'EUR'::bpchar))
               Rows Removed by Filter: 1666667
         ->  Parallel Hash (actual rows=333333 loops=3)
               Buckets: 131072  Batches: 16  Memory Usage: 4992kB
               ->  Parallel Seq Scan on big_users u (actual rows=333333 loops=3)
(11 rows)
```

Expecting ~125,000 orders, the planner built a hash table of **all** users, for 0 matching orders.
Teach it the correlation (Day 78):

```sql
-- norun: ANALYZE samples the big table, so estimates vary; real output from the verification machine
CREATE STATISTICS big_orders_status_currency (mcv) ON status, currency FROM big_orders;
ANALYZE big_orders;
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT u.email, o.amount FROM big_orders o JOIN big_users u ON u.user_id = o.user_id
WHERE  o.status = 'pending' AND o.currency = 'EUR';
```

```
 Nested Loop (actual rows=0 loops=1)
   ->  Gather (actual rows=0 loops=1)
         Workers Planned: 2
         Workers Launched: 2
         ->  Parallel Seq Scan on big_orders o (actual rows=0 loops=3)
               Filter: ((status = 'pending'::text) AND (currency = 'EUR'::bpchar))
               Rows Removed by Filter: 1666667
   ->  Index Scan using big_users_pkey on big_users u (never executed)
         Index Cond: (user_id = o.user_id)
```

A nested loop whose inner side was **never executed**. *(Time: 1,313 ms → 365 ms; the rest is the scan
of `big_orders`, which a partial index on the pending orders would remove.)* Undo it afterwards:

```sql
-- norun: restores the original statistics
DROP STATISTICS big_orders_status_currency;
ANALYZE big_orders;
```

---

## Part 4 — The anti-patterns, in one table

| # | Anti-pattern | Symptom in the plan | Fix |
|---|---|---|---|
| 1 | Deep `OFFSET` | `Limit` over millions of `actual rows` | Keyset pagination |
| 2 | `count(*)` to test existence | Full scan/aggregate | `EXISTS` / `LIMIT 1` |
| 3 | `NOT IN (subquery)` | `NOT (SubPlan)`, not hashed | `NOT EXISTS` (anti join) |
| 4 | Correlated subquery without an index | `SubPlan` with a seq scan inside, huge `loops` | Index the inner key, or join + pre-aggregate |
| 5 | Literal or parameter of the wrong type | `(col)::numeric = …`, seq scan | Matching types |
| 6 | Function on an indexed column | `Filter: (f(col) = …)` | Sargable range, or expression index |
| 7 | "Latest N for X" without a composite index | Seq scan + top-N sort | `(x, sort_col DESC)` index |
| 8 | `OR` with an unindexed branch | Seq scan with an `OR` filter | Index every branch, or `UNION` |
| 9 | Recomputing aggregates per request | Big scan for a tiny result | Summary table / materialized view |
| 10 | `DISTINCT` after a join | Huge join, then `Unique`/`HashAggregate` | `EXISTS` (semi join) |
| 11 | Joining two children then aggregating | Wrong totals, enormous intermediate rows | Aggregate each child separately |
| 12 | Correlated predicates | Estimated ≫ or ≪ actual rows | `CREATE STATISTICS` |

Beyond single queries: **N+1 queries** (an ORM loading a list, then one query per item: 1 query of 1
ms becomes 1,001; `pg_stat_statements` shows a cheap query with enormous `calls`), and **chatty
transactions** (Day 82). Day 109 returns to both.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Tuning the query someone complained about | Missing the real cost | Rank by `total_exec_time` |
| 2 | Testing without `statement_timeout` | A runaway query holds your session | `SET statement_timeout` while experimenting |
| 3 | Measuring once, on a cold or warm cache | Misleading times | Run twice; compare buffers (Day 76) |
| 4 | Fixing the speed and breaking the result | Fast, wrong answers | Compare results before and after |
| 5 | Adding an index per slow query | Write amplification, unused indexes | Consider composites; check `pg_stat_user_indexes` (Day 104) |
| 6 | Believing folklore ("joins are faster", "subqueries are slow") | Wrong rewrites | `EXPLAIN ANALYZE` both |
| 7 | `count(DISTINCT)` to fix fan-out | Right numbers, huge intermediate results | Pre-aggregate |
| 8 | Caching or summarizing without a freshness rule | Stale numbers surprise users | Decide and document staleness |
| 9 | Running `EXPLAIN ANALYZE` on writes | They happen | `BEGIN … ROLLBACK` (Day 82) |

---

## Interview angles

- **Junior**: "How would you speed up a slow query?" → `EXPLAIN ANALYZE`, look for full scans and
  big row counts, add the right index or rewrite the condition, measure again.
- **Mid**: "Why is `OFFSET 100000` slow and what do you do?" → It reads and discards rows; keyset
  pagination.
- **Mid**: "`NOT IN` vs `NOT EXISTS`?" → `NULL` semantics (Day 37) and performance: unhashed subplans vs
  anti joins.
- **Senior**: "The database is at 90% CPU. Where do you start?" → `pg_stat_statements` by total time;
  the top few queries are usually most of the load; fix those (index, rewrite, cache), and look for N+1
  patterns (huge `calls`).
- **Senior**: "Walk me through tuning a query from an alert to a fix." → Part 1's routine, with a real
  example from Part 3.

### 🏢 Reported in real interviews

- **Shopify, GitHub, Stripe** (reported, backend; all have public engineering posts on keyset
  pagination and query performance): "paginate a feed of millions of rows efficiently". Case 1.
- **Amazon, Meta** (widely reported, SQL rounds): "here's a slow query; rewrite it", often `NOT IN`,
  `DISTINCT` after a join, or a function on an indexed column. Cases 3, 6, 10.
- **Datadog, New Relic** (reported, SRE/database reliability): "how do you find which queries are
  hurting the database?" Part 2.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| `ALTER SYSTEM` / server configuration | Changing server settings (written to `postgresql.auto.conf`); some, like `shared_preload_libraries`, need a restart. | `SHOW config_file;` | Day 98 |
| transaction (`BEGIN … ROLLBACK`) | Statements that succeed or fail together; `ROLLBACK` undoes them. | — | Day 82 |
| roles | Database users and groups; settings like `statement_timeout` can be set per role. | `SELECT current_user;` | Day 96 |
| materialized view | A stored query result refreshed on demand: Case 9's summary table, packaged. | — | Day 90 |
| N+1 queries / ORMs | Code that runs one query per item of a list, often generated by an ORM. | — | Day 109 |
| `pg_stat_user_indexes` | How often each index has been used: finds indexes nobody needs. | `SELECT indexrelname, idx_scan FROM pg_stat_user_indexes LIMIT 3;` | Day 104 |

---

## Practice

> **Available:** everything from Days 1–79, plus `statement_timeout`, and `pg_stat_statements` if you
> enabled it (otherwise answer those problems from Part 2's output).
>
> Set `statement_timeout = '60s'` before experimenting. Drop every index, statistics object and lab
> table you create.

### Section A — Drill (new concept only)

1. Rewrite "page 10,000 of users by `user_id`, 50 per page" as keyset pagination.
2. Is there any user with `lifetime_value > 3999`? Answer with `EXISTS`.
3. Rewrite `WHERE user_id NOT IN (SELECT user_id FROM big_events)` as `NOT EXISTS` and 👀 name the join
   node (plan only, don't run it).
4. Why is `WHERE user_id = '42'` (a quoted literal) fine but `WHERE user_id::text = '42'` not?
5. Rewrite `WHERE extract(month FROM placed_at) = 3 AND extract(year FROM placed_at) = 2024`
   sargably.
6. Design the index for "a user's 20 most recent events".
7. Which index(es) does `WHERE country = 'SE' OR plan = 'enterprise'` need to avoid a full scan?
8. Rewrite `SELECT DISTINCT c.* FROM customers c JOIN orders o ON …` in `shopdb` with `EXISTS`, and
   check both return the same rows.
9. Show `shopdb`'s fan-out: customers 1–3 with `count(o.order_id)` and `count(r.review_id)` from one
   joined query, then the correct numbers.
10. What does `SET statement_timeout = '1ms'` do to `SELECT count(*) FROM big_events`?
11. In Part 2's output, which query would you look at first, and what would change your mind?
12. What does "normalized" mean in `pg_stat_statements`?

### Section B — Combination (with Days 01–79)

13. "The 5 countries with the most active enterprise users": write it, 👀 `EXPLAIN ANALYZE` it, and
    decide whether an index would help.
14. Keyset pagination over `big_orders` ordered by `placed_at` (not unique): write page 1 and page 2
    correctly using a tuple comparison.
15. "Users who placed an order but generated no `checkout` event": write it with `EXISTS`/`NOT EXISTS`,
    add the indexes it needs, 👀 check the plan, drop the indexes.
16. A summary table of daily order counts and revenue for 2025, built with one `INSERT … SELECT`, and
    the query that reads March from it.
17. Case 11 for users 1–10 with `count(DISTINCT …)`: does it give correct counts? 👀 How many rows does
    the join produce for user 1?
18. Find a query on the big tables where adding an index made it **slower** to insert (measure the
    time of inserting 10,000 rows into a lab copy with and without 3 extra indexes).

### Section C — Recall (Days 66, 72, 76, 78)

19. (Day 78) What's the default selectivity of `WHERE lower(email) = …`?
20. (Day 76) What does `Rows Removed by Filter` combined with `loops=3` mean?
21. (Day 72) Which index type supports `jsonb @>`?
22. (Day 66) Why can `ILIKE` miss matches in `shopdb`?

### Section D — Challenge

23. An API endpoint returns a user's notifications newest first, 20 at a time, with "load more". It's
    fast for most users and takes 4 s for a few. Diagnose and fix.
24. `pg_stat_statements` shows `SELECT * FROM products WHERE id = $1` with 40 million calls a day and
    0.05 ms mean time, at the top by total time. What's going on, and what do you do?
25. Write the checklist you'd use to review a pull request that adds a new query to a hot code path.

---

## Solutions

### Section A

**1.** `SELECT user_id, email FROM big_users WHERE user_id > $last_seen ORDER BY user_id LIMIT 50;`
For page 10,000 directly, the previous page's last id is 499,950 (if ids are contiguous):

```sql
SELECT user_id FROM big_users WHERE user_id > 499950 ORDER BY user_id LIMIT 3;
```

```
 user_id
---------
  499951
  499952
  499953
(3 rows)
```

**2.**
```sql
SELECT EXISTS (SELECT 1 FROM big_users WHERE lifetime_value > 3999) AS any_over_3999;
```

```
 any_over_3999
---------------
 t
(1 row)
```

**3.**
```sql
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_users u WHERE NOT EXISTS (SELECT 1 FROM big_events e WHERE e.user_id = u.user_id);
```

```
                           QUERY PLAN
-----------------------------------------------------------------
 Finalize Aggregate
   ->  Gather
         Workers Planned: 2
         ->  Partial Aggregate
               ->  Parallel Hash Anti Join
                     Hash Cond: (u.user_id = e.user_id)
                     ->  Parallel Seq Scan on big_users u
                     ->  Parallel Hash
                           ->  Parallel Seq Scan on big_events e
(9 rows)
```

A (parallel) hash anti join.

**4.** In `user_id = '42'`, the untyped literal is converted to the column's type (`bigint`), so the
column stays bare and indexable. `user_id::text = '42'` converts the **column** for every row
(Case 5).

**5.** `WHERE placed_at >= '2024-03-01' AND placed_at < '2024-04-01'`.

**6.** `CREATE INDEX ON big_events (user_id, occurred_at DESC);` with `WHERE user_id = $1 ORDER BY
occurred_at DESC LIMIT 20`.

**7.** One index on `country` and one on `plan` (both branches indexed, combined with `BitmapOr`);
though `plan = 'enterprise'` matches 14% of users, so the planner may still prefer a scan.

**8.**
```sql
SELECT (SELECT count(*) FROM (SELECT DISTINCT c.* FROM customers c JOIN orders o ON o.customer_id = c.customer_id) d) AS with_distinct,
       (SELECT count(*) FROM customers c WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id)) AS with_exists;
```

```
 with_distinct | with_exists
---------------+-------------
            20 |          20
(1 row)
```

**9.**
```sql
SELECT c.customer_id, count(o.order_id) AS orders_wrong, count(r.review_id) AS reviews_wrong
FROM   customers c LEFT JOIN orders o ON o.customer_id = c.customer_id LEFT JOIN reviews r ON r.customer_id = c.customer_id
WHERE  c.customer_id <= 3 GROUP BY c.customer_id ORDER BY c.customer_id;
SELECT c.customer_id,
       (SELECT count(*) FROM orders o WHERE o.customer_id = c.customer_id) AS orders,
       (SELECT count(*) FROM reviews r WHERE r.customer_id = c.customer_id) AS reviews
FROM   customers c WHERE c.customer_id <= 3 ORDER BY c.customer_id;
```

```
 customer_id | orders_wrong | reviews_wrong
-------------+--------------+---------------
           1 |           24 |            24
           2 |            6 |             6
           3 |           35 |            35
(3 rows)

 customer_id | orders | reviews
-------------+--------+---------
           1 |      6 |       4
           2 |      3 |       2
           3 |      7 |       5
(3 rows)
```

**10.**
```sql
SET statement_timeout = '1ms';
SELECT count(*) FROM big_events;
```

```
SET
ERROR:  canceling statement due to statement timeout
```

```sql
RESET statement_timeout;
```

```
RESET
```

**11.** By the output alone (no times shown), the customer lookup runs most often. With the time
columns, rank by `total_exec_time`: if the report takes 2 s per run, its 3 calls (6 s) dwarf 24
lookups at 0.05 ms. Frequency alone isn't cost.

**12.** Constants are replaced by placeholders (`$1`, `$2`), so the same query shape with different
values is counted as one entry.

### Section B

**13.**
```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT country, count(*) AS users FROM big_users WHERE is_active AND plan = 'enterprise'
GROUP BY country ORDER BY users DESC LIMIT 5;
```

```
                                           QUERY PLAN
------------------------------------------------------------------------------------------------
 Limit (actual rows=5 loops=1)
   ->  Sort (actual rows=5 loops=1)
         Sort Key: (count(*)) DESC
         Sort Method: top-N heapsort  Memory: 25kB
         ->  Finalize GroupAggregate (actual rows=20 loops=1)
               Group Key: country
               ->  Gather Merge (actual rows=60 loops=1)
                     Workers Planned: 2
                     Workers Launched: 2
                     ->  Sort (actual rows=20 loops=3)
                           Sort Key: country
                           Sort Method: quicksort  Memory: 25kB
                           Worker 0:  Sort Method: quicksort  Memory: 25kB
                           Worker 1:  Sort Method: quicksort  Memory: 25kB
                           ->  Partial HashAggregate (actual rows=20 loops=3)
                                 Group Key: country
                                 Batches: 1  Memory Usage: 24kB
                                 Worker 0:  Batches: 1  Memory Usage: 24kB
                                 Worker 1:  Batches: 1  Memory Usage: 24kB
                                 ->  Parallel Seq Scan on big_users (actual rows=44818 loops=3)
                                       Filter: (is_active AND (plan = 'enterprise'::text))
                                       Rows Removed by Filter: 288516
(22 rows)
```

About 134,000 qualifying users (≈13% of the table): an index wouldn't beat a scan. If this ran
constantly, a summary table (Case 9) would.

**14.**
```sql
SELECT order_id, placed_at FROM big_orders ORDER BY placed_at, order_id LIMIT 3;
```

```
 order_id |       placed_at
----------+------------------------
  1123200 | 2022-01-01 00:00:00+00
  2246400 | 2022-01-01 00:00:00+00
  3369600 | 2022-01-01 00:00:00+00
(3 rows)
```

```sql
SELECT order_id, placed_at FROM big_orders
WHERE  (placed_at, order_id) > ('2022-01-01 00:00:00+00', 3369600)
ORDER  BY placed_at, order_id LIMIT 3;
```

```
 order_id |       placed_at
----------+------------------------
  4492800 | 2022-01-01 00:00:00+00
   172900 | 2022-01-01 00:01:40+00
  1296100 | 2022-01-01 00:01:40+00
(3 rows)
```

Page 2 starts after page 1's **last** row, `('2022-01-01 00:00:00+00', 3369600)`. Many orders share
that timestamp (the generator repeats times), and the tuple comparison still continues exactly
where page 1 stopped: first the remaining orders at the same time with a higher `order_id`, then the
next timestamp. An index on `(placed_at, order_id)` makes every page an index walk.

**15.**
```sql
CREATE INDEX big_orders_user_idx ON big_orders (user_id);
CREATE INDEX big_events_user_type_idx ON big_events (user_id, event_type);
EXPLAIN (COSTS OFF)
SELECT count(*) FROM big_users u
WHERE  EXISTS (SELECT 1 FROM big_orders o WHERE o.user_id = u.user_id)
  AND  NOT EXISTS (SELECT 1 FROM big_events e WHERE e.user_id = u.user_id AND e.event_type = 'checkout');
DROP INDEX big_orders_user_idx, big_events_user_type_idx;
```

```
CREATE INDEX
CREATE INDEX
                                            QUERY PLAN
---------------------------------------------------------------------------------------------------
 Finalize Aggregate
   ->  Gather
         Workers Planned: 2
         ->  Partial Aggregate
               ->  Nested Loop Anti Join
                     ->  Parallel Hash Semi Join
                           Hash Cond: (u.user_id = o.user_id)
                           ->  Parallel Seq Scan on big_users u
                           ->  Parallel Hash
                                 ->  Parallel Seq Scan on big_orders o
                     ->  Index Only Scan using big_events_user_type_idx on big_events e
                           Index Cond: ((user_id = u.user_id) AND (event_type = 'checkout'::text))
(12 rows)

DROP INDEX
```

A semi join (users with an order, by hashing all orders) and an anti join that probes the new
`(user_id, event_type)` index once per user to confirm there's no checkout event. The order side is
still a full read for "all users"; with a small outer set (one user, a page of users) both sides
become index probes.

**16.**
```sql
CREATE TABLE lab_daily_orders (day date PRIMARY KEY, orders bigint NOT NULL, revenue numeric(14,2) NOT NULL);
INSERT INTO lab_daily_orders
SELECT (placed_at AT TIME ZONE 'UTC')::date, count(*), sum(amount)
FROM   big_orders WHERE placed_at >= '2025-01-01' AND placed_at < '2026-01-01'
GROUP  BY 1;
SELECT sum(orders) AS march_orders, sum(revenue) AS march_revenue FROM lab_daily_orders WHERE day >= '2025-03-01' AND day < '2025-04-01';
DROP TABLE lab_daily_orders;
```

```
CREATE TABLE
INSERT 0 204
 march_orders | march_revenue
--------------+---------------
       119226 |   60209506.80
(1 row)

DROP TABLE
```

**17.**
```sql
CREATE INDEX big_orders_user_idx ON big_orders (user_id);
CREATE INDEX big_events_user_idx ON big_events (user_id);
SELECT u.user_id, count(DISTINCT o.order_id) AS orders, count(DISTINCT e.event_id) AS events
FROM   big_users u LEFT JOIN big_orders o ON o.user_id = u.user_id LEFT JOIN big_events e ON e.user_id = u.user_id
WHERE  u.user_id = 1 GROUP BY u.user_id;
SELECT count(*) AS joined_rows_for_user_1
FROM   big_users u LEFT JOIN big_orders o ON o.user_id = u.user_id LEFT JOIN big_events e ON e.user_id = u.user_id
WHERE  u.user_id = 1;
DROP INDEX big_orders_user_idx, big_events_user_idx;
```

```
CREATE INDEX
CREATE INDEX
 user_id | orders | events
---------+--------+--------
       1 |   5000 |     10
(1 row)

 joined_rows_for_user_1
------------------------
                  50000
(1 row)

DROP INDEX
```

Correct counts, from 50,000 intermediate rows for one user.

**18.**
```sql
-- norun: timings vary; the shape of the result is what matters
CREATE TABLE lab_ins AS SELECT * FROM big_orders WHERE false;
\timing on
INSERT INTO lab_ins SELECT * FROM big_orders WHERE order_id <= 10000;   -- no indexes
TRUNCATE lab_ins;
CREATE INDEX ON lab_ins (user_id); CREATE INDEX ON lab_ins (placed_at); CREATE INDEX ON lab_ins (status);
INSERT INTO lab_ins SELECT * FROM big_orders WHERE order_id <= 10000;   -- three indexes
\timing off
DROP TABLE lab_ins;
```

Expect the second insert to take noticeably longer (each row also updates three B-trees). (`CREATE
TABLE … AS SELECT … WHERE false` copies a table's columns without rows.)

### Section C

**19.** 0.5% (Day 78), unless an expression index provides statistics for `lower(email)`.

**20.** Each of the 3 processes (leader + 2 workers) discarded that many rows: multiply by 3 for the
total (Day 76).

**21.** GIN (`jsonb_ops` or `jsonb_path_ops`, Day 79).

**22.** `shopdb` uses `LC_CTYPE 'C'`, so case folding is ASCII-only: `'Äpfel' ILIKE 'ä%'` is false
(Day 66).

### Section D

**23.** The slow users are the heavy ones (thousands of notifications), and the query probably uses
`OFFSET` for "load more" and/or lacks a `(user_id, created_at DESC)` index: for most users the scan or
sort is small, for heavy ones it reads thousands of rows. `EXPLAIN (ANALYZE, BUFFERS)` for a heavy
user shows a sort or a long `OFFSET` walk. Fix: index `(user_id, created_at DESC, id)` and keyset
pagination with `WHERE user_id = $1 AND (created_at, id) < ($2, $3) ORDER BY created_at DESC, id DESC
LIMIT 20`. Check the estimate for heavy users too (skew, Day 78).

**24.** Each call is fast; the problem is the **count**: 40 million calls a day for single products is
almost certainly an N+1 pattern (a loop loading products one by one) or a missing cache. Fix in the
application: load products in batches (`WHERE id = ANY ($1)`), cache hot products, or join them into
the query that produced the list. Indexing can't help: it's already a primary-key lookup.

**25.** (1) What's the grain and is the result correct, including `NULL`s and duplicates? (2) Is every
condition sargable, with types matching the columns? (3) Which index serves it: run `EXPLAIN
(ANALYZE, BUFFERS)` on production-sized data. (4) Is there a `LIMIT`/pagination, and is it keyset? (5)
Does it run in a loop (N+1)? (6) Joins: could they fan out? `DISTINCT` hiding it? (7) Does it need
fresh data, or could it read a summary? (8) Does it add an index, and what does that cost writes?
(9) Is there a `statement_timeout` for the role? (10) Will we see it in `pg_stat_statements` after
deploy, and who checks?

---

## Day 80 Checklist

- [ ] I follow a routine: find (by total time), reproduce, locate, name the cause, change one thing
- [ ] I use `statement_timeout` while experimenting
- [ ] I can enable and read `pg_stat_statements`, and rank queries by total time
- [ ] I can recognise and fix all twelve anti-patterns in Part 4
- [ ] I measure rewrites instead of trusting folklore
- [ ] I check that a faster query still returns the right answer

---

## What's next

**Day 81 — ✅ Checkpoint 13.** Phase 9's exam: forty diagnosis problems, each a plan, a query or a
symptom, covering storage, B-trees, `EXPLAIN`, buffers, scans and joins, statistics, index types and
tuning.
