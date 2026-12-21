# Q05: UCS & Iterative Deepening (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part I — State Spaces, BFS, UCS, Iterative Deepening, Heuristics & A\* |
| **Question ID** | `Q05` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 02 — Master Comparison of Uninformed Search Algorithms](../../../Flashcards/ai/card-02/README.md) |

## Question
Directed edges: `S→A:2`, `S→B:1`, `B→A:0.5`, `A→G:2`, `B→G:10`. UCS relaxes better paths, skips stale entries, and stops at a valid goal pop. What solution cost does it return?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `3.5`

Trace Uniform Cost Search (min-priority queue ordered by $g(n)$):

| Step | Popped `(node, g)` | Valid? | Relaxations / Enqueues | Priority Queue After |
| :---: | :---: | :---: | :--- | :--- |
| Init | — | — | `S(0)` | `{S:0}` |
| 1 | `S(0)` | Yes | `A:2`, `B:1` | `{B:1, A:2}` |
| 2 | `B(1)` | Yes | `A: 1+0.5=1.5` (better than 2), `G: 1+10=11` | `{A:1.5, A:2 (stale), G:11}` |
| 3 | `A(1.5)` | Yes | `G: 1.5+2=3.5` (better than 11) | `{A:2 (stale), G:3.5, G:11 (stale)}` |
| 4 | `A(2)` | No (stale) | Skipped (already settled at `1.5`) | `{G:3.5, G:11 (stale)}` |
| 5 | `G(3.5)` | Yes (**Goal!**) | Terminate and return `3.5` | — |

The settled pop order is `S(0), B(1), A(1.5), G(3.5)`.

The optimal path is $S \to B \to A \to G$ with cost $1 + 0.5 + 2 = 3.5$ (cheaper than $S \to A \to G = 4$ and $S \to B \to G = 11$).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** UCS settles nodes strictly in non-decreasing $g$-cost order, so the **first valid goal pop** is guaranteed optimal (provided all edge costs are non-negative).
- **Concept Card:** [Card 02 — Master Comparison of Uninformed Search Algorithms](../../../Flashcards/ai/card-02/README.md)
- **Navigation:** [← Previous](../q04/README.md) • [All AI PYQs](../README.md) • [Next →](../q06/README.md)
