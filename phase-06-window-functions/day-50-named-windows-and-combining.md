# Day 50 — Window Functions, Part 5: Named Windows and Putting It All Together

> **Phase** 6 · Window Functions
> **Level** Confident Beginner
> **Time** 90–120 minutes
> **Prerequisites** Days 01–49
> **New concepts** The `WINDOW` clause · `OVER w` · extending a named window (`OVER (w ROWS …)`, `WINDOW b AS (a ORDER BY …)`) and the override rules · where `WINDOW` goes in a query · windows over joins and grouped rows · window → aggregate and aggregate → window → filter pipelines · the same-ordering guarantee for equivalent windows · one sort vs several (👀 `EXPLAIN`) · a pattern catalogue for interviews · when **not** to use a window function

---

## Why this matters

After four days of window functions you've written the same clause again and again:

```
row_number()      OVER (PARTITION BY customer_id ORDER BY order_date)
lag(order_date)   OVER (PARTITION BY customer_id ORDER BY order_date)
count(*)          OVER (PARTITION BY customer_id ORDER BY order_date)
```

It's hard to read and easy to get subtly wrong: change one copy and forget the
others, and two columns that should agree silently don't. The `WINDOW` clause
**names** a window definition once and lets every function refer to it.

Today is also where Phase 6 comes together. Real analytical queries chain the steps:
join → aggregate → window → filter → aggregate again, often across several CTEs.
Knowing the **order** those steps run in, and which step each part of a question
belongs to, is what separates a candidate who has memorised `ROW_NUMBER` from one
who can solve an unseen problem in an interview.

---

## Part 1 — The `WINDOW` clause

```sql
SELECT o.order_id, o.order_date,
       row_number()      OVER w AS nth,
       lag(o.order_date) OVER w AS prev_date,
       count(*)          OVER w AS running_orders
FROM orders o
WHERE o.customer_id = 1
WINDOW w AS (PARTITION BY o.customer_id ORDER BY o.order_date)
ORDER BY o.order_date;
```

```
 order_id | order_date | nth | prev_date  | running_orders
----------+------------+-----+------------+----------------
        3 | 2024-01-19 |   1 | ␀          |              1
       15 | 2024-04-09 |   2 | 2024-01-19 |              2
       27 | 2024-07-01 |   3 | 2024-04-09 |              3
       40 | 2024-10-02 |   4 | 2024-07-01 |              4
       50 | 2024-12-12 |   5 | 2024-10-02 |              5
       59 | 2025-06-19 |   6 | 2024-12-12 |              6
(6 rows)
```

**What happened.** `WINDOW w AS (…)` defines a window called `w`. `OVER w` (no
parentheses) uses it as-is. The result is identical to writing the full definition
three times.

**Where it goes**: after `HAVING` and before `ORDER BY`:

```
SELECT … FROM … WHERE … GROUP BY … HAVING … WINDOW … ORDER BY … LIMIT …
```

Put it after `ORDER BY` and you get `syntax error at or near "WINDOW"`. Several
windows are separated by commas: `WINDOW a AS (…), b AS (…)`. The docs add that a
named window you never use *"is simply ignored"*.

---

## Part 2 — Extending a named window

A named window is a starting point you can **add to**, within limits.

### Adding a frame: `OVER (w ROWS …)`

```sql
SELECT o.order_id, o.order_date, round(t.goods, 2) AS goods,
       round(sum(t.goods) OVER (w ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW), 2) AS running,
       round(avg(t.goods) OVER (w ROWS BETWEEN 1 PRECEDING AND CURRENT ROW), 2) AS avg_last_2,
       first_value(o.order_date) OVER w AS first_order
FROM orders o
JOIN (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id) t
  ON t.order_id = o.order_id
WHERE o.customer_id = 3
WINDOW w AS (PARTITION BY o.customer_id ORDER BY o.order_date)
ORDER BY o.order_date;
```

```
 order_id | order_date |  goods  | running | avg_last_2 | first_order
----------+------------+---------+---------+------------+-------------
        2 | 2024-01-12 | 1854.04 | 1854.04 |    1854.04 | 2024-01-12
       12 | 2024-03-18 |   89.95 | 1943.99 |     972.00 | 2024-01-12
       21 | 2024-05-19 | 1044.05 | 2988.04 |     567.00 | 2024-01-12
       31 | 2024-07-29 |  104.50 | 3092.54 |     574.28 | 2024-01-12
       41 | 2024-10-10 | 2398.00 | 5490.54 |    1251.25 | 2024-01-12
       49 | 2024-12-05 |   74.45 | 5564.99 |    1236.23 | 2024-01-12
       58 | 2025-06-02 |   59.99 | 5624.98 |      67.22 | 2024-01-12
(7 rows)
```

One partition-and-order definition, three different frames on top of it.

### Building one named window from another

```sql
SELECT first_name, department, salary,
       round(avg(salary) OVER dept, 2) AS dept_avg,
       rank() OVER dept_by_salary AS rank_in_dept
FROM employees
WINDOW dept AS (PARTITION BY department),
       dept_by_salary AS (dept ORDER BY salary DESC)
ORDER BY department, rank_in_dept;
```

→ 12 rows: each employee with their department average (no `ORDER BY`, so the whole
department) and their rank within it. `dept_by_salary` **inherits** `dept`'s
partitioning and adds an order.

### The override rules

The docs: a window built on another *"copies its partitioning clause from that
entry, as well as its ordering clause if any. In this case the new window cannot
specify its own `PARTITION BY` clause, and it can specify `ORDER BY` only if the
copied window does not have one. The new window always uses its own frame clause; the
copied window must not specify a frame clause."*

Each rule, triggered:

| You wrote | PostgreSQL 16 says |
|---|---|
| `OVER (w PARTITION BY manager_id …)` where `w` has a `PARTITION BY` | `cannot override PARTITION BY clause of window "w"` |
| `OVER (w ORDER BY first_name)` where `w` has an `ORDER BY` | `cannot override ORDER BY clause of window "w"` |
| `OVER (w)` where `w` has a frame (`ROWS 1 PRECEDING`) | `cannot copy window "w" because it has a frame clause` |
| `OVER nope` with no such window | `window "nope" does not exist` |
| `WINDOW b AS (a …), a AS (…)` (forward reference) | `window "a" does not exist` |

The third row hides a subtlety the docs point out: *"`OVER wname` is not exactly
equivalent to `OVER (wname ...)`; the latter implies copying and modifying the
window definition, and will be rejected if the referenced window specification
includes a frame clause."* So a window **with** a frame can be used only bare: `OVER
w` works, `OVER (w)` doesn't.

> **Rule of thumb:** name the **partition + order** once; add **frames** at the
> point of use.

---

## Part 3 — Combining everything: the pipeline

Every step of an analytical query belongs to a stage, and the stages run in a fixed
order (Day 46):

```
FROM/JOIN → WHERE → GROUP BY → HAVING → WINDOW functions → SELECT → DISTINCT → ORDER BY → LIMIT
```

A CTE boundary lets you **restart** the pipeline: its output becomes a new `FROM`.
Three patterns cover most interview questions.

### Pattern 1 — join, then window, then filter

"In each of four countries, the single biggest order, with where it sits in that
customer's history":

```sql
WITH og AS (
    SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id
),
enriched AS (
    SELECT c.country, c.first_name, o.order_id, o.order_date, og.goods,
           row_number() OVER by_cust_date AS nth_order,
           og.goods - lag(og.goods) OVER by_cust_date AS change_vs_prev,
           sum(og.goods) OVER (by_cust_date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS lifetime_so_far,
           rank() OVER (PARTITION BY c.country ORDER BY og.goods DESC) AS rank_in_country
    FROM orders o
    JOIN customers c ON c.customer_id = o.customer_id
    JOIN og ON og.order_id = o.order_id
    WINDOW by_cust_date AS (PARTITION BY o.customer_id ORDER BY o.order_date, o.order_id)
)
SELECT country, first_name, order_id, order_date, round(goods, 2) AS goods, nth_order,
       round(change_vs_prev, 2) AS change_vs_prev, round(lifetime_so_far, 2) AS lifetime_so_far
FROM enriched
WHERE rank_in_country = 1 AND country IN ('Germany', 'UK', 'USA', 'UAE')
ORDER BY goods DESC;
```

```
 country | first_name | order_id | order_date |  goods  | nth_order | change_vs_prev | lifetime_so_far
---------+------------+----------+------------+---------+-----------+----------------+-----------------
 USA     | Emily      |       41 | 2024-10-10 | 2398.00 |         5 |        2293.50 |         5490.54
 UAE     | Fatima     |       25 | 2024-06-16 | 2328.00 |         1 |              ␀ |         2328.00
 UK      | James      |       56 | 2025-04-28 | 1899.00 |         6 |        1540.80 |         4494.21
 Germany | Anna       |       40 | 2024-10-02 |  498.00 |         4 |         308.02 |         1057.40
(4 rows)
```

Five window computations over **two different** partitionings (per customer, per
country) in one `SELECT`, then a filter outside. Note that the country filter is
**outside** too. Inside, it would be applied before the per-customer windows, which is
harmless here (a customer's orders all belong to one country) but a habit worth
avoiding.

### Pattern 2 — window, then aggregate

"Average order value by order number: first orders, second orders, …":

```sql
WITH ranked AS (
    SELECT o.customer_id, o.order_id,
           row_number() OVER (PARTITION BY o.customer_id ORDER BY o.order_date, o.order_id) AS nth
    FROM orders o
),
og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id)
SELECT r.nth AS order_number, count(*) AS customers, round(avg(og.goods), 2) AS avg_goods
FROM ranked r JOIN og ON og.order_id = r.order_id
GROUP BY r.nth ORDER BY r.nth;
```

```
 order_number | customers | avg_goods
--------------+-----------+-----------
            1 |        20 |    672.22
            2 |        15 |    505.00
            3 |        12 |    475.95
            4 |         6 |    729.76
            5 |         3 |   1031.40
            6 |         3 |    740.82
            7 |         1 |     59.99
(7 rows)
```

You can't `GROUP BY` a window result in the same query (windows run **after**
`GROUP BY`), so the window goes in a CTE and the next stage groups its output. The
`customers` column is a retention curve in miniature: 20 customers placed a first
order, 15 a second, 12 a third.

### Pattern 3 — aggregate, then window, then filter, then aggregate

"How many months was each customer the top spender (2024)?":

```sql
WITH monthly AS (
    SELECT date_trunc('month', o.order_date)::date AS month, o.customer_id,
           sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
    WHERE o.order_date < '2025-01-01'
    GROUP BY 1, 2
),
r AS (SELECT month, customer_id, goods, rank() OVER (PARTITION BY month ORDER BY goods DESC) AS rk FROM monthly)
SELECT c.first_name, count(*) AS months_as_top_customer
FROM r JOIN customers c ON c.customer_id = r.customer_id
WHERE r.rk = 1 GROUP BY c.customer_id, c.first_name ORDER BY 2 DESC, 1;
```

```
 first_name | months_as_top_customer
------------+------------------------
 Emily      |                      3
 Michael    |                      2
 Fatima     |                      1
 Grace      |                      1
 James      |                      1
 Laura      |                      1
 Liu        |                      1
 Olivia     |                      1
 Yuki       |                      1
(9 rows)
```

Four stages: aggregate per (month, customer) → rank within month → keep rank 1 →
count per customer. Written as CTEs it reads as the sentence it answers. That's the
real skill: **decompose the question into stages, then give each stage its own
CTE.**

---

## Part 4 — Consistency and cost

### The same-ordering guarantee

When `row_number()` and `lag()` both order by `price DESC` and two products tie, will
`lag` see the tie in the same order that `row_number` numbered it? The docs (7.2.5):
*"all the window functions having equivalent `PARTITION BY` and `ORDER BY` clauses in
their window definitions are guaranteed to see the same ordering of the input rows,
even if the `ORDER BY` does not uniquely determine the ordering. However, no
guarantees are made about the evaluation of functions having different `PARTITION BY`
or `ORDER BY` specifications."*

```sql
SELECT product_name, price,
       row_number() OVER w AS rn,
       lag(product_name) OVER w AS previous_in_order
FROM products WHERE price BETWEEN 190 AND 450
WINDOW w AS (ORDER BY price DESC)
ORDER BY rn;
```

```
        product_name         | price  | rn | previous_in_order
-----------------------------+--------+----+-------------------
 Tablet 10                   | 429.00 |  1 | ␀
 Old Phone 2020              | 299.00 |  2 | Tablet 10
 Office Chair                | 249.00 |  3 | Old Phone 2020
 Smart Watch                 | 249.00 |  4 | Office Chair
 Noise Cancelling Headphones | 199.00 |  5 | Smart Watch
(5 rows)
```

Whichever 249.00 product came first, `rn` and `lag` agree on it, because they share
one window. A shared `WINDOW` doesn't just save typing; it keeps related columns
**consistent**. (The docs also warn that the output happens to come out sorted by one
of the windows, but *"it is not recommended to rely on this"*. Always write the final
`ORDER BY`.)

### 👀 One sort or several

```sql
EXPLAIN (COSTS OFF)
SELECT row_number() OVER w, lag(order_date) OVER w FROM orders WINDOW w AS (PARTITION BY customer_id ORDER BY order_date);
```

```
                QUERY PLAN
-------------------------------------------
 WindowAgg
   ->  Sort
         Sort Key: customer_id, order_date
         ->  Seq Scan on orders
(4 rows)
```

```sql
EXPLAIN (COSTS OFF)
SELECT row_number() OVER (PARTITION BY customer_id ORDER BY order_date),
       rank() OVER (ORDER BY shipping_cost DESC) FROM orders;
```

```
                    QUERY PLAN
--------------------------------------------------
 WindowAgg
   ->  Sort
         Sort Key: customer_id, order_date
         ->  WindowAgg
               ->  Sort
                     Sort Key: shipping_cost DESC
                     ->  Seq Scan on orders
(7 rows)
```

Functions sharing a window are computed in **one** `WindowAgg` after **one** sort.
Each different partition/order needs its **own** sort and `WindowAgg`, which on a big
table means another full sort. When several columns can share a window, let them.
(`EXPLAIN` is Day 75.)

---

## Part 5 — Pattern catalogue

Most window questions in interviews are one of these. You've written every one of
them this week.

| Question shape | Pattern | Day |
|---|---|---|
| Value next to its group's total/average/share | `agg(x) OVER (PARTITION BY g)`; `x / sum(x) OVER (…)` | 46 |
| Percent of total over grouped rows | `sum(x) / sum(sum(x)) OVER ()` | 46 |
| Top N per group | rank in CTE (`row_number`/`rank`/`dense_rank`), filter `<= N` | 47 |
| Nth highest value | `dense_rank() = N` | 47 |
| Keep one row per key (de-duplicate) | `row_number() OVER (PARTITION BY key ORDER BY …) = 1` | 47 |
| Buckets / percentiles | `ntile`, `percent_rank`, `cume_dist` | 47 |
| Streaks / consecutive runs | gaps-and-islands: `value − row_number()` | 47 |
| Previous/next value, gap since last | `lag` / `lead` | 48 |
| Period-over-period change | gap-fill, then `lag`; filter outside | 48 |
| First/last in group | `first_value`; `last_value` with a full frame | 48–49 |
| Running total / YTD | `sum … ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` | 49 |
| Moving average / rolling window | `ROWS n PRECEDING`; `RANGE interval …` | 49 |
| Sessions | `lag` flag + running `sum` | 49 |
| Fill forward | running `count(x)` as group + `first_value` | 49 |

### When **not** to use a window function

- **You want one row per group.** That's `GROUP BY`. A window repeats the group value
  on every detail row, and `DISTINCT` on top of it is a smell.
- **Top-N per group on a huge table with a supporting index.** `LATERAL … LIMIT`
  (Day 44) can read N rows per group instead of sorting everything.
- **A single lookup** ("this customer's latest order"). A plain `ORDER BY … LIMIT
  1` or `DISTINCT ON` (Day 5) is simpler.
- **Existence checks.** `EXISTS` (Day 38), not `count(*) OVER (…) > 0`.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | `WINDOW` after `ORDER BY` | Syntax error | `… HAVING … WINDOW … ORDER BY …` |
| 2 | Overriding a named window's `PARTITION BY` or `ORDER BY` | `cannot override … clause of window` | Define a new window, or build on one without that clause |
| 3 | `OVER (w)` when `w` has a frame | `cannot copy window … because it has a frame clause` | `OVER w`, or keep frames out of named windows |
| 4 | Copy-pasted `OVER (…)` clauses edited inconsistently | Columns that should agree don't | One named window |
| 5 | Two different windows for columns that must agree on tie order | No guarantee they see ties the same way | Share one window (docs 7.2.5) |
| 6 | Grouping by a window result in the same query | Not allowed; windows run after `GROUP BY` | Window in a CTE, `GROUP BY` outside |
| 7 | Relying on the output coming out sorted | Not guaranteed | Always add `ORDER BY` |
| 8 | Many distinct window specs on a big table | One sort per spec | Reuse windows; pre-aggregate |

---

## Interview angles

- **Junior**: "What does the `WINDOW` clause do?" → Names a window definition
  once so several window functions can share it.
- **Mid**: "Break this question into steps: 'for each month, the customer who spent
  most, then how often each customer was top'." → Part 3, Pattern 3: aggregate,
  rank, filter, aggregate, one CTE per stage.
- **Mid**: "Why can't you `GROUP BY` a `ROW_NUMBER()`?" → Window functions are
  evaluated after `GROUP BY`/`HAVING`; use a CTE.
- **Senior**: "This report has eight window functions and is slow. Where do you
  look?" → Count the distinct `PARTITION BY`/`ORDER BY` specs: each needs a sort
  (visible as separate `WindowAgg` + `Sort` nodes in `EXPLAIN`). Consolidate them,
  pre-aggregate before windowing, and consider an index that supplies the order
  (Phase 9).
- **Senior**: "Can two window functions with the same `ORDER BY` disagree on tied
  rows?" → Not if their `PARTITION BY` and `ORDER BY` are equivalent: PostgreSQL
  guarantees the same ordering. Different specs have no such guarantee.

### 🏢 Reported in real interviews

- **Twitter** (reported, Nick Singh's list): "rank users by total session duration
  for each session type". Aggregate per (type, user), then `rank() OVER (PARTITION
  BY type …)`. Problem 11 recasts it as ranking customers by captured amount per
  payment method.
- **Spotify** (DataLemur, "Top 5 Artists"): count each artist's songs in the top-10
  chart, `dense_rank` the counts, and keep ranks ≤ 5. A join → aggregate → window →
  filter pipeline. Problem 12 recasts it on suppliers by units sold.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| EXPLAIN | A command that shows the plan PostgreSQL would use for a query, without running it. | 👀 Peek: put `EXPLAIN` in front of any `SELECT` you know and look at the output. | Day 75 |

---

## Practice

> **Available:** everything from Days 1–49, plus the `WINDOW` clause.
>
> Phase 6's toolkit is now complete. Section B problems deliberately mix all of it.

### Section A — Drill (new concept only)

1. Rewrite Part 1's query **without** the `WINDOW` clause, then back again. Which is
   easier to change?
2. Employees with their department average and rank in department, using two named
   windows where one builds on the other.
3. For customer 3: a running total and a 2-order moving average from one named window
   plus frames at the point of use.
4. Try to override a named window's `PARTITION BY`. Read the error.
5. Try to add an `ORDER BY` to a named window that already has one. Read the error.
6. Name a window **with** a frame and use it as `OVER (w)`, then as `OVER w`. Explain
   the difference.
7. Trigger `window "…" does not exist` two ways.
8. Put the `WINDOW` clause after `ORDER BY`. What happens?
9. Kitchen and Furniture products: `row_number`, `rank`, the cheapest product's name and
   a running count, all from one named window.
10. 👀 `EXPLAIN (COSTS OFF)` a query with one shared window, then one with two different
    windows. Count the `Sort` nodes.

### Section B — Combination (with Days 01–49)

11. 🏢 For each payment method: the top 2 customers by captured amount.
12. 🏢 The top 3 suppliers by units sold, with `dense_rank`.
13. Part 3's Pattern 1: the biggest order in each of Germany, the UK, the USA and the
    UAE, with order number, change vs previous order, and lifetime spend so far.
14. Average goods by order number (first, second, third … orders).
15. How many 2024 months was each customer the top spender?
16. For each category: its best-selling product(s) by units and their share of the
    category's units, from one grouped CTE with a named partition window.
17. Customers with at least 4 orders: first order, last order, order count and average
    days between orders, using windows in a CTE and a `GROUP BY` outside.
18. Every employee: rank in department, rank in company, share of department payroll,
    and gap to the next-higher salary in the department.
19. 2024 months: goods, rank within the year, month-over-month change, and
    year-to-date, sharing one named window.
20. The top spender in each country, but only where they spent over 1000.
21. The top 20% of customers by spend (`cume_dist`): how many, and what share of all
    spend do they account for?
22. Customers whose most recent gap between orders is more than 1.5 times their average
    gap (an early churn signal).

### Section C — Recall (Days 35, 43, 47, 49)

23. (Day 49) The 3-month moving average of monthly goods for January–April 2024.
24. (Day 47) The second-highest salary in each department with `dense_rank`.
25. (Day 43) Everyone below Aiko in the org chart, recursively.
26. (Day 35) The two biggest payment methods by captured amount, with their share.

### Section D — Challenge

27. Using docs section 7.2.5, explain why `row_number() OVER w` and `lag(…) OVER w`
    (same `w`) always agree on the order of tied rows, but two separately written
    windows with **different** `ORDER BY`s might not. Demonstrate with Part 4's query.
28. Rewrite Day 45 #64 (second-highest salary per department) and Day 45 #69 (days since
    the previous order) with window functions. Compare with the subquery/`LATERAL`
    versions.
29. For three problems from this week, argue whether a window function was the best
    tool, or whether `GROUP BY`, `LATERAL` or `DISTINCT ON` would have been better.
30. Design (write the CTE plan in words, then the SQL) for: "For each customer, the
    number of distinct months they ordered in, their longest streak of consecutive
    ordering **weeks**, and their rank by total spend." Which Phase 6 patterns does it
    use?

---

## Solutions

### Section A

**1.** Without the `WINDOW` clause:
```sql
SELECT o.order_id, o.order_date,
       row_number()      OVER (PARTITION BY o.customer_id ORDER BY o.order_date) AS nth,
       lag(o.order_date) OVER (PARTITION BY o.customer_id ORDER BY o.order_date) AS prev_date,
       count(*)          OVER (PARTITION BY o.customer_id ORDER BY o.order_date) AS running_orders
FROM orders o WHERE o.customer_id = 1 ORDER BY o.order_date;
```
→ the same 6 rows as Part 1. With the named window, changing the order (say, adding
`o.order_id` as a tiebreaker) is **one** edit, and all three columns stay consistent.

**2.** Part 2's `dept` / `dept_by_salary` query.

**3.** Part 2's `OVER (w ROWS …)` query → running 1854.04 … 5624.98; avg_last_2 1854.04,
972.00, 567.00, ….

**4.** `ERROR:  cannot override PARTITION BY clause of window "w"`.

**5.** `ERROR:  cannot override ORDER BY clause of window "w"`.

**6.**
```sql
SELECT first_name, salary, sum(salary) OVER w AS two_row_sum
FROM employees WINDOW w AS (ORDER BY salary ROWS 1 PRECEDING) ORDER BY salary LIMIT 3;
```
→ Fatima 36500.00, Chen 74500.00, Liam 79000.00. `OVER (w)` instead gives `ERROR:
cannot copy window "w" because it has a frame clause`. Parentheses mean "copy and
modify", and a window with a frame can't be copied.

**7.** `OVER nope` with no `WINDOW nope` → `window "nope" does not exist`; and
`WINDOW b AS (a ORDER BY salary), a AS (PARTITION BY department)` → `window "a" does
not exist` (a window can build only on one defined **before** it, like Day 41's CTEs).

**8.** `ERROR:  syntax error at or near "WINDOW"`. The clause order is fixed: `… HAVING
… WINDOW … ORDER BY …`.

**9.**
```sql
SELECT category_id, product_name, price,
       row_number() OVER w AS rn,
       rank() OVER w AS rnk,
       first_value(product_name) OVER w AS cheapest,
       count(*) OVER w AS running_count
FROM products WHERE category_id IN (6, 7)
WINDOW w AS (PARTITION BY category_id ORDER BY price, product_id)
ORDER BY category_id, price;
```
→ 6 rows; cheapest is Chef Knife (Kitchen) and Bookshelf (Furniture). `count(*) OVER w`
is a **running** count, because `w` has an `ORDER BY` (Day 49's default frame).

**10.** Part 4's two plans: one `Sort` + one `WindowAgg`, versus two of each.

### Section B

**11.**
```sql
WITH usage AS (
    SELECT p.method, o.customer_id, sum(p.amount) AS total
    FROM payments p JOIN orders o ON o.order_id = p.order_id
    WHERE p.status = 'captured'
    GROUP BY p.method, o.customer_id
),
r AS (SELECT method, customer_id, total, rank() OVER (PARTITION BY method ORDER BY total DESC) AS rk FROM usage)
SELECT method, customer_id, round(total, 2) AS total, rk FROM r WHERE rk <= 2 ORDER BY method, rk;
```
→ 9 rows (gift_card has one customer). Card: customer 3 (5296.09), customer 6 (4306.18).

**12.**
```sql
WITH units AS (
    SELECT s.supplier_name, sum(oi.quantity) AS units
    FROM order_items oi
    JOIN products p  ON p.product_id = oi.product_id
    JOIN suppliers s ON s.supplier_id = p.supplier_id
    GROUP BY s.supplier_id, s.supplier_name
),
r AS (SELECT supplier_name, units, dense_rank() OVER (ORDER BY units DESC) AS dr FROM units)
SELECT supplier_name, units, dr FROM r WHERE dr <= 3 ORDER BY dr, supplier_name;
```
→ Quantum Peripherals 39, Pacific Components 23, Delhi Print House 20. By **units**,
the cheap-accessory supplier leads; by revenue (Day 46 #13), TechSource does.

**13.** Part 3, Pattern 1 → 4 rows, led by Emily's order 41 (her 5th order, +2293.50
over the previous one).

**14.** Part 3, Pattern 2.

**15.** Part 3, Pattern 3 → Emily 3 months, Michael 2, seven others 1.

**16.**
```sql
WITH u AS (
    SELECT p.category_id, p.product_name, sum(oi.quantity) AS units
    FROM order_items oi JOIN products p ON p.product_id = oi.product_id
    GROUP BY p.category_id, p.product_id, p.product_name
),
r AS (
    SELECT category_id, product_name, units,
           rank() OVER (cat ORDER BY units DESC) AS rk,
           round(100.0 * units / sum(units) OVER cat, 1) AS pct_of_cat
    FROM u
    WINDOW cat AS (PARTITION BY category_id)
)
SELECT k.category_name, r.product_name, r.units, r.pct_of_cat
FROM r JOIN categories k ON k.category_id = r.category_id WHERE r.rk = 1 ORDER BY r.pct_of_cat DESC, 1, 2;
```
→ 8 rows (Phones has a tie at 50.0% each); Office Chair is 55.6% of Furniture units.
`cat` is used bare for the share and extended with `ORDER BY` for the rank.

**17.**
```sql
WITH g AS (
    SELECT customer_id, order_date,
           order_date - lag(order_date) OVER w AS gap,
           first_value(order_date) OVER w AS first_order,
           count(*) OVER (PARTITION BY customer_id) AS orders
    FROM orders
    WINDOW w AS (PARTITION BY customer_id ORDER BY order_date)
)
SELECT c.first_name, c.last_name, min(g.first_order) AS first_order, max(g.order_date) AS last_order,
       max(g.orders) AS orders, round(avg(g.gap), 1) AS avg_gap_days
FROM g JOIN customers c ON c.customer_id = g.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
HAVING max(g.orders) >= 4 ORDER BY avg_gap_days;
```
→ 6 customers, from Michael O'Connor (82.3 days) to Sofia Rossi (119.3). Honestly, `min`,
`max` and `count` with `GROUP BY` alone would do everything except the gap. Only the
gap needs a window.

**18.**
```sql
SELECT first_name, department, salary,
       rank() OVER (d ORDER BY salary DESC) AS rank_in_dept,
       rank() OVER (ORDER BY salary DESC)   AS rank_in_company,
       round(100 * salary / sum(salary) OVER d, 1) AS pct_of_dept,
       lag(salary) OVER (d ORDER BY salary DESC) - salary AS gap_to_next_higher
FROM employees
WINDOW d AS (PARTITION BY department)
ORDER BY department, salary DESC;
```
→ 12 rows; e.g. Tom is 2nd in Sales, 5th in the company, 20.3% of Sales payroll, 36,000
below Marcus.

**19.**
```sql
WITH m AS (
    SELECT date_trunc('month', o.order_date)::date AS month, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
    WHERE o.order_date < '2025-01-01' GROUP BY 1
)
SELECT to_char(month, 'YYYY-MM') AS month, round(goods, 2) AS goods,
       rank() OVER (ORDER BY goods DESC) AS rank_in_year,
       round(goods - lag(goods) OVER w, 2) AS mom_change,
       round(sum(goods) OVER (w ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW), 2) AS ytd
FROM m
WINDOW w AS (ORDER BY month)
ORDER BY month;
```
→ October ranks 1st (4284.08), December 12th; YTD ends at 32,600.01. The rank needs a
different order (by goods), so it has its own window.

**20.**
```sql
WITH spend AS (
    SELECT c.customer_id, c.country, c.first_name, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM customers c
    JOIN orders o       ON o.customer_id = c.customer_id
    JOIN order_items oi ON oi.order_id = o.order_id
    GROUP BY c.customer_id, c.country, c.first_name
),
r AS (SELECT *, rank() OVER (PARTITION BY country ORDER BY goods DESC) AS rk FROM spend)
SELECT country, first_name, round(goods, 2) AS goods FROM r WHERE rk = 1 AND goods > 1000 ORDER BY goods DESC;
```
→ 13 countries' leaders spent over 1000, from Emily (USA, 5624.98) to Laura (Spain,
1036.00).

**21.**
```sql
WITH spend AS (
    SELECT o.customer_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id GROUP BY o.customer_id
),
r AS (
    SELECT customer_id, goods,
           cume_dist() OVER (ORDER BY goods DESC) AS top_fraction,
           100 * goods / sum(goods) OVER () AS pct_of_all
    FROM spend
)
SELECT count(*) AS top_customers, round(sum(pct_of_all), 1) AS pct_of_all_spend
FROM r WHERE top_fraction <= 0.2;
```
→ the top 4 customers (20% of 20) account for 50.9% of all spend.

**22.**
```sql
WITH g AS (
    SELECT customer_id, order_id, order_date,
           order_date - lag(order_date) OVER w AS gap,
           row_number() OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS rn_desc
    FROM orders
    WINDOW w AS (PARTITION BY customer_id ORDER BY order_date)
),
s AS (
    SELECT customer_id, order_id, gap, rn_desc,
           avg(gap) OVER (PARTITION BY customer_id) AS avg_gap
    FROM g
)
SELECT c.first_name, c.last_name, s.order_id, s.gap AS latest_gap, round(s.avg_gap, 1) AS avg_gap
FROM s JOIN customers c ON c.customer_id = s.customer_id
WHERE s.rn_desc = 1 AND s.gap > 1.5 * s.avg_gap
ORDER BY s.gap DESC;
```
→ Anna (189 vs 103.4), Emily (179 vs 84.5), James (171 vs 95.2). Two window stages: the
first computes gaps, and the second averages them per customer (which can't happen
in the same `SELECT`, because window calls can't be nested).

### Section C

**23.**
```sql
WITH m AS (
    SELECT date_trunc('month', o.order_date)::date AS month, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id WHERE o.order_date < '2025-01-01' GROUP BY 1
)
SELECT to_char(month, 'YYYY-MM') AS month,
       round(avg(goods) OVER (ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 2) AS moving_avg_3m
FROM m ORDER BY month LIMIT 4;
```
→ 2372.46, 2468.21, 2967.81, 3120.34. (2024 has no empty months, so no gap-filling is
needed.)

**24.**
```sql
WITH r AS (SELECT department, first_name, salary, dense_rank() OVER (PARTITION BY department ORDER BY salary DESC) AS dr FROM employees)
SELECT department, first_name, salary FROM r WHERE dr = 2 ORDER BY 1;
```
→ Tom, Grace, Chen.

**25.**
```sql
WITH RECURSIVE t(employee_id, first_name) AS (
    SELECT employee_id, first_name FROM employees
    WHERE  manager_id = (SELECT employee_id FROM employees WHERE first_name = 'Aiko')
    UNION ALL
    SELECT e.employee_id, e.first_name FROM employees e JOIN t ON e.manager_id = t.employee_id
)
SELECT first_name FROM t ORDER BY 1;
```
→ Grace, Ivan.

**26.**
```sql
SELECT method, round(sum(amount), 2) AS captured, round(100 * sum(amount) / sum(sum(amount)) OVER (), 1) AS pct
FROM payments WHERE status = 'captured' GROUP BY method ORDER BY captured DESC LIMIT 2;
```
→ card 75.4%, bank_transfer 12.6%. The window runs before `LIMIT`, so the percentages
are of **all** methods.

### Section D

**27.** Equivalent `PARTITION BY`/`ORDER BY` → PostgreSQL computes them in the same
`WindowAgg` pass over the same sorted input, and the docs guarantee they "see the same
ordering of the input rows, even if the `ORDER BY` does not uniquely determine the
ordering". Different specs are computed in separate passes with a sort in between, and
*"the sort is not guaranteed to preserve ordering of rows that its `ORDER BY` sees as
equivalent"*. In Part 4, whichever 249.00 product `row_number` puts 3rd is exactly the
one `lag` reports as the 4th row's predecessor.

**28.** Second-highest per department:
```sql
WITH r AS (SELECT department, first_name, salary, dense_rank() OVER (PARTITION BY department ORDER BY salary DESC) AS dr FROM employees)
SELECT department, first_name, salary FROM r WHERE dr = 2 ORDER BY 1;
```
Days since the previous order:
```sql
SELECT order_id, order_date,
       order_date - lag(order_date) OVER (ORDER BY order_date) AS days_since_previous
FROM orders WHERE customer_id = 3 ORDER BY order_date;
```
→ Tom/Grace/Chen and ␀, 66, 62, 71, 73, 56, 179, the same as Day 45. The window
versions state the idea directly ("rank 2", "previous row") instead of reconstructing
it with correlated `max()` or `OFFSET 1`.

**29.** For example: Day 46 #1 ("each product with the overall average") suits a
window, since the detail must stay. Day 50 #17's first/last/count is mostly `GROUP BY`;
only the gap needs `lag`. Day 44's "latest order per customer" is just as clear with
`DISTINCT ON`, and faster with `LATERAL` + an index on big data. The judgement: use a
window when you need **both** detail rows and a cross-row value.

**30.** Plan: (1) `months` CTE: `count(DISTINCT date_trunc('month', order_date))` per
customer (`GROUP BY`). (2) `weeks` CTE: distinct `(customer_id, week)`; islands via
`week - 7 * row_number() OVER (PARTITION BY customer_id ORDER BY week)`; `count(*)`
per island; `max` per customer. (3) `spend` CTE with `rank() OVER (ORDER BY goods
DESC)`. (4) Join the three on `customer_id`. Patterns: grouped aggregation, gaps and
islands (Day 47), ranking (Day 47).
```sql
WITH months AS (
    SELECT customer_id, count(DISTINCT date_trunc('month', order_date)) AS active_months
    FROM orders GROUP BY customer_id
),
w AS (SELECT DISTINCT customer_id, date_trunc('week', order_date)::date AS wk FROM orders),
islands AS (
    SELECT customer_id, wk - (7 * row_number() OVER (PARTITION BY customer_id ORDER BY wk))::int AS island
    FROM w
),
streaks AS (
    SELECT customer_id, max(n) AS longest_week_streak
    FROM (SELECT customer_id, island, count(*) AS n FROM islands GROUP BY customer_id, island) t
    GROUP BY customer_id
),
spend AS (
    SELECT o.customer_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id GROUP BY o.customer_id
)
SELECT c.first_name, m.active_months, s.longest_week_streak,
       rank() OVER (ORDER BY sp.goods DESC) AS spend_rank
FROM customers c
JOIN months m  ON m.customer_id = c.customer_id
JOIN streaks s ON s.customer_id = c.customer_id
JOIN spend sp  ON sp.customer_id = c.customer_id
ORDER BY spend_rank
LIMIT 5;
```
→ Emily (7 months, streak 1, rank 1), Fatima (3, 1, 2), James (6, 1, 3), Michael (4, 1, 4),
Olivia (4, 1, 5). Nobody in `shopdb` orders in consecutive weeks (orders are weeks
apart), so every streak is 1. In real click data, the same query finds genuine
streaks.

---

## Day 50 Checklist

- [ ] I can define and use named windows, and know where `WINDOW` goes
- [ ] I can extend a named window with a frame or an `ORDER BY`, and know the override rules
- [ ] I know `OVER w` and `OVER (w)` differ when `w` has a frame
- [ ] **I can decompose a question into aggregate → window → filter → aggregate stages with CTEs**
- [ ] I share windows between columns that must agree on tie order
- [ ] I can read one vs several `WindowAgg`/`Sort` nodes in a plan
- [ ] I can name the window pattern behind each common interview question
- [ ] I know when a window function is the wrong tool

---

## What's next

**Day 51 — Checkpoint 9.** Seventy-five problems across Days 46–50: partitions,
rankings, `lag`/`lead`, frames and named windows, mixed with everything before.
Pass mark 75%. Then Day 52's mini-project turns the whole toolkit on real analytics:
retention cohorts, funnels, RFM segmentation and sessionization.
