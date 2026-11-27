# Day 71 — UUIDs, Generated Columns, `bytea`, Network Types and `hstore`

> **Phase** 8 · Advanced Data Types
> **Level** Intermediate
> **Time** 120–150 minutes
> **Prerequisites** Days 01–70 (especially Day 54: identity; Day 67: full-text search; Day 68: JSON)
> **New concepts** the `uuid` type, input forms, size · `gen_random_uuid()` (version 4) · UUID versions and why random UUIDs hurt B-tree primary keys · time-ordered UUIDv7 (RFC 9562; `uuidv7()` in PostgreSQL 18) · identity vs UUID keys · generated columns: `GENERATED ALWAYS AS (…) STORED`, their rules (immutable, same row, no generated-on-generated, can't be written), `DEFAULT` in `INSERT`, adding one rewrites the table · a stored `tsvector` and promoted JSON fields · `bytea`: hex output, `encode`/`decode`, `convert_to`/`convert_from`, `md5`/`sha256` · `inet`, `cidr`, `macaddr`: containment `<<`, `host`, `network`, `masklen` · `hstore` (and why `jsonb` replaced it)

---

## Why this matters

Phase 8 ends with the types and features you'll meet in almost every production schema:

- **UUIDs** as identifiers: in URLs, in distributed systems that create IDs without asking the
  database, when merging data from several sources. And a performance trap when used naively as
  primary keys.
- **Generated columns**, which keep a derived value (a total, a search vector, a field pulled out
  of JSON) **always** correct, without application code or triggers. They fix Day 64's drift
  problem for values computed from the same row.
- **`bytea`** for binary data and hashes, **network types** for IP addresses and subnets, and
  **`hstore`**, the key-value type you'll find in older schemas.

---

## Part 1 — UUIDs

A **UUID** (universally unique identifier) is a 128-bit value, written as 32 hex digits in
groups 8-4-4-4-12. PostgreSQL has a native `uuid` type:

```sql
SELECT 'A0EEBC99-9C0B-4EF8-BB6D-6BB9BD380A11'::uuid AS upper_case_input,
       'a0eebc999c0b4ef8bb6d6bb9bd380a11'::uuid     AS no_hyphens,
       '{a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11}'::uuid AS with_braces;
```

```
           upper_case_input           |              no_hyphens              |             with_braces
--------------------------------------+--------------------------------------+--------------------------------------
 a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11 | a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11 | a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11
(1 row)
```

Every accepted spelling is stored as the same 16 bytes and printed in the standard lowercase
form. Invalid input is rejected:

```sql
SELECT 'not-a-uuid'::uuid;
```

```
ERROR:  invalid input syntax for type uuid: "not-a-uuid"
LINE 1: SELECT 'not-a-uuid'::uuid;
               ^
```

Store UUIDs as `uuid`, never as `text`: 16 bytes instead of 36+, validated on input, and
compared quickly.

```sql
SELECT pg_column_size('a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11'::uuid) AS uuid_bytes,
       pg_column_size('a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11'::text) AS text_bytes,
       pg_column_size(1::bigint) AS bigint_bytes;
```

```
 uuid_bytes | text_bytes | bigint_bytes
------------+------------+--------------
         16 |         40 |            8
(1 row)
```

### Generating UUIDs

`gen_random_uuid()` (built in since PostgreSQL 13) returns a random **version 4** UUID. Its
output is different every time, so the query below checks properties rather than printing it:

```sql
CREATE TABLE lab_api_keys (
    key_id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    owner  text NOT NULL
);
INSERT INTO lab_api_keys (owner) VALUES ('ana'), ('ben');
SELECT owner, key_id IS NOT NULL AS has_key, substring(key_id::text FROM 15 FOR 1) AS version_digit
FROM   lab_api_keys ORDER BY owner;
DROP TABLE lab_api_keys;
```

```
CREATE TABLE
INSERT 0 2
 owner | has_key | version_digit
-------+---------+---------------
 ana   | t       | 4
 ben   | t       | 4
(2 rows)

DROP TABLE
```

The 13th hex digit (position 15 in the text, after two hyphens) is the **version**: 4 means
random. With 122 random bits, collisions are not a practical concern.

### Why random UUIDs make poor primary keys at scale

A primary key has a B-tree index (Day 74), which keeps keys **sorted**. Identity values arrive
in order, so every new row goes at the right-hand end of the index: the same few pages are hot
in memory. Random UUIDs land **anywhere** in the sorted order, so on a large table:

- each insert touches a random index page, which may not be in memory (more disk reads);
- pages split in the middle and end up half-empty (a bigger index);
- more pages are written per insert (more write-ahead log, Day 100);
- every foreign key and secondary index that stores the key is twice the size of a `bigint`.

**UUIDv7** (standardized in RFC 9562, 2024) fixes the ordering: its first 48 bits are a
millisecond **timestamp**, followed by random bits, so values generated later sort later. The
RFC's own example:

```sql
SELECT u AS uuidv7,
       substring(u::text FROM 15 FOR 1) AS version_digit,
       to_timestamp(('x' || replace(left(u::text, 13), '-', ''))::bit(48)::bigint / 1000.0) AS embedded_time
FROM  (SELECT '017f22e2-79b0-7cc3-98c4-dc0c0c07398f'::uuid AS u) t;
```

```
                uuidv7                | version_digit |     embedded_time
--------------------------------------+---------------+------------------------
 017f22e2-79b0-7cc3-98c4-dc0c0c07398f | 7             | 2022-02-22 19:22:22+00
(1 row)
```

(The expression reads the first 12 hex digits as a 48-bit number of milliseconds since 1970;
the `bit(48)` cast is just a way to convert hex to a number.) PostgreSQL 18 adds `uuidv7()` to
generate them; on 16, generate v7 in the application, or with an extension. PostgreSQL 17 adds
`uuid_extract_timestamp()` and `uuid_extract_version()`.

| Key type | Pros | Cons |
|---|---|---|
| `bigint` identity | 8 bytes, ordered, fast, readable | reveals row counts and order (`/orders/1042`); needs the database to assign it |
| `uuid` v4 (random) | generated anywhere, unguessable, safe to merge | 16 bytes, random index inserts, unreadable |
| `uuid` v7 (time-ordered) | generated anywhere, index-friendly | 16 bytes, leaks creation time, unreadable |

A common design: a `bigint` identity as the internal primary key, plus a unique `uuid` column
used in URLs and APIs.

---

## Part 2 — Generated columns

A **generated column** is computed from other columns of the **same row**, automatically, on
every insert and update. PostgreSQL 16 supports **stored** generated columns (computed when the
row is written, stored like a normal column):

```sql
CREATE TABLE lab_lines (
    line_id    integer PRIMARY KEY,
    unit_price numeric(10,2) NOT NULL,
    quantity   integer NOT NULL,
    discount   numeric(4,3) NOT NULL DEFAULT 0,
    line_total numeric(12,2) GENERATED ALWAYS AS (round(unit_price * quantity * (1 - discount), 2)) STORED
);
INSERT INTO lab_lines (line_id, unit_price, quantity, discount) VALUES (1, 129.99, 1, 0.1), (2, 9.99, 3, 0)
RETURNING *;
```

```
CREATE TABLE
 line_id | unit_price | quantity | discount | line_total
---------+------------+----------+----------+------------
       1 |     129.99 |        1 |    0.100 |     116.99
       2 |       9.99 |        3 |    0.000 |      29.97
(2 rows)

INSERT 0 2
```

```sql
UPDATE lab_lines SET quantity = 5 WHERE line_id = 2 RETURNING line_id, quantity, line_total;
```

```
 line_id | quantity | line_total
---------+----------+------------
       2 |        5 |      49.95
(1 row)

UPDATE 1
```

The total followed the change: a denormalized value (Day 64) that **can't drift**, because the
database recomputes it. It can't be written directly:

```sql
INSERT INTO lab_lines (line_id, unit_price, quantity, line_total) VALUES (3, 1, 1, 999);
```

```
ERROR:  cannot insert a non-DEFAULT value into column "line_total"
DETAIL:  Column "line_total" is a generated column.
```

```sql
UPDATE lab_lines SET line_total = 0;
```

```
ERROR:  column "line_total" can only be updated to DEFAULT
DETAIL:  Column "line_total" is a generated column.
```

In an `INSERT` that lists every column, write `DEFAULT` for it:

```sql
INSERT INTO lab_lines VALUES (3, 5.00, 2, 0, DEFAULT) RETURNING line_total;
```

```
 line_total
------------
      10.00
(1 row)

INSERT 0 1
```

### The rules

The docs: *"The generation expression can only use immutable functions and cannot use
subqueries or reference anything other than the current row in any way"*, and *"A generation
expression cannot reference another generated column."*

```sql
CREATE TABLE lab_bad1 (created timestamptz, created_day date GENERATED ALWAYS AS (created::date) STORED);
```

```
ERROR:  generation expression is not immutable
```

Converting a `timestamptz` to a `date` depends on the session's **time zone** (Day 15), so the
same row could produce different dates: not immutable. Use an explicit zone, which makes it
deterministic:

```sql
CREATE TABLE lab_ok1 (created timestamptz, created_day_utc date GENERATED ALWAYS AS ((created AT TIME ZONE 'UTC')::date) STORED);
INSERT INTO lab_ok1 (created) VALUES ('2025-03-10 23:30-05');
SELECT created_day_utc FROM lab_ok1;
DROP TABLE lab_ok1;
```

```
CREATE TABLE
INSERT 0 1
 created_day_utc
-----------------
 2025-03-11
(1 row)

DROP TABLE
```

23:30 in UTC−5 is 04:30 the next day in UTC. More refusals:

```sql
CREATE TABLE lab_bad2 (a integer, b integer GENERATED ALWAYS AS (a + 1) STORED, c integer GENERATED ALWAYS AS (b + 1) STORED);
```

```
ERROR:  cannot use generated column "b" in column generation expression
LINE 1: ...AS (a + 1) STORED, c integer GENERATED ALWAYS AS (b + 1) STO...
                                                             ^
DETAIL:  A generated column cannot reference another generated column.
```

```sql
CREATE TABLE lab_bad3 (a integer, inserted_at timestamptz GENERATED ALWAYS AS (now()) STORED);
```

```
ERROR:  generation expression is not immutable
```

```sql
CREATE TABLE lab_bad4 (a integer, b integer GENERATED ALWAYS AS (a * 2));
```

```
ERROR:  syntax error at or near ")"
LINE 1: ...lab_bad4 (a integer, b integer GENERATED ALWAYS AS (a * 2));
                                                                     ^
```

- No generated column built on another (repeat the expression instead).
- No `now()`, `random()` or other non-immutable functions: for "when was this inserted", use a
  `DEFAULT now()` (Day 54).
- In PostgreSQL 16 `STORED` is required. PostgreSQL 18 adds **virtual** generated columns,
  computed on read, and makes them the default.

### Adding one to an existing table

```sql
CREATE TABLE lab_gen_files (step text, filenode oid);
INSERT INTO lab_gen_files VALUES ('before', pg_relation_filenode('lab_lines'));
ALTER TABLE lab_lines ADD COLUMN is_big_line boolean GENERATED ALWAYS AS (unit_price * quantity >= 50) STORED;
INSERT INTO lab_gen_files VALUES ('after', pg_relation_filenode('lab_lines'));
SELECT count(DISTINCT filenode) AS files FROM lab_gen_files;
SELECT line_id, line_total, is_big_line FROM lab_lines ORDER BY line_id;
DROP TABLE lab_gen_files;
```

```
CREATE TABLE
INSERT 0 1
ALTER TABLE
INSERT 0 1
 files
-------
     2
(1 row)

 line_id | line_total | is_big_line
---------+------------+-------------
       1 |     116.99 | t
       2 |      49.95 | f
       3 |      10.00 | f
(3 rows)

DROP TABLE
```

Two files: a stored generated column is computed for every existing row, so adding one
**rewrites the table** under an exclusive lock (Day 62). On a big table, plan it like any
rewrite.

```sql
SELECT column_name, is_generated, generation_expression
FROM   information_schema.columns WHERE table_name = 'lab_lines' ORDER BY ordinal_position;
DROP TABLE lab_lines;
```

```
 column_name | is_generated |                           generation_expression
-------------+--------------+----------------------------------------------------------------------------
 line_id     | NEVER        | ␀
 unit_price  | NEVER        | ␀
 quantity    | NEVER        | ␀
 discount    | NEVER        | ␀
 line_total  | ALWAYS       | round(((unit_price * (quantity)::numeric) * ((1)::numeric - discount)), 2)
 is_big_line | ALWAYS       | ((unit_price * (quantity)::numeric) >= (50)::numeric)
(6 rows)

DROP TABLE
```

### Day 67's stored search vector, and Day 68's promoted JSON field

```sql
CREATE TABLE lab_search (
    review_id     integer PRIMARY KEY,
    title         text,
    body          text,
    search_vector tsvector GENERATED ALWAYS AS (
        setweight(to_tsvector('english', coalesce(title, '')), 'A') ||
        setweight(to_tsvector('english', coalesce(body, '')), 'B')) STORED
);
INSERT INTO lab_search (review_id, title, body) SELECT review_id, title, body FROM reviews;
SELECT review_id, title, round(ts_rank(search_vector, q)::numeric, 4) AS rank
FROM   lab_search, websearch_to_tsquery('english', 'battery') AS q
WHERE  search_vector @@ q ORDER BY rank DESC, review_id;
DROP TABLE lab_search;
```

```
CREATE TABLE
INSERT 0 36
 review_id |          title           |  rank
-----------+--------------------------+--------
         3 | Best laptop I have owned | 0.2432
        11 | Great phone              | 0.2432
        16 | Good mouse               | 0.2432
(3 rows)

DROP TABLE
```

The query no longer repeats the long expression, and a GIN index (Day 79) would go on
`search_vector`. `to_tsvector` with an explicit configuration is immutable, so it's allowed.

```sql
CREATE TABLE lab_events (
    event_id integer PRIMARY KEY,
    payload  jsonb NOT NULL,
    type     text GENERATED ALWAYS AS (payload ->> 'type') STORED,
    order_id integer GENERATED ALWAYS AS ((payload ->> 'order_id')::integer) STORED
);
INSERT INTO lab_events (event_id, payload) VALUES
    (1, '{"type": "payment.succeeded", "order_id": 1}'),
    (2, '{"type": "refund.created", "order_id": 8}');
SELECT event_id, type, order_id FROM lab_events ORDER BY event_id;
```

```
CREATE TABLE
INSERT 0 2
 event_id |       type        | order_id
----------+-------------------+----------
        1 | payment.succeeded |        1
        2 | refund.created    |        8
(2 rows)
```

The JSON stays the source of truth; `type` and `order_id` are typed, always in sync, and can be
indexed and joined. A payload whose `order_id` isn't a number fails at insert, which is a
validation bonus:

```sql
INSERT INTO lab_events (event_id, payload) VALUES (3, '{"type": "ping", "order_id": "abc"}');
```

```
ERROR:  invalid input syntax for type integer: "abc"
```

```sql
DROP TABLE lab_events;
```

```
DROP TABLE
```

---

## Part 3 — Binary data: `bytea`

`bytea` holds raw bytes: file contents, hashes, encrypted values, keys. psql prints it in
**hex** (`\x` + two hex digits per byte):

```sql
SHOW bytea_output;
SELECT 'Hello'::bytea AS bytes, length('Hello'::bytea) AS byte_count,
       convert_from('\x48656c6c6f'::bytea, 'UTF8') AS as_text;
```

```
 bytea_output
--------------
 hex
(1 row)

    bytes     | byte_count | as_text
--------------+------------+---------
 \x48656c6c6f |          5 | Hello
(1 row)
```

`encode` and `decode` translate between bytes and text representations:

```sql
SELECT encode('Hello'::bytea, 'base64') AS base64, encode('Hello'::bytea, 'hex') AS hex,
       decode('SGVsbG8=', 'base64') AS from_base64;
```

```
  base64  |    hex     | from_base64
----------+------------+--------------
 SGVsbG8= | 48656c6c6f | \x48656c6c6f
(1 row)
```

Hash functions return digests, useful for change detection and deduplication (not for
passwords, which need a slow, salted algorithm such as those in `pgcrypto`, Day 103):

```sql
SELECT md5('Hello') AS md5_text, sha256('Hello'::bytea) AS sha256_bytes;
```

```
             md5_text             |                            sha256_bytes
----------------------------------+--------------------------------------------------------------------
 8b1a9953c4611296a827abf8c47804d7 | \x185f8db32271fe25f561a6fc938b2e264306ec304eda518007d1764826381969
(1 row)
```

| Store in `bytea` | Store elsewhere |
|---|---|
| hashes, small encrypted values, thumbnails, signatures | large files (images, PDFs, videos): in object storage (S3 and similar), with the URL and metadata in the database |

Big `bytea` values bloat backups and replication, and are read in full each time.

---

## Part 4 — Network types

```sql
SELECT '192.168.1.10'::inet AS host_address,
       '192.168.1.0/24'::cidr AS network,
       '192.168.1.10'::inet << '192.168.1.0/24'::cidr AS in_subnet,
       host('10.0.0.5/8'::inet) AS host_part, masklen('10.0.0.5/8'::inet) AS prefix_length,
       network('10.0.0.5/8'::inet) AS its_network, family('2001:db8::1'::inet) AS ip_version;
```

```
 host_address |    network     | in_subnet | host_part | prefix_length | its_network | ip_version
--------------+----------------+-----------+-----------+---------------+-------------+------------
 192.168.1.10 | 192.168.1.0/24 | t         | 10.0.0.5  |             8 | 10.0.0.0/8  |          6
(1 row)
```

- `inet`: a host address, optionally with a netmask; IPv4 and IPv6.
- `cidr`: a **network**; host bits must be zero.
- `<<` "is contained in", `>>` contains, plus `host`, `network`, `masklen`, `family`.

```sql
SELECT '192.168.1.10/24'::cidr;
```

```
ERROR:  invalid cidr value: "192.168.1.10/24"
LINE 1: SELECT '192.168.1.10/24'::cidr;
               ^
DETAIL:  Value has bits set to right of mask.
```

```sql
SELECT '999.1.1.1'::inet;
```

```
ERROR:  invalid input syntax for type inet: "999.1.1.1"
LINE 1: SELECT '999.1.1.1'::inet;
               ^
```

Validated on input, compact, and correctly ordered (as text, `'10.0.0.9' > '10.0.0.10'`). Use
them for access logs, allow-lists ("is this client in an allowed subnet?") and rate limiting.
`macaddr` stores hardware addresses.

---

## Part 5 — `hstore`

`hstore` is an extension (Day 103) storing a set of text keys and text values in one column.
It predates `jsonb`:

```sql
CREATE EXTENSION hstore;
SELECT 'color=>red, size=>"X L"'::hstore AS h,
       ('color=>red, size=>"X L"'::hstore) -> 'size' AS size,
       'a=>1, b=>2'::hstore ? 'a' AS has_a,
       'a=>1, b=>2'::hstore @> 'a=>1' AS contains,
       hstore_to_jsonb('a=>1, b=>NULL') AS as_jsonb;
DROP EXTENSION hstore;
```

```
CREATE EXTENSION
               h               | size | has_a | contains |       as_jsonb
-------------------------------+------+-------+----------+-----------------------
 "size"=>"X L", "color"=>"red" | X L  | t     | t        | {"a": "1", "b": null}
(1 row)

DROP EXTENSION
```

Every value is **text** (`"1"`, not `1`), there's no nesting, and no arrays. `jsonb` does
everything `hstore` does and more, so new designs use `jsonb`; you'll meet `hstore` in older
schemas, and `hstore_to_jsonb` helps migrate them.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | UUIDs stored as `text` | 2–3× the space, no validation | `uuid` |
| 2 | Random UUID primary keys on huge tables | Random index inserts, bigger indexes and WAL | `bigint` identity, or UUIDv7 |
| 3 | UUIDv7 in URLs | Reveals creation time | v4 for public identifiers if that matters |
| 4 | A generated column using `timestamptz::date`, `now()`, `random()` | *not immutable* error | Explicit `AT TIME ZONE`; `DEFAULT now()` for timestamps |
| 5 | A generated column on a generated column | Error | Repeat the expression |
| 6 | Writing to a generated column | Error | Omit it, or `DEFAULT` |
| 7 | Adding a stored generated column to a big table | Full rewrite under lock | Plan as a rewrite (Day 62) |
| 8 | `md5`/`sha256` for passwords | Fast hashes are brute-forced | `pgcrypto`'s `crypt` with bcrypt, or the application's password library |
| 9 | Large files in `bytea` | Huge backups, slow replication | Object storage + a URL column |
| 10 | IPs as text | No validation, wrong ordering, no subnet tests | `inet` / `cidr` |

---

## Interview angles

- **Junior**: "UUID or auto-increment for primary keys?" → Trade-offs: size, ordering,
  generation without the database, information leakage.
- **Mid**: "Why are random UUIDs slow as primary keys?" → B-tree locality: random inserts touch
  random pages, cause splits and cache misses; UUIDv7 restores order.
- **Mid**: "How do you keep a derived column in sync?" → A generated column if it depends only on
  the same row; otherwise a trigger or the application in the same transaction (Days 82, 94).
- **Senior**: "Design public IDs for an API." → Internal `bigint` key + external `uuid` (v4 if
  creation time must stay private, v7 for index locality), never sequential integers in URLs if
  enumeration matters.
- **Senior**: "Generated column, view, or trigger?" → Generated: same-row, immutable, always
  correct, stored. View (Day 89): computed at read, no storage. Trigger (Day 94): anything,
  including other tables, but code you must maintain.

### 🏢 Reported in real interviews

- **Shopify, Buildkite, Stripe** (reported; several have published posts on their ID schemes):
  "UUIDs vs integers for primary keys, and the performance impact". Part 1.
- **Cloudflare, Akamai** (reported, infrastructure): "store IP ranges and check whether an address
  is in an allowed range". Part 4.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| transaction | A group of statements that succeed or fail as one unit — all of them happen, or none do. | — | Day 82 |
| lock | A marker a session places on a row or table so that others can't change it at the same moment. | — | Day 86 |
| replication | Keeping a continuously updated copy of the database on another server. | — | Day 101 |
| view | A saved query you can select from like a table. | — | Day 89 |
| trigger | Code the database runs automatically when rows are inserted, updated or deleted. | — | Day 94 |
| WAL | The write-ahead log: every change is recorded here first, so the database can recover after a crash. | — | Day 100 |
| GIN / GiST index | Index types for "contains"/"overlaps" searches: GIN for `tsvector`, `jsonb`, arrays; GiST for ranges and network types. | — | Day 79 |
| `pgcrypto` | An extension with cryptographic functions, including slow salted password hashing (`crypt`, `gen_salt`). | — | Day 103 |
| extension | An add-on module installed into a database (`CREATE EXTENSION`), such as `hstore`. | `SELECT name FROM pg_available_extensions WHERE name = 'hstore';` | Day 103 |

---

## Practice

> **Available:** everything from Days 1–70, plus `uuid`, `gen_random_uuid`, generated columns,
> `bytea`, `inet`/`cidr`/`macaddr`, `hstore`.
>
> **Not available:** `CREATE INDEX`, triggers, views.
>
> Never print `gen_random_uuid()` values in answers you want to compare: they change every run.

### Section A — Drill (new concept only)

1. Cast `'7C9E6679-7425-40DE-944B-E07FC1F90AE7'` to `uuid` and show it's equal to the lowercase
   form.
2. Show the byte sizes of a `uuid` and of the same UUID as `text`.
3. Create a table with a `uuid` primary key defaulting to `gen_random_uuid()`, insert 3 rows,
   and show that the IDs are distinct and version 4 (without printing them).
4. Add a generated column `full_name` (first + ' ' + last) to a lab copy of `employees`.
5. Try to update that generated column. Read the error.
6. Create a generated column for the **year** of `customers.signup_date`. Is
   `extract(year FROM date)` immutable?
7. Why does `GENERATED ALWAYS AS (created_at::date)` fail for a `timestamptz` column? Fix it.
8. Encode `'PostgreSQL'` as base64 and decode it back to text.
9. SHA-256 of `'abc'`, as hex text.
10. Is `10.1.2.3` in `10.0.0.0/8`? In `10.1.0.0/16`? In `192.168.0.0/16`?
11. Show the network and host parts of `172.16.5.4/12`.
12. Create an `hstore` with two keys and convert it to `jsonb`.

### Section B — Combination (with Days 01–70)

13. A lab copy of `order_items` with a generated `line_total`. Check that the sum of the
    generated totals equals the sum computed directly from `order_items`, both rounded to cents.
14. A lab copy of `products` with a generated `margin_pct` (`(price - cost) / price`, `NULL`-safe).
    Top 5 by margin.
15. A lab table of login attempts `(ip inet, at timestamptz)`; count attempts per `/24` network.
16. Give `customers` a public `uuid` in a lab copy without changing the primary key. Make it
    unique and not null.
17. Detect duplicate review bodies with `md5(body)` grouping (any duplicates?).
18. A generated column that is `true` when a customer's email domain is `example.com`, using a
    regex from Day 66.

### Section C — Recall (Days 56, 64, 68, 70)

19. (Day 70) An exclusion constraint so that one employee can't have two overlapping
    assignments.
20. (Day 68) From `'{"user": {"tags": ["a", "b"]}}'`, get the second tag as text.
21. (Day 64) When is storing a computed value **not** denormalization?
22. (Day 56) Natural vs surrogate key for `countries` (ISO code `DE`, `FR`…): which and why?

### Section D — Challenge

23. A team replaces `bigint` identity keys with random UUIDs in a 2-billion-row event table and
    insert throughput drops sharply. Explain why, and two fixes.
24. Design a table of uploaded files: what goes in the database, what doesn't, and which columns
    could be generated?
25. Store an IP allow-list per customer account and write the query "is this request IP allowed
    for account X?". Which type for the list entries, and why not `text`?

---

## Solutions

### Section A

**1.**
```sql
SELECT '7C9E6679-7425-40DE-944B-E07FC1F90AE7'::uuid AS u,
       '7C9E6679-7425-40DE-944B-E07FC1F90AE7'::uuid = '7c9e6679-7425-40de-944b-e07fc1f90ae7'::uuid AS equal;
```

```
                  u                   | equal
--------------------------------------+-------
 7c9e6679-7425-40de-944b-e07fc1f90ae7 | t
(1 row)
```

**2.**
```sql
SELECT pg_column_size('7c9e6679-7425-40de-944b-e07fc1f90ae7'::uuid) AS as_uuid,
       pg_column_size('7c9e6679-7425-40de-944b-e07fc1f90ae7'::text) AS as_text;
```

```
 as_uuid | as_text
---------+---------
      16 |      40
(1 row)
```

**3.**
```sql
CREATE TABLE lab_ids (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), n integer NOT NULL);
INSERT INTO lab_ids (n) VALUES (1), (2), (3);
SELECT count(*) AS rows, count(DISTINCT id) AS distinct_ids,
       bool_and(substring(id::text FROM 15 FOR 1) = '4') AS all_version_4
FROM   lab_ids;
DROP TABLE lab_ids;
```

```
CREATE TABLE
INSERT 0 3
 rows | distinct_ids | all_version_4
------+--------------+---------------
    3 |            3 | t
(1 row)

DROP TABLE
```

**4.**
```sql
CREATE TABLE lab_staff (employee_id integer PRIMARY KEY, first_name text NOT NULL, last_name text NOT NULL,
                        full_name text GENERATED ALWAYS AS (first_name || ' ' || last_name) STORED);
INSERT INTO lab_staff (employee_id, first_name, last_name) SELECT employee_id, first_name, last_name FROM employees;
SELECT employee_id, full_name FROM lab_staff ORDER BY employee_id LIMIT 3;
```

```
CREATE TABLE
INSERT 0 12
 employee_id |    full_name
-------------+-----------------
           1 | Sofia Lindqvist
           2 | Marcus Webb
           3 | Aiko Tanaka
(3 rows)
```

**5.**
```sql
UPDATE lab_staff SET full_name = 'X' WHERE employee_id = 1;
```

```
ERROR:  column "full_name" can only be updated to DEFAULT
DETAIL:  Column "full_name" is a generated column.
```

```sql
DROP TABLE lab_staff;
```

```
DROP TABLE
```

**6.**
```sql
CREATE TABLE lab_signups (customer_id integer PRIMARY KEY, signup_date date NOT NULL,
                          signup_year integer GENERATED ALWAYS AS (extract(year FROM signup_date)) STORED);
INSERT INTO lab_signups (customer_id, signup_date) SELECT customer_id, signup_date FROM customers;
SELECT signup_year, count(*) FROM lab_signups GROUP BY signup_year ORDER BY signup_year;
DROP TABLE lab_signups;
```

```
CREATE TABLE
INSERT 0 24
 signup_year | count
-------------+-------
        2022 |     3
        2023 |     9
        2024 |     8
        2025 |     4
(4 rows)

DROP TABLE
```

Yes: a `date` has no time zone, so its year never depends on settings.

**7.** `timestamptz` → `date` uses the session's `TimeZone`, so it isn't immutable. Fix:
`GENERATED ALWAYS AS ((created_at AT TIME ZONE 'UTC')::date) STORED` (or whichever business time
zone defines "the day").

**8.**
```sql
SELECT encode('PostgreSQL'::bytea, 'base64') AS b64, convert_from(decode(encode('PostgreSQL'::bytea, 'base64'), 'base64'), 'UTF8') AS back;
```

```
       b64        |    back
------------------+------------
 UG9zdGdyZVNRTA== | PostgreSQL
(1 row)
```

**9.**
```sql
SELECT encode(sha256('abc'::bytea), 'hex') AS sha256_hex;
```

```
                            sha256_hex
------------------------------------------------------------------
 ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
(1 row)
```

**10.**
```sql
SELECT '10.1.2.3'::inet << '10.0.0.0/8'::cidr AS in_10_8, '10.1.2.3'::inet << '10.1.0.0/16'::cidr AS in_10_1_16,
       '10.1.2.3'::inet << '192.168.0.0/16'::cidr AS in_192_168;
```

```
 in_10_8 | in_10_1_16 | in_192_168
---------+------------+------------
 t       | t          | f
(1 row)
```

**11.**
```sql
SELECT network('172.16.5.4/12'::inet) AS network, host('172.16.5.4/12'::inet) AS host, masklen('172.16.5.4/12'::inet) AS bits;
```

```
    network    |    host    | bits
---------------+------------+------
 172.16.0.0/12 | 172.16.5.4 |   12
(1 row)
```

**12.**
```sql
CREATE EXTENSION hstore;
SELECT hstore_to_jsonb('lang=>en, theme=>dark'::hstore) AS as_jsonb;
DROP EXTENSION hstore;
```

```
CREATE EXTENSION
            as_jsonb
---------------------------------
 {"lang": "en", "theme": "dark"}
(1 row)

DROP EXTENSION
```

### Section B

**13.**
```sql
CREATE TABLE lab_items (order_item_id integer PRIMARY KEY, order_id integer NOT NULL, quantity integer NOT NULL,
                        unit_price numeric(10,2) NOT NULL, discount_pct numeric(4,3) NOT NULL,
                        line_total numeric(14,5) GENERATED ALWAYS AS (quantity * unit_price * (1 - discount_pct)) STORED);
INSERT INTO lab_items (order_item_id, order_id, quantity, unit_price, discount_pct)
SELECT order_item_id, order_id, quantity, unit_price, discount_pct FROM order_items;
SELECT round(sum(line_total), 2) AS from_generated,
       (SELECT round(sum(quantity * unit_price * (1 - discount_pct)), 2) FROM order_items) AS from_source
FROM   lab_items;
DROP TABLE lab_items;
```

```
CREATE TABLE
INSERT 0 105
 from_generated | from_source
----------------+-------------
       36485.95 |    36485.95
(1 row)

DROP TABLE
```

The generated column uses `numeric(14,5)` so it keeps every decimal of the exact product
(Day 64's rounding lesson); a `numeric(12,2)` column would round each line first.

**14.**
```sql
CREATE TABLE lab_prod (product_id integer PRIMARY KEY, product_name text NOT NULL, price numeric(10,2) NOT NULL, cost numeric(10,2),
                       margin_pct numeric(6,1) GENERATED ALWAYS AS (round(100 * (price - cost) / nullif(price, 0), 1)) STORED);
INSERT INTO lab_prod (product_id, product_name, price, cost) SELECT product_id, product_name, price, cost FROM products;
SELECT product_name, price, cost, margin_pct FROM lab_prod WHERE margin_pct IS NOT NULL ORDER BY margin_pct DESC, product_name LIMIT 5;
DROP TABLE lab_prod;
```

```
CREATE TABLE
INSERT 0 25
  product_name  | price | cost  | margin_pct
----------------+-------+-------+------------
 Laptop Stand   | 39.99 | 15.00 |       62.5
 USB-C Hub      | 49.99 | 20.00 |       60.0
 Wireless Mouse | 29.99 | 12.00 |       60.0
 Chef Knife     | 59.99 | 25.00 |       58.3
 Webcam HD      | 69.00 | 30.00 |       56.5
(5 rows)

DROP TABLE
```

`nullif(price, 0)` avoids division by zero; a `NULL` cost gives a `NULL` margin.

**15.**
```sql
CREATE TABLE lab_logins (ip inet NOT NULL, at timestamptz NOT NULL);
INSERT INTO lab_logins VALUES
    ('203.0.113.5', '2025-03-10 09:00+00'), ('203.0.113.9', '2025-03-10 09:01+00'),
    ('203.0.113.200', '2025-03-10 09:02+00'), ('198.51.100.7', '2025-03-10 09:03+00');
SELECT network(set_masklen(ip, 24)) AS net, count(*) AS attempts FROM lab_logins GROUP BY 1 ORDER BY attempts DESC;
DROP TABLE lab_logins;
```

```
CREATE TABLE
INSERT 0 4
       net       | attempts
-----------------+----------
 203.0.113.0/24  |        3
 198.51.100.0/24 |        1
(2 rows)

DROP TABLE
```

`set_masklen(ip, 24)` gives the address a /24 mask; `network` zeroes the host bits.

**16.**
```sql
CREATE TABLE lab_cust (customer_id integer PRIMARY KEY, public_id uuid NOT NULL UNIQUE DEFAULT gen_random_uuid(), email text NOT NULL);
INSERT INTO lab_cust (customer_id, email) SELECT customer_id, email FROM customers;
SELECT count(*) AS customers, count(DISTINCT public_id) AS distinct_public_ids FROM lab_cust;
DROP TABLE lab_cust;
```

```
CREATE TABLE
INSERT 0 24
 customers | distinct_public_ids
-----------+---------------------
        24 |                  24
(1 row)

DROP TABLE
```

**17.**
```sql
SELECT md5(body) AS fingerprint, count(*) FROM reviews GROUP BY md5(body) HAVING count(*) > 1;
```

```
 fingerprint | count
-------------+-------
(0 rows)
```

None: every review body is different.

**18.**
```sql
CREATE TABLE lab_emails (customer_id integer PRIMARY KEY, email text NOT NULL,
                         is_example boolean GENERATED ALWAYS AS (email ~ '@example\.com$') STORED);
INSERT INTO lab_emails (customer_id, email) SELECT customer_id, email FROM customers;
INSERT INTO lab_emails (customer_id, email) VALUES (100, 'z@other.test');
SELECT is_example, count(*) FROM lab_emails GROUP BY is_example ORDER BY is_example;
DROP TABLE lab_emails;
```

```
CREATE TABLE
INSERT 0 24
INSERT 0 1
 is_example | count
------------+-------
 f          |     1
 t          |    24
(2 rows)

DROP TABLE
```

### Section C

**19.**
```sql
CREATE EXTENSION btree_gist;
CREATE TABLE lab_assignments (employee_id integer NOT NULL, project text NOT NULL, during daterange NOT NULL,
                              EXCLUDE USING gist (employee_id WITH =, during WITH &&));
INSERT INTO lab_assignments VALUES (5, 'Alpha', '[2025-01-01,2025-04-01)'), (5, 'Beta', '[2025-04-01,2025-06-01)');
INSERT INTO lab_assignments VALUES (5, 'Gamma', '[2025-03-15,2025-05-01)');
```

```
CREATE EXTENSION
CREATE TABLE
INSERT 0 2
ERROR:  conflicting key value violates exclusion constraint "lab_assignments_employee_id_during_excl"
DETAIL:  Key (employee_id, during)=(5, [2025-03-15,2025-05-01)) conflicts with existing key (employee_id, during)=(5, [2025-01-01,2025-04-01)).
```

```sql
DROP TABLE lab_assignments;
DROP EXTENSION btree_gist;
```

```
DROP TABLE
DROP EXTENSION
```

**20.**
```sql
SELECT '{"user": {"tags": ["a", "b"]}}'::jsonb #>> '{user,tags,1}' AS second_tag;
```

```
 second_tag
------------
 b
(1 row)
```

**21.** When it's a **different fact**: a snapshot of a value at the moment of an event
(`unit_price` at the sale, the address on a shipped order), which must **not** follow later
changes (Day 64). And a generated column isn't the risky kind either: it's derived, but the
database guarantees it never drifts.

**22.** The ISO code is a good **natural** key: short, standardized, stable, and meaningful in
foreign keys (`orders.country = 'DE'` reads well). A surrogate adds a join and gains little.
(Country codes do occasionally change, so `ON UPDATE CASCADE`, Day 57, is a reasonable safety
net.)

### Section D

**23.** Each random UUID lands at a random position in the primary key's B-tree, so with 2
billion rows almost every insert reads a different, probably uncached, index page, splits pages
in the middle, and writes more WAL; every secondary index carrying the key doubles in size too.
Fixes: (1) a `bigint` identity as the primary key, with the UUID as a separate unique column if
it's needed externally; (2) **time-ordered UUIDv7**, so new keys go at the end of the index like
an identity (generated in the application on 16, `uuidv7()` on 18).

**24.** Database: `file_id` (identity), `public_id uuid`, `owner_id` (foreign key),
`original_name`, `content_type`, `size_bytes`, `sha256 bytea` (for deduplication and integrity),
`storage_key` (the object-storage path), `uploaded_at`. The **bytes** go to object storage.
Generated columns: `extension text GENERATED ALWAYS AS (lower(substring(original_name FROM
'\.([^.]+)$'))) STORED`, `is_image boolean GENERATED ALWAYS AS (content_type LIKE 'image/%')
STORED`. (`sha256` can't be generated from bytes that aren't in the table.)

**25.**
```sql
CREATE TABLE lab_allow (account_id integer NOT NULL, network cidr NOT NULL, PRIMARY KEY (account_id, network));
INSERT INTO lab_allow VALUES (1, '203.0.113.0/24'), (1, '198.51.100.17/32'), (2, '10.0.0.0/8');
SELECT EXISTS (SELECT 1 FROM lab_allow WHERE account_id = 1 AND '203.0.113.42'::inet << network) AS allowed_1,
       EXISTS (SELECT 1 FROM lab_allow WHERE account_id = 1 AND '10.1.1.1'::inet << network) AS allowed_2;
DROP TABLE lab_allow;
```

```
CREATE TABLE
INSERT 0 3
 allowed_1 | allowed_2
-----------+-----------
 t         | f
(1 row)

DROP TABLE
```

`cidr` validates entries (no host bits, real addresses), and `<<` tests subnet membership,
including single hosts as `/32`. With `text` you'd parse addresses and compare bits in
application code, and `'10.0.0.10'` would sort before `'10.0.0.9'`. (Use `<<=` if an entry
should also match an identical network, and a GiST index for big lists, Day 79.)

---

## Day 71 Checklist

- [ ] I store UUIDs as `uuid`, and generate them with `gen_random_uuid()`
- [ ] I can explain why random UUID primary keys hurt B-tree indexes, and what UUIDv7 changes
- [ ] I can choose between identity and UUID keys (and combine them)
- [ ] I can define stored generated columns and know their rules
- [ ] I know adding a stored generated column rewrites the table
- [ ] I can use a generated `tsvector` and promoted JSON fields
- [ ] I can work with `bytea`, `encode`/`decode` and hashes, and know what not to store in the database
- [ ] I can store and test IP addresses and networks with `inet`/`cidr`
- [ ] I know what `hstore` is and why `jsonb` replaced it

---

## What's next

**Day 72 — ✅ Checkpoint 12.** Phase 8 ends with a 70-problem checkpoint across text and
collations, regular expressions, full-text search, JSON, arrays, enums, domains, composite
types, ranges and exclusion constraints, UUIDs, generated columns and the other types.
