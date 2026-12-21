# Q40: Bayesian Networks & d-Separation (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Part** | Part IV — Bayesian Networks, d-Separation, Factors & Variable Elimination |
| **Question ID** | `Q40` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_AI_Revision_Bank.pdf`, Page 8 |
| **Related Flashcard(s)** | [Card 18 — Conditional Independence & d-Separation (The 3 Triples)](../../../Flashcards/ai/card-18/README.md) |

## Question
If a path is active under d-separation rules, what follows?

- **A.** Dependence must occur for every possible CPT assignment
- **B.** The network contains a directed cycle
- **C.** Dependence is possible, but additional parameter-specific independence may occur
- **D.** The path must contain an observed noncollider

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C** — Dependence is possible, but additional parameter-specific independence may occur

d-separation is a **sound** (graphical/structural) test for conditional independence:
- **If all paths are blocked** (d-separated) $\implies$ independence is **guaranteed** for *every* valid CPT assignment.
- **If at least one path is active** (d-connected) $\implies$ dependence is **possible** (it holds for almost all CPT assignments), *but* specific numerical parameter choices can still cancel out and produce accidental (context-specific/non-faithful) independence—e.g., all rows of a CPT being identical.

Why the other options are incorrect:
- **A:** Too strong; e.g., uniform CPTs make all variables independent even along active paths.
- **B:** Bayesian networks are DAGs by definition and never contain directed cycles.
- **D:** An active path *cannot* contain an observed noncollider (that blocks it!).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** **d-separated $\implies$ guaranteed independent**; **d-connected (active) $\implies$ dependence is possible**, NOT guaranteed for every numerical CPT.
- **Concept Card:** [Card 18 — Conditional Independence & d-Separation (The 3 Triples)](../../../Flashcards/ai/card-18/README.md)
- **Navigation:** [← Previous](../q39/README.md) • [All AI PYQs](../README.md) • [Next →](../q41/README.md)
