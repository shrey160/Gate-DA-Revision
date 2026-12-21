# Q09: Multiple Regression — Normal Equations, No Intercept (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part I — Evaluation, Linear Regression & Ridge Regularization |
| **Question ID** | `Q09` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 02 — Multiple Linear Regression & Geometry of OLS](../../../Flashcards/ml/card-02/README.md) |

## Question

Fit a model with no intercept to design matrix $X$ with rows $(1, 0)$, $(0, 1)$, $(1, 1)$ and $y = (1, 2, 2)$. What is the second coefficient $b_2$? Give three decimals.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `1.667`

Write out $X$ and $y$:
$$X = \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{bmatrix}, \qquad y = \begin{bmatrix} 1 \\ 2 \\ 2 \end{bmatrix}$$

1. Compute $X^T X$:
   $$X^T X = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{bmatrix} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$$
2. Compute $X^T y$:
   $$X^T y = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \end{bmatrix} \begin{bmatrix} 1 \\ 2 \\ 2 \end{bmatrix} = \begin{bmatrix} 3 \\ 4 \end{bmatrix}$$
3. Solve the normal equations $X^T X b = X^T y$:
   $$\begin{cases} 2b_1 + b_2 = 3 \\ b_1 + 2b_2 = 4 \end{cases}$$
   Subtracting the first equation from the second gives:
   $$b_2 - b_1 = 1 \implies b_1 = b_2 - 1$$
   Substituting into $2b_1 + b_2 = 3$:
   $$2(b_2 - 1) + b_2 = 3 \implies 3b_2 = 5 \implies b_2 = \frac{5}{3} \approx 1.667$$
   (And $b_1 = \frac{2}{3}$.)

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Without an intercept, do **not** prepend a column of $1$s to $X$; directly solve $X^T X b = X^T y$.
- **Concept Card:** [Card 02](../../../Flashcards/ml/card-02/README.md)
- **Navigation:** [← Previous](../q08/README.md) • [All ML PYQs](../README.md) • [Next →](../q10/README.md)
