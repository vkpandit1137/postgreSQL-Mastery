# Day 53 — `CREATE TABLE` and Choosing Types

> **Phase** 7 · DDL & Data Modeling
> **Level** Intermediate: from today you're expected to read error messages and debug
> yourself; the explanations get shorter and the "why" gets longer
> **Time** 90–120 minutes
> **Prerequisites** Days 01–52
> **New concepts** DDL vs DML · `CREATE TABLE` · `DROP TABLE [IF EXISTS]`, `CREATE TABLE IF NOT EXISTS` · naming and the case-folding trap · a first `INSERT … VALUES` (full row, named columns, what goes into columns you skip) · type conversion on insert · text types: `text`, `varchar(n)`, `char(n)` · integer types and their ranges · `numeric(p, s)` vs `real`/`double precision` · why money is `numeric` · date/time types: `date`, `timestamp`, `timestamptz`, `interval` · `boolean` input forms · fixed type sizes · a first re-read of `datasets/01_schema.sql`

> ⏱ Run `SET timezone = 'UTC';` first.

---

## Why this matters

For 52 days you've **read** a schema someone else designed. Every table, column and
type was a given. From today you **write** them.

The first decision in any table is the **type** of each column, and it's surprisingly
consequential:

- A price stored as `real` drifts by fractions of a cent, and the accounts stop
  balancing (you'll see it happen below).
- An ID stored as `integer` runs out at 2,147,483,647, which a busy events table
  reaches in months.
- A timestamp stored **without** a time zone makes "orders placed today" wrong for
  every customer outside the server's time zone.
- A `varchar(50)` name column starts rejecting real people's names in production.

In the relational model (Day 26), every column has a **domain**: the set of values
it may hold. A SQL type is the database's way of enforcing that domain. Choosing
types is choosing what the database will accept, how it will compare and sort, and
how much space it will take.

**R4 comes due today.** On Day 3 you ran `datasets/01_schema.sql` without
understanding it. By the end of Phase 7 you'll understand every line; today you start.

---

## Part 1 — DDL, your lab tables, and `CREATE TABLE`

SQL statements come in families:

| Family | Stands for | Examples | Days |
|---|---|---|---|
| **DQL** | Data Query Language | `SELECT` | 2–52 |
| **DDL** | Data Definition Language | `CREATE`, `ALTER`, `DROP` | 53–65 |
| **DML** | Data Manipulation Language | `INSERT`, `UPDATE`, `DELETE` | 53 (a first look), 59–61 |

### The lab convention

You'll create practice tables in `shopdb`. To keep them apart from the nine real
tables, **prefix every practice table with `lab_`** and drop it when you're done.
`datasets/99_reset.sql` restores the nine real tables but leaves your `lab_` tables
alone (its header says so), so they're yours to clean up.

### Your first table

```sql
CREATE TABLE lab_notes (
    note_id    integer,
    title      text,
    body       text,
    created_at timestamptz
);
```

```
CREATE TABLE
```

The syntax is a name, then a parenthesised, comma-separated list of **column name +
type**. `psql` answers with the **command tag** `CREATE TABLE`. Look at it:

```sql
\d lab_notes
```

```
                        Table "public.lab_notes"
   Column   |           Type           | Collation | Nullable | Default
------------+--------------------------+-----------+----------+---------
 note_id    | integer                  |           |          |
 title      | text                     |           |          |
 body       | text                     |           |          |
 created_at | timestamp with time zone |           |          |
```

`timestamptz` is PostgreSQL's short name for `timestamp with time zone`. The empty
`Nullable` and `Default` columns mean *no rules yet*: every column accepts `NULL`,
and nothing is filled in automatically. Days 54–57 add those rules.

### Creating and dropping safely

```sql
CREATE TABLE lab_notes (x int);
```

```
ERROR:  relation "lab_notes" already exists
```

```sql
CREATE TABLE IF NOT EXISTS lab_notes (x int);
```

```
NOTICE:  relation "lab_notes" already exists, skipping
CREATE TABLE
```

⚠️ `IF NOT EXISTS` checks only the **name**. It didn't compare the columns: the table
still has the old four columns, not `x`. It's for scripts that may run twice, not a
way to update a table's definition (that's `ALTER TABLE`, Day 62).

`DROP TABLE` removes a table **and all its rows**, immediately and without asking:

```sql
DROP TABLE lab_notes;
```

```
DROP TABLE
```

```sql
DROP TABLE lab_notes;
```

```
ERROR:  table "lab_notes" does not exist
```

```sql
DROP TABLE IF EXISTS lab_notes;
```

```
NOTICE:  table "lab_notes" does not exist, skipping
DROP TABLE
```

There's no undo in `psql` by default. Transactions (Day 82) are how you get a safety
net; until then, `DROP` only `lab_` tables.

### Names: lower case, always

PostgreSQL **folds unquoted identifiers to lower case**. `CREATE TABLE Lab_Upper
(Col int)` creates `lab_upper` with a column `col`. Double quotes preserve case and
allow spaces, which then **must be quoted forever**:

```sql
CREATE TABLE "Lab Mixed" ("Order ID" int);
```

```
CREATE TABLE
```

```sql
SELECT * FROM lab_mixed;
```

```
ERROR:  relation "lab_mixed" does not exist
LINE 1: SELECT * FROM lab_mixed;
                      ^
```

Every query now needs `"Lab Mixed"` and `"Order ID"` exactly. This is the convention
from RULES Part 3: `snake_case`, lower case, plural table names. Tools that generate
quoted mixed-case names (some ORMs, spreadsheet imports) create exactly this pain.

```sql
DROP TABLE "Lab Mixed";
```

```
DROP TABLE
```

---

## Part 2 — A first `INSERT`

You need rows to test a table, so here's the minimum; Day 59 covers `INSERT` in depth.

```sql
CREATE TABLE lab_notes (
    note_id    integer,
    title      text,
    body       text,
    created_at timestamptz
);
```

```
CREATE TABLE
```

**All columns, in table order:**

```sql
INSERT INTO lab_notes VALUES (1, 'First note', 'Hello', '2025-07-07 09:30:00+00');
```

```
INSERT 0 1
```

`INSERT 0 1` means *one row inserted* (the `0` is a historical field, always 0 now).

**Named columns**: the ones you skip get `NULL` (their default, until Day 54 gives
them other defaults):

```sql
INSERT INTO lab_notes (note_id, title) VALUES (2, 'Only a title');
```

```
INSERT 0 1
```

```sql
SELECT * FROM lab_notes;
```

```
 note_id |    title     | body  |       created_at
---------+--------------+-------+------------------------
       1 | First note   | Hello | 2025-07-07 09:30:00+00
       2 | Only a title | ␀     | ␀
(2 rows)
```

> **Rule:** always name the columns in an `INSERT`. `INSERT INTO t VALUES (…)` depends
> on the table's column **order**, which changes when someone adds a column (Day 62),
> and your statement then silently puts values in the wrong columns, or fails.

### Errors and a silent conversion

```sql
INSERT INTO lab_notes VALUES (3, 'Too many', 'values', now(), 'extra');
```

```
ERROR:  INSERT has more expressions than target columns
LINE 1: ... lab_notes VALUES (3, 'Too many', 'values', now(), 'extra');
                                                              ^
```

```sql
INSERT INTO lab_notes (note_id, title) VALUES ('three', 'Bad id');
```

```
ERROR:  invalid input syntax for type integer: "three"
LINE 1: INSERT INTO lab_notes (note_id, title) VALUES ('three', 'Bad...
                                                       ^
```

The column's type is enforced: `'three'` isn't an integer. But watch this:

```sql
INSERT INTO lab_notes (note_id) VALUES (3.7);
```

```
INSERT 0 1
```

```sql
SELECT note_id FROM lab_notes WHERE note_id = 4;
```

```
 note_id
---------
       4
(1 row)
```

**No error.** `3.7` was a valid number, so PostgreSQL converted it to the column's
type (Day 2's casts), rounding it to **4**. The type protected you from `'three'` but
not from a lost fraction. A `CHECK` constraint (Day 55), or the right type, is how
you catch that.

```sql
DROP TABLE lab_notes;
```

```
DROP TABLE
```

---

## Part 3 — Text: `text`, `varchar(n)`, `char(n)`

```sql
CREATE TABLE lab_text (a varchar(5), b char(5), c text);
```

```
CREATE TABLE
```

```sql
INSERT INTO lab_text VALUES ('abc', 'abc', 'abc');
```

```
INSERT 0 1
```

```sql
SELECT a, b, c, length(a) AS la, length(b) AS lb, octet_length(b) AS ob,
       b = 'abc  ' AS b_eq, a = 'abc  ' AS a_eq, '[' || b || ']' AS b_concat
FROM lab_text;
```

```
  a  |   b   |  c  | la | lb | ob | b_eq | a_eq | b_concat
-----+-------+-----+----+----+----+------+------+----------
 abc | abc   | abc |  3 |  3 |  5 | t    | f    | [abc]
(1 row)
```

`char(5)` **padded** `'abc'` to 5 bytes on disk (`octet_length` 5), but `length()`
ignores the padding, comparisons ignore trailing spaces (`b = 'abc  '` is true), and
concatenation strips them. The docs call trailing spaces in `character` values
*"semantically insignificant"*, while in `varchar` and `text` they **are**
significant (`a = 'abc  '` is false). Two types, two rules: a steady source of bugs.

**What the length limit does:**

```sql
INSERT INTO lab_text (a) VALUES ('too long');
```

```
ERROR:  value too long for type character varying(5)
```

```sql
INSERT INTO lab_text (a) VALUES ('abcde   ');
```

```
INSERT 0 1
```

```sql
INSERT INTO lab_text (a) VALUES ('too long'::varchar(5));
```

```
INSERT 0 1
```

```sql
SELECT a, length(a) FROM lab_text;
```

```
   a   | length
-------+--------
 abc   |      3
 abcde |      5
 too l |      5
(3 rows)
```

Per the docs: too long is an **error**, *"unless the excess characters are all
spaces, in which case the string will be truncated"*, and an **explicit cast**
truncates **silently**. `'too long'::varchar(5)` stored `too l`: data lost, no
warning.

**Which to use?** The docs are direct: *"There is no performance difference among
these three types … In most situations `text` or `character varying` should be used
instead"* (instead of `char(n)`). The PostgreSQL community's "Don't Do This" wiki
page adds: don't use `varchar(n)` **by default** either, because an arbitrary limit
becomes a production error the day real data exceeds it.

> **Rule:** use `text`. When a real business rule limits the length (a two-letter
> country code, a 3-character currency), enforce it with a `CHECK` constraint
> (Day 55), which you can name and change. Avoid `char(n)` entirely.

🐘 **Elsewhere:** MySQL requires a length for `VARCHAR`; SQL Server distinguishes
`VARCHAR` from Unicode `NVARCHAR`; Oracle's `VARCHAR2` treats an **empty string as
`NULL`** (Oracle's docs: it *"currently treats a character value with a length of zero
as null"*). In PostgreSQL, `''` and `NULL` are different, as in the SQL standard.

```sql
DROP TABLE lab_text;
```

```
DROP TABLE
```

---

## Part 4 — Numbers

### Integers

| Type | Bytes | Range |
|---|---|---|
| `smallint` | 2 | −32,768 to 32,767 |
| `integer` (`int`) | 4 | −2,147,483,648 to 2,147,483,647 |
| `bigint` | 8 | about ±9.2 × 10¹⁸ |

Exceed the range and it's an error, not a wrap-around:

```sql
SELECT 2147483647 + 1;
```

```
ERROR:  integer out of range
```

```sql
SELECT 2147483647::bigint + 1;
```

```
  ?column?
------------
 2147483648
(1 row)
```

`integer` is the everyday choice. Use `bigint` for **IDs of tables that grow without
bound** (events, logs, orders at scale) and for counters of bytes or money in minor
units. Migrating an `integer` key to `bigint` on a huge live table is a painful
operation (Day 62); choosing `bigint` up front costs 4 bytes a row.

### Exact vs approximate: `numeric` vs `real`/`double precision`

```sql
CREATE TABLE lab_money (f double precision, n numeric(10,2), r real);
```

```
CREATE TABLE
```

```sql
INSERT INTO lab_money VALUES (0.1, 0.1, 0.1);
```

```
INSERT 0 1
```

```sql
SELECT f + f + f AS f3, n + n + n AS n3, r + r + r AS r3,
       (f + f + f) = 0.3 AS f_equal, (n + n + n) = 0.3 AS n_equal
FROM lab_money;
```

```
         f3          |  n3  | r3  | f_equal | n_equal
---------------------+------+-----+---------+---------
 0.30000000000000004 | 0.30 | 0.3 | f       | t
(1 row)
```

`double precision` stores **binary** fractions, and 0.1 has no exact binary
representation (Day 14). Three of them make 0.30000000000000004, which is **not
equal** to 0.3. (`real` only *displays* 0.3, because it shows fewer digits; it's
even less precise.) `numeric` stores decimal digits exactly. The docs: `numeric` is
*"especially recommended for storing monetary amounts and other quantities where
exactness is required"*.

### `numeric(precision, scale)`

`numeric(10,2)` means up to 10 significant digits, 2 of them after the point, so the
maximum is 99,999,999.99.

```sql
INSERT INTO lab_money (n) VALUES (12.345);
```

```
INSERT 0 1
```

```sql
INSERT INTO lab_money (n) VALUES (123456789.12);
```

```
ERROR:  numeric field overflow
DETAIL:  A field with precision 10, scale 2 must round to an absolute value less than 10^8.
```

```sql
SELECT n FROM lab_money;
```

```
   n
-------
  0.10
 12.35
(2 rows)
```

Too many **decimal** digits → silently **rounded** (12.345 → 12.35). Too many
**integer** digits → **error**. Plain `numeric` (no precision) accepts any size; the
`(p, s)` form is a validity rule as much as a storage choice.

**Don't use the `money` type.** It exists, but the wiki page lists why not: it
*"doesn't handle fractions of a cent"*, assumes a single currency (from a server
setting), and its rounding is *"probably not what you want"*. Store `numeric(12,2)`
plus a currency column, or integer minor units (cents) in a `bigint`.

```sql
DROP TABLE lab_money;
```

```
DROP TABLE
```

---

## Part 5 — Time: `timestamptz`, almost always

| Type | Stores | Use for |
|---|---|---|
| `date` | a calendar day | birthdays, business dates (`order_date` here) |
| `timestamptz` | an **instant** (absolute point in time) | when something happened |
| `timestamp` | a date and wall-clock time, **no** zone | rare: "9 am local, wherever that is" |
| `interval` | a duration | subscriptions, SLAs |
| `time`, `timetz` | a time of day | `time` occasionally; `timetz` never |

The difference that matters, on real data:

```sql
CREATE TABLE lab_time (ts timestamp, tstz timestamptz);
```

```
CREATE TABLE
```

```sql
SET timezone = 'UTC';
INSERT INTO lab_time VALUES ('2025-07-07 09:30:00', '2025-07-07 09:30:00');
```

```
SET
INSERT 0 1
```

Both columns received the same text. Now read it from two other time zones:

```sql
SET timezone = 'Asia/Kolkata';
SELECT ts, tstz FROM lab_time;
```

```
SET
         ts          |           tstz
---------------------+---------------------------
 2025-07-07 09:30:00 | 2025-07-07 15:00:00+05:30
(1 row)
```

```sql
SET timezone = 'America/New_York';
SELECT ts, tstz FROM lab_time;
```

```
SET
         ts          |          tstz
---------------------+------------------------
 2025-07-07 09:30:00 | 2025-07-07 05:30:00-04
(1 row)
```

`tstz` recorded **one instant** (09:30 UTC) and shows it correctly in each zone:
15:00 in India, 05:30 in New York. `ts` stored the characters "09:30" with no idea
where they were meant, and shows 09:30 everywhere, which is **wrong** for two of the
three viewers. (Day 15 explained the mechanics; this is the design consequence.)

```sql
SET timezone = 'UTC';
DROP TABLE lab_time;
```

```
SET
DROP TABLE
```

> **Rule:** record events as `timestamptz`. The wiki: `timestamp` *"just stores a
> date and time you give it"*, and arithmetic across time zones goes wrong. Use `date`
> when the business really means a calendar day, as `orders.order_date` does.

Two smaller traps from the same page:

- `timestamp(0)`/`timestamptz(0)` **round** fractional seconds rather than truncating
  them (`'2025-07-07 09:30:00.6'::timestamp(0)` is `09:30:01`), so you can store a time
  half a second in the future.
- `timetz` (time with time zone) is *"only implemented for SQL compliance"*. Never use
  it. A time of day with an offset but no date can't handle daylight saving.

🐘 **Elsewhere:** MySQL's `TIMESTAMP` converts to UTC on storage but `DATETIME`
doesn't; SQL Server's closest equivalent to `timestamptz` is `datetimeoffset`, which
stores an offset but doesn't convert to the session's zone.

---

## Part 6 — Booleans, sizes, and the schema you ran on Day 3

### `boolean`

It accepts several spellings on input (`true`/`false`, `'t'`/`'f'`, `'yes'`/`'no'`,
`'on'`/`'off'`, `'1'`/`'0'`) and always displays `t`/`f`. Anything else, like
`'maybe'`, is `invalid input syntax for type boolean`. Remember that a boolean column
can also be `NULL` (Day 9's three-valued logic) unless you forbid it (Day 55).

### Fixed sizes

```sql
SELECT pg_column_size(1::smallint) AS smallint, pg_column_size(1::integer) AS int,
       pg_column_size(1::bigint) AS bigint, pg_column_size(true) AS bool,
       pg_column_size(current_date) AS date, pg_column_size(now()) AS timestamptz;
```

```
 smallint | int | bigint | bool | date | timestamptz
----------+-----+--------+------+------+-------------
        2 |   4 |      8 |    1 |    4 |           8
(1 row)
```

`pg_column_size` reports the bytes a value occupies. `text` and `numeric` are
**variable-length**: their size depends on the value. Row layout, alignment padding
and why column **order** can change a table's size are Day 73's topic.

### Re-reading `datasets/01_schema.sql` (R4, part 1)

Open the file and find the `customers` table. Here it is:

```
CREATE TABLE customers (
    customer_id   integer GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    first_name    text NOT NULL,
    last_name     text NOT NULL,
    email         text NOT NULL UNIQUE,
    phone         text,
    city          text,
    country       text NOT NULL,
    signup_date   date NOT NULL,
    birth_date    date,
    loyalty_tier  text CHECK (loyalty_tier IN ('bronze','silver','gold','platinum')),
    is_active     boolean NOT NULL DEFAULT true
);
```

What you can now read, and what's coming:

| Piece | Meaning | Day |
|---|---|---|
| `text` everywhere for strings | today's rule: `text`, limits via `CHECK` | 53 |
| `date` for `signup_date`, `birth_date` | calendar days, not instants | 53 |
| `boolean` for `is_active` | today | 53 |
| `NOT NULL`, `UNIQUE`, `CHECK (…)` | constraints | 55 |
| `DEFAULT true` | defaults | 54 |
| `GENERATED BY DEFAULT AS IDENTITY` | auto-numbering | 54 |
| `PRIMARY KEY` | the row's identifier | 56 |
| `REFERENCES …` (other tables) | foreign keys | 57 |

Notice `loyalty_tier`: `text` + `CHECK (… IN (…))` instead of a length-limited type.
That's today's rule in action. And `products.price` is `numeric(10,2)`: exact money.
One design question to think about until Day 62: `payments.paid_at` is `timestamptz`,
but `orders.order_date` is a `date`. Why might a designer choose differently for
those two columns?

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | `INSERT INTO t VALUES (…)` without column names | Breaks, or misplaces values, when columns change | Always list the columns |
| 2 | Inserting a fraction into an integer column | Silently rounded | The right type, or a `CHECK` (Day 55) |
| 3 | `varchar(n)` with an arbitrary `n` | Production errors when real data is longer | `text` (+ `CHECK` for real rules) |
| 4 | Explicit `::varchar(n)` casts | Silently truncate | Don't cast to shorten data; validate instead |
| 5 | `char(n)` | Padding; different comparison rules from `text` | Don't use it |
| 6 | Money in `real`/`double precision` | Rounding drift; equality fails | `numeric(p, s)` or integer cents |
| 7 | The `money` type | Currency from a server setting, rounding surprises | `numeric` + a currency column |
| 8 | `timestamp` for events | Wrong for users in other time zones | `timestamptz` |
| 9 | `integer` IDs on fast-growing tables | `integer out of range` years later | `bigint` |
| 10 | Quoted mixed-case names | Must be quoted forever | Lower-case `snake_case` |
| 11 | `CREATE TABLE IF NOT EXISTS` to "update" a table | Old definition silently kept | `ALTER TABLE` (Day 62) |
| 12 | `DROP TABLE` on the wrong table | Data gone | Only drop `lab_` tables until you've learned transactions (Day 82) |

---

## Interview angles

- **Junior**: "`varchar` vs `text` in PostgreSQL?" → Same storage and speed; `varchar(n)`
  only adds a length check. Prefer `text`, and put business length rules in `CHECK`
  constraints.
- **Junior**: "Which type for money?" → `numeric` with an explicit scale (or integer
  minor units), never floating point. Show the 0.1 + 0.1 + 0.1 example.
- **Mid**: "`timestamp` vs `timestamptz`?" → `timestamptz` stores an absolute
  instant (normalised to UTC internally) and converts to the session's zone on
  display. `timestamp` stores wall-clock digits with no zone. Use `timestamptz` for
  events.
- **Mid**: "`integer` or `bigint` for a primary key?" → `bigint` for anything that
  can grow past two billion rows over its lifetime; the 4 extra bytes are cheaper than
  the migration.
- **Senior**: "What happens when an `integer` sequence runs out in production, and
  how do you fix it without downtime?" → Inserts fail with `integer out of range`
  (or the sequence errors). The fix is an online migration to `bigint`: add a column,
  backfill in batches, swap. Day 62's playbook.
- **Senior (theory)**: "What's a domain in the relational model?" → The set of
  permissible values for an attribute. SQL types plus constraints implement it;
  PostgreSQL even has `CREATE DOMAIN` (Day 70) for reusable, named domains.

### 🏢 Reported in real interviews

- **Uber, Netflix** (reported): data-type choices come up inside "design a schema"
  questions: which type for money, for timestamps, for IDs. Today's rules are the
  expected answers (Day 64 builds on them).
- **Rubrik** (reported, storage question): trade-offs of storage and representation,
  which starts with how many bytes each type takes. This day's sizes table is where
  Day 73's storage internals begin.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| transaction | A group of statements that succeed or fail as one unit — all of them happen, or none do. | — | Day 82 |
| constraint | A rule the database enforces on the data, rejecting any row that breaks it (`NOT NULL`, `UNIQUE`, `CHECK`, keys). | `\d customers` — see `Check constraints:` and the `UNIQUE CONSTRAINT` on `email` under `Indexes:`. | Day 55 |
| identity / sequence | The mechanism that hands out the next id number automatically when a row is inserted. | `\d orders` — the `Default` column of `order_id` says `generated by default as identity`. | Day 54 |
| DML (`INSERT` / `UPDATE` / `DELETE`) | The statements that add, change and remove rows. | — | Day 59 |

---

## Practice

> **Available:** everything from Days 1–52, plus `CREATE TABLE`, `DROP TABLE [IF
> EXISTS]`, `CREATE TABLE IF NOT EXISTS`, single-row `INSERT … VALUES`, and the types
> from today.
>
> **Not available:** constraints (`NOT NULL`, `UNIQUE`, `CHECK`, keys), `DEFAULT`,
> identity/sequences, multi-row or `INSERT … SELECT`, `UPDATE`, `DELETE`, `ALTER TABLE`.
>
> Prefix every table with `lab_` and drop it afterwards.

### Section A — Drill (new concept only)

1. Create `lab_books` with an integer id, a title, a price (money), a published date
   and an in-stock flag. Show it with `\d`.
2. Insert two books, one with every column and one with only an id and a title. Select
   them.
3. Try to create `lab_books` again, then with `IF NOT EXISTS`. What does each do?
4. Insert the price `12.345` into your price column. What's stored, and why?
5. Insert a price of `1000000000`. Read the error and explain the `DETAIL`.
6. Predict, then run: `SELECT 0.1::float8 + 0.2::float8 = 0.3, 0.1::numeric + 0.2::numeric = 0.3;`
7. Create `lab_codes (code varchar(3))`. Insert `'USD'`, then `'EURO'`, then
   `'EUR   '`. Which succeed, and what is stored?
8. Predict the result of `SELECT 'ab'::char(4) = 'ab'::char(4) AS same, 'ab'::char(4) || '|' AS glued;`
9. Show that `SELECT 32767::smallint + 1::smallint;` fails, and fix it by casting.
10. Create `lab_events (happened_at timestamptz)`, insert `'2025-07-07 12:00:00+00'`,
    and read it back in `Asia/Tokyo` and `Europe/London`. Reset to UTC.
11. Insert `'on'`, `'0'` and `'nope'` into a `boolean` column. Which fail?
12. Create a table named `"Lab Loud"` with a column `"Price"`. Select from it without
    quotes, read the error, then select correctly and drop it.

### Section B — Combination (with Days 01–52)

13. Using `pg_column_size`, report the bytes of `order_id` (integer), `order_date`
    (date) and `shipping_cost` (numeric) for order 1.
14. From `information_schema.columns`, list the columns of `products` with their
    `data_type`, in table order. (You met `information_schema` on Day 3.)
15. How many columns in the nine `shopdb` tables use each data type? (`information_schema.columns`,
    `table_schema = 'public'`, tables not starting with `lab_`.)
16. Create `lab_prices (product_id integer, price_f double precision, price_n numeric(10,2))`
    and insert product 1's price into both (one `INSERT … VALUES` with the literal price).
    Then compute `price * 3` in both columns and compare.
17. For each `shopdb` table, the number of `timestamptz` columns and `date` columns.
    Which table records its event with a `date` and which with a `timestamptz`?
18. Using a window function, list each `shopdb` table's columns numbered in order
    (`row_number() OVER (PARTITION BY table_name ORDER BY ordinal_position)`), for
    `orders` and `payments`.

### Section C — Recall (Days 38, 46, 50, 52)

19. (Day 52) Customers acquired per quarter and the running total.
20. (Day 50) Employees with department average and rank in department using two named
    windows.
21. (Day 46) Each payment method's share of captured money.
22. (Day 38) Products with no reviews, using `NOT EXISTS`.

### Section D — Challenge

23. Design (don't create) the columns and types for a `lab_subscriptions` table: which
    customer, which plan, the monthly price, the currency, when it started, how long a
    billing period is, and whether it auto-renews. Justify each type.
24. `orders.order_date` is a `date`; `payments.paid_at` is a `timestamptz`. Argue for
    and against changing `order_date` to `timestamptz`.
25. Someone proposes storing prices as integer cents in a `bigint` instead of
    `numeric(10,2)`. Give two advantages and two drawbacks.

---

## Solutions

### Section A

**1.**
```sql
CREATE TABLE lab_books (
    book_id      integer,
    title        text,
    price        numeric(10,2),
    published_on date,
    in_stock     boolean
);
```

```
CREATE TABLE
```

`\d lab_books` shows the five columns; all nullable, no defaults. `numeric(10,2)` for
money, `date` for a publication day (not an instant), `boolean` for a yes/no fact.

**2.**
```sql
INSERT INTO lab_books (book_id, title, price, published_on, in_stock)
VALUES (1, 'SQL Performance Explained', 34.95, '2012-06-26', true);
```

```
INSERT 0 1
```

```sql
INSERT INTO lab_books (book_id, title) VALUES (2, 'Draft');
```

```
INSERT 0 1
```

```sql
SELECT * FROM lab_books;
```

```
 book_id |           title           | price | published_on | in_stock
---------+---------------------------+-------+--------------+----------
       1 | SQL Performance Explained | 34.95 | 2012-06-26   | t
       2 | Draft                     |     ␀ | ␀            | ␀
(2 rows)
```

**3.** Plain `CREATE TABLE lab_books (…)` → `ERROR:  relation "lab_books" already
exists`. With `IF NOT EXISTS` → `NOTICE: … already exists, skipping` and the old table
is kept unchanged, whatever columns you wrote.

**4.**
```sql
INSERT INTO lab_books (book_id, price) VALUES (3, 12.345);
```

```
INSERT 0 1
```

```sql
SELECT price FROM lab_books WHERE book_id = 3;
```

```
 price
-------
 12.35
(1 row)
```

Scale 2 → rounded to two decimals, silently.

**5.**
```sql
INSERT INTO lab_books (book_id, price) VALUES (4, 1000000000);
```

```
ERROR:  numeric field overflow
DETAIL:  A field with precision 10, scale 2 must round to an absolute value less than 10^8.
```

10 digits in total, 2 of them decimals, leaves 8 before the point: the largest
allowed value is 99,999,999.99, which is below 10⁸.

**6.**
```sql
SELECT 0.1::float8 + 0.2::float8 = 0.3 AS float_equal, 0.1::numeric + 0.2::numeric = 0.3 AS numeric_equal;
```

```
 float_equal | numeric_equal
-------------+---------------
 f           | t
(1 row)
```

**7.**
```sql
CREATE TABLE lab_codes (code varchar(3));
```

```
CREATE TABLE
```

```sql
INSERT INTO lab_codes VALUES ('USD');
```

```
INSERT 0 1
```

```sql
INSERT INTO lab_codes VALUES ('EURO');
```

```
ERROR:  value too long for type character varying(3)
```

```sql
INSERT INTO lab_codes VALUES ('EUR   ');
```

```
INSERT 0 1
```

```sql
SELECT code, length(code) FROM lab_codes;
```

```
 code | length
------+--------
 USD  |      3
 EUR  |      3
(2 rows)
```

The trailing spaces were trimmed to fit, because the excess was all spaces. (For
currency codes, `text` + `CHECK (code ~ '^[A-Z]{3}$')` would be stricter: Day 55.)

**8.**
```sql
SELECT 'ab'::char(4) = 'ab'::char(4) AS same, 'ab'::char(4) || '|' AS glued;
```

```
 same | glued
------+-------
 t    | ab|
(1 row)
```

The padding is dropped when a `char(n)` is converted to `text` for `||`.

**9.**
```sql
SELECT 32767::smallint + 1::smallint;
```

```
ERROR:  smallint out of range
```

```sql
SELECT 32767::smallint + 1;
```

```
 ?column?
----------
    32768
(1 row)
```

`smallint + integer` is computed as `integer`, which has room.

**10.**
```sql
CREATE TABLE lab_events (happened_at timestamptz);
INSERT INTO lab_events VALUES ('2025-07-07 12:00:00+00');
SET timezone = 'Asia/Tokyo';
SELECT happened_at FROM lab_events;
```

```
CREATE TABLE
INSERT 0 1
SET
      happened_at
------------------------
 2025-07-07 21:00:00+09
(1 row)
```

```sql
SET timezone = 'Europe/London';
SELECT happened_at FROM lab_events;
SET timezone = 'UTC';
```

```
SET
      happened_at
------------------------
 2025-07-07 13:00:00+01
(1 row)

SET
```

One instant: 21:00 in Tokyo, 13:00 in London (British Summer Time, +01).

**11.**
```sql
CREATE TABLE lab_flags (b boolean);
INSERT INTO lab_flags VALUES ('on');
INSERT INTO lab_flags VALUES ('0');
```

```
CREATE TABLE
INSERT 0 1
INSERT 0 1
```

```sql
INSERT INTO lab_flags VALUES ('nope');
```

```
ERROR:  invalid input syntax for type boolean: "nope"
LINE 1: INSERT INTO lab_flags VALUES ('nope');
                                      ^
```

`'on'` → `t`, `'0'` → `f`; `'nope'` fails.

**12.**
```sql
CREATE TABLE "Lab Loud" ("Price" numeric);
```

```
CREATE TABLE
```

```sql
SELECT Price FROM "Lab Loud";
```

```
ERROR:  column "price" does not exist
LINE 1: SELECT Price FROM "Lab Loud";
               ^
HINT:  Perhaps you meant to reference the column "Lab Loud.Price".
```

```sql
SELECT "Price" FROM "Lab Loud";
DROP TABLE "Lab Loud";
```

```
 Price
-------
(0 rows)

DROP TABLE
```

Unquoted `Price` folded to `price`, which doesn't exist; the `HINT` points at the
quoted name.

### Section B

**13.**
```sql
SELECT pg_column_size(order_id) AS id_bytes, pg_column_size(order_date) AS date_bytes,
       pg_column_size(shipping_cost) AS cost_bytes
FROM orders WHERE order_id = 1;
```

```
 id_bytes | date_bytes | cost_bytes
----------+------------+------------
        4 |          4 |          7
(1 row)
```

`numeric` is variable-length: 4.99 takes 7 bytes as stored in the table (a small
header plus its digits in an internal base-10000 format). A bigger or more precise
value takes more.

**14.**
```sql
SELECT column_name, data_type
FROM information_schema.columns
WHERE table_schema = 'public' AND table_name = 'products'
ORDER BY ordinal_position;
```

```
   column_name   | data_type
-----------------+-----------
 product_id      | integer
 product_name    | text
 category_id     | integer
 supplier_id     | integer
 price           | numeric
 cost            | numeric
 stock_quantity  | integer
 weight_kg       | numeric
 is_discontinued | boolean
 added_on        | date
(10 rows)
```

**15.**
```sql
SELECT data_type, count(*) AS columns
FROM information_schema.columns
WHERE table_schema = 'public' AND table_name NOT LIKE 'lab\_%'
GROUP BY data_type ORDER BY columns DESC, data_type;
```

```
        data_type         | columns
--------------------------+---------
 text                     |      25
 integer                  |      24
 numeric                  |      10
 date                     |       6
 boolean                  |       2
 timestamp with time zone |       2
(6 rows)
```

No `varchar`, no `float`, no `timestamp` without time zone: the practice schema
follows today's rules. The `\_` escapes the underscore, which is otherwise a `LIKE`
wildcard (Day 11).

**16.**
```sql
CREATE TABLE lab_prices (product_id integer, price_f double precision, price_n numeric(10,2));
INSERT INTO lab_prices VALUES (1, 1899.00, 1899.00);
SELECT price_f * 3 AS float_x3, price_n * 3 AS numeric_x3 FROM lab_prices;
```

```
CREATE TABLE
INSERT 0 1
 float_x3 | numeric_x3
----------+------------
     5697 |    5697.00
(1 row)
```

Here both are exact: 1899 is a whole number, which floats represent exactly.
Floating-point error appears with fractions such as 0.1 (problem 6). A test that
only uses round numbers can hide the bug.

**17.**
```sql
SELECT table_name,
       count(*) FILTER (WHERE data_type = 'timestamp with time zone') AS timestamptz_cols,
       count(*) FILTER (WHERE data_type = 'date') AS date_cols
FROM information_schema.columns
WHERE table_schema = 'public' AND table_name NOT LIKE 'lab\_%'
GROUP BY table_name ORDER BY table_name;
```

```
 table_name  | timestamptz_cols | date_cols
-------------+------------------+-----------
 categories  |                0 |         0
 customers   |                0 |         2
 employees   |                0 |         1
 order_items |                0 |         0
 orders      |                0 |         1
 payments    |                1 |         0
 products    |                0 |         1
 reviews     |                1 |         0
 suppliers   |                0 |         1
(9 rows)
```

`payments.paid_at` and `reviews.created_at` record **instants**; `orders.order_date`
is a business day.

**18.**
```sql
SELECT table_name, column_name, data_type,
       row_number() OVER (PARTITION BY table_name ORDER BY ordinal_position) AS position
FROM information_schema.columns
WHERE table_schema = 'public' AND table_name IN ('orders', 'payments')
ORDER BY table_name, position;
```

```
 table_name |   column_name    |        data_type         | position
------------+------------------+--------------------------+----------
 orders     | order_id         | integer                  |        1
 orders     | customer_id      | integer                  |        2
 orders     | employee_id      | integer                  |        3
 orders     | order_date       | date                     |        4
 orders     | status           | text                     |        5
 orders     | shipping_city    | text                     |        6
 orders     | shipping_country | text                     |        7
 orders     | shipping_cost    | numeric                  |        8
 payments   | payment_id       | integer                  |        1
 payments   | order_id         | integer                  |        2
 payments   | paid_at          | timestamp with time zone |        3
 payments   | amount           | numeric                  |        4
 payments   | method           | text                     |        5
 payments   | status           | text                     |        6
(14 rows)
```

**Clean up** the practice tables from Sections A and B:

```sql
DROP TABLE lab_books, lab_codes, lab_events, lab_flags, lab_prices;
```

```
DROP TABLE
```

One `DROP TABLE` can list several tables.

### Section C

**19.**
```sql
WITH firsts AS (SELECT customer_id, min(order_date) AS first_order FROM orders GROUP BY customer_id)
SELECT to_char(date_trunc('quarter', first_order), 'YYYY-"Q"Q') AS cohort, count(*) AS customers,
       sum(count(*)) OVER (ORDER BY date_trunc('quarter', first_order)) AS cumulative
FROM firsts GROUP BY date_trunc('quarter', first_order) ORDER BY date_trunc('quarter', first_order);
```
→ 11/11, 6/17, 1/18, 1/19, 1/20.

**20.**
```sql
SELECT first_name, department, salary,
       round(avg(salary) OVER dept, 2) AS dept_avg,
       rank() OVER dept_by_salary AS rank_in_dept
FROM employees
WINDOW dept AS (PARTITION BY department),
       dept_by_salary AS (dept ORDER BY salary DESC)
ORDER BY department, rank_in_dept;
```
→ 12 rows (Day 50, Part 2).

**21.**
```sql
SELECT method, round(sum(amount), 2) AS captured,
       round(100 * sum(amount) / sum(sum(amount)) OVER (), 1) AS pct
FROM payments WHERE status = 'captured' GROUP BY method ORDER BY captured DESC;
```
→ card 75.4%, bank_transfer 12.6%, paypal 8.6%, cash_on_delivery 2.6%, gift_card 0.8%.

**22.**
```sql
SELECT product_name FROM products p
WHERE NOT EXISTS (SELECT 1 FROM reviews r WHERE r.product_id = p.product_id)
ORDER BY 1;
```
→ 8 products.

### Section D

**23.** One reasonable design: `customer_id integer` (matches `customers`); `plan
text` (a `CHECK` list or a lookup table later); `monthly_price numeric(10,2)` (exact
money); `currency text` (with a 3-letter `CHECK` on Day 55); `started_at timestamptz`
(an instant: when the subscription began); `billing_period interval` (`'1 month'`,
`'1 year'`), a duration that adds correctly to dates (Day 16); `auto_renews boolean`.
Things **not** to do: `varchar(20)` for the plan, `real` for the price, `timestamp`
for the start.

**24.** For `timestamptz`: it records the actual moment, which supports "orders in
the last 24 hours", per-hour analysis, and correct local days for customers in other
zones. Against: the business may **define** an order's date as the day in the shop's
own time zone, for accounting and reports; a `date` makes that explicit and
unambiguous; and every existing query and report compares `order_date` with dates.
A common design is to store **both**: `ordered_at timestamptz` (the fact) and derive
the business date from it.

**25.** Advantages of integer cents: integer arithmetic is fast and exact; no
confusion about scale; it maps directly to payment APIs, many of which use minor
units. Drawbacks: every read must divide by 100 (and not every currency has 2 decimal
places: JPY has 0, KWD has 3); percentage calculations (discounts, tax) need care to
round consistently; ad-hoc queries are easier to get wrong (`price > 100` means 1
unit, not 100). `numeric(p, s)` is the more readable default; integer minor units
suit high-volume payment systems.

---

## Day 53 Checklist

- [ ] I can create and drop tables safely, and I use `lab_` names for practice
- [ ] I always name columns in `INSERT`, and I know what happens to columns I skip
- [ ] **I use `text` for strings, `numeric` for money, `timestamptz` for events**
- [ ] I know `varchar(n)` and explicit casts can truncate or reject data, and `char(n)` pads
- [ ] I know the integer ranges and when to choose `bigint`
- [ ] I can explain why `0.1 + 0.2 <> 0.3` in floating point
- [ ] I know why `timestamp` without time zone is usually wrong for events
- [ ] I can read the type choices in `datasets/01_schema.sql`

---

## What's next

**Day 54 — Defaults, identity columns and sequences.** Today, skipped columns became
`NULL` and you typed every ID by hand. Tomorrow a column gets a `DEFAULT` (a value
used when you don't give one), and IDs number themselves with `GENERATED … AS
IDENTITY`. You'll also see why the old `serial` is legacy, what a sequence really is,
and why gaps in ID numbers are normal and harmless.
