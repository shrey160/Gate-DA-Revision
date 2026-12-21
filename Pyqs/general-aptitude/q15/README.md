# Q15: Geometry & Scaling (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part II — Quantitative Aptitude: Number Theory, Algebra, Probability & DI |
| **Question ID** | `Q15` • GATE DA 2025 PYQ |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 4 |
| **Related Flashcard(s)** | [Card 08 — Mensuration, 2D/3D Geometry & Similarity Scaling](../../../Flashcards/general-aptitude/card-08/README.md) |

## Question

A rectangle has length $L$ and width $W$ ($L > W$). If $W$ is increased by $10\%$ while $L$ stays fixed, which statement holds for all $L, W$?

- **A.** Perimeter increases by $10\%$.
- **B.** Length of the diagonals increases by $10\%$.
- **C.** Area increases by $10\%$.
- **D.** The rectangle becomes a square.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C. Area increases by $10\%$.**

When $W \to 1.1W$ and $L$ remains fixed:
- **Area:**
  $$A_{\text{new}} = L \times (1.1W) = 1.1(LW) = 1.1A_{\text{old}}$$
  This is an **exact $10\%$ increase for every $L, W$**.

Why the other options fail:
- **A.** Incorrect — New perimeter $= 2(L + 1.1W) = 2(L + W) + 0.2W$. The percentage increase is $\frac{0.1W}{L + W} < 10\%$ (in fact, $< 5\%$ since $L > W$).
- **B.** Incorrect — New diagonal $= \sqrt{L^2 + 1.21W^2}$, which depends nonlinearly on both $L$ and $W$ and is strictly less than $1.1\sqrt{L^2 + W^2}$.
- **D.** Incorrect — The rectangle becomes a square only in the special case $L = 1.1W$, not for all $L > W$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Scaling *one* factor of a product ($L \times W$) scales the product by the exact same percentage; sums (perimeter) and Pythagorean roots (diagonal) do not.
- **Concept Card:** [Card 08](../../../Flashcards/general-aptitude/card-08/README.md)
- **Navigation:** [← Previous](../q14/README.md) • [All GA PYQs](../README.md) • [Next →](../q16/README.md)
