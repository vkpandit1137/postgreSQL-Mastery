# Day 42 — Recursive CTEs, Part 1: How They Run

> **Phase** 5 · Subqueries & CTEs
> **Level** Confident Beginner
> **Time** 120–150 minutes (this is a genuinely hard idea, so take it slowly)
> **Prerequisites** Days 01–41
> **New concepts** `WITH RECURSIVE` · the anchor (non-recursive) term and the recursive term · the working table: how PostgreSQL actually evaluates a recursive query · termination: the stop condition, `UNION` vs `UNION ALL`, the parent-`LIMIT` trick and why it isn't a safety net · carrying state in several columns · the column-type rule and its errors · what the recursive term may not contain · `generate_series` in `FROM`: integers, decimals, dates, timestamps, the PostgreSQL 16 time-zone argument · the month-end drift trap · recursion vs `generate_series`

> ⏱ **Before you start:** run `SET timezone = 'UTC';` (Day 15). Two outputs
> today are `timestamptz` values, and they were produced in UTC.

---

## Why this matters

Everything you have written so far has a fixed shape. A query joins three tables,
so it looks three tables deep. But some questions have no fixed depth:

- "Who reports to Sofia, directly **or indirectly**?" — one level, two, five?
- "List every month from the first order to the last."
- "Keep adding 5% a year until the price passes 2500. Which year is that?"

In each case the next row depends on the previous one, and you don't know in
advance how many steps there will be. `WITH RECURSIVE` handles exactly this: a
CTE that refers to **itself**, so the database keeps building rows from the rows
it just built until no new ones appear.

This is one of the ideas that most often trips people up in SQL interviews, so
today goes slowly and focuses on **mechanics**: how the loop really runs, how it
stops, and the errors it throws. Tomorrow (Day 43) you'll point the same
machinery at trees: the category hierarchy and the org chart.

---

## Part 1 — Counting to five

```sql
WITH RECURSIVE t(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM t WHERE n < 5
)
SELECT n FROM t;
```

```
 n
---
 1
 2
 3
 4
 5
(5 rows)
```

**What happened.** The CTE `t` has two halves joined by `UNION ALL`:

1. **`SELECT 1`**: the **anchor** (the docs call it the *non-recursive term*).
   It runs once and seeds the result with one row: `1`.
2. **`SELECT n + 1 FROM t WHERE n < 5`**: the **recursive term**. It reads
   from `t` itself. Each time it runs, it sees **only the rows produced by the
   previous round** and builds new ones from them.

Round by round:

| Round | The recursive term sees | It produces | Result so far |
|---|---|---|---|
| anchor | — | 1 | 1 |
| 1 | 1 | 2 | 1, 2 |
| 2 | 2 | 3 | 1, 2, 3 |
| 3 | 3 | 4 | 1, 2, 3, 4 |
| 4 | 4 | 5 | 1, 2, 3, 4, 5 |
| 5 | 5 | nothing (5 < 5 is false) | stop |

The loop stops when a round produces **no rows**. That's the whole mechanism.

**The syntax:**

```sql
WITH RECURSIVE name(columns) AS (
    anchor query                      -- runs once
    UNION ALL
    recursive query that uses name   -- runs until it returns nothing
)
SELECT … FROM name;
```

### The keyword matters

Leave out `RECURSIVE` and PostgreSQL treats `t` inside its own definition as an
unknown table:

```sql
WITH t(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM t WHERE n < 5
)
SELECT n FROM t;
```

```
ERROR:  relation "t" does not exist
```

That's the same rule as Day 41's forward-reference error: a plain CTE can't see
itself. `RECURSIVE` lifts it.

💡 `RECURSIVE` belongs to the whole `WITH` list, written once after `WITH`. A
`WITH RECURSIVE` list may contain ordinary CTEs too; only the ones that refer to
themselves are evaluated as loops.

---

## Part 2 — What the database really does: the working table

"Recursive" is a slightly misleading name. The PostgreSQL documentation says it
plainly: *"While `RECURSIVE` allows queries to be specified recursively,
internally such queries are evaluated iteratively."* It's a loop, and the loop
has two scratch areas.

The documented algorithm (section 7.8.2), in plain words:

1. Run the **anchor**. Put its rows in the result **and** in a temporary
   **working table**.
2. While the working table is not empty:
   1. Run the **recursive term**, with the self-reference reading **only the
      working table**. Put the new rows in the result and in an
      **intermediate table**.
   2. Replace the working table with the intermediate table; empty the
      intermediate table.

The key point is in step 2.1: each round sees **only the previous round's rows**,
not everything produced so far. Here's a test that proves it: two seed rows, each
doubled three times.

```sql
WITH RECURSIVE t(n, step) AS (
    VALUES (1, 0), (10, 0)
    UNION ALL
    SELECT n * 2, step + 1 FROM t WHERE step < 3
)
SELECT step, n FROM t ORDER BY step, n;
```

```
 step | n
------+----
    0 |  1
    0 | 10
    1 |  2
    1 | 20
    2 |  4
    2 | 40
    3 |  8
    3 | 80
(8 rows)
```

Two rows per step, every step. If each round read the **whole** result so far,
round 1 would double 2 rows, round 2 would double 4, round 3 would double 8, and
the counts would explode: 2, 2, 4, 8. They don't. Each round works on just the
two rows the previous round made.

🎯 **Why it's designed this way.** Re-reading everything each round would redo
old work and produce duplicates. Feeding each round only the *new* rows (the
"delta") is called **semi-naive evaluation**, the standard technique for
evaluating recursive queries in databases and in Datalog (a logic-based query
language built around recursion). You now know how it works.

### A working table that shrinks

The working table doesn't have to stay the same size. Expanding every order line
into one row **per unit** (a line with quantity 3 becomes three rows):

```sql
WITH RECURSIVE units(unit_price, unit_no, quantity) AS (
    SELECT unit_price, 1, quantity FROM order_items
    UNION ALL
    SELECT unit_price, unit_no + 1, quantity FROM units WHERE unit_no < quantity
)
SELECT unit_no AS iteration, count(*) AS rows_added FROM units GROUP BY 1 ORDER BY 1;
```

```
 iteration | rows_added
-----------+------------
         1 |        105
         2 |         17
         3 |          1
(3 rows)
```

The anchor adds all 105 lines. Round 1 keeps only the 17 lines whose quantity is
at least 2. Round 2 keeps the single line with quantity 3. Round 3 finds nothing
and the loop ends. That's 123 rows in total, which is exactly `sum(quantity)`.

---

## Part 3 — Making sure it stops

A recursive CTE stops only when a round returns **zero rows**. Forget the
condition and it never does.

```sql
WITH RECURSIVE t(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM t          -- no WHERE: every round produces a row
)
SELECT count(*) FROM t;
```

This runs until something breaks. ⚠️ Don't wait: press **Ctrl+C** in `psql`. You'll
see:

```
ERROR:  canceling statement due to user request
```

PostgreSQL has **no built-in recursion limit** (other databases do; see
Interview angles). If you left it alone, `n` would eventually pass the largest
`integer` and the query would die with `integer out of range`. That takes a very
long time, though, and uses memory the whole way.

### Four ways a recursive query ends

**1. A stop condition in the recursive term** (the normal way):

```sql
SELECT n + 1 FROM t WHERE n < 5
```

Every recursive CTE you write should have one. Usually it's a counter
(`WHERE depth < 10`), a boundary (`WHERE d < DATE '2024-12-01'`) or "no more
matching rows in the joined table" (tomorrow's trees).

**2. `UNION` instead of `UNION ALL`.** With `UNION`, the documented algorithm
discards any row that *"duplicate[s] any previous result row"*. If the recursion
starts repeating itself, the repeats are thrown away, the working table empties
and the loop stops:

```sql
WITH RECURSIVE t(n) AS (
    SELECT 1
    UNION
    SELECT n % 3 + 1 FROM t
)
SELECT n FROM t;
```

```
 n
---
 1
 2
 3
(3 rows)
```

1 → 2 → 3 → 1. That final 1 is a duplicate, so it's discarded and the loop ends.
With `UNION ALL`, the same query would cycle forever. Tomorrow this becomes cycle
detection in graphs. Note that `UNION` only stops a loop when **whole rows**
repeat; add a step counter column and no row ever repeats.

**3. A `LIMIT` on the outer query.** The documentation offers this as a testing
trick:

```sql
WITH RECURSIVE t(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM t
)
SELECT n FROM t LIMIT 5;
```

```
 n
---
 1
 2
 3
 4
 5
(5 rows)
```

It works because PostgreSQL *"evaluates only as many rows of a `WITH` query as are
actually fetched by the parent query"*. But the same paragraph warns: *"Using this
trick in production is not recommended, because other systems might work
differently. Also, it usually won't work if you make the outer query sort the
recursive query's results or join them to some other table."* Add an `ORDER BY n`
to the query above and it runs forever. **Use it for exploration only.**

**4. A timeout, as a safety net.** A session setting can cancel any statement that
runs too long:

```sql
SET statement_timeout = '1s';
WITH RECURSIVE t(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM t
)
SELECT count(*) FROM t;
```

```
ERROR:  canceling statement due to statement timeout
```

```sql
RESET statement_timeout;
```

This is protection, not logic. Your query should still have a stop condition.

---

## Part 4 — The rules the recursive term must follow

### Rule 1: the anchor fixes each column's type

This is the error almost everyone hits. Halve 100 until it drops below 1:

```sql
WITH RECURSIVE h(n) AS (
    SELECT 100
    UNION ALL
    SELECT n / 2.0 FROM h WHERE n >= 1
)
SELECT n FROM h;
```

```
ERROR:  recursive query "h" column 1 has type integer in non-recursive term but type numeric overall
```

The anchor's `100` is an `integer`. The recursive term produces `numeric`
(`n / 2.0`). A recursive CTE's column must have **one** type throughout, and the
anchor decides it. Fix it by giving the anchor the type you'll need:

```sql
WITH RECURSIVE h(n) AS (
    SELECT 100::numeric
    UNION ALL
    SELECT n / 2 FROM h WHERE n >= 1
)
SELECT n FROM h;
```

```
           n
------------------------
                    100
    50.0000000000000000
    25.0000000000000000
    12.5000000000000000
     6.2500000000000000
     3.1250000000000000
     1.5625000000000000
 0.78125000000000000000
(8 rows)
```

(Leave everything as `integer` and you get Day 14's integer division instead:
100, 50, 25, 12, 6, 3, 1, 0. No error, but wrong for this question.)

It's even sneakier with **table columns**. `products.price` is
`numeric(10,2)`, but `round(price * 1.05, 2)` returns plain `numeric`:

```sql
WITH RECURSIVE growth(year, price) AS (
    SELECT 2025, price FROM products WHERE product_id = 1
    UNION ALL
    SELECT year + 1, round(price * 1.05, 2) FROM growth WHERE price < 2500
)
SELECT year, price FROM growth;
```

```
ERROR:  recursive query "growth" column 2 has type numeric(10,2) in non-recursive term but type numeric overall
```

The same happens with `varchar(20)` versus the `text` that `||` produces. The fix
is the same: cast the anchor (`price::numeric`).

```sql
WITH RECURSIVE growth(year, price) AS (
    SELECT 2025, price::numeric FROM products WHERE product_id = 1
    UNION ALL
    SELECT year + 1, round(price * 1.05, 2) FROM growth WHERE price < 2500
)
SELECT year, price FROM growth;
```

```
 year |  price
------+---------
 2025 | 1899.00
 2026 | 1993.95
 2027 | 2093.65
 2028 | 2198.33
 2029 | 2308.25
 2030 | 2423.66
 2031 | 2544.84
(7 rows)
```

### Rule 2: the self-reference is restricted

All of these are real PostgreSQL 16 errors. Each one is **checked when the query
is parsed**, before any row is read.

| You wrote | Error |
|---|---|
| `t` inside the anchor | `recursive reference to query "t" must not appear within its non-recursive term` |
| `t` twice in the recursive term (`FROM t a, t b`) | `recursive reference to query "t" must not appear more than once` |
| `t` on the NULL-extended side of an outer join (`orders LEFT JOIN t`) | `recursive reference to query "t" must not appear within an outer join` |
| `t` inside a subquery (`WHERE x IN (SELECT n FROM t)`) | `recursive reference to query "t" must not appear within a subquery` |
| an aggregate in the recursive term (`SELECT max(n) + 1 FROM t`) | `aggregate functions are not allowed in a recursive query's recursive term` |
| `ORDER BY` on the whole CTE body | `ORDER BY in a recursive query is not implemented` |
| no `UNION` / `UNION ALL` at all | `recursive query "t" does not have the form non-recursive-term UNION [ALL] recursive-term` |

Try two of them now:

```sql
WITH RECURSIVE t(n) AS (
    SELECT 1
    UNION ALL
    SELECT max(n) + 1 FROM t WHERE n < 5
)
SELECT n FROM t;
```

```
ERROR:  aggregate functions are not allowed in a recursive query's recursive term
```

```sql
WITH RECURSIVE t(n) AS (
    SELECT 1
    UNION ALL
    SELECT a.n + b.n FROM t a, t b WHERE a.n < 5
)
SELECT n FROM t;
```

```
ERROR:  recursive reference to query "t" must not appear more than once
```

**Why these rules?** Each round must be computable from the working table alone,
row by row. An aggregate over `t` or a second reference to `t` would need "all
of `t` so far", which the working table doesn't hold. The SQL standard calls this
**linear recursion**: the self-reference appears once. Put aggregates and sorting
in the **outer** query, where the finished result is available.

💡 **PostgreSQL is more permissive than you might expect.** `t LEFT JOIN orders`
(the self-reference on the preserved side) is allowed, and so are a parenthesised
`ORDER BY` or `LIMIT` inside the recursive term. SQL Server forbids outer joins,
`TOP`, `GROUP BY` and `DISTINCT` in the recursive member entirely. Write portable
recursion: keep the recursive term a plain `SELECT … FROM t JOIN … WHERE …`.

---

## Part 5 — Carrying state from one row to the next

A recursive CTE can carry **several columns** forward. That's how "the next
value depends on the previous one" gets expressed.

**Fibonacci**: each number is the sum of the two before it, so carry both:

```sql
WITH RECURSIVE fib(i, a, b) AS (
    SELECT 1, 0::numeric, 1::numeric
    UNION ALL
    SELECT i + 1, b, a + b FROM fib WHERE i < 10
)
SELECT i, a AS fib FROM fib;
```

```
 i  | fib
----+-----
  1 |   0
  2 |   1
  3 |   1
  4 |   2
  5 |   3
  6 |   5
  7 |   8
  8 |  13
  9 |  21
 10 |  34
(10 rows)
```

**Dates**: one row per day of a week:

```sql
WITH RECURSIVE days(d) AS (
    SELECT DATE '2024-03-01'
    UNION ALL
    SELECT d + 1 FROM days WHERE d < DATE '2024-03-07'
)
SELECT d, to_char(d, 'Dy') AS weekday FROM days;
```

```
     d      | weekday
------------+---------
 2024-03-01 | Fri
 2024-03-02 | Sat
 2024-03-03 | Sun
 2024-03-04 | Mon
 2024-03-05 | Tue
 2024-03-06 | Wed
 2024-03-07 | Thu
(7 rows)
```

(`date + integer` adds days: Day 16.) Month by month works the same way:
`(m + interval '1 month')::date`.

**Text**: reverse a string one character at a time. `rest` is what's left to
process, `acc` is what's been built so far:

```sql
WITH RECURSIVE r(rest, acc) AS (
    SELECT 'shopdb'::text, ''::text
    UNION ALL
    SELECT substring(rest FROM 2), left(rest, 1) || acc
    FROM r WHERE rest <> ''
)
SELECT rest, acc FROM r;
```

```
  rest  |  acc
--------+--------
 shopdb |
 hopdb  | s
 opdb   | hs
 pdb    | ohs
 db     | pohs
 b      | dpohs
        | bdpohs
(7 rows)
```

That "rest + accumulator" pattern is how you process anything piece by piece in
SQL. (PostgreSQL has a built-in `reverse()` too. The point is the pattern.)

### Using table data: which order IDs have no payment?

The anchor and the stop condition can come from real tables. Generate every ID
from 1 up to the highest order ID, then keep the ones with no payment:

```sql
WITH RECURSIVE ids(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM ids WHERE n < (SELECT max(order_id) FROM orders)
)
SELECT n AS order_id
FROM   ids
WHERE  NOT EXISTS (SELECT 1 FROM payments p WHERE p.order_id = ids.n);
```

```
 order_id
----------
        4
       14
       35
       58
       59
       60
(6 rows)
```

The unpaid orders from Day 29, found by generating the full range of IDs and
anti-joining. The scalar subquery in `WHERE` is fine: it doesn't mention `ids`.

---

## Part 6 — `generate_series` in `FROM`

You met `generate_series` on Day 2, in the `SELECT` list. It's a
**set-returning function**: it returns many rows, so it can stand in `FROM` like
a table, and it's usually what you want instead of a counting CTE.

```sql
SELECT n, n * n AS square FROM generate_series(1, 5) AS g(n);
```

```
 n | square
---+--------
 1 |      1
 2 |      4
 3 |      9
 4 |     16
 5 |     25
(5 rows)
```

`AS g(n)` names the "table" and its column, exactly like Day 39's
`AS t(a, b)`. Without it, the column is called `generate_series`.

### The documented forms (PostgreSQL 16)

```
generate_series ( start integer, stop integer [, step integer ] )
generate_series ( start bigint,  stop bigint  [, step bigint ] )
generate_series ( start numeric, stop numeric [, step numeric ] )
generate_series ( start timestamp, stop timestamp, step interval )
generate_series ( start timestamptz, stop timestamptz, step interval [, timezone text ] )
```

Edge cases, straight from the docs and verified:

```sql
SELECT * FROM generate_series(10, 1, -3);   -- 10, 7, 4, 1
SELECT * FROM generate_series(5, 1);        -- 0 rows: start > stop with a positive step
SELECT * FROM generate_series(0, 1, 0.25);  -- 0, 0.25, 0.50, 0.75, 1.00
SELECT * FROM generate_series(1, 5, 0);
```

```
ERROR:  step size cannot equal zero
```

Any `NULL` argument gives zero rows (not an error).

### Dates: the result is a `timestamptz`

There's no `date` version. Pass dates and PostgreSQL uses the `timestamptz` one:

```sql
SELECT * FROM generate_series(DATE '2024-03-01', DATE '2024-03-03', interval '1 day');
```

```
    generate_series
------------------------
 2024-03-01 00:00:00+00
 2024-03-02 00:00:00+00
 2024-03-03 00:00:00+00
(3 rows)
```

(That's `+00` because your session is in UTC; see the note at the top.) Cast back
to `date` for calendar work:

```sql
SELECT g::date AS month_start
FROM   generate_series(DATE '2024-01-01', DATE '2024-12-01', interval '1 month') AS g;
```

→ 12 rows, 2024-01-01 to 2024-12-01. Count things over a calendar:

```sql
SELECT count(*) AS mondays_2024
FROM   generate_series(DATE '2024-01-01', DATE '2024-12-31', interval '1 day') AS g
WHERE  EXTRACT(isodow FROM g) = 1;
```

```
 mondays_2024
--------------
           53
(1 row)
```

### ⚠️ The month-end drift trap

Step monthly from 31 January:

```sql
SELECT g::date FROM generate_series(DATE '2024-01-31', DATE '2024-06-30', interval '1 month') AS g;
```

```
     g
------------
 2024-01-31
 2024-02-29
 2024-03-29
 2024-04-29
 2024-05-29
 2024-06-29
(6 rows)
```

Each step adds one month **to the previous value**. 31 January + 1 month is
29 February (there's no 31st), and from then on every date is the 29th. A billing
system built this way charges customers on the wrong day forever after February.
To fix it, count months from the **fixed start** instead:

```sql
SELECT (DATE '2024-01-31' + n * interval '1 month')::date AS d
FROM   generate_series(0, 5) AS g(n);
```

```
     d
------------
 2024-01-31
 2024-02-29
 2024-03-31
 2024-04-30
 2024-05-31
 2024-06-30
(6 rows)
```

### 🐘 New in PostgreSQL 16: stepping in a named time zone

A day isn't always 24 hours. On 10 March 2024 New York moved its clocks forward.
Step "one day" from New York midnight in a UTC session:

```sql
SELECT g AS utc, g AT TIME ZONE 'America/New_York' AS new_york
FROM generate_series(TIMESTAMPTZ '2024-03-09 00:00 America/New_York',
                     TIMESTAMPTZ '2024-03-12 00:00 America/New_York',
                     interval '1 day') AS g;
```

```
          utc           |      new_york
------------------------+---------------------
 2024-03-09 05:00:00+00 | 2024-03-09 00:00:00
 2024-03-10 05:00:00+00 | 2024-03-10 00:00:00
 2024-03-11 05:00:00+00 | 2024-03-11 01:00:00
(3 rows)
```

The days were counted in UTC, so after the clock change New York sees 01:00, and
the last day is missing. PostgreSQL 16 added a fourth argument, the time zone to
do the arithmetic in:

```sql
SELECT g AS utc, g AT TIME ZONE 'America/New_York' AS new_york
FROM generate_series(TIMESTAMPTZ '2024-03-09 00:00 America/New_York',
                     TIMESTAMPTZ '2024-03-12 00:00 America/New_York',
                     interval '1 day', 'America/New_York') AS g;
```

```
          utc           |      new_york
------------------------+---------------------
 2024-03-09 05:00:00+00 | 2024-03-09 00:00:00
 2024-03-10 05:00:00+00 | 2024-03-10 00:00:00
 2024-03-11 04:00:00+00 | 2024-03-11 00:00:00
 2024-03-12 04:00:00+00 | 2024-03-12 00:00:00
(4 rows)
```

Midnight stays midnight in New York. The release notes list it as new in 16,
alongside `date_add()` and `date_subtract()`. On 15 or earlier the fourth argument
doesn't exist.

### Recursion or `generate_series`?

Both produce a million rows. On the machine used to write this file, with
`\timing` on:

```sql
SELECT count(*) FROM generate_series(1, 1000000);
WITH RECURSIVE t(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 1000000)
SELECT count(*) FROM t;
```

→ about 90–135 ms for `generate_series`, about 235 ms for the recursive CTE. Your
numbers will differ, but the ratio won't be far off.

| Use | When |
|---|---|
| `generate_series` | the sequence is regular: every integer, every day, every month |
| `WITH RECURSIVE` | the next row depends on the previous one (compounding with rounding, Fibonacci, string processing), or you're walking data (tomorrow's trees and graphs) |

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Forgot `RECURSIVE` | `relation "t" does not exist` | `WITH RECURSIVE` |
| 2 | No stop condition | Runs until cancelled or overflow | A `WHERE` in the recursive term; test with a parent `LIMIT` |
| 3 | Relying on a parent `LIMIT` in production | Breaks as soon as you sort or join the result | A real stop condition |
| 4 | Anchor type ≠ recursive type (`integer` vs `numeric`, `numeric(10,2)` vs `numeric`, `varchar(n)` vs `text`) | `… has type X in non-recursive term but type Y overall` | Cast the anchor |
| 5 | Integer overflow in a growing sequence (factorials, powers) | `integer out of range` | Anchor as `numeric` or `bigint` |
| 6 | Aggregate, second self-reference or subquery on `t` in the recursive term | Parse-time error | Move that logic to the outer query |
| 7 | Expecting each round to see all previous rows | Wrong mental model, wrong answers | Each round sees only the previous round's rows |
| 8 | `UNION` expected to stop a loop that has a counter column | Rows never repeat, so the loop never stops | A depth limit; tomorrow's cycle detection |
| 9 | `generate_series` over dates returns `timestamptz` | Times and offsets appear in output; comparisons to `date` columns shift with the time zone | Cast: `g::date` |
| 10 | Monthly steps from the 29th–31st | Dates drift to the 28th/29th forever | `start + n * interval '1 month'` |
| 11 | Day steps across a daylight-saving change | Local times drift by an hour | Step in the right zone (PG16's fourth argument) |

---

## Interview angles

- **Junior**: "What is a recursive CTE?" → A CTE that refers to itself: an
  anchor query seeds rows, and a recursive query builds new rows from the
  previous ones until it returns none.
- **Junior**: "Generate the numbers 1 to 100 in SQL." → `generate_series(1, 100)`
  in PostgreSQL; a recursive CTE for portability.
- **Mid**: "How does a recursive CTE terminate?" → When a round produces no
  rows. Explain the stop condition, `UNION` discarding repeats, and why a
  parent `LIMIT` isn't a real guard.
- **Mid**: "Why this error: `column 1 has type integer in non-recursive term but
  type numeric overall`?" → The anchor fixes the column type; cast it.
- **Senior**: "Walk me through how PostgreSQL evaluates `WITH RECURSIVE`." →
  Working table and intermediate table; each iteration sees only the previous
  iteration's rows (semi-naive evaluation). It's iteration, not recursion, so
  there's no call stack and no stack overflow.
- **Senior**: "How do different engines protect against runaway recursion?" →
  MySQL 8.0+ stops at `cte_max_recursion_depth` (default 1000). SQL Server
  stops at `MAXRECURSION` (default 100; `OPTION (MAXRECURSION 0)` removes
  it) and writes recursive CTEs **without** the `RECURSIVE` keyword. Oracle
  has recursive `WITH` since 11g Release 2 (also without `RECURSIVE`) plus its
  older, proprietary `CONNECT BY`. PostgreSQL has **no** depth limit: you
  guard with the query's own condition, and `statement_timeout` as a net.
- **Senior (DBMS theory)**: "Why did SQL need recursion at all?" → Relational
  algebra can't express **transitive closure** ("everyone reachable from X,
  at any depth"). Aho and Ullman proved this in 1979: such queries need a
  *least fixed point*, which σ, π, ⋈, ∪, − can't compute in a fixed number of
  steps. SQL:1999 added recursive queries to fill the gap. The working-table
  loop *is* the fixed-point computation: repeat until nothing new appears.

### 🏢 Reported in real interviews

- **Amazon** (widely reported; LeetCode 1613, "Find the Missing IDs"): given a
  table of customer IDs, list the IDs missing between 1 and the maximum. The
  standard answer generates the range with a recursive CTE and anti-joins.
  On `shopdb`: Part 5's unpaid-order query, and Section B problem 17.
- **Google** (DataLemur, "Median Google Search Frequency"): a summary table
  says how many users made *n* searches; find the median searches per user.
  You must **expand** each bucket into one row per user before taking the
  median. That's Part 2's unit expansion, recast as problem 19: the median
  price **per unit sold**, not per order line.
- **LeetCode 1767** ("Find the Subtasks That Did Not Execute", Hard; no
  company publicly confirmed): each task has *n* subtasks; list the ones not
  executed. Expand counts into rows, then anti-join. Problem 18 practises the
  expansion.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| `statement_timeout` | A setting that cancels any statement running longer than the given time. It can be set per session, per role or server-wide. | `SHOW statement_timeout;` → `0` (no limit). Day 42, Part 3 sets it to 1 s to stop a runaway query, then resets it. | Day 98 |

---

## Practice

> **Available:** everything from Days 1–41, plus `WITH RECURSIVE` and
> `generate_series` in `FROM`.
>
> **Not available:** walking trees and graphs (tomorrow), the `SEARCH` and
> `CYCLE` clauses, `LATERAL`, window functions.
>
> Run `SET timezone = 'UTC';` first.

### Section A — Drill (new concept only)

1. The numbers 1 to 10, recursively.
2. The even numbers 2 to 20: recursively, then with `generate_series`.
3. A countdown from 10 to 1, recursively.
4. Powers of 2, from 2⁰ to 2¹⁰, with the exponent in its own column.
5. Every date of the week starting Monday 1 April 2024, with the full weekday
   name, recursively. (`to_char(d, 'FMDay')` gives the name without padding.)
6. The same seven dates with `generate_series`, as `date` values.
7. Factorials 1! to 10!. Then change your anchor so it computes to 15! with
   `integer` columns. What happens, and at which *n*?
8. The Fibonacci numbers below 100.
9. Run Part 1's query without `RECURSIVE`, and read the error.
10. Halve 100 until the value falls below 1, anchoring with a plain `100`.
    Read the error, fix it, then compare with all-integer arithmetic.
11. Write a recursive CTE that multiplies by 3 **with no stop condition**, and
    fetch just the first 3 rows safely. Why is this not acceptable in
    production code?
12. `SELECT 1 UNION SELECT n % 4 + 1 FROM t`: how many rows, and why does it
    stop? What happens with `UNION ALL` (fetch 10 rows to find out)?
13. `generate_series(0, 100, 25)`. And how many rows does
    `generate_series(1, 2, 0.25)` return?
14. The first day of each quarter of 2024, labelled `Q1`…`Q4`.
15. How many weekend days (Saturday or Sunday) were there in 2024?

### Section B — Combination (with Days 01–41)

16. 🏢 Order IDs between 1 and the highest `order_id` that have **no payment**:
    recursively, then with `generate_series`.
17. 🏢 Customer IDs between 1 and the highest `customer_id` who have **never
    ordered**. Then: are any customer IDs *missing* from `customers` itself?
18. Expand every order line with `quantity > 1` into one row per unit. How many
    rows, from how many lines? Then show order 19's units.
19. 🏢 The median `unit_price` **per unit sold** (expand by quantity), compared
    with the median `unit_price` per order line. Why do they differ?
20. `Laptop Pro 14`'s price grows 5% a year from 2025, rounded to cents each
    year. In which year does it first exceed 2500?
21. For every month of 2024: the month (`YYYY-MM`), its last day, and its number
    of days.
22. Weekdays (Monday–Friday) in March 2024 on which **no** order was placed.
23. A price ladder for the Phones category (4): each product at 0%, 10%, 20% and
    30% off, one row per product per discount.
24. Starting from 27, apply the Collatz rule (halve if even, else 3n + 1) until
    you reach 1. How many steps, and what's the largest value reached?
25. Reverse `'PostgreSQL'` recursively, and check it against `reverse()`.
26. A savings plan: start at 0; each month add 1% interest, then deposit 500
    (round to cents). In which month does the balance first reach 5000?
27. In one `WITH RECURSIVE` list: a recursive CTE of quarter starts from Q1 2024
    to Q2 2025, and an ordinary CTE of orders per quarter. Show the quarters with
    more than 10 orders.

### Section C — Recall (Days 27, 35, 39, 41)

28. (Day 41) Average goods value per order by shipping country, top 3. Use a
    CTE for the order totals.
29. (Day 39) The distribution of reviews per product: how many products have 1
    review, 2 reviews, and so on?
30. (Day 35) Each payment method's share of the **captured** amount.
31. (Day 27) Orders 1–6 with the customer's and the salesperson's first names.
    How many rows, and why not 6?

### Section D — Challenge

32. Time `generate_series(1, 1000000)` against the recursive equivalent with
    `\timing on`, twice each. Explain the difference from what each one does
    per row.
33. A subscription started on 31 January 2024 and bills monthly. Generate the 12
    billing dates for 2024 the naive way and the correct way, and explain the
    difference.
34. Without running it, predict the output of Part 2's doubling query if the
    anchor were `VALUES (1, 0), (10, 0), (100, 0)`. How many rows per step, and
    in total? Then run it.
35. A colleague says "recursive CTEs are dangerous because deep recursion blows
    the stack". Using the documented algorithm, explain why that's not true in
    PostgreSQL, and what the real risk is.

---

## Solutions

### Section A

**1.**
```sql
WITH RECURSIVE t(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 10)
SELECT n FROM t;
```
→ 10 rows. The stop condition checks the *previous* value: when `n` is 10, `10 < 10`
is false and the round produces nothing.

**2.**
```sql
WITH RECURSIVE t(n) AS (SELECT 2 UNION ALL SELECT n + 2 FROM t WHERE n < 20)
SELECT n FROM t;

SELECT n FROM generate_series(2, 20, 2) AS g(n);
```
→ 10 rows each: 2, 4, … 20.

**3.**
```sql
WITH RECURSIVE t(n) AS (SELECT 10 UNION ALL SELECT n - 1 FROM t WHERE n > 1)
SELECT n FROM t;
```
→ 10 down to 1.

**4.**
```sql
WITH RECURSIVE p(e, v) AS (SELECT 0, 1 UNION ALL SELECT e + 1, v * 2 FROM p WHERE e < 10)
SELECT e AS exponent, v AS value FROM p;
```
→ 11 rows, ending `10 | 1024`. Two columns of state: the counter drives the stop
condition, the value is the answer.

**5.**
```sql
WITH RECURSIVE days(d) AS (
    SELECT DATE '2024-04-01'
    UNION ALL
    SELECT d + 1 FROM days WHERE d < DATE '2024-04-07'
)
SELECT d, to_char(d, 'FMDay') AS weekday FROM days;
```
→ 7 rows, Monday to Sunday.

**6.**
```sql
SELECT g::date AS d, to_char(g, 'FMDay') AS weekday
FROM   generate_series(DATE '2024-04-01', DATE '2024-04-07', interval '1 day') AS g;
```
→ the same 7 rows. Without `::date` you'd see `2024-04-01 00:00:00+00`.

**7.**
```sql
WITH RECURSIVE f(n, fact) AS (
    SELECT 1, 1::numeric
    UNION ALL
    SELECT n + 1, fact * (n + 1) FROM f WHERE n < 10
)
SELECT n, fact FROM f;
```
→ ends `10 | 3628800`. With `SELECT 1, 1` (both `integer`) and `WHERE n < 15`:
```
ERROR:  integer out of range
```
13! = 6,227,020,800 is larger than the biggest `integer` (2,147,483,647), so the
failure comes at *n* = 13. Nothing is returned, not even the rows that fitted: the
statement fails as a whole.

**8.**
```sql
WITH RECURSIVE fib(a, b) AS (
    SELECT 0, 1
    UNION ALL
    SELECT b, a + b FROM fib WHERE b < 100
)
SELECT a FROM fib;
```
→ 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89 (12 rows). The stop test is on `b`, the
*next* number, so 89 is the last value of `a`.

**9.** `ERROR:  relation "t" does not exist`.

**10.** With `SELECT 100` as the anchor:
```
ERROR:  recursive query "h" column 1 has type integer in non-recursive term but type numeric overall
```
Fixed:
```sql
WITH RECURSIVE h(n) AS (SELECT 100::numeric UNION ALL SELECT n / 2 FROM h WHERE n >= 1)
SELECT n FROM h;
```
→ 8 rows ending `0.78125…`. All-integer (`SELECT 100 … n / 2`) gives 100, 50, 25,
12, 6, 3, 1, 0: integer division truncates, so 25 / 2 = 12.

**11.**
```sql
WITH RECURSIVE t(n) AS (SELECT 1 UNION ALL SELECT n * 3 FROM t)
SELECT n FROM t LIMIT 3;
```
→ 1, 3, 9. It only works because PostgreSQL stops evaluating the CTE when the
outer query has enough rows. Sort or join the result and the whole CTE is needed,
so it never finishes. Other databases may not stop early at all. Production code
needs a stop condition inside the recursion.

**12.**
```sql
WITH RECURSIVE t(n) AS (SELECT 1 UNION SELECT n % 4 + 1 FROM t)
SELECT n FROM t;
```
→ 1, 2, 3, 4. The next value would be 1 again, a duplicate of an earlier result
row, so `UNION` discards it. The working table is empty and the loop ends. With
`UNION ALL … LIMIT 10`: 1, 2, 3, 4, 1, 2, 3, 4, 1, 2. It cycles forever.

**13.** `generate_series(0, 100, 25)` → 0, 25, 50, 75, 100. `generate_series(1, 2,
0.25)` → 5 rows (1, 1.25, 1.50, 1.75, 2.00): the stop value is included when a step
lands on it exactly.

**14.**
```sql
SELECT g::date AS quarter_start, 'Q' || EXTRACT(quarter FROM g) AS quarter
FROM   generate_series(DATE '2024-01-01', DATE '2024-12-31', interval '3 months') AS g;
```
```
 quarter_start | quarter
---------------+---------
 2024-01-01    | Q1
 2024-04-01    | Q2
 2024-07-01    | Q3
 2024-10-01    | Q4
(4 rows)
```

**15.**
```sql
SELECT count(*) AS weekend_days
FROM   generate_series(DATE '2024-01-01', DATE '2024-12-31', interval '1 day') AS g
WHERE  EXTRACT(isodow FROM g) IN (6, 7);
```
→ 104. (ISO day of week: Monday = 1 … Sunday = 7, Day 15.)

### Section B

**16.**
```sql
WITH RECURSIVE ids(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM ids WHERE n < (SELECT max(order_id) FROM orders)
)
SELECT n AS unpaid_order_id
FROM   ids
WHERE  NOT EXISTS (SELECT 1 FROM payments p WHERE p.order_id = ids.n);

SELECT n AS unpaid_order_id
FROM   generate_series(1, (SELECT max(order_id) FROM orders)) AS g(n)
WHERE  NOT EXISTS (SELECT 1 FROM payments p WHERE p.order_id = g.n);
```
→ both: 4, 14, 35, 58, 59, 60. In an interview, mention that PostgreSQL has
`generate_series`, then show the recursive version for portability.

**17.**
```sql
SELECT n AS customer_id
FROM   generate_series(1, (SELECT max(customer_id) FROM customers)) AS g(n)
WHERE  NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = g.n);
```
→ 13, 18, 22, 23. The same query against `customers` itself returns **0 rows**: the
IDs 1–24 are all present. (In real systems gaps are normal, because a failed insert
still uses up an identity value. Day 54 shows why.)

**18.**
```sql
WITH RECURSIVE units(order_item_id, order_id, product_id, unit_no, quantity) AS (
    SELECT order_item_id, order_id, product_id, 1, quantity
    FROM   order_items
    WHERE  quantity > 1
    UNION ALL
    SELECT order_item_id, order_id, product_id, unit_no + 1, quantity
    FROM   units
    WHERE  unit_no < quantity
)
SELECT count(*) AS unit_rows, count(DISTINCT order_item_id) AS lines FROM units;
```
→ `35 | 17`: 16 lines of quantity 2 and one of quantity 3 (16 × 2 + 3 = 35). For
order 19, change the anchor's `WHERE` to `order_id = 19`:
```
 order_item_id | product_id | unit_no
---------------+------------+---------
            36 |          7 |       1
            36 |          7 |       2
            36 |          7 |       3
            37 |         10 |       1
            37 |         10 |       2
(5 rows)
```

**19.**
```sql
WITH RECURSIVE units(unit_price, unit_no, quantity) AS (
    SELECT unit_price, 1, quantity FROM order_items
    UNION ALL
    SELECT unit_price, unit_no + 1, quantity FROM units WHERE unit_no < quantity
)
SELECT count(*) AS units_sold,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY unit_price) AS median_unit_price
FROM   units;
```
```
 units_sold | median_unit_price
------------+-------------------
        123 |                89
(1 row)
```
Per order line (`SELECT count(*), percentile_cont(0.5) WITHIN GROUP (ORDER BY
unit_price) FROM order_items;`) → `105 | 89.99`. Expanding gives each line
as many votes as it has units, so cheap items bought in pairs pull the median down.
That's the Google question's whole point: the median of a summary table
(value + count) isn't the median of the value column.

**20.**
```sql
WITH RECURSIVE growth(year, price) AS (
    SELECT 2025, price::numeric FROM products WHERE product_name = 'Laptop Pro 14'
    UNION ALL
    SELECT year + 1, round(price * 1.05, 2) FROM growth WHERE price <= 2500
)
SELECT year, price FROM growth ORDER BY year DESC LIMIT 1;
```
→ `2031 | 2544.84`. Without `::numeric` you hit the `numeric(10,2)` vs `numeric`
error from Part 4. Rounding each year is why this needs recursion: each value
depends on the previous *rounded* one.

**21.**
```sql
SELECT to_char(g, 'YYYY-MM') AS month,
       (g + interval '1 month' - interval '1 day')::date AS last_day,
       EXTRACT(day FROM g + interval '1 month' - interval '1 day') AS days
FROM   generate_series(DATE '2024-01-01', DATE '2024-12-01', interval '1 month') AS g;
```
→ 12 rows; February has 29 days (2024 is a leap year). Stepping from the **1st**
is safe: the drift trap only affects days 29–31.

**22.**
```sql
SELECT g::date AS no_order_day, to_char(g, 'Dy') AS weekday
FROM   generate_series(DATE '2024-03-01', DATE '2024-03-31', interval '1 day') AS g
WHERE  NOT EXISTS (SELECT 1 FROM orders o WHERE o.order_date = g::date)
  AND  EXTRACT(isodow FROM g) < 6
ORDER  BY 1;
```
→ 16 weekdays: 4, 6, 7, 8, 11, 13, 14, 15, 19, 20, 21, 22, 25, 26, 28, 29 March
(26 days in total, weekends included). `g::date` matters: comparing a
`timestamptz` to the `date` column would work in UTC but shift in other time
zones.

**23.**
```sql
SELECT p.product_name, d.pct AS discount_pct, round(p.price * (100 - d.pct) / 100, 2) AS price
FROM   products p
CROSS JOIN generate_series(0, 30, 10) AS d(pct)
WHERE  p.category_id = 4
ORDER  BY p.product_name, d.pct;
```
→ 12 rows (3 phones × 4 discounts), e.g. Smartphone X 999.00, 899.10, 799.20,
699.30. A generated series is just a table: Day 32's `CROSS JOIN` applies.

**24.**
```sql
WITH RECURSIVE c(step, n) AS (
    SELECT 0, 27
    UNION ALL
    SELECT step + 1, CASE WHEN n % 2 = 0 THEN n / 2 ELSE 3 * n + 1 END
    FROM   c
    WHERE  n <> 1
)
SELECT max(step) AS steps, max(n) AS peak FROM c;
```
→ `111 | 9232`. The aggregates are in the **outer** query, where they're allowed.

**25.**
```sql
WITH RECURSIVE r(rest, acc) AS (
    SELECT 'PostgreSQL'::text, ''::text
    UNION ALL
    SELECT substring(rest FROM 2), left(rest, 1) || acc FROM r WHERE rest <> ''
)
SELECT acc AS reversed, reverse('PostgreSQL') AS builtin FROM r WHERE rest = '';
```
→ `LQSergtsoP | LQSergtsoP`. The last row is the one where nothing is left to
process.

**26.**
```sql
WITH RECURSIVE s(month, balance) AS (
    SELECT 0, 0::numeric
    UNION ALL
    SELECT month + 1, round(balance * 1.01 + 500, 2) FROM s WHERE balance < 5000
)
SELECT month, balance FROM s ORDER BY month DESC LIMIT 2;
```
```
 month | balance
-------+---------
    10 | 5231.11
     9 | 4684.27
(2 rows)
```
→ month 10. The `ORDER BY … LIMIT` is in the outer query, so it's safe: the
recursion has its own stop condition and finishes first.

**27.**
```sql
WITH RECURSIVE quarters(q_start) AS (
    SELECT DATE '2024-01-01'
    UNION ALL
    SELECT (q_start + interval '3 months')::date FROM quarters WHERE q_start < DATE '2025-04-01'
),
per_quarter AS (
    SELECT date_trunc('quarter', order_date)::date AS q_start, count(*) AS orders
    FROM   orders
    GROUP  BY 1
)
SELECT q.q_start, pq.orders
FROM   quarters q
JOIN   per_quarter pq ON pq.q_start = q.q_start
WHERE  pq.orders > 10
ORDER  BY 1;
```
→ the four 2024 quarters, 13 orders each. (2025's quarters have 2, 5 and 1.)
`RECURSIVE` is written once and `per_quarter` is an ordinary CTE in the same list.
The `::date` after `date_trunc` matters: on a `date`, `date_trunc` returns
`timestamptz` (Day 15), which wouldn't match reliably.

### Section C

**28.**
```sql
WITH og AS (
    SELECT order_id, sum(quantity * unit_price * (1 - discount_pct)) AS goods
    FROM   order_items GROUP BY order_id
)
SELECT o.shipping_country, count(*) AS orders, round(avg(og.goods), 2) AS avg_goods
FROM   orders o JOIN og ON og.order_id = o.order_id
GROUP  BY o.shipping_country
ORDER  BY avg_goods DESC
LIMIT  3;
```
```
 shipping_country | orders | avg_goods
------------------+--------+-----------
 UAE              |      3 |   1618.03
 China            |      2 |   1119.00
 Ireland          |      4 |    903.10
(3 rows)
```

**29.**
```sql
SELECT n_reviews, count(*) AS products
FROM   (SELECT product_id, count(*) AS n_reviews FROM reviews GROUP BY product_id) AS t
GROUP  BY n_reviews
ORDER  BY n_reviews;
```
→ 1: 3, 2: 10, 3: 3, 4: 1. That's 17 reviewed products. Products with no reviews
don't appear at all; to include a "0" bucket, start from `products` with a left
join.

**30.**
```sql
SELECT method,
       round(sum(amount), 2) AS captured,
       round(100 * sum(amount) / (SELECT sum(amount) FROM payments WHERE status = 'captured'), 1) AS pct
FROM   payments
WHERE  status = 'captured'
GROUP  BY method
ORDER  BY captured DESC;
```
→ card 75.4%, bank_transfer 12.6%, paypal 8.6%, cash_on_delivery 2.6%, gift_card
0.8%. The total's filter must match the parts' filter (Day 35).

**31.**
```sql
SELECT o.order_id, c.first_name AS customer, e.first_name AS employee
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
JOIN   employees e ON e.employee_id = o.employee_id
WHERE  o.order_id <= 6
ORDER  BY o.order_id;
```
→ 5 rows (1, 2, 3, 4, 6). Order 5 was self-service (`employee_id` is `NULL`), so the
inner join drops it. Use `LEFT JOIN employees` to keep it (Day 28).

### Section D

**32.** `generate_series` is a single function producing values in a tight loop.
The recursive CTE runs a full query step per row: it reads the working table,
evaluates the `WHERE`, writes the new row to the intermediate table, and swaps the
tables. The machinery per row is heavier, so it's roughly 2× slower here. That's
why the rule is to use `generate_series` for regular sequences.

**33.**
```sql
SELECT g::date AS billing_date
FROM   generate_series(DATE '2024-01-31', DATE '2024-12-31', interval '1 month') AS g;

SELECT (DATE '2024-01-31' + n * interval '1 month')::date AS billing_date
FROM   generate_series(0, 11) AS g(n);
```
The naive version gives 31 Jan, then the 29th of every month from February to
December. The correct version gives 31 Jan, 29 Feb, 31 Mar, 30 Apr, 31 May, … 31 Dec.
Each date is computed from the **fixed start**, so February's clipping doesn't
carry forward.

**34.** Three rows per step (each seed doubles independently), steps 0–3, so 12 rows
in total: 1/2/4/8, 10/20/40/80, 100/200/400/800. The working table holds three rows
every round; it never accumulates.

**35.** PostgreSQL evaluates `WITH RECURSIVE` **iteratively** (the docs'
words): a loop over a working table, not nested function calls, so there's no
call stack to overflow. The real risks are a missing or wrong stop condition
(the loop never ends), and the result growing huge (a join in the recursive term
that multiplies rows each round), which uses memory and temp disk. Guard with a
proper stop condition, a depth column, and `statement_timeout`.

---

## Day 42 Checklist

- [ ] I can write a recursive CTE with an anchor, `UNION ALL`, and a recursive term
- [ ] **I can explain the working table: each round sees only the previous round's rows**
- [ ] I always write a stop condition, and I know why a parent `LIMIT` isn't one
- [ ] I know how `UNION` stops loops whose rows repeat, and when it doesn't
- [ ] I fix "type X in non-recursive term but type Y overall" by casting the anchor
- [ ] I know what the recursive term can't contain, and where aggregates go instead
- [ ] I can carry several columns of state (Fibonacci, balances, strings)
- [ ] I can use `generate_series` in `FROM` for integers, dates and months, and cast to `date`
- [ ] I know the month-end drift trap and the `start + n * interval` fix
- [ ] I can explain the PostgreSQL 16 time-zone argument
- [ ] I can say how PostgreSQL, MySQL and SQL Server each guard against runaway recursion

---

## What's next

**Day 43 — Recursive CTEs, part 2.** Today's loop, pointed at data that really is
recursive: the category tree (Electronics → Computers → Laptops), the employee
org chart (Sofia at the top), paths like `Electronics > Computers > Laptops`,
depth, cycles and how to detect them (including the `CYCLE` and `SEARCH`
clauses from PostgreSQL 14), and gap filling: reports where months with no orders
appear as zero.
