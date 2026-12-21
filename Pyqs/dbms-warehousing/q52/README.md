# Q52: Cubes & Hierarchies — Total Cuboids in Full Lattice (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part V — Data Preprocessing, Warehousing, OLAP Cubes & Measures |
| **Question ID** | `Q52` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 22 — Concept Hierarchies, OLAP Ops & Summarizability](../../../Flashcards/dbms-warehousing/card-22/README.md), [Card 23 — Data Cube Math: Cuboids vs Cells & SQL CUBE/ROLLUP](../../../Flashcards/dbms-warehousing/card-23/README.md) |

## Question
A cube has 3 dimensions. Each dimension has only detail or `ALL`, with no intermediate levels. How many distinct cuboids (grouping sets) are in the full lattice, including base and apex?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`8`**

Each of the $d = 3$ dimensions has $2$ possible choices in a grouping set: included at **detail** level, or rolled up to **`ALL`**.

$$\text{Total cuboids} = 2^d = 2^3 = 8$$

By dimension level:
- **3-D (base cuboid):** $\binom{3}{3} = 1$ — `(A, B, C)`
- **2-D cuboids:** $\binom{3}{2} = 3$ — `(A, B)`, `(A, C)`, `(B, C)`
- **1-D cuboids:** $\binom{3}{1} = 3$ — `(A)`, `(B)`, `(C)`
- **0-D (apex cuboid):** $\binom{3}{0} = 1$ — `()`

Total: $1 + 3 + 3 + 1 = 8$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** With $d$ dimensions and $L_i$ hierarchy levels (plus `ALL`, i.e., $L_i + 1$ states), total cuboids $= \prod_{i=1}^{d} (L_i + 1)$. When $L_i = 1$ (no intermediate levels), this simplifies to $2^d$.
- **Concept Card:** [Card 22](../../../Flashcards/dbms-warehousing/card-22/README.md), [Card 23](../../../Flashcards/dbms-warehousing/card-23/README.md)
- **Navigation:** [← Previous](../q51/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q53/README.md)
