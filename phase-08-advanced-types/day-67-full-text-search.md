# Day 67 — Full-Text Search

> **Phase** 8 · Advanced Data Types
> **Level** Intermediate
> **Time** 120–150 minutes
> **Prerequisites** Days 01–66 (especially Day 11: `LIKE`; Day 66: text and regex)
> **New concepts** why `LIKE` isn't search · documents, tokens, lexemes · `tsvector` and `to_tsvector` · stemming and stop words · text search configurations (`english`, `simple`, `german`, …) and `ts_debug` · `tsquery` and `to_tsquery` (`&`, `|`, `!`, `<->`, `:*`) · `plainto_tsquery`, `phraseto_tsquery`, `websearch_to_tsquery` · the `@@` match operator · searching several columns (`coalesce`, `||`) · weights with `setweight` · ranking with `ts_rank` / `ts_rank_cd` · `ts_headline` · a GIN index on a `tsvector` expression (preview of Day 79) · when to use something else

---

## Why this matters

A shop's search box: a customer types **batteries** and expects reviews that mention
"battery". They type **ice** and don't want "price" or "twice". They type **"could be
better"** and want that phrase, and the best matches first. `LIKE` and regular expressions
(Days 11 and 66) match **characters**; people search for **words**, in any grammatical
form, ranked by relevance.

PostgreSQL has a full search engine built in. For product catalogues, help-centre articles,
reviews, tickets and logs, it is often all you need, without running a separate search
server. Today you learn how it turns text into searchable words, how to write queries
safely from user input, how to rank results, and how an index makes it fast.

---

## Part 1 — Why `LIKE` isn't search

```sql
SELECT review_id, title, body FROM reviews
WHERE  title || ' ' || body ILIKE '%ice%' ORDER BY review_id;
```

```
 review_id |          title          |                body
-----------+-------------------------+-------------------------------------
         2 | Very good, very pricey  | No complaints except the price tag.
         9 | Fine for the price      | Screen is dim but usable.
        22 | Powerful little blender | Crushes ice without complaint.
        33 | Essential               | Read it twice.
(4 rows)
```

Four "matches", three of them wrong: **pr*ice***, **pr*ice***y, **tw*ice***. And the
opposite failure:

```sql
SELECT count(*) AS ilike_batteries FROM reviews WHERE title || ' ' || body ILIKE '%batteries%';
```

```
 ilike_batteries
-----------------
               0
(1 row)
```

Zero, although three reviews talk about the battery. `LIKE` has no idea what a **word** is,
that "batteries" and "battery" are the same word, or which result is most relevant. It also
can't use a normal index for `'%…%'` (Day 11).

---

## Part 2 — Documents become `tsvector`s

Full-text search first turns a **document** into a `tsvector`: a sorted list of
normalized words (**lexemes**) with their positions.

```sql
SELECT to_tsvector('english', 'The batteries are lasting a full working day');
```

```
                  to_tsvector
------------------------------------------------
 'batteri':2 'day':8 'full':6 'last':4 'work':7
(1 row)
```

What happened, step by step:

1. The text was split into **tokens** (words, numbers, email addresses, …).
2. **Stop words**, very common words like *the*, *are*, *a* that carry no search value, were
   dropped (their positions are still counted: `day` is word 8).
3. The remaining words were **stemmed** to a root form: *batteries* → `batteri`, *lasting*
   → `last`, *working* → `work`. The root needn't be a real word; it only has to be the same
   for every form of the word.

`ts_debug` shows the decision for each token:

```sql
SELECT token, dictionaries, lexemes FROM ts_debug('english', 'Batteries lasting!');
```

```
   token   |  dictionaries  |  lexemes
-----------+----------------+-----------
 Batteries | {english_stem} | {batteri}
           | {}             | ␀
 lasting   | {english_stem} | {last}
 !         | {}             | ␀
(4 rows)
```

### Configurations

`'english'` is a **text search configuration**: the rules for one language. The first
argument of `to_tsvector` chooses it:

```sql
SELECT to_tsvector('simple',  'The batteries are lasting') AS simple,
       to_tsvector('german',  'Die Häuser sind schön')      AS german,
       to_tsvector('english', 'Die Häuser sind schön')      AS german_text_as_english;
```

```
                  simple                   |       german       |        german_text_as_english
-------------------------------------------+--------------------+---------------------------------------
 'are':3 'batteries':2 'lasting':4 'the':1 | 'haus':2 'schon':4 | 'die':1 'häuser':2 'schön':4 'sind':3
(1 row)
```

- `simple` only lowercases: no stop words, no stemming. Right for names, codes and mixed
  languages.
- `german` knows German stop words (*die*, *sind*) and stems *Häuser* to `haus`.
- English rules on German text keep everything unchanged, so searching for *Haus* wouldn't
  find *Häuser*. **Use the configuration of the document's language.**

```sql
SHOW default_text_search_config;
SELECT count(*) AS configurations FROM pg_ts_config;
```

```
 default_text_search_config
----------------------------
 pg_catalog.english
(1 row)

 configurations
----------------
             29
(1 row)
```

If you call `to_tsvector(text)` **without** a configuration, it uses
`default_text_search_config`, a setting that can differ between servers or sessions. Always
pass the configuration explicitly; Part 6 shows why it also matters for indexes.

---

## Part 3 — Queries: `tsquery` and `@@`

A `tsquery` is a search condition over lexemes. `@@` asks "does this document match this
query?":

```sql
SELECT review_id, title, body FROM reviews
WHERE  to_tsvector('english', title || ' ' || body) @@ to_tsquery('english', 'batteries')
ORDER  BY review_id;
```

```
 review_id |          title           |               body
-----------+--------------------------+-----------------------------------
         3 | Best laptop I have owned | Battery lasts a full working day.
        11 | Great phone              | Battery could be better.
        16 | Good mouse               | Battery life is excellent.
(3 rows)
```

The query word was stemmed the same way (`batteri`), so all three battery reviews match.
And `ice` now finds only the blender:

```sql
SELECT review_id, body FROM reviews
WHERE  to_tsvector('english', title || ' ' || body) @@ to_tsquery('english', 'ice');
```

```
 review_id |              body
-----------+--------------------------------
        22 | Crushes ice without complaint.
(1 row)
```

### Four ways to build a query

```sql
SELECT to_tsquery('english', 'battery & !laptop')      AS to_tsquery,
       plainto_tsquery('english', 'battery life')      AS plainto,
       phraseto_tsquery('english', 'battery life')     AS phraseto,
       websearch_to_tsquery('english', '"battery life" -mouse or keyboard') AS websearch;
```

```
      to_tsquery       |      plainto       |       phraseto       |                  websearch
-----------------------+--------------------+----------------------+---------------------------------------------
 'batteri' & !'laptop' | 'batteri' & 'life' | 'batteri' <-> 'life' | 'batteri' <-> 'life' & !'mous' | 'keyboard'
(1 row)
```

| Function | Input | Meaning |
|---|---|---|
| `to_tsquery` | operator syntax: `&` and, `\|` or, `!` not, `<->` followed by, `:*` prefix, parentheses | full control; **errors** on bad syntax |
| `plainto_tsquery` | plain words | all words (`&`) |
| `phraseto_tsquery` | plain words | the words in this order (`<->`) |
| `websearch_to_tsquery` | search-box syntax: `"quoted phrase"`, `or`, `-word` | like a web search engine; **never raises a syntax error** |

`to_tsquery` is strict:

```sql
SELECT to_tsquery('english', 'battery life');
```

```
ERROR:  syntax error in tsquery: "battery life"
```

It wants operators between words. The docs say `websearch_to_tsquery` *"will never raise
syntax errors, which makes it possible to use raw user-supplied input for search"*:

```sql
SELECT websearch_to_tsquery('english', 'battery life (');
```

```
 websearch_to_tsquery
----------------------
 'batteri' & 'life'
(1 row)
```

> **Rule:** pass what users type to `websearch_to_tsquery` (or `plainto_tsquery`), never to
> `to_tsquery`. Use `to_tsquery` only for queries your code builds.

### Phrases, exclusions, prefixes

```sql
SELECT review_id, body FROM reviews
WHERE  to_tsvector('english', title || ' ' || body) @@ websearch_to_tsquery('english', '"could be better"')
ORDER  BY review_id;
```

```
 review_id |           body
-----------+---------------------------
         7 | Keyboard could be better.
        11 | Battery could be better.
(2 rows)
```

```sql
SELECT review_id, title, body FROM reviews
WHERE  to_tsvector('english', title || ' ' || body) @@ websearch_to_tsquery('english', 'great -battery')
ORDER  BY review_id;
```

```
 review_id |          title          |                 body
-----------+-------------------------+---------------------------------------
         1 | Worth every cent        | Fast, silent, great screen.
        14 | Screen too small for me | Great hardware, wrong size.
        19 | Great build             | Heavy, which I consider a feature.
        24 | Average coffee          | Convenient but not great coffee.
        36 | Great noise cancelling  | Cuts out plane engine noise entirely.
(5 rows)
```

`great -battery`: reviews containing *great* but not *battery* (review 11, "Great phone /
Battery could be better", is excluded). Prefix matching uses `:*` in `to_tsquery`, useful
for search-as-you-type:

```sql
SELECT review_id, body FROM reviews
WHERE  to_tsvector('english', title || ' ' || body) @@ to_tsquery('english', 'bat:*')
ORDER  BY review_id;
```

```
 review_id |               body
-----------+-----------------------------------
         3 | Battery lasts a full working day.
        11 | Battery could be better.
        16 | Battery life is excellent.
(3 rows)
```

### Stop words in queries

```sql
SELECT to_tsquery('english', 'the') AS query;
```

```
NOTICE:  text-search query contains only stop words or doesn't contain lexemes, ignored
 query
-------

(1 row)
```

A query made only of stop words becomes empty, with a `NOTICE`, and matches nothing. Don't
show "no results" as if the search worked: tell the user the query was too general.

### Several columns, and `NULL`

`title || ' ' || body` is `NULL` if either column is `NULL` (Day 9), and `to_tsvector(NULL)`
matches nothing. Combine columns with `coalesce`, as the docs do:

```sql
SELECT to_tsvector('english', 'Great phone' || ' ' || NULL) AS without_coalesce,
       to_tsvector('english', coalesce('Great phone', '') || ' ' || coalesce(NULL, '')) AS with_coalesce;
```

```
 without_coalesce |    with_coalesce
------------------+---------------------
 ␀                | 'great':1 'phone':2
(1 row)
```

(`title` and `body` happen to be filled for every review, but nothing guarantees it: both
columns are nullable.)

---

## Part 4 — Ranking: best matches first

`ts_rank(vector, query)` scores how well a document matches, based on how often the query's
words occur. Not all words are equal: a match in the **title** should count for more than
one in the body. `setweight` labels a vector's lexemes with a weight **A**, **B**, **C** or
**D**, and `||` combines vectors:

```sql
SELECT setweight(to_tsvector('english', 'Excellent value'), 'A')
    || setweight(to_tsvector('english', 'Does everything I need.'), 'B') AS weighted;
```

```
                  weighted
---------------------------------------------
 'everyth':4B 'excel':1A 'need':6B 'valu':2A
(1 row)
```

Ranked search for *excellent*:

```sql
SELECT r.review_id, r.title, r.body,
       round(ts_rank(setweight(to_tsvector('english', coalesce(r.title, '')), 'A')
                  || setweight(to_tsvector('english', coalesce(r.body, '')), 'B'), q)::numeric, 4) AS rank
FROM   reviews r, websearch_to_tsquery('english', 'excellent') AS q
WHERE (setweight(to_tsvector('english', coalesce(r.title, '')), 'A')
    || setweight(to_tsvector('english', coalesce(r.body, '')), 'B')) @@ q
ORDER  BY rank DESC, r.review_id;
```

```
 review_id |      title      |                   body                    |  rank
-----------+-----------------+-------------------------------------------+--------
         6 | Excellent value | Does everything I need.                   | 0.6079
        23 | Excellent       | Used daily for six months, still perfect. | 0.6079
        16 | Good mouse      | Battery life is excellent.                | 0.2432
        35 | Heavy going     | Excellent, but not a beach read.          | 0.2432
(4 rows)
```

Title matches (weight A) rank above body matches (weight B). By default the weights are
worth *"{0.1, 0.2, 0.4, 1.0}"* for D, C, B, A; you can pass your own array as the first
argument. (The comma join to `websearch_to_tsquery(…) AS q` computes the query once and
names it, Day 44.)

| Function | Ranks by |
|---|---|
| `ts_rank` | frequency of the matching lexemes |
| `ts_rank_cd` | "cover density": also rewards matching words that appear **close together** |

Both take an optional **normalization** flag for document length: by default a long
document that mentions a word many times beats a short one that's entirely about it. `1`
divides by 1 + log(length), `2` by the length, `32` scales the result into 0–1 (cosmetic,
order unchanged).

### Showing the matches: `ts_headline`

```sql
SELECT review_id, ts_headline('english', body, to_tsquery('english', 'battery'), 'StartSel=[, StopSel=]') AS snippet
FROM   reviews
WHERE  to_tsvector('english', body) @@ to_tsquery('english', 'battery')
ORDER  BY review_id;
```

```
 review_id |               snippet
-----------+-------------------------------------
         3 | [Battery] lasts a full working day.
        11 | [Battery] could be better.
        16 | [Battery] life is excellent.
(3 rows)
```

The docs warn that `ts_headline` *"uses the original document, not a `tsvector` summary,
so it can be slow"*: rank and limit first, then build headlines only for the rows you
display. Its output is also **not** safe to put into a web page unescaped.

---

## Part 5 — Building it properly

### A `tsvector` and a GIN index (preview)

Computing `to_tsvector` for every row on every search is wasted work on big tables. A
**GIN index** ("generalized inverted index") stores, for each lexeme, the rows that contain
it, like the index at the back of a book. Indexes are Day 74 and GIN in depth Day 79; here's
the shape, on a lab copy:

```sql
CREATE TABLE lab_reviews (review_id integer PRIMARY KEY, title text, body text);
INSERT INTO lab_reviews SELECT review_id, title, body FROM reviews;
CREATE INDEX lab_reviews_fts ON lab_reviews
    USING GIN (to_tsvector('english', coalesce(title, '') || ' ' || coalesce(body, '')));
```

```
CREATE TABLE
INSERT 0 36
CREATE INDEX
```

👀 **Peek** (`EXPLAIN` is Day 75; `enable_seqscan = off` forces the planner to prefer an
index even on this tiny table, so you can see it):

```sql
SET enable_seqscan = off;
EXPLAIN (COSTS OFF)
SELECT review_id FROM lab_reviews
WHERE  to_tsvector('english', coalesce(title, '') || ' ' || coalesce(body, '')) @@ to_tsquery('english', 'battery');
RESET enable_seqscan;
```

```
SET
                                                                        QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on lab_reviews
   Recheck Cond: (to_tsvector('english'::regconfig, ((COALESCE(title, ''::text) || ' '::text) || COALESCE(body, ''::text))) @@ '''batteri'''::tsquery)
   ->  Bitmap Index Scan on lab_reviews_fts
         Index Cond: (to_tsvector('english'::regconfig, ((COALESCE(title, ''::text) || ' '::text) || COALESCE(body, ''::text))) @@ '''batteri'''::tsquery)
(4 rows)

RESET
```

`Bitmap Index Scan on lab_reviews_fts`: the index was used. Now the same query **without**
the `'english'` argument:

```sql
SET enable_seqscan = off;
EXPLAIN (COSTS OFF)
SELECT review_id FROM lab_reviews
WHERE  to_tsvector(coalesce(title, '') || ' ' || coalesce(body, '')) @@ to_tsquery('english', 'battery');
RESET enable_seqscan;
```

```
SET
                                                        QUERY PLAN
---------------------------------------------------------------------------------------------------------------------------
 Seq Scan on lab_reviews
   Filter: (to_tsvector(((COALESCE(title, ''::text) || ' '::text) || COALESCE(body, ''::text))) @@ '''batteri'''::tsquery)
(2 rows)

RESET
```

`Seq Scan`: the index can't be used. The docs: *"only a query reference that uses the
2-argument version of `to_tsvector` with the same configuration name will use that index"*.
The one-argument form depends on a setting, so its result isn't guaranteed to match what's
stored in the index. **The query must repeat the indexed expression exactly.**

The other common design stores the vector in its own column, kept up to date automatically
as a *generated column* (Day 71), with the GIN index on that column. Queries then just say
`WHERE search_vector @@ q`.

```sql
DROP TABLE lab_reviews;
```

```
DROP TABLE
```

### When to use something else

| Need | PostgreSQL full-text search | Consider |
|---|---|---|
| word search, stemming, ranking over millions of rows | ✅ | |
| typo tolerance ("baterry") | ❌ | `pg_trgm` similarity (Day 79) |
| search-as-you-type on names | prefix `:*` works | `pg_trgm`, or `LIKE 'abc%'` with a suitable index |
| accent-insensitive ("jose" → "José") | via the `unaccent` extension in a custom configuration (Day 103) | |
| semantic search ("cheap laptop" → "budget notebook") | ❌ | vector embeddings with `pgvector` (Day 103) |
| facets, huge distributed indexes, advanced relevance tuning | limited | Elasticsearch / OpenSearch |

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | `LIKE '%word%'` as search | Substring false positives, missed word forms, no ranking | Full-text search |
| 2 | One-argument `to_tsvector` | Results depend on a setting; index not used | Always pass the configuration |
| 3 | User input into `to_tsquery` | Syntax errors on ordinary text | `websearch_to_tsquery` / `plainto_tsquery` |
| 4 | `title \|\| ' ' \|\| body` with a `NULL` | Whole document `NULL`, row never found | `coalesce` each column |
| 5 | Wrong language configuration | Stemming and stop words don't apply | Configuration per document language (or `simple`) |
| 6 | Query of only stop words | Empty query, matches nothing | Detect the `NOTICE`/empty query; tell the user |
| 7 | Query expression ≠ indexed expression | Index silently unused | Repeat it exactly, or use a stored vector column |
| 8 | `ts_headline` on every row | Slow: it re-parses whole documents | Rank and `LIMIT` first, then headline |
| 9 | `ts_headline` output in HTML | Not guaranteed safe | Escape it |
| 10 | Expecting typo tolerance | `baterry` finds nothing | `pg_trgm` |

---

## Interview angles

- **Junior**: "How would you implement search in PostgreSQL?" → `to_tsvector` + `@@` with a
  `tsquery`, ranking with `ts_rank`, a GIN index; not `LIKE '%x%'`.
- **Mid**: "Why didn't my full-text query use the index?" → The query's expression doesn't
  match the indexed one, typically the missing configuration argument.
- **Mid**: "What is stemming? What are stop words?" → Reducing words to a root so all forms
  match; very common words left out of the index and queries.
- **Senior**: "PostgreSQL full-text search or Elasticsearch?" → PostgreSQL when data already
  lives there and needs are word search + ranking (one system, transactional consistency, no
  sync pipeline); a dedicated engine for typo tolerance at scale, facets, complex relevance,
  or very large distributed corpora. Mention `pg_trgm` and `pgvector` as middle grounds.
- **Senior**: "How does a GIN index work for text search?" → An inverted index: lexeme →
  list of rows; good for "contains" queries; slower to update than B-tree (Day 79).

### 🏢 Reported in real interviews

- **Shopify, GitLab** (reported in backend rounds; both have published engineering posts on
  PostgreSQL search): "design product or issue search on top of PostgreSQL". Parts 3–5.
- **Amazon** (widely reported, system design): "design a search feature for product
  reviews", with follow-ups on ranking and when to move to a dedicated search engine.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| GIN / GiST / BRIN | Specialised index types for full-text, arrays/JSON, geometry and very large ordered tables. | — | Day 79 |
| `EXPLAIN` | Shows the plan PostgreSQL chose for a query: which tables it scans and how, and which indexes it uses. | `EXPLAIN SELECT * FROM products WHERE product_id = 1;` | Day 75 |
| generated column | A column computed automatically from other columns of the same row, e.g. a stored `tsvector`. | — | Day 71 |
| `pg_trgm` | An extension comparing strings by their 3-character pieces: typo-tolerant similarity and indexes for `LIKE '%x%'`. | — | Day 79 |
| `unaccent` | An extension that strips accents (`José` → `Jose`), usable inside a text search configuration. | — | Day 103 |
| `pgvector` | An extension storing vector embeddings for semantic ("meaning") search. | — | Day 103 |

---

## Practice

> **Available:** everything from Days 1–66, plus `to_tsvector`, the `tsquery` functions, `@@`,
> `setweight`, `ts_rank`/`ts_rank_cd`, `ts_headline`, `ts_debug`, and the GIN index shape.
>
> **Not available:** generated columns, `EXPLAIN` beyond the labelled peek.

### Section A — Drill (new concept only)

1. Show the `tsvector` of `'Running shoes for runners who run daily'` in `english` and in
   `simple`.
2. Which tokens of `'The quick brown foxes jumped'` are stop words in `english`? Use `ts_debug`.
3. Find reviews mentioning **screen**, in any form.
4. Find reviews mentioning **battery** but not **laptop**.
5. Find reviews with the phrase **under load**.
6. Show what `websearch_to_tsquery('english', 'fast -slow "worth every"')` becomes.
7. Run `to_tsquery('english', 'worth every')` and read the error. Fix it two ways.
8. Find reviews whose words start with **excel**.
9. Show that a document containing only a `NULL` matches nothing, and fix the concatenation.
10. Rank reviews for **great** with `ts_rank`, title weight A and body weight B. Top 3.
11. Same search with `ts_rank_cd`. Does the order change?
12. Highlight **great** in review bodies with `<b>`/`</b>`, for reviews that match.

### Section B — Combination (with Days 01–66)

13. Product search: find products whose **name or reviews** match **battery**, one row per
    product with the number of matching reviews.
14. Average rating of reviews that mention **price** vs those that don't.
15. The 10 most frequent lexemes across all review bodies (`ts_stat` returns one row per
    lexeme: `SELECT * FROM ts_stat('SELECT to_tsvector(''english'', body) FROM reviews')`).
16. Search categories by description: which match **computers**?
17. Build a search over `products` joined to `categories`: name weighted A, category name
    weighted B. Rank for **laptop**.
18. Compare `ILIKE '%eat%'` and full-text search for **eat** on review titles and bodies.
    Which rows differ, and why?

### Section C — Recall (Days 52, 60, 64, 66)

19. (Day 66) Show that `lower('ÉCOLE')` differs under `C` and `fr-x-icu`.
20. (Day 64) What is a reconciliation query, and why compare at the stored precision?
21. (Day 60) Delete the reviews of products in the Laptops category (ID 3) from a lab copy of
    `reviews`, using `DELETE … USING`.
22. (Day 52) For each signup **year**, how many customers placed an order within 30 days of
    signing up? (Day 52's cohort idea, simplified.)

### Section D — Challenge

23. Design search for a help centre with articles in English and German. How do you store
    and query them so each language is stemmed correctly, and one search box works for both?
24. A search page is slow. The query is
    `WHERE to_tsvector(title || ' ' || body) @@ to_tsquery($1) ORDER BY ts_rank(…) DESC LIMIT 20`,
    and there's a GIN index on `to_tsvector('english', title || ' ' || body)`. Find three
    problems.
25. Explain why full-text search can't find "baterry", and sketch how you'd add typo
    tolerance.

---

## Solutions

### Section A

**1.**
```sql
SELECT to_tsvector('english', 'Running shoes for runners who run daily') AS english,
       to_tsvector('simple',  'Running shoes for runners who run daily') AS simple;
```

```
                 english                 |                               simple
-----------------------------------------+---------------------------------------------------------------------
 'daili':7 'run':1,6 'runner':4 'shoe':2 | 'daily':7 'for':3 'run':6 'runners':4 'running':1 'shoes':2 'who':5
(1 row)
```

`running` and `run` share the stem `run`; `runners` stems to `runner`, a different word.

**2.**
```sql
SELECT token, lexemes FROM ts_debug('english', 'The quick brown foxes jumped') WHERE alias = 'asciiword';
```

```
 token  | lexemes
--------+---------
 The    | {}
 quick  | {quick}
 brown  | {brown}
 foxes  | {fox}
 jumped | {jump}
(5 rows)
```

An empty lexeme list `{}` means the dictionary recognized it as a stop word: only `The`.

**3.**
```sql
SELECT review_id, title, body FROM reviews
WHERE  to_tsvector('english', title || ' ' || body) @@ plainto_tsquery('english', 'screen')
ORDER  BY review_id;
```

```
 review_id |          title          |            body
-----------+-------------------------+-----------------------------
         1 | Worth every cent        | Fast, silent, great screen.
         9 | Fine for the price      | Screen is dim but usable.
        14 | Screen too small for me | Great hardware, wrong size.
(3 rows)
```

**4.**
```sql
SELECT review_id, title, body FROM reviews
WHERE  to_tsvector('english', title || ' ' || body) @@ to_tsquery('english', 'battery & !laptop')
ORDER  BY review_id;
```

```
 review_id |    title    |            body
-----------+-------------+----------------------------
        11 | Great phone | Battery could be better.
        16 | Good mouse  | Battery life is excellent.
(2 rows)
```

**5.**
```sql
SELECT review_id, body FROM reviews
WHERE  to_tsvector('english', body) @@ phraseto_tsquery('english', 'under load')
ORDER  BY review_id;
```

```
 review_id |               body
-----------+-----------------------------------
         4 | Fans spin up under any real load.
        20 | Gets warm under load.
(2 rows)
```

**6.**
```sql
SELECT websearch_to_tsquery('english', 'fast -slow "worth every"');
```

```
          websearch_to_tsquery
----------------------------------------
 'fast' & !'slow' & 'worth' <-> 'everi'
(1 row)
```

The phrase becomes `'worth' <-> 'everi'` (*every* stems to `everi`), and `-slow` becomes
`!'slow'`.

**7.**
```sql
SELECT to_tsquery('english', 'worth every');
```

```
ERROR:  syntax error in tsquery: "worth every"
```

```sql
SELECT to_tsquery('english', 'worth & every') AS with_operator, plainto_tsquery('english', 'worth every') AS plain;
```

```
   with_operator   |       plain
-------------------+-------------------
 'worth' & 'everi' | 'worth' & 'everi'
(1 row)
```

**8.**
```sql
SELECT review_id, title, body FROM reviews
WHERE  to_tsvector('english', title || ' ' || body) @@ to_tsquery('english', 'excel:*')
ORDER  BY review_id;
```

```
 review_id |      title      |                   body
-----------+-----------------+-------------------------------------------
         6 | Excellent value | Does everything I need.
        16 | Good mouse      | Battery life is excellent.
        23 | Excellent       | Used daily for six months, still perfect.
        35 | Heavy going     | Excellent, but not a beach read.
(4 rows)
```

**9.**
```sql
SELECT to_tsvector('english', 'Battery' || ' ' || NULL) @@ to_tsquery('english', 'battery') AS without,
       to_tsvector('english', coalesce('Battery', '') || ' ' || coalesce(NULL, '')) @@ to_tsquery('english', 'battery') AS with_coalesce;
```

```
 without | with_coalesce
---------+---------------
 ␀       | t
(1 row)
```

The `NULL` match result means "not found": in a `WHERE` the row is dropped.

**10.**
```sql
SELECT r.review_id, r.title,
       round(ts_rank(setweight(to_tsvector('english', r.title), 'A') || setweight(to_tsvector('english', r.body), 'B'), q)::numeric, 4) AS rank
FROM   reviews r, to_tsquery('english', 'great') AS q
WHERE (setweight(to_tsvector('english', r.title), 'A') || setweight(to_tsvector('english', r.body), 'B')) @@ q
ORDER  BY rank DESC, r.review_id
LIMIT  3;
```

```
 review_id |         title          |  rank
-----------+------------------------+--------
        11 | Great phone            | 0.6079
        19 | Great build            | 0.6079
        36 | Great noise cancelling | 0.6079
(3 rows)
```

**11.**
```sql
SELECT r.review_id, r.title,
       round(ts_rank_cd(setweight(to_tsvector('english', r.title), 'A') || setweight(to_tsvector('english', r.body), 'B'), q)::numeric, 4) AS rank
FROM   reviews r, to_tsquery('english', 'great') AS q
WHERE (setweight(to_tsvector('english', r.title), 'A') || setweight(to_tsvector('english', r.body), 'B')) @@ q
ORDER  BY rank DESC, r.review_id
LIMIT  3;
```

```
 review_id |         title          |  rank
-----------+------------------------+--------
        11 | Great phone            | 1.0000
        19 | Great build            | 1.0000
        36 | Great noise cancelling | 1.0000
(3 rows)
```

With a single-word query there's no proximity to reward, so the order is the same; the
scores are on a different scale. `ts_rank_cd` differs once a query has several words.

**12.**
```sql
SELECT review_id, ts_headline('english', body, to_tsquery('english', 'great'), 'StartSel=<b>, StopSel=</b>') AS snippet
FROM   reviews WHERE to_tsvector('english', body) @@ to_tsquery('english', 'great')
ORDER  BY review_id;
```

```
 review_id |                 snippet
-----------+-----------------------------------------
         1 | Fast, silent, <b>great</b> screen.
        14 | <b>Great</b> hardware, wrong size.
        24 | Convenient but not <b>great</b> coffee.
(3 rows)
```

### Section B

**13.**
```sql
SELECT p.product_name,
       count(r.review_id) FILTER (WHERE to_tsvector('english', r.title || ' ' || r.body) @@ q) AS matching_reviews
FROM   products p
CROSS  JOIN plainto_tsquery('english', 'battery') AS q
LEFT   JOIN reviews r ON r.product_id = p.product_id
GROUP  BY p.product_id, p.product_name, q
HAVING to_tsvector('english', p.product_name) @@ q
    OR count(r.review_id) FILTER (WHERE to_tsvector('english', r.title || ' ' || r.body) @@ q) > 0
ORDER  BY matching_reviews DESC, p.product_name;
```

```
  product_name  | matching_reviews
----------------+------------------
 Laptop Pro 14  |                1
 Smartphone X   |                1
 Wireless Mouse |                1
(3 rows)
```

**14.**
```sql
SELECT to_tsvector('english', title || ' ' || body) @@ to_tsquery('english', 'price') AS mentions_price,
       count(*) AS reviews, round(avg(rating), 2) AS avg_rating
FROM   reviews GROUP BY 1 ORDER BY 1;
```

```
 mentions_price | reviews | avg_rating
----------------+---------+------------
 f              |      34 |       4.15
 t              |       2 |       3.50
(2 rows)
```

**15.**
```sql
SELECT word, ndoc, nentry FROM ts_stat('SELECT to_tsvector(''english'', body) FROM reviews')
ORDER  BY nentry DESC, word LIMIT 10;
```

```
   word    | ndoc | nentry
-----------+------+--------
 batteri   |    3 |      3
 better    |    3 |      3
 great     |    3 |      3
 read      |    3 |      3
 bought    |    2 |      2
 complaint |    2 |      2
 could     |    2 |      2
 engin     |    2 |      2
 excel     |    2 |      2
 load      |    2 |      2
(10 rows)
```

`ndoc` is the number of documents containing the lexeme, `nentry` the total occurrences.
(The inner query is passed as a string, so its quotes are doubled, Day 13.)

**16.**
```sql
SELECT category_name, description FROM categories
WHERE  to_tsvector('english', coalesce(description, '')) @@ plainto_tsquery('english', 'computers')
ORDER  BY category_name;
```

```
 category_name |             description
---------------+--------------------------------------
 Computers     | Desktops, laptops and computing gear
 Laptops       | Portable computers
(2 rows)
```

`computing` and `computers` both stem to `comput`.

**17.**
```sql
SELECT p.product_name, c.category_name,
       round(ts_rank(setweight(to_tsvector('english', p.product_name), 'A')
                  || setweight(to_tsvector('english', coalesce(c.category_name, '')), 'B'), q)::numeric, 4) AS rank
FROM   products p
JOIN   categories c ON c.category_id = p.category_id
CROSS  JOIN to_tsquery('english', 'laptop') AS q
WHERE (setweight(to_tsvector('english', p.product_name), 'A')
    || setweight(to_tsvector('english', coalesce(c.category_name, '')), 'B')) @@ q
ORDER  BY rank DESC, p.product_name;
```

```
   product_name   | category_name |  rank
------------------+---------------+--------
 Budget Laptop 15 | Laptops       | 0.6687
 Laptop Air 13    | Laptops       | 0.6687
 Laptop Pro 14    | Laptops       | 0.6687
 Laptop Stand     | Accessories   | 0.6079
(4 rows)
```

The three laptops match in their name (weight A) **and** their category (weight B), so they
rank highest; Laptop Stand matches only by name.

**18.**
```sql
SELECT review_id, title || ' ' || body AS text,
       title || ' ' || body ILIKE '%eat%' AS by_ilike,
       to_tsvector('english', title || ' ' || body) @@ to_tsquery('english', 'eat') AS by_fts
FROM   reviews
WHERE  title || ' ' || body ILIKE '%eat%'
   OR  to_tsvector('english', title || ' ' || body) @@ to_tsquery('english', 'eat')
ORDER  BY review_id;
```

```
 review_id |                             text                             | by_ilike | by_fts
-----------+--------------------------------------------------------------+----------+--------
         1 | Worth every cent Fast, silent, great screen.                 | t        | f
        11 | Great phone Battery could be better.                         | t        | f
        14 | Screen too small for me Great hardware, wrong size.          | t        | f
        19 | Great build Heavy, which I consider a feature.               | t        | f
        24 | Average coffee Convenient but not great coffee.              | t        | f
        36 | Great noise cancelling Cuts out plane engine noise entirely. | t        | f
(6 rows)
```

Every ILIKE match is a false positive: *gr**eat***, *f**eat**ure*. No review is about eating, so
full-text search correctly finds nothing.

### Section C

**19.**
```sql
SELECT lower('ÉCOLE') AS c_lower, lower('ÉCOLE' COLLATE "fr-x-icu") AS icu_lower;
```

```
 c_lower | icu_lower
---------+-----------
 École   | école
(1 row)
```

**20.** A query comparing a denormalized copy with the value recomputed from the source of
truth, listing the rows that disagree. The copy is usually rounded when stored (e.g.
`numeric(12,2)`), while the recomputed sum can have more decimals, so compare
`stored <> round(actual, 2)`, or every fractional row shows up as false drift (Day 64).

**21.**
```sql
CREATE TABLE lab_c21 (review_id integer PRIMARY KEY, product_id integer NOT NULL);
INSERT INTO lab_c21 SELECT review_id, product_id FROM reviews;
DELETE FROM lab_c21 r USING products p WHERE p.product_id = r.product_id AND p.category_id = 3 RETURNING r.review_id, r.product_id;
DROP TABLE lab_c21;
```

```
CREATE TABLE
INSERT 0 36
 review_id | product_id
-----------+------------
         1 |          1
         2 |          1
         3 |          1
         4 |          1
         5 |          2
         6 |          2
         7 |          2
         8 |          3
         9 |          3
(9 rows)

DELETE 9
DROP TABLE
```

**22.**
```sql
SELECT extract(year FROM c.signup_date) AS signup_year, count(*) AS signups,
       count(*) FILTER (WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
                                       AND o.order_date < c.signup_date + 30)) AS ordered_in_30_days
FROM   customers c GROUP BY 1 ORDER BY 1;
```

```
 signup_year | signups | ordered_in_30_days
-------------+---------+--------------------
        2022 |       3 |                  0
        2023 |       9 |                  0
        2024 |       8 |                  5
        2025 |       4 |                  2
(4 rows)
```

### Section D

**23.** Store each article's language (`language regconfig NOT NULL`, e.g. `'english'`,
`'german'`; `regconfig` is the type of a configuration name) and build the vector with **its
own** configuration: `to_tsvector(language, title || ' ' || body)`. Index that expression
(or a stored vector column, Day 71). Query each language with its own configuration:
`WHERE to_tsvector(language, …) @@ websearch_to_tsquery(language, $1)`, so a German query is
stemmed by German rules for German rows. If the user's language is unknown, also search with
`simple` and combine the results. Expression indexes with a per-row configuration are
allowed because the configuration comes from the row, not from a setting.

**24.** (1) `to_tsvector(title || ' ' || body)` has no configuration, so it doesn't match the
indexed expression: the index is never used. (2) `to_tsquery($1)` with user input raises
errors on ordinary text; use `websearch_to_tsquery('english', $1)`. (3) `title || ' ' || body`
without `coalesce` makes rows with a `NULL` column unfindable. (Also: `ts_rank` must compute
a rank for **every** match before `LIMIT 20` can pick the best; for huge result sets that's
the remaining cost, and storing a weighted vector column helps.)

**25.** Full-text search matches **lexemes** exactly: `baterry` stems to a different string
from `batteri`, so nothing matches. Typo tolerance needs similarity between strings: the
`pg_trgm` extension compares sets of 3-character pieces (*trigrams*) and finds words
"similar enough" to the input (Day 79). A common design: run the full-text query; if it
returns nothing, look up the closest known words with `pg_trgm` and offer "did you mean
*battery*?".

---

## Day 67 Checklist

- [ ] I can explain why `LIKE` isn't search
- [ ] I can turn text into a `tsvector` and explain tokens, stop words and stemming
- [ ] I always pass a text search configuration, and I know `simple` vs language configurations
- [ ] I can write queries with `to_tsquery` operators, and use `websearch_to_tsquery` for user input
- [ ] I can search several nullable columns correctly with `coalesce`
- [ ] I can weight and rank results with `setweight` and `ts_rank`/`ts_rank_cd`
- [ ] I can highlight matches with `ts_headline`, and know its cost
- [ ] I know a GIN index on the exact query expression makes search fast
- [ ] I know when to reach for `pg_trgm`, `pgvector` or a dedicated search engine

---

## What's next

**Day 68 — JSON and `jsonb`.** Not every piece of data fits neat columns: API payloads,
settings, event properties. Tomorrow: `json` vs `jsonb`, the operators `->`, `->>`, `#>`,
`#>>`, `@>` and `?`, building and modifying documents with `jsonb_set`, turning JSON into rows
with `jsonb_array_elements` and `jsonb_to_record`, and, just as important, **when not** to
use JSON.
