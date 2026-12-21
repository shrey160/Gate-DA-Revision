# Q32: Decomposition — Lossless & Dependency Preserving (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part III — Functional Dependencies, Normal Forms & Decomposition |
| **Question ID** | `Q32` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 12 — Lossless Join & Dependency Preservation](../../../Flashcards/dbms-warehousing/card-12/README.md) |

## Question
$R(A, B, C)$ has $F = \{A \to B\}$ and is decomposed into $R_1(A, B)$ and $R_2(A, C)$. Which statement is correct?

- **A.** Lossy and not dependency preserving
- **B.** Lossless and dependency preserving
- **C.** Lossless but not dependency preserving
- **D.** Lossy but dependency preserving

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B — Lossless and dependency preserving**

1. **Lossless Join Test (binary split):**
   $$R_1 \cap R_2 = \{A\}$$
   Check if $A \to R_1$ or $A \to R_2$:
   - In $R_1(A, B)$, $A^+ = \{A, B\} = R_1$ ✓
   Hence the decomposition is **lossless**.

2. **Dependency Preservation Test:**
   The sole FD in $F$ is $A \to B$. Both attributes $\{A, B\}$ lie wholly inside $R_1(A, B)$.
   Hence $F_1 = \{A \to B\}$ and $(F_1 \cup F_2)^+ = F^+$ → **dependency preserving**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A binary decomposition $(R_1, R_2)$ is lossless iff $(R_1 \cap R_2) \to R_1$ or $(R_1 \cap R_2) \to R_2$.
- **Concept Card:** [Card 12 — Lossless Join & Dependency Preservation](../../../Flashcards/dbms-warehousing/card-12/README.md)
- **Navigation:** [← Previous](../q31/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q33/README.md)
