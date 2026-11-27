# Day 56 — Primary Keys

> **Phase** 7 · DDL & Data Modeling
> **Level** Intermediate
> **Time** 90–120 minutes
> **Prerequisites** Days 01–55
> **New concepts** `PRIMARY KEY` (= `UNIQUE` + `NOT NULL`, one per table) · the `_pkey` index · composite primary keys · natural vs surrogate keys · the "surrogate key + unique natural key" pattern · `uuid` and `gen_random_uuid()` · `uuid` vs `bigint` at scale (size, index locality, UUIDv7) · keys in the relational model: superkey, candidate key, primary key, alternate key · finding primary keys (and tables without one) in the catalog · "unique in the data" is not "a key"

---

## Why this matters

Every row needs an identity: a way to say "**this** row and no other". Without one,
you can't reliably update or delete a single row, other tables can't point at it
(Day 57), and duplicate rows creep in unnoticed. Yesterday you saw the ingredients,
`UNIQUE` and `NOT NULL`; a **primary key** combines them and declares, *this is the
identifier*.

The constraint is simple. The **design choice** isn't, and it's one of the most
common schema-design interview topics: natural or surrogate? `integer`, `bigint` or
`uuid`? One column or several? Each choice spreads into every foreign key and index
that refers to the table, and it's expensive to change later.

---

## Part 1 — `PRIMARY KEY`

```sql
CREATE TABLE lab_products (
    product_id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku          text NOT NULL UNIQUE,
    product_name text NOT NULL
);
```

```
CREATE TABLE
```

```sql
\d lab_products
```

```
                         Table "public.lab_products"
    Column    |  Type  | Collation | Nullable |           Default
--------------+--------+-----------+----------+------------------------------
 product_id   | bigint |           | not null | generated always as identity
 sku          | text   |           | not null |
 product_name | text   |           | not null |
Indexes:
    "lab_products_pkey" PRIMARY KEY, btree (product_id)
    "lab_products_sku_key" UNIQUE CONSTRAINT, btree (sku)
```

A primary key is **unique and not null**, enforced by a unique B-tree index named
`<table>_pkey`. Day 54's duplicate-ID problem can no longer happen:

```sql
INSERT INTO lab_products (sku, product_name) VALUES ('KB-001', 'Keyboard');
```

```
INSERT 0 1
```

```sql
INSERT INTO lab_products (product_id, sku, product_name) OVERRIDING SYSTEM VALUE VALUES (1, 'KB-002', 'Keyboard 2');
```

```
ERROR:  duplicate key value violates unique constraint "lab_products_pkey"
DETAIL:  Key (product_id)=(1) already exists.
```

```sql
INSERT INTO lab_products (product_id, sku, product_name) OVERRIDING SYSTEM VALUE VALUES (NULL, 'KB-003', 'Keyboard 3');
```

```
ERROR:  null value in column "product_id" of relation "lab_products" violates not-null constraint
DETAIL:  Failing row contains (null, KB-003, Keyboard 3).
```

**One per table.** A table can have many `UNIQUE` constraints, but only one primary
key:

```sql
CREATE TABLE lab_twokeys (a int PRIMARY KEY, b int PRIMARY KEY);
```

```
ERROR:  multiple primary keys for table "lab_twokeys" are not allowed
LINE 1: ...REATE TABLE lab_twokeys (a int PRIMARY KEY, b int PRIMARY KE...
                                                             ^
```

If you meant "the **pair** identifies the row", that's a composite key (Part 2).

**So what does `PRIMARY KEY` add over `UNIQUE NOT NULL`?** Two things. It's **the**
identifier: tools, ORMs and foreign keys default to it (`REFERENCES customers` with no
column means the primary key, Day 57). And it documents intent: other unique columns
are *alternate* ways to find a row; this is *the* identity. Every table should have
one. Tables without a primary key are also a problem for logical replication (Day
101), which needs a way to identify each changed row.

---

## Part 2 — Composite keys

When the combination of several columns identifies a row, the key can span them:

```sql
CREATE TABLE lab_enrolment (
    student_id  integer,
    course_id   integer,
    enrolled_on date NOT NULL,
    PRIMARY KEY (student_id, course_id)
);
```

```
CREATE TABLE
```

```sql
\d lab_enrolment
```

```
              Table "public.lab_enrolment"
   Column    |  Type   | Collation | Nullable | Default
-------------+---------+-----------+----------+---------
 student_id  | integer |           | not null |
 course_id   | integer |           | not null |
 enrolled_on | date    |           | not null |
Indexes:
    "lab_enrolment_pkey" PRIMARY KEY, btree (student_id, course_id)
```

The key columns became `not null` automatically. Each column alone may repeat; the
pair may not:

```sql
INSERT INTO lab_enrolment VALUES (1, 101, '2025-01-10');
INSERT INTO lab_enrolment VALUES (1, 102, '2025-01-10');
```

```
INSERT 0 1
INSERT 0 1
```

```sql
INSERT INTO lab_enrolment VALUES (1, 101, '2025-02-01');
```

```
ERROR:  duplicate key value violates unique constraint "lab_enrolment_pkey"
DETAIL:  Key (student_id, course_id)=(1, 101) already exists.
```

Composite keys are natural for **link tables** (a student–course, a tag–article), where
the pair *is* the fact. The order of columns in the key matters for the index: it can
quickly find "all courses of student 1" (leading column), but not "all students of
course 101" (Day 74).

`shopdb` made a different choice for `order_items`: a surrogate `order_item_id` primary
key **plus** `UNIQUE (order_id, product_id)`. Both designs enforce "one line per
product per order"; the surrogate gives each line a simple one-column handle for other
tables and URLs.

---

## Part 3 — Natural vs surrogate keys

| | Natural key | Surrogate key |
|---|---|---|
| What | a real-world attribute: email, ISBN, country code, VAT number | a meaningless number or UUID generated by the database |
| Example here | `lab_country (code text PRIMARY KEY)` | `product_id bigint GENERATED … AS IDENTITY` |
| Pros | meaningful; no extra column; no lookup needed to read it | never changes; compact; uniform; no business logic in the key |
| Cons | **changes** (emails, names, even "permanent" codes); can be long or composite; may be private (tax IDs, national IDs) | an extra column; needs a `UNIQUE` on the natural key anyway to stop duplicates |

A natural key that fits well:

```sql
CREATE TABLE lab_country (code text PRIMARY KEY CHECK (code ~ '^[A-Z]{2}$'), name text NOT NULL);
INSERT INTO lab_country VALUES ('PT', 'Portugal');
```

```
CREATE TABLE
INSERT 0 1
```

```sql
INSERT INTO lab_country VALUES ('PT', 'Portugal again');
```

```
ERROR:  duplicate key value violates unique constraint "lab_country_pkey"
DETAIL:  Key (code)=(PT) already exists.
```

ISO country codes are short, stable, standard and meaningful: a good natural key.
Customer emails are **not**: people change them. If `email` were the key of
`customers`, every order and review referring to the customer would have to change
too (Day 57's `ON UPDATE CASCADE` can do it, at a price).

> **The usual design: a surrogate primary key + a `UNIQUE` constraint on the natural
> key.** That's `shopdb.customers`: `customer_id` identifies the row forever, and
> `email … UNIQUE` still stops two accounts with one email. You get stable references
> *and* no duplicates.

---

## Part 4 — `integer`, `bigint` or `uuid`?

### `uuid`

A UUID is a 128-bit identifier, written as 36 characters:

```sql
SELECT '550E8400E29B41D4A716446655440000'::uuid;
```

```
                 uuid
--------------------------------------
 550e8400-e29b-41d4-a716-446655440000
(1 row)
```

PostgreSQL stores it in 16 bytes (not 36), accepts several input spellings, and
rejects anything that isn't one (`invalid input syntax for type uuid`). PostgreSQL 16
generates random (version 4) UUIDs with `gen_random_uuid()`:

```sql
CREATE TABLE lab_uuid (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), label text);
INSERT INTO lab_uuid (label) VALUES ('a');
SELECT length(id::text) AS text_length, pg_column_size(id) AS stored_bytes, label FROM lab_uuid;
```

```
CREATE TABLE
INSERT 0 1
 text_length | stored_bytes | label
-------------+--------------+-------
          36 |           16 | a
(1 row)
```

(Each run generates a different UUID, which is why the value itself isn't shown.)

### The trade-off

| | `integer` / `bigint` identity | `uuid` (random, v4) |
|---|---|---|
| Size in the key, every foreign key and every index | 4 / 8 bytes | 16 bytes |
| Generated | by the database, in order | anywhere: app servers, phones, other databases, with no coordination |
| Insert pattern in the B-tree index | always at the right-hand end: compact, cache-friendly | random positions: page splits, a bigger index, poorer cache use |
| Guessable / leaks volume | yes: order 60 → "about 60 orders so far" | no |
| Merging data from several databases | collisions | effectively none |

The index point matters at scale. New `bigint` IDs always land in the **last** page of
the index, which stays in memory. Random UUIDs land **anywhere**, so each insert may
touch a different page, splitting pages and pulling cold ones from disk. Big systems
see this as write amplification and a bloated index (Day 74 explains B-tree pages).

**Time-ordered UUIDs** solve most of it: UUID version 7 (standardised in RFC 9562)
starts with a timestamp, so new values arrive roughly in order, like a sequence, but
can still be generated anywhere. PostgreSQL **18** added `uuidv7()`; on 16 you
generate them in the application or with an extension.

> **A reasonable default:** `bigint GENERATED ALWAYS AS IDENTITY` for internal keys.
> Choose UUIDs (preferably v7) when IDs must be created outside the database, merged
> across databases, or exposed publicly without revealing volume. Many systems use
> both: a `bigint` primary key internally and a `uuid` "public ID" column with a
> `UNIQUE` constraint for URLs and APIs.

---

## Part 5 — Keys in relational theory (DBMS theory)

Day 26 introduced keys informally. The vocabulary interviewers use:

| Term | Definition | In `customers` |
|---|---|---|
| **Superkey** | any set of columns whose values are unique for every row | `{customer_id}`, `{customer_id, email}`, `{email, city}` … |
| **Candidate key** | a *minimal* superkey: remove any column and it's no longer unique | `{customer_id}`, `{email}` |
| **Primary key** | the candidate key chosen as *the* identifier | `customer_id` |
| **Alternate key** | the other candidate keys, usually enforced with `UNIQUE` | `email` |

⚠️ **"Unique in today's data" is not "a key".**

```sql
SELECT count(DISTINCT (first_name, last_name)) AS distinct_names, count(*) AS customers FROM customers;
```

```
 distinct_names | customers
----------------+-----------
             24 |        24
(1 row)
```

Every customer has a different full name **today**, but two customers called James
Wilson are perfectly possible tomorrow. A key is a **rule about all valid data**,
decided from the business meaning (a functional dependency, Day 63), not a pattern
found in current rows. The data can only **disprove** a proposed key, never prove one.

### Finding keys in the catalog

```sql
SELECT conrelid::regclass AS table_name, conname, pg_get_constraintdef(oid)
FROM pg_constraint
WHERE contype = 'p' AND connamespace = 'public'::regnamespace AND conrelid::regclass::text NOT LIKE 'lab%'
ORDER BY 1;
```

```
 table_name  |     conname      |    pg_get_constraintdef
-------------+------------------+-----------------------------
 categories  | categories_pkey  | PRIMARY KEY (category_id)
 suppliers   | suppliers_pkey   | PRIMARY KEY (supplier_id)
 products    | products_pkey    | PRIMARY KEY (product_id)
 customers   | customers_pkey   | PRIMARY KEY (customer_id)
 employees   | employees_pkey   | PRIMARY KEY (employee_id)
 orders      | orders_pkey      | PRIMARY KEY (order_id)
 order_items | order_items_pkey | PRIMARY KEY (order_item_id)
 payments    | payments_pkey    | PRIMARY KEY (payment_id)
 reviews     | reviews_pkey     | PRIMARY KEY (review_id)
(9 rows)
```

Every `shopdb` table has an `integer` surrogate key. Tables **without** a primary key are
worth hunting for in any real database:

```sql
CREATE TABLE lab_nopk (x int);
SELECT relname FROM pg_class c
WHERE relkind = 'r' AND relnamespace = 'public'::regnamespace
  AND NOT EXISTS (SELECT 1 FROM pg_constraint p WHERE p.conrelid = c.oid AND p.contype = 'p')
ORDER BY 1;
```

```
CREATE TABLE
 relname
----------
 lab_nopk
(1 row)
```

`pg_class` lists relations (`relkind = 'r'` means ordinary table).

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | A table with no primary key | Duplicate rows; can't target one row; problems for replication | Every table gets a key |
| 2 | Two `PRIMARY KEY` clauses | `multiple primary keys … are not allowed` | One composite key, or `UNIQUE` for the others |
| 3 | A natural key that changes (email, name) | Updates cascade through every referencing table | Surrogate key + `UNIQUE` natural key |
| 4 | A surrogate key with no `UNIQUE` on the natural key | "Two" customers with one email | Always add the alternate-key `UNIQUE` |
| 5 | `integer` keys on huge tables | Run out (Day 54) | `bigint` |
| 6 | Random UUID v4 keys at high insert rates | Index bloat, page splits, poor cache hit rate | `bigint`, or time-ordered UUIDv7 |
| 7 | Exposing sequential IDs publicly | Leaks volume; invites guessing others' IDs | A separate random public ID; and **authorise** every access regardless |
| 8 | Declaring a key because the data is unique today | Fails on the first legitimate duplicate | Keys come from business rules |
| 9 | Composite key in the wrong column order | Index can't serve lookups by the second column | Lead with the column you look up by (Day 74) |

---

## Interview angles

- **Junior**: "What is a primary key?" → The column(s) that uniquely identify each
  row: unique, not null, one per table, backed by a unique index.
- **Junior**: "Primary key vs unique key?" → Both unique. A primary key also forbids
  `NULL`, there's only one, and it's the default target of foreign keys.
- **Mid**: "Natural or surrogate key?" → Usually a surrogate (stable, compact) plus a
  `UNIQUE` constraint on the natural key. Natural keys are fine when truly stable and
  standard (ISO codes).
- **Mid**: "When would you use a composite primary key?" → Link tables whose
  identity is the combination (student–course). Mention that foreign keys to it
  must then carry all its columns.
- **Senior**: "UUID or bigint for primary keys in a high-write system?" → Size (16 vs 8
  bytes in every index and foreign key), B-tree locality (random v4 inserts scatter;
  v7 is time-ordered), generation outside the DB, public exposure. A common answer is
  a `bigint` internal key and a UUIDv7 public ID.
- **Senior (theory)**: "Superkey vs candidate key vs primary key?" → Part 5's table;
  and a candidate key is minimal, derived from functional dependencies (Day 63).

### 🏢 Reported in real interviews

- **Microsoft** (reported, DataLemur): "What are the requirements for a primary key?"
  → unique, not null, one per table, ideally stable and minimal.
- **Uber, Netflix** (reported, schema-design questions): designing an entity (a trip, a
  title) starts with its key. Justify surrogate vs natural and the ID type.
- **DataStax** (reported, B+-tree question): relevant background for *why* random keys
  hurt insert performance (Day 74).


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| functional dependency | A rule that one set of columns determines another (knowing the ISBN determines the title). | — | Day 63 |
| replication | Keeping a continuously updated copy of the database on another server. | — | Day 101 |

---

## Practice

> **Available:** everything from Days 1–55, plus `PRIMARY KEY` (single and composite),
> `uuid` and `gen_random_uuid()`, and `pg_class`/`pg_constraint`/`pg_indexes` lookups.
>
> **Not available:** `FOREIGN KEY`, `ALTER TABLE`, `UPDATE`/`DELETE`.

### Section A — Drill (new concept only)

1. Create `lab_books` with a `bigint` identity primary key, a required unique `isbn`,
   and a required `title`. Show `\d`.
2. Force a duplicate primary key and a `NULL` primary key. Read both errors.
3. Try to declare two primary keys. Then build the table with a composite key instead.
4. Create `lab_currency` with the ISO code (three capital letters) as a natural primary
   key and a name. Insert one and try a duplicate.
5. Create a link table `lab_book_authors (book_id, author_id)` with a composite primary
   key. Show that the same author can be linked to two books, but not twice to one book.
6. Show the index behind `lab_book_authors`' primary key with `pg_indexes`.
7. Create a table with a `uuid` primary key defaulting to `gen_random_uuid()`. Insert a
   row and report the UUID's text length and stored size.
8. Cast `'00000000-0000-0000-0000-000000000000'` and `'12345'` to `uuid`.
9. List the primary key of every `shopdb` table from `pg_constraint`.
10. Find every table in `public` without a primary key.
11. List the columns of `lab_book_authors`' primary key from the catalog.
12. Is `{email}` a candidate key of `customers`? Is `{email, city}`? Is `{city}`?

### Section B — Combination (with Days 01–55)

13. Show that `(order_id, product_id)` is unique in `order_items` today, and say what
    enforces it.
14. Using `information_schema`, list each `shopdb` table's primary key column and its
    data type.
15. If `order_id` were a `uuid` instead of an `integer`, how many extra bytes would
    `orders`, `order_items` and `payments` store in their `order_id` columns today?
16. Estimate "orders per day" from the highest `order_id` and the trading period. Why
    is this a reason not to expose sequential IDs?
17. Which tables would have to change if `customers` used `email` as its primary key?
18. Design `lab_order_lines` two ways, (a) a surrogate key + `UNIQUE (order_id,
    line_no)` and (b) a composite primary key `(order_id, line_no)`, and test that both
    reject a duplicate line.

### Section C — Recall (Days 41, 49, 53, 55)

19. (Day 55) Why does `CHECK (qty > 0)` accept a `NULL` quantity? Show it.
20. (Day 53) What does `'abcdef'::varchar(3)` return?
21. (Day 49) Monthly captured payments for Q1 2024 with a running total (use a CTE for
    the months).
22. (Day 41) Average goods value per order, by order status, with a CTE.

### Section D — Challenge

23. Choose the primary key type for (a) an internal HR system, (b) an offline-first
    mobile app that syncs to a server, (c) a public API where IDs appear in URLs. Justify
    each.
24. Explain step by step why random UUIDv4 primary keys slow down inserts on a very large
    table, and what UUIDv7 changes.
25. `(first_name, last_name)` is unique in `customers` today. Why isn't it a candidate
    key, and what would convince you that a set of columns *is* one?

---

## Solutions

### Section A

**1.**
```sql
CREATE TABLE lab_books (
    book_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    isbn    text NOT NULL UNIQUE,
    title   text NOT NULL
);
```

```
CREATE TABLE
```

`\d lab_books` lists `lab_books_pkey` (PRIMARY KEY) and `lab_books_isbn_key` (UNIQUE):
a surrogate key plus the natural key as an alternate key.

**2.**
```sql
INSERT INTO lab_books (isbn, title) VALUES ('978-1', 'Designing Data-Intensive Applications');
INSERT INTO lab_books (book_id, isbn, title) OVERRIDING SYSTEM VALUE VALUES (1, '978-2', 'Duplicate id');
```

```
INSERT 0 1
ERROR:  duplicate key value violates unique constraint "lab_books_pkey"
DETAIL:  Key (book_id)=(1) already exists.
```

```sql
INSERT INTO lab_books (book_id, isbn, title) OVERRIDING SYSTEM VALUE VALUES (NULL, '978-3', 'No id');
```

```
ERROR:  null value in column "book_id" of relation "lab_books" violates not-null constraint
DETAIL:  Failing row contains (null, 978-3, No id).
```

**3.** `ERROR:  multiple primary keys for table … are not allowed`. Composite instead:
```sql
CREATE TABLE lab_pair (a int, b int, PRIMARY KEY (a, b));
```

```
CREATE TABLE
```

**4.**
```sql
CREATE TABLE lab_currency (code text PRIMARY KEY CHECK (code ~ '^[A-Z]{3}$'), name text NOT NULL);
INSERT INTO lab_currency VALUES ('EUR', 'Euro');
```

```
CREATE TABLE
INSERT 0 1
```

```sql
INSERT INTO lab_currency VALUES ('EUR', 'Euro (again)');
```

```
ERROR:  duplicate key value violates unique constraint "lab_currency_pkey"
DETAIL:  Key (code)=(EUR) already exists.
```

**5.**
```sql
CREATE TABLE lab_book_authors (book_id bigint, author_id bigint, PRIMARY KEY (book_id, author_id));
INSERT INTO lab_book_authors VALUES (1, 7);
INSERT INTO lab_book_authors VALUES (2, 7);
```

```
CREATE TABLE
INSERT 0 1
INSERT 0 1
```

```sql
INSERT INTO lab_book_authors VALUES (1, 7);
```

```
ERROR:  duplicate key value violates unique constraint "lab_book_authors_pkey"
DETAIL:  Key (book_id, author_id)=(1, 7) already exists.
```

**6.**
```sql
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'lab_book_authors';
```

```
       indexname       |                                               indexdef
-----------------------+-------------------------------------------------------------------------------------------------------
 lab_book_authors_pkey | CREATE UNIQUE INDEX lab_book_authors_pkey ON public.lab_book_authors USING btree (book_id, author_id)
(1 row)
```

**7.** Part 4's `lab_uuid` → 36 characters as text, 16 bytes stored.

**8.**
```sql
SELECT '00000000-0000-0000-0000-000000000000'::uuid AS nil_uuid;
```

```
               nil_uuid
--------------------------------------
 00000000-0000-0000-0000-000000000000
(1 row)
```

```sql
SELECT '12345'::uuid;
```

```
ERROR:  invalid input syntax for type uuid: "12345"
LINE 1: SELECT '12345'::uuid;
               ^
```

The all-zero value is the valid "nil UUID".

**9.** Part 5's `pg_constraint` query → 9 rows, all `integer` surrogate keys.

**10.** Part 5's `pg_class` query. Your list will include any `lab_` tables without a
key that you haven't dropped yet.

**11.**
```sql
SELECT kcu.column_name, kcu.ordinal_position
FROM information_schema.table_constraints tc
JOIN information_schema.key_column_usage kcu
  ON kcu.constraint_name = tc.constraint_name AND kcu.table_schema = tc.table_schema
WHERE tc.table_name = 'lab_book_authors' AND tc.constraint_type = 'PRIMARY KEY'
ORDER BY kcu.ordinal_position;
```

```
 column_name | ordinal_position
-------------+------------------
 book_id     |                1
 author_id   |                2
(2 rows)
```

`key_column_usage` has one row per column of each key, and `ordinal_position` is the
column's position **within the key**: the order that matters for the index (Part 2).

**12.** `{email}`: yes. It's `UNIQUE NOT NULL` and minimal (a single column), so it's a
candidate key (an alternate key, since `customer_id` is primary). `{email, city}`: a
**superkey** but not a candidate key, because it isn't minimal (drop `city` and it's
still unique). `{city}`: not a key; two customers live in Berlin.

### Section B

**13.**
```sql
SELECT count(DISTINCT (order_id, product_id)) AS distinct_pairs, count(*) AS lines FROM order_items;
```

```
 distinct_pairs | lines
----------------+-------
            105 |   105
(1 row)
```

Unique, and enforced by the constraint `order_items_order_id_product_id_key` (see `\d
order_items`), not just true by accident.

**14.**
```sql
SELECT tc.table_name, kcu.column_name, c.data_type
FROM information_schema.table_constraints tc
JOIN information_schema.key_column_usage kcu
  ON kcu.constraint_name = tc.constraint_name AND kcu.table_schema = tc.table_schema
JOIN information_schema.columns c
  ON c.table_schema = tc.table_schema AND c.table_name = tc.table_name AND c.column_name = kcu.column_name
WHERE tc.table_schema = 'public' AND tc.constraint_type = 'PRIMARY KEY' AND tc.table_name NOT LIKE 'lab\_%'
ORDER BY tc.table_name;
```

```
 table_name  |  column_name  | data_type
-------------+---------------+-----------
 categories  | category_id   | integer
 customers   | customer_id   | integer
 employees   | employee_id   | integer
 order_items | order_item_id | integer
 orders      | order_id      | integer
 payments    | payment_id    | integer
 products    | product_id    | integer
 reviews     | review_id     | integer
 suppliers   | supplier_id   | integer
(9 rows)
```

**15.**
```sql
SELECT (SELECT count(*) FROM orders) AS orders_rows, (SELECT count(*) FROM order_items) AS item_rows,
       (SELECT count(*) FROM payments) AS payment_rows,
       ((SELECT count(*) FROM orders) + (SELECT count(*) FROM order_items) + (SELECT count(*) FROM payments)) * 12 AS extra_bytes_if_uuid;
```

```
 orders_rows | item_rows | payment_rows | extra_bytes_if_uuid
-------------+-----------+--------------+---------------------
          60 |       105 |           56 |                2652
(1 row)
```

221 values × 12 extra bytes (16 for `uuid` − 4 for `integer`) ≈ 2.6 KB: nothing here. At
100 million orders with the same ratios, it's roughly 368 million values × 12 bytes ≈
4.4 GB more in the tables alone, before counting the indexes on those columns.

**16.**
```sql
SELECT max(order_id) AS highest_id, max(order_date) - min(order_date) AS days_trading,
       round(max(order_id)::numeric / (max(order_date) - min(order_date)), 3) AS ids_per_day FROM orders;
```

```
 highest_id | days_trading | ids_per_day
------------+--------------+-------------
         60 |          546 |       0.110
(1 row)
```

Anyone who sees two of their own order numbers a month apart can estimate your sales
volume the same way (the "German tank problem" from WWII statistics). Competitors
scrape this. Sequential IDs in URLs also invite people to try the next number, so every
access must be **authorised**, whatever the ID looks like.

**17.**
```sql
SELECT conrelid::regclass AS referencing_table, conname
FROM pg_constraint WHERE contype = 'f' AND confrelid = 'customers'::regclass ORDER BY 1;
```

```
 referencing_table |         conname
-------------------+--------------------------
 orders            | orders_customer_id_fkey
 reviews           | reviews_customer_id_fkey
(2 rows)
```

`orders` and `reviews` would store the email instead of `customer_id`, and every email
change would have to update their rows too. (`confrelid` is the *referenced* table of
a foreign key: Day 57.)

**18.**
```sql
CREATE TABLE lab_lines_a (line_pk bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, order_id int NOT NULL,
                          line_no int NOT NULL, UNIQUE (order_id, line_no));
CREATE TABLE lab_lines_b (order_id int, line_no int, PRIMARY KEY (order_id, line_no));
INSERT INTO lab_lines_a (order_id, line_no) VALUES (1, 1);
INSERT INTO lab_lines_b VALUES (1, 1);
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 1
INSERT 0 1
```

```sql
INSERT INTO lab_lines_a (order_id, line_no) VALUES (1, 1);
```

```
ERROR:  duplicate key value violates unique constraint "lab_lines_a_order_id_line_no_key"
DETAIL:  Key (order_id, line_no)=(1, 1) already exists.
```

```sql
INSERT INTO lab_lines_b VALUES (1, 1);
```

```
ERROR:  duplicate key value violates unique constraint "lab_lines_b_pkey"
DETAIL:  Key (order_id, line_no)=(1, 1) already exists.
```

Same rule, two shapes. (a) gives other tables a one-column target and costs one extra
column and index; (b) is leaner, but anything referencing a line must carry both columns.

**Clean up:**
```sql
DROP TABLE lab_products, lab_enrolment, lab_country, lab_uuid, lab_nopk, lab_books, lab_pair,
           lab_currency, lab_book_authors, lab_lines_a, lab_lines_b;
```

```
DROP TABLE
```

### Section C

**19.**
```sql
CREATE TABLE lab_qty (qty int CHECK (qty > 0));
INSERT INTO lab_qty VALUES (NULL);
DROP TABLE lab_qty;
```

```
CREATE TABLE
INSERT 0 1
DROP TABLE
```

`NULL > 0` is unknown, and a `CHECK` only rejects **false** (Day 55).

**20.**
```sql
SELECT 'abcdef'::varchar(3) AS cast_value;
```

```
 cast_value
------------
 abc
(1 row)
```

An explicit cast truncates silently (Day 53).

**21.**
```sql
WITH m AS (
    SELECT date_trunc('month', paid_at AT TIME ZONE 'UTC')::date AS month, sum(amount) AS captured
    FROM payments WHERE status = 'captured' AND paid_at < '2024-04-01'
    GROUP BY 1
)
SELECT month, round(captured, 2) AS captured,
       round(sum(captured) OVER (ORDER BY month ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW), 2) AS running
FROM m ORDER BY month;
```

```
   month    | captured | running
------------+----------+---------
 2024-01-01 |  2133.44 | 2133.44
 2024-02-01 |  2585.92 | 4719.36
 2024-03-01 |  3993.49 | 8712.85
(3 rows)
```

**22.**
```sql
WITH og AS (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods FROM order_items GROUP BY order_id)
SELECT o.status, count(*) AS orders, round(avg(og.goods), 2) AS avg_goods
FROM orders o JOIN og ON og.order_id = o.order_id
GROUP BY o.status ORDER BY avg_goods DESC;
```

```
  status   | orders | avg_goods
-----------+--------+-----------
 shipped   |      3 |    928.67
 cancelled |      3 |    682.33
 paid      |      2 |    649.00
 delivered |     47 |    622.08
 returned  |      2 |    349.00
 pending   |      3 |    139.66
(6 rows)
```

### Section D

**23.** (a) Internal HR system: `bigint` identity. It's simple and compact, IDs aren't
exposed publicly, and there's one database. (b) Offline-first mobile app: UUIDs
(preferably v7). Rows are created on devices without a connection and must merge
without collisions. (c) Public API with IDs in URLs: an internal `bigint` key plus a
random or v7 **public** UUID column with a `UNIQUE` constraint, so you don't leak
volume or invite enumeration, while joins stay on compact keys. (Authorisation checks
are still required either way.)

**24.** A B-tree index keeps keys in sorted order across pages. Random v4 UUIDs sort
randomly, so consecutive inserts go into **random pages** throughout the index. On a
large table most of those pages aren't in memory, so inserts read pages from disk,
**split** full pages (leaving them half empty, so the index grows bigger than
necessary), and write more WAL. Sequential keys always go into the **rightmost** page,
which stays hot in memory and fills completely. UUIDv7 puts a timestamp first, so new
values sort near the end like a sequence: close to `bigint`'s insert behaviour, while
keeping UUIDs' ability to be generated anywhere.

**25.** A candidate key must be unique for **every valid** state of the data, not just
today's rows. Nothing about customers prevents two people from sharing a name, so the
next legitimate James Wilson would violate it. What would convince you: a **business
rule** (a functional dependency) that the attributes determine the row. For example, a
tax authority guarantees VAT numbers are unique per company, or the business defines
emails as one account each. Data can disprove a key (find a duplicate); only the
domain's rules can establish one (Day 63).

---

## Day 56 Checklist

- [ ] I can declare single-column and composite primary keys and read their errors
- [ ] I know a primary key = `UNIQUE` + `NOT NULL` + one per table, backed by a `_pkey` index
- [ ] **I default to a surrogate key plus a `UNIQUE` natural key, and can say when a natural key is fine**
- [ ] I can compare `bigint` and `uuid` keys on size, index locality, generation and exposure
- [ ] I know UUIDv7 is time-ordered and `uuidv7()` arrived in PostgreSQL 18
- [ ] I can define superkey, candidate key, primary key and alternate key
- [ ] I know data can disprove a key but only business rules establish one
- [ ] I can find primary keys, and tables without one, in the catalog

---

## What's next

**Day 57 — Foreign keys.** A primary key makes a row identifiable; a **foreign key**
makes other rows **point at it safely**. Tomorrow: `REFERENCES`, what happens to orders
when a customer is deleted (`ON DELETE` actions), `ON UPDATE`, deferrable constraints,
and orphan prevention. You'll also write your first single-row `UPDATE` and `DELETE`.
