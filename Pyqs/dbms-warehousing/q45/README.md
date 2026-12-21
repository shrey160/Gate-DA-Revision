# Q45: Data Transformation — Min–Max Normalization (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part V — Data Preprocessing, Warehousing, OLAP Cubes & Measures |
| **Question ID** | `Q45` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 17 — Feature Normalization Formulas](../../../Flashcards/dbms-warehousing/card-17/README.md) |

## Question
Training minimum is `20` and maximum is `80`. Min–max normalization maps those endpoints to `0` and `1`. What is the normalized value of `50`?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`0.5`**

Apply the min–max normalization formula to $[0, 1]$:
$$x' = \frac{x - \min}{\max - \min}$$

Substitute $x = 50$, $\min = 20$, $\max = 80$:
$$x' = \frac{50 - 20}{80 - 20} = \frac{30}{60} = 0.5$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always fit `min` and `max` on **training data only** to prevent data leakage; test points outside `[min, max]` will map outside `[0, 1]`.
- **Concept Card:** [Card 17 — Feature Normalization Formulas](../../../Flashcards/dbms-warehousing/card-17/README.md)
- **Navigation:** [← Previous](../q44/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q46/README.md)
