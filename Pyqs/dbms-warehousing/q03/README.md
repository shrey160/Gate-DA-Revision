# Q03: ER Modelling — 1:N Foreign Key & Participation (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part I — ER Modelling, Keys, Relational Algebra & Tuple Calculus |
| **Question ID** | `Q03` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 01 — ER-to-Relational Mapping](../../../Flashcards/dbms-warehousing/card-01/README.md), [Card 03 — Integrity Constraints & SQL Actions](../../../Flashcards/dbms-warehousing/card-03/README.md) |

## Question
Each student belongs to exactly one department; a department can have zero or more students. Select all correct statements.

- **A.** `Student.dept_id` can be a `NOT NULL` foreign key to `Department`
- **B.** `Student.dept_id` must be `UNIQUE`
- **C.** `Department` participation in this relationship may be partial
- **D.** The foreign key alone requires every department to have a student

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C**

This is a **1:N** relationship (`Department` 1 — N `Student`) with **total participation** on `Student` and **partial participation** on `Department`.

Evaluating each statement:
- **A (True):** Placing `dept_id` as a `NOT NULL` foreign key in `Student` referencing `Department` ensures every student references exactly one existing department.
- **B (False):** Many students can belong to the same department, so `Student.dept_id` routinely contains duplicate values. Adding `UNIQUE` would wrongly turn it into a 1:1 relationship.
- **C (True):** Because a department may have **zero** students, its participation in the relationship is partial.
- **D (False):** A foreign key only guarantees that every non-`NULL` `Student.dept_id` exists in `Department`; it never forces every parent row in `Department` to be referenced by at least one child row.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** In a 1:N relationship, put a foreign key on the **N-side** (non-unique); `NOT NULL` enforces total participation on the N-side, never on the 1-side.
- **Concept Card:** [Card 01](../../../Flashcards/dbms-warehousing/card-01/README.md), [Card 03](../../../Flashcards/dbms-warehousing/card-03/README.md)
- **Navigation:** [← Previous](../q02/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q04/README.md)
