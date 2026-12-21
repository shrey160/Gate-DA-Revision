# Q17: Minimax & Pruning (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part II — Minimax, Alpha–Beta Pruning ($\alpha \ge \beta$), Expectimax & Utility |
| **Question ID** | `Q17` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 09 — Alpha–Beta Pruning & Move Ordering](../../../Flashcards/ai/card-09/README.md) |

## Question
Which statements about standard full-depth alpha–beta pruning are correct?

- **A.** Its root value equals full minimax for the same terminal tree.
- **B.** Every cutoff return is the exact minimax value of that subtree.
- **C.** Move ordering can change the number of leaves examined.
- **D.** Its worst-case leaf work remains exponential in depth.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

Evaluate each statement:
- **A (Correct):** Alpha–beta only prunes branches that provably cannot affect the root choice, so the exact root minimax value is always preserved.
- **B (Incorrect):** A pruned subtree returns only a **bound** (e.g., an upper bound $\le \alpha$ at a MIN node, or a lower bound $\ge \beta$ at a MAX node), not necessarily the exact minimax value of that subtree.
- **C (Correct):** Move ordering strongly governs how many cutoffs occur. With optimal ordering, time drops from $O(b^d)$ to $O(b^{d/2})$ (effectively doubling searchable depth); with random ordering, it averages $O(b^{3d/4})$.
- **D (Correct):** Even in the worst case (reverse move ordering with zero cutoffs), alpha–beta visits all $O(b^d)$ leaves—and even with perfect ordering, $O(b^{d/2})$ is still exponential in depth $d$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Alpha–beta guarantees the exact minimax value at the **root**, NOT necessarily at pruned internal nodes (which only return valid bounds).
- **Concept Card:** [Card 09 — Alpha–Beta Pruning & Move Ordering](../../../Flashcards/ai/card-09/README.md)
- **Navigation:** [← Previous](../q16/README.md) • [All AI PYQs](../README.md) • [Next →](../q18/README.md)
