# Q13: Tuple Calculus — Unsafe Expression (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part I — ER Modelling, Keys, Relational Algebra & Tuple Calculus |
| **Question ID** | `Q13` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 06 — Tuple Relational Calculus (TRC) & Safety](../../../Flashcards/dbms-warehousing/card-06/README.md) |

## Question
Which expression is unsafe in the usual unrestricted-universe interpretation?

- **A.** $\{s \mid \text{Student}(s)\}$
- **B.** $\{s \mid \text{Student}(s) \;\text{AND}\; s.\text{dept} = \text{'DA'}\}$
- **C.** $\{s \mid \text{NOT}\; \text{Student}(s)\}$
- **D.** $\{s \mid \text{Student}(s) \;\text{AND}\; \exists t\,(\text{Takes}(t) \;\text{AND}\; t.\text{sid} = s.\text{sid})\}$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C — $\{s \mid \text{NOT}\; \text{Student}(s)\}$**

A Tuple Relational Calculus (TRC) expression is **safe** if it is guaranteed to return a **finite** relation containing only values from the active domain of the database instance.

`{s | NOT Student(s)}` returns every tuple in the entire universe that is *not* in `Student`. Over an unrestricted (potentially infinite) universe, this result is infinite and domain-dependent — therefore **unsafe**.

Why the other options are safe:
- **A:** Directly bounded by positive membership in finite relation `Student(s)`.
- **B:** Filtered subset of finite relation `Student(s)`.
- **D:** Filtered subset of finite relation `Student(s)` where a matching `Takes(t)` exists.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Bare negation `{s | NOT R(s)}` is unsafe in TRC because it produces an infinite complement; always guard it with a positive range predicate `P(s) AND NOT R(s)`.
- **Concept Card:** [Card 06 — Tuple Relational Calculus (TRC) & Safety](../../../Flashcards/dbms-warehousing/card-06/README.md)
- **Navigation:** [← Previous](../q12/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q14/README.md)
