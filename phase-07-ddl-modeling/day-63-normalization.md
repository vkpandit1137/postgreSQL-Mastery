# Day 63 — Normalization

> **Phase** 7 · DDL & Data Modeling
> **Level** Intermediate → Advanced (theory)
> **Time** 150–180 minutes
> **Prerequisites** Days 01–62 (especially Day 26: anomalies and keys)
> **New concepts** functional dependencies (FDs) · testing an FD against data (and why data can't prove one) · Armstrong's axioms and derived rules · attribute closure X⁺ · finding candidate keys · prime attributes · 1NF, 2NF, 3NF, BCNF · lossless-join decomposition and its test · dependency preservation · BCNF vs 3NF trade-off · BCNF decomposition and 3NF synthesis · 4NF (multivalued dependencies) and 5NF (join dependencies), awareness · worked normalization of a flat table

---

## Why this matters

On Day 26 you met a flat table where one customer's email was stored on every one of
their orders, and you saw its three **anomalies**: change the email in one row but not
another (update anomaly), unable to record a customer with no orders (insertion anomaly),
delete the last order and lose the customer (deletion anomaly). "Store each fact once" was
the fix, as a slogan.

Today it becomes a **method**. Normalization gives you a precise way to say *which* facts
a table stores (**functional dependencies**), *what* its keys must be (**closure**), and
*whether* it's well designed (**normal forms**), plus algorithms to split a bad table
into good ones **without losing information**. It's the most-asked DBMS theory topic in
interviews (definitions of 2NF/3NF/BCNF, "normalize this table", "find the candidate
keys"), and it's what lets you defend a schema in a design review.

---

## Part 1 — A table with everything in it

Flatten `shopdb`'s order lines into one wide table, the way a spreadsheet would store
them:

```sql
CREATE TABLE lab_flat (
    order_id      integer,
    order_date    date,
    customer_id   integer,
    customer_name text,
    customer_city text,
    product_id    integer,
    product_name  text,
    category_name text,
    quantity      integer,
    unit_price    numeric(10,2)
);
INSERT INTO lab_flat
SELECT o.order_id, o.order_date, c.customer_id, c.first_name || ' ' || c.last_name, c.city,
       p.product_id, p.product_name, k.category_name, oi.quantity, oi.unit_price
FROM   order_items oi
JOIN   orders o     ON o.order_id = oi.order_id
JOIN   customers c  ON c.customer_id = o.customer_id
JOIN   products p   ON p.product_id = oi.product_id
JOIN   categories k ON k.category_id = p.category_id;
SELECT order_id, customer_name, customer_city, product_name, category_name, quantity
FROM   lab_flat WHERE customer_id = 1 ORDER BY order_id, product_id LIMIT 5;
```

```
CREATE TABLE
INSERT 0 105
 order_id | customer_name | customer_city |       product_name        | category_name | quantity
----------+---------------+---------------+---------------------------+---------------+----------
        3 | Anna Muller   | Berlin        | Clean Code                | Programming   |        1
        3 | Anna Muller   | Berlin        | The Pragmatic Programmer  | Programming   |        1
        3 | Anna Muller   | Berlin        | SQL Performance Explained | Programming   |        1
       15 | Anna Muller   | Berlin        | Coffee Maker              | Kitchen       |        1
       15 | Anna Muller   | Berlin        | Chef Knife                | Kitchen       |        2
(5 rows)
```

Customer 1's name and city repeat on every one of their lines:

```sql
SELECT customer_id, count(*) AS rows_storing_the_same_name_and_city
FROM   lab_flat GROUP BY customer_id ORDER BY 2 DESC, customer_id LIMIT 3;
```

```
 customer_id | rows_storing_the_same_name_and_city
-------------+-------------------------------------
           1 |                                  11
           3 |                                  11
          19 |                                  11
(3 rows)
```

Now the update anomaly, live. Anna moves to a new city, and the update reaches only one
of her orders (order 3, which has three lines):

```sql
UPDATE lab_flat SET customer_city = 'Lisbon' WHERE customer_id = 1 AND order_id = 3;
SELECT customer_id, count(DISTINCT customer_city) AS cities FROM lab_flat
WHERE  customer_id = 1 GROUP BY customer_id;
```

```
UPDATE 3
 customer_id | cities
-------------+--------
           1 |      2
(1 row)
```

`UPDATE 3` changed 3 of her 11 rows, and the table now claims two different cities for
one customer. Which is true? The table
can't say. To see why this design invites it, and exactly how to fix it, we need the
vocabulary of functional dependencies.

```sql
UPDATE lab_flat SET customer_city = (SELECT city FROM customers WHERE customer_id = 1)
WHERE  customer_id = 1;
```

```
UPDATE 11
```

---

## Part 2 — Functional dependencies

A **functional dependency** `X → Y` ("X determines Y") says: *any two rows that agree on
the columns X must also agree on the columns Y.* Knowing X, there's exactly one possible Y.

In `lab_flat`, the business rules give:

| FD | Meaning |
|---|---|
| `order_id → order_date, customer_id` | an order has one date and one customer |
| `customer_id → customer_name, customer_city` | a customer has one name and one city |
| `product_id → product_name, category_name` | a product has one name and one category |
| `order_id, product_id → quantity, unit_price` | each line (an order + a product) has one quantity and price |

A **trivial** FD is one where Y is part of X (`order_id, product_id → order_id`); it's
always true and tells you nothing.

### Testing an FD against the data

`X → Y` is violated if some X value appears with **more than one** Y value:

```sql
SELECT customer_id, count(DISTINCT customer_city) AS cities
FROM   lab_flat GROUP BY customer_id HAVING count(DISTINCT customer_city) > 1;
```

```
 customer_id | cities
-------------+--------
(0 rows)
```

No violations: `customer_id → customer_city` holds in the data. Now test a dependency
that is **not** a business rule:

```sql
SELECT product_id, count(DISTINCT unit_price) AS prices
FROM   lab_flat GROUP BY product_id HAVING count(DISTINCT unit_price) > 1;
```

```
 product_id | prices
------------+--------
(0 rows)
```

Also no violations: in this data every product has always sold at one price. Yet
`product_id → unit_price` is **not** an FD, since `unit_price` is the price **at the time
of the order** (Day 4), and the next price change would break it:

```sql
INSERT INTO lab_flat VALUES (61, '2025-08-01', 1, 'Anna Muller', 'Berlin', 7, 'Wireless Mouse', 'Accessories', 1, 24.99);
SELECT product_id, count(DISTINCT unit_price) AS prices
FROM   lab_flat GROUP BY product_id HAVING count(DISTINCT unit_price) > 1;
```

```
INSERT 0 1
 product_id | prices
------------+--------
          7 |      2
(1 row)
```

> **Key principle:** data can **disprove** an FD (one counter-example is enough), but it
> can never **prove** one. FDs come from the **meaning** of the data, i.e. the business
> rules, not from the rows you happen to have. Use the `GROUP BY … HAVING` query to find
> violations in existing data before relying on a rule (for example before a migration).

```sql
DELETE FROM lab_flat WHERE order_id = 61;
```

```
DELETE 1
```

⚠️ Watch out for `NULL`: `GROUP BY` puts all `NULL`s in one group (Day 20), so rows with
an unknown X can look like a violation. Filter them out (`WHERE x IS NOT NULL`) or decide
what `NULL` means for your rule.

---

## Part 3 — Reasoning with FDs: axioms, closure, keys

Given some FDs, others follow. If `order_id → customer_id` and `customer_id →
customer_city`, then surely `order_id → customer_city`. **Armstrong's axioms** are the
three rules that derive **every** implied FD (they're *sound*: they only derive true FDs,
and *complete*: they derive all of them):

| Axiom | Rule |
|---|---|
| **Reflexivity** | if Y ⊆ X, then X → Y (the trivial FDs) |
| **Augmentation** | if X → Y, then XZ → YZ for any Z |
| **Transitivity** | if X → Y and Y → Z, then X → Z |

Useful rules derived from them:

| Rule | Statement |
|---|---|
| **Union** | X → Y and X → Z ⇒ X → YZ |
| **Decomposition** | X → YZ ⇒ X → Y and X → Z |
| **Pseudo-transitivity** | X → Y and WY → Z ⇒ WX → Z |

⚠️ There's no rule splitting the **left** side: `AB → C` does **not** imply `A → C`.
(`order_id, product_id → quantity`, but `order_id` alone doesn't fix the quantity.)

### Attribute closure X⁺

The **closure** of a set of attributes X, written X⁺, is everything X determines. The
algorithm:

1. Start with `result = X`.
2. Repeat: for each FD `A → B`, if all of A is in `result`, add B to `result`.
3. Stop when a full pass adds nothing.

Abbreviate `lab_flat`'s columns: **O** order_id, **D** order_date, **C** customer_id,
**N** customer_name, **Y** customer_city, **P** product_id, **M** product_name,
**K** category_name, **Q** quantity, **U** unit_price. The FDs:

```
O → D C        C → N Y        P → M K        O P → Q U
```

Closure of `{O}`:

| Pass | FD used | result |
|---|---|---|
| start | | O |
| 1 | O → DC | O D C |
| 1 | C → NY | O D C N Y |
| 2 | (nothing new: P is missing, so P → MK and OP → QU can't fire) | O D C N Y |

So `{O}⁺ = {O, D, C, N, Y}`: an order determines its date and customer details, but not
its products. Closure of `{O, P}`: start with O P; `O → DC` adds D C; `C → NY` adds N Y;
`P → MK` adds M K; `OP → QU` adds Q U. That's **all ten** columns.

### Keys from closure

- X is a **superkey** if X⁺ contains **every** attribute (Day 26: unique for every row).
- X is a **candidate key** if it's a superkey and no proper subset of it is one
  (minimal).

`{O, P}` is a superkey. Is it minimal? `{O}⁺` lacks P, and `{P}⁺ = {P, M, K}`, so neither
alone works: **`{O, P}` is a candidate key**. Is it the only one? A shortcut: an attribute
that never appears on the **right** side of any FD can't be derived, so it must be in
**every** key. O and P never appear on a right side; every key contains both; `{O, P}`
is the only candidate key.

A **prime attribute** is one that appears in **some** candidate key. Here: O and P.
Everything else (D C N Y M K Q U) is **non-prime**.

---

## Part 4 — The normal forms

Each form forbids a kind of dependency, and each includes the ones before it:
BCNF ⊂ 3NF ⊂ 2NF ⊂ 1NF.

### 1NF — every value is atomic

A table is in **First Normal Form** if every column holds a single, indivisible value (no
lists or repeating groups such as `phone1, phone2, phone3`) and there are no duplicate
rows. Day 13's "full name in one column, parsed in every query" was a 1NF-flavoured
problem. A row like `order 3 | products: "Mouse, Hub, Cable"` breaks 1NF: you can't
count, join or constrain the products.

"Atomic" depends on **use**: a `date` has a year inside it, but you treat it as one value.
PostgreSQL's JSON and arrays (Days 68–69) store several values in one column on purpose.
That's fine for data you read and write as a whole, and a 1NF violation the moment you
need to query, join or constrain the parts.

`lab_flat` is in 1NF (one product per row, one value per column).

### 2NF — no partial dependencies

**2NF:** in 1NF, and no **non-prime** attribute depends on a **proper subset** of a
candidate key.

It only matters for **composite** keys. `lab_flat`'s key is `{O, P}`, and:

- `O → D C` (and through C, N Y): date and customer depend on **half** the key;
- `P → M K`: product name and category depend on the **other** half.

Both are partial dependencies, so `lab_flat` is **not in 2NF**. The anomaly they cause:
the order date is repeated on every line of the order; the product name on every line
that sold it.

**Fix:** move each partial dependency into its own table, keyed by the part it depends
on.

```
lines(O, P, Q, U)            key {O, P}
orders(O, D, C, N, Y)        key {O}
products(P, M, K)            key {P}
```

Every non-prime attribute now depends on the **whole** key of its table. A table whose
candidate keys are all single columns is automatically in 2NF.

### 3NF — no transitive dependencies

**3NF:** in 2NF, and no non-prime attribute depends **transitively** on a key, i.e.
through another non-key attribute.

The `orders(O, D, C, N, Y)` table above is in 2NF (single-column key) but has
`O → C → N Y`: customer name and city depend on the key **via** `customer_id`. Every order
by the same customer repeats the name and city. Same anomaly as Part 1.

**Fix:** split the transitive part out:

```
orders(O, D, C)              key {O}
customers(C, N, Y)           key {C}
```

The formal definition, which interviewers like because it's precise: a table is in 3NF if
for **every** non-trivial FD `X → A`, **either** X is a superkey **or** A is a prime
attribute.

> **The classic mnemonic**, from William Kent's 1983 paper *A Simple Guide to Five Normal
> Forms*: *"a non-key field must provide a fact about the key, the whole key, and nothing
> but the key."* "The whole key" is 2NF; "nothing but the key" is 3NF.

### BCNF — every determinant is a superkey

**Boyce–Codd Normal Form:** for every non-trivial FD `X → Y`, X is a **superkey**. Same as
3NF but **without** the "or A is prime" escape. The final design is in BCNF:

| Table | Key | Its FDs | BCNF? |
|---|---|---|---|
| `customers(C, N, Y)` | C | C → N Y | ✅ |
| `orders(O, D, C)` | O | O → D C | ✅ |
| `products(P, M, K)` | P | P → M K | ✅ |
| `lines(O, P, Q, U)` | O P | O P → Q U | ✅ |

That's exactly `shopdb`'s design (with category stored by ID in its own table). You've
been querying a normalized schema since Day 3.

### When 3NF and BCNF differ

They differ only when a table has **overlapping candidate keys**. The textbook case:
tutoring sessions where *each tutor teaches exactly one subject*, and *each student has
one tutor per subject*:

```
sessions(student, subject, tutor)
FDs:  tutor → subject          student, subject → tutor
```

Keys: `{student, subject}` (given), and `{student, tutor}`, since `{student, tutor}⁺` adds
subject through `tutor → subject`. Every attribute is prime, so the table is **in 3NF**.
But `tutor → subject` has a determinant (`tutor`) that isn't a superkey, so it's **not
BCNF**, and the anomaly is real: "Kim teaches SQL" is stored once per student Kim tutors.

The BCNF fix is to split on the violating FD:

```
tutors(tutor, subject)        key {tutor}
assignments(student, tutor)   key {student, tutor}
```

That removed the redundancy, but `student, subject → tutor` now spans **two** tables, so
no single-table constraint can enforce it:

```sql
CREATE TABLE lab_tutors (tutor text PRIMARY KEY, subject text NOT NULL);
CREATE TABLE lab_assignments (student text, tutor text REFERENCES lab_tutors, PRIMARY KEY (student, tutor));
INSERT INTO lab_tutors VALUES ('Kim', 'SQL'), ('Lee', 'SQL'), ('Ray', 'Python');
INSERT INTO lab_assignments VALUES ('Ana', 'Kim'), ('Ana', 'Lee'), ('Ana', 'Ray');
SELECT a.student, t.subject, string_agg(a.tutor, ', ' ORDER BY a.tutor) AS tutors
FROM   lab_assignments a JOIN lab_tutors t ON t.tutor = a.tutor
GROUP  BY a.student, t.subject ORDER BY t.subject;
```

```
CREATE TABLE
CREATE TABLE
INSERT 0 3
INSERT 0 3
 student | subject |  tutors
---------+---------+----------
 Ana     | Python  | Ray
 Ana     | SQL     | Kim, Lee
(2 rows)
```

Ana now has **two** SQL tutors, which breaks a business rule that both tables accepted.
This is the trade-off:

- **BCNF**: no redundancy from FDs, but some dependencies may become impossible to
  enforce with keys (they need a trigger or application check, Day 94).
- **3NF**: always achievable while keeping **every** dependency enforceable within a
  table, at the cost of a little redundancy in these overlapping-key cases.

In practice: aim for BCNF, and accept 3NF where BCNF would lose a rule you must enforce.

---

## Part 5 — Decomposing without losing information

Splitting a table is only safe if joining the pieces gives back **exactly** the original
rows: a **lossless-join** (non-additive) decomposition.

### A lossy split

Split the lines into `(order_id, category_name)` and `(product_id, category_name)`, and
join back on category:

```sql
SELECT (SELECT count(*) FROM lab_flat) AS original_rows,
       (SELECT count(*)
        FROM (SELECT DISTINCT order_id, category_name FROM lab_flat) a
        JOIN (SELECT DISTINCT product_id, category_name FROM lab_flat) b
          ON b.category_name = a.category_name) AS rows_after_rejoin;
```

```
 original_rows | rows_after_rejoin
---------------+-------------------
           105 |               252
(1 row)
```

The rejoin pairs **every** order that bought something in a category with **every**
product in that category: 147 rows of fiction ("spurious tuples"). Nothing was deleted,
but information was lost: you can no longer tell which product an order actually bought.

### The test

Splitting R into R1 and R2 is lossless **if and only if** the shared columns
`R1 ∩ R2` are a **superkey of R1 or of R2**, i.e. `(R1 ∩ R2) → R1` or `(R1 ∩ R2) → R2`.

- Lossy split above: the shared column `category_name` determines neither piece.
- `orders(O, D, C)` + `customers(C, N, Y)`: shared C, and `C → N Y`, so C is the key of
  `customers`. **Lossless.**

That's why foreign keys point at primary keys: every normalization step splits on a
determinant, which becomes the key of the new table and a foreign key in the old one.

### Proving it on the data

Build the four normalized tables from `lab_flat` and check that joining them reproduces
it **exactly**, using `EXCEPT` both ways (Day 33):

```sql
CREATE TABLE lab_n_customers (customer_id integer PRIMARY KEY, customer_name text NOT NULL, customer_city text);
CREATE TABLE lab_n_products  (product_id integer PRIMARY KEY, product_name text NOT NULL, category_name text NOT NULL);
CREATE TABLE lab_n_orders    (order_id integer PRIMARY KEY, order_date date NOT NULL,
                              customer_id integer NOT NULL REFERENCES lab_n_customers);
CREATE TABLE lab_n_lines     (order_id integer REFERENCES lab_n_orders, product_id integer REFERENCES lab_n_products,
                              quantity integer NOT NULL, unit_price numeric(10,2) NOT NULL,
                              PRIMARY KEY (order_id, product_id));
INSERT INTO lab_n_customers SELECT DISTINCT customer_id, customer_name, customer_city FROM lab_flat;
INSERT INTO lab_n_products  SELECT DISTINCT product_id, product_name, category_name FROM lab_flat;
INSERT INTO lab_n_orders    SELECT DISTINCT order_id, order_date, customer_id FROM lab_flat;
INSERT INTO lab_n_lines     SELECT order_id, product_id, quantity, unit_price FROM lab_flat;
```

```
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
INSERT 0 20
INSERT 0 22
INSERT 0 60
INSERT 0 105
```

The `PRIMARY KEY`s accepted the `DISTINCT` rows, which proves the FDs held: had any
customer had two cities, `lab_n_customers` would have rejected a duplicate key. Now
rejoin:

```sql
CREATE TABLE lab_rejoined (LIKE lab_flat);
INSERT INTO lab_rejoined
SELECT l.order_id, o.order_date, o.customer_id, c.customer_name, c.customer_city,
       l.product_id, p.product_name, p.category_name, l.quantity, l.unit_price
FROM   lab_n_lines l
JOIN   lab_n_orders o    ON o.order_id = l.order_id
JOIN   lab_n_customers c ON c.customer_id = o.customer_id
JOIN   lab_n_products p  ON p.product_id = l.product_id;
SELECT (SELECT count(*) FROM (SELECT * FROM lab_flat EXCEPT SELECT * FROM lab_rejoined) x) AS missing,
       (SELECT count(*) FROM (SELECT * FROM lab_rejoined EXCEPT SELECT * FROM lab_flat) y) AS spurious;
```

```
CREATE TABLE
INSERT 0 105
 missing | spurious
---------+----------
       0 |        0
(1 row)
```

Zero missing, zero spurious: lossless. (`CREATE TABLE … (LIKE other)` copies another
table's column names, types and `NOT NULL` constraints; a handy shortcut from the
`CREATE TABLE` docs.)

### Dependency preservation

A decomposition **preserves dependencies** if every original FD can be checked inside one
table (or follows from FDs that can be). Here each of the four FDs lives in one table and
is enforced by that table's primary key. The tutoring example lost
`student, subject → tutor`: lossless, but **not** dependency-preserving.

### The two algorithms (for interviews)

- **BCNF decomposition:** while some table has a violating FD `X → Y` (X not a superkey),
  split it into `X ∪ Y` and `R − (Y − X)`. Always **lossless** (the shared X is a key of
  the first piece), but may not preserve dependencies.
- **3NF synthesis:** compute a **minimal cover** of the FDs (single attributes on the
  right, no redundant FDs, no redundant left-side attributes); make one table per
  left-hand side with its right sides; if no table contains a candidate key, add one that
  does; drop tables contained in others. Always **lossless and dependency-preserving**.

---

## Part 6 — Beyond BCNF: 4NF and 5NF (awareness)

FDs aren't the only source of redundancy. An employee has several **skills** and speaks
several **languages**, independently of each other:

```sql
CREATE TABLE lab_emp_facts (employee text, skill text, language text, PRIMARY KEY (employee, skill, language));
INSERT INTO lab_emp_facts VALUES
    ('Aiko', 'SQL', 'English'), ('Aiko', 'SQL', 'Japanese'),
    ('Aiko', 'Python', 'English'), ('Aiko', 'Python', 'Japanese');
INSERT INTO lab_emp_facts VALUES ('Aiko', 'Go', 'English');
SELECT skill, string_agg(language, ', ' ORDER BY language) AS languages
FROM   lab_emp_facts GROUP BY skill ORDER BY skill;
```

```
CREATE TABLE
INSERT 0 4
INSERT 0 1
 skill  |     languages
--------+-------------------
 Go     | English
 Python | English, Japanese
 SQL    | English, Japanese
(3 rows)
```

The table has no non-trivial FDs at all (all three columns form the key), so it's in
BCNF, yet it's redundant: since skills and languages are independent, every skill must be
stored with **every** language. Adding "Aiko knows Go" properly needs **two** rows (Go with
English **and** Go with Japanese); with one, the table now wrongly suggests that Go is
somehow tied to English.

This is a **multivalued dependency** (MVD): `employee ↠ skill` ("employee
multi-determines skill": the set of skills depends only on the employee, independent of
the other columns). **4NF** requires every non-trivial MVD's left side to be a superkey;
the fix is two tables, `(employee, skill)` and `(employee, language)`.

**5NF** (project-join normal form) goes one step further: a table must not be losslessly
splittable into **three or more** pieces unless that follows from its keys (a *join
dependency*). It's rare in practice; know the name and the idea.

| Form | Forbids | Rule of thumb |
|---|---|---|
| 1NF | lists and repeating groups | one value per cell |
| 2NF | non-prime attribute depending on **part** of a key | the whole key |
| 3NF | non-prime attribute depending on a **non-key** | nothing but the key |
| BCNF | **any** determinant that isn't a superkey | every arrow starts at a key |
| 4NF | independent multi-valued facts in one table | one independent list per table |
| 5NF | join dependencies not implied by keys | (rare) |

Normalization isn't the whole story: sometimes you **deliberately** store a derived or
duplicated value (an order total, a reporting table) for speed or history. That's
denormalization, tomorrow.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Deriving FDs from sample data | A rule that held by coincidence breaks later | FDs come from business rules; data only finds violations |
| 2 | Splitting the left side: `AB → C` ⇒ `A → C` | Wrong keys, wrong normal form | Not a valid rule |
| 3 | Thinking 2NF matters for single-column keys | Wasted effort | Single-column-key tables are automatically 2NF |
| 4 | Forgetting the "or A is prime" clause of 3NF | Calling a 3NF table non-3NF | Learn the formal definition |
| 5 | Splitting on a non-key column | Lossy join: spurious rows | Shared columns must be a key of one side |
| 6 | Pushing to BCNF at any cost | A business rule no key can enforce | 3NF where BCNF loses a dependency |
| 7 | "Atomic" taken literally | Splitting dates or treating every array as wrong | Atomic relative to how the data is used |
| 8 | `NULL` in an FD check | All `NULL`s grouped together | Filter or define what `NULL` means |
| 9 | Copying a current value that's really a snapshot | `product → unit_price` assumed | Ask "can this change independently later?" |

---

## Interview angles

- **Junior**: "What is normalization and why do it?" → Organising tables so each fact is
  stored once, which removes update, insertion and deletion anomalies.
- **Mid**: "Define 1NF, 2NF, 3NF." → Atomic values; no partial dependency of a non-prime
  attribute on a candidate key; no transitive dependency (formally: every non-trivial
  `X → A` has X a superkey or A prime). Give the "key, whole key, nothing but the key"
  line.
- **Mid**: "Find the candidate keys of R(A,B,C,D,E) with A→B, B→C, CD→E." → Attributes
  never on a right side (A, D) are in every key; `{A,D}⁺` = all, so `{A,D}` is the only
  candidate key.
- **Senior**: "3NF vs BCNF: when do they differ, and which do you choose?" → Only with
  overlapping candidate keys; BCNF can lose dependency preservation (the tutor example);
  3NF synthesis always preserves dependencies.
- **Senior**: "Is this decomposition lossless?" → Shared attributes must determine one
  side. Prove it on data with `EXCEPT` both ways.

### 🏢 Reported in real interviews

- **Microsoft, Amazon, Oracle, TCS, Infosys** (widely reported, DBMS rounds): "explain
  1NF/2NF/3NF/BCNF with an example" and "normalize this table". Parts 4 and 6.
- **Google** (reported, campus/new-grad DBMS round): "compute the closure and find all
  candidate keys". Part 3.
- **Uber, Netflix** (reported; also on Day 26): "explain normalization using primary and
  foreign keys". Part 5's "split on a determinant" connects the two.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| array | A single value that holds a list, like `{1,2,3}`. | `SELECT array_agg(category_id) FROM categories;` | Day 69 |
| JSON / `jsonb` | A column type holding a whole JSON document (objects, lists) in one value. | `SELECT '{"a": [1, 2]}'::jsonb -> 'a';` | Day 68 |
| trigger | Code the database runs automatically when rows are inserted, updated or deleted; it can enforce rules no key can. | — | Day 94 |

---

## Practice

> **Available:** everything from Days 1–62, plus FDs, closure, keys, normal forms and
> decomposition. Many problems are pen-and-paper; check the SQL ones on `lab_` tables.
>
> **Not available:** triggers, arrays/JSON as storage design, transactions.

### Section A — Drill (new concept only)

1. R(A, B, C, D) with A → B, B → C. Compute `{A}⁺`, `{B}⁺` and `{A, D}⁺`.
2. For the same R, find all candidate keys.
3. R(A, B, C, D, E) with AB → C, C → D, D → E. Find `{A, B}⁺` and the candidate keys. Which
   attributes are prime?
4. R(A, B, C) with A → B, B → A, and AB → C. Find all candidate keys.
5. Using Armstrong's axioms, derive `A → CD` from A → B, B → C, A → D. Name each rule.
6. Is `AB → C` ⇒ `A → C` valid? Give a counter-example with real columns.
7. In `lab_flat`, write the SQL that checks `product_id → category_name`. Any violations?
8. Check `city → customer_id` in `customers`. Is it an FD? Should it be?
9. R(student_id, course_id, student_name, course_title, grade), key (student_id,
   course_id). Which FDs break 2NF?
10. R(emp_id, dept_id, dept_name), key emp_id, with dept_id → dept_name. Which normal form
    is it in, and why not higher?
11. Is R(A, B, C) with key A and FD B → C in 3NF? In BCNF?
12. Splitting R(A, B, C) with A → B into (A, B) and (A, C): lossless? Into (A, B) and
    (B, C)?

### Section B — Combination (with Days 01–62)

13. In `shopdb`, check whether `city → country` holds in `customers` (ignoring `NULL`
    cities). Should the schema rely on it?
14. Prove that `payments` has one row per `(order_id, status)`... or find the
    counter-example. What does the answer tell you about its key?
15. Write a query listing every FD **violation** of `order_id → customer_id` you'd find if
    you joined `orders` to `payments` into a flat table. Why are there none?
16. A `lab_courses(course, teacher, textbook)` table: each course has a set of teachers and
    a set of textbooks, independently. Build it with 2 teachers × 2 books for one course,
    show the redundancy, and decompose it into 4NF. Prove losslessness with `EXCEPT`.
17. Normalize `lab_orders_wide(order_id, order_date, customer_email, customer_name,
    payment_method, amount)` given order_id → everything and customer_email →
    customer_name (one payment per order). Write the `CREATE TABLE`s.
18. Show with `shopdb` that `order_items(order_item_id, order_id, product_id, …)` has two
    candidate keys. Which normal form is it in?

### Section C — Recall (Days 48, 56, 60, 62)

19. (Day 62) Add a nullable column to a lab table, then make it `NOT NULL` with the
    `CHECK`-first trick.
20. (Day 60) Delete duplicate rows from a lab table, keeping the lowest ID.
21. (Day 56) Natural vs surrogate primary key: one advantage of each.
22. (Day 48) The number of days between consecutive orders of customer 1.

### Section D — Challenge

23. R(A, B, C, D, E, F) with A → BC, C → D, BD → E, E → F. Find the candidate key(s), the
    highest normal form, and a BCNF decomposition. Is it dependency-preserving?
24. Explain to a junior engineer why the tutoring schema can't be both BCNF and
    dependency-preserving, and what you'd ship.
25. A spreadsheet tracks `(invoice_no, invoice_date, client, client_vat_no, line_no,
    item, qty, unit_price, vat_rate)` where vat_rate depends on the item's category, and
    the category on the item. List the FDs, find the key, and normalize to BCNF.

---

## Solutions

### Section A

**1.** `{A}⁺`: A → B adds B, B → C adds C: **{A, B, C}**. `{B}⁺` = **{B, C}**.
`{A, D}⁺` = **{A, B, C, D}**.

**2.** A and D never appear on a right side, so both are in every key. `{A, D}⁺` = all
attributes, so **{A, D}** is the only candidate key.

**3.** `{A, B}⁺`: AB → C, C → D, D → E: all five. A and B never appear on a right side, so
**{A, B}** is the only candidate key. Prime: **A, B**.

**4.** `{A}⁺` = {A, B} and then AB → C gives C: all of R. Likewise `{B}⁺` = {B, A, C}.
Candidate keys: **{A}** and **{B}**. (`{A, B}` is a superkey but not minimal.)

**5.** A → B and B → C give **A → C** (transitivity). With A → D, **A → CD** (union, which
itself comes from augmentation + transitivity).

**6.** Invalid. `order_id, product_id → quantity` holds in `order_items`, but
`order_id → quantity` doesn't: an order's lines have different quantities.

**7.**
```sql
SELECT product_id, count(DISTINCT category_name) FROM lab_flat
GROUP BY product_id HAVING count(DISTINCT category_name) > 1;
```

```
 product_id | count
------------+-------
(0 rows)
```

None in the data, and it's a real rule (a product has one category).

**8.**
```sql
SELECT city, count(DISTINCT customer_id) AS customers FROM customers
WHERE city IS NOT NULL
GROUP BY city HAVING count(DISTINCT customer_id) > 1;
```

```
  city  | customers
--------+-----------
 Berlin |         2
(1 row)
```

Berlin has two customers, so `city → customer_id` isn't an FD, and it shouldn't
be: many people live in one city.

**9.** `student_id → student_name` and `course_id → course_title` are partial
dependencies (each on part of the key). Split into `students(student_id, student_name)`,
`courses(course_id, course_title)`, `enrolments(student_id, course_id, grade)`.

**10.** **2NF** (single-column key, so no partial dependencies), not 3NF: `emp_id →
dept_id → dept_name` is transitive. Split out `departments(dept_id, dept_name)`.

**11.** Key A; `B → C` with B not a superkey and C not prime: **not 3NF** (so not BCNF).

**12.** (A, B) + (A, C): shared A, and `A → B` means A is a key of (A, B): **lossless**.
(A, B) + (B, C): shared B, which determines neither B → A nor B → C: **lossy** in
general.

### Section B

**13.**
```sql
SELECT city, count(DISTINCT country) AS countries FROM customers
WHERE city IS NOT NULL GROUP BY city HAVING count(DISTINCT country) > 1;
```

```
 city | countries
------+-----------
(0 rows)
```

No violation in this data, but the schema shouldn't rely on it: city names repeat
across countries (Paris, France and Paris, Texas; London, UK and London, Ontario).
`(city, country)` might be stored as a `cities` table, but `city → country` isn't a rule.

**14.**
```sql
SELECT order_id, status, count(*) FROM payments GROUP BY order_id, status HAVING count(*) > 1;
```

```
 order_id | status | count
----------+--------+-------
(0 rows)
```

No counter-example **in the data** (each order has at most one captured and one refunded
payment). But it isn't guaranteed: nothing stops a second captured payment (a split
payment, a retry). That's why `payments` uses a surrogate key `payment_id` instead of
`(order_id, status)`.

**15.**
```sql
SELECT o.order_id, count(DISTINCT o.customer_id) AS customers
FROM   orders o JOIN payments p ON p.order_id = o.order_id
GROUP  BY o.order_id HAVING count(DISTINCT o.customer_id) > 1;
```

```
 order_id | customers
----------+-----------
(0 rows)
```

None: the flat table's `customer_id` comes from `orders`, where `order_id` is the primary
key. A joined table inherits the FDs of its sources; the redundancy is there (orders with
two payments repeat their customer), but it can't contradict itself.

**16.**
```sql
CREATE TABLE lab_courses (course text, teacher text, textbook text, PRIMARY KEY (course, teacher, textbook));
INSERT INTO lab_courses VALUES
    ('SQL', 'Kim', 'Postgres Guide'), ('SQL', 'Kim', 'SQL Basics'),
    ('SQL', 'Lee', 'Postgres Guide'), ('SQL', 'Lee', 'SQL Basics');
CREATE TABLE lab_course_teachers (course text, teacher text, PRIMARY KEY (course, teacher));
CREATE TABLE lab_course_books (course text, textbook text, PRIMARY KEY (course, textbook));
INSERT INTO lab_course_teachers SELECT DISTINCT course, teacher FROM lab_courses;
INSERT INTO lab_course_books SELECT DISTINCT course, textbook FROM lab_courses;
SELECT (SELECT count(*) FROM (
          SELECT * FROM lab_courses
          EXCEPT
          SELECT t.course, t.teacher, b.textbook FROM lab_course_teachers t JOIN lab_course_books b ON b.course = t.course) x) AS missing,
       (SELECT count(*) FROM (
          SELECT t.course, t.teacher, b.textbook FROM lab_course_teachers t JOIN lab_course_books b ON b.course = t.course
          EXCEPT
          SELECT * FROM lab_courses) y) AS spurious;
```

```
CREATE TABLE
INSERT 0 4
CREATE TABLE
CREATE TABLE
INSERT 0 2
INSERT 0 2
 missing | spurious
---------+----------
       0 |        0
(1 row)
```

4 rows became 2 + 2, and adding a third teacher now costs 1 row instead of 2 (one per
book). Lossless because of the MVD `course ↠ teacher`.

**17.**
```sql
-- norun
CREATE TABLE customers_17 (customer_email text PRIMARY KEY, customer_name text NOT NULL);
CREATE TABLE orders_17 (
    order_id       integer PRIMARY KEY,
    order_date     date NOT NULL,
    customer_email text NOT NULL REFERENCES customers_17,
    payment_method text NOT NULL,
    amount         numeric(10,2) NOT NULL
);
```
`customer_email → customer_name` was transitive (order_id → email → name). With one payment
per order, the payment columns depend directly on order_id and can stay. (A real design
would use a surrogate `customer_id`, Day 56, so an email change doesn't cascade.)

**18.**
```sql
SELECT conname, pg_get_constraintdef(oid) FROM pg_constraint
WHERE conrelid = 'order_items'::regclass AND contype IN ('p', 'u') ORDER BY conname;
```

```
               conname               |     pg_get_constraintdef
-------------------------------------+-------------------------------
 order_items_order_id_product_id_key | UNIQUE (order_id, product_id)
 order_items_pkey                    | PRIMARY KEY (order_item_id)
(2 rows)
```

Candidate keys `{order_item_id}` and `{order_id, product_id}`. Every FD (`order_item_id
→ everything`, `order_id, product_id → everything`) starts at a superkey: **BCNF**.

**Clean up:**
```sql
DROP TABLE lab_flat, lab_tutors, lab_assignments, lab_n_lines, lab_n_orders, lab_n_products,
           lab_n_customers, lab_rejoined, lab_emp_facts, lab_courses, lab_course_teachers,
           lab_course_books;
```

```
DROP TABLE
```

### Section C

**19.**
```sql
CREATE TABLE lab_c19 (id integer PRIMARY KEY);
INSERT INTO lab_c19 VALUES (1), (2);
ALTER TABLE lab_c19 ADD COLUMN tag text;
UPDATE lab_c19 SET tag = 'x';
ALTER TABLE lab_c19 ADD CONSTRAINT lab_c19_tag_nn CHECK (tag IS NOT NULL) NOT VALID;
ALTER TABLE lab_c19 VALIDATE CONSTRAINT lab_c19_tag_nn;
ALTER TABLE lab_c19 ALTER COLUMN tag SET NOT NULL;
ALTER TABLE lab_c19 DROP CONSTRAINT lab_c19_tag_nn;
DROP TABLE lab_c19;
```

```
CREATE TABLE
INSERT 0 2
ALTER TABLE
UPDATE 2
ALTER TABLE
ALTER TABLE
ALTER TABLE
ALTER TABLE
DROP TABLE
```

**20.**
```sql
CREATE TABLE lab_c20 (id integer PRIMARY KEY, email text NOT NULL);
INSERT INTO lab_c20 VALUES (1, 'a@x.test'), (2, 'a@x.test'), (3, 'b@x.test');
DELETE FROM lab_c20 a USING lab_c20 b WHERE a.email = b.email AND a.id > b.id RETURNING a.id;
DROP TABLE lab_c20;
```

```
CREATE TABLE
INSERT 0 3
 id
----
  2
(1 row)

DELETE 1
DROP TABLE
```

**21.** Natural key (e.g. `email`): meaningful, no extra column, prevents duplicates of the
real-world thing directly. Surrogate key (an identity): never changes, compact, and keeps
foreign keys stable when the real-world value changes (Day 56).

**22.**
```sql
SELECT order_id, order_date,
       order_date - lag(order_date) OVER (ORDER BY order_date, order_id) AS days_since_previous
FROM   orders WHERE customer_id = 1 ORDER BY order_date, order_id;
```

```
 order_id | order_date | days_since_previous
----------+------------+---------------------
        3 | 2024-01-19 |                   ␀
       15 | 2024-04-09 |                  81
       27 | 2024-07-01 |                  83
       40 | 2024-10-02 |                  93
       50 | 2024-12-12 |                  71
       59 | 2025-06-19 |                 189
(6 rows)
```

### Section D

**23.** A never appears on a right side, so A is in every key. `{A}⁺`: A → BC gives B C;
C → D gives D; BD → E gives E; E → F gives F: everything. **{A}** is the only candidate
key. Highest normal form: **2NF** (single-column key), not 3NF: `C → D` (C isn't a
superkey, D isn't prime). BCNF decomposition:

- split on C → D: R1(C, D), R2(A, B, C, E, F).
- R2's FDs (projected): A → BCEF, and `B C → E` (from BD → E with C → D) and E → F.
  E → F violates: R3(E, F), R4(A, B, C, E).
- R4: `BC → E` violates (BC isn't a key of R4): R5(B, C, E), R6(A, B, C).

Result: (C, D), (E, F), (B, C, E), (A, B, C), each in BCNF. Losslessness is guaranteed
(every split was on a determinant). Dependency preservation: the tables enforce A → BC,
C → D, E → F and BC → E. Using only those, `{B, D}⁺` = {B, D} (nothing fires, because
BC → E needs C), so the original **BD → E is not preserved**. A 3NF synthesis from the
minimal cover {A → B, A → C, C → D, BD → E, E → F} gives (A, B, C), (C, D), (B, D, E),
(E, F): every FD lives in one table, and (A, B, C) contains the key.

**24.** "Each tutor teaches one subject" (tutor → subject) and "a student has one tutor per
subject" (student, subject → tutor). BCNF demands every determinant be a key, so tutor
must be the key of the table holding `tutor → subject`; but then subject and student are
in different tables and no key can say "one tutor per (student, subject)". Ship the 3NF
table `sessions(student, subject, tutor)` with `PRIMARY KEY (student, subject)` and a
separate `tutors(tutor PRIMARY KEY, subject)` reference plus a foreign key
`(tutor, subject) → tutors(tutor, subject)` (which needs `UNIQUE (tutor, subject)` on
`tutors`). Both rules are then enforced by keys, at the cost of storing subject twice.

**25.** FDs: `invoice_no → invoice_date, client`; `client → client_vat_no`; `invoice_no,
line_no → item, qty, unit_price`; `item → category`; `category → vat_rate`. Key:
`{invoice_no, line_no}`. BCNF:

```
clients(client, client_vat_no)
invoices(invoice_no, invoice_date, client → clients)
categories(category, vat_rate)
items(item, category → categories)
invoice_lines(invoice_no → invoices, line_no, item → items, qty, unit_price)
```

(`category` was hidden in the spreadsheet: finding missing entities is half of
normalization. And if the VAT rate can change, the rate **charged** belongs on the line,
like `unit_price`: tomorrow's topic.)

---

## Day 63 Checklist

- [ ] I can state what `X → Y` means and test it against data with `GROUP BY … HAVING`
- [ ] I know data can disprove an FD but never prove one
- [ ] I can list Armstrong's axioms and the derived rules
- [ ] I can compute an attribute closure and find all candidate keys
- [ ] I can define 1NF, 2NF, 3NF (formally) and BCNF, and spot violations
- [ ] I can test a decomposition for losslessness and prove it with `EXCEPT`
- [ ] I can explain the BCNF vs 3NF dependency-preservation trade-off
- [ ] I can recognise a multivalued dependency and the 4NF fix

---

## What's next

**Day 64 — Data modeling and denormalization.** Normalization tells you how to remove
redundancy; modeling tells you what the entities are in the first place. Tomorrow: from
requirements to an ER model (entities, relationships, cardinality), when and how to
denormalize deliberately, history tables for values that change over time, and
organising a database with schemas.
