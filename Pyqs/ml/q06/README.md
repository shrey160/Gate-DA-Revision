# Q06: Simple Regression — RSS Calculation (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part I — Evaluation, Linear Regression & Ridge Regularization |
| **Question ID** | `Q06` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 01 — Simple Linear Regression (OLS)](../../../Flashcards/ml/card-01/README.md) |

## Question

For the same three pairs $(0, 1)$, $(1, 2)$, $(2, 5)$, least squares gives $\hat{y} = \frac{2}{3} + 2x$. What is the residual sum of squares (RSS)? Give three decimals.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.667`

1. Compute the fitted values $\hat{y}_i = \frac{2}{3} + 2x_i$:
   - At $x = 0$: $\hat{y}_1 = \frac{2}{3}$
   - At $x = 1$: $\hat{y}_2 = \frac{2}{3} + 2 = \frac{8}{3}$
   - At $x = 2$: $\hat{y}_3 = \frac{2}{3} + 4 = \frac{14}{3}$
2. Compute the residuals $e_i = y_i - \hat{y}_i$:
   - $e_1 = 1 - \frac{2}{3} = \frac{1}{3}$
   - $e_2 = 2 - \frac{8}{3} = -\frac{2}{3}$
   - $e_3 = 5 - \frac{14}{3} = \frac{1}{3}$
   (Sanity check: $\sum e_i = \frac{1}{3} - \frac{2}{3} + \frac{1}{3} = 0$.)
3. Sum the squared residuals:
   $$\text{RSS} = \left(\frac{1}{3}\right)^2 + \left(-\frac{2}{3}\right)^2 + \left(\frac{1}{3}\right)^2 = \frac{1}{9} + \frac{4}{9} + \frac{1}{9} = \frac{6}{9} = \frac{2}{3} \approx 0.667$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use $\sum e_i = 0$ as a fast arithmetic sanity check for any OLS model with an intercept before squaring the residuals to find RSS.
- **Concept Card:** [Card 01](../../../Flashcards/ml/card-01/README.md)
- **Navigation:** [← Previous](../q05/README.md) • [All ML PYQs](../README.md) • [Next →](../q07/README.md)
