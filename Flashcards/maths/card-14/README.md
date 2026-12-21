# Card 14: Quadratic Forms & Definiteness

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M5 — Projections, Eigenvalues, Quadratic Forms & SVD |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 7 |
| **Related Checkpoint(s)** | No dedicated checkpoint in Q1–Q16 (paired with Module 5 checkpoints [Q9](../checkpoints/README.md#checkpoint-q9), [Q10](../checkpoints/README.md#checkpoint-q10); drill PYQs `l07`, `l08`, `l32`, `l34`) |
| **Cross-Subject Bridges** | Downstream: [ML — Card 03 (Ridge $X^TX + \lambda I$ is strictly PD)](../../ml/card-03/README.md), [ML — Card 23 (PCA covariance matrix is PSD)](../../ml/card-23/README.md), [Card 21](../card-21/README.md) (convexity generalization to Hessians) |

## Front Prompt
How do you classify the definiteness of a real symmetric quadratic form $q(x) = x^T A x$?

## Core Card Content
- **Positive Definite (PD, $x^T A x > 0$ for all $x \neq 0$):** All $\lambda_i > 0 \iff$ all leading principal minors $\Delta_k > 0$ (**Sylvester's criterion**).
- **Positive Semidefinite (PSD, $x^T A x \ge 0$):** All $\lambda_i \ge 0$. *(Note: $B^T B$ is always PSD, and PD iff $B$ has full column rank.)*
- **Negative Definite (ND, $x^T A x < 0$ for all $x \neq 0$):** All $\lambda_i < 0 \iff$ $\Delta_k$ alternate sign: $\Delta_1 < 0,\; \Delta_2 > 0,\; \Delta_3 < 0,\; \dots$
- **Indefinite:** Both positive and negative eigenvalues exist ($q(x)$ takes both $+$ and $-$ values).

> **Exam Trap:** Sylvester's leading-principal-minor test applies strictly to **PD/ND**; for **PSD** you must check **all** principal minors (or eigenvalues).

## Deeper Explanation
- **Converting a quadratic polynomial to a symmetric matrix:** Always **halve** the off-diagonal cross-terms! For $q(x, y) = ax^2 + 2bxy + cy^2$, the matrix is $A = \begin{bmatrix} a & b \\ b & c \end{bmatrix}$ (NOT $2b$ on the off-diagonals!).
- **Why Sylvester's leading-minor test fails for PSD:** Consider $A = \begin{bmatrix} 0 & 0 \\ 0 & -1 \end{bmatrix}$. Its leading principal minors are $\Delta_1 = 0 \ge 0$ and $\Delta_2 = 0 \ge 0$, yet $A$ is **negative semidefinite** (NOT PSD) because the second $1 \times 1$ principal minor is $-1 < 0$! Checking *all* principal minors (every subset of matching rows & columns) catches that immediately.
- **Why $B^T B$ is always PSD:** For any $x$, $x^T (B^T B) x = (Bx)^T (Bx) = \|Bx\|_2^2 \ge 0$, with equality iff $Bx = 0$. Therefore $B^T B$ is PD iff $N(B) = \{0\}$ (full column rank).
- **Quick 2×2 shortcuts:** Since $\lambda_1 + \lambda_2 = \operatorname{tr}(A)$ and $\lambda_1 \lambda_2 = \det(A)$:
  - PD: $\operatorname{tr} > 0$ and $\det > 0$.
  - ND: $\operatorname{tr} < 0$ and $\det > 0$.
  - Indefinite: $\det < 0$.
- **Geometric picture:** Level sets $x^T A x = c$ are ellipsoids (PD, bowl curving upward), parabolic troughs (PSD, flat along nullspace directions), or saddle-shaped hyperbolas (indefinite).

## Simple Worked Example
Classify two quadratic forms:
1. $q_1(x, y) = 2x^2 - 6xy + 5y^2 \implies A_1 = \begin{bmatrix} 2 & -3 \\ -3 & 5 \end{bmatrix}$ *(note $-6/2 = -3$)*.
   Leading principal minors: $\Delta_1 = 2 > 0$, $\Delta_2 = 2(5) - (-3)^2 = 10 - 9 = 1 > 0$.
   By Sylvester's criterion, $q_1$ is **Positive Definite (PD)**.
2. $q_2(x, y) = 2x^2 + 6xy + 2y^2 \implies A_2 = \begin{bmatrix} 2 & 3 \\ 3 & 2 \end{bmatrix}$.
   $\Delta_1 = 2 > 0$, $\Delta_2 = 4 - 9 = -5 < 0$ (eigenvalues $5$ and $-1$).
   Since eigenvalues have opposite signs, $q_2$ is **Indefinite**.

## Practice & Cross-Links
- **Checkpoints:** Module 5 checkpoints [Q9](../checkpoints/README.md#checkpoint-q9), [Q10](../checkpoints/README.md#checkpoint-q10)
- **Related PYQs:** [L07](../../../Pyqs/maths/l07/README.md), [L08](../../../Pyqs/maths/l08/README.md), [L32](../../../Pyqs/maths/l32/README.md), [L34](../../../Pyqs/maths/l34/README.md)
- **Navigation:** [← Previous](../card-13/README.md) • [All Maths Cards](../README.md) • [Next →](../card-15/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
