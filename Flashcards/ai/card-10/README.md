# Card 10: Heuristic Evaluation, Horizon Effect & Expectiminimax

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M3 — Adversarial Search |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 7 |
| **Related Checkpoint(s)** | — *(see [Checkpoint Q6](../checkpoints/README.md#checkpoint-q6) for deterministic Minimax)* |
| **Cross-Subject Bridges** | Upstream: [Maths Card 03 (`maths`)](../../maths/card-03/README.md) (Expectation & Probability) |

## Front Prompt
How do real-time game agents handle deep trees, what is the **Horizon Effect**, and how does **Expectiminimax** handle dice/chance?

## Core Card Content
**Why it works:** In Chess ($b \approx 35, m \approx 80$), searching to terminal leaves is impossible. Instead, we cut off search at depth $d$ and replace exact $\text{Utility}(s)$ with a fast heuristic **Evaluation Function**:
$$\text{Eval}(s) = \sum_i w_i f_i(s) \quad (\text{e.g., weighted piece advantage})$$

- **Quiescence Search & Horizon Effect:** Stopping right in the middle of a capture exchange misleads $\text{Eval}(s)$ (the **horizon effect** — pushing an inevitable bad outcome just past the cutoff depth). **Quiescence search** extends search past cutoff until the position is *"quiet"* (no pending captures).
- **Expectiminimax (Stochastic Games, e.g., Backgammon):** Adds **Chance nodes** between MAX and MIN layers, computing expected value:
  $$\text{Expectiminimax}(s) = \sum_r P(r) \cdot \text{Expectiminimax}(\text{Result}(s, r))$$
  Unlike Minimax, Expectiminimax is **not** invariant to arbitrary monotonic transformations of utility — only **positive linear (affine) transforms $a \cdot U + b$ ($a > 0$)** preserve optimal moves!

> **Exam Trap:** In **deterministic Minimax**, *any* strictly increasing monotonic transformation of leaf utilities preserves the optimal move; in **Expectiminimax**, *only* **positive linear transformations** ($aU + b, \; a > 0$) preserve it.

## Deeper Explanation
1. **Why nonlinear monotonic transforms break Expectiminimax (proof by linearity):**
   - Linearity of expectation guarantees $\mathbb{E}[aU + b] = a\,\mathbb{E}[U] + b$. When $a > 0$, $\mathbb{E}[U_1] > \mathbb{E}[U_2] \iff \mathbb{E}[aU_1 + b] > \mathbb{E}[aU_2 + b]$!
   - A convex transform like $f(u) = u^2$ (for $u \ge 0$) or a concave one like $\sqrt{u}$ or $\log u$ changes relative risk attitudes and **can flip the ranking** of two lotteries!
2. **Pruning with Chance nodes:** Ordinary Alpha–Beta cannot prune directly across chance nodes unless terminal utilities are **bounded** inside a known finite interval $[U_{\min}, U_{\max}]$, allowing upper/lower bounds on the weighted average.
3. **Horizon Effect example in Chess:** If a player's queen is trapped and will be lost in 2 plies, a depth-limited engine may throw away a pawn with a check solely to delay the queen capture past depth $d$, falsely thinking the queen is "safe" at the leaf evaluation! Quiescence search refuses to stop during checks/captures.

## Simple Worked Example
**1. Expectiminimax computation:**
MAX chooses between:
- **Safe Move A:** Guaranteed terminal utility **`3`**.
- **Risky Move B (Chance node):** Utility `0` with probability $0.75$, utility `8` with probability $0.25$.
  $$\mathbb{E}[B] = 0.75(0) + 0.25(8) = \mathbf{2}$$
MAX picks **Safe Move A** ($3 > 2$).

**2. Nonlinear monotonic transform flips the decision!**
Now apply the strictly increasing transform $f(u) = u^2$ (for $u \ge 0$):
- Safe Move A becomes $3^2 = \mathbf{9}$.
- Risky Move B becomes $0.75(0^2) + 0.25(8^2) = 0.25(64) = \mathbf{16}$.
Now MAX wrongly picks **Risky Move B** ($16 > 9$)! By contrast, the positive affine transform $g(u) = 2u + 1$ gives $A \mapsto 7$ and $B \mapsto 0.75(1) + 0.25(17) = 5$ — preserving $A > B$!

## Practice & Cross-Links
- **Checkpoints:** *(Deterministic Minimax: [Q6](../checkpoints/README.md#checkpoint-q6))*
- **Related PYQs:** [Q18](../../../Pyqs/ai/q18/README.md), [Q19](../../../Pyqs/ai/q19/README.md), [Q15](../../../Pyqs/ai/q15/README.md)
- **Navigation:** [← Previous](../card-09/README.md) • [All AI Cards](../README.md) • [Next →](../card-11/README.md)
