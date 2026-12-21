# Q49: Rejection Sampling (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part V — Rejection Sampling, Likelihood Weighting, ESS, Markov Blanket & Gibbs |
| **Question ID** | `Q49` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 21 — Approximate Inference by Sampling (Prior, Rejection, LW & Gibbs)](../../../Flashcards/ai/card-21/README.md) |

## Question
Among `1000` ancestral samples, `120` match evidence $e$ and `42` of those also satisfy $q$. What is the rejection-sampling estimate of $P(q \mid e)$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.35`

Rejection sampling discards all samples that disagree with evidence $e$ and computes the empirical fraction of $q$ **among the accepted samples only**:

$$\hat{P}(q \mid e) = \frac{N(q, e)}{N(e)} = \frac{42}{120} = \frac{7}{20} = 0.35$$

*(Trap check: dividing `42 / 1000 = 0.042` estimates the **joint** probability $P(q \land e)$, NOT the conditional probability $P(q \mid e)$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** In rejection sampling, the denominator is the count of **accepted** samples matching $e$ (`120`), not the total number of generated draws (`1000`).
- **Concept Card:** [Card 21 — Approximate Inference by Sampling](../../../Flashcards/ai/card-21/README.md)
- **Navigation:** [← Previous](../q48/README.md) • [All AI PYQs](../README.md) • [Next →](../q50/README.md)
