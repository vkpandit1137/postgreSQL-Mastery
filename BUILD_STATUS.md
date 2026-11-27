# BUILD_STATUS.md — what exists so far

This program is being written in order, one phase at a time, because every day
file must obey the Waterfall Rule (`RULES.md` → R3): it may only use concepts
introduced on earlier days. Writing them out of order would break that guarantee.

This file tracks which day files exist. Delete it once the program is complete.

---

## ✅ Complete and ready to use

### Program scaffolding
| File | Status |
|---|---|
| `README.md` | ✅ |
| `RULES.md` | ✅ the teaching contract: 18 teacher rules (R1–R18), 10 learner rules (L1–L10) |
| `STRUCTURE.md` | ✅ full 115-day tree, all phases specified |
| `PROGRESS.md` | ✅ tracker with every day and checkpoint |

### Practice database — everything the 115 days run against
| File | Status |
|---|---|
| `datasets/00_create_database.sql` | ✅ |
| `datasets/01_schema.sql` | ✅ 9 tables |
| `datasets/02_data.sql` | ✅ 334 seed rows |
| `datasets/99_reset.sql` | ✅ |
| `datasets/90_bigdata.sql` | ✅ 16M rows for Phase 9 |
| `datasets/DATA_DICTIONARY.md` | ✅ every table and column documented |

### Phase 1 — Foundations (Days 1–6) — **complete**
| Day | File | Status |
|---|---|---|
| 01 | `phase-01-foundations/day-01-install-and-psql.md` | ✅ |
| 02 | `phase-01-foundations/day-02-relational-model-and-select.md` | ✅ |
| 03 | `phase-01-foundations/day-03-build-practice-db-and-select-from.md` | ✅ |
| 04 | `phase-01-foundations/day-04-columns-aliases-expressions.md` | ✅ |
| 05 | `phase-01-foundations/day-05-order-by-limit-distinct.md` | ✅ |
| 06 | `phase-01-foundations/day-06-checkpoint-1.md` | ✅ 60-problem checkpoint |

### Phase 2 — Filtering & Expressions (Days 7–18) — **complete**
| Day | File | Status |
|---|---|---|
| 07 | `phase-02-filtering/day-07-where-comparison.md` | ✅ |
| 08 | `phase-02-filtering/day-08-and-or-not-precedence.md` | ✅ |
| 09 | `phase-02-filtering/day-09-null-and-three-valued-logic.md` | ✅ the keystone day |
| 10 | `phase-02-filtering/day-10-in-between-ranges.md` | ✅ |
| 11 | `phase-02-filtering/day-11-like-ilike-patterns.md` | ✅ |
| 12 | `phase-02-filtering/day-12-checkpoint-2.md` | ✅ 70-problem checkpoint |
| 13 | `phase-02-filtering/day-13-string-functions.md` | ✅ |
| 14 | `phase-02-filtering/day-14-numeric-and-math.md` | ✅ |
| 15 | `phase-02-filtering/day-15-dates-and-times-1.md` | ✅ |
| 16 | `phase-02-filtering/day-16-dates-and-times-2.md` | ✅ |
| 17 | `phase-02-filtering/day-17-case-coalesce-nullif.md` | ✅ |
| 18 | `phase-02-filtering/day-18-checkpoint-3.md` | ✅ 80-problem checkpoint |

### Phase 3 — Aggregation (Days 19–25) — **complete**
> Days 19–23 were re-audited on 2026-09-26 under R16: every query executed,
> outputs diffed against real runs, future-day code removed, wrong numbers and
> a missing `FROM` fixed, 🏢 company-reported questions added (R17).

| Day | File | Status |
|---|---|---|
| 19 | `phase-03-aggregation/day-19-aggregate-functions.md` | ✅ re-verified |
| 20 | `phase-03-aggregation/day-20-group-by.md` | ✅ re-verified |
| 21 | `phase-03-aggregation/day-21-having-and-query-order.md` | ✅ re-verified |
| 22 | `phase-03-aggregation/day-22-multi-key-filter-distinct-agg.md` | ✅ re-verified |
| 23 | `phase-03-aggregation/day-23-agg-collections-and-stats.md` | ✅ re-verified |
| 24 | `phase-03-aggregation/day-24-grouping-sets-rollup-cube.md` | ✅ |
| 25 | `phase-03-aggregation/day-25-checkpoint-4.md` | ✅ 75-problem checkpoint |

### Phase 4 — Joins & Set Operations (Days 26–35) — **complete**
| Day | File | Status |
|---|---|---|
| 26 | `phase-04-joins/day-26-keys-and-relationships.md` | ✅ incl. relational algebra |
| 27 | `phase-04-joins/day-27-inner-join.md` | ✅ |
| 28 | `phase-04-joins/day-28-left-and-right-join.md` | ✅ |
| 29 | `phase-04-joins/day-29-full-join-and-anti-joins.md` | ✅ |
| 30 | `phase-04-joins/day-30-multi-table-joins.md` | ✅ |
| 31 | `phase-04-joins/day-31-checkpoint-5.md` | ✅ 70-problem checkpoint |
| 32 | `phase-04-joins/day-32-self-cross-nonequi-joins.md` | ✅ |
| 33 | `phase-04-joins/day-33-set-operations.md` | ✅ |
| 34 | `phase-04-joins/day-34-joins-plus-aggregation.md` | ✅ introduces derived tables for pre-aggregation |
| 35 | `phase-04-joins/day-35-checkpoint-6-mini-project.md` | ✅ 60-problem checkpoint + 8-report mini-project |

### Phase 5 — Subqueries & CTEs (Days 36–45) — **complete**
| Day | File | Status |
|---|---|---|
| 36 | `phase-05-subqueries-ctes/day-36-scalar-subqueries.md` | ✅ |
| 37 | `phase-05-subqueries-ctes/day-37-in-any-all-subqueries.md` | ✅ |
| 38 | `phase-05-subqueries-ctes/day-38-exists-and-correlated.md` | ✅ |
| 39 | `phase-05-subqueries-ctes/day-39-derived-tables.md` | ✅ |
| 40 | `phase-05-subqueries-ctes/day-40-checkpoint-7.md` | ✅ 70-problem checkpoint |
| 41 | `phase-05-subqueries-ctes/day-41-ctes-with.md` | ✅ |
| 42 | `phase-05-subqueries-ctes/day-42-recursive-ctes-1.md` | ✅ |
| 43 | `phase-05-subqueries-ctes/day-43-recursive-ctes-2.md` | ✅ |
| 44 | `phase-05-subqueries-ctes/day-44-lateral.md` | ✅ |
| 45 | `phase-05-subqueries-ctes/day-45-checkpoint-8.md` | ✅ 80-problem checkpoint |

### Phase 6 — Window Functions (Days 46–52) — **complete**
| Day | File | Status |
|---|---|---|
| 46 | `phase-06-window-functions/day-46-window-basics.md` | ✅ |
| 47 | `phase-06-window-functions/day-47-ranking-functions.md` | ✅ |
| 48 | `phase-06-window-functions/day-48-lag-lead-value-functions.md` | ✅ |
| 49 | `phase-06-window-functions/day-49-window-frames.md` | ✅ |
| 50 | `phase-06-window-functions/day-50-named-windows-and-combining.md` | ✅ |
| 51 | `phase-06-window-functions/day-51-checkpoint-9.md` | ✅ 75-problem checkpoint |
| 52 | `phase-06-window-functions/day-52-mini-project-cohort-analysis.md` | ✅ 8-report mini-project |

### Phase 7 — DDL & Data Modeling (Days 53–65) — **complete**
> Verified with a sequential checker: every block runs in order against a scratch
> copy of the database, and command tags, notices and errors are compared with the
> file.

| Day | File | Status |
|---|---|---|
| 53 | `phase-07-ddl-modeling/day-53-create-table-and-types.md` | ✅ |
| 54 | `phase-07-ddl-modeling/day-54-defaults-identity-sequences.md` | ✅ |
| 55 | `phase-07-ddl-modeling/day-55-constraints.md` | ✅ |
| 56 | `phase-07-ddl-modeling/day-56-primary-keys.md` | ✅ |
| 57 | `phase-07-ddl-modeling/day-57-foreign-keys.md` | ✅ |
| 58 | `phase-07-ddl-modeling/day-58-checkpoint-10.md` | ✅ 50-problem build-and-break checkpoint |
| 59 | `phase-07-ddl-modeling/day-59-insert-deep-dive.md` | ✅ |
| 60 | `phase-07-ddl-modeling/day-60-update-delete.md` | ✅ |
| 61 | `phase-07-ddl-modeling/day-61-upsert-and-merge.md` | ✅ |
| 62 | `phase-07-ddl-modeling/day-62-alter-table-migrations.md` | ✅ |
| 63 | `phase-07-ddl-modeling/day-63-normalization.md` | ✅ |
| 64 | `phase-07-ddl-modeling/day-64-modeling-and-denormalization.md` | ✅ |
| 65 | `phase-07-ddl-modeling/day-65-checkpoint-11-design-project.md` | ✅ 60-problem checkpoint + help-desk schema mini-project |

### Phase 8 — Advanced Data Types (Days 66–72) — **complete**
| Day | File | Status |
|---|---|---|
| 66 | `phase-08-advanced-types/day-66-text-collation-regex.md` | ✅ |
| 67 | `phase-08-advanced-types/day-67-full-text-search.md` | ✅ |
| 68 | `phase-08-advanced-types/day-68-json-jsonb.md` | ✅ |
| 69 | `phase-08-advanced-types/day-69-arrays.md` | ✅ |
| 70 | `phase-08-advanced-types/day-70-enums-domains-composites-ranges.md` | ✅ |
| 71 | `phase-08-advanced-types/day-71-uuid-generated-bytea-misc.md` | ✅ |
| 72 | `phase-08-advanced-types/day-72-checkpoint-12.md` | ✅ 70-problem checkpoint |

### Phase 9 — Indexing & Performance (Days 73–81) — **complete**
> Verified against `shopdb_verify` plus `datasets/90_bigdata.sql` (16 million rows).

| Day | File | Status |
|---|---|---|
| 73 | `phase-09-indexing-performance/day-73-storage-internals.md` | ✅ |
| 74 | `phase-09-indexing-performance/day-74-btree-indexes.md` | ✅ |
| 75 | `phase-09-indexing-performance/day-75-explain-basics.md` | ✅ |
| 76 | `phase-09-indexing-performance/day-76-explain-analyze-deep.md` | ✅ timings/buffers shown as labelled real examples |
| 77 | `phase-09-indexing-performance/day-77-scans-and-join-algorithms.md` | ✅ |
| 78 | `phase-09-indexing-performance/day-78-statistics-and-planner.md` | ✅ exact statistics on ≤ 30,000-row lab tables; big-table `ANALYZE` demos as labelled examples |
| 79 | `phase-09-indexing-performance/day-79-index-types.md` | ✅ |
| 80 | `phase-09-indexing-performance/day-80-query-tuning-workshop.md` | ✅ `pg_stat_statements` output from a separate scratch server (not the learner's) |
| 81 | `phase-09-indexing-performance/day-81-checkpoint-13.md` | ✅ 40 diagnosis problems |

### Audits applied to Days 1–35 (2026-09-26)
- **R3 waterfall audit** of every code block in Days 1–35 (automated keyword
  check + manual review): future-day code removed from Days 3, 4, 5, 8, 9, 10,
  13, 14, 15, 16, 17, 19, 20, 21.
- **R16 output audit**: every printed result compared with a real run; wrong
  outputs fixed in Days 2, 5, 9, 13, 14, 15, 16, 19, 21, 23.
- **R17** 🏢 company-reported questions added to Days 8, 11, 15, 19–23 and
  every Phase 4 day.
- **R18** forward-reference boxes ("📖 Terms used above…") added to every day
  whose interview answers mention later concepts; Day 3's interview section
  rewritten by hand as the model.

### Structure fixes (2026-09-27)
- `STRUCTURE.md` Days 53 and 57: added a first single-row `INSERT … VALUES` / `DROP
  TABLE` (Day 53) and `UPDATE … WHERE` / `DELETE … WHERE` (Day 57). Without them,
  constraints and `ON DELETE` actions couldn't be demonstrated before Days 59–60
  without breaking the waterfall (R3).
- Day 41 corrected: the documentation's `MATERIALIZED` examples, the Section C recall
  days, and "What's next" (which promised Day 43's topics for Day 42).
- (2026-10-19) `STRUCTURE.md` Day 66 now lists escape strings `E'…'` (never taught
  before, needed for Unicode escapes) and Unicode normalization; Day 79 now lists
  `REINDEX` (needed by Day 66's collation-version remedy and by index bloat).
- (2026-10-21) `datasets/90_bigdata.sql` made reproducible: `random()` in
  `big_users.lifetime_value` and `big_orders.amount` replaced by deterministic expressions
  over the row number (same ranges), and `ANALYZE` replaced by `VACUUM ANALYZE` so the
  visibility map is set at load time. Disk estimate corrected to ~2.1 GB. Without this,
  Phase 9 outputs couldn't match a learner's run (R16).

### Cheatsheets
| File | Status |
|---|---|
| `cheatsheets/psql-meta-commands.md` | ✅ |

---

## ⏳ Specified but not yet written

Days **82–115** are fully specified in `STRUCTURE.md` — every day has its file
name, its position in the waterfall, and the exact list of concepts it
introduces. The content of those files has not been written yet.

| Phase | Days | Files written | Status |
|---|---|---|---|
| 3 — Aggregation | 19–25 | 7 / 7 | ✅ |
| 4 — Joins & Set Operations | 26–35 | 10 / 10 | ✅ |
| 5 — Subqueries & CTEs | 36–45 | 10 / 10 | ✅ |
| 6 — Window Functions | 46–52 | 7 / 7 | ✅ |
| 7 — DDL & Data Modeling | 53–65 | 13 / 13 | ✅ |
| 8 — Advanced Types | 66–72 | 7 / 7 | ✅ |
| 9 — Indexing & Performance | 73–81 | 9 / 9 | ✅ |
| 10 — Transactions & Concurrency | 82–88 | 0 / 7 | ⏳ |
| 11 — Programmability | 89–95 | 0 / 7 | ⏳ |
| 12 — Operations & Production | 96–105 | 0 / 10 | ⏳ |
| 13 — Senior & Interview | 106–115 | 0 / 10 | ⏳ |

Remaining cheatsheets: `logical-query-processing-order.md`,
`join-decision-tree.md`, `index-decision-tree.md`,
`explain-plan-reading-guide.md`, `isolation-levels-matrix.md`,
`data-type-selection-guide.md`, `interview-rapid-reference.md`.

---

## You can start today

**Days 1–81 are complete** (Phases 1–9), all self-contained and
verified against real runs. Set up the database and begin Day 1; the later phases
are written ahead of the learner's pace.

By the end of Day 65 you can combine any tables, summarise them, compose
queries out of named steps, walk trees and graphs recursively, gap-fill reports,
answer top-N-per-group, and use window functions for rankings, comparisons with
neighbouring rows, running totals and moving averages. Phase 7 added design: you
create tables and choose types, enforce rules with constraints and keys, insert,
update, delete and upsert safely, change live schemas with migrations, normalize
to BCNF and model from requirements. Phase 8 added PostgreSQL's richer types: Day 66 covers encodings,
collations, case-insensitive design and regular expressions; Day 67 full-text search; Day 68
JSON and `jsonb`; Day 69 arrays; Day 70 enums, domains, composites, ranges and exclusion
constraints; Day 71 UUIDs, generated columns, `bytea`, network types; Day 72 is Checkpoint 12. Phase 9 covered storage internals
(Day 73), B-tree indexes (Day 74) `EXPLAIN` basics (Day 75) `EXPLAIN ANALYZE` in depth (Day 76) scans and join algorithms (Day 77) statistics and the planner (Day 78) index types (Day 79) and the query tuning workshop (Day 80), ending with Checkpoint 13 (Day 81). Phase 10
(Transactions & Concurrency, Day 82) is next.

---

## How every day is verified (RULES.md → R16)

1. Read the official PostgreSQL 16 documentation page(s) for the day's topic.
2. Load a fresh copy of the practice data into a scratch database
   (`shopdb_verify`), never the learner's own `shopdb`.
3. Run every example, trap and solution query; paste real output into the file.
4. Re-run automated checks over the finished file: every SQL block executes (or
   fails with exactly the error the file claims), and every printed result
   table matches a real run. From Phase 7 on (where examples build on each other:
   create, insert, violate a constraint), the blocks are run **in order** against a
   fresh scratch copy of the database, and command tags (`CREATE TABLE`,
   `INSERT 0 1`), notices and error lines are compared too.
5. Add 🏢 publicly reported company questions to Interview angles (R17).

---

## The template every remaining day follows

Established by Days 1–6, and fixed by `RULES.md` → R14. Problem counts follow
`STRUCTURE.md`'s practice-volume table (≈ 25–35 problems on an ordinary day):

```
# Day NN — Title
> Phase | Level | Time | Prerequisites | New concepts
## Why this matters
## Part 1 … Part N      concept → example → what happened → the rule → edge cases → the trap
## Traps & Gotchas      table of the mistakes that cause real incidents
## Interview angles     junior / mid / senior framing of the same topic
## Practice
   ### Section A — Drill        (new concept alone, ~10–15 problems)
   ### Section B — Combination  (new + all previous concepts, ~6–12 problems)
   ### Section C — Recall       (older concepts only — days ~1, 3, 7, 15 back, ~4)
   ### Section D — Challenge    (hard, optional, ~2–4)
## Solutions            every problem, with the reasoning
## Day NN Checklist
## What's next
```
