# Card 06: Powers, Exponents, Logarithms & Number Theory

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Roadmap Stage** | Stage 7 — Daily Parallel Drill (15 / 100 Marks) |
| **Module** | M2 — Quantitative Aptitude: Numbers, Series, Mensuration & DI |
| **Source** | `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 4 |
| **Related Checkpoint(s)** | [Checkpoint Q5](../checkpoints/README.md#checkpoint-q5) |
| **Cross-Subject Bridges** | Connects to $\log$ manipulation in [Maths Deck](../../maths/README.md) and modular/complexity reasoning in [Python & DSA](../../python-dsa/README.md) |

## Front Prompt
State the logarithm laws, last-digit cyclicity of powers, and fast divisibility / remainder rules.

## Core Card Content

**Why it works:** Modular arithmetic lets you reduce bases and exponents before computing: the last digit of $a^n$ depends **ONLY** on the last digit of $a$ and $n \bmod 4$ (since every digit's power cycle divides $4$!).

$$\text{Logs:} \quad \log_b(xy) = \log_b x + \log_b y \;\Big|\; \log_b(x^k) = k \log_b x \;\Big|\; \log_{b^m}(x) = \frac{1}{m}\log_b x \;\Big|\; \log_b x = \frac{\ln x}{\ln b}$$

- **Units-digit cyclicity:**
  - $0, 1, 5, 6 \to$ always the same digit (**cycle 1**).
  - $4, 9 \to$ **cycle 2** (odd/even power: $4^{\text{odd}}\to 4,\; 4^{\text{even}}\to 6$; $9^{\text{odd}}\to 9,\; 9^{\text{even}}\to 1$).
  - $2, 3, 7, 8 \to$ **cycle 4** (divide exponent by $4$; **remainder $0 \to$ use 4th power!**).
- **Divisibility shortcuts:**
  - **$3$ or $9$:** sum of digits divisible by $3$ or $9$.
  - **$4$ or $8$:** last $2$ or $3$ digits divisible by $4$ or $8$.
  - **$11$:** alternating sum of digits divisible by $11$.
- **Trailing zeros in $n!$ (Legendre):**
  $$\left\lfloor \frac{n}{5} \right\rfloor + \left\lfloor \frac{n}{25} \right\rfloor + \left\lfloor \frac{n}{125} \right\rfloor + \cdots \qquad (\text{counts factors of } 5)$$

> **Exam Trap:** Log domains require **argument $> 0$** and **base $> 0$, base $\neq 1$**! Always plug back solved roots of log equations to discard extraneous negative roots.

## Deeper Explanation
- **Remainder $0$ trap in cyclicity:** For $2^{100}$, $100 \bmod 4 = 0$. Do **NOT** evaluate $2^0 = 1$! Use the **4th** element of the cycle $(2, 4, 8, 6)$, giving **$6$**.
- **Why Legendre only counts $5$s:** A trailing zero comes from $10 = 2 \times 5$. In any factorial $n!$, factors of $2$ vastly outnumber factors of $5$, so $v_5(n!)$ is always the bottleneck.
- **Divisibility by $11$ example:** For $2728$, alternating sum is $(2 - 7 + 2 - 8) = -11$, which is divisible by $11$ ($2728 = 11 \times 248$).
- **Log base-power shortcut:** Whenever a question mixes $\log_2(x)$, $\log_4(x)$, and $\log_{16}(x)$, pull the base exponents out as $\frac{1}{2}$ and $\frac{1}{4}$ immediately — converting all terms to base $2$ in one line.

## Simple Worked Example
Find:
1. **Units digit of $3^{48}$:** Cycle of $3$ is $(3, 9, 7, 1)$ (length $4$). Since $48 \equiv 0 \pmod 4$, pick the **4th** entry → **$1$**.
2. **Trailing zeros in $30!$:**
   $$\left\lfloor \frac{30}{5} \right\rfloor + \left\lfloor \frac{30}{25} \right\rfloor + \left\lfloor \frac{30}{125} \right\rfloor = 6 + 1 + 0 = \mathbf{7}$$
3. **Solve $\log_2(x) + \log_2(x - 2) = 3$:**
   - Combine: $\log_2(x(x - 2)) = 3 \implies x^2 - 2x - 8 = 0 \implies (x - 4)(x + 2) = 0$.
   - Roots: $x = 4$ or $x = -2$. Domain requires $x > 2$, so discard $x = -2$ → **$x = 4$**.

## Practice & Cross-Links
- **Checkpoints:** [Q5](../checkpoints/README.md#checkpoint-q5)
- **Related PYQs:** [Q11](../../../Pyqs/general-aptitude/q11/README.md), [Q14](../../../Pyqs/general-aptitude/q14/README.md), [Q20](../../../Pyqs/general-aptitude/q20/README.md), [Q21](../../../Pyqs/general-aptitude/q21/README.md)
- **Navigation:** [← Previous](../card-05/README.md) • [All GA Cards](../README.md) • [Next →](../card-07/README.md)
