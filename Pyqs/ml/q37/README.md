# Q37: Decision Trees — Greedy Splits, Pruning & Scaling (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part III — Decision Trees, Bias–Variance Trade-off & Cross-Validation |
| **Question ID** | `Q37` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 14 — Gain Ratio, Continuous Features & Regression Trees](../../../Flashcards/ml/card-14/README.md), [Card 15 — Overfitting in Decision Trees & Pruning](../../../Flashcards/ml/card-15/README.md) |

## Question

Which statements are correct about ordinary greedy axis-aligned trees?

- **A.** Regression-tree leaves can predict training response means.
- **B.** Greedy splitting guarantees the best tree of any fixed size.
- **C.** Validation can be used to choose pruning strength.
- **D.** Every numeric feature must be standardized to define a valid tree split.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C**

- **A (true):** Under squared-error loss, each leaf in a regression tree outputs the arithmetic mean of the training targets falling in that region (as shown in [Q36](../q36/README.md)).
- **B (false):** Top-down recursive binary splitting is **greedy and myopic**—it optimizes one split at a time without looking ahead, so it does **not** guarantee the globally optimal tree of a fixed size (finding the globally optimal tree is NP-hard).
- **C (true):** Validation (or cross-validation) is the standard way to select the cost-complexity pruning parameter $\alpha$ (balancing training error vs. tree size $\alpha |T|$).
- **D (false):** Axis-aligned threshold splits ($x_j \le t$) depend only on feature ordering, so decision trees are **invariant to strictly monotonic feature scaling** (standardization is unnecessary).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Decision trees are **scale-invariant** (no standardization needed) and **greedy** (locally optimal splits, not globally optimal trees).
- **Concept Card:** [Card 14](../../../Flashcards/ml/card-14/README.md), [Card 15](../../../Flashcards/ml/card-15/README.md)
- **Navigation:** [← Previous](../q36/README.md) • [All ML PYQs](../README.md) • [Next →](../q38/README.md)
