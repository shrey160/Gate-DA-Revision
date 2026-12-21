# P11: PDF and CDF (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P11` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 04 — PMF, PDF, CDF, Expectation & Variance](../../../Flashcards/maths/card-04/README.md) |

## Question
A continuous RV has density $f(x) = 2x$ for $0 \le x \le 1$ ($0$ otherwise). What is $P(0.25 < X \le 0.75)$?

- **A.** $0.25$
- **B.** $0.50$
- **C.** $0.625$
- **D.** $0.75$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B ($0.50$)**

First compute the CDF on $[0, 1]$:
$$F(x) = \int_0^x 2t\,dt = \big[t^2\big]_0^x = x^2$$

Then:
$$P(0.25 < X \le 0.75) = F(0.75) - F(0.25) = (0.75)^2 - (0.25)^2 = 0.5625 - 0.0625 = 0.50$$

- **Why A is false:** $0.25 = (0.75 - 0.25)^2$ mistakenly squares the difference instead of subtracting the squares.
- **Why C is false:** $0.625$ does not match $F(0.75) - F(0.25)$.
- **Why D is false:** $0.75$ is the upper bound value, not the integral.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For continuous RVs, $F(b) - F(a) \neq F(b - a)$—evaluate the CDF at both endpoints separately before subtracting.
- **Concept Card:** [Card 04](../../../Flashcards/maths/card-04/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p10/README.md) • [All Maths PYQs](../README.md) • [Next →](../p12/README.md)
