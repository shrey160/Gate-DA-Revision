# Card 07: Series (AP / GP), Speed–Distance & Time–Work

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Roadmap Stage** | Stage 7 — Daily Parallel Drill (15 / 100 Marks) |
| **Module** | M2 — Quantitative Aptitude: Numbers, Series, Mensuration & DI |
| **Source** | `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 5 |
| **Related Checkpoint(s)** | [Checkpoint Q6](../checkpoints/README.md#checkpoint-q6) |
| **Cross-Subject Bridges** | Reinforces series sums used in [Python & DSA](../../python-dsa/README.md) loop-complexity analysis and [Card 12 (Number Series)](../card-12/README.md) |

## Front Prompt
Recall AP/GP sums, the harmonic-mean average speed formula, and combined work-rate shortcuts.

## Core Card Content

**Why it works:** Rates ($\text{speed} = \text{dist}/\text{time}$, $\text{work rate} = \text{work}/\text{time}$) add cleanly **ONLY** when time is fixed; when distance is fixed, *times* add, which produces the **harmonic mean**!

$$\text{AP:} \quad a_n = a + (n - 1)d, \quad S_n = \frac{n}{2}(a + a_n)$$
$$\text{GP:} \quad a_n = ar^{n-1}, \quad S_n = \frac{a(r^n - 1)}{r - 1}, \quad S_\infty = \frac{a}{1 - r} \;\; (|r| < 1)$$
$$\text{Equal-distance avg speed:} \quad v_{\text{avg}} = \frac{2v_1 v_2}{v_1 + v_2} \qquad \text{Combined work:} \quad \frac{1}{T} = \frac{1}{T_A} + \frac{1}{T_B} \;\; (\text{subtract for outlet pipes!})$$

- **Standard sums:**
  - $\sum_{k=1}^{n} k = \dfrac{n(n+1)}{2}$
  - $\sum_{k=1}^{n} k^2 = \dfrac{n(n+1)(2n+1)}{6}$
  - $\sum_{k=1}^{n} k^3 = \left[\dfrac{n(n+1)}{2}\right]^2$
  - Sum of first $n$ odd numbers $= n^2$.
- **Relative speed:** Opposite directions $\to v_1 + v_2$; Same direction $\to |v_1 - v_2|$.
- **Unit conversion:** $1\text{ m/s} = \dfrac{18}{5}\text{ km/h}$ (multiply by $\dfrac{5}{18}$ for $\text{km/h} \to \text{m/s}$).

> **Exam Trap:** Average speed for a round trip is **NEVER** $\dfrac{v_1 + v_2}{2}$ unless the two speeds were driven for **equal times**! For equal distances, it is always strictly less than the arithmetic mean (when $v_1 \neq v_2$).

## Deeper Explanation
- **Why $\frac{2v_1 v_2}{v_1 + v_2} < \frac{v_1 + v_2}{2}$:** Their difference is $\frac{(v_1 - v_2)^2}{2(v_1 + v_2)} > 0$ for $v_1 \neq v_2$. You spend *more time* at the slower speed, pulling the average downward!
- **LCM trick for Time & Work:** Instead of fractions, set total work $= \operatorname{LCM}(T_A, T_B)$. For $T_A = 12$ hr, $T_B = 18$ hr, take total work $= 36$ units → rates are $3$ and $2$ units/hr, combined $5$ units/hr.
- **Infinite GP check:** Always verify $|r| < 1$ before applying $\frac{a}{1-r}$. In interleaved series (like GATE DA 2024 Q12), split into two separate geometric series first!

## Simple Worked Example
1. **Infinite GP:** Find $1 + \frac{1}{3} + \frac{1}{9} + \cdots$
   - $a = 1$, $r = \frac{1}{3}$ ($|r| < 1$) → $S_\infty = \dfrac{1}{1 - 1/3} = \dfrac{3}{2}$.
2. **LCM Work problem:** Pipe A fills in $12$ hr, Pipe B fills in $18$ hr. Together for $4$ hr, then A closes. How much longer for B?
   - Total work $= \operatorname{LCM}(12, 18) = 36$ units. Rates: $A = 3$, $B = 2$ units/hr.
   - Work in $4$ hr $= 4 \times (3 + 2) = 20$ units. Remaining $= 16$ units.
   - Time for B $= 16 / 2 = \mathbf{8\text{ hours}}$.

## Practice & Cross-Links
- **Checkpoints:** [Q6](../checkpoints/README.md#checkpoint-q6)
- **Related PYQs:** [Q12](../../../Pyqs/general-aptitude/q12/README.md), [Q17](../../../Pyqs/general-aptitude/q17/README.md), [Q18](../../../Pyqs/general-aptitude/q18/README.md), [Q28](../../../Pyqs/general-aptitude/q28/README.md)
- **Navigation:** [← Previous](../card-06/README.md) • [All GA Cards](../README.md) • [Next →](../card-08/README.md)
