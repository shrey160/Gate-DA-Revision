# Q30: Support Vector Machines — Full Geometric Margin (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q30` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 7 |
| **Related Flashcard(s)** | [Card 10 — Hard-Margin SVM & Geometric Margin](../../../Flashcards/ml/card-10/README.md) |

## Question

For canonical hard-margin support planes $w^T x + b = +1$ and $-1$ with $w = (3, 4)$, what is their full geometric separation?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.4`

The perpendicular distance between two parallel hyperplanes $w^T x + b = c_1$ and $w^T x + b = c_2$ is:
$$d = \frac{|c_1 - c_2|}{\|w\|_2}$$

1. Compute the Euclidean norm of $w = (3, 4)$:
   $$\|w\|_2 = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5$$
2. Compute the **full** geometric separation (slab width) between $+1$ and $-1$:
   $$\text{Full margin width} = \frac{|(+1) - (-1)|}{\|w\|_2} = \frac{2}{5} = 0.4$$

*(Note: the **one-sided** margin from the separating hyperplane $w^T x + b = 0$ to either support plane is $\frac{1}{\|w\|_2} = \frac{1}{5} = 0.2$.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Read carefully whether the prompt asks for **full margin width** ($\frac{2}{\|w\|}$) or **one-sided geometric margin** ($\frac{1}{\|w\|}$).
- **Concept Card:** [Card 10](../../../Flashcards/ml/card-10/README.md)
- **Navigation:** [← Previous](../q29/README.md) • [All ML PYQs](../README.md) • [Next →](../q31/README.md)
