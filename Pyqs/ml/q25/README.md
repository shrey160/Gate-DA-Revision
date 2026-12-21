# Q25: Naive Bayes — Conditional Independence & Log Scores (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q25` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 08 — Naive Bayes Classifier & Laplace Smoothing](../../../Flashcards/ml/card-08/README.md) |

## Question

Which statements about Naive Bayes are correct?

- **A.** The model factors the joint feature likelihood conditional on the class.
- **B.** The features must be independent without conditioning on the class.
- **C.** Using log scores preserves the ordering of strictly positive class scores.
- **D.** One unseen feature value forces that class prior to become zero.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C**

- **A (true):** By definition, Naive Bayes assumes $P(x_1, \dots, x_d \mid y = c) = \prod_{j=1}^d P(x_j \mid y = c)$, factoring the joint likelihood **conditional on the class**.
- **B (false):** Features are assumed **conditionally independent given $y$**, *not* marginally independent. Two features can be strongly correlated marginally simply because both depend on the class label $y$.
- **C (true):** Because $\log(\cdot)$ is strictly monotonically increasing on $(0, \infty)$, $\arg\max_c P(c)\prod_j P(x_j \mid c) = \arg\max_c \left[\log P(c) + \sum_j \log P(x_j \mid c)\right]$.
- **D (false):** An unseen feature value with $P(x_j = v \mid c) = 0$ zeroes out the **unsmoothed likelihood product** (and hence the posterior score), **not** the class prior $P(c)$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Naive Bayes assumes **conditional** independence given the class ($x_i \perp x_j \mid y$), never marginal independence ($x_i \perp x_j$).
- **Concept Card:** [Card 08](../../../Flashcards/ml/card-08/README.md)
- **Navigation:** [← Previous](../q24/README.md) • [All ML PYQs](../README.md) • [Next →](../q26/README.md)
