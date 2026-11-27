# Day 81 — ✅ Checkpoint 13 (Indexing & Performance)

> **Phase** 9 · Indexing & Performance
> **Level** Advanced
> **Time** 180 minutes (two sittings is fine)
> **Prerequisites** Days 01–80
> **New concepts** None. This is the Phase 9 exam: 40 diagnosis problems.
> **Pass mark** 32 / 40 (80%)

---

## How to take this checkpoint

Close everything except `psql`, the data dictionary and the PostgreSQL docs. No solutions. Mark
honestly, log every miss in `mistakes.md` (L6), and record your score in `PROGRESS.md`. Run `SET
timezone = 'UTC';` and `SET statement_timeout = '60s';` first.

Most problems give you a **plan, a query or a symptom** and ask what's wrong and how to fix it. Every
plan shown is real output from the big tables (Days 73–80). Some problems ask you to run something:
your timings will differ, the plan shapes and row counts won't.

For each diagnosis, answer in the routine's terms (Day 80): **where** the cost is, **why** (cause),
**what** you'd change, and **how** you'd confirm it.

> **Available:** everything from Days 1–80. Drop any index you create.

---

## Part 1 — Storage (Day 73) · 5 problems

1. `big_users` has 1,000,000 rows in 11,485 pages. How many rows per page, and roughly how many bytes
   per row (including the line pointer)?
2. After `UPDATE big_table SET flag = true;` (every row), the table is twice as big, and `VACUUM`
   doesn't shrink it. Explain both facts.
3. Order these columns for minimum padding and say why: `a boolean, b bigint, c integer, d boolean,
   e timestamptz`.
4. A `text` column holds 2,720-character values, but `pg_column_size` reports 78 bytes and the TOAST
   table is empty. What happened?
5. Why must `ctid` never be stored as a row identifier?

## Part 2 — B-trees and sargability (Day 74) · 7 problems

6. A B-tree index on 10 million `bigint` keys has `level = 2` at its root. How many page reads does a
   single-key lookup of a row take, and why does it stay that way at 100 million rows?
7. Which of these can use an index on `email`: (a) `email = $1`, (b) `lower(email) = $1`, (c)
   `email LIKE 'ann%'` (collation `C`), (d) `email LIKE '%ann'`, (e) `ORDER BY email LIMIT 5`?
8. Rewrite sargably: `WHERE date(created_at) = '2025-03-10'`.
9. Rewrite sargably: `WHERE amount * 1.2 > 120`.
10. An index exists on `(user_id, placed_at)`. Which of these use it as an index condition: (a) `user_id
    = 6`, (b) `placed_at > '2025-01-01'`, (c) `user_id = 6 ORDER BY placed_at DESC LIMIT 10`?
11. `WHERE user_id = 42.0` on a `bigint` primary key does a sequential scan. Why?
12. What does `INCLUDE (amount)` add to an index on `(user_id)`, and what plan node does it enable for
    `SELECT sum(amount) … WHERE user_id = $1`?

## Part 3 — Reading plans (Days 75–76) · 8 problems

13. Read this plan:
    ```
    Seq Scan on big_users  (cost=0.00..21485.00 rows=1000000 width=53)
    ```
    What do 0.00, 21485.00, 1000000 and 53 mean, and how is 21485.00 computed?
14. In `Limit (cost=0.42..0.78 rows=5)` over `Index Scan … (cost=0.42..71039.09 rows=1000000)`, why is
    the limit so cheap?
15. Diagnose:
    ```
    Gather  (cost=1000.00..92503.67 rows=125900 width=121) (actual rows=0 loops=1)
      ->  Parallel Seq Scan on big_orders  (… rows=52458 …) (actual rows=0 loops=3)
            Filter: ((status = 'pending'::text) AND (currency = 'EUR'::bpchar))
            Rows Removed by Filter: 1666667
    ```
16. In the plan below, how many index lookups ran in total, and how many rows did they return in total?
    ```
    ->  Index Scan using big_orders_user_idx on big_orders o (actual rows=1004 loops=100)
    ```
17. Two runs of the same query show `Buffers: shared read=11485` and then `shared hit=32 read=11453`,
    and the second is twice as fast. Explain all three observations.
18. What does `Sort Method: external merge  Disk: 2056kB` tell you, and give two fixes.
19. `Hash … Batches: 2` and `HashAggregate … Batches: 5 … Disk Usage: …`: what's happening?
20. Why must you never `EXPLAIN ANALYZE DELETE FROM orders WHERE …` on production data as is, and what
    do you do instead?

## Part 4 — Scans and joins (Day 77) · 6 problems

21. `big_events.occurred_at` has correlation 1.000 and `big_users.signup_at` 0.006. Both have B-tree
    indexes. Predict the scan type for a narrow range on each, and explain.
22. Read: `Bitmap Heap Scan … Heap Blocks: exact=638` for 14,756 rows. Why is that efficient?
23. How can two single-column indexes serve `WHERE country = 'SE' AND signup_at >= …`? Name the node.
24. A nested loop joins 5 million orders to users through a primary-key lookup per order. Why does the
    planner usually prefer a hash join here, and when would the nested loop be right?
25. Which join algorithm is the only option for `ON b.ts BETWEEN a.start AND a.finish`?
26. 200 dashboard users run the same parallel query at once and CPU is saturated. What setting change
    might **improve** total throughput, and why?

## Part 5 — Statistics (Day 78) · 5 problems

27. With `most_common_vals = {Berlin, Hamburg, …}` and `most_common_freqs = {0.1667, …}` on a 30,000-row
    table, what's the estimate for `city = 'Berlin'`?
28. What estimate does the planner use for `WHERE lower(city) = 'berlin'` on 30,000 rows, and why?
29. `city = 'Berlin' AND country = 'DE'` is estimated at 2,500 rows; there are 5,000. Diagnose and fix.
30. User 6 has 5,000 orders but is estimated at 41. The MCV list has 100 entries; there are 200 such heavy
    users. Fix it without changing the server's defaults.
31. After loading 10 million rows into an empty table, the first report query picks a nested loop and
    runs for an hour. What one command would most likely have prevented it?

## Part 6 — Index types (Day 79) · 5 problems

32. Pick the index type: (a) `payload @> '{"session": "S12345"}'` on `jsonb`; (b) `email LIKE '%77777%'`;
    (c) "bookings overlapping this week"; (d) time ranges on a 2-billion-row append-only log; (e) "the 5
    nearest stores".
33. A BRIN index on `big_events.occurred_at` is 56 kB; the B-tree is 214 MB. Why can BRIN be so small,
    and when is it useless?
34. Enforce "at most one active subscription per user" where inactive rows are unlimited.
35. A `CREATE UNIQUE INDEX CONCURRENTLY` failed on duplicate data. What state is the index in, why does
    it still matter, and what do you do?
36. An index grew from 276 to 825 pages after heavy updates, with leaves 30% full. Diagnose and fix
    without blocking writes.

## Part 7 — Tuning (Day 80) · 4 problems

37. `SELECT … ORDER BY id LIMIT 20 OFFSET 5000000` takes a second; page 1 takes a millisecond. Explain and
    fix.
38. Rewrite and explain: `SELECT count(*) FROM users u WHERE u.id NOT IN (SELECT user_id FROM orders)` on
    a big `orders` table.
39. A query joins users to orders and to events, then counts both per user; a heavy user shows 50,000
    orders and 50,000 events. Diagnose and fix.
40. `pg_stat_statements` shows a 0.05 ms primary-key lookup with 40 million calls a day at the top by
    total time. What's the problem and the fix?

---

## Solutions

### Part 1

**1.** 1,000,000 / 11,485 ≈ **87 rows per page**; 8,192 / 87 ≈ 94 bytes per row, which includes the
4-byte line pointer and the 24-byte tuple header (Day 73).

**2.** MVCC: an `UPDATE` writes a **new version** of every row and leaves the old one as a dead tuple,
so the table doubles. `VACUUM` marks the dead tuples' space as **reusable** within the pages but only
truncates empty pages at the end of the file; giving space back needs a rewrite (`VACUUM FULL`,
`pg_repack`).

**3.** `b bigint, e timestamptz` (8-byte, aligned to 8), then `c integer` (4), then `a boolean, d boolean`
(1 each). Wider fixed-width types first means no padding is inserted to realign them.

**4.** TOAST **compressed** the value inline: repetitive text shrinks dramatically, and once the row
fits under ~2 kB there's no need to move it out of line, so the TOAST table stays empty.

**5.** `ctid` is a physical address (page, item). It changes when the row is updated (a new version is
written elsewhere) and when the table is rewritten (`VACUUM FULL`, `CLUSTER`). Use the primary key.

### Part 2

**6.** Three index pages (root, one internal level, leaf) plus one heap page: **4 reads**. With a fan-out
of ~367 entries per page, three levels reach ~49 million keys and four levels reach billions: height
grows logarithmically, and the top levels are cached (Day 74).

**7.** (a) ✅ (b) ❌ (function on the column; needs an expression index) (c) ✅ (prefix range under `C`)
(d) ❌ (no prefix) (e) ✅ (index order, stops after 5).

**8.** `WHERE created_at >= '2025-03-10' AND created_at < '2025-03-11'`.

**9.** `WHERE amount > 100` (move the arithmetic to the constant side).

**10.** (a) ✅ (b) ❌ (not the leading column) (c) ✅, and with no sort node (index scan backward).

**11.** `42.0` is `numeric`, so the comparison converts the **column** to `numeric` for every row
(`(user_id)::numeric = 42.0`), and the `bigint` index can't be used. Write `42` or pass a `bigint`
parameter.

**12.** `amount` is stored in the index leaves (not as a key). The query can be answered entirely from
the index: an **Index Only Scan** (`Heap Fetches: 0` when pages are all-visible).

### Part 3

**13.** 0.00 = startup cost, 21485.00 = total cost, 1000000 = estimated rows, 53 = estimated bytes per
row. 21485 = 11,485 pages × `seq_page_cost` (1.0) + 1,000,000 rows × `cpu_tuple_cost` (0.01).

**14.** The index scan's **startup** cost is 0.42: the first row is available immediately. `Limit` stops
after 5 rows, so it pays only 5/1,000,000 of the scan's total.

**15.** Estimated ~125,900 rows, actual 0: the two conditions are **correlated** (in this data `pending`
and `EUR` never occur together), but the planner assumes independence and multiplies 10% × 25%. Here
the cost is the full scan anyway; in a join, the misestimate picks a hash join over all users (Day 80,
Case 12). Fix: `CREATE STATISTICS … (mcv) ON status, currency`, `ANALYZE`; and if pending orders are
queried often, a partial index on them.

**16.** `loops=100`: 100 lookups; `actual rows` is per loop, so ≈ 100,400 rows in total.

**17.** hit + read = 11,485 both times: the plan touches every page of the table. The first run read all
of them from the OS; the second still shows mostly `read` because big sequential scans use a 256 kB
**ring buffer** (tables larger than a quarter of `shared_buffers`) rather than filling shared buffers.
It was faster because those "reads" came from the **OS file cache**, not the disk (Day 76).

**18.** The sort didn't fit in `work_mem` and spilled to temporary files on disk. Fixes: sort fewer or
narrower rows (filter earlier, select fewer columns), an index that already delivers the order, or a
higher `work_mem` for that session/query only.

**19.** Both the hash join's hash table and the hash aggregate exceeded `work_mem`: the join split its
input into 2 batches and the aggregate into 5, writing the overflow to disk. Same fixes as 18.

**20.** `EXPLAIN ANALYZE` **runs** the statement: the rows are deleted. Wrap it: `BEGIN; EXPLAIN ANALYZE
DELETE …; ROLLBACK;` (Day 82), or use plain `EXPLAIN`.

### Part 4

**21.** `occurred_at` (correlation 1): an **Index Scan**, because consecutive index entries point at
consecutive heap pages. `signup_at` (≈0): a **Bitmap Heap Scan**, because matching rows are scattered and
reading each page once in physical order beats jumping around (Day 77).

**22.** The bitmap collected the matching rows' pages first, so the 14,756 rows were read from only
**638 pages**, each once, in physical order. An index scan would have visited pages repeatedly in index
order.

**23.** Two `Bitmap Index Scan`s combined by a **`BitmapAnd`** (intersecting the page sets) before one
`Bitmap Heap Scan`.

**24.** A hash join reads both tables once (≈59,000 sequential page reads plus per-row CPU), while the
nested loop does 5 million index descents. The nested loop is right when the **outer side is small**
(e.g. 10 orders), so a few lookups beat reading a whole table.

**25.** A **nested loop**: hash and merge joins need an equality condition.

**26.** Lower `max_parallel_workers_per_gather` (or `max_parallel_workers`): with every core busy,
parallel workers add coordination overhead without adding capacity; single-process plans use the CPUs
more efficiently under full concurrency. Better still: cache or precompute the dashboard.

### Part 5

**27.** 30,000 × 0.1667 ≈ **5,000**.

**28.** The default equality selectivity, **0.5%** = 150 rows: the planner has no statistics for the
expression `lower(city)` (an expression index would give it some).

**29.** The independence assumption: 1/6 × 1/2 × 30,000 = 2,500, but every Berlin row is DE. `CREATE
STATISTICS … (dependencies, mcv) ON city, country; ANALYZE;` → 5,000.

**30.** Raise the statistics target **for that column**: `ALTER TABLE big_orders ALTER COLUMN user_id SET
STATISTICS 1000; ANALYZE big_orders;` The MCV list then has room for all 200 heavy users (Day 78).

**31.** `ANALYZE` (on that table, right after the load): the planner was still using the empty table's
statistics.

### Part 6

**32.** (a) GIN (`jsonb_path_ops` or `jsonb_ops`); (b) GIN with `gin_trgm_ops` (`pg_trgm`); (c) GiST on a
range column; (d) BRIN on the timestamp; (e) GiST with `ORDER BY location <-> point LIMIT 5` (PostGIS for
real geography).

**33.** BRIN stores only the minimum and maximum for each range of 128 pages: a few thousand tiny
entries for the whole table. It works only when the column follows the physical order (correlation near
±1); on a scattered column every range spans every value, so it rules nothing out.

**34.** `CREATE UNIQUE INDEX ON subscriptions (user_id) WHERE active;`

**35.** It exists but is marked **INVALID** (`indisvalid = false`): not used by queries, yet still updated
on every write, so it costs without helping. Find it (`pg_index WHERE NOT indisvalid`), fix the data and
`REINDEX INDEX CONCURRENTLY`, or `DROP INDEX` it.

**36.** Index bloat: updates added entries, vacuum removed the dead ones but left sparse leaves. Check
with `pgstatindex` (`avg_leaf_density`); fix with **`REINDEX INDEX CONCURRENTLY`**, which rebuilds it
compactly without blocking writes.

### Part 7

**37.** `OFFSET` reads and discards all 5,000,000 earlier rows. Keyset pagination: `WHERE id > $last_id
ORDER BY id LIMIT 20` reads only 20.

**38.** `SELECT count(*) FROM users u WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);`
A big subquery result can't be hashed in `work_mem`, so `NOT IN` checks it once per user (Day 80 cancelled
it after 11 minutes); `NOT EXISTS` becomes a hash anti join. And `NOT IN` returns nothing if the subquery
yields a `NULL`.

**39.** Fan-out: each order row was paired with each event row (5,000 × 10 = 50,000). Count each child
separately: correlated subqueries (with indexes on `user_id`) or pre-aggregated derived tables joined to
users (Day 34, Day 80 Case 11).

**40.** The cost is the **call count**: an N+1 pattern or missing cache in the application. Batch the
lookups (`WHERE id = ANY ($1)`), join them into the query that produced the list, or cache hot rows. The
query itself is already optimal.

---

## Scoring

| Part | Topic | Max |
|---|---|---|
| 1 | Storage | 5 |
| 2 | B-trees and sargability | 7 |
| 3 | Reading plans | 8 |
| 4 | Scans and joins | 6 |
| 5 | Statistics | 5 |
| 6 | Index types | 5 |
| 7 | Tuning | 4 |
| | **Total** | **40** |

**My score: _____ / 40**

| Score | Verdict |
|---|---|
| 36–40 | Excellent. You can diagnose PostgreSQL performance problems on your own. |
| 32–35 | Pass. Redo what you missed, then start Phase 10. |
| 25–31 | Re-read the days behind your two weakest parts; retake those parts. |
| < 25 | Repeat Days 74–80 before Phase 10. |

**Special rules:** whatever your total,

- any error in **15**, **29** or **31** → re-read Day 78 (estimates are the root of most bad plans);
- any error in **16** or **17** → re-read Day 76, Parts 2–3 (loops and buffers);
- any error in **20** → re-read Day 75, Part 5: running writes by accident is a real incident.

### Diagnostic

| Weak part | Re-read |
|---|---|
| 1 | Day 73, Parts 2–6 |
| 2 | Day 74, Parts 2–6 |
| 3 | Days 75–76 |
| 4 | Day 77, Parts 1–2 |
| 5 | Day 78, Parts 2–4 |
| 6 | Day 79, Parts 2–7 |
| 7 | Day 80, Part 3 |

Clean up: if you still have the lab database objects or indexes from Phase 9, drop them so the big
tables have only their primary keys again:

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

---

## What's next

**Phase 10 — Transactions & Concurrency (Days 82–88).**

**Day 82 — Transactions and ACID.** You've used single statements, each atomic on its own, and promised
`BEGIN … ROLLBACK` many times. Tomorrow it's real: `BEGIN`, `COMMIT`, `ROLLBACK`, what Atomicity,
Consistency, Isolation and Durability actually guarantee, autocommit, `SAVEPOINT`, and the
"current transaction is aborted" state that surprises everyone the first time.
