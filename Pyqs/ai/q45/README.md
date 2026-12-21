# Q45: Variable Elimination (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part IV — Bayesian Networks, d-Separation, Factors & Variable Elimination |
| **Question ID** | `Q45` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md) |

## Question
Use the same complete CPTs in [Q44](../q44/README.md) and network $A \to B,\; A \to C$. What is $P(b \mid c)$? Give three decimals.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.333`

From [Q44](../q44/README.md): $P(a)=0.2$, $P(\neg a)=0.8$, $P(b \mid a)=0.8$, $P(b \mid \neg a)=0.1$, $P(c \mid a)=0.6$, $P(c \mid \neg a)=0.3$, and $P(c) = 0.36$.

Compute the joint probability $P(b, c)$ by summing out the hidden variable $A$:

$$\begin{aligned}
P(b, c) &= P(a) P(b \mid a) P(c \mid a) + P(\neg a) P(b \mid \neg a) P(c \mid \neg a) \\
&= (0.2 \times 0.8 \times 0.6) + (0.8 \times 0.1 \times 0.3) \\
&= 0.096 + 0.024 = 0.12
\end{aligned}$$

Now divide by the evidence probability $P(c) = 0.36$:

$$P(b \mid c) = \frac{P(b, c)}{P(c)} = \frac{0.12}{0.36} = \frac{1}{3} \approx 0.333$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Because $B$ and $C$ share common parent $A$ (a fork), observing $C$ transmits information through $A$ to $B$—always sum over $A$ first, then normalize by $P(c)$.
- **Concept Card:** [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md)
- **Navigation:** [← Previous](../q44/README.md) • [All AI PYQs](../README.md) • [Next →](../q46/README.md)
