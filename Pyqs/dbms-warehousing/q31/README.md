# Q31: Normal Forms — Properties of BCNF, 3NF & Prime Attributes (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part III — Functional Dependencies, Normal Forms & Decomposition |
| **Question ID** | `Q31` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 11 — Normal Forms Hierarchy (1NF → BCNF → 4NF)](../../../Flashcards/dbms-warehousing/card-11/README.md), [Card 12 — Lossless Join & Dependency Preservation](../../../Flashcards/dbms-warehousing/card-12/README.md) |

## Question
Select all correct statements about FD-based normal forms.

- **A.** Every BCNF relation is in 3NF
- **B.** Every BCNF decomposition preserves all original FDs
- **C.** A prime attribute belongs to at least one candidate key
- **D.** Any 1NF relation with a single-attribute primary key must be in 3NF

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C**

Evaluating each statement:
- **A (True):** BCNF strictly implies 3NF ($\text{BCNF} \subset \text{3NF} \subset \text{2NF} \subset \text{1NF}$).
- **B (False):** BCNF decomposition is always **lossless**, but it does **not** always preserve all functional dependencies (see [Q34](../q34/README.md) for the classic counterexample: $R(A, B, C)$ with $AB \to C, C \to B$).
- **C (True):** By definition, an attribute is **prime** iff it belongs to at least one candidate key.
- **D (False):** A single-attribute candidate key guarantees **2NF** (no proper non-empty subset exists to cause a partial dependency), *not* 3NF — transitive dependencies between non-prime attributes (e.g., $A \to B, B \to C$) can still violate 3NF. *(Wait: if there were multiple candidate keys, a single-attribute PK alone doesn't even stop a partial dependency on another composite CK unless the single-attribute key is the only CK.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** **3NF** always allows a lossless + FD-preserving decomposition; **BCNF** always allows a lossless decomposition, but FD preservation is **not** guaranteed.
- **Concept Card:** [Card 11](../../../Flashcards/dbms-warehousing/card-11/README.md), [Card 12](../../../Flashcards/dbms-warehousing/card-12/README.md)
- **Navigation:** [← Previous](../q30/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q32/README.md)
