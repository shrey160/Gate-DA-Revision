# Q22: k-Nearest Neighbors — Scaling, Ties & $K = n$ (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q22` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 07 — k-Nearest Neighbour (k-NN)](../../../Flashcards/ml/card-07/README.md) |

## Question

Which statements are correct for uniform kNN?

- **A.** Changing feature scales can change the prediction.
- **B.** Odd $K$ prevents every possible multiclass vote tie.
- **C.** $K = n$ predicts the training response mean in regression.
- **D.** Increasing $K$ always reduces test error.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C**

- **A (true):** Euclidean (and Manhattan) distance is dominated by large-scale features, so rescaling features changes which points are the $K$ nearest neighbors and can alter the prediction.
- **B (false):** Odd $K$ only prevents ties in **binary** classification (when there are no exact distance ties). With $3$ or more classes, odd $K = 3$ can still produce a `1–1–1` three-way tie.
- **C (true):** When $K = n$, every training point is included in the neighborhood, so uniform kNN regression outputs the global training mean $\bar{y} = \frac{1}{n}\sum_{i=1}^n y_i$ for every query point.
- **D (false):** Increasing $K$ reduces variance but **increases bias**. Beyond the optimal $K$, underfitting dominates and test error increases.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Odd $K$ prevents ties only for **2 classes** (not multiclass), and $K$ controls the bias–variance trade-off (small $K$: low bias/high variance; large $K$: high bias/low variance).
- **Concept Card:** [Card 07](../../../Flashcards/ml/card-07/README.md)
- **Navigation:** [← Previous](../q21/README.md) • [All ML PYQs](../README.md) • [Next →](../q23/README.md)
