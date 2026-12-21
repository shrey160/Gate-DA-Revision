# Q27: Linear Discriminant Analysis — Equal-Prior 1D Boundary (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q27` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 09 — Linear Discriminant Analysis (LDA) vs PCA](../../../Flashcards/ml/card-09/README.md) |

## Question

Two 1D Gaussian classes have means $0$ and $2$, common variance $1$, and equal priors. What is the LDA decision-boundary location?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `1`

For 1D Gaussian LDA with common variance $\sigma^2$, the linear discriminant function for class $k$ is:
$$\delta_k(x) = \frac{\mu_k}{\sigma^2} x - \frac{\mu_k^2}{2\sigma^2} + \ln \pi_k$$

Equating $\delta_0(x) = \delta_1(x)$ with $\mu_0 = 0$, $\mu_1 = 2$, $\sigma^2 = 1$, and $\pi_0 = \pi_1 = 0.5$:
- $\delta_0(x) = 0 - 0 + \ln(0.5)$
- $\delta_1(x) = 2x - \frac{4}{2} + \ln(0.5) = 2x - 2 + \ln(0.5)$

Setting them equal:
$$2x - 2 = 0 \implies x = \frac{0 + 2}{2} = 1$$

With shared variance and equal priors, the Bayes/LDA decision boundary always sits exactly midway between the two class means.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Equal priors + shared variance $\implies$ 1D LDA boundary is simply the midpoint $x = \frac{\mu_0 + \mu_1}{2}$.
- **Concept Card:** [Card 09](../../../Flashcards/ml/card-09/README.md)
- **Navigation:** [← Previous](../q26/README.md) • [All ML PYQs](../README.md) • [Next →](../q28/README.md)
