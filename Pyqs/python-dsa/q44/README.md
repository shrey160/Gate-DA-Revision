# Q44: BFS and DFS (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M7 — Graph Basics, BFS/DFS & Shortest Paths (Dijkstra/Bellman–Ford) |
| **Question ID** | `Q44` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 17 — BFS, DFS Edge Classification & Topological Sort](../../../Flashcards/python-dsa/card-17/README.md) |

## Question

For the unweighted undirected graph with edges `A–B`, `A–C`, `B–D`, `C–D`, `C–E`, what is the shortest-path distance from `A` to `E`, measured in edges?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2`

Compute BFS levels starting from source `A`:
- **Level 0:** `A`
- **Level 1:** `B`, `C` (direct neighbors of `A`)
- **Level 2:** `D`, `E` (neighbors of Level 1 not yet visited)

There is no direct edge `A–E`, and the shortest path `A – C – E` uses exactly **`2`** edges.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** In any unweighted graph, BFS discovers vertices in nondecreasing order of hop-count distance from the source.
- **Concept Card:** [Card 17](../../../Flashcards/python-dsa/card-17/README.md)
- **Navigation:** [← Previous](../q43/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q45/README.md)
