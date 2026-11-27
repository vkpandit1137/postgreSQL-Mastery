# Day 32 — Self Joins, `CROSS JOIN`, Non-Equi Joins, `USING`, and the `NATURAL JOIN` Trap

> **Phase** 4 · Joins & Set Operations
> **Level** Confident Beginner
> **Time** 120–150 minutes
> **Prerequisites** Days 01–31
> **New concepts** Self joins (one table, two aliases) · walking a hierarchy one level per join · unordered pairs with `a.id < b.id` · "frequently bought together" · `CROSS JOIN` and the Cartesian product · `CROSS JOIN` + `LEFT JOIN` to produce complete grids · non-equi joins (`<`, `>`, `BETWEEN`, `abs()`) · ranking and "Nth highest" by self-join · `USING (col)` and its merged output column · `NATURAL JOIN` and why never to write it

---

## Why this matters

Some questions compare a table **with itself**: an employee with their manager
(both rows are in `employees`), a product with other products in its category,
one order line with the other lines in the same order. Some questions need
**every combination** of two lists. Some joins aren't on equality at all:
"orders placed within a year of the salesperson's hire date", "products whose
prices are within €6 of each other".

This day finishes the join toolkit. It also contains a question Uber has asked
directly ("explain self-joins and give scenarios"), one Disney has asked ("pairs
of cities within a threshold of each other") and the join shortcut — `NATURAL
JOIN` — that silently returns nothing in our database, or something wrong, depending
on which tables you feed it.

---

## Part 1 — Self joins

Who manages whom?

```sql
SELECT e.employee_id,
       e.first_name || ' ' || e.last_name AS employee,
       m.first_name || ' ' || m.last_name AS manager
FROM   employees e
JOIN   employees m ON m.employee_id = e.manager_id
ORDER  BY e.employee_id;
```

```
 employee_id |   employee    |     manager
-------------+---------------+-----------------
           2 | Marcus Webb   | Sofia Lindqvist
           3 | Aiko Tanaka   | Sofia Lindqvist
           4 | Priya Nair    | Sofia Lindqvist
           5 | Tom Becker    | Marcus Webb
           6 | Lucia Moretti | Marcus Webb
           7 | Omar Haddad   | Marcus Webb
           8 | Grace Okafor  | Aiko Tanaka
           9 | Ivan Petrov   | Aiko Tanaka
          10 | Chen Wei      | Priya Nair
          11 | Fatima Zahra  | Priya Nair
          12 | Liam O'Brien  | Marcus Webb
(11 rows)
```

**What happened.** The same table appears twice, under two aliases, and
PostgreSQL treats them as two separate copies:

- `e` — "the employee" — supplies `manager_id`;
- `m` — "the manager" — is looked up by `m.employee_id = e.manager_id`.

That's all a self join is: an ordinary join where both sides happen to be the
same table. **Aliases are mandatory** — without them, `employees.first_name`
would be ambiguous. Choose aliases that say which *role* each copy plays (`e`
and `m`, `child` and `parent`, `a` and `b`), not `e1` and `e2`.

11 rows, not 12: Sofia (the CEO) has `manager_id IS NULL` and drops out of the
inner join. Everything from Days 27–29 applies: to keep her, use a left join.

```sql
SELECT e.first_name || ' ' || e.last_name AS employee,
       COALESCE(m.first_name || ' ' || m.last_name, '(none)') AS manager
FROM   employees e
LEFT JOIN employees m ON m.employee_id = e.manager_id
WHERE  e.employee_id <= 3
ORDER  BY e.employee_id;
```

```
    employee     |     manager
-----------------+-----------------
 Sofia Lindqvist | (none)
 Marcus Webb     | Sofia Lindqvist
 Aiko Tanaka     | Sofia Lindqvist
(3 rows)
```

### Comparing a row with its partner

The point of a self join is usually to compare the two roles. Anyone paid more
than their manager?

```sql
SELECT e.first_name, e.salary, m.first_name AS manager, m.salary AS manager_salary
FROM   employees e
JOIN   employees m ON m.employee_id = e.manager_id
WHERE  e.salary > m.salary;
```

→ **0 rows.** Healthy. (It's a real audit query — in some companies it isn't
empty.)

### Aggregating over one side

Each manager's team size and the team's average salary — group by the manager
copy, count the employee copy:

```sql
SELECT m.first_name AS manager,
       count(e.employee_id)   AS reports,
       round(avg(e.salary), 2) AS avg_report_salary
FROM   employees m
LEFT JOIN employees e ON e.manager_id = m.employee_id
GROUP  BY m.employee_id
ORDER  BY reports DESC, m.employee_id;
```

→ 12 rows: Marcus 4, Sofia 3, Aiko 2, Priya 2, then eight people with 0 reports
(the left join keeps them; `avg` over no reports is `␀`).

### Walking a hierarchy: one join per level

Manager's manager:

```sql
SELECT e.first_name AS employee, m.first_name AS manager, g.first_name AS grand_manager
FROM   employees e
JOIN   employees m ON m.employee_id = e.manager_id
JOIN   employees g ON g.employee_id = m.manager_id
ORDER  BY e.employee_id;
```

→ 8 rows; every second-level employee's grand-manager is Sofia. **Three copies**
of one table.

The same idea turns a category into its full path:

```sql
SELECT c.category_name,
       COALESCE(g.category_name || ' > ', '')
    || COALESCE(p.category_name || ' > ', '')
    || c.category_name AS path
FROM   categories c
LEFT JOIN categories p ON p.category_id = c.parent_category_id
LEFT JOIN categories g ON g.category_id = p.parent_category_id
ORDER  BY path;
```

```
 category_name |                 path
---------------+---------------------------------------
 Books         | Books
 Programming   | Books > Programming
 Electronics   | Electronics
 Computers     | Electronics > Computers
 Accessories   | Electronics > Computers > Accessories
 Laptops       | Electronics > Computers > Laptops
 Phones        | Electronics > Phones
 Home & Living | Home & Living
 Furniture     | Home & Living > Furniture
 Kitchen       | Home & Living > Kitchen
(10 rows)
```

Each `LEFT JOIN` climbs one level; `COALESCE(… || ' > ', '')` turns a missing
level into an empty string (Day 13: concatenating `NULL` gives `NULL`, which
`COALESCE` then replaces).

⚠️ **The limit of this approach.** It works because our tree is three levels
deep and you wrote three copies. Add a fourth level tomorrow and the query
silently stops one level short. For hierarchies of **unknown depth**, you need a
query that repeats itself until it runs out of parents — the recursive CTE of
Days 42–43. Self joins are the right tool for "the parent" or "the
grandparent"; recursion is the right tool for "all ancestors".

---

## Part 2 — Pairs: every combination within a table

Which laptops could be compared side by side? Pair each laptop with every other
laptop:

```sql
SELECT a.product_name, b.product_name, a.category_id
FROM   products a
JOIN   products b ON b.category_id = a.category_id
                 AND a.product_id < b.product_id
WHERE  a.category_id = 3
ORDER  BY 1, 2;
```

```
 product_name  |   product_name   | category_id
---------------+------------------+-------------
 Laptop Air 13 | Budget Laptop 15 |           3
 Laptop Pro 14 | Budget Laptop 15 |           3
 Laptop Pro 14 | Laptop Air 13    |           3
(3 rows)
```

Why `a.product_id < b.product_id`? Count what happens without it:

| Condition | Rows for the 3 laptops | What you get |
|---|---|---|
| only `b.category_id = a.category_id` | 9 | every ordered pair, **including each laptop paired with itself** |
| plus `a.product_id <> b.product_id` | 6 | no self-pairs, but (Pro, Air) **and** (Air, Pro) |
| plus `a.product_id < b.product_id` | **3** | each unordered pair exactly once |

> **The idiom: `a.id < b.id` gives each unordered pair once.** With *n* rows you
> get *n*(*n* − 1)/2 pairs — 3 for 3 laptops, 40 for all same-supplier product
> pairs (Section A).

### Customers in the same city

```sql
SELECT a.first_name || ' ' || a.last_name AS customer_a,
       b.first_name || ' ' || b.last_name AS customer_b,
       a.city
FROM   customers a
JOIN   customers b ON b.city = a.city
                  AND a.customer_id < b.customer_id
ORDER  BY a.city;
```

```
 customer_a  |   customer_b   |  city
-------------+----------------+--------
 Anna Muller | Hannah Schmidt | Berlin
(1 row)
```

### "Frequently bought together" 🎯

The classic e-commerce self join: pair every product in an order with every
other product in the **same order**, then count pairs across all orders.

```sql
SELECT pa.product_name AS product_a,
       pb.product_name AS product_b,
       count(*)        AS orders_together
FROM   order_items a
JOIN   order_items b  ON b.order_id    = a.order_id
                     AND a.product_id  < b.product_id
JOIN   products    pa ON pa.product_id = a.product_id
JOIN   products    pb ON pb.product_id = b.product_id
GROUP  BY pa.product_name, pb.product_name
HAVING count(*) >= 2
ORDER  BY orders_together DESC, 1, 2;
```

```
         product_a         |               product_b               | orders_together
---------------------------+---------------------------------------+-----------------
 Clean Code                | SQL Performance Explained             |               3
 Mechanical Keyboard       | USB-C Hub                             |               3
 The Pragmatic Programmer  | SQL Performance Explained             |               3
 Wireless Mouse            | Laptop Stand                          |               3
 Wireless Mouse            | Mechanical Keyboard                   |               3
 Blender 500W              | Coffee Maker                          |               2
 Bluetooth Speaker         | Smart Watch                           |               2
 Clean Code                | Designing Data-Intensive Applications |               2
 Clean Code                | The Pragmatic Programmer              |               2
 Coffee Maker              | Chef Knife                            |               2
 Office Chair              | Standing Desk                         |               2
 SQL Performance Explained | Designing Data-Intensive Applications |               2
 Smartphone X              | Noise Cancelling Headphones           |               2
 The Pragmatic Programmer  | Designing Data-Intensive Applications |               2
(14 rows)
```

That's the raw data behind every "customers who bought this also bought…"
widget. Four tables in the `FROM` clause, but only two *tables*: `order_items`
twice (the pairing) and `products` twice (a name for each side of the pair).

⚠️ **Self joins grow quadratically.** An order with *k* lines produces
*k*(*k* − 1)/2 pairs. That's fine for baskets of 1–4 items; on a table with
orders of 500 lines, or on a pair-per-customer self join over millions of
customers, it's how a query runs for hours. Always filter or bound the pairing
condition.

---

## Part 3 — `CROSS JOIN`

A `CROSS JOIN` pairs **every** row of one table with **every** row of another —
the Cartesian product (relational algebra's ×, Day 26). No `ON` clause.

```sql
SELECT count(*) FROM suppliers CROSS JOIN categories;       -- 60
```

6 × 10 = 60. The documentation: *if the tables have N and M rows respectively,
the joined table will have N × M rows.* On Day 27 you met this as the bug you get
when you forget a comma join's `WHERE`. Here it's on purpose.

### The useful pattern: a complete grid, then fill it

"How many products does each supplier have in each category — **including
zero**?" `GROUP BY supplier_id, category_id` over `products` only shows
combinations that exist (Day 20: `GROUP BY` never invents groups). A cross join
invents every combination; a left join then fills in the facts:

```sql
SELECT s.supplier_name, cat.category_name, count(p.product_id) AS products
FROM   suppliers s
CROSS JOIN categories cat
LEFT JOIN products p ON p.supplier_id = s.supplier_id
                    AND p.category_id = cat.category_id
WHERE  cat.category_id IN (1, 3, 4)
GROUP  BY s.supplier_id, cat.category_id
ORDER  BY s.supplier_id, cat.category_id;
```

→ 18 rows (6 suppliers × 3 categories), zeros included: TechSource Global has 1
Electronics product, 2 Laptops and **0** Phones.

> **Pattern: `CROSS JOIN` the dimensions, `LEFT JOIN` the facts, `count` the
> fact's key.** It's how you build a matrix report — every salesperson × every
> category, every store × every week — with no missing cells.

⚠️ **The danger is size.** 1,000 × 1,000 = a million rows; three tables of 1,000
= a billion. Cross-join small dimension lists, never large fact tables.

💡 `FROM a CROSS JOIN b`, `FROM a, b` and `FROM a JOIN b ON true` all mean the
same thing. Write `CROSS JOIN` so the reader knows it's intentional.

---

## Part 4 — Non-equi joins

A join condition can use any comparison, not just `=`.

### Mixed: equality plus a range

Orders taken in a salesperson's first year:

```sql
SELECT o.order_id, o.order_date, e.first_name, e.hire_date
FROM   orders o
JOIN   employees e ON e.employee_id = o.employee_id
                  AND o.order_date  < e.hire_date + 365
ORDER  BY o.order_date;
```

→ 7 rows, all Liam's (hired 2023-11-13). One equality (which employee) plus one
inequality (when). This is the most common kind of non-equi join in practice.

### Pure inequality: counting "how many are bigger than me"

For each accessory, how many accessories cost more?

```sql
SELECT a.product_name, a.price, count(b.product_id) AS pricier_in_category
FROM   products a
LEFT JOIN products b ON b.category_id = a.category_id
                    AND b.price > a.price
WHERE  a.category_id = 10
GROUP  BY a.product_id
ORDER  BY pricier_in_category;
```

```
    product_name     | price | pricier_in_category
---------------------+-------+---------------------
 Mechanical Keyboard | 89.99 |                   0
 Webcam HD           | 69.00 |                   1
 USB-C Hub           | 49.99 |                   2
 Laptop Stand        | 39.99 |                   3
 Wireless Mouse      | 29.99 |                   4
(5 rows)
```

Add 1 and that's a **rank** — computed without any ranking function. Before
window functions existed (Day 47), this was how every "top N per group" query
was written.

### The "second-highest salary" interview classic

"Find the employee with the second-highest salary." With a self join: the person
for whom exactly **one** distinct salary is higher.

```sql
SELECT e.first_name, e.salary
FROM   employees e
LEFT JOIN employees h ON h.salary > e.salary
GROUP  BY e.employee_id
HAVING count(DISTINCT h.salary) = 1;
```

```
 first_name |  salary
------------+----------
 Marcus     | 98000.00
(1 row)
```

`count(DISTINCT h.salary)` rather than `count(*)` so that ties above don't
push the rank down (if two people shared the top salary, the second-highest
*salary* would still be the next distinct value). For "Nth highest", change the
`1` to `N − 1`. You'll see four more ways to answer this in Phases 5 and 6; it
is one of the most frequently asked SQL questions in existence.

### Closeness: `abs()` in the join

Product pairs whose prices are within €6 of each other:

```sql
SELECT a.product_name, a.price, b.product_name, b.price
FROM   products a
JOIN   products b ON a.product_id < b.product_id
                 AND abs(a.price - b.price) < 6
ORDER  BY a.price;
```

→ 11 pairs, including the Office Chair and Smart Watch at exactly the same price.
This is the shape of Disney's reported question — "all pairs of cities whose
total watch times are within 10,000 minutes of each other".

⚠️ **Non-equi joins are expensive.** An equality join can use a hash table or a
sorted merge; a pure inequality or `abs()` comparison often has to test every
pair — *n* × *m* comparisons. Fine on 25 products; on large tables, the planner's
only fast option is usually an index that supports range scans (Day 74) — and
`abs(a - b) < 6` can't use one, whereas `b.price BETWEEN a.price - 6 AND
a.price + 6` can.

---

## Part 5 — `USING`, and the `NATURAL JOIN` trap

### `USING`: a shorthand for same-named keys

When both sides name the join column identically:

```sql
SELECT *
FROM   orders
JOIN   customers USING (customer_id)
WHERE  order_id = 13;
```

→ 1 row with **18** columns — `customer_id` once, first, followed by the other
`orders` columns and the other `customers` columns. The documentation:
*"`JOIN USING` suppresses redundant columns … produces one output column for each
of the listed column pairs (in the listed order), followed by any remaining
columns from T1, followed by any remaining columns from T2."* Compare Day 27's
`ON` version: 19 columns, `customer_id` twice.

- `USING (a, b)` means `ON t1.a = t2.a AND t1.b = t2.b`.
- The merged column can be referred to **unqualified** (`customer_id`); the
  individual sides are still available as `o.customer_id` and `c.customer_id`.
- 🐘 In a `FULL JOIN … USING`, the unqualified merged column is effectively
  `COALESCE(left.col, right.col)` — it's filled from whichever side exists:
  ```sql
  SELECT country, c.country AS c_country, s.country AS s_country
  FROM   customers c
  FULL JOIN suppliers s USING (country)
  WHERE  c.customer_id IS NULL;
  ```
  ```
   country | c_country | s_country
  ---------+-----------+-----------
   Taiwan  | ␀         | Taiwan
   Poland  | ␀         | Poland
  (2 rows)
  ```

`USING` only works when the column names match on both sides. Every foreign key
in `shopdb` is named after the key it references (`customer_id` →
`customer_id`), which is exactly why our schema makes `USING` possible — and
exactly why it breaks for self joins (`manager_id` → `employee_id`).

`USING` is standard SQL and fine to use. Many teams still prefer `ON` everywhere
for consistency; either is defensible.

### `NATURAL JOIN`: don't

`NATURAL JOIN` is `USING` with the column list filled in **automatically**:
every column name the two tables share. The documentation's own warning:
*"`NATURAL` is considerably more risky since any schema changes to either
relation that cause a new matching column name to be present will cause the join
to combine that new column as well."*

It looks fine when the only shared column is the key:

```sql
SELECT count(*) FROM orders NATURAL JOIN customers;         -- 60
```

Now orders and payments:

```sql
SELECT count(*) FROM orders NATURAL JOIN payments;          -- 0
```

**Zero.** Both tables have a `status` column, so `NATURAL JOIN` joins on
`order_id` **and** `status` — and an order's status (`delivered`) never equals a
payment's status (`captured`). No error, no warning, no rows.

Suppliers and reviews have **no** relationship at all. So:

```sql
SELECT count(*) FROM suppliers NATURAL JOIN reviews;        -- 13
```

**Thirteen.** They share a column called `rating` — a supplier's 0–5 score and a
review's 1–5 stars — so every four-star review "matches" Atlas Furniture Co, whose
rating is 4.0. Meaningless rows that look like data.

And if two tables share **no** column names, `NATURAL JOIN` becomes a full
Cartesian product (the documentation: it "behaves like `JOIN … ON TRUE`").

> **Rule: never write `NATURAL JOIN`.** It joins on column *names*, not on
> relationships; its meaning changes whenever someone adds a column to either
> table; and it fails silently. Recognise it in legacy code, then rewrite it
> with `ON` or `USING`.

🎯 **Interview** — "What's wrong with `NATURAL JOIN`?" The three failures above,
with the `status` example, is a complete answer.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Self join without aliases | Ambiguous columns | Name each copy by its role |
| 2 | Inner self join on a nullable parent FK | The root (CEO, top category) disappears | `LEFT JOIN` |
| 3 | Pairs with `<>` instead of `<` | Each pair appears twice | `a.id < b.id` |
| 4 | Pairs with only the grouping condition | Rows paired with themselves | Add `a.id < b.id` |
| 5 | Fixed-depth self joins for a hierarchy | Silently wrong when the tree deepens | Recursive CTE (Day 42) |
| 6 | Self join on large groups | Quadratic row counts | Bound the condition |
| 7 | `CROSS JOIN` on big tables | Row explosion | Cross-join small dimension lists only |
| 8 | "Second highest" with `count(*)` | Ties shift the answer | `count(DISTINCT value)` |
| 9 | `abs(a - b) < x` in a join | Can't use an index | Rewrite as a `BETWEEN` range |
| 10 | `NATURAL JOIN` | Joins on every shared name — 0 rows, or nonsense rows | Always `ON` or `USING` |
| 11 | `USING` with differently named keys | Not possible | `ON` |

---

## Interview angles

- **Junior** — "List each employee with their manager's name." → Self join; left
  join to keep the CEO.
- **Junior** — "What's a `CROSS JOIN` and when would you use one?" → Every
  combination (N × M); building a complete grid to left-join facts onto.
- **Mid** — "Find the second-highest salary." → Self-join counting distinct
  higher salaries (today); `ORDER BY … OFFSET 1 LIMIT 1` over `DISTINCT`
  salaries (Day 5); a subquery with `max` (Day 36); `DENSE_RANK` (Day 47). Know
  all four and their tie behaviour.
- **Mid** — "Find products frequently bought together." → Self join of
  `order_items` on `order_id` with `a.product_id < b.product_id`, grouped by the
  pair.
- **Mid** — "`USING` vs `ON`?" → `USING` for identically named columns, merges
  them into one output column; `ON` for anything else.
- **Senior** — "Why is `NATURAL JOIN` dangerous?" → Joins on name coincidence;
  schema changes silently change its meaning; shared audit columns
  (`created_at`, `status`, `updated_by`) are common and make it return nothing.
- **Senior** — "How does PostgreSQL execute a non-equi join?" → Usually a nested
  loop, optionally using an index for the range side; hash and merge joins need
  equality. That's also why `FULL JOIN` rejects non-equi conditions (Day 29).

### 🏢 Reported in real interviews

- **Uber** (reported, conceptual) — *"What's a self-join? Give scenarios where
  you'd use one."* Employee–manager, category–parent, pairs within a group (same
  city, same order), comparing a row with the previous event of the same entity.
- **Disney** (reported, via Nick Singh's list) — *"Return all pairs of cities
  whose total watch times are within 10,000 minutes of each other."* A self join
  on `a.id < b.id AND abs(a.total - b.total) <= 10000` — Part 4's product-price
  pairs. The follow-up: "your table has a million cities — now what?" → the
  range rewrite, an index, and bounding the problem.
- **Facebook** (reported, "friend recommendations") — *"Recommend people who
  attended at least two of the same private events, excluding existing
  friends."* A self join of the attendance table on event id with
  `a.user_id <> b.user_id`, grouped by the pair with `HAVING count(*) >= 2`, and
  an anti-join against the friendships table. Today's "bought together" query is
  the first half.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| subquery | A query written inside another query, whose result the outer query uses. | — | Day 36 |
| CTE (`WITH`) | A named, temporary result defined at the start of a query with `WITH`, used to break big queries into readable steps. | — | Day 41 |

---

## Practice

> **Available:** everything from Days 1–31, plus self joins, `CROSS JOIN`,
> non-equi joins, `USING` (and reading `NATURAL JOIN`).
>
> **Not available:** set operations, subqueries, CTEs, window functions.

### Section A — Drill (new concept only)

1. Every employee with their manager's full name, `(none)` for the CEO.
2. Marcus Webb's direct reports.
3. Employees whose department differs from their manager's.
4. Employees hired before their manager. Predict first.
5. For each manager: their salary minus their highest-paid report's salary.
6. Employees who manage nobody (a self **anti**-join).
7. Every child category with its parent's name, sorted by parent.
8. Each top-level category with its number of direct children.
9. Pairs of customers from the same country, each pair once.
10. Pairs of products from supplier 1, each pair once.
11. How many same-supplier product pairs exist in total? Check with *n*(*n* − 1)/2
    per supplier.
12. Product pairs in the same category where one costs more than twice the other.
13. Row count of `categories CROSS JOIN suppliers`.
14. Every Sales employee paired with every top-level category.
15. For Tom and Liam, and categories 3, 4 and 9: order lines sold per
    (salesperson, category), zeros included.
16. The employee with the **third**-highest salary, by self join.
17. Rank the programming books by price within their category, without a ranking
    function.
18. For each Sales employee: how many colleagues in Sales earn more.
19. Reviews written **before** the reviewer signed up — a non-equi join.
20. Orders placed before their salesperson was hired.
21. `SELECT * FROM orders JOIN payments USING (order_id) WHERE order_id = 8;` How
    many columns named `status` appear? Why?
22. Run `orders NATURAL JOIN payments`. Explain the result.
23. Run `suppliers NATURAL JOIN reviews`. Explain the result.
24. Laptops over 1000 with their category name, joined with `USING`.
25. Pair each captured payment with its refund, and show the days between them.

### Section B — Combination (with Days 01–31)

26. Marcus's reports with their order counts, including zero.
27. Each manager's team's total orders.
28. Each manager's salary and their team's total payroll.
29. Product pairs bought together at least twice where the two products are in
    **different** categories.
30. Products most often bought in the same order as the Wireless Mouse.
31. `order_items a JOIN order_items b ON b.order_id = a.order_id`, grouped by
    `a.order_id`: orders 30 and 38 show 16. Explain exactly.
32. Customers whose city matches the shipping city of **someone else's** order.
33. Supplier 2's product counts across **all ten** categories, zeros included.
34. Pairs of customers born within 60 days of each other.
35. The three employees whose salary is the highest percentage of their manager's.
36. Pairs of reviews of the same product whose ratings differ by 3 or more.
37. Every employee with manager and grand-manager (blank where none).
38. Every category's full path (`Electronics > Computers > Laptops`).
39. Customers who bought a product in the same order as someone else bought the
    same product. (Trick question — why is the answer "nobody", by design?)
40. Every (loyalty tier, order status) combination that actually occurs, with its
    order count — and explain how you'd show the combinations that *don't* occur.

### Section C — Recall (Days 17, 25, 29, 31)

41. (Day 27) Customers (once each) with a review that got 40+ helpful votes.
42. (Day 24) Customers with no birth date per loyalty tier, with a total row.
43. (Day 17) Furniture products labelled `out`, `low` (under 20) or `ok` by
    stock.
44. (Day 17) Sales and Management employees with their commission as a
    percentage, `0` where they have none.
45. (Day 28) Customers with five or more **delivered** orders, via a left join.
46. (Day 29) Suppliers with no product priced over 500.

### Section D — Challenge

47. Write "employees who earn more than the average of their own department"
    using only joins and `GROUP BY` (no subqueries). Hint: join each employee to
    every colleague in their department.
48. The "frequently bought together" query counts pairs. Extend it to compute, for
    the pair (Wireless Mouse, Mechanical Keyboard), the fraction of mouse orders
    that also contained the keyboard. (This is a recommender system's
    "confidence".)
49. A `NATURAL JOIN` between two tables worked correctly for years, then started
    returning zero rows after a deploy. Nobody touched the query. Explain the
    most likely cause, with a concrete column name.
50. Write the second-highest salary **per department**, by self join.

---

## Solutions

### Section A

**1.**
```sql
SELECT e.first_name || ' ' || e.last_name AS employee,
       COALESCE(m.first_name || ' ' || m.last_name, '(none)') AS manager
FROM   employees e
LEFT JOIN employees m ON m.employee_id = e.manager_id
ORDER  BY e.employee_id;
```
→ 12 rows.

**2.**
```sql
SELECT e.first_name, e.last_name, e.job_title
FROM   employees e
JOIN   employees m ON m.employee_id = e.manager_id
WHERE  m.first_name = 'Marcus'
ORDER  BY e.employee_id;
```
→ Tom, Lucia, Omar, Liam.

**3.**
```sql
SELECT e.first_name, e.department, m.first_name AS manager, m.department AS manager_dept
FROM   employees e
JOIN   employees m ON m.employee_id = e.manager_id
WHERE  e.department <> m.department;
```
→ Marcus, Aiko, Priya — the department heads, who report to the CEO in
Management.

**4.**
```sql
SELECT e.first_name, e.hire_date, m.first_name AS manager, m.hire_date AS manager_hired
FROM   employees e
JOIN   employees m ON m.employee_id = e.manager_id
WHERE  e.hire_date < m.hire_date;
```
→ 0 rows: every manager was hired before their reports.

**5.**
```sql
SELECT m.first_name, m.last_name, m.salary - max(e.salary) AS gap_to_top_report
FROM   employees m
JOIN   employees e ON e.manager_id = m.employee_id
GROUP  BY m.employee_id
ORDER  BY gap_to_top_report DESC;
```
→ Sofia 87000, Marcus 36000, Priya 33000, Aiko 32000. `m.salary` outside the
aggregate is legal because we grouped by `m.employee_id` (the primary key of
`m`'s table).

**6.**
```sql
SELECT e.first_name
FROM   employees e
LEFT JOIN employees r ON r.manager_id = e.employee_id
WHERE  r.employee_id IS NULL
ORDER  BY e.employee_id;
```
→ 8 employees. An anti-join from the "manager" role to the "report" role.

**7.**
```sql
SELECT child.category_name, parent.category_name AS parent
FROM   categories child
JOIN   categories parent ON parent.category_id = child.parent_category_id
ORDER  BY parent.category_name, child.category_name;
```
→ 7 rows (the three roots have no parent).

**8.**
```sql
SELECT parent.category_name, count(child.category_id) AS children
FROM   categories parent
LEFT JOIN categories child ON child.parent_category_id = parent.category_id
WHERE  parent.parent_category_id IS NULL
GROUP  BY parent.category_id
ORDER  BY 1;
```
→ Books 1, Electronics 2, Home & Living 2. (Laptops and Accessories are
grandchildren of Electronics, not direct children.)

**9.**
```sql
SELECT a.first_name || ' ' || a.last_name AS a,
       b.first_name || ' ' || b.last_name AS b,
       a.country
FROM   customers a
JOIN   customers b ON b.country = a.country AND a.customer_id < b.customer_id
ORDER  BY a.country, a.customer_id, b.customer_id;
```
→ 8 pairs: France 1, Germany 6 (4 customers → 4·3/2), India 1.

**10.**
```sql
SELECT a.product_name, b.product_name, a.supplier_id
FROM   products a
JOIN   products b ON b.supplier_id = a.supplier_id AND a.product_id < b.product_id
WHERE  a.supplier_id = 1
ORDER  BY 1, 2;
```
→ 3 pairs.

**11.**
```sql
SELECT count(*)
FROM   products a
JOIN   products b ON b.supplier_id = a.supplier_id AND a.product_id < b.product_id;
```
→ 40. Per supplier with *n* products: 3→3, 6→15, 3→3, 4→6, 3→3, 5→10 = 40. The
webcam's `NULL` supplier pairs with nothing.

**12.**
```sql
SELECT a.product_name, a.price, b.product_name, b.price
FROM   products a
JOIN   products b ON b.category_id = a.category_id AND b.price > 2 * a.price
ORDER  BY a.product_name;
```
→ 14 pairs. No `a.id < b.id` needed: `b.price > 2 * a.price` is already
one-directional.

**13.** 60.

**14.**
```sql
SELECT e.first_name, cat.category_name
FROM   employees e
CROSS JOIN categories cat
WHERE  e.department = 'Sales' AND cat.parent_category_id IS NULL
ORDER  BY 1, 2;
```
→ 15 rows (5 × 3).

**15.**
```sql
SELECT e.first_name, cat.category_name, count(oi.order_item_id) AS lines
FROM   employees e
CROSS JOIN categories cat
LEFT JOIN (orders o
           JOIN order_items oi ON oi.order_id   = o.order_id
           JOIN products    p  ON p.product_id  = oi.product_id)
       ON o.employee_id = e.employee_id
      AND p.category_id = cat.category_id
WHERE  e.first_name IN ('Tom', 'Liam') AND cat.category_id IN (3, 4, 9)
GROUP  BY e.employee_id, cat.category_id
ORDER  BY 1, 2;
```
→ 6 rows; Tom sold **0** phones. The grid (cross join), the facts (a
parenthesised three-table unit), and the left join that attaches them on two
columns at once.

**16.**
```sql
SELECT e.first_name, e.salary
FROM   employees e
LEFT JOIN employees h ON h.salary > e.salary
GROUP  BY e.employee_id
HAVING count(DISTINCT h.salary) = 2;
```
→ Aiko, 76000.00.

**17.**
```sql
SELECT a.product_name, a.price, count(b.product_id) + 1 AS price_rank
FROM   products a
LEFT JOIN products b ON b.category_id = a.category_id AND b.price > a.price
WHERE  a.category_id = 9
GROUP  BY a.product_id
ORDER  BY price_rank;
```
→ DDIA 1, Pragmatic Programmer 2, Clean Code 3, SQL Performance Explained 4.

**18.**
```sql
SELECT a.first_name, a.salary, count(b.employee_id) AS earn_more
FROM   employees a
LEFT JOIN employees b ON b.department = a.department AND b.salary > a.salary
WHERE  a.department = 'Sales'
GROUP  BY a.employee_id
ORDER  BY earn_more;
```
→ Marcus 0, Tom 1, Lucia 2, Omar 3, Liam 4.

**19.**
```sql
SELECT r.review_id, c.first_name, r.created_at::date, c.signup_date
FROM   reviews r
JOIN   customers c ON c.customer_id = r.customer_id
                  AND r.created_at::date < c.signup_date;
```
→ review 3, Fatima, 2024-07-01 vs signup 2024-08-09. The same customer whose
order preceded her signup (Day 27) — the anomaly is consistent, which suggests
her `signup_date` itself is wrong.

**20.**
```sql
SELECT o.order_id, o.order_date, e.first_name, e.hire_date
FROM   orders o
JOIN   employees e ON e.employee_id = o.employee_id AND o.order_date < e.hire_date;
```
→ 0 rows. Good.

**21.** Two. `USING (order_id)` merges only `order_id`; `orders.status` and
`payments.status` are different columns that happen to share a name, and both
appear. The result has 2 rows (order 8 has two payments).

**22.** 0 rows: the tables share `order_id` **and** `status`, so the join
requires the order status to equal the payment status.

**23.** 13 rows: they share `rating`, so every four-star review "joins" to
Atlas Furniture Co (rating 4.0). The tables aren't related at all.

**24.**
```sql
SELECT p.product_name, cat.category_name
FROM   products p
JOIN   categories cat USING (category_id)
WHERE  p.price > 1000;
```
→ Laptop Air 13, Laptop Pro 14.

**25.**
```sql
SELECT a.payment_id, b.payment_id, a.order_id,
       b.paid_at::date - a.paid_at::date AS days
FROM   payments a
JOIN   payments b ON b.order_id = a.order_id
                 AND a.status   = 'captured'
                 AND b.status   = 'refunded';
```
→ order 8: 13 days; order 23: 12 days. (The `::date` casts use your session
time zone; neither payment is near midnight.)

### Section B

**26.**
```sql
SELECT e.first_name AS employee, m.first_name AS manager, count(o.order_id) AS orders
FROM   employees e
JOIN   employees m ON m.employee_id = e.manager_id
LEFT JOIN orders o ON o.employee_id = e.employee_id
WHERE  m.first_name = 'Marcus'
GROUP  BY e.employee_id, m.first_name
ORDER  BY orders DESC;
```
→ Lucia 17, Tom 16, Omar 11, Liam 10.

**27.**
```sql
SELECT m.first_name AS manager, count(o.order_id) AS team_orders
FROM   employees m
JOIN   employees e ON e.manager_id = m.employee_id
JOIN   orders o    ON o.employee_id = e.employee_id
GROUP  BY m.employee_id;
```
→ Marcus 54. Only Marcus's team sells.

**28.**
```sql
SELECT m.first_name AS manager, m.salary, sum(e.salary) AS team_payroll
FROM   employees m
JOIN   employees e ON e.manager_id = m.employee_id
GROUP  BY m.employee_id
ORDER  BY team_payroll DESC;
```
→ Sofia 245000, Marcus 208000, Aiko 86000, Priya 74500.

**29.** The Part 2 query plus `WHERE pa.category_id <> pb.category_id` → one
pair: Smartphone X + Noise Cancelling Headphones (2 orders). Cross-category
pairs are the valuable ones for recommendations — same-category pairs are
obvious.

**30.**
```sql
SELECT pb.product_name, count(*) AS times
FROM   order_items a
JOIN   order_items b ON b.order_id = a.order_id AND b.product_id <> a.product_id
JOIN   products pb   ON pb.product_id = b.product_id
WHERE  a.product_id = 7
GROUP  BY pb.product_name
ORDER  BY times DESC, 1;
```
→ Laptop Stand 3, Mechanical Keyboard 3, then five products once each. Here `<>`
is right: we fixed one side (the mouse) and want *every* partner.

**31.** Each of the 4 lines of order 30 pairs with each of the 4 lines —
including itself — so 4 × 4 = 16. Without `a.product_id < b.product_id`, a self
join on the group key produces *k*² rows per group of *k*.

**32.**
```sql
SELECT c.first_name, c.city, o.order_id
FROM   customers c
JOIN   orders o ON o.shipping_city = c.city AND o.customer_id <> c.customer_id
ORDER  BY 1, 3;
```
→ Hannah (Berlin) with Anna's six Berlin orders. A join between two tables on a
non-key column, with an inequality to exclude a customer's own orders.

**33.**
```sql
SELECT s.supplier_name, cat.category_name, count(p.product_id) AS products
FROM   suppliers s
CROSS JOIN categories cat
LEFT JOIN products p ON p.supplier_id = s.supplier_id AND p.category_id = cat.category_id
WHERE  s.supplier_id = 2
GROUP  BY s.supplier_id, cat.category_id
ORDER  BY cat.category_id;
```
→ 10 rows: Electronics 2, Laptops 1, Phones 3, the rest 0.

**34.**
```sql
SELECT a.first_name || ' ' || a.last_name AS a,
       b.first_name || ' ' || b.last_name AS b,
       abs(a.birth_date - b.birth_date)  AS days_apart
FROM   customers a
JOIN   customers b ON a.customer_id < b.customer_id
                  AND abs(a.birth_date - b.birth_date) <= 60
ORDER  BY days_apart;
```
→ Rajesh Kumar and Chloe Martin, 39 days (born 1992-11-05 and 1992-12-14).
Customers with no birth date can't pair: `abs(NULL) <= 60` is `UNKNOWN`.

**35.**
```sql
SELECT e.first_name, e.salary, m.first_name AS manager,
       round(100.0 * e.salary / m.salary, 1) AS pct_of_manager
FROM   employees e
JOIN   employees m ON m.employee_id = e.manager_id
ORDER  BY pct_of_manager DESC
LIMIT  3;
```
→ Tom 63.3, Grace 57.9, Ivan 55.3.

**36.**
```sql
SELECT a.review_id, b.review_id, a.product_id, a.rating, b.rating
FROM   reviews a
JOIN   reviews b ON b.product_id = a.product_id
                AND a.review_id  < b.review_id
                AND abs(a.rating - b.rating) >= 3;
```
→ reviews 15 and 17 of the Wireless Mouse: 5 stars ("Cheap and perfect") and 2
stars ("Died after 3 months").

**37.**
```sql
SELECT e.first_name, m.first_name AS manager, g.first_name AS grand
FROM   employees e
LEFT JOIN employees m ON m.employee_id = e.manager_id
LEFT JOIN employees g ON g.employee_id = m.manager_id
ORDER  BY e.employee_id;
```
→ 12 rows. Both joins must be left: the second hangs off the optional `m`
(Day 30's chain rule).

**38.** Part 1's category-path query → 10 rows.

**39.** `order_items` has `UNIQUE (order_id, product_id)`: the same product can't
appear twice in one order, so "someone else in the same order" is impossible —
one order has one customer. Recognising impossible questions is a skill.

**40.**
```sql
SELECT c.loyalty_tier, o.status, count(*)
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
GROUP  BY 1, 2
ORDER  BY 1, 2;
```
To show combinations that don't occur you'd need the list of all tiers and all
statuses as two small tables and a `CROSS JOIN` between them, then a `LEFT JOIN`
to the facts. We have no table listing the statuses — building one from
`SELECT DISTINCT status FROM orders` needs a subquery in `FROM`, which is Day 39.

### Section C

**41.**
```sql
SELECT DISTINCT c.first_name, c.last_name
FROM   customers c
JOIN   reviews r ON r.customer_id = c.customer_id
WHERE  r.helpful_votes >= 40
ORDER  BY 2;
```
→ 5 customers.

**42.**
```sql
SELECT loyalty_tier, count(*) FILTER (WHERE birth_date IS NULL) AS no_birthdate
FROM   customers
GROUP  BY ROLLUP (loyalty_tier)
ORDER  BY GROUPING(loyalty_tier), loyalty_tier NULLS LAST;
```
→ bronze 2, all others 0, total 2. Note the two `␀` rows: tier-less customers
(0), then the total (2) — Day 24's ambiguity.

**43.**
```sql
SELECT product_name,
       CASE WHEN stock_quantity = 0  THEN 'out'
            WHEN stock_quantity < 20 THEN 'low'
            ELSE 'ok'
       END AS stock_level
FROM   products
WHERE  category_id = 7
ORDER  BY stock_quantity;
```
→ Bookshelf out, Standing Desk low, Office Chair low.

**44.**
```sql
SELECT first_name, COALESCE(commission_pct, 0) * 100 AS commission_pct
FROM   employees
WHERE  department IN ('Sales', 'Management')
ORDER  BY 2 DESC, 1;
```
→ Tom 4.500 … Sofia 0.

**45.**
```sql
SELECT c.customer_id
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id AND o.status = 'delivered'
GROUP  BY c.customer_id
HAVING count(o.order_id) >= 5
ORDER  BY 1;
```
→ 1, 3, 6.

**46.**
```sql
SELECT s.supplier_name
FROM   suppliers s
LEFT JOIN products p ON p.supplier_id = s.supplier_id AND p.price > 500
WHERE  p.product_id IS NULL
ORDER  BY 1;
```
→ Atlas Furniture Co, Delhi Print House, Nordic Home Goods, Quantum Peripherals.

### Section D

**47.**
```sql
SELECT e.first_name, e.department, e.salary, round(avg(c.salary), 2) AS dept_avg
FROM   employees e
JOIN   employees c ON c.department = e.department
GROUP  BY e.employee_id
HAVING e.salary > avg(c.salary)
ORDER  BY e.department, e.salary DESC;
```
→ 4 rows: Marcus and Tom (Sales, average 61200), Aiko (Support, 54000), Priya
(Warehouse, 48500). Each employee is joined to every colleague in the department
(including themselves), so `avg(c.salary)` is the department average. `e.salary` is legal
in `HAVING` because we grouped by `e.employee_id`. On Day 36 a subquery does
this more directly; on Day 46 a window function does it in one pass.

**48.**
```sql
SELECT count(b.order_item_id)                     AS mouse_orders_with_keyboard,
       count(*)                                   AS mouse_orders,
       round(100.0 * count(b.order_item_id) / count(*), 1) AS confidence_pct
FROM   order_items a
LEFT JOIN order_items b ON b.order_id = a.order_id AND b.product_id = 8
WHERE  a.product_id = 7;
```
The left join keeps every mouse line and attaches the keyboard line from the same
order if there is one. Run it: 3 of 9 mouse orders, 33.3%.

**49.** Someone added a column with the same name to both tables — the classic is
an audit column like `created_at`, `updated_at` or `status`. `NATURAL JOIN`
silently started requiring those to be equal too. Our own data has the
real-world example: `orders.status` and `payments.status`.

**50.**
```sql
SELECT e.department, e.first_name, e.salary
FROM   employees e
LEFT JOIN employees h ON h.department = e.department AND h.salary > e.salary
GROUP  BY e.employee_id
HAVING count(DISTINCT h.salary) = 1
ORDER  BY e.department;
```
→ one row per department with at least two distinct salaries: Sales (Tom),
Support (Grace), Warehouse (Chen). Management has only the CEO, so no second.

---

## Day 32 Checklist

- [ ] I can write a self join with role-named aliases
- [ ] I use a left self join to keep the root of a hierarchy
- [ ] I can walk one or two levels of a hierarchy — and know when to switch to
      recursion
- [ ] **I use `a.id < b.id` to get each unordered pair once**
- [ ] I can write "frequently bought together"
- [ ] I can predict `CROSS JOIN` row counts and I only cross-join small lists
- [ ] I can build a complete grid with `CROSS JOIN` + `LEFT JOIN`
- [ ] I can write non-equi joins, including "Nth highest" by self join
- [ ] I know non-equi joins can't use hash or merge joins
- [ ] I can use `USING` and know it merges the column
- [ ] **I can explain, with an example, why I never write `NATURAL JOIN`**

---

## What's next

**Day 33 — Set operations.** `UNION`, `UNION ALL`, `INTERSECT` and `EXCEPT`
combine the **rows** of two queries rather than their columns. You'll write
Day 29's anti-join as `EXCEPT`, emulate MySQL's missing full outer join, and
learn why `UNION` without `ALL` is a small performance tax you usually don't want
to pay.
