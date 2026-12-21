# P25: Continuous Uniform Distribution (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P25` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 06 — Master Table of Standard Distributions](../../../Flashcards/maths/card-06/README.md) |

## Question
$X \sim \text{Uniform}[2, 8]$. What is $P(3 < X < 5)$?

- **A.** $1/6$
- **B.** $1/3$
- **C.** $1/2$
- **D.** $2/3$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B ($1/3$)**

For $X \sim \text{Uniform}[a, b]$, the density is constant $f(x) = \dfrac{1}{b - a} = \dfrac{1}{8 - 2} = \dfrac{1}{6}$ on $[2, 8]$. Therefore:
$$P(3 < X < 5) = \frac{5 - 3}{8 - 2} = \frac{2}{6} = \frac{1}{3}$$

- **Why A is false:** $1/6$ is the density value $1/(b - a)$, not the probability over an interval of length $2$.
- **Why C is false:** $1/2$ corresponds to an interval of length $3$.
- **Why D is false:** $2/3 = 1 - 1/3$ is the complement probability.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For $\text{Uniform}[a, b]$, probability of a subinterval $[c, d] \subseteq [a, b]$ is simply the ratio of lengths $(d - c)/(b - a)$.
- **Concept Card:** [Card 06](../../../Flashcards/maths/card-06/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p24/README.md) • [All Maths PYQs](../README.md) • [Next →](../p26/README.md)
