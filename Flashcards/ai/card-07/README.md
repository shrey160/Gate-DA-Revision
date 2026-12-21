# Card 07: Memory-Bounded Search (IDA\*) & Local Search Essentials

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M2 — Informed Search |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 5 |
| **Related Checkpoint(s)** | — *(see [Checkpoint Q3](../checkpoints/README.md#checkpoint-q3) for A\* $f$-cost trace)* |
| **Cross-Subject Bridges** | Upstream: [Maths Deck](../../maths/README.md) (Optimization / Local Optima) & [Python & DSA Deck](../../python-dsa/README.md) (DFS Recursion) |

## Front Prompt
How does **IDA\*** fix A\*'s memory limit, and how does **Simulated Annealing** escape local optima in Hill Climbing?

## Core Card Content
**Why it works:** Just as IDDFS applies depth cutoffs to DFS to save memory, **IDA\* (Iterative-Deepening A\*)** runs DFS with an **$f$-cost cutoff** initialized to $h(\text{start})$, raising the cutoff each iteration to the **smallest $f$-value that exceeded the previous limit** — keeping A\*'s optimality in **$O(bd)$ linear memory**!

- **Simulated Annealing move acceptance** (for a worse move $\Delta E < 0$, assuming maximization):
  $$P(\text{accept}) = e^{\Delta E / T} \quad (T = \text{temperature})$$
- **Hill Climbing (Steepest-Ascent):** Always moves to the best neighbor ($O(1)$ space), but gets trapped in **local maxima**, **plateaus** (flat regions), and **ridges**. Fixed partially by **Random-Restart Hill Climbing**.
- **Simulated Annealing:** Always accepts improving moves ($\Delta E > 0$); accepts worse moves with probability $e^{\Delta E / T}$. High $T$ early allows broad exploration; cooling $T \to 0$ slowly turns it into greedy Hill Climbing (guaranteed global optimum if cooled slowly enough).

> **Exam Trap:** On **continuous real-valued edge weights** where every node has a distinct $f$-value, IDA\* can expand only **1 new node per iteration** — degrading to **$O(n^2)$**!

## Deeper Explanation
1. **Why IDA\* preserves optimality:** Just as A\* expands nodes in contours of constant $f(n)$, IDA\* searches contour-by-contour. If $h$ is admissible and the next cutoff is strictly the *minimum* $f$-value that exceeded the previous cutoff, IDA\* cannot skip past the optimal goal cost $C^*$.
2. **IDA\* vs. A\* trade-off:**
   - **A\*:** Stores frontier + explored set → $O(b^d)$ memory, no repeated node expansions (with consistent $h$).
   - **IDA\*:** Linear stack memory $O(bd)$ (or $O(b C^*/\varepsilon)$), trades extra re-expansions across contours for drastically smaller RAM usage.
3. **Hill Climbing failure modes:**
   - **Local maximum:** Peak lower than the global maximum; every neighbor is worse.
   - **Plateau:** Flat area (either a *flat local maximum* with no uphill exit, or a *shoulder* that eventually slopes up).
   - **Ridge:** Narrow sequence of local maxima oriented diagonally relative to the move axes, causing oscillation.
4. **Simulated Annealing temperature intuition:**
   - As **$T \to \infty$**: $\Delta E / T \to 0 \implies e^{\Delta E / T} \to 1$ (nearly random walk — escapes any local optimum!).
   - As **$T \to 0^+$**: $\Delta E / T \to -\infty \implies e^{\Delta E / T} \to 0$ (never accepts worse moves — becomes pure greedy Hill Climbing!).
   - Note: For **minimization** problems (cost $E$), a worse move has $\Delta E = E_{\text{new}} - E_{\text{cur}} > 0$, so the probability is written $e^{-\Delta E / T}$.

## Simple Worked Example
**1. IDA\* contour trace:**
Start $S$ ($h = 5$) with children $A(f = 7), B(f = 6)$. From $B$, children $C(f = 8), G(f = 7)$.
- Iteration 1 (cutoff = $5$): Expand $S(5)$; prune $A(7)$ and $B(6)$. Next cutoff = $\min(7, 6) = \mathbf{6}$.
- Iteration 2 (cutoff = $6$): Expand $S(5)$, then $B(6)$; prune $C(8), G(7)$ and $A(7)$. Next cutoff = $\min(8, 7, 7) = \mathbf{7}$.
- Iteration 3 (cutoff = $7$): Expand $S(5) \to B(6) \to G(7)$ → **Goal found with optimal cost $7$!**

**2. Simulated Annealing acceptance probability:**
Suppose a candidate move lowers objective value by $\Delta E = -2$:
- At high temperature $T = 10$: $P(\text{accept}) = e^{-2/10} = e^{-0.2} \approx \mathbf{0.819}$ (81.9% chance — bold exploration!).
- At low temperature $T = 0.5$: $P(\text{accept}) = e^{-2/0.5} = e^{-4} \approx \mathbf{0.018}$ (1.8% chance — almost strictly greedy!).

## Practice & Cross-Links
- **Checkpoints:** *(Related A\* & IDDFS checkpoints: [Q1](../checkpoints/README.md#checkpoint-q1), [Q3](../checkpoints/README.md#checkpoint-q3))*
- **Related PYQs:** [Q07](../../../Pyqs/ai/q07/README.md), [Q08](../../../Pyqs/ai/q08/README.md), [Q12](../../../Pyqs/ai/q12/README.md)
- **Navigation:** [← Previous](../card-06/README.md) • [All AI Cards](../README.md) • [Next →](../card-08/README.md)
