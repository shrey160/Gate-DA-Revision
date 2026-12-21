# C27: Taylor Polynomial Estimate (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C27` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 18 |
| **Related Flashcard(s)** | [Card 19 — Taylor & Maclaurin Series + Standard Expansions](../../../Flashcards/maths/card-19/README.md) |

## Question
Using $T_2(x) = 1 + \dfrac{x}{2} - \dfrac{x^2}{8}$ for $\sqrt{1 + x}$, estimate $\sqrt{1.04}$ to 4 decimal places.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $1.0198$

Match $\sqrt{1.04} = \sqrt{1 + x}$ to get $x = 0.04$.

Substitute $x = 0.04$ into $T_2(x)$:
- Linear term: $\dfrac{x}{2} = \dfrac{0.04}{2} = 0.02$
- Quadratic term: $-\dfrac{x^2}{8} = -\dfrac{(0.04)^2}{8} = -\dfrac{0.0016}{8} = -0.0002$

Sum the terms:
$$T_2(0.04) = 1 + 0.02 - 0.0002 = 1.0198.$$

*(Note: The true value is $\sqrt{1.04} \approx 1.0198039$, so $T_2$ is accurate to 4 decimal places!)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** The binomial expansion $(1 + x)^{1/2} = 1 + \frac{x}{2} - \frac{x^2}{8} + \cdots$ is worth memorizing; double-check decimal places when squaring small numbers like $(0.04)^2 = 0.0016$.
- **Concept Card:** [Card 19](../../../Flashcards/maths/card-19/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c26/README.md) • [All Maths PYQs](../README.md) • [Next →](../c28/README.md)
