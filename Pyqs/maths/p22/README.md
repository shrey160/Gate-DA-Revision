# P22: Poisson Distribution (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P22` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 06 — Master Table of Standard Distributions](../../../Flashcards/maths/card-06/README.md) |

## Question
$X \sim \text{Poisson}(\lambda = 2)$. What is $P(X = 0 \text{ or } X = 1)$?

- **A.** $3e^{-2}$
- **B.** $2e^{-2}$
- **C.** $1 - 3e^{-2}$
- **D.** $e^{-1}$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A ($3e^{-2}$)**

The Poisson PMF is $P(X = k) = \dfrac{e^{-\lambda}\lambda^k}{k!}$. With $\lambda = 2$:
$$P(X = 0) = \frac{e^{-2}\cdot 2^0}{0!} = e^{-2}, \qquad P(X = 1) = \frac{e^{-2}\cdot 2^1}{1!} = 2e^{-2}$$

Since the events are mutually exclusive:
$$P(X = 0 \text{ or } X = 1) = e^{-2} + 2e^{-2} = 3e^{-2}$$

- **Why B is false:** $2e^{-2}$ is only $P(X = 1)$, omitting $P(X = 0)$.
- **Why C is false:** $1 - 3e^{-2}$ is the complement $P(X \ge 2)$.
- **Why D is false:** $e^{-1}$ is incorrect.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Remember $0! = 1$ and $2^0 = 1$, so $P(X = 0) = e^{-\lambda}$.
- **Concept Card:** [Card 06](../../../Flashcards/maths/card-06/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p21/README.md) • [All Maths PYQs](../README.md) • [Next →](../p23/README.md)
