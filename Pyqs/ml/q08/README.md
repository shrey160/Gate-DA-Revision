# Q08: Simple Regression — Test $R^2$ Range (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part I — Evaluation, Linear Regression & Ridge Regularization |
| **Question ID** | `Q08` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 06 — Classification & Regression Evaluation Metrics](../../../Flashcards/ml/card-06/README.md), [Card 01 — Simple Linear Regression (OLS)](../../../Flashcards/ml/card-01/README.md) |

## Question

The response in a held-out set is nonconstant. Which statement about test $R^2 = 1 - \text{RSS} / \text{TSS}$ is correct?

- **A.** It must lie between 0 and 1.
- **B.** It cannot be computed for a model with an intercept.
- **C.** It can be negative.
- **D.** It equals the squared training correlation.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C — It can be negative.**

On a held-out (test) set, $\text{TSS} = \sum_{i \in \text{test}} (y_i - \bar{y}_{\text{test}})^2 > 0$ is the squared error of always predicting the test mean $\bar{y}_{\text{test}}$. A poorly generalizing model can produce $\text{RSS} > \text{TSS}$ on test data, yielding:
$$R^2_{\text{test}} = 1 - \frac{\text{RSS}}{\text{TSS}} < 0$$

Why the other options are false:
- **A (false):** $0 \le R^2 \le 1$ is only guaranteed on the **training set** for OLS **with an intercept**; test $R^2 \in (-\infty, 1]$.
- **B (false):** $R^2 = 1 - \text{RSS}/\text{TSS}$ is well-defined whenever $\text{TSS} > 0$, regardless of whether the model has an intercept.
- **D (false):** Squared Pearson correlation $r^2$ is always $\ge 0$ and equals training $R^2$ only for simple OLS with an intercept—not held-out $R^2$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Unlike training $R^2$ (with intercept), **test $R^2$ can be negative** whenever the model performs worse than predicting the test-set mean.
- **Concept Card:** [Card 06](../../../Flashcards/ml/card-06/README.md), [Card 01](../../../Flashcards/ml/card-01/README.md)
- **Navigation:** [← Previous](../q07/README.md) • [All ML PYQs](../README.md) • [Next →](../q09/README.md)
