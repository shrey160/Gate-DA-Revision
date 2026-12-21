# Q56: Hierarchical Clustering — Dendrograms, Chaining & Splits (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part V — Unsupervised Learning: k-Means/Medoids, Hierarchical & PCA |
| **Question ID** | `Q56` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 22 — Hierarchical Clustering & Linkage Criteria](../../../Flashcards/ml/card-22/README.md) |

## Question

Which statements about hierarchical clustering are correct?

- **A.** Bottom-up agglomeration starts from singleton groups.
- **B.** Nearby left-to-right dendrogram leaves must be the closest original points.
- **C.** Single linkage can connect groups through a chain of close pairs.
- **D.** Top-down divisive clustering requires a rule for splitting groups.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

- **A (true):** **Agglomerative** (bottom-up) clustering initializes every data point as its own singleton cluster of size $1$ and iteratively merges the closest pair until one cluster remains.
- **B (false):** At any internal node of a dendrogram, the left and right child subtrees can be **swapped/rotated freely** without changing the clustering. Therefore, **horizontal left-to-right proximity of leaves does NOT measure similarity**—only the **height** of their lowest common ancestor (merge height) indicates dissimilarity.
- **C (true):** Because single linkage uses the **minimum** cross-cluster distance, it suffers from the **chaining effect**, merging distant clusters into elongated chains via a bridge of nearby intermediate points.
- **D (true):** **Divisive** (top-down) clustering starts with all points in one cluster and recursively partitions them, which requires specifying a splitting rule (e.g., bisecting k-means or maximizing between-group dissimilarity).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Never judge similarity in a dendrogram by **horizontal leaf spacing**—read only the **vertical merge height** of the lowest common ancestor.
- **Concept Card:** [Card 22](../../../Flashcards/ml/card-22/README.md)
- **Navigation:** [← Previous](../q55/README.md) • [All ML PYQs](../README.md) • [Next →](../q57/README.md)
