# C39: Differentiable with Discontinuous Derivative (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics — Part III: Calculus & Optimization |
| **Question ID** | `C39` |
| **Type** | `MSQ` |
| **Difficulty** | `CHALLENGE` |
| **Source** | `GATE_DA_Maths_Revision_Bank.pdf`, Page 20 |
| **Related Flashcard(s)** | [Card 17 — Continuity, Differentiability & Leibniz Integral Rule](../../../Flashcards/maths/card-17/README.md) |

## Question
Define $f(x) = x^2 \sin(1/x)$ for $x \neq 0$ and $f(0) = 0$. Which statements are correct?

- **A.** $f$ is continuous at $0$.
- **B.** $f$ is differentiable at $0$ with $f'(0) = 0$.
- **C.** $f'$ is continuous at $0$.
- **D.** $f'(0) = 1$.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** A, B

Analyze $f$ and its derivative at $x = 0$:

1. **Continuity at $0$ (A True):**
   Since $|\sin(1/x)| \le 1$, we have $-x^2 \le f(x) \le x^2$. By the Squeeze Theorem, $\lim_{x \to 0} f(x) = 0 = f(0)$.

2. **Differentiability at $0$ (B True, D False):**
   Use the definition of the derivative at $0$:
   $$f'(0) = \lim_{h \to 0} \frac{f(h) - f(0)}{h} = \lim_{h \to 0} \frac{h^2 \sin(1/h)}{h} = \lim_{h \to 0} h \sin(1/h).$$
   Since $-|h| \le h \sin(1/h) \le |h|$, the Squeeze Theorem yields $f'(0) = 0$.

3. **Continuity of $f'$ at $0$ (C False):**
   For $x \neq 0$, differentiate using the product and chain rules:
   $$f'(x) = 2x \sin\!\left(\frac{1}{x}\right) + x^2 \cos\!\left(\frac{1}{x}\right) \cdot \left(-\frac{1}{x^2}\right) = 2x \sin\!\left(\frac{1}{x}\right) - \cos\!\left(\frac{1}{x}\right).$$
   As $x \to 0$, $2x\sin(1/x) \to 0$, but $-\cos(1/x)$ oscillates between $-1$ and $+1$ without approaching a limit. Thus $\lim_{x \to 0} f'(x)$ does not exist, so $f'$ is **discontinuous** at $0$.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** $f(x) = x^2\sin(1/x)$ is the classic counterexample proving that a function can be **everywhere differentiable** while its derivative $f'$ is **not continuous** ($f$ is differentiable, not $C^1$). Compare with $x\sin(1/x)$ in [C12](../c12/README.md).
- **Concept Card:** [Card 17](../../../Flashcards/maths/card-17/README.md) • [Formula Cheatsheet](../cheatsheet.md)
- **Navigation:** [← Previous](../c38/README.md) • [All Maths PYQs](../README.md) • [Next →](../c40/README.md)
