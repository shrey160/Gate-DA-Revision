# Q25: Syllogisms & Deductions (MCQ)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Part** | Part III — Analytical Aptitude: Syllogisms, Logic, Seating, Clocks & Calendars |
| **Question ID** | `Q25` |
| **Type** | `MCQ` |
| **Source** | `GATE_DA_General_Aptitude_Revision_Bank.pdf`, Page 6 |
| **Related Flashcard(s)** | [Card 11 — Deductive Logic, Syllogisms & Contrapositive Rules](../../../Flashcards/general-aptitude/card-11/README.md) |

## Question

**Statements:**
1. All algorithms in set $S$ are deterministic.
2. Some deterministic algorithms run in linear time.

**Conclusions:**
- **I.** Some algorithms in set $S$ run in linear time.
- **II.** No algorithm in set $S$ is non-deterministic.

- **A.** Only I follows
- **B.** Only II follows
- **C.** Both I and II follow
- **D.** Neither I nor II follows

## Answer & Step-by-Step Solution

<details>
<summary>Reveal Answer & Worked Solution</summary>

**Answer:** **B. Only II follows**

Visualize with sets ($S \subseteq D$, and $D \cap L \neq \emptyset$):
- **Conclusion I** (*Some algorithms in $S$ run in linear time*): **Does NOT follow.** The overlap $D \cap L$ can lie entirely inside $D \setminus S$ (completely disjoint from $S$).
- **Conclusion II** (*No algorithm in $S$ is non-deterministic*): **Follows.** Statement (1) puts every member of $S$ inside *deterministic* ($S \subseteq D$), so $S$ contains zero non-deterministic algorithms.

Therefore:
- **A.** Incorrect (I is not guaranteed; II definitely holds).
- **B.** Correct.
- **C.** Incorrect (I can be false in a valid Venn diagram).
- **D.** Incorrect (II is a direct logical equivalent of Statement 1).

</details>

## Key Takeaway & Concept Links
- **Key Takeaway / Trap:** *"All A are B"* and *"Some B are C"* **never** guarantee *"Some A are C"* — always try drawing $A$ and $C$ disjoint inside $B$.
- **Concept Card:** [Card 11](../../../Flashcards/general-aptitude/card-11/README.md)
- **Navigation:** [← Previous](../q24/README.md) • [All GA PYQs](../README.md) • [Next →](../q26/README.md)
