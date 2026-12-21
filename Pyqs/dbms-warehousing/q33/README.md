# Q33: Decomposition — Counting Spurious Tuples (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part III — Functional Dependencies, Normal Forms & Decomposition |
| **Question ID** | `Q33` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 12 — Lossless Join & Dependency Preservation](../../../Flashcards/dbms-warehousing/card-12/README.md) |

## Question
$R(A, B, C)$ contains exactly `(a1, b, c1)` and `(a2, b, c2)`. Decompose by projecting to `AB` and `BC`, then natural join. How many joined tuples are spurious?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`2`**

1. **Project onto $AB$ and $BC$:**
   - $\pi_{AB}(R) = \{(a_1, b),\; (a_2, b)\}$
   - $\pi_{BC}(R) = \{(b, c_1),\; (b, c_2)\}$
2. **Natural join on common attribute $B$:**
   Both tuples in $\pi_{AB}(R)$ share $B = b$, and both tuples in $\pi_{BC}(R)$ share $B = b$, yielding $2 \times 2 = 4$ tuples:
   - `(a1, b, c1)` — original ✓
   - `(a2, b, c2)` — original ✓
   - `(a1, b, c2)` — **spurious** ✗
   - `(a2, b, c1)` — **spurious** ✗

Hence there are $4 - 2 =$ **`2`** spurious tuples.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always read whether the question asks for **total joined tuples** (`4`) or **spurious tuples only** (`4 - 2 = 2`).
- **Concept Card:** [Card 12 — Lossless Join & Dependency Preservation](../../../Flashcards/dbms-warehousing/card-12/README.md)
- **Navigation:** [← Previous](../q32/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q34/README.md)
