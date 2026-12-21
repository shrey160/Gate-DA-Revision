# Card 22: Hierarchical Clustering & Linkage Criteria

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M8 — Unsupervised Learning: k-Means, k-Medoids, Hierarchical & PCA |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 16 |
| **Related Checkpoint(s)** | [Checkpoint Q15](../checkpoints/README.md#checkpoint-q15) |
| **Cross-Subject Bridges** | Upstream: [Python/DSA — Card 18](../../python-dsa/card-18/README.md) (Shortest Paths; contrast with MST / Kruskal's for Single-Linkage) • Compare with: [Card 21](../card-21/README.md) ($k$-Means) |

## Front Prompt
Contrast Agglomerative vs Divisive clustering and compare Single, Complete, Average, and Ward linkage.

## Core Card Content
**Why it works:** Unlike $k$-Means, hierarchical clustering does not require fixing $k$ upfront: it builds a nested tree (**dendrogram**) of all clusterings from $n$ singletons to 1 cluster, and you cut horizontally at any height to obtain $k$ clusters.

- **Agglomerative (Bottom-Up):** Starts with $n$ singletons; greedily merges the two closest clusters at each step ($n - 1$ merges; standard cost $O(n^3)$, or $O(n^2 \log n)$ with heaps). **Divisive (Top-Down):** Starts with 1 cluster and splits recursively (requires a splitting rule).
- **Single-Linkage (MIN):** $d(A, B) = \min d(a, b)$. Can discover non-convex/elongated shapes, equivalent to building a **Minimum Spanning Tree (Kruskal's)**, but suffers from the **chaining effect** (noise bridges merge distinct clusters).
- **Complete-Linkage (MAX):** $d(A, B) = \max d(a, b)$. Produces tight, compact spherical clusters and resists chaining, but is sensitive to outliers and can break large clusters.
- **Average-Linkage (UPGMA) & Ward's:** Average takes mean pairwise distance (compromise); Ward's merges the pair giving the **smallest increase in total within-cluster variance (WCSS)**.

> **Exam Trap:** Hierarchical merges are **greedy and irreversible** (once merged, points cannot be reassigned later). Under Single/Complete/Average/Ward, dendrogram merge heights are monotonic (non-decreasing).

## Deeper Explanation
- **Reading a dendrogram correctly (classic GATE MSQ trap!):**
  - **Vertical height** of a merge indicates cluster dissimilarity—cutting horizontally at height $h$ partitions data into $k$ clusters (count the vertical lines crossed!).
  - **Horizontal left-to-right leaf order** does **NOT** reliably measure proximity! Subtree branches at any merge node can be freely swapped/rotated (like a mobile hanging from the ceiling) without changing the clustering.
- **Single-linkage = Kruskal's MST:** If you sort all pairwise edges ascending and stop after adding the first $n - k$ edges of Kruskal's MST, the resulting $k$ connected components are **identical** to cutting the single-linkage dendrogram into $k$ clusters.
- **Exact Ward's merge cost formula:** Merging clusters $A$ and $B$ increases total SSE by:
  $$\Delta \mathrm{SSE}(A, B) = \frac{|A|\,|B|}{|A| + |B|} \|\mu_A - \mu_B\|_2^2$$
  Notice it penalizes merging *large* clusters compared to equally separated *small* clusters, naturally creating balanced spherical groups!
- **Why Centroid/Median linkage can invert:** Unlike Single, Complete, Average, and Ward, *centroid* linkage can produce **inversions** (a merge at a lower height than one of its children's merges).

## Simple Worked Example
Given two 1D clusters $A = \{0, 2\}$ and $B = \{5, 9\}$ under absolute distance $d(a, b) = |a - b|$:
- **All $|A|\cdot|B| = 4$ cross-pair distances:**
  $$|0 - 5| = 5, \qquad |0 - 9| = 9, \qquad |2 - 5| = 3, \qquad |2 - 9| = 7$$
- **Linkage distances:**
  - **Single-linkage (MIN):** $\min(5, 9, 3, 7) = \mathbf{3}$
  - **Complete-linkage (MAX):** $\max(5, 9, 3, 7) = \mathbf{9}$
  - **Average-linkage (UPGMA):** $\frac{5 + 9 + 3 + 7}{4} = \frac{24}{4} = \mathbf{6}$
  - **Ward's $\Delta \mathrm{SSE}$:** Cluster means $\mu_A = 1,\; \mu_B = 7$, so
    $$\Delta \mathrm{SSE} = \frac{2 \times 2}{2 + 2}(1 - 7)^2 = 1 \times 36 = \mathbf{36}$$
    *(Verify: $\mathrm{SSE}(A) = 2,\; \mathrm{SSE}(B) = 8,\; \mathrm{SSE}(A \cup B) = 46 \implies 46 - 10 = 36$!)*

## Practice & Cross-Links
- **Checkpoints:** [Q15](../checkpoints/README.md#checkpoint-q15)
- **Related PYQs:** [Q54](../../../Pyqs/ml/q54/README.md), [Q55](../../../Pyqs/ml/q55/README.md), [Q56](../../../Pyqs/ml/q56/README.md)
- **Navigation:** [← Previous](../card-21/README.md) • [All ML Cards](../README.md) • [Next →](../card-23/README.md)
