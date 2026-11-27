# Day 47 — Window Functions, Part 2: Ranking

> **Phase** 6 · Window Functions
> **Level** Confident Beginner
> **Time** 90–120 minutes
> **Prerequisites** Days 01–46
> **New concepts** `ORDER BY` inside `OVER` · peers (ties) · `row_number()` · `rank()` · `dense_rank()` · `percent_rank()` · `cume_dist()` · `ntile(n)` · top-N per group with a ranked CTE · "Nth highest" · de-duplication with `row_number() = 1` · `NULL`s in rankings · why `row_number()` on ties is non-deterministic · gaps-and-islands with `row_number()` · `QUALIFY` (not in PostgreSQL)

---

## Why this matters

"The top 3 products per category." "Each customer's **third** order." "The
second-highest salary." "Keep only the latest review per customer." Every one of
these needs a **position**: this row is 1st, 2nd or 3rd in its group, in some
order.

Yesterday's window functions summarised a partition (`avg`, `sum`, `count`).
Today's **number** the rows inside it, which takes an `ORDER BY` inside `OVER`.
Ranking is the most-asked window topic in interviews, and one question comes up so
often it's almost a ritual:

> *"What's the difference between `ROW_NUMBER`, `RANK` and `DENSE_RANK`?"*

By the end of today you'll answer it with a table of real output, and know which one
each classic question needs.

---

## Part 1 — `ORDER BY` inside `OVER`

```sql
SELECT product_name, price, row_number() OVER (ORDER BY price DESC) AS rn
FROM products ORDER BY rn LIMIT 11;
```

```
        product_name         |  price  | rn
-----------------------------+---------+----
 Laptop Pro 14               | 1899.00 |  1
 Laptop Air 13               | 1099.00 |  2
 Smartphone X                |  999.00 |  3
 Smartphone Mini             |  699.00 |  4
 Budget Laptop 15            |  549.00 |  5
 Standing Desk               |  499.00 |  6
 Tablet 10                   |  429.00 |  7
 Old Phone 2020              |  299.00 |  8
 Smart Watch                 |  249.00 |  9
 Office Chair                |  249.00 | 10
 Noise Cancelling Headphones |  199.00 | 11
(11 rows)
```

**What happened.** `OVER (ORDER BY price DESC)` tells the window function the
**order of the rows** in its window. `row_number()` then counts them, 1, 2, 3 …
The docs: *"Returns the number of the current row within its partition, counting
from 1."*

Two different `ORDER BY`s are in play, and they're independent:

- `ORDER BY` **inside** `OVER (…)` decides how the function **numbers** rows.
- The query's own `ORDER BY` (at the end) decides how the **output** is
  **displayed**.

They're often the same, but they don't have to be. Without the final `ORDER BY`,
the output order isn't guaranteed, even though the numbers are.

### Look at rows 9 and 10

Smart Watch and Office Chair both cost 249.00, but got **different** numbers. The docs
call rows that tie on the window's `ORDER BY` **peers**. `row_number()` has to give
peers different numbers, and which one gets 9 is **arbitrary**: it depends on how
the rows happened to arrive, and could change after the table is updated or on a
different plan. That's the key fact behind today's three functions.

---

## Part 2 — `row_number`, `rank`, `dense_rank`: the ties question

Units sold per product has lots of ties. All three functions side by side:

```sql
WITH u AS (
    SELECT p.product_name, sum(oi.quantity) AS units
    FROM order_items oi JOIN products p ON p.product_id = oi.product_id
    GROUP BY p.product_id, p.product_name
)
SELECT product_name, units,
       row_number() OVER (ORDER BY units DESC) AS row_number,
       rank()       OVER (ORDER BY units DESC) AS rank,
       dense_rank() OVER (ORDER BY units DESC) AS dense_rank
FROM u ORDER BY units DESC, product_name LIMIT 12;
```

```
             product_name              | units | row_number | rank | dense_rank
---------------------------------------+-------+------------+------+------------
 Wireless Mouse                        |    13 |          1 |    1 |          1
 Laptop Stand                          |     7 |          3 |    2 |          2
 Mechanical Keyboard                   |     7 |          4 |    2 |          2
 Smart Watch                           |     7 |          2 |    2 |          2
 USB-C Hub                             |     7 |          5 |    2 |          2
 Blender 500W                          |     6 |          9 |    6 |          3
 Designing Data-Intensive Applications |     6 |          6 |    6 |          3
 Laptop Pro 14                         |     6 |          8 |    6 |          3
 Noise Cancelling Headphones           |     6 |          7 |    6 |          3
 Bluetooth Speaker                     |     5 |         14 |   10 |          4
 Chef Knife                            |     5 |         15 |   10 |          4
 Clean Code                            |     5 |         13 |   10 |          4
(12 rows)
```

| Function | On ties | After a tie | Docs |
|---|---|---|---|
| `row_number()` | Different numbers, **arbitrarily** assigned | Carries on: 1, 2, 3, 4, 5 | "the number of the current row within its partition" |
| `rank()` | The **same** number | **Skips**: 1, 2, 2, 2, 2, **6** | "the rank of the current row, with gaps" |
| `dense_rank()` | The **same** number | **No gap**: 1, 2, 2, 2, 2, **3** | "the rank of the current row, without gaps; … effectively counts peer groups" |

`rank()` is "Olympic ranking": four people tie for silver, so the next person is 6th.
`dense_rank()` counts **distinct values**: 13 is the 1st-highest units figure, 7 the
2nd, 6 the 3rd.

Look at the `row_number` column: the four 7s got 2, 3, 4, 5, but not in
alphabetical order. The final `ORDER BY … product_name` sorted the **display**, and
the numbers came from the arbitrary order inside the window.

### Which one does the question want?

| The question says | Use | Why |
|---|---|---|
| "exactly N rows per group" / "the 3rd order" / de-duplicate | `row_number()` + a **tiebreaker** | Exactly one row per number |
| "top N, including ties" / "Olympic" positions | `rank()` | Ties share a place; places are skipped |
| "Nth-highest **value**" / "top N distinct values" | `dense_rank()` | Counts distinct values |

Same data, "top 3 products per category by units", three answers:

```sql
WITH u AS (
    SELECT p.category_id, p.product_id, sum(oi.quantity) AS units
    FROM order_items oi JOIN products p ON p.product_id = oi.product_id GROUP BY p.category_id, p.product_id
),
r AS (
    SELECT *,
           row_number() OVER (PARTITION BY category_id ORDER BY units DESC, product_id) AS rn,
           rank()       OVER (PARTITION BY category_id ORDER BY units DESC) AS rk,
           dense_rank() OVER (PARTITION BY category_id ORDER BY units DESC) AS dr
    FROM u
)
SELECT count(*) FILTER (WHERE rn <= 3) AS row_number_le3,
       count(*) FILTER (WHERE rk <= 3) AS rank_le3,
       count(*) FILTER (WHERE dr <= 3) AS dense_rank_le3
FROM r;
```

```
 row_number_le3 | rank_le3 | dense_rank_le3
----------------+----------+----------------
             19 |       20 |             21
(1 row)
```

Three different answers to "the top 3". In an interview, **ask which one they
mean**. That question alone signals experience.

### Ranking a grouped query

Like yesterday's `sum(sum(x)) OVER ()`, a ranking function can order by an
**aggregate**:

```sql
SELECT p.product_name, sum(oi.quantity) AS units,
       rank() OVER (ORDER BY sum(oi.quantity) DESC) AS rnk
FROM order_items oi JOIN products p ON p.product_id = oi.product_id
GROUP BY p.product_id, p.product_name
ORDER BY rnk, p.product_name LIMIT 6;
```

→ Wireless Mouse 1, four products at 2, Blender 500W 6. No CTE needed when you only
want to **show** the rank. You need a CTE when you want to **filter** on it (Part 3).

---

## Part 3 — Top-N per group, the window way

The pattern you'll write most in Phase 6: **rank in a CTE, filter outside**
(Day 46: window functions can't go in `WHERE`).

```sql
WITH u AS (
    SELECT k.category_name, p.product_name, sum(oi.quantity) AS units
    FROM order_items oi
    JOIN products p   ON p.product_id = oi.product_id
    JOIN categories k ON k.category_id = p.category_id
    GROUP BY k.category_name, p.product_id, p.product_name
),
ranked AS (
    SELECT category_name, product_name, units,
           row_number() OVER (PARTITION BY category_name ORDER BY units DESC, product_name) AS rn
    FROM u
)
SELECT category_name, product_name, units FROM ranked WHERE rn <= 2 ORDER BY category_name, rn;
```

```
 category_name |             product_name              | units
---------------+---------------------------------------+-------
 Accessories   | Wireless Mouse                        |    13
 Accessories   | Laptop Stand                          |     7
 Electronics   | Smart Watch                           |     7
 Electronics   | Noise Cancelling Headphones           |     6
 Furniture     | Office Chair                          |     5
 Furniture     | Standing Desk                         |     4
 Kitchen       | Blender 500W                          |     6
 Kitchen       | Chef Knife                            |     5
 Laptops       | Laptop Pro 14                         |     6
 Laptops       | Budget Laptop 15                      |     4
 Phones        | Smartphone Mini                       |     4
 Phones        | Smartphone X                          |     4
 Programming   | Designing Data-Intensive Applications |     6
 Programming   | Clean Code                            |     5
(14 rows)
```

Identical to Day 44's `LATERAL … LIMIT 2` result. That's the same question with the
same tiebreaker (`product_name`). With `rank() <= 2` instead you'd get Day 44's
`WITH TIES` version (19 rows).

`PARTITION BY` restarts the numbering in each category; `ORDER BY` inside decides the
winner. Note the **tiebreaker** `product_name` in the window's `ORDER BY`: without
it, which 7-unit accessory gets `rn = 2` would be arbitrary.

> **Rule:** whenever you use `row_number()` to pick rows, make the window's
> `ORDER BY` **unique**: add a tiebreaker such as the primary key. Otherwise your
> query can return different rows on different runs.

### Nth highest

"The second-highest salary" is a classic because of ties. `dense_rank()` answers
"the 2nd highest **value**":

```sql
WITH r AS (SELECT first_name, salary, dense_rank() OVER (ORDER BY salary DESC) AS dr FROM employees)
SELECT first_name, salary FROM r WHERE dr = 2;
```

```
 first_name |  salary
------------+----------
 Marcus     | 98000.00
(1 row)
```

If two people shared the top salary, `row_number() = 2` would return the **other
top earner**, and `rank() = 2` would return **nothing** (the next rank would be 3).
Only `dense_rank()` returns the second-highest *salary*. Per department, just add
`PARTITION BY department`.

### De-duplication: keep one row per key

"Each customer's most recent review" is `row_number() = 1` per customer, newest
first:

```sql
WITH r AS (
    SELECT customer_id, review_id, product_id, created_at,
           row_number() OVER (PARTITION BY customer_id ORDER BY created_at DESC) AS rn
    FROM reviews
)
SELECT customer_id, review_id, product_id, created_at::date FROM r WHERE rn = 1 ORDER BY customer_id LIMIT 6;
```

```
 customer_id | review_id | product_id | created_at
-------------+-----------+------------+------------
           1 |        25 |         12 | 2024-07-20
           2 |        16 |          7 | 2024-02-25
           3 |         6 |          2 | 2024-06-10
           4 |         5 |          2 | 2024-03-01
           5 |        24 |         12 | 2024-03-02
           6 |         4 |          1 | 2024-09-12
(6 rows)
```

→ 16 rows without the `LIMIT` (16 distinct reviewers). That's Day 5's `DISTINCT ON`
in portable SQL. The same pattern removes **duplicate rows** from messy data:
partition by the columns that define "the same thing", keep `rn = 1`. You'll use it
for real on Day 60 when deleting duplicates.

---

## Part 4 — Relative position: `percent_rank`, `cume_dist`, `ntile`

```sql
SELECT product_name, price,
       rank() OVER (ORDER BY price) AS rnk,
       round((percent_rank() OVER (ORDER BY price))::numeric, 3) AS pct_rank,
       round((cume_dist()    OVER (ORDER BY price))::numeric, 3) AS cume_dist
FROM products WHERE category_id = 10;
```

```
    product_name     | price | rnk | pct_rank | cume_dist
---------------------+-------+-----+----------+-----------
 Wireless Mouse      | 29.99 |   1 |    0.000 |     0.200
 Laptop Stand        | 39.99 |   2 |    0.250 |     0.400
 USB-C Hub           | 49.99 |   3 |    0.500 |     0.600
 Webcam HD           | 69.00 |   4 |    0.750 |     0.800
 Mechanical Keyboard | 89.99 |   5 |    1.000 |     1.000
(5 rows)
```

From the docs:

- **`percent_rank()`** = *(rank − 1) / (total partition rows − 1)*, from 0 to 1.
  "What fraction of the **others** rank below me?"
- **`cume_dist()`** = *(rows preceding or peer with me) / (total rows)*, from 1/N to
  1. "What fraction of the group is at or below me?"

Both return `double precision`, so cast to `numeric` before `round(…, 3)` (Day 14).
"Customers in the top 10% by spend" is `WHERE percent_rank >= 0.9` (in a CTE), or
`cume_dist`, depending on how the business defines it.

### `ntile(n)`: equal-sized buckets

```sql
WITH spend AS (
    SELECT o.customer_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id GROUP BY o.customer_id
),
q AS (SELECT customer_id, goods, ntile(4) OVER (ORDER BY goods DESC) AS quartile FROM spend)
SELECT quartile, count(*) AS customers, round(min(goods), 2) AS min_goods,
       round(max(goods), 2) AS max_goods, round(sum(goods), 2) AS goods
FROM q GROUP BY quartile ORDER BY quartile;
```

```
 quartile | customers | min_goods | max_goods |  goods
----------+-----------+-----------+-----------+----------
        1 |         5 |   3193.10 |   5624.98 | 21778.78
        2 |         5 |   1242.98 |   2237.99 |  8701.43
        3 |         5 |    648.98 |   1168.92 |  4866.84
        4 |         5 |     79.99 |    499.00 |  1138.90
(4 rows)
```

The top quarter of customers bring in 21,779 of 36,486, which is 60% of all goods.
`ntile(n)` *"divid[es] the partition as equally as possible"*. With 11 rows in 3
buckets you get 4, 4, 3: the **first** buckets get the extra rows. Buckets are by
**count**, not by value range, so two customers with equal spend can land in
different quartiles.

---

## Part 5 — Details that bite

**Without `ORDER BY`, ranks are meaningless.**

```sql
SELECT product_name, rank() OVER () AS rnk, row_number() OVER () AS rn FROM products WHERE category_id = 3;
```

```
   product_name   | rnk | rn
------------------+-----+----
 Laptop Pro 14    |   1 |  1
 Laptop Air 13    |   1 |  2
 Budget Laptop 15 |   1 |  3
(3 rows)
```

With no `ORDER BY`, every row is a peer of every other, so `rank()` is 1 for all,
and `row_number()` numbers them in whatever order they arrive.

**`NULL`s sort last ascending and first descending** (Day 5), in rankings too:

```sql
SELECT first_name, birth_date, rank() OVER (ORDER BY birth_date DESC) AS youngest_first
FROM customers WHERE customer_id <= 8 ORDER BY 3;
```

```
 first_name | birth_date | youngest_first
------------+------------+----------------
 Liu        | ␀          |              1
 Marie      | 1995-08-19 |              2
 Rajesh     | 1992-11-05 |              3
 Sofia      | 1990-01-15 |              4
 Anna       | 1988-03-22 |              5
 Emily      | 1985-07-30 |              6
 Carlos     | 1983-12-01 |              7
 James      | 1979-05-09 |              8
(8 rows)
```

Liu, whose birth date is unknown, is ranked the **youngest**. Write `ORDER BY
birth_date DESC NULLS LAST` inside the `OVER`, or filter the `NULL`s out first.

**You still can't filter in `WHERE`**: `WHERE row_number() OVER (…) <= 3` gives
`window functions are not allowed in WHERE`. Some other databases (Snowflake,
BigQuery, Databricks, DuckDB) have a `QUALIFY` clause for exactly this, but
PostgreSQL doesn't: `… FROM products QUALIFY row_number() OVER (…) <= 3` is a
syntax error. Use the CTE.

**Return types**: `row_number`, `rank` and `dense_rank` return `bigint`; `ntile`
returns `integer`; `percent_rank` and `cume_dist` return `double precision`.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | `row_number()` with a non-unique window `ORDER BY` | Ties numbered arbitrarily; results can differ between runs | Add a tiebreaker (e.g. the primary key) |
| 2 | "Top 3" without deciding on ties | 19, 20 or 21 rows depending on the function | Ask; choose `row_number`, `rank` or `dense_rank` deliberately |
| 3 | `rank() = 2` for "second highest" | Returns nothing when the top value is tied | `dense_rank() = 2` |
| 4 | Ranking function with no `ORDER BY` in `OVER` | All rows rank 1; row numbers arbitrary | Always give ranking windows an `ORDER BY` |
| 5 | `DESC` ranking over a nullable column | `NULL`s rank first | `NULLS LAST`, or filter `IS NOT NULL` |
| 6 | Filtering on a rank in `WHERE`, or using `QUALIFY` | Error / syntax error in PostgreSQL | Rank in a CTE, filter outside |
| 7 | Confusing the window's `ORDER BY` with the query's | Output appears unsorted even though ranks are right | The final `ORDER BY` controls display |
| 8 | `round(percent_rank() OVER (…), 2)` | `function round(double precision, integer) does not exist` | Cast to `numeric` first |
| 9 | Expecting `ntile` to split by value | Equal-valued rows can land in different buckets | Use `CASE` on value thresholds for value bands |

---

## Interview angles

- **Junior**: "Difference between `ROW_NUMBER`, `RANK` and `DENSE_RANK`?" →
  Part 2's table. Ties: distinct numbers / shared with gaps / shared without gaps.
- **Junior**: "Top 3 per group." → Rank in a CTE with `PARTITION BY … ORDER
  BY …`, filter `<= 3` outside. Then ask how ties should be treated.
- **Mid**: "Second-highest salary, and per department." → `dense_rank() =
  2`, with `PARTITION BY department`. Explain why `rank` and `row_number` fail on
  ties.
- **Mid**: "Remove duplicate rows, keeping the most recent." →
  `row_number() OVER (PARTITION BY <duplicate key> ORDER BY <recency> DESC) = 1`.
- **Senior**: "Window function or `LATERAL … LIMIT` for top-N per group?" →
  The window approach numbers every row, then filters (a full sort per partition).
  `LATERAL` with an index on (group, sort key) reads only N rows per group. For many
  small groups and a big table, `LATERAL` can win. For "rank everything" reports, the
  window is simpler.
- **Senior**: "Why might a query using `row_number()` return different results
  on two runs?" → Ties in the window's `ORDER BY` are broken by physical row
  order, which changes with updates, vacuum and plan choice. Make the ordering
  total.

### 🏢 Reported in real interviews

- **Uber** (DataLemur, "User's Third Transaction"; also Nick Singh's list, "a
  rider's 3rd trip"): each user's third transaction. `row_number() = 3` per user,
  with a tiebreaker. Problem 13.
- **Amazon** (DataLemur, "Highest-Grossing Items"; Nick Singh: "top three
  most-bought items within each category"): top N products per category. The model
  answer is exactly Part 3. Problem 14.
- **Amazon, Microsoft** (reported conceptual question): `RANK` vs `DENSE_RANK`.
  Part 2.
- **Etsy** (reported, Nick Singh's list): customers whose **first** purchase was at
  least a given amount. `row_number() = 1` per customer. Problem 15.
- **Google** (DataLemur, "Odd and Even Measurements"): per day, sum the odd-numbered
  and even-numbered measurements separately. `row_number()` per day, then `FILTER
  (WHERE rn % 2 = 1)`. Problem 16 recasts it on orders per month.



### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| planner / query plan | The part of PostgreSQL that decides *how* to run a query (which table to read first, whether to use an index, how to sort). Its decision is the **plan**; `Seq Scan`, `Sort`, `HashAggregate`, `Nested Loop` are steps in a plan. | 👀 Peek: `EXPLAIN SELECT * FROM products ORDER BY price LIMIT 5;` → a small tree `Limit → Sort → Seq Scan on products`. Read it bottom-up: read the whole table, sort it, keep 5. | Day 75 |
| VACUUM / autovacuum | PostgreSQL’s clean-up process: it reclaims the space left behind by updated and deleted rows. Autovacuum runs it automatically in the background. | `SELECT relname, last_autovacuum FROM pg_stat_user_tables;` shows when autovacuum last visited each table (often empty on a quiet practice database). | Day 85 |

---

## Practice

> **Available:** everything from Days 1–46, plus `ORDER BY` inside `OVER`,
> `row_number`, `rank`, `dense_rank`, `percent_rank`, `cume_dist`, `ntile`.
>
> **Not available:** `LAG`/`LEAD`/`FIRST_VALUE`, frames (`ROWS`/`RANGE`), the
> `WINDOW` clause.

### Section A — Drill (new concept only)

1. Number all products by price, highest first. Which two rows are numbered
   arbitrarily, and why?
2. `rank()` and `dense_rank()` of the 12 most expensive products. Where do they
   first differ?
3. Employees ranked by salary within their department.
4. Customer 1's orders numbered in date order.
5. The second-highest salary in the company, with `dense_rank()`.
6. Each customer's three most recent orders with `row_number()`. How many rows?
   Compare with Day 44's `LATERAL` count.
7. `percent_rank()` and `cume_dist()` of the Programming books by price.
8. Customer spend quartiles with `ntile(4)`: customers, min, max and total per
   quartile.
9. What does `rank() OVER ()` return, and why?
10. Try `WHERE row_number() OVER (ORDER BY price DESC) <= 3`, and then `QUALIFY`.
    Read both errors, then write it correctly.
11. Each customer's most recent review. How many rows?
12. Customers 1–8 ranked youngest first by birth date. Where does the customer with
    no birth date land? Fix it.

### Section B — Combination (with Days 01–46)

13. 🏢 Each customer's **third** order (customers with at least three), ordered by
    date.
14. 🏢 The top 2 products per category by **2024 revenue**, keeping ties
    (`dense_rank`).
15. 🏢 Customers whose **first** order's goods value was at least 500.
16. 🏢 For March and April 2024: number each month's orders by date; list the
    odd-numbered and even-numbered order IDs separately per month.
17. Top 3 products per category by units: count the rows returned by
    `row_number`, `rank` and `dense_rank`, and explain the difference.
18. The lowest-paid employee(s) in each department.
19. In each country with more than one buying customer: the top spender, the number
    of buyers, and the top spender's share of the country's spend.
20. Products in categories 1 and 4: price rank within category **and** overall.
21. The most-used payment method (by number of payments) in each quarter of 2024.
22. Employees split into salary quartiles, highest first.
23. Each customer's most recent order: how many are there, and how many are still
    `pending`?
24. The best-rated product in each category (average rating), among products with
    at least 2 reviews, keeping ties.

### Section C — Recall (Days 32, 40, 44, 46)

25. (Day 46) Programming books: units sold and share of the category's units.
26. (Day 44) Each category's cheapest product with `LEFT JOIN LATERAL`, all
    categories shown.
27. (Day 40) Reviews of products the reviewer never bought, with `NOT EXISTS`.
28. (Day 32) How many (a, b) pairs of employees are there where both are in the same
    department and a earns more than b?

### Section D — Challenge

29. **Gaps and islands.** Find streaks of consecutive **weeks** that had at least
    one order. Hint: for consecutive weeks, `week − 7 × row_number()` is constant.
    What's the longest streak?
30. Show that `row_number()` over `price DESC` can number Smart Watch and Office
    Chair either way. Make the numbering deterministic, and explain why it matters
    for pagination.
31. The third-highest **distinct** salary, three ways: `dense_rank`, `DISTINCT …
    OFFSET 2 LIMIT 1`, and a correlated `count(DISTINCT …)`. Which would you trust
    if salaries could tie?
32. Top-N per group: when would you choose Day 44's `LATERAL` over a ranked CTE, and
    vice versa?

---

## Solutions

### Section A

**1.** Part 1's query. Smart Watch and Office Chair (both 249.00) get 9 and 10 in no
guaranteed order: they're peers, and `row_number()` must give peers different
numbers.

**2.**
```sql
SELECT product_name, price,
       rank()       OVER (ORDER BY price DESC) AS rnk,
       dense_rank() OVER (ORDER BY price DESC) AS drnk
FROM products ORDER BY price DESC, product_name LIMIT 12;
```
→ the two columns agree down to the tie: both 249.00 products are 9 / 9. Then Noise
Cancelling Headphones is rank **11** but dense_rank **10**, and Bookshelf 12 / 11.

**3.**
```sql
SELECT department, first_name, salary, rank() OVER (PARTITION BY department ORDER BY salary DESC) AS rank_in_dept
FROM employees ORDER BY department, rank_in_dept;
```
→ Sales: Marcus 1, Tom 2, Lucia 3, Omar 4, Liam 5; Support: Aiko, Grace, Ivan; and so on.

**4.**
```sql
SELECT order_id, order_date, row_number() OVER (ORDER BY order_date, order_id) AS nth_order
FROM orders WHERE customer_id = 1 ORDER BY order_date;
```
→ orders 3, 15, 27, 40, 50, 59 numbered 1–6. `WHERE` runs first, so the window only
sees customer 1's rows. No `PARTITION BY` needed.

**5.** Part 3's query → Marcus, 98,000.

**6.**
```sql
WITH r AS (
    SELECT customer_id, order_id, order_date,
           row_number() OVER (PARTITION BY customer_id ORDER BY order_date DESC, order_id DESC) AS rn
    FROM orders
)
SELECT customer_id, order_id, order_date FROM r WHERE rn <= 3 ORDER BY customer_id, rn;
```
→ 47 rows, the same as Day 44's `CROSS JOIN LATERAL … LIMIT 3`.

**7.**
```sql
SELECT product_name, price,
       round((percent_rank() OVER (ORDER BY price))::numeric, 3) AS pct_rank,
       round((cume_dist()    OVER (ORDER BY price))::numeric, 3) AS cume_dist
FROM products WHERE category_id = 9 ORDER BY price;
```
→ 0.000/0.250, 0.333/0.500, 0.667/0.750, 1.000/1.000. With 4 rows, `percent_rank`
steps by 1/3 and `cume_dist` by 1/4.

**8.** Part 4's `ntile` query → 5 customers per quartile; the top quartile holds
21,778.78.

**9.** 1 for every row. With no `ORDER BY` in the window, all rows are peers.

**10.** `ERROR:  window functions are not allowed in WHERE`; with `QUALIFY`, `ERROR:
syntax error at or near "row_number"` (PostgreSQL has no `QUALIFY`). Correct:
```sql
WITH r AS (SELECT product_name, price, row_number() OVER (ORDER BY price DESC, product_id) AS rn FROM products)
SELECT product_name, price FROM r WHERE rn <= 3 ORDER BY rn;
```
→ Laptop Pro 14, Laptop Air 13, Smartphone X.

**11.** Part 3's de-duplication query → 16 rows.

**12.**
```sql
SELECT first_name, birth_date, rank() OVER (ORDER BY birth_date DESC) AS youngest_first
FROM customers WHERE customer_id <= 8 ORDER BY 3;
```
→ Liu (`NULL`) ranks 1, because `NULL`s come first in descending order. Fix: `OVER
(ORDER BY birth_date DESC NULLS LAST)` → Marie 1 … James 7, Liu 8.

### Section B

**13.**
```sql
WITH n AS (
    SELECT customer_id, order_id, order_date,
           row_number() OVER (PARTITION BY customer_id ORDER BY order_date, order_id) AS nth
    FROM orders
)
SELECT customer_id, order_id, order_date FROM n WHERE nth = 3 ORDER BY order_date;
```
→ 12 customers, from customer 6 (order 19, 2024-05-06) to customer 16 (order 60,
2025-07-07). `order_id` breaks same-day ties.

**14.**
```sql
WITH rev AS (
    SELECT k.category_name, p.product_name, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS revenue
    FROM order_items oi
    JOIN orders o     ON o.order_id = oi.order_id
    JOIN products p   ON p.product_id = oi.product_id
    JOIN categories k ON k.category_id = p.category_id
    WHERE o.order_date >= '2024-01-01' AND o.order_date < '2025-01-01'
    GROUP BY k.category_name, p.product_id, p.product_name
),
r AS (SELECT *, dense_rank() OVER (PARTITION BY category_name ORDER BY revenue DESC) AS dr FROM rev)
SELECT category_name, product_name, round(revenue, 2) AS revenue FROM r WHERE dr <= 2 ORDER BY 1, 3 DESC;
```
→ 14 rows, identical to Day 44's `LATERAL … WITH TIES` answer (Laptops: Laptop Pro 14
9210.15, Laptop Air 13 4341.05; …).

**15.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id),
firsts AS (
    SELECT o.customer_id, o.order_id, og.goods,
           row_number() OVER (PARTITION BY o.customer_id ORDER BY o.order_date, o.order_id) AS rn
    FROM orders o JOIN og ON og.order_id = o.order_id
)
SELECT c.first_name, c.last_name, f.order_id, round(f.goods, 2) AS first_order_goods
FROM firsts f JOIN customers c ON c.customer_id = f.customer_id
WHERE f.rn = 1 AND f.goods >= 500 ORDER BY f.goods DESC;
```
→ 9 customers, led by Fatima Al-Sayed (order 25, 2328.00).

**16.**
```sql
WITH n AS (
    SELECT order_date, order_id,
           row_number() OVER (PARTITION BY date_trunc('month', order_date) ORDER BY order_date, order_id) AS rn
    FROM orders WHERE order_date >= '2024-03-01' AND order_date < '2024-05-01'
)
SELECT to_char(date_trunc('month', order_date), 'YYYY-MM') AS month,
       string_agg(order_id::text, ',' ORDER BY rn) FILTER (WHERE rn % 2 = 1) AS odd_orders,
       string_agg(order_id::text, ',' ORDER BY rn) FILTER (WHERE rn % 2 = 0) AS even_orders
FROM n GROUP BY 1 ORDER BY 1;
```
```
  month  | odd_orders | even_orders
---------+------------+-------------
 2024-03 | 9,11,13    | 10,12
 2024-04 | 14,16,18   | 15,17
(2 rows)
```

**17.** Part 2's count query → 19 / 20 / 21.
- `row_number() <= 3`: exactly 3 per category, or all of them where fewer than 3 have
  sold (Furniture and Phones have 2): 3+3+2+3+3+2+3 = **19**.
- `rank() <= 3`: Accessories' three 7-unit products all rank 2, so Accessories returns
  **4** (1, 2, 2, 2) → **20**.
- `dense_rank() <= 3`: also adds Programming's The Pragmatic Programmer, whose rank is 4
  (1, 2, 2, **4**) but whose dense rank is 3 (1, 2, 2, **3**) → **21**.

**18.**
```sql
WITH r AS (SELECT department, first_name, salary, rank() OVER (PARTITION BY department ORDER BY salary) AS rk FROM employees)
SELECT department, first_name, salary FROM r WHERE rk = 1 ORDER BY 1;
```
→ Sofia, Liam, Ivan, Fatima.

**19.**
```sql
WITH spend AS (
    SELECT c.country, c.first_name, c.last_name, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM customers c
    JOIN orders o       ON o.customer_id = c.customer_id
    JOIN order_items oi ON oi.order_id = o.order_id
    GROUP BY c.customer_id, c.country, c.first_name, c.last_name
),
r AS (
    SELECT *, rank() OVER (PARTITION BY country ORDER BY goods DESC) AS rk,
              count(*) OVER (PARTITION BY country) AS buyers,
              100 * goods / sum(goods) OVER (PARTITION BY country) AS share
    FROM spend
)
SELECT country, first_name, last_name, round(goods, 2) AS goods, buyers, round(share, 1) AS pct_of_country
FROM r WHERE rk = 1 AND buyers > 1 ORDER BY country;
```
→ France: Chloe Martin (2 buyers, 55.6%); Germany: Anna Muller (3 buyers, 78.1%).
Three windows over the same partition, one ranking and two aggregates, in one
`SELECT`.

**20.**
```sql
SELECT product_name, category_id, price,
       rank() OVER (PARTITION BY category_id ORDER BY price DESC) AS in_category,
       rank() OVER (ORDER BY price DESC) AS overall
FROM products WHERE category_id IN (1, 4) ORDER BY overall;
```
→ 7 rows, e.g. Tablet 10 is 1st in category 1 and 3rd overall (among these 7).

**21.**
```sql
WITH q AS (
    SELECT date_trunc('quarter', paid_at AT TIME ZONE 'UTC')::date AS quarter, method, count(*) AS payments
    FROM payments WHERE paid_at < '2025-01-01' GROUP BY 1, 2
),
r AS (SELECT *, rank() OVER (PARTITION BY quarter ORDER BY payments DESC) AS rk FROM q)
SELECT to_char(quarter, 'YYYY-"Q"Q') AS quarter, method, payments FROM r WHERE rk = 1 ORDER BY 1;
```
→ card every quarter (8, 9, 7, 10 payments).

**22.**
```sql
SELECT first_name, salary, ntile(4) OVER (ORDER BY salary DESC) AS quartile FROM employees ORDER BY salary DESC;
```
→ 3 per quartile: {Sofia, Marcus, Aiko}, {Priya, Tom, Lucia}, {Omar, Grace, Ivan},
{Liam, Chen, Fatima}.

**23.**
```sql
WITH r AS (
    SELECT customer_id, order_id, order_date, status,
           row_number() OVER (PARTITION BY customer_id ORDER BY order_date DESC, order_id DESC) AS rn
    FROM orders
)
SELECT count(*) AS latest_orders, count(*) FILTER (WHERE status = 'pending') AS still_pending FROM r WHERE rn = 1;
```
→ 20 latest orders, 3 still pending.

**24.**
```sql
WITH pr AS (
    SELECT p.category_id, p.product_name, avg(r.rating) AS avg_rating, count(*) AS n
    FROM reviews r JOIN products p ON p.product_id = r.product_id
    GROUP BY p.category_id, p.product_id, p.product_name HAVING count(*) >= 2
),
rk AS (SELECT *, rank() OVER (PARTITION BY category_id ORDER BY avg_rating DESC) AS rk FROM pr)
SELECT k.category_name, rk.product_name, round(rk.avg_rating, 2) AS avg_rating, rk.n
FROM rk JOIN categories k ON k.category_id = rk.category_id WHERE rk.rk = 1 ORDER BY 1, 2;
```
→ 7 rows; Accessories has a tie (Mechanical Keyboard and USB-C Hub, 4.50 each), kept by
`rank()`. The `HAVING` runs **before** the window (Day 46's order), so products with
one review never enter the ranking.

### Section C

**25.**
```sql
SELECT p.category_id, p.product_name, sum(oi.quantity) AS units,
       round(100.0 * sum(oi.quantity) / sum(sum(oi.quantity)) OVER (PARTITION BY p.category_id), 1) AS pct_of_cat
FROM order_items oi JOIN products p ON p.product_id = oi.product_id
WHERE p.category_id = 9
GROUP BY p.category_id, p.product_id, p.product_name ORDER BY units DESC, 2;
```
→ DDIA 30.0%, Clean Code 25.0%, SQL Performance Explained 25.0%, Pragmatic 20.0%.

**26.**
```sql
SELECT k.category_name, t.product_name, t.price
FROM categories k
LEFT JOIN LATERAL (SELECT product_name, price FROM products p
                   WHERE p.category_id = k.category_id ORDER BY price LIMIT 1) t ON true
ORDER BY k.category_id;
```
→ 10 rows; 3 parent categories show `NULL`.

**27.**
```sql
SELECT r.review_id, c.first_name, r.product_id
FROM reviews r JOIN customers c ON c.customer_id = r.customer_id
WHERE NOT EXISTS (SELECT 1 FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
                  WHERE o.customer_id = r.customer_id AND oi.product_id = r.product_id);
```
→ review 21, Ingrid, product 9.

**28.**
```sql
SELECT count(*) FROM employees a JOIN employees b ON b.department = a.department AND a.salary > b.salary;
```
→ 16: Sales 10 (5 people, all different salaries: 5 × 4 / 2), Support 3, Warehouse 3.

### Section D

**29.**
```sql
WITH w AS (SELECT DISTINCT date_trunc('week', order_date)::date AS wk FROM orders),
g AS (SELECT wk, wk - (7 * row_number() OVER (ORDER BY wk))::int AS island FROM w)
SELECT min(wk) AS first_week, max(wk) AS last_week, count(*) AS weeks
FROM g GROUP BY island ORDER BY weeks DESC, first_week LIMIT 3;
```
```
 first_week | last_week  | weeks
------------+------------+-------
 2024-07-29 | 2024-12-23 |    22
 2024-01-08 | 2024-04-22 |    16
 2024-05-06 | 2024-05-27 |     4
(3 rows)
```
**How it works.** Within a run of consecutive weeks, each week is 7 days after the
previous one **and** its row number is 1 more. So `week − 7 × row_number` stays the
same across the run and jumps at every gap. Grouping by that value gives one group per
streak ("island"). This **gaps-and-islands** trick is a staple of senior SQL
interviews: login streaks, uninterrupted subscriptions, consecutive failures. It's a
`date − integer` subtraction (Day 16); `::int` because `row_number()` returns `bigint`.

**30.** The two 249.00 products are peers under `ORDER BY price DESC`, so their
`row_number` depends on physical order. Use `ORDER BY price DESC, product_id`. For
pagination: if page 1 ends at row 9 and page 2 starts at row 10, a non-deterministic
order can show the same product on both pages, or skip one. Every paginated ordering
must be total.

**31.**
```sql
WITH r AS (SELECT salary, dense_rank() OVER (ORDER BY salary DESC) AS dr FROM employees)
SELECT DISTINCT salary FROM r WHERE dr = 3;

SELECT DISTINCT salary FROM employees ORDER BY salary DESC OFFSET 2 LIMIT 1;

SELECT DISTINCT e.salary FROM employees e
WHERE (SELECT count(DISTINCT e2.salary) FROM employees e2 WHERE e2.salary > e.salary) = 2;
```
→ all three give 76,000.00. All three handle ties correctly **because each works on
distinct values**. The dangerous versions are `row_number() = 3` and `ORDER BY salary
DESC OFFSET 2 LIMIT 1` **without** `DISTINCT`. `dense_rank` reads most clearly and
extends to "per department" with one `PARTITION BY`.

**32.** Ranked CTE: simple, portable, handles ties via the choice of function, and
suits "rank everything, then filter" reports. But it numbers **every** row, sorting
each whole partition. `LATERAL … LIMIT N`: with an index on (group key, sort key) it
reads only N rows per group, which is best for many groups, small N and huge tables.
On a small table like `shopdb` either is fine; on 100 million orders the difference
can be minutes versus milliseconds (Phase 9).

---

## Day 47 Checklist

- [ ] I know the difference between the window's `ORDER BY` and the query's `ORDER BY`
- [ ] **I can explain `row_number` vs `rank` vs `dense_rank` with an example of ties**
- [ ] I pick the ranking function the question needs, and ask about ties
- [ ] I make `row_number()` orderings unique with a tiebreaker
- [ ] I can write top-N per group, Nth highest, and "keep latest per key" with a ranked CTE
- [ ] I can use `percent_rank`, `cume_dist` and `ntile`, and know their return types
- [ ] I handle `NULL`s in ranking order deliberately
- [ ] I can solve a gaps-and-islands problem with `row_number()`

---

## What's next

**Day 48 — `LAG`, `LEAD` and value functions.** Ranking tells you *where* a row
stands. Tomorrow you'll read *values* from other rows: the previous order's date
(`lag`), the next one (`lead`), the first and last in a group (`first_value`,
`last_value`). That's month-over-month growth, days between orders, "bought AirPods
right after an iPhone", all without self joins. It also shows why `last_value` so
often returns the wrong answer, a trap that sets up Day 49's frames.
