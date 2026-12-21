# Card 17: Continuity, Differentiability & Leibniz Integral Rule

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M6 — Limits, L'Hôpital's Rule, Continuity & Differentiability |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 9 |
| **Related Checkpoint(s)** | [Checkpoint Q12](../checkpoints/README.md#checkpoint-q12) |
| **Cross-Subject Bridges** | Downstream: [ML](../../ml/README.md) (ReLU non-differentiability at $0$ vs smooth activations like sigmoid/tanh) |

## Front Prompt
State the conditions for continuity and differentiability, and the Leibniz rule for variable-limit integrals.

## Core Card Content
- **Continuity at $a$:**
  $$\lim_{x \to a^-} f(x) = \lim_{x \to a^+} f(x) = f(a)$$
  Types of discontinuity: **Removable** (limit exists $\neq f(a)$), **Jump** ($\text{LHL} \neq \text{RHL}$), **Infinite / Essential**.
- **Differentiability at $a$:**
  $$f'(a) = \lim_{h \to 0} \frac{f(a + h) - f(a)}{h} \text{ exists and is finite} \quad (\text{LHD} = \text{RHD})$$
  $$\text{Differentiable} \implies \text{Continuous}, \quad \text{but converse is false (e.g., } |x| \text{ at } 0\text{).}$$
- **Leibniz Integral Rule:**
  $$\frac{d}{dx} \int_{u(x)}^{v(x)} f(t)\,dt = f\big(v(x)\big)\cdot v'(x) - f\big(u(x)\big)\cdot u'(x)$$

> **Exam Trap:** **Intermediate Value Theorem (IVT):** if $f$ is continuous on $[a, b]$ and $f(a)f(b) < 0$, there is at least one root in $(a, b)$.

## Deeper Explanation
- **The classic hierarchy of smoothness:**
  - *Continuous on closed $[a, b]$* $\implies$ Bounded & attains global max/min (**Extreme Value Theorem, EVT**) + hits every value between $f(a)$ and $f(b)$ (**IVT**).
  - *Differentiable at $a$* $\implies$ Continuous at $a$, **but** $f'$ itself does *not* have to be continuous at $a$! Classic GATE counterexample (`c39`): $f(x) = x^2 \sin(1/x)$ ($f(0)=0$) is differentiable at $0$ with $f'(0) = 0$, yet $f'(x) = 2x\sin(1/x) - \cos(1/x)$ oscillates with no limit at $0$.
  - *Continuous, not differentiable:* Corners like $|x|$ (`c13`), cusps like $x^{2/3}$, vertical tangents like $x^{1/3}$, or rapid oscillations like $x\sin(1/x)$ (`c12`).
- **Piecewise differentiability trick (`c14`):** Don't jump straight to setting derivatives equal! First enforce **continuity** ($\text{LHL} = \text{RHL} = f(a)$), *then* set $\text{LHD} = \text{RHD}$.
- **Why Leibniz Rule works:** Let $F$ be an antiderivative of $f$ ($F' = f$). Then $\int_{u(x)}^{v(x)} f(t)\,dt = F(v(x)) - F(u(x))$. Differentiating by the Chain Rule immediately yields $f(v(x))v'(x) - f(u(x))u'(x)$. (If $f$ is continuous and $u, v$ are differentiable, this holds directly without ever finding $F$!)
- **Note on the two useful derivative rules in the bank:** Logarithmic differentiation $(x^x)' = x^x(\ln x + 1)$ (`c16`) and inverse derivative $(f^{-1})'(b) = 1/f'(a)$ where $f(a) = b$ (`c17`).

## Simple Worked Example
1. **Piecewise differentiability:** Let $f(x) = \begin{cases} ax + b, & x < 1 \\ x^2, & x \ge 1 \end{cases}$. Find $a, b$ so $f$ is differentiable at $x = 1$.
   - Continuity at $1$: $a(1) + b = 1^2 \implies a + b = 1$.
   - Equal derivatives at $1$: $\text{LHD} = a$, $\text{RHD} = 2(1) = 2 \implies a = 2$.
   - Substitute back: $b = 1 - 2 = -1$.
2. **Leibniz Rule:** For $g(x) = \displaystyle \int_{2x}^{x^3} \cos(t)\,dt$:
   $$g'(x) = \cos(x^3)\cdot(3x^2) - \cos(2x)\cdot(2) = 3x^2\cos(x^3) - 2\cos(2x).$$

## Practice & Cross-Links
- **Checkpoints:** [Q12](../checkpoints/README.md#checkpoint-q12)
- **Related PYQs:** [C09](../../../Pyqs/maths/c09/README.md), [C10](../../../Pyqs/maths/c10/README.md), [C11](../../../Pyqs/maths/c11/README.md), [C12](../../../Pyqs/maths/c12/README.md), [C13](../../../Pyqs/maths/c13/README.md), [C14](../../../Pyqs/maths/c14/README.md), [C15](../../../Pyqs/maths/c15/README.md), [C16](../../../Pyqs/maths/c16/README.md), [C17](../../../Pyqs/maths/c17/README.md), [C18](../../../Pyqs/maths/c18/README.md), [C39](../../../Pyqs/maths/c39/README.md)
- **Navigation:** [← Previous](../card-16/README.md) • [All Maths Cards](../README.md) • [Next →](../card-18/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
