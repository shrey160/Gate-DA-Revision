# Q52: Likelihood Weighting (NAT)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part V — Rejection Sampling, Likelihood Weighting, ESS, Markov Blanket & Gibbs |
| **Question ID** | `Q52` |
| **Type** | `NAT` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 10 |
| **Related Flashcard(s)** | [Card 21 — Approximate Inference by Sampling (Prior, Rejection, LW & Gibbs)](../../../Flashcards/ai/card-21/README.md) |

## Question
In $A \to B,\; A \to C$, evidence is $b = \text{true},\; c = \text{true}$. A likelihood-weighting draw samples $a = \text{true}$. With $P(a)=0.2$, $P(b \mid a)=0.8$, $P(c \mid a)=0.6$, what sample weight is used?

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** `0.48`

In Likelihood Weighting, we iterate through nodes in topological order:
- For **non-evidence** variables ($A$): **sample** from $P(A \mid \text{Pa}(A))$; do **not** multiply into $w$.
- For **evidence** variables ($B, C$): **clamp** to the observed value and **multiply** $w \leftarrow w \times P(e_i \mid \text{Pa}(e_i))$.

Therefore:

$$w = P(b \mid a) \cdot P(c \mid a) = 0.8 \times 0.6 = 0.48$$

*(Classic trap: do **not** multiply $P(a) = 0.2$ into the weight! It was already accounted for by the proposal distribution when $A$ was sampled.)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Likelihood weight multiplies **only clamped evidence CPT probabilities** $\prod_{E_i \in E} P(e_i \mid \text{Pa}(E_i))$—never include non-evidence CPTs.
- **Concept Card:** [Card 21 — Approximate Inference by Sampling](../../../Flashcards/ai/card-21/README.md)
- **Navigation:** [← Previous](../q51/README.md) • [All AI PYQs](../README.md) • [Next →](../q53/README.md)
