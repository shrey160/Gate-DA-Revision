# Q34: Decomposition — Lossless BCNF Not Preserving FDs (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part III — Functional Dependencies, Normal Forms & Decomposition |
| **Question ID** | `Q34` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 12 — Lossless Join & Dependency Preservation](../../../Flashcards/dbms-warehousing/card-12/README.md) |

## Question
For $R(A, B, C)$ with $F = \{AB \to C,\; C \to B\}$, consider decomposing into `CB` and `AC`. Select all correct statements.

- **A.** The decomposition is lossless
- **B.** Both resulting relations are in BCNF
- **C.** All original dependencies are preserved
- **D.** $AB \to C$ is not implied by the union of the local projected dependencies

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, D**

1. **Lossless check (A — True):**
   Common attribute $R_1 \cap R_2 = \{C\}$. Since $C \to B$ is in $F$, $C \to CB = R_1$. Thus the join is lossless.
2. **BCNF check (B — True):**
   - $R_1(C, B)$ has projected FD $\{C \to B\}$, so $C$ is a candidate key → **BCNF**.
   - $R_2(A, C)$ has no nontrivial projected FDs (neither $A \to C$ nor $C \to A$ holds) → **BCNF**.
3. **Dependency preservation check (C — False, D — True):**
   - Local FDs: $F_1 = \{C \to B\}$, $F_2 = \emptyset$.
   - Union: $F_1 \cup F_2 = \{C \to B\}$.
   - Under $\{C \to B\}$, $(AB)^+ = \{A, B\} \not\ni C$, so $AB \to C$ is **lost**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $R(A,B,C)$ with $AB \to C, C \to B$ is the textbook proof that BCNF cannot always be achieved while preserving all functional dependencies.
- **Concept Card:** [Card 12 — Lossless Join & Dependency Preservation](../../../Flashcards/dbms-warehousing/card-12/README.md)
- **Navigation:** [← Previous](../q33/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q35/README.md)
