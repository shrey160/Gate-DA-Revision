# Q50: k-Means & Medoids — One Lloyd Step SSE (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part V — Unsupervised Learning: k-Means/Medoids, Hierarchical & PCA |
| **Question ID** | `Q50` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 21 — k-Means & k-Medoids Clustering](../../../Flashcards/ml/card-21/README.md) |

## Question

Data are $0, 2, 8, 10$. Initial k-means centers are $0$ and $8$. After nearest-center assignment, update each center to its cluster mean, then compute SSE for that partition. What is SSE?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `4`

1. **Assignment step** (assign each point to its nearest initial center, $0$ or $8$):
   - $0$: $|0 - 0| = 0 < |0 - 8| = 8 \implies$ Cluster 1
   - $2$: $|2 - 0| = 2 < |2 - 8| = 6 \implies$ Cluster 1
   - $8$: $|8 - 8| = 0 < |8 - 0| = 8 \implies$ Cluster 2
   - $10$: $|10 - 8| = 2 < |10 - 0| = 10 \implies$ Cluster 2
   So Cluster 1 $= \{0, 2\}$ and Cluster 2 $= \{8, 10\}$.
2. **Center-update step** (mean of each cluster):
   - $\mu_1 = \frac{0 + 2}{2} = 1$
   - $\mu_2 = \frac{8 + 10}{2} = 9$
3. **Compute SSE** (sum of squared deviations from the updated centers):
   $$\text{SSE} = (0 - 1)^2 + (2 - 1)^2 + (8 - 9)^2 + (10 - 9)^2 = 1 + 1 + 1 + 1 = 4$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Read the exact step requested—here you compute SSE **after** updating the centers to their new means ($\mu_1 = 1, \mu_2 = 9$), *not* using the initial centers ($0, 8$).
- **Concept Card:** [Card 21](../../../Flashcards/ml/card-21/README.md)
- **Navigation:** [← Previous](../q49/README.md) • [All ML PYQs](../README.md) • [Next →](../q51/README.md)
