# Card 21: Convexity, Concavity & Jensen's Inequality

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M8 — Maxima, Minima, Convexity & Single-Variable Optimization |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 11 |
| **Related Checkpoint(s)** | [Checkpoint Q16](../checkpoints/README.md#checkpoint-q16) |
| **Cross-Subject Bridges** | Downstream: [ML — Card 03 (convex Ridge objective)](../../ml/card-03/README.md), [ML](../../ml/README.md) (logistic loss convexity, SVM convex QP, gradient descent learning rate stability & non-convex neural nets) |

## Front Prompt
Define convex functions, state their global-optimality guarantee, and write Jensen's inequality.

## Core Card Content
- **Convexity definition** ($\lambda \in [0, 1]$):
  $$f\big(\lambda x + (1 - \lambda)y\big) \le \lambda f(x) + (1 - \lambda)f(y) \iff f''(x) \ge 0 \quad (\text{twice-diff.})$$
- **Jensen's Inequality** (for convex $f$):
  $$f(E[X]) \le E[f(X)] \qquad (\text{reverses for concave } f, \text{ e.g., } \ln x)$$
- **Global Optimality:** For a convex function on a convex domain, **every local minimum is a global minimum** (and if **strictly convex**, $f''(x) > 0$, the global minimum is **unique** if it exists).
- **1D Gradient Descent:**
  $$x_{k+1} = x_k - \eta f'(x_k)$$
  For quadratic $f(x) = \frac{1}{2}ax^2$ ($a > 0$), converges iff $0 < \eta < \dfrac{2}{a}$.

> **Exam Trap:** An **inflection point** requires $f''(x)$ to **change sign** — $f''(c) = 0$ alone is not enough (e.g., $x^4$ at $0$).

## Deeper Explanation
- **Geometric picture of convexity:** The chord joining any two points on the graph lies *on or above* the graph (bowl shape). Equivalently, for differentiable $f$, every tangent line lies *on or below* the graph: $f(y) \ge f(x) + f'(x)(y - x)$. Setting $f'(x^*) = 0$ immediately gives $f(y) \ge f(x^*)$ for all $y$ — a one-line proof that every stationary point of a convex function is a global minimum!
- **Existence vs Uniqueness trap (`c38`):** Convexity does **NOT** guarantee a minimizer exists, nor that it is unique!
  - $f(x) = e^x$ is strictly convex yet has **0** global minimizers (it only approaches $0$ as $x \to -\infty$).
  - $f(x) = 5$ is convex yet has **infinitely many** global minimizers.
  - Strictly convex implies **at most one** global minimizer.
- **Why Jensen's inequality gives classic stats facts:**
  - $f(x) = x^2$ is convex $\implies (E[X])^2 \le E[X^2] \iff \operatorname{Var}(X) \ge 0$!
  - $f(x) = \ln x$ is concave $\implies E[\ln X] \le \ln E[X]$ (powers the ELBO / EM bound and KL divergence $\ge 0$!).
- **Gradient descent convergence condition:** For $f(x) = \frac{1}{2}ax^2$, $f'(x) = ax$, so $x_{k+1} = x_k - \eta a x_k = (1 - \eta a)x_k$. Thus $x_k = (1 - \eta a)^k x_0 \to 0$ iff $|1 - \eta a| < 1 \iff -1 < 1 - \eta a < 1 \iff 0 < \eta < 2/a$. (Optimal step $\eta = 1/a$ jumps to $0$ in one step; $\eta = 2/a$ oscillates forever; $\eta > 2/a$ diverges!)

## Simple Worked Example
Consider $f(x) = 2x^2$ (i.e., $\frac{1}{2}ax^2$ with $a = 4$) starting at $x_0 = 1$:
1. **Convexity check:** $f''(x) = 4 > 0$ everywhere $\implies$ strictly convex, unique global minimizer at $x^* = 0$.
2. **Stability range:** Converges iff $0 < \eta < 2/4 = 0.5$.
3. **Compare three learning rates:**
   - $\eta = 0.25$ ($= 1/a$): $x_1 = 1 - 0.25(4) = 0$ (converges in 1 step!).
   - $\eta = 0.5$ ($= 2/a$): $x_1 = -1, x_2 = +1, x_3 = -1, \dots$ (oscillates forever).
   - $\eta = 0.75$ ($> 2/a$): $x_1 = -2, x_2 = +4, x_3 = -8, \dots$ (diverges!).
4. **Jensen check:** If $X$ takes values $1$ and $3$ equally ($E[X] = 2$), then $f(E[X]) = 2(4) = 8 \le E[f(X)] = 0.5(2) + 0.5(18) = 10$ ✓.

## Practice & Cross-Links
- **Checkpoints:** [Q16](../checkpoints/README.md#checkpoint-q16)
- **Related PYQs:** [C32](../../../Pyqs/maths/c32/README.md), [C35](../../../Pyqs/maths/c35/README.md), [C36](../../../Pyqs/maths/c36/README.md), [C37](../../../Pyqs/maths/c37/README.md), [C38](../../../Pyqs/maths/c38/README.md)
- **Navigation:** [← Previous](../card-20/README.md) • [All Maths Cards](../README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
