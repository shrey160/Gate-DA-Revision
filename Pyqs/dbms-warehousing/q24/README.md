# Q24: SQL `NULL` & Subqueries — Aggregates on Empty Table (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part II — SQL: Joins, Grouping, `NULL`s & Subqueries |
| **Question ID** | `Q24` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 08 — Three-Valued Logic (3VL) & NULL Aggregates](../../../Flashcards/dbms-warehousing/card-08/README.md) |

## Question
`T(x)` is an empty table with a numeric column `x`. Each query has no `GROUP BY`. Select all correct statements.

- **A.** `SELECT COUNT(*) FROM T` returns one row containing `0`
- **B.** `SELECT SUM(x) FROM T` returns one row containing `NULL`
- **C.** `SELECT AVG(x) FROM T` returns no rows
- **D.** `SELECT COUNT(x) FROM T` returns one row containing `0`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, D**

An **ungrouped** aggregate query (no `GROUP BY`) **always** returns **exactly 1 row**, even when the input table is empty:
- **A (True):** `COUNT(*)` returns `0` (1 row).
- **B (True):** `SUM(x)` returns `NULL` (1 row) — *not* `0`!
- **C (False):** `AVG(x)` returns **1 row containing `NULL`**, not zero rows. (Zero rows only happens with `GROUP BY` when no groups exist.)
- **D (True):** `COUNT(x)` returns `0` (1 row).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Ungrouped aggregates on an empty table always return **1 row**: `COUNT(*)` and `COUNT(x)` give `0`, while `SUM`/`AVG`/`MIN`/`MAX` give `NULL`.
- **Concept Card:** [Card 08 — Three-Valued Logic (3VL) & NULL Aggregates](../../../Flashcards/dbms-warehousing/card-08/README.md)
- **Navigation:** [← Previous](../q23/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q25/README.md)
