# Q36: Decision Trees — Regression Leaf RSS Minimizer (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part III — Decision Trees, Bias–Variance Trade-off & Cross-Validation |
| **Question ID** | `Q36` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 14 — Gain Ratio, Continuous Features & Regression Trees](../../../Flashcards/ml/card-14/README.md) |

## Question

A regression-tree leaf contains responses $1, 2, 6$. Under squared error, what constant minimizes its RSS?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `3`

Minimize $f(c) = \sum_{i=1}^{3} (y_i - c)^2$ with respect to the leaf constant $c$:
$$\frac{df}{dc} = -2 \sum_{i=1}^{3} (y_i - c) = 0 \implies c = \frac{1}{3} \sum_{i=1}^{3} y_i = \bar{y}$$

Substitute $y = (1, 2, 6)$:
$$c = \frac{1 + 2 + 6}{3} = \frac{9}{3} = 3$$

*(Check: $\text{RSS}(3) = (-2)^2 + (-1)^2 + 3^2 = 4 + 1 + 9 = 14$. By contrast, the median $c = 2$ gives $\text{RSS}(2) = 1 + 0 + 16 = 17 > 14$, because the median minimizes absolute error $L_1$, not squared error $L_2$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Squared error ($L_2$/RSS) is minimized by the **arithmetic mean**; absolute error ($L_1$/MAE) is minimized by the **median**.
- **Concept Card:** [Card 14](../../../Flashcards/ml/card-14/README.md)
- **Navigation:** [← Previous](../q35/README.md) • [All ML PYQs](../README.md) • [Next →](../q37/README.md)
