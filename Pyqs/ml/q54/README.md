# Q54: Hierarchical Clustering — Complete Linkage (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part V — Unsupervised Learning: k-Means/Medoids, Hierarchical & PCA |
| **Question ID** | `Q54` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 22 — Hierarchical Clustering & Linkage Criteria](../../../Flashcards/ml/card-22/README.md) |

## Question

$A = \{0, 2\}$ and $B = \{5, 9\}$ on a line. Using ordinary absolute distance, what is their **complete-linkage** distance?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `9`

Compute all $|A| \times |B| = 2 \times 2 = 4$ cross-cluster pairwise absolute distances:
- $|0 - 5| = 5$
- $|0 - 9| = 9$
- $|2 - 5| = 3$
- $|2 - 9| = 7$

**Complete linkage** (maximum / farthest-neighbor linkage) takes the **maximum** distance across all cross pairs:
$$d_{\text{complete}}(A, B) = \max_{a \in A,\, b \in B} |a - b| = \max(5, 9, 3, 7) = 9$$

*(For comparison: single linkage $= \min = 3$, average linkage $= \frac{5+9+3+7}{4} = 6$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** **Single** linkage = **min** cross distance; **Complete** linkage = **max** cross distance; **Average** linkage = **mean** of all $|A||B|$ cross distances.
- **Concept Card:** [Card 22](../../../Flashcards/ml/card-22/README.md)
- **Navigation:** [← Previous](../q53/README.md) • [All ML PYQs](../README.md) • [Next →](../q55/README.md)
