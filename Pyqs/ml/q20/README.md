# Q20: k-Nearest Neighbors — Uniform 3NN Classification (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q20` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 07 — k-Nearest Neighbour (k-NN)](../../../Flashcards/ml/card-07/README.md) |

## Question

Training pairs are $(0, A)$, $(2, B)$, $(3, B)$, $(7, A)$. Under ordinary absolute distance and uniform voting, what does 3NN predict at $x = 2.2$?

- **A.** $A$
- **B.** $B$
- **C.** $A$ and $B$ are tied
- **D.** The class cannot be determined

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B**

Compute the absolute distance $|x_i - 2.2|$ from each training point to the query $x = 2.2$:

| Training Point | Class | Distance $\|x_i - 2.2\|$ | In 3NN? |
| :---: | :---: | :---: | :---: |
| $x = 2$ | `B` | $\|2 - 2.2\| = 0.2$ | Yes (1st) |
| $x = 3$ | `B` | $\|3 - 2.2\| = 0.8$ | Yes (2nd) |
| $x = 0$ | `A` | $\|0 - 2.2\| = 2.2$ | Yes (3rd) |
| $x = 7$ | `A` | $\|7 - 2.2\| = 4.8$ | No (4th) |

The 3 nearest neighbors vote **B, B, A**. Majority vote gives **class B** (2 votes to 1).

Why the other options are false:
- **A (false):** `A` only has 1 vote among the 3 nearest neighbors.
- **C (false):** With 2 classes and $K = 3$ (odd), there cannot be a tie (2 vs. 1).
- **D (false):** Distances are distinct and voting produces a unique winner.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Always list and sort **every** training point's distance before taking the top $K$ majority vote.
- **Concept Card:** [Card 07](../../../Flashcards/ml/card-07/README.md)
- **Navigation:** [← Previous](../q19/README.md) • [All ML PYQs](../README.md) • [Next →](../q21/README.md)
