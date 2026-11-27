# Day 75 — `EXPLAIN` Basics: Reading a Query Plan

> **Phase** 9 · Indexing & Performance
> **Level** Intermediate → Advanced
> **Time** 120–150 minutes
> **Prerequisites** Days 01–74
> **New concepts** the planner and the plan · `EXPLAIN` · the plan **tree** and how to read it (inside out, bottom up) · a node's line: `cost=startup..total`, `rows`, `width` · PostgreSQL's cost units (`seq_page_cost`, `random_page_cost`, `cpu_tuple_cost`, `cpu_index_tuple_cost`, `cpu_operator_cost`) · reproducing a cost by hand · startup vs total cost and `LIMIT` · node types: scans (`Seq Scan`, `Index Scan`, `Index Only Scan`, `Bitmap Heap/Index Scan`), joins (`Nested Loop`, `Hash Join`, `Merge Join`), `Sort`, `Limit`, aggregates (`HashAggregate`, `GroupAggregate`), `Gather` and parallel nodes, `Result` · `Filter`, `Index Cond`, `Rows Removed by Filter` · `EXPLAIN ANALYZE`: estimated vs **actual** rows, `loops` · `EXPLAIN ANALYZE` runs the statement

---

## Why this matters

SQL says **what** you want; PostgreSQL's **planner** decides **how**: which index, which join
algorithm, in what order. The same query can run in a millisecond or an hour depending on that
choice. `EXPLAIN` shows you the choice. Every performance investigation you'll ever do starts
here: "it's slow" becomes "it scans 5 million rows because the estimate said 10".

Yesterday you peeked at the first line of a plan. Today you read **all** of it: the tree, the
numbers on each line, what they're measured in, and the most important check of all: did the
planner's **estimates** match **reality**?

---

## Part 1 — The plan is a tree

```sql
EXPLAIN SELECT * FROM big_users;
```

```
                             QUERY PLAN
--------------------------------------------------------------------
 Seq Scan on big_users  (cost=0.00..21485.00 rows=1000000 width=53)
(1 row)
```

One **node**, `Seq Scan on big_users`, with numbers in parentheses:

| Field | Meaning |
|---|---|
| `cost=0.00..21485.00` | estimated **startup cost** (before the first row comes out) `..` **total cost** (to produce all rows) |
| `rows=1000000` | estimated number of rows this node outputs |
| `width=53` | estimated average row width in bytes |

A query with more steps gives a tree. Each node gets rows from the node(s) indented **below** it
(its children) and passes rows **up** to its parent. Read it **from the innermost, most indented
lines outwards**:

```sql
EXPLAIN SELECT o.order_id, u.email
FROM   big_orders o JOIN big_users u ON u.user_id = o.user_id
WHERE  o.order_id <= 10;
```

```
                                         QUERY PLAN
--------------------------------------------------------------------------------------------
 Nested Loop  (cost=0.86..101.49 rows=11 width=30)
   ->  Index Scan using big_orders_pkey on big_orders o  (cost=0.43..8.62 rows=11 width=16)
         Index Cond: (order_id <= 10)
   ->  Index Scan using big_users_pkey on big_users u  (cost=0.42..8.44 rows=1 width=30)
         Index Cond: (user_id = o.user_id)
(5 rows)
```

```
Nested Loop                                   ← 3. for each order row, join the user found
  ->  Index Scan using big_orders_pkey on o   ← 1. find orders 1–10 (outer side)
  ->  Index Scan using big_users_pkey on u    ← 2. look up that order's user (inner side, once per outer row)
```

The `->` arrows mark children. A node's cost **includes** its children's costs: the top node's
total is the estimated cost of the whole query.

---

## Part 2 — Cost units, and computing one by hand

Costs aren't milliseconds. They're in arbitrary **units**, defined by settings that say how
expensive each basic operation is relative to reading one page sequentially:

```sql
SELECT name, setting FROM pg_settings
WHERE  name IN ('seq_page_cost', 'random_page_cost', 'cpu_tuple_cost', 'cpu_index_tuple_cost', 'cpu_operator_cost')
ORDER  BY name;
```

```
         name         | setting
----------------------+---------
 cpu_index_tuple_cost | 0.005
 cpu_operator_cost    | 0.0025
 cpu_tuple_cost       | 0.01
 random_page_cost     | 4
 seq_page_cost        | 1
(5 rows)
```

| Setting | Default | One unit of work |
|---|---|---|
| `seq_page_cost` | 1 | reading a page as part of a sequential scan |
| `random_page_cost` | 4 | reading a page at a random location (an index jump) |
| `cpu_tuple_cost` | 0.01 | processing one row |
| `cpu_index_tuple_cost` | 0.005 | processing one index entry |
| `cpu_operator_cost` | 0.0025 | evaluating one operator or function (e.g. one `=` in a `WHERE`) |

A sequential scan of the whole table should then cost "pages × 1 + rows × 0.01". The planner
uses the page and row counts it keeps in `pg_class` (Day 73):

```sql
SELECT relpages, reltuples, relpages * 1.0 + reltuples * 0.01 AS computed_cost FROM pg_class WHERE relname = 'big_users';
```

```
 relpages | reltuples | computed_cost
----------+-----------+---------------
    11485 |     1e+06 |         21485
(1 row)
```

Exactly the `21485.00` above. Add a `WHERE` and each row also pays for one comparison
(`cpu_operator_cost`). To see the single-process formula, turn off parallel query for this one
statement (`SET` lasts for the session, so it's reset afterwards):

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN SELECT * FROM big_users WHERE country = 'SE';
SELECT relpages * 1.0 + reltuples * 0.01 + reltuples * 0.0025 AS computed_cost FROM pg_class WHERE relname = 'big_users';
RESET max_parallel_workers_per_gather;
```

```
SET
                            QUERY PLAN
------------------------------------------------------------------
 Seq Scan on big_users  (cost=0.00..23985.00 rows=51200 width=53)
   Filter: (country = 'SE'::text)
(2 rows)

 computed_cost
---------------
         23985
(1 row)

RESET
```

23,485 + 1,000,000 × 0.0025 = 23,985: same again. Two lessons: costs are **arithmetic on
estimates**, nothing more; and the planner picks the plan with the **lowest total cost**, so if
the row estimates are wrong, its choice can be wrong (Day 78).

> **Your numbers.** Costs and row estimates come from table statistics that `ANALYZE` builds from a
> random **sample** of rows (Day 78). Yours can differ slightly in the last digits; the plan shapes
> won't.

### Why random reads cost 4

`random_page_cost = 4` says a random page read costs four sequential ones. It was set for spinning
disks, where the real ratio is worse but many random reads hit cache. On SSDs, many teams lower it
to about 1.1 so the planner uses indexes more readily (Day 98). It's a key reason a query switches
from an index to a sequential scan once it needs a large share of the rows (Day 74, Part 3).

---

## Part 3 — Startup cost, total cost and `LIMIT`

```sql
CREATE INDEX big_users_signup_idx ON big_users (signup_at);
EXPLAIN SELECT * FROM big_users ORDER BY signup_at LIMIT 5;
```

```
CREATE INDEX
                                              QUERY PLAN
-------------------------------------------------------------------------------------------------------
 Limit  (cost=0.42..0.78 rows=5 width=53)
   ->  Index Scan using big_users_signup_idx on big_users  (cost=0.42..71039.09 rows=1000000 width=53)
(2 rows)
```

The index scan's **total** cost (all million rows in order) is large, but its **startup** cost is
tiny: the first row is available immediately. `Limit` stops after 5 rows, so it pays only a
fraction: its total cost is the startup cost plus 5/1,000,000 of the scan. That's why `ORDER BY
indexed_col LIMIT n` is fast and why the planner loves it. A node that must see **all** its input
before producing anything, like `Sort` or `HashAggregate`, has a startup cost close to its total:

```sql
EXPLAIN SELECT country, count(*) FROM big_users GROUP BY country;
```

```
                                            QUERY PLAN
---------------------------------------------------------------------------------------------------
 Finalize GroupAggregate  (cost=18735.66..18740.72 rows=20 width=11)
   Group Key: country
   ->  Gather Merge  (cost=18735.66..18740.32 rows=40 width=11)
         Workers Planned: 2
         ->  Sort  (cost=17735.63..17735.68 rows=20 width=11)
               Sort Key: country
               ->  Partial HashAggregate  (cost=17735.00..17735.20 rows=20 width=11)
                     Group Key: country
                     ->  Parallel Seq Scan on big_users  (cost=0.00..15651.67 rows=416667 width=3)
(9 rows)
```

```
Finalize GroupAggregate                ← 4. add up the partial counts per country
  ->  Gather Merge                     ← 3. collect the workers' sorted rows, keeping the order
        ->  Sort                       ← 2b. each process sorts its ~20 partial results
              ->  Partial HashAggregate ← 2a. each process counts its share per country
                    ->  Parallel Seq Scan ← 1. each process reads its share of the pages
```

`Workers Planned: 2`: PostgreSQL split the scan between the main process and two helper
**workers** (Day 77). `rows=20`: the planner knows there are 20 distinct countries, from its
statistics.

---

## Part 4 — The node types you'll meet daily

| Node | What it does | Typical when |
|---|---|---|
| `Seq Scan` | reads every page of the table | no usable index, or a large share of rows |
| `Index Scan` | walks an index, fetches each matching row | few matching rows |
| `Index Only Scan` | answers from the index alone (Day 74) | all needed columns in the index, pages all-visible |
| `Bitmap Index Scan` → `Bitmap Heap Scan` | collects matching row addresses, then reads the pages in physical order | "medium" selectivity; combining indexes |
| `Nested Loop` | for each outer row, look up matching inner rows | small outer side, indexed inner side |
| `Hash Join` | builds a hash table of one input, probes it with the other | joining larger sets on `=` |
| `Merge Join` | merges two inputs sorted on the join key | both sides already sorted (e.g. by index) |
| `Sort`, `Incremental Sort` | sorts rows | `ORDER BY`, merge joins, `GROUP BY` |
| `Limit` | stops after n rows | `LIMIT`, `FETCH FIRST` |
| `HashAggregate` / `GroupAggregate` | `GROUP BY` with a hash table / on sorted input | aggregation |
| `Gather` / `Gather Merge` | collects rows from parallel workers | large scans |
| `Result` | computes a value with no table | `SELECT 1`, constant expressions |
| `Append` | concatenates inputs | `UNION ALL`, partitioned tables (Day 102) |
| `Subquery Scan`, `CTE Scan` | reads from a subquery or a materialized CTE | Days 39, 41 |
| `WindowAgg` | computes window functions | Day 46 |

Joins in depth are Day 77. Here's a bigger plan to practise reading:

```sql
EXPLAIN SELECT u.country, sum(o.amount)
FROM   big_users u JOIN big_orders o ON o.user_id = u.user_id
WHERE  u.user_id <= 100
GROUP  BY u.country;
```

```
                                                       QUERY PLAN
-------------------------------------------------------------------------------------------------------------------------
 Finalize GroupAggregate  (cost=74985.92..74992.85 rows=20 width=35)
   Group Key: u.country
   ->  Gather Merge  (cost=74985.92..74992.30 rows=40 width=35)
         Workers Planned: 2
         ->  Partial GroupAggregate  (cost=73985.90..73987.66 rows=20 width=35)
               Group Key: u.country
               ->  Sort  (cost=73985.90..73986.40 rows=202 width=9)
                     Sort Key: u.country
                     ->  Hash Join  (cost=12.34..73978.16 rows=202 width=9)
                           Hash Cond: (o.user_id = u.user_id)
                           ->  Parallel Seq Scan on big_orders o  (cost=0.00..68497.11 rows=2083311 width=14)
                           ->  Hash  (cost=11.12..11.12 rows=97 width=11)
                                 ->  Index Scan using big_users_pkey on big_users u  (cost=0.42..11.12 rows=97 width=11)
                                       Index Cond: (user_id <= 100)
(14 rows)
```

Reading inside out:

1. `Index Scan using big_users_pkey`: find users 1–100 (about 97 rows, the planner estimates).
2. `Hash`: build a hash table of those users.
3. `Seq Scan on big_orders` (in parallel): read all 5 million orders, there's no index on
   `user_id`, and probe the hash table with each (`Hash Join`).
4. Each process sorts its joined rows by country and sums them (`Partial GroupAggregate`); `Gather
   Merge` collects them in order and `Finalize GroupAggregate` adds the partial sums.

The expensive line is obvious: reading every order to find a few hundred. An index on
`big_orders (user_id)` would change the plan completely (problem 13).

### `Filter` vs `Index Cond`

- `Index Cond`: the condition was used to **navigate** an index: only matching entries were read.
- `Filter`: the condition was **checked on each row** after reading it: the rows that fail were read
  for nothing.

A `Filter` under a `Seq Scan` on a big table, removing almost every row, is the classic sign of a
missing index or a non-sargable condition (Day 74).

---

## Part 5 — `EXPLAIN ANALYZE`: estimates vs reality

`EXPLAIN` shows the plan and **estimates**. `EXPLAIN ANALYZE` **runs** the query and adds what
actually happened. `TIMING OFF` and `SUMMARY OFF` hide the times (they differ on every run;
Day 76 reads them), leaving the reproducible numbers:

```sql
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF)
SELECT * FROM big_users WHERE country = 'SE' AND plan = 'pro';
```

```
                                                QUERY PLAN
-----------------------------------------------------------------------------------------------------------
 Gather  (cost=1000.00..20198.60 rows=14636 width=53) (actual rows=14286 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   ->  Parallel Seq Scan on big_users  (cost=0.00..17735.00 rows=6098 width=53) (actual rows=4762 loops=3)
         Filter: ((country = 'SE'::text) AND (plan = 'pro'::text))
         Rows Removed by Filter: 328571
(6 rows)
```

- `rows=…` in the first parentheses: the **estimate**. `actual rows=…`: what really came out.
- `Rows Removed by Filter`: rows read and thrown away.
- `loops`: how many times this node ran, and `actual rows` is **per loop**. Under `Gather`, the
  parallel scan ran in 3 processes (the main one plus 2 workers), so `actual rows=4762 loops=3` means
  about 4,762 rows **each**, 14,286 in total; its `rows=6098` estimate is per process too. A Nested
  Loop's inner side likewise runs once per outer row.

Here the estimate is close to the truth, so the plan is trustworthy. The most useful habit in
performance work: **compare estimated and actual rows at every node**. Where they differ by 10× or
more, the planner was working blind, and that's usually where the bad plan comes from (Day 78).

```sql
SELECT count(*) FROM big_users WHERE country = 'SE' AND plan = 'pro';
```

```
 count
-------
 14286
(1 row)
```

### `EXPLAIN ANALYZE` really runs the statement

```sql
CREATE TABLE lab_explain (id integer PRIMARY KEY);
INSERT INTO lab_explain VALUES (1), (2), (3);
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) DELETE FROM lab_explain WHERE id = 2;
SELECT * FROM lab_explain ORDER BY id;
```

```
CREATE TABLE
INSERT 0 3
                                   QUERY PLAN
--------------------------------------------------------------------------------
 Delete on lab_explain (actual rows=0 loops=1)
   ->  Index Scan using lab_explain_pkey on lab_explain (actual rows=1 loops=1)
         Index Cond: (id = 2)
(3 rows)

 id
----
  1
  3
(2 rows)
```

Row 2 is **gone**. ⚠️ Never `EXPLAIN ANALYZE` an `INSERT`, `UPDATE` or `DELETE` on real data
unless you wrap it in a transaction you roll back (Day 82): `BEGIN; EXPLAIN ANALYZE …; ROLLBACK;`.
Plain `EXPLAIN` never runs anything.

```sql
DROP TABLE lab_explain;
DROP INDEX big_users_signup_idx;
```

```
DROP TABLE
DROP INDEX
```

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Reading cost as milliseconds | Wrong conclusions | Costs are relative units; time comes from `ANALYZE` |
| 2 | Reading the plan top-down | Misunderstanding the data flow | Start at the most indented node |
| 3 | Comparing costs across different queries or servers | Meaningless | Compare plans of the same query |
| 4 | Ignoring estimated vs actual rows | Missing the cause of a bad plan | Check every node (Day 78) |
| 5 | Forgetting `actual rows` is per loop | Underestimating work by `loops`× | Multiply by `loops` |
| 6 | `EXPLAIN ANALYZE` on a `DELETE` | The rows are deleted | Wrap in `BEGIN … ROLLBACK` |
| 7 | Testing plans on tiny tables | Always a seq scan | Realistic data volumes |
| 8 | Assuming `Filter` is fine | Rows read and discarded | Index or sargable rewrite |
| 9 | Expecting identical estimates on another copy | Statistics are sampled | Compare shapes, not last digits |

---

## Interview angles

- **Junior**: "How do you find out why a query is slow?" → `EXPLAIN` (plan) and `EXPLAIN ANALYZE`
  (actual run); look for full scans of big tables and big row counts.
- **Mid**: "What do the two cost numbers mean?" → Startup cost (until the first row) and total cost
  (all rows), in units relative to a sequential page read; why `LIMIT` makes startup cost matter.
- **Mid**: "Index Cond vs Filter?" → Index navigation vs per-row check after reading.
- **Senior**: "The planner chose a nested loop that ran for an hour. How do you investigate?" →
  `EXPLAIN ANALYZE`, find the node where estimated rows ≪ actual rows (loops!), then fix the
  estimate (statistics, Day 78) or the query/index, not the planner.
- **Senior**: "What does `random_page_cost` do, and when would you change it?" → Relative cost of
  random I/O; lower it on SSDs so index plans are chosen appropriately.

### 🏢 Reported in real interviews

- **Amazon, Microsoft, Atlassian** (widely reported, backend): "here's an `EXPLAIN` output: what's
  the problem?" Parts 4–5.
- **Google, Meta** (reported, data infrastructure): "how does a cost-based optimizer decide between
  an index scan and a full scan?" Part 2.

---

### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| transaction (`BEGIN … ROLLBACK`) | A group of statements that succeed or fail as one unit; `ROLLBACK` undoes them all. | — | Day 82 |
| statistics / `ANALYZE` | The sampled row counts and value distributions the planner estimates from; `ANALYZE` refreshes them. | `SELECT attname, n_distinct FROM pg_stats WHERE tablename = 'big_users' AND attname = 'country';` | Day 78 |
| extended statistics | Statistics on **combinations** of columns, so the planner stops assuming correlated columns are independent. | — | Day 78 |
| `work_mem` | The memory a sort or hash may use before spilling to disk. | `SHOW work_mem;` | Day 98 |
| join algorithms | Nested loop, hash join and merge join, and when the planner picks each. | — | Day 77 |

## Practice

> **Available:** everything from Days 1–74, plus `EXPLAIN`, `EXPLAIN (ANALYZE, TIMING OFF,
> SUMMARY OFF)`, `COSTS OFF`, and the cost settings (read them; change only with `SET` in your own
> session, and `RESET` after).
>
> Drop every index you create at the end.

### Section A — Drill (new concept only)

1. `EXPLAIN` a full scan of `big_orders`. Compute its total cost by hand from `pg_class`.
2. `EXPLAIN SELECT * FROM big_orders WHERE order_id = 123`. Which node, and what does `rows` say?
3. What do `startup` and `total` cost mean for `EXPLAIN SELECT * FROM big_orders ORDER BY order_id
   LIMIT 10`?
4. `EXPLAIN SELECT 1 + 1`. What node, and why so cheap?
5. `EXPLAIN` a join of `orders` and `customers` in `shopdb`. Which join type, and why on such small
   tables?
6. `EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF)` for `big_orders WHERE status = 'pending' AND
   currency = 'EUR'`. Compare estimated and actual rows.
7. Find a query on `big_users` whose plan shows `Rows Removed by Filter` of more than 999,000.
8. `EXPLAIN` `SELECT count(*) FROM big_events`. Name every node from the inside out.
9. With `SET max_parallel_workers_per_gather = 0`, `EXPLAIN` the same query. What changed? (Then
   `RESET`.)
10. Show that `EXPLAIN` (without `ANALYZE`) of a `DELETE` doesn't delete anything.
11. Which plan node would you expect for `SELECT DISTINCT country FROM big_users`? Check.
12. Read `EXPLAIN` for `SELECT * FROM big_users WHERE user_id IN (1, 2, 3)`: what's the `Index
    Cond`?

### Section B — Combination (with Days 01–74)

13. Create an index on `big_orders (user_id)` and `EXPLAIN` Part 4's join again. What changed, and
    by how much did the estimated total cost drop? Drop the index.
14. `EXPLAIN` `SELECT * FROM big_users ORDER BY email LIMIT 5` with and without an index on `email`.
    Compare the startup costs.
15. For `WHERE signup_at::date = '2024-03-10'` vs the half-open range (Day 74), with an index on
    `signup_at`, compare the plans' estimated total costs.
16. `EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF)` a query with a correlated subquery
    (`SELECT order_id, (SELECT email FROM big_users u WHERE u.user_id = o.user_id) FROM big_orders o
    WHERE order_id <= 3`). Find the node with `loops=3`.
17. `EXPLAIN` a `UNION ALL` of two queries on `big_users`. Which node combines them?
18. Write a query whose plan has a `Sort` node, then add an index so the `Sort` disappears.

### Section C — Recall (Days 60, 68, 72, 74)

19. (Day 74) Which of these can use an index on `(user_id, placed_at)`: `user_id = 5`,
    `placed_at > x`, `user_id = 5 ORDER BY placed_at`?
20. (Day 72) Is `'[1,5)'::int4range && '[5,9)'::int4range`?
21. (Day 68) Get the `device` from `big_events.payload` for event 1.
22. (Day 60) Why can `UPDATE … FROM` with duplicate source rows give wrong results?

### Section D — Challenge

23. A query's plan shows `Nested Loop (rows=1) (actual rows=480000 loops=1)` over a `Seq Scan` with
    `loops=1` and an `Index Scan` with `actual rows=1 loops=480000`. Explain what went wrong and where
    to look.
24. Explain why the same query can get a different plan on staging and production with identical
    schemas.
25. A developer sets `random_page_cost = 0.5` "to force index use". What's wrong with that?

---

## Solutions

### Section A

**1.**
```sql
EXPLAIN SELECT * FROM big_orders;
SELECT relpages, reltuples, round((relpages * 1.0 + reltuples * 0.01)::numeric, 2) AS computed FROM pg_class WHERE relname = 'big_orders';
```

```
                              QUERY PLAN
----------------------------------------------------------------------
 Seq Scan on big_orders  (cost=0.00..97663.47 rows=4999947 width=121)
(1 row)

 relpages |  reltuples   | computed
----------+--------------+----------
    47664 | 4.999947e+06 | 97663.47
(1 row)
```

**2.**
```sql
EXPLAIN SELECT * FROM big_orders WHERE order_id = 123;
```

```
                                     QUERY PLAN
------------------------------------------------------------------------------------
 Index Scan using big_orders_pkey on big_orders  (cost=0.43..8.45 rows=1 width=121)
   Index Cond: (order_id = 123)
(2 rows)
```

`Index Scan` on the primary key; `rows=1`, because `order_id` is unique.

**3.**
```sql
EXPLAIN SELECT * FROM big_orders ORDER BY order_id LIMIT 10;
```

```
                                             QUERY PLAN
-----------------------------------------------------------------------------------------------------
 Limit  (cost=0.43..0.79 rows=10 width=121)
   ->  Index Scan using big_orders_pkey on big_orders  (cost=0.43..177514.64 rows=4999947 width=121)
(2 rows)
```

The index scan can return its first row almost at once (startup 0.43) and would need a large total
cost for all 5 million; `Limit` stops after 10, so the query's total is tiny.

**4.**
```sql
EXPLAIN SELECT 1 + 1;
```

```
                QUERY PLAN
------------------------------------------
 Result  (cost=0.00..0.01 rows=1 width=4)
(1 row)
```

`Result`: no table, one computed row. (The planner even folded `1 + 1` to `2` before costing.)

**5.**
```sql
EXPLAIN SELECT o.order_id, c.last_name FROM orders o JOIN customers c ON c.customer_id = o.customer_id;
```

```
                               QUERY PLAN
-------------------------------------------------------------------------
 Hash Join  (cost=1.54..3.32 rows=60 width=10)
   Hash Cond: (o.customer_id = c.customer_id)
   ->  Seq Scan on orders o  (cost=0.00..1.60 rows=60 width=8)
   ->  Hash  (cost=1.24..1.24 rows=24 width=10)
         ->  Seq Scan on customers c  (cost=0.00..1.24 rows=24 width=10)
(5 rows)
```

A `Hash Join` with sequential scans: both tables are one page, so reading them whole and hashing the
smaller one is cheapest. On tiny tables, indexes rarely matter.

**6.**
```sql
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF) SELECT * FROM big_orders WHERE status = 'pending' AND currency = 'EUR';
```

```
                                                QUERY PLAN
-----------------------------------------------------------------------------------------------------------
 Gather  (cost=1000.00..92503.67 rows=125900 width=121) (actual rows=0 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   ->  Parallel Seq Scan on big_orders  (cost=0.00..78913.67 rows=52458 width=121) (actual rows=0 loops=3)
         Filter: ((status = 'pending'::text) AND (currency = 'EUR'::bpchar))
         Rows Removed by Filter: 1666667
(6 rows)
```

The estimate is about 125,000, the actual exactly 0. `status` and `currency` are both computed from
the order number (`g % 10` and `g % 4`), and `pending` (`g % 10 = 8`) only occurs on even numbers,
while `EUR` (`g % 4 = 1`) only on odd ones. The planner assumes columns are **independent** and
multiplies their selectivities (10% × 25%). Correlated columns fool it; extended statistics are the
fix (Day 78).

**7.**
```sql
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF) SELECT * FROM big_users WHERE email = 'user42@example.com';
```

```
                                             QUERY PLAN
-----------------------------------------------------------------------------------------------------
 Gather  (cost=1000.00..17693.43 rows=1 width=53) (actual rows=1 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   ->  Parallel Seq Scan on big_users  (cost=0.00..16693.33 rows=1 width=53) (actual rows=0 loops=3)
         Filter: (email = 'user42@example.com'::text)
         Rows Removed by Filter: 333333
(6 rows)
```

With no index on `email`, every row is read and all but one discarded (shared across the parallel
processes, so each line shows its own share per loop).

**8.**
```sql
EXPLAIN SELECT count(*) FROM big_events;
```

```
                                                         QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------------
 Finalize Aggregate  (cost=212768.19..212768.20 rows=1 width=8)
   ->  Gather  (cost=212767.97..212768.18 rows=2 width=8)
         Workers Planned: 2
         ->  Partial Aggregate  (cost=211767.97..211767.98 rows=1 width=8)
               ->  Parallel Index Only Scan using big_events_pkey on big_events  (cost=0.43..201351.29 rows=4166675 width=0)
(5 rows)
```

Inside out: a parallel index-only scan of the primary key (the smallest structure that has a row for
each event), partial counts per process, `Gather`, final sum.

**9.**
```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN SELECT count(*) FROM big_events;
RESET max_parallel_workers_per_gather;
```

```
SET
                                               QUERY PLAN
---------------------------------------------------------------------------------------------------------
 Aggregate  (cost=284684.78..284684.79 rows=1 width=8)
   ->  Index Only Scan using big_events_pkey on big_events  (cost=0.43..259684.73 rows=10000020 width=0)
(2 rows)

RESET
```

No `Gather` or partial aggregates: one process does all the work, at a higher estimated cost.

**10.**
```sql
CREATE TABLE lab_e10 (id integer PRIMARY KEY);
INSERT INTO lab_e10 VALUES (1), (2);
EXPLAIN DELETE FROM lab_e10;
SELECT count(*) FROM lab_e10;
DROP TABLE lab_e10;
```

```
CREATE TABLE
INSERT 0 2
                           QUERY PLAN
-----------------------------------------------------------------
 Delete on lab_e10  (cost=0.00..35.50 rows=0 width=0)
   ->  Seq Scan on lab_e10  (cost=0.00..35.50 rows=2550 width=6)
(2 rows)

 count
-------
     2
(1 row)

DROP TABLE
```

**11.**
```sql
EXPLAIN SELECT DISTINCT country FROM big_users;
```

```
                                            QUERY PLAN
---------------------------------------------------------------------------------------------------
 Unique  (cost=17698.60..17698.80 rows=20 width=3)
   ->  Sort  (cost=17698.60..17698.70 rows=40 width=3)
         Sort Key: country
         ->  Gather  (cost=17693.33..17697.53 rows=40 width=3)
               Workers Planned: 2
               ->  HashAggregate  (cost=16693.33..16693.53 rows=20 width=3)
                     Group Key: country
                     ->  Parallel Seq Scan on big_users  (cost=0.00..15651.67 rows=416667 width=3)
(8 rows)
```

`DISTINCT` is done like a `GROUP BY`: each process finds its distinct countries with a
`HashAggregate`, then the results are gathered, sorted and de-duplicated again (`Unique`).

**12.**
```sql
EXPLAIN SELECT * FROM big_users WHERE user_id IN (1, 2, 3);
```

```
                                    QUERY PLAN
----------------------------------------------------------------------------------
 Index Scan using big_users_pkey on big_users  (cost=0.42..17.33 rows=3 width=53)
   Index Cond: (user_id = ANY ('{1,2,3}'::bigint[]))
(2 rows)
```

`IN (…)` became `= ANY ('{1,2,3}')` (Day 69), and the index handles it as three lookups.

### Section B

**13.**
```sql
CREATE INDEX big_orders_user_idx ON big_orders (user_id);
EXPLAIN SELECT u.country, sum(o.amount)
FROM   big_users u JOIN big_orders o ON o.user_id = u.user_id
WHERE  u.user_id <= 100
GROUP  BY u.country;
DROP INDEX big_orders_user_idx;
```

```
CREATE INDEX
                                                  QUERY PLAN
--------------------------------------------------------------------------------------------------------------
 GroupAggregate  (cost=17373.37..17377.25 rows=20 width=35)
   Group Key: u.country
   ->  Sort  (cost=17373.37..17374.58 rows=485 width=9)
         Sort Key: u.country
         ->  Nested Loop  (cost=0.86..17351.73 rows=485 width=9)
               ->  Index Scan using big_users_pkey on big_users u  (cost=0.42..11.12 rows=97 width=11)
                     Index Cond: (user_id <= 100)
               ->  Index Scan using big_orders_user_idx on big_orders o  (cost=0.43..178.31 rows=46 width=14)
                     Index Cond: (user_id = u.user_id)
(9 rows)

DROP INDEX
```

Now a `Nested Loop`: for each of the ~100 users, look up their orders in the new index. The
estimated total falls from about 75,000 units (scanning 5 million orders) to about 17,000.

**14.**
```sql
EXPLAIN SELECT * FROM big_users ORDER BY email LIMIT 5;
```

```
                                          QUERY PLAN
----------------------------------------------------------------------------------------------
 Limit  (cost=23572.38..23572.96 rows=5 width=53)
   ->  Gather Merge  (cost=23572.38..120801.47 rows=833334 width=53)
         Workers Planned: 2
         ->  Sort  (cost=22572.36..23614.02 rows=416667 width=53)
               Sort Key: email
               ->  Parallel Seq Scan on big_users  (cost=0.00..15651.67 rows=416667 width=53)
(6 rows)
```

```sql
CREATE INDEX big_users_email_idx ON big_users (email);
EXPLAIN SELECT * FROM big_users ORDER BY email LIMIT 5;
DROP INDEX big_users_email_idx;
```

```
CREATE INDEX
                                              QUERY PLAN
------------------------------------------------------------------------------------------------------
 Limit  (cost=0.42..0.71 rows=5 width=53)
   ->  Index Scan using big_users_email_idx on big_users  (cost=0.42..57530.98 rows=1000000 width=53)
(2 rows)

DROP INDEX
```

Without an index, every row must be read and sorted before the first comes out (startup over 23,000
units); with one, the first row is ready at once (startup 0.42).

**15.**
```sql
CREATE INDEX big_users_signup_idx ON big_users (signup_at);
EXPLAIN SELECT count(*) FROM big_users WHERE signup_at::date = '2024-03-10';
EXPLAIN SELECT count(*) FROM big_users WHERE signup_at >= '2024-03-10' AND signup_at < '2024-03-11';
DROP INDEX big_users_signup_idx;
```

```
CREATE INDEX
                                        QUERY PLAN
-------------------------------------------------------------------------------------------
 Finalize Aggregate  (cost=18740.42..18740.43 rows=1 width=8)
   ->  Gather  (cost=18740.21..18740.42 rows=2 width=8)
         Workers Planned: 2
         ->  Partial Aggregate  (cost=17740.21..17740.22 rows=1 width=8)
               ->  Parallel Seq Scan on big_users  (cost=0.00..17735.00 rows=2083 width=0)
                     Filter: ((signup_at)::date = '2024-03-10'::date)
(6 rows)

                                                                          QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=18.80..18.81 rows=1 width=8)
   ->  Index Only Scan using big_users_signup_idx on big_users  (cost=0.42..17.64 rows=461 width=0)
         Index Cond: ((signup_at >= '2024-03-10 00:00:00+00'::timestamp with time zone) AND (signup_at < '2024-03-11 00:00:00+00'::timestamp with time zone))
(3 rows)

DROP INDEX
```

**16.**
```sql
EXPLAIN (ANALYZE, TIMING OFF, SUMMARY OFF)
SELECT o.order_id, (SELECT u.email FROM big_users u WHERE u.user_id = o.user_id) AS email
FROM   big_orders o WHERE o.order_id <= 3;
```

```
                                                    QUERY PLAN
-------------------------------------------------------------------------------------------------------------------
 Index Scan using big_orders_pkey on big_orders o  (cost=0.43..33.81 rows=3 width=40) (actual rows=3 loops=1)
   Index Cond: (order_id <= 3)
   SubPlan 1
     ->  Index Scan using big_users_pkey on big_users u  (cost=0.42..8.44 rows=1 width=22) (actual rows=1 loops=3)
           Index Cond: (user_id = o.user_id)
(5 rows)
```

The subquery is a `SubPlan`: its index scan ran once per order (`loops=3`), each returning one row.

**17.**
```sql
EXPLAIN SELECT user_id FROM big_users WHERE user_id <= 2 UNION ALL SELECT user_id FROM big_users WHERE user_id >= 999999;
```

```
                                              QUERY PLAN
-------------------------------------------------------------------------------------------------------
 Append  (cost=0.42..8.94 rows=4 width=8)
   ->  Index Only Scan using big_users_pkey on big_users  (cost=0.42..4.46 rows=2 width=8)
         Index Cond: (user_id <= 2)
   ->  Index Only Scan using big_users_pkey on big_users big_users_1  (cost=0.42..4.46 rows=2 width=8)
         Index Cond: (user_id >= 999999)
(5 rows)
```

`Append` concatenates its children's output.

**18.**
```sql
EXPLAIN SELECT user_id, signup_at FROM big_users WHERE country = 'SE' ORDER BY signup_at LIMIT 10;
CREATE INDEX big_users_country_signup_idx ON big_users (country, signup_at);
EXPLAIN SELECT user_id, signup_at FROM big_users WHERE country = 'SE' ORDER BY signup_at LIMIT 10;
DROP INDEX big_users_country_signup_idx;
```

```
                                         QUERY PLAN
---------------------------------------------------------------------------------------------
 Limit  (cost=18154.36..18155.52 rows=10 width=16)
   ->  Gather Merge  (cost=18154.36..23132.40 rows=42666 width=16)
         Workers Planned: 2
         ->  Sort  (cost=17154.33..17207.66 rows=21333 width=16)
               Sort Key: signup_at
               ->  Parallel Seq Scan on big_users  (cost=0.00..16693.33 rows=21333 width=16)
                     Filter: (country = 'SE'::text)
(7 rows)

CREATE INDEX
                                                 QUERY PLAN
-------------------------------------------------------------------------------------------------------------
 Limit  (cost=0.42..9.69 rows=10 width=16)
   ->  Index Scan using big_users_country_signup_idx on big_users  (cost=0.42..47431.68 rows=51200 width=16)
         Index Cond: (country = 'SE'::text)
(3 rows)

DROP INDEX
```

Equality column first, sort column second (Day 74): the index returns Swedish users already in
`signup_at` order, so `Limit` reads 10 entries and stops.

### Section C

**19.** `user_id = 5` ✅; `placed_at > x` ❌ (not a leftmost prefix); `user_id = 5 ORDER BY placed_at`
✅, and without a sort (Day 74).

**20.**
```sql
SELECT '[1,5)'::int4range && '[5,9)'::int4range AS overlap;
```

```
 overlap
---------
 f
(1 row)
```

Half-open ranges that touch don't overlap (Day 70).

**21.**
```sql
SELECT payload ->> 'device' AS device FROM big_events WHERE event_id = 1;
```

```
 device
---------
 desktop
(1 row)
```

**22.** Each target row is updated at most once, from whichever matching source row the join happens
to produce first; the others are silently ignored, with no error. Aggregate the source to one row per
target first (Day 60).

### Section D

**23.** The planner estimated the outer side would produce **1** row, so a nested loop (one index
lookup per outer row) looked cheapest. In reality 480,000 rows came out, so the inner index scan ran
480,000 times. Look at the outer `Seq Scan`'s own estimated vs actual rows: that's the misestimate.
Typical causes are stale statistics, correlated columns, or a condition the planner can't estimate
(a function, a type cast). Fix the estimate (`ANALYZE`, extended statistics, a sargable rewrite,
Day 78); then a hash join will be chosen.

**24.** Plans depend on statistics (row counts, value distributions, sampled differently), data
volume and distribution (staging is usually smaller and less skewed), cost settings
(`random_page_cost`, `work_mem`, parallel settings, Day 98) and even cached table sizes. Compare
`EXPLAIN` on both, check `pg_stats` and the settings, and test performance on production-like data.

**25.** Making random reads appear **cheaper than sequential** ones is physically false, and it
applies to **every** query: the planner will choose index scans and nested loops even where a scan or
hash join is far faster (large shares of tables, big joins). Fix the real cause of the bad plan
(estimates, missing or wrong index, non-sargable condition). If the storage is SSD, a value around
1.1 is reasonable; below `seq_page_cost` is not.

---

## Day 75 Checklist

- [ ] I can read a plan tree inside out and say which node feeds which
- [ ] I can explain `cost=startup..total`, `rows` and `width`
- [ ] I know the cost units, and I can reproduce a sequential scan's cost from `pg_class`
- [ ] I can explain why `LIMIT` makes startup cost matter
- [ ] I can name the common node types and when each appears
- [ ] I can tell `Index Cond` from `Filter` and recognise wasted reads
- [ ] I compare estimated and actual rows (per loop) with `EXPLAIN ANALYZE`
- [ ] I never `EXPLAIN ANALYZE` a write outside a transaction I can roll back

---

## What's next

**Day 76 — `EXPLAIN ANALYZE` in depth.** Today the times were hidden. Tomorrow you read them, and the
rest of what `EXPLAIN` can show: `BUFFERS` (pages found in cache vs read from disk), `VERBOSE`,
`SETTINGS`, per-node timing and loops, and the tell-tale lines when a sort or hash spills to disk.
