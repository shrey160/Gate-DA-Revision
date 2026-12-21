# Q26: Logical Equivalence (Contrapositive) (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part III — Analytical Aptitude: Syllogisms, Logic, Seating, Clocks & Calendars |
| **Question ID** | `Q26` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 11 — Deductive Logic, Syllogisms & Contrapositive Rules](../../../Flashcards/general-aptitude/card-11/README.md) |

## Question

Which statement is logically equivalent to: *"If a graph is a tree, then it has no cycles"*?

- **A.** If a graph has no cycles, then it is a tree.
- **B.** If a graph is not a tree, then it has a cycle.
- **C.** If a graph has a cycle, then it is not a tree.
- **D.** Every acyclic graph is connected.

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **C. If a graph has a cycle, then it is not a tree.**

Let $P = \text{"a graph is a tree"}$ and $Q = \text{"it has no cycles"}$. The given statement is $P \to Q$.

An implication $P \to Q$ is logically equivalent **only** to its **contrapositive** $\neg Q \to \neg P$:
- $\neg Q$: *"a graph has a cycle"*
- $\neg P$: *"it is not a tree"*
- Contrapositive: *"If a graph has a cycle, then it is not a tree."*

Why the other options are false:
- **A.** Incorrect — This is the **converse** ($Q \to P$). Counterexample: a disconnected forest has no cycles, yet is not a tree.
- **B.** Incorrect — This is the **inverse** ($\neg P \to \neg Q$). Same counterexample: a forest is not a tree, yet has no cycles.
- **D.** Incorrect — Unrelated false claim (a forest is acyclic and disconnected).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** For $P \to Q$, **only** $\neg Q \to \neg P$ (contrapositive) is equivalent; converse ($Q \to P$) and inverse ($\neg P \to \neg Q$) are classic GATE traps.
- **Concept Card:** [Card 11](../../../Flashcards/general-aptitude/card-11/README.md)
- **Navigation:** [← Previous](../q25/README.md) • [All GA PYQs](../README.md) • [Next →](../q27/README.md)
