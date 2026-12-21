# Q27: Functional Dependencies — Minimal (Canonical) Cover (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part III — Functional Dependencies, Normal Forms & Decomposition |
| **Question ID** | `Q27` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 10 — FDs, Attribute Closure & Minimal Cover](../../../Flashcards/dbms-warehousing/card-10/README.md) |

## Question
Which is an equivalent minimal (canonical) cover for $\{A \to B,\; B \to C,\; A \to C\}$?

- **A.** $\{A \to B,\; B \to C\}$
- **B.** $\{A \to B\}$
- **C.** $\{B \to C,\; A \to C\}$
- **D.** $\{C \to A\}$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A — $\{A \to B,\; B \to C\}$**

To compute a minimal cover $F_c$:
1. All RHS are already singletons.
2. No LHS has $>1$ attribute, so there are no extraneous LHS attributes.
3. Test each FD for redundancy:
   - Remove $A \to C$: under $\{A \to B, B \to C\}$, $A^+ = \{A, B, C\}$ still contains $C$. So **$A \to C$ is redundant** and dropped.
   - Remove $A \to B$: under $\{B \to C\}$, $A^+ = \{A\} \not\ni B$. Required.
   - Remove $B \to C$: under $\{A \to B\}$, $B^+ = \{B\} \not\ni C$. Required.

Thus the minimal cover is $\{A \to B,\; B \to C\}$.

Why the other options are incorrect:
- **B:** Loses $B \to C$ and $A \to C$.
- **C:** Loses $A \to B$ ($A^+ = \{A, C\} \not\ni B$).
- **D:** Introduces $C \to A$, which is not implied by the original set.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** An FD $X \to A$ is redundant in $F$ iff $A \in X^+$ computed using $F \setminus \{X \to A\}$.
- **Concept Card:** [Card 10 — FDs, Attribute Closure & Minimal Cover](../../../Flashcards/dbms-warehousing/card-10/README.md)
- **Navigation:** [← Previous](../q26/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q28/README.md)
