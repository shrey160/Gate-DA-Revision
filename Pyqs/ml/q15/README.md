# Q15: Ridge Regression — Limit as $\lambda \to \infty$ (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part I — Evaluation, Linear Regression & Ridge Regularization |
| **Question ID** | `Q15` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 03 — Ridge Regression (L2 Regularization)](../../../Flashcards/ml/card-03/README.md) |

## Question

An intercept is left unpenalized, and all feature slopes receive a ridge penalty. What is the limiting fitted predictor as $\lambda \to \infty$?

- **A.** Zero regardless of the data
- **B.** The training response mean
- **C.** The first principal-component score
- **D.** The largest observed response

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B — The training response mean**

The objective is:
$$\min_{b_0, b} \sum_{i=1}^{n} (y_i - b_0 - x_i^T b)^2 + \lambda \|b\|_2^2$$

As $\lambda \to \infty$, any nonzero slope $b \neq 0$ incurs an infinite penalty, so all penalized slopes shrink to $b \to 0$. The remaining unpenalized problem is:
$$\min_{b_0} \sum_{i=1}^{n} (y_i - b_0)^2$$
whose unique minimizer is $b_0 = \bar{y} = \frac{1}{n} \sum_{i=1}^{n} y_i$. Thus the limiting predictor is the constant $\hat{y} = \bar{y}$.

Why the other options are false:
- **A (false):** $\hat{y} \to 0$ happens only if the intercept $b_0$ were penalized (or omitted from the model).
- **C (false):** Ridge shrinks smoothly along all principal directions with weight $\frac{\sigma_k^2}{\sigma_k^2 + \lambda}$, all going to $0$ as $\lambda \to \infty$.
- **D (false):** Squared error is minimized by the mean $\bar{y}$, not the maximum.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Because the intercept is **unpenalized** in standard Ridge regression, $\hat{y} \to \bar{y}$ (not $0$) as $\lambda \to \infty$.
- **Concept Card:** [Card 03](../../../Flashcards/ml/card-03/README.md)
- **Navigation:** [← Previous](../q14/README.md) • [All ML PYQs](../README.md) • [Next →](../q16/README.md)
