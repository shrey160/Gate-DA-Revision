# L18: Projection onto a Line (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L18` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 12 — Orthogonal Projections & Least Squares](../../../Flashcards/maths/card-12/README.md) |

## Question
Find the squared Euclidean distance from $\mathbf{b} = (1, 2, 2)$ to the line spanned by $\mathbf{u} = (1, 1, 0)$ in $\mathbb{R}^3$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `9/2` (`4.5`)

1. Compute the orthogonal projection of $\mathbf{b}$ onto $\operatorname{span}(\mathbf{u})$:
   $$\operatorname{proj}_{\mathbf{u}}(\mathbf{b}) = \frac{\mathbf{u}^T \mathbf{b}}{\mathbf{u}^T \mathbf{u}}\,\mathbf{u}$$
   - $\mathbf{u}^T \mathbf{b} = (1)(1) + (1)(2) + (0)(2) = 3$
   - $\mathbf{u}^T \mathbf{u} = 1^2 + 1^2 + 0^2 = 2$
   $$\mathbf{p} = \frac{3}{2}(1, 1, 0) = \left(\frac{3}{2}, \frac{3}{2}, 0\right)$$
2. Compute the residual (error) vector $\mathbf{r} = \mathbf{b} - \mathbf{p}$:
   $$\mathbf{r} = \left(1 - \frac{3}{2},\; 2 - \frac{3}{2},\; 2 - 0\right) = \left(-\frac{1}{2},\; \frac{1}{2},\; 2\right)$$
3. Compute the squared Euclidean norm $\|\mathbf{r}\|_2^2$:
   $$\|\mathbf{r}\|_2^2 = \left(-\frac{1}{2}\right)^2 + \left(\frac{1}{2}\right)^2 + 2^2 = \frac{1}{4} + \frac{1}{4} + 4 = \frac{9}{2} = 4.5$$

**Pythagorean cross-check:** $\|\mathbf{b}\|^2 = 1 + 4 + 4 = 9$, $\|\mathbf{p}\|^2 = \frac{9}{4} + \frac{9}{4} = \frac{9}{2}$, so $\|\mathbf{r}\|^2 = \|\mathbf{b}\|^2 - \|\mathbf{p}\|^2 = 9 - \frac{9}{2} = \frac{9}{2}$. ✓

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For projection onto a single vector $\mathbf{u}$, Pythagoras gives $\|\mathbf{r}\|^2 = \|\mathbf{b}\|^2 - \frac{(\mathbf{u}^T\mathbf{b})^2}{\|\mathbf{u}\|^2}$ as an instant cross-check.
- **Concept Card:** [Card 12](../../../Flashcards/maths/card-12/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l17/README.md) • [All Maths PYQs](../README.md) • [Next →](../l19/README.md)
