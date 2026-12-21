# Q39: Bias & Variance — Additive Decomposition (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part III — Decision Trees, Bias–Variance Trade-off & Cross-Validation |
| **Question ID** | `Q39` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 16 — Bias–Variance Trade-Off & Learning Curves](../../../Flashcards/ml/card-16/README.md) |

## Question

At fixed $x$, truth is $4$, mean fitted prediction over training samples is $2$, its variance is $3$, and independent test-noise variance is $1$. What is expected squared prediction error?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `8`

Substitute directly into the squared-error bias–variance decomposition:
$$\mathbb{E}\!\left[(y - \hat{f}(x))^2\right] = \text{Bias}^2 + \text{Var}(\hat{f}(x)) + \sigma^2$$

- $\text{Bias} = \mathbb{E}[\hat{f}(x)] - f(x) = 2 - 4 = -2 \implies \text{Bias}^2 = (-2)^2 = 4$
- $\text{Var}(\hat{f}(x)) = 3$
- $\sigma^2 = 1$

Total expected squared prediction error:
$$\mathbb{E}\!\left[(y - \hat{f}(x))^2\right] = 4 + 3 + 1 = 8$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always **square** the bias ($\text{Bias}^2$) before adding $\text{Var}$ and $\sigma^2$; variance and noise variance are already squared quantities.
- **Concept Card:** [Card 16](../../../Flashcards/ml/card-16/README.md)
- **Navigation:** [← Previous](../q38/README.md) • [All ML PYQs](../README.md) • [Next →](../q40/README.md)
