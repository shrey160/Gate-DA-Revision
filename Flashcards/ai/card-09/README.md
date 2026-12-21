# Card 09: Alpha–Beta Pruning & Move Ordering

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M3 — Adversarial Search |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 7 |
| **Related Checkpoint(s)** | [Checkpoint Q7](../checkpoints/README.md#checkpoint-q7), [Checkpoint Q8](../checkpoints/README.md#checkpoint-q8) |
| **Cross-Subject Bridges** | Upstream: [Python & DSA Deck](../../python-dsa/README.md) (DFS Recursion, Branch-and-Bound) |

## Front Prompt
Define **$\alpha$** and **$\beta$**, state the exact pruning condition, and explain how **move ordering** affects time complexity.

## Core Card Content
**Why it works:** Alpha–Beta pruning computes the **exact same Minimax value** while skipping branches that cannot possibly affect the final decision! If MIN already found a reply giving MAX a score of $2$, and MAX already has another branch guaranteeing at least $3$, MAX will never choose MIN's branch — so checking MIN's remaining moves is pointless!

- **$\alpha$** = best (highest) value **MAX** can guarantee so far (init $-\infty$)
- **$\beta$** = best (lowest) value **MIN** can guarantee so far (init $+\infty$)
- **Prune remaining children whenever $\alpha \ge \beta$** (at a MIN node: **$\beta$-cutoff / $\alpha$-prune**; at a MAX node: **$\alpha$-cutoff / $\beta$-prune**).
- **Update rules:**
  - At **MAX** node: $v = \max(v, \text{child})$; if $v \ge \beta$ return $v$; else $\alpha = \max(\alpha, v)$.
  - At **MIN** node: $v = \min(v, \text{child})$; if $v \le \alpha$ return $v$; else $\beta = \min(\beta, v)$.
- **Move Ordering impact:**
  - **Worst ordering:** Zero pruning → **$O(b^m)$** (same as plain Minimax).
  - **Optimal ordering** (best moves examined first): **$O(b^{m/2})$** — reduces effective branching factor from $b$ to $\sqrt{b}$, **doubling searchable depth** in the same time!
  - **Random ordering:** Roughly **$O(b^{3m/4})$**.

> **Exam Trap:** Notice the inequality is **$\alpha \ge \beta$** (not strictly $>$) — if $\alpha = \beta$, the branch can at best tie an already-guaranteed option, so pruning is completely safe! Also: Alpha–Beta **never** changes the root's Minimax value.

## Deeper Explanation
1. **Pruned subtrees return BOUNDS, not exact values:** When a MIN node prunes after seeing `2` because $\alpha = 3 \ge \beta = 2$, it returns `2`, which is only an **upper bound** on that MIN node's true Minimax value (its remaining leaves might contain `1` or `0`). The root's final value is still exact because MAX ignores that branch either way!
2. **Equality cutoff ($\alpha = \beta$):** Suppose MAX already has a move guaranteeing `3` ($\alpha = 3$). Under a second MIN child, the first leaf is `3` ($\beta = 3$). Remaining leaves can only keep the MIN node at `3` or make it *worse* ($< 3$). Either way, MAX gains nothing by switching away from the first move — pruning on `3 >= 3` is valid (see [Q20](../../../Pyqs/ai/q20/README.md)).
3. **Why $\alpha$ and $\beta$ pass DOWN, never UP:** When returning from a child to its parent, the parent updates its own $v$ and its own $\alpha$ (if MAX) or $\beta$ (if MIN). Never overwrite a sibling's ancestor bounds outside the current DFS stack frame.
4. **Move-ordering intuition:** To maximize pruning, try MAX's **strongest** moves first (raising $\alpha$ early) and MIN's **strongest** replies first (lowering $\beta$ early). In practice, iterative deepening + transposition tables + killer-move heuristics approximate optimal ordering.

## Simple Worked Example
Root **MAX** has three **MIN** children with leaf groups `[3, 5]`, `[2, 9]`, and `[4, 6]`, evaluated left-to-right with pruning on $\alpha \ge \beta$ (initial $\alpha = -\infty, \beta = +\infty$):

1. **Group 1 (MIN):** Reads `3` ($\beta = 3$), reads `5` ($\beta = 3$). Returns **`3`**.
   - Root **MAX** sets $\alpha = \max(-\infty, 3) = 3$.
2. **Group 2 (MIN):** Inherits $(\alpha = 3, \beta = +\infty)$. Reads `2` → sets $\beta = 2$.
   - Check: $\alpha \ge \beta \iff 3 \ge 2$ (**TRUE!**) → **PRUNE leaf `9`!** Returns bound `2`.
   - Root **MAX** keeps $\alpha = \max(3, 2) = 3$.
3. **Group 3 (MIN):** Inherits $(\alpha = 3, \beta = +\infty)$. Reads `4` ($\beta = 4$, since $3 < 4$ no cutoff), reads `6` ($\beta = 4$). Returns **`4`**.
   - Root **MAX** updates $\alpha = \max(3, 4) = \mathbf{4}$.

**Result:** Root Minimax value = **`4`**, **5 of 6 leaves evaluated** (only `9` pruned).

## Practice & Cross-Links
- **Checkpoints:** [Q7](../checkpoints/README.md#checkpoint-q7), [Q8](../checkpoints/README.md#checkpoint-q8)
- **Related PYQs:** [Q16](../../../Pyqs/ai/q16/README.md), [Q17](../../../Pyqs/ai/q17/README.md), [Q20](../../../Pyqs/ai/q20/README.md)
- **Navigation:** [← Previous](../card-08/README.md) • [All AI Cards](../README.md) • [Next →](../card-10/README.md)
