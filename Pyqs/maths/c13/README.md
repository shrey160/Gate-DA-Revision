# C13: Non-Differentiability of $|x|$ (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C13` |
| **Type** | `MCQ` |
| **Difficulty** | `FOUNDATION` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 17 |
| **Related Flashcard(s)** | [Card 17 — Continuity, Differentiability & Leibniz Integral Rule](../../../Flashcards/maths/card-17/README.md) |

## Question
For $f(x) = |x|$, what is $f'(0)$?

- **A.** $-1$
- **B.** $0$
- **C.** $1$
- **D.** Does not exist as a finite derivative.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** D — Does not exist as a finite derivative.

Compute the one-sided derivatives at $x = 0$ from the definition:
- **Left-hand derivative (LHD):**
  $$f'_-(0) = \lim_{h \to 0^-} \frac{|h| - 0}{h} = \lim_{h \to 0^-} \frac{-h}{h} = -1.$$
- **Right-hand derivative (RHD):**
  $$f'_+(0) = \lim_{h \to 0^+} \frac{|h| - 0}{h} = \lim_{h \to 0^+} \frac{h}{h} = +1.$$

Since $\text{LHD} = -1 \neq +1 = \text{RHD}$, the derivative $f'(0)$ **does not exist**.

**Why the other options are false:**
- **A** gives only the left-hand derivative.
- **B** confuses a sharp corner minimum with a smooth flat minimum.
- **C** gives only the right-hand derivative.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A function is differentiable at a point only if $\text{LHD} = \text{RHD}$ and finite; a sharp corner (like $|x|$ at $0$) is continuous but non-differentiable.
- **Concept Card:** [Card 17](../../../Flashcards/maths/card-17/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c12/README.md) • [All Maths PYQs](../README.md) • [Next →](../c14/README.md)
