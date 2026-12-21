# Q40: Bias & Variance — Squared-Error Decomposition Claim (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part III — Decision Trees, Bias–Variance Trade-off & Cross-Validation |
| **Question ID** | `Q40` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 16 — Bias–Variance Trade-Off & Learning Curves](../../../Flashcards/ml/card-16/README.md) |

## Question

Which claim follows from the usual regression squared-error bias–variance decomposition?

- **A.** Bias enters without squaring.
- **B.** The same additive formula always holds for 0/1 classification loss.
- **C.** More flexible models always have lower test error.
- **D.** The variance term concerns variation in fitted predictions across training samples.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **D**

In $\mathbb{E}[(y - \hat{f}(x))^2] = (\mathbb{E}[\hat{f}(x)] - f(x))^2 + \mathbb{E}[(\hat{f}(x) - \mathbb{E}[\hat{f}(x)])^2] + \sigma^2$, the **variance** term measures how much the fitted prediction $\hat{f}(x)$ fluctuates across repeated random draws of the training dataset.

Why the other options are false:
- **A (false):** Bias enters **squared** ($\text{Bias}^2$), not linearly.
- **B (false):** The clean additive $\text{Bias}^2 + \text{Var} + \sigma^2$ identity holds for **squared-error loss**; 0/1 classification loss does **not** decompose additively in the same way (variance can even *help* a biased classifier).
- **C (false):** More flexible models reduce bias but increase variance; beyond the optimal complexity, overfitting raises test error (the U-shaped test-error curve).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Variance in bias–variance decomposition is over **different training sets**, not over noise in the test label (which is the irreducible term $\sigma^2$).
- **Concept Card:** [Card 16](../../../Flashcards/ml/card-16/README.md)
- **Navigation:** [← Previous](../q39/README.md) • [All ML PYQs](../README.md) • [Next →](../q41/README.md)
