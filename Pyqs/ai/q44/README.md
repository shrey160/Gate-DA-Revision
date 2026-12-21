# Q44: Variable Elimination (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part IV — Bayesian Networks, d-Separation, Factors & Variable Elimination |
| **Question ID** | `Q44` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md) |

## Question
In $A \to B,\; A \to C$, $P(a)=0.2$, $P(b \mid a)=0.8$, $P(b \mid \neg a)=0.1$, $P(c \mid a)=0.6$, $P(c \mid \neg a)=0.3$. What is $P(c)$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.36`

Because $B$ is an **unobserved leaf** (not a query variable, not evidence, and has no evidence descendants), summing out $B$ yields $\sum_b P(b \mid A) = 1$ identically, so $B$ drops out completely!

Now eliminate $A$ (Law of Total Probability):

$$P(c) = \sum_{A \in \{a, \neg a\}} P(A) \cdot P(c \mid A) = P(a) P(c \mid a) + P(\neg a) P(c \mid \neg a)$$

With $P(\neg a) = 1 - 0.2 = 0.8$:

$$P(c) = (0.2 \times 0.6) + (0.8 \times 0.3) = 0.12 + 0.24 = 0.36$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Any barren (unobserved leaf) node sums to `1` and can be pruned immediately before running Variable Elimination.
- **Concept Card:** [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md)
- **Navigation:** [← Previous](../q43/README.md) • [All AI PYQs](../README.md) • [Next →](../q45/README.md)
