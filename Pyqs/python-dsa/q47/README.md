# Q47: Shortest Paths (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M7 — Graph Basics, BFS/DFS & Shortest Paths (Dijkstra/Bellman–Ford) |
| **Question ID** | `Q47` |
| **Type** | `MSQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 12 |
| **Related Flashcard(s)** | [Card 18 — Shortest Paths: Dijkstra, Bellman–Ford & Floyd–Warshall](../../../Flashcards/python-dsa/card-18/README.md) |

## Question

Which statements about shortest-path methods are correct?

- **A.** Standard Bellman–Ford from a source can detect a negative cycle reachable from that source by checking for a further relaxation after $V - 1$ full passes.
- **B.** A negative cycle disconnected from the source may go undetected by that single-source Bellman–Ford run.
- **C.** Dijkstra's settle-once correctness guarantee holds for all graphs with negative edges if they have no negative cycle.
- **D.** BFS gives shortest paths in number of edges on an unweighted graph.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, D**

- **A:** After $V - 1$ full relaxation passes, all simple shortest paths (which have at most $V - 1$ edges) have converged. Any further relaxation on the $V$-th pass proves a negative-weight cycle is reachable from the source. ✅
- **B:** Vertices in a component disconnected from the source remain at `dist = +∞`, so no edge inside that component ever satisfies `dist[u] + w < dist[v]`. Thus single-source Bellman–Ford may not detect an unreachable negative cycle. ✅
- **C:** False! As shown by the counterexample in [Q46](../q46/README.md) (`S→A: 2`, `S→B: 5`, `B→A: −4`), settle-once Dijkstra fails on negative edges even when there are **no** cycles at all. ❌
- **D:** BFS explores vertices in nondecreasing order of hop count (level by level), guaranteeing shortest paths measured in edge count on unweighted graphs. ✅

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Bellman–Ford's $V$-th pass detects only **reachable** negative cycles; Dijkstra requires **all** edge weights to be nonnegative ($w \ge 0$).
- **Concept Card:** [Card 18](../../../Flashcards/python-dsa/card-18/README.md)
- **Navigation:** [← Previous](../q46/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q48/README.md)
