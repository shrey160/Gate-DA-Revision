# Q59: Sampling Error (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part V — Rejection Sampling, Likelihood Weighting, ESS, Markov Blanket & Gibbs |
| **Question ID** | `Q59` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 21 — Approximate Inference by Sampling (Prior, Rejection, LW & Gibbs)](../../../Flashcards/ai/card-21/README.md) |

## Question
Under the independent-sample proportion standard-error formula with fixed $p$, by what factor must $N$ be multiplied to halve the standard error?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `4`

Since $\text{SE} = \sqrt{\dfrac{p(1 - p)}{N}} \propto \dfrac{1}{\sqrt{N}}$, let the new sample size be $c \cdot N$:

$$\text{SE}_{\text{new}} = \frac{\text{SE}_{\text{old}}}{\sqrt{c}} = \frac{\text{SE}_{\text{old}}}{2} \implies \sqrt{c} = 2 \implies c = 2^2 = 4$$

To cut the standard error by a factor of $k$, you must multiply the sample size $N$ by $k^2$. Here $k = 2$, so $N$ must be multiplied by **`4`**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Because $\text{SE} \propto 1/\sqrt{N}$, cutting error by $k\times$ always costs $k^2\times$ more independent samples (halving error $\implies 4\times$ samples).
- **Concept Card:** [Card 21 — Approximate Inference by Sampling](../../../Flashcards/ai/card-21/README.md)
- **Navigation:** [← Previous](../q58/README.md) • [All AI PYQs](../README.md) • [Next →](../q60/README.md)
