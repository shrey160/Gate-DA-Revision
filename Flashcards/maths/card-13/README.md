# Card 13: Eigenvalues, Cayley–Hamilton & Diagonalization

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M5 — Projections, Eigenvalues, Quadratic Forms & SVD |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 7 |
| **Related Checkpoint(s)** | [Checkpoint Q9](../checkpoints/README.md#checkpoint-q9) |
| **Cross-Subject Bridges** | Downstream: [ML — Card 23 (PCA eigendecomposition of covariance matrix)](../../ml/card-23/README.md), [ML — Card 03 (Ridge eigenvalues $\lambda_i + \lambda$)](../../ml/card-03/README.md) |

## Front Prompt
State eigenvalue identities, Cayley–Hamilton, diagonalizability conditions, and the Spectral Theorem.

## Core Card Content
- **Definition & Trace/Det rules:**
  $$Av = \lambda v \;\; (v \neq 0), \qquad \det(A - \lambda I) = 0, \qquad \sum \lambda_i = \operatorname{tr}(A), \qquad \prod \lambda_i = \det(A)$$
- **Eigenvalue transforms:** If $A$ has eigenvalue $\lambda$, then:
  $$A^k \to \lambda^k, \qquad A^{-1} \to \frac{1}{\lambda}, \qquad cA + dI \to c\lambda + d, \qquad A^T \to \lambda$$
- **Cayley–Hamilton Theorem:** Every square matrix satisfies its own characteristic polynomial $p(A) = 0$ (useful to find $A^{-1}$ or high powers $A^k$).
- **Diagonalization ($A = PDP^{-1}$):** Possible iff $n$ linearly independent eigenvectors exist (i.e., $\operatorname{GM}(\lambda) = \operatorname{AM}(\lambda)$ for every $\lambda$; distinct eigenvalues are always sufficient).
- **Spectral Theorem (Real Symmetric $A = A^T$):** Always has **real** eigenvalues, **orthogonal** eigenvectors for distinct $\lambda$, and orthogonal diagonalization $A = Q\Lambda Q^T$.

> **Exam Trap:** Zero is an eigenvalue iff $\det(A) = 0$ (singular). Triangular/diagonal matrices have their eigenvalues right on the diagonal!

## Deeper Explanation
- **Geometric vs Algebraic Multiplicity ($\operatorname{GM} \le \operatorname{AM}$):**
  - $\operatorname{AM}(\lambda)$ = multiplicity of $\lambda$ as a root of $\det(A - \lambda I) = 0$.
  - $\operatorname{GM}(\lambda) = \dim N(A - \lambda I) = n - \operatorname{rank}(A - \lambda I)$ (number of independent eigenvectors).
  - Always $1 \le \operatorname{GM}(\lambda) \le \operatorname{AM}(\lambda)$. A matrix is defective (not diagonalizable) whenever even *one* eigenvalue has $\operatorname{GM} < \operatorname{AM}$ — e.g., a Jordan block $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ has $\operatorname{AM}(1) = 2$ but $\operatorname{GM}(1) = 1$.
- **Invertible $\neq$ Diagonalizable:** Those two properties are independent! $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ is invertible ($\det = 1$) yet *not* diagonalizable; $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ is singular ($\det = 0$) yet *is* diagonalizable.
- **Matrix polynomial power trick:** For any polynomial $p$, the eigenvalues of $p(A)$ are $p(\lambda_i)$ (same eigenvectors!). Hence $\det(A^2 + I) = \prod (\lambda_i^2 + 1)$ (`l17`).
- **Why Spectral Theorem dominates ML:** Covariance matrices $\Sigma$, Gram matrices $X^TX$, and Hessians are all real symmetric — guaranteeing real eigenvalues and an orthonormal eigenbasis $Q$ with $Q^{-1} = Q^T$ so $A = \sum_i \lambda_i q_i q_i^T$.

## Simple Worked Example
Analyze $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ (real symmetric!):
1. **Eigenvalues:** $\operatorname{tr}(A) = 4$, $\det(A) = 4 - 1 = 3 \implies \lambda^2 - 4\lambda + 3 = 0 \implies \lambda_1 = 3, \lambda_2 = 1$.
2. **Eigenvectors:**
   - $\lambda_1 = 3$: $(A - 3I) = \begin{bmatrix} -1 & 1 \\ 1 & -1 \end{bmatrix} \implies v_1 = [1, 1]^T$, unit $q_1 = \frac{1}{\sqrt{2}}[1, 1]^T$.
   - $\lambda_2 = 1$: $(A - I) = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} \implies v_2 = [1, -1]^T$, unit $q_2 = \frac{1}{\sqrt{2}}[1, -1]^T$.
   Check orthogonality: $q_1^T q_2 = \frac{1}{2}(1 - 1) = 0$ ✓.
3. **Orthogonal diagonalization:** $A = Q\Lambda Q^T$ with $\Lambda = \operatorname{diag}(3, 1)$ and $Q = [q_1\;\; q_2]$.
4. **Cayley–Hamilton inverse:** $A^2 - 4A + 3I = 0 \implies A^{-1} = \frac{1}{3}(4I - A) = \frac{1}{3}\begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}$.

## Practice & Cross-Links
- **Checkpoints:** [Q9](../checkpoints/README.md#checkpoint-q9)
- **Related PYQs:** [L15](../../../Pyqs/maths/l15/README.md), [L16](../../../Pyqs/maths/l16/README.md), [L17](../../../Pyqs/maths/l17/README.md), [L34](../../../Pyqs/maths/l34/README.md)
- **Navigation:** [← Previous](../card-12/README.md) • [All Maths Cards](../README.md) • [Next →](../card-14/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
