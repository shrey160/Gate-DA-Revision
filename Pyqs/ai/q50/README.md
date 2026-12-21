# Q50: Rejection Sampling (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part V — Rejection Sampling, Likelihood Weighting, ESS, Markov Blanket & Gibbs |
| **Question ID** | `Q50` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 21 — Approximate Inference by Sampling (Prior, Rejection, LW & Gibbs)](../../../Flashcards/ai/card-21/README.md) |

## Question
If evidence has prior probability `0.01`, how many matching assignments are expected among `1000` independent ancestral samples?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `10`

The number of accepted samples matching evidence $e$ out of $N$ independent prior draws follows $\text{Binomial}(N, P(e))$, whose expectation is:

$$\mathbb{E}[\text{accepted count}] = N \cdot P(e) = 1000 \times 0.01 = 10$$

99% of the samples are wasted/discarded—illustrating why rejection sampling scales poorly when evidence is rare (especially when there are many evidence variables).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Rejection sampling's acceptance rate equals $P(e)$, which shrinks exponentially with the number of evidence variables—motivating **Likelihood Weighting** and **Gibbs sampling**.
- **Concept Card:** [Card 21 — Approximate Inference by Sampling](../../../Flashcards/ai/card-21/README.md)
- **Navigation:** [← Previous](../q49/README.md) • [All AI PYQs](../README.md) • [Next →](../q51/README.md)
