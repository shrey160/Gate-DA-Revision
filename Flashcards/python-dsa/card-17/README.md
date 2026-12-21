# Card 17: BFS, DFS Edge Classification & Topological Sort

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M6 — Graph Theory, BFS, DFS, Topo Sort & Shortest Paths |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 10 |
| **Related Checkpoint(s)** | [Checkpoint Q11](../checkpoints/README.md#checkpoint-q11) |
| **Cross-Subject Bridges** | Powers [AI Search — BFS/DFS/IDS](../../ai/card-02/README.md) & connects to [Card 09](../card-09/README.md) (FIFO queue) |

## Front Prompt
Contrast BFS and DFS properties, DFS edge types/timestamps, cycle detection, and Topological Sort.

## Core Card Content
- **BFS ($\Theta(n + e)$, FIFO queue):** Mark vertex **when enqueued**. Gives shortest paths in unweighted graphs; undirected non-tree edges join levels differing by $0$ or $1$; **bipartite iff no edge inside one level**.
- **DFS ($\Theta(n + e)$, stack/recursion):** Timestamps $d[v], f[v] \in 1..2n$. **Parenthesis Theorem:** intervals $[d, f]$ are either **disjoint** or **nested** (never partially overlapping).
- **DFS Edge $(u, v)$:**
  - $v$ **white** $\to$ **Tree**
  - $v$ **grey** $\to$ **Back** ($d[v] < d[u] < f[u] < f[v]$)
  - $v$ **black** & $d[u] < d[v]$ $\to$ **Forward**
  - $v$ **black** & $d[v] < d[u]$ $\to$ **Cross**
- **Topological Sort ($\Theta(n + e)$, exists iff DAG):** DFS in **decreasing finish time**, or **Kahn's** (repeatedly dequeue in-degree $0$; fewer than $n$ output $\implies$ cycle). Unique topo order iff DAG has a **Hamiltonian path**.

> **Exam Trap:** Undirected graphs have **only** Tree and Back edges. A directed graph has a cycle **iff** DFS finds a back edge.

## Deeper Explanation
- **Mark on enqueue, not on dequeue (BFS):** Marking only when dequeuing lets the same unvisited vertex be pushed into the queue multiple times by different neighbors, blowing up work and risking duplicate visits.
- **Why undirected DFS has no Forward or Cross edges:** If an edge $\{u, v\}$ connects two vertices discovered at different times, say $d[u] < d[v]$, then $v$ must be explored completely before $u$ finishes (otherwise the edge would have been traversed from $u$ directly to $v$ as a tree edge). Hence whenever DFS sees $\{u, v\}$ from $v$, $u$ is still **grey** — a Back edge!
- **Wait — what about self-loops?** In a directed graph, a self-loop $(u, u)$ meets `u` while `u` is grey, so it counts as a **Back edge** (a cycle of length 1).
- **Why decreasing finish time gives a valid topo order:** If there is an edge $u \to v$ in a DAG, there are no back edges, so $v$ finishes **strictly before** $u$ ($f[v] < f[u]$). Listing vertices in decreasing order of $f$ places $u$ before $v$ for every edge.

## Simple Worked Example
Trace BFS vs recursive DFS from `A` on undirected graph `A–B, A–C, B–D, C–D, C–E` (alphabetical neighbor order):
- **BFS (queue, mark on enqueue):**
  1. Enqueue `A` (mark). Dequeue `A` $\to$ enqueue `B, C`.
  2. Dequeue `B` $\to$ enqueue `D`.
  3. Dequeue `C` $\to$ `D` already marked, enqueue `E`.
  4. Dequeue `D`, then `E`.
  - **Dequeue order:** `A, B, C, D, E` (levels: `A:0; B,C:1; D,E:2`; notice edge `C–D` joins levels 1 and 2, differing by 1).
- **DFS (recursive, record on discovery):**
  - Enter `A` $\to$ `B` $\to$ `D` $\to$ `C` (`B` already visited) $\to$ `E` (`A, D` visited).
  - **Discovery order:** `A, B, D, C, E`.
  - Tree edges: `A–B, B–D, D–C, C–E` ($n - 1 = 4$); Back edges: `A–C` ($e - (n - 1) = 1$).

## Practice & Cross-Links
- **Checkpoints:** [Q11](../checkpoints/README.md#checkpoint-q11)
- **Related PYQs:** [Q41](../../../Pyqs/python-dsa/q41/README.md), [Q42](../../../Pyqs/python-dsa/q42/README.md), [Q43](../../../Pyqs/python-dsa/q43/README.md), [Q44](../../../Pyqs/python-dsa/q44/README.md)
- **Navigation:** [← Previous](../card-16/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-18/README.md)
