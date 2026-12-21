# Q59: Principal Component Analysis — SVD to Covariance Eigenvalue (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part V — Unsupervised Learning: k-Means/Medoids, Hierarchical & PCA |
| **Question ID** | `Q59` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 23 — Principal Component Analysis (PCA): Variance & Error Views](../../../Flashcards/ml/card-23/README.md) |

## Question

A centered data matrix has $n = 5$ rows and singular values $(4, 2, 0)$. Using sample covariance denominator $n - 1$, what is its largest covariance eigenvalue?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `4`

Let $X_c$ be the column-centered data matrix with SVD $X_c = U \Sigma V^T$. The **sample covariance matrix** (using denominator $n - 1$) is:
$$S = \frac{1}{n - 1} X_c^T X_c = \frac{1}{n - 1} V (\Sigma^T \Sigma) V^T$$

Therefore, the eigenvalues of $S$ are directly related to the singular values $\sigma_k$ of $X_c$ by:
$$\lambda_k = \frac{\sigma_k^2}{n - 1}$$

For $n = 5$ (so $n - 1 = 4$) and singular values $(4, 2, 0)$:
- $\lambda_1 = \frac{4^2}{5 - 1} = \frac{16}{4} = 4$
- $\lambda_2 = \frac{2^2}{5 - 1} = \frac{4}{4} = 1$
- $\lambda_3 = \frac{0^2}{5 - 1} = 0$

Thus the largest covariance eigenvalue is `4`.

*(Trap check: forgetting to square $\sigma_1$, or dividing by $n = 5$ instead of $n - 1 = 4$, gives the wrong answer.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Sample covariance eigenvalues relate to centered-data singular values via $\lambda_k = \frac{\sigma_k^2}{n - 1}$—remember both the **square** and the **$n - 1$** denominator.
- **Concept Card:** [Card 23](../../../Flashcards/ml/card-23/README.md)
- **Navigation:** [← Previous](../q58/README.md) • [All ML PYQs](../README.md) • [Next →](../q60/README.md)
