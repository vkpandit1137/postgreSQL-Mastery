# Day 45 — ✅ Checkpoint 8 (Phase 5: Subqueries, CTEs, Recursion, `LATERAL`)

> **Phase** 5 · Subqueries & CTEs
> **Level** Confident Beginner
> **Time** 180–210 minutes (split it over two sittings if you need to; don't skip it)
> **Prerequisites** Days 01–44
> **New concepts** None. This is the Phase 5 exam.
> **Pass mark** 60 / 80 (75%)

---

## How to take this checkpoint

Close everything except `psql` and the data dictionary. Don't look at solutions.
Work in order, mark honestly, and record your score in `PROGRESS.md`. Add every
miss to `mistakes.md` (rule L6).

Run `SET timezone = 'UTC';` first: a few answers involve `timestamptz`.

Before each query, answer out loud:

1. **What's the grain of each step?** One row per order, per customer, per month?
2. **Can this step return zero rows, or contain a `NULL`?** That decides between
   `CROSS`/`LEFT JOIN LATERAL`, `NOT IN`/`NOT EXISTS`, `count(*)`/`count(col)`.
3. **For anything recursive: how does it stop?**

> **Available:** everything from Days 1–44.
>
> **Not available:** window functions (Phase 6).

---

## Part 1 — Subqueries (Days 36–39) · 15 problems

1. How many products are priced **below** the average price of their own category?
2. Orders whose shipping cost is above the average shipping cost of orders to the
   same country.
3. Employees who earn more than **every** Support employee. Use `ALL`.
4. Products bought at least once by a customer from Germany. Use `IN`.
5. Customers who have bought **every** product in the Programming category (9).
   (Relational division.)
6. Categories (own products only) that have reviews, none of them below 3 stars.
7. Customers whose first order came more than 30 days after they signed up, with
   both dates.
8. Products that sold in 2024 but not at all in 2025.
9. Employees who have handled **no** orders. Write it first with `NOT IN (SELECT
   employee_id FROM orders)`. Explain the result, then fix it.
10. Salespeople whose average order goods value is above the company-wide average
    order goods value.
11. The average number of distinct products per order.
12. The month with the highest goods value, using derived tables and a scalar
    subquery (no CTE).
13. Payment methods whose average **captured** payment is above the overall
    average captured payment.
14. Customers with at least one review whose reviews are **all** 4 stars or more.
    Use `ALL`.
15. Products cheaper than **every** laptop (category 3) but more expensive than
    **at least one** phone (category 4).

## Part 2 — CTEs (Day 41) · 12 problems

16. Customers whose average order goods value is above 1000, with their order
    count. Use CTEs for the order totals and the per-customer figures.
17. The 2024 months whose goods value was above the 2024 monthly average (a CTE
    referenced twice).
18. Products whose total units sold exceed the average units per **sold**
    product.
19. The top 3 shipping cities by goods value.
20. Rewrite this nested query with CTEs, and confirm the same output:
    ```sql
    SELECT band, count(*) AS products
    FROM (SELECT product_id,
                 CASE WHEN units >= 7 THEN 'hot' WHEN units >= 5 THEN 'steady' ELSE 'slow' END AS band
          FROM (SELECT product_id, sum(quantity) AS units FROM order_items GROUP BY product_id) AS u) AS b
    GROUP BY band ORDER BY 2 DESC, 1;
    ```
21. Products never bought by any UK customer. Use a CTE of UK-bought products.
22. Departments with payroll above 150,000, naming the CTE's columns in its
    header: `WITH d(dept, headcount, payroll) AS …`.
23. Predict, then run: `WITH products AS (SELECT 1 AS product_id) SELECT count(*)
    FROM products;`
24. Of these two, which CTE is **inlined** and which is **materialised** in
    PostgreSQL 16, and why? (a) `WITH t AS (SELECT * FROM orders) SELECT * FROM t
    WHERE order_id = 5;` (b) the same CTE, referenced once in `FROM` and again in a
    scalar subquery.
25. Customer 3's activity feed: orders and reviews in one list (date and a text
    label), newest first, top 5. Use `UNION ALL` inside a CTE.
26. Customers whose 2025 goods value is **greater** than their goods value in the
    first half of 2024 (zero if they didn't order then).
27. Predict the error: `WITH a AS (SELECT * FROM b), b AS (SELECT 1 AS x) SELECT *
    FROM a;`

## Part 3 — Recursive CTEs & `generate_series` (Day 42) · 12 problems

28. The multiples of 3 from 3 to 18, recursively.
29. Every Sunday in March 2024, with `generate_series`.
30. The sum of 1 to 100, with a recursive CTE and an aggregate in the outer query.
31. The powers of 3 below 10,000.
32. How many days in June 2024 had **no** orders?
33. `Smartphone X` loses 10% of its price each year from 2025 (rounded to cents
    each year). Write the query that lists the prices until the value drops below
    500. Your first attempt anchored on `price` directly. What error did you get,
    and what's the fix?
34. Fix this, keeping 4 decimal places per step: `WITH RECURSIVE g(n) AS (SELECT 1
    UNION ALL SELECT n * 1.1 FROM g WHERE n < 2) SELECT n FROM g;`
35. How many rows does `WITH RECURSIVE t(n) AS (SELECT 1 UNION SELECT n * 2 % 7
    FROM t) SELECT n FROM t;` return, and why does it stop?
36. Billing dates for a subscription starting 30 January 2024, monthly for five
    dates: the naive `generate_series` way, and the correct way.
37. How many weekdays (Monday–Friday) were there in 2024?
38. Every 2 hours on 10 March 2024 from 00:00 to 06:00, as `timestamp` values.
39. Starting from 97, how many Collatz steps to reach 1, and what's the peak?

## Part 4 — Trees, graphs and gap filling (Day 43) · 12 problems

40. The full path of `Accessories` from its root, as one string, built by walking
    **up**.
41. Everyone at depth 2 of the org chart, with their manager's first name.
42. For each of the CEO's direct reports: their team's total salary, **not**
    counting themselves.
43. Each category with at least one sub-category, and how many descendant
    categories it has (any depth).
44. Total revenue of `Computers` including everything below it.
45. Chen's chain of command as one string.
46. How many **other** products can be reached from `Office Chair` through
    "bought in the same order" links?
47. The fewest co-purchase hops from `Clean Code` to `Designing Data-Intensive
    Applications`, and from `Clean Code` to `Laptop Pro 14`. Explain the second
    answer.
48. Reviews per month from October 2024 to March 2025, zeros included.
49. Goods value per month for January–July 2025, excluding `pending` and
    `cancelled` orders, with zeros. (Put the filter in the right place.)
50. A dense report: captured amount per payment method per quarter of 2024,
    every method × quarter shown.
51. The graph `a→b, b→c, c→a, c→d` (as a `VALUES` list): walk from `a` with the
    `CYCLE` clause. Which row is flagged, and why does `d` still appear?

## Part 5 — `LATERAL` (Day 44) · 12 problems

52. For German and Canadian customers: each one's single largest order by goods
    value. Customers with no orders included.
53. For each Programming book: its two most recent orders.
54. For each category that has products: its cheapest and its most expensive
    product, in one row.
55. For each salesperson: their two most recent orders.
56. For the UK, the USA and Germany (a `VALUES` list): the top 2 customers by
    goods value, keeping ties.
57. For each month of January–July 2025 (a generated calendar): order count and
    last order date. Use `CROSS JOIN LATERAL` with an aggregate. Does March
    survive? Why?
58. For each laptop: its highest-rated review(s), keeping ties.
59. Orders whose shipping cost is more than 5% of their goods value, with the
    percentage computed in a lateral subquery.
60. Using `generate_series` in `FROM`: how many unit rows do the lines with
    `quantity > 1` expand into?
61. Customers whose **latest** order has a higher goods value than their
    **previous** one. (Hint: `OFFSET 1 LIMIT 1`.)
62. Predict the error for `customers c RIGHT JOIN LATERAL (…) AS r ON true`.
63. Translate to PostgreSQL:
    `SELECT c.first_name, x.order_id FROM customers c OUTER APPLY (SELECT TOP (1)
    o.order_id FROM orders o WHERE o.customer_id = c.customer_id ORDER BY
    o.order_date DESC) AS x;`

## Part 6 — Interview-style mixed problems · 9 problems

64. The **second-highest** salary in each department (departments with at least
    two people).
65. Customers who ordered in **both** 2024 and 2025.
66. Which products were bought in the same order as `Wireless Mouse`, and how
    often?
67. Of the customers whose **first** order was in Q1 2024, how many ordered again
    in Q4 2024?
68. Monthly active customers (distinct customers with an order) from July 2024
    to June 2025, zeros included.
69. For each of customer 3's orders: the number of days since their previous
    order.
70. Customers who share a city (and country) with another customer.
71. Goods value per **root** category for 2024 and for 2025, side by side.
72. Median order goods value per shipping country, for countries with at least 5
    orders.

## Part 7 — Concepts · 8 problems

73. In PostgreSQL 12+, when is a CTE inlined and when is it materialised? What do
    `MATERIALIZED` and `NOT MATERIALIZED` do?
74. Describe the working-table algorithm for `WITH RECURSIVE`. What does each
    iteration see?
75. Why can't the recursive term contain an aggregate or refer to the CTE twice?
76. Name three ways to stop a recursive walk over a graph that has cycles, and say
    when to use each.
77. A gap-filled monthly report lost its zero months when someone added `WHERE
    o.status <> 'cancelled'`. Explain and fix.
78. `CROSS JOIN LATERAL (SELECT count(*) …)` keeps customers with no orders, but
    `CROSS JOIN LATERAL (SELECT … ORDER BY … LIMIT 3)` drops them. Why?
79. Name four ways to store a hierarchy. Which would you pick for a category tree
    read constantly and changed rarely, and why?
80. Why did SQL need recursive queries at all? Answer in terms of relational
    algebra.

---

## Solutions

### Part 1

**1.**
```sql
SELECT count(*) FROM products p
WHERE  p.price < (SELECT avg(p2.price) FROM products p2 WHERE p2.category_id = p.category_id);
```
→ 14.

**2.**
```sql
SELECT o.order_id, o.shipping_country, o.shipping_cost
FROM   orders o
WHERE  o.shipping_cost > (SELECT avg(o2.shipping_cost) FROM orders o2 WHERE o2.shipping_country = o.shipping_country)
ORDER  BY 2, 1;
```
→ 11 rows (Canada 4, 18, 32; Ireland 13, 26, 48; UK 1, 9, 34, 45, 56).

**3.**
```sql
SELECT first_name, department, salary FROM employees
WHERE  salary > ALL (SELECT salary FROM employees WHERE department = 'Support')
ORDER  BY salary DESC;
```
→ Sofia 185000, Marcus 98000.

**4.**
```sql
SELECT product_name FROM products
WHERE  product_id IN (SELECT oi.product_id FROM order_items oi
                      JOIN orders o ON o.order_id = oi.order_id
                      JOIN customers c ON c.customer_id = o.customer_id
                      WHERE c.country = 'Germany')
ORDER  BY 1;
```
→ 11 products. `IN` removes the duplicates a join would create.

**5.**
```sql
SELECT c.first_name, c.last_name
FROM   customers c
WHERE  NOT EXISTS (
         SELECT 1 FROM products p
         WHERE  p.category_id = 9
           AND  NOT EXISTS (SELECT 1 FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
                            WHERE o.customer_id = c.customer_id AND oi.product_id = p.product_id))
ORDER  BY 2;
```
→ Michael O'Connor, the only customer who bought all four books. "There is no
Programming book he hasn't bought."

**6.**
```sql
SELECT k.category_name FROM categories k
WHERE  EXISTS (SELECT 1 FROM products p JOIN reviews r ON r.product_id = p.product_id WHERE p.category_id = k.category_id)
  AND  NOT EXISTS (SELECT 1 FROM products p JOIN reviews r ON r.product_id = p.product_id
                   WHERE p.category_id = k.category_id AND r.rating < 3)
ORDER  BY 1;
```
→ Electronics, Kitchen, Phones, Programming. Without the `EXISTS`, the three
parent categories would qualify vacuously.

**7.**
```sql
SELECT c.first_name, c.last_name, c.signup_date,
       (SELECT min(o.order_date) FROM orders o WHERE o.customer_id = c.customer_id) AS first_order
FROM   customers c
WHERE  (SELECT min(o.order_date) FROM orders o WHERE o.customer_id = c.customer_id) > c.signup_date + 30
ORDER  BY 2;
```
→ 13 customers. Customers with no orders get `NULL > …` = unknown, so they're
excluded, which is correct here.

**8.**
```sql
SELECT p.product_name FROM products p
WHERE  EXISTS (SELECT 1 FROM order_items oi JOIN orders o ON o.order_id = oi.order_id
               WHERE oi.product_id = p.product_id AND o.order_date < '2025-01-01')
  AND  NOT EXISTS (SELECT 1 FROM order_items oi JOIN orders o ON o.order_id = oi.order_id
               WHERE oi.product_id = p.product_id AND o.order_date >= '2025-01-01')
ORDER  BY 1;
```
→ 10 products.

**9.** `NOT IN` version → **0 rows**. `orders.employee_id` contains `NULL`s (the
six self-service orders), so `employee_id NOT IN (…, NULL)` is never true (Day 37).
Fixed:
```sql
SELECT e.first_name FROM employees e
WHERE  NOT EXISTS (SELECT 1 FROM orders o WHERE o.employee_id = e.employee_id)
ORDER  BY e.employee_id;
```
→ 8 employees (everyone except Tom, Lucia, Omar and Liam).

**10.**
```sql
SELECT e.first_name, round(avg(t.goods), 2) AS avg_goods
FROM   employees e
JOIN   orders o ON o.employee_id = e.employee_id
JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id) t
       ON t.order_id = o.order_id
GROUP  BY e.employee_id, e.first_name
HAVING avg(t.goods) > (SELECT avg(goods) FROM (SELECT sum(quantity * unit_price * (1 - discount_pct)) AS goods
                                               FROM order_items GROUP BY order_id) x)
ORDER  BY 2 DESC;
```
→ Liam 806.05, Omar 750.37 (the company average is 608.10).

**11.**
```sql
SELECT round(avg(n), 2)
FROM   (SELECT order_id, count(DISTINCT product_id) AS n FROM order_items GROUP BY order_id) t;
```
→ 1.75.

**12.**
```sql
SELECT month, round(goods, 2) FROM (
    SELECT date_trunc('month', o.order_date)::date AS month,
           sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id GROUP BY 1) t
WHERE goods = (SELECT max(goods) FROM (
    SELECT sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
    GROUP BY date_trunc('month', o.order_date)) u);
```
→ October 2024, 4284.08. The grouping is written twice, which is exactly what a
CTE (Part 2) fixes.

**13.**
```sql
SELECT method, round(avg(amount), 2) FROM payments WHERE status = 'captured'
GROUP  BY method
HAVING avg(amount) > (SELECT avg(amount) FROM payments WHERE status = 'captured')
ORDER  BY 2 DESC;
```
→ bank_transfer 862.70, card 739.52.

**14.**
```sql
SELECT c.first_name, c.last_name FROM customers c
WHERE  EXISTS (SELECT 1 FROM reviews r WHERE r.customer_id = c.customer_id)
  AND  4 <= ALL (SELECT r.rating FROM reviews r WHERE r.customer_id = c.customer_id)
ORDER  BY 2;
```
→ 9 customers. Without the `EXISTS`, `ALL` over an empty set is **true** (Day 37),
and non-reviewers would slip in.

**15.**
```sql
SELECT product_name, price FROM products
WHERE  price < ALL (SELECT price FROM products WHERE category_id = 3)
  AND  price > ANY (SELECT price FROM products WHERE category_id = 4)
ORDER  BY price DESC;
```
→ Standing Desk 499.00, Tablet 10 429.00 (below the cheapest laptop, 549; above the
cheapest phone, 299).

### Part 2

**16.**
```sql
WITH og AS (
    SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id
),
ct AS (
    SELECT o.customer_id, count(*) AS orders, avg(og.goods) AS aov
    FROM orders o JOIN og ON og.order_id = o.order_id GROUP BY o.customer_id
)
SELECT c.first_name, c.last_name, ct.orders, round(ct.aov, 2) AS aov
FROM ct JOIN customers c ON c.customer_id = ct.customer_id
WHERE ct.aov > 1000 ORDER BY ct.aov DESC;
```
→ Fatima Al-Sayed (3 orders, 1618.03), Liu Yang (2, 1119.00).

**17.**
```sql
WITH m AS (
    SELECT date_trunc('month', o.order_date)::date AS month,
           sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
    WHERE o.order_date >= '2024-01-01' AND o.order_date < '2025-01-01'
    GROUP BY 1
)
SELECT to_char(month, 'YYYY-MM') AS month, round(goods, 2) AS goods
FROM m WHERE goods > (SELECT avg(goods) FROM m) ORDER BY 1;
```
→ 6 months (March, April, June, August, October, November); the monthly average is
2716.67.

**18.**
```sql
WITH u AS (SELECT product_id, sum(quantity) AS units FROM order_items GROUP BY product_id)
SELECT p.product_name, u.units FROM u JOIN products p ON p.product_id = u.product_id
WHERE u.units > (SELECT avg(units) FROM u) ORDER BY u.units DESC, 1;
```
→ 9 products (average 5.59 units over the 22 sold products), led by Wireless Mouse
13.

**19.**
```sql
WITH og AS (
    SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id
)
SELECT o.shipping_city, round(sum(og.goods), 2) AS goods
FROM orders o JOIN og ON og.order_id = o.order_id
GROUP BY o.shipping_city ORDER BY 2 DESC LIMIT 3;
```
→ Austin 5624.98, Dubai 4854.10, London 4494.21.

**20.**
```sql
WITH units AS (SELECT product_id, sum(quantity) AS units FROM order_items GROUP BY product_id),
banded AS (
    SELECT product_id,
           CASE WHEN units >= 7 THEN 'hot' WHEN units >= 5 THEN 'steady' ELSE 'slow' END AS band
    FROM units
)
SELECT band, count(*) AS products FROM banded GROUP BY band ORDER BY 2 DESC, 1;
```
→ steady 10, slow 7, hot 5: identical to the nested version.

**21.**
```sql
WITH uk_bought AS (
    SELECT DISTINCT oi.product_id FROM order_items oi
    JOIN orders o ON o.order_id = oi.order_id JOIN customers c ON c.customer_id = o.customer_id
    WHERE c.country = 'UK'
)
SELECT p.product_name FROM products p
WHERE NOT EXISTS (SELECT 1 FROM uk_bought u WHERE u.product_id = p.product_id)
ORDER BY 1;
```
→ 19 products (the UK customer bought 6).

**22.**
```sql
WITH d(dept, headcount, payroll) AS (
    SELECT department, count(*), sum(salary) FROM employees GROUP BY department
)
SELECT dept, headcount, payroll FROM d WHERE payroll > 150000 ORDER BY payroll DESC;
```
→ Sales 306000, Management 185000, Support 162000.

**23.** → `1`. The CTE named `products` hides the real table for the whole
statement.

**24.** (a) is **inlined**: non-recursive, side-effect-free, referenced once, so the
filter is pushed onto `orders` (`Seq Scan on orders / Filter: (order_id = 5)`).
(b) is **materialised**: referenced twice, so it's computed once and both uses read
the stored copy (`CTE Scan`). `NOT MATERIALIZED` would force inlining.

**25.**
```sql
WITH feed AS (
    SELECT order_date AS happened_on, 'order ' || order_id AS event FROM orders WHERE customer_id = 3
    UNION ALL
    SELECT created_at::date, 'review of product ' || product_id FROM reviews WHERE customer_id = 3
)
SELECT happened_on, event FROM feed ORDER BY happened_on DESC LIMIT 5;
```
→ orders 58, 49, 41, 31, then "review of product 2" (2024-06-10).

**26.**
```sql
WITH og AS (
    SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id
),
h1 AS (SELECT o.customer_id, sum(og.goods) AS goods FROM orders o JOIN og USING (order_id)
       WHERE o.order_date >= '2024-01-01' AND o.order_date < '2024-07-01' GROUP BY 1),
y25 AS (SELECT o.customer_id, sum(og.goods) AS goods FROM orders o JOIN og USING (order_id)
       WHERE o.order_date >= '2025-01-01' GROUP BY 1)
SELECT c.first_name, round(COALESCE(h1.goods, 0), 2) AS h1_2024, round(y25.goods, 2) AS y2025
FROM y25 JOIN customers c ON c.customer_id = y25.customer_id
LEFT JOIN h1 ON h1.customer_id = y25.customer_id
WHERE y25.goods > COALESCE(h1.goods, 0)
ORDER BY 1;
```
→ Chloe (0 → 100.00), James (527.91 → 1899.00), Lucas (0 → 139.98).

**27.** `ERROR:  relation "b" does not exist`. A CTE can only see CTEs defined
**before** it.

### Part 3

**28.**
```sql
WITH RECURSIVE t(n) AS (SELECT 3 UNION ALL SELECT n + 3 FROM t WHERE n < 18) SELECT n FROM t;
```
→ 3, 6, 9, 12, 15, 18.

**29.**
```sql
SELECT g::date AS sunday FROM generate_series(DATE '2024-03-01', DATE '2024-03-31', interval '1 day') AS g
WHERE EXTRACT(isodow FROM g) = 7;
```
→ 3, 10, 17, 24, 31 March.

**30.**
```sql
WITH RECURSIVE t(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 100) SELECT sum(n) FROM t;
```
→ 5050.

**31.**
```sql
WITH RECURSIVE p(n) AS (SELECT 1 UNION ALL SELECT n * 3 FROM p WHERE n * 3 < 10000) SELECT n FROM p;
```
→ 9 rows, 1 … 6561. The stop condition tests the **next** value, so 19683 is never
produced.

**32.**
```sql
SELECT count(*) AS no_order_days
FROM generate_series(DATE '2024-06-01', DATE '2024-06-30', interval '1 day') AS g
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.order_date = g::date);
```
→ 26 (4 orders in June, on 4 different days).

**33.** Anchoring on `price` gives
`ERROR:  recursive query "s" column 2 has type numeric(10,2) in non-recursive term but type numeric overall`.
Cast the anchor:
```sql
WITH RECURSIVE s(year, price) AS (
    SELECT 2025, price::numeric FROM products WHERE product_name = 'Smartphone X'
    UNION ALL
    SELECT year + 1, round(price * 0.9, 2) FROM s WHERE price >= 500
)
SELECT year, price FROM s;
```
→ 8 rows, 999.00 in 2025 down to 477.82 in 2032, the first year below 500.

**34.**
```sql
WITH RECURSIVE g(n) AS (SELECT 1::numeric UNION ALL SELECT round(n * 1.1, 4) FROM g WHERE n < 2) SELECT n FROM g;
```
→ 9 rows, 1 to 2.1437. The original fails with `column 1 has type integer in
non-recursive term but type numeric overall`.

**35.** 3 rows: 1, 2, 4. The next value, 4 × 2 % 7 = 1, duplicates an earlier
result row. `UNION` discards it, the working table empties and the loop ends.

**36.** Naive: `generate_series(DATE '2024-01-30', DATE '2024-05-30', interval '1
month')` → 30 Jan, 29 Feb, 29 Mar, 29 Apr, 29 May (drift after February). Correct:
`(DATE '2024-01-30' + n * interval '1 month')::date` over `generate_series(0, 4)` →
30 Jan, 29 Feb, 30 Mar, 30 Apr, 30 May.

**37.**
```sql
SELECT count(*) FROM generate_series(DATE '2024-01-01', DATE '2024-12-31', interval '1 day') AS g
WHERE EXTRACT(isodow FROM g) < 6;
```
→ 262.

**38.**
```sql
SELECT g FROM generate_series(TIMESTAMP '2024-03-10 00:00', TIMESTAMP '2024-03-10 06:00', interval '2 hours') AS g;
```
→ 4 rows: 00:00, 02:00, 04:00, 06:00. It's `timestamp` (no time zone), so the
output doesn't depend on your session.

**39.**
```sql
WITH RECURSIVE c(step, n) AS (
    SELECT 0, 97 UNION ALL
    SELECT step + 1, CASE WHEN n % 2 = 0 THEN n / 2 ELSE 3 * n + 1 END FROM c WHERE n <> 1
)
SELECT max(step) AS steps, max(n) AS peak FROM c;
```
→ 118 steps, peak 9232.

### Part 4

**40.**
```sql
WITH RECURSIVE anc(category_id, category_name, parent_category_id, path) AS (
    SELECT category_id, category_name, parent_category_id, category_name FROM categories WHERE category_name = 'Accessories'
    UNION ALL
    SELECT c.category_id, c.category_name, c.parent_category_id, c.category_name || ' > ' || a.path
    FROM categories c JOIN anc a ON c.category_id = a.parent_category_id
)
SELECT path FROM anc WHERE parent_category_id IS NULL;
```
→ `Electronics > Computers > Accessories`. Walking up, each parent's name is
**prepended**.

**41.**
```sql
WITH RECURSIVE org(employee_id, first_name, manager_id, depth) AS (
    SELECT employee_id, first_name, manager_id, 0 FROM employees WHERE manager_id IS NULL
    UNION ALL
    SELECT e.employee_id, e.first_name, e.manager_id, o.depth + 1 FROM employees e JOIN org o ON e.manager_id = o.employee_id
)
SELECT o.first_name, m.first_name AS manager FROM org o JOIN employees m ON m.employee_id = o.manager_id
WHERE o.depth = 2 ORDER BY 2, 1;
```
→ 8 rows (Grace, Ivan under Aiko; Liam, Lucia, Omar, Tom under Marcus; Chen, Fatima
under Priya).

**42.**
```sql
WITH RECURSIVE closure(ancestor_id, descendant_id) AS (
    SELECT employee_id, employee_id FROM employees
    UNION ALL
    SELECT c.ancestor_id, e.employee_id FROM closure c JOIN employees e ON e.manager_id = c.descendant_id
)
SELECT m.first_name, m.department, sum(e.salary) AS team_salary_excl_self
FROM closure c JOIN employees m ON m.employee_id = c.ancestor_id JOIN employees e ON e.employee_id = c.descendant_id
WHERE c.ancestor_id <> c.descendant_id
  AND m.manager_id = (SELECT employee_id FROM employees WHERE manager_id IS NULL)
GROUP BY m.employee_id, m.first_name, m.department ORDER BY 3 DESC;
```
→ Marcus 208000, Aiko 86000, Priya 74500.

**43.**
```sql
WITH RECURSIVE closure(ancestor_id, descendant_id) AS (
    SELECT category_id, category_id FROM categories
    UNION ALL
    SELECT c.ancestor_id, k.category_id FROM closure c JOIN categories k ON k.parent_category_id = c.descendant_id
)
SELECT k.category_name, count(*) - 1 AS descendants
FROM closure c JOIN categories k ON k.category_id = c.ancestor_id
GROUP BY k.category_id, k.category_name HAVING count(*) > 1 ORDER BY 2 DESC, 1;
```
→ Electronics 4, Computers 2, Home & Living 2, Books 1.

**44.**
```sql
WITH RECURSIVE sub(category_id) AS (
    SELECT category_id FROM categories WHERE category_name = 'Computers'
    UNION ALL
    SELECT c.category_id FROM categories c JOIN sub s ON c.parent_category_id = s.category_id
)
SELECT round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS computers_revenue
FROM order_items oi JOIN products p ON p.product_id = oi.product_id
WHERE p.category_id IN (SELECT category_id FROM sub);
```
→ 19295.86 (Laptops + Accessories).

**45.** Walk up from Chen, appending each manager's name:
```sql
WITH RECURSIVE chain(employee_id, manager_id, path) AS (
    SELECT employee_id, manager_id, first_name FROM employees WHERE first_name = 'Chen'
    UNION ALL
    SELECT e.employee_id, e.manager_id, c.path || ' → ' || e.first_name FROM employees e JOIN chain c ON e.employee_id = c.manager_id
)
SELECT path FROM chain WHERE manager_id IS NULL;
```
→ `Chen → Priya → Sofia`.

**46.**
```sql
WITH RECURSIVE edges AS (
    SELECT DISTINCT a.product_id AS src, b.product_id AS dst FROM order_items a
    JOIN order_items b ON b.order_id = a.order_id AND b.product_id <> a.product_id
),
reach(product_id) AS (
    SELECT product_id FROM products WHERE product_name = 'Office Chair'
    UNION
    SELECT e.dst FROM reach r JOIN edges e ON e.src = r.product_id
)
SELECT count(*) - 1 AS reachable_others FROM reach;
```
→ 17. Office Chair is in the big 18-product component (Day 43).

**47.**
```sql
WITH RECURSIVE edges AS (
    SELECT DISTINCT a.product_id AS src, b.product_id AS dst FROM order_items a
    JOIN order_items b ON b.order_id = a.order_id AND b.product_id <> a.product_id
),
walk(product_id, hops, path) AS (
    SELECT 17, 0, ',17,'
    UNION ALL
    SELECT e.dst, w.hops + 1, w.path || e.dst || ',' FROM walk w JOIN edges e ON e.src = w.product_id
    WHERE position(',' || e.dst || ',' IN w.path) = 0 AND w.hops < 5
)
SELECT (SELECT min(hops) FROM walk WHERE product_id = 20) AS to_ddia,
       (SELECT min(hops) FROM walk WHERE product_id = 1)  AS to_laptop_pro;
```
→ `1 | ␀`. The books are bought together directly, but the book island has no edge
to anything else, so Laptop Pro 14 is unreachable and `min` over no rows is `NULL`.

**48.**
```sql
WITH months AS (
    SELECT g::date AS month FROM generate_series(DATE '2024-10-01', DATE '2025-03-01', interval '1 month') AS g
),
rv AS (
    SELECT date_trunc('month', created_at AT TIME ZONE 'UTC')::date AS month, count(*) AS reviews
    FROM reviews GROUP BY 1
)
SELECT to_char(m.month, 'YYYY-MM') AS month, COALESCE(rv.reviews, 0) AS reviews
FROM months m LEFT JOIN rv ON rv.month = m.month ORDER BY m.month;
```
→ 2, 1, 2, 0, 0, 0 (no reviews after December 2024). `AT TIME ZONE 'UTC'` makes the
month of a `timestamptz` independent of your session setting.

**49.**
```sql
WITH months AS (
    SELECT g::date AS month FROM generate_series(DATE '2025-01-01', DATE '2025-07-01', interval '1 month') AS g
)
SELECT to_char(m.month, 'YYYY-MM') AS month,
       COALESCE(round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2), 0) AS goods
FROM months m
LEFT JOIN orders o ON date_trunc('month', o.order_date)::date = m.month
                  AND o.status NOT IN ('pending', 'cancelled')
LEFT JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY m.month ORDER BY m.month;
```
→ 139.98, 129.99, 0, 1999.00, 1198.00, 0, 0. June and July had only pending orders.
The status filter **must** be in `ON`; in `WHERE` it would delete March, June and
July.

**50.**
```sql
WITH quarters AS (
    SELECT g::date AS q FROM generate_series(DATE '2024-01-01', DATE '2024-10-01', interval '3 months') AS g
),
methods AS (SELECT DISTINCT method FROM payments),
cap AS (
    SELECT method, date_trunc('quarter', paid_at AT TIME ZONE 'UTC')::date AS q, sum(amount) AS captured
    FROM payments WHERE status = 'captured' GROUP BY 1, 2
)
SELECT mt.method, to_char(qs.q, 'YYYY-"Q"Q') AS quarter, COALESCE(cap.captured, 0) AS captured
FROM methods mt CROSS JOIN quarters qs
LEFT JOIN cap ON cap.method = mt.method AND cap.q = qs.q
ORDER BY 1, 2;
```
→ 20 rows (5 methods × 4 quarters); 4 of them are 0: bank_transfer Q4,
cash_on_delivery Q1 and Q4, gift_card Q2.

**51.**
```sql
WITH RECURSIVE g(src, dst) AS (VALUES ('a', 'b'), ('b', 'c'), ('c', 'a'), ('c', 'd')),
walk(node, hops) AS (
    SELECT 'a', 0
    UNION ALL
    SELECT g.dst, w.hops + 1 FROM walk w JOIN g ON g.src = w.node
) CYCLE node SET is_cycle USING path
SELECT node, hops, is_cycle, path FROM walk;
```
→ 5 rows. `a` at hops 3 is flagged `t` (path `{(a),(b),(c),(a)}`). `d` still appears
because `c → d` is a separate branch that never revisits a node. `CYCLE` stops
only the path that loops.

### Part 5

**52.**
```sql
SELECT c.first_name, c.last_name, b.order_id, round(b.goods, 2) AS goods
FROM customers c
LEFT JOIN LATERAL (
    SELECT o.order_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
    WHERE o.customer_id = c.customer_id
    GROUP BY o.order_id ORDER BY goods DESC LIMIT 1
) AS b ON true
WHERE c.country IN ('Germany', 'Canada')
ORDER BY goods DESC NULLS LAST, 1;
```
→ Olivia (order 18, 1098.10), Anna (40, 498.00), Tom (30, 209.96), Lucas (53,
139.98), Hannah (`NULL`).

**53.**
```sql
SELECT p.product_name, r.order_id, r.order_date
FROM products p
CROSS JOIN LATERAL (
    SELECT o.order_id, o.order_date FROM order_items oi JOIN orders o ON o.order_id = oi.order_id
    WHERE oi.product_id = p.product_id ORDER BY o.order_date DESC, o.order_id DESC LIMIT 2
) AS r
WHERE p.category_id = 9
ORDER BY 1, 3 DESC;
```
→ 8 rows. For example, Clean Code: orders 49 and 38.

**54.**
```sql
SELECT k.category_name, lo.product_name AS cheapest, hi.product_name AS priciest
FROM categories k
CROSS JOIN LATERAL (SELECT product_name FROM products p WHERE p.category_id = k.category_id ORDER BY price LIMIT 1) AS lo
CROSS JOIN LATERAL (SELECT product_name FROM products p WHERE p.category_id = k.category_id ORDER BY price DESC LIMIT 1) AS hi
ORDER BY k.category_id;
```
→ 7 rows. The three parent categories have no products, so `CROSS JOIN` drops them,
which is what "that has products" asked for.

**55.**
```sql
SELECT e.first_name, r.order_id, r.order_date
FROM employees e
CROSS JOIN LATERAL (SELECT o.order_id, o.order_date FROM orders o
                    WHERE o.employee_id = e.employee_id ORDER BY o.order_date DESC LIMIT 2) AS r
ORDER BY 1, 3 DESC;
```
→ 8 rows (Liam 55, 51; Lucia 58, 54; Omar 60, 57; Tom 59, 56).

**56.**
```sql
SELECT k.country, t.first_name, round(t.goods, 2) AS goods
FROM (VALUES ('UK'), ('USA'), ('Germany')) AS k(country)
CROSS JOIN LATERAL (
    SELECT c.first_name, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM customers c JOIN orders o ON o.customer_id = c.customer_id JOIN order_items oi ON oi.order_id = o.order_id
    WHERE c.country = k.country
    GROUP BY c.customer_id, c.first_name
    ORDER BY goods DESC
    FETCH FIRST 2 ROWS WITH TIES
) AS t
ORDER BY 1, 3 DESC;
```
→ Germany: Anna 1644.40, Tom 319.93; UK: James 4494.21; USA: Emily 5624.98. The UK
and the USA each have only one customer who has ordered.

**57.**
```sql
SELECT to_char(m, 'YYYY-MM') AS month, s.orders, s.last_order
FROM generate_series(DATE '2025-01-01', DATE '2025-07-01', interval '1 month') AS m
CROSS JOIN LATERAL (
    SELECT count(*) AS orders, max(o.order_date) AS last_order FROM orders o
    WHERE o.order_date >= m::date AND o.order_date < (m + interval '1 month')::date
) AS s
ORDER BY m;
```
→ 7 rows; March survives as `0 | ␀`. An aggregate with no `GROUP BY` always returns
one row, so this is gap filling with no `LEFT JOIN` needed.

**58.**
```sql
SELECT p.product_name, t.rating, t.customer_id
FROM products p
CROSS JOIN LATERAL (
    SELECT r.rating, r.customer_id FROM reviews r WHERE r.product_id = p.product_id
    ORDER BY r.rating DESC FETCH FIRST 1 ROWS WITH TIES
) AS t
WHERE p.category_id = 3
ORDER BY 1, 3;
```
→ Budget Laptop 15: 3 stars; Laptop Air 13: 5; Laptop Pro 14: **two** 5-star reviews
(customers 3 and 20), both kept by `WITH TIES`.

**59.**
```sql
SELECT o.order_id, o.shipping_cost, round(x.goods, 2) AS goods, x.ship_pct
FROM orders o
CROSS JOIN LATERAL (
    SELECT sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods,
           round(100 * o.shipping_cost / sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 1) AS ship_pct
    FROM order_items oi WHERE oi.order_id = o.order_id
) AS x
WHERE x.ship_pct > 5
ORDER BY x.ship_pct DESC;
```
→ 5 orders: 60 (11.8%), 17 (9.7), 22 (8.7), 55 (7.0), 36 (5.5).

**60.**
```sql
SELECT count(*) FROM order_items oi CROSS JOIN LATERAL generate_series(1, oi.quantity) AS u(n)
WHERE oi.quantity > 1;
```
→ 35 (16 lines × 2 + 1 line × 3).

**61.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id)
SELECT c.first_name, c.last_name, round(lat.goods, 2) AS latest, round(prev.goods, 2) AS previous
FROM customers c
CROSS JOIN LATERAL (SELECT og.goods FROM orders o JOIN og ON og.order_id = o.order_id
                    WHERE o.customer_id = c.customer_id ORDER BY o.order_date DESC LIMIT 1) AS lat
CROSS JOIN LATERAL (SELECT og.goods FROM orders o JOIN og ON og.order_id = o.order_id
                    WHERE o.customer_id = c.customer_id ORDER BY o.order_date DESC OFFSET 1 LIMIT 1) AS prev
WHERE lat.goods > prev.goods
ORDER BY 1;
```
→ James (1899.00 vs 358.20), Laura (549.00 vs 288.00), Michael (1188.99 vs 174.45).
Customers with one order have no `prev` row and drop out. Day 48's `LAG()` makes
this much shorter.

**62.** `ERROR:  invalid reference to FROM-clause entry for table "c"` with
`DETAIL:  The combining JOIN type must be INNER or LEFT for a LATERAL reference.`

**63.**
```sql
SELECT c.first_name, x.order_id
FROM   customers c
LEFT JOIN LATERAL (
    SELECT o.order_id FROM orders o
    WHERE  o.customer_id = c.customer_id
    ORDER  BY o.order_date DESC
    LIMIT  1
) AS x ON true;
```
→ 24 rows, 4 with `NULL`. `OUTER APPLY` → `LEFT JOIN LATERAL … ON true`; `TOP
(1)` → `LIMIT 1`.

### Part 6

**64.**
```sql
SELECT d.department, s.first_name, s.salary
FROM (SELECT DISTINCT department FROM employees) AS d
CROSS JOIN LATERAL (
    SELECT first_name, salary FROM employees e WHERE e.department = d.department
    ORDER BY salary DESC OFFSET 1 LIMIT 1
) AS s
ORDER BY 1;
```
→ Sales: Tom 62000; Support: Grace 44000; Warehouse: Chen 38000. Management (one
person) has no second row and drops out. On ties, "second-highest salary" usually
means the second **distinct** value. Ask the interviewer. Day 47's `dense_rank()` is
the other classic answer.

**65.**
```sql
SELECT customer_id FROM orders WHERE order_date < '2025-01-01'
INTERSECT
SELECT customer_id FROM orders WHERE order_date >= '2025-01-01'
ORDER BY 1;
```
→ customers 1, 3, 5, 6, 16, 20. An `EXISTS … AND EXISTS …` version gives the same.

**66.**
```sql
SELECT p.product_name, count(*) AS times_together
FROM order_items a
JOIN order_items b ON b.order_id = a.order_id AND b.product_id <> a.product_id
JOIN products p ON p.product_id = b.product_id
WHERE a.product_id = (SELECT product_id FROM products WHERE product_name = 'Wireless Mouse')
GROUP BY p.product_name
ORDER BY 2 DESC, 1;
```
→ Laptop Stand 3, Mechanical Keyboard 3, then five products once each. This is the
"frequently bought together" question, a self join of `order_items` (Day 32).

**67.**
```sql
WITH first_orders AS (SELECT customer_id, min(order_date) AS first_date FROM orders GROUP BY customer_id),
q1 AS (SELECT customer_id FROM first_orders WHERE first_date >= '2024-01-01' AND first_date < '2024-04-01')
SELECT count(*) AS q1_cohort,
       count(*) FILTER (WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = q1.customer_id
                                        AND o.order_date >= '2024-10-01' AND o.order_date < '2025-01-01')) AS active_in_q4
FROM q1;
```
→ 11 in the cohort, 9 active in Q4 (82% retention). Phase 6's mini-project builds
full cohort tables.

**68.**
```sql
SELECT to_char(g, 'YYYY-MM') AS month, count(DISTINCT o.customer_id) AS active_customers
FROM generate_series(DATE '2024-07-01', DATE '2025-06-01', interval '1 month') AS g
LEFT JOIN orders o ON o.order_date >= g::date AND o.order_date < (g + interval '1 month')::date
GROUP BY g ORDER BY g;
```
→ 12 rows; March 2025 = 0. `count(DISTINCT o.customer_id)` ignores the `NULL` from
the empty month.

**69.**
```sql
SELECT o.order_id, o.order_date,
       o.order_date - (SELECT max(o2.order_date) FROM orders o2
                       WHERE o2.customer_id = o.customer_id AND o2.order_date < o.order_date) AS days_since_previous
FROM orders o WHERE o.customer_id = 3 ORDER BY o.order_date;
```
→ `NULL`, 66, 62, 71, 73, 56, 179.

**70.**
```sql
SELECT city, country, count(*) AS customers, string_agg(first_name, ', ' ORDER BY first_name) AS names
FROM customers WHERE city IS NOT NULL
GROUP BY city, country HAVING count(*) > 1 ORDER BY 1;
```
→ Berlin, Germany: Anna, Hannah. Grouping by **both** city and country matters in
general (there's more than one Cambridge).

**71.**
```sql
WITH RECURSIVE root_of(category_id, root_id) AS (
    SELECT category_id, category_id FROM categories WHERE parent_category_id IS NULL
    UNION ALL
    SELECT c.category_id, r.root_id FROM categories c JOIN root_of r ON c.parent_category_id = r.category_id
)
SELECT k.category_name AS root,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) FILTER (WHERE o.order_date < '2025-01-01'), 2) AS y2024,
       round(COALESCE(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) FILTER (WHERE o.order_date >= '2025-01-01'), 0), 2) AS y2025
FROM order_items oi
JOIN orders o ON o.order_id = oi.order_id
JOIN products p ON p.product_id = oi.product_id
JOIN root_of r ON r.category_id = p.category_id
JOIN categories k ON k.category_id = r.root_id
GROUP BY k.category_name ORDER BY 2 DESC;
```
→ Electronics 27460.29 / 3515.97; Home & Living 4362.97 / 269.97; Books 776.75 /
100.00. Recursion (Day 43) + `FILTER` (Day 22) in one query.

**72.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id)
SELECT o.shipping_country, count(*) AS orders,
       round((percentile_cont(0.5) WITHIN GROUP (ORDER BY og.goods))::numeric, 2) AS median_goods
FROM orders o JOIN og ON og.order_id = o.order_id
GROUP BY o.shipping_country HAVING count(*) >= 5
ORDER BY 3 DESC;
```
→ UK 283.10 (6 orders), Germany 209.96 (9), USA 104.50 (7). `percentile_cont`
returns `double precision`, which needs `::numeric` before `round(…, 2)` (Day 23).

### Part 7

**73.** A non-recursive, side-effect-free CTE (no volatile functions such as
`random()`) referenced **once** is inlined into the main query, so conditions are
pushed into it and indexes can be used. Referenced more than once (or volatile), it's
materialised: computed once and stored. `MATERIALIZED` forces the stored copy (an
optimisation fence); `NOT MATERIALIZED` forces inlining even with several
references. Before PostgreSQL 12, every CTE was materialised.

**74.** Run the anchor; put its rows in the result and in a **working table**. While
the working table isn't empty, run the recursive term with the self-reference
reading **only the working table** (the previous iteration's new rows). Add its
output to the result and to an intermediate table, then make the intermediate table
the new working table. It's iteration, not recursion, and the evaluation is
semi-naive: each round sees only the delta.

**75.** Each iteration must be computable from the working table alone, row by row.
An aggregate over the CTE, or a second reference to it, would need the whole result
so far (or combine the working table with itself), which the algorithm doesn't
provide. The standard calls this **linear recursion**. Aggregates belong in the
outer query.

**76.** (1) `UNION` with a row that's just the node: revisits become duplicates and
are discarded. Use it for **reachability**. (2) A visited-path string and a
`position()` check. Use it for **routes/hops**, with a depth limit. (3) The `CYCLE`
clause (PostgreSQL 14+): a per-path check that flags the looping row. Use it to walk
**untrusted** hierarchies safely and to **find** the loop. Add a depth limit and
`statement_timeout` as safety nets.

**77.** On the empty month's calendar row, `o.status` is `NULL`; `NULL <>
'cancelled'` is unknown, and `WHERE` discards the row, turning the `LEFT JOIN` into an
inner join. Move the condition into the join: `LEFT JOIN orders o ON … AND o.status
<> 'cancelled'`, and count `o.order_id`, not `*`.

**78.** An aggregate with no `GROUP BY` always returns exactly one row (count 0, other
aggregates `NULL`), so the cross join always has a partner. `ORDER BY … LIMIT 3`
over no matching rows returns **zero** rows, and a cross join with nothing produces
nothing. Use `LEFT JOIN LATERAL … ON true` for the second kind.

**79.** Adjacency list (`parent_id` + recursive CTEs), materialized path (`'1/2/3'`,
`ltree`), closure table (all ancestor–descendant pairs), nested sets (`lft`/`rgt`).
For read-heavy, rarely changed trees: a **closure table** or **materialized path**.
Subtree queries become plain joins or prefix matches, and the rare writes can afford
the maintenance. The adjacency list stays the source of truth if you keep one.

**80.** Relational algebra (σ, π, ⋈, ∪, −, ρ) can only combine relations a fixed
number of times, so it can't express **transitive closure** ("everything reachable
at any depth"), a result Aho and Ullman proved in 1979. Computing it needs a least
fixed point: repeat until nothing new appears. SQL:1999 added recursive queries to
do exactly that.

---

## Scoring

| Part | Topic | Max |
|---|---|---|
| 1 | Subqueries | 15 |
| 2 | CTEs | 12 |
| 3 | Recursive CTEs & `generate_series` | 12 |
| 4 | Trees, graphs, gap filling | 12 |
| 5 | `LATERAL` | 12 |
| 6 | Interview-style mixed | 9 |
| 7 | Concepts | 8 |
| | **Total** | **80** |

**My score: _____ / 80**

| Score | Verdict |
|---|---|
| 72–80 | Excellent. Window functions will feel like a gift. |
| 60–71 | Pass. Redo what you missed, then Day 46. |
| 45–59 | Re-read the days behind your weakest two parts, then retake those parts. |
| < 45 | Repeat Days 41–44 before Phase 6. |

**Special rules:** whatever your total,

- any error in **9** or **14** → re-read Day 37, Part 2 (`NOT IN` + `NULL`, `ALL`
  over empty sets);
- any error in **49** or **77** → re-read Day 43, Part 5 (gap-fill filters);
- any error in **33**, **34** or **35** → re-read Day 42, Parts 3–4 (termination and
  types).

### Diagnostic

| Weak part | Re-read |
|---|---|
| 1 | Days 36–39 (Checkpoint 7's diagnostic table) |
| 2 | Day 41, Parts 2–5 |
| 3 | Day 42, Parts 2–6 |
| 4 | Day 43, Parts 1–5 |
| 5 | Day 44, Parts 1–3 |
| 6 | The day each solution cites |
| 7 | The day behind each miss |

---

## What's next

**Day 46 — Window functions, part 1.** Several answers today were long because
"compare this row with its neighbours" (the previous order, the rank within a group,
the running total) had to be done with correlated subqueries or `LATERAL`. Window
functions (`OVER (PARTITION BY … ORDER BY …)`) do it directly, keeping every row
while computing across related rows. They're the single most-tested SQL topic in
mid- and senior-level interviews, and Phase 6 is devoted to them.
