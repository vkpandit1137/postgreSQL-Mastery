# Day 51 — ✅ Checkpoint 9 (Window Functions)

> **Phase** 6 · Window Functions
> **Level** Confident Beginner
> **Time** 180–210 minutes (two sittings is fine)
> **Prerequisites** Days 01–50
> **New concepts** None. This is the window-functions exam.
> **Pass mark** 57 / 75 (75%)

---

## How to take this checkpoint

Close everything except `psql` and the data dictionary. No solutions. Work in order,
mark honestly, log every miss in `mistakes.md` (L6), and record your score in
`PROGRESS.md`. Run `SET timezone = 'UTC';` first.

Before each window query, answer three questions:

1. **Partition:** which rows belong together? (`PARTITION BY …`, or none)
2. **Order:** does the question need a sequence? (ranking, `lag`, running totals)
3. **Frame:** for aggregates and `first/last/nth_value`: the whole partition, up to
   the current row, or a sliding range?

And one more: **does anything filter rows before the window sees them?** If so,
does it remove rows the window needs?

> **Available:** everything from Days 1–50.

Problems marked **(predict)** ask you to say the result or error **before** running
the query. Score the prediction, not the run.

---

## Part 1 — `OVER` and `PARTITION BY` (Day 46) · 12 problems

1. Atlas Furniture's products (supplier 5), each with its supplier's average price and
   product count.
2. Orders shipped to the UK, each showing the number of UK orders and the UK average
   shipping cost.
3. The three highest-paid employees, with each one's percentage of total payroll.
4. Customer 3's reviews, each with that customer's review count and average rating
   given.
5. Payment counts by status, with each status's share of all payments.
6. The top 5 shipping countries by goods value, with each one's share of all goods.
7. **(predict)** `SELECT product_name FROM products WHERE price > avg(price) OVER ();`
8. Products priced more than 50% above their category average.
9. Orders worth more than twice the customer's own average order value.
10. **(predict)** `SELECT count(DISTINCT product_id) OVER () FROM order_items;`
11. The only order of every customer who has exactly one order (use `count(*) OVER`).
12. 2025's monthly goods value, with each month's share of the 2025 total.

## Part 2 — Ranking (Day 47) · 15 problems

13. Suppliers 4 and 5: their products ranked by price, highest first, with
    `dense_rank`.
14. Product 1's reviews: `row_number`, `rank` and `dense_rank` by rating (highest
    first). Explain rows 1–3.
15. The third most expensive **price** (with its product).
16. For customers 1–5: each one's most valuable order.
17. The top 2 customers by spend in each country (`rank`): how many rows, over how many
    countries? Why can rows exceed 2 × countries, or fall short of it?
18. Each category's cheapest product, ties kept.
19. The latest payment for each order: how many orders, and how many of those latest
    payments are refunds?
20. Split the products into three price tiers with `ntile(3)`. How many in each?
21. Employees whose `percent_rank` by salary is at least 0.75.
22. How many customers have a second order?
23. **Islands:** runs of consecutive months that each had at least 2 orders. What's the
    longest?
24. The top 3 products by **2025** revenue (`dense_rank`).
25. January–March 2024: each month's best-selling product(s) by units, ties kept.
26. The customers who bought the most, and second-most, **distinct** products.
27. Customer 3's orders numbered by date: the total goods value of the odd-numbered
    orders vs the even-numbered ones.

## Part 3 — `lag`, `lead` and value functions (Day 48) · 14 problems

28. Customer 5's orders with the days since the previous one.
29. Electronics (category 1): each product's price gap **up** to the next pricier
    product.
30. 2024 months whose order count **fell** compared with the previous month.
31. With a gap-filled 2025 calendar: the month-over-month change in goods value for
    March and April 2025.
32. Year-over-year goods value for each 2025 month vs the same month of 2024.
33. The **first product added** (by `added_on`) in each category.
34. **(predict)** For customer 6, what does `last_value(order_date) OVER (PARTITION BY
    customer_id ORDER BY order_date)` return on the first row?
35. Customer 1's orders, each showing the status of her **most recent** order (no frame
    clause).
36. Customer 3's third order date on every row, using `nth_value` with a frame.
37. Customers whose second order came within 60 days of their first.
38. How many orders were worth less than **half** the same customer's previous order?
39. The three most recent hires, each with the days since the previous hire
    (company-wide).
40. Product 1's reviews, each with the rating change to the **next** review.
41. **(predict)** `SELECT lag(order_date, 1, 0) OVER (ORDER BY order_date) FROM orders;`

## Part 4 — Frames (Day 49) · 14 problems

42. The running total of 2024 monthly goods value: what is it at December?
43. A running count of orders over time (first three orders shown).
44. January–July 2025, gap-filled: order count and a 2-month moving average.
45. The number of orders in the 30 days up to and including 2024-06-16, computed over
    all order days.
46. **(predict)** Over the order lines of 2024-01-08, what does `sum(line) OVER (ORDER
    BY order_date)` show on the first line, and what does the `ROWS BETWEEN
    UNBOUNDED PRECEDING AND CURRENT ROW` version show?
47. Kitchen products, each showing the **most expensive** Kitchen product's name, with
    `last_value` done right.
48. Pareto by units: how many products (highest units first) make up the first 50% of
    all units sold?
49. Customer 6's orders, each with the average of the **two previous** orders.
50. Sales employees: each salary vs the average of the **other** Sales salaries.
51. "Record" orders: orders worth more than every earlier order (by date).
52. Customer 1's orders split into sessions separated by gaps of more than 150 days.
53. Customers 13–24: fill a missing loyalty tier forward from the previous customer.
    Which customers get a filled value?
54. **(predict)** `SELECT count(*) OVER (ORDER BY order_date RANGE BETWEEN 7 PRECEDING
    AND CURRENT ROW) FROM orders;`
55. Year-to-date goods value at December 2024 and at July 2025.

## Part 5 — Named windows and pipelines (Day 50) · 10 problems

56. Support employees: rank, next-higher salary, and running payroll from **one** named
    window.
57. **(predict)** `… OVER (w ORDER BY first_name) … WINDOW w AS (PARTITION BY
    department ORDER BY salary)`
58. **(predict)** `SELECT sum(salary) OVER (w) FROM employees WINDOW w AS (ORDER BY
    salary ROWS 1 PRECEDING);`
59. 2024: which products were the month's top seller (by units) most often? Top 3.
60. The average goods value of customers' **second** orders.
61. Customers with at least 2 orders whose every order was worth more than their previous
    one.
62. In countries with more than one buying customer: top spenders holding more than 60%
    of their country's spend.
63. For each supplier: its best-selling product(s) by units and share of the supplier's
    units.
64. Customers with at least 5 gaps between orders: the median gap in days.
65. 🏢 (Uber-style) How many customers have a third order, and what's the average value
    of third orders?

## Part 6 — Concepts · 10 problems

66. Explain `GROUP BY` vs a window function in two sentences, with an example of when
    each is right.
67. Write the logical processing order with window functions in it, and name two bugs
    it explains.
68. `row_number` vs `rank` vs `dense_rank`: which for "exactly N per group", "top N with
    ties", "Nth-highest value"?
69. What is the default frame (a) with `ORDER BY` in the window and (b) without? Why
    does a running total over tied dates "jump"?
70. `ROWS` vs `RANGE` vs `GROUPS`: one sentence each, and when `RANGE interval …` beats
    `ROWS n PRECEDING`.
71. Why does `last_value` return the current row? Give two fixes.
72. Why must period-over-period and YTD windows be computed **before** filtering to the
    periods you display?
73. Why must periods be gap-filled before `lag`?
74. `OVER w` vs `OVER (w …)`: what's the difference, and when does it matter?
75. Name three performance facts about window functions (sorts, moving aggregates,
    top-N).

---

## Solutions

### Part 1

**1.**
```sql
SELECT product_name, price, round(avg(price) OVER (PARTITION BY supplier_id), 2) AS supplier_avg,
       count(*) OVER (PARTITION BY supplier_id) AS supplier_products
FROM products WHERE supplier_id = 5 ORDER BY price DESC;
```
→ Standing Desk, Office Chair, Bookshelf; 299.00 and 3 on each row.

**2.**
```sql
SELECT order_id, shipping_cost, count(*) OVER () AS uk_orders, round(avg(shipping_cost) OVER (), 2) AS uk_avg_shipping
FROM orders WHERE shipping_country = 'UK' ORDER BY order_id;
```
→ 6 rows; 6 and 4.16 each (order 19 shipped free). `WHERE` shapes what `OVER ()` sees.

**3.**
```sql
SELECT first_name, salary, round(100 * salary / sum(salary) OVER (), 1) AS pct_of_payroll
FROM employees ORDER BY salary DESC LIMIT 3;
```
→ Sofia 23.2, Marcus 12.3, Aiko 9.5. The window saw all 12 before `LIMIT`.

**4.**
```sql
SELECT review_id, product_id, rating, count(*) OVER () AS reviews_by_customer, round(avg(rating) OVER (), 2) AS avg_given
FROM reviews WHERE customer_id = 3 ORDER BY review_id;
```
→ 5 reviews, average 4.80.

**5.**
```sql
SELECT status, count(*) AS payments, round(100.0 * count(*) / sum(count(*)) OVER (), 1) AS pct
FROM payments GROUP BY status ORDER BY payments DESC;
```
→ captured 54 (96.4%), refunded 2 (3.6%).

**6.**
```sql
SELECT o.shipping_country, round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS goods,
       round(100 * sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))
                 / sum(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))) OVER (), 1) AS pct
FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY o.shipping_country ORDER BY goods DESC LIMIT 5;
```
→ USA 15.4, UAE 13.3, UK 12.3, Ireland 9.9, Canada 8.8.

**7.** `ERROR:  window functions are not allowed in WHERE`.

**8.**
```sql
WITH p AS (SELECT product_name, category_id, price, avg(price) OVER (PARTITION BY category_id) AS cat_avg FROM products)
SELECT product_name, category_id, price, round(cat_avg, 2) AS cat_avg FROM p WHERE price > 1.5 * cat_avg ORDER BY category_id;
```
→ Tablet 10, Laptop Pro 14, Smartphone X, Standing Desk, Mechanical Keyboard.

**9.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id),
x AS (SELECT o.customer_id, o.order_id, og.goods, avg(og.goods) OVER (PARTITION BY o.customer_id) AS cust_avg
      FROM orders o JOIN og ON og.order_id = o.order_id)
SELECT customer_id, order_id, round(goods, 2) AS goods, round(cust_avg, 2) AS cust_avg
FROM x WHERE goods > 2 * cust_avg ORDER BY customer_id;
```
→ 7 orders (e.g. customer 3's orders 2 and 41 vs her average of 803.57).

**10.** `ERROR:  DISTINCT is not implemented for window functions`. Workaround: a
grouped CTE with `count(DISTINCT …)`, joined back.

**11.**
```sql
WITH x AS (SELECT customer_id, order_id, order_date, count(*) OVER (PARTITION BY customer_id) AS n FROM orders)
SELECT customer_id, order_id, order_date FROM x WHERE n = 1 ORDER BY customer_id;
```
→ customers 7, 8, 15, 21, 24.

**12.**
```sql
WITH m AS (
    SELECT date_trunc('month', o.order_date)::date AS month, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id WHERE o.order_date >= '2025-01-01' GROUP BY 1
)
SELECT to_char(month, 'YYYY-MM') AS month, round(goods, 2) AS goods, round(100 * goods / sum(goods) OVER (), 1) AS pct_of_2025
FROM m ORDER BY month;
```
→ April is 51.4% of 2025's goods; 6 rows (no March).

### Part 2

**13.**
```sql
SELECT supplier_id, product_name, price, dense_rank() OVER (PARTITION BY supplier_id ORDER BY price DESC) AS dr
FROM products WHERE supplier_id IN (4, 5) ORDER BY supplier_id, dr;
```
→ supplier 4: DDIA 1 … SQL Performance Explained 4; supplier 5: Standing Desk 1, Office
Chair 2, Bookshelf 3.

**14.**
```sql
SELECT review_id, rating,
       row_number() OVER (ORDER BY rating DESC, review_id) AS rn,
       rank()       OVER (ORDER BY rating DESC) AS rnk,
       dense_rank() OVER (ORDER BY rating DESC) AS drnk
FROM reviews WHERE product_id = 1 ORDER BY rn;
```
```
 review_id | rating | rn | rnk | drnk
-----------+--------+----+-----+------
         1 |      5 |  1 |   1 |    1
         3 |      5 |  2 |   1 |    1
         2 |      4 |  3 |   3 |    2
         4 |      3 |  4 |   4 |    3
(4 rows)
```
Two 5-star reviews tie: `rank` gives both 1 and skips to 3; `dense_rank` goes 1, 1, 2;
`row_number` separates them (by `review_id`, the tiebreaker).

**15.**
```sql
WITH r AS (SELECT product_name, price, dense_rank() OVER (ORDER BY price DESC) AS dr FROM products)
SELECT product_name, price FROM r WHERE dr = 3;
```
→ Smartphone X, 999.00.

**16.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id),
r AS (SELECT o.customer_id, o.order_id, og.goods,
             row_number() OVER (PARTITION BY o.customer_id ORDER BY og.goods DESC, o.order_id) AS rn
      FROM orders o JOIN og ON og.order_id = o.order_id)
SELECT customer_id, order_id, round(goods, 2) AS goods FROM r WHERE rn = 1 AND customer_id <= 5 ORDER BY 1;
```
→ 1: order 40 (498.00), 2: 5, 3: 41 (2398.00), 4: 7, 5: 37.

**17.**
```sql
WITH spend AS (
    SELECT c.country, c.customer_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM customers c
    JOIN orders o       ON o.customer_id = c.customer_id
    JOIN order_items oi ON oi.order_id = o.order_id
    GROUP BY c.country, c.customer_id
),
r AS (SELECT *, rank() OVER (PARTITION BY country ORDER BY goods DESC) AS rk FROM spend)
SELECT count(*) AS rows_returned, count(DISTINCT country) AS countries FROM r WHERE rk <= 2;
```
→ 19 rows over 17 countries. Most countries have only one buying customer, so they
contribute 1 row, not 2. With `rank`, a tie for 2nd place could have added more.

**18.**
```sql
WITH r AS (SELECT category_id, product_name, price, rank() OVER (PARTITION BY category_id ORDER BY price) AS rk FROM products)
SELECT category_id, product_name, price FROM r WHERE rk = 1 ORDER BY category_id;
```
→ 7 rows (no ties for cheapest).

**19.**
```sql
WITH r AS (SELECT order_id, payment_id, status,
                  row_number() OVER (PARTITION BY order_id ORDER BY paid_at DESC) AS rn
           FROM payments)
SELECT count(*) AS latest_payments, count(*) FILTER (WHERE status = 'refunded') AS latest_is_refund FROM r WHERE rn = 1;
```
→ 54 orders with payments; for 2 of them (orders 8 and 23), the latest payment is a
refund.

**20.**
```sql
WITH t AS (SELECT product_name, ntile(3) OVER (ORDER BY price DESC) AS tier FROM products)
SELECT tier, count(*) FROM t GROUP BY tier ORDER BY tier;
```
→ 9, 8, 8 (25 rows: the first tier takes the extra).

**21.**
```sql
WITH p AS (SELECT first_name, salary, percent_rank() OVER (ORDER BY salary) AS pr FROM employees)
SELECT first_name, salary, round(pr::numeric, 3) AS pct_rank FROM p WHERE pr >= 0.75 ORDER BY salary DESC;
```
→ Sofia 1.000, Marcus 0.909, Aiko 0.818.

**22.**
```sql
WITH r AS (SELECT customer_id, order_id,
                  row_number() OVER (PARTITION BY customer_id ORDER BY order_date, order_id) AS rn
           FROM orders)
SELECT count(*) AS second_orders FROM r WHERE rn = 2;
```
→ 15.

**23.**
```sql
WITH m AS (SELECT date_trunc('month', order_date)::date AS month FROM orders GROUP BY 1 HAVING count(*) >= 2),
g AS (SELECT month, (EXTRACT(year FROM month) * 12 + EXTRACT(month FROM month)) - row_number() OVER (ORDER BY month) AS island FROM m)
SELECT min(month) AS first_month, max(month) AS last_month, count(*) AS months
FROM g GROUP BY island ORDER BY months DESC, first_month;
```
→ January–December 2024 (12 months), then April 2025 and June 2025 alone. Months are
turned into a running month number (`year × 12 + month`) so consecutive months differ
by 1.

**24.**
```sql
WITH rev AS (
    SELECT p.product_name, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS revenue
    FROM order_items oi
    JOIN orders o   ON o.order_id = oi.order_id
    JOIN products p ON p.product_id = oi.product_id
    WHERE o.order_date >= '2025-01-01' GROUP BY p.product_id, p.product_name
),
r AS (SELECT *, dense_rank() OVER (ORDER BY revenue DESC) AS dr FROM rev)
SELECT product_name, round(revenue, 2) AS revenue, dr FROM r WHERE dr <= 3 ORDER BY dr, product_name;
```
→ Laptop Pro 14 1899.00, Smartphone X 999.00, Smart Watch 249.00.

**25.**
```sql
WITH u AS (
    SELECT date_trunc('month', o.order_date)::date AS month, p.product_name, sum(oi.quantity) AS units
    FROM order_items oi
    JOIN orders o   ON o.order_id = oi.order_id
    JOIN products p ON p.product_id = oi.product_id
    WHERE o.order_date >= '2024-01-01' AND o.order_date < '2024-04-01'
    GROUP BY 1, 2
),
r AS (SELECT *, rank() OVER (PARTITION BY month ORDER BY units DESC) AS rk FROM u)
SELECT to_char(month, 'YYYY-MM') AS month, product_name, units FROM r WHERE rk = 1 ORDER BY month, product_name;
```
→ January: Wireless Mouse (2). February: a **seven-way tie** at 1 unit. March: three
products at 2. Asked for "the best seller", you'd have to say February has none that
stands out, and that's a real finding, not a bug.

**26.**
```sql
WITH d AS (
    SELECT o.customer_id, count(DISTINCT oi.product_id) AS products
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id GROUP BY o.customer_id
),
r AS (SELECT *, dense_rank() OVER (ORDER BY products DESC) AS dr FROM d)
SELECT c.first_name, r.products, r.dr FROM r JOIN customers c ON c.customer_id = r.customer_id WHERE r.dr <= 2 ORDER BY r.dr, 1;
```
→ Michael 9, Emily 8. (`count(DISTINCT …)` is fine here: it's a `GROUP BY`
aggregate, not a window.)

**27.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id),
n AS (SELECT o.order_id, og.goods, row_number() OVER (ORDER BY o.order_date) AS rn
      FROM orders o JOIN og ON og.order_id = o.order_id WHERE o.customer_id = 3)
SELECT round(sum(goods) FILTER (WHERE rn % 2 = 1), 2) AS odd_orders,
       round(sum(goods) FILTER (WHERE rn % 2 = 0), 2) AS even_orders FROM n;
```
→ 5356.08 vs 268.90.

### Part 3

**28.**
```sql
SELECT order_id, order_date, order_date - lag(order_date) OVER (ORDER BY order_date) AS days_since_previous
FROM orders WHERE customer_id = 5 ORDER BY order_date;
```
→ ␀, 92, 121, 145.

**29.**
```sql
SELECT category_id, product_name, price,
       lead(price) OVER (PARTITION BY category_id ORDER BY price) - price AS below_next_pricier
FROM products WHERE category_id = 1 ORDER BY price;
```
→ Bluetooth Speaker 110.00, Headphones 50.00, Smart Watch 180.00, Tablet 10 ␀.

**30.**
```sql
WITH m AS (SELECT date_trunc('month', order_date)::date AS month, count(*) AS orders
           FROM orders WHERE order_date < '2025-01-01' GROUP BY 1),
c AS (SELECT month, orders, orders - lag(orders) OVER (ORDER BY month) AS change FROM m)
SELECT to_char(month, 'YYYY-MM') AS month, orders, change FROM c WHERE change < 0 ORDER BY month;
```
→ May, August and December 2024 (each −1). The filter on `change` is outside, after the
window.

**31.** Day 48 #17's query → March −129.99 (129.99 → 0), April +1999.00 (0 → 1999.00).

**32.**
```sql
WITH months AS (SELECT g::date AS month FROM generate_series(DATE '2024-01-01', DATE '2025-07-01', interval '1 month') AS g),
m AS (
    SELECT date_trunc('month', o.order_date)::date AS month, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id GROUP BY 1
),
f AS (SELECT mo.month, COALESCE(m.goods, 0) AS goods FROM months mo LEFT JOIN m ON m.month = mo.month),
y AS (SELECT month, goods, lag(goods, 12) OVER (ORDER BY month) AS last_year FROM f)
SELECT to_char(month, 'YYYY-MM') AS month, round(goods, 2) AS goods, round(last_year, 2) AS last_year,
       round(goods - last_year, 2) AS change
FROM y WHERE month >= '2025-01-01' ORDER BY month;
```
→ every 2025 month is down; March 2025 is −3967.02 against March 2024.

**33.**
```sql
SELECT DISTINCT category_id,
       first_value(product_name) OVER (PARTITION BY category_id ORDER BY added_on, product_id) AS first_added
FROM products ORDER BY category_id;
```
→ 7 rows, e.g. Kitchen: Blender 500W (tied with Coffee Maker on 2023-02-14; `product_id`
breaks it), Accessories: Webcam HD (2021).

**34.** Its own date, 2024-01-08. The default frame ends at the current row.

**35.**
```sql
SELECT order_id, order_date, status, first_value(status) OVER (ORDER BY order_date DESC) AS latest_status
FROM orders WHERE customer_id = 1 ORDER BY order_date;
```
→ `pending` on every row.

**36.**
```sql
SELECT order_id, order_date,
       nth_value(order_date, 3) OVER (ORDER BY order_date ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS third_order
FROM orders WHERE customer_id = 3 ORDER BY order_date;
```
→ 2024-05-19 on every row, including rows 1 and 2.

**37.**
```sql
WITH n AS (
    SELECT customer_id, order_date,
           lead(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS next_date,
           row_number()     OVER (PARTITION BY customer_id ORDER BY order_date) AS rn
    FROM orders
)
SELECT c.first_name, c.last_name, n.order_date AS first_order, n.next_date AS second_order, n.next_date - n.order_date AS days
FROM n JOIN customers c ON c.customer_id = n.customer_id
WHERE n.rn = 1 AND n.next_date - n.order_date <= 60 ORDER BY days;
```
→ James Wilson only (53 days).

**38.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id),
s AS (SELECT o.customer_id, o.order_id, og.goods,
             lag(og.goods) OVER (PARTITION BY o.customer_id ORDER BY o.order_date) AS prev
      FROM orders o JOIN og ON og.order_id = o.order_id)
SELECT count(*) AS big_drops FROM s WHERE goods < 0.5 * prev;
```
→ 10.

**39.**
```sql
SELECT first_name, hire_date, hire_date - lag(hire_date) OVER (ORDER BY hire_date) AS days_since_previous_hire
FROM employees ORDER BY hire_date DESC LIMIT 3;
```
→ Liam 195, Fatima 246, Ivan 224. `lag` is computed before `ORDER BY … DESC LIMIT 3`,
so it still means the **earlier** hire.

**40.**
```sql
SELECT review_id, rating, lead(rating) OVER (ORDER BY created_at) - rating AS next_change
FROM reviews WHERE product_id = 1 ORDER BY created_at;
```
→ −1, +1, −2, ␀.

**41.** `ERROR:  function lag(date, integer, integer) does not exist`. The default must
match the value's type.

### Part 4

**42.**
```sql
WITH m AS (
    SELECT date_trunc('month', o.order_date)::date AS month, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id WHERE o.order_date < '2025-01-01' GROUP BY 1
)
SELECT to_char(month, 'YYYY-MM') AS month,
       round(sum(goods) OVER (ORDER BY month ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW), 2) AS running
FROM m ORDER BY month DESC LIMIT 1;
```
→ 32,600.01. (The `LIMIT` runs after the window; the `WHERE` removes only 2025, which
comes after every row shown.)

**43.**
```sql
SELECT order_id, order_date,
       count(*) OVER (ORDER BY order_date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_orders
FROM orders ORDER BY order_date LIMIT 3;
```
→ 1, 2, 3.

**44.**
```sql
WITH months AS (SELECT g::date AS month FROM generate_series(DATE '2025-01-01', DATE '2025-07-01', interval '1 month') AS g),
m AS (SELECT date_trunc('month', order_date)::date AS month, count(*) AS orders FROM orders GROUP BY 1),
f AS (SELECT mo.month, COALESCE(m.orders, 0) AS orders FROM months mo LEFT JOIN m ON m.month = mo.month)
SELECT to_char(month, 'YYYY-MM') AS month, orders,
       round(avg(orders) OVER (ORDER BY month ROWS BETWEEN 1 PRECEDING AND CURRENT ROW), 2) AS avg_2m
FROM f ORDER BY month;
```
→ 1.00, 1.00, 0.50, 1.00, 1.50, 1.50, 1.50.

**45.**
```sql
WITH d AS (SELECT order_date, count(*) AS n FROM orders GROUP BY 1),
w AS (SELECT order_date,
             sum(n) OVER (ORDER BY order_date RANGE BETWEEN interval '29 days' PRECEDING AND CURRENT ROW) AS last30
      FROM d)
SELECT order_date, last30 FROM w WHERE order_date = '2024-06-16';
```
→ 5.

**46.** Default (`RANGE`): **149.97** on both 8 January lines (peers included). `ROWS`:
**59.98** on the first line, 149.97 on the second.

**47.**
```sql
SELECT category_id, product_name, price,
       last_value(product_name) OVER (PARTITION BY category_id ORDER BY price
                                      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS priciest
FROM products WHERE category_id = 6 ORDER BY price;
```
→ Coffee Maker on every row.

**48.**
```sql
WITH u AS (SELECT product_id, sum(quantity) AS units FROM order_items GROUP BY product_id),
c AS (SELECT product_id, units,
             100.0 * sum(units) OVER (ORDER BY units DESC, product_id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
                   / sum(units) OVER () AS cum
      FROM u)
SELECT count(*) FILTER (WHERE cum <= 50) AS within_50, count(*) AS products FROM c;
```
→ 8 of 22 (the 8th reaches 48.0%).

**49.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id)
SELECT o.order_id, round(og.goods, 2) AS goods,
       round(avg(og.goods) OVER (ORDER BY o.order_date ROWS BETWEEN 2 PRECEDING AND 1 PRECEDING), 2) AS avg_prev_2
FROM orders o JOIN og ON og.order_id = o.order_id WHERE o.customer_id = 6 ORDER BY o.order_date;
```
→ ␀, 149.97, 178.98, 188.97, 939.53, 1033.65. A frame can end **before** the current
row.

**50.**
```sql
SELECT first_name, salary,
       round(avg(salary) OVER (ORDER BY salary ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING EXCLUDE CURRENT ROW), 2) AS avg_others
FROM employees WHERE department = 'Sales' ORDER BY salary DESC;
```
→ Marcus vs 52,000.00 … Liam vs 66,250.00.

**51.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id),
r AS (SELECT o.order_id, o.order_date, og.goods,
             max(og.goods) OVER (ORDER BY o.order_date ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING) AS prev_max
      FROM orders o JOIN og ON og.order_id = o.order_id)
SELECT order_id, order_date, round(goods, 2) AS goods FROM r WHERE prev_max IS NULL OR goods > prev_max ORDER BY order_date;
```
→ orders 1, 2, 13, 25, 41 (the last record is 2398.00 in October 2024).

**52.**
```sql
WITH g AS (
    SELECT order_id, order_date,
           CASE WHEN lag(order_date) OVER w IS NULL OR order_date - lag(order_date) OVER w > 150 THEN 1 ELSE 0 END AS new_session
    FROM orders WHERE customer_id = 1
    WINDOW w AS (ORDER BY order_date)
)
SELECT order_id, order_date, sum(new_session) OVER (ORDER BY order_date) AS session_no FROM g ORDER BY order_date;
```
→ orders 3–50 in session 1; order 59 (189 days later) in session 2.

**53.**
```sql
WITH c AS (SELECT customer_id, loyalty_tier, count(loyalty_tier) OVER (ORDER BY customer_id) AS grp FROM customers)
SELECT customer_id, loyalty_tier, first_value(loyalty_tier) OVER (PARTITION BY grp ORDER BY customer_id) AS filled
FROM c WHERE customer_id >= 13 ORDER BY customer_id;
```
→ 18 gets `silver` (from 17), 22 gets `bronze` (from 21). The `WHERE` is in the
**outer** query; inside the CTE, customer 13 would lose its predecessor.

**54.** `ERROR:  RANGE with offset PRECEDING/FOLLOWING is not supported for column type
date and offset type integer`. Use `interval '7 days'`.

**55.**
```sql
WITH m AS (
    SELECT date_trunc('month', o.order_date)::date AS month, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id GROUP BY 1
),
y AS (SELECT month, sum(goods) OVER (PARTITION BY date_trunc('year', month) ORDER BY month) AS ytd FROM m)
SELECT to_char(month, 'YYYY-MM') AS month, round(ytd, 2) AS ytd FROM y WHERE month IN ('2024-12-01', '2025-07-01') ORDER BY month;
```
→ 32,600.01 and 3,885.94.

### Part 5

**56.**
```sql
SELECT first_name, salary, rank() OVER w AS rk, lag(salary) OVER w AS higher_salary, sum(salary) OVER w AS running_payroll
FROM employees WHERE department = 'Support'
WINDOW w AS (PARTITION BY department ORDER BY salary DESC)
ORDER BY rk;
```
→ Aiko 1 / ␀ / 76000; Grace 2 / 76000 / 120000; Ivan 3 / 44000 / 162000.

**57.** `ERROR:  cannot override ORDER BY clause of window "w"`.

**58.** `ERROR:  cannot copy window "w" because it has a frame clause`. `OVER w` (no
parentheses) would work.

**59.**
```sql
WITH u AS (
    SELECT date_trunc('month', o.order_date)::date AS month, oi.product_id, sum(oi.quantity) AS units
    FROM order_items oi JOIN orders o ON o.order_id = oi.order_id WHERE o.order_date < '2025-01-01'
    GROUP BY 1, 2
),
r AS (SELECT month, product_id, rank() OVER (PARTITION BY month ORDER BY units DESC) AS rk FROM u)
SELECT p.product_name, count(*) AS months_top FROM r JOIN products p ON p.product_id = r.product_id
WHERE r.rk = 1 GROUP BY p.product_name ORDER BY 2 DESC, 1 LIMIT 3;
```
→ Wireless Mouse 5 months, Laptop Stand 3, Blender 500W 2 (ties count for everyone
tied).

**60.** Day 50, Part 3, Pattern 2 → 505.00 (15 second orders).

**61.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id),
s AS (SELECT o.customer_id, og.goods - lag(og.goods) OVER (PARTITION BY o.customer_id ORDER BY o.order_date) AS diff
      FROM orders o JOIN og ON og.order_id = o.order_id)
SELECT c.first_name, c.last_name, count(s.diff) + 1 AS orders
FROM s JOIN customers c ON c.customer_id = s.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
HAVING count(s.diff) >= 1 AND bool_and(s.diff > 0 OR s.diff IS NULL)
ORDER BY 2;
```
→ Laura Sanchez (3 orders, each bigger than the last). The first order's `diff` is
`NULL`, so it's allowed by `OR s.diff IS NULL`.

**62.**
```sql
WITH spend AS (
    SELECT c.country, c.first_name, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM customers c
    JOIN orders o       ON o.customer_id = c.customer_id
    JOIN order_items oi ON oi.order_id = o.order_id
    GROUP BY c.country, c.customer_id, c.first_name
),
r AS (SELECT *, rank() OVER (PARTITION BY country ORDER BY goods DESC) AS rk,
               goods / sum(goods) OVER (PARTITION BY country) AS share,
               count(*) OVER (PARTITION BY country) AS buyers
      FROM spend)
SELECT country, first_name, round(100 * share, 1) AS pct FROM r WHERE rk = 1 AND buyers > 1 AND share > 0.6 ORDER BY country;
```
→ Germany: Anna, 78.1%.

**63.**
```sql
WITH u AS (
    SELECT p.supplier_id, p.product_name, sum(oi.quantity) AS units
    FROM order_items oi JOIN products p ON p.product_id = oi.product_id WHERE p.supplier_id IS NOT NULL
    GROUP BY p.supplier_id, p.product_id, p.product_name
),
r AS (SELECT *, rank() OVER (s ORDER BY units DESC) AS rk, round(100.0 * units / sum(units) OVER s, 1) AS pct
      FROM u WINDOW s AS (PARTITION BY supplier_id))
SELECT su.supplier_name, r.product_name, r.units, r.pct
FROM r JOIN suppliers su ON su.supplier_id = r.supplier_id WHERE r.rk = 1 ORDER BY 1, 2;
```
→ 7 rows; TechSource has a tie (Laptop Pro 14 and Noise Cancelling Headphones, 6 units,
37.5% each). `WHERE p.supplier_id IS NOT NULL` drops Webcam HD's `NULL` supplier
partition. It never sold anyway, but it would otherwise form its own partition.

**64.**
```sql
WITH g AS (SELECT customer_id, order_date - lag(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS gap FROM orders)
SELECT c.first_name, count(g.gap) AS gaps, percentile_cont(0.5) WITHIN GROUP (ORDER BY g.gap) AS median_gap
FROM g JOIN customers c ON c.customer_id = g.customer_id
GROUP BY c.customer_id, c.first_name HAVING count(g.gap) >= 5 ORDER BY median_gap;
```
→ Emily 68.5, James 81, Anna 83. The median can't be a window (`OVER is not supported
for ordered-set aggregate`), so the gaps come from a window in a CTE and the median
from `GROUP BY`.

**65.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id),
n AS (SELECT o.customer_id, og.goods,
             row_number() OVER (PARTITION BY o.customer_id ORDER BY o.order_date, o.order_id) AS rn
      FROM orders o JOIN og ON og.order_id = o.order_id)
SELECT count(*) AS third_orders, round(avg(goods), 2) AS avg_third_order_goods FROM n WHERE rn = 3;
```
→ 12 third orders, averaging 475.95.

### Part 6

**66.** `GROUP BY` collapses each group into one row; a window function keeps every row
and adds a value computed over related rows. Report "revenue per category" → `GROUP
BY`; show "each product with its category's revenue" → window.

**67.** `FROM/JOIN → WHERE → GROUP BY → HAVING → window functions → SELECT →
DISTINCT → ORDER BY → LIMIT`. It explains why windows can't appear in `WHERE`/`HAVING`
(they don't exist yet), and why `WHERE` before `lag`/running totals removes rows the
window needed (the YoY and YTD traps).

**68.** Exactly N per group → `row_number()` with a tiebreaker. Top N with ties →
`rank()`. Nth-highest value → `dense_rank()`.

**69.** (a) `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, where "current row"
includes all its peers. (b) The whole partition. The running total jumps because tied
rows (same date) are peers, and each one's frame includes all of them.

**70.** `ROWS` counts physical rows; `RANGE` compares values of the single `ORDER BY`
column (numbers, or intervals for dates) and includes peers; `GROUPS` counts peer
groups. `RANGE interval '6 days' PRECEDING` beats `ROWS 6 PRECEDING` whenever rows
aren't one per day (sparse or duplicated dates), because it measures real time.

**71.** With an `ORDER BY` in the window, the default frame ends at the current row, so
the frame's last row **is** the current row. Fixes: `ROWS BETWEEN UNBOUNDED PRECEDING
AND UNBOUNDED FOLLOWING`, or `first_value(…)` with the order reversed (or `max()`
without `ORDER BY` for plain values).

**72.** `WHERE` runs before window functions. If it removes the earlier periods,
`lag(…, 12)` finds nothing and running totals start late. Compute the window in a CTE
over all the data, then filter in the outer query.

**73.** `lag` means "previous row", not "previous period". A missing month makes the
next month compare with the one before the gap, and label it month-over-month.

**74.** `OVER w` uses the named window as-is. `OVER (w …)` copies it and adds to it (an
`ORDER BY` if `w` had none, or a frame). The copy form is rejected if `w` has a frame
clause (`cannot copy window … because it has a frame clause`), and it can never
override `w`'s `PARTITION BY` or `ORDER BY`.

**75.** Any three of: each distinct `PARTITION BY`/`ORDER BY` spec needs its own
sort and `WindowAgg`, so share windows. Moving `sum`/`count`/`avg` use inverse
transition functions (O(1) per step), but moving `min`/`max` and float sums
recompute. Top-N via window numbers every row, while `LATERAL … LIMIT` with an index
reads only N rows per group. Pre-aggregating before windowing shrinks the sort.

---

## Scoring

| Part | Topic | Max |
|---|---|---|
| 1 | `OVER` / `PARTITION BY` | 12 |
| 2 | Ranking | 15 |
| 3 | `lag` / `lead` / value functions | 14 |
| 4 | Frames | 14 |
| 5 | Named windows & pipelines | 10 |
| 6 | Concepts | 10 |
| | **Total** | **75** |

**My score: _____ / 75**

| Score | Verdict |
|---|---|
| 68–75 | Excellent. You're interview-ready on window functions. |
| 57–67 | Pass. Redo what you missed, then Day 52. |
| 45–56 | Re-read the days behind your two weakest parts; retake those parts. |
| < 45 | Repeat Days 46–50 before the mini-project. |

**Special rules:** whatever your total,

- any error in **14**, **17** or **68** → re-read Day 47, Part 2 (ties);
- any error in **32**, **46**, **55** or **72** → re-read Day 48, Part 2 and Day 49,
  Parts 2–3 (filtering before windows; the default frame);
- any error in **34** or **71** → re-read Day 48, Part 3 and Day 49, Part 4.

### Diagnostic

| Weak part | Re-read |
|---|---|
| 1 | Day 46, Parts 2–4 |
| 2 | Day 47, Parts 2–3 |
| 3 | Day 48, Parts 1–3 |
| 4 | Day 49, Parts 1–4 |
| 5 | Day 50, Parts 2–3 |
| 6 | The day behind each miss |

---

## What's next

**Day 52 — Mini-project 2: analytics with window functions.** Four classic analyses
on `shopdb`, each the kind of thing a data team runs every week: a **retention
cohort** table, a purchase **funnel**, **RFM segmentation** (recency, frequency,
monetary), and **sessionization**. Each report is scored, and together they close
Phase 6.
