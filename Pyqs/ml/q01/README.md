# Q01: Tasks & Evaluation — Discrete Label Encoding (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part I — Evaluation, Linear Regression & Ridge Regularization |
| **Question ID** | `Q01` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 2 |
| **Related Flashcard(s)** | [Card 06 — Classification & Regression Evaluation Metrics](../../../Flashcards/ml/card-06/README.md) |

## Question

A label takes values `0`, `1`, and `2`, representing three mutually exclusive species. Which task does predicting this label describe?

- **A.** Regression because labels are numbers
- **B.** Classification
- **C.** Unsupervised clustering because there are three labels
- **D.** PCA

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B — Classification**

The integers $0, 1, 2$ are arbitrary category codes (nominal labels) for discrete, mutually exclusive species. They carry no meaningful numeric distance, ordering, or arithmetic relationship (for instance, species `2` is not "twice" species `1`, nor is `1` halfway between `0` and `2`). Predicting a discrete target from labeled data is **classification**.

Why the other options are false:
- **A (false):** Numeric encoding does not make a target continuous/ordinal; treating nominal IDs as regression targets imposes false ordering and distance assumptions.
- **C (false):** The presence of ground-truth species labels makes this **supervised** learning, not unsupervised clustering.
- **D (false):** PCA (Principal Component Analysis) is an unsupervised dimensionality-reduction technique, not a label-prediction task.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Integer-encoded class labels (0, 1, 2) still represent a **classification** task—never confuse arbitrary label encoding with a continuous regression target.
- **Concept Card:** [Card 06](../../../Flashcards/ml/card-06/README.md)
- **Navigation:** [All ML PYQs](../README.md) • [Next →](../q02/README.md)
