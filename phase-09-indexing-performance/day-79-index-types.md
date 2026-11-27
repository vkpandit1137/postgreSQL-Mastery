# Day 79 — Index Types and Index Techniques

> **Phase** 9 · Indexing & Performance
> **Level** Advanced
> **Time** 180 minutes
> **Prerequisites** Days 01–78
> **New concepts** access methods (`USING …`) and operator classes · **GIN**: inverted indexes for `tsvector`, `jsonb` (`jsonb_ops` vs `jsonb_path_ops`), arrays, trigrams (`pg_trgm`, `gin_trgm_ops`, `similarity`, `%`) · **GiST**: ranges, geometry, nearest-neighbour `ORDER BY … <->`, exclusion constraints · **SP-GiST**: space-partitioning (`inet`, points, text prefixes) · **BRIN**: block-range summaries for huge, naturally ordered tables · **hash** indexes · B-tree variants: **partial** (`WHERE`), **expression** (`lower(email)`), **covering** (`INCLUDE`), **unique** and partial unique, `text_pattern_ops` · `CREATE INDEX CONCURRENTLY` and invalid indexes · index bloat, `pgstatindex`, `REINDEX [CONCURRENTLY]` · `CLUSTER` · B-trees vs LSM-trees (Cassandra, RocksDB)

---

## Why this matters

A B-tree answers "equal to", "less than" and "sorted by". Many questions aren't like that: *which
documents contain this word?* *which JSON payloads have this key?* *which bookings overlap this
week?* *which email contains "77777"?* *what's the nearest store?* For each, PostgreSQL has an index
type built for it. And for B-trees themselves there are techniques that make an index 10× smaller
or turn a non-sargable query into an indexed one.

Today is a tour of PostgreSQL's index toolbox, each one measured on the big tables, ending with the
operational side: building indexes without downtime, index bloat, and why databases like Cassandra
use a completely different structure.

> Plans in this file are 👀 peeks you can now read fully (Days 75–78). Statistics on the big tables
> are sampled, so your estimates may differ slightly; row counts, sizes and plan shapes match.

---

## Part 1 — Access methods and operator classes

```sql
SELECT amname, amtype FROM pg_am WHERE amtype = 'i' ORDER BY amname;
```

```
 amname | amtype
--------+--------
 brin   | i
 btree  | i
 gin    | i
 gist   | i
 hash   | i
 spgist | i
(6 rows)
```

`CREATE INDEX … USING gin (…)` picks the **access method** (B-tree is the default). Each method
works with **operator classes**: the set of operators an index supports for a type. The same
column can be indexed differently depending on which operators your queries use (`jsonb_ops` vs
`jsonb_path_ops`, `text_ops` vs `text_pattern_ops`).

---

## Part 2 — GIN: "which rows contain this?"

A **GIN** (generalized inverted index) stores, for each **element** (a word, a JSON key/value, an
array element, a trigram), the list of rows containing it: like the index at the back of a book.

### `jsonb`

```sql
CREATE INDEX big_events_payload_gin ON big_events USING gin (payload jsonb_path_ops);
SELECT pg_size_pretty(pg_relation_size('big_events_payload_gin')) AS gin_size;
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT count(*) FROM big_events WHERE payload @> '{"session": "S12345"}';
DROP INDEX big_events_payload_gin;
```

```
CREATE INDEX
 gin_size
----------
 75 MB
(1 row)

                                    QUERY PLAN
----------------------------------------------------------------------------------
 Aggregate (actual rows=1 loops=1)
   ->  Bitmap Heap Scan on big_events (actual rows=37 loops=1)
         Recheck Cond: (payload @> '{"session": "S12345"}'::jsonb)
         Heap Blocks: exact=2
         ->  Bitmap Index Scan on big_events_payload_gin (actual rows=37 loops=1)
               Index Cond: (payload @> '{"session": "S12345"}'::jsonb)
(6 rows)

DROP INDEX
```

37 events of 10 million, from **2 heap pages**. `jsonb_path_ops` supports `@>` (and JSON path
`@?`/`@@`) and is smaller; the default `jsonb_ops` also supports the key-existence operators
`?`, `?|`, `?&` (Day 68).

### Full-text search and arrays

The same structure indexes a `tsvector` (each lexeme → rows, Day 67) and an array (each element →
rows: `tags @> ARRAY['x']`, `tags && …`, Day 69): `CREATE INDEX … USING gin (to_tsvector('english',
body))`, `CREATE INDEX … USING gin (tags)`.

### Trigrams: `LIKE '%…%'` and typo tolerance

The `pg_trgm` extension splits text into **trigrams** (3-character pieces), which a GIN index can
search. It makes leading-wildcard `LIKE`/`ILIKE` and regex indexable (Day 74 said they weren't):

```sql
CREATE EXTENSION pg_trgm;
SELECT show_trgm('user7') AS trigrams, similarity('battery', 'baterry') AS similarity, 'baterry' % 'battery' AS similar_enough;
```

```
CREATE EXTENSION
            trigrams             | similarity | similar_enough
---------------------------------+------------+----------------
 {"  u"," us",er7,"r7 ",ser,use} | 0.45454547 | t
(1 row)
```

```sql
CREATE INDEX big_users_email_trgm ON big_users USING gin (email gin_trgm_ops);
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT user_id FROM big_users WHERE email LIKE '%77777@%';
SELECT pg_size_pretty(pg_relation_size('big_users_email_trgm')) AS trgm_size;
DROP INDEX big_users_email_trgm;
DROP EXTENSION pg_trgm;
```

```
CREATE INDEX
                                 QUERY PLAN
----------------------------------------------------------------------------
 Bitmap Heap Scan on big_users (actual rows=10 loops=1)
   Recheck Cond: (email ~~ '%77777@%'::text)
   Rows Removed by Index Recheck: 999
   Heap Blocks: exact=1009
   ->  Bitmap Index Scan on big_users_email_trgm (actual rows=1009 loops=1)
         Index Cond: (email ~~ '%77777@%'::text)
(6 rows)

 trgm_size
-----------
 33 MB
(1 row)

DROP INDEX
DROP EXTENSION
```

The index found 1,009 candidate rows sharing the pattern's trigrams; the recheck kept the 10 that
really match. Without it: a scan of a million rows. `similarity` and `%` give typo-tolerant search
(Day 67's "did you mean").

**GIN trade-offs:** excellent for "contains" queries; slower to update (one row adds many entries;
PostgreSQL buffers new entries in a *pending list* and merges them later) and larger than a B-tree
on the same column. Best for data that's read far more than it's written.

---

## Part 3 — GiST and SP-GiST: overlap, containment, nearest neighbour

**GiST** (generalized search tree) indexes values that **overlap** or **contain** each other:
ranges, geometric shapes, network ranges. It's what exclusion constraints are built on (Day 70).

```sql
CREATE TABLE lab_stays (id integer PRIMARY KEY, room integer NOT NULL, stay daterange NOT NULL) WITH (autovacuum_enabled = false);
INSERT INTO lab_stays SELECT g, g % 50, daterange(DATE '2024-01-01' + (g / 50) * 3, DATE '2024-01-01' + (g / 50) * 3 + 3)
FROM   generate_series(1, 30000) AS g(g);
CREATE INDEX lab_stays_stay ON lab_stays USING gist (stay);
ANALYZE lab_stays;
EXPLAIN (COSTS OFF) SELECT count(*) FROM lab_stays WHERE stay && daterange('2025-01-01', '2025-01-05');
SELECT count(*) FROM lab_stays WHERE stay && daterange('2025-01-01', '2025-01-05');
DROP TABLE lab_stays;
```

```
CREATE TABLE
INSERT 0 30000
CREATE INDEX
ANALYZE
                                QUERY PLAN
--------------------------------------------------------------------------
 Aggregate
   ->  Bitmap Heap Scan on lab_stays
         Recheck Cond: (stay && '[2025-01-01,2025-01-05)'::daterange)
         ->  Bitmap Index Scan on lab_stays_stay
               Index Cond: (stay && '[2025-01-01,2025-01-05)'::daterange)
(5 rows)

 count
-------
   100
(1 row)

DROP TABLE
```

GiST also answers **nearest-neighbour** queries, `ORDER BY value <-> target LIMIT n`, without
computing the distance to every row:

```sql
CREATE TABLE lab_points (id integer PRIMARY KEY, p point NOT NULL) WITH (autovacuum_enabled = false);
INSERT INTO lab_points SELECT g, point(g % 173, g % 211) FROM generate_series(1, 30000) AS g(g);
CREATE INDEX lab_points_p ON lab_points USING gist (p);
ANALYZE lab_points;
EXPLAIN (COSTS OFF) SELECT id, p FROM lab_points ORDER BY p <-> point(50, 50) LIMIT 3;
SELECT id, p, round((p <-> point(50, 50))::numeric, 3) AS distance FROM lab_points ORDER BY p <-> point(50, 50), id LIMIT 3;
DROP TABLE lab_points;
```

```
CREATE TABLE
INSERT 0 30000
CREATE INDEX
ANALYZE
                    QUERY PLAN
---------------------------------------------------
 Limit
   ->  Index Scan using lab_points_p on lab_points
         Order By: (p <-> '(50,50)'::point)
(3 rows)

  id  |    p    | distance
------+---------+----------
   50 | (50,50) |    0.000
 8700 | (50,49) |    1.000
 8701 | (51,50) |    1.000
(3 rows)

DROP TABLE
```

`Order By: (p <-> …)` inside the index scan: the index walks outward from the target. (Real
location search uses PostGIS, Day 103, on the same GiST machinery.)

**SP-GiST** (space-partitioned GiST) suits data that divides into non-overlapping regions: IP
networks, points (quadtrees), text prefixes (radix trees):

```sql
CREATE TABLE lab_hosts (id integer PRIMARY KEY, ip inet NOT NULL) WITH (autovacuum_enabled = false);
INSERT INTO lab_hosts SELECT g, ('10.' || (g / 65536) % 256 || '.' || (g / 256) % 256 || '.' || g % 256)::inet
FROM   generate_series(1, 30000) AS g(g);
CREATE INDEX lab_hosts_ip ON lab_hosts USING spgist (ip);
ANALYZE lab_hosts;
EXPLAIN (COSTS OFF) SELECT count(*) FROM lab_hosts WHERE ip << '10.0.42.0/24';
SELECT count(*) FROM lab_hosts WHERE ip << '10.0.42.0/24';
DROP TABLE lab_hosts;
```

```
CREATE TABLE
INSERT 0 30000
CREATE INDEX
ANALYZE
                       QUERY PLAN
--------------------------------------------------------
 Aggregate
   ->  Bitmap Heap Scan on lab_hosts
         Recheck Cond: (ip << '10.0.42.0/24'::inet)
         ->  Bitmap Index Scan on lab_hosts_ip
               Index Cond: (ip << '10.0.42.0/24'::inet)
(5 rows)

 count
-------
   256
(1 row)

DROP TABLE
```

Day 71's "is this IP in an allowed subnet?" on a big table, indexed.

---

## Part 4 — BRIN: tiny indexes for huge, ordered tables

A **BRIN** (block range index) stores, for each range of table pages (128 by default), only the
**minimum and maximum** value in it. It can't find a row; it can rule out page ranges. On a column
that follows the physical order, that's enough:

```sql
CREATE INDEX big_events_time_brin ON big_events USING brin (occurred_at);
CREATE INDEX big_events_time_btree ON big_events (occurred_at);
SELECT pg_size_pretty(pg_relation_size('big_events_time_brin')) AS brin, pg_size_pretty(pg_relation_size('big_events_time_btree')) AS btree;
DROP INDEX big_events_time_btree;
```

```
CREATE INDEX
CREATE INDEX
 brin  | btree
-------+--------
 56 kB | 214 MB
(1 row)

DROP INDEX
```

**56 kB vs 214 MB**: about 4,000 times smaller.

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT count(*) FROM big_events WHERE occurred_at >= '2024-02-01' AND occurred_at < '2024-02-02';
DROP INDEX big_events_time_brin;
```

```
                                                                               QUERY PLAN
------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate (actual rows=1 loops=1)
   ->  Bitmap Heap Scan on big_events (actual rows=28800 loops=1)
         Recheck Cond: ((occurred_at >= '2024-02-01 00:00:00+00'::timestamp with time zone) AND (occurred_at < '2024-02-02 00:00:00+00'::timestamp with time zone))
         Rows Removed by Index Recheck: 1920
         Heap Blocks: lossy=512
         ->  Bitmap Index Scan on big_events_time_brin (actual rows=5120 loops=1)
               Index Cond: ((occurred_at >= '2024-02-01 00:00:00+00'::timestamp with time zone) AND (occurred_at < '2024-02-02 00:00:00+00'::timestamp with time zone))
(7 rows)

DROP INDEX
```

The index pointed to 4 page ranges (`lossy=512` pages = 4 × 128); reading them and rechecking each
row (`Rows Removed by Index Recheck: 1920`) found the day's 28,800 events. On a column **without**
physical order, BRIN is useless, because every range spans every value:

```sql
CREATE INDEX big_users_signup_brin ON big_users USING brin (signup_at);
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_users WHERE signup_at >= '2024-03-10' AND signup_at < '2024-03-11';
DROP INDEX big_users_signup_brin;
```

```
CREATE INDEX
                                                                              QUERY PLAN
----------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Finalize Aggregate
   ->  Gather
         Workers Planned: 2
         ->  Partial Aggregate
               ->  Parallel Seq Scan on big_users
                     Filter: ((signup_at >= '2024-03-10 00:00:00+00'::timestamp with time zone) AND (signup_at < '2024-03-11 00:00:00+00'::timestamp with time zone))
(6 rows)

DROP INDEX
```

> BRIN is the index for **append-only time series**: logs, events, sensor readings, audit trails.
> Huge tables, tiny index, almost no write overhead. Check `pg_stats.correlation` (Day 77) first: it
> must be close to 1 (or −1).

---

## Part 5 — Hash indexes

A hash index stores a hash of each value: it supports **only `=`**:

```sql
CREATE INDEX big_users_email_hash ON big_users USING hash (email);
CREATE INDEX big_users_email_btree ON big_users (email);
SELECT pg_size_pretty(pg_relation_size('big_users_email_hash')) AS hash, pg_size_pretty(pg_relation_size('big_users_email_btree')) AS btree;
DROP INDEX big_users_email_btree;
EXPLAIN (COSTS OFF) SELECT user_id FROM big_users WHERE email = 'user7@example.com';
EXPLAIN (COSTS OFF) SELECT user_id FROM big_users WHERE email > 'user99999';
DROP INDEX big_users_email_hash;
```

```
CREATE INDEX
CREATE INDEX
 hash  | btree
-------+-------
 32 MB | 39 MB
(1 row)

DROP INDEX
                     QUERY PLAN
----------------------------------------------------
 Index Scan using big_users_email_hash on big_users
   Index Cond: (email = 'user7@example.com'::text)
(2 rows)

                 QUERY PLAN
---------------------------------------------
 Gather
   Workers Planned: 2
   ->  Parallel Seq Scan on big_users
         Filter: (email > 'user99999'::text)
(4 rows)

DROP INDEX
```

Somewhat smaller for long keys, equality only, no ordering, no uniqueness. (They're crash-safe since
PostgreSQL 10; before that they weren't written to the WAL.) A B-tree is almost always the better
default; hash indexes are a niche choice for very long values compared only for equality.

---

## Part 6 — B-tree techniques

### Partial indexes

Index only the rows queries ask about:

```sql
CREATE INDEX big_orders_pending_idx ON big_orders (placed_at) WHERE status = 'pending';
CREATE INDEX big_orders_status_placed_idx ON big_orders (status, placed_at);
SELECT pg_size_pretty(pg_relation_size('big_orders_pending_idx')) AS partial, pg_size_pretty(pg_relation_size('big_orders_status_placed_idx')) AS full_index;
DROP INDEX big_orders_status_placed_idx;
EXPLAIN (COSTS OFF) SELECT order_id FROM big_orders WHERE status = 'pending' AND placed_at >= '2025-06-01';
EXPLAIN (COSTS OFF) SELECT order_id FROM big_orders WHERE status = 'shipped' AND placed_at >= '2025-06-01';
DROP INDEX big_orders_pending_idx;
```

```
CREATE INDEX
CREATE INDEX
 partial | full_index
---------+------------
 5880 kB | 75 MB
(1 row)

DROP INDEX
                                                     QUERY PLAN
--------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_orders
   Recheck Cond: ((placed_at >= '2025-06-01 00:00:00+00'::timestamp with time zone) AND (status = 'pending'::text))
   ->  Bitmap Index Scan on big_orders_pending_idx
         Index Cond: (placed_at >= '2025-06-01 00:00:00+00'::timestamp with time zone)
(4 rows)

                                                     QUERY PLAN
--------------------------------------------------------------------------------------------------------------------
 Gather
   Workers Planned: 2
   ->  Parallel Seq Scan on big_orders
         Filter: ((placed_at >= '2025-06-01 00:00:00+00'::timestamp with time zone) AND (status = 'shipped'::text))
(4 rows)

DROP INDEX
```

A 13× smaller index for the "pending orders" work queue. It's used only when the query's `WHERE`
implies the index's (`status = 'pending'`); for `shipped`, it can't help. Partial indexes are the
answer to Day 74's "low-selectivity column": index the rare value, not the column.

### Partial **unique** indexes

The fix promised on Days 64–65: "at most one active subscription per user", "one current price per
course":

```sql
CREATE TABLE lab_subscriptions (id integer PRIMARY KEY, user_id integer NOT NULL, active boolean NOT NULL);
CREATE UNIQUE INDEX lab_subscriptions_one_active ON lab_subscriptions (user_id) WHERE active;
INSERT INTO lab_subscriptions VALUES (1, 7, false), (2, 7, false), (3, 7, true);
INSERT INTO lab_subscriptions VALUES (4, 7, true);
```

```
CREATE TABLE
CREATE INDEX
INSERT 0 3
ERROR:  duplicate key value violates unique constraint "lab_subscriptions_one_active"
DETAIL:  Key (user_id)=(7) already exists.
```

```sql
DROP TABLE lab_subscriptions;
```

```
DROP TABLE
```

Any number of inactive rows; a second **active** one is rejected. A plain `UNIQUE` constraint can't
express that.

### Expression indexes

Index the expression the query uses (Day 74, Part 4):

```sql
CREATE INDEX big_users_lower_email_idx ON big_users (lower(email));
EXPLAIN (COSTS OFF) SELECT user_id FROM big_users WHERE lower(email) = 'user777@example.com';
DROP INDEX big_users_lower_email_idx;
```

```
CREATE INDEX
                            QUERY PLAN
------------------------------------------------------------------
 Bitmap Heap Scan on big_users
   Recheck Cond: (lower(email) = 'user777@example.com'::text)
   ->  Bitmap Index Scan on big_users_lower_email_idx
         Index Cond: (lower(email) = 'user777@example.com'::text)
(4 rows)

DROP INDEX
```

The query must use **exactly** the indexed expression. An expression index also gets its own
statistics (Day 78), fixing the 0.5% default estimate. Combined with `UNIQUE`, it's Day 66's design
(d): `CREATE UNIQUE INDEX … ON accounts (lower(email))` for case-insensitive uniqueness.

### `text_pattern_ops`: prefix `LIKE` under a locale collation

In `shopdb` (collation `C`) a plain B-tree serves `LIKE 'abc%'`. Under a linguistic collation it
can't, because sort order and byte-prefix order differ:

```sql
CREATE TABLE lab_words (w text COLLATE "en-x-icu");
INSERT INTO lab_words SELECT 'word' || g FROM generate_series(1, 30000) AS g(g);
CREATE INDEX lab_words_w ON lab_words (w);
ANALYZE lab_words;
EXPLAIN (COSTS OFF) SELECT * FROM lab_words WHERE w LIKE 'word123%';
CREATE INDEX lab_words_w_pattern ON lab_words (w text_pattern_ops);
EXPLAIN (COSTS OFF) SELECT * FROM lab_words WHERE w LIKE 'word123%';
DROP TABLE lab_words;
```

```
CREATE TABLE
INSERT 0 30000
CREATE INDEX
ANALYZE
            QUERY PLAN
-----------------------------------
 Seq Scan on lab_words
   Filter: (w ~~ 'word123%'::text)
(2 rows)

CREATE INDEX
                              QUERY PLAN
----------------------------------------------------------------------
 Index Only Scan using lab_words_w_pattern on lab_words
   Index Cond: ((w ~>=~ 'word123'::text) AND (w ~<~ 'word124'::text))
   Filter: (w ~~ 'word123%'::text)
(3 rows)

DROP TABLE
```

`text_pattern_ops` compares by bytes (`~>=~`, `~<~`), so prefix ranges work, but it **can't** serve
`ORDER BY` or `<` under the column's collation: keep both indexes if you need both.

### Unique and covering

Every `UNIQUE` and primary-key constraint is a unique B-tree index; `CREATE UNIQUE INDEX` makes one
directly (and allows partial and expression forms constraints can't). `INCLUDE` makes covering
indexes (Day 74).

---

## Part 7 — Operating indexes

### Building without blocking: `CONCURRENTLY`

`CREATE INDEX` blocks writes to the table until it finishes (Day 74). `CREATE INDEX CONCURRENTLY`
doesn't: it scans the table twice and waits for running transactions, taking longer but letting
inserts, updates and deletes continue. The catch: if it fails, it leaves an **invalid** index
behind.

```sql
CREATE EXTENSION pgstattuple;
CREATE TABLE lab_idx (id integer, v integer) WITH (autovacuum_enabled = false);
INSERT INTO lab_idx SELECT g, g FROM generate_series(1, 100000) AS g(g);
INSERT INTO lab_idx VALUES (1, 1);
CREATE UNIQUE INDEX CONCURRENTLY lab_idx_id_uniq ON lab_idx (id);
```

```
CREATE EXTENSION
CREATE TABLE
INSERT 0 100000
INSERT 0 1
ERROR:  could not create unique index "lab_idx_id_uniq"
DETAIL:  Key (id)=(1) is duplicated.
```

```sql
SELECT indexrelid::regclass AS index, indisvalid FROM pg_index WHERE indrelid = 'lab_idx'::regclass;
```

```
      index      | indisvalid
-----------------+------------
 lab_idx_id_uniq | f
(1 row)
```

The duplicate made the build fail, but the index **exists**, marked `INVALID` (`\d lab_idx` shows
it too). It isn't used for queries, but it's still **maintained on every write**. Drop it (or fix the
data and `REINDEX` it):

```sql
DROP INDEX lab_idx_id_uniq;
CREATE INDEX CONCURRENTLY lab_idx_id ON lab_idx (id);
SELECT indexrelid::regclass AS index, indisvalid FROM pg_index WHERE indrelid = 'lab_idx'::regclass;
```

```
DROP INDEX
CREATE INDEX
   index    | indisvalid
------------+------------
 lab_idx_id | t
(1 row)
```

`CONCURRENTLY` can't run inside a transaction block (Day 82), and migration tools must handle a
failed build (Day 62's playbook: check for invalid indexes after every concurrent build).

### Index bloat and `REINDEX`

Updates add new index entries; vacuum removes dead ones but rarely shrinks the index. After heavy
updates an index can be mostly empty space:

```sql
CREATE INDEX lab_idx_v ON lab_idx (v);
SELECT pg_relation_size('lab_idx_v') / 8192 AS pages, round(avg_leaf_density) AS leaf_density_pct FROM pgstatindex('lab_idx_v');
UPDATE lab_idx SET v = v + 1;
UPDATE lab_idx SET v = v + 1;
VACUUM lab_idx;
SELECT pg_relation_size('lab_idx_v') / 8192 AS pages, round(avg_leaf_density) AS leaf_density_pct FROM pgstatindex('lab_idx_v');
```

```
CREATE INDEX
 pages | leaf_density_pct
-------+------------------
   276 |               90
(1 row)

UPDATE 100001
UPDATE 100001
VACUUM
 pages | leaf_density_pct
-------+------------------
   825 |               30
(1 row)
```

Three times the pages, leaves only 30% full. `REINDEX` rebuilds it compactly; `REINDEX …
CONCURRENTLY` (PostgreSQL 12+) does it without blocking writes:

```sql
REINDEX INDEX CONCURRENTLY lab_idx_v;
SELECT pg_relation_size('lab_idx_v') / 8192 AS pages, round(avg_leaf_density) AS leaf_density_pct FROM pgstatindex('lab_idx_v');
DROP TABLE lab_idx;
DROP EXTENSION pgstattuple;
```

```
REINDEX
 pages | leaf_density_pct
-------+------------------
   276 |               90
(1 row)

DROP TABLE
DROP EXTENSION
```

`REINDEX` is also the fix for Day 66's collation-version change and for indexes left invalid.

### `CLUSTER`: physically reorder a table

Day 77 showed that correlation decides between index and bitmap scans. `CLUSTER` rewrites a table in
an index's order:

```sql
CREATE TABLE lab_scatter (id integer PRIMARY KEY, k integer NOT NULL) WITH (autovacuum_enabled = false);
INSERT INTO lab_scatter SELECT g, (g * 7919) % 30000 FROM generate_series(1, 30000) AS g(g);
CREATE INDEX lab_scatter_k ON lab_scatter (k);
ANALYZE lab_scatter;
SELECT round(correlation::numeric, 3) AS before FROM pg_stats WHERE tablename = 'lab_scatter' AND attname = 'k';
CLUSTER lab_scatter USING lab_scatter_k;
ANALYZE lab_scatter;
SELECT round(correlation::numeric, 3) AS after FROM pg_stats WHERE tablename = 'lab_scatter' AND attname = 'k';
DROP TABLE lab_scatter;
```

```
CREATE TABLE
INSERT 0 30000
CREATE INDEX
ANALYZE
 before
--------
  0.000
(1 row)

CLUSTER
ANALYZE
 after
-------
 1.000
(1 row)

DROP TABLE
```

From 0 to 1. But `CLUSTER` takes an `ACCESS EXCLUSIVE` lock for the whole rewrite (like `VACUUM
FULL`, Day 73), and the order isn't maintained: new rows go wherever there's space. It's a
maintenance-window operation, unlike InnoDB, where the table **is** always ordered (Day 73).

---

## Part 8 — B-trees vs LSM-trees

PostgreSQL, MySQL, Oracle and SQL Server index with B-trees: data is updated **in place** (or, in
PostgreSQL, a new version is written next to the old) in sorted pages. Write-heavy stores like
**Cassandra, ScyllaDB, RocksDB, LevelDB** (and HBase, and parts of many cloud databases) use
**LSM-trees** (log-structured merge trees):

1. Writes go to an in-memory sorted table (the *memtable*) and a sequential log.
2. When the memtable is full, it's written to disk as an immutable sorted file (an *SSTable*).
3. Background **compaction** merges SSTables, discarding overwritten and deleted values.
4. A read may check the memtable and several SSTables, helped by **Bloom filters** (a compact
   "definitely not here" test per file).

| | B-tree | LSM-tree |
|---|---|---|
| Writes | random page writes, in place | sequential appends: very fast |
| Reads | one tree descent | possibly several files (Bloom filters help) |
| Space | page splits leave free space | duplicates until compaction |
| Background work | vacuum (PostgreSQL) | compaction (can cause write stalls) |
| Good for | mixed reads/writes, range scans, transactions | very high write rates, time series, key-value |

In the terms of the RUM conjecture: you can optimise two of **R**ead cost, **U**pdate cost and
**M**emory/space overhead, not all three. B-trees favour reads; LSM-trees favour writes.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | B-tree for `@>`, `&&`, `LIKE '%x%'` | Not usable | GIN / GiST / trigram |
| 2 | GIN on a write-heavy column | Slow writes, big index | Only where reads dominate |
| 3 | BRIN on an unordered column | Never helps | Check correlation first |
| 4 | Partial index with a different `WHERE` in the query | Index not used | The query must imply the index predicate |
| 5 | Expression index with a slightly different expression | Not used | Use exactly the same expression |
| 6 | `LIKE 'x%'` under a locale collation | Plain B-tree unusable | `text_pattern_ops` |
| 7 | Failed `CREATE INDEX CONCURRENTLY` | Invalid index, still maintained | Check `indisvalid`; drop or `REINDEX` |
| 8 | Ignoring index bloat | Big, slow indexes after heavy updates | `pgstatindex`; `REINDEX CONCURRENTLY` |
| 9 | Expecting `CLUSTER` to keep order | Correlation decays with new rows | Re-run in maintenance windows, or accept it |
| 10 | Hash index expected to sort or be unique | Equality only | B-tree |

---

## Interview angles

- **Junior**: "What index would you use for full-text search or `jsonb` containment?" → GIN.
- **Mid**: "What's a partial index and when is it useful?" → An index over rows matching a
  predicate: work queues, rare values, partial uniqueness.
- **Mid**: "When would you use BRIN?" → Huge append-only tables ordered by the indexed column (time
  series); tiny, cheap to maintain, useless otherwise.
- **Senior**: "How do you add an index to a busy 1 TB table safely?" → `CREATE INDEX CONCURRENTLY`,
  monitor, check `indisvalid`, retry or drop on failure; set `lock_timeout` (Day 62).
- **Senior**: "B-tree vs LSM-tree?" → In-place sorted pages vs memtable + immutable SSTables +
  compaction; read vs write optimisation; Bloom filters; the RUM trade-off.

### 🏢 Reported in real interviews

- **Google, Meta, Amazon** (widely reported, storage/database rounds): "B-tree vs LSM-tree: which and
  why?" Part 8.
- **GitLab, Heroku, Instacart** (reported, backend; GitLab's handbook documents concurrent index
  creation in migrations): "how do you add an index without downtime, and what can go wrong?" Part 7.
- **Uber, Airbnb** (reported): "design search for addresses with typos" → trigram GIN indexes
  (Part 2), and "nearest available driver" → GiST/PostGIS nearest-neighbour (Part 3).

---

### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| transaction block | Statements between `BEGIN` and `COMMIT` that succeed or fail together; `CONCURRENTLY` can't run inside one. | — | Day 82 |
| partitioning | Splitting a big table into child tables by a key such as time, so old data drops instantly. | — | Day 102 |
| PostGIS | The geospatial extension: geometry types, spatial functions and GiST indexes for real maps. | `SELECT name FROM pg_available_extensions WHERE name = 'postgis';` | Day 103 |
| write-ahead log (WAL) | The journal of every change; hash indexes are written to it since PostgreSQL 10. | `SELECT pg_current_wal_lsn();` | Day 100 |
| `pg_stat_user_indexes` | How often each index has been scanned: the way to find unused indexes. | `SELECT indexrelname, idx_scan FROM pg_stat_user_indexes LIMIT 3;` | Day 104 |

## Practice

> **Available:** everything from Days 1–78, plus every index type and technique above, `pg_trgm`,
> `pgstattuple`/`pgstatindex`, `REINDEX`, `CLUSTER` on **lab** tables.
>
> **Drop every index, extension and lab table you create.** Never `CLUSTER` or `VACUUM FULL` the big
> tables (they lock them for minutes).

### Section A — Drill (new concept only)

1. List the index access methods installed.
2. Create a GIN index on `big_events.payload` with the default `jsonb_ops` and find events whose payload
   has `"device": "tablet"` and `"value": 7`. Compare its size with `jsonb_path_ops`.
3. With that index, can `payload ? 'session'` use it? And with `jsonb_path_ops`?
4. With `pg_trgm`, show the similarity between `'postgres'` and `'postgersql'`.
5. Create a trigram index and find users whose email contains `'99999'`. How many?
6. Create a GiST index on a lab table of `int4range`s and find those containing 500.
7. Find the 2 lab points nearest to `(100, 100)` with a GiST index.
8. Compare the sizes of a BRIN and a B-tree on `big_events.event_id`.
9. Show that a BRIN index on `big_orders.placed_at` isn't useful, using `pg_stats.correlation`.
10. Create a partial index for cancelled orders and show the plan for "cancelled orders in May 2025".
11. Enforce "at most one primary address per customer" with a partial unique index on a lab table.
12. Show the leaf density of a fresh B-tree with `pgstatindex`.

### Section B — Combination (with Days 01–78)

13. A work queue: `big_orders` with status `pending` processed oldest first. Design the index, show
    the plan for "the 10 oldest pending orders", and compare its size to a full `(status, placed_at)`
    index.
14. Make `lower(email)` lookups on `big_users` fast and case-insensitively unique. (Check: are the
    emails already unique in lower case?)
15. Index `big_events.payload ->> 'device'` with an expression index and 👀 compare the plan of
    `payload ->> 'device' = 'tablet' AND event_id < 1000` before and after.
16. Copy `reviews` into a lab table, give it a GIN index on the same expression as Day 67's queries,
    and 👀 check whether the 36-row table uses it. Why not, and does it matter?
17. Measure index bloat on a lab index after deleting 90% of rows and vacuuming. Does `VACUUM` shrink
    the index? Does `REINDEX`?
18. Show that a failed `CREATE INDEX CONCURRENTLY` leaves an invalid index, and write the query that
    finds all invalid indexes in a database.

### Section C — Recall (Days 64, 72, 76, 78)

19. (Day 78) Why does `WHERE lower(email) = …` get a 0.5% estimate, and what fixes it?
20. (Day 76) What does `Heap Blocks: lossy=…` mean?
21. (Day 72) Write the exclusion constraint that stops overlapping room bookings, and name the index
    type it uses.
22. (Day 64) Why is "one current price per course" hard to enforce with a plain `UNIQUE` constraint?

### Section D — Challenge

23. An `events` table gets 50,000 inserts per second and is queried by time range and by
    `user_id`. Which indexes would you create, of which types, and why?
24. Explain why a GIN index makes `INSERT`s slower than a B-tree on the same `tsvector`, and one
    setting or technique that mitigates it.
25. A team wants to switch their write-heavy event store from PostgreSQL to Cassandra "because LSM
    trees are faster". What do they gain, and what do they give up?

---

## Solutions

### Section A

**1.** Part 1's query: `brin`, `btree`, `gin`, `gist`, `hash`, `spgist`.

**2.**
```sql
CREATE INDEX big_events_payload_ops ON big_events USING gin (payload);
SELECT count(*) FROM big_events WHERE payload @> '{"device": "tablet", "value": 7}';
SELECT pg_size_pretty(pg_relation_size('big_events_payload_ops')) AS jsonb_ops_size;
```

```
CREATE INDEX
 count
-------
  3333
(1 row)

 jsonb_ops_size
----------------
 117 MB
(1 row)
```

`jsonb_ops` indexes every key and value separately, so it's larger than `jsonb_path_ops` (75 MB in
Part 2).

**3.**
```sql
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_events WHERE payload ? 'session';
DROP INDEX big_events_payload_ops;
```

```
                       QUERY PLAN
---------------------------------------------------------
 Finalize Aggregate
   ->  Gather
         Workers Planned: 2
         ->  Partial Aggregate
               ->  Parallel Seq Scan on big_events
                     Filter: (payload ? 'session'::text)
(6 rows)

DROP INDEX
```

The default operator class supports `?`; the planner may still prefer a scan because every event has
a `session` key (it matches all rows). `jsonb_path_ops` doesn't support `?` at all.

**4.**
```sql
CREATE EXTENSION pg_trgm;
SELECT round(similarity('postgres', 'postgersql')::numeric, 3) AS similarity;
```

```
CREATE EXTENSION
 similarity
------------
      0.333
(1 row)
```

**5.**
```sql
CREATE INDEX big_users_email_trgm ON big_users USING gin (email gin_trgm_ops);
SELECT count(*) FROM big_users WHERE email LIKE '%99999%';
DROP INDEX big_users_email_trgm;
DROP EXTENSION pg_trgm;
```

```
CREATE INDEX
 count
-------
    19
(1 row)

DROP INDEX
DROP EXTENSION
```

**6.**
```sql
CREATE TABLE lab_r6 (id integer PRIMARY KEY, r int4range NOT NULL);
INSERT INTO lab_r6 SELECT g, int4range(g * 10, g * 10 + 25) FROM generate_series(1, 3000) AS g(g);
CREATE INDEX lab_r6_r ON lab_r6 USING gist (r);
SELECT id, r FROM lab_r6 WHERE r @> 500 ORDER BY id;
DROP TABLE lab_r6;
```

```
CREATE TABLE
INSERT 0 3000
CREATE INDEX
 id |     r
----+-----------
 48 | [480,505)
 49 | [490,515)
 50 | [500,525)
(3 rows)

DROP TABLE
```

**7.**
```sql
CREATE TABLE lab_p7 (id integer PRIMARY KEY, p point NOT NULL);
INSERT INTO lab_p7 SELECT g, point(g % 173, g % 211) FROM generate_series(1, 30000) AS g(g);
CREATE INDEX lab_p7_p ON lab_p7 USING gist (p);
SELECT id, p FROM lab_p7 ORDER BY p <-> point(100, 100), id LIMIT 2;
DROP TABLE lab_p7;
```

```
CREATE TABLE
INSERT 0 30000
CREATE INDEX
  id  |     p
------+-----------
  100 | (100,100)
 8750 | (100,99)
(2 rows)

DROP TABLE
```

**8.**
```sql
CREATE INDEX big_events_id_brin ON big_events USING brin (event_id);
SELECT pg_size_pretty(pg_relation_size('big_events_id_brin')) AS brin, pg_size_pretty(pg_relation_size('big_events_pkey')) AS btree;
DROP INDEX big_events_id_brin;
```

```
CREATE INDEX
 brin  | btree
-------+--------
 56 kB | 214 MB
(1 row)

DROP INDEX
```

**9.**
```sql
SELECT round(correlation::numeric, 3) AS correlation FROM pg_stats WHERE tablename = 'big_orders' AND attname = 'placed_at';
```

```
 correlation
-------------
       0.003
(1 row)
```

Close to 0: every 128-page range contains orders from almost every date, so a BRIN summary rules
nothing out.

**10.**
```sql
CREATE INDEX big_orders_cancelled_idx ON big_orders (placed_at) WHERE status = 'cancelled';
EXPLAIN (COSTS OFF) SELECT order_id FROM big_orders WHERE status = 'cancelled' AND placed_at >= '2025-05-01' AND placed_at < '2025-06-01';
DROP INDEX big_orders_cancelled_idx;
```

```
CREATE INDEX
                                                                                        QUERY PLAN
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_orders
   Recheck Cond: ((placed_at >= '2025-05-01 00:00:00+00'::timestamp with time zone) AND (placed_at < '2025-06-01 00:00:00+00'::timestamp with time zone) AND (status = 'cancelled'::text))
   ->  Bitmap Index Scan on big_orders_cancelled_idx
         Index Cond: ((placed_at >= '2025-05-01 00:00:00+00'::timestamp with time zone) AND (placed_at < '2025-06-01 00:00:00+00'::timestamp with time zone))
(4 rows)

DROP INDEX
```

**11.**
```sql
CREATE TABLE lab_addresses (address_id integer PRIMARY KEY, customer_id integer NOT NULL, is_primary boolean NOT NULL DEFAULT false);
CREATE UNIQUE INDEX lab_addresses_one_primary ON lab_addresses (customer_id) WHERE is_primary;
INSERT INTO lab_addresses VALUES (1, 1, true), (2, 1, false), (3, 2, true);
INSERT INTO lab_addresses VALUES (4, 1, true);
```

```
CREATE TABLE
CREATE INDEX
INSERT 0 3
ERROR:  duplicate key value violates unique constraint "lab_addresses_one_primary"
DETAIL:  Key (customer_id)=(1) already exists.
```

```sql
DROP TABLE lab_addresses;
```

```
DROP TABLE
```

**12.**
```sql
CREATE EXTENSION pgstattuple;
CREATE TABLE lab_d12 (v integer);
INSERT INTO lab_d12 SELECT g FROM generate_series(1, 50000) AS g(g);
CREATE INDEX lab_d12_v ON lab_d12 (v);
SELECT round(avg_leaf_density) AS leaf_density_pct FROM pgstatindex('lab_d12_v');
DROP TABLE lab_d12;
DROP EXTENSION pgstattuple;
```

```
CREATE EXTENSION
CREATE TABLE
INSERT 0 50000
CREATE INDEX
 leaf_density_pct
------------------
               90
(1 row)

DROP TABLE
DROP EXTENSION
```

B-tree leaves are built 90% full (the index `fillfactor`), leaving room for inserts.

### Section B

**13.**
```sql
CREATE INDEX big_orders_queue_idx ON big_orders (placed_at) WHERE status = 'pending';
EXPLAIN (COSTS OFF) SELECT order_id FROM big_orders WHERE status = 'pending' ORDER BY placed_at LIMIT 10;
CREATE INDEX big_orders_status_placed_idx ON big_orders (status, placed_at);
SELECT pg_size_pretty(pg_relation_size('big_orders_queue_idx')) AS partial, pg_size_pretty(pg_relation_size('big_orders_status_placed_idx')) AS full_index;
DROP INDEX big_orders_queue_idx, big_orders_status_placed_idx;
```

```
CREATE INDEX
                        QUERY PLAN
-----------------------------------------------------------
 Limit
   ->  Index Scan using big_orders_queue_idx on big_orders
(2 rows)

CREATE INDEX
 partial | full_index
---------+------------
 5880 kB | 75 MB
(1 row)

DROP INDEX
```

**14.**
```sql
SELECT count(*) AS rows, count(DISTINCT lower(email)) AS distinct_lower FROM big_users;
CREATE UNIQUE INDEX big_users_email_ci ON big_users (lower(email));
EXPLAIN (COSTS OFF) SELECT user_id FROM big_users WHERE lower(email) = lower('User42@Example.com');
DROP INDEX big_users_email_ci;
```

```
  rows   | distinct_lower
---------+----------------
 1000000 |        1000000
(1 row)

CREATE INDEX
                        QUERY PLAN
-----------------------------------------------------------
 Index Scan using big_users_email_ci on big_users
   Index Cond: (lower(email) = 'user42@example.com'::text)
(2 rows)

DROP INDEX
```

All emails are already unique in lower case, so the unique index builds; afterwards no new email can
differ from an existing one only in case.

**15.**
```sql
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_events WHERE payload ->> 'device' = 'tablet' AND event_id < 1000;
CREATE INDEX big_events_device_idx ON big_events ((payload ->> 'device'));
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_events WHERE payload ->> 'device' = 'tablet' AND event_id < 1000;
DROP INDEX big_events_device_idx;
```

```
                           QUERY PLAN
-----------------------------------------------------------------
 Aggregate
   ->  Index Scan using big_events_pkey on big_events
         Index Cond: (event_id < 1000)
         Filter: ((payload ->> 'device'::text) = 'tablet'::text)
(4 rows)

CREATE INDEX
                           QUERY PLAN
-----------------------------------------------------------------
 Aggregate
   ->  Index Scan using big_events_pkey on big_events
         Index Cond: (event_id < 1000)
         Filter: ((payload ->> 'device'::text) = 'tablet'::text)
(4 rows)

DROP INDEX
```

(An expression index needs its own parentheses: `((payload ->> 'device'))`.) With `event_id < 1000`
the primary key is still the best entry point: 999 rows, then check the device. The device index
would help a query asking for **all** tablet events... except that's a third of the table, so even
then a scan wins: an index on a low-selectivity expression is rarely useful.

**16.**
```sql
CREATE TABLE lab_reviews (review_id integer PRIMARY KEY, title text NOT NULL, body text NOT NULL);
INSERT INTO lab_reviews SELECT review_id, title, body FROM reviews;
CREATE INDEX lab_reviews_fts ON lab_reviews USING gin (to_tsvector('english', title || ' ' || body));
ANALYZE lab_reviews;
EXPLAIN (COSTS OFF) SELECT review_id FROM lab_reviews WHERE to_tsvector('english', title || ' ' || body) @@ to_tsquery('english', 'battery');
DROP TABLE lab_reviews;
```

```
CREATE TABLE
INSERT 0 36
CREATE INDEX
ANALYZE
                                               QUERY PLAN
---------------------------------------------------------------------------------------------------------
 Seq Scan on lab_reviews
   Filter: (to_tsvector('english'::regconfig, ((title || ' '::text) || body)) @@ '''batteri'''::tsquery)
(2 rows)

DROP TABLE
```

A sequential scan: the table is one page, so reading it is cheaper than any index. It doesn't
matter: the index would only pay off on thousands of reviews.

**17.**
```sql
CREATE EXTENSION pgstattuple;
CREATE TABLE lab_b17 (v integer) WITH (autovacuum_enabled = false);
INSERT INTO lab_b17 SELECT g FROM generate_series(1, 100000) AS g(g);
CREATE INDEX lab_b17_v ON lab_b17 (v);
DELETE FROM lab_b17 WHERE v % 10 <> 0;
VACUUM lab_b17;
SELECT pg_relation_size('lab_b17_v') / 8192 AS pages_after_vacuum, round(avg_leaf_density) AS density FROM pgstatindex('lab_b17_v');
REINDEX INDEX lab_b17_v;
SELECT pg_relation_size('lab_b17_v') / 8192 AS pages_after_reindex, round(avg_leaf_density) AS density FROM pgstatindex('lab_b17_v');
DROP TABLE lab_b17;
DROP EXTENSION pgstattuple;
```

```
CREATE EXTENSION
CREATE TABLE
INSERT 0 100000
CREATE INDEX
DELETE 90000
VACUUM
 pages_after_vacuum | density
--------------------+---------
                276 |       9
(1 row)

REINDEX
 pages_after_reindex | density
---------------------+---------
                  30 |      88
(1 row)

DROP TABLE
DROP EXTENSION
```

`VACUUM` empties the dead entries but keeps the pages (sparse leaves); `REINDEX` builds a compact
index for the 10,000 remaining rows.

**18.**
```sql
CREATE TABLE lab_b18 (id integer);
INSERT INTO lab_b18 VALUES (1), (1);
CREATE UNIQUE INDEX CONCURRENTLY lab_b18_uniq ON lab_b18 (id);
```

```
CREATE TABLE
INSERT 0 2
ERROR:  could not create unique index "lab_b18_uniq"
DETAIL:  Key (id)=(1) is duplicated.
```

```sql
SELECT n.nspname AS schema_name, c.relname AS index_name
FROM   pg_index i JOIN pg_class c ON c.oid = i.indexrelid JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE  NOT i.indisvalid;
DROP TABLE lab_b18;
```

```
 schema_name |  index_name
-------------+--------------
 public      | lab_b18_uniq
(1 row)

DROP TABLE
```

### Section C

**19.** The planner has no statistics for the expression, so it uses the default equality selectivity
(0.5%). An **expression index** on `lower(email)` gets its own statistics, and the estimate becomes
right (Day 78).

**20.** The bitmap remembered only whole pages, not individual rows (it exceeded `work_mem`, or, for
BRIN, the index only knows page ranges), so every row on those pages had to be rechecked (Days 77 and
79).

**21.** `EXCLUDE USING gist (room_id WITH =, stay WITH &&)` with `btree_gist` for the integer `=`
(Day 70): a GiST index.

**22.** "One current price" means one row per course **among the rows where `valid_to IS NULL`**; a
`UNIQUE (course_id)` would forbid the history rows too. A **partial unique index**, `CREATE UNIQUE
INDEX … (course_id) WHERE valid_to IS NULL`, expresses it exactly (or an exclusion constraint on the
validity range, Day 70).

### Section D

**23.** For time-range queries: a **BRIN** index on the timestamp (the table is append-only, so
correlation ≈ 1): kilobytes in size and almost free to maintain at 50,000 inserts/s, where a B-tree
would add a random-ish write per insert. For `user_id`: a **B-tree** `(user_id, occurred_at)` if per-user
history is queried often (equality first, then time: Day 74), accepting its write cost; or nothing, if
those queries are rare and can use the BRIN-filtered time range plus a filter. Partition by time
(Day 102) so old data drops cheaply and per-partition indexes stay small.

**24.** One document produces one GIN entry per **distinct lexeme**, so an insert updates dozens or
hundreds of places in the index, versus one entry for a B-tree. PostgreSQL mitigates it with the
**pending list** (`fastupdate`, on by default): new entries are appended to an unsorted list and merged
in bulk later (during vacuum or when the list exceeds `gin_pending_list_limit`). Batching inserts, and
keeping the indexed text small, also help.

**25.** Gain: very high sustained write throughput (sequential writes, no random page updates),
horizontal scaling across many nodes, tunable replication. Give up: joins, multi-row transactions,
foreign keys and most constraints, ad-hoc queries (you design tables per query), strong consistency by
default, and read predictability (compaction can cause latency spikes). Often a better first step is
PostgreSQL tuned for the workload: BRIN or partitioning by time, batched inserts, fewer indexes,
`COPY` (Day 59), before adding a second database.

---

## Day 79 Checklist

- [ ] I can choose an access method for a query: B-tree, GIN, GiST, SP-GiST, BRIN, hash
- [ ] I can use GIN for `jsonb`, arrays, full-text search and trigrams (`LIKE '%x%'`)
- [ ] I can use GiST for ranges and nearest-neighbour queries, and SP-GiST for networks
- [ ] I know BRIN needs physically ordered data, and how tiny it is
- [ ] I can use partial, partial unique, expression and `text_pattern_ops` indexes
- [ ] I build indexes `CONCURRENTLY` and check for invalid ones
- [ ] I can measure index bloat and fix it with `REINDEX CONCURRENTLY`
- [ ] I know what `CLUSTER` does and why it's rarely the answer
- [ ] I can compare B-trees and LSM-trees

---

## What's next

**Day 80 — Query tuning workshop.** Everything from Phase 9, applied: twelve slow queries on the big
tables, each diagnosed with `EXPLAIN (ANALYZE, BUFFERS)` and rewritten or indexed, plus the
anti-patterns behind them and `pg_stat_statements`, the tool that tells you **which** queries to tune
first.
