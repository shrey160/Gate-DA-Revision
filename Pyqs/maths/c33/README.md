# C33: 1D Optimization — Area (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C33` |
| **Type** | `NAT` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 19 |
| **Related Flashcard(s)** | [Card 20 — Critical Points, Derivative Tests & Global Extrema](../../../Flashcards/maths/card-20/README.md) |

## Question
A rectangle has perimeter $20$ units. What is its largest possible area?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** $25$

Let the side lengths of the rectangle be $x$ and $y$. From the perimeter constraint:
$$2(x + y) = 20 \implies x + y = 10 \implies y = 10 - x, \quad x \in (0, 10).$$

Express the area as a function of $x$:
$$A(x) = x(10 - x) = 10x - x^2.$$

**Method 1 (Calculus):**
$$A'(x) = 10 - 2x = 0 \implies x = 5.$$
Since $A''(x) = -2 < 0$ everywhere, $x = 5$ gives the unique global maximum:
$$A(5) = 5(10 - 5) = 25.$$

**Method 2 (Completing the square):**
$$A(x) = 25 - (x - 5)^2 \le 25,$$
with equality at $x = 5$ (a $5 \times 5$ square).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For a fixed perimeter $P$, the rectangle of maximum area is always a square with side $P/4$ and area $(P/4)^2$.
- **Concept Card:** [Card 20](../../../Flashcards/maths/card-20/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c32/README.md) • [All Maths PYQs](../README.md) • [Next →](../c34/README.md)
