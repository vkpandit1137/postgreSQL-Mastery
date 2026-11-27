# Day 69 — Arrays

> **Phase** 8 · Advanced Data Types
> **Level** Intermediate
> **Time** 120 minutes
> **Prerequisites** Days 01–68 (especially Day 23: `array_agg`; Day 37: `ANY`/`ALL` with subqueries)
> **New concepts** array types (`integer[]`, `text[]`) · `ARRAY[…]` and `'{…}'` literals (quoting, `NULL`) · `ARRAY(subquery)` · 1-based subscripts, out-of-range `NULL`, slices · `cardinality`, `array_length`, `array_ndims`, `array_dims` · multidimensional arrays · declared sizes aren't enforced · `array_append`, `array_prepend`, `array_cat`, `||`, `array_remove`, `array_replace`, `array_position(s)` · `array_to_string`, `string_to_array` · `= ANY(array)`, `<> ALL(array)` and their `NULL`/empty cases · `@>`, `<@`, `&&` · array comparison · `unnest` (`WITH ORDINALITY`, several arrays) · the `unnest`/`array_agg` round trip · arrays as query parameters · array columns: good uses, the missing foreign keys, and GIN indexes (preview)

---

## Why this matters

You've already been using arrays without the name: `regexp_match` returned one (Day 66),
JSON paths like `'{metadata,coupon}'` were one (Day 68), and every `CHECK (status IN (…))` in
`shopdb` is stored as `status = ANY (ARRAY[…])` (look at `\d orders`). Arrays are a value that
holds a **list**.

They're genuinely useful: passing a list of IDs as **one** query parameter, collecting values
per group with `array_agg`, tags on a product, small fixed lists. They're also a classic way
to quietly break normalization. Today: every everyday operation, the subtle `NULL` and
empty-array cases, and the design rule for when a list deserves its own table.

---

## Part 1 — Making arrays

```sql
SELECT ARRAY[10, 20, 30]             AS constructor,
       '{10,20,30}'::integer[]        AS literal,
       pg_typeof(ARRAY['x', 'y'])     AS type_of_text_array,
       '{"a b",c,"d,e",NULL,"NULL"}'::text[] AS quoting;
```

```
 constructor |  literal   | type_of_text_array |           quoting
-------------+------------+--------------------+-----------------------------
 {10,20,30}  | {10,20,30} | text[]             | {"a b",c,"d,e",NULL,"NULL"}
(1 row)
```

- `ARRAY[…]` builds an array from expressions; its type comes from the elements.
- `'{…}'` is the text form. Elements containing spaces, commas or braces need double quotes.
  A bare `NULL` is an SQL `NULL` element; `"NULL"` is the four-letter string.
- The type is written `element_type[]`: `integer[]`, `text[]`, `date[]`.

All elements must have one type:

```sql
SELECT ARRAY[1, 'a'];
```

```
ERROR:  invalid input syntax for type integer: "a"
LINE 1: SELECT ARRAY[1, 'a'];
                        ^
```

An empty array needs its type spelled out:

```sql
SELECT ARRAY[]::integer[] AS empty_ok;
```

```
 empty_ok
----------
 {}
(1 row)
```

`ARRAY(subquery)` turns a one-column result into an array (and keeps the subquery's order):

```sql
SELECT ARRAY(SELECT product_id FROM products WHERE category_id = 3 ORDER BY product_id) AS laptops;
```

```
 laptops
---------
 {1,2,3}
(1 row)
```

---

## Part 2 — Reading arrays

Subscripts start at **1**, not 0 (unlike JSON arrays, Day 68):

```sql
SELECT (ARRAY[10, 20, 30])[1] AS first, (ARRAY[10, 20, 30])[0] AS zero, (ARRAY[10, 20, 30])[4] AS past_end,
       (ARRAY[10, 20, 30])[2:3] AS slice, (ARRAY[10, 20, 30])[:2] AS first_two, (ARRAY[10, 20, 30])[2:] AS from_two;
```

```
 first | zero | past_end |  slice  | first_two | from_two
-------+------+----------+---------+-----------+----------
    10 |    ␀ |        ␀ | {20,30} | {10,20}   | {20,30}
(1 row)
```

An out-of-range subscript is `NULL`, not an error. A slice `[m:n]` returns an array. The
parentheses around `ARRAY[…]` are required before a subscript.

```sql
SELECT cardinality(ARRAY[1, 2, 3])        AS elements,
       array_length(ARRAY[1, 2, 3], 1)    AS length_dim1,
       cardinality('{}'::integer[])       AS empty_cardinality,
       array_length('{}'::integer[], 1)   AS empty_length;
```

```
 elements | length_dim1 | empty_cardinality | empty_length
----------+-------------+-------------------+--------------
        3 |           3 |                 0 |            ␀
(1 row)
```

⚠️ `array_length` of an **empty** array is `NULL`, not 0. `cardinality` returns 0. Use
`cardinality` for "how many elements".

### Multidimensional arrays

```sql
SELECT ARRAY[[1, 2], [3, 4]] AS matrix, (ARRAY[[1, 2], [3, 4]])[2][1] AS row2_col1,
       array_ndims(ARRAY[[1, 2], [3, 4]]) AS dims, array_dims(ARRAY[[1, 2], [3, 4]]) AS bounds;
```

```
    matrix     | row2_col1 | dims |   bounds
---------------+-----------+------+------------
 {{1,2},{3,4}} |         3 |    2 | [1:2][1:2]
(1 row)
```

They must be rectangular:

```sql
SELECT ARRAY[[1, 2], [3]];
```

```
ERROR:  multidimensional arrays must have array expressions with matching dimensions
```

### Declared sizes are not enforced

```sql
CREATE TABLE lab_sizes (three integer[3]);
INSERT INTO lab_sizes VALUES ('{1,2,3,4,5}'), ('{{1,2},{3,4}}');
SELECT three, cardinality(three) AS elements, array_ndims(three) AS dims FROM lab_sizes;
DROP TABLE lab_sizes;
```

```
CREATE TABLE
INSERT 0 2
     three     | elements | dims
---------------+----------+------
 {1,2,3,4,5}   |        5 |    1
 {{1,2},{3,4}} |        4 |    2
(2 rows)

DROP TABLE
```

The docs: *"declaring the array size or number of dimensions in `CREATE TABLE` is simply
documentation; it does not affect run-time behavior."* `integer[3]` accepts five elements and
even a 2-D array. To enforce a size, use a `CHECK`
(`CHECK (cardinality(three) = 3 AND array_ndims(three) = 1)`).

---

## Part 3 — Changing arrays

```sql
SELECT array_append(ARRAY[1, 2], 3)        AS append,
       array_prepend(0, ARRAY[1, 2])       AS prepend,
       array_cat(ARRAY[1], ARRAY[2, 3])    AS cat,
       ARRAY[1, 2] || 3                    AS concat_element,
       ARRAY[1] || ARRAY[2, 3]             AS concat_arrays,
       array_remove(ARRAY[1, 2, 1, 3], 1)  AS remove_all_1s,
       array_replace(ARRAY[1, 2, 1], 1, 9) AS replace_1s,
       array_position(ARRAY['a', 'b', 'c'], 'b') AS position_of_b,
       array_positions(ARRAY[1, 2, 1], 1)  AS positions_of_1;
```

```
 append  | prepend |   cat   | concat_element | concat_arrays | remove_all_1s | replace_1s | position_of_b | positions_of_1
---------+---------+---------+----------------+---------------+---------------+------------+---------------+----------------
 {1,2,3} | {0,1,2} | {1,2,3} | {1,2,3}        | {1,2,3}       | {2,3}         | {9,2,9}    |             2 | {1,3}
(1 row)
```

`NULL`s propagate in surprising ways:

```sql
SELECT ARRAY[1, 2] || NULL::integer   AS append_null_element,
       ARRAY[1, 2] || NULL::integer[] AS concat_null_array,
       array_append(NULL::integer[], 1) AS append_to_null,
       cardinality(NULL::integer[])     AS cardinality_of_null;
```

```
 append_null_element | concat_null_array | append_to_null | cardinality_of_null
---------------------+-------------------+----------------+---------------------
 {1,2,NULL}          | {1,2}             | {1}            |                   ␀
(1 row)
```

Appending a `NULL` element adds `NULL`; concatenating a `NULL` array changes nothing; a `NULL`
array plus an element becomes a one-element array. A `NULL` **array** has no cardinality.

### Arrays and strings

```sql
SELECT array_to_string(ARRAY['a', NULL, 'c'], ',')      AS skips_nulls,
       array_to_string(ARRAY['a', NULL, 'c'], ',', '?') AS null_marker,
       string_to_array('a,b,,c', ',')                   AS empty_strings,
       string_to_array('a,b,,c', ',', '')               AS empty_as_null;
```

```
 skips_nulls | null_marker | empty_strings | empty_as_null
-------------+-------------+---------------+---------------
 a,c         | a,?,c       | {a,b,"",c}    | {a,b,NULL,c}
(1 row)
```

---

## Part 4 — Searching arrays

### `ANY` and `ALL` with arrays

Day 37 used `= ANY (subquery)`. The same operators take an **array**:

```sql
SELECT order_id, status FROM orders WHERE order_id = ANY ('{1,5,9}') ORDER BY order_id;
```

```
 order_id |  status
----------+-----------
        1 | delivered
        5 | delivered
        9 | delivered
(3 rows)
```

This is the standard way to pass a **list as one parameter** from application code:
`WHERE order_id = ANY ($1)` with `$1` bound to an array. One query text for any number of
IDs, unlike building `IN (1, 5, 9, …)` by string concatenation.

The edge cases follow three-valued logic (Day 9):

```sql
SELECT 2 = ANY (ARRAY[1, 2, 3])        AS found,
       5 <> ALL (ARRAY[1, 2, 3])       AS not_in_list,
       5 = ANY ('{}'::integer[])       AS any_of_empty,
       5 > ALL ('{}'::integer[])       AS all_of_empty,
       1 = ANY (ARRAY[1, NULL])        AS found_with_null,
       5 = ANY (ARRAY[1, NULL])        AS unknown_any,
       5 <> ALL (ARRAY[1, NULL])       AS unknown_all;
```

```
 found | not_in_list | any_of_empty | all_of_empty | found_with_null | unknown_any | unknown_all
-------+-------------+--------------+--------------+-----------------+-------------+-------------
 t     | t           | f            | t            | t               | ␀           | ␀
(1 row)
```

- `ANY` over an empty array is **false**; `ALL` over an empty array is **true** (nothing
  contradicts it).
- A `NULL` element makes a "not found" answer **unknown**: `5 <> ALL (ARRAY[1, NULL])` is
  `NULL`, the array form of Day 37's `NOT IN` + `NULL` disaster.

### Containment and overlap

```sql
SELECT ARRAY[1, 2, 3] @> ARRAY[3, 1] AS contains,
       ARRAY[1, 2] <@ ARRAY[1, 2, 3] AS is_contained_by,
       ARRAY[1, 2] && ARRAY[2, 9]    AS overlaps,
       ARRAY[1, 2] && ARRAY[8, 9]    AS no_overlap,
       ARRAY[1, 2, 2] @> ARRAY[2, 2, 2] AS duplicates_ignored;
```

```
 contains | is_contained_by | overlaps | no_overlap | duplicates_ignored
----------+-----------------+----------+------------+--------------------
 t        | t               | t        | f          | t
(1 row)
```

`@>` "contains all of", `<@` "is contained in", `&&` "shares at least one element". Order and
duplicates don't matter. Equality and `<`, though, compare **element by element**, like words
in a dictionary:

```sql
SELECT ARRAY[1, 2] = ARRAY[2, 1] AS equal, ARRAY[1, 2, 3] < ARRAY[1, 3] AS less;
```

```
 equal | less
-------+------
 f     | t
(1 row)
```

---

## Part 5 — Arrays to rows and back

`unnest` expands an array into rows. `WITH ORDINALITY` adds each element's position:

```sql
SELECT * FROM unnest(ARRAY['a', 'b', 'c']) WITH ORDINALITY AS u(letter, pos);
```

```
 letter | pos
--------+-----
 a      |   1
 b      |   2
 c      |   3
(3 rows)
```

Several arrays in one `unnest` are "zipped" side by side; the shorter is padded with
`NULL`:

```sql
SELECT * FROM unnest(ARRAY[1, 2, 3], ARRAY['x', 'y']) AS u(n, s);
```

```
 n | s
---+---
 1 | x
 2 | y
 3 | ␀
(3 rows)
```

The reverse is `array_agg` (Day 23), with `ORDER BY` and `DISTINCT`:

```sql
SELECT customer_id, array_agg(order_id ORDER BY order_date, order_id) AS orders,
       array_agg(DISTINCT status ORDER BY status) AS statuses
FROM   orders WHERE customer_id <= 3 GROUP BY customer_id ORDER BY customer_id;
```

```
 customer_id |        orders         |      statuses
-------------+-----------------------+---------------------
           1 | {3,15,27,40,50,59}    | {delivered,pending}
           2 | {5,24,43}             | {delivered}
           3 | {2,12,21,31,41,49,58} | {delivered,pending}
(3 rows)
```

### The round trip

`unnest`, transform the rows with ordinary SQL, `array_agg` back: for example, sort an
array's elements and remove duplicates:

```sql
SELECT ARRAY(SELECT DISTINCT x FROM unnest(ARRAY[3, 1, 2, 3, 1]) AS x ORDER BY x) AS sorted_distinct;
```

```
 sorted_distinct
-----------------
 {1,2,3}
(1 row)
```

---

## Part 6 — Array columns

A lab copy of products with tags:

```sql
CREATE TABLE lab_tagged (
    product_id   integer PRIMARY KEY,
    product_name text NOT NULL,
    tags         text[] NOT NULL DEFAULT '{}'
);
INSERT INTO lab_tagged (product_id, product_name, tags)
SELECT product_id, product_name,
       CASE category_id
           WHEN 3  THEN ARRAY['computer', 'portable']
           WHEN 4  THEN ARRAY['portable', 'mobile']
           WHEN 10 THEN ARRAY['computer', 'accessory']
           WHEN 9  THEN ARRAY['book']
           ELSE '{}'::text[]
       END
FROM   products;
UPDATE lab_tagged SET tags = tags || 'wireless'::text WHERE product_name IN ('Wireless Mouse', 'Bluetooth Speaker');
```

```
CREATE TABLE
INSERT 0 25
UPDATE 2
```

(`'wireless'::text` makes `||` append an element; with an untyped literal PostgreSQL can't
tell an element from an array.)

```sql
SELECT product_name, tags FROM lab_tagged WHERE tags @> ARRAY['portable'] ORDER BY product_name;
```

```
   product_name   |        tags
------------------+---------------------
 Budget Laptop 15 | {computer,portable}
 Laptop Air 13    | {computer,portable}
 Laptop Pro 14    | {computer,portable}
 Old Phone 2020   | {portable,mobile}
 Smartphone Mini  | {portable,mobile}
 Smartphone X     | {portable,mobile}
(6 rows)
```

```sql
SELECT tag, count(*) AS products
FROM   lab_tagged, unnest(tags) AS tag
GROUP  BY tag ORDER BY products DESC, tag;
```

```
    tag    | products
-----------+----------
 computer  |        8
 portable  |        6
 accessory |        5
 book      |        4
 mobile    |        3
 wireless  |        2
(6 rows)
```

```sql
SELECT product_name, tags FROM lab_tagged WHERE cardinality(tags) = 0 ORDER BY product_name LIMIT 3;
```

```
 product_name | tags
--------------+------
 Blender 500W | {}
 Bookshelf    | {}
 Chef Knife   | {}
(3 rows)
```

On big tables, `@>`, `<@` and `&&` on an array column can use a **GIN index** (Day 79).

### What an array column can't do

```sql
CREATE TABLE lab_tag_names (tag text PRIMARY KEY);
CREATE TABLE lab_tagged_fk (product_id integer PRIMARY KEY, tags text[] REFERENCES lab_tag_names);
```

```
CREATE TABLE
ERROR:  foreign key constraint "lab_tagged_fk_tags_fkey" cannot be implemented
DETAIL:  Key columns "tags" and "tag" are of incompatible types: text[] and text.
```

There's no foreign key **into array elements**: nothing stops a typo like `'portabel'`, and
renaming a tag means rewriting every array that contains it. Compare the junction-table design
(Day 26):

| | `tags text[]` column | junction table `product_tags (product_id, tag_id)` |
|---|---|---|
| Referential integrity | ❌ none | ✅ foreign keys |
| Rename a tag | rewrite every row containing it | one row in `tags` |
| Attributes of the link (who tagged, when) | ❌ | ✅ columns |
| "Products with tag X" | `tags @> ARRAY['x']` (GIN index) | join (B-tree indexes) |
| Read a product with its tags | one row | join or `array_agg` |
| Concurrent edits of one product's tags | rewrite the whole array, lock the row | insert/delete rows |

The docs make the same point: *"Arrays are not sets; searching for specific array elements can
be a sign of database misdesign. Consider using a separate table with a row for each item that
would be an array element."*

> **Rule:** use an array for a short list that's read and written **as a whole**, whose
> elements don't need integrity checks or their own attributes (a few tags, a list of
> phone extensions, precomputed IDs for a read model). If elements are **things** that other
> data refers to, they belong in a table.

```sql
DROP TABLE lab_tag_names, lab_tagged;
```

```
DROP TABLE
```

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Subscripts from 0 | `[0]` is `NULL`; you skip the first element | Arrays start at 1 (JSON arrays at 0) |
| 2 | `array_length` of an empty array | `NULL`, not 0 | `cardinality` |
| 3 | Trusting `integer[3]` | Any size and dimensions accepted | `CHECK (cardinality(…) = 3)` |
| 4 | `NULL` element and `<> ALL` | Unknown instead of true | Remove `NULL`s, or `NOT (x = ANY(…))` with care |
| 5 | `ANY('{}')` vs `ALL('{}')` | false vs true | Know the empty-array rule |
| 6 | `ARRAY[…] \|\| 'x'` with an untyped literal | Ambiguous: element or array? | Cast: `'x'::text` |
| 7 | `IN (…)` built by string concatenation | SQL injection, unbounded query texts | `= ANY ($1)` with an array parameter |
| 8 | Comparing arrays with `=` | Order matters: `{1,2} ≠ {2,1}` | `@>` both ways, or sort first |
| 9 | Foreign keys into array elements | Impossible | Junction table |
| 10 | Big, frequently updated arrays | Whole-array rewrite and row lock each change | Rows in a child table |

---

## Interview angles

- **Junior**: "How do you pass a list of IDs to a query?" → `WHERE id = ANY ($1)` with an
  array parameter.
- **Mid**: "Turn a comma-separated string column into rows." → `unnest(string_to_array(col,
  ','))`, then fix the design (it's a 1NF violation, Day 63).
- **Mid**: "Find products tagged with both X and Y" → `tags @> ARRAY['x', 'y']`; with any of
  them, `tags && ARRAY['x', 'y']`.
- **Senior**: "Array column or junction table for tags?" → Integrity, renames, link attributes
  and concurrency favour a table; read-as-a-whole simplicity and GIN containment favour an
  array. Many designs keep the table as the truth and an array as a cached read model.
- **Senior**: "Is an array column a 1NF violation?" → Strictly it's not atomic; practically
  it's fine when the list is used as one value, and a violation when you query, constrain or
  join on its elements (Day 63).

### 🏢 Reported in real interviews

- **Uber, Lyft** (reported, data engineering): "given a column of comma-separated values,
  count occurrences of each value": `unnest(string_to_array(…))` + `GROUP BY`. Part 5 and
  problem 15.
- **Instacart, DoorDash** (reported, backend): "store and query item tags; how would you index
  'has all of these tags'?" Part 6.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| lock | A marker a session places on a row or table so that others can't change it at the same moment. | — | Day 86 |
| GIN / GiST / BRIN | Specialised index types for full-text, arrays/JSON, geometry and very large ordered tables. | — | Day 79 |
| exclusion constraint | A constraint forbidding two rows whose values conflict by an operator, e.g. overlapping ranges. | — | Day 70 |
| read model | A denormalized copy of data shaped for fast reads, rebuilt or synced from the source of truth (CQRS). | — | Day 108 |

---

## Practice

> **Available:** everything from Days 1–68, plus everything about arrays above.
>
> **Not available:** `CREATE INDEX`, generated columns.

### Section A — Drill (new concept only)

1. Build `ARRAY['red', 'green', 'blue']` and return its second element and its last element
   (using `cardinality`).
2. Return the slice of elements 2–4 of `ARRAY[5, 10, 15, 20, 25]`.
3. Show `cardinality` and `array_length(…, 1)` for `'{}'::text[]`.
4. Append `'x'` to `ARRAY['a', 'b']` and prepend `'z'`.
5. Remove every `'b'` from `ARRAY['a', 'b', 'c', 'b']` and find the positions of `'b'` before
   removing.
6. Turn `'2025-03-10'` into an array of three integers.
7. Join `ARRAY['SQL', 'is', 'fun']` into one string with spaces.
8. Orders 2, 4 and 6: their statuses, using `= ANY`.
9. Show that `3 <> ALL (ARRAY[1, 2, NULL])` is `NULL`, and rewrite the condition so it's
   true.
10. Does `ARRAY['a', 'b', 'c']` contain both `'a'` and `'c'`? Does it overlap `ARRAY['x', 'c']`?
11. Unnest `ARRAY['mon', 'tue', 'wed']` with positions.
12. Zip `ARRAY[1, 2, 3]` and `ARRAY['one', 'two', 'three']` into rows.

### Section B — Combination (with Days 01–68)

13. For each category, an array of its product names in alphabetical order.
14. Customers whose set of order statuses is exactly `{delivered}` (every order delivered).
    Use `array_agg(DISTINCT …)`.
15. Count each word in `'red,blue,red,green,blue,red'` (split, unnest, group).
16. For each order of customer 1, an array of the product IDs it contains, and whether it
    contains product 17.
17. Products whose name contains **every** word of `'laptop pro'` (case-insensitive), using
    `string_to_array` and `@>`.
18. Using `lab_tagged` (rebuild it), find products that share at least one tag with
    "Laptop Pro 14", excluding itself.

### Section C — Recall (Days 54, 62, 66, 68)

19. (Day 68) Turn `'[{"sku": "A", "qty": 2}, {"sku": "B", "qty": 1}]'` into rows with typed
    columns.
20. (Day 66) Split `'one  two   three'` on runs of spaces with `regexp_split_to_table`.
21. (Day 62) Add a `tags text[] NOT NULL DEFAULT '{}'` column to a lab table. Is it a rewrite?
22. (Day 54) What's the difference between `GENERATED ALWAYS` and `GENERATED BY DEFAULT`
    identity columns?

### Section D — Challenge

23. Write a query that returns, for each customer, their **first three** order IDs as an array
    (by date), using an array slice.
24. An `orders.item_ids integer[]` column was added "for speed". List what can go wrong, and
    how you'd keep the speed without the risk.
25. Given `lab_matrix (id, m integer[][])` holding 2×2 matrices, write the query that returns
    each matrix's determinant (`m[1][1]*m[2][2] - m[1][2]*m[2][1]`), and add a `CHECK` that
    only 2×2 matrices are accepted.

---

## Solutions

### Section A

**1.**
```sql
SELECT a[2] AS second, a[cardinality(a)] AS last FROM (SELECT ARRAY['red', 'green', 'blue'] AS a) t;
```

```
 second | last
--------+------
 green  | blue
(1 row)
```

**2.**
```sql
SELECT (ARRAY[5, 10, 15, 20, 25])[2:4];
```

```
   array
------------
 {10,15,20}
(1 row)
```

**3.**
```sql
SELECT cardinality('{}'::text[]) AS cardinality, array_length('{}'::text[], 1) AS array_length;
```

```
 cardinality | array_length
-------------+--------------
           0 |            ␀
(1 row)
```

**4.**
```sql
SELECT array_prepend('z', array_append(ARRAY['a', 'b'], 'x')) AS result;
```

```
  result
-----------
 {z,a,b,x}
(1 row)
```

**5.**
```sql
SELECT array_positions(ARRAY['a', 'b', 'c', 'b'], 'b') AS b_positions, array_remove(ARRAY['a', 'b', 'c', 'b'], 'b') AS without_b;
```

```
 b_positions | without_b
-------------+-----------
 {2,4}       | {a,c}
(1 row)
```

**6.**
```sql
SELECT string_to_array('2025-03-10', '-')::integer[] AS parts;
```

```
    parts
-------------
 {2025,3,10}
(1 row)
```

**7.**
```sql
SELECT array_to_string(ARRAY['SQL', 'is', 'fun'], ' ');
```

```
 array_to_string
-----------------
 SQL is fun
(1 row)
```

**8.**
```sql
SELECT order_id, status FROM orders WHERE order_id = ANY (ARRAY[2, 4, 6]) ORDER BY order_id;
```

```
 order_id |  status
----------+-----------
        2 | delivered
        4 | cancelled
        6 | delivered
(3 rows)
```

**9.**
```sql
SELECT 3 <> ALL (ARRAY[1, 2, NULL]) AS with_null, 3 <> ALL (array_remove(ARRAY[1, 2, NULL], NULL)) AS nulls_removed;
```

```
 with_null | nulls_removed
-----------+---------------
 ␀         | t
(1 row)
```

`array_remove(…, NULL)` removes `NULL` elements. Whether "not in a list with unknowns" should be
true is a business decision; removing the `NULL`s says "ignore unknowns".

**10.**
```sql
SELECT ARRAY['a', 'b', 'c'] @> ARRAY['a', 'c'] AS contains_both, ARRAY['a', 'b', 'c'] && ARRAY['x', 'c'] AS overlaps;
```

```
 contains_both | overlaps
---------------+----------
 t             | t
(1 row)
```

**11.**
```sql
SELECT * FROM unnest(ARRAY['mon', 'tue', 'wed']) WITH ORDINALITY AS d(day, pos);
```

```
 day | pos
-----+-----
 mon |   1
 tue |   2
 wed |   3
(3 rows)
```

**12.**
```sql
SELECT * FROM unnest(ARRAY[1, 2, 3], ARRAY['one', 'two', 'three']) AS z(n, word);
```

```
 n | word
---+-------
 1 | one
 2 | two
 3 | three
(3 rows)
```

### Section B

**13.**
```sql
SELECT c.category_name, array_agg(p.product_name ORDER BY p.product_name) AS products
FROM   categories c JOIN products p ON p.category_id = c.category_id
GROUP  BY c.category_name ORDER BY c.category_name;
```

```
 category_name |                                                   products
---------------+---------------------------------------------------------------------------------------------------------------
 Accessories   | {"Laptop Stand","Mechanical Keyboard","USB-C Hub","Webcam HD","Wireless Mouse"}
 Electronics   | {"Bluetooth Speaker","Noise Cancelling Headphones","Smart Watch","Tablet 10"}
 Furniture     | {Bookshelf,"Office Chair","Standing Desk"}
 Kitchen       | {"Blender 500W","Chef Knife","Coffee Maker"}
 Laptops       | {"Budget Laptop 15","Laptop Air 13","Laptop Pro 14"}
 Phones        | {"Old Phone 2020","Smartphone Mini","Smartphone X"}
 Programming   | {"Clean Code","Designing Data-Intensive Applications","SQL Performance Explained","The Pragmatic Programmer"}
(7 rows)
```

**14.**
```sql
SELECT c.first_name, c.last_name, array_agg(DISTINCT o.status) AS statuses
FROM   customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP  BY c.customer_id, c.first_name, c.last_name
HAVING array_agg(DISTINCT o.status) = ARRAY['delivered']
ORDER  BY c.last_name;
```

```
 first_name | last_name |  statuses
------------+-----------+-------------
 Tom        | Becker    | {delivered}
 Marie      | Dubois    | {delivered}
 Rajesh     | Kumar     | {delivered}
 Lucas      | Meyer     | {delivered}
 Ingrid     | Nilsson   | {delivered}
 Michael    | O'Connor  | {delivered}
 Carlos     | Silva     | {delivered}
 Yuki       | Tanaka    | {delivered}
(8 rows)
```

`array_agg(DISTINCT …)` sorts its elements, so comparing with `=` is safe here. (`bool_and(status
= 'delivered')`, Day 23, says the same more directly.)

**15.**
```sql
SELECT word, count(*) FROM unnest(string_to_array('red,blue,red,green,blue,red', ',')) AS word
GROUP  BY word ORDER BY count(*) DESC, word;
```

```
 word  | count
-------+-------
 red   |     3
 blue  |     2
 green |     1
(3 rows)
```

**16.**
```sql
SELECT o.order_id, array_agg(oi.product_id ORDER BY oi.product_id) AS products,
       17 = ANY (array_agg(oi.product_id)) AS has_clean_code
FROM   orders o JOIN order_items oi ON oi.order_id = o.order_id
WHERE  o.customer_id = 1
GROUP  BY o.order_id ORDER BY o.order_id;
```

```
 order_id |  products  | has_clean_code
----------+------------+----------------
        3 | {17,18,19} | t
       15 | {12,13}    | f
       27 | {12,13}    | f
       40 | {24}       | f
       50 | {22,24}    | f
       59 | {24}       | f
(6 rows)
```

**17.**
```sql
SELECT product_name FROM products
WHERE  string_to_array(lower(product_name), ' ') @> string_to_array('laptop pro', ' ')
ORDER  BY product_name;
```

```
 product_name
---------------
 Laptop Pro 14
(1 row)
```

**18.**
```sql
CREATE TABLE lab_tagged (product_id integer PRIMARY KEY, product_name text NOT NULL, tags text[] NOT NULL DEFAULT '{}');
INSERT INTO lab_tagged
SELECT product_id, product_name,
       CASE category_id WHEN 3 THEN ARRAY['computer', 'portable'] WHEN 4 THEN ARRAY['portable', 'mobile']
                        WHEN 10 THEN ARRAY['computer', 'accessory'] WHEN 9 THEN ARRAY['book'] ELSE '{}'::text[] END
FROM   products;
SELECT t.product_name, t.tags
FROM   lab_tagged t, lab_tagged me
WHERE  me.product_name = 'Laptop Pro 14' AND t.product_id <> me.product_id AND t.tags && me.tags
ORDER  BY t.product_name;
DROP TABLE lab_tagged;
```

```
CREATE TABLE
INSERT 0 25
    product_name     |         tags
---------------------+----------------------
 Budget Laptop 15    | {computer,portable}
 Laptop Air 13       | {computer,portable}
 Laptop Stand        | {computer,accessory}
 Mechanical Keyboard | {computer,accessory}
 Old Phone 2020      | {portable,mobile}
 Smartphone Mini     | {portable,mobile}
 Smartphone X        | {portable,mobile}
 USB-C Hub           | {computer,accessory}
 Webcam HD           | {computer,accessory}
 Wireless Mouse      | {computer,accessory}
(10 rows)

DROP TABLE
```

### Section C

**19.**
```sql
SELECT * FROM jsonb_to_recordset('[{"sku": "A", "qty": 2}, {"sku": "B", "qty": 1}]') AS x(sku text, qty integer);
```

```
 sku | qty
-----+-----
 A   |   2
 B   |   1
(2 rows)
```

**20.**
```sql
SELECT w FROM regexp_split_to_table('one  two   three', '\s+') AS w;
```

```
   w
-------
 one
 two
 three
(3 rows)
```

**21.**
```sql
CREATE TABLE lab_c21 (id integer PRIMARY KEY);
INSERT INTO lab_c21 SELECT g FROM generate_series(1, 100) AS g(g);
CREATE TABLE lab_c21_files (step text, filenode oid);
INSERT INTO lab_c21_files VALUES ('before', pg_relation_filenode('lab_c21'));
ALTER TABLE lab_c21 ADD COLUMN tags text[] NOT NULL DEFAULT '{}';
INSERT INTO lab_c21_files VALUES ('after', pg_relation_filenode('lab_c21'));
SELECT count(DISTINCT filenode) AS files FROM lab_c21_files;
DROP TABLE lab_c21, lab_c21_files;
```

```
CREATE TABLE
INSERT 0 100
CREATE TABLE
INSERT 0 1
ALTER TABLE
INSERT 0 1
 files
-------
     1
(1 row)

DROP TABLE
```

No rewrite: `'{}'` is a constant default, stored once in the catalog (Day 62).

**22.** `ALWAYS`: the database always generates the value; an explicit value is an error unless
you write `OVERRIDING SYSTEM VALUE`. `BY DEFAULT`: the value is generated only when you don't
supply one, so explicit values (e.g. during a data load) are accepted, which can later collide
with generated ones unless you `setval` the sequence (Day 54).

### Section D

**23.**
```sql
SELECT c.customer_id, (array_agg(o.order_id ORDER BY o.order_date, o.order_id))[1:3] AS first_three
FROM   customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP  BY c.customer_id ORDER BY c.customer_id LIMIT 5;
```

```
 customer_id | first_three
-------------+-------------
           1 | {3,15,27}
           2 | {5,24,43}
           3 | {2,12,21}
           4 | {7,35}
           5 | {6,20,37}
(5 rows)
```

Customers with fewer than three orders get a shorter array: a slice past the end just stops.

**24.** No foreign keys: an `item_ids` element can name a product that doesn't exist, or one
that's deleted later. It duplicates `order_items` (drift, Day 64), can't hold per-item facts
(quantity, price), every change rewrites the whole array, and `item_ids = ARRAY[…]` comparisons
depend on order. Keep `order_items` as the source of truth; if reads need "an order with its item
IDs" in one row, compute it with `array_agg` (fast with an index on `order_items.order_id`,
Day 74), or keep a read-model table refreshed from it with a reconciliation check.

**25.**
```sql
CREATE TABLE lab_matrix (
    id integer PRIMARY KEY,
    m  integer[] NOT NULL CHECK (array_ndims(m) = 2 AND array_length(m, 1) = 2 AND array_length(m, 2) = 2)
);
INSERT INTO lab_matrix VALUES (1, '{{1,2},{3,4}}'), (2, '{{2,0},{0,3}}');
SELECT id, m[1][1] * m[2][2] - m[1][2] * m[2][1] AS determinant FROM lab_matrix ORDER BY id;
```

```
CREATE TABLE
INSERT 0 2
 id | determinant
----+-------------
  1 |          -2
  2 |           6
(2 rows)
```

```sql
INSERT INTO lab_matrix VALUES (3, '{1,2,3,4}');
```

```
ERROR:  new row for relation "lab_matrix" violates check constraint "lab_matrix_m_check"
DETAIL:  Failing row contains (3, {1,2,3,4}).
```

```sql
DROP TABLE lab_matrix;
```

```
DROP TABLE
```

The column type is just `integer[]` (dimensions are never enforced); the `CHECK` does the
enforcing.

---

## Day 69 Checklist

- [ ] I can build arrays with `ARRAY[…]`, `'{…}'` and `ARRAY(subquery)`, quoting elements correctly
- [ ] I index from 1, slice with `[m:n]`, and use `cardinality` for counts
- [ ] I know declared array sizes aren't enforced, and enforce them with `CHECK`
- [ ] I can append, concatenate, remove, replace and find elements
- [ ] I can use `= ANY` / `<> ALL` with arrays, including the empty and `NULL` cases
- [ ] I can test containment and overlap with `@>`, `<@`, `&&`
- [ ] I can `unnest` (with ordinality) and `array_agg` back
- [ ] I can pass a list of values as one array parameter
- [ ] I can decide between an array column and a junction table

---

## What's next

**Day 70 — Enums, domains, composite types and ranges.** Types you **define**: an `ENUM` for a
fixed set of labels, a **domain** that bundles a type with its constraints, **composite types**,
and **ranges** (`int4range`, `daterange`, `tstzrange`) with their operators, plus the
**exclusion constraint** that finally enforces "no two bookings of one room may overlap".
