# Q53: Likelihood Weighting (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part V — Rejection Sampling, Likelihood Weighting, ESS, Markov Blanket & Gibbs |
| **Question ID** | `Q53` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 21 — Approximate Inference by Sampling (Prior, Rejection, LW & Gibbs)](../../../Flashcards/ai/card-21/README.md) |

## Question
Which statements correctly describe likelihood weighting?

- **A.** Evidence variables are clamped to their observed values.
- **B.** Every non-evidence CPT probability is multiplied into the weight again.
- **C.** Non-evidence variables are sampled using their CPTs given parent assignments.
- **D.** Highly unequal weights can reduce practical estimation efficiency.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

Evaluate each statement:
- **A (Correct):** Evidence nodes are never sampled; they are fixed (clamped) to their observed values, and each contributes $P(e_i \mid \text{Pa}(e_i))$ to the sample weight.
- **B (Incorrect):** Non-evidence CPT probabilities are used *only* as the forward sampling distribution; multiplying them into $w$ would double-count them and make the estimator inconsistent (see [Q52](../q52/README.md)).
- **C (Correct):** Walking in topological order, each non-evidence node is sampled forward from its CPT conditioned on its already-assigned parents.
- **D (Correct):** When evidence lies downstream (e.g., at leaf nodes), most forward-sampled trajectories disagree with the evidence, causing **weight degeneracy** where a few samples carry nearly all weight and effective sample size (ESS) collapses.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Likelihood weighting never wastes samples by rejecting them, but downstream evidence still causes **weight degeneracy** (low ESS).
- **Concept Card:** [Card 21 — Approximate Inference by Sampling](../../../Flashcards/ai/card-21/README.md)
- **Navigation:** [← Previous](../q52/README.md) • [All AI PYQs](../README.md) • [Next →](../q54/README.md)
