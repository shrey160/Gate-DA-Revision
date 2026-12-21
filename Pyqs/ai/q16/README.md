# Q16: Minimax & Pruning (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part II — Minimax, Alpha–Beta Pruning ($\alpha \ge \beta$), Expectimax & Utility |
| **Question ID** | `Q16` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 09 — Alpha–Beta Pruning & Move Ordering](../../../Flashcards/ai/card-09/README.md) |

## Question
For the same MAX root and MIN leaf groups `[3, 5]`, `[2, 9]`, `[4, 6]` from [Q15](../q15/README.md), evaluate left to right with alpha–beta pruning (cutting off on $\alpha \ge \beta$). How many terminal leaves are evaluated?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `5`

Start at MAX root with $(\alpha, \beta) = (-\infty, +\infty)$:

| MIN Child | Leaves | Trace | Cutoff? | Root $\alpha$ After |
| :---: | :---: | :--- | :---: | :---: |
| Child 1 | `[3, 5]` | Reads `3` ($v=3, \beta=3$), then reads `5` ($v=3$). Returns `3`. | No | $\alpha = \max(-\infty, 3) = 3$ |
| Child 2 | `[2, 9]` | Starts with $(\alpha, \beta) = (3, +\infty)$. Reads `2` ($v=2, \beta=2$). Check $\alpha \ge \beta$: $3 \ge 2$! | **Yes — prune `9`!** | $\alpha = 3$ |
| Child 3 | `[4, 6]` | Starts with $(\alpha, \beta) = (3, +\infty)$. Reads `4` ($v=4, \beta=4$; $3 < 4$, no cut). Reads `6` ($v=4$). Returns `4`. | No | $\alpha = \max(3, 4) = 4$ |

Leaves evaluated: `3`, `5`, `2`, `4`, `6` → **`5` leaves total** (`9` is pruned). Root value is still `4`, matching [Q15](../q15/README.md).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A MIN child with $\beta \le \alpha$ can never improve the parent MAX node's guaranteed value $\alpha$, so its remaining siblings are safely pruned immediately.
- **Concept Card:** [Card 09 — Alpha–Beta Pruning & Move Ordering](../../../Flashcards/ai/card-09/README.md)
- **Navigation:** [← Previous](../q15/README.md) • [All AI PYQs](../README.md) • [Next →](../q17/README.md)
