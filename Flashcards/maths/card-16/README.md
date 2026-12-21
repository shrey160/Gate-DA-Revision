# Card 16: Standard Limits & L'Hôpital's Rule

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M6 — Limits, L'Hôpital's Rule, Continuity & Differentiability |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 8 |
| **Related Checkpoint(s)** | [Checkpoint Q11](../checkpoints/README.md#checkpoint-q11) |
| **Cross-Subject Bridges** | Upstream to [Card 17](../card-17/README.md) (continuity & derivatives) & [Card 19](../card-19/README.md) (Taylor shortcut for limits); Downstream: [ML](../../ml/README.md) (cross-entropy / sigmoid asymptotes & L2/L1 limits) |

## Front Prompt
Recall the standard limits, indeterminate forms, L'Hôpital's rule, and the $1^\infty$ shortcut.

## Core Card Content
- **Standard limits as $x \to 0$** (radians for trig):
  $$\frac{\sin x}{x} \to 1, \qquad \frac{1 - \cos x}{x^2} \to \frac{1}{2}, \qquad \frac{e^x - 1}{x} \to 1, \qquad \frac{\ln(1 + x)}{x} \to 1$$
- **$1^\infty$ Form:** If $g(x) \to 0$ and $h(x) \to \infty$, then:
  $$\lim \big(1 + g(x)\big)^{h(x)} = \exp\!\Big(\lim g(x) \cdot h(x)\Big)$$
- **L'Hôpital's Rule:** Applies **only** to $0/0$ or $\infty/\infty$:
  $$\lim \frac{f(x)}{g(x)} = \lim \frac{f'(x)}{g'(x)}$$
  *(Rewrite $0 \cdot \infty$ or $\infty - \infty$ as fractions; take $\ln$ for $0^0$, $\infty^0$, $1^\infty$.)*
- **Existence:** $\lim_{x \to a} f(x)$ exists iff both left-hand limit (**LHL**) and right-hand limit (**RHL**) exist, are finite, and are equal.

> **Exam Trap:** Never apply L'Hôpital when the ratio is **NOT** $0/0$ or $\infty/\infty$! Always verify the form before **each** differentiation.

## Deeper Explanation
- **The 7 indeterminate forms:** $0/0$, $\infty/\infty$, $0 \cdot \infty$, $\infty - \infty$, $0^0$, $\infty^0$, $1^\infty$. Everything else is determinate! For instance, $\infty^\infty = \infty$, $0^\infty = 0$, and $1/\infty = 0$.
- **Why the $1^\infty$ shortcut works:** Take $\ln$ of $L = \lim (1 + g)^{h}$ to get $\ln L = \lim h \cdot \ln(1 + g)$. Since $g \to 0$, $\ln(1 + g) \sim g$, so $\ln L = \lim (g \cdot h) \implies L = \exp(\lim g \cdot h)$. Works for any base $f(x)^{h(x)}$ with $f \to 1, h \to \infty$ by setting $g(x) = f(x) - 1$.
- **What happens if you misuse L'Hôpital:** Consider $\lim_{x \to 1} \frac{x + 2}{x + 1}$. True value is $\frac{3}{2}$. Blindly differentiating gives $\frac{1}{1} = 1$ — completely wrong!
- **Radians always:** In GATE DA Calculus, all trig arguments are in **radians**.
- **Bonus standard limits:** $\lim_{x \to 0} \frac{\sin(kx)}{x} = k$, $\lim_{x \to 0} \frac{e^x - 1 - x}{x^2} = \frac{1}{2}$, and $\lim_{x \to \infty} \left(1 + \frac{a}{x}\right)^{bx} = e^{ab}$.

## Simple Worked Example
Evaluate **(a)** $\displaystyle \lim_{x \to \infty} \left(\frac{x + 2}{x - 1}\right)^{3x}$ and **(b)** $\displaystyle \lim_{x \to 0} \frac{\tan x - \sin x}{x^3}$.
1. **(a) Rewrite in $1 + g(x)$ form:** $\frac{x + 2}{x - 1} = 1 + \frac{3}{x - 1}$, so $g(x) = \frac{3}{x - 1} \to 0$ and $h(x) = 3x \to \infty$.
   $$\exp\!\left(\lim_{x \to \infty} \frac{3}{x - 1} \cdot 3x\right) = \exp\!\left(\lim_{x \to \infty} \frac{9x}{x - 1}\right) = e^9.$$
2. **(b) Factor & use standard limits:**
   $$\frac{\tan x - \sin x}{x^3} = \frac{\sin x (1 - \cos x)}{x^3 \cos x} = \frac{\sin x}{x} \cdot \frac{1 - \cos x}{x^2} \cdot \frac{1}{\cos x} \xrightarrow{x \to 0} 1 \cdot \frac{1}{2} \cdot 1 = \frac{1}{2}.$$

## Practice & Cross-Links
- **Checkpoints:** [Q11](../checkpoints/README.md#checkpoint-q11)
- **Related PYQs:** [C03](../../../Pyqs/maths/c03/README.md), [C04](../../../Pyqs/maths/c04/README.md), [C05](../../../Pyqs/maths/c05/README.md), [C06](../../../Pyqs/maths/c06/README.md), [C07](../../../Pyqs/maths/c07/README.md), [C08](../../../Pyqs/maths/c08/README.md)
- **Navigation:** [← Previous](../card-15/README.md) • [All Maths Cards](../README.md) • [Next →](../card-17/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
