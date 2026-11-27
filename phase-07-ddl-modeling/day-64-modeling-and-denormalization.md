# Day 64 — Data Modeling, History and Denormalization

> **Phase** 7 · DDL & Data Modeling
> **Level** Intermediate → Advanced
> **Time** 150–180 minutes
> **Prerequisites** Days 01–63 (especially Day 26: relationships and ER diagrams; Day 63: normalization)
> **New concepts** from requirements to an ER model (entities, attributes, relationships, cardinality, weak and associative entities) · enforcing cross-table rules with composite foreign keys · modeling subtypes (single table, class table, concrete tables) · history tables (valid-from/valid-to, "as of" queries, slowly changing dimensions) · snapshot values vs denormalization · when and how to denormalize, and detecting drift · schemas: `CREATE SCHEMA`, qualified names, `search_path`, `current_schema()`, `SET SCHEMA`, `DROP SCHEMA … CASCADE`

---

## Why this matters

Normalization (Day 63) assumes someone already knows the **entities** and the **rules**.
In real work you get a paragraph of requirements and a deadline. The design you choose
from that paragraph lives for years. A missing entity, a relationship with the wrong
cardinality, or a value that should have had a history becomes a migration (Day 62),
a data clean-up, or an incident.

Today you practise the whole path: read requirements, find entities and relationships,
map them to tables with constraints that **enforce** the rules (including rules that span
tables), handle subtypes and history, and decide deliberately when to **break**
normalization for speed. You'll build it all inside its own **schema**, which is how real
databases keep applications, environments and extensions apart.

---

## Part 1 — From requirements to an ER model

The requirements for a small course platform:

> *Users sign up with an email and a name. Some users are **instructors**, with a bio and a
> payout account; an instructor can also take other courses as a student. An instructor
> **creates courses**; each course has one instructor, a title, a price, and is either a
> draft or published. A course is made of **lessons** in a fixed order; a lesson belongs to
> one course. Students **enroll** in courses; we record when, and the **price they paid**
> (coupons make it differ from the list price). Students **complete** lessons of courses
> they're enrolled in, and we need to know when. A student may **review** a course they're
> enrolled in, once, with a rating from 1 to 5.*

### Step 1: find the entities (nouns that have their own identity and facts)

| Candidate noun | Entity? | Why |
|---|---|---|
| user | ✅ | identity (email), facts (name) |
| instructor | ✅, as a **role** of a user | extra facts (bio, payout) only some users have: a 1:1 optional extension |
| course | ✅ | identity, facts, relationships |
| lesson | ✅ (**weak**) | only exists within a course; "lesson 2" means nothing without its course |
| enrollment | ✅ (**associative**) | the M:N link user ↔ course, with its own facts (date, price paid) |
| completion | ✅ (associative) | the link enrollment ↔ lesson, with a date |
| review | ✅ | at most one per enrollment, with a rating |
| email, name, title, price, bio | ❌ | **attributes** of entities, not entities |
| coupon | ❓ | mentioned, but no facts required yet; `price_paid` is enough for now |

### Step 2: relationships and cardinality

```
users 1 ──── 0..1 instructor_profiles      (some users are instructors)
instructor_profiles 1 ──── 0..N courses   (an instructor creates many courses)
courses 1 ──── 1..N lessons               (a course is made of lessons)
users M ──── N courses   via enrollments  (with enrolled_on, price_paid)
enrollments 1 ──── 0..N completions ──── 1 lessons
enrollments 1 ──── 0..1 reviews
```

### Step 3: the rules the schema must enforce

1. A course's instructor must **be** an instructor, not just any user.
2. Lesson positions are unique **within** a course.
3. A completion must be for a lesson of a course the student is **enrolled in**.
4. A review requires an enrollment, and at most one per enrollment.
5. Ratings are 1–5; prices aren't negative; status is draft or published.

Rules 1, 2, 4 and 5 are ordinary keys and `CHECK`s. Rule 3 spans **three** tables, and
it's where good modeling shows.

---

## Part 2 — Mapping to tables, in a schema

Create a **schema** (Part 6 explains them fully): a named container for tables, like a
folder. Name tables as `schema.table`:

```sql
CREATE SCHEMA lab_learn;
CREATE TABLE lab_learn.users (
    user_id   integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email     text NOT NULL UNIQUE,
    full_name text NOT NULL
);
CREATE TABLE lab_learn.instructor_profiles (
    user_id     integer PRIMARY KEY REFERENCES lab_learn.users ON DELETE CASCADE,
    bio         text NOT NULL,
    payout_iban text
);
CREATE TABLE lab_learn.courses (
    course_id     integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    instructor_id integer NOT NULL REFERENCES lab_learn.instructor_profiles,
    title         text NOT NULL,
    price         numeric(8,2) NOT NULL CHECK (price >= 0),
    status        text NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'published'))
);
CREATE TABLE lab_learn.lessons (
    lesson_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    course_id integer NOT NULL REFERENCES lab_learn.courses ON DELETE CASCADE,
    lesson_no integer NOT NULL CHECK (lesson_no > 0),
    title     text NOT NULL,
    UNIQUE (course_id, lesson_no),
    UNIQUE (course_id, lesson_id)
);
CREATE TABLE lab_learn.enrollments (
    user_id     integer REFERENCES lab_learn.users,
    course_id   integer REFERENCES lab_learn.courses,
    enrolled_on date NOT NULL,
    price_paid  numeric(8,2) NOT NULL CHECK (price_paid >= 0),
    PRIMARY KEY (user_id, course_id)
);
CREATE TABLE lab_learn.completions (
    user_id      integer,
    course_id    integer,
    lesson_id    integer,
    completed_on date NOT NULL,
    PRIMARY KEY (user_id, lesson_id),
    FOREIGN KEY (user_id, course_id)   REFERENCES lab_learn.enrollments,
    FOREIGN KEY (course_id, lesson_id) REFERENCES lab_learn.lessons (course_id, lesson_id)
);
CREATE TABLE lab_learn.reviews (
    user_id   integer,
    course_id integer,
    rating    integer NOT NULL CHECK (rating BETWEEN 1 AND 5),
    body      text,
    PRIMARY KEY (user_id, course_id),
    FOREIGN KEY (user_id, course_id) REFERENCES lab_learn.enrollments
);
```

```
CREATE SCHEMA
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
```

How each modeling decision became SQL:

| Decision | SQL |
|---|---|
| instructor = optional 1:1 extension of user | `instructor_profiles.user_id` is **both** primary key and foreign key |
| rule 1: only instructors create courses | `courses.instructor_id` references `instructor_profiles`, not `users` |
| lesson is weak, numbered within its course | `UNIQUE (course_id, lesson_no)` |
| enrollment is the M:N link | composite primary key `(user_id, course_id)` |
| rule 3: completions only for enrolled courses' lessons | **two composite foreign keys**: `(user_id, course_id)` must be an enrollment, and `(course_id, lesson_id)` must be a real lesson of **that** course |
| rule 4: one review per enrollment | primary key `(user_id, course_id)` + foreign key to `enrollments` |

The extra `UNIQUE (course_id, lesson_id)` on `lessons` looks redundant (`lesson_id` alone
is unique), but a foreign key must reference columns with a unique constraint on exactly
those columns (Day 57), and the completion's foreign key needs the **pair**. Load data:

```sql
INSERT INTO lab_learn.users (email, full_name) VALUES
    ('ana@learn.test', 'Ana Ortiz'), ('ben@learn.test', 'Ben Cole'),
    ('chloe@learn.test', 'Chloe Wu'), ('dev@learn.test', 'Dev Rao');
INSERT INTO lab_learn.instructor_profiles VALUES (1, 'Database engineer', NULL), (4, 'Python trainer', NULL);
INSERT INTO lab_learn.courses (instructor_id, title, price, status) VALUES
    (1, 'SQL Basics', 49.00, 'published'), (1, 'Advanced Postgres', 99.00, 'published'),
    (4, 'Python Intro', 39.00, 'draft');
INSERT INTO lab_learn.lessons (course_id, lesson_no, title) VALUES
    (1, 1, 'SELECT'), (1, 2, 'WHERE'), (1, 3, 'JOIN'),
    (2, 1, 'Indexes'), (2, 2, 'MVCC'),
    (3, 1, 'Variables');
INSERT INTO lab_learn.enrollments VALUES
    (2, 1, '2025-01-05', 39.00), (3, 1, '2025-01-07', 49.00),
    (3, 2, '2025-02-01', 99.00), (4, 1, '2025-02-10', 49.00);
INSERT INTO lab_learn.completions VALUES
    (2, 1, 1, '2025-01-06'), (2, 1, 2, '2025-01-09'),
    (3, 1, 1, '2025-01-08'), (3, 1, 2, '2025-01-08'), (3, 1, 3, '2025-01-12'),
    (3, 2, 4, '2025-02-03');
INSERT INTO lab_learn.reviews VALUES (2, 1, 4, 'Clear'), (3, 1, 5, 'Great intro');
```

```
INSERT 0 4
INSERT 0 2
INSERT 0 3
INSERT 0 6
INSERT 0 4
INSERT 0 6
INSERT 0 2
```

Dev (user 4) is an instructor **and** a student of Ana's course; the model allows it
because instructor is a role, not a separate kind of person. Now try to break the rules:

```sql
INSERT INTO lab_learn.courses (instructor_id, title, price) VALUES (2, 'Ben''s Course', 10);
```

```
ERROR:  insert or update on table "courses" violates foreign key constraint "courses_instructor_id_fkey"
DETAIL:  Key (instructor_id)=(2) is not present in table "instructor_profiles".
```

```sql
INSERT INTO lab_learn.completions VALUES (2, 2, 4, '2025-03-01');
```

```
ERROR:  insert or update on table "completions" violates foreign key constraint "completions_user_id_course_id_fkey"
DETAIL:  Key (user_id, course_id)=(2, 2) is not present in table "enrollments".
```

Ben isn't enrolled in course 2. And a lesson that belongs to a **different** course than
the one claimed:

```sql
INSERT INTO lab_learn.completions VALUES (2, 1, 4, '2025-03-01');
```

```
ERROR:  insert or update on table "completions" violates foreign key constraint "completions_course_id_lesson_id_fkey"
DETAIL:  Key (course_id, lesson_id)=(1, 4) is not present in table "lessons".
```

Ben **is** enrolled in course 1, but lesson 4 is part of course 2, so the pair `(1, 4)`
isn't in `lessons`. One more:

```sql
INSERT INTO lab_learn.reviews VALUES (4, 2, 5, 'Never took it');
```

```
ERROR:  insert or update on table "reviews" violates foreign key constraint "reviews_user_id_course_id_fkey"
DETAIL:  Key (user_id, course_id)=(4, 2) is not present in table "enrollments".
```

Every rule from Step 3 is enforced by the database itself, with no application code.
The payoff query, progress per enrollment:

```sql
SELECT u.full_name, c.title,
       count(cp.lesson_id) AS done,
       (SELECT count(*) FROM lab_learn.lessons l WHERE l.course_id = e.course_id) AS lessons
FROM   lab_learn.enrollments e
JOIN   lab_learn.users u   ON u.user_id = e.user_id
JOIN   lab_learn.courses c ON c.course_id = e.course_id
LEFT JOIN lab_learn.completions cp ON cp.user_id = e.user_id AND cp.course_id = e.course_id
GROUP  BY u.full_name, c.title, e.course_id
ORDER  BY u.full_name, c.title;
```

```
 full_name |       title       | done | lessons
-----------+-------------------+------+---------
 Ben Cole  | SQL Basics        |    2 |       3
 Chloe Wu  | Advanced Postgres |    1 |       2
 Chloe Wu  | SQL Basics        |    3 |       3
 Dev Rao   | SQL Basics        |    0 |       3
(4 rows)
```

### ER-to-table mapping rules (summary)

| ER construct | Table design |
|---|---|
| entity | table with a primary key |
| simple attribute | column (`NOT NULL` if mandatory) |
| composite attribute (an address) | several columns (or its own table if shared) |
| multi-valued attribute (several phones) | its own table: `(owner_id, value)` |
| derived attribute (age, order total) | don't store, compute (or denormalize deliberately, Part 5) |
| 1:N | foreign key on the **N** side; `NOT NULL` if participation is mandatory |
| 1:1 optional extension | the extension's primary key is also its foreign key |
| M:N | associative table with a composite primary key, plus the link's own attributes |
| weak entity | its owner's key is part of its identity (`UNIQUE (owner_id, local_no)`) |

---

## Part 3 — Subtypes

Lessons come in kinds: a **video** has a duration, a **quiz** a pass mark, an **article**
a word count. Three standard mappings:

**(a) Single table**: one table, a `kind` column, nullable type-specific columns, and
`CHECK`s tying them together:

```sql
CREATE TABLE lab_learn.content_items (
    item_id    integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    kind       text NOT NULL CHECK (kind IN ('video', 'quiz', 'article')),
    title      text NOT NULL,
    duration_s integer,
    pass_mark  integer,
    word_count integer,
    CHECK ((kind = 'video')   = (duration_s IS NOT NULL)),
    CHECK ((kind = 'quiz')    = (pass_mark IS NOT NULL)),
    CHECK ((kind = 'article') = (word_count IS NOT NULL))
);
INSERT INTO lab_learn.content_items (kind, title, duration_s) VALUES ('video', 'Intro', 300);
INSERT INTO lab_learn.content_items (kind, title, pass_mark) VALUES ('quiz', 'Check-up', 70);
INSERT INTO lab_learn.content_items (kind, title, duration_s) VALUES ('quiz', 'Broken quiz', 60);
```

```
CREATE TABLE
INSERT 0 1
INSERT 0 1
ERROR:  new row for relation "content_items" violates check constraint "content_items_check"
DETAIL:  Failing row contains (3, quiz, Broken quiz, 60, null, null).
```

`(kind = 'video') = (duration_s IS NOT NULL)` compares two booleans: "it's a video
**exactly when** it has a duration". The quiz with a duration and no pass mark is
rejected. Single-table is simple and fast to query; its cost is many `NULL` columns as
kinds multiply.

**(b) Class table**: a base table for shared columns, plus one table per kind sharing the
primary key (1:1). A composite foreign key can even guarantee a video row's base row
**is** a video:

```sql
CREATE TABLE lab_learn.items_base (
    item_id integer PRIMARY KEY,
    kind    text NOT NULL CHECK (kind IN ('video', 'quiz')),
    title   text NOT NULL,
    UNIQUE (item_id, kind)
);
CREATE TABLE lab_learn.videos (
    item_id    integer PRIMARY KEY,
    kind       text NOT NULL DEFAULT 'video' CHECK (kind = 'video'),
    duration_s integer NOT NULL,
    FOREIGN KEY (item_id, kind) REFERENCES lab_learn.items_base (item_id, kind)
);
INSERT INTO lab_learn.items_base VALUES (1, 'video', 'Intro'), (2, 'quiz', 'Check-up');
INSERT INTO lab_learn.videos (item_id, duration_s) VALUES (1, 300);
INSERT INTO lab_learn.videos (item_id, duration_s) VALUES (2, 60);
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 2
INSERT 0 1
ERROR:  insert or update on table "videos" violates foreign key constraint "videos_item_id_kind_fkey"
DETAIL:  Key (item_id, kind)=(2, video) is not present in table "items_base".
```

Item 2 is a quiz, so `(2, 'video')` doesn't exist in `items_base`. No `NULL` columns and
strong constraints, at the cost of a join to read a full item.

**(c) Concrete tables**: separate `videos`, `quizzes`, `articles` tables each with all
columns, and no shared table. Simple per type, but "all items of a course" needs a
`UNION ALL`, and nothing keeps IDs unique **across** types.

| | Single table | Class table | Concrete tables |
|---|---|---|---|
| Reading all kinds together | easiest | join | `UNION ALL` |
| Unused `NULL` columns | many | none | none |
| Type-specific `NOT NULL` | via `CHECK` | natural | natural |
| Foreign keys **to** "any item" | easy | easy (to base) | impossible |
| Good when | few kinds, few extra columns | many kinds or columns | kinds never queried together |

🐘 PostgreSQL also has table **inheritance** (`CREATE TABLE videos (…) INHERITS (items)`),
but primary keys, unique constraints and foreign keys don't apply across the hierarchy,
so it's rarely used for modeling. (Its main use was partitioning, which has its own
syntax now, Day 102.)

---

## Part 4 — History: values that change over time

Ana raises the price of **SQL Basics**. If `courses.price` is simply updated, the old
price is gone: you can't answer "what did this course cost last December?". Two separate
needs, often confused:

1. **Snapshot of a fact at the moment of an event.** `enrollments.price_paid` stores what
   **this** student paid. It's not a copy of `courses.price`: it's a different fact (a
   coupon may apply), so storing it isn't denormalization. Same for `order_items.unit_price`
   in `shopdb` (Day 63).
2. **The history of a value.** A **history table** keeps every version with the period it
   was valid:

```sql
CREATE TABLE lab_learn.course_prices (
    course_id  integer NOT NULL REFERENCES lab_learn.courses,
    price      numeric(8,2) NOT NULL CHECK (price >= 0),
    valid_from date NOT NULL,
    valid_to   date,
    PRIMARY KEY (course_id, valid_from),
    CHECK (valid_to IS NULL OR valid_to > valid_from)
);
INSERT INTO lab_learn.course_prices VALUES
    (1, 59.00, '2024-06-01', '2025-01-01'),
    (1, 49.00, '2025-01-01', '2025-03-01'),
    (1, 55.00, '2025-03-01', NULL),
    (2, 99.00, '2024-09-01', NULL);
UPDATE lab_learn.courses SET price = 55.00 WHERE course_id = 1;
```

```
CREATE TABLE
INSERT 0 4
UPDATE 1
```

`courses.price` keeps the **current** price for everyday reads; `course_prices` keeps
every version.

Each row is valid from `valid_from` (inclusive) up to `valid_to` (exclusive), a
**half-open** interval like Day 15's date ranges; `NULL` means "still current". The price
**as of** a date:

```sql
SELECT course_id, price FROM lab_learn.course_prices
WHERE  course_id = 1 AND valid_from <= DATE '2024-12-31'
  AND  (valid_to IS NULL OR DATE '2024-12-31' < valid_to);
```

```
 course_id | price
-----------+-------
         1 | 59.00
(1 row)
```

And for every enrollment, the list price on that day vs what was paid:

```sql
SELECT e.user_id, e.course_id, e.enrolled_on, e.price_paid,
       (SELECT p.price FROM lab_learn.course_prices p
        WHERE  p.course_id = e.course_id AND p.valid_from <= e.enrolled_on
          AND  (p.valid_to IS NULL OR e.enrolled_on < p.valid_to)) AS list_price
FROM   lab_learn.enrollments e ORDER BY e.enrolled_on;
```

```
 user_id | course_id | enrolled_on | price_paid | list_price
---------+-----------+-------------+------------+------------
       2 |         1 | 2025-01-05  |      39.00 |      49.00
       3 |         1 | 2025-01-07  |      49.00 |      49.00
       3 |         2 | 2025-02-01  |      99.00 |      99.00
       4 |         1 | 2025-02-10  |      49.00 |      49.00
(4 rows)
```

Ben paid 39 when the list price was 49: a coupon. The scalar subquery would raise an error
if two versions overlapped on a date, which is a free consistency check. Preventing
overlaps **at write time** needs an *exclusion constraint* (Day 70); "only one current
row per course" needs a *partial unique index* (Day 79).

In data warehousing this is a **slowly changing dimension**: **Type 1** overwrites the
value (no history), **Type 2** adds a new row with a validity period (above). Day 106
goes further with temporal and bitemporal tables.

---

## Part 5 — Denormalization, deliberately

**Denormalization** means storing a fact **twice**, or storing something **derivable**,
to make reads cheaper. It's a trade: faster or simpler reads for more work on every
write, plus the risk the copies **disagree** (*drift*).

Classic cases:

| Denormalization | Why | Kept in sync by |
|---|---|---|
| `orders.goods_total` | avoid summing lines for every order list | the application in the same transaction (Day 82), or a trigger (Day 94) |
| `products.review_count`, `avg_rating` | product listing pages without aggregating reviews | trigger or periodic job |
| a `daily_sales` summary table | dashboards over years of data | batch upsert (Day 61), or a materialized view (Day 90) |
| `customer_name` copied onto invoices | the invoice must show the name **as it was** | never updated: that's a snapshot, not drift |

Build a stored total on lab copies and watch it drift:

```sql
CREATE TABLE lab_d_lines (order_item_id integer PRIMARY KEY, order_id integer NOT NULL,
                          quantity integer NOT NULL, unit_price numeric(10,2) NOT NULL, discount_pct numeric(4,3) NOT NULL);
CREATE TABLE lab_d_orders (order_id integer PRIMARY KEY, goods_total numeric(12,2) NOT NULL);
INSERT INTO lab_d_lines SELECT order_item_id, order_id, quantity, unit_price, discount_pct FROM order_items;
INSERT INTO lab_d_orders
SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) FROM lab_d_lines GROUP BY order_id;
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 105
INSERT 0 60
```

Reads are now trivial: `SELECT goods_total FROM lab_d_orders WHERE order_id = 1`. Then a
code path adds a line and **forgets** the total:

```sql
INSERT INTO lab_d_lines VALUES (1001, 1, 2, 15.00, 0);
```

```
INSERT 0 1
```

Every denormalization needs a **reconciliation query** that compares the copy with the
truth:

```sql
SELECT d.order_id, d.goods_total AS stored, t.actual
FROM   lab_d_orders d
JOIN  (SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS actual
       FROM lab_d_lines GROUP BY order_id) t ON t.order_id = d.order_id
WHERE  d.goods_total <> t.actual;
```

```
 order_id | stored |  actual
----------+--------+-----------
        6 | 196.98 | 196.98100
        1 | 149.97 | 179.97000
(2 rows)
```

Two rows, but only order 1 really drifted (the new 2 × 15.00 line is missing). Order 6 is
a **false alarm**: its exact total has three decimals (a discount), and the `numeric(12,2)`
column rounded it when it was stored. A reconciliation must compare **at the stored
precision**:

```sql
SELECT d.order_id, d.goods_total AS stored, t.actual
FROM   lab_d_orders d
JOIN  (SELECT order_id, round(sum(quantity * unit_price * (1 - discount_pct)), 2) AS actual
       FROM lab_d_lines GROUP BY order_id) t ON t.order_id = d.order_id
WHERE  d.goods_total <> t.actual;
```

```
 order_id | stored | actual
----------+--------+--------
        1 | 149.97 | 179.97
(1 row)
```

And a repair (Day 60's aggregate-first `UPDATE … FROM`), with the same rounding:

```sql
UPDATE lab_d_orders d SET goods_total = t.actual
FROM  (SELECT order_id, round(sum(quantity * unit_price * (1 - discount_pct)), 2) AS actual
       FROM lab_d_lines GROUP BY order_id) t
WHERE  t.order_id = d.order_id AND d.goods_total <> t.actual
RETURNING d.order_id, d.goods_total;
```

```
 order_id | goods_total
----------+-------------
        1 |      179.97
(1 row)

UPDATE 1
```

> **When to denormalize:** only after you've **measured** a read problem that indexes
> (Day 74) and better queries can't fix, and when you can name the mechanism that keeps
> the copy correct **and** the query that detects drift. "Normalize until it hurts,
> denormalize until it works" is the folk version.

---

## Part 6 — Schemas: namespaces inside a database

A **database** contains **schemas**; a schema contains tables, sequences, functions and
other objects. Every `shopdb` table you've used lives in the schema **`public`**, which
every new database has. The docs list the reasons for more schemas: to let many users or
applications share one database without interfering, to organise objects into logical
groups, and to keep third-party objects from colliding with your names.

```sql
SELECT nspname AS schema_name FROM pg_namespace
WHERE  nspname IN ('public', 'lab_learn', 'pg_catalog', 'information_schema') ORDER BY nspname;
```

```
    schema_name
--------------------
 information_schema
 lab_learn
 pg_catalog
 public
(4 rows)
```

`pg_catalog` holds the system catalog (Day 53), and `information_schema` the
standard views onto it. Names starting with `pg_` are reserved:

```sql
CREATE SCHEMA pg_mine;
```

```
ERROR:  unacceptable schema name "pg_mine"
DETAIL:  The prefix "pg_" is reserved for system schemas.
```

### Qualified names and `search_path`

`lab_learn.courses` is a **qualified** name. An **unqualified** name like `products` is
looked up through the **`search_path`**, a list of schemas tried in order:

```sql
SHOW search_path;
SELECT current_schema();
```

```
   search_path
-----------------
 "$user", public
(1 row)

 current_schema
----------------
 public
(1 row)
```

`"$user"` means "a schema named like the current user, if one exists" (normally none), so
`public` is the first real schema. That's the **current schema**, where unqualified
`CREATE TABLE`s go. (`pg_catalog` is always searched first, even though it isn't listed.)

Same table name, two schemas:

```sql
CREATE TABLE lab_learn.products (note text);
INSERT INTO lab_learn.products VALUES ('I am lab_learn.products');
SELECT count(*) AS public_products FROM products;
SET search_path = lab_learn, public;
SELECT current_schema();
SELECT * FROM products;
RESET search_path;
SELECT count(*) AS back_to_public FROM products;
```

```
CREATE TABLE
INSERT 0 1
 public_products
-----------------
              25
(1 row)

SET
 current_schema
----------------
 lab_learn
(1 row)

          note
-------------------------
 I am lab_learn.products
(1 row)

RESET
 back_to_public
----------------
             25
(1 row)
```

With `lab_learn` first in the path, the same unqualified `products` meant a different
table. `SET` lasts for the session (until `RESET` or disconnect). ⚠️ This is why
production code and migrations should **qualify** names, or set `search_path` explicitly:
an unexpected path can make a query read or write the wrong table. (It's also a security
issue: anyone who can create objects in a schema on your path can shadow your tables and
functions. Privileges are Day 96.)

### Moving and dropping

```sql
CREATE TABLE lab_learn.lab_scratch (x integer);
ALTER TABLE lab_learn.lab_scratch SET SCHEMA public;
SELECT schemaname, tablename FROM pg_tables WHERE tablename = 'lab_scratch';
DROP TABLE lab_scratch;
```

```
CREATE TABLE
ALTER TABLE
 schemaname |  tablename
------------+-------------
 public     | lab_scratch
(1 row)

DROP TABLE
```

```sql
DROP SCHEMA lab_learn;
```

```
ERROR:  cannot drop schema lab_learn because other objects depend on it
DETAIL:  table lab_learn.users depends on schema lab_learn
table lab_learn.instructor_profiles depends on schema lab_learn
table lab_learn.courses depends on schema lab_learn
table lab_learn.lessons depends on schema lab_learn
table lab_learn.enrollments depends on schema lab_learn
table lab_learn.completions depends on schema lab_learn
table lab_learn.reviews depends on schema lab_learn
table lab_learn.content_items depends on schema lab_learn
table lab_learn.items_base depends on schema lab_learn
table lab_learn.videos depends on schema lab_learn
table lab_learn.course_prices depends on schema lab_learn
table lab_learn.products depends on schema lab_learn
HINT:  Use DROP ... CASCADE to drop the dependent objects too.
```

A schema with objects in it can't be dropped without `CASCADE`, which drops **everything**
inside: the same caution as Day 57's `DROP TABLE … CASCADE`. We'll do that in the
clean-up at the end.

Common uses of schemas:

| Use | Example |
|---|---|
| one schema per application or service in a shared database | `billing`, `catalog`, `auth` |
| separating raw, cleaned and reporting data | `staging`, `core`, `reporting` |
| extensions kept out of your namespace | `CREATE EXTENSION … SCHEMA extensions` (Day 103) |
| schema-per-tenant multi-tenancy | `tenant_acme`, `tenant_globex` (Day 106 compares the models) |
| per-user sandboxes | `CREATE SCHEMA alice AUTHORIZATION alice` (Day 96) |

Other databases differ: in MySQL "schema" and "database" are synonyms (no level in
between), while SQL Server and Oracle have schemas much like PostgreSQL's.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Modeling a role (instructor) as a separate person table | Duplicate people when someone is both | Role = 1:1 extension of the person |
| 2 | Cross-table rules left to the application | Completions for courses never enrolled in | Composite foreign keys |
| 3 | Referencing `users` instead of `instructor_profiles` | Any user can "teach" | Reference the table that **is** the rule |
| 4 | Overwriting a value that has history | "What was the price last year?" is unanswerable | History table with validity periods |
| 5 | Calling a snapshot (`price_paid`) denormalization and "fixing" it | Wrong historic data | Ask: is it the same fact, or the fact at an event? |
| 6 | Denormalizing without a sync mechanism | Silent drift | Same-transaction writes or triggers, plus a reconciliation query |
| 7 | Reconciling a rounded copy against an exact sum | False drift alarms | Compare at the stored precision (`round(…, 2)`) |
| 8 | Subtype columns without `CHECK`s | A quiz with a duration | `CHECK ((kind = 'x') = (col IS NOT NULL))` |
| 9 | Relying on `search_path` in scripts | Wrong table read or written | Qualify names |
| 10 | `DROP SCHEMA … CASCADE` | Drops every object inside | Read what's inside first |

---

## Interview angles

- **Junior**: "How do you model a many-to-many relationship?" → An associative table with a
  composite primary key of the two foreign keys, plus the link's own attributes.
- **Mid**: "Design the tables for (an online course platform / a ride-sharing app / a
  blog)." → Walk the method aloud: entities, relationships with cardinality, rules, then
  keys and constraints. Interviewers grade the **process** and the rules you enforce.
- **Mid**: "How do you keep a price history?" → Snapshot the price on the transaction
  row, and/or a history table with half-open validity periods; mention overlap
  prevention.
- **Senior**: "When would you denormalize?" → After measuring a read problem; name the
  sync mechanism and the drift check; prefer summary tables or materialized views over
  scattered copies.
- **Senior**: "Subtypes: how would you store payments that can be card, bank or wallet?"
  → Compare single-table vs class-table vs concrete, choose with reasons.
- **Senior**: "What's a schema in PostgreSQL and why use several?" → A namespace within a
  database; separation of apps/layers/extensions/tenants; `search_path` pitfalls.

### 🏢 Reported in real interviews

- **Amazon, Meta, Uber** (widely reported in backend and data-engineering rounds): "design
  the database schema for (an e-commerce store / Instagram's followers and likes / trips
  and drivers)". Parts 1–2's method.
- **Airbnb, Booking.com** (reported): "store prices that change over time and answer what
  a listing cost on a given date". Part 4.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| transaction | A group of statements that succeed or fail as one unit — all of them happen, or none do. | — | Day 82 |
| extension | An add-on module installed into a database to provide extra types or functions. | `\dx` — lists installed extensions. | Day 103 |
| view | A saved query you can select from like a table. | — | Day 89 |
| materialized view | A view whose result is stored and refreshed on demand. | — | Day 90 |
| trigger | Code the database runs automatically when rows are inserted, updated or deleted. | — | Day 94 |
| exclusion constraint | A constraint that forbids two rows whose values "conflict" by an operator, e.g. overlapping date ranges for the same room. | — | Day 70 |
| index (B-tree) | A sorted lookup structure that finds rows without reading the whole table; every primary key and `UNIQUE` constraint has one. | `\d products` — the `Indexes:` section | Day 74 |
| partial unique index | A unique index over only the rows matching a `WHERE`, e.g. one current price per course. | — | Day 79 |
| lock | A marker a session places on a row or table so others can't change it at the same moment. | — | Day 86 |
| privileges (`GRANT`) | Permissions saying which roles may read, write or create objects in a table or schema. | `SELECT has_schema_privilege('public', 'USAGE');` | Day 96 |
| partitioning | Splitting one big table into child tables by a key such as date. | — | Day 102 |

---

## Practice

> **Available:** everything from Days 1–63, plus modeling, composite foreign keys for
> cross-table rules, subtype mappings, history tables, denormalization with
> reconciliation, and schemas.
>
> **Not available:** triggers, exclusion constraints, transactions, views, privileges.
>
> Work in the `lab_learn` schema or `lab_` tables; never change `shopdb`'s tables.

### Section A — Drill (new concept only)

1. List the entities, attributes and relationships in: *"A gym has members. Members book
   classes; each class session has a trainer, a room and a start time. A room holds a
   fixed number of people."*
2. For problem 1, give each relationship's cardinality and say which entity is
   associative.
3. In `lab_learn`, add a `lab_learn.tags (tag_id, name UNIQUE)` table and a junction
   table linking courses to tags. Tag "SQL Basics" with two tags.
4. Try to tag a course that doesn't exist. Read the error.
5. Try to enroll a user twice in the same course. Which constraint stops it?
6. Insert a completion for Dev (user 4) of lesson 1 in course 1. Then try lesson 6 of
   course 3. Why does one fail?
7. Add an article to `lab_learn.content_items`, then one without a word count.
8. Which of these are snapshots and which would be denormalization: (a) `order_items.unit_price`;
   (b) `orders.customer_email` copied from `customers`; (c) `invoices.billing_address` at
   invoice time; (d) `products.times_sold`?
9. Add a price version for course 2 starting `2025-04-01` at 89.00 (closing the current
   one). Show course 2's history.
10. What did course 2 cost on `2025-03-15` and on `2025-04-15`?
11. Create a schema `lab_reporting`, a table in it, and query it with a qualified name.
    Then drop the schema.
12. Show `search_path` and `current_schema()`. Where would `CREATE TABLE lab_x (a int)` go?

### Section B — Combination (with Days 01–63)

13. Per course: number of enrollments, average price paid, and average rating, including
    courses with no enrollments.
14. Students who completed **every** lesson of a course they're enrolled in (Day 38's
    "for all" pattern).
15. Model and build (in `lab_learn`) "a course can have **several** instructors, one of
    them the lead". What changes, and how do you enforce "exactly one lead"? (You may
    describe the part that needs a feature you haven't learned.)
16. In `shopdb` copies, denormalize `review_count` onto products: build it, add a review
    to the copy without updating the count, detect the drift, repair it.
17. Using `course_prices`, list each course's price changes with the percentage change
    from the previous version (Day 48's `lag`).
18. Normalize check (Day 63): list the FDs of `lab_learn.enrollments` and say which normal
    form it is in.

### Section C — Recall (Days 49, 57, 61, 63)

19. (Day 63) Compute `{A, C}⁺` for R(A, B, C, D) with A → B, BC → D.
20. (Day 61) Upsert a user by email: insert `('ben@learn.test', 'Benjamin Cole')`, updating
    the name if the email exists.
21. (Day 57) What happens to `lab_learn.lessons` when a course is deleted, and why?
22. (Day 49) Running total of `price_paid` over enrollments by date.

### Section D — Challenge

23. Model a hotel booking system: hotels, room types, rooms, guests, bookings that cover a
    date range, and prices that vary by date. Give the tables, keys, the rule "a room can't
    be double-booked", and what you'd need to enforce it.
24. A product team wants `customer_lifetime_value` on the customers table "for speed".
    Argue for or against, and describe a safer alternative.
25. You inherit a database where every table is in `public`, with names prefixed `billing_`,
    `auth_`, `catalog_`. Propose a migration to schemas without breaking running
    applications.

---

## Solutions

### Section A

**1.** Entities: **member**, **class** (the kind, e.g. "Yoga"), **class session**,
**trainer**, **room**, **booking**. Attributes: member name; session start time; room
capacity. Relationships: member books session (via booking); session has one trainer; a
session is in one room; a session is an occurrence of a class.

**2.** member M:N session via **booking** (associative); trainer 1:N session; room 1:N
session; class 1:N session. (Capacity: "bookings per session ≤ room capacity" is a rule
across tables that keys can't express; it needs a trigger or a check at booking time with
locking, Days 86 and 94.)

**3.**
```sql
CREATE TABLE lab_learn.tags (tag_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text NOT NULL UNIQUE);
CREATE TABLE lab_learn.course_tags (
    course_id integer REFERENCES lab_learn.courses ON DELETE CASCADE,
    tag_id    integer REFERENCES lab_learn.tags ON DELETE CASCADE,
    PRIMARY KEY (course_id, tag_id)
);
INSERT INTO lab_learn.tags (name) VALUES ('databases'), ('beginner');
INSERT INTO lab_learn.course_tags VALUES (1, 1), (1, 2);
SELECT c.title, t.name FROM lab_learn.course_tags ct
JOIN lab_learn.courses c ON c.course_id = ct.course_id JOIN lab_learn.tags t ON t.tag_id = ct.tag_id
ORDER BY t.name;
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 2
INSERT 0 2
   title    |   name
------------+-----------
 SQL Basics | beginner
 SQL Basics | databases
(2 rows)
```

**4.**
```sql
INSERT INTO lab_learn.course_tags VALUES (99, 1);
```

```
ERROR:  insert or update on table "course_tags" violates foreign key constraint "course_tags_course_id_fkey"
DETAIL:  Key (course_id)=(99) is not present in table "courses".
```

**5.**
```sql
INSERT INTO lab_learn.enrollments VALUES (2, 1, '2025-03-01', 49.00);
```

```
ERROR:  duplicate key value violates unique constraint "enrollments_pkey"
DETAIL:  Key (user_id, course_id)=(2, 1) already exists.
```

The composite primary key `(user_id, course_id)`.

**6.**
```sql
INSERT INTO lab_learn.completions VALUES (4, 1, 1, '2025-02-11');
INSERT INTO lab_learn.completions VALUES (4, 3, 6, '2025-02-11');
```

```
INSERT 0 1
ERROR:  insert or update on table "completions" violates foreign key constraint "completions_user_id_course_id_fkey"
DETAIL:  Key (user_id, course_id)=(4, 3) is not present in table "enrollments".
```

Dev is enrolled in course 1, not course 3 (which he **teaches**): the `(user_id,
course_id)` foreign key rejects the second.

**7.**
```sql
INSERT INTO lab_learn.content_items (kind, title, word_count) VALUES ('article', 'Reading list', 1200);
INSERT INTO lab_learn.content_items (kind, title) VALUES ('article', 'Empty article');
```

```
INSERT 0 1
ERROR:  new row for relation "content_items" violates check constraint "content_items_check2"
DETAIL:  Failing row contains (5, article, Empty article, null, null, null).
```

**8.** (a) snapshot: the price at the sale. (b) **denormalization**: the customer's email
is one fact, now in two places, and should follow changes (or be dropped). (c) snapshot:
legally the invoice must show the address used. (d) **denormalization**: derivable from
`order_items`.

**9.**
```sql
UPDATE lab_learn.course_prices SET valid_to = '2025-04-01' WHERE course_id = 2 AND valid_to IS NULL;
INSERT INTO lab_learn.course_prices VALUES (2, 89.00, '2025-04-01', NULL);
SELECT * FROM lab_learn.course_prices WHERE course_id = 2 ORDER BY valid_from;
```

```
UPDATE 1
INSERT 0 1
 course_id | price | valid_from |  valid_to
-----------+-------+------------+------------
         2 | 99.00 | 2024-09-01 | 2025-04-01
         2 | 89.00 | 2025-04-01 | ␀
(2 rows)
```

**10.**
```sql
SELECT d AS on_date,
       (SELECT price FROM lab_learn.course_prices p
        WHERE p.course_id = 2 AND p.valid_from <= d AND (p.valid_to IS NULL OR d < p.valid_to)) AS price
FROM  (VALUES (DATE '2025-03-15'), (DATE '2025-04-15')) AS v(d);
```

```
  on_date   | price
------------+-------
 2025-03-15 | 99.00
 2025-04-15 | 89.00
(2 rows)
```

**11.**
```sql
CREATE SCHEMA lab_reporting;
CREATE TABLE lab_reporting.daily_signups (day date PRIMARY KEY, signups integer NOT NULL);
INSERT INTO lab_reporting.daily_signups VALUES ('2025-01-01', 3);
SELECT * FROM lab_reporting.daily_signups;
DROP SCHEMA lab_reporting CASCADE;
```

```
NOTICE:  drop cascades to table lab_reporting.daily_signups
CREATE SCHEMA
CREATE TABLE
INSERT 0 1
    day     | signups
------------+---------
 2025-01-01 |       3
(1 row)

DROP SCHEMA
```

**12.**
```sql
SHOW search_path;
SELECT current_schema();
```

```
   search_path
-----------------
 "$user", public
(1 row)

 current_schema
----------------
 public
(1 row)
```

Into `public`, the current schema.

### Section B

**13.**
```sql
SELECT c.title, count(e.user_id) AS enrollments, round(avg(e.price_paid), 2) AS avg_paid,
       (SELECT round(avg(r.rating), 2) FROM lab_learn.reviews r WHERE r.course_id = c.course_id) AS avg_rating
FROM   lab_learn.courses c
LEFT JOIN lab_learn.enrollments e ON e.course_id = c.course_id
GROUP  BY c.course_id, c.title ORDER BY c.course_id;
```

```
       title       | enrollments | avg_paid | avg_rating
-------------------+-------------+----------+------------
 SQL Basics        |           3 |    45.67 |       4.50
 Advanced Postgres |           1 |    99.00 |          ␀
 Python Intro      |           0 |        ␀ |          ␀
(3 rows)
```

The rating is a subquery, not a second join: joining reviews **and** enrollments to courses
would multiply rows (Day 30's fan-out).

**14.**
```sql
SELECT u.full_name, c.title
FROM   lab_learn.enrollments e
JOIN   lab_learn.users u   ON u.user_id = e.user_id
JOIN   lab_learn.courses c ON c.course_id = e.course_id
WHERE  NOT EXISTS (
    SELECT 1 FROM lab_learn.lessons l
    WHERE  l.course_id = e.course_id
      AND  NOT EXISTS (SELECT 1 FROM lab_learn.completions cp
                       WHERE cp.user_id = e.user_id AND cp.lesson_id = l.lesson_id))
ORDER BY u.full_name;
```

```
 full_name |   title
-----------+------------
 Chloe Wu  | SQL Basics
(1 row)
```

**15.**
```sql
CREATE TABLE lab_learn.course_instructors (
    course_id     integer REFERENCES lab_learn.courses ON DELETE CASCADE,
    instructor_id integer REFERENCES lab_learn.instructor_profiles,
    is_lead       boolean NOT NULL DEFAULT false,
    PRIMARY KEY (course_id, instructor_id)
);
INSERT INTO lab_learn.course_instructors SELECT course_id, instructor_id, true FROM lab_learn.courses;
INSERT INTO lab_learn.course_instructors VALUES (1, 4, false);
SELECT * FROM lab_learn.course_instructors ORDER BY course_id, instructor_id;
```

```
CREATE TABLE
INSERT 0 3
INSERT 0 1
 course_id | instructor_id | is_lead
-----------+---------------+---------
         1 |             1 | t
         1 |             4 | f
         2 |             1 | t
         3 |             4 | t
(4 rows)
```

The 1:N `courses.instructor_id` becomes M:N via `course_instructors` (then
`courses.instructor_id` would be dropped, expand–contract style, Day 62). "At most one
lead per course" needs a **partial unique index** on `course_id WHERE is_lead` (Day 79);
"at least one lead" needs a trigger or a deferred check (Days 82, 94). An alternative
that keys alone can enforce: keep `courses.lead_instructor_id NOT NULL` for the lead and
use `course_instructors` for co-instructors only.

**16.**
```sql
CREATE TABLE lab_d_products (product_id integer PRIMARY KEY, review_count integer NOT NULL);
CREATE TABLE lab_d_reviews (review_id integer PRIMARY KEY, product_id integer NOT NULL);
INSERT INTO lab_d_reviews SELECT review_id, product_id FROM reviews;
INSERT INTO lab_d_products
SELECT p.product_id, count(r.review_id) FROM products p LEFT JOIN lab_d_reviews r ON r.product_id = p.product_id
GROUP BY p.product_id;
INSERT INTO lab_d_reviews VALUES (1000, 7);
SELECT d.product_id, d.review_count AS stored, count(r.review_id) AS actual
FROM   lab_d_products d LEFT JOIN lab_d_reviews r ON r.product_id = d.product_id
GROUP  BY d.product_id, d.review_count HAVING d.review_count <> count(r.review_id);
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 36
INSERT 0 25
INSERT 0 1
 product_id | stored | actual
------------+--------+--------
          7 |      3 |      4
(1 row)
```

```sql
UPDATE lab_d_products d SET review_count = t.actual
FROM  (SELECT p.product_id, count(r.review_id) AS actual
       FROM lab_d_products p LEFT JOIN lab_d_reviews r ON r.product_id = p.product_id GROUP BY p.product_id) t
WHERE  t.product_id = d.product_id AND d.review_count <> t.actual
RETURNING d.product_id, d.review_count;
```

```
 product_id | review_count
------------+--------------
          7 |            4
(1 row)

UPDATE 1
```

The `LEFT JOIN` keeps products with zero reviews, whose count is 0 (Day 28).

**17.**
```sql
SELECT course_id, valid_from, price,
       round(100.0 * (price - lag(price) OVER w) / lag(price) OVER w, 1) AS pct_change
FROM   lab_learn.course_prices
WINDOW w AS (PARTITION BY course_id ORDER BY valid_from)
ORDER  BY course_id, valid_from;
```

```
 course_id | valid_from | price | pct_change
-----------+------------+-------+------------
         1 | 2024-06-01 | 59.00 |          ␀
         1 | 2025-01-01 | 49.00 |      -16.9
         1 | 2025-03-01 | 55.00 |       12.2
         2 | 2024-09-01 | 99.00 |          ␀
         2 | 2025-04-01 | 89.00 |      -10.1
(5 rows)
```

**18.** FDs: `user_id, course_id → enrolled_on, price_paid`. The only candidate key is
`(user_id, course_id)` and every FD starts at it: **BCNF**.

**Clean up:**
```sql
DROP SCHEMA lab_learn CASCADE;
DROP TABLE lab_d_lines, lab_d_orders, lab_d_products, lab_d_reviews;
```

```
NOTICE:  drop cascades to 15 other objects
DETAIL:  drop cascades to table lab_learn.users
drop cascades to table lab_learn.instructor_profiles
drop cascades to table lab_learn.courses
drop cascades to table lab_learn.lessons
drop cascades to table lab_learn.enrollments
drop cascades to table lab_learn.completions
drop cascades to table lab_learn.reviews
drop cascades to table lab_learn.content_items
drop cascades to table lab_learn.items_base
drop cascades to table lab_learn.videos
drop cascades to table lab_learn.course_prices
drop cascades to table lab_learn.products
drop cascades to table lab_learn.tags
drop cascades to table lab_learn.course_tags
drop cascades to table lab_learn.course_instructors
DROP SCHEMA
DROP TABLE
```

The `NOTICE` lists everything `CASCADE` removed.

### Section C

**19.** Start {A, C}; A → B adds B; BC → D adds D: **{A, B, C, D}**, so AC is a key.

**20.**
```sql
CREATE TABLE lab_users_c (email text PRIMARY KEY, full_name text NOT NULL);
INSERT INTO lab_users_c VALUES ('ben@learn.test', 'Ben Cole');
INSERT INTO lab_users_c VALUES ('ben@learn.test', 'Benjamin Cole')
ON CONFLICT (email) DO UPDATE SET full_name = EXCLUDED.full_name RETURNING *;
DROP TABLE lab_users_c;
```

```
CREATE TABLE
INSERT 0 1
     email      |   full_name
----------------+---------------
 ben@learn.test | Benjamin Cole
(1 row)

INSERT 0 1
DROP TABLE
```

**21.** `lessons.course_id` was declared `ON DELETE CASCADE` (Day 57), because a lesson is
a weak entity that can't exist without its course, so a course's lessons go with it. But
in this schema, deleting a course that has **enrollments** fails first:
`enrollments.course_id` has no action clause, so the default `NO ACTION` refuses (and
completions would likewise block deleting their lessons). That's deliberate: a course
people paid for shouldn't vanish by accident.

**22.**
```sql
SELECT enrolled_on, price_paid,
       sum(price_paid) OVER (ORDER BY enrolled_on ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM  (VALUES (DATE '2025-01-05', 39.00), (DATE '2025-01-07', 49.00),
              (DATE '2025-02-01', 99.00), (DATE '2025-02-10', 49.00)) AS e(enrolled_on, price_paid)
ORDER BY enrolled_on;
```

```
 enrolled_on | price_paid | running_total
-------------+------------+---------------
 2025-01-05  |      39.00 |         39.00
 2025-01-07  |      49.00 |         88.00
 2025-02-01  |      99.00 |        187.00
 2025-02-10  |      49.00 |        236.00
(4 rows)
```

(The values are `lab_learn.enrollments`' rows, inlined because the schema was dropped in
the clean-up.)

### Section D

**23.** Tables: `hotels(hotel_id)`, `room_types(room_type_id, hotel_id, name, capacity)`,
`rooms(room_id, hotel_id, room_type_id, number, UNIQUE (hotel_id, number))`,
`guests(guest_id, email UNIQUE)`, `bookings(booking_id, room_id, guest_id, check_in,
check_out, CHECK (check_out > check_in))` using a half-open stay `[check_in, check_out)`,
and `room_type_prices(room_type_id, valid_from, valid_to, price)` (Part 4), with the price
charged snapshotted on the booking. "No double booking" means no two bookings of the same
room with overlapping date ranges. No `UNIQUE` constraint can express overlap; it needs an
**exclusion constraint** on `(room_id WITH =, daterange(check_in, check_out) WITH &&)`
(Day 70), or a check-then-insert under a lock (Days 82, 86).

**24.** Against storing it on `customers`: it's derivable (sum of their orders), changes on
every order and refund, so every write path must update it or it drifts, and it widens
the hottest table. Safer: compute it in a query (fast enough with an index on
`orders.customer_id`, Day 74); if that's measured to be too slow, keep it in a separate
`customer_stats` summary table refreshed by a job (or a materialized view, Day 90), with a
reconciliation query and an "as of" timestamp so consumers know how fresh it is.

**25.** Expand–contract (Day 62) for names: (1) create schemas `billing`, `auth`,
`catalog`; (2) move each table with `ALTER TABLE public.billing_invoices SET SCHEMA billing`
plus `RENAME`; existing code still uses the old names, so first give applications a
`search_path` that includes the new schemas, or (better) add compatibility **views** with
the old names in `public` (Day 89); (3) migrate each application to qualified new names;
(4) drop the compatibility views. Move one area at a time with `lock_timeout` set:
`SET SCHEMA` and `RENAME` are catalog-only but need `ACCESS EXCLUSIVE`.

---

## Day 64 Checklist

- [ ] I can turn a requirements paragraph into entities, attributes and relationships with cardinality
- [ ] I can map an ER model to tables, including weak and associative entities and 1:1 extensions
- [ ] I can enforce a cross-table rule with composite foreign keys
- [ ] I can compare single-table, class-table and concrete-table subtype mappings
- [ ] I can tell a snapshot value from a denormalized copy
- [ ] I can build a history table with half-open validity and query a value "as of" a date
- [ ] I denormalize only with a sync mechanism and a reconciliation query
- [ ] I can create, use, move and drop schemas, and I know the `search_path` pitfalls

---

## What's next

**Day 65 — Checkpoint 11 + Mini-project 3.** Phase 7's finale. A timed checkpoint over
`CREATE TABLE`, constraints, keys, DML, upserts, `ALTER TABLE`, normalization and modeling,
then a mini-project: design and build a **ticketing system** schema from requirements,
with every rule enforced by the database, test data, and the queries the product needs.
