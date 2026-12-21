# Q46: Data Transformation — Z-Score Standardization (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | DBMS & Data Warehousing (`dbms-warehousing`) |
| **Part** | Part V — Data Preprocessing, Warehousing, OLAP Cubes & Measures |
| **Question ID** | `Q46` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_DBMS_Warehousing_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 17 — Feature Normalization Formulas](../../../Flashcards/dbms-warehousing/card-17/README.md) |

## Question
A variable is standardized using supplied mean `40` and standard deviation `5`. What is the z-score of value `50`?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **`2`**

Apply the z-score standardization formula:
$$z = \frac{x - \mu}{\sigma}$$

Substitute $x = 50$, $\mu = 40$, $\sigma = 5$:
$$z = \frac{50 - 40}{5} = \frac{10}{5} = 2$$

This means `50` lies exactly **2 standard deviations above the mean**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Z-score standardization produces mean `0` and standard deviation `1`, and is unbounded (unlike min–max scaling to `[0, 1]`).
- **Concept Card:** [Card 17 — Feature Normalization Formulas](../../../Flashcards/dbms-warehousing/card-17/README.md)
- **Navigation:** [← Previous](../q45/README.md) • [All DBMS PYQs](../README.md) • [Next →](../q47/README.md)
