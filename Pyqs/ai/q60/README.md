# Q60: Gibbs Sampling (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part V — Rejection Sampling, Likelihood Weighting, ESS, Markov Blanket & Gibbs |
| **Question ID** | `Q60` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 21 — Approximate Inference by Sampling (Prior, Rejection, LW & Gibbs)](../../../Flashcards/ai/card-21/README.md) |

## Question
A binary joint distribution places probability `1/2` on $(X, Y) = (0, 0)$, `1/2` on $(1, 1)$, and `0` elsewhere. Single-site Gibbs starts at `(0, 0)`. What happens?

- **A.** It alternates deterministically between `(0, 0)` and `(1, 1)`
- **B.** It immediately draws an independent joint sample
- **C.** It stays at `(0, 0)` under single-site conditional updates
- **D.** Both variables become independent fair coins

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C** — It stays at `(0, 0)` under single-site conditional updates

Compute the single-site conditionals starting from $(X, Y) = (0, 0)$:
- **Update $X$ given $Y = 0$:** Since $P(X=1, Y=0) = 0$,
  $$P(X = 0 \mid Y = 0) = \frac{1/2}{1/2 + 0} = 1$$
  So $X$ must stay `0`.
- **Update $Y$ given $X = 0$:** Since $P(X=0, Y=1) = 0$,
  $$P(Y = 0 \mid X = 0) = \frac{1/2}{1/2 + 0} = 1$$
  So $Y$ must stay `0`.

Because moving from `(0, 0)` to `(1, 1)` requires passing through the zero-probability states `(1, 0)` or `(0, 1)`, single-site Gibbs sampling is **trapped at `(0, 0)` forever**—the Markov chain is **reducible** and fails to converge to the true distribution.

Why the other options are incorrect:
- **A:** Moving directly from `(0, 0)` to `(1, 1)` requires a simultaneous *block* update of both variables, which single-site Gibbs cannot perform.
- **B:** Single-site Gibbs updates one coordinate at a time and cannot jump across zero-probability barriers.
- **D:** $X$ and $Y$ are completely correlated (not independent).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Gibbs sampling is guaranteed to converge to the true posterior only when the chain is **ergodic** (irreducible & aperiodic); strictly positive probabilities ensure ergodicity.
- **Concept Card:** [Card 21 — Approximate Inference by Sampling](../../../Flashcards/ai/card-21/README.md)
- **Navigation:** [← Previous](../q59/README.md) • [All AI PYQs](../README.md)
