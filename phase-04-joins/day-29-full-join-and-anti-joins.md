# Day 29 — `FULL OUTER JOIN` and Anti-Joins

> **Phase** 4 · Joins & Set Operations
> **Level** Confident Beginner
> **Time** 90–120 minutes
> **Prerequisites** Days 01–28
> **New concepts** The anti-join pattern `LEFT JOIN … WHERE right.pk IS NULL` · which column to test for `NULL` · anti-joins with conditions in `ON` · the semi-join idea (and its duplicate trap) · `FULL OUTER JOIN` · NULL-extension on both sides · `COALESCE` to merge keys · the symmetric difference / reconciliation pattern · PostgreSQL's merge- or hash-joinable restriction on `FULL JOIN` · `NULL` never matches in a join

---

## Why this matters

Some of the most valuable questions in any business are about **absence**:

- customers who signed up and never bought anything;
- products that have never sold a single unit;
- orders that were never paid;
- employees who took no orders this quarter;
- rows in system A that are missing from system B.

Yesterday you could *count* them (`count(o.order_id) = 0`). Today you'll
**list** them by name, in one short query, using the rows a left join
invents. This is the **anti-join**, and it's one of the most common SQL
screening questions — Facebook's "pages with no likes" on DataLemur is exactly
this.

Then you'll meet the full outer join, which keeps unmatched rows from **both**
sides — the tool for comparing two lists and seeing what's in one but not the
other.

---

## Part 1 — The anti-join

```sql
SELECT c.customer_id, c.first_name, c.last_name
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE  o.order_id IS NULL
ORDER  BY c.customer_id;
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

The four customers you've been counting since Day 26, finally by name.

**What happened.**

1. `LEFT JOIN` produced 64 rows: 60 real (customer, order) pairs, and 4
   NULL-extended rows for customers with no orders.
2. `WHERE o.order_id IS NULL` keeps only the rows where `order_id` is `NULL`.
   `order_id` is `orders`' primary key, so it's never `NULL` in a real order row
   — it can only be `NULL` in a NULL-extended row. The filter therefore keeps
   exactly the customers with **no match**.

That's an **anti-join**: "rows of A that have **no** matching row in B". In
relational algebra it's written A ▷ B.

Compare yesterday's Part 3 trap. There, `WHERE o.status = 'delivered'`
*destroyed* the NULL-extended rows by accident. Here, `WHERE o.order_id IS
NULL` *selects* them on purpose. Same mechanism; one is a bug, the other is a
technique.

### The same pattern, everywhere

Products that have never been ordered:

```sql
SELECT p.product_id, p.product_name
FROM   products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
WHERE  oi.order_item_id IS NULL
ORDER  BY p.product_id;
```

```
 product_id |  product_name
------------+----------------
          6 | Old Phone 2020
         16 | Bookshelf
         25 | Webcam HD
(3 rows)
```

Orders with no payment:

```sql
SELECT o.order_id, o.status
FROM   orders o
LEFT JOIN payments pay ON pay.order_id = o.order_id
WHERE  pay.payment_id IS NULL
ORDER  BY o.order_id;
```

```
 order_id |  status
----------+-----------
        4 | cancelled
       14 | cancelled
       35 | cancelled
       58 | pending
       59 | pending
       60 | pending
(6 rows)
```

Employees who have never taken an order:

```sql
SELECT e.employee_id, e.first_name, e.job_title
FROM   employees e
LEFT JOIN orders o ON o.employee_id = e.employee_id
WHERE  o.order_id IS NULL
ORDER  BY e.employee_id;
```

```
 employee_id | first_name |        job_title
-------------+------------+-------------------------
           1 | Sofia      | Chief Executive Officer
           2 | Marcus     | Sales Director
           3 | Aiko       | Support Lead
           4 | Priya      | Warehouse Manager
           8 | Grace      | Support Agent
           9 | Ivan       | Support Agent
          10 | Chen       | Warehouse Associate
          11 | Fatima     | Warehouse Associate
(8 rows)
```

Every number you worked out by subtraction on Day 26 — 4 customers, 3
products, 6 orders — now has names attached.

### The template

```sql
SELECT a.*
FROM   a
LEFT JOIN b ON b.fk = a.pk            -- the relationship
WHERE  b.pk IS NULL;                  -- "no partner found"
```

---

## Part 2 — Test the right column

The `IS NULL` test must be on a column that is **never `NULL` in a real row**
of the right-hand table. Its primary key is the safe choice. Test anything else
and you mix "no match" with "matched a row that happens to have a `NULL`".

Try to find "orders whose customer doesn't exist" — there should be none,
because `orders.customer_id` is a `NOT NULL` foreign key. Testing the wrong
column:

```sql
SELECT o.order_id, o.customer_id
FROM   orders o
LEFT JOIN customers c ON c.customer_id = o.customer_id
WHERE  c.phone IS NULL
ORDER  BY o.order_id;
```

```
 order_id | customer_id
----------+-------------
        2 |           3
       12 |           3
       21 |           3
       22 |           7
       31 |           3
       41 |           3
       49 |           3
       58 |           3
(8 rows)
```

Eight "orphan" orders — all of them wrong. Customers 3 and 7 exist; they just
have no phone number. `c.phone IS NULL` is true both for NULL-extended rows
*and* for real customers without a phone. The correct test:

```sql
SELECT count(*)
FROM   orders o
LEFT JOIN customers c ON c.customer_id = o.customer_id
WHERE  c.customer_id IS NULL;                             -- 0
```

Zero, as the foreign key guarantees.

> **Rule: in an anti-join, test the right-hand table's primary key (or the
> column you joined on) with `IS NULL`. Never a nullable data column.**

Testing the **join column** of the right table (`o.customer_id IS NULL`) also
works, since a real matched row satisfied `o.customer_id = c.customer_id` and
therefore can't have a `NULL` there. The primary key is the clearest choice.

---

## Part 3 — Anti-joins with conditions

"Customers who have placed **no order in 2025**." The anti-join is now against a
*subset* of orders, so the condition that defines the subset goes in `ON` —
exactly Day 28's rule:

```sql
SELECT c.customer_id, c.first_name
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
                  AND o.order_date >= '2025-01-01'
WHERE  o.order_id IS NULL
ORDER  BY c.customer_id;
```

→ **16 rows**: the 4 who never ordered plus 12 who ordered only in 2024.

Read it as: "attach each customer's 2025 orders; keep customers to whom nothing
was attached".

Put the date in `WHERE` instead and you get nonsense:

```sql
SELECT count(*)
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE  o.order_id IS NULL
  AND  o.order_date >= '2025-01-01';                      -- 0
```

`o.order_id IS NULL` keeps only NULL-extended rows, in which `o.order_date` is
also `NULL`, and `NULL >= '2025-01-01'` is `UNKNOWN`. The two conditions can
never both be true. Zero rows, every time.

The same idea answers "products never sold at a discount", "orders with no
**captured** payment", "customers who never left a five-star review" — Section A
has all three.

---

## Part 4 — The semi-join, and its duplicate trap

The opposite question — "rows of A that **do** have a match in B" — is a
**semi-join** (A ⋉ B). "Customers who have written a review":

```sql
SELECT c.customer_id, c.first_name
FROM   customers c
JOIN   reviews r ON r.customer_id = c.customer_id
ORDER  BY c.customer_id
LIMIT  6;
```

```
 customer_id | first_name
-------------+------------
           1 | Anna
           1 | Anna
           1 | Anna
           1 | Anna
           2 | Rajesh
           2 | Rajesh
(6 rows)
```

An inner join answers "which pairs match", not "which customers match" — Anna
appears once per review. Add `DISTINCT`:

```sql
SELECT DISTINCT c.customer_id, c.first_name
FROM   customers c
JOIN   reviews r ON r.customer_id = c.customer_id
ORDER  BY c.customer_id;
```

→ **16 rows**, one per reviewing customer.

That works, but it produces all 36 pairs and then throws most of them away.
On Day 38 you'll learn `EXISTS`, which asks the semi-join question directly
("does at least one matching review exist?") and never creates the duplicates.
For now, remember: **inner join + `DISTINCT` = a semi-join, done the long way.**

| Question | Name | Symbol | Today's pattern | Better tool |
|---|---|---|---|---|
| A rows with a match in B | semi-join | A ⋉ B | `JOIN` + `DISTINCT` | `EXISTS` (Day 38) |
| A rows with no match in B | anti-join | A ▷ B | `LEFT JOIN … WHERE b.pk IS NULL` | also `NOT EXISTS` (Day 38) |

💡 **Anti-joins have several spellings.** `LEFT JOIN … IS NULL` (today),
`NOT EXISTS` (Day 38), `NOT IN` (Day 37 — with a dangerous `NULL` trap), and
`EXCEPT` (Day 33). In PostgreSQL, `LEFT JOIN … IS NULL` and `NOT EXISTS` are
usually planned identically, as an "Anti Join" node (you'll see it on Day 77).
Interviewers love asking you to write the same anti-join three ways.

---

## Part 5 — `FULL OUTER JOIN`

A full join keeps **every row from both sides**: matched pairs, plus unmatched
left rows (right side `NULL`), plus unmatched right rows (left side `NULL`).

The documentation's definition: *first, an inner join is performed. Then, for
each row in T1 that does not satisfy the join condition with any row in T2, a
joined row is added with null values in columns of T2. Also, for each row of T2
that does not satisfy the join condition with any row in T1, a joined row with
null values in the columns of T1 is added.*

In `shopdb`, every foreign key is enforced, so joining along a foreign key can
never leave a child row unmatched — a full join along one is just a left join.
Full joins shine when comparing two lists that **aren't** linked by a foreign
key. Which countries do we have customers in, suppliers in, or both?

```sql
SELECT c.first_name AS customer, c.country AS customer_country,
       s.supplier_name, s.country AS supplier_country
FROM   customers c
FULL JOIN suppliers s ON s.country = c.country
ORDER  BY COALESCE(c.country, s.country), c.first_name;
```

```
 customer | customer_country |    supplier_name    | supplier_country
----------+------------------+---------------------+------------------
 Carlos   | Brazil           | ␀                   | ␀
 Olivia   | Canada           | ␀                   | ␀
 Liu      | China            | Quantum Peripherals | China
 Peter    | Czechia          | ␀                   | ␀
 Ahmed    | Egypt            | ␀                   | ␀
 Chloe    | France           | ␀                   | ␀
 Marie    | France           | ␀                   | ␀
 Anna     | Germany          | TechSource Global   | Germany
 Hannah   | Germany          | TechSource Global   | Germany
 Lucas    | Germany          | TechSource Global   | Germany
 Tom      | Germany          | TechSource Global   | Germany
 Arjun    | India            | Delhi Print House   | India
 Rajesh   | India            | Delhi Print House   | India
 Michael  | Ireland          | ␀                   | ␀
 Sofia    | Italy            | ␀                   | ␀
 Yuki     | Japan            | ␀                   | ␀
 Grace    | Kenya            | ␀                   | ␀
 ␀        | ␀                | Atlas Furniture Co  | Poland
 Nina     | Russia           | ␀                   | ␀
 Daniel   | South Korea      | ␀                   | ␀
 Laura    | Spain            | ␀                   | ␀
 Ingrid   | Sweden           | Nordic Home Goods   | Sweden
 ␀        | ␀                | Pacific Components  | Taiwan
 Fatima   | UAE              | ␀                   | ␀
 James    | UK               | ␀                   | ␀
 Emily    | USA              | ␀                   | ␀
(26 rows)
```

Three kinds of row:

- **Both** sides filled — China, Germany, India, Sweden: countries with customers
  *and* a supplier.
- **Right side `NULL`** — countries with customers only.
- **Left side `NULL`** — Poland and Taiwan: suppliers with no customers there.

**Row count:** 8 matched pairs (Germany 4, India 2, China 1, Sweden 1) + 16
unmatched customers + 2 unmatched suppliers = **26**.

### Merging the key with `COALESCE`

On a left-only row `s.country` is `NULL`; on a right-only row `c.country` is
`NULL`. `COALESCE(c.country, s.country)` gives "the country, from whichever side
has it" — the standard way to present a full join's key, and the reason the
`ORDER BY` above uses it.

`FULL OUTER JOIN` and `FULL JOIN` are synonyms.

### A second example: people in two tables

Remember the two Tom Beckers? Match customers to employees by full name:

```sql
SELECT count(*)                                        AS rows,
       count(c.customer_id)                            AS customers,
       count(e.employee_id)                            AS employees,
       count(*) FILTER (WHERE c.customer_id IS NOT NULL
                          AND e.employee_id IS NOT NULL) AS both_sides
FROM   customers c
FULL JOIN employees e ON e.first_name = c.first_name
                     AND e.last_name  = c.last_name;
```

```
 rows | customers | employees | both_sides
------+-----------+-----------+------------
   35 |        24 |        12 |          1
(1 row)
```

24 + 12 − 1 = 35: one person matched (Tom Becker), 23 customers only, 11
employees only. Whether customer 17 and employee 5 are really the *same human*
is a business question; the query only proves they share a name.

---

## Part 6 — The reconciliation pattern

Add a filter keeping only the unmatched rows on **either** side:

```sql
WHERE a.pk IS NULL OR b.pk IS NULL
```

and a full join becomes a **reconciliation report**: everything in one list
that the other list can't account for. (In set terms, the *symmetric
difference*.) This is how finance teams compare ledgers, how data engineers
compare a source table with its copy, and how you find orders with no captured
payment *and* payments that don't correspond to a normal sale in one query:

```sql
SELECT o.order_id, o.status,
       pay.payment_id, pay.status AS payment_status, pay.amount
FROM   orders o
FULL JOIN payments pay ON pay.order_id = o.order_id
                      AND pay.status = 'captured'
WHERE  o.order_id IS NULL OR pay.payment_id IS NULL
ORDER  BY COALESCE(o.order_id, pay.order_id), pay.payment_id;
```

```
 order_id |  status   | payment_id | payment_status | amount
----------+-----------+------------+----------------+--------
        4 | cancelled |          ␀ | ␀              |      ␀
        ␀ | ␀         |          8 | refunded       | 204.49
       14 | cancelled |          ␀ | ␀              |      ␀
        ␀ | ␀         |         23 | refunded       | 506.25
       35 | cancelled |          ␀ | ␀              |      ␀
       58 | pending   |          ␀ | ␀              |      ␀
       59 | pending   |          ␀ | ␀              |      ␀
       60 | pending   |          ␀ | ␀              |      ␀
(8 rows)
```

Read it:

- Six orders with no captured payment (the three cancelled, the three pending).
- Two payment rows that matched no order **under the join condition** — because
  the condition required `status = 'captured'`, and these are refunds. They
  appear as right-only rows.

A reconciliation report is only as meaningful as its join condition. Here, the
condition says "a captured payment for this order", so refunds are, correctly,
exceptions to be explained.

⚠️ And yes — a `WHERE` condition on one side collapses a full join just as it
collapses a left join. `FULL JOIN … WHERE s.rating > 4` discards every row where
`s` is `NULL`, turning the full join into (effectively) a right join.

---

## Part 7 — Two things only a full join can surprise you with

### PostgreSQL requires an equality-style condition

```sql
SELECT count(*)
FROM   products p
FULL JOIN suppliers s ON p.price < s.rating * 100;
```

```
ERROR:  FULL JOIN is only supported with merge-joinable or hash-joinable join conditions
```

The same condition works in a `LEFT JOIN` (116 rows). To find the unmatched rows
on *both* sides, PostgreSQL's full-join algorithms need to either sort both
sides on the join key (merge join) or build a hash table on it (hash join) —
which only works for equality-like conditions. You'll understand those two
algorithms properly on Day 77; for now, know that `FULL JOIN … ON a = b` works
and `FULL JOIN … ON a < b` doesn't.

### `NULL` never matches — on either side

Two customers (7 and 18) have no `city`. Full-join customers to orders on city:
their `NULL` cities can't match anything, *not even each other* (`NULL = NULL`
is `UNKNOWN`, Day 9). They appear as unmatched rows with `␀` in the key — next
to unmatched rows whose key is genuinely absent on the other side. Always ask:
can the join column be `NULL`, and what should happen if it is?

💡 **Other databases.** **MySQL does not support `FULL OUTER JOIN`** at all —
MySQL's own join grammar lists only inner, cross, left, right and natural joins.
The usual workaround is a `LEFT JOIN` stacked on top of a `RIGHT JOIN` with
`UNION`, which you'll learn on Day 33. SQL Server, Oracle and PostgreSQL support
it natively.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Anti-join testing a nullable column | Real rows with that `NULL` counted as "missing" | Test the right table's PK |
| 2 | Anti-join subset condition in `WHERE` | Zero rows, always | Put it in `ON` |
| 3 | Semi-join via plain `JOIN` | One row per match, not per entity | `DISTINCT` now; `EXISTS` on Day 38 |
| 4 | Presenting a full join's key from one side | `NULL` keys on the other side's unmatched rows | `COALESCE(a.key, b.key)` |
| 5 | `WHERE` on one side of a full join | Collapses it | Filter in `ON`, or understand what you're dropping |
| 6 | `FULL JOIN` with a non-equality condition | Error in PostgreSQL | Rethink; use equality |
| 7 | Joining on a nullable column | `NULL`s never match anything | Decide explicitly how `NULL`s should behave |
| 8 | Writing a full join for MySQL | Not supported | `LEFT JOIN … UNION … RIGHT JOIN` (Day 33) |
| 9 | Full join along an enforced FK | Pointless — it's a left join | Use `LEFT JOIN`; save `FULL` for comparing lists |

---

## Interview angles

- **Junior** — "Find customers who have never placed an order." → The anti-join
  in Part 1. Say you test the right table's primary key and why.
- **Junior** — "What does a full outer join return?" → All matched pairs, plus
  unmatched rows from both sides with `NULL`s on the missing side.
- **Mid** — "Write that anti-join another way." → `NOT EXISTS` (Day 38); mention
  `NOT IN` and its `NULL` trap (Day 37), and `EXCEPT` (Day 33).
- **Mid** — "Why does my 'missing records' query return rows that aren't
  missing?" → Testing a nullable column instead of the key.
- **Mid** — "Compare two tables and show rows that exist in only one." →
  `FULL JOIN … WHERE a.pk IS NULL OR b.pk IS NULL`.
- **Senior** — "How does PostgreSQL execute an anti-join?" → It recognises
  both `LEFT JOIN … IS NULL` and `NOT EXISTS` and plans them as an Anti Join
  (hash, merge or nested-loop), stopping at the first match per row. `NOT IN`
  over a nullable column can't be planned that way. Day 77.
- **Senior** — "Our data warehouse doesn't have foreign keys. How would you find
  orphaned rows?" → Anti-join the child against the parent on the would-be FK;
  schedule it as a data-quality check that alerts when it returns rows (Day 21's
  "silence means healthy" assertion shape).

### 🏢 Reported in real interviews

- **Facebook** (DataLemur, "Page With No Likes") — *"Return the ids of pages
  that have zero likes, sorted by id."* The canonical anti-join. Recast:
  products with zero reviews:
  ```sql
  SELECT p.product_id
  FROM   products p
  LEFT JOIN reviews r ON r.product_id = p.product_id
  WHERE  r.review_id IS NULL
  ORDER  BY p.product_id;                 -- 6, 10, 16, 18, 22, 23, 24, 25
  ```
- **Google, Netflix** (both reported, conceptual) — *"Explain the EXCEPT /
  MINUS operator."* It's the set-operation spelling of an anti-join; you'll
  write it on Day 33, and compare it with today's pattern.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| planner / query plan | The part of PostgreSQL that decides *how* to run a query (which table to read first, whether to use an index, how to sort). Its decision is the **plan**; `Seq Scan`, `Sort`, `HashAggregate`, `Nested Loop` are steps in a plan. | 👀 Peek: `EXPLAIN SELECT * FROM products ORDER BY price LIMIT 5;` → a small tree `Limit → Sort → Seq Scan on products`. Read it bottom-up: read the whole table, sort it, keep 5. | Day 75 |
| `UNION` | Stacks the rows of two queries into one result. | — | Day 33 |
| `EXISTS` | Tests whether a subquery returns at least one row. | — | Day 38 |

---

## Practice

> **Available:** everything from Days 1–28, plus the anti-join pattern and
> `FULL JOIN` between **two** tables.
>
> **Not available:** joins of three or more tables, self-joins, subqueries,
> `EXISTS`, set operations.

### Section A — Drill (new concept only)

1. Customers who have never placed an order.
2. Products that have never been ordered.
3. Orders with no payment row at all.
4. Categories that contain no products directly.
5. Employees who have never taken an order.
6. Products with no reviews.
7. Rewrite problem 1 testing `o.customer_id IS NULL` instead of `o.order_id`.
   Same result? Why?
8. Find "orders whose customer doesn't exist" by testing `c.phone IS NULL`.
   Explain every row you get.
9. Do the same test correctly. How many orphans are there?
10. Suppliers with no products.
11. Customers who have never written a review.
12. Orders with no order lines.
13. Products whose supplier doesn't exist in `suppliers` (including products with
    no supplier at all).
14. Employees who have never taken a **delivered** order.
15. Current (not discontinued) products that have never been sold at a discount.
16. Customers who have never written a five-star review.
17. Products that have never received a one- or two-star review.
18. Orders with no **captured** payment.
19. Customers who placed no order in the second half of 2024.
20. `FULL JOIN customers` to `employees` on email. How many rows, and why that
    many?
21. Full-join customers to suppliers on country and keep only unmatched rows.
    How many?
22. Full-join customers to orders on `city = shipping_city` and keep only the
    unmatched rows. Explain every row, especially the ones where both columns are
    `␀`.
23. Rewrite problem 18 as a `FULL JOIN` reconciliation, and explain the extra
    rows.
24. Try `FULL JOIN suppliers s ON p.price < s.rating * 100`. Read the error. Does
    the same condition work with `LEFT JOIN`?
25. Write "customers who **have** written a review" as a semi-join, once without
    and once with `DISTINCT`. Compare row counts.

### Section B — Combination (with Days 01–28)

26. Customers who never ordered, counted per country.
27. Never-sold products, counted per category id, with their names listed.
28. Never-sold products with their stock value (`price * stock_quantity`), most
    valuable first. What do you notice?
29. Employees who never took an order, counted per department.
30. Customers who never reviewed, counted per loyalty tier.
31. Never-ordering customers with the number of days between signup and the
    data's last day (2025-07-07), longest-waiting first.
32. **Active** customers with no order in 2025 — a win-back campaign list with
    emails.
33. In one row: customers who never ordered, the number of order rows, and the
    number of distinct customers who did order — from one left join.
34. The percentage of products with no reviews (1 dp).
35. Pending orders with no payment, with how many days old each was on
    2025-07-07.
36. Per country (from either side): number of customers and number of suppliers,
    using a full join.
37. Classify every person matched by name across customers and employees as
    `both`, `customer only` or `employee only`, with counts.
38. First names shared by a customer and an employee, with both surnames.
39. Orders shipped somewhere other than the customer's home city, as an
    anti-join.
40. In-stock products that have never been reviewed, dearest first.
41. Reviews of products that were never ordered by anyone. (Reviews without a
    purchase are a fraud signal.)
42. Rewrite problem 11 using `GROUP BY … HAVING count(r.review_id) = 0` and
    confirm the same rows.
43. For each loyalty tier, the percentage of its customers who have never ordered
    (1 dp). (Think about what `count` to divide by.)
44. Products never ordered **and** never reviewed.
45. The number of orders each salesperson took, including the four who took none
    in the Sales department — then list only the salespeople with zero, as an
    anti-join.

### Section C — Recall (Days 14, 22, 26, 28)

46. (Day 28) Customers (first name) with at least one cancelled or returned
    order, and how many.
47. (Day 28) Row count of `products LEFT JOIN reviews`.
48. (Days 22, 24) Per status with a total row: free-shipping orders and average
    shipping (2 dp).
49. (Days 23, 26) Per category: the distinct supplier ids as a list.
50. (Day 21) Customers with exactly one order.
51. (Day 11) Customers whose surname contains an apostrophe or a hyphen.
52. (Day 10) Products priced outside 50–500, cheapest first.

### Section D — Challenge

53. Write the anti-join "customers who never ordered" in the **opposite
    direction**: start from `orders` and `RIGHT JOIN` to `customers`. Then
    explain why nobody writes it that way.
54. A colleague writes this to find customers with no 2025 orders:
    ```sql
    SELECT c.customer_id
    FROM   customers c
    LEFT JOIN orders o ON o.customer_id = c.customer_id
    WHERE  o.order_date < '2025-01-01' OR o.order_id IS NULL;
    ```
    Why is it wrong? Give a customer id it wrongly includes.
55. Design a nightly data-quality check that returns rows **only** when
    something is wrong: payments whose order is cancelled. Write it and explain
    why it currently returns nothing — or does it?
56. Using a full join, produce one row per country with a `status` column:
    `customers and suppliers`, `customers only` or `suppliers only`, and no
    duplicates.

---

## Solutions

### Section A

**1.**
```sql
SELECT c.customer_id, c.first_name, c.last_name
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE  o.order_id IS NULL
ORDER  BY c.customer_id;
```
→ 13, 18, 22, 23.

**2.** Part 1: products 6, 16, 25.

**3.** Part 1: orders 4, 14, 35, 58, 59, 60.

**4.**
```sql
SELECT cat.category_id, cat.category_name
FROM   categories cat
LEFT JOIN products p ON p.category_id = cat.category_id
WHERE  p.product_id IS NULL;
```
→ Computers, Home & Living, Books.

**5.** Part 1: employees 1, 2, 3, 4, 8, 9, 10, 11.

**6.**
```sql
SELECT p.product_id, p.product_name
FROM   products p
LEFT JOIN reviews r ON r.product_id = p.product_id
WHERE  r.review_id IS NULL
ORDER  BY p.product_id;
```
→ 8 products.

**7.** Same four rows. `o.customer_id` is the join column: any real matched row
satisfied `o.customer_id = c.customer_id`, so it can't be `NULL` there. Only a
NULL-extended row has it `NULL`. The primary key is still the clearer habit.

**8.** 8 rows, all orders of customers 3 and 7 — real customers with no phone
number. `c.phone IS NULL` can't tell "no customer" from "customer without a
phone".

**9.** `… WHERE c.customer_id IS NULL` → 0 orphans.

**10.**
```sql
SELECT s.supplier_id, s.supplier_name
FROM   suppliers s
LEFT JOIN products p ON p.supplier_id = s.supplier_id
WHERE  p.product_id IS NULL;
```
→ 0 rows. Every supplier has products.

**11.**
```sql
SELECT c.customer_id, c.first_name, c.last_name
FROM   customers c
LEFT JOIN reviews r ON r.customer_id = c.customer_id
WHERE  r.review_id IS NULL
ORDER  BY c.customer_id;
```
→ 8 customers.

**12.**
```sql
SELECT o.order_id, o.status
FROM   orders o
LEFT JOIN order_items oi ON oi.order_id = o.order_id
WHERE  oi.order_item_id IS NULL;
```
→ 0 rows. Every order has at least one line (a rule the data follows but the
schema doesn't enforce — this query is how you'd monitor it).

**13.**
```sql
SELECT p.product_id, p.product_name, p.supplier_id
FROM   products p
LEFT JOIN suppliers s ON s.supplier_id = p.supplier_id
WHERE  s.supplier_id IS NULL;
```
→ product 25. Its `supplier_id` is `NULL`, so it can't match anything.

**14.**
```sql
SELECT e.employee_id, e.first_name
FROM   employees e
LEFT JOIN orders o ON o.employee_id = e.employee_id
                  AND o.status = 'delivered'
WHERE  o.order_id IS NULL
ORDER  BY e.employee_id;
```
→ the same 8 employees: everyone who took any order also has a delivered one.

**15.**
```sql
SELECT p.product_id, p.product_name
FROM   products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
                        AND oi.discount_pct > 0
WHERE  oi.order_item_id IS NULL
  AND  NOT p.is_discontinued
ORDER  BY p.product_id;
```
→ 15 products. The discount condition defines *which* lines count as a match
(`ON`); the discontinued condition filters the preserved table (`WHERE`).

**16.**
```sql
SELECT c.customer_id, c.first_name
FROM   customers c
LEFT JOIN reviews r ON r.customer_id = c.customer_id
                   AND r.rating = 5
WHERE  r.review_id IS NULL
ORDER  BY c.customer_id;
```
→ 16 customers.

**17.**
```sql
SELECT p.product_id, p.product_name
FROM   products p
LEFT JOIN reviews r ON r.product_id = p.product_id
                   AND r.rating <= 2
WHERE  r.review_id IS NULL
ORDER  BY p.product_id;
```
→ 22 products (all but 3, 7 and 14). Note that "never received a bad review"
includes the 8 products never reviewed at all — which may or may not be what
the business meant.

**18.**
```sql
SELECT o.order_id, o.status
FROM   orders o
LEFT JOIN payments pay ON pay.order_id = o.order_id
                      AND pay.status = 'captured'
WHERE  pay.payment_id IS NULL
ORDER  BY o.order_id;
```
→ the same 6 orders as problem 3: every order with a payment row has a captured
one (the refunded orders 8 and 23 were captured first).

**19.**
```sql
SELECT c.customer_id, c.first_name
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
                  AND o.order_date >= '2024-07-01'
                  AND o.order_date <  '2025-01-01'
WHERE  o.order_id IS NULL
ORDER  BY c.customer_id;
```
→ 9 customers.

**20.** `SELECT count(*) FROM customers c FULL JOIN employees e ON e.email = c.email;`
→ 36 = 24 + 12. No emails match (customers use `example.com`, staff
`shop.example`), so every row is unmatched on one side.

**21.**
```sql
SELECT count(*)
FROM   customers c
FULL JOIN suppliers s ON s.country = c.country
WHERE  c.customer_id IS NULL OR s.supplier_id IS NULL;
```
→ 18: 16 customers in supplier-less countries + 2 suppliers (Poland, Taiwan) in
customer-less ones.

**22.**
```sql
SELECT c.city AS customer_city, o.shipping_city
FROM   customers c
FULL JOIN orders o ON o.shipping_city = c.city
WHERE  c.customer_id IS NULL OR o.order_id IS NULL
ORDER  BY 1, 2;
```
→ 5 rows. Mumbai and Seoul: customers (Arjun, Daniel) who never ordered, so no
order ships there. Lyon: order 22, shipped to a city no customer lives in. And
**two rows of `␀ | ␀`**: customers 7 and 18, whose `city` is `NULL` and so can't
match any order — the display can't show you that from the key alone, because
the key itself is `NULL`. Add `c.customer_id` to the output to see it.

**23.** Part 6's query → 8 rows: the six unpaid orders **plus** the two refund
payment rows, which fail the `status = 'captured'` part of the join condition and
so appear as unmatched right rows.

**24.** `ERROR: FULL JOIN is only supported with merge-joinable or hash-joinable
join conditions`. With `LEFT JOIN` the same condition works (116 rows).

**25.** Plain `JOIN`: 36 rows (one per review). With `DISTINCT c.customer_id,
c.first_name`: 16 rows (one per reviewing customer).

### Section B

**26.**
```sql
SELECT c.country, count(*) AS never_ordered
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE  o.order_id IS NULL
GROUP  BY c.country
ORDER  BY c.country;
```
→ Germany, India, Russia, South Korea — 1 each. Here `count(*)` is right: every
surviving row *is* one never-ordering customer.

**27.**
```sql
SELECT p.category_id, count(*) AS unsold,
       string_agg(p.product_name, ', ' ORDER BY p.product_name)
FROM   products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
WHERE  oi.order_item_id IS NULL
GROUP  BY p.category_id
ORDER  BY 1;
```
→ categories 4, 7, 10 — one unsold product each.

**28.**
```sql
SELECT p.product_name, p.stock_quantity, p.price * p.stock_quantity AS stock_value
FROM   products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
WHERE  oi.order_item_id IS NULL
ORDER  BY stock_value DESC;
```
→ all three are worth 0.00: every never-sold product has zero stock. Two are
discontinued; the Bookshelf is neither discontinued nor sold nor stocked — a
product that exists only in the catalogue. Worth a question to the business.

**29.**
```sql
SELECT e.department, count(*) AS no_orders
FROM   employees e
LEFT JOIN orders o ON o.employee_id = e.employee_id
WHERE  o.order_id IS NULL
GROUP  BY e.department
ORDER  BY 2 DESC, 1;
```
→ Support 3, Warehouse 3, Management 1, Sales 1 (Marcus Webb, the director).

**30.**
```sql
SELECT c.loyalty_tier, count(*)
FROM   customers c
LEFT JOIN reviews r ON r.customer_id = c.customer_id
WHERE  r.review_id IS NULL
GROUP  BY c.loyalty_tier
ORDER  BY c.loyalty_tier NULLS LAST;
```
→ bronze 4, silver 2, `␀` 2.

**31.**
```sql
SELECT c.first_name || ' ' || c.last_name AS name,
       c.signup_date,
       DATE '2025-07-07' - c.signup_date AS days_since_signup
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE  o.order_id IS NULL
ORDER  BY c.signup_date;
```
→ Daniel 372, Nina 350, Hannah 129, Arjun 112. (Using a fixed reference date
keeps the answer reproducible; `current_date` would change every day.)

**32.**
```sql
SELECT c.customer_id, c.first_name, c.email
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
                  AND o.order_date >= '2025-01-01'
WHERE  o.order_id IS NULL
  AND  c.is_active
ORDER  BY c.customer_id;
```
→ 14 customers.

**33.**
```sql
SELECT count(*) FILTER (WHERE o.order_id IS NULL)                        AS never_ordered,
       count(*) FILTER (WHERE o.order_id IS NOT NULL)                    AS order_rows,
       count(DISTINCT c.customer_id) FILTER (WHERE o.order_id IS NOT NULL) AS ordering_customers
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id;
```
→ `4 | 60 | 20`. One scan, three facts.

**34.**
```sql
SELECT round(100.0 * count(*) FILTER (WHERE r.review_id IS NULL)
             / count(DISTINCT p.product_id), 1)
FROM   products p
LEFT JOIN reviews r ON r.product_id = p.product_id;
```
→ 32.0 (8 of 25). The numerator counts NULL-extended rows (one per unreviewed
product); the denominator must count **products**, not rows (44 rows).

**35.**
```sql
SELECT o.order_id, o.order_date, o.status,
       DATE '2025-07-07' - o.order_date AS age_days
FROM   orders o
LEFT JOIN payments pay ON pay.order_id = o.order_id
WHERE  pay.payment_id IS NULL
  AND  o.status = 'pending'
ORDER  BY o.order_date;
```
→ 58 (35 days), 59 (18), 60 (0).

**36.**
```sql
SELECT COALESCE(c.country, s.country)  AS country,
       count(DISTINCT c.customer_id)   AS customers,
       count(DISTINCT s.supplier_id)   AS suppliers
FROM   customers c
FULL JOIN suppliers s ON s.country = c.country
GROUP  BY 1
ORDER  BY 1;
```
→ 21 countries (19 customer countries + Poland and Taiwan). `DISTINCT` guards
against fan-out: Germany's supplier appears on four rows, one per German
customer.

**37.**
```sql
SELECT CASE WHEN c.customer_id IS NULL THEN 'employee only'
            WHEN e.employee_id IS NULL THEN 'customer only'
            ELSE 'both'
       END AS who,
       count(*)
FROM   customers c
FULL JOIN employees e ON e.first_name = c.first_name
                     AND e.last_name  = c.last_name
GROUP  BY 1
ORDER  BY 1;
```
→ both 1, customer only 23, employee only 11.

**38.**
```sql
SELECT c.first_name, c.last_name AS customer_last, e.last_name AS employee_last
FROM   customers c
JOIN   employees e ON e.first_name = c.first_name
ORDER  BY 1;
```
→ Fatima, Grace, Sofia (different surnames) and Tom (Becker both). An inner join
is enough — "shared" means matched on both sides.

**39.**
```sql
SELECT o.order_id, o.shipping_city, c.city
FROM   orders o
LEFT JOIN customers c ON c.customer_id = o.customer_id
                     AND c.city = o.shipping_city
WHERE  c.customer_id IS NULL
ORDER  BY o.order_id;
```
→ order 22 (Lyon). The join condition includes both the key and the city
comparison; an order whose customer lives in the shipping city matches, the
rest don't. Note `c.city` shows `␀` here not because Marie has no city (she
doesn't) but because the row is NULL-extended — it would be `␀` either way.

**40.**
```sql
SELECT p.product_name
FROM   products p
LEFT JOIN reviews r ON r.product_id = p.product_id
WHERE  r.review_id IS NULL
  AND  p.stock_quantity > 0
ORDER  BY p.price DESC;
```
→ Tablet 10, Smart Watch, Bluetooth Speaker, The Pragmatic Programmer, Laptop
Stand.

**41.**
```sql
SELECT r.review_id, r.product_id, r.customer_id
FROM   reviews r
LEFT JOIN order_items oi ON oi.product_id = r.product_id
WHERE  oi.order_item_id IS NULL;
```
→ 0 rows: every reviewed product has sold at least once. The stronger check —
"was the product bought **by this reviewer**?" — needs `orders` for the customer,
a third table (Day 30).

**42.**
```sql
SELECT c.customer_id, count(r.review_id)
FROM   customers c
LEFT JOIN reviews r ON r.customer_id = c.customer_id
GROUP  BY c.customer_id
HAVING count(r.review_id) = 0
ORDER  BY 1;
```
→ the same 8 customers.

**43.**
```sql
SELECT c.loyalty_tier,
       round(100.0 * count(DISTINCT c.customer_id) FILTER (WHERE o.order_id IS NULL)
             / count(DISTINCT c.customer_id), 1) AS pct_never_ordered
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP  BY c.loyalty_tier
ORDER  BY c.loyalty_tier NULLS LAST;
```
→ bronze 28.6, gold 0.0, platinum 0.0, silver 0.0, `␀` 50.0. Divide by distinct
**customers**, not rows — a gold customer with six orders is one customer.

**44.**
```sql
SELECT p.product_id, p.product_name
FROM   products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
WHERE  oi.order_item_id IS NULL
ORDER  BY p.product_id;
-- then, separately:
SELECT p.product_id, p.product_name
FROM   products p
LEFT JOIN reviews r ON r.product_id = p.product_id
WHERE  r.review_id IS NULL
ORDER  BY p.product_id;
```
→ The ids in both lists: 6, 16, 25. Doing it in one query needs two left joins
(Day 30) — or intersecting the two results (Day 33).

**45.**
```sql
SELECT e.employee_id, e.first_name, count(o.order_id) AS orders
FROM   employees e
LEFT JOIN orders o ON o.employee_id = e.employee_id
WHERE  e.department = 'Sales'
GROUP  BY e.employee_id
ORDER  BY orders DESC;

SELECT e.employee_id, e.first_name
FROM   employees e
LEFT JOIN orders o ON o.employee_id = e.employee_id
WHERE  e.department = 'Sales'
  AND  o.order_id IS NULL;
```
→ Only **one** Sales employee took no orders — Marcus Webb. The question's
"four" was wrong; the query corrected it. Trust the data over the question.

### Section C

**46.**
```sql
SELECT c.first_name, count(o.order_id)
FROM   customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
                  AND o.status IN ('cancelled', 'returned')
GROUP  BY c.customer_id
HAVING count(o.order_id) > 0
ORDER  BY 1;
```
→ Ahmed, Laura, Liu, Olivia, Peter — 1 each. (An inner join would be simpler
here; the left join plus `HAVING > 0` is equivalent.)

**47.** 44 (36 reviews + 8 unreviewed products).

**48.**
```sql
SELECT status,
       count(*) FILTER (WHERE shipping_cost = 0),
       round(avg(shipping_cost), 2)
FROM   orders
GROUP  BY ROLLUP (status)
ORDER  BY GROUPING(status), status;
```
→ 7 rows; total `10 | 5.91`.

**49.**
```sql
SELECT category_id, string_agg(DISTINCT supplier_id::text, ',')
FROM   products
GROUP  BY category_id
ORDER  BY 1;
```
→ category 1: `1,2,6`. (With `DISTINCT`, the `ORDER BY` inside the aggregate
may only use the aggregated expression — Day 23.)

**50.**
```sql
SELECT customer_id, count(*)
FROM   orders
GROUP  BY customer_id
HAVING count(*) = 1
ORDER  BY 1;
```
→ 7, 8, 15, 21, 24.

**51.**
```sql
SELECT first_name, last_name
FROM   customers
WHERE  last_name LIKE '%''%' OR last_name LIKE '%-%';
```
→ Michael O'Connor, Fatima Al-Sayed.

**52.**
```sql
SELECT product_name, price
FROM   products
WHERE  price NOT BETWEEN 50 AND 500
ORDER  BY price;
```
→ 11 rows.

### Section D

**53.**
```sql
SELECT c.customer_id, c.first_name
FROM   orders o
RIGHT JOIN customers c ON c.customer_id = o.customer_id
WHERE  o.order_id IS NULL;
```
→ the same four customers. Nobody writes it because the table whose rows you
want (`customers`) is buried on the right; the reader has to work out which side
is preserved before they can understand the `WHERE`.

**54.** The left join attaches **all** of a customer's orders. A customer who
ordered in both 2024 and 2025 has at least one pre-2025 row, which satisfies
`o.order_date < '2025-01-01'` — so they're included even though they *did*
order in 2025. Customer 1 (Anna: orders in 2024 and 2025) is wrongly included.
The fix is the Part 3 pattern: the 2025 condition in `ON`, `o.order_id IS NULL`
in `WHERE`.

**55.**
```sql
SELECT pay.payment_id, pay.order_id, o.status
FROM   payments pay
JOIN   orders o ON o.order_id = pay.order_id
WHERE  o.status = 'cancelled';
```
→ 0 rows: cancelled orders 4, 14 and 35 were never paid (Part 1). It's an inner
join, not an anti-join — the "something is wrong" case is a **match**, not a
missing one. The check's job is to stay silent; the day it returns a row, a
customer has been charged for a cancelled order.

**56.**
```sql
SELECT DISTINCT COALESCE(c.country, s.country) AS country,
       CASE WHEN c.country IS NULL THEN 'suppliers only'
            WHEN s.country IS NULL THEN 'customers only'
            ELSE 'customers and suppliers'
       END AS status
FROM   customers c
FULL JOIN suppliers s ON s.country = c.country
ORDER  BY 2, 1;
```
→ 21 rows: 4 `customers and suppliers`, 15 `customers only`, 2 `suppliers
only`. `DISTINCT` removes the repeats caused by several customers in one
country. (`GROUP BY` the two expressions would work too.)

---

## Day 29 Checklist

- [ ] I can write the anti-join `LEFT JOIN … WHERE b.pk IS NULL` from memory
- [ ] **I test the right table's primary key, never a nullable data column**
- [ ] I put an anti-join's subset condition in `ON`
- [ ] I know `JOIN` + `DISTINCT` is a semi-join done the long way
- [ ] I can name four ways to write an anti-join
- [ ] I can predict a full join's row count (matched + unmatched left +
      unmatched right)
- [ ] I merge a full join's keys with `COALESCE`
- [ ] I can write a reconciliation query with `WHERE a.pk IS NULL OR b.pk IS NULL`
- [ ] I know `FULL JOIN` needs an equality-style condition in PostgreSQL
- [ ] I know `NULL` join keys never match anything
- [ ] I know MySQL has no `FULL OUTER JOIN`

---

## What's next

**Day 30 — Multi-table joins.** Three, four, five tables in one query:
customer → order → order line → product → category. Chaining joins is just
repetition — but it's also where **fan-out** stops being a warning and starts
producing wrong revenue numbers. You'll join two "many" tables to one parent,
watch the counts explode, and learn to recognise it on sight.
