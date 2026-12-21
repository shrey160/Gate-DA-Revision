# Card 10: Determinants, Trace & Special Matrices

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M4 — Vector Spaces, Rank-Nullity, Matrices & Linear Systems |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 6 |
| **Related Checkpoint(s)** | [Checkpoint Q8](../checkpoints/README.md#checkpoint-q8) |
| **Cross-Subject Bridges** | Downstream: [ML — Card 23 (PCA orthogonal matrix $Q$)](../../ml/card-23/README.md), [ML — Card 03 (Ridge matrix inversion)](../../ml/card-03/README.md) |

## Front Prompt
Recall key determinant/trace identities and properties of Orthogonal, Idempotent, Nilpotent & Skew-Symmetric matrices.

## Core Card Content
- **Determinant & Trace Identities:**
  $$\det(AB) = \det(A)\det(B), \qquad \det(cA_{n \times n}) = c^n \det(A), \qquad \det(A^{-1}) = \frac{1}{\det(A)}, \qquad \operatorname{tr}(AB) = \operatorname{tr}(BA)$$
- **Orthogonal ($Q^T Q = I$):** $Q^{-1} = Q^T$, $\det(Q) = \pm 1$, preserves norms ($\|Qx\| = \|x\|$) and angles.
- **Idempotent ($P^2 = P$):** Eigenvalues are only $0$ or $1$; $\operatorname{rank}(P) = \operatorname{tr}(P)$; $I - P$ is also idempotent.
- **Nilpotent ($A^k = 0$):** All eigenvalues are $0$; $\operatorname{tr}(A) = 0$, $\det(A) = 0$.
- **Skew-Symmetric ($A^T = -A$):** Diagonal is $0$; eigenvalues are $0$ or purely imaginary; odd-order $\det(A) = 0$.

> **Exam Trap:** $\det(A + B) \neq \det(A) + \det(B)$ in general, and $(AB)^{-1} = B^{-1}A^{-1}$, $(AB)^T = B^T A^T$ (**order reverses!**).

## Deeper Explanation
- **Geometric meaning of $\det(A)$:** $|\det(A)|$ is the *volume scaling factor* of the linear map $x \mapsto Ax$ in $\mathbb{R}^n$ (and the sign tracks whether orientation flips). Scaling every axis by $c$ scales $n$-dimensional volume by $c^n$ — that's why $\det(cA) = c^n \det(A)$!
- **Why $\operatorname{tr}(ABC) = \operatorname{tr}(CAB) = \operatorname{tr}(BCA)$ (cyclic property):** Trace can be cyclically shifted, though NOT arbitrarily permuted ($\operatorname{tr}(ABC) \neq \operatorname{tr}(ACB)$ in general).
- **Quick proofs of the special-matrix eigenvalue rules:**
  - Orthogonal: $\|Qv\|_2 = |\lambda|\|v\|_2 = \|v\|_2 \implies |\lambda| = 1$ (so real eigenvalues are $\pm 1$; $\det(Q) = +1$ for rotations, $-1$ for reflections).
  - Idempotent: $P^2 v = Pv \implies \lambda^2 = \lambda \implies \lambda \in \{0, 1\}$. Since minimal polynomial divides $t(t - 1)$ (distinct roots), $P$ is always diagonalizable, so $\operatorname{tr}(P) = \text{mult}(1) = \operatorname{rank}(P)$.
  - Nilpotent: $A^k v = 0 \implies \lambda^k = 0 \implies \lambda = 0$. (Note: a nonzero nilpotent matrix is *never* diagonalizable!)
  - Skew-symmetric (odd $n$): $\det(A) = \det(A^T) = \det(-A) = (-1)^n \det(A) = -\det(A) \implies \det(A) = 0$.
- **Handy bonus identities from the revision bank:** Block triangular $\det\begin{bmatrix} B & C \\ 0 & D \end{bmatrix} = \det(B)\det(D)$ (`l06`, `l38`), and Matrix Determinant Lemma $\det(A + uu^T) = \det(A)(1 + u^TA^{-1}u)$ (`l25`).

## Simple Worked Example
Check $P = \begin{bmatrix} 0.5 & 0.5 \\ 0.5 & 0.5 \end{bmatrix}$ and $S = \begin{bmatrix} 0 & 2 & -1 \\ -2 & 0 & 3 \\ 1 & -3 & 0 \end{bmatrix}$:
1. **Idempotent check on $P$:** $P^2 = \begin{bmatrix} 0.25+0.25 & 0.25+0.25 \\ 0.25+0.25 & 0.25+0.25 \end{bmatrix} = P$. Therefore $\operatorname{rank}(P) = \operatorname{tr}(P) = 0.5 + 0.5 = 1$, and its eigenvalues are $1$ and $0$ (with $\det(P) = 0$). Also $I - P = \begin{bmatrix} 0.5 & -0.5 \\ -0.5 & 0.5 \end{bmatrix}$ is idempotent too.
2. **Skew-symmetric check on $S$:** $S^T = -S$, diagonal entries are all $0$, order $n = 3$ is odd, so $\det(S) = (-1)^3\det(S) = -\det(S) \implies \det(S) = 0$ (no cofactor expansion needed!).

## Practice & Cross-Links
- **Checkpoints:** [Q8](../checkpoints/README.md#checkpoint-q8)
- **Related PYQs:** [L06](../../../Pyqs/maths/l06/README.md), [L11](../../../Pyqs/maths/l11/README.md), [L12](../../../Pyqs/maths/l12/README.md), [L23](../../../Pyqs/maths/l23/README.md), [L25](../../../Pyqs/maths/l25/README.md), [L33](../../../Pyqs/maths/l33/README.md), [L38](../../../Pyqs/maths/l38/README.md)
- **Navigation:** [← Previous](../card-09/README.md) • [All Maths Cards](../README.md) • [Next →](../card-11/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
