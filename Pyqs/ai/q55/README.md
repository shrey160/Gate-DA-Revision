# Q55: Gibbs Sampling (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part V — Rejection Sampling, Likelihood Weighting, ESS, Markov Blanket & Gibbs |
| **Question ID** | `Q55` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 19 — Markov Blanket](../../../Flashcards/ai/card-19/README.md), [Card 21 — Approximate Inference by Sampling](../../../Flashcards/ai/card-21/README.md) |

## Question
Gibbs updates $A$ with evidence $b = \text{true},\; c = \text{true}$ in $A \to B,\; A \to C$. Given $P(a)=0.2$, $P(b \mid a)=0.8$, $P(c \mid a)=0.6$, $P(b \mid \neg a)=0.1$, $P(c \mid \neg a)=0.3$, what is $P(a \mid b, c)$ used in the update?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.8`

A single-site Gibbs update resamples $A$ conditioned on its Markov blanket $\{B, C\}$, which is proportional to the product of $A$'s own CPT and the CPTs of its children ($B$ and $C$):

$$P(A \mid b, c) \;\propto\; P(A) \cdot P(b \mid A) \cdot P(c \mid A)$$

Compute both unnormalized weights (using $P(\neg a) = 1 - 0.2 = 0.8$):

- **For $A = a$:** $0.2 \times 0.8 \times 0.6 = 0.096$
- **For $A = \neg a$:** $0.8 \times 0.1 \times 0.3 = 0.024$

Normalize:

$$P(a \mid b, c) = \frac{0.096}{0.096 + 0.024} = \frac{0.096}{0.12} = 0.8$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The Gibbs conditional for $X$ given its Markov blanket uses **only** $X$'s own CPT multiplied by the CPTs of every child of $X$: $P(X \mid \text{Pa}(X)) \prod_{Y \in \text{Ch}(X)} P(Y \mid \text{Pa}(Y))$.
- **Concept Card:** [Card 19 — Markov Blanket](../../../Flashcards/ai/card-19/README.md)
- **Navigation:** [← Previous](../q54/README.md) • [All AI PYQs](../README.md) • [Next →](../q56/README.md)
