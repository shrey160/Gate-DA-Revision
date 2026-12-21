# Q38: Bayesian Networks & d-Separation (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part IV — Bayesian Networks, d-Separation, Factors & Variable Elimination |
| **Question ID** | `Q38` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 18 — Conditional Independence & d-Separation (The 3 Triples)](../../../Flashcards/ai/card-18/README.md) |

## Question
In $A \to C \leftarrow B$ and $C \to D$, which observation can open the path from $A$ to $B$ through $C$?

- **A.** Only observing an unrelated isolated node
- **B.** Observing $D$
- **C.** Removing all evidence
- **D.** Nothing can open a collider path

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B** — Observing $D$

Under the d-separation rules, a collider triple $A \to C \leftarrow B$ on an undirected path becomes **active (open)** whenever the collider node $C$ itself **or any descendant of $C$** is in the evidence set $E$.

Since $C \to D$, node $D$ is a descendant of collider $C$. Observing $D$ gives indirect information about $C$, which induces explaining-away dependence between $A$ and $B$.

Why the other options are incorrect:
- **A:** Unrelated nodes have no effect on the path through $C$.
- **C:** With no evidence on $C$ or its descendants, the collider path is **blocked**.
- **D:** Observing $C$ or any descendant (like $D$) opens the collider path.

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** A collider opens not only when the collider node itself is observed, but also when **any descendant** of the collider is observed.
- **Concept Card:** [Card 18 — Conditional Independence & d-Separation (The 3 Triples)](../../../Flashcards/ai/card-18/README.md)
- **Navigation:** [← Previous](../q37/README.md) • [All AI PYQs](../README.md) • [Next →](../q39/README.md)
