# Q02: Tasks & Evaluation — MSE Calculation (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part I — Evaluation, Linear Regression & Ridge Regularization |
| **Question ID** | `Q02` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 06 — Classification & Regression Evaluation Metrics](../../../Flashcards/ml/card-06/README.md) |

## Question

Targets are $(1, 5, 6)$ and predictions are $(2, 3, 7)$. What is the mean squared error (MSE)?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2`

Recall the definition of Mean Squared Error (MSE) over $n$ observations:
$$\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$

1. Compute each residual $e_i = y_i - \hat{y}_i$:
   - $e_1 = 1 - 2 = -1$
   - $e_2 = 5 - 3 = 2$
   - $e_3 = 6 - 7 = -1$
2. Square each residual and sum (Residual Sum of Squares, RSS):
   $$\text{SSE} = (-1)^2 + 2^2 + (-1)^2 = 1 + 4 + 1 = 6$$
3. Divide by the number of observations $n = 3$:
   $$\text{MSE} = \frac{6}{3} = 2$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** MSE averages the squared residuals by $n$ (not $n - 1$ or $n - p$); always check whether a question asks for SSE/RSS, MSE, or RMSE.
- **Concept Card:** [Card 06](../../../Flashcards/ml/card-06/README.md)
- **Navigation:** [← Previous](../q01/README.md) • [All ML PYQs](../README.md) • [Next →](../q03/README.md)
