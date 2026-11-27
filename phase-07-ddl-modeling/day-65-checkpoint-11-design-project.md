# Day 65 — ✅ Checkpoint 11 + Mini-Project 3: The Help-Desk Schema

> **Phase** 7 · DDL & Data Modeling
> **Level** Intermediate → Advanced
> **Time** 4–5 hours (split across two sittings)
> **Prerequisites** Days 01–64
> **New concepts** None. Part A is the Phase 7 exam; Part B is your third mini-project.
> **Pass mark** 80 / 100 (Part A 60 + Part B 40)

---

## How to take this day

**Part A** is a closed-book checkpoint: 60 problems over the whole of Phase 7: tables and
types, defaults and identity, constraints and keys, foreign keys, `INSERT`, `UPDATE`,
`DELETE`, upserts and `MERGE`, `ALTER TABLE`, normalization and modeling. `\d` and the
PostgreSQL docs are allowed; this file's solutions aren't. Problems that change data use
`lab_ck_` tables; the clean-up at the end of Part A's solutions removes them.

**Part B** is a mini-project. You're the engineer designing the database for a
customer-support **help desk**. Turn the requirements into a model, build it with every
rule enforced by the database, load test data, prove each rule by breaking it, write the
queries the product needs, and run one live migration. You may look back at any earlier
day (that's how real work is done) but not at this day's solutions. A rubric follows the
solutions.

> 💡 Every `timestamptz` output in this file was produced after `SET timezone = 'UTC';`
> (Day 15). Run that first and your outputs will match.

> **Available:** everything from Days 1–64.
>
> **Not available:** `CREATE INDEX`, transactions, views, triggers, exclusion constraints.

---

# Part A — Checkpoint (60 points)

## A1 — Tables, types, defaults, identity (Days 53–54) · 8 problems

1. Create `lab_ck_types (id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, price
   numeric(6,2), label varchar(5))` and insert a price of `1234.567`. What's stored?
2. Insert the label `'abcdef'`. What happens?
3. Is `0.1::float8 + 0.2::float8 = 0.3`? And with `numeric`? Why does it matter for money?
4. Insert a row into `lab_ck_types` with an explicit `id` of 100. Read the error, then make
   it work.
5. A column `created_on date DEFAULT current_date`: what's stored if you insert an explicit
   `NULL` into it?
6. Create a sequence `lab_ck_seq`, call `nextval` twice and `currval` once. Results?
7. Why `timestamptz` rather than `timestamp` for the moment something happened?
8. Why prefer `GENERATED … AS IDENTITY` over `serial`? Two reasons.

## A2 — Constraints, keys, foreign keys (Days 55–57) · 8 problems

9. Show that `CHECK (qty > 0)` accepts a `NULL` quantity. How do you forbid it?
10. Show that a `UNIQUE (email)` column accepts two `NULL`s, and that `UNIQUE NULLS NOT
    DISTINCT` doesn't.
11. Create a table with a composite primary key `(order_id, line_no)` and insert a duplicate.
12. With a default foreign key, try to delete a parent that has a child. Then repeat with
    `ON DELETE CASCADE`.
13. Demonstrate `ON DELETE SET NULL`.
14. Does PostgreSQL create an index for a foreign-key column? Why might you want one?
15. Natural vs surrogate key: one argument for each.
16. List the constraints of `shopdb`'s `reviews` table with their definitions.

## A3 — `INSERT` (Day 59) · 6 problems

17. Create `lab_ck_products (product_id integer PRIMARY KEY, product_name text NOT NULL,
    price numeric(10,2) NOT NULL CHECK (price >= 0))` and copy the 5 cheapest products into
    it in one statement, returning their IDs.
18. Insert three rows in one statement where the second has a negative price. How many
    rows does the table have afterwards, and why?
19. Insert a row with `DEFAULT VALUES` into a table whose every column has a default.
20. Insert one product, returning its ID and its price with 20% VAT.
21. Insert products 1–7 into `lab_ck_products` **only if missing**, with `NOT EXISTS`. What's
    the tag?
22. `COPY … FROM 'file'` vs psql's `\copy … FROM 'file'`: whose file system does each read?

## A4 — `UPDATE`, `DELETE`, `TRUNCATE` (Day 60) · 8 problems

23. Raise every original product's price in `lab_ck_products` by 10%, rounded to cents,
    returning names and new prices.
24. Predict: a row has `a = 1, b = 2`. After `UPDATE t SET a = b, b = a`?
25. Reset `lab_ck_products`' prices from `products` with `UPDATE … FROM`. What's the tag?
26. What goes wrong in `UPDATE … FROM` when the source has two rows for one target row,
    and what's the fix?
27. In a copy of `order_items`, delete the lines of January 2024 orders using `DELETE …
    USING`.
28. Delete duplicate SKUs from a table, keeping the lowest ID.
29. Move all cancelled orders from a copy of `orders` into an archive table in one
    statement, and show both counts.
30. `TRUNCATE` a table that another table references. What happens, and what are your two
    options?

## A5 — Upserts and `MERGE` (Day 61) · 8 problems

31. Write an upsert that **adds** incoming quantities to existing stock.
32. Write an upsert that only applies a price if its `updated_on` is newer.
33. What happens when one `DO UPDATE` statement contains the same key twice? And with
    `DO NOTHING`?
34. Write `ON CONFLICT (qty) DO NOTHING` where `qty` has no unique constraint. Read the
    error.
35. Write a `MERGE` that deletes items whose new quantity is 0, updates the rest, and
    inserts new ones. What's the tag?
36. Why can a `MERGE` fail with a unique violation under concurrency when
    `ON CONFLICT DO UPDATE` wouldn't?
37. Show that skipped `ON CONFLICT` inserts still use identity values.
38. Make "credit 25 to wallet 1, request `r-1`" safe to retry, and run it twice.

## A6 — `ALTER TABLE` and migrations (Day 62) · 8 problems

39. Prove that `ADD COLUMN … DEFAULT 'x'` doesn't rewrite a table.
40. Prove that `integer` → `bigint` does.
41. Convert a `text` column of numbers to `integer`.
42. Add a `CHECK` with `NOT VALID`, then validate it.
43. The four steps to add `NOT NULL` to a big live table without a long blocking scan.
44. Explain the lock queue, and the setting that defuses it.
45. Rename a column used by a running application, with zero downtime: the steps.
46. Which of `now()`, `random()`, `clock_timestamp()` as a new column's default rewrites the
    table, and why?

## A7 — Normalization (Day 63) · 8 problems

R(A, B, C, D, E) has the FDs A → B, BC → D, D → E. Use it for 47–50.

47. Compute `{A, C}⁺`.
48. Find all candidate keys.
49. What's the highest normal form R is in? Why not higher?
50. Give a BCNF decomposition. Is it dependency-preserving?
51. R(A, B, C) with AB → C and C → A: candidate keys, and is it in 3NF? BCNF?
52. Define 2NF, 3NF (formally) and BCNF in one sentence each.
53. State the lossless-join test and apply it to R(A, B, C), A → B, split into (A, B) and
    (B, C).
54. Does `supplier_id → category_id` hold in `shopdb`'s `products`? Write the check.
    Should a schema rely on it?

## A8 — Modeling and schemas (Day 64) · 6 problems

55. Some users are also sellers, with extra seller-only facts. How do you map that?
56. A gym has rooms; a class session is held in one room **of the session's gym**. Write
    the tables so the database rejects a session in another gym's room.
57. Snapshot or denormalization: (a) `order_items.unit_price`; (b) `products.review_count`;
    (c) the shipping address on a shipped order; (d) `orders.customer_email`.
58. Write the "price as of date" query for a history table with half-open
    `[valid_from, valid_to)` periods (`valid_to NULL` = current).
59. A reconciliation query compares `stored_total numeric(12,2)` with `sum(qty * price *
    (1 - discount))` and reports drift on rows that are actually fine. Why, and the fix?
60. Create a schema `lab_ck_s` with a table named `products`, show that `search_path` can
    make an unqualified `products` mean it, then drop the schema.

---

# Part B — Mini-Project 3: The Help-Desk Schema (40 points)

## The requirements

> A software company runs customer support through a help desk.
>
> 1. **Organizations** are customer companies, each on a support **plan**: `basic` or
>    `premium`. Organization names are unique.
> 2. **Requesters** are people at an organization who ask for help. Each belongs to exactly
>    one organization. Emails are unique and stored in lowercase.
> 3. **Agents** are support staff (unique lowercase email, name, active or not). Agents work
>    in **teams** (e.g. Billing, Technical); an agent can be in several teams.
> 4. A **ticket** is raised by one requester, routed to one team, and may be assigned to one
>    agent, who **must be a member of the ticket's team**. It has a non-blank subject, a
>    priority (`low`, `normal`, `high`, `urgent`; default `normal`) and a status (`new`,
>    `open`, `pending`, `solved`, `closed`; default `new`). Only a `new` ticket may be
>    unassigned.
> 5. A ticket has a `solved_at` time **exactly when** it's solved or closed, and it can't be
>    solved before it was created.
> 6. **Comments** belong to a ticket and are written by **either** an agent **or** a
>    requester, never both or neither. A requester may only comment on **their own**
>    tickets. Comments are public or internal; **only agents** write internal comments.
> 7. Every status change is recorded in a **history** (ticket, time, from, to, which agent),
>    with the creation recorded as a change from nothing to `new`. A change must actually
>    change the status.
> 8. Tickets can carry **tags** (unique lowercase names).
> 9. After a ticket is solved the requester may give **one** satisfaction rating (`good` or
>    `bad`) with an optional remark.
> 10. **First-response targets** (in minutes) depend on the organization's plan and the
>     ticket's priority. Example: premium + urgent = 15 minutes. A ticket's first response
>     is its first **public agent** comment.

## Deliverables

| # | Deliverable | Points |
|---|---|---|
| B1 | The model: entities, relationships with cardinality, and which rule (1–10) each constraint enforces. Note any rule keys **can't** enforce | 8 |
| B2 | The DDL, in a schema named `lab_desk`, with every enforceable rule as a constraint | 10 |
| B3 | Test data: 3 organizations, 4 requesters, 4 agents in 2 teams, 8 SLA targets, 7 tickets in every status, comments, history, tags, 2 ratings | 4 |
| B4 | Break it: one failing statement per rule you enforced, each with the error you expect | 6 |
| B5 | The product's queries (below) | 8 |
| B6 | A live migration (below) | 4 |

**B5 queries.** Use `2025-03-10 12:00 UTC` as "now".

1. **Open queue:** for every team × priority (urgent first), the number of tickets in `new`,
   `open` or `pending`, **including zeros**.
2. **SLA breaches:** tickets whose first response came later than their target, or that have
   had no response and are already past it, with plan, priority, target and minutes waited.
3. **Agent workload:** every agent, with tickets they're working on (`open`/`pending`),
   tickets solved, and their teams as one comma-separated list.
4. **Resolution time:** per priority, solved tickets, average and maximum hours from
   creation to solution.
5. **Ticket timeline:** for ticket 1, its status changes and comments merged into one
   timeline, oldest first.
6. **Satisfaction by team:** ratings received and % good, every team included.

**B6 migration.** Product renames the status `pending` to `waiting_on_customer`. Change the
schema and data with expand–contract steps so that the old and new application versions can
both run during the deploy, every step uses `lock_timeout`, and no step needs a long blocking
scan. At the end, `pending` must be rejected.

---

## Solutions — Part A

### A1

**1.**
```sql
CREATE TABLE lab_ck_types (id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, price numeric(6,2), label varchar(5));
INSERT INTO lab_ck_types (price, label) VALUES (1234.567, 'ok') RETURNING *;
```

```
CREATE TABLE
 id |  price  | label
----+---------+-------
  1 | 1234.57 | ok
(1 row)

INSERT 0 1
```

Rounded to the column's scale: **1234.57**.

**2.**
```sql
INSERT INTO lab_ck_types (price, label) VALUES (1, 'abcdef');
```

```
ERROR:  value too long for type character varying(5)
```

`varchar(n)` rejects longer values; it doesn't truncate (Day 53).

**3.**
```sql
SELECT 0.1::float8 + 0.2::float8 = 0.3::float8 AS float_equal, 0.1::numeric + 0.2::numeric = 0.3 AS numeric_equal;
```

```
 float_equal | numeric_equal
-------------+---------------
 f           | t
(1 row)
```

Floating point stores binary approximations, so sums drift; `numeric` is exact decimal.
Money must add up to the cent: use `numeric`.

**4.**
```sql
INSERT INTO lab_ck_types (id, price) VALUES (100, 1);
```

```
ERROR:  cannot insert a non-DEFAULT value into column "id"
DETAIL:  Column "id" is an identity column defined as GENERATED ALWAYS.
HINT:  Use OVERRIDING SYSTEM VALUE to override.
```

```sql
INSERT INTO lab_ck_types (id, price) OVERRIDING SYSTEM VALUE VALUES (100, 1) RETURNING id;
```

```
 id
-----
 100
(1 row)

INSERT 0 1
```

**5.** `NULL`. A default applies only when the column is **omitted** (or written as
`DEFAULT`); an explicit `NULL` is a value (Day 54).

**6.**
```sql
CREATE SEQUENCE lab_ck_seq;
SELECT nextval('lab_ck_seq') AS first, nextval('lab_ck_seq') AS second, currval('lab_ck_seq') AS current;
DROP SEQUENCE lab_ck_seq;
```

```
CREATE SEQUENCE
 first | second | current
-------+--------+---------
     1 |      2 |       2
(1 row)

DROP SEQUENCE
```

**7.** `timestamptz` stores an absolute instant (internally UTC) and displays it in the
session's time zone, so events from different zones compare and sort correctly.
`timestamp` is a wall-clock reading with no zone: "09:00" in Berlin and in Delhi look
identical (Day 15).

**8.** Identity is SQL-standard; `GENERATED ALWAYS` blocks accidental manual IDs; the
sequence is owned by the column, so it's handled cleanly by copies and drops; permissions
on the sequence come with the table (Day 54).

### A2

**9.**
```sql
CREATE TABLE lab_ck_lines (line_id integer PRIMARY KEY, qty integer CHECK (qty > 0));
INSERT INTO lab_ck_lines VALUES (1, NULL) RETURNING *;
```

```
CREATE TABLE
 line_id | qty
---------+-----
       1 |   ␀
(1 row)

INSERT 0 1
```

`NULL > 0` is unknown, and a `CHECK` rejects only **false**. Add `NOT NULL` (Day 55).

**10.**
```sql
CREATE TABLE lab_ck_u1 (email text UNIQUE);
CREATE TABLE lab_ck_u2 (email text UNIQUE NULLS NOT DISTINCT);
INSERT INTO lab_ck_u1 VALUES (NULL), (NULL);
INSERT INTO lab_ck_u2 VALUES (NULL), (NULL);
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 2
ERROR:  duplicate key value violates unique constraint "lab_ck_u2_email_key"
DETAIL:  Key (email)=(null) already exists.
```

**11.**
```sql
CREATE TABLE lab_ck_order_lines (order_id integer, line_no integer, sku text NOT NULL, PRIMARY KEY (order_id, line_no));
INSERT INTO lab_ck_order_lines VALUES (1, 1, 'A'), (1, 2, 'B');
INSERT INTO lab_ck_order_lines VALUES (1, 2, 'C');
```

```
CREATE TABLE
INSERT 0 2
ERROR:  duplicate key value violates unique constraint "lab_ck_order_lines_pkey"
DETAIL:  Key (order_id, line_no)=(1, 2) already exists.
```

**12.**
```sql
CREATE TABLE lab_ck_parent (id integer PRIMARY KEY);
CREATE TABLE lab_ck_child (id integer PRIMARY KEY, parent_id integer REFERENCES lab_ck_parent);
INSERT INTO lab_ck_parent VALUES (1);
INSERT INTO lab_ck_child VALUES (10, 1);
DELETE FROM lab_ck_parent WHERE id = 1;
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 1
INSERT 0 1
ERROR:  update or delete on table "lab_ck_parent" violates foreign key constraint "lab_ck_child_parent_id_fkey" on table "lab_ck_child"
DETAIL:  Key (id)=(1) is still referenced from table "lab_ck_child".
```

```sql
CREATE TABLE lab_ck_child2 (id integer PRIMARY KEY, parent_id integer REFERENCES lab_ck_parent ON DELETE CASCADE);
INSERT INTO lab_ck_parent VALUES (2);
INSERT INTO lab_ck_child2 VALUES (20, 2);
DELETE FROM lab_ck_parent WHERE id = 2;
SELECT count(*) AS children_left FROM lab_ck_child2;
```

```
CREATE TABLE
INSERT 0 1
INSERT 0 1
DELETE 1
 children_left
---------------
             0
(1 row)
```

**13.**
```sql
CREATE TABLE lab_ck_child3 (id integer PRIMARY KEY, parent_id integer REFERENCES lab_ck_parent ON DELETE SET NULL);
INSERT INTO lab_ck_parent VALUES (3);
INSERT INTO lab_ck_child3 VALUES (30, 3);
DELETE FROM lab_ck_parent WHERE id = 3;
SELECT * FROM lab_ck_child3;
```

```
CREATE TABLE
INSERT 0 1
INSERT 0 1
DELETE 1
 id | parent_id
----+-----------
 30 |         ␀
(1 row)
```

**14.** No. PostgreSQL indexes the **referenced** side (it must be a primary key or unique),
not the referencing column. Without an index on the child's column, every parent delete
or key update scans the child table, and joins from parent to children can't use an
index (Day 57; indexes on Day 74).

**15.** Natural (e.g. `email`): meaningful and directly prevents real-world duplicates.
Surrogate (identity): never changes, compact, and keeps foreign keys stable when the
real-world value changes (Day 56).

**16.**
```sql
SELECT conname, pg_get_constraintdef(oid) AS definition FROM pg_constraint
WHERE  conrelid = 'reviews'::regclass ORDER BY conname;
```

```
              conname               |                                 definition
------------------------------------+----------------------------------------------------------------------------
 reviews_customer_id_fkey           | FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
 reviews_pkey                       | PRIMARY KEY (review_id)
 reviews_product_id_customer_id_key | UNIQUE (product_id, customer_id)
 reviews_product_id_fkey            | FOREIGN KEY (product_id) REFERENCES products(product_id) ON DELETE CASCADE
 reviews_rating_check               | CHECK (((rating >= 1) AND (rating <= 5)))
(5 rows)
```

### A3

**17.**
```sql
CREATE TABLE lab_ck_products (product_id integer PRIMARY KEY, product_name text NOT NULL, price numeric(10,2) NOT NULL CHECK (price >= 0));
INSERT INTO lab_ck_products SELECT product_id, product_name, price FROM products ORDER BY price, product_id LIMIT 5 RETURNING product_id;
```

```
CREATE TABLE
 product_id
------------
          7
         19
         17
         10
         18
(5 rows)

INSERT 0 5
```

**18.**
```sql
INSERT INTO lab_ck_products VALUES (100, 'A', 1), (101, 'B', -1), (102, 'C', 2);
```

```
ERROR:  new row for relation "lab_ck_products" violates check constraint "lab_ck_products_price_check"
DETAIL:  Failing row contains (101, B, -1.00).
```

```sql
SELECT count(*) FROM lab_ck_products;
```

```
 count
-------
     5
(1 row)
```

Still 5: a statement is atomic, so one bad row rejects all three (Day 59).

**19.**
```sql
CREATE TABLE lab_ck_events (event_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
                            happened_on date NOT NULL DEFAULT '2025-01-01', note text NOT NULL DEFAULT 'none');
INSERT INTO lab_ck_events DEFAULT VALUES RETURNING *;
```

```
CREATE TABLE
 event_id | happened_on | note
----------+-------------+------
        1 | 2025-01-01  | none
(1 row)

INSERT 0 1
```

**20.**
```sql
INSERT INTO lab_ck_products VALUES (200, 'Desk Lamp', 25.00)
RETURNING product_id, price, round(price * 1.2, 2) AS price_with_vat;
```

```
 product_id | price | price_with_vat
------------+-------+----------------
        200 | 25.00 |          30.00
(1 row)

INSERT 0 1
```

**21.**
```sql
INSERT INTO lab_ck_products
SELECT p.product_id, p.product_name, p.price FROM products p
WHERE  p.product_id <= 7
  AND  NOT EXISTS (SELECT 1 FROM lab_ck_products c WHERE c.product_id = p.product_id);
```

```
INSERT 0 6
```

**22.** `COPY … FROM 'file'` runs in the **server** and reads the server machine's file system
(and needs special privileges). `\copy` is a psql command that reads the file on **your**
machine and streams it to the server (Day 59).

### A4

**23.**
```sql
UPDATE lab_ck_products SET price = round(price * 1.10, 2) WHERE product_id <= 25 RETURNING product_name, price;
```

```
       product_name        |  price
---------------------------+---------
 Wireless Mouse            |   32.99
 SQL Performance Explained |   38.45
 Clean Code                |   43.45
 Laptop Stand              |   43.99
 The Pragmatic Programmer  |   49.50
 Laptop Pro 14             | 2088.90
 Laptop Air 13             | 1208.90
 Budget Laptop 15          |  603.90
 Smartphone X              | 1098.90
 Smartphone Mini           |  768.90
 Old Phone 2020            |  328.90
(11 rows)

UPDATE 11
```

**24.** `a = 2, b = 1`: every right-hand side uses the row's **old** values (Day 60).

**25.**
```sql
UPDATE lab_ck_products c SET price = p.price FROM products p WHERE p.product_id = c.product_id;
```

```
UPDATE 11
```

Only the rows that matched a product: Desk Lamp (200) has no source row and is untouched.

**26.** Only **one** of the matching rows is applied, unpredictably, with no error. Fix:
aggregate the source to one row per target first (or use a correlated subquery or
`MERGE`, which raise errors instead).

**27.**
```sql
CREATE TABLE lab_ck_items (order_item_id integer PRIMARY KEY, order_id integer NOT NULL);
INSERT INTO lab_ck_items SELECT order_item_id, order_id FROM order_items;
DELETE FROM lab_ck_items i USING orders o
WHERE  o.order_id = i.order_id AND o.order_date >= '2024-01-01' AND o.order_date < '2024-02-01';
```

```
CREATE TABLE
INSERT 0 105
DELETE 8
```

**28.**
```sql
CREATE TABLE lab_ck_dupes (id integer PRIMARY KEY, sku text NOT NULL);
INSERT INTO lab_ck_dupes VALUES (1, 'a'), (2, 'b'), (3, 'a'), (4, 'a'), (5, 'b');
DELETE FROM lab_ck_dupes x USING lab_ck_dupes y WHERE x.sku = y.sku AND x.id > y.id RETURNING x.id;
```

```
CREATE TABLE
INSERT 0 5
 id
----
  3
  4
  5
(3 rows)

DELETE 3
```

**29.**
```sql
CREATE TABLE lab_ck_orders (order_id integer PRIMARY KEY, status text NOT NULL);
CREATE TABLE lab_ck_orders_archive (order_id integer PRIMARY KEY, status text NOT NULL);
INSERT INTO lab_ck_orders SELECT order_id, status FROM orders;
WITH moved AS (DELETE FROM lab_ck_orders WHERE status = 'cancelled' RETURNING order_id, status)
INSERT INTO lab_ck_orders_archive SELECT * FROM moved;
SELECT (SELECT count(*) FROM lab_ck_orders) AS live, (SELECT count(*) FROM lab_ck_orders_archive) AS archived;
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 60
INSERT 0 3
 live | archived
------+----------
   57 |        3
(1 row)
```

**30.**
```sql
TRUNCATE lab_ck_parent;
```

```
ERROR:  cannot truncate a table referenced in a foreign key constraint
DETAIL:  Table "lab_ck_child" references "lab_ck_parent".
HINT:  Truncate table "lab_ck_child" at the same time, or use TRUNCATE ... CASCADE.
```

Either truncate the referencing tables in the same statement
(`TRUNCATE lab_ck_parent, lab_ck_child, …`), or use `TRUNCATE … CASCADE`, which empties
every referencing table (carefully: it removes data you didn't name).

### A5

**31.**
```sql
CREATE TABLE lab_ck_stock (sku text PRIMARY KEY, qty integer NOT NULL);
INSERT INTO lab_ck_stock VALUES ('A', 5);
INSERT INTO lab_ck_stock VALUES ('A', 3), ('B', 2)
ON CONFLICT (sku) DO UPDATE SET qty = lab_ck_stock.qty + EXCLUDED.qty;
SELECT * FROM lab_ck_stock ORDER BY sku;
```

```
CREATE TABLE
INSERT 0 1
INSERT 0 2
 sku | qty
-----+-----
 A   |   8
 B   |   2
(2 rows)
```

**32.**
```sql
CREATE TABLE lab_ck_prices (sku text PRIMARY KEY, price numeric(10,2) NOT NULL, updated_on date NOT NULL);
INSERT INTO lab_ck_prices VALUES ('A', 10, '2025-02-01');
INSERT INTO lab_ck_prices AS p VALUES ('A', 9, '2025-01-15')
ON CONFLICT (sku) DO UPDATE SET price = EXCLUDED.price, updated_on = EXCLUDED.updated_on
WHERE EXCLUDED.updated_on > p.updated_on
RETURNING *;
```

```
CREATE TABLE
INSERT 0 1
 sku | price | updated_on
-----+-------+------------
(0 rows)

INSERT 0 0
```

Nothing returned and `INSERT 0 0`: the stored price is newer.

**33.**
```sql
INSERT INTO lab_ck_stock VALUES ('C', 1), ('C', 2) ON CONFLICT (sku) DO UPDATE SET qty = EXCLUDED.qty;
```

```
ERROR:  ON CONFLICT DO UPDATE command cannot affect row a second time
HINT:  Ensure that no rows proposed for insertion within the same command have duplicate constrained values.
```

```sql
INSERT INTO lab_ck_stock VALUES ('C', 1), ('C', 2) ON CONFLICT (sku) DO NOTHING RETURNING *;
```

```
 sku | qty
-----+-----
 C   |   1
(1 row)

INSERT 0 1
```

`DO UPDATE` refuses to change a row twice; `DO NOTHING` inserts the first and skips the
second.

**34.**
```sql
INSERT INTO lab_ck_stock VALUES ('D', 1) ON CONFLICT (qty) DO NOTHING;
```

```
ERROR:  there is no unique or exclusion constraint matching the ON CONFLICT specification
```

**35.**
```sql
MERGE INTO lab_ck_stock t
USING (VALUES ('A', 0), ('B', 7), ('E', 4)) AS s(sku, qty) ON t.sku = s.sku
WHEN MATCHED AND s.qty = 0 THEN DELETE
WHEN MATCHED THEN UPDATE SET qty = s.qty
WHEN NOT MATCHED THEN INSERT VALUES (s.sku, s.qty);
SELECT * FROM lab_ck_stock ORDER BY sku;
```

```
MERGE 3
 sku | qty
-----+-----
 B   |   7
 C   |   1
 E   |   4
(3 rows)
```

`MERGE 3`: A deleted, B updated, E inserted; C wasn't in the source.

**36.** `MERGE` decides "matched or not" from its own snapshot; if another session inserts
the same key meanwhile, its `INSERT` hits the unique constraint and fails. `ON CONFLICT
DO UPDATE` is built on the constraint itself and guarantees insert-or-update, waiting for
the other session instead of failing (Day 61).

**37.**
```sql
CREATE TABLE lab_ck_tags (tag_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text NOT NULL UNIQUE);
INSERT INTO lab_ck_tags (name) VALUES ('x');
INSERT INTO lab_ck_tags (name) VALUES ('x') ON CONFLICT (name) DO NOTHING;
INSERT INTO lab_ck_tags (name) VALUES ('x') ON CONFLICT (name) DO NOTHING;
INSERT INTO lab_ck_tags (name) VALUES ('y') RETURNING tag_id;
```

```
CREATE TABLE
INSERT 0 1
INSERT 0 0
INSERT 0 0
 tag_id
--------
      4
(1 row)

INSERT 0 1
```

**38.**
```sql
CREATE TABLE lab_ck_wallet (wallet_id integer PRIMARY KEY, balance numeric(10,2) NOT NULL);
CREATE TABLE lab_ck_requests (request_id text PRIMARY KEY);
INSERT INTO lab_ck_wallet VALUES (1, 100);
WITH first_time AS (INSERT INTO lab_ck_requests VALUES ('r-1') ON CONFLICT DO NOTHING RETURNING request_id)
UPDATE lab_ck_wallet SET balance = balance + 25 WHERE wallet_id = 1 AND EXISTS (SELECT 1 FROM first_time);
WITH first_time AS (INSERT INTO lab_ck_requests VALUES ('r-1') ON CONFLICT DO NOTHING RETURNING request_id)
UPDATE lab_ck_wallet SET balance = balance + 25 WHERE wallet_id = 1 AND EXISTS (SELECT 1 FROM first_time);
SELECT * FROM lab_ck_wallet;
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 1
UPDATE 1
UPDATE 0
 wallet_id | balance
-----------+---------
         1 |  125.00
(1 row)
```

### A6

**39.**
```sql
CREATE TABLE lab_ck_wide (id integer PRIMARY KEY, n integer NOT NULL);
INSERT INTO lab_ck_wide SELECT g, g FROM generate_series(1, 1000) AS g(g);
CREATE TABLE lab_ck_files (step_no integer GENERATED ALWAYS AS IDENTITY, step text, filenode oid);
INSERT INTO lab_ck_files (step, filenode) VALUES ('start', pg_relation_filenode('lab_ck_wide'));
ALTER TABLE lab_ck_wide ADD COLUMN flag text NOT NULL DEFAULT 'x';
INSERT INTO lab_ck_files (step, filenode) VALUES ('add column default x', pg_relation_filenode('lab_ck_wide'));
SELECT count(DISTINCT filenode) AS files FROM lab_ck_files;
```

```
CREATE TABLE
INSERT 0 1000
CREATE TABLE
INSERT 0 1
ALTER TABLE
INSERT 0 1
 files
-------
     1
(1 row)
```

One file: the constant default is stored once in the catalog.

**40.**
```sql
ALTER TABLE lab_ck_wide ALTER COLUMN n TYPE bigint;
INSERT INTO lab_ck_files (step, filenode) VALUES ('integer -> bigint', pg_relation_filenode('lab_ck_wide'));
SELECT step, filenode <> lag(filenode) OVER (ORDER BY step_no) AS rewritten FROM lab_ck_files ORDER BY step_no;
```

```
ALTER TABLE
INSERT 0 1
         step         | rewritten
----------------------+-----------
 start                | ␀
 add column default x | f
 integer -> bigint    | t
(3 rows)
```

**41.**
```sql
CREATE TABLE lab_ck_txt (id integer PRIMARY KEY, code text NOT NULL);
INSERT INTO lab_ck_txt VALUES (1, '10'), (2, '20');
ALTER TABLE lab_ck_txt ALTER COLUMN code TYPE integer USING code::integer;
SELECT id, code, pg_typeof(code) FROM lab_ck_txt ORDER BY id;
```

```
CREATE TABLE
INSERT 0 2
ALTER TABLE
 id | code | pg_typeof
----+------+-----------
  1 |   10 | integer
  2 |   20 | integer
(2 rows)
```

**42.**
```sql
ALTER TABLE lab_ck_wide ADD CONSTRAINT lab_ck_wide_n_pos CHECK (n > 0) NOT VALID;
ALTER TABLE lab_ck_wide VALIDATE CONSTRAINT lab_ck_wide_n_pos;
SELECT conname, convalidated FROM pg_constraint WHERE conname = 'lab_ck_wide_n_pos';
```

```
ALTER TABLE
ALTER TABLE
      conname      | convalidated
-------------------+--------------
 lab_ck_wide_n_pos | t
(1 row)
```

**43.** (1) `ADD CONSTRAINT c CHECK (col IS NOT NULL) NOT VALID` (instant); (2) `VALIDATE
CONSTRAINT c` (scans, but with a lock that allows reads and writes); (3) `ALTER COLUMN col
SET NOT NULL` (the valid check proves it, so no scan); (4) `DROP CONSTRAINT c`. Backfill
any `NULL`s before step 2 (Day 62).

**44.** An `ALTER` needing `ACCESS EXCLUSIVE` waits behind a long-running query, and every
later query on the table queues behind the `ALTER`, so the table freezes. `SET lock_timeout
= '2s'` makes the `ALTER` give up quickly, which releases the queue; retry later.

**45.** Expand: add the new column. Dual-write: deploy code writing both. Backfill in batches.
Switch reads to the new column. Contract: stop writing the old one, then drop it (Day 62).

**46.** Only `random()` and `clock_timestamp()`: they're **volatile**, so each existing row
needs its own value and the table is rewritten. `now()` is **stable** (one value for the
statement), stored once in the catalog.

### A7

**47.** {A, C}; A → B adds B; BC → D adds D; D → E adds E: **{A, B, C, D, E}**.

**48.** A and C never appear on a right side, so they're in every key; `{A, C}⁺` is
everything. **{A, C}** is the only candidate key.

**49.** **1NF.** Not 2NF: A → B makes the non-prime B depend on **part** of the key.

**50.** Split on A → B: (A, B) and (A, C, D, E). In the second, D → E violates (D isn't a
key): (D, E) and (A, C, D). Result: **(A, B), (D, E), (A, C, D)**, all BCNF. Dependency
preservation: the tables enforce A → B, D → E and AC → D; from those, `{B, C}⁺` = {B, C},
so **BC → D is lost**. Not dependency-preserving.

**51.** B never appears on a right side. `{A, B}⁺` = {A, B, C} and `{B, C}⁺` = {B, C, A}: keys
**AB** and **BC**. Every attribute is prime, so it's in **3NF**; C → A has a non-superkey
determinant, so **not BCNF** (the tutor/subject pattern from Day 63).

**52.** 2NF: no non-prime attribute depends on a proper subset of a candidate key. 3NF:
for every non-trivial X → A, X is a superkey or A is prime. BCNF: for every non-trivial
X → Y, X is a superkey.

**53.** A split into R1 and R2 is lossless iff R1 ∩ R2 → R1 or R1 ∩ R2 → R2. Here the shared
B determines neither (A, B) nor (B, C) (there's no FD from B), so it's **lossy** in general.
(Splitting into (A, B) and (A, C) would be lossless.)

**54.**
```sql
SELECT supplier_id, count(DISTINCT category_id) AS categories
FROM   products WHERE supplier_id IS NOT NULL
GROUP  BY supplier_id HAVING count(DISTINCT category_id) > 1 ORDER BY supplier_id;
```

```
 supplier_id | categories
-------------+------------
           1 |          2
           2 |          3
           6 |          2
(3 rows)
```

Suppliers supply several categories, so the FD doesn't hold. Even where the data agrees,
the schema should rely only on business rules, never on what today's rows happen to show.

### A8

**55.** A `sellers` table whose primary key `user_id` is also a foreign key to `users`: an
optional 1:1 extension holding the seller-only columns (Day 64).

**56.**
```sql
-- norun
CREATE TABLE gyms (gym_id integer PRIMARY KEY);
CREATE TABLE rooms (
    room_id integer PRIMARY KEY,
    gym_id  integer NOT NULL REFERENCES gyms,
    UNIQUE (gym_id, room_id)
);
CREATE TABLE sessions (
    session_id integer PRIMARY KEY,
    gym_id     integer NOT NULL REFERENCES gyms,
    room_id    integer NOT NULL,
    starts_at  timestamptz NOT NULL,
    FOREIGN KEY (gym_id, room_id) REFERENCES rooms (gym_id, room_id)
);
```
The composite foreign key makes `(gym_id, room_id)` a pair that must exist in `rooms`.

**57.** (a) snapshot; (b) denormalization (derivable); (c) snapshot (the address it actually
shipped to); (d) denormalization (a copy of the customer's email that should follow
changes).

**58.**
```sql
-- norun
SELECT price FROM prices
WHERE  item_id = $1 AND valid_from <= $2 AND (valid_to IS NULL OR $2 < valid_to);
```

**59.** The stored total was rounded to 2 decimals when written; the exact sum can have
more (discounts), so they differ by fractions of a cent. Compare at the stored precision:
`stored_total <> round(sum(…), 2)` (Day 64).

**60.**
```sql
CREATE SCHEMA lab_ck_s;
CREATE TABLE lab_ck_s.products (note text);
INSERT INTO lab_ck_s.products VALUES ('the lab_ck_s one');
SET search_path = lab_ck_s, public;
SELECT * FROM products;
RESET search_path;
SELECT count(*) AS public_products FROM products;
DROP SCHEMA lab_ck_s CASCADE;
```

```
NOTICE:  drop cascades to table lab_ck_s.products
CREATE SCHEMA
CREATE TABLE
INSERT 0 1
SET
       note
------------------
 the lab_ck_s one
(1 row)

RESET
 public_products
-----------------
              25
(1 row)

DROP SCHEMA
```

**Clean up Part A:**
```sql
DROP TABLE lab_ck_types, lab_ck_lines, lab_ck_u1, lab_ck_u2, lab_ck_order_lines, lab_ck_child,
           lab_ck_child2, lab_ck_child3, lab_ck_parent, lab_ck_products, lab_ck_events, lab_ck_items,
           lab_ck_dupes, lab_ck_orders, lab_ck_orders_archive, lab_ck_stock, lab_ck_prices, lab_ck_tags,
           lab_ck_wallet, lab_ck_requests, lab_ck_wide, lab_ck_files, lab_ck_txt;
```

```
DROP TABLE
```

---

## Solutions — Part B

Your design may differ and still be right. What matters is that every rule you can enforce
**is** enforced, and that you can say which rules you couldn't enforce and why.

### B1 — The model

```
organizations 1 ──── 0..N requesters
requesters    1 ──── 0..N tickets
teams         M ──── N agents        via team_members
teams         1 ──── 0..N tickets
team_members  1 ──── 0..N tickets    (the assignee: a (team, agent) pair, optional)
tickets       1 ──── 0..N comments   (author: an agent XOR the ticket's requester)
tickets       1 ──── 1..N ticket_events (status history)
tickets       M ──── N tags          via ticket_tags
tickets       1 ──── 0..1 satisfaction
sla_targets   keyed by (plan, priority): looked up, not referenced
```

| Rule | Enforced by |
|---|---|
| 1 | `organizations.name UNIQUE`, `plan CHECK` |
| 2 | `requesters.org_id NOT NULL REFERENCES`, `email UNIQUE`, `CHECK (email = lower(email))` |
| 3 | `agents.email` as above; `team_members` M:N with composite primary key |
| 4 | foreign key **`(team_id, assignee_id) → team_members (team_id, agent_id)`**; `CHECK`s on subject, priority, status; `CHECK (status = 'new' OR assignee_id IS NOT NULL)` |
| 5 | `CHECK ((status IN ('solved', 'closed')) = (solved_at IS NOT NULL))`, `CHECK (solved_at >= created_at)` |
| 6 | `CHECK ((author_agent_id IS NULL) <> (author_requester_id IS NULL))`; foreign key **`(ticket_id, author_requester_id) → tickets (ticket_id, requester_id)`**; `CHECK (is_public OR author_agent_id IS NOT NULL)` |
| 7 | `ticket_events` with primary key `(ticket_id, changed_at)`, status `CHECK`s, `CHECK (from_status IS DISTINCT FROM to_status)` |
| 8 | `tags.name UNIQUE` + lowercase `CHECK`; `ticket_tags` junction |
| 9 | `satisfaction.ticket_id` is the primary key (one per ticket), rating `CHECK` |
| 10 | `sla_targets` primary key `(plan, priority)` |

**Not enforceable with keys and `CHECK`s** (they need triggers, Day 94, or application
logic): that a rating exists only for solved tickets (a rule about another table's
current state); that the history's latest `to_status` equals the ticket's `status`; that
comments aren't dated before their ticket; that history transitions follow an allowed
workflow (e.g. not `closed → new`). Saying this is part of a full answer.

Design notes worth points: the organization is **not** stored on the ticket (it's derivable
from the requester: storing it would be a denormalization with drift risk); the assignee
references `team_members`, not `agents` (rule 4 is then a key, not code); the redundant
`UNIQUE (ticket_id, requester_id)` on tickets exists so comments can reference that pair;
composite foreign keys with a `NULL` column aren't checked (`MATCH SIMPLE`, Day 57), which
is exactly what lets unassigned tickets and agent comments through.

### B2 — The DDL

```sql
CREATE SCHEMA lab_desk;
CREATE TABLE lab_desk.organizations (
    org_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name   text NOT NULL UNIQUE,
    plan   text NOT NULL CHECK (plan IN ('basic', 'premium'))
);
CREATE TABLE lab_desk.requesters (
    requester_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    org_id       integer NOT NULL REFERENCES lab_desk.organizations,
    email        text NOT NULL UNIQUE CHECK (email = lower(email)),
    full_name    text NOT NULL
);
CREATE TABLE lab_desk.agents (
    agent_id  integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email     text NOT NULL UNIQUE CHECK (email = lower(email)),
    full_name text NOT NULL,
    is_active boolean NOT NULL DEFAULT true
);
CREATE TABLE lab_desk.teams (
    team_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name    text NOT NULL UNIQUE
);
CREATE TABLE lab_desk.team_members (
    team_id  integer REFERENCES lab_desk.teams,
    agent_id integer REFERENCES lab_desk.agents,
    PRIMARY KEY (team_id, agent_id)
);
CREATE TABLE lab_desk.sla_targets (
    plan                   text CHECK (plan IN ('basic', 'premium')),
    priority               text CHECK (priority IN ('low', 'normal', 'high', 'urgent')),
    first_response_minutes integer NOT NULL CHECK (first_response_minutes > 0),
    PRIMARY KEY (plan, priority)
);
CREATE TABLE lab_desk.tickets (
    ticket_id    integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    requester_id integer NOT NULL REFERENCES lab_desk.requesters,
    team_id      integer NOT NULL REFERENCES lab_desk.teams,
    assignee_id  integer,
    subject      text NOT NULL CHECK (btrim(subject) <> ''),
    priority     text NOT NULL DEFAULT 'normal' CHECK (priority IN ('low', 'normal', 'high', 'urgent')),
    status       text NOT NULL DEFAULT 'new' CHECK (status IN ('new', 'open', 'pending', 'solved', 'closed')),
    created_at   timestamptz NOT NULL DEFAULT now(),
    solved_at    timestamptz,
    UNIQUE (ticket_id, requester_id),
    FOREIGN KEY (team_id, assignee_id) REFERENCES lab_desk.team_members (team_id, agent_id),
    CHECK ((status IN ('solved', 'closed')) = (solved_at IS NOT NULL)),
    CHECK (solved_at >= created_at),
    CHECK (status = 'new' OR assignee_id IS NOT NULL)
);
CREATE TABLE lab_desk.comments (
    comment_id          integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    ticket_id           integer NOT NULL REFERENCES lab_desk.tickets ON DELETE CASCADE,
    author_agent_id     integer REFERENCES lab_desk.agents,
    author_requester_id integer,
    is_public           boolean NOT NULL DEFAULT true,
    body                text NOT NULL,
    created_at          timestamptz NOT NULL DEFAULT now(),
    FOREIGN KEY (ticket_id, author_requester_id) REFERENCES lab_desk.tickets (ticket_id, requester_id),
    CHECK ((author_agent_id IS NULL) <> (author_requester_id IS NULL)),
    CHECK (is_public OR author_agent_id IS NOT NULL)
);
CREATE TABLE lab_desk.ticket_events (
    ticket_id   integer REFERENCES lab_desk.tickets ON DELETE CASCADE,
    changed_at  timestamptz,
    from_status text CHECK (from_status IN ('new', 'open', 'pending', 'solved', 'closed')),
    to_status   text NOT NULL CHECK (to_status IN ('new', 'open', 'pending', 'solved', 'closed')),
    changed_by  integer REFERENCES lab_desk.agents,
    PRIMARY KEY (ticket_id, changed_at),
    CHECK (from_status IS DISTINCT FROM to_status)
);
CREATE TABLE lab_desk.tags (
    tag_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name   text NOT NULL UNIQUE CHECK (name = lower(name))
);
CREATE TABLE lab_desk.ticket_tags (
    ticket_id integer REFERENCES lab_desk.tickets ON DELETE CASCADE,
    tag_id    integer REFERENCES lab_desk.tags,
    PRIMARY KEY (ticket_id, tag_id)
);
CREATE TABLE lab_desk.satisfaction (
    ticket_id integer PRIMARY KEY REFERENCES lab_desk.tickets ON DELETE CASCADE,
    rating    text NOT NULL CHECK (rating IN ('good', 'bad')),
    remark    text,
    rated_at  timestamptz NOT NULL
);
```

```
CREATE SCHEMA
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
```

### B3 — Test data

```sql
INSERT INTO lab_desk.organizations (name, plan) VALUES ('Acme', 'premium'), ('Globex', 'basic'), ('Initech', 'basic');
INSERT INTO lab_desk.requesters (org_id, email, full_name) VALUES
    (1, 'ana@acme.test', 'Ana Silva'), (1, 'bo@acme.test', 'Bo Lind'),
    (2, 'cy@globex.test', 'Cy Park'), (3, 'di@initech.test', 'Di Moss');
INSERT INTO lab_desk.agents (email, full_name) VALUES
    ('maya@desk.test', 'Maya Ito'), ('noah@desk.test', 'Noah Berg'),
    ('omar@desk.test', 'Omar Haddad'), ('pia@desk.test', 'Pia Novak');
INSERT INTO lab_desk.teams (name) VALUES ('Billing'), ('Technical');
INSERT INTO lab_desk.team_members VALUES (1, 1), (1, 2), (2, 2), (2, 3), (2, 4);
INSERT INTO lab_desk.sla_targets VALUES
    ('basic', 'low', 1440), ('basic', 'normal', 480), ('basic', 'high', 240), ('basic', 'urgent', 60),
    ('premium', 'low', 480), ('premium', 'normal', 120), ('premium', 'high', 60), ('premium', 'urgent', 15);
INSERT INTO lab_desk.tickets (requester_id, team_id, assignee_id, subject, priority, status, created_at, solved_at) VALUES
    (1, 2, 3,    'Cannot log in',    'urgent', 'solved',  '2025-03-03 09:00+00', '2025-03-03 11:30+00'),
    (2, 1, 1,    'Invoice is wrong', 'normal', 'pending', '2025-03-03 10:00+00', NULL),
    (3, 2, 4,    'API timeouts',     'high',   'open',    '2025-03-04 08:00+00', NULL),
    (4, 1, NULL, 'Refund request',   'low',    'new',     '2025-03-05 14:00+00', NULL),
    (1, 2, 2,    'Export broken',    'high',   'closed',  '2025-03-01 12:00+00', '2025-03-02 16:00+00'),
    (3, 1, 2,    'Change my plan',   'normal', 'solved',  '2025-03-06 09:30+00', '2025-03-06 15:00+00'),
    (2, 2, NULL, 'Feature question', 'low',    'new',     '2025-03-09 17:00+00', NULL);
INSERT INTO lab_desk.comments (ticket_id, author_agent_id, author_requester_id, is_public, body, created_at) VALUES
    (1, NULL, 1, true,  'I cannot log in since this morning.', '2025-03-03 09:00+00'),
    (1, 3, NULL, true,  'Looking into it now.',                '2025-03-03 09:10+00'),
    (1, 3, NULL, false, 'SSO certificate expired.',            '2025-03-03 09:40+00'),
    (1, NULL, 1, true,  'Any update?',                         '2025-03-03 10:05+00'),
    (1, 3, NULL, true,  'Fixed: please try again.',            '2025-03-03 11:25+00'),
    (2, NULL, 2, true,  'Invoice 1042 charges us twice.',      '2025-03-03 10:00+00'),
    (2, 1, NULL, true,  'Can you send the PDF?',               '2025-03-03 13:30+00'),
    (3, NULL, 3, true,  'The API times out under load.',       '2025-03-04 08:00+00'),
    (3, 4, NULL, false, 'Probably the rate limiter.',          '2025-03-04 08:30+00'),
    (3, 4, NULL, true,  'We are investigating.',               '2025-03-04 12:30+00'),
    (4, NULL, 4, true,  'Please refund order 77.',             '2025-03-05 14:00+00'),
    (5, NULL, 1, true,  'CSV export is empty.',                '2025-03-01 12:00+00'),
    (5, 2, NULL, true,  'Reproduced, fixing.',                 '2025-03-01 12:40+00'),
    (6, NULL, 3, true,  'Upgrade us to premium?',              '2025-03-06 09:30+00'),
    (6, 2, NULL, true,  'Done from next month.',               '2025-03-06 10:00+00'),
    (7, NULL, 2, true,  'Do you support SAML?',                '2025-03-09 17:00+00');
INSERT INTO lab_desk.ticket_events VALUES
    (1, '2025-03-03 09:00+00', NULL, 'new', NULL), (1, '2025-03-03 09:10+00', 'new', 'open', 3), (1, '2025-03-03 11:30+00', 'open', 'solved', 3),
    (2, '2025-03-03 10:00+00', NULL, 'new', NULL), (2, '2025-03-03 13:30+00', 'new', 'open', 1), (2, '2025-03-03 13:31+00', 'open', 'pending', 1),
    (3, '2025-03-04 08:00+00', NULL, 'new', NULL), (3, '2025-03-04 12:30+00', 'new', 'open', 4),
    (4, '2025-03-05 14:00+00', NULL, 'new', NULL),
    (5, '2025-03-01 12:00+00', NULL, 'new', NULL), (5, '2025-03-01 12:40+00', 'new', 'open', 2), (5, '2025-03-02 16:00+00', 'open', 'solved', 2), (5, '2025-03-05 16:00+00', 'solved', 'closed', NULL),
    (6, '2025-03-06 09:30+00', NULL, 'new', NULL), (6, '2025-03-06 10:00+00', 'new', 'open', 2), (6, '2025-03-06 15:00+00', 'open', 'solved', 2),
    (7, '2025-03-09 17:00+00', NULL, 'new', NULL);
INSERT INTO lab_desk.tags (name) VALUES ('login'), ('billing'), ('api'), ('refund');
INSERT INTO lab_desk.ticket_tags VALUES (1, 1), (2, 2), (3, 3), (4, 4), (4, 2), (6, 2);
INSERT INTO lab_desk.satisfaction VALUES (1, 'good', 'Quick fix', '2025-03-03 12:00+00'), (6, 'bad', 'Took all day', '2025-03-06 16:00+00');
```

```
INSERT 0 3
INSERT 0 4
INSERT 0 4
INSERT 0 2
INSERT 0 5
INSERT 0 8
INSERT 0 7
INSERT 0 16
INSERT 0 17
INSERT 0 4
INSERT 0 6
INSERT 0 2
```

### B4 — Break it

Rule 4: an assignee from another team (Omar isn't in Billing):

```sql
UPDATE lab_desk.tickets SET assignee_id = 3, status = 'open' WHERE ticket_id = 4;
```

```
ERROR:  insert or update on table "tickets" violates foreign key constraint "tickets_team_id_assignee_id_fkey"
DETAIL:  Key (team_id, assignee_id)=(1, 3) is not present in table "team_members".
```

Rule 4: only `new` tickets may be unassigned:

```sql
INSERT INTO lab_desk.tickets (requester_id, team_id, subject, status, created_at)
VALUES (1, 1, 'Nobody owns me', 'open', '2025-03-09 09:00+00');
```

```
ERROR:  new row for relation "tickets" violates check constraint "tickets_check2"
DETAIL:  Failing row contains (8, 1, 1, null, Nobody owns me, normal, open, 2025-03-09 09:00:00+00, null).
```

Rule 4: blank subject, unknown priority:

```sql
INSERT INTO lab_desk.tickets (requester_id, team_id, subject, created_at) VALUES (1, 1, '   ', '2025-03-09 09:00+00');
```

```
ERROR:  new row for relation "tickets" violates check constraint "tickets_subject_check"
DETAIL:  Failing row contains (9, 1, 1, null,    , normal, new, 2025-03-09 09:00:00+00, null).
```

```sql
INSERT INTO lab_desk.tickets (requester_id, team_id, subject, priority, created_at) VALUES (1, 1, 'Help', 'critical', '2025-03-09 09:00+00');
```

```
ERROR:  new row for relation "tickets" violates check constraint "tickets_priority_check"
DETAIL:  Failing row contains (10, 1, 1, null, Help, critical, new, 2025-03-09 09:00:00+00, null).
```

Rule 5: solved without a `solved_at`, and solved before created:

```sql
UPDATE lab_desk.tickets SET status = 'solved' WHERE ticket_id = 3;
```

```
ERROR:  new row for relation "tickets" violates check constraint "tickets_check"
DETAIL:  Failing row contains (3, 3, 2, 4, API timeouts, high, solved, 2025-03-04 08:00:00+00, null).
```

```sql
INSERT INTO lab_desk.tickets (requester_id, team_id, assignee_id, subject, status, created_at, solved_at)
VALUES (1, 1, 1, 'Time travel', 'solved', '2025-03-05 10:00+00', '2025-03-04 10:00+00');
```

```
ERROR:  new row for relation "tickets" violates check constraint "tickets_check1"
DETAIL:  Failing row contains (11, 1, 1, 1, Time travel, normal, solved, 2025-03-05 10:00:00+00, 2025-03-04 10:00:00+00).
```

Rule 6: two authors; a requester's internal comment; a requester commenting on someone
else's ticket:

```sql
INSERT INTO lab_desk.comments (ticket_id, author_agent_id, author_requester_id, body, created_at)
VALUES (2, 1, 2, 'Who wrote this?', '2025-03-04 09:00+00');
```

```
ERROR:  new row for relation "comments" violates check constraint "comments_check"
DETAIL:  Failing row contains (17, 2, 1, 2, t, Who wrote this?, 2025-03-04 09:00:00+00).
```

```sql
INSERT INTO lab_desk.comments (ticket_id, author_requester_id, is_public, body, created_at)
VALUES (2, 2, false, 'Secret note', '2025-03-04 09:00+00');
```

```
ERROR:  new row for relation "comments" violates check constraint "comments_check1"
DETAIL:  Failing row contains (18, 2, null, 2, f, Secret note, 2025-03-04 09:00:00+00).
```

```sql
INSERT INTO lab_desk.comments (ticket_id, author_requester_id, body, created_at)
VALUES (1, 2, 'Me too!', '2025-03-04 09:00+00');
```

```
ERROR:  insert or update on table "comments" violates foreign key constraint "comments_ticket_id_author_requester_id_fkey"
DETAIL:  Key (ticket_id, author_requester_id)=(1, 2) is not present in table "tickets".
```

Bo (requester 2) isn't ticket 1's requester. Rules 2, 7, 9:

```sql
INSERT INTO lab_desk.requesters (org_id, email, full_name) VALUES (1, 'Eve@Acme.test', 'Eve');
```

```
ERROR:  new row for relation "requesters" violates check constraint "requesters_email_check"
DETAIL:  Failing row contains (5, 1, Eve@Acme.test, Eve).
```

```sql
INSERT INTO lab_desk.ticket_events VALUES (3, '2025-03-05 00:00+00', 'open', 'open', 4);
```

```
ERROR:  new row for relation "ticket_events" violates check constraint "ticket_events_check"
DETAIL:  Failing row contains (3, 2025-03-05 00:00:00+00, open, open, 4).
```

```sql
INSERT INTO lab_desk.satisfaction VALUES (1, 'bad', NULL, '2025-03-04 00:00+00');
```

```
ERROR:  duplicate key value violates unique constraint "satisfaction_pkey"
DETAIL:  Key (ticket_id)=(1) already exists.
```

Rules 1, 3, 8 and 10: a duplicate organization, a team member who isn't an agent, an
uppercase tag, a second target for the same plan and priority:

```sql
INSERT INTO lab_desk.organizations (name, plan) VALUES ('Acme', 'basic');
```

```
ERROR:  duplicate key value violates unique constraint "organizations_name_key"
DETAIL:  Key (name)=(Acme) already exists.
```

```sql
INSERT INTO lab_desk.team_members VALUES (1, 9);
```

```
ERROR:  insert or update on table "team_members" violates foreign key constraint "team_members_agent_id_fkey"
DETAIL:  Key (agent_id)=(9) is not present in table "agents".
```

```sql
INSERT INTO lab_desk.tags (name) VALUES ('Urgent');
```

```
ERROR:  new row for relation "tags" violates check constraint "tags_name_check"
DETAIL:  Failing row contains (5, Urgent).
```

```sql
INSERT INTO lab_desk.sla_targets VALUES ('premium', 'urgent', 30);
```

```
ERROR:  duplicate key value violates unique constraint "sla_targets_pkey"
DETAIL:  Key (plan, priority)=(premium, urgent) already exists.
```

### B5 — The queries

**1. Open queue**
```sql
SELECT t.name AS team, p.priority, count(k.ticket_id) AS open_tickets
FROM   lab_desk.teams t
CROSS  JOIN (VALUES (1, 'urgent'), (2, 'high'), (3, 'normal'), (4, 'low')) AS p(rank, priority)
LEFT   JOIN lab_desk.tickets k
       ON k.team_id = t.team_id AND k.priority = p.priority AND k.status IN ('new', 'open', 'pending')
GROUP  BY t.name, p.rank, p.priority
ORDER  BY t.name, p.rank;
```

```
   team    | priority | open_tickets
-----------+----------+--------------
 Billing   | urgent   |            0
 Billing   | high     |            0
 Billing   | normal   |            1
 Billing   | low      |            1
 Technical | urgent   |            0
 Technical | high     |            1
 Technical | normal   |            0
 Technical | low      |            1
(8 rows)
```

The `CROSS JOIN` builds every team × priority cell (Day 32), the `LEFT JOIN` keeps empty
cells, and the status filter sits in `ON` so it doesn't remove them (Day 28).

**2. SLA breaches**
```sql
WITH first_response AS (
    SELECT ticket_id, min(created_at) AS first_reply_at
    FROM   lab_desk.comments
    WHERE  author_agent_id IS NOT NULL AND is_public
    GROUP  BY ticket_id
)
SELECT k.ticket_id, o.plan, k.priority, s.first_response_minutes AS target_min,
       round(EXTRACT(EPOCH FROM coalesce(f.first_reply_at, TIMESTAMPTZ '2025-03-10 12:00+00') - k.created_at) / 60) AS waited_min,
       f.first_reply_at IS NULL AS still_waiting
FROM   lab_desk.tickets k
JOIN   lab_desk.requesters r    ON r.requester_id = k.requester_id
JOIN   lab_desk.organizations o ON o.org_id = r.org_id
JOIN   lab_desk.sla_targets s   ON s.plan = o.plan AND s.priority = k.priority
LEFT   JOIN first_response f    ON f.ticket_id = k.ticket_id
WHERE  coalesce(f.first_reply_at, TIMESTAMPTZ '2025-03-10 12:00+00')
       > k.created_at + make_interval(mins => s.first_response_minutes)
ORDER  BY k.ticket_id;
```

```
 ticket_id |  plan   | priority | target_min | waited_min | still_waiting
-----------+---------+----------+------------+------------+---------------
         2 | premium | normal   |        120 |        210 | f
         3 | basic   | high     |        240 |        270 | f
         4 | basic   | low      |       1440 |       7080 | t
         7 | premium | low      |        480 |       1140 | t
(4 rows)
```

Ticket 3's internal note at 08:30 doesn't count: the first **public** reply came at 12:30,
270 minutes after creation, against a 240-minute target.

**3. Agent workload**
```sql
SELECT a.full_name,
       count(k.ticket_id) FILTER (WHERE k.status IN ('open', 'pending')) AS working_on,
       count(k.ticket_id) FILTER (WHERE k.status IN ('solved', 'closed')) AS solved,
       (SELECT string_agg(t.name, ', ' ORDER BY t.name)
        FROM   lab_desk.team_members m JOIN lab_desk.teams t ON t.team_id = m.team_id
        WHERE  m.agent_id = a.agent_id) AS teams
FROM   lab_desk.agents a
LEFT   JOIN lab_desk.tickets k ON k.assignee_id = a.agent_id
GROUP  BY a.agent_id, a.full_name
ORDER  BY a.full_name;
```

```
  full_name  | working_on | solved |       teams
-------------+------------+--------+--------------------
 Maya Ito    |          1 |      0 | Billing
 Noah Berg   |          0 |      2 | Billing, Technical
 Omar Haddad |          0 |      1 | Technical
 Pia Novak   |          1 |      0 | Technical
(4 rows)
```

The teams list is a scalar subquery: joining `team_members` as well would multiply each
agent's tickets by their number of teams (Day 30's fan-out).

**4. Resolution time**
```sql
SELECT priority, count(*) AS solved,
       round(avg(EXTRACT(EPOCH FROM solved_at - created_at) / 3600), 1) AS avg_hours,
       round(max(EXTRACT(EPOCH FROM solved_at - created_at) / 3600), 1) AS max_hours
FROM   lab_desk.tickets
WHERE  solved_at IS NOT NULL
GROUP  BY priority
ORDER  BY min(CASE priority WHEN 'urgent' THEN 1 WHEN 'high' THEN 2 WHEN 'normal' THEN 3 ELSE 4 END);
```

```
 priority | solved | avg_hours | max_hours
----------+--------+-----------+-----------
 urgent   |      1 |       2.5 |       2.5
 high     |      1 |      28.0 |      28.0
 normal   |      1 |       5.5 |       5.5
(3 rows)
```

**5. Ticket timeline**
```sql
SELECT at, kind, detail FROM (
    SELECT changed_at AS at, 'status' AS kind,
           coalesce(from_status, '∅') || ' → ' || to_status AS detail
    FROM   lab_desk.ticket_events WHERE ticket_id = 1
    UNION ALL
    SELECT c.created_at, CASE WHEN c.is_public THEN 'reply' ELSE 'internal' END,
           coalesce(a.full_name, r.full_name) || ': ' || c.body
    FROM   lab_desk.comments c
    LEFT   JOIN lab_desk.agents a     ON a.agent_id = c.author_agent_id
    LEFT   JOIN lab_desk.requesters r ON r.requester_id = c.author_requester_id
    WHERE  c.ticket_id = 1
) timeline
ORDER  BY at, kind;
```

```
           at           |   kind   |                     detail
------------------------+----------+------------------------------------------------
 2025-03-03 09:00:00+00 | reply    | Ana Silva: I cannot log in since this morning.
 2025-03-03 09:00:00+00 | status   | ∅ → new
 2025-03-03 09:10:00+00 | reply    | Omar Haddad: Looking into it now.
 2025-03-03 09:10:00+00 | status   | new → open
 2025-03-03 09:40:00+00 | internal | Omar Haddad: SSO certificate expired.
 2025-03-03 10:05:00+00 | reply    | Ana Silva: Any update?
 2025-03-03 11:25:00+00 | reply    | Omar Haddad: Fixed: please try again.
 2025-03-03 11:30:00+00 | status   | open → solved
(8 rows)
```

**6. Satisfaction by team**
```sql
SELECT t.name AS team, count(s.ticket_id) AS ratings,
       round(100.0 * count(*) FILTER (WHERE s.rating = 'good') / nullif(count(s.ticket_id), 0), 1) AS pct_good
FROM   lab_desk.teams t
LEFT   JOIN lab_desk.tickets k      ON k.team_id = t.team_id
LEFT   JOIN lab_desk.satisfaction s ON s.ticket_id = k.ticket_id
GROUP  BY t.name
ORDER  BY t.name;
```

```
   team    | ratings | pct_good
-----------+---------+----------
 Billing   |       1 |      0.0
 Technical |       1 |    100.0
(2 rows)
```

### B6 — The migration

The status lives in two tables (`tickets` and the history). Old code writes `pending`; new
code writes `waiting_on_customer`. Steps:

**Expand**: allow both values. Dropping and re-adding the `CHECK` in **one** `ALTER` keeps
the table protected throughout; `NOT VALID` makes it instant, and `VALIDATE` runs with a
lock that doesn't block reads or writes:

```sql
SET lock_timeout = '2s';
ALTER TABLE lab_desk.tickets
    DROP CONSTRAINT tickets_status_check,
    ADD CONSTRAINT tickets_status_check
        CHECK (status IN ('new', 'open', 'pending', 'waiting_on_customer', 'solved', 'closed')) NOT VALID;
ALTER TABLE lab_desk.tickets VALIDATE CONSTRAINT tickets_status_check;
ALTER TABLE lab_desk.ticket_events
    DROP CONSTRAINT ticket_events_from_status_check,
    DROP CONSTRAINT ticket_events_to_status_check,
    ADD CONSTRAINT ticket_events_from_status_check
        CHECK (from_status IN ('new', 'open', 'pending', 'waiting_on_customer', 'solved', 'closed')) NOT VALID,
    ADD CONSTRAINT ticket_events_to_status_check
        CHECK (to_status IN ('new', 'open', 'pending', 'waiting_on_customer', 'solved', 'closed')) NOT VALID;
ALTER TABLE lab_desk.ticket_events VALIDATE CONSTRAINT ticket_events_from_status_check;
ALTER TABLE lab_desk.ticket_events VALIDATE CONSTRAINT ticket_events_to_status_check;
RESET lock_timeout;
```

```
SET
ALTER TABLE
ALTER TABLE
ALTER TABLE
ALTER TABLE
ALTER TABLE
RESET
```

**Deploy** the new code (reads both values, writes the new one). **Backfill** (on a big
table, in batches by `ticket_id` range):

```sql
UPDATE lab_desk.tickets SET status = 'waiting_on_customer' WHERE status = 'pending';
UPDATE lab_desk.ticket_events SET from_status = 'waiting_on_customer' WHERE from_status = 'pending';
UPDATE lab_desk.ticket_events SET to_status = 'waiting_on_customer' WHERE to_status = 'pending';
```

```
UPDATE 1
UPDATE 0
UPDATE 1
```

(Rewriting history is a choice: some teams keep the old name in history and allow it there
forever. Either is defensible if it's deliberate.)

**Contract**: once no running code writes `pending`, tighten the constraints the same way:

```sql
SET lock_timeout = '2s';
ALTER TABLE lab_desk.tickets
    DROP CONSTRAINT tickets_status_check,
    ADD CONSTRAINT tickets_status_check
        CHECK (status IN ('new', 'open', 'waiting_on_customer', 'solved', 'closed')) NOT VALID;
ALTER TABLE lab_desk.tickets VALIDATE CONSTRAINT tickets_status_check;
ALTER TABLE lab_desk.ticket_events
    DROP CONSTRAINT ticket_events_from_status_check,
    DROP CONSTRAINT ticket_events_to_status_check,
    ADD CONSTRAINT ticket_events_from_status_check
        CHECK (from_status IN ('new', 'open', 'waiting_on_customer', 'solved', 'closed')) NOT VALID,
    ADD CONSTRAINT ticket_events_to_status_check
        CHECK (to_status IN ('new', 'open', 'waiting_on_customer', 'solved', 'closed')) NOT VALID;
ALTER TABLE lab_desk.ticket_events VALIDATE CONSTRAINT ticket_events_from_status_check;
ALTER TABLE lab_desk.ticket_events VALIDATE CONSTRAINT ticket_events_to_status_check;
RESET lock_timeout;
```

```
SET
ALTER TABLE
ALTER TABLE
ALTER TABLE
ALTER TABLE
ALTER TABLE
RESET
```

Proof:

```sql
UPDATE lab_desk.tickets SET status = 'pending' WHERE ticket_id = 3;
```

```
ERROR:  new row for relation "tickets" violates check constraint "tickets_status_check"
DETAIL:  Failing row contains (3, 3, 2, 4, API timeouts, high, pending, 2025-03-04 08:00:00+00, null).
```

```sql
SELECT ticket_id, status FROM lab_desk.tickets WHERE status = 'waiting_on_customer';
```

```
 ticket_id |       status
-----------+---------------------
         2 | waiting_on_customer
(1 row)
```

**Clean up Part B:**
```sql
DROP SCHEMA lab_desk CASCADE;
```

```
NOTICE:  drop cascades to 12 other objects
DETAIL:  drop cascades to table lab_desk.organizations
drop cascades to table lab_desk.requesters
drop cascades to table lab_desk.agents
drop cascades to table lab_desk.teams
drop cascades to table lab_desk.team_members
drop cascades to table lab_desk.sla_targets
drop cascades to table lab_desk.tickets
drop cascades to table lab_desk.comments
drop cascades to table lab_desk.ticket_events
drop cascades to table lab_desk.tags
drop cascades to table lab_desk.ticket_tags
drop cascades to table lab_desk.satisfaction
DROP SCHEMA
```

---

## Scoring

**Part A**: 1 point per problem: **_____ / 60**

**Part B**:

| Deliverable | Full marks if… |
|---|---|
| B1 (8) | every entity and relationship with correct cardinality (3); each rule mapped to its constraint (3); the unenforceable rules named with the reason (2) |
| B2 (10) | rules 4 and 6 enforced by **composite foreign keys** (4); all `CHECK`s present and correct, including the "exactly when" form for rule 5 (3); sensible types, keys and `NOT NULL`s (3) |
| B3 (4) | loads without errors; covers every status and both plans |
| B4 (6) | one failing statement per enforced rule, each failing for the **intended** reason |
| B5 (8) | queries 1–6 correct (1 each), zeros kept in 1 and 6 (1), no fan-out in 3 (1) |
| B6 (4) | expand, backfill, contract in order (2); `NOT VALID` + `VALIDATE` and `lock_timeout` (1); proof that `pending` is rejected (1) |

**Total: _____ / 100** (pass: 80)

| Score | Verdict |
|---|---|
| 90–100 | Excellent. You can own a schema in a real team. |
| 80–89 | Pass. Fix what you missed, then start Phase 8. |
| 65–79 | Redo Days 61, 62 and 64, then Part B. |
| < 65 | Repeat Phase 7 from Day 55. |

**Special rule:** if your schema lets an agent be assigned a ticket outside their team, or a
requester comment on another requester's ticket, score B2 at most 5. Those are the two rules
the database can enforce for you; a design that leaves them to application code will
eventually contain bad data.

---

## Phase 7 retrospective

### The rules you should now hold without thinking

1. Pick the type for the data: `numeric` for money, `timestamptz` for instants, `text` with a
   `CHECK` over `varchar(n)` when the limit is a business rule.
2. Every table gets a primary key; prefer identity columns; gaps are normal.
3. Every rule the database **can** enforce, it **should**: `NOT NULL`, `CHECK`, `UNIQUE`,
   foreign keys, including composite foreign keys for cross-table rules.
4. A `CHECK` passes `NULL`; add `NOT NULL` when the value is required.
5. Index foreign-key columns yourself (Day 74).
6. One statement is atomic: use `WITH … DELETE … RETURNING … INSERT` to move rows.
7. `SELECT` before every `UPDATE`/`DELETE`; compare counts; `RETURNING` shows what changed.
8. `UPDATE … FROM` needs at most one source row per target: aggregate first.
9. Upsert with `ON CONFLICT` on a real unique constraint; deduplicate the input; use
   idempotency keys for non-idempotent writes.
10. Know whether an `ALTER` is catalog-only, a scan or a rewrite; always set
    `lock_timeout`; expand–contract anything the running code depends on.
11. Normalize to BCNF (or 3NF when BCNF loses a rule); FDs come from business rules, not
    from data.
12. Snapshots aren't denormalization; real denormalization needs a sync mechanism and a
    reconciliation query.

---

## Where you are

You can now design a database from a paragraph of requirements, build it so that bad data
is **impossible** rather than merely unlikely, load and change data safely, and evolve the
schema while the application keeps running. Together with Phases 1–6, that's the core of
what a backend engineer does with a relational database.

The next phase widens the toolbox: PostgreSQL's richer data types. Text done properly
(collations, case-insensitive design, regular expressions), full-text search, JSON, arrays,
ranges and the exclusion constraints that finally solve "no double booking", and more.

---

## What's next

**Phase 8 — Advanced Data Types (Days 66–72).**

**Day 66 — Text, collation and regular expressions.** Encodings and why `UTF8` matters,
collations and how they change sorting and comparison, case-insensitive design (`citext`,
`lower()` with a unique index, nondeterministic collations), and full regular expressions
with `~`, `~*`, `regexp_replace` and `regexp_matches`.
