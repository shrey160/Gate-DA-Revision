# Q20: Minimax & Pruning (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part II — Minimax, Alpha–Beta Pruning ($\alpha \ge \beta$), Expectimax & Utility |
| **Question ID** | `Q20` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 09 — Alpha–Beta Pruning & Move Ordering](../../../Flashcards/ai/card-09/README.md) |

## Question
A MAX root has two MIN children with leaves `[3, 5]` and `[3, 9]`. Visit left to right, start with unbounded $\alpha, \beta$, and prune on $\alpha \ge \beta$ (including equality). How many terminal leaves are evaluated?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `3`

Trace left to right starting at MAX root with $(\alpha, \beta) = (-\infty, +\infty)$:
1. **MIN Child 1 (`[3, 5]`):**
   - Evaluates leaf **`3`**: $v = 3, \beta = 3$. ($-\infty < 3$, continue.)
   - Evaluates leaf **`5`**: $v = \min(3, 5) = 3$.
   - Returns `3` to root. Root updates $\alpha = \max(-\infty, 3) = 3$.
2. **MIN Child 2 (`[3, 9]`):** Inherits $(\alpha, \beta) = (3, +\infty)$.
   - Evaluates leaf **`3`**: $v = 3, \beta = \min(+\infty, 3) = 3$.
   - Check cutoff condition $\alpha \ge \beta$: $3 \ge 3$ is **TRUE**!
   - **Prune leaf `9`!** (Whether `9` were `9` or `-100`, Child 2 can return at most `3`, which cannot strictly beat the root's already-guaranteed `3`.)

Total terminal leaves evaluated: `3`, `5`, `3` → **`3` leaves**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always check whether a question specifies $\alpha \ge \beta$ (prune on equality—3 leaves here) vs. strict $\alpha > \beta$ (no prune on equality—4 leaves here).
- **Concept Card:** [Card 09 — Alpha–Beta Pruning & Move Ordering](../../../Flashcards/ai/card-09/README.md)
- **Navigation:** [← Previous](../q19/README.md) • [All AI PYQs](../README.md) • [Next →](../q21/README.md)
