# Day 30 — Multi-Table Joins

> **Phase** 4 · Joins & Set Operations
> **Level** Confident Beginner
> **Time** 120–150 minutes
> **Prerequisites** Days 01–29
> **New concepts** Chaining three, four and five tables · join paths through junction tables · each `ON` may reference any earlier table · predicting a chain's row count · the inner-join-after-left-join trap · keeping outer joins outer down a chain · parenthesised (nested) joins · fan-out: one parent, two independent children · why `count(DISTINCT)` is a band-aid and `sum(DISTINCT)` is a bug · checking a joined total against a single-table total

---

## Why this matters

Real questions cross several tables. "Revenue per customer" needs `customers`,
`orders` and `order_items`. "Revenue per category" needs `order_items`,
`products` and `categories` — and `orders` too, if cancelled orders shouldn't
count. Microsoft has asked candidates for "total production cost by region" over
three joined tables; Google's "flagged content by place category" needs three.

Syntactically, a five-table join is just a two-table join repeated four times.
The hard part — and the reason this day exists — is that every extra table is
another chance to **multiply rows without noticing**. Today you'll produce
confidently wrong revenue figures on purpose, so you recognise them forever.

---

## Part 1 — Chaining joins

Yesterday's wall: revenue per customer **name**. Revenue lives in `order_items`,
names live in `customers`, and the only link between them is `orders`:

```
customers ──< orders ──< order_items
```

So the query walks the path, one `JOIN` per step:

```sql
SELECT c.customer_id, c.first_name, c.last_name,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS revenue
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
GROUP  BY c.customer_id
ORDER  BY revenue DESC
LIMIT  5;
```

```
 customer_id | first_name | last_name | revenue
-------------+------------+-----------+---------
           3 | Emily      | Carter    | 5624.98
          20 | Fatima     | Al-Sayed  | 4854.10
           6 | James      | Wilson    | 4494.21
          19 | Michael    | O'Connor  | 3612.39
          10 | Olivia     | Brown     | 3193.10
(5 rows)
```

**What happened.** Joins are evaluated left to right, conceptually:

1. `customers JOIN orders` builds (customer, order) rows — 60 of them.
2. That result `JOIN order_items` attaches each order's lines — 105 rows.
3. `GROUP BY` collapses the 105 line-level rows into one per customer.

**The rule:** each `JOIN … ON` adds one table to everything built so far, and
its `ON` clause can refer to **any table already in the chain**, not just the
one immediately before it.

### Five tables

```sql
SELECT o.order_id, c.first_name, p.product_name, cat.category_name, oi.quantity
FROM   orders o
JOIN   customers   c   ON c.customer_id   = o.customer_id
JOIN   order_items oi  ON oi.order_id     = o.order_id
JOIN   products    p   ON p.product_id    = oi.product_id
JOIN   categories  cat ON cat.category_id = p.category_id
WHERE  o.order_id IN (13, 30)
ORDER  BY o.order_id, p.product_name;
```

```
 order_id | first_name |    product_name     | category_name | quantity
----------+------------+---------------------+---------------+----------
       13 | Michael    | Laptop Pro 14       | Laptops       |        1
       13 | Michael    | Mechanical Keyboard | Accessories   |        1
       13 | Michael    | Wireless Mouse      | Accessories   |        1
       30 | Tom        | Laptop Stand        | Accessories   |        1
       30 | Tom        | Mechanical Keyboard | Accessories   |        1
       30 | Tom        | USB-C Hub           | Accessories   |        1
       30 | Tom        | Wireless Mouse      | Accessories   |        1
(7 rows)
```

Read the chain as a path on the ER diagram: order → its customer; order → its
lines; line → its product; product → its category. Draw the path before you
write the query, and each `ON` writes itself.

### Predicting a chain's row count

Follow the path and ask, at each step, "does this multiply rows, keep them, or
drop some?":

| Step | Direction | Effect on rows |
|---|---|---|
| `orders` | start | 60 |
| `JOIN customers` | many → one, mandatory | stays 60 |
| `JOIN order_items` | one → many | becomes 105 (one per line) |
| `JOIN products` | many → one, mandatory | stays 105 |
| `JOIN categories` | many → one, mandatory | stays 105 |

`SELECT count(*)` over the unfiltered five-table join returns **105**. The grain
of the result — what one row represents — is set by the most detailed table in
the path: here, **one row per order line**. Everything else is just extra
columns.

> **Habit: before running a multi-table join, say its grain out loud.** "One row
> per order line." If you then `sum` a column that belongs to a coarser grain
> (an order's shipping cost, a customer's anything), you're about to
> double-count.

### Revenue per category, excluding lost orders

```sql
SELECT cat.category_name,
       count(DISTINCT o.order_id) AS orders,
       sum(oi.quantity)           AS units,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS revenue
FROM   order_items oi
JOIN   orders     o   ON o.order_id      = oi.order_id
JOIN   products   p   ON p.product_id    = oi.product_id
JOIN   categories cat ON cat.category_id = p.category_id
WHERE  o.status NOT IN ('cancelled', 'returned')
GROUP  BY cat.category_name
ORDER  BY revenue DESC;
```

```
 category_name | orders | units | revenue
---------------+--------+-------+----------
 Laptops       |     12 |    13 | 16547.20
 Phones        |      6 |     7 |  5923.20
 Electronics   |     14 |    21 |  4859.20
 Furniture     |      4 |     7 |  2468.10
 Accessories   |     17 |    34 |  1649.66
 Kitchen       |      9 |    16 |  1416.84
 Programming   |      8 |    20 |   876.75
(7 rows)
```

`orders` joins in for one reason: its `status`. Tables often join into a
query purely to filter by, or group by, one of their columns.

Notice `count(DISTINCT o.order_id)`: the grain is order lines, and an order
containing two accessories (a mouse *and* a keyboard, say) appears on two
Accessories lines. Counting orders per category at line grain needs
`DISTINCT`. That's legitimate
here; Part 4 shows when it isn't.

---

## Part 2 — Outer joins in a chain

Revenue per customer, **including the four who never ordered**. Yesterday's
reflex says `LEFT JOIN`:

```sql
SELECT count(*)
FROM   customers c
LEFT JOIN orders o       ON o.customer_id = c.customer_id
JOIN      order_items oi ON oi.order_id   = o.order_id;         -- 105
```

105 rows — and the four never-orderers are gone again. Why?

1. `customers LEFT JOIN orders` gives 64 rows, including 4 NULL-extended ones
   with `o.order_id = NULL`.
2. That result `INNER JOIN order_items ON oi.order_id = o.order_id`. For the
   four NULL-extended rows, `oi.order_id = NULL` is never true, so the **inner**
   join drops them.

An inner join later in the chain undoes an outer join earlier in the chain —
the same effect as Day 28's `WHERE` trap, arriving by a different road.

> **Rule: once a chain goes outer, every later join that hangs off the optional
> side must be outer too.**

```sql
SELECT count(*)
FROM   customers c
LEFT JOIN orders o       ON o.customer_id = c.customer_id
LEFT JOIN order_items oi ON oi.order_id   = o.order_id;         -- 109
```

105 real lines + 4 never-orderers = 109. And the report:

```sql
SELECT c.customer_id, c.first_name,
       COALESCE(round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2), 0) AS revenue
FROM   customers c
LEFT JOIN orders o       ON o.customer_id = c.customer_id
LEFT JOIN order_items oi ON oi.order_id   = o.order_id
GROUP  BY c.customer_id
ORDER  BY revenue, c.customer_id
LIMIT  6;
```

```
 customer_id | first_name | revenue
-------------+------------+---------
          13 | Daniel     |       0
          18 | Nina       |       0
          22 | Hannah     |       0
          23 | Arjun      |       0
           7 | Marie      |   79.99
          24 | Chloe      |  100.00
(6 rows)
```

### Parenthesised joins

There's a second way: join `orders` to `order_items` **first**, as a unit, and
left-join customers to that unit:

```sql
SELECT count(*)
FROM   customers c
LEFT JOIN (orders o JOIN order_items oi ON oi.order_id = o.order_id)
       ON o.customer_id = c.customer_id;                         -- 109
```

The parentheses change the order of evaluation: "orders with their lines" is
built by an inner join, and then customers are preserved against it. Same 109
rows here. The difference shows up when the inner part should genuinely be
inner — for example, "every customer, with their orders **that have at least one
discounted line**". Parenthesised joins are rare in everyday code but common in
generated SQL and in some interview answers; read them from the inside out.

### Mixing inner joins onto the preserved side is fine

Only joins that hang off the **optional** side are affected. A lookup on the
*preserved* table can stay inner, as long as that lookup always matches:

```sql
SELECT p.product_name, cat.category_name, s.supplier_name
FROM   products p
JOIN   categories cat ON cat.category_id = p.category_id    -- every product has one
LEFT JOIN suppliers s ON s.supplier_id   = p.supplier_id    -- product 25 has none
ORDER  BY p.product_id;
```

→ 25 rows. Swap the second join to inner and you lose the webcam (24 rows).

---

## Part 3 — Fan-out: the bug that inflates revenue

### One parent, one child — a parent column summed at child grain

```sql
SELECT sum(shipping_cost) FROM orders;                                   -- 354.36
```

```sql
SELECT sum(o.shipping_cost)
FROM   orders o
JOIN   order_items oi ON oi.order_id = o.order_id;                       -- 602.58
```

Same orders, same shipping, **70% more money**. The join made the grain "one
row per line", so an order with four lines has its shipping cost on four rows,
and `sum` adds all four. Day 27 warned about it; this is what it costs.

Look at one order:

```sql
SELECT count(*), sum(o.shipping_cost)
FROM   orders o
JOIN   order_items oi ON oi.order_id = o.order_id
WHERE  o.order_id = 30;
```

```
 count |  sum
-------+-------
     4 | 19.96
(1 row)
```

Order 30's shipping was 4.99. The join says 19.96.

### "Just add `DISTINCT`" — and why that's worse

```sql
SELECT sum(DISTINCT o.shipping_cost)
FROM   orders o
JOIN   order_items oi ON oi.order_id = o.order_id;                       -- 114.66
```

Now it's far too **low**. `sum(DISTINCT x)` adds each distinct *value* once. Nine
orders shipped to Germany at 4.99 each contribute 4.99 **in total**, not 44.91.
`DISTINCT` removes duplicate values, not duplicate *rows of the same order* —
it has no idea which 4.99 belongs to which order. **`sum(DISTINCT)` is almost
never correct on money.**

`count(DISTINCT o.order_id)` *is* safe, because the order id is unique per order
— which is why Part 1 used it. The difference: counting distinct **keys** is
reliable; summing distinct **values** is not.

### One parent, two independent children — the classic explosion

"For each customer: number of orders and number of reviews."

```sql
SELECT c.customer_id, c.first_name,
       count(o.order_id)  AS orders,
       count(r.review_id) AS reviews
FROM   customers c
LEFT JOIN orders  o ON o.customer_id = c.customer_id
LEFT JOIN reviews r ON r.customer_id = c.customer_id
WHERE  c.customer_id IN (1, 3, 7, 13)
GROUP  BY c.customer_id
ORDER  BY c.customer_id;
```

```
 customer_id | first_name | orders | reviews
-------------+------------+--------+---------
           1 | Anna       |     24 |      24
           3 | Emily      |     35 |      35
           7 | Marie      |      1 |       0
          13 | Daniel     |      0 |       0
(4 rows)
```

Anna has 6 orders and 4 reviews, not 24 and 24. Orders and reviews both hang
off `customers`, but **not off each other**, so the join has no way to pair
"this review with that order" — it pairs every one of Anna's orders with every
one of her reviews: 6 × 4 = 24 rows, and both counts see 24.

```
customers ──< orders
     └──────< reviews        ← two independent "many" branches
```

> **Rule: joining two independent one-to-many children of the same parent
> multiplies them. Each child's aggregates are then wrong.**

The band-aid:

```sql
SELECT c.customer_id, c.first_name,
       count(DISTINCT o.order_id)  AS orders,
       count(DISTINCT r.review_id) AS reviews
FROM   customers c
LEFT JOIN orders  o ON o.customer_id = c.customer_id
LEFT JOIN reviews r ON r.customer_id = c.customer_id
WHERE  c.customer_id IN (1, 3, 7, 13)
GROUP  BY c.customer_id
ORDER  BY c.customer_id;
```

```
 customer_id | first_name | orders | reviews
-------------+------------+--------+---------
           1 | Anna       |      6 |       4
           3 | Emily      |      7 |       5
           7 | Marie      |      1 |       0
          13 | Daniel     |      0 |       0
(4 rows)
```

Correct numbers — for **counts**, because they count distinct keys. But the
database still built 24 rows for Anna and 35 for Emily to throw most of them
away; on real data that's millions of wasted rows. And it can't fix a **sum**
(Part 3's `sum(DISTINCT)` problem). The real fix — aggregate each child
separately, *then* join the results — needs subqueries or CTEs, and it's the
whole subject of Day 34.

### Fan-out across payments and lines

Money has two children too: an order's lines (what was bought) and its payments
(what was paid).

```sql
SELECT o.order_id, count(*) AS rows_, sum(pay.amount) AS summed_payments
FROM   orders o
JOIN   order_items oi  ON oi.order_id  = o.order_id
JOIN   payments    pay ON pay.order_id = o.order_id
WHERE  o.order_id IN (3, 8, 30)
GROUP  BY o.order_id
ORDER  BY o.order_id;
```

```
 order_id | rows_ | summed_payments
----------+-------+-----------------
        3 |     3 |          373.32
        8 |     2 |          408.98
       30 |     4 |          859.80
(3 rows)
```

The true payment totals are 124.44, 408.98 and 214.95. Order 3's single payment
was counted once per line (3 ×); order 30's four times. Order 8 *looks* right —
but only by coincidence: it has one line and two payment rows, so each payment
appears once. Wrong queries are sometimes right on some rows; that's what makes
fan-out survive testing.

Across the whole table: joining lines and captured payments to orders reports
**60,504.92** paid. The real captured total, from `payments` alone, is
**34,326.38**.

> **The defence: check the total.** After any multi-table aggregate, compute the
> same total from the single table that owns the column. `sum(amount)` from
> `payments` alone; `sum(shipping_cost)` from `orders` alone. If the joined
> version differs, you have fan-out. Day 20's habit, now essential.

---

## Part 4 — Worked examples

### Who bought what: through the junction table

Every product customer 19 has ever bought — customer ↔ product is many-to-many,
through `orders` and `order_items`:

```sql
SELECT DISTINCT c.first_name, p.product_name
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
JOIN   products p     ON p.product_id  = oi.product_id
WHERE  c.customer_id = 19
ORDER  BY p.product_name;
```

→ 9 products. `DISTINCT` because a customer who bought the same product in two
orders would otherwise appear twice.

### Reviews by people who never bought the product

A classic data-quality and fraud check — a review should come from a buyer.
"Bought" means: some order of **this customer** contains **this product**, which
is a match on *two* columns across the `orders`/`order_items` pair. The nested
join expresses it cleanly:

```sql
SELECT r.review_id, r.customer_id, r.product_id
FROM   reviews r
LEFT JOIN (orders o JOIN order_items oi ON oi.order_id = o.order_id)
       ON o.customer_id = r.customer_id
      AND oi.product_id = r.product_id
WHERE  oi.order_item_id IS NULL
ORDER  BY r.review_id;
```

```
 review_id | customer_id | product_id
-----------+-------------+------------
        21 |          12 |          9
(1 row)
```

Review 21: Ingrid Nilsson (12) reviewed the USB-C Hub (9) — five stars, "one
cable for everything" — and has never bought one. An anti-join (Day 29) against
a two-table unit. In a real shop, that review gets flagged for moderation.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Not knowing the grain of a chain | Wrong sums | Say "one row per …" before you aggregate |
| 2 | Summing a parent column at child grain | Double counting (shipping 602.58 vs 354.36) | Aggregate at the right grain (Day 34) |
| 3 | `sum(DISTINCT money)` | Different orders with equal amounts merge | Never; fix the grain instead |
| 4 | Two independent children of one parent | Rows multiply; every count/sum is inflated | Aggregate each child separately (Day 34) |
| 5 | `count(DISTINCT)` as the permanent fix | Correct counts, huge wasted work, can't fix sums | Use it knowingly; prefer pre-aggregation |
| 6 | Inner join after a left join on the optional side | Outer join silently becomes inner | Keep the chain outer, or parenthesise |
| 7 | Wrong join path (e.g. joining two tables that aren't related) | Cartesian-like explosion | Follow FK arrows on the ER diagram |
| 8 | A wrong query that's right on your test row | Survives testing | Check whole-table totals |

---

## Interview angles

- **Junior** — "List every order line with customer name, product name and
  category." → A four- or five-table chain; follow the FK path.
- **Mid** — "Why is revenue doubled after adding a join to payments?" → Fan-out:
  two independent children of `orders`; each line is repeated once per payment.
  Aggregate each side before joining.
- **Mid** — "My `LEFT JOIN` stopped keeping unmatched rows when I added another
  join." → An inner join hanging off the optional side; make it a left join or
  parenthesise.
- **Mid** — "Would `SELECT DISTINCT` fix the duplicate rows?" → It hides the
  symptom; the numbers inside aggregates are still multiplied, and `sum(DISTINCT)`
  is wrong for money. Fix the grain.
- **Senior** — "Does the order you write joins in matter for performance?" → For
  inner joins, no: the planner reorders them (up to `join_collapse_limit`,
  default 8 tables) using cost estimates. Outer joins constrain reordering. Above
  the limit, written order starts to matter; above `geqo_threshold` the genetic
  optimizer takes over (Day 78).
- **Senior** — "How would you catch fan-out in a data pipeline automatically?" →
  Reconciliation tests: assert that joined totals equal source-table totals, and
  that the row count of a many → one enrichment equals the row count of the
  many side.

### 🏢 Reported in real interviews

- **Google** (reported) — *"Which place categories have the most user-generated
  content flagged 'off-topic'?"* — the three-table version promised on Day 27:
  ```sql
  SELECT cat.category_name, count(*) AS low_ratings
  FROM   reviews r
  JOIN   products   p   ON p.product_id    = r.product_id
  JOIN   categories cat ON cat.category_id = p.category_id
  WHERE  r.rating <= 2
  GROUP  BY cat.category_name
  ORDER  BY low_ratings DESC, cat.category_name;
  ```
  → Accessories, Furniture, Laptops — 1 each.
- **Microsoft** (reported) — *"Total production cost by region for one month,
  joining three tables."* Same shape as supplier revenue by supplier country
  (Section B, problem 18): facts → product → the table that holds the grouping
  attribute.
- **Uber** (reported) — *"The most used vehicle type in the past year, excluding
  cancelled rides."* A join from rides to vehicles, a status filter from the
  rides table, a group, an order and a limit. Recast: the most-bought category,
  excluding cancelled and returned orders — Part 1's category query with
  `LIMIT 1`.
- **Robinhood** (reported) — *"Top 3 cities with the most completed orders"*,
  when the city lives on the user rather than the order: now a join. (Our orders
  carry `shipping_city`, so on `shopdb` it's single-table — Day 20.)


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| planner / query plan | The part of PostgreSQL that decides *how* to run a query (which table to read first, whether to use an index, how to sort). Its decision is the **plan**; `Seq Scan`, `Sort`, `HashAggregate`, `Nested Loop` are steps in a plan. | 👀 Peek: `EXPLAIN SELECT * FROM products ORDER BY price LIMIT 5;` → a small tree `Limit → Sort → Seq Scan on products`. Read it bottom-up: read the whole table, sort it, keep 5. | Day 75 |

---

## Practice

> **Available:** everything from Days 1–29, plus joins of any number of tables,
> mixed inner/outer chains and parenthesised joins.
>
> **Not available:** self-joins, subqueries, CTEs, set operations. (Fan-out
> problems whose *real* fix needs pre-aggregation are marked; for now, use
> `count(DISTINCT …)` where it's safe and say why.)

### Section A — Drill (new concept only)

1. Every order line with the order id, customer's full name, product name and
   quantity. Predict the row count.
2. Every product with its category name and supplier name. Predict the row count
   and explain it.
3. The same, keeping the product with no supplier.
4. One- and two-star reviews with reviewer first name and product name.
5. Every order with the customer's first name and the salesperson's first name
   (`self-service` where there is none).
6. Refunded payments with the customer's name.
7. Customers (once each) who have ever bought product 1.
8. Customers (once each) who have ever bought a programming book (category 9).
9. Products (once each) ever bought by a German customer.
10. Suppliers (once each) whose products have shipped to Japan.
11. Row count of `customers JOIN orders JOIN order_items`. Why?
12. Row count of `orders JOIN order_items JOIN payments`. Work it out before
    running.
13. Row count of `customers LEFT JOIN orders LEFT JOIN payments`.
14. Row count of `products LEFT JOIN order_items LEFT JOIN reviews`. Why so big?
15. The five customers who have bought from the most distinct categories.
16. Revenue per salesperson from delivered orders only.
17. Review count and mean rating per category name.
18. Revenue per supplier country.
19. Units bought by US customers, per category.
20. Revenue per customer, including customers with none (as `0`).
21. Run `customers LEFT JOIN orders JOIN order_items` and count rows. Explain
    why the four never-orderers vanished, and fix it two ways.
22. Compute total shipping from `orders` alone, then from `orders JOIN
    order_items`. Explain the difference.
23. Now try `sum(DISTINCT o.shipping_cost)` over the same join. Explain why it's
    wrong in the other direction.
24. For customers 1, 3, 7, 13: order count and review count from one query with
    two left joins, first with `count`, then with `count(DISTINCT)`. Explain the
    first result's numbers exactly.
25. For orders 3, 8 and 30: sum of payments after joining lines and payments.
    Compare with `payments` alone and explain each row.

### Section B — Combination (with Days 01–29)

26. Revenue per month for the first half of 2024, excluding cancelled and
    returned orders.
27. Average order value (goods only) per loyalty tier. Think about the
    denominator.
28. The five products bought by the most distinct customers.
29. For Laptops and Phones: the distinct customer countries each has sold to.
30. For orders 1–5: customer, number of lines, and total due (goods + shipping).
    Check against `payments`.
31. Per salesperson: the number of distinct customer countries served, and the
    list.
32. The five most profitable products (revenue minus cost), excluding cancelled
    and returned orders.
33. Profit and margin percentage per category, highest margin first.
34. Units sold per category with a grand-total row.
35. Every product Irish customers have bought, as one list per customer.
36. For gift-card payments: which categories were bought with them, and how often.
37. Reviews by people who never bought the product, with names.
38. Order count and review count per customer, correct numbers, all 24 customers.
    (Mark: which part of this is a band-aid?)
39. For salesperson Liam: units sold per supplier.
40. Orders containing products over 10 kg, with shipping and home country.
41. The three customers who have bought the most weight in total (kg).
42. Why does `SELECT count(*), sum(o.shipping_cost) FROM orders o JOIN
    order_items oi … WHERE o.order_id = 30` return `4 | 19.96`?
43. Average rating of products per **supplier name**, including only suppliers
    whose products have reviews.
44. For each category: the number of distinct customers who bought from it.
45. Revenue per customer country and category for Germany only, with a subtotal
    per country (use `ROLLUP`).

### Section C — Recall (Days 15, 23, 27, 29)

46. (Day 29) Active customers who have never written a review.
47. (Day 28) Per category, the number of products priced over 200 — including
    categories with none.
48. (Days 21, 27) Products with a mean rating of at least 4.5.
49. (Days 15, 24) 2024 payments per quarter of `paid_at`, with a total row.
50. (Day 22) The three orders that gave the most discount money away.
51. (Day 16) The three oldest customers on 2025-07-07, with their age in years.
52. (Day 23) The median captured payment amount, rounded to 2 dp.

### Section D — Challenge

53. Write "goods value and captured payment per order" with one query joining
    both children, and show that it's wrong for at least one order. Then
    describe, in words, the two-step computation that would be right. (Day 34
    writes it.)
54. Find every review written by someone who never bought the product, **without**
    a parenthesised join — using two left joins and `GROUP BY … HAVING`.
55. Two analysts both report "orders per category" for Accessories. One says 26,
    the other says 17. Both queries run without error. Explain the difference
    with the grain, write both queries, and say which one deserves the label.
56. Predict, then verify: the row count of
    `customers c LEFT JOIN orders o … LEFT JOIN order_items oi … LEFT JOIN
    payments pay ON pay.order_id = o.order_id`.

---

## Solutions

### Section A

**1.**
```sql
SELECT o.order_id, c.first_name, c.last_name, p.product_name, oi.quantity
FROM   orders o
JOIN   customers   c  ON c.customer_id = o.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
JOIN   products    p  ON p.product_id  = oi.product_id
ORDER  BY o.order_id, p.product_name;
```
→ 105 rows: grain = order line.

**2.**
```sql
SELECT p.product_name, cat.category_name, s.supplier_name
FROM   products p
JOIN   categories cat ON cat.category_id = p.category_id
JOIN   suppliers  s   ON s.supplier_id   = p.supplier_id
ORDER  BY p.product_id;
```
→ 24 rows: both joins are many → one; the inner join to suppliers drops the
webcam.

**3.** Make the supplier join `LEFT JOIN` → 25 rows (Part 2).

**4.**
```sql
SELECT r.rating, c.first_name, p.product_name
FROM   reviews r
JOIN   customers c ON c.customer_id = r.customer_id
JOIN   products  p ON p.product_id  = r.product_id
WHERE  r.rating <= 2
ORDER  BY r.rating, p.product_name;
```
→ Carlos / Budget Laptop 15, Olivia / Office Chair, Tom / Wireless Mouse.

**5.**
```sql
SELECT o.order_id, c.first_name AS customer,
       COALESCE(e.first_name, 'self-service') AS salesperson
FROM   orders o
JOIN   customers c ON c.customer_id = o.customer_id
LEFT JOIN employees e ON e.employee_id = o.employee_id
ORDER  BY o.order_id;
```
→ 60 rows. The customer join is inner (mandatory FK); the employee join must be
left.

**6.**
```sql
SELECT pay.payment_id, pay.amount, c.first_name, c.last_name
FROM   payments pay
JOIN   orders    o ON o.order_id    = pay.order_id
JOIN   customers c ON c.customer_id = o.customer_id
WHERE  pay.status = 'refunded';
```
→ Laura Sanchez (204.49), Peter Novak (506.25).

**7.**
```sql
SELECT DISTINCT c.first_name, c.last_name
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
WHERE  oi.product_id = 1
ORDER  BY 2;
```
→ Fatima Al-Sayed, Emily Carter, Michael O'Connor, James Wilson.

**8.** As 7, plus `JOIN products p ON p.product_id = oi.product_id` and
`WHERE p.category_id = 9` → 6 customers.

**9.**
```sql
SELECT DISTINCT p.product_name
FROM   products p
JOIN   order_items oi ON oi.product_id  = p.product_id
JOIN   orders o       ON o.order_id     = oi.order_id
JOIN   customers c    ON c.customer_id  = o.customer_id
WHERE  c.country = 'Germany'
ORDER  BY 1;
```
→ 11 products.

**10.**
```sql
SELECT DISTINCT s.supplier_name
FROM   suppliers s
JOIN   products p     ON p.supplier_id  = s.supplier_id
JOIN   order_items oi ON oi.product_id  = p.product_id
JOIN   orders o       ON o.order_id     = oi.order_id
WHERE  o.shipping_country = 'Japan'
ORDER  BY 1;
```
→ Pacific Components, Quantum Peripherals.

**11.** 105. Many → one (orders → customers) keeps 60; one → many (orders →
lines) makes it one row per line.

**12.** 100. Start from 105 lines. Drop the 7 lines belonging to the 6 unpaid
orders (order 60 has 2 lines) → 98. Orders 8 and 23 have one line and two
payment rows each → +2. Total 100.

**13.** 66. `customers LEFT JOIN orders` = 64. Payments: 54 orders have ≥ 1
payment; 2 of them have 2 → +2; the 6 unpaid orders keep a NULL-extended payment
row; the 4 customers with no orders keep theirs. 60 + 2 + 4 = 66.

**14.** 206. Each product's lines are multiplied by its reviews. A product with 6
lines and 4 reviews (Laptop Pro 14) produces 24 rows. Products with no reviews
keep their lines (× 1 NULL-extended review), and so on. Two independent children
of `products`: Part 3's explosion.

**15.**
```sql
SELECT c.first_name, c.last_name, count(DISTINCT p.category_id) AS categories
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
JOIN   products p     ON p.product_id  = oi.product_id
GROUP  BY c.customer_id
ORDER  BY categories DESC, c.customer_id
LIMIT  5;
```
→ Emily (5), Olivia (4), Grace (4), Anna (3), Rajesh (3). `count(DISTINCT key)`
at line grain — safe.

**16.**
```sql
SELECT e.first_name, e.last_name,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS revenue
FROM   employees e
JOIN   orders o       ON o.employee_id = e.employee_id
JOIN   order_items oi ON oi.order_id   = o.order_id
WHERE  o.status = 'delivered'
GROUP  BY e.employee_id
ORDER  BY revenue DESC;
```
→ Lucia 9569.93, Liam 7411.53, Omar 6697.07, Tom 4310.54. (Tom takes the most
orders but sells the cheapest things.)

**17.**
```sql
SELECT cat.category_name, count(r.review_id) AS reviews, round(avg(r.rating), 2) AS avg_rating
FROM   categories cat
JOIN   products p ON p.category_id = cat.category_id
JOIN   reviews  r ON r.product_id  = p.product_id
GROUP  BY cat.category_name
ORDER  BY avg_rating DESC;
```
→ Programming 4.50 … Furniture 3.67.

**18.**
```sql
SELECT s.country,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS revenue
FROM   suppliers s
JOIN   products p     ON p.supplier_id = s.supplier_id
JOIN   order_items oi ON oi.product_id = p.product_id
GROUP  BY s.country
ORDER  BY revenue DESC;
```
→ Germany 16604.40, Taiwan 12277.20, Poland, China, Sweden, India.

**19.**
```sql
SELECT cat.category_name, sum(oi.quantity) AS units
FROM   customers c
JOIN   orders o        ON o.customer_id   = c.customer_id
JOIN   order_items oi  ON oi.order_id     = o.order_id
JOIN   products p      ON p.product_id    = oi.product_id
JOIN   categories cat  ON cat.category_id = p.category_id
WHERE  c.country = 'USA'
GROUP  BY cat.category_name
ORDER  BY units DESC;
```
→ Programming 6, Laptops 3, then Accessories, Furniture, Kitchen (1 each).

**20.** Part 2's report without the `LIMIT` → 24 rows, from Emily (5624.98) down
to four zeros.

**21.** 105 rows. The inner join to `order_items` rejects the four NULL-extended
rows, because `oi.order_id = NULL` is never true. Fix 1: make it `LEFT JOIN
order_items`. Fix 2: `LEFT JOIN (orders o JOIN order_items oi ON …) ON
o.customer_id = c.customer_id`. Both → 109.

**22.** 354.36 versus 602.58: each order's shipping is repeated once per line.

**23.** 114.66: `DISTINCT` keeps one copy of each distinct shipping *value* across
all orders — 4.99 once, though nine German orders paid it. It fixes nothing and
breaks everything else.

**24.** Plain `count`: Anna 24/24, Emily 35/35, Marie 1/0, Daniel 0/0. Anna has 6
orders × 4 reviews = 24 joined rows; Emily 7 × 5 = 35; Marie 1 × (no reviews → 1
NULL-extended) = 1 row, in which `o.order_id` is set and `r.review_id` is `NULL`.
With `count(DISTINCT)`: 6/4, 7/5, 1/0, 0/0 — correct.

**25.** Part 3: 373.32 (true 124.44, 3 lines), 408.98 (true 408.98 — one line,
so no repetition; the two payment rows are real), 859.80 (true 214.95, 4 lines).

### Section B

**26.**
```sql
SELECT date_trunc('month', o.order_date)::date AS month,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS revenue
FROM   orders o
JOIN   order_items oi ON oi.order_id = o.order_id
WHERE  o.status NOT IN ('cancelled', 'returned')
  AND  o.order_date < '2024-07-01'
GROUP  BY 1
ORDER  BY 1;
```
→ 6 rows, March 2024 highest (3967.02).

**27.**
```sql
SELECT c.loyalty_tier,
       count(DISTINCT o.order_id) AS orders,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct))
             / count(DISTINCT o.order_id), 2) AS avg_order_value
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
GROUP  BY c.loyalty_tier
ORDER  BY avg_order_value DESC;
```
→ platinum 839.76, gold 691.90, bronze 580.59, `␀` 522.65, silver 332.35.
`avg(line_total)` would be the average **line**, not the average **order** —
the grain again. Sum of lines ÷ distinct orders is right.

**28.**
```sql
SELECT p.product_name, count(DISTINCT o.customer_id) AS buyers
FROM   products p
JOIN   order_items oi ON oi.product_id = p.product_id
JOIN   orders o       ON o.order_id    = oi.order_id
GROUP  BY p.product_id
ORDER  BY buyers DESC, p.product_name
LIMIT  5;
```
→ USB-C Hub 6, Blender 500W 5, Wireless Mouse 5, Bluetooth Speaker 4, Clean Code 4.

**29.**
```sql
SELECT cat.category_name,
       string_agg(DISTINCT c.country, ', ' ORDER BY c.country) AS countries
FROM   categories cat
JOIN   products p     ON p.category_id = cat.category_id
JOIN   order_items oi ON oi.product_id = p.product_id
JOIN   orders o       ON o.order_id    = oi.order_id
JOIN   customers c    ON c.customer_id = o.customer_id
WHERE  cat.category_name IN ('Laptops', 'Phones')
GROUP  BY cat.category_name;
```
→ Laptops: 8 countries; Phones: 6.

**30.**
```sql
SELECT o.order_id, c.first_name,
       count(oi.order_item_id) AS lines,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) + o.shipping_cost AS total_due
FROM   orders o
JOIN   customers c    ON c.customer_id = o.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
WHERE  o.order_id <= 5
GROUP  BY o.order_id, c.first_name
ORDER  BY o.order_id;
```
→ 154.96, 1854.04, 124.44, 258.99, 1031.98. Orders 1, 2, 3 and 5 match their
payments exactly; order 4 was cancelled and never paid. Adding `o.shipping_cost`
**once**, outside the `sum`, is what makes it right — `sum(… + o.shipping_cost)`
would add it per line.

**31.**
```sql
SELECT e.first_name AS salesperson,
       count(DISTINCT c.country) AS countries,
       string_agg(DISTINCT c.country, ', ' ORDER BY c.country)
FROM   employees e
JOIN   orders o    ON o.employee_id = e.employee_id
JOIN   customers c ON c.customer_id = o.customer_id
GROUP  BY e.employee_id
ORDER  BY countries DESC;
```
→ Lucia 7, Liam 6, Omar 5, Tom 4.

**32.**
```sql
SELECT p.product_name,
       round(sum(oi.quantity * (oi.unit_price * (1 - oi.discount_pct) - p.cost)), 2) AS profit
FROM   products p
JOIN   order_items oi ON oi.product_id = p.product_id
JOIN   orders o       ON o.order_id    = oi.order_id
WHERE  o.status NOT IN ('cancelled', 'returned')
GROUP  BY p.product_id
ORDER  BY profit DESC
LIMIT  5;
```
→ Laptop Pro 14 2709.15, Smartphone X 1096.10, Laptop Air 13 842.05, Smart Watch
623.00, Standing Desk 537.00. (Uses today's `cost`; historical cost isn't
recorded — a real limitation worth saying out loud.)

**33.**
```sql
SELECT cat.category_name,
       round(sum(oi.quantity * (oi.unit_price * (1 - oi.discount_pct) - p.cost)), 2) AS profit,
       round(100 * sum(oi.quantity * (oi.unit_price * (1 - oi.discount_pct) - p.cost))
                 / sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 1) AS margin_pct
FROM   categories cat
JOIN   products p     ON p.category_id = cat.category_id
JOIN   order_items oi ON oi.product_id = p.product_id
GROUP  BY cat.category_name
ORDER  BY margin_pct DESC;
```
→ Accessories 56.6% … Laptops 24.7%. Laptops make the most profit and the
thinnest margin.

**34.**
```sql
SELECT CASE WHEN GROUPING(cat.category_name) = 1 THEN 'ALL' ELSE cat.category_name END AS category,
       sum(oi.quantity) AS units
FROM   categories cat
JOIN   products p     ON p.category_id = cat.category_id
JOIN   order_items oi ON oi.product_id = p.product_id
GROUP  BY ROLLUP (cat.category_name)
ORDER  BY GROUPING(cat.category_name), units DESC;
```
→ 8 rows; ALL 123 (every unit ever ordered, including cancelled orders).

**35.**
```sql
SELECT c.first_name, c.last_name,
       string_agg(DISTINCT p.product_name, ', ' ORDER BY p.product_name)
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
JOIN   products p     ON p.product_id  = oi.product_id
WHERE  c.country = 'Ireland'
GROUP  BY c.customer_id;
```
→ Michael O'Connor, 9 products.

**36.**
```sql
SELECT pay.method, cat.category_name, count(*)
FROM   payments pay
JOIN   order_items oi ON oi.order_id    = pay.order_id
JOIN   products p     ON p.product_id   = oi.product_id
JOIN   categories cat ON cat.category_id = p.category_id
WHERE  pay.status = 'captured' AND pay.method = 'gift_card'
GROUP  BY 1, 2
ORDER  BY 3 DESC, 2;
```
→ one row: Programming, 5 lines. Every gift card in this data bought books.
(Joining `payments` straight to `order_items` on `order_id` is legal — the ON
clause can link any two columns with the same meaning, not only declared FKs.)

**37.** Part 4's query plus `JOIN customers c …` and `JOIN products p …` for
names → Ingrid, USB-C Hub.

**38.**
```sql
SELECT c.customer_id, c.first_name,
       count(DISTINCT o.order_id)  AS orders,
       count(DISTINCT r.review_id) AS reviews
FROM   customers c
LEFT JOIN orders  o ON o.customer_id = c.customer_id
LEFT JOIN reviews r ON r.customer_id = c.customer_id
GROUP  BY c.customer_id
ORDER  BY c.customer_id;
```
→ 24 rows, correct. The band-aid is the `DISTINCT`: the join still multiplies
orders by reviews before counting.

**39.**
```sql
SELECT e.first_name AS salesperson, s.supplier_name, sum(oi.quantity) AS units
FROM   employees e
JOIN   orders o       ON o.employee_id = e.employee_id
JOIN   order_items oi ON oi.order_id   = o.order_id
JOIN   products p     ON p.product_id  = oi.product_id
JOIN   suppliers s    ON s.supplier_id = p.supplier_id
WHERE  e.first_name = 'Liam'
GROUP  BY 1, 2
ORDER  BY 3 DESC, 2;
```
→ Quantum Peripherals 8, Delhi Print House 6, TechSource Global 5, Pacific
Components 3.

**40.**
```sql
SELECT o.order_id, o.shipping_country, c.country, p.product_name
FROM   orders o
JOIN   customers c    ON c.customer_id = o.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
JOIN   products p     ON p.product_id  = oi.product_id
WHERE  p.weight_kg > 10
ORDER  BY o.order_id;
```
→ 8 rows — chairs and desks.

**41.**
```sql
SELECT c.first_name, sum(oi.quantity * p.weight_kg) AS kg
FROM   customers c
JOIN   orders o       ON o.customer_id = c.customer_id
JOIN   order_items oi ON oi.order_id   = o.order_id
JOIN   products p     ON p.product_id  = oi.product_id
GROUP  BY c.customer_id
ORDER  BY kg DESC
LIMIT  3;
```
→ Ingrid 71.800, Olivia 57.670, Emily 36.900.

**42.** Order 30 has four lines, so its single `shipping_cost` (4.99) appears on
four rows: 4 × 4.99 = 19.96.

**43.**
```sql
SELECT s.supplier_name, count(r.review_id) AS reviews, round(avg(r.rating), 2) AS avg_rating
FROM   suppliers s
JOIN   products p ON p.supplier_id = s.supplier_id
JOIN   reviews  r ON r.product_id  = p.product_id
GROUP  BY s.supplier_id
ORDER  BY avg_rating DESC;
```
→ 6 suppliers, all with reviews.

**44.**
```sql
SELECT cat.category_name, count(DISTINCT o.customer_id) AS customers
FROM   categories cat
JOIN   products p     ON p.category_id = cat.category_id
JOIN   order_items oi ON oi.product_id = p.product_id
JOIN   orders o       ON o.order_id    = oi.order_id
GROUP  BY cat.category_name
ORDER  BY customers DESC;
```
→ 7 rows.

**45.**
```sql
SELECT c.country, cat.category_name,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS revenue
FROM   customers c
JOIN   orders o        ON o.customer_id   = c.customer_id
JOIN   order_items oi  ON oi.order_id     = o.order_id
JOIN   products p      ON p.product_id    = oi.product_id
JOIN   categories cat  ON cat.category_id = p.category_id
WHERE  c.country = 'Germany'
GROUP  BY ROLLUP (c.country, cat.category_name)
ORDER  BY c.country NULLS LAST, cat.category_name NULLS LAST;
```

### Section C

**46.**
```sql
SELECT c.customer_id, c.first_name
FROM   customers c
LEFT JOIN reviews r ON r.customer_id = c.customer_id
WHERE  r.review_id IS NULL AND c.is_active
ORDER  BY 1;
```
→ 7 customers (Peter Novak is inactive).

**47.**
```sql
SELECT cat.category_name, count(p.product_id)
FROM   categories cat
LEFT JOIN products p ON p.category_id = cat.category_id AND p.price > 200
GROUP  BY cat.category_id
ORDER  BY cat.category_id;
```
→ 10 rows; the price filter is in `ON` (Day 28).

**48.**
```sql
SELECT p.product_name, round(avg(r.rating), 2)
FROM   products p
JOIN   reviews r ON r.product_id = p.product_id
GROUP  BY p.product_id
HAVING avg(r.rating) >= 4.5
ORDER  BY 2 DESC, 1;
```
→ 8 products.

**49.**
```sql
SELECT EXTRACT(QUARTER FROM paid_at)::int AS q, count(*)
FROM   payments
WHERE  paid_at >= '2024-01-01' AND paid_at < '2025-01-01'
GROUP  BY ROLLUP (1)
ORDER  BY 1 NULLS LAST;
```
→ 13, 13, 12, 13, total 51. (`paid_at` is `timestamptz`; the quarter uses your
session time zone. No 2024 payment is near a quarter boundary, so every zone
gives the same answer.)

**50.**
```sql
SELECT order_id, round(sum(quantity * unit_price * discount_pct), 2) AS discount_given
FROM   order_items
GROUP  BY order_id
HAVING sum(quantity * unit_price * discount_pct) > 0
ORDER  BY discount_given DESC
LIMIT  3;
```
→ orders 34 (189.90), 18 (99.90), 2 (94.95).

**51.**
```sql
SELECT first_name, last_name,
       EXTRACT(YEAR FROM age(DATE '2025-07-07', birth_date))::int AS age
FROM   customers
WHERE  birth_date IS NOT NULL
ORDER  BY age DESC
LIMIT  3;
```
→ Michael O'Connor 47, James Wilson 46, Peter Novak 44.

**52.**
```sql
SELECT round((percentile_cont(0.5) WITHIN GROUP (ORDER BY amount))::numeric, 2)
FROM   payments
WHERE  status = 'captured';
```
→ 343.24.

### Section D

**53.**
```sql
SELECT o.order_id,
       round(sum(oi.quantity * oi.unit_price * (1 - oi.discount_pct)), 2) AS goods,
       sum(pay.amount) AS paid
FROM   orders o
JOIN   order_items oi  ON oi.order_id  = o.order_id
JOIN   payments    pay ON pay.order_id = o.order_id AND pay.status = 'captured'
GROUP  BY o.order_id
ORDER  BY o.order_id;
```
Order 3: goods 119.45 (right), paid 373.32 (wrong — true 124.44, counted once
per line). The right computation: first compute goods **per order** from
`order_items` alone (one row per order), and captured payments **per order** from
`payments` alone (one row per order); *then* join those two one-row-per-order
results on `order_id`. One-to-one joins can't fan out. That's Day 34.

**54.**
```sql
SELECT r.review_id, r.customer_id, r.product_id
FROM   reviews r
LEFT JOIN orders o       ON o.customer_id = r.customer_id
LEFT JOIN order_items oi ON oi.order_id   = o.order_id
                        AND oi.product_id = r.product_id
GROUP  BY r.review_id
HAVING count(oi.order_item_id) = 0
ORDER  BY r.review_id;
```
→ review 21. For each review, attach the reviewer's orders, and within those,
only lines for the reviewed product; a review with nothing attached is
unbacked.

**55.**
```sql
SELECT p.category_id, count(*) AS lines, count(DISTINCT oi.order_id) AS orders
FROM   order_items oi
JOIN   products p ON p.product_id = oi.product_id
GROUP  BY p.category_id
ORDER  BY 1;
```
→ category 10: `26 | 17`. At line grain, `count(*)` counts **lines**: an order
containing a mouse, a keyboard and a hub is three Accessories lines but one
order. 26 is "Accessories order lines"; 17 is "orders containing at least one
accessory". Only the second deserves the label "orders". The general lesson: a
number is only meaningful with its grain attached — label it.

**56.** 111. From Part 2, `customers LEFT JOIN orders LEFT JOIN order_items` is
109. Joining payments to that (on the **order**, not the line) multiplies each
line of orders 8 and 23 by their 2 payments (+2), and keeps every other row once
(unpaid orders and never-orderers get NULL-extended payment columns). 109 + 2 =
111. Verify with `count(*)`.

---

## Day 30 Checklist

- [ ] I can chain any number of joins by following the FK path
- [ ] I know each `ON` can reference any earlier table
- [ ] **I state the grain of a join ("one row per …") before aggregating**
- [ ] I can predict a chain's row count step by step
- [ ] **I keep joins outer once the chain goes outer**
- [ ] I can read a parenthesised join from the inside out
- [ ] I recognise fan-out when summing a parent column at child grain
- [ ] **I know `sum(DISTINCT money)` is wrong and why**
- [ ] I recognise two independent children of one parent as an explosion
- [ ] I use `count(DISTINCT key)` knowingly, as a band-aid
- [ ] I verify joined totals against single-table totals

---

## What's next

**Day 31 — ✅ Checkpoint 5.** No new material: seventy problems on keys,
relationships, inner, left, right and full joins, anti-joins and multi-table
chains. The fan-out problems are there on purpose.
