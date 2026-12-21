# P15: Variance from PMF (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P15` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 04 — PMF, PDF, CDF, Expectation & Variance](../../../Flashcards/maths/card-04/README.md) |

## Question
$X$ takes values $-1, 0, 2$ with probabilities $0.2, 0.5, 0.3$. Find $\operatorname{Var}(X)$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `1.24`

1. **Mean $E[X]$:**
   $$E[X] = (-1)(0.2) + (0)(0.5) + (2)(0.3) = -0.2 + 0 + 0.6 = 0.4$$
2. **Second moment $E[X^2]$:**
   $$E[X^2] = (-1)^2(0.2) + (0)^2(0.5) + (2)^2(0.3) = 0.2 + 0 + 1.2 = 1.4$$
3. **Variance:**
   $$\operatorname{Var}(X) = E[X^2] - (E[X])^2 = 1.4 - (0.4)^2 = 1.4 - 0.16 = 1.24$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Use $\operatorname{Var}(X) = E[X^2] - (E[X])^2$ for fast computation, and don't forget to square $E[X]$.
- **Concept Card:** [Card 04](../../../Flashcards/maths/card-04/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p14/README.md) • [All Maths PYQs](../README.md) • [Next →](../p16/README.md)
