# Card 15: Singular Value Decomposition (SVD)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M5 — Projections, Eigenvalues, Quadratic Forms & SVD |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 8 |
| **Related Checkpoint(s)** | [Checkpoint Q10](../checkpoints/README.md#checkpoint-q10) |
| **Cross-Subject Bridges** | Downstream: [ML — Card 23 (PCA via SVD: variance $\sigma_k^2 / (n - 1)$)](../../ml/card-23/README.md), [ML — Card 03 (Ridge SVD shrinkage $\sigma_i / (\sigma_i^2 + \lambda)$)](../../ml/card-03/README.md) |

## Front Prompt
State the SVD factorization $A = U\Sigma V^T$, how singular values relate to $A^T A$, and norm/rank properties.

## Core Card Content
- **SVD ($A_{m \times n}$):**
  $$A = U_{m \times m}\,\Sigma_{m \times n}\,V_{n \times n}^T, \qquad \sigma_i = \sqrt{\lambda_i(A^T A)} \ge 0 \quad (\sigma_1 \ge \sigma_2 \ge \cdots)$$
- **Singular vectors:**
  - Columns of $V$ (**right** singular vectors): orthonormal eigenvectors of $A^T A$.
  - Columns of $U$ (**left** singular vectors): orthonormal eigenvectors of $A A^T$, satisfying $A v_i = \sigma_i u_i$.
- **Rank & Norms:**
  $$\operatorname{rank}(A) = \#\{\sigma_i > 0\}, \qquad \|A\|_2 = \sigma_1, \qquad \|A\|_F = \sqrt{\sum_i \sigma_i^2}$$
- **Best rank-$k$ approximation (Eckart–Young Theorem):**
  $$A_k = \sum_{i=1}^{k} \sigma_i u_i v_i^T, \qquad \|A - A_k\|_2 = \sigma_{k+1}$$

> **Exam Trap:** SVD exists for **every** rectangular matrix $A_{m \times n}$. For symmetric $A$, $\sigma_i = |\lambda_i|$ (**absolute value!**).

## Deeper Explanation
- **Geometric meaning of $A = U \Sigma V^T$:** Every linear transformation $A$ (even rectangular!) decomposes into 3 pure geometric steps:
  1. Rotate/reflect in $\mathbb{R}^n$ ($V^T$).
  2. Stretch/shrink along coordinate axes by nonnegative factors $\sigma_i$ (and pad/truncate dimensions via $\Sigma$).
  3. Rotate/reflect in $\mathbb{R}^m$ ($U$).
- **Dimensions sanity check (tested in `l40`):** For full SVD of $A_{m \times n}$, $U$ is $m \times m$ orthogonal, $\Sigma$ is $m \times n$ rectangular diagonal (with $\min(m, n)$ singular values on its main diagonal), and $V$ is $n \times n$ orthogonal. $A^T A$ ($n \times n$) and $A A^T$ ($m \times m$) share the exact same **nonzero** eigenvalues $\sigma_i^2$, differing only in how many zero eigenvalues pad the larger one!
- **Moore–Penrose Pseudoinverse ($A^+$):** Invert every **nonzero** $\sigma_i \to 1/\sigma_i$ (leave zeros as $0$) and transpose: $A^+ = V \Sigma^+ U^T$. Therefore $\|A^+\|_2 = 1 / \sigma_{\min > 0}$ (tested in `l22`).
- **Eckart–Young Frobenius error:** While spectral error is $\|A - A_k\|_2 = \sigma_{k+1}$, Frobenius error is $\|A - A_k\|_F = \sqrt{\sum_{i > k} \sigma_i^2}$. This is why keeping the top $k$ singular directions retains maximum variance in PCA!

## Simple Worked Example
Let $A = \begin{bmatrix} 3 & 0 \\ 0 & -5 \end{bmatrix}$ (symmetric, with negative eigenvalue $\lambda = -5$!).
1. **Compute $A^T A$:** $A^T A = \begin{bmatrix} 9 & 0 \\ 0 & 25 \end{bmatrix}$, eigenvalues $25, 9$.
2. **Ordered singular values:** $\sigma_1 = \sqrt{25} = 5 = |-5|$, $\sigma_2 = \sqrt{9} = 3 = |3|$ *(watch the sign and descending order!)*.
3. **Rank & norms:** $\operatorname{rank}(A) = 2$, $\|A\|_2 = \sigma_1 = 5$, $\|A\|_F = \sqrt{25 + 9} = \sqrt{34}$.
4. **Best rank-1 approximation (Eckart–Young):** $v_1 = [0, 1]^T$, $u_1 = Av_1/\sigma_1 = [0, -1]^T \implies A_1 = 5 u_1 v_1^T = \begin{bmatrix} 0 & 0 \\ 0 & -5 \end{bmatrix}$. Error: $\|A - A_1\|_2 = \left\|\begin{bmatrix} 3 & 0 \\ 0 & 0 \end{bmatrix}\right\|_2 = 3 = \sigma_2$ ✓.

## Practice & Cross-Links
- **Checkpoints:** [Q10](../checkpoints/README.md#checkpoint-q10)
- **Related PYQs:** [L21](../../../Pyqs/maths/l21/README.md), [L22](../../../Pyqs/maths/l22/README.md), [L30](../../../Pyqs/maths/l30/README.md), [L36](../../../Pyqs/maths/l36/README.md), [L40](../../../Pyqs/maths/l40/README.md)
- **Navigation:** [← Previous](../card-14/README.md) • [All Maths Cards](../README.md) • [Next →](../card-16/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
