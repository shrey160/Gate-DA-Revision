# Q43: BFS and DFS (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M7 — Graph Basics, BFS/DFS & Shortest Paths (Dijkstra/Bellman–Ford) |
| **Question ID** | `Q43` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 17 — BFS, DFS Edge Classification & Topological Sort](../../../Flashcards/python-dsa/card-17/README.md) |

## Question

Use undirected edges `A–B`, `A–C`, `B–D`, `C–D`, `C–E`. Run recursive DFS from `A`, scanning neighbors alphabetically and recording each vertex on first entry. What is the discovery order?

- **A.** `A, B, C, D, E`
- **B.** `A, B, D, C, E`
- **C.** `A, C, E, B, D`
- **D.** `A, D, C, B, E`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** (`A, B, D, C, E`)

Adjacency lists (sorted alphabetically):
- `A`: `[B, C]`
- `B`: `[A, D]`
- `C`: `[A, D, E]`
- `D`: `[B, C]`
- `E`: `[C]`

Trace recursive DFS from `A`:
1. Enter **`A`** → first unvisited neighbor is `B`.
2. Enter **`B`** → `A` visited; first unvisited neighbor is `D`.
3. Enter **`D`** → `B` visited; first unvisited neighbor is `C`.
4. Enter **`C`** → `A`, `D` visited; first unvisited neighbor is `E`.
5. Enter **`E`** → `C` visited; backtrack to finish all calls.

Discovery order: **`A, B, D, C, E`**.

**Why other options are false:**
- **A (`A, B, C, D, E`):** That is the **BFS** level-order traversal (see Q42), not DFS.
- **C (`A, C, E, B, D`):** Visits `C` before `B`, violating alphabetical scanning.
- **D (`A, D, C, B, E`):** `D` is not directly adjacent to `A`.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Recursive DFS commits deeply along the first unvisited alphabetical neighbor before backtracking—always compare against BFS (Q42) on the same graph.
- **Concept Card:** [Card 17](../../../Flashcards/python-dsa/card-17/README.md)
- **Navigation:** [← Previous](../q42/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q44/README.md)
