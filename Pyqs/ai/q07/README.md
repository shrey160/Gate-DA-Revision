# Q07: UCS & Iterative Deepening (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part I — State Spaces, BFS, UCS, Iterative Deepening, Heuristics & A\* |
| **Question ID** | `Q07` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 3 |
| **Related Flashcard(s)** | [Card 02 — Master Comparison of Uninformed Search Algorithms](../../../Flashcards/ai/card-02/README.md) |

## Question
A full ternary tree has its only goal at the last DFS leaf at depth 3. Iterative deepening runs limits `0, 1, 2, 3`. Count all node visits, including cutoff nodes, repeated roots, and the goal. What is the total?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `58`

For a full ternary tree ($b = 3$), the number of nodes at depth $k$ is $3^k$. Because the only goal is at the **very last DFS leaf at depth 3**, every iteration $d \in \{0, 1, 2, 3\}$ visits every node from depth $0$ through depth $d$ inclusive:

| Depth Limit $d$ | Nodes Visited by Depth | Iteration Total |
| :---: | :--- | :---: |
| $d = 0$ | $3^0 = 1$ | $1$ |
| $d = 1$ | $1 + 3 = 4$ | $4$ |
| $d = 2$ | $1 + 3 + 9 = 13$ | $13$ |
| $d = 3$ | $1 + 3 + 9 + 27 = 40$ | $40$ |

Summing across all four iterations:

$$\text{Total Visits} = 1 + 4 + 13 + 40 = 58$$

*(Cross-check with the closed-form formula: $\sum_{i=0}^{3} (4 - i) \cdot 3^i = 4(1) + 3(3) + 2(9) + 1(27) = 4 + 9 + 18 + 27 = 58$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** In IDDFS, the deepest iteration dominates the count ($40/58 \approx 69\%$ here), which is why repeating upper levels only adds a constant-factor overhead asymptotically.
- **Concept Card:** [Card 02 — Master Comparison of Uninformed Search Algorithms](../../../Flashcards/ai/card-02/README.md)
- **Navigation:** [← Previous](../q06/README.md) • [All AI PYQs](../README.md) • [Next →](../q08/README.md)
