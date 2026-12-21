# Q09: Relational Algebra — Projection Cardinality (Set Semantics) (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part I — ER Modelling, Keys, Relational Algebra & Tuple Calculus |
| **Question ID** | `Q09` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 04 — Relational Algebra Operators & Join Bounds](../../../Flashcards/dbms-warehousing/card-04/README.md) |

## Question
Under classical set semantics, $R(A, B) = \{(1, x), (2, x), (3, y), (4, y)\}$. What is the cardinality of $\pi_B(R)$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`2`**

In **classical relational algebra** (set semantics), relations are mathematical sets, so the projection operator $\pi$ automatically eliminates duplicate tuples.

Projecting $R(A, B)$ onto attribute $B$:
- Raw values: $x, x, y, y$
- Deduplicated set: $\pi_B(R) = \{(x), (y)\}$

Hence $|\pi_B(R)| = 2$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Classical RA projection $\pi$ deduplicates (set semantics), unlike SQL `SELECT` without `DISTINCT` which preserves duplicates (bag semantics).
- **Concept Card:** [Card 04 — Relational Algebra Operators & Join Bounds](../../../Flashcards/dbms-warehousing/card-04/README.md)
- **Navigation:** [← Previous](../q08/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q10/README.md)
