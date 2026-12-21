# C34: 1D Optimization — Open Box (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C34` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 19 |
| **Related Flashcard(s)** | [Card 20 — Critical Points, Derivative Tests & Global Extrema](../../../Flashcards/maths/card-20/README.md) |

## Question
Squares of side $x\text{ cm}$ are cut from corners of a $12 \times 12\text{ cm}$ sheet and folded into an open box. Find optimal $x$ and max volume.

- **A.** $x = 1, \; V = 100$
- **B.** $x = 2, \; V = 128$
- **C.** $x = 3, \; V = 108$
- **D.** $x = 6, \; V = 0$

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** B — $x = 2, \; V = 128$

Cutting a square of side $x$ from each of the four corners leaves a base of side $(12 - 2x)$ and a height of $x$. The physical domain is $x \in (0, 6)$.

The volume is:
$$V(x) = x(12 - 2x)^2 = 4x(6 - x)^2.$$

Differentiate using the product rule and factor cleanly:
$$V'(x) = (12 - 2x)^2 + x \cdot 2(12 - 2x)(-2) = (12 - 2x)(12 - 2x - 4x) = (12 - 2x)(12 - 6x).$$

Set $V'(x) = 0$:
$$x = 6 \quad \text{or} \quad x = 2.$$

Discard $x = 6$ (degenerate box with $V(6) = 0$). Verify $x = 2$ is a maximum:
$$V''(x) = -2(12 - 6x) - 6(12 - 2x) \implies V''(2) = 0 - 6(8) = -48 < 0.$$

Maximum volume:
$$V(2) = 2(12 - 4)^2 = 2 \times 8^2 = 2 \times 64 = 128\text{ cm}^3.$$

**Why the other options are false:**
- **A** ($V(1) = 1 \times 10^2 = 100$) and **C** ($V(3) = 3 \times 6^2 = 108$) are suboptimal.
- **D** ($x = 6$) is the degenerate boundary giving zero volume.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For an open box folded from an $L \times L$ square sheet, the optimal corner cut is always $x = L/6$ (here $12/6 = 2$).
- **Concept Card:** [Card 20](../../../Flashcards/maths/card-20/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c33/README.md) • [All Maths PYQs](../README.md) • [Next →](../c35/README.md)
