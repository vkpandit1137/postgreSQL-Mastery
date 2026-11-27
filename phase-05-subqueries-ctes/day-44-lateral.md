# Day 44 — `LATERAL`: A Subquery That Runs Once Per Row

> **Phase** 5 · Subqueries & CTEs
> **Level** Confident Beginner
> **Time** 90–120 minutes
> **Prerequisites** Days 01–43
> **New concepts** `LATERAL` · `CROSS JOIN LATERAL` · `LEFT JOIN LATERAL … ON true` · why `RIGHT`/`FULL` can't be lateral · top-N per group · `FETCH FIRST … WITH TIES` · several values from one per-row lookup · `LATERAL` for named calculations · set-returning functions in `FROM` are implicitly lateral · how it runs (nested loop) · `LATERAL` vs `DISTINCT ON` vs correlated subqueries · `APPLY` in SQL Server and Oracle

---

## Why this matters

"Each customer's **three** most recent orders." "Each category's **two**
best-selling products." This shape, **top-N per group**, is one of the most asked
SQL interview patterns, and nothing you know so far does it cleanly:

- Day 5's `DISTINCT ON` gives the top **one** per group, not three.
- Day 38's correlated scalar subquery returns **one value**, not rows.
- Day 39's derived table can return rows, but it can't see which customer it's
  working for. It's evaluated once, on its own.

`LATERAL` removes that last restriction. A `LATERAL` subquery in `FROM` can refer
to the tables **to its left**, so it runs **once per row** of them, like a
correlated subquery, but it can return **many rows and many columns**. It's
the "for each row, run this query" tool.

---

## Part 1 — The wall, and the door through it

Try Day 39's derived table with a reference to the outer table:

```sql
SELECT c.first_name, r.order_id, r.order_date
FROM   customers c,
       (SELECT o.order_id, o.order_date
        FROM   orders o
        WHERE  o.customer_id = c.customer_id
        ORDER  BY o.order_date DESC
        LIMIT  1) AS r;
```

```
ERROR:  invalid reference to FROM-clause entry for table "c"
LINE 1: ...CT o.order_id FROM orders o WHERE o.customer_id = c.customer...
                                                             ^
DETAIL:  There is an entry for table "c", but it cannot be referenced from this part of the query.
HINT:  To reference that table, you must mark this subquery with LATERAL.
```

(The `LINE` excerpt depends on how your query is laid out; the `DETAIL` and `HINT`
don't.) PostgreSQL even tells you the fix. The documentation's definition:
*"Subqueries appearing in `FROM` can be preceded by the key word `LATERAL`. This
allows them to reference columns provided by preceding `FROM` items. (Without
`LATERAL`, each subquery is evaluated independently and so cannot cross-reference
any other `FROM` item.)"*

```sql
SELECT c.customer_id, c.first_name, r.order_id, r.order_date
FROM   customers c
CROSS JOIN LATERAL (
    SELECT o.order_id, o.order_date
    FROM   orders o
    WHERE  o.customer_id = c.customer_id
    ORDER  BY o.order_date DESC
    LIMIT  1
) AS r
WHERE  c.customer_id <= 5
ORDER  BY c.customer_id;
```

```
 customer_id | first_name | order_id | order_date
-------------+------------+----------+------------
           1 | Anna       |       59 | 2025-06-19
           2 | Rajesh     |       43 | 2024-10-24
           3 | Emily      |       58 | 2025-06-02
           4 | Liu        |       35 | 2024-08-27
           5 | Sofia      |       54 | 2025-02-03
(5 rows)
```

**What happened.** From the docs: *"for each row of the `FROM` item providing the
cross-referenced column(s) … the `LATERAL` item is evaluated using that row … The
resulting row(s) are joined as usual with the rows they were computed from."*

1. Take a customer row, say Anna (`customer_id = 1`).
2. Run the subquery with `c.customer_id = 1`: Anna's orders, newest first, keep 1.
3. Pair Anna with that result row.
4. Next customer. Repeat.

`CROSS JOIN LATERAL (…)` and `, LATERAL (…)` (comma) mean the same thing. This
program writes `CROSS JOIN LATERAL`, because it says what's happening.

---

## Part 2 — Top-N per group

Change `LIMIT 1` to `LIMIT 3` and each customer gets up to three rows:

```sql
SELECT c.first_name, r.order_id, r.order_date
FROM   customers c
CROSS JOIN LATERAL (
    SELECT o.order_id, o.order_date
    FROM   orders o
    WHERE  o.customer_id = c.customer_id
    ORDER  BY o.order_date DESC
    LIMIT  3
) AS r
WHERE  c.customer_id IN (1, 3, 13)
ORDER  BY c.first_name, r.order_date DESC;
```

```
 first_name | order_id | order_date
------------+----------+------------
 Anna       |       59 | 2025-06-19
 Anna       |       50 | 2024-12-12
 Anna       |       40 | 2024-10-02
 Emily      |       58 | 2025-06-02
 Emily      |       49 | 2024-12-05
 Emily      |       41 | 2024-10-10
(6 rows)
```

That's the top 3 per customer: Anna has 6 orders and Emily 7, and each got her
three newest.

**But where is customer 13?** Daniel has no orders. His subquery returned **zero
rows**, and a cross join with zero rows produces nothing, the same way an inner
join drops unmatched rows (Day 27). Across all customers, `CROSS JOIN LATERAL …
LIMIT 3` returns 47 rows for the 20 customers who have ordered. The 4 who haven't
disappear.

### `LEFT JOIN LATERAL … ON true` keeps them

```sql
SELECT c.first_name, r.order_id, r.order_date
FROM   customers c
LEFT JOIN LATERAL (
    SELECT o.order_id, o.order_date
    FROM   orders o
    WHERE  o.customer_id = c.customer_id
    ORDER  BY o.order_date DESC
    LIMIT  3
) AS r ON true
WHERE  c.customer_id IN (1, 3, 13)
ORDER  BY c.first_name, r.order_date DESC;
```

```
 first_name | order_id | order_date
------------+----------+------------
 Anna       |       59 | 2025-06-19
 Anna       |       50 | 2024-12-12
 Anna       |       40 | 2024-10-02
 Daniel     |        ␀ | ␀
 Emily      |       58 | 2025-06-02
 Emily      |       49 | 2024-12-05
 Emily      |       41 | 2024-10-10
(7 rows)
```

A `LEFT JOIN` needs an `ON`, but the matching already happened **inside** the
subquery (`WHERE o.customer_id = c.customer_id`), so there's nothing left to test.
`ON true` means "every row the subquery returned matches". Leave it out and you get
a syntax error at whatever follows. The docs call this pattern *"particularly
handy … so that source rows will appear in the result even if the `LATERAL`
subquery produces no rows for them"*.

### Only `INNER` and `LEFT` can be lateral

```sql
SELECT c.first_name, r.order_id
FROM   customers c
RIGHT JOIN LATERAL (SELECT o.order_id FROM orders o WHERE o.customer_id = c.customer_id LIMIT 1) AS r ON true;
```

```
ERROR:  invalid reference to FROM-clause entry for table "c"
LINE 3: ...CT o.order_id FROM orders o WHERE o.customer_id = c.customer...
                                                             ^
DETAIL:  The combining JOIN type must be INNER or LEFT for a LATERAL reference.
```

This follows from the per-row model. The lateral side is computed **from** a
left-side row, so there's no way to have lateral rows that belong to no left row,
which is what `RIGHT` or `FULL` would require. `FULL JOIN LATERAL` gives the same
error.

### Ties: `FETCH FIRST … WITH TIES` (PostgreSQL 13+)

"Each category's two best-selling products by units":

```sql
SELECT k.category_name, t.product_name, t.units
FROM   categories k
CROSS JOIN LATERAL (
    SELECT p.product_name, sum(oi.quantity) AS units
    FROM   products p
    JOIN   order_items oi ON oi.product_id = p.product_id
    WHERE  p.category_id = k.category_id
    GROUP  BY p.product_id, p.product_name
    ORDER  BY units DESC, p.product_name
    LIMIT  2
) AS t
ORDER  BY k.category_name, t.units DESC, t.product_name;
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

The `GROUP BY` inside the lateral subquery runs per category. That's fine: it's a
complete query, run once per outer row.

Look at Accessories: Laptop Stand, Mechanical Keyboard and USB-C Hub **all** sold 7.
`LIMIT 2` had to pick one, and the `p.product_name` tiebreaker picked Laptop Stand
alphabetically. Without a tiebreaker, the choice would be arbitrary. Is picking
one right? That's a question for the business, and when the answer is "show all
ties", the standard has a spelling for it:

```sql
    ORDER  BY units DESC
    FETCH FIRST 2 ROWS WITH TIES
```

(Same query, with those two lines replacing `ORDER BY units DESC, p.product_name`
and `LIMIT 2`.) → **19 rows**. Accessories gets 4 (13, 7, 7, 7), Kitchen 3,
Laptops 3, Programming 3. `WITH TIES` returns *"any additional rows that match
the last result row"* (PostgreSQL 13 release notes), matching on the `ORDER BY`
columns. You met `FETCH FIRST` on Day 5; `WITH TIES` is its extension, and it
requires `ORDER BY`:

```sql
SELECT product_name FROM products FETCH FIRST 2 ROWS WITH TIES;
```

```
ERROR:  WITH TIES cannot be specified without ORDER BY clause
```

> **Rule:** every top-N query needs an `ORDER BY` that's **total**
> (unique per row), or an explicit decision about ties: a tiebreaker column for
> "exactly N", or `WITH TIES` for "N, plus anyone level with the last".

---

## Part 3 — Other things `LATERAL` is good at

### Several values from one lookup

Day 38 would need **three** correlated scalar subqueries for "orders, last order
date and goods per customer", each re-scanning the same rows. One `LATERAL`
returns all three columns at once:

```sql
SELECT c.first_name, s.orders, s.last_order, round(s.goods, 2) AS goods
FROM   customers c
CROSS JOIN LATERAL (
    SELECT count(DISTINCT o.order_id) AS orders,
           max(o.order_date) AS last_order,
           sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM   orders o
    JOIN   order_items oi ON oi.order_id = o.order_id
    WHERE  o.customer_id = c.customer_id
) AS s
WHERE  c.country = 'Germany'
ORDER  BY c.first_name;
```

```
 first_name | orders | last_order |  goods
------------+--------+------------+---------
 Anna       |      6 | 2025-06-19 | 1644.40
 Hannah     |      0 | ␀          |       ␀
 Lucas      |      1 | 2025-01-15 |  139.98
 Tom        |      2 | 2024-12-27 |  319.93
(4 rows)
```

**Hannah survived a `CROSS JOIN LATERAL`**, even though she has no orders. Why? An
aggregate with no `GROUP BY` **always returns exactly one row** (Day 19:
`count` of nothing is 0, `max`/`sum` of nothing is `NULL`). Her subquery returned
one row, so the cross join kept her. Compare Part 2, where `ORDER BY … LIMIT`
returned zero rows for Daniel. Know which kind of subquery you've written.

### Naming a calculation once

A lateral subquery with **no `FROM`** simply computes expressions from the current
row. That gives them names you can use in `WHERE`, `ORDER BY` and `SELECT`, with
no repetition:

```sql
SELECT p.product_name, m.margin, m.margin_pct
FROM   products p
CROSS JOIN LATERAL (
    SELECT p.price - p.cost AS margin,
           round(100 * (p.price - p.cost) / p.price, 1) AS margin_pct
) AS m
WHERE  m.margin_pct > 50
ORDER  BY m.margin_pct DESC;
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
(6 rows)
```

Day 7 said `WHERE` can't see `SELECT` aliases. This is the tidy way around it for
one table, without a CTE.

### Set-returning functions: lateral without the keyword

Day 42 expanded order lines into units with a recursive CTE. A function in `FROM`
can already see earlier tables:

```sql
SELECT oi.order_item_id, oi.product_id, u.unit_no
FROM   order_items oi
CROSS JOIN LATERAL generate_series(1, oi.quantity) AS u(unit_no)
WHERE  oi.order_id = 19
ORDER  BY 1, 3;
```

```
 order_item_id | product_id | unit_no
---------------+------------+---------
            36 |          7 |       1
            36 |          7 |       2
            36 |          7 |       3
            37 |         10 |       1
            37 |         10 |       2
(5 rows)
```

The docs: for table functions *"the key word is optional; the function's
arguments can contain references to columns provided by preceding `FROM` items in
any case."* So `FROM order_items oi, generate_series(1, oi.quantity) AS u(n)`
works too. Across all lines, it gives 123 rows, one per unit sold, just like Day
42's recursion, in one line. (Writing `LATERAL` anyway documents the intent.)

---

## Part 4 — How it runs, and which tool to pick

👀 **Peek** at the plan (`EXPLAIN` is Day 75; just look at the shape):

```sql
EXPLAIN (COSTS OFF)
SELECT c.first_name, r.order_id
FROM   customers c
CROSS JOIN LATERAL (
    SELECT o.order_id FROM orders o WHERE o.customer_id = c.customer_id
    ORDER BY o.order_date DESC LIMIT 3
) AS r;
```

```
                        QUERY PLAN
-----------------------------------------------------------
 Nested Loop
   ->  Seq Scan on customers c
   ->  Limit
         ->  Sort
               Sort Key: o.order_date DESC
               ->  Seq Scan on orders o
                     Filter: (customer_id = c.customer_id)
(7 rows)
```

**Nested Loop** is the per-row model made literal. For each customer (outer
loop), PostgreSQL scans `orders`, filters to that customer, sorts and keeps 3. On
24 customers × 60 orders, that's nothing. On a million customers with a hundred
million orders, scanning `orders` once **per customer** would be hopeless, unless
there's an **index** on `orders (customer_id, order_date)`. Then each inner step
jumps straight to one customer's newest orders and reads just 3 rows. This is
why `LATERAL` + `LIMIT` is often the **fastest** top-N-per-group plan when groups
are many, N is small and the index exists. Indexes are Day 74; the full story of
join algorithms is Day 77.

### Top-1 per group: you now know four ways

| Method | Day | Returns | Notes |
|---|---|---|---|
| `DISTINCT ON (customer_id) … ORDER BY customer_id, order_date DESC` | 5 | top **1** only | 🐘 PostgreSQL-only; shortest |
| Correlated scalar subquery in `SELECT` | 38 | one **value** | Portable. Need three values? Three subqueries |
| `WHERE (SELECT count(*) … newer) < N` | 38 | top N | Portable but O(n²); ties counted by value |
| `CROSS/LEFT JOIN LATERAL (… ORDER BY … LIMIT N)` | 44 | top **N**, many columns | Standard SQL; best with an index |
| `row_number() OVER (PARTITION BY …)` | 47 | top N | Window functions: the other standard answer |

In interviews, top-N per group is usually answered with a window function (Day 47).
`LATERAL` is the answer that shows you know PostgreSQL, and the one to reach for
when N is small and the groups are many.

### Other databases

- **SQL Server** has no `LATERAL`. It uses `CROSS APPLY` (= `CROSS JOIN
  LATERAL`) and `OUTER APPLY` (= `LEFT JOIN LATERAL … ON true`).
- **Oracle** added `LATERAL`, `CROSS APPLY` and `OUTER APPLY` in 12c Release 1.
- **MySQL** supports `LATERAL` derived tables from 8.0.14.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Forgetting `LATERAL` on a subquery that uses an outer column | `invalid reference to FROM-clause entry` + HINT | Add `LATERAL` |
| 2 | `CROSS JOIN LATERAL` when some outer rows have no match | Those rows vanish | `LEFT JOIN LATERAL (…) ON true` |
| 3 | `LEFT JOIN LATERAL (…)` with no `ON` | Syntax error | `ON true` |
| 4 | `RIGHT`/`FULL JOIN LATERAL` | `The combining JOIN type must be INNER or LEFT` | Put the lateral item on the right of `INNER`/`LEFT` |
| 5 | `LIMIT` without `ORDER BY` in the lateral subquery | "Top 3" is 3 arbitrary rows | Always `ORDER BY` |
| 6 | Non-unique `ORDER BY` with `LIMIT` | Ties broken arbitrarily; results can change between runs | Add a tiebreaker, or `FETCH FIRST n ROWS WITH TIES` |
| 7 | Expecting an aggregate lateral subquery to drop no-match rows | One row always comes back (`count` 0, others `NULL`) | Filter in the outer `WHERE`, or `COALESCE` |
| 8 | Lateral top-N on a big table with no suitable index | One full scan per outer row | Index the correlated + ordering columns (Day 74) |
| 9 | Assuming `LATERAL` is portable | SQL Server needs `APPLY`; MySQL < 8.0.14 has neither | Know the dialect |

---

## Interview angles

- **Junior**: "What does `LATERAL` do?" → Lets a subquery in `FROM` use
  columns from tables to its left, so it runs once per row of them.
- **Mid**: "Each customer's three most recent orders." → `CROSS JOIN
  LATERAL (… WHERE o.customer_id = c.customer_id ORDER BY order_date DESC LIMIT
  3)`; `LEFT JOIN LATERAL … ON true` to keep customers with none. Mention the
  window-function alternative (Day 47).
- **Mid**: "What's `ON true` doing there?" → The join condition is already
  inside the subquery; `LEFT JOIN` syntax still requires an `ON`.
- **Mid**: "What if two products tie for second place?" → Decide: a
  tiebreaker for exactly N, or `FETCH FIRST N ROWS WITH TIES` for all ties
  (PostgreSQL 13+).
- **Senior**: "When is `LATERAL` faster than a window function for top-N?" →
  When there are many groups, N is small, and an index on (group key, sort key)
  exists. A nested loop with an index lookup reads only N rows per group, while
  the window approach must number every row first.
- **Senior**: "Translate `CROSS APPLY`/`OUTER APPLY` to PostgreSQL." →
  `CROSS JOIN LATERAL` / `LEFT JOIN LATERAL … ON true`.

### 🏢 Reported in real interviews

- **Amazon** (DataLemur, "Highest-Grossing Items"): the top two highest-grossing
  products in each category for a year. Problem 14 recasts it on `shopdb`
  (2024, with ties). The model answer uses a window function; `LATERAL` is an
  equally correct answer, and a good follow-up discussion.
- **Walmart** (DataLemur, "Histogram of Users and Purchases"): for each user,
  the number of products bought in their **most recent** transaction. That's
  top-1 per group with a lookup attached. Problem 13.
- **Google** (reported, Android): each customer's latest purchase with its
  details. Problem 15. `LATERAL` returns several columns from the latest
  order at once.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| planner / query plan | The part of PostgreSQL that decides *how* to run a query (which table to read first, whether to use an index, how to sort). Its decision is the **plan**; `Seq Scan`, `Sort`, `HashAggregate`, `Nested Loop` are steps in a plan. | 👀 Peek: `EXPLAIN SELECT * FROM products ORDER BY price LIMIT 5;` → a small tree `Limit → Sort → Seq Scan on products`. Read it bottom-up: read the whole table, sort it, keep 5. | Day 75 |
| window function | A calculation across related rows that keeps every row (running totals, rankings) instead of collapsing them like `GROUP BY`. | — | Day 46 |

---

## Practice

> **Available:** everything from Days 1–43, plus `LATERAL`, `CROSS JOIN
> LATERAL`, `LEFT JOIN LATERAL … ON true`, and `FETCH FIRST … WITH TIES`.
>
> **Not available:** window functions (`OVER`, `row_number()`, `rank()`), which
> are Phase 6.

### Section A — Drill (new concept only)

1. Each customer's most recent order (ID and date), using `CROSS JOIN LATERAL`.
   How many rows?
2. Same with `LEFT JOIN LATERAL`. Which customers get `NULL`s?
3. Customers 1–4, each with their **two** most recent orders.
4. Customers 1–5, each with their **first** order.
5. Each product's most recent review (rating and date). How many products
   appear? Show the 5 most recently reviewed.
6. Each category's most expensive product, **all** categories shown.
7. Each employee's manager's first name, using `LEFT JOIN LATERAL` instead of a
   self join.
8. Run Part 1's derived table without `LATERAL`, and read the `DETAIL` and
   `HINT`.
9. Try `RIGHT JOIN LATERAL` and read the error. Explain it in one sentence.
10. The 9 most expensive products: with `LIMIT 9`, then with `FETCH FIRST 9 ROWS
    WITH TIES`. Why does the second return 10 rows?
11. Order 1's lines expanded into one row per unit, with `generate_series` in
    `FROM` and **no** `LATERAL` keyword.
12. Products whose margin percentage is between 40 and 50, with margin and
    margin % computed once in a lateral subquery.

### Section B — Combination (with Days 01–43)

13. 🏢 For each customer who has ordered: the date of their most recent order and
    the number of units in it, sorted by that date. Show the first 6.
14. 🏢 For each category: the top two products by 2024 revenue, keeping ties.
15. 🏢 For customers 1–3: their latest order's ID, date, product names (one
    string) and goods value.
16. For each salesperson: their single biggest order by goods value.
17. For every category: product count, average price, and the cheapest product's
    name. Use one `CROSS JOIN LATERAL` for the aggregates and one `LEFT JOIN
    LATERAL` for the name.
18. For each customer with at least two orders: the days between their two most
    recent orders. Show the 5 shortest gaps. How many customers have 2+, exactly 1,
    and 0 orders?
19. For each month from January to June 2024 (a generated calendar): that month's
    biggest order and its goods value.
20. For each Accessories product: the first name of the last customer who bought
    it, and when. Unsold products included.
21. For each country: its top-spending customer. How many rows, and why is it not
    19 (the number of countries)? Show the top 5.
22. Reviews written by a customer who had **not** bought the product before the
    review date (or never). Use a lateral `min()`.
23. For each category: the best-selling product(s) by units, keeping ties. Which
    category returns more than one row?
24. Customers whose three most recent orders were **all** delivered.

### Section C — Recall (Days 29, 37, 41, 43)

25. (Day 43) Everyone under Marcus, with depth.
26. (Day 41) Customers with more orders than the average customer (who has
    ordered), using a CTE referenced twice.
27. (Day 37) Products never reviewed, with `NOT IN`. Why is `NOT IN` safe here?
28. (Day 29) Using a `FULL JOIN` between categories and products: categories
    with no products and products with no category.

### Section D — Challenge

29. Write "each customer's three most recent orders" **without** `LATERAL`, using a
    Day 38 correlated count. Compare the row count with the `LATERAL` version (47).
    When would they differ?
30. 👀 Look at Part 4's plan again. Describe, step by step, what the database would
    do for 1,000,000 customers and 100,000,000 orders with no index. Then describe
    what an index on `orders (customer_id, order_date)` would change.
31. Explain why the German-customers query in Part 3 keeps Hannah under `CROSS
    JOIN LATERAL`, while Part 2's top-3 query drops Daniel.
32. Rewrite Part 2's `LEFT JOIN LATERAL` query in SQL Server syntax (not
    runnable here), and name the Oracle and MySQL versions that can run the
    PostgreSQL original.

---

## Solutions

### Section A

**1.**
```sql
SELECT c.first_name, r.order_id, r.order_date
FROM   customers c
CROSS JOIN LATERAL (
    SELECT o.order_id, o.order_date FROM orders o
    WHERE  o.customer_id = c.customer_id ORDER BY o.order_date DESC LIMIT 1
) AS r
ORDER  BY c.customer_id;
```
→ 20 rows: the 4 customers without orders are dropped.

**2.**
```sql
SELECT c.first_name, c.last_name
FROM   customers c
LEFT JOIN LATERAL (
    SELECT o.order_id, o.order_date FROM orders o
    WHERE  o.customer_id = c.customer_id ORDER BY o.order_date DESC LIMIT 1
) AS r ON true
WHERE  r.order_id IS NULL
ORDER  BY 2;
```
→ Daniel Kim, Arjun Mehta, Nina Petrova, Hannah Schmidt: the four "nobody's
children" customers since Day 29. The full query without that `WHERE` returns 24
rows.

**3.**
```sql
SELECT c.first_name, r.order_id, r.order_date
FROM   customers c
CROSS JOIN LATERAL (
    SELECT o.order_id, o.order_date FROM orders o
    WHERE  o.customer_id = c.customer_id ORDER BY o.order_date DESC LIMIT 2
) AS r
WHERE  c.customer_id <= 4
ORDER  BY c.customer_id, r.order_date DESC;
```
→ 8 rows: Anna 59, 50; Rajesh 43, 24; Emily 58, 49; Liu 35, 7.

**4.**
```sql
SELECT c.customer_id, c.first_name, f.order_id, f.order_date
FROM   customers c
CROSS JOIN LATERAL (
    SELECT o.order_id, o.order_date FROM orders o
    WHERE  o.customer_id = c.customer_id ORDER BY o.order_date LIMIT 1
) AS f
WHERE  c.customer_id <= 5
ORDER  BY 1;
```
→ Anna 3, Rajesh 5, Emily 2, Liu 7, Sofia 6. `DISTINCT ON (customer_id) … ORDER BY
customer_id, order_date` gives the same answer; `LATERAL` generalises to N.

**5.**
```sql
SELECT p.product_name, r.rating, r.created_at::date AS reviewed_on
FROM   products p
CROSS JOIN LATERAL (
    SELECT rv.rating, rv.created_at FROM reviews rv
    WHERE  rv.product_id = p.product_id ORDER BY rv.created_at DESC LIMIT 1
) AS r
ORDER  BY reviewed_on DESC
LIMIT  5;
```
→ Without the outer `LIMIT`, 17 rows (the reviewed products). The five newest start
with Laptop Air 13 (4 stars, 2024-12-20) and Office Chair (2 stars, 2024-12-02).

**6.**
```sql
SELECT k.category_name, t.product_name, t.price
FROM   categories k
LEFT JOIN LATERAL (
    SELECT p.product_name, p.price FROM products p
    WHERE  p.category_id = k.category_id ORDER BY p.price DESC LIMIT 1
) AS t ON true
ORDER  BY k.category_id;
```
→ 10 rows. Computers, Home & Living and Books show `NULL`: they only have
subcategories, no products of their own. Electronics' own most expensive product is
Tablet 10 (429.00), not a laptop, because laptops belong to a subcategory.

**7.**
```sql
SELECT e.first_name, m.first_name AS manager
FROM   employees e
LEFT JOIN LATERAL (
    SELECT first_name FROM employees x WHERE x.employee_id = e.manager_id
) AS m ON true
ORDER  BY e.employee_id;
```
→ 12 rows; Sofia's manager is `NULL`. It works, but Day 32's `LEFT JOIN employees m ON
m.employee_id = e.manager_id` is simpler. Use `LATERAL` when you need `LIMIT`,
aggregates or several rows. A plain lookup is just a join.

**8.** `DETAIL: There is an entry for table "c", but it cannot be referenced from
this part of the query.` `HINT: To reference that table, you must mark this subquery
with LATERAL.`

**9.** `DETAIL: The combining JOIN type must be INNER or LEFT for a LATERAL
reference.` Lateral rows are computed from a left row, so there can't be lateral
rows with no left row, which is what `RIGHT`/`FULL` would need to preserve.

**10.**
```sql
SELECT product_name, price FROM products ORDER BY price DESC LIMIT 9;
SELECT product_name, price FROM products ORDER BY price DESC FETCH FIRST 9 ROWS WITH TIES;
```
`LIMIT 9` stops after Old Phone 2020 and **one** of Smart Watch / Office Chair
(both 249.00); which one is arbitrary (Office Chair on the run used for this file).
`WITH TIES` returns both → 10 rows, because the 10th row ties with the 9th on the
`ORDER BY` value.

**11.**
```sql
SELECT oi.order_id, oi.product_id, u.n AS unit_no
FROM   order_items oi, generate_series(1, oi.quantity) AS u(n)
WHERE  oi.order_id = 1
ORDER  BY 2, 3;
```
→ 3 rows: product 7 twice (quantity 2), product 8 once.

**12.**
```sql
SELECT p.product_name, m.margin, m.margin_pct
FROM   products p
CROSS JOIN LATERAL (
    SELECT p.price - p.cost AS margin,
           round(100 * (p.price - p.cost) / p.price, 1) AS margin_pct
) AS m
WHERE  m.margin_pct BETWEEN 40 AND 50
ORDER  BY m.margin_pct DESC;
```
→ 8 rows, from Mechanical Keyboard and Blender 500W (50.0) down to Designing
Data-Intensive Applications (45.5).

### Section B

**13.**
```sql
SELECT r.order_date AS latest_order_date, c.customer_id, r.items
FROM   customers c
CROSS JOIN LATERAL (
    SELECT o.order_date,
           (SELECT sum(oi.quantity) FROM order_items oi WHERE oi.order_id = o.order_id) AS items
    FROM   orders o
    WHERE  o.customer_id = c.customer_id
    ORDER  BY o.order_date DESC
    LIMIT  1
) AS r
ORDER  BY r.order_date, c.customer_id
LIMIT  6;
```
```
 latest_order_date | customer_id | items
-------------------+-------------+-------
 2024-04-15        |           8 |     3
 2024-05-24        |           7 |     1
 2024-06-02        |          15 |     1
 2024-08-27        |           4 |     1
 2024-09-03        |          11 |     3
 2024-10-24        |           2 |     2
(6 rows)
```
20 rows without the `LIMIT`. The correlated scalar subquery sits **inside** the
lateral one: subqueries compose freely.

**14.**
```sql
SELECT k.category_name, t.product_name, round(t.revenue, 2) AS revenue
FROM   categories k
CROSS JOIN LATERAL (
    SELECT p.product_name,
           sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS revenue
    FROM   products p
    JOIN   order_items oi ON oi.product_id = p.product_id
    JOIN   orders o       ON o.order_id = oi.order_id
    WHERE  p.category_id = k.category_id
      AND  o.order_date >= DATE '2024-01-01' AND o.order_date < DATE '2025-01-01'
    GROUP  BY p.product_id, p.product_name
    ORDER  BY revenue DESC
    FETCH FIRST 2 ROWS WITH TIES
) AS t
ORDER  BY k.category_name, revenue DESC;
```
→ 14 rows, 2 per selling category (no ties in 2024 revenue), e.g. Laptops: Laptop
Pro 14 9210.15, Laptop Air 13 4341.05. Categories with no products produce no rows
under `CROSS JOIN`, which is right for "top products".

**15.**
```sql
SELECT c.first_name, l.order_id, l.order_date, l.products, round(l.goods, 2) AS goods
FROM   customers c
CROSS JOIN LATERAL (
    SELECT o.order_id, o.order_date,
           (SELECT string_agg(p.product_name, ', ' ORDER BY p.product_name)
            FROM   order_items oi JOIN products p ON p.product_id = oi.product_id
            WHERE  oi.order_id = o.order_id) AS products,
           (SELECT sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))
            FROM   order_items oi WHERE oi.order_id = o.order_id) AS goods
    FROM   orders o
    WHERE  o.customer_id = c.customer_id
    ORDER  BY o.order_date DESC
    LIMIT  1
) AS l
WHERE  c.customer_id <= 3
ORDER  BY c.customer_id;
```
```
 first_name | order_id | order_date |    products    | goods
------------+----------+------------+----------------+--------
 Anna       |       59 | 2025-06-19 | Smart Watch    | 249.00
 Rajesh     |       43 | 2024-10-24 | Wireless Mouse |  59.98
 Emily      |       58 | 2025-06-02 | Chef Knife     |  59.99
(3 rows)
```

**16.**
```sql
SELECT e.first_name, b.order_id, round(b.goods, 2) AS goods
FROM   employees e
CROSS JOIN LATERAL (
    SELECT o.order_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM   orders o JOIN order_items oi ON oi.order_id = o.order_id
    WHERE  o.employee_id = e.employee_id
    GROUP  BY o.order_id
    ORDER  BY goods DESC
    LIMIT  1
) AS b
ORDER  BY goods DESC;
```
→ Lucia (order 41, 2398.00), Liam (13, 2018.98), Tom (56, 1899.00), Omar (57, 1198.00).
Employees with no orders are dropped: a `GROUP BY` subquery over nothing returns
**zero** rows, unlike the no-`GROUP BY` aggregate in Part 3.

**17.**
```sql
SELECT k.category_name, s.products, round(s.avg_price, 2) AS avg_price, ch.product_name AS cheapest
FROM   categories k
CROSS JOIN LATERAL (
    SELECT count(*) AS products, avg(p.price) AS avg_price FROM products p WHERE p.category_id = k.category_id
) AS s
LEFT JOIN LATERAL (
    SELECT p.product_name FROM products p WHERE p.category_id = k.category_id ORDER BY p.price LIMIT 1
) AS ch ON true
ORDER  BY k.category_id;
```
→ 10 rows. Computers, Home & Living and Books show `0 | ␀ | ␀`. The aggregate lateral
always returns a row; the `LIMIT 1` lateral needs `LEFT … ON true`. Two lateral
items in one `FROM` are fine; the second could even refer to the first.

**18.**
```sql
SELECT c.first_name, c.last_name, g.gap_days
FROM   customers c
CROSS JOIN LATERAL (
    SELECT max(t.order_date) - min(t.order_date) AS gap_days, count(*) AS n
    FROM   (SELECT o.order_date FROM orders o WHERE o.customer_id = c.customer_id
            ORDER BY o.order_date DESC LIMIT 2) AS t
) AS g
WHERE  g.n = 2
ORDER  BY g.gap_days
LIMIT  5;
```
→ Michael O'Connor 72 days, Olivia Brown 109, Ingrid Nilsson 116, Yuki Tanaka 124,
Laura Sanchez 129. Counting `g.n` over all customers: 15 have 2+ orders, 5 have
exactly 1, 4 have none. Subtracting two dates gives whole days (Day 16). Day 48's
`LAG()` will make this a one-liner.

**19.**
```sql
SELECT to_char(m, 'YYYY-MM') AS month, b.order_id, round(b.goods, 2) AS goods
FROM   generate_series(DATE '2024-01-01', DATE '2024-06-01', interval '1 month') AS m
LEFT JOIN LATERAL (
    SELECT o.order_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM   orders o JOIN order_items oi ON oi.order_id = o.order_id
    WHERE  o.order_date >= m::date AND o.order_date < (m + interval '1 month')::date
    GROUP  BY o.order_id
    ORDER  BY goods DESC
    LIMIT  1
) AS b ON true
ORDER  BY m;
```
→ 2024-01 order 2 (1854.04), 02 order 7, 03 order 13 (2018.98), 04 order 18, 05 order
21, 06 order 25 (2328.00). A generated calendar can drive a lateral subquery like
any table, and `LEFT … ON true` would keep an empty month.

**20.**
```sql
SELECT p.product_name, lb.first_name AS last_buyer, lb.order_date
FROM   products p
LEFT JOIN LATERAL (
    SELECT c.first_name, o.order_date
    FROM   order_items oi
    JOIN   orders o    ON o.order_id = oi.order_id
    JOIN   customers c ON c.customer_id = o.customer_id
    WHERE  oi.product_id = p.product_id
    ORDER  BY o.order_date DESC
    LIMIT  1
) AS lb ON true
WHERE  p.category_id = 10
ORDER  BY p.product_name;
```
→ 5 rows; Webcam HD has never sold (`NULL`s); Wireless Mouse's last buyer is Grace
(2025-07-07).

**21.**
```sql
SELECT k.country, t.first_name, t.last_name, round(t.goods, 2) AS goods
FROM   (SELECT DISTINCT country FROM customers) AS k
CROSS JOIN LATERAL (
    SELECT c.first_name, c.last_name, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM   customers c
    JOIN   orders o       ON o.customer_id = c.customer_id
    JOIN   order_items oi ON oi.order_id = o.order_id
    WHERE  c.country = k.country
    GROUP  BY c.customer_id, c.first_name, c.last_name
    ORDER  BY goods DESC
    LIMIT  1
) AS t
ORDER  BY goods DESC
LIMIT  5;
```
→ top 5: USA Emily Carter 5624.98, UAE Fatima Al-Sayed 4854.10, UK James Wilson
4494.21, Ireland Michael O'Connor 3612.39, Canada Olivia Brown 3193.10. Without the
outer `LIMIT`: **17** rows, not 19. Two countries' customers have never ordered, so
their lateral subquery is empty and `CROSS JOIN` drops them. The outer "table" is a
derived table (Day 39): anything can sit on the left of `LATERAL`.

**22.**
```sql
SELECT r.review_id, c.first_name, p.product_name, r.created_at::date AS reviewed_on, fb.first_bought
FROM   reviews r
JOIN   customers c ON c.customer_id = r.customer_id
JOIN   products p  ON p.product_id = r.product_id
CROSS JOIN LATERAL (
    SELECT min(o.order_date) AS first_bought
    FROM   orders o JOIN order_items oi ON oi.order_id = o.order_id
    WHERE  o.customer_id = r.customer_id AND oi.product_id = r.product_id
) AS fb
WHERE  fb.first_bought IS NULL OR fb.first_bought > r.created_at::date
ORDER  BY r.review_id;
```
```
 review_id | first_name | product_name | reviewed_on | first_bought
-----------+------------+--------------+-------------+--------------
        21 | Ingrid     | USB-C Hub    | 2024-07-12  | ␀
(1 row)
```
The review-without-purchase anomaly again (Days 29 and 38). No review was written
before a *later* purchase.

**23.**
```sql
SELECT k.category_name, count(*) AS rows_returned
FROM   categories k
CROSS JOIN LATERAL (
    SELECT p.product_id, sum(oi.quantity) AS units
    FROM   products p JOIN order_items oi ON oi.product_id = p.product_id
    WHERE  p.category_id = k.category_id
    GROUP  BY p.product_id
    ORDER  BY units DESC
    FETCH FIRST 1 ROWS WITH TIES
) AS t
GROUP  BY k.category_name
ORDER  BY 2 DESC, 1;
```
→ Phones returns 2 (Smartphone Mini and Smartphone X both sold 4); the other six
selling categories return 1 each.

**24.**
```sql
SELECT c.first_name, c.last_name
FROM   customers c
CROSS JOIN LATERAL (
    SELECT o.status FROM orders o WHERE o.customer_id = c.customer_id
    ORDER BY o.order_date DESC LIMIT 3
) AS r
GROUP  BY c.customer_id, c.first_name, c.last_name
HAVING count(*) = 3 AND bool_and(r.status = 'delivered')
ORDER  BY 2;
```
→ Olivia Brown, Rajesh Kumar, Ingrid Nilsson, Michael O'Connor, Yuki Tanaka.
`count(*) = 3` excludes customers with fewer than three orders; `bool_and` (Day 23)
checks all three.

### Section C

**25.**
```sql
WITH RECURSIVE team(employee_id, first_name, depth) AS (
    SELECT employee_id, first_name, 0 FROM employees WHERE first_name = 'Marcus'
    UNION ALL
    SELECT e.employee_id, e.first_name, t.depth + 1 FROM employees e JOIN team t ON e.manager_id = t.employee_id
)
SELECT first_name, depth FROM team WHERE depth > 0 ORDER BY first_name;
```
→ Liam, Lucia, Omar, Tom, all at depth 1.

**26.**
```sql
WITH per_customer AS (
    SELECT customer_id, count(*) AS orders FROM orders GROUP BY customer_id
)
SELECT c.first_name, c.last_name, pc.orders
FROM   per_customer pc JOIN customers c ON c.customer_id = pc.customer_id
WHERE  pc.orders > (SELECT avg(orders) FROM per_customer)
ORDER  BY pc.orders DESC, c.last_name;
```
→ the average is exactly 3.0 (60 orders / 20 customers); 6 customers have more:
Emily 7, Anna 6, James 6, Olivia 4, Michael 4, Sofia 4.

**27.**
```sql
SELECT product_name FROM products
WHERE  product_id NOT IN (SELECT product_id FROM reviews)
ORDER  BY 1;
```
→ 8 products. It's safe because `reviews.product_id` is `NOT NULL` (check with `\d
reviews`), so the subquery can never contain the `NULL` that turns `NOT IN` into
"no rows" (Day 37).

**28.**
```sql
SELECT k.category_name, p.product_name
FROM   categories k
FULL JOIN products p ON p.category_id = k.category_id
WHERE  k.category_id IS NULL OR p.product_id IS NULL;
```
→ Computers, Home & Living, Books (no products of their own). No product lacks a
category.

### Section D

**29.**
```sql
SELECT o.customer_id, o.order_id, o.order_date
FROM   orders o
WHERE  (SELECT count(*) FROM orders o2
        WHERE o2.customer_id = o.customer_id AND o2.order_date > o.order_date) < 3
ORDER  BY 1, 3 DESC;
```
→ 47 rows, the same as the `LATERAL` version, because no customer has two orders on
the same date. If they did, the correlated count would treat tied dates equally
(both orders have the same number of newer orders) and could return **more** than
3 for that customer, while `LIMIT 3` would return exactly 3, breaking the tie
arbitrarily. That's `WITH TIES` vs `LIMIT` again, built by hand. The correlated
version is also O(n²) per customer.

**30.** With no index: for each of the million customers, a sequential scan of 100
million orders, filtering to that customer, then a sort and keep 3. That's 10¹⁴
row visits, which will never finish. With an index on `orders (customer_id,
order_date)`: for each customer, one index descent to that customer's entries,
which are already sorted by date. Read the last 3, stop. That's roughly a million
small index probes, which is fast. The plan shape (Nested Loop) is the same; the
inner step changes from "scan everything" to "look up and read 3".

**31.** Part 3's lateral subquery is an **aggregate without `GROUP BY`**, which
always produces exactly one row (count 0, other aggregates `NULL`), so the cross
join always has a partner. Part 2's is `ORDER BY … LIMIT 3` over Daniel's (zero)
orders: **zero** rows, so the cross join produces nothing for him.

**32.**
```sql
-- SQL Server (T-SQL), not runnable in PostgreSQL:
SELECT c.first_name, r.order_id, r.order_date
FROM   customers c
OUTER APPLY (
    SELECT TOP (3) o.order_id, o.order_date
    FROM   orders o
    WHERE  o.customer_id = c.customer_id
    ORDER  BY o.order_date DESC
) AS r;
```
`OUTER APPLY` = `LEFT JOIN LATERAL … ON true`; `TOP (3)` = `LIMIT 3`. Oracle 12c+
runs the `LATERAL` form (and also accepts `OUTER APPLY`); MySQL 8.0.14+ runs the
`LATERAL` form (with `LIMIT`).

---

## Day 44 Checklist

- [ ] I can explain why a derived table can't see its neighbours, and what `LATERAL` changes
- [ ] **I can write top-N per group with `CROSS JOIN LATERAL (… ORDER BY … LIMIT n)`**
- [ ] I use `LEFT JOIN LATERAL … ON true` to keep rows with no matches
- [ ] I know why only `INNER` and `LEFT` joins can be lateral
- [ ] I always give a top-N query a total `ORDER BY`, or use `FETCH FIRST … WITH TIES`
- [ ] I know that an aggregate lateral subquery always returns one row
- [ ] I can use `LATERAL` to name calculations and to return several values from one lookup
- [ ] I know set-returning functions in `FROM` are lateral automatically
- [ ] I can compare `DISTINCT ON`, correlated subqueries, `LATERAL` and (soon) window functions
- [ ] I can translate `CROSS APPLY` / `OUTER APPLY`

---

## What's next

**Day 45 — Checkpoint 8.** No new concepts: 80 problems across all of Phase 5
(scalar, `IN`/`ANY`/`ALL`, `EXISTS` and correlated subqueries, derived tables,
CTEs, recursive CTEs and `LATERAL`), mixed with joins and aggregation. Pass mark
75%. Then Phase 6: window functions, the tool that makes many of this phase's
answers shorter.
