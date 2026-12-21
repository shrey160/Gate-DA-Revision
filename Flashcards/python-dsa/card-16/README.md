# Card 16: Graph Counting Identities & Representations

| Field | Value |
| :--- | :--- |
| **Subject** | Python, Data Structures & Algorithms (`python-dsa`) |
| **Roadmap Stage** | Stage 4 (DSA) — Section 4 |
| **Module** | M6 — Graph Theory, BFS, DFS, Topo Sort & Shortest Paths |
| **Source** | `GATE_DA_Python_DSA_Flashcards.pdf`, Page 9 |
| **Related Checkpoint(s)** | [Checkpoint Q11](../checkpoints/README.md#checkpoint-q11) |
| **Cross-Subject Bridges** | Connects to [Card 17](../card-17/README.md) (BFS/DFS traversal costs) & [Maths Card 13](../../maths/card-13/README.md) (Adjacency matrix powers / eigenvalues) |

## Front Prompt
State the handshake lemma, tree/forest/connectivity bounds, and Adjacency Matrix vs List tradeoffs.

## Core Card Content
- **Handshake Lemma:** $\sum_{v} \deg(v) = 2e$ (always an **even** number of odd-degree vertices).
- **Tree:** $e = n - 1$ $|$ **Forest ($k$ trees):** $e = n - k$.
- **Simple graphs:**
  - Max undirected edges: $\binom{n}{2} = \frac{n(n-1)}{2}$
  - Max directed edges: $n(n - 1)$
  - Guaranteed connected if $e > \binom{n-1}{2}$
  - **Cayley's formula:** $K_n$ has $n^{n-2}$ labelled spanning trees.
- **Adjacency Matrix:** $\Theta(n^2)$ space, $O(1)$ edge lookup, $\Theta(n^2)$ BFS/DFS. $(A^k)_{ij} =$ walks of length $k$; $\text{trace}(A^3)/6 =$ number of triangles.
- **Adjacency List:** $\Theta(n + e)$ space, $O(\deg u)$ edge lookup, $\Theta(n + e)$ BFS/DFS — best for sparse graphs.

> **Exam Trap:** For a tree, **any two** of `{connected, acyclic, e = n - 1}` imply the third.

## Deeper Explanation
- **Why $e > \binom{n-1}{2}$ guarantees connectivity:** To disconnect a simple undirected graph on $n$ vertices with as many edges as possible, isolate $1$ vertex and pack all remaining $n - 1$ vertices into a complete graph $K_{n-1}$, which holds $\binom{n-1}{2}$ edges. Adding even **one** more edge must connect the isolated vertex to $K_{n-1}$, forcing connectivity!
- **Why $\text{trace}(A^3)/6$ counts triangles:** $(A^3)_{ii}$ counts closed walks of length $3$ starting and ending at $i$. In a simple graph (no self-loops), every length-3 closed walk forms a triangle. Each triangle has $3$ starting vertices and $2$ traversal directions (clockwise / counter-clockwise), so each triangle is counted $3 \times 2 = 6$ times.
- **Adjacency matrix on sparse graphs:** Even if $e = O(n)$, scanning all neighbors of every vertex checks an entire row of length $n$ for each of the $n$ vertices $\implies \Theta(n^2)$ time for BFS/DFS!

## Simple Worked Example
For a simple undirected graph with $n = 6$ vertices:
1. Maximum edges ($K_6$): $\binom{6}{2} = 15$.
2. Minimum edges to guarantee connectivity: $\binom{5}{2} + 1 = 10 + 1 = 11$.
3. Labelled spanning trees of $K_6$: $6^{6-2} = 6^4 = 1296$.
4. If a graph has degree sum $14$: by Handshaking Lemma, $e = 14 / 2 = 7$.

## Practice & Cross-Links
- **Checkpoints:** [Q11](../checkpoints/README.md#checkpoint-q11)
- **Related PYQs:** [Q39](../../../Pyqs/python-dsa/q39/README.md), [Q40](../../../Pyqs/python-dsa/q40/README.md), [Q41](../../../Pyqs/python-dsa/q41/README.md)
- **Navigation:** [← Previous](../card-15/README.md) • [All Python & DSA Cards](../README.md) • [Next →](../card-17/README.md)
