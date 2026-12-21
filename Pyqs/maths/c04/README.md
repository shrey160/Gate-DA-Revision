# C04: Two-Sided Limit Existence (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C04` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 15 |
| **Related Flashcard(s)** | [Card 16 — Standard Limits & L'Hôpital's Rule](../../../Flashcards/maths/card-16/README.md) |

## Question
For $x \neq 0$, define $f(x) = \dfrac{|x|}{x}$. Which statement about $x = 0$ is correct?

- **A.** Limit is $0$.
- **B.** Limit is $1$.
- **C.** Limit is $-1$.
- **D.** Two-sided limit does not exist.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** D — Two-sided limit does not exist.

Evaluate the one-sided limits around $x = 0$:
- **Left-hand limit (LHL):** For $x < 0$, $|x| = -x$, so
  $$\lim_{x \to 0^-} \frac{|x|}{x} = \lim_{x \to 0^-} \frac{-x}{x} = -1.$$
- **Right-hand limit (RHL):** For $x > 0$, $|x| = x$, so
  $$\lim_{x \to 0^+} \frac{|x|}{x} = \lim_{x \to 0^+} \frac{x}{x} = +1.$$

Since $\text{LHL} = -1 \neq +1 = \text{RHL}$, the two-sided limit $\lim_{x \to 0} f(x)$ **does not exist**.

**Why the other options are false:**
- **A** mistakenly averages the left and right limits.
- **B** reports only the right-hand limit.
- **C** reports only the left-hand limit.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A two-sided limit exists if and only if both one-sided limits exist and are equal ($\text{LHL} = \text{RHL}$).
- **Concept Card:** [Card 16](../../../Flashcards/maths/card-16/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c03/README.md) • [All Maths PYQs](../README.md) • [Next →](../c05/README.md)
