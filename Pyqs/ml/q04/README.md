# Q04: Tasks & Evaluation — Parameters vs. Hyperparameters & Test Leakage (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part I — Evaluation, Linear Regression & Ridge Regularization |
| **Question ID** | `Q04` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 03 — Ridge Regression](../../../Flashcards/ml/card-03/README.md), [Card 17 — Cross-Validation](../../../Flashcards/ml/card-17/README.md) |

## Question

Which statements are correct?

- **A.** A ridge slope is a fitted parameter.
- **B.** Repeatedly choosing settings using a test score preserves an untouched final test set.
- **C.** Ridge $\lambda$ is a hyperparameter.
- **D.** Accurate prediction proves a causal effect.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C**

- **A (true):** Ridge regression learns the slope coefficients $\hat{\beta}$ directly from the training data by minimizing the regularized objective; hence a ridge slope is a fitted **parameter**.
- **B (false):** Repeatedly tuning hyperparameters or model settings based on the test set leaks test information into the model selection process, producing an optimistically biased score rather than an unbiased final test estimate. Use a validation set or cross-validation for tuning.
- **C (true):** The regularization strength $\lambda$ is set prior to training (typically tuned via cross-validation), making it a **hyperparameter**.
- **D (false):** Strong predictive accuracy only reflects statistical association (correlation), not causation. Confounders can yield accurate predictions with zero causal link.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Learned weights are *parameters*, tuning knobs like $\lambda$ are *hyperparameters*, touching the test set for tuning causes leakage, and prediction never implies causation.
- **Concept Card:** [Card 03](../../../Flashcards/ml/card-03/README.md), [Card 17](../../../Flashcards/ml/card-17/README.md)
- **Navigation:** [← Previous](../q03/README.md) • [All ML PYQs](../README.md) • [Next →](../q05/README.md)
