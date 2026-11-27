# Day 35 — ✅ Checkpoint 6 + Mini-Project 1: The Business Review

> **Phase** 4 · Joins & Set Operations
> **Level** Confident Beginner
> **Time** 3–4 hours (split across two sittings if you need to)
> **Prerequisites** Days 01–34
> **New concepts** None. Part A is the Phase 4 exam; Part B is your first
> mini-project.
> **Pass mark** 75 / 100 (Part A 60 + Part B 40)

---

## How to take this day

**Part A** is a closed-book checkpoint: 60 problems on self, cross and non-equi
joins, set operations, joins with aggregation, and everything from Checkpoint 5.
`\d` and `datasets/DATA_DICTIONARY.md` are allowed; solutions aren't.

**Part B** is a mini-project. You are the analyst; the managing director wants a
**monthly business review** — eight reports, each one query. You may look back at
any earlier day's file while building it — that's how real work is done — but
not at this day's solutions. It's marked with a rubric at the end.

For every query, in both parts, write down the **grain** ("one row per …") before
you write the `FROM` clause. It is the single habit that separates correct
reporting SQL from plausible-looking reporting SQL.

> **Available:** everything from Days 1–34.
>
> **Not available:** subqueries outside `FROM`/`JOIN`, CTEs, window functions.

---

# Part A — Checkpoint (60 points)

## A1 — Self, cross and non-equi joins (Day 32) · 10 problems

1. Warehouse employees with their manager's first name and job title.
2. Every manager with their number of direct reports (managers only).
3. Pairs of Kitchen products (category 6), each pair once.
4. How many pairs of customers share a loyalty tier? (Each pair once; customers
   with no tier don't pair.)
5. The employee with the **fourth**-highest salary, by self join.
6. Row count of `employees CROSS JOIN categories`.
7. Programming books bought in the same order, with how often each pair occurs.
8. Orders placed within 7 days of the customer's signup date (including orders
   dated *before* signup). Explain the odd one.
9. `orders NATURAL JOIN payments` returns how many rows, and why?
10. `suppliers NATURAL JOIN reviews` returns 13 rows. Explain each part of that
    number without running anything else.

## A2 — Set operations (Day 33) · 10 problems

11. Countries that have both a gold and a silver customer.
12. Products ordered at some point but not in 2025, with `EXCEPT`.
13. Suppliers and German or Chinese customers in one list: kind, name, country.
14. Customers who have had a delivered order **and** a cancelled or returned one.
15. What is the difference between `UNION` and `UNION ALL`, and which should be
    your default?
16. `SELECT country FROM customers EXCEPT ALL SELECT country FROM customers WHERE
    is_active;` — predict the result, then run it.
17. Write `A UNION B INTERSECT C` with the parentheses PostgreSQL implicitly adds.
18. Why does `SELECT employee_id FROM orders EXCEPT SELECT employee_id FROM
    employees` return a row, while the equivalent anti-join returns none?
19. You need a full outer join in MySQL. Write the pattern in general form, and
    say why `UNION` (without `ALL`) is subtly wrong for it.
20. `ORDER BY length(name)` after a `UNION` fails. Why, and what are two fixes?

## A3 — Joins with aggregation (Day 34) · 10 problems

21. German customers with order count and review count, both correct, zeros
    included.
22. Orders with three or more lines: line count, goods, captured payment.
23. Average order value (goods) per customer country, for countries with at least
    four orders.
24. Each department's headcount and its share of all employees.
25. Accessories (category 10) with stock and units sold, 0 if unsold.
26. The average number of orders per **ordering** customer, and per customer
    overall. Why do they differ?
27. Goods and shipping per loyalty tier, both correct.
28. Each supplier's share of total revenue.
29. Customers with at least two orders worth more than 500 each.
30. The most lines on any single order, as the `max` of a derived table.

## A4 — Joins in general (Days 26–31) · 20 problems

31. Name the three ways a join silently produces wrong numbers, and one defence
    against each.
32. What's the difference between putting a condition in `ON` and in `WHERE` for
    a left join? Give a one-line example of each doing something different.
33. Why must an anti-join test the right table's primary key?
34. State the grain of `customers JOIN orders JOIN payments`.
35. Which is safe to `sum` at the grain of problem 34: `payments.amount` or
    `orders.shipping_cost`?
36. Out-of-stock products with category and supplier (`(none)` if missing).
37. Gold customers with the number of free-shipping orders each, including zero.
38. Laptops and phones (categories 3, 4) that have **never** received a rating
    below 4.
39. Customers outside India who have bought from Delhi Print House (supplier 4).
40. Cancelled orders with the salesperson's and customer's first names.
41. Per category (all ten): distinct customers who have bought from it.
42. For Berlin, Lyon and Mumbai: how many customers live there and how many orders
    shipped there — using a full join.
43. Row count of `customers JOIN orders JOIN payments`.
44. Bronze customers with no delivered order, via `GROUP BY … HAVING`.
45. A colleague writes this for "delivered orders per employee, including
    zeros":
    ```sql
    SELECT e.first_name, count(o.order_id)
    FROM   employees e
    LEFT JOIN orders o ON o.employee_id = e.employee_id
    WHERE  o.status = 'delivered' OR o.order_id IS NULL
    GROUP  BY e.employee_id;
    ```
    It returns the right numbers today. Is it correct? When would it break?
46. Reviews with more than 50 helpful votes, with product and reviewer names.
47. Per supplier country: products and total order lines, including products never
    sold.
48. Shipping countries where the order contained a product from a supplier in that
    same country.
49. Each German or Indian customer's **first** order and how many days after
    signup it came — without window functions.
50. Home & Living products (children of category 5) with review counts, zeros
    included.

## A5 — Concepts · 10 problems

51. Define superkey, candidate key, primary key and alternate key.
52. How does SQL differ from Codd's relational model? Name two ways.
53. Does PostgreSQL index foreign-key columns automatically? Does MySQL?
54. What does `count(*)` count after a left join, and what should you count
    instead?
55. Why is `sum(DISTINCT amount)` not a fix for fan-out?
56. When is `count(DISTINCT key)` an acceptable fix, and what does it cost?
57. What does `FULL JOIN … ON a.x < b.y` do in PostgreSQL?
58. Why is `NATURAL JOIN` dangerous? Give the example from our schema.
59. What is the aggregate-before-join pattern, in four steps?
60. Name four ways to write an anti-join, and the day each is taught.

---

# Part B — Mini-Project 1: The Monthly Business Review (40 points)

The managing director wants one pack of eight reports. Each report is **one
query**. Each is worth 5 points (see the rubric after the solutions). The data
ends on 2025-07-07; use that date as "today" wherever one is needed, so your
results are reproducible.

**Report 1 — Executive summary.** One row: total customers, customers who have
ordered, total orders, delivered orders, goods booked (all order lines), cash
captured, cash refunded, net cash, and average order value (goods ÷ orders).

**Report 2 — Monthly trend.** One row per month from January 2024 to July 2025:
orders, goods value of those orders, and new customer signups. A month with signups
but no orders must still appear.

**Report 3 — Category performance.** One row per category that has sales,
excluding cancelled and returned orders: units, revenue, share of revenue (%),
margin (%), number of reviews and average rating.

**Report 4 — Customer leaderboard.** The top 10 customers by revenue (excluding
cancelled and returned orders): name, tier, orders, revenue, average order value,
last order date, number of reviews.

**Report 5 — Sales team scorecard.** Every Sales employee: name, manager's first
name, orders, % delivered, delivered revenue, commission earned on delivered
revenue, distinct customers served. The director (no orders) must appear.

**Report 6 — Supplier review.** Every supplier: country, products, out-of-stock
products, units sold, revenue, average rating of their products.

**Report 7 — Data-quality check.** One row per check with the number of offending
rows: customers who never ordered; products never ordered; non-cancelled,
non-pending orders with no captured payment; orders placed before signup; reviews
written before signup; reviews by customers who never bought the product; products
with no supplier.

**Report 8 — Win-back list.** Active customers whose last non-cancelled,
non-returned order was more than 180 days before 2025-07-07: name, email, tier,
last order date, days since, lifetime goods. Highest lifetime value first.

---

## Solutions — Part A

### A1

**1.**
```sql
SELECT e.first_name, m.first_name AS manager, m.job_title
FROM   employees e
JOIN   employees m ON m.employee_id = e.manager_id
WHERE  e.department = 'Warehouse'
ORDER  BY e.employee_id;
```
→ Priya (manager Sofia, CEO), Chen and Fatima (manager Priya).

**2.**
```sql
SELECT m.first_name, count(e.employee_id)
FROM   employees m
LEFT JOIN employees e ON e.manager_id = m.employee_id
GROUP  BY m.employee_id
HAVING count(e.employee_id) > 0
ORDER  BY 2 DESC, 1;
```
→ Marcus 4, Sofia 3, Aiko 2, Priya 2. (An inner join without the `HAVING`
gives the same result.)

**3.**
```sql
SELECT a.product_name, b.product_name
FROM   products a
JOIN   products b ON a.category_id = b.category_id AND a.product_id < b.product_id
WHERE  a.category_id = 6
ORDER  BY 1, 2;
```
→ 3 pairs.

**4.**
```sql
SELECT count(*)
FROM   customers a
JOIN   customers b ON a.loyalty_tier = b.loyalty_tier AND a.customer_id < b.customer_id;
```
→ 47 = bronze 7·6/2 = 21, silver 15, gold 10, platinum 1. `NULL` tiers don't
match each other in a join.

**5.**
```sql
SELECT e.first_name, e.salary
FROM   employees e
LEFT JOIN employees h ON h.salary > e.salary
GROUP  BY e.employee_id
HAVING count(DISTINCT h.salary) = 3;
```
→ Priya, 71000.00.

**6.** 12 × 10 = 120.

**7.**
```sql
SELECT pa.product_name, pb.product_name, count(*)
FROM   order_items a
JOIN   order_items b  ON b.order_id    = a.order_id AND a.product_id < b.product_id
JOIN   products    pa ON pa.product_id = a.product_id
JOIN   products    pb ON pb.product_id = b.product_id
WHERE  pa.category_id = 9 AND pb.category_id = 9
GROUP  BY 1, 2
ORDER  BY 3 DESC, 1, 2;
```
→ 6 pairs; Clean Code + SQL Performance Explained and The Pragmatic Programmer +
SQL Performance Explained, 3 times each.

**8.**
```sql
SELECT o.order_id, o.order_date, c.signup_date
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
                  AND o.order_date <= c.signup_date + 7
ORDER  BY 1;
```
→ 5 orders. The odd one is order 25, dated 54 days **before** Fatima's signup —
the data anomaly from Days 27 and 33.

**9.** 0 rows: the tables share `order_id` and `status`, and an order's status
never equals a payment's status.

**10.** The tables share only `rating`. Atlas Furniture Co's rating is 4.0; there
are 13 four-star reviews; every one "matches". No other supplier's rating (4.5,
4.2, 4.8, 3.9, 3.5) equals a whole-number review rating.

### A2

**11.**
```sql
SELECT country FROM customers WHERE loyalty_tier = 'gold'
INTERSECT
SELECT country FROM customers WHERE loyalty_tier = 'silver'
ORDER  BY 1;
```
→ Germany.

**12.**
```sql
SELECT product_id FROM order_items
EXCEPT
SELECT oi.product_id FROM order_items oi JOIN orders o ON o.order_id = oi.order_id
WHERE  o.order_date >= '2025-01-01'
ORDER  BY 1;
```
→ 10 products.

**13.**
```sql
SELECT 'supplier' AS kind, supplier_name AS name, country FROM suppliers
UNION ALL
SELECT 'customer', first_name || ' ' || last_name, country
FROM   customers WHERE country IN ('Germany', 'China')
ORDER  BY country, kind, name;
```
→ 11 rows.

**14.**
```sql
SELECT customer_id FROM orders WHERE status = 'delivered'
INTERSECT
SELECT customer_id FROM orders WHERE status IN ('cancelled', 'returned')
ORDER  BY 1;
```
→ 4, 10, 11, 14.

**15.** `UNION` removes duplicate rows (a sort or hash over the whole result);
`UNION ALL` keeps every row and does no extra work. Default to `UNION ALL`.

**16.** Brazil and Czechia — one row each: each has exactly one customer, who is
inactive, so the active side subtracts nothing. Every other country's customers
are all active and cancel out.

**17.** `A UNION (B INTERSECT C)`.

**18.** The self-service orders have `employee_id IS NULL`. Set operations treat
`NULL`s as equal to each other, so `NULL` is a value that nothing on the right
removes. An anti-join compares with `=`, where `NULL` matches nothing — and
typically starts from `employees`, whose ids are never `NULL`.

**19.**
```sql
SELECT … FROM a LEFT JOIN b ON …
UNION ALL
SELECT … FROM a RIGHT JOIN b ON … WHERE a.pk IS NULL;
```
Plain `UNION` without the filter would also collapse **genuine** duplicate rows of
the real result into one.

**20.** After a set operation, `ORDER BY` may only reference output column names
or positions. Fix 1: add `length(name)` as an output column and order by it.
Fix 2: wrap the set operation in a derived table and order the outer query
(Day 39).

### A3

**21.**
```sql
SELECT c.first_name, c.last_name,
       COALESCE(oc.orders, 0) AS orders, COALESCE(rc.reviews, 0) AS reviews
FROM   customers c
LEFT JOIN (SELECT customer_id, count(*) AS orders  FROM orders  GROUP BY customer_id) AS oc
       ON oc.customer_id = c.customer_id
LEFT JOIN (SELECT customer_id, count(*) AS reviews FROM reviews GROUP BY customer_id) AS rc
       ON rc.customer_id = c.customer_id
WHERE  c.country = 'Germany'
ORDER  BY 2;
```
→ Tom `2 | 1`, Lucas `1 | 0`, Anna `6 | 4`, Hannah `0 | 0`.

**22.**
```sql
SELECT o.order_id, g.lines, round(g.goods, 2) AS goods, COALESCE(p.paid, 0) AS paid
FROM   orders o
JOIN   (SELECT order_id, count(*) AS lines,
               sum(quantity * unit_price * (1 - discount_pct)) AS goods
        FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
LEFT JOIN (SELECT order_id, sum(amount) AS paid
           FROM   payments WHERE status = 'captured' GROUP BY order_id) AS p
       ON p.order_id = o.order_id
WHERE  g.lines >= 3
ORDER  BY o.order_id;
```
→ orders 3, 13, 30, 38. Order 38's paid equals goods — free shipping.

**23.**
```sql
SELECT c.country, round(avg(g.goods), 2) AS aov, count(*) AS orders
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id
JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
        FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
GROUP  BY c.country
HAVING count(*) >= 4
ORDER  BY aov DESC;
```
→ Ireland 903.10, USA 803.57, Canada 798.28, UK 749.04, Italy 273.49, Germany
233.81.

**24.**
```sql
SELECT e.department, count(*) AS headcount, round(100.0 * count(*) / t.n, 1) AS pct
FROM   employees e
CROSS JOIN (SELECT count(*) AS n FROM employees) AS t
GROUP  BY e.department, t.n
ORDER  BY headcount DESC, 1;
```
→ Sales 41.7, Support 25.0, Warehouse 25.0, Management 8.3.

**25.**
```sql
SELECT p.product_name, p.stock_quantity, COALESCE(u.units, 0) AS sold
FROM   products p
LEFT JOIN (SELECT product_id, sum(quantity) AS units
           FROM   order_items GROUP BY product_id) AS u ON u.product_id = p.product_id
WHERE  p.category_id = 10
ORDER  BY sold DESC;
```
→ Wireless Mouse 13 sold … Webcam HD 0.

**26.**
```sql
SELECT round(avg(orders), 2)
FROM   (SELECT customer_id, count(*) AS orders FROM orders GROUP BY customer_id) AS t;   -- 3.00

SELECT round(avg(COALESCE(oc.orders, 0)), 2)
FROM   customers c
LEFT JOIN (SELECT customer_id, count(*) AS orders FROM orders GROUP BY customer_id) AS oc
       ON oc.customer_id = c.customer_id;                                              -- 2.50
```
The first averages over the 20 customers who have ordered; the second over all 24,
counting the 4 non-buyers as 0.

**27.**
```sql
SELECT c.loyalty_tier, round(sum(g.goods), 2) AS goods, sum(o.shipping_cost) AS shipping
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id
JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
        FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
GROUP  BY c.loyalty_tier
ORDER  BY goods DESC;
```
→ gold `15221.81 | 131.33` … Shipping sums to 354.36 across the rows.

**28.**
```sql
SELECT s.supplier_name, round(100.0 * sl.revenue / t.total, 1) AS pct
FROM   suppliers s
JOIN   (SELECT p.supplier_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS revenue
        FROM   order_items oi JOIN products p ON p.product_id = oi.product_id
        GROUP  BY p.supplier_id) AS sl ON sl.supplier_id = s.supplier_id
CROSS JOIN (SELECT sum(quantity * unit_price * (1 - discount_pct)) AS total FROM order_items) AS t
ORDER  BY pct DESC;
```
→ TechSource Global 45.5 … Delhi Print House 2.4.

**29.**
```sql
SELECT c.customer_id, c.first_name, count(*) AS orders_over_500
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id
JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
        FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
WHERE  g.goods > 500
GROUP  BY c.customer_id
HAVING count(*) >= 2
ORDER  BY orders_over_500 DESC, 1;
```
→ 7 customers. The "worth more than 500" condition is about an **order**, so it's
a `WHERE` on the order-grain derived table — not a `HAVING`.

**30.**
```sql
SELECT max(n)
FROM   (SELECT order_id, count(*) AS n FROM order_items GROUP BY order_id) AS t;
```
→ 4.

### A4

**31.** (1) An inner join drops unmatched rows — defence: know the optional
relationships, use `LEFT JOIN`. (2) A `WHERE` on the optional table collapses a
left join — defence: put those conditions in `ON`. (3) Fan-out multiplies rows —
defence: state the grain, pre-aggregate children, reconcile totals.

**32.** `ON` is applied **while** matching (it chooses which right rows attach);
`WHERE` is applied **after** the join (it removes rows, including NULL-extended
ones). `LEFT JOIN orders o ON … AND o.status = 'pending'` keeps all 24 customers;
`… WHERE o.status = 'pending'` keeps only the 3 with a pending order.

**33.** A nullable data column is `NULL` both in NULL-extended rows and in real
rows that happen to lack the value, so testing it reports real rows as "missing".
The primary key is `NULL` only in NULL-extended rows.

**34.** One row per payment.

**35.** `payments.amount` (each payment appears once). `orders.shipping_cost`
repeats for orders 8 and 23, which have two payments each.

**36.**
```sql
SELECT p.product_name, cat.category_name, COALESCE(s.supplier_name, '(none)') AS supplier
FROM   products p
JOIN   categories cat ON cat.category_id = p.category_id
LEFT JOIN suppliers s ON s.supplier_id = p.supplier_id
WHERE  p.stock_quantity = 0
ORDER  BY 1;
```
→ 4 rows; Webcam HD `(none)`.

**37.**
```sql
SELECT c.first_name, count(o.order_id)
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id AND o.shipping_cost = 0
WHERE  c.loyalty_tier = 'gold'
GROUP  BY c.customer_id
ORDER  BY 2 DESC, 1;
```
→ James 1, Olivia 1, Anna 0, Fatima 0, Laura 0.

**38.**
```sql
SELECT p.product_name
FROM   products p
LEFT JOIN reviews r ON r.product_id = p.product_id AND r.rating < 4
WHERE  r.review_id IS NULL AND p.category_id IN (3, 4)
ORDER  BY 1;
```
→ Laptop Air 13, Old Phone 2020, Smartphone X. (The old phone has never been
reviewed at all — "never rated below 4" includes "never rated".)

**39.**
```sql
SELECT DISTINCT c.first_name, c.last_name
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
JOIN   products p     ON p.product_id  = oi.product_id
WHERE  p.supplier_id = 4 AND c.country <> 'India'
ORDER  BY 2;
```
→ 5 customers.

**40.**
```sql
SELECT o.order_id, e.first_name AS seller, c.first_name AS customer
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
LEFT JOIN employees e ON e.employee_id = o.employee_id
WHERE  o.status = 'cancelled'
ORDER  BY 1;
```
→ 4 (Omar/Olivia), 14 (`␀`/Ahmed), 35 (`␀`/Liu).

**41.**
```sql
SELECT cat.category_name, count(DISTINCT o.customer_id)
FROM   categories cat
LEFT JOIN products p     ON p.category_id = cat.category_id
LEFT JOIN order_items oi ON oi.product_id = p.product_id
LEFT JOIN orders o       ON o.order_id    = oi.order_id
GROUP  BY cat.category_id
ORDER  BY 2 DESC, 1;
```
→ 10 rows, Accessories 11 first; the three parent categories 0. The chain stays
outer all the way down.

**42.**
```sql
SELECT COALESCE(c.city, o.shipping_city) AS city,
       count(DISTINCT c.customer_id) AS residents,
       count(DISTINCT o.order_id)    AS orders_shipped
FROM   customers c
FULL JOIN orders o ON o.shipping_city = c.city
WHERE  COALESCE(c.city, o.shipping_city) IN ('Berlin', 'Lyon', 'Mumbai')
GROUP  BY 1
ORDER  BY 1;
```
→ Berlin `2 | 6`, Lyon `0 | 1`, Mumbai `1 | 0`. `DISTINCT` is needed because the
two Berlin residents each match all six Berlin orders (12 joined rows).

**43.** 56 — one per payment.

**44.**
```sql
SELECT c.customer_id
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id AND o.status = 'delivered'
WHERE  c.loyalty_tier = 'bronze'
GROUP  BY c.customer_id
HAVING count(o.order_id) = 0
ORDER  BY 1;
```
→ 13, 23.

**45.** No. The left join attaches **all** of an employee's orders; the `WHERE`
then keeps only delivered ones or the NULL-extended row. An employee who has
orders but **none** delivered has no NULL-extended row (they matched something)
and no delivered row — so they vanish instead of showing 0. Today every
order-taking employee has a delivered order, so it happens to work. Put the
status condition in `ON`.

**46.**
```sql
SELECT r.review_id, p.product_name, c.first_name
FROM   reviews r
JOIN   products  p ON p.product_id  = r.product_id
JOIN   customers c ON c.customer_id = r.customer_id
WHERE  r.helpful_votes > 50
ORDER  BY r.helpful_votes DESC;
```
→ 5 reviews.

**47.**
```sql
SELECT s.country, count(DISTINCT p.product_id) AS products, count(oi.order_item_id) AS lines
FROM   suppliers s
JOIN   products p ON p.supplier_id = s.supplier_id
LEFT JOIN order_items oi ON oi.product_id = p.product_id
GROUP  BY s.country
ORDER  BY lines DESC;
```
→ China `5 | 30` first. `count(DISTINCT p.product_id)` because each product
repeats once per line.

**48.**
```sql
SELECT DISTINCT o.shipping_country
FROM   orders o
JOIN   order_items oi ON oi.order_id    = o.order_id
JOIN   products p     ON p.product_id   = oi.product_id
JOIN   suppliers s    ON s.supplier_id  = p.supplier_id
WHERE  s.country = o.shipping_country;
```
→ China, India, Sweden. (Germany has a supplier but no German order contained a
TechSource product.)

**49.**
```sql
SELECT c.first_name, o.order_id, o.order_date - c.signup_date AS days
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id
LEFT JOIN orders earlier ON earlier.customer_id = c.customer_id
                        AND earlier.order_date  < o.order_date
WHERE  earlier.order_id IS NULL
  AND  c.country IN ('Germany', 'India')
ORDER  BY 1;
```
→ Anna (order 3, 282 days), Lucas (53, 2), Rajesh (5, 246), Tom (30, 284). A
self anti-join: "an order for which no **earlier** order by the same customer
exists" is the first order. It's how "first per group" was written before
window functions (Day 47).

**50.**
```sql
SELECT p.product_name, count(r.review_id)
FROM   products p
JOIN   categories cat ON cat.category_id = p.category_id
LEFT JOIN reviews r ON r.product_id = p.product_id
WHERE  cat.parent_category_id = 5
GROUP  BY p.product_id
ORDER  BY 2 DESC, 1;
```
→ 6 products; Bookshelf 0.

### A5

**51.** Superkey: any column set unique for every row. Candidate key: a minimal
superkey. Primary key: the candidate key chosen as the identifier (unique, not
null, one per table). Alternate key: any other candidate key.

**52.** Bag semantics (duplicate rows allowed unless `DISTINCT`) and `NULL` with
three-valued logic. (Also: ordered results via `ORDER BY`.)

**53.** PostgreSQL: no — only the referenced primary/unique key is indexed.
MySQL (InnoDB): yes, it creates an index on the referencing columns if one doesn't
exist.

**54.** Rows — including the NULL-extended row of a parent with no children, which
counts as 1. Count the right table's primary key.

**55.** It removes duplicate *values*, not duplicate *rows of the same parent*;
different orders with equal amounts collapse together, so the total comes out too
low.

**56.** When counting distinct **keys** at a finer grain (e.g. orders at line
grain) — it's correct. The cost: the full fanned-out join is still built and
then de-duplicated per group (sort or hash), and it can't fix sums.

**57.** It errors: `FULL JOIN is only supported with merge-joinable or
hash-joinable join conditions`.

**58.** It joins on every column name the tables share, so a coincidental shared
name changes its meaning silently. `orders NATURAL JOIN payments` joins on
`order_id` **and** `status` and returns 0 rows; `suppliers NATURAL JOIN reviews`
joins unrelated tables on `rating` and returns 13 nonsense rows.

**59.** (1) Decide the report's grain. (2) Reduce each finer-grained table to that
grain in its own derived table. (3) Join the reduced tables one-to-one. (4) `LEFT
JOIN` + `COALESCE` for parents with no children.

**60.** `LEFT JOIN … WHERE b.pk IS NULL` (Day 29); `NOT EXISTS` (Day 38);
`NOT IN` — beware `NULL`s (Day 37); `EXCEPT` (Day 33).

---

## Solutions — Part B

**Report 1 — Executive summary.** Grain: one row for the whole business, built
from four one-row derived tables cross-joined together.

```sql
SELECT cu.customers, cu.ordering_customers, oc.orders, oc.delivered,
       round(g.goods, 2)          AS goods_booked,
       p.captured, p.refunded,
       p.captured - p.refunded    AS net_cash,
       round(g.goods / oc.orders, 2) AS avg_order_value
FROM   (SELECT count(DISTINCT c.customer_id) AS customers,
               count(DISTINCT o.customer_id) AS ordering_customers
        FROM   customers c LEFT JOIN orders o ON o.customer_id = c.customer_id) AS cu
CROSS JOIN (SELECT count(*) AS orders,
                   count(*) FILTER (WHERE status = 'delivered') AS delivered
            FROM   orders) AS oc
CROSS JOIN (SELECT sum(quantity * unit_price * (1 - discount_pct)) AS goods
            FROM   order_items) AS g
CROSS JOIN (SELECT sum(amount) FILTER (WHERE status = 'captured') AS captured,
                   sum(amount) FILTER (WHERE status = 'refunded') AS refunded
            FROM   payments) AS p;
```
```
 customers | ordering_customers | orders | delivered | goods_booked | captured | refunded | net_cash | avg_order_value
-----------+--------------------+--------+-----------+--------------+----------+----------+----------+-----------------
        24 |                 20 |     60 |        47 |     36485.95 | 34326.38 |   710.74 | 33615.64 |          608.10
(1 row)
```

⚠️ The tempting first version says **64** customers: it uses `count(*)` over
`customers LEFT JOIN orders` — one row per order, plus one per never-ordering
customer. A fan-out, in the very first number of the pack (and it was genuinely
caught while this solution was being tested). `count(DISTINCT c.customer_id)` fixes it; so would counting from
`customers` alone. Check every headline number against its source table.

**Report 2 — Monthly trend.** Grain: one row per month. Orders and signups come
from different tables and different months, so aggregate each to month and
**full join** on the month:

```sql
SELECT COALESCE(om.month, cm.month)     AS month,
       COALESCE(om.orders, 0)           AS orders,
       COALESCE(round(om.goods, 2), 0)  AS goods,
       COALESCE(cm.new_customers, 0)    AS new_customers
FROM   (SELECT date_trunc('month', o.order_date)::date AS month,
               count(*) AS orders, sum(g.goods) AS goods
        FROM   orders o
        JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
                FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
        GROUP  BY 1) AS om
FULL JOIN (SELECT date_trunc('month', signup_date)::date AS month, count(*) AS new_customers
           FROM   customers
           WHERE  signup_date >= '2024-01-01'
           GROUP  BY 1) AS cm ON cm.month = om.month
ORDER  BY 1;
```
→ 19 rows. **March 2025 has no orders** but one signup (Arjun) — it appears only
because of the full join. A month with neither orders nor signups would still be
missing; producing every calendar month needs `generate_series` in `FROM` (Day 42).

**Report 3 — Category performance.** Grain: one row per category; sales and
reviews are two children, each pre-aggregated to category; the total is a one-row
derived table.

```sql
SELECT cat.category_name,
       s.units,
       round(s.revenue, 2)                            AS revenue,
       round(100.0 * s.revenue / t.total, 1)          AS pct_revenue,
       round(100.0 * s.profit / NULLIF(s.revenue, 0), 1) AS margin_pct,
       r.reviews, r.avg_rating
FROM   categories cat
JOIN   (SELECT p.category_id,
               sum(oi.quantity) AS units,
               sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS revenue,
               sum(oi.quantity * (oi.unit_price * (1 - oi.discount_pct) - p.cost)) AS profit
        FROM   order_items oi
        JOIN   orders o   ON o.order_id   = oi.order_id
        JOIN   products p ON p.product_id = oi.product_id
        WHERE  o.status NOT IN ('cancelled', 'returned')
        GROUP  BY p.category_id) AS s ON s.category_id = cat.category_id
LEFT JOIN (SELECT p.category_id, count(*) AS reviews, round(avg(rv.rating), 2) AS avg_rating
           FROM   reviews rv JOIN products p ON p.product_id = rv.product_id
           GROUP  BY p.category_id) AS r ON r.category_id = cat.category_id
CROSS JOIN (SELECT sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS total
            FROM   order_items oi JOIN orders o ON o.order_id = oi.order_id
            WHERE  o.status NOT IN ('cancelled', 'returned')) AS t
ORDER  BY revenue DESC;
```
```
 category_name | units | revenue  | pct_revenue | margin_pct | reviews | avg_rating
---------------+-------+----------+-------------+------------+---------+------------
 Laptops       |    13 | 16547.20 |        49.0 |       24.6 |       9 |       3.89
 Phones        |     7 |  5923.20 |        17.6 |       27.4 |       5 |       4.20
 Electronics   |    21 |  4859.20 |        14.4 |       35.3 |       1 |       4.00
 Furniture     |     7 |  2468.10 |         7.3 |       36.8 |       3 |       3.67
 Accessories   |    34 |  1649.66 |         4.9 |       56.6 |       7 |       4.14
 Kitchen       |    16 |  1416.84 |         4.2 |       49.5 |       5 |       4.20
 Programming   |    20 |   876.75 |         2.6 |       47.8 |       6 |       4.50
(7 rows)
```
The total must exclude the same statuses as the parts, or the percentages won't
add to 100.

**Report 4 — Customer leaderboard.**

```sql
SELECT c.first_name || ' ' || c.last_name AS customer, c.loyalty_tier,
       co.orders, round(co.revenue, 2) AS revenue,
       round(co.revenue / co.orders, 2) AS avg_order,
       co.last_order, COALESCE(rc.reviews, 0) AS reviews
FROM   customers c
JOIN   (SELECT o.customer_id, count(*) AS orders, sum(g.goods) AS revenue,
               max(o.order_date) AS last_order
        FROM   orders o
        JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
                FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
        WHERE  o.status NOT IN ('cancelled', 'returned')
        GROUP  BY o.customer_id) AS co ON co.customer_id = c.customer_id
LEFT JOIN (SELECT customer_id, count(*) AS reviews
           FROM   reviews GROUP BY customer_id) AS rc ON rc.customer_id = c.customer_id
ORDER  BY revenue DESC
LIMIT  10;
```
→ Emily Carter 5624.98 first, Fatima Al-Sayed second (the highest average order,
1618.03).

**Report 5 — Sales team scorecard.**

```sql
SELECT e.first_name || ' ' || e.last_name AS salesperson,
       m.first_name                        AS manager,
       COALESCE(so.orders, 0)              AS orders,
       COALESCE(round(100.0 * so.delivered / NULLIF(so.orders, 0), 1), 0) AS delivered_pct,
       COALESCE(round(so.delivered_revenue, 2), 0)                  AS delivered_revenue,
       COALESCE(round(so.delivered_revenue * e.commission_pct, 2), 0) AS commission,
       COALESCE(so.customers, 0)           AS customers
FROM   employees e
LEFT JOIN employees m ON m.employee_id = e.manager_id
LEFT JOIN (SELECT o.employee_id,
                  count(*) AS orders,
                  count(*) FILTER (WHERE o.status = 'delivered') AS delivered,
                  sum(g.goods) FILTER (WHERE o.status = 'delivered') AS delivered_revenue,
                  count(DISTINCT o.customer_id) AS customers
           FROM   orders o
           JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
                   FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
           GROUP  BY o.employee_id) AS so ON so.employee_id = e.employee_id
WHERE  e.department = 'Sales'
ORDER  BY delivered_revenue DESC;
```
```
  salesperson  | manager | orders | delivered_pct | delivered_revenue | commission | customers
---------------+---------+--------+---------------+-------------------+------------+-----------
 Lucia Moretti | Marcus  |     17 |          88.2 |           9569.93 |     382.80 |         7
 Liam O'Brien  | Marcus  |     10 |          80.0 |           7411.53 |     222.35 |         6
 Omar Haddad   | Marcus  |     11 |          72.7 |           6697.07 |     267.88 |         5
 Tom Becker    | Marcus  |     16 |          75.0 |           4310.54 |     193.97 |         5
 Marcus Webb   | Sofia   |      0 |             0 |                 0 |          0 |         0
(5 rows)
```
A self join (manager), a pre-aggregated child (orders with their goods), `FILTER`,
`NULLIF` and `COALESCE` — five days of material in one report.

**Report 6 — Supplier review.**

```sql
SELECT s.supplier_name, s.country, pc.products, pc.out_of_stock,
       COALESCE(sl.units, 0) AS units_sold,
       COALESCE(round(sl.revenue, 2), 0) AS revenue,
       rv.avg_rating
FROM   suppliers s
JOIN   (SELECT supplier_id, count(*) AS products,
               count(*) FILTER (WHERE stock_quantity = 0) AS out_of_stock
        FROM   products GROUP BY supplier_id) AS pc ON pc.supplier_id = s.supplier_id
LEFT JOIN (SELECT p.supplier_id, sum(oi.quantity) AS units,
                  sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS revenue
           FROM   order_items oi JOIN products p ON p.product_id = oi.product_id
           GROUP  BY p.supplier_id) AS sl ON sl.supplier_id = s.supplier_id
LEFT JOIN (SELECT p.supplier_id, round(avg(r.rating), 2) AS avg_rating
           FROM   reviews r JOIN products p ON p.product_id = r.product_id
           GROUP  BY p.supplier_id) AS rv ON rv.supplier_id = s.supplier_id
ORDER  BY revenue DESC;
```
→ 6 rows; TechSource Global 16604.40 with the best-reviewed products after Delhi
Print House (4.50) and Nordic Home Goods (4.20).

**Report 7 — Data-quality check.** One `UNION ALL` branch per check:

```sql
SELECT 'customers who never ordered' AS check_name, count(*) AS rows_found
FROM   customers c LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE  o.order_id IS NULL
UNION ALL
SELECT 'products never ordered', count(*)
FROM   products p LEFT JOIN order_items oi ON oi.product_id = p.product_id
WHERE  oi.order_item_id IS NULL
UNION ALL
SELECT 'orders not cancelled/pending with no captured payment', count(*)
FROM   orders o LEFT JOIN payments pay ON pay.order_id = o.order_id AND pay.status = 'captured'
WHERE  pay.payment_id IS NULL AND o.status NOT IN ('cancelled', 'pending')
UNION ALL
SELECT 'orders placed before customer signup', count(*)
FROM   orders o JOIN customers c ON c.customer_id = o.customer_id
WHERE  o.order_date < c.signup_date
UNION ALL
SELECT 'reviews written before customer signup', count(*)
FROM   reviews r JOIN customers c ON c.customer_id = r.customer_id
WHERE  r.created_at::date < c.signup_date
UNION ALL
SELECT 'reviews by customers who never bought the product', count(*)
FROM   reviews r
LEFT JOIN (orders o JOIN order_items oi ON oi.order_id = o.order_id)
       ON o.customer_id = r.customer_id AND oi.product_id = r.product_id
WHERE  oi.order_item_id IS NULL
UNION ALL
SELECT 'products with no supplier', count(*)
FROM   products WHERE supplier_id IS NULL;
```
```
                      check_name                       | rows_found
-------------------------------------------------------+------------
 customers who never ordered                           |          4
 products never ordered                                |          3
 orders not cancelled/pending with no captured payment |          0
 orders placed before customer signup                  |          1
 reviews written before customer signup                |          1
 reviews by customers who never bought the product     |          1
 products with no supplier                             |          1
(7 rows)
```
The first two are business facts, not errors. The third is the one that matters
most — and it's 0. The next two point at the same customer (Fatima's signup date
is wrong). The review without a purchase (review 21) needs a moderator.

**Report 8 — Win-back list.**

```sql
SELECT c.first_name || ' ' || c.last_name AS customer, c.email, c.loyalty_tier,
       lo.last_order,
       DATE '2025-07-07' - lo.last_order AS days_since,
       round(lo.lifetime, 2)             AS lifetime_goods
FROM   customers c
JOIN   (SELECT o.customer_id, max(o.order_date) AS last_order, sum(g.goods) AS lifetime
        FROM   orders o
        JOIN   (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
                FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
        WHERE  o.status NOT IN ('cancelled', 'returned')
        GROUP  BY o.customer_id) AS lo ON lo.customer_id = c.customer_id
WHERE  c.is_active
  AND  lo.last_order < DATE '2025-07-07' - 180
ORDER  BY lifetime_goods DESC;
```
→ 10 customers, led by Michael O'Connor (platinum, 3612.39, silent for 220
days) and Olivia Brown (gold, 2944.10). Without the status filter, Liu Yang's
**cancelled** 1099 laptop would have inflated her lifetime value and hidden how
long ago her last *real* order was (509 days, not 314).

---

## Scoring

**Part A** — 1 point per problem: **_____ / 60**

**Part B** — each report out of 5:

| Points | Criterion |
|---|---|
| 2 | Correct numbers (checked against the solution, and against source-table totals) |
| 1 | Correct grain and no fan-out, including for rows with no children |
| 1 | Correct handling of missing data (`LEFT JOIN`, `COALESCE` where right, not where wrong) |
| 1 | Readable: named columns, one clause per line, sensible order |

Report scores: 1 ___ 2 ___ 3 ___ 4 ___ 5 ___ 6 ___ 7 ___ 8 ___ → **_____ / 40**

**Total: _____ / 100** (pass: 75)

| Score | Verdict |
|---|---|
| 90–100 | Excellent. You can do real reporting work now. |
| 75–89 | Pass. Fix what you missed, then start Phase 5. |
| 60–74 | Redo Days 30 and 34, then Part B. |
| < 60 | Repeat Phase 4 from Day 27. |

**Special rule:** if any Part B report of yours double-counted — a total that
doesn't match its source table — score that report 0 regardless of the other
criteria. In a real job that report would have gone to the director.

---

## Phase 4 retrospective

### The rules you should now hold without thinking

1. Say the **grain** of every query before you write it.
2. Inner joins drop unmatched rows; know which relationships are optional.
3. Count the right table's key after a left join, never `count(*)`.
4. Conditions on the optional side go in `ON`; on the preserved side, in `WHERE`.
5. Once a chain goes outer, keep it outer.
6. Anti-join = `LEFT JOIN … WHERE right.pk IS NULL`.
7. Joining two independent children multiplies them — pre-aggregate each.
8. `sum(DISTINCT money)` is never the fix.
9. Default to `UNION ALL`; set operations treat `NULL`s as equal, joins don't.
10. Never write `NATURAL JOIN`.

---

## Where you are

You can now answer almost any question that spans the schema and produce a
correct management report from five tables. You've also started running into the
edges: "top two per category", "first order per customer", "running total by
month", "every calendar month even with no data" — each needed a workaround or a
promise of a later day.

Phase 5 removes most of those workarounds: subqueries that answer a question in
the middle of another query, `EXISTS`, common table expressions that name each
step of a long query, and recursive queries that walk hierarchies of any depth.

---

## What's next

**Phase 5 — Subqueries & CTEs (Days 36–45).**

**Day 36 — Scalar subqueries.** A query inside a query that returns exactly one
value — "products priced above the average", in one statement, with no derived
table and no cross join. You'll also meet the error PostgreSQL raises when your
"one value" turns out to be several.
