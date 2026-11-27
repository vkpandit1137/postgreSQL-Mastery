# Day 34 — Joins Plus Aggregation

> **Phase** 4 · Joins & Set Operations
> **Level** Confident Beginner
> **Time** 120–150 minutes
> **Prerequisites** Days 01–33
> **New concepts** The aggregate-before-join pattern · a grouped query used as a table in `FROM` (a *derived table* — first look) · aliasing a derived table and its columns · joining several pre-aggregated children without fan-out · `LEFT JOIN` + `COALESCE` over aggregates · `WHERE` vs `HAVING` across joins · averages at the right grain · percent-of-total with a one-row aggregate and `CROSS JOIN` · reconciling two child tables

---

## Why this matters

Three times now you've watched a join inflate a number:

- Day 30: shipping summed at line grain — 602.58 instead of 354.36.
- Day 30: orders and reviews joined to customers — Anna "had" 24 of each.
- Day 30: payments joined next to order lines — 60,504.92 "paid" instead of
  34,326.38.

`count(DISTINCT …)` patched the counts and nothing else. Today you learn the fix
that real analysts use every day: **reduce each table to the grain you need
*first*, then join the reduced results**. One-to-one joins can't fan out.

This is the day Phase 4 has been building toward. Joins, `GROUP BY`, `HAVING`,
`CASE`, `FILTER`, `COALESCE` and date functions all appear together — because
that's what real reporting queries look like — and Meta, Microsoft and Apple have
all asked questions that are exactly this shape.

---

## Part 1 — A grouped query can be used as a table

You already know this query well:

```sql
SELECT customer_id, count(*) AS orders
FROM   orders
GROUP  BY customer_id;
```

Its result is a small table: one row per ordering customer, two columns. SQL
lets you put that query — in parentheses, with a name — anywhere a table can go,
including in a join:

```sql
SELECT c.customer_id, c.first_name, oc.orders
FROM   customers c
JOIN   (SELECT customer_id, count(*) AS orders
        FROM   orders
        GROUP  BY customer_id) AS oc
       ON oc.customer_id = c.customer_id
ORDER  BY oc.orders DESC, c.customer_id
LIMIT  5;
```

```
 customer_id | first_name | orders
-------------+------------+--------
           3 | Emily      |      7
           1 | Anna       |      6
           6 | James      |      6
           5 | Sofia      |      4
          10 | Olivia     |      4
(5 rows)
```

**What happened.**

1. PostgreSQL runs the inner query and gets a 20-row result: `(customer_id,
   orders)`, one row per customer who has ordered.
2. It gives that result the name `oc` (for "order counts").
3. It joins `customers` to `oc` exactly as if `oc` were a real table with the
   columns `customer_id` and `orders`.

A query used like this is called a **derived table** (or a subquery in `FROM`).
Today you'll use it for one job — pre-aggregating a child table. Day 39 covers
derived tables in full.

**The rules for today:**

- The inner query goes in **parentheses**.
- Give it a short **alias** after the closing parenthesis (`AS oc`). The outer
  query refers to its columns through that alias: `oc.orders`.
- **Name every computed column** inside it (`count(*) AS orders`). Without a
  name, the column is called `count`, and `oc.count` is an unhelpful thing to
  read.

🐘 **The alias became optional in PostgreSQL 16** — the release notes: "Allow
subqueries in the `FROM` clause to omit aliases". Older PostgreSQL versions,
MySQL, SQL Server and Oracle all require it, and without one you can't qualify
the derived table's columns. Always write it.

**Grain check.** `oc` has exactly **one row per customer**. So `customers JOIN
oc` is one-to-one: each customer matches at most one `oc` row. No join in this
query can multiply anything. That's the whole trick.

---

## Part 2 — Two children, no explosion

Day 30's broken query joined `orders` and `reviews` to `customers` side by side,
producing orders × reviews rows per customer. Now aggregate each child to
**one row per customer** first, and join those:

```sql
SELECT c.customer_id, c.first_name,
       COALESCE(oc.orders, 0)  AS orders,
       COALESCE(rc.reviews, 0) AS reviews
FROM   customers c
LEFT JOIN (SELECT customer_id, count(*) AS orders
           FROM   orders
           GROUP  BY customer_id) AS oc ON oc.customer_id = c.customer_id
LEFT JOIN (SELECT customer_id, count(*) AS reviews
           FROM   reviews
           GROUP  BY customer_id) AS rc ON rc.customer_id = c.customer_id
WHERE  c.customer_id IN (1, 3, 7, 13)
ORDER  BY c.customer_id;
```

```
 customer_id | first_name | orders | reviews
-------------+------------+--------+---------
           1 | Anna       |      6 |       4
           3 | Emily      |      7 |       5
           7 | Marie      |      1 |       0
          13 | Daniel     |      0 |       0
(4 rows)
```

Correct — and with no `DISTINCT` anywhere. Look at the grains:

```
customers  (1 row per customer)
  ├─ oc    (1 row per customer)   ← one-to-one
  └─ rc    (1 row per customer)   ← one-to-one
```

Every join is one-to-one (or one-to-zero), so each customer produces exactly one
row. There's nothing to multiply.

Two details that matter:

- **`LEFT JOIN`**, because Marie has no reviews and Daniel has no orders — they
  have no row in `rc` / `oc`, and an inner join would drop them.
- **`COALESCE(…, 0)`**, because a customer with no row in `oc` gets `NULL` for
  `oc.orders`. Here, unlike an average, "no orders" genuinely *is* zero orders.

> **The aggregate-before-join pattern:**
> 1. Decide the grain of the final report ("one row per customer").
> 2. Reduce every child table to that grain in its own derived table.
> 3. Join the reduced tables to the parent — one-to-one, so nothing fans out.
> 4. `LEFT JOIN` + `COALESCE` for parents that may have no children.

---

## Part 3 — Goods versus payments, correctly

Day 30's challenge: what was bought (from `order_items`) next to what was paid
(from `payments`), per order. Both are children of `orders`. Reduce each to one
row per order:

```sql
SELECT o.order_id, g.goods, p.paid
FROM   orders o
JOIN   (SELECT order_id,
               round(sum(quantity * unit_price * (1 - discount_pct)), 2) AS goods
        FROM   order_items
        GROUP  BY order_id) AS g ON g.order_id = o.order_id
LEFT JOIN (SELECT order_id, sum(amount) AS paid
           FROM   payments
           WHERE  status = 'captured'
           GROUP  BY order_id) AS p ON p.order_id = o.order_id
WHERE  o.order_id IN (3, 8, 30)
ORDER  BY o.order_id;
```

```
 order_id | goods  |  paid
----------+--------+--------
        3 | 119.45 | 124.44
        8 | 199.00 | 204.49
       30 | 209.96 | 214.95
(3 rows)
```

Day 30 reported 373.32 and 859.80 paid for orders 3 and 30 — money that never
existed. Now each payment is counted once. The difference between `goods` and
`paid` is exactly the shipping cost (4.99 each here).

The `WHERE status = 'captured'` sits **inside** the payments derived table: it
decides which payments are summed, before anything is joined. That's the
derived-table equivalent of putting a condition in a left join's `ON` (Day 28).

### A reconciliation report

Now the full check — every order where "goods + shipping" doesn't equal "captured
payments":

```sql
SELECT o.order_id, o.status,
       round(g.goods + o.shipping_cost, 2) AS due,
       COALESCE(p.paid, 0)                AS paid
FROM   orders o
JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
        FROM   order_items
        GROUP  BY order_id) AS g ON g.order_id = o.order_id
LEFT JOIN (SELECT order_id, sum(amount) AS paid
           FROM   payments
           WHERE  status = 'captured'
           GROUP  BY order_id) AS p ON p.order_id = o.order_id
WHERE  round(g.goods + o.shipping_cost, 2) <> COALESCE(p.paid, 0)
ORDER  BY o.order_id;
```

```
 order_id |  status   |   due   | paid
----------+-----------+---------+------
        4 | cancelled |  258.99 |    0
       14 | cancelled |  710.99 |    0
       35 | cancelled | 1106.99 |    0
       58 | pending   |   59.99 |    0
       59 | pending   |  253.99 |    0
       60 | pending   |  122.98 |    0
(6 rows)
```

Only the six unpaid orders differ. Every one of the other 54 orders was paid
**to the cent**. That's a strong statement about data quality, and this query is
how you'd monitor it: schedule it, and alert when a row appears that isn't a
cancelled or pending order.

---

## Part 4 — Mixing grains in one report

"Per customer: goods bought and shipping paid." Goods live at line grain;
shipping lives at order grain. Joining lines directly repeats shipping:

```sql
SELECT c.customer_id, c.first_name,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS goods,
       sum(o.shipping_cost) AS shipping
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
GROUP  BY c.customer_id
ORDER  BY goods DESC
LIMIT  5;
```

```
 customer_id | first_name |  goods  | shipping
-------------+------------+---------+----------
           3 | Emily      | 5624.98 |     0.00
          20 | Fatima     | 4854.10 |    50.00
           6 | James      | 4494.21 |    34.93
          19 | Michael    | 3612.39 |    41.93
          10 | Olivia     | 3193.10 |    39.96
(5 rows)
```

`goods` is right (each line counted once). `shipping` is wrong for everyone but
Emily — whose shipping was always free, and zero times anything is zero.

The fix: bring the **lines up to order grain first**, so the join from orders is
one-to-one:

```sql
SELECT c.customer_id, c.first_name,
       round(sum(g.goods), 2) AS goods,
       sum(o.shipping_cost)   AS shipping
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id
JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
        FROM   order_items
        GROUP  BY order_id) AS g ON g.order_id = o.order_id
GROUP  BY c.customer_id
ORDER  BY goods DESC
LIMIT  5;
```

```
 customer_id | first_name |  goods  | shipping
-------------+------------+---------+----------
           3 | Emily      | 5624.98 |     0.00
          20 | Fatima     | 4854.10 |    30.00
           6 | James      | 4494.21 |    24.95
          19 | Michael    | 3612.39 |    17.97
          10 | Olivia     | 3193.10 |    29.97
(5 rows)
```

Now the chain is `customers` (1) → `orders` (many) → `g` (1 per order). The
grain is **one row per order**, the natural grain of `shipping_cost`, so both
sums are right. You don't always have to pre-aggregate *everything* — only the
tables that are finer-grained than the columns you're summing.

### Averages need the right grain too

"Average order value in Germany." Averaging line totals gives the average
**line**:

```sql
SELECT c.country,
       round(avg(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS avg_line
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
WHERE  o.status NOT IN ('cancelled', 'returned')
  AND  c.country = 'Germany'
GROUP  BY c.country;                                          -- 110.75
```

Averaging per-order totals gives the average **order**:

```sql
SELECT c.country, round(avg(g.goods), 2) AS avg_order
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id
JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
        FROM   order_items
        GROUP  BY order_id) AS g ON g.order_id = o.order_id
WHERE  o.status NOT IN ('cancelled', 'returned')
  AND  c.country = 'Germany'
GROUP  BY c.country;                                          -- 233.81
```

Neither query errors; they answer different questions, and the difference is
more than 2×. Day 30 did the same thing with `sum(...) / count(DISTINCT
o.order_id)`; pre-aggregating makes it a plain `avg`.

---

## Part 5 — Percent of total

On Day 24 you hard-coded the company payroll (798500) to compute each
department's share, and noted it would silently go wrong. A derived table that
returns **one row** — the total — fixes that, attached to every row with a
`CROSS JOIN` (Day 32):

```sql
SELECT e.department,
       sum(e.salary)                              AS payroll,
       round(100.0 * sum(e.salary) / t.total, 1)  AS pct
FROM   employees e
CROSS JOIN (SELECT sum(salary) AS total FROM employees) AS t
GROUP  BY e.department, t.total
ORDER  BY payroll DESC;
```

```
 department |  payroll  | pct
------------+-----------+------
 Sales      | 306000.00 | 38.3
 Management | 185000.00 | 23.2
 Support    | 162000.00 | 20.3
 Warehouse  | 145500.00 | 18.2
(4 rows)
```

- `t` has one row and one column, so `CROSS JOIN t` just adds a `total` column
  to every employee row — the row count doesn't change.
- `t.total` must appear in `GROUP BY` (or inside an aggregate) because it's a
  column of the grouped rows. Since it's the same on every row, grouping by it
  changes nothing.

The same shape for revenue share by category:

```sql
SELECT cat.category_name,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS revenue,
       round(100.0 * sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) / t.total, 1) AS pct_of_revenue
FROM   order_items oi
JOIN   products p     ON p.product_id    = oi.product_id
JOIN   categories cat ON cat.category_id = p.category_id
CROSS JOIN (SELECT sum(quantity * unit_price * (1 - discount_pct)) AS total
            FROM   order_items) AS t
GROUP  BY cat.category_name, t.total
ORDER  BY revenue DESC;
```

```
 category_name | revenue  | pct_of_revenue
---------------+----------+----------------
 Laptops       | 17646.20 |           48.4
 Phones        |  6622.20 |           18.1
 Electronics   |  5058.20 |           13.9
 Furniture     |  3216.10 |            8.8
 Accessories   |  1649.66 |            4.5
 Kitchen       |  1416.84 |            3.9
 Programming   |   876.75 |            2.4
(7 rows)
```

Laptops are almost half the revenue from three products. (On Day 46 a window
function computes the total in the same pass, with no second scan. Until then,
this is the correct way.)

---

## Part 6 — `WHERE` and `HAVING` across joins

With several tables and a `GROUP BY`, each filter still belongs where Day 21 put
it:

- **`WHERE`** — conditions on individual rows of any joined table, evaluated
  **before** grouping.
- **`HAVING`** — conditions on the groups' aggregates, **after** grouping.

"Customers with at least three delivered orders worth more than 2000 in total":

```sql
SELECT c.customer_id, c.first_name,
       count(*)                AS delivered,
       round(sum(g.goods), 2)  AS goods
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id
JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
        FROM   order_items
        GROUP  BY order_id) AS g ON g.order_id = o.order_id
WHERE  o.status = 'delivered'
GROUP  BY c.customer_id
HAVING count(*) >= 3 AND sum(g.goods) > 2000
ORDER  BY goods DESC;
```

```
 customer_id | first_name | delivered |  goods
-------------+------------+-----------+---------
           3 | Emily      |         6 | 5564.99
          19 | Michael    |         4 | 3612.39
          10 | Olivia     |         3 | 2944.10
           6 | James      |         5 | 2595.21
           9 | Yuki       |         3 | 2104.99
(5 rows)
```

`count(*)` counts **orders** here, safely, because after joining `g` the grain is
one row per order. On the raw line-grain join it would have counted lines — the
most common way a "number of orders" filter is quietly wrong.

And there's now a **third** place a filter can go: inside a derived table
(`WHERE status = 'captured'` in Part 3). Condition on a child table's rows *before*
it's aggregated → inside its derived table. Condition on the joined rows → `WHERE`.
Condition on the final groups → `HAVING`.

---

## Part 7 — Derived tables on both sides

Nothing requires a "real" table on either side of the join. Orders shipped to
each country next to customers living there — both sides aggregated by country,
then joined:

```sql
SELECT oc.shipping_country, oc.orders, cc.customers
FROM   (SELECT shipping_country, count(*) AS orders
        FROM   orders GROUP BY shipping_country) AS oc
JOIN   (SELECT country, count(*) AS customers
        FROM   customers GROUP BY country) AS cc
       ON cc.country = oc.shipping_country
ORDER  BY oc.orders DESC
LIMIT  4;
```

```
 shipping_country | orders | customers
------------------+--------+-----------
 Germany          |      9 |         4
 USA              |      7 |         1
 UK               |      6 |         1
 Italy            |      4 |         1
(4 rows)
```

Compare Day 27's many-to-many join on country, which returned 92 meaningless
rows. Aggregating each side to one row per country first turns it into a clean
one-to-one join.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Joining raw children, then aggregating | Fan-out inflates every sum | Aggregate each child to the report's grain first |
| 2 | Using `count(DISTINCT)` as the permanent fix | Counts right, sums still wrong, wasted work | Pre-aggregate |
| 3 | Inner join to a pre-aggregated child | Parents with no children vanish | `LEFT JOIN` |
| 4 | Forgetting `COALESCE` after the left join | `NULL` instead of 0 for counts and sums | `COALESCE(x, 0)` — but not for averages |
| 5 | Unnamed aggregate in a derived table | Column called `count`/`sum` | Always alias computed columns |
| 6 | No alias on the derived table | Works in PG 16+, errors elsewhere | Always alias it |
| 7 | `avg` at the wrong grain | Average line instead of average order | Aggregate to the grain first, then `avg` |
| 8 | Child filter in the outer `WHERE` after a left join | Collapses to an inner join (Day 28) | Put it inside the derived table |
| 9 | `count(*)` "orders" at line grain | Counts lines | Pre-aggregate lines to orders |
| 10 | Hard-coding a total for percentages | Wrong the moment data changes | `CROSS JOIN` a one-row aggregate |

---

## Interview angles

- **Junior** — "Revenue per customer name." → Join `customers` → `orders` →
  `order_items`, group by the customer key. (Safe: only one child table is
  summed.)
- **Mid** — "Orders **and** reviews per customer." → Aggregate each child
  separately, left-join both to customers, `COALESCE` to zero. Explain what goes
  wrong otherwise.
- **Mid** — "Why is my average order value lower than finance's number?" → You
  averaged line totals, not order totals; the grain is wrong.
- **Mid** — "Show each category's share of revenue." → A one-row total derived
  table cross-joined in (today), or a window function (Day 46).
- **Senior** — "`count(DISTINCT)` vs pre-aggregation — which is faster?" →
  Pre-aggregation joins far fewer rows; `count(DISTINCT)` must build the full
  fanned-out join first and then de-duplicate (sort or hash) per group, which is
  memory-hungry at scale. It also can't fix sums. (On Day 77 you'll see the plans.)
- **Senior** — "How would you guarantee a reporting query doesn't double count?" →
  State the grain, pre-aggregate children to it, prefer one-to-one joins, and
  reconcile totals against the source tables in a test.

### 🏢 Reported in real interviews

- **Meta** (reported) — *"Average number of shares per post for each user,
  counting posts with zero shares."* Aggregate shares to one row per post, left
  join to posts, `COALESCE` to 0, then average. Recast — average reviews per
  product including unreviewed products:
  ```sql
  SELECT round(avg(COALESCE(rc.reviews, 0)), 2) AS avg_reviews_per_product
  FROM   products p
  LEFT JOIN (SELECT product_id, count(*) AS reviews
             FROM   reviews
             GROUP  BY product_id) AS rc ON rc.product_id = p.product_id;   -- 1.44
  ```
  Same answer as Day 28's version, but now a plain `avg` at product grain.
- **Microsoft** (reported) — *"Total production cost by region for one month,
  across three tables."* Revenue by supplier with every supplier listed:
  ```sql
  SELECT s.supplier_name, COALESCE(pr.revenue, 0) AS revenue
  FROM   suppliers s
  LEFT JOIN (SELECT p.supplier_id,
                    round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS revenue
             FROM   order_items oi
             JOIN   products p ON p.product_id = oi.product_id
             GROUP  BY p.supplier_id) AS pr ON pr.supplier_id = s.supplier_id
  ORDER  BY revenue DESC;
  ```
  → TechSource Global 16604.40 first. A derived table can contain joins of its own.
- **Apple** (reported) — *"Trade-in payouts per store"* (join + aggregate) and
  *"users with multiple device types whose total storage exceeds 50 GB"* — join,
  `GROUP BY`, `HAVING count(DISTINCT device_type) > 1 AND sum(storage) > 50`. Part
  6's query is the same shape.
- **Amazon** (reported) — *"The top two highest-grossing products in each
  category for one year."* Today you can compute gross per product per category;
  keeping **two per category** needs a ranking function (Day 47). Recognise where
  one tool ends and the next begins.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| window function | A calculation across related rows that keeps every row (running totals, rankings) instead of collapsing them like `GROUP BY`. | — | Day 46 |

---

## Practice

> **Available:** everything from Days 1–33, plus grouped queries as derived
> tables in `FROM`/`JOIN`, and `CROSS JOIN` with a one-row aggregate.
>
> **Not available:** subqueries anywhere other than `FROM`/`JOIN`, CTEs, window
> functions.

### Section A — Drill (new concept only)

1. The five customers with the most orders, joining `customers` to a derived
   table of order counts.
2. Electronics (category 1) products with review count (0 if none) and mean
   rating.
3. Anna Muller's (customer 1) orders with line count and goods value per order.
4. Laptops with units sold and number of reviews, correctly, in one query.
5. Every employee with their number of orders (0 if none), via a derived table.
6. Per supplier name: product count and average price, via a derived table.
7. Every category with its product count, including zeros, via a derived table.
8. Returned orders with goods, captured amount and refunded amount.
9. How many rows does `SELECT order_id FROM order_items GROUP BY order_id`
   return? Check by wrapping it and counting.
10. The average number of lines per order, as the `avg` of a derived table.
11. The largest number of orders any one customer has placed, as the `max` of a
    derived table.
12. Each department's payroll and share of total payroll.
13. The four countries with most customers, with their share of all customers.
14. Products priced above the overall average price, with how far above.
15. Captured payment amount per method with its percentage of all captured money.
16. For German customers: goods and shipping per customer, both correct.
17. Run a derived table **without** an alias. Does it work? Why should you add one
    anyway?

### Section B — Combination (with Days 01–33)

18. Average order value per loyalty tier (goods only, all orders).
19. Per quarter: orders, goods and shipping, all correct.
20. Revenue per category with percentage of total revenue.
21. Customers with at least three delivered orders worth over 2000 in total.
22. Per Sales employee: orders, revenue, and revenue per order (blank for no
    orders).
23. Every supplier with total revenue, 0 if none.
24. Orders whose captured payments don't equal goods + shipping. Explain the
    result.
25. The five customers whose reviews earned the most helpful votes, with review
    counts, including customers with no reviews as 0.
26. Countries with more than one customer: customers and orders.
27. The five products with the lowest ratio of stock to units sold.
28. The three customers with the most reviews per order.
29. Per category: products, reviews, and reviews per product.
30. Per manager: direct reports and the total orders taken by the team.
31. The three largest single baskets (goods per order) with the customer's name.
32. A histogram: how many customers have 0, 1–2, 3–4 and 5+ orders.
33. The distribution of review ratings with each rating's percentage.
34. The percentage of orders that have two or more lines.

### Section C — Recall (Days 16, 22, 23, 29, 32, 33)

35. (Day 32) Pairs of employees in the same department with the same manager.
36. (Day 33) Customers with a delivered order who have never written a review,
    with `EXCEPT`.
37. (Day 29) Gold and platinum customers with no order in 2025.
38. (Day 22) Categories with no product priced over 100.
39. (Day 23) Mean, median and maximum helpful votes per review.
40. (Day 16) Signups per year, with the year as text from `to_char`.

### Section D — Challenge

41. One row per customer with: orders, goods bought, shipping paid, captured
    payments, refunds and reviews — six measures from five tables, every one
    correct. Check the totals of each column against the source tables.
42. Explain why Part 4's corrected query didn't need a derived table for
    `orders`, only for `order_items`.
43. Write "each product's share of its **own category's** revenue". Hint: you
    need a derived table of category totals, joined on category.
44. A colleague computes average order value as `avg(line_total)` over the
    line-grain join, gets 347.49, and reports it to the CFO. Compute the correct
    figure and write one sentence explaining the difference to the CFO.

---

## Solutions

### Section A

**1.**
```sql
SELECT c.first_name, c.last_name, oc.orders
FROM   customers c
JOIN   (SELECT customer_id, count(*) AS orders
        FROM   orders GROUP BY customer_id) AS oc ON oc.customer_id = c.customer_id
ORDER  BY oc.orders DESC, c.customer_id
LIMIT  5;
```
→ Emily 7, Anna 6, James 6, Sofia 4, Olivia 4.

**2.**
```sql
SELECT p.product_name, COALESCE(rc.reviews, 0) AS reviews, rc.avg_rating
FROM   products p
LEFT JOIN (SELECT product_id, count(*) AS reviews, round(avg(rating), 2) AS avg_rating
           FROM   reviews GROUP BY product_id) AS rc ON rc.product_id = p.product_id
WHERE  p.category_id = 1
ORDER  BY p.product_name;
```
→ 4 rows; only the headphones have a review (4.00). `avg_rating` stays `␀` for
the rest — correctly not coalesced.

**3.**
```sql
SELECT o.order_id, o.order_date, g.lines, g.goods
FROM   orders o
JOIN   (SELECT order_id, count(*) AS lines,
               round(sum(quantity * unit_price * (1 - discount_pct)), 2) AS goods
        FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
WHERE  o.customer_id = 1
ORDER  BY o.order_date;
```
→ 6 orders.

**4.**
```sql
SELECT p.product_name, COALESCE(u.units, 0) AS units, COALESCE(rc.reviews, 0) AS reviews
FROM   products p
LEFT JOIN (SELECT product_id, sum(quantity) AS units
           FROM   order_items GROUP BY product_id) AS u  ON u.product_id  = p.product_id
LEFT JOIN (SELECT product_id, count(*) AS reviews
           FROM   reviews GROUP BY product_id)     AS rc ON rc.product_id = p.product_id
WHERE  p.category_id = 3
ORDER  BY p.product_name;
```
→ Budget Laptop 15 `4 | 2`, Laptop Air 13 `4 | 3`, Laptop Pro 14 `6 | 4`. Two
children of `products`, each reduced to one row per product.

**5.**
```sql
SELECT e.first_name, COALESCE(oc.orders, 0) AS orders
FROM   employees e
LEFT JOIN (SELECT employee_id, count(*) AS orders
           FROM   orders GROUP BY employee_id) AS oc ON oc.employee_id = e.employee_id
ORDER  BY orders DESC, e.employee_id;
```
→ 12 rows. The derived table also contains a `NULL` `employee_id` group (the
self-service orders), which matches no employee and is simply ignored.

**6.**
```sql
SELECT s.supplier_name, pc.products, pc.avg_price
FROM   suppliers s
JOIN   (SELECT supplier_id, count(*) AS products, round(avg(price), 2) AS avg_price
        FROM   products GROUP BY supplier_id) AS pc ON pc.supplier_id = s.supplier_id
ORDER  BY pc.products DESC, s.supplier_name;
```
→ 6 rows, Pacific Components 6 first.

**7.**
```sql
SELECT cat.category_name, COALESCE(pc.products, 0) AS products
FROM   categories cat
LEFT JOIN (SELECT category_id, count(*) AS products
           FROM   products GROUP BY category_id) AS pc ON pc.category_id = cat.category_id
ORDER  BY cat.category_id;
```
→ 10 rows, three zeros.

**8.**
```sql
SELECT o.order_id, g.goods,
       COALESCE(p.captured, 0) AS captured, COALESCE(p.refunded, 0) AS refunded
FROM   orders o
JOIN   (SELECT order_id, round(sum(quantity * unit_price * (1 - discount_pct)), 2) AS goods
        FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
LEFT JOIN (SELECT order_id,
                  sum(amount) FILTER (WHERE status = 'captured') AS captured,
                  sum(amount) FILTER (WHERE status = 'refunded') AS refunded
           FROM   payments GROUP BY order_id) AS p ON p.order_id = o.order_id
WHERE  o.status = 'returned';
```
→ orders 8 and 23; each refunded in full (captured = refunded = goods +
shipping).

**9.**
```sql
SELECT count(*)
FROM   (SELECT order_id FROM order_items GROUP BY order_id) AS g;
```
→ 60 — one row per order.

**10.**
```sql
SELECT round(avg(lines), 2) AS avg_lines
FROM   (SELECT order_id, count(*) AS lines FROM order_items GROUP BY order_id) AS g;
```
→ 1.75. An aggregate of an aggregate — "average of the per-order counts" —
needs the inner level to exist first. (Day 19: aggregates can't be nested
directly; a derived table is how you nest them.)

**11.**
```sql
SELECT max(orders)
FROM   (SELECT customer_id, count(*) AS orders FROM orders GROUP BY customer_id) AS oc;
```
→ 7.

**12.** Part 5's payroll query → Sales 38.3 … Warehouse 18.2.

**13.**
```sql
SELECT c.country, count(*) AS customers, round(100.0 * count(*) / t.n, 1) AS pct
FROM   customers c
CROSS JOIN (SELECT count(*) AS n FROM customers) AS t
GROUP  BY c.country, t.n
ORDER  BY customers DESC, c.country
LIMIT  4;
```
→ Germany 16.7, France 8.3, India 8.3, Brazil 4.2.

**14.**
```sql
SELECT p.product_name, p.price, round(p.price - t.avg_price, 2) AS vs_avg
FROM   products p
CROSS JOIN (SELECT avg(price) AS avg_price FROM products) AS t
WHERE  p.price > t.avg_price
ORDER  BY p.price DESC;
```
→ 7 products. The one-row derived table lets `WHERE` compare every row with a
value computed over the whole table — Day 19's "aggregate functions are not
allowed in WHERE" wall, finally climbed.

**15.**
```sql
SELECT pay.method, sum(pay.amount) AS amount,
       round(100.0 * sum(pay.amount) / t.total, 1) AS pct
FROM   payments pay
CROSS JOIN (SELECT sum(amount) AS total FROM payments WHERE status = 'captured') AS t
WHERE  pay.status = 'captured'
GROUP  BY pay.method, t.total
ORDER  BY amount DESC;
```
→ card 75.4% … gift_card 0.8%. The `status` filter must be in **both** places —
the total and the parts must count the same things.

**16.**
```sql
SELECT c.customer_id, c.first_name,
       round(sum(g.goods), 2) AS goods, sum(o.shipping_cost) AS shipping
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id
JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
        FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
WHERE  c.country = 'Germany'
GROUP  BY c.customer_id
ORDER  BY goods DESC;
```
→ Anna `1644.40 | 29.94`, Tom `319.93 | 9.98`, Lucas `139.98 | 4.99`.

**17.** Yes, in PostgreSQL 16 — the release notes list "Allow subqueries in the
`FROM` clause to omit aliases". Add one anyway: older PostgreSQL and every other
major database require it, and without a name you can't write `oc.orders` to
make clear where a column comes from.

### Section B

**18.**
```sql
SELECT c.loyalty_tier, count(*) AS orders, round(avg(g.goods), 2) AS avg_order
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id
JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
        FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
GROUP  BY c.loyalty_tier
ORDER  BY avg_order DESC;
```
→ platinum 839.76 … silver 332.35 — the same figures as Day 30's
`sum / count(DISTINCT)`, now a plain `avg`.

**19.**
```sql
SELECT date_trunc('quarter', o.order_date)::date AS qtr,
       count(*)               AS orders,
       round(sum(g.goods), 2) AS goods,
       sum(o.shipping_cost)   AS shipping
FROM   orders o
JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
        FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
GROUP  BY 1
ORDER  BY 1;
```
→ 7 quarters; the orders column adds to 60 and shipping to 354.36 — check it.

**20.** Part 5's category query → Laptops 48.4% first.

**21.** Part 6's query → Emily, Michael, Olivia, James, Yuki.

**22.**
```sql
SELECT e.first_name,
       count(o.order_id)                                   AS orders,
       round(COALESCE(sum(g.goods), 0), 2)                 AS revenue,
       round(COALESCE(sum(g.goods), 0) / NULLIF(count(o.order_id), 0), 2) AS per_order
FROM   employees e
LEFT JOIN orders o ON o.employee_id = e.employee_id
LEFT JOIN (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
           FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
WHERE  e.department = 'Sales'
GROUP  BY e.employee_id
ORDER  BY revenue DESC;
```
→ Lucia 9967.92, Omar 8254.05, Liam 8060.53, Tom 7156.54, Marcus 0.00 (per
order `␀`, thanks to `NULLIF`). Liam's orders are worth the most each.

**23.** The Microsoft recast above → 6 suppliers.

**24.** Part 3's reconciliation → the 6 unpaid orders only. Every paid order's
captured payment equals goods + shipping exactly.

**25.**
```sql
SELECT c.first_name, c.last_name,
       COALESCE(rc.reviews, 0) AS reviews, COALESCE(rc.votes, 0) AS helpful_votes
FROM   customers c
LEFT JOIN (SELECT customer_id, count(*) AS reviews, sum(helpful_votes) AS votes
           FROM   reviews GROUP BY customer_id) AS rc ON rc.customer_id = c.customer_id
ORDER  BY helpful_votes DESC
LIMIT  5;
```
→ Emily 202, Anna 168, Ingrid 77, James 72, Olivia 66.

**26.**
```sql
SELECT c.country, count(DISTINCT c.customer_id) AS customers,
       COALESCE(sum(oc.orders), 0) AS orders
FROM   customers c
LEFT JOIN (SELECT customer_id, count(*) AS orders
           FROM   orders GROUP BY customer_id) AS oc ON oc.customer_id = c.customer_id
GROUP  BY c.country
HAVING count(DISTINCT c.customer_id) > 1
ORDER  BY orders DESC;
```
→ Germany `4 | 9`, India `2 | 3`, France `2 | 2`. Summing per-customer counts
(`sum(oc.orders)`) is safe because `oc` is one row per customer. (`count(DISTINCT
…)` isn't even needed for customers here — `count(*)` would do; it's harmless.)

**27.**
```sql
SELECT p.product_name, u.units, p.stock_quantity,
       round(p.stock_quantity::numeric / u.units, 1) AS stock_to_sales
FROM   products p
JOIN   (SELECT product_id, sum(quantity) AS units
        FROM   order_items GROUP BY product_id) AS u ON u.product_id = p.product_id
ORDER  BY stock_to_sales
LIMIT  5;
```
→ Budget Laptop 15 (0.0 — sold out), Standing Desk 1.3, Laptop Pro 14 2.0,
Office Chair 2.0, Coffee Maker 3.6. The restocking list.

**28.**
```sql
SELECT c.customer_id, c.first_name, oc.orders, rc.reviews,
       round(rc.reviews::numeric / oc.orders, 2) AS reviews_per_order
FROM   customers c
JOIN   (SELECT customer_id, count(*) AS orders  FROM orders  GROUP BY customer_id) AS oc
       ON oc.customer_id = c.customer_id
JOIN   (SELECT customer_id, count(*) AS reviews FROM reviews GROUP BY customer_id) AS rc
       ON rc.customer_id = c.customer_id
ORDER  BY reviews_per_order DESC, c.customer_id
LIMIT  3;
```
→ Carlos, Ingrid, Grace — one review per order each.

**29.**
```sql
SELECT cat.category_name, pc.products, rc.reviews,
       round(rc.reviews::numeric / pc.products, 2) AS reviews_per_product
FROM   categories cat
JOIN   (SELECT category_id, count(*) AS products
        FROM   products GROUP BY category_id) AS pc ON pc.category_id = cat.category_id
LEFT JOIN (SELECT p.category_id, count(*) AS reviews
           FROM   reviews r JOIN products p ON p.product_id = r.product_id
           GROUP  BY p.category_id) AS rc ON rc.category_id = cat.category_id
ORDER  BY reviews_per_product DESC NULLS LAST;
```
→ Laptops 3.00 first, Electronics 0.25 last.

**30.**
```sql
SELECT m.first_name AS manager,
       count(e.employee_id)        AS reports,
       COALESCE(sum(oc.orders), 0) AS team_orders
FROM   employees m
JOIN   employees e ON e.manager_id = m.employee_id
LEFT JOIN (SELECT employee_id, count(*) AS orders
           FROM   orders GROUP BY employee_id) AS oc ON oc.employee_id = e.employee_id
GROUP  BY m.employee_id
ORDER  BY team_orders DESC, m.employee_id;
```
→ Marcus `4 | 54`, the others 0. Pre-aggregating orders keeps `count(e.employee_id)`
honest — joining raw orders would have counted Marcus's reports 54 times.

**31.**
```sql
SELECT c.customer_id, c.first_name, g.goods AS biggest_basket
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id
JOIN   (SELECT order_id, round(sum(quantity * unit_price * (1 - discount_pct)), 2) AS goods
        FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
ORDER  BY g.goods DESC
LIMIT  3;
```
→ Emily 2398.00, Fatima 2328.00, Michael 2018.98.

**32.**
```sql
SELECT t.bucket, count(*) AS customers
FROM   (SELECT c.customer_id,
               CASE WHEN count(o.order_id) = 0 THEN '0'
                    WHEN count(o.order_id) <= 2 THEN '1-2'
                    WHEN count(o.order_id) <= 4 THEN '3-4'
                    ELSE '5+'
               END AS bucket
        FROM   customers c
        LEFT JOIN orders o ON o.customer_id = c.customer_id
        GROUP  BY c.customer_id) AS t
GROUP  BY t.bucket
ORDER  BY t.bucket;
```
→ 0: 4, 1–2: 8, 3–4: 9, 5+: 3. Grouping twice — first per customer, then per
bucket — is only possible with the derived table. This is exactly Meta's
reported "distribution of posts per user" question.

**33.**
```sql
SELECT r.rating, count(*) AS reviews, round(100.0 * count(*) / t.n, 1) AS pct
FROM   reviews r
CROSS JOIN (SELECT count(*) AS n FROM reviews) AS t
GROUP  BY r.rating, t.n
ORDER  BY r.rating;
```
→ 2: 8.3, 3: 13.9, 4: 36.1, 5: 41.7.

**34.**
```sql
SELECT round(100.0 * sum(CASE WHEN lines >= 2 THEN 1 ELSE 0 END) / count(*), 1) AS pct_multi_line
FROM   (SELECT order_id, count(*) AS lines FROM order_items GROUP BY order_id) AS g;
```
→ 65.0.

### Section C

**35.**
```sql
SELECT a.first_name, b.first_name, a.department
FROM   employees a
JOIN   employees b ON a.department = b.department
                  AND a.employee_id < b.employee_id
                  AND a.manager_id  = b.manager_id
ORDER  BY 3, 1;
```
→ 8 pairs: six in Sales (Marcus's four reports), one each in Support and
Warehouse.

**36.**
```sql
SELECT customer_id FROM orders WHERE status = 'delivered'
EXCEPT
SELECT customer_id FROM reviews
ORDER  BY 1;
```
→ 7, 21.

**37.**
```sql
SELECT c.first_name, c.last_name, c.loyalty_tier
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id AND o.order_date >= '2025-01-01'
WHERE  o.order_id IS NULL AND c.loyalty_tier IN ('gold', 'platinum')
ORDER  BY 2;
```
→ Olivia Brown, Michael O'Connor, Laura Sanchez — premium customers who went
quiet. A retention list.

**38.**
```sql
SELECT category_id, count(*) FILTER (WHERE price > 100) AS over_100, count(*)
FROM   products
GROUP  BY category_id
HAVING count(*) FILTER (WHERE price > 100) = 0
ORDER  BY 1;
```
→ categories 9 and 10.

**39.**
```sql
SELECT round(avg(helpful_votes), 1),
       percentile_cont(0.5) WITHIN GROUP (ORDER BY helpful_votes),
       max(helpful_votes)
FROM   reviews;
```
→ 26.5, 20.5, 88.

**40.**
```sql
SELECT to_char(signup_date, 'YYYY') AS yr, count(*)
FROM   customers
GROUP  BY 1
ORDER  BY 1;
```
→ 2022 3, 2023 9, 2024 8, 2025 4.

### Section D

**41.**
```sql
SELECT c.customer_id, c.first_name,
       COALESCE(oc.orders, 0)              AS orders,
       COALESCE(round(og.goods, 2), 0)     AS goods,
       COALESCE(oc.shipping, 0)            AS shipping,
       COALESCE(pc.captured, 0)            AS captured,
       COALESCE(pc.refunded, 0)            AS refunded,
       COALESCE(rc.reviews, 0)             AS reviews
FROM   customers c
LEFT JOIN (SELECT customer_id, count(*) AS orders, sum(shipping_cost) AS shipping
           FROM   orders GROUP BY customer_id) AS oc ON oc.customer_id = c.customer_id
LEFT JOIN (SELECT o.customer_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
           FROM   orders o JOIN order_items oi ON oi.order_id = o.order_id
           GROUP  BY o.customer_id) AS og ON og.customer_id = c.customer_id
LEFT JOIN (SELECT o.customer_id,
                  sum(p.amount) FILTER (WHERE p.status = 'captured') AS captured,
                  sum(p.amount) FILTER (WHERE p.status = 'refunded') AS refunded
           FROM   orders o JOIN payments p ON p.order_id = o.order_id
           GROUP  BY o.customer_id) AS pc ON pc.customer_id = c.customer_id
LEFT JOIN (SELECT customer_id, count(*) AS reviews
           FROM   reviews GROUP BY customer_id) AS rc ON rc.customer_id = c.customer_id
ORDER  BY c.customer_id;
```
Four derived tables, each at **customer** grain, each safe internally (the goods
table joins orders to lines but only sums line values; the payments table joins
orders to payments but only sums payment values). Column totals: orders 60, goods
36485.95, shipping 354.36, captured 34326.38, refunded 710.74, reviews 36 — each
equal to its source table. Wrap the query in `SELECT sum(orders), sum(goods), …
FROM (…) AS t` to check.

**42.** Because `orders` *is* the grain being summed for shipping: after joining
`g` (one row per order), there's exactly one row per order, so
`sum(o.shipping_cost)` counts each order once. Only tables **finer** than the
report's summing grain need reducing — `order_items` is finer than orders;
`orders` isn't.

**43.**
```sql
SELECT p.product_name, cat.category_name,
       round(pr.revenue, 2) AS revenue,
       round(100.0 * pr.revenue / ct.cat_revenue, 1) AS pct_of_category
FROM   products p
JOIN   categories cat ON cat.category_id = p.category_id
JOIN   (SELECT product_id, sum(quantity * unit_price * (1 - discount_pct)) AS revenue
        FROM   order_items GROUP BY product_id) AS pr ON pr.product_id = p.product_id
JOIN   (SELECT p2.category_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS cat_revenue
        FROM   order_items oi JOIN products p2 ON p2.product_id = oi.product_id
        GROUP  BY p2.category_id) AS ct ON ct.category_id = p.category_id
ORDER  BY cat.category_name, pct_of_category DESC;
```
Two derived tables at two different grains — per product and per category —
joined on the right keys. Within each category the percentages add to 100 (give or take 0.1 from rounding — Kitchen's add to 100.1).
(On Day 46 `sum(...) OVER (PARTITION BY category_id)` does this in one line.)

**44.** Correct average order value over all orders:
```sql
SELECT round(avg(g.goods), 2)
FROM   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
        FROM   order_items GROUP BY order_id) AS g;
```
→ 608.10, against the line-level 347.49. The line-level average is lower because an order with three cheap
lines counts three times. For the CFO: *"The earlier figure averaged individual
items rather than whole orders, so multi-item baskets were over-counted; the
average customer order is about €608."*

---

## Day 34 Checklist

- [ ] I can use a grouped query as a derived table and join to it
- [ ] I always alias a derived table and every computed column in it
- [ ] **I state the report's grain and reduce every finer table to it before
      joining**
- [ ] I can join two or more pre-aggregated children without fan-out
- [ ] I use `LEFT JOIN` + `COALESCE` for parents with no children — but never
      coalesce an average
- [ ] I compute averages at the right grain
- [ ] I can compute percent-of-total with a one-row derived table and `CROSS JOIN`
- [ ] I know the three places a filter can go: inside a derived table, `WHERE`,
      `HAVING`
- [ ] I reconcile joined totals against source tables

---

## What's next

**Day 35 — ✅ Checkpoint 6 + Mini-project 1.** The end of Phase 4. A checkpoint
across every kind of join, set operation and join-plus-aggregation pattern —
then your first mini-project: a complete business reporting suite for the shop,
built from the queries of the last ten days.
