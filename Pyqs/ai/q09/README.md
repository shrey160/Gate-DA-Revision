# Q09: Heuristics & A\* (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part I — State Spaces, BFS, UCS, Iterative Deepening, Heuristics & A\* |
| **Question ID** | `Q09` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 06 — Heuristic Dominance, Relaxed Problems & Combining Heuristics](../../../Flashcards/ai/card-06/README.md) |

## Question
In a 4-neighbour grid with unit costs and no diagonal moves, what is the Manhattan distance from $(1, 2)$ to $(4, 6)$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `7`

The Manhattan ($L_1$) distance between points $(x_1, y_1)$ and $(x_2, y_2)$ is:

$$h_{\text{Manhattan}} = |x_2 - x_1| + |y_2 - y_1| = |4 - 1| + |6 - 2| = 3 + 4 = 7$$

On a 4-neighbour unit-cost grid with no diagonal moves, this is both admissible and consistent (and exact when there are no obstacles).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Manhattan distance is exact for obstacle-free 4-neighbour grids, making it an admissible and consistent lower bound when obstacles are added.
- **Concept Card:** [Card 06 — Heuristic Dominance, Relaxed Problems & Combining Heuristics](../../../Flashcards/ai/card-06/README.md)
- **Navigation:** [← Previous](../q08/README.md) • [All AI PYQs](../README.md) • [Next →](../q10/README.md)
