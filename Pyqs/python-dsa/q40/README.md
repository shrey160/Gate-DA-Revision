# Q40: Graph Basics (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Python & DSA (`python-dsa`) |
| **Module** | M7 — Graph Basics, BFS/DFS & Shortest Paths (Dijkstra/Bellman–Ford) |
| **Question ID** | `Q40` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Python_DSA_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 16 — Graph Counting Identities & Representations](../../../Flashcards/python-dsa/card-16/README.md) |

## Question

A finite undirected graph has total degree sum `14`. How many edges does it have?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `7`

By the **Handshaking Lemma**, every undirected edge contributes $1$ to the degree of each of its two endpoints, so:
$$\sum_{v \in V} \deg(v) = 2|E|$$

Substituting the total degree sum:
$$2|E| = 14 \implies |E| = \frac{14}{2} = 7$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** By the Handshaking Lemma, $\sum \deg(v) = 2E$ for any undirected graph—so the number of odd-degree vertices must always be **even**.
- **Concept Card:** [Card 16](../../../Flashcards/python-dsa/card-16/README.md)
- **Navigation:** [← Previous](../q39/README.md) • [All Python & DSA PYQs](../README.md) • [Next →](../q41/README.md)
