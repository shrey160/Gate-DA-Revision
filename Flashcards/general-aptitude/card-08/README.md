# Card 08: Mensuration, 2D/3D Geometry & Similarity Scaling

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Roadmap Stage** | Stage 7 — Daily Parallel Drill (15 / 100 Marks) |
| **Module** | M2 — Quantitative Aptitude: Numbers, Series, Mensuration & DI |
| **Source** | `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 5 |
| **Related Checkpoint(s)** | [Checkpoint Q7](../checkpoints/README.md#checkpoint-q7) |
| **Cross-Subject Bridges** | Spatial intuition connects to [Card 17 (3D Cubes & Nets)](../card-17/README.md) and [Card 18 (Projections & Assembly)](../card-18/README.md) |

## Front Prompt
Summarize high-yield 2D/3D area & volume formulas and the universal similarity scaling law.

## Core Card Content

**Why it works:** Whenever every linear dimension of any 2D or 3D shape is scaled by factor $k$, perimeter scales by **$k$**, area scales by **$k^2$**, and volume scales by **$k^3$** — no need to compute exact $\pi$ factors!

| Shape | Area / Surface Area | Volume / Key Property |
| :--- | :--- | :--- |
| **Triangle** | $\frac{1}{2}bh$; Equilateral: $\frac{\sqrt{3}}{4}a^2$; Heron: $\sqrt{s(s-a)(s-b)(s-c)}$ | Interior angles $= 180^\circ$; $n$-gon sum $= (n - 2)180^\circ$ |
| **Circle / Sector** | Area $\pi r^2$; Sector $\frac{\theta}{360^\circ}\pi r^2$; Arc $\frac{\theta}{360^\circ}2\pi r$ | Angle in semicircle $= 90^\circ$; tangent $\perp$ radius |
| **Cylinder / Cone** | Cyl CSA $2\pi rh$; Cone CSA $\pi rl$ ($l = \sqrt{r^2 + h^2}$) | Cyl $\pi r^2 h$; Cone $\frac{1}{3}\pi r^2 h$ ($\frac{1}{3}$ of cylinder!) |
| **Sphere / Hemi.** | Sphere $4\pi r^2$; Solid Hemisphere TSA $3\pi r^2$ | Sphere $\frac{4}{3}\pi r^3$; Hemi $\frac{2}{3}\pi r^3$ |

*(In Heron's formula, $s = \frac{a+b+c}{2}$ is the semi-perimeter.)*

> **Exam Trap:** For a **solid hemisphere**, Total Surface Area $= \text{curved } 2\pi r^2 + \text{flat circular base } \pi r^2 = \mathbf{3\pi r^2}$ (not $2\pi r^2$!). Also, if a cone is cut at half-height, the top mini-cone has volume $(1/2)^3 = \mathbf{1/8}$ of the original (frustum $= \mathbf{7/8}$).

## Deeper Explanation
- **Anisotropic (non-uniform) scaling:** When dimensions scale *differently* (e.g., cylinder radius $+20\%$, height $-25\%$), multiply each factor according to its exponent in the formula: $V = \pi r^2 h \implies (1.2)^2 (0.75) = 1.44 \times 0.75 = 1.08$ ($+8\%$).
- **Regular $n$-gon inscribed in a circle of radius $r$:** Splits into $n$ congruent isosceles triangles with central angle $360^\circ/n$, giving total area $= \dfrac{n}{2}r^2 \sin\!\left(\dfrac{360^\circ}{n}\right)$ (see [Q38](../../../Pyqs/general-aptitude/q38/README.md)!).
- **Frustum shortcut:** Rather than memorizing the messy frustum formula, compute $\text{Full Cone} - \text{Cut Top Mini-Cone}$ using similarity ratios!

## Simple Worked Example
A solid cone of height $12\text{ cm}$ and volume $64\text{ cm}^3$ is sliced parallel to its base at $6\text{ cm}$ from the apex.
1. Linear ratio of top mini-cone to full cone: $k = \dfrac{6}{12} = \dfrac{1}{2}$.
2. Volume of top mini-cone: $k^3 \times 64 = \left(\dfrac{1}{2}\right)^3 \times 64 = \dfrac{64}{8} = \mathbf{8\text{ cm}^3}$.
3. Volume of bottom frustum: $64 - 8 = \mathbf{56\text{ cm}^3}$ $\left(\frac{7}{8} \times 64\right)$.

## Practice & Cross-Links
- **Checkpoints:** [Q7](../checkpoints/README.md#checkpoint-q7)
- **Related PYQs:** [Q15](../../../Pyqs/general-aptitude/q15/README.md), [Q24](../../../Pyqs/general-aptitude/q24/README.md), [Q37](../../../Pyqs/general-aptitude/q37/README.md), [Q38](../../../Pyqs/general-aptitude/q38/README.md)
- **Navigation:** [← Previous](../card-07/README.md) • [All GA Cards](../README.md) • [Next →](../card-09/README.md)
