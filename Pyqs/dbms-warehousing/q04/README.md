# Q04: ER Modelling — Ternary vs. Three Binary Relationships (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part I — ER Modelling, Keys, Relational Algebra & Tuple Calculus |
| **Question ID** | `Q04` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 01 — ER-to-Relational Mapping](../../../Flashcards/dbms-warehousing/card-01/README.md) |

## Question
Which statement about replacing a ternary relationship by three binary relationships is correct?

- **A.** It always preserves all information and constraints
- **B.** It is valid exactly when the ternary relation has at least one tuple
- **C.** It always reduces a relation to BCNF
- **D.** It requires a semantic equivalence argument and is not valid in general

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **D**

Replacing a ternary relationship $R(A, B, C)$ with three binary relationships $R_{AB}(A, B)$, $R_{BC}(B, C)$, and $R_{AC}(A, C)$ is **not** lossless or semantically equivalent in general.

Pairwise binary associations record that $a$ is related to $b$, $b$ to $c$, and $a$ to $c$ *individually*, which can admit **spurious triples** $(a, b, c)$ that were never valid together in the original ternary relationship. (Classic example: supplier $s$ supplies part $p$, supplier $s$ supplies project $j$, and part $p$ is used in project $j$ does *not* imply $s$ supplies $p$ to $j$.)

Why the other options are incorrect:
- **A (False):** Spurious combinations and lost cardinality constraints violate information preservation.
- **B (False):** Having at least one tuple does not prevent spurious combinations (in fact, having multiple tuples is precisely where spurious triples arise).
- **C (False):** Splitting into binary relationships is an ER modelling change, not a general BCNF guarantee.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Three pairwise binary relationships cannot in general capture a true ternary relationship because they admit spurious triples not present in the original relation.
- **Concept Card:** [Card 01 — ER-to-Relational Mapping](../../../Flashcards/dbms-warehousing/card-01/README.md)
- **Navigation:** [← Previous](../q03/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q05/README.md)
