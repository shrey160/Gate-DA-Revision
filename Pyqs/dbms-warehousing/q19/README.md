# Q19: SQL `NULL` & Subqueries — `NOT IN` with `NULL` (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part II — SQL: Joins, Grouping, `NULL`s & Subqueries |
| **Question ID** | `Q19` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 09 — LEFT JOIN Placement, NOT IN & Universal SQL](../../../Flashcards/dbms-warehousing/card-09/README.md) |

## Question
For ordinary SQL integer comparisons, what is the result of the Boolean expression `2 NOT IN (1, NULL)`?

- **A.** `TRUE`
- **B.** `FALSE`
- **C.** `UNKNOWN`
- **D.** Syntax error in every SQL system

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C — `UNKNOWN`**

Expand `NOT IN` using SQL three-valued logic (3VL):
$$\text{2 NOT IN (1, NULL)} \;\equiv\; (2 \ne 1) \;\text{AND}\; (2 \ne \text{NULL})$$
$$= \text{TRUE} \;\text{AND}\; \text{UNKNOWN} = \text{UNKNOWN}$$

Because `WHERE` retains **only** rows evaluating to `TRUE`, this `UNKNOWN` silently drops the row! (In a subquery `x NOT IN (SELECT y FROM S)`, a single `NULL` in `S.y` causes the query to return **0 rows**.)

Why the other options are incorrect:
- **A (`TRUE`):** Would require knowing `2 <> NULL` is true, which is `UNKNOWN` in SQL.
- **B (`FALSE`):** Only happens if `2` actually equals one of the non-`NULL` elements (e.g., `2 NOT IN (2, NULL)` is `FALSE`).
- **D (Syntax error):** Completely valid SQL syntax.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** `x NOT IN (..., NULL)` can **never** return `TRUE` (it returns `UNKNOWN` or `FALSE`); prefer `NOT EXISTS` for NULL-safe anti-joins.
- **Concept Card:** [Card 09 — LEFT JOIN Placement, NOT IN & Universal SQL](../../../Flashcards/dbms-warehousing/card-09/README.md)
- **Navigation:** [← Previous](../q18/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q20/README.md)
