# L35: Orthogonal Projection Residual (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L35` |
| **Type** | `NAT` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 14 |
| **Related Flashcard(s)** | [Card 12 — Orthogonal Projections & Least Squares](../../../Flashcards/maths/card-12/README.md) |

## Question
Project $\mathbf{b} = (1, 0, 0)^T$ orthogonally onto $C(A)$ where $A = \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{bmatrix}$. Find $\|\mathbf{r}\|_2^2$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `1/3` (approx. `0.333`)

Solve the Normal Equations $A^T A \mathbf{c} = A^T \mathbf{b}$ to get the projection $\mathbf{p} = A\mathbf{c}$ and residual $\mathbf{r} = \mathbf{b} - \mathbf{p}$:

1. Compute $A^T A$:
   $$A^T A = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \end{bmatrix}\begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{bmatrix} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$$
2. Compute $A^T \mathbf{b}$:
   $$A^T \mathbf{b} = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \end{bmatrix}\begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} = \begin{bmatrix} 1 \\ 0 \end{bmatrix}$$
3. Solve $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}\mathbf{c} = \begin{bmatrix} 1 \\ 0 \end{bmatrix}$:
   $$(A^T A)^{-1} = \frac{1}{3}\begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix} \implies \mathbf{c} = \frac{1}{3}\begin{bmatrix} 2 \\ -1 \end{bmatrix} = \begin{bmatrix} 2/3 \\ -1/3 \end{bmatrix}$$
4. Compute the projection $\mathbf{p} = A\mathbf{c}$:
   $$\mathbf{p} = \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{bmatrix}\begin{bmatrix} 2/3 \\ -1/3 \end{bmatrix} = \begin{bmatrix} 2/3 \\ -1/3 \\ 1/3 \end{bmatrix}$$
5. Compute the residual $\mathbf{r} = \mathbf{b} - \mathbf{p}$:
   $$\mathbf{r} = \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} - \begin{bmatrix} 2/3 \\ -1/3 \\ 1/3 \end{bmatrix} = \begin{bmatrix} 1/3 \\ 1/3 \\ -1/3 \end{bmatrix}$$
6. Compute $\|\mathbf{r}\|_2^2$:
   $$\|\mathbf{r}\|_2^2 = \left(\frac{1}{3}\right)^2 + \left(\frac{1}{3}\right)^2 + \left(-\frac{1}{3}\right)^2 = \frac{1 + 1 + 1}{9} = \frac{3}{9} = \frac{1}{3}$$

**Orthogonality check:** $A^T\mathbf{r} = \begin{bmatrix} 1/3 - 1/3 \\ 1/3 - 1/3 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}$. ✓

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always verify $A^T\mathbf{r} = \mathbf{0}$ after computing the projection residual — if $A^T\mathbf{r} \neq \mathbf{0}$, there is an arithmetic mistake in $\mathbf{c}$ or $\mathbf{p}$.
- **Concept Card:** [Card 12](../../../Flashcards/maths/card-12/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l34/README.md) • [All Maths PYQs](../README.md) • [Next →](../l36/README.md)
