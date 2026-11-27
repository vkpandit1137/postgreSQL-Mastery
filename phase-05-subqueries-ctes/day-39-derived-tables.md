# Day 39 — Derived Tables

> **Phase** 5 · Subqueries & CTEs
> **Level** Confident Beginner
> **Time** 90–120 minutes
> **Prerequisites** Days 01–38
> **New concepts** Any query as a table in `FROM` · filtering and grouping on computed columns · the column-alias list `AS t(a, b)` · aggregate-of-aggregate (histograms, averages of averages, medians of per-group values) · set operations inside `FROM` · derived tables with `ORDER BY … LIMIT` inside · nested derived tables · aliases: optional since PostgreSQL 16, required almost everywhere else · why a derived table can't see the outer query (and the `LATERAL` hint) · `VALUES` as a table

---

## Why this matters

On Day 34 you used a grouped query as a table for one job: pre-aggregating a
child before joining. That was a special case of a general rule: **the result of
any query is a table, and SQL lets you query it again.**

That rule removes whole classes of problems you've been working around:

- "`WHERE` can't see my `SELECT` alias" → compute it in a derived table, filter
  outside.
- "Aggregate functions can't be nested" (Day 19) → aggregate once inside, again
  outside: histograms, averages of averages, the median order value.
- "`ORDER BY` after a `UNION` can only use output columns" (Day 33) → wrap the
  union.

Meta's reported "distribution of the number of posts per user" is exactly a
two-level aggregate. By the end of today you can write it in your sleep.

---

## Part 1 — Querying a query

```sql
SELECT *
FROM   (SELECT product_name,
               price - cost                          AS margin,
               round(100 * (price - cost) / price, 1) AS margin_pct
        FROM   products) AS t
WHERE  t.margin_pct >= 50
ORDER  BY t.margin_pct DESC;
```

```
       product_name       | margin | margin_pct
--------------------------+--------+------------
 Laptop Stand             |  24.99 |       62.5
 Wireless Mouse           |  17.99 |       60.0
 USB-C Hub                |  29.99 |       60.0
 Chef Knife               |  34.99 |       58.3
 Webcam HD                |  39.00 |       56.5
 The Pragmatic Programmer |  23.00 |       51.1
 Blender 500W             |  39.99 |       50.0
 Mechanical Keyboard      |  44.99 |       50.0
(8 rows)
```

**What happened.** The inner query produces a 25-row table with three columns,
named `t`. The outer query treats `t` like any table: it can filter on
`t.margin_pct` — a column that, **inside** the inner query, was only an alias.

Remember Day 21's processing order: `WHERE` runs before `SELECT`, so it can't see
`SELECT` aliases:

```sql
SELECT product_name, price - cost AS margin FROM products WHERE margin > 400;
```

```
ERROR:  column "margin" does not exist
```

Wrapping the query moves the alias to an **earlier** stage of the outer query: the
outer `FROM` runs first and produces a table whose columns *are* those aliases.
That's the whole trick. (Tomorrow's alternative is to repeat the expression, as
you've done since Day 7; Day 41's CTE is the tidy version.)

### Naming the columns from outside

You can name a derived table's columns in its alias, which is handy when the
inner query didn't:

```sql
SELECT t.name, t.m
FROM   (SELECT product_name, price - cost FROM products) AS t(name, m)
WHERE  t.m > 400;
```

```
     name      |   m
---------------+--------
 Laptop Pro 14 | 499.00
(1 row)
```

`AS t(name, m)` renames the columns in order. Most people alias inside instead
(`price - cost AS m`); both are standard SQL.

### The alias itself

🐘 PostgreSQL 16 made the table alias optional — `SELECT count(*) FROM (SELECT 1
FROM orders);` works (→ 60). The release notes: "Allow subqueries in the `FROM`
clause to omit aliases". Before version 16, and in MySQL, SQL Server and Oracle,
the alias is **required**. Always write one: it's portable, and it's the only way
to qualify the derived table's columns.

---

## Part 2 — Aggregates of aggregates

Day 19: `max(avg(price))` → `aggregate function calls cannot be nested`. With a
derived table, aggregate in two passes.

### A histogram: the distribution of a per-entity count

"How many customers placed one order? two? three?"

```sql
SELECT orders_per_customer, count(*) AS customers
FROM   (SELECT customer_id, count(*) AS orders_per_customer
        FROM   orders
        GROUP  BY customer_id) AS t
GROUP  BY orders_per_customer
ORDER  BY 1;
```

```
 orders_per_customer | customers
---------------------+-----------
                   1 |         5
                   2 |         3
                   3 |         6
                   4 |         3
                   6 |         2
                   7 |         1
(6 rows)
```

Inner level: one row per customer, with that customer's count. Outer level: group
**those** rows by the count. The totals check: 5 + 3 + 6 + 3 + 2 + 1 = 20 ordering
customers; 5×1 + 3×2 + 6×3 + 3×4 + 2×6 + 1×7 = 60 orders ✓.

(The four customers with 0 orders are missing — they have no rows in `orders`.
A `LEFT JOIN` from `customers` inside the derived table adds a "0" bucket;
Section B does it.)

### Average of averages ≠ average

```sql
SELECT round(avg(avg_price), 2)                  AS avg_of_category_avgs,
       (SELECT round(avg(price), 2) FROM products) AS overall
FROM   (SELECT category_id, avg(price) AS avg_price
        FROM   products
        GROUP  BY category_id) AS t;
```

```
 avg_of_category_avgs | overall
----------------------+---------
               368.27 |  325.22
(1 row)
```

Different numbers, both legitimate: the first weights every **category** equally
(the three-laptop category counts as much as the five-accessory one); the second
weights every **product** equally. Day 24's lesson, now computable on purpose.
Say which you mean.

### The median order value

`percentile_cont` over per-order totals:

```sql
SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY goods) AS median_order,
       round(avg(goods), 2)                               AS mean_order
FROM   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
        FROM   order_items
        GROUP  BY order_id) AS g;
```

```
 median_order | mean_order
--------------+------------
      313.495 |     608.10
(1 row)
```

The typical order is about €313; the mean is nearly double, pulled up by laptop
orders (Day 23's mean-vs-median lesson, now at order grain).

### Two levels of grouping, two different keys

Per loyalty tier: the average and maximum number of orders **per customer**
(customers with no orders count as 0):

```sql
SELECT t.tier, round(avg(t.orders), 2) AS avg_orders, max(t.orders) AS max_orders
FROM   (SELECT c.customer_id,
               COALESCE(c.loyalty_tier, 'none') AS tier,
               count(o.order_id)                AS orders
        FROM   customers c
        LEFT JOIN orders o ON o.customer_id = c.customer_id
        GROUP  BY c.customer_id) AS t
GROUP  BY t.tier
ORDER  BY avg_orders DESC;
```

→ platinum 5.50 (max 7) … none 0.75 (max 2). The inner query groups by customer;
the outer by tier.

---

## Part 3 — What else can go in `FROM`

### Set operations

Day 33: `ORDER BY` after a `UNION` can only name output columns. Wrap it:

```sql
SELECT name
FROM   (SELECT first_name AS name FROM customers
        UNION
        SELECT first_name FROM employees) AS t
ORDER  BY length(name) DESC, name
LIMIT  3;
```

→ Michael, Carlos, Daniel. And counting a set operation's rows becomes one query:

```sql
SELECT count(*)
FROM   (SELECT country FROM customers UNION SELECT country FROM suppliers) AS t;    -- 21
```

### `ORDER BY … LIMIT` inside, then re-sort outside

```sql
SELECT *
FROM   (SELECT product_name, price FROM products ORDER BY price DESC LIMIT 3) AS top3
ORDER  BY price;
```

```
 product_name  |  price
---------------+---------
 Smartphone X  |  999.00
 Laptop Air 13 | 1099.00
 Laptop Pro 14 | 1899.00
(3 rows)
```

"Pick the top three, then show them cheapest first." The inner `ORDER BY` decides
**which** rows the `LIMIT` keeps; the outer `ORDER BY` decides how they're
displayed.

⚠️ An `ORDER BY` inside a derived table **without** a `LIMIT` has no guaranteed
effect on the outer result's order. Rows of a table have no order (Day 5). If
the final order matters, put `ORDER BY` on the outermost query.

### Derived tables inside derived tables

"The largest number of customers in any one country":

```sql
SELECT max(customers)
FROM   (SELECT country, count(*) AS customers
        FROM   customers
        GROUP  BY country) AS t;                                  -- 4
```

Derived tables nest to any depth; each level needs its own alias. Past two
levels, readability suffers — Day 41's CTEs let you name each level at the top of
the query instead of nesting.

### `VALUES`: a table typed in place

```sql
SELECT * FROM (VALUES (1, 'a'), (2, 'b')) AS v(id, label);
```

```
 id | label
----+-------
  1 | a
  2 | b
(2 rows)
```

A small literal table — useful for lookup lists, thresholds or test data. You'll
use it properly with `INSERT` on Day 59.

---

## Part 4 — What a derived table cannot see

A derived table is computed **independently** of the other tables in the `FROM`
clause. It can't refer to them:

```sql
SELECT c.first_name, t.n
FROM   customers c
JOIN   (SELECT count(*) AS n FROM orders o WHERE o.customer_id = c.customer_id) AS t ON true;
```

```
ERROR:  invalid reference to FROM-clause entry for table "c"
LINE 1: ...count(*) AS n FROM orders o WHERE o.customer_id = c.customer...
                                                             ^
DETAIL:  There is an entry for table "c", but it cannot be referenced from this part of the query.
HINT:  To reference that table, you must mark this subquery with LATERAL.
```

Read the `HINT`: PostgreSQL knows what you're trying to do. A derived table
marked **`LATERAL`** *is* allowed to refer to tables to its left, and is
evaluated once per row of them — a correlated subquery that returns a whole
table. That's Day 44. For now, the two alternatives you have:

- a **correlated scalar subquery** in `SELECT` (Day 38), if you need one value;
- a derived table **grouped by the join key**, joined on that key (Day 34), which
  is usually faster anyway.

| | Derived table | Correlated subquery |
|---|---|---|
| Can reference the outer query | no (unless `LATERAL`) | yes |
| Returns | a whole table (any rows, any columns) | one value, or true/false for `EXISTS` |
| Computed | once | logically per outer row |

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Filtering on a `SELECT` alias in the same query's `WHERE` | `column does not exist` | Wrap in a derived table (or repeat the expression) |
| 2 | Omitting the derived-table alias | Works in PG 16+, errors elsewhere | Always alias |
| 3 | Unnamed computed column inside | Named `?column?` / `count` | Alias every computed column |
| 4 | Referencing an outer table from a derived table | `invalid reference to FROM-clause entry` | `LATERAL` (Day 44), correlation, or join on a key |
| 5 | `ORDER BY` inside without `LIMIT` | No guaranteed outer order | Order the outermost query |
| 6 | Averaging averages when you meant the overall average | Different weighting | Say which one you mean |
| 7 | Histogram missing the zero bucket | Entities with no rows vanish | `LEFT JOIN` from the entity table inside |
| 8 | Deeply nested derived tables | Unreadable | CTEs (Day 41) |

---

## Interview angles

- **Junior** — "How do you filter on a column alias?" → Derived table (or CTE),
  or repeat the expression; explain why with the processing order.
- **Mid** — "Distribution of orders per customer." → Two-level aggregate; add
  the zero bucket.
- **Mid** — "Average of per-category averages vs overall average — why do they
  differ?" → Weighting.
- **Mid** — "What's the difference between a derived table and a correlated
  subquery?" → Independence vs per-row; mention `LATERAL`.
- **Senior** — "Does PostgreSQL materialise a derived table?" → Usually not: the
  planner *pulls up* simple subqueries in `FROM` and flattens them into the outer
  query, so `SELECT … FROM (SELECT … FROM t) AS x WHERE …` is planned as if
  written directly. Subqueries with aggregates, `LIMIT`, `DISTINCT`, set
  operations or window functions can't be flattened and are evaluated as a
  separate step. (Day 41 compares this with CTE materialisation; Day 78 with the
  planner.)

### 🏢 Reported in real interviews

- **Meta** (reported, Nick Singh's list) — *"Get the distribution of the number of
  posts per user"* — the histogram in Part 2, verbatim in shape.
- **Google** (reported, DataLemur, "Median Google Search Frequency") — the
  median of a per-user quantity: a derived table of per-user values, then
  `percentile_cont` over it — Part 2's median order value. (The DataLemur version
  stores the data as value/frequency pairs, which also needs `generate_series`
  to expand — Day 42.)
- **Microsoft** (reported) — *"Mean, median and mode of emails per user"* — all
  three over a derived table of per-user counts. Section B, problem 23 is the same
  shape over orders.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| planner / query plan | The part of PostgreSQL that decides *how* to run a query (which table to read first, whether to use an index, how to sort). Its decision is the **plan**; `Seq Scan`, `Sort`, `HashAggregate`, `Nested Loop` are steps in a plan. | 👀 Peek: `EXPLAIN SELECT * FROM products ORDER BY price LIMIT 5;` → a small tree `Limit → Sort → Seq Scan on products`. Read it bottom-up: read the whole table, sort it, keep 5. | Day 75 |
| CTE (`WITH`) | A named, temporary result defined at the start of a query with `WITH`, used to break big queries into readable steps. | — | Day 41 |
| window function | A calculation across related rows that keeps every row (running totals, rankings) instead of collapsing them like `GROUP BY`. | — | Day 46 |

---

## Practice

> **Available:** everything from Days 1–38, plus derived tables of any kind,
> column-alias lists and `VALUES` in `FROM`.
>
> **Not available:** `LATERAL`, CTEs, window functions.

### Section A — Drill (new concept only)

1. Customers who have been members for more than 900 days on 2025-07-07, filtering
   on a computed `days_member` column.
2. Order lines whose line total exceeds 1000, filtering on the computed total.
3. Count products by stock value band: `none` (0), `low` (under 5000), `high`.
4. The distribution of reviews per reviewed product.
5. The distribution of lines per order.
6. The average, maximum and minimum number of products per supplier.
7. The average of the department average salaries, next to the overall average.
   Explain the gap.
8. The median number of orders per ordering customer.
9. The number of distinct shipping countries, via a derived table.
10. How many customers have both reviewed and ordered, via a derived `INTERSECT`.
11. The three longest names across products and categories.
12. The three biggest unit margins, naming the columns with `AS t(name, m)`.
13. Run a derived table without an alias. Which versions of PostgreSQL accept it?
14. The five cheapest products, shown in name order.
15. Try to reference an outer table from inside a derived table. Read the full
    error, including the `HINT`.

### Section B — Combination (with Days 01–38)

16. Per country with more than one customer: customers, orders, and orders per
    customer (2 dp).
17. The month(s) with the most orders — all ties.
18. Customers per lifetime-spend band: under 500, 500–1999, 2000+.
19. The median and mean order value. Why is the mean so much higher?
20. The average value of customers' **first** orders.
21. The four employees furthest above their department's average salary.
22. Each accessory's share of accessory revenue.
23. How long customers took to place their first order, in bands (`before
    signup`, `0-30 days`, `31-365 days`, `over a year`), with counts.
24. Products with at least two reviews and an average below 4.
25. The percentage of ordering customers who ordered more than once.
26. Suppliers whose average product price exceeds the overall average.
27. Customers with no orders, using a correlated scalar subquery in a derived table
    and filtering outside.
28. The histogram of orders per customer **including** a 0 bucket.

### Section C — Recall (Days 24, 31, 35, 38)

29. (Day 38) Reviewers who have never given a five-star review.
30. (Day 37) Products cheaper than every kitchen product.
31. (Days 23, 21) Departments with more than two people, with first names in
    hire-date order.

### Section D — Challenge

32. Write the executive summary from Day 35's mini-project (Report 1) with scalar
    subqueries instead of cross-joined derived tables. Which is easier to read?
33. "The average order value of each customer's best order": the max per customer,
    then the average of those maxima.
34. Explain why `SELECT max(avg(price)) FROM products GROUP BY category_id` fails,
    and write it correctly.
35. Build a price-band lookup with `VALUES` (band name, lower bound, upper bound)
    and join products to it with a non-equi join to label every product.

---

## Solutions

### Section A

**1.**
```sql
SELECT *
FROM   (SELECT first_name, last_name, DATE '2025-07-07' - signup_date AS days_member
        FROM   customers) AS t
WHERE  t.days_member > 900
ORDER  BY t.days_member DESC;
```
→ Olivia 1055, James 950, Peter 941.

**2.**
```sql
SELECT *
FROM   (SELECT order_id, quantity * unit_price * (1 - discount_pct) AS line_total
        FROM   order_items) AS t
WHERE  t.line_total > 1000
ORDER  BY t.line_total DESC;
```
→ 12 lines.

**3.**
```sql
SELECT t.stock_value_band, count(*)
FROM   (SELECT CASE WHEN price * stock_quantity = 0    THEN 'none'
                    WHEN price * stock_quantity < 5000 THEN 'low'
                    ELSE 'high'
               END AS stock_value_band
        FROM   products) AS t
GROUP  BY 1
ORDER  BY 1;
```
→ high 11, low 10, none 4. (Day 20 could group by the `CASE` directly — both are
fine; the derived table names it once.)

**4.**
```sql
SELECT reviews_per_product, count(*) AS products
FROM   (SELECT product_id, count(*) AS reviews_per_product
        FROM   reviews GROUP BY product_id) AS t
GROUP  BY 1
ORDER  BY 1;
```
→ 1: 3, 2: 10, 3: 3, 4: 1 (17 products).

**5.**
```sql
SELECT lines, count(*) AS orders
FROM   (SELECT order_id, count(*) AS lines FROM order_items GROUP BY order_id) AS t
GROUP  BY lines
ORDER  BY lines;
```
→ 1: 21, 2: 35, 3: 2, 4: 2.

**6.**
```sql
SELECT round(avg(n), 2), max(n), min(n)
FROM   (SELECT supplier_id, count(*) AS n FROM products GROUP BY supplier_id) AS t;
```
→ 3.57, 6, 1. The minimum is the `NULL`-supplier group (the webcam) — add `WHERE
supplier_id IS NOT NULL` inside if "supplier" should mean a real one.

**7.**
```sql
SELECT round(avg(dept_avg), 2) AS avg_of_dept_avgs,
       (SELECT round(avg(salary), 2) FROM employees) AS overall
FROM   (SELECT department, avg(salary) AS dept_avg FROM employees GROUP BY department) AS t;
```
→ 87175.00 vs 66541.67. Management is one person (the CEO) and weighs a quarter
of the first figure.

**8.**
```sql
SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY n) AS median_orders
FROM   (SELECT customer_id, count(*) AS n FROM orders GROUP BY customer_id) AS t;
```
→ 3.

**9.** `SELECT count(*) FROM (SELECT DISTINCT shipping_country FROM orders) AS t;`
→ 17. (Identical to `count(DISTINCT shipping_country)` — the derived form
generalises to several columns.)

**10.**
```sql
SELECT count(*)
FROM   (SELECT customer_id FROM reviews INTERSECT SELECT customer_id FROM orders) AS t;
```
→ 16.

**11.**
```sql
SELECT name
FROM   (SELECT product_name AS name FROM products
        UNION ALL
        SELECT category_name FROM categories) AS t
ORDER  BY length(name) DESC
LIMIT  3;
```
→ Designing Data-Intensive Applications, Noise Cancelling Headphones, SQL
Performance Explained.

**12.**
```sql
SELECT t.m, t.name
FROM   (SELECT product_name, price - cost FROM products) AS t(name, m)
ORDER  BY t.m DESC
LIMIT  3;
```
→ 499.00 Laptop Pro 14, then two at 299.00 (Laptop Air 13, Smartphone X) — a tie,
so add `t.name` to the `ORDER BY` for a stable result.

**13.** `SELECT count(*) FROM (SELECT 1 FROM reviews);` → 36, in PostgreSQL 16 and
later only. Earlier versions reject it with an error saying the subquery in
`FROM` must have an alias (not reproducible on this program's PostgreSQL 16).

**14.**
```sql
SELECT *
FROM   (SELECT product_name, price FROM products ORDER BY price LIMIT 5) AS cheap
ORDER  BY product_name;
```
→ Clean Code, Laptop Stand, SQL Performance Explained, The Pragmatic Programmer,
Wireless Mouse.

**15.** Part 4's error: `invalid reference to FROM-clause entry for table "c"` with
`HINT: To reference that table, you must mark this subquery with LATERAL.`

### Section B

**16.**
```sql
SELECT t.country, t.customers, t.orders,
       round(t.orders::numeric / t.customers, 2) AS orders_per_customer
FROM   (SELECT c.country,
               count(DISTINCT c.customer_id) AS customers,
               count(o.order_id)             AS orders
        FROM   customers c
        LEFT JOIN orders o ON o.customer_id = c.customer_id
        GROUP  BY c.country) AS t
WHERE  t.customers > 1
ORDER  BY 4 DESC;
```
→ Germany 2.25, India 1.50, France 1.00. The outer `WHERE` filters on an
aggregate — something that would otherwise need `HAVING`.

**17.**
```sql
SELECT t.month, t.orders
FROM   (SELECT date_trunc('month', order_date)::date AS month, count(*) AS orders
        FROM   orders GROUP BY 1) AS t
WHERE  t.orders = (SELECT max(n)
                   FROM   (SELECT count(*) AS n FROM orders
                           GROUP  BY date_trunc('month', order_date)) AS x)
ORDER  BY 1;
```
→ 4 months with 5 orders each.

**18.**
```sql
SELECT spend_band, count(*)
FROM   (SELECT o.customer_id,
               CASE WHEN sum(g.goods) <  500 THEN '1: < 500'
                    WHEN sum(g.goods) < 2000 THEN '2: 500-1999'
                    ELSE '3: 2000+'
               END AS spend_band
        FROM   orders o
        JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
                FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
        GROUP  BY o.customer_id) AS t
GROUP  BY 1
ORDER  BY 1;
```
→ 5, 8, 7. Three levels: lines → orders → customers → bands.

**19.** Part 2 → median 313.495, mean 608.10. A few high-value laptop orders
(1854, 2018, 2328, 2398) drag the mean up; half of all orders are under €314.

**20.**
```sql
SELECT round(avg(g.goods), 2)
FROM   (SELECT o.customer_id, min(o.order_date) AS first_date
        FROM   orders o GROUP BY o.customer_id) AS f
JOIN   orders o ON o.customer_id = f.customer_id AND o.order_date = f.first_date
JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
        FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id;
```
→ 672.22. The first derived table finds each customer's first date; joining back
on **two** columns (customer and date) finds the order itself. (Day 38's
correlated `min` is the other way.)

**21.**
```sql
SELECT e.first_name, e.department, e.salary,
       round(d.avg_salary, 2)            AS dept_avg,
       round(e.salary - d.avg_salary, 2) AS diff
FROM   employees e
JOIN   (SELECT department, avg(salary) AS avg_salary
        FROM   employees GROUP BY department) AS d ON d.department = e.department
ORDER  BY diff DESC
LIMIT  4;
```
→ Marcus 36800, Priya 22500, Aiko 22000, Tom 800.

**22.**
```sql
SELECT t.product_name, round(t.revenue, 2) AS revenue,
       round(100.0 * t.revenue / c.cat_rev, 1) AS pct
FROM   (SELECT p.category_id, p.product_name,
               sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS revenue
        FROM   products p JOIN order_items oi ON oi.product_id = p.product_id
        GROUP  BY p.product_id) AS t
JOIN   (SELECT p.category_id,
               sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS cat_rev
        FROM   products p JOIN order_items oi ON oi.product_id = p.product_id
        GROUP  BY p.category_id) AS c ON c.category_id = t.category_id
WHERE  t.category_id = 10
ORDER  BY pct DESC;
```
→ Mechanical Keyboard 38.2, Wireless Mouse 23.6, USB-C Hub 21.2, Laptop Stand
17.0. (Webcam HD never sold.)

**23.**
```sql
SELECT days_to_first, count(*)
FROM   (SELECT c.customer_id,
               CASE WHEN min(o.order_date) - c.signup_date < 0   THEN 'before signup'
                    WHEN min(o.order_date) - c.signup_date <= 30 THEN '0-30 days'
                    WHEN min(o.order_date) - c.signup_date <= 365 THEN '31-365 days'
                    ELSE 'over a year'
               END AS days_to_first
        FROM   customers c
        JOIN   orders o ON o.customer_id = c.customer_id
        GROUP  BY c.customer_id) AS t
GROUP  BY 1
ORDER  BY 2 DESC;
```
→ 31–365 days 9, 0–30 days 6, over a year 4, before signup 1 (Fatima again).

**24.**
```sql
SELECT t.product_name, t.reviews, t.avg_rating
FROM   (SELECT p.product_name, count(r.review_id) AS reviews, round(avg(r.rating), 2) AS avg_rating
        FROM   products p JOIN reviews r ON r.product_id = p.product_id
        GROUP  BY p.product_id) AS t
WHERE  t.reviews >= 2 AND t.avg_rating < 4
ORDER  BY 3;
```
→ 5 products, Budget Laptop 15 (2.50) worst.

**25.**
```sql
SELECT round(100.0 * count(*) FILTER (WHERE n > 1) / count(*), 1) AS pct_repeat
FROM   (SELECT customer_id, count(*) AS n FROM orders GROUP BY customer_id) AS t;
```
→ 75.0.

**26.**
```sql
SELECT s.supplier_name, t.products, t.avg_price
FROM   suppliers s
JOIN   (SELECT supplier_id, count(*) AS products, round(avg(price), 2) AS avg_price
        FROM   products GROUP BY supplier_id) AS t ON t.supplier_id = s.supplier_id
WHERE  t.avg_price > (SELECT avg(price) FROM products)
ORDER  BY 3 DESC;
```
→ TechSource Global, Pacific Components.

**27.**
```sql
SELECT x.first_name, x.orders
FROM   (SELECT c.first_name,
               (SELECT count(*) FROM orders o WHERE o.customer_id = c.customer_id) AS orders
        FROM   customers c) AS x
WHERE  x.orders = 0
ORDER  BY 1;
```
→ Arjun, Daniel, Hannah, Nina. The correlated subquery lives **inside** the derived
table, where `c` is in scope; the outer query filters its result.

**28.**
```sql
SELECT orders_per_customer, count(*) AS customers
FROM   (SELECT c.customer_id, count(o.order_id) AS orders_per_customer
        FROM   customers c
        LEFT JOIN orders o ON o.customer_id = c.customer_id
        GROUP  BY c.customer_id) AS t
GROUP  BY 1
ORDER  BY 1;
```
→ 0: 4, then as in Part 2. 24 customers in total.

### Section C

**29.**
```sql
SELECT c.first_name
FROM   customers c
WHERE  EXISTS     (SELECT 1 FROM reviews r WHERE r.customer_id = c.customer_id)
  AND  NOT EXISTS (SELECT 1 FROM reviews r WHERE r.customer_id = c.customer_id AND r.rating = 5)
ORDER  BY 1;
```
→ 8 reviewers.

**30.**
```sql
SELECT product_name, price
FROM   products
WHERE  price < ALL (SELECT price FROM products WHERE category_id = 6)
ORDER  BY 2;
```
→ 7 products under 59.99.

**31.**
```sql
SELECT department, string_agg(first_name, ', ' ORDER BY hire_date)
FROM   employees
GROUP  BY department
HAVING count(*) > 2
ORDER  BY 1;
```
→ Sales, Support, Warehouse.

### Section D

**32.**
```sql
SELECT (SELECT count(*) FROM customers)                               AS customers,
       (SELECT count(DISTINCT customer_id) FROM orders)               AS ordering_customers,
       (SELECT count(*) FROM orders)                                  AS orders,
       (SELECT count(*) FROM orders WHERE status = 'delivered')       AS delivered,
       (SELECT round(sum(quantity * unit_price * (1 - discount_pct)), 2) FROM order_items) AS goods_booked,
       (SELECT sum(amount) FROM payments WHERE status = 'captured')   AS captured,
       (SELECT sum(amount) FROM payments WHERE status = 'refunded')   AS refunded;
```
→ `24 | 20 | 60 | 47 | 36485.95 | 34326.38 | 710.74`. Each column reads its own
table, so there's no fan-out risk at all — and no `count(DISTINCT)` trick was
needed for customers. Most people find this easier to read; the derived-table
version scans `payments` once instead of twice.

**33.**
```sql
SELECT round(avg(best), 2)
FROM   (SELECT o.customer_id, max(g.goods) AS best
        FROM   orders o
        JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
                FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
        GROUP  BY o.customer_id) AS t;
```
→ 934.10. Three levels of aggregation: `sum` per order, `max` per customer, `avg` overall.

**34.** Aggregates can't take aggregates as arguments within one query level
(`aggregate function calls cannot be nested`). Split the levels:
```sql
SELECT max(avg_price)
FROM   (SELECT category_id, avg(price) AS avg_price FROM products GROUP BY category_id) AS t;
```
→ 1182.3333… (Laptops).

**35.**
```sql
SELECT p.product_name, p.price, b.band
FROM   products p
JOIN   (VALUES ('budget', 0, 100), ('mid', 100, 500), ('premium', 500, 100000))
         AS b(band, lo, hi)
       ON p.price >= b.lo AND p.price < b.hi
ORDER  BY p.price;
```
→ 25 rows, each with a band. A lookup table typed in place, joined on a range
(Day 32's non-equi join) — the half-open bounds guarantee each price lands in
exactly one band.

---

## Day 39 Checklist

- [ ] I can put any query in `FROM`, alias it, and query its columns
- [ ] I use a derived table to filter or group on a computed column
- [ ] I can name columns with `AS t(a, b)`
- [ ] **I can aggregate an aggregate** — histograms, averages of averages, medians
      of per-group values
- [ ] I know averaging averages changes the weighting
- [ ] I can wrap a set operation to sort or count it
- [ ] I know an inner `ORDER BY` only matters together with `LIMIT`
- [ ] I always alias, and I know it's optional only in PostgreSQL 16+
- [ ] I know a derived table can't see the outer query, and that `LATERAL` is the
      exception

---

## What's next

**Day 40 — ✅ Checkpoint 7.** No new material: seventy problems on scalar
subqueries, `IN`/`ANY`/`ALL`, `EXISTS` and correlation, and derived tables — plus
the joins and aggregates they sit on.
