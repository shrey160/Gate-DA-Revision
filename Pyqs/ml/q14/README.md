# Q14: Ridge Regression — Uniqueness, Monotonicity & Scaling (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part I — Evaluation, Linear Regression & Ridge Regularization |
| **Question ID** | `Q14` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 03 — Ridge Regression (L2 Regularization)](../../../Flashcards/ml/card-03/README.md) |

## Question

With objective $\|y - Xb\|^2 + \lambda \|b\|^2$ and $\lambda > 0$ (all displayed coefficients penalized), which statements are correct?

- **A.** There is a unique coefficient minimizer even if $X$ is rank deficient.
- **B.** Every coordinate magnitude must decrease monotonically as $\lambda$ increases.
- **C.** Changing predictor units can change the fit unless scaling/penalties are adjusted.
- **D.** Every irrelevant feature coefficient is exactly zero for finite $\lambda$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C**

- **A (true):** Since $X^T X$ is symmetric positive semidefinite ($\succeq 0$) and $\lambda > 0$, the matrix $X^T X + \lambda I$ is strictly positive definite ($\succ 0$) and therefore invertible. The closed-form solution $\hat{b}_{\text{ridge}} = (X^T X + \lambda I)^{-1} X^T y$ is unique even when $X$ is rank deficient (or $p > n$).
- **B (false):** Only the **overall $L_2$ norm** $\|\hat{b}_{\text{ridge}}\|_2$ is guaranteed to decrease monotonically as $\lambda$ increases. With correlated predictors, an individual coordinate $|\hat{b}_j|$ can temporarily **increase** as $\lambda$ rises before eventually shrinking toward $0$.
- **C (true):** Because the $L_2$ penalty $\lambda \sum b_j^2$ penalizes raw coefficient magnitudes equally, rescaling a feature (e.g., meters to millimeters) changes its coefficient scale and thus changes the fitted predictions unless predictors are standardized or penalties are adjusted.
- **D (false):** Ridge ($L_2$) regression shrinks coefficients smoothly toward $0$ (asymptotically as $\lambda \to \infty$), but does **not** perform exact feature selection—coefficients are generally nonzero for finite $\lambda$ (unlike Lasso/$L_1$).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Ridge guarantees a unique solution for $\lambda > 0$ and is scale-sensitive; however, individual $|b_j|$ need not be monotonic in $\lambda$, and $L_2$ does **not** set coefficients to exact zero.
- **Concept Card:** [Card 03](../../../Flashcards/ml/card-03/README.md)
- **Navigation:** [← Previous](../q13/README.md) • [All ML PYQs](../README.md) • [Next →](../q15/README.md)
