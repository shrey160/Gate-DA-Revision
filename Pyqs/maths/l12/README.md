# L12: 3×3 Determinant (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part II: Linear Algebra |
| **Question ID** | `L12` |
| **Type** | `NAT` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 10 — Determinants, Trace & Special Matrices](../../../Flashcards/maths/card-10/README.md) |

## Question
Find $\det\begin{bmatrix} 1 & 2 & 3 \\ 0 & 1 & 4 \\ 5 & 6 & 0 \end{bmatrix}$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `1`

Expand along Row 1 (using cofactor signs $+, -, +$):
$$\det\begin{bmatrix} 1 & 2 & 3 \\ 0 & 1 & 4 \\ 5 & 6 & 0 \end{bmatrix} = 1\begin{vmatrix} 1 & 4 \\ 6 & 0 \end{vmatrix} - 2\begin{vmatrix} 0 & 4 \\ 5 & 0 \end{vmatrix} + 3\begin{vmatrix} 0 & 1 \\ 5 & 6 \end{vmatrix}$$

Compute each $2 \times 2$ minor:
- $1\bigl((1)(0) - (4)(6)\bigr) = 1(-24) = -24$
- $-2\bigl((0)(0) - (4)(5)\bigr) = -2(-20) = +40$
- $+3\bigl((0)(6) - (1)(5)\bigr) = 3(-5) = -15$

Sum the terms:
$$-24 + 40 - 15 = 1$$

**Quick cross-check (Row 2 expansion, exploiting the zero):**
$$-0 + 1(0 - 15) - 4(6 - 10) = -15 - 4(-4) = -15 + 16 = 1 \quad \checkmark$$

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Double-check the alternating cofactor sign pattern ($+-+ / -+- / +-+$) and expand along the row or column with the most zeros.
- **Concept Card:** [Card 10](../../../Flashcards/maths/card-10/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../l11/README.md) • [All Maths PYQs](../README.md) • [Next →](../l13/README.md)
