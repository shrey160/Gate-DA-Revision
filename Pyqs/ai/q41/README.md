# Q41: Variable Elimination (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part IV — Bayesian Networks, d-Separation, Factors & Variable Elimination |
| **Question ID** | `Q41` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md) |

## Question
A dense factor has scope $(A, B, C)$ with cardinalities $(2, 3, 4)$. How many entries are in the factor after summing out $B$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `8`

Initially, the dense factor $f(A, B, C)$ has $|A| \times |B| \times |C| = 2 \times 3 \times 4 = 24$ entries.

Summing out (marginalizing) $B$ removes $B$ from the factor's scope:

$$g(A, C) = \sum_{b \in \text{dom}(B)} f(A, b, C)$$

The resulting scope is $(A, C)$, which contains:

$$|A| \times |C| = 2 \times 4 = 8 \text{ entries}$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Summing out a variable removes it from the factor's scope, dividing the total table size by that variable's cardinality ($24 / 3 = 8$).
- **Concept Card:** [Card 20 — Exact Inference: Enumeration vs Variable Elimination (VE)](../../../Flashcards/ai/card-20/README.md)
- **Navigation:** [← Previous](../q40/README.md) • [All AI PYQs](../README.md) • [Next →](../q42/README.md)
