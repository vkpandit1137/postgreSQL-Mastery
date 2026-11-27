# Day 68 — JSON and `jsonb`

> **Phase** 8 · Advanced Data Types
> **Level** Intermediate
> **Time** 120–150 minutes
> **Prerequisites** Days 01–67
> **New concepts** JSON values (objects, arrays, strings, numbers, booleans, `null`) · `json` vs `jsonb` · reading: `->`, `->>`, `#>`, `#>>`, negative indexes · operator precedence with `->>` · casting extracted values · containment `@>` and existence `?`, `?|`, `?&` · modifying: `||` (shallow merge), `-`, `#-`, `jsonb_set` (and its `NULL` trap) · `jsonb_typeof`, JSON `null` vs SQL `NULL` · building JSON: `jsonb_build_object`, `jsonb_build_array`, `to_jsonb(row)`, `jsonb_agg`, `jsonb_object_agg`, `jsonb_strip_nulls`, `jsonb_pretty`, SQL-standard `JSON_OBJECT`/`JSON_ARRAY` (PostgreSQL 16) · `IS JSON` · JSON to rows: `jsonb_each`, `jsonb_object_keys`, `jsonb_array_elements`, `jsonb_to_record(set)` · a first look at JSON path (`jsonb_path_query`, `@?`) · `CHECK` constraints on JSON · when **not** to use JSON

---

## Why this matters

Some data really is shaped like a document: the body of a webhook a payment provider sends
you, an API response you must keep exactly, user preferences that differ per user, the
properties of analytics events, feature flags. Forcing it into columns means a migration for
every new field the sender adds; leaving it as text means you can't query it.

PostgreSQL's `jsonb` type stores JSON in a parsed binary form you can query, index and
validate, which is one reason PostgreSQL is often chosen over a separate document database.
The other half of today is just as important: JSON columns are the most **overused** feature
in PostgreSQL schemas. You'll learn exactly when a column is better.

---

## Part 1 — JSON values and the two types

JSON has six kinds of value: **object** `{"key": value, …}`, **array** `[value, …]`,
**string** `"text"`, **number** `12.5`, **boolean** `true`/`false`, and **`null`**.
PostgreSQL has two types to store them:

```sql
SELECT '{"b": 1,  "a": 2, "a": 3}'::json  AS as_json,
       '{"b": 1,  "a": 2, "a": 3}'::jsonb AS as_jsonb;
```

```
          as_json          |     as_jsonb
---------------------------+------------------
 {"b": 1,  "a": 2, "a": 3} | {"a": 3, "b": 1}
(1 row)
```

| | `json` | `jsonb` |
|---|---|---|
| Stored as | the exact input text | parsed binary form |
| Whitespace, key order | kept | not kept (keys are reordered) |
| Duplicate keys | all kept (functions use the last) | only the **last** kept |
| Processing | re-parsed on every use: slow | fast |
| Indexing (GIN) | no | yes |
| Operators like `@>`, `?` | no | yes |

The docs: *"most applications should prefer to store JSON data as `jsonb`, unless there are
quite specialized needs, such as legacy assumptions about ordering of object keys."* Use
`json` only when you must keep a payload **byte-for-byte**, e.g. to verify a signature.

Invalid JSON is rejected at input:

```sql
SELECT '{bad json}'::jsonb;
```

```
ERROR:  invalid input syntax for type json
LINE 1: SELECT '{bad json}'::jsonb;
               ^
DETAIL:  Token "bad" is invalid.
CONTEXT:  JSON data, line 1: {bad...
```

Numbers in `jsonb` are stored as `numeric`, so `1` and `1.0` are equal, and exponents are
written out:

```sql
SELECT '1'::jsonb = '1.0'::jsonb AS equal, '1.0'::jsonb AS keeps_trailing_zero, '1e2'::jsonb AS exponent;
```

```
 equal | keeps_trailing_zero | exponent
-------+---------------------+----------
 t     | 1.0                 | 100
(1 row)
```

### The lab table

A payment provider calls your shop's **webhook** endpoint with an event for every payment.
You store each event as received:

```sql
CREATE TABLE lab_webhooks (
    event_id    integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    received_at timestamptz NOT NULL,
    payload     jsonb NOT NULL
);
INSERT INTO lab_webhooks (received_at, payload) VALUES
('2024-01-08 14:22:05+00', '{"type": "payment.succeeded", "order_id": 1, "amount": 15496, "currency": "EUR",
  "method": {"kind": "card", "brand": "visa", "last4": "4242"}, "metadata": {"source": "web"}}'),
('2024-01-12 09:05:03+00', '{"type": "payment.succeeded", "order_id": 2, "amount": 185404, "currency": "EUR",
  "method": {"kind": "card", "brand": "mastercard", "last4": "4444"}, "metadata": {"source": "app", "coupon": "SPRING"}}'),
('2024-01-19 18:40:09+00', '{"type": "payment.succeeded", "order_id": 3, "amount": 12444, "currency": "EUR",
  "method": {"kind": "paypal"}, "metadata": {"source": "web"},
  "items": [{"sku": "BK-17", "qty": 1}, {"sku": "BK-18", "qty": 1}, {"sku": "BK-19", "qty": 1}]}'),
('2024-01-25 11:00:00+00', '{"type": "payment.failed", "order_id": 4, "amount": 54900, "currency": "EUR",
  "method": {"kind": "card", "brand": "visa", "last4": "0002"},
  "error": {"code": "card_declined", "message": "Insufficient funds"}}'),
('2024-02-02 07:15:02+00', '{"type": "payment.succeeded", "order_id": 5, "amount": 103189, "currency": "EUR",
  "method": {"kind": "bank_transfer"}, "metadata": {"source": "web"}}'),
('2024-02-20 16:10:04+00', '{"type": "payment.succeeded", "order_id": 8, "amount": 20449, "currency": "EUR",
  "method": {"kind": "card", "brand": "visa", "last4": "1881"}, "metadata": {}}'),
('2024-03-04 11:02:07+00', '{"type": "refund.created", "order_id": 8, "amount": 20449, "currency": "EUR", "reason": "damaged"}'),
('2024-06-14 09:00:03+00', '{"type": "refund.created", "order_id": 23, "amount": 50625, "currency": "EUR", "reason": null}');
```

```
CREATE TABLE
INSERT 0 8
```

Like most payment providers, it sends amounts as **integers in the smallest currency unit**
(cents), which avoids floating-point money (Day 53): 15496 means 154.96.

---

## Part 2 — Reading values

| Operator | Returns | Example |
|---|---|---|
| `->` key or index | `jsonb` | `payload -> 'method'` |
| `->>` key or index | `text` | `payload ->> 'type'` |
| `#>` path | `jsonb` | `payload #> '{method,brand}'` |
| `#>>` path | `text` | `payload #>> '{items,0,sku}'` |

```sql
SELECT event_id,
       payload ->> 'type'             AS type,
       payload -> 'method'            AS method_json,
       payload -> 'method' ->> 'kind' AS method_kind,
       payload #>> '{method,brand}'   AS brand
FROM   lab_webhooks ORDER BY event_id;
```

```
 event_id |       type        |                       method_json                        |  method_kind  |   brand
----------+-------------------+----------------------------------------------------------+---------------+------------
        1 | payment.succeeded | {"kind": "card", "brand": "visa", "last4": "4242"}       | card          | visa
        2 | payment.succeeded | {"kind": "card", "brand": "mastercard", "last4": "4444"} | card          | mastercard
        3 | payment.succeeded | {"kind": "paypal"}                                       | paypal        | ␀
        4 | payment.failed    | {"kind": "card", "brand": "visa", "last4": "0002"}       | card          | visa
        5 | payment.succeeded | {"kind": "bank_transfer"}                                | bank_transfer | ␀
        6 | payment.succeeded | {"kind": "card", "brand": "visa", "last4": "1881"}       | card          | visa
        7 | refund.created    | ␀                                                        | ␀             | ␀
        8 | refund.created    | ␀                                                        | ␀             | ␀
(8 rows)
```

A **path** is written as `'{key,key,…}'`, a text-array literal (arrays are Day 69), listing
keys and array positions from the outside in. Arrays are indexed **from 0**, and negative
indexes count from the end:

```sql
SELECT payload #>> '{items,0,sku}' AS first_sku,
       payload -> 'items' -> -1 ->> 'sku' AS last_sku,
       jsonb_array_length(payload -> 'items') AS items
FROM   lab_webhooks WHERE event_id = 3;
```

```
 first_sku | last_sku | items
-----------+----------+-------
 BK-17     | BK-19    |     3
(1 row)
```

A key that doesn't exist, or the wrong kind of value, gives `NULL`, not an error:

```sql
SELECT payload -> 'items' AS no_items, payload -> 'method' -> 0 AS index_into_object
FROM   lab_webhooks WHERE event_id = 1;
```

```
 no_items | index_into_object
----------+-------------------
 ␀        | ␀
(1 row)
```

### `->` vs `->>`, and casting

`->` keeps the result as `jsonb` (a string comes back **with its quotes**); `->>` returns
`text`. To do arithmetic or comparisons, take the text and **cast** it, or cast the `jsonb`
number directly:

```sql
SELECT payload -> 'type' AS jsonb_string, payload ->> 'type' AS text_value,
       round((payload ->> 'amount')::integer / 100.0, 2) AS amount_eur,
       round((payload -> 'amount')::numeric / 100, 2)    AS also_works
FROM   lab_webhooks WHERE event_id = 1;
```

```
    jsonb_string     |    text_value     | amount_eur | also_works
---------------------+-------------------+------------+------------
 "payment.succeeded" | payment.succeeded |     154.96 |     154.96
(1 row)
```

⚠️ **Precedence.** `->>` binds more **loosely** than `+`, `*` or `=`:

```sql
SELECT payload ->> 'amount' + 1 FROM lab_webhooks WHERE event_id = 1;
```

```
ERROR:  invalid input syntax for type integer: "amount"
LINE 1: SELECT payload ->> 'amount' + 1 FROM lab_webhooks WHERE even...
                           ^
```

PostgreSQL read it as `payload ->> ('amount' + 1)`, and tried to turn `'amount'` into a
number. **Always parenthesize** `(payload ->> 'amount')` before using the value.

### JSON `null` vs SQL `NULL`

```sql
SELECT payload -> 'reason' AS arrow, payload ->> 'reason' AS arrow2,
       jsonb_typeof(payload -> 'reason') AS json_type,
       (payload -> 'reason') IS NULL AS arrow_is_sql_null,
       (payload ->> 'reason') IS NULL AS arrow2_is_sql_null,
       payload ? 'reason' AS key_exists
FROM   lab_webhooks WHERE event_id = 8;
```

```
 arrow | arrow2 | json_type | arrow_is_sql_null | arrow2_is_sql_null | key_exists
-------+--------+-----------+-------------------+--------------------+------------
 null  | ␀      | null      | f                 | t                  | t
(1 row)
```

The key **exists** and holds a JSON `null`. `->` returns the JSON value `null` (not SQL
`NULL`); `->>` turns it into SQL `NULL`, the same as a missing key. Use `?` to tell
"present but null" from "absent", and `jsonb_typeof` to check what kind of value is there
(`object`, `array`, `string`, `number`, `boolean`, `null`).

---

## Part 3 — Searching documents: `@>` and `?`

**Containment** `a @> b` asks: is `b`'s structure and data found inside `a`?

```sql
SELECT event_id, payload ->> 'order_id' AS order_id
FROM   lab_webhooks
WHERE  payload @> '{"type": "payment.succeeded", "method": {"kind": "card"}}'
ORDER  BY event_id;
```

```
 event_id | order_id
----------+----------
        1 | 1
        2 | 2
        6 | 8
(3 rows)
```

Successful card payments: the pattern names only the keys you care about; other keys are
ignored. The rules, from the docs:

```sql
SELECT '[1, 2, 3]'::jsonb @> '[3, 1]'             AS order_ignored,
       '{"a": {"b": 1}}'::jsonb @> '{"b": 1}'      AS must_match_structure,
       '{"a": {"b": 1}}'::jsonb @> '{"a": {}}'     AS key_with_empty_object,
       '["foo", "bar"]'::jsonb @> '"bar"'          AS array_contains_scalar;
```

```
 order_ignored | must_match_structure | key_with_empty_object | array_contains_scalar
---------------+----------------------+-----------------------+-----------------------
 t             | f                    | t                     | t
(1 row)
```

- Array element order and duplicates don't matter.
- Nesting **must** match: `{"b": 1}` isn't found inside `"a"` unless you write the path.
- An array may contain a bare scalar (a special exception).

**Existence** `?` asks whether a **top-level** key (or array element string) exists; `?|`
"any of", `?&` "all of" take a list of keys written as an array literal:

```sql
SELECT event_id, payload ->> 'type' AS type,
       payload ? 'error'                AS has_error,
       payload ? 'coupon'               AS coupon_top_level,
       payload -> 'metadata' ? 'coupon' AS coupon_in_metadata,
       payload ?| '{error,reason}'      AS error_or_reason
FROM   lab_webhooks ORDER BY event_id;
```

```
 event_id |       type        | has_error | coupon_top_level | coupon_in_metadata | error_or_reason
----------+-------------------+-----------+------------------+--------------------+-----------------
        1 | payment.succeeded | f         | f                | f                  | f
        2 | payment.succeeded | f         | f                | t                  | f
        3 | payment.succeeded | f         | f                | f                  | f
        4 | payment.failed    | t         | f                | ␀                  | t
        5 | payment.succeeded | f         | f                | f                  | f
        6 | payment.succeeded | f         | f                | f                  | f
        7 | refund.created    | f         | f                | ␀                  | t
        8 | refund.created    | f         | f                | ␀                  | t
(8 rows)
```

`?` doesn't search nested objects: `coupon` lives inside `metadata`, so ask
`payload -> 'metadata' ? 'coupon'`. (Where there's no `metadata`, the left side is `NULL`
and so is the answer.) On big tables, `@>` and `?` can use a **GIN index** on the
`jsonb` column (Day 79), which is a major reason to choose `jsonb`.

### A first look at JSON path

SQL/JSON **path** expressions are a small query language inside JSON: `$` is the document,
`.key` a member, `[*]` every array element, `? (…)` a filter:

```sql
SELECT jsonb_path_query(payload, '$.items[*].sku') AS sku
FROM   lab_webhooks WHERE event_id = 3;
```

```
   sku
---------
 "BK-17"
 "BK-18"
 "BK-19"
(3 rows)
```

```sql
SELECT event_id FROM lab_webhooks WHERE payload @? '$.items[*] ? (@.sku == "BK-18")';
```

```
 event_id
----------
        3
(1 row)
```

`@?` means "does the path return anything?". JSON path is powerful for deep or irregular
documents; for everyday access, the arrow operators are clearer. (PostgreSQL 17 adds the
SQL-standard `JSON_QUERY`, `JSON_VALUE`, `JSON_EXISTS` and `JSON_TABLE`.)

---

## Part 4 — Changing documents

`jsonb` values are immutable: these operators **return a new document**, which you then
store with `UPDATE` (Day 60).

```sql
SELECT '{"a": 1, "b": 2}'::jsonb - 'a'                      AS remove_key,
       '{"a": {"x": 1, "y": 2}}'::jsonb #- '{a,x}'           AS remove_path,
       '{"a": 1, "b": 2}'::jsonb || '{"b": 3, "c": 4}'      AS merge;
```

```
 remove_key |   remove_path   |          merge
------------+-----------------+--------------------------
 {"b": 2}   | {"a": {"y": 2}} | {"a": 1, "b": 3, "c": 4}
(1 row)
```

⚠️ `||` is a **shallow** merge: a key on the right **replaces** the whole value on the left,
even an object:

```sql
SELECT '{"metadata": {"source": "web"}}'::jsonb || '{"metadata": {"coupon": "X"}}' AS shallow;
```

```
            shallow
-------------------------------
 {"metadata": {"coupon": "X"}}
(1 row)
```

`source` is gone. To change something inside, use **`jsonb_set(document, path, new_value
[, create_missing])`**:

```sql
SELECT jsonb_set('{"metadata": {"source": "web"}}', '{metadata,coupon}', '"X"') AS nested_set,
       jsonb_set('{"a": 1}', '{a}', '"replaced"')                           AS replace_value,
       jsonb_set('{"a": 1}', '{z}', '9', false)                              AS no_create;
```

```
                   nested_set                   |   replace_value   | no_create
------------------------------------------------+-------------------+-----------
 {"metadata": {"coupon": "X", "source": "web"}} | {"a": "replaced"} | {"a": 1}
(1 row)
```

The new value must itself be JSON: `'"X"'` is the JSON string X, `'9'` the number 9. With
`create_missing` = `false`, a missing key isn't added. Two traps:

```sql
SELECT jsonb_set('{"a": {"x": 1}}', '{b,y}', '5') AS parent_missing,
       jsonb_set('{"a": 1}', '{a}', NULL)          AS sql_null_value;
```

```
 parent_missing  | sql_null_value
-----------------+----------------
 {"a": {"x": 1}} | ␀
(1 row)
```

- If the **parent** of the target doesn't exist, nothing happens, silently.
- If the new value is SQL `NULL`, the **whole result** is `NULL`: an `UPDATE … SET payload =
  jsonb_set(payload, …, NULL)` would wipe the document (or fail on `NOT NULL`). Use
  `'null'::jsonb` for a JSON null.

Storing a change: mark that event 6's refund was reviewed:

```sql
UPDATE lab_webhooks
SET    payload = jsonb_set(payload, '{metadata,reviewed_by}', '"ops-team"')
WHERE  event_id = 6
RETURNING payload -> 'metadata' AS metadata;
```

```
          metadata
-----------------------------
 {"reviewed_by": "ops-team"}
(1 row)

UPDATE 1
```

The docs add a design point: an update to any part of a document **rewrites and locks the
whole row**, so documents should be *"an atomic datum"*, not a bag of independently updated
fields.

---

## Part 5 — Building JSON from rows

The other direction, common for APIs: turn query results into JSON.

```sql
SELECT jsonb_build_object('id', c.customer_id, 'name', c.first_name || ' ' || c.last_name,
                          'city', c.city, 'signed_up', c.signup_date) AS customer
FROM   customers c WHERE c.customer_id IN (1, 7) ORDER BY c.customer_id;
```

```
                                   customer
-------------------------------------------------------------------------------
 {"id": 1, "city": "Berlin", "name": "Anna Muller", "signed_up": "2023-04-12"}
 {"id": 7, "city": null, "name": "Marie Dubois", "signed_up": "2024-05-02"}
(2 rows)
```

`to_jsonb(row)` uses the column names as keys (dates become ISO strings, `NULL`s become JSON
`null`), and `jsonb_strip_nulls` removes `null` members:

```sql
SELECT to_jsonb(c) AS row_json, jsonb_strip_nulls(to_jsonb(c)) AS without_nulls
FROM  (SELECT customer_id, first_name, city FROM customers WHERE customer_id = 7) c;
```

```
                        row_json                         |               without_nulls
---------------------------------------------------------+-------------------------------------------
 {"city": null, "first_name": "Marie", "customer_id": 7} | {"first_name": "Marie", "customer_id": 7}
(1 row)
```

Aggregates build arrays and objects from many rows (Day 23 previewed `jsonb_agg`):

```sql
SELECT jsonb_build_object(
           'order_id', o.order_id,
           'status',   o.status,
           'lines',    jsonb_agg(jsonb_build_object('product', p.product_name, 'qty', oi.quantity)
                                 ORDER BY oi.order_item_id)) AS order_doc
FROM   orders o
JOIN   order_items oi ON oi.order_id = o.order_id
JOIN   products p     ON p.product_id = oi.product_id
WHERE  o.order_id = 3
GROUP  BY o.order_id, o.status;
```

```
                                                                                           order_doc
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 {"lines": [{"qty": 1, "product": "Clean Code"}, {"qty": 1, "product": "The Pragmatic Programmer"}, {"qty": 1, "product": "SQL Performance Explained"}], "status": "delivered", "order_id": 3}
(1 row)
```

```sql
SELECT jsonb_object_agg(status, n ORDER BY status) AS orders_by_status
FROM  (SELECT status, count(*) AS n FROM orders GROUP BY status) s;
```

```
                                    orders_by_status
-----------------------------------------------------------------------------------------
 {"paid": 2, "pending": 3, "shipped": 3, "returned": 2, "cancelled": 3, "delivered": 47}
(1 row)
```

The `ORDER BY` inside `jsonb_object_agg` doesn't survive: `jsonb` stores keys in its own
order (shorter keys first). If key order matters to a consumer, that's the `json` type's job.

PostgreSQL 16 also accepts the SQL-standard constructors and the `IS JSON` test:

```sql
SELECT JSON_OBJECT('sku': 'BK-17', 'qty': 1) AS standard_object,
       JSON_ARRAY(1, 'two', true)            AS standard_array,
       '{"a": 1}' IS JSON OBJECT             AS is_object,
       '[1, 2'    IS JSON                    AS truncated;
```

```
       standard_object        |  standard_array  | is_object | truncated
------------------------------+------------------+-----------+-----------
 {"sku" : "BK-17", "qty" : 1} | [1, "two", true] | t         | f
(1 row)
```

`jsonb_pretty` formats a document for reading:

```sql
SELECT jsonb_pretty(payload) FROM lab_webhooks WHERE event_id = 4;
```

```
              jsonb_pretty
-----------------------------------------
 {                                      +
     "type": "payment.failed",          +
     "error": {                         +
         "code": "card_declined",       +
         "message": "Insufficient funds"+
     },                                 +
     "amount": 54900,                   +
     "method": {                        +
         "kind": "card",                +
         "brand": "visa",               +
         "last4": "0002"                +
     },                                 +
     "currency": "EUR",                 +
     "order_id": 4                      +
 }
(1 row)
```

---

## Part 6 — JSON back to rows

**Set-returning** functions turn a document into rows, used in `FROM` (with a comma join
or `LATERAL` to reach the table's column, Day 44):

```sql
SELECT w.event_id, item ->> 'sku' AS sku, (item ->> 'qty')::integer AS qty
FROM   lab_webhooks w, jsonb_array_elements(w.payload -> 'items') AS item
ORDER  BY w.event_id, sku;
```

```
 event_id |  sku  | qty
----------+-------+-----
        3 | BK-17 |   1
        3 | BK-18 |   1
        3 | BK-19 |   1
(3 rows)
```

`jsonb_array_elements` returns one row per array element. Events without `items` produce no
rows (`NULL` input, no elements). Typed columns in one step, with `jsonb_to_recordset` (or
`jsonb_to_record` for a single object):

```sql
SELECT w.event_id, i.sku, i.qty
FROM   lab_webhooks w, jsonb_to_recordset(w.payload -> 'items') AS i(sku text, qty integer)
ORDER  BY i.sku;
```

```
 event_id |  sku  | qty
----------+-------+-----
        3 | BK-17 |   1
        3 | BK-18 |   1
        3 | BK-19 |   1
(3 rows)
```

You declare the columns you want; keys not listed are ignored, missing keys become `NULL`,
and a value that can't be cast is an **error**:

```sql
SELECT * FROM jsonb_to_record('{"sku": "A", "qty": "two"}') AS x(sku text, qty integer);
```

```
ERROR:  invalid input syntax for type integer: "two"
```

Keys and values of an object as rows:

```sql
SELECT key, value FROM lab_webhooks w, jsonb_each(w.payload -> 'metadata') WHERE w.event_id = 2;
```

```
  key   |  value
--------+----------
 coupon | "SPRING"
 source | "app"
(2 rows)
```

Which keys appear across all events? A quick schema discovery for documents you didn't
design:

```sql
SELECT key, count(*) AS events
FROM   lab_webhooks w, jsonb_object_keys(w.payload) AS key
GROUP  BY key ORDER BY events DESC, key;
```

```
   key    | events
----------+--------
 amount   |      8
 currency |      8
 order_id |      8
 type     |      8
 method   |      6
 metadata |      5
 reason   |      2
 error    |      1
 items    |      1
(9 rows)
```

### Reconciliation: JSON meets the relational world

Do the provider's successful payments agree with your `payments` table?

```sql
SELECT (w.payload ->> 'order_id')::integer AS order_id,
       round((w.payload ->> 'amount')::integer / 100.0, 2) AS provider_amount,
       p.amount AS our_amount
FROM   lab_webhooks w
LEFT   JOIN payments p ON p.order_id = (w.payload ->> 'order_id')::integer AND p.status = 'captured'
WHERE  w.payload @> '{"type": "payment.succeeded"}'
  AND  p.amount IS DISTINCT FROM (w.payload ->> 'amount')::integer / 100.0
ORDER  BY order_id;
```

```
 order_id | provider_amount | our_amount
----------+-----------------+------------
        5 |         1031.89 |    1031.98
(1 row)
```

Order 5: the provider says 1031.89, we recorded 1031.98. A typo somewhere, found by joining
JSON fields to columns.

---

## Part 7 — Validating JSON, and when not to use it

A `jsonb` column accepts **any** valid JSON. `CHECK` constraints can require a shape:

```sql
CREATE TABLE lab_events_checked (
    event_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    payload  jsonb NOT NULL
        CHECK (jsonb_typeof(payload) = 'object')
        CHECK (payload ? 'type' AND jsonb_typeof(payload -> 'type') = 'string')
        CHECK (NOT payload ? 'amount' OR jsonb_typeof(payload -> 'amount') = 'number')
);
INSERT INTO lab_events_checked (payload) VALUES ('{"type": "ping"}');
INSERT INTO lab_events_checked (payload) VALUES ('[1, 2, 3]');
```

```
CREATE TABLE
INSERT 0 1
ERROR:  new row for relation "lab_events_checked" violates check constraint "lab_events_checked_payload_check"
DETAIL:  Failing row contains (2, [1, 2, 3]).
```

```sql
INSERT INTO lab_events_checked (payload) VALUES ('{"type": "payment.succeeded", "amount": "154.96"}');
```

```
ERROR:  new row for relation "lab_events_checked" violates check constraint "lab_events_checked_payload_check2"
DETAIL:  Failing row contains (3, {"type": "payment.succeeded", "amount": "154.96"}).
```

The amount was a **string**; the constraint caught it. (Full JSON Schema validation needs an
extension or application code.)

### When **not** to use JSON

| Symptom | Why it hurts | Instead |
|---|---|---|
| The same keys appear in every row | You've reinvented columns, without types or constraints | Real columns |
| You join on a JSON field, or reference it from another table | No foreign keys into JSON; casts everywhere | A column with a foreign key |
| You filter, sort or aggregate on a field constantly | Casting and extraction on every row | A column (or a generated column, Day 71) |
| Fields are updated independently by different processes | Every update rewrites and locks the whole document | Separate columns or rows |
| You need `NOT NULL`, `UNIQUE`, `CHECK` per field | Awkward or impossible inside JSON | Columns with constraints |

Good uses: payloads you store **as received** (webhooks, API responses, audit snapshots),
genuinely variable attributes (product specifications that differ by category), sparse
settings, and data you only ever read and write **as a whole**. A common hybrid: promote the
fields you query to real columns (`order_id`, `type`, `received_at`), keep the raw payload
in `jsonb`.

```sql
DROP TABLE lab_events_checked;
```

```
DROP TABLE
```

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | `json` instead of `jsonb` | Slow, no `@>`/`?`, no indexes | `jsonb` unless you need the exact text |
| 2 | `payload ->> 'amount' + 1` | Parsed as `->> ('amount' + 1)`: error | Parenthesize: `(payload ->> 'amount')::int + 1` |
| 3 | Comparing `->` results with text | `"web"` (with quotes) ≠ `web` | Use `->>` for text |
| 4 | Expecting `?` to search nested keys | Only the top level is checked | `payload -> 'metadata' ? 'k'`, or `@>` |
| 5 | `\|\|` to update a nested object | Shallow merge replaces it | `jsonb_set` |
| 6 | `jsonb_set(…, NULL)` | Whole result `NULL` | `'null'::jsonb` |
| 7 | `jsonb_set` on a missing parent | Silently unchanged | Create the parent first, or build the object |
| 8 | JSON `null` vs missing key vs SQL `NULL` | `->>` makes both `NULL` | `?` and `jsonb_typeof` |
| 9 | Money as JSON floats | Rounding errors | Integer minor units, or strings parsed to `numeric` |
| 10 | Relying on `jsonb` key order | Keys are reordered | `json`, or don't depend on order |
| 11 | Everything in one JSON column | No types, constraints, foreign keys; whole-row locks | Columns for structured, queried fields |

---

## Interview angles

- **Junior**: "`json` vs `jsonb`?" → Text vs parsed binary; `jsonb` is faster to query,
  indexable, drops whitespace/duplicates/key order. Prefer `jsonb`.
- **Mid**: "Find all orders whose JSON payload has `method.kind = card`." → `WHERE payload @>
  '{"method": {"kind": "card"}}'` (index-friendly), or `payload #>> '{method,kind}' = 'card'`.
- **Mid**: "Turn a JSON array inside a column into rows." → `jsonb_array_elements` /
  `jsonb_to_recordset` in `FROM` with a lateral join.
- **Senior**: "When would you store JSON in PostgreSQL instead of columns? Or use MongoDB?"
  → JSON for variable or as-received data; columns for anything queried, joined or
  constrained; the hybrid of promoted columns + raw `jsonb`; PostgreSQL gives documents
  **plus** transactions, joins and constraints in one system.
- **Senior**: "Our JSON column updates are slow and contended. Why?" → Every update rewrites
  the whole (possibly large, TOASTed) document and locks the row; split hot, independently
  updated fields into columns or rows.

### 🏢 Reported in real interviews

- **Stripe, Shopify, Uber** (reported, backend and data engineering): "store and query
  webhook or event payloads; how do you find events with a given nested field, and how do
  you keep it fast?" Parts 2, 3 and 7.
- **Amazon** (widely reported, design): "SQL vs NoSQL for this feature?", often answered with
  PostgreSQL `jsonb` as the middle ground. Part 7's table.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| transaction | A group of statements that succeed or fail as one unit — all of them happen, or none do. | — | Day 82 |
| lock | A marker a session places on a row or table so that others can't change it at the same moment. | — | Day 86 |
| array | A single value that holds a list, like `{1,2,3}`. | `SELECT array_agg(category_id) FROM categories;` | Day 69 |
| GIN index | An "inverted" index type: for each key or value, the rows that contain it. Speeds up `@>` and `?` on `jsonb`. | — | Day 79 |
| generated column | A column computed automatically from other columns of the same row, e.g. a typed copy of a JSON field. | — | Day 71 |
| TOAST | How PostgreSQL stores large values (big documents) out of line, compressed; updating them rewrites the whole value. | — | Day 73 |
| EAV (entity-attribute-value) | A design storing attributes as rows `(entity, attribute, value)`; flexible but hard to query and validate. | — | Day 106 |

---

## Practice

> **Available:** everything from Days 1–67, plus `json`/`jsonb`, all of today's operators and
> functions, and `CHECK`s on JSON.
>
> **Not available:** arrays beyond path literals and `?|`/`?&` key lists, `CREATE INDEX`,
> generated columns.
>
> Use `lab_webhooks` from the lesson (recreate it if you've dropped it).

### Section A — Drill (new concept only)

1. Show that `jsonb` keeps the last of duplicate keys and drops whitespace, but `json` keeps
   both.
2. List every event's type and amount in euros (two decimals).
3. The card brand of every card payment, or `'n/a'` when there's none.
4. The second item's SKU of event 3, in two ways (`->`-chain and `#>>`).
5. Events whose payload contains `"currency": "EUR"` and `"type": "refund.created"`.
6. Events that have an `error` key. Show the error code.
7. Events whose `metadata` contains a `coupon`.
8. Remove `last4` from event 1's method (without storing it).
9. Add `"risk": "low"` inside `metadata` of event 1 (without storing it). Then show what `||`
   would have done instead.
10. Build one JSON object per employee in Sales: `{"name": …, "salary": …}`.
11. Turn event 3's items into rows with typed columns.
12. Show the difference between a missing key, a JSON `null` and a present value, using
    `?`, `->` and `->>`, on events 1 and 8.

### Section B — Combination (with Days 01–67)

13. Total amount in euros per event type.
14. For each order with a webhook, the number of webhook events and a JSON array of their
    types, in order received.
15. One JSON document per customer 1–3: name, email and an array of their order IDs, sorted.
16. Find the payment methods recorded in `payments` that disagree with the webhook's
    `method.kind` for the same order (`card` = `card`, `paypal` = `paypal`,
    `bank_transfer` = `bank_transfer`).
17. Build a "product spec" table: `lab_specs (product_id PK, specs jsonb)` with specs for 3
    products of different kinds (laptop: RAM, screen size; book: pages, author; mouse:
    wireless). Query laptops with at least 16 GB of RAM.
18. Promote `order_id` and `type` from `lab_webhooks` into a new table with real columns
    plus the raw payload, and show that a foreign key to `orders` now works.

### Section C — Recall (Days 53, 61, 65, 67)

19. (Day 67) Reviews matching **fast** but not **heavy**, using `websearch_to_tsquery`.
20. (Day 65) Why does the help-desk schema put the assignee's foreign key on `(team_id,
    assignee_id)`?
21. (Day 61) Make "store webhook event `evt_123` once" idempotent with `ON CONFLICT`.
22. (Day 53) Why is `numeric` the type for money, and `integer` cents a valid alternative?

### Section D — Challenge

23. A teammate proposes `CREATE TABLE users (id bigint PRIMARY KEY, data jsonb)` with name,
    email, plan and country inside `data`. Write the review comment.
24. Design storage for product attributes that differ by category (laptops, books, chairs),
    queried by attribute in filters. Compare a `jsonb` column with an
    entity-attribute-value (EAV) table and with a table per category.
25. Write an `UPDATE` that increments a counter `payload -> 'metadata' -> 'retries'` (starting
    at 1 if missing) for event 2, safely.

---

## Solutions

### Section A

**1.**
```sql
SELECT '{"a": 1,   "a": 2}'::json AS as_json, '{"a": 1,   "a": 2}'::jsonb AS as_jsonb;
```

```
      as_json       | as_jsonb
--------------------+----------
 {"a": 1,   "a": 2} | {"a": 2}
(1 row)
```

**2.**
```sql
SELECT event_id, payload ->> 'type' AS type, round((payload ->> 'amount')::integer / 100.0, 2) AS amount_eur
FROM   lab_webhooks ORDER BY event_id;
```

```
 event_id |       type        | amount_eur
----------+-------------------+------------
        1 | payment.succeeded |     154.96
        2 | payment.succeeded |    1854.04
        3 | payment.succeeded |     124.44
        4 | payment.failed    |     549.00
        5 | payment.succeeded |    1031.89
        6 | payment.succeeded |     204.49
        7 | refund.created    |     204.49
        8 | refund.created    |     506.25
(8 rows)
```

**3.**
```sql
SELECT event_id, coalesce(payload #>> '{method,brand}', 'n/a') AS brand
FROM   lab_webhooks WHERE payload @> '{"method": {"kind": "card"}}' ORDER BY event_id;
```

```
 event_id |   brand
----------+------------
        1 | visa
        2 | mastercard
        4 | visa
        6 | visa
(4 rows)
```

**4.**
```sql
SELECT payload -> 'items' -> 1 ->> 'sku' AS chain, payload #>> '{items,1,sku}' AS path
FROM   lab_webhooks WHERE event_id = 3;
```

```
 chain | path
-------+-------
 BK-18 | BK-18
(1 row)
```

**5.**
```sql
SELECT event_id, payload ->> 'order_id' AS order_id FROM lab_webhooks
WHERE  payload @> '{"currency": "EUR", "type": "refund.created"}' ORDER BY event_id;
```

```
 event_id | order_id
----------+----------
        7 | 8
        8 | 23
(2 rows)
```

**6.**
```sql
SELECT event_id, payload #>> '{error,code}' AS error_code FROM lab_webhooks WHERE payload ? 'error';
```

```
 event_id |  error_code
----------+---------------
        4 | card_declined
(1 row)
```

**7.**
```sql
SELECT event_id, payload #>> '{metadata,coupon}' AS coupon FROM lab_webhooks WHERE payload -> 'metadata' ? 'coupon';
```

```
 event_id | coupon
----------+--------
        2 | SPRING
(1 row)
```

**8.**
```sql
SELECT payload #- '{method,last4}' -> 'method' AS method FROM lab_webhooks WHERE event_id = 1;
```

```
              method
-----------------------------------
 {"kind": "card", "brand": "visa"}
(1 row)
```

**9.**
```sql
SELECT jsonb_set(payload, '{metadata,risk}', '"low"') -> 'metadata' AS with_jsonb_set,
       (payload || '{"metadata": {"risk": "low"}}') -> 'metadata' AS with_concat
FROM   lab_webhooks WHERE event_id = 1;
```

```
          with_jsonb_set          |   with_concat
----------------------------------+-----------------
 {"risk": "low", "source": "web"} | {"risk": "low"}
(1 row)
```

`||` replaced the whole `metadata` object, losing `source`.

**10.**
```sql
SELECT jsonb_build_object('name', first_name || ' ' || last_name, 'salary', salary) AS employee
FROM   employees WHERE department = 'Sales' ORDER BY employee_id;
```

```
                   employee
-----------------------------------------------
 {"name": "Marcus Webb", "salary": 98000.00}
 {"name": "Tom Becker", "salary": 62000.00}
 {"name": "Lucia Moretti", "salary": 54000.00}
 {"name": "Omar Haddad", "salary": 51000.00}
 {"name": "Liam O'Brien", "salary": 41000.00}
(5 rows)
```

**11.**
```sql
SELECT i.* FROM lab_webhooks w, jsonb_to_recordset(w.payload -> 'items') AS i(sku text, qty integer)
WHERE  w.event_id = 3 ORDER BY i.sku;
```

```
  sku  | qty
-------+-----
 BK-17 |   1
 BK-18 |   1
 BK-19 |   1
(3 rows)
```

**12.**
```sql
SELECT event_id, payload ? 'reason' AS key_exists, payload -> 'reason' AS arrow, payload ->> 'reason' AS arrow2
FROM   lab_webhooks WHERE event_id IN (1, 7, 8) ORDER BY event_id;
```

```
 event_id | key_exists |   arrow   | arrow2
----------+------------+-----------+---------
        1 | f          | ␀         | ␀
        7 | t          | "damaged" | damaged
        8 | t          | null      | ␀
(3 rows)
```

Event 1: no key (`false`, SQL `NULL`, SQL `NULL`). Event 7: a value. Event 8: the key exists
(`true`) with JSON `null` from `->` and SQL `NULL` from `->>`.

### Section B

**13.**
```sql
SELECT payload ->> 'type' AS type, count(*) AS events, round(sum((payload ->> 'amount')::integer) / 100.0, 2) AS total_eur
FROM   lab_webhooks GROUP BY 1 ORDER BY 1;
```

```
       type        | events | total_eur
-------------------+--------+-----------
 payment.failed    |      1 |    549.00
 payment.succeeded |      5 |   3369.82
 refund.created    |      2 |    710.74
(3 rows)
```

**14.**
```sql
SELECT (payload ->> 'order_id')::integer AS order_id, count(*) AS events,
       jsonb_agg(payload ->> 'type' ORDER BY received_at) AS types
FROM   lab_webhooks GROUP BY 1 ORDER BY 1;
```

```
 order_id | events |                  types
----------+--------+-----------------------------------------
        1 |      1 | ["payment.succeeded"]
        2 |      1 | ["payment.succeeded"]
        3 |      1 | ["payment.succeeded"]
        4 |      1 | ["payment.failed"]
        5 |      1 | ["payment.succeeded"]
        8 |      2 | ["payment.succeeded", "refund.created"]
       23 |      1 | ["refund.created"]
(7 rows)
```

**15.**
```sql
SELECT jsonb_build_object('name', c.first_name || ' ' || c.last_name, 'email', c.email,
                          'orders', (SELECT jsonb_agg(o.order_id ORDER BY o.order_id) FROM orders o
                                     WHERE o.customer_id = c.customer_id)) AS doc
FROM   customers c WHERE c.customer_id <= 3 ORDER BY c.customer_id;
```

```
                                                 doc
------------------------------------------------------------------------------------------------------
 {"name": "Anna Muller", "email": "anna.mueller@example.com", "orders": [3, 15, 27, 40, 50, 59]}
 {"name": "Rajesh Kumar", "email": "rajesh.kumar@example.com", "orders": [5, 24, 43]}
 {"name": "Emily Carter", "email": "emily.carter@example.com", "orders": [2, 12, 21, 31, 41, 49, 58]}
(3 rows)
```

The order list is a correlated subquery, so a customer with no orders would get JSON `null`
there (wrap it in `coalesce(…, '[]'::jsonb)` for an empty array).

**16.**
```sql
SELECT p.order_id, p.method AS our_method, w.payload #>> '{method,kind}' AS provider_method
FROM   payments p
JOIN   lab_webhooks w ON (w.payload ->> 'order_id')::integer = p.order_id
                     AND w.payload @> '{"type": "payment.succeeded"}'
WHERE  p.status = 'captured' AND p.method <> w.payload #>> '{method,kind}'
ORDER  BY p.order_id;
```

```
 order_id | our_method | provider_method
----------+------------+-----------------
(0 rows)
```

No rows: for every order with a successful webhook, our recorded method agrees with the
provider's. A reconciliation that returns nothing is a **pass**; the point is to run it
regularly. (Compare the amount check in Part 6, which did find a difference.)

**17.**
```sql
CREATE TABLE lab_specs (product_id integer PRIMARY KEY REFERENCES products, specs jsonb NOT NULL
                        CHECK (jsonb_typeof(specs) = 'object'));
INSERT INTO lab_specs VALUES
    (1, '{"ram_gb": 32, "screen_in": 14.2}'),
    (2, '{"ram_gb": 16, "screen_in": 13.6}'),
    (3, '{"ram_gb": 8,  "screen_in": 15.6}'),
    (17, '{"pages": 464, "author": "Robert C. Martin"}'),
    (7, '{"wireless": true}');
SELECT p.product_name, (s.specs ->> 'ram_gb')::integer AS ram_gb
FROM   lab_specs s JOIN products p ON p.product_id = s.product_id
WHERE  (s.specs ->> 'ram_gb')::integer >= 16
ORDER  BY ram_gb DESC;
```

```
CREATE TABLE
INSERT 0 5
 product_name  | ram_gb
---------------+--------
 Laptop Pro 14 |     32
 Laptop Air 13 |     16
(2 rows)
```

Products without `ram_gb` give `NULL`, which `>= 16` treats as not true.

**18.**
```sql
CREATE TABLE lab_webhook_events (
    event_id    integer PRIMARY KEY,
    order_id    integer NOT NULL REFERENCES orders,
    type        text NOT NULL,
    received_at timestamptz NOT NULL,
    payload     jsonb NOT NULL
);
INSERT INTO lab_webhook_events
SELECT event_id, (payload ->> 'order_id')::integer, payload ->> 'type', received_at, payload FROM lab_webhooks;
INSERT INTO lab_webhook_events VALUES (99, 9999, 'payment.succeeded', '2025-01-01 00:00+00', '{}');
```

```
CREATE TABLE
INSERT 0 8
ERROR:  insert or update on table "lab_webhook_events" violates foreign key constraint "lab_webhook_events_order_id_fkey"
DETAIL:  Key (order_id)=(9999) is not present in table "orders".
```

Now `order_id` is typed, constrained and can be indexed and joined directly, while the raw
payload is kept.

**Clean up:**
```sql
DROP TABLE lab_webhook_events, lab_specs, lab_webhooks;
```

```
DROP TABLE
```

### Section C

**19.**
```sql
SELECT review_id, title, body FROM reviews
WHERE  to_tsvector('english', title || ' ' || body) @@ websearch_to_tsquery('english', 'fast -heavy')
ORDER  BY review_id;
```

```
 review_id |      title       |            body
-----------+------------------+-----------------------------
         1 | Worth every cent | Fast, silent, great screen.
        13 | Small and fast   | Fits in any pocket.
(2 rows)
```

**20.** So the database itself enforces "the assignee must belong to the ticket's team": the
pair must exist in `team_members`. A plain foreign key on `assignee_id` → `agents` would allow
any agent (Day 65).

**21.**
```sql
CREATE TABLE lab_received (event_key text PRIMARY KEY, payload jsonb NOT NULL);
INSERT INTO lab_received VALUES ('evt_123', '{"type": "ping"}') ON CONFLICT (event_key) DO NOTHING;
INSERT INTO lab_received VALUES ('evt_123', '{"type": "ping"}') ON CONFLICT (event_key) DO NOTHING;
DROP TABLE lab_received;
```

```
CREATE TABLE
INSERT 0 1
INSERT 0 0
DROP TABLE
```

Providers retry webhooks; the second delivery is skipped (Day 61).

**22.** `numeric` is exact decimal, so sums of money don't drift like `float` sums. Integer
cents are also exact (whole numbers), compact and fast, and match how payment APIs send
amounts; you just divide by 100 (or the currency's minor-unit factor) for display (Day 53).

### Section D

**23.** "Please make `name`, `email`, `plan` and `country` real columns. They're in every
row, so JSON gives us nothing but costs: no types (an email could be a number), no `NOT NULL`
or `UNIQUE (email)` (duplicate accounts), no foreign key for `country`/`plan`, casts in every
query, and every update rewrites the whole document. Keep a `jsonb` column only for genuinely
variable data, e.g. `preferences`."

**24.** **`jsonb`** (`products.specs`): flexible, one row per product, `@>` filters with a GIN
index (Day 79); weak typing and constraints per attribute. **EAV** (`product_attributes
(product_id, attribute, value text)`): flexible too, but every value is text, filtering on
two attributes needs self-joins, and it's notoriously hard to query and validate (Day 106).
**Table per category** (`laptop_specs`, `book_specs`): full types and constraints, but a
migration for every new attribute and category. Common choice: shared columns on
`products`, category-specific attributes in `jsonb` with `CHECK`s for the important ones,
and real columns for attributes used in many queries.

**25.**
```sql
CREATE TABLE lab_u25 (event_id integer PRIMARY KEY, payload jsonb NOT NULL);
INSERT INTO lab_u25 VALUES (2, '{"metadata": {"source": "app"}}');
UPDATE lab_u25
SET    payload = jsonb_set(payload, '{metadata,retries}',
                           to_jsonb(coalesce((payload #>> '{metadata,retries}')::integer, 0) + 1))
WHERE  event_id = 2
RETURNING payload;
UPDATE lab_u25
SET    payload = jsonb_set(payload, '{metadata,retries}',
                           to_jsonb(coalesce((payload #>> '{metadata,retries}')::integer, 0) + 1))
WHERE  event_id = 2
RETURNING payload;
DROP TABLE lab_u25;
```

```
CREATE TABLE
INSERT 0 1
                    payload
-----------------------------------------------
 {"metadata": {"source": "app", "retries": 1}}
(1 row)

UPDATE 1
                    payload
-----------------------------------------------
 {"metadata": {"source": "app", "retries": 2}}
(1 row)

UPDATE 1
DROP TABLE
```

`coalesce(…, 0) + 1` starts a missing counter at 1, `to_jsonb` turns the integer into a JSON
number (never SQL `NULL`, so the document can't be wiped), and the parent `metadata` exists.
If it might not, start from `jsonb_set(payload, '{metadata}', coalesce(payload -> 'metadata',
'{}'))`. (Concurrent increments of the same row need care: Day 87.)

---

## Day 68 Checklist

- [ ] I can explain `json` vs `jsonb` and choose `jsonb` by default
- [ ] I can read values with `->`, `->>`, `#>`, `#>>`, and cast them correctly (with parentheses)
- [ ] I can tell a missing key, a JSON `null` and SQL `NULL` apart
- [ ] I can search with `@>`, `?`, `?|`, `?&`, and I know `?` is top-level only
- [ ] I can change documents with `-`, `#-`, `||` (shallow!) and `jsonb_set` (and avoid its `NULL` trap)
- [ ] I can build JSON from rows with `jsonb_build_object`, `to_jsonb`, `jsonb_agg`, `jsonb_object_agg`
- [ ] I can turn JSON into rows with `jsonb_array_elements`, `jsonb_to_recordset`, `jsonb_each`
- [ ] I can constrain a JSON column's shape with `CHECK`
- [ ] I can argue when a column beats a JSON field

---

## What's next

**Day 69 — Arrays.** You've already met them in disguise: `regexp_match` results, JSON paths
like `'{metadata,coupon}'`, the key lists of `?|`. Tomorrow arrays in full: literals and
constructors, indexing and slicing, `ANY`/`ALL`, `unnest` and `array_agg` round trips, the
containment and overlap operators `@>`, `&&` and `||`, and when an array column is (and
isn't) a good design.
