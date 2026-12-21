# Card 09: Data Interpretation (Graphs, Pie Charts & Tables)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Roadmap Stage** | Stage 7 — Daily Parallel Drill (15 / 100 Marks) |
| **Module** | M2 — Quantitative Aptitude: Numbers, Series, Mensuration & DI |
| **Source** | `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 6 |
| **Related Checkpoint(s)** | [Checkpoint Q8](../checkpoints/README.md#checkpoint-q8) |
| **Cross-Subject Bridges** | Directly builds on [Card 05 (Percentages & Ratios)](../card-05/README.md) and feeds into [Card 10 (Weighted Mean & Skewness)](../card-10/README.md) |

## Front Prompt
What are the top DI calculation shortcuts and the #1 percentage trap in GATE bar/pie-chart questions?

## Core Card Content

**Why it works:** GATE DI questions rarely require 4-digit long division — they test whether you read axis units/legends accurately, convert pie angles cleanly, and distinguish **absolute change** from **relative change**.

$$\text{Pie Sector Angle:} \quad \theta = \frac{\text{Part}}{\text{Total}} \times 360^\circ \;\; (1\% = 3.6^\circ) \qquad \Big|\qquad \text{\% Change} = \frac{\text{New} - \text{Old}}{\text{Old}} \times 100\%$$

- **Percentage-Point vs Percentage Change:** A jump from $20\%$ to $25\%$ is **$+5$ percentage points**, which is a **$+25\%$ relative increase** ($5/20$)! Always check which wording the question uses.
- **Comparing ratios across years:** In stacked bar or dual-pie charts, a *larger percentage slice of a smaller total pie* can represent a **smaller absolute value** — always verify if totals changed!

> **Exam Trap:** Watch for **non-zero $y$-axis origins**, **log-scale axes**, and **units in thousands/lakhs/crores** in axis labels — visual bar height ratios mislead when the $y$-axis doesn't start at $0$!

## Deeper Explanation
- **Rapid pie-chart arithmetic:** Memorize $1\% = 3.6^\circ$, $5\% = 18^\circ$, $10\% = 36^\circ$, $25\% = 90^\circ$. To convert $36\%$ to degrees mentally: $36 \times 3.6 = 129.6^\circ$ (or $10\% + 25\% + 1\% = 36^\circ + 90^\circ + 3.6^\circ$).
- **Estimation over exact division:** In GATE MCQs, round numerator/denominator carefully to compare fractions (e.g., $\frac{48}{195}$ vs $\frac{61}{250}$: compare against $0.25$ — first is slightly below $48.75/195$, second is $61/250 = 0.244$; calculate precisely only when options are within $\sim 1\%$).
- **Dual-pie trap:** Always write down `Absolute Value = (% slice) × (Pie Total)` before comparing across years.
- **Indian unit reminders:** $1\text{ lakh} = 10^5$, $1\text{ crore} = 10^7$. Check whether chart axes are in thousands, millions ($10^6$), lakhs, or crores!

## Simple Worked Example
A firm's total budget was **₹$200\text{ cr}$ in 2024** (R&D share $= 30\%$) and **₹$150\text{ cr}$ in 2025** (R&D share $= 36\%$).
1. **R&D percentage-point change:** $36 - 30 = \mathbf{+6\text{ percentage points}}$.
2. **Relative % change in R&D share:** $\dfrac{36 - 30}{30} \times 100\% = \mathbf{+20\%}$.
3. **Actual R&D spend:**
   - 2024: $0.30 \times 200 = \mathbf{₹60\text{ cr}}$.
   - 2025: $0.36 \times 150 = \mathbf{₹54\text{ cr}}$ (**fell** by ₹$6\text{ cr}$, or **$-10\%$**!).
4. **2025 pie angle for R&D ($36\%$):** $36 \times 3.6^\circ = \mathbf{129.6^\circ}$.

## Practice & Cross-Links
- **Checkpoints:** [Q8](../checkpoints/README.md#checkpoint-q8)
- **Related PYQs:** [Q23](../../../Pyqs/general-aptitude/q23/README.md), [Q16](../../../Pyqs/general-aptitude/q16/README.md), [Q24](../../../Pyqs/general-aptitude/q24/README.md)
- **Navigation:** [← Previous](../card-08/README.md) • [All GA Cards](../README.md) • [Next →](../card-10/README.md)
