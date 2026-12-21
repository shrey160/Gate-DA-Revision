# L08: Quadratic Form PSD Threshold (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L08` |
| **Type** | `NAT` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 14 — Quadratic Forms & Definiteness](../../../Flashcards/maths/card-14/README.md) |

## Question
Let $Q(t) = \begin{bmatrix} 1 & t & 0 \\ t & 1 & t \\ 0 & t & 1 \end{bmatrix}$. Find the largest real $t \ge 0$ such that $\mathbf{x}^T Q(t)\mathbf{x} \ge 0$ for all $\mathbf{x} \in \mathbb{R}^3$ (4 decimals).

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.7071`

We need $Q(t)$ to be **positive semidefinite (PSD)**, i.e., all eigenvalues of $Q(t)$ must be $\ge 0$.

1. Decompose $Q(t) = I + tA$, where:
   $$A = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix}$$
2. Find the eigenvalues of $A$ from $\det(A - \mu I) = 0$:
   $$\begin{vmatrix} -\mu & 1 & 0 \\ 1 & -\mu & 1 \\ 0 & 1 & -\mu \end{vmatrix} = -\mu(\mu^2 - 1) - 1(-\mu) = -\mu^3 + 2\mu = -\mu(\mu^2 - 2) = 0$$
   So the eigenvalues of $A$ are $\mu \in \{-\sqrt{2},\; 0,\; \sqrt{2}\}$.
3. Since $Q(t) = I + tA$, its eigenvalues are $\lambda_i = 1 + t\mu_i$:
   $$\lambda \in \{1 - \sqrt{2}\,t,\;\; 1,\;\; 1 + \sqrt{2}\,t\}$$
4. For $t \ge 0$, the smallest eigenvalue is $1 - \sqrt{2}\,t$. Setting it $\ge 0$:
   $$1 - \sqrt{2}\,t \ge 0 \implies t \le \frac{1}{\sqrt{2}} \approx 0.7071$$

**Check via minors:** $\Delta_1 = 1 > 0$, $\Delta_2 = 1 - t^2 \ge 0 \implies t \le 1$, $\Delta_3 = 1 - 2t^2 \ge 0 \implies t \le 1/\sqrt{2} \approx 0.7071$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Writing $Q(t) = I + tA$ turns a PSD threshold question into finding the smallest eigenvalue $\lambda_{\min} = 1 + t\mu_{\min}(A) \ge 0$.
- **Concept Card:** [Card 14](../../../Flashcards/maths/card-14/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l07/README.md) • [All Maths PYQs](../README.md) • [Next →](../l09/README.md)
