# Q12: Ridge Regression — Summed Loss (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part I — Evaluation, Linear Regression & Ridge Regularization |
| **Question ID** | `Q12` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 03 — Ridge Regression (L2 Regularization)](../../../Flashcards/ml/card-03/README.md) |

## Question

Centered $x = (-1, 0, 1)$, $y = (-2, 0, 2)$. Minimize $\sum_i (y_i - b x_i)^2 + 2b^2$ with no intercept. What is $b$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `1`

Here the squared-error loss is **summed** (not averaged by $\frac{1}{n}$):
$$J(b) = \sum_{i=1}^{3} (y_i - b x_i)^2 + 2b^2$$

1. Differentiate with respect to $b$ and set to $0$:
   $$\frac{dJ}{db} = -2 \sum_{i=1}^{3} x_i (y_i - b x_i) + 4b = 0$$
   $$-2 \sum x_i y_i + 2b \sum x_i^2 + 4b = 0 \implies b \left(\sum x_i^2 + 2\right) = \sum x_i y_i$$
   $$b = \frac{\sum x_i y_i}{\sum x_i^2 + \lambda} \quad \text{with } \lambda = 2$$
2. Compute the sums:
   $$\sum x_i y_i = (-1)(-2) + (0)(0) + (1)(2) = 2 + 0 + 2 = 4$$
   $$\sum x_i^2 = (-1)^2 + 0^2 + 1^2 = 2$$
3. Substitute:
   $$b = \frac{4}{2 + 2} = \frac{4}{4} = 1$$

*(Compare with [Q13](../q13/README.md), where averaging the loss by $\frac{1}{3}$ triples the effective penalty from $\lambda = 2$ to $3 \times 2 = 6$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For a **summed** loss $\sum (y_i - b x_i)^2 + \lambda b^2$, the exact closed-form ridge solution is $b = \frac{\sum x_i y_i}{\sum x_i^2 + \lambda}$.
- **Concept Card:** [Card 03](../../../Flashcards/ml/card-03/README.md)
- **Navigation:** [← Previous](../q11/README.md) • [All ML PYQs](../README.md) • [Next →](../q13/README.md)
