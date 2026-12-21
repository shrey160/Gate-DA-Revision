# Q57: Principal Component Analysis — Explained Variance Ratio (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part V — Unsupervised Learning: k-Means/Medoids, Hierarchical & PCA |
| **Question ID** | `Q57` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 23 — Principal Component Analysis (PCA): Variance & Error Views](../../../Flashcards/ml/card-23/README.md) |

## Question

The covariance matrix is $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$. What fraction of total variance is explained by its first principal component?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.75`

1. Find the eigenvalues of $\Sigma = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$:
   $$\det(\Sigma - \lambda I) = (2 - \lambda)^2 - 1^2 = 0 \implies 2 - \lambda = \pm 1$$
   $$\lambda_1 = 2 + 1 = 3, \qquad \lambda_2 = 2 - 1 = 1$$
   (Sanity check: $\text{tr}(\Sigma) = 2 + 2 = 4 = \lambda_1 + \lambda_2$, and $\det(\Sigma) = 4 - 1 = 3 = \lambda_1 \lambda_2$.)
2. Compute the explained variance ratio of the first principal component:
   $$\text{EVR}_1 = \frac{\lambda_1}{\lambda_1 + \lambda_2} = \frac{3}{3 + 1} = \frac{3}{4} = 0.75$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For any symmetric $2 \times 2$ matrix $\begin{bmatrix} a & b \\ b & a \end{bmatrix}$, the eigenvalues are immediately $a + b$ and $a - b$—and total variance equals $\text{tr}(\Sigma) = \sum \lambda_k$.
- **Concept Card:** [Card 23](../../../Flashcards/ml/card-23/README.md)
- **Navigation:** [← Previous](../q56/README.md) • [All ML PYQs](../README.md) • [Next →](../q58/README.md)
