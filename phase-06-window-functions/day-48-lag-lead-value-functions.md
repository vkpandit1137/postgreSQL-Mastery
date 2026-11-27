# Day 48 — Window Functions, Part 3: `LAG`, `LEAD` and Value Functions

> **Phase** 6 · Window Functions
> **Level** Confident Beginner
> **Time** 90–120 minutes
> **Prerequisites** Days 01–47
> **New concepts** `lag()` / `lead()` · offset and default arguments · the default's type must match · period-over-period change (month-over-month, year-over-year) · why missing periods break `lag` (and how gap filling fixes it) · why `WHERE` before `lag` breaks look-backs · `first_value()` · `last_value()` and its default-frame trap · the reverse-order workaround · `nth_value()` · `IGNORE NULLS` (not in PostgreSQL) · `lag` vs a self join on row numbers

---

## Why this matters

Some questions compare a row with **its neighbour**:

- "How many days since this customer's previous order?"
- "Revenue this month vs last month: up or down, by how much?"
- "Did the customer buy an accessory in the order **right after** buying a laptop?"
- "Was this payment a repeat of the one just before it?"

Until now, "the previous row" meant a correlated subquery (`max(order_date) … WHERE
order_date < o.order_date`, Day 45 #69), a `LATERAL … OFFSET 1` (Day 45 #61) or a
self join on row numbers. All three work; all three are clumsy.

`lag()` reads a value from the row **before** the current one in the window's order,
and `lead()` from the row **after**. `first_value()` reads from the first row of the
window. They're the functions behind almost every "trend", "change" or "sequence"
question, and interviewers love them.

---

## Part 1 — `lag` and `lead`

```sql
SELECT order_id, order_date,
       lag(order_date)  OVER (ORDER BY order_date) AS previous_order,
       lead(order_date) OVER (ORDER BY order_date) AS next_order
FROM orders WHERE customer_id = 3 ORDER BY order_date;
```

```
 order_id | order_date | previous_order | next_order
----------+------------+----------------+------------
        2 | 2024-01-12 | ␀              | 2024-03-18
       12 | 2024-03-18 | 2024-01-12     | 2024-05-19
       21 | 2024-05-19 | 2024-03-18     | 2024-07-29
       31 | 2024-07-29 | 2024-05-19     | 2024-10-10
       41 | 2024-10-10 | 2024-07-29     | 2024-12-05
       49 | 2024-12-05 | 2024-10-10     | 2025-06-02
       58 | 2025-06-02 | 2024-12-05     | ␀
(7 rows)
```

**What happened.** The window's `ORDER BY order_date` lines the rows up. For each row,
`lag(order_date)` reaches **one row back** and returns that row's `order_date`;
`lead` reaches one row forward. The first row has nothing before it and the last
has nothing after, so those get `NULL`.

From the docs, `lag(value [, offset [, default]])` *"returns value evaluated at the
row that is offset rows before the current row within the partition; if there is no
such row, instead returns default … If omitted, offset defaults to 1 and default to
`NULL`."* `lead` is the same, looking forward.

### With `PARTITION BY`: per customer

```sql
SELECT order_id, order_date,
       order_date - lag(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS days_since_previous
FROM orders WHERE customer_id IN (3, 20) ORDER BY customer_id, order_date;
```

```
 order_id | order_date | days_since_previous
----------+------------+---------------------
        2 | 2024-01-12 |                   ␀
       12 | 2024-03-18 |                  66
       21 | 2024-05-19 |                  62
       31 | 2024-07-29 |                  71
       41 | 2024-10-10 |                  73
       49 | 2024-12-05 |                  56
       58 | 2025-06-02 |                 179
       25 | 2024-06-16 |                   ␀
       42 | 2024-10-17 |                 123
       57 | 2025-05-14 |                 209
(10 rows)
```

Day 45 #69 gave the same numbers with a correlated `max()` subquery. `PARTITION BY
customer_id` stops the look-back at a customer boundary: Fatima's first order (25)
gets `NULL`, not a comparison with Emily's last order.

### Offset and default

```sql
SELECT order_id, order_date,
       lag(order_id, 2)      OVER (ORDER BY order_date) AS two_back,
       lag(order_id, 1, 0)   OVER (ORDER BY order_date) AS prev_or_zero,
       lead(order_id, 1, -1) OVER (ORDER BY order_date) AS next_or_minus1
FROM orders WHERE customer_id = 3 ORDER BY order_date;
```

```
 order_id | order_date | two_back | prev_or_zero | next_or_minus1
----------+------------+----------+--------------+----------------
        2 | 2024-01-12 |        ␀ |            0 |             12
       12 | 2024-03-18 |        ␀ |            2 |             21
       21 | 2024-05-19 |        2 |           12 |             31
       31 | 2024-07-29 |       12 |           21 |             41
       41 | 2024-10-10 |       21 |           31 |             49
       49 | 2024-12-05 |       31 |           41 |             58
       58 | 2025-06-02 |       41 |           49 |             -1
(7 rows)
```

The default must have a **compatible type**:

```sql
SELECT lag(order_date, 1, 0) OVER (ORDER BY order_date) FROM orders;
```

```
ERROR:  function lag(date, integer, integer) does not exist
LINE 1: SELECT lag(order_date, 1, 0) OVER (ORDER BY order_date) FROM...
               ^
HINT:  No function matches the given name and argument types. You might need to add explicit type casts.
```

A `date` column can't default to the `integer` 0. Use `lag(order_date, 1, DATE
'1900-01-01')`, or leave the default out and handle the `NULL` with `COALESCE`
(Day 17).

---

## Part 2 — Period-over-period change

The most common business use: **this period vs the previous one**.

```sql
WITH m AS (
    SELECT date_trunc('month', o.order_date)::date AS month,
           sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
    GROUP BY 1
),
c AS (
    SELECT to_char(month, 'YYYY-MM') AS month, round(goods, 2) AS goods,
           round(lag(goods) OVER (ORDER BY month), 2) AS prev_month,
           round(100 * (goods - lag(goods) OVER (ORDER BY month)) / lag(goods) OVER (ORDER BY month), 1) AS pct_change
    FROM m
)
SELECT * FROM c WHERE month >= '2024-11' ORDER BY month;
```

```
  month  |  goods  | prev_month | pct_change
---------+---------+------------+------------
 2024-11 | 2984.16 |    4284.08 |      -30.3
 2024-12 | 1071.42 |    2984.16 |      -64.1
 2025-01 |  139.98 |    1071.42 |      -86.9
 2025-02 |  129.99 |     139.98 |       -7.1
 2025-04 | 1999.00 |     129.99 |     1437.8
 2025-05 | 1198.00 |    1999.00 |      -40.1
 2025-06 |  308.99 |    1198.00 |      -74.2
 2025-07 |  109.98 |     308.99 |      -64.4
(8 rows)
```

Percentage change = (this − previous) / previous × 100. Two things in this query
need attention.

### ⚠️ Trap 1: filtering **before** the window removes the rows `lag` needs

The filter `month >= '2024-11'` is in the **outer** query, after `lag` has run.
Put it inside `m` or in the same `SELECT` (in `WHERE`) and it runs **first**
(Day 46's order). November's `lag` then finds no October and returns `NULL`. For
year-over-year it's worse:

```sql
WITH months AS (
    SELECT g::date AS month FROM generate_series(DATE '2024-01-01', DATE '2025-07-01', interval '1 month') AS g
),
m AS (
    SELECT date_trunc('month', order_date)::date AS month, count(*) AS orders FROM orders GROUP BY 1
),
filled AS (SELECT mo.month, COALESCE(m.orders, 0) AS orders FROM months mo LEFT JOIN m ON m.month = mo.month)
SELECT to_char(month, 'YYYY-MM') AS month, orders, lag(orders, 12) OVER (ORDER BY month) AS same_month_last_year
FROM filled WHERE month >= '2025-01-01' ORDER BY month;
```

```
  month  | orders | same_month_last_year
---------+--------+----------------------
 2025-01 |      1 |                    ␀
 2025-02 |      1 |                    ␀
 2025-03 |      0 |                    ␀
 2025-04 |      2 |                    ␀
 2025-05 |      1 |                    ␀
 2025-06 |      2 |                    ␀
 2025-07 |      1 |                    ␀
(7 rows)
```

All `NULL`. `WHERE` removed every 2024 row **before** `lag(orders, 12)` could look
back to it. Compute the window in a CTE and filter **outside**:

```sql
WITH months AS (
    SELECT g::date AS month FROM generate_series(DATE '2024-01-01', DATE '2025-07-01', interval '1 month') AS g
),
m AS (SELECT date_trunc('month', order_date)::date AS month, count(*) AS orders FROM orders GROUP BY 1),
filled AS (SELECT mo.month, COALESCE(m.orders, 0) AS orders FROM months mo LEFT JOIN m ON m.month = mo.month),
yoy AS (SELECT month, orders, lag(orders, 12) OVER (ORDER BY month) AS same_month_last_year FROM filled)
SELECT to_char(month, 'YYYY-MM') AS month, orders, same_month_last_year, orders - same_month_last_year AS change
FROM yoy WHERE month >= '2025-01-01' ORDER BY month;
```

```
  month  | orders | same_month_last_year | change
---------+--------+----------------------+--------
 2025-01 |      1 |                    4 |     -3
 2025-02 |      1 |                    4 |     -3
 2025-03 |      0 |                    5 |     -5
 2025-04 |      2 |                    5 |     -3
 2025-05 |      1 |                    4 |     -3
 2025-06 |      2 |                    4 |     -2
 2025-07 |      1 |                    5 |     -4
(7 rows)
```

### ⚠️ Trap 2: `lag` means the previous **row**, not the previous **month**

Look back at the month-over-month table: **2025-04**'s "previous month" is
**2025-02**. March 2025 had no orders, so there's no March row, and `lag` stepped to
the row before, February. The "+1437.8%" compares April with February and labels it
month-over-month. The same would happen to `lag(orders, 12)` above if any month were
missing, which is why that query **gap-fills first** (Day 43): 12 rows back is only
12 months back when every month has a row.

> **Rule:** before `lag`/`lead` over time periods, make sure every period exists:
> generate the calendar, `LEFT JOIN` the data, `COALESCE` to 0. Then "previous
> row" really means "previous period".

---

## Part 3 — `first_value`, `last_value`, `nth_value`

`first_value(x)` returns `x` from the **first row** of the window:

```sql
SELECT customer_id, order_id, order_date,
       first_value(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS first_order,
       order_date - first_value(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS days_since_first
FROM orders WHERE customer_id = 6 ORDER BY order_date;
```

```
 customer_id | order_id | order_date | first_order | days_since_first
-------------+----------+------------+-------------+------------------
           6 |        1 | 2024-01-08 | 2024-01-08  |                0
           6 |        9 | 2024-03-01 | 2024-01-08  |               53
           6 |       19 | 2024-05-06 | 2024-01-08  |              119
           6 |       34 | 2024-08-19 | 2024-01-08  |              224
           6 |       45 | 2024-11-08 | 2024-01-08  |              305
           6 |       56 | 2025-04-28 | 2024-01-08  |              476
(6 rows)
```

For a date, `min(order_date) OVER (PARTITION BY customer_id)` gives the same answer.
`first_value` earns its place when you want **another column** from the first row,
such as the first **product** a customer bought, which `min` can't give you.

### ⚠️ The `last_value` trap

By symmetry, `last_value` should give the latest order:

```sql
SELECT customer_id, order_id, order_date,
       last_value(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS last_order_wrong
FROM orders WHERE customer_id = 6 ORDER BY order_date;
```

```
 customer_id | order_id | order_date | last_order_wrong
-------------+----------+------------+------------------
           6 |        1 | 2024-01-08 | 2024-01-08
           6 |        9 | 2024-03-01 | 2024-03-01
           6 |       19 | 2024-05-06 | 2024-05-06
           6 |       34 | 2024-08-19 | 2024-08-19
           6 |       45 | 2024-11-08 | 2024-11-08
           6 |       56 | 2025-04-28 | 2025-04-28
(6 rows)
```

It just returns the **current** row. The docs explain: *"`first_value`,
`last_value`, and `nth_value` consider only the rows within the 'window frame',
which by default contains the rows from the start of the partition through the last
peer of the current row. This is likely to give unhelpful results for `last_value`
and sometimes also `nth_value`."*

With an `ORDER BY` in the window, the **frame** (the rows the function looks at) is
by default "from the start up to me". The last row of *that* is me. Tomorrow (Day 49)
teaches frames properly and the direct fix. Today, use the equivalent that needs no
frame: **reverse the order and take the first**.

```sql
SELECT customer_id, order_id, order_date,
       first_value(order_date) OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS last_order
FROM orders WHERE customer_id = 6 ORDER BY order_date;
```

→ every row shows `2025-04-28`. (For a plain value, `max(order_date) OVER
(PARTITION BY customer_id)` works too. Without an `ORDER BY`, the frame is the whole
partition, Day 46.)

`nth_value(x, n)` has the same frame issue:

```sql
SELECT customer_id, order_id, order_date,
       nth_value(order_date, 2) OVER (PARTITION BY customer_id ORDER BY order_date) AS second_order
FROM orders WHERE customer_id = 6 ORDER BY order_date;
```

```
 customer_id | order_id | order_date | second_order
-------------+----------+------------+--------------
           6 |        1 | 2024-01-08 | ␀
           6 |        9 | 2024-03-01 | 2024-03-01
           6 |       19 | 2024-05-06 | 2024-03-01
           6 |       34 | 2024-08-19 | 2024-03-01
           6 |       45 | 2024-11-08 | 2024-03-01
           6 |       56 | 2025-04-28 | 2024-03-01
(6 rows)
```

On the first row, the frame holds only one row, so there's no second one yet: `NULL`.

### `NULL`s are never skipped

The SQL standard has `lag(x IGNORE NULLS)` to skip `NULL` values. PostgreSQL doesn't
implement it: `lag(birth_date IGNORE NULLS) OVER (…)` is a syntax error. The docs:
*"the behavior is always the same as the standard's default, namely `RESPECT
NULLS`."* To get "the previous **non-null** value", filter the `NULL` rows out first
(in a CTE), or use a Day 49 technique.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | `WHERE` filters the periods `lag` needs to look back to | `NULL` or wrong comparisons | Compute `lag` in a CTE; filter outside |
| 2 | Missing periods in the data | `lag` compares with an older period and calls it "previous" | Gap-fill with a calendar first |
| 3 | No `PARTITION BY` when comparing within entities | One customer's first order compared with another's last | `PARTITION BY customer_id` |
| 4 | Non-unique window `ORDER BY` | "Previous row" among ties is arbitrary | Add a tiebreaker |
| 5 | Default of the wrong type | `function lag(date, integer, integer) does not exist` | Same-type default, or `COALESCE` |
| 6 | `last_value` with `ORDER BY` in the window | Returns the current row | Reverse the order with `first_value`, or a frame (Day 49) |
| 7 | `nth_value` on early rows | `NULL` until the frame reaches row n | Same fixes as `last_value` |
| 8 | Percentage change when the previous value is 0 | `division by zero` | `NULLIF(prev, 0)` (Day 17) |
| 9 | Expecting `IGNORE NULLS` | Syntax error in PostgreSQL | Filter `NULL` rows first |

---

## Interview angles

- **Junior**: "Days between each customer's consecutive orders." → `order_date
  - lag(order_date) OVER (PARTITION BY customer_id ORDER BY order_date)`.
- **Mid**: "Month-over-month revenue growth." → Aggregate by month (and
  gap-fill), then `lag(revenue) OVER (ORDER BY month)`; percentage with `NULLIF` on
  the denominator; filter the displayed months **outside** the window.
- **Mid**: "Why does `LAST_VALUE` return the current row?" → The default frame
  ends at the current row (plus peers) when the window has an `ORDER BY`. Extend the
  frame (Day 49) or reverse the order and use `FIRST_VALUE`.
- **Senior**: "`LAG` vs a self join on `row_number() = rn - 1`?" → Same result;
  `LAG` makes one pass over sorted data, while the self join numbers the rows and
  then joins them to themselves, which is more work and more code.
- **Senior (portability)**: `IGNORE NULLS` exists in Oracle, SQL Server 2022,
  Snowflake and BigQuery, but not in PostgreSQL; know the workaround.

### 🏢 Reported in real interviews

- **Uber** (DataLemur, "2nd Ride Delay"): average delay between a user's sign-up and
  their **second** ride. Number the rides (Day 47) or use `lag`, then average the
  gap. Problem 13 recasts it on sign-up → second order.
- **Apple** (DataLemur, "Follow-Up AirPod Percentage"): the percentage of buyers who
  bought AirPods **directly after** an iPhone. `lag` over each customer's purchases.
  Problem 14 recasts it as laptop → accessory.
- **Stripe** (DataLemur, "Repeated Payments"): a payment is a repeat if the previous
  payment for the same merchant, card and amount was within 10 minutes. `lag(paid_at)
  OVER (PARTITION BY merchant, card, amount ORDER BY paid_at)`. Problem 15 applies
  the pattern to `payments`.
- **Meta, Amazon** (widely reported): "month-over-month growth". Part 2, problems
  16–18.

---

## Practice

> **Available:** everything from Days 1–47, plus `lag`, `lead`, `first_value`,
> `last_value`, `nth_value`.
>
> **Not available:** frame clauses (`ROWS`/`RANGE`/`GROUPS`), running totals, the
> `WINDOW` clause.

### Section A — Drill (new concept only)

1. Customer 3's orders with the previous and next order dates.
2. Days since the previous order, per customer, for customers 3 and 20.
3. Customer 3's orders with the order ID two back, the previous order ID
   defaulting to 0, and the next order ID defaulting to −1.
4. Try `lag(order_date, 1, 0)`. Read the error, then fix it two ways.
5. Customer 6's orders, each with the first order date and days since it.
6. Show `last_value(order_date)` returning the wrong thing for customer 6, then get
   the right answer two ways without a frame clause.
7. `nth_value(order_date, 2)` for customer 6. Why is the first row `NULL`?
8. For products 1 and 7: each review's rating change from the product's previous
   review.
9. Sales and Support: each employee's salary gap to the next-higher-paid person in
   their department.
10. Categories 3 and 6: how much more each product costs than the next cheaper one.
11. The first product each of customers 1–5 ever bought.
12. Try `lag(birth_date IGNORE NULLS)`. What happens, and why?

### Section B — Combination (with Days 01–47)

13. 🏢 The average number of days from sign-up to a customer's **second** order.
14. 🏢 The percentage of buying customers who bought an **Accessories** item in the
    order directly after an order containing a **laptop**.
15. 🏢 Payments with the same amount as the **previous** payment on the same order,
    and how long after it they came.
16. Month-over-month goods value and percentage change, showing November 2024 onwards.
    Which row's "previous month" isn't really the previous month?
17. Month-over-month **change** in goods value for 2025 with a gap-filled calendar.
18. Year-over-year order counts for each 2025 month.
19. Orders placed more than 150 days after the same customer's previous order.
20. The 5 customers with the shortest average gap between consecutive orders.
21. Across all customers: how many orders were worth more than that customer's
    previous order, how many less, and how many were first orders?
22. The 5 products with the longest span between first and last sale.
23. Customers whose last order was more than 180 days before 2025-07-07, using
    `lead() IS NULL` to find each customer's last order.
24. 2024 months labelled `up`, `down` or `flat` compared with the previous month's
    order count.

### Section C — Recall (Days 33, 41, 45, 47)

25. (Day 47) The two most expensive products per category, with a tiebreaker.
26. (Day 45) The second-highest salary per department with `LATERAL … OFFSET 1`.
27. (Day 41) The high/mid/low spend-band summary (bands at 2000 and 500, cancelled and
    returned orders excluded), with chained CTEs.
28. (Day 33) Customers who reviewed but never ordered, with `EXCEPT`, and customers
    who ordered but never reviewed.

### Section D — Challenge

29. Rewrite Day 45 #61 (latest order worth more than the previous one) with `lag`
    and `row_number`.
30. Explain Part 2's year-over-year trap step by step using the logical processing
    order.
31. Explain why "month-over-month +1437.8%" for April 2025 is misleading, and give the
    correct figure.
32. Write "each order with the customer's previous order date" using `row_number()`
    and a self join instead of `lag`. Compare the two.

---

## Solutions

### Section A

**1.** Part 1's first query.

**2.** Part 1's `PARTITION BY` query.

**3.** Part 1's offset-and-default query.

**4.** `ERROR:  function lag(date, integer, integer) does not exist`. Fixes:
`lag(order_date, 1, DATE '1900-01-01')`, or `COALESCE(lag(order_date) OVER (…),
DATE '1900-01-01')`. Usually `NULL` ("there is no previous order") is the honest
answer.

**5.** Part 3's `first_value` query.

**6.** Part 3's `last_value_wrong` query returns each row's own date. Fixes:
```sql
SELECT order_id, order_date,
       first_value(order_date) OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS last_order,
       max(order_date)         OVER (PARTITION BY customer_id)                          AS last_order_max
FROM orders WHERE customer_id = 6 ORDER BY order_date;
```
→ every row shows 2025-04-28 twice.

**7.** Part 3's `nth_value` query. With `ORDER BY` in the window, the default frame is
"start of partition to the current row". On row 1 the frame has one row, so there's
no 2nd value.

**8.**
```sql
SELECT product_id, review_id, created_at::date, rating,
       rating - lag(rating) OVER (PARTITION BY product_id ORDER BY created_at) AS change
FROM reviews WHERE product_id IN (1, 7) ORDER BY product_id, created_at;
```
→ product 1: ␀, −1, +1, −2; product 7: ␀, −1, −2.

**9.**
```sql
SELECT department, first_name, salary,
       lag(salary) OVER (PARTITION BY department ORDER BY salary DESC) - salary AS gap_to_next_higher
FROM employees WHERE department IN ('Sales', 'Support') ORDER BY department, salary DESC;
```
→ Tom is 36,000 below Marcus, Lucia 8,000 below Tom, Omar 3,000, Liam 10,000; Grace
32,000 below Aiko, Ivan 2,000. In descending order, "previous row" means "the
next-higher salary".

**10.**
```sql
SELECT category_id, product_name, price,
       price - lead(price) OVER (PARTITION BY category_id ORDER BY price DESC) AS above_next_cheaper
FROM products WHERE category_id IN (3, 6) ORDER BY category_id, price DESC;
```
→ Laptop Pro 14 +800.00, Laptop Air 13 +550.00, Budget Laptop 15 ␀; Coffee Maker +50.00,
Blender 500W +20.00, Chef Knife ␀.

**11.**
```sql
SELECT DISTINCT o.customer_id,
       first_value(p.product_name) OVER (PARTITION BY o.customer_id ORDER BY o.order_date, oi.order_item_id) AS first_product
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
JOIN products p     ON p.product_id = oi.product_id
WHERE o.customer_id <= 5 ORDER BY 1;
```
→ 1 Clean Code, 2 Smartphone X, 3 Laptop Pro 14, 4 Laptop Air 13, 5 Blender 500W. The
window puts the same value on every line of a customer's history; `DISTINCT` (which
runs after the window) collapses them. `order_item_id` breaks the tie between lines
of the same first order.

**12.** `ERROR:  syntax error at or near "IGNORE"`. PostgreSQL implements only the
standard's default, `RESPECT NULLS`.

### Section B

**13.**
```sql
WITH n AS (
    SELECT o.customer_id, o.order_date,
           row_number() OVER (PARTITION BY o.customer_id ORDER BY o.order_date, o.order_id) AS rn
    FROM orders o
)
SELECT round(avg(n.order_date - c.signup_date), 1) AS avg_days_signup_to_second_order, count(*) AS customers
FROM n JOIN customers c ON c.customer_id = n.customer_id WHERE n.rn = 2;
```
→ 332.8 days over the 15 customers with a second order.

**14.**
```sql
WITH per_order AS (
    SELECT o.customer_id, o.order_id, o.order_date,
           bool_or(p.category_id = 3)  AS has_laptop,
           bool_or(p.category_id = 10) AS has_accessory
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.order_id
    JOIN products p     ON p.product_id = oi.product_id
    GROUP BY o.customer_id, o.order_id, o.order_date
),
seq AS (
    SELECT *, lag(has_laptop) OVER (PARTITION BY customer_id ORDER BY order_date, order_id) AS prev_had_laptop
    FROM per_order
)
SELECT count(DISTINCT customer_id) FILTER (WHERE has_accessory AND prev_had_laptop) AS accessory_right_after_laptop,
       count(DISTINCT customer_id) AS customers,
       round(100.0 * count(DISTINCT customer_id) FILTER (WHERE has_accessory AND prev_had_laptop)
             / count(DISTINCT customer_id), 1) AS pct
FROM seq;
```
→ 1 of 20 buying customers, 5.0% (Michael O'Connor: order 13 had a laptop, order 26 an
accessory). Step 1 flags each **order** (Day 23's `bool_or`); step 2 looks one order
back; step 3 counts customers. `prev_had_laptop` is `NULL` on first orders, and
`FILTER (WHERE … AND NULL)` excludes them, which is correct.

**15.**
```sql
WITH x AS (
    SELECT order_id, payment_id, status, amount, paid_at,
           lag(amount)  OVER (PARTITION BY order_id ORDER BY paid_at) AS prev_amount,
           lag(paid_at) OVER (PARTITION BY order_id ORDER BY paid_at) AS prev_paid_at
    FROM payments
)
SELECT order_id, payment_id, status, amount, paid_at - prev_paid_at AS after
FROM x WHERE amount = prev_amount ORDER BY order_id;
```
```
 order_id | payment_id |  status  | amount |      after
----------+------------+----------+--------+------------------
        8 |          8 | refunded | 204.49 | 12 days 18:52:00
       23 |         23 | refunded | 506.25 | 11 days 22:19:00
(2 rows)
```
The two refunds, each following a capture of the same amount. `timestamptz −
timestamptz` is an `interval` (Day 16). Stripe's version would add `AND after <=
interval '10 minutes'`, which here matches nothing.

**16.** Part 2's month-over-month query. 2025-04's "previous month" is February,
because March 2025 has no row.

**17.**
```sql
WITH months AS (
    SELECT g::date AS month FROM generate_series(DATE '2024-01-01', DATE '2025-07-01', interval '1 month') AS g
),
m AS (
    SELECT date_trunc('month', o.order_date)::date AS month,
           sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id GROUP BY 1
),
filled AS (SELECT mo.month, COALESCE(m.goods, 0) AS goods FROM months mo LEFT JOIN m ON m.month = mo.month),
c AS (SELECT month, goods, lag(goods) OVER (ORDER BY month) AS prev_month FROM filled)
SELECT to_char(month, 'YYYY-MM') AS month, round(goods, 2) AS goods, round(prev_month, 2) AS prev_month,
       round(goods - prev_month, 2) AS change
FROM c WHERE month >= '2025-01-01' ORDER BY month;
```
→ 2025-01 139.98 (prev 1071.42, −931.44), 2025-02 −9.99, **2025-03 0.00 (−129.99)**,
**2025-04 +1999.00** (vs March's 0), 2025-05 −801.00, 2025-06 −889.01, 2025-07
−199.01. The calendar starts in 2024 so January 2025 has a real previous month.
Percentage change from 0 would divide by zero, hence `NULLIF(prev_month, 0)` if you
want percentages.

**18.** Part 2's corrected year-over-year query → every 2025 month is down 2–5 orders
on the same month of 2024.

**19.**
```sql
WITH g AS (
    SELECT customer_id, order_id, order_date,
           order_date - lag(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS gap
    FROM orders
)
SELECT customer_id, order_id, order_date, gap FROM g WHERE gap > 150 ORDER BY gap DESC;
```
→ 10 orders, led by customer 16's order 60 (285 days).

**20.**
```sql
WITH g AS (
    SELECT customer_id, order_date - lag(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS gap
    FROM orders
)
SELECT c.first_name, c.last_name, round(avg(g.gap), 1) AS avg_days_between, count(g.gap) AS gaps
FROM g JOIN customers c ON c.customer_id = g.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
HAVING count(g.gap) >= 1
ORDER BY avg_days_between LIMIT 5;
```
→ Michael O'Connor 82.3, Emily Carter 84.5, James Wilson 95.2, Olivia Brown 100.7, Anna
Muller 103.4. `avg` and `count(gap)` ignore the `NULL` gap on each first order.

**21.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id),
s AS (
    SELECT o.customer_id, og.goods - lag(og.goods) OVER (PARTITION BY o.customer_id ORDER BY o.order_date, o.order_id) AS diff
    FROM orders o JOIN og ON og.order_id = o.order_id
)
SELECT count(*) FILTER (WHERE diff > 0) AS went_up, count(*) FILTER (WHERE diff < 0) AS went_down,
       count(*) FILTER (WHERE diff = 0) AS same, count(*) FILTER (WHERE diff IS NULL) AS first_orders
FROM s;
```
→ 15 up, 25 down, 0 same, 20 first orders (15 + 25 + 20 = 60).

**22.**
```sql
WITH sales AS (
    SELECT DISTINCT p.product_name,
           first_value(o.order_date) OVER (PARTITION BY p.product_id ORDER BY o.order_date) AS first_sale,
           first_value(o.order_date) OVER (PARTITION BY p.product_id ORDER BY o.order_date DESC) AS last_sale
    FROM order_items oi
    JOIN orders o   ON o.order_id = oi.order_id
    JOIN products p ON p.product_id = oi.product_id
)
SELECT product_name, first_sale, last_sale, last_sale - first_sale AS selling_span_days
FROM sales ORDER BY selling_span_days DESC, product_name LIMIT 5;
```
→ Wireless Mouse 546 days, Blender 500W 512, Laptop Pro 14 472, Smart Watch 471,
Smartphone X 467. (`min`/`max` with `GROUP BY` is simpler for dates; the point here is
the reversed-order `first_value`.)

**23.**
```sql
WITH l AS (
    SELECT customer_id, order_id, order_date,
           lead(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS next_order
    FROM orders
)
SELECT c.first_name, c.last_name, l.order_date AS last_order, DATE '2025-07-07' - l.order_date AS days_silent
FROM l JOIN customers c ON c.customer_id = l.customer_id
WHERE l.next_order IS NULL AND DATE '2025-07-07' - l.order_date > 180
ORDER BY days_silent DESC;
```
→ 12 customers, from Carlos Silva (448 days) to Tom Becker (192). `lead(…) IS NULL`
marks each customer's **last** order.

**24.**
```sql
WITH m AS (
    SELECT date_trunc('month', order_date)::date AS month, count(*) AS orders
    FROM orders WHERE order_date < '2025-01-01' GROUP BY 1
)
SELECT to_char(month, 'YYYY-MM') AS month, orders,
       CASE WHEN orders > lag(orders) OVER (ORDER BY month) THEN 'up'
            WHEN orders < lag(orders) OVER (ORDER BY month) THEN 'down'
            WHEN orders = lag(orders) OVER (ORDER BY month) THEN 'flat' END AS vs_previous
FROM m ORDER BY month;
```
→ Jan ␀, Feb flat, Mar up, Apr flat, May down, … Dec down. The `WHERE` inside `m` is
safe here because nothing before 2024 exists to look back to.

### Section C

**25.**
```sql
WITH r AS (
    SELECT category_id, product_name, price,
           row_number() OVER (PARTITION BY category_id ORDER BY price DESC, product_id) AS rn
    FROM products
)
SELECT category_id, product_name, price FROM r WHERE rn <= 2 ORDER BY category_id, rn;
```
→ 14 rows (7 categories with products × 2).

**26.**
```sql
SELECT d.department, s.first_name, s.salary
FROM (SELECT DISTINCT department FROM employees) d
CROSS JOIN LATERAL (SELECT first_name, salary FROM employees e WHERE e.department = d.department
                    ORDER BY salary DESC OFFSET 1 LIMIT 1) s
ORDER BY 1;
```
→ Tom, Grace, Chen.

**27.** Day 41, Part 2's query → high 6 customers (23,634.77), mid 8 (9,246.31), low 5
(859.87).

**28.**
```sql
SELECT customer_id FROM reviews
EXCEPT
SELECT customer_id FROM orders
ORDER BY 1;
```
→ 0 rows (every reviewer has ordered something; review 21 is a reviewer who didn't
order **that product**). Reversed: customers 7, 15, 21, 24 ordered but never reviewed.

### Section D

**29.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id),
s AS (
    SELECT o.customer_id, o.order_date, og.goods,
           lag(og.goods) OVER (PARTITION BY o.customer_id ORDER BY o.order_date) AS prev_goods,
           row_number()  OVER (PARTITION BY o.customer_id ORDER BY o.order_date DESC) AS rn_desc
    FROM orders o JOIN og ON og.order_id = o.order_id
)
SELECT c.first_name, c.last_name, round(s.goods, 2) AS latest, round(s.prev_goods, 2) AS previous
FROM s JOIN customers c ON c.customer_id = s.customer_id
WHERE s.rn_desc = 1 AND s.goods > s.prev_goods ORDER BY 1;
```
→ James, Laura, Michael, the same as Day 45's two-`LATERAL` version. Two windows with
**different orders** over the same partition are fine: `lag` looks back in date
order, and `row_number` counts from the newest.

**30.** Order of processing: `FROM` (the filled calendar) → **`WHERE month >=
'2025-01-01'`** removes all 2024 rows → **window** `lag(orders, 12)` now runs over
7 rows, where 12 back is always outside the partition → `NULL`. Moving the filter to
an outer query lets the window see all 19 months first.

**31.** March 2025 has no row, so `lag` compared April (1999.00) with **February**
(129.99): +1437.8%, labelled month-over-month. Against a gap-filled March (0.00) the
change is +1999.00 and the percentage is undefined (division by zero). The honest
report says "March: no sales; April: 1999.00".

**32.**
```sql
WITH n AS (
    SELECT customer_id, order_id, order_date,
           row_number() OVER (PARTITION BY customer_id ORDER BY order_date, order_id) AS rn
    FROM orders WHERE customer_id = 3
)
SELECT cur.order_id, cur.order_date, prev.order_date AS previous_order
FROM n cur LEFT JOIN n prev ON prev.customer_id = cur.customer_id AND prev.rn = cur.rn - 1
ORDER BY cur.order_date;
```
→ the same 7 rows as `lag`. The self join numbers the rows, then joins the numbered
set to itself (a `LEFT JOIN`, so the first order survives). `lag` does it in the
same sorted pass that numbers them, with less code and less work. The self-join form
is still worth knowing: it's how you'd write it in a database without window
functions.

---

## Day 48 Checklist

- [ ] I can use `lag`/`lead` with offsets, defaults and `PARTITION BY`
- [ ] **I compute period-over-period change, and filter the periods outside the window**
- [ ] I gap-fill periods before using `lag`, so "previous row" means "previous period"
- [ ] I can use `first_value` to fetch another column from the first row
- [ ] I know why `last_value` returns the current row, and two ways around it without frames
- [ ] I know `nth_value` is `NULL` until the frame reaches row n
- [ ] I know PostgreSQL has no `IGNORE NULLS`
- [ ] I can explain `lag` vs a self join on row numbers

---

## What's next

**Day 49 — Window frames.** Why did `last_value` fail? Because every window function
with an `ORDER BY` works over a **frame**: by default, from the start of the partition
up to the current row. Tomorrow you'll control it: `ROWS BETWEEN 2 PRECEDING AND
CURRENT ROW` for moving averages, `UNBOUNDED PRECEDING` for running totals, `RANGE`
and `GROUPS` for peers and time intervals, and the one-line fix for `last_value`.
