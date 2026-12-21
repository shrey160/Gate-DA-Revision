# Q42: Cross-Validation — Pooled Unequal-Fold MSE (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part III — Decision Trees, Bias–Variance Trade-off & Cross-Validation |
| **Question ID** | `Q42` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 17 — Cross-Validation: k-Fold, Stratified & LOOCV](../../../Flashcards/ml/card-17/README.md) |

## Question

Two disjoint validation folds have sizes $2$ and $3$, with MSEs $1$ and $4$ respectively. What is the pooled per-observation MSE?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `2.8`

To compute the **pooled per-observation MSE** across unequal-sized disjoint folds, weight each fold's MSE by its fold size:
$$\text{MSE}_{\text{pooled}} = \frac{\text{SSE}_1 + \text{SSE}_2}{n_1 + n_2} = \frac{n_1 \cdot \text{MSE}_1 + n_2 \cdot \text{MSE}_2}{n_1 + n_2}$$

1. Total squared error:
   - Fold 1: $2 \times 1 = 2$
   - Fold 2: $3 \times 4 = 12$
   - Sum: $2 + 12 = 14$
2. Total observations: $2 + 3 = 5$.
3. Pooled MSE:
   $$\text{MSE}_{\text{pooled}} = \frac{14}{5} = 2.8$$

*(Trap check: the unweighted average $\frac{1 + 4}{2} = 2.5$ is incorrect because the folds have different sizes.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Never take an unweighted average of fold MSEs when fold sizes differ; always pool via $\frac{\sum n_j \text{MSE}_j}{\sum n_j}$.
- **Concept Card:** [Card 17](../../../Flashcards/ml/card-17/README.md)
- **Navigation:** [← Previous](../q41/README.md) • [All ML PYQs](../README.md) • [Next →](../q43/README.md)
