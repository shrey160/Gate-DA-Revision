# Q18: Expectimax (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part II — Minimax, Alpha–Beta Pruning ($\alpha \ge \beta$), Expectimax & Utility |
| **Question ID** | `Q18` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 10 — Heuristic Evaluation, Horizon Effect & Expectiminimax](../../../Flashcards/ai/card-10/README.md) |

## Question
A chance node has terminal utilities `0` and `8` with probabilities `0.75` and `0.25`. What is its expectimax value?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2`

A chance node returns the probability-weighted expectation of its children's values:

$$V(\text{chance}) = \sum_{i} P(i) \cdot V(i) = 0.75 \times 0 + 0.25 \times 8 = 0 + 2 = 2$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Chance nodes compute **expected value** (not `min`), so standard alpha–beta pruning cannot prune a chance node without known finite bounds on terminal utilities.
- **Concept Card:** [Card 10 — Heuristic Evaluation, Horizon Effect & Expectiminimax](../../../Flashcards/ai/card-10/README.md)
- **Navigation:** [← Previous](../q17/README.md) • [All AI PYQs](../README.md) • [Next →](../q19/README.md)
