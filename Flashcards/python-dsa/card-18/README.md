# Card 18: Shortest Paths: Dijkstra, Bellman–Ford & Floyd–Warshall

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M6 — Graph Theory, BFS, DFS, Topo Sort & Shortest Paths |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 10 |
| **Related Checkpoint(s)** | [Checkpoint Q12](../checkpoints/README.md#checkpoint-q12) |
| **Cross-Subject Bridges** | Directly underpins [AI UCS & A* Search](../../ai/card-02/README.md) & uses [Card 13](../card-13/README.md) (Min-heap) |

## Front Prompt
Compare all shortest-path algorithms by weight constraints, complexity, and negative-cycle behavior.

## Core Card Content

| Algorithm | Problem / Weights | Time Complexity | Key Rule / Mechanics |
| :--- | :--- | :--- | :--- |
| **BFS** | SSSP, unweighted | $O(n + e)$ | Fewest edges |
| **DAG Relax** | SSSP, DAG (any $w$) | $O(n + e)$ | Relax edges in topological order |
| **Dijkstra** | SSSP, $w \ge 0$ | $O((n + e)\log n)$ | Greedy min-heap; $O(n^2)$ w/ array |
| **Bellman–Ford** | SSSP, any $w$ | $O(ne)$ | $n - 1$ passes; $n$-th detects neg cycle |
| **Floyd–Warshall** | APSP, any $w$ | $\Theta(n^3)$ ($\Theta(n^2)$ sp.) | DP: $k$ loop outermost; neg cycle iff $D_{ii} < 0$ |

> **Exam Trap:** Adding a positive constant to every edge does **not** fix Dijkstra for negative weights (it penalises paths with more edges). Shortest-path trees $\ne$ MSTs.

## Deeper Explanation
- **Why Dijkstra fails with negative edges (even without negative cycles):** Dijkstra permanently settles the unvisited vertex with the smallest tentative distance, assuming no future path through another unvisited vertex can reduce it. With edges `S→A: 2`, `S→B: 5`, `B→A: -4`, settle-once Dijkstra pops and locks `A = 2` before popping `B = 5`, missing the true shortest path `S→B→A = 1`!
- **Why Bellman–Ford does $n - 1$ passes:** Any simple shortest path contains at most $n - 1$ edges. After pass $i$, every vertex whose shortest path uses $\le i$ edges has its exact distance. If any edge can still relax on pass $n$, a **negative cycle reachable from source $S$** must exist. (A *disconnected* negative cycle stays at $+\infty$ and goes undetected!)
- **Floyd–Warshall DP transition:**
  $$D^{(k)}[i][j] = \min\!\big(D^{(k-1)}[i][j],\; D^{(k-1)}[i][k] + D^{(k-1)}[k][j]\big)$$
  The intermediate-vertex loop `k` **must** be outermost so that $D^{(k)}[i][j]$ considers all paths using intermediates from $\{1, \dots, k\}$.
- **Why adding $+c$ breaks shortest paths:** A 1-edge path increases by $c$, while a 3-edge path increases by $3c$. If original costs were `1-edge = 5` and `3-edge = 4` (3-edge wins), adding $c = 2$ flips them to `7` vs `10` (wrong path wins!).

## Simple Worked Example
Run Dijkstra from `s` on directed graph `s→a(2), s→b(6), a→b(3), a→c(7), b→c(1), c→d(2), b→d(5)`:

| Step | Popped (settled) | `d[s]` | `d[a]` | `d[b]` | `d[c]` | `d[d]` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Init | — | `0` | $\infty$ | $\infty$ | $\infty$ | $\infty$ |
| 1 | `s (0)` | **0** | `2` | `6` | $\infty$ | $\infty$ |
| 2 | `a (2)` | **0** | **2** | `min(6, 5)=5` | `9` | $\infty$ |
| 3 | `b (5)` | **0** | **2** | **5** | `min(9, 6)=6` | `10` |
| 4 | `c (6)` | **0** | **2** | **5** | **6** | `min(10, 8)=8` |
| 5 | `d (8)` | **0** | **2** | **5** | **6** | **8** |

Extraction order: `s, a, b, c, d`; shortest distance `d[d] = 8` (via `s→a→b→c→d`).

## Practice & Cross-Links
- **Checkpoints:** [Q12](../checkpoints/README.md#checkpoint-q12)
- **Related PYQs:** [Q44](../../../Pyqs/python-dsa/q44/README.md), [Q45](../../../Pyqs/python-dsa/q45/README.md), [Q46](../../../Pyqs/python-dsa/q46/README.md), [Q47](../../../Pyqs/python-dsa/q47/README.md), [Q48](../../../Pyqs/python-dsa/q48/README.md)
- **Navigation:** [← Previous](../card-17/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-19/README.md)
