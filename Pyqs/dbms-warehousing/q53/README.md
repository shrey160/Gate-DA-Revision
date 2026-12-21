# Q53: Cubes & Hierarchies — Dense Full Cube Cells (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part V — Data Preprocessing, Warehousing, OLAP Cubes & Measures |
| **Question ID** | `Q53` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 22 — Concept Hierarchies, OLAP Ops & Summarizability](../../../Flashcards/dbms-warehousing/card-22/README.md), [Card 23 — Data Cube Math: Cuboids vs Cells & SQL CUBE/ROLLUP](../../../Flashcards/dbms-warehousing/card-23/README.md) |

## Question
Three dimensions have detailed cardinalities `2`, `3`, and `4`. Each also has an `ALL` member, no other levels, and every combination is populated. How many cells are in the dense full cube, including all subtotal levels?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`60`**

Including the `ALL` member adds `1` to each dimension's cardinality:

$$\text{Total dense cells} = \prod_{i=1}^{d} (c_i + 1) = (2 + 1) \times (3 + 1) \times (4 + 1) = 3 \times 4 \times 5 = 60$$

Verification by cuboid:
- Base 3-D cuboid: $2 \times 3 \times 4 = 24$
- 2-D cuboids: $(2 \times 3) + (2 \times 4) + (3 \times 4) = 6 + 8 + 12 = 26$
- 1-D cuboids: $2 + 3 + 4 = 9$
- Apex 0-D cuboid: $1$
- Sum: $24 + 26 + 9 + 1 =$ **`60`**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Do not confuse **cuboids** ($2^d = 8$), **base cells** ($\prod c_i = 24$), and **full dense cube cells** ($\prod (c_i + 1) = 60$).
- **Concept Card:** [Card 22](../../../Flashcards/dbms-warehousing/card-22/README.md), [Card 23](../../../Flashcards/dbms-warehousing/card-23/README.md)
- **Navigation:** [← Previous](../q52/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q54/README.md)
