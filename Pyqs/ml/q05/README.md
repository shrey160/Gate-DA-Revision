# Q05: Simple Regression — OLS Slope (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part I — Evaluation, Linear Regression & Ridge Regularization |
| **Question ID** | `Q05` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 01 — Simple Linear Regression (OLS)](../../../Flashcards/ml/card-01/README.md) |

## Question

Fit $y = b_0 + b_1 x$ by ordinary least squares with an intercept to $(0, 1)$, $(1, 2)$, $(2, 5)$. What is $b_1$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2`

1. Compute sample means:
   $$\bar{x} = \frac{0 + 1 + 2}{3} = 1, \qquad \bar{y} = \frac{1 + 2 + 5}{3} = \frac{8}{3}$$
2. Compute centered deviations $(x_i - \bar{x})$ and $(y_i - \bar{y})$:
   - $x_i - \bar{x}$: $(-1, 0, 1)$
   - $y_i - \bar{y}$: $\left(-\frac{5}{3}, -\frac{2}{3}, \frac{7}{3}\right)$
3. Compute $S_{xx}$ and $S_{xy}$:
   $$S_{xx} = \sum_{i=1}^{3} (x_i - \bar{x})^2 = (-1)^2 + 0^2 + 1^2 = 2$$
   $$S_{xy} = \sum_{i=1}^{3} (x_i - \bar{x})(y_i - \bar{y}) = (-1)\!\left(-\frac{5}{3}\right) + 0\!\left(-\frac{2}{3}\right) + (1)\!\left(\frac{7}{3}\right) = \frac{5}{3} + \frac{7}{3} = \frac{12}{3} = 4$$
4. Solve for the OLS slope $b_1$ (and intercept $b_0$):
   $$b_1 = \frac{S_{xy}}{S_{xx}} = \frac{4}{2} = 2$$
   $$b_0 = \bar{y} - b_1 \bar{x} = \frac{8}{3} - 2(1) = \frac{2}{3}$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always center both $x$ and $y$ before computing $b_1 = \frac{S_{xy}}{S_{xx}}$ when an intercept is included; omitting the intercept changes the formula to $\frac{\sum x_i y_i}{\sum x_i^2}$.
- **Concept Card:** [Card 01](../../../Flashcards/ml/card-01/README.md)
- **Navigation:** [← Previous](../q04/README.md) • [All ML PYQs](../README.md) • [Next →](../q06/README.md)
