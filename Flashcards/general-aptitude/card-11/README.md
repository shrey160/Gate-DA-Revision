# Card 11: Deductive Logic, Syllogisms & Contrapositive Rules

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Roadmap Stage** | Stage 7 — Daily Parallel Drill (15 / 100 Marks) |
| **Module** | M3 — Analytical Aptitude: Deduction, Analogies, Clocks & Venn |
| **Source** | `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 7 |
| **Related Checkpoint(s)** | [Checkpoint Q9](../checkpoints/README.md#checkpoint-q9) |
| **Cross-Subject Bridges** | Direct bridge to [DBMS Card 06 (TRC Quantifiers)](../../dbms-warehousing/card-06/README.md) and [AI Deck (Prop/FOL Logic)](../../ai/README.md) |

## Front Prompt
How do you translate *"All"*, *"Some"*, *"No"*, and *"Only A are B"* into Venn/logic form without falling for converse traps?

## Core Card Content

**Why it works:** In deductive logic, a conclusion is valid **ONLY** if it holds in **every possible Venn diagram** consistent with the premises — if you can draw even **one counterexample diagram** where the conclusion fails, it does **NOT** logically follow!

$$\text{"All } A \text{ are } B\text{"} \equiv A \subseteq B \equiv (A \to B) \equiv (\neg B \to \neg A) \qquad \Big|\qquad \text{"Only } A \text{ are } B\text{"} \equiv \text{"All } B \text{ are } A\text{"} \; (B \subseteq A)!$$
$$\text{"Some } A \text{ are } B\text{"} \equiv A \cap B \neq \varnothing \; (\text{at least one — could even be ALL!}) \qquad \Big|\qquad \text{"No } A \text{ is } B\text{"} \equiv A \cap B = \varnothing$$

- **Valid vs Invalid inferences from *"All A are B"*:**
  - **VALID:** *"All non-$B$ are non-$A$"* (**Contrapositive**); *"Some $B$ are $A$"* (assuming $A$ is non-empty).
  - **INVALID:** *"All $B$ are $A$"* (**Converse fallacy**); *"All non-$A$ are non-$B$"* (**Inverse fallacy**).
- ***"A unless B"*:** Means $\neg B \to A$ (equivalently $A \vee B$).

> **Exam Trap:** In formal logic, *"Some $A$ are $B$"* does **NOT** imply *"Some $A$ are NOT $B$"*! It only guarantees **at least one** $A$ is $B$ (it is completely consistent with *"All $A$ are $B$"*).

## Deeper Explanation
- **The `"Only A are B"` trap:** Ordinary English flips the subject order! *"Only graduates can apply"* means if you can apply, you MUST be a graduate ($\text{Applicants} \subseteq \text{Graduates}$), **NOT** that every graduate can apply.
- **Disproving with minimal counterexamples:** For *"All $A$ are $B$"* and *"Some $B$ are $C$"*, test two extreme diagrams: (1) $C$ overlaps $B$ *outside* $A$; (2) $C$ overlaps $A$ inside $B$. Any conclusion about $A \cap C$ fails in diagram (1) and is therefore invalid!
- **Monotonicity logic:** Strictly increasing/decreasing functions are one-to-one on each monotonic interval — two distinct inputs can yield the same output only if they sit on **opposite sides of a turning point** (see [Q27](../../../Pyqs/general-aptitude/q27/README.md)).

## Simple Worked Example
Premises:
1. *"Only graduates are eligible."* $\implies E \subseteq G$ ($E \to G$).
2. *"No graduate is under 20."* $\implies G \cap U = \varnothing$.

Evaluate conclusions:
- **(I) *"All graduates are eligible."*** → **INVALID** (converse fallacy: $G$ may contain graduates who aren't eligible).
- **(II) *"No one under 20 is eligible."*** → **VALID** (since $E \subseteq G$ and $G$ is completely disjoint from $U$, $E$ must also be disjoint from $U$).

## Practice & Cross-Links
- **Checkpoints:** [Q9](../checkpoints/README.md#checkpoint-q9)
- **Related PYQs:** [Q25](../../../Pyqs/general-aptitude/q25/README.md), [Q26](../../../Pyqs/general-aptitude/q26/README.md), [Q27](../../../Pyqs/general-aptitude/q27/README.md)
- **Navigation:** [← Previous](../card-10/README.md) • [All GA Cards](../README.md) • [Next →](../card-12/README.md)
