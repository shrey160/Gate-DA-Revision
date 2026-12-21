# Q26: Naive Bayes — Bernoulli Absent Features (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q26` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 08 — Naive Bayes Classifier & Laplace Smoothing](../../../Flashcards/ml/card-08/README.md) |

## Question

In Bernoulli Naive Bayes for binary feature-presence indicators, how is an observed absent feature handled?

- **A.** Always omitted from the likelihood
- **B.** Its presence probability $\theta$ is multiplied again
- **C.** Its absence probability $(1 - \theta)$ contributes
- **D.** It proves the class is impossible

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C — Its absence probability $(1 - \theta)$ contributes**

In Bernoulli Naive Bayes, each binary feature $x_j \in \{0, 1\}$ is modeled as:
$$P(x_j \mid c) = \theta_{jc}^{x_j} (1 - \theta_{jc})^{1 - x_j}$$
where $\theta_{jc} = P(x_j = 1 \mid c)$. When a feature is **absent** ($x_j = 0$), the factor evaluates to $(1 - \theta_{jc})$, which **explicitly multiplies** into the likelihood.

Why the other options are false:
- **A (false):** Omitting absent words is how **Multinomial** Naive Bayes behaves (bag-of-words counts), *not* Bernoulli Naive Bayes.
- **B (false):** Multiplying by $\theta$ is for an observed **present** feature ($x_j = 1$).
- **D (false):** Absence only makes the class impossible if $\theta_{jc} = 1$ (every training example in class $c$ had that feature), which smoothing prevents.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Unlike Multinomial NB, **Bernoulli NB explicitly penalizes absence** by multiplying in $(1 - \theta_{jc})$ whenever $x_j = 0$.
- **Concept Card:** [Card 08](../../../Flashcards/ml/card-08/README.md)
- **Navigation:** [← Previous](../q25/README.md) • [All ML PYQs](../README.md) • [Next →](../q27/README.md)
