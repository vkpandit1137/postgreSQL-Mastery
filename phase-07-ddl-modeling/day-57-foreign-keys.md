# Day 57 — Foreign Keys

> **Phase** 7 · DDL & Data Modeling
> **Level** Intermediate
> **Time** 120–150 minutes
> **Prerequisites** Days 01–56
> **New concepts** Referential integrity · `REFERENCES` (column and table form, composite keys) · what may be referenced · a first single-row `DELETE … WHERE` and `UPDATE … SET … WHERE` · `ON DELETE` / `ON UPDATE` actions: `NO ACTION` (default), `RESTRICT`, `CASCADE`, `SET NULL`, `SET DEFAULT` · `SET NULL (column)` lists (PostgreSQL 15+) · self-referencing foreign keys · `NULL`s in foreign keys, `MATCH SIMPLE` vs `MATCH FULL` · `DEFERRABLE` / `INITIALLY DEFERRED` (declaration; behaviour on Day 82) · `DROP TABLE … CASCADE` · foreign keys don't index themselves · reading foreign keys from the catalog

---

## Why this matters

Since Day 26 you've joined `orders.customer_id` to `customers.customer_id` and
trusted that every order's customer exists. That trust came from a **foreign key**:
`orders.customer_id REFERENCES customers (customer_id)`. Without it, a typo in an
import, a deleted customer or a bug in one service leaves **orphans**: orders whose
customer doesn't exist. Every `JOIN` silently drops them (Day 27), and every report
quietly undercounts.

A foreign key also answers a design question that has no single right answer and
comes up in every schema review: **when a parent row is deleted, what should happen
to its children?** Refuse? Delete them too? Detach them? Each choice is correct for
some relationships and a disaster for others.

This is the second of Codd's integrity rules from Day 55: **referential integrity**.
The docs define it as values in one table that *"must match the values appearing in
some row of another table"*.

---

## Part 1 — `REFERENCES`

```sql
CREATE TABLE lab_authors (author_id integer PRIMARY KEY, name text NOT NULL);
CREATE TABLE lab_books (
    book_id   integer PRIMARY KEY,
    title     text NOT NULL,
    author_id integer REFERENCES lab_authors (author_id)
);
```

```
CREATE TABLE
CREATE TABLE
```

`lab_authors` is the **referenced** (parent) table; `lab_books` is the
**referencing** (child) table. `\d` shows the constraint from both sides:

```sql
\d lab_books
```

```
               Table "public.lab_books"
  Column   |  Type   | Collation | Nullable | Default
-----------+---------+-----------+----------+---------
 book_id   | integer |           | not null |
 title     | text    |           | not null |
 author_id | integer |           |          |
Indexes:
    "lab_books_pkey" PRIMARY KEY, btree (book_id)
Foreign-key constraints:
    "lab_books_author_id_fkey" FOREIGN KEY (author_id) REFERENCES lab_authors(author_id)
```

```sql
INSERT INTO lab_authors VALUES (1, 'Martin Kleppmann');
INSERT INTO lab_authors VALUES (2, 'Markus Winand');
INSERT INTO lab_books VALUES (10, 'Designing Data-Intensive Applications', 1);
INSERT INTO lab_books VALUES (11, 'SQL Performance Explained', 2);
```

```
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
```

### The child side: no orphans can be created

```sql
INSERT INTO lab_books VALUES (12, 'Ghost Book', 99);
```

```
ERROR:  insert or update on table "lab_books" violates foreign key constraint "lab_books_author_id_fkey"
DETAIL:  Key (author_id)=(99) is not present in table "lab_authors".
```

```sql
INSERT INTO lab_books VALUES (13, 'Anonymous', NULL);
```

```
INSERT 0 1
```

A `NULL` foreign key means "no parent" and is allowed. If every book **must** have an
author, add `NOT NULL` to `author_id`: the foreign key says *if there's a value, it
must exist*; `NOT NULL` says *there must be a value*.

### The parent side: no orphans can be left behind

You need two small statements to change existing rows. Day 60 covers them fully;
today you need only the single-row forms:

```
DELETE FROM table WHERE condition;                -- remove the matching rows
UPDATE table SET column = value WHERE condition;  -- change the matching rows
```

⚠️ **Always include the `WHERE`.** Without it, `DELETE` removes **every** row and
`UPDATE` changes every row. In `lab_` tables that's an inconvenience; in a real
database it's an incident.

```sql
DELETE FROM lab_authors WHERE author_id = 1;
```

```
ERROR:  update or delete on table "lab_authors" violates foreign key constraint "lab_books_author_id_fkey" on table "lab_books"
DETAIL:  Key (author_id)=(1) is still referenced from table "lab_books".
```

```sql
UPDATE lab_authors SET author_id = 20 WHERE author_id = 2;
```

```
ERROR:  update or delete on table "lab_authors" violates foreign key constraint "lab_books_author_id_fkey" on table "lab_books"
DETAIL:  Key (author_id)=(2) is still referenced from table "lab_books".
```

Both the delete and the key change would orphan a book, so both are refused. Remove the
child first, and the parent can go:

```sql
DELETE FROM lab_books WHERE book_id = 10;
```

```
DELETE 1
```

```sql
DELETE FROM lab_authors WHERE author_id = 1;
```

```
DELETE 1
```

`DELETE 1` is the command tag: one row deleted. (`UPDATE n` reports rows changed.)

### What may be referenced

```sql
CREATE TABLE lab_bad_ref (x int REFERENCES lab_books (title));
```

```
ERROR:  there is no unique constraint matching given keys for referenced table "lab_books"
```

The referenced column(s) must be a **primary key or have a `UNIQUE` constraint**. A
reference must identify exactly one parent row. `REFERENCES lab_authors` with no
column list means the primary key.

---

## Part 2 — Referential actions

The behaviour you just saw is the default, `NO ACTION`. You can choose others, per
constraint, separately for `ON DELETE` and `ON UPDATE`:

| Action | When the parent row is deleted (or its key changed) | Typical use |
|---|---|---|
| `NO ACTION` (default) | error if children still reference it | most relationships |
| `RESTRICT` | error, and the check can't be deferred | "never delete a parent that has children" |
| `CASCADE` | delete the children too (or update their key) | children that are *part of* the parent: order lines |
| `SET NULL` | set the children's reference to `NULL` | optional links: a ticket's assignee |
| `SET DEFAULT` | set it to the column's default (which must itself exist as a parent) | rare: "reassign to the default bucket" |

### `CASCADE`: children are part of the parent

```sql
CREATE TABLE lab_customers (customer_id integer PRIMARY KEY, name text NOT NULL);
CREATE TABLE lab_orders (
    order_id    integer PRIMARY KEY,
    customer_id integer NOT NULL REFERENCES lab_customers ON DELETE CASCADE
);
CREATE TABLE lab_order_items (
    order_id integer REFERENCES lab_orders ON DELETE CASCADE,
    line_no  integer,
    PRIMARY KEY (order_id, line_no)
);
INSERT INTO lab_customers VALUES (1, 'Ana');
INSERT INTO lab_orders VALUES (100, 1);
INSERT INTO lab_orders VALUES (101, 1);
INSERT INTO lab_order_items VALUES (100, 1);
INSERT INTO lab_order_items VALUES (100, 2);
INSERT INTO lab_order_items VALUES (101, 1);
```

```
CREATE TABLE
CREATE TABLE
CREATE TABLE
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
```

```sql
DELETE FROM lab_customers WHERE customer_id = 1;
```

```
DELETE 1
```

```sql
SELECT (SELECT count(*) FROM lab_orders) AS orders_left, (SELECT count(*) FROM lab_order_items) AS items_left;
```

```
 orders_left | items_left
-------------+------------
           0 |          0
(1 row)
```

`DELETE 1` reports **one** row: the customer. But two orders and three order lines went
with it, cascading through two levels. ⚠️ **Cascades are silent and recursive.** One
innocent-looking `DELETE` can remove thousands of rows in tables you weren't thinking
about. Use `CASCADE` only where the child genuinely can't exist without the parent, and
think twice before cascading from a customer to their orders (accounting and legal
rules usually require keeping orders).

`shopdb` uses `CASCADE` exactly where children are part of their parent:
`order_items` and `payments` cascade from `orders`, and `reviews` cascade from
`products`. Customers and products are **not** deleted by cascade from anything.

### `SET NULL`: detach the children

```sql
CREATE TABLE lab_staff (staff_id integer PRIMARY KEY, name text NOT NULL);
CREATE TABLE lab_tickets (
    ticket_id   integer PRIMARY KEY,
    assigned_to integer REFERENCES lab_staff ON DELETE SET NULL,
    status      text NOT NULL DEFAULT 'open'
);
INSERT INTO lab_staff VALUES (1, 'Grace');
INSERT INTO lab_tickets (ticket_id, assigned_to) VALUES (500, 1);
DELETE FROM lab_staff WHERE staff_id = 1;
SELECT * FROM lab_tickets;
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 1
INSERT 0 1
DELETE 1
 ticket_id | assigned_to | status
-----------+-------------+--------
       500 |           ␀ | open
(1 row)
```

When Grace leaves, her ticket survives, unassigned. That only works if the column
allows `NULL`. On a `NOT NULL` column, `SET NULL` fails at delete time. PostgreSQL
15 added a **column list** (`ON DELETE SET NULL (author_id)`), which nulls only some
columns of a multi-column foreign key, for example keeping a `tenant_id` while clearing
a user reference.

### `ON UPDATE CASCADE`: renaming a natural key

```sql
CREATE TABLE lab_cats (code text PRIMARY KEY);
CREATE TABLE lab_items (item_id int PRIMARY KEY, cat text REFERENCES lab_cats ON UPDATE CASCADE ON DELETE RESTRICT);
INSERT INTO lab_cats VALUES ('KB');
INSERT INTO lab_items VALUES (1, 'KB');
UPDATE lab_cats SET code = 'KEYB' WHERE code = 'KB';
SELECT * FROM lab_items;
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 1
INSERT 0 1
UPDATE 1
 item_id | cat
---------+------
       1 | KEYB
(1 row)
```

The child followed the parent's new key. This is the mechanism Day 56 warned about:
with a **natural** key that changes, every referencing row must be rewritten. Here
it's one row; with emails as keys it could be millions. Surrogate keys never change, so
they never need `ON UPDATE CASCADE`.

```sql
DELETE FROM lab_cats WHERE code = 'KEYB';
```

```
ERROR:  update or delete on table "lab_cats" violates foreign key constraint "lab_items_cat_fkey" on table "lab_items"
DETAIL:  Key (code)=(KEYB) is still referenced from table "lab_items".
```

`ON DELETE RESTRICT` refused. Deletes and updates have independent rules.

### `NO ACTION` vs `RESTRICT`

The docs: *"The essential difference between these two choices is that `NO ACTION`
allows the check to be deferred until later in the transaction, whereas `RESTRICT`
does not."* Within a single statement they behave the same. We tested a
self-referencing table where one `DELETE … WHERE emp_id IN (1, 2)` removes a manager
**and** her report: it succeeds under both, because the check happens after the
statement and no orphan is left. The difference appears only with **deferred**
checking inside a transaction (Part 4, Day 82).

---

## Part 3 — Self-references, composite keys and `NULL`s

### A table that references itself

`shopdb.employees.manager_id REFERENCES employees (employee_id)` and
`categories.parent_category_id REFERENCES categories (category_id)` are the trees you
walked on Day 43. The same constraint keeps the tree honest: no manager ID that isn't
an employee. (It doesn't prevent **cycles**: Day 43's `CYCLE` check was about data a
foreign key happily allows.)

### Composite foreign keys

A foreign key to a composite primary key lists all its columns, in a table constraint:

```sql
CREATE TABLE lab_pair_parent (a int, b int, PRIMARY KEY (a, b));
CREATE TABLE lab_pair_child (a int, b int, FOREIGN KEY (a, b) REFERENCES lab_pair_parent);
INSERT INTO lab_pair_child VALUES (1, NULL);
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 1
```

```sql
INSERT INTO lab_pair_child VALUES (1, 2);
```

```
ERROR:  insert or update on table "lab_pair_child" violates foreign key constraint "lab_pair_child_a_b_fkey"
DETAIL:  Key (a, b)=(1, 2) is not present in table "lab_pair_parent".
```

`(1, NULL)` was **accepted** although the parent table is empty. The docs: *"a
referencing row need not satisfy the foreign key constraint if any of its referencing
columns are null."* That's the default, called `MATCH SIMPLE`. `MATCH FULL` refuses
mixtures:

```sql
CREATE TABLE lab_pair_child_full (a int, b int, FOREIGN KEY (a, b) REFERENCES lab_pair_parent MATCH FULL);
INSERT INTO lab_pair_child_full VALUES (1, NULL);
```

```
CREATE TABLE
ERROR:  insert or update on table "lab_pair_child_full" violates foreign key constraint "lab_pair_child_full_a_b_fkey"
DETAIL:  MATCH FULL does not allow mixing of null and nonnull key values.
```

All-`NULL` is still allowed under `MATCH FULL` ("no parent"). The cleanest design is
usually `NOT NULL` on the referencing columns when the relationship is mandatory.

---

## Part 4 — Deferrable constraints, dropping, and the missing index

### `DEFERRABLE`

By default every constraint is checked **at the end of each statement**. A
foreign key (or `UNIQUE`, `PRIMARY KEY`, `EXCLUDE`) can instead be declared
`DEFERRABLE`, so its check can be postponed until the end of a **transaction** (a
group of statements that succeed or fail together):

```sql
CREATE TABLE lab_def (id int PRIMARY KEY, parent int REFERENCES lab_def DEFERRABLE INITIALLY DEFERRED);
SELECT conname, condeferrable, condeferred FROM pg_constraint WHERE conrelid = 'lab_def'::regclass AND contype = 'f';
```

```
CREATE TABLE
       conname       | condeferrable | condeferred
---------------------+---------------+-------------
 lab_def_parent_fkey | t             | t
(1 row)
```

Why want that? To insert two rows that point at **each other**, or to reload a table
whose rows reference rows later in the same load, where at no single statement's end is
the data consistent, but at the end of the whole job it is. You'll see the behaviour on
Day 82, when you learn `BEGIN` and `COMMIT`. Today, know the vocabulary:

- `NOT DEFERRABLE` (default): checked after every statement.
- `DEFERRABLE INITIALLY IMMEDIATE`: checked after every statement unless a transaction
  says otherwise (`SET CONSTRAINTS … DEFERRED`).
- `DEFERRABLE INITIALLY DEFERRED`: checked at the end of the transaction.

`NOT NULL` and `CHECK` can't be deferred:

```sql
CREATE TABLE lab_chk (x int CHECK (x > 0) DEFERRABLE);
```

```
ERROR:  misplaced DEFERRABLE clause
LINE 1: CREATE TABLE lab_chk (x int CHECK (x > 0) DEFERRABLE);
                                                  ^
```

### Dropping a referenced table

```sql
DROP TABLE lab_authors;
```

```
ERROR:  cannot drop table lab_authors because other objects depend on it
DETAIL:  constraint lab_books_author_id_fkey on table lab_books depends on table lab_authors
HINT:  Use DROP ... CASCADE to drop the dependent objects too.
```

```sql
DROP TABLE lab_authors CASCADE;
```

```
NOTICE:  drop cascades to constraint lab_books_author_id_fkey on table lab_books
DROP TABLE
```

`DROP … CASCADE` here dropped the **constraint**, not the books. `lab_books` still
exists, now with no foreign key. (Don't confuse it with `ON DELETE CASCADE`, which
deletes **rows**.) This is why `datasets/01_schema.sql` starts with `DROP TABLE IF
EXISTS … CASCADE`: it can rebuild tables in any order.

### ⚠️ A foreign key does not create an index

The docs: *"the declaration of a foreign key constraint does not automatically create
an index on the referencing columns"*. That matters because deleting a parent (or
changing its key) makes PostgreSQL search the **child** table for references:
*"it is often a good idea to index the referencing columns too."*

```sql
SELECT indexname FROM pg_indexes WHERE tablename = 'orders';
```

```
  indexname
-------------
 orders_pkey
(1 row)
```

`orders.customer_id` has a foreign key but **no index**. With 60 orders, nobody cares.
With 100 million, deleting one customer means scanning every order to check for
references, and `JOIN orders ON customer_id` can't use an index either. Indexing
foreign keys is one of the most common performance fixes (Day 74).

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Foreign key without `NOT NULL` on a mandatory relationship | Children with no parent (`NULL`) are allowed | `NOT NULL` + `REFERENCES` |
| 2 | `ON DELETE CASCADE` everywhere | One delete silently removes huge amounts of data | Cascade only true part-of relationships |
| 3 | Cascading from customers to orders | Financial history deleted | `NO ACTION`/`RESTRICT`; soft-delete customers (Day 106) |
| 4 | `SET NULL` on a `NOT NULL` column | The parent delete fails | Allow `NULL`, or choose another action |
| 5 | Natural keys that change | `ON UPDATE CASCADE` rewrites every child | Surrogate keys |
| 6 | Composite foreign key with a `NULL` part | Escapes the check (`MATCH SIMPLE`) | `NOT NULL`, or `MATCH FULL` |
| 7 | Unindexed foreign key columns | Slow parent deletes and joins at scale | Index them (Day 74) |
| 8 | `DELETE`/`UPDATE` without `WHERE` | Every row affected | Always write the `WHERE`; check with a `SELECT` first |
| 9 | Confusing `DROP … CASCADE` with `ON DELETE CASCADE` | The first drops dependent **objects**, the second deletes **rows** | Read the `NOTICE` |
| 10 | Thinking a foreign key enforces business rules | "A review must be by a buyer" isn't referential | Triggers or application logic (review 21 is still possible) |

---

## Interview angles

- **Junior**: "What is a foreign key?" → A constraint that every non-null value in the
  child column(s) exists as a primary or unique key in the parent table: referential
  integrity.
- **Junior**: "What does `ON DELETE CASCADE` do?" → Deleting a parent deletes its
  children automatically, recursively through further cascades.
- **Mid**: "How would you set up the actions for customers → orders → order lines →
  payments?" → Order lines and payments cascade from orders; orders **restrict** (or
  no action) on customers. Explain why: financial records outlive accounts.
- **Mid**: "Does a foreign key create an index?" → Not in PostgreSQL (MySQL's InnoDB
  does create one). Index the referencing columns when parents are deleted or the
  columns are joined on.
- **Senior**: "`NO ACTION` vs `RESTRICT`?" → Same within a statement; `NO ACTION` can be
  deferred to commit when the constraint is `DEFERRABLE`, `RESTRICT` can't.
- **Senior**: "Foreign keys at scale: some teams drop them. Why, and what do you lose?" →
  They cost a lookup on every child insert and a scan (or index probe) on parent
  delete, and sharded systems can't enforce them across shards. You lose the guarantee:
  orphans appear and must be found with periodic anti-join checks (Day 29). Keep them
  unless measurement says otherwise.
- **Senior (theory)**: "Referential integrity in the relational model?" → For every
  foreign key value, there's a matching candidate key value in the referenced relation,
  or the value is null.

### 🏢 Reported in real interviews

- **Google, Apple, Netflix** (reported): "What does a foreign key do?" Part 1, then the
  follow-up on actions (Part 2).
- **Microsoft, Meta, Amazon** (reported): "List the SQL constraints": `FOREIGN KEY`
  completes Day 55's list.
- **Uber** (reported, schema design): designing rides/drivers/riders tables includes
  choosing delete behaviour, e.g. what happens to rides when a driver deactivates.



### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| trigger | Code the database runs automatically when rows are inserted, updated or deleted. | — | Day 94 |
| soft delete | Marking a row as deleted (e.g. a `deleted_at` timestamp) instead of removing it, so history and references survive. | — | Day 106 |
| InnoDB | MySQL’s default storage engine — mentioned for comparison; it stores tables differently from PostgreSQL. | — | Day 73 |
| sharding | Splitting data across several separate database servers by a key. | — | Day 108 |

---

## Practice

> **Available:** everything from Days 1–56, plus `REFERENCES`, foreign-key actions,
> `MATCH FULL`, `DEFERRABLE` (declaration only), `DROP … CASCADE`, and single-row
> `DELETE … WHERE` / `UPDATE … SET … WHERE`.
>
> **Not available:** transactions (`BEGIN`/`COMMIT`), `UPDATE … FROM`, `DELETE …
> USING`, `RETURNING`, `ALTER TABLE`.
>
> Change only `lab_` tables. Problems about `shopdb` use `SELECT`s to predict
> what a change would do, without changing anything.

### Section A — Drill (new concept only)

1. Create `lab_publishers` and `lab_titles` (each title optionally belongs to a
   publisher). Show the foreign key from both tables with `\d`.
2. Insert a title for a publisher that doesn't exist, and one with no publisher. Which
   succeeds?
3. Try to delete a publisher that has titles. Then make the delete succeed without
   changing the constraint.
4. Try to change a referenced publisher's ID. Read the error.
5. Try to reference a column that isn't unique. Read the error.
6. Build customers → orders → lines with `ON DELETE CASCADE` at both levels. Delete a
   customer and count what's left.
7. Build staff → tickets with `ON DELETE SET NULL`. Delete a staff member and show the
   ticket.
8. Make `SET NULL` fail: same as 7, but with the ticket's `assigned_to` declared `NOT NULL`.
9. Use `ON UPDATE CASCADE` on a text code. Change the parent's code and show the child.
10. Show that a composite foreign key accepts `(1, NULL)` by default and refuses it with
    `MATCH FULL`.
11. Declare a foreign key `DEFERRABLE INITIALLY DEFERRED` and confirm it in `pg_constraint`.
    Then try `DEFERRABLE` on a `CHECK`.
12. Drop a referenced table without and with `CASCADE`. What does `CASCADE` remove?

### Section B — Combination (with Days 01–56)

13. List every foreign key in `shopdb` with its definition (child table, constraint,
    referenced table and action).
14. Without deleting anything: if you ran `DELETE FROM orders WHERE order_id = 41;`, which
    other rows would go, and how many? (Read the actions from problem 13.)
15. What would `DELETE FROM customers WHERE customer_id = 13;` do, and what about
    customer 1? Reason from the constraints and the data.
16. Prove there are no orphans: orders without a customer, order lines without a product,
    reviews without a product. Then show the "business orphan" a foreign key can't catch.
17. Which `shopdb` foreign key columns have **no** index starting with that column? Use
    `pg_indexes`.
18. Build a many-to-many: `lab_students`, `lab_courses`, `lab_enrolments` (composite
    primary key, two foreign keys, cascading from both parents). Delete a course and
    show the enrolments that remain.

### Section C — Recall (Days 42, 50, 54, 56)

19. (Day 56) Is `{customer_id, email}` a candidate key of `customers`? Why?
20. (Day 54) After inserting ID 10 manually into a `BY DEFAULT` identity table that had
    reached 3, what single statement prevents the next automatic ID colliding?
21. (Day 50) Employees with their department's average salary and their rank in the
    department, using a named window.
22. (Day 42) The seven dates of the first week of 2025 with weekday names, from
    `generate_series`.

### Section D — Challenge

23. Choose the `ON DELETE` action for each relationship of a SaaS app: account →
    users, user → sessions, user → invoices, project → tasks, task → assignee (a user).
    Justify each.
24. Explain why unindexed foreign keys make **parent** deletes slow, and why the problem
    gets worse with `ON DELETE CASCADE`.
25. Two rows must reference each other (a `person` with a `spouse_id`). Why can't you
    insert them with ordinary immediate foreign keys, and what does `DEFERRABLE` change?

---

## Solutions

### Section A

**1.**
```sql
CREATE TABLE lab_publishers (publisher_id integer PRIMARY KEY, name text NOT NULL);
CREATE TABLE lab_titles (
    title_id     integer PRIMARY KEY,
    name         text NOT NULL,
    publisher_id integer REFERENCES lab_publishers
);
```

```
CREATE TABLE
CREATE TABLE
```

`\d lab_titles` shows `Foreign-key constraints: "lab_titles_publisher_id_fkey" …`; `\d
lab_publishers` shows `Referenced by: TABLE "lab_titles" …`. `REFERENCES
lab_publishers` without a column means its primary key.

**2.**
```sql
INSERT INTO lab_publishers VALUES (1, "O'Reilly");
```

```
ERROR:  column "O'Reilly" does not exist
LINE 1: INSERT INTO lab_publishers VALUES (1, "O'Reilly");
                                              ^
```

A first attempt failing for an unrelated reason: double quotes mean an **identifier**
(Day 53), so PostgreSQL looked for a column called `O'Reilly`. Strings use single
quotes, with an apostrophe inside doubled: `'O''Reilly'`.
```sql
INSERT INTO lab_publishers VALUES (1, 'O''Reilly');
INSERT INTO lab_titles VALUES (100, 'Lost Title', 7);
```

```
INSERT 0 1
ERROR:  insert or update on table "lab_titles" violates foreign key constraint "lab_titles_publisher_id_fkey"
DETAIL:  Key (publisher_id)=(7) is not present in table "lab_publishers".
```

```sql
INSERT INTO lab_titles VALUES (101, 'Self-published', NULL);
INSERT INTO lab_titles VALUES (102, 'Learning SQL', 1);
```

```
INSERT 0 1
INSERT 0 1
```

The missing publisher fails; `NULL` (no publisher) succeeds.

**3.**
```sql
DELETE FROM lab_publishers WHERE publisher_id = 1;
```

```
ERROR:  update or delete on table "lab_publishers" violates foreign key constraint "lab_titles_publisher_id_fkey" on table "lab_titles"
DETAIL:  Key (publisher_id)=(1) is still referenced from table "lab_titles".
```

```sql
DELETE FROM lab_titles WHERE title_id = 102;
DELETE FROM lab_publishers WHERE publisher_id = 1;
```

```
DELETE 1
DELETE 1
```

Delete (or re-point) the children first.

**4.**
```sql
INSERT INTO lab_publishers VALUES (2, 'Manning');
INSERT INTO lab_titles VALUES (103, 'Database Internals', 2);
UPDATE lab_publishers SET publisher_id = 3 WHERE publisher_id = 2;
```

```
INSERT 0 1
INSERT 0 1
ERROR:  update or delete on table "lab_publishers" violates foreign key constraint "lab_titles_publisher_id_fkey" on table "lab_titles"
DETAIL:  Key (publisher_id)=(2) is still referenced from table "lab_titles".
```

**5.**
```sql
CREATE TABLE lab_bad (x text REFERENCES lab_publishers (name));
```

```
ERROR:  there is no unique constraint matching given keys for referenced table "lab_publishers"
```

**6.** Part 2's `lab_customers` → `lab_orders` → `lab_order_items` → `0 | 0` after
deleting the customer.

**7.** Part 2's `lab_staff` / `lab_tickets` → the ticket remains with `assigned_to`
`NULL`.

**8.**
```sql
CREATE TABLE lab_staff2 (staff_id integer PRIMARY KEY);
CREATE TABLE lab_tickets2 (ticket_id integer PRIMARY KEY,
                           assigned_to integer NOT NULL REFERENCES lab_staff2 ON DELETE SET NULL);
INSERT INTO lab_staff2 VALUES (1);
INSERT INTO lab_tickets2 VALUES (1, 1);
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 1
INSERT 0 1
```

```sql
DELETE FROM lab_staff2 WHERE staff_id = 1;
```

```
ERROR:  null value in column "assigned_to" of relation "lab_tickets2" violates not-null constraint
DETAIL:  Failing row contains (1, null).
CONTEXT:  SQL statement "UPDATE ONLY "public"."lab_tickets2" SET "assigned_to" = NULL WHERE $1 OPERATOR(pg_catalog.=) "assigned_to""
```

The action tried to set `NULL`, and `NOT NULL` refused it. The `CONTEXT` line shows
how PostgreSQL implements the action: an internal `UPDATE` on the child table, which
is exactly what `SET NULL` means. The table definition
accepted the contradiction; it only fails when it's used.

**9.** Part 2's `lab_cats` / `lab_items` → the item's `cat` becomes `KEYB`.

**10.** Part 3's two composite-key tables: `(1, NULL)` accepted under the default,
refused under `MATCH FULL` with `MATCH FULL does not allow mixing of null and nonnull
key values`.

**11.** Part 4's `lab_def` → `condeferrable t`, `condeferred t`; `CHECK … DEFERRABLE`
→ `ERROR:  misplaced DEFERRABLE clause`.

**12.**
```sql
DROP TABLE lab_publishers;
```

```
ERROR:  cannot drop table lab_publishers because other objects depend on it
DETAIL:  constraint lab_titles_publisher_id_fkey on table lab_titles depends on table lab_publishers
HINT:  Use DROP ... CASCADE to drop the dependent objects too.
```

```sql
DROP TABLE lab_publishers CASCADE;
SELECT count(*) AS titles_still_there FROM lab_titles;
```

```
NOTICE:  drop cascades to constraint lab_titles_publisher_id_fkey on table lab_titles
DROP TABLE
 titles_still_there
--------------------
                  2
(1 row)
```

Only the foreign-key **constraint** was dropped; the titles remain (101 and 103).

### Section B

**13.**
```sql
SELECT conrelid::regclass AS child_table, conname, pg_get_constraintdef(oid) AS definition
FROM pg_constraint
WHERE contype = 'f' AND connamespace = 'public'::regnamespace AND conrelid::regclass::text NOT LIKE 'lab%'
ORDER BY conrelid::regclass::text, conname;
```

```
 child_table |              conname               |                                 definition
-------------+------------------------------------+----------------------------------------------------------------------------
 categories  | categories_parent_category_id_fkey | FOREIGN KEY (parent_category_id) REFERENCES categories(category_id)
 employees   | employees_manager_id_fkey          | FOREIGN KEY (manager_id) REFERENCES employees(employee_id)
 order_items | order_items_order_id_fkey          | FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE
 order_items | order_items_product_id_fkey        | FOREIGN KEY (product_id) REFERENCES products(product_id)
 orders      | orders_customer_id_fkey            | FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
 orders      | orders_employee_id_fkey            | FOREIGN KEY (employee_id) REFERENCES employees(employee_id)
 payments    | payments_order_id_fkey             | FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE
 products    | products_category_id_fkey          | FOREIGN KEY (category_id) REFERENCES categories(category_id)
 products    | products_supplier_id_fkey          | FOREIGN KEY (supplier_id) REFERENCES suppliers(supplier_id)
 reviews     | reviews_customer_id_fkey           | FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
 reviews     | reviews_product_id_fkey            | FOREIGN KEY (product_id) REFERENCES products(product_id) ON DELETE CASCADE
(11 rows)
```

No action shown means the default, `NO ACTION`.

**14.**
```sql
SELECT (SELECT count(*) FROM order_items WHERE order_id = 41) AS lines_cascaded,
       (SELECT count(*) FROM payments WHERE order_id = 41) AS payments_cascaded;
```

```
 lines_cascaded | payments_cascaded
----------------+-------------------
              2 |                 1
(1 row)
```

The order, its 2 lines and its 1 payment: 4 rows, reported as `DELETE 1`. Nothing
references `order_items` or `payments`, so the cascade stops there.

**15.** Customer 13 (Daniel) has no orders and no reviews, so the delete would succeed:
nothing references him. Customer 1 (Anna) has orders and reviews, both `NO ACTION`, so
it would fail with `violates foreign key constraint "orders_customer_id_fkey"`
(whichever constraint is checked first is reported). Check with:
```sql
SELECT c.customer_id,
       (SELECT count(*) FROM orders o WHERE o.customer_id = c.customer_id)  AS orders,
       (SELECT count(*) FROM reviews r WHERE r.customer_id = c.customer_id) AS reviews
FROM customers c WHERE c.customer_id IN (1, 13) ORDER BY 1;
```

```
 customer_id | orders | reviews
-------------+--------+---------
           1 |      6 |       4
          13 |      0 |       0
(2 rows)
```

**16.**
```sql
SELECT (SELECT count(*) FROM orders o WHERE NOT EXISTS (SELECT 1 FROM customers c WHERE c.customer_id = o.customer_id)) AS orphan_orders,
       (SELECT count(*) FROM order_items oi WHERE NOT EXISTS (SELECT 1 FROM products p WHERE p.product_id = oi.product_id)) AS orphan_lines,
       (SELECT count(*) FROM reviews r WHERE NOT EXISTS (SELECT 1 FROM products p WHERE p.product_id = r.product_id)) AS orphan_reviews;
```

```
 orphan_orders | orphan_lines | orphan_reviews
---------------+--------------+----------------
             0 |            0 |              0
(1 row)
```

Zero, guaranteed by the foreign keys. The business orphan is review 21: Ingrid
reviewed a product she never **bought** (Day 29). A foreign key checks "the product
exists", not "this customer bought it"; that's a rule across two other tables, which
only a trigger (Day 94) or application logic can enforce.

**17.**
```sql
SELECT tablename, indexname, indexdef FROM pg_indexes
WHERE schemaname = 'public' AND tablename IN ('orders', 'order_items', 'payments', 'reviews', 'products', 'employees', 'categories')
ORDER BY tablename, indexname;
```

```
  tablename  |              indexname              |                                                     indexdef
-------------+-------------------------------------+------------------------------------------------------------------------------------------------------------------
 categories  | categories_category_name_key        | CREATE UNIQUE INDEX categories_category_name_key ON public.categories USING btree (category_name)
 categories  | categories_pkey                     | CREATE UNIQUE INDEX categories_pkey ON public.categories USING btree (category_id)
 employees   | employees_email_key                 | CREATE UNIQUE INDEX employees_email_key ON public.employees USING btree (email)
 employees   | employees_pkey                      | CREATE UNIQUE INDEX employees_pkey ON public.employees USING btree (employee_id)
 order_items | order_items_order_id_product_id_key | CREATE UNIQUE INDEX order_items_order_id_product_id_key ON public.order_items USING btree (order_id, product_id)
 order_items | order_items_pkey                    | CREATE UNIQUE INDEX order_items_pkey ON public.order_items USING btree (order_item_id)
 orders      | orders_pkey                         | CREATE UNIQUE INDEX orders_pkey ON public.orders USING btree (order_id)
 payments    | payments_pkey                       | CREATE UNIQUE INDEX payments_pkey ON public.payments USING btree (payment_id)
 products    | products_pkey                       | CREATE UNIQUE INDEX products_pkey ON public.products USING btree (product_id)
 reviews     | reviews_pkey                        | CREATE UNIQUE INDEX reviews_pkey ON public.reviews USING btree (review_id)
 reviews     | reviews_product_id_customer_id_key  | CREATE UNIQUE INDEX reviews_product_id_customer_id_key ON public.reviews USING btree (product_id, customer_id)
(11 rows)
```

Of the 11 foreign keys, only `order_items.order_id` and `reviews.product_id` lead an
index, and only because they're the first column of a unique constraint. The other
nine (`orders.customer_id`, `orders.employee_id`, `order_items.product_id`,
`payments.order_id`, `reviews.customer_id`, `products.category_id`,
`products.supplier_id`, `categories.parent_category_id`, `employees.manager_id`) have
none. Fine at this size; a list of indexes to add on a large system (Day 74).

**18.**
```sql
CREATE TABLE lab_students (student_id integer PRIMARY KEY, name text NOT NULL);
CREATE TABLE lab_courses (course_id integer PRIMARY KEY, title text NOT NULL);
CREATE TABLE lab_enrolments (
    student_id integer REFERENCES lab_students ON DELETE CASCADE,
    course_id  integer REFERENCES lab_courses  ON DELETE CASCADE,
    PRIMARY KEY (student_id, course_id)
);
INSERT INTO lab_students VALUES (1, 'Ana');
INSERT INTO lab_students VALUES (2, 'Ben');
INSERT INTO lab_courses VALUES (10, 'SQL');
INSERT INTO lab_courses VALUES (20, 'Python');
INSERT INTO lab_enrolments VALUES (1, 10);
INSERT INTO lab_enrolments VALUES (1, 20);
INSERT INTO lab_enrolments VALUES (2, 10);
DELETE FROM lab_courses WHERE course_id = 10;
SELECT * FROM lab_enrolments;
```

```
CREATE TABLE
CREATE TABLE
CREATE TABLE
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
DELETE 1
 student_id | course_id
------------+-----------
          1 |        20
(1 row)
```

Deleting the SQL course removed both of its enrolments. The students remain. A link
table's rows are facts *about* both parents, so cascading from each is natural.

**Clean up:**
```sql
DROP TABLE lab_books, lab_customers, lab_orders, lab_order_items, lab_staff, lab_tickets,
           lab_cats, lab_items, lab_pair_parent, lab_pair_child, lab_pair_child_full, lab_def,
           lab_titles, lab_staff2, lab_tickets2, lab_students, lab_courses, lab_enrolments;
```

```
DROP TABLE
```

Listing parents and children together in one `DROP` works; PostgreSQL drops them in a
valid order.

### Section C

**19.** It's a **superkey** (it contains the key `customer_id`) but not a candidate key:
it isn't minimal, since `customer_id` alone is already unique (Day 56).

**20.** `SELECT setval(pg_get_serial_sequence('table', 'id'), (SELECT max(id) FROM table));`
→ the next automatic ID is 11 (Day 54).

**21.**
```sql
SELECT first_name, department, salary,
       round(avg(salary) OVER d, 2) AS dept_avg,
       rank() OVER (d ORDER BY salary DESC) AS rank_in_dept
FROM employees
WINDOW d AS (PARTITION BY department)
ORDER BY department, rank_in_dept;
```
→ 12 rows (Day 50).

**22.**
```sql
SELECT g::date AS d, to_char(g, 'FMDay') AS weekday
FROM generate_series(DATE '2025-01-01', DATE '2025-01-07', interval '1 day') AS g;
```

```
     d      |  weekday
------------+-----------
 2025-01-01 | Wednesday
 2025-01-02 | Thursday
 2025-01-03 | Friday
 2025-01-04 | Saturday
 2025-01-05 | Sunday
 2025-01-06 | Monday
 2025-01-07 | Tuesday
(7 rows)
```

### Section D

**23.** Account → users: `RESTRICT` (or no action). Closing an account is a business
process (export, retention), not a cascade. User → sessions: `CASCADE`, since sessions
are meaningless without the user. User → invoices: `RESTRICT`, because invoices are
legal records; deactivate (soft-delete) the user instead. Project → tasks: `CASCADE`
if a deleted project's tasks are truly disposable, otherwise `RESTRICT` with an
archive flow. Task → assignee: `SET NULL`, so the task survives, unassigned, when the
person leaves.

**24.** Deleting a parent requires checking (or, with `CASCADE`, finding and deleting)
every child row with that key. Without an index on the child's foreign-key column,
each such check is a **full scan of the child table**. With `CASCADE`, each deleted
child may in turn be a parent, so the scans multiply down the tree: deleting one
customer scans all orders, then all order lines for each deleted order, and so on. An
index on each foreign-key column turns every scan into a quick lookup.

**25.** With immediate checking, the first `INSERT` (A pointing at B) fails because B
doesn't exist yet, and inserting B first fails the same way. `DEFERRABLE INITIALLY
DEFERRED` postpones the check to the **end of the transaction**: insert A and B inside
one transaction, and the check runs only at commit, when both exist. Day 82 shows it
working. (An alternative without deferral: insert A with `spouse_id` `NULL`, insert B
pointing at A, then update A, using three statements and a nullable column.)

---

## Day 57 Checklist

- [ ] I can declare single-column and composite foreign keys and read their errors from both sides
- [ ] I know the referenced columns must be a primary key or unique
- [ ] **I choose `ON DELETE` actions deliberately: `NO ACTION`/`RESTRICT`, `CASCADE`, `SET NULL`**
- [ ] I know a cascade is silent and recursive
- [ ] I know `NULL`s escape foreign keys unless I add `NOT NULL` (or `MATCH FULL` for composites)
- [ ] I can write a safe single-row `DELETE … WHERE` and `UPDATE … WHERE`
- [ ] I know what `DEFERRABLE` means, and that its demo needs transactions (Day 82)
- [ ] I know foreign keys don't create indexes, and why that matters
- [ ] I can list foreign keys from `pg_constraint`

---

## What's next

**Day 58 — Checkpoint 10.** No new concepts. You'll design and build a small schema
from scratch with everything from Days 53–57: types, defaults, identity, `NOT NULL`,
`UNIQUE`, `CHECK`, primary and foreign keys with deliberate actions. Then 50
problems test each rule by trying to break it.
