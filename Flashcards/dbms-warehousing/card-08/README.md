# Card 08: Three-Valued Logic (3VL) & NULL Aggregates

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Roadmap Stage** | Stage 2 (Section 5) |
| **Module** | M3 — SQL Pipeline, Joins, Grouping, NULL (3VL) & Subqueries |
| **Source** | `GATE_DA_DBMS_Warehousing_Flashcards.pdf`, Page 6 |
| **Related Checkpoint(s)** | [Checkpoint Q5](../checkpoints/README.md#checkpoint-q5), [Checkpoint Q6](../checkpoints/README.md#checkpoint-q6) |
| **Cross-Subject Bridges** | Upstream: [Card 03](../card-03/README.md) (`CHECK` + `NULL`) • Downstream: [Card 09](../card-09/README.md) (`NOT IN` trap) |

## Front Prompt
How does SQL evaluate `NULL` in predicates, boolean expressions, and aggregate functions?

## Core Card Content
- **Comparisons:** Any `=`, `<>`, `<`, `>` with `NULL` yields `UNKNOWN`. Always use `IS NULL` / `IS NOT NULL`.
- **Boolean rules:**
  - `TRUE OR UNKNOWN = TRUE`
  - `FALSE AND UNKNOWN = FALSE`
  - `NOT UNKNOWN = UNKNOWN`
  - *(Also: `FALSE OR UNKNOWN = UNKNOWN`, `TRUE AND UNKNOWN = UNKNOWN`.)*
- **Filtering:** `WHERE` and `HAVING` keep only `TRUE` (both `FALSE` and `UNKNOWN` are dropped).
- **Aggregates:** `COUNT(*)` counts all rows (including `NULL`s); `COUNT(x)`, `SUM(x)`, `AVG(x)` ignore `NULL` values of `x`.
- **Empty Input (no `GROUP BY`):** `COUNT(*)` & `COUNT(x)` return `0`; `SUM`, `AVG`, `MIN`, `MAX` return `NULL` (1 output row).

> **Exam Trap:** In a `LEFT JOIN`, `COUNT(*)` counts `NULL`-extended unmatched rows as `1`, whereas `COUNT(right.pk)` correctly gives `0`.

## Deeper Explanation
- **Think of `UNKNOWN` as "could be either `TRUE` or `FALSE`":**
  - In `TRUE OR UNKNOWN`, regardless of what `UNKNOWN` turns out to be, the OR is `TRUE`.
  - In `FALSE AND UNKNOWN`, regardless of `UNKNOWN`, the AND is `FALSE`.
  - In `TRUE AND UNKNOWN`, the result depends on the unknown value → `UNKNOWN`.
- **`NULL = NULL` is `UNKNOWN`, not `TRUE`:** In `WHERE`, `WHERE x = NULL` never matches anything. (Note: `GROUP BY` and `DISTINCT` *do* group all `NULL`s together as a single bucket—another classic edge case!)
- **`AVG(x)` ignores `NULL`s in the denominator too:** For `{10, 20, NULL}`, `AVG(x) = (10 + 20) / 2 = 15`, **not** `30 / 3 = 10`.
- **Empty table with `GROUP BY` vs. without `GROUP BY`:**
  - *Without* `GROUP BY`: Always returns **1 row** (`COUNT(*) = 0`, `SUM(x) = NULL`).
  - *With* `GROUP BY`: There are 0 groups, so it returns **0 rows**.

## Simple Worked Example
Table `S(x) = {10, NULL, 20}`:
- `SELECT COUNT(*), COUNT(x), SUM(x), AVG(x) FROM S;`
  → `(3, 2, 30, 15.0)`
- `SELECT COUNT(*) FROM S WHERE x > 5 OR x IS NULL;`
  - `10`: `TRUE OR FALSE = TRUE` (kept)
  - `NULL`: `UNKNOWN OR TRUE = TRUE` (kept!)
  - `20`: `TRUE OR FALSE = TRUE` (kept)
  → returns `3`.
- On empty table `Empty(x)` (no `GROUP BY`):
  - `SELECT COUNT(*), COUNT(x), SUM(x) FROM Empty;` → 1 row: `(0, 0, NULL)`.

## Practice & Cross-Links
- **Checkpoints:** [Q5](../checkpoints/README.md#checkpoint-q5), [Q6](../checkpoints/README.md#checkpoint-q6)
- **Related PYQs:** [Q15](../../../Pyqs/dbms-warehousing/q15/README.md), [Q16](../../../Pyqs/dbms-warehousing/q16/README.md), [Q17](../../../Pyqs/dbms-warehousing/q17/README.md), [Q20](../../../Pyqs/dbms-warehousing/q20/README.md), [Q24](../../../Pyqs/dbms-warehousing/q24/README.md)
- **Navigation:** [← Previous](../card-07/README.md) • [All DBMS Cards](../README.md) • [Next →](../card-09/README.md)
