# Day 62 — `ALTER TABLE` and Migrations

> **Phase** 7 · DDL & Data Modeling
> **Level** Intermediate → Advanced
> **Time** 120–150 minutes
> **Prerequisites** Days 01–61
> **New concepts** `ALTER TABLE`: `ADD`/`DROP`/`RENAME COLUMN`, `SET`/`DROP DEFAULT`, `SET`/`DROP NOT NULL`, `ADD`/`DROP`/`RENAME CONSTRAINT`, `RENAME TO`, several changes in one statement, `IF [NOT] EXISTS` · `ALTER COLUMN … TYPE … USING` · instant vs scan vs **rewrite** · volatile vs non-volatile defaults · `NOT VALID` + `VALIDATE CONSTRAINT` · the `CHECK`-then-`SET NOT NULL` trick · dropped columns and dependencies · `ACCESS EXCLUSIVE` locks, the lock queue and `lock_timeout` · migrations as versioned files · the expand–contract playbook

---

## Why this matters

You'll create a table once and alter it for years. Products gain columns, a status gets a
new value, an `integer` ID runs out and must become `bigint`. On a small table every
`ALTER TABLE` is instant. On a 500-million-row table that the application queries
thousands of times a second, the **wrong** `ALTER TABLE` can block every query for
minutes, which is an outage, while the **right** one, doing the same job, takes
milliseconds.

The difference is knowing, for each change, three things: does PostgreSQL only update the
**catalog**, does it have to **read** every row, or does it **rewrite** the whole table?
Which **lock** does it take? And how do you split a dangerous change into safe steps?
That's today.

---

## Part 1 — The everyday forms

```sql
CREATE TABLE lab_customers (
    customer_id integer PRIMARY KEY,
    first_name  text NOT NULL,
    last_name   text NOT NULL,
    email       text NOT NULL,
    phone       text,
    city        text
);
INSERT INTO lab_customers SELECT customer_id, first_name, last_name, email, phone, city FROM customers;
```

```
CREATE TABLE
INSERT 0 24
```

### Columns

```sql
ALTER TABLE lab_customers ADD COLUMN nickname text;
ALTER TABLE lab_customers ADD COLUMN plan text NOT NULL DEFAULT 'free';
SELECT customer_id, first_name, nickname, plan FROM lab_customers ORDER BY customer_id LIMIT 3;
```

```
ALTER TABLE
ALTER TABLE
 customer_id | first_name | nickname | plan
-------------+------------+----------+------
           1 | Anna       | ␀        | free
           2 | Rajesh     | ␀        | free
           3 | Emily      | ␀        | free
(3 rows)
```

A new column is `NULL` in every existing row, unless you give a `DEFAULT`, in which case
every existing row gets the default. `NOT NULL` **without** a default fails on a non-empty
table, since the existing rows would be `NULL`:

```sql
ALTER TABLE lab_customers ADD COLUMN referral_code text NOT NULL;
```

```
ERROR:  column "referral_code" of relation "lab_customers" contains null values
```

Renaming and dropping:

```sql
ALTER TABLE lab_customers RENAME COLUMN nickname TO display_name;
ALTER TABLE lab_customers DROP COLUMN display_name;
ALTER TABLE lab_customers DROP COLUMN display_name;
```

```
ALTER TABLE
ALTER TABLE
ERROR:  column "display_name" of relation "lab_customers" does not exist
```

The second `DROP` fails because the column is gone. In scripts that might run twice, use
`IF EXISTS` / `IF NOT EXISTS`, which turn the error into a notice:

```sql
ALTER TABLE lab_customers DROP COLUMN IF EXISTS display_name;
ALTER TABLE lab_customers ADD COLUMN IF NOT EXISTS plan text;
```

```
NOTICE:  column "display_name" of relation "lab_customers" does not exist, skipping
NOTICE:  column "plan" of relation "lab_customers" already exists, skipping
ALTER TABLE
ALTER TABLE
```

### Defaults and `NOT NULL`

```sql
ALTER TABLE lab_customers ALTER COLUMN plan SET DEFAULT 'trial';
ALTER TABLE lab_customers ALTER COLUMN phone SET NOT NULL;
```

```
ALTER TABLE
ERROR:  column "phone" of relation "lab_customers" contains null values
```

Changing a default affects **future** inserts only; existing rows keep `'free'`.
`SET NOT NULL` checks the existing rows first, and some customers have no phone.
`DROP DEFAULT` and `DROP NOT NULL` remove them.

### Constraints and names

```sql
ALTER TABLE lab_customers ADD CONSTRAINT lab_customers_plan_check CHECK (plan IN ('free', 'trial', 'pro'));
ALTER TABLE lab_customers ADD CONSTRAINT lab_customers_email_key UNIQUE (email);
ALTER TABLE lab_customers RENAME CONSTRAINT lab_customers_plan_check TO plan_allowed;
ALTER TABLE lab_customers DROP CONSTRAINT plan_allowed;
```

```
ALTER TABLE
ALTER TABLE
ALTER TABLE
ALTER TABLE
```

Name constraints yourself, as on Day 55, so errors and later migrations can refer to them. This is also how you
**finish** Day 60's duplicate clean-up: delete the duplicates, then `ADD CONSTRAINT …
UNIQUE` so they can't return. (Adding a `UNIQUE` or primary-key constraint builds an
index behind it, Day 74.)

### Several changes in one statement

```sql
ALTER TABLE lab_customers
    ADD COLUMN country text,
    ALTER COLUMN plan DROP DEFAULT,
    DROP COLUMN city;
ALTER TABLE lab_customers RENAME TO lab_clients;
SELECT column_name, data_type, is_nullable, column_default
FROM   information_schema.columns
WHERE  table_name = 'lab_clients' ORDER BY ordinal_position;
```

```
ALTER TABLE
ALTER TABLE
 column_name | data_type | is_nullable | column_default
-------------+-----------+-------------+----------------
 customer_id | integer   | NO          | ␀
 first_name  | text      | NO          | ␀
 last_name   | text      | NO          | ␀
 email       | text      | NO          | ␀
 phone       | text      | YES         | ␀
 plan        | text      | NO          | ␀
 country     | text      | YES         | ␀
(7 rows)
```

The docs: combining changes lets *"multiple table scans or rewrites … be combined into a
single pass over the table."* (`RENAME` can't be combined with other changes.)

---

## Part 2 — Catalog-only, scan, or rewrite?

Every `ALTER TABLE` does one of three amounts of work:

- **Catalog only**: PostgreSQL edits its own system tables (Day 53's `pg_class`,
  `pg_attribute`) and doesn't touch the data. Instant at any size.
- **Scan**: it reads every row to **check** something, but doesn't change the data. Time
  grows with the table.
- **Rewrite**: it writes a **new copy** of the whole table (and rebuilds its indexes),
  then swaps it in. Slow, and the docs warn it *"will temporarily require as much as
  double the disk space"*.

You can **see** a rewrite. `pg_relation_filenode(table)` returns the number of the file
holding the table's data. A rewrite creates a new file, so the number changes:

```sql
CREATE TABLE lab_big (id integer PRIMARY KEY, name varchar(20) NOT NULL, qty integer NOT NULL);
INSERT INTO lab_big SELECT g, 'item ' || g, g FROM generate_series(1, 10000) AS g(g);
CREATE TABLE lab_files (step_no integer GENERATED ALWAYS AS IDENTITY, step text, filenode oid);
INSERT INTO lab_files (step, filenode) VALUES ('start', pg_relation_filenode('lab_big'));
```

```
CREATE TABLE
INSERT 0 10000
CREATE TABLE
INSERT 0 1
```

```sql
ALTER TABLE lab_big ADD COLUMN status text;
INSERT INTO lab_files (step, filenode) VALUES ('add column, no default', pg_relation_filenode('lab_big'));
ALTER TABLE lab_big ADD COLUMN region text NOT NULL DEFAULT 'EU';
INSERT INTO lab_files (step, filenode) VALUES ('add column, constant default', pg_relation_filenode('lab_big'));
ALTER TABLE lab_big ADD COLUMN created_at timestamptz NOT NULL DEFAULT now();
INSERT INTO lab_files (step, filenode) VALUES ('add column, now() default', pg_relation_filenode('lab_big'));
ALTER TABLE lab_big ADD COLUMN sample float8 NOT NULL DEFAULT random();
INSERT INTO lab_files (step, filenode) VALUES ('add column, random() default', pg_relation_filenode('lab_big'));
ALTER TABLE lab_big ALTER COLUMN name TYPE varchar(50);
INSERT INTO lab_files (step, filenode) VALUES ('varchar(20) -> varchar(50)', pg_relation_filenode('lab_big'));
ALTER TABLE lab_big ALTER COLUMN name TYPE text;
INSERT INTO lab_files (step, filenode) VALUES ('varchar(50) -> text', pg_relation_filenode('lab_big'));
ALTER TABLE lab_big ALTER COLUMN qty TYPE bigint;
INSERT INTO lab_files (step, filenode) VALUES ('integer -> bigint', pg_relation_filenode('lab_big'));
ALTER TABLE lab_big ALTER COLUMN status SET NOT NULL;
```

```
ALTER TABLE
INSERT 0 1
ALTER TABLE
INSERT 0 1
ALTER TABLE
INSERT 0 1
ALTER TABLE
INSERT 0 1
ALTER TABLE
INSERT 0 1
ALTER TABLE
INSERT 0 1
ALTER TABLE
INSERT 0 1
ERROR:  column "status" of relation "lab_big" contains null values
```

Oops: `status` is `NULL` everywhere, so `SET NOT NULL` scanned the table and refused.
Drop the column instead and record that too:

```sql
ALTER TABLE lab_big DROP COLUMN status;
INSERT INTO lab_files (step, filenode) VALUES ('drop column', pg_relation_filenode('lab_big'));
SELECT step, filenode <> lag(filenode) OVER (ORDER BY step_no) AS rewritten
FROM   lab_files ORDER BY step_no;
```

```
ALTER TABLE
INSERT 0 1
             step             | rewritten
------------------------------+-----------
 start                        | ␀
 add column, no default       | f
 add column, constant default | f
 add column, now() default    | f
 add column, random() default | t
 varchar(20) -> varchar(50)   | f
 varchar(50) -> text          | f
 integer -> bigint            | t
 drop column                  | f
(9 rows)
```

What each change cost:

| Change | Work | Why |
|---|---|---|
| `ADD COLUMN` without default | catalog | existing rows simply don't have it: read as `NULL` |
| `ADD COLUMN … DEFAULT 'EU'` (constant) | catalog | PostgreSQL 11+ stores the value once in the catalog and returns it for old rows |
| `ADD COLUMN … DEFAULT now()` | catalog | `now()` is **stable**: one value for the whole statement, stored once |
| `ADD COLUMN … DEFAULT random()` | **rewrite** | **volatile**: each row needs its own value, so every row is written |
| `varchar(20)` → `varchar(50)`, `varchar` → `text` | catalog | same storage format ("binary coercible"); a longer limit can't fail |
| `integer` → `bigint` | **rewrite** | 4 bytes → 8 bytes per value: every row changes |
| `SET NOT NULL` | scan | must check there are no `NULL`s |
| `ADD CHECK` / `ADD FOREIGN KEY` | scan | must check existing rows |
| `ADD UNIQUE` / `PRIMARY KEY` | scan + index build | |
| `DROP COLUMN` | catalog | the column is only hidden (below) |
| `RENAME` anything | catalog | names live in the catalog |

Two consequences of the `now()` row. Every existing row gets the **same** timestamp, the
moment of the `ALTER`:

```sql
SELECT count(*) AS rows, count(DISTINCT created_at) AS distinct_timestamps FROM lab_big;
```

```
 rows  | distinct_timestamps
-------+---------------------
 10000 |                   1
(1 row)
```

And a column whose existing rows each need a **different** computed value (a
`gen_random_uuid()`, or a value derived from other columns) is a rewrite, or, better, a
backfill (Part 6).

Ask PostgreSQL which functions are volatile: `provolatile` in `pg_proc` is `i`
(immutable), `s` (stable) or `v` (volatile):

```sql
SELECT DISTINCT proname, provolatile FROM pg_proc
WHERE  proname IN ('now', 'clock_timestamp', 'random', 'gen_random_uuid', 'lower') ORDER BY proname;
```

```
     proname     | provolatile
-----------------+-------------
 clock_timestamp | v
 gen_random_uuid | v
 lower           | i
 now             | s
 random          | v
(5 rows)
```

### Dropped columns don't disappear

The docs: `DROP COLUMN` *"does not physically remove the column, but simply makes it
invisible to SQL operations"*. The space is reclaimed only as rows are later rewritten.
The catalog still remembers it:

```sql
SELECT attnum, attname, attisdropped FROM pg_attribute
WHERE  attrelid = 'lab_big'::regclass AND attnum > 0 ORDER BY attnum;
```

```
 attnum |           attname            | attisdropped
--------+------------------------------+--------------
      1 | id                           | f
      2 | name                         | f
      3 | qty                          | f
      4 | ........pg.dropped.4........ | t
      5 | region                       | f
      6 | created_at                   | f
      7 | sample                       | f
(7 rows)
```

---

## Part 3 — Changing a column's type

```sql
CREATE TABLE lab_imports (id integer PRIMARY KEY, amount text NOT NULL, code varchar(10) NOT NULL);
INSERT INTO lab_imports VALUES (1, '19.99', 'AB-1'), (2, '5', 'CD-22'), (3, '120.50', 'EF-333');
ALTER TABLE lab_imports ALTER COLUMN amount TYPE numeric(10,2);
```

```
CREATE TABLE
INSERT 0 3
ERROR:  column "amount" cannot be cast automatically to type numeric
HINT:  You might need to specify "USING amount::numeric(10,2)".
```

There's no implicit or assignment cast from `text` to `numeric`, so PostgreSQL asks for
**`USING`**, an expression that computes the new value from the old row:

```sql
ALTER TABLE lab_imports ALTER COLUMN amount TYPE numeric(10,2) USING amount::numeric(10,2);
SELECT * FROM lab_imports ORDER BY id;
```

```
ALTER TABLE
 id | amount |  code
----+--------+--------
  1 |  19.99 | AB-1
  2 |   5.00 | CD-22
  3 | 120.50 | EF-333
(3 rows)
```

`USING` can be any expression of the row, e.g. converting cents to units with
`USING cents / 100.0`. If **any** value can't be converted, the whole `ALTER` fails and
nothing changes:

```sql
ALTER TABLE lab_imports ALTER COLUMN code TYPE varchar(5);
```

```
ERROR:  value too long for type character varying(5)
```

```sql
ALTER TABLE lab_imports ALTER COLUMN code TYPE integer USING split_part(code, '-', 2)::integer;
SELECT * FROM lab_imports ORDER BY id;
```

```
ALTER TABLE
 id | amount | code
----+--------+------
  1 |  19.99 |    1
  2 |   5.00 |   22
  3 | 120.50 |  333
(3 rows)
```

⚠️ That last one **threw information away** (the letters). A type change is often a
one-way door: keep a backup, or do it as a new column (Part 6) so the old one survives
until you're sure.

---

## Part 4 — Constraints on tables that already have data

```sql
CREATE TABLE lab_stock (product_id integer PRIMARY KEY, stock integer NOT NULL, supplier_id integer);
INSERT INTO lab_stock SELECT product_id, stock_quantity, supplier_id FROM products;
INSERT INTO lab_stock VALUES (900, -3, 99);
ALTER TABLE lab_stock ADD CONSTRAINT lab_stock_nonneg CHECK (stock >= 0);
```

```
CREATE TABLE
INSERT 0 25
INSERT 0 1
ERROR:  check constraint "lab_stock_nonneg" of relation "lab_stock" is violated by some row
```

The new constraint is checked against **existing** rows, and one row breaks it. Two
options: fix the data first, or add the constraint **`NOT VALID`**:

```sql
ALTER TABLE lab_stock ADD CONSTRAINT lab_stock_nonneg CHECK (stock >= 0) NOT VALID;
```

```
ALTER TABLE
```

`NOT VALID` skips the check of existing rows, but **new** writes are checked from now on:

```sql
INSERT INTO lab_stock VALUES (901, -1, NULL);
```

```
ERROR:  new row for relation "lab_stock" violates check constraint "lab_stock_nonneg"
DETAIL:  Failing row contains (901, -1, null).
```

Later, after fixing the old data, **validate** it, which scans the table once:

```sql
ALTER TABLE lab_stock VALIDATE CONSTRAINT lab_stock_nonneg;
```

```
ERROR:  check constraint "lab_stock_nonneg" of relation "lab_stock" is violated by some row
```

```sql
UPDATE lab_stock SET stock = 0 WHERE stock < 0;
ALTER TABLE lab_stock VALIDATE CONSTRAINT lab_stock_nonneg;
SELECT conname, convalidated FROM pg_constraint WHERE conname = 'lab_stock_nonneg';
```

```
UPDATE 1
ALTER TABLE
     conname      | convalidated
------------------+--------------
 lab_stock_nonneg | t
(1 row)
```

Why bother? Adding a `CHECK` normally takes an `ACCESS EXCLUSIVE` lock **and** scans
under it, so the table is blocked for the whole scan. With `NOT VALID` the lock is held
only for an instant, and `VALIDATE CONSTRAINT` takes a much weaker lock (`SHARE UPDATE
EXCLUSIVE`) that lets reads **and writes** continue during the long scan. The same works
for foreign keys:

```sql
ALTER TABLE lab_stock ADD CONSTRAINT lab_stock_supplier_fkey
    FOREIGN KEY (supplier_id) REFERENCES suppliers (supplier_id) NOT VALID;
ALTER TABLE lab_stock VALIDATE CONSTRAINT lab_stock_supplier_fkey;
```

```
ALTER TABLE
ERROR:  insert or update on table "lab_stock" violates foreign key constraint "lab_stock_supplier_fkey"
DETAIL:  Key (supplier_id)=(99) is not present in table "suppliers".
```

Supplier 99 doesn't exist. Fix it and validate again:

```sql
UPDATE lab_stock SET supplier_id = NULL WHERE supplier_id = 99;
ALTER TABLE lab_stock VALIDATE CONSTRAINT lab_stock_supplier_fkey;
```

```
UPDATE 1
ALTER TABLE
```

`NOT VALID` exists only for `CHECK` and foreign keys:

```sql
ALTER TABLE lab_stock ADD CONSTRAINT lab_stock_supplier_key UNIQUE (supplier_id) NOT VALID;
```

```
ERROR:  UNIQUE constraints cannot be marked NOT VALID
```

### The safe way to add `NOT NULL`

`SET NOT NULL` scans under an `ACCESS EXCLUSIVE` lock, and there's no `NOT VALID` for it.
But the docs add: if *"a valid `CHECK` constraint exists … which proves no `NULL` can
exist, then the table scan is skipped."* So:

```sql
CREATE TABLE lab_users (user_id integer PRIMARY KEY, email text);
INSERT INTO lab_users SELECT customer_id, email FROM customers;
ALTER TABLE lab_users ADD CONSTRAINT lab_users_email_nn CHECK (email IS NOT NULL) NOT VALID;
ALTER TABLE lab_users VALIDATE CONSTRAINT lab_users_email_nn;
SET client_min_messages = debug1;
ALTER TABLE lab_users ALTER COLUMN email SET NOT NULL;
RESET client_min_messages;
ALTER TABLE lab_users DROP CONSTRAINT lab_users_email_nn;
```

```
CREATE TABLE
INSERT 0 24
ALTER TABLE
ALTER TABLE
SET
DEBUG:  existing constraints on column "lab_users.email" are sufficient to prove that it does not contain nulls
ALTER TABLE
RESET
ALTER TABLE
```

Raising `client_min_messages` to `debug1` makes PostgreSQL print its internal messages:
here, that the existing `CHECK` *"is sufficient to prove"* there are no `NULL`s, so the
scan was skipped. Steps: add `CHECK … NOT VALID` (instant), `VALIDATE` (slow, but
non-blocking), `SET NOT NULL` (instant now), drop the helper `CHECK`.

---

## Part 5 — Locks: why a fast `ALTER` can still cause an outage

The docs: *"An `ACCESS EXCLUSIVE` lock is acquired unless explicitly noted."* That's the
strongest lock there is: while it's held, **nobody** can even `SELECT` from the table.

| Statement | Lock on the table | Blocks |
|---|---|---|
| most `ALTER TABLE` forms (add/drop/rename column, type, defaults, `SET NOT NULL`, `ADD CHECK`, `ADD UNIQUE`) | `ACCESS EXCLUSIVE` | everything, including `SELECT` |
| `ADD FOREIGN KEY` | `SHARE ROW EXCLUSIVE` (on **both** tables) | writes |
| `VALIDATE CONSTRAINT` | `SHARE UPDATE EXCLUSIVE` | other schema changes and vacuum; **not** reads or writes |

For a catalog-only change the lock lasts milliseconds, so it seems harmless. The trap is
**waiting** for the lock:

```
time →
session A:  SELECT … (a 5-minute report) ───────────────────────────────▶
session B:        ALTER TABLE … ADD COLUMN …   ⏳ waits for A … (wants ACCESS EXCLUSIVE)
session C:              SELECT … ⏳ queued behind B
session D:                 SELECT … ⏳ queued behind B
…every new query on the table is now stuck for up to 5 minutes
```

B can't start until A finishes. Because B is first in line, everyone after it waits too,
even plain `SELECT`s that wouldn't conflict with A. An instant `ALTER` has frozen the
table for five minutes. The fix is to give up quickly and retry:

```sql
SET lock_timeout = '2s';
ALTER TABLE lab_clients ADD COLUMN marketing_opt_in boolean NOT NULL DEFAULT false;
RESET lock_timeout;
```

```
SET
ALTER TABLE
RESET
```

With nothing else running, it succeeds at once. Under load, if the lock isn't granted
within 2 seconds the `ALTER` fails with `canceling statement due to lock timeout`,
nothing is queued behind it any more, and the migration tool retries a little later.
Locks in depth are Day 86.

---

## Part 6 — Migrations and the expand–contract playbook

### Migrations

In real teams nobody types `ALTER TABLE` into production by hand. Each schema change is a
**migration**: a numbered file in the application's repository, reviewed like code, and
applied in order by a tool (Flyway, Liquibase, sqitch, or the ones built into Rails,
Django, Alembic, Prisma…). The tool records which migrations have run in a table of its
own, so every environment (laptop, CI, staging, production) gets the **same** schema
through the same steps:

```
migrations/
  0041_add_plan_to_customers.sql
  0042_backfill_plan.sql
  0043_plan_not_null.sql
```

PostgreSQL makes this safer than most databases: DDL is **transactional**, so a migration
that fails half-way can be rolled back completely (Day 82). (In MySQL, most DDL commits
immediately.)

### Expand, migrate, contract

The application and the schema can't change at the same instant: during a deploy, old and
new versions of the code run side by side. So a breaking change, like renaming
`customers.phone` to `phone_number`, is never one step. It's split so that **every
intermediate state works for both versions**:

1. **Expand**: add the new thing without removing anything.
   `ALTER TABLE customers ADD COLUMN phone_number text;` (catalog-only)
2. **Dual-write**: deploy code that writes **both** columns (or a trigger does it, Day 94).
3. **Backfill**: copy old data across, in batches, so no statement runs long:
   `UPDATE customers SET phone_number = phone WHERE customer_id BETWEEN 1 AND 10000 AND phone_number IS NULL;` …
4. **Switch reads**: deploy code that reads only the new column.
5. **Contract**: stop writing the old column, then drop it.

The same pattern changes an `integer` key to `bigint` without the rewrite lock: add a
`bigint` column, dual-write, backfill in batches, then swap them in a short final step.

```sql
-- Steps 1 and 3 on the lab table:
ALTER TABLE lab_clients ADD COLUMN phone_number text;
UPDATE lab_clients SET phone_number = phone WHERE customer_id BETWEEN 1 AND 12 AND phone_number IS NULL;
UPDATE lab_clients SET phone_number = phone WHERE customer_id BETWEEN 13 AND 24 AND phone_number IS NULL;
SELECT count(*) FILTER (WHERE phone IS DISTINCT FROM phone_number) AS mismatches FROM lab_clients;
```

```
ALTER TABLE
UPDATE 12
UPDATE 12
 mismatches
------------
          0
(1 row)
```

```sql
-- Step 5, once nothing reads or writes the old column:
ALTER TABLE lab_clients DROP COLUMN phone;
```

```
ALTER TABLE
```

The checklist for any migration:

- Is it **catalog-only, a scan, or a rewrite**? Rewrites of big tables need the
  new-column approach.
- What **lock** does it take, and is `lock_timeout` set?
- Can **both** application versions work with every intermediate state?
- Are backfills **batched**?
- Is it **reversible** (or is there a backup)?

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | `ADD COLUMN … NOT NULL` without a default | Fails on a non-empty table | Add a default, or add nullable → backfill → `SET NOT NULL` |
| 2 | Volatile default (`random()`, `clock_timestamp()`, `gen_random_uuid()`) | Full table rewrite under an exclusive lock | Add nullable, backfill in batches |
| 3 | `DEFAULT now()` expecting per-row times | Every existing row gets the same timestamp | Backfill real values if they matter |
| 4 | Changing `integer` → `bigint` in place | Rewrite; table blocked for the whole time | New column + backfill + swap |
| 5 | Shrinking a `varchar` | Scan/rewrite, fails if any value is too long | Check `max(length(col))` first |
| 6 | `ADD CHECK`/`FOREIGN KEY` on a big table | Long scan while holding a strong lock | `NOT VALID` then `VALIDATE CONSTRAINT` |
| 7 | `SET NOT NULL` on a big table | Long scan under `ACCESS EXCLUSIVE` | Validated `CHECK (col IS NOT NULL)` first |
| 8 | A quick `ALTER` waiting behind a long query | Every later query queues: outage | `SET lock_timeout`, retry |
| 9 | Renaming/dropping a column the running code uses | Errors in production during the deploy | Expand–contract |
| 10 | `DROP COLUMN` to free space | Space isn't reclaimed immediately | It's reclaimed as rows are rewritten (or `VACUUM FULL`, Day 85) |
| 11 | `DROP COLUMN … CASCADE` | Silently drops foreign keys or views that depended on it | Read the `DETAIL` of the plain `DROP` first |

---

## Interview angles

- **Junior**: "How do you add a column to an existing table?" → `ALTER TABLE t ADD COLUMN
  c type [DEFAULT …]`. Existing rows get `NULL` or the default.
- **Mid**: "Is adding a column with a default slow in PostgreSQL?" → Not since PostgreSQL 11
  for a non-volatile default: the value is stored once in the catalog. A volatile default
  rewrites the table.
- **Mid**: "Add a `NOT NULL` constraint to a big live table." → `CHECK (c IS NOT NULL) NOT
  VALID`, `VALIDATE`, `SET NOT NULL` (scan skipped), drop the `CHECK`. And backfill first.
- **Senior**: "Rename a column with zero downtime." → Expand–contract: add, dual-write,
  backfill in batches, switch reads, drop. Never a bare `RENAME` while old code is
  running.
- **Senior**: "An `ALTER TABLE ADD COLUMN` took down the site, though it's instant. Why?"
  → Lock queue: it waited for `ACCESS EXCLUSIVE` behind a long transaction, and every
  query queued behind it. Fix: `lock_timeout` + retries, and kill long-running
  transactions before migrations.
- **Senior**: "Our `integer` primary key is at 2 billion. Plan the fix." → Add a `bigint`
  column, keep it filled for new rows, backfill old rows in batches, then a short final
  migration to swap columns and the primary key. Includes foreign keys in other tables.

### 🏢 Reported in real interviews

- **Stripe, Shopify, GitHub** (reported in senior backend/infrastructure rounds; all three
  have published engineering posts about online schema migrations): "how would you change
  a column on a table with billions of rows without downtime?" Parts 5 and 6.
- **Amazon** (reported, backend): "what's the difference between `DELETE`, `TRUNCATE`,
  `DROP`, and `ALTER`?", i.e. data vs schema statements (DML vs DDL). Today plus Day 60.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| transaction | A group of statements that succeed or fail as one unit — all of them happen, or none do. | — | Day 82 |
| lock | A marker a session places on a row or table so that others can't change it at the same moment. | — | Day 86 |
| VACUUM / autovacuum | PostgreSQL’s clean-up process: it reclaims the space left by updated and deleted rows; autovacuum runs it automatically. | `SELECT relname, last_autovacuum FROM pg_stat_user_tables;` | Day 85 |
| view | A saved query you can select from like a table. | — | Day 89 |
| index (B-tree) | A sorted lookup structure that lets PostgreSQL find rows without reading the whole table. Every `PRIMARY KEY` and `UNIQUE` constraint has one. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)` | Day 74 |
| `CREATE INDEX CONCURRENTLY` | Builds an index while the table stays writable, at the cost of a slower build. | — | Day 79 |
| trigger | Code the database runs automatically when rows are inserted, updated or deleted. | — | Day 94 |
| write-ahead log (WAL) | The journal of every change, written before the change is applied; big backfills write a lot of it. | `SELECT pg_current_wal_lsn();` | Day 100 |
| dead rows / MVCC | An `UPDATE` writes a new row version and leaves the old one "dead" until vacuum removes it. | — | Day 84 |

---

## Practice

> **Available:** everything from Days 1–61, plus every `ALTER TABLE` form above,
> `USING`, `NOT VALID`/`VALIDATE CONSTRAINT`, `lock_timeout`, `pg_relation_filenode`.
>
> **Not available:** `CREATE INDEX`, transactions, triggers, views.
>
> Work only on `lab_` tables.

### Section A — Drill (new concept only)

1. Copy `products` (ID, name, price, stock) into `lab_items`. Add a nullable `color`
   column and a `currency` column defaulting to `'EUR'`. Show three rows.
2. Rename `color` to `colour`, then drop it. Drop it again with `IF EXISTS`.
3. Change the default of `currency` to `'USD'`, insert one product, and show that only the
   new row has `USD`.
4. Try `SET NOT NULL` on a column that has `NULL`s; read the error.
5. Add a `CHECK (price > 0)`, rename it, then drop it.
6. In one `ALTER TABLE`, add a `weight_kg numeric(6,3)` column and drop the default of
   `currency`.
7. Change `price` from `numeric(10,2)` to `numeric(12,2)`. Rewrite or not? Prove it with
   `pg_relation_filenode`.
8. Change `stock` to `bigint`. Rewrite or not? Prove it.
9. Store a `text` column of numbers as `integer` using `USING`.
10. Add a `CHECK` that existing data breaks, using `NOT VALID`; then fix the data and
    validate.
11. Show that `UNIQUE … NOT VALID` isn't allowed.
12. Add `NOT NULL` with the `CHECK`-first trick and see the `DEBUG` message.

### Section B — Combination (with Days 01–61)

13. Add a `full_name` column to a copy of `customers` and fill it in two batches (IDs 1–12,
    13–24). Verify with a count that no row was missed.
14. Copy `orders` (ID, customer, status). Add a `CHECK` that `status` is one of the six
    statuses the data uses (find them with `DISTINCT`). Then try inserting `'lost'`.
15. Copy `order_items` (ID, order, product) and add both foreign keys `NOT VALID`, then
    validate them. Do they pass?
16. In a copy of `customers`, the `phone` column must become `NOT NULL`. Count the `NULL`s,
    fill them with `'unknown'` (Day 60's safe-change workflow), then add the constraint.
17. Add a column with `DEFAULT clock_timestamp()` and one with `DEFAULT now()` to a
    1,000-row lab table. How many distinct values does each get? Which rewrote the table?
18. Try dropping the primary-key column of a lab table that another lab table references.
    Read the `DETAIL`. What would `CASCADE` drop?

### Section C — Recall (Days 47, 55, 59, 61)

19. (Day 61) Upsert `('theme', 'dark')` into a settings table keyed by `setting`.
20. (Day 59) Copy the 5 most expensive products into a new table and return their IDs.
21. (Day 55) Why does a `CHECK (price > 0)` let a `NULL` price through?
22. (Day 47) Rank customers by number of orders with `dense_rank`, top 5.

### Section D — Challenge

23. Write the migration plan (each step, its lock, and whether it scans or rewrites) to
    change `orders.order_id` from `integer` to `bigint` on a 1-billion-row table that
    `order_items` and `payments` reference.
24. A teammate's migration: `ALTER TABLE events ADD COLUMN id uuid NOT NULL DEFAULT
    gen_random_uuid();` on a 300-million-row table. What happens, and what should they do
    instead?
25. Explain the lock queue problem and why `lock_timeout` plus retries fixes it.

---

## Solutions

### Section A

**1.**
```sql
CREATE TABLE lab_items (product_id integer PRIMARY KEY, product_name text NOT NULL, price numeric(10,2) NOT NULL, stock integer NOT NULL);
INSERT INTO lab_items SELECT product_id, product_name, price, stock_quantity FROM products;
ALTER TABLE lab_items ADD COLUMN color text, ADD COLUMN currency text NOT NULL DEFAULT 'EUR';
SELECT * FROM lab_items ORDER BY product_id LIMIT 3;
```

```
CREATE TABLE
INSERT 0 25
ALTER TABLE
 product_id |   product_name   |  price  | stock | color | currency
------------+------------------+---------+-------+-------+----------
          1 | Laptop Pro 14    | 1899.00 |    12 | ␀     | EUR
          2 | Laptop Air 13    | 1099.00 |    30 | ␀     | EUR
          3 | Budget Laptop 15 |  549.00 |     0 | ␀     | EUR
(3 rows)
```

**2.**
```sql
ALTER TABLE lab_items RENAME COLUMN color TO colour;
ALTER TABLE lab_items DROP COLUMN colour;
ALTER TABLE lab_items DROP COLUMN IF EXISTS colour;
```

```
NOTICE:  column "colour" of relation "lab_items" does not exist, skipping
ALTER TABLE
ALTER TABLE
ALTER TABLE
```

**3.**
```sql
ALTER TABLE lab_items ALTER COLUMN currency SET DEFAULT 'USD';
INSERT INTO lab_items (product_id, product_name, price, stock) VALUES (100, 'Test Lamp', 20, 5);
SELECT currency, count(*) FROM lab_items GROUP BY currency ORDER BY currency;
```

```
ALTER TABLE
INSERT 0 1
 currency | count
----------+-------
 EUR      |    25
 USD      |     1
(2 rows)
```

**4.**
```sql
CREATE TABLE lab_people (person_id integer PRIMARY KEY, city text);
INSERT INTO lab_people SELECT customer_id, city FROM customers;
ALTER TABLE lab_people ALTER COLUMN city SET NOT NULL;
```

```
CREATE TABLE
INSERT 0 24
ERROR:  column "city" of relation "lab_people" contains null values
```

**5.**
```sql
ALTER TABLE lab_items ADD CONSTRAINT lab_items_price_check CHECK (price > 0);
ALTER TABLE lab_items RENAME CONSTRAINT lab_items_price_check TO price_positive;
ALTER TABLE lab_items DROP CONSTRAINT price_positive;
```

```
ALTER TABLE
ALTER TABLE
ALTER TABLE
```

**6.**
```sql
ALTER TABLE lab_items ADD COLUMN weight_kg numeric(6,3), ALTER COLUMN currency DROP DEFAULT;
SELECT column_name, column_default FROM information_schema.columns
WHERE table_name = 'lab_items' ORDER BY ordinal_position;
```

```
ALTER TABLE
 column_name  | column_default
--------------+----------------
 product_id   | ␀
 product_name | ␀
 price        | ␀
 stock        | ␀
 currency     | ␀
 weight_kg    | ␀
(6 rows)
```

**7.**
```sql
CREATE TABLE lab_fn (label text, filenode oid);
INSERT INTO lab_fn VALUES ('before', pg_relation_filenode('lab_items'));
ALTER TABLE lab_items ALTER COLUMN price TYPE numeric(12,2);
INSERT INTO lab_fn VALUES ('after numeric(12,2)', pg_relation_filenode('lab_items'));
SELECT count(DISTINCT filenode) AS files FROM lab_fn;
```

```
CREATE TABLE
INSERT 0 1
ALTER TABLE
INSERT 0 1
 files
-------
     1
(1 row)
```

One file: **no rewrite**. Widening a `numeric`'s precision with the same scale doesn't
change how values are stored, so PostgreSQL treats it as binary coercible.

**8.**
```sql
INSERT INTO lab_fn VALUES ('before bigint', pg_relation_filenode('lab_items'));
ALTER TABLE lab_items ALTER COLUMN stock TYPE bigint;
INSERT INTO lab_fn VALUES ('after bigint', pg_relation_filenode('lab_items'));
SELECT count(DISTINCT filenode) AS files FROM lab_fn;
```

```
INSERT 0 1
ALTER TABLE
INSERT 0 1
 files
-------
     2
(1 row)
```

A second file: **rewritten**.

**9.**
```sql
CREATE TABLE lab_raw (id integer PRIMARY KEY, qty text NOT NULL);
INSERT INTO lab_raw VALUES (1, '10'), (2, ' 7'), (3, '003');
ALTER TABLE lab_raw ALTER COLUMN qty TYPE integer USING qty::integer;
SELECT * FROM lab_raw ORDER BY id;
```

```
CREATE TABLE
INSERT 0 3
ALTER TABLE
 id | qty
----+-----
  1 |  10
  2 |   7
  3 |   3
(3 rows)
```

The cast to `integer` accepts surrounding spaces and leading zeros.

**10.**
```sql
INSERT INTO lab_items (product_id, product_name, price, stock, currency) VALUES (101, 'Freebie', 0, 1, 'EUR');
ALTER TABLE lab_items ADD CONSTRAINT price_positive CHECK (price > 0) NOT VALID;
UPDATE lab_items SET price = 0.01 WHERE price <= 0;
ALTER TABLE lab_items VALIDATE CONSTRAINT price_positive;
SELECT conname, convalidated FROM pg_constraint WHERE conname = 'price_positive';
```

```
INSERT 0 1
ALTER TABLE
UPDATE 1
ALTER TABLE
    conname     | convalidated
----------------+--------------
 price_positive | t
(1 row)
```

**11.**
```sql
ALTER TABLE lab_items ADD CONSTRAINT lab_items_name_key UNIQUE (product_name) NOT VALID;
```

```
ERROR:  UNIQUE constraints cannot be marked NOT VALID
```

**12.**
```sql
CREATE TABLE lab_emails (id integer PRIMARY KEY, email text);
INSERT INTO lab_emails SELECT customer_id, email FROM customers;
ALTER TABLE lab_emails ADD CONSTRAINT lab_emails_nn CHECK (email IS NOT NULL) NOT VALID;
ALTER TABLE lab_emails VALIDATE CONSTRAINT lab_emails_nn;
SET client_min_messages = debug1;
ALTER TABLE lab_emails ALTER COLUMN email SET NOT NULL;
RESET client_min_messages;
ALTER TABLE lab_emails DROP CONSTRAINT lab_emails_nn;
```

```
CREATE TABLE
INSERT 0 24
ALTER TABLE
ALTER TABLE
SET
DEBUG:  existing constraints on column "lab_emails.email" are sufficient to prove that it does not contain nulls
ALTER TABLE
RESET
ALTER TABLE
```

### Section B

**13.**
```sql
CREATE TABLE lab_names (customer_id integer PRIMARY KEY, first_name text NOT NULL, last_name text NOT NULL);
INSERT INTO lab_names SELECT customer_id, first_name, last_name FROM customers;
ALTER TABLE lab_names ADD COLUMN full_name text;
UPDATE lab_names SET full_name = first_name || ' ' || last_name WHERE customer_id BETWEEN 1 AND 12 AND full_name IS NULL;
UPDATE lab_names SET full_name = first_name || ' ' || last_name WHERE customer_id BETWEEN 13 AND 24 AND full_name IS NULL;
SELECT count(*) FILTER (WHERE full_name IS NULL) AS missed FROM lab_names;
```

```
CREATE TABLE
INSERT 0 24
ALTER TABLE
UPDATE 12
UPDATE 12
 missed
--------
      0
(1 row)
```

The `AND full_name IS NULL` makes each batch safe to re-run.

**14.**
```sql
CREATE TABLE lab_ord (order_id integer PRIMARY KEY, customer_id integer NOT NULL, status text NOT NULL);
INSERT INTO lab_ord SELECT order_id, customer_id, status FROM orders;
SELECT DISTINCT status FROM lab_ord ORDER BY status;
```

```
CREATE TABLE
INSERT 0 60
  status
-----------
 cancelled
 delivered
 paid
 pending
 returned
 shipped
(6 rows)
```

```sql
ALTER TABLE lab_ord ADD CONSTRAINT lab_ord_status_check
    CHECK (status IN ('pending', 'paid', 'shipped', 'delivered', 'cancelled', 'returned'));
INSERT INTO lab_ord VALUES (999, 1, 'lost');
```

```
ALTER TABLE
ERROR:  new row for relation "lab_ord" violates check constraint "lab_ord_status_check"
DETAIL:  Failing row contains (999, 1, lost).
```

**15.**
```sql
CREATE TABLE lab_lines (order_item_id integer PRIMARY KEY, order_id integer NOT NULL, product_id integer NOT NULL);
INSERT INTO lab_lines SELECT order_item_id, order_id, product_id FROM order_items;
ALTER TABLE lab_lines
    ADD CONSTRAINT lab_lines_order_fkey   FOREIGN KEY (order_id)   REFERENCES orders (order_id) NOT VALID,
    ADD CONSTRAINT lab_lines_product_fkey FOREIGN KEY (product_id) REFERENCES products (product_id) NOT VALID;
ALTER TABLE lab_lines VALIDATE CONSTRAINT lab_lines_order_fkey;
ALTER TABLE lab_lines VALIDATE CONSTRAINT lab_lines_product_fkey;
SELECT conname, convalidated FROM pg_constraint WHERE conrelid = 'lab_lines'::regclass AND contype = 'f' ORDER BY conname;
```

```
CREATE TABLE
INSERT 0 105
ALTER TABLE
ALTER TABLE
ALTER TABLE
        conname         | convalidated
------------------------+--------------
 lab_lines_order_fkey   | t
 lab_lines_product_fkey | t
(2 rows)
```

**16.**
```sql
CREATE TABLE lab_phones (customer_id integer PRIMARY KEY, phone text);
INSERT INTO lab_phones SELECT customer_id, phone FROM customers;
SELECT count(*) FILTER (WHERE phone IS NULL) AS null_phones FROM lab_phones;
```

```
CREATE TABLE
INSERT 0 24
 null_phones
-------------
           5
(1 row)
```

```sql
UPDATE lab_phones SET phone = 'unknown' WHERE phone IS NULL RETURNING customer_id;
```

```
 customer_id
-------------
           3
           7
          13
          18
          22
(5 rows)

UPDATE 5
```

```sql
ALTER TABLE lab_phones ALTER COLUMN phone SET NOT NULL;
```

```
ALTER TABLE
```

The `SELECT` count and the `UPDATE` count agree, and `SET NOT NULL` now succeeds. (A
placeholder like `'unknown'` is a business decision: it can be worse than an honest
`NULL`.)

**17.**
```sql
CREATE TABLE lab_clock (id integer PRIMARY KEY);
INSERT INTO lab_clock SELECT g FROM generate_series(1, 1000) AS g(g);
CREATE TABLE lab_clock_files (step text, filenode oid);
INSERT INTO lab_clock_files VALUES ('start', pg_relation_filenode('lab_clock'));
ALTER TABLE lab_clock ADD COLUMN stable_ts timestamptz DEFAULT now();
INSERT INTO lab_clock_files VALUES ('now()', pg_relation_filenode('lab_clock'));
ALTER TABLE lab_clock ADD COLUMN volatile_ts timestamptz DEFAULT clock_timestamp();
INSERT INTO lab_clock_files VALUES ('clock_timestamp()', pg_relation_filenode('lab_clock'));
SELECT count(DISTINCT stable_ts) AS now_values, count(DISTINCT volatile_ts) > 1 AS clock_values_differ FROM lab_clock;
SELECT (SELECT count(DISTINCT filenode) FROM lab_clock_files WHERE step IN ('start', 'now()')) AS files_after_now,
       (SELECT count(DISTINCT filenode) FROM lab_clock_files) AS files_after_clock;
```

```
CREATE TABLE
INSERT 0 1000
CREATE TABLE
INSERT 0 1
ALTER TABLE
INSERT 0 1
ALTER TABLE
INSERT 0 1
 now_values | clock_values_differ
------------+---------------------
          1 | t
(1 row)

 files_after_now | files_after_clock
-----------------+-------------------
               1 |                 2
(1 row)
```

`now()` gave one value and kept the file; `clock_timestamp()` is volatile, computed per
row, and forced a rewrite. (How many **distinct** clock values you get depends on your
machine's speed, so the query only checks that there's more than one.)

**18.**
```sql
CREATE TABLE lab_teams (team_id integer PRIMARY KEY, name text NOT NULL);
CREATE TABLE lab_players (player_id integer PRIMARY KEY, team_id integer REFERENCES lab_teams);
ALTER TABLE lab_teams DROP COLUMN team_id;
```

```
CREATE TABLE
CREATE TABLE
ERROR:  cannot drop column team_id of table lab_teams because other objects depend on it
DETAIL:  constraint lab_players_team_id_fkey on table lab_players depends on column team_id of table lab_teams
HINT:  Use DROP ... CASCADE to drop the dependent objects too.
```

`CASCADE` would drop the foreign-key constraint `lab_players_team_id_fkey`, leaving
`lab_players.team_id` as an ordinary, unchecked column.

**Clean up:**
```sql
DROP TABLE lab_clients, lab_big, lab_files, lab_imports, lab_stock, lab_users, lab_items,
           lab_people, lab_fn, lab_raw, lab_emails, lab_names, lab_ord, lab_lines, lab_phones,
           lab_clock, lab_clock_files, lab_players, lab_teams;
```

```
DROP TABLE
```

### Section C

**19.**
```sql
CREATE TABLE lab_prefs (setting text PRIMARY KEY, value text NOT NULL);
INSERT INTO lab_prefs VALUES ('theme', 'light');
INSERT INTO lab_prefs VALUES ('theme', 'dark') ON CONFLICT (setting) DO UPDATE SET value = EXCLUDED.value RETURNING *;
DROP TABLE lab_prefs;
```

```
CREATE TABLE
INSERT 0 1
 setting | value
---------+-------
 theme   | dark
(1 row)

INSERT 0 1
DROP TABLE
```

**20.**
```sql
CREATE TABLE lab_top5 (product_id integer PRIMARY KEY, price numeric(10,2) NOT NULL);
INSERT INTO lab_top5 SELECT product_id, price FROM products ORDER BY price DESC, product_id LIMIT 5 RETURNING product_id;
DROP TABLE lab_top5;
```

```
CREATE TABLE
 product_id
------------
          1
          2
          4
          5
          3
(5 rows)

INSERT 0 5
DROP TABLE
```

**21.** A `CHECK` rejects a row only when its expression is **false**. `NULL > 0` is
`NULL` (unknown), not false, so the row passes (Day 55). Add `NOT NULL` to forbid it.

**22.**
```sql
SELECT c.first_name, c.last_name, count(o.order_id) AS orders,
       dense_rank() OVER (ORDER BY count(o.order_id) DESC) AS rnk
FROM   customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP  BY c.customer_id, c.first_name, c.last_name
ORDER  BY rnk, c.last_name
LIMIT  5;
```

```
 first_name | last_name | orders | rnk
------------+-----------+--------+-----
 Emily      | Carter    |      7 |   1
 Anna       | Muller    |      6 |   2
 James      | Wilson    |      6 |   2
 Olivia     | Brown     |      4 |   3
 Michael    | O'Connor  |      4 |   3
(5 rows)
```

### Section D

**23.** A plan (every step with `lock_timeout` set and retries):

1. `ALTER TABLE orders ADD COLUMN order_id_new bigint;`: catalog-only, brief
   `ACCESS EXCLUSIVE`.
2. Deploy code (or a trigger, Day 94) that writes `order_id_new = order_id` for new rows.
3. Backfill in batches: `UPDATE orders SET order_id_new = order_id WHERE order_id BETWEEN
   n AND n + 50000 AND order_id_new IS NULL;`: row locks only, but lots of WAL and dead
   rows, so pace it.
4. The same for `order_items.order_id` and `payments.order_id` (new `bigint` columns).
5. `CHECK (order_id_new IS NOT NULL) NOT VALID`, `VALIDATE`, `SET NOT NULL`: no long
   exclusive lock.
6. Build a unique index on `order_id_new` **concurrently** (Day 79), so the swap doesn't
   build it under a lock.
7. A short final migration: drop the old foreign keys, swap the column names, make the
   new unique index the primary key (`ADD CONSTRAINT … PRIMARY KEY USING INDEX`), add the
   foreign keys again as `NOT VALID`, then `VALIDATE` them.
8. Contract: drop the old columns.

The in-place `ALTER COLUMN order_id TYPE bigint` would rewrite a billion rows and their
indexes under `ACCESS EXCLUSIVE`: hours of downtime.

**24.** `gen_random_uuid()` is volatile, so PostgreSQL must compute a different value for
each of the 300 million rows: a full table **rewrite** with all indexes rebuilt, holding
`ACCESS EXCLUSIVE` the whole time, and needing up to twice the disk space. Every query on
`events` blocks until it finishes. Instead: add `id uuid` with **no** default (instant);
`SET DEFAULT gen_random_uuid()` so new rows get one (catalog-only; applies to future
inserts); backfill old rows in batches; then add `NOT NULL` with the `CHECK` trick and
the unique constraint via a concurrently built index.

**25.** An `ALTER TABLE` needing `ACCESS EXCLUSIVE` must wait for every transaction
already using the table. While it waits, it sits at the front of the lock queue, and every
later query (even a `SELECT`) queues behind it, because granting them would starve the
`ALTER`. One long-running query plus one "instant" `ALTER` therefore freezes the table.
`lock_timeout` makes the `ALTER` give up after, say, 2 seconds, which releases the queue;
the migration retries later, when no long query is in the way. The application sees at
most a 2-second hiccup instead of an outage.

---

## Day 62 Checklist

- [ ] I can add, rename and drop columns, defaults, `NOT NULL` and constraints
- [ ] I can change a column's type with `USING`, and I know it can lose data
- [ ] For any change, I can say: catalog-only, scan, or rewrite (and prove it with `pg_relation_filenode`)
- [ ] I know constant and `now()` defaults are instant but volatile defaults rewrite
- [ ] I can add `CHECK` and foreign keys with `NOT VALID` + `VALIDATE CONSTRAINT`
- [ ] I can add `NOT NULL` to a big table without a long blocking scan
- [ ] I can explain the lock queue and use `lock_timeout`
- [ ] I can plan an expand–contract migration with batched backfills

---

## What's next

**Day 63 — Normalization.** You can now build and change any schema. Tomorrow: how to
decide what the schema **should** be. Functional dependencies, keys derived from them,
and the normal forms 1NF → 2NF → 3NF → BCNF, worked through on a deliberately bad table
until every fact is stored exactly once.
