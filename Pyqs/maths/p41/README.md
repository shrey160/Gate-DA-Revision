# P41: Joint PMF & Conditional (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P41` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 05 — Joint, Marginal, Conditional, Covariance & Correlation](../../../Flashcards/maths/card-05/README.md) |

## Question
Joint PMF: $p(0,0) = 0.2$, $p(0,1) = 0.3$, $p(1,0) = 0.1$, $p(1,1) = 0.4$. Find $P(X = 1 \mid Y = 1)$ to $3$ decimals.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.571`

1. **Marginal probability $P(Y = 1)$:**
   $$P(Y = 1) = p(0, 1) + p(1, 1) = 0.3 + 0.4 = 0.7$$
2. **Conditional probability:**
   $$P(X = 1 \mid Y = 1) = \frac{p(1, 1)}{P(Y = 1)} = \frac{0.4}{0.7} = \frac{4}{7} \approx 0.5714 \approx 0.571$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always renormalize by the marginal probability of the *given* variable ($P(Y = 1) = 0.7$), not the joint total ($1.0$).
- **Concept Card:** [Card 05](../../../Flashcards/maths/card-05/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p40/README.md) • [All Maths PYQs](../README.md) • [Next →](../p42/README.md)
