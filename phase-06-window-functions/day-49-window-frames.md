# Day 49 — Window Functions, Part 4: Frames

> **Phase** 6 · Window Functions
> **Level** Confident Beginner
> **Time** 120–150 minutes (the frame model is subtle; take it slowly)
> **Prerequisites** Days 01–48
> **New concepts** The window **frame** · the default frame (`RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`) and why it includes peers · `ROWS` · `RANGE` (by value, including `interval` offsets) · `GROUPS` (by peer group) · `UNBOUNDED PRECEDING` / `n PRECEDING` / `CURRENT ROW` / `n FOLLOWING` / `UNBOUNDED FOLLOWING` · running totals · moving averages · rolling time windows · the `last_value` fix · `EXCLUDE CURRENT ROW` / `GROUP` / `TIES` · frame errors · running-sum tricks: sessions, fill-forward · which functions ignore the frame · moving-aggregate (inverse transition) performance

---

## Why this matters

Yesterday `last_value()` returned the current row and `nth_value()` returned `NULL`
on early rows. Both come from the same hidden setting: the **frame**.

Inside each partition, an aggregate or value function doesn't necessarily look at
**all** of the partition. It looks at a **frame**: a sliding sub-range of rows
**relative to the current row**. Control the frame and you get the most-requested
analytics in business:

- **Running totals**: revenue to date, customers acquired so far.
- **Moving averages**: the 3-month average that smooths a noisy chart.
- **Rolling windows**: "orders in the last 30 days", evaluated on every day.
- **Comparisons with the rest**: "the average of the *other* phones".

R15 applies: frames are genuinely subtle, especially the difference between `ROWS`
and `RANGE`. Today goes slowly and shows every mode on real data.

---

## Part 1 — The running total, and what "frame" means

```sql
SELECT o.order_id, o.order_date, round(t.goods, 2) AS goods,
       round(sum(t.goods) OVER (ORDER BY o.order_date), 2) AS running_total
FROM orders o
JOIN (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id) t
  ON t.order_id = o.order_id
WHERE o.customer_id = 3 ORDER BY o.order_date;
```

```
 order_id | order_date |  goods  | running_total
----------+------------+---------+---------------
        2 | 2024-01-12 | 1854.04 |       1854.04
       12 | 2024-03-18 |   89.95 |       1943.99
       21 | 2024-05-19 | 1044.05 |       2988.04
       31 | 2024-07-29 |  104.50 |       3092.54
       41 | 2024-10-10 | 2398.00 |       5490.54
       49 | 2024-12-05 |   74.45 |       5564.99
       58 | 2025-06-02 |   59.99 |       5624.98
(7 rows)
```

**What happened.** On Day 46, `sum(…) OVER ()` gave every row the same total. Adding
`ORDER BY` inside `OVER` changed the meaning: each row now sums **from the first row
up to itself**. The final row's 5,624.98 is Emily's lifetime spend.

That "from the first row up to itself" is the **frame**. The docs' default: when
the window has an `ORDER BY`, the frame is

```
RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
```

*"…all rows from partition start through the current row's last `ORDER BY` peer.
Without `ORDER BY`, all partition rows are included."* That single sentence
explains Day 46 (no `ORDER BY`: the whole partition) and Day 48 (`last_value`:
the frame ends at the current row).

**Which functions use the frame?** Aggregates (`sum`, `avg`, `count`, `min`, `max`
…) and `first_value`, `last_value` and `nth_value`. Ranking functions (`row_number`,
`rank` …) and `lag`/`lead` **ignore** it: they always work on the whole partition in
order.

### The frame clause

```
{ ROWS | RANGE | GROUPS } BETWEEN <start> AND <end>
```

where `<start>` and `<end>` are each one of:

| Bound | Meaning |
|---|---|
| `UNBOUNDED PRECEDING` | the first row of the partition |
| `n PRECEDING` | n rows / value units / peer groups before the current one |
| `CURRENT ROW` | the current row (with `RANGE`/`GROUPS`: its peers too) |
| `n FOLLOWING` | n rows / units / groups after |
| `UNBOUNDED FOLLOWING` | the last row of the partition |

The short form `ROWS 2 PRECEDING` means `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`.

The three modes measure distance differently:

- **`ROWS`**: count physical rows.
- **`RANGE`**: compare **values** of the `ORDER BY` column (a number or an
  interval of time).
- **`GROUPS`**: count **peer groups** (sets of tied rows).

---

## Part 2 — `ROWS` vs the default `RANGE`: the peers trap

Order lines share their order's date, which makes lots of ties. A running total over
lines, with the default frame and with `ROWS`:

```sql
SELECT o.order_date, oi.order_item_id, round(oi.quantity * oi.unit_price * (1 - oi.discount_pct), 2) AS line,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) OVER (ORDER BY o.order_date), 2) AS default_range,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))
             OVER (ORDER BY o.order_date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW), 2) AS rows_frame
FROM order_items oi JOIN orders o ON o.order_id = oi.order_id
WHERE o.order_date < '2024-01-20' ORDER BY o.order_date, oi.order_item_id;
```

```
 order_date | order_item_id |  line   | default_range | rows_frame
------------+---------------+---------+---------------+------------
 2024-01-08 |             1 |   59.98 |        149.97 |      59.98
 2024-01-08 |             2 |   89.99 |        149.97 |     149.97
 2024-01-12 |             3 | 1804.05 |       2004.01 |    1954.02
 2024-01-12 |             4 |   49.99 |       2004.01 |    2004.01
 2024-01-19 |             5 |   39.50 |       2123.46 |    2043.51
 2024-01-19 |             6 |   45.00 |       2123.46 |    2088.51
 2024-01-19 |             7 |   34.95 |       2123.46 |    2123.46
(7 rows)
```

- **Default (`RANGE`)**: the frame ends at the current row's **last peer**, so all
  lines dated 2024-01-08 get the total *for the whole day*, 149.97. The running
  total jumps a whole date at a time.
- **`ROWS`**: the frame ends at **this row**, so the total grows line by line. But
  which of the tied lines comes first is arbitrary.

Neither is wrong; they answer different questions. `RANGE` gives "total up to and
including this date". `ROWS` gives "total up to this row", which needs a
**tiebreaker** to be deterministic:

```sql
SELECT o.order_date, oi.order_item_id,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))
             OVER (ORDER BY o.order_date, oi.order_item_id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW), 2) AS running
FROM order_items oi JOIN orders o ON o.order_id = oi.order_id
WHERE o.order_date < '2024-01-20' ORDER BY o.order_date, oi.order_item_id;
```

→ 59.98, 149.97, 1954.02, 2004.01, 2043.51, 2088.51, 2123.46, the same every time.

> **Rule:** for a running total, write the frame **explicitly**: `ROWS BETWEEN
> UNBOUNDED PRECEDING AND CURRENT ROW` with a unique `ORDER BY`, unless you
> specifically want peers summed together. Relying on the default is the most common
> window-function bug in production reports.

---

## Part 3 — Moving averages and rolling time windows

### A 3-month moving average (`ROWS`)

On a gap-filled monthly series (Day 43), so that every row is one month:

```sql
WITH months AS (
    SELECT g::date AS month FROM generate_series(DATE '2024-01-01', DATE '2025-07-01', interval '1 month') AS g
),
m AS (
    SELECT date_trunc('month', o.order_date)::date AS month, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id GROUP BY 1
),
filled AS (SELECT mo.month, COALESCE(m.goods, 0) AS goods FROM months mo LEFT JOIN m ON m.month = mo.month)
SELECT to_char(month, 'YYYY-MM') AS month, round(goods, 2) AS goods,
       round(avg(goods) OVER (ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 2) AS moving_avg_3m,
       count(*) OVER (ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS months_in_window
FROM filled ORDER BY month;
```

```
  month  |  goods  | moving_avg_3m | months_in_window
---------+---------+---------------+------------------
 2024-01 | 2372.46 |       2372.46 |                1
 2024-02 | 2563.96 |       2468.21 |                2
 2024-03 | 3967.02 |       2967.81 |                3
 2024-04 | 2830.05 |       3120.34 |                3
 2024-05 | 1631.99 |       2809.69 |                3
 2024-06 | 3136.92 |       2532.99 |                3
 2024-07 | 1741.43 |       2170.11 |                3
 2024-08 | 4194.10 |       3024.15 |                3
 2024-09 | 1822.42 |       2585.98 |                3
 2024-10 | 4284.08 |       3433.53 |                3
 2024-11 | 2984.16 |       3030.22 |                3
 2024-12 | 1071.42 |       2779.89 |                3
 2025-01 |  139.98 |       1398.52 |                3
 2025-02 |  129.99 |        447.13 |                3
 2025-03 |    0.00 |         89.99 |                3
 2025-04 | 1999.00 |        709.66 |                3
 2025-05 | 1198.00 |       1065.67 |                3
 2025-06 |  308.99 |       1168.66 |                3
 2025-07 |  109.98 |        538.99 |                3
(19 rows)
```

`ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` means "this row and the two before it".
The noisy monthly figures (1,632 → 3,137 → 1,741 → 4,194 …) become a smoother line.
Two things to notice:

- **The first two rows average fewer months** (`months_in_window` 1 and 2). The frame
  is cut off at the partition start; it doesn't pad with zeros. Report or hide
  those rows deliberately.
- **Gap filling matters.** March 2025 has a row (goods 0), so "2 rows back" really is
  "2 months back". Without it, April's average would include January.

### Rolling by time: `RANGE` with an `interval`

`ROWS` counts rows. When rows aren't evenly spaced, "the last 14 **days**" is a
**value** distance, which is what `RANGE` measures:

```sql
WITH daily AS (
    SELECT order_date, count(*) AS orders FROM orders WHERE order_date BETWEEN '2024-03-01' AND '2024-04-30' GROUP BY order_date
)
SELECT order_date, orders,
       sum(orders) OVER (ORDER BY order_date RANGE BETWEEN interval '13 days' PRECEDING AND CURRENT ROW) AS last_14_days,
       sum(orders) OVER (ORDER BY order_date ROWS BETWEEN 13 PRECEDING AND CURRENT ROW) AS last_14_rows
FROM daily ORDER BY order_date;
```

```
 order_date | orders | last_14_days | last_14_rows
------------+--------+--------------+--------------
 2024-03-01 |      1 |            1 |            1
 2024-03-05 |      1 |            2 |            2
 2024-03-12 |      1 |            3 |            3
 2024-03-18 |      1 |            3 |            4
 2024-03-27 |      1 |            2 |            5
 2024-04-03 |      1 |            2 |            6
 2024-04-09 |      1 |            3 |            7
 2024-04-15 |      1 |            3 |            8
 2024-04-22 |      1 |            3 |            9
 2024-04-28 |      1 |            3 |           10
(10 rows)
```

On 18 March, "the last 14 days" (5–18 March) contains 3 orders. `RANGE interval '13
days' PRECEDING` found them by **comparing dates**. `ROWS 13 PRECEDING` just counted
back up to 13 rows, reaching 1 March, which is outside the 14 days. **With sparse or
irregular data, use `RANGE` with an interval, not `ROWS`.** It needs no gap filling
at all, because it measures real time.

`RANGE` offsets (added in PostgreSQL 11) require **exactly one** `ORDER BY`
column, and the offset's type must fit: an `interval` for dates and timestamps, a
number for numbers.

### ⚠️ `WHERE` limits what the frame can see (again)

Day 48's trap applies to frames too. Here's a 30-day rolling goods total, filtered to
October–November 2024 with `WHERE` in the same query, then with the window computed
first:

```sql
WITH daily AS (
    SELECT o.order_date AS d, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id GROUP BY 1
),
w AS (
    SELECT d, goods,
           sum(goods) OVER (ORDER BY d RANGE BETWEEN interval '29 days' PRECEDING AND CURRENT ROW) AS last30,
           count(*)   OVER (ORDER BY d RANGE BETWEEN interval '29 days' PRECEDING AND CURRENT ROW) AS n
    FROM daily
)
SELECT d, round(goods, 2) AS goods, round(last30, 2) AS goods_last_30_days, n AS order_days_in_window
FROM w WHERE d BETWEEN '2024-10-01' AND '2024-10-24' ORDER BY d;
```

```
     d      |  goods  | goods_last_30_days | order_days_in_window
------------+---------+--------------------+----------------------
 2024-10-02 |  498.00 |            2320.42 |                    5
 2024-10-10 | 2398.00 |            4498.45 |                    5
 2024-10-17 | 1328.10 |            5397.55 |                    5
 2024-10-24 |   59.98 |            5283.08 |                    5
(4 rows)
```

If the date filter goes into `daily` instead, 2 October's window loses the September
orders and shows just 498.00 (1 order day). The window can only see rows that
survived `WHERE`.

---

## Part 4 — Fixing `last_value`, and the other bounds

Extend the frame to the end of the partition:

```sql
SELECT customer_id, order_id, order_date,
       last_value(order_date) OVER (PARTITION BY customer_id ORDER BY order_date
                                    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS last_order
FROM orders WHERE customer_id = 6 ORDER BY order_date;
```

→ every row shows `2025-04-28`. The same frame makes `nth_value(order_date, 2)`
return `2024-03-01` on **every** row, the first one included. This is the direct fix
Day 48 promised.

### `FOLLOWING`: centred windows

`ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING` is a centred 3-row window: the row
before, the row itself and the row after. For customer 3's orders:

```sql
SELECT o.order_id, o.order_date, round(t.goods, 2) AS goods,
       round(avg(t.goods) OVER (ORDER BY o.order_date ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING), 2) AS centered_avg
FROM orders o
JOIN (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id) t
  ON t.order_id = o.order_id
WHERE o.customer_id = 3 ORDER BY o.order_date;
```

```
 order_id | order_date |  goods  | centered_avg
----------+------------+---------+--------------
        2 | 2024-01-12 | 1854.04 |       972.00
       12 | 2024-03-18 |   89.95 |       996.01
       21 | 2024-05-19 | 1044.05 |       412.83
       31 | 2024-07-29 |  104.50 |      1182.18
       41 | 2024-10-10 | 2398.00 |       858.98
       49 | 2024-12-05 |   74.45 |       844.15
       58 | 2025-06-02 |   59.99 |        67.22
(7 rows)
```

The first and last rows average only two values, because there's nothing before or
after them.

### `GROUPS`: counting peer groups

```sql
SELECT product_name, price,
       sum(price) OVER (ORDER BY price DESC ROWS   BETWEEN 1 PRECEDING AND CURRENT ROW) AS rows_1,
       sum(price) OVER (ORDER BY price DESC GROUPS BETWEEN 1 PRECEDING AND CURRENT ROW) AS groups_1,
       sum(price) OVER (ORDER BY price DESC RANGE  BETWEEN 50 PRECEDING AND CURRENT ROW) AS range_50
FROM products WHERE price BETWEEN 190 AND 450 ORDER BY price DESC, product_name;
```

```
        product_name         | price  | rows_1 | groups_1 | range_50
-----------------------------+--------+--------+----------+----------
 Tablet 10                   | 429.00 | 429.00 |   429.00 |   429.00
 Old Phone 2020              | 299.00 | 728.00 |   728.00 |   299.00
 Office Chair                | 249.00 | 548.00 |   797.00 |   797.00
 Smart Watch                 | 249.00 | 498.00 |   797.00 |   797.00
 Noise Cancelling Headphones | 199.00 | 448.00 |   697.00 |   697.00
(5 rows)
```

At Office Chair (249.00):

- **`ROWS 1 PRECEDING`**: itself plus the one row before, Old Phone → 548. (Smart Watch
  would get Office Chair + itself = 498. The tie makes it arbitrary.)
- **`GROUPS 1 PRECEDING`**: its whole peer group (both 249s) plus the previous peer
  group (299) → 797, for both tied rows.
- **`RANGE 50 PRECEDING`**: every row whose price is within 50 of 249 in the
  "preceding" direction (249 to 299) → 299 + 249 + 249 = 797.

`GROUPS` is for "the previous N distinct values", which is rare in business
reporting but handy with ranked scores. It needs an `ORDER BY` (`GROUPS mode
requires an ORDER BY clause`).

### `EXCLUDE`: leave rows out of the frame

"Each phone's price vs the average of the **other** phones":

```sql
SELECT product_name, category_id, price,
       round(avg(price) OVER (PARTITION BY category_id ORDER BY price
                              ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING EXCLUDE CURRENT ROW), 2) AS avg_of_others
FROM products WHERE category_id = 4 ORDER BY price DESC;
```

```
  product_name   | category_id | price  | avg_of_others
-----------------+-------------+--------+---------------
 Smartphone X    |           4 | 999.00 |        499.00
 Smartphone Mini |           4 | 699.00 |        649.00
 Old Phone 2020  |           4 | 299.00 |        849.00
(3 rows)
```

The options: `EXCLUDE CURRENT ROW` (just this row), `EXCLUDE GROUP` (this row and
its peers), `EXCLUDE TIES` (the peers but **not** this row), `EXCLUDE NO OTHERS` (the
default). Comparing a row against the average of **everyone else** is a common
fairness check (salary vs peers, a store vs the other stores).

### The frame errors

| You wrote | PostgreSQL 16 says |
|---|---|
| `RANGE BETWEEN 10 PRECEDING …` with `ORDER BY category_id, price` | `RANGE with offset PRECEDING/FOLLOWING requires exactly one ORDER BY column` |
| `RANGE BETWEEN 7 PRECEDING …` over a `date` | `RANGE with offset PRECEDING/FOLLOWING is not supported for column type date and offset type integer` (use `interval '7 days'`) |
| `ROWS BETWEEN UNBOUNDED FOLLOWING AND CURRENT ROW` | `frame start cannot be UNBOUNDED FOLLOWING` |
| `ROWS BETWEEN CURRENT ROW AND 1 PRECEDING` | `frame starting from current row cannot have preceding rows` |
| `ROWS BETWEEN -1 PRECEDING …` | `frame starting offset must not be negative` |
| `GROUPS …` with no `ORDER BY` | `GROUPS mode requires an ORDER BY clause` |

---

## Part 5 — Two classic running-sum tricks

### Sessions: a running count of "new session" flags

Split each customer's orders into **sessions**, where a gap of more than 120 days
starts a new one. Step 1: flag the rows that start a session (Day 48's `lag`). Step 2:
a **running sum of the flags** numbers the sessions.

```sql
WITH g AS (
    SELECT customer_id, order_id, order_date,
           CASE WHEN order_date - lag(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) > 120
                  OR lag(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) IS NULL
                THEN 1 ELSE 0 END AS new_session
    FROM orders WHERE customer_id IN (3, 20)
)
SELECT customer_id, order_id, order_date, new_session,
       sum(new_session) OVER (PARTITION BY customer_id ORDER BY order_date) AS session_no
FROM g ORDER BY customer_id, order_date;
```

```
 customer_id | order_id | order_date | new_session | session_no
-------------+----------+------------+-------------+------------
           3 |        2 | 2024-01-12 |           1 |          1
           3 |       12 | 2024-03-18 |           0 |          1
           3 |       21 | 2024-05-19 |           0 |          1
           3 |       31 | 2024-07-29 |           0 |          1
           3 |       41 | 2024-10-10 |           0 |          1
           3 |       49 | 2024-12-05 |           0 |          1
           3 |       58 | 2025-06-02 |           1 |          2
          20 |       25 | 2024-06-16 |           1 |          1
          20 |       42 | 2024-10-17 |           1 |          2
          20 |       57 | 2025-05-14 |           1 |          3
(10 rows)
```

This is **sessionization**, the technique behind "user sessions from click logs"
(with a 30-minute gap instead of 120 days). Day 52's mini-project uses it.

### Fill forward: the `IGNORE NULLS` workaround

Day 48 said PostgreSQL has no `lag(x IGNORE NULLS)`. The trick: `count(x)` ignores
`NULL`s, so a running `count(x)` **stays the same** across `NULL` rows. That makes it a
group number, and each group starts with the last non-null value:

```sql
WITH c AS (
    SELECT customer_id, loyalty_tier,
           count(loyalty_tier) OVER (ORDER BY customer_id) AS grp
    FROM customers WHERE customer_id <= 12
)
SELECT customer_id, loyalty_tier,
       first_value(loyalty_tier) OVER (PARTITION BY grp ORDER BY customer_id) AS tier_filled_forward
FROM c ORDER BY customer_id;
```

→ customer 8's `NULL` tier becomes `bronze` (from customer 7), and 11's becomes `gold`
(from 10). This is **fill forward** (last observation carried forward), used for
sensor readings, prices and exchange rates. (Filling customer tiers this way is only
a demonstration; in reality a missing tier means "not in the programme".)

---

## Part 6 — Performance: moving-aggregate mode (DBMS internals)

Recomputing a sliding frame from scratch at every row costs *rows × frame length*.
The docs describe the optimisation PostgreSQL uses: an aggregate can have an
**inverse transition function** that *"allows rows to be removed from the aggregate's
running state value when they exit the window frame … With an inverse transition
function, the run time is only proportional to the number of input rows."*

For `sum`, the inverse is subtraction. You can check which built-in aggregates have
one in the system catalog:

```sql
SELECT aggfnoid::regprocedure AS aggregate, aggminvtransfn <> 0 AS has_inverse
FROM pg_aggregate
WHERE aggfnoid::regprocedure::text IN ('sum(numeric)', 'sum(integer)', 'sum(double precision)',
                                       'count("any")', 'avg(numeric)', 'max(numeric)', 'min(numeric)')
ORDER BY 1::text;
```

```
       aggregate       | has_inverse
-----------------------+-------------
 avg(numeric)          | t
 sum(integer)          | t
 sum(double precision) | f
 sum(numeric)          | t
 max(numeric)          | f
 min(numeric)          | f
 count("any")          | t
(7 rows)
```

`max` and `min` can't be "un-added" (removing the current maximum doesn't tell you
the new one), and float sums can't be reversed exactly (Day 14's rounding). So a
**moving** `max` over a large frame costs more than a moving `sum`. Running totals
(`UNBOUNDED PRECEDING`) never remove rows, so they're cheap for every aggregate.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Relying on the default frame for running totals | Tied rows are summed together (`RANGE` peers) | `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` + unique `ORDER BY` |
| 2 | `ORDER BY` in `OVER` added "just to sort" | Turns a total into a running total | Leave `ORDER BY` out for whole-partition aggregates |
| 3 | `ROWS n PRECEDING` over sparse dates | "Last n rows" ≠ "last n days" | `RANGE interval 'n days' PRECEDING`, or gap-fill first |
| 4 | `last_value` / `nth_value` with the default frame | Current row / `NULL` | `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` |
| 5 | Early rows of a moving average | Fewer values averaged; looks artificially smooth or jumpy | Show `count(*) OVER (same frame)`, or hide the first rows |
| 6 | `WHERE` filtering the rows a frame needs | Rolling totals and YTD start too late | Window in a CTE; filter outside |
| 7 | `RANGE` offset with the wrong type or two `ORDER BY` columns | Errors (Part 4's table) | `interval` for dates; one `ORDER BY` column |
| 8 | Expecting a frame to affect `row_number`/`rank`/`lag` | It doesn't | Frames apply only to aggregates and `first/last/nth_value` |
| 9 | Moving `max`/`min` over huge frames | Slower: no inverse transition | Accept it, or pre-aggregate |

---

## Interview angles

- **Junior**: "Running total of sales by date." → `sum(amount) OVER (ORDER
  BY date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)`. Mention the tiebreaker.
- **Mid**: "7-day moving average of daily signups." → `avg(x) OVER (ORDER BY
  day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)` on a **gap-filled** daily series, or
  `RANGE BETWEEN interval '6 days' PRECEDING AND CURRENT ROW` on the raw days.
  Explain the difference.
- **Mid**: "Why does `LAST_VALUE` return the current row?" → The default frame
  ends at the current row (plus peers); extend it to `UNBOUNDED FOLLOWING`.
- **Senior**: "`ROWS` vs `RANGE` vs `GROUPS`?" → Physical rows / value distance
  (peers included, interval offsets) / peer groups. The default is `RANGE UNBOUNDED
  PRECEDING`, which is why running totals over ties jump.
- **Senior**: "Sessionize a click stream with a 30-minute inactivity timeout." →
  `lag` to flag gaps, then a running `sum` of flags as the session ID (Part 5).
- **Senior (internals)**: "Why is a moving `SUM` cheaper than a moving `MAX`?" →
  Inverse transition functions (moving-aggregate mode) let `sum`/`count`/`avg`
  drop leaving rows in O(1); `max`/`min` can't, so they recompute.

### 🏢 Reported in real interviews

- **Twitter** (reported, Nick Singh's list): "the 7-day rolling average of tweets
  per user". A frame over a per-user, per-day series. Problem 14 recasts it as a
  30-day rolling goods total with `RANGE`.
- **Uber** (reported, Nick Singh's list): "cumulative spend by product type over
  time". A running `sum` partitioned by type. Problem 13 does it per root category.
- **Amazon, Meta** (widely reported): "running total" and "year-to-date". Problems
  15 and 18.


---

## Practice

> **Available:** everything from Days 1–48, plus frame clauses (`ROWS`, `RANGE`,
> `GROUPS`, bounds, `EXCLUDE`).
>
> **Not available:** the `WINDOW` clause (tomorrow).

### Section A — Drill (new concept only)

1. A running total of customer 3's order goods.
2. Running totals over the order lines of 8–19 January 2024 with the default frame
   and with `ROWS`. Explain why they differ.
3. Make the `ROWS` running total deterministic.
4. A 3-month moving average of monthly goods (gap-filled, 2024-01 to 2025-07), with the
   number of months in each window.
5. Orders in the last 14 days (`RANGE` with an interval) vs the last 14 rows, for
   March–April 2024 order days.
6. `ROWS`, `GROUPS` and `RANGE 50` sums over products priced 190–450, highest first.
   Explain the Office Chair row.
7. Fix `last_value` for customer 6's latest order date.
8. Fix `nth_value(order_date, 2)` so every row of customer 6 shows the second order.
9. A centred 3-order moving average of customer 3's order goods.
10. Each phone's price and the average price of the **other** phones.
11. For products priced 190–450: count the others excluding the whole peer group, and
    excluding ties but keeping the row itself.
12. Trigger and read three frame errors: a two-column `RANGE` offset, an integer offset
    on a date, and a frame ending before it starts.

### Section B — Combination (with Days 01–48)

13. 🏢 Cumulative goods by **root** category, quarter by quarter, for 2024.
14. 🏢 For each order day in October 2024: that day's goods and the total goods of the
    preceding 30 days (including that day), with the window computed over **all**
    days.
15. Customer 20's orders with a running order count and running lifetime spend.
16. **Pareto:** the cumulative share of revenue by product (highest first). How many
    products make up the first 80%?
17. New customers acquired per quarter (by first order), and the running total of
    customers acquired.
18. Monthly goods with **year-to-date** goods, shown from October 2024. Get the 2024
    YTD right.
19. Each of customer 3's orders vs the average of that customer's **previous** orders.
20. Employees by hire date: running headcount and running payroll.
21. 2024 monthly goods, the best month so far, and whether each month set a new record.
22. **Sessions:** number customer 3's and customer 20's orders into sessions separated
    by gaps of more than 120 days.
23. **Fill forward:** customers 1–12, filling a missing loyalty tier from the previous
    customer.
24. Product 1's reviews with a rolling average of the last 3 ratings.

### Section C — Recall (Days 34, 42, 46, 48)

25. (Day 48) Customer 1's orders with the days since their previous order.
26. (Day 46) Sales employees' salaries as a percentage of the department payroll.
27. (Day 42) The first day of each quarter of 2025 with `generate_series`.
28. (Day 34) Customers whose total spend exceeds 3000.

### Section D — Challenge

29. Explain precisely, using the docs' definition of the default frame, why the
    default running total gives 149.97 on **both** 2024-01-08 lines.
30. Show `RANGE interval '6 days'` and `ROWS 6 PRECEDING` disagreeing on 12 March 2024,
    and explain which one answers "orders in the past week".
31. Explain the fill-forward trick step by step: why does `count(loyalty_tier) OVER
    (ORDER BY customer_id)` form the right groups?
32. Why can PostgreSQL slide a `sum` frame cheaply but not a `max` frame? Where would
    you see the difference?

---

## Solutions

### Section A

**1.** Part 1's query → 1854.04 … 5624.98.

**2.** Part 2's query. The default frame is `RANGE … CURRENT ROW`, which includes every
**peer** (same `order_date`), so both 8 January lines show the day's total, 149.97.
`ROWS` stops at the physical row.

**3.** Part 2's second query: add `oi.order_item_id` to the window's `ORDER BY`.

**4.** Part 3's moving-average query.

**5.** Part 3's `RANGE interval` query. On 18 March: 3 vs 4.

**6.** Part 4's `GROUPS` query. At Office Chair: `ROWS` = itself + one physical row
before (548.00); `GROUPS` = both 249s + the 299 group (797.00); `RANGE 50` = prices
from 249 to 299 (797.00).

**7.**
```sql
SELECT customer_id, order_id, order_date,
       last_value(order_date) OVER (PARTITION BY customer_id ORDER BY order_date
                                    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS last_order
FROM orders WHERE customer_id = 6 ORDER BY order_date;
```
→ 2025-04-28 on every row.

**8.**
```sql
SELECT customer_id, order_id, order_date,
       nth_value(order_date, 2) OVER (PARTITION BY customer_id ORDER BY order_date
                                      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS second_order
FROM orders WHERE customer_id = 6 ORDER BY order_date;
```
→ 2024-03-01 on every row, including the first.

**9.** Part 4's centred query → 972.00, 996.01, 412.83, 1182.18, 858.98, 844.15, 67.22.

**10.** Part 4's `EXCLUDE CURRENT ROW` query → Smartphone X vs 499.00, Mini vs 649.00,
Old Phone vs 849.00.

**11.**
```sql
SELECT product_name, price,
       count(*) OVER (ORDER BY price RANGE BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING EXCLUDE GROUP) AS others_not_tied,
       count(*) OVER (ORDER BY price RANGE BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING EXCLUDE TIES) AS excl_ties_keep_self
FROM products WHERE price BETWEEN 190 AND 450 ORDER BY price DESC, product_name;
```
→ untied rows: 4 and 5; the two 249s: 3 and 4. `EXCLUDE GROUP` removes the row **and**
its tie partner; `EXCLUDE TIES` removes only the partner.

**12.** See Part 4's error table:
`RANGE with offset PRECEDING/FOLLOWING requires exactly one ORDER BY column`,
`… not supported for column type date and offset type integer`,
`frame starting from current row cannot have preceding rows`.

### Section B

**13.**
```sql
WITH RECURSIVE root_of(category_id, root_id) AS (
    SELECT category_id, category_id FROM categories WHERE parent_category_id IS NULL
    UNION ALL
    SELECT c.category_id, r.root_id FROM categories c JOIN root_of r ON c.parent_category_id = r.category_id
),
m AS (
    SELECT k.category_name AS root, date_trunc('quarter', o.order_date)::date AS quarter,
           sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.order_id
    JOIN products p     ON p.product_id = oi.product_id
    JOIN root_of r      ON r.category_id = p.category_id
    JOIN categories k   ON k.category_id = r.root_id
    WHERE o.order_date < '2025-01-01'
    GROUP BY 1, 2
)
SELECT root, to_char(quarter, 'YYYY-"Q"Q') AS quarter, round(goods, 2) AS goods,
       round(sum(goods) OVER (PARTITION BY root ORDER BY quarter), 2) AS cumulative
FROM m ORDER BY root, quarter;
```
→ 12 rows; Electronics reaches 27,460.29 by Q4, Home & Living 4,362.97, Books 776.75.
The `WHERE` is safe here: it removes 2025, which comes **after** everything shown,
so no running total loses rows it needs. Quarters within a root are unique, so the
default frame is fine too.

**14.**
```sql
WITH daily AS (
    SELECT o.order_date AS d, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id GROUP BY 1
),
w AS (
    SELECT d, goods,
           sum(goods) OVER (ORDER BY d RANGE BETWEEN interval '29 days' PRECEDING AND CURRENT ROW) AS last30
    FROM daily
)
SELECT d, round(goods, 2) AS goods, round(last30, 2) AS goods_last_30_days
FROM w WHERE d BETWEEN '2024-10-01' AND '2024-10-31' ORDER BY d;
```
→ 2 Oct 2320.42, 10 Oct 4498.45, 17 Oct 5397.55, 24 Oct 5283.08. Filtering to October
**inside** `daily` would give 498.00 on 2 October (September lost).

**15.**
```sql
SELECT o.customer_id, o.order_id, o.order_date,
       count(*) OVER (PARTITION BY o.customer_id ORDER BY o.order_date) AS nth_order_running,
       round(sum(t.goods) OVER (PARTITION BY o.customer_id ORDER BY o.order_date), 2) AS lifetime_spend_so_far
FROM orders o
JOIN (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id) t
  ON t.order_id = o.order_id
WHERE o.customer_id = 20 ORDER BY o.order_date;
```
→ 1 / 2328.00, 2 / 3656.10, 3 / 4854.10. (Order dates per customer are unique, so the
default frame is safe.)

**16.**
```sql
WITH pr AS (
    SELECT p.product_name, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS revenue
    FROM order_items oi JOIN products p ON p.product_id = oi.product_id GROUP BY p.product_id, p.product_name
)
SELECT product_name, round(revenue, 2) AS revenue,
       round(100 * sum(revenue) OVER (ORDER BY revenue DESC, product_name ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
                 / sum(revenue) OVER (), 1) AS cumulative_pct
FROM pr ORDER BY revenue DESC LIMIT 8;
```
→ Laptop Pro 14 30.4%, … Smart Watch 76.8%, Tablet 10 81.5%. The first **7** of 22 sold
products stay within 80%: a textbook Pareto (80/20) shape. Two windows in one
expression: a running sum over a total.

**17.**
```sql
WITH firsts AS (SELECT customer_id, min(order_date) AS first_date FROM orders GROUP BY customer_id),
m AS (SELECT date_trunc('quarter', first_date)::date AS quarter, count(*) AS new_customers FROM firsts GROUP BY 1)
SELECT to_char(quarter, 'YYYY-"Q"Q') AS quarter, new_customers,
       sum(new_customers) OVER (ORDER BY quarter) AS customers_to_date
FROM m ORDER BY quarter;
```
→ 2024-Q1 11/11, Q2 6/17, Q3 1/18, 2025-Q1 1/19, Q2 1/20.

**18.**
```sql
WITH m AS (
    SELECT date_trunc('month', o.order_date)::date AS month, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id GROUP BY 1
),
y AS (SELECT month, goods, sum(goods) OVER (PARTITION BY EXTRACT(year FROM month) ORDER BY month) AS ytd FROM m)
SELECT to_char(month, 'YYYY-MM') AS month, round(goods, 2) AS goods, round(ytd, 2) AS year_to_date
FROM y WHERE month >= '2024-10-01' ORDER BY month;
```
→ 2024-10 28,544.43, 2024-11 31,528.59, 2024-12 32,600.01, then 2025 restarts: 139.98 …
3,885.94. `PARTITION BY` year restarts the total each January. Filtering in the same
`SELECT` would make October's YTD 4,284.08: wrong.

**19.**
```sql
SELECT o.order_id, o.order_date, round(t.goods, 2) AS goods,
       round(avg(t.goods) OVER (ORDER BY o.order_date ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING), 2) AS avg_of_previous
FROM orders o
JOIN (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id) t
  ON t.order_id = o.order_id
WHERE o.customer_id = 3 ORDER BY o.order_date;
```
→ ␀, 1854.04, 972.00, 996.01, 773.14, 1098.11, 927.50. A frame ending at **1
PRECEDING** excludes the current row, which is "compare to history" without
self-contamination.

**20.**
```sql
SELECT first_name, hire_date, salary,
       count(*)    OVER (ORDER BY hire_date) AS headcount,
       sum(salary) OVER (ORDER BY hire_date) AS payroll
FROM employees ORDER BY hire_date;
```
→ from Sofia (1 / 185,000) to Liam (12 / 798,500).

**21.**
```sql
WITH m AS (
    SELECT date_trunc('month', o.order_date)::date AS month, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
    WHERE o.order_date < '2025-01-01' GROUP BY 1
)
SELECT to_char(month, 'YYYY-MM') AS month, round(goods, 2) AS goods,
       round(max(goods) OVER (ORDER BY month), 2) AS best_so_far,
       goods = max(goods) OVER (ORDER BY month) AS new_record
FROM m ORDER BY month;
```
→ records set in January, February, March, August (4194.10) and October (4284.08).

**22.** Part 5's sessions query → customer 3: sessions 1 (six orders) and 2 (June 2025);
customer 20: three sessions of one order each.

**23.** Part 5's fill-forward query.

**24.**
```sql
SELECT review_id, created_at::date AS reviewed_on, rating,
       round(avg(rating) OVER (ORDER BY created_at ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 2) AS rolling_3
FROM reviews WHERE product_id = 1 ORDER BY created_at;
```
→ 5.00, 4.50, 4.67, 4.00.

### Section C

**25.**
```sql
SELECT order_id, order_date, order_date - lag(order_date) OVER (ORDER BY order_date) AS days_since_previous
FROM orders WHERE customer_id = 1 ORDER BY order_date;
```
→ ␀, 81, 83, 93, 71, 189.

**26.**
```sql
SELECT first_name, department, salary,
       round(100 * salary / sum(salary) OVER (PARTITION BY department), 1) AS pct_of_dept_payroll
FROM employees WHERE department = 'Sales' ORDER BY salary DESC;
```
→ Marcus 32.0, Tom 20.3, Lucia 17.6, Omar 16.7, Liam 13.4.

**27.**
```sql
SELECT g::date AS quarter_start FROM generate_series(DATE '2025-01-01', DATE '2025-12-31', interval '3 months') AS g;
```
→ 2025-01-01, 04-01, 07-01, 10-01.

**28.**
```sql
SELECT c.first_name, c.last_name, round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS spend
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY c.customer_id, c.first_name, c.last_name
HAVING sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) > 3000
ORDER BY spend DESC;
```
→ Emily, Fatima, James, Michael, Olivia.

### Section D

**29.** The default is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, and in
`RANGE` mode "current row" means *the current row's last `ORDER BY` peer*. Both 8
January lines have the same `order_date`, so they're peers, and each one's frame
runs from the start through **both** lines: 59.98 + 89.99 = 149.97.

**30.**
```sql
WITH daily AS (SELECT order_date, count(*) AS orders FROM orders WHERE order_date BETWEEN '2024-03-01' AND '2024-04-30' GROUP BY 1)
SELECT order_date,
       sum(orders) OVER (ORDER BY order_date RANGE BETWEEN interval '6 days' PRECEDING AND CURRENT ROW) AS range_7_days,
       sum(orders) OVER (ORDER BY order_date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS rows_7
FROM daily ORDER BY order_date LIMIT 4;
```
→ on 12 March: `RANGE` 1 (only 12 March itself falls in 6–12 March), `ROWS` 3 (it counted
back through 5 and 1 March). "Orders in the past week" is the `RANGE` answer. `ROWS`
counts order **days**, however far apart they are.

**31.** `count(loyalty_tier)` counts only non-null tiers. Walking in `customer_id`
order: customer 7 (bronze) brings the count to 7; customer 8 (`NULL`) doesn't
increase it, so it stays 7; customer 9 (bronze) makes it 8. So each group is "one
customer with a tier, followed by any customers without one". In each group, the
**first** row (by `customer_id`) is the one with the tier, and `first_value(…) OVER
(PARTITION BY grp …)` copies it to the rest.

**32.** For `sum` there's an inverse (subtract the leaving row), so each step of a
sliding frame costs O(1). For `max`, removing the leaving row doesn't tell you the new
maximum without looking at the whole frame again, so PostgreSQL recomputes. The
difference shows on large partitions with long **sliding** frames (e.g. `ROWS BETWEEN
999 PRECEDING AND CURRENT ROW` over millions of rows), measured with `EXPLAIN
ANALYZE` (Day 76). Running (`UNBOUNDED PRECEDING`) frames never remove rows, so
both are cheap there.

---

## Day 49 Checklist

- [ ] I can say what the default frame is, with and without `ORDER BY`
- [ ] **I write running totals with an explicit `ROWS` frame and a unique order**
- [ ] I can build moving averages (`ROWS n PRECEDING`) and rolling time windows (`RANGE interval`)
- [ ] I know when `ROWS` vs `RANGE` vs `GROUPS` gives a different answer
- [ ] I can fix `last_value`/`nth_value` with `UNBOUNDED FOLLOWING`
- [ ] I can use `EXCLUDE` to compare a row with the others
- [ ] I compute windows before filtering, so frames see all their rows
- [ ] I can sessionize with `lag` + a running `sum`, and fill forward with a running `count`
- [ ] I know why moving `sum` is cheaper than moving `max`

---

## What's next

**Day 50 — Named windows and combining everything.** Queries today repeated `OVER
(PARTITION BY customer_id ORDER BY order_date)` over and over. The `WINDOW` clause
names a window once and reuses it, and can extend a named window with a frame. Then
the full toolkit comes together: windows over joins, CTEs feeding windows, windows
feeding filters, and the processing order that ties them all together.
