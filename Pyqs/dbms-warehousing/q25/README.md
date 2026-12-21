# Q25: Functional Dependencies — Attribute Closure `(AC)+` (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part III — Functional Dependencies, Normal Forms & Decomposition |
| **Question ID** | `Q25` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 10 — FDs, Attribute Closure & Minimal Cover](../../../Flashcards/dbms-warehousing/card-10/README.md) |

## Question
For $R(A, B, C, D, E)$ with $F = \{A \to B,\; BC \to D,\; D \to E\}$, how many attributes are in $(AC)^+$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`5`**

Compute the attribute closure $(AC)^+$ iteratively:
1. **Start:** $X = \{A, C\}$
2. Apply $A \to B$ (since $A \subseteq X$): $X = \{A, B, C\}$
3. Apply $BC \to D$ (since $BC \subseteq X$): $X = \{A, B, C, D\}$
4. Apply $D \to E$ (since $D \subseteq X$): $X = \{A, B, C, D, E\}$

No more attributes can be added. Hence $(AC)^+ = \{A, B, C, D, E\}$, which contains **`5`** attributes (so $\{A, C\}$ is a superkey of $R$).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always repeat scanning the FD set until a full pass adds no new attributes to the closure.
- **Concept Card:** [Card 10 — FDs, Attribute Closure & Minimal Cover](../../../Flashcards/dbms-warehousing/card-10/README.md)
- **Navigation:** [← Previous](../q24/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q26/README.md)
