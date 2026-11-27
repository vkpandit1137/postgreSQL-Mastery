# Day 37 — `IN`, `ANY` and `ALL` with Subqueries

> **Phase** 5 · Subqueries & CTEs
> **Level** Confident Beginner
> **Time** 90–120 minutes
> **Prerequisites** Days 01–36
> **New concepts** `IN (SELECT …)` · `NOT IN (SELECT …)` · the `NOT IN` + `NULL` disaster · `= ANY` / `SOME` · `> ANY`, `< ALL` and friends · `ANY`/`ALL` over an **empty** subquery · `IN` as a semi-join with no duplicates · row-value `IN`: `(a, b) IN (SELECT …)` · subqueries with `GROUP BY` / `HAVING` inside

---

## Why this matters

Yesterday's subquery had to return exactly one value. Real questions often need a
**list**: "customers who have ever bought a laptop", "products cheaper than every
piece of furniture", "employees who manage someone".

`IN`, `ANY` and `ALL` compare a value with every row of a subquery. They're easy
to read, they never fan out the way a join can — and one of them contains the
most dangerous trap in SQL, promised since Day 9: `NOT IN` against a subquery
that returns a single `NULL` quietly returns **nothing at all**. It has broken
real reports, real billing jobs and many interviews.

---

## Part 1 — `IN (SELECT …)`

```sql
SELECT first_name, last_name
FROM   customers
WHERE  customer_id IN (SELECT customer_id FROM orders WHERE status = 'returned')
ORDER  BY 1;
```

```
 first_name | last_name
------------+-----------
 Laura      | Sanchez
 Peter      | Novak
(2 rows)
```

**What happened.** The subquery returns a list of customer ids (14 and 15). The
outer query keeps each customer whose id is **in** that list — Day 10's `IN (…)`,
except that the list is computed by a query instead of typed.

- The subquery must return **one column**; it may return any number of rows,
  including zero.
- The documentation: *`IN` is equivalent to `= ANY`* — "equal to at least one of
  the values".

### `IN` doesn't duplicate — the semi-join, done right

Customers who have ever bought a laptop, with a join:

```sql
SELECT c.first_name, c.last_name
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
JOIN   products p     ON p.product_id  = oi.product_id
WHERE  p.category_id = 3
ORDER  BY 2;
```

→ **13 rows**: Emily Carter three times, Michael, James and Liu twice each. The
join answers "which (customer, laptop line) pairs exist". With `IN`:

```sql
SELECT first_name, last_name
FROM   customers
WHERE  customer_id IN (SELECT o.customer_id
                       FROM   orders o
                       JOIN   order_items oi ON oi.order_id  = o.order_id
                       JOIN   products p     ON p.product_id = oi.product_id
                       WHERE  p.category_id = 3)
ORDER  BY 2;
```

```
 first_name | last_name
------------+-----------
 Fatima     | Al-Sayed
 Olivia     | Brown
 Emily      | Carter
 Michael    | O'Connor
 Laura      | Sanchez
 Carlos     | Silva
 James      | Wilson
 Liu        | Yang
(8 rows)
```

Each customer **once**. `IN` asks "is this customer in the set?" — a yes/no per
outer row — so it can never multiply the outer rows, however many times an id
appears in the subquery. That's a **semi-join** (Day 29), and unlike `JOIN +
DISTINCT` it doesn't build duplicates just to remove them.

> **Rule:** when you want rows of A that *have* a match in B — and don't need any
> of B's columns in the output — reach for `IN (SELECT …)` (or `EXISTS`, Day 38),
> not a join.

---

## Part 2 — `NOT IN` and the `NULL` disaster

Customers who never ordered, a fourth way:

```sql
SELECT customer_id, first_name
FROM   customers
WHERE  customer_id NOT IN (SELECT customer_id FROM orders)
ORDER  BY 1;
```

→ 13, 18, 22, 23. Correct — and it looks exactly like the anti-join you wanted.

Now the same pattern for employees who have never taken an order:

```sql
SELECT employee_id, first_name
FROM   employees
WHERE  employee_id NOT IN (SELECT employee_id FROM orders);
```

```
 employee_id | first_name
-------------+------------
(0 rows)
```

**Zero rows.** Eight employees have taken no orders (Day 29). The query says
there are none — no error, no warning.

**Why.** Six orders are self-service: `orders.employee_id` is `NULL`. So the
subquery's list contains a `NULL`. For Sofia (employee 1), `1 NOT IN (5, 6, 7, 12,
NULL, …)` means:

```
1 <> 5  AND  1 <> 6  AND  1 <> 7  AND  1 <> 12  AND  1 <> NULL  AND …
TRUE    AND  TRUE    AND  TRUE    AND  TRUE     AND  UNKNOWN    AND …   →  UNKNOWN
```

One `UNKNOWN` in a chain of `AND`s makes the whole thing `UNKNOWN` (Day 9), and
`WHERE` keeps only `TRUE`. That's true for **every** employee, so every row is
rejected. You met this on Day 9 with a typed list:

```sql
SELECT 5 NOT IN (1, 2, NULL) AS a, 5 IN (1, 2, NULL) AS b,
       1 IN (1, 2, NULL)     AS c, 1 NOT IN (1, 2, NULL) AS d;
```

```
 a | b | c | d
---+---+---+---
 ␀ | ␀ | t | f
(1 row)
```

`IN` still finds a real match (c is `true`); it's only "not found" that becomes
`UNKNOWN`. The documentation, word for word: *if there are no equal right-hand
values and at least one right-hand row yields null, the result of the `NOT IN`
construct will be null, not true.*

Compare: `employee_id IN (SELECT employee_id FROM orders)` correctly finds the 4
salespeople — the `NULL` only poisons the **negative** form.

### Why this is the most dangerous construct in SQL

1. It's silent: the result is plausible ("nobody is idle") rather than an error.
2. It's data-dependent: the query was correct until the first `NULL` arrived —
   the first self-service order, the first employee with no manager.
3. It reads perfectly. Code review won't catch it.

### The fixes

```sql
-- 1. Exclude NULLs inside the subquery
SELECT employee_id, first_name
FROM   employees
WHERE  employee_id NOT IN (SELECT employee_id FROM orders WHERE employee_id IS NOT NULL)
ORDER  BY 1;
```

→ the 8 correct employees. Better still, use a construct that can't be poisoned:
the Day 29 anti-join (`LEFT JOIN … WHERE o.order_id IS NULL`) or tomorrow's
`NOT EXISTS`.

> **Rule: never write `NOT IN (SELECT …)` unless the subquery's column is
> declared `NOT NULL`** — and even then, prefer `NOT EXISTS`, because the column
> might become nullable one day. `NOT IN` with a short **typed** list of literals
> is fine: you can see there's no `NULL`.

(`customers.customer_id NOT IN (SELECT customer_id FROM orders)` was safe only
because `orders.customer_id` is `NOT NULL`. `\d orders` is how you'd know.)

### The left-hand side can be `NULL` too

```sql
SELECT count(*)
FROM   customers
WHERE  city NOT IN (SELECT shipping_city FROM orders);             -- 2
```

Only Daniel (Seoul) and Arjun (Mumbai). Marie and Nina, whose `city` is `NULL`,
are dropped: `NULL NOT IN (…)` is `UNKNOWN` whatever the list contains. If "no
city" should count as "not a shipping city", say so: `… OR city IS NULL`.

---

## Part 3 — `ANY` and `ALL`

`IN` only tests equality. `ANY` and `ALL` let you use any comparison operator
against a list.

| Expression | Meaning |
|---|---|
| `x = ANY (subquery)` | equal to at least one row (same as `IN`) |
| `x > ANY (subquery)` | greater than at least one row — i.e. greater than the **minimum** |
| `x > ALL (subquery)` | greater than every row — i.e. greater than the **maximum** |
| `x < ALL (subquery)` | less than every row — less than the minimum |
| `x <> ALL (subquery)` | different from every row (same as `NOT IN`) |

`SOME` is a synonym for `ANY`.

Products dearer than **at least one** laptop:

```sql
SELECT product_name, price
FROM   products
WHERE  price > ANY (SELECT price FROM products WHERE category_id = 3)
ORDER  BY price;
```

→ 4 rows (Smartphone Mini … Laptop Pro 14): dearer than the Budget Laptop's 549.

Products dearer than **every** phone:

```sql
SELECT product_name, price
FROM   products
WHERE  price > ALL (SELECT price FROM products WHERE category_id = 4)
ORDER  BY price;
```

```
 product_name  |  price
---------------+---------
 Laptop Air 13 | 1099.00
 Laptop Pro 14 | 1899.00
(2 rows)
```

This fixes Day 36's "more than one row returned" error: `price > (SELECT price …
category 3)` was ambiguous; `> ANY` and `> ALL` are the two meanings you had to
choose between.

### `ANY` / `ALL` vs `min` / `max` — the empty-set trap

`> ALL (…)` looks like `> (SELECT max(…))`. It isn't, when the subquery is empty:

```sql
SELECT count(*) FROM products
WHERE  price > ALL (SELECT price FROM products WHERE category_id = 999);     -- 25

SELECT count(*) FROM products
WHERE  price > (SELECT max(price) FROM products WHERE category_id = 999);    -- 0

SELECT count(*) FROM products
WHERE  price > ANY (SELECT price FROM products WHERE category_id = 999);     -- 0
```

- `> ALL (empty)` is **true** — every row passes. "Greater than all of nothing" is
  vacuously true, and the documentation says so: `ALL` is true *"including the
  case where the subquery returns no rows"*.
- `> (SELECT max(…))` over nothing is `> NULL` — no row passes.
- `> ANY (empty)` is **false** — there's no row to be greater than.

A report that says "products more expensive than all of this supplier's products"
returns the **entire catalogue** for a supplier with no products. Decide which
behaviour your question needs.

### `NULL`s in `ALL`

```sql
SELECT count(*)
FROM   products
WHERE  price > ALL (SELECT cost FROM products WHERE category_id = 10
                    UNION ALL SELECT NULL);                                  -- 0
```

One `NULL` in the list makes `> ALL` `UNKNOWN` for every row that beats all the
real values — the same poison as `NOT IN`, which is just `<> ALL`.

### A misreading to avoid

`x <> ANY (list)` does **not** mean "not in the list". It means "different from
at least one value" — true for almost everything:

```sql
SELECT count(*)
FROM   products
WHERE  category_id <> ANY (SELECT category_id FROM products WHERE category_id IN (3, 4));   -- 25
```

Every product differs from *either* 3 or 4. "Not in" is `<> ALL` (or `NOT IN`).

---

## Part 4 — Richer subqueries

### Grouped subqueries

The subquery is a full `SELECT` — it can group and filter groups. Orders with at
least three lines:

```sql
SELECT o.order_id, o.order_date
FROM   orders o
WHERE  o.order_id IN (SELECT order_id
                      FROM   order_items
                      GROUP  BY order_id
                      HAVING count(*) >= 3)
ORDER  BY 1;
```

→ orders 3, 13, 30, 38.

### Nested `IN`s

Products in any sub-category of Electronics:

```sql
SELECT product_name, price
FROM   products
WHERE  category_id IN (SELECT category_id FROM categories
                       WHERE  parent_category_id IN (SELECT category_id FROM categories
                                                     WHERE  category_name = 'Electronics'))
ORDER  BY price DESC;
```

→ the three phones (Phones is a direct child of Electronics). Laptops and
Accessories are grandchildren — one more level of nesting would reach them;
"all levels" is Day 42's recursion.

### Row values: matching two columns at once

`(a, b) IN (SELECT x, y …)` compares **pairs**. Order lines for products the
customer has also reviewed:

```sql
SELECT order_id, product_id
FROM   order_items
WHERE  (order_id, product_id) IN (SELECT o.order_id, r.product_id
                                  FROM   orders o
                                  JOIN   reviews r ON r.customer_id = o.customer_id)
ORDER  BY 1
LIMIT  5;
```

→ 52 lines in total. The subquery builds every (order of a reviewer, product they
reviewed) pair; the outer query keeps the lines that are one of those pairs.
Both sides must have the same number of columns, matched by position.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | `NOT IN (SELECT col …)` where `col` can be `NULL` | **Zero rows**, silently | `NOT EXISTS`, anti-join, or `WHERE col IS NOT NULL` inside |
| 2 | `NOT IN` on a nullable left-hand column | Rows with `NULL` vanish | Add `OR col IS NULL` if they should count |
| 3 | `> ALL (empty subquery)` | `TRUE` for every row | Know it; use `max` if empty should mean "none" |
| 4 | `> ANY (empty subquery)` | `FALSE` for every row | Know it |
| 5 | `NULL` in an `ALL` list | Every otherwise-true comparison becomes `UNKNOWN` | Filter `NULL`s inside |
| 6 | Reading `<> ANY` as "not in" | Matches almost everything | `<> ALL` / `NOT IN` |
| 7 | Semi-join with `JOIN` | Duplicate outer rows | `IN (SELECT …)` / `EXISTS` |
| 8 | Subquery returning two columns for a single `IN` | Error | One column, or row-value `(a, b) IN` |
| 9 | `IN` with a huge typed list | Slow and fragile | Put the values in a table, or `= ANY($1)` with an array (Day 10) |

---

## Interview angles

- **Junior** — "Customers who have ordered at least once." → `WHERE customer_id
  IN (SELECT customer_id FROM orders)`; explain why not a join (duplicates).
- **Mid** — "Customers who have **never** ordered — three ways." → `NOT IN`,
  `LEFT JOIN … IS NULL`, `NOT EXISTS`; then volunteer the `NULL` trap before
  they ask. That is exactly what the question is testing.
- **Mid** — "What's the difference between `> ANY` and `> ALL`?" → minimum vs
  maximum; and what each does on an empty subquery.
- **Senior** — "A report that had worked for a year suddenly shows zero rows.
  Nobody changed the query." → First suspect: `NOT IN` over a column that just
  received its first `NULL`. Explain the three-valued logic, the fix, and a
  constraint or test to prevent a recurrence.
- **Senior** — "How does PostgreSQL execute `IN (SELECT …)` vs `NOT IN`?" → `IN`
  becomes a semi-join (hash, merge or nested loop) the planner can reorder;
  `NOT IN` can't be turned into an anti-join because of its `NULL` semantics, so
  PostgreSQL uses a *hashed SubPlan* when the subquery result fits in `work_mem`
  and a much slower per-row plan when it doesn't. `NOT EXISTS` becomes a true Anti
  Join. Day 77.

### 🏢 Reported in real interviews

- **Facebook** (DataLemur, "Page With No Likes") — the anti-join from Day 29.
  Candidates who answer with `NOT IN` are routinely asked the follow-up: *"What
  if the likes table has a row with a `NULL` page id?"* Part 2 is the answer.
- **Meta** (reported, "active user retention") — *"Users active in July who were
  also active in June."* A semi-join: `WHERE user_id IN (SELECT user_id … June …)`.
  Recast: customers who ordered in Q4 2024 **and** in 2025:
  ```sql
  SELECT DISTINCT customer_id
  FROM   orders
  WHERE  order_date >= '2025-01-01'
    AND  customer_id IN (SELECT customer_id FROM orders
                         WHERE  order_date >= '2024-10-01' AND order_date < '2025-01-01')
  ORDER  BY 1;
  ```
  → customers 1, 3, 6, 20.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| planner / query plan | The part of PostgreSQL that decides *how* to run a query (which table to read first, whether to use an index, how to sort). Its decision is the **plan**; `Seq Scan`, `Sort`, `HashAggregate`, `Nested Loop` are steps in a plan. | 👀 Peek: `EXPLAIN SELECT * FROM products ORDER BY price LIMIT 5;` → a small tree `Limit → Sort → Seq Scan on products`. Read it bottom-up: read the whole table, sort it, keep 5. | Day 75 |
| `EXISTS` | Tests whether a subquery returns at least one row. | — | Day 38 |
| constraint | A rule the database enforces on the data, rejecting any row that breaks it (`NOT NULL`, `UNIQUE`, `CHECK`, keys). | `\d customers` — see `Check constraints:` and the `UNIQUE CONSTRAINT` on `email` under `Indexes:`. | Day 55 |
| array | A single value that holds a list, like `{1,2,3}`. | — | Day 69 |

---

## Practice

> **Available:** everything from Days 1–36, plus `IN`/`NOT IN (SELECT …)`,
> `ANY`/`SOME`/`ALL`, row-value `IN`, grouped and nested subqueries.
>
> **Not available:** subqueries that refer to the outer row (Day 38), `EXISTS`,
> CTEs, window functions.

### Section A — Drill (new concept only)

1. Products that have received at least one five-star review.
2. Customers who have had at least one free-shipping order.
3. Products that have never been reviewed, with `NOT IN`. Is it safe here? Why?
4. Suppliers who have at least one out-of-stock product.
5. Employees who manage someone.
6. Employees who manage **nobody**, with `NOT IN (SELECT manager_id FROM
   employees)`. How many rows? Why?
7. Fix 6.
8. Categories with no products directly in them, with `NOT IN`.
9. Leaf categories (no child category), with `NOT IN (SELECT parent_category_id
   …)`. Explain the result.
10. Orders with no payment row, with `NOT IN`. Safe?
11. The three dearest products cheaper than **every** furniture product.
12. Non-Electronics (category ≠ 1) products dearer than **at least one**
    Electronics product.
13. Employees earning more than **everyone** in Support.
14. The employee(s) with the highest salary, using `>= ALL`.
15. Products whose list price equals a price at which some line was sold at a
    discount.
16. `price > ALL` a subquery for category 42 (which doesn't exist). How many rows?
    Why?
17. The same with `> ANY`.
18. Orders containing a product that the same customer later rated 2 stars or less
    (row-value `IN`).
19. Predict, then run: `SELECT 3 IN (1,2,3,NULL), 4 IN (1,2,3,NULL), 4 NOT IN
    (1,2,3,NULL), 3 NOT IN (1,2,3,NULL);`
20. Customers whose city is not any order's shipping city. Why are Marie and Nina
    missing?

### Section B — Combination (with Days 01–36)

21. Customers who have written a review of 2 stars or less, with their total
    order count.
22. Units sold per product to platinum customers only (nested `IN`).
23. Suppliers with no product sold in 2025. Guard against `NULL`s.
24. Customers who ordered before 2025 but not during 2025.
25. Departments whose average salary exceeds every Warehouse Associate's salary.
26. Products in sub-categories of Electronics, via nested `IN`.
27. Orders with three or more lines (grouped subquery).
28. Products with at least 7 units sold (grouped subquery).
29. Customers who have been charged two or more different shipping costs.
30. Salespeople who have sold to US customers.
31. Orders **not** placed by gold or platinum customers — then check the count by
    writing it positively with `IS DISTINCT FROM`.
32. Products that have sold but have never been reviewed.
33. Customers who bought both the Wireless Mouse (7) and the Mechanical Keyboard
    (8), in any orders.
34. Products whose price equals another product's price (self join).
35. Customers who signed up in 2024 or later and haven't ordered in 2025.
36. The three products with the largest share of all units sold.

### Section C — Recall (Days 15, 24, 29, 32, 36)

37. (Day 24) Order counts per status with fewer than 5 orders, plus the grand
    total.
38. (Day 15) Orders per ISO weekday (Monday = 1), with a short day name, Monday
    first.
39. (Day 36) The product with the highest `price - cost`.
40. (Day 32) Pairs of employees in different departments hired in the same year.

### Section D — Challenge

41. Write "employees who have never taken an order" in four ways: `NOT IN` (safe
    version), `<> ALL`, `LEFT JOIN … IS NULL`, and `EXCEPT`. Confirm all four give
    8 rows.
42. Explain precisely why `employee_id IN (SELECT employee_id FROM orders)` is
    unaffected by the `NULL`s while `NOT IN` is destroyed by them — using the
    `OR`/`AND` expansion of each.
43. A colleague says "`x > ALL (subquery)` is the same as `x > (SELECT max(…))`".
    Give two situations where they differ.
44. `(order_id, product_id) IN (…)` returned 52 lines, but there are only 36
    reviews. How can there be more matching lines than reviews?

---

## Solutions

### Section A

**1.**
```sql
SELECT product_name FROM products
WHERE  product_id IN (SELECT product_id FROM reviews WHERE rating = 5)
ORDER  BY 1;
```
→ 12 products. Each once, however many five-star reviews it has.

**2.**
```sql
SELECT first_name, last_name FROM customers
WHERE  customer_id IN (SELECT customer_id FROM orders WHERE shipping_cost = 0)
ORDER  BY 2;
```
→ Olivia Brown, Emily Carter, Michael O'Connor, James Wilson.

**3.**
```sql
SELECT product_name FROM products
WHERE  product_id NOT IN (SELECT product_id FROM reviews)
ORDER  BY 1;
```
→ 8 products. Safe: `reviews.product_id` is `NOT NULL` (check `\d reviews`).

**4.**
```sql
SELECT supplier_name FROM suppliers
WHERE  supplier_id IN (SELECT supplier_id FROM products WHERE stock_quantity = 0)
ORDER  BY 1;
```
→ Atlas Furniture Co, Pacific Components. (The subquery also returns the webcam's
`NULL` supplier — harmless for `IN`.)

**5.**
```sql
SELECT first_name, last_name FROM employees
WHERE  employee_id IN (SELECT manager_id FROM employees)
ORDER  BY 1;
```
→ Aiko, Marcus, Priya, Sofia.

**6.** **0 rows.** The CEO's `manager_id` is `NULL`, so the list contains a `NULL`
and every `NOT IN` becomes `UNKNOWN`.

**7.**
```sql
SELECT first_name, last_name FROM employees
WHERE  employee_id NOT IN (SELECT manager_id FROM employees WHERE manager_id IS NOT NULL)
ORDER  BY 1;
```
→ 8 employees.

**8.**
```sql
SELECT category_name FROM categories
WHERE  category_id NOT IN (SELECT category_id FROM products)
ORDER  BY 1;
```
→ Books, Computers, Home & Living. Safe today only because no product has a
`NULL` `category_id` — but the column is nullable in the schema, so this query is
one bad insert away from returning nothing.

**9.** **0 rows** — the three root categories have `parent_category_id IS NULL`,
poisoning the list. Add `WHERE parent_category_id IS NOT NULL` inside and you get
the 6 leaf categories.

**10.**
```sql
SELECT order_id, status FROM orders
WHERE  order_id NOT IN (SELECT order_id FROM payments)
ORDER  BY 1;
```
→ 6 orders. Safe: `payments.order_id` is `NOT NULL`.

**11.**
```sql
SELECT product_name, price FROM products
WHERE  price < ALL (SELECT price FROM products WHERE category_id = 7)
ORDER  BY price DESC
LIMIT  3;
```
→ Coffee Maker 129.99, Mechanical Keyboard 89.99, Bluetooth Speaker 89.00
(cheaper than the 149.00 bookshelf).

**12.**
```sql
SELECT product_name, price FROM products
WHERE  price > ANY (SELECT price FROM products WHERE category_id = 1)
  AND  category_id <> 1
ORDER  BY price;
```
→ 11 products dearer than 89.00.

**13.**
```sql
SELECT first_name, salary FROM employees
WHERE  salary > ALL (SELECT salary FROM employees WHERE department = 'Support')
ORDER  BY salary DESC;
```
→ Sofia, Marcus.

**14.**
```sql
SELECT first_name, salary FROM employees
WHERE  salary >= ALL (SELECT salary FROM employees);
```
→ Sofia. `>=` includes the row itself; `>` would return nothing.

**15.**
```sql
SELECT product_name FROM products
WHERE  price = ANY (SELECT unit_price FROM order_items WHERE discount_pct > 0)
ORDER  BY 1;
```
→ 9 products. (Two products share the 249.00 price — Office Chair and Smart Watch
— so a discounted Smart Watch line also "matches" the chair. `= ANY` compares
values, not identities; if you meant "products sold at a discount", compare
`product_id`.)

**16.** 25 — `> ALL (empty)` is true.

**17.** 0 — `> ANY (empty)` is false.

**18.**
```sql
SELECT order_id FROM order_items
WHERE  (order_id, product_id) IN (SELECT o.order_id, r.product_id
                                  FROM   orders o
                                  JOIN   reviews r ON r.customer_id = o.customer_id
                                  WHERE  r.rating <= 2);
```
→ orders 4, 16, 30, 47, 52. (Order 4 was Olivia's cancelled chair order — she
bought the chair again in order 47 and rated it 2.)

**19.** `t | ␀ | ␀ | f`. A real match settles `IN` (true) and `NOT IN` (false);
without one, the `NULL` leaves both unknown.

**20.**
```sql
SELECT count(*) FROM customers WHERE city NOT IN (SELECT shipping_city FROM orders);
```
→ 2 (Daniel, Arjun). Marie's and Nina's `city` is `NULL`, and `NULL NOT IN (…)`
is `UNKNOWN`. `shipping_city` itself contains no `NULL`s, so that side is safe.

### Section B

**21.**
```sql
SELECT c.first_name, c.last_name, count(*) AS orders
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id
WHERE  c.customer_id IN (SELECT customer_id FROM reviews WHERE rating <= 2)
GROUP  BY c.customer_id
ORDER  BY 3 DESC;
```
→ Olivia 4, Tom 2, Carlos 1. The `IN` filters customers without joining
`reviews`, so the order count can't fan out.

**22.**
```sql
SELECT p.product_name, sum(oi.quantity) AS units
FROM   products p
JOIN   order_items oi ON oi.product_id = p.product_id
WHERE  oi.order_id IN (SELECT order_id FROM orders
                       WHERE  customer_id IN (SELECT customer_id FROM customers
                                              WHERE  loyalty_tier = 'platinum'))
GROUP  BY p.product_id
ORDER  BY units DESC, 1;
```
→ 11 products; DDIA and the Mechanical Keyboard 4 each.

**23.**
```sql
SELECT supplier_name FROM suppliers
WHERE  supplier_id NOT IN (SELECT p.supplier_id
                           FROM   products p
                           JOIN   order_items oi ON oi.product_id = p.product_id
                           JOIN   orders o       ON o.order_id    = oi.order_id
                           WHERE  o.order_date >= '2025-01-01'
                             AND  p.supplier_id IS NOT NULL)
ORDER  BY 1;
```
→ Atlas Furniture Co. The `IS NOT NULL` is defensive — `products.supplier_id`
is nullable, and the webcam would poison the list the day it sold in 2025.

**24.**
```sql
SELECT first_name, last_name FROM customers
WHERE  customer_id IN     (SELECT customer_id FROM orders WHERE order_date <  '2025-01-01')
  AND  customer_id NOT IN (SELECT customer_id FROM orders WHERE order_date >= '2025-01-01')
ORDER  BY 2;
```
→ 12 customers.

**25.**
```sql
SELECT department, round(avg(salary), 2)
FROM   employees
GROUP  BY department
HAVING avg(salary) > ALL (SELECT salary FROM employees
                          WHERE  department = 'Warehouse' AND job_title LIKE '%Associate%')
ORDER  BY 2 DESC;
```
→ all four departments (the associates earn 38000 and 36500).

**26.** Part 4's nested `IN` → the three phones.

**27.** Part 4 → orders 3, 13, 30, 38.

**28.**
```sql
SELECT product_name FROM products
WHERE  product_id IN (SELECT product_id FROM order_items
                      GROUP  BY product_id HAVING sum(quantity) >= 7)
ORDER  BY 1;
```
→ 5 products.

**29.**
```sql
SELECT first_name, last_name FROM customers
WHERE  customer_id IN (SELECT customer_id FROM orders
                       GROUP  BY customer_id HAVING count(DISTINCT shipping_cost) > 1)
ORDER  BY 2;
```
→ Olivia Brown, Michael O'Connor, James Wilson — each had one free-shipped order.

**30.**
```sql
SELECT e.first_name FROM employees e
WHERE  e.employee_id IN (SELECT employee_id FROM orders
                         WHERE  customer_id IN (SELECT customer_id FROM customers
                                                WHERE  country = 'USA'));
```
→ Lucia, Liam.

**31.**
```sql
SELECT count(*) FROM orders
WHERE  customer_id NOT IN (SELECT customer_id FROM customers
                           WHERE  loyalty_tier IN ('gold', 'platinum'));          -- 27

SELECT count(*) FROM orders
WHERE  customer_id IN (SELECT customer_id FROM customers
                       WHERE  loyalty_tier IS DISTINCT FROM 'gold'
                         AND  loyalty_tier IS DISTINCT FROM 'platinum');           -- 27
```
Both 27. The `NOT IN` is safe because `customers.customer_id` can't be `NULL`.
The positive version must use `IS DISTINCT FROM` to keep tier-less customers.

**32.**
```sql
SELECT product_name FROM products
WHERE  product_id IN     (SELECT product_id FROM order_items)
  AND  product_id NOT IN (SELECT product_id FROM reviews)
ORDER  BY 1;
```
→ 5 products — sold but silent.

**33.**
```sql
SELECT first_name, last_name FROM customers
WHERE  customer_id IN (SELECT o.customer_id FROM orders o
                       JOIN order_items oi ON oi.order_id = o.order_id
                       WHERE oi.product_id = 7)
  AND  customer_id IN (SELECT o.customer_id FROM orders o
                       JOIN order_items oi ON oi.order_id = o.order_id
                       WHERE oi.product_id = 8)
ORDER  BY 2;
```
→ Tom Becker, Michael O'Connor, James Wilson. Two semi-joins, `AND`ed — "in
both sets". (`INTERSECT` of the two subqueries is the Day 33 version.)

**34.**
```sql
SELECT a.product_name, b.product_name
FROM   products a
JOIN   products b ON a.product_id < b.product_id AND a.price = b.price;
```
→ Office Chair and Smart Watch (249.00).

**35.**
```sql
SELECT c.first_name
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id AND o.order_date >= '2025-01-01'
WHERE  o.order_id IS NULL AND c.signup_date >= '2024-01-01'
ORDER  BY 1;
```
→ 8 customers. (The anti-join is safest; `NOT IN (SELECT customer_id FROM orders
WHERE order_date >= '2025-01-01')` also works because `customer_id` is `NOT NULL`.)

**36.**
```sql
SELECT p.product_name,
       round(100.0 * sum(oi.quantity) / (SELECT sum(quantity) FROM order_items), 1)
FROM   products p
JOIN   order_items oi ON oi.product_id = p.product_id
GROUP  BY p.product_id
ORDER  BY 2 DESC
LIMIT  3;
```
→ Wireless Mouse 10.6, then Mechanical Keyboard and Smart Watch 5.7 (a tie — add
a tie-breaker if the order matters).

### Section C

**37.**
```sql
SELECT status, count(*)
FROM   orders
GROUP  BY ROLLUP (status)
HAVING count(*) < 5 OR GROUPING(status) = 1
ORDER  BY GROUPING(status), 1;
```
→ 5 statuses and the total (60).

**38.**
```sql
SELECT EXTRACT(ISODOW FROM order_date)::int AS dow, to_char(order_date, 'Dy') AS day, count(*)
FROM   orders
GROUP  BY 1, 2
ORDER  BY 1;
```
→ Mon 17, Tue 6, Wed 9, Thu 8, Fri 12, Sun 8 — no Saturday orders. `order_date` is
a `date`, so the answer doesn't depend on your time zone (a `timestamptz` like
`paid_at` would — Day 16).

**39.**
```sql
SELECT product_name, price - cost AS margin
FROM   products
WHERE  price - cost = (SELECT max(price - cost) FROM products);
```
→ Laptop Pro 14, 499.00.

**40.**
```sql
SELECT a.first_name, a.department, b.first_name, b.department
FROM   employees a
JOIN   employees b ON a.employee_id < b.employee_id
                  AND a.department  <> b.department
                  AND EXTRACT(YEAR FROM a.hire_date) = EXTRACT(YEAR FROM b.hire_date)
ORDER  BY 1;
```
→ 4 pairs: Aiko & Priya (2018), Fatima & Liam (2023), Ivan & Chen (2022), Omar & Grace (2021).

### Section D

**41.**
```sql
-- 1. NOT IN, safe
SELECT employee_id FROM employees
WHERE  employee_id NOT IN (SELECT employee_id FROM orders WHERE employee_id IS NOT NULL);

-- 2. <> ALL (the same thing, spelled differently — also needs the guard)
SELECT employee_id FROM employees
WHERE  employee_id <> ALL (SELECT employee_id FROM orders WHERE employee_id IS NOT NULL);

-- 3. anti-join
SELECT e.employee_id FROM employees e
LEFT JOIN orders o ON o.employee_id = e.employee_id
WHERE  o.order_id IS NULL;

-- 4. EXCEPT
SELECT employee_id FROM employees
EXCEPT
SELECT employee_id FROM orders;
```
All give 8. `EXCEPT` doesn't need the guard: set operations treat `NULL`s as
values, and a `NULL` on the right only removes a `NULL` on the left (Day 33).

**42.** `x IN (a, b, NULL)` = `x = a OR x = b OR x = NULL`. If `x` equals `a`,
that's `TRUE OR … OR UNKNOWN` = `TRUE` — an `OR` needs only one true. `x NOT IN
(a, b, NULL)` = `x <> a AND x <> b AND x <> NULL`. Even when `x` differs from every
real value, that's `TRUE AND TRUE AND UNKNOWN` = `UNKNOWN` — an `AND` needs every
term true, and the `NULL` term never is.

**43.** (1) Empty subquery: `> ALL` is true for every row; `> (SELECT max …)` is
`> NULL`, true for none. (2) A `NULL` in the subquery: `max` ignores it, so
`> max(…)` works; `> ALL` becomes `UNKNOWN` for rows that beat every real value.

**44.** Each (customer, product) review can match **several** order lines: a
customer who bought the same product in several orders has one line per order,
and every one of them is in the set. Emily, for example, bought the Laptop Pro 14
in two separate orders.

---

## Day 37 Checklist

- [ ] I can write `IN (SELECT …)` and explain why it doesn't duplicate rows
- [ ] **I know `NOT IN` returns nothing if the subquery contains a single `NULL`**
- [ ] I can explain it with the `AND` expansion, and fix it three ways
- [ ] I check `\d` for `NOT NULL` before I trust a `NOT IN`
- [ ] I know `NULL` on the left of `NOT IN` drops that row too
- [ ] I can use `> ANY`, `> ALL`, `< ALL`, `= ANY` and say what each means
- [ ] **I know `> ALL (empty)` is true and `> ANY (empty)` is false**
- [ ] I don't read `<> ANY` as "not in"
- [ ] I can write grouped, nested and row-value subqueries

---

## What's next

**Day 38 — `EXISTS` and correlated subqueries.** A subquery that looks at the
**current outer row**: "customers for whom an order exists", "products above
*their own category's* average". `NOT EXISTS` is the `NULL`-proof anti-join
you'll use for the rest of your career, and correlation is the idea that makes
Phase 5 powerful — and occasionally slow.
