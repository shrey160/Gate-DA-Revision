# Q37: Bayesian Networks & d-Separation (MSQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part IV — Bayesian Networks, d-Separation, Factors & Variable Elimination |
| **Question ID** | `Q37` |
| **Type** | `MSQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 18 — Conditional Independence & d-Separation (The 3 Triples)](../../../Flashcards/ai/card-18/README.md) |

## Question
Which independences are guaranteed by each isolated three-node DAG under positive-probability conditioning?

- **A.** $A \to B \to C$ implies $A \perp C \mid B$.
- **B.** $A \to B \leftarrow C$ implies $A \perp C \mid B$.
- **C.** $A \leftarrow B \to C$ implies $A \perp C \mid B$.
- **D.** $A \to B \leftarrow C$ implies $A \perp C$ without evidence.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **A, C, D**

Check the three canonical d-separation triples:

| Structure | Name | Evidence on $B$ | Status of $A$–$C$ |
| :---: | :---: | :---: | :---: |
| $A \to B \to C$ | Chain (Causal) | $B$ observed | **Blocked** ($A \perp C \mid B$) — **A is true** |
| $A \leftarrow B \to C$ | Fork (Common Cause) | $B$ observed | **Blocked** ($A \perp C \mid B$) — **C is true** |
| $A \to B \leftarrow C$ | Collider (V-structure) | $B$ **unobserved** | **Blocked** ($A \perp C$) — **D is true** |
| $A \to B \leftarrow C$ | Collider (V-structure) | $B$ observed | **Open / Active!** (explaining away) — **B is false** |

Thus, **A, C, D** are guaranteed; **B** is false because observing a collider couples its previously independent parents.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** Chains and forks **block** when the middle node is observed; colliders ($A \to B \leftarrow C$) do the exact opposite—they are blocked when unobserved and **open** when observed.
- **Concept Card:** [Card 18 — Conditional Independence & d-Separation (The 3 Triples)](../../../Flashcards/ai/card-18/README.md)
- **Navigation:** [← Previous](../q36/README.md) • [All AI PYQs](../README.md) • [Next →](../q38/README.md)
