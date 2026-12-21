# Card 10: Elementary Statistics, Counting & Probability (GA Level)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Roadmap Stage** | Stage 7 — Daily Parallel Drill (15 / 100 Marks) |
| **Module** | M2 — Quantitative Aptitude: Numbers, Series, Mensuration & DI |
| **Source** | `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 6 |
| **Related Checkpoint(s)** | None directly (module checkpoints: [Q4–Q8](../checkpoints/README.md#checkpoint-q4)) |
| **Cross-Subject Bridges** | Upstream foundation in [Maths Deck](../../maths/README.md) ([Card 03 — Bayes & Conditioning](../../maths/card-03/README.md)); also supports [Card 09 (DI)](../card-09/README.md) |

## Front Prompt
Recall how linear shifts affect Mean/Median/SD, plus quick GA counting & probability rules.

## Core Card Content

**Why it works:** Adding a constant $b$ shifts every data point equally (moving center measures, leaving spread untouched), while multiplying by $a$ scales **both** center and spread!

$$\text{Under } Y = aX + b: \quad \operatorname{Mean}(Y) = a\cdot \operatorname{Mean}(X) + b, \quad \operatorname{SD}(Y) = |a|\cdot \operatorname{SD}(X), \quad \operatorname{Var}(Y) = a^2\cdot \operatorname{Var}(X)$$
$$\text{Weighted Mean:} \quad \frac{n_1\bar{x}_1 + n_2\bar{x}_2}{n_1 + n_2} \qquad \Big|\qquad \text{Circular arrangements of } n \text{ items:} \quad (n - 1)! \;\; \left(\text{necklace: } \frac{(n - 1)!}{2}\right)$$

- **Skewness rule:**
  - **Right-skewed (long right tail):** $\text{Mode} < \text{Median} < \text{Mean}$.
  - **Left-skewed (long left tail):** $\text{Mean} < \text{Median} < \text{Mode}$.
  - Outliers pull the **Mean** strongly but barely move the **Median**.
- **At-least-one probability:** Always use the complement:
  $$P(\text{at least one}) = 1 - P(\text{none})$$

> **Exam Trap:** Adding a constant **$+10$** to every exam score increases the **Mean** and **Median** by $10$, but leaves **Standard Deviation** and **Variance** completely **unchanged**!

## Deeper Explanation
- **Sign of $a$ in SD:** If every value is multiplied by $-3$, the spread triples (never turns negative!) because of $|a|$ in $\operatorname{SD}(Y) = |a|\operatorname{SD}(X)$ and $a^2$ in $\operatorname{Var}(Y) = a^2\operatorname{Var}(X)$.
- **Circular vs necklace:** Fixing one object breaks rotational symmetry, giving $(n - 1)!$. A necklace/keychain can also be **flipped over** (reflection symmetry), dividing by $2$ for $n \ge 3$: $\frac{(n - 1)!}{2}$.
- **Equally weighted vs weighted mean:** Combining two classes of *different sizes* requires weighting by $n_1, n_2$ — never average $\bar{x}_1$ and $\bar{x}_2$ directly unless $n_1 = n_2$!
- **Skewness intuition:** Think of salaries — a few billionaires create a long **right tail**, pulling the **Mean** well above the typical **Median** salary.

## Simple Worked Example
1. **Linear transform:** A dataset $X$ has $\text{Mean}(X) = 60$, $\text{SD}(X) = 8$, $\text{Var}(X) = 64$. Define $Y = 1.5X + 10$.
   - $\text{Mean}(Y) = 1.5(60) + 10 = \mathbf{100}$.
   - $\text{SD}(Y) = |1.5| \times 8 = \mathbf{12}$.
   - $\text{Var}(Y) = (1.5)^2 \times 64 = 2.25 \times 64 = \mathbf{144}$ ($= 12^2$ ✓).
2. **At-least-one probability:** A fair die is rolled $3$ times. Find $P(\text{at least one } 6)$.
   $$P(\text{at least one } 6) = 1 - P(\text{no } 6\text{s}) = 1 - \left(\frac{5}{6}\right)^3 = 1 - \frac{125}{216} = \frac{91}{216}$$

## Practice & Cross-Links
- **Checkpoints:** Module M2 Checkpoints [Q4](../checkpoints/README.md#checkpoint-q4)–[Q8](../checkpoints/README.md#checkpoint-q8)
- **Related PYQs:** [Q11](../../../Pyqs/general-aptitude/q11/README.md), [Q13](../../../Pyqs/general-aptitude/q13/README.md), [Q23](../../../Pyqs/general-aptitude/q23/README.md)
- **Navigation:** [← Previous](../card-09/README.md) • [All GA Cards](../README.md) • [Next →](../card-11/README.md)
