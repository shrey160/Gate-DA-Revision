# Q47: Data Transformation — Decimal Scaling (`j`) (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part V — Data Preprocessing, Warehousing, OLAP Cubes & Measures |
| **Question ID** | `Q47` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 17 — Feature Normalization Formulas](../../../Flashcards/dbms-warehousing/card-17/README.md) |

## Question
Decimal scaling maps $x$ to $x / 10^j$. For data $\{-120, 45, 90\}$, choose the smallest nonnegative integer $j$ such that every transformed absolute value is **strictly less than 1**. What is $j$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`3`**

Find the maximum absolute value in the dataset:
$$\max_i |x_i| = \max\{|-120|, |45|, |90|\} = 120$$

Test nonnegative integers $j$:
- $j = 2$: $120 / 10^2 = 1.20 \ge 1$ (fails strict inequality $< 1$)
- $j = 3$: $120 / 10^3 = 0.12 < 1$ (satisfies $< 1$ for all values)

Therefore, the smallest valid nonnegative integer is **`j = 3`**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always take the **absolute value** first ($\max|x|$), so negative extremes like `-120` govern $j$; watch out for exact powers of 10 (e.g., `100` needs $j = 3$ for strictly $< 1$).
- **Concept Card:** [Card 17 — Feature Normalization Formulas](../../../Flashcards/dbms-warehousing/card-17/README.md)
- **Navigation:** [← Previous](../q46/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q48/README.md)
