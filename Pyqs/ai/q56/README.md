# Q56: Markov Blanket (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part V — Rejection Sampling, Likelihood Weighting, ESS, Markov Blanket & Gibbs |
| **Question ID** | `Q56` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 11 |
| **Related Flashcard(s)** | [Card 19 — Markov Blanket](../../../Flashcards/ai/card-19/README.md) |

## Question
In $A \to X,\; X \to Y,\; B \to Y$ (exactly these four nodes and three arrows), which set is the Markov blanket of $X$?

- **A.** $\{A\}$
- **B.** $\{A, Y, B\}$
- **C.** $\{Y\}$ only
- **D.** The empty set

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** — $\{A, Y, B\}$

By definition, the **Markov blanket** of a node $X$ in a Bayesian Network is:

$$\text{MB}(X) = \text{Parents}(X) \cup \text{Children}(X) \cup \text{Co-parents of Children}(X)$$

Identify each component from the graph ($A \to X,\; X \to Y,\; B \to Y$):
- **Parents of $X$:** $\{A\}$
- **Children of $X$:** $\{Y\}$
- **Co-parents (other parents of $Y$):** $\{B\}$

$$\text{MB}(X) = \{A\} \cup \{Y\} \cup \{B\} = \{A, Y, B\}$$

Why the other options are incorrect:
- **A ($\{A\}$):** Omits child $Y$ and co-parent $B$.
- **C ($\{Y\}$ only):** Omits parent $A$ and co-parent $B$.
- **D ($\emptyset$):** $X$ is not isolated.

*(Why is $B$ required? Because $X \to Y \leftarrow B$ is a collider—once child $Y$ is conditioned on, $B$ becomes active and informs $X$ via explaining away!)*

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Never forget the **co-parents** (spouses) of $X$'s children when finding $\text{MB}(X)$—observing a child opens the collider path to them.
- **Concept Card:** [Card 19 — Markov Blanket](../../../Flashcards/ai/card-19/README.md)
- **Navigation:** [← Previous](../q55/README.md) • [All AI PYQs](../README.md) • [Next →](../q57/README.md)
