# Q14: Exponents & Algebra (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part II — Quantitative Aptitude: Number Theory, Algebra, Probability & DI |
| **Question ID** | `Q14` • GATE DA 2025 Style |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 06 — Powers, Exponents, Logarithms & Number Theory](../../../Flashcards/general-aptitude/card-06/README.md) |

## Question

If a real variable $x$ satisfies $3^{x^2} = 27 \times 9^x$, what is the value of $\dfrac{2^{x^2}}{(2^x)^2}$?

- **A.** $2^{-1}$
- **B.** $2^{0}$
- **C.** $2^{3}$
- **D.** $2^{6}$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C. $2^{3}$** ($= 8$)

1. Rewrite the given equation in base $3$:
   $$3^{x^2} = 3^3 \times (3^2)^x = 3^{3 + 2x}$$
2. Equate the exponents:
   $$x^2 = 3 + 2x \implies x^2 - 2x = 3$$
3. Simplify the target expression using exponent laws:
   $$\frac{2^{x^2}}{(2^x)^2} = \frac{2^{x^2}}{2^{2x}} = 2^{x^2 - 2x} = 2^3 = \mathbf{8}$$
   *(Notice you don't even need to solve the quadratic — and both roots $x = 3$ and $x = -1$ give the exact same value $x^2 - 2x = 3$!)*

Option check:
- **A. $2^{-1}$** — Incorrect (sign error on $x^2 - 2x$).
- **B. $2^{0}$** — Incorrect (would require $x^2 = 2x$).
- **C. $2^{3}$** — Correct.
- **D. $2^{6}$** — Incorrect (doubles the exponent erroneously).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Match the target expression's exponent ($x^2 - 2x$) directly against the given equation rather than wasting time solving for individual roots.
- **Concept Card:** [Card 06](../../../Flashcards/general-aptitude/card-06/README.md)
- **Navigation:** [← Previous](../q13/README.md) • [All GA PYQs](../README.md) • [Next →](../q15/README.md)
