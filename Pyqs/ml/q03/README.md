# Q03: Tasks & Evaluation — F1 Score (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part I — Evaluation, Linear Regression & Ridge Regularization |
| **Question ID** | `Q03` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 06 — Classification & Regression Evaluation Metrics](../../../Flashcards/ml/card-06/README.md) |

## Question

For a specified positive class, $\text{TP} = 12$, $\text{FP} = 3$, $\text{FN} = 5$, and $\text{TN} = 80$. What is $F_1$? Give a decimal.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.75`

Using the direct confusion-matrix formula for the $F_1$ score:
$$F_1 = \frac{2 \cdot \text{TP}}{2 \cdot \text{TP} + \text{FP} + \text{FN}}$$

Substitute $\text{TP} = 12$, $\text{FP} = 3$, $\text{FN} = 5$:
$$F_1 = \frac{2(12)}{2(12) + 3 + 5} = \frac{24}{24 + 3 + 5} = \frac{24}{32} = \frac{3}{4} = 0.75$$

Cross-check via Precision and Recall:
- $\text{Precision} = \frac{12}{12 + 3} = \frac{12}{15} = 0.8$
- $\text{Recall} = \frac{12}{12 + 5} = \frac{12}{17}$
- $F_1 = \frac{2PR}{P + R} = \frac{2 \cdot \frac{12}{15} \cdot \frac{12}{17}}{\frac{12}{15} + \frac{12}{17}} = \frac{24}{15 + 17} = \frac{24}{32} = 0.75$

Note that $\text{TN} = 80$ is a distractor and **does not enter $F_1$**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use $F_1 = \frac{2\text{TP}}{2\text{TP} + \text{FP} + \text{FN}}$ directly to avoid rounding errors; $\text{TN}$ is never used in Precision, Recall, or $F_1$.
- **Concept Card:** [Card 06](../../../Flashcards/ml/card-06/README.md)
- **Navigation:** [← Previous](../q02/README.md) • [All ML PYQs](../README.md) • [Next →](../q04/README.md)
