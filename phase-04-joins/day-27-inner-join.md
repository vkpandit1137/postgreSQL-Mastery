# Day 27 — `INNER JOIN`

> **Phase** 4 · Joins & Set Operations
> **Level** Confident Beginner
> **Time** 120–150 minutes
> **Prerequisites** Days 01–26
> **New concepts** `INNER JOIN … ON` · `JOIN` as shorthand for `INNER JOIN` · table aliases · qualified column names · the "ambiguous column" and "invalid reference" errors · predicting a join's row count from cardinality · why unmatched rows disappear · row multiplication on the "many" side · joining on the wrong column · extra conditions in `ON` vs `WHERE` · the legacy comma join · joins + `GROUP BY` · grouping by a primary key

---

## Why this matters

Yesterday you answered "who placed order 13?" with two queries and a value
carried across by hand. Today that becomes one query, and — more importantly —
it works for **every row at once**: a name on every order, a category on every
product, a salesperson on every sale.

`JOIN` is the single most interviewed topic in SQL, and it is where most
real-world SQL bugs live. The syntax takes five minutes. The judgement — how
many rows will this return, and which rows did it silently drop? — is what
today is really about.

---

## Part 1 — Your first join

```sql
SELECT orders.order_id,
       orders.order_date,
       customers.first_name,
       customers.last_name
FROM   orders
INNER JOIN customers
       ON orders.customer_id = customers.customer_id
WHERE  orders.order_id = 13;
```

```
 order_id | order_date | first_name | last_name
----------+------------+------------+-----------
       13 | 2024-03-27 | Michael    | O'Connor
(1 row)
```

**What happened.**

1. `FROM orders INNER JOIN customers` — the query now reads from **two** tables.
2. `ON orders.customer_id = customers.customer_id` — the **join condition**.
   For each row of `orders`, PostgreSQL finds every row of `customers` for
   which this is true, and glues the two rows side by side into one wider row.
3. `WHERE orders.order_id = 13` — an ordinary filter on the combined rows.
4. `SELECT` picks columns from **either** table, written `table.column`.

This is Day 26's two-query lookup, done by the database. Remove the `WHERE`
and it does the same thing for all 60 orders.

**The rule** (from the documentation): *for each row R1 of T1, the joined table
has a row for each row in T2 that satisfies the join condition with R1.*

Hold on to that sentence — every surprise today is explained by it.

---

## Part 2 — Aliases and qualified names

Writing `customers.` and `orders.` everywhere is tiring. Give each table a short
**alias** (Day 4's `AS`, applied to tables):

```sql
SELECT o.order_id,
       o.order_date,
       c.first_name,
       c.last_name
FROM   orders AS o
JOIN   customers AS c ON o.customer_id = c.customer_id
ORDER  BY o.order_id
LIMIT  5;
```

```
 order_id | order_date | first_name | last_name
----------+------------+------------+-----------
        1 | 2024-01-08 | James      | Wilson
        2 | 2024-01-12 | Emily      | Carter
        3 | 2024-01-19 | Anna       | Muller
        4 | 2024-01-25 | Olivia     | Brown
        5 | 2024-02-02 | Rajesh     | Kumar
(5 rows)
```

Two changes:

- **`JOIN` alone means `INNER JOIN`.** The documentation: "`INNER` is the
  default". Most people write just `JOIN`; this program does too from now on.
- **`AS` is optional for table aliases**: `FROM orders o JOIN customers c` is
  identical. Conventional aliases are the table's initials: `o`, `c`, `oi`,
  `p`.

### Two errors you'll meet today

**Ambiguous column.** Both tables have a `customer_id` column:

```sql
SELECT customer_id, first_name
FROM   orders o
JOIN   customers c ON o.customer_id = c.customer_id;
```

```
ERROR:  column reference "customer_id" is ambiguous
LINE 1: SELECT customer_id, first_name FROM orders o JOIN customers ...
               ^
```

PostgreSQL won't guess which one you mean. Qualify it: `o.customer_id` or
`c.customer_id` (here they're equal, but PostgreSQL doesn't reason about that).
`first_name` exists only in `customers`, so it isn't ambiguous — but
**qualify every column in a join anyway**. It costs a few keystrokes, makes the
query readable, and stops it breaking the day someone adds a `first_name`
column to `orders`.

**Using the table name after aliasing it.** Once a table has an alias, the
alias is its only name in that query:

```sql
SELECT orders.order_id
FROM   orders o
JOIN   customers c ON o.customer_id = c.customer_id;
```

```
ERROR:  invalid reference to FROM-clause entry for table "orders"
LINE 1: SELECT orders.order_id FROM orders o JOIN customers c ON o.c...
               ^
HINT:  Perhaps you meant to reference the table alias "o".
```

### `SELECT *` in a join

```sql
SELECT *
FROM   orders o
JOIN   customers c ON o.customer_id = c.customer_id
WHERE  o.order_id = 13;
```

→ 1 row, **19 columns**: all 8 from `orders` followed by all 11 from
`customers` — including **two** columns named `customer_id`. That's legal in
a result set but a mess to use from an application, and it pulls every column
over the network. Fine for exploring; never in real code.

---

## Part 3 — How many rows will a join return?

This is the skill. Before you run a join, **predict its row count** from the
cardinality you learned yesterday.

### Joining from the "many" side to the "one" side

```sql
SELECT count(*)
FROM   orders o
JOIN   customers c ON o.customer_id = c.customer_id;
```

```
 count
-------
    60
(1 row)
```

Each order has exactly one customer (`customer_id` is `NOT NULL` and a foreign
key), so each of the 60 order rows finds exactly one partner. **Many → one
returns one row per row of the "many" side.** Joining never *adds* order rows
here; it only adds columns.

### Unmatched rows disappear

Now two optional relationships:

```sql
SELECT count(*)
FROM   products p
JOIN   suppliers s ON p.supplier_id = s.supplier_id;       -- 24
```

```sql
SELECT count(*)
FROM   orders o
JOIN   employees e ON o.employee_id = e.employee_id;       -- 54
```

25 products, but 24 rows. 60 orders, but 54 rows. Which went missing?

- **Product 25** has `supplier_id = NULL`. `NULL = anything` is `UNKNOWN`
  (Day 9), so the join condition is never true for it — no partner, no row.
- The **six self-service orders** have `employee_id = NULL` — same reason.

The documentation's sentence explains it exactly: a row of T1 produces "a row
for each row in T2 that satisfies the join condition". Zero matches → zero
rows. **An inner join keeps only rows that match on both sides.**

The same happens from the other direction:

```sql
SELECT count(DISTINCT c.customer_id)
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id;          -- 20
```

24 customers, but only 20 appear — the four who have never ordered have no
partner in `orders`, so they vanish.

⚠️ **This is the most important trap of the day.** An inner join doesn't
warn you when rows drop out. If you're writing "revenue per customer" and use
an inner join, the four customers with no orders simply aren't in the report,
and nobody notices. When "every X, including those with no Y" matters, you need
tomorrow's `LEFT JOIN`.

### Joining from the "one" side to the "many" side

```sql
SELECT count(*)
FROM   orders o
JOIN   order_items oi ON oi.order_id = o.order_id;         -- 105
```

60 orders, 105 rows. Every order row is **repeated once per item**:

```sql
SELECT o.order_id, o.shipping_cost, oi.product_id, oi.quantity
FROM   orders o
JOIN   order_items oi ON oi.order_id = o.order_id
WHERE  o.order_id = 30
ORDER  BY oi.product_id;
```

```
 order_id | shipping_cost | product_id | quantity
----------+---------------+------------+----------
       30 |          4.99 |          7 |        1
       30 |          4.99 |          8 |        1
       30 |          4.99 |          9 |        1
       30 |          4.99 |         10 |        1
(4 rows)
```

Order 30's `shipping_cost` of 4.99 now appears **four times**. Sum
`shipping_cost` over this join and you charge order 30's shipping four times.
Joining to a "many" table **multiplies** the rows of the "one" table. This is
**fan-out**; Day 30 is devoted to it, and it causes more wrong revenue numbers
than any other mistake in SQL.

### The prediction rule

| Join direction | Rows returned |
|---|---|
| many → one, mandatory FK (`orders` → `customers`) | exactly the rows of the many side |
| many → one, optional FK (`products` → `suppliers`) | the many side **minus** rows with `NULL`/unmatched FK |
| one → many (`orders` → `order_items`) | one row per **child**; parents with no children vanish; parents with *k* children appear *k* times |
| many ↔ many via a non-key column | potentially the product of the counts (Part 4) |

And the table order doesn't change the result of an inner join:

```sql
SELECT count(*)
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id;          -- 60
```

`A JOIN B` and `B JOIN A` return the same rows (the columns come out in a
different order).

---

## Part 4 — Joining on the wrong thing

A join condition that is **syntactically fine but logically wrong** doesn't
error. It returns plausible-looking garbage.

### The wrong column

```sql
SELECT o.order_id, o.customer_id, c.customer_id, c.first_name
FROM   orders o
JOIN   customers c ON o.order_id = c.customer_id
ORDER  BY o.order_id
LIMIT  3;
```

```
 order_id | customer_id | customer_id | first_name
----------+-------------+-------------+------------
        1 |           6 |           1 | Anna
        2 |           3 |           2 | Rajesh
        3 |           1 |           3 | Emily
(3 rows)
```

`o.order_id = c.customer_id` pairs order 1 with customer 1 — but order 1 was
placed by customer 6. Both columns are integers in overlapping ranges, so
PostgreSQL happily matches them, returning 24 rows of confidently wrong names.
**Always join a foreign key to the key it references** — check `\d` if you're
unsure.

### A non-key column

```sql
SELECT count(*)
FROM   orders o
JOIN   customers c ON o.shipping_country = c.country;      -- 92
```

"Match orders to customers from the same country" sounds reasonable, but
`country` isn't a key on either side. Each German order (9 of them) matches
each German customer (4 of them) — 36 rows from Germany alone. The result has
92 rows, more than there are orders. A join on a column that isn't unique on at
least one side is a **many-to-many join** and multiplies rows. Sometimes that's
what you want (Day 32); usually it's a bug.

> **Habit:** after writing any join, compare the row count with your
> prediction. More rows than the "many" side has? Something is multiplying.

---

## Part 5 — `ON` vs `WHERE`, and `NULL` in join conditions

The `ON` clause can contain any boolean condition, not just key equality. For an
**inner** join, a condition in `ON` and the same condition in `WHERE` give the
same result:

```sql
SELECT p.product_name, c.category_name, p.price
FROM   products p
JOIN   categories c ON c.category_id = p.category_id
WHERE  p.price > 500
ORDER  BY p.price DESC;
```

```
   product_name   | category_name |  price
------------------+---------------+---------
 Laptop Pro 14    | Laptops       | 1899.00
 Laptop Air 13    | Laptops       | 1099.00
 Smartphone X     | Phones        |  999.00
 Smartphone Mini  | Phones        |  699.00
 Budget Laptop 15 | Laptops       |  549.00
(5 rows)
```

Writing `ON c.category_id = p.category_id AND p.price > 500` instead returns the
same 5 rows. The convention: **the relationship goes in `ON`, filters go in
`WHERE`**. It reads better, and tomorrow you'll learn that for an outer join the
two positions mean *different things* — so the habit will save you then.

### `NULL` in a comparison between the tables

Which orders were shipped to a city other than the customer's home city?

```sql
SELECT count(*)
FROM   orders o
JOIN   customers c ON o.customer_id = c.customer_id
WHERE  o.shipping_city <> c.city;                          -- 0
```

Zero? But Marie Dubois (customer 7) has no city on file and shipped order 22 to
Lyon. `'Lyon' <> NULL` is `UNKNOWN`, and `WHERE` keeps only `TRUE`. Day 9's
tool:

```sql
SELECT o.order_id, c.first_name, c.city, o.shipping_city
FROM   orders o
JOIN   customers c ON o.customer_id = c.customer_id
WHERE  o.shipping_city IS DISTINCT FROM c.city
ORDER  BY o.order_id;
```

```
 order_id | first_name | city | shipping_city
----------+------------+------+---------------
       22 | Marie      | ␀    | Lyon
(1 row)
```

Joins put columns from different tables side by side, which means comparing
them — and every comparison with a `NULL` needs Day 9's care.

---

## Part 6 — The legacy comma join

You'll see this in older code and in some interview answers:

```sql
SELECT o.order_id, c.first_name
FROM   orders o, customers c
WHERE  o.customer_id = c.customer_id
  AND  o.order_id = 13;
```

```
 order_id | first_name
----------+------------
       13 | Michael
(1 row)
```

`FROM a, b` pairs **every** row of `a` with **every** row of `b` (a Cartesian
product — relational algebra's ×, Day 26), and the `WHERE` then keeps the
matching pairs. That's the definition of a join, σ(A × B), written out
literally. PostgreSQL treats it exactly like the `JOIN … ON` version.

Why the explicit `JOIN` syntax is better:

- The relationship and the filters are separated (`ON` vs `WHERE`).
- Forget the join condition in `JOIN … ON` and you get a syntax error. Forget
  it in a comma join and you silently get the full product:
  ```sql
  SELECT count(*) FROM orders o, customers c;              -- 1440
  ```
  60 × 24 = 1,440 rows of nonsense. On two million-row tables that's a trillion
  rows and a paged DBA.
- Outer joins (tomorrow) can't be written with commas at all in standard SQL.

Read comma joins fluently; write `JOIN … ON`.

💡 The documentation also warns that `JOIN` binds more tightly than a comma, so
mixing the two styles in one `FROM` can make a join condition unable to see an
earlier table. Another reason not to mix them.

---

## Part 7 — Joins and `GROUP BY`

Now combine today with Phase 3. Orders per customer **country**:

```sql
SELECT c.country, count(*) AS orders
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
GROUP  BY c.country
ORDER  BY orders DESC, c.country
LIMIT  5;
```

```
 country | orders
---------+--------
 Germany |      9
 USA     |      7
 UK      |      6
 Canada  |      4
 Ireland |      4
(5 rows)
```

The logical order (Day 21) now starts with the join: **`FROM` + `JOIN`**
builds the combined rows, **then** `WHERE`, `GROUP BY`, `HAVING`, `SELECT`,
`ORDER BY`, `LIMIT` run on them as if they were one table.

Orders per customer, **by name**:

```sql
SELECT c.customer_id, c.first_name, c.last_name, count(*) AS orders
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
GROUP  BY c.customer_id, c.first_name, c.last_name
ORDER  BY orders DESC, c.customer_id
LIMIT  5;
```

```
 customer_id | first_name | last_name | orders
-------------+------------+-----------+--------
           3 | Emily      | Carter    |      7
           1 | Anna       | Muller    |      6
           6 | James      | Wilson    |      6
           5 | Sofia      | Rossi     |      4
          10 | Olivia     | Brown     |      4
(5 rows)
```

Two important details:

1. **Group by the id, not just the name.** `GROUP BY c.first_name, c.last_name`
   would merge two different customers who share a name (remember the two Tom
   Beckers — they're in different tables, but the same thing could happen in
   one). The key is what identifies a customer.

2. 🐘 **Grouping by the primary key lets you skip the other columns.** Because
   `c.customer_id` is `customers`' primary key, PostgreSQL knows `first_name`
   and `last_name` are *functionally dependent* on it — one value per group —
   and accepts:
   ```sql
   SELECT c.customer_id, c.first_name, c.last_name, count(*) AS orders
   FROM   orders o
   JOIN   customers c ON c.customer_id = o.customer_id
   GROUP  BY c.customer_id
   ORDER  BY orders DESC, c.customer_id
   LIMIT  3;
   ```
   → the same top three. The documentation: a functional dependency exists "if
   the grouped columns (or a subset thereof) are the primary key of the table
   containing the ungrouped column". This is in the SQL standard, but
   PostgreSQL's support is limited to exactly that case, and not every database
   supports it — listing the columns explicitly is the portable habit.

⚠️ **Joins + aggregates = watch for fan-out.** Counting orders after joining
`orders` to `customers` is safe: many → one doesn't multiply orders. Summing
`orders.shipping_cost` after joining to `order_items` is not. Day 34 is
entirely about getting this right.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Inner join through an optional FK | Rows with `NULL` FK vanish (product 25, 6 orders) | Know it; use `LEFT JOIN` (Day 28) when they matter |
| 2 | Inner join from parent to child | Parents with no children vanish (4 customers) | `LEFT JOIN` |
| 3 | Joining to the "many" side then summing a parent column | Parent values counted once per child | Aggregate first (Day 34) |
| 4 | Joining the wrong columns (`o.order_id = c.customer_id`) | Plausible, wrong rows; no error | Join FK → the key it references |
| 5 | Joining on a non-unique column | Row explosion | Check keys in `\d` |
| 6 | Unqualified column that exists in both tables | `column reference … is ambiguous` | Qualify every column |
| 7 | Using the table name after aliasing it | `invalid reference to FROM-clause entry` | Use the alias |
| 8 | Comma join with the condition forgotten | Cartesian product | Use `JOIN … ON` |
| 9 | `<>` between columns that can be `NULL` | Rows silently excluded | `IS DISTINCT FROM` |
| 10 | Grouping by name instead of id | Different people merged | Group by the key |
| 11 | `SELECT *` in a join | Duplicate column names, wasted I/O | List columns |

---

## Interview angles

- **Junior** — "What does an inner join return?" → Only the pairs of rows that
  satisfy the join condition; rows with no match on either side are dropped.
- **Junior** — "Write a query listing every order with its customer's name." →
  Part 2.
- **Mid** — "Table A has 100 rows and B has 1,000. How many rows can
  `A JOIN B` return?" → From 0 up to 100,000. If the join is on B's foreign key
  to A's primary key, at most 1,000 (each B row matches at most one A row); if
  it's on a non-unique column, up to the full product. Answering with a range
  and the reasoning is what they want.
- **Mid** — "Why did my report lose rows after I added a join?" → Inner join
  through an optional or unmatched relationship; show how to find the dropped
  rows (tomorrow's anti-join).
- **Mid** — "Why did my revenue double after I added a join?" → Fan-out: a
  one-to-many join repeated the parent rows. Aggregate the child first, or
  join at the right grain.
- **Senior** — "Explicit `JOIN` vs comma syntax — any performance difference?"
  → No: PostgreSQL's planner treats them the same for inner joins and reorders
  them freely (Day 78). The difference is correctness and readability — and
  the Cartesian-product failure mode of a forgotten `WHERE`.
- **Senior** — "When can you `SELECT` a column not in `GROUP BY`?" → When it's
  functionally dependent on a grouped primary key; PostgreSQL implements this
  for primary keys only.

### 🏢 Reported in real interviews

- **Google** (reported) — *"Which place categories have the most user-generated
  content flagged 'off-topic'?"* — a join from a fact table (flags) to a
  dimension (places) to get the category, then `GROUP BY` and `ORDER BY`.
  Recast: which products received the most one- and two-star reviews?
  ```sql
  SELECT p.product_name, count(*) AS low_ratings
  FROM   reviews r
  JOIN   products p ON p.product_id = r.product_id
  WHERE  r.rating <= 2
  GROUP  BY p.product_id
  ORDER  BY low_ratings DESC, p.product_name;
  ```
  → 3 rows (Budget Laptop 15, Office Chair, Wireless Mouse — one each). The
  interviewer's version needs a *category* per product as well, which means a
  third table; chaining joins is Day 30.
- **Uber** (reported) — *"Average customer rating per driver per city"* —
  join trips to drivers, group by two keys. Recast: average rating per product
  per category (Section B, problem 31 is the one-key version).


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| planner / query plan | The part of PostgreSQL that decides *how* to run a query (which table to read first, whether to use an index, how to sort). Its decision is the **plan**; `Seq Scan`, `Sort`, `HashAggregate`, `Nested Loop` are steps in a plan. | 👀 Peek: `EXPLAIN SELECT * FROM products ORDER BY price LIMIT 5;` → a small tree `Limit → Sort → Seq Scan on products`. Read it bottom-up: read the whole table, sort it, keep 5. | Day 75 |

---

## Practice

> **Available:** everything from Days 1–26, plus `INNER JOIN … ON` between
> **two** tables, table aliases and qualified names.
>
> **Not available:** outer joins, joins of three or more tables, self-joins,
> subqueries, set operations.

### Section A — Drill (new concept only)

1. Every order with its date and customer's first and last name, by order id.
   Predict the row count first.
2. Every product with its category name.
3. Every product with its supplier name. Predict the row count, then explain it.
4. Every order with its salesperson's name. Predict and explain the row count.
5. Every payment with its amount and the date of the order it paid for.
6. Every order line with the product name and quantity, by order then product
   name.
7. Every review with the reviewer's first name and the rating.
8. Every review with the product name and the rating.
9. Pending orders with the customer's email.
10. Phone products (by category **name**, not id) with prices, dearest first.
11. Products supplied by companies based in Taiwan.
12. Every order placed by Anna Muller, by date. Filter by name, not id.
13. Every order handled by the salesperson surnamed O'Brien. Mind the
    apostrophe.
14. The reviews of product 1 with rating, title and the reviewer's full name,
    oldest first.
15. Row count of `products JOIN suppliers`. Why not 25?
16. Row count of `orders JOIN employees`. Why not 60?
17. Row count of `orders JOIN payments`. Why more than the number of paid
    orders?
18. Row count of `customers JOIN reviews`.
19. Row count of `products JOIN order_items`, and the number of **distinct**
    products in it. Explain both numbers.
20. Orders shipped to a city different from the customer's home city —
    including when the home city is unknown.
21. Customers (names, once each) who have had an order returned.
22. Products (names, once each) that have ever been sold at a discount.
23. Run `SELECT count(*) FROM orders o JOIN customers c ON o.order_id =
    c.customer_id;`. What is wrong with it, and why doesn't PostgreSQL complain?
24. Write the Part 1 query as a comma join. Then delete its join condition,
    predict the row count, and run it.
25. Run a join with an unqualified `customer_id` in the `SELECT` list. Read the
    error. Fix it two different ways.

### Section B — Combination (with Days 01–26)

26. Orders per customer country, most first.
27. Orders per loyalty tier. Where do customers with no tier end up?
28. Per salesperson (full name): orders and delivered orders, busiest first.
29. Per category name: product count and mean price (2 dp), dearest first.
30. Per supplier name: product count and total units in stock, most units
    first.
31. Products with at least three reviews: name, review count, mean rating
    (2 dp).
32. The five best-selling products by revenue: name, units, revenue (2 dp).
33. German customers with a comma-separated list of their order ids.
34. Captured payment amount by **shipping country** of the order, top 5.
35. For the first half of 2024, per month: orders from gold or platinum
    customers, and all orders.
36. The three most helpful reviews: reviewer name, rating and helpful votes.
37. Orders per salesperson **department**. Why is there only one row?
38. Out-of-stock products grouped by category name, as a list per category.
39. For each order, the days between the customer's signup and the order date.
    Show the five smallest. Anything surprising?
40. Orders taken by a salesperson in their first 180 days after hiring.
41. Order lines whose `unit_price` differs from the product's current price.
42. Orders from platinum customers that were **not** shipped free.
43. Orders from Germany, UK and USA customers per country, with a total row
    labelled `ALL`.
44. Per review rating: number of reviews, and how many came from customers with
    no loyalty tier.
45. Order lines and units sold per `supplier_id`, via products, most units
    first.

### Section C — Recall (Days 12, 20, 24, 26)

46. (Day 26) Per table: how many foreign keys it declares, using
    `information_schema.table_constraints`.
47. (Day 24) Product count per category with a grand total, using `CUBE`. Why
    does `CUBE` of one column behave exactly like `ROLLUP`?
48. (Days 20, 22) Active customers per loyalty tier.
49. (Days 10, 11) Products priced 40–60 whose name doesn't contain a lowercase
    `a`.
50. (Day 21) 2025 order statuses with at least two orders.
51. (Day 9) Emails of customers with no phone number.
52. (Day 19) How many distinct products have received a five-star review?

### Section D — Challenge

53. Without running anything, write down the row count of each: `customers JOIN
    orders`; `orders JOIN order_items`; `products JOIN reviews`;
    `suppliers JOIN products`; `orders JOIN payments`. Then check all five.
54. `SELECT count(*) FROM orders o JOIN customers c ON o.shipping_country =
    c.country;` returns 92. Explain exactly where the 92 comes from, and write a
    query (one table, Phase 3 tools) that computes the German contribution.
55. Problem 39 shows an order placed **before** the customer signed up. Find
    every such order. Is it a bug in the query, the data, or neither? What would
    you do in a real company?
56. Revenue per customer **name**, where revenue is the sum of the line totals of
    their orders. You can't do it with one two-table join. Explain why, and say
    which two tables' data you'd need to connect through which third table.
    (You'll write it on Day 30.)

---

## Solutions

### Section A

**1.**
```sql
SELECT o.order_id, o.order_date, c.first_name, c.last_name
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
ORDER  BY o.order_id;
```
→ 60 rows: many → one through a mandatory FK.

**2.**
```sql
SELECT p.product_name, c.category_name
FROM   products p
JOIN   categories c ON c.category_id = p.category_id
ORDER  BY p.product_id;
```
→ 25 rows (every product has a category).

**3.**
```sql
SELECT p.product_name, s.supplier_name
FROM   products p
JOIN   suppliers s ON s.supplier_id = p.supplier_id
ORDER  BY p.product_id;
```
→ 24 rows. Webcam HD (product 25) has no supplier and drops out.

**4.**
```sql
SELECT o.order_id, e.first_name, e.last_name
FROM   orders o
JOIN   employees e ON e.employee_id = o.employee_id
ORDER  BY o.order_id;
```
→ 54 rows. The six self-service orders (5, 14, 22, 24, 35, 43) have
`employee_id IS NULL`. Notice order 5 is missing from the listing.

**5.**
```sql
SELECT pay.payment_id, pay.amount, o.order_date
FROM   payments pay
JOIN   orders o ON o.order_id = pay.order_id
ORDER  BY pay.payment_id;
```
→ 56 rows — one per payment. (The alias `pay` avoids confusion with `p` for
products.)

**6.**
```sql
SELECT oi.order_id, p.product_name, oi.quantity
FROM   order_items oi
JOIN   products p ON p.product_id = oi.product_id
ORDER  BY oi.order_id, p.product_name;
```
→ 105 rows.

**7.**
```sql
SELECT r.review_id, c.first_name, r.rating
FROM   reviews r
JOIN   customers c ON c.customer_id = r.customer_id
ORDER  BY r.review_id;
```
→ 36 rows.

**8.**
```sql
SELECT r.review_id, p.product_name, r.rating
FROM   reviews r
JOIN   products p ON p.product_id = r.product_id
ORDER  BY r.review_id;
```
→ 36 rows.

**9.**
```sql
SELECT o.order_id, o.status, c.email
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
WHERE  o.status = 'pending';
```
→ 3 rows: orders 58, 59, 60 (in whatever order the plan produces — add
`ORDER BY` if it matters).

**10.**
```sql
SELECT p.product_name, p.price
FROM   products p
JOIN   categories c ON c.category_id = p.category_id
WHERE  c.category_name = 'Phones'
ORDER  BY p.price DESC;
```
→ Smartphone X, Smartphone Mini, Old Phone 2020. Filtering by name instead of
`category_id = 4` means the query still works if ids are renumbered — and reads
like the question.

**11.**
```sql
SELECT p.product_name
FROM   products p
JOIN   suppliers s ON s.supplier_id = p.supplier_id
WHERE  s.country = 'Taiwan'
ORDER  BY p.product_name;
```
→ 6 products, all from Pacific Components.

**12.**
```sql
SELECT o.order_id, o.order_date
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
WHERE  c.first_name = 'Anna' AND c.last_name = 'Muller'
ORDER  BY o.order_date;
```
→ 6 orders: 3, 15, 27, 40, 50, 59. (In real code you'd filter by id — names
aren't unique.)

**13.**
```sql
SELECT o.order_id, o.order_date, o.status
FROM   orders o
JOIN   employees e ON e.employee_id = o.employee_id
WHERE  e.last_name = 'O''Brien'
ORDER  BY o.order_date;
```
→ 10 orders. Two single quotes make one literal apostrophe (Day 2).

**14.**
```sql
SELECT r.rating, r.title, c.first_name || ' ' || c.last_name AS reviewer
FROM   reviews r
JOIN   customers c ON c.customer_id = r.customer_id
WHERE  r.product_id = 1
ORDER  BY r.created_at;
```
→ 4 rows: Emily Carter (5), Michael O'Connor (4), Fatima Al-Sayed (5), James
Wilson (3).

**15.** 24 — product 25's `NULL` `supplier_id` matches nothing.

**16.** 54 — six orders have no salesperson.

**17.** 56 — one row per payment, and orders 8 and 23 have two payments each,
so each appears twice. 54 distinct orders are paid; 56 rows come back.

**18.** 36 — one row per review (every review has a customer).

**19.**
```sql
SELECT count(*) FROM products p JOIN order_items oi ON oi.product_id = p.product_id;           -- 105
SELECT count(DISTINCT p.product_id) FROM products p JOIN order_items oi ON oi.product_id = p.product_id;  -- 22
```
105 = one row per order line (one → many repeats each product once per line).
22 = the products that have at least one line; the three never-ordered
products (6, 16, 25) drop out.

**20.**
```sql
SELECT o.order_id, c.city, o.shipping_city
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
WHERE  o.shipping_city IS DISTINCT FROM c.city;
```
→ 1 row: order 22 (`␀` → Lyon). With `<>` you'd get 0 rows.

**21.**
```sql
SELECT DISTINCT c.first_name, c.last_name
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id
WHERE  o.status = 'returned';
```
→ Laura Sanchez, Peter Novak. `DISTINCT` guards against a customer with two
returned orders appearing twice.

**22.**
```sql
SELECT DISTINCT p.product_name
FROM   products p
JOIN   order_items oi ON oi.product_id = p.product_id
WHERE  oi.discount_pct > 0
ORDER  BY 1;
```
→ 8 products. Without `DISTINCT`, a product discounted on two lines appears
twice (e.g. Laptop Air 13).

**23.** It joins `order_id` to `customer_id`, so order *n* is paired with customer
*n*: 24 rows (orders 1–24), almost all attributed to the wrong person.
PostgreSQL can't know your intent — both are integers and the comparison is
valid. Only knowledge of the schema catches it.

**24.**
```sql
SELECT o.order_id, c.first_name
FROM   orders o, customers c
WHERE  o.customer_id = c.customer_id
  AND  o.order_id = 13;
```
Without the join condition (keeping `o.order_id = 13`): 24 rows — order 13
paired with every customer. With no `WHERE` at all: 60 × 24 = 1440.

**25.** Error: `column reference "customer_id" is ambiguous`. Fix with
`o.customer_id` or with `c.customer_id`.

### Section B

**26.**
```sql
SELECT c.country, count(*) AS orders
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
GROUP  BY c.country
ORDER  BY orders DESC, c.country;
```
→ 17 rows (24 customers in 19 countries, minus the 4 with no orders — whose
countries Russia and South Korea therefore vanish; India and Germany still have
other ordering customers).

**27.**
```sql
SELECT c.loyalty_tier, count(*) AS orders
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
GROUP  BY c.loyalty_tier
ORDER  BY orders DESC;
```
→ gold 22, silver 14, platinum 11, bronze 10, `␀` 3. Tier-less customers form
their own `NULL` group (Day 20) — the join doesn't drop them, because the join
is on `customer_id`, not on the tier.

**28.**
```sql
SELECT e.first_name || ' ' || e.last_name AS salesperson,
       count(*) AS orders,
       count(*) FILTER (WHERE o.status = 'delivered') AS delivered
FROM   orders o
JOIN   employees e ON e.employee_id = o.employee_id
GROUP  BY e.employee_id
ORDER  BY orders DESC;
```
→ Lucia Moretti 17/15, Tom Becker 16/12, Omar Haddad 11/8, Liam O'Brien 10/8.
Grouping by `e.employee_id` (the primary key) makes the concatenated name
legal in `SELECT`.

**29.**
```sql
SELECT cat.category_name, count(*) AS products, round(avg(p.price), 2) AS avg_price
FROM   products p
JOIN   categories cat ON cat.category_id = p.category_id
GROUP  BY cat.category_name
ORDER  BY avg_price DESC;
```
→ 7 rows, Laptops first. Grouping by `category_name` is safe here only because
it's `UNIQUE`; grouping by `cat.category_id` would be the more general habit.

**30.**
```sql
SELECT s.supplier_name, count(*) AS products, sum(p.stock_quantity) AS units
FROM   products p
JOIN   suppliers s ON s.supplier_id = p.supplier_id
GROUP  BY s.supplier_name
ORDER  BY units DESC;
```
→ 6 rows, Quantum Peripherals 555 first. The webcam (no supplier) isn't in any
group — compare Day 24, where `GROUP BY supplier_id` gave it a `NULL` group.
The join removed it.

**31.**
```sql
SELECT p.product_name, count(*) AS reviews, round(avg(r.rating), 2) AS avg_rating
FROM   reviews r
JOIN   products p ON p.product_id = r.product_id
GROUP  BY p.product_id
HAVING count(*) >= 3
ORDER  BY avg_rating DESC;
```
→ Smartphone X 4.67, Laptop Air 13 4.33, Laptop Pro 14 4.25, Wireless Mouse 3.67.

**32.**
```sql
SELECT p.product_name,
       sum(oi.quantity) AS units,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS revenue
FROM   order_items oi
JOIN   products p ON p.product_id = oi.product_id
GROUP  BY p.product_id
ORDER  BY revenue DESC
LIMIT  5;
```
→ Laptop Pro 14 11109.15, Laptop Air 13 4341.05, Smartphone X 3896.10,
Smartphone Mini 2726.10, Budget Laptop 15 2196.00. Safe from fan-out: each
line is counted once, and the join to products is many → one.

**33.**
```sql
SELECT c.first_name || ' ' || c.last_name AS customer,
       string_agg(o.order_id::text, ', ' ORDER BY o.order_id) AS orders
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
WHERE  c.country = 'Germany'
GROUP  BY c.customer_id
ORDER  BY customer;
```
→ Anna Muller (6 orders), Lucas Meyer (53), Tom Becker (30, 52). Hannah
Schmidt, the fourth German customer, has no orders and so doesn't appear.

**34.**
```sql
SELECT o.shipping_country,
       sum(pay.amount) FILTER (WHERE pay.status = 'captured') AS captured
FROM   payments pay
JOIN   orders o ON o.order_id = pay.order_id
GROUP  BY o.shipping_country
ORDER  BY captured DESC
LIMIT  5;
```
→ USA 5564.99, UAE 4884.10, UK 4519.16, Ireland 3630.36, Canada 2964.08.

**35.**
```sql
SELECT date_trunc('month', o.order_date)::date AS month,
       count(*) FILTER (WHERE c.loyalty_tier IN ('gold', 'platinum')) AS premium_orders,
       count(*) AS all_orders
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
WHERE  o.order_date >= '2024-01-01' AND o.order_date < '2024-07-01'
GROUP  BY 1
ORDER  BY 1;
```
→ 6 rows; January 2024: all 4 orders came from premium customers.

**36.**
```sql
SELECT c.first_name, c.last_name, r.rating, r.helpful_votes
FROM   reviews r
JOIN   customers c ON c.customer_id = r.customer_id
ORDER  BY r.helpful_votes DESC
LIMIT  3;
```
→ Emily Carter (88), Anna Muller (73), Anna Muller (61).

**37.**
```sql
SELECT e.department, count(*) AS orders
FROM   orders o
JOIN   employees e ON e.employee_id = o.employee_id
GROUP  BY e.department;
```
→ one row, `Sales | 54`. Only Sales staff take orders, and the six
self-service orders dropped out of the inner join.

**38.**
```sql
SELECT cat.category_name, string_agg(p.product_name, ', ' ORDER BY p.product_name) AS products
FROM   products p
JOIN   categories cat ON cat.category_id = p.category_id
WHERE  p.stock_quantity = 0
GROUP  BY cat.category_name
ORDER  BY 1;
```
→ 4 rows, one out-of-stock product in each of Accessories, Furniture, Laptops,
Phones.

**39.**
```sql
SELECT c.first_name, c.last_name, o.order_id,
       o.order_date - c.signup_date AS days_after_signup
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
ORDER  BY days_after_signup
LIMIT  5;
```
```
 first_name | last_name | order_id | days_after_signup
------------+-----------+----------+-------------------
 Fatima     | Al-Sayed  |       25 |               -54
 Liu        | Yang      |        7 |                 0
 Lucas      | Meyer     |       53 |                 2
 Grace      | Mwangi    |       17 |                 4
 Chloe      | Martin    |       55 |                 6
(5 rows)
```
**−54.** Fatima Al-Sayed's order 25 (2024-06-16) is dated 54 days *before* she
signed up (2024-08-09). Joins make cross-table inconsistencies visible that no
single-table query could. See Challenge 55.

**40.**
```sql
SELECT o.order_id, e.first_name AS salesperson, e.hire_date, o.order_date
FROM   orders o
JOIN   employees e ON e.employee_id = o.employee_id
WHERE  o.order_date - e.hire_date < 180
ORDER  BY o.order_date;
```
→ orders 7 and 13, both Liam (hired 2023-11-13).

**41.**
```sql
SELECT p.product_name, oi.unit_price, p.price, p.price - oi.unit_price AS diff
FROM   order_items oi
JOIN   products p ON p.product_id = oi.product_id
WHERE  oi.unit_price <> p.price;
```
→ 0 rows: in this data no price has changed since any sale. The column
`unit_price` exists precisely so that a future price change doesn't rewrite
history — the result will stop being empty the first time a price changes.

**42.**
```sql
SELECT o.order_id, c.first_name, c.loyalty_tier, o.shipping_cost
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
WHERE  c.loyalty_tier = 'platinum' AND o.shipping_cost > 0;
```
→ orders 13, 26, 48 — all Michael O'Connor's. Emily Carter (the other platinum
customer) always ships free.

**43.**
```sql
SELECT CASE WHEN GROUPING(c.country) = 1 THEN 'ALL' ELSE c.country END AS country,
       count(*)
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
WHERE  c.country IN ('Germany', 'UK', 'USA')
GROUP  BY ROLLUP (c.country)
ORDER  BY GROUPING(c.country), c.country;
```
→ Germany 9, UK 6, USA 7, ALL 22. Grouping sets work on joined rows like any
other rows.

**44.**
```sql
SELECT r.rating, count(*) AS reviews,
       count(*) FILTER (WHERE c.loyalty_tier IS NULL) AS no_tier
FROM   reviews r
JOIN   customers c ON c.customer_id = r.customer_id
GROUP  BY r.rating
ORDER  BY r.rating;
```
→ 4 rows; ratings 2 and 5 each have one review from a tier-less customer.

**45.**
```sql
SELECT p.supplier_id, count(*) AS lines, sum(oi.quantity) AS units
FROM   order_items oi
JOIN   products p ON p.product_id = oi.product_id
GROUP  BY p.supplier_id
ORDER  BY units DESC;
```
→ 6 rows, supplier 6 first (30 lines, 39 units). No `NULL` supplier row
appears because the webcam was never sold. Getting supplier **names** needs a
third table — Day 30.

### Section C

**46.**
```sql
SELECT table_name,
       count(*) FILTER (WHERE constraint_type = 'FOREIGN KEY') AS fks
FROM   information_schema.table_constraints
WHERE  table_schema = 'public'
GROUP  BY table_name
ORDER  BY fks DESC, table_name;
```
→ 9 rows: four tables with 2, three with 1, and `customers` and `suppliers`
with 0.

**47.**
```sql
SELECT category_id, count(*)
FROM   products
GROUP  BY CUBE (category_id)
ORDER  BY GROUPING(category_id), category_id;
```
→ 8 rows. With one column, "all subsets" = {(category_id), ()} = "all
prefixes", so `CUBE` and `ROLLUP` coincide.

**48.**
```sql
SELECT loyalty_tier, count(*) FILTER (WHERE is_active)
FROM   customers
GROUP  BY loyalty_tier
ORDER  BY loyalty_tier NULLS LAST;
```
→ bronze 7, gold 5, platinum 2, silver 5, `␀` 3.

**49.**
```sql
SELECT product_name, price
FROM   products
WHERE  price BETWEEN 40 AND 60
  AND  product_name NOT LIKE '%a%'
ORDER  BY price;
```
→ USB-C Hub (49.99), Chef Knife (59.99). The two books in that price range
(The Pragmatic Programmer, Designing Data-Intensive Applications) both contain
a lowercase `a`. `LIKE` is case-sensitive, so `'%a%'` would *not* exclude a name
whose only `a` was a capital `A`.

**50.**
```sql
SELECT status, count(*)
FROM   orders
WHERE  order_date >= '2025-01-01'
GROUP  BY status
HAVING count(*) >= 2
ORDER  BY status;
```
→ delivered 2, paid 2, pending 3.

**51.**
```sql
SELECT email FROM customers WHERE phone IS NULL ORDER BY email;
```
→ 5 emails.

**52.** `SELECT count(DISTINCT product_id) FROM reviews WHERE rating = 5;` → 12.

### Section D

**53.** Predictions and results: `customers JOIN orders` → 60 (one per order);
`orders JOIN order_items` → 105 (one per line; every order has ≥ 1 line);
`products JOIN reviews` → 36 (one per review); `suppliers JOIN products` → 24
(one per product with a supplier); `orders JOIN payments` → 56 (one per
payment).
In every case the answer is "one row per row of the **child** table, minus
children whose FK is `NULL`" — because every child row points at exactly one
parent.

**54.** Each order matches every customer from its shipping country, so the
total is Σ over countries of (orders shipped there) × (customers living there).
Germany alone: 9 orders × 4 customers = 36. The two single-table ingredients:
```sql
SELECT count(*) FROM orders    WHERE shipping_country = 'Germany';   -- 9
SELECT count(*) FROM customers WHERE country          = 'Germany';   -- 4
```
Repeat for every country and add up the products to reach 92. (On Day 34 you'll
compute each side's counts per country *first* and then join those — the
"aggregate before joining" pattern.)

**55.**
```sql
SELECT o.order_id, o.order_date, c.customer_id, c.signup_date
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
WHERE  o.order_date < c.signup_date;
```
→ one row: order 25, customer 20. The query is right; the **data** is
inconsistent (or the business allows it — a guest checkout that was later
converted into an account would look exactly like this). In a real company you
wouldn't "fix" the data yourself: you'd ask the owning team which is true,
then either correct the data or document the rule. If an order must never
precede signup, a trigger (Day 94) could enforce it, since a `CHECK` constraint
can't look at another table.

**56.** Revenue lives in `order_items` (the line totals), but `order_items` has
no `customer_id` — only `order_id`. The customer is reachable only through
`orders`. So the path is `customers` ← `orders` ← `order_items`: three tables,
two joins. Day 30.

---

## Day 27 Checklist

- [ ] I can write `JOIN … ON` from memory with aliases
- [ ] I know `JOIN` means `INNER JOIN`
- [ ] I qualify every column in a join
- [ ] I can read and fix "ambiguous" and "invalid reference to FROM-clause"
- [ ] **I can predict a join's row count from the relationship's cardinality**
- [ ] **I know inner joins silently drop unmatched rows, and which rows those
      are in `shopdb`**
- [ ] I know joining to a "many" table repeats the parent rows
- [ ] I can recognise a join on the wrong or a non-unique column
- [ ] I put relationships in `ON` and filters in `WHERE`
- [ ] I use `IS DISTINCT FROM` when comparing nullable columns across tables
- [ ] I can read a comma join and explain why I don't write them
- [ ] I group by the key, and know PostgreSQL's primary-key exception

---

## What's next

**Day 28 — `LEFT JOIN` and `RIGHT JOIN`.** Today's inner join drops the four
customers who never ordered, the webcam with no supplier and the six
self-service orders. Tomorrow's outer joins keep them, filling the missing side
with `NULL`. You'll also meet one of the classic SQL traps: a `WHERE` condition
that quietly turns your `LEFT JOIN` back into an inner join.
