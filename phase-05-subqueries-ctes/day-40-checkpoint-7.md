# Day 40 — ✅ Checkpoint 7 (Subqueries)

> **Phase** 5 · Subqueries & CTEs
> **Level** Confident Beginner
> **Time** 150–180 minutes
> **Prerequisites** Days 01–39
> **New concepts** None. This is the subquery exam.
> **Pass mark** 53 / 70 (75%)

---

## How to take this checkpoint

Close everything except `psql` and the data dictionary. Solutions aren't allowed.
Work in order, mark honestly, and record your score in `PROGRESS.md`.

For every subquery, before you run it, answer two questions:

1. **How many rows can it return?** One (scalar), many (`IN`/`ANY`/`ALL`/derived),
   or "does any exist" (`EXISTS`)?
2. **Can it contain a `NULL`?** If it's on the right of `NOT IN` or `ALL`, that
   decides whether your answer is correct.

> **Available:** everything from Days 1–39.
>
> **Not available:** CTEs, `LATERAL`, window functions.

---

## Part 1 — Scalar subqueries (Day 36) · 12 problems

1. Products heavier than the average product.
2. The oldest customer (with a known birth date).
3. The orders with the lowest **non-zero** shipping cost.
4. The highest-paid person in Support, via a subquery.
5. Reviews of the Laptop Air 13, looking the product up by name.
6. The percentage of orders that were delivered, with a scalar subquery for the
   total.
7. Categories with more products than the average category.
8. The second-**lowest** salary.
9. The three products with the largest share of all units in stock.
10. The latest order with status `shipped`.
11. What does a scalar subquery return when it finds no rows? What does that do to
    `WHERE x > (subquery)`?
12. Why is `WHERE customer_id = (SELECT customer_id FROM orders WHERE
    shipping_country = 'Kenya')` a bug waiting to happen even if it runs today?

## Part 2 — `IN`, `ANY`, `ALL` (Day 37) · 15 problems

13. Products that have been sold with a discount of 10% or more.
14. Customers who have ordered but never reviewed, with `IN` and `NOT IN`.
15. `SELECT count(*) FROM products WHERE supplier_id NOT IN (SELECT supplier_id
    FROM suppliers WHERE country = 'China');` returns 19. There are 25 products and
    5 from the Chinese supplier. Where did the 25th go?
16. Products dearer than every Electronics (category 1) product.
17. Products cheaper than **at least one** programming book.
18. Employees earning at least as much as everyone in Sales.
19. Customers who have ordered from salesperson Haddad (nested `IN`).
20. How many order lines are for a product the same customer rated 5 stars?
21. `SELECT count(*) FROM categories WHERE category_id NOT IN (SELECT
    parent_category_id FROM categories);` — predict, run, explain.
22. `price > ALL (SELECT price FROM products WHERE supplier_id = 999)` — how many
    rows? Why?
23. Which is equivalent to `IN`: `= ANY` or `= ALL`? Which is equivalent to
    `NOT IN`?
24. Why does a `NULL` in the subquery break `NOT IN` but not `IN`? Answer with the
    `AND`/`OR` expansion.
25. When is `NOT IN (SELECT …)` safe?
26. What does `x <> ANY (SELECT …)` actually mean?
27. What do `> ALL` and `> ANY` return over an empty subquery?

## Part 3 — `EXISTS` and correlated subqueries (Day 38) · 20 problems

28. Customers who wrote a review with more than 40 helpful votes.
29. Suppliers none of whose products appear in a returned order.
30. Products cheaper than their own category's average.
31. Platinum customers with their review count and order count (correlated scalar
    subqueries).
32. The first order of customers 19 and 20.
33. The lowest-paid employee in each department.
34. Customers who bought **every** kitchen product (category 6).
35. Free-shipping orders with no discounted line.
36. Programming books with their number of distinct buyers.
37. Salespeople who have sold to a platinum customer.
38. Reviews rated more than one star below their product's average rating.
39. Customers who have had an order shipped to a country other than their own.
40. The most recently added product(s) in each category.
41. Employees' seniority rank (1 = earliest hire), top five.
42. `SELECT count(*) FROM customers c WHERE EXISTS (SELECT 1 FROM orders o WHERE
    o.status = 'pending');` returns 24. Explain.
43. Customers all of whose orders shipped free (and who have at least one order).
44. Products with more reviews than half their number of order lines.
45. Suppliers with an out-of-stock product but no discontinued product.
46. Customers who have bought from at least four different categories (correlated
    count).
47. Explain why `NOT EXISTS` doesn't suffer from `NOT IN`'s `NULL` problem.

## Part 4 — Derived tables (Day 39) · 13 problems

48. Classify ordering customers as `heavy` (5+ orders), `regular` (3–4) or `light`,
    and count each class.
49. Mean, median and mode of reviews per reviewing customer.
50. Products whose price per kilogram exceeds 1000, filtering on the computed
    column.
51. The most units on any single order.
52. Average lifetime goods per customer by tier, with never-orderers counting as 0.
53. How many customers ordered but never reviewed (a derived `EXCEPT`)?
54. Employees with at least five full years of service on 2025-07-07, filtering on
    the computed years.
55. The average of per-product average ratings vs the overall average rating.
56. Reviews per helpful-vote band: under 10, 10–29, 30+.
57. Orders whose number of payment rows isn't exactly 1.
58. Why can't a derived table refer to another table in the same `FROM` clause?
    What's the exception?
59. Is the derived table alias required? Answer for PostgreSQL 16 and for everything
    else.
60. When does an `ORDER BY` inside a derived table affect the final result?

## Part 5 — Concepts · 10 problems

61. Name the five kinds of subquery you've learned by where they appear and what
    they return.
62. What's the difference between a correlated and an uncorrelated subquery? How
    many times is each evaluated, logically and in practice?
63. Give the four ways to write "customers who never ordered" and say which you'd
    use in production.
64. What is relational division? Write the double-`NOT EXISTS` template.
65. What goes wrong if an `EXISTS` subquery forgets its correlation condition?
66. Explain alias shadowing with an example.
67. `IN (SELECT …)` vs `JOIN` for "customers who have ordered" — which, and why?
68. How does PostgreSQL usually execute `NOT EXISTS`? And `NOT IN`?
69. Why does averaging averages differ from the overall average?
70. What does the `HINT` "you must mark this subquery with LATERAL" mean?

---

## Solutions

### Part 1

**1.**
```sql
SELECT product_name, weight_kg FROM products
WHERE  weight_kg > (SELECT avg(weight_kg) FROM products)
ORDER  BY 2 DESC;
```
→ Standing Desk, Bookshelf, Office Chair, Coffee Maker.

**2.**
```sql
SELECT first_name, last_name, birth_date FROM customers
WHERE  birth_date = (SELECT min(birth_date) FROM customers);
```
→ Michael O'Connor, 1977-11-12.

**3.**
```sql
SELECT order_id, shipping_cost FROM orders
WHERE  shipping_cost = (SELECT min(shipping_cost) FROM orders WHERE shipping_cost > 0)
ORDER  BY 1;
```
→ orders 5, 24, 43 at 2.99.

**4.**
```sql
SELECT first_name, salary FROM employees
WHERE  salary = (SELECT max(salary) FROM employees WHERE department = 'Support');
```
→ Aiko, 76000. (Checking `department = 'Support'` in the outer query too would
be more precise — someone elsewhere could earn exactly 76000.)

**5.**
```sql
SELECT review_id, rating, helpful_votes FROM reviews
WHERE  product_id = (SELECT product_id FROM products WHERE product_name = 'Laptop Air 13')
ORDER  BY 1;
```
→ reviews 5, 6, 7.

**6.**
```sql
SELECT round(100.0 * count(*) / (SELECT count(*) FROM orders), 1)
FROM   orders WHERE status = 'delivered';
```
→ 78.3.

**7.**
```sql
SELECT category_id, count(*) FROM products
GROUP  BY category_id
HAVING count(*) > (SELECT count(*)::numeric / count(DISTINCT category_id) FROM products)
ORDER  BY 1;
```
→ categories 1, 9, 10 (average 25 / 7 = 3.57).

**8.** `SELECT min(salary) FROM employees WHERE salary > (SELECT min(salary) FROM employees);`
→ 38000.00.

**9.**
```sql
SELECT product_name, stock_quantity,
       round(100.0 * stock_quantity / (SELECT sum(stock_quantity) FROM products), 1) AS pct
FROM   products
ORDER  BY 3 DESC
LIMIT  3;
```
→ Wireless Mouse 17.5, USB-C Hub 13.1, Clean Code 8.7.

**10.** `SELECT order_id FROM orders WHERE order_date = (SELECT max(order_date) FROM orders WHERE status = 'shipped');`
→ 56.

**11.** `NULL`; and `x > NULL` is `UNKNOWN`, so every row is filtered out.

**12.** Kenya has three orders, so this errors (`more than one row returned by a
subquery used as an expression`). Even if a lookup returned one row today, only a
key or unique constraint guarantees it tomorrow.

### Part 2

**13.**
```sql
SELECT product_name FROM products
WHERE  product_id IN (SELECT product_id FROM order_items WHERE discount_pct >= 0.1)
ORDER  BY 1;
```
→ Coffee Maker, Laptop Pro 14, Noise Cancelling Headphones, Smartphone X.

**14.**
```sql
SELECT first_name, last_name FROM customers
WHERE  customer_id NOT IN (SELECT customer_id FROM reviews)
  AND  customer_id IN     (SELECT customer_id FROM orders)
ORDER  BY 2;
```
→ Marie Dubois, Chloe Martin, Lucas Meyer, Peter Novak. (`reviews.customer_id`
is `NOT NULL`, so the `NOT IN` is safe.)

**15.** Product 25 has `supplier_id IS NULL`. `NULL NOT IN (6)` is `UNKNOWN`, so the
webcam is dropped. `NULL` on the **left** of `NOT IN` loses that row.

**16.**
```sql
SELECT product_name, price FROM products
WHERE  price > ALL (SELECT price FROM products WHERE category_id = 1)
ORDER  BY 2;
```
→ 6 products above 429.00.

**17.**
```sql
SELECT product_name, price FROM products
WHERE  price < ANY (SELECT price FROM products WHERE category_id = 9)
ORDER  BY 2;
```
→ 6 products below 55.00 (including three books cheaper than the dearest book).

**18.**
```sql
SELECT first_name FROM employees
WHERE  salary >= ALL (SELECT salary FROM employees WHERE department = 'Sales')
ORDER  BY 1;
```
→ Marcus, Sofia.

**19.**
```sql
SELECT first_name FROM customers
WHERE  customer_id IN (SELECT customer_id FROM orders
                       WHERE  employee_id IN (SELECT employee_id FROM employees
                                              WHERE  last_name = 'Haddad'))
ORDER  BY 1;
```
→ Carlos, Fatima, Grace, Olivia, Yuki.

**20.**
```sql
SELECT count(*) FROM order_items
WHERE  (order_id, product_id) IN (SELECT o.order_id, r.product_id
                                  FROM   orders o
                                  JOIN   reviews r ON r.customer_id = o.customer_id
                                  WHERE  r.rating = 5);
```
→ 20.

**21.** → 0. The three root categories have a `NULL` `parent_category_id`, which
poisons `NOT IN`. The leaf categories (6) need `WHERE parent_category_id IS NOT
NULL` inside — or `NOT EXISTS`.

**22.** 25 — `> ALL` over an empty set is true.

**23.** `IN` = `= ANY`; `NOT IN` = `<> ALL`.

**24.** `x IN (a, NULL)` = `x = a OR x = NULL`: one `TRUE` settles an `OR`.
`x NOT IN (a, NULL)` = `x <> a AND x <> NULL`: an `AND` needs every term `TRUE`, and
`x <> NULL` never is.

**25.** When the subquery's column is guaranteed `NOT NULL` (constraint), or when
it filters `IS NOT NULL` itself. Even then `NOT EXISTS` is the safer habit.

**26.** "Different from at least one value" — true for almost everything. "Not in"
is `<> ALL`.

**27.** `> ALL (empty)` is `true`; `> ANY (empty)` is `false`.

### Part 3

**28.**
```sql
SELECT c.first_name FROM customers c
WHERE  EXISTS (SELECT 1 FROM reviews r
               WHERE  r.customer_id = c.customer_id AND r.helpful_votes > 40)
ORDER  BY 1;
```
→ Anna, Emily, Ingrid, Rajesh, Tom.

**29.**
```sql
SELECT s.supplier_name FROM suppliers s
WHERE  NOT EXISTS (SELECT 1
                   FROM   products p
                   JOIN   order_items oi ON oi.product_id = p.product_id
                   JOIN   orders o       ON o.order_id    = oi.order_id
                   WHERE  p.supplier_id = s.supplier_id AND o.status = 'returned')
ORDER  BY 1;
```
→ 4 suppliers (not TechSource — headphones — nor Atlas — the desk).

**30.**
```sql
SELECT p.product_name, p.price FROM products p
WHERE  p.price < (SELECT avg(p2.price) FROM products p2 WHERE p2.category_id = p.category_id)
ORDER  BY 1;
```
→ 14 products.

**31.**
```sql
SELECT c.first_name,
       (SELECT count(*) FROM reviews r WHERE r.customer_id = c.customer_id) AS reviews,
       (SELECT count(*) FROM orders o  WHERE o.customer_id = c.customer_id) AS orders
FROM   customers c
WHERE  c.loyalty_tier = 'platinum'
ORDER  BY 1;
```
→ Emily `5 | 7`, Michael `3 | 4`.

**32.**
```sql
SELECT o.customer_id, o.order_id, o.order_date FROM orders o
WHERE  o.order_date = (SELECT min(o2.order_date) FROM orders o2 WHERE o2.customer_id = o.customer_id)
  AND  o.customer_id IN (19, 20)
ORDER  BY 1;
```
→ 19: order 13; 20: order 25.

**33.**
```sql
SELECT e.first_name, e.department FROM employees e
WHERE  e.salary = (SELECT min(e2.salary) FROM employees e2 WHERE e2.department = e.department)
ORDER  BY 2;
```
→ Sofia, Liam, Ivan, Fatima.

**34.** The double `NOT EXISTS` with `category_id = 6` → **0 rows**. Nobody has
bought all three kitchen products.

**35.**
```sql
SELECT o.order_id FROM orders o
WHERE  NOT EXISTS (SELECT 1 FROM order_items oi
                   WHERE  oi.order_id = o.order_id AND oi.discount_pct > 0)
  AND  o.shipping_cost = 0
ORDER  BY 1;
```
→ 7 orders.

**36.**
```sql
SELECT p.product_name,
       (SELECT count(DISTINCT o.customer_id)
        FROM   order_items oi JOIN orders o ON o.order_id = oi.order_id
        WHERE  oi.product_id = p.product_id) AS buyers
FROM   products p
WHERE  p.category_id = 9
ORDER  BY 2 DESC, 1;
```
→ 4 buyers each.

**37.**
```sql
SELECT e.first_name FROM employees e
WHERE  EXISTS (SELECT 1 FROM orders o
               JOIN   customers c ON c.customer_id = o.customer_id
               WHERE  o.employee_id = e.employee_id AND c.loyalty_tier = 'platinum')
ORDER  BY 1;
```
→ Liam, Lucia.

**38.**
```sql
SELECT r.review_id, r.product_id, r.rating FROM reviews r
WHERE  r.rating < (SELECT avg(r2.rating) FROM reviews r2 WHERE r2.product_id = r.product_id) - 1
ORDER  BY 1;
```
→ review 4 (Laptop Pro 14, 3 stars vs 4.25), review 17 (mouse, 2 vs 3.67).

**39.**
```sql
SELECT c.first_name, c.last_name FROM customers c
WHERE  EXISTS (SELECT 1 FROM orders o
               WHERE  o.customer_id = c.customer_id AND o.shipping_country <> c.country)
ORDER  BY 2;
```
→ **0 rows** — every order ships to the customer's home country.

**40.**
```sql
SELECT p.category_id, p.product_name, p.added_on FROM products p
WHERE  p.added_on = (SELECT max(p2.added_on) FROM products p2 WHERE p2.category_id = p.category_id)
ORDER  BY 1, 2;
```
→ 10 rows — ties in categories 1, 9 and 10 (products added on the same day).

**41.**
```sql
SELECT e.first_name,
       (SELECT count(*) FROM employees e2 WHERE e2.hire_date < e.hire_date) + 1 AS seniority
FROM   employees e
ORDER  BY 2
LIMIT  5;
```
→ Sofia, Marcus, Priya, Aiko, Tom.

**42.** The subquery isn't correlated. "Does any pending order exist?" is true, so
every customer passes.

**43.**
```sql
SELECT c.first_name FROM customers c
WHERE  EXISTS     (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id)
  AND  NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
                                            AND o.shipping_cost > 0)
ORDER  BY 1;
```
→ Emily. Without the first condition, the four never-orderers would qualify too.

**44.**
```sql
SELECT p.product_name FROM products p
WHERE  (SELECT count(*) FROM reviews r WHERE r.product_id = p.product_id)
     > (SELECT count(*) FROM order_items oi WHERE oi.product_id = p.product_id) / 2.0
ORDER  BY 1;
```
→ 5 products. `/ 2.0` avoids integer division.

**45.**
```sql
SELECT s.supplier_name FROM suppliers s
WHERE  EXISTS     (SELECT 1 FROM products p WHERE p.supplier_id = s.supplier_id AND p.stock_quantity = 0)
  AND  NOT EXISTS (SELECT 1 FROM products p WHERE p.supplier_id = s.supplier_id AND p.is_discontinued)
ORDER  BY 1;
```
→ Atlas Furniture Co.

**46.**
```sql
SELECT c.customer_id FROM customers c
WHERE  (SELECT count(DISTINCT p.category_id)
        FROM   orders o
        JOIN   order_items oi ON oi.order_id   = o.order_id
        JOIN   products p     ON p.product_id  = oi.product_id
        WHERE  o.customer_id = c.customer_id) >= 4
ORDER  BY 1;
```
→ 3, 10, 16.

**47.** `EXISTS` asks whether a matching row exists — `true` or `false`, never
`NULL`. A row whose key is `NULL` simply doesn't match, so it's not found; there's
no `UNKNOWN` to poison the result.

### Part 4

**48.**
```sql
SELECT spend, count(*)
FROM   (SELECT customer_id,
               CASE WHEN count(*) >= 5 THEN 'heavy'
                    WHEN count(*) >= 3 THEN 'regular'
                    ELSE 'light'
               END AS spend
        FROM   orders GROUP BY customer_id) AS t
GROUP  BY 1
ORDER  BY 2 DESC;
```
→ regular 9, light 8, heavy 3.

**49.**
```sql
SELECT round(avg(n), 2),
       percentile_cont(0.5) WITHIN GROUP (ORDER BY n),
       mode() WITHIN GROUP (ORDER BY n)
FROM   (SELECT customer_id, count(*) AS n FROM reviews GROUP BY customer_id) AS t;
```
→ `2.25 | 2 | 1`.

**50.**
```sql
SELECT *
FROM   (SELECT product_name, round(price / NULLIF(weight_kg, 0), 2) AS per_kg
        FROM   products) AS t
WHERE  t.per_kg > 1000
ORDER  BY 2 DESC;
```
→ 5 products; Smart Watch 5533.33 per kg.

**51.** `SELECT max(n) FROM (SELECT order_id, sum(quantity) AS n FROM order_items GROUP BY order_id) AS t;`
→ 5.

**52.**
```sql
SELECT t.tier, round(avg(t.goods), 2)
FROM   (SELECT COALESCE(c.loyalty_tier, 'none') AS tier, c.customer_id,
               COALESCE(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 0) AS goods
        FROM   customers c
        LEFT JOIN orders o       ON o.customer_id = c.customer_id
        LEFT JOIN order_items oi ON oi.order_id   = o.order_id
        GROUP  BY c.customer_id) AS t
GROUP  BY 1
ORDER  BY 2 DESC;
```
→ platinum 4618.69 … none 391.99. (Summing only line values after the chain is
safe — Day 34.)

**53.** `SELECT count(*) FROM (SELECT customer_id FROM orders EXCEPT SELECT customer_id FROM reviews) AS t;`
→ 4.

**54.**
```sql
SELECT *
FROM   (SELECT first_name, last_name,
               EXTRACT(YEAR FROM age(DATE '2025-07-07', hire_date))::int AS years
        FROM   employees) AS t
WHERE  years >= 5
ORDER  BY years DESC;
```
→ 6 employees.

**55.**
```sql
SELECT round(avg(avg_rating), 2) AS avg_of_product_avgs,
       (SELECT round(avg(rating), 2) FROM reviews) AS overall
FROM   (SELECT product_id, avg(rating) AS avg_rating FROM reviews GROUP BY product_id) AS t;
```
→ 4.14 vs 4.11.

**56.**
```sql
SELECT band, count(*)
FROM   (SELECT CASE WHEN helpful_votes < 10 THEN '1: <10'
                    WHEN helpful_votes < 30 THEN '2: 10-29'
                    ELSE '3: 30+'
               END AS band
        FROM   reviews) AS t
GROUP  BY 1
ORDER  BY 1;
```
→ 7, 18, 11.

**57.**
```sql
SELECT *
FROM   (SELECT o.order_id,
               (SELECT count(*) FROM payments p WHERE p.order_id = o.order_id) AS payments
        FROM   orders o) AS t
WHERE  payments <> 1
ORDER  BY 2 DESC, 1;
```
→ 8 orders: 8 and 23 with two, six with none.

**58.** A derived table is computed independently of the other `FROM` items, so
their rows aren't available to it. `LATERAL` (Day 44) lifts the restriction and
evaluates the subquery once per row of the tables to its left.

**59.** Optional in PostgreSQL 16+; required in earlier PostgreSQL versions and in
other major databases. Always write it.

**60.** Only together with `LIMIT`/`OFFSET` (it decides *which* rows are kept). On
its own it guarantees nothing about the outer query's order.

### Part 5

**61.** Scalar (one value — `SELECT`, `WHERE`, `HAVING`, expressions);
list (`IN`/`NOT IN`/`ANY`/`ALL` — `WHERE`/`HAVING`); existence (`EXISTS`/`NOT
EXISTS`); derived table (a whole table — `FROM`/`JOIN`); correlated (any of the
first three referring to the outer row).

**62.** An uncorrelated subquery doesn't reference the outer query: logically and
in practice it's computed once (an InitPlan). A correlated one references the
outer row: logically once per outer row; PostgreSQL often turns `EXISTS`/`IN`
into a semi/anti join instead, but correlated scalar subqueries usually run per
row (a SubPlan).

**63.** `LEFT JOIN … WHERE o.order_id IS NULL`; `NOT EXISTS`; `NOT IN` (only with a
`NOT NULL` column); `EXCEPT`. In production: `NOT EXISTS` (or the anti-join) —
`NULL`-safe and planned as an anti join.

**64.** "X for which there is no Y they lack":
```sql
SELECT … FROM x
WHERE  NOT EXISTS (SELECT 1 FROM y
                   WHERE  <y is in the target set>
                     AND  NOT EXISTS (SELECT 1 FROM link
                                      WHERE link.x = x.id AND link.y = y.id));
```

**65.** It's evaluated once and returns the same answer for every outer row — so
`EXISTS` keeps everything or nothing.

**66.** Reusing the outer alias inside the subquery: `FROM customers c WHERE EXISTS
(SELECT 1 FROM orders c WHERE c.customer_id = c.customer_id)` — both `c`s mean
`orders`, so the condition compares a row with itself and is always true.

**67.** `IN` (or `EXISTS`): a semi-join returns each customer once; a `JOIN` returns
one row per order and needs `DISTINCT` to undo the duplication.

**68.** `NOT EXISTS` → an Anti Join (hash, merge or nested loop). `NOT IN` → a
filter with a (hashed) SubPlan, because its `NULL` semantics prevent the anti-join
transformation.

**69.** Averaging averages gives each group equal weight regardless of its size;
the overall average weights each row equally.

**70.** A subquery in `FROM` is referring to another `FROM` item, which a plain
derived table can't do. Marking it `LATERAL` makes it a per-row subquery allowed
to reference tables to its left (Day 44).

---

## Scoring

| Part | Topic | Max |
|---|---|---|
| 1 | Scalar subqueries | 12 |
| 2 | `IN` / `ANY` / `ALL` | 15 |
| 3 | `EXISTS` and correlation | 20 |
| 4 | Derived tables | 13 |
| 5 | Concepts | 10 |
| | **Total** | **70** |

**My score: _____ / 70**

| Score | Verdict |
|---|---|
| 63–70 | Excellent — CTEs will feel like a formatting improvement. |
| 53–62 | Pass. Redo what you missed, then Day 41. |
| 40–52 | Redo Days 37 and 38, then retake Parts 2 and 3. |
| < 40 | Repeat Days 36–39. |

**Special rule: any error in problems 15, 21, 24 or 25 means re-reading Day 37,
Part 2**, whatever your total. `NOT IN` + `NULL` is the most expensive single
mistake in this program.

### Diagnostic

| Weak part | Re-read |
|---|---|
| 1 | Day 36, Parts 3–4 |
| 2 | **Day 37**, Parts 2–3 |
| 3 | Day 38, Parts 2–5 |
| 4 | Day 39, Parts 1–2 |
| 5 | The day behind each miss |

---

## What's next

**Day 41 — Common table expressions (`WITH`).** Everything you've nested today —
derived tables inside derived tables, subqueries inside subqueries — can be
written as a sequence of **named steps** at the top of the query. It's the
biggest readability upgrade in SQL, and it comes with a real performance
question: does PostgreSQL compute each step once, or fold it into the main query?
