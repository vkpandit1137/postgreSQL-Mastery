# Day 60 — `UPDATE` and `DELETE` in Depth

> **Phase** 7 · DDL & Data Modeling
> **Level** Intermediate
> **Time** 120–150 minutes
> **Prerequisites** Days 01–59
> **New concepts** `UPDATE` with expressions, several columns, `(a, b) = (…)` · every right-hand side sees the **old** row · `UPDATE` with a scalar subquery · `UPDATE … FROM` (and its multiple-match trap) · `DELETE … USING` vs `DELETE … WHERE … IN/EXISTS` · deleting duplicates with a self-join · `RETURNING` on `UPDATE` and `DELETE` · moving rows with `WITH … DELETE … RETURNING` + `INSERT` · the safe-change workflow · `TRUNCATE` vs `DELETE` (speed, identity, foreign keys, triggers, locks, MVCC)

---

## Why this matters

`INSERT` adds information; `UPDATE` and `DELETE` **destroy** it. An `UPDATE` overwrites
the old value, and a `DELETE` removes the row. Without a backup (Day 100) or a
transaction you can roll back (Day 82), there's no undo.

That's why the most-repeated piece of operational folklore in every engineering team is
some version of *"someone ran an `UPDATE` without a `WHERE` in production"*. Today you
learn the powerful forms, updating from other tables and deleting with joins, **and**
the habits that keep them safe.

All practice happens in `lab_` copies of `shopdb` data, made with Day 59's `INSERT …
SELECT`. You never modify the real tables.

---

## Part 1 — `UPDATE` beyond a single value

```sql
CREATE TABLE lab_products (
    product_id   integer PRIMARY KEY,
    product_name text NOT NULL,
    category_id  integer,
    price        numeric(10,2) NOT NULL,
    cost         numeric(10,2),
    stock        integer NOT NULL
);
INSERT INTO lab_products (product_id, product_name, category_id, price, cost, stock)
SELECT product_id, product_name, category_id, price, cost, stock_quantity FROM products;
```

```
CREATE TABLE
INSERT 0 25
```

### Expressions, several columns, and the `WHERE`

```sql
UPDATE lab_products SET price = round(price * 1.10, 2) WHERE category_id = 10
RETURNING product_id, product_name, price;
```

```
 product_id |    product_name     | price
------------+---------------------+-------
          7 | Wireless Mouse      | 32.99
          8 | Mechanical Keyboard | 98.99
          9 | USB-C Hub           | 54.99
         10 | Laptop Stand        | 43.99
         25 | Webcam HD           | 75.90
(5 rows)

UPDATE 5
```

`SET column = expression` can use the row's current values. `RETURNING` (Day 59) works
on `UPDATE` too, and shows the **new** values. Several columns are separated by commas,
or assigned together:

```sql
UPDATE lab_products SET (price, stock) = (price - 5, stock + 10) WHERE product_id = 7
RETURNING product_id, price, stock;
```

```
 product_id | price | stock
------------+-------+-------
          7 | 27.99 |   210
(1 row)

UPDATE 1
```

### Every right-hand side sees the old row

```sql
CREATE TABLE lab_swap (id int PRIMARY KEY, a int NOT NULL, b int NOT NULL);
INSERT INTO lab_swap VALUES (1, 10, 20);
UPDATE lab_swap SET a = b, b = a;
SELECT * FROM lab_swap;
```

```
CREATE TABLE
INSERT 0 1
UPDATE 1
 id | a  | b
----+----+----
  1 | 20 | 10
(1 row)
```

The values **swapped**. All expressions in `SET` are computed from the row **as it was
before the update**, so `b = a` used the old `a` (10), not the new one. Some other
databases (MySQL) evaluate left to right and would give 20, 20. Also note what
happened above: an `UPDATE` with **no `WHERE`** updated every row, here 1 row.

### The count includes "unchanged" rows

```sql
UPDATE lab_products SET stock = stock WHERE category_id = 3;
```

```
UPDATE 3
```

`UPDATE 3`: three rows matched and were rewritten, even though no value changed. The
docs: the count is *"the number of rows updated, including matched rows whose values did
not change"*. (A rewrite isn't free: it creates new row versions, Day 84.) To skip
no-op updates, add the condition: `WHERE … AND stock IS DISTINCT FROM new_value`.

### Seeing old **and** new values

`RETURNING` in PostgreSQL 16 shows only the new values of an `UPDATE`. PostgreSQL 18
added `old` and `new` aliases (`RETURNING old.price, new.price`). On 16, compute the
old value from the new when the change is reversible, or select the rows before
updating (Part 4's workflow).

---

## Part 2 — Updating from other tables

### With a scalar subquery

"Store each product's category name on the product row" (a denormalisation, Day 64).
Adding a column to an existing table needs `ALTER TABLE` (Day 62), so build a table that
has the empty column from the start:

```sql
CREATE TABLE lab_catalog (
    product_id    integer PRIMARY KEY,
    category_id   integer,
    category_name text
);
INSERT INTO lab_catalog (product_id, category_id)
SELECT product_id, category_id FROM products;
UPDATE lab_catalog c
SET    category_name = (SELECT k.category_name FROM categories k WHERE k.category_id = c.category_id);
SELECT * FROM lab_catalog ORDER BY product_id LIMIT 4;
```

```
CREATE TABLE
INSERT 0 25
UPDATE 25
 product_id | category_id | category_name
------------+-------------+---------------
          1 |           3 | Laptops
          2 |           3 | Laptops
          3 |           3 | Laptops
          4 |           4 | Phones
(4 rows)
```

A correlated scalar subquery (Day 38) per row. If it finds **no** row, the column is set
to `NULL`; if it finds **two**, the whole `UPDATE` fails with *more than one row
returned by a subquery used as an expression*, which is a useful safety net.

### `UPDATE … FROM`: join the target to other tables

```sql
CREATE TABLE lab_shipments (product_id integer NOT NULL, qty integer NOT NULL);
INSERT INTO lab_shipments VALUES (2, 3), (4, 10);
UPDATE lab_products p
SET    stock = p.stock + s.qty
FROM   lab_shipments s
WHERE  s.product_id = p.product_id
RETURNING p.product_id, p.product_name, p.stock;
```

```
CREATE TABLE
INSERT 0 2
 product_id | product_name  | stock
------------+---------------+-------
          2 | Laptop Air 13 |    33
          4 | Smartphone X  |    55
(2 rows)

UPDATE 2
```

The target (`lab_products p`) is joined to the `FROM` tables using the `WHERE`
condition, and each joined row updates its target row. Rows without a match are left
alone. It's 🐘 PostgreSQL syntax: SQL Server has a similar `UPDATE … FROM`, MySQL
writes `UPDATE t JOIN s ON …`, and the standard way is `MERGE` (Day 61).

### ⚠️ The multiple-match trap

Two deliveries of product 1 arrive, 5 and 7 units, so its stock should go from 12 to 24:

```sql
CREATE TABLE lab_deliveries (product_id integer NOT NULL, qty integer NOT NULL);
INSERT INTO lab_deliveries VALUES (1, 5), (1, 7);
SELECT product_id, stock FROM lab_products WHERE product_id = 1;
```

```
CREATE TABLE
INSERT 0 2
 product_id | stock
------------+-------
          1 |    12
(1 row)
```

```sql
UPDATE lab_products p
SET    stock = p.stock + d.qty
FROM   lab_deliveries d
WHERE  d.product_id = p.product_id
RETURNING p.product_id, p.stock;
```

```
 product_id | stock
------------+-------
          1 |    17
(1 row)

UPDATE 1
```

`UPDATE 1`, and the stock went up by only **one** of the two deliveries. The join
produced two rows for product 1, but a target row is updated at most once. The docs: if a target row joins to more than one source row,
*"only one of the join rows will be used to update the target row, but which one will be
used is not readily predictable."* **No error, no warning.** The fix: make the source
one row per target **before** joining, i.e. pre-aggregate (Day 34). Shown on product 7
(stock 210 after Part 1), with two deliveries of 50 and 25:

```sql
INSERT INTO lab_deliveries VALUES (7, 50), (7, 25);
UPDATE lab_products p
SET    stock = p.stock + d.total_qty
FROM   (SELECT product_id, sum(qty) AS total_qty FROM lab_deliveries WHERE product_id = 7 GROUP BY product_id) d
WHERE  d.product_id = p.product_id
RETURNING p.product_id, p.stock;
```

```
INSERT 0 2
 product_id | stock
------------+-------
          7 |   285
(1 row)

UPDATE 1
```

> **Rule:** in `UPDATE … FROM`, the source must have **at most one row per target
> row**. If you can't prove it from a primary key or `UNIQUE` constraint, aggregate
> first.

---

## Part 3 — `DELETE` with other tables

### `IN`/`EXISTS` (standard) and `USING` (PostgreSQL)

```sql
CREATE TABLE lab_order_lines (
    order_item_id integer PRIMARY KEY, order_id integer NOT NULL, product_id integer NOT NULL, quantity integer NOT NULL
);
INSERT INTO lab_order_lines SELECT order_item_id, order_id, product_id, quantity FROM order_items;
```

```
CREATE TABLE
INSERT 0 105
```

"Delete the lines of cancelled orders", the standard way:

```sql
DELETE FROM lab_order_lines
WHERE  order_id IN (SELECT order_id FROM orders WHERE status = 'cancelled')
RETURNING order_item_id, order_id;
```

```
 order_item_id | order_id
---------------+----------
             8 |        4
            27 |       14
            64 |       35
(3 rows)

DELETE 3
```

And with `USING`, a join to the other table:

```sql
DELETE FROM lab_order_lines l
USING  orders o
WHERE  o.order_id = l.order_id AND o.status = 'returned'
RETURNING l.order_item_id, l.order_id;
```

```
 order_item_id | order_id
---------------+----------
            15 |        8
            42 |       23
(2 rows)

DELETE 2
```

The docs call `USING` *"not standard"*, noting that *"in some cases the join style is
easier to write or faster to execute than the sub-select style."* For "delete rows with
no match elsewhere", use `NOT EXISTS` (never `NOT IN` with a nullable column, Day 37).

### Deleting duplicates

A classic interview task. Make some duplicates:

```sql
CREATE TABLE lab_signups (signup_id integer PRIMARY KEY, email text NOT NULL);
INSERT INTO lab_signups VALUES (1, 'ana@x.test'), (2, 'ben@x.test'), (3, 'ana@x.test'), (4, 'cy@x.test'), (5, 'ana@x.test'), (6, 'ben@x.test');
```

```
CREATE TABLE
INSERT 0 6
```

"Keep the earliest signup per email, delete the rest" as a **self-join**:

```sql
DELETE FROM lab_signups a
USING  lab_signups b
WHERE  a.email = b.email AND a.signup_id > b.signup_id
RETURNING a.signup_id, a.email;
```

```
 signup_id |   email
-----------+------------
         3 | ana@x.test
         5 | ana@x.test
         6 | ben@x.test
(3 rows)

DELETE 3
```

Each row `a` is deleted if some row `b` has the same email and a **smaller** ID.
The equivalent with a window function (Day 47):

```sql
DELETE FROM lab_signups
WHERE  signup_id IN (
    SELECT signup_id FROM (
        SELECT signup_id, row_number() OVER (PARTITION BY email ORDER BY signup_id) AS rn
        FROM lab_signups
    ) t WHERE rn > 1
);
```

```
DELETE 0
```

`DELETE 0` this time, because the first statement already removed them. Then add a
`UNIQUE` constraint so they can't come back (that needs `ALTER TABLE`, Day 62).

---

## Part 4 — Moving rows, and the safe-change workflow

### Move: `DELETE … RETURNING` feeding an `INSERT`

"Archive delivered orders from before April 2024":

```sql
CREATE TABLE lab_orders (order_id integer PRIMARY KEY, order_date date NOT NULL, status text NOT NULL);
CREATE TABLE lab_orders_archive (order_id integer PRIMARY KEY, order_date date NOT NULL, status text NOT NULL);
INSERT INTO lab_orders SELECT order_id, order_date, status FROM orders;
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 60
```

```sql
WITH moved AS (
    DELETE FROM lab_orders
    WHERE  order_date < '2024-04-01' AND status = 'delivered'
    RETURNING order_id, order_date, status
)
INSERT INTO lab_orders_archive SELECT * FROM moved;
```

```
INSERT 0 11
```

```sql
SELECT (SELECT count(*) FROM lab_orders) AS live, (SELECT count(*) FROM lab_orders_archive) AS archived;
```

```
 live | archived
------+----------
   49 |       11
(1 row)
```

One statement: the rows leave one table and arrive in the other **atomically**. If the
`INSERT` failed (a duplicate key in the archive, say), the `DELETE` wouldn't happen
either. The two counts add up to the 60 orders you started with.

### The safe-change workflow

Before any `UPDATE` or `DELETE` that touches more than one row:

1. **Write it as a `SELECT` first**, with exactly the `WHERE` you intend, and look at
   the rows.
2. **Count them** and check the number is plausible.
3. **Change `SELECT …` to `UPDATE … SET …`/`DELETE`**, keeping the `WHERE` untouched, and
   add `RETURNING` so you see what changed.
4. **Compare** the command tag's count with step 2.
5. From Day 82: wrap it in `BEGIN … COMMIT`, so step 4's surprise can be undone with
   `ROLLBACK`.

```sql
SELECT count(*) FROM lab_products WHERE stock = 0;
```

```
 count
-------
     4
(1 row)
```

```sql
DELETE FROM lab_products WHERE stock = 0 RETURNING product_id, product_name;
```

```
 product_id |   product_name
------------+------------------
          6 | Old Phone 2020
         16 | Bookshelf
         25 | Webcam HD
          3 | Budget Laptop 15
(4 rows)

DELETE 4
```

The `SELECT` said 4 and the `DELETE` said `DELETE 4`, listing the same four products.
(Product 3 comes back last because Part 1's "no-op" `UPDATE` wrote a new version of its
row at the end of the table, Day 84. `RETURNING` has no order unless you wrap it in a CTE
and sort.)

⚠️ The deadliest edit is the one that
**loses the `WHERE`**: a misplaced semicolon (`DELETE FROM lab_products; WHERE …`) or a
highlighted-and-run fragment in a GUI. psql runs the statement up to the semicolon and
deletes everything.

---

## Part 5 — `TRUNCATE` vs `DELETE`

`TRUNCATE table` empties a table. The docs: it *"has the same effect as an unqualified
`DELETE`"* but *"does not actually scan the tables"*, so it's faster and *"reclaims disk
space immediately"*.

```sql
CREATE TABLE lab_log (log_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, msg text NOT NULL);
INSERT INTO lab_log (msg) SELECT 'line ' || n FROM generate_series(1, 5) AS g(n);
DELETE FROM lab_log;
INSERT INTO lab_log (msg) VALUES ('after delete') RETURNING log_id;
```

```
CREATE TABLE
INSERT 0 5
DELETE 5
 log_id
--------
      6
(1 row)

INSERT 0 1
```

```sql
TRUNCATE lab_log RESTART IDENTITY;
INSERT INTO lab_log (msg) VALUES ('after truncate restart identity') RETURNING log_id;
```

```
TRUNCATE TABLE
 log_id
--------
      1
(1 row)

INSERT 0 1
```

`DELETE` leaves the identity where it was (ID 6), while `TRUNCATE … RESTART IDENTITY`
resets it to 1. Without `RESTART IDENTITY`, `TRUNCATE` keeps it too.

Foreign keys block a plain `TRUNCATE` of a referenced table:

```sql
CREATE TABLE lab_parent (id integer PRIMARY KEY);
CREATE TABLE lab_child (id integer PRIMARY KEY, parent_id integer REFERENCES lab_parent);
INSERT INTO lab_parent VALUES (1);
INSERT INTO lab_child VALUES (1, 1);
TRUNCATE lab_parent;
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 1
INSERT 0 1
ERROR:  cannot truncate a table referenced in a foreign key constraint
DETAIL:  Table "lab_child" references "lab_parent".
HINT:  Truncate table "lab_child" at the same time, or use TRUNCATE ... CASCADE.
```

```sql
TRUNCATE lab_parent CASCADE;
```

```
NOTICE:  truncate cascades to table "lab_child"
TRUNCATE TABLE
```

`CASCADE` emptied `lab_child` too, which is any referencing table, recursively. The docs
warn: *"be very careful when using this option, or else you might lose data you did not
intend to!"*

| | `DELETE` (no `WHERE`) | `TRUNCATE` |
|---|---|---|
| Can target some rows | yes (`WHERE`) | no, all rows |
| Speed on big tables | scans every row | near-instant |
| Space | freed later by `VACUUM` (Day 85) | freed immediately |
| Identity | unchanged | unchanged, or reset with `RESTART IDENTITY` |
| Referenced by foreign keys | checks each row's references | refused unless those tables are truncated too (`CASCADE`) |
| `ON DELETE` triggers (Day 94) | fire | don't fire (`ON TRUNCATE` triggers do) |
| Lock | row locks; others can keep reading and writing | `ACCESS EXCLUSIVE`: blocks everything on the table |
| Concurrent readers' view | normal MVCC | *"not MVCC-safe"*: an older snapshot may suddenly see an empty table |
| Rolled back with a transaction | yes | yes |

Use `TRUNCATE` for staging and scratch tables you empty in full; use `DELETE` for
anything other sessions are using.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | `UPDATE`/`DELETE` without `WHERE` | Every row changed or gone | `SELECT` first; transactions (Day 82) |
| 2 | `UPDATE … FROM` with several source rows per target | One arbitrary row applied, no error | Aggregate the source to one row per target |
| 3 | Assuming `SET a = b, b = a` copies | It swaps: every expression sees the old row | Know the rule; it's standard SQL |
| 4 | Reading the `UPDATE n` count as "rows changed" | Includes rows whose values didn't change | Add `IS DISTINCT FROM` to the `WHERE` |
| 5 | Scalar subquery in `SET` returning no row | Column silently set to `NULL` | `COALESCE`, or `UPDATE … FROM` (unmatched rows untouched) |
| 6 | `DELETE … WHERE x NOT IN (SELECT nullable_col …)` | Deletes nothing | `NOT EXISTS` |
| 7 | Moving rows with two separate statements | A crash in between loses or duplicates rows | One `WITH … DELETE … RETURNING … INSERT` (or a transaction) |
| 8 | `TRUNCATE … CASCADE` | Empties tables you didn't name | List the tables explicitly |
| 9 | `TRUNCATE` on a busy table | Blocks every session; readers may see it empty | `DELETE` (in batches for big tables) |

---

## Interview angles

- **Junior**: "Difference between `DELETE`, `TRUNCATE` and `DROP`?" → `DELETE` removes
  chosen rows (logged per row, triggers fire); `TRUNCATE` empties the table fast
  (no per-row work, resets identity on request); `DROP` removes the table itself.
- **Mid**: "Update a table from another table." → `UPDATE … FROM … WHERE join` in
  PostgreSQL (or a correlated subquery / `MERGE`). Mention the multiple-match trap.
- **Mid**: "Delete duplicate rows, keeping one." → A self-join `DELETE … USING` on the
  duplicate key with `a.id > b.id`, or `row_number() … > 1`. Then add a unique
  constraint.
- **Senior**: "Delete 200 million old rows from a live table." → Not one `DELETE`: it
  holds locks and generates huge write-ahead log and dead rows. Delete in batches (by
  primary-key ranges), let vacuum keep up, or, better, design for it with partitioning
  and drop old partitions (Day 102).
- **Senior**: "Why is `TRUNCATE` 'not MVCC-safe'?" → It doesn't create row versions;
  it swaps in a new empty file. A transaction using an older snapshot then sees an
  empty table instead of the old rows.

### 🏢 Reported in real interviews

- **Amazon, Microsoft** (widely reported): "delete duplicate records from a table".
  Part 3. LeetCode's "Delete Duplicate Emails" (196) is the same task: keep the
  smallest ID per email.
- **Meta, Google** (reported, conceptual): `DELETE` vs `TRUNCATE` vs `DROP`. Part 5's
  table.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| transaction | A group of statements that succeed or fail as one unit — all of them happen, or none do. | — | Day 82 |
| lock | A marker a session places on a row or table so that others can't change it at the same moment. | — | Day 86 |
| MVCC | Multi-Version Concurrency Control: PostgreSQL keeps old row versions so readers and writers don't block each other. | — | Day 84 |
| VACUUM / autovacuum | PostgreSQL’s clean-up process: it reclaims the space left by updated and deleted rows; autovacuum runs it automatically. | `SELECT relname, last_autovacuum FROM pg_stat_user_tables;` | Day 85 |
| trigger | Code the database runs automatically when rows are inserted, updated or deleted. | — | Day 94 |
| write-ahead log (WAL) | The journal where PostgreSQL records every change before applying it, used for crash recovery and replication. Big changes write a lot of it. | `SELECT pg_current_wal_lsn();` (your current position in the log) | Day 100 |
| replica | A second server that continuously replays the primary's WAL to keep a copy of the data. | `SELECT pg_is_in_recovery();` (`f`: you're on a primary) | Day 101 |
| partitioning | Splitting one big table into child tables by a key such as date, so a whole range can be dropped at once. | — | Day 102 |

---

## Practice

> **Available:** everything from Days 1–59, plus `UPDATE` (expressions, row
> assignment, subqueries, `FROM`), `DELETE` (`IN`/`EXISTS`, `USING`), `RETURNING`, the
> move pattern, and `TRUNCATE`.
>
> **Not available:** `ON CONFLICT`, `MERGE`, `ALTER TABLE`, transactions.
>
> Build `lab_` copies first; never change the real tables.

### Section A — Drill (new concept only)

1. Copy `employees` (ID, first name, department, salary) into `lab_staff`. Give everyone in
   Support a 5% raise (rounded to cents), returning their name and new salary.
2. Set Liam's salary and department together with one row assignment, returning the row.
3. Create a two-column table, insert `(1, 'x', 'y')`, and swap the two columns with one
   `UPDATE`.
4. Run an `UPDATE` that sets salary to itself for Sales. What's the count, and why?
5. Add each `lab_staff` member's **manager's** first name into a `manager_name` column of a
   new table, using a correlated subquery in `SET`.
6. Apply a table of salary adjustments to `lab_staff` with `UPDATE … FROM`.
7. Show the multiple-match trap with two adjustments for one person, then fix it by
   aggregating.
8. Delete the `lab_staff` rows of the Warehouse department with `RETURNING`.
9. With `DELETE … USING`, delete the lines of all **pending** orders from a copy of
   `order_items`.
10. Create a table with duplicate emails and delete the duplicates, keeping the lowest ID.
11. Empty a table with `TRUNCATE … RESTART IDENTITY` and show the next ID.
12. Try to `TRUNCATE` a table referenced by a foreign key. Read the error.

### Section B — Combination (with Days 01–59)

13. In a copy of `products`, set every product's price to its category's **average** price,
    with `UPDATE … FROM` and a grouped subquery. Return three rows.
14. In a copy of `orders`, mark every order with no **captured** payment as `'unpaid'`
    (status), using `NOT EXISTS`. How many rows?
15. Move all `cancelled` and `returned` orders from a copy of `orders` into an archive
    table in one statement. Show both counts.
16. In a copy of `customers`, delete customers with no orders and no reviews. Who goes?
17. In a copy of `products`, increase stock by the total quantity ever sold of each product
    (a "restock" for testing), returning the five biggest increases.
18. Use the safe-change workflow on a copy of `reviews`: delete reviews rated 1 or 2.
    Show the `SELECT` count first, then the `DELETE`.

### Section C — Recall (Days 45, 53, 57, 59)

19. (Day 59) Insert two rows into a `lab_` table and return their generated IDs.
20. (Day 57) What happens to `order_items` rows when an `orders` row is deleted in
    `shopdb`, and why? (Read it from the catalog; don't delete.)
21. (Day 53) Why does inserting 3.7 into an `integer` column store 4?
22. (Day 45) Customers whose latest order was worth more than their previous one (any
    method).

### Section D — Challenge

23. You must delete 50 million rows older than 2020 from a 400-million-row live table.
    Describe a safe plan and its trade-offs.
24. Explain why `UPDATE … FROM` with several matches per target is dangerous, and how
    `MERGE` (Day 61) or a correlated subquery protects you.
25. Two scripts must run every night: empty a staging table, and remove expired sessions
    from a busy `sessions` table. Which uses `TRUNCATE` and which `DELETE`? Why?

---

## Solutions

### Section A

**1.**
```sql
CREATE TABLE lab_staff (employee_id integer PRIMARY KEY, first_name text NOT NULL, department text NOT NULL, salary numeric(10,2) NOT NULL);
INSERT INTO lab_staff SELECT employee_id, first_name, department, salary FROM employees;
UPDATE lab_staff SET salary = round(salary * 1.05, 2) WHERE department = 'Support' RETURNING first_name, salary;
```

```
CREATE TABLE
INSERT 0 12
 first_name |  salary
------------+----------
 Aiko       | 79800.00
 Grace      | 46200.00
 Ivan       | 44100.00
(3 rows)

UPDATE 3
```

**2.**
```sql
UPDATE lab_staff SET (salary, department) = (45000, 'Support') WHERE first_name = 'Liam' RETURNING *;
```

```
 employee_id | first_name | department |  salary
-------------+------------+------------+----------
          12 | Liam       | Support    | 45000.00
(1 row)

UPDATE 1
```

**3.**
```sql
CREATE TABLE lab_pair (id int PRIMARY KEY, left_val text, right_val text);
INSERT INTO lab_pair VALUES (1, 'x', 'y');
UPDATE lab_pair SET left_val = right_val, right_val = left_val WHERE id = 1 RETURNING *;
```

```
CREATE TABLE
INSERT 0 1
 id | left_val | right_val
----+----------+-----------
  1 | y        | x
(1 row)

UPDATE 1
```

**4.**
```sql
UPDATE lab_staff SET salary = salary WHERE department = 'Sales';
```

```
UPDATE 4
```

`UPDATE 4` (Liam moved to Support in problem 2). Matched rows count, changed or not.

**5.**
```sql
CREATE TABLE lab_staff_managers (employee_id integer PRIMARY KEY, manager_id integer, manager_name text);
INSERT INTO lab_staff_managers (employee_id, manager_id) SELECT employee_id, manager_id FROM employees;
UPDATE lab_staff_managers s
SET    manager_name = (SELECT e.first_name FROM employees e WHERE e.employee_id = s.manager_id);
SELECT * FROM lab_staff_managers ORDER BY employee_id LIMIT 5;
```

```
CREATE TABLE
INSERT 0 12
UPDATE 12
 employee_id | manager_id | manager_name
-------------+------------+--------------
           1 |          ␀ | ␀
           2 |          1 | Sofia
           3 |          1 | Sofia
           4 |          1 | Sofia
           5 |          2 | Marcus
(5 rows)
```

Sofia (no manager) gets `NULL`: the subquery found no row.

**6.**
```sql
CREATE TABLE lab_adjustments (employee_id integer NOT NULL, amount numeric(10,2) NOT NULL);
INSERT INTO lab_adjustments VALUES (5, 1000), (6, 500);
UPDATE lab_staff s SET salary = s.salary + a.amount
FROM   lab_adjustments a
WHERE  a.employee_id = s.employee_id
RETURNING s.first_name, s.salary;
```

```
CREATE TABLE
INSERT 0 2
 first_name |  salary
------------+----------
 Tom        | 63000.00
 Lucia      | 54500.00
(2 rows)

UPDATE 2
```

**7.**
```sql
INSERT INTO lab_adjustments VALUES (7, 100), (7, 200);
UPDATE lab_staff s SET salary = s.salary + a.amount
FROM   lab_adjustments a
WHERE  a.employee_id = s.employee_id AND s.employee_id = 7
RETURNING s.first_name, s.salary;
```

```
INSERT 0 2
 first_name |  salary
------------+----------
 Omar       | 51100.00
(1 row)

UPDATE 1
```

Omar had 51,000 and two adjustments totalling 300, but only one was applied. The fix,
aggregating first, shown on Grace (46,200 after problem 1's raise) with two adjustments of her own:
```sql
INSERT INTO lab_adjustments VALUES (8, 100), (8, 200);
UPDATE lab_staff s SET salary = s.salary + a.total
FROM   (SELECT employee_id, sum(amount) AS total FROM lab_adjustments WHERE employee_id = 8 GROUP BY employee_id) a
WHERE  a.employee_id = s.employee_id
RETURNING s.first_name, s.salary;
```

```
INSERT 0 2
 first_name |  salary
------------+----------
 Grace      | 46500.00
(1 row)

UPDATE 1
```

46,500: both adjustments applied. (Omar's row is still wrong; in real life you'd repair
it from the source of truth.)

**8.**
```sql
DELETE FROM lab_staff WHERE department = 'Warehouse' RETURNING employee_id, first_name;
```

```
 employee_id | first_name
-------------+------------
           4 | Priya
          10 | Chen
          11 | Fatima
(3 rows)

DELETE 3
```

**9.**
```sql
CREATE TABLE lab_items (order_item_id integer PRIMARY KEY, order_id integer NOT NULL, product_id integer NOT NULL);
INSERT INTO lab_items SELECT order_item_id, order_id, product_id FROM order_items;
DELETE FROM lab_items i USING orders o
WHERE  o.order_id = i.order_id AND o.status = 'pending'
RETURNING i.order_item_id, i.order_id;
```

```
CREATE TABLE
INSERT 0 105
 order_item_id | order_id
---------------+----------
           102 |       58
           103 |       59
           104 |       60
           105 |       60
(4 rows)

DELETE 4
```

**10.**
```sql
CREATE TABLE lab_emails (id integer PRIMARY KEY, email text NOT NULL);
INSERT INTO lab_emails VALUES (1, 'a@x.test'), (2, 'b@x.test'), (3, 'a@x.test'), (4, 'b@x.test'), (5, 'c@x.test');
DELETE FROM lab_emails a USING lab_emails b
WHERE  a.email = b.email AND a.id > b.id
RETURNING a.id, a.email;
```

```
CREATE TABLE
INSERT 0 5
 id |  email
----+----------
  3 | a@x.test
  4 | b@x.test
(2 rows)

DELETE 2
```

**11.**
```sql
CREATE TABLE lab_queue (job_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, payload text NOT NULL);
INSERT INTO lab_queue (payload) VALUES ('a'), ('b'), ('c');
TRUNCATE lab_queue RESTART IDENTITY;
INSERT INTO lab_queue (payload) VALUES ('fresh') RETURNING job_id;
```

```
CREATE TABLE
INSERT 0 3
TRUNCATE TABLE
 job_id
--------
      1
(1 row)

INSERT 0 1
```

**12.**
```sql
CREATE TABLE lab_dept (dept_id integer PRIMARY KEY);
CREATE TABLE lab_dept_member (member_id integer PRIMARY KEY, dept_id integer REFERENCES lab_dept);
TRUNCATE lab_dept;
```

```
CREATE TABLE
CREATE TABLE
ERROR:  cannot truncate a table referenced in a foreign key constraint
DETAIL:  Table "lab_dept_member" references "lab_dept".
HINT:  Truncate table "lab_dept_member" at the same time, or use TRUNCATE ... CASCADE.
```

Even with **no rows** in either table, `TRUNCATE` refuses: it doesn't check rows at all,
only whether a foreign key points at the table.

### Section B

**13.**
```sql
CREATE TABLE lab_prices (product_id integer PRIMARY KEY, category_id integer, price numeric(10,2) NOT NULL);
INSERT INTO lab_prices SELECT product_id, category_id, price FROM products;
WITH changed AS (
    UPDATE lab_prices p SET price = round(c.avg_price, 2)
    FROM   (SELECT category_id, avg(price) AS avg_price FROM products GROUP BY category_id) c
    WHERE  c.category_id = p.category_id
    RETURNING p.product_id, p.category_id, p.price
)
SELECT * FROM changed ORDER BY product_id LIMIT 3;
```

```
CREATE TABLE
INSERT 0 25
 product_id | category_id |  price
------------+-------------+---------
          1 |           3 | 1182.33
          2 |           3 | 1182.33
          3 |           3 | 1182.33
(3 rows)
```

**14.**
```sql
CREATE TABLE lab_order_status (order_id integer PRIMARY KEY, status text NOT NULL);
INSERT INTO lab_order_status SELECT order_id, status FROM orders;
UPDATE lab_order_status s SET status = 'unpaid'
WHERE  NOT EXISTS (SELECT 1 FROM payments p WHERE p.order_id = s.order_id AND p.status = 'captured');
```

```
CREATE TABLE
INSERT 0 60
UPDATE 6
```

The 6 orders without a captured payment: 4, 14, 35 (cancelled) and 58, 59, 60 (pending).
The refunded orders 8 and 23 still have a captured payment, so they keep their status.

**15.**
```sql
CREATE TABLE lab_live_orders (order_id integer PRIMARY KEY, status text NOT NULL);
CREATE TABLE lab_dead_orders (order_id integer PRIMARY KEY, status text NOT NULL);
INSERT INTO lab_live_orders SELECT order_id, status FROM orders;
WITH moved AS (
    DELETE FROM lab_live_orders WHERE status IN ('cancelled', 'returned') RETURNING order_id, status
)
INSERT INTO lab_dead_orders SELECT * FROM moved;
SELECT (SELECT count(*) FROM lab_live_orders) AS live, (SELECT count(*) FROM lab_dead_orders) AS archived;
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 60
INSERT 0 5
 live | archived
------+----------
   55 |        5
(1 row)
```

**16.**
```sql
CREATE TABLE lab_cust (customer_id integer PRIMARY KEY, first_name text NOT NULL, last_name text NOT NULL);
INSERT INTO lab_cust SELECT customer_id, first_name, last_name FROM customers;
DELETE FROM lab_cust c
WHERE  NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id)
  AND  NOT EXISTS (SELECT 1 FROM reviews r WHERE r.customer_id = c.customer_id)
RETURNING first_name, last_name;
```

```
CREATE TABLE
INSERT 0 24
 first_name | last_name
------------+-----------
 Nina       | Petrova
 Daniel     | Kim
 Arjun      | Mehta
 Hannah     | Schmidt
(4 rows)

DELETE 4
```

**17.**
```sql
CREATE TABLE lab_stock (product_id integer PRIMARY KEY, product_name text NOT NULL, stock integer NOT NULL);
INSERT INTO lab_stock SELECT product_id, product_name, stock_quantity FROM products;
WITH restocked AS (
    UPDATE lab_stock s SET stock = s.stock + sold.units
    FROM   (SELECT product_id, sum(quantity) AS units FROM order_items GROUP BY product_id) sold
    WHERE  sold.product_id = s.product_id
    RETURNING s.product_name, sold.units AS added, s.stock
)
SELECT * FROM restocked ORDER BY added DESC, product_name LIMIT 5;
```

```
CREATE TABLE
INSERT 0 25
    product_name     | added | stock
---------------------+-------+-------
 Wireless Mouse      |    13 |   213
 Laptop Stand        |     7 |    67
 Mechanical Keyboard |     7 |    82
 Smart Watch         |     7 |    40
 USB-C Hub           |     7 |   157
(5 rows)
```

`RETURNING` can include columns from the `FROM` source (`sold.units`), and wrapping the
`UPDATE` in a CTE lets you sort and limit what it returned.

**18.**
```sql
CREATE TABLE lab_reviews (review_id integer PRIMARY KEY, rating integer NOT NULL);
INSERT INTO lab_reviews SELECT review_id, rating FROM reviews;
SELECT count(*) FROM lab_reviews WHERE rating <= 2;
```

```
CREATE TABLE
INSERT 0 36
 count
-------
     3
(1 row)
```

```sql
DELETE FROM lab_reviews WHERE rating <= 2 RETURNING review_id, rating;
```

```
 review_id | rating
-----------+--------
         8 |      2
        17 |      2
        28 |      2
(3 rows)

DELETE 3
```

The `SELECT` and the `DELETE` agree, so the change did exactly what was intended.

**Clean up:**
```sql
DROP TABLE lab_products, lab_swap, lab_catalog, lab_shipments, lab_order_lines, lab_signups,
           lab_deliveries, lab_orders, lab_orders_archive, lab_log, lab_child, lab_parent, lab_staff, lab_pair,
           lab_staff_managers, lab_adjustments, lab_items, lab_emails, lab_queue, lab_dept_member,
           lab_dept, lab_prices, lab_order_status, lab_live_orders, lab_dead_orders, lab_cust,
           lab_stock, lab_reviews;
```

```
DROP TABLE
```

### Section C

**19.**
```sql
CREATE TABLE lab_notes (note_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, body text NOT NULL);
INSERT INTO lab_notes (body) VALUES ('one'), ('two') RETURNING note_id;
DROP TABLE lab_notes;
```

```
CREATE TABLE
 note_id
---------
       1
       2
(2 rows)

INSERT 0 2
DROP TABLE
```

**20.**
```sql
SELECT conname, pg_get_constraintdef(oid) FROM pg_constraint WHERE conname = 'order_items_order_id_fkey';
```

```
          conname          |                         pg_get_constraintdef
---------------------------+----------------------------------------------------------------------
 order_items_order_id_fkey | FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE
(1 row)
```

`ON DELETE CASCADE`: deleting an order deletes its lines (Day 57).

**21.** `3.7` is a valid number, so it's converted to the column's type, and casting
`numeric` to `integer` **rounds** (Day 53).

**22.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id),
s AS (
    SELECT o.customer_id, og.goods,
           lag(og.goods) OVER (PARTITION BY o.customer_id ORDER BY o.order_date) AS prev_goods,
           row_number()  OVER (PARTITION BY o.customer_id ORDER BY o.order_date DESC) AS rn_desc
    FROM orders o JOIN og ON og.order_id = o.order_id
)
SELECT c.first_name, c.last_name FROM s JOIN customers c ON c.customer_id = s.customer_id
WHERE s.rn_desc = 1 AND s.goods > s.prev_goods ORDER BY 1;
```

```
 first_name | last_name
------------+-----------
 James      | Wilson
 Laura      | Sanchez
 Michael    | O'Connor
(3 rows)
```

### Section D

**23.** One giant `DELETE` would run for a long time, generate tens of gigabytes of
write-ahead log (Day 100), lock the deleted rows for its whole duration, leave 50 million
dead row versions for vacuum (Day 85), and lag replicas (Day 101). Instead: **batch** it,
deleting, say, 10,000–50,000 rows per statement by primary-key range, in a loop
with short pauses so vacuum and replicas keep up, and monitor as you go. Verify each
batch's count. Better long-term: **partition by date** (Day 102), so expiring old data is
a near-instant `DROP` or `DETACH` of a partition. Trade-offs: batching takes longer
overall but never blocks the application; partitioning needs up-front design.

**24.** With several matching source rows, PostgreSQL applies one of them, chosen by
however the join happened to run, and says nothing. The result is wrong **and**
non-reproducible. A correlated scalar subquery (`SET x = (SELECT …)`) **errors** if it
finds more than one row; `MERGE` (Day 61) raises an error if a target row matches more
than one source row. Both turn silent corruption into a visible failure. The other fix is
to aggregate the source to one row per key first.

**25.** The staging table: `TRUNCATE` (nothing else uses it during the load, so the
exclusive lock is harmless, and it's instant and reclaims space). The sessions table:
`DELETE … WHERE expires_at < now()`, because it's busy. `TRUNCATE` would block every
login while it holds its `ACCESS EXCLUSIVE` lock, couldn't target only expired rows, and
isn't MVCC-safe for concurrent readers.

---

## Day 60 Checklist

- [ ] I can `UPDATE` with expressions, several columns and row assignment
- [ ] I know every `SET` expression sees the old row (the swap works)
- [ ] I can update from other tables with a subquery or `UPDATE … FROM`
- [ ] **I know `UPDATE … FROM` silently applies one of several matches, and I aggregate first**
- [ ] I can delete using other tables (`IN`/`EXISTS`, `USING`) and delete duplicates
- [ ] I can move rows atomically with `WITH … DELETE … RETURNING … INSERT`
- [ ] I follow the safe-change workflow: `SELECT`, count, change, compare
- [ ] I can choose between `TRUNCATE` and `DELETE` and explain the trade-offs

---

## What's next

**Day 61 — Upserts and `MERGE`.** "Insert this, or update it if it's already there"
is one of the most common operations in real systems, and Day 59's `NOT EXISTS` version
breaks under concurrency. Tomorrow: `INSERT … ON CONFLICT DO NOTHING / DO UPDATE`, the
special `EXCLUDED` row, conflict targets, the standard `MERGE` statement, and how to make
writes **idempotent** (safe to repeat).
