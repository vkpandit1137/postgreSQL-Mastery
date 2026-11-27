# Day 59 — `INSERT` in Depth: Many Rows, Query Results, `RETURNING` and `COPY`

> **Phase** 7 · DDL & Data Modeling
> **Level** Intermediate
> **Time** 120–150 minutes
> **Prerequisites** Days 01–58
> **New concepts** Multi-row `VALUES` · statement atomicity (one bad row rejects the whole statement) · `INSERT … SELECT` (snapshots, test data with `generate_series`, "insert if missing" with `NOT EXISTS`) · `DEFAULT VALUES` · `RETURNING` (generated IDs, `*`, expressions) · data-modifying CTEs (`WITH … INSERT … RETURNING`) · `COPY … FROM STDIN` / `TO STDOUT` (text and CSV, `NULL` handling, `HEADER`, `HEADER MATCH`) · `COPY` stops at the first error · server-side `COPY` vs psql's `\copy` · bulk-loading performance

> ⏱ Run `SET timezone = 'UTC';` first.

---

## Why this matters

Until now you've written one row per statement. Real systems load data at every
scale:

- an application inserts an order **and** its lines, and needs the new order's ID
  back immediately;
- a nightly job copies yesterday's sales into a reporting table;
- a migration moves ten million rows from an old table to a new one;
- someone hands you a 2 GB CSV export and asks for it "in the database by lunch".

Each has a right tool, and the difference between the wrong and right one is often
**30× to 100×** in speed. The `datasets/02_data.sql` file you ran on Day 3 uses
today's first tool, nine multi-row `INSERT`s, and you can now read it line by line.

---

## Part 1 — Many rows in one statement

```sql
CREATE TABLE lab_products (
    product_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku        text NOT NULL UNIQUE,
    name       text NOT NULL,
    price      numeric(10,2) NOT NULL CHECK (price >= 0),
    in_stock   boolean NOT NULL DEFAULT true
);
```

```
CREATE TABLE
```

```sql
INSERT INTO lab_products (sku, name, price) VALUES ('A-1', 'Pen', 1.50), ('A-2', 'Pencil', 0.80), ('A-3', 'Eraser', 0.60);
```

```
INSERT 0 3
```

`VALUES` takes any number of parenthesised rows, separated by commas. The tag says
`INSERT 0 3`: three rows, one statement. Every row must have the same number of
values:

```sql
INSERT INTO lab_products (sku, name) VALUES ('E-3', 'No price'), ('E-4');
```

```
ERROR:  VALUES lists must all be the same length
LINE 1: ...ab_products (sku, name) VALUES ('E-3', 'No price'), ('E-4');
                                                                ^
```

### One bad row rejects the whole statement

```sql
INSERT INTO lab_products (sku, name, price) VALUES ('B-1', 'Ruler', 2.00), ('B-2', 'Glue', -1), ('B-3', 'Tape', 3.10);
```

```
ERROR:  new row for relation "lab_products" violates check constraint "lab_products_price_check"
DETAIL:  Failing row contains (5, B-2, Glue, -1.00, t).
```

```sql
SELECT product_id, sku, name, price FROM lab_products ORDER BY product_id;
```

```
 product_id | sku |  name  | price
------------+-----+--------+-------
          1 | A-1 | Pen    |  1.50
          2 | A-2 | Pencil |  0.80
          3 | A-3 | Eraser |  0.60
(3 rows)
```

Ruler (the first row) and Tape (after the bad row) are **not** there either. A single
SQL statement is **atomic**: it succeeds completely or has no effect. You get that
guarantee without writing any transaction code; Day 82 extends it to groups of
statements. Note the failing row's ID, 5: Ruler took 4 and Glue took 5 before the
statement failed, so those numbers are gone (Day 54's gaps).

Values are converted to the column types where possible (`'12.5'` becomes
`12.50`), and the statement fails if any value can't be (`'cheap'` → `invalid input
syntax for type numeric`).

---

## Part 2 — `RETURNING`: get back what the database generated

```sql
INSERT INTO lab_products (sku, name, price) VALUES ('B-1', 'Ruler', 2.00), ('B-3', 'Tape', 3.10)
RETURNING product_id, sku;
```

```
 product_id | sku
------------+-----
          6 | B-1
          7 | B-3
(2 rows)

INSERT 0 2
```

`RETURNING` makes an `INSERT` output the rows it inserted, like a `SELECT`. The docs:
it is *"primarily useful for obtaining values that were supplied by defaults, such as
a serial sequence number. However, any expression using the table's columns is
allowed."* The result rows come first, then the command tag.

```sql
INSERT INTO lab_products (sku, name, price, in_stock) VALUES ('C-1', 'Stapler', 7.25, DEFAULT), ('C-2', 'Folder', 1.10, false)
RETURNING *;
```

```
 product_id | sku |  name   | price | in_stock
------------+-----+---------+-------+----------
          8 | C-1 | Stapler |  7.25 | t
          9 | C-2 | Folder  |  1.10 | f
(2 rows)

INSERT 0 2
```

```sql
INSERT INTO lab_products (sku, name, price) VALUES ('D-1', 'Marker', 1.99)
RETURNING product_id, price * 1.2 AS price_with_vat;
```

```
 product_id | price_with_vat
------------+----------------
         10 |          2.388
(1 row)

INSERT 0 1
```

Without `RETURNING`, an application that needs the new ID would have to run a second
query, and "the latest ID" can belong to **another** session's insert. `RETURNING`
gives each session exactly its own rows, in one round trip. (`currval()`, Day 54, is
also session-safe but needs a second statement and knowledge of the sequence's name.)
It's 🐘 PostgreSQL-specific: SQL Server uses `OUTPUT`, Oracle `RETURNING … INTO` in
PL/SQL, and MySQL has `LAST_INSERT_ID()`.

### `DEFAULT VALUES`

For a table where every column has a default (or is an identity), there's nothing to
list:

```sql
CREATE TABLE lab_events (
    event_id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    happened_at timestamptz NOT NULL DEFAULT now(),
    kind        text NOT NULL DEFAULT 'ping'
);
INSERT INTO lab_events DEFAULT VALUES RETURNING event_id, kind;
```

```
CREATE TABLE
 event_id | kind
----------+------
        1 | ping
(1 row)

INSERT 0 1
```

---

## Part 3 — `INSERT … SELECT`: insert the result of a query

Instead of `VALUES`, an `INSERT` can take **any query**. Its columns are matched to the
insert's column list by **position**.

### A reporting snapshot

```sql
CREATE TABLE lab_customer_totals (
    customer_id integer PRIMARY KEY,
    full_name   text NOT NULL,
    orders      integer NOT NULL,
    goods       numeric(12,2) NOT NULL
);
INSERT INTO lab_customer_totals (customer_id, full_name, orders, goods)
SELECT c.customer_id, c.first_name || ' ' || c.last_name, count(DISTINCT o.order_id),
       sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id = o.order_id
GROUP  BY c.customer_id, c.first_name, c.last_name;
```

```
CREATE TABLE
INSERT 0 20
```

```sql
SELECT * FROM lab_customer_totals ORDER BY goods DESC LIMIT 3;
```

```
 customer_id |    full_name    | orders |  goods
-------------+-----------------+--------+---------
           3 | Emily Carter    |      7 | 5624.98
          20 | Fatima Al-Sayed |      3 | 4854.10
           6 | James Wilson    |      6 | 4494.21
(3 rows)
```

Twenty rows computed and stored in one statement. Everything you learned in Phases 2–6
can feed an `INSERT`. Such a table is a **snapshot**: it doesn't change when
`orders` changes. Day 90's materialized views are the managed version of this idea.

### Atomic here too

```sql
INSERT INTO lab_customer_totals (customer_id, full_name, orders, goods)
SELECT c.customer_id, c.first_name, 0, 0 FROM customers c;
```

```
ERROR:  duplicate key value violates unique constraint "lab_customer_totals_pkey"
DETAIL:  Key (customer_id)=(1) already exists.
```

The first of 24 rows clashed with an existing key, so **none** of the 24 went in,
including the 4 customers who weren't in the table yet.

### "Insert the ones that are missing"

```sql
INSERT INTO lab_customer_totals (customer_id, full_name, orders, goods)
SELECT c.customer_id, c.first_name || ' ' || c.last_name, 0, 0
FROM   customers c
WHERE  NOT EXISTS (SELECT 1 FROM lab_customer_totals t WHERE t.customer_id = c.customer_id);
```

```
INSERT 0 4
```

Day 38's anti-join, used to insert only the 4 customers without orders. ⚠️ It's safe
for one session at a time; two sessions running it simultaneously can both see
"missing" and both insert. Day 61's `ON CONFLICT` closes that gap.

### Generating test data

`generate_series` plus a little arithmetic makes realistic test data quickly:

```sql
CREATE TABLE lab_readings (
    reading_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sensor     text NOT NULL,
    taken_at   timestamptz NOT NULL,
    value      numeric(6,2) NOT NULL
);
INSERT INTO lab_readings (sensor, taken_at, value)
SELECT 'sensor-' || (n % 3 + 1),
       TIMESTAMPTZ '2025-01-01 00:00+00' + n * interval '1 hour',
       round((20 + 5 * sin(n / 6.0))::numeric, 2)
FROM   generate_series(0, 99) AS g(n);
```

```
CREATE TABLE
INSERT 0 100
```

```sql
SELECT sensor, count(*), min(taken_at), max(value) FROM lab_readings GROUP BY sensor ORDER BY sensor;
```

```
  sensor  | count |          min           |  max
----------+-------+------------------------+-------
 sensor-1 |    34 | 2025-01-01 00:00:00+00 | 24.99
 sensor-2 |    33 | 2025-01-01 01:00:00+00 | 25.00
 sensor-3 |    33 | 2025-01-01 02:00:00+00 | 25.00
(3 rows)
```

A hundred hourly readings across three sensors: change `99` to `9999999` for ten
million. This is how `datasets/90_bigdata.sql` builds the Phase 9 tables.

### Parent and children in one statement: data-modifying CTEs

Day 41 mentioned that a CTE can contain an `INSERT`. With `RETURNING`, the parent's new
ID flows straight into the children:

```sql
CREATE TABLE lab_orders (order_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, customer text NOT NULL);
CREATE TABLE lab_lines (
    order_id bigint NOT NULL REFERENCES lab_orders,
    line_no  int NOT NULL,
    item     text NOT NULL,
    PRIMARY KEY (order_id, line_no)
);
```

```
CREATE TABLE
CREATE TABLE
```

```sql
WITH new_order AS (
    INSERT INTO lab_orders (customer) VALUES ('Ana') RETURNING order_id
)
INSERT INTO lab_lines (order_id, line_no, item)
SELECT new_order.order_id, l.line_no, l.item
FROM   new_order CROSS JOIN (VALUES (1, 'Pen'), (2, 'Ruler')) AS l(line_no, item)
RETURNING order_id, line_no, item;
```

```
 order_id | line_no | item
----------+---------+-------
        1 |       1 | Pen
        1 |       2 | Ruler
(2 rows)

INSERT 0 2
```

One statement, so it's atomic: if a line failed, the order would vanish too. The
`(VALUES …) AS l(…)` is Day 39's `VALUES` as a table.

---

## Part 4 — `COPY`: the bulk-loading command

`COPY` moves data between a table and a stream of text (or binary) **in one command**.
The docs: it *"is optimized for loading large numbers of rows; it is less flexible
than `INSERT`, but incurs significantly less overhead for large data loads."*

### From the input stream: text format

```sql
CREATE TABLE lab_copy (id integer PRIMARY KEY, name text NOT NULL, note text);
COPY lab_copy (id, name, note) FROM STDIN;
1	Alpha	first
2	Beta	\N
\.
SELECT * FROM lab_copy;
```

```
CREATE TABLE
COPY 2
 id | name  | note
----+-------+-------
  1 | Alpha | first
  2 | Beta  | ␀
(2 rows)
```

`FROM STDIN` reads the rows that follow in the script, until a line containing just
`\.`. The default **text** format separates columns with a **tab** and writes `NULL`
as `\N`. (Type the tabs as real tab characters; spaces won't work.)

### CSV

```sql
COPY lab_copy (id, name, note) FROM STDIN (FORMAT csv);
3,Gamma,"has, a comma"
4,Delta,
\.
SELECT * FROM lab_copy ORDER BY id;
```

```
COPY 2
 id | name  |     note
----+-------+--------------
  1 | Alpha | first
  2 | Beta  | ␀
  3 | Gamma | has, a comma
  4 | Delta | ␀
(4 rows)
```

CSV quotes values that contain commas, and an **unquoted empty** field means `NULL`.
`COPY … TO STDOUT` writes data out; the source can be any query:

```sql
COPY (SELECT id, name, note FROM lab_copy ORDER BY id) TO STDOUT (FORMAT csv, HEADER);
```

```
id,name,note
1,Alpha,first
2,Beta,
3,Gamma,"has, a comma"
4,Delta,
```

### `COPY` stops at the first error, and loads nothing

```sql
COPY lab_copy (id, name, note) FROM STDIN (FORMAT csv);
5,Epsilon,ok
3,Duplicate,boom
6,Zeta,ok
\.
```

```
ERROR:  duplicate key value violates unique constraint "lab_copy_pkey"
DETAIL:  Key (id)=(3) already exists.
CONTEXT:  COPY lab_copy, line 2
```

```sql
SELECT count(*) FROM lab_copy;
```

```
 count
-------
     4
(1 row)
```

Still 4: `Epsilon`, on the line **before** the error, isn't there. The docs explain
that rows loaded before the error *"will not be visible or accessible, but they still
occupy disk space"*: a failed load of a huge file leaves wasted space that `VACUUM`
cleans up (Day 85). The `CONTEXT` line tells you exactly which input line failed. Fix
it and rerun the whole file.

### Files: server-side `COPY` vs psql's `\copy`

`COPY table FROM '/path/file.csv'` makes the **database server** open the file, on
the server's machine, with the server's permissions, and is allowed only for superusers
or members of `pg_read_server_files` / `pg_write_server_files`. psql's **`\copy`** looks
the same but reads and writes files **on your machine**, sending the data over the
connection. On a managed cloud database you can't touch the server's disk, so
`\copy` is what you'll use.

```sql
\copy (SELECT category_id, category_name FROM categories ORDER BY category_id) TO '/tmp/lab_categories.csv' WITH (FORMAT csv, HEADER)
```

```
COPY 10
```

```sql
CREATE TABLE lab_cat_import (category_id integer PRIMARY KEY, category_name text NOT NULL);
\copy lab_cat_import FROM '/tmp/lab_categories.csv' WITH (FORMAT csv, HEADER MATCH)
SELECT count(*) FROM lab_cat_import;
```

```
CREATE TABLE
COPY 10
 count
-------
    10
(1 row)
```

(`/tmp` works on macOS and Linux; on Windows use a path such as
`'C:/Users/you/lab_categories.csv'`.) `\copy` is a psql meta-command, so it's written
on **one line** with no semicolon. `HEADER` on input just skips the first line;
`HEADER MATCH` also checks that its column names match the table's, which protects
you from loading a file whose columns are in a different order:

```sql
CREATE TABLE lab_cat_wrong (id integer, name text);
\copy lab_cat_wrong FROM '/tmp/lab_categories.csv' WITH (FORMAT csv, HEADER MATCH)
```

```
CREATE TABLE
ERROR:  column name mismatch in header line field 1: got "category_id", expected "id"
CONTEXT:  COPY lab_cat_wrong, line 1: "category_id,category_name"
```

---

## Part 5 — How fast is each method?

Measured on the machine used to write this file (your numbers will differ; the ratios
won't by much):

| Method | Rows | Time |
|---|---|---|
| 20,000 separate single-row `INSERT`s (a script, one statement each) | 20,000 | ≈ 1.6 s |
| 20 multi-row `INSERT`s of 1,000 rows each | 20,000 | ≈ 0.05 s |
| `INSERT … SELECT … FROM generate_series` (all inside the server) | 200,000 | ≈ 0.36 s |
| `\copy … FROM` a CSV file | 200,000 | ≈ 0.10 s |

Why single-row inserts are so slow:

1. **One statement = one round trip.** The client sends, waits and receives 20,000
   times. Over a real network (say 1 ms each), that alone is 20 seconds.
2. **One statement = one transaction** in autocommit mode, and each commit must be
   flushed to disk before it's confirmed (the write-ahead log, Day 100). The docs' first
   bulk-loading advice is to group many inserts into one transaction (Day 82).
3. **One statement = one parse and plan.** Multi-row `INSERT` and `COPY` pay that once.

The docs' "Populating a Database" chapter lists the rest of the toolkit: use `COPY`;
load **before** creating indexes and foreign keys, then add them (checking in bulk is
faster than row by row); and run `ANALYZE` afterwards (Day 78).

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Expecting a multi-row insert to keep the good rows | One bad row rejects them all | Validate first, or load into a staging table and clean |
| 2 | `INSERT … SELECT` without a column list | Columns matched by position; silently wrong if the order differs | Always list the target columns |
| 3 | "Insert if missing" with `NOT EXISTS` under concurrency | Two sessions can both insert | `ON CONFLICT DO NOTHING` (Day 61) |
| 4 | Fetching the new ID with `SELECT max(id)` | Returns another session's row under load | `RETURNING` |
| 5 | Row-by-row inserts for bulk data | 30–100× slower | Multi-row `VALUES`, `COPY` |
| 6 | Server-side `COPY … FROM '/file'` as a normal user | Permission denied; file must be on the **server** | `\copy` (client side) |
| 7 | Tabs vs spaces in text-format `COPY` | Columns misaligned | Use CSV, or real tabs |
| 8 | CSV empty field vs empty string | Unquoted empty = `NULL`; `""` = empty string | Know which your file uses |
| 9 | Loading a CSV whose columns are in another order | Data in the wrong columns | `HEADER MATCH`, or an explicit column list |
| 10 | A failed huge `COPY` | Space used by invisible rows | Fix the file and rerun; `VACUUM` reclaims the space (Day 85) |

---

## Interview angles

- **Junior**: "How do you insert several rows at once?" → Multi-row `VALUES (…), (…)`,
  or `INSERT … SELECT`.
- **Mid**: "How do you get the ID of the row you just inserted?" → `INSERT … RETURNING
  id`. Explain why `max(id)` is wrong and why `currval` needs care.
- **Mid**: "Load a 5 GB CSV into PostgreSQL." → `COPY`/`\copy` with `FORMAT csv`,
  into a table without secondary indexes (add them after), possibly a staging table
  for validation, then `ANALYZE`.
- **Senior**: "Why are row-by-row inserts slow, and what would you change in the
  application?" → Round trips, per-statement commits (WAL flushes) and parse/plan
  overhead. Batch rows (multi-row `VALUES` or `COPY`), wrap batches in a transaction,
  and use prepared statements.
- **Senior**: "Insert an order and its lines atomically in one round trip." → A
  data-modifying CTE with `RETURNING` (Part 3), or a transaction (Day 82).

### 🏢 Reported in real interviews

- **Amazon, Google** (reported, "optimise this slow job"): bulk-load and batch-insert
  questions appear inside performance troubleshooting. The table in Part 5 is the
  evidence to cite.
- **Databricks** (reported, data-engineering loop): moving data between systems
  efficiently, i.e. bulk formats (`COPY`, CSV vs binary) versus row-at-a-time APIs.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| transaction | A group of statements that succeed or fail as one unit — all of them happen, or none do. | — | Day 82 |
| VACUUM / autovacuum | PostgreSQL’s clean-up process: it reclaims the space left by updated and deleted rows; autovacuum runs it automatically. | `SELECT relname, last_autovacuum FROM pg_stat_user_tables;` | Day 85 |
| WAL | The write-ahead log: every change is recorded here first, so the database can recover after a crash. | — | Day 100 |
| prepared statement | A query parsed once and then executed many times with different parameter values. | — | Day 99 |
| upsert (`ON CONFLICT`) | "Insert, or update if it already exists" in one statement. | — | Day 61 |

---

## Practice

> **Available:** everything from Days 1–58, plus multi-row `VALUES`, `INSERT … SELECT`,
> `DEFAULT VALUES`, `RETURNING`, data-modifying CTEs, `COPY … FROM STDIN` / `TO STDOUT`,
> and `\copy`.
>
> **Not available:** `ON CONFLICT`, `UPDATE … FROM`, `DELETE … USING`, transactions,
> indexes.

### Section A — Drill (new concept only)

1. Create `lab_tags (tag_id identity primary key, name unique text, colour text default
   'grey')` and insert four tags in one statement.
2. Insert three tags in one statement where the second duplicates an existing name. How
   many rows went in?
3. Insert two tags and return their IDs and names.
4. Insert one tag using `DEFAULT` for its colour and return the whole row.
5. Insert a tag and return its name in upper case as `shout`.
6. Create a table where every column has a default or is an identity, and insert into it
   twice with `DEFAULT VALUES`.
7. Copy every **product** (ID, name, price) into a new `lab_price_list` table with
   `INSERT … SELECT`. How many rows?
8. Try to copy them all again. Then insert only the missing ones.
9. Generate 50 rows of test data with `generate_series` and check them with a `GROUP BY`.
10. Try a `VALUES` list with rows of different lengths, and a value that can't be
    converted. Read both errors.
11. Load three rows with `COPY … FROM STDIN` in CSV format, one of them with a `NULL`.
12. Load a CSV where the second row breaks a constraint. How many rows are in the table
    afterwards?

### Section B — Combination (with Days 01–58)

13. With one statement, create an order for customer `'Ben'` and three lines, returning
    the lines.
14. Export the `lab_tags` table to the screen as CSV with a header.
15. Export `suppliers` (ID, name, country) to a CSV file with `\copy`, import it into a
    new table with `HEADER MATCH`, and compare row counts.
16. Build `lab_monthly_sales (month date primary key, orders, goods)` for 2024 with one
    `INSERT … SELECT`, then find the best month from the new table.
17. Archive: copy every order placed before April 2024 (ID, customer, date, status) into
    `lab_order_archive`, keeping the original IDs. How many rows?
18. Copy `lab_products` into `lab_products_copy` (an `ALWAYS` identity table) **keeping
    the IDs**, then make sure the next automatic ID won't collide.

### Section C — Recall (Days 44, 52, 56, 58)

19. (Day 58) A `lab_loans` row has `returned_on` `NULL`. Which constraint might you
    expect to reject it, and why doesn't it?
20. (Day 56) Insert a row into a table with a `uuid` primary key defaulting to
    `gen_random_uuid()`, and confirm the stored size of the key.
21. (Day 52) Customers acquired per first-order quarter, with a running total.
22. (Day 44) Each category's most expensive product, with `LEFT JOIN LATERAL`, all
    categories shown.

### Section D — Challenge

23. Explain the 30× gap between 20,000 single-row inserts and 20 multi-row inserts.
    Which of the three causes would grow most on a cross-region connection?
24. A 10-million-row `COPY` fails at line 9,999,999. What's in the table, what disk space
    has been used, and what do you do?
25. Why is `RETURNING` safer than `SELECT max(id)` and more convenient than `currval()`
    in an application with many concurrent users?

---

## Solutions

### Section A

**1.**
```sql
CREATE TABLE lab_tags (
    tag_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name   text NOT NULL UNIQUE,
    colour text NOT NULL DEFAULT 'grey'
);
INSERT INTO lab_tags (name, colour) VALUES ('urgent', 'red'), ('later', 'blue'), ('idea', 'green'), ('misc', DEFAULT);
```

```
CREATE TABLE
INSERT 0 4
```

**2.**
```sql
INSERT INTO lab_tags (name) VALUES ('bug'), ('urgent'), ('docs');
```

```
ERROR:  duplicate key value violates unique constraint "lab_tags_name_key"
DETAIL:  Key (name)=(urgent) already exists.
```

```sql
SELECT count(*) FROM lab_tags;
```

```
 count
-------
     4
(1 row)
```

None: the duplicate `urgent` rejects the whole statement, so `bug` and `docs` aren't
there either.

**3.**
```sql
INSERT INTO lab_tags (name) VALUES ('bug'), ('docs') RETURNING tag_id, name;
```

```
 tag_id | name
--------+------
      7 | bug
      8 | docs
(2 rows)

INSERT 0 2
```

The IDs skip the numbers consumed by problem 2's failed statement.

**4.**
```sql
INSERT INTO lab_tags (name, colour) VALUES ('perf', DEFAULT) RETURNING *;
```

```
 tag_id | name | colour
--------+------+--------
      9 | perf | grey
(1 row)

INSERT 0 1
```

**5.**
```sql
INSERT INTO lab_tags (name) VALUES ('security') RETURNING upper(name) AS shout;
```

```
  shout
----------
 SECURITY
(1 row)

INSERT 0 1
```

**6.**
```sql
CREATE TABLE lab_pings (ping_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, at timestamptz NOT NULL DEFAULT now());
INSERT INTO lab_pings DEFAULT VALUES;
INSERT INTO lab_pings DEFAULT VALUES;
SELECT count(*) FROM lab_pings;
```

```
CREATE TABLE
INSERT 0 1
INSERT 0 1
 count
-------
     2
(1 row)
```

**7.**
```sql
CREATE TABLE lab_price_list (product_id integer PRIMARY KEY, product_name text NOT NULL, price numeric(10,2) NOT NULL);
INSERT INTO lab_price_list (product_id, product_name, price)
SELECT product_id, product_name, price FROM products;
```

```
CREATE TABLE
INSERT 0 25
```

**8.**
```sql
INSERT INTO lab_price_list (product_id, product_name, price)
SELECT product_id, product_name, price FROM products;
```

```
ERROR:  duplicate key value violates unique constraint "lab_price_list_pkey"
DETAIL:  Key (product_id)=(1) already exists.
```

```sql
INSERT INTO lab_price_list (product_id, product_name, price)
SELECT p.product_id, p.product_name, p.price
FROM   products p
WHERE  NOT EXISTS (SELECT 1 FROM lab_price_list l WHERE l.product_id = p.product_id);
```

```
INSERT 0 0
```

`INSERT 0 0`: nothing was missing. A statement that inserts zero rows is still a success.

**9.**
```sql
CREATE TABLE lab_visits (visit_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, page text NOT NULL, visited_on date NOT NULL);
INSERT INTO lab_visits (page, visited_on)
SELECT CASE WHEN n % 2 = 0 THEN '/home' ELSE '/pricing' END, DATE '2025-06-01' + n % 7
FROM   generate_series(1, 50) AS g(n);
SELECT page, count(*), min(visited_on), max(visited_on) FROM lab_visits GROUP BY page ORDER BY page;
```

```
CREATE TABLE
INSERT 0 50
   page   | count |    min     |    max
----------+-------+------------+------------
 /home    |    25 | 2025-06-01 | 2025-06-07
 /pricing |    25 | 2025-06-01 | 2025-06-07
(2 rows)
```

**10.**
```sql
INSERT INTO lab_tags (name, colour) VALUES ('a', 'red'), ('b');
```

```
ERROR:  VALUES lists must all be the same length
LINE 1: ...ERT INTO lab_tags (name, colour) VALUES ('a', 'red'), ('b');
                                                                  ^
```

```sql
INSERT INTO lab_visits (page, visited_on) VALUES ('/x', 'yesterday-ish');
```

```
ERROR:  invalid input syntax for type date: "yesterday-ish"
LINE 1: ... INTO lab_visits (page, visited_on) VALUES ('/x', 'yesterday...
                                                             ^
```

**11.**
```sql
CREATE TABLE lab_people (person_id integer PRIMARY KEY, name text NOT NULL, phone text);
COPY lab_people (person_id, name, phone) FROM STDIN (FORMAT csv);
1,Ana,+351-555-0100
2,Ben,
3,Cy,+44-555-0199
\.
SELECT * FROM lab_people ORDER BY person_id;
```

```
CREATE TABLE
COPY 3
 person_id | name |     phone
-----------+------+---------------
         1 | Ana  | +351-555-0100
         2 | Ben  | ␀
         3 | Cy   | +44-555-0199
(3 rows)
```

Ben's empty, unquoted phone field became `NULL`.

**12.**
```sql
COPY lab_people (person_id, name, phone) FROM STDIN (FORMAT csv);
4,Dee,
1,Ana again,
5,Eli,
\.
```

```
ERROR:  duplicate key value violates unique constraint "lab_people_pkey"
DETAIL:  Key (person_id)=(1) already exists.
CONTEXT:  COPY lab_people, line 2
```

```sql
SELECT count(*) FROM lab_people;
```

```
 count
-------
     3
(1 row)
```

Still 3. Dee (before the error) isn't visible, and Eli (after it) was never read.

### Section B

**13.**
```sql
WITH new_order AS (
    INSERT INTO lab_orders (customer) VALUES ('Ben') RETURNING order_id
)
INSERT INTO lab_lines (order_id, line_no, item)
SELECT new_order.order_id, l.line_no, l.item
FROM   new_order CROSS JOIN (VALUES (1, 'Glue'), (2, 'Tape'), (3, 'Folder')) AS l(line_no, item)
RETURNING order_id, line_no, item;
```

```
 order_id | line_no |  item
----------+---------+--------
        2 |       1 | Glue
        2 |       2 | Tape
        2 |       3 | Folder
(3 rows)

INSERT 0 3
```

**14.**
```sql
COPY (SELECT tag_id, name, colour FROM lab_tags ORDER BY tag_id) TO STDOUT (FORMAT csv, HEADER);
```

```
tag_id,name,colour
1,urgent,red
2,later,blue
3,idea,green
4,misc,grey
7,bug,grey
8,docs,grey
9,perf,grey
10,security,grey
```

**15.**
```sql
\copy (SELECT supplier_id, supplier_name, country FROM suppliers ORDER BY supplier_id) TO '/tmp/lab_suppliers.csv' WITH (FORMAT csv, HEADER)
CREATE TABLE lab_supplier_import (supplier_id integer PRIMARY KEY, supplier_name text NOT NULL, country text);
\copy lab_supplier_import FROM '/tmp/lab_suppliers.csv' WITH (FORMAT csv, HEADER MATCH)
SELECT (SELECT count(*) FROM suppliers) AS source_rows, (SELECT count(*) FROM lab_supplier_import) AS imported_rows;
```

```
COPY 6
CREATE TABLE
COPY 6
 source_rows | imported_rows
-------------+---------------
           6 |             6
(1 row)
```

Always reconcile a load: count the source and the target.

**16.**
```sql
CREATE TABLE lab_monthly_sales (month date PRIMARY KEY, orders integer NOT NULL, goods numeric(12,2) NOT NULL);
INSERT INTO lab_monthly_sales (month, orders, goods)
SELECT date_trunc('month', o.order_date)::date, count(DISTINCT o.order_id),
       sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))
FROM   orders o JOIN order_items oi ON oi.order_id = o.order_id
WHERE  o.order_date >= '2024-01-01' AND o.order_date < '2025-01-01'
GROUP  BY 1;
SELECT month, orders, goods FROM lab_monthly_sales ORDER BY goods DESC LIMIT 1;
```

```
CREATE TABLE
INSERT 0 12
   month    | orders |  goods
------------+--------+---------
 2024-10-01 |      4 | 4284.08
(1 row)
```

**17.**
```sql
CREATE TABLE lab_order_archive (order_id integer PRIMARY KEY, customer_id integer NOT NULL,
                                order_date date NOT NULL, status text NOT NULL);
INSERT INTO lab_order_archive (order_id, customer_id, order_date, status)
SELECT order_id, customer_id, order_date, status FROM orders WHERE order_date < '2024-04-01';
```

```
CREATE TABLE
INSERT 0 13
```

Here `order_id` is a plain `integer` key in the archive, so copying the IDs needs no
override. The archive must keep the original IDs, because other systems (and
`order_items`) refer to them.

**18.**
```sql
CREATE TABLE lab_products_copy (
    product_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku text NOT NULL UNIQUE, name text NOT NULL, price numeric(10,2) NOT NULL, in_stock boolean NOT NULL
);
INSERT INTO lab_products_copy (product_id, sku, name, price, in_stock) OVERRIDING SYSTEM VALUE
SELECT product_id, sku, name, price, in_stock FROM lab_products;
SELECT setval(pg_get_serial_sequence('lab_products_copy', 'product_id'), (SELECT max(product_id) FROM lab_products_copy));
```

```
CREATE TABLE
INSERT 0 8
 setval
--------
     10
(1 row)
```

`OVERRIDING SYSTEM VALUE` (Day 54) lets an `ALWAYS` identity accept the copied IDs;
`setval` then moves the sequence past them.

**Clean up:**
```sql
DROP TABLE lab_products, lab_events, lab_customer_totals, lab_readings, lab_lines, lab_orders,
           lab_copy, lab_cat_import, lab_cat_wrong, lab_tags, lab_pings, lab_price_list,
           lab_visits, lab_people, lab_supplier_import, lab_monthly_sales, lab_order_archive,
           lab_products_copy;
```

```
DROP TABLE
```

(The two CSV files in `/tmp` can be deleted with your file manager or `rm`.)

### Section C

**19.** `returned_after_loan CHECK (returned_on >= loaned_on)`. With `returned_on` `NULL`
the expression is unknown, and a `CHECK` only rejects **false** (Day 55). Here that's
intended: an open loan.

**20.**
```sql
CREATE TABLE lab_keys (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), label text);
INSERT INTO lab_keys (label) VALUES ('k') RETURNING pg_column_size(id) AS key_bytes;
DROP TABLE lab_keys;
```

```
CREATE TABLE
 key_bytes
-----------
        16
(1 row)

INSERT 0 1
DROP TABLE
```

**21.**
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

**22.**
```sql
SELECT k.category_name, t.product_name, t.price
FROM   categories k
LEFT JOIN LATERAL (SELECT product_name, price FROM products p
                   WHERE p.category_id = k.category_id ORDER BY price DESC LIMIT 1) t ON true
ORDER  BY k.category_id;
```

```
 category_name |             product_name              |  price
---------------+---------------------------------------+---------
 Electronics   | Tablet 10                             |  429.00
 Computers     | ␀                                     |       ␀
 Laptops       | Laptop Pro 14                         | 1899.00
 Phones        | Smartphone X                          |  999.00
 Home & Living | ␀                                     |       ␀
 Kitchen       | Coffee Maker                          |  129.99
 Furniture     | Standing Desk                         |  499.00
 Books         | ␀                                     |       ␀
 Programming   | Designing Data-Intensive Applications |   55.00
 Accessories   | Mechanical Keyboard                   |   89.99
(10 rows)
```

### Section D

**23.** Each single-row insert pays a **round trip**, a **commit** (autocommit: one
transaction per statement, each needing a durable write-ahead-log flush) and a
**parse/plan**. The multi-row version pays each of those 20 times instead of 20,000.
Across regions (tens of milliseconds per round trip), the **round trips** dominate:
20,000 × 50 ms is over 16 minutes, before the database does any work. Batching is the
fix; `COPY` is the extreme form.

**24.** The table shows **none** of the 9,999,998 rows loaded before the error: they
aren't visible. But they physically occupy space (the docs: they *"still occupy disk
space"*), so the table file may have grown by gigabytes of dead rows. Find the bad line
from the `CONTEXT` message, fix or remove it (or load into an all-`text` staging table
first and validate with SQL), rerun the `COPY`, and let `VACUUM` reclaim the dead space
(Day 85).

**25.** `SELECT max(id)` sees **every** session's rows, so under concurrency it can
return someone else's new row. `currval()` is session-safe but needs a second statement
and the sequence's name, and it gives only the last value, not all the rows of a
multi-row insert. `RETURNING` returns exactly the rows **this** statement inserted, with
any columns or expressions, in the same round trip.

---

## Day 59 Checklist

- [ ] I can insert many rows with one `VALUES` list, and I know one bad row rejects them all
- [ ] I can fill a table from any query with `INSERT … SELECT`, with an explicit column list
- [ ] I can insert only missing rows with `NOT EXISTS`, and know its concurrency limit
- [ ] **I use `RETURNING` to get generated IDs and computed values**
- [ ] I can insert a parent and its children in one statement with a data-modifying CTE
- [ ] I can load and export with `COPY … FROM STDIN` / `TO STDOUT` and `\copy`, in text and CSV
- [ ] I know `COPY` stops at the first error and loads nothing visible
- [ ] I can rank the loading methods by speed and explain why

---

## What's next

**Day 60 — `UPDATE` and `DELETE` in depth.** You've used the single-row forms since Day
57. Tomorrow: updating rows from another table (`UPDATE … FROM`), deleting with a join
(`DELETE … USING`), `RETURNING` on both, a safe workflow for destructive changes, and
`TRUNCATE` versus `DELETE`.
