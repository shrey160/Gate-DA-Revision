# Q19: Logistic Regression — Boundary, Odds Ratio & Separation (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q19` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 04 — Logistic Regression: Sigmoid, Log-Odds & Decision Boundary](../../../Flashcards/ml/card-04/README.md), [Card 05 — Binary Cross-Entropy (Log-Loss), MLE & Separable Data](../../../Flashcards/ml/card-05/README.md) |

## Question

Which statements about ordinary binary logistic regression are correct?

- **A.** At threshold $0.5$, a nonzero linear weight vector gives a linear decision boundary.
- **B.** A one-unit increase in feature $j$ multiplies odds by $\exp(w_j)$, holding others fixed.
- **C.** Complete separation guarantees a finite unregularized coefficient minimizer.
- **D.** The negative log likelihood is convex in its coefficients.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, D**

- **A (true):** Probability threshold $p = 0.5$ corresponds to $\sigma(w^T x + b) = 0.5 \iff w^T x + b = 0$, which defines a linear hyperplane for $w \neq 0$.
- **B (true):** Since $\ln\left(\frac{p}{1 - p}\right) = w^T x + b$, increasing $x_j$ by $1$ adds $w_j$ to the log-odds, which multiplies the odds $\frac{p}{1 - p}$ by $e^{w_j} = \exp(w_j)$.
- **C (false):** Under **complete linear separation**, the unregularized negative log-likelihood can be driven strictly closer to $0$ without bound by scaling $w \to c w$ as $c \to +\infty$. Thus the MLE diverges to $\pm\infty$ and **no finite minimizer exists** (adding $L_2$ regularization fixes this).
- **D (true):** The binary cross-entropy negative log-likelihood is convex in $(w, b)$ because its Hessian is $X^T \text{diag}(p_i(1 - p_i)) X \succeq 0$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Logistic regression NLL is convex, **but** under complete separation the unregularized weights diverge to $\pm\infty$ unless regularized.
- **Concept Card:** [Card 04](../../../Flashcards/ml/card-04/README.md), [Card 05](../../../Flashcards/ml/card-05/README.md)
- **Navigation:** [← Previous](../q18/README.md) • [All ML PYQs](../README.md) • [Next →](../q20/README.md)
