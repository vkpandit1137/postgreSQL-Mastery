# Day 66 — Text Done Properly: Encoding, Collation, Case and Regular Expressions

> **Phase** 8 · Advanced Data Types
> **Level** Intermediate
> **Time** 120–150 minutes
> **Prerequisites** Days 01–65 (especially Day 5: collation and sorting; Day 11: `LIKE` and the `~` operators; Day 13: string functions)
> **New concepts** characters vs bytes (`length`, `octet_length`), UTF-8 · server and client encoding · escape strings `E'…'` · Unicode normalization (`normalize`, `IS NFC NORMALIZED`) · what a collation controls · libc vs ICU providers · the `COLLATE` clause (expressions, `ORDER BY`, columns) · collation conflicts · `CREATE COLLATION` (natural number order, case-insensitive) · deterministic vs nondeterministic collations · case mapping and the `C` ctype · collation versions and index corruption · case-insensitive design: normalize-on-write, `citext`, nondeterministic collations · full POSIX regular expressions: classes, quantifiers, greedy vs lazy, groups and back-references, word boundaries · `substring(… FROM pattern)`, `regexp_replace`, `regexp_match`/`regexp_matches`, `regexp_split_to_table`, `regexp_count`/`regexp_instr`/`regexp_substr`/`regexp_like` · regex `CHECK` constraints

---

## Why this matters

Text looks like the simplest type, and it causes some of the subtlest production bugs:

- a user signs up as `Ana@Example.com`, later logs in as `ana@example.com`, and gets a
  second account;
- `Zoë` typed on a Mac and `Zoë` pasted from a web form are **different strings**, so a
  lookup fails although they look identical;
- `ORDER BY name` sorts differently on a laptop and in production;
- an operating-system upgrade changes sort rules and silently **corrupts** indexes;
- a 255-"character" limit rejects a 70-character name full of emoji.

Today you learn what's actually stored (bytes in an encoding), what decides comparison and
sorting (collations), how to make text case-insensitive **correctly**, and the full power of
regular expressions for validating, extracting and rewriting text.

---

## Part 1 — Characters, bytes and encodings

A computer stores bytes. An **encoding** maps characters to bytes. PostgreSQL databases are
almost always **UTF-8**, where a character takes 1 to 4 bytes:

```sql
SHOW server_encoding;
SHOW client_encoding;
SELECT s, length(s) AS characters, octet_length(s) AS bytes
FROM  (VALUES ('abc'), ('é'), ('日本'), ('😀')) AS v(s);
```

```
 server_encoding
-----------------
 UTF8
(1 row)

 client_encoding
-----------------
 UTF8
(1 row)

  s   | characters | bytes
------+------------+-------
 abc  |          3 |     3
 é    |          1 |     2
 日本 |          2 |     6
 😀   |          1 |     4
(4 rows)
```

`length` counts **characters**; `octet_length` counts **bytes**. ASCII letters take 1 byte,
`é` 2, Japanese characters 3, emoji 4. So `varchar(255)` means 255 **characters** in
PostgreSQL (unlike some databases' byte limits), but storage depends on bytes.

The **server encoding** is how the database stores text, fixed when the database is created
(Day 53's `ENCODING 'UTF8'`). The **client encoding** is what your connection sends and
expects; PostgreSQL converts between them automatically. `convert_to` shows the raw bytes in
a given encoding (as a `bytea` value, Day 71, printed in hex):

```sql
SELECT convert_to('é', 'UTF8') AS utf8_bytes, convert_to('é', 'LATIN1') AS latin1_bytes;
```

```
 utf8_bytes | latin1_bytes
------------+--------------
 \xc3a9     | \xe9
(1 row)
```

The same character, two different byte sequences. Most "garbled text" bugs (`Ã©` instead
of `é`) come from bytes written in one encoding being read as another.

### Same look, different string: Unicode normalization

`é` can be written as **one** code point (U+00E9) or as `e` followed by a **combining
accent** (U+0301). They look identical, but they aren't equal:

```sql
SELECT 'é' = E'e\u0301' AS equal,
       length('é') AS composed_len, length(E'e\u0301') AS decomposed_len,
       E'e\u0301' IS NFC NORMALIZED AS decomposed_is_nfc,
       normalize(E'e\u0301', NFC) = 'é' AS equal_after_nfc;
```

```
 equal | composed_len | decomposed_len | decomposed_is_nfc | equal_after_nfc
-------+--------------+----------------+-------------------+-----------------
 f     |            1 |              2 | f                 | t
(1 row)
```

`E'…'` is an **escape string**: inside it, backslash sequences are interpreted, so
`\u0301` means "the character with code point U+0301" (and `\n` a newline, `\t` a tab). In
an ordinary `'…'` string a backslash is just a backslash:

```sql
SELECT 'a\tb' AS ordinary, E'a\tb' AS escape_string, length('a\tb') AS ordinary_len, length(E'a\tb') AS escape_len;
```

```
 ordinary | escape_string | ordinary_len | escape_len
----------+---------------+--------------+------------
 a\tb     | a       b     |            4 |          3
(1 row)
```

**NFC** is the composed
form; **NFD** splits characters into base + accents. `normalize(text, NFC)` converts, and
`IS NFC NORMALIZED` tests. Normalize user input to NFC on write when exact matching matters
(usernames, search keys).

---

## Part 2 — Collations: the rules for comparing and sorting

A **collation** decides how text **sorts** and **compares** (`<`, `=`, `ORDER BY`,
`min`/`max`), and, together with the *character type* (`LC_CTYPE`), how `upper`/`lower`
work and what counts as a letter. Every text value has one. `shopdb` was created with
`LC_COLLATE 'C'` and `LC_CTYPE 'C'` (Day 5), which means **byte order**:

```sql
SELECT datname, datcollate, datctype FROM pg_database WHERE datname = 'shopdb';
```

```
 datname | datcollate | datctype
---------+------------+----------
 shopdb  | C          | C
(1 row)
```

### Providers: libc and ICU

PostgreSQL gets collations from a **provider**: **libc** (the operating system's C library;
names like `en_US.UTF-8`) or **ICU** (the International Components for Unicode library,
the same rules on every OS for a given ICU version; names like `en-x-icu`). Check yours:

```sql
SELECT collprovider, count(*) FROM pg_collation GROUP BY collprovider ORDER BY collprovider;
```

```
 collprovider | count
--------------+-------
 c            |   375
 d            |     1
 i            |   883
(3 rows)
```

`c` = libc, `i` = ICU, `d` = the database default. If you have no `i` rows, your PostgreSQL
was built without ICU, and the ICU examples below won't run (the concepts still apply). The
exact counts depend on your system.

### The `COLLATE` clause

Six words sorted in byte order, English, Swedish and German:

```sql
SELECT w FROM (VALUES ('banana'), ('Apple'), ('cherry'), ('Date'), ('äpple'), ('zebra')) AS v(w)
ORDER BY w;
```

```
   w
--------
 Apple
 Date
 banana
 cherry
 zebra
 äpple
(6 rows)
```

```sql
SELECT string_agg(w, ' ' ORDER BY w COLLATE "en-x-icu") AS english,
       string_agg(w, ' ' ORDER BY w COLLATE "sv-x-icu") AS swedish,
       string_agg(w, ' ' ORDER BY w COLLATE "de-x-icu") AS german
FROM  (VALUES ('banana'), ('Apple'), ('cherry'), ('Date'), ('äpple'), ('zebra')) AS v(w);
```

```
               english                |               swedish                |                german
--------------------------------------+--------------------------------------+--------------------------------------
 Apple äpple banana cherry Date zebra | Apple banana cherry Date zebra äpple | Apple äpple banana cherry Date zebra
(1 row)
```

- **`C`**: by byte value. Capitals (65–90) before lowercase (97–122), and `ä` (bytes 195,
  164) after everything ASCII.
- **English**: case-insensitive at first, `ä` treated as a variant of `a`.
- **Swedish**: `ä` is a separate letter of the alphabet that comes **after `z`**.
- **German**: like English, `ä` next to `a`.

None is "wrong": sort order is a **language** rule. `COLLATE` can follow any text
expression, in `ORDER BY`, in comparisons, or in a column definition:

```sql
CREATE TABLE lab_names (
    name_local text COLLATE "sv-x-icu",
    code       text COLLATE "C"
);
SELECT column_name, collation_name FROM information_schema.columns
WHERE  table_name = 'lab_names' ORDER BY ordinal_position;
DROP TABLE lab_names;
```

```
CREATE TABLE
 column_name | collation_name
-------------+----------------
 name_local  | sv-x-icu
 code        | C
(2 rows)

DROP TABLE
```

Comparisons follow the collation too:

```sql
SELECT 'abc' < 'ABD' AS c_order, 'abc' < 'ABD' COLLATE "en-x-icu" AS english_order;
```

```
 c_order | english_order
---------+---------------
 f       | t
(1 row)
```

Two **explicit**, different collations in one comparison are an error, because PostgreSQL
won't guess:

```sql
SELECT 'a' COLLATE "C" < 'B' COLLATE "en-x-icu";
```

```
ERROR:  collation mismatch between explicit collations "C" and "en-x-icu"
LINE 1: SELECT 'a' COLLATE "C" < 'B' COLLATE "en-x-icu";
                                     ^
```

### Custom collations: natural number order

Text comparison puts `item 10` before `item 9` (character `1` < `9`). ICU can compare
digit runs **as numbers** with the `kn` ("numeric") option:

```sql
CREATE COLLATION lab_natural (provider = icu, locale = 'en-u-kn');
SELECT string_agg(w, ', ' ORDER BY w) AS plain,
       string_agg(w, ', ' ORDER BY w COLLATE lab_natural) AS natural
FROM  (VALUES ('item 10'), ('item 9'), ('item 100'), ('item 2')) AS v(w);
```

```
CREATE COLLATION
               plain               |              natural
-----------------------------------+-----------------------------------
 item 10, item 100, item 2, item 9 | item 2, item 9, item 10, item 100
(1 row)
```

### Why `C` at all?

`C` is the **fastest** collation (plain byte comparison), never changes between OS or
library versions, and is right for codes, identifiers and anything machine-generated. A
locale collation is right for text that **people** read in sorted lists. Choosing per column
is normal: `C` for SKUs and hashes, a language collation for names.

---

## Part 3 — Case mapping depends on the ctype

`upper` and `lower` follow the **character type**. Under `C`, only ASCII letters have case:

```sql
SELECT lower('ÄÖÜ') AS c_lower, lower('ÄÖÜ' COLLATE "de-x-icu") AS icu_lower,
       upper('straße') AS c_upper, upper('straße' COLLATE "de-x-icu") AS icu_upper;
```

```
 c_lower | icu_lower | c_upper | icu_upper
---------+-----------+---------+-----------
 ÄÖÜ     | äöü       | STRAßE  | STRASSE
(1 row)
```

Under `C`, `lower('ÄÖÜ')` does nothing. ICU knows German, including that `ß` uppercases to
`SS` (one character becomes two). And so `ILIKE`, which compares lowercased text, fails for
non-ASCII letters in this database:

```sql
SELECT 'Äpfel' ILIKE 'ä%' AS c_ilike, 'Äpfel' ILIKE 'ä%' COLLATE "de-x-icu" AS icu_ilike;
```

```
 c_ilike | icu_ilike
---------+-----------
 f       | t
(1 row)
```

That's the trap Day 11 warned about. Case rules are language-specific, too. In Turkish,
`i` uppercases to `İ` (dotted capital I):

```sql
SELECT upper('istanbul' COLLATE "tr-x-icu") AS turkish, upper('istanbul' COLLATE "en-x-icu") AS english;
```

```
 turkish  | english
----------+----------
 İSTANBUL | ISTANBUL
(1 row)
```

> **Rule:** case-insensitive matching with `lower()`/`ILIKE` is only as good as the ctype.
> In a `C` database it's ASCII-only. For international text use an ICU collation, or the
> techniques of Part 5.

---

## Part 4 — Collation versions: when sort rules change underneath you

An index on a text column (Day 74) stores keys **in collation order**. If the collation's
rules change, say after an operating-system upgrade ships a new libc, the stored order no
longer matches the new rules. Lookups then miss rows that are there, and unique constraints
can let duplicates in. This happened widely with **glibc 2.28** (2018), which changed the
sort order of many strings for libc collations: databases upgraded in place had silently
corrupted text indexes until they were rebuilt.

PostgreSQL records the collation **version** it used and compares it with the library's
current one:

```sql
SELECT collname, collprovider, collversion, pg_collation_actual_version(oid) AS actual_version
FROM   pg_collation WHERE collname IN ('C', 'en-x-icu', 'lab_natural') ORDER BY collname;
```

```
  collname   | collprovider | collversion | actual_version
-------------+--------------+-------------+----------------
 C           | c            | ␀           | ␀
 en-x-icu    | i            | 153.128     | 153.128
 lab_natural | i            | 153.128     | 153.128
(3 rows)
```

(`C` has no version: byte order never changes. ICU versions look like `153.128`, and yours
may differ.) When the recorded and actual versions differ, PostgreSQL logs a **"collation
version mismatch"** warning. The fix is to rebuild affected indexes (`REINDEX`, Day 79) and
then record the new version with `ALTER COLLATION … REFRESH VERSION` (or, for the database
default collation, `ALTER DATABASE … REFRESH COLLATION VERSION`). Two practical rules:
**test major OS upgrades for collation changes**, and prefer ICU or `C` for predictability.

```sql
DROP COLLATION lab_natural;
```

```
DROP COLLATION
```

---

## Part 5 — Case-insensitive design

Requirement: **emails are case-insensitive**. `Ana@X.test` and `ana@x.test` are the same
account; the second sign-up must fail, and a login with any casing must find it. Four
designs:

### (a) Normalize on write

Store only lowercase, enforced by a `CHECK`; lowercase the input in every query:

```sql
CREATE TABLE lab_accounts_a (email text PRIMARY KEY CHECK (email = lower(email)));
INSERT INTO lab_accounts_a VALUES (lower('Ana@X.test'));
INSERT INTO lab_accounts_a VALUES ('Ana@X.test');
```

```
CREATE TABLE
INSERT 0 1
ERROR:  new row for relation "lab_accounts_a" violates check constraint "lab_accounts_a_email_check"
DETAIL:  Failing row contains (Ana@X.test).
```

```sql
SELECT * FROM lab_accounts_a WHERE email = lower('ANA@x.TEST');
DROP TABLE lab_accounts_a;
```

```
   email
------------
 ana@x.test
(1 row)

DROP TABLE
```

Simple and portable, but every query must remember `lower()`, the original casing is lost,
and `lower()` is ASCII-only in a `C` database.

### (b) The `citext` type

`citext` ("case-insensitive text") is an **extension** (Day 103 covers extensions), part of
the standard PostgreSQL distribution. Its comparisons lowercase both sides automatically:

```sql
CREATE EXTENSION citext;
CREATE TABLE lab_accounts_b (email citext PRIMARY KEY);
INSERT INTO lab_accounts_b VALUES ('Ana@X.test');
INSERT INTO lab_accounts_b VALUES ('ana@x.test');
```

```
CREATE EXTENSION
CREATE TABLE
INSERT 0 1
ERROR:  duplicate key value violates unique constraint "lab_accounts_b_pkey"
DETAIL:  Key (email)=(ana@x.test) already exists.
```

```sql
SELECT email, email = 'ANA@x.TEST' AS matches, email LIKE 'ana%' AS like_works FROM lab_accounts_b;
```

```
   email    | matches | like_works
------------+---------+------------
 Ana@X.test | t       | t
(1 row)
```

The original casing is kept, equality and `LIKE` are case-insensitive, and the primary key
rejects the duplicate. But the docs warn that `citext`'s *"case-folding behavior depends on
the `LC_CTYPE` setting of your database"*. In `shopdb` (ctype `C`):

```sql
SELECT 'Apfel'::citext = 'apfel'::citext AS ascii, 'Äpfel'::citext = 'äpfel'::citext AS non_ascii;
DROP TABLE lab_accounts_b;
DROP EXTENSION citext;
```

```
 ascii | non_ascii
-------+-----------
 t     | f
(1 row)

DROP TABLE
DROP EXTENSION
```

### (c) A nondeterministic collation

A **deterministic** collation (the default) says two strings are equal only if their bytes
are identical. A **nondeterministic** ICU collation can treat different strings as equal.
The ICU locale `und-u-ks-level2` means "any language (`und`), compare strength level 2":
ignore **case** but not accents. `level1` ignores accents too:

```sql
CREATE COLLATION lab_ci (provider = icu, locale = 'und-u-ks-level2', deterministic = false);
CREATE COLLATION lab_ci_ai (provider = icu, locale = 'und-u-ks-level1', deterministic = false);
SELECT 'Ana' = 'ANA' COLLATE lab_ci AS case_insensitive,
       'José' = 'jose' COLLATE lab_ci AS ci_but_accents_matter,
       'José' = 'jose' COLLATE lab_ci_ai AS accent_insensitive,
       'Äpfel' = 'äpfel' COLLATE lab_ci AS non_ascii;
```

```
CREATE COLLATION
CREATE COLLATION
 case_insensitive | ci_but_accents_matter | accent_insensitive | non_ascii
------------------+-----------------------+--------------------+-----------
 t                | f                     | t                  | t
(1 row)
```

It follows Unicode's case rules, so non-ASCII letters work even in a `C` database. As a
column collation:

```sql
CREATE TABLE lab_accounts_c (email text COLLATE lab_ci PRIMARY KEY);
INSERT INTO lab_accounts_c VALUES ('Ana@X.test');
INSERT INTO lab_accounts_c VALUES ('ana@x.test');
```

```
CREATE TABLE
INSERT 0 1
ERROR:  duplicate key value violates unique constraint "lab_accounts_c_pkey"
DETAIL:  Key (email)=(ana@x.test) already exists.
```

```sql
SELECT email FROM lab_accounts_c WHERE email = 'ANA@x.TEST';
```

```
   email
------------
 Ana@X.test
(1 row)
```

The limitation in PostgreSQL 16: pattern matching isn't supported with nondeterministic
collations:

```sql
SELECT email FROM lab_accounts_c WHERE email LIKE 'ana%';
```

```
ERROR:  nondeterministic collations are not supported for LIKE
```

```sql
SELECT email FROM lab_accounts_c WHERE email ~ '^ana';
```

```
ERROR:  nondeterministic collations are not supported for regular expressions
```

The workaround is to compare under a deterministic collation for that expression, e.g.
`lower(email) COLLATE "C" LIKE 'ana%'`. (PostgreSQL 18 allows `LIKE` with nondeterministic
collations.) Nondeterministic collations are also slower than `C`, since every comparison
runs ICU's algorithm.

```sql
DROP TABLE lab_accounts_c;
```

```
DROP TABLE
```

### (d) A unique index on `lower(email)`

`CREATE UNIQUE INDEX … ON accounts (lower(email))` makes uniqueness case-insensitive while
storing the original casing; queries must then use `lower(email) = lower($1)` to use it.
It's the most common design in practice and portable to other databases; expression indexes
are Day 79.

| Design | Keeps original casing | Non-ASCII in a `C` database | `LIKE`/regex | Queries must remember |
|---|---|---|---|---|
| (a) normalize + `CHECK` | no | ASCII only (via `lower`) | yes | `lower()` on input |
| (b) `citext` | yes | ASCII only (ctype-dependent) | yes | nothing |
| (c) nondeterministic collation | yes | ✅ correct | ❌ in 16 (✅ in 18) | nothing |
| (d) unique index on `lower()` | yes | ASCII only (via `lower`) | yes | `lower()` on both sides |

The docs' own advice on `citext`: *"Consider using nondeterministic collations instead of
this module… they handle more Unicode special cases correctly."* For emails (ASCII in
practice), (a), (b) and (d) all work; for international names, (c).

```sql
DROP COLLATION lab_ci;
DROP COLLATION lab_ci_ai;
```

```
DROP COLLATION
DROP COLLATION
```

---

## Part 6 — Regular expressions in full

Day 11 introduced `~` (matches, case-sensitive), `~*` (case-insensitive) and `!~`/`!~*`.
PostgreSQL's regular expressions are POSIX "advanced regular expressions" (AREs). The
syntax you'll use daily:

| Pattern | Matches |
|---|---|
| `.` | any character |
| `^` `$` | start, end of the string |
| `[abc]` `[^abc]` `[a-z]` | one of, none of, a range |
| `\d` `\w` `\s` | digit, word character (letter, digit, `_`), whitespace |
| `\D` `\W` `\S` | their opposites |
| `[[:alpha:]]` `[[:digit:]]` `[[:space:]]` | POSIX classes (inside brackets) |
| `*` `+` `?` | 0 or more, 1 or more, 0 or 1 |
| `{n}` `{n,}` `{n,m}` | exactly n, at least n, n to m |
| `*?` `+?` `??` `{n,m}?` | the same, but **lazy** (as few as possible) |
| `( … )` | group; captures the match for later use |
| `(?: … )` | group without capturing |
| `a\|b` | alternation |
| `\m` `\M` `\y` | start of a word, end of a word, either |
| `\.` `\(` `\\` | a literal `.`, `(`, `\` |

```sql
SELECT 'cat'    ~ '\mcat\M' AS whole_word,
       'concat' ~ '\mcat\M' AS inside_word,
       'a.c'    ~ 'a\.c'    AS literal_dot,
       'abc'    ~ 'a\.c'    AS dot_needs_escape,
       'aaa'    ~ '^a{2,3}$' AS two_to_three;
```

```
 whole_word | inside_word | literal_dot | dot_needs_escape | two_to_three
------------+-------------+-------------+------------------+--------------
 t          | f           | t           | f                | t
(1 row)
```

An invalid pattern is an error at run time:

```sql
SELECT 'x' ~ '(';
```

```
ERROR:  invalid regular expression: parentheses () not balanced
```

### Extracting: `substring(… FROM pattern)`

Returns the part that matched, or the first **parenthesized group** if there is one:

```sql
SELECT email,
       substring(email FROM '^[^@]+')  AS local_part,
       substring(email FROM '@(.+)$')  AS domain
FROM   customers ORDER BY customer_id LIMIT 3;
```

```
          email           |  local_part  |   domain
--------------------------+--------------+-------------
 anna.mueller@example.com | anna.mueller | example.com
 rajesh.kumar@example.com | rajesh.kumar | example.com
 emily.carter@example.com | emily.carter | example.com
(3 rows)
```

### Greedy vs lazy

```sql
SELECT substring('<b>x</b> and <b>y</b>' FROM '<b>(.*)</b>')  AS greedy,
       substring('<b>x</b> and <b>y</b>' FROM '<b>(.*?)</b>') AS lazy;
```

```
     greedy     | lazy
----------------+------
 x</b> and <b>y | x
(1 row)
```

`.*` grabs as much as possible (up to the **last** `</b>`); `.*?` as little as possible.

### Rewriting: `regexp_replace`

`regexp_replace(source, pattern, replacement [, flags])`. By default only the **first** match
is replaced; flag `g` replaces all, `i` ignores case. `\1`, `\2` in the replacement insert
captured groups:

```sql
SELECT regexp_replace('a  b    c', '\s+', ' ')      AS first_only,
       regexp_replace('a  b    c', '\s+', ' ', 'g') AS all_runs,
       regexp_replace('2025-03-10', '(\d{4})-(\d{2})-(\d{2})', '\3/\2/\1') AS reordered,
       regexp_replace('Tel: +49 30 1234', '[^0-9+]', '', 'g') AS digits_only;
```

```
 first_only | all_runs | reordered  | digits_only
------------+----------+------------+-------------
 a b    c   | a b c    | 10/03/2025 | +49301234
(1 row)
```

### All matches: `regexp_matches`, `regexp_match`

`regexp_match` returns the **first** match's groups; `regexp_matches` with flag `g` returns
**one row per match**. Both return an **array** of the captured groups (arrays are Day 69;
`[1]` picks the first element):

```sql
SELECT regexp_match('ana@acme.test', '^([^@]+)@(.+)$') AS groups,
       (regexp_match('ana@acme.test', '^([^@]+)@(.+)$'))[2] AS second_group;
```

```
     groups      | second_group
-----------------+--------------
 {ana,acme.test} | acme.test
(1 row)
```

```sql
SELECT regexp_matches('a1b22c333', '\d+', 'g') AS each_match;
```

```
 each_match
------------
 {1}
 {22}
 {333}
(3 rows)
```

### Splitting: `regexp_split_to_table`

```sql
SELECT part FROM regexp_split_to_table('red, green ,blue', '\s*,\s*') AS part;
```

```
 part
-------
 red
 green
 blue
(3 rows)
```

A set-returning function, used in `FROM` like `generate_series` (Day 42).

### Counting and positions (PostgreSQL 15+)

PostgreSQL 15 added four functions *"for compatibility with other relational systems"*:

```sql
SELECT regexp_count('banana', 'an')               AS how_many,
       regexp_instr('banana', 'an', 1, 2)         AS second_match_starts_at,
       regexp_substr('order-2025-17', '\d+', 1, 2) AS second_number,
       regexp_like('Abc', '^a', 'i')              AS like_ignore_case;
```

```
 how_many | second_match_starts_at | second_number | like_ignore_case
----------+------------------------+---------------+------------------
        2 |                      4 | 17            | t
(1 row)
```

### Validating with a regex `CHECK`

`shopdb`'s phones look like `+49-30-1234567`: a country code, an area code, a number.
Check them:

```sql
SELECT count(*) FILTER (WHERE phone ~ '^\+\d{1,3}-\d{1,4}-\d{6,8}$') AS valid,
       count(*) FILTER (WHERE phone !~ '^\+\d{1,3}-\d{1,4}-\d{6,8}$') AS invalid,
       count(*) FILTER (WHERE phone IS NULL) AS missing
FROM   customers;
```

```
 valid | invalid | missing
-------+---------+---------
    19 |       0 |       5
(1 row)
```

The same pattern as a constraint on a lab copy:

```sql
CREATE TABLE lab_phones (customer_id integer PRIMARY KEY,
                         phone text CHECK (phone ~ '^\+\d{1,3}-\d{1,4}-\d{6,8}$'));
INSERT INTO lab_phones SELECT customer_id, phone FROM customers;
INSERT INTO lab_phones VALUES (100, '030 1234567');
```

```
CREATE TABLE
INSERT 0 24
ERROR:  new row for relation "lab_phones" violates check constraint "lab_phones_phone_check"
DETAIL:  Failing row contains (100, 030 1234567).
```

⚠️ Keep validation patterns **simple**. A "complete" email regex is famously long and still
wrong; check the basic shape (`^[^@\s]+@[^@\s]+\.[^@\s]+$`) and verify ownership by sending
an email.

```sql
DROP TABLE lab_phones;
```

```
DROP TABLE
```

### Regex and performance

`~`, `ILIKE` and `LIKE '%x%'` can't use a normal B-tree index (Day 74), so on big tables
they scan every row. The `pg_trgm` extension adds indexes that support them (Day 79), and
for searching words in documents, full-text search (tomorrow) is the right tool.

---

## Traps & Gotchas

| # | Trap | What happens | Fix |
|---|---|---|---|
| 1 | Assuming characters = bytes | Byte limits or sizes wrong for non-ASCII | `length` vs `octet_length` |
| 2 | Composed vs decomposed Unicode | Identical-looking strings not equal | `normalize(…, NFC)` on write |
| 3 | `lower()`/`ILIKE` in a `C`-ctype database | Non-ASCII letters keep their case | ICU collation, or nondeterministic collation |
| 4 | `citext` for international text | Same ctype limitation | Nondeterministic collation |
| 5 | Expecting one universal sort order | Swedish `ä` after `z`; `C` puts capitals first | Choose the collation per column or query |
| 6 | Mixing explicit collations | *collation mismatch* error | Make one side match |
| 7 | OS upgrade changing libc collations | Silently corrupted text indexes | Check versions, `REINDEX`, prefer ICU/`C` |
| 8 | `LIKE`/regex on a nondeterministic column (PG16) | Error | Compare with an explicit deterministic collation |
| 9 | `regexp_replace` without `g` | Only the first match replaced | Add the `g` flag |
| 10 | Greedy `.*` | Matches too much | Lazy `.*?`, or a negated class `[^<]*` |
| 11 | Unescaped `.` `(` `+` in patterns | Matches the wrong thing or errors | Escape with `\` |
| 12 | "Perfect" email regex | Rejects valid addresses, accepts bad ones | Simple shape check + confirmation email |

---

## Interview angles

- **Junior**: "How do you do a case-insensitive search?" → `ILIKE` or `lower(col) =
  lower($1)`; mention it's ASCII-only under the `C` locale, and indexes (Day 79).
- **Mid**: "How would you make emails unique regardless of case?" → Compare the four designs;
  pick one and justify (unique index on `lower(email)` or `citext` for ASCII emails;
  nondeterministic collation for international data).
- **Mid**: "What's a collation?" → Rules for comparison and sorting (plus case mapping via
  ctype); per database, column or expression; libc vs ICU.
- **Senior**: "After an OS upgrade some queries miss rows and a unique constraint has
  duplicates. What happened?" → Collation version change (e.g. glibc 2.28) left text indexes
  ordered by old rules; `REINDEX` affected indexes and refresh the collation version; use ICU
  or `C` and test upgrades.
- **Senior**: "Why can't `varchar(10)` hold 10 bytes of emoji?" → It's 10 characters in
  PostgreSQL; emoji are 4 bytes each, so 10 emoji = 40 bytes (fits). Knowing the char/byte
  distinction is the point.

### 🏢 Reported in real interviews

- **Amazon, Microsoft** (widely reported, backend): "usernames must be unique ignoring case:
  how?" Part 5.
- **Google, Meta** (reported, data-engineering): regex extraction tasks such as "extract the
  domain from emails" or "normalize phone numbers". Part 6. Several LeetCode database problems
  are regex problems, e.g. **1517. Find Users With Valid E-Mails**.


### 📖 Terms used above that you haven't learned yet

The answers above mention a few ideas from later in the program. You only
need to *recognise* them today (RULES.md → R18): what each is, and where it
lives. Run the **▶ See it now** commands — seeing beats reading.

| Term | What it means | ▶ See it now | Taught on |
|---|---|---|---|
| index (B-tree) | A lookup structure — like the index at the back of a book — that lets PostgreSQL find rows without reading the whole table. B-tree is the default kind: a sorted tree of values. | `\d products` — the `Indexes:` section lists `products_pkey … btree (product_id)`, an index PostgreSQL built automatically for the primary key. | Day 74 |
| `bytea` | A column type holding raw bytes; psql prints it in hex (`\x…`). | `SELECT convert_to('é', 'UTF8');` | Day 71 |
| array | A single value holding a list, like `{ana,acme.test}`; `[n]` picks element n. | `SELECT (ARRAY['a', 'b'])[2];` | Day 69 |
| extension | An add-on module installed into a database (`CREATE EXTENSION`), such as `citext`, `unaccent` or `pg_trgm`. | `SELECT name FROM pg_available_extensions WHERE name = 'citext';` | Day 103 |
| expression index | An index on the result of an expression such as `lower(email)`, so queries using that expression can use it. | — | Day 79 |
| `REINDEX` | Rebuilds an index from the table's data, e.g. after a collation change. | — | Day 79 |
| `pg_trgm` | An extension whose indexes speed up `LIKE '%x%'`, `ILIKE` and regex searches. | — | Day 79 |
| full-text search | Searching documents by **words** (with stemming and ranking) rather than characters. | `SELECT to_tsvector('english', 'running dogs');` | Day 67 |

---

## Practice

> **Available:** everything from Days 1–65, plus encodings, normalization, collations,
> `CREATE COLLATION`, `citext`, and the regex functions above.
>
> **Not available:** `CREATE INDEX`, full-text search, arrays beyond reading a regex result
> with `[n]`.
>
> Create only `lab_` tables and collations, and drop them (and the `citext` extension) when
> you're done.

### Section A — Drill (new concept only)

1. Show the character and byte lengths of `'naïve'`, `'Zoë'` and `'€100'`.
2. Show that `'Zoë'` written as `Zo` + `e` + U+0308 differs from `'Zoë'`, and fix it with
   `normalize`.
3. Sort the words `Ö, o, z, O, Z` in byte order and with `sv-x-icu`.
4. Create a column with `COLLATE "C"` and read its collation from `information_schema`.
5. Compare `'a' < 'B'` under `C` and under `en-x-icu`. Why do they differ?
6. Create a natural-order collation and sort `v1.10, v1.9, v1.2`.
7. Show `upper('ğ')` under `C` and under `tr-x-icu`.
8. Create a case-insensitive nondeterministic collation and test `'SQL' = 'sql'` and
   `'SQL' = 'sqI'` (capital I) with it.
9. Extract the country code (digits after `+`) from every `shopdb` phone. First 5 rows.
10. Replace every run of digits in `'a1b22c333'` with `#`.
11. Count the vowels in `'Designing Data-Intensive Applications'`, case-insensitively.
12. Split `'2025-03-10T09:30:00'` on `-`, `T` and `:` into rows.

### Section B — Combination (with Days 01–65)

13. Data-quality check: every email should start with the customer's first name in
    lowercase, then a dot (`anna.mueller@…`). Count the customers that pass and fail.
14. Products whose name contains a standalone number (a whole word of digits), with that
    number extracted as an integer, sorted by it.
15. Normalize `shopdb` phones to E.164 style (`+49-30-1234567` → `+49301234567`: remove the
    dashes). Show 3 rows, and prove every non-null result matches `^\+\d{8,15}$`.
16. Build `lab_tags (name text COLLATE <case-insensitive collation> PRIMARY KEY)` and show that
    inserting `SQL`, `sql` and `Sql` keeps one.
17. The five most common **letters** across all product names, case-insensitive (Day 42's
    `generate_series` or `regexp_split_to_table` to get one row per character).
18. A `CHECK` that a SKU looks like `AB-1234` (two capital letters, a dash, four digits).
    Insert one valid and two invalid values.

### Section C — Recall (Days 51, 59, 63, 65)

19. (Day 65) Write the composite foreign key that makes a ticket's assignee a member of the
    ticket's team.
20. (Day 63) R(A, B, C) with A → B, B → C. Is it in 3NF? Decompose to BCNF.
21. (Day 59) Insert two rows and return their generated IDs in one statement.
22. (Day 51) Each product's price and its rank within its category (dense, most expensive
    first). Show category 3.

### Section D — Challenge

23. Design case-insensitive, accent-insensitive **search** of customer names ("jose" finds
    "José") while keeping exact display names, in PostgreSQL 16. Show the comparison and
    explain its limits.
24. A team migrates a database from `en_US.UTF-8` (libc) on an old Linux to a new server, and
    afterwards `SELECT … WHERE name = 'X'` misses rows that a sequential scan finds. Explain
    and give the remediation plan.
25. Write a single `regexp_replace` that turns `"Smith, John"` into `"John Smith"` for any
    `Last, First` input, and explain each part of the pattern.

---

## Solutions

### Section A

**1.**
```sql
SELECT s, length(s) AS characters, octet_length(s) AS bytes FROM (VALUES ('naïve'), ('Zoë'), ('€100')) AS v(s);
```

```
   s   | characters | bytes
-------+------------+-------
 naïve |          5 |     6
 Zoë   |          3 |     4
 €100  |          4 |     6
(3 rows)
```

`€` takes 3 bytes in UTF-8.

**2.**
```sql
SELECT 'Zoë' = E'Zoe\u0308' AS equal, normalize(E'Zoe\u0308', NFC) = 'Zoë' AS equal_after_nfc;
```

```
 equal | equal_after_nfc
-------+-----------------
 f     | t
(1 row)
```

**3.**
```sql
SELECT string_agg(w, ' ' ORDER BY w) AS bytes, string_agg(w, ' ' ORDER BY w COLLATE "sv-x-icu") AS swedish
FROM (VALUES ('Ö'), ('o'), ('z'), ('O'), ('Z')) AS v(w);
```

```
   bytes   |  swedish
-----------+-----------
 O Z o z Ö | o O z Z Ö
(1 row)
```

In Swedish, `Ö` is the last letter of the alphabet.

**4.**
```sql
CREATE TABLE lab_codes (code text COLLATE "C");
SELECT column_name, collation_name FROM information_schema.columns WHERE table_name = 'lab_codes';
DROP TABLE lab_codes;
```

```
CREATE TABLE
 column_name | collation_name
-------------+----------------
 code        | C
(1 row)

DROP TABLE
```

**5.**
```sql
SELECT 'a' < 'B' AS c_order, 'a' < 'B' COLLATE "en-x-icu" AS english;
```

```
 c_order | english
---------+---------
 f       | t
(1 row)
```

Under `C`, `'a'` (byte 97) sorts after `'B'` (byte 66). English compares the letters first
and case only as a tie-breaker, so `a` comes before `b`.

**6.**
```sql
CREATE COLLATION lab_versions (provider = icu, locale = 'en-u-kn');
SELECT string_agg(v, ', ' ORDER BY v COLLATE lab_versions) AS natural FROM (VALUES ('v1.10'), ('v1.9'), ('v1.2')) AS t(v);
DROP COLLATION lab_versions;
```

```
CREATE COLLATION
      natural
-------------------
 v1.2, v1.9, v1.10
(1 row)

DROP COLLATION
```

**7.**
```sql
SELECT upper('ğ') AS c_upper, upper('ğ' COLLATE "tr-x-icu") AS turkish_upper;
```

```
 c_upper | turkish_upper
---------+---------------
 ğ       | Ğ
(1 row)
```

**8.**
```sql
CREATE COLLATION lab_ci8 (provider = icu, locale = 'und-u-ks-level2', deterministic = false);
SELECT 'SQL' = 'sql' COLLATE lab_ci8 AS same_word, 'SQL' = 'sqI' COLLATE lab_ci8 AS capital_i;
DROP COLLATION lab_ci8;
```

```
CREATE COLLATION
 same_word | capital_i
-----------+-----------
 t         | f
(1 row)

DROP COLLATION
```

`sqI` lowercases to `sqi`, not `sql`: case-insensitive doesn't mean "looks similar".

**9.**
```sql
SELECT customer_id, phone, substring(phone FROM '^\+(\d+)') AS country_code
FROM   customers WHERE phone IS NOT NULL ORDER BY customer_id LIMIT 5;
```

```
 customer_id |      phone      | country_code
-------------+-----------------+--------------
           1 | +49-30-1234567  | 49
           2 | +91-11-4455667  | 91
           4 | +86-21-5566778  | 86
           5 | +39-06-778899   | 39
           6 | +44-20-33445566 | 44
(5 rows)
```

**10.**
```sql
SELECT regexp_replace('a1b22c333', '\d+', '#', 'g');
```

```
 regexp_replace
----------------
 a#b#c#
(1 row)
```

**11.**
```sql
SELECT regexp_count('Designing Data-Intensive Applications', '[aeiou]', 1, 'i') AS vowels;
```

```
 vowels
--------
     14
(1 row)
```

**12.**
```sql
SELECT part FROM regexp_split_to_table('2025-03-10T09:30:00', '[-T:]') AS part;
```

```
 part
------
 2025
 03
 10
 09
 30
 00
(6 rows)
```

### Section B

**13.**
```sql
SELECT substring(email FROM '^([^.@]+)\.') = lower(first_name) AS passes, count(*)
FROM   customers GROUP BY 1 ORDER BY 1;
```

```
 passes | count
--------+-------
 t      |    24
(1 row)
```

`^([^.@]+)\.` captures everything from the start up to the first dot (stopping at `@` too),
so the group is the first-name part. All 24 pass. Careful with `NULL`: an email without a
dot gives a `NULL` group, so `=` gives `NULL`, which appears here as a third row instead of
as a failure. `substring(…) IS NOT DISTINCT FROM lower(first_name)` (Day 9) turns it into
`false`.

**14.**
```sql
SELECT product_name, substring(product_name FROM '\m(\d+)\M')::integer AS number
FROM   products WHERE product_name ~ '\m\d+\M' ORDER BY number, product_name;
```

```
   product_name   | number
------------------+--------
 Tablet 10        |     10
 Laptop Air 13    |     13
 Laptop Pro 14    |     14
 Budget Laptop 15 |     15
 Old Phone 2020   |   2020
(5 rows)
```

`Blender 500W` doesn't match: `500W` isn't a whole word of digits. `USB-C` has no digits.

**15.**
```sql
SELECT customer_id, phone, regexp_replace(phone, '-', '', 'g') AS e164
FROM   customers WHERE phone IS NOT NULL ORDER BY customer_id LIMIT 3;
```

```
 customer_id |     phone      |     e164
-------------+----------------+--------------
           1 | +49-30-1234567 | +49301234567
           2 | +91-11-4455667 | +91114455667
           4 | +86-21-5566778 | +86215566778
(3 rows)
```

```sql
SELECT count(*) AS normalized, count(*) FILTER (WHERE regexp_replace(phone, '-', '', 'g') !~ '^\+\d{8,15}$') AS bad
FROM   customers WHERE phone IS NOT NULL;
```

```
 normalized | bad
------------+-----
         19 |   0
(1 row)
```

**16.**
```sql
CREATE COLLATION lab_ci16 (provider = icu, locale = 'und-u-ks-level2', deterministic = false);
CREATE TABLE lab_tags (name text COLLATE lab_ci16 PRIMARY KEY);
INSERT INTO lab_tags VALUES ('SQL') ON CONFLICT DO NOTHING;
INSERT INTO lab_tags VALUES ('sql') ON CONFLICT DO NOTHING;
INSERT INTO lab_tags VALUES ('Sql') ON CONFLICT DO NOTHING;
SELECT * FROM lab_tags;
DROP TABLE lab_tags;
DROP COLLATION lab_ci16;
```

```
CREATE COLLATION
CREATE TABLE
INSERT 0 1
INSERT 0 0
INSERT 0 0
 name
------
 SQL
(1 row)

DROP TABLE
DROP COLLATION
```

The first spelling wins and is kept as typed.

**17.**
```sql
SELECT lower(ch) AS letter, count(*) AS uses
FROM   products, regexp_split_to_table(product_name, '') AS ch
WHERE  ch ~ '[[:alpha:]]'
GROUP  BY lower(ch)
ORDER  BY uses DESC, letter
LIMIT  5;
```

```
 letter | uses
--------+------
 e      |   39
 a      |   31
 o      |   23
 n      |   22
 p      |   20
(5 rows)
```

Splitting on the empty pattern gives one row per character. (The comma join to a function
using `product_name` is the implicit `LATERAL` from Day 44.)

**18.**
```sql
CREATE TABLE lab_skus (sku text PRIMARY KEY CHECK (sku ~ '^[A-Z]{2}-\d{4}$'));
INSERT INTO lab_skus VALUES ('AB-1234');
INSERT INTO lab_skus VALUES ('ab-1234');
```

```
CREATE TABLE
INSERT 0 1
ERROR:  new row for relation "lab_skus" violates check constraint "lab_skus_sku_check"
DETAIL:  Failing row contains (ab-1234).
```

```sql
INSERT INTO lab_skus VALUES ('AB-123');
```

```
ERROR:  new row for relation "lab_skus" violates check constraint "lab_skus_sku_check"
DETAIL:  Failing row contains (AB-123).
```

`[A-Z]` is matched against the case under the column's collation; in a `C` database it's
exactly the 26 ASCII capitals.

```sql
DROP TABLE lab_skus;
```

```
DROP TABLE
```

### Section C

**19.**
```sql
-- norun
FOREIGN KEY (team_id, assignee_id) REFERENCES team_members (team_id, agent_id)
```
`team_members` has the composite primary key `(team_id, agent_id)`; a `NULL` assignee isn't
checked (`MATCH SIMPLE`), so unassigned tickets are allowed.

**20.** Key A. `B → C` has a non-superkey determinant and C isn't prime: not 3NF (2NF only).
BCNF: (A, B) and (B, C). Lossless (shared B is the key of (B, C)) and dependency-preserving.

**21.**
```sql
CREATE TABLE lab_c21 (id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, note text NOT NULL);
INSERT INTO lab_c21 (note) VALUES ('one'), ('two') RETURNING id;
DROP TABLE lab_c21;
```

```
CREATE TABLE
 id
----
  1
  2
(2 rows)

INSERT 0 2
DROP TABLE
```

**22.**
```sql
SELECT product_name, price, dense_rank() OVER (PARTITION BY category_id ORDER BY price DESC) AS rnk
FROM   products WHERE category_id = 3 ORDER BY rnk, product_name;
```

```
   product_name   |  price  | rnk
------------------+---------+-----
 Laptop Pro 14    | 1899.00 |   1
 Laptop Air 13    | 1099.00 |   2
 Budget Laptop 15 |  549.00 |   3
(3 rows)
```

### Section D

**23.** Use an accent- and case-insensitive nondeterministic collation **for the comparison**,
leaving the column as it is:

```sql
CREATE COLLATION lab_search (provider = icu, locale = 'und-u-ks-level1', deterministic = false);
SELECT n FROM (VALUES ('José'), ('Jose'), ('JOSÉ'), ('Josefa')) AS v(n)
WHERE  n = 'jose' COLLATE lab_search ORDER BY n;
DROP COLLATION lab_search;
```

```
CREATE COLLATION
  n
------
 JOSÉ
 Jose
 José
(3 rows)

DROP COLLATION
```

Limits in PostgreSQL 16: it's **equality**, not prefix or substring search (`LIKE` and regex
aren't supported with nondeterministic collations until 18), and without an index (Day 79)
it scans every row. For "starts with" or fuzzy search, the alternatives are the `unaccent`
extension with `lower()` (Day 103), `pg_trgm` (Day 79), or full-text search (Day 67).

**24.** The new server's C library sorts some strings differently (as glibc 2.28 did), so
B-tree indexes on text columns, built with the old order, are no longer in the order the new
comparisons expect. Index lookups take wrong branches and miss rows; a sequential scan
compares row by row and finds them. Unique indexes may now allow duplicates. Plan: (1) look
for "collation version mismatch" warnings and compare `collversion` with
`pg_collation_actual_version`; (2) `REINDEX` every index on text columns that use the affected
collations (Day 79), after checking unique ones for duplicates the bad index let in; (3)
`ALTER DATABASE … REFRESH COLLATION VERSION` / `ALTER COLLATION … REFRESH VERSION`; (4) in
future, test upgrades, or use ICU or `C` collations whose versions you control.

**25.**
```sql
SELECT regexp_replace('Smith, John', '^\s*([^,]+?)\s*,\s*(.+?)\s*$', '\2 \1') AS reordered;
```

```
 reordered
------------
 John Smith
(1 row)
```

`^\s*`: start, optional spaces. `([^,]+?)`: group 1, the last name, characters up to the
comma (lazy, so trailing spaces aren't included). `\s*,\s*`: the comma and any spaces around
it. `(.+?)`: group 2, the first name. `\s*$`: trailing spaces, end. The replacement `\2 \1`
puts group 2, a space, group 1.

---

## Day 66 Checklist

- [ ] I can tell characters from bytes and explain UTF-8's variable width
- [ ] I know composed and decomposed Unicode strings differ, and how to normalize
- [ ] I can explain what a collation controls, and the difference between libc, ICU and `C`
- [ ] I can apply `COLLATE` to expressions, `ORDER BY` and columns, and create a collation
- [ ] I know `lower`/`ILIKE`/`citext` are ASCII-only under the `C` ctype
- [ ] I can explain the collation-version index corruption risk and its remedy
- [ ] I can compare four case-insensitive designs and choose one
- [ ] I can write regexes with classes, quantifiers, groups, lazy matching and word boundaries
- [ ] I can use `substring`, `regexp_replace`, `regexp_match(es)`, `regexp_split_to_table` and the `regexp_count` family

---

## What's next

**Day 67 — Full-text search.** `LIKE` and regex find **characters**; people search for
**words**, in any form ("running" should find "run"), ranked by relevance. Tomorrow:
`tsvector` and `tsquery`, `to_tsvector`/`to_tsquery`/`websearch_to_tsquery`, the `@@` match
operator, dictionaries and stemming, ranking with `ts_rank`, and the GIN index that makes it
fast.
