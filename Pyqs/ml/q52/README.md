# Q52: k-Means & Medoids — Monotonicity, Nonconvexity & Scale (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part V — Unsupervised Learning: k-Means/Medoids, Hierarchical & PCA |
| **Question ID** | `Q52` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 21 — k-Means & k-Medoids Clustering](../../../Flashcards/ml/card-21/README.md) |

## Question

Which statements are correct? (Assume standard exact Lloyd steps and nonempty clusters.)

- **A.** Assignment and mean-update steps cannot increase k-means SSE.
- **B.** Every initialization gives the same global optimum.
- **C.** A medoid is chosen from the observed points.
- **D.** Changing feature scales can change the resulting clusters.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

- **A (true):** In Lloyd's algorithm, the **assignment step** reassigns each point to a closer (or equal-distance) centroid, so SSE cannot increase. The **mean-update step** replaces each cluster center with the cluster's arithmetic mean, which uniquely minimizes that cluster's SSE, so SSE again cannot increase. Because the number of partitions is finite, Lloyd's algorithm always terminates.
- **B (false):** The k-means objective is **nonconvex**, so Lloyd's algorithm only guarantees convergence to a **local** optimum—different initializations can produce very different clusterings and SSE values.
- **C (true):** By definition, a **medoid** must be an actual observed data point from the cluster (making k-medoids robust to outliers and usable with arbitrary dissimilarity metrics).
- **D (true):** Standard k-means uses Euclidean distance, so features with larger numerical ranges dominate distance calculations unless features are scaled/standardized first.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Lloyd's steps monotonically **non-increase** SSE and always converge, but only to a **local** minimum that depends on initialization and feature scaling.
- **Concept Card:** [Card 21](../../../Flashcards/ml/card-21/README.md)
- **Navigation:** [← Previous](../q51/README.md) • [All ML PYQs](../README.md) • [Next →](../q53/README.md)
