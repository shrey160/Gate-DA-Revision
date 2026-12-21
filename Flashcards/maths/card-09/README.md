# Card 09: Vector Spaces, Basis & Rank-Nullity Theorem

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M4 — Vector Spaces, Rank-Nullity, Matrices & Linear Systems |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 5 |
| **Related Checkpoint(s)** | [Checkpoint Q7](../checkpoints/README.md#checkpoint-q7) |
| **Cross-Subject Bridges** | Downstream: [ML — Card 23 (PCA subspace/rank)](../../ml/card-23/README.md), [ML — Card 03 (Ridge when $X$ is rank-deficient)](../../ml/card-03/README.md) |

## Front Prompt
State linear independence, basis/dimension, Rank-Nullity, and the 4 Fundamental Subspaces of $A_{m \times n}$.

## Core Card Content
- **Rank-Nullity ($A_{m \times n}$, rank $r$):**
  $$\operatorname{rank}(A) + \operatorname{nullity}(A) = n \qquad (r \le \min(m, n))$$
- **Linear independence:** $\sum c_i v_i = 0 \implies \text{all } c_i = 0$.
- **Basis:** A linearly independent spanning set (its size equals the **dimension** of the subspace).
- **4 Fundamental Subspaces:**
  - Column space $C(A) \subseteq \mathbb{R}^m$ — $\dim = r$
  - Row space $C(A^T) \subseteq \mathbb{R}^n$ — $\dim = r$
  - Null space $N(A) \subseteq \mathbb{R}^n$ — $\dim = n - r$
  - Left null space $N(A^T) \subseteq \mathbb{R}^m$ — $\dim = m - r$
- **Orthogonality & Gram rank:**
  $$C(A^T) \perp N(A), \qquad C(A) \perp N(A^T), \qquad \operatorname{rank}(A^TA) = \operatorname{rank}(AA^T) = \operatorname{rank}(A)$$

> **Exam Trap:** $\operatorname{rank}(AB) \le \min(\operatorname{rank}(A), \operatorname{rank}(B))$ and $\operatorname{rank}(A + B) \le \operatorname{rank}(A) + \operatorname{rank}(B)$. Row operations preserve **row space**, NOT column space.

## Deeper Explanation
- **Subspace test:** A subset $W$ of a vector space is a subspace iff it is (1) non-empty (fastest check: contains $0$!), (2) closed under vector addition, and (3) closed under scalar multiplication. Non-homogeneous equations like $x + y = 1$ fail because $0 \notin W$.
- **Why Rank-Nullity holds geometrically:** A matrix $A_{m \times n}$ maps $\mathbb{R}^n \to \mathbb{R}^m$. Every input vector $x \in \mathbb{R}^n$ splits orthogonally into a row-space component (mapped one-to-one into $C(A)$, dimension $r$) and a null-space component (crushed to $0$, dimension $n - r$). So input dimensions $= r + (n - r) = n$.
- **Injective vs Surjective:**
  - **One-to-one (injective)** $\iff N(A) = \{0\} \iff r = n$ (full column rank).
  - **Onto (surjective onto $\mathbb{R}^m$)** $\iff C(A) = \mathbb{R}^m \iff r = m$ (full row rank).
- **Row-operation subtlety:** Row reduction puts pivot rows into a clean basis for $C(A^T)$, and *preserves linear dependencies among columns* (so pivot column indices tell you which columns of the **original** matrix $A$ form a basis of $C(A)$), even though the reduced column entries themselves span a different subspace!
- **Why $\operatorname{rank}(A^TA) = \operatorname{rank}(A)$:** Over $\mathbb{R}$, $A^TAx = 0 \implies x^TA^TAx = \|Ax\|_2^2 = 0 \implies Ax = 0$, so $N(A^TA) = N(A)$ and Rank-Nullity gives equal ranks.

## Simple Worked Example
Let $A = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \end{bmatrix}$ ($m = 2$, $n = 3$).
1. **Row reduce:** $R_2 \leftarrow R_2 - 2R_1$ gives $\begin{bmatrix} 1 & 2 & 3 \\ 0 & 0 & 0 \end{bmatrix}$, so $1$ pivot $\implies r = 1$.
2. **Column space $C(A) \subseteq \mathbb{R}^2$:** Span of the original pivot column $\begin{bmatrix} 1 \\ 2 \end{bmatrix}$ ($\dim = 1$). *(Note: NOT $\begin{bmatrix} 1 \\ 0 \end{bmatrix}$ from RREF!)*
3. **Row space $C(A^T) \subseteq \mathbb{R}^3$:** Span of $[1, 2, 3]^T$ ($\dim = 1$).
4. **Null space $N(A) \subseteq \mathbb{R}^3$:** $x_1 + 2x_2 + 3x_3 = 0$, so $\dim N(A) = 3 - 1 = 2$ (basis: $[-2, 1, 0]^T, [-3, 0, 1]^T$). Check: $[1,2,3]\cdot[-2,1,0] = 0$ and $[1,2,3]\cdot[-3,0,1] = 0 \implies C(A^T) \perp N(A)$.
5. **Left null space $N(A^T) \subseteq \mathbb{R}^2$:** $\dim = 2 - 1 = 1$ (basis: $[-2, 1]^T$). Check: $[-2, 1]\cdot[1, 2] = 0 \implies C(A) \perp N(A^T)$.

## Practice & Cross-Links
- **Checkpoints:** [Q7](../checkpoints/README.md#checkpoint-q7)
- **Related PYQs:** [L01](../../../Pyqs/maths/l01/README.md), [L02](../../../Pyqs/maths/l02/README.md), [L03](../../../Pyqs/maths/l03/README.md), [L04](../../../Pyqs/maths/l04/README.md), [L13](../../../Pyqs/maths/l13/README.md), [L24](../../../Pyqs/maths/l24/README.md), [L31](../../../Pyqs/maths/l31/README.md), [L39](../../../Pyqs/maths/l39/README.md)
- **Navigation:** [← Previous](../card-08/README.md) • [All Maths Cards](../README.md) • [Next →](../card-10/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
