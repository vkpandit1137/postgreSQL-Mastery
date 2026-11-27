# Day 70 — Enums, Domains, Composite Types, Ranges and Exclusion Constraints

> **Phase** 8 · Advanced Data Types
> **Level** Intermediate → Advanced
> **Time** 150 minutes
> **Prerequisites** Days 01–69 (especially Day 55: constraints; Day 64: history tables)
> **New concepts** `CREATE TYPE … AS ENUM`, enum ordering, `enum_range`, `ALTER TYPE … ADD VALUE` / `RENAME VALUE` (and no removal) · enum vs `CHECK` vs lookup table · `CREATE DOMAIN` with `CHECK`, `ALTER DOMAIN`, the domain `NOT NULL` caveat · composite types: `CREATE TYPE … AS (…)`, `ROW(…)`, `(col).field`, `(col).*` · range types: `int4range`, `numrange`, `daterange`, `tstzrange` · bounds `[` `(` and canonical form · empty and unbounded ranges · `lower`, `upper`, `isempty`, `lower_inc`, `upper_inf` · operators `@>`, `<@`, `&&`, `<<`, `>>`, `-|-`, `*`, `+`, `-` · multiranges and `range_agg` · exclusion constraints `EXCLUDE USING gist (… WITH =, … WITH &&)` and `btree_gist`

---

## Why this matters

So far every type was built in. PostgreSQL lets you **define** types, and that's a way to put
more business rules into the schema:

- an **enum** for a fixed set of labels with a meaningful order (`low < normal < high`);
- a **domain**: "an email is text matching this pattern", defined once, reused in every table;
- a **composite type**: a value with fields, like money with its currency;
- a **range**: a period of time, a span of prices, a set of seat numbers, as **one** value
  with operators for "contains", "overlaps", "is adjacent to".

Ranges lead to the day's payoff. On Day 64 we wrote a history table and said overlapping
periods "need an exclusion constraint"; on Day 65 the hotel example said the same about double
bookings. Today you write that constraint, and the database itself makes double booking
impossible.

---

## Part 1 — Enums

```sql
CREATE TYPE lab_priority AS ENUM ('low', 'normal', 'high', 'urgent');
SELECT enum_range(NULL::lab_priority) AS all_values,
       'high'::lab_priority > 'normal'::lab_priority AS high_beats_normal;
```

```
CREATE TYPE
        all_values        | high_beats_normal
--------------------------+-------------------
 {low,normal,high,urgent} | t
(1 row)
```

An enum is a fixed list of labels **in declared order**: comparisons and `ORDER BY` follow the
declaration, not the alphabet. That's the main thing a text column with a `CHECK` can't do.

```sql
CREATE TABLE lab_jobs (job_id integer PRIMARY KEY, priority lab_priority NOT NULL);
INSERT INTO lab_jobs VALUES (1, 'normal'), (2, 'urgent'), (3, 'low'), (4, 'high');
SELECT job_id, priority FROM lab_jobs ORDER BY priority DESC;
```

```
CREATE TABLE
INSERT 0 4
 job_id | priority
--------+----------
      2 | urgent
      4 | high
      1 | normal
      3 | low
(4 rows)
```

```sql
INSERT INTO lab_jobs VALUES (5, 'critical');
```

```
ERROR:  invalid input value for enum lab_priority: "critical"
LINE 1: INSERT INTO lab_jobs VALUES (5, 'critical');
                                        ^
```

Values are checked like a `CHECK (… IN (…))`. Two surprises. An enum isn't text, so comparing
with a **text** value needs a cast (a quoted literal is fine, because it's converted to the
enum):

```sql
SELECT job_id FROM lab_jobs WHERE priority = 'high'::text;
```

```
ERROR:  operator does not exist: lab_priority = text
LINE 1: SELECT job_id FROM lab_jobs WHERE priority = 'high'::text;
                                                   ^
HINT:  No operator matches the given name and argument types. You might need to add explicit type casts.
```

```sql
SELECT job_id FROM lab_jobs WHERE priority::text = 'high' OR priority = 'urgent' ORDER BY job_id;
```

```
 job_id
--------
      2
      4
(2 rows)
```

And changing the list is one-way:

```sql
ALTER TYPE lab_priority ADD VALUE 'blocker' AFTER 'urgent';
ALTER TYPE lab_priority ADD VALUE 'trivial' BEFORE 'low';
ALTER TYPE lab_priority RENAME VALUE 'trivial' TO 'minor';
SELECT enum_range(NULL::lab_priority);
```

```
ALTER TYPE
ALTER TYPE
ALTER TYPE
               enum_range
----------------------------------------
 {minor,low,normal,high,urgent,blocker}
(1 row)
```

```sql
ALTER TYPE lab_priority DROP VALUE 'minor';
```

```
ERROR:  syntax error at or near "VALUE"
LINE 1: ALTER TYPE lab_priority DROP VALUE 'minor';
                                     ^
```

There's no way to **remove** or reorder a value (only add at a position, or rename). Removing
means creating a new type and converting the column (`ALTER COLUMN … TYPE … USING`, Day 62).
And a value added inside a transaction can't be used until the transaction commits (Day 82).

| Fixed set of labels | `ENUM` | `text` + `CHECK (… IN …)` | lookup table + foreign key |
|---|---|---|---|
| Meaningful order | ✅ built in | needs a `CASE` | an `ordinal` column |
| Add a value | `ALTER TYPE … ADD VALUE` | change the `CHECK` (Day 62) | `INSERT` a row |
| Remove a value | ❌ new type + conversion | change the `CHECK` | `DELETE` (if unused) |
| Extra facts per value (label, colour, SLA) | ❌ | ❌ | ✅ columns |
| Storage | 4 bytes | the text | an integer key |
| Portable to other databases | MySQL has its own `ENUM`; others don't | ✅ | ✅ |

> **Rule of thumb:** enums for small, stable, ordered sets that never lose values (priorities,
> days of week); a `CHECK` for simple sets that may change; a lookup table when values carry
> data or are managed by users.

```sql
DROP TABLE lab_jobs;
DROP TYPE lab_priority;
```

```
DROP TABLE
DROP TYPE
```

---

## Part 2 — Domains

A **domain** is an existing type plus constraints, under a name:

```sql
CREATE DOMAIN lab_email AS text CHECK (VALUE ~ '^[^@\s]+@[^@\s]+\.[^@\s]+$');
CREATE DOMAIN lab_money AS numeric(12,2) CHECK (VALUE >= 0);
CREATE TABLE lab_invoices (
    invoice_id    integer PRIMARY KEY,
    billing_email lab_email NOT NULL,
    total         lab_money NOT NULL
);
INSERT INTO lab_invoices VALUES (1, 'ana@acme.test', 99.90);
INSERT INTO lab_invoices VALUES (2, 'not-an-email', 10);
```

```
CREATE DOMAIN
CREATE DOMAIN
CREATE TABLE
INSERT 0 1
ERROR:  value for domain lab_email violates check constraint "lab_email_check"
```

```sql
INSERT INTO lab_invoices VALUES (3, 'bo@acme.test', -5);
```

```
ERROR:  value for domain lab_money violates check constraint "lab_money_check"
```

`VALUE` stands for the value being checked. The rule is written **once** and used by every
column of the type, in every table, and in casts (`'x'::lab_email`). Constraints can be added
later, and existing data is checked:

```sql
ALTER DOMAIN lab_email ADD CONSTRAINT lab_email_lowercase CHECK (VALUE = lower(VALUE));
INSERT INTO lab_invoices VALUES (4, 'Bo@Acme.test', 10);
```

```
ALTER DOMAIN
ERROR:  value for domain lab_email violates check constraint "lab_email_lowercase"
```

### The domain `NOT NULL` caveat

A domain can be declared `NOT NULL`, but the docs warn it can still *"read as null"*, e.g. on
the nullable side of an outer join, and that a `NULL` produced by an empty subquery is
inserted without checking:

```sql
CREATE DOMAIN lab_required_code AS text NOT NULL;
CREATE TABLE lab_codes (id integer PRIMARY KEY, code lab_required_code);
INSERT INTO lab_codes VALUES (1, (SELECT code FROM lab_codes WHERE false));
SELECT id, code, code IS NULL AS is_null FROM lab_codes;
```

```
CREATE DOMAIN
CREATE TABLE
INSERT 0 1
 id | code | is_null
----+------+---------
  1 | ␀    | t
(1 row)
```

A `NULL` sits in a "NOT NULL" domain column. The docs' best practice: *"design a domain's
constraints so that a null value is allowed, and then to apply column `NOT NULL` constraints
to columns of the domain type"*, as `lab_invoices` does.

```sql
DROP TABLE lab_codes, lab_invoices;
DROP DOMAIN lab_required_code;
DROP DOMAIN lab_email;
DROP DOMAIN lab_money;
```

```
DROP TABLE
DROP DOMAIN
DROP DOMAIN
DROP DOMAIN
```

---

## Part 3 — Composite types

A **composite type** is a row shape used as a type: a value with named fields.

```sql
CREATE TYPE lab_price AS (amount numeric(12,2), currency char(3));
CREATE TABLE lab_offers (offer_id integer PRIMARY KEY, price lab_price NOT NULL);
INSERT INTO lab_offers VALUES (1, ROW(9.99, 'EUR')), (2, '(5.00,USD)');
SELECT offer_id, price, (price).amount, (price).currency FROM lab_offers ORDER BY offer_id;
```

```
CREATE TYPE
CREATE TABLE
INSERT 0 2
 offer_id |   price    | amount | currency
----------+------------+--------+----------
        1 | (9.99,EUR) |   9.99 | EUR
        2 | (5.00,USD) |   5.00 | USD
(2 rows)
```

`ROW(…)` (or the text form `'(…,…)'`) builds a value. To read a field, **parenthesize** the
column: without them, `price.amount` means "column `amount` of a table called `price`":

```sql
SELECT price.amount FROM lab_offers;
```

```
ERROR:  missing FROM-clause entry for table "price"
LINE 1: SELECT price.amount FROM lab_offers;
               ^
```

`(col).*` expands every field, and `UPDATE` can set one field:

```sql
UPDATE lab_offers SET price.amount = 10.49 WHERE offer_id = 1;
SELECT offer_id, (price).* FROM lab_offers ORDER BY offer_id;
DROP TABLE lab_offers;
DROP TYPE lab_price;
```

```
UPDATE 1
 offer_id | amount | currency
----------+--------+----------
        1 |  10.49 | EUR
        2 |   5.00 | USD
(2 rows)

DROP TABLE
DROP TYPE
```

(In `SET`, the field is written without parentheses: `SET price.amount = …`.) Every table
also **is** a composite type with the same name, which is how `to_jsonb(c)` turned a whole row
into JSON on Day 68.

Composite **columns** are rare in practice (two plain columns are easier to index and
constrain); composite **types** are common as function results (Day 91).

---

## Part 4 — Range types

A **range** is one value meaning "everything from A to B":

| Type | Of |
|---|---|
| `int4range`, `int8range` | `integer`, `bigint` |
| `numrange` | `numeric` |
| `daterange` | `date` |
| `tsrange`, `tstzrange` | `timestamp`, `timestamptz` |

```sql
SELECT int4range(1, 5)            AS default_bounds,
       int4range(1, 5, '[]')      AS inclusive,
       '(1,5]'::int4range         AS exclusive_lower,
       numrange(1.5, 2.5, '[]')   AS numeric_range,
       daterange('2025-03-01', '2025-03-04') AS stay;
```

```
 default_bounds | inclusive | exclusive_lower | numeric_range |          stay
----------------+-----------+-----------------+---------------+-------------------------
 [1,5)          | [1,6)     | [2,6)           | [1.5,2.5]     | [2025-03-01,2025-03-04)
(1 row)
```

`[` and `]` include the bound; `(` and `)` exclude it. The default is `[)`: lower included,
upper excluded, the **half-open** form of Days 15 and 64. For **discrete** types (integers,
dates) PostgreSQL rewrites every range into `[)`: `[1,5]` becomes `[1,6)`. Continuous types
(`numeric`, timestamps) keep what you wrote.

The stay above is the nights of 1, 2 and 3 March, checking out on the 4th:

```sql
SELECT upper(s) - lower(s) AS nights, lower(s) AS check_in, upper(s) AS check_out
FROM  (SELECT daterange('2025-03-01', '2025-03-04') AS s) t;
```

```
 nights |  check_in  | check_out
--------+------------+------------
      3 | 2025-03-01 | 2025-03-04
(1 row)
```

Empty and unbounded ranges:

```sql
SELECT int4range(3, 3) AS same_bounds, isempty(int4range(3, 3)) AS is_empty,
       int4range(NULL, 10) AS no_lower, daterange('2025-01-01', NULL) AS open_ended,
       upper_inf(daterange('2025-01-01', NULL)) AS upper_infinite,
       lower_inc('[1,5)'::int4range) AS lower_included, upper_inc('[1,5)'::int4range) AS upper_included;
```

```
 same_bounds | is_empty | no_lower |  open_ended   | upper_infinite | lower_included | upper_included
-------------+----------+----------+---------------+----------------+----------------+----------------
 empty       | t        | (,10)    | [2025-01-01,) | t              | t              | f
(1 row)
```

`[3,3)` contains nothing: it's `empty`. A missing bound means unbounded, like Day 64's
`valid_to IS NULL` meaning "still current", but as part of one value. A reversed range is an
error:

```sql
SELECT int4range(5, 1);
```

```
ERROR:  range lower bound must be less than or equal to range upper bound
```

### Range operators

```sql
SELECT int4range(1, 10) @> 5                   AS contains_element,
       int4range(1, 10) @> 10                  AS upper_excluded,
       int4range(1, 10) @> int4range(2, 4)     AS contains_range,
       int4range(1, 5)  && int4range(4, 8)     AS overlaps,
       int4range(1, 5)  && int4range(5, 8)     AS touching_not_overlapping,
       int4range(1, 5) -|- int4range(5, 8)     AS adjacent,
       int4range(1, 5)  << int4range(6, 8)     AS strictly_left;
```

```
 contains_element | upper_excluded | contains_range | overlaps | touching_not_overlapping | adjacent | strictly_left
------------------+----------------+----------------+----------+--------------------------+----------+---------------
 t                | f              | t              | t        | f                        | t        | t
(1 row)
```

With half-open ranges, `[1,5)` and `[5,8)` **touch** without overlapping: back-to-back bookings
are fine. That's why `[)` is the right default for periods.

```sql
SELECT int4range(1, 5) * int4range(3, 8) AS intersection,
       int4range(1, 5) + int4range(5, 8) AS union_of_adjacent,
       int4range(1, 10) - int4range(5, 15) AS difference;
```

```
 intersection | union_of_adjacent | difference
--------------+-------------------+------------
 [3,5)        | [1,8)             | [1,5)
(1 row)
```

`+` and `-` must produce **one** contiguous range:

```sql
SELECT int4range(1, 3) + int4range(5, 8);
```

```
ERROR:  result of range union would not be contiguous
```

### Multiranges and `range_agg`

PostgreSQL 14 added **multiranges**, sets of non-overlapping ranges, and `range_agg`, which
merges ranges:

```sql
SELECT range_agg(r) AS merged
FROM  (VALUES (int4range(1, 3)), (int4range(2, 5)), (int4range(8, 9))) AS v(r);
```

```
    merged
---------------
 {[1,5),[8,9)}
(1 row)
```

```sql
SELECT '{[1,3), [5,8)}'::int4multirange @> 6                  AS contains_6,
       int4multirange(int4range(1, 3), int4range(5, 8))        AS built_from_ranges,
       int4multirange(int4range(1, 3)) + int4multirange(int4range(5, 8)) AS union_with_gap;
```

```
 contains_6 | built_from_ranges | union_with_gap
------------+-------------------+----------------
 t          | {[1,3),[5,8)}     | {[1,3),[5,8)}
(1 row)
```

Where `int4range + int4range` failed on a gap, the **multirange** union simply keeps both
pieces. Use `range_agg` or multiranges whenever there can be gaps.

### Ranges in a query

Which employees were hired during 2023? Build the range once and use `@>`:

```sql
SELECT first_name, hire_date FROM employees
WHERE  daterange('2023-01-01', '2024-01-01') @> hire_date ORDER BY hire_date;
```

```
 first_name | hire_date
------------+------------
 Fatima     | 2023-05-02
 Liam       | 2023-11-13
(2 rows)
```

Exactly the half-open condition `hire_date >= '2023-01-01' AND hire_date < '2024-01-01'`, as
one value.

---

## Part 5 — Exclusion constraints: no overlaps, enforced

`UNIQUE` says "no two rows are **equal**". An **exclusion constraint** generalizes it: "no two
rows satisfy **these operators** all at once". For bookings: no two rows with the same room
**and** overlapping stays.

It's built on a GiST index (Day 79). `&&` on ranges is supported by GiST directly; `=` on a
plain `integer` needs the standard `btree_gist` extension (extensions are Day 103):

```sql
CREATE TABLE lab_try (room_id integer, stay daterange, EXCLUDE USING gist (room_id WITH =, stay WITH &&));
```

```
ERROR:  data type integer has no default operator class for access method "gist"
HINT:  You must specify an operator class for the index or define a default operator class for the data type.
```

```sql
CREATE EXTENSION btree_gist;
CREATE TABLE lab_bookings (
    booking_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    room_id    integer NOT NULL,
    guest      text NOT NULL,
    stay       daterange NOT NULL CHECK (NOT isempty(stay)),
    EXCLUDE USING gist (room_id WITH =, stay WITH &&)
);
INSERT INTO lab_bookings (room_id, guest, stay) VALUES
    (101, 'Ana', '[2025-03-01,2025-03-04)'),
    (101, 'Ben', '[2025-03-04,2025-03-06)'),
    (102, 'Cy',  '[2025-03-02,2025-03-05)');
```

```
CREATE EXTENSION
CREATE TABLE
INSERT 0 3
```

Ben checks in the day Ana checks out (adjacent, allowed); Cy is in another room. Now a double
booking:

```sql
INSERT INTO lab_bookings (room_id, guest, stay) VALUES (101, 'Di', '[2025-03-03,2025-03-05)');
```

```
ERROR:  conflicting key value violates exclusion constraint "lab_bookings_room_id_stay_excl"
DETAIL:  Key (room_id, stay)=(101, [2025-03-03,2025-03-05)) conflicts with existing key (room_id, stay)=(101, [2025-03-01,2025-03-04)).
```

The error names the conflicting row. Like a unique constraint, this holds under concurrency:
two sessions booking the same room at once can't both succeed, which no "check then insert"
application code can promise (Day 61). Who's in house on 4 March?

```sql
SELECT booking_id, room_id, guest FROM lab_bookings WHERE stay @> DATE '2025-03-04' ORDER BY booking_id;
```

```
 booking_id | room_id | guest
------------+---------+-------
          2 |     101 | Ben
          3 |     102 | Cy
(2 rows)
```

### Back to Day 64's price history

The same constraint makes overlapping price versions impossible:

```sql
CREATE TABLE lab_price_history (
    product_id integer NOT NULL,
    price      numeric(10,2) NOT NULL,
    valid      daterange NOT NULL,
    EXCLUDE USING gist (product_id WITH =, valid WITH &&)
);
INSERT INTO lab_price_history VALUES
    (1, 1999.00, '[2024-01-01,2025-01-01)'),
    (1, 1899.00, '[2025-01-01,)');
INSERT INTO lab_price_history VALUES (1, 1799.00, '[2025-06-01,2025-07-01)');
```

```
CREATE TABLE
INSERT 0 2
ERROR:  conflicting key value violates exclusion constraint "lab_price_history_product_id_valid_excl"
DETAIL:  Key (product_id, valid)=(1, [2025-06-01,2025-07-01)) conflicts with existing key (product_id, valid)=(1, [2025-01-01,)).
```

```sql
SELECT price FROM lab_price_history WHERE product_id = 1 AND valid @> DATE '2025-03-15';
```

```
  price
---------
 1899.00
(1 row)
```

"Price as of a date" is now `valid @> date`, and the database guarantees at most one row
matches.

```sql
DROP TABLE lab_bookings, lab_price_history;
DROP EXTENSION btree_gist;
```

```
DROP TABLE
DROP EXTENSION
```

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Planning to remove an enum value | No `DROP VALUE` | Choose enums only for stable sets; or a lookup table |
| 2 | Comparing an enum with a `text` value | *operator does not exist* | Cast one side |
| 3 | Domain `NOT NULL` | Can still hold or read as `NULL` | Nullable domain + column `NOT NULL` |
| 4 | `composite_col.field` | Read as a table name: error | `(composite_col).field` |
| 5 | Closed ranges for periods (`[]`) | Back-to-back periods overlap | Half-open `[)` |
| 6 | Forgetting discrete ranges are canonicalized | `[1,5]` displays as `[1,6)` | Expect `[)` form |
| 7 | `+` / `-` on ranges with gaps | Error | `range_agg`, multiranges |
| 8 | Non-overlap checked in application code | Races let double bookings in | Exclusion constraint |
| 9 | `EXCLUDE … (int_col WITH =, …)` without `btree_gist` | No operator class error | `CREATE EXTENSION btree_gist` |
| 10 | Empty ranges in an exclusion constraint | `empty` overlaps nothing, so it's never excluded | `CHECK (NOT isempty(…))` |

---

## Interview angles

- **Junior**: "How would you store a fixed list of statuses?" → Enum, `CHECK`, or lookup table,
  with one reason each.
- **Mid**: "How do you prevent double-booking a room?" → `daterange` + exclusion constraint
  `EXCLUDE USING gist (room_id WITH =, stay WITH &&)`; mention `btree_gist` and why app-level
  checks race.
- **Mid**: "Why half-open intervals?" → Adjacent periods don't overlap, durations are
  `upper - lower`, and there's no "23:59:59.999" fudge.
- **Senior**: "Enum or lookup table for order status?" → Ordering and storage vs. the inability
  to remove values and attach metadata; migration costs; portability.
- **Senior**: "How would you model room availability for a calendar UI?" → Bookings as ranges
  with an exclusion constraint; free time as the room's opening range minus `range_agg` of its
  bookings (a multirange difference).

### 🏢 Reported in real interviews

- **Airbnb, Booking.com, Expedia** (widely reported, backend/system design): "design a booking
  system that never double-books". Part 5; PostgreSQL's exclusion constraint is a strong answer
  that interviewers rarely expect.
- **Calendly, Google** (reported): "find overlapping meetings / free slots", i.e. range overlap
  and gaps. Part 4.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| extension | An add-on module installed into a database to provide extra types or functions. | `\dx` — lists installed extensions. | Day 103 |
| GiST index | A "generalized search tree" index type supporting overlap and containment (ranges, geometry); exclusion constraints are built on it. | — | Day 79 |
| transaction | A group of statements that succeed or fail as one unit — all of them happen, or none do. | — | Day 82 |
| isolation level | How much one transaction sees of others' concurrent changes. | `SHOW transaction_isolation;` | Day 83 |
| SQL function | A named, reusable query stored in the database (`CREATE FUNCTION`); can return composite types. | — | Day 91 |

---

## Practice

> **Available:** everything from Days 1–69, plus enums, domains, composite types, ranges,
> multiranges and exclusion constraints (with `btree_gist`).
>
> **Not available:** `CREATE INDEX`, triggers, transactions.
>
> Drop every `lab_` type, domain and table, and the extension, when you're done.

### Section A — Drill (new concept only)

1. Create an enum `lab_size` (`S`, `M`, `L`, `XL`) and show that `'XL' > 'M'`.
2. Add `XS` before `S`, then list all values.
3. Create a domain `lab_percent` (numeric between 0 and 100) and try `101`.
4. Show the domain `NOT NULL` caveat with an outer join.
5. Create a composite type `lab_point2 (x numeric, y numeric)` and compute the distance of
   `ROW(3, 4)` from the origin.
6. Show `int4range(10, 20, '[]')` and explain the output.
7. Is 20 in `int4range(10, 20)`? Is `int4range(12, 15)` inside it?
8. Do `[2025-01-01,2025-02-01)` and `[2025-02-01,2025-03-01)` overlap? Are they adjacent?
9. The intersection of `numrange(1.5, 4.0)` and `numrange(3.0, 10.0)`.
10. Merge `[1,4)`, `[3,6)` and `[10,12)` with `range_agg`.
11. A `tstzrange` for a meeting 09:00–10:30 UTC on 2025-03-10; does it contain 10:30?
12. Create a table with an exclusion constraint so that no two rows' `int4range` values
    overlap (no `btree_gist` needed). Insert an overlap.

### Section B — Combination (with Days 01–69)

13. Turn `shopdb` order statuses into an enum in a lab copy of `orders` (create the type,
    then convert with `ALTER COLUMN … TYPE … USING`). Then `ORDER BY status`.
14. For each order in a lab table of stays (`[order_date, order_date + 7)`, a "return window"),
    find pairs of the **same customer's** windows that overlap. Customer 1 only.
15. Using `daterange`, count `shopdb` orders per quarter of 2024 (build each quarter as a range).
16. A meeting-room table with an exclusion constraint on `(room, tstzrange)`. Book three
    meetings, one conflicting.
17. Using the bookings from Part 5 (rebuild them), compute each room's **free** periods in
    `[2025-03-01, 2025-03-08)` as a multirange (`datemultirange(range) - range_agg(stay)`).
18. Replace `lab_learn.course_prices`' design from Day 64 with a range and an exclusion
    constraint, and rewrite the "price as of" query.

### Section C — Recall (Days 55, 63, 67, 69)

19. (Day 69) Customers whose order statuses include both `delivered` and `pending`, with
    `array_agg` and `@>`.
20. (Day 67) Reviews containing the phrase **under load**.
21. (Day 63) What's the difference between 3NF and BCNF in one sentence?
22. (Day 55) Show that a `CHECK (stock >= 0)` accepts `NULL`, and add the missing constraint.

### Section D — Challenge

23. A car-rental schema: cars, and rentals with a `tstzrange`. Enforce "a car can't be rented
    twice at once", **but** allow overlapping rentals that were cancelled. (Hint: an exclusion
    constraint can have a `WHERE`.)
24. Compare storing a validity period as two columns (`valid_from`, `valid_to`) vs one
    `daterange`. What does each make easier or harder?
25. Explain to a teammate why "SELECT to check for an overlap, then INSERT" in application
    code allows double bookings, and how the exclusion constraint prevents it.

---

## Solutions

### Section A

**1.**
```sql
CREATE TYPE lab_size AS ENUM ('S', 'M', 'L', 'XL');
SELECT 'XL'::lab_size > 'M'::lab_size AS xl_bigger;
```

```
CREATE TYPE
 xl_bigger
-----------
 t
(1 row)
```

**2.**
```sql
ALTER TYPE lab_size ADD VALUE 'XS' BEFORE 'S';
SELECT enum_range(NULL::lab_size);
DROP TYPE lab_size;
```

```
ALTER TYPE
  enum_range
---------------
 {XS,S,M,L,XL}
(1 row)

DROP TYPE
```

**3.**
```sql
CREATE DOMAIN lab_percent AS numeric(5,2) CHECK (VALUE BETWEEN 0 AND 100);
SELECT 42.5::lab_percent AS ok;
SELECT 101::lab_percent;
```

```
CREATE DOMAIN
  ok
-------
 42.50
(1 row)
ERROR:  value for domain lab_percent violates check constraint "lab_percent_check"
```

**4.**
```sql
CREATE DOMAIN lab_nn AS integer NOT NULL;
CREATE TABLE lab_dd (id integer PRIMARY KEY, n lab_nn);
INSERT INTO lab_dd VALUES (1, 5);
SELECT one.x, d.n FROM (SELECT 1 AS x) one LEFT JOIN lab_dd d ON false;
DROP TABLE lab_dd;
DROP DOMAIN lab_nn;
DROP DOMAIN lab_percent;
```

```
CREATE DOMAIN
CREATE TABLE
INSERT 0 1
 x | n
---+---
 1 | ␀
(1 row)

DROP TABLE
DROP DOMAIN
DROP DOMAIN
```

**5.**
```sql
CREATE TYPE lab_point2 AS (x numeric, y numeric);
SELECT round(sqrt((p).x ^ 2 + (p).y ^ 2), 2) AS distance FROM (SELECT ROW(3, 4)::lab_point2 AS p) t;
DROP TYPE lab_point2;
```

```
CREATE TYPE
 distance
----------
     5.00
(1 row)

DROP TYPE
```

**6.**
```sql
SELECT int4range(10, 20, '[]');
```

```
 int4range
-----------
 [10,21)
(1 row)
```

Integers are discrete, so "10 to 20 inclusive" is stored in canonical `[)` form: up to 21
exclusive.

**7.**
```sql
SELECT int4range(10, 20) @> 20 AS has_20, int4range(10, 20) @> int4range(12, 15) AS has_12_15;
```

```
 has_20 | has_12_15
--------+-----------
 f      | t
(1 row)
```

**8.**
```sql
SELECT daterange('2025-01-01', '2025-02-01') && daterange('2025-02-01', '2025-03-01') AS overlap,
       daterange('2025-01-01', '2025-02-01') -|- daterange('2025-02-01', '2025-03-01') AS adjacent;
```

```
 overlap | adjacent
---------+----------
 f       | t
(1 row)
```

**9.**
```sql
SELECT numrange(1.5, 4.0) * numrange(3.0, 10.0) AS intersection;
```

```
 intersection
--------------
 [3.0,4.0)
(1 row)
```

**10.**
```sql
SELECT range_agg(r) FROM (VALUES (int4range(1, 4)), (int4range(3, 6)), (int4range(10, 12))) AS v(r);
```

```
    range_agg
-----------------
 {[1,6),[10,12)}
(1 row)
```

**11.**
```sql
SELECT m, m @> TIMESTAMPTZ '2025-03-10 10:30+00' AS contains_1030
FROM  (SELECT tstzrange('2025-03-10 09:00+00', '2025-03-10 10:30+00') AS m) t;
```

```
                          m                          | contains_1030
-----------------------------------------------------+---------------
 ["2025-03-10 09:00:00+00","2025-03-10 10:30:00+00") | f
(1 row)
```

**12.**
```sql
CREATE TABLE lab_slots (slot int4range NOT NULL, EXCLUDE USING gist (slot WITH &&));
INSERT INTO lab_slots VALUES ('[1,5)'), ('[5,9)');
INSERT INTO lab_slots VALUES ('[3,6)');
```

```
CREATE TABLE
INSERT 0 2
ERROR:  conflicting key value violates exclusion constraint "lab_slots_slot_excl"
DETAIL:  Key (slot)=([3,6)) conflicts with existing key (slot)=([1,5)).
```

```sql
DROP TABLE lab_slots;
```

```
DROP TABLE
```

### Section B

**13.**
```sql
CREATE TYPE lab_order_status AS ENUM ('pending', 'paid', 'shipped', 'delivered', 'returned', 'cancelled');
CREATE TABLE lab_orders_e (order_id integer PRIMARY KEY, status text NOT NULL);
INSERT INTO lab_orders_e SELECT order_id, status FROM orders;
ALTER TABLE lab_orders_e ALTER COLUMN status TYPE lab_order_status USING status::lab_order_status;
SELECT status, count(*) FROM lab_orders_e GROUP BY status ORDER BY status;
DROP TABLE lab_orders_e;
DROP TYPE lab_order_status;
```

```
CREATE TYPE
CREATE TABLE
INSERT 0 60
ALTER TABLE
  status   | count
-----------+-------
 pending   |     3
 paid      |     2
 shipped   |     3
 delivered |    47
 returned  |     2
 cancelled |     3
(6 rows)

DROP TABLE
DROP TYPE
```

Sorted in **lifecycle** order (the enum's declaration), not alphabetically.

**14.**
```sql
WITH w AS (
    SELECT order_id, customer_id, daterange(order_date, order_date + 7) AS return_window
    FROM   orders WHERE customer_id = 1
)
SELECT a.order_id AS first_order, b.order_id AS second_order, a.return_window * b.return_window AS overlap
FROM   w a JOIN w b ON a.customer_id = b.customer_id AND a.order_id < b.order_id AND a.return_window && b.return_window
ORDER  BY 1, 2;
```

```
 first_order | second_order | overlap
-------------+--------------+---------
(0 rows)
```

No rows: customer 1's orders are months apart, so no two return windows overlap. A useful
query that legitimately returns nothing.

**15.**
```sql
SELECT q.quarter, count(o.order_id) AS orders
FROM  (VALUES ('Q1', daterange('2024-01-01', '2024-04-01')), ('Q2', daterange('2024-04-01', '2024-07-01')),
              ('Q3', daterange('2024-07-01', '2024-10-01')), ('Q4', daterange('2024-10-01', '2025-01-01'))) AS q(quarter, r)
LEFT  JOIN orders o ON q.r @> o.order_date
GROUP BY q.quarter ORDER BY q.quarter;
```

```
 quarter | orders
---------+--------
 Q1      |     13
 Q2      |     13
 Q3      |     13
 Q4      |     13
(4 rows)
```

Thirteen orders in every quarter really is the data (a `date_trunc('quarter', …)` count
agrees). Each order falls in exactly one range because the quarters are half-open and adjacent.

**16.**
```sql
CREATE EXTENSION btree_gist;
CREATE TABLE lab_meetings (room text NOT NULL, during tstzrange NOT NULL, EXCLUDE USING gist (room WITH =, during WITH &&));
INSERT INTO lab_meetings VALUES
    ('Oak', '[2025-03-10 09:00+00,2025-03-10 10:00+00)'),
    ('Oak', '[2025-03-10 10:00+00,2025-03-10 11:00+00)'),
    ('Elm', '[2025-03-10 09:30+00,2025-03-10 10:30+00)');
INSERT INTO lab_meetings VALUES ('Oak', '[2025-03-10 09:45+00,2025-03-10 10:15+00)');
```

```
CREATE EXTENSION
CREATE TABLE
INSERT 0 3
ERROR:  conflicting key value violates exclusion constraint "lab_meetings_room_during_excl"
DETAIL:  Key (room, during)=(Oak, ["2025-03-10 09:45:00+00","2025-03-10 10:15:00+00")) conflicts with existing key (room, during)=(Oak, ["2025-03-10 09:00:00+00","2025-03-10 10:00:00+00")).
```

```sql
DROP TABLE lab_meetings;
```

```
DROP TABLE
```

**17.**
```sql
CREATE TABLE lab_bookings (room_id integer NOT NULL, stay daterange NOT NULL, EXCLUDE USING gist (room_id WITH =, stay WITH &&));
INSERT INTO lab_bookings VALUES (101, '[2025-03-01,2025-03-04)'), (101, '[2025-03-04,2025-03-06)'), (102, '[2025-03-02,2025-03-05)');
SELECT room_id, datemultirange(daterange('2025-03-01', '2025-03-08')) - range_agg(stay) AS free
FROM   lab_bookings GROUP BY room_id ORDER BY room_id;
DROP TABLE lab_bookings;
```

```
CREATE TABLE
INSERT 0 3
 room_id |                       free
---------+---------------------------------------------------
     101 | {[2025-03-06,2025-03-08)}
     102 | {[2025-03-01,2025-03-02),[2025-03-05,2025-03-08)}
(2 rows)

DROP TABLE
```

**18.**
```sql
CREATE TABLE lab_course_prices (
    course_id integer NOT NULL,
    price     numeric(8,2) NOT NULL CHECK (price >= 0),
    valid     daterange NOT NULL CHECK (NOT isempty(valid)),
    EXCLUDE USING gist (course_id WITH =, valid WITH &&)
);
INSERT INTO lab_course_prices VALUES
    (1, 59.00, '[2024-06-01,2025-01-01)'), (1, 49.00, '[2025-01-01,2025-03-01)'), (1, 55.00, '[2025-03-01,)');
SELECT price FROM lab_course_prices WHERE course_id = 1 AND valid @> DATE '2025-01-07';
DROP TABLE lab_course_prices;
DROP EXTENSION btree_gist;
```

```
CREATE TABLE
INSERT 0 3
 price
-------
 49.00
(1 row)

DROP TABLE
DROP EXTENSION
```

Day 64's `valid_from <= d AND (valid_to IS NULL OR d < valid_to)` became `valid @> d`, and
overlapping versions are now impossible instead of merely checked.

### Section C

**19.**
```sql
SELECT customer_id FROM orders GROUP BY customer_id
HAVING array_agg(status) @> ARRAY['delivered', 'pending'] ORDER BY customer_id;
```

```
 customer_id
-------------
           1
           3
          16
(3 rows)
```

**20.**
```sql
SELECT review_id, body FROM reviews
WHERE  to_tsvector('english', body) @@ phraseto_tsquery('english', 'under load') ORDER BY review_id;
```

```
 review_id |               body
-----------+-----------------------------------
         4 | Fans spin up under any real load.
        20 | Gets warm under load.
(2 rows)
```

**21.** 3NF allows a non-trivial FD `X → A` when A is a prime attribute even if X isn't a
superkey; BCNF allows it only when X is a superkey (Day 63).

**22.**
```sql
CREATE TABLE lab_c22 (id integer PRIMARY KEY, stock integer CHECK (stock >= 0));
INSERT INTO lab_c22 VALUES (1, NULL);
DELETE FROM lab_c22;
ALTER TABLE lab_c22 ALTER COLUMN stock SET NOT NULL;
INSERT INTO lab_c22 VALUES (2, NULL);
```

```
CREATE TABLE
INSERT 0 1
DELETE 1
ALTER TABLE
ERROR:  null value in column "stock" of relation "lab_c22" violates not-null constraint
DETAIL:  Failing row contains (2, null).
```

```sql
DROP TABLE lab_c22;
```

```
DROP TABLE
```

### Section D

**23.**
```sql
CREATE EXTENSION btree_gist;
CREATE TABLE lab_rentals (
    rental_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    car_id    integer NOT NULL,
    period    tstzrange NOT NULL,
    status    text NOT NULL CHECK (status IN ('booked', 'cancelled')),
    EXCLUDE USING gist (car_id WITH =, period WITH &&) WHERE (status <> 'cancelled')
);
INSERT INTO lab_rentals (car_id, period, status) VALUES (7, '[2025-03-01 09:00+00,2025-03-03 09:00+00)', 'cancelled');
INSERT INTO lab_rentals (car_id, period, status) VALUES (7, '[2025-03-02 09:00+00,2025-03-04 09:00+00)', 'booked');
INSERT INTO lab_rentals (car_id, period, status) VALUES (7, '[2025-03-03 09:00+00,2025-03-05 09:00+00)', 'booked');
```

```
CREATE EXTENSION
CREATE TABLE
INSERT 0 1
INSERT 0 1
ERROR:  conflicting key value violates exclusion constraint "lab_rentals_car_id_period_excl"
DETAIL:  Key (car_id, period)=(7, ["2025-03-03 09:00:00+00","2025-03-05 09:00:00+00")) conflicts with existing key (car_id, period)=(7, ["2025-03-02 09:00:00+00","2025-03-04 09:00:00+00")).
```

```sql
DROP TABLE lab_rentals;
DROP EXTENSION btree_gist;
```

```
DROP TABLE
DROP EXTENSION
```

The cancelled rental overlaps the second booking but is ignored by the constraint's `WHERE`;
the third conflicts with the active second one. (Cancelling a booking is an `UPDATE` to
`'cancelled'`, which takes it out of the constraint.)

**24.** Two columns: portable, simple to index separately, easy to read; but every query repeats
the half-open logic (and its `NULL` = open-ended case), nothing stops `valid_to < valid_from`
without a `CHECK`, and non-overlap can't be enforced declaratively. One `daterange`: `@>`, `&&`,
`-|-`, `*`, `range_agg` and multiranges; bounds and emptiness built in; an **exclusion
constraint**; but PostgreSQL-specific, and some tools and ORMs handle range types poorly. A
common compromise is two columns plus an exclusion constraint on `daterange(valid_from,
valid_to)`.

**25.** Two requests arrive together. Each runs `SELECT … WHERE room = 101 AND stay && $1`, and
each sees no conflict, because neither has inserted yet. Both then insert: a double booking.
Under default isolation (Day 83), nothing in that sequence stops it. An exclusion constraint is
checked by the database **at insert time against all rows, including uncommitted ones**:
the second insert waits for the first to commit and then fails with a conflict, exactly like
a unique constraint does for duplicates.

---

## Day 70 Checklist

- [ ] I can create and evolve an enum, and know it can't lose values
- [ ] I can choose between an enum, a `CHECK` and a lookup table
- [ ] I can define domains with `CHECK`s, and avoid the domain `NOT NULL` caveat
- [ ] I can create a composite type, build values with `ROW`, and read fields with `(col).field`
- [ ] I can write ranges with correct bounds, and explain canonical `[)` form
- [ ] I can use `@>`, `&&`, `-|-`, `*`, `+`, `-`, `range_agg` and multiranges
- [ ] I can prevent overlaps with an exclusion constraint (and know when `btree_gist` is needed)
- [ ] I can explain why application-level overlap checks race

---

## What's next

**Day 71 — UUIDs, generated columns, `bytea` and other types.** `uuid` and how to generate it
(and why random UUIDs make poor primary keys at scale), **generated columns**
(`GENERATED ALWAYS AS (…) STORED`, finally giving Day 67 and 68 their stored search vector and
promoted JSON fields), binary data in `bytea`, network types `inet`/`cidr`, and the `hstore`
key-value type.
