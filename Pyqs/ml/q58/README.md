# Q58: Principal Component Analysis — Reconstruction Error (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part V — Unsupervised Learning: k-Means/Medoids, Hierarchical & PCA |
| **Question ID** | `Q58` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 23 — Principal Component Analysis (PCA): Variance & Error Views](../../../Flashcards/ml/card-23/README.md) |

## Question

A centered point is $(2, 0)$, and the retained unit loading is $\frac{(1, 1)}{\sqrt{2}}$. After orthogonal projection and reconstruction using only this component, what is squared reconstruction error?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2`

Let $x = (2, 0)$ and unit loading $v_1 = \left(\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}}\right)$.

1. **Compute the principal-component score (scalar projection):**
   $$z = x \cdot v_1 = (2)\!\left(\frac{1}{\sqrt{2}}\right) + (0)\!\left(\frac{1}{\sqrt{2}}\right) = \frac{2}{\sqrt{2}} = \sqrt{2}$$
2. **Reconstruct $x$ from the retained component:**
   $$\hat{x} = z v_1 = \sqrt{2} \cdot \frac{(1, 1)}{\sqrt{2}} = (1, 1)$$
3. **Compute the residual vector:**
   $$x - \hat{x} = (2, 0) - (1, 1) = (1, -1)$$
4. **Compute the squared reconstruction error:**
   $$\|x - \hat{x}\|_2^2 = 1^2 + (-1)^2 = 2$$

*(Pythagorean check: $\|x\|_2^2 = 4 = z^2 + \|x - \hat{x}\|_2^2 = (\sqrt{2})^2 + 2 = 2 + 2$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use the Pythagorean identity $\|x - \hat{x}\|_2^2 = \|x\|_2^2 - \sum_{k=1}^r (x \cdot v_k)^2$ as an instant cross-check for orthogonal PCA reconstruction error.
- **Concept Card:** [Card 23](../../../Flashcards/ml/card-23/README.md)
- **Navigation:** [← Previous](../q57/README.md) • [All ML PYQs](../README.md) • [Next →](../q59/README.md)
