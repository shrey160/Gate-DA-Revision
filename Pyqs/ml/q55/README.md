# Q55: Hierarchical Clustering — Average Linkage (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part V — Unsupervised Learning: k-Means/Medoids, Hierarchical & PCA |
| **Question ID** | `Q55` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 22 — Hierarchical Clustering & Linkage Criteria](../../../Flashcards/ml/card-22/README.md) |

## Question

For $A = \{0, 2\}$ and $B = \{5, 9\}$, what is the unweighted pairwise-average linkage under ordinary absolute distance?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `6`

Using the definition of unweighted pairwise-average linkage (UPGMA):
$$d_{\text{avg}}(A, B) = \frac{1}{|A| \cdot |B|} \sum_{a \in A} \sum_{b \in B} |a - b|$$

1. All $|A| \cdot |B| = 2 \times 2 = 4$ cross-cluster distances:
   - $|0 - 5| = 5$
   - $|0 - 9| = 9$
   - $|2 - 5| = 3$
   - $|2 - 9| = 7$
2. Average them:
   $$d_{\text{avg}}(A, B) = \frac{5 + 9 + 3 + 7}{4} = \frac{24}{4} = 6$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Average linkage averages over all $|A| \cdot |B|$ **cross-cluster** pairs only—do **not** include within-cluster pairs ($|0 - 2|$ or $|5 - 9|$).
- **Concept Card:** [Card 22](../../../Flashcards/ml/card-22/README.md)
- **Navigation:** [← Previous](../q54/README.md) • [All ML PYQs](../README.md) • [Next →](../q56/README.md)
