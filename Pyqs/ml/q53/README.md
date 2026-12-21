# Q53: k-Means & Medoids — SSE Center Minimizer (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part V — Unsupervised Learning: k-Means/Medoids, Hierarchical & PCA |
| **Question ID** | `Q53` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 21 — k-Means & k-Medoids Clustering](../../../Flashcards/ml/card-21/README.md) |

## Question

For a nonempty Euclidean cluster, which point minimizes the sum of squared Euclidean distances if the center may be any point?

- **A.** Arithmetic mean
- **B.** Any observed point
- **C.** Coordinatewise median in every case
- **D.** The farthest observed point

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A — Arithmetic mean**

Minimize $J(c) = \sum_{i=1}^{n} \|x_i - c\|_2^2$ over all $c \in \mathbb{R}^d$ by setting the gradient to zero:
$$\nabla_c J(c) = -2 \sum_{i=1}^{n} (x_i - c) = 0 \implies c = \frac{1}{n} \sum_{i=1}^{n} x_i$$

Since the Hessian is $2n I \succ 0$, the **arithmetic mean** (centroid) is the unique global minimizer.

Why the other options are false:
- **B (false):** An observed point is only a candidate for a **medoid** (and even then only one specific observed point minimizes the objective).
- **C (false):** The coordinatewise median minimizes the sum of **$L_1$ (Manhattan)** distances $\sum \|x_i - c\|_1$, not squared Euclidean distances.
- **D (false):** The farthest observed point would maximize, not minimize, the distance sum.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Squared Euclidean ($L_2^2$) $\to$ **arithmetic mean**; Manhattan ($L_1$) $\to$ **coordinatewise median**; arbitrary dissimilarity restricted to data points $\to$ **medoid**.
- **Concept Card:** [Card 21](../../../Flashcards/ml/card-21/README.md)
- **Navigation:** [← Previous](../q52/README.md) • [All ML PYQs](../README.md) • [Next →](../q54/README.md)
