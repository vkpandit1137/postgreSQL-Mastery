# Day 41 — Common Table Expressions (`WITH`)

> **Phase** 5 · Subqueries & CTEs
> **Level** Confident Beginner
> **Time** 90–120 minutes
> **Prerequisites** Days 01–40
> **New concepts** `WITH name AS (…)` · several CTEs in one query · a CTE referring to an earlier CTE · the column list `WITH t(a, b) AS …` · referencing a CTE more than once · CTE scope and name shadowing · the "nested subqueries → named steps" refactor · materialisation: inlining since PostgreSQL 12, `MATERIALIZED` / `NOT MATERIALIZED` · CTEs vs derived tables vs views

---

## Why this matters

Look back at Day 39's spend-band query: lines rolled up to orders, orders to
customers, customers to bands — three derived tables nested inside each other.
It works. It also reads **inside out**: to understand it you start at the
innermost parentheses and climb.

A **common table expression** (CTE) lets you write the same query **top to
bottom**, as a list of named steps:

```
WITH order_totals    AS (…),
     customer_totals AS (… uses order_totals …),
     banded          AS (… uses customer_totals …)
SELECT … FROM banded;
```

Nothing new is computed — but each step has a name, can be read on its own, and
can be tested on its own. In analytics code, most non-trivial queries are written
this way, and interviewers expect it: a candidate who writes a 40-line nested
query on a whiteboard is harder to follow than one who writes three named steps.

CTEs also come with a genuine performance question that senior interviews ask:
*does PostgreSQL compute each step once and store it, or fold it into the main
query?* The answer changed in PostgreSQL 12, and you'll see both behaviours today.

---

## Part 1 — One named step

```sql
WITH order_totals AS (
    SELECT order_id,
           sum(quantity * unit_price * (1 - discount_pct)) AS goods
    FROM   order_items
    GROUP  BY order_id
)
SELECT round(avg(goods), 2)                                AS mean_order,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY goods)  AS median_order
FROM   order_totals;
```

```
 mean_order | median_order
------------+--------------
     608.10 |      313.495
(1 row)
```

**What happened.** The documentation's definition: *`WITH` provides a way to
write auxiliary statements for use in a larger query … they can be thought of as
defining temporary tables that exist just for one query.*

1. `WITH order_totals AS ( … )` names a query. Nothing is output yet.
2. The main `SELECT` that follows uses `order_totals` exactly like a table.
3. When the statement finishes, `order_totals` is gone. It never existed in the
   database.

It's the same result as Day 39's derived-table version. The difference is only
where the inner query is written: **before** the main query, with a name, instead
of **inside** its `FROM` clause.

**The syntax:**

```sql
WITH cte_name AS (
    any SELECT
)
SELECT … FROM cte_name …;
```

- The CTE comes **before** the main statement, and the whole thing is **one**
  statement — one semicolon, at the very end.
- The CTE's columns are named by its `SELECT` list, so alias every computed
  column (`AS goods`).

### Filtering on a computed column, again

Day 21 left you repeating an expression in `HAVING` because `HAVING` can't see
the alias. With a CTE, the aggregate is just a column:

```sql
WITH t AS (
    SELECT order_id,
           count(*)                                          AS items,
           sum(quantity * unit_price * (1 - discount_pct))   AS total
    FROM   order_items
    GROUP  BY order_id
)
SELECT order_id, items, round(total, 2) AS total
FROM   t
WHERE  total > 1000 AND items > 1
ORDER  BY total DESC;
```

→ 9 orders, led by order 41 (2398.00). Day 21 promised this relief; here it is.

---

## Part 2 — A chain of steps

A CTE may refer to any CTE **defined before it** in the same `WITH` list.
Separate them with commas; write `WITH` only once.

"How many customers are high, mid and low spenders, excluding lost orders?"

```sql
WITH order_totals AS (
    SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
    FROM   order_items
    GROUP  BY order_id
),
customer_totals AS (
    SELECT o.customer_id, count(*) AS orders, sum(ot.goods) AS goods
    FROM   orders o
    JOIN   order_totals ot ON ot.order_id = o.order_id
    WHERE  o.status NOT IN ('cancelled', 'returned')
    GROUP  BY o.customer_id
),
banded AS (
    SELECT customer_id, orders, goods,
           CASE WHEN goods >= 2000 THEN 'high'
                WHEN goods >= 500  THEN 'mid'
                ELSE 'low'
           END AS band
    FROM   customer_totals
)
SELECT band,
       count(*)               AS customers,
       round(sum(goods), 2)   AS goods,
       round(avg(orders), 2)  AS avg_orders
FROM   banded
GROUP  BY band
ORDER  BY goods DESC;
```

```
 band | customers |  goods   | avg_orders
------+-----------+----------+------------
 high |         6 | 23634.77 |       4.33
 mid  |         8 |  9246.31 |       2.88
 low  |         5 |   859.87 |       1.20
(3 rows)
```

Read it top to bottom, like a recipe:

1. **`order_totals`** — one row per order, with its goods value (Day 34's
   pre-aggregation).
2. **`customer_totals`** — one row per customer, built from `order_totals`.
3. **`banded`** — the same rows with a band label.
4. **Main query** — one row per band.

Each step states its **grain** in its name. That's the habit that makes CTE
queries both readable and correct: if a step's name says "per customer", you can
check that its `GROUP BY` really is per customer.

### Developing a CTE query

The real advantage shows while you're *writing* the query. Build it one step at a
time, and test each step by pointing the final `SELECT` at it:

```sql
WITH order_totals AS (…),
     customer_totals AS (…)
SELECT * FROM customer_totals LIMIT 5;      -- check this step before adding the next
```

When `customer_totals` looks right, add `banded` and change the final `SELECT`.
A nested query can't be tested from the inside like this without taking it apart.

### The same query, nested

For comparison, Day 39's style for a similar three-level question:

```sql
SELECT band, count(*)
FROM   (SELECT customer_id,
               CASE WHEN n >= 5 THEN 'heavy'
                    WHEN n >= 3 THEN 'regular'
                    ELSE 'light'
               END AS band
        FROM   (SELECT customer_id, count(*) AS n
                FROM   orders
                GROUP  BY customer_id) AS c) AS b
GROUP  BY band
ORDER  BY 2 DESC;
```

→ regular 9, light 8, heavy 3. Correct, and you have to read it from the middle
outwards. Rewriting it as CTEs is problem 2 below.

---

## Part 3 — Using a step more than once

A derived table exists only where it's written; to use it twice, you'd write it
twice. A CTE has a name, so any later part of the query can refer to it — several
times.

"Departments whose average salary is above the average of all department
averages":

```sql
WITH dept AS (
    SELECT department, avg(salary) AS avg_salary, count(*) AS n
    FROM   employees
    GROUP  BY department
)
SELECT d.department, round(d.avg_salary, 2), d.n
FROM   dept d
WHERE  d.avg_salary > (SELECT avg(avg_salary) FROM dept)
ORDER  BY 2 DESC;
```

```
 department |   round   | n
------------+-----------+---
 Management | 185000.00 | 1
(1 row)
```

`dept` appears twice — once in `FROM`, once inside a scalar subquery. Month(s)
with the most orders, a query you wrote on Day 39 with the grouping repeated in a
subquery, becomes:

```sql
WITH monthly AS (
    SELECT date_trunc('month', order_date)::date AS m, count(*) AS n
    FROM   orders
    GROUP  BY 1
)
SELECT m, n
FROM   monthly
WHERE  n = (SELECT max(n) FROM monthly)
ORDER  BY 1;
```

→ 4 months with 5 orders each. The grouping logic is written **once**.

### Naming the columns in the header

Like a derived table's `AS t(a, b)`, a CTE can name its columns after its name:

```sql
WITH t(cat, avg_price) AS (
    SELECT category_id, avg(price) FROM products GROUP BY category_id
)
SELECT cat, round(avg_price, 2)
FROM   t
ORDER  BY 2 DESC
LIMIT  3;
```

→ categories 3, 4, 7. Handy when the inner query's expressions are long.

---

## Part 4 — Scope rules and the errors they produce

### A CTE can only see CTEs defined **before** it

```sql
WITH a AS (SELECT * FROM b),
     b AS (SELECT 1 AS x)
SELECT * FROM a;
```

```
ERROR:  relation "b" does not exist
```

When `a` is defined, `b` doesn't exist yet. Reorder the list. (The one exception
is `WITH RECURSIVE`, tomorrow, where a CTE refers to **itself**.)

### Names must be unique within one `WITH`

```sql
WITH a AS (SELECT 1), a AS (SELECT 2) SELECT * FROM a;
```

```
ERROR:  WITH query name "a" specified more than once
```

### ⚠️ A CTE can hide a real table

```sql
WITH orders AS (SELECT 1 AS order_id)
SELECT count(*) FROM orders;
```

```
 count
-------
     1
(1 row)
```

Not 60. Inside this statement, the name `orders` means the CTE, not the table.
No error, no warning. Never name a CTE after a real table — prefix or describe
(`order_totals`, `recent_orders`).

### A CTE is visible only in its own statement

After the semicolon it's gone. The next statement can't use it. If several
statements need the same logic, that's what a **view** is for (Day 89).

---

## Part 5 — What PostgreSQL does with a CTE: inline or materialise

There are two ways the database could run a CTE:

- **Materialise** it: compute the CTE's full result first, store it in memory (or
  on disk if large), and have the main query read the stored copy.
- **Inline** it: paste the CTE's query into the main query, as if you'd written a
  derived table, and let the planner optimise the whole thing together — for
  example, pushing a `WHERE` condition from the main query down into the CTE.

The documented rule for PostgreSQL 12 and later: *a non-recursive, side-effect-free
`WITH` query can be folded into the parent query by default when the parent query
references it just once.* When it's referenced **more than once**, it's
materialised. The PostgreSQL 12 release notes: *"Previously, CTEs were never
inlined and were always evaluated before the rest of the query."*

👀 Peek at the difference (`EXPLAIN` is Day 75 — just look at the shape):

```sql
EXPLAIN (COSTS OFF)
WITH t AS (SELECT * FROM orders)
SELECT * FROM t WHERE order_id = 5;
```

```
        QUERY PLAN
--------------------------
 Seq Scan on orders
   Filter: (order_id = 5)
(2 rows)
```

No trace of `t`: it was inlined, and the filter went straight onto `orders`.
Force materialisation:

```sql
EXPLAIN (COSTS OFF)
WITH t AS MATERIALIZED (SELECT * FROM orders)
SELECT * FROM t WHERE order_id = 5;
```

```
         QUERY PLAN
----------------------------
 CTE Scan on t
   Filter: (order_id = 5)
   CTE t
     ->  Seq Scan on orders
(4 rows)
```

Now all 60 orders are copied into `t` first (`CTE t`), and the filter runs on the
copy (`CTE Scan on t`). On 60 rows nobody notices. On a 60-million-row table with
an index on `order_id`, the inlined version finds order 5 through the index in a
millisecond; the materialised one copies 60 million rows first.

### The two keywords

| You write | PostgreSQL does | Use it when |
|---|---|---|
| `WITH t AS (…)` | inline if referenced once and side-effect-free; otherwise materialise | almost always |
| `WITH t AS MATERIALIZED (…)` | always compute once and store, even if referenced once | you deliberately want a fence: the step computed on its own, with no conditions pushed into it (for example when inlining produces a worse plan) |
| `WITH t AS NOT MATERIALIZED (…)` | always inline, even if referenced several times | several references, but each can use an index with its own filter |

The documentation gives one example on each side:

- **Materialising helps.** `WITH w AS (SELECT key, very_expensive_function(val) AS f
  FROM some_table)` joined to itself (`w AS w1 JOIN w AS w2 ON w1.f = w2.f`). Because
  `w` is referenced twice it's materialised by default, so the expensive function
  runs once per row, not twice.
- **Materialising hurts.** `WITH w AS (SELECT * FROM big_table)` joined to itself
  with `WHERE w2.key = 123`. Materialised by default, it copies the whole of
  `big_table` and joins the copy "without benefit of any index". Writing
  `WITH w AS NOT MATERIALIZED (…)` lets the filter reach `big_table` directly.

The docs also note that a CTE containing a volatile function (such as `random()`)
counts as having side effects, so it's never inlined, even when referenced once.

A step referenced twice is materialised automatically:

```sql
EXPLAIN (COSTS OFF)
WITH spend AS (
    SELECT o.customer_id, sum(oi.quantity) AS u
    FROM   orders o JOIN order_items oi ON oi.order_id = o.order_id
    GROUP  BY o.customer_id
)
SELECT s.customer_id FROM spend s WHERE s.u > (SELECT avg(u) FROM spend);
```

```
                      QUERY PLAN
-------------------------------------------------------
 CTE Scan on spend s
   Filter: ((u)::numeric > $1)
   CTE spend
     ->  HashAggregate
           Group Key: o.customer_id
           ->  Hash Join
                 Hash Cond: (oi.order_id = o.order_id)
                 ->  Seq Scan on order_items oi
                 ->  Hash
                       ->  Seq Scan on orders o
   InitPlan 2 (returns $1)
     ->  Aggregate
           ->  CTE Scan on spend
(13 rows)
```

The join and grouping happen **once** (`CTE spend`), and both uses read the
stored result (`CTE Scan on spend`, twice). That's the right trade here.

💡 **Why interviewers still ask about this.** Before PostgreSQL 12, every CTE was
an "optimisation fence": always materialised, and the planner couldn't push
conditions into it. Plenty of blog posts and production code still reflect that
era — some teams used CTEs deliberately as fences, others avoided CTEs for fear of
them. Knowing that it changed, in which version, and that `MATERIALIZED` restores
the old behaviour on purpose, is a strong senior-level answer.

---

## Part 6 — CTE, derived table, subquery, view: which?

| Tool | Scope | Reuse within a query | Readability | Day |
|---|---|---|---|---|
| Scalar / `IN` / `EXISTS` subquery | one expression | no | fine when short | 36–38 |
| Derived table | one `FROM` item | no | nests inward | 39 |
| CTE | one statement | yes, by name | top to bottom | today |
| View | the whole database, until dropped | yes, by any query | a named, stored query | 89 |

Rules of thumb:

- Short, single-use logic → an inline subquery is fine.
- More than one level of nesting, or a step you'll refer to twice → CTE.
- The same logic needed by several queries or several people → a view.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | A CTE refers to one defined later | `relation "…" does not exist` | Order steps so each uses only earlier ones |
| 2 | Two CTEs with the same name | `WITH query name "…" specified more than once` | Unique names |
| 3 | A CTE named like a real table | Silently hides the table | Never reuse a table name |
| 4 | Semicolon after a CTE | The `WITH` becomes an incomplete statement | One semicolon, at the end of the main query |
| 5 | Unnamed computed column | Called `?column?`, `sum`, `count` | Alias it, or use `WITH t(a, b)` |
| 6 | Expecting a CTE to persist | Gone after the statement | A view (Day 89) or a table |
| 7 | Assuming every CTE is an optimisation fence | True only before PostgreSQL 12 | Inlined when referenced once; `MATERIALIZED` if you want a fence |
| 8 | `MATERIALIZED` on a single-use CTE with a selective outer filter | Copies everything, can't use indexes | Leave it inlined |
| 9 | Steps whose names don't state their grain | Fan-out hides between steps | Name steps by grain: `order_totals`, `customer_totals` |

---

## Interview angles

- **Junior** — "What's a CTE?" → A named query defined with `WITH` at the start
  of a statement, used like a table in that statement only.
- **Junior** — "Rewrite this nested query with CTEs." → One CTE per level,
  innermost first.
- **Mid** — "CTE vs subquery?" → Same power for single use; a CTE is named,
  reads top-down, can be referenced several times, and is easier to test step by
  step. Mention materialisation.
- **Mid** — "CTE vs view?" → A CTE lives for one statement; a view is stored in
  the database and usable by any query.
- **Senior** — "Are CTEs an optimisation fence in PostgreSQL?" → Before 12,
  always. Since 12, a side-effect-free, non-recursive CTE referenced once is
  inlined; one referenced several times is materialised. `MATERIALIZED` /
  `NOT MATERIALIZED` override the default. Explain when each helps.
- **Senior** — "A report built from a CTE got 100× slower when someone added a
  second reference to the CTE. Why?" → The second reference made PostgreSQL
  materialise it, so the outer filter could no longer be pushed down into an
  indexed scan; `NOT MATERIALIZED` restores inlining.

### 🏢 Reported in real interviews

- **Amazon** — StrataScratch's analysis of Amazon's SQL questions says nearly 70%
  involve several tables and need joins, CTEs or subqueries. Expect to be asked to
  structure a multi-step answer; CTEs are the readable way to do it.
- **Snapchat** (reported, Nick Singh's list) — *"The active-user count of daily
  cohorts."* A classic multi-step CTE: step 1, each user's first day; step 2,
  activity joined to it; step 3, the counts. Section B, problem 16 is the same shape
  over customers' first-order quarters.
- **Microsoft, Meta** (reported) — the multi-level aggregation questions from Day
  39 (mean/median/mode per user, distribution of posts per user) are routinely
  written with a CTE in model answers.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| `OFFSET 0` fence | A trick that stops the planner merging a subquery into the outer query, so its conditions are evaluated in a fixed place. | — | Day 80 |
| view / materialized view | A saved query you can select from like a table; a *materialized* view also stores its result. | — | Day 89 |

---

## Practice

> **Available:** everything from Days 1–40, plus `WITH` (non-recursive),
> several CTEs, column lists, `MATERIALIZED` / `NOT MATERIALIZED`.
>
> **Not available:** `WITH RECURSIVE` (tomorrow), `LATERAL`, window functions.

### Section A — Drill (new concept only)

1. Products whose unit margin (`price - cost`) exceeds 200, computing the margin
   in a CTE.
2. Rewrite Part 2's nested heavy/regular/light query as CTEs. Then give the
   histogram of orders per customer from a CTE.
3. Products priced above the overall average, with the average in a CTE.
4. Products priced above their own category's average, with the category averages
   in a CTE.
5. Goods value of each of customer 3's orders, using an `order_totals` CTE.
6. German customers with order and review counts, using two CTEs.
7. Employees earning more than their department's average (CTE of averages).
8. Departments with more than one person, naming the CTE's columns in its header.
9. The month(s) with the most orders, using the CTE twice.
10. Orders worth more than three times the average order, with a CTE for the
    totals and another for the average.
11. Write three chained CTEs — `a` (a literal 1), `b` (a + 1), `c` (b × 10) — and
    select all three.
12. Run `WITH orders AS (SELECT 1 AS order_id) SELECT count(*) FROM orders;`.
    Explain the result.

### Section B — Combination (with Days 01–40)

13. Top five customers by goods (excluding cancelled and returned orders), with
    order count and last order date — three steps.
14. For the first half of 2024, per month: orders, goods and average order value.
15. Each category's share of total revenue, with the total in its own CTE.
16. Customers by the quarter of their first order (a cohort count).
17. The distribution of lines per order, with percentages.
18. Electronics products with units sold, review count and average rating (two
    pre-aggregated CTEs).
19. The salesperson(s) with the most orders, using a CTE of per-person counts.
20. How many customers spent more than the median customer, and how many didn't?
21. Reviews written by customers who never bought the product, using a
    `buyers` CTE and an anti-join.
22. Active customers with no order in the 180 days up to 2025-07-07, with a
    `recent` CTE.
23. For customers 1–6: the category they spent most on (excluding cancelled and
    returned orders) — ties kept.
24. Salespeople with their order counts and their manager's first name.

### Section C — Recall (Days 26, 34, 37, 38, 39)

25. (Day 38) Products that have sold but had no sales in 2025.
26. (Day 39) The average number of order lines per product.
27. (Day 37) Customers whose most recent order was before July 2024.
28. (Day 34) Suppliers whose products have sold more than 3000 in goods, with the
    number of distinct products sold and the revenue.
29. (Day 26) Translate the relational-algebra expression
    π<sub>first_name, last_name</sub>(σ<sub>country = 'Germany' ∧ is_active</sub>(customers))
    into SQL.

### Section D — Challenge

30. Customers whose total spend is above the average customer's spend — a CTE
    referenced twice. 👀 Peek at the plan with `EXPLAIN (COSTS OFF)`. Is the CTE
    inlined or materialised? Why?
31. Rewrite Day 35's Report 3 (category performance) with CTEs, one per input
    (sales, reviews, total). Which version would you rather maintain?
32. Explain why adding `MATERIALIZED` to Part 5's first example would be a bad idea
    on a large table, and give one situation where `MATERIALIZED` is the right call.
33. A colleague's query starts `WITH order_items AS (SELECT * FROM order_items
    WHERE discount_pct > 0) …`. What goes wrong?

---

## Solutions

### Section A

**1.**
```sql
WITH m AS (
    SELECT product_name, price - cost AS margin FROM products
)
SELECT product_name, margin
FROM   m
WHERE  margin > 200
ORDER  BY margin DESC;
```
→ Laptop Pro 14 499.00, Laptop Air 13 and Smartphone X 299.00.

**2.**
```sql
WITH counts AS (
    SELECT customer_id, count(*) AS n FROM orders GROUP BY customer_id
),
banded AS (
    SELECT customer_id,
           CASE WHEN n >= 5 THEN 'heavy'
                WHEN n >= 3 THEN 'regular'
                ELSE 'light'
           END AS band
    FROM   counts
)
SELECT band, count(*) FROM banded GROUP BY band ORDER BY 2 DESC;
```
→ regular 9, light 8, heavy 3. The histogram:
```sql
WITH c AS (SELECT customer_id, count(*) AS n FROM orders GROUP BY customer_id)
SELECT n, count(*) FROM c GROUP BY n ORDER BY n;
```
→ 1: 5, 2: 3, 3: 6, 4: 3, 6: 2, 7: 1.

**3.**
```sql
WITH avg_price AS (SELECT avg(price) AS a FROM products)
SELECT p.product_name, p.price
FROM   products p, avg_price
WHERE  p.price > avg_price.a
ORDER  BY p.price DESC;
```
→ 7 products. The comma in `FROM products p, avg_price` is a cross join with the
one-row CTE (Day 27's comma join — fine here because the product is intended).

**4.**
```sql
WITH cat AS (
    SELECT category_id, avg(price) AS a FROM products GROUP BY category_id
)
SELECT p.product_name, p.category_id, p.price
FROM   products p
JOIN   cat ON cat.category_id = p.category_id
WHERE  p.price > cat.a
ORDER  BY p.category_id, p.price DESC;
```
→ 11 products — Day 38's correlated version, as a join to a named step.

**5.**
```sql
WITH og AS (
    SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
    FROM   order_items GROUP BY order_id
)
SELECT o.order_id, round(og.goods, 2)
FROM   orders o
JOIN   og ON og.order_id = o.order_id
WHERE  o.customer_id = 3
ORDER  BY 1;
```
→ 7 orders.

**6.**
```sql
WITH oc AS (SELECT customer_id, count(*) AS orders  FROM orders  GROUP BY customer_id),
     rc AS (SELECT customer_id, count(*) AS reviews FROM reviews GROUP BY customer_id)
SELECT c.first_name,
       COALESCE(oc.orders, 0)  AS orders,
       COALESCE(rc.reviews, 0) AS reviews
FROM   customers c
LEFT JOIN oc ON oc.customer_id = c.customer_id
LEFT JOIN rc ON rc.customer_id = c.customer_id
WHERE  c.country = 'Germany'
ORDER  BY 1;
```
→ Anna 6/4, Hannah 0/0, Lucas 1/0, Tom 2/1. Day 34's pattern, with the two
pre-aggregations named at the top.

**7.**
```sql
WITH d AS (SELECT department, avg(salary) AS a FROM employees GROUP BY department)
SELECT e.first_name, e.department
FROM   employees e
JOIN   d ON d.department = e.department
WHERE  e.salary > d.a
ORDER  BY 2, 1;
```
→ Marcus, Tom, Aiko, Priya.

**8.**
```sql
WITH t(dept, headcount) AS (
    SELECT department, count(*) FROM employees GROUP BY department
)
SELECT dept, headcount FROM t WHERE headcount > 1 ORDER BY 2 DESC, 1;
```
→ Sales 5, Support 3, Warehouse 3.

**9.** Part 3's `monthly` query → March, April, July, November 2024.

**10.**
```sql
WITH og AS (
    SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
    FROM   order_items GROUP BY order_id
),
stats AS (SELECT avg(goods) AS mean FROM og)
SELECT og.order_id, round(og.goods, 2)
FROM   og, stats
WHERE  og.goods > 3 * stats.mean
ORDER  BY 2 DESC;
```
→ orders 41, 25, 13, 56, 2. `stats` builds on `og`, and `og` is used twice — so
it's materialised.

**11.**
```sql
WITH a AS (SELECT 1 AS x),
     b AS (SELECT x + 1 AS y FROM a),
     c AS (SELECT y * 10 AS z FROM b)
SELECT * FROM a, b, c;
```
→ `1 | 2 | 20`.

**12.** → 1. The CTE named `orders` hides the real table for the whole statement.

### Section B

**13.**
```sql
WITH og AS (
    SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
    FROM   order_items GROUP BY order_id
),
ct AS (
    SELECT o.customer_id, sum(og.goods) AS goods, count(*) AS orders,
           max(o.order_date) AS last_order
    FROM   orders o
    JOIN   og ON og.order_id = o.order_id
    WHERE  o.status NOT IN ('cancelled', 'returned')
    GROUP  BY o.customer_id
)
SELECT c.first_name, c.last_name, round(ct.goods, 2) AS goods, ct.orders, ct.last_order
FROM   customers c
JOIN   ct ON ct.customer_id = c.customer_id
ORDER  BY ct.goods DESC
LIMIT  5;
```
→ Emily 5624.98, Fatima 4854.10, James 4494.21, Michael 3612.39, Olivia 2944.10.

**14.**
```sql
WITH og AS (
    SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
    FROM   order_items GROUP BY order_id
),
m AS (
    SELECT date_trunc('month', o.order_date)::date AS month,
           count(*) AS orders, sum(og.goods) AS goods
    FROM   orders o JOIN og ON og.order_id = o.order_id
    GROUP  BY 1
)
SELECT month, orders, round(goods, 2) AS goods, round(goods / orders, 2) AS aov
FROM   m
WHERE  month < '2024-07-01'
ORDER  BY 1;
```
→ 6 months; March 2024 has the highest average order (793.40).

**15.**
```sql
WITH cs AS (
    SELECT p.category_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS rev
    FROM   order_items oi JOIN products p ON p.product_id = oi.product_id
    GROUP  BY 1
),
total AS (SELECT sum(rev) AS t FROM cs)
SELECT cat.category_name, round(cs.rev, 2), round(100 * cs.rev / total.t, 1) AS pct
FROM   cs
JOIN   categories cat ON cat.category_id = cs.category_id
CROSS JOIN total
ORDER  BY 3 DESC;
```
→ Laptops 48.4% … Programming 2.4%. The total is computed from `cs` itself, so
the parts are guaranteed to add up to it.

**16.**
```sql
WITH first_orders AS (
    SELECT customer_id, min(order_date) AS first_date FROM orders GROUP BY customer_id
)
SELECT to_char(first_date, 'YYYY-"Q"Q') AS cohort, count(*)
FROM   first_orders
GROUP  BY 1
ORDER  BY 1;
```
→ 2024-Q1 11, 2024-Q2 6, 2024-Q3 1, 2025-Q1 1, 2025-Q2 1. Most customers placed
their first order in the first quarter of trading.

**17.**
```sql
WITH lines AS (SELECT order_id, count(*) AS n FROM order_items GROUP BY order_id)
SELECT n AS lines, count(*) AS orders,
       round(100.0 * count(*) / (SELECT count(*) FROM lines), 1) AS pct
FROM   lines
GROUP  BY n
ORDER  BY n;
```
→ 1: 35.0%, 2: 58.3%, 3: 3.3%, 4: 3.3%.

**18.**
```sql
WITH rated AS (SELECT product_id, count(*) AS n, avg(rating) AS a FROM reviews GROUP BY product_id),
     sold  AS (SELECT product_id, sum(quantity) AS units FROM order_items GROUP BY product_id)
SELECT p.product_name,
       COALESCE(s.units, 0) AS units,
       COALESCE(r.n, 0)     AS reviews,
       round(r.a, 2)        AS avg_rating
FROM   products p
LEFT JOIN sold  s ON s.product_id = p.product_id
LEFT JOIN rated r ON r.product_id = p.product_id
WHERE  p.category_id = 1
ORDER  BY units DESC;
```
→ Smart Watch 7 units and no reviews; only the headphones have a review.

**19.**
```sql
WITH emp_orders AS (
    SELECT employee_id, count(*) AS n
    FROM   orders WHERE employee_id IS NOT NULL
    GROUP  BY employee_id
),
best AS (SELECT max(n) AS top FROM emp_orders)
SELECT e.first_name, eo.n
FROM   emp_orders eo
JOIN   best ON best.top = eo.n
JOIN   employees e ON e.employee_id = eo.employee_id;
```
→ Lucia, 17.

**20.**
```sql
WITH spend AS (
    SELECT o.customer_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM   orders o JOIN order_items oi ON oi.order_id = o.order_id
    GROUP  BY o.customer_id
),
stats AS (SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY goods) AS median FROM spend)
SELECT count(*) FILTER (WHERE goods >  median) AS above_median,
       count(*) FILTER (WHERE goods <= median) AS at_or_below
FROM   spend, stats;
```
→ 10 and 10 — as a median should split an even number of customers.

**21.**
```sql
WITH buyers AS (
    SELECT DISTINCT o.customer_id, oi.product_id
    FROM   orders o JOIN order_items oi ON oi.order_id = o.order_id
)
SELECT r.review_id, r.customer_id, r.product_id
FROM   reviews r
LEFT JOIN buyers b ON b.customer_id = r.customer_id AND b.product_id = r.product_id
WHERE  b.customer_id IS NULL;
```
→ review 21. Naming "who bought what" as a step makes the anti-join read like the
sentence.

**22.**
```sql
WITH recent AS (
    SELECT DISTINCT customer_id FROM orders WHERE order_date >= DATE '2025-07-07' - 180
)
SELECT c.first_name, c.last_name
FROM   customers c
WHERE  c.is_active AND c.customer_id NOT IN (SELECT customer_id FROM recent)
ORDER  BY 2;
```
→ 14 customers. The `NOT IN` is safe because `orders.customer_id` is `NOT NULL`
(Day 37) — `NOT EXISTS` would be the more defensive habit.

**23.**
```sql
WITH cat_spend AS (
    SELECT o.customer_id, p.category_id,
           sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS spend
    FROM   orders o
    JOIN   order_items oi ON oi.order_id   = o.order_id
    JOIN   products p     ON p.product_id  = oi.product_id
    WHERE  o.status NOT IN ('cancelled', 'returned')
    GROUP  BY 1, 2
),
best AS (
    SELECT customer_id, max(spend) AS top FROM cat_spend GROUP BY customer_id
)
SELECT cs.customer_id, cat.category_name, round(cs.spend, 2)
FROM   cat_spend cs
JOIN   best b         ON b.customer_id = cs.customer_id AND b.top = cs.spend
JOIN   categories cat ON cat.category_id = cs.category_id
WHERE  cs.customer_id <= 6
ORDER  BY 1;
```
→ 1 Electronics, 2 Phones, 3 Laptops, 4 Laptops (1099 — without the status filter
it would be 2198, counting Liu's cancelled order), 5 Electronics, 6 Laptops.

**24.**
```sql
WITH sales AS (
    SELECT e.employee_id, e.first_name, e.manager_id, count(o.order_id) AS orders
    FROM   employees e
    LEFT JOIN orders o ON o.employee_id = e.employee_id
    GROUP  BY e.employee_id
)
SELECT s.first_name, s.orders, m.first_name AS manager
FROM   sales s
JOIN   employees m ON m.employee_id = s.manager_id
WHERE  s.orders > 0
ORDER  BY s.orders DESC;
```
→ Lucia 17, Tom 16, Omar 11, Liam 10 — all managed by Marcus.

### Section C

**25.**
```sql
SELECT p.product_name
FROM   products p
WHERE  NOT EXISTS (SELECT 1 FROM order_items oi JOIN orders o ON o.order_id = oi.order_id
                   WHERE  oi.product_id = p.product_id AND o.order_date >= '2025-01-01')
  AND  EXISTS     (SELECT 1 FROM order_items oi WHERE oi.product_id = p.product_id)
ORDER  BY 1;
```
→ 10 products.

**26.**
```sql
SELECT round(avg(n), 2)
FROM   (SELECT product_id, count(*) AS n FROM order_items GROUP BY product_id) AS t;
```
→ 4.77 (over the 22 products that have sold).

**27.**
```sql
SELECT c.first_name, c.last_name
FROM   customers c
WHERE  c.customer_id IN (SELECT customer_id FROM orders
                         GROUP  BY customer_id HAVING max(order_date) < '2024-07-01')
ORDER  BY 2;
```
→ Marie Dubois, Peter Novak, Carlos Silva.

**28.**
```sql
SELECT s.supplier_name,
       count(DISTINCT oi.product_id) AS products_sold,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS revenue
FROM   suppliers s
JOIN   products p     ON p.supplier_id = s.supplier_id
JOIN   order_items oi ON oi.product_id = p.product_id
GROUP  BY s.supplier_id, s.supplier_name
HAVING sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) > 3000
ORDER  BY revenue DESC;
```
```
   supplier_name    | products_sold | revenue
--------------------+---------------+----------
 TechSource Global  |             3 | 16604.40
 Pacific Components |             5 | 12277.20
 Atlas Furniture Co |             2 |  3216.10
(3 rows)
```
`count(DISTINCT …)` because each product appears on many order lines.

**29.** σ is `WHERE`, π is the `SELECT` list:
```sql
SELECT first_name, last_name
FROM   customers
WHERE  country = 'Germany' AND is_active;
```
→ 4 rows (Anna, Hannah, Lucas, Tom). Strictly, π removes duplicates (relations are
sets), so the exact translation is `SELECT DISTINCT`. It makes no difference here,
but that's the set-vs-bag point from Days 26 and 33.

### Section D

**30.**
```sql
WITH spend AS (
    SELECT o.customer_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM   orders o JOIN order_items oi ON oi.order_id = o.order_id
    GROUP  BY o.customer_id
)
SELECT s.customer_id, round(s.goods, 2)
FROM   spend s
WHERE  s.goods > (SELECT avg(goods) FROM spend)
ORDER  BY 2 DESC;
```
→ 7 customers (3, 20, 6, 19, 10, 4, 9). The plan shows `CTE spend` computed once
and two `CTE Scan on spend` nodes: it's **materialised**, because it's referenced
twice. That's the right choice here — the join and grouping run once instead of
twice.

**31.** One way:
```sql
WITH sales AS (
    SELECT p.category_id,
           sum(oi.quantity) AS units,
           sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS revenue,
           sum(oi.quantity * (oi.unit_price * (1 - oi.discount_pct) - p.cost)) AS profit
    FROM   order_items oi
    JOIN   orders o   ON o.order_id   = oi.order_id
    JOIN   products p ON p.product_id = oi.product_id
    WHERE  o.status NOT IN ('cancelled', 'returned')
    GROUP  BY p.category_id
),
review_stats AS (
    SELECT p.category_id, count(*) AS reviews, round(avg(r.rating), 2) AS avg_rating
    FROM   reviews r JOIN products p ON p.product_id = r.product_id
    GROUP  BY p.category_id
),
total AS (SELECT sum(revenue) AS t FROM sales)
SELECT cat.category_name, s.units, round(s.revenue, 2) AS revenue,
       round(100.0 * s.revenue / total.t, 1)          AS pct_revenue,
       round(100.0 * s.profit / NULLIF(s.revenue, 0), 1) AS margin_pct,
       rs.reviews, rs.avg_rating
FROM   sales s
JOIN   categories cat     ON cat.category_id = s.category_id
LEFT JOIN review_stats rs ON rs.category_id  = s.category_id
CROSS JOIN total
ORDER  BY revenue DESC;
```
→ the same 7 rows as Day 35's report (Laptops 49.0%, margin 24.6%). A bonus: the
total is now computed **from `sales`**, so it can't drift from the parts —
Day 35's version had to repeat the status filter in two places.

**32.** Materialising copies every order into the CTE before the filter runs, so an
index on `order_id` can't be used — you read the whole table to return one row.
A CTE referenced several times is already materialised by default, so you rarely need
the keyword for that. `MATERIALIZED` is the right call when a CTE is referenced
**once** and you deliberately want a fence: compute this step on its own, with no
conditions pushed into it. Use it when inlining gives a worse plan, which you'll learn
to diagnose in Phase 9.

**33.** The CTE named `order_items` hides the real table for the rest of the
statement. Every later reference to `order_items` — including ones meant to see
*all* lines — silently gets only the discounted lines. Name it `discounted_lines`.

---

## Day 41 Checklist

- [ ] I can write a query with one CTE, and with a chain of CTEs
- [ ] I know a CTE can only refer to CTEs defined before it
- [ ] I name each step by its grain
- [ ] I can test a CTE query step by step
- [ ] I can reference a CTE more than once
- [ ] I never name a CTE after a real table
- [ ] **I know CTEs are inlined when referenced once (PostgreSQL 12+) and
      materialised otherwise**
- [ ] I know when `MATERIALIZED` and `NOT MATERIALIZED` help
- [ ] I can choose between a subquery, a derived table, a CTE and a view

---

## What's next

**Day 42 — Recursive CTEs, part 1.** A CTE that refers to **itself**: `WITH
RECURSIVE`. You'll learn how PostgreSQL actually runs one (an anchor, then a loop
over a working table), how to make sure it stops, and how to generate sequences of
numbers and dates, both recursively and with `generate_series` in `FROM`. Day 43
then points the same machinery at trees: the category hierarchy and the org chart.
