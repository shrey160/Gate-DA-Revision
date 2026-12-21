# Card 19: Taylor & Maclaurin Series + Standard Expansions

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M7 — Mean Value Theorems & Taylor / Maclaurin Series |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 10 |
| **Related Checkpoint(s)** | [Checkpoint Q13](../checkpoints/README.md#checkpoint-q13) |
| **Cross-Subject Bridges** | Downstream: [ML](../../ml/README.md) (2nd-order Taylor approximation motivates Newton's method, Hessian curvature & gradient descent step size) |

## Front Prompt
Write Taylor's series with Lagrange remainder and memorize the 6 essential Maclaurin expansions.

## Core Card Content
- **Taylor series at $a$ & Lagrange remainder** ($\xi$ between $a$ and $x$):
  $$f(x) = \sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x - a)^n, \qquad R_n(x) = \frac{f^{(n+1)}(\xi)}{(n + 1)!}(x - a)^{n+1}$$
- **6 Essential Maclaurin Expansions ($a = 0$):**
  - $e^x = 1 + x + \dfrac{x^2}{2!} + \dfrac{x^3}{3!} + \cdots \qquad (\text{all } x)$
  - $\sin x = x - \dfrac{x^3}{3!} + \dfrac{x^5}{5!} - \cdots \qquad (\text{all } x)$
  - $\cos x = 1 - \dfrac{x^2}{2!} + \dfrac{x^4}{4!} - \cdots \qquad (\text{all } x)$
  - $\ln(1 + x) = x - \dfrac{x^2}{2} + \dfrac{x^3}{3} - \cdots \qquad (-1 < x \le 1)$
  - $\dfrac{1}{1 - x} = 1 + x + x^2 + \cdots \qquad (|x| < 1)$
  - $(1 + x)^\alpha = 1 + \alpha x + \dfrac{\alpha(\alpha - 1)}{2!}x^2 + \cdots \qquad (|x| < 1)$

> **Exam Trap:** Using Taylor expansions up to the first non-cancelling term is often faster and safer than repeated L'Hôpital!

## Deeper Explanation
- **Matching derivatives:** The $n$-th degree Taylor polynomial $T_n(x)$ is the *unique* polynomial of degree $\le n$ whose value and first $n$ derivatives match $f$ at $x = a$. (Notice Maclaurin is simply Taylor with $a = 0$.)
- **Endpoint convergence of $\ln(1 + x)$ (tested in `c25`):**
  - At $x = +1$: $1 - \frac{1}{2} + \frac{1}{3} - \cdots$ is the alternating harmonic series, which **converges** to $\ln 2$!
  - At $x = -1$: $-1 - \frac{1}{2} - \frac{1}{3} - \cdots = -\sum \frac{1}{n}$ **diverges** (harmonic series).
- **Bounding truncation error with Lagrange remainder:** $|R_n(x)| \le \dfrac{M\,|x - a|^{n+1}}{(n + 1)!}$ where $M = \max_{\xi} |f^{(n+1)}(\xi)|$ over the closed interval between $a$ and $x$. Watch the degree index carefully: for $T_2$ (degree $2$), the remainder involves the **3rd** derivative and $3! = 6$!
- **Parity memory aid:** $\sin x$ is odd $\implies$ only odd powers ($x, x^3, x^5, \dots$); $\cos x$ is even $\implies$ only even powers ($1, x^2, x^4, \dots$). And $\frac{d}{dx}(\sin x) = \cos x$ matches term by term!

## Simple Worked Example
Evaluate $\displaystyle \lim_{x \to 0} \frac{\sin x - x}{x^3}$ using Maclaurin series (instead of 3 rounds of L'Hôpital!):
1. Expand $\sin x$ up to the first term that doesn't cancel with $-x$:
   $$\sin x = x - \frac{x^3}{6} + \frac{x^5}{120} - \cdots$$
2. Subtract $x$ and divide by $x^3$:
   $$\frac{\left(x - \frac{x^3}{6} + \frac{x^5}{120} - \cdots\right) - x}{x^3} = -\frac{1}{6} + \frac{x^2}{120} - \cdots$$
3. Take $x \to 0$: all higher terms vanish, leaving $\mathbf{-\dfrac{1}{6}}$.

## Practice & Cross-Links
- **Checkpoints:** [Q13](../checkpoints/README.md#checkpoint-q13)
- **Related PYQs:** [C21](../../../Pyqs/maths/c21/README.md), [C22](../../../Pyqs/maths/c22/README.md), [C23](../../../Pyqs/maths/c23/README.md), [C24](../../../Pyqs/maths/c24/README.md), [C25](../../../Pyqs/maths/c25/README.md), [C26](../../../Pyqs/maths/c26/README.md), [C27](../../../Pyqs/maths/c27/README.md)
- **Navigation:** [← Previous](../card-18/README.md) • [All Maths Cards](../README.md) • [Next →](../card-20/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
