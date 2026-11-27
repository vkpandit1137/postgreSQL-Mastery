# Day 31 — ✅ Checkpoint 5 (Joins)

> **Phase** 4 · Joins & Set Operations
> **Level** Confident Beginner
> **Time** 150–180 minutes
> **Prerequisites** Days 01–30
> **New concepts** None. This is the joins exam.
> **Pass mark** 49 / 70 (70%)

---

## How to take this checkpoint

Close everything except `psql` and `datasets/DATA_DICTIONARY.md` (the schema
map is allowed — reading it is part of the skill). Solutions are not allowed.
Work in order, mark honestly, record your score in `PROGRESS.md`.

**Before every join, write down two things:** the expected row count, and the
grain ("one row per …"). More than half of the mistakes this checkpoint is
designed to catch are visible in those two numbers before you run anything.

**What counts as right:** the query returns the correct rows, keeps or drops
unmatched rows as the question asks, and doesn't double-count. A query that gets
the right total on the example rows but would fan out on others is wrong.

> **Available:** everything from Days 1–30 — keys, `INNER`/`LEFT`/`RIGHT`/`FULL`
> joins, anti-joins, multi-table chains, parenthesised joins, plus all of
> Phases 1–3.
>
> **Not available:** self-joins, `CROSS JOIN`, `USING`, set operations,
> subqueries, CTEs, window functions.

---

## Part 1 — Keys and relationships (Day 26) · 10 problems

1. What is the primary key of `order_items`, and what is its alternate
   (candidate) key? How do you know?
2. Which tables reference `orders`? What happens to their rows when an order is
   deleted? (Read `\d`.)
3. Classify each relationship (1:1, 1:N or M:N; optional or mandatory on each
   side): customer–review; order–product; manager–employee.
4. Explain why the duplicate-finder query can prove that a column is **not** a
   key but can never prove that it **is** one.
5. How many distinct customers have written a review?
6. Which orders have more than one payment row?
7. Which manager has the most direct reports, and how many?
8. Show with a query that no customer has reviewed the same product twice. Which
   constraint guarantees it?
9. Does PostgreSQL create an index on `orders.customer_id`? Show how you checked,
   and say why it matters at scale.
10. Write the relational-algebra expression for "the distinct departments of
    employees earning over 60000", then the SQL. Which keyword does the SQL need
    that the algebra doesn't, and why?

## Part 2 — `INNER JOIN` (Day 27) · 12 problems

11. Shipped orders with the customer's full name and country.
12. Kitchen and Furniture products (by category **name**) with category and
    price, dearest first.
13. Orders per salesperson (full name) in the second half of 2024.
14. The three customer countries with the most **captured** payment money.
15. Products with at least one review that got 20 or more helpful votes, with how
    many such reviews each has.
16. Row count of `products JOIN suppliers`, and why it isn't 25.
17. Suppliers (by name) whose products average more than 100 in price.
18. Orders shipped free to customers who are **not** platinum. What would happen
    to a customer with no tier?
19. Gold-tier customers who have written a five-star review (names, once each).
20. Delivered orders per salesperson department.
21. Orders shipped to a city other than the customer's home city, counting an
    unknown home city as "other".
22. `SELECT count(*) FROM orders o JOIN employees e ON o.order_id =
    e.employee_id;` returns a number. What is it, and what's wrong with the
    query?

## Part 3 — `LEFT` and `RIGHT JOIN` (Day 28) · 12 problems

23. Predict the row count of `customers LEFT JOIN orders` and explain it as
    "inner rows + unmatched left rows".
24. A colleague writes `count(*)` for "orders per customer including zero".
    Show on customers 7 and 13 why it's wrong, and fix it.
25. Customers in Germany, India or France with their order counts, including
    zero.
26. Per category (all ten): products in stock and total products.
27. Every employee with their number of 2025 orders, including zero.
28. Phones (category 4) with review count and mean rating (1 dp), showing `—`
    for no reviews.
29. Every supplier with total units sold, `0` if none.
30. Active customers who have **never** had an order returned or cancelled — using
    a left join and `HAVING`.
31. `customers LEFT JOIN orders … WHERE o.status = 'pending'` counts 3
    customers. Rewrite it so that every customer appears with their pending-order
    count. Explain the difference using the order of processing.
32. For customers 3 and 13: `sum(o.shipping_cost)` after a left join returns
    `0.00` for one and `␀` for the other. Explain what each means.
33. Every October 2024 order with its salesperson's full name or
    `self-service`.
34. Rewrite `SELECT … FROM orders o RIGHT JOIN customers c ON …` as a
    `LEFT JOIN`, and say why teams prefer that form.

## Part 4 — Anti-joins and `FULL JOIN` (Day 29) · 11 problems

35. Customers who have never placed an order.
36. Explain what goes wrong if the anti-join in 35 tests `c.phone IS NULL`
    (after joining orders to customers) instead of the primary key.
37. Current (not discontinued) products that have never been ordered.
38. Customers **with** a loyalty tier who have never written a review.
39. Sales employees who have never taken a **shipped** order.
40. Products priced over 400 that have never received a five-star review.
41. Customers with no order on or after 2024-10-01.
42. `SELECT count(*) FROM orders o LEFT JOIN employees e ON e.employee_id =
    o.employee_id WHERE e.commission_pct IS NULL;` returns 6 — the right number
    of self-service orders. Is it a correct anti-join? Explain.
43. Supplier countries with no customers, using a `FULL JOIN`.
44. Row count of `categories FULL JOIN products`. Why is it the same as a
    left join here?
45. Employees and customers who share a surname, with both full names.

## Part 5 — Multi-table joins and fan-out (Day 30) · 13 problems

46. The five customer countries with the most **delivered** revenue.
47. Product counts by supplier name and category name.
48. Salespeople (names, once each) who have sold at least one laptop.
49. Per category: the number of distinct customer countries it has sold to.
50. Revenue per loyalty tier, where customers who never ordered still count.
51. Total shipping per salesperson — once joining through `order_items`, once
    without. Which is right, and why?
52. Predict, then verify, the row count of `products LEFT JOIN order_items LEFT
    JOIN reviews` for product 1. Explain the number.
53. For each laptop (category 3): the number of order lines and the number of
    reviews, correct, in one query.
54. Customers who have bought from four or more distinct suppliers.
55. Every pending order with the customer's first name and its basket as one
    string: `Blender 500W + Wireless Mouse`.
56. The five **active** customers with the most 2025 revenue, including customers
    with none (use a parenthesised join).
57. Units sold per category, including categories with none, fewest first.
58. Products (once each) that appear in returned orders.

## Part 6 — Synthesis · 12 problems

59. For Germany, India and France: customers and orders per country, including
    customers with no orders, with an `ALL` row.
60. Segment every customer: `prospect` (no orders), `silent buyer` (orders, no
    reviews) or `engaged` (both).
61. Commission earned per salesperson on **delivered** revenue (revenue ×
    `commission_pct`, 2 dp).
62. Products with at least four distinct buyers: stock, buyers and reviews.
63. Unpaid orders with the amount due (goods + shipping).
64. Products Michael O'Connor received on delivered orders but never reviewed.
65. Reviews written by customers who never bought the product.
66. Name four ways to write an anti-join and the day each is taught.
67. State the grain of `customers JOIN orders JOIN payments`. Which of these
    would be safe to `sum` there: `payments.amount`, `orders.shipping_cost`?
68. Explain why `sum(DISTINCT o.shipping_cost)` is not a fix for fan-out.
69. Predict and explain the row count of `orders JOIN order_items JOIN payments`.
70. Total shipping per customer country for Germany, UK and USA — the right way
    and the fanned-out way. Show both results.

---

## Solutions

### Part 1

**1.** Primary key `order_item_id`; alternate key `(order_id, product_id)`. `\d
order_items` shows `order_items_pkey` and the `UNIQUE CONSTRAINT` on the pair;
both columns are `NOT NULL`.

**2.** `order_items` and `payments`, both `ON DELETE CASCADE` — deleting an order
deletes its lines and payments with it.

**3.** customer–review: 1:N (a review has exactly one customer; a customer has
zero or many). order–product: M:N via `order_items`. manager–employee: 1:N
self-referencing (an employee has zero or one manager; a manager has one or
many reports).

**4.** A duplicate found proves the rule is broken. Finding none only describes
today's data; a key is a rule about every future state, which only a constraint
enforces.

**5.** `SELECT count(DISTINCT customer_id) FROM reviews;` → 16.

**6.**
```sql
SELECT order_id, count(*) FROM payments GROUP BY order_id HAVING count(*) > 1;
```
→ 8 and 23.

**7.**
```sql
SELECT manager_id, count(*)
FROM   employees
WHERE  manager_id IS NOT NULL
GROUP  BY manager_id
ORDER  BY 2 DESC, 1
LIMIT  1;
```
→ employee 2 (Marcus Webb), 4 reports.

**8.**
```sql
SELECT product_id, customer_id, count(*)
FROM   reviews
GROUP  BY 1, 2
HAVING count(*) > 1;
```
→ 0 rows; guaranteed by `UNIQUE (product_id, customer_id)`.

**9.** No.
```sql
SELECT tablename, indexname FROM pg_indexes
WHERE  schemaname = 'public' AND tablename = 'orders';
```
→ only `orders_pkey`. Without an index, every join from `customers` to `orders`
and every delete of a customer must scan `orders` — fine at 60 rows, a
production incident at 60 million.

**10.** π department ( σ salary > 60000 ( employees ) ).
```sql
SELECT DISTINCT department
FROM   employees
WHERE  salary > 60000;
```
SQL needs `DISTINCT` because SQL results are bags; relational algebra works on
sets and removes duplicates automatically.

### Part 2

**11.**
```sql
SELECT o.order_id, o.order_date, c.first_name, c.last_name, c.country
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
WHERE  o.status = 'shipped'
ORDER  BY o.order_id;
```
→ orders 20, 51, 56.

**12.**
```sql
SELECT p.product_name, cat.category_name, p.price
FROM   products p
JOIN   categories cat ON cat.category_id = p.category_id
WHERE  cat.category_name IN ('Kitchen', 'Furniture')
ORDER  BY p.price DESC;
```
→ 6 rows, Standing Desk first.

**13.**
```sql
SELECT e.first_name, e.last_name, count(*) AS orders
FROM   orders o
JOIN   employees e ON e.employee_id = o.employee_id
WHERE  o.order_date >= '2024-07-01' AND o.order_date < '2025-01-01'
GROUP  BY e.employee_id
ORDER  BY orders DESC;
```
→ Tom 7, Lucia 7, Omar 5, Liam 5.

**14.**
```sql
SELECT c.country, round(sum(pay.amount), 2) AS captured
FROM   payments pay
JOIN   orders o    ON o.order_id    = pay.order_id
JOIN   customers c ON c.customer_id = o.customer_id
WHERE  pay.status = 'captured'
GROUP  BY c.country
ORDER  BY captured DESC
LIMIT  3;
```
→ USA 5564.99, UAE 4884.10, UK 4519.16. (A three-table chain; using
`o.shipping_country` and two tables gives the same top three here.)

**15.**
```sql
SELECT p.product_name, count(*) AS reviews
FROM   reviews r
JOIN   products p ON p.product_id = r.product_id
WHERE  r.helpful_votes >= 20
GROUP  BY p.product_id
ORDER  BY reviews DESC, p.product_name;
```
→ 13 products.

**16.** 24 — product 25 has `supplier_id IS NULL` and matches nothing.

**17.**
```sql
SELECT s.supplier_name, round(avg(p.price), 2) AS avg_price
FROM   products p
JOIN   suppliers s ON s.supplier_id = p.supplier_id
GROUP  BY s.supplier_id
HAVING avg(p.price) > 100
ORDER  BY avg_price DESC;
```
→ TechSource Global, Pacific Components, Atlas Furniture Co.

**18.**
```sql
SELECT c.first_name, c.last_name, o.order_id, o.order_date
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
WHERE  o.shipping_cost = 0
  AND  c.loyalty_tier IS DISTINCT FROM 'platinum'
ORDER  BY o.order_id;
```
→ orders 19 (James) and 47 (Olivia). With `c.loyalty_tier <> 'platinum'`, a
customer with **no** tier would be silently excluded (`NULL <> 'platinum'` is
`UNKNOWN`). No tier-less customer has a free-shipped order today, so both give 2
rows — but only `IS DISTINCT FROM` is right in general.

**19.**
```sql
SELECT DISTINCT c.first_name, c.last_name
FROM   customers c
JOIN   reviews r ON r.customer_id = c.customer_id
WHERE  r.rating = 5 AND c.loyalty_tier = 'gold'
ORDER  BY 2;
```
→ Fatima Al-Sayed, Anna Muller, James Wilson.

**20.**
```sql
SELECT e.department, count(*)
FROM   orders o
JOIN   employees e ON e.employee_id = o.employee_id
WHERE  o.status = 'delivered'
GROUP  BY e.department;
```
→ `Sales | 43` (the other 4 delivered orders were self-service).

**21.**
```sql
SELECT o.order_id, c.city, o.shipping_city
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
WHERE  o.shipping_city IS DISTINCT FROM c.city;
```
→ order 22.

**22.** 12. It joins order *n* to employee *n* — two unrelated id columns that
happen to overlap, pairing orders 1–12 with the wrong people. No error, because
the query is valid SQL; only knowledge of the schema catches it.

### Part 3

**23.** 64 = 60 inner rows (one per order) + 4 customers with no orders.

**24.**
```sql
SELECT c.customer_id, c.first_name, count(*) AS wrong, count(o.order_id) AS right_
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE  c.customer_id IN (7, 13)
GROUP  BY c.customer_id
ORDER  BY 1;
```
→ Marie `1 | 1`, Daniel `1 | 0`. Daniel's NULL-extended row counts as a row.

**25.**
```sql
SELECT c.first_name, c.last_name, count(o.order_id) AS orders
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE  c.country IN ('Germany', 'India', 'France')
GROUP  BY c.customer_id
ORDER  BY orders DESC, c.last_name;
```
→ 8 rows; Arjun and Hannah with 0.

**26.**
```sql
SELECT cat.category_name,
       count(p.product_id) FILTER (WHERE p.stock_quantity > 0) AS in_stock,
       count(p.product_id)                                     AS products
FROM   categories cat
LEFT JOIN products p ON p.category_id = cat.category_id
GROUP  BY cat.category_id
ORDER  BY cat.category_id;
```
→ 10 rows.

**27.**
```sql
SELECT e.first_name, e.last_name, e.job_title, count(o.order_id) AS orders
FROM   employees e
LEFT JOIN orders o ON o.employee_id = e.employee_id
                  AND o.order_date >= '2025-01-01'
GROUP  BY e.employee_id
ORDER  BY orders DESC, e.employee_id;
```
→ 12 rows: Lucia 3, Tom 2, Omar 2, Liam 1, eight zeros.

**28.**
```sql
SELECT p.product_name, count(r.review_id) AS reviews,
       COALESCE(round(avg(r.rating), 1)::text, '—') AS avg_rating
FROM   products p
LEFT JOIN reviews r ON r.product_id = p.product_id
WHERE  p.category_id = 4
GROUP  BY p.product_id
ORDER  BY p.product_name;
```
→ Old Phone 2020 `0 | —`, Smartphone Mini `2 | 3.5`, Smartphone X `3 | 4.7`.

**29.**
```sql
SELECT s.supplier_name, COALESCE(sum(oi.quantity), 0) AS units_sold
FROM   suppliers s
LEFT JOIN products p     ON p.supplier_id = s.supplier_id
LEFT JOIN order_items oi ON oi.product_id = p.product_id
GROUP  BY s.supplier_id
ORDER  BY units_sold DESC;
```
→ Quantum Peripherals 39 … Atlas Furniture Co 9. The chain stays outer.

**30.**
```sql
SELECT c.customer_id, c.first_name
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
                  AND o.status IN ('returned', 'cancelled')
WHERE  c.is_active
GROUP  BY c.customer_id
HAVING count(o.order_id) = 0
ORDER  BY c.customer_id;
```
→ 18 customers.

**31.**
```sql
SELECT c.customer_id, c.first_name, count(o.order_id) AS pending_orders
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
                  AND o.status = 'pending'
GROUP  BY c.customer_id
ORDER  BY c.customer_id;
```
→ 24 rows. `ON` runs as part of the join, choosing which orders to attach;
`WHERE` runs after, and `NULL = 'pending'` rejects every customer without a
pending order — the left join collapses into an inner join.

**32.** Emily (3) has seven orders, all shipped free: a real sum of `0.00`.
Daniel (13) has no orders: `sum` over no values is `␀`. "Paid nothing" versus
"bought nothing".

**33.**
```sql
SELECT o.order_id, o.status,
       COALESCE(e.first_name || ' ' || e.last_name, 'self-service') AS seller
FROM   orders o
LEFT JOIN employees e ON e.employee_id = o.employee_id
WHERE  o.order_date >= '2024-10-01' AND o.order_date < '2024-11-01'
ORDER  BY o.order_id;
```
→ orders 40–43; 43 is self-service.

**34.** `SELECT … FROM customers c LEFT JOIN orders o ON o.customer_id =
c.customer_id`. Putting the preserved table first makes the query read in the
order you think: "every customer, plus their orders".

### Part 4

**35.**
```sql
SELECT c.customer_id, c.first_name, c.last_name
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE  o.order_id IS NULL;
```
→ 13, 18, 22, 23.

**36.** `c.phone IS NULL` is true for real customers who have no phone as well as
for NULL-extended rows. The query would report customers 3 and 7's orders as
"orphans" (8 false positives). Test the right table's primary key.

**37.**
```sql
SELECT p.product_id, p.product_name
FROM   products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
WHERE  oi.order_item_id IS NULL AND NOT p.is_discontinued;
```
→ Bookshelf.

**38.**
```sql
SELECT c.customer_id, c.first_name, c.last_name
FROM   customers c
LEFT JOIN reviews r ON r.customer_id = c.customer_id
WHERE  r.review_id IS NULL AND c.loyalty_tier IS NOT NULL
ORDER  BY c.customer_id;
```
→ 6 customers.

**39.**
```sql
SELECT e.employee_id, e.first_name
FROM   employees e
LEFT JOIN orders o ON o.employee_id = e.employee_id
                  AND o.status = 'shipped'
WHERE  o.order_id IS NULL AND e.department = 'Sales'
ORDER  BY 1;
```
→ Marcus (2), Omar (7).

**40.**
```sql
SELECT p.product_id, p.product_name
FROM   products p
LEFT JOIN reviews r ON r.product_id = p.product_id AND r.rating = 5
WHERE  r.review_id IS NULL AND p.price > 400
ORDER  BY 1;
```
→ Budget Laptop 15, Smartphone Mini, Tablet 10.

**41.**
```sql
SELECT c.customer_id, c.first_name
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
                  AND o.order_date >= '2024-10-01'
WHERE  o.order_id IS NULL
ORDER  BY c.customer_id;
```
→ 9 customers.

**42.** No — it's right by coincidence. `e.commission_pct IS NULL` is true both
for NULL-extended rows (no employee) **and** for real employees without a
commission. It returns 6 only because every employee who takes orders happens
to be in Sales and has a commission. The day a support agent takes an order, the
count is wrong. Test `e.employee_id IS NULL`.

**43.**
```sql
SELECT DISTINCT COALESCE(s.country, c.country) AS country
FROM   suppliers s
FULL JOIN customers c ON c.country = s.country
WHERE  c.customer_id IS NULL;
```
→ Poland, Taiwan.

**44.** 28. Every product has a category (the FK is enforced and no
`category_id` is `NULL`), so there are no unmatched rows on the product side;
the full join adds nothing beyond the left join from `categories`.

**45.**
```sql
SELECT e.first_name, e.last_name, c.first_name AS cust_first, c.last_name AS cust_last
FROM   employees e
JOIN   customers c ON c.last_name = e.last_name;
```
→ Aiko & Yuki Tanaka; Tom & Tom Becker. (A full join filtered to matched rows is
just this inner join.)

### Part 5

**46.**
```sql
SELECT c.country,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS revenue
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
WHERE  o.status = 'delivered'
GROUP  BY c.country
ORDER  BY revenue DESC
LIMIT  5;
```
→ USA 5564.99, UAE 3656.10, Ireland 3612.39, Canada 2944.10, UK 2595.21.

**47.**
```sql
SELECT s.supplier_name, cat.category_name, count(*)
FROM   suppliers s
JOIN   products p     ON p.supplier_id   = s.supplier_id
JOIN   categories cat ON cat.category_id = p.category_id
GROUP  BY 1, 2
ORDER  BY 1, 2;
```
→ 10 rows.

**48.**
```sql
SELECT DISTINCT e.first_name, e.last_name
FROM   employees e
JOIN   orders o       ON o.employee_id = e.employee_id
JOIN   order_items oi ON oi.order_id   = o.order_id
JOIN   products p     ON p.product_id  = oi.product_id
WHERE  p.category_id = 3
ORDER  BY 2;
```
→ all four salespeople.

**49.**
```sql
SELECT cat.category_name, count(DISTINCT c.country) AS countries
FROM   categories cat
JOIN   products p     ON p.category_id = cat.category_id
JOIN   order_items oi ON oi.product_id = p.product_id
JOIN   orders o       ON o.order_id    = oi.order_id
JOIN   customers c    ON c.customer_id = o.customer_id
GROUP  BY cat.category_name
ORDER  BY countries DESC, 1;
```
→ Accessories 10 … Furniture 4.

**50.**
```sql
SELECT c.loyalty_tier,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS revenue
FROM   customers c
LEFT JOIN orders o       ON o.customer_id = c.customer_id
LEFT JOIN order_items oi ON oi.order_id   = o.order_id
GROUP  BY c.loyalty_tier
ORDER  BY revenue DESC NULLS LAST;
```
→ gold 15221.81, platinum 9237.37, bronze 5805.93, silver 4652.89, `␀`
1567.95.

**51.**
```sql
-- wrong: shipping repeated once per line
SELECT e.first_name, round(sum(o.shipping_cost), 2)
FROM   employees e
JOIN   orders o       ON o.employee_id = e.employee_id
JOIN   order_items oi ON oi.order_id   = o.order_id
GROUP  BY e.employee_id ORDER BY 1;

-- right
SELECT e.first_name, sum(o.shipping_cost)
FROM   employees e
JOIN   orders o ON o.employee_id = e.employee_id
GROUP  BY e.employee_id ORDER BY 1;
```
→ wrong: Liam 98.36, Lucia 151.90, Omar 177.90, Tom 132.50. Right: 53.93,
81.44, 105.44, 77.61. Shipping belongs to the order; at line grain it's
repeated.

**52.** 24 = 6 order lines × 4 reviews. Lines and reviews are independent
children of `products`.

**53.**
```sql
SELECT p.product_name,
       count(DISTINCT oi.order_item_id) AS lines,
       count(DISTINCT r.review_id)      AS reviews
FROM   products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
LEFT JOIN reviews r      ON r.product_id  = p.product_id
WHERE  p.category_id = 3
GROUP  BY p.product_id
ORDER  BY 1;
```
→ Budget Laptop 15 `3 | 2`, Laptop Air 13 `4 | 3`, Laptop Pro 14 `6 | 4`.
Correct counts via `DISTINCT` keys — the band-aid.

**54.**
```sql
SELECT c.first_name, c.last_name, count(DISTINCT p.supplier_id) AS suppliers
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
JOIN   products p     ON p.product_id  = oi.product_id
GROUP  BY c.customer_id
HAVING count(DISTINCT p.supplier_id) >= 4
ORDER  BY 3 DESC, 2;
```
→ Emily 5, Anna 4, Grace 4.

**55.**
```sql
SELECT o.order_id, c.first_name,
       string_agg(p.product_name, ' + ' ORDER BY p.product_name) AS basket
FROM   orders o
JOIN   customers c    ON c.customer_id = o.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
JOIN   products p     ON p.product_id  = oi.product_id
WHERE  o.status = 'pending'
GROUP  BY o.order_id, c.first_name
ORDER  BY o.order_id;
```
→ 58 Emily `Chef Knife`, 59 Anna `Smart Watch`, 60 Grace `Blender 500W +
Wireless Mouse`.

**56.**
```sql
SELECT c.customer_id, c.first_name,
       COALESCE(round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2), 0) AS revenue_2025
FROM   customers c
LEFT JOIN (orders o JOIN order_items oi ON oi.order_id = o.order_id)
       ON o.customer_id = c.customer_id
      AND o.order_date >= '2025-01-01'
WHERE  c.is_active
GROUP  BY c.customer_id
ORDER  BY revenue_2025 DESC, c.customer_id
LIMIT  5;
```
→ James 1899.00, Fatima 1198.00, Anna 249.00, Lucas 139.98, Sofia 129.99.

**57.**
```sql
SELECT cat.category_name, COALESCE(sum(oi.quantity), 0) AS units
FROM   categories cat
LEFT JOIN products p     ON p.category_id = cat.category_id
LEFT JOIN order_items oi ON oi.product_id = p.product_id
GROUP  BY cat.category_id
ORDER  BY units, cat.category_id;
```
→ three parent categories at 0, then Phones 8 … Accessories 34.

**58.**
```sql
SELECT DISTINCT p.product_name
FROM   products p
JOIN   order_items oi ON oi.product_id = p.product_id
JOIN   orders o       ON o.order_id    = oi.order_id
WHERE  o.status = 'returned';
```
→ Noise Cancelling Headphones, Standing Desk.

### Part 6

**59.**
```sql
SELECT CASE WHEN GROUPING(c.country) = 1 THEN 'ALL' ELSE c.country END AS country,
       count(DISTINCT c.customer_id) AS customers,
       count(o.order_id)             AS orders
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE  c.country IN ('Germany', 'India', 'France')
GROUP  BY ROLLUP (c.country)
ORDER  BY GROUPING(c.country), c.country;
```
→ France `2 | 2`, Germany `4 | 9`, India `2 | 3`, ALL `8 | 14`.

**60.**
```sql
SELECT c.customer_id, c.first_name,
       CASE WHEN count(DISTINCT o.order_id)  = 0 THEN 'prospect'
            WHEN count(DISTINCT r.review_id) = 0 THEN 'silent buyer'
            ELSE 'engaged'
       END AS segment
FROM   customers c
LEFT JOIN orders  o ON o.customer_id = c.customer_id
LEFT JOIN reviews r ON r.customer_id = c.customer_id
GROUP  BY c.customer_id
ORDER  BY c.customer_id;
```
→ 24 rows. `DISTINCT` is essential — without it, orders × reviews inflate both
counts (though here only zero-ness is tested, so plain `count` would also
classify correctly; say why).

**61.**
```sql
SELECT e.first_name,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) * e.commission_pct, 2) AS commission
FROM   employees e
JOIN   orders o       ON o.employee_id = e.employee_id
JOIN   order_items oi ON oi.order_id   = o.order_id
WHERE  o.status = 'delivered'
GROUP  BY e.employee_id
ORDER  BY commission DESC;
```
→ Lucia 382.80, Omar 267.88, Liam 222.35, Tom 193.97. `e.commission_pct` is
legal outside the aggregate because we grouped by `e.employee_id`, its table's
primary key.

**62.**
```sql
SELECT p.product_name, p.stock_quantity,
       count(DISTINCT o.customer_id) AS buyers,
       count(DISTINCT r.review_id)   AS reviews
FROM   products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
LEFT JOIN orders o       ON o.order_id    = oi.order_id
LEFT JOIN reviews r      ON r.product_id  = p.product_id
GROUP  BY p.product_id
HAVING count(DISTINCT o.customer_id) >= 4
ORDER  BY buyers DESC, p.product_name;
```
→ 14 products, USB-C Hub first (6 buyers).

**63.**
```sql
SELECT o.order_id, o.status,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) + o.shipping_cost AS due
FROM   orders o
JOIN   order_items oi ON oi.order_id = o.order_id
LEFT JOIN payments pay ON pay.order_id = o.order_id
WHERE  pay.payment_id IS NULL
GROUP  BY o.order_id
ORDER  BY o.order_id;
```
→ 6 orders; 60 is due 122.98. Safe from fan-out: the anti-join keeps only orders
with **no** payment rows, so payments can't multiply the lines.

**64.**
```sql
SELECT c.first_name, c.last_name, p.product_name
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
JOIN   products p     ON p.product_id  = oi.product_id
LEFT JOIN reviews r   ON r.customer_id = c.customer_id
                     AND r.product_id  = p.product_id
WHERE  r.review_id IS NULL
  AND  o.status = 'delivered'
  AND  c.customer_id = 19
ORDER  BY p.product_name;
```
→ 6 products. The anti-join's `ON` matches on **two** columns.

**65.**
```sql
SELECT r.review_id, r.customer_id, r.product_id
FROM   reviews r
LEFT JOIN (orders o JOIN order_items oi ON oi.order_id = o.order_id)
       ON o.customer_id = r.customer_id
      AND oi.product_id = r.product_id
WHERE  oi.order_item_id IS NULL;
```
→ review 21.

**66.** `LEFT JOIN … WHERE b.pk IS NULL` (Day 29), `NOT EXISTS` (Day 38),
`NOT IN` — with its `NULL` trap (Day 37), and `EXCEPT` (Day 33).

**67.** One row per payment. `payments.amount` is safe (each payment appears once
— orders and customers are the "one" side). `orders.shipping_cost` is not: orders
8 and 23 each appear twice.

**68.** It removes duplicate **values**, not duplicate rows of the same order.
Different orders with the same shipping cost (nine German orders at 4.99) are
collapsed into one, so the total comes out far too low (114.66 vs 354.36).

**69.** 100. 105 lines; drop the 7 lines of the 6 unpaid orders → 98; orders 8
and 23 (one line each) have two payments → +2.

**70.**
```sql
-- right
SELECT c.country, sum(o.shipping_cost) AS shipping
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
WHERE  c.country IN ('Germany', 'UK', 'USA')
GROUP  BY c.country ORDER BY 1;

-- fanned out
SELECT c.country, sum(o.shipping_cost) AS shipping
FROM   orders o
JOIN   customers c    ON c.customer_id = o.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
WHERE  c.country IN ('Germany', 'UK', 'USA')
GROUP  BY c.country ORDER BY 1;
```
→ right: Germany 44.91, UK 24.95, USA 0.00. Fanned out: Germany 94.81, UK 34.93,
USA 0.00 — USA looks "right" only because zero times anything is zero.

---

## Scoring

| Part | Topic | Max |
|---|---|---|
| 1 | Keys and relationships | 10 |
| 2 | `INNER JOIN` | 12 |
| 3 | `LEFT`/`RIGHT JOIN` | 12 |
| 4 | Anti-joins and `FULL JOIN` | 11 |
| 5 | Multi-table and fan-out | 13 |
| 6 | Synthesis | 12 |
| | **Total** | **70** |

**My score: _____ / 70**

| Score | Verdict |
|---|---|
| 63–70 | Excellent. On to self-joins and set operations. |
| 49–62 | Pass. Redo what you missed, then Day 32. |
| 35–48 | Repeat the days behind your weakest two parts before continuing. |
| < 35 | Repeat Days 27–30. Joins are the foundation of everything in Phases 5–13. |

**Special rule: below 8/12 on Part 3 means repeat Day 28**, whatever your total.
The `ON`-versus-`WHERE` rule for outer joins is the single most common source of
silently wrong reports in production SQL.

### Diagnostic

| Weak part | Re-read |
|---|---|
| 1 | Day 26 |
| 2 | Day 27, Parts 3–5 |
| 3 | **Day 28**, Parts 2–3 |
| 4 | Day 29, Parts 1–3 and 6 |
| 5 | Day 30, Parts 2–3 |
| 6 | The day behind each missed piece |

Add every miss to `mistakes.md` — what you thought, what was true.

---

## Where you are

You can now answer questions that span the whole schema: who bought what, which
salesperson sold which supplier's products, which customers have never done X,
what's in one list but not another. And you know the three ways a join goes
silently wrong — rows dropped by an inner join, rows collapsed by a misplaced
`WHERE`, rows multiplied by fan-out — and how to check for each.

---

## What's next

**Day 32 — Self, cross and non-equi joins.** Joining a table to **itself**:
employees to their managers, products to products in the same category, orders
to the same customer's previous order. Plus `CROSS JOIN` (every combination, on
purpose), joins on ranges instead of equality, `USING` as a shorthand for `ON`,
and why `NATURAL JOIN` is a trap you should recognise and never write.
