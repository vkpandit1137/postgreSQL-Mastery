# Day 24 — `GROUPING SETS`, `ROLLUP` and `CUBE`

> **Phase** 3 · Aggregation
> **Level** Confident Beginner
> **Time** 120–150 minutes
> **Prerequisites** Days 01–23
> **New concepts** `GROUPING SETS` · the empty grouping set `()` · `ROLLUP` · `CUBE` · the `GROUPING()` function and its bit mask · labelling subtotal rows · ordering subtotal reports · composite elements `(a, b)` · combining grouping items (cross product) · `GROUP BY DISTINCT` 🐘

---

## Why this matters

Open any finance or operations report and you will see the same shape: detail
rows, then a **subtotal** for each group, then a **grand total** at the bottom.
Payroll by job title, subtotalled by department, with a company total. Orders by
month, subtotalled by quarter and year.

Until today that report needs several separate queries — one per level of
detail — and someone pasting the results together in a spreadsheet. Today it
becomes **one query, one pass over the table**. And along the way you'll meet a
genuinely nasty `NULL` ambiguity that has put wrong numbers in real board
decks.

---

## Part 1 — The problem: three questions, three queries

The warehouse manager wants to know how many products and units we hold:
per category, per supplier, and overall. With Day 20's tools that is three
queries:

```sql
SELECT category_id, count(*) AS products, sum(stock_quantity) AS units
FROM   products
GROUP  BY category_id
ORDER  BY category_id;
```

```
 category_id | products | units
-------------+----------+-------
           1 |        4 |   180
           3 |        3 |    42
           4 |        3 |    65
           6 |        3 |    83
           7 |        3 |    15
           9 |        4 |   275
          10 |        5 |   485
(7 rows)
```

```sql
SELECT supplier_id, count(*) AS products, sum(stock_quantity) AS units
FROM   products
GROUP  BY supplier_id
ORDER  BY supplier_id;
```

```
 supplier_id | products | units
-------------+----------+-------
           1 |        3 |    97
           2 |        6 |   120
           3 |        3 |    83
           4 |        4 |   275
           5 |        3 |    15
           6 |        5 |   555
           ␀ |        1 |     0
(7 rows)
```

```sql
SELECT count(*) AS products, sum(stock_quantity) AS units
FROM   products;
```

```
 products | units
----------+-------
       25 |  1145
(1 row)
```

Three round trips, three reads of the table, and three result sets with
**different shapes** (the third has no key column at all). You can't sort them
together, page through them together or hand them to a charting tool as one
thing.

---

## Part 2 — `GROUPING SETS`

```sql
SELECT category_id,
       supplier_id,
       count(*)            AS products,
       sum(stock_quantity) AS units
FROM   products
GROUP  BY GROUPING SETS ((category_id), (supplier_id), ())
ORDER  BY category_id, supplier_id;
```

```
 category_id | supplier_id | products | units
-------------+-------------+----------+-------
           1 |           ␀ |        4 |   180
           3 |           ␀ |        3 |    42
           4 |           ␀ |        3 |    65
           6 |           ␀ |        3 |    83
           7 |           ␀ |        3 |    15
           9 |           ␀ |        4 |   275
          10 |           ␀ |        5 |   485
           ␀ |           1 |        3 |    97
           ␀ |           2 |        6 |   120
           ␀ |           3 |        3 |    83
           ␀ |           4 |        4 |   275
           ␀ |           5 |        3 |    15
           ␀ |           6 |        5 |   555
           ␀ |           ␀ |        1 |     0
           ␀ |           ␀ |       25 |  1145
(15 rows)
```

**What happened.** All three of Part 1's results, in one result set:

- Rows 1–7: grouped by `category_id` — Part 1's first query.
- Rows 8–14: grouped by `supplier_id` — Part 1's second query.
- Row 15: grouped by **nothing** — Part 1's third query.

**The rule.**

```sql
GROUP BY GROUPING SETS ( (set 1), (set 2), ..., () )
```

- Each parenthesised list is a **grouping set** — exactly what you would have
  written after a plain `GROUP BY`.
- PostgreSQL groups the rows separately by each set, computes the aggregates
  for each, and stacks all the resulting rows into one output.
- `()` — the **empty grouping set** — means "group by nothing": one row
  aggregating everything. It is the grand total.
- A column that is **not** part of the set a row came from is shown as `NULL`
  in that row. That's why `supplier_id` is `␀` in rows 1–7: those rows weren't
  grouped by supplier, so there is no single supplier to show.

**Row-count prediction** (Day 20 habit): add up the groups each set produces.
7 categories + 7 supplier values (6 suppliers and `NULL`) + 1 grand total = 15. ✓

💡 A grouping set with one column can be written without the inner
parentheses: `GROUPING SETS (category_id, supplier_id, ())` means the same.
The parentheses become necessary when a set has several columns —
`GROUPING SETS ((category_id, supplier_id), ())` — so this program always
writes them, for consistency.

▶ **Try it.** Remove the `()` from the list and predict the row count before
running it.

### Look at row 14 again

```
           ␀ |           ␀ |        1 |     0
           ␀ |           ␀ |       25 |  1145
```

Two rows where both key columns are `␀`. One of them is the grand total (25
products). What is the other one?

It is the **supplier** group for `supplier_id IS NULL` — product 25, the webcam
with no supplier (see the data dictionary). Its `category_id` is `␀` because it
came from the supplier grouping set; its `supplier_id` is `␀` because the
**data** is `NULL`.

So in this output, `␀` means two completely different things:

| `␀` in the output means | Why |
|---|---|
| "this column was not grouped in this row" | a subtotal / total placeholder |
| "the data in this column is `NULL`" | a real `NULL` group (Day 20, Part 3) |

and you cannot tell them apart by looking. This is not a curiosity — it is the
central trap of today, and Part 3 is the fix.

---

## Part 3 — `GROUPING()`: which NULL is which

```sql
SELECT category_id,
       supplier_id,
       GROUPING(category_id)              AS g_cat,
       GROUPING(supplier_id)              AS g_sup,
       GROUPING(category_id, supplier_id) AS g_both,
       count(*)                           AS products
FROM   products
GROUP  BY GROUPING SETS ((category_id), (supplier_id), ())
ORDER  BY g_both, category_id, supplier_id;
```

```
 category_id | supplier_id | g_cat | g_sup | g_both | products
-------------+-------------+-------+-------+--------+----------
           1 |           ␀ |     0 |     1 |      1 |        4
           3 |           ␀ |     0 |     1 |      1 |        3
           4 |           ␀ |     0 |     1 |      1 |        3
           6 |           ␀ |     0 |     1 |      1 |        3
           7 |           ␀ |     0 |     1 |      1 |        3
           9 |           ␀ |     0 |     1 |      1 |        4
          10 |           ␀ |     0 |     1 |      1 |        5
           ␀ |           1 |     1 |     0 |      2 |        3
           ␀ |           2 |     1 |     0 |      2 |        6
           ␀ |           3 |     1 |     0 |      2 |        3
           ␀ |           4 |     1 |     0 |      2 |        4
           ␀ |           5 |     1 |     0 |      2 |        3
           ␀ |           6 |     1 |     0 |      2 |        5
           ␀ |           ␀ |     1 |     0 |      2 |        1
           ␀ |           ␀ |     1 |     1 |      3 |       25
(15 rows)
```

**What happened.** `GROUPING(col)` returns:

- **0** if `col` **was** grouped in the set that produced this row — any
  `NULL` you see in it is real data;
- **1** if `col` **was not** grouped — the `NULL` is a placeholder.

Look at the two ambiguous rows now. The supplier-less product row has
`g_sup = 0`: supplier *was* grouped, so that `␀` is real data. The grand total
has `g_sup = 1`. The ambiguity is gone.

### Several arguments: a bit mask

`GROUPING(category_id, supplier_id)` packs one bit per argument into an
integer. The **rightmost** argument is the lowest bit:

| `g_cat` | `g_sup` | binary | `GROUPING(category_id, supplier_id)` | Row kind |
|---|---|---|---|---|
| 0 | 0 | `00` | 0 | grouped by both (detail) |
| 0 | 1 | `01` | 1 | grouped by category only |
| 1 | 0 | `10` | 2 | grouped by supplier only |
| 1 | 1 | `11` | 3 | grouped by neither (grand total) |

So `g_both = 3` is "every argument was rolled up" — the grand total — no matter
how many arguments there are... as long as you remember that with *n*
arguments, "all rolled up" is 2ⁿ − 1 (3 for two, 7 for three).

### The rules of `GROUPING()`

1. Its arguments must **exactly match** expressions in the `GROUP BY`.
   ```sql
   SELECT department, GROUPING(job_title)
   FROM   employees
   GROUP  BY ROLLUP (department);
   ```
   ```
   ERROR:  arguments to GROUPING must be grouping expressions of the associated query level
   ```
2. It cannot use a `SELECT` alias — even where `GROUP BY` can. Write the
   expression out in full.
   ```sql
   SELECT EXTRACT(YEAR FROM order_date)::int AS yr, GROUPING(yr)
   FROM   orders
   GROUP  BY ROLLUP (yr);
   ```
   ```
   ERROR:  column "yr" does not exist
   ```
   The fix is `GROUPING(EXTRACT(YEAR FROM order_date)::int)`.
3. It is allowed in `SELECT`, `HAVING` and `ORDER BY` — but **not** in
   `WHERE`, for exactly the Day 21 reason: `WHERE` runs before any grouping
   has happened.
   ```
   ERROR:  grouping operations are not allowed in WHERE
   ```

### Labelling subtotal rows

`GROUPING()` inside a `CASE` (Day 17) turns placeholders into words, while
keeping real `NULL`s honest:

```sql
SELECT CASE WHEN GROUPING(supplier_id) = 1 THEN 'ALL SUPPLIERS'
            WHEN supplier_id IS NULL        THEN '(no supplier)'
            ELSE supplier_id::text
       END      AS supplier,
       count(*) AS products
FROM   products
GROUP  BY ROLLUP (supplier_id)
ORDER  BY GROUPING(supplier_id), supplier_id;
```

```
   supplier    | products
---------------+----------
 1             |        3
 2             |        6
 3             |        3
 4             |        4
 5             |        3
 6             |        5
 (no supplier) |        1
 ALL SUPPLIERS |       25
(8 rows)
```

(`ROLLUP (supplier_id)` is shorthand for `GROUPING SETS ((supplier_id), ())` —
Part 4 explains it properly.)

Three things to notice:

- The **order of the `WHEN`s matters**. `GROUPING()` is checked first. If you
  tested `supplier_id IS NULL` first, the grand total would be labelled
  "(no supplier)".
- The `::text` cast is needed because every branch of a `CASE` must return the
  same type (Day 17).
- `ORDER BY GROUPING(supplier_id), supplier_id` puts the total **last**:
  detail rows have `GROUPING = 0` and sort before the total's `1`.

⚠️ **Trap — `COALESCE` is not a labelling tool here.**
`COALESCE(supplier_id::text, 'ALL')` would print `ALL` for **both** the real
`NULL` supplier and the grand total. It can't tell them apart, because it only
sees the value. `GROUPING()` sees *why* the value is `NULL`. Use `COALESCE` only
when you know the grouped column has no `NULL`s — and then say so in a comment.

---

## Part 4 — `ROLLUP`: subtotals for a hierarchy

Many groupings are **hierarchical**: department → job title; year → quarter →
month; country → city. For those you want the detail, a subtotal at each level
above it, and a grand total. That is `ROLLUP`.

```sql
SELECT department,
       job_title,
       count(*)    AS headcount,
       sum(salary) AS payroll
FROM   employees
GROUP  BY ROLLUP (department, job_title)
ORDER  BY department, job_title;
```

```
 department |        job_title        | headcount |  payroll
------------+-------------------------+-----------+-----------
 Management | Chief Executive Officer |         1 | 185000.00
 Management | ␀                       |         1 | 185000.00
 Sales      | Junior Sales Rep        |         1 |  41000.00
 Sales      | Sales Director          |         1 |  98000.00
 Sales      | Sales Rep               |         2 | 105000.00
 Sales      | Senior Sales Rep        |         1 |  62000.00
 Sales      | ␀                       |         5 | 306000.00
 Support    | Support Agent           |         2 |  86000.00
 Support    | Support Lead            |         1 |  76000.00
 Support    | ␀                       |         3 | 162000.00
 Warehouse  | Warehouse Associate     |         2 |  74500.00
 Warehouse  | Warehouse Manager       |         1 |  71000.00
 Warehouse  | ␀                       |         3 | 145500.00
 ␀          | ␀                       |        12 | 798500.00
(14 rows)
```

That is a payroll report you could hand to finance: every job title, a
subtotal after each department, the company total at the bottom.

**The rule.** `ROLLUP (a, b, c)` means "the full list, and every **prefix** of
it, down to nothing":

```sql
ROLLUP (a, b, c)
-- is exactly the same as
GROUPING SETS ((a, b, c), (a, b), (a), ())
```

So `ROLLUP (department, job_title)` is
`GROUPING SETS ((department, job_title), (department), ())` — detail,
department subtotals, grand total.

⚠️ **Order matters in `ROLLUP`.** It drops columns from the **right**.
`ROLLUP (job_title, department)` would give you job-title subtotals across
departments — a different report. Put the broadest level first.

**Row-count prediction.** 9 distinct (department, job_title) pairs + 4
departments + 1 = 14. ✓

### `ROLLUP` over time

The most common real use: time hierarchies. Recall Day 15's `EXTRACT` and
`date_trunc`:

```sql
SELECT EXTRACT(YEAR FROM order_date)::int AS yr,
       status,
       count(*) AS orders
FROM   orders
GROUP  BY ROLLUP (1, 2)
ORDER  BY 1, 2;
```

```
  yr  |  status   | orders
------+-----------+--------
 2024 | cancelled |      3
 2024 | delivered |     45
 2024 | returned  |      2
 2024 | shipped   |      2
 2024 | ␀         |     52
 2025 | delivered |      2
 2025 | paid      |      2
 2025 | pending   |      3
 2025 | shipped   |      1
 2025 | ␀         |      8
    ␀ | ␀         |     60
(11 rows)
```

Positions (Day 20, Part 5) work inside `ROLLUP` too: `ROLLUP (1, 2)` means
"roll up by the first and second `SELECT` columns".

---

## Part 5 — `CUBE`: every combination

`ROLLUP` suits hierarchies. But year and status aren't a hierarchy — you might
equally want "all delivered orders, across both years". For **every**
combination of subtotals, use `CUBE`:

```sql
SELECT EXTRACT(YEAR FROM order_date)::int AS yr,
       status,
       count(*) AS orders
FROM   orders
GROUP  BY CUBE (1, 2)
ORDER  BY GROUPING(EXTRACT(YEAR FROM order_date)::int, status), 1, 2;
```

```
  yr  |  status   | orders
------+-----------+--------
 2024 | cancelled |      3
 2024 | delivered |     45
 2024 | returned  |      2
 2024 | shipped   |      2
 2025 | delivered |      2
 2025 | paid      |      2
 2025 | pending   |      3
 2025 | shipped   |      1
 2024 | ␀         |     52
 2025 | ␀         |      8
    ␀ | cancelled |      3
    ␀ | delivered |     47
    ␀ | paid      |      2
    ␀ | pending   |      3
    ␀ | returned  |      2
    ␀ | shipped   |      3
    ␀ | ␀         |     60
(17 rows)
```

Compared to `ROLLUP`, six new rows appear: per-status totals across all years
(`␀ | delivered | 47`, …).

**The rule.** `CUBE (a, b, c)` means "every **subset**" of the list:

```sql
CUBE (a, b)
-- is exactly the same as
GROUPING SETS ((a, b), (a), (b), ())

CUBE (a, b, c)
-- is exactly the same as
GROUPING SETS ((a, b, c), (a, b), (a, c), (a), (b, c), (b), (c), ())
```

*n* columns produce **2ⁿ** grouping sets. `ROLLUP` of *n* columns produces only
*n* + 1.

| Columns | `ROLLUP` sets | `CUBE` sets |
|---|---|---|
| 2 | 3 | 4 |
| 3 | 4 | 8 |
| 4 | 5 | 16 |
| 5 | 6 | 32 |

⚠️ **Trap — `CUBE` explodes.** `CUBE` on five columns computes 32 different
groupings, and if each column has 50 distinct values the output can be enormous.
Use `CUBE` for 2–3 genuinely independent dimensions; use `ROLLUP` for
hierarchies; use explicit `GROUPING SETS` when you know exactly which
subtotals you want. **Explicit is usually best.**

💡 Notice the `ORDER BY GROUPING(...)` above. Ordering by the bit mask groups
the output by *level*: all details (0), then year subtotals (1), then status
subtotals (2), then the grand total (3). Ordering by the key columns instead
interleaves subtotals with details, as in Part 4. Both are legitimate — pick the
one that suits the reader.

---

## Part 6 — Aggregates at subtotal level are recomputed, not re-summed

This is the most important conceptual point of the day. Look at averages:

```sql
SELECT department,
       job_title,
       round(avg(salary), 2) AS avg_salary,
       count(*)
FROM   employees
GROUP  BY ROLLUP (department, job_title)
ORDER  BY department, job_title;
```

```
 department |        job_title        | avg_salary | count
------------+-------------------------+------------+-------
 Management | Chief Executive Officer |  185000.00 |     1
 Management | ␀                       |  185000.00 |     1
 Sales      | Junior Sales Rep        |   41000.00 |     1
 Sales      | Sales Director          |   98000.00 |     1
 Sales      | Sales Rep               |   52500.00 |     2
 Sales      | Senior Sales Rep        |   62000.00 |     1
 Sales      | ␀                       |   61200.00 |     5
 Support    | Support Agent           |   43000.00 |     2
 Support    | Support Lead            |   76000.00 |     1
 Support    | ␀                       |   54000.00 |     3
 Warehouse  | Warehouse Associate     |   37250.00 |     2
 Warehouse  | Warehouse Manager       |   71000.00 |     1
 Warehouse  | ␀                       |   48500.00 |     3
 ␀          | ␀                       |   66541.67 |    12
(14 rows)
```

The Sales subtotal is **61,200** — the average of the five Sales salaries. It is
*not* the average of the four job-title averages above it, which would be
(41000 + 98000 + 52500 + 62000) / 4 = **63,375**. The subtotal row is computed
from the **underlying rows** of that group, exactly as if you had written a
separate `GROUP BY department` query.

That's the right answer — and it's why a subtotal from `ROLLUP` is better than
one calculated in a spreadsheet by averaging the averages.

The same is true of `count(DISTINCT …)`:

```sql
SELECT EXTRACT(YEAR FROM order_date)::int      AS yr,
       date_trunc('quarter', order_date)::date AS qtr,
       count(*)                                AS orders,
       count(DISTINCT customer_id)             AS customers
FROM   orders
GROUP  BY ROLLUP (1, 2)
ORDER  BY 1, 2;
```

```
  yr  |    qtr     | orders | customers
------+------------+--------+-----------
 2024 | 2024-01-01 |     13 |        11
 2024 | 2024-04-01 |     13 |        13
 2024 | 2024-07-01 |     13 |        13
 2024 | 2024-10-01 |     13 |        11
 2024 | ␀          |     52 |        18
 2025 | 2025-01-01 |      2 |         2
 2025 | 2025-04-01 |      5 |         5
 2025 | 2025-07-01 |      1 |         1
 2025 | ␀          |      8 |         8
    ␀ | ␀          |     60 |        20
(10 rows)
```

The `orders` column adds up: 13 × 4 = 52. The `customers` column does **not**:
11 + 13 + 13 + 11 = 48, but the 2024 row says 18 — because a customer who
ordered in three quarters is one distinct customer for the year, not three.
And the grand total says 20, not 18 + 8 = 26, because some customers ordered in
both years.

> **Rule: `sum` and `count` are additive — subtotals equal the sum of the
> details. `avg`, `count(DISTINCT …)`, medians and percentiles are not.**
> `ROLLUP` gets all of them right, because it recomputes each level from the
> rows. A spreadsheet adding up the detail rows gets the non-additive ones
> wrong.

---

## Part 7 — Filtering, `HAVING`, and `FILTER` with grouping sets

Everything from the rest of Phase 3 composes with grouping sets.

**`WHERE`** filters rows **before** any grouping set is computed — so it
affects every level, including the grand total.

**`HAVING`** filters the output rows **after** all levels are computed — and
can use `GROUPING()` to decide which kinds of row to keep. Show only the
subtotals and grand total, hiding the details:

```sql
SELECT department, job_title, count(*)
FROM   employees
GROUP  BY ROLLUP (department, job_title)
HAVING GROUPING(department, job_title) > 0
ORDER  BY 1;
```

```
 department | job_title | count
------------+-----------+-------
 Management | ␀         |     1
 Sales      | ␀         |     5
 Support    | ␀         |     3
 Warehouse  | ␀         |     3
 ␀          | ␀         |    12
(5 rows)
```

⚠️ **Trap — `HAVING` applies to every level.** Suppose you want departments with
more than one person, plus the grand total:

```sql
SELECT department, job_title, count(*)
FROM   employees
GROUP  BY ROLLUP (department, job_title)
HAVING count(*) > 1
ORDER  BY 1, 2;
```

```
 department |      job_title      | count
------------+---------------------+-------
 Sales      | Sales Rep           |     2
 Sales      | ␀                   |     5
 Support    | Support Agent       |     2
 Support    | ␀                   |     3
 Warehouse  | Warehouse Associate |     2
 Warehouse  | ␀                   |     3
 ␀          | ␀                   |    12
(7 rows)
```

`HAVING` removed job titles with one person — but it also removed the
Management subtotal (1 person) — while the grand total survived only because 12
happens to be more than 1. `HAVING` does **not** make the totals "add up" to
what's left; the grand total still counts all 12 employees. When you filter a
subtotal report, say in the report title what was filtered.

**`FILTER`** (Day 22) works at every level:

```sql
SELECT loyalty_tier,
       count(*) FILTER (WHERE is_active) AS active,
       count(*)                          AS total
FROM   customers
GROUP  BY ROLLUP (loyalty_tier)
ORDER  BY GROUPING(loyalty_tier), loyalty_tier NULLS LAST;
```

```
 loyalty_tier | active | total
--------------+--------+-------
 bronze       |      7 |     7
 gold         |      5 |     5
 platinum     |      2 |     2
 silver       |      5 |     6
 ␀            |      3 |     4
 ␀            |     22 |    24
(6 rows)
```

And here the ambiguity is back: the fifth row is customers **with no tier**; the
sixth is the grand total. Without `GROUPING()` in the output, the reader has
only row position to go on.

---

## Part 8 — Advanced forms: composite elements, cross products, `GROUP BY DISTINCT`

You'll see these less often. Know that they exist and be able to read them.

### Composite elements

Inside `ROLLUP` or `CUBE`, a parenthesised list is treated as **one unit** that
is rolled up together:

```sql
ROLLUP (a, (b, c))
-- is exactly the same as
GROUPING SETS ((a, b, c), (a), ())
```

Useful when two columns always belong together — a job title and its
commission rate, say — and a subtotal for one without the other would be
meaningless:

```sql
SELECT department, job_title, commission_pct, count(*)
FROM   employees
GROUP  BY ROLLUP (department, (job_title, commission_pct))
ORDER  BY 1, 2;
```

→ 14 rows: the same shape as Part 4, with `commission_pct` carried alongside
`job_title` on detail rows and rolled away with it on subtotal rows.

### Several grouping items: the cross product

If you list several items in one `GROUP BY`, PostgreSQL takes every
combination of their grouping sets:

```sql
GROUP BY department, ROLLUP (job_title)
-- department × { (job_title), () }
-- = GROUPING SETS ((department, job_title), (department))
```

That's a `ROLLUP` **without the grand total** — a handy trick:

```sql
SELECT department, job_title, count(*)
FROM   employees
GROUP  BY department, ROLLUP (job_title)
ORDER  BY 1, 2;
```

→ 13 rows: Part 4's result minus the last line.

### `GROUP BY DISTINCT` 🐘

Cross products can produce the **same grouping set twice**. Then the same
subtotal appears twice in the output:

```sql
SELECT loyalty_tier, is_active, count(*)
FROM   customers
GROUP  BY ROLLUP (loyalty_tier), ROLLUP (loyalty_tier, is_active);
```

→ **30 rows**, many of them duplicates. The two rollups multiply out to
{(tier), ()} × {(tier, active), (tier), ()} = (tier, active), (tier),
(tier), (tier, active), (tier), () — `(tier)` three times,
`(tier, active)` twice.

`GROUP BY DISTINCT` (PostgreSQL 14+) removes duplicate **sets** before
computing anything:

```sql
SELECT loyalty_tier, is_active, count(*)
FROM   customers
GROUP  BY DISTINCT ROLLUP (loyalty_tier), ROLLUP (loyalty_tier, is_active);
```

→ **13 rows**: the three distinct sets (tier, active), (tier) and () give
7 + 5 + 1 groups — the same as a plain `ROLLUP (loyalty_tier, is_active)`.

⚠️ `GROUP BY DISTINCT` is **not** `SELECT DISTINCT`. It de-duplicates grouping
sets, not output rows.

---

## Part 9 — Where this fits, and what other databases do

- **Standard SQL.** `GROUPING SETS`, `ROLLUP`, `CUBE` and `GROUPING()` are all
  in the SQL standard (since SQL:1999) and PostgreSQL has supported them since
  version 9.5.
- 🐘 **`GROUP BY DISTINCT`** is also in the standard, but PostgreSQL only
  added it in version 14, and few other databases have it.
- **SQL Server and Oracle** support all four with the same syntax.
- **MySQL** supports only rollup — historically as `GROUP BY a, b WITH ROLLUP`
  — and the `GROUPING()` function. There is no `CUBE` and no `GROUPING SETS`.
- **Performance.** PostgreSQL computes all the grouping sets in **one scan of
  the table**. That is the practical reason to prefer one grouping-sets query
  over several separate queries. You'll see how on Day 75, when you learn to
  read query plans.

💡 On Day 33 you'll learn `UNION ALL`, which stacks the results of separate
queries. The official documentation describes a grouping-sets query as
*equivalent to* a `UNION ALL` of one `GROUP BY` query per set — and once you
know `UNION ALL`, rewriting one as the other is a good exercise. Grouping sets
are shorter, and they read the table once.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Reading `␀` in a subtotal report as "no value" | A real `NULL` group and a subtotal look identical | Use `GROUPING()` |
| 2 | `COALESCE(col, 'Total')` as the subtotal label | Mislabels the real `NULL` group as the total | `CASE WHEN GROUPING(col) = 1 …` first |
| 3 | Testing `col IS NULL` before `GROUPING(col) = 1` in a `CASE` | Grand total gets the "missing" label | Check `GROUPING()` first |
| 4 | `ROLLUP (b, a)` when you meant `ROLLUP (a, b)` | Subtotals at the wrong level | Broadest level first |
| 5 | `CUBE` on many columns | 2ⁿ grouping sets; huge output | `ROLLUP` or explicit `GROUPING SETS` |
| 6 | `GROUPING(alias)` | `column "alias" does not exist` | Write the full expression |
| 7 | `GROUPING(x)` where `x` isn't in `GROUP BY` | `arguments to GROUPING must be grouping expressions…` | Match `GROUP BY` exactly |
| 8 | `GROUPING()` in `WHERE` | `grouping operations are not allowed in WHERE` | Use `HAVING` |
| 9 | Summing detail rows of `avg`/`count(DISTINCT)` in a spreadsheet | Wrong subtotal | Let `ROLLUP` recompute it |
| 10 | Expecting `HAVING` to change the grand total | Totals still include filtered-out rows | Filter rows with `WHERE` |
| 11 | An expression in `SELECT` that differs slightly from `GROUP BY` (e.g. missing `::date`) | `must appear in the GROUP BY clause` | Copy the grouped expression exactly |
| 12 | Duplicate grouping sets from cross products | Duplicate subtotal rows | `GROUP BY DISTINCT` |
| 13 | Unordered subtotal output | Totals scattered through the rows | `ORDER BY GROUPING(...), …` |

---

## Interview angles

- **Junior** — "Give me sales per region with a grand total at the bottom." →
  `GROUP BY ROLLUP (region)`, labelled with `CASE WHEN GROUPING(region) = 1`.
- **Junior** — "What's the difference between `ROLLUP` and `CUBE`?" → `ROLLUP`
  gives the prefixes of the list (hierarchical subtotals, *n* + 1 sets);
  `CUBE` gives every subset (all combinations, 2ⁿ sets).
- **Mid** — "In a subtotal report, how do you tell a real `NULL` from a
  subtotal row?" → `GROUPING(col)`: 1 means rolled up, 0 means the value is
  real. Mention that `COALESCE` gets this wrong.
- **Mid** — "The regional average in our report doesn't match the average of
  the city averages. Bug?" → No: `ROLLUP` recomputes `avg` from the underlying
  rows; averaging averages weights every city equally regardless of size. The
  report is right and the spreadsheet is wrong.
- **Mid** — "Write `ROLLUP (a, b, c)` as `GROUPING SETS`." →
  `((a,b,c), (a,b), (a), ())`.
- **Senior** — "Why use grouping sets instead of three separate queries glued
  together?" → One scan instead of three, one consistent snapshot of the data
  (three separate queries could each see different data if rows are being
  written), one result shape for the client. Portability caveat: MySQL has only
  `ROLLUP`.
- **Senior** — "A `CUBE` over six dimensions is slow and returns a million
  rows." → 64 grouping sets. Ask which subtotals the business actually reads,
  and replace `CUBE` with an explicit `GROUPING SETS` list; if it's for a
  dashboard, pre-aggregate into a summary table (Days 90 and 112).

---

## Practice

> **Available:** everything from Days 1–23, plus `GROUPING SETS`, `ROLLUP`,
> `CUBE`, `GROUPING()`, composite elements, cross products and
> `GROUP BY DISTINCT`.
>
> **Not available:** joins, subqueries, CTEs, window functions, `UNION`. Every
> query touches exactly one table.

### Section A — Drill (new concept only)

1. Product count per category, plus a grand total row, using `GROUPING SETS`.
2. Product count per supplier with a grand total, using `ROLLUP`. How many rows
   have `␀` in `supplier_id`? Why?
3. Headcount and total salary per department, with a grand total last.
4. Order count per status, with a grand total last.
5. Payment count and total amount per method, with a grand total last.
6. Review count per rating, with a grand total last.
7. Customer count per country with a grand total — the total first, then
   countries by count descending.
8. Headcount per department and job title, with department subtotals and a
   grand total. Predict the row count first.
9. Customer count per loyalty tier and `is_active`, using `ROLLUP`. Predict the
   row count first.
10. The same as 9, using `CUBE`. How many extra rows, and what are they?
11. Payment count per method and status, using `CUBE`, ordered by level.
12. Product count per category **and separately** per supplier — no grand total.
13. Product count by category and `is_discontinued`, written as an explicit
    `GROUPING SETS` list that gives the same result as `CUBE`.
14. Rewrite 13 using `CUBE`. Confirm the row counts match.
15. Headcount per department with a `ROLLUP`, showing `GROUPING(department)` as
    a column.
16. Headcount by `ROLLUP (department, job_title)` with `GROUPING` for each
    column separately and for both together.
17. The same as 16 using `CUBE`, showing only the combined bit mask. Which bit
    mask value appears here that never appears in 16?
18. Headcount per department with the grand-total row labelled `TOTAL`.
19. Product count per supplier with the grand total labelled `ALL` and the
    missing supplier labelled `(none)`.
20. Order count per salesperson (`employee_id`), labelling self-service orders
    and the grand total differently.
21. Order count per year, with a grand total.
22. Order count by year and month, with year subtotals and a grand total.
23. Run `GROUP BY ROLLUP (loyalty_tier), ROLLUP (loyalty_tier, is_active)` on
    `customers`. How many rows? Why so many?
24. Fix 23 with `GROUP BY DISTINCT`. How many rows now?
25. Headcount by department and job title with department subtotals but **no**
    grand total, using a cross product.

### Section B — Combination (with Days 01–23)

26. Per department: headcount, mean salary (2 dp) and median salary, with an
    `ALL` row.
27. For products that are **not** discontinued: count and inventory value
    (`price * stock_quantity`) per category, with a grand total.
28. Per order status: order count, total shipping and average shipping
    (2 dp), with an `ALL` row, statuses ordered by order count descending.
29. Per quarter (`date_trunc`): total orders, delivered orders and "lost"
    orders (cancelled or returned), using `FILTER`, with a grand total.
30. Per payment method: captured count, refunded count and **net** amount
    (captured minus refunded), with an `ALL METHODS` row. Guard against a method
    with no refunds.
31. Captured payment amount by year of `paid_at` and method, with year
    subtotals and a grand total.
32. Customers per country with an active count — only countries with more than
    one customer, **but always keep the grand total**.
33. Show only the subtotal and total rows of `ROLLUP (department, job_title)`.
34. Per category: a comma-separated list of the out-of-stock product names and
    how many there are, with an `ALL` row listing every out-of-stock product.
35. Per rating: review count, total helpful votes and average helpful votes
    (1 dp), with a total row. Ratings descending.
36. Customers by `CUBE (loyalty_tier, is_active)`, with a `level` column that
    names each row as `tier + status`, `tier subtotal`, `status subtotal` or
    `grand total`, and `(none)` shown for a missing tier.
37. Signups per signup year and how many are gold or platinum, with a grand
    total.
38. Per department: headcount, payroll, and payroll as a percentage of the
    company total (1 dp), with a total row. (Hint: you know the company total
    from problem 3.)
39. Products by price band (under 100 `budget`, under 500 `mid`, else
    `premium`) and category, with band subtotals and a grand total.
40. For shipping countries Germany, UK and USA only: orders and total shipping
    by year and country, with every combination of subtotals.
41. For products 1, 2 and 4: order lines, units and revenue (2 dp) per product,
    with a total. Revenue uses the line-total formula.
42. For orders 1–5: line count and goods value per order, with a total.
43. Product count, cheapest and dearest price — per supplier and, separately,
    per `is_discontinued`.
44. Per department: commissioned headcount, total headcount, and whether
    everyone earns over 40000, with a company row.
45. Order count per month of 2025, shown as `YYYY-MM`, with a total.

### Section C — Recall (Days 09, 17, 21, 23)

46. (Day 23) Mean salary (2 dp) and the `percentile_disc` median per
    department.
47. (Day 21) Order statuses with fewer than five orders.
48. (Days 9, 22) In one row: how many customers have no phone, no city, no
    birth date and no loyalty tier.
49. (Day 17) Category-1 products with a band: 1000+ `premium`, 200+ `mid`, else
    `budget`, most expensive first.
50. (Days 21, 23) Customers with five or more orders, with their order ids as a
    comma-separated list in numeric order.
51. (Days 8, 9) Customers missing a city or a phone number.
52. (Day 23) The most common shipping country.
53. (Days 5, 20) The three shipping countries with the most orders.
54. (Days 19, 20) Per loyalty tier: customers, and customers with a phone.
    Explain why the two columns differ.
55. (Day 22) Orders with more than one payment row: captured and refunded amount
    side by side.

### Section D — Challenge

56. Without running it, predict how many grouping sets
    `CUBE (department, job_title, commission_pct IS NOT NULL)` produces, and
    how many rows. Then run it and explain the row count.
57. Build a single report of orders by year → quarter → month with labelled
    rows: `2024-01` for months, `2024-Q1 total` for quarters, `2024 total` for
    years and `GRAND TOTAL` last, each subtotal directly after its details.
58. The Sales subtotal in Part 6 is 61200. Compute the average of the four
    Sales job-title averages and explain in two sentences which number a
    report should show, and why.
59. Write a `ROLLUP` in which `job_title` and `commission_pct` are rolled up
    together as one unit. List the grouping sets it expands to.
60. Per salesperson with a total row: orders, distinct customers and distinct
    shipping countries. Explain why the total row's distinct counts are not the
    sum of the rows above.

---

## Solutions

### Section A

**1.**
```sql
SELECT category_id, count(*)
FROM   products
GROUP  BY GROUPING SETS ((category_id), ());
```
→ 8 rows: 7 categories + the grand total (25). With no `ORDER BY` the total
may appear anywhere — here it often comes first. Never rely on it.

**2.**
```sql
SELECT supplier_id, count(*)
FROM   products
GROUP  BY ROLLUP (supplier_id);
```
→ 8 rows. **Two** rows have `␀` in `supplier_id`: the real `NULL` group
(product 25, count 1) and the grand total (count 25). This is Part 2's trap.

**3.**
```sql
SELECT department, count(*), sum(salary)
FROM   employees
GROUP  BY ROLLUP (department)
ORDER  BY GROUPING(department), department;
```
→ 5 rows ending `␀ | 12 | 798500.00`.

**4.**
```sql
SELECT status, count(*)
FROM   orders
GROUP  BY ROLLUP (status)
ORDER  BY GROUPING(status), status;
```
→ 7 rows: cancelled 3, delivered 47, paid 2, pending 3, returned 2, shipped 3,
total 60.

**5.**
```sql
SELECT method, count(*), sum(amount)
FROM   payments
GROUP  BY ROLLUP (method)
ORDER  BY GROUPING(method), method;
```
→ 6 rows; the total is `56 | 35037.12`. Note that this total **adds refunds
to captures** — the two refunded card payments are counted as money received.
Problem 30 fixes that.

**6.**
```sql
SELECT rating, count(*)
FROM   reviews
GROUP  BY ROLLUP (rating)
ORDER  BY GROUPING(rating), rating;
```
→ 5 rows: 2→3, 3→5, 4→13, 5→15, total 36.

**7.**
```sql
SELECT country, count(*)
FROM   customers
GROUP  BY GROUPING SETS ((country), ())
ORDER  BY GROUPING(country) DESC, count(*) DESC, country;
```
→ 20 rows: the total (24) first because `GROUPING DESC` puts 1 before 0, then
Germany 4, France 2, India 2, then the 16 single-customer countries
alphabetically.

**8.**
```sql
SELECT department, job_title, count(*)
FROM   employees
GROUP  BY ROLLUP (department, job_title)
ORDER  BY department, job_title;
```
→ 14 rows = 9 (department, job title) pairs + 4 departments + 1 total.

**9.**
```sql
SELECT loyalty_tier, is_active, count(*)
FROM   customers
GROUP  BY ROLLUP (loyalty_tier, is_active)
ORDER  BY 1, 2;
```
→ 13 rows = 7 (tier, active) pairs + 5 tiers (including `NULL`) + 1 total.
Notice the row `␀ | ␀ | 4` — customers with no tier, subtotalled — sitting right
above the grand total `␀ | ␀ | 24`.

**10.**
```sql
SELECT loyalty_tier, is_active, count(*)
FROM   customers
GROUP  BY CUBE (loyalty_tier, is_active)
ORDER  BY GROUPING(loyalty_tier, is_active), 1, 2;
```
→ 15 rows, two more than 9: the `is_active` subtotals across all tiers —
`␀ | f | 2` and `␀ | t | 22`.

**11.**
```sql
SELECT method, status, count(*)
FROM   payments
GROUP  BY CUBE (method, status)
ORDER  BY GROUPING(method, status), 1, 2;
```
→ 14 rows: 6 details, 5 method subtotals, 2 status subtotals (captured 54,
refunded 2), 1 total (56).

**12.**
```sql
SELECT category_id, supplier_id, count(*)
FROM   products
GROUP  BY GROUPING SETS ((category_id), (supplier_id))
ORDER  BY 1, 2;
```
→ 14 rows: 7 + 7, no grand total because `()` isn't listed.

**13.**
```sql
SELECT category_id, is_discontinued, count(*)
FROM   products
GROUP  BY GROUPING SETS ((category_id, is_discontinued),
                         (category_id),
                         (is_discontinued),
                         ())
ORDER  BY 1, 2;
```
→ 19 rows.

**14.**
```sql
SELECT category_id, is_discontinued, count(*)
FROM   products
GROUP  BY CUBE (category_id, is_discontinued)
ORDER  BY 1, 2;
```
→ 19 rows, identical. `CUBE (a, b)` **is** those four sets.

**15.**
```sql
SELECT department, GROUPING(department) AS g, count(*)
FROM   employees
GROUP  BY ROLLUP (department);
```
→ 5 rows; `g = 1` only on the total.

**16.**
```sql
SELECT department, job_title,
       GROUPING(department)            AS gd,
       GROUPING(job_title)             AS gj,
       GROUPING(department, job_title) AS gb,
       count(*)
FROM   employees
GROUP  BY ROLLUP (department, job_title)
ORDER  BY gb, 1, 2;
```
→ 14 rows. `gb` takes values 0 (9 detail rows), 1 (4 department subtotals) and
3 (the total). It never takes 2 — "grouped by job title but not department" —
because `ROLLUP` never drops the left column while keeping the right one.

**17.**
```sql
SELECT department, job_title,
       GROUPING(department, job_title) AS gb,
       count(*)
FROM   employees
GROUP  BY CUBE (department, job_title)
ORDER  BY gb, 1, 2;
```
→ 23 rows. The new value is **2**: nine job-title totals across departments.
(Every job title here belongs to exactly one department, so those rows repeat
the detail counts — a sign that `CUBE` over a hierarchy wastes effort.)

**18.**
```sql
SELECT CASE WHEN GROUPING(department) = 1 THEN 'TOTAL'
            ELSE department
       END      AS department,
       count(*)
FROM   employees
GROUP  BY ROLLUP (department)
ORDER  BY GROUPING(department), department;
```
→ 5 rows ending `TOTAL | 12`. `department` is `NOT NULL` in the schema, so
here a `COALESCE` would also be correct — but `GROUPING` is correct whether or
not the column can be `NULL`, so make it the habit.

**19.**
```sql
SELECT CASE WHEN GROUPING(supplier_id) = 1 THEN 'ALL'
            WHEN supplier_id IS NULL        THEN '(none)'
            ELSE supplier_id::text
       END      AS supplier,
       count(*)
FROM   products
GROUP  BY ROLLUP (supplier_id)
ORDER  BY GROUPING(supplier_id), supplier_id;
```
→ 8 rows: suppliers 1–6, `(none) | 1`, `ALL | 25`.

**20.**
```sql
SELECT CASE WHEN GROUPING(employee_id) = 1 THEN 'ALL STAFF'
            WHEN employee_id IS NULL        THEN 'self-service'
            ELSE employee_id::text
       END      AS seller,
       count(*)
FROM   orders
GROUP  BY ROLLUP (employee_id)
ORDER  BY GROUPING(employee_id), employee_id NULLS LAST;
```
```
    seller    | count
--------------+-------
 5            |    16
 6            |    17
 7            |    11
 12           |    10
 self-service |     6
 ALL STAFF    |    60
(6 rows)
```

**21.**
```sql
SELECT EXTRACT(YEAR FROM order_date)::int AS yr, count(*)
FROM   orders
GROUP  BY ROLLUP (1)
ORDER  BY 1;
```
→ 2024 52, 2025 8, `␀` 60. (Default ascending order puts `NULL` last — Day 5.)

**22.**
```sql
SELECT EXTRACT(YEAR FROM order_date)::int     AS yr,
       date_trunc('month', order_date)::date  AS mon,
       count(*)
FROM   orders
GROUP  BY ROLLUP (1, 2)
ORDER  BY 1, 2;
```
→ 21 rows: 12 months of 2024, a 2024 subtotal (52), 6 months of 2025 (no March
2025 orders — Day 20, Part 4: absent groups don't appear), a 2025 subtotal (8)
and the total (60).

**23.**
```sql
SELECT loyalty_tier, is_active, count(*)
FROM   customers
GROUP  BY ROLLUP (loyalty_tier), ROLLUP (loyalty_tier, is_active);
```
→ **30 rows.** The cross product of {(tier), ()} and {(tier, active), (tier), ()}
is six sets: (tier, active), (tier), (tier), (tier, active), (tier), (). So the
7 (tier, active) groups appear twice, the 5 tier groups three times, and the
total once: 14 + 15 + 1 = 30.

**24.**
```sql
SELECT loyalty_tier, is_active, count(*)
FROM   customers
GROUP  BY DISTINCT ROLLUP (loyalty_tier), ROLLUP (loyalty_tier, is_active);
```
→ **13 rows**: 7 + 5 + 1, the same as a plain `ROLLUP (loyalty_tier, is_active)`.

**25.**
```sql
SELECT department, job_title, count(*)
FROM   employees
GROUP  BY department, ROLLUP (job_title)
ORDER  BY 1, 2;
```
→ 13 rows: details and department subtotals, no grand total.

### Section B

**26.**
```sql
SELECT CASE WHEN GROUPING(department) = 1 THEN 'ALL' ELSE department END AS department,
       count(*)                                             AS headcount,
       round(avg(salary), 2)                                AS avg_salary,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY salary)  AS median_salary
FROM   employees
GROUP  BY ROLLUP (department)
ORDER  BY GROUPING(department), department;
```
```
 department | headcount | avg_salary | median_salary
------------+-----------+------------+---------------
 Management |         1 |  185000.00 |        185000
 Sales      |         5 |   61200.00 |         54000
 Support    |         3 |   54000.00 |         44000
 Warehouse  |         3 |   48500.00 |         38000
 ALL        |        12 |   66541.67 |         52500
(5 rows)
```
The `ALL` median (52500) is computed from all 12 salaries — you could never get
it from the four department medians. Part 6's rule.

**27.**
```sql
SELECT category_id,
       count(*)                     AS products,
       sum(price * stock_quantity)  AS inventory_value
FROM   products
WHERE  NOT is_discontinued
GROUP  BY ROLLUP (category_id)
ORDER  BY GROUPING(category_id), category_id;
```
→ 8 rows; the total is `23 | 195965.57`. The `WHERE` removed the two
discontinued products **before** grouping, so the total reflects that too.

**28.**
```sql
SELECT CASE WHEN GROUPING(status) = 1 THEN 'ALL' ELSE status END AS status,
       count(*)                      AS orders,
       sum(shipping_cost)            AS shipping,
       round(avg(shipping_cost), 2)  AS avg_shipping
FROM   orders
GROUP  BY ROLLUP (status)
ORDER  BY GROUPING(status), orders DESC;
```
→ 7 rows; the `ALL` row is `60 | 354.36 | 5.91`. Among equal order counts
(pending, shipped and cancelled all have 3) the order is not guaranteed — add
`status` as a tie-breaker if it matters (Day 5).

**29.**
```sql
SELECT date_trunc('quarter', order_date)::date AS qtr,
       count(*)                                                    AS orders,
       count(*) FILTER (WHERE status = 'delivered')                AS delivered,
       count(*) FILTER (WHERE status IN ('cancelled', 'returned')) AS lost
FROM   orders
GROUP  BY ROLLUP (1)
ORDER  BY GROUPING(date_trunc('quarter', order_date)::date), 1;
```
→ 8 rows (7 quarters + total `60 | 47 | 5`). Note that `GROUPING()` needs the
full expression — `GROUPING(1)` is not allowed.

**30.**
```sql
SELECT CASE WHEN GROUPING(method) = 1 THEN 'ALL METHODS' ELSE method END AS method,
       count(*) FILTER (WHERE status = 'captured') AS captured,
       count(*) FILTER (WHERE status = 'refunded') AS refunded,
       sum(amount) FILTER (WHERE status = 'captured')
         - COALESCE(sum(amount) FILTER (WHERE status = 'refunded'), 0) AS net
FROM   payments
GROUP  BY ROLLUP (method)
ORDER  BY GROUPING(method), net DESC;
```
```
      method      | captured | refunded |   net
------------------+----------+----------+----------
 card             |       35 |        2 | 25172.38
 bank_transfer    |        5 |        0 |  4313.52
 paypal           |        9 |        0 |  2967.40
 cash_on_delivery |        2 |        0 |   893.44
 gift_card        |        3 |        0 |   268.90
 ALL METHODS      |       54 |        2 | 33615.64
(6 rows)
```
Without the `COALESCE`, every method except card would show a `NULL` net —
Day 19's empty-sum trap, per group.

**31.**
```sql
SELECT EXTRACT(YEAR FROM paid_at)::int AS yr,
       method,
       sum(amount) FILTER (WHERE status = 'captured') AS captured
FROM   payments
GROUP  BY ROLLUP (1, 2)
ORDER  BY 1, 2;
```
→ 11 rows; 2024 subtotal 30826.95, 2025 subtotal 3499.43, total 34326.38.
(`paid_at` is `timestamptz`; `EXTRACT(YEAR …)` uses your session time zone —
Day 16. Every payment here is far enough from midnight on 31 December that it
makes no difference.)

**32.**
```sql
SELECT country,
       count(*)                          AS customers,
       count(*) FILTER (WHERE is_active) AS active
FROM   customers
GROUP  BY ROLLUP (country)
HAVING count(*) > 1 OR GROUPING(country) = 1
ORDER  BY GROUPING(country), customers DESC, country;
```
→ 4 rows: Germany 4, France 2, India 2, total `24 | 22`. The `OR GROUPING(…)`
guarantees the total survives whatever the threshold — try raising it to 10.

**33.**
```sql
SELECT department, job_title, count(*)
FROM   employees
GROUP  BY ROLLUP (department, job_title)
HAVING GROUPING(department, job_title) > 0
ORDER  BY 1;
```
→ 5 rows: the four department subtotals and the total.

**34.**
```sql
SELECT CASE WHEN GROUPING(category_id) = 1 THEN 'ALL' ELSE category_id::text END AS category,
       string_agg(product_name, ', ' ORDER BY product_name)
         FILTER (WHERE stock_quantity = 0)                 AS out_of_stock,
       count(*) FILTER (WHERE stock_quantity = 0)          AS n_out
FROM   products
GROUP  BY ROLLUP (category_id)
ORDER  BY GROUPING(category_id), category_id;
```
→ 8 rows; the `ALL` row lists
`Bookshelf, Budget Laptop 15, Old Phone 2020, Webcam HD | 4`. Categories with
nothing out of stock show `␀` in the list (a filtered `string_agg` over zero
rows is `NULL` — Day 23) and `0` in the count.

**35.**
```sql
SELECT rating,
       count(*)                    AS reviews,
       sum(helpful_votes)          AS votes,
       round(avg(helpful_votes), 1) AS avg_votes
FROM   reviews
GROUP  BY ROLLUP (rating)
ORDER  BY GROUPING(rating), rating DESC;
```
```
 rating | reviews | votes | avg_votes
--------+---------+-------+-----------
      5 |      15 |   593 |      39.5
      4 |      13 |   175 |      13.5
      3 |       5 |    70 |      14.0
      2 |       3 |   116 |      38.7
      ␀ |      36 |   954 |      26.5
(5 rows)
```
Interesting reading: two-star reviews collect almost as many helpful votes each
as five-star ones. Angry, specific reviews get read.

**36.**
```sql
SELECT CASE GROUPING(loyalty_tier, is_active)
         WHEN 0 THEN 'tier + status'
         WHEN 1 THEN 'tier subtotal'
         WHEN 2 THEN 'status subtotal'
         ELSE        'grand total'
       END                          AS level,
       COALESCE(loyalty_tier, '(none)') AS tier,
       is_active,
       count(*)
FROM   customers
GROUP  BY CUBE (loyalty_tier, is_active)
ORDER  BY GROUPING(loyalty_tier, is_active), loyalty_tier, is_active;
```
→ 15 rows. The `level` column is what makes the `COALESCE` safe here: the
reader can see from `level` that the `(none)` on the `status subtotal` and
`grand total` rows means "all tiers", not "no tier". Without `level`, it would
be Trap 2. A simple `CASE` on the bit mask (Day 17) is the cleanest way to name
levels.

**37.**
```sql
SELECT EXTRACT(YEAR FROM signup_date)::int AS signup_yr,
       count(*)                                                      AS signups,
       count(*) FILTER (WHERE loyalty_tier IN ('gold', 'platinum'))  AS premium
FROM   customers
GROUP  BY ROLLUP (1)
ORDER  BY 1;
```
→ 5 rows: 2022 `3 | 2`, 2023 `9 | 4`, 2024 `8 | 1`, 2025 `4 | 0`, total `24 | 7`.

**38.**
```sql
SELECT department,
       count(*)                                  AS headcount,
       sum(salary)                               AS payroll,
       round(100.0 * sum(salary) / 798500, 1)    AS pct_of_payroll
FROM   employees
GROUP  BY ROLLUP (department)
ORDER  BY GROUPING(department), payroll DESC;
```
→ Sales 38.3, Management 23.2, Support 20.3, Warehouse 18.2, total 100.0.
Hard-coding 798500 is honest with today's tools — but it silently goes wrong the
moment salaries change. On Day 36 a subquery computes the total live; on Day 46
a window function does it in the same pass.

**39.**
```sql
SELECT CASE WHEN price < 100 THEN 'budget'
            WHEN price < 500 THEN 'mid'
            ELSE 'premium'
       END AS band,
       category_id,
       count(*)
FROM   products
GROUP  BY ROLLUP (1, 2)
ORDER  BY 1, 2;
```
→ 14 rows; band subtotals budget 12, mid 8, premium 5; total 25. Grouping by
position `1` groups by the whole `CASE` expression.

**40.**
```sql
SELECT EXTRACT(YEAR FROM order_date)::int AS yr,
       shipping_country,
       count(*)            AS orders,
       sum(shipping_cost)  AS shipping
FROM   orders
WHERE  shipping_country IN ('Germany', 'UK', 'USA')
GROUP  BY CUBE (1, 2)
ORDER  BY GROUPING(EXTRACT(YEAR FROM order_date)::int, shipping_country), 1, 2;
```
→ 12 rows: 6 details, 2 year subtotals, 3 country subtotals, 1 total
(`22 | 69.86`). The USA rows all show `0.00` shipping — free shipping to the US
in this data.

**41.**
```sql
SELECT product_id,
       count(*)                                                AS lines,
       sum(quantity)                                           AS units,
       round(sum(quantity * unit_price * (1 - discount_pct)), 2) AS revenue
FROM   order_items
WHERE  product_id IN (1, 2, 4)
GROUP  BY ROLLUP (product_id)
ORDER  BY GROUPING(product_id), revenue DESC;
```
→ product 1 `6 | 6 | 11109.15`, product 2 `4 | 4 | 4341.05`, product 4
`4 | 4 | 3896.10`, total `14 | 14 | 19346.30`. (This counts cancelled and
returned orders too; excluding them needs `orders.status`, which is in another
table — Day 27.)

**42.**
```sql
SELECT order_id,
       count(*)                                                AS lines,
       round(sum(quantity * unit_price * (1 - discount_pct)), 2) AS goods
FROM   order_items
WHERE  order_id BETWEEN 1 AND 5
GROUP  BY ROLLUP (order_id)
ORDER  BY GROUPING(order_id), order_id;
```
→ 6 rows; total `10 | 3401.45`.

**43.**
```sql
SELECT supplier_id, is_discontinued, count(*), min(price), max(price)
FROM   products
GROUP  BY GROUPING SETS ((supplier_id), (is_discontinued))
ORDER  BY GROUPING(supplier_id), supplier_id, is_discontinued;
```
→ 9 rows: 7 supplier groups (including the `NULL` supplier) then 2
discontinued groups (`f | 23`, `t | 2`).

**44.**
```sql
SELECT department,
       count(*) FILTER (WHERE commission_pct IS NOT NULL) AS on_commission,
       count(*)                                           AS headcount,
       bool_and(salary > 40000)                           AS all_over_40k
FROM   employees
GROUP  BY ROLLUP (department)
ORDER  BY GROUPING(department), department;
```
→ 5 rows. Warehouse and the total show `f` for `all_over_40k` — two
warehouse associates earn 38000 and 36500. `bool_and` at the total level asks
"does *every* employee earn over 40000?", so one `false` anywhere makes the
total `false`.

**45.**
```sql
SELECT to_char(date_trunc('month', order_date), 'YYYY-MM') AS month,
       count(*)
FROM   orders
WHERE  order_date >= '2025-01-01'
GROUP  BY ROLLUP (1)
ORDER  BY GROUPING(to_char(date_trunc('month', order_date), 'YYYY-MM')), 1;
```
→ 7 rows: six months and a total of 8.

### Section C

**46.**
```sql
SELECT department,
       round(avg(salary), 2),
       percentile_disc(0.5) WITHIN GROUP (ORDER BY salary)
FROM   employees
GROUP  BY department
ORDER  BY 1;
```
→ 4 rows. Sales: 61200.00 and 54000.00. With an odd count (5) `disc` and `cont`
agree; with an even count they may not (Day 23).

**47.**
```sql
SELECT status, count(*)
FROM   orders
GROUP  BY status
HAVING count(*) < 5
ORDER  BY status;
```
→ 5 rows — every status except delivered.

**48.**
```sql
SELECT count(*) FILTER (WHERE phone IS NULL)        AS no_phone,
       count(*) FILTER (WHERE city IS NULL)         AS no_city,
       count(*) FILTER (WHERE birth_date IS NULL)   AS no_birth,
       count(*) FILTER (WHERE loyalty_tier IS NULL) AS no_tier
FROM   customers;
```
→ `5 | 2 | 2 | 4`. Alternatively `count(*) - count(phone)` and so on (Day 19).

**49.**
```sql
SELECT product_name, price,
       CASE WHEN price >= 1000 THEN 'premium'
            WHEN price >= 200  THEN 'mid'
            ELSE 'budget'
       END AS band
FROM   products
WHERE  category_id = 1
ORDER  BY price DESC;
```
→ 4 rows: Tablet 10 and Smart Watch are `mid`; the headphones and speaker are
`budget`.

**50.**
```sql
SELECT customer_id,
       count(*) AS orders,
       string_agg(order_id::text, ',' ORDER BY order_id) AS order_ids
FROM   orders
GROUP  BY customer_id
HAVING count(*) >= 5
ORDER  BY orders DESC, customer_id;
```
→ customer 3 (7 orders), 1 (6), 6 (6). The `::text` is required: `string_agg`
takes text, and `order_id` is an integer.

**51.**
```sql
SELECT first_name, last_name, city
FROM   customers
WHERE  city IS NULL OR phone IS NULL
ORDER  BY customer_id;
```
→ 5 rows: Emily Carter, Marie Dubois, Daniel Kim, Nina Petrova, Hannah Schmidt.

**52.**
```sql
SELECT mode() WITHIN GROUP (ORDER BY shipping_country)
FROM   orders;
```
→ Germany (9 orders).

**53.**
```sql
SELECT shipping_country, count(*)
FROM   orders
GROUP  BY shipping_country
ORDER  BY 2 DESC, 1
LIMIT  3;
```
→ Germany 9, USA 7, UK 6.

**54.**
```sql
SELECT loyalty_tier, count(*), count(phone)
FROM   customers
GROUP  BY loyalty_tier
ORDER  BY loyalty_tier NULLS LAST;
```
→ bronze `7 | 5`, gold `5 | 5`, platinum `2 | 1`, silver `6 | 6`, `␀ | 4 | 2`.
`count(*)` counts rows; `count(phone)` counts non-`NULL` phones (Day 19).

**55.**
```sql
SELECT order_id,
       sum(amount) FILTER (WHERE status = 'captured') AS captured,
       sum(amount) FILTER (WHERE status = 'refunded') AS refunded
FROM   payments
GROUP  BY order_id
HAVING count(*) > 1;
```
→ orders 8 (`204.49 | 204.49`) and 23 (`506.25 | 506.25`) — fully refunded.

### Section D

**56.** `CUBE` of three items → 2³ = **8 grouping sets**. Rows, set by set:

| Set | Groups |
|---|---|
| (department, job_title, on_commission) | 9 |
| (department, job_title) | 9 |
| (department, on_commission) | 4 |
| (department) | 4 |
| (job_title, on_commission) | 9 |
| (job_title) | 9 |
| (on_commission) | 2 |
| () | 1 |

The easy one to get wrong is (department, on_commission): you might guess 8
(4 departments × 2), but every Sales employee is on commission and nobody else
is, so only 4 combinations exist. Total: 9 + 9 + 4 + 4 + 9 + 9 + 2 + 1 = **47**.

```sql
SELECT department, job_title,
       commission_pct IS NOT NULL AS on_commission,
       count(*)
FROM   employees
GROUP  BY CUBE (department, job_title, 3);
```
→ 47 rows. Notice how much of it is repetition: the data is hierarchical
(a job title determines its department and its commission status), so most of
the 8 sets add nothing. `CUBE` is for **independent** dimensions.

**57.**
```sql
SELECT CASE GROUPING(EXTRACT(YEAR FROM order_date)::int,
                     date_trunc('quarter', order_date)::date,
                     date_trunc('month', order_date)::date)
         WHEN 0 THEN to_char(date_trunc('month', order_date)::date, 'YYYY-MM')
         WHEN 1 THEN to_char(date_trunc('quarter', order_date)::date, 'YYYY-"Q"Q') || ' total'
         WHEN 3 THEN EXTRACT(YEAR FROM order_date)::int || ' total'
         ELSE 'GRAND TOTAL'
       END AS period,
       count(*) AS orders
FROM   orders
GROUP  BY ROLLUP (EXTRACT(YEAR FROM order_date)::int,
                  date_trunc('quarter', order_date)::date,
                  date_trunc('month', order_date)::date)
ORDER  BY EXTRACT(YEAR FROM order_date)::int      NULLS LAST,
          date_trunc('quarter', order_date)::date NULLS LAST,
          date_trunc('month', order_date)::date   NULLS LAST;
```
```
    period     | orders
---------------+--------
 2024-01       |      4
 2024-02       |      4
 2024-03       |      5
 2024-Q1 total |     13
 2024-04       |      5
 ...
 2024-Q4 total |     13
 2024 total    |     52
 2025-01       |      1
 2025-02       |      1
 2025-Q1 total |      2
 ...
 2025-Q3 total |      1
 2025 total    |      8
 GRAND TOTAL   |     60
(28 rows)
```

How it works:

- With three arguments, the bit masks are 0 (month detail), 1 (month rolled up
  → quarter total), 3 (month and quarter rolled up → year total) and 7 (grand
  total). `ROLLUP` never produces 2, 4, 5 or 6.
- `ORDER BY … NULLS LAST` on each level puts a subtotal (whose lower-level
  columns are `NULL`) **after** its own details. That is the one ordering trick
  every subtotal report needs.
- `'YYYY-"Q"Q'` — in `to_char`, double quotes wrap literal text and `Q` is the
  quarter number (Day 16).

⚠️ The version you probably wrote first fails:
```
ERROR:  column "orders.order_date" must appear in the GROUP BY clause or be used in an aggregate function
```
if the label uses `to_char(date_trunc('month', order_date), …)` while the
`GROUP BY` has `date_trunc('month', order_date)::date`. The expressions differ
by one cast, so PostgreSQL can't see that the label is determined by the
grouped value. Copy grouped expressions **exactly**.

**58.**
```sql
SELECT round((41000 + 98000 + 52500 + 62000) / 4.0, 2) AS avg_of_avgs;
```
→ 63375.00, against the subtotal's 61200. The report should show **61200**: it
is the mean salary of the five people in Sales. The average of averages gives
each job title equal weight, so the two Sales Reps together count the same as
the one Sales Director — which answers a question nobody asked.

**59.**
```sql
SELECT department, job_title, commission_pct, count(*)
FROM   employees
GROUP  BY ROLLUP (department, (job_title, commission_pct))
ORDER  BY 1, 2;
```
→ 14 rows. Expansion:
`GROUPING SETS ((department, job_title, commission_pct), (department), ())`.
There is no set containing `job_title` without `commission_pct`, or the other
way round.

**60.**
```sql
SELECT CASE WHEN GROUPING(employee_id) = 1 THEN 'ALL'
            WHEN employee_id IS NULL        THEN 'self-service'
            ELSE employee_id::text
       END                              AS seller,
       count(*)                         AS orders,
       count(DISTINCT customer_id)      AS customers,
       count(DISTINCT shipping_country) AS countries
FROM   orders
GROUP  BY ROLLUP (employee_id)
ORDER  BY GROUPING(employee_id), orders DESC;
```
```
    seller    | orders | customers | countries
--------------+--------+-----------+-----------
 6            |     17 |         7 |         7
 5            |     16 |         5 |         4
 7            |     11 |         5 |         5
 12           |     10 |         6 |         6
 self-service |      6 |         4 |         4
 ALL          |     60 |        20 |        17
(6 rows)
```
`orders` adds up (17 + 16 + 11 + 10 + 6 = 60). `customers` doesn't
(7 + 5 + 5 + 6 + 4 = 27, but the total is 20), because some customers were
served by more than one salesperson — and each is one customer in the company
total. Same for countries. Distinct counts are **not additive** (Part 6), and
`ROLLUP` is right because it recomputes from the rows.

---

## Day 24 Checklist

- [ ] I can write `GROUPING SETS` with several sets and the empty set `()`
- [ ] I can predict a grouping-sets row count by adding up each set's groups
- [ ] **I know `␀` in a subtotal report can mean "rolled up" or "real NULL"**
- [ ] **I use `GROUPING()` to tell them apart, and I check it first in `CASE`**
- [ ] I can decode a multi-argument `GROUPING()` bit mask (rightmost = lowest bit)
- [ ] I can expand `ROLLUP (a, b, c)` and `CUBE (a, b)` into `GROUPING SETS`
- [ ] I choose `ROLLUP` for hierarchies, `CUBE` for independent dimensions, and
      explicit sets when I know exactly which subtotals I need
- [ ] I can order a report so each subtotal follows its own details
- [ ] **I know subtotals are recomputed from rows, so `avg` and
      `count(DISTINCT)` subtotals are right, and averaging averages is wrong**
- [ ] I know `HAVING` filters every level but doesn't change the totals
- [ ] I know `GROUPING()` can't take an alias and can't go in `WHERE`
- [ ] I can read composite elements, cross products and `GROUP BY DISTINCT`

---

## What's next

**Day 25 — ✅ Checkpoint 4.** No new material. Seventy-five problems across the
whole of Phase 3: aggregates and their `NULL` behaviour, `GROUP BY`, `HAVING`
and the processing order, `FILTER` and pivots, collection and statistical
aggregates, and today's subtotal reports. It's the last checkpoint on a single
table — after it, Phase 4 opens the door to the other eight.
