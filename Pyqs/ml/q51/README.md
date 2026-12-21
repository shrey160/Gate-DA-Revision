# Q51: k-Means & Medoids — 1D Medoid $L_1$ Cost (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part V — Unsupervised Learning: k-Means/Medoids, Hierarchical & PCA |
| **Question ID** | `Q51` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 21 — k-Means & k-Medoids Clustering](../../../Flashcards/ml/card-21/README.md) |

## Question

For one cluster of points $0, 1, 10$, a medoid must be an observed point and minimizes the sum of ordinary absolute distances. What is the minimum total distance?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `10`

Evaluate the total $L_1$ distance $\sum_{x_i} |x_i - m|$ for each candidate observed point $m \in \{0, 1, 10\}$:

- **At $m = 0$:** $|0 - 0| + |1 - 0| + |10 - 0| = 0 + 1 + 10 = 11$
- **At $m = 1$:** $|0 - 1| + |1 - 1| + |10 - 1| = 1 + 0 + 9 = 10$
- **At $m = 10$:** $|0 - 10| + |1 - 10| + |10 - 10| = 10 + 9 + 0 = 19$

The optimal medoid is $m = 1$ (the median point), and the **minimum total distance** is `10`.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Read whether the question asks for the **medoid location** (`1`) or the **minimum total cost** (`10`).
- **Concept Card:** [Card 21](../../../Flashcards/ml/card-21/README.md)
- **Navigation:** [← Previous](../q50/README.md) • [All ML PYQs](../README.md) • [Next →](../q52/README.md)
