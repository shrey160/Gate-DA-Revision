# Q48: Shortest Paths (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M7 — Graph Basics, BFS/DFS & Shortest Paths (Dijkstra/Bellman–Ford) |
| **Question ID** | `Q48` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 18 — Shortest Paths: Dijkstra, Bellman–Ford & Floyd–Warshall](../../../Flashcards/python-dsa/card-18/README.md) |

## Question

In a graph with nonnegative edge weights, vertex `Z` is unreachable from source `S`. With `dist[S] = 0` and all others initialized to $+\infty$, what is the correct final distance and path status for `Z`?

- **A.** Distance `0`; the empty path from `S` reaches `Z`.
- **B.** Distance $-\infty$; a negative cycle must exist.
- **C.** Distance $+\infty$; no `S`-to-`Z` path exists.
- **D.** Distance `1`; every vertex has an implicit edge from `S`.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C**

Because no edge leads from any vertex reachable from `S` into `Z` (or into `Z`'s component), `Z` is never relaxed during shortest-path computation. Therefore `dist[Z]` remains at its sentinel value **`+∞`**, indicating that no path exists from `S` to `Z`.

**Why other options are false:**
- **A (`0`):** Only the source vertex `S` itself has distance `0` (via the empty path from `S` to `S`).
- **B ($-\infty$):** Occurs only for vertices reachable via a **negative-weight cycle**; here all weights are nonnegative.
- **D (`1`):** Standard graphs have no implicit edges from `S`.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** In single-source shortest paths, `dist[v] = +∞` is the canonical signal that `v` is unreachable from source `S`.
- **Concept Card:** [Card 18](../../../Flashcards/python-dsa/card-18/README.md)
- **Navigation:** [← Previous](../q47/README.md) • [All Python & DSA PYQs](../README.md)
