# Q51: Likelihood Weighting (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part V — Rejection Sampling, Likelihood Weighting, ESS, Markov Blanket & Gibbs |
| **Question ID** | `Q51` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 21 — Approximate Inference by Sampling (Prior, Rejection, LW & Gibbs)](../../../Flashcards/ai/card-21/README.md) |

## Question
Likelihood-weighted samples have query indicators `(1, 0, 1, 0)` and weights `(0.2, 0.1, 0.6, 0.1)`. What is the normalized weighted estimate for `query = true`?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.8`

Compute the normalized weighted average:

$$\hat{P}(q = \text{true} \mid e) = \frac{\sum_{i:\, q_i = 1} w_i}{\sum_{i=1}^{4} w_i}$$

- **Weight for `query = true`:** $0.2 + 0.6 = 0.8$
- **Total weight (all samples):** $0.2 + 0.1 + 0.6 + 0.1 = 1.0$

$$\hat{P}(q = \text{true} \mid e) = \frac{0.8}{1.0} = 0.8$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always weight each sample by its likelihood weight $w_i$ and normalize by $\sum_i w_i$—do not take an unweighted average of the indicators (`2/4 = 0.5`).
- **Concept Card:** [Card 21 — Approximate Inference by Sampling](../../../Flashcards/ai/card-21/README.md)
- **Navigation:** [← Previous](../q50/README.md) • [All AI PYQs](../README.md) • [Next →](../q52/README.md)
