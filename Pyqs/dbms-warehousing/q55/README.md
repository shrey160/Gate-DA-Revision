# Q55: Warehouse Measures — Weighted Mean Across Partitions (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part V — Data Preprocessing, Warehousing, OLAP Cubes & Measures |
| **Question ID** | `Q55` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 24 — Measure Categorization & Mergeable Computation](../../../Flashcards/dbms-warehousing/card-24/README.md) |

## Question
Two disjoint groups contain `2` and `8` non-`NULL` sales respectively. Their means are `10` and `20`. What is the overall mean across all `10` sales?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`18`**

`AVG` is an **algebraic** measure, computed from each partition's `(sum, count)` pair:
- Group 1: $n_1 = 2$, $\bar{x}_1 = 10 \implies S_1 = n_1 \bar{x}_1 = 20$
- Group 2: $n_2 = 8$, $\bar{x}_2 = 20 \implies S_2 = n_2 \bar{x}_2 = 160$

Combine using the weighted mean formula:
$$\bar{x}_{\text{overall}} = \frac{S_1 + S_2}{n_1 + n_2} = \frac{2 \times 10 + 8 \times 20}{2 + 8} = \frac{20 + 160}{10} = \frac{180}{10} = 18$$

*(Classic trap: the unweighted mean of means $(10 + 20) / 2 = 15$ is **wrong** because group sizes differ.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Never average averages unweighted! Always merge `(SUM, COUNT)` pairs: $\bar{x} = \sum S_i / \sum n_i$.
- **Concept Card:** [Card 24 — Measure Categorization & Mergeable Computation](../../../Flashcards/dbms-warehousing/card-24/README.md)
- **Navigation:** [← Previous](../q54/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q56/README.md)
