# Day 72 — ✅ Checkpoint 12 (Advanced Data Types)

> **Phase** 8 · Advanced Data Types
> **Level** Intermediate
> **Time** 180–210 minutes (two sittings is fine)
> **Prerequisites** Days 01–71
> **New concepts** None. This is the Phase 8 exam.
> **Pass mark** 56 / 70 (80%)

---

## How to take this checkpoint

Close everything except `psql`, the data dictionary and the PostgreSQL docs. No solutions.
Work in order, mark honestly, log every miss in `mistakes.md` (L6), and record your score in
`PROGRESS.md`. Run `SET timezone = 'UTC';` first.

Problems marked **(predict)** ask for the result or error **before** you run anything. Score
the prediction, not the run.

Before each problem, ask the Phase 8 question: **what is the value, really?** Characters or
bytes? Text or `jsonb`? A JSON `null` or an SQL `NULL`? An element or an array? An inclusive or
exclusive bound? Most mistakes this phase come from answering that wrong.

> **Available:** everything from Days 1–71.
>
> Problems that create objects use `lab_` names; each part's solutions end with a clean-up.

---

## Part 1 — Text, collation, case, regex (Day 66) · 12 problems

1. **(predict)** `length('naïve')` and `octet_length('naïve')`.
2. **(predict)** Is `'é' = E'e\u0301'`? What makes them equal?
3. Sort `apple, Banana, cherry` in byte order and with `en-x-icu`.
4. **(predict)** `lower('ÉTÉ')` in `shopdb`. Why?
5. Make `ILIKE 'é%'` match `'Été'`.
6. Create a case-insensitive nondeterministic collation, a table whose `name` column uses it as
   its primary key, and show that `'SQL'` and `'sql'` can't both be inserted.
7. **(predict)** `SELECT 'abc' LIKE 'a%' COLLATE <that collation>` in PostgreSQL 16.
8. Extract the domain from every customer email (one row per distinct domain).
9. Replace every run of non-digits in `'+49 (30) 123-45'` with nothing.
10. **(predict)** `substring('aXbXc' FROM 'a(.*)X')` and `substring('aXbXc' FROM 'a(.*?)X')`.
11. Count the words of `'one two  three   four'` with a regex function.
12. Name two ways to make `emails` unique regardless of case, and one weakness of each in a
    database with `LC_CTYPE 'C'`.

## Part 2 — Full-text search (Day 67) · 10 problems

13. **(predict)** `to_tsvector('english', 'The Runners were running')`.
14. Reviews mentioning **screen** but not **small**.
15. Reviews containing the phrase **every engineer**.
16. **(predict)** `to_tsquery('english', 'fast laptop')`.
17. Rank reviews for **great** with titles weighted A and bodies B; top 2.
18. **(predict)** `to_tsvector('english', 'Great' || ' ' || NULL) @@ to_tsquery('english', 'great')`.
19. Reviews whose words start with **batt**.
20. Highlight **load** in matching review bodies using `[` and `]`.
21. A GIN index is on `to_tsvector('english', body)`. Write a query that **can** use it and one that
    **can't**, and say why.
22. Name one thing full-text search can't do, and the tool you'd use instead.

## Part 3 — JSON and `jsonb` (Day 68) · 14 problems

Use this document for 23–30:
`'{"id": 7, "user": {"name": "Ana", "tags": ["vip", "beta"]}, "total": 129.5, "coupon": null}'`

23. **(predict)** `doc -> 'user' -> 'name'` and `doc #>> '{user,name}'`.
24. The second tag, as text.
25. **(predict)** `doc ->> 'total' + 1`.
26. `total` plus 1, correctly.
27. **(predict)** `doc ? 'coupon'`, `doc ->> 'coupon' IS NULL`, `doc -> 'coupon' IS NULL`.
28. Does `doc` contain `{"user": {"tags": ["beta"]}}`? Does `doc ? 'name'` hold?
29. Add `"vip_since": "2024"` inside `user` without losing anything.
30. **(predict)** `doc || '{"user": {"name": "Bo"}}'`: what happens to `tags`?
31. **(predict)** `jsonb_set('{"a": 1}', '{a}', NULL)`.
32. One JSON object per category: `{"category": …, "products": [names…]}`.
33. Turn `'[{"sku": "A", "qty": 2}, {"sku": "B", "qty": "x"}]'` into typed rows. What happens?
34. **(predict)** `'{"a": 1, "a": 2}'::jsonb` and `'{"a": 1, "a": 2}'::json`.
35. Write a `CHECK` requiring a `jsonb` column to be an object with a numeric `amount`.
36. Give two signs that a JSON field should be a real column.

## Part 4 — Arrays (Day 69) · 10 problems

37. **(predict)** `(ARRAY[10, 20, 30])[0]`, `[3]`, `[2:3]`.
38. **(predict)** `array_length('{}'::int[], 1)` and `cardinality('{}'::int[])`.
39. Orders 3, 6 and 9 with `= ANY`, passing the IDs as one array literal.
40. **(predict)** `5 <> ALL (ARRAY[1, NULL])` and `5 = ANY ('{}'::int[])`.
41. For each customer 1–3, an array of their order statuses (distinct, sorted).
42. Customers whose orders include **both** `delivered` and `returned` statuses.
43. Count each element of `'{a,b,a,c,a}'::text[]`.
44. Positions of `'a'` in that array, and the array without the `'a'`s.
45. **(predict)** Does `CREATE TABLE t (x int[2]); INSERT INTO t VALUES ('{1,2,3}')` succeed?
46. Array column vs junction table for product tags: two arguments each way.

## Part 5 — Enums, domains, composites, ranges, exclusion (Day 70) · 14 problems

47. Create an enum `lab_level` (`low`, `mid`, `high`), add `critical` at the end, and show the
    values.
48. **(predict)** `'high'::lab_level > 'mid'::lab_level`, and whether `'mid'` can be removed later.
49. A domain `lab_qty` for positive integers; try `0`.
50. **(predict)** Can a column of a domain declared `NOT NULL` ever hold `NULL`?
51. A composite type `lab_dims (w numeric, h numeric)`; compute the area of `ROW(2, 3.5)`.
52. **(predict)** `int4range(1, 5, '[]')`.
53. **(predict)** `daterange('2025-01-01', '2025-01-10') && daterange('2025-01-10', '2025-01-20')`.
54. The intersection of `[2025-01-05,2025-01-15)` and `[2025-01-10,2025-01-31)`, and its length in
    days.
55. **(predict)** `int4range(1, 3) + int4range(6, 9)`. What should you use instead?
56. Merge `[1,4)`, `[2,6)`, `[8,10)` into a multirange.
57. A table where no two rows' `tstzrange` overlap (no extra extension).
58. A table where no two bookings of the **same** desk overlap. What else must you install?
59. Allow overlapping desk bookings if they're `cancelled`.
60. Why can't "select for overlaps, then insert" in application code prevent double bookings?

## Part 6 — UUIDs, generated columns, `bytea`, network types (Day 71) · 10 problems

61. **(predict)** Size in bytes of a `uuid` vs the same UUID as `text`.
62. Show that three `gen_random_uuid()` values in a table are distinct and version 4, without
    printing them.
63. Why do random UUID primary keys slow down inserts on huge tables? One fix.
64. A lab table with `price`, `qty` and a generated `total`. Update `qty` and show `total` change.
65. **(predict)** `GENERATED ALWAYS AS (created_at::date) STORED` on a `timestamptz` column.
66. **(predict)** Can a generated column use another generated column?
67. Does adding a stored generated column to a large table rewrite it?
68. Base64 of `'shop'`, and back.
69. Is `192.168.4.20` in `192.168.0.0/16`? In `192.168.4.0/30`?
70. **(predict)** `'10.0.0.1/8'::cidr`.

---

## Solutions

### Part 1

**1.**
```sql
SELECT length('naïve') AS characters, octet_length('naïve') AS bytes;
```

```
 characters | bytes
------------+-------
          5 |     6
(1 row)
```

`ï` is 2 bytes in UTF-8.

**2.**
```sql
SELECT 'é' = E'e\u0301' AS equal, normalize(E'e\u0301', NFC) = 'é' AS after_nfc;
```

```
 equal | after_nfc
-------+-----------
 f     | t
(1 row)
```

Composed vs decomposed Unicode; `normalize(…, NFC)` makes them equal.

**3.**
```sql
SELECT string_agg(w, ' ' ORDER BY w) AS bytes, string_agg(w, ' ' ORDER BY w COLLATE "en-x-icu") AS english
FROM  (VALUES ('apple'), ('Banana'), ('cherry')) AS v(w);
```

```
        bytes        |       english
---------------------+---------------------
 Banana apple cherry | apple Banana cherry
(1 row)
```

**4.**
```sql
SELECT lower('ÉTÉ') AS c_ctype, lower('ÉTÉ' COLLATE "fr-x-icu") AS icu;
```

```
 c_ctype | icu
---------+-----
 ÉtÉ     | été
(1 row)
```

`shopdb`'s `LC_CTYPE` is `C`, so only ASCII letters change case: `T` → `t`, `É` stays.

**5.**
```sql
SELECT 'Été' ILIKE 'é%' AS c_ctype, 'Été' ILIKE 'é%' COLLATE "fr-x-icu" AS with_icu;
```

```
 c_ctype | with_icu
---------+----------
 f       | t
(1 row)
```

**6.**
```sql
CREATE COLLATION lab_ck_ci (provider = icu, locale = 'und-u-ks-level2', deterministic = false);
CREATE TABLE lab_ck_names (name text COLLATE lab_ck_ci PRIMARY KEY);
INSERT INTO lab_ck_names VALUES ('SQL');
INSERT INTO lab_ck_names VALUES ('sql');
```

```
CREATE COLLATION
CREATE TABLE
INSERT 0 1
ERROR:  duplicate key value violates unique constraint "lab_ck_names_pkey"
DETAIL:  Key (name)=(sql) already exists.
```

**7.**
```sql
SELECT 'abc' LIKE 'a%' COLLATE lab_ck_ci;
```

```
ERROR:  nondeterministic collations are not supported for LIKE
```

An error in PostgreSQL 16 (allowed from 18).

**8.**
```sql
SELECT DISTINCT substring(email FROM '@(.+)$') AS domain FROM customers ORDER BY domain;
```

```
   domain
-------------
 example.com
(1 row)
```

**9.**
```sql
SELECT regexp_replace('+49 (30) 123-45', '\D+', '', 'g') AS digits;
```

```
  digits
-----------
 493012345
(1 row)
```

The `+` is a non-digit too, so it goes. (`'[^0-9+]'` would keep it.)

**10.**
```sql
SELECT substring('aXbXc' FROM 'a(.*)X') AS greedy, substring('aXbXc' FROM 'a(.*?)X') AS lazy;
```

```
 greedy | lazy
--------+------
 Xb     |
(1 row)
```

Greedy `(.*)` runs to the **last** `X`, capturing `Xb`. Lazy `(.*?)` stops at the **first** `X`,
which comes right after `a`, so it captures the empty string.

**11.**
```sql
SELECT regexp_count('one two  three   four', '\S+') AS words;
```

```
 words
-------
     4
(1 row)
```

**12.** (a) Normalize on write + `CHECK (email = lower(email))`, or a unique index on
`lower(email)`: both rely on `lower()`, which is **ASCII-only** under ctype `C`. (b) `citext`:
same ctype dependence. (c) A nondeterministic ICU collation: correct for non-ASCII, but no
`LIKE`/regex in PostgreSQL 16 and slower comparisons. Any two, each with its weakness.

**Clean up Part 1:**
```sql
DROP TABLE lab_ck_names;
DROP COLLATION lab_ck_ci;
```

```
DROP TABLE
DROP COLLATION
```

### Part 2

**13.**
```sql
SELECT to_tsvector('english', 'The Runners were running');
```

```
    to_tsvector
--------------------
 'run':4 'runner':2
(1 row)
```

`The` and `were` are stop words; `running` → `run`, `Runners` → `runner`.

**14.**
```sql
SELECT review_id, title, body FROM reviews
WHERE  to_tsvector('english', title || ' ' || body) @@ to_tsquery('english', 'screen & !small')
ORDER  BY review_id;
```

```
 review_id |       title        |            body
-----------+--------------------+-----------------------------
         1 | Worth every cent   | Fast, silent, great screen.
         9 | Fine for the price | Screen is dim but usable.
(2 rows)
```

**15.**
```sql
SELECT review_id, body FROM reviews
WHERE  to_tsvector('english', body) @@ phraseto_tsquery('english', 'every engineer') ORDER BY review_id;
```

```
 review_id |                body
-----------+-------------------------------------
        30 | Every engineer should read it once.
(1 row)
```

**16.**
```sql
SELECT to_tsquery('english', 'fast laptop');
```

```
ERROR:  syntax error in tsquery: "fast laptop"
```

A syntax error: `to_tsquery` needs operators between words. `plainto_tsquery` or
`websearch_to_tsquery` accept plain text.

**17.**
```sql
SELECT r.review_id, r.title,
       round(ts_rank(setweight(to_tsvector('english', r.title), 'A') || setweight(to_tsvector('english', r.body), 'B'), q)::numeric, 4) AS rank
FROM   reviews r, to_tsquery('english', 'great') AS q
WHERE (setweight(to_tsvector('english', r.title), 'A') || setweight(to_tsvector('english', r.body), 'B')) @@ q
ORDER  BY rank DESC, r.review_id LIMIT 2;
```

```
 review_id |    title    |  rank
-----------+-------------+--------
        11 | Great phone | 0.6079
        19 | Great build | 0.6079
(2 rows)
```

**18.**
```sql
SELECT to_tsvector('english', 'Great' || ' ' || NULL) @@ to_tsquery('english', 'great') AS matched;
```

```
 matched
---------
 ␀
(1 row)
```

`NULL`: the concatenation is `NULL`. `coalesce` each part.

**19.**
```sql
SELECT review_id, body FROM reviews
WHERE  to_tsvector('english', body) @@ to_tsquery('english', 'batt:*') ORDER BY review_id;
```

```
 review_id |               body
-----------+-----------------------------------
         3 | Battery lasts a full working day.
        11 | Battery could be better.
        16 | Battery life is excellent.
(3 rows)
```

**20.**
```sql
SELECT review_id, ts_headline('english', body, to_tsquery('english', 'load'), 'StartSel=[, StopSel=]') AS snippet
FROM   reviews WHERE to_tsvector('english', body) @@ to_tsquery('english', 'load') ORDER BY review_id;
```

```
 review_id |               snippet
-----------+-------------------------------------
         4 | Fans spin up under any real [load].
        20 | Gets warm under [load].
(2 rows)
```

**21.** Can: `WHERE to_tsvector('english', body) @@ websearch_to_tsquery('english', $1)`. Can't:
`WHERE to_tsvector(body) @@ …`: the one-argument form uses `default_text_search_config`, so it's
not the indexed expression (and not immutable).

**22.** Typo tolerance (`pg_trgm`), semantic search (`pgvector` embeddings), accent folding without
a custom configuration (`unaccent`), or large-scale faceted search (Elasticsearch/OpenSearch).

### Part 3

**23.**
```sql
WITH d AS (SELECT '{"id": 7, "user": {"name": "Ana", "tags": ["vip", "beta"]}, "total": 129.5, "coupon": null}'::jsonb AS doc)
SELECT doc -> 'user' -> 'name' AS arrow, doc #>> '{user,name}' AS path_text FROM d;
```

```
 arrow | path_text
-------+-----------
 "Ana" | Ana
(1 row)
```

**24.**
```sql
WITH d AS (SELECT '{"id": 7, "user": {"name": "Ana", "tags": ["vip", "beta"]}, "total": 129.5, "coupon": null}'::jsonb AS doc)
SELECT doc #>> '{user,tags,1}' AS second_tag FROM d;
```

```
 second_tag
------------
 beta
(1 row)
```

**25.**
```sql
WITH d AS (SELECT '{"id": 7, "user": {"name": "Ana", "tags": ["vip", "beta"]}, "total": 129.5, "coupon": null}'::jsonb AS doc)
SELECT doc ->> 'total' + 1 FROM d;
```

```
ERROR:  invalid input syntax for type integer: "total"
LINE 2: SELECT doc ->> 'total' + 1 FROM d;
                       ^
```

`+` binds before `->>`: it tries `'total' + 1`.

**26.**
```sql
WITH d AS (SELECT '{"id": 7, "user": {"name": "Ana", "tags": ["vip", "beta"]}, "total": 129.5, "coupon": null}'::jsonb AS doc)
SELECT (doc ->> 'total')::numeric + 1 AS total_plus_one FROM d;
```

```
 total_plus_one
----------------
          130.5
(1 row)
```

**27.**
```sql
WITH d AS (SELECT '{"id": 7, "user": {"name": "Ana", "tags": ["vip", "beta"]}, "total": 129.5, "coupon": null}'::jsonb AS doc)
SELECT doc ? 'coupon' AS key_exists, doc ->> 'coupon' IS NULL AS text_is_null, doc -> 'coupon' IS NULL AS jsonb_is_sql_null FROM d;
```

```
 key_exists | text_is_null | jsonb_is_sql_null
------------+--------------+-------------------
 t          | t            | f
(1 row)
```

The key exists with a JSON `null`; `->>` turns it into SQL `NULL`, `->` keeps the JSON value.

**28.**
```sql
WITH d AS (SELECT '{"id": 7, "user": {"name": "Ana", "tags": ["vip", "beta"]}, "total": 129.5, "coupon": null}'::jsonb AS doc)
SELECT doc @> '{"user": {"tags": ["beta"]}}' AS contains_beta, doc ? 'name' AS top_level_name FROM d;
```

```
 contains_beta | top_level_name
---------------+----------------
 t             | f
(1 row)
```

`?` checks the top level only; `name` is inside `user`.

**29.**
```sql
WITH d AS (SELECT '{"id": 7, "user": {"name": "Ana", "tags": ["vip", "beta"]}, "total": 129.5, "coupon": null}'::jsonb AS doc)
SELECT jsonb_set(doc, '{user,vip_since}', '"2024"') -> 'user' AS user_obj FROM d;
```

```
                           user_obj
---------------------------------------------------------------
 {"name": "Ana", "tags": ["vip", "beta"], "vip_since": "2024"}
(1 row)
```

**30.**
```sql
WITH d AS (SELECT '{"id": 7, "user": {"name": "Ana", "tags": ["vip", "beta"]}, "total": 129.5, "coupon": null}'::jsonb AS doc)
SELECT (doc || '{"user": {"name": "Bo"}}') -> 'user' AS user_obj FROM d;
```

```
    user_obj
----------------
 {"name": "Bo"}
(1 row)
```

`||` is shallow: the whole `user` object is replaced, `tags` is lost.

**31.**
```sql
SELECT jsonb_set('{"a": 1}', '{a}', NULL) AS result;
```

```
 result
--------
 ␀
(1 row)
```

**32.**
```sql
SELECT jsonb_build_object('category', c.category_name, 'products', jsonb_agg(p.product_name ORDER BY p.product_name)) AS doc
FROM   categories c JOIN products p ON p.category_id = c.category_id
GROUP  BY c.category_name ORDER BY c.category_name LIMIT 3;
```

```
                                                             doc
------------------------------------------------------------------------------------------------------------------------------
 {"category": "Accessories", "products": ["Laptop Stand", "Mechanical Keyboard", "USB-C Hub", "Webcam HD", "Wireless Mouse"]}
 {"category": "Electronics", "products": ["Bluetooth Speaker", "Noise Cancelling Headphones", "Smart Watch", "Tablet 10"]}
 {"category": "Furniture", "products": ["Bookshelf", "Office Chair", "Standing Desk"]}
(3 rows)
```

**33.**
```sql
SELECT * FROM jsonb_to_recordset('[{"sku": "A", "qty": 2}, {"sku": "B", "qty": "x"}]') AS r(sku text, qty integer);
```

```
ERROR:  invalid input syntax for type integer: "x"
```

The whole query fails on `"x"`: one bad value aborts the statement.

**34.**
```sql
SELECT '{"a": 1, "a": 2}'::jsonb AS as_jsonb, '{"a": 1, "a": 2}'::json AS as_json;
```

```
 as_jsonb |     as_json
----------+------------------
 {"a": 2} | {"a": 1, "a": 2}
(1 row)
```

**35.**
```sql
CREATE TABLE lab_ck_payloads (payload jsonb NOT NULL
    CHECK (jsonb_typeof(payload) = 'object' AND jsonb_typeof(payload -> 'amount') = 'number'));
INSERT INTO lab_ck_payloads VALUES ('{"amount": 10}');
INSERT INTO lab_ck_payloads VALUES ('{"amount": "10"}');
```

```
CREATE TABLE
INSERT 0 1
ERROR:  new row for relation "lab_ck_payloads" violates check constraint "lab_ck_payloads_payload_check"
DETAIL:  Failing row contains ({"amount": "10"}).
```

```sql
DROP TABLE lab_ck_payloads;
```

```
DROP TABLE
```

**36.** It's present in every row; you filter, sort, join or aggregate on it; it needs `NOT NULL`,
`UNIQUE`, `CHECK` or a foreign key; it's updated independently of the rest of the document. Any
two.

### Part 4

**37.**
```sql
SELECT (ARRAY[10, 20, 30])[0] AS zero, (ARRAY[10, 20, 30])[3] AS third, (ARRAY[10, 20, 30])[2:3] AS slice;
```

```
 zero | third |  slice
------+-------+---------
    ␀ |    30 | {20,30}
(1 row)
```

**38.**
```sql
SELECT array_length('{}'::integer[], 1) AS array_length, cardinality('{}'::integer[]) AS cardinality;
```

```
 array_length | cardinality
--------------+-------------
            ␀ |           0
(1 row)
```

**39.**
```sql
SELECT order_id, status FROM orders WHERE order_id = ANY ('{3,6,9}'::integer[]) ORDER BY order_id;
```

```
 order_id |  status
----------+-----------
        3 | delivered
        6 | delivered
        9 | delivered
(3 rows)
```

**40.**
```sql
SELECT 5 <> ALL (ARRAY[1, NULL]) AS all_null_case, 5 = ANY ('{}'::integer[]) AS any_empty;
```

```
 all_null_case | any_empty
---------------+-----------
 ␀             | f
(1 row)
```

**41.**
```sql
SELECT customer_id, array_agg(DISTINCT status ORDER BY status) AS statuses
FROM   orders WHERE customer_id <= 3 GROUP BY customer_id ORDER BY customer_id;
```

```
 customer_id |      statuses
-------------+---------------------
           1 | {delivered,pending}
           2 | {delivered}
           3 | {delivered,pending}
(3 rows)
```

**42.**
```sql
SELECT customer_id FROM orders GROUP BY customer_id
HAVING array_agg(status) @> ARRAY['delivered', 'returned'] ORDER BY customer_id;
```

```
 customer_id
-------------
          14
(1 row)
```

**43.**
```sql
SELECT x, count(*) FROM unnest('{a,b,a,c,a}'::text[]) AS x GROUP BY x ORDER BY count(*) DESC, x;
```

```
 x | count
---+-------
 a |     3
 b |     1
 c |     1
(3 rows)
```

**44.**
```sql
SELECT array_positions('{a,b,a,c,a}'::text[], 'a') AS positions, array_remove('{a,b,a,c,a}'::text[], 'a') AS without_a;
```

```
 positions | without_a
-----------+-----------
 {1,3,5}   | {b,c}
(1 row)
```

**45.**
```sql
CREATE TABLE lab_ck_arr (x integer[2]);
INSERT INTO lab_ck_arr VALUES ('{1,2,3}');
SELECT x, cardinality(x) FROM lab_ck_arr;
DROP TABLE lab_ck_arr;
```

```
CREATE TABLE
INSERT 0 1
    x    | cardinality
---------+-------------
 {1,2,3} |           3
(1 row)

DROP TABLE
```

Yes: declared array sizes are documentation only.

**46.** Junction table: foreign keys on each tag; renaming a tag touches one row; link attributes
(who, when); concurrent edits don't rewrite a whole array. Array: one row per product, simple
reads, `@>`/`&&` with a GIN index, no joins. Two each.

### Part 5

**47.**
```sql
CREATE TYPE lab_level AS ENUM ('low', 'mid', 'high');
ALTER TYPE lab_level ADD VALUE 'critical';
SELECT enum_range(NULL::lab_level);
```

```
CREATE TYPE
ALTER TYPE
       enum_range
-------------------------
 {low,mid,high,critical}
(1 row)
```

**48.**
```sql
SELECT 'high'::lab_level > 'mid'::lab_level AS higher;
DROP TYPE lab_level;
```

```
 higher
--------
 t
(1 row)

DROP TYPE
```

True (declaration order). There's no way to remove an enum value, only add or rename.

**49.**
```sql
CREATE DOMAIN lab_qty AS integer CHECK (VALUE > 0);
SELECT 3::lab_qty AS ok;
SELECT 0::lab_qty;
```

```
CREATE DOMAIN
 ok
----
  3
(1 row)
ERROR:  value for domain lab_qty violates check constraint "lab_qty_check"
```

```sql
DROP DOMAIN lab_qty;
```

```
DROP DOMAIN
```

**50.** Yes: from an outer join, or an empty scalar subquery inserted into it. Keep domains
nullable and put `NOT NULL` on the column.

**51.**
```sql
CREATE TYPE lab_dims AS (w numeric, h numeric);
SELECT (d).w * (d).h AS area FROM (SELECT ROW(2, 3.5)::lab_dims AS d) t;
DROP TYPE lab_dims;
```

```
CREATE TYPE
 area
------
  7.0
(1 row)

DROP TYPE
```

**52.**
```sql
SELECT int4range(1, 5, '[]');
```

```
 int4range
-----------
 [1,6)
(1 row)
```

Discrete ranges are shown in canonical `[)` form.

**53.**
```sql
SELECT daterange('2025-01-01', '2025-01-10') && daterange('2025-01-10', '2025-01-20') AS overlap;
```

```
 overlap
---------
 f
(1 row)
```

Half-open ranges that touch don't overlap.

**54.**
```sql
SELECT r, upper(r) - lower(r) AS days
FROM  (SELECT daterange('2025-01-05', '2025-01-15') * daterange('2025-01-10', '2025-01-31') AS r) t;
```

```
            r            | days
-------------------------+------
 [2025-01-10,2025-01-15) |    5
(1 row)
```

**55.**
```sql
SELECT int4range(1, 3) + int4range(6, 9);
```

```
ERROR:  result of range union would not be contiguous
```

Use a multirange: `int4multirange(int4range(1, 3), int4range(6, 9))` or `range_agg`.

**56.**
```sql
SELECT range_agg(r) FROM (VALUES (int4range(1, 4)), (int4range(2, 6)), (int4range(8, 10))) AS v(r);
```

```
   range_agg
----------------
 {[1,6),[8,10)}
(1 row)
```

**57.**
```sql
CREATE TABLE lab_ck_slots (during tstzrange NOT NULL, EXCLUDE USING gist (during WITH &&));
INSERT INTO lab_ck_slots VALUES ('[2025-03-10 09:00+00,2025-03-10 10:00+00)');
INSERT INTO lab_ck_slots VALUES ('[2025-03-10 09:30+00,2025-03-10 11:00+00)');
```

```
CREATE TABLE
INSERT 0 1
ERROR:  conflicting key value violates exclusion constraint "lab_ck_slots_during_excl"
DETAIL:  Key (during)=(["2025-03-10 09:30:00+00","2025-03-10 11:00:00+00")) conflicts with existing key (during)=(["2025-03-10 09:00:00+00","2025-03-10 10:00:00+00")).
```

```sql
DROP TABLE lab_ck_slots;
```

```
DROP TABLE
```

**58.**
```sql
CREATE EXTENSION btree_gist;
CREATE TABLE lab_ck_desks (desk_id integer NOT NULL, during tstzrange NOT NULL, status text NOT NULL DEFAULT 'booked',
                           EXCLUDE USING gist (desk_id WITH =, during WITH &&));
INSERT INTO lab_ck_desks (desk_id, during) VALUES (1, '[2025-03-10 09:00+00,2025-03-10 12:00+00)'), (2, '[2025-03-10 09:00+00,2025-03-10 12:00+00)');
INSERT INTO lab_ck_desks (desk_id, during) VALUES (1, '[2025-03-10 11:00+00,2025-03-10 13:00+00)');
```

```
CREATE EXTENSION
CREATE TABLE
INSERT 0 2
ERROR:  conflicting key value violates exclusion constraint "lab_ck_desks_desk_id_during_excl"
DETAIL:  Key (desk_id, during)=(1, ["2025-03-10 11:00:00+00","2025-03-10 13:00:00+00")) conflicts with existing key (desk_id, during)=(1, ["2025-03-10 09:00:00+00","2025-03-10 12:00:00+00")).
```

`btree_gist` provides GiST support for `=` on `integer`.

**59.**
```sql
DROP TABLE lab_ck_desks;
CREATE TABLE lab_ck_desks (desk_id integer NOT NULL, during tstzrange NOT NULL, status text NOT NULL DEFAULT 'booked',
                           EXCLUDE USING gist (desk_id WITH =, during WITH &&) WHERE (status <> 'cancelled'));
INSERT INTO lab_ck_desks VALUES (1, '[2025-03-10 09:00+00,2025-03-10 12:00+00)', 'cancelled');
INSERT INTO lab_ck_desks VALUES (1, '[2025-03-10 10:00+00,2025-03-10 11:00+00)', 'booked');
SELECT desk_id, status FROM lab_ck_desks ORDER BY status;
DROP TABLE lab_ck_desks;
DROP EXTENSION btree_gist;
```

```
DROP TABLE
CREATE TABLE
INSERT 0 1
INSERT 0 1
 desk_id |  status
---------+-----------
       1 | booked
       1 | cancelled
(2 rows)

DROP TABLE
DROP EXTENSION
```

**60.** Two sessions can both run the overlap `SELECT` before either inserts, both see nothing, and
both insert. The exclusion constraint is checked by the database against all rows, including
other sessions' uncommitted ones, so the second insert waits and then fails.

### Part 6

**61.**
```sql
SELECT pg_column_size('a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11'::uuid) AS uuid_bytes,
       pg_column_size('a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11'::text) AS text_bytes;
```

```
 uuid_bytes | text_bytes
------------+------------
         16 |         40
(1 row)
```

**62.**
```sql
CREATE TABLE lab_ck_ids (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), n integer);
INSERT INTO lab_ck_ids (n) VALUES (1), (2), (3);
SELECT count(DISTINCT id) AS distinct_ids, bool_and(substring(id::text FROM 15 FOR 1) = '4') AS all_v4 FROM lab_ck_ids;
DROP TABLE lab_ck_ids;
```

```
CREATE TABLE
INSERT 0 3
 distinct_ids | all_v4
--------------+--------
            3 | t
(1 row)

DROP TABLE
```

**63.** New random keys land at random places in the primary key's B-tree, so each insert touches a
random (often uncached) page, splits pages in the middle and writes more WAL. Fix: a `bigint`
identity key (with a separate UUID for external use), or time-ordered UUIDv7.

**64.**
```sql
CREATE TABLE lab_ck_gen (id integer PRIMARY KEY, price numeric(10,2) NOT NULL, qty integer NOT NULL,
                         total numeric(12,2) GENERATED ALWAYS AS (price * qty) STORED);
INSERT INTO lab_ck_gen (id, price, qty) VALUES (1, 4.50, 2);
UPDATE lab_ck_gen SET qty = 3 WHERE id = 1 RETURNING total;
DROP TABLE lab_ck_gen;
```

```
CREATE TABLE
INSERT 0 1
 total
-------
 13.50
(1 row)

UPDATE 1
DROP TABLE
```

**65.**
```sql
CREATE TABLE lab_ck_bad (created_at timestamptz, d date GENERATED ALWAYS AS (created_at::date) STORED);
```

```
ERROR:  generation expression is not immutable
```

Not immutable (depends on the session time zone). Use `(created_at AT TIME ZONE 'UTC')::date`.

**66.** No: *"A generation expression cannot reference another generated column."* Repeat the
expression.

**67.** Yes: every existing row must get its computed value, so the table is rewritten under an
`ACCESS EXCLUSIVE` lock (Day 62).

**68.**
```sql
SELECT encode('shop'::bytea, 'base64') AS b64, convert_from(decode('c2hvcA==', 'base64'), 'UTF8') AS back;
```

```
   b64    | back
----------+------
 c2hvcA== | shop
(1 row)
```

**69.**
```sql
SELECT '192.168.4.20'::inet << '192.168.0.0/16'::cidr AS in_16, '192.168.4.20'::inet << '192.168.4.0/30'::cidr AS in_30;
```

```
 in_16 | in_30
-------+-------
 t     | f
(1 row)
```

A `/30` holds only `192.168.4.0`–`.3`.

**70.**
```sql
SELECT '10.0.0.1/8'::cidr;
```

```
ERROR:  invalid cidr value: "10.0.0.1/8"
LINE 1: SELECT '10.0.0.1/8'::cidr;
               ^
DETAIL:  Value has bits set to right of mask.
```

A `cidr` is a network: host bits must be zero (`10.0.0.0/8`). `inet` would accept it.

---

## Scoring

| Part | Topic | Max |
|---|---|---|
| 1 | Text, collation, regex | 12 |
| 2 | Full-text search | 10 |
| 3 | JSON | 14 |
| 4 | Arrays | 10 |
| 5 | Enums, domains, composites, ranges, exclusion | 14 |
| 6 | UUIDs, generated columns, `bytea`, network | 10 |
| | **Total** | **70** |

**My score: _____ / 70**

| Score | Verdict |
|---|---|
| 63–70 | Excellent. You can use PostgreSQL's type system like a senior engineer. |
| 56–62 | Pass. Redo what you missed, then start Phase 9. |
| 45–55 | Re-read the days behind your two weakest parts; retake those parts. |
| < 45 | Repeat Days 66–71 before Phase 9. |

**Special rules:** whatever your total,

- any error in **25**, **27** or **31** → re-read Day 68, Parts 2 and 4 (precedence, `null`s,
  `jsonb_set`);
- any error in **40** or **45** → re-read Day 69, Parts 2 and 4;
- any error in **53**, **58** or **60** → re-read Day 70, Parts 4–5 (half-open ranges, exclusion
  constraints): double bookings are the kind of bug that reaches customers.

### Diagnostic

| Weak part | Re-read |
|---|---|
| 1 | Day 66, Parts 1–3 and 5–6 |
| 2 | Day 67, Parts 2–5 |
| 3 | Day 68, Parts 2–7 |
| 4 | Day 69, Parts 2–6 |
| 5 | Day 70, Parts 1–5 |
| 6 | Day 71, Parts 1–2 |

---

## What's next

**Phase 9 — Indexing & Performance (Days 73–81).**

**Day 73 — Storage internals.** Before indexes make sense, you need to know what they point
**at**. How PostgreSQL stores a table on disk: 8 kB pages, heap tuples and their headers, the
`ctid` that locates a row, TOAST for large values, fillfactor, table bloat, row-size arithmetic,
and why PostgreSQL's heap tables differ from InnoDB's clustered storage.
