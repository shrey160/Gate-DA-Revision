# Card 11: Systems of Linear Equations ($Ax = b$) & LU Decomposition

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M4 — Vector Spaces, Rank-Nullity, Matrices & Linear Systems |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 6 |
| **Related Checkpoint(s)** | [Checkpoint Q7](../checkpoints/README.md#checkpoint-q7) |
| **Cross-Subject Bridges** | Downstream: [ML — Card 03 (Ridge / normal equations solve)](../../ml/card-03/README.md), [Python & DSA](../../python-dsa/README.md) (computational cost $O(n^3)$ factorization vs $O(n^2)$ forward/back substitution) |

## Front Prompt
When does $Ax = b$ have $0$, $1$, or infinitely many solutions, and when does LU decomposition exist?

## Core Card Content
- **Consistency (Rouché–Capelli Theorem):** $Ax = b$ is consistent iff $\operatorname{rank}(A) = \operatorname{rank}([A \mid b])$.
- **Solution count** ($r = \operatorname{rank}(A)$, $n$ unknowns):
  - Consistent and $r = n \implies$ **unique solution**.
  - Consistent and $r < n \implies$ **infinitely many solutions** ($n - r$ free variables).
  - Inconsistent ($\operatorname{rank}(A) < \operatorname{rank}([A \mid b])$) $\implies$ **no solution**.
- **Homogeneous ($Ax = 0$):** Always consistent ($x = 0$); non-trivial solution exists iff $r < n$ (for square $A$, iff $\det(A) = 0$).
- **LU Decomposition ($A = LU$):** Factors $A$ into lower ($L$) $\times$ upper ($U$) triangular matrices; exists **without row swaps** iff all leading principal minors are nonzero.
  Solve $Ly = b$ (**forward substitution**), then $Ux = y$ (**backward substitution**).

> **Exam Trap:** For $m < n$ (more unknowns than equations), homogeneous $Ax = 0$ **always** has infinitely many solutions.

## Deeper Explanation
- **Geometric meaning of Rouché–Capelli:** Asking if $Ax = b$ has a solution is asking whether $b$ lies in the column space $C(A)$. Adding $b$ as an extra column increases the rank by $1$ iff $b \notin C(A)$ (inconsistent).
- **Complete solution structure:** If consistent, every solution has the form $x = x_p + x_n$, where $x_p$ is one particular solution and $x_n \in N(A)$. So there is a unique solution iff $N(A) = \{0\}$ ($r = n$).
- **Why LU without pivoting can fail even for invertible $A$:** Take $A = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$. It is invertible ($\det = -1$), yet its first leading principal minor is $\Delta_1 = 0$, giving a zero pivot. Swapping rows introduces a permutation matrix $P$: **$PA = LU$** (partial pivoting).
- **Why LU saves time for multiple RHS vectors:** Factoring $A = LU$ takes $O(n^3)$ once; solving $Ly = b$ and $Ux = y$ for each new $b$ takes only $O(n^2)$!

## Simple Worked Example
Solve $Ax = b$ using LU decomposition for $A = \begin{bmatrix} 2 & 1 \\ 4 & 5 \end{bmatrix}$ and $b = \begin{bmatrix} 4 \\ 14 \end{bmatrix}$:
1. **Check existence without swaps:** Leading principal minors are $\Delta_1 = 2 \neq 0$ and $\Delta_2 = 10 - 4 = 6 \neq 0$, so $A = LU$ exists!
2. **Factor $A = LU$:** Multiplier $\ell_{21} = 4/2 = 2$.
   $$L = \begin{bmatrix} 1 & 0 \\ 2 & 1 \end{bmatrix}, \qquad U = \begin{bmatrix} 2 & 1 \\ 0 & 3 \end{bmatrix}.$$
   *(Check: $LU = \begin{bmatrix} 2 & 1 \\ 4 & 2+3 \end{bmatrix} = A$.)*
3. **Forward substitution ($Ly = b$):** $y_1 = 4$, and $2(4) + y_2 = 14 \implies y_2 = 6$.
4. **Backward substitution ($Ux = y$):** $3x_2 = 6 \implies x_2 = 2$, and $2x_1 + 2 = 4 \implies x_1 = 1$. Solution: $x = [1, 2]^T$.

## Practice & Cross-Links
- **Checkpoints:** [Q7](../checkpoints/README.md#checkpoint-q7)
- **Related PYQs:** [L09](../../../Pyqs/maths/l09/README.md), [L10](../../../Pyqs/maths/l10/README.md), [L14](../../../Pyqs/maths/l14/README.md), [L20](../../../Pyqs/maths/l20/README.md), [L28](../../../Pyqs/maths/l28/README.md), [L29](../../../Pyqs/maths/l29/README.md)
- **Navigation:** [← Previous](../card-10/README.md) • [All Maths Cards](../README.md) • [Next →](../card-12/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
