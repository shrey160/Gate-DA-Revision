# C12: Continuous but Not Differentiable (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C12` |
| **Type** | `MCQ` |
| **Difficulty** | `STANDARD` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 16 |
| **Related Flashcard(s)** | [Card 17 — Continuity, Differentiability & Leibniz Integral Rule](../../../Flashcards/maths/card-17/README.md) |

## Question
Let $f(x) = x \sin(1/x)$ for $x \neq 0$ and $f(0) = 0$. Which statement is correct at $0$?

- **A.** Neither continuous nor differentiable.
- **B.** Continuous, not differentiable.
- **C.** Differentiable with $f'(0) = 0$.
- **D.** Differentiable with $f'(0) = 1$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** B — Continuous, not differentiable.

1. **Check continuity at $0$:**
   Since $|\sin(1/x)| \le 1$ for all $x \neq 0$, we have:
   $$-|x| \le x \sin(1/x) \le |x|.$$
   As $x \to 0$, both $-|x| \to 0$ and $|x| \to 0$. By the **Squeeze Theorem**,
   $$\lim_{x \to 0} x \sin(1/x) = 0 = f(0).$$
   Hence $f$ is **continuous** at $0$.

2. **Check differentiability at $0$:**
   Form the difference quotient:
   $$\frac{f(h) - f(0)}{h} = \frac{h \sin(1/h) - 0}{h} = \sin(1/h).$$
   As $h \to 0$, $\sin(1/h)$ oscillates endlessly between $-1$ and $+1$ without approaching a single limit (e.g., along $h_n = \frac{1}{2n\pi}$ it is $0$, while along $h_n = \frac{1}{2n\pi + \pi/2}$ it is $1$).
   Hence $f$ is **not differentiable** at $0$.

**Why the other options are false:**
- **A** misses that the Squeeze Theorem proves continuity at $0$.
- **C** and **D** wrongly claim the oscillating difference quotient $\sin(1/h)$ converges.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Compare $x\sin(1/x)$ (continuous, *not* differentiable at $0$) with $x^2\sin(1/x)$ in [C39](../c39/README.md) (differentiable at $0$ with $f'(0) = 0$, but $f'$ is discontinuous at $0$).
- **Concept Card:** [Card 17](../../../Flashcards/maths/card-17/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c11/README.md) • [All Maths PYQs](../README.md) • [Next →](../c13/README.md)
