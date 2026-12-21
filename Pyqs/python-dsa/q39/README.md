# Q39: Graph Basics (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M7 — Graph Basics, BFS/DFS & Shortest Paths (Dijkstra/Bellman–Ford) |
| **Question ID** | `Q39` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 16 — Graph Counting Identities & Representations](../../../Flashcards/python-dsa/card-16/README.md) |

## Question

What is the largest number of edges in a simple undirected graph with `6` vertices, no self-loops and no parallel edges?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `15`

The maximum number of edges occurs in the complete graph $K_6$, which connects every unordered pair of distinct vertices:
$$\binom{n}{2} = \frac{n(n - 1)}{2} = \frac{6 \times 5}{2} = 15$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Simple undirected max edges = $\frac{n(n-1)}{2}$; simple **directed** (no self-loops) max edges = $n(n-1)$.
- **Concept Card:** [Card 16](../../../Flashcards/python-dsa/card-16/README.md)
- **Navigation:** [← Previous](../q38/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q40/README.md)
