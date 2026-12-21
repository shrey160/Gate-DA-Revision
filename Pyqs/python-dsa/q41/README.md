# Q41: Graph Basics (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M7 — Graph Basics, BFS/DFS & Shortest Paths (Dijkstra/Bellman–Ford) |
| **Question ID** | `Q41` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 16 — Graph Counting Identities & Representations](../../../Flashcards/python-dsa/card-16/README.md) |

## Question

For explicit graph representations with $V$ vertices and $E$ edges (ordinary adjacency lists), which statements hold?

- **A.** An adjacency matrix uses $\Theta(V^2)$ space.
- **B.** Adjacency lists including all vertices use $\Theta(V + E)$ space.
- **C.** Scanning neighbors from an adjacency matrix always makes full BFS $O(V + E)$, even for sparse graphs.
- **D.** For an undirected graph, the degree sum is $2E$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, D**

- **A:** An adjacency matrix stores a $V \times V$ grid of entries regardless of edge count, so space is $\Theta(V^2)$. ✅
- **B:** Adjacency lists store $V$ list headers plus $2E$ entries (undirected) or $E$ entries (directed), giving $\Theta(V + E)$ space. ✅
- **C:** Running BFS on an adjacency matrix must scan an entire row of length $V$ for each dequeued vertex, taking $\Theta(V^2)$ time even when the graph is sparse ($E = O(V)$). ❌
- **D:** By the Handshaking Lemma, $\sum_{v \in V} \deg(v) = 2E$ for every undirected graph. ✅

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** BFS/DFS runs in $\Theta(V + E)$ on **adjacency lists**, but $\Theta(V^2)$ on an **adjacency matrix** regardless of how few edges exist.
- **Concept Card:** [Card 16](../../../Flashcards/python-dsa/card-16/README.md)
- **Navigation:** [← Previous](../q40/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q42/README.md)
