# Day 46 — Window Functions, Part 1: `OVER` and `PARTITION BY`

> **Phase** 6 · Window Functions
> **Level** Confident Beginner
> **Time** 90–120 minutes
> **Prerequisites** Days 01–45
> **New concepts** Window function · `OVER ()` (the whole result as one window) · `PARTITION BY` · aggregates used as window functions · several windows in one query · windows over a grouped result (`sum(sum(x)) OVER ()`) · `FILTER` with `OVER` · where window functions are allowed (and the three errors when they're not) · filtering on a window result with a CTE · the logical processing order, updated · `count(*) OVER ()` for "total rows" beside a page · what's not supported (`DISTINCT`, ordered-set aggregates, nesting)

---

## Why this matters

Since Day 20 you've had to choose between two shapes of answer:

- **Detail**: one row per product, per order, per employee.
- **Summary**: `GROUP BY` collapses the rows into one per group.

Real questions often want **both at once**. "Each employee's salary **next to**
their department's average." "Each order **and** its share of the customer's total
spend." "Each product **and** how far it is from its category's average price." Until
now, that needed a correlated subquery (Day 38), a join to a grouped derived table
(Day 34) or a CTE (Day 41): a summary computed separately and glued back on.

A **window function** computes the summary **without collapsing the rows**. Every
row stays, and each one also sees an aggregate over a set of related rows (its
**window**). The docs put it like this: *"window functions do not cause rows to
become grouped into a single output row like non-window aggregate calls would.
Instead, the rows retain their separate identities."*

Window functions are the single most-tested topic in mid- and senior-level SQL
interviews, so Phase 6 gives them seven days. Today covers the foundation, `OVER` and
`PARTITION BY`. Tomorrow adds ranking; then comparing neighbouring rows; then
running totals.

---

## Part 1 — `OVER ()`: an aggregate that doesn't collapse

The average laptop price, the Day 19 way:

```sql
SELECT avg(price) FROM products WHERE category_id = 3;
```

→ one row, `1182.3333…`. Now try to show each laptop **with** that average:

```sql
SELECT product_name, avg(price) FROM products;
```

```
ERROR:  column "products.product_name" must appear in the GROUP BY clause or be used in an aggregate function
```

Day 20's rule: an aggregate collapses rows, so a per-row column has nowhere to go.
Add `OVER ()`:

```sql
SELECT product_name, price, round(avg(price) OVER (), 2) AS avg_all
FROM   products WHERE category_id = 3;
```

```
   product_name   |  price  | avg_all
------------------+---------+---------
 Laptop Pro 14    | 1899.00 | 1182.33
 Laptop Air 13    | 1099.00 | 1182.33
 Budget Laptop 15 |  549.00 | 1182.33
(3 rows)
```

**What happened.**

1. `WHERE` kept the three laptops.
2. `avg(price) OVER ()` computed the average over a **window**. The empty
   parentheses mean "the window is **every row of the result**".
3. Instead of collapsing the three rows into one, it **attached** the answer to each
   of them.

`OVER` is what makes it a window function. The docs: *"A window function call always
contains an `OVER` clause directly following the window function's name and
argument(s). This is what syntactically distinguishes it from a normal function or
non-window aggregate."* Every aggregate you know (`count`, `sum`, `avg`, `min`,
`max`, `string_agg`, `bool_and`, `stddev` …) can be used this way.

---

## Part 2 — `PARTITION BY`: a window per group

`OVER ()` gives one window for everything. `PARTITION BY` splits the rows into
**partitions**, and each row's window is its own partition:

```sql
SELECT product_name, category_id, price,
       round(avg(price) OVER (PARTITION BY category_id), 2) AS cat_avg,
       count(*)     OVER (PARTITION BY category_id)        AS cat_products
FROM   products
WHERE  category_id IN (3, 4, 6)
ORDER  BY category_id, price DESC;
```

```
   product_name   | category_id |  price  | cat_avg | cat_products
------------------+-------------+---------+---------+--------------
 Laptop Pro 14    |           3 | 1899.00 | 1182.33 |            3
 Laptop Air 13    |           3 | 1099.00 | 1182.33 |            3
 Budget Laptop 15 |           3 |  549.00 | 1182.33 |            3
 Smartphone X     |           4 |  999.00 |  665.67 |            3
 Smartphone Mini  |           4 |  699.00 |  665.67 |            3
 Old Phone 2020   |           4 |  299.00 |  665.67 |            3
 Coffee Maker     |           6 |  129.99 |   89.99 |            3
 Blender 500W     |           6 |   79.99 |   89.99 |            3
 Chef Knife       |           6 |   59.99 |   89.99 |            3
(9 rows)
```

Think of it as `GROUP BY category_id` that **doesn't** collapse: the same groups
and the same averages, but all nine rows are still there. The docs: *"For each row,
the window function is computed across the rows that fall into the same partition
as the current row."*

### The payoff: comparing a row with its group

The window value is just a number in the row, so you can do arithmetic with it:

```sql
SELECT product_name, category_id, price,
       price - round(avg(price) OVER (PARTITION BY category_id), 2) AS vs_cat_avg,
       round(100 * price / sum(price) OVER (PARTITION BY category_id), 1) AS pct_of_cat
FROM   products
WHERE  category_id = 9
ORDER  BY price DESC;
```

```
             product_name              | category_id | price | vs_cat_avg | pct_of_cat
---------------------------------------+-------------+-------+------------+------------
 Designing Data-Intensive Applications |           9 | 55.00 |      11.39 |       31.5
 The Pragmatic Programmer              |           9 | 45.00 |       1.39 |       25.8
 Clean Code                            |           9 | 39.50 |      -4.11 |       22.6
 SQL Performance Explained             |           9 | 34.95 |      -8.66 |       20.0
(4 rows)
```

**Difference from the group average** and **share of the group total** are the two
most common uses of `PARTITION BY`. Day 38 needed a correlated subquery per
comparison; here each is one expression.

### Several windows in one query

Each `OVER` is independent, so one `SELECT` can look at the same row in several
ways:

```sql
SELECT first_name, department, salary,
       round(avg(salary) OVER (), 2)                        AS company_avg,
       round(avg(salary) OVER (PARTITION BY department), 2) AS dept_avg,
       max(salary)       OVER (PARTITION BY department)     AS dept_max
FROM   employees
ORDER  BY department, salary DESC;
```

```
 first_name | department |  salary   | company_avg | dept_avg  | dept_max
------------+------------+-----------+-------------+-----------+-----------
 Sofia      | Management | 185000.00 |    66541.67 | 185000.00 | 185000.00
 Marcus     | Sales      |  98000.00 |    66541.67 |  61200.00 |  98000.00
 Tom        | Sales      |  62000.00 |    66541.67 |  61200.00 |  98000.00
 Lucia      | Sales      |  54000.00 |    66541.67 |  61200.00 |  98000.00
 Omar       | Sales      |  51000.00 |    66541.67 |  61200.00 |  98000.00
 Liam       | Sales      |  41000.00 |    66541.67 |  61200.00 |  98000.00
 Aiko       | Support    |  76000.00 |    66541.67 |  54000.00 |  76000.00
 Grace      | Support    |  44000.00 |    66541.67 |  54000.00 |  76000.00
 Ivan       | Support    |  42000.00 |    66541.67 |  54000.00 |  76000.00
 Priya      | Warehouse  |  71000.00 |    66541.67 |  48500.00 |  71000.00
 Chen       | Warehouse  |  38000.00 |    66541.67 |  48500.00 |  71000.00
 Fatima     | Warehouse  |  36500.00 |    66541.67 |  48500.00 |  71000.00
(12 rows)
```

### Partitioning details

- **By several columns**: `PARTITION BY customer_id, shipping_country` makes one
  partition per combination, just as `GROUP BY a, b` does.
- **By an expression**: `PARTITION BY date_trunc('month', order_date)` gives one
  partition per month.
- **`NULL` is a partition key like any other.** Rows with `NULL` form one
  partition together, just as `GROUP BY` puts `NULL`s in one group (Day 20).
  `count(*) OVER (PARTITION BY manager_id)` gives Sofia (the only `NULL` manager) a
  partition of 1.

### Aggregate-level `FILTER` works too

Day 22's `FILTER` goes **before** `OVER`:

```sql
SELECT o.order_id, o.customer_id, o.status,
       count(*) OVER (PARTITION BY o.customer_id) AS cust_orders,
       count(*) FILTER (WHERE o.status = 'delivered') OVER (PARTITION BY o.customer_id) AS cust_delivered
FROM   orders o
WHERE  o.customer_id IN (1, 4)
ORDER  BY o.customer_id, o.order_id;
```

```
 order_id | customer_id |  status   | cust_orders | cust_delivered
----------+-------------+-----------+-------------+----------------
        3 |           1 | delivered |           6 |              5
       15 |           1 | delivered |           6 |              5
       27 |           1 | delivered |           6 |              5
       40 |           1 | delivered |           6 |              5
       50 |           1 | delivered |           6 |              5
       59 |           1 | pending   |           6 |              5
        7 |           4 | delivered |           2 |              1
       35 |           4 | cancelled |           2 |              1
(8 rows)
```

---

## Part 3 — Windows over a grouped query

This is the most powerful combination, and it trips people up. A query can have
**both** `GROUP BY` and a window. The grouping happens **first**; the window then
works on the **grouped rows**.

"Revenue per category, and each category's share of the total":

```sql
SELECT k.category_name,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS revenue,
       round(100 * sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))
                 / sum(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))) OVER (), 1) AS pct
FROM   order_items oi
JOIN   products p   ON p.product_id = oi.product_id
JOIN   categories k ON k.category_id = p.category_id
GROUP  BY k.category_name
ORDER  BY revenue DESC;
```

```
 category_name | revenue  | pct
---------------+----------+------
 Laptops       | 17646.20 | 48.4
 Phones        |  6622.20 | 18.1
 Electronics   |  5058.20 | 13.9
 Furniture     |  3216.10 |  8.8
 Accessories   |  1649.66 |  4.5
 Kitchen       |  1416.84 |  3.9
 Programming   |   876.75 |  2.4
(7 rows)
```

Read `sum(sum(x)) OVER ()` from the inside out:

1. The **inner** `sum(x)` is the ordinary `GROUP BY` aggregate: one total per
   category.
2. The **outer** `sum(…) OVER ()` is a window over the 7 grouped rows: it adds the 7
   category totals.

Day 35 needed a separate one-row derived table for the total; Day 41 used a CTE.
This does it in place, and it can't drift from the parts.

The same trick with counts:

```sql
SELECT status, count(*) AS orders, sum(count(*)) OVER () AS all_orders,
       round(100.0 * count(*) / sum(count(*)) OVER (), 1) AS pct
FROM   orders GROUP BY status ORDER BY orders DESC;
```

```
  status   | orders | all_orders | pct
-----------+--------+------------+------
 delivered |     47 |         60 | 78.3
 pending   |      3 |         60 |  5.0
 shipped   |      3 |         60 |  5.0
 cancelled |      3 |         60 |  5.0
 paid      |      2 |         60 |  3.3
 returned  |      2 |         60 |  3.3
(6 rows)
```

⚠️ In a grouped query, a window can only use what the grouped rows **have**: group
keys and aggregates. `SELECT category_id, sum(price) OVER () FROM products GROUP BY
category_id` fails with `column "products.price" must appear in the GROUP BY clause
…`, because after grouping there's no single `price` per row. Write `sum(sum(price))
OVER ()`.

---

## Part 4 — Where window functions can go, and why

```sql
SELECT product_name FROM products WHERE price > avg(price) OVER (PARTITION BY category_id);
```

```
ERROR:  window functions are not allowed in WHERE
```

The same happens in `HAVING` (`window functions are not allowed in HAVING`) and
`GROUP BY` (`window functions are not allowed in GROUP BY`). The docs: *"Window
functions are permitted only in the `SELECT` list and the `ORDER BY` clause of the
query. They are forbidden elsewhere, such as in `GROUP BY`, `HAVING` and `WHERE`
clauses. This is because they logically execute after the processing of those
clauses."*

### The logical order, updated

Day 21's processing order gets one new step:

```
FROM / JOIN  →  WHERE  →  GROUP BY  →  HAVING  →  WINDOW FUNCTIONS  →  SELECT list  →  DISTINCT  →  ORDER BY  →  LIMIT / OFFSET
```

Three consequences:

**1. `WHERE` runs first, so it changes what the window sees.**

```sql
SELECT product_name, price, round(avg(price) OVER (), 2) AS avg_seen
FROM   products WHERE price > 500 ORDER BY price DESC;
```

```
   product_name   |  price  | avg_seen
------------------+---------+----------
 Laptop Pro 14    | 1899.00 |  1049.00
 Laptop Air 13    | 1099.00 |  1049.00
 Smartphone X     |  999.00 |  1049.00
 Smartphone Mini  |  699.00 |  1049.00
 Budget Laptop 15 |  549.00 |  1049.00
(5 rows)
```

The average of the five rows that survived `WHERE`, not of all 25 products.

**2. To filter *on* a window result, compute it in a CTE (or derived table) first.**
The docs: *"If there is a need to filter or group rows after the window calculations
are performed, you can use a sub-select."*

```sql
WITH p AS (
    SELECT product_name, category_id, price,
           avg(price) OVER (PARTITION BY category_id) AS cat_avg
    FROM   products
)
SELECT product_name, category_id, price, round(cat_avg, 2) AS cat_avg
FROM   p
WHERE  price > cat_avg
ORDER  BY category_id, price DESC;
```

→ 11 products, the same answer as Day 38's correlated subquery, computed with one
pass over `products` instead of one subquery per row. This "window in a CTE, filter
outside" shape is the one you'll write most in Phase 6.

**3. `ORDER BY` and `LIMIT` run after the window**, so you can sort by a window
value, and a window counts rows **before** `LIMIT` cuts them. That gives a handy
pagination trick:

```sql
SELECT order_id, order_date, count(*) OVER () AS total_matches
FROM   orders WHERE status = 'delivered'
ORDER  BY order_date DESC LIMIT 3;
```

```
 order_id | order_date | total_matches
----------+------------+---------------
       54 | 2025-02-03 |            47
       53 | 2025-01-15 |            47
       52 | 2024-12-27 |            47
(3 rows)
```

"Page 1 of results, and 47 in total": one query instead of two.

### What isn't supported

| You wrote | PostgreSQL 16 says |
|---|---|
| `count(DISTINCT customer_id) OVER ()` | `DISTINCT is not implemented for window functions` |
| `percentile_cont(0.5) WITHIN GROUP (ORDER BY price) OVER ()` | `OVER is not supported for ordered-set aggregate percentile_cont` |
| `sum(avg(price) OVER ()) OVER ()` | `window function calls cannot be nested` |

For distinct counts or medians per partition, compute them with `GROUP BY` in a
CTE and join back (Day 34).

### 👀 Peek: how it runs

```sql
EXPLAIN (COSTS OFF)
SELECT product_name, avg(price) OVER (PARTITION BY category_id) FROM products;
```

```
            QUERY PLAN
----------------------------------
 WindowAgg
   ->  Sort
         Sort Key: category_id
         ->  Seq Scan on products
(4 rows)
```

To compute per-partition values, PostgreSQL **sorts** the rows by the partition key
so each partition's rows are adjacent, then a **WindowAgg** step walks through them.
With `OVER ()` there's only one partition, so the plan is just `WindowAgg` over the
scan, with no sort. Sorting is the main cost of window functions on large tables,
which becomes important in Phase 9 (`EXPLAIN` is Day 75).

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Window function in `WHERE` / `HAVING` / `GROUP BY` | `window functions are not allowed in …` | Compute it in a CTE, filter outside |
| 2 | Forgetting that `WHERE` runs first | The window only sees the filtered rows | Filter after the window if you need the full-population value |
| 3 | `sum(price) OVER ()` in a grouped query | `must appear in the GROUP BY clause` | `sum(sum(price)) OVER ()` |
| 4 | `count(DISTINCT …) OVER` | Not implemented | Distinct counts via `GROUP BY` in a CTE, then join |
| 5 | Using a window where `GROUP BY` was wanted | Repeated rows (one per detail row) | If you want one row per group, use `GROUP BY` |
| 6 | Integer percentages | `100 * count(*) / sum(count(*)) OVER ()` truncates with integers | Use `100.0` (Day 14) |
| 7 | Adding `ORDER BY` inside `OVER` "just to sort" | It **changes** what an aggregate computes (a running total; Day 49) | Sort with the query's own `ORDER BY` |
| 8 | Expecting `LIMIT` to shrink the window | The window sees all rows before `LIMIT` | That's usually what you want (see the pagination trick) |

⚠️ Trap 7 deserves a flag now: the window definition can also take an `ORDER BY`.
For ranking functions that's essential (tomorrow), but for `sum`/`avg`/`count` it
changes the meaning from "the whole partition" to "the partition **up to this
row**". Today, keep `OVER` to `()` and `PARTITION BY`.

---

## Interview angles

- **Junior**: "What's the difference between `GROUP BY` and a window function?"
  → `GROUP BY` collapses each group to one row; a window function keeps every row
  and adds a value computed over its window.
- **Junior**: "Show each employee with their department's average salary." →
  `avg(salary) OVER (PARTITION BY department)`.
- **Mid**: "Why can't you use a window function in `WHERE`?" → Windows are
  computed after `WHERE`/`GROUP BY`/`HAVING`. Wrap the query in a CTE and filter the
  outer query.
- **Mid**: "Percent of total per category in one query." → `sum(x) /
  sum(sum(x)) OVER ()` over a grouped query.
- **Senior**: "What does a window function cost?" → Usually a sort by the
  partition (and order) keys plus one pass. It avoids re-scanning the table as a
  correlated subquery would; on large data the sort may spill to disk, and an
  index that already provides the order can remove it (Phase 9).
- **Senior (portability)**: Window functions are ANSI SQL (added in SQL:2003).
  PostgreSQL has had them since 8.4; MySQL only since 8.0; SQL Server and Oracle
  for many years. `FILTER` on window aggregates is less portable; the portable
  form is `sum(CASE WHEN … THEN 1 ELSE 0 END) OVER (…)`.

### 🏢 Reported in real interviews

- **NVIDIA** (DataLemur, "Product Line Revenue"): total revenue per product line,
  highest first. The typical follow-up is each line's share of the total. On
  `shopdb`: Part 3's category share, and problem 13's supplier share.
- **Common across data-analyst loops** (DataLemur's window-function guide lists it
  as a basic question): "explain `PARTITION BY` and how it differs from `GROUP BY`".
  Part 2's side-by-side is the answer.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| table partitioning (**not** the same as `PARTITION BY`) | Physically splitting one large table into smaller tables (e.g. one per month) that PostgreSQL treats as one. A window's `PARTITION BY` only groups rows *inside one query* and stores nothing | — (nothing to see in `shopdb`; its tables aren't partitioned) | Day 102 |

---

## Practice

> **Available:** everything from Days 1–45, plus window functions with `OVER ()`
> and `OVER (PARTITION BY …)`, and `FILTER` with `OVER`.
>
> **Not available:** `ORDER BY` inside `OVER`, ranking functions, `LAG`/`LEAD`,
> frames, the `WINDOW` clause.

### Section A — Drill (new concept only)

1. Every product with the overall average price (2 decimal places) on each row.
2. Products in categories 1 and 7, each with its category's cheapest and most
   expensive price.
3. Each employee with their department's headcount.
4. Every 2025 order, each showing how many 2025 orders there are in total.
5. Accessories (category 10): each product's price as a percentage of the sum of
   Accessories prices.
6. Support and Warehouse employees: salary minus the company average, and minus
   their department average.
7. Try "employees earning more than their department average" with the window in
   `WHERE`. Read the error, then fix it with a CTE.
8. Reviews of products 1 and 2, each with the product's average rating and review
   count.
9. Try `count(DISTINCT customer_id) OVER ()` on `reviews`. What's the error, and how
   would you get the number of distinct reviewers per product next to each review?
10. Orders of customers 4 and 12, each with the customer's order count and their
    number of cancelled-or-returned orders (use `FILTER`).
11. Order counts per status with each status's share of all orders, using
    `sum(count(*)) OVER ()`.
12. Orders shipped to Japan or Kenya, each with the number of orders shipped to the
    same country.

### Section B — Combination (with Days 01–45)

13. 🏢 Revenue per supplier and each supplier's share of total revenue, highest
    first.
14. Customer 20's orders with goods value and each order's share of her total spend.
15. Products priced above their category average: window in a CTE. Confirm the count
    matches Day 38's correlated version (11).
16. Every employee labelled `'above'`, `'below'` or `'at'` their department
    average.
17. Captured amount per payment method and share of all captured money.
18. The top 5 products by units sold, with each one's share of **all** units. Why is
    the share still computed over every product, even with `LIMIT 5`?
19. Page 2 (rows 6–10) of delivered orders, newest first, with the total number of
    delivered orders on each row.
20. Orders per month, with each month's share of **its own year's** orders.
21. Reviews rated more than 1.5 stars below their product's average rating.
22. German customers who have ordered: spend and share of Germany's total spend.
23. Every employee with a manager: their team size (people sharing their manager)
    and that team's average salary.
24. 2025 orders with goods value, the number of orders in the same month, and the
    month's total goods value.

### Section C — Recall (Days 31, 39, 43, 45)

25. (Day 45) Customers who ordered in both 2024 and 2025, using two `EXISTS`.
26. (Day 43) How many categories are below Electronics, at any depth?
27. (Day 39) The average number of orders per customer (among customers who
    ordered), with a derived table.
28. (Day 31) Orders 1–5 with the customer's first name, line count and units.

### Section D — Challenge

29. Using Part 4's processing order, predict the `avg_seen` value in Part 4's
    `WHERE price > 500` query **before** running it. Then write a version that shows
    each of those five products with the average of **all** 25 products.
30. "The highest-paid employee in each department": solve it with `max() OVER
    (PARTITION BY …)` in a CTE. Compare with Day 38's correlated approach. Which reads
    the table fewer times?
31. Why does `SELECT category_id, sum(price) OVER () FROM products GROUP BY
    category_id` fail, while `sum(sum(price)) OVER ()` works? What does each
    `sum` operate on?
32. 👀 Compare `EXPLAIN (COSTS OFF)` for `avg(price) OVER ()` and `avg(price) OVER
    (PARTITION BY category_id)`. Why does one have a `Sort` and the other not?

---

## Solutions

### Section A

**1.**
```sql
SELECT product_name, price, round(avg(price) OVER (), 2) AS avg_price
FROM   products ORDER BY price DESC;
```
→ 25 rows, each with `325.22` (8130.38 / 25).

**2.**
```sql
SELECT product_name, category_id, price,
       min(price) OVER (PARTITION BY category_id) AS cat_min,
       max(price) OVER (PARTITION BY category_id) AS cat_max
FROM products WHERE category_id IN (1, 7) ORDER BY category_id, price;
```
→ 7 rows; category 1: 89.00–429.00; category 7: 149.00–499.00.

**3.**
```sql
SELECT first_name, department, count(*) OVER (PARTITION BY department) AS headcount
FROM   employees ORDER BY department, first_name;
```
→ Management 1, Sales 5, Support 3, Warehouse 3 on each person's row.

**4.**
```sql
SELECT order_id, order_date, count(*) OVER () AS orders_2025
FROM orders WHERE order_date >= '2025-01-01' ORDER BY order_date;
```
→ 8 rows, each showing 8. `WHERE` ran first, so the window counted only 2025.

**5.**
```sql
SELECT product_name, price, round(100 * price / sum(price) OVER (), 1) AS pct_of_category
FROM products WHERE category_id = 10 ORDER BY price DESC;
```
→ Mechanical Keyboard 32.3, Webcam HD 24.7, USB-C Hub 17.9, Laptop Stand 14.3, Wireless
Mouse 10.8. The `WHERE` makes `OVER ()` the category.

**6.**
```sql
SELECT first_name, department, salary,
       salary - round(avg(salary) OVER (), 2) AS vs_company,
       salary - round(avg(salary) OVER (PARTITION BY department), 2) AS vs_dept
FROM employees WHERE department IN ('Support', 'Warehouse') ORDER BY department, salary DESC;
```
```
 first_name | department |  salary  | vs_company |  vs_dept
------------+------------+----------+------------+-----------
 Aiko       | Support    | 76000.00 |   24750.00 |  22000.00
 Grace      | Support    | 44000.00 |   -7250.00 | -10000.00
 Ivan       | Support    | 42000.00 |   -9250.00 | -12000.00
 Priya      | Warehouse  | 71000.00 |   19750.00 |  22500.00
 Chen       | Warehouse  | 38000.00 |  -13250.00 | -10500.00
 Fatima     | Warehouse  | 36500.00 |  -14750.00 | -12000.00
(6 rows)
```
⚠️ "Company average" here is 51,250, the average of these **six** people, because
`WHERE` ran before the window. For the true company average (66,541.67), compute the
window over all employees in a CTE and filter afterwards.

**7.** `ERROR:  window functions are not allowed in WHERE`. Fixed:
```sql
WITH e AS (
    SELECT first_name, department, salary, avg(salary) OVER (PARTITION BY department) AS dept_avg
    FROM employees
)
SELECT first_name, department, salary, round(dept_avg, 2) AS dept_avg FROM e
WHERE salary > dept_avg ORDER BY department;
```
→ Marcus, Tom, Aiko, Priya.

**8.**
```sql
SELECT review_id, product_id, rating,
       round(avg(rating) OVER (PARTITION BY product_id), 2) AS product_avg,
       count(*) OVER (PARTITION BY product_id) AS product_reviews
FROM reviews WHERE product_id IN (1, 2) ORDER BY product_id, review_id;
```
→ product 1: 4.25 over 4 reviews; product 2: 4.33 over 3.

**9.** `ERROR:  DISTINCT is not implemented for window functions`. Compute the
distinct counts with `GROUP BY` and join them back:
```sql
SELECT r.review_id, r.product_id, d.reviewers
FROM   reviews r
JOIN   (SELECT product_id, count(DISTINCT customer_id) AS reviewers FROM reviews GROUP BY product_id) d
       ON d.product_id = r.product_id
ORDER  BY r.review_id
LIMIT  3;
```
→ reviews 1–3, each with 4 reviewers for product 1. (In `shopdb` a customer can review
a product only once, a `UNIQUE` rule you'll meet on Day 55, so here it equals
`count(*) OVER (PARTITION BY product_id)`. In general it doesn't.)

**10.**
```sql
SELECT order_id, customer_id, status,
       count(*) OVER (PARTITION BY customer_id) AS orders,
       count(*) FILTER (WHERE status IN ('cancelled', 'returned')) OVER (PARTITION BY customer_id) AS lost
FROM orders WHERE customer_id IN (4, 12) ORDER BY customer_id, order_id;
```
→ Liu (4): 2 orders, 1 lost (order 35 cancelled); customer 12: 3 orders, 0 lost.

**11.** Part 3's status query → delivered 47 / 60 = 78.3%, and so on.

**12.**
```sql
SELECT order_id, shipping_country, count(*) OVER (PARTITION BY shipping_country) AS to_same_country
FROM orders WHERE shipping_country IN ('Japan', 'Kenya') ORDER BY 2, 1;
```
→ 6 rows, each 3.

### Section B

**13.**
```sql
SELECT s.supplier_name,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS revenue,
       round(100 * sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))
                 / sum(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))) OVER (), 1) AS pct
FROM order_items oi
JOIN products p  ON p.product_id = oi.product_id
JOIN suppliers s ON s.supplier_id = p.supplier_id
GROUP BY s.supplier_id, s.supplier_name
ORDER BY revenue DESC;
```
```
    supplier_name    | revenue  | pct
---------------------+----------+------
 TechSource Global   | 16604.40 | 45.5
 Pacific Components  | 12277.20 | 33.6
 Atlas Furniture Co  |  3216.10 |  8.8
 Quantum Peripherals |  2094.66 |  5.7
 Nordic Home Goods   |  1416.84 |  3.9
 Delhi Print House   |   876.75 |  2.4
(6 rows)
```

**14.**
```sql
SELECT o.order_id, o.order_date, round(t.goods, 2) AS goods,
       round(100 * t.goods / sum(t.goods) OVER (), 1) AS pct_of_customer
FROM orders o
JOIN (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
      FROM order_items GROUP BY order_id) t ON t.order_id = o.order_id
WHERE o.customer_id = 20 ORDER BY o.order_date;
```
→ 25: 2328.00 (48.0%), 42: 1328.10 (27.4%), 57: 1198.00 (24.7%).

**15.** Part 4's CTE query → 11 rows, the same set as Day 38.

**16.**
```sql
SELECT first_name, department, salary,
       CASE WHEN salary > avg(salary) OVER (PARTITION BY department) THEN 'above'
            WHEN salary < avg(salary) OVER (PARTITION BY department) THEN 'below'
            ELSE 'at' END AS vs_dept
FROM employees ORDER BY department, salary DESC;
```
→ 12 rows; Sofia is `'at'` (alone in her department). A window function can sit
inside any expression in the `SELECT` list, `CASE` included.

**17.**
```sql
SELECT method, round(sum(amount), 2) AS captured,
       round(100 * sum(amount) / sum(sum(amount)) OVER (), 1) AS pct
FROM payments WHERE status = 'captured' GROUP BY method ORDER BY captured DESC;
```
→ card 75.4%, bank_transfer 12.6%, paypal 8.6%, cash_on_delivery 2.6%, gift_card 0.8%,
matching Day 42's scalar-subquery version.

**18.**
```sql
SELECT p.product_name, sum(oi.quantity) AS units,
       round(100.0 * sum(oi.quantity) / sum(sum(oi.quantity)) OVER (), 1) AS pct_of_units
FROM order_items oi JOIN products p ON p.product_id = oi.product_id
GROUP BY p.product_id, p.product_name
ORDER BY units DESC, p.product_name LIMIT 5;
```
→ Wireless Mouse 13 (10.6%), then four products at 7 (5.7% each). The window runs
**before** `LIMIT`, so it saw all 22 products (123 units).

**19.**
```sql
SELECT order_id, order_date, count(*) OVER () AS total_delivered
FROM orders WHERE status = 'delivered'
ORDER BY order_date DESC, order_id DESC OFFSET 5 LIMIT 5;
```
→ orders 48, 47, 46, 45, 44, each with 47.

**20.**
```sql
SELECT to_char(date_trunc('month', order_date), 'YYYY-MM') AS month, count(*) AS orders,
       round(100.0 * count(*) / sum(count(*)) OVER (PARTITION BY EXTRACT(year FROM date_trunc('month', order_date))), 1) AS pct_of_year
FROM orders GROUP BY date_trunc('month', order_date) ORDER BY 1;
```
→ 18 rows; a 2024 month with 4 orders is 7.7% of 52, and April 2025 is 25.0% of 8. The
`PARTITION BY` expression may use only grouped values, so it's built from the
grouped `date_trunc(…)`, not from `order_date`.

**21.**
```sql
WITH r AS (
    SELECT review_id, product_id, rating, avg(rating) OVER (PARTITION BY product_id) AS product_avg
    FROM reviews
)
SELECT review_id, product_id, rating, round(product_avg, 2) AS product_avg
FROM r WHERE rating < product_avg - 1.5 ORDER BY review_id;
```
→ review 17 (Wireless Mouse, 2 stars vs 3.67).

**22.**
```sql
SELECT c.first_name, c.last_name,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS spend,
       round(100 * sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))
                 / sum(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))) OVER (PARTITION BY c.country), 1) AS pct_of_country
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
WHERE c.country = 'Germany'
GROUP BY c.customer_id, c.first_name, c.last_name, c.country
ORDER BY spend DESC;
```
→ Anna 1644.40 (78.1%), Tom 319.93 (15.2%), Lucas 139.98 (6.7%). `c.country` is in
`GROUP BY` so the window may partition by it.

**23.**
```sql
SELECT first_name, manager_id,
       count(*) OVER (PARTITION BY manager_id) AS team_size,
       round(avg(salary) OVER (PARTITION BY manager_id), 2) AS team_avg_salary
FROM employees WHERE manager_id IS NOT NULL ORDER BY manager_id, first_name;
```
→ 11 rows: Sofia's reports 3 (81,666.67), Marcus's 4 (52,000.00), Aiko's 2, Priya's 2.

**24.**
```sql
SELECT o.order_id, o.order_date, round(t.goods, 2) AS goods,
       count(*) OVER (PARTITION BY date_trunc('month', o.order_date)) AS month_orders,
       round(sum(t.goods) OVER (PARTITION BY date_trunc('month', o.order_date)), 2) AS month_goods
FROM orders o
JOIN (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
      FROM order_items GROUP BY order_id) t ON t.order_id = o.order_id
WHERE o.order_date >= '2025-01-01' ORDER BY o.order_date;
```
→ 8 rows; April shows 2 orders and 1999.00 on both of its rows.

### Section C

**25.**
```sql
SELECT c.customer_id, c.first_name FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id AND o.order_date < '2025-01-01')
  AND EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id AND o.order_date >= '2025-01-01')
ORDER BY 1;
```
→ 1, 3, 5, 6, 16, 20, the same six as Day 45's `INTERSECT`.

**26.**
```sql
WITH RECURSIVE sub(category_id) AS (
    SELECT category_id FROM categories WHERE category_name = 'Electronics'
    UNION ALL
    SELECT c.category_id FROM categories c JOIN sub s ON c.parent_category_id = s.category_id
)
SELECT count(*) - 1 AS descendants FROM sub;
```
→ 4.

**27.**
```sql
SELECT round(avg(n), 2) FROM (SELECT customer_id, count(*) AS n FROM orders GROUP BY customer_id) t;
```
→ 3.00.

**28.**
```sql
SELECT o.order_id, c.first_name, count(oi.order_item_id) AS lines, sum(oi.quantity) AS units
FROM orders o
JOIN customers c    ON c.customer_id = o.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.order_id <= 5
GROUP BY o.order_id, c.first_name ORDER BY 1;
```
→ 1 James 2/3, 2 Emily 2/2, 3 Anna 3/3, 4 Olivia 1/1, 5 Rajesh 2/2.

### Section D

**29.** `WHERE` runs before the window, so `avg_seen` is the average of the five
surviving prices: (1899 + 1099 + 999 + 699 + 549) / 5 = 1049.00. To see the all-product
average:
```sql
WITH p AS (SELECT product_name, price, avg(price) OVER () AS avg_all FROM products)
SELECT product_name, price, round(avg_all, 2) AS avg_all
FROM   p WHERE price > 500 ORDER BY price DESC;
```
→ the same five products, each with 325.22.

**30.**
```sql
WITH e AS (SELECT first_name, department, salary, max(salary) OVER (PARTITION BY department) AS top FROM employees)
SELECT department, first_name, salary FROM e WHERE salary = top ORDER BY department;
```
→ Sofia, Marcus, Aiko, Priya. The window version reads `employees` **once** (sort plus
one pass). The correlated version logically runs a subquery per row, though the
planner may transform it. Ties are kept either way.

**31.** After `GROUP BY category_id` there is one row per category, with no individual
`price` left, so `sum(price) OVER ()` has nothing to sum. `sum(sum(price)) OVER ()`
works because the **inner** `sum(price)` is the group aggregate (one number per
category), and the **outer** `sum … OVER ()` adds those seven numbers: 8130.38.

**32.** `OVER ()` has one partition containing every row, in any order, so a single
pass (`WindowAgg`) suffices. `PARTITION BY category_id` needs each category's rows
together, and PostgreSQL gets that by **sorting** on `category_id` first.

---

## Day 46 Checklist

- [ ] I can explain the difference between `GROUP BY` and a window function in one sentence
- [ ] I can use any aggregate with `OVER ()` and `OVER (PARTITION BY …)`
- [ ] I can compute "difference from group average" and "share of group total"
- [ ] **I can compute percent-of-total over a grouped query with `sum(sum(x)) OVER ()`**
- [ ] I know window functions run after `WHERE`/`GROUP BY`/`HAVING` and before `ORDER BY`/`LIMIT`
- [ ] I filter on window results with a CTE
- [ ] I know `DISTINCT`, ordered-set aggregates and nesting aren't allowed in windows
- [ ] I know adding `ORDER BY` inside `OVER` changes an aggregate (and will learn how)

---

## What's next

**Day 47 — Ranking functions.** Add `ORDER BY` inside `OVER` and you can **number**
the rows of each partition: `row_number()`, `rank()`, `dense_rank()`,
`percent_rank()` and `ntile()`. That gives the standard answer to top-N per group
(Day 44 solved it with `LATERAL`), and the classic interview question: *what's the
difference between `RANK` and `DENSE_RANK`?*
