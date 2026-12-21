# Q60: Principal Component Analysis — Sign Flip, Scaling & Rank (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part V — Unsupervised Learning: k-Means/Medoids, Hierarchical & PCA |
| **Question ID** | `Q60` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 23 — Principal Component Analysis (PCA): Variance & Error Views](../../../Flashcards/ml/card-23/README.md), [Card 24 — Master Model Comparison](../../../Flashcards/ml/card-24/README.md) |

## Question

Which statements about PCA are correct?

- **A.** Flipping a loading and its scores preserves reconstruction.
- **B.** PCA always retains the directions most useful for predicting a target.
- **C.** Standardizing features can change the principal directions.
- **D.** Centered data have at most $\min(n - 1, p)$ positive-variance components.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

- **A (true):** Eigenvectors/loadings are defined only up to a sign flip. Replacing $v_k \to -v_k$ flips its score $z_k = x \cdot v_k \to -z_k$, and the rank-1 reconstruction term is unchanged: $(-z_k)(-v_k) = z_k v_k$.
- **B (false):** PCA is strictly **unsupervised**—it maximizes *input variance* without looking at target labels $y$. A low-variance direction can carry the entire predictive signal for $y$.
- **C (true):** PCA on raw covariance is dominated by high-variance (large-unit) features. Standardizing features (equivalently running PCA on the **correlation matrix**) changes the covariance geometry and can completely change the principal directions.
- **D (true):** Centering $n$ rows enforces the linear constraint $\sum_{i=1}^n x_{ic} = 0$, reducing row rank to at most $n - 1$. Together with column count $p$, $\text{rank}(X_c) \le \min(n - 1, p)$, which caps the number of strictly positive covariance eigenvalues (positive-variance PCs).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** PCA is sign-flip invariant, **scale-sensitive**, strictly **unsupervised** (ignores $y$), and has at most $\min(n - 1, p)$ positive-variance components after centering.
- **Concept Card:** [Card 23](../../../Flashcards/ml/card-23/README.md), [Card 24](../../../Flashcards/ml/card-24/README.md)
- **Navigation:** [← Previous](../q59/README.md) • [All ML PYQs](../README.md)
