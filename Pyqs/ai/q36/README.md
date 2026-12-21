# Q36: Bayesian Networks (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part IV — Bayesian Networks, d-Separation, Factors & Variable Elimination |
| **Question ID** | `Q36` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 17 — Bayesian Networks: Factorization & Parameter Counting](../../../Flashcards/ai/card-17/README.md) |

## Question
For $A \to B,\; A \to C$, $P(a) = 0.2$, $P(b \mid a) = 0.8$, $P(c \mid a) = 0.6$. What is $P(a, b, \neg c)$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.064`

By the Bayesian Network chain-rule factorization $P(X_1, \dots, X_n) = \prod_{i=1}^n P(X_i \mid \text{Pa}(X_i))$:

$$P(a, b, \neg c) = P(a) \cdot P(b \mid a) \cdot P(\neg c \mid a)$$

Since $P(\neg c \mid a) = 1 - P(c \mid a) = 1 - 0.6 = 0.4$:

$$P(a, b, \neg c) = 0.2 \times 0.8 \times 0.4 = 0.16 \times 0.4 = 0.064$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Any full joint entry in a BN is simply the product of each node's conditional probability given its parents—remember to take $1 - P(c \mid a)$ for negated events.
- **Concept Card:** [Card 17 — Bayesian Networks: Factorization & Parameter Counting](../../../Flashcards/ai/card-17/README.md)
- **Navigation:** [← Previous](../q35/README.md) • [All AI PYQs](../README.md) • [Next →](../q37/README.md)
