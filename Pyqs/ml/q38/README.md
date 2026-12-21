# Q38: Bias & Variance — Expected MSE from Samples (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part III — Decision Trees, Bias–Variance Trade-off & Cross-Validation |
| **Question ID** | `Q38` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 16 — Bias–Variance Trade-Off & Learning Curves](../../../Flashcards/ml/card-16/README.md) |

## Question

At fixed $x$, $f(x) = 3$. Two equally likely training samples yield predictions $2$ and $4$. Fresh independent target noise has variance $2$ and mean $0$. What is expected test squared error at $x$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `3`

Using the regression squared-error bias–variance decomposition:
$$\mathbb{E}\!\left[(y - \hat{f}(x))^2\right] = \text{Bias}^2 + \text{Var}(\hat{f}(x)) + \sigma^2$$

1. **Expected prediction:**
   $$\mathbb{E}[\hat{f}(x)] = \frac{2 + 4}{2} = 3$$
2. **Squared Bias:**
   $$\text{Bias}^2 = \left(\mathbb{E}[\hat{f}(x)] - f(x)\right)^2 = (3 - 3)^2 = 0$$
3. **Variance of $\hat{f}(x)$** (population variance over the 2 equally likely training draws, probability $0.5$ each):
   $$\text{Var}(\hat{f}(x)) = \frac{(2 - 3)^2 + (4 - 3)^2}{2} = \frac{(-1)^2 + 1^2}{2} = \frac{2}{2} = 1$$
4. **Irreducible noise variance:** $\sigma^2 = 2$.
5. **Total expected test squared error:**
   $$\mathbb{E}\!\left[(y - \hat{f}(x))^2\right] = 0 + 1 + 2 = 3$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Because the two training samples are given as the exact discrete distribution (probability $\frac{1}{2}$ each), compute the **exact** variance $\mathbb{E}[(\hat{f} - \mathbb{E}[\hat{f}])^2]$ dividing by $2$, *not* $2 - 1$.
- **Concept Card:** [Card 16](../../../Flashcards/ml/card-16/README.md)
- **Navigation:** [← Previous](../q37/README.md) • [All ML PYQs](../README.md) • [Next →](../q39/README.md)
