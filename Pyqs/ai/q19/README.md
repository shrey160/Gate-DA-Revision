# Q19: Expectimax & Utility (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part II — Minimax, Alpha–Beta Pruning ($\alpha \ge \beta$), Expectimax & Utility |
| **Question ID** | `Q19` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 5 |
| **Related Flashcard(s)** | [Card 10 — Heuristic Evaluation, Horizon Effect & Expectiminimax](../../../Flashcards/ai/card-10/README.md) |

## Question
Which transformation is guaranteed to preserve expected-utility rankings for every finite lottery?

- **A.** $a \cdot u + b$ where $a > 0$
- **B.** Every strictly increasing nonlinear transformation
- **C.** Every squaring transformation
- **D.** Multiplication by any negative constant

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A** — $a \cdot u + b$ where $a > 0$

By linearity of expectation, for any random outcome $U$ and constants $a > 0, b \in \mathbb{R}$:

$$\mathbb{E}[aU + b] = a\,\mathbb{E}[U] + b$$

Therefore, $\mathbb{E}[U_1] > \mathbb{E}[U_2] \iff \mathbb{E}[aU_1 + b] > \mathbb{E}[aU_2 + b]$ for every pair of finite lotteries.

Why the other options are incorrect:
- **B:** Strictly increasing nonlinear transforms (like $u^2$ on positive values, or $\log u$) preserve *minimax* rankings (order of individual leaves) but **do not** preserve *expectimax* rankings because they alter risk attitude. For instance, with $f(u) = u^2$, compare a sure utility of `3` vs. a 50/50 gamble on `0` and `5`: $\mathbb{E}[U] = 3 > 2.5$, yet $\mathbb{E}[U^2] = 9 < 12.5$ (ranking flips!).
- **C:** Squaring fails both for negative numbers and by convexity (as shown above).
- **D:** Multiplying by $a < 0$ reverses all rankings.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Minimax is invariant under *any* strictly increasing transform; Expectimax is invariant **only** under positive affine transforms $aU + b$ ($a > 0$).
- **Concept Card:** [Card 10 — Heuristic Evaluation, Horizon Effect & Expectiminimax](../../../Flashcards/ai/card-10/README.md)
- **Navigation:** [← Previous](../q18/README.md) • [All AI PYQs](../README.md) • [Next →](../q20/README.md)
