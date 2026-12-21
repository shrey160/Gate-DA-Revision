# Card 12: Orthogonal Projections & Least Squares

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M5 — Projections, Eigenvalues, Quadratic Forms & SVD |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 7 |
| **Related Checkpoint(s)** | [Checkpoint Q10](../checkpoints/README.md#checkpoint-q10) |
| **Cross-Subject Bridges** | Downstream: [ML — OLS & Card 03 (Ridge normal equations)](../../ml/card-03/README.md), [ML — Card 23 (PCA orthogonal projection onto top-$k$ PCs)](../../ml/card-23/README.md) |

## Front Prompt
Write the projection formulas onto a line and onto a subspace $C(A)$, and state projection matrix properties.

## Core Card Content
- **Onto line $a$:**
  $$p = \frac{a^T b}{a^T a}\,a, \qquad P = \frac{a a^T}{a^T a}$$
- **Onto subspace $C(A)$ (linearly independent columns):**
  - Normal equations: $A^T A \hat{x} = A^T b$
  - Projection matrix: $P = A(A^T A)^{-1} A^T$
  - If columns are orthonormal ($Q$): $P = Q Q^T$
- **Properties of orthogonal projection $P$:**
  - Symmetric ($P^T = P$) **and** Idempotent ($P^2 = P$) *(equivalently $P^T P = P$)*.
- **Error orthogonality:** Residual $e = b - A\hat{x}$ is perpendicular to $C(A)$ (i.e., $A^T e = 0$, so $e \in N(A^T)$).

> **Exam Trap:** $P$ is invertible **only** when $P = I$; otherwise $\det(P) = 0$ (some vectors project to $0$).

## Deeper Explanation
- **Why least squares gives the Normal Equations:** When $Ax = b$ has no exact solution ($b \notin C(A)$), we want the closest vector $p = A\hat{x} \in C(A)$ to $b$, minimizing $\|b - Ax\|_2^2$. Geometrically, the shortest segment from $b$ to a subspace meets it at a right angle: $e = b - A\hat{x} \perp C(A) \iff A^T(b - A\hat{x}) = 0 \iff A^T A \hat{x} = A^T b$.
- **Why full column rank is needed:** $A^T A$ is invertible iff $A$ has linearly independent columns ($r = n$). When features are collinear, $A^T A$ is singular — Ridge regression ([ML Card 03](../../ml/card-03/README.md)) fixes this by adding $\lambda I$ to get $A^T A + \lambda I$.
- **Orthogonal vs Oblique projection:** Idempotence ($P^2 = P$) alone makes $P$ a *projection*, possibly tilted/oblique (e.g., $\begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$ in `l37`). Adding **symmetry** ($P^T = P$) ensures the residual is perpendicular to the subspace!
- **Complementary projection:** $I - P$ projects orthogonally onto $C(A)^\perp = N(A^T)$, and the Pythagorean theorem holds: $\|b\|_2^2 = \|Pb\|_2^2 + \|(I - P)b\|_2^2$.
- **Trace shortcut:** For any orthogonal projection $P$ onto a $k$-dimensional subspace, $\operatorname{tr}(P) = \operatorname{rank}(P) = k$.

## Simple Worked Example
Fit the best constant line $y = c$ to data points $(x, y) = (1, 2), (2, 3), (3, 7)$, i.e., minimize $\|Ax - b\|_2^2$ with $A = \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix}$, $b = \begin{bmatrix} 2 \\ 3 \\ 7 \end{bmatrix}$.
1. **Normal equations:** $A^T A = 3$, $A^T b = 2 + 3 + 7 = 12 \implies 3\hat{c} = 12 \implies \hat{c} = 4$ (the sample mean!).
2. **Projection & residual:** $p = A\hat{c} = [4, 4, 4]^T$, and $e = b - p = [-2, -1, 3]^T$.
3. **Orthogonality check:** $A^T e = -2 - 1 + 3 = 0$ ✓.
4. **Pythagorean check:** $\|b\|^2 = 4 + 9 + 49 = 62$; $\|p\|^2 = 16 + 16 + 16 = 48$; $\|e\|^2 = 4 + 1 + 9 = 14$; and $48 + 14 = 62$ ✓.

## Practice & Cross-Links
- **Checkpoints:** [Q10](../checkpoints/README.md#checkpoint-q10)
- **Related PYQs:** [L05](../../../Pyqs/maths/l05/README.md), [L18](../../../Pyqs/maths/l18/README.md), [L19](../../../Pyqs/maths/l19/README.md), [L26](../../../Pyqs/maths/l26/README.md), [L27](../../../Pyqs/maths/l27/README.md), [L35](../../../Pyqs/maths/l35/README.md), [L37](../../../Pyqs/maths/l37/README.md)
- **Navigation:** [← Previous](../card-11/README.md) • [All Maths Cards](../README.md) • [Next →](../card-13/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
