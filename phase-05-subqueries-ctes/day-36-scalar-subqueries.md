# Day 36 — Scalar Subqueries

> **Phase** 5 · Subqueries & CTEs
> **Level** Confident Beginner
> **Time** 90–120 minutes
> **Prerequisites** Days 01–35
> **New concepts** Subquery · scalar subquery (one row, one column) · scalar subqueries in `WHERE`, `SELECT`, `HAVING` and inside expressions · "more than one row returned" and "must return only one column" errors · zero rows → `NULL` · nested subqueries · scalar subquery vs one-row derived table · lookup-by-name subqueries

---

## Why this matters

Since Day 19 you have wanted to write:

```
products priced above the average price
```

and been told "`WHERE` can't see aggregates". You worked around it by reading
the average and typing it in by hand (Day 19), by hard-coding a total (Day 24),
and on Day 34 by cross-joining a one-row derived table.

Today you write it directly. A **subquery** is a complete `SELECT` inside
another statement, in parentheses. When it returns **exactly one value**, it can
go anywhere a single value can — in `WHERE`, in the `SELECT` list, in `HAVING`,
inside arithmetic. It's the most natural way to say "compared with this other
number", and it's the first rung of Phase 5's ladder: subqueries, then `IN`/
`ANY`/`ALL`, `EXISTS` and correlation, derived tables, CTEs, recursion.

---

## Part 1 — A query inside a query

```sql
SELECT product_name, price
FROM   products
WHERE  price > (SELECT avg(price) FROM products)
ORDER  BY price DESC;
```

```
   product_name   |  price
------------------+---------
 Laptop Pro 14    | 1899.00
 Laptop Air 13    | 1099.00
 Smartphone X     |  999.00
 Smartphone Mini  |  699.00
 Budget Laptop 15 |  549.00
 Standing Desk    |  499.00
 Tablet 10        |  429.00
(7 rows)
```

**What happened.**

1. PostgreSQL evaluates the inner query `(SELECT avg(price) FROM products)` —
   one row, one column: `325.2152…`.
2. That value replaces the parentheses. The outer query is now effectively
   `WHERE price > 325.2152…`.
3. The outer query runs as usual.

The documentation's definition: *a scalar subquery is an ordinary `SELECT`
query in parentheses that returns exactly one row with one column.* "Scalar"
means "a single value" — as opposed to a set of rows.

Compare Day 19's workaround — run the average, read it, type `325.22` into a
second query. That breaks the moment a price changes. The subquery is recomputed
every time the query runs.

And compare Day 34's version:

```sql
SELECT p.product_name
FROM   products p
CROSS JOIN (SELECT avg(price) AS a FROM products) AS t
WHERE  p.price > t.a
ORDER  BY p.price DESC;
```

Same 7 rows. The derived table is a *table* you join; the scalar subquery is a
*value* you use. When you need one number in one place, the scalar subquery says
it more directly.

---

## Part 2 — Where a scalar subquery can go

Anywhere an expression can go.

### In the `SELECT` list

```sql
SELECT product_name, price,
       round((SELECT avg(price) FROM products), 2)          AS avg_price,
       round(price - (SELECT avg(price) FROM products), 2)  AS diff
FROM   products
WHERE  category_id = 3
ORDER  BY price DESC;
```

```
   product_name   |  price  | avg_price |  diff
------------------+---------+-----------+---------
 Laptop Pro 14    | 1899.00 |    325.22 | 1573.78
 Laptop Air 13    | 1099.00 |    325.22 |  773.78
 Budget Laptop 15 |  549.00 |    325.22 |  223.78
(3 rows)
```

The same value on every row, and usable inside arithmetic.

### Inside an aggregate expression — percent of total, again

```sql
SELECT department,
       sum(salary) AS payroll,
       round(100.0 * sum(salary) / (SELECT sum(salary) FROM employees), 1) AS pct
FROM   employees
GROUP  BY department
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

Day 24 hard-coded `798500`; Day 34 cross-joined a total. This is the third and
shortest version — and note that `t.total` no longer needs to be in `GROUP BY`:
a scalar subquery isn't a column of the grouped rows, it's a constant.

### In `HAVING`

Categories whose average price is above the overall average:

```sql
SELECT category_id, round(avg(price), 2)
FROM   products
GROUP  BY category_id
HAVING avg(price) > (SELECT avg(price) FROM products)
ORDER  BY 2 DESC;
```

→ categories 3 (1182.33) and 4 (665.67).

### Looking up a value in another table

Who placed order 13? Day 26 did it in two queries; a scalar subquery does it in
one:

```sql
SELECT first_name, last_name
FROM   customers
WHERE  customer_id = (SELECT customer_id FROM orders WHERE order_id = 13);
```

```
 first_name | last_name
------------+-----------
 Michael    | O'Connor
(1 row)
```

A very common real use: filter by a **name** you know, via the id you don't.

```sql
SELECT product_name
FROM   products
WHERE  category_id = (SELECT category_id FROM categories WHERE category_name = 'Kitchen')
ORDER  BY 1;
```

→ Blender 500W, Chef Knife, Coffee Maker. (A join would work too; the subquery
reads more like the question.)

---

## Part 3 — The "exactly one" contract

A scalar subquery promises one row and one column. Break the promise and
PostgreSQL stops.

### More than one row

```sql
SELECT product_name
FROM   products
WHERE  price > (SELECT price FROM products WHERE category_id = 3);
```

```
ERROR:  more than one row returned by a subquery used as an expression
```

There are three laptops; `price > {1899, 1099, 549}` has no single meaning. You
must decide what you meant:

- greater than the **cheapest** laptop → `(SELECT min(price) …)`;
- greater than **every** laptop → `(SELECT max(price) …)`, or `> ALL (…)` (Day 37);
- greater than **any** laptop → `> ANY (…)` (Day 37).

⚠️ **The dangerous variant.** This error happens *at run time, depending on the
data*. A subquery that returns one row today can return two tomorrow:

```sql
SELECT first_name
FROM   customers
WHERE  customer_id = (SELECT customer_id FROM orders WHERE shipping_country = 'Germany');
```

```
ERROR:  more than one row returned by a subquery used as an expression
```

If Germany had exactly one order, this query would "work" — until the day a second
German order arrived and a production job failed at 3 a.m. **Only rely on a
scalar subquery returning one row when something guarantees it**: an aggregate
with no `GROUP BY` (always exactly one row), or a lookup on a primary key or
unique column.

### More than one column

```sql
SELECT product_name
FROM   products
WHERE  price > (SELECT price, cost FROM products WHERE product_id = 1);
```

```
ERROR:  subquery must return only one column
```

### Zero rows → `NULL`

```sql
SELECT product_name,
       (SELECT price FROM products WHERE product_id = 999) AS missing
FROM   products
WHERE  product_id = 1;
```

```
 product_name  | missing
---------------+---------
 Laptop Pro 14 |       ␀
(1 row)
```

No error — the documentation: *if the subquery returns no rows, there is no
error; the scalar result is taken to be null.* And then every Day 9 rule applies:

```sql
SELECT count(*)
FROM   products
WHERE  price > (SELECT price FROM products WHERE product_id = 999);      -- 0
```

`price > NULL` is `UNKNOWN` for every row, so nothing passes. An empty subquery
**silently empties your result**. Aggregates behave the same way: `avg` over no
rows is `NULL` (Day 19), so `price > (SELECT avg(price) FROM products WHERE
category_id = 999)` also returns nothing. Guard with `COALESCE((SELECT …), 0)` if
"no value" should mean a default.

> **Rule:** a scalar subquery returns exactly one value, `NULL` if there are no
> rows, and an **error** if there are several. Make it return one row by
> construction — an aggregate or a key lookup — not by luck.

---

## Part 4 — Classic uses

### The row with the extreme value

"Which product is the most expensive?" `max(price)` gives the price, not the
product. The subquery finds the price; the outer query finds the rows that have
it:

```sql
SELECT product_name, price
FROM   products
WHERE  price = (SELECT max(price) FROM products);
```

→ Laptop Pro 14. This returns **every** row that ties for the maximum — which
`ORDER BY price DESC LIMIT 1` would not. The latest order:

```sql
SELECT order_id, customer_id, order_date
FROM   orders
WHERE  order_date = (SELECT max(order_date) FROM orders);
```

→ order 60 (2025-07-07).

### The second-highest value — version 2

On Day 32 you found the second-highest salary with a self join. With a nested
scalar subquery:

```sql
SELECT max(salary)
FROM   employees
WHERE  salary < (SELECT max(salary) FROM employees);
```

→ 98000.00. "The highest salary that is below the highest salary." And Day 5 gives
a third way: `SELECT DISTINCT salary FROM employees ORDER BY salary DESC OFFSET 1
LIMIT 1;` → 98000.00. 🎯 Interviewers ask for several; know how each behaves when
the table has fewer than two distinct salaries (`max` returns `NULL`; `OFFSET`
returns no row).

### Subqueries inside subqueries

The third-highest salary: nest once more.

```sql
SELECT max(salary)
FROM   employees
WHERE  salary < (SELECT max(salary) FROM employees
                 WHERE  salary < (SELECT max(salary) FROM employees));
```

→ 76000.00. Nesting works to any depth, evaluated from the inside out — but past
two levels it becomes hard to read. Day 41's CTEs and Day 47's `DENSE_RANK`
exist precisely for this.

### Several independent numbers in one row

```sql
SELECT (SELECT count(*) FROM customers)   AS customers,
       (SELECT count(*) FROM orders)      AS orders,
       (SELECT count(*) FROM order_items) AS order_items,
       (SELECT round(sum(amount), 2) FROM payments WHERE status = 'captured') AS captured;
```

```
 customers | orders | order_items | captured
-----------+--------+-------------+----------
        24 |     60 |         105 | 34326.38
(1 row)
```

A `SELECT` with no `FROM` (Day 2) whose columns are scalar subqueries — each
reads its own table, so nothing can fan out. That's Day 35's executive-summary
report in its simplest form.

---

## Part 5 — What's coming: subqueries that refer to the outer row

Every subquery today is **independent**: it would give the same answer if you ran
it on its own, so PostgreSQL computes it once. A subquery can also refer to the
**current row of the outer query** — "the average price *of this product's
category*" — in which case it's re-evaluated for each outer row. The documentation
calls these **correlated subqueries**, and they're Day 38. For today, every inner
query must stand alone.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Subquery returns several rows | `more than one row returned by a subquery used as an expression` | Aggregate, key lookup, or `IN`/`ANY`/`ALL` (Day 37) |
| 2 | It returns one row *today* | Fails later when data grows | Guarantee one row by construction |
| 3 | Subquery selects two columns | `subquery must return only one column` | One column |
| 4 | Subquery returns no rows | `NULL`, and comparisons with it drop every row | Expect it; `COALESCE` if a default makes sense |
| 5 | `ORDER BY … LIMIT 1` to "make it one row" | Hides ties and hides a wrong question | Use `max`/`min`, or ask what you meant |
| 6 | Deep nesting | Unreadable | CTEs (Day 41), window functions (Day 47) |
| 7 | Hard-coding a value the database could compute | Silently wrong when data changes | Scalar subquery |

---

## Interview angles

- **Junior** — "Employees who earn more than the average." →
  `WHERE salary > (SELECT avg(salary) FROM employees)`.
- **Junior** — "Why can't I write `WHERE salary > avg(salary)`?" → `WHERE` runs
  before aggregation (Day 21); compute the average in a subquery.
- **Mid** — "Second-highest salary." → `max(salary) WHERE salary < (SELECT
  max(salary) …)`; mention `OFFSET 1 LIMIT 1` on `DISTINCT` salaries, the Day 32
  self join, and `DENSE_RANK` (Day 47); discuss ties and "fewer than two rows".
- **Mid** — "What happens if a scalar subquery returns no rows? Several rows?" →
  `NULL`; a run-time error.
- **Senior** — "A nightly job started failing with 'more than one row returned by
  a subquery'. What happened?" → The data changed so a lookup that used to be
  unique no longer is — often a missing unique constraint. Fix the query *and*
  add the constraint (Day 55).
- **Senior** — "Is an uncorrelated subquery executed once per row?" → No:
  PostgreSQL evaluates an uncorrelated scalar subquery once (an **InitPlan** in
  `EXPLAIN`, Day 75) and reuses the value.

### 🏢 Reported in real interviews

- **The "second highest salary" family** — the most-reported SQL question there
  is, in some form, at essentially every large company. Part 4 plus Day 32 give
  you three answers; Day 47 adds the fourth.
- **Google** (reported, Nick Singh's list) — questions that compare each row with
  a whole-table figure ("above the average", "what share of the total") start
  with exactly today's pattern.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| EXPLAIN | A command that shows the plan PostgreSQL would use for a query, without running it. | 👀 Peek: put `EXPLAIN` in front of any `SELECT` you know and look at the output. | Day 75 |
| window function | A calculation across related rows that keeps every row (running totals, rankings) instead of collapsing them like `GROUP BY`. | — | Day 46 |
| constraint | A rule the database enforces on the data, rejecting any row that breaks it (`NOT NULL`, `UNIQUE`, `CHECK`, keys). | `\d customers` — see `Check constraints:` and the `UNIQUE CONSTRAINT` on `email` under `Indexes:`. | Day 55 |

---

## Practice

> **Available:** everything from Days 1–35, plus scalar subqueries in `SELECT`,
> `WHERE`, `HAVING` and expressions, including nested ones.
>
> **Not available:** subqueries that refer to the outer query (Day 38), `IN
> (SELECT …)`/`ANY`/`ALL` (Day 37), `EXISTS`, CTEs, window functions.

### Section A — Drill (new concept only)

1. The five most expensive products priced **below** the average.
2. Employees earning more than the average salary.
3. The cheapest product — every product at that price.
4. The longest-serving employee.
5. The first order ever placed.
6. The most helpful review (most helpful votes).
7. The customer who placed order 41, by name.
8. Kitchen products, looking the category up by name.
9. Products from Nordic Home Goods, looking the supplier up by name.
10. The Support Lead's direct reports, looking the manager up by job title.
11. Programming books with how far each is from the overall average price.
12. Each department's share of headcount.
13. Each payment method's share of captured money.
14. The third-highest salary, with nested subqueries.
15. Accessories priced above the most expensive programming book.
16. How many orders cost more to ship than the average shipping cost?
17. Customers who signed up before the first order was ever placed.
18. Customers with more orders than the average per ordering customer.
19. Categories whose average price is below the overall average.
20. In one row: out-of-stock products, discontinued products, all products.
21. Products dearer than the Tablet 10.
22. Try `WHERE price = (SELECT price FROM products WHERE product_name LIKE
    'Smart%')`. Read the error. Why is this subquery fragile even if the pattern
    matched only one product?
23. A scalar subquery that finds nothing, in the `SELECT` list. What appears?
24. The same in `WHERE`. How many rows, and why?

### Section B — Combination (with Days 01–35)

25. Customers whose total goods bought exceed the average per ordering customer.
26. Orders whose goods value is more than three times the average order.
27. Products with more reviews than the average reviewed product.
28. Orders placed after the latest **delivered** order.
29. Support staff with salary as a percentage of the CEO's (the maximum salary).
30. The salesperson with the most orders (use a derived table for the per-person
    counts inside the subquery).
31. Products priced within ±50% of the average price.
32. The country with the most customers — every country tied for most.
33. Average price of all products and of current (non-discontinued) products, in
    one row.
34. Months with more orders than the average month.
35. The earliest review ever written, with product name and rating.
36. The youngest customer.
37. Orders with the highest shipping cost — all of them.
38. The product with the biggest unit margin (`price - cost`).

### Section C — Recall (Days 13, 16, 23, 33, 34)

39. (Day 33) Customers who have written a review **and** had an order returned.
40. (Day 34) US customers with their number of five-star reviews, 0 if none.
41. (Day 16) Mean customer age on 2025-07-07 per loyalty tier (1 dp).
42. (Day 23) For each non-delivered status: the order ids as a list.
43. (Day 13) Three-letter product-name prefixes shared by more than one product.

### Section D — Challenge

44. Write "products above their **own category's** average price" using only
    today's tools. Why is it awkward, and which day makes it one query?
45. A scalar subquery in the `SELECT` list of a 10-million-row query computes the
    same total every time. Is PostgreSQL computing it 10 million times? How would
    you check? (Name the tool and the day.)
46. Explain why `WHERE salary < (SELECT max(salary) …)` gives the second-highest
    **distinct** salary, while `ORDER BY salary DESC OFFSET 1 LIMIT 1` (without
    `DISTINCT`) might not.

---

## Solutions

### Section A

**1.**
```sql
SELECT product_name, price
FROM   products
WHERE  price < (SELECT avg(price) FROM products)
ORDER  BY price DESC
LIMIT  5;
```
→ Old Phone 2020 299.00, then Smart Watch and Office Chair (249.00), Noise
Cancelling Headphones, Bookshelf.

**2.**
```sql
SELECT first_name, last_name, salary
FROM   employees
WHERE  salary > (SELECT avg(salary) FROM employees)
ORDER  BY salary DESC;
```
→ Sofia, Marcus, Aiko, Priya — the four managers. (Average 66541.67.)

**3.**
```sql
SELECT product_name, price FROM products WHERE price = (SELECT min(price) FROM products);
```
→ Wireless Mouse 29.99.

**4.**
```sql
SELECT first_name, last_name, hire_date
FROM   employees
WHERE  hire_date = (SELECT min(hire_date) FROM employees);
```
→ Sofia Lindqvist, 2016-02-01.

**5.** `… WHERE order_date = (SELECT min(order_date) FROM orders);` → order 1,
2024-01-08.

**6.**
```sql
SELECT review_id, product_id, helpful_votes
FROM   reviews
WHERE  helpful_votes = (SELECT max(helpful_votes) FROM reviews);
```
→ review 34 (product 20), 88 votes.

**7.**
```sql
SELECT first_name, last_name
FROM   customers
WHERE  customer_id = (SELECT customer_id FROM orders WHERE order_id = 41);
```
→ Emily Carter. Safe: `order_id` is the primary key, so the subquery returns at
most one row.

**8.** Part 2 → Blender 500W, Chef Knife, Coffee Maker. Safe: `category_name` is
`UNIQUE`.

**9.**
```sql
SELECT product_name
FROM   products
WHERE  supplier_id = (SELECT supplier_id FROM suppliers
                      WHERE  supplier_name = 'Nordic Home Goods')
ORDER  BY 1;
```
→ the same three kitchen products. ⚠️ `supplier_name` is **not** unique (Day 26):
this works today and would error the day a second supplier with that name is
added.

**10.**
```sql
SELECT first_name, last_name
FROM   employees
WHERE  manager_id = (SELECT employee_id FROM employees WHERE job_title = 'Support Lead')
ORDER  BY 1;
```
→ Grace Okafor, Ivan Petrov. A subquery against the **same** table — the value is
computed first, then used.

**11.**
```sql
SELECT product_name, price,
       round(price - (SELECT avg(price) FROM products), 2) AS vs_avg
FROM   products
WHERE  category_id = 9
ORDER  BY price DESC;
```
→ all four books are 270–290 below the average.

**12.**
```sql
SELECT department, round(100.0 * count(*) / (SELECT count(*) FROM employees), 1) AS pct
FROM   employees
GROUP  BY department
ORDER  BY 2 DESC, 1;
```
→ Sales 41.7, Support 25.0, Warehouse 25.0, Management 8.3.

**13.**
```sql
SELECT method,
       round(100.0 * sum(amount)
             / (SELECT sum(amount) FROM payments WHERE status = 'captured'), 1) AS pct
FROM   payments
WHERE  status = 'captured'
GROUP  BY method
ORDER  BY 2 DESC;
```
→ card 75.4 … gift_card 0.8. The subquery needs its **own** `WHERE`: the outer
`WHERE` doesn't reach inside it.

**14.**
```sql
SELECT max(salary)
FROM   employees
WHERE  salary < (SELECT max(salary) FROM employees
                 WHERE  salary < (SELECT max(salary) FROM employees));
```
→ 76000.00.

**15.**
```sql
SELECT product_name, price
FROM   products
WHERE  price > (SELECT max(price) FROM products WHERE category_id = 9)
  AND  category_id = 10
ORDER  BY price;
```
→ Webcam HD 69.00, Mechanical Keyboard 89.99 (dearest book: 55.00).

**16.** `SELECT count(*) FROM orders WHERE shipping_cost > (SELECT avg(shipping_cost) FROM orders);`
→ 26.

**17.**
```sql
SELECT first_name, last_name, signup_date
FROM   customers
WHERE  signup_date < (SELECT min(order_date) FROM orders)
ORDER  BY signup_date;
```
→ 13 customers signed up before 2024-01-08.

**18.**
```sql
SELECT customer_id, count(*)
FROM   orders
GROUP  BY customer_id
HAVING count(*) > (SELECT count(*) FROM orders)
                / (SELECT count(DISTINCT customer_id) FROM orders)
ORDER  BY 2 DESC, 1;
```
→ 6 customers with more than 3 orders. ⚠️ `60 / 20` is **integer** division
(Day 14) — fine here because it's exactly 3; write `count(*)::numeric` in general,
or a 3.5 average silently becomes 3.

**19.**
```sql
SELECT category_id, round(avg(price), 2)
FROM   products
GROUP  BY category_id
HAVING avg(price) < (SELECT avg(price) FROM products)
ORDER  BY 2;
```
→ categories 9, 10, 6, 1, 7.

**20.**
```sql
SELECT (SELECT count(*) FROM products WHERE stock_quantity = 0) AS out_of_stock,
       (SELECT count(*) FROM products WHERE is_discontinued)    AS discontinued,
       (SELECT count(*) FROM products)                          AS total;
```
→ `4 | 2 | 25`. (One `SELECT … FROM products` with `FILTER` would scan the table
once instead of three times — better; this is practice.)

**21.**
```sql
SELECT product_name
FROM   products
WHERE  price > (SELECT price FROM products WHERE product_name = 'Tablet 10')
ORDER  BY price;
```
→ 6 products.

**22.** `more than one row returned by a subquery used as an expression` — Smartphone
X, Smartphone Mini and Smart Watch all match `'Smart%'`. Even with a single match
it would be fragile: a pattern isn't a key, and a new product could break the
query at any time.

**23.**
```sql
SELECT product_name, (SELECT supplier_name FROM suppliers WHERE supplier_id = 99) AS nobody
FROM   products
WHERE  product_id = 1;
```
→ `Laptop Pro 14 | ␀`.

**24.** `SELECT count(*) FROM products WHERE price > (SELECT price FROM products WHERE product_id = 999);`
→ 0. The subquery is `NULL`, and `price > NULL` is never true.

### Section B

**25.**
```sql
SELECT c.first_name, c.last_name,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS goods
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
GROUP  BY c.customer_id
HAVING sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))
       > (SELECT sum(quantity * unit_price * (1 - discount_pct))
               / (SELECT count(DISTINCT customer_id) FROM orders)
          FROM order_items)
ORDER  BY goods DESC;
```
→ 7 customers (average 1824.30). A subquery inside a subquery inside `HAVING`.

**26.**
```sql
SELECT o.order_id,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS goods
FROM   orders o
JOIN   order_items oi ON oi.order_id = o.order_id
GROUP  BY o.order_id
HAVING sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))
       > 3 * (SELECT sum(quantity * unit_price * (1 - discount_pct))
                   / (SELECT count(*) FROM orders)
              FROM order_items)
ORDER  BY goods DESC;
```
→ 5 orders over 3 × 608.10.

**27.**
```sql
SELECT p.product_name, count(r.review_id) AS reviews
FROM   products p
JOIN   reviews r ON r.product_id = p.product_id
GROUP  BY p.product_id
HAVING count(r.review_id) > (SELECT count(*)::numeric
                                  / (SELECT count(DISTINCT product_id) FROM reviews)
                             FROM reviews)
ORDER  BY reviews DESC, 1;
```
→ 4 products (average 36 / 17 = 2.12 reviews).

**28.**
```sql
SELECT order_id, order_date, status
FROM   orders
WHERE  order_date > (SELECT max(order_date) FROM orders WHERE status = 'delivered')
ORDER  BY 2;
```
→ 6 orders after 2025-02-03, none delivered yet.

**29.**
```sql
SELECT first_name, last_name, salary,
       round(100.0 * salary / (SELECT max(salary) FROM employees), 1) AS pct_of_ceo
FROM   employees
WHERE  department = 'Support'
ORDER  BY salary DESC;
```
→ Aiko 41.1, Grace 23.8, Ivan 22.7.

**30.**
```sql
SELECT e.first_name, count(o.order_id)
FROM   employees e
JOIN   orders o ON o.employee_id = e.employee_id
GROUP  BY e.employee_id
HAVING count(o.order_id) = (SELECT max(n)
                            FROM   (SELECT count(*) AS n FROM orders
                                    WHERE  employee_id IS NOT NULL
                                    GROUP  BY employee_id) AS t);
```
→ Lucia, 17. A scalar subquery whose `FROM` is a derived table — "the largest
per-salesperson count". This returns every salesperson tied for the top, which
`ORDER BY … LIMIT 1` wouldn't.

**31.**
```sql
SELECT product_name, price
FROM   products
WHERE  price BETWEEN (SELECT avg(price) FROM products) * 0.5
                 AND (SELECT avg(price) FROM products) * 1.5
ORDER  BY price;
```
→ 5 products between 162.61 and 487.82.

**32.**
```sql
SELECT country, count(*)
FROM   customers
GROUP  BY country
HAVING count(*) = (SELECT max(n) FROM (SELECT count(*) AS n FROM customers GROUP BY country) AS t);
```
→ Germany, 4.

**33.**
```sql
SELECT round(avg(price), 2) AS avg_all,
       round((SELECT avg(price) FROM products WHERE NOT is_discontinued), 2) AS avg_current
FROM   products;
```
→ `325.22 | 337.49`. (`avg(price) FILTER (WHERE NOT is_discontinued)` is the
one-scan version.)

**34.**
```sql
SELECT date_trunc('month', order_date)::date AS month, count(*)
FROM   orders
GROUP  BY 1
HAVING count(*) > (SELECT count(*)::numeric / count(DISTINCT date_trunc('month', order_date))
                   FROM orders)
ORDER  BY 1;
```
→ 12 months above the average of 60 / 18 = 3.33 orders a month. (Only months that
*have* orders count in that average — March 2025 isn't a group anywhere.)

**35.**
```sql
SELECT r.review_id, p.product_name, r.rating
FROM   reviews r
JOIN   products p ON p.product_id = r.product_id
WHERE  r.created_at = (SELECT min(created_at) FROM reviews);
```
→ review 15, Wireless Mouse, 5 stars.

**36.** `… WHERE birth_date = (SELECT max(birth_date) FROM customers);` → Lucas Meyer,
born 2000-01-20. (`max` ignores the two `NULL` birth dates.)

**37.** `… WHERE shipping_cost = (SELECT max(shipping_cost) FROM orders);` → orders
17, 39, 60 (13.00 each, all to Nairobi).

**38.**
```sql
SELECT product_name, price - cost AS margin
FROM   products
WHERE  price - cost = (SELECT max(price - cost) FROM products);
```
→ Laptop Pro 14, 499.00.

### Section C

**39.**
```sql
SELECT customer_id FROM reviews
INTERSECT
SELECT customer_id FROM orders WHERE status = 'returned';
```
→ 14 (Laura Sanchez).

**40.**
```sql
SELECT c.first_name, COALESCE(rc.n, 0)
FROM   customers c
LEFT JOIN (SELECT customer_id, count(*) AS n
           FROM   reviews WHERE rating = 5
           GROUP  BY customer_id) AS rc ON rc.customer_id = c.customer_id
WHERE  c.country = 'USA';
```
→ Emily, 4.

**41.**
```sql
SELECT loyalty_tier,
       round(avg(EXTRACT(YEAR FROM age(DATE '2025-07-07', birth_date))), 1)
FROM   customers
GROUP  BY loyalty_tier
ORDER  BY loyalty_tier NULLS LAST;
```
→ bronze 27.4 … platinum 43.0.

**42.**
```sql
SELECT status, string_agg(order_id::text, ',' ORDER BY order_id)
FROM   orders
WHERE  status <> 'delivered'
GROUP  BY status
ORDER  BY 1;
```
→ 5 rows.

**43.**
```sql
SELECT upper(substring(product_name FROM 1 FOR 3)) AS code, count(*)
FROM   products
GROUP  BY 1
HAVING count(*) > 1
ORDER  BY 2 DESC, 1;
```
→ `LAP` 3 (two laptops and the Laptop Stand), `SMA` 3.

### Section D

**44.** Today's subqueries can't see the outer row, so each category needs its own
subquery:
```sql
SELECT product_name, price FROM products
WHERE  category_id = 3 AND price > (SELECT avg(price) FROM products WHERE category_id = 3)
UNION ALL
SELECT product_name, price FROM products
WHERE  category_id = 4 AND price > (SELECT avg(price) FROM products WHERE category_id = 4)
-- … one branch per category
```
That hard-codes the category list. Day 34's pattern does it in one query (join
`products` to a derived table of per-category averages on `category_id`); Day 38's
**correlated** subquery — `price > (SELECT avg(p2.price) FROM products p2 WHERE
p2.category_id = p.category_id)` — says it most directly; Day 46's window function
does it in one pass.

**45.** No. An uncorrelated subquery doesn't depend on the outer row, so PostgreSQL
evaluates it once and reuses the result. `EXPLAIN` (Day 75) shows it as an
**InitPlan** node, executed once before the main scan. (A *correlated* subquery
appears as a **SubPlan**, which may run per row — Day 38.)

**46.** `WHERE salary < max(salary)` excludes **every** row at the top salary, so
the `max` of what's left is the next *distinct* value. `ORDER BY salary DESC
OFFSET 1 LIMIT 1` without `DISTINCT` skips one **row**: if two people shared the
top salary, it would return that same top salary again.

---

## Day 36 Checklist

- [ ] I can write a scalar subquery in `WHERE`, `SELECT`, `HAVING` and inside an
      expression
- [ ] **I know it must return one row and one column, and I can read both errors**
- [ ] I know zero rows means `NULL` — and what that does to a comparison
- [ ] I guarantee one row by construction (aggregate or key lookup), never by luck
- [ ] I can find "the row(s) with the max value", including ties
- [ ] I can write the second-highest value three ways, and explain ties
- [ ] I know an uncorrelated subquery is evaluated once

---

## What's next

**Day 37 — `IN`, `ANY`, `ALL` with subqueries.** When the inner query returns a
**list** instead of one value: "customers who have ever bought a laptop", "products
cheaper than every laptop". And the single most dangerous construct in SQL,
promised since Day 9: `NOT IN` against a subquery that contains a `NULL`.
