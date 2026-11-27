# Day 25 — ✅ Checkpoint 4 (End of Phase 3)

> **Phase** 3 · Aggregation
> **Level** Confident Beginner
> **Time** 150–180 minutes
> **Prerequisites** Days 01–24
> **New concepts** None. This is the Phase 3 exam.
> **Pass mark** 53 / 75 (70%)

---

## How to take this checkpoint

Close every other file. `\d tablename` and `datasets/DATA_DICTIONARY.md` are
allowed — knowing the schema is not what's being tested. Solutions are not
allowed. Work in order, mark each problem right or wrong honestly, and record
the score in `PROGRESS.md`.

**What counts as right:** the query runs, returns the correct rows, and handles
`NULL` the way the question implies. A query that gets the right number by luck
— for example, `count(col)` where the question meant `count(*)`, on a column
that happens to have no `NULL`s — is right only if you can say *why* it's safe.

**Before every query, predict the row count** (rule L3). Write it down. Being
wrong about the shape of a grouped result is the single most useful signal this
exam can give you.

Budget three hours. Splitting it over two sittings is fine; rushing it is not.

> **Available:** everything from Days 1–24 — aggregates, `count(DISTINCT)`,
> `GROUP BY` (columns, expressions, positions), `HAVING`, the logical
> processing order, `FILTER (WHERE …)`, conditional aggregation and pivots,
> `string_agg`, `array_agg`, `bool_and`/`bool_or`, `percentile_cont`/
> `percentile_disc`, `mode()`, `stddev`/`variance`, `GROUPING SETS`,
> `ROLLUP`, `CUBE`, `GROUPING()`.
>
> **Not available:** joins, subqueries, CTEs, window functions, `UNION`. Every
> query touches exactly one table.

---

## Part 1 — Aggregates and `NULL` (Day 19) · 12 problems

1. How many reviews are there?
2. In one row: the number of customers, the number with a birth date, and the
   number without one.
3. How many different customers have placed at least one order?
4. The cheapest, dearest and mean product price (mean to 2 dp).
5. The average commission rate among commissioned employees, and the average
   across **all** employees (counting no commission as 0), both to 4 dp.
   Explain why they differ.
6. The total amount of payments made by `'crypto'`. What comes back, and why?
7. Fix 6 so a report would show `0`.
8. The earliest signup, the latest signup and the number of days between them.
9. Total goods value of every order line ever (2 dp), using the line-total
   formula.
10. How many distinct loyalty tiers are there? Your answer must be a single
    number. Then say how many rows `SELECT DISTINCT loyalty_tier` returns, and
    why the two differ.
11. Total units in stock across in-stock, non-discontinued products.
12. The alphabetically first and last employee surname.

## Part 2 — `GROUP BY` (Day 20) · 13 problems

13. The five countries with the most customers (ties broken alphabetically).
14. Per department: headcount, payroll and mean salary (2 dp), biggest payroll
    first.
15. Orders per month for the first half of 2024, using `date_trunc`.
16. Customers per loyalty tier, most common first. Where does the `NULL` group
    go, and why?
17. The five orders with the most lines, with their line count and total units
    (ties by `order_id`).
18. Per reviewed product: review count and mean rating (2 dp), best mean first,
    then most reviews.
19. Orders per day of the week, showing the day number and a short day name,
    Sunday first.
20. Product count per price band: under 50, 50–249, 250–999, 1000+. Show the
    bands in price order.
21. How many orders had free shipping and how many didn't — with one
    `GROUP BY`.
22. Per customer: first and last order date. Show the five earliest first
    orders.
23. Product count and total stock per supplier, with the `NULL` supplier first.
24. Per payment method, captured payments only: count and mean amount (2 dp),
    most used first.
25. Employees hired per year.

## Part 3 — `HAVING` and the processing order (Day 21) · 12 problems

26. Customers with four or more orders.
27. Categories whose mean price is over 200.
28. Categories with at least two products priced over 100.
29. Orders whose goods value exceeds 1500, largest first.
30. Write the standard duplicate-finder for customer emails. How many rows
    does it return, and why can you be sure of that before running it?
31. Reviewed products whose **lowest** rating is 4 or more.
32. Shipping countries that more than one distinct customer has shipped to.
33. Predict the result of
    `SELECT count(*) FROM products HAVING count(*) > 100;` — then run it.
34. Departments where the gap between highest and lowest salary exceeds
    50000.
35. Per year, excluding cancelled orders: years with more than 10 orders.
36. Write out the logical order in which PostgreSQL processes `FROM`, `WHERE`,
    `GROUP BY`, `HAVING`, `SELECT`, `DISTINCT`, `ORDER BY` and `LIMIT`.
37. Using only the order from 36, explain both errors:
    (a) `SELECT customer_id FROM orders WHERE count(*) > 3 GROUP BY customer_id;`
    (b) `SELECT customer_id, count(*) AS n FROM orders GROUP BY customer_id HAVING n > 3;`

## Part 4 — Multi-key grouping, `FILTER`, pivots, `DISTINCT` (Day 22) · 12 problems

38. Orders per year and status, most frequent status first within each year.
39. In one row: total orders, delivered, lost (cancelled or returned) and in
    flight (pending, paid or shipped). Check that the parts add up.
40. Per salesperson (ignore self-service orders): orders, delivered orders and
    the percentage delivered (1 dp), best percentage first.
41. A pivot of customers with orders in 2025: their 2024 order count and 2025
    order count side by side.
42. Per order: the number of distinct products and the number of lines. Write a
    `HAVING` that would return any order listing the same product twice. How
    many rows come back, and which constraint guarantees it?
43. Per department, a salary-band pivot: under 50k, 50k up to 100k, 100k and
    over.
44. Products that appear in five or more **different** orders, with their
    distinct-order count and total units.
45. Per category: products and **distinct** suppliers.
46. Payments per method as a pivot with 2024 and 2025 columns (year of
    `paid_at`), plus a total column. Check the columns add up.
47. The percentage of customers with no phone number (1 dp).
48. A colleague writes `count(CASE WHEN status = 'delivered' THEN 1 ELSE 0 END)`
    to count delivered orders. Show what it returns next to the correct form,
    and explain.
49. The mean discount among discounted order lines only (3 dp), and how many
    lines are discounted.

## Part 5 — Collection and statistical aggregates (Day 23) · 12 problems

50. Per category: product names separated by ` | `, most expensive first.
51. Per department: employee full names, comma-separated, in hire-date order.
52. Customers who have shipped to more than one country, with the list of
    countries as an array. Predict the answer from the data dictionary before
    you run it.
53. Per category: the name of the cheapest product, using `array_agg`.
54. Per supplier: are all their products current, and is any of them out of
    stock?
55. Customers every one of whose orders was delivered.
56. The median and the mean of **captured** payment amounts (mean 2 dp).
    Which is the better "typical payment", and why?
57. The median signup date (it must be an actual signup date).
58. The most common payment method.
59. Sample and population standard deviation of product price (2 dp).
60. Median price per category, rounded to 2 dp, highest first.
61. Per rating: review count and a comma-separated list of the product ids
    reviewed at that rating, in numeric order.

## Part 6 — `GROUPING SETS`, `ROLLUP`, `CUBE` (Day 24) · 10 problems

62. Customers in Germany, France and India per country, with a grand total
    labelled `ALL` at the bottom.
63. Product count by `ROLLUP (category_id, is_discontinued)`. Predict the row
    count first.
64. From `CUBE (department, job_title)` on `employees`, keep only the
    department subtotals and the grand total, with headcount and payroll.
65. Payment counts per status and, separately, per method, plus a grand
    total — in one query.
66. Orders and total shipping per salesperson, labelling self-service orders
    `self-service` and the grand total `TOTAL`, busiest seller first.
67. Orders per year and quarter number (`EXTRACT(QUARTER …)`), with year
    subtotals and a grand total.
68. Per loyalty tier with a total row: mean customer age in whole years on
    2025-07-07 (1 dp), and how many customers that mean is based on.
    Point out the row that a reader could misinterpret.
69. Predict the output of `SELECT rating, count(*), GROUPING(rating) FROM
    reviews GROUP BY CUBE (rating);` — how many rows, and which has
    `GROUPING = 1`?
70. Write `ROLLUP (a, b, c)` and `CUBE (a, b)` as explicit `GROUPING SETS`.
71. A report uses `COALESCE(supplier_id::text, 'All suppliers')` to label a
    `ROLLUP (supplier_id)`. What's wrong, and what's the fix?

## Part 7 — Synthesis · 4 problems

72. One query, per category with a total row: product count, mean price
    (2 dp), median price (2 dp), out-of-stock count and the out-of-stock names.
73. Per year of `paid_at` with a total row: captured amount, refunded amount
    and net. Refunded must show `0`, not `NULL`, for years without refunds.
74. For customers with at least three orders: order count, first and last order
    date, days between them, and the average gap between consecutive orders in
    days (1 dp), most frequent buyers first.
75. For products with at least three reviews: review count, mean rating
    (2 dp), total helpful votes, and the helpful-vote-**weighted** mean rating
    (2 dp). Which product's weighted rating differs most from its plain mean,
    and what does that tell you?

---

## Solutions

### Part 1

**1.** `SELECT count(*) FROM reviews;` → 36

**2.**
```sql
SELECT count(*)                      AS customers,
       count(birth_date)             AS with_birth_date,
       count(*) - count(birth_date)  AS missing
FROM   customers;
```
→ `24 | 22 | 2`.

**3.** `SELECT count(DISTINCT customer_id) FROM orders;` → 20. (24 customers,
4 of whom never ordered.)

**4.**
```sql
SELECT min(price), max(price), round(avg(price), 2)
FROM   products;
```
→ `29.99 | 1899.00 | 325.22`.

**5.**
```sql
SELECT round(avg(commission_pct), 4)                AS among_commissioned,
       round(avg(COALESCE(commission_pct, 0)), 4)   AS across_all
FROM   employees;
```
→ `0.0350 | 0.0146`. `avg` skips `NULL`s, so the first divides by the 5
commissioned employees; the `COALESCE` turns the 7 `NULL`s into zeros so the
second divides by 12. Both are legitimate; they answer different questions.

**6.** `SELECT sum(amount) FROM payments WHERE method = 'crypto';` → `␀`. No
rows match, and `sum` over an empty set is `NULL`, not 0.

**7.** `SELECT COALESCE(sum(amount), 0) FROM payments WHERE method = 'crypto';`
→ `0`.

**8.**
```sql
SELECT min(signup_date), max(signup_date),
       max(signup_date) - min(signup_date) AS days
FROM   customers;
```
→ `2022-08-17 | 2025-04-05 | 962`.

**9.**
```sql
SELECT round(sum(quantity * unit_price * (1 - discount_pct)), 2)
FROM   order_items;
```
→ 36485.95.

**10.** `SELECT count(DISTINCT loyalty_tier) FROM customers;` → 4.
`SELECT DISTINCT loyalty_tier` returns **5** rows. `count(DISTINCT …)` is an
aggregate and skips `NULL`; `DISTINCT` treats `NULL` as a value.

**11.**
```sql
SELECT sum(stock_quantity)
FROM   products
WHERE  stock_quantity > 0 AND NOT is_discontinued;
```
→ 1145. (The same as the whole-table total: every discontinued product
already has zero stock.)

**12.** `SELECT min(last_name), max(last_name) FROM employees;` →
`Becker | Zahra`.

### Part 2

**13.**
```sql
SELECT country, count(*)
FROM   customers
GROUP  BY country
ORDER  BY count(*) DESC, country
LIMIT  5;
```
→ Germany 4, France 2, India 2, Brazil 1, Canada 1. Without the `country`
tie-breaker, which 1-customer countries appear is arbitrary.

**14.**
```sql
SELECT department, count(*), sum(salary), round(avg(salary), 2)
FROM   employees
GROUP  BY department
ORDER  BY sum(salary) DESC;
```
→ Sales, Management, Support, Warehouse.

**15.**
```sql
SELECT date_trunc('month', order_date)::date AS month, count(*)
FROM   orders
WHERE  order_date >= '2024-01-01' AND order_date < '2024-07-01'
GROUP  BY 1
ORDER  BY 1;
```
→ 6 rows: 4, 4, 5, 5, 4, 4. The half-open range (Day 10) is the safe habit.

**16.**
```sql
SELECT loyalty_tier, count(*)
FROM   customers
GROUP  BY loyalty_tier
ORDER  BY count(*) DESC, loyalty_tier;
```
→ bronze 7, silver 6, gold 5, `␀` 4, platinum 2. `NULL` is its own group
(Day 20); ordering by the count places it by its size, not at an end.

**17.**
```sql
SELECT order_id, count(*) AS lines, sum(quantity) AS units
FROM   order_items
GROUP  BY order_id
ORDER  BY lines DESC, order_id
LIMIT  5;
```
→ orders 30 and 38 (4 lines each), 3 and 13 (3 each), then 1 (2 lines,
3 units).

**18.**
```sql
SELECT product_id, count(*) AS reviews, round(avg(rating), 2) AS avg_rating
FROM   reviews
GROUP  BY product_id
ORDER  BY avg_rating DESC, reviews DESC, product_id;
```
→ 17 rows, starting product 19 (`2 | 5.00`), 13 and 15 (`1 | 5.00`), then 4
(`3 | 4.67`). A 5.00 from one review is weaker evidence than a 4.67 from three;
Problem 75 returns to that.

**19.**
```sql
SELECT EXTRACT(DOW FROM order_date)::int AS dow,
       to_char(order_date, 'Dy')         AS day,
       count(*)
FROM   orders
GROUP  BY 1, 2
ORDER  BY 1;
```
→ 6 rows, Sun 8 … Fri 12. There's no Saturday row at all — no order was placed
on a Saturday, and `GROUP BY` never invents groups. `DOW` numbers Sunday 0
(Day 15).

**20.**
```sql
SELECT CASE WHEN price < 50   THEN 'under 50'
            WHEN price < 250  THEN '50-249'
            WHEN price < 1000 THEN '250-999'
            ELSE '1000+'
       END AS band,
       count(*)
FROM   products
GROUP  BY 1
ORDER  BY min(price);
```
→ under 50: 6, 50–249: 11, 250–999: 6, 1000+: 2. Ordering by `min(price)` puts
bands in price order without a second `CASE`; alphabetical order would put
`1000+` first.

**21.**
```sql
SELECT shipping_cost = 0 AS free_shipping, count(*)
FROM   orders
GROUP  BY 1;
```
→ `f | 50`, `t | 10`. You can group by a boolean expression.

**22.**
```sql
SELECT customer_id, min(order_date) AS first_order, max(order_date) AS last_order
FROM   orders
GROUP  BY customer_id
ORDER  BY first_order
LIMIT  5;
```
→ customers 6, 3, 1, 10, 2.

**23.**
```sql
SELECT supplier_id, count(*), sum(stock_quantity)
FROM   products
GROUP  BY supplier_id
ORDER  BY supplier_id NULLS FIRST;
```
→ 7 rows, `␀ | 1 | 0` first.

**24.**
```sql
SELECT method, count(*), round(avg(amount), 2)
FROM   payments
WHERE  status = 'captured'
GROUP  BY method
ORDER  BY count(*) DESC;
```
→ card 35 (739.52), paypal 9, bank_transfer 5, gift_card 3, cash_on_delivery 2.

**25.**
```sql
SELECT EXTRACT(YEAR FROM hire_date)::int AS yr, count(*)
FROM   employees
GROUP  BY 1
ORDER  BY 1;
```
→ 8 rows, 2016 to 2023.

### Part 3

**26.**
```sql
SELECT customer_id, count(*)
FROM   orders
GROUP  BY customer_id
HAVING count(*) >= 4
ORDER  BY count(*) DESC, customer_id;
```
→ 6 rows: 3 (7), 1 (6), 6 (6), 5, 10, 19 (4 each).

**27.**
```sql
SELECT category_id, round(avg(price), 2)
FROM   products
GROUP  BY category_id
HAVING avg(price) > 200
ORDER  BY 2 DESC;
```
→ categories 3, 4, 7, 1.

**28.**
```sql
SELECT category_id, count(*)
FROM   products
WHERE  price > 100
GROUP  BY category_id
HAVING count(*) >= 2
ORDER  BY category_id;
```
→ categories 1, 3, 4, 7 with 3 each. `WHERE` filters the rows, `HAVING`
filters the groups those rows form.

**29.**
```sql
SELECT order_id,
       round(sum(quantity * unit_price * (1 - discount_pct)), 2) AS goods
FROM   order_items
GROUP  BY order_id
HAVING sum(quantity * unit_price * (1 - discount_pct)) > 1500
ORDER  BY goods DESC;
```
→ 6 rows: 41, 25, 13, 56, 2, 34. The expression is repeated in `HAVING`
because `HAVING` can't see the `goods` alias.

**30.**
```sql
SELECT email, count(*)
FROM   customers
GROUP  BY email
HAVING count(*) > 1;
```
→ 0 rows — guaranteed by the `UNIQUE` constraint on `customers.email`
(`\d customers` shows it).

**31.**
```sql
SELECT product_id, count(*)
FROM   reviews
GROUP  BY product_id
HAVING min(rating) >= 4
ORDER  BY product_id;
```
→ 10 products: 2, 4, 8, 9, 11, 13, 15, 19, 20, 21. "Every rating is ≥ 4" is
the same as "the lowest rating is ≥ 4". `HAVING bool_and(rating >= 4)` also
works.

**32.**
```sql
SELECT shipping_country, count(*)
FROM   orders
GROUP  BY shipping_country
HAVING count(DISTINCT customer_id) > 1
ORDER  BY 2 DESC, 1;
```
→ Germany (9 orders) and France (2). Every other country's orders all come
from one customer.

**33.** → **zero rows**, not a row containing 25 and not an error. With no
`GROUP BY`, the whole table is one group; `HAVING` rejects that group, so
nothing is returned.

**34.**
```sql
SELECT department
FROM   employees
GROUP  BY department
HAVING max(salary) - min(salary) > 50000;
```
→ Sales only (98000 − 41000 = 57000).

**35.**
```sql
SELECT EXTRACT(YEAR FROM order_date)::int AS yr, count(*)
FROM   orders
WHERE  status <> 'cancelled'
GROUP  BY 1
HAVING count(*) > 10;
```
→ 1 row: `2024 | 49`.

**36.** `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` →
`ORDER BY` → `LIMIT`.

**37.**
(a) `WHERE` runs at step 2, before `GROUP BY` has formed any groups — there is
nothing for `count(*)` to count yet. Error:
`aggregate functions are not allowed in WHERE`. Move the condition to `HAVING`.
(b) `HAVING` runs at step 4; the alias `n` is created by `SELECT` at step 5, so
it doesn't exist yet: `column "n" does not exist`. Repeat the aggregate:
`HAVING count(*) > 3`.

### Part 4

**38.**
```sql
SELECT EXTRACT(YEAR FROM order_date)::int AS yr, status, count(*)
FROM   orders
GROUP  BY 1, 2
ORDER  BY 1, 3 DESC;
```
→ 8 rows: 4 statuses in 2024, 4 in 2025.

**39.**
```sql
SELECT count(*)                                                        AS total,
       count(*) FILTER (WHERE status = 'delivered')                    AS delivered,
       count(*) FILTER (WHERE status IN ('cancelled', 'returned'))     AS lost,
       count(*) FILTER (WHERE status IN ('pending', 'paid', 'shipped')) AS in_flight
FROM   orders;
```
→ `60 | 47 | 5 | 8`, and 47 + 5 + 8 = 60 ✓. If they didn't add up, a status
would be missing from your lists.

**40.**
```sql
SELECT employee_id,
       count(*)                                     AS orders,
       count(*) FILTER (WHERE status = 'delivered') AS delivered,
       round(100.0 * count(*) FILTER (WHERE status = 'delivered') / count(*), 1)
                                                    AS pct_delivered
FROM   orders
WHERE  employee_id IS NOT NULL
GROUP  BY employee_id
ORDER  BY pct_delivered DESC, employee_id;
```
→ 6 (88.2), 12 (80.0), 5 (75.0), 7 (72.7). `100.0` not `100` — Day 14's
integer division trap. No `NULLIF` is needed: `count(*)` is never 0 inside a
group.

**41.**
```sql
SELECT customer_id,
       count(*) FILTER (WHERE EXTRACT(YEAR FROM order_date) = 2024) AS y2024,
       count(*) FILTER (WHERE EXTRACT(YEAR FROM order_date) = 2025) AS y2025
FROM   orders
GROUP  BY customer_id
HAVING count(*) FILTER (WHERE EXTRACT(YEAR FROM order_date) = 2025) > 0
ORDER  BY customer_id;
```
→ 8 customers: 1, 3, 5, 6, 16, 20, 21, 24. Customers 21 and 24 are new in 2025
(`0 | 1`).

**42.**
```sql
SELECT order_id,
       count(DISTINCT product_id) AS distinct_products,
       count(*)                   AS lines
FROM   order_items
GROUP  BY order_id
HAVING count(DISTINCT product_id) <> count(*);
```
→ **0 rows**. `order_items` has `UNIQUE (order_id, product_id)`, so a product
can't appear twice in one order. This `HAVING` is the general way to check
that kind of rule on a table that *doesn't* have the constraint.

**43.**
```sql
SELECT department,
       count(*) FILTER (WHERE salary < 50000)                      AS under_50k,
       count(*) FILTER (WHERE salary >= 50000 AND salary < 100000) AS "50k_100k",
       count(*) FILTER (WHERE salary >= 100000)                    AS over_100k
FROM   employees
GROUP  BY department
ORDER  BY department;
```
→ Management `0 | 0 | 1`, Sales `1 | 4 | 0`, Support `2 | 1 | 0`, Warehouse
`2 | 1 | 0`. The half-open middle band avoids both gaps and double counting.
The column alias needs double quotes because it starts with a digit (Day 4).

**44.**
```sql
SELECT product_id, count(DISTINCT order_id) AS orders, sum(quantity) AS units
FROM   order_items
GROUP  BY product_id
HAVING count(DISTINCT order_id) >= 5
ORDER  BY orders DESC, product_id;
```
→ 11 products, led by product 7 (9 orders, 13 units). Because of the unique
constraint, `count(*)` would give the same number here — but `DISTINCT` states
the intent.

**45.**
```sql
SELECT category_id, count(*) AS products, count(DISTINCT supplier_id) AS suppliers
FROM   products
GROUP  BY category_id
ORDER  BY category_id;
```
→ category 1 has 3 suppliers, category 3 has 2, the rest 1. Category 10 has
5 products but `count(DISTINCT supplier_id)` = 1: the webcam's `NULL` supplier
isn't counted.

**46.**
```sql
SELECT method,
       count(*) FILTER (WHERE EXTRACT(YEAR FROM paid_at) = 2024) AS y2024,
       count(*) FILTER (WHERE EXTRACT(YEAR FROM paid_at) = 2025) AS y2025,
       count(*)                                                 AS total
FROM   payments
GROUP  BY method
ORDER  BY total DESC;
```
→ card `34 | 3 | 37` … Each row adds up.

**47.**
```sql
SELECT round(100.0 * count(*) FILTER (WHERE phone IS NULL) / count(*), 1) AS pct_no_phone
FROM   customers;
```
→ 20.8.

**48.**
```sql
SELECT count(CASE WHEN status = 'delivered' THEN 1 ELSE 0 END) AS wrong,
       count(CASE WHEN status = 'delivered' THEN 1 END)        AS right
FROM   orders;
```
→ `60 | 47`. `count(x)` counts non-`NULL` values, and `0` is not `NULL`, so the
`ELSE 0` version counts every row. Use `sum(... ELSE 0 END)`, drop the `ELSE`,
or use `FILTER`.

**49.**
```sql
SELECT round(avg(discount_pct) FILTER (WHERE discount_pct > 0), 3) AS avg_nonzero_discount,
       count(*) FILTER (WHERE discount_pct > 0)                    AS discounted_lines
FROM   order_items;
```
→ `0.072 | 9`.

### Part 5

**50.**
```sql
SELECT category_id, string_agg(product_name, ' | ' ORDER BY price DESC)
FROM   products
GROUP  BY category_id
ORDER  BY category_id;
```
→ 7 rows; category 3 is `Laptop Pro 14 | Laptop Air 13 | Budget Laptop 15`.

**51.**
```sql
SELECT department,
       string_agg(first_name || ' ' || last_name, ', ' ORDER BY hire_date)
FROM   employees
GROUP  BY department
ORDER  BY department;
```
→ Sales: `Marcus Webb, Tom Becker, Lucia Moretti, Omar Haddad, Liam O'Brien`.

**52.**
```sql
SELECT customer_id, array_agg(DISTINCT shipping_country)
FROM   orders
GROUP  BY customer_id
HAVING count(DISTINCT shipping_country) > 1;
```
→ **0 rows**: every customer ships to one country. (Customer 7 lives in France
with no city recorded and shipped to Lyon — still one country.) An empty result
is a legitimate answer; predicting it is the skill.

**53.**
```sql
SELECT category_id,
       (array_agg(product_name ORDER BY price))[1] AS cheapest
FROM   products
GROUP  BY category_id
ORDER  BY category_id;
```
→ 7 rows: Bluetooth Speaker, Budget Laptop 15, Old Phone 2020, Chef Knife,
Bookshelf, SQL Performance Explained, Wireless Mouse. On a price tie, which
name wins is arbitrary — add a second sort key inside the aggregate if it
matters.

**54.**
```sql
SELECT supplier_id,
       bool_and(NOT is_discontinued) AS all_current,
       bool_or(stock_quantity = 0)   AS any_out
FROM   products
GROUP  BY supplier_id
ORDER  BY supplier_id;
```
→ 7 rows. Supplier 2: `f | t` (the old phone); supplier 5: `t | t` (the
bookshelf); the `NULL` supplier: `f | t`.

**55.**
```sql
SELECT customer_id
FROM   orders
GROUP  BY customer_id
HAVING bool_and(status = 'delivered')
ORDER  BY customer_id;
```
→ 8 customers: 2, 7, 8, 9, 12, 17, 19, 21.

**56.**
```sql
SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY amount) AS median,
       round(avg(amount), 2)                               AS mean
FROM   payments
WHERE  status = 'captured';
```
→ median 343.24, mean 635.67. The **median** is the typical payment: a handful
of laptop orders over 2000 drag the mean up to nearly twice the middle value.

**57.**
```sql
SELECT percentile_disc(0.5) WITHIN GROUP (ORDER BY signup_date)
FROM   customers;
```
→ 2023-10-11. `percentile_disc` returns a real value from the data;
`percentile_cont` doesn't even accept a `date`.

**58.** `SELECT mode() WITHIN GROUP (ORDER BY method) FROM payments;` → card.

**59.**
```sql
SELECT round(stddev(price), 2), round(stddev_pop(price), 2)
FROM   products;
```
→ `443.78 | 434.82`. Sample divides by n − 1, population by n.

**60.**
```sql
SELECT category_id,
       round((percentile_cont(0.5) WITHIN GROUP (ORDER BY price))::numeric, 2) AS median
FROM   products
GROUP  BY category_id
ORDER  BY median DESC;
```
→ 3 (1099.00), 4 (699.00), 7 (249.00), 1 (224.00), 6, 10, 9. The `::numeric`
cast is required — `percentile_cont` returns `double precision`, and the
two-argument `round` only accepts `numeric`.

**61.**
```sql
SELECT rating, count(*),
       string_agg(product_id::text, ',' ORDER BY product_id)
FROM   reviews
GROUP  BY rating
ORDER  BY rating;
```
→ 4 rows (no one gave a 1). Rating 2: `3 | 3,7,14`.

### Part 6

**62.**
```sql
SELECT CASE WHEN GROUPING(country) = 1 THEN 'ALL' ELSE country END AS country,
       count(*)
FROM   customers
WHERE  country IN ('Germany', 'France', 'India')
GROUP  BY ROLLUP (country)
ORDER  BY GROUPING(country), country;
```
→ France 2, Germany 4, India 2, ALL 8.

**63.**
```sql
SELECT category_id, is_discontinued, count(*)
FROM   products
GROUP  BY ROLLUP (category_id, is_discontinued)
ORDER  BY 1, 2;
```
→ **17 rows** = 9 (category, discontinued) pairs + 7 categories + 1 total.
(Categories 4 and 10 each have one discontinued product, giving 2 pairs each.)

**64.**
```sql
SELECT department, job_title, count(*), sum(salary)
FROM   employees
GROUP  BY CUBE (department, job_title)
HAVING GROUPING(department, job_title) IN (1, 3)
ORDER  BY 1;
```
→ 5 rows: four department subtotals and the total (`12 | 798500.00`). Bit
mask 1 = job title rolled up; 3 = both rolled up. (A plain `ROLLUP (department)`
gives the same rows more cheaply — `CUBE` here was the exercise, not the best
tool.)

**65.**
```sql
SELECT status, method, count(*)
FROM   payments
GROUP  BY GROUPING SETS ((status), (method), ())
ORDER  BY GROUPING(status), status, method;
```
→ 8 rows: 2 status groups, 5 method groups, 1 total (56).

**66.**
```sql
SELECT CASE WHEN GROUPING(employee_id) = 1 THEN 'TOTAL'
            WHEN employee_id IS NULL        THEN 'self-service'
            ELSE employee_id::text
       END                 AS seller,
       count(*),
       sum(shipping_cost)
FROM   orders
GROUP  BY ROLLUP (employee_id)
ORDER  BY GROUPING(employee_id), count(*) DESC;
```
→ 6, 5, 7, 12, self-service, TOTAL (`60 | 354.36`).

**67.**
```sql
SELECT EXTRACT(YEAR FROM order_date)::int    AS yr,
       EXTRACT(QUARTER FROM order_date)::int AS q,
       count(*)
FROM   orders
GROUP  BY ROLLUP (1, 2)
ORDER  BY 1, 2;
```
→ 10 rows: 4 quarters of 2024 (13 each), a 2024 subtotal (52), 3 quarters of
2025, a 2025 subtotal (8), total 60. The order matters: `ROLLUP (2, 1)` would
give quarter-number subtotals that merge Q1 2024 with Q1 2025.

**68.**
```sql
SELECT loyalty_tier,
       round(avg(EXTRACT(YEAR FROM age(DATE '2025-07-07', birth_date))), 1) AS avg_age,
       count(birth_date)
FROM   customers
GROUP  BY ROLLUP (loyalty_tier)
ORDER  BY GROUPING(loyalty_tier), loyalty_tier NULLS LAST;
```
```
 loyalty_tier | avg_age | count
--------------+---------+-------
 bronze       |    27.4 |     5
 gold         |    37.8 |     5
 platinum     |    43.0 |     2
 silver       |    35.0 |     6
 ␀            |    34.0 |     4
 ␀            |    34.5 |    22
(6 rows)
```
The misreadable row is the fifth — customers with **no** tier — which looks
exactly like the total below it. Label it with `GROUPING()`. Also notice the
means are based on 22 people, not 24: two customers have no birth date, and
`avg` skipped them silently (Day 19). `count(birth_date)` makes that visible.

**69.** → **5 rows**. `CUBE` of one column is `GROUPING SETS ((rating), ())`:
four ratings with `GROUPING = 0`, plus one grand total (`␀ | 36`) with
`GROUPING = 1`. With no `ORDER BY`, the rows come back in whatever order the
planner produces.

**70.**
```sql
ROLLUP (a, b, c) = GROUPING SETS ((a, b, c), (a, b), (a), ())
CUBE (a, b)      = GROUPING SETS ((a, b), (a), (b), ())
```

**71.** Product 25 has **no** supplier, so its group's `supplier_id` is a real
`NULL`. `COALESCE` labels that group `All suppliers` too, so the report shows
two "All suppliers" rows — one with 1 product and one with 25. Fix:
```sql
CASE WHEN GROUPING(supplier_id) = 1 THEN 'All suppliers'
     WHEN supplier_id IS NULL        THEN '(no supplier)'
     ELSE supplier_id::text
END
```
with the `GROUPING()` test first.

### Part 7

**72.**
```sql
SELECT category_id,
       count(*)                                                                 AS products,
       round(avg(price), 2)                                                     AS mean,
       round((percentile_cont(0.5) WITHIN GROUP (ORDER BY price))::numeric, 2)  AS median,
       count(*) FILTER (WHERE stock_quantity = 0)                               AS out_of_stock,
       string_agg(product_name, ', ' ORDER BY product_name)
         FILTER (WHERE stock_quantity = 0)                                      AS oos_names
FROM   products
GROUP  BY ROLLUP (category_id)
ORDER  BY GROUPING(category_id), category_id;
```
→ 8 rows; the total row is
`25 | 325.22 | 129.99 | 4 | Bookshelf, Budget Laptop 15, Old Phone 2020, Webcam HD`.
`category_id` has no `NULL`s in the data, so the one `␀` row can only be the
total — but a label via `GROUPING()` would still be kinder to the reader.

**73.**
```sql
SELECT EXTRACT(YEAR FROM paid_at)::int AS yr,
       sum(amount) FILTER (WHERE status = 'captured') AS captured,
       COALESCE(sum(amount) FILTER (WHERE status = 'refunded'), 0) AS refunded,
       sum(amount) FILTER (WHERE status = 'captured')
         - COALESCE(sum(amount) FILTER (WHERE status = 'refunded'), 0) AS net
FROM   payments
GROUP  BY ROLLUP (1)
ORDER  BY 1;
```
```
  yr  | captured | refunded |   net
------+----------+----------+----------
 2024 | 30826.95 |   710.74 | 30116.21
 2025 |  3499.43 |        0 |  3499.43
    ␀ | 34326.38 |   710.74 | 33615.64
(3 rows)
```
Without the `COALESCE`, 2025's net would be `NULL` — a whole year's revenue
erased by one empty sum.

**74.**
```sql
SELECT customer_id,
       count(*)                          AS orders,
       min(order_date)                   AS first,
       max(order_date)                   AS last,
       max(order_date) - min(order_date) AS span_days,
       round((max(order_date) - min(order_date))::numeric / NULLIF(count(*) - 1, 0), 1)
                                         AS avg_gap_days
FROM   orders
GROUP  BY customer_id
HAVING count(*) >= 3
ORDER  BY avg_gap_days;
```
→ 12 rows, led by customer 19 (4 orders over 247 days, one every 82.3 days).

The key insight: with *n* orders there are *n* − 1 gaps between them, and the
gaps sum to (last − first). So the average gap is `span / (n − 1)` — no need to
look at the individual gaps. The `::numeric` avoids integer division; the
`NULLIF` guards `n = 1` if someone lowers the threshold.

**75.**
```sql
SELECT product_id,
       count(*)               AS reviews,
       round(avg(rating), 2)  AS avg_rating,
       sum(helpful_votes)     AS votes,
       round(sum(rating * helpful_votes)::numeric / sum(helpful_votes), 2) AS vote_weighted
FROM   reviews
GROUP  BY product_id
HAVING count(*) >= 3
ORDER  BY product_id;
```
```
 product_id | reviews | avg_rating | votes | vote_weighted
------------+---------+------------+-------+---------------
          1 |       4 |       4.25 |    96 |          4.63
          2 |       3 |       4.33 |    33 |          4.45
          4 |       3 |       4.67 |    89 |          4.76
          7 |       3 |       3.67 |    89 |          3.33
(4 rows)
```
Product **7** (the mouse) moves most, and it moves **down** — from 3.67 to
3.33. Its most-upvoted review (47 votes) is the two-star "Died after 3
months". Other shoppers found the negative review the most useful, which is a
stronger signal than the raw average. Product 1 moves up for the opposite
reason. Weighted means are how serious review systems rank.

---

## Scoring

| Part | Topic | Max |
|---|---|---|
| 1 | Aggregates and `NULL` | 12 |
| 2 | `GROUP BY` | 13 |
| 3 | `HAVING` and processing order | 12 |
| 4 | `FILTER`, pivots, `DISTINCT` | 12 |
| 5 | Collection and statistical aggregates | 12 |
| 6 | Grouping sets | 10 |
| 7 | Synthesis | 4 |
| | **Total** | **75** |

**My score: _____ / 75**

| Score | Verdict |
|---|---|
| 68–75 | Excellent. Phase 4 will feel like a natural extension. |
| 53–67 | Pass. Redo what you missed, then Day 26. |
| 40–52 | Repeat the days behind your two weakest parts, then retake those parts. |
| < 40 | Repeat Days 19–24. Joins multiply rows before you aggregate them; a shaky grasp of aggregation becomes wrong numbers in Phase 4. |

**Special rule: below 8/12 on Part 3 means repeat Day 21**, whatever your total.
The logical processing order is the model you'll use to debug every join,
subquery and window function for the rest of the program.

### Diagnostic

| Weak part | Re-read |
|---|---|
| 1 | Day 19, Parts 2–5 |
| 2 | Day 20, Parts 2–5 |
| 3 | **Day 21**, Part 3 |
| 4 | Day 22 |
| 5 | Day 23, Parts 4–5 |
| 6 | Day 24, Parts 2–4 |
| 7 | Whichever day each missed piece came from |

Record in `mistakes.md` every problem you got wrong, as one line each: what you
thought, what was true.

---

## Phase 3 retrospective

### The ten rules you should now hold without thinking

1. An aggregate turns N rows into one; `GROUP BY` turns them into one per group.
2. `count(*)` counts rows; `count(col)` counts non-`NULL` values.
3. Every aggregate except `count(*)` **skips `NULL`s** — so `avg` divides by
   the non-`NULL` count.
4. `sum` over zero rows is `NULL`. Wrap displayed totals in `COALESCE`.
5. Every non-aggregated `SELECT` column must be in `GROUP BY`. Never add one
   just to silence the error.
6. `GROUP BY` never invents groups; missing months and zero counts are invisible.
7. `WHERE` filters rows before grouping; `HAVING` filters groups after.
8. `FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT`.
9. Put `ORDER BY` **inside** `string_agg` and `array_agg`.
10. `sum` and `count` are additive; `avg`, `count(DISTINCT)` and medians are
    not — and in a subtotal report, `GROUPING()` is how you tell a real `NULL`
    from a rolled-up one.

If any of those needs a moment's thought, find its day and re-read that part
today.

---

## Where you are

You can now take any single table and summarise it any way a business asks:
totals, averages, medians, distributions, pivots, lists, subtotal reports —
and you know which of those numbers can be trusted and which silently skip
`NULL`s.

**What you can't do yet** is combine tables. "Revenue per customer *name*",
"orders that were never paid", "products by category *name*" — every one of
those needs information from two tables at once. Nine problems in this
checkpoint came close to that wall. Phase 4 knocks it down.

---

## What's next

**Phase 4 — Joins & Set Operations (Days 26–35).**

**Day 26 — Keys and relationships.** Before writing a single join you'll learn
to *read* a schema: what primary and foreign keys are, the three kinds of
relationship (one-to-one, one-to-many, many-to-many), and how to see from
`\d` which column in one table points at which row in another. It is the map
you'll navigate by for the rest of the program.
