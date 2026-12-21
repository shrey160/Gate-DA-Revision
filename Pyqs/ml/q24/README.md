# Q24: Naive Bayes — Laplace Smoothing (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q24` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 08 — Naive Bayes Classifier & Laplace Smoothing](../../../Flashcards/ml/card-08/README.md) |

## Question

A categorical feature has $3$ possible values. In a class with $5$ training examples, value $v$ occurs $0$ times. With add-one (Laplace) smoothing of this feature, what is $P(v \mid \text{class})$?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.125`

For a categorical feature with $V$ possible values, add-one (Laplace) smoothing is:
$$P(x = v \mid c) = \frac{\text{count}(v, c) + 1}{N_c + V}$$

Here:
- $\text{count}(v, c) = 0$
- $N_c = 5$ (number of training examples in that class)
- $V = 3$ (number of possible **feature values**, *not* number of classes)

Substitute:
$$P(v \mid \text{class}) = \frac{0 + 1}{5 + 3} = \frac{1}{8} = 0.125$$

(Sanity check: if all 3 feature values sum their smoothed probabilities, the denominator $N_c + V = 8$ guarantees $\sum_{j=1}^3 \frac{n_j + 1}{8} = \frac{5 + 3}{8} = 1$.)

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** In Laplace smoothing $\frac{\text{count}(v, c) + 1}{N_c + V}$, $V$ is the number of distinct values **of that feature**, not the number of target classes.
- **Concept Card:** [Card 08](../../../Flashcards/ml/card-08/README.md)
- **Navigation:** [← Previous](../q23/README.md) • [All ML PYQs](../README.md) • [Next →](../q25/README.md)
