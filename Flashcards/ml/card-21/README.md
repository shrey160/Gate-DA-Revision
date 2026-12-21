# Card 21: k-Means & k-Medoids Clustering

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M8 — Unsupervised Learning: k-Means, k-Medoids, Hierarchical & PCA |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 15 |
| **Related Checkpoint(s)** | [Checkpoint Q15](../checkpoints/README.md#checkpoint-q15) |
| **Cross-Subject Bridges** | Upstream: [DBMS — Card 16](../../dbms-warehousing/card-16/README.md) (Scaling before Euclidean distance!) • Compare with: [Card 22](../card-22/README.md) (Hierarchical Clustering) |

## Front Prompt
State the $k$-Means objective, Lloyd's two steps, its convergence guarantee, and how $k$-Medoids differs.

## Core Card Content
**Why it works:** $k$-Means partitions $n$ points into $k$ groups by minimizing total within-cluster squared Euclidean distance (**WCSS / inertia**). Since global optimization is NP-hard, Lloyd's algorithm alternates two greedy steps that strictly decrease (or preserve) WCSS until convergence.

$$\text{Objective (WCSS): } \min \sum_{j=1}^k \sum_{x \in C_j} \|x - \mu_j\|_2^2 \qquad \Big| \qquad \text{Step 1: Assign to nearest } \mu_j; \;\; \text{Step 2: } \mu_j = \operatorname{mean}(C_j)$$

- **Convergence:** Always converges in finitely many iterations, but only to a **local minimum** (highly sensitive to initial centroids — mitigated by **k-Means++** smart initialization or multiple random restarts).
- **Limitations of $k$-Means:** Assumes convex, roughly spherical, equal-variance clusters; sensitive to outliers (means get pulled); requires $k$ in advance (chosen via **Elbow method** or **Silhouette score** $s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))} \in [-1, 1]$).
- **$k$-Medoids (PAM):** Forces cluster centers to be **actual observed data points** (medoids) and minimizes sum of arbitrary dissimilarities (e.g., L1/Manhattan). Far more robust to outliers than $k$-Means, but slower ($O(k(n - k)^2)$ vs $O(t \cdot k \cdot n \cdot d)$).

> **Exam Trap:** WCSS **always** decreases as $k$ increases (reaching $0$ at $k = n$), so never pick $k$ simply by minimizing WCSS — look for the "elbow" or maximize Silhouette score!

## Deeper Explanation
- **Why both Lloyd steps monotonically non-increase WCSS:**
  - *Assignment step:* Reassigning $x_i$ to a closer centroid strictly decreases $\|x_i - \mu_{c_i}\|_2^2$ (holding centroids fixed).
  - *Update step:* For any nonempty cluster $C_j$, setting $\nabla_c \sum_{x \in C_j} \|x - c\|_2^2 = 0$ proves the **arithmetic mean** $\mu_j = \frac{1}{|C_j|}\sum_{x \in C_j} x$ is the unique global minimizer of squared Euclidean distance (holding assignments fixed).
  - Because there are only finitely many partitions of $n$ points into $k$ groups and WCSS never increases, Lloyd's algorithm must terminate!
- **Why $k$-Means uses the mean, not the median:** Mean minimizes **L2 squared** ($\sum \|x - c\|_2^2$); coordinatewise median minimizes **L1 Manhattan** ($\sum \|x - c\|_1$); a **medoid** minimizes any arbitrary distance matrix subject to the extra constraint $c \in \{x_1, \ldots, x_n\}$!
- **Silhouette score interpretation:** $a(i)$ = average distance from point $i$ to other points in its *own* cluster; $b(i)$ = minimum average distance from $i$ to any *other* cluster.
  - $s(i) \approx +1$: well-clustered ($a \ll b$).
  - $s(i) \approx 0$: sitting on the border between two clusters.
  - $s(i) < 0$: likely assigned to the wrong cluster!
- **Scaling sensitivity:** Because Euclidean distance treats all feature axes equally, unscaled features with huge ranges completely dominate cluster assignments.

## Simple Worked Example
1. **$k$-Means on $\{0, 2, 8, 10\}$ with initial centers $\mu_1 = 0,\; \mu_2 = 8$:**
   - Assign: $0, 2$ are closer to $0 \to C_1 = \{0, 2\}$; $8, 10$ are closer to $8 \to C_2 = \{8, 10\}$.
   - Update means: $\mu_1 = 1$, $\mu_2 = 9$.
   - Compute SSE (WCSS): $(0-1)^2 + (2-1)^2 + (8-9)^2 + (10-9)^2 = 1 + 1 + 1 + 1 = \mathbf{4}$.
2. **$k$-Medoids (L1) on a skewed cluster $\{0, 1, 10\}$:**
   - Candidate `0`: $|0-0| + |1-0| + |10-0| = 11$.
   - Candidate `1`: $|0-1| + |1-1| + |10-1| = \mathbf{10}$ *(optimal medoid!)*.
   - Candidate `10`: $|0-10| + |1-10| + |10-10| = 19$.
   Notice the medoid stays robustly at `1`, whereas the $k$-Means centroid gets pulled to $\frac{11}{3} \approx 3.67$ by the outlier `10`!

## Practice & Cross-Links
- **Checkpoints:** [Q15](../checkpoints/README.md#checkpoint-q15)
- **Related PYQs:** [Q50](../../../Pyqs/ml/q50/README.md), [Q51](../../../Pyqs/ml/q51/README.md), [Q52](../../../Pyqs/ml/q52/README.md), [Q53](../../../Pyqs/ml/q53/README.md)
- **Navigation:** [← Previous](../card-20/README.md) • [All ML Cards](../README.md) • [Next →](../card-22/README.md)
