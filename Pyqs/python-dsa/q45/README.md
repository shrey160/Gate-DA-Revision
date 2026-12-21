# Q45: Shortest Paths (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M7 — Graph Basics, BFS/DFS & Shortest Paths (Dijkstra/Bellman–Ford) |
| **Question ID** | `Q45` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 18 — Shortest Paths: Dijkstra, Bellman–Ford & Floyd–Warshall](../../../Flashcards/python-dsa/card-18/README.md) |

## Question

A directed graph has weighted edges: `S→A: 4`, `S→B: 1`, `B→A: 2`, `A→T: 1`, `B→T: 7`. What is the shortest-path distance from `S` to `T`?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `4`

All edge weights are nonnegative, so Dijkstra's algorithm finds the exact shortest-path distances:

1. Initialize: `dist[S] = 0`, `dist[A] = dist[B] = dist[T] = ∞`.
2. Pop `S` (`dist = 0`): relax `S→A` (`dist[A] = 4`), `S→B` (`dist[B] = 1`).
3. Pop `B` (`dist = 1`): relax `B→A` (`1 + 2 = 3 < 4` $\implies$ `dist[A] = 3`), `B→T` (`1 + 7 = 8 < ∞` $\implies$ `dist[T] = 8`).
4. Pop `A` (`dist = 3`): relax `A→T` (`3 + 1 = 4 < 8` $\implies$ `dist[T] = 4`).
5. Pop `T` (`dist = 4`): done.

Compare all candidate `S→T` paths:
- `S → A → T`: $4 + 1 = 5$
- `S → B → T`: $1 + 7 = 8$
- `S → B → A → T`: $1 + 2 + 1 = \mathbf{4}$

Shortest-path distance from `S` to `T` is **`4`**.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A path with *more* hops (`S→B→A→T`) can still have strictly *lower* total weight than direct shortcuts—never stop relaxing when a vertex is first reached.
- **Concept Card:** [Card 18](../../../Flashcards/python-dsa/card-18/README.md)
- **Navigation:** [← Previous](../q44/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q46/README.md)
