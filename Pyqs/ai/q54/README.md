# Q54: Effective Sample Size (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part V — Rejection Sampling, Likelihood Weighting, ESS, Markov Blanket & Gibbs |
| **Question ID** | `Q54` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 21 — Approximate Inference by Sampling (Prior, Rejection, LW & Gibbs)](../../../Flashcards/ai/card-21/README.md) |

## Question
Positive sample weights are `(1, 1, 2)`. Using $\text{ESS} = \dfrac{(\sum w)^2}{\sum (w^2)}$, what is ESS? Give three decimals.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2.667`

Compute the numerator and denominator:

- $\sum w = 1 + 1 + 2 = 4 \implies \left(\sum w\right)^2 = 4^2 = 16$
- $\sum w^2 = 1^2 + 1^2 + 2^2 = 1 + 1 + 4 = 6$

$$\text{ESS} = \frac{16}{6} = \frac{8}{3} \approx 2.667$$

*(Sanity check: $1 \le \text{ESS} \le N = 3$. Equal weights give $\text{ESS} = N = 3$; one dominant weight gives $\text{ESS} \approx 1$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $\text{ESS} = (\sum w)^2 / \sum w^2$ is scale-invariant and always lies in $[1, N]$; unequal weights pull ESS down below $N$.
- **Concept Card:** [Card 21 — Approximate Inference by Sampling](../../../Flashcards/ai/card-21/README.md)
- **Navigation:** [← Previous](../q53/README.md) • [All AI PYQs](../README.md) • [Next →](../q55/README.md)
