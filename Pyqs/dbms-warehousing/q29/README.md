# Q29: Normal Forms — Highest Normal Form (3NF vs BCNF) (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part III — Functional Dependencies, Normal Forms & Decomposition |
| **Question ID** | `Q29` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 11 — Normal Forms Hierarchy (1NF → BCNF → 4NF)](../../../Flashcards/dbms-warehousing/card-11/README.md) |

## Question
$R(A, B, C)$ is in 1NF, and $F = \{AB \to C,\; C \to B\}$ generates all its FDs. What is the highest normal form among the options?

- **A.** 1NF only
- **B.** 2NF but not 3NF
- **C.** 3NF but not BCNF
- **D.** BCNF

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C — 3NF but not BCNF**

1. **Find candidate keys:**
   - $A$ never appears on any RHS, so $A$ is essential.
   - $A^+ = \{A\}$ (not a key).
   - $(AB)^+ = \{A, B, C\}$ → **`AB` is a candidate key**.
   - $(AC)^+ = \{A, B, C\}$ (via $C \to B$) → **`AC` is a candidate key**.
2. **Prime attributes:** Union of all candidate keys $= \{A, B, C\}$. So **every** attribute is prime (no non-prime attributes exist).
3. **Check 3NF:** For every nontrivial FD $X \to Y$, either $X$ is a superkey or $Y$ is prime:
   - $AB \to C$: $AB$ is a superkey (OK).
   - $C \to B$: $B$ is a **prime** attribute (OK).
   → $R$ is in **3NF** (and hence also 2NF and 1NF).
4. **Check BCNF:** For every nontrivial FD $X \to Y$, $X$ must be a superkey:
   - $C \to B$: $C^+ = \{B, C\} \ne \{A, B, C\}$, so $C$ is **not** a superkey → **violates BCNF**.

Therefore, the highest normal form is **3NF (not BCNF)**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** If every attribute of a relation is prime (belongs to at least one candidate key), the relation is automatically in **3NF**, even if it fails BCNF.
- **Concept Card:** [Card 11 — Normal Forms Hierarchy (1NF → BCNF → 4NF)](../../../Flashcards/dbms-warehousing/card-11/README.md)
- **Navigation:** [← Previous](../q28/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q30/README.md)
