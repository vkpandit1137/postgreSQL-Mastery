# Day 28 — `LEFT JOIN` and `RIGHT JOIN`

> **Phase** 4 · Joins & Set Operations
> **Level** Confident Beginner
> **Time** 120–150 minutes
> **Prerequisites** Days 01–27
> **New concepts** Outer joins · `LEFT JOIN` / `LEFT OUTER JOIN` · NULL-extended rows · the preserved (driving) table · counting with `count(right.col)` not `count(*)` · `COALESCE` for missing aggregates · conditions in `ON` vs `WHERE` for outer joins · the `WHERE` that turns a `LEFT JOIN` into an inner join · a condition on the preserved table in `ON` · `RIGHT JOIN` and why to rewrite it · telling a join-created `NULL` from a data `NULL`

---

## Why this matters

Yesterday's inner join silently dropped every row without a partner: the four
customers who never ordered, the webcam with no supplier, the six self-service
orders. Most of the time, in a report, **those are exactly the rows someone
wanted to see**. "Customers with zero orders" is a marketing campaign.
"Categories with no products" is a merchandising gap. "Employees who took no
orders" is half the company.

`LEFT JOIN` keeps them. It's the join you'll write most often after `INNER`,
and it comes with the most famous trap in SQL: one innocent-looking `WHERE`
condition that silently turns it back into an inner join. Meta has asked "left
vs right join" as a stand-alone interview question; every company asks the
trap.

---

## Part 1 — Keeping the unmatched rows

```sql
SELECT c.customer_id, c.first_name, o.order_id, o.order_date
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE  c.customer_id IN (12, 13, 14)
ORDER  BY c.customer_id, o.order_id;
```

```
 customer_id | first_name | order_id | order_date
-------------+------------+----------+------------
          12 | Ingrid     |       11 | 2024-03-12
          12 | Ingrid     |       28 | 2024-07-08
          12 | Ingrid     |       44 | 2024-11-01
          13 | Daniel     |        ␀ | ␀
          14 | Laura      |        8 | 2024-02-20
          14 | Laura      |       33 | 2024-08-12
          14 | Laura      |       51 | 2024-12-19
(7 rows)
```

Daniel Kim (13) has never ordered. An inner join would have left him out; the
left join keeps him, with **`NULL`** in every column that would have come from
`orders`.

**The rule** (from the documentation): *first, an inner join is performed.
Then, for each row in T1 that does not satisfy the join condition with any row
in T2, a joined row is added with null values in columns of T2. Thus, the
joined table always has at least one row for each row in T1.*

So a left join = the inner join **plus** one "NULL-extended" row for every
left-hand row that found no partner.

- The table on the **left** of `LEFT JOIN` (here `customers`) is the
  **preserved** or **driving** table — every one of its rows survives.
- The table on the right (`orders`) is *optional* — it contributes values when
  a match exists and `NULL`s when it doesn't.
- `LEFT OUTER JOIN` means exactly the same thing. `OUTER` is optional, and
  almost nobody writes it.

### Row count

```sql
SELECT count(*)
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id;      -- 64
```

60 matched rows (the inner join, one per order) + 4 NULL-extended rows (the
customers with no orders) = **64**. You can predict any left join's row count
the same way:

| Join | Inner rows | + unmatched left rows | = Left join |
|---|---|---|---|
| `customers LEFT JOIN orders` | 60 | 4 customers | 64 |
| `products LEFT JOIN suppliers` | 24 | 1 product | 25 |
| `orders LEFT JOIN employees` | 54 | 6 orders | 60 |
| `categories LEFT JOIN products` | 25 | 3 categories | 28 |
| `products LEFT JOIN reviews` | 36 | 8 products | 44 |
| `orders LEFT JOIN payments` | 56 | 6 orders | 62 |

▶ **Try it.** Verify two of those with `count(*)` before reading on.

### Many → one: the whole left table, with gaps

```sql
SELECT p.product_id, p.product_name, s.supplier_name
FROM   products p
LEFT JOIN suppliers s ON s.supplier_id = p.supplier_id
WHERE  p.product_id >= 22
ORDER  BY p.product_id;
```

```
 product_id |   product_name    |    supplier_name
------------+-------------------+---------------------
         22 | Bluetooth Speaker | Quantum Peripherals
         23 | Tablet 10         | Pacific Components
         24 | Smart Watch       | Pacific Components
         25 | Webcam HD         | ␀
(4 rows)
```

Every product, with its supplier if it has one. For a many → one join through
an optional foreign key, `LEFT JOIN` returns **exactly** the rows of the left
table — no more, no fewer. This is the safe way to "look up a name" when the
link might be missing.

### Replacing the `NULL` for display

Day 17's `COALESCE` makes the gap readable:

```sql
SELECT o.order_id,
       COALESCE(e.first_name || ' ' || e.last_name, 'self-service') AS taken_by
FROM   orders o
LEFT JOIN employees e ON e.employee_id = o.employee_id
WHERE  o.order_id <= 6
ORDER  BY o.order_id;
```

```
 order_id |   taken_by
----------+---------------
        1 | Tom Becker
        2 | Lucia Moretti
        3 | Tom Becker
        4 | Omar Haddad
        5 | self-service
        6 | Lucia Moretti
(6 rows)
```

`e.first_name || ' ' || e.last_name` is `NULL` when there's no employee (Day
13: concatenating `NULL` gives `NULL`), so `COALESCE` supplies the label.

---

## Part 2 — Counting and summing across a left join

"Orders per customer, **including customers with none**." The natural first
attempt:

```sql
SELECT c.customer_id, c.first_name, count(*) AS orders
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP  BY c.customer_id
ORDER  BY orders, c.customer_id
LIMIT  6;
```

```
 customer_id | first_name | orders
-------------+------------+--------
           7 | Marie      |      1
           8 | Carlos     |      1
          13 | Daniel     |      1
          15 | Peter      |      1
          18 | Nina       |      1
          21 | Lucas      |      1
(6 rows)
```

Daniel and Nina have placed **zero** orders, but the query says 1. Why?
`count(*)` counts **rows**, and the left join gave each of them one row — the
NULL-extended one. Day 19's rule, in its most important application:

```sql
SELECT c.customer_id, c.first_name, count(o.order_id) AS orders
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP  BY c.customer_id
ORDER  BY orders, c.customer_id
LIMIT  6;
```

```
 customer_id | first_name | orders
-------------+------------+--------
          13 | Daniel     |      0
          18 | Nina       |      0
          22 | Hannah     |      0
          23 | Arjun      |      0
           7 | Marie      |      1
           8 | Carlos     |      1
(6 rows)
```

`count(o.order_id)` counts **non-`NULL` values** of a column from the optional
table. The NULL-extended row has `o.order_id = NULL`, so it counts as 0.

> **Rule: after a `LEFT JOIN`, count a column from the right-hand table —
> ideally its primary key — never `count(*)`.** The primary key is `NOT NULL`
> on every real row, so `count(right.pk)` counts exactly the real matches.

🎯 **Interview** — "Count orders per customer including customers with no
orders" is one of the most common SQL screening questions in existence, and
`count(*)` is the wrong answer most candidates give.

### `sum` and `avg` over no rows

```sql
SELECT c.customer_id, c.first_name,
       sum(o.shipping_cost)              AS raw_sum,
       COALESCE(sum(o.shipping_cost), 0) AS shipping_paid
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP  BY c.customer_id
ORDER  BY shipping_paid, c.customer_id
LIMIT  6;
```

```
 customer_id | first_name | raw_sum | shipping_paid
-------------+------------+---------+---------------
           3 | Emily      |    0.00 |          0.00
          13 | Daniel     |       ␀ |             0
          18 | Nina       |       ␀ |             0
          22 | Hannah     |       ␀ |             0
          23 | Arjun      |       ␀ |             0
          21 | Lucas      |    4.99 |          4.99
(6 rows)
```

Look at the first two rows. Emily has 7 orders, all shipped free: her sum is a
real `0.00`. Daniel has no orders at all: his sum is over zero values, which is
`NULL` (Day 19). Two very different facts — "paid nothing for shipping" and
"has no orders" — and `raw_sum` tells them apart while `shipping_paid` hides
the difference. Whether to `COALESCE` depends on which question the report is
answering; do it deliberately.

(Notice also the display: `0.00` versus `0`. `COALESCE(sum(...), 0)` mixes a
`numeric(…,2)` value with the integer literal `0`; the result is `numeric`, and
a `numeric` that came from the literal `0` has no decimal places. Write
`COALESCE(sum(...), 0.00)` if the formatting matters.)

---

## Part 3 — The trap: a `WHERE` that undoes the `LEFT JOIN`

The business asks: **"For each German customer, how many delivered orders?"**
Every German customer should appear, including any with zero.

The obvious query:

```sql
SELECT c.customer_id, c.first_name, o.order_id
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE  o.status = 'delivered'
  AND  c.country = 'Germany'
ORDER  BY c.customer_id, o.order_id;
```

```
 customer_id | first_name | order_id
-------------+------------+----------
           1 | Anna       |        3
           1 | Anna       |       15
           1 | Anna       |       27
           1 | Anna       |       40
           1 | Anna       |       50
          17 | Tom        |       30
          17 | Tom        |       52
          21 | Lucas      |       53
(8 rows)
```

There are **four** German customers. Hannah Schmidt (22) has never ordered — and
she's gone. The `LEFT JOIN` didn't protect her. Why?

Walk through the logical order (Day 21):

1. `FROM … LEFT JOIN` builds the rows, **including** Hannah's NULL-extended row
   (`o.status = NULL`).
2. `WHERE o.status = 'delivered'` then runs on every row. For Hannah's row that's
   `NULL = 'delivered'` → `UNKNOWN` → **discarded**.

A condition in `WHERE` on a column of the optional table rejects every
NULL-extended row — the very rows the left join added. The result is exactly an
inner join. PostgreSQL's planner knows this too: when it sees such a `WHERE`, it
quietly converts the left join into an inner join, because the results are
identical.

### The fix: put the condition in `ON`

```sql
SELECT c.customer_id, c.first_name, count(o.order_id) AS delivered_orders
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
                  AND o.status = 'delivered'
WHERE  c.country = 'Germany'
GROUP  BY c.customer_id
ORDER  BY c.customer_id;
```

```
 customer_id | first_name | delivered_orders
-------------+------------+------------------
           1 | Anna       |                5
          17 | Tom        |                2
          21 | Lucas      |                1
          22 | Hannah     |                0
(4 rows)
```

All four, with Hannah's zero. The documentation states the rule exactly:

> *A restriction placed in the `ON` clause is processed **before** the join,
> while a restriction placed in the `WHERE` clause is processed **after** the
> join. That does not matter with inner joins, but it matters a lot with outer
> joins.*

Read the `ON` version as: "attach to each customer **their delivered orders**
(if any)". Read the `WHERE` version as: "attach each customer's orders, then
keep only rows with a delivered order" — which throws away every customer with
none.

> **Rule for `LEFT JOIN`:**
> - A condition on the **optional (right)** table that decides *which partners
>   to attach* → `ON`.
> - A condition on the **preserved (left)** table that decides *which rows to
>   report* → `WHERE`.

### The mirror-image trap: a preserved-table condition in `ON`

What if you put `c.country = 'Germany'` in the `ON` clause instead?

```sql
SELECT count(*)
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
                  AND c.country = 'Germany';                -- 30
```

30 rows — **all 24 customers** are still there. The condition in `ON` only
decides whether a pair *matches*; a left join keeps every left row regardless.
So non-German customers weren't filtered out — they just got no orders attached:
the 4 German customers contribute 10 rows (Anna 6, Tom 2, Lucas 1, Hannah's
NULL-extended row 1), and the 20 others contribute one NULL-extended row each.
**A condition on the preserved table in `ON` does not filter it.** That belongs
in `WHERE`.

⚠️ This asymmetry is the single most common outer-join bug in production code.
When a left join "isn't working", check every condition's position against the
rule above.

---

## Part 4 — `RIGHT JOIN`

A `RIGHT JOIN` preserves the table on the **right** instead:

```sql
SELECT c.customer_id, c.first_name, o.order_id
FROM   orders o
RIGHT JOIN customers c ON o.customer_id = c.customer_id
WHERE  c.customer_id IN (12, 13)
ORDER  BY c.customer_id, o.order_id;
```

```
 customer_id | first_name | order_id
-------------+------------+----------
          12 | Ingrid     |       11
          12 | Ingrid     |       28
          12 | Ingrid     |       44
          13 | Daniel     |        ␀
(4 rows)
```

Identical to `customers LEFT JOIN orders`. `A RIGHT JOIN B` always equals
`B LEFT JOIN A` (with the columns in a different order).

**So why does it exist?** Symmetry, and the SQL standard. In practice, almost
everyone rewrites right joins as left joins, because:

- a query reads left to right, and "start from the table whose rows I must keep"
  is easier to follow when that table comes first;
- mixing left and right joins in one query makes the preserved side impossible
  to track.

> **Habit: write `LEFT JOIN`. If you inherit a `RIGHT JOIN`, swap the two
> tables and make it a `LEFT JOIN`.**

💡 **Other databases.** `LEFT`/`RIGHT`/`FULL OUTER JOIN` syntax is standard SQL
and works everywhere. You may see Oracle's old `(+)` notation
(`WHERE o.customer_id(+) = c.customer_id`) in legacy code, and very old SQL
Server used `*=`. Neither is supported by PostgreSQL; recognise them, translate
them.

---

## Part 5 — Which `NULL` is which?

A left join creates `NULL`s. But the right-hand table may also contain real
`NULL`s. Look at `orders LEFT JOIN employees`:

```sql
SELECT o.order_id, o.employee_id, e.employee_id AS matched_emp, e.first_name
FROM   orders o
LEFT JOIN employees e ON e.employee_id = o.employee_id
WHERE  o.order_id IN (4, 5)
ORDER  BY o.order_id;
```

```
 order_id | employee_id | matched_emp | first_name
----------+-------------+-------------+------------
        4 |           7 |           7 | Omar
        5 |           ␀ |           ␀ | ␀
(2 rows)
```

Order 5's `e.first_name` is `NULL` because there was **no match**. But imagine
an employee whose `commission_pct` is `NULL` in the data: in the joined result,
`e.commission_pct IS NULL` would be true both for "matched an employee without
commission" and "matched nothing". Same situation as `GROUPING()` on Day 24:
the value alone can't tell you why it's `NULL`.

The reliable test is the right table's **primary key**: it's `NOT NULL` in every
real row, so `e.employee_id IS NULL` is true **only** on NULL-extended rows. That
test, used deliberately in `WHERE`, is tomorrow's technique for finding the rows
that have *no* match at all (the anti-join).

---

## Part 6 — Worked examples

### Categories and their product counts, including empty ones

🏢 A reported **Amazon** assessment question asks for per-category totals where
"categories with zero sales must still appear". The pattern:

```sql
SELECT cat.category_id, cat.category_name, count(p.product_id) AS products
FROM   categories cat
LEFT JOIN products p ON p.category_id = cat.category_id
GROUP  BY cat.category_id
ORDER  BY cat.category_id;
```

```
 category_id | category_name | products
-------------+---------------+----------
           1 | Electronics   |        4
           2 | Computers     |        0
           3 | Laptops       |        3
           4 | Phones        |        3
           5 | Home & Living |        0
           6 | Kitchen       |        3
           7 | Furniture     |        3
           8 | Books         |        0
           9 | Programming   |        4
          10 | Accessories   |        5
(10 rows)
```

Compare Day 20, where `GROUP BY category_id` over `products` could only ever
show the 7 categories that *have* products. **`GROUP BY` never invents groups;
a `LEFT JOIN` from the list of all possible groups does.** That's the general
cure for "missing zero rows" — start from the table that lists everything that
should appear.

(Computers, Home & Living and Books are parent categories; their products sit
in child categories. Rolling children up into parents needs the recursive
queries of Day 42.)

### Products and their reviews, including unreviewed ones

```sql
SELECT p.product_name,
       count(r.review_id)    AS reviews,
       round(avg(r.rating), 2) AS avg_rating
FROM   products p
LEFT JOIN reviews r ON r.product_id = p.product_id
GROUP  BY p.product_id
ORDER  BY reviews, p.product_name
LIMIT  10;
```

```
        product_name         | reviews | avg_rating
-----------------------------+---------+------------
 Bluetooth Speaker           |       0 |          ␀
 Bookshelf                   |       0 |          ␀
 Laptop Stand                |       0 |          ␀
 Old Phone 2020              |       0 |          ␀
 Smart Watch                 |       0 |          ␀
 Tablet 10                   |       0 |          ␀
 The Pragmatic Programmer    |       0 |          ␀
 Webcam HD                   |       0 |          ␀
 Chef Knife                  |       1 |       5.00
 Noise Cancelling Headphones |       1 |       4.00
(10 rows)
```

`avg` over no ratings is `NULL` — correctly. Don't `COALESCE` an average to 0:
"no reviews" is not "rated zero stars".

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | `count(*)` after a `LEFT JOIN` | Unmatched rows count as 1 | `count(right_table.pk)` |
| 2 | `WHERE right.col = …` after a `LEFT JOIN` | Silently becomes an inner join | Move the condition into `ON` |
| 3 | `ON left.col = …` expecting it to filter | Every left row still returned | Put preserved-table filters in `WHERE` |
| 4 | Displaying `sum` over no rows | `NULL` | `COALESCE(sum(…), 0)` — deliberately |
| 5 | `COALESCE(avg(…), 0)` | "No data" becomes "zero" | Leave it `NULL`, or label it |
| 6 | Testing a nullable right-table column for `NULL` | Can't tell "no match" from "real NULL" | Test the right table's primary key |
| 7 | Mixing `LEFT` and `RIGHT` joins | Unreadable; wrong preserved side | Always write `LEFT` |
| 8 | Left join to a "many" table | Rows still multiply for matched parents | Fan-out applies to outer joins too (Day 30) |
| 9 | Expecting `GROUP BY` to show empty groups | It can't | `LEFT JOIN` from the full list |

---

## Interview angles

- **Junior** — "Difference between `INNER JOIN` and `LEFT JOIN`?" → Inner keeps
  only matched pairs; left keeps every row of the left table, filling the right
  side with `NULL` when there's no match.
- **Junior** — "Count orders per customer, including customers with none." →
  `LEFT JOIN` + `count(o.order_id)`, and explain why not `count(*)`.
- **Mid** — "My `LEFT JOIN` returns the same rows as an inner join. Why?" → A
  `WHERE` condition on the right table discards the NULL-extended rows; move it
  into `ON`. Explain with the processing order: `ON` before the join, `WHERE`
  after.
- **Mid** — "When would you use `RIGHT JOIN`?" → Practically never; rewrite it
  as a `LEFT JOIN` with the tables swapped for readability.
- **Senior** — "Does PostgreSQL treat `LEFT JOIN … WHERE right.x = 5` as an
  outer join?" → No: the planner detects that the `WHERE` is *strict* (rejects
  `NULL`s) and reduces the outer join to an inner join, which also frees it to
  reorder that join (Day 78).
- **Senior** — "How do you produce a report row for every month, even months
  with no orders?" → Generate or store the full list of months and left-join the
  facts to it (Day 42 builds the list with `generate_series`).

### 🏢 Reported in real interviews

- **Meta** (reported, conceptual) — *"What's the difference between a LEFT JOIN
  and a RIGHT JOIN?"* They preserve opposite sides; `A RIGHT JOIN B` =
  `B LEFT JOIN A`. The follow-up is usually Part 3's trap.
- **Meta** (reported) — *"Average number of shares per post for each user,
  counting posts with zero shares."* The zero-share posts only exist in the
  posts table, so you must left-join shares to posts and count
  `shares.share_id`, not `*`. Recast on `shopdb`: average reviews per product,
  counting unreviewed products as 0:
  ```sql
  SELECT round(count(r.review_id)::numeric / count(DISTINCT p.product_id), 2)
           AS avg_reviews_per_product
  FROM   products p
  LEFT JOIN reviews r ON r.product_id = p.product_id;       -- 1.44
  ```
  With an inner join you'd get 36 / 17 = 2.12 — the average among *reviewed*
  products only. Which one the question means is the first thing to clarify.
- **Amazon** (reported, assessment) — per-category totals where categories with
  zero sales must appear: Part 6's first example.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| planner / query plan | The part of PostgreSQL that decides *how* to run a query (which table to read first, whether to use an index, how to sort). Its decision is the **plan**; `Seq Scan`, `Sort`, `HashAggregate`, `Nested Loop` are steps in a plan. | 👀 Peek: `EXPLAIN SELECT * FROM products ORDER BY price LIMIT 5;` → a small tree `Limit → Sort → Seq Scan on products`. Read it bottom-up: read the whole table, sort it, keep 5. | Day 75 |

---

## Practice

> **Available:** everything from Days 1–27, plus `LEFT JOIN` and `RIGHT JOIN`
> between **two** tables.
>
> **Not available:** `FULL JOIN`, three or more tables in one query, self-joins,
> subqueries, set operations.

### Section A — Drill (new concept only)

1. Every customer with each of their order ids, including customers with no
   orders. Predict the row count.
2. Every product with its supplier name, including the product with none.
3. Every order with its salesperson's name, `NULL` for self-service orders.
4. Every category with its products' names, including empty categories.
5. Every product with each of its review ratings, including unreviewed
   products. Predict the row count.
6. Every order with its payment amount and payment status, including unpaid
   orders.
7. Every supplier with its products. Why is the row count the same as an inner
   join here?
8. Every employee with the ids of orders they took, including employees who took
   none.
9. Row count of `employees LEFT JOIN orders`. Explain it.
10. Row count of `suppliers LEFT JOIN products`. Explain it.
11. Row count of `products LEFT JOIN order_items`. Explain it.
12. Row count of `customers LEFT JOIN reviews`. Explain it.
13. Orders per customer, including zeros, most first.
14. Orders per employee (full name), including zeros.
15. The five products with the fewest order lines, including never-ordered
    ones.
16. The ten customers with the fewest reviews, including those with none.
17. Products per supplier, including zeros (there are none — confirm it).
18. For cancelled and pending orders: captured payment total, showing `0` rather
    than `NULL`.
19. For Indian customers: number of **delivered** orders each, including zero.
20. For every customer: number of 2025 orders, including zero. Then write the
    wrong version (condition in `WHERE`) and compare the row counts.
21. For accessories (category 10): each product's count of 4-or-5-star reviews
    and total reviews, including unreviewed products.
22. Customers 20–24 with their order ids, written with `RIGHT JOIN`. Then rewrite
    it as a `LEFT JOIN`.
23. Product counts per category name, written with `RIGHT JOIN`.
24. Run `customers LEFT JOIN orders … WHERE o.status = 'delivered'` and count
    distinct customers. Explain the number.
25. Run `customers LEFT JOIN orders ON … AND c.country = 'Germany'` and count
    rows. Explain why non-German customers are still there.

### Section B — Combination (with Days 01–27)

26. Per country: number of customers and number of orders, including countries
    whose customers never ordered. Fewest orders first.
27. Per loyalty tier: customers, orders, and orders per customer (2 dp),
    including customers with no orders in the denominator.
28. Orders per employee **department**, including departments that took none.
29. The five lowest-revenue products, including never-sold ones (revenue `0`).
30. Per category: product count and total stock, including empty categories as
    `0`.
31. Electronics (category 1) products with review count and mean rating, showing
    `no reviews` where there are none.
32. Customers with their last order date, showing `never` for those who never
    ordered — never-orderers first.
33. Label every customer `never ordered`, `one-time` or `repeat`.
34. Per supplier: out-of-stock products and all products, most out-of-stock
    first.
35. Cancelled and returned orders with the salesperson's first name, or
    `self-service`.
36. For the first half of 2024, per month: orders, assisted orders and
    self-service orders.
37. Product count per category name, including empty categories, with a total
    row labelled `ALL`.
38. Out-of-stock products with how many times each has ever been sold.
39. For every customer: signup date, first order date and days from signup to
    first order. Five smallest first, never-orderers last.
40. Customers who placed **no** order within 30 days of signing up.
41. Every Sales employee with their delivered-order count, including zero.
42. Every category with a comma-separated list of its products (empty categories
    shown as `␀`).
43. The distribution of review ratings across all products, with a row for
    "unreviewed" products.
44. For orders 4, 8, 23 and 58: number of payment rows and net amount paid
    (captured minus refunded), `0` where nothing was paid.
45. Average reviews per product, counting unreviewed products as zero — and then
    the same average among reviewed products only. Explain the difference.

### Section C — Recall (Days 13, 21, 25, 27)

46. (Day 27) Products supplied from Germany or Sweden, with the supplier country.
47. (Days 21, 27) Customers (first name) with five or more **delivered** orders.
48. (Days 19, 22) Delivered orders, all orders, and the delivered percentage
    (1 dp).
49. (Day 21) Salary spread per department, for departments with more than one
    employee.
50. (Day 13) Employees as `T. Becker` — initial, dot, surname — sorted by
    surname.
51. (Day 13) The local part (before the `@`) of every German customer's email.
52. (Days 5, 13) The three longest product names.

### Section D — Challenge

53. Write "for each customer, their number of orders **and** number of reviews"
    using only two-table left joins — that is, two separate queries. Then explain
    what would go wrong if you left-joined *both* `orders` and `reviews` to
    `customers` in one query. (You'll see it happen on Day 30.)
54. Find the customers who have **never** ordered using only today's tools —
    `LEFT JOIN` and `GROUP BY … HAVING`. Tomorrow you'll learn a shorter way.
55. `SELECT count(*) FROM customers c LEFT JOIN orders o ON o.customer_id =
    c.customer_id WHERE o.shipping_city IS DISTINCT FROM 'x';` returns 64. Why
    doesn't this `WHERE` collapse the left join, when `o.status = 'delivered'`
    did?
56. A colleague's report of "active customers and their 2025 revenue" lists only
    customers who bought in 2025. They wrote the date filter in `WHERE`. Write the
    corrected join clause and explain in one sentence to a non-technical manager
    why customers were missing.

---

## Solutions

### Section A

**1.**
```sql
SELECT c.first_name, c.last_name, o.order_id
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
ORDER  BY c.customer_id, o.order_id;
```
→ 64 rows: 60 orders + 4 customers with none.

**2.**
```sql
SELECT p.product_name, s.supplier_name
FROM   products p
LEFT JOIN suppliers s ON s.supplier_id = p.supplier_id
ORDER  BY p.product_id;
```
→ 25 rows; Webcam HD has `␀`.

**3.**
```sql
SELECT o.order_id, e.first_name, e.last_name
FROM   orders o
LEFT JOIN employees e ON e.employee_id = o.employee_id
ORDER  BY o.order_id;
```
→ 60 rows; order 5 is the first with `␀ | ␀`.

**4.**
```sql
SELECT cat.category_name, p.product_name
FROM   categories cat
LEFT JOIN products p ON p.category_id = cat.category_id
ORDER  BY cat.category_id, p.product_name;
```
→ 28 rows: 25 products + Computers, Home & Living and Books with `␀`.

**5.**
```sql
SELECT p.product_name, r.rating
FROM   products p
LEFT JOIN reviews r ON r.product_id = p.product_id
ORDER  BY p.product_id, r.rating;
```
→ 44 rows: 36 reviews + 8 unreviewed products.

**6.**
```sql
SELECT o.order_id, o.status, pay.amount, pay.status
FROM   orders o
LEFT JOIN payments pay ON pay.order_id = o.order_id
ORDER  BY o.order_id, pay.payment_id;
```
→ 62 rows. Note the two columns named `status` in the output — alias them
(`o.status AS order_status`, `pay.status AS payment_status`) in real work.

**7.**
```sql
SELECT s.supplier_name, p.product_name
FROM   suppliers s
LEFT JOIN products p ON p.supplier_id = s.supplier_id
ORDER  BY s.supplier_id, p.product_id;
```
→ 24 rows — the same as the inner join, because every supplier has at least one
product. A left join only adds rows for **unmatched left** rows; there are none.
(The webcam isn't here: it's on the *right*, and a left join doesn't preserve
the right side.)

**8.**
```sql
SELECT e.first_name, e.last_name, o.order_id
FROM   employees e
LEFT JOIN orders o ON o.employee_id = e.employee_id
ORDER  BY e.employee_id, o.order_id;
```
→ 62 rows; the first four (the managers) have `␀`.

**9.** 62 = 54 orders with a salesperson + 8 employees who took no orders (the
CEO, three managers, two support agents, two warehouse associates). The six
self-service orders don't appear: they're on the non-preserved side.

**10.** 24 = 24 products with a supplier + 0 suppliers without products.

**11.** 108 = 105 order lines + 3 never-ordered products.

**12.** 44 = 36 reviews + 8 customers who've written none.

**13.**
```sql
SELECT c.customer_id, c.first_name, count(o.order_id) AS orders
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP  BY c.customer_id
ORDER  BY orders DESC, c.customer_id;
```
→ 24 rows, from Emily (7) down to the four zeros.

**14.**
```sql
SELECT e.first_name, e.last_name, count(o.order_id) AS orders
FROM   employees e
LEFT JOIN orders o ON o.employee_id = e.employee_id
GROUP  BY e.employee_id
ORDER  BY orders DESC, e.employee_id;
```
→ 12 rows; eight employees with 0.

**15.**
```sql
SELECT p.product_name, count(oi.order_item_id) AS lines
FROM   products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
GROUP  BY p.product_id
ORDER  BY lines, p.product_name
LIMIT  5;
```
→ Bookshelf 0, Old Phone 2020 0, Webcam HD 0, Budget Laptop 15 3, Smartphone
Mini 3.

**16.**
```sql
SELECT c.first_name, c.last_name, count(r.review_id) AS reviews
FROM   customers c
LEFT JOIN reviews r ON r.customer_id = c.customer_id
GROUP  BY c.customer_id
ORDER  BY reviews, c.customer_id
LIMIT  10;
```
→ eight customers with 0, then two with 1.

**17.**
```sql
SELECT s.supplier_name, count(p.product_id) AS products
FROM   suppliers s
LEFT JOIN products p ON p.supplier_id = s.supplier_id
GROUP  BY s.supplier_id
ORDER  BY s.supplier_id;
```
→ 6 rows, none zero. Writing the left join anyway is the robust habit: the
report stays correct the day a new supplier is added before their first product.

**18.**
```sql
SELECT o.order_id, o.status,
       COALESCE(sum(pay.amount) FILTER (WHERE pay.status = 'captured'), 0) AS captured
FROM   orders o
LEFT JOIN payments pay ON pay.order_id = o.order_id
WHERE  o.status IN ('cancelled', 'pending')
GROUP  BY o.order_id
ORDER  BY o.order_id;
```
→ 6 rows, all 0. The `WHERE` here is on the **preserved** table (`o.status`),
so it's safe.

**19.**
```sql
SELECT c.customer_id, c.first_name, count(o.order_id) AS delivered
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
                  AND o.status = 'delivered'
WHERE  c.country = 'India'
GROUP  BY c.customer_id
ORDER  BY c.customer_id;
```
→ Rajesh 3, Arjun 0.

**20.**
```sql
-- right
SELECT c.customer_id, c.first_name, count(o.order_id) AS orders_2025
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
                  AND o.order_date >= '2025-01-01'
GROUP  BY c.customer_id
ORDER  BY orders_2025 DESC, c.customer_id;

-- wrong
SELECT c.customer_id, c.first_name, count(o.order_id) AS orders_2025
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE  o.order_date >= '2025-01-01'
GROUP  BY c.customer_id
ORDER  BY orders_2025 DESC, c.customer_id;
```
→ 24 rows versus 8. The wrong version keeps only customers who ordered in 2025
— every zero row has been filtered out, exactly the rows the question asked for.

**21.**
```sql
SELECT p.product_name,
       count(r.review_id) FILTER (WHERE r.rating >= 4) AS good,
       count(r.review_id)                              AS all_reviews
FROM   products p
LEFT JOIN reviews r ON r.product_id = p.product_id
WHERE  p.category_id = 10
GROUP  BY p.product_id
ORDER  BY p.product_name;
```
→ 5 rows; Laptop Stand and Webcam HD show `0 | 0`. `FILTER` conditions on the
right table are safe — they act inside the aggregate, not on the rows.

**22.**
```sql
SELECT c.customer_id, o.order_id
FROM   orders o
RIGHT JOIN customers c ON c.customer_id = o.customer_id
WHERE  c.customer_id BETWEEN 20 AND 24
ORDER  BY c.customer_id, o.order_id;
```
→ 7 rows; customers 22 and 23 with `␀`. As a left join: `FROM customers c LEFT
JOIN orders o ON o.customer_id = c.customer_id` with the same `WHERE`.

**23.**
```sql
SELECT cat.category_name, count(p.product_id)
FROM   products p
RIGHT JOIN categories cat ON cat.category_id = p.category_id
GROUP  BY cat.category_id
ORDER  BY cat.category_id;
```
→ 10 rows, three zeros — the same as Part 6.

**24.**
```sql
SELECT count(DISTINCT c.customer_id)
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE  o.status = 'delivered';
```
→ 18: the customers with at least one delivered order. The `WHERE` rejected the
4 NULL-extended rows *and* the customers whose orders were all non-delivered —
an inner join in disguise.

**25.** → 30 rows. A condition in `ON` only controls **matching**; a left join
keeps every left row whether or not it matched. Non-German customers are kept,
each with one NULL-extended row (20 rows), plus the German customers' 9 orders
and Hannah's NULL-extended row (10 rows).

### Section B

**26.**
```sql
SELECT c.country,
       count(DISTINCT c.customer_id) AS customers,
       count(o.order_id)             AS orders
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP  BY c.country
ORDER  BY orders, c.country
LIMIT  5;
```
→ Russia `1 | 0`, South Korea `1 | 0`, then Brazil, Czechia (1 order each),
China (2). `count(DISTINCT c.customer_id)` is needed because a customer with
several orders appears on several rows.

**27.**
```sql
SELECT c.loyalty_tier,
       count(DISTINCT c.customer_id) AS customers,
       count(o.order_id)             AS orders,
       round(count(o.order_id)::numeric / count(DISTINCT c.customer_id), 2) AS per_customer
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP  BY c.loyalty_tier
ORDER  BY per_customer DESC;
```
→ platinum 5.50, gold 4.40, silver 2.33, bronze 1.43, `␀` 0.75. Neat evidence
that the loyalty tiers mean something.

**28.**
```sql
SELECT e.department, count(o.order_id) AS orders
FROM   employees e
LEFT JOIN orders o ON o.employee_id = e.employee_id
GROUP  BY e.department
ORDER  BY orders DESC, e.department;
```
→ Sales 54, Management 0, Support 0, Warehouse 0. Compare Day 27 problem 37:
the inner join could only ever show Sales.

**29.**
```sql
SELECT p.product_name,
       COALESCE(sum(oi.quantity), 0) AS units,
       COALESCE(round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2), 0) AS revenue
FROM   products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
GROUP  BY p.product_id
ORDER  BY revenue, p.product_name
LIMIT  5;
```
→ Bookshelf, Old Phone 2020, Webcam HD at 0, then SQL Performance Explained
174.75, The Pragmatic Programmer 180.00.

**30.**
```sql
SELECT cat.category_name,
       COALESCE(sum(p.stock_quantity), 0) AS units,
       count(p.product_id)                AS products
FROM   categories cat
LEFT JOIN products p ON p.category_id = cat.category_id
GROUP  BY cat.category_id
ORDER  BY cat.category_id;
```
→ 10 rows; the three parent categories show `0 | 0`.

**31.**
```sql
SELECT p.product_name,
       count(r.review_id) AS reviews,
       COALESCE(round(avg(r.rating), 2)::text, 'no reviews') AS avg_rating
FROM   products p
LEFT JOIN reviews r ON r.product_id = p.product_id
WHERE  p.category_id = 1
GROUP  BY p.product_id
ORDER  BY p.product_name;
```
→ 4 rows; only the headphones have a review. The `::text` is required because
`COALESCE`'s arguments must share a type (Day 17).

**32.**
```sql
SELECT c.first_name, c.last_name,
       COALESCE(max(o.order_date)::text, 'never') AS last_order
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP  BY c.customer_id
ORDER  BY max(o.order_date) NULLS FIRST, c.customer_id
LIMIT  6;
```
→ Daniel, Nina, Hannah, Arjun (`never`), then Carlos (2024-04-15), Marie
(2024-05-24). Sorting by the real date, not the text, keeps the order right.

**33.**
```sql
SELECT c.customer_id, c.first_name,
       CASE WHEN count(o.order_id) = 0 THEN 'never ordered'
            WHEN count(o.order_id) = 1 THEN 'one-time'
            ELSE 'repeat'
       END AS segment
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP  BY c.customer_id
ORDER  BY c.customer_id;
```
→ 24 rows. With `count(*)` the four never-orderers would be labelled
`one-time`.

**34.**
```sql
SELECT s.supplier_name,
       count(p.product_id) FILTER (WHERE p.stock_quantity = 0) AS out_of_stock,
       count(p.product_id)                                    AS products
FROM   suppliers s
LEFT JOIN products p ON p.supplier_id = s.supplier_id
GROUP  BY s.supplier_id
ORDER  BY out_of_stock DESC, s.supplier_name;
```
→ Pacific Components 2 of 6, Atlas Furniture Co 1 of 3, the rest 0.

**35.**
```sql
SELECT o.order_id, COALESCE(e.first_name, 'self-service') AS salesperson, o.status
FROM   orders o
LEFT JOIN employees e ON e.employee_id = o.employee_id
WHERE  o.status IN ('cancelled', 'returned')
ORDER  BY o.order_id;
```
→ 5 rows; orders 14 and 35 are self-service.

**36.**
```sql
SELECT date_trunc('month', o.order_date)::date AS month,
       count(*)                                  AS orders,
       count(e.employee_id)                      AS assisted,
       count(*) - count(e.employee_id)           AS self_service
FROM   orders o
LEFT JOIN employees e ON e.employee_id = o.employee_id
WHERE  o.order_date < '2024-07-01'
GROUP  BY 1
ORDER  BY 1;
```
→ 6 rows. Here `count(*)` is exactly right: the left table is `orders`, and each
order is one row whether or not it matched.

**37.**
```sql
SELECT CASE WHEN GROUPING(cat.category_name) = 1 THEN 'ALL' ELSE cat.category_name END AS category,
       count(p.product_id) AS products
FROM   categories cat
LEFT JOIN products p ON p.category_id = cat.category_id
GROUP  BY ROLLUP (cat.category_name)
ORDER  BY GROUPING(cat.category_name), cat.category_name;
```
→ 11 rows; `ALL` = 25.

**38.**
```sql
SELECT p.product_name, p.stock_quantity, count(oi.order_item_id) AS times_sold
FROM   products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
WHERE  p.stock_quantity = 0
GROUP  BY p.product_id
ORDER  BY p.product_name;
```
→ 4 rows; only Budget Laptop 15 sold (3 times) before running out.

**39.**
```sql
SELECT c.customer_id, c.first_name, c.signup_date,
       min(o.order_date)                 AS first_order,
       min(o.order_date) - c.signup_date AS days_to_first
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP  BY c.customer_id
ORDER  BY days_to_first NULLS LAST, c.customer_id
LIMIT  5;
```
→ Fatima −54 (Day 27's data anomaly again), Liu 0, Lucas 2, Grace 4, Chloe 6.

**40.**
```sql
SELECT c.customer_id, c.first_name, c.signup_date
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
                  AND o.order_date < c.signup_date + 30
GROUP  BY c.customer_id
HAVING count(o.order_id) = 0
ORDER  BY c.customer_id;
```
→ 17 customers. The `ON` condition refers to **both** tables — "attach only
orders placed within 30 days of this customer's signup" — which is perfectly
legal. The `HAVING` then keeps customers to whom nothing was attached.

**41.**
```sql
SELECT e.first_name, e.last_name, e.department, count(o.order_id) AS orders
FROM   employees e
LEFT JOIN orders o ON o.employee_id = e.employee_id
                  AND o.status = 'delivered'
WHERE  e.department = 'Sales'
GROUP  BY e.employee_id
ORDER  BY orders DESC;
```
→ 5 rows; Marcus Webb (the Sales Director) has 0.

**42.**
```sql
SELECT cat.category_name,
       string_agg(p.product_name, ', ' ORDER BY p.product_name) AS products
FROM   categories cat
LEFT JOIN products p ON p.category_id = cat.category_id
GROUP  BY cat.category_id
ORDER  BY cat.category_id;
```
→ 10 rows; `string_agg` over only `NULL`s is `NULL`.

**43.**
```sql
SELECT r.rating, count(*)
FROM   products p
LEFT JOIN reviews r ON r.product_id = p.product_id
GROUP  BY r.rating
ORDER  BY r.rating NULLS FIRST;
```
→ `␀ | 8` (the unreviewed products), then 2, 3, 4, 5. Here `count(*)` is what
you want: each unreviewed product is one row in the `␀` group. Label it with
`COALESCE(r.rating::text, 'unreviewed')` for a report.

**44.**
```sql
SELECT o.order_id, o.shipping_cost,
       count(pay.payment_id) AS payment_rows,
       COALESCE(sum(pay.amount) FILTER (WHERE pay.status = 'captured'), 0)
         - COALESCE(sum(pay.amount) FILTER (WHERE pay.status = 'refunded'), 0) AS net_paid
FROM   orders o
LEFT JOIN payments pay ON pay.order_id = o.order_id
WHERE  o.order_id IN (4, 8, 23, 58)
GROUP  BY o.order_id
ORDER  BY o.order_id;
```
→ orders 4 and 58: `0` rows, `0`; orders 8 and 23: 2 rows, `0.00` (paid then
refunded).

**45.**
```sql
SELECT round(count(r.review_id)::numeric / count(DISTINCT p.product_id), 2) AS all_products
FROM   products p
LEFT JOIN reviews r ON r.product_id = p.product_id;                         -- 1.44

SELECT round(count(r.review_id)::numeric / count(DISTINCT p.product_id), 2) AS reviewed_only
FROM   products p
JOIN   reviews r ON r.product_id = p.product_id;                            -- 2.12
```
36 / 25 = 1.44 versus 36 / 17 = 2.12. The first answers "how many reviews does a
product get?"; the second "how many reviews does a *reviewed* product get?".
Same numerator, different denominator, chosen by the join type.

### Section C

**46.**
```sql
SELECT p.product_name, s.country
FROM   products p
JOIN   suppliers s ON s.supplier_id = p.supplier_id
WHERE  s.country IN ('Germany', 'Sweden')
ORDER  BY 2, 1;
```
→ 6 rows.

**47.**
```sql
SELECT c.first_name, count(*)
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
WHERE  o.status = 'delivered'
GROUP  BY c.customer_id
HAVING count(*) >= 5
ORDER  BY 2 DESC;
```
→ Emily 6, Anna 5, James 5.

**48.**
```sql
SELECT count(*) FILTER (WHERE status = 'delivered') AS delivered,
       count(*)                                     AS all_orders,
       round(100.0 * count(*) FILTER (WHERE status = 'delivered') / count(*), 1) AS pct
FROM   orders;
```
→ `47 | 60 | 78.3`.

**49.**
```sql
SELECT department, max(salary) - min(salary) AS spread
FROM   employees
GROUP  BY department
HAVING count(*) > 1
ORDER  BY spread DESC;
```
→ Sales 57000.00, Warehouse 34500.00, Support 34000.00.

**50.**
```sql
SELECT upper(left(first_name, 1)) || '. ' || last_name AS short_name
FROM   employees
ORDER  BY last_name;
```
→ 12 rows, starting `T. Becker`.

**51.**
```sql
SELECT split_part(email, '@', 1) AS local_part
FROM   customers
WHERE  country = 'Germany'
ORDER  BY 1;
```
→ anna.mueller, hannah.schmidt, lucas.meyer, tom.becker.

**52.**
```sql
SELECT product_name, length(product_name) AS len
FROM   products
ORDER  BY len DESC, product_name
LIMIT  3;
```
→ Designing Data-Intensive Applications (37), Noise Cancelling Headphones
(27), SQL Performance Explained (25).

### Section D

**53.** Two queries:
```sql
SELECT c.customer_id, count(o.order_id) AS orders
FROM   customers c LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP  BY c.customer_id ORDER BY c.customer_id;

SELECT c.customer_id, count(r.review_id) AS reviews
FROM   customers c LEFT JOIN reviews r ON r.customer_id = c.customer_id
GROUP  BY c.customer_id ORDER BY c.customer_id;
```
If you joined both to `customers` in one query, each customer's rows would be
every **combination** of one of their orders with one of their reviews: Anna,
with 6 orders and 4 reviews, would produce 24 rows, and both `count`s would say
24. Joining two independent "many" tables to the same parent multiplies them.
Day 30 shows it; Day 34 fixes it by aggregating each side first.

**54.**
```sql
SELECT c.customer_id, c.first_name, c.last_name
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP  BY c.customer_id
HAVING count(o.order_id) = 0
ORDER  BY c.customer_id;
```
→ Daniel Kim, Nina Petrova, Hannah Schmidt, Arjun Mehta. It works, but grouping
every customer just to find the empty ones is roundabout. Tomorrow:
`LEFT JOIN … WHERE o.order_id IS NULL`, no grouping at all.

**55.** A left join collapses when the `WHERE` condition is **false or unknown
for the NULL-extended rows**. `NULL = 'delivered'` is `UNKNOWN`, so those rows
go. But `NULL IS DISTINCT FROM 'x'` is **`TRUE`** (Day 9), so the NULL-extended
rows survive. The rule isn't "never mention the right table in `WHERE`" — it's
"know what your condition does to a row full of `NULL`s". Tomorrow's anti-join
uses exactly this: `WHERE o.order_id IS NULL` is true *only* for the
NULL-extended rows.

**56.**
```sql
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
                  AND o.order_date >= '2025-01-01'
WHERE  c.is_active
```
For the manager: *"The report was only allowed to show a customer if it could
find a 2025 purchase to show next to them, so customers who hadn't bought
anything this year were left off instead of being shown with zero."*

---

## Day 28 Checklist

- [ ] I can write `LEFT JOIN` and predict its row count (inner rows + unmatched
      left rows)
- [ ] I know which table is preserved
- [ ] **I count `right_table.pk`, never `count(*)`, after a left join**
- [ ] I know `sum` over no rows is `NULL` and decide deliberately whether to
      `COALESCE`
- [ ] I never `COALESCE` an average to zero
- [ ] **I put conditions on the optional table in `ON`, and conditions on the
      preserved table in `WHERE`**
- [ ] I can explain the "left join became an inner join" bug with the processing
      order
- [ ] I know a preserved-table condition in `ON` doesn't filter anything
- [ ] I rewrite every `RIGHT JOIN` as a `LEFT JOIN`
- [ ] I test the right table's primary key to detect "no match"
- [ ] I use a `LEFT JOIN` from the full list to make empty groups appear

---

## What's next

**Day 29 — `FULL OUTER JOIN` and anti-joins.** A full join keeps unmatched rows
from **both** sides at once. More importantly, you'll turn today's
"NULL-extended row" into a precision tool: `LEFT JOIN … WHERE right.pk IS NULL`
lists exactly the rows with **no** match — the customers who never ordered, the
products never sold, the orders never paid — by name, in one short query.
