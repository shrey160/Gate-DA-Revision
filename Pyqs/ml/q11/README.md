# Q11: Multiple Regression — Hat Matrix Properties (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part I — Evaluation, Linear Regression & Ridge Regularization |
| **Question ID** | `Q11` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 02 — Multiple Linear Regression & Geometry of OLS](../../../Flashcards/ml/card-02/README.md) |

## Question

For a full-column-rank design $Z$, let $H = Z(Z^T Z)^{-1} Z^T$. Which pair holds?

- **A.** $H^T = H$ and $H^2 = H$
- **B.** $H^T = -H$ and $H^2 = I$
- **C.** $H$ is always an invertible orthogonal matrix
- **D.** $Hy = 0$ for every response $y$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A — $H^T = H$ and $H^2 = H$**

The hat matrix $H = Z(Z^T Z)^{-1} Z^T$ is the **orthogonal projection matrix** onto $\text{col}(Z)$. We verify directly:

1. **Symmetry:**
   $$H^T = \left[Z(Z^T Z)^{-1} Z^T\right]^T = (Z^T)^T \left((Z^T Z)^{-1}\right)^T Z^T = Z(Z^T Z)^{-1} Z^T = H$$
2. **Idempotence:**
   $$H^2 = Z(Z^T Z)^{-1} \underbrace{(Z^T Z)(Z^T Z)^{-1}}_{I} Z^T = Z(Z^T Z)^{-1} Z^T = H$$

Why the other options are false:
- **B (false):** $H$ is symmetric (not skew-symmetric) and idempotent (not involutory).
- **C (false):** $H$ is an $n \times n$ matrix of rank $p \le n$. Whenever $n > p$, $H$ is singular (non-invertible) with eigenvalues only in $\{0, 1\}$.
- **D (false):** $Hy = \hat{y} = y$ for every $y \in \text{col}(Z)$; it is only $0$ when $y \perp \text{col}(Z)$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Any orthogonal projection (hat) matrix $H$ is **symmetric** ($H^T = H$) and **idempotent** ($H^2 = H$), with eigenvalues strictly in $\{0, 1\}$ and $\text{tr}(H) = \text{rank}(Z)$.
- **Concept Card:** [Card 02](../../../Flashcards/ml/card-02/README.md)
- **Navigation:** [← Previous](../q10/README.md) • [All ML PYQs](../README.md) • [Next →](../q12/README.md)
