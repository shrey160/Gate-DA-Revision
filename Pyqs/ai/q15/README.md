# Q15: Minimax & Pruning (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part II — Minimax, Alpha–Beta Pruning ($\alpha \ge \beta$), Expectimax & Utility |
| **Question ID** | `Q15` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 08 — Zero-Sum Games & Minimax Algorithm](../../../Flashcards/ai/card-08/README.md) |

## Question
A MAX root has three MIN children with terminal leaf groups `[3, 5]`, `[2, 9]`, and `[4, 6]`. What is the minimax root value?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `4`

Evaluate bottom-up:
1. **MIN child 1:** $\min(3, 5) = 3$
2. **MIN child 2:** $\min(2, 9) = 2$
3. **MIN child 3:** $\min(4, 6) = 4$
4. **MAX root:** $\max(3, 2, 4) = 4$

Thus, the optimal minimax value at the root is **`4`** (achieved by choosing the third child).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Minimax alternates strictly from the leaves upward—MIN picks the minimum of each leaf group, then MAX picks the maximum of those child values.
- **Concept Card:** [Card 08 — Zero-Sum Games & Minimax Algorithm](../../../Flashcards/ai/card-08/README.md)
- **Navigation:** [← Previous](../q14/README.md) • [All AI PYQs](../README.md) • [Next →](../q16/README.md)
