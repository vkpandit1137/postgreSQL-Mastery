# Day 73 — Storage Internals: Pages, Tuples, TOAST and Bloat

> **Phase** 9 · Indexing & Performance
> **Level** Intermediate → Advanced
> **Time** 150 minutes (plus 2–5 minutes to load the big tables)
> **Prerequisites** Days 01–72
> **New concepts** loading `90_bigdata.sql` · the memory/disk hierarchy and why databases read **pages** · the 8 kB page (`block_size`) and its layout: header, line pointers, free space, tuples · `pg_relation_size`, `pg_table_size`, `pg_indexes_size`, `pg_total_relation_size`, `relpages` · rows per page · heap tuples and their header (`xmin`, `xmax`, `t_ctid`, null bitmap) · `ctid` and why it isn't an identifier · `UPDATE` writes a new row version · `pageinspect` · row-size arithmetic: type sizes and **alignment padding**, column order · TOAST: compression, out-of-line storage, `attstorage` · bloat: dead tuples, `VACUUM` vs `VACUUM FULL`, `pgstattuple` · `fillfactor` · heap tables vs clustered tables (InnoDB), `CLUSTER`

---

## Why this matters

Phase 9 is about speed. Every performance question, from "why is this query slow?" to "will this
index help?" to "why did the table double in size?", comes down to one thing: **how many pages
does PostgreSQL have to read or write?** To reason about that you need a picture of what's on
disk.

Today you open the box: how a table is laid out in 8 kB pages, what a row actually looks like,
why an `UPDATE` makes a table grow, where long values go, and why the order of your columns can
change a table's size by 20%. You'll also load the multi-million-row tables Phase 9 needs,
because on `shopdb`'s 60 orders everything is instant, and no performance lesson would be true.

---

## Part 0 — Load the big tables

From psql, connected to `shopdb`, in the `datasets` folder:

```sql
-- norun: takes 1–5 minutes and about 2.1 GB of disk
\i 90_bigdata.sql
```

It creates three tables (no indexes except primary keys, on purpose):

| Table | Rows | What it models |
|---|---|---|
| `big_users` | 1,000,000 | users with a country, signup time, plan |
| `big_orders` | 5,000,000 | orders, skewed: 20% belong to the first 1,000 users; 2% have a long `note` |
| `big_events` | 10,000,000 | an append-only event log, ordered by time, with a `jsonb` payload |

Every value is computed from the row number (no `random()`), so your tables are identical to
the ones this file was verified against. The script ends by printing *estimated* row counts,
which can differ slightly between runs; check the real ones:

```sql
SELECT (SELECT count(*) FROM big_users) AS users, (SELECT count(*) FROM big_orders) AS orders,
       (SELECT count(*) FROM big_events) AS events;
```

```
  users  | orders  |  events
---------+---------+----------
 1000000 | 5000000 | 10000000
(1 row)
```

---

## Part 1 — Why databases think in pages

Reading data costs very different amounts of time depending on where it is. Orders of magnitude
(real numbers vary by hardware):

| Where the data is | Time to read | Relative to RAM |
|---|---|---|
| CPU cache | ~1–10 ns | faster |
| main memory (RAM) | ~100 ns | 1× |
| SSD (random read) | ~10–100 µs | ~100–1,000× |
| spinning disk (random read) | ~5–10 ms | ~100,000× |
| another data centre | ~10–100 ms | ~1,000,000× |

Disks don't read single bytes; they read **blocks**. So databases organise everything into
fixed-size **pages** and move whole pages between disk and memory. PostgreSQL keeps recently
used pages in its own cache, **shared buffers**, on top of the operating system's file cache:

```sql
SHOW block_size;
SHOW shared_buffers;
```

```
 block_size
------------
 8192
(1 row)

 shared_buffers
----------------
 128MB
(1 row)
```

A page is **8192 bytes** (fixed when PostgreSQL is compiled). `shared_buffers` is the cache size
(128 MB is the out-of-the-box default; production servers use far more, Day 98). The rule that
drives all of Phase 9: **a query's cost is mostly the number of pages it touches**, and whether
those pages were already in memory.

---

## Part 2 — Tables are files of pages

```sql
SELECT relname,
       relpages,
       pg_relation_size(oid) / 8192           AS pages_from_size,
       pg_size_pretty(pg_relation_size(oid))  AS heap,
       pg_size_pretty(pg_indexes_size(oid))   AS indexes,
       pg_size_pretty(pg_total_relation_size(oid)) AS total
FROM   pg_class WHERE relname IN ('big_users', 'big_orders', 'big_events') ORDER BY relname;
```

```
  relname   | relpages | pages_from_size |  heap   | indexes |  total
------------+----------+-----------------+---------+---------+---------
 big_events |   166667 |          166667 | 1302 MB | 214 MB  | 1517 MB
 big_orders |    47664 |           47664 | 372 MB  | 107 MB  | 480 MB
 big_users  |    11485 |           11485 | 90 MB   | 21 MB   | 111 MB
(3 rows)
```

| Function | Measures |
|---|---|
| `pg_relation_size(t)` | the table's main data file (the **heap**) |
| `pg_table_size(t)` | heap + TOAST + small bookkeeping files |
| `pg_indexes_size(t)` | all its indexes |
| `pg_total_relation_size(t)` | everything |

`relpages` in `pg_class` is the page count PostgreSQL recorded at the last `VACUUM`/`ANALYZE`
(the planner uses it, Day 78); here it matches the file. The table is called the **heap**
because rows are stored in no particular order, wherever there's room.

How many rows fit on a page?

```sql
SELECT count(*) AS rows, pg_relation_size('big_users') / 8192 AS pages,
       round(count(*)::numeric / (pg_relation_size('big_users') / 8192), 1) AS rows_per_page
FROM   big_users;
```

```
  rows   | pages | rows_per_page
---------+-------+---------------
 1000000 | 11485 |          87.1
(1 row)
```

So a query that needs **one** user but reads the whole table touches 11,485 pages. One that
can jump straight to the right page (an index, tomorrow) touches a handful. That's the entire
idea of indexing.

### Inside a page

The `pageinspect` extension (installed with PostgreSQL; requires a superuser, which you are on
your own machine) shows the raw contents. A tiny table:

```sql
CREATE EXTENSION pageinspect;
CREATE TABLE lab_tiny (id integer, name text) WITH (autovacuum_enabled = false);
INSERT INTO lab_tiny VALUES (1, 'Ana'), (2, 'Ben'), (3, NULL);
SELECT lower, upper, special, pagesize FROM page_header(get_raw_page('lab_tiny', 0));
```

```
CREATE EXTENSION
CREATE TABLE
INSERT 0 3
 lower | upper | special | pagesize
-------+-------+---------+----------
    36 |  8096 |    8192 |     8192
(1 row)
```

(`autovacuum_enabled = false` keeps the background clean-up process, Day 85, from changing the
table while we look at it. Never do that on real tables.)

```
 0        24              36                         8096                 8192
 ├────────┼───────────────┼──────── free space ─────────┼── tuple 3 ┼ tuple 2 ┼ tuple 1 ┤
 │ header │ line pointers │ →                       ←   │                              │
                          lower                        upper
```

- a 24-byte **header**;
- an array of 4-byte **line pointers**, one per row, growing **forward** from byte 24 (here 3
  pointers: `lower` = 24 + 3 × 4 = 36);
- the **tuples** (rows) themselves, packed from the **end** of the page backwards (`upper` =
  8096);
- free space in between. A page is full when `lower` meets `upper`.

---

## Part 3 — Tuples and `ctid`

```sql
SELECT lp, lp_off, lp_len, t_hoff, t_xmax, t_ctid, t_bits
FROM   heap_page_items(get_raw_page('lab_tiny', 0));
```

```
 lp | lp_off | lp_len | t_hoff | t_xmax | t_ctid |  t_bits
----+--------+--------+--------+--------+--------+----------
  1 |   8160 |     32 |     24 |      0 | (0,1)  | ␀
  2 |   8128 |     32 |     24 |      0 | (0,2)  | ␀
  3 |   8096 |     28 |     24 |      0 | (0,3)  | 10000000
(3 rows)
```

Each row (a **tuple**) has a **header** of 23 bytes, padded to 24 (`t_hoff` = where the data
starts). The fields that matter:

| Field | Meaning |
|---|---|
| `t_xmin` | ID of the transaction that **created** this version (Day 84) |
| `t_xmax` | ID of the transaction that **deleted or replaced** it; 0 = still live |
| `t_ctid` | where the **current** version of the row is |
| `t_bits` | the **null bitmap**, present only if some column is `NULL`: row 3's `10000000` marks `name` as null |

Row 3 is 4 bytes shorter (`lp_len` 28): a `NULL` takes no space in the data, only a bit.

### `ctid`: a row's physical address

Every table has a hidden column `ctid` = (page number, line pointer):

```sql
SELECT ctid, user_id FROM big_users WHERE user_id IN (1, 2, 96, 97, 1000000) ORDER BY user_id;
```

```
    ctid    | user_id
------------+---------
 (0,1)      |       1
 (0,2)      |       2
 (0,96)     |      96
 (1,1)      |      97
 (11484,30) | 1000000
(5 rows)
```

Page 0 holds users 1–96 and user 97 starts page 1: the first users have shorter emails
(`user1@…`), so more of them fit than the average of 87. The last user is on page 11,484.

### An `UPDATE` writes a new version

```sql
UPDATE lab_tiny SET name = 'Bob' WHERE id = 2;
SELECT ctid, id, name FROM lab_tiny ORDER BY id;
```

```
UPDATE 1
 ctid  | id | name
-------+----+------
 (0,1) |  1 | Ana
 (0,4) |  2 | Bob
 (0,3) |  3 | ␀
(3 rows)
```

```sql
SELECT lp, lp_len, t_xmax <> 0 AS replaced, t_ctid FROM heap_page_items(get_raw_page('lab_tiny', 0));
```

```
 lp | lp_len | replaced | t_ctid
----+--------+----------+--------
  1 |     32 | f        | (0,1)
  2 |     32 | t        | (0,4)
  3 |     28 | f        | (0,3)
  4 |     32 | f        | (0,4)
(4 rows)
```

The update didn't change row 2 in place. It wrote a **new version** at line pointer 4, marked
the old one as replaced (`t_xmax` set) and pointed its `t_ctid` at the new one. The old version
stays on the page, a **dead tuple**, until `VACUUM` removes it (Part 6). This is
**MVCC** (multi-version concurrency control, Day 84): other transactions may still need to see
the old version.

> **Consequence:** `ctid` changes on every update, and on `VACUUM FULL`. It's a physical
> address, never an identifier. Don't store it or use it to "find the row again later".

```sql
DROP TABLE lab_tiny;
```

```
DROP TABLE
```

---

## Part 4 — Row-size arithmetic

| Type | Bytes |
|---|---|
| `boolean` | 1 |
| `smallint` | 2 |
| `integer`, `date`, `real` | 4 |
| `bigint`, `timestamptz`, `double precision` | 8 |
| `uuid` | 16 |
| `text`, `numeric`, `jsonb` (short) | the value + a 1-byte length header (4 bytes if over 126 bytes) |

```sql
SELECT pg_column_size(true) AS bool, pg_column_size(1::smallint) AS smallint, pg_column_size(1::integer) AS int,
       pg_column_size(1::bigint) AS bigint, pg_column_size(now()) AS timestamptz,
       pg_column_size('abc'::text) AS text_abc, pg_column_size(123.45::numeric) AS numeric_value;
```

```
 bool | smallint | int | bigint | timestamptz | text_abc | numeric_value
------+----------+-----+--------+-------------+----------+---------------
    1 |        2 |   4 |      8 |           8 |        7 |            10
(1 row)
```

### Alignment padding

An 8-byte value must start at a byte offset that's a multiple of 8, a 4-byte value at a
multiple of 4. PostgreSQL inserts **padding** to make that true. So column **order** matters:

```sql
SELECT pg_column_size(ROW(true, 1::bigint, true, 1::bigint)) AS bool_bigint_bool_bigint,
       pg_column_size(ROW(1::bigint, 1::bigint, true, true)) AS bigints_first;
```

```
 bool_bigint_bool_bigint | bigints_first
-------------------------+---------------
                      56 |            42
(1 row)
```

```
bool, bigint, bool, bigint:   [b·······][bigint··][b·······][bigint··]   7 + 7 bytes of padding
bigint, bigint, bool, bool:   [bigint··][bigint··][bb]                    no padding
```

On a real table:

```sql
CREATE TABLE lab_padded (a boolean, b bigint, c boolean, d bigint, e boolean, f bigint) WITH (autovacuum_enabled = false);
CREATE TABLE lab_packed (b bigint, d bigint, f bigint, a boolean, c boolean, e boolean) WITH (autovacuum_enabled = false);
INSERT INTO lab_padded SELECT true, g, false, g, true, g FROM generate_series(1, 100000) AS g(g);
INSERT INTO lab_packed SELECT g, g, g, true, false, true FROM generate_series(1, 100000) AS g(g);
SELECT pg_size_pretty(pg_relation_size('lab_padded')) AS padded, pg_size_pretty(pg_relation_size('lab_packed')) AS packed,
       round(100.0 * (1 - pg_relation_size('lab_packed')::numeric / pg_relation_size('lab_padded')), 1) AS pct_saved;
DROP TABLE lab_padded, lab_packed;
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 100000
INSERT 0 100000
 padded  | packed  | pct_saved
---------+---------+-----------
 7480 kB | 5888 kB |      21.3
(1 row)

DROP TABLE
```

The same data, 21% smaller, from column order alone. A smaller table means fewer pages to read,
cache and back up. The habit for wide, big tables: **fixed-width columns from widest to
narrowest (8-byte, 4, 2, 1), then variable-length ones** (`text`, `numeric`, `jsonb`). It's not
worth reordering existing tables for (that's a rewrite, Day 62); it's worth getting right when
you create them.

### Estimating a row

A `big_users` row: 24-byte header + `user_id` 8 + `email` ~24 + `country` 3 + padding +
`signup_at` 8 + `is_active` 1 + `plan` ~5 + `lifetime_value` ~8, plus a 4-byte line pointer:
roughly 90 bytes, so 8192 / 90 ≈ 90 rows per page, close to the measured 87. Back-of-envelope
row sizes like this let you predict table sizes before you build them.

---

## Part 5 — TOAST: where long values go

A row must fit in a page, yet a `text` value can be up to 1 GB. **TOAST** ("The Oversized-Attribute
Storage Technique") handles it: when a row is larger than about **2 kB**, PostgreSQL first tries
to **compress** its long values, and if the row is still too big, moves them **out of line**
into a separate TOAST table, leaving a pointer in the row.

```sql
SELECT octet_length(note) AS characters, pg_column_size(note) AS stored_bytes
FROM   big_orders WHERE order_id = 50;
```

```
 characters | stored_bytes
------------+--------------
       2720 |           78
(1 row)
```

`big_orders`' long notes are one phrase repeated 80 times: they compress from 2,720 bytes to 78
and stay **in the row**, so the TOAST table is empty:

```sql
SELECT pg_size_pretty(pg_relation_size(reltoastrelid)) AS toast_size FROM pg_class WHERE relname = 'big_orders';
```

```
 toast_size
------------
 0 bytes
(1 row)
```

Data that doesn't compress goes out of line:

```sql
CREATE TABLE lab_docs (id integer PRIMARY KEY, doc text) WITH (autovacuum_enabled = false);
INSERT INTO lab_docs VALUES
    (1, repeat('abc', 3000)),
    (2, (SELECT string_agg(md5(g::text), '') FROM generate_series(1, 300) AS g(g))),
    (3, 'short');
SELECT id, octet_length(doc) AS characters, pg_column_size(doc) AS stored_bytes FROM lab_docs ORDER BY id;
SELECT pg_relation_size('lab_docs') AS heap_bytes,
       pg_relation_size((SELECT reltoastrelid FROM pg_class WHERE relname = 'lab_docs')) AS toast_bytes;
```

```
CREATE TABLE
INSERT 0 3
 id | characters | stored_bytes
----+------------+--------------
  1 |       9000 |          115
  2 |       9600 |         9600
  3 |          5 |            6
(3 rows)

 heap_bytes | toast_bytes
------------+-------------
       8192 |       16384
(1 row)
```

Row 1 (repetitive) compressed to 115 bytes. Row 2 (9,600 bytes of hex digits) barely compresses,
so it was moved to the TOAST table (two pages there), while the heap needs just one page.

Each column has a **storage strategy**, `attstorage`:

```sql
SELECT attname, attstorage FROM pg_attribute WHERE attrelid = 'lab_docs'::regclass AND attnum > 0;
DROP TABLE lab_docs;
```

```
 attname | attstorage
---------+------------
 id      | p
 doc     | x
(2 rows)

DROP TABLE
```

| `attstorage` | Strategy | Default for |
|---|---|---|
| `p` | **plain**: never compressed or moved | fixed-width types (`integer`, `date`) |
| `x` | **extended**: compress, then move out of line if needed | `text`, `jsonb`, `bytea`, `numeric` |
| `e` | **external**: move out of line, never compress (faster substring access) | — |
| `m` | **main**: compress, move out of line only as a last resort | — |

Change it with `ALTER TABLE … ALTER COLUMN … SET STORAGE`. Two practical effects: a
`SELECT *` that drags big TOASTed values along is slow (fetching and decompressing), so select
only the columns you need; and updating any column of a row rewrites the row but **reuses**
unchanged TOAST values, while updating the big value itself rewrites it entirely (Day 68's
JSON warning).

---

## Part 6 — Bloat, `VACUUM` and `fillfactor`

Part 3 showed that an `UPDATE` leaves the old version behind. Do it to every row:

```sql
CREATE EXTENSION pgstattuple;
CREATE TABLE lab_bloat (id integer PRIMARY KEY, v integer NOT NULL) WITH (autovacuum_enabled = false);
INSERT INTO lab_bloat SELECT g, g FROM generate_series(1, 100000) AS g(g);
SELECT pg_relation_size('lab_bloat') / 8192 AS pages;
```

```
CREATE EXTENSION
CREATE TABLE
INSERT 0 100000
 pages
-------
   443
(1 row)
```

```sql
UPDATE lab_bloat SET v = v + 1;
SELECT pg_relation_size('lab_bloat') / 8192 AS pages_after_update;
SELECT tuple_count, dead_tuple_count, round(dead_tuple_percent) AS dead_pct FROM pgstattuple('lab_bloat');
```

```
UPDATE 100000
 pages_after_update
--------------------
                885
(1 row)

 tuple_count | dead_tuple_count | dead_pct
-------------+------------------+----------
      100000 |           100000 |       44
(1 row)
```

The table doubled: 100,000 live rows and 100,000 dead ones. That's **bloat**. `VACUUM` reclaims
the dead tuples' space **for reuse**, but doesn't shrink the file:

```sql
VACUUM lab_bloat;
SELECT pg_relation_size('lab_bloat') / 8192 AS pages_after_vacuum;
SELECT dead_tuple_count, round(free_percent) AS free_pct FROM pgstattuple('lab_bloat');
```

```
VACUUM
 pages_after_vacuum
--------------------
                885
(1 row)

 dead_tuple_count | free_pct
------------------+----------
                0 |       50
(1 row)
```

Half the table is now free space, and the next update **reuses** it instead of growing:

```sql
UPDATE lab_bloat SET v = v + 1;
SELECT pg_relation_size('lab_bloat') / 8192 AS pages_after_second_update;
```

```
UPDATE 100000
 pages_after_second_update
---------------------------
                       885
(1 row)
```

`VACUUM FULL` rewrites the table compactly and gives the space back to the operating system,
but it holds an `ACCESS EXCLUSIVE` lock the whole time (Day 62), so on a live table it's an
outage (Day 85 covers the alternatives):

```sql
VACUUM FULL lab_bloat;
SELECT pg_relation_size('lab_bloat') / 8192 AS pages_after_vacuum_full;
```

```
VACUUM
 pages_after_vacuum_full
-------------------------
                     443
(1 row)
```

And `DELETE` never shrinks a file either:

```sql
DELETE FROM lab_bloat WHERE id > 1000;
SELECT pg_relation_size('lab_bloat') / 8192 AS pages_after_deleting_99_percent;
DROP TABLE lab_bloat;
```

```
DELETE 99000
 pages_after_deleting_99_percent
---------------------------------
                             443
(1 row)

DROP TABLE
```

99% of the rows are gone; the file is the same size. (Use `TRUNCATE`, Day 60, to empty a table
for real.) In production, **autovacuum** runs `VACUUM` automatically in the background (Day 85),
which is why you must never disable it on real tables.

### `fillfactor`: leave room for updates

`fillfactor` sets how full `INSERT`s pack each page (100% by default for tables). Leaving room
lets an `UPDATE` put the new version on the **same page**:

```sql
CREATE TABLE lab_roomy (id integer PRIMARY KEY, v integer NOT NULL) WITH (fillfactor = 50, autovacuum_enabled = false);
INSERT INTO lab_roomy SELECT g, g FROM generate_series(1, 100000) AS g(g);
SELECT pg_relation_size('lab_roomy') / 8192 AS pages;
UPDATE lab_roomy SET v = v + 1;
SELECT pg_relation_size('lab_roomy') / 8192 AS pages_after_update;
DROP TABLE lab_roomy;
```

```
CREATE TABLE
INSERT 0 100000
 pages
-------
   885
(1 row)

UPDATE 100000
 pages_after_update
--------------------
                885
(1 row)

DROP TABLE
```

Twice the pages to start with (885 instead of 443), but the full-table update **didn't grow** the
table: every new version fit next to its old one. Same-page updates of columns that no index
uses can also skip updating the indexes, a **HOT update** (heap-only tuple, Day 84). A
`fillfactor` of 70–90 is common for tables with frequent updates; for append-only tables, keep
100.

---

## Part 7 — Heap tables vs clustered tables

PostgreSQL stores rows in an unordered **heap**, and **every** index (including the primary key)
is a separate structure whose entries point at row addresses (`ctid`):

```
PostgreSQL                               MySQL InnoDB (and SQL Server with a clustered index)

primary key index ──┐                    primary key B+-tree
secondary index ────┼──→ heap (rows,     └─ leaf pages ARE the rows, sorted by primary key
                    │     any order)     secondary index → stores the PRIMARY KEY value
                    └ entries point at                      → second lookup in the PK tree
                      (page, item)
```

| | PostgreSQL heap | InnoDB clustered |
|---|---|---|
| Row order on disk | insertion order, wherever there's room | primary-key order |
| Primary-key range scan | random heap reads (unless the data happens to be ordered) | sequential |
| Secondary-index lookup | index → `ctid` → heap (one hop) | index → primary key → PK tree (two hops) |
| An update that moves a row | every index must point at the new version (unless HOT) | secondary indexes unchanged (they store the key) |
| Random primary keys (UUIDv4) | heap unaffected; only the PK index suffers (Day 71) | the **whole table** splits pages randomly |

PostgreSQL's `CLUSTER table USING index` reorders a table once by an index (Day 79), but it isn't
maintained: new rows go wherever there's room. Neither design is better overall; the trade-offs
explain real behaviour, e.g. why UUIDv4 keys hurt InnoDB far more than PostgreSQL, and why
PostgreSQL has HOT updates.

```sql
DROP EXTENSION pageinspect;
DROP EXTENSION pgstattuple;
```

```
DROP EXTENSION
DROP EXTENSION
```

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Judging performance on tiny tables | Everything looks instant | Test on realistic volumes (Part 0) |
| 2 | Using `ctid` as a row identifier | It changes on update and `VACUUM FULL` | Use the primary key |
| 3 | Expecting `DELETE` or `VACUUM` to shrink files | Size unchanged | `VACUUM FULL` (locks!) or `TRUNCATE`; plan for reuse |
| 4 | Mass `UPDATE` of a big table | Table doubles in size | Batches with vacuum in between (Day 60) |
| 5 | Disabling autovacuum | Unbounded bloat | Never on real tables (Day 85) |
| 6 | Column order ignored on huge tables | 10–20% wasted on padding | Wide fixed-width first, variable-length last |
| 7 | `SELECT *` over big TOASTed columns | Fetching and decompressing what you don't use | Select only needed columns |
| 8 | Measuring with `pg_relation_size` only | Misses TOAST and indexes | `pg_total_relation_size` |
| 9 | Huge values updated often | Each update rewrites the whole value | Split into a separate table, or smaller documents |
| 10 | `fillfactor` 100 on update-heavy tables | No room for same-page (HOT) updates | 70–90 for those tables |

---

## Interview angles

- **Junior**: "What's a page in PostgreSQL?" → An 8 kB block: header, line pointers, tuples; the
  unit of disk I/O and caching.
- **Mid**: "Why did my table grow after an `UPDATE` of every row?" → MVCC writes new row versions;
  the old ones are dead tuples until `VACUUM` makes the space reusable; the file doesn't shrink.
- **Mid**: "What's TOAST?" → Compression and out-of-line storage for values that would make a row
  bigger than ~2 kB.
- **Senior**: "How would you estimate the size of a 500-million-row table before building it?" →
  Row header 24 + line pointer 4 + column sizes with alignment, rows per 8 kB page × fillfactor,
  plus indexes; then add headroom for bloat.
- **Senior**: "Heap vs clustered index storage: consequences?" → Secondary-index lookups,
  primary-key range scans, update costs, the effect of random keys; HOT updates and `CLUSTER` in
  PostgreSQL.

### 🏢 Reported in real interviews

- **Uber** (widely reported, and the subject of Uber's 2016 engineering post on moving from
  PostgreSQL to MySQL): "explain how PostgreSQL and MySQL store rows and indexes, and what that
  means for update-heavy tables". Parts 3 and 7.
- **Amazon, Google** (reported, storage/database teams): "estimate the storage needed for a table
  of N rows with these columns". Part 4.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| lock | A marker a session places on a row or table so that others can't change it at the same moment. | — | Day 86 |
| MVCC | Multi-Version Concurrency Control: PostgreSQL keeps old row versions so readers and writers don't block each other. | — | Day 84 |
| VACUUM / autovacuum | PostgreSQL’s clean-up process: it reclaims the space left by updated and deleted rows; autovacuum runs it automatically. | `SELECT relname, last_autovacuum FROM pg_stat_user_tables;` | Day 85 |
| transaction ID (`xmin`/`xmax`) | The number PostgreSQL gives each writing transaction; row versions record which ones created and replaced them. | `SELECT txid_current();` | Day 84 |
| HOT update | "Heap-only tuple": an update whose new version fits on the same page and changes no indexed column, so indexes aren't touched. | — | Day 84 |
| `CLUSTER` | A one-off rewrite of a table in the order of an index; not maintained afterwards. | — | Day 79 |
| `pg_repack` | An extension that removes bloat by rebuilding a table online, without `VACUUM FULL`'s long lock. | — | Day 85 |
| planner statistics | The row counts and value distributions PostgreSQL keeps to estimate query costs. | `SELECT relname, relpages FROM pg_class WHERE relname = 'orders';` | Day 78 |

---

## Practice

> **Available:** everything from Days 1–72, plus the big tables, the size functions, `ctid`,
> `pageinspect`, `pgstattuple`, `fillfactor`, `VACUUM`/`VACUUM FULL` on **lab** tables.
>
> **Not available:** `CREATE INDEX`, `EXPLAIN`.
>
> Never disable autovacuum, run `VACUUM FULL`, or change storage settings on `shopdb`'s real
> tables or the big tables.

### Section A — Drill (new concept only)

1. Show the heap size, index size and total size of `big_orders`.
2. How many rows per page does `big_orders` average?
3. Which page and item hold `big_orders` order 1,000,000?
4. Create a 3-row lab table and show its page header's `lower` and `upper`. Predict them for 4
   rows first.
5. Update one row of that table and show both versions with `heap_page_items`.
6. Show that `ctid` changes when a row is updated.
7. `pg_column_size` of `ROW(1::smallint, 1::bigint)` and `ROW(1::bigint, 1::smallint)`. Explain.
8. Order these columns for minimal padding: `active boolean, created_at timestamptz, code char(2),
   qty integer, price numeric, id bigint`.
9. `pg_column_size` of `repeat('x', 5000)` vs `octet_length`. Why?
10. Show the `attstorage` of every column of `big_events`.
11. Create a lab table, update every row twice without vacuuming, and show the page count after each
    step.
12. Show the effect of `VACUUM` on `pgstattuple`'s `dead_tuple_count` and `free_percent` for that
    table.

### Section B — Combination (with Days 01–72)

13. For each big table: rows, pages, rows per page, and average bytes per row (`pg_relation_size /
    rows`).
14. Of `big_orders`, how many rows have a `note`, and what's their average `pg_column_size(note)`?
15. Compare the size of `big_events.payload` (`jsonb`) per row with the same data as `text`
    (`payload::text`) on the first 1,000 events.
16. Using `ctid`, count how many `big_users` rows are on each of the first three pages.
17. Estimate (by arithmetic) the heap size of a table of 50 million rows `(id bigint, user_id
    bigint, amount integer, created_at timestamptz, status smallint)`, and check your formula with
    100,000 real rows.
18. Find the `shopdb` table with the most rows per page and the one with the fewest. Why?

### Section C — Recall (Days 58, 66, 70, 72)

19. (Day 72) An exclusion constraint so that a parking space can't have two overlapping
    reservations.
20. (Day 70) Create a domain for non-negative money and use it in a table.
21. (Day 66) Show that `'Straße'` uppercases differently under `C` and `de-x-icu`.
22. (Day 58) What's the difference between `ON DELETE CASCADE` and `ON DELETE SET NULL`?

### Section D — Challenge

23. A table of 200 million rows gets a nightly job that updates a `last_seen_at` column on 30% of
    rows. Its size keeps growing and queries get slower. Explain what's happening on disk and three
    things you'd change.
24. Why does a random `uuid` primary key hurt an InnoDB table more than a PostgreSQL table?
25. A colleague says "let's store PDFs in a `bytea` column, TOAST handles big values". What really
    happens, and what would you recommend?

---

## Solutions

### Section A

**1.**
```sql
SELECT pg_size_pretty(pg_relation_size('big_orders')) AS heap, pg_size_pretty(pg_indexes_size('big_orders')) AS indexes,
       pg_size_pretty(pg_total_relation_size('big_orders')) AS total;
```

```
  heap  | indexes | total
--------+---------+--------
 372 MB | 107 MB  | 480 MB
(1 row)
```

**2.**
```sql
SELECT round(5000000::numeric / (pg_relation_size('big_orders') / 8192), 1) AS rows_per_page;
```

```
 rows_per_page
---------------
         104.9
(1 row)
```

About 105: `big_orders` rows are smaller than `big_users` rows (shorter text, the notes compressed).

**3.**
```sql
SELECT ctid FROM big_orders WHERE order_id = 1000000;
```

```
   ctid
-----------
 (9532,74)
(1 row)
```

**4.**
```sql
CREATE EXTENSION pageinspect;
CREATE TABLE lab_p (id integer, label text) WITH (autovacuum_enabled = false);
INSERT INTO lab_p VALUES (1, 'a'), (2, 'b'), (3, 'c');
SELECT lower, upper FROM page_header(get_raw_page('lab_p', 0));
INSERT INTO lab_p VALUES (4, 'd');
SELECT lower, upper FROM page_header(get_raw_page('lab_p', 0));
```

```
CREATE EXTENSION
CREATE TABLE
INSERT 0 3
 lower | upper
-------+-------
    36 |  8096
(1 row)

INSERT 0 1
 lower | upper
-------+-------
    40 |  8064
(1 row)
```

Each row adds one 4-byte line pointer (`lower` + 4) and its tuple (`upper` − 32: a 24-byte header,
a 4-byte integer and a 2-byte text, aligned to 8).

**5.**
```sql
UPDATE lab_p SET label = 'B' WHERE id = 2;
SELECT lp, t_xmax <> 0 AS replaced, t_ctid FROM heap_page_items(get_raw_page('lab_p', 0));
```

```
UPDATE 1
 lp | replaced | t_ctid
----+----------+--------
  1 | f        | (0,1)
  2 | t        | (0,5)
  3 | f        | (0,3)
  4 | f        | (0,4)
  5 | f        | (0,5)
(5 rows)
```

**6.**
```sql
SELECT ctid FROM lab_p WHERE id = 3;
UPDATE lab_p SET label = 'C' WHERE id = 3;
SELECT ctid FROM lab_p WHERE id = 3;
DROP TABLE lab_p;
DROP EXTENSION pageinspect;
```

```
 ctid
-------
 (0,3)
(1 row)

UPDATE 1
 ctid
-------
 (0,6)
(1 row)

DROP TABLE
DROP EXTENSION
```

**7.**
```sql
SELECT pg_column_size(ROW(1::smallint, 1::bigint)) AS small_first, pg_column_size(ROW(1::bigint, 1::smallint)) AS big_first;
```

```
 small_first | big_first
-------------+-----------
          40 |        34
(1 row)
```

`smallint` then `bigint` needs 6 padding bytes so the `bigint` starts on an 8-byte boundary;
`bigint` then `smallint` needs none (trailing space isn't padded inside the value).

**8.** `id bigint, created_at timestamptz` (8-byte), `qty integer` (4), `active boolean` (1),
then variable-length `code char(2), price numeric`. (`char(n)` is variable-length storage in
PostgreSQL, despite the name.)

**9.**
```sql
SELECT octet_length(repeat('x', 5000)) AS characters, pg_column_size(repeat('x', 5000)) AS in_memory,
       pg_column_size(repeat('x', 5000)::text) AS same;
```

```
 characters | in_memory | same
------------+-----------+------
       5000 |      5004 | 5004
(1 row)
```

A value computed in a query isn't compressed yet: TOAST compression happens when a **row is
stored**. Store it in a table and `pg_column_size` of the column shows the compressed size.

**10.**
```sql
SELECT attname, attstorage FROM pg_attribute WHERE attrelid = 'big_events'::regclass AND attnum > 0 ORDER BY attnum;
```

```
   attname   | attstorage
-------------+------------
 event_id    | p
 user_id     | p
 event_type  | x
 occurred_at | p
 payload     | x
(5 rows)
```

**11.**
```sql
CREATE TABLE lab_u (id integer PRIMARY KEY, n integer NOT NULL) WITH (autovacuum_enabled = false);
INSERT INTO lab_u SELECT g, 0 FROM generate_series(1, 50000) AS g(g);
SELECT pg_relation_size('lab_u') / 8192 AS pages_start;
UPDATE lab_u SET n = n + 1;
SELECT pg_relation_size('lab_u') / 8192 AS after_first;
UPDATE lab_u SET n = n + 1;
SELECT pg_relation_size('lab_u') / 8192 AS after_second;
```

```
CREATE TABLE
INSERT 0 50000
 pages_start
-------------
         222
(1 row)

UPDATE 50000
 after_first
-------------
         443
(1 row)

UPDATE 50000
 after_second
--------------
          664
(1 row)
```

Three versions of every row: the table tripled.

**12.**
```sql
CREATE EXTENSION pgstattuple;
SELECT dead_tuple_count, round(free_percent) AS free_pct FROM pgstattuple('lab_u');
VACUUM lab_u;
SELECT dead_tuple_count, round(free_percent) AS free_pct FROM pgstattuple('lab_u');
DROP TABLE lab_u;
DROP EXTENSION pgstattuple;
```

```
CREATE EXTENSION
 dead_tuple_count | free_pct
------------------+----------
            50000 |       30
(1 row)

VACUUM
 dead_tuple_count | free_pct
------------------+----------
                0 |       67
(1 row)

DROP TABLE
DROP EXTENSION
```

### Section B

**13.**
```sql
SELECT relname, c.n AS rows, pg_relation_size(relname::regclass) / 8192 AS pages,
       round(c.n::numeric / (pg_relation_size(relname::regclass) / 8192), 1) AS rows_per_page,
       round(pg_relation_size(relname::regclass)::numeric / c.n, 1) AS bytes_per_row
FROM  (VALUES ('big_users', 1000000), ('big_orders', 5000000), ('big_events', 10000000)) AS c(relname, n)
ORDER BY relname;
```

```
  relname   |   rows   | pages  | rows_per_page | bytes_per_row
------------+----------+--------+---------------+---------------
 big_events | 10000000 | 166667 |          60.0 |         136.5
 big_orders |  5000000 |  47664 |         104.9 |          78.1
 big_users  |  1000000 |  11485 |          87.1 |          94.1
(3 rows)
```

**14.**
```sql
SELECT count(note) AS with_note, round(avg(pg_column_size(note)), 1) AS avg_stored_bytes FROM big_orders;
```

```
 with_note | avg_stored_bytes
-----------+------------------
    100000 |             78.0
(1 row)
```

**15.**
```sql
SELECT round(avg(pg_column_size(payload)), 1) AS jsonb_bytes, round(avg(pg_column_size(payload::text)), 1) AS text_bytes
FROM   big_events WHERE event_id <= 1000;
```

```
 jsonb_bytes | text_bytes
-------------+------------
        66.0 |       55.9
(1 row)
```

`jsonb` stores structure (offsets, types) along with the data, so for small documents it can be
larger than the text; the price buys fast access (Day 68).

**16.**
```sql
SELECT (ctid::text::point)[0]::integer AS page, count(*) AS rows
FROM   big_users WHERE user_id <= 300 GROUP BY 1 ORDER BY 1 LIMIT 3;
```

```
 page | rows
------+------
    0 |   96
    1 |   95
    2 |   95
(3 rows)
```

`ctid::text::point` is a common trick to read the page number: `(0,1)` looks like a point, and
`[0]` is its first coordinate.

**17.** Row: header 24 + `id` 8 + `user_id` 8 + `amount` 4 + padding 4 (so `created_at` starts on
8) + `created_at` 8 + `status` 2 = 58, aligned to 64, plus a 4-byte line pointer = 68 bytes.
Per page: (8192 − 24) / 68 ≈ 120 rows. 50,000,000 / 120 ≈ 416,700 pages × 8 kB ≈ **3.2 GB**.
Check:

```sql
CREATE TABLE lab_est (id bigint, user_id bigint, amount integer, created_at timestamptz, status smallint) WITH (autovacuum_enabled = false);
INSERT INTO lab_est SELECT g, g, g, TIMESTAMPTZ '2025-01-01 00:00+00', 1 FROM generate_series(1, 100000) AS g(g);
SELECT round(100000::numeric / (pg_relation_size('lab_est') / 8192), 1) AS rows_per_page,
       pg_size_pretty(pg_relation_size('lab_est') * 500) AS projected_50m;
DROP TABLE lab_est;
```

```
CREATE TABLE
INSERT 0 100000
 rows_per_page | projected_50m
---------------+---------------
         119.9 | 3258 MB
(1 row)

DROP TABLE
```

**18.**
```sql
SELECT t.name, t.rows, pg_relation_size(t.name::regclass) / 8192 AS pages
FROM  (VALUES ('order_items', (SELECT count(*) FROM order_items)), ('orders', (SELECT count(*) FROM orders)),
              ('payments', (SELECT count(*) FROM payments)), ('reviews', (SELECT count(*) FROM reviews)),
              ('products', (SELECT count(*) FROM products)), ('customers', (SELECT count(*) FROM customers))) AS t(name, rows)
ORDER  BY t.rows DESC;
```

```
    name     | rows | pages
-------------+------+-------
 order_items |  105 |     1
 orders      |   60 |     1
 payments    |   56 |     1
 reviews     |   36 |     1
 products    |   25 |     1
 customers   |   24 |     1
(6 rows)
```

Every `shopdb` table fits in **one page**, so "rows per page" is simply the row count. On tables
this small, page arithmetic is meaningless: one more reason Phase 9 needs the big tables.

### Section C

**19.**
```sql
CREATE EXTENSION btree_gist;
CREATE TABLE lab_parking (space_id integer NOT NULL, during tstzrange NOT NULL, EXCLUDE USING gist (space_id WITH =, during WITH &&));
INSERT INTO lab_parking VALUES (7, '[2025-03-10 08:00+00,2025-03-10 12:00+00)');
INSERT INTO lab_parking VALUES (7, '[2025-03-10 11:00+00,2025-03-10 13:00+00)');
```

```
CREATE EXTENSION
CREATE TABLE
INSERT 0 1
ERROR:  conflicting key value violates exclusion constraint "lab_parking_space_id_during_excl"
DETAIL:  Key (space_id, during)=(7, ["2025-03-10 11:00:00+00","2025-03-10 13:00:00+00")) conflicts with existing key (space_id, during)=(7, ["2025-03-10 08:00:00+00","2025-03-10 12:00:00+00")).
```

```sql
DROP TABLE lab_parking;
DROP EXTENSION btree_gist;
```

```
DROP TABLE
DROP EXTENSION
```

**20.**
```sql
CREATE DOMAIN lab_money_nn AS numeric(12,2) CHECK (VALUE >= 0);
CREATE TABLE lab_refunds (refund_id integer PRIMARY KEY, amount lab_money_nn NOT NULL);
INSERT INTO lab_refunds VALUES (1, 10.00);
INSERT INTO lab_refunds VALUES (2, -1);
```

```
CREATE DOMAIN
CREATE TABLE
INSERT 0 1
ERROR:  value for domain lab_money_nn violates check constraint "lab_money_nn_check"
```

```sql
DROP TABLE lab_refunds;
DROP DOMAIN lab_money_nn;
```

```
DROP TABLE
DROP DOMAIN
```

**21.**
```sql
SELECT upper('Straße') AS c_upper, upper('Straße' COLLATE "de-x-icu") AS icu_upper;
```

```
 c_upper | icu_upper
---------+-----------
 STRAßE  | STRASSE
(1 row)
```

**22.** Deleting the parent: `CASCADE` deletes the referencing children too; `SET NULL` keeps
them and sets their foreign-key column to `NULL` (the column must be nullable). Use `CASCADE` for
parts of the parent (order lines), `SET NULL` for optional links (an order's sales rep) (Day 57).

### Section D

**23.** Every updated row gets a new version and leaves a dead one, so 60 million dead tuples
appear each night. If autovacuum can't keep up (default settings are tuned for much smaller
tables), the free space isn't reclaimed before the next run and the table keeps growing; scans
read more pages, the cache holds fewer live rows, and every index gets new entries for each moved
row. Changes: (1) tune autovacuum for this table (lower scale factor, more workers or cost limit,
Day 85) so dead tuples are reclaimed between runs; (2) set `fillfactor` to ~80 and make sure
`last_seen_at` isn't indexed, so updates can be **HOT** (same page, no index changes); (3) update
only rows whose value really changes, in batches, or move the fast-changing column to a narrow
side table `(user_id, last_seen_at)` so each update writes a small row. A one-off `VACUUM FULL` or
`pg_repack` (Day 85) reclaims the existing bloat.

**24.** In InnoDB the table **is** the primary-key B+-tree, so a random key inserts the whole row
at a random position: random page reads, page splits across the entire table, half-empty pages,
and poor cache locality for all data. In PostgreSQL rows go into the heap wherever there's free
space (effectively appended), and only the primary-key **index** suffers from random inserts
(Day 71).

**25.** PDFs are mostly already compressed, so TOAST stores them out of line in 2 kB chunks in the
TOAST table. It works, but every backup and replica carries every byte, reads fetch and reassemble
whole files through the database, large rows strain memory, and a 1 GB limit per value applies.
Recommend object storage (S3 or similar) for the bytes, and a table holding metadata: storage key,
size, content type, a `sha256` checksum, owner and timestamps (Day 71, problem 24).

---

## Day 73 Checklist

- [ ] I've loaded `90_bigdata.sql` and checked the row counts
- [ ] I can explain why databases read and cache whole 8 kB pages
- [ ] I can measure heap, TOAST, index and total sizes, and compute rows per page
- [ ] I can describe a page's layout and a tuple's header
- [ ] I know `ctid` is a physical address that changes, and never an identifier
- [ ] I can explain why an `UPDATE` creates a new row version and leaves a dead tuple
- [ ] I can estimate row sizes, including alignment padding, and order columns to reduce it
- [ ] I can explain TOAST compression, out-of-line storage and storage strategies
- [ ] I can show bloat, and explain `VACUUM` vs `VACUUM FULL` and `fillfactor`
- [ ] I can compare PostgreSQL's heap with InnoDB's clustered storage

---

## What's next

**Day 74 — B-tree indexes.** Now that a table is "11,485 pages, read them all", an index is
"jump to the right page". Tomorrow: `CREATE INDEX`, how a B+-tree works (fan-out, height, page
splits), why `WHERE lower(email) = …` can't use an index on `email` (*sargability*), the order of
columns in a multi-column index, index-only scans, and `INCLUDE`.
