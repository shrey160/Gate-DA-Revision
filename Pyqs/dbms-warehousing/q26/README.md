# Q26: Functional Dependencies — Counting Candidate Keys (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part III — Functional Dependencies, Normal Forms & Decomposition |
| **Question ID** | `Q26` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 10 — FDs, Attribute Closure & Minimal Cover](../../../Flashcards/dbms-warehousing/card-10/README.md) |

## Question
For $R(A, B, C)$ with $F = \{A \to B,\; B \to A\}$, how many candidate keys exist?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`2`**

1. **Essential attribute:** $C$ never appears on the RHS of any nontrivial FD, so $C$ must be in **every** candidate key.
2. Check $C^+ = \{C\} \ne \{A, B, C\}$, so $C$ alone is not a key.
3. Because $A \leftrightarrow B$:
   - $(AC)^+ = \{A, B, C\}$ (minimal, since neither $A^+$ nor $C^+$ covers $ABC$).
   - $(BC)^+ = \{A, B, C\}$ (minimal, since neither $B^+$ nor $C^+$ covers $ABC$).
4. The only remaining superset containing $C$ is $\{A, B, C\}$, which is not minimal.

Therefore, there are exactly **`2`** candidate keys: $\{A, C\}$ and $\{B, C\}$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Any attribute missing from all FD right-hand sides is essential and must appear in every candidate key; mutual FDs ($A \leftrightarrow B$) multiply keys by substitution.
- **Concept Card:** [Card 10 — FDs, Attribute Closure & Minimal Cover](../../../Flashcards/dbms-warehousing/card-10/README.md)
- **Navigation:** [← Previous](../q25/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q27/README.md)
