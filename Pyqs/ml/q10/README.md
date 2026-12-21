# Q10: Multiple Regression — Rank Deficiency & Projection (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part I — Evaluation, Linear Regression & Ridge Regularization |
| **Question ID** | `Q10` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 02 — Multiple Linear Regression & Geometry of OLS](../../../Flashcards/ml/card-02/README.md) |

## Question

Consider ordinary least squares over a fixed design, allowing rank deficiency. Which statements are correct?

- **A.** Dependent columns can lead to nonunique coefficients.
- **B.** Dependent columns imply nonunique least-squares fitted vectors.
- **C.** The residual is orthogonal to every design column.
- **D.** Adding predictors to a nested model cannot increase the minimum training RSS.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

- **A (true):** If columns of $X$ are linearly dependent, $\mathcal{N}(X) \neq \{0\}$. For any $v \in \mathcal{N}(X)$, $\hat{b} + v$ gives the exact same prediction $X(\hat{b} + v) = X\hat{b}$ and same RSS, so $\hat{b}$ is nonunique (infinitely many solutions).
- **B (false):** Even when $\hat{b}$ is nonunique, the least-squares fitted vector $\hat{y} = X\hat{b}$ is the **orthogonal projection of $y$ onto $\text{col}(X)$**, which is **always unique** because $\text{col}(X)$ is a closed convex subspace.
- **C (true):** The normal equations $X^T(y - X\hat{b}) = 0 \implies X^T e = 0$ hold for every OLS minimizer regardless of rank, meaning $e$ is orthogonal to every column of $X$.
- **D (true):** Adding predictors expands the column space $\text{col}(X) \subseteq \text{col}(X')$. Minimizing $\|y - \hat{y}\|^2$ over a strictly larger (or equal) subspace can never increase the minimum training RSS.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Under collinearity, the coefficient vector $\hat{b}$ is **nonunique**, but the fitted vector $\hat{y} = X\hat{b}$ (orthogonal projection onto $\text{col}(X)$) is **always unique**.
- **Concept Card:** [Card 02](../../../Flashcards/ml/card-02/README.md)
- **Navigation:** [← Previous](../q09/README.md) • [All ML PYQs](../README.md) • [Next →](../q11/README.md)
