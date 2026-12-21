# Q18: SQL Joins & Grouping — Filtering Groups with `HAVING` (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part II — SQL: Joins, Grouping, `NULL`s & Subqueries |
| **Question ID** | `Q18` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 07 — SQL Execution Pipeline & Duplicates](../../../Flashcards/dbms-warehousing/card-07/README.md) |

## Question
A query must return departments having at least three employee rows after grouping employees by `dept`. Which clause performs this group filter?

- **A.** `WHERE COUNT(*) >= 3`
- **B.** `ORDER BY COUNT(*) >= 3`
- **C.** `HAVING COUNT(*) >= 3`
- **D.** `DISTINCT COUNT(*) >= 3`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C — `HAVING COUNT(*) >= 3`**

In SQL's logical execution order (`FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY`):
- `WHERE` runs **before** `GROUP BY`, filtering individual rows — aggregates like `COUNT(*)` are illegal there.
- `HAVING` runs **after** `GROUP BY`, filtering entire groups based on aggregate conditions.

Why the other options are incorrect:
- **A (`WHERE`):** Syntax/semantic error — aggregates cannot appear directly in `WHERE`.
- **B (`ORDER BY`):** Only sorts result rows; it does not filter them out.
- **D (`DISTINCT`):** Invalid syntax for filtering groups.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use `WHERE` to filter individual rows before grouping; use `HAVING` to filter groups using aggregates after `GROUP BY`.
- **Concept Card:** [Card 07 — SQL Execution Pipeline & Duplicates](../../../Flashcards/dbms-warehousing/card-07/README.md)
- **Navigation:** [← Previous](../q17/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q19/README.md)
