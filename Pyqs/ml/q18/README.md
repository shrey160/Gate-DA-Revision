# Q18: Logistic Regression — Bayes Cost-Sensitive Threshold (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q18` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 04 — Logistic Regression: Sigmoid, Log-Odds & Decision Boundary](../../../Flashcards/ml/card-04/README.md), [Card 06 — Classification & Regression Evaluation Metrics](../../../Flashcards/ml/card-06/README.md) |

## Question

False positives cost $3$, false negatives cost $1$, and correct decisions cost $0$. With a calibrated posterior $p = P(Y = 1 \mid x)$, choose class $1$ when $p$ is at least which threshold?

- **A.** `0.25`
- **B.** `0.5`
- **C.** `0.75`
- **D.** `1`

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C — `0.75`**

Compute the expected cost of each decision given $p = P(Y = 1 \mid x)$ and $1 - p = P(Y = 0 \mid x)$:
- Expected cost of predicting **class 1**:
  $$\mathbb{E}[\text{Cost}(\hat{y} = 1)] = C_{\text{TP}} \cdot p + C_{\text{FP}} \cdot (1 - p) = 0 \cdot p + 3(1 - p) = 3(1 - p)$$
- Expected cost of predicting **class 0**:
  $$\mathbb{E}[\text{Cost}(\hat{y} = 0)] = C_{\text{FN}} \cdot p + C_{\text{TN}} \cdot (1 - p) = 1 \cdot p + 0 \cdot (1 - p) = p$$

Choose class $1$ when its expected cost is no larger than choosing class $0$:
$$3(1 - p) \le p \implies 3 \le 4p \implies p \ge \frac{3}{4} = 0.75$$

This matches the general Bayes cost threshold formula:
$$p \ge \frac{C_{\text{FP}}}{C_{\text{FP}} + C_{\text{FN}}} = \frac{3}{3 + 1} = 0.75$$

Why the other options are false:
- **A (`0.25`, false):** That is $\frac{C_{\text{FN}}}{C_{\text{FP}} + C_{\text{FN}}}$, which reverses FP and FN costs.
- **B (`0.5`, false):** Valid only when $C_{\text{FP}} = C_{\text{FN}}$.
- **D (`1`, false):** Would require infinite FP cost relative to FN cost.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** When false positives are costlier than false negatives, raise the threshold to $p \ge \frac{C_{\text{FP}}}{C_{\text{FP}} + C_{\text{FN}}}$ so you predict class $1$ more conservatively.
- **Concept Card:** [Card 04](../../../Flashcards/ml/card-04/README.md), [Card 06](../../../Flashcards/ml/card-06/README.md)
- **Navigation:** [← Previous](../q17/README.md) • [All ML PYQs](../README.md) • [Next →](../q19/README.md)
