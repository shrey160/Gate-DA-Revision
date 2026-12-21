# P27: Standard Normal Symmetry (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part I: Probability & Statistics |
| **Question ID** | `P27` |
| **Type** | `MSQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 06 — Master Table of Standard Distributions](../../../Flashcards/maths/card-06/README.md) |

## Question
$Z \sim \mathcal{N}(0, 1)$ with CDF $\Phi$. Which statements are true?

- **A.** $P(Z > 0) = 0.5$.
- **B.** $\Phi(-a) = 1 - \Phi(a)$ for every real $a$.
- **C.** $E[Z^2] = 1$.
- **D.** The density is symmetric about zero.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, B, C, D**

All four statements are true:
- **D (True):** The PDF $\phi(z) = \dfrac{1}{\sqrt{2\pi}}e^{-z^2/2}$ satisfies $\phi(-z) = \phi(z)$ for all $z \in \mathbb{R}$.
- **A (True):** By symmetry about $0$ and total area $1$, $P(Z > 0) = P(Z < 0) = 0.5$.
- **B (True):** By symmetry, $P(Z \le -a) = P(Z \ge a) = 1 - P(Z < a) = 1 - \Phi(a)$ (since $Z$ is continuous).
- **C (True):** Since $E[Z] = 0$ and $\operatorname{Var}(Z) = 1$:
  $$E[Z^2] = \operatorname{Var}(Z) + (E[Z])^2 = 1 + 0^2 = 1$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $\Phi(-a) = 1 - \Phi(a)$ and $E[Z^2] = 1$ (in fact $Z^2 \sim \chi^2_1$) are foundational identities for CI and hypothesis testing.
- **Concept Card:** [Card 06](../../../Flashcards/maths/card-06/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../p26/README.md) • [All Maths PYQs](../README.md) • [Next →](../p28/README.md)
