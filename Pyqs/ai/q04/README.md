# Q04: State Spaces & BFS (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part I — State Spaces, BFS, UCS, Iterative Deepening, Heuristics & A\* |
| **Question ID** | `Q04` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 02 — Master Comparison of Uninformed Search Algorithms](../../../Flashcards/ai/card-02/README.md) |

## Question
Directed adjacency lists are `S:[A,B], A:[C], B:[D], C:[G], D:[], G:[]`. BFS uses FIFO, listed successor order, marks on enqueue, and tests goal `G` on pop. Counting start and goal, how many valid pops occur before termination?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `6`

Trace the FIFO queue step by step (marking each node visited when enqueued):

| Pop # | Popped Node | Goal Test (`== G`?) | Newly Enqueued | Queue After Step |
| :---: | :---: | :---: | :--- | :--- |
| Init | — | — | `S` (marked) | `[S]` |
| 1 | `S` | No | `A`, `B` | `[A, B]` |
| 2 | `A` | No | `C` | `[B, C]` |
| 3 | `B` | No | `D` | `[C, D]` |
| 4 | `C` | No | `G` | `[D, G]` |
| 5 | `D` | No | *(none)* | `[G]` |
| 6 | `G` | **Yes — Terminate!** | — | `[]` |

Pop sequence: `S, A, B, C, D, G`. Counting start `S` and goal `G`, there are **6** valid pops (with no duplicates enqueued).

*(Note: If BFS had tested the goal on **generation/enqueue** instead of pop, it would have stopped when `C` generated `G`, after only 4 pops.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always check whether a problem specifies goal-testing on **pop** (6 pops here) vs. on **generation/enqueue** (4 pops here)—that difference is a classic off-by-level trap.
- **Concept Card:** [Card 02 — Master Comparison of Uninformed Search Algorithms](../../../Flashcards/ai/card-02/README.md)
- **Navigation:** [← Previous](../q03/README.md) • [All AI PYQs](../README.md) • [Next →](../q05/README.md)
