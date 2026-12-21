# Card 08: Zero-Sum Games & Minimax Algorithm

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M3 — Adversarial Search |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 6 |
| **Related Checkpoint(s)** | [Checkpoint Q6](../checkpoints/README.md#checkpoint-q6) |
| **Cross-Subject Bridges** | Upstream: [Python & DSA Deck](../../python-dsa/README.md) (DFS Recursion, Tree Traversals) |

## Front Prompt
How does **Minimax** compute the optimal strategy in a two-player deterministic zero-sum game, and what is its complexity?

## Core Card Content
**Why it works:** In a zero-sum game (like Chess or Tic-Tac-Toe), **MAX's gain is MIN's exact loss**. Minimax assumes the opponent plays perfectly: at every **MIN** node, the opponent picks the move minimizing MAX's score; at every **MAX** node, MAX picks the move maximizing the guaranteed minimum outcome.

$$\text{Minimax}(s) = \begin{cases} \text{Utility}(s) & \text{if terminal} \\ \max_a \text{Minimax}(\text{Result}(s, a)) & \text{if MAX's turn} \\ \min_a \text{Minimax}(\text{Result}(s, a)) & \text{if MIN's turn} \end{cases}$$

- **Properties (finite tree):**
  - **Complete:** Yes
  - **Optimal:** Yes (against an optimal opponent)
  - **Time:** $O(b^m)$
  - **Space:** $O(bm)$ (depth-first recursion!)
- **Suboptimal opponent note:** Against a weak/suboptimal opponent, Minimax is still guaranteed to achieve **at least** the Minimax value (often higher), though another strategy exploiting the opponent's mistakes could score even more.

> **Exam Trap:** Minimax is implemented as a **DFS traversal**, so its space complexity is **linear $O(bm)$**, **NOT** exponential $O(b^m)$!

## Deeper Explanation
1. **Bottom-up value propagation:** Although Minimax executes as a top-down recursive DFS, values flow **bottom-up** from terminal leaves to the root. The algorithm's depth $m$ counts plies (half-moves: one move by MAX = 1 ply, one reply by MIN = 1 ply).
2. **Space nuance:** $O(bm)$ holds if all actions at each node along the current recursion path are generated at once; if actions are generated one-at-a-time lazily, space is only $O(m)$.
3. **Why Minimax assumes rationality:** A leaf with value $+100$ hidden under a MIN node that also has a $-5$ sibling will **never** be reached if MIN plays rationally — MIN chooses $-5$, so the MIN node backs up $-5$ to MAX.
4. **Monotonic invariance:** In deterministic Minimax, applying *any* strictly increasing monotonic transformation $f$ to all terminal utilities preserves the optimal move, because $\arg\max$ and $\arg\min$ depend only on ordering, not numerical gaps! (Contrast with **Expectiminimax** in [Card 10](../card-10/README.md).)

## Simple Worked Example
Suppose root **MAX** has 3 **MIN** children $A, B, C$ with terminal utility groups:
- $A$: `[3, 5]` → $\min(3, 5) = 3$
- $B$: `[2, 9]` → $\min(2, 9) = 2$
- $C$: `[4, 6]` → $\min(4, 6) = 4$

Root **MAX** evaluates:
$$\text{Minimax}(\text{root}) = \max(3, 2, 4) = \mathbf{4}$$
So MAX selects branch **$C$**, guaranteeing at least a score of **4** against an optimal opponent (note that even though $B$ hides the largest leaf `9`, MIN would immediately force `2`!).

## Practice & Cross-Links
- **Checkpoints:** [Q6](../checkpoints/README.md#checkpoint-q6)
- **Related PYQs:** [Q15](../../../Pyqs/ai/q15/README.md), [Q17](../../../Pyqs/ai/q17/README.md), [Q18](../../../Pyqs/ai/q18/README.md)
- **Navigation:** [← Previous](../card-07/README.md) • [All AI Cards](../README.md) • [Next →](../card-09/README.md)
