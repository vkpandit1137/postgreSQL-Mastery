# Day 61 — Upserts and `MERGE`

> **Phase** 7 · DDL & Data Modeling
> **Level** Intermediate
> **Time** 120–150 minutes
> **Prerequisites** Days 01–60
> **New concepts** why "check, then insert" breaks · `INSERT … ON CONFLICT DO NOTHING` · `ON CONFLICT (cols) DO UPDATE SET … = EXCLUDED.…` · conflict targets (column list, `ON CONSTRAINT`) · `DO UPDATE … WHERE` · the "cannot affect row a second time" rule · upserts and identity gaps · `MERGE` (`WHEN MATCHED` / `WHEN NOT MATCHED`, `AND` conditions, `DELETE`, `DO NOTHING`) · `ON CONFLICT` vs `MERGE` · idempotent writes and idempotency keys

---

## Why this matters

"Save this product's price: insert it if it's new, update it if it exists" is one of the
most common writes in any system: syncing data from a supplier feed, recording the latest
status of a device, keeping a per-day counter, storing a user's settings.

On Day 59 you wrote it as `INSERT … SELECT … WHERE NOT EXISTS (…)`. That works when you're
the only one writing. With two sessions running it at the same moment, both can check,
both see "not there", and both insert. One then fails with a duplicate-key error, or, if
there's no unique constraint, you silently get two rows. PostgreSQL's
`INSERT … ON CONFLICT` closes that gap. The docs: *"`ON CONFLICT DO UPDATE` guarantees an
atomic `INSERT` or `UPDATE` outcome; provided there is no independent error, one of those
two outcomes is guaranteed, even under high concurrency."*

The second tool is `MERGE` (SQL standard; PostgreSQL 15+), which compares a whole source
table against a target and inserts, updates or deletes in one statement.

---

## Part 1 — The conflict

```sql
CREATE TABLE lab_price_list (
    sku        text PRIMARY KEY,
    price      numeric(10,2) NOT NULL,
    updated_on date NOT NULL
);
INSERT INTO lab_price_list VALUES ('MOUSE', 29.99, '2025-01-10'), ('HUB', 49.99, '2025-01-10');
```

```
CREATE TABLE
INSERT 0 2
```

A new feed says the mouse now costs 27.50:

```sql
INSERT INTO lab_price_list VALUES ('MOUSE', 27.50, '2025-02-01');
```

```
ERROR:  duplicate key value violates unique constraint "lab_price_list_pkey"
DETAIL:  Key (sku)=(MOUSE) already exists.
```

The primary key refused the duplicate, and the whole statement failed. The "check first"
version from Day 59 avoids this error only if nobody else inserts between your check and
your insert. `ON CONFLICT` tells PostgreSQL what to do **instead of** raising the error.

---

## Part 2 — `ON CONFLICT DO NOTHING`

```sql
INSERT INTO lab_price_list VALUES ('MOUSE', 27.50, '2025-02-01'), ('CABLE', 9.99, '2025-02-01')
ON CONFLICT DO NOTHING
RETURNING sku, price;
```

```
  sku  | price
-------+-------
 CABLE |  9.99
(1 row)

INSERT 0 1
```

`INSERT 0 1`: `CABLE` was inserted; `MOUSE` conflicted and was skipped, without an error.
`RETURNING` lists only rows that were **actually inserted**, which makes it a reliable
way to tell what happened.

Without a conflict target, `DO NOTHING` skips conflicts with **any** unique or primary-key
constraint on the table. Naming the columns limits it to the constraint on those columns,
and is clearer:

```sql
INSERT INTO lab_price_list VALUES ('HUB', 45.00, '2025-02-01') ON CONFLICT (sku) DO NOTHING;
```

```
INSERT 0 0
```

`DO NOTHING` also copes with duplicates **inside one statement**. Of these two new `KEYBOARD`
rows, the first is inserted and the second conflicts with it:

```sql
INSERT INTO lab_price_list VALUES ('KEYBOARD', 89.99, '2025-02-01'), ('KEYBOARD', 85.00, '2025-02-02')
ON CONFLICT (sku) DO NOTHING
RETURNING sku, price;
```

```
   sku    | price
----------+-------
 KEYBOARD | 89.99
(1 row)

INSERT 0 1
```

Use `DO NOTHING` for "insert if new, otherwise leave it": first-seen records, deduplicated
event logs, seed data you might run twice.

---

## Part 3 — `ON CONFLICT DO UPDATE`: the upsert

```sql
INSERT INTO lab_price_list VALUES ('MOUSE', 27.50, '2025-02-01'), ('MONITOR', 249.00, '2025-02-01')
ON CONFLICT (sku) DO UPDATE
    SET price = EXCLUDED.price, updated_on = EXCLUDED.updated_on
RETURNING sku, price, updated_on;
```

```
   sku   | price  | updated_on
---------+--------+------------
 MOUSE   |  27.50 | 2025-02-01
 MONITOR | 249.00 | 2025-02-01
(2 rows)

INSERT 0 2
```

`INSERT 0 2`: `MONITOR` was inserted, `MOUSE` was updated, and the tag counts both.
Inside `DO UPDATE`:

- the table's name (or alias) means the **existing** row, and
- **`EXCLUDED`** is the special row holding what you **tried** to insert (the row that was
  "excluded" by the conflict).

### The conflict target is required

```sql
INSERT INTO lab_price_list VALUES ('MOUSE', 26.00, '2025-02-05')
ON CONFLICT DO UPDATE SET price = EXCLUDED.price;
```

```
ERROR:  ON CONFLICT DO UPDATE requires inference specification or constraint name
LINE 2: ON CONFLICT DO UPDATE SET price = EXCLUDED.price;
        ^
HINT:  For example, ON CONFLICT (column_name).
```

`DO UPDATE` must say which constraint's conflicts it handles. The target must match a
unique or primary-key constraint **exactly**:

```sql
INSERT INTO lab_price_list VALUES ('MOUSE', 26.00, '2025-02-05')
ON CONFLICT (price) DO UPDATE SET price = EXCLUDED.price;
```

```
ERROR:  there is no unique or exclusion constraint matching the ON CONFLICT specification
```

No unique constraint on `price`, so nothing can conflict on it. Two ways to name the
target:

| Form | Example | Notes |
|---|---|---|
| Column list | `ON CONFLICT (sku)` | Preferred. PostgreSQL finds the unique constraint on exactly those columns, in any order |
| Constraint name | `ON CONFLICT ON CONSTRAINT lab_price_list_pkey` | Breaks if the constraint is renamed or replaced |

(A third form targets a *partial unique index*, `ON CONFLICT (col) WHERE …`: a unique
index that covers only some rows, Day 79.)

### Building on the existing value

`EXCLUDED` can be combined with the old row. A per-day page-view counter:

```sql
CREATE TABLE lab_daily_views (
    view_date date,
    page      text,
    views     integer NOT NULL,
    PRIMARY KEY (view_date, page)
);
INSERT INTO lab_daily_views VALUES ('2025-02-01', '/home', 1)
ON CONFLICT (view_date, page) DO UPDATE SET views = lab_daily_views.views + EXCLUDED.views;
INSERT INTO lab_daily_views VALUES ('2025-02-01', '/home', 1)
ON CONFLICT (view_date, page) DO UPDATE SET views = lab_daily_views.views + EXCLUDED.views;
INSERT INTO lab_daily_views VALUES ('2025-02-01', '/home', 5)
ON CONFLICT (view_date, page) DO UPDATE SET views = lab_daily_views.views + EXCLUDED.views;
SELECT * FROM lab_daily_views;
```

```
CREATE TABLE
INSERT 0 1
INSERT 0 1
INSERT 0 1
 view_date  | page  | views
------------+-------+-------
 2025-02-01 | /home |     7
(1 row)
```

The first call inserted 1, the next two added 1 and 5: 7. The conflict target here is the
two-column primary key, so it lists both columns.

### Updating only when it's newer: `DO UPDATE … WHERE`

Feeds arrive out of order. Accept a price only if it's newer than the one stored:

```sql
INSERT INTO lab_price_list AS p VALUES ('MOUSE', 31.00, '2025-01-20')
ON CONFLICT (sku) DO UPDATE
    SET price = EXCLUDED.price, updated_on = EXCLUDED.updated_on
    WHERE EXCLUDED.updated_on > p.updated_on
RETURNING sku, price;
```

```
 sku | price
-----+-------
(0 rows)

INSERT 0 0
```

`INSERT 0 0` and no rows returned: the stored price is from 1 February, so the
20 January value was ignored. (`AS p` gives the target an alias, which saves typing
`lab_price_list.` everywhere.) ⚠️ In that `WHERE`, every column must say which row it
means:

```sql
INSERT INTO lab_price_list VALUES ('MOUSE', 31.00, '2025-01-20')
ON CONFLICT (sku) DO UPDATE SET price = EXCLUDED.price
    WHERE EXCLUDED.updated_on > updated_on;
```

```
ERROR:  column reference "updated_on" is ambiguous
LINE 3:     WHERE EXCLUDED.updated_on > updated_on;
                                        ^
```

A bare `updated_on` could be the existing row's or `EXCLUDED`'s, so it's ambiguous.

### One row, one change per statement

```sql
INSERT INTO lab_price_list VALUES ('HUB', 45.00, '2025-02-01'), ('HUB', 44.00, '2025-02-02')
ON CONFLICT (sku) DO UPDATE SET price = EXCLUDED.price;
```

```
ERROR:  ON CONFLICT DO UPDATE command cannot affect row a second time
HINT:  Ensure that no rows proposed for insertion within the same command have duplicate constrained values.
```

`DO UPDATE` refuses to update the same row twice in one statement. The docs call this a
*"deterministic"* statement: which of the two prices should win would otherwise depend on
processing order. Remove duplicates from the input first, e.g. `SELECT DISTINCT ON (sku) …
ORDER BY sku, updated_on DESC` (Day 5). Compare Day 60: `UPDATE … FROM` with duplicate
source rows applied one **silently**. `ON CONFLICT` and `MERGE` fail loudly.

### Upserts and identity gaps

```sql
CREATE TABLE lab_tags (tag_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text UNIQUE NOT NULL);
INSERT INTO lab_tags (name) VALUES ('sale');
INSERT INTO lab_tags (name) VALUES ('sale') ON CONFLICT (name) DO NOTHING;
INSERT INTO lab_tags (name) VALUES ('sale') ON CONFLICT (name) DO NOTHING;
INSERT INTO lab_tags (name) VALUES ('new') RETURNING tag_id;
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

`new` got ID 4, not 2. The identity value is drawn **before** PostgreSQL discovers the
conflict, and sequence values are never handed back (Day 54). A table upserted millions of
times can burn through IDs much faster than it gains rows. That's harmless with `bigint`
but a real outage risk with `integer` (about 2.1 billion).

---

## Part 4 — `MERGE`

`MERGE` joins a **source** to a **target** and, for each source row, runs the first
matching `WHEN` clause:

```sql
-- norun: syntax shape
MERGE INTO target t
USING source s ON t.key = s.key
WHEN MATCHED [AND condition] THEN UPDATE SET … | DELETE | DO NOTHING
WHEN NOT MATCHED [AND condition] THEN INSERT (…) VALUES (…) | DO NOTHING;
```

A supplier sends today's catalogue. Price changes update, new items insert, and items
marked discontinued are deleted:

```sql
CREATE TABLE lab_feed (sku text PRIMARY KEY, price numeric(10,2) NOT NULL, discontinued boolean NOT NULL);
INSERT INTO lab_feed VALUES
    ('MOUSE',   25.00, false),
    ('HUB',     49.99, false),
    ('CABLE',    9.99, true),
    ('WEBCAM',  69.00, false);
SELECT * FROM lab_price_list ORDER BY sku;
```

```
CREATE TABLE
INSERT 0 4
   sku    | price  | updated_on
----------+--------+------------
 CABLE    |   9.99 | 2025-02-01
 HUB      |  49.99 | 2025-01-10
 KEYBOARD |  89.99 | 2025-02-01
 MONITOR  | 249.00 | 2025-02-01
 MOUSE    |  27.50 | 2025-02-01
(5 rows)
```

```sql
MERGE INTO lab_price_list t
USING lab_feed s ON t.sku = s.sku
WHEN MATCHED AND s.discontinued THEN
    DELETE
WHEN MATCHED AND t.price <> s.price THEN
    UPDATE SET price = s.price, updated_on = DATE '2025-02-10'
WHEN MATCHED THEN DO NOTHING
WHEN NOT MATCHED AND NOT s.discontinued THEN
    INSERT (sku, price, updated_on) VALUES (s.sku, s.price, DATE '2025-02-10');
```

```
MERGE 3
```

```sql
SELECT * FROM lab_price_list ORDER BY sku;
```

```
   sku    | price  | updated_on
----------+--------+------------
 HUB      |  49.99 | 2025-01-10
 KEYBOARD |  89.99 | 2025-02-01
 MONITOR  | 249.00 | 2025-02-01
 MOUSE    |  25.00 | 2025-02-10
 WEBCAM   |  69.00 | 2025-02-10
(5 rows)
```

`MERGE 3`: `CABLE` deleted, `MOUSE` updated, `WEBCAM` inserted. `HUB` matched with an
unchanged price, so `DO NOTHING` skipped it, and items not in the feed (`KEYBOARD`,
`MONITOR`) weren't touched at all. The tag counts rows **changed** in any way.

The rules:

- Each source row is classified **once**, as `MATCHED` or `NOT MATCHED`, and then the
  `WHEN` clauses of that kind are tried **in order**. The first true one runs, and no
  others.
- A `WHEN` clause without `AND` catches everything left, so it must be the **last** of its
  kind:

```sql
MERGE INTO lab_price_list t USING lab_feed s ON t.sku = s.sku
WHEN MATCHED THEN UPDATE SET price = s.price
WHEN MATCHED AND s.discontinued THEN DELETE;
```

```
ERROR:  unreachable WHEN clause specified after unconditional WHEN clause
```

- `NOT MATCHED` means "the source row has no target row", so only `INSERT` or
  `DO NOTHING` are allowed there.

### `MERGE` refuses duplicate matches

```sql
MERGE INTO lab_price_list t
USING (VALUES ('HUB', 40.00), ('HUB', 41.00)) AS s(sku, price) ON t.sku = s.sku
WHEN MATCHED THEN UPDATE SET price = s.price;
```

```
ERROR:  MERGE command cannot affect row a second time
HINT:  Ensure that not more than one source row matches any one target row.
```

The same protection as `ON CONFLICT`, and the opposite of `UPDATE … FROM`.

### What PostgreSQL 16's `MERGE` can't do

```sql
MERGE INTO lab_price_list t USING lab_feed s ON t.sku = s.sku
WHEN MATCHED THEN UPDATE SET price = s.price
RETURNING t.sku;
```

```
ERROR:  syntax error at or near "RETURNING"
LINE 3: RETURNING t.sku;
        ^
```

PostgreSQL 17 added `RETURNING` to `MERGE` (with a `merge_action()` function that says
whether each row was inserted, updated or deleted), `WHEN NOT MATCHED BY SOURCE` (act on
target rows **missing** from the source, such as deleting them) and `MERGE` into
updatable views. On 16, use a separate `DELETE … WHERE NOT EXISTS` for missing rows.

---

## Part 5 — `ON CONFLICT` or `MERGE`?

| | `INSERT … ON CONFLICT` | `MERGE` |
|---|---|---|
| Standard SQL | no, 🐘 PostgreSQL (SQLite has a similar form) | yes (also in SQL Server, Oracle) |
| Requires a unique constraint | yes, the conflict target | no, any join condition |
| Actions | insert, or update / skip | insert, update, delete, skip, with conditions |
| Concurrent inserts of the same key | guaranteed insert-or-update, no error | can fail with a unique violation |
| `RETURNING` in PostgreSQL 16 | yes | no (17+) |

The concurrency row is the important one. The docs say `MERGE` *"does not guarantee that
either `INSERT` or `UPDATE` will occur"*: if another session inserts the same key while
your `MERGE` runs, *"a uniqueness violation error is raised"*. `ON CONFLICT` was built
for exactly that case.

> **Rule of thumb:** for "insert or update one row by its key" from an application with
> many concurrent writers, use `ON CONFLICT`. For batch syncs of a whole table, especially
> with deletes or several conditions, use `MERGE` (and retry on a unique violation if
> others may write concurrently).

Other databases: MySQL writes `INSERT … ON DUPLICATE KEY UPDATE` (with `VALUES(col)` or a
row alias instead of `EXCLUDED`); SQL Server and Oracle use `MERGE`.

---

## Part 6 — Idempotent writes

A write is **idempotent** if running it twice leaves the same state as running it once.
It matters because messages get **retried**: a network timeout, a crashed worker, or a
queue that delivers "at least once" will send the same request again, and the database
must not double-apply it.

- `ON CONFLICT (sku) DO UPDATE SET price = EXCLUDED.price` is idempotent: setting a value
  twice gives the same value.
- `ON CONFLICT … SET views = views + EXCLUDED.views` is **not**: each retry adds again.

The standard fix for non-idempotent operations is an **idempotency key**: every request
carries a unique ID, and the database remembers which IDs it has applied.

```sql
CREATE TABLE lab_wallet (customer_id integer PRIMARY KEY, balance numeric(10,2) NOT NULL);
CREATE TABLE lab_applied (request_id text PRIMARY KEY);
INSERT INTO lab_wallet VALUES (1, 100.00);
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 1
```

Apply "credit customer 1 with 25.00, request `req-001`" so a repeat changes nothing:

```sql
WITH first_time AS (
    INSERT INTO lab_applied VALUES ('req-001') ON CONFLICT DO NOTHING RETURNING request_id
)
UPDATE lab_wallet SET balance = balance + 25.00
WHERE  customer_id = 1 AND EXISTS (SELECT 1 FROM first_time)
RETURNING customer_id, balance;
```

```
 customer_id | balance
-------------+---------
           1 |  125.00
(1 row)

UPDATE 1
```

The same request, retried:

```sql
WITH first_time AS (
    INSERT INTO lab_applied VALUES ('req-001') ON CONFLICT DO NOTHING RETURNING request_id
)
UPDATE lab_wallet SET balance = balance + 25.00
WHERE  customer_id = 1 AND EXISTS (SELECT 1 FROM first_time)
RETURNING customer_id, balance;
```

```
 customer_id | balance
-------------+---------
(0 rows)

UPDATE 0
```

`UPDATE 0`: the key was already recorded, so `DO NOTHING` returned no row and the update's
`EXISTS` was false. Because both happen in **one statement**, the key and the credit are
saved together or not at all. Payment APIs such as Stripe's expose exactly this idea as an
`Idempotency-Key` header.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | "Check, then insert" with concurrent writers | Duplicate-key errors, or duplicate rows with no constraint | `ON CONFLICT` on a unique constraint |
| 2 | `ON CONFLICT DO UPDATE` without a target | Error: requires inference specification | Name the columns: `ON CONFLICT (sku)` |
| 3 | Target with no matching unique constraint | Error: no unique or exclusion constraint matching | Add the constraint (or index) first |
| 4 | Same key twice in one upsert | *cannot affect row a second time* | Deduplicate the input first (`DISTINCT ON`) |
| 5 | Unqualified column in `DO UPDATE … WHERE`/`SET` | *ambiguous* error | Use `EXCLUDED.col` and an alias for the table |
| 6 | Counting rows from `INSERT n` | Counts inserted **plus** updated rows | Use `RETURNING` |
| 7 | Upserting into an `integer` identity table at high volume | Every conflict burns an ID; IDs run out | `bigint` identities; `DO NOTHING` checks first if cheap |
| 8 | Counter upserts on retried messages | Double counting | Idempotency keys |
| 9 | `MERGE` with concurrent inserters | Unique-violation errors | `ON CONFLICT`, or retry |
| 10 | A `WHEN` without `AND` before other clauses of its kind | *unreachable WHEN clause* error | Put the unconditional clause last |

---

## Interview angles

- **Junior**: "How do you insert a row only if it doesn't exist?" → `INSERT … ON CONFLICT
  DO NOTHING` (on a unique constraint). Mention why `WHERE NOT EXISTS` alone isn't safe
  with concurrent writers.
- **Mid**: "Write an upsert." → `ON CONFLICT (key) DO UPDATE SET col = EXCLUDED.col`, and
  explain `EXCLUDED`. Bonus: `WHERE EXCLUDED.updated_at > t.updated_at` for out-of-order
  updates.
- **Mid**: "`MERGE` vs `ON CONFLICT`?" → Standard vs PostgreSQL-only; `MERGE` can delete and
  doesn't need a unique constraint; `ON CONFLICT` is the one that's safe under concurrent
  inserts.
- **Senior**: "Make a payment endpoint safe to retry." → Idempotency key stored with a
  unique constraint, recorded in the **same transaction** as the effect (Day 82); a retry
  finds the key and returns the original result instead of charging again.
- **Senior**: "Why did our identity column run out when the table only has 50 million
  rows?" → Every `ON CONFLICT` attempt draws a sequence value; sequences never roll back.
  Use `bigint`.

### 🏢 Reported in real interviews

- **Amazon, Uber** (reported in data-engineering rounds): "load a daily feed into a table,
  updating existing rows and inserting new ones", i.e. upsert or `MERGE`, often followed by
  "what if the feed contains the same key twice?" (Parts 3 and 4).
- **Stripe** and other payments companies (reported in system-design rounds): "design an
  API that is safe to retry". Idempotency keys, Part 6. Stripe's public API documentation
  describes the `Idempotency-Key` header.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| transaction | A group of statements that succeed or fail as one unit — all of them happen, or none do. | — | Day 82 |
| partial unique index | A unique index that covers only the rows matching a `WHERE`, e.g. "one *active* subscription per user". | — | Day 79 |
| view / updatable view | A saved query you can select from like a table; a simple one can also take `INSERT`/`UPDATE`/`DELETE`, passed through to its table. | — | Day 89 |

---

## Practice

> **Available:** everything from Days 1–60, plus `ON CONFLICT DO NOTHING / DO UPDATE`,
> `EXCLUDED`, conflict targets, `DO UPDATE … WHERE`, `MERGE`, idempotency keys.
>
> **Not available:** `ALTER TABLE`, `CREATE INDEX`, transactions.
>
> Build `lab_` tables first; never change the real tables.

### Section A — Drill (new concept only)

1. Create `lab_settings (user_id, setting, value)` with a primary key on `(user_id, setting)`.
   Insert `(1, 'theme', 'dark')` twice with `ON CONFLICT DO NOTHING`. What are the two tags?
2. Upsert `(1, 'theme', 'light')` so the stored value changes. Return the row.
3. Upsert `(1, 'theme', 'light')` and `(1, 'lang', 'en')` in one statement. What's the tag,
   and why?
4. Write an upsert that only updates if the value actually differs (so an identical upsert
   reports `INSERT 0 0`).
5. Use `ON CONFLICT ON CONSTRAINT` with the primary key's name.
6. Try `ON CONFLICT (setting) DO NOTHING`. Read the error.
7. Upsert `(2, 'theme', 'dark')` and `(2, 'theme', 'light')` in one statement with
   `DO UPDATE`. Read the error. Does `DO NOTHING` behave differently?
8. Keep a login counter per user: three calls for user 7 should leave `logins = 3`.
9. With `MERGE`, sync `lab_settings` from a source of three rows: one change, one
   unchanged, one new. What's the tag?
10. Add a `WHEN MATCHED AND … THEN DELETE` clause that deletes settings whose new value is
    `'default'`.
11. Put an unconditional `WHEN MATCHED` before a conditional one. Read the error.
12. Show that a failed (skipped) `ON CONFLICT` insert still uses an identity value.

### Section B — Combination (with Days 01–60)

13. Build `lab_product_sales (product_id PRIMARY KEY, units, revenue)`. Load January 2024's
    sales (goods per product from `order_items` + `orders`), then upsert February 2024's
    so `units` and `revenue` **accumulate**. Which product's row was updated rather than
    inserted, and what does the second load's tag count?
14. Build `lab_customer_last_order (customer_id PRIMARY KEY, last_order_date)` and an
    upsert that only ever moves the date **forward**. Load each customer's earliest order,
    then each customer's latest, and check the table against `max(order_date)` with
    `EXCEPT`. Why can't you load all 60 orders in one `DO UPDATE` statement?
15. Some feeds contain duplicate keys. Upsert the latest price per SKU from a feed with two
    rows for one SKU, using `DISTINCT ON` to deduplicate first.
16. With `MERGE`, subtract every product's total units ever sold from a `lab_stock` copy of
    `products`, deleting any whose stock would go to zero or below. Report the tag and the
    deleted products.
17. Write an idempotent "apply refund" using a request-ID table: refunding order 8's
    payment twice with the same request ID changes the balance once.
18. Rewrite Day 59's "insert if missing" (`NOT EXISTS`) pattern with `ON CONFLICT`, for a
    copy of `categories` receiving `Laptops`, `Drones` and `Toys`. What does
    the table need first?

### Section C — Recall (Days 46, 54, 58, 60)

19. (Day 60) Swap two columns with one `UPDATE`. Why does it work?
20. (Day 58) Which constraint stops two `lab_settings` rows for the same user and
    setting? Read it from the catalog.
21. (Day 54) A table's identity column last handed out 10. The next five inserts fail on a
    `CHECK` constraint. What ID does the next successful insert get, and why?
22. (Day 46) Show every order's goods next to its customer's average order goods.

### Section D — Challenge

23. A device sends its temperature every minute, sometimes twice (retries) and sometimes
    out of order. Design the table and the single statement that stores only the
    **latest** reading per device and is safe to retry.
24. Explain exactly how two concurrent sessions can both insert the same email with the
    `INSERT … SELECT … WHERE NOT EXISTS` pattern, and why a unique constraint plus
    `ON CONFLICT` doesn't have that problem.
25. Your nightly job must make `lab_price_list` exactly match a feed, including removing
    SKUs missing from the feed. Write it for PostgreSQL 16, and say how it changes on 17.

---

## Solutions

### Section A

**1.**
```sql
CREATE TABLE lab_settings (user_id integer, setting text, value text NOT NULL, PRIMARY KEY (user_id, setting));
INSERT INTO lab_settings VALUES (1, 'theme', 'dark') ON CONFLICT DO NOTHING;
INSERT INTO lab_settings VALUES (1, 'theme', 'dark') ON CONFLICT DO NOTHING;
```

```
CREATE TABLE
INSERT 0 1
INSERT 0 0
```

`INSERT 0 1`, then `INSERT 0 0`.

**2.**
```sql
INSERT INTO lab_settings VALUES (1, 'theme', 'light')
ON CONFLICT (user_id, setting) DO UPDATE SET value = EXCLUDED.value
RETURNING *;
```

```
 user_id | setting | value
---------+---------+-------
       1 | theme   | light
(1 row)

INSERT 0 1
```

**3.**
```sql
INSERT INTO lab_settings VALUES (1, 'theme', 'light'), (1, 'lang', 'en')
ON CONFLICT (user_id, setting) DO UPDATE SET value = EXCLUDED.value;
```

```
INSERT 0 2
```

`INSERT 0 2`: `lang` was inserted and `theme` was updated, to the value it already had.
Both count.

**4.**
```sql
INSERT INTO lab_settings AS s VALUES (1, 'theme', 'light')
ON CONFLICT (user_id, setting) DO UPDATE SET value = EXCLUDED.value
WHERE s.value IS DISTINCT FROM EXCLUDED.value;
```

```
INSERT 0 0
```

**5.**
```sql
INSERT INTO lab_settings VALUES (1, 'theme', 'blue')
ON CONFLICT ON CONSTRAINT lab_settings_pkey DO UPDATE SET value = EXCLUDED.value
RETURNING *;
```

```
 user_id | setting | value
---------+---------+-------
       1 | theme   | blue
(1 row)

INSERT 0 1
```

**6.**
```sql
INSERT INTO lab_settings VALUES (1, 'theme', 'dark') ON CONFLICT (setting) DO NOTHING;
```

```
ERROR:  there is no unique or exclusion constraint matching the ON CONFLICT specification
```

The only unique constraint is on `(user_id, setting)`; `(setting)` alone matches nothing.

**7.**
```sql
INSERT INTO lab_settings VALUES (2, 'theme', 'dark'), (2, 'theme', 'light')
ON CONFLICT (user_id, setting) DO UPDATE SET value = EXCLUDED.value;
```

```
ERROR:  ON CONFLICT DO UPDATE command cannot affect row a second time
HINT:  Ensure that no rows proposed for insertion within the same command have duplicate constrained values.
```

```sql
INSERT INTO lab_settings VALUES (2, 'theme', 'dark'), (2, 'theme', 'light')
ON CONFLICT (user_id, setting) DO NOTHING
RETURNING *;
```

```
 user_id | setting | value
---------+---------+-------
       2 | theme   | dark
(1 row)

INSERT 0 1
```

`DO NOTHING` doesn't fail: the first row is inserted, the second conflicts with it and is
skipped.

**8.**
```sql
CREATE TABLE lab_logins (user_id integer PRIMARY KEY, logins integer NOT NULL);
INSERT INTO lab_logins VALUES (7, 1) ON CONFLICT (user_id) DO UPDATE SET logins = lab_logins.logins + 1;
INSERT INTO lab_logins VALUES (7, 1) ON CONFLICT (user_id) DO UPDATE SET logins = lab_logins.logins + 1;
INSERT INTO lab_logins VALUES (7, 1) ON CONFLICT (user_id) DO UPDATE SET logins = lab_logins.logins + 1;
SELECT * FROM lab_logins;
```

```
CREATE TABLE
INSERT 0 1
INSERT 0 1
INSERT 0 1
 user_id | logins
---------+--------
       7 |      3
(1 row)
```

**9.**
```sql
MERGE INTO lab_settings t
USING (VALUES (1, 'theme', 'dark'), (1, 'lang', 'en'), (1, 'tz', 'UTC')) AS s(user_id, setting, value)
ON t.user_id = s.user_id AND t.setting = s.setting
WHEN MATCHED AND t.value <> s.value THEN UPDATE SET value = s.value
WHEN NOT MATCHED THEN INSERT VALUES (s.user_id, s.setting, s.value);
```

```
MERGE 2
```

`MERGE 2`: `theme` changed, `tz` inserted; `lang` matched but no clause applied.

**10.**
```sql
MERGE INTO lab_settings t
USING (VALUES (1, 'tz', 'default'), (1, 'lang', 'fr')) AS s(user_id, setting, value)
ON t.user_id = s.user_id AND t.setting = s.setting
WHEN MATCHED AND s.value = 'default' THEN DELETE
WHEN MATCHED THEN UPDATE SET value = s.value
WHEN NOT MATCHED THEN INSERT VALUES (s.user_id, s.setting, s.value);
SELECT * FROM lab_settings ORDER BY user_id, setting;
```

```
MERGE 2
 user_id | setting | value
---------+---------+-------
       1 | lang    | fr
       1 | theme   | dark
       2 | theme   | dark
(3 rows)
```

**11.**
```sql
MERGE INTO lab_settings t
USING (VALUES (1, 'lang', 'de')) AS s(user_id, setting, value)
ON t.user_id = s.user_id AND t.setting = s.setting
WHEN MATCHED THEN UPDATE SET value = s.value
WHEN MATCHED AND s.value = 'default' THEN DELETE;
```

```
ERROR:  unreachable WHEN clause specified after unconditional WHEN clause
```

**12.**
```sql
CREATE TABLE lab_labels (label_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text UNIQUE NOT NULL);
INSERT INTO lab_labels (name) VALUES ('a'), ('b');
INSERT INTO lab_labels (name) VALUES ('a'), ('b') ON CONFLICT (name) DO NOTHING;
INSERT INTO lab_labels (name) VALUES ('c') RETURNING label_id;
```

```
CREATE TABLE
INSERT 0 2
INSERT 0 0
 label_id
----------
        5
(1 row)

INSERT 0 1
```

`c` got 5: IDs 3 and 4 were drawn for the two skipped rows.

### Section B

**13.**
```sql
CREATE TABLE lab_product_sales (product_id integer PRIMARY KEY, units integer NOT NULL, revenue numeric(12,2) NOT NULL);
INSERT INTO lab_product_sales
SELECT oi.product_id, sum(oi.quantity), sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))
FROM   order_items oi JOIN orders o ON o.order_id = oi.order_id
WHERE  o.order_date >= '2024-01-01' AND o.order_date < '2024-02-01'
GROUP  BY oi.product_id;
INSERT INTO lab_product_sales AS t
SELECT oi.product_id, sum(oi.quantity), sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))
FROM   order_items oi JOIN orders o ON o.order_id = oi.order_id
WHERE  o.order_date >= '2024-02-01' AND o.order_date < '2024-03-01'
GROUP  BY oi.product_id
ON CONFLICT (product_id) DO UPDATE
    SET units = t.units + EXCLUDED.units, revenue = t.revenue + EXCLUDED.revenue;
SELECT * FROM lab_product_sales WHERE units > 1;
```

```
CREATE TABLE
INSERT 0 8
INSERT 0 7
 product_id | units | revenue
------------+-------+---------
          7 |     3 |   89.97
(1 row)
```

Product 7 (Wireless Mouse) sold 2 in January and 1 in February, so its row was updated
to 3; every other February product was new. `INSERT 0 7` counts 6 inserts **plus** 1
update. The `GROUP BY` makes each product appear once per load, so the upsert never sees
a key twice.

**14.**
```sql
CREATE TABLE lab_customer_last_order (customer_id integer PRIMARY KEY, last_order_date date NOT NULL);
INSERT INTO lab_customer_last_order AS t
SELECT DISTINCT ON (customer_id) customer_id, order_date FROM orders ORDER BY customer_id, order_date
ON CONFLICT (customer_id) DO UPDATE SET last_order_date = EXCLUDED.last_order_date
WHERE EXCLUDED.last_order_date > t.last_order_date;
INSERT INTO lab_customer_last_order AS t
SELECT customer_id, max(order_date) FROM orders GROUP BY customer_id
ON CONFLICT (customer_id) DO UPDATE SET last_order_date = EXCLUDED.last_order_date
WHERE EXCLUDED.last_order_date > t.last_order_date;
SELECT customer_id, last_order_date FROM lab_customer_last_order
EXCEPT
SELECT customer_id, max(order_date) FROM orders GROUP BY customer_id;
```

```
CREATE TABLE
INSERT 0 20
INSERT 0 15
 customer_id | last_order_date
-------------+-----------------
(0 rows)
```

The first load stored each customer's **earliest** order (one row per customer, so no
"second time" error); the second load replaced only the dates that were later. Zero rows
in the `EXCEPT`: the table matches `max(order_date)`. Feeding all 60 orders in a single
statement would fail, because customers with several orders would hit the same row
twice; that's why the input is reduced to one row per customer each time.

**15.**
```sql
CREATE TABLE lab_feed2 (sku text NOT NULL, price numeric(10,2) NOT NULL, updated_on date NOT NULL);
INSERT INTO lab_feed2 VALUES ('MOUSE', 24.00, '2025-03-01'), ('MOUSE', 23.50, '2025-03-02'), ('PAD', 12.00, '2025-03-01');
INSERT INTO lab_price_list AS p
SELECT DISTINCT ON (sku) sku, price, updated_on FROM lab_feed2 ORDER BY sku, updated_on DESC
ON CONFLICT (sku) DO UPDATE SET price = EXCLUDED.price, updated_on = EXCLUDED.updated_on
WHERE EXCLUDED.updated_on > p.updated_on
RETURNING sku, price, updated_on;
```

```
CREATE TABLE
INSERT 0 3
  sku  | price | updated_on
-------+-------+------------
 MOUSE | 23.50 | 2025-03-02
 PAD   | 12.00 | 2025-03-01
(2 rows)

INSERT 0 2
```

**16.**
```sql
CREATE TABLE lab_stock (product_id integer PRIMARY KEY, product_name text NOT NULL, stock integer NOT NULL);
INSERT INTO lab_stock SELECT product_id, product_name, stock_quantity FROM products;
MERGE INTO lab_stock t
USING (
    SELECT product_id, sum(quantity) AS units FROM order_items GROUP BY product_id
) s ON t.product_id = s.product_id
WHEN MATCHED AND t.stock - s.units <= 0 THEN DELETE
WHEN MATCHED THEN UPDATE SET stock = t.stock - s.units;
```

```
CREATE TABLE
INSERT 0 25
MERGE 22
```

```sql
SELECT p.product_id, p.product_name FROM products p
WHERE NOT EXISTS (SELECT 1 FROM lab_stock s WHERE s.product_id = p.product_id) ORDER BY 1;
```

```
 product_id |   product_name
------------+------------------
          3 | Budget Laptop 15
(1 row)
```

`MERGE 22`: the 22 products that have ever sold, 21 updated and 1 deleted (Budget
Laptop 15 had 0 in stock and 4 sold). The 3 never-sold products didn't match the source,
so they're untouched. `MERGE` has no `RETURNING` in PostgreSQL 16, so the deleted rows are found afterwards by
comparing with the original table.

**17.**
```sql
CREATE TABLE lab_balances (order_id integer PRIMARY KEY, refunded numeric(10,2) NOT NULL);
CREATE TABLE lab_refund_requests (request_id text PRIMARY KEY);
INSERT INTO lab_balances VALUES (8, 0);
WITH first_time AS (
    INSERT INTO lab_refund_requests VALUES ('refund-8-a') ON CONFLICT DO NOTHING RETURNING request_id
)
UPDATE lab_balances SET refunded = refunded + 50
WHERE order_id = 8 AND EXISTS (SELECT 1 FROM first_time);
WITH first_time AS (
    INSERT INTO lab_refund_requests VALUES ('refund-8-a') ON CONFLICT DO NOTHING RETURNING request_id
)
UPDATE lab_balances SET refunded = refunded + 50
WHERE order_id = 8 AND EXISTS (SELECT 1 FROM first_time);
SELECT * FROM lab_balances;
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 1
UPDATE 1
UPDATE 0
 order_id | refunded
----------+----------
        8 |    50.00
(1 row)
```

**18.** The table needs a **unique constraint** on the name first; `ON CONFLICT` has
nothing to detect a conflict with otherwise.
```sql
CREATE TABLE lab_cats (category_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, category_name text UNIQUE NOT NULL);
INSERT INTO lab_cats (category_name) SELECT category_name FROM categories;
INSERT INTO lab_cats (category_name) VALUES ('Laptops'), ('Drones'), ('Toys')
ON CONFLICT (category_name) DO NOTHING
RETURNING category_name;
```

```
CREATE TABLE
INSERT 0 10
 category_name
---------------
 Drones
 Toys
(2 rows)

INSERT 0 2
```

**Clean up:**
```sql
DROP TABLE lab_price_list, lab_daily_views, lab_tags, lab_feed, lab_wallet, lab_applied,
           lab_settings, lab_logins, lab_labels, lab_product_sales, lab_customer_last_order,
           lab_feed2, lab_stock, lab_balances, lab_refund_requests, lab_cats;
```

```
DROP TABLE
```

### Section C

**19.**
```sql
CREATE TABLE lab_ab (id integer PRIMARY KEY, a text, b text);
INSERT INTO lab_ab VALUES (1, 'left', 'right');
UPDATE lab_ab SET a = b, b = a RETURNING *;
DROP TABLE lab_ab;
```

```
CREATE TABLE
INSERT 0 1
 id |   a   |  b
----+-------+------
  1 | right | left
(1 row)

UPDATE 1
DROP TABLE
```

Every right-hand side is computed from the row as it was **before** the update (Day 60).

**20.**
```sql
CREATE TABLE lab_settings (user_id integer, setting text, value text NOT NULL, PRIMARY KEY (user_id, setting));
SELECT conname, contype, pg_get_constraintdef(oid) FROM pg_constraint
WHERE conrelid = 'lab_settings'::regclass AND contype = 'p';
DROP TABLE lab_settings;
```

```
CREATE TABLE
      conname      | contype |      pg_get_constraintdef
-------------------+---------+--------------------------------
 lab_settings_pkey | p       | PRIMARY KEY (user_id, setting)
(1 row)

DROP TABLE
```

**21.** 16. The ID is drawn before the `CHECK` runs, so each failed insert consumed a
value (11–15); sequences never give values
back, so gaps are normal (Day 54).

**22.**
```sql
WITH og AS (
    SELECT o.order_id, o.customer_id, sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)) AS goods
    FROM orders o JOIN order_items oi ON oi.order_id = o.order_id GROUP BY o.order_id, o.customer_id
)
SELECT order_id, customer_id, round(goods, 2) AS goods,
       round(avg(goods) OVER (PARTITION BY customer_id), 2) AS customer_avg
FROM og ORDER BY customer_id, order_id LIMIT 6;
```

```
 order_id | customer_id | goods  | customer_avg
----------+-------------+--------+--------------
        3 |           1 | 119.45 |       274.07
       15 |           1 | 249.97 |       274.07
       27 |           1 | 189.98 |       274.07
       40 |           1 | 498.00 |       274.07
       50 |           1 | 338.00 |       274.07
       59 |           1 | 249.00 |       274.07
(6 rows)
```

### Section D

**23.**
```sql
-- norun
CREATE TABLE device_latest (
    device_id   bigint PRIMARY KEY,
    reading_at  timestamptz NOT NULL,
    temperature numeric(5,2) NOT NULL
);
INSERT INTO device_latest AS d VALUES ($1, $2, $3)
ON CONFLICT (device_id) DO UPDATE
    SET reading_at = EXCLUDED.reading_at, temperature = EXCLUDED.temperature
    WHERE EXCLUDED.reading_at > d.reading_at;
```
The primary key makes one row per device. The upsert is safe under concurrency, and a
retry of the same reading is a no-op: the `WHERE` is false because the timestamp isn't
**newer**. An older, late-arriving reading is ignored for the same reason. `$1, $2, $3`
are the parameters the application sends.

**24.** Session A runs the `NOT EXISTS` check and sees no row; before A inserts, session B
runs the same check and also sees no row (A's row isn't there yet). Both insert. Without a
unique constraint you now have two rows; with one, the second insert waits for the first
to commit and then fails with a duplicate-key error. `ON CONFLICT` relies on the unique
constraint itself: the check and the insert are a single operation at the index, and if
another session's row is in the way, PostgreSQL waits for it and then takes the
alternative action (skip or update) instead of failing. That's the "atomic insert or
update" guarantee.

**25.** On 16, two statements: a `MERGE` (or an upsert) for changes and inserts, and a
`DELETE` for rows missing from the feed.
```sql
-- norun
MERGE INTO lab_price_list t USING feed s ON t.sku = s.sku
WHEN MATCHED AND t.price <> s.price THEN UPDATE SET price = s.price, updated_on = current_date
WHEN NOT MATCHED THEN INSERT VALUES (s.sku, s.price, current_date);
DELETE FROM lab_price_list t WHERE NOT EXISTS (SELECT 1 FROM feed s WHERE s.sku = t.sku);
```
Wrap both in a transaction (Day 82) so readers never see the half-synced state. On 17+,
`WHEN NOT MATCHED BY SOURCE THEN DELETE` folds the delete into the single `MERGE`.

---

## Day 61 Checklist

- [ ] I can explain why "check, then insert" isn't safe with concurrent writers
- [ ] I can use `ON CONFLICT DO NOTHING`, and read `RETURNING` to see what was inserted
- [ ] I can write an upsert with `ON CONFLICT (key) DO UPDATE SET … = EXCLUDED.…`
- [ ] I can make an upsert update only newer or changed rows with `WHERE`
- [ ] I know `DO UPDATE` needs a matching unique constraint and fails on duplicate input keys
- [ ] I know upserts consume identity values
- [ ] I can write a `MERGE` with conditional `WHEN` clauses and know their order rules
- [ ] I can choose between `ON CONFLICT` and `MERGE`, including under concurrency
- [ ] I can make a non-idempotent write safe to retry with an idempotency key

---

## What's next

**Day 62 — `ALTER TABLE` and migrations.** Real schemas change: columns get added,
renamed, retyped and dropped while the application keeps running. Tomorrow: every common
`ALTER TABLE` form, which changes are instant and which rewrite the whole table, the locks
they take, and the expand–contract playbook for changing a live schema without downtime.
