# Card 05: Percentages, Ratios, Profit–Loss & Alligation

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Roadmap Stage** | Stage 7 — Daily Parallel Drill (15 / 100 Marks) |
| **Module** | M2 — Quantitative Aptitude: Numbers, Series, Mensuration & DI |
| **Source** | `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 4 |
| **Related Checkpoint(s)** | [Checkpoint Q4](../checkpoints/README.md#checkpoint-q4) |
| **Cross-Subject Bridges** | Powers [Card 09 (Data Interpretation)](../card-09/README.md) and weighted-average intuition in [Card 10](../card-10/README.md) |

## Front Prompt
State the successive percentage-change formula, key fraction–percentage equivalents, and the alligation (mixture) rule.

## Core Card Content

**Why it works:** Multiplying by $\left(1 + \dfrac{a}{100}\right)\left(1 + \dfrac{b}{100}\right)$ expands directly to the net percentage shortcut — saving 30 seconds on compound markup/discount and area-scaling questions!

$$\text{Successive \% change: } \quad \text{Net \%} = a + b + \frac{ab}{100}$$
$$\text{Equal } +x\% \text{ and } -x\% \text{ always gives net loss of } -\frac{x^2}{100}\%$$
$$\text{Profit \%} = \frac{\text{SP} - \text{CP}}{\text{CP}} \times 100 \qquad \text{Discount \%} = \frac{\text{MP} - \text{SP}}{\text{MP}} \times 100$$
$$\text{Alligation: } \quad \frac{Q_1}{Q_2} = \frac{C_2 - C_m}{C_m - C_1}$$

- **Must-know fractions:**
  $$\frac{1}{6} = 16.67\%, \quad \frac{1}{7} = 14.29\%, \quad \frac{1}{8} = 12.5\%, \quad \frac{1}{9} = 11.11\%, \quad \frac{1}{11} = 9.09\%, \quad \frac{1}{12} = 8.33\%$$
- **Base-flip shortcut:** If $A$ is $x\%$ more than $B$, then $B$ is $\left[\dfrac{x}{100 + x}\right] \times 100\%$ less than $A$ (e.g., $+25\%$ up requires $-20\%$ down to return to original!).

> **Exam Trap:** Profit/Loss % is **ALWAYS** calculated on **Cost Price (CP)**, while Discount % is **ALWAYS** calculated on **Marked Price (MP)** — never mix the denominators!

## Deeper Explanation
- **Why equal $+x\%$ and $-x\%$ always loses:** The second percentage acts on the *inflated* (or deflated) base, not the original base. For example, $+10\%$ then $-10\%$ gives $1.10 \times 0.90 = 0.99$, a **$-1\%$** net change.
- **3+ successive changes:** Use multipliers directly! For example, $+20\%$, $+20\%$, $-25\%$ scales as $1.2 \times 1.2 \times 0.75 = 1.08$ ($+8\%$) — cleaner than applying the 2-term formula twice.
- **Alligation intuition:** $C_m = \frac{Q_1 C_1 + Q_2 C_2}{Q_1 + Q_2}$ rearranges to $Q_1(C_m - C_1) = Q_2(C_2 - C_m)$. Make sure $C_1 < C_m < C_2$ so both differences stay positive!
- **Constant-component trick (mixtures):** When adding pure water to a milk–water mix, the **milk quantity stays constant** — lock it first instead of setting up simultaneous equations.

## Simple Worked Example
In what ratio must ₹$40$/kg rice be mixed with ₹$70$/kg rice to produce a blend worth ₹$52$/kg?

Using Alligation ($C_1 = 40$, $C_2 = 70$, $C_m = 52$):
$$\frac{Q_1}{Q_2} = \frac{C_2 - C_m}{C_m - C_1} = \frac{70 - 52}{52 - 40} = \frac{18}{12} = \frac{3}{2}$$

Sanity check: $\dfrac{3(40) + 2(70)}{3 + 2} = \dfrac{120 + 140}{5} = \dfrac{260}{5} = 52$ ₹/kg ✓.

## Practice & Cross-Links
- **Checkpoints:** [Q4](../checkpoints/README.md#checkpoint-q4)
- **Related PYQs:** [Q16](../../../Pyqs/general-aptitude/q16/README.md), [Q19](../../../Pyqs/general-aptitude/q19/README.md), [Q22](../../../Pyqs/general-aptitude/q22/README.md)
- **Navigation:** [← Previous](../card-04/README.md) • [All GA Cards](../README.md) • [Next →](../card-06/README.md)
