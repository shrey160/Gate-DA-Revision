# Q08: UCS & Iterative Deepening (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part I — State Spaces, BFS, UCS, Iterative Deepening, Heuristics & A\* |
| **Question ID** | `Q08` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 01 — State-Space Search & Four Evaluation Criteria](../../../Flashcards/ai/card-01/README.md), [Card 02 — Master Comparison of Uninformed Search Algorithms](../../../Flashcards/ai/card-02/README.md) |

## Question
Which statements are correct?

- **A.** DFS with an explored set is complete for a finite reachable graph.
- **B.** Nonnegative edges alone guarantee UCS completeness on every infinite search tree.
- **C.** UCS can handle zero-cost edges in a finite graph with correct duplicate bookkeeping.
- **D.** Depth-limited cutoff need not mean no deeper solution exists.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

Evaluate each statement:
- **A (Correct):** With an explored/visited set, graph DFS avoids cycles and cannot revisit a state infinitely often; on a finite reachable state space, it must eventually inspect every reachable state (including any goal).
- **B (Incorrect):** On an infinite search tree, merely requiring $c(e) \ge 0$ allows an infinite zero-cost path (or paths whose costs converge to a finite sum below the optimal goal cost). UCS can get trapped forever exploring that branch. Completeness on infinite spaces requires a strictly positive lower bound $c(e) \ge \varepsilon > 0$.
- **C (Correct):** In a *finite* graph with proper duplicate bookkeeping (never re-expanding states with equal or worse $g$-cost), zero-cost edges/cycles cannot loop forever, so UCS remains complete and optimal.
- **D (Correct):** A `cutoff` return from DLS means only that no goal was found within depth limit $\ell$; a solution may still exist at depth $> \ell$ (unlike `failure`, which means the search space was exhausted).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** UCS completeness on **infinite** graphs requires $c(e) \ge \varepsilon > 0$, not merely $c(e) \ge 0$.
- **Concept Card:** [Card 02 — Master Comparison of Uninformed Search Algorithms](../../../Flashcards/ai/card-02/README.md)
- **Navigation:** [← Previous](../q07/README.md) • [All AI PYQs](../README.md) • [Next →](../q09/README.md)
