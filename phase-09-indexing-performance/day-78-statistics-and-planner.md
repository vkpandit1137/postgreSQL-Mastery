# Day 78 — Statistics and the Planner

> **Phase** 9 · Indexing & Performance
> **Level** Advanced
> **Time** 150 minutes
> **Prerequisites** Days 01–77
> **New concepts** cost-based optimisation · `ANALYZE` and sampling (`default_statistics_target`, 300 × target rows) · `pg_stats`: `null_frac`, `n_distinct`, `most_common_vals` / `most_common_freqs`, `histogram_bounds`, `correlation` · how selectivity is computed (MCVs for `=`, histograms for ranges, `null_frac`) · default selectivities when the planner can't see (`=` 0.5%, ranges ⅓) · the independence assumption · extended statistics: `CREATE STATISTICS` (`dependencies`, `ndistinct`, `mcv`), `pg_stats_ext` · skew and `ALTER TABLE … ALTER COLUMN … SET STATISTICS` · stale statistics, autoanalyze thresholds · join ordering: dynamic programming, GEQO, `join_collapse_limit`, `from_collapse_limit` · planner settings (`random_page_cost`, `effective_cache_size`, `work_mem`, `enable_*`) · a method for debugging bad estimates

---

## Why this matters

Every plan choice you saw in Days 75–77 (index or scan, nested loop or hash join, which table
first) came from **estimated row counts**. The planner is a **cost-based optimiser**: it
enumerates possible plans, estimates the cost of each from those row counts, and picks the
cheapest. When the estimates are right it's remarkably good; when they're wrong it can pick a plan
thousands of times slower.

Almost every bad plan in production is a bad **estimate**: a column whose values are skewed, two
columns that are correlated, statistics that are stale after a big load, or a condition the planner
can't see through. Today you learn where estimates come from, how to read them, and how to fix
them, without ever "forcing" a plan.

> **Reproducible statistics.** `ANALYZE` reads a **random sample** of 300 × 100 = 30,000 rows. On the
> big tables, every `ANALYZE` gives slightly different numbers, so their demonstrations are marked
> `norun` (real output, shown as examples). The lab table below has exactly 30,000 rows, so
> `ANALYZE` reads **all** of them and its statistics are the same for everyone.

---

## Part 1 — Before and after `ANALYZE`

```sql
CREATE TABLE lab_people (
    id      integer PRIMARY KEY,
    city    text NOT NULL,
    country text NOT NULL,
    age     integer,
    vip     boolean NOT NULL
) WITH (autovacuum_enabled = false);
INSERT INTO lab_people
SELECT g,
       (ARRAY['Berlin', 'Munich', 'Hamburg', 'Paris', 'Lyon', 'Madrid'])[1 + g % 6],
       (ARRAY['DE', 'DE', 'DE', 'FR', 'FR', 'ES'])[1 + g % 6],
       CASE WHEN g % 50 = 0 THEN NULL ELSE 18 + g % 60 END,
       g % 100 = 0
FROM   generate_series(1, 30000) AS g(g);
EXPLAIN SELECT * FROM lab_people WHERE city = 'Berlin';
```

```
CREATE TABLE
INSERT 0 30000
                          QUERY PLAN
--------------------------------------------------------------
 Seq Scan on lab_people  (cost=0.00..384.00 rows=77 width=73)
   Filter: (city = 'Berlin'::text)
(2 rows)
```

(`autovacuum_enabled = false` stops the background process from analyzing the table on its own
while we experiment, Day 73.) With no statistics at all, the planner guessed **77 rows** from the
table's size and a default selectivity. There are really 5,000 Berlin rows. Now gather statistics:

```sql
ANALYZE lab_people;
EXPLAIN SELECT * FROM lab_people WHERE city = 'Berlin';
```

```
ANALYZE
                           QUERY PLAN
----------------------------------------------------------------
 Seq Scan on lab_people  (cost=0.00..567.00 rows=5000 width=18)
   Filter: (city = 'Berlin'::text)
(2 rows)
```

5,000: exactly right. `ANALYZE` samples rows and stores per-column summaries; `VACUUM ANALYZE` and
**autovacuum** (Day 85) run it too. Each statistics object is visible in `pg_stats`.

---

## Part 2 — What `pg_stats` records

```sql
SELECT attname, null_frac, n_distinct, most_common_vals, most_common_freqs
FROM   pg_stats WHERE tablename = 'lab_people' AND attname IN ('city', 'country', 'vip') ORDER BY attname;
```

```
 attname | null_frac | n_distinct |             most_common_vals              |                          most_common_freqs
---------+-----------+------------+-------------------------------------------+---------------------------------------------------------------------
 city    |         0 |          6 | {Berlin,Hamburg,Lyon,Madrid,Munich,Paris} | {0.16666667,0.16666667,0.16666667,0.16666667,0.16666667,0.16666667}
 country |         0 |          3 | {DE,FR,ES}                                | {0.5,0.33333334,0.16666667}
 vip     |         0 |          2 | {f,t}                                     | {0.99,0.01}
(3 rows)
```

| Column | Meaning |
|---|---|
| `null_frac` | fraction of rows that are `NULL` |
| `n_distinct` | number of distinct values; **negative** means "a fraction of the row count" (−1 = all distinct) |
| `most_common_vals` (MCV) | the most frequent values… |
| `most_common_freqs` | …and the fraction of rows each has |
| `histogram_bounds` | values dividing the **other** (non-MCV) values into equal-population buckets |
| `correlation` | how well physical order matches value order (Day 77) |

```sql
SELECT attname, null_frac, n_distinct, array_length(histogram_bounds, 1) AS histogram_bounds, round(correlation::numeric, 3) AS correlation
FROM   pg_stats WHERE tablename = 'lab_people' AND attname IN ('id', 'age') ORDER BY attname;
```

```
 attname | null_frac | n_distinct | histogram_bounds | correlation
---------+-----------+------------+------------------+-------------
 age     |      0.02 |         60 |                ␀ |       0.019
 id      |         0 |         -1 |              101 |       1.000
(2 rows)
```

`id` is unique (`n_distinct = -1`) and stored in order (correlation 1), so its distribution is a
histogram of 101 boundaries (100 buckets of 300 ids each). `age` has 60 values, all common enough to
be MCVs (no histogram), and 2% `NULL`s.

### How estimates are computed

**Equality on an MCV**: rows × frequency. Berlin: 30,000 × 0.1667 = 5,000. **A range**: how many
histogram buckets the range covers × rows per bucket:

```sql
EXPLAIN SELECT * FROM lab_people WHERE id < 3000;
```

```
                                       QUERY PLAN
----------------------------------------------------------------------------------------
 Index Scan using lab_people_pkey on lab_people  (cost=0.29..111.77 rows=2999 width=18)
   Index Cond: (id < 3000)
(2 rows)
```

`id < 3000` covers 10 of 100 buckets, minus a sliver: about 2,999. **`IS NULL`**: rows ×
`null_frac`:

```sql
EXPLAIN SELECT * FROM lab_people WHERE age IS NULL;
```

```
                          QUERY PLAN
---------------------------------------------------------------
 Seq Scan on lab_people  (cost=0.00..492.00 rows=600 width=18)
   Filter: (age IS NULL)
(2 rows)
```

30,000 × 0.02 = 600. And for a value not in the MCV list, the planner spreads the remaining
frequency evenly over the remaining distinct values. These are the formulas behind every `rows=` in
a plan.

### When the planner can't see

Wrap a column in a function or arithmetic (Day 74) and the statistics no longer apply. The planner
falls back to **fixed default selectivities**:

```sql
EXPLAIN SELECT * FROM lab_people WHERE lower(city) = 'berlin';
EXPLAIN SELECT * FROM lab_people WHERE age + 0 > 70;
EXPLAIN SELECT * FROM lab_people WHERE age > 70;
SELECT count(*) AS actual_age_over_70 FROM lab_people WHERE age > 70;
```

```
                          QUERY PLAN
---------------------------------------------------------------
 Seq Scan on lab_people  (cost=0.00..642.00 rows=150 width=18)
   Filter: (lower(city) = 'berlin'::text)
(2 rows)

                           QUERY PLAN
-----------------------------------------------------------------
 Seq Scan on lab_people  (cost=0.00..642.00 rows=10000 width=18)
   Filter: ((age + 0) > 70)
(2 rows)

                           QUERY PLAN
----------------------------------------------------------------
 Seq Scan on lab_people  (cost=0.00..567.00 rows=3500 width=18)
   Filter: (age > 70)
(2 rows)

 actual_age_over_70
--------------------
               3500
(1 row)
```

- `lower(city) = …`: **0.5%** of the rows (150): the default for "equality on something I know nothing
  about". The truth is 5,000.
- `age + 0 > 70`: **⅓** of the rows (10,000): the default for an unknown range. The truth is 3,500.
- `age > 70`: 3,500, exactly right, from the MCV list.

So non-sargable conditions don't just stop index use; they also **blind the estimate**, which can
corrupt the rest of the plan (an expression index, Day 79, also gets its own statistics).

---

## Part 3 — Correlated columns and extended statistics

The planner assumes columns are **independent**: the selectivity of `a = x AND b = y` is
selectivity(`a = x`) × selectivity(`b = y`). Cities and countries aren't independent:

```sql
EXPLAIN SELECT * FROM lab_people WHERE city = 'Berlin' AND country = 'DE';
SELECT count(*) AS actual FROM lab_people WHERE city = 'Berlin' AND country = 'DE';
EXPLAIN SELECT * FROM lab_people WHERE city = 'Berlin' AND country = 'FR';
```

```
                           QUERY PLAN
----------------------------------------------------------------
 Seq Scan on lab_people  (cost=0.00..642.00 rows=2500 width=18)
   Filter: ((city = 'Berlin'::text) AND (country = 'DE'::text))
(2 rows)

 actual
--------
   5000
(1 row)

                           QUERY PLAN
----------------------------------------------------------------
 Seq Scan on lab_people  (cost=0.00..642.00 rows=1667 width=18)
   Filter: ((city = 'Berlin'::text) AND (country = 'FR'::text))
(2 rows)
```

- Berlin **and** DE: 1/6 × 1/2 × 30,000 = 2,500 estimated; really 5,000 (every Berlin row is DE).
- Berlin **and** FR: 1/6 × 1/3 × 30,000 = 1,667 estimated; really 0.

Day 75's `status = 'pending' AND currency = 'EUR'` (estimated 125,900, actual 0) was the same
mistake. **Extended statistics** teach the planner about combinations of columns:

```sql
CREATE STATISTICS lab_people_city_country (dependencies, ndistinct, mcv) ON city, country FROM lab_people;
ANALYZE lab_people;
EXPLAIN SELECT * FROM lab_people WHERE city = 'Berlin' AND country = 'DE';
EXPLAIN SELECT * FROM lab_people WHERE city = 'Berlin' AND country = 'FR';
```

```
CREATE STATISTICS
ANALYZE
                           QUERY PLAN
----------------------------------------------------------------
 Seq Scan on lab_people  (cost=0.00..642.00 rows=5000 width=18)
   Filter: ((city = 'Berlin'::text) AND (country = 'DE'::text))
(2 rows)

                           QUERY PLAN
----------------------------------------------------------------
 Seq Scan on lab_people  (cost=0.00..642.00 rows=1 width=18)
   Filter: ((city = 'Berlin'::text) AND (country = 'FR'::text))
(2 rows)
```

5,000 and 1: right. The three kinds:

| Kind | Records | Fixes |
|---|---|---|
| `dependencies` | how strongly one column determines another (a functional dependency, Day 63) | `AND` of equalities on dependent columns |
| `ndistinct` | the number of distinct **combinations** | `GROUP BY a, b` row estimates |
| `mcv` | the most common **combinations** and their frequencies | `AND`s, including combinations that never occur |

```sql
SELECT statistics_name, attnames, dependencies FROM pg_stats_ext WHERE statistics_name = 'lab_people_city_country';
```

```
     statistics_name     |    attnames    |               dependencies
-------------------------+----------------+------------------------------------------
 lab_people_city_country | {city,country} | {"2 => 3": 1.000000, "3 => 2": 0.166667}
(1 row)
```

`"2 => 3": 1.000000` (column 2 `city` determines column 3 `country` completely) and
`"3 => 2": 0.166667` (the country tells you little about the city). Create extended statistics
when `EXPLAIN ANALYZE` shows a big misestimate on conditions or groups over columns that move
together: city/postcode, product/category, status/type.

---

## Part 4 — Skew, sample size and stale statistics

### Skewed data

The MCV list holds at most `default_statistics_target` (100) values. `big_orders` has 200 heavy
users with about 5,000 orders each (Day 76), and 999,800 users with about 4:

```sql
SELECT count(*) FILTER (WHERE user_id = 6) AS user_6_orders, count(*) FILTER (WHERE user_id = 7) AS user_7_orders FROM big_orders;
```

```
 user_6_orders | user_7_orders
---------------+---------------
          5000 |             5
(1 row)
```

```sql
-- norun: estimates from a sampled ANALYZE vary; real output from the verification machine
EXPLAIN SELECT * FROM big_orders WHERE user_id = 6;
```

```
 Gather  (cost=1000.00..74709.49 rows=41 width=121)
   ->  Parallel Seq Scan on big_orders  (cost=0.00..73705.39 rows=17 width=121)
         Filter: (user_id = 6)
```

Estimated 41, actual 5,000: user 6 didn't make the 100-value MCV list, so it got the "average"
estimate. Joined to other tables, a 120× underestimate like this is exactly what turns a hash join
into a disastrous nested loop. The fix is a bigger sample and MCV list **for that column**:

```sql
-- norun: sampled; real output from the verification machine
ALTER TABLE big_orders ALTER COLUMN user_id SET STATISTICS 1000;
ANALYZE big_orders;
EXPLAIN SELECT * FROM big_orders WHERE user_id = 6;
EXPLAIN SELECT * FROM big_orders WHERE user_id = 7;
SELECT array_length(most_common_vals::text::bigint[], 1) AS mcv_entries FROM pg_stats WHERE tablename = 'big_orders' AND attname = 'user_id';
```

```
 Gather  (cost=1000.00..75252.37 rows=5467 width=121)
   ->  Parallel Seq Scan on big_orders  (cost=0.00..73705.67 rows=2278 width=121)
         Filter: (user_id = 6)
 Gather  (cost=1000.00..74706.47 rows=8 width=121)
   ->  Parallel Seq Scan on big_orders  (cost=0.00..73705.67 rows=3 width=121)
         Filter: (user_id = 7)
 mcv_entries
-------------
         200
```

With a target of 1,000 (sampling 300,000 rows), all 200 heavy users are in the MCV list: user 6 ≈
5,467, user 7 ≈ 8, both close to the truth. Larger targets make `ANALYZE` slower and planning
slightly slower, so raise them **per column**, where skew matters. Put it back afterwards:

```sql
-- norun: restores the default; part of the example above
ALTER TABLE big_orders ALTER COLUMN user_id SET STATISTICS -1;
ANALYZE big_orders;
```

### Stale statistics

Statistics describe the table **as of the last `ANALYZE`**. After a big change they lie until
autoanalyze catches up: by default, when changed rows exceed 50 + 10% of the table:

```sql
SELECT name, setting FROM pg_settings WHERE name IN ('autovacuum_analyze_threshold', 'autovacuum_analyze_scale_factor') ORDER BY name;
```

```
              name               | setting
---------------------------------+---------
 autovacuum_analyze_scale_factor | 0.1
 autovacuum_analyze_threshold    | 50
(2 rows)
```

Watch it happen on the lab table (still 30,000 rows in total, so exact): replace 10,000 rows with a
new city:

```sql
DELETE FROM lab_people WHERE id > 20000;
INSERT INTO lab_people SELECT g, 'Rome', 'IT', 30, false FROM generate_series(20001, 30000) AS g(g);
EXPLAIN SELECT * FROM lab_people WHERE city = 'Rome';
```

```
DELETE 10000
INSERT 0 10000
                         QUERY PLAN
-------------------------------------------------------------
 Seq Scan on lab_people  (cost=0.00..753.05 rows=1 width=18)
   Filter: (city = 'Rome'::text)
(2 rows)
```

The statistics still say there's no Rome: estimated 1 row, while a third of the table is Roman. A
join driven by this estimate would choose a nested loop over 10,000 rows. After `ANALYZE`:

```sql
ANALYZE lab_people;
EXPLAIN SELECT * FROM lab_people WHERE city = 'Rome';
DROP TABLE lab_people;
```

```
ANALYZE
                           QUERY PLAN
-----------------------------------------------------------------
 Seq Scan on lab_people  (cost=0.00..630.00 rows=10000 width=18)
   Filter: (city = 'Rome'::text)
(2 rows)

DROP TABLE
```

> **Rule:** after a bulk load or a large delete/update, run `ANALYZE` on the table yourself, before
> the queries that depend on it. Autoanalyze will get there, but not before your next query.

---

## Part 5 — Join ordering

For `A JOIN B JOIN C JOIN D`, the planner may join in any order that gives the same result: (A⋈B)⋈C,
(B⋈C)⋈A, … The number of orders grows factorially with the number of tables. PostgreSQL searches
them with **dynamic programming** (best plan for every pair, then every triple built from the best
pairs, …) up to a limit, and beyond it switches to **GEQO**, a genetic algorithm that finds a good
order without trying them all:

```sql
SELECT name, setting FROM pg_settings WHERE name IN ('geqo_threshold', 'join_collapse_limit', 'from_collapse_limit', 'geqo') ORDER BY name;
```

```
        name         | setting
---------------------+---------
 from_collapse_limit | 8
 geqo                | on
 geqo_threshold      | 12
 join_collapse_limit | 8
(4 rows)
```

| Setting | Meaning |
|---|---|
| `geqo_threshold` (12) | with this many tables (or more) in one join problem, use GEQO |
| `join_collapse_limit` (8) | explicit `JOIN`s are reordered freely up to this many tables; beyond, the written order is partly kept |
| `from_collapse_limit` (8) | the same for subqueries in `FROM` merged into the outer query |

Practical consequences: with fewer than 8 tables, **the order you write joins in doesn't matter**,
the planner reorders them; with many tables, plans can become less stable, and for very large
queries the written order starts to matter. Join ordering is where bad row estimates do the most
damage: one wrong estimate early in the order compounds through every later join.

---

## Part 6 — Planner settings, and a debugging method

| Setting | What it tells the planner | Typical change |
|---|---|---|
| `random_page_cost` (4) | cost of a random page read vs a sequential one (1) | ~1.1 on SSDs |
| `effective_cache_size` (4 GB) | how much data the OS + PostgreSQL probably cache | about ½–¾ of RAM; higher favours index scans |
| `work_mem` (4 MB) | memory per sort/hash | raise per session for big reports (Day 76) |
| `default_statistics_target` (100) | MCV/histogram size, sample size | raise per column where skewed |
| `enable_*` (on) | which node types are allowed | diagnostics only (Day 77) |

None of these is a fix for one bad query; they describe your hardware and workload (Day 98).

### Debugging a bad estimate

1. `EXPLAIN (ANALYZE, BUFFERS)` and find the **lowest** node where estimated and actual rows diverge
   by 10× or more. Everything above it inherits the error.
2. Look at its condition:
   - **Stale?** Compare with reality; `ANALYZE` the table; check `last_analyze`/`last_autoanalyze` in
     `pg_stat_user_tables`.
   - **Skewed column?** Check `pg_stats` for the value; raise that column's statistics target.
   - **Several correlated columns?** `CREATE STATISTICS`.
   - **Function, cast or arithmetic on a column?** Make it sargable, or add an expression index (which
     gets its own statistics, Day 79).
   - **Join selectivity?** Often correlated join keys; check each input's estimate first.
3. Re-run and confirm the estimate, then the plan, improved. Fix the **estimate**, and let the planner
   do its job.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | No `ANALYZE` after a bulk load | Estimates from the old data; terrible plans | `ANALYZE` right after loading |
| 2 | Non-sargable conditions | Default 0.5% / ⅓ selectivity | Rewrite, or an expression index |
| 3 | Correlated columns | Multiplied selectivities: under- or overestimates | `CREATE STATISTICS` |
| 4 | Skewed values outside the MCV list | Huge underestimates for heavy values | Raise that column's statistics target |
| 5 | Raising `default_statistics_target` globally | Slower `ANALYZE` and planning everywhere | Per column |
| 6 | "Fixing" plans with `enable_* = off` | Breaks other queries; hides the cause | Fix the estimate |
| 7 | Reading `n_distinct = -1` as "one value" | Misreading statistics | Negative = fraction of rows |
| 8 | Comparing estimates between copies of a database | Sampling differences | Compare shapes and orders of magnitude |
| 9 | Ignoring the lowest misestimated node | Chasing symptoms higher up | Start from the bottom |

---

## Interview angles

- **Junior**: "What does `ANALYZE` do?" → Samples rows and stores per-column statistics the planner
  uses to estimate row counts.
- **Mid**: "Why can a query get a bad plan right after a big data load?" → Stale statistics; run
  `ANALYZE`.
- **Mid**: "How does PostgreSQL estimate `WHERE status = 'x'`?" → MCV frequency if `'x'` is common;
  otherwise the remaining frequency spread over the remaining distinct values.
- **Senior**: "Two filters each match 10% but together match 10%, and the planner estimates 1%.
  Why, and what do you do?" → Independence assumption with correlated columns; `CREATE STATISTICS
  … (dependencies, mcv)`.
- **Senior**: "How does the planner choose join order for 15 tables?" → DP up to `geqo_threshold`,
  GEQO beyond; `join_collapse_limit` affects whether explicit joins are reordered; estimates compound.

### 🏢 Reported in real interviews

- **Google, Microsoft (SQL Server team), Oracle** (widely reported, DBMS internals): "how does a
  cost-based optimizer estimate cardinality, and why does it go wrong?" Parts 2–4.
- **Datadog, Heroku** (reported, database reliability; both have published posts about plan
  regressions): "a query's plan suddenly changed and it's 100× slower. Walk me through
  investigating." Part 6.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| expression index | An index on a computed value such as `lower(email)`, so queries that filter on that expression can use it. | — | Day 79 |
| autovacuum | The background process that vacuums and analyzes tables automatically, by thresholds. | `SHOW autovacuum;` | Day 85 |
| server configuration (`postgresql.conf`) | Where settings such as `work_mem` and `random_page_cost` are set for the whole server. | `SHOW config_file;` | Day 98 |
| `pg_stat_user_tables` | Per-table activity statistics: rows inserted/updated, last vacuum and analyze times. | `SELECT relname, n_live_tup FROM pg_stat_user_tables WHERE relname = 'orders';` | Day 104 |

---

## Practice

> **Available:** everything from Days 1–77, plus `ANALYZE`, `pg_stats`, `pg_stats_ext`,
> `CREATE STATISTICS`, `ALTER TABLE … ALTER COLUMN … SET STATISTICS`, and the planner settings in
> your own session.
>
> Use lab tables of **at most 30,000 rows** for exact, reproducible statistics. On the big tables,
> answers with estimates are approximate. Drop what you create.

### Section A — Drill (new concept only)

1. Create a 20,000-row lab table with a `color` column (red, green, blue in equal thirds). Show the
   estimate for `color = 'red'` before and after `ANALYZE`.
2. Show that table's `pg_stats` row for `color`.
3. Add a column with values 1..20,000 (unique). What's its `n_distinct`?
4. Estimate `WHERE n < 2000` by hand from the histogram idea, then check with `EXPLAIN`.
5. Make 10% of a column `NULL` and show the `IS NULL` estimate.
6. Show the default selectivity for `upper(color) = 'RED'`.
7. Show the default selectivity for `n * 2 > 30000`, and compare with `n > 15000`.
8. Create two perfectly correlated columns (`a = b`, 100 values each) and show the misestimate for
   `a = 1 AND b = 1`.
9. Fix it with `CREATE STATISTICS` and show the new estimate.
10. Show the `dependencies` recorded for it.
11. Show `geqo_threshold` and `join_collapse_limit`.
12. Change 1/3 of a lab table's rows to a new value without `ANALYZE`, show the stale estimate, then
    fix it.

### Section B — Combination (with Days 01–77)

13. `EXPLAIN` a `GROUP BY city, country` on a correlated lab table before and after
    `CREATE STATISTICS … (ndistinct)`. What changes in the estimate?
14. In `shopdb`, read `pg_stats` for `orders.status`. Which statuses are MCVs, and what's the
    frequency of `delivered`? Compare with a `count(*)`.
15. Show that `big_orders.status` has exactly 4 MCVs and that their frequencies are close to 70/10/10/10%.
16. 👀 For `big_orders`, compare the estimate for `currency = 'EUR' AND status = 'pending'` with reality,
    and explain why `CREATE STATISTICS` would fix it. (Don't change the big table.)
17. Build a 30,000-row lab table with one very common value (90% of rows) and 3,000 rare values;
    compare estimates for the common value and a rare one.
18. Show that `big_users` has statistics (rows in `pg_stats`), and find where PostgreSQL records
    **when** it was last analyzed.

### Section C — Recall (Days 63, 71, 75, 77)

19. (Day 77) Which join algorithm works for `ON a.x < b.y`, and why?
20. (Day 75) What do the two numbers in `cost=0.42..8.44` mean?
21. (Day 71) Why can't a generated column use `now()`?
22. (Day 63) City → country is a functional dependency. What does extended statistics' `dependencies`
    have to do with it?

### Section D — Challenge

23. A query joins `orders` (filtered by `status = 'open' AND region = 'EU'`) to `order_lines`. The
    plan is a nested loop estimated at 20 outer rows; `EXPLAIN ANALYZE` shows 180,000. Diagnose and
    fix, step by step.
24. Why does `ANALYZE` sample instead of reading the whole table, and what's the risk?
25. A developer wants to set `enable_nestloop = off` in `postgresql.conf` "because nested loops are
    always the slow part of our plans". Respond.

---

## Solutions

### Section A

**1.**
```sql
CREATE TABLE lab_colors (id integer PRIMARY KEY, color text NOT NULL, n integer, maybe integer) WITH (autovacuum_enabled = false);
INSERT INTO lab_colors SELECT g, (ARRAY['red', 'green', 'blue'])[1 + g % 3], g, CASE WHEN g % 10 = 0 THEN NULL ELSE g END
FROM   generate_series(1, 20000) AS g(g);
EXPLAIN SELECT * FROM lab_colors WHERE color = 'red';
ANALYZE lab_colors;
EXPLAIN SELECT * FROM lab_colors WHERE color = 'red';
```

```
CREATE TABLE
INSERT 0 20000
                          QUERY PLAN
--------------------------------------------------------------
 Seq Scan on lab_colors  (cost=0.00..289.50 rows=68 width=44)
   Filter: (color = 'red'::text)
(2 rows)

ANALYZE
                           QUERY PLAN
----------------------------------------------------------------
 Seq Scan on lab_colors  (cost=0.00..370.00 rows=6666 width=17)
   Filter: (color = 'red'::text)
(2 rows)
```

**2.**
```sql
SELECT null_frac, n_distinct, most_common_vals, most_common_freqs FROM pg_stats WHERE tablename = 'lab_colors' AND attname = 'color';
```

```
 null_frac | n_distinct | most_common_vals |    most_common_freqs
-----------+------------+------------------+--------------------------
         0 |          3 | {blue,green,red} | {0.33335,0.33335,0.3333}
(1 row)
```

**3.**
```sql
SELECT n_distinct FROM pg_stats WHERE tablename = 'lab_colors' AND attname = 'n';
```

```
 n_distinct
------------
         -1
(1 row)
```

`-1`: as many distinct values as rows (a negative `n_distinct` is a fraction of the row count).

**4.** 2,000 of 20,000 uniform values: 10% of the histogram, about 2,000 rows.
```sql
EXPLAIN SELECT * FROM lab_colors WHERE n < 2000;
```

```
                           QUERY PLAN
----------------------------------------------------------------
 Seq Scan on lab_colors  (cost=0.00..370.00 rows=1999 width=17)
   Filter: (n < 2000)
(2 rows)
```

**5.**
```sql
EXPLAIN SELECT * FROM lab_colors WHERE maybe IS NULL;
```

```
                           QUERY PLAN
----------------------------------------------------------------
 Seq Scan on lab_colors  (cost=0.00..320.00 rows=2000 width=17)
   Filter: (maybe IS NULL)
(2 rows)
```

**6.**
```sql
EXPLAIN SELECT * FROM lab_colors WHERE upper(color) = 'RED';
```

```
                          QUERY PLAN
---------------------------------------------------------------
 Seq Scan on lab_colors  (cost=0.00..420.00 rows=100 width=17)
   Filter: (upper(color) = 'RED'::text)
(2 rows)
```

0.5% of 20,000 = 100, while the truth is about 6,667.

**7.**
```sql
EXPLAIN SELECT * FROM lab_colors WHERE n * 2 > 30000;
EXPLAIN SELECT * FROM lab_colors WHERE n > 15000;
```

```
                           QUERY PLAN
----------------------------------------------------------------
 Seq Scan on lab_colors  (cost=0.00..420.00 rows=6667 width=17)
   Filter: ((n * 2) > 30000)
(2 rows)

                           QUERY PLAN
----------------------------------------------------------------
 Seq Scan on lab_colors  (cost=0.00..370.00 rows=5000 width=17)
   Filter: (n > 15000)
(2 rows)
```

⅓ (6,667) for the expression; about 5,000 (the truth) for the bare column.

**8.**
```sql
CREATE TABLE lab_ab (a integer NOT NULL, b integer NOT NULL) WITH (autovacuum_enabled = false);
INSERT INTO lab_ab SELECT g % 100, g % 100 FROM generate_series(1, 30000) AS g(g);
ANALYZE lab_ab;
EXPLAIN SELECT * FROM lab_ab WHERE a = 1 AND b = 1;
SELECT count(*) FROM lab_ab WHERE a = 1 AND b = 1;
```

```
CREATE TABLE
INSERT 0 30000
ANALYZE
                       QUERY PLAN
--------------------------------------------------------
 Seq Scan on lab_ab  (cost=0.00..583.00 rows=3 width=8)
   Filter: ((a = 1) AND (b = 1))
(2 rows)

 count
-------
   300
(1 row)
```

1/100 × 1/100 × 30,000 = 3 estimated; 300 in reality.

**9.**
```sql
CREATE STATISTICS lab_ab_stats (dependencies, mcv) ON a, b FROM lab_ab;
ANALYZE lab_ab;
EXPLAIN SELECT * FROM lab_ab WHERE a = 1 AND b = 1;
```

```
CREATE STATISTICS
ANALYZE
                        QUERY PLAN
----------------------------------------------------------
 Seq Scan on lab_ab  (cost=0.00..583.00 rows=300 width=8)
   Filter: ((a = 1) AND (b = 1))
(2 rows)
```

**10.**
```sql
SELECT dependencies FROM pg_stats_ext WHERE statistics_name = 'lab_ab_stats';
DROP TABLE lab_ab;
```

```
               dependencies
------------------------------------------
 {"1 => 2": 1.000000, "2 => 1": 1.000000}
(1 row)

DROP TABLE
```

Each column determines the other completely (1.0 both ways).

**11.**
```sql
SHOW geqo_threshold;
SHOW join_collapse_limit;
```

```
 geqo_threshold
----------------
 12
(1 row)

 join_collapse_limit
---------------------
 8
(1 row)
```

**12.**
```sql
UPDATE lab_colors SET color = 'black' WHERE id % 3 = 0;
EXPLAIN SELECT * FROM lab_colors WHERE color = 'black';
ANALYZE lab_colors;
EXPLAIN SELECT * FROM lab_colors WHERE color = 'black';
```

```
UPDATE 6666
                         QUERY PLAN
-------------------------------------------------------------
 Seq Scan on lab_colors  (cost=0.00..499.50 rows=1 width=17)
   Filter: (color = 'black'::text)
(2 rows)

ANALYZE
                           QUERY PLAN
----------------------------------------------------------------
 Seq Scan on lab_colors  (cost=0.00..412.00 rows=6666 width=17)
   Filter: (color = 'black'::text)
(2 rows)
```

### Section B

**13.**
```sql
CREATE TABLE lab_cc (city text NOT NULL, country text NOT NULL) WITH (autovacuum_enabled = false);
INSERT INTO lab_cc SELECT 'city' || (g % 300), 'country' || (g % 300 / 10) FROM generate_series(1, 30000) AS g(g);
ANALYZE lab_cc;
EXPLAIN SELECT city, country, count(*) FROM lab_cc GROUP BY city, country;
CREATE STATISTICS lab_cc_nd (ndistinct) ON city, country FROM lab_cc;
ANALYZE lab_cc;
EXPLAIN SELECT city, country, count(*) FROM lab_cc GROUP BY city, country;
DROP TABLE lab_cc;
```

```
CREATE TABLE
INSERT 0 30000
ANALYZE
                            QUERY PLAN
-------------------------------------------------------------------
 HashAggregate  (cost=707.00..737.00 rows=3000 width=24)
   Group Key: city, country
   ->  Seq Scan on lab_cc  (cost=0.00..482.00 rows=30000 width=16)
(3 rows)

CREATE STATISTICS
ANALYZE
                            QUERY PLAN
-------------------------------------------------------------------
 HashAggregate  (cost=707.00..710.00 rows=300 width=24)
   Group Key: city, country
   ->  Seq Scan on lab_cc  (cost=0.00..482.00 rows=30000 width=16)
(3 rows)

DROP TABLE
```

300 cities in 30 countries. Without extended statistics the planner multiplies the distinct counts,
300 × 30 = 9,000, and caps the guess at 10% of the rows: **3,000** groups. With `ndistinct` it knows
there are exactly 300 combinations. A wrong
group estimate changes memory planning for the `HashAggregate` and the plans above it.

**14.**
```sql
SELECT most_common_vals, most_common_freqs FROM pg_stats WHERE tablename = 'orders' AND attname = 'status';
SELECT status, round(count(*)::numeric / 60, 4) AS actual_freq FROM orders GROUP BY status ORDER BY count(*) DESC;
```

```
                  most_common_vals                   |                  most_common_freqs
-----------------------------------------------------+-----------------------------------------------------
 {delivered,cancelled,pending,shipped,paid,returned} | {0.78333336,0.05,0.05,0.05,0.033333335,0.033333335}
(1 row)

  status   | actual_freq
-----------+-------------
 delivered |      0.7833
 pending   |      0.0500
 shipped   |      0.0500
 cancelled |      0.0500
 paid      |      0.0333
 returned  |      0.0333
(6 rows)
```

`orders` has 60 rows, all read by `ANALYZE`, so the frequencies are exact.

**15.**
```sql
SELECT array_length(most_common_vals::text::text[], 1) AS mcvs,
       (SELECT array_agg(round(f::numeric, 2)) FROM unnest(most_common_freqs) AS f) AS freqs_rounded
FROM   pg_stats WHERE tablename = 'big_orders' AND attname = 'status';
```

```
 mcvs |     freqs_rounded
------+-----------------------
    4 | {0.70,0.10,0.10,0.10}
(1 row)
```

Sampled, so the exact frequencies vary in the third decimal; rounded to two they're 0.70 and 0.10.

**16.**
```sql
EXPLAIN SELECT count(*) FROM big_orders WHERE currency = 'EUR' AND status = 'pending';
SELECT count(*) FROM big_orders WHERE currency = 'EUR' AND status = 'pending';
```

```
                                         QUERY PLAN
---------------------------------------------------------------------------------------------
 Finalize Aggregate  (cost=80045.03..80045.04 rows=1 width=8)
   ->  Gather  (cost=80044.81..80045.02 rows=2 width=8)
         Workers Planned: 2
         ->  Partial Aggregate  (cost=79044.81..79044.82 rows=1 width=8)
               ->  Parallel Seq Scan on big_orders  (cost=0.00..78913.67 rows=52458 width=0)
                     Filter: ((currency = 'EUR'::bpchar) AND (status = 'pending'::text))
(6 rows)

 count
-------
     0
(1 row)
```

About 125,000 estimated (the parallel scan's `rows=52458` is per process; × 2.4 processes ≈ 125,900:
25% × 10% of 5 million), 0 in reality: in this data `pending` only occurs
on even order numbers and `EUR` only on odd ones (Day 75). `CREATE STATISTICS (mcv) ON currency,
status` would record which combinations actually occur.

**17.**
```sql
CREATE TABLE lab_skew (v integer NOT NULL) WITH (autovacuum_enabled = false);
INSERT INTO lab_skew SELECT CASE WHEN g % 10 = 0 THEN g ELSE 0 END FROM generate_series(1, 30000) AS g(g);
ANALYZE lab_skew;
EXPLAIN SELECT * FROM lab_skew WHERE v = 0;
EXPLAIN SELECT * FROM lab_skew WHERE v = 150;
DROP TABLE lab_skew;
```

```
CREATE TABLE
INSERT 0 30000
ANALYZE
                          QUERY PLAN
--------------------------------------------------------------
 Seq Scan on lab_skew  (cost=0.00..508.00 rows=27000 width=4)
   Filter: (v = 0)
(2 rows)

                        QUERY PLAN
----------------------------------------------------------
 Seq Scan on lab_skew  (cost=0.00..508.00 rows=1 width=4)
   Filter: (v = 150)
(2 rows)

DROP TABLE
```

The common value is an MCV (27,000); the rare values share the remaining 10% evenly (1 each).

**18.**
```sql
SELECT count(*) AS columns_with_statistics FROM pg_stats WHERE tablename = 'big_users';
DROP TABLE lab_colors;
```

```
 columns_with_statistics
-------------------------
                       7
(1 row)

DROP TABLE
```

All 7 columns have statistics (`90_bigdata.sql` ended with `VACUUM ANALYZE`). The **time** is in
`pg_stat_user_tables.last_analyze` (a manual or `VACUUM ANALYZE`) and `last_autoanalyze`
(autovacuum): `SELECT last_analyze, last_autoanalyze FROM pg_stat_user_tables WHERE relname =
'big_users';` Those timestamps are yours alone, and activity statistics like them aren't copied when a
database is copied, so they can be empty on a restored or cloned database even though `pg_stats` is
full.

### Section C

**19.** Only a nested loop: hash and merge joins need an equality condition (Day 77).

**20.** Startup cost (0.42: before the first row) and total cost (8.44: all rows), in units relative
to one sequential page read (Day 75).

**21.** A generated column must be computable from the row alone, the same way every time
(immutable); `now()` changes (Day 71). Use `DEFAULT now()`.

**22.** `dependencies` statistics measure exactly that: how completely one column's value determines
another's in the data. A functional dependency (Day 63) shows up as a degree of 1.0, which lets the
planner stop multiplying the two selectivities.

### Section D

**23.** (1) The outer side is underestimated 9,000×, so the lowest misestimated node is the `orders`
scan with `status = 'open' AND region = 'EU'`. (2) Check each condition alone: if each estimate is
fine, the columns are correlated (open orders concentrate in EU), so the product of selectivities is
far too small; create `CREATE STATISTICS orders_status_region (dependencies, mcv) ON status, region
FROM orders; ANALYZE orders;`. If one condition alone is already wrong, check `last_analyze` (stale?)
and that value's MCV entry (skew? raise the column's statistics target). (3) Re-run `EXPLAIN
ANALYZE`: with ~180,000 outer rows estimated, the planner switches to a hash join on its own.

**24.** Reading a billion-row table to compute statistics would take as long as a full scan every
time autovacuum analyzes it. A sample of 30,000 rows (with the default target) estimates frequencies
and distributions well enough for most columns, in seconds. The risk: rare-but-important values
(heavy users, skew) can be missed or misestimated, and `n_distinct` for columns with many distinct
values is often underestimated. Fix per column with a higher statistics target, or set `n_distinct`
manually (`ALTER TABLE … ALTER COLUMN … SET (n_distinct = …)`).

**25.** Nested loops are the **best** plan for very many queries: every primary-key lookup joined to a
few rows, every small outer side with an indexed inner side. Turning them off globally makes all of
those slower (forced into hash joins that read whole tables). The slow nested loops come from
**underestimated** outer row counts; find those nodes with `EXPLAIN ANALYZE`, fix the estimates
(statistics, extended statistics, sargable conditions), and the planner will choose hash joins
where they're right.

---

## Day 78 Checklist

- [ ] I know the planner is cost-based and that its costs come from row estimates
- [ ] I can read `pg_stats`: `null_frac`, `n_distinct`, MCVs, histograms, correlation
- [ ] I can compute simple estimates by hand (MCV frequency, histogram buckets, `null_frac`)
- [ ] I know the default selectivities for conditions the planner can't see
- [ ] I can recognise and fix correlated-column misestimates with `CREATE STATISTICS`
- [ ] I can fix skew by raising a column's statistics target
- [ ] I run `ANALYZE` after bulk changes, and know autoanalyze's thresholds
- [ ] I can explain join-order search (DP, GEQO, collapse limits)
- [ ] I debug bad plans by finding the lowest misestimated node and fixing the estimate

---

## What's next

**Day 79 — Index types.** B-trees aren't the only index. Tomorrow: GIN (for full-text, JSON and
arrays), GiST and SP-GiST (ranges, geometry, nearest-neighbour), BRIN (tiny indexes for huge
append-only tables), hash indexes, and the variants of B-trees: partial, expression, covering and
unique; building them `CONCURRENTLY`, index bloat and `REINDEX`, and why LSM-tree databases like
Cassandra and RocksDB make different trade-offs.
