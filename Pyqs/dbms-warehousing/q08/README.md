# Q08: Keys & Integrity — `CHECK` Constraint with `NULL` (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part I — ER Modelling, Keys, Relational Algebra & Tuple Calculus |
| **Question ID** | `Q08` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 03 — Integrity Constraints & SQL Actions](../../../Flashcards/dbms-warehousing/card-03/README.md) |

## Question
In PostgreSQL, `score` has `CHECK(score >= 0)` but no `NOT NULL` constraint. What happens when `score` is `NULL` and no other constraint is violated?

- **A.** The `CHECK` necessarily rejects it
- **B.** The `CHECK` allows it
- **C.** `NULL` is converted to zero
- **D.** `NULL` compares greater than every number

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B — The `CHECK` allows it**

Under SQL three-valued logic (`TRUE`, `FALSE`, `UNKNOWN`):
$$\text{NULL} \ge 0 \;\equiv\; \text{UNKNOWN}$$

A SQL/PostgreSQL `CHECK` constraint is satisfied whenever the predicate evaluates to **either `TRUE` or `UNKNOWN`** — it rejects **only** `FALSE`. Therefore, inserting `score = NULL` is allowed.

Why the other options are incorrect:
- **A (False):** That describes `WHERE`, which keeps *only* `TRUE`. `CHECK` only rejects `FALSE`.
- **C (False):** SQL never coerces `NULL` to `0`.
- **D (False):** Any standard comparison with `NULL` yields `UNKNOWN`, never `TRUE` or `FALSE`.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** `CHECK` rejects only `FALSE` (allows `UNKNOWN`), whereas `WHERE` keeps only `TRUE` (drops `UNKNOWN`). Always add `NOT NULL` if missing values must be forbidden.
- **Concept Card:** [Card 03 — Integrity Constraints & SQL Actions](../../../Flashcards/dbms-warehousing/card-03/README.md)
- **Navigation:** [← Previous](../q07/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q09/README.md)
