# Q07: Simple Regression — OLS Training Properties (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part I — Evaluation, Linear Regression & Ridge Regularization |
| **Question ID** | `Q07` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 01 — Simple Linear Regression (OLS)](../../../Flashcards/ml/card-01/README.md) |

## Question

For ordinary least squares with an intercept, nonconstant response, nonconstant predictor, and at least three observations, which are always true on the training sample?

- **A.** The residual sum is zero.
- **B.** The line passes through the sample means $(\bar{x}, \bar{y})$.
- **C.** Gaussian noise is required to calculate the least-squares coefficients.
- **D.** $\text{RSS}/n$ is the usual unbiased noise-variance estimator under the standard homoscedastic model.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B**

- **A (true):** Differentiating $\text{RSS} = \sum_{i=1}^n (y_i - b_0 - b_1 x_i)^2$ with respect to the intercept $b_0$ and setting to zero gives $-2\sum_{i=1}^n (y_i - \hat{y}_i) = 0 \implies \sum_{i=1}^n e_i = 0$.
- **B (true):** Dividing the intercept normal equation by $n$ yields $\bar{y} = b_0 + b_1 \bar{x}$, so the fitted OLS line always passes through $(\bar{x}, \bar{y})$.
- **C (false):** OLS coefficients come purely from minimizing squared error (an orthogonal projection). No Gaussian noise assumption is required to compute them (Gaussian noise is only needed to make OLS coincide with MLE and for exact finite-sample $t$/$F$-tests).
- **D (false):** Under the standard homoscedastic linear model with an intercept and one slope ($p + 1 = 2$ fitted parameters), the unbiased estimator of $\sigma^2$ is $\hat{\sigma}^2 = \frac{\text{RSS}}{n - 2}$, not $\frac{\text{RSS}}{n}$ (which is the biased MLE).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Including an intercept guarantees $\sum e_i = 0$ and passage through $(\bar{x}, \bar{y})$; the unbiased noise variance divides RSS by $n - 2$ (degrees of freedom), not $n$.
- **Concept Card:** [Card 01](../../../Flashcards/ml/card-01/README.md)
- **Navigation:** [← Previous](../q06/README.md) • [All ML PYQs](../README.md) • [Next →](../q08/README.md)
