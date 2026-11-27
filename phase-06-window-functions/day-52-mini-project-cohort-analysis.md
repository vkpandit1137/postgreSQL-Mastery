# Day 52 — Mini-Project 2: Retention, Funnels, RFM and Sessions

> **Phase** 6 · Window Functions
> **Level** Confident Beginner → Intermediate
> **Time** 3–4 hours (two sittings recommended)
> **Prerequisites** Days 01–51
> **New concepts** None. You apply Phases 3–6 to four standard analyses: cohort
> retention, conversion funnels, RFM segmentation and sessionization.
> **Scoring** 40 points (8 reports × 5), plus warm-up and recall sections

---

## Why this matters

Every company with customers asks the same four questions, and a data team answers
them in SQL every week:

1. **Retention.** Of the customers we won in a period, how many are still buying one,
   two, three periods later? (Cohort analysis.)
2. **Conversion.** Where do people drop out between signing up and buying again?
   (Funnels.)
3. **Segmentation.** Who are our best customers, and who are we about to lose? (RFM:
   Recency, Frequency, Monetary.)
4. **Behaviour.** How do purchases cluster in time? (Sessionization.)

These are also classic interview case studies. Meta asks about monthly active user
retention, Snapchat about daily cohorts, and most analytics loops include a funnel
or a segmentation question. Each needs several of the tools from Phases 3–6 **in the
right order**: aggregation, gap filling, `FILTER`, ranking, `lag`, running sums and
`ntile`. That's what makes this a project and not a drill.

---

## How to take this day

- **Section A** (warm-up) builds the small pieces you'll need.
- **Section B** is the project: **eight reports, one query each** (CTEs welcome),
  5 points each, marked with the rubric at the end. You may look back at any earlier
  day's file, but not at this day's solutions.
- **Sections C and D** are recall and extensions, as on every day.

Rules for the whole project:

- "Today" is **2025-07-07** (the last order date), so results are reproducible.
- Write the **grain** of every CTE as a comment before you write it (`-- one row per
  customer`).
- Run `SET timezone = 'UTC';` first.

> **Available:** everything from Days 1–51.

---

## Section A — Warm-up (the building blocks)

1. Customers 1 and 21: their first order date and their **cohort quarter** (the
   quarter of that first order, as a `date`).
2. How many quarters after 2024-Q1 is an order placed on 2025-04-11? Compute it with
   `EXTRACT(year …) * 4 + EXTRACT(quarter …)`.
3. Employees scored 1–3 by salary with `ntile(3)` (lowest salaries = 1), with a
   tiebreaker. Show the five lowest-paid.
4. The share of all orders that were delivered, as one row: placed, delivered, %.

---

## Section B — The project: eight reports (40 points)

**Report 1 — Cohort sizes.** One row per **first-order quarter**: the number of
customers acquired, and the running total of customers acquired.

**Report 2 — Retention matrix.** One row per first-order-quarter cohort: cohort size,
then the **percentage of the cohort that ordered** in quarter 0 (the cohort quarter
itself), 1, 2, 3, 4 and 5 after it. (This is the table in every growth deck.)

**Report 3 — Monthly active customers, 2024.** One row per month of 2024 (every month
shown): active customers (placed an order that month), how many were **new** (their
first-ever order month) and how many **returning**, and the running total of customers
acquired.

**Report 4 — Customer funnel.** A four-step funnel: signed up → placed a 1st order → a
2nd → a 3rd. For each step: customers, % of the previous step, % of sign-ups. Then a
second query: review rate by number of orders placed (1, 2, 3+). Finally, the median
days from sign-up to first order, and a count of any customers whose first order came
**before** their sign-up (a data-quality check).

**Report 5 — Order-fulfilment funnel.** Placed → paid (has a **captured** payment) →
shipped (status shipped, delivered or returned) → delivered (delivered or returned) →
kept (delivered, not returned). For each step: orders, step conversion %, overall %.

**Report 6 — RFM segmentation.** Excluding cancelled and returned orders, for each
customer who has ordered: **R**ecency (days since last order), **F**requency (orders)
and **M**onetary (goods value). Score each 1–3 with `ntile(3)` (3 = best: most recent,
most frequent, highest value) and assign a segment:

| Segment | Rule (first match wins) |
|---|---|
| Champion | R=3, F=3, M=3 |
| New / one-off | R=3, F=1 |
| Loyal | R≥2 and F≥2 |
| Big spender at risk | R=1 and M=3 |
| Hibernating | R=1 |
| Needs attention | everyone else |

Report customers, goods and share of goods per segment.

**Report 7 — Shopping sessions.** Group each customer's orders into **sessions**: a new
session starts when more than **90 days** have passed since their previous order.
Report the number of sessions and customers, average orders per session, number of
multi-order sessions, and average goods per session. Then list the sessions with 3+
orders.

**Report 8 — Churn watch-list.** Customers with at least 2 kept orders (not cancelled
or returned) whose days since their last kept order exceed **twice their median gap**
between orders: name, orders, last order, days since, median gap, lifetime goods, rank
by lifetime value. Highest value first.

---

## Section C — Recall (Days 37, 44, 49, 51)

5. (Day 51) How many rows does "each customer's two most recent orders" (with
   `row_number()`) return?
6. (Day 49) Customer 6's orders with a 3-order moving average of shipping cost.
7. (Day 44) The first order of each customer from India, with `CROSS JOIN LATERAL`.
8. (Day 37) Products that appear in at least one **returned** order, with `IN (SELECT
   …)`.

## Section D — Extensions (optional)

9. Redo Report 2 by **month** instead of quarter, for the 2024-Q1 cohort only. Why is it
   so noisy, and what does that teach you about choosing a cohort grain?
10. Change Report 7's session gap from 90 to 30 and to 180 days. How sensitive is the
    answer, and how would you choose the threshold in a real product?
11. Report 6 breaks `ntile` ties by `customer_id`. Show two customers with identical
    recency or frequency who get different scores. What would a fairer scoring rule be?

---

## Traps & Gotchas (for analytics work)

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Cohorts by sign-up when the question is about purchase | Different, usually worse-looking retention | Define the cohort event explicitly (first **order**) |
| 2 | Retention over months with no data | Missing columns or `NULL`s instead of 0% | `count(*) FILTER (…)` over a fixed set of offsets |
| 3 | A funnel whose steps aren't subsets of each other | Step conversion over 100% | Each step must be a subset of the previous one; report side metrics separately |
| 4 | Cancelled/returned orders in RFM | Customers look more valuable than they are | Exclude them consistently (state the rule) |
| 5 | `ntile` on tied values | Equal customers get different scores | Tiebreak explicitly, or score by value thresholds |
| 6 | Session gap chosen arbitrarily | Session counts swing wildly | Pick it from the data (look at the gap distribution) and state it |
| 7 | `returning` (or `order`, `user`, `window`) as a bare alias | `syntax error at or near "returning"` | Reserved words need a different name or double quotes |
| 8 | "Today" = `current_date` in a historical report | Results change every day | Fix the report date as a parameter |
| 9 | Data anomalies (orders before sign-up) | Negative "days to convert" | Count them in a data-quality check, don't silently include them |

---

## Interview angles

- **Mid**: "Build a retention table." → Cohort = period of first activity; offset =
  periods since cohort; `count(DISTINCT user) FILTER (WHERE offset = k) / cohort_size`.
  Mention gap handling and cohort grain.
- **Mid**: "Where do users drop off in the funnel?" → Strictly nested steps;
  step and overall conversion with `lag` and `first_value` over the step order.
- **Senior**: "Segment customers for a marketing campaign." → RFM with `ntile`
  (or business thresholds), a first-match `CASE`, and the share of revenue per
  segment. Then discuss tie handling and whether thirds or quintiles fit the data
  size.
- **Senior**: "Define a session." → An inactivity threshold; `lag` flags a new
  session, a running `sum` numbers them. Justify the threshold from the gap
  distribution.

### 🏢 Reported in real interviews

- **Meta** (reported, Nick Singh's list; DataLemur "Active User Retention"): monthly
  active users who were also active the previous month. That's Report 3's
  new/returning split, and a one-offset slice of Report 2.
- **Snapchat** (reported): the active-user count of daily cohorts. Report 2's
  retention matrix at daily grain.
- **Amazon, Uber** (widely reported): funnel conversion ("of users who did X, how
  many did Y") and RFM-style segmentation. Reports 4–6.

---

## Solutions

### Section A

**1.**
```sql
SELECT customer_id, min(order_date) AS first_order, date_trunc('quarter', min(order_date))::date AS cohort
FROM orders WHERE customer_id IN (1, 21) GROUP BY customer_id ORDER BY 1;
```
→ 1: 2024-01-19 → 2024-01-01; 21: 2025-01-15 → 2025-01-01.

**2.**
```sql
SELECT ((EXTRACT(year FROM DATE '2025-04-11') * 4 + EXTRACT(quarter FROM DATE '2025-04-11'))
      - (EXTRACT(year FROM DATE '2024-01-01') * 4 + EXTRACT(quarter FROM DATE '2024-01-01')))::int AS quarters_later;
```
→ 5. Numbering quarters continuously (`year × 4 + quarter`) turns "quarters between"
into a subtraction, the same trick as Day 47's months for islands.

**3.**
```sql
SELECT first_name, salary, ntile(3) OVER (ORDER BY salary, employee_id) AS salary_score
FROM employees ORDER BY salary LIMIT 5;
```
→ Fatima, Chen, Liam, Ivan score 1; Grace 2 (12 people → 4 per bucket).

**4.**
```sql
WITH x AS (SELECT count(*) FILTER (WHERE status = 'delivered') AS delivered, count(*) AS placed FROM orders)
SELECT placed, delivered, round(100.0 * delivered / placed, 1) AS pct FROM x;
```
→ 60, 47, 78.3.

### Section B

**Report 1.**
```sql
WITH firsts AS (SELECT customer_id, min(order_date) AS first_order FROM orders GROUP BY customer_id)
SELECT to_char(date_trunc('quarter', first_order), 'YYYY-"Q"Q') AS cohort, count(*) AS customers,
       sum(count(*)) OVER (ORDER BY date_trunc('quarter', first_order)) AS cumulative
FROM firsts GROUP BY date_trunc('quarter', first_order) ORDER BY date_trunc('quarter', first_order);
```
```
 cohort  | customers | cumulative
---------+-----------+------------
 2024-Q1 |        11 |         11
 2024-Q2 |         6 |         17
 2024-Q3 |         1 |         18
 2025-Q1 |         1 |         19
 2025-Q2 |         1 |         20
(5 rows)
```
Acquisition was front-loaded: 17 of the 20 buyers placed their first order in the first
half of 2024. A window over a grouped query (Day 46), with no gap filling needed
because empty cohort quarters simply don't exist.

**Report 2.**
```sql
WITH firsts AS (
    -- one row per customer: their cohort quarter
    SELECT customer_id, date_trunc('quarter', min(order_date))::date AS cohort
    FROM orders GROUP BY customer_id
),
activity AS (
    -- one row per (customer, quarter offset) in which they ordered
    SELECT DISTINCT o.customer_id, f.cohort,
           ((EXTRACT(year FROM o.order_date) * 4 + EXTRACT(quarter FROM o.order_date))
          - (EXTRACT(year FROM f.cohort)     * 4 + EXTRACT(quarter FROM f.cohort)))::int AS q_offset
    FROM orders o JOIN firsts f ON f.customer_id = o.customer_id
),
sizes AS (SELECT cohort, count(*) AS cohort_size FROM firsts GROUP BY cohort)
SELECT to_char(a.cohort, 'YYYY-"Q"Q') AS cohort, s.cohort_size,
       round(100.0 * count(*) FILTER (WHERE q_offset = 0) / s.cohort_size) AS q0,
       round(100.0 * count(*) FILTER (WHERE q_offset = 1) / s.cohort_size) AS q1,
       round(100.0 * count(*) FILTER (WHERE q_offset = 2) / s.cohort_size) AS q2,
       round(100.0 * count(*) FILTER (WHERE q_offset = 3) / s.cohort_size) AS q3,
       round(100.0 * count(*) FILTER (WHERE q_offset = 4) / s.cohort_size) AS q4,
       round(100.0 * count(*) FILTER (WHERE q_offset = 5) / s.cohort_size) AS q5
FROM activity a JOIN sizes s ON s.cohort = a.cohort
GROUP BY a.cohort, s.cohort_size ORDER BY a.cohort;
```
```
 cohort  | cohort_size | q0  | q1  | q2 | q3 | q4 | q5
---------+-------------+-----+-----+----+----+----+----
 2024-Q1 |          11 | 100 |  64 | 91 | 82 |  9 | 27
 2024-Q2 |           6 | 100 |  33 | 17 |  0 | 17 | 17
 2024-Q3 |           1 | 100 | 100 |  0 |  0 |  0 |  0
 2025-Q1 |           1 | 100 |   0 |  0 |  0 |  0 |  0
 2025-Q2 |           1 | 100 |   0 |  0 |  0 |  0 |  0
(5 rows)
```
**Reading it:** of the 11 customers acquired in Q1 2024, 64% ordered again in the next
quarter, 91% two quarters later, and only 9% four quarters later (Q1 2025). The whole
business slowed in 2025, which matches Day 48's year-over-year drop. The Q2 cohort
retained far worse. Two caveats a senior analyst states out loud: **young cohorts
haven't had time** (2025-Q2 can't have a q1 yet, so its zeros mean "not yet", not
"lost"), and **tiny cohorts** (size 1) are noise. `DISTINCT` in `activity` makes a
customer count once per quarter however many orders they placed; `FILTER` makes every
offset a column, including the zeros.

**Report 3.**
```sql
WITH firsts AS (SELECT customer_id, min(order_date) AS first_order FROM orders GROUP BY customer_id),
months AS (SELECT g::date AS month FROM generate_series(DATE '2024-01-01', DATE '2024-12-01', interval '1 month') AS g),
act AS (
    -- one row per (month, active customer)
    SELECT DISTINCT date_trunc('month', o.order_date)::date AS month, o.customer_id,
           date_trunc('month', f.first_order)::date = date_trunc('month', o.order_date)::date AS is_new
    FROM orders o JOIN firsts f ON f.customer_id = o.customer_id
),
m AS (
    SELECT mo.month, count(a.customer_id) AS active,
           count(a.customer_id) FILTER (WHERE a.is_new) AS new_customers,
           count(a.customer_id) FILTER (WHERE NOT a.is_new) AS returning_customers
    FROM months mo LEFT JOIN act a ON a.month = mo.month GROUP BY mo.month
)
SELECT to_char(month, 'YYYY-MM') AS month, active, new_customers, returning_customers,
       sum(new_customers) OVER (ORDER BY month ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS customers_to_date
FROM m ORDER BY month;
```
```
  month  | active | new_customers | returning_customers | customers_to_date
---------+--------+---------------+---------------------+-------------------
 2024-01 |      4 |             4 |                   0 |                 4
 2024-02 |      4 |             4 |                   0 |                 8
 2024-03 |      5 |             3 |                   2 |                11
 2024-04 |      5 |             3 |                   2 |                14
 2024-05 |      4 |             1 |                   3 |                15
 2024-06 |      4 |             2 |                   2 |                17
 2024-07 |      5 |             1 |                   4 |                18
 2024-08 |      4 |             0 |                   4 |                18
 2024-09 |      4 |             0 |                   4 |                18
 2024-10 |      4 |             0 |                   4 |                18
 2024-11 |      5 |             0 |                   5 |                18
 2024-12 |      4 |             0 |                   4 |                18
(12 rows)
```
From August on, **no new customers**: the whole second half of 2024 ran on returning
buyers. That's a headline finding. The column is `returning_customers`, not
`returning`, because `RETURNING` is a reserved word (it's the clause that makes
`INSERT`/`UPDATE`/`DELETE` hand back the rows they changed, Day 59). As a bare alias it
gives `syntax error at or near "returning"`.

**Report 4.**
```sql
WITH per_customer AS (
    SELECT c.customer_id, count(o.order_id) AS orders,
           EXISTS (SELECT 1 FROM reviews r WHERE r.customer_id = c.customer_id) AS reviewed
    FROM customers c LEFT JOIN orders o ON o.customer_id = c.customer_id
    GROUP BY c.customer_id
),
steps AS (
    SELECT 1 AS step, 'signed up' AS stage, count(*) AS customers FROM per_customer
    UNION ALL SELECT 2, 'placed 1st order', count(*) FILTER (WHERE orders >= 1) FROM per_customer
    UNION ALL SELECT 3, 'placed 2nd order', count(*) FILTER (WHERE orders >= 2) FROM per_customer
    UNION ALL SELECT 4, 'placed 3rd order', count(*) FILTER (WHERE orders >= 3) FROM per_customer
)
SELECT step, stage, customers,
       round(100.0 * customers / lag(customers) OVER (ORDER BY step), 1) AS pct_of_previous,
       round(100.0 * customers / first_value(customers) OVER (ORDER BY step), 1) AS pct_of_signups
FROM steps ORDER BY step;
```
```
 step |      stage       | customers | pct_of_previous | pct_of_signups
------+------------------+-----------+-----------------+----------------
    1 | signed up        |        24 |               ␀ |          100.0
    2 | placed 1st order |        20 |            83.3 |           83.3
    3 | placed 2nd order |        15 |            75.0 |           62.5
    4 | placed 3rd order |        12 |            80.0 |           50.0
(4 rows)
```
Review rate by orders placed:
```sql
WITH per_customer AS (
    SELECT c.customer_id, count(o.order_id) AS orders,
           EXISTS (SELECT 1 FROM reviews r WHERE r.customer_id = c.customer_id) AS reviewed
    FROM customers c LEFT JOIN orders o ON o.customer_id = c.customer_id GROUP BY c.customer_id
)
SELECT CASE WHEN orders >= 3 THEN '3+' ELSE orders::text END AS orders_placed,
       count(*) AS customers, count(*) FILTER (WHERE reviewed) AS reviewers,
       round(100.0 * count(*) FILTER (WHERE reviewed) / count(*), 1) AS review_rate
FROM per_customer WHERE orders >= 1 GROUP BY 1 ORDER BY 1;
```
→ 1 order: 1 of 5 reviewed (20%); 2 orders: 3 of 3; 3+: 12 of 12. Reviewing tracks
engagement. Time to convert:
```sql
SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY f.first_order - c.signup_date) AS median_days_to_first_order,
       count(*) FILTER (WHERE f.first_order < c.signup_date) AS ordered_before_signup
FROM customers c
JOIN (SELECT customer_id, min(order_date) AS first_order FROM orders GROUP BY customer_id) f ON f.customer_id = c.customer_id;
```
→ median 244 days; **1** customer ordered before signing up (Fatima Al-Sayed, the
anomaly from Day 29). A first draft that put "wrote a review" as step 5 of the funnel
got 16 customers, "133% of step 4", because reviewers aren't a **subset** of
third-time buyers. Funnel steps must nest; everything else is a side metric.

**Report 5.**
```sql
WITH o AS (
    SELECT o.order_id, o.status,
           EXISTS (SELECT 1 FROM payments p WHERE p.order_id = o.order_id AND p.status = 'captured') AS paid
    FROM orders o
),
steps AS (
    SELECT 1 AS step, 'placed' AS stage, count(*) AS orders FROM o
    UNION ALL SELECT 2, 'paid', count(*) FILTER (WHERE paid) FROM o
    UNION ALL SELECT 3, 'shipped', count(*) FILTER (WHERE paid AND status IN ('shipped', 'delivered', 'returned')) FROM o
    UNION ALL SELECT 4, 'delivered', count(*) FILTER (WHERE paid AND status IN ('delivered', 'returned')) FROM o
    UNION ALL SELECT 5, 'kept (not returned)', count(*) FILTER (WHERE paid AND status = 'delivered') FROM o
)
SELECT step, stage, orders,
       round(100.0 * orders / lag(orders) OVER (ORDER BY step), 1) AS step_conversion,
       round(100.0 * orders / first_value(orders) OVER (ORDER BY step), 1) AS overall
FROM steps ORDER BY step;
```
```
 step |        stage        | orders | step_conversion | overall
------+---------------------+--------+-----------------+---------
    1 | placed              |     60 |               ␀ |   100.0
    2 | paid                |     54 |            90.0 |    90.0
    3 | shipped             |     52 |            96.3 |    86.7
    4 | delivered           |     49 |            94.2 |    81.7
    5 | kept (not returned) |     47 |            95.9 |    78.3
(5 rows)
```
The biggest leak is placed → paid (the 3 pending and 3 cancelled orders). Every later
step includes `paid AND …` so the steps nest, and "delivered" includes `returned`
(an order must be delivered to be returned). The 78.3% matches Section A #4: the
funnel's end reconciles with the source table.

**Report 6.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id),
rfm AS (
    -- one row per customer with a kept order
    SELECT o.customer_id,
           DATE '2025-07-07' - max(o.order_date) AS recency_days,
           count(*) AS frequency,
           sum(og.goods) AS monetary
    FROM orders o JOIN og ON og.order_id = o.order_id
    WHERE o.status NOT IN ('cancelled', 'returned')
    GROUP BY o.customer_id
),
scored AS (
    SELECT *,
           ntile(3) OVER (ORDER BY recency_days DESC, customer_id) AS r,
           ntile(3) OVER (ORDER BY frequency, customer_id)         AS f,
           ntile(3) OVER (ORDER BY monetary, customer_id)          AS m
    FROM rfm
),
seg AS (
    SELECT *,
           CASE WHEN r = 3 AND f = 3 AND m = 3 THEN 'Champion'
                WHEN r = 3 AND f = 1            THEN 'New / one-off'
                WHEN r >= 2 AND f >= 2          THEN 'Loyal'
                WHEN r = 1 AND m = 3            THEN 'Big spender at risk'
                WHEN r = 1                      THEN 'Hibernating'
                ELSE 'Needs attention' END AS segment
    FROM scored
)
SELECT segment, count(*) AS customers, round(sum(monetary), 2) AS goods,
       round(100 * sum(monetary) / sum(sum(monetary)) OVER (), 1) AS pct_of_goods
FROM seg GROUP BY segment ORDER BY goods DESC;
```
```
       segment       | customers |  goods   | pct_of_goods
---------------------+-----------+----------+--------------
 Champion            |         3 | 14973.29 |         44.4
 Loyal               |         6 | 10857.77 |         32.2
 Hibernating         |         6 |  4727.92 |         14.0
 Big spender at risk |         1 |  2104.99 |          6.2
 Needs attention     |         2 |   976.98 |          2.9
 New / one-off       |         1 |   100.00 |          0.3
(6 rows)
```
Three Champions (Emily, Fatima, James) hold 44% of kept goods; the one "big spender at
risk" is Yuki (last order 234 days ago, 2,104.99 spent), the obvious first call for a
win-back campaign. Recency is ordered `DESC` so the **most recent** customers
(fewest days) get the **highest** score. `ntile` runs over 19 customers, so the
buckets are 7/6/6. The `CASE` is first-match (Day 17), so rule order matters.

**Report 7.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id),
flags AS (
    -- one row per order, flagged if it starts a session
    SELECT o.customer_id, o.order_id, o.order_date, og.goods,
           CASE WHEN lag(o.order_date) OVER w IS NULL OR o.order_date - lag(o.order_date) OVER w > 90
                THEN 1 ELSE 0 END AS new_session
    FROM orders o JOIN og ON og.order_id = o.order_id
    WINDOW w AS (PARTITION BY o.customer_id ORDER BY o.order_date, o.order_id)
),
sessions AS (
    SELECT *, sum(new_session) OVER (PARTITION BY customer_id ORDER BY order_date, order_id
                                     ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS session_no
    FROM flags
),
per_session AS (
    -- one row per (customer, session)
    SELECT customer_id, session_no, count(*) AS orders, min(order_date) AS started, max(order_date) AS ended, sum(goods) AS goods
    FROM sessions GROUP BY customer_id, session_no
)
SELECT count(*) AS sessions, count(DISTINCT customer_id) AS customers,
       round(avg(orders), 2) AS avg_orders_per_session,
       count(*) FILTER (WHERE orders > 1) AS multi_order_sessions,
       round(avg(goods), 2) AS avg_session_goods
FROM per_session;
```
```
 sessions | customers | avg_orders_per_session | multi_order_sessions | avg_session_goods
----------+-----------+------------------------+----------------------+-------------------
       46 |        20 |                   1.30 |                    6 |            793.17
(1 row)
```
Replacing the final `SELECT` with a list of `per_session` rows where `orders >= 3`
gives: Emily session 1 (6 orders, Jan–Dec 2024), Michael (4), Anna (3), James (3).
Most customers' orders are more than 90 days apart, so most sessions are a single
order. That says as much about the threshold as about the customers (Section D #10).

**Report 8.**
```sql
WITH g AS (
    SELECT customer_id, order_date,
           order_date - lag(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS gap
    FROM orders WHERE status NOT IN ('cancelled', 'returned')
),
stats AS (
    SELECT customer_id, max(order_date) AS last_order, count(*) AS orders,
           percentile_cont(0.5) WITHIN GROUP (ORDER BY gap) AS median_gap
    FROM g GROUP BY customer_id
),
og AS (
    SELECT o.customer_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS lifetime
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
    WHERE o.status NOT IN ('cancelled', 'returned') GROUP BY o.customer_id
)
SELECT c.first_name, c.last_name, s.orders, s.last_order, DATE '2025-07-07' - s.last_order AS days_since,
       round(s.median_gap::numeric, 1) AS median_gap, round(og.lifetime, 2) AS lifetime,
       rank() OVER (ORDER BY og.lifetime DESC) AS value_rank
FROM stats s
JOIN customers c ON c.customer_id = s.customer_id
JOIN og         ON og.customer_id = s.customer_id
WHERE s.orders >= 2 AND DATE '2025-07-07' - s.last_order > 2 * s.median_gap
ORDER BY og.lifetime DESC;
```
```
 first_name | last_name | orders | last_order | days_since | median_gap | lifetime | value_rank
------------+-----------+--------+------------+------------+------------+----------+------------
 Michael    | O'Connor  |      4 | 2024-11-29 |        220 |       87.0 |  3612.39 |          1
 Olivia     | Brown     |      3 | 2024-11-22 |        227 |      104.0 |  2944.10 |          2
 Ingrid     | Nilsson   |      3 | 2024-11-01 |        248 |      117.0 |  1471.07 |          3
(3 rows)
```
A **personal** threshold (twice each customer's own median gap) catches Michael, who
normally orders every ~87 days and has been silent for 220. A flat 180-day rule
(Day 48 #23) flags 12 people and can't tell a frequent buyer who's gone quiet from
someone who always orders twice a year. The median comes from a window-built gap
series (`lag`) fed into an ordered-set aggregate (`percentile_cont`, which can't
itself be a window: Day 46).

### Section C

**5.**
```sql
WITH r AS (SELECT customer_id, order_id,
                  row_number() OVER (PARTITION BY customer_id ORDER BY order_date DESC, order_id DESC) AS rn
           FROM orders)
SELECT count(*) FROM r WHERE rn <= 2;
```
→ 35 (15 customers × 2 + 5 customers with one order).

**6.**
```sql
SELECT order_id, order_date,
       round(avg(shipping_cost) OVER (ORDER BY order_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 2) AS ma3
FROM orders WHERE customer_id = 6 ORDER BY order_date;
```
→ 4.99, 4.99, 3.33, 3.33, 3.33, 4.99 (order 19 shipped free).

**7.**
```sql
SELECT c.first_name, t.order_id, t.order_date
FROM customers c
CROSS JOIN LATERAL (SELECT order_id, order_date FROM orders o WHERE o.customer_id = c.customer_id ORDER BY order_date LIMIT 1) t
WHERE c.country = 'India' ORDER BY 1;
```
→ Rajesh, order 5 (2024-02-02). (Arjun, also from India, has never ordered, so the
`CROSS JOIN LATERAL` drops him.)

**8.**
```sql
SELECT product_name FROM products p
WHERE p.product_id IN (SELECT oi.product_id FROM order_items oi JOIN orders o ON o.order_id = oi.order_id
                       WHERE o.status = 'returned')
ORDER BY 1;
```
→ Noise Cancelling Headphones, Standing Desk.

### Section D

**9.** Monthly offsets for 11 customers mostly show 0–2 customers per cell, so one
purchase swings a cell by 9 percentage points. **Choose the cohort grain so that cells
hold enough people**: here quarters, in a large product weeks or days. Retention
curves are only meaningful when cohorts are large and old enough.

**10.** Change `> 90` in Report 7. At 30 days almost every order is its own session; at
180 days most customers collapse into one or two sessions. Choose the threshold from
the data: look at the distribution of gaps (Day 48 `lag` + Day 23 percentiles) for a
natural break. In web analytics, 30 minutes of inactivity is the industry
convention.

**11.** From the scored rows: **Tom and Laura both have 2 orders**, but Tom gets F = 2
and Laura F = 1; **Fatima and Grace both have 3 orders**, but Fatima gets F = 3 and Grace
F = 2. Each pair straddles an `ntile` boundary, and the `customer_id` tiebreaker decided
who went up. Fairer: score by **value thresholds** with `CASE` (e.g. F = 3 if ≥ 4 orders,
2 if 2–3, 1 if 1), or derive scores from `percent_rank()`, which gives tied values the
same rank. With 19 customers, thirds are coarse either way; real RFM uses quintiles
over thousands of customers.

---

## Scoring (Section B)

Each report out of 5:

| Points | Criterion |
|---|---|
| 2 | Correct numbers (they match the solution **and** reconcile with source-table totals) |
| 1 | Correct grain at every step: no double counting, `DISTINCT` where a customer must count once |
| 1 | Correct definitions: nested funnel steps, recency direction, exclusions stated and applied consistently |
| 1 | Readable: CTEs named by grain, grain comments, named columns |

Reports: 1 ___ 2 ___ 3 ___ 4 ___ 5 ___ 6 ___ 7 ___ 8 ___ → **_____ / 40**

| Score | Verdict |
|---|---|
| 36–40 | Excellent. This is professional analytics work. |
| 30–35 | Pass. Fix what you missed, then start Phase 7. |
| 20–29 | Rework the reports you lost points on before Day 53. |
| < 20 | Redo Days 46–49, then this project. |

**Special rule:** a funnel with a step above 100%, or a retention cell above 100%, scores
that report **0**. In a real job it would reach a board deck.

---

## Phase 6 retrospective

### The rules you should now hold without thinking

1. A window function keeps every row; `GROUP BY` collapses them. Choose by the shape
   of the answer.
2. Windows run after `WHERE`/`GROUP BY`/`HAVING` and before `ORDER BY`/`LIMIT`, so
   filter on them in an outer query.
3. `sum(sum(x)) OVER ()` gives percent-of-total over grouped rows.
4. `row_number` for exactly N, `rank` for top N with ties, `dense_rank` for Nth-highest
   value. Ask about ties.
5. Every `row_number()` that selects rows needs a unique ordering.
6. `lag` means "previous **row**": gap-fill periods first, and compute before
   filtering.
7. With `ORDER BY`, the default frame ends at the current row (and its peers). Write
   `ROWS BETWEEN …` explicitly for running totals, and `UNBOUNDED FOLLOWING` for
   `last_value`.
8. `RANGE interval` measures time; `ROWS n` counts rows.
9. Sessions = `lag` flag + running `sum`; streaks = value − `row_number`.
10. Name shared windows; each distinct window spec costs a sort.

---

## Where you are

You can now answer essentially any **read** question on a relational schema: filter,
join, aggregate, nest, recurse, and analyse rows in context. That's the full query
language most analysts and many engineers use day to day.

But everything so far has been **reading** a schema someone else designed and loaded.
Phase 7 turns you from a consumer of schemas into an author of them: creating tables,
choosing types, enforcing rules with constraints, writing data safely, changing
schemas without downtime, and the theory of good design (normalization), which is
where database interviews at every level spend much of their time.

---

## What's next

**Phase 7 — DDL & Data Modeling (Days 53–65).**

**Day 53 — `CREATE TABLE` and choosing types.** You'll re-read
`datasets/01_schema.sql`, the file you ran blind on Day 3 (R4's one exception), and
understand every line. It starts with `CREATE TABLE`, `text` vs `varchar`, `numeric` vs
`float` for money, and why `timestamptz` is the default choice for time.
