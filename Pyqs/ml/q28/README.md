# Q28: Linear Discriminant Analysis — Unequal-Prior 1D Boundary (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Part** | Part II — Logistic Regression, kNN, Naive Bayes, LDA & SVM |
| **Question ID** | `Q28` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_ML_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 09 — Linear Discriminant Analysis (LDA) vs PCA](../../../Flashcards/ml/card-09/README.md) |

## Question

Two 1D Gaussian classes have means $\mu_0 = 0$, $\mu_1 = 2$, common variance $1$, and priors $\pi_0 = 0.8$, $\pi_1 = 0.2$. What is the boundary $x$? Give three decimals.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `1.693`

Equate the LDA discriminant functions $\delta_1(x) = \delta_0(x)$ with $\sigma^2 = 1$:
$$\delta_k(x) = \frac{\mu_k}{\sigma^2} x - \frac{\mu_k^2}{2\sigma^2} + \ln \pi_k$$

1. Compute the difference $\delta_1(x) - \delta_0(x) = 0$:
   $$(2x - 2 + \ln 0.2) - (0 - 0 + \ln 0.8) = 0$$
   $$2x - 2 + \ln\!\left(\frac{0.2}{0.8}\right) = 0$$
2. Simplify using $\ln(1/4) = -\ln(4) = -2\ln(2)$:
   $$2x = 2 + \ln(4) \implies x = 1 + \frac{\ln(4)}{2} = 1 + \ln(2) \approx 1 + 0.6931 = 1.693$$

(Sanity check: class $0$ has a much higher prior $0.8$ vs. $0.2$, so the boundary shifts **away from $\mu_0 = 0$ and toward $\mu_1 = 2$**—moving from $1.0$ to $1.693$.)

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Unequal priors shift the LDA boundary **toward the less likely class**; check the direction of shift as a quick sign sanity check.
- **Concept Card:** [Card 09](../../../Flashcards/ml/card-09/README.md)
- **Navigation:** [← Previous](../q27/README.md) • [All ML PYQs](../README.md) • [Next →](../q29/README.md)
