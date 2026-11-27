# Day 38 — `EXISTS` and Correlated Subqueries

> **Phase** 5 · Subqueries & CTEs
> **Level** Confident Beginner
> **Time** 120–150 minutes
> **Prerequisites** Days 01–37
> **New concepts** Correlated subqueries (the inner query refers to the outer row) · the per-row evaluation model · `EXISTS` / `NOT EXISTS` · `SELECT 1` convention · the forgotten-correlation bug · alias shadowing · correlated scalar subqueries in `SELECT` and `WHERE` · "row with the max per group" · rank and running count by correlation · relational division ("customers who bought **every** …") with double `NOT EXISTS` · how PostgreSQL plans them (Semi Join, Anti Join, SubPlan)

---

## Why this matters

Every subquery so far stood alone: you could cut it out, run it, and get the same
answer. That's why it could only answer whole-table questions — *the* average, *the*
list of returning customers.

Today the inner query looks **at the row the outer query is currently
considering**: "the average price **of this product's category**", "does an
order exist **for this customer**", "is there a later order **by the same
customer**". That single idea — correlation — unlocks per-group comparisons,
"latest X per Y", ranking without window functions, and the one anti-join that can
never be poisoned by `NULL`: `NOT EXISTS`.

It's also the most interviewed subquery topic: "`EXISTS` vs `IN`", "rewrite this
`NOT IN`", and "customers who bought every product in a category" (relational
division) are classics.

---

## Part 1 — `EXISTS`

```sql
SELECT c.customer_id, c.first_name
FROM   customers c
WHERE  EXISTS (SELECT 1
               FROM   orders o
               WHERE  o.customer_id = c.customer_id
                 AND  o.status = 'returned')
ORDER  BY 1;
```

```
 customer_id | first_name
-------------+------------
          14 | Laura
          15 | Peter
(2 rows)
```

**What happened.** Look at `o.customer_id = c.customer_id` inside the
parentheses. `c` isn't defined in the subquery — it's the **outer** query's
alias. So for each customer the outer query considers, the subquery asks: "is
there at least one returned order **for this customer**?"

- **`EXISTS (subquery)`** is `true` if the subquery returns at least one row,
  `false` if it returns none. It is never `NULL`.
- The **columns** the subquery selects don't matter — only whether a row exists.
  The documentation: *a common coding convention is to write all `EXISTS` tests in
  the form `EXISTS(SELECT 1 WHERE …)`.* `SELECT *`, `SELECT NULL`, `SELECT 42` all
  behave identically.
- PostgreSQL stops looking as soon as it finds **one** row — the documentation:
  *the subquery will generally only be executed long enough to determine whether
  at least one row is returned.*

A subquery that refers to the outer query is **correlated**. The documentation's
wording: variables from the surrounding query *act as constants during any one
evaluation of the subquery*.

### The mental model: once per outer row

Read a correlated subquery as a loop:

```
for each row c in customers:
    run the subquery with c.customer_id plugged in
    keep c if the subquery found anything
```

That's the **logical** model — what the query *means*. PostgreSQL is free to
execute it differently (usually far faster), as Part 6 shows. But reason about
correctness with the loop.

### `EXISTS` vs `IN`

The same question with Day 37's tool: `WHERE customer_id IN (SELECT customer_id
FROM orders WHERE status = 'returned')`. Same two rows. Both are semi-joins; both
return each customer once. Differences:

| | `IN (SELECT col …)` | `EXISTS (SELECT 1 … correlated)` |
|---|---|---|
| Compares | one expression (or row value) with a list | anything you can write in a `WHERE` |
| Multi-column / non-equality match | row values only | any condition — `<`, `BETWEEN`, several columns |
| `NULL`s in the subquery | harmless for `IN`, **fatal for `NOT IN`** | irrelevant — rows either exist or don't |

---

## Part 2 — `NOT EXISTS`: the anti-join you can trust

Day 37's disaster — employees who never took an order, where `NOT IN` returned
nothing:

```sql
SELECT e.employee_id, e.first_name
FROM   employees e
WHERE  NOT EXISTS (SELECT 1 FROM orders o WHERE o.employee_id = e.employee_id)
ORDER  BY 1;
```

```
 employee_id | first_name
-------------+------------
           1 | Sofia
           2 | Marcus
           3 | Aiko
           4 | Priya
           8 | Grace
           9 | Ivan
          10 | Chen
          11 | Fatima
(8 rows)
```

Correct, first time. The self-service orders' `NULL` `employee_id` simply never
equals `e.employee_id`, so those orders are never "found" — and "not found"
means `NOT EXISTS` is `true`. There's no three-valued logic to go wrong:
`EXISTS` only ever answers `true` or `false`.

Leaf categories — Day 37's other poisoned query:

```sql
SELECT cat.category_name
FROM   categories cat
WHERE  NOT EXISTS (SELECT 1 FROM categories ch WHERE ch.parent_category_id = cat.category_id)
ORDER  BY 1;
```

→ 6 categories, despite the three roots' `NULL` parent ids.

> **Rule: for "rows with no matching row", write `NOT EXISTS`** (or Day 29's
> `LEFT JOIN … IS NULL`). Never `NOT IN (SELECT …)`.

### Conditions in the subquery

Everything that describes *which* matching rows count goes inside, just like an
anti-join's `ON` (Day 29):

```sql
SELECT o.order_id
FROM   orders o
WHERE  NOT EXISTS (SELECT 1 FROM payments p
                   WHERE  p.order_id = o.order_id
                     AND  p.status   = 'captured')
ORDER  BY 1;
```

→ the six unpaid orders.

---

## Part 3 — Two bugs that return every row (or none)

### Forgetting the correlation

```sql
SELECT count(*)
FROM   customers c
WHERE  EXISTS (SELECT 1 FROM orders o WHERE o.status = 'returned');       -- 24
```

The subquery never mentions `c`. It asks "does **any** returned order exist,
anywhere?" — yes — so it's `true` for all 24 customers. Its `NOT EXISTS` twin
returns 0. **An uncorrelated `EXISTS` is either true for every row or false for
every row.** If an `EXISTS` query returns "everything" or "nothing", check for
the missing `outer.x = inner.x`.

### Alias shadowing

```sql
SELECT count(*)
FROM   customers c
WHERE  EXISTS (SELECT 1 FROM orders c WHERE c.customer_id = c.customer_id);  -- 24
```

Inside the subquery, the inner `c` (orders) **hides** the outer `c`
(customers). `c.customer_id = c.customer_id` compares an order with itself —
always true. No error; every customer "has orders". Name the inner alias
differently (`o`) — and give aliases that say what they are.

A nearer relative: `WHERE o.customer_id = customer_id` with an unqualified
column. PostgreSQL resolves an unqualified name to the **innermost** table that
has it — here `orders` — so the condition compares `orders.customer_id` with
itself. **Qualify every column in a correlated subquery.**

---

## Part 4 — Correlated scalar subqueries

A correlated subquery that returns one value per outer row can go anywhere a value
can.

### In the `SELECT` list: a per-row lookup

```sql
SELECT c.first_name,
       (SELECT count(*)         FROM orders o WHERE o.customer_id = c.customer_id) AS orders,
       (SELECT max(o.order_date) FROM orders o WHERE o.customer_id = c.customer_id) AS last_order
FROM   customers c
WHERE  c.country IN ('Germany', 'India')
ORDER  BY 1;
```

```
 first_name | orders | last_order
------------+--------+------------
 Anna       |      6 | 2025-06-19
 Arjun      |      0 | ␀
 Hannah     |      0 | ␀
 Lucas      |      1 | 2025-01-15
 Rajesh     |      3 | 2024-10-24
 Tom        |      2 | 2024-12-27
(6 rows)
```

Notice what you *didn't* need: no `LEFT JOIN`, no `GROUP BY`, no `COALESCE` for
the count (`count(*)` over no rows is 0), and no possible fan-out — each subquery
reads its own rows. Several independent children of one parent (Day 30's
problem) can be written as several correlated subqueries side by side.

### In `WHERE`: compare with your own group

Products above **their own category's** average — Day 36's challenge, finally in
one query:

```sql
SELECT p.product_name, p.category_id, p.price
FROM   products p
WHERE  p.price > (SELECT avg(p2.price)
                  FROM   products p2
                  WHERE  p2.category_id = p.category_id)
ORDER  BY p.category_id, p.price DESC;
```

→ 11 products. The outer `p` and inner `p2` are the same table — the aliases keep
them apart.

### The row with the maximum per group

The most expensive product in each category (all ties included):

```sql
SELECT p.category_id, p.product_name, p.price
FROM   products p
WHERE  p.price = (SELECT max(p2.price) FROM products p2 WHERE p2.category_id = p.category_id)
ORDER  BY 1;
```

→ 7 rows. And each customer's latest order:

```sql
SELECT o.customer_id, o.order_id, o.order_date
FROM   orders o
WHERE  o.order_date = (SELECT max(o2.order_date) FROM orders o2
                       WHERE  o2.customer_id = o.customer_id)
  AND  o.customer_id IN (1, 3, 6, 10)
ORDER  BY 1;
```

```
 customer_id | order_id | order_date
-------------+----------+------------
           1 |       59 | 2025-06-19
           3 |       58 | 2025-06-02
           6 |       56 | 2025-04-28
          10 |       47 | 2024-11-22
(4 rows)
```

"Top-1 per group" is one of the most asked query shapes in interviews. This is
version one; Day 5's `DISTINCT ON` is the Postgres-only version; Day 44's
`LATERAL` and Day 47's `ROW_NUMBER()` are the modern ones.

### The same shape, with `NOT EXISTS`

"An order for which **no later** order by the same customer exists" is also the
latest order:

```sql
SELECT c.first_name, o.order_id, o.order_date
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id
WHERE  NOT EXISTS (SELECT 1 FROM orders o2
                   WHERE  o2.customer_id = o.customer_id
                     AND  o2.order_date  < o.order_date)
  AND  c.country = 'Germany'
ORDER  BY 1;
```

This one finds the **first** order (no *earlier* one) — Anna 3, Lucas 53, Tom 30.
It's Day 35's self anti-join (problem 49), spelled with `NOT EXISTS`.

### Ranking without window functions

Each employee's salary rank within their department — "one plus the number of
colleagues who earn more":

```sql
SELECT e.first_name, e.department, e.salary,
       (SELECT count(*) FROM employees e2
        WHERE  e2.department = e.department AND e2.salary > e.salary) + 1 AS dept_rank
FROM   employees e
ORDER  BY e.department, dept_rank;
```

→ 12 rows; Marcus 1, Tom 2 … Liam 5 in Sales. Day 32 did this with a self join and
`GROUP BY`; the correlated version needs neither. (It's also *O*(n²) — fine for
12 employees, painful for a million. Day 47's `RANK()` does it in one sorted pass.)

---

## Part 5 — "Every": relational division

"Customers who have bought **every** programming book." Not *any* — every.

SQL has no `FOR ALL`, so turn it around, as mathematicians do:

> A customer bought every programming book
> ⇔ there is **no** programming book that they did **not** buy.

Two `NOT EXISTS`, nested:

```sql
SELECT c.customer_id, c.first_name
FROM   customers c
WHERE  NOT EXISTS (
         SELECT 1
         FROM   products p
         WHERE  p.category_id = 9
           AND  NOT EXISTS (
                  SELECT 1
                  FROM   orders o
                  JOIN   order_items oi ON oi.order_id = o.order_id
                  WHERE  o.customer_id = c.customer_id
                    AND  oi.product_id = p.product_id));
```

```
 customer_id | first_name
-------------+------------
          19 | Michael
(1 row)
```

Read it inside out: for customer `c` and book `p`, the innermost query asks "did
`c` buy `p`?". The middle query collects the books for which the answer is *no*.
The outer `NOT EXISTS` keeps customers for whom that collection is empty. Michael
O'Connor's order 38 contained all four books.

This is **relational division** — the ÷ operator of relational algebra (Day 26),
the one Codd defined but SQL never got a keyword for.

The counting alternative:

```sql
SELECT o.customer_id
FROM   orders o
JOIN   order_items oi ON oi.order_id   = o.order_id
JOIN   products p     ON p.product_id  = oi.product_id
WHERE  p.category_id = 9
GROUP  BY o.customer_id
HAVING count(DISTINCT oi.product_id) = (SELECT count(*) FROM products WHERE category_id = 9);
```

→ 19. Easier to read; but it's only correct if the purchases can't include
anything outside the target set (here the `WHERE` guarantees that), and it behaves
differently when the target set is **empty**: double `NOT EXISTS` returns
*every* customer ("they bought all zero books"), the count returns nobody. Know
which you need.

🎯 **Interview** — "Find customers who bought all products in a category" is a
favourite senior question precisely because the naive `IN` answer means "any".

---

## Part 6 — How PostgreSQL actually runs these

The loop in Part 1 is the meaning, not the method. 👀 Peek at the plan (Day 75
teaches `EXPLAIN`):

```sql
EXPLAIN (COSTS OFF)
SELECT c.customer_id FROM customers c
WHERE  NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);
```

```
                  QUERY PLAN
----------------------------------------------
 Hash Anti Join
   Hash Cond: (c.customer_id = o.customer_id)
   ->  Seq Scan on customers c
   ->  Hash
         ->  Seq Scan on orders o
(5 rows)
```

No loop: PostgreSQL recognised the pattern, built a hash table of order customer
ids once, and ran an **anti join** — exactly as it would for Day 29's `LEFT JOIN …
IS NULL`. `EXISTS` becomes a **Semi Join** the same way. Now the `NOT IN` version
of the same question:

```sql
EXPLAIN (COSTS OFF)
SELECT c.customer_id FROM customers c
WHERE  customer_id NOT IN (SELECT customer_id FROM orders);
```

```
             QUERY PLAN
------------------------------------
 Seq Scan on customers c
   Filter: (NOT (hashed SubPlan 1))
   SubPlan 1
     ->  Seq Scan on orders
(4 rows)
```

A filter with a **SubPlan** — PostgreSQL can't turn `NOT IN` into an anti join,
because of its `NULL` semantics. When the subquery's result fits in memory it's
hashed (fast); when it doesn't, the plan checks the list row by row. That's the
performance half of "prefer `NOT EXISTS`".

Correlated **scalar** subqueries in the `SELECT` list (Part 4) are usually run as
a SubPlan — genuinely once per outer row. On a few thousand rows with an index on
the inner key, that's fine; on millions, rewrite as a join to a pre-aggregated
derived table (Day 34) or a window function (Day 46). Correct first, then fast.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Uncorrelated `EXISTS` (forgot `inner.x = outer.x`) | True for every row or none | Correlate it |
| 2 | Inner alias shadows outer alias | Condition compares a row with itself | Distinct aliases |
| 3 | Unqualified column in a correlated subquery | Resolves to the inner table | Qualify every column |
| 4 | `NOT IN (SELECT …)` | `NULL` poisoning (Day 37) | `NOT EXISTS` |
| 5 | Subset condition outside the subquery | Answers a different question | Put it inside the `EXISTS` |
| 6 | "Bought every X" written with `IN` | Means "bought any X" | Double `NOT EXISTS` or count |
| 7 | Division over an empty target set | `NOT EXISTS` → everyone; count → no one | Decide which you mean |
| 8 | Correlated scalar subqueries over huge tables | Per-row SubPlan, slow | Join to a derived table / window function |
| 9 | Correlated subquery returning several rows | `more than one row returned` | Aggregate, or use `EXISTS` |

---

## Interview angles

- **Junior** — "What does `EXISTS` return?" → `true` if the subquery returns at
  least one row, else `false`; never `NULL`; the select list is irrelevant.
- **Mid** — "`EXISTS` vs `IN`?" → Both semi-joins; `EXISTS` can use any
  correlated condition; `NOT EXISTS` is `NULL`-safe where `NOT IN` isn't; in
  PostgreSQL `IN`/`EXISTS` usually get the same plan.
- **Mid** — "What's a correlated subquery?" → An inner query that references the
  outer row; logically evaluated per outer row. Give "above own category's
  average".
- **Mid** — "Latest order per customer." → Correlated `max`; mention `DISTINCT
  ON`, `LATERAL`, `ROW_NUMBER` and tie behaviour.
- **Senior** — "Customers who bought every product in category X." → Double
  `NOT EXISTS` (relational division) or `HAVING count(DISTINCT) = (SELECT count(*)
  …)`; explain the empty-set difference.
- **Senior** — "Is a correlated subquery executed once per row?" → Logically
  yes; physically, PostgreSQL pulls up `EXISTS`/`NOT EXISTS`/`IN` into semi/anti
  joins, but correlated scalar subqueries in the `SELECT` list generally run as a
  per-row SubPlan. Show it with `EXPLAIN`.

### 🏢 Reported in real interviews

- **Meta** (reported, "Facebook friend recommendations") — *"Recommend pairs of
  users who attended at least two of the same private events and are not already
  friends."* The "not already friends" part is a `NOT EXISTS` against the
  friendships table on **both** directions of the pair.
- **Meta** (reported, "active user retention") — *"Users active this month who
  were also active last month."* A correlated `EXISTS` on the previous period.
  Recast: customers with a 2025 order who also ordered before 2025:
  ```sql
  SELECT DISTINCT o.customer_id
  FROM   orders o
  WHERE  o.order_date >= '2025-01-01'
    AND  EXISTS (SELECT 1 FROM orders o2
                 WHERE  o2.customer_id = o.customer_id
                   AND  o2.order_date  < '2025-01-01')
  ORDER  BY 1;
  ```
  → 1, 3, 5, 6, 16, 20.
- **Etsy** (reported, Nick Singh's list) — *"Customers whose earliest purchase was
  at least $50."* A correlated `min(order_date)` picks each customer's first order;
  then filter its value. Section B, problem 35.
- **Google** (reported) — *"Each Android customer's latest purchase and its
  details."* Part 4's latest-order query.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| EXPLAIN | A command that shows the plan PostgreSQL would use for a query, without running it. | 👀 Peek: put `EXPLAIN` in front of any `SELECT` you know and look at the output. | Day 75 |
| window function | A calculation across related rows that keeps every row (running totals, rankings) instead of collapsing them like `GROUP BY`. | — | Day 46 |

---

## Practice

> **Available:** everything from Days 1–37, plus correlated subqueries, `EXISTS`
> and `NOT EXISTS`.
>
> **Not available:** CTEs, `LATERAL`, window functions.

### Section A — Drill (new concept only)

1. Products with at least one review of 2 stars or less, with `EXISTS`.
2. Products never ordered, with `NOT EXISTS`.
3. Suppliers with at least one product priced over 500.
4. Customers who have never written a review.
5. Employees who manage nobody — `NOT EXISTS` (compare Day 37, problem 6).
6. Leaf categories, with `NOT EXISTS`.
7. Orders with no captured payment.
8. Customers who ordered both before and during 2025 (two `EXISTS`).
9. Gold customers with their number of reviews, as a correlated scalar subquery.
10. Furniture products with units sold (0 if none), as a correlated scalar
    subquery.
11. Employees earning more than their own department's average.
12. The cheapest product in each category (ties included).
13. The five earliest "first orders" (each customer's first order).
14. For products 1, 2, 4 and 7: the review with the most helpful votes.
15. Run `SELECT count(*) FROM customers c WHERE EXISTS (SELECT 1 FROM orders o
    WHERE o.status = 'cancelled');` Explain the result.
16. Company-wide salary rank for the top five earners, by correlated count.
17. Customers who have bought **every** laptop (category 3). Explain the result.
18. Customers who have bought at least three **different** accessories.
19. Salespeople who have taken orders but never had one cancelled.

### Section B — Combination (with Days 01–37)

20. German customers with their total goods bought, as a correlated scalar
    subquery. What does Hannah show, and why isn't it 0?
21. Electronics products with their category average and their share of the
    category's total list price.
22. Customers whose most recent order is not pending — show that order.
23. Active customers with no order in the 180 days up to 2025-07-07.
24. Products that have received both a five-star and a two-star-or-lower review.
25. The longest-serving employee in each department.
26. Customers who placed an order within 7 days of signing up (or before).
27. Customers active in 2025 who had also ordered before 2025 (Meta retention).
28. Orders followed by another order from the same customer within 60 days.
29. Customers whose **first** order was worth at least 500 (Etsy).
30. The top two products by price in each category (ties included), by
    correlated count.
31. Per supplier: products, and products that have at least one review.
32. Pairs of employees in the same department whose salaries are within 5000.

### Section C — Recall (Days 19, 23, 32, 37)

33. (Day 37) Products dearer than **some** furniture but cheaper than **every**
    laptop.
34. (Day 16) Average membership length (days to 2025-07-07) per loyalty tier.
35. (Day 22) Five-star reviews, reviews under 3 stars, and the percentage of
    reviews that are 4 or 5 stars, in one row.

### Section D — Challenge

36. Rewrite Day 35's Report 7 check "reviews by customers who never bought the
    product" with `NOT EXISTS`. Which version do you find clearer?
37. Write relational division for "customers who have reviewed every product
    they've bought". Who qualifies? Be careful with customers who bought nothing.
38. Explain, with the loop model, why `WHERE o.order_date = (SELECT max(o2.order_date)
    FROM orders o2 WHERE o2.customer_id = o.customer_id)` can return **two** rows for
    one customer.
39. A correlated subquery in the `SELECT` list of a report over 2 million customers
    takes 40 seconds. Describe two rewrites and why each is faster.

---

## Solutions

### Section A

**1.**
```sql
SELECT p.product_name
FROM   products p
WHERE  EXISTS (SELECT 1 FROM reviews r WHERE r.product_id = p.product_id AND r.rating <= 2)
ORDER  BY 1;
```
→ Budget Laptop 15, Office Chair, Wireless Mouse.

**2.**
```sql
SELECT p.product_name
FROM   products p
WHERE  NOT EXISTS (SELECT 1 FROM order_items oi WHERE oi.product_id = p.product_id)
ORDER  BY 1;
```
→ Bookshelf, Old Phone 2020, Webcam HD.

**3.**
```sql
SELECT s.supplier_name
FROM   suppliers s
WHERE  EXISTS (SELECT 1 FROM products p WHERE p.supplier_id = s.supplier_id AND p.price > 500)
ORDER  BY 1;
```
→ Pacific Components, TechSource Global.

**4.**
```sql
SELECT c.first_name, c.last_name
FROM   customers c
WHERE  NOT EXISTS (SELECT 1 FROM reviews r WHERE r.customer_id = c.customer_id)
ORDER  BY 2;
```
→ 8 customers.

**5.**
```sql
SELECT e.first_name
FROM   employees e
WHERE  NOT EXISTS (SELECT 1 FROM employees r WHERE r.manager_id = e.employee_id)
ORDER  BY 1;
```
→ 8 employees — no `NULL` guard needed, unlike `NOT IN`.

**6.** Part 2 → 6 leaf categories.

**7.** Part 2 → orders 4, 14, 35, 58, 59, 60.

**8.**
```sql
SELECT c.first_name
FROM   customers c
WHERE  EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
                                        AND o.order_date >= '2025-01-01')
  AND  EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
                                        AND o.order_date <  '2025-01-01')
ORDER  BY 1;
```
→ Anna, Emily, Fatima, Grace, James, Sofia. (Two separate subqueries may reuse the
alias `o` — each has its own scope.)

**9.**
```sql
SELECT c.first_name,
       (SELECT count(*) FROM reviews r WHERE r.customer_id = c.customer_id) AS reviews
FROM   customers c
WHERE  c.loyalty_tier = 'gold'
ORDER  BY 2 DESC, 1;
```
→ Anna 4, James 3, Olivia 3, Fatima 2, Laura 1.

**10.**
```sql
SELECT p.product_name,
       (SELECT COALESCE(sum(oi.quantity), 0) FROM order_items oi
        WHERE  oi.product_id = p.product_id) AS units
FROM   products p
WHERE  p.category_id = 7
ORDER  BY 2 DESC;
```
→ Office Chair 5, Standing Desk 4, Bookshelf 0. `sum` over no rows is `NULL`,
hence the `COALESCE` inside.

**11.**
```sql
SELECT e.first_name, e.salary
FROM   employees e
WHERE  e.salary > (SELECT avg(e2.salary) FROM employees e2 WHERE e2.department = e.department)
ORDER  BY 1;
```
→ Aiko, Marcus, Priya, Tom. (Day 32 needed a self join and `HAVING`.)

**12.**
```sql
SELECT p.product_name, p.price
FROM   products p
WHERE  p.price = (SELECT min(p2.price) FROM products p2 WHERE p2.category_id = p.category_id)
ORDER  BY 2;
```
→ 7 products.

**13.**
```sql
SELECT o.order_id, o.customer_id, o.order_date
FROM   orders o
WHERE  o.order_date = (SELECT min(o2.order_date) FROM orders o2 WHERE o2.customer_id = o.customer_id)
ORDER  BY o.order_date
LIMIT  5;
```
→ orders 1–5 — each the first order of a different customer.

**14.**
```sql
SELECT r.product_id, r.review_id, r.helpful_votes
FROM   reviews r
WHERE  r.helpful_votes = (SELECT max(r2.helpful_votes) FROM reviews r2
                          WHERE  r2.product_id = r.product_id)
  AND  r.product_id IN (1, 2, 4, 7)
ORDER  BY 1;
```
→ reviews 1, 6, 10, 17.

**15.** 24. The subquery isn't correlated: "does any cancelled order exist?" is
true, so every customer passes.

**16.**
```sql
SELECT e.first_name, e.salary,
       (SELECT count(*) FROM employees e2 WHERE e2.salary > e.salary) + 1 AS company_rank
FROM   employees e
ORDER  BY company_rank
LIMIT  5;
```
→ Sofia 1, Marcus 2, Aiko 3, Priya 4, Tom 5.

**17.** Part 5's double `NOT EXISTS` with `category_id = 3` → **0 rows**. Nobody
has bought all three laptops. An empty result is the correct answer.

**18.**
```sql
SELECT o.customer_id
FROM   orders o
JOIN   order_items oi ON oi.order_id   = o.order_id
JOIN   products p     ON p.product_id  = oi.product_id
WHERE  p.category_id = 10
GROUP  BY o.customer_id
HAVING count(DISTINCT oi.product_id) >= 3
ORDER  BY 1;
```
→ 6, 17, 19.

**19.**
```sql
SELECT e.first_name
FROM   employees e
WHERE  EXISTS     (SELECT 1 FROM orders o WHERE o.employee_id = e.employee_id)
  AND  NOT EXISTS (SELECT 1 FROM orders o WHERE o.employee_id = e.employee_id
                                            AND o.status = 'cancelled')
ORDER  BY 1;
```
→ Liam, Lucia, Tom. (Omar had order 4 cancelled.) Without the first `EXISTS`,
the eight non-sellers would also qualify — "never had a cancellation" is vacuously
true for people with no orders.

### Section B

**20.**
```sql
SELECT c.first_name, c.last_name,
       (SELECT round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2)
        FROM   orders o JOIN order_items oi ON oi.order_id = o.order_id
        WHERE  o.customer_id = c.customer_id) AS goods
FROM   customers c
WHERE  c.country = 'Germany'
ORDER  BY goods DESC NULLS LAST;
```
→ Anna 1644.40, Tom 319.93, Lucas 139.98, Hannah `␀`. `sum` over zero rows is
`NULL` — the same as `count` would *not* do. Add `COALESCE(…, 0)` if the report
should show 0.

**21.**
```sql
SELECT p.product_name, p.price,
       round((SELECT avg(p2.price) FROM products p2 WHERE p2.category_id = p.category_id), 2) AS cat_avg,
       round(100.0 * p.price
             / (SELECT sum(p2.price) FROM products p2 WHERE p2.category_id = p.category_id), 1) AS pct_of_cat
FROM   products p
WHERE  p.category_id = 1
ORDER  BY p.price DESC;
```
→ Tablet 10 44.4% … Bluetooth Speaker 9.2%.

**22.**
```sql
SELECT o.order_id, o.order_date, o.customer_id
FROM   orders o
WHERE  NOT EXISTS (SELECT 1 FROM orders o2
                   WHERE  o2.customer_id = o.customer_id AND o2.order_date > o.order_date)
  AND  o.status <> 'pending'
ORDER  BY 1;
```
→ 17 orders: each customer's latest order, kept only when it isn't pending (the
three customers whose latest order *is* pending drop out).

**23.**
```sql
SELECT c.first_name, c.last_name
FROM   customers c
WHERE  c.is_active
  AND  NOT EXISTS (SELECT 1 FROM orders o
                   WHERE  o.customer_id = c.customer_id
                     AND  o.order_date >= DATE '2025-07-07' - 180)
ORDER  BY 2;
```
→ 14 customers, including the never-orderers.

**24.**
```sql
SELECT p.product_name
FROM   products p
WHERE  EXISTS (SELECT 1 FROM reviews r WHERE r.product_id = p.product_id AND r.rating = 5)
  AND  EXISTS (SELECT 1 FROM reviews r WHERE r.product_id = p.product_id AND r.rating <= 2)
ORDER  BY 1;
```
→ Wireless Mouse — the most divisive product in the shop.

**25.**
```sql
SELECT e.first_name, e.department
FROM   employees e
WHERE  e.hire_date = (SELECT min(e2.hire_date) FROM employees e2
                      WHERE  e2.department = e.department)
ORDER  BY 2;
```
→ Sofia, Marcus, Aiko, Priya — each department's head.

**26.**
```sql
SELECT c.first_name, c.last_name, c.signup_date
FROM   customers c
WHERE  EXISTS (SELECT 1 FROM orders o
               WHERE  o.customer_id = c.customer_id
                 AND  o.order_date <= c.signup_date + 7)
ORDER  BY c.signup_date;
```
→ 5 customers, Fatima among them (her order precedes her signup).

**27.** The Meta recast above → 1, 3, 5, 6, 16, 20.

**28.**
```sql
SELECT o.order_id, o.customer_id, o.order_date
FROM   orders o
WHERE  EXISTS (SELECT 1 FROM orders o2
               WHERE  o2.customer_id = o.customer_id
                 AND  o2.order_date  >  o.order_date
                 AND  o2.order_date  <= o.order_date + 60)
ORDER  BY 2, 3;
```
→ orders 41 and 1. A range condition inside `EXISTS` — something `IN` can't do.

**29.**
```sql
SELECT c.customer_id, c.first_name, g.goods
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id
JOIN   (SELECT order_id, round(sum(quantity * unit_price * (1 - discount_pct)), 2) AS goods
        FROM   order_items GROUP BY order_id) AS g ON g.order_id = o.order_id
WHERE  o.order_date = (SELECT min(o2.order_date) FROM orders o2 WHERE o2.customer_id = c.customer_id)
  AND  g.goods >= 500
ORDER  BY 1;
```
→ 9 customers.

**30.**
```sql
SELECT p.category_id, p.product_name, p.price
FROM   products p
WHERE  (SELECT count(*) FROM products p2
        WHERE  p2.category_id = p.category_id AND p2.price > p.price) < 2
ORDER  BY 1, 3 DESC;
```
→ 14 rows, two per category. "Fewer than two products in my category are dearer
than me" = top two. Ties at the second price would all be kept.

**31.**
```sql
SELECT s.supplier_name,
       (SELECT count(*) FROM products p WHERE p.supplier_id = s.supplier_id) AS products,
       (SELECT count(*) FROM products p
        WHERE  p.supplier_id = s.supplier_id
          AND  EXISTS (SELECT 1 FROM reviews r WHERE r.product_id = p.product_id)) AS reviewed_products
FROM   suppliers s
ORDER  BY 1;
```
→ Pacific Components: 6 products, 3 reviewed. A correlated subquery containing a
correlated `EXISTS` — three levels, each referring one level out.

**32.**
```sql
SELECT a.first_name AS a, b.first_name AS b
FROM   employees a
JOIN   employees b ON a.employee_id < b.employee_id
                  AND a.department  = b.department
                  AND abs(a.salary - b.salary) <= 5000
ORDER  BY 1;
```
→ Chen & Fatima, Grace & Ivan, Lucia & Omar.

### Section C

**33.**
```sql
SELECT product_name, price
FROM   products
WHERE  price > ANY (SELECT price FROM products WHERE category_id = 7)
  AND  price < ALL (SELECT price FROM products WHERE category_id = 3)
ORDER  BY 2;
```
→ 6 products between 149.00 and 549.00.

**34.**
```sql
SELECT loyalty_tier, count(*), round(avg(DATE '2025-07-07' - signup_date)) AS avg_days_member
FROM   customers
GROUP  BY loyalty_tier
ORDER  BY 3 DESC;
```
→ platinum 842 … bronze 370. Longer-standing customers hold higher tiers.

**35.**
```sql
SELECT count(*) FILTER (WHERE rating = 5) AS five,
       count(*) FILTER (WHERE rating < 3) AS low,
       round(100.0 * count(*) FILTER (WHERE rating >= 4) / count(*), 1) AS pct_positive
FROM   reviews;
```
→ `15 | 3 | 77.8`.

### Section D

**36.**
```sql
SELECT count(*)
FROM   reviews r
WHERE  NOT EXISTS (SELECT 1
                   FROM   orders o
                   JOIN   order_items oi ON oi.order_id = o.order_id
                   WHERE  o.customer_id = r.customer_id
                     AND  oi.product_id = r.product_id);
```
→ 1. Most people find this clearer than the parenthesised left join: it reads like
the sentence "no order line exists where this reviewer bought this product".

**37.** "No product they bought that they didn't review":
```sql
SELECT c.customer_id, c.first_name
FROM   customers c
WHERE  EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id)
  AND  NOT EXISTS (SELECT 1
                   FROM   orders o
                   JOIN   order_items oi ON oi.order_id = o.order_id
                   WHERE  o.customer_id = c.customer_id
                     AND  NOT EXISTS (SELECT 1 FROM reviews r
                                      WHERE  r.customer_id = c.customer_id
                                        AND  r.product_id  = oi.product_id))
ORDER  BY 1;
```
→ **0 rows**: every customer who bought something has at least one bought product
they never reviewed. The first `EXISTS` matters anyway — without it the four
customers who bought nothing would qualify, because for them "reviewed everything
they bought" is vacuously true.

**38.** For each outer order, the subquery computes that customer's latest date. If
a customer placed two orders on that same latest date, **both** outer rows satisfy
`o.order_date = max(…)`. The query returns every tie — which is either exactly
what you want, or a reason to add a tie-breaker (a second condition on `order_id`)
or to use `ROW_NUMBER()` (Day 47).

**39.** (1) Replace the per-row subquery with a **join to a pre-aggregated derived
table** (Day 34): one grouped pass over the child table, then a hash join — instead
of 2 million separate lookups. (2) A **window function** (Day 46) computes the
per-group value in the same pass over the data. Either way the work becomes
proportional to the table size rather than to (outer rows × inner lookup cost).
If you must keep the subquery, an index on the correlated column (Day 74) makes
each lookup cheap.

---

## Day 38 Checklist

- [ ] I can write `EXISTS` / `NOT EXISTS` with a correlated condition
- [ ] I can explain the per-row mental model — and that PostgreSQL may run it as a join
- [ ] **I use `NOT EXISTS` instead of `NOT IN (SELECT …)`**
- [ ] I recognise an uncorrelated `EXISTS` and alias shadowing
- [ ] I qualify every column inside a correlated subquery
- [ ] I can compare a row with its own group ("above its category's average")
- [ ] I can find the max/min/latest row per group, ties included
- [ ] I can rank with a correlated count
- [ ] **I can write relational division with double `NOT EXISTS`**, and know the
      empty-set behaviour

---

## What's next

**Day 39 — Derived tables.** You met them on Day 34 as a tool for
pre-aggregation. Tomorrow they get the full treatment: any query as a table,
filtering on computed columns and window-free "aggregate of aggregates", and why
their alias became optional in PostgreSQL 16 but should still be written.
