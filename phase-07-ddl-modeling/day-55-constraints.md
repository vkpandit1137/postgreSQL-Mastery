# Day 55 — Constraints: Making the Database Refuse Bad Data

> **Phase** 7 · DDL & Data Modeling
> **Level** Intermediate
> **Time** 90–120 minutes
> **Prerequisites** Days 01–54
> **New concepts** Integrity constraints · `NOT NULL` · `UNIQUE` (one column and several) · `CHECK` (column and table constraints) · naming constraints with `CONSTRAINT name` · reading constraint errors (`DETAIL: Failing row contains …`, `Key (…)=(…) already exists`) · `CHECK` passes on `NULL` · `UNIQUE` and `NULL`s, `NULLS NOT DISTINCT` (PostgreSQL 15+) · the order constraints are checked in · what a `CHECK` can't do · finding constraints in `pg_constraint` · constraints as the last line of defence

---

## Why this matters

Yesterday ended with a list of things nothing prevented: a `NULL` status, two rows
with ID 2, a priority of −40. Every one of those is a bug waiting to surface as a
wrong report, a crash in the application, or an angry customer.

Applications validate input too, but **every** application, script, import job and
engineer with `psql` access writes to the same database. Only rules enforced **by the
database** hold for all of them. Those rules are **integrity constraints**, and in the
relational model they're as fundamental as tables themselves. Codd's rules include
*entity integrity* (every row identifiable) and *referential integrity* (references
point at real rows), and SQL implements both as constraints (Days 56–57).

Today covers the four single-table constraints: `NOT NULL`, `UNIQUE`, `CHECK` and
naming. The two relational ones, primary and foreign keys, come next.

---

## Part 1 — The constraint vocabulary on one table

```sql
CREATE TABLE lab_members (
    member_id  integer GENERATED ALWAYS AS IDENTITY,
    email      text NOT NULL UNIQUE,
    full_name  text NOT NULL,
    country    text NOT NULL CHECK (country ~ '^[A-Z]{2}$'),
    tier       text NOT NULL DEFAULT 'bronze' CHECK (tier IN ('bronze', 'silver', 'gold')),
    age        integer CHECK (age BETWEEN 13 AND 120)
);
```

```
CREATE TABLE
```

```sql
\d lab_members
```

```
                        Table "public.lab_members"
  Column   |  Type   | Collation | Nullable |           Default
-----------+---------+-----------+----------+------------------------------
 member_id | integer |           | not null | generated always as identity
 email     | text    |           | not null |
 full_name | text    |           | not null |
 country   | text    |           | not null |
 tier      | text    |           | not null | 'bronze'::text
 age       | integer |           |          |
Indexes:
    "lab_members_email_key" UNIQUE CONSTRAINT, btree (email)
Check constraints:
    "lab_members_age_check" CHECK (age >= 13 AND age <= 120)
    "lab_members_country_check" CHECK (country ~ '^[A-Z]{2}$'::text)
    "lab_members_tier_check" CHECK (tier = ANY (ARRAY['bronze'::text, 'silver'::text, 'gold'::text]))
```

Three things to notice:

- Constraints you didn't name got **generated names**: `<table>_<column>_key` for
  `UNIQUE`, `<table>_<column>_check` for `CHECK`.
- PostgreSQL **rewrote** your expressions into canonical form: `BETWEEN` became `>=
  … AND <= …`, and `IN (…)` became `= ANY (ARRAY[…])`.
- `UNIQUE` appears under **Indexes**. The docs: *"Adding a unique constraint will
  automatically create a unique B-tree index."* Uniqueness is checked by looking the
  value up in that index (Day 74).

A valid row goes in:

```sql
INSERT INTO lab_members (email, full_name, country) VALUES ('ana@example.com', 'Ana Silva', 'PT');
```

```
INSERT 0 1
```

### Each constraint, violated

```sql
INSERT INTO lab_members (email, full_name, country) VALUES ('ana@example.com', 'Ana Two', 'PT');
```

```
ERROR:  duplicate key value violates unique constraint "lab_members_email_key"
DETAIL:  Key (email)=(ana@example.com) already exists.
```

```sql
INSERT INTO lab_members (full_name, country) VALUES ('No Email', 'PT');
```

```
ERROR:  null value in column "email" of relation "lab_members" violates not-null constraint
DETAIL:  Failing row contains (3, null, No Email, PT, bronze, null).
```

```sql
INSERT INTO lab_members (email, full_name, country) VALUES ('bob@example.com', 'Bob', 'Portugal');
```

```
ERROR:  new row for relation "lab_members" violates check constraint "lab_members_country_check"
DETAIL:  Failing row contains (4, bob@example.com, Bob, Portugal, bronze, null).
```

```sql
INSERT INTO lab_members (email, full_name, country, tier) VALUES ('cy@example.com', 'Cy', 'US', 'platinum');
```

```
ERROR:  new row for relation "lab_members" violates check constraint "lab_members_tier_check"
DETAIL:  Failing row contains (5, cy@example.com, Cy, US, platinum, null).
```

```sql
INSERT INTO lab_members (email, full_name, country, age) VALUES ('dee@example.com', 'Dee', 'US', 9);
```

```
ERROR:  new row for relation "lab_members" violates check constraint "lab_members_age_check"
DETAIL:  Failing row contains (6, dee@example.com, Dee, US, bronze, 9).
```

**Read these errors fluently** (L5). Each names the constraint, and the `DETAIL`
shows either the offending key or the whole failing row, **with defaults already
filled in** (`bronze`). Also look at the first column of each failing row: 3, 4, 5,
6. Every failed insert **consumed an identity value**, which is Day 54's gaps, now
from real failures. The next successful member will get ID 7.

| Constraint | Checks | Error begins |
|---|---|---|
| `NOT NULL` | the column has a value | `null value in column … violates not-null constraint` |
| `UNIQUE` | no other row has the same value(s) | `duplicate key value violates unique constraint` |
| `CHECK (expr)` | `expr` is not false for the row | `new row … violates check constraint` |

---

## Part 2 — `CHECK`, and the `NULL` loophole

```sql
INSERT INTO lab_members (email, full_name, country, age) VALUES ('eve@example.com', 'Eve', 'US', NULL);
```

```
INSERT 0 1
```

`age BETWEEN 13 AND 120` with `age` `NULL` is **unknown** (Day 9), and the docs are
explicit: *"a check constraint is satisfied if the check expression evaluates to true
or the null value."* In the `CREATE TABLE` reference: *"Expressions evaluating to TRUE
or UNKNOWN succeed."*

So `CHECK` means **"not false"**, not "true". If a column must always satisfy the rule,
it needs **both**: `NOT NULL` and the `CHECK`. That's why `country` and `tier` above
have both, and `age` (genuinely optional) has only the `CHECK`.

### Column constraints vs table constraints; naming

A `CHECK` written **after** the columns is a **table constraint**, and can compare
several columns. `CONSTRAINT name` gives any constraint your own name:

```sql
CREATE TABLE lab_named (
    price    numeric(10,2) CONSTRAINT price_not_negative CHECK (price >= 0),
    discount numeric(10,2),
    CONSTRAINT discount_below_price CHECK (discount < price)
);
```

```
CREATE TABLE
```

```sql
INSERT INTO lab_named VALUES (10, 12);
```

```
ERROR:  new row for relation "lab_named" violates check constraint "discount_below_price"
DETAIL:  Failing row contains (10.00, 12.00).
```

A **named** constraint turns an error into a sentence ("discount below price") that a
developer, or even an application showing the error to a user, can understand.
Names also matter when you later drop or change a constraint (Day 62).

**Which violation is reported?** This row breaks **both** constraints:

```sql
INSERT INTO lab_named VALUES (-5, 0);
```

```
ERROR:  new row for relation "lab_named" violates check constraint "discount_below_price"
DETAIL:  Failing row contains (-5.00, 0.00).
```

Only the first failure is reported. The docs: `CHECK` constraints *"will be tested for
each row in alphabetical order by name, after checking `NOT NULL` constraints"*.
`discount_below_price` sorts before `price_not_negative`. Fix one violation and you
may meet the next.

The `NULL` loophole applies to table constraints too:

```sql
INSERT INTO lab_named VALUES (10, NULL);
INSERT INTO lab_named VALUES (NULL, 5);
SELECT * FROM lab_named;
```

```
INSERT 0 1
INSERT 0 1
 price | discount
-------+----------
 10.00 |        ␀
     ␀ |     5.00
(2 rows)
```

A discount with **no price** passed "discount below price". Only `NOT NULL` on
`price` would stop it.

### What a `CHECK` can't do

```sql
CREATE TABLE lab_other (x int CHECK (x > (SELECT 0)));
```

```
ERROR:  cannot use subquery in check constraint
LINE 1: CREATE TABLE lab_other (x int CHECK (x > (SELECT 0)));
                                                 ^
```

A `CHECK` sees **only the row being written**. The docs warn that even a function
that sneaks a look at other rows *"may appear to work in simple tests"* but *"cannot
guarantee that the database will not reach a state in which the constraint condition
is false"*, and can even make a dump fail to restore. Rules that involve other rows
have their own tools:

| Rule | Tool | Day |
|---|---|---|
| no two rows share a value | `UNIQUE` | today |
| a value must exist in another table | `FOREIGN KEY` | 57 |
| no two rows overlap (bookings, ranges) | `EXCLUDE` | 70 |
| anything else across rows | a trigger | 94 |

---

## Part 3 — `UNIQUE`, several columns, and `NULL`s

### Uniqueness of a combination

```sql
CREATE TABLE lab_pairs (customer_id int, product_id int, rating int, UNIQUE (customer_id, product_id));
INSERT INTO lab_pairs VALUES (1, 10, 5);
INSERT INTO lab_pairs VALUES (1, 11, 4);
```

```
CREATE TABLE
INSERT 0 1
INSERT 0 1
```

```sql
INSERT INTO lab_pairs VALUES (1, 10, 3);
```

```
ERROR:  duplicate key value violates unique constraint "lab_pairs_customer_id_product_id_key"
DETAIL:  Key (customer_id, product_id)=(1, 10) already exists.
```

"One review per customer per product". `shopdb.reviews` has exactly this constraint
(`\d reviews` shows `reviews_product_id_customer_id_key`). Each column alone may
repeat; the **pair** may not.

### `NULL`s are not duplicates, by default

```sql
INSERT INTO lab_pairs VALUES (NULL, 10, 3);
INSERT INTO lab_pairs VALUES (NULL, 10, 2);
SELECT * FROM lab_pairs ORDER BY rating DESC;
```

```
INSERT 0 1
INSERT 0 1
 customer_id | product_id | rating
-------------+------------+--------
           1 |         10 |      5
           1 |         11 |      4
           ␀ |         10 |      3
           ␀ |         10 |      2
(4 rows)
```

Two rows with `(NULL, 10)`. `NULL = NULL` is unknown (Day 9), so the two keys are not
"equal", so they're not duplicates. That's the SQL standard's default behaviour, and
it's often what you want: many customers can have no phone number even if phone
numbers must be unique.

When `NULL` should count as one value, PostgreSQL 15 added `NULLS NOT DISTINCT`:

```sql
CREATE TABLE lab_nnd (code text UNIQUE NULLS NOT DISTINCT);
INSERT INTO lab_nnd VALUES (NULL);
```

```
CREATE TABLE
INSERT 0 1
```

```sql
INSERT INTO lab_nnd VALUES (NULL);
```

```
ERROR:  duplicate key value violates unique constraint "lab_nnd_code_key"
DETAIL:  Key (code)=(null) already exists.
```

Before 15, the workaround was a partial unique index (Day 79). Other databases
disagree here: SQL Server's `UNIQUE` allows only **one** `NULL`, so PostgreSQL's
default and SQL Server's default differ. Check which you're in before porting a
schema.

### The case trap

```sql
INSERT INTO lab_members (email, full_name, country) VALUES ('ANA@example.com', 'Ana Upper', 'PT');
SELECT member_id, email, full_name FROM lab_members ORDER BY member_id;
```

```
INSERT 0 1
 member_id |      email      | full_name
-----------+-----------------+-----------
         1 | ana@example.com | Ana Silva
         7 | eve@example.com | Eve
         8 | ANA@example.com | Ana Upper
(3 rows)
```

`UNIQUE` compares **exactly**, and `'ANA@…'` isn't `'ana@…'`, so the same person
can register twice. Fixes come later: a unique index on `lower(email)` (an
*expression index*, Day 79) or the case-insensitive `citext` type (Day 66). Until
then, remember that `UNIQUE` on text is case-sensitive.

---

## Part 4 — Finding constraints

The catalog table `pg_constraint` holds every constraint:

```sql
SELECT conname, contype, pg_get_constraintdef(oid)
FROM pg_constraint WHERE conrelid = 'lab_members'::regclass ORDER BY conname;
```

```
          conname          | contype |                            pg_get_constraintdef
---------------------------+---------+----------------------------------------------------------------------------
 lab_members_age_check     | c       | CHECK (((age >= 13) AND (age <= 120)))
 lab_members_country_check | c       | CHECK ((country ~ '^[A-Z]{2}$'::text))
 lab_members_email_key     | u       | UNIQUE (email)
 lab_members_tier_check    | c       | CHECK ((tier = ANY (ARRAY['bronze'::text, 'silver'::text, 'gold'::text])))
(4 rows)
```

`contype`: `c` check, `u` unique, `p` primary key, `f` foreign key, `x` exclusion.
`NOT NULL` isn't listed here in PostgreSQL 16: it's stored as a property of the
column (the `Nullable` column of `\d`). `'lab_members'::regclass` turns a table name
into its internal identifier, which is how catalog tables refer to tables.

### ⚠️ `NOT NULL` vs `CHECK (x IS NOT NULL)`

Both refuse `NULL`s, but the docs recommend `NOT NULL`: it's *"more efficient"*. They
also give a design principle worth memorising: *"In most database designs the
majority of columns should be marked not null."* Start every column as `NOT NULL`,
and make an exception only when "unknown" is a real, meaningful state.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | `CHECK` alone on a required column | `NULL` passes the check | `NOT NULL` + `CHECK` |
| 2 | Leaving columns nullable by default | `NULL`s spread; three-valued logic in every query | `NOT NULL` unless "unknown" is meaningful |
| 3 | Unnamed constraints | Errors say `…_check`, hard to explain | `CONSTRAINT meaningful_name …` |
| 4 | Fixing one violation, then hitting another | Constraints report one at a time | They're checked in name order; read each error |
| 5 | `UNIQUE` on text for emails/usernames | `Ana@` and `ana@` coexist | `lower(…)` unique index (Day 79) or `citext` (Day 66) |
| 6 | Expecting `UNIQUE` to reject repeated `NULL`s | Allowed by default | `NULLS NOT DISTINCT` (PG15+) |
| 7 | A `CHECK` that reads other rows (via a function) | Seems to work; can be violated later; dumps can fail | `UNIQUE`, `FOREIGN KEY`, `EXCLUDE`, triggers |
| 8 | Validating only in the application | Scripts, imports and other apps bypass it | Database constraints as the last line of defence |
| 9 | Porting `UNIQUE` semantics between databases | SQL Server allows one `NULL`, PostgreSQL many | Know the target's rule |

---

## Interview angles

- **Junior**: "Name the SQL constraints." → `NOT NULL`, `UNIQUE`, `CHECK`, `PRIMARY
  KEY`, `FOREIGN KEY` (plus `DEFAULT`, which isn't strictly a constraint), and in
  PostgreSQL, `EXCLUDE`.
- **Junior**: "Can a `UNIQUE` column contain `NULL`s?" → Yes, several by default
  (`NULL`s aren't equal to each other). PostgreSQL 15+ offers `NULLS NOT DISTINCT`.
- **Mid**: "Why does my `CHECK (age > 0)` allow a row with no age?" → A `CHECK` fails
  only on false; `NULL` makes it unknown, which passes. Add `NOT NULL`.
- **Mid**: "Validation in the app or in the database?" → Both: the app for friendly
  messages and early rejection, the database as the guarantee every writer is bound
  by.
- **Senior**: "Enforce 'a customer can have at most one active subscription'." →
  Not a plain `UNIQUE`, since inactive rows may repeat. A **partial unique index**
  `ON (customer_id) WHERE status = 'active'` (Day 79). Explain why a `CHECK` can't do it.
- **Senior (theory)**: "What are entity, domain and referential integrity?" → Domain:
  values belong to the column's type and rules (types, `CHECK`, `NOT NULL`). Entity:
  every row is uniquely identifiable (primary key). Referential: foreign keys point to
  existing rows.

### 🏢 Reported in real interviews

- **Microsoft, Meta, Amazon** (reported, DataLemur's guides): "What are SQL
  constraints? Give examples." Part 1's table, with the error each one raises.
- **Microsoft** (reported): "What does a primary key require?" Unique **and** not
  null, which is exactly today's two constraints combined; tomorrow makes it one.



### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| partial index | An index (or unique index) over only the rows that match a condition, e.g. `ON subscriptions (customer_id) WHERE status = active`: uniqueness among active rows only. | — | Day 79 |
| `citext` | A case-insensitive text type provided by an extension. | — | Day 66 |
| trigger | Code the database runs automatically when rows are inserted, updated or deleted. | — | Day 94 |

---

## Practice

> **Available:** everything from Days 1–54, plus `NOT NULL`, `UNIQUE` (incl. multi-column
> and `NULLS NOT DISTINCT`), `CHECK`, named constraints, and the `pg_constraint` catalog.
>
> **Not available:** `PRIMARY KEY`, `FOREIGN KEY`, `ALTER TABLE`, `UPDATE`/`DELETE`.

### Section A — Drill (new concept only)

1. Create `lab_accounts`: an identity ID, a required unique `username`, a required
   `status` that must be `'active'`, `'suspended'` or `'closed'` (default `'active'`),
   and an optional `credit_limit` that can't be negative. Name the credit-limit
   constraint `credit_limit_not_negative`.
2. Insert one valid account.
3. Write one insert that violates each constraint. Read each error.
4. Insert an account with a `NULL` credit limit. Why does it pass?
5. Create `lab_discounts` with `price` and `sale_price`, and a named table constraint
   requiring `sale_price <= price`. Show a violation, and show a row that passes only
   because of a `NULL`.
6. Make a row violate two named `CHECK`s at once. Predict which one is reported.
7. Create `lab_enrolments (student_id, course_id)` where a student may enrol in a course
   only once. Show the violation.
8. Insert two enrolments with `student_id` `NULL` for the same course. Then recreate the
   table so that is refused.
9. Try a `CHECK` containing a subquery. Read the error.
10. List your `lab_accounts` constraints from `pg_constraint`.
11. Show that the failed inserts in problem 3 left gaps in `lab_accounts`' IDs.
12. Show that `UNIQUE` on `username` lets `'Sam'` and `'sam'` both in.

### Section B — Combination (with Days 01–54)

13. List every `CHECK` constraint in the nine `shopdb` tables with its definition.
14. For each `shopdb` table: how many columns are `NOT NULL` and how many nullable?
    (`information_schema.columns.is_nullable`)
15. **Before adding a rule, test the data.** How many existing `order_items` would
    violate a proposed `CHECK (discount_pct <= 0.5)`? And `CHECK (quantity <= 3)`?
16. Would `UNIQUE (lower(email))` on `customers` fail on today's data? And `UNIQUE
    (customer_id, order_date)` on `orders`? Answer with `GROUP BY … HAVING`.
17. Count constraints per `shopdb` table by kind (check, unique, primary key, foreign
    key) using `pg_constraint` and `FILTER`.
18. Create `lab_reviews` with: rating 1–5 (required), a title of at most 120 characters
    (`char_length`), a body that can't be empty, and one review per (customer, product).
    Test two violations.

### Section C — Recall (Days 40, 48, 52, 54)

19. (Day 54) Create a table whose `ALWAYS` identity starts at 100; insert two rows;
    show them.
20. (Day 52) How many orders have a captured payment?
21. (Day 48) Customer 20's orders with days since her previous order.
22. (Day 40) Customers who have never ordered, with `NOT EXISTS`.

### Section D — Challenge

23. Why can't a `CHECK` enforce "the total quantity of all order lines of an order must
    not exceed 10"? What would?
24. A `users.phone` column must be unique when present, but most users have none. Which
    `NULL` behaviour do you want, and why is the default right here?
25. A developer says "we validate everything in the API, database constraints just slow
    us down". Give three concrete counter-arguments.

---

## Solutions

### Section A

**1.**
```sql
CREATE TABLE lab_accounts (
    account_id   integer GENERATED ALWAYS AS IDENTITY,
    username     text NOT NULL UNIQUE,
    status       text NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'suspended', 'closed')),
    credit_limit numeric(12,2) CONSTRAINT credit_limit_not_negative CHECK (credit_limit >= 0)
);
```

```
CREATE TABLE
```

**2.**
```sql
INSERT INTO lab_accounts (username, credit_limit) VALUES ('sam', 500);
```

```
INSERT 0 1
```

**3.**
```sql
INSERT INTO lab_accounts (username) VALUES ('sam');
```

```
ERROR:  duplicate key value violates unique constraint "lab_accounts_username_key"
DETAIL:  Key (username)=(sam) already exists.
```

```sql
INSERT INTO lab_accounts (status) VALUES ('active');
```

```
ERROR:  null value in column "username" of relation "lab_accounts" violates not-null constraint
DETAIL:  Failing row contains (3, null, active, null).
```

```sql
INSERT INTO lab_accounts (username, status) VALUES ('kim', 'frozen');
```

```
ERROR:  new row for relation "lab_accounts" violates check constraint "lab_accounts_status_check"
DETAIL:  Failing row contains (4, kim, frozen, null).
```

```sql
INSERT INTO lab_accounts (username, credit_limit) VALUES ('lee', -1);
```

```
ERROR:  new row for relation "lab_accounts" violates check constraint "credit_limit_not_negative"
DETAIL:  Failing row contains (5, lee, active, -1.00).
```

Look at the IDs in the failing rows: 3, 4, 5. The duplicate-username attempt shows no
row, but it consumed ID **2**, because the identity value is computed **before** the row
is checked against the unique index. Every failed insert still spends a number.

**4.**
```sql
INSERT INTO lab_accounts (username) VALUES ('max');
```

```
INSERT 0 1
```

`credit_limit >= 0` with `NULL` is unknown, and a `CHECK` passes on unknown. If a limit
were mandatory, the column would also need `NOT NULL`.

**5.**
```sql
CREATE TABLE lab_discounts (
    price      numeric(10,2),
    sale_price numeric(10,2),
    CONSTRAINT sale_not_above_price CHECK (sale_price <= price)
);
INSERT INTO lab_discounts VALUES (100, 80);
```

```
CREATE TABLE
INSERT 0 1
```

```sql
INSERT INTO lab_discounts VALUES (100, 120);
```

```
ERROR:  new row for relation "lab_discounts" violates check constraint "sale_not_above_price"
DETAIL:  Failing row contains (100.00, 120.00).
```

```sql
INSERT INTO lab_discounts VALUES (NULL, 120);
```

```
INSERT 0 1
```

A sale price of 120 with no price at all passed. `price NOT NULL` would stop it.

**6.**
```sql
CREATE TABLE lab_two_checks (
    x integer CONSTRAINT b_x_positive CHECK (x > 0),
    y integer CONSTRAINT a_y_small CHECK (y < 10)
);
```

```
CREATE TABLE
```

```sql
INSERT INTO lab_two_checks VALUES (-1, 99);
```

```
ERROR:  new row for relation "lab_two_checks" violates check constraint "a_y_small"
DETAIL:  Failing row contains (-1, 99).
```

`a_y_small` sorts first alphabetically, so it's tested and reported first, even though
the `x` column comes first in the table.

**7.**
```sql
CREATE TABLE lab_enrolments (student_id int, course_id int, UNIQUE (student_id, course_id));
INSERT INTO lab_enrolments VALUES (1, 101);
```

```
CREATE TABLE
INSERT 0 1
```

```sql
INSERT INTO lab_enrolments VALUES (1, 101);
```

```
ERROR:  duplicate key value violates unique constraint "lab_enrolments_student_id_course_id_key"
DETAIL:  Key (student_id, course_id)=(1, 101) already exists.
```

**8.**
```sql
INSERT INTO lab_enrolments VALUES (NULL, 101);
INSERT INTO lab_enrolments VALUES (NULL, 101);
```

```
INSERT 0 1
INSERT 0 1
```

Both accepted. Recreated with `NULLS NOT DISTINCT`:
```sql
DROP TABLE lab_enrolments;
CREATE TABLE lab_enrolments (student_id int, course_id int, UNIQUE NULLS NOT DISTINCT (student_id, course_id));
INSERT INTO lab_enrolments VALUES (NULL, 101);
```

```
DROP TABLE
CREATE TABLE
INSERT 0 1
```

```sql
INSERT INTO lab_enrolments VALUES (NULL, 101);
```

```
ERROR:  duplicate key value violates unique constraint "lab_enrolments_student_id_course_id_key"
DETAIL:  Key (student_id, course_id)=(null, 101) already exists.
```

(The better fix for an enrolment table is `student_id NOT NULL`: an enrolment
without a student is meaningless.)

**9.** `ERROR:  cannot use subquery in check constraint` (Part 2).

**10.**
```sql
SELECT conname, contype, pg_get_constraintdef(oid)
FROM pg_constraint WHERE conrelid = 'lab_accounts'::regclass ORDER BY conname;
```

```
          conname          | contype |                               pg_get_constraintdef
---------------------------+---------+-----------------------------------------------------------------------------------
 credit_limit_not_negative | c       | CHECK ((credit_limit >= (0)::numeric))
 lab_accounts_status_check | c       | CHECK ((status = ANY (ARRAY['active'::text, 'suspended'::text, 'closed'::text])))
 lab_accounts_username_key | u       | UNIQUE (username)
(3 rows)
```

**11.**
```sql
SELECT account_id, username FROM lab_accounts ORDER BY account_id;
```

```
 account_id | username
------------+----------
          1 | sam
          6 | max
(2 rows)
```

IDs 2–5 were consumed by the four failed inserts of problem 3.

**12.**
```sql
INSERT INTO lab_accounts (username) VALUES ('Sam');
SELECT username FROM lab_accounts WHERE lower(username) = 'sam' ORDER BY username;
```

```
INSERT 0 1
 username
----------
 Sam
 sam
(2 rows)
```

### Section B

**13.** Part 4's query over `pg_constraint`, limited to `shopdb`'s tables:
```sql
SELECT conrelid::regclass AS table_name, conname, pg_get_constraintdef(oid) AS definition
FROM pg_constraint
WHERE contype = 'c' AND connamespace = 'public'::regnamespace AND conrelid::regclass::text NOT LIKE 'lab%'
ORDER BY conrelid::regclass::text, conname;
```
→ 14 constraints, e.g. `order_items_discount_pct_check CHECK (((discount_pct >= (0)::numeric)
AND (discount_pct < (1)::numeric)))` and `reviews_rating_check CHECK (((rating >= 1) AND
(rating <= 5)))`.

**14.**
```sql
SELECT table_name,
       count(*) FILTER (WHERE is_nullable = 'NO')  AS not_null_columns,
       count(*) FILTER (WHERE is_nullable = 'YES') AS nullable_columns
FROM information_schema.columns
WHERE table_schema = 'public' AND table_name NOT LIKE 'lab\_%'
GROUP BY table_name ORDER BY table_name;
```

```
 table_name  | not_null_columns | nullable_columns
-------------+------------------+------------------
 categories  |                2 |                2
 customers   |                7 |                4
 employees   |                8 |                2
 order_items |                6 |                0
 orders      |                5 |                3
 payments    |                6 |                0
 products    |                6 |                4
 reviews     |                6 |                2
 suppliers   |                2 |                4
(9 rows)
```

Mostly `NOT NULL`, as the docs recommend. Every nullable column is a deliberate
"may be unknown": `orders.employee_id` (self-service), `customers.phone`, and so on.

**15.**
```sql
SELECT count(*) FILTER (WHERE discount_pct > 0.5) AS would_break_discount_rule,
       count(*) FILTER (WHERE quantity > 3)       AS would_break_quantity_rule
FROM order_items;
```

```
 would_break_discount_rule | would_break_quantity_rule
---------------------------+---------------------------
                         0 |                         0
(1 row)
```

Both rules would be accepted by today's data. **Always run this query before adding a
constraint** to a table with data. Day 62 shows what happens if you don't, and the
`NOT VALID` option for adding a constraint without re-checking existing rows.

**16.**
```sql
SELECT lower(email), count(*) FROM customers GROUP BY lower(email) HAVING count(*) > 1;
```

```
 lower | count
-------+-------
(0 rows)
```

```sql
SELECT customer_id, order_date, count(*) FROM orders GROUP BY customer_id, order_date HAVING count(*) > 1;
```

```
 customer_id | order_date | count
-------------+------------+-------
(0 rows)
```

Neither rule is broken today. Whether the second **should** be a rule is a business
question: can a customer place two orders on one day? Usually yes, so no constraint.

**17.**
```sql
SELECT conrelid::regclass AS table_name,
       count(*) FILTER (WHERE contype = 'c') AS checks,
       count(*) FILTER (WHERE contype = 'u') AS uniques,
       count(*) FILTER (WHERE contype = 'p') AS primary_keys,
       count(*) FILTER (WHERE contype = 'f') AS foreign_keys
FROM pg_constraint
WHERE connamespace = 'public'::regnamespace AND conrelid::regclass::text NOT LIKE 'lab%'
GROUP BY conrelid::regclass::text, conrelid ORDER BY 1;
```

```
 table_name  | checks | uniques | primary_keys | foreign_keys
-------------+--------+---------+--------------+--------------
 categories  |      0 |       1 |            1 |            1
 suppliers   |      1 |       0 |            1 |            0
 products    |      3 |       0 |            1 |            2
 customers   |      1 |       1 |            1 |            0
 employees   |      1 |       1 |            1 |            1
 orders      |      1 |       0 |            1 |            2
 order_items |      3 |       1 |            1 |            2
 payments    |      3 |       0 |            1 |            1
 reviews     |      1 |       1 |            1 |            2
(9 rows)
```

Every table has exactly one primary key (Day 56); foreign keys connect them (Day 57).
Ordering by `conrelid::regclass` sorts by the internal identifier (creation order), not
alphabetically.

**18.**
```sql
CREATE TABLE lab_reviews (
    customer_id int NOT NULL,
    product_id  int NOT NULL,
    rating      int NOT NULL CONSTRAINT rating_1_to_5 CHECK (rating BETWEEN 1 AND 5),
    title       text CONSTRAINT title_max_120 CHECK (char_length(title) <= 120),
    body        text CONSTRAINT body_not_empty CHECK (body <> ''),
    CONSTRAINT one_review_per_product UNIQUE (customer_id, product_id)
);
INSERT INTO lab_reviews (customer_id, product_id, rating, body) VALUES (1, 1, 5, 'Great');
```

```
CREATE TABLE
INSERT 0 1
```

```sql
INSERT INTO lab_reviews (customer_id, product_id, rating, body) VALUES (1, 2, 6, 'Too good');
```

```
ERROR:  new row for relation "lab_reviews" violates check constraint "rating_1_to_5"
DETAIL:  Failing row contains (1, 2, 6, null, Too good).
```

```sql
INSERT INTO lab_reviews (customer_id, product_id, rating, body) VALUES (1, 1, 4, 'Second opinion');
```

```
ERROR:  duplicate key value violates unique constraint "one_review_per_product"
DETAIL:  Key (customer_id, product_id)=(1, 1) already exists.
```

`char_length(title) <= 120` is today's replacement for `varchar(120)` (Day 53): the
same rule, but named and easy to change.

**Clean up:**
```sql
DROP TABLE lab_members, lab_named, lab_pairs, lab_nnd, lab_accounts, lab_discounts,
           lab_two_checks, lab_enrolments, lab_reviews;
```

```
DROP TABLE
```

### Section C

**19.**
```sql
CREATE TABLE lab_hundred (id integer GENERATED ALWAYS AS IDENTITY (START WITH 100), note text);
INSERT INTO lab_hundred (note) VALUES ('a');
INSERT INTO lab_hundred (note) VALUES ('b');
SELECT * FROM lab_hundred;
DROP TABLE lab_hundred;
```

```
CREATE TABLE
INSERT 0 1
INSERT 0 1
 id  | note
-----+------
 100 | a
 101 | b
(2 rows)

DROP TABLE
```

**20.**
```sql
SELECT count(*) FROM orders o
WHERE EXISTS (SELECT 1 FROM payments p WHERE p.order_id = o.order_id AND p.status = 'captured');
```

```
 count
-------
    54
(1 row)
```

**21.**
```sql
SELECT order_id, order_date, order_date - lag(order_date) OVER (ORDER BY order_date) AS days_since_previous
FROM orders WHERE customer_id = 20 ORDER BY order_date;
```

```
 order_id | order_date | days_since_previous
----------+------------+---------------------
       25 | 2024-06-16 |                   ␀
       42 | 2024-10-17 |                 123
       57 | 2025-05-14 |                 209
(3 rows)
```

**22.**
```sql
SELECT first_name, last_name FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id)
ORDER BY last_name;
```

```
 first_name | last_name
------------+-----------
 Daniel     | Kim
 Arjun      | Mehta
 Nina       | Petrova
 Hannah     | Schmidt
(4 rows)
```

### Section D

**23.** A `CHECK` sees only the row being written, but "total over all lines of an
order" depends on **other rows** of `order_items`. Options: a trigger that sums the
order's lines on every insert/update and raises an error (Day 94), taking care with
concurrent inserts (two transactions can each see a total of 9 and both add 1; Day 83
covers the isolation fix). Or store the running total on the `orders` row and enforce
`CHECK (total_quantity <= 10)` there, updating it in the same transaction as the lines
(a denormalisation, Day 64).

**24.** You want the **default** (`NULL`s distinct): many users have no phone, and each
`NULL` means "unknown", not "the same unknown number". `NULLS NOT DISTINCT` would
allow only one user without a phone, which is absurd. The default is right whenever
`NULL` means "absent".

**25.** (1) **Other writers**: migrations, scripts, admin fixes, a second service, and a
data import all bypass the API's validation. (2) **Race conditions**: an API that
checks "is this email taken?" then inserts can be beaten by a concurrent request; only
a `UNIQUE` constraint is atomic. (3) **Bugs**: an API change can silently drop a
validation; the database rule still holds, and the error surfaces immediately instead
of as corrupted data months later. Also: constraints document the rules in the schema,
and the cost of a `CHECK` is tiny compared with cleaning bad data.

---

## Day 55 Checklist

- [ ] I can write `NOT NULL`, `UNIQUE` (single and multi-column) and `CHECK`, as column or table constraints
- [ ] I name constraints so their errors explain themselves
- [ ] I can read a constraint error and its `DETAIL`
- [ ] **I know a `CHECK` passes on `NULL`, so required rules need `NOT NULL` too**
- [ ] I know `UNIQUE` allows several `NULL`s by default, and when to use `NULLS NOT DISTINCT`
- [ ] I know `UNIQUE` on text is case-sensitive
- [ ] I know what a `CHECK` can't do and which tool to use instead
- [ ] I can list a table's constraints from `pg_constraint`
- [ ] I test existing data before proposing a new constraint

---

## What's next

**Day 56 — Primary keys.** Today's `UNIQUE` + `NOT NULL` on an ID is exactly what a
**primary key** is, with one more property: it's *the* identifier of the row, the
thing other tables point at. Tomorrow: `PRIMARY KEY`, surrogate vs natural keys,
composite keys, `uuid` vs `bigint`, and how key choices play out at scale.
