# Q58: Sampling Error (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part V — Rejection Sampling, Likelihood Weighting, ESS, Markov Blanket & Gibbs |
| **Question ID** | `Q58` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 21 — Approximate Inference by Sampling (Prior, Rejection, LW & Gibbs)](../../../Flashcards/ai/card-21/README.md) |

## Question
For independent Bernoulli samples with $p = 0.5$ and $N = 100$, what is the standard error of the sample proportion?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.05`

The standard error (standard deviation of the sample proportion $\hat{p}$) for $N$ independent $\text{Bernoulli}(p)$ trials is:

$$\text{SE}(\hat{p}) = \sqrt{\frac{p(1 - p)}{N}} = \sqrt{\frac{0.5 \times 0.5}{100}} = \sqrt{\frac{0.25}{100}} = \frac{0.5}{10} = 0.05$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For a fixed $N$, variance $p(1-p)/N$ is maximized at $p = 0.5$, giving the worst-case standard error $1/(2\sqrt{N})$.
- **Concept Card:** [Card 21 — Approximate Inference by Sampling](../../../Flashcards/ai/card-21/README.md)
- **Navigation:** [← Previous](../q57/README.md) • [All AI PYQs](../README.md) • [Next →](../q59/README.md)
