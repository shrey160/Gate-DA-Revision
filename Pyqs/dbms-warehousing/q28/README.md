# Q28: Functional Dependencies — Armstrong's Axioms (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part III — Functional Dependencies, Normal Forms & Decomposition |
| **Question ID** | `Q28` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 10 — FDs, Attribute Closure & Minimal Cover](../../../Flashcards/dbms-warehousing/card-10/README.md) |

## Question
Given $A \to B$ and $B \to C$, select all dependencies necessarily implied.

- **A.** $A \to C$
- **B.** $AD \to BC$
- **C.** $AB \to A$
- **D.** $C \to A$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, C**

Verify each using Armstrong's axioms (Reflexivity, Augmentation, Transitivity) and derived rules:
- **A ($A \to C$, True):** Directly by **Transitivity** from $A \to B$ and $B \to C$.
- **B ($AD \to BC$, True):** By **Union** of $A \to B$ and $A \to C$, we get $A \to BC$; then by **Augmentation** with $D$, we get $AD \to BCD$, and by **Decomposition**, $AD \to BC$. (Equivalently, $(AD)^+ = \{A, B, C, D\} \supseteq \{B, C\}$.)
- **C ($AB \to A$, True):** Always holds by **Reflexivity** (trivial FD, since $A \subseteq AB$).
- **D ($C \to A$, False):** Functional dependencies are **not symmetric**. Here $C^+ = \{C\} \not\ni A$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Never assume FD symmetry ($X \to Y \not\Rightarrow Y \to X$). When in doubt, test $X \to Y$ by checking whether $Y \subseteq X^+$.
- **Concept Card:** [Card 10 — FDs, Attribute Closure & Minimal Cover](../../../Flashcards/dbms-warehousing/card-10/README.md)
- **Navigation:** [← Previous](../q27/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q29/README.md)
