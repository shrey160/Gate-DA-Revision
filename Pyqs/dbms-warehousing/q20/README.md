# Q20: SQL `NULL` & Subqueries — Bag Semantics & `NULL` (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part II — SQL: Joins, Grouping, `NULL`s & Subqueries |
| **Question ID** | `Q20` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 07 — SQL Execution Pipeline & Duplicates](../../../Flashcards/dbms-warehousing/card-07/README.md), [Card 08 — Three-Valued Logic (3VL) & NULL Aggregates](../../../Flashcards/dbms-warehousing/card-08/README.md) |

## Question
Select all correct statements about common SQL semantics.

- **A.** `SELECT` without `DISTINCT` can return duplicate rows
- **B.** `UNION ALL` always removes duplicates
- **C.** `WHERE x = NULL` does not retain rows by matching `NULL` `x` values
- **D.** A query without `ORDER BY` does not guarantee output row order

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

Evaluating each statement:
- **A (True):** SQL uses **bag (multiset) semantics** by default, so plain `SELECT` retains duplicates unless `DISTINCT` is explicitly specified.
- **B (False):** `UNION ALL` concatenates bags and **preserves all duplicates**. It is plain `UNION` (without `ALL`) that eliminates duplicates.
- **C (True):** In SQL 3VL, `x = NULL` always evaluates to `UNKNOWN`, never `TRUE`, so `WHERE x = NULL` returns zero rows. Use `WHERE x IS NULL` instead.
- **D (True):** Relations are unordered; without an explicit `ORDER BY` clause, the DBMS is free to return rows in any order depending on the physical execution plan.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** SQL defaults to bag semantics (`SELECT`, `UNION ALL` keep duplicates), unordered output (unless `ORDER BY`), and 3VL (`IS NULL`, never `= NULL`).
- **Concept Card:** [Card 07](../../../Flashcards/dbms-warehousing/card-07/README.md), [Card 08](../../../Flashcards/dbms-warehousing/card-08/README.md)
- **Navigation:** [← Previous](../q19/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q21/README.md)
