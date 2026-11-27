# Day 33 — Set Operations: `UNION`, `INTERSECT`, `EXCEPT`

> **Phase** 4 · Joins & Set Operations
> **Level** Confident Beginner
> **Time** 90–120 minutes
> **Prerequisites** Days 01–32
> **New concepts** `UNION ALL` · `UNION` (with de-duplication) · `INTERSECT` · `EXCEPT` · `INTERSECT ALL` / `EXCEPT ALL` (multiset semantics) · union compatibility (column count and types) · output column names come from the first query · `ORDER BY` / `LIMIT` apply to the whole result · parenthesised branches · precedence (`INTERSECT` binds tighter) · set operations treat `NULL`s as equal · emulating `FULL JOIN` · literal "type" columns, total rows, unpivoting, timelines

---

## Why this matters

A join puts two tables **side by side** — it adds columns. A set operation puts
two query results **on top of each other** — it adds (or removes) rows.

That solves a different family of problems: "every person in the company,
customers *and* employees, in one list"; "countries where we have customers
**and** suppliers"; "customers who ordered in 2024 but **not** in 2025"; "one
timeline of a customer's signups, orders and reviews, in date order".

It also gives you a third way to write Day 29's anti-join — `EXCEPT` — and the
standard workaround for MySQL's missing `FULL OUTER JOIN`. Google and Netflix
have both asked candidates to explain `EXCEPT` directly.

---

## Part 1 — `UNION ALL`: stack two results

```sql
SELECT first_name, last_name, 'customer' AS kind FROM customers
UNION ALL
SELECT first_name, last_name, 'employee'         FROM employees
ORDER  BY last_name, first_name
LIMIT  6;
```

```
 first_name | last_name |   kind
------------+-----------+----------
 Fatima     | Al-Sayed  | customer
 Tom        | Becker    | employee
 Tom        | Becker    | customer
 Olivia     | Brown     | customer
 Emily      | Carter    | customer
 Marie      | Dubois    | customer
(6 rows)
```

**What happened.** PostgreSQL ran two independent queries and returned the rows
of the first followed by the rows of the second: 24 + 12 = **36 rows** in total
(the `LIMIT` shows the first 6). `UNION ALL` does nothing else — no matching, no
de-duplication.

Two things make it useful:

- **The literal column.** `'customer' AS kind` and `'employee'` label where each
  row came from. Without it, the two Tom Beckers would be indistinguishable.
- **One `ORDER BY` for everything** — it sorts the combined result, not either
  half.

> **The rules** (the documentation calls queries that satisfy them *union
> compatible*):
> 1. Both queries return the **same number of columns**.
> 2. Corresponding columns have **compatible types**.
> 3. Columns are matched by **position**, not by name.

---

## Part 2 — `UNION`: stack and de-duplicate

Which countries do we deal with at all — customers or suppliers?

```sql
SELECT country FROM customers
UNION
SELECT country FROM suppliers
ORDER  BY country;
```

→ **21 rows**: Brazil … USA, including Poland and Taiwan (suppliers only).

With `UNION ALL` the same query returns **30** rows — 24 customer countries + 6
supplier countries, Germany appearing five times. `UNION` (without `ALL`)
removes duplicate **rows from the combined result** — including duplicates
*within* one branch. It's `UNION ALL` followed by `DISTINCT`.

| | `UNION ALL` | `UNION` |
|---|---|---|
| Keeps duplicates | yes | no |
| Extra work | none | sort or hash the whole result to find duplicates |
| Row count | exactly n₁ + n₂ | anywhere from 1 to n₁ + n₂ |

> **Rule: write `UNION ALL` unless you specifically need duplicates removed.**
> `UNION` costs a de-duplication pass over the entire result — expensive on large
> results — and it can silently remove rows you meant to keep (two genuine
> orders with identical values). When the branches can't overlap (because of a
> literal `kind` column, say), `UNION` just wastes time.

🎯 **Interview** — "What's the difference between `UNION` and `UNION ALL`, and
which is faster?" is one of the most frequently asked SQL questions. The answer
is the table above.

---

## Part 3 — `INTERSECT`: rows in both

Countries where we have customers **and** a supplier:

```sql
SELECT country FROM customers
INTERSECT
SELECT country FROM suppliers
ORDER  BY 1;
```

```
 country
---------
 China
 Germany
 India
 Sweden
(4 rows)
```

First names shared by a customer and an employee:

```sql
SELECT first_name FROM customers
INTERSECT
SELECT first_name FROM employees
ORDER  BY 1;
```

→ Fatima, Grace, Sofia, Tom.

Compare Day 29, where the same country question needed a `FULL JOIN` with
`WHERE c.customer_id IS NOT NULL AND s.supplier_id IS NOT NULL` and a
`DISTINCT`. `INTERSECT` says it directly. Like `UNION`, plain `INTERSECT`
returns each distinct row once.

---

## Part 4 — `EXCEPT`: rows in the first but not the second

Customers who have never ordered — for the third time, in a third way:

```sql
SELECT customer_id FROM customers
EXCEPT
SELECT customer_id FROM orders
ORDER  BY 1;
```

```
 customer_id
-------------
          13
          18
          22
          23
(4 rows)
```

`EXCEPT` is the relational-algebra **difference** (A − B, Day 26): every distinct
row of the first result that doesn't appear in the second.

### Direction matters

`A EXCEPT B` is not `B EXCEPT A`:

```sql
SELECT customer_id FROM orders
EXCEPT
SELECT customer_id FROM customers;              -- 0 rows
```

"Customers on orders who aren't in `customers`" — none, as the foreign key
guarantees.

### Getting more than the key

`EXCEPT` compares **whole rows**. To get names, make both sides produce the same
columns:

```sql
SELECT c.customer_id, c.first_name, c.last_name
FROM   customers c
EXCEPT
SELECT c.customer_id, c.first_name, c.last_name
FROM   customers c
JOIN   orders o ON o.customer_id = c.customer_id
ORDER  BY 1;
```

```
 customer_id | first_name | last_name
-------------+------------+-----------
          13 | Daniel     | Kim
          18 | Nina       | Petrova
          22 | Hannah     | Schmidt
          23 | Arjun      | Mehta
(4 rows)
```

"All customers" minus "customers who appear with an order". It works, but notice
the second branch had to join and produce names just to be compared. When you
need several columns, the Day 29 anti-join (`LEFT JOIN … IS NULL`) or Day 38's
`NOT EXISTS` is usually clearer and cheaper; `EXCEPT` shines when you're
comparing **the same columns** from two sources.

💡 **Reconciliation.** `EXCEPT` is the everyday tool for "what's in the source
table that didn't arrive in the copy?" — run `source EXCEPT copy` and
`copy EXCEPT source`, and any row in either output is a discrepancy.

---

## Part 5 — `INTERSECT ALL` and `EXCEPT ALL`: counting duplicates

With `ALL`, duplicates are **counted** rather than removed:

- `INTERSECT ALL`: a row appearing *m* times on the left and *n* times on the
  right appears **min(*m*, *n*)** times.
- `EXCEPT ALL`: it appears **max(*m* − *n*, 0)** times.

```sql
SELECT country FROM customers
EXCEPT ALL
SELECT country FROM suppliers;
```

→ **20 rows**. Germany: 4 customer rows − 1 supplier row = **3** Germanys remain;
India 2 − 1 = 1; China and Sweden 1 − 1 = 0; every other customer country keeps
all its rows. 24 − 4 = 20.

Plain `EXCEPT` on the same data returns 15 distinct countries — it answers
"which countries?", not "how many rows are left over?". Use `ALL` variants when
the multiplicity itself is the data: reconciling inventory counts, matching
transactions one-for-one, finding *how many* copies of a row are extra.

---

## Part 6 — The rules, and their error messages

### Same number of columns

```sql
SELECT first_name, last_name FROM customers
UNION
SELECT first_name FROM employees;
```

```
ERROR:  each UNION query must have the same number of columns
```

### Compatible types

```sql
SELECT customer_id FROM customers
UNION
SELECT email FROM employees;
```

```
ERROR:  UNION types integer and text cannot be matched
```

Types that *can* be combined are resolved to a common type (the documentation's
type-resolution rules for `UNION`, Section 10.5): an `integer` and a `numeric`
combine as `numeric`:

```sql
SELECT price FROM products WHERE product_id = 1
UNION ALL
SELECT stock_quantity FROM products WHERE product_id = 1;
```

```
  price
---------
 1899.00
      12
(2 rows)
```

### Column names come from the first query

```sql
SELECT first_name AS name FROM customers WHERE customer_id = 1
UNION ALL
SELECT last_name AS surname FROM employees WHERE employee_id = 1;
```

```
   name
-----------
 Anna
 Lindqvist
(2 rows)
```

The second query's alias is ignored. Put your aliases on the **first** branch.

### `ORDER BY` sorts the whole result — by output column

```sql
SELECT first_name FROM customers
UNION
SELECT first_name FROM employees
ORDER  BY length(first_name);
```

```
ERROR:  invalid UNION/INTERSECT/EXCEPT ORDER BY clause
```

After a set operation, `ORDER BY` can only use output column **names or
positions**, not arbitrary expressions. (To sort by an expression, add it as an
output column, or wrap the whole thing in a subquery — Day 39.) `ORDER BY 1` or
`ORDER BY first_name` works.

### `LIMIT` per branch needs parentheses

"The two dearest products and the two cheapest" — each branch needs its own
`ORDER BY … LIMIT`. Without parentheses, `ORDER BY` and `LIMIT` apply to the
combined result. With them:

```sql
(SELECT product_name, price FROM products ORDER BY price DESC LIMIT 2)
UNION ALL
(SELECT product_name, price FROM products ORDER BY price      LIMIT 2);
```

```
       product_name        |  price
---------------------------+---------
 Laptop Pro 14             | 1899.00
 Laptop Air 13             | 1099.00
 Wireless Mouse            |   29.99
 SQL Performance Explained |   34.95
(4 rows)
```

### Precedence: `INTERSECT` binds tighter

The documentation: *`INTERSECT` binds more tightly than `UNION` and `EXCEPT`*;
`UNION` and `EXCEPT` associate left to right. So `A UNION B INTERSECT C` means
`A UNION (B INTERSECT C)`:

```sql
SELECT country FROM suppliers WHERE country = 'Taiwan'
UNION
SELECT country FROM suppliers
INTERSECT
SELECT country FROM customers
ORDER  BY 1;
```

→ **5 rows**: China, Germany, India, Sweden, Taiwan. The `INTERSECT` ran first
(supplier countries that also have customers — 4), and Taiwan was then unioned
on.

```sql
(SELECT country FROM suppliers WHERE country = 'Taiwan'
 UNION
 SELECT country FROM suppliers)
INTERSECT
SELECT country FROM customers
ORDER  BY 1;
```

→ **4 rows**: Taiwan has no customers, so the intersection removes it.

Mixing `UNION` with `UNION ALL` is order-sensitive too: `SELECT 1 UNION ALL
SELECT 1 UNION SELECT 1` returns **one** row (the final `UNION` de-duplicates
everything to its left); `SELECT 1 UNION SELECT 1 UNION ALL SELECT 1` returns
**two**. **Always parenthesise mixed set operations.**

---

## Part 7 — Set operations treat `NULL` as equal

Joins never match `NULL = NULL` (Day 29). Set operations do:

```sql
SELECT city FROM customers WHERE customer_id IN (7, 18)
INTERSECT
SELECT city FROM customers WHERE customer_id = 18;
```

```
 city
------
 ␀
(1 row)
```

Both customers have a `NULL` city, and `INTERSECT` found them "equal". A join on
the same columns (`a.city = b.city`) returns nothing. Set operations — like
`DISTINCT` and `GROUP BY` (Day 5's footnote) — compare rows with "is not
distinct from" semantics.

This produces a genuinely surprising `EXCEPT`:

```sql
SELECT employee_id FROM orders
EXCEPT
SELECT employee_id FROM employees;
```

```
 employee_id
-------------
           ␀
(1 row)
```

"Salespeople on orders who aren't employees" — and the answer is `NULL`: the
self-service orders' missing `employee_id` has no equal on the employees side.
An anti-join would ignore those rows; `EXCEPT` reports them. Neither is wrong —
but you must know which behaviour you're getting.

🎯 **Interview** — "How do `UNION`/`INTERSECT`/`EXCEPT` treat `NULL`s compared
with a join?" → Set operations treat `NULL`s as equal (like `DISTINCT` and
`GROUP BY`); joins, `WHERE` and `IN` use `=`, where `NULL` matches nothing.

---

## Part 8 — Patterns

### Emulating `FULL OUTER JOIN` (the MySQL workaround)

MySQL has no `FULL JOIN` (Day 29). The standard emulation: a left join, plus the
right-only rows of a right join.

```sql
SELECT c.first_name, c.country AS cc, s.supplier_name, s.country AS sc
FROM   customers c
LEFT JOIN suppliers s ON s.country = c.country
UNION ALL
SELECT c.first_name, c.country, s.supplier_name, s.country
FROM   customers c
RIGHT JOIN suppliers s ON s.country = c.country
WHERE  c.customer_id IS NULL
ORDER  BY 2 NULLS LAST, 4;
```

→ 26 rows — identical to Day 29's `FULL JOIN`. The `WHERE c.customer_id IS NULL`
keeps only the rows the left join couldn't produce, so `UNION ALL` is safe.

⚠️ You'll often see this written as `LEFT JOIN … UNION … RIGHT JOIN` (without the
filter, relying on `UNION` to remove the overlap). That's wrong in general: if
the real result contains two *identical* rows (two customers with the same name
in the same country, say), `UNION` collapses them into one. Filter and use
`UNION ALL`.

### A totals row

```sql
SELECT department, count(*) FROM employees GROUP BY department
UNION ALL
SELECT NULL, count(*) FROM employees
ORDER  BY 1 NULLS LAST;
```

→ four departments and a `␀ | 12` total. This is exactly what the documentation
means when it says a grouping-sets query is equivalent to a `UNION ALL` of one
`GROUP BY` per set (Day 24, Part 9). `GROUP BY ROLLUP (department)` gives the same
result in one scan of the table; the `UNION ALL` version scans it twice. Know
both: `ROLLUP` in PostgreSQL, the `UNION ALL` version on engines without
grouping sets.

### Unpivoting: columns into rows

Turn each customer's contact columns into one row per channel:

```sql
SELECT customer_id, 'email' AS channel, email AS contact
FROM   customers WHERE customer_id IN (3, 5)
UNION ALL
SELECT customer_id, 'phone', phone
FROM   customers WHERE customer_id IN (3, 5) AND phone IS NOT NULL
ORDER  BY 1, 2;
```

```
 customer_id | channel |         contact
-------------+---------+--------------------------
           3 | email   | emily.carter@example.com
           5 | email   | sofia.rossi@example.com
           5 | phone   | +39-06-778899
(3 rows)
```

The reverse of Day 22's pivot.

### A timeline across tables

Everything customer 20 has done, in date order:

```sql
SELECT 'signup' AS event, signup_date AS on_date FROM customers WHERE customer_id = 20
UNION ALL
SELECT 'order '  || order_id,  order_date       FROM orders    WHERE customer_id = 20
UNION ALL
SELECT 'review ' || review_id, created_at::date FROM reviews   WHERE customer_id = 20
ORDER  BY on_date;
```

```
   event   |  on_date
-----------+------------
 order 25  | 2024-06-16
 review 3  | 2024-07-01
 signup    | 2024-08-09
 order 42  | 2024-10-17
 review 14 | 2024-11-05
 order 57  | 2025-05-14
(6 rows)
```

And there it is in one picture: Fatima Al-Sayed ordered **and** reviewed before
her recorded signup date. Days 27 and 32 found each anomaly separately; the
timeline makes it obvious that her `signup_date` is what's wrong.

---

## Part 9 — What other databases do

| | PostgreSQL | MySQL | SQL Server | Oracle |
|---|---|---|---|---|
| `UNION` / `UNION ALL` | ✔ | ✔ | ✔ | ✔ |
| `INTERSECT` / `EXCEPT` | ✔ | ✔ since 8.0.31 (2022) | ✔ | `MINUS`; `EXCEPT` accepted since 21c |
| `INTERSECT ALL` / `EXCEPT ALL` | ✔ | ✔ since 8.0.31 | ✗ | since 21c |
| `FULL OUTER JOIN` | ✔ | ✗ (emulate, Part 8) | ✔ | ✔ |

When an interviewer says "`MINUS`", they mean `EXCEPT`.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | `UNION` by habit | Needless de-duplication; genuine duplicate rows lost | `UNION ALL` unless you need distinct |
| 2 | Different column counts | `each UNION query must have the same number of columns` | Match the select lists |
| 3 | Incompatible types | `UNION types integer and text cannot be matched` | Cast one side |
| 4 | Aliases on the second branch | Ignored | Alias the first branch |
| 5 | Columns in a different order in each branch | Silently mixed data (e.g. first/last names swapped) | Columns match by position — check both lists |
| 6 | `ORDER BY` an expression | `invalid UNION/INTERSECT/EXCEPT ORDER BY clause` | Order by an output column |
| 7 | Expecting `LIMIT` to apply to one branch | It applies to the whole result | Parenthesise branches |
| 8 | Mixing `UNION`, `UNION ALL`, `INTERSECT` without parentheses | Precedence surprises | Always parenthesise |
| 9 | Assuming set ops match like joins | `NULL`s are treated as equal | Know the difference (Part 7) |
| 10 | `EXCEPT` backwards | Answers the opposite question | Say "A minus B" out loud |
| 11 | Full-join emulation with plain `UNION` | Genuine duplicate rows collapse | `LEFT JOIN UNION ALL RIGHT JOIN … WHERE left.pk IS NULL` |

---

## Interview angles

- **Junior** — "`UNION` vs `UNION ALL`?" → `UNION` removes duplicates (extra
  sort/hash), `UNION ALL` doesn't; prefer `UNION ALL`.
- **Junior** — "`JOIN` vs `UNION`?" → A join combines columns from related rows;
  a union stacks rows from compatible queries.
- **Mid** — "Customers who ordered in 2024 but not in 2025." → `… EXCEPT …` over
  `customer_id`, or an anti-join; know both.
- **Mid** — "How would you do a full outer join in MySQL?" → Part 8, with the
  `WHERE left.pk IS NULL` filter and `UNION ALL`, and why plain `UNION` is subtly
  wrong.
- **Mid** — "Do set operations treat `NULL` differently from joins?" → Yes; Part
  7.
- **Senior** — "Compare `EXCEPT`, `NOT EXISTS` and `LEFT JOIN … IS NULL`." →
  Same answer on non-null keys; `EXCEPT` de-duplicates and compares whole rows
  (and treats `NULL` as equal); the other two are anti-joins that PostgreSQL
  plans as Anti Join nodes and that return any columns of the left table. On big
  tables, `EXCEPT` must de-duplicate both inputs (hash or sort), which can cost
  more.
- **Senior** — "How would you verify a data migration moved every row correctly?"
  → `source EXCEPT ALL target` and `target EXCEPT ALL source` (multiset, so extra
  copies count), both empty; plus row counts and checksums.

### 🏢 Reported in real interviews

- **Google** and **Netflix** (both reported, conceptual) — *"Explain the EXCEPT /
  MINUS operator with an example."* Part 4; mention direction, de-duplication,
  `EXCEPT ALL`, and that Oracle calls it `MINUS`.
- **Amazon** (reported on StrataScratch) — *"List employees in a department,
  each appearing twice."* The point is `UNION ALL` versus `UNION`: `UNION` would
  de-duplicate the list back to once each. Recast:
  ```sql
  SELECT first_name FROM employees WHERE department = 'Support'
  UNION ALL
  SELECT first_name FROM employees WHERE department = 'Support'
  ORDER  BY 1;
  ```
  → 6 rows (Aiko, Aiko, Grace, Grace, Ivan, Ivan). With `UNION`: 3.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| planner / query plan | The part of PostgreSQL that decides *how* to run a query (which table to read first, whether to use an index, how to sort). Its decision is the **plan**; `Seq Scan`, `Sort`, `HashAggregate`, `Nested Loop` are steps in a plan. | 👀 Peek: `EXPLAIN SELECT * FROM products ORDER BY price LIMIT 5;` → a small tree `Limit → Sort → Seq Scan on products`. Read it bottom-up: read the whole table, sort it, keep 5. | Day 75 |
| `EXISTS` | Tests whether a subquery returns at least one row. | — | Day 38 |

---

## Practice

> **Available:** everything from Days 1–32, plus `UNION [ALL]`,
> `INTERSECT [ALL]`, `EXCEPT [ALL]`.
>
> **Not available:** subqueries (including a set operation inside `FROM`), CTEs,
> window functions. When you need a row count of a set operation, run it and read
> psql's row count.

### Section A — Drill (new concept only)

1. Every email address in the company — customers and employees — in one list.
2. Every city that is either a customer's home city or an order's shipping city,
   once each.
3. Cities that are both.
4. Shipping cities where no customer lives.
5. Customer home cities that no order has shipped to. Explain every row.
6. Products that have never been reviewed, with `EXCEPT`.
7. Products that have been both ordered and reviewed.
8. Products never ordered **and** never reviewed, with two `EXCEPT`s. Sort the
   result.
9. Customers who have both ordered and reviewed.
10. Customers who ordered but never reviewed.
11. Customers who reviewed but never ordered. Why can you predict the answer?
12. Employees who have never taken an order.
13. Run `SELECT employee_id FROM orders EXCEPT SELECT employee_id FROM employees;`
    Explain the row you get.
14. Customers who ordered both before and during 2025.
15. Customers whose **first** year of ordering is 2025 (ordered in 2025, never
    before).
16. How many rows does `shipping_country FROM orders UNION ALL country FROM
    customers` return? And with `UNION`?
17. Is there any status value used by both `orders` and `payments`?
18. List every status value used anywhere, labelled with its table.
19. Payment methods that have never been refunded.
20. `SELECT customer_id FROM reviews EXCEPT ALL SELECT customer_id FROM
    customers` — what does each surviving row mean? Which customer has the most?
21. `order_items.product_id INTERSECT ALL reviews.product_id` — how many rows,
    and what does it count?
22. Try a `UNION` whose branches have different numbers of columns, then
    different types. Read both errors.
23. Try `ORDER BY length(first_name)` on a `UNION`. Read the error and fix it.
24. Show, with Part 6's Taiwan example, that parentheses change the result.
25. Show that `SELECT 1 UNION ALL SELECT 1 UNION SELECT 1` and `SELECT 1 UNION
    SELECT 1 UNION ALL SELECT 1` return different row counts, and explain.

### Section B — Combination (with Days 01–32)

26. German customers and Sales employees in one contact list: kind, full name,
    email.
27. Headcount per department plus a `TOTAL` row, with `UNION ALL`.
28. Customers with a delivered order **and** a five-star review (id and name).
29. Products with no order at all in 2025.
30. The single dearest and single cheapest product, labelled.
31. The top three and bottom three customers by order count, labelled, in one
    result.
32. Every Indian customer's contact channels as rows (email, and phone if any).
33. Customer 20's timeline. What does it prove?
34. Emulate `customers FULL JOIN suppliers ON country` without `FULL JOIN`.
35. Row counts of `orders`, `order_items` and `payments` in one result.
36. Per customer: order count and review count as separate labelled rows.
37. Mean price per category plus an `ALL` row. Why is the sort order of the
    `level` column strange, and how would you fix it?
38. Orders per status plus an `all statuses` row, biggest first.
39. Customers with a returned **or** cancelled order, once as a `UNION`, once
    with `IN`. Compare.
40. Countries where every customer is active (countries with active customers
    `EXCEPT` countries with inactive ones).

### Section C — Recall (Days 16, 17, 26, 32)

41. (Day 32) Support staff with their manager's first name.
42. (Day 32) Pairs of products from the same supplier but different categories.
43. (Day 29) Categories with no current (non-discontinued) products.
44. (Day 16) Orders per month of 2025, labelled like `Jan 2025`, in date order.
45. (Day 16) The three longest-serving employees and their tenure on 2025-07-07.
46. (Day 17) Kitchen and Furniture products with a shipping class: over 10 kg
    `freight`, over 2 kg `parcel`, otherwise `letterbox`.

### Section D — Challenge

47. Write a migration check: two queries that together prove `order_items`
    and a hypothetical copy `order_items_copy` contain exactly the same rows,
    including duplicates. Why `EXCEPT ALL` rather than `EXCEPT`?
48. "Customers active in every quarter of 2024" — using only `INTERSECT`. How
    many branches, and how many customers?
49. Someone "fixes" a report by changing `UNION ALL` to `UNION`, and the revenue
    total drops. Construct a concrete example from `order_items` of two different
    lines that would collapse into one.
50. Explain why `SELECT customer_id FROM customers EXCEPT SELECT customer_id FROM
    orders` and `… LEFT JOIN … WHERE o.order_id IS NULL` agree here, and describe
    data on which they would disagree.

---

## Solutions

### Section A

**1.**
```sql
SELECT email FROM customers
UNION ALL
SELECT email FROM employees
ORDER  BY 1;
```
→ 36 rows. (`UNION` would give the same 36: the two groups use different
domains, so no email repeats — `UNION ALL` avoids pointless work.)

**2.**
```sql
SELECT city FROM customers
UNION
SELECT shipping_city FROM orders
ORDER  BY 1 NULLS FIRST;
```
→ 23 rows, including one `␀` (customers 7 and 18 have no city, and `UNION`
treats their `NULL`s as one value).

**3.**
```sql
SELECT city FROM customers
INTERSECT
SELECT shipping_city FROM orders
ORDER  BY 1;
```
→ 19 cities.

**4.**
```sql
SELECT shipping_city FROM orders
EXCEPT
SELECT city FROM customers;
```
→ Lyon.

**5.**
```sql
SELECT city FROM customers
EXCEPT
SELECT shipping_city FROM orders
ORDER  BY 1 NULLS FIRST;
```
→ `␀`, Mumbai, Seoul. Mumbai and Seoul: Arjun and Daniel never ordered. `␀`: the
customers with no city — no order has a `NULL` shipping city, so under set
semantics `NULL` isn't matched and survives.

**6.**
```sql
SELECT product_id FROM products
EXCEPT
SELECT product_id FROM reviews
ORDER  BY 1;
```
→ 8 products.

**7.**
```sql
SELECT product_id FROM order_items
INTERSECT
SELECT product_id FROM reviews
ORDER  BY 1;
```
→ 17 products — all reviewed products were also ordered.

**8.**
```sql
SELECT product_id FROM products
EXCEPT
SELECT product_id FROM order_items
EXCEPT
SELECT product_id FROM reviews
ORDER  BY 1;
```
→ 6, 16, 25. `EXCEPT` associates left to right: (products − ordered) − reviewed.
Without the `ORDER BY` the order of the three rows is whatever the
de-duplication produced — in one run, 25, 16, 6.

**9.**
```sql
SELECT customer_id FROM orders
INTERSECT
SELECT customer_id FROM reviews
ORDER  BY 1;
```
→ 16 customers.

**10.**
```sql
SELECT customer_id FROM orders
EXCEPT
SELECT customer_id FROM reviews
ORDER  BY 1;
```
→ 7, 15, 21, 24.

**11.**
```sql
SELECT customer_id FROM reviews
EXCEPT
SELECT customer_id FROM orders;
```
→ 0 rows. 16 customers reviewed (problem 9 found all 16 among the orderers), so
nobody is left over.

**12.**
```sql
SELECT employee_id FROM employees
EXCEPT
SELECT employee_id FROM orders
ORDER  BY 1;
```
→ 8 employees.

**13.** One row, `␀`. The self-service orders' `NULL` `employee_id` doesn't
equal any employee id, and set operations compare with "not distinct" semantics,
so `NULL` is a value to be subtracted — and nothing subtracts it (Part 7).

**14.**
```sql
SELECT customer_id FROM orders WHERE order_date <  '2025-01-01'
INTERSECT
SELECT customer_id FROM orders WHERE order_date >= '2025-01-01'
ORDER  BY 1;
```
→ 1, 3, 5, 6, 16, 20.

**15.**
```sql
SELECT customer_id FROM orders WHERE order_date >= '2025-01-01'
EXCEPT
SELECT customer_id FROM orders WHERE order_date <  '2025-01-01'
ORDER  BY 1;
```
→ 21, 24 — the two customers acquired in 2025.

**16.** `UNION ALL`: 84 rows (60 + 24). `UNION`: 19 rows — the 19 customer
countries; every shipping country is also a customer country.

**17.**
```sql
SELECT status FROM orders
INTERSECT
SELECT status FROM payments;
```
→ 0 rows. That's why `NATURAL JOIN` between the tables returns nothing (Day 32).

**18.**
```sql
SELECT 'order' AS source, status FROM orders
UNION
SELECT 'payment', status FROM payments
ORDER  BY 1, 2;
```
→ 8 rows. Here `UNION` is right: we want each (source, status) pair once.

**19.**
```sql
SELECT method FROM payments
EXCEPT
SELECT method FROM payments WHERE status = 'refunded'
ORDER  BY 1;
```
→ every method except card.

**20.**
```sql
SELECT customer_id FROM reviews
EXCEPT ALL
SELECT customer_id FROM customers
ORDER  BY 1;
```
→ 20 rows. Each customer appears once in `customers`, so a reviewer with *r*
reviews survives *r* − 1 times: each surviving row is "one more review than the
first". Customer 3 has the most surviving rows (4) — she wrote 5 reviews.

**21.** 36 rows. For each product, min(order lines, reviews); every product with
reviews has at least as many lines as reviews, so it's the number of reviews —
36.

**22.** `each UNION query must have the same number of columns`; `UNION types
integer and text cannot be matched`.

**23.** `invalid UNION/INTERSECT/EXCEPT ORDER BY clause`. Fix: `ORDER BY 1` (or
`ORDER BY first_name`) — after a set operation you can only order by output
columns. Sorting by length needs `length(first_name)` as an output column, or a
subquery (Day 39).

**24.** 5 rows without parentheses (Taiwan survives, because `INTERSECT` ran
first), 4 with them.

**25.** One row and two rows. Set operations associate left to right: in the
first, the final `UNION` de-duplicates the result of `SELECT 1 UNION ALL SELECT 1`
(two 1s) together with the third 1 → one row. In the second, `SELECT 1 UNION
SELECT 1` gives one row, then `UNION ALL` appends another 1 → two rows.

### Section B

**26.**
```sql
SELECT 'customer' AS kind, first_name || ' ' || last_name AS name, email
FROM   customers WHERE country = 'Germany'
UNION ALL
SELECT 'employee', first_name || ' ' || last_name, email
FROM   employees WHERE department = 'Sales'
ORDER  BY kind, name;
```
→ 9 rows — including both Tom Beckers, distinguished by `kind` and email.

**27.**
```sql
SELECT department AS grp, count(*) AS n FROM employees GROUP BY department
UNION ALL
SELECT 'TOTAL', count(*) FROM employees
ORDER  BY n;
```
→ 5 rows, TOTAL 12 last.

**28.**
```sql
SELECT c.customer_id, c.first_name
FROM   customers c JOIN orders o ON o.customer_id = c.customer_id
WHERE  o.status = 'delivered'
INTERSECT
SELECT c.customer_id, c.first_name
FROM   customers c JOIN reviews r ON r.customer_id = c.customer_id
WHERE  r.rating = 5
ORDER  BY 1;
```
→ 8 customers. `INTERSECT` removed the duplicates both joins produced.

**29.**
```sql
SELECT p.product_id, p.product_name FROM products p
EXCEPT
SELECT p.product_id, p.product_name
FROM   products p
JOIN   order_items oi ON oi.product_id = p.product_id
JOIN   orders o       ON o.order_id    = oi.order_id
WHERE  o.order_date >= '2025-01-01'
ORDER  BY 1;
```
→ 13 products.

**30.**
```sql
(SELECT 'dearest' AS label, product_name, price FROM products ORDER BY price DESC LIMIT 1)
UNION ALL
(SELECT 'cheapest',         product_name, price FROM products ORDER BY price      LIMIT 1);
```
→ Laptop Pro 14 1899.00; Wireless Mouse 29.99.

**31.**
```sql
(SELECT 'top' AS side, c.first_name, count(*) AS orders
 FROM   orders o JOIN customers c ON c.customer_id = o.customer_id
 GROUP  BY c.customer_id
 ORDER  BY orders DESC, c.customer_id
 LIMIT  3)
UNION ALL
(SELECT 'bottom', c.first_name, count(o.order_id)
 FROM   customers c LEFT JOIN orders o ON o.customer_id = c.customer_id
 GROUP  BY c.customer_id
 ORDER  BY count(o.order_id), c.customer_id
 LIMIT  3);
```
→ Emily 7, Anna 6, James 6; Daniel 0, Nina 0, Hannah 0. Each branch is a complete
query with its own `GROUP BY`, `ORDER BY` and `LIMIT`, inside parentheses.

**32.**
```sql
SELECT customer_id, 'email' AS channel, email AS contact
FROM   customers WHERE country = 'India'
UNION ALL
SELECT customer_id, 'phone', phone
FROM   customers WHERE country = 'India' AND phone IS NOT NULL
ORDER  BY 1, 2;
```
→ 4 rows.

**33.** Part 8's timeline → 6 rows; the first two events precede the signup date.

**34.** Part 8's emulation → 26 rows.

**35.**
```sql
SELECT 'orders' AS table_name, count(*) FROM orders
UNION ALL
SELECT 'order_items', count(*) FROM order_items
UNION ALL
SELECT 'payments', count(*) FROM payments
ORDER  BY 2 DESC;
```
→ 105, 60, 56. `datasets/99_reset.sql` uses exactly this pattern to print its
row counts.

**36.**
```sql
SELECT o.customer_id, 'order' AS activity, count(*)
FROM   orders o GROUP BY o.customer_id
UNION ALL
SELECT r.customer_id, 'review', count(*)
FROM   reviews r GROUP BY r.customer_id
ORDER  BY 1, 2;
```
→ one or two rows per customer. Each branch aggregates its own table **before**
stacking, so nothing fans out — a preview of Day 34's big idea. (Pivoting these
rows back into two columns needs a subquery.)

**37.**
```sql
SELECT category_id::text AS level, round(avg(price), 2) FROM products GROUP BY category_id
UNION ALL
SELECT 'ALL', round(avg(price), 2) FROM products
ORDER  BY 1;
```
→ `1`, `10`, `3`, `4`, … `ALL`. The column is `text` (so that `'ALL'` fits),
and text sorts character by character, so `'10'` comes before `'3'`. Fix: add a
numeric sort column to both branches (`category_id AS sort_key` and `NULL`, then
`ORDER BY sort_key NULLS LAST`), or use Day 24's `ROLLUP`, which keeps
`category_id` numeric.

**38.**
```sql
SELECT status, count(*) FROM orders GROUP BY status
UNION ALL
SELECT 'all statuses', count(*) FROM orders
ORDER  BY 2 DESC, 1;
```
→ 7 rows, the total first.

**39.**
```sql
SELECT customer_id FROM orders WHERE status = 'returned'
UNION
SELECT customer_id FROM orders WHERE status = 'cancelled'
ORDER  BY 1;

SELECT DISTINCT customer_id FROM orders
WHERE  status IN ('returned', 'cancelled')
ORDER  BY 1;
```
→ both: 4, 10, 11, 14, 15. When both branches read the same table, a single
query with `OR`/`IN` is simpler and reads the table once.

**40.**
```sql
SELECT country FROM customers WHERE is_active
EXCEPT
SELECT country FROM customers WHERE NOT is_active
ORDER  BY 1;
```
→ 17 countries (Brazil and Czechia each have only an inactive customer).

### Section C

**41.**
```sql
SELECT e.first_name, m.first_name
FROM   employees e
JOIN   employees m ON m.employee_id = e.manager_id
WHERE  e.department = 'Support';
```
→ Aiko–Sofia, Grace–Aiko, Ivan–Aiko.

**42.**
```sql
SELECT a.product_name, b.product_name
FROM   products a
JOIN   products b ON a.product_id  < b.product_id
                 AND a.supplier_id = b.supplier_id
                 AND a.category_id <> b.category_id
ORDER  BY 1, 2;
```
→ 17 pairs.

**43.**
```sql
SELECT cat.category_name, count(p.product_id)
FROM   categories cat
LEFT JOIN products p ON p.category_id = cat.category_id AND NOT p.is_discontinued
GROUP  BY cat.category_id
HAVING count(p.product_id) = 0
ORDER  BY 1;
```
→ Books, Computers, Home & Living.

**44.**
```sql
SELECT to_char(order_date, 'Mon YYYY') AS month, count(*)
FROM   orders
WHERE  order_date >= '2025-01-01'
GROUP  BY date_trunc('month', order_date), to_char(order_date, 'Mon YYYY')
ORDER  BY date_trunc('month', order_date);
```
→ 6 months. Grouping by the `date_trunc` as well lets you sort chronologically
instead of alphabetically.

**45.**
```sql
SELECT first_name, last_name, age(DATE '2025-07-07', hire_date) AS tenure
FROM   employees
ORDER  BY hire_date
LIMIT  3;
```
→ Sofia 9 years 5 mons 6 days, Marcus 8 years 1 mon 23 days, Priya 7 years 5
mons 16 days.

**46.**
```sql
SELECT product_name,
       CASE WHEN weight_kg > 10 THEN 'freight'
            WHEN weight_kg > 2  THEN 'parcel'
            ELSE 'letterbox'
       END AS shipping_class
FROM   products
WHERE  category_id IN (6, 7)
ORDER  BY weight_kg DESC;
```
→ 6 rows: three freight, two parcel, one letterbox.

### Section D

**47.**
```sql
SELECT order_id, product_id, quantity, unit_price, discount_pct FROM order_items
EXCEPT ALL
SELECT order_id, product_id, quantity, unit_price, discount_pct FROM order_items_copy;

SELECT order_id, product_id, quantity, unit_price, discount_pct FROM order_items_copy
EXCEPT ALL
SELECT order_id, product_id, quantity, unit_price, discount_pct FROM order_items;
```
Both must return zero rows. Plain `EXCEPT` would miss a row that was copied
**twice** (or a source row that exists twice but arrived once): with
de-duplication, "one copy" and "two copies" look the same. `ALL` compares
multiplicities. (The surrogate key `order_item_id` is left out deliberately — a
copy may renumber it.)

**48.** Four branches, one per quarter:
```sql
SELECT customer_id FROM orders WHERE order_date >= '2024-01-01' AND order_date < '2024-04-01'
INTERSECT
SELECT customer_id FROM orders WHERE order_date >= '2024-04-01' AND order_date < '2024-07-01'
INTERSECT
SELECT customer_id FROM orders WHERE order_date >= '2024-07-01' AND order_date < '2024-10-01'
INTERSECT
SELECT customer_id FROM orders WHERE order_date >= '2024-10-01' AND order_date < '2025-01-01'
ORDER  BY 1;
```
→ **5 customers**: 1, 3, 6, 10, 19. (Day 22's
`count(DISTINCT date_trunc('quarter', …)) = 4` in `HAVING` answers the same
question in one scan.)

**49.** Two lines with identical values in every selected column — say two
different orders' lines each selling one Wireless Mouse at 29.99 with no
discount. If a revenue report `UNION`s line totals (`29.99` and `29.99`) — or
even selects `product_id, quantity, unit_price` without `order_id` — `UNION`
keeps one copy and loses €29.99. Real rows are not duplicates just because
their displayed values match.

**50.** They agree because `customers.customer_id` is a non-null, unique primary
key: every row is distinct, and no `NULL` is involved. They'd disagree if the
left side had **duplicates** (`EXCEPT` returns each distinct row once; the
anti-join returns every left row) or **`NULL`s** in the compared column (`EXCEPT`
treats a `NULL` as matching a `NULL` on the right; the anti-join's `=` never
matches it, so the row is kept). Problem 13 is a live example of the `NULL`
difference.

---

## Day 33 Checklist

- [ ] I can stack results with `UNION ALL` and label branches with a literal
- [ ] **I default to `UNION ALL` and know what `UNION` costs**
- [ ] I can use `INTERSECT` and `EXCEPT`, and I say "A minus B" before writing
      `EXCEPT`
- [ ] I know `INTERSECT ALL` = min(m, n) and `EXCEPT ALL` = max(m − n, 0)
- [ ] I know the column-count and type rules and their errors
- [ ] I alias the first branch; I order by output columns
- [ ] I parenthesise branches that need their own `ORDER BY`/`LIMIT`, and any
      mixed set operation
- [ ] **I know set operations treat `NULL`s as equal, unlike joins**
- [ ] I can emulate `FULL JOIN` correctly for MySQL
- [ ] I can build a totals row, an unpivot and a cross-table timeline

---

## What's next

**Day 34 — Joins plus aggregation.** The day Phase 4 has been building toward.
You've seen fan-out corrupt revenue three times now. Tomorrow you'll learn the
fix properly: **aggregate each table to the grain you need, then join the
aggregates** — plus the full toolkit of `GROUP BY` and `HAVING` across joined
tables. Problem 36 above was a preview.
