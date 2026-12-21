# Q57: Gibbs Sampling (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part V — Rejection Sampling, Likelihood Weighting, ESS, Markov Blanket & Gibbs |
| **Question ID** | `Q57` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 19 — Markov Blanket](../../../Flashcards/ai/card-19/README.md), [Card 21 — Approximate Inference by Sampling](../../../Flashcards/ai/card-21/README.md) |

## Question
Which statements about Gibbs sampling are correct?

- **A.** Evidence variables are kept fixed.
- **B.** Consecutive samples are guaranteed independent.
- **C.** Deterministic constraints can prevent movement between support components.
- **D.** The conditional for a node uses its own CPT and the CPTs of its children.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

Evaluate each statement:
- **A (Correct):** Evidence variables are clamped to their observed values throughout the Markov chain; only non-evidence variables are resampled.
- **B (Incorrect):** Gibbs sampling is an MCMC method—each new state differs from the previous state by at most one variable, so consecutive samples are **positively autocorrelated**, NOT independent.
- **C (Correct):** Zero-probability (deterministic) regions can split the support into disconnected components, making the Markov chain **reducible** and breaking ergodicity (see [Q60](../q60/README.md)).
- **D (Correct):** The local conditional distribution $P(X_i \mid \text{MB}(X_i))$ is proportional to $P(X_i \mid \text{Pa}(X_i)) \prod_{Y \in \text{Ch}(X_i)} P(Y \mid \text{Pa}(Y))$—all other CPTs cancel during normalization.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Gibbs samples are **correlated** MCMC draws (not i.i.d.), and zero-probability deterministic constraints can trap the chain (non-ergodic).
- **Concept Card:** [Card 21 — Approximate Inference by Sampling](../../../Flashcards/ai/card-21/README.md)
- **Navigation:** [← Previous](../q56/README.md) • [All AI PYQs](../README.md) • [Next →](../q58/README.md)
