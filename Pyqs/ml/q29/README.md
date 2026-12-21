# Q29: Linear Discriminant Analysis — Shared Covariance Properties (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q29` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 09 — Linear Discriminant Analysis (LDA) vs PCA](../../../Flashcards/ml/card-09/README.md) |

## Question

Which statements describe the standard Gaussian LDA classifier?

- **A.** A covariance matrix is shared across classes.
- **B.** The shared covariance must be diagonal.
- **C.** Class priors can shift decision boundaries.
- **D.** Pairwise discriminant differences are linear functions of $x$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

- **A (true):** Gaussian LDA assumes $X \mid (Y = k) \sim \mathcal{N}(\mu_k, \Sigma)$ with a **single pooled covariance matrix $\Sigma$** shared across all classes (if each class has its own $\Sigma_k$, the model is QDA).
- **B (false):** $\Sigma$ may be any symmetric positive-definite matrix (full/dense covariance capturing feature correlations). Restricting $\Sigma$ to be diagonal corresponds to **Gaussian Naive Bayes**, not general LDA.
- **C (true):** Each discriminant contains $+\ln \pi_k$, which shifts the intercept of the decision hyperplane (as seen in [Q28](../q28/README.md)).
- **D (true):** Because $\Sigma$ is shared, the quadratic term $-\frac{1}{2} x^T \Sigma^{-1} x$ cancels out when taking $\delta_j(x) - \delta_k(x)$, leaving a strictly linear function of $x$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Shared **full** covariance $\implies$ LDA (linear boundary); diagonal covariance $\implies$ Gaussian Naive Bayes; class-specific covariance $\Sigma_k$ $\implies$ QDA (quadratic boundary).
- **Concept Card:** [Card 09](../../../Flashcards/ml/card-09/README.md)
- **Navigation:** [← Previous](../q28/README.md) • [All ML PYQs](../README.md) • [Next →](../q30/README.md)
