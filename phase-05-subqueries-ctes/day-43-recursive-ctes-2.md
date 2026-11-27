# Day 43 — Recursive CTEs, Part 2: Trees, Graphs and Gaps

> **Phase** 5 · Subqueries & CTEs
> **Level** Confident Beginner
> **Time** 120–150 minutes
> **Prerequisites** Days 01–42
> **New concepts** Walking a tree down (descendants) and up (ancestors) · depth · path strings and indented tree output · the closure table (every ancestor–descendant pair) and rollups over a tree · org charts: reports at any depth, chain of command, org size and salary · graphs: edges, reachability with `UNION`, cycles, path-based cycle guards, fewest hops · the `SEARCH` and `CYCLE` clauses (PostgreSQL 14+) · gap filling: a calendar `LEFT JOIN` data, `COALESCE`, and the `WHERE`-after-`LEFT JOIN` trap · dense reports (calendar × category) · ways to model hierarchies

> ⏱ Run `SET timezone = 'UTC';` first, as on Day 42.

---

## Why this matters

Yesterday you learned how the recursive loop runs. Today it gets real data to
work on. `shopdb` has two hierarchies built with the same trick, a column that
points at another row **in the same table**:

- `categories.parent_category_id` → `categories.category_id`
- `employees.manager_id` → `employees.employee_id`

Day 32's self join could climb **one** level ("each employee's manager"). But "all
of Electronics, including sub-sub-categories", "everyone in Marcus's org" or
"Liam's full chain of command" need **any** number of levels. That's recursion.

Then there's data shaped like a **graph**, where things link to each other with
no single top and loops are possible. Products bought in the same order link
to each other, and "what else is connected to this product?" has cycles in it.
Cycles are what make recursive queries run forever, so today you'll learn to
detect them.

Finally, **gap filling**: a report that says "March: 0 orders" instead of silently
skipping March. It isn't recursive, but it uses yesterday's `generate_series`, and
interviewers ask for it all the time.

---

## Part 1 — Walking down a tree

The whole category tree:

```sql
SELECT category_id, category_name, parent_category_id FROM categories ORDER BY 1;
```

```
 category_id | category_name | parent_category_id
-------------+---------------+--------------------
           1 | Electronics   |
           2 | Computers     |                  1
           3 | Laptops       |                  2
           4 | Phones        |                  1
           5 | Home & Living |
           6 | Kitchen       |                  5
           7 | Furniture     |                  5
           8 | Books         |
           9 | Programming   |                  8
          10 | Accessories   |                  2
(10 rows)
```

Three **roots** (`parent_category_id IS NULL`). Laptops and Accessories are two
levels below Electronics.

"Electronics and everything under it, at any depth":

```sql
WITH RECURSIVE sub(category_id, category_name, depth) AS (
    SELECT category_id, category_name, 0
    FROM   categories
    WHERE  category_name = 'Electronics'
    UNION ALL
    SELECT c.category_id, c.category_name, s.depth + 1
    FROM   categories c
    JOIN   sub s ON c.parent_category_id = s.category_id
)
SELECT category_id, category_name, depth FROM sub;
```

```
 category_id | category_name | depth
-------------+---------------+-------
           1 | Electronics   |     0
           2 | Computers     |     1
           4 | Phones        |     1
           3 | Laptops       |     2
          10 | Accessories   |     2
(5 rows)
```

**What happened**, using Day 42's working table:

| Round | Working table | Join finds (rows whose parent is in the working table) |
|---|---|---|
| anchor | Electronics | — |
| 1 | Electronics | Computers, Phones |
| 2 | Computers, Phones | Laptops, Accessories (children of Computers); Phones has none |
| 3 | Laptops, Accessories | nothing → stop |

There's no explicit stop condition. The recursion ends when it reaches **leaves**,
categories with no children, because the join finds nothing. That's how every tree
walk terminates, and it's also why a **cycle** in the data (Part 5) would never end.

> **The pattern to memorise** (walking **down**):
> `JOIN cte ON child.parent_id = cte.id`, so the *new* row's parent is a row you
> already have.

---

## Part 2 — Walking up, paths and pretty trees

### Up: ancestors

Flip the join. The new row is the **parent** of a row you already have:

```sql
WITH RECURSIVE anc(category_id, category_name, parent_category_id, depth) AS (
    SELECT category_id, category_name, parent_category_id, 0
    FROM   categories
    WHERE  category_name = 'Laptops'
    UNION ALL
    SELECT c.category_id, c.category_name, c.parent_category_id, a.depth + 1
    FROM   categories c
    JOIN   anc a ON c.category_id = a.parent_category_id
)
SELECT category_id, category_name, depth FROM anc;
```

```
 category_id | category_name | depth
-------------+---------------+-------
           3 | Laptops       |     0
           2 | Computers     |     1
           1 | Electronics   |     2
(3 rows)
```

The walk stops at the root: Electronics' `parent_category_id` is `NULL`, and
`NULL` joins to nothing (Day 9). Note that the anchor had to carry
`parent_category_id`, because the next round needs it to find the parent.

> **Down:** `ON child.parent_id = cte.id`. **Up:** `ON parent.id = cte.parent_id`.
> Get this backwards and you walk the wrong direction. Interviewers watch for it.

### Paths: carry a string down the tree

Add a column that grows by one name per level:

```sql
WITH RECURSIVE tree(category_id, category_name, depth, path) AS (
    SELECT category_id, category_name, 0, category_name
    FROM   categories
    WHERE  parent_category_id IS NULL
    UNION ALL
    SELECT c.category_id, c.category_name, t.depth + 1, t.path || ' > ' || c.category_name
    FROM   categories c
    JOIN   tree t ON c.parent_category_id = t.category_id
)
SELECT category_id, depth, path FROM tree ORDER BY path;
```

```
 category_id | depth |                 path
-------------+-------+---------------------------------------
           8 |     0 | Books
           9 |     1 | Books > Programming
           1 |     0 | Electronics
           2 |     1 | Electronics > Computers
          10 |     2 | Electronics > Computers > Accessories
           3 |     2 | Electronics > Computers > Laptops
           4 |     1 | Electronics > Phones
           5 |     0 | Home & Living
           7 |     1 | Home & Living > Furniture
           6 |     1 | Home & Living > Kitchen
(10 rows)
```

This time the anchor is **all three roots**, so the walk covers the whole forest.
Sorting by the path puts each parent immediately before its children, which is the
order a tree is drawn in. Swap the path for indentation:

```sql
WITH RECURSIVE tree(category_id, category_name, depth, path) AS (
    SELECT category_id, category_name, 0, category_name
    FROM   categories
    WHERE  parent_category_id IS NULL
    UNION ALL
    SELECT c.category_id, c.category_name, t.depth + 1, t.path || ' > ' || c.category_name
    FROM   categories c
    JOIN   tree t ON c.parent_category_id = t.category_id
)
SELECT repeat('    ', depth) || category_name AS category FROM tree ORDER BY path;
```

```
      category
---------------------
 Books
     Programming
 Electronics
     Computers
         Accessories
         Laptops
     Phones
 Home & Living
     Furniture
     Kitchen
(10 rows)
```

⚠️ Sorting by a path **string** is fragile: it depends on the characters in the
names and on the collation (how text sorts, Day 66). A name containing `>`, or
sibling names where one is a prefix of another, can misorder the tree. The
standard offers a robust alternative.

### 🐘 `SEARCH DEPTH FIRST` / `SEARCH BREADTH FIRST` (PostgreSQL 14+)

Written **after** the CTE's closing parenthesis, `SEARCH` adds an ordering
column for you:

```sql
WITH RECURSIVE tree(category_id, category_name, parent_category_id, depth) AS (
    SELECT category_id, category_name, parent_category_id, 0
    FROM   categories
    WHERE  parent_category_id IS NULL
    UNION ALL
    SELECT c.category_id, c.category_name, c.parent_category_id, t.depth + 1
    FROM   categories c
    JOIN   tree t ON c.parent_category_id = t.category_id
) SEARCH DEPTH FIRST BY category_name SET ord
SELECT repeat('    ', depth) || category_name AS category FROM tree ORDER BY ord;
```

→ the same 10-row indented tree. `ord` is a new column that PostgreSQL computes
(internally, the list of `category_name` values from the root down). **Depth
first** means each branch is finished before the next begins: parent, children,
grandchildren, then the next sibling.

**Breadth first** means level by level:

```sql
WITH RECURSIVE tree(category_id, category_name, parent_category_id, depth) AS (
    SELECT category_id, category_name, parent_category_id, 0
    FROM   categories
    WHERE  parent_category_id IS NULL
    UNION ALL
    SELECT c.category_id, c.category_name, c.parent_category_id, t.depth + 1
    FROM   categories c
    JOIN   tree t ON c.parent_category_id = t.category_id
) SEARCH BREADTH FIRST BY category_name SET ord
SELECT depth, category_name, ord FROM tree ORDER BY ord;
```

```
 depth | category_name |         ord
-------+---------------+---------------------
     0 | Books         | (0,Books)
     0 | Electronics   | (0,Electronics)
     0 | Home & Living | (0,"Home & Living")
     1 | Computers     | (1,Computers)
     1 | Furniture     | (1,Furniture)
     1 | Kitchen       | (1,Kitchen)
     1 | Phones        | (1,Phones)
     1 | Programming   | (1,Programming)
     2 | Accessories   | (2,Accessories)
     2 | Laptops       | (2,Laptops)
(10 rows)
```

The documented rule: the `SEARCH` column *"can be ordered by in the outer query
to achieve the respective ordering"*. You're meant to `ORDER BY` it, not read it.
Both `SEARCH` and `CYCLE` are SQL-standard; PostgreSQL added them in version 14
(before that you had to build the ordering column yourself, as the path string
does).

---

## Part 3 — Org charts

The employees table is the other tree. The whole org chart:

```sql
WITH RECURSIVE org(employee_id, first_name, job_title, depth, path) AS (
    SELECT employee_id, first_name, job_title, 0, first_name
    FROM   employees
    WHERE  manager_id IS NULL
    UNION ALL
    SELECT e.employee_id, e.first_name, e.job_title, o.depth + 1, o.path || ' > ' || e.first_name
    FROM   employees e
    JOIN   org o ON e.manager_id = o.employee_id
)
SELECT repeat('    ', depth) || first_name || ' (' || job_title || ')' AS org_chart
FROM   org
ORDER  BY path;
```

```
              org_chart
--------------------------------------
 Sofia (Chief Executive Officer)
     Aiko (Support Lead)
         Grace (Support Agent)
         Ivan (Support Agent)
     Marcus (Sales Director)
         Liam (Junior Sales Rep)
         Lucia (Sales Rep)
         Omar (Sales Rep)
         Tom (Senior Sales Rep)
     Priya (Warehouse Manager)
         Chen (Warehouse Associate)
         Fatima (Warehouse Associate)
(12 rows)
```

### Chain of command (walking up)

```sql
WITH RECURSIVE chain(employee_id, manager_id, path) AS (
    SELECT employee_id, manager_id, first_name
    FROM   employees
    WHERE  first_name = 'Liam'
    UNION ALL
    SELECT e.employee_id, e.manager_id, c.path || ' → ' || e.first_name
    FROM   employees e
    JOIN   chain c ON e.employee_id = c.manager_id
)
SELECT path FROM chain WHERE manager_id IS NULL;
```

```
         path
-----------------------
 Liam → Marcus → Sofia
(1 row)
```

`WHERE manager_id IS NULL` keeps only the **last** row, the one that reached the
top, which carries the complete path.

### Every manager's whole org: the closure table

"How many people are in each manager's org, and what do they cost?" needs the
tree walked from **every** employee at once. Anchor on every employee paired
with **themselves**, then walk down, keeping the starting person:

```sql
WITH RECURSIVE closure(ancestor_id, descendant_id) AS (
    SELECT employee_id, employee_id FROM employees
    UNION ALL
    SELECT c.ancestor_id, e.employee_id
    FROM   closure c
    JOIN   employees e ON e.manager_id = c.descendant_id
)
SELECT count(*) FROM closure;
```

```
 count
-------
    31
(1 row)
```

Each row says "`ancestor_id` is `descendant_id` or above them". That's 12 self
pairs, plus Sofia above 11 people, Marcus above 4, and Aiko and Priya above 2 each:
12 + 11 + 4 + 2 + 2 = 31. This set of pairs is called a **closure table** (the
**transitive closure** of "manages", the thing Day 42 said relational algebra
can't compute). Once you have it, "per manager" questions become ordinary
`GROUP BY`s:

```sql
WITH RECURSIVE closure(ancestor_id, descendant_id) AS (
    SELECT employee_id, employee_id FROM employees
    UNION ALL
    SELECT c.ancestor_id, e.employee_id
    FROM   closure c
    JOIN   employees e ON e.manager_id = c.descendant_id
)
SELECT m.first_name,
       count(*) - 1   AS reports_total,
       sum(e.salary)  AS org_salary_incl_self
FROM   closure c
JOIN   employees m ON m.employee_id = c.ancestor_id
JOIN   employees e ON e.employee_id = c.descendant_id
GROUP  BY m.employee_id, m.first_name
HAVING count(*) > 1
ORDER  BY reports_total DESC, m.first_name;
```

```
 first_name | reports_total | org_salary_incl_self
------------+---------------+----------------------
 Sofia      |            11 |            798500.00
 Marcus     |             4 |            306000.00
 Aiko       |             2 |            162000.00
 Priya      |             2 |            145500.00
(4 rows)
```

Sofia's org is the whole company: 798,500 is the entire payroll. The self pair
(`ancestor = descendant`) is why it's "incl. self", and why `count(*) - 1` counts
reports.

### Rolling revenue up a category tree

The same closure trick answers a classic reporting question: *revenue per
category, including everything below it*.

```sql
WITH RECURSIVE closure(ancestor_id, descendant_id) AS (
    SELECT category_id, category_id FROM categories
    UNION ALL
    SELECT c.ancestor_id, k.category_id
    FROM   closure c
    JOIN   categories k ON k.parent_category_id = c.descendant_id
),
cat_rev AS (
    SELECT p.category_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS revenue
    FROM   order_items oi JOIN products p ON p.product_id = oi.product_id
    GROUP  BY p.category_id
)
SELECT k.category_name,
       round(COALESCE(sum(r.revenue), 0), 2) AS revenue_incl_subcategories
FROM   closure c
JOIN   categories k ON k.category_id = c.ancestor_id
LEFT JOIN cat_rev r ON r.category_id = c.descendant_id
GROUP  BY k.category_id, k.category_name
ORDER  BY k.category_id;
```

```
 category_name | revenue_incl_subcategories
---------------+----------------------------
 Electronics   |                   30976.26
 Computers     |                   19295.86
 Laptops       |                   17646.20
 Phones        |                    6622.20
 Home & Living |                    4632.94
 Kitchen       |                    1416.84
 Furniture     |                    3216.10
 Books         |                     876.75
 Programming   |                     876.75
 Accessories   |                    1649.66
(10 rows)
```

Check it: Computers = Laptops 17,646.20 + Accessories 1,649.66 (Computers has no
products of its own) = 19,295.86. Electronics = its own 5,058.20 + Computers +
Phones = 30,976.26. The three roots add up to 36,485.95, the total goods value you
have seen since Day 19. Nothing was double-counted, because each product has one
category and each category appears exactly once under each of its ancestors.

Note the pre-aggregation: `cat_rev` is grouped to one row per category **before**
joining the closure, which is Day 34's rule applied to a tree.

---

## Part 4 — Graphs: when there's no single top

A tree has one parent per node. A **graph** is looser: anything can link to
anything, and links can form loops. `shopdb` contains one: two products are
linked if they were **bought in the same order**.

```sql
WITH edges AS (
    SELECT DISTINCT a.product_id AS src, b.product_id AS dst
    FROM   order_items a
    JOIN   order_items b ON b.order_id = a.order_id AND b.product_id <> a.product_id
)
SELECT count(*) FROM edges;
```

```
 count
-------
    68
(1 row)
```

Sixty-eight directed edges (34 pairs, each stored both ways, since "bought
together" goes both ways). Clean Code (17) links to The Pragmatic Programmer (18),
and 18 links back to 17. **That's a cycle**, the smallest possible one.

### The naive walk never ends

```sql
SET statement_timeout = '2s';
WITH RECURSIVE edges AS (
    SELECT DISTINCT a.product_id AS src, b.product_id AS dst
    FROM   order_items a
    JOIN   order_items b ON b.order_id = a.order_id AND b.product_id <> a.product_id
),
reach(product_id, hops) AS (
    SELECT 17, 0
    UNION ALL
    SELECT e.dst, r.hops + 1
    FROM   reach r JOIN edges e ON e.src = r.product_id
)
SELECT count(*) FROM reach;
```

```
ERROR:  canceling statement due to statement timeout
```

```sql
RESET statement_timeout;
```

17 → 18 → 17 → 18 … forever, and every round multiplies the rows. Two fixes, for
two different questions.

### Question 1: "What can I reach?" Use `UNION` on the node alone

```sql
WITH RECURSIVE edges AS (
    SELECT DISTINCT a.product_id AS src, b.product_id AS dst
    FROM   order_items a
    JOIN   order_items b ON b.order_id = a.order_id AND b.product_id <> a.product_id
),
reach(product_id) AS (
    SELECT 17
    UNION
    SELECT e.dst
    FROM   reach r JOIN edges e ON e.src = r.product_id
)
SELECT r.product_id, p.product_name FROM reach r JOIN products p USING (product_id) ORDER BY 1;
```

```
 product_id |             product_name
------------+---------------------------------------
         17 | Clean Code
         18 | The Pragmatic Programmer
         19 | SQL Performance Explained
         20 | Designing Data-Intensive Applications
(4 rows)
```

With only `product_id` in the row, revisiting a product produces a duplicate row,
and `UNION` discards it (Day 42, Part 3). Each product enters the working table at
most once, so the loop must end. It's cheap, safe and exactly right for
reachability. The four books form an **island**: nobody ever bought a book in the
same order as anything else.

⚠️ Add a `hops` column and it breaks: `(18, 1)` and `(18, 3)` are different rows, so
`UNION` keeps both. With `WHERE r.hops < 3` added to stay finite, this island of
**4** products produces **12** rows. `UNION` dedupes whole rows, not "nodes".

### Question 2: "How do I get there?" Carry the path and refuse to revisit

To track the route, each row carries a path string, and the recursive term
refuses any product already on it (Day 13's `position()`):

```sql
WITH RECURSIVE edges AS (
    SELECT DISTINCT a.product_id AS src, b.product_id AS dst
    FROM   order_items a
    JOIN   order_items b ON b.order_id = a.order_id AND b.product_id <> a.product_id
),
walk(product_id, hops, path) AS (
    SELECT 2, 0, ',2,'
    UNION ALL
    SELECT e.dst, w.hops + 1, w.path || e.dst || ','
    FROM   walk w JOIN edges e ON e.src = w.product_id
    WHERE  position(',' || e.dst || ',' IN w.path) = 0
      AND  w.hops < 4
)
SELECT hops, path FROM walk WHERE product_id = 24 ORDER BY hops, path LIMIT 5;
```

```
 hops |      path
------+----------------
    4 | ,2,10,7,22,24,
    4 | ,2,10,9,23,24,
    4 | ,2,8,1,23,24,
    4 | ,2,8,7,22,24,
    4 | ,2,8,9,23,24,
(5 rows)
```

From Laptop Air 13 (2) to Smart Watch (24), the fewest hops is 4, and several
routes tie. The commas around every ID matter: without them, searching `'2'` would
also match `'22'`.

⚠️ **Path enumeration explodes.** Drop the `hops < 4` limit and this query lists
every **simple path** (no repeated node) starting at product 2: **2,001 rows**, 152
of them ending at product 24, from a graph with just 18 connected products. Real
graphs have millions of nodes. Always add a depth limit, and prefer the `UNION`
reachability form when you only need *whether*, not *how*.

### 🐘 The `CYCLE` clause (PostgreSQL 14+)

The standard's built-in version of the path guard:

```sql
WITH RECURSIVE edges AS (
    SELECT DISTINCT a.product_id AS src, b.product_id AS dst
    FROM   order_items a
    JOIN   order_items b ON b.order_id = a.order_id AND b.product_id <> a.product_id
),
walk(product_id, hops) AS (
    SELECT 17, 0
    UNION ALL
    SELECT e.dst, w.hops + 1
    FROM   walk w JOIN edges e ON e.src = w.product_id
) CYCLE product_id SET is_cycle USING path
SELECT product_id, hops, is_cycle, path FROM walk ORDER BY hops, path LIMIT 8;
```

```
 product_id | hops | is_cycle |       path
------------+------+----------+------------------
         17 |    0 | f        | {(17)}
         18 |    1 | f        | {(17),(18)}
         19 |    1 | f        | {(17),(19)}
         20 |    1 | f        | {(17),(20)}
         17 |    2 | t        | {(17),(18),(17)}
         19 |    2 | f        | {(17),(18),(19)}
         20 |    2 | f        | {(17),(18),(20)}
         17 |    2 | t        | {(17),(19),(17)}
(8 rows)
```

`CYCLE product_id SET is_cycle USING path` does three things:

1. It tracks the `product_id` values visited on each row's path, in a column named
   `path`. It's shown as `{(17),(18)}`: an **array** (a list value, like the ones
   `array_agg` produced on Day 23; arrays in full are Day 69) of row values.
2. It sets `is_cycle` to `true` on the row that **revisits** a node.
3. It does **not** extend a path past that row, so the walk ends.

The row that closes a cycle **is** returned, marked `t`. Filter it out with `WHERE
NOT is_cycle` if you only want real steps. The docs: *"processing of the recursive
union will stop when a cycle has been detected"* (for that path).

You can choose the marker values: `CYCLE n SET looped TO 'Y' DEFAULT 'N' USING
trail`. By default they're `true` and `false`.

`CYCLE` guards **each path**, just like the string version, so it enumerates paths
too: this 4-book island already yields 49 rows, 33 of them cycle rows. Use `CYCLE`
to make an unknown hierarchy or graph **safe to walk**. For plain reachability,
use `UNION`.

### Bad data: a hierarchy that loops

Trees are supposed to be acyclic, but nothing in `employees` stops someone setting
Sofia's manager to Liam. Here is a broken hierarchy in a `VALUES` list:

```sql
WITH RECURSIVE mgr(employee_id, manager_id) AS (
    VALUES (1, 3), (2, 1), (3, 2)
),
chain(employee_id, depth) AS (
    SELECT 1, 0
    UNION ALL
    SELECT m.manager_id, c.depth + 1
    FROM chain c JOIN mgr m ON m.employee_id = c.employee_id
) CYCLE employee_id SET is_cycle USING path
SELECT employee_id, depth, is_cycle, path FROM chain;
```

```
 employee_id | depth | is_cycle |       path
-------------+-------+----------+-------------------
           1 |     0 | f        | {(1)}
           3 |     1 | f        | {(1),(3)}
           2 |     2 | f        | {(1),(3),(2)}
           1 |     3 | t        | {(1),(3),(2),(1)}
(4 rows)
```

1 reports to 3, 3 reports to 2, 2 reports to 1. Without `CYCLE`, "walk up to the
CEO" would never find one and never stop. **Walking data you don't control?
Guard it.**

---

## Part 5 — Gap filling

Orders per month in 2025, the obvious way:

```sql
SELECT to_char(order_date, 'YYYY-MM') AS month, count(*) AS orders
FROM   orders
WHERE  order_date >= DATE '2025-01-01'
GROUP  BY 1 ORDER BY 1;
```

```
  month  | orders
---------+--------
 2025-01 |      1
 2025-02 |      1
 2025-04 |      2
 2025-05 |      1
 2025-06 |      2
 2025-07 |      1
(6 rows)
```

March is **missing**, not zero. `GROUP BY` can only make groups out of rows that
exist, and March has none. A chart built from this draws a straight line from
February to April, and someone reading the table might think March just wasn't
reported.

**The fix:** generate every month (the **calendar**), then `LEFT JOIN` the data
onto it:

```sql
WITH months AS (
    SELECT g::date AS month
    FROM   generate_series(DATE '2025-01-01', DATE '2025-07-01', interval '1 month') AS g
),
monthly AS (
    SELECT date_trunc('month', order_date)::date AS month, count(*) AS orders
    FROM   orders
    GROUP  BY 1
)
SELECT to_char(m.month, 'YYYY-MM') AS month, COALESCE(mo.orders, 0) AS orders
FROM   months m
LEFT JOIN monthly mo ON mo.month = m.month
ORDER  BY m.month;
```

```
  month  | orders
---------+--------
 2025-01 |      1
 2025-02 |      1
 2025-03 |      0
 2025-04 |      2
 2025-05 |      1
 2025-06 |      2
 2025-07 |      1
(7 rows)
```

Three pieces, all from earlier days:

1. **The calendar drives.** It's on the left of a `LEFT JOIN` (Day 28), so every
   month survives.
2. **Pre-aggregate the data** (Day 34) so each month joins to one row.
3. **`COALESCE(…, 0)`** (Day 17) turns "no match" (`NULL`) into 0.

Both sides must use the same key **type**: `date_trunc` on a `date` returns
`timestamptz`, so cast with `::date` on both sides (Day 15).

### ⚠️ Trap 1: a `WHERE` on the data side removes the zeros

"Same report, but don't count cancelled orders":

```sql
WITH months AS (
    SELECT g::date AS month
    FROM   generate_series(DATE '2025-01-01', DATE '2025-07-01', interval '1 month') AS g
)
SELECT to_char(m.month, 'YYYY-MM') AS month, count(o.order_id) AS orders
FROM   months m
LEFT JOIN orders o ON date_trunc('month', o.order_date)::date = m.month
WHERE  o.status <> 'cancelled'
GROUP  BY m.month ORDER BY m.month;
```

```
  month  | orders
---------+--------
 2025-01 |      1
 2025-02 |      1
 2025-04 |      2
 2025-05 |      1
 2025-06 |      2
 2025-07 |      1
(6 rows)
```

March is gone again. Its calendar row had `o.status = NULL`, and `NULL <>
'cancelled'` is unknown, so `WHERE` dropped it. This is Day 28's "LEFT JOIN +
WHERE becomes an inner join" trap, and it's the most common way gap-filled reports
break. The condition belongs in **`ON`**:

```sql
LEFT JOIN orders o ON date_trunc('month', o.order_date)::date = m.month
                  AND o.status <> 'cancelled'
```

→ 7 rows, March = 0.

### ⚠️ Trap 2: `count(*)` counts the calendar row

With a direct `LEFT JOIN` to `orders` (no pre-aggregation), `count(*)` gives March
**1**, not 0: it counts the calendar row itself. Count a column from the data side,
`count(o.order_id)`, which ignores the `NULL` (Day 19).

### Dense reports: every combination

"Revenue by root category by month, zeros included" needs **every category × every
month**. Cross join the two dimensions (Day 32), then `LEFT JOIN` the data. That's
problem 22 below: 3 categories × 7 months = 21 rows, even though only 9 of those
combinations had sales.

---

## Part 6 — Ways to store a hierarchy (DBMS theory)

`shopdb` uses the simplest design: each row stores its parent's ID. It's called an
**adjacency list**. It's easy to write and to keep correct, and walking it needs a
recursive query. There are three well-known alternatives, and senior interviews
ask you to compare them:

| Model | Stores | "All descendants of X" | Moving a subtree | Notes |
|---|---|---|---|---|
| **Adjacency list** | `parent_id` | recursive CTE | update one row | Most common. What you did today |
| **Materialized path** | `'1/2/3'` per row | `WHERE path LIKE '1/2/%'` (no recursion) | rewrite the paths of the whole subtree | PostgreSQL's `ltree` extension implements this with operators and index support |
| **Closure table** | a table of every (ancestor, descendant) pair | a plain join | delete and insert many pairs | What Part 3 built on the fly, stored permanently. Fast reads, more writes |
| **Nested sets** | `lft`/`rgt` numbers per row | `WHERE lft BETWEEN x.lft AND x.rgt` | renumber much of the tree | Very fast reads, painful writes. Mostly historical |

There's no universal winner. Adjacency list plus recursive CTEs is the right
default in PostgreSQL. Switch when reads of deep subtrees dominate and profiling
says the recursion is the bottleneck.

**Graphs**: SQL can do reachability and shortest paths, as Part 4 showed, but path
enumeration grows exponentially. Dedicated graph databases (Neo4j and others)
exist for workloads that are mostly deep traversals. PostgreSQL also has
extensions for this (Apache AGE for graph queries, `pgRouting` for road networks).
Know that they exist; don't reach for them first.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Join written the wrong way round | Walks up instead of down (or finds nothing) | Down: `child.parent_id = cte.id`. Up: `parent.id = cte.parent_id` |
| 2 | Anchor doesn't carry the column the next round joins on | `column … does not exist` or a walk that stops early | Carry `parent_id` / `manager_id` in the CTE |
| 3 | Cycle in the data (graph, or a corrupted hierarchy) | Never terminates | `UNION` for reachability; path check or `CYCLE` for paths |
| 4 | Expecting `UNION` to dedupe nodes when rows carry `hops` or `path` | Rows differ, nothing is removed | Keep the row to the node alone, or use a path guard |
| 5 | Path enumeration without a depth limit | Exponential row growth | `WHERE hops < n` |
| 6 | Unbracketed ID path (`'2,22'` contains `'2'`) | False "already visited" | Wrap every ID: `,2,22,` and search `,2,` |
| 7 | Sorting a tree by a path string | Misorders when names contain separators or prefixes | `SEARCH DEPTH FIRST BY … SET ord` |
| 8 | Rolling up a tree without pre-aggregating | Fan-out inflates totals | Aggregate per category first, then join the closure |
| 9 | Gap-filled report with a data-side `WHERE` | The zero rows vanish | Put the condition in `ON` |
| 10 | `count(*)` in a gap-filled join | Empty periods show 1 | `count(data_side.id)` |
| 11 | Calendar key `timestamptz` vs data key `date` | No matches, or matches that shift by time zone | `::date` on both sides |

---

## Interview angles

- **Junior**: "Find all employees under a given manager, at any level." →
  Anchor on the manager's direct reports; recursive term joins `employees.manager_id =
  cte.employee_id`.
- **Junior**: "Show months with zero sales." → Generate the calendar,
  `LEFT JOIN` the aggregated sales, `COALESCE` to 0.
- **Mid**: "Show each employee's full chain of command as a string." → Walk
  up, carry a path, keep the row that reached the top.
- **Mid**: "Total revenue per category including subcategories." → Build the
  closure (ancestor, descendant) recursively, pre-aggregate revenue per category,
  join and group by ancestor.
- **Mid**: "Why did my gap-filled report lose the zero months when I added a
  filter?" → The filter was in `WHERE`, on the NULL-extended side. Move it
  to `ON`.
- **Senior**: "Your recursive query over a graph runs forever. Why, and how
  do you fix it?" → A cycle. For reachability, use `UNION` on the node alone. For
  paths, use a visited-path check or the SQL-standard `CYCLE` clause
  (PostgreSQL 14+), plus a depth limit, because path enumeration is exponential.
- **Senior (modelling)**: "How would you store a category tree that's read
  a million times a day and changed once a week?" → Compare adjacency list,
  materialized path (`ltree`), closure table and nested sets on read cost, write
  cost and integrity. A read-heavy, rarely changing tree favours a closure table or
  materialized path, kept in sync on write.
- **Senior (theory)**: "Is a tree walk in SQL relational algebra?" → No.
  Transitive closure is beyond relational algebra (Aho and Ullman, 1979).
  Recursive CTEs compute it as a least fixed point by iterating until nothing new
  appears.

### 🏢 Reported in real interviews

- **Amazon** (reported; LeetCode 1270, "All People Report to the Given
  Manager"): return every employee who reports, directly or indirectly, to the
  head of the company. On `shopdb`: problem 8, everyone under Sofia (11 people).
  The original says the chain is at most three levels deep, so self joins would
  pass; the recursive answer works at any depth, and saying so is the senior
  answer.
- **Amazon, Meta, Google** (widely reported, e.g. on StrataScratch and DataLemur):
  "daily/monthly metric including days with no activity". This is gap filling with
  a generated calendar. Problems 13, 20 and 21.
- **Common in data-engineering loops**: "revenue by category **including
  subcategories**" and "org size / budget per manager". Both are closure-table
  rollups, problems 14–17.

### 📖 Terms used above that you haven't learned yet

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| array | A single value that holds a list, like `{1,2,3}`. `CYCLE`'s path column is an array of row values | `SELECT array_agg(category_id) FROM categories;` → `{1,2,3,…}` (Day 23's `array_agg`) | Day 69 |
| extension (`ltree`, Apache AGE, `pgRouting`) | An add-on module installed into a database to provide extra types or functions | `SELECT name, comment FROM pg_available_extensions WHERE name = 'ltree';` → `data type for hierarchical tree-like structures` (available, not installed) | Day 103 |
| collation | The rules for sorting and comparing text | `\l shopdb`: the `Collate` column | Day 66 |

---

## Practice

> **Available:** everything from Days 1–42, plus recursive tree and graph walks,
> closure tables, `SEARCH`, `CYCLE`, and gap filling.
>
> **Not available:** `LATERAL` (tomorrow), window functions.
>
> Run `SET timezone = 'UTC';` first.

### Section A — Drill (new concept only)

1. `Home & Living` and everything under it, with depth.
2. All **ancestors** of `Accessories`, nearest first (not Accessories itself).
3. The full path (`Root > … > Category`) of every category, sorted by path.
4. The indented category tree, ordered with `SEARCH DEPTH FIRST`.
5. The depth-1 categories, in breadth-first order.
6. **Leaf** categories (no children), with their depth, deepest first.
7. Everyone under Aiko, not including Aiko.
8. 🏢 Every employee who reports, directly or indirectly, to the head of the
   company. Don't hard-code the head's ID.
9. Fatima Zahra's (employee 11) chain of command as one string.
10. How many employees are at each level (CEO = level 0)?
11. `WITH RECURSIVE t(n) AS (SELECT 1 UNION ALL SELECT n % 3 + 1 FROM t)`: add a
    `CYCLE` clause with markers `'Y'`/`'N'` and show the rows.
12. The broken hierarchy `VALUES (1, 3), (2, 1), (3, 2)` (employee, manager):
    walk up from employee 1 safely **without** the `CYCLE` clause, using a path
    string. Then with `CYCLE`. Compare the outputs.
13. Orders per month from January to July 2025, with zeros.

### Section B — Combination (with Days 01–42)

14. Revenue per **root** category including all subcategories, with each root's
    share of total revenue.
15. The number of products in each category **including** its subcategories.
16. For each manager: org size (including themself), total salary and average
    salary of their org.
17. For each employee whose team handled any orders: the number of orders
    handled by them **or anyone below them**.
18. Every product reachable from `Blender 500W` through "bought in the same
    order" links. How many, and what does that tell you about the graph?
19. The fewest co-purchase hops from `Laptop Air 13` to `Smart Watch`, and one
    route.
20. For January–July 2025: goods value and number of distinct customers per
    month, with zeros.
21. Orders per day for the week of 4–10 March 2024, with weekday names and zeros.
22. A dense report: goods value per **root** category per month for
    January–July 2025, every combination shown, zeros included.
23. Orders per month for January–July 2025, **excluding pending orders**, with
    zeros. Write it wrong first (filter in `WHERE`), then right.
24. Since the first order, how many calendar months had fewer than 3 orders
    (months with none included)?

### Section C — Recall (Days 28, 36, 40, 42)

25. (Day 42) How many Fridays were there in the second quarter of 2024?
26. (Day 40) Customers who have at least one order and **every** order delivered.
27. (Day 36) Products priced above the average price of the Phones category.
28. (Day 28) How many customers have written no reviews? Use a `LEFT JOIN`.

### Section D — Challenge

29. Explain precisely why the `UNION` reachability query terminates on a graph
    with cycles, why adding a `hops` column breaks that, and why the path-based
    walk from product 2 produces 2,001 rows when only 18 products are reachable.
30. For the category tree, write down how "all descendants of Computers" would be
    queried under each of the four models in Part 6, and what "move Accessories
    under Electronics" would cost under each.
31. Prove that the real `employees` table has no cycles: walk **up** from every
    employee with a `CYCLE` clause and check whether any row is a cycle.
32. Build the category closure table **with depth** (distance from ancestor to
    descendant) and count the pairs at each distance. Explain the numbers.

---

## Solutions

### Section A

**1.**
```sql
WITH RECURSIVE sub(category_id, category_name, depth) AS (
    SELECT category_id, category_name, 0 FROM categories WHERE category_name = 'Home & Living'
    UNION ALL
    SELECT c.category_id, c.category_name, s.depth + 1
    FROM   categories c JOIN sub s ON c.parent_category_id = s.category_id
)
SELECT category_name, depth FROM sub;
```
→ Home & Living 0, Kitchen 1, Furniture 1.

**2.**
```sql
WITH RECURSIVE anc(category_id, category_name, parent_category_id, depth) AS (
    SELECT category_id, category_name, parent_category_id, 0 FROM categories WHERE category_name = 'Accessories'
    UNION ALL
    SELECT c.category_id, c.category_name, c.parent_category_id, a.depth + 1
    FROM   categories c JOIN anc a ON c.category_id = a.parent_category_id
)
SELECT category_name, depth FROM anc WHERE depth > 0 ORDER BY depth;
```
→ Computers 1, Electronics 2.

**3.** Part 2's `tree` query with `SELECT category_id, depth, path FROM tree ORDER BY
path;` → 10 rows, from `Books` to `Home & Living > Kitchen`.

**4.** Part 2's `SEARCH DEPTH FIRST BY category_name SET ord` query → the indented
10-row tree.

**5.**
```sql
WITH RECURSIVE tree(category_id, category_name, depth) AS (
    SELECT category_id, category_name, 0 FROM categories WHERE parent_category_id IS NULL
    UNION ALL
    SELECT c.category_id, c.category_name, t.depth + 1
    FROM   categories c JOIN tree t ON c.parent_category_id = t.category_id
) SEARCH BREADTH FIRST BY category_name SET ord
SELECT category_name FROM tree WHERE depth = 1 ORDER BY ord;
```
→ Computers, Furniture, Kitchen, Phones, Programming.

**6.**
```sql
WITH RECURSIVE tree(category_id, category_name, depth) AS (
    SELECT category_id, category_name, 0 FROM categories WHERE parent_category_id IS NULL
    UNION ALL
    SELECT c.category_id, c.category_name, t.depth + 1
    FROM   categories c JOIN tree t ON c.parent_category_id = t.category_id
)
SELECT t.category_name, t.depth
FROM   tree t
WHERE  NOT EXISTS (SELECT 1 FROM categories k WHERE k.parent_category_id = t.category_id)
ORDER  BY t.depth DESC, t.category_name;
```
```
 category_name | depth
---------------+-------
 Accessories   |     2
 Laptops       |     2
 Furniture     |     1
 Kitchen       |     1
 Phones        |     1
 Programming   |     1
(6 rows)
```
A leaf is "a category nobody names as parent", which is Day 38's `NOT EXISTS`. The
outer query can refer to `tree` in a subquery freely; only the **recursive term**
may not.

**7.**
```sql
WITH RECURSIVE team(employee_id, first_name, depth) AS (
    SELECT employee_id, first_name, 0 FROM employees WHERE first_name = 'Aiko'
    UNION ALL
    SELECT e.employee_id, e.first_name, t.depth + 1
    FROM   employees e JOIN team t ON e.manager_id = t.employee_id
)
SELECT first_name, depth FROM team WHERE depth > 0;
```
→ Grace, Ivan.

**8.**
```sql
WITH RECURSIVE reports(employee_id) AS (
    SELECT employee_id FROM employees
    WHERE  manager_id = (SELECT employee_id FROM employees WHERE manager_id IS NULL)
    UNION ALL
    SELECT e.employee_id FROM employees e JOIN reports r ON e.manager_id = r.employee_id
)
SELECT employee_id FROM reports ORDER BY 1;
```
→ 11 rows, IDs 2–12. The anchor starts at the head's **direct reports**, so the head
isn't included. The scalar subquery finds the head, so nothing is hard-coded.

**9.**
```sql
WITH RECURSIVE chain(employee_id, manager_id, path) AS (
    SELECT employee_id, manager_id, first_name FROM employees WHERE employee_id = 11
    UNION ALL
    SELECT e.employee_id, e.manager_id, c.path || ' → ' || e.first_name
    FROM   employees e JOIN chain c ON e.employee_id = c.manager_id
)
SELECT path FROM chain WHERE manager_id IS NULL;
```
→ `Fatima → Priya → Sofia`. By ID, not name: there are two Fatimas in `shopdb`
(customer 20 and employee 11), and a name lookup is a bug waiting to happen.

**10.**
```sql
WITH RECURSIVE lvl(employee_id, level) AS (
    SELECT employee_id, 0 FROM employees WHERE manager_id IS NULL
    UNION ALL
    SELECT e.employee_id, l.level + 1 FROM employees e JOIN lvl l ON e.manager_id = l.employee_id
)
SELECT level, count(*) FROM lvl GROUP BY level ORDER BY level;
```
→ 0: 1, 1: 3, 2: 8.

**11.**
```sql
WITH RECURSIVE t(n) AS (SELECT 1 UNION ALL SELECT n % 3 + 1 FROM t)
    CYCLE n SET looped TO 'Y' DEFAULT 'N' USING trail
SELECT n, looped FROM t;
```
```
 n | looped
---+--------
 1 | N
 2 | N
 3 | N
 1 | Y
(4 rows)
```
Without `CYCLE` this runs forever (Day 42 used `UNION` to stop it, and the result
dropped the repeated 1). Here the repeat is returned, marked `Y`, and not extended.

**12.** Path string:
```sql
WITH RECURSIVE mgr(employee_id, manager_id) AS (
    VALUES (1, 3), (2, 1), (3, 2)
),
chain(employee_id, depth, path) AS (
    SELECT 1, 0, ',1,'
    UNION ALL
    SELECT m.manager_id, c.depth + 1, c.path || m.manager_id || ','
    FROM   chain c JOIN mgr m ON m.employee_id = c.employee_id
    WHERE  position(',' || m.manager_id || ',' IN c.path) = 0
)
SELECT employee_id, depth, path FROM chain;
```
```
 employee_id | depth |  path
-------------+-------+---------
           1 |     0 | ,1,
           3 |     1 | ,1,3,
           2 |     2 | ,1,3,2,
(3 rows)
```
With `CYCLE employee_id SET is_cycle USING path` (Part 4) → 4 rows, the fourth being
`1 | 3 | t`. The difference: the string guard silently **refuses** the revisit, while
`CYCLE` **returns** it, flagged. The flag is more useful for finding bad data,
because it shows you exactly where the loop closes.

**13.** Part 5's gap-filling query → 7 rows, March 2025 = 0.

### Section B

**14.**
```sql
WITH RECURSIVE closure(ancestor_id, descendant_id) AS (
    SELECT category_id, category_id FROM categories
    UNION ALL
    SELECT c.ancestor_id, k.category_id
    FROM   closure c JOIN categories k ON k.parent_category_id = c.descendant_id
),
cat_rev AS (
    SELECT p.category_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS revenue
    FROM   order_items oi JOIN products p ON p.product_id = oi.product_id
    GROUP  BY p.category_id
),
rolled AS (
    SELECT c.ancestor_id, sum(r.revenue) AS revenue
    FROM   closure c JOIN cat_rev r ON r.category_id = c.descendant_id
    GROUP  BY c.ancestor_id
)
SELECT k.category_name, round(ro.revenue, 2) AS revenue,
       round(100 * ro.revenue / (SELECT sum(revenue) FROM cat_rev), 1) AS pct
FROM   rolled ro JOIN categories k ON k.category_id = ro.ancestor_id
WHERE  k.parent_category_id IS NULL
ORDER  BY revenue DESC;
```
```
 category_name | revenue  | pct
---------------+----------+------
 Electronics   | 30976.26 | 84.9
 Home & Living |  4632.94 | 12.7
 Books         |   876.75 |  2.4
(3 rows)
```
The shares add up to 100% because the total comes from the same `cat_rev`.

**15.**
```sql
WITH RECURSIVE closure(ancestor_id, descendant_id) AS (
    SELECT category_id, category_id FROM categories
    UNION ALL
    SELECT c.ancestor_id, k.category_id
    FROM   closure c JOIN categories k ON k.parent_category_id = c.descendant_id
)
SELECT k.category_name, count(p.product_id) AS products_incl_sub
FROM   closure c
JOIN   categories k ON k.category_id = c.ancestor_id
LEFT JOIN products p ON p.category_id = c.descendant_id
GROUP  BY k.category_id, k.category_name
ORDER  BY k.category_id;
```
→ Electronics 15, Computers 8, Laptops 3, Phones 3, Home & Living 6, Kitchen 3,
Furniture 3, Books 4, Programming 4, Accessories 5. Computers has no products of
its own, so its 8 are all in Laptops and Accessories. `LEFT JOIN` +
`count(p.product_id)` keeps categories whose own row has no products.

**16.**
```sql
WITH RECURSIVE closure(ancestor_id, descendant_id) AS (
    SELECT employee_id, employee_id FROM employees
    UNION ALL
    SELECT c.ancestor_id, e.employee_id
    FROM   closure c JOIN employees e ON e.manager_id = c.descendant_id
)
SELECT m.first_name, count(*) AS org_size, sum(e.salary) AS org_salary, round(avg(e.salary), 2) AS avg_salary
FROM   closure c
JOIN   employees m ON m.employee_id = c.ancestor_id
JOIN   employees e ON e.employee_id = c.descendant_id
GROUP  BY m.employee_id, m.first_name
HAVING count(*) > 1
ORDER  BY org_salary DESC;
```
```
 first_name | org_size | org_salary | avg_salary
------------+----------+------------+------------
 Sofia      |       12 |  798500.00 |   66541.67
 Marcus     |        5 |  306000.00 |   61200.00
 Aiko       |        3 |  162000.00 |   54000.00
 Priya      |        3 |  145500.00 |   48500.00
(4 rows)
```

**17.**
```sql
WITH RECURSIVE closure(ancestor_id, descendant_id) AS (
    SELECT employee_id, employee_id FROM employees
    UNION ALL
    SELECT c.ancestor_id, e.employee_id
    FROM   closure c JOIN employees e ON e.manager_id = c.descendant_id
)
SELECT m.first_name, count(o.order_id) AS team_orders
FROM   closure c
JOIN   employees m ON m.employee_id = c.ancestor_id
LEFT JOIN orders o ON o.employee_id = c.descendant_id
GROUP  BY m.employee_id, m.first_name
HAVING count(o.order_id) > 0
ORDER  BY team_orders DESC, m.first_name;
```
→ Marcus 54, Sofia 54, Lucia 17, Tom 16, Omar 11, Liam 10. Only the sales team
handles orders. The other 6 orders are self-service (`employee_id IS NULL`) and
belong to nobody's team.

**18.**
```sql
WITH RECURSIVE edges AS (
    SELECT DISTINCT a.product_id AS src, b.product_id AS dst
    FROM   order_items a
    JOIN   order_items b ON b.order_id = a.order_id AND b.product_id <> a.product_id
),
reach(product_id) AS (
    SELECT product_id FROM products WHERE product_name = 'Blender 500W'
    UNION
    SELECT e.dst FROM reach r JOIN edges e ON e.src = r.product_id
)
SELECT p.product_name FROM reach r JOIN products p ON p.product_id = r.product_id ORDER BY 1;
```
→ **18 products**, the kitchen items and every laptop, phone, accessory and piece of
furniture that has sold. One order that put a Wireless Mouse and a Blender in the
same basket links the kitchen to everything else. The graph has one big **connected
component** of 18, the island of 4 books, and the 3 products never sold (Old Phone
2020, Bookshelf, Webcam HD) with no edges at all: 18 + 4 + 3 = 25.

**19.** Part 4's path query → 4 hops, e.g. `,2,8,7,22,24,` (Laptop Air 13 →
Mechanical Keyboard → Wireless Mouse → Bluetooth Speaker → Smart Watch). With
`WHERE product_id = 24` and `min(hops)` in the outer query, and `hops < 4`
inside, it stays small.

**20.**
```sql
WITH months AS (
    SELECT g::date AS month
    FROM   generate_series(DATE '2025-01-01', DATE '2025-07-01', interval '1 month') AS g
),
monthly AS (
    SELECT date_trunc('month', o.order_date)::date AS month,
           sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods,
           count(DISTINCT o.customer_id) AS customers
    FROM   orders o JOIN order_items oi ON oi.order_id = o.order_id
    GROUP  BY 1
)
SELECT to_char(m.month, 'YYYY-MM') AS month,
       COALESCE(round(mo.goods, 2), 0) AS goods,
       COALESCE(mo.customers, 0) AS customers
FROM   months m LEFT JOIN monthly mo ON mo.month = m.month
ORDER  BY m.month;
```
```
  month  |  goods  | customers
---------+---------+-----------
 2025-01 |  139.98 |         1
 2025-02 |  129.99 |         1
 2025-03 |       0 |         0
 2025-04 | 1999.00 |         2
 2025-05 | 1198.00 |         1
 2025-06 |  308.99 |         2
 2025-07 |  109.98 |         1
(7 rows)
```
Every measure needs its own `COALESCE`.

**21.**
```sql
WITH days AS (
    SELECT g::date AS d
    FROM   generate_series(DATE '2024-03-04', DATE '2024-03-10', interval '1 day') AS g
)
SELECT d.d, to_char(d.d, 'Dy') AS weekday, count(o.order_id) AS orders
FROM   days d LEFT JOIN orders o ON o.order_date = d.d
GROUP  BY d.d ORDER BY d.d;
```
→ 7 rows; only Tuesday 5 March has an order. `count(o.order_id)`, not `count(*)`,
or every day shows at least 1.

**22.**
```sql
WITH RECURSIVE root_of(category_id, root_id) AS (
    SELECT category_id, category_id FROM categories WHERE parent_category_id IS NULL
    UNION ALL
    SELECT c.category_id, r.root_id
    FROM   categories c JOIN root_of r ON c.parent_category_id = r.category_id
),
months AS (
    SELECT g::date AS month
    FROM   generate_series(DATE '2025-01-01', DATE '2025-07-01', interval '1 month') AS g
),
sales AS (
    SELECT r.root_id, date_trunc('month', o.order_date)::date AS month,
           sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM   orders o
    JOIN   order_items oi ON oi.order_id = o.order_id
    JOIN   products p     ON p.product_id = oi.product_id
    JOIN   root_of r      ON r.category_id = p.category_id
    WHERE  o.order_date >= DATE '2025-01-01'
    GROUP  BY 1, 2
)
SELECT k.category_name, to_char(m.month, 'YYYY-MM') AS month, COALESCE(round(s.goods, 2), 0) AS goods
FROM   categories k
CROSS JOIN months m
LEFT JOIN sales s ON s.root_id = k.category_id AND s.month = m.month
WHERE  k.parent_category_id IS NULL
ORDER  BY k.category_name, m.month;
```
→ 21 rows (3 roots × 7 months); only 9 have sales, e.g. Books sold only in April
(100.00). The `root_of` CTE carries the **root** down the tree: the anchor
starts each root pointing at itself, and every descendant inherits it. The `WHERE`
on `k.parent_category_id` is safe because it filters the **driving** side, not
the NULL-extended one.

**23.** Wrong:
```sql
WITH months AS (
    SELECT g::date AS month
    FROM   generate_series(DATE '2025-01-01', DATE '2025-07-01', interval '1 month') AS g
)
SELECT to_char(m.month, 'YYYY-MM') AS month, count(o.order_id) AS orders
FROM   months m
LEFT JOIN orders o ON date_trunc('month', o.order_date)::date = m.month
WHERE  o.status <> 'pending'
GROUP  BY m.month ORDER BY m.month;
```
→ only 4 rows: March (no orders), June and July (only pending orders) all vanish.
Right: move `AND o.status <> 'pending'` into the `ON` clause → 7 rows with March,
June and July at 0.

**24.**
```sql
WITH months AS (
    SELECT g::date AS month
    FROM   generate_series((SELECT date_trunc('month', min(order_date)) FROM orders),
                           (SELECT date_trunc('month', max(order_date)) FROM orders),
                           interval '1 month') AS g
),
monthly AS (
    SELECT date_trunc('month', order_date)::date AS month, count(*) AS orders
    FROM   orders GROUP BY 1
)
SELECT count(*) AS quiet_months
FROM   months m LEFT JOIN monthly mo ON mo.month = m.month
WHERE  COALESCE(mo.orders, 0) < 3;
```
→ 7: every month from January to July 2025, including the empty March. The
calendar's bounds come from scalar subqueries, so it adapts to the data (19 months
from January 2024 to July 2025). Here the `WHERE` is fine: it tests the
`COALESCE`d value, so the zero month passes.

### Section C

**25.**
```sql
SELECT count(*) AS fridays
FROM   generate_series(DATE '2024-04-01', DATE '2024-06-30', interval '1 day') AS g
WHERE  EXTRACT(isodow FROM g) = 5;
```
→ 13.

**26.**
```sql
SELECT c.first_name, c.last_name
FROM   customers c
WHERE  EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id)
  AND  NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id AND o.status <> 'delivered')
ORDER  BY 2;
```
→ 8 customers (Becker, Dubois, Kumar, Meyer, Nilsson, O'Connor, Silva, Tanaka).
Without the `EXISTS`, the four customers with no orders would qualify "vacuously":
there's no order of theirs that *isn't* delivered.

**27.**
```sql
SELECT product_name, price
FROM   products
WHERE  price > (SELECT avg(price) FROM products WHERE category_id = 4)
ORDER  BY price;
```
→ Smartphone Mini 699.00, Smartphone X 999.00, Laptop Air 13 1099.00, Laptop Pro 14
1899.00. The Phones average is 665.67.

**28.**
```sql
SELECT count(*) AS customers_without_reviews
FROM   customers c
LEFT JOIN reviews r ON r.customer_id = c.customer_id
WHERE  r.review_id IS NULL;
```
→ 8. Here `WHERE … IS NULL` after a `LEFT JOIN` is deliberate: it's the anti-join
(Day 29), the one place a `WHERE` on the NULL-extended side is correct.

### Section D

**29.** With `UNION` and a row of just `product_id`, a product already in the
result can never be added again. At most 25 distinct rows can ever exist, so the
working table must empty within 25 rounds. Add `hops` and `(18, 1)` and `(18, 3)`
are different rows, so revisits are no longer duplicates and the loop is bounded
only by the `hops` limit. The path walk tracks **routes**, not places: every
distinct sequence of non-repeating products is a separate row, and the number of
simple paths in a well-connected graph grows exponentially with its size. Eighteen
reachable products yield 2,001 routes from product 2.

**30.**
- **Adjacency list**: recursive CTE down from Computers. Moving Accessories is one
  `UPDATE` of its `parent_category_id`.
- **Materialized path** (`'1/2/'`): `WHERE path LIKE '1/2/%'`. Moving
  Accessories means rewriting its path and every descendant's.
- **Closure table**: `WHERE ancestor_id = 2`. Moving means deleting the pairs
  linking Accessories' subtree to its old ancestors and inserting pairs for the
  new ones.
- **Nested sets**: `WHERE lft > c.lft AND rgt < c.rgt`. Moving means
  renumbering `lft`/`rgt` for a large part of the tree.

Reads get cheaper from top to bottom of that list, and writes get more expensive.

**31.**
```sql
WITH RECURSIVE up(start_id, employee_id) AS (
    SELECT employee_id, employee_id FROM employees
    UNION ALL
    SELECT u.start_id, e.manager_id
    FROM   up u JOIN employees e ON e.employee_id = u.employee_id
    WHERE  e.manager_id IS NOT NULL
) CYCLE employee_id SET is_cycle USING path
SELECT count(*) AS rows, bool_or(is_cycle) AS any_cycle FROM up;
```
```
 rows | any_cycle
------+-----------
   31 | f
(1 row)
```
No cycles. The 31 rows are the closure pairs again, walked upwards. Run this kind
of check before trusting a hierarchy you didn't design. (Phase 7 shows how a
database constraint could forbid some bad cases, and why a full "no cycles" rule
needs more than a foreign key.)

**32.**
```sql
WITH RECURSIVE closure(ancestor_id, descendant_id, depth) AS (
    SELECT category_id, category_id, 0 FROM categories
    UNION ALL
    SELECT c.ancestor_id, k.category_id, c.depth + 1
    FROM   closure c JOIN categories k ON k.parent_category_id = c.descendant_id
)
SELECT depth, count(*) FROM closure GROUP BY depth ORDER BY depth;
```
```
 depth | count
-------+-------
     0 |    10
     1 |     7
     2 |     2
(3 rows)
```
Distance 0: every category with itself (10). Distance 1: every parent–child link,
which is the 7 non-root categories. Distance 2: grandparent pairs, Electronics →
Laptops and Electronics → Accessories. That's 19 pairs; a stored closure table
would hold exactly these.

---

## Day 43 Checklist

- [ ] I can walk a tree **down** (descendants) and **up** (ancestors) and never mix up the join
- [ ] I can build a path string and draw an indented tree
- [ ] I can order a tree with `SEARCH DEPTH FIRST` / `BREADTH FIRST`
- [ ] I can build a closure table on the fly and use it for per-manager or per-category rollups
- [ ] I pre-aggregate before joining a closure
- [ ] **I know three ways to stop a walk over a graph with cycles: `UNION`, a path check, `CYCLE`**
- [ ] I know why path enumeration explodes and always add a depth limit
- [ ] I can gap-fill a report with a calendar, a `LEFT JOIN` and `COALESCE`
- [ ] I put data-side filters in `ON` and use `count(column)` in gap-filled joins
- [ ] I can compare adjacency list, materialized path, closure table and nested sets

---

## What's next

**Day 44 — `LATERAL`.** Day 39 showed that a derived table can't see the tables
beside it in `FROM`. `LATERAL` removes that wall: a subquery (or function) that runs
**once per row** of the table on its left and can use that row's columns. The
headline use is **top-N per group**: each customer's three most recent orders,
each category's two best sellers. Tomorrow is the last new concept of the phase
before Checkpoint 8.
