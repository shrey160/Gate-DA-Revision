# Q46: Shortest Paths (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M7 — Graph Basics, BFS/DFS & Shortest Paths (Dijkstra/Bellman–Ford) |
| **Question ID** | `Q46` |
| **Type** | `MCQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 18 — Shortest Paths: Dijkstra, Bellman–Ford & Floyd–Warshall](../../../Flashcards/python-dsa/card-18/README.md) |

## Question

A directed graph has edges `S→A: 2`, `S→B: 5`, `B→A: −4`. A standard settle-once Dijkstra implementation never changes a settled vertex. Which pair gives its settled distance for `A` and the TRUE shortest distance to `A`?

- **A.** `2` and `1`
- **B.** `1` and `1`
- **C.** `2` and `2`
- **D.** `5` and `−4`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A** (`2` and `1`)

Trace settle-once Dijkstra from `S`:
1. Initialize: `dist[S] = 0`, `dist[A] = ∞`, `dist[B] = ∞`.
2. Pop and settle `S` (`dist = 0`): relax outgoing edges → `dist[A] = 2`, `dist[B] = 5`.
3. Choose the minimum unsettled distance: **`A` (`2`)** < `B` (`5`).
   - Standard settle-once Dijkstra **permanently settles `dist[A] = 2`**!
4. Later, pop and settle `B` (`dist = 5`): the edge `B→A: −4` yields candidate path `S → B → A` with true cost:
   $$5 + (-4) = 1 < 2$$
   - Because `A` is already settled/closed, settle-once Dijkstra **ignores** this improvement.

Thus Dijkstra reports `2`, while the true shortest distance to `A` is **`1`**.

**Why other options are false:**
- **B (`1` and `1`):** Settle-once Dijkstra cannot go back and lower an already-settled vertex's distance.
- **C (`2` and `2`):** Misses the shorter path `S → B → A` of total weight `1`.
- **D (`5` and `−4`):** Confuses edge weight `B→A` and `dist[B]` with shortest distances to `A`.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Even a single negative edge **without** any negative cycle breaks settle-once Dijkstra's correctness guarantee—use Bellman–Ford instead.
- **Concept Card:** [Card 18](../../../Flashcards/python-dsa/card-18/README.md)
- **Navigation:** [← Previous](../q45/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q47/README.md)
