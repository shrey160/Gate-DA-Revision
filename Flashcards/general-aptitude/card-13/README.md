# Card 13: Clocks, Calendars & Seating / Direction Puzzles

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Roadmap Stage** | Stage 7 — Daily Parallel Drill (15 / 100 Marks) |
| **Module** | M3 — Analytical Aptitude: Deduction, Analogies, Clocks & Venn |
| **Source** | `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 7 |
| **Related Checkpoint(s)** | [Checkpoint Q11](../checkpoints/README.md#checkpoint-q11) |
| **Cross-Subject Bridges** | Pairs with [Card 14 (Venn & Truth-Tellers)](../card-14/README.md) and coordinate displacement in [Card 15](../card-15/README.md) |

## Front Prompt
State the exact clock-angle formula, hand-overlap frequency, and calendar odd-day rules.

## Core Card Content

**Why it works:** The minute hand sweeps **$6^\circ/\text{min}$** while the hour hand sweeps **$0.5^\circ/\text{min}$** — so the minute hand gains **$5.5^\circ/\text{min}$** relative to the hour hand!

$$\text{Angle at } H\!:\!M = |30H - 5.5M| \qquad (\text{take } 360^\circ - \theta \text{ if } > 180^\circ \text{ for smaller angle})$$
$$\text{Hands coincide every } \frac{360}{5.5} = 65\frac{5}{11}\text{ min} \to \mathbf{11\text{ times in 12 hr}} \;\; (\mathbf{22\text{ times in 24 hr}}); \quad \text{right angles } \mathbf{44\text{ times in 24 hr}}$$

- **Calendar odd days ($\bmod\ 7$):**
  - Ordinary year $= 365\text{ days} =$ **$1$ odd day**.
  - Leap year $= 366\text{ days} =$ **$2$ odd days**.
  - **Century leap-year rule:** divisible by **$400$** ($2000 =$ leap; $1900$ & $2100 =$ **NOT** leap!).
- **Circular seating:**
  - **Facing center:** left $=$ **clockwise**, right $=$ **counter-clockwise** *(reverses if facing outward!)*.
  - Always place the **most constrained pair first**.

> **Exam Trap:** Between **11:00 and 1:00**, clock hands coincide **only once** (at 12:00) — that's why it's **11 times in 12 hours**, not 12!

## Deeper Explanation
- **Right-angle frequency:** Hands sit at $90^\circ$ twice per hour normally, except between 2–4 (only 3 times, sharing 3:00) and 8–10 (only 3 times, sharing 9:00) → $22$ times in 12 hr, **$44$ times in 24 hr**.
- **Opposite ($180^\circ$) frequency:** Between 5:00 and 7:00, hands are opposite only once (at 6:00) → $11$ times in 12 hr, $22$ times in 24 hr.
- **Leap-year crossing trap:** A year contributes **$2$ odd days** only when your date interval actually **crosses Feb 29**! (For example, Jan 1, 2024 → Jan 1, 2025 crosses Feb 29, 2024, so $+2$ odd days; Mar 1, 2024 → Mar 1, 2025 does NOT, so $+1$ odd day.)
- **Direction sense tip:** Always keep running $(x, y)$ components (`East +x`, `North +y`) and finish with $\sqrt{\Delta x^2 + \Delta y^2}$ for straight-line displacement.

## Simple Worked Example
1. **Clock angle at $9\!:\!30$:**
   $$\theta = |30(9) - 5.5(30)| = |270 - 165| = \mathbf{105^\circ}$$
   *(Already $\le 180^\circ$, so $105^\circ$ is the smaller angle.)*
2. **Calendar shift:** If 1 January 2024 was a **Monday**, what day is 1 January 2025?
   - The interval crosses **Feb 29, 2024** (2024 is divisible by 4 and not a century year → leap year) → **$2$ odd days**.
   - Monday $+ 2$ days $=$ **Wednesday**.

## Practice & Cross-Links
- **Checkpoints:** [Q11](../checkpoints/README.md#checkpoint-q11)
- **Related PYQs:** [Q29](../../../Pyqs/general-aptitude/q29/README.md), [Q31](../../../Pyqs/general-aptitude/q31/README.md), [Q32](../../../Pyqs/general-aptitude/q32/README.md), [Q40](../../../Pyqs/general-aptitude/q40/README.md)
- **Navigation:** [← Previous](../card-12/README.md) • [All GA Cards](../README.md) • [Next →](../card-14/README.md)
