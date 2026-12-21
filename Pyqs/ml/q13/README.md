# Q13: Ridge Regression — Averaged Loss Scaling (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part I — Evaluation, Linear Regression & Ridge Regularization |
| **Question ID** | `Q13` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 03 — Ridge Regression (L2 Regularization)](../../../Flashcards/ml/card-03/README.md) |

## Question

For the same centered $x = (-1, 0, 1)$, $y = (-2, 0, 2)$, minimize $\frac{1}{3} \sum_i (y_i - b x_i)^2 + 2b^2$. What is $b$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.5`

Here the squared-error loss is **averaged** by $\frac{1}{n} = \frac{1}{3}$:
$$J(b) = \frac{1}{3} \sum_{i=1}^{3} (y_i - b x_i)^2 + 2b^2$$

Multiplying the entire objective by the positive constant $3$ does not change the minimizer and converts it to the standard summed form:
$$3 J(b) = \sum_{i=1}^{3} (y_i - b x_i)^2 + 6b^2$$

Thus the **effective ridge penalty** is $\lambda_{\text{eff}} = n \lambda = 3 \times 2 = 6$.

Using $\sum x_i y_i = 4$ and $\sum x_i^2 = 2$ (from [Q12](../q12/README.md)):
$$b = \frac{\sum x_i y_i}{\sum x_i^2 + \lambda_{\text{eff}}} = \frac{4}{2 + 6} = \frac{4}{8} = 0.5$$

(Direct derivative check: $-\frac{2}{3}(4 - 2b) + 4b = 0 \implies -\frac{8}{3} + \frac{16}{3}b = 0 \implies b = \frac{8}{16} = 0.5$.)

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always check whether the loss is **summed** or **averaged**: putting $\frac{1}{n}$ in front of the squared error multiplies the effective ridge penalty by $n$ ($\lambda_{\text{eff}} = n\lambda$).
- **Concept Card:** [Card 03](../../../Flashcards/ml/card-03/README.md)
- **Navigation:** [← Previous](../q12/README.md) • [All ML PYQs](../README.md) • [Next →](../q14/README.md)
