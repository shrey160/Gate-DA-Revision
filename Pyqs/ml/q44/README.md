# Q44: Cross-Validation — Leakage & Dependence Prevention (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part III — Decision Trees, Bias–Variance Trade-off & Cross-Validation |
| **Question ID** | `Q44` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 9 |
| **Related Flashcard(s)** | [Card 17 — Cross-Validation: k-Fold, Stratified & LOOCV](../../../Flashcards/ml/card-17/README.md) |

## Question

Which procedures avoid the stated leakage or dependence problem?

- **A.** Fit the scaler separately within each training fold.
- **B.** Fit PCA on all inputs before cross-validation because it ignores labels.
- **C.** Keep records of the same person together when evaluating on unseen people.
- **D.** Use past-to-future evaluation for a future-prediction task.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

- **A (true):** Fitting mean/std (or min/max) scalers strictly on each training fold and only *transforming* the validation fold prevents distribution leakage from validation into training.
- **B (false):** Even though PCA is unsupervised (ignores labels), fitting it on the entire dataset before splitting leaks validation-fold **feature distribution / covariance** information into the training representation. PCA must be fit inside each training fold.
- **C (true):** Grouping all records from the same individual into the same fold (**GroupKFold**) prevents entity leakage when the deployment goal is generalizing to unseen people.
- **D (true):** Time-series / forward-chaining splits (training only on the past, validating on the future) prevent look-ahead bias and respect temporal autocorrelation.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** **Every** data-dependent preprocessing step—including unsupervised ones like scaling, imputation, and PCA—must be fit strictly **inside each training fold**.
- **Concept Card:** [Card 17](../../../Flashcards/ml/card-17/README.md)
- **Navigation:** [← Previous](../q43/README.md) • [All ML PYQs](../README.md) • [Next →](../q45/README.md)
