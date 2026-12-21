# Card 03: Ridge Regression (L2 Regularization)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M1 — Simple Linear, Multiple Linear & Ridge Regression |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 3 |
| **Related Checkpoint(s)** | [Checkpoint Q2](../checkpoints/README.md#checkpoint-q2) |
| **Cross-Subject Bridges** | Upstream: [Maths — Card 13](../../maths/card-13/README.md) (Eigenvalues), [Maths — Card 15](../../maths/card-15/README.md) (SVD), [DBMS — Card 16](../../dbms-warehousing/card-16/README.md) (Feature Scaling) • Downstream: [Card 16](../card-16/README.md) (Bias–Variance) |

## Front Prompt
Why do we add an L2 penalty in Ridge regression, what is its closed-form solution, and how does $\lambda$ affect bias and variance?

## Core Card Content
**Why it works:** When features are correlated or $d > n$, OLS weights can swing to huge positive/negative values that cancel out on training data but explode on test data. Ridge adds $\lambda \|w\|_2^2$ to pull weights smoothly toward zero, trading a small increase in bias for a large drop in variance.

$$J(w) = \|y - Xw\|_2^2 + \lambda \|w\|_2^2 \implies \hat{w}_{\text{ridge}} = (X^T X + \lambda I)^{-1} X^T y \qquad (\lambda > 0)$$

- **Invertibility guarantee:** Adding $\lambda I$ shifts every eigenvalue $\mu_i$ of $X^T X$ to $\mu_i + \lambda > 0$, making $X^T X + \lambda I$ strictly positive definite and always invertible — even when $d > n$!
- **Effect of $\lambda$:** As $\lambda \to 0$, Ridge $\to$ OLS (low bias, high variance). As $\lambda \to \infty$, $w \to 0$ (high bias, low variance). Along principal direction $i$, Ridge shrinks coordinates by factor $\frac{\sigma_i^2}{\sigma_i^2 + \lambda}$ (low-variance directions shrink most).
- **Probabilistic view:** Ridge is **MAP estimation** under a zero-mean Gaussian prior $w \sim \mathcal{N}(0, \tau^2 I)$.

> **Exam Trap:** Never regularize the intercept $w_0$ (penalizing it shifts predictions toward $0$ instead of $\bar{y}$), and always standardize features before Ridge so large-scale features aren't unfairly under-penalized. Ridge shrinks weights smoothly toward zero but does not force exact zeros (unlike L1/Lasso).

## Deeper Explanation
- **Summed vs. averaged loss trap (GATE favorite!):** Always inspect whether the objective is
  $$\sum_{i=1}^n (y_i - x_i^T w)^2 + \lambda \|w\|_2^2 \quad \text{vs.} \quad \frac{1}{n}\sum_{i=1}^n (y_i - x_i^T w)^2 + \lambda \|w\|_2^2$$
  Multiplying the averaged objective by $n$ yields $\sum (y_i - x_i^T w)^2 + (n\lambda)\|w\|_2^2$ — so averaging the loss multiplies the effective penalty by $n$!
- **SVD shrinkage geometry:** If centered $X = U \Sigma V^T$, then
  $$\hat{y}_{\text{ridge}} = \sum_{i=1}^r \frac{\sigma_i^2}{\sigma_i^2 + \lambda} (u_i^T y) u_i$$
  Notice that $\hat{y}_{\text{ridge}}$ shrinks components with tiny singular values $\sigma_i$ (noisy, near-collinear directions) far more aggressively than dominant directions with large $\sigma_i$.
- **Unpenalized intercept limit:** If $w_0$ is left unpenalized and slopes are penalized, then as $\lambda \to \infty$, all slopes go to $0$ and the remaining objective $\sum (y_i - w_0)^2$ is minimized at $w_0 = \bar{y}$.
- **Does every single coordinate shrink monotonically with $\lambda$?** No! While the Euclidean norm $\|\hat{w}_{\text{ridge}}\|_2$ strictly decreases as $\lambda$ increases (when $\hat{w}_{\text{OLS}} \neq 0$), for *correlated* features an individual coordinate $|w_j|$ can temporarily increase before shrinking toward 0.

## Simple Worked Example
Minimize $J(b) = \sum (y_i - b x_i)^2 + \lambda b^2$ (no intercept) on centered $x = (-1, 0, 1)$, $y = (-2, 0, 2)$:
1. **Sufficient statistics:** $\sum x_i^2 = (-1)^2 + 0^2 + 1^2 = 2$ and $\sum x_i y_i = (-1)(-2) + 0 + (1)(2) = 4$.
2. **Closed form:**
   - **OLS ($\lambda = 0$):** $b_{\text{OLS}} = \frac{4}{2} = 2$.
   - **Ridge ($\lambda = 2$, summed loss):** $b = \frac{4}{2 + 2} = \mathbf{1}$.
3. **Compare averaged loss:** Minimize $\frac{1}{3}\sum (y_i - b x_i)^2 + 2b^2$. Multiply through by $3$: equivalent to $\sum (y_i - b x_i)^2 + 6b^2$, so
   $$b = \frac{4}{2 + 6} = \mathbf{0.5}$$
   Same $\lambda = 2$, completely different answer because the loss was averaged!

## Practice & Cross-Links
- **Checkpoints:** [Q2](../checkpoints/README.md#checkpoint-q2)
- **Related PYQs:** [Q04](../../../Pyqs/ml/q04/README.md), [Q12](../../../Pyqs/ml/q12/README.md), [Q13](../../../Pyqs/ml/q13/README.md), [Q14](../../../Pyqs/ml/q14/README.md), [Q15](../../../Pyqs/ml/q15/README.md)
- **Navigation:** [← Previous](../card-02/README.md) • [All ML Cards](../README.md) • [Next →](../card-04/README.md)
