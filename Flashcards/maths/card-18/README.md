# Card 18: Rolle's, Lagrange & Cauchy Mean Value Theorems

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M7 — Mean Value Theorems & Taylor / Maclaurin Series |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 9 |
| **Related Checkpoint(s)** | [Checkpoint Q13](../checkpoints/README.md#checkpoint-q13) |
| **Cross-Subject Bridges** | Upstream foundation for [Card 19](../card-19/README.md) (Taylor/Lagrange remainder) & [Card 16](../card-16/README.md) (proof of L'Hôpital's Rule via Cauchy MVT) |

## Front Prompt
State the exact hypotheses and conclusions of Rolle's, Lagrange's, and Cauchy's Mean Value Theorems.

## Core Card Content
- **Common hypotheses:** $f$ (and $g$) **continuous** on the **closed** interval $[a, b]$ and **differentiable** on the **open** interval $(a, b)$.
- **Rolle's Theorem:** If additionally $f(a) = f(b)$, then $\exists\, c \in (a, b)$ with:
  $$f'(c) = 0$$
- **Lagrange MVT:** $\exists\, c \in (a, b)$ such that:
  $$f'(c) = \frac{f(b) - f(a)}{b - a}$$
- **Cauchy MVT:** If $g'(x) \neq 0$ on $(a, b)$, then $\exists\, c \in (a, b)$ with:
  $$\frac{f'(c)}{g'(c)} = \frac{f(b) - f(a)}{g(b) - g(a)}$$

> **Exam Trap:** MVT fails if $f$ has even a single non-differentiable corner inside $(a, b)$ (e.g., $|x|$ on $[-1, 1]$).

## Deeper Explanation
- **Nested chain of theorems:**
  - **Rolle** is the special case of **Lagrange** when $f(a) = f(b)$ (horizontal secant line).
  - **Lagrange** is the special case of **Cauchy** when $g(x) = x$ (so $g'(x) = 1$).
  - **Cauchy** is how L'Hôpital's Rule is rigorously proved!
- **Geometric meaning of Lagrange MVT:** On a smooth road trip from $t = a$ to $t = b$, your **instantaneous** speed $f'(c)$ must equal your **average** speed $\frac{f(b) - f(a)}{b - a}$ at least once — i.e., there is a tangent line parallel to the secant chord joining $(a, f(a))$ and $(b, f(b))$.
- **Watch open vs closed brackets:** Continuity must hold on **closed** $[a, b]$, differentiability only on **open** $(a, b)$ (so vertical tangents at endpoints like $\sqrt{1 - x^2}$ on $[-1, 1]$ are completely fine!). And the guaranteed point $c$ is strictly inside the **open** interval $(a, b)$ — never an endpoint!
- **Bounding application:** If $|f'(x)| \le M$ everywhere, Lagrange MVT immediately gives the Lipschitz bound $|f(b) - f(a)| \le M|b - a|$.

## Simple Worked Example
Verify Lagrange MVT for $f(x) = \ln x$ on $[1, e]$ and find $c \in (1, e)$.
1. **Check hypotheses:** $\ln x$ is continuous on $[1, e]$ and differentiable on $(1, e)$ (since $1 > 0$). ✓
2. **Secant slope:** $\dfrac{f(e) - f(1)}{e - 1} = \dfrac{1 - 0}{e - 1} = \dfrac{1}{e - 1}$.
3. **Solve $f'(c) = \text{secant slope}$:**
   $$\frac{1}{c} = \frac{1}{e - 1} \implies c = e - 1 \approx 1.718.$$
4. **Confirm interior:** $1 < 1.718 < 2.718 = e$, so $c = e - 1 \in (1, e)$ ✓.

*(Bonus check for Rolle's trap: On $[-1, 1]$, $f(x) = |x|$ has $f(-1) = f(1) = 1$ and is continuous, yet $f'(x) = \pm 1 \neq 0$ everywhere it exists — because differentiability fails at $x = 0 \in (-1, 1)$!)*

## Practice & Cross-Links
- **Checkpoints:** [Q13](../checkpoints/README.md#checkpoint-q13)
- **Related PYQs:** [C19](../../../Pyqs/maths/c19/README.md), [C20](../../../Pyqs/maths/c20/README.md)
- **Navigation:** [← Previous](../card-17/README.md) • [All Maths Cards](../README.md) • [Next →](../card-19/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
