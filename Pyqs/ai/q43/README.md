# Q43: Variable Elimination (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part IV — Bayesian Networks, d-Separation, Factors & Variable Elimination |
| **Question ID** | `Q43` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md) |

## Question
The complete final unnormalized binary query factor has $F(A=0) = 0.62$ and $F(A=1) = 0.44$. What is normalized $P(A = 1)$? Give three decimals.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.415`

Compute the normalization constant $Z$ by summing over all values of the query variable $A$:

$$Z = F(A=0) + F(A=1) = 0.62 + 0.44 = 1.06$$

Divide the unnormalized entry for $A = 1$ by $Z$:

$$P(A = 1) = \frac{F(A=1)}{Z} = \frac{0.44}{1.06} = \frac{22}{53} \approx 0.41509 \approx 0.415$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Unnormalized factors at the end of Variable Elimination do not need to sum to `1`—always divide by the sum of all entries in the final query factor.
- **Concept Card:** [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md)
- **Navigation:** [← Previous](../q42/README.md) • [All AI PYQs](../README.md) • [Next →](../q44/README.md)
