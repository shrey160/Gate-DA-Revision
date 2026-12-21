# Q42: BFS and DFS (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M7 — Graph Basics, BFS/DFS & Shortest Paths (Dijkstra/Bellman–Ford) |
| **Question ID** | `Q42` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 17 — BFS, DFS Edge Classification & Topological Sort](../../../Flashcards/python-dsa/card-17/README.md) |

## Question

Use undirected edges `A–B`, `A–C`, `B–D`, `C–D`, `C–E`. Run queue-based BFS from `A`, scanning neighbors alphabetically and marking when enqueued. What is the dequeue order?

- **A.** `A, B, D, C, E`
- **B.** `A, C, E, D, B`
- **C.** `A, B, C, D, E`
- **D.** `A, D, B, C, E`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C** (`A, B, C, D, E`)

Adjacency lists (sorted alphabetically):
- `A`: `[B, C]`
- `B`: `[A, D]`
- `C`: `[A, D, E]`
- `D`: `[B, C]`
- `E`: `[C]`

Trace queue-based BFS starting from `A`:

| Step | Dequeued | Unvisited Neighbors Enqueued | Queue (front $\to$ rear) |
| :---: | :-: | :--- | :--- |
| Init | — | Mark & enqueue `A` | `[A]` |
| 1 | `A` | Mark & enqueue `B`, `C` | `[B, C]` |
| 2 | `B` | Mark & enqueue `D` (`A` visited) | `[C, D]` |
| 3 | `C` | Mark & enqueue `E` (`A`, `D` already marked) | `[D, E]` |
| 4 | `D` | None (`B`, `C` visited) | `[E]` |
| 5 | `E` | None (`C` visited) | `[]` |

Dequeue order: **`A, B, C, D, E`**.

**Why other options are false:**
- **A (`A, B, D, C, E`):** That is the **DFS** discovery order (see Q43), not BFS.
- **B (`A, C, E, D, B`):** Visits `C` before `B` (violates alphabetical neighbor order).
- **D (`A, D, B, C, E`):** `D` is at distance 2 and cannot be dequeued before distance-1 vertices `B` and `C`.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always mark vertices visited **when enqueued** (not when dequeued) in BFS to avoid duplicate queue entries.
- **Concept Card:** [Card 17](../../../Flashcards/python-dsa/card-17/README.md)
- **Navigation:** [← Previous](../q41/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q43/README.md)
