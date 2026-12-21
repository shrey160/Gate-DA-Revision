# Card 20: Critical Points, Derivative Tests & Global Extrema

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M8 — Maxima, Minima, Convexity & Single-Variable Optimization |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 10 |
| **Related Checkpoint(s)** | [Checkpoint Q14](../checkpoints/README.md#checkpoint-q14), [Checkpoint Q15](../checkpoints/README.md#checkpoint-q15) |
| **Cross-Subject Bridges** | Downstream: [ML](../../ml/README.md) (loss minimization, stationary points & optimal hyperparameters) |

## Front Prompt
How do you classify critical points (1st, 2nd & higher-order tests) and find global extrema on $[a, b]$?

## Core Card Content
- **Critical point:** Interior point $c$ where $f'(c) = 0$ (**stationary**) **OR** $f'(c)$ does not exist.
- **2nd Derivative Test** (at $f'(c) = 0$):
  - $f''(c) > 0 \implies$ **local min**
  - $f''(c) < 0 \implies$ **local max**
  - $f''(c) = 0 \implies$ **inconclusive**
- **Higher-Order Derivative Test:** Let $n$ be the **first** integer $\ge 2$ with $f^{(n)}(c) \neq 0$.
  - If $n$ is **even**: $f^{(n)}(c) > 0 \implies$ local min; $f^{(n)}(c) < 0 \implies$ local max.
  - If $n$ is **odd**: **inflection point** (no extremum).
- **Global extrema on closed $[a, b]$:** Evaluate $f$ at **all critical points in $(a, b)$** and at **both endpoints $a, b$**; take the largest and smallest values.

> **Exam Trap:** Forgetting to check **endpoints** $a, b$ or **non-differentiable points** (like $|x|$) is the #1 optimization mistake in GATE.

## Deeper Explanation
- **Why the Higher-Order Test works:** Look at the Taylor expansion around a stationary point ($f'(c) = 0$):
  $$f(x) - f(c) \approx \frac{f^{(n)}(c)}{n!}(x - c)^n$$
  When $n$ is **even**, $(x - c)^n > 0$ on both sides of $c$, so the sign of $f^{(n)}(c)$ forces $f(x)$ strictly above (min) or below (max) $f(c)$. When $n$ is **odd**, $(x - c)^n$ flips sign across $c$, so $f$ crosses through $f(c)$ with no extremum!
- **First Derivative Test (always works, even at corners):**
  - $f'$ changes $+ \to -$ across $c \implies$ local max.
  - $f'$ changes $- \to +$ across $c \implies$ local min.
  - No sign change $\implies$ neither.
- **Closed $[a, b]$ vs Open $(a, b)$:** On a *closed, bounded* interval $[a, b]$, continuity guarantees global max & min exist (**EVT**). On an *open* interval $(0, 1)$, $f(x) = x^2$ approaches $\inf = 0$ and $\sup = 1$ without attaining either (`c31`)!
- **Value vs Location:** Always re-read GATE questions carefully: "minimum **value**" asks for $f(x^*)$; "**minimizer**" asks for $x^*$.

## Simple Worked Example
Find the global minimum and global maximum of $f(x) = |x - 1| + \frac{1}{2}x$ on $[0, 4]$.
1. **Find critical points in $(0, 4)$:**
   - For $x < 1$: $f(x) = 1 - x + 0.5x = 1 - 0.5x \implies f'(x) = -0.5 \neq 0$.
   - For $x > 1$: $f(x) = x - 1 + 0.5x = 1.5x - 1 \implies f'(x) = +1.5 \neq 0$.
   - At $x = 1$: **non-differentiable corner** (critical point!).
2. **Evaluate at the critical point and both endpoints:**
   - $f(0) = |{-1}| + 0 = 1$
   - $f(1) = |0| + 0.5 = \mathbf{0.5}$ (global min!)
   - $f(4) = |3| + 2 = \mathbf{5}$ (global max!)
3. **Result:** Global min $= 0.5$ at $x = 1$ (missed if you only solved $f'(x) = 0$!); global max $= 5$ at $x = 4$.

## Practice & Cross-Links
- **Checkpoints:** [Q14](../checkpoints/README.md#checkpoint-q14), [Q15](../checkpoints/README.md#checkpoint-q15)
- **Related PYQs:** [C28](../../../Pyqs/maths/c28/README.md), [C29](../../../Pyqs/maths/c29/README.md), [C30](../../../Pyqs/maths/c30/README.md), [C31](../../../Pyqs/maths/c31/README.md), [C33](../../../Pyqs/maths/c33/README.md), [C34](../../../Pyqs/maths/c34/README.md), [C40](../../../Pyqs/maths/c40/README.md)
- **Navigation:** [← Previous](../card-19/README.md) • [All Maths Cards](../README.md) • [Next →](../card-21/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
