# Card 12: Logical Equivalences, CNF & Horn Clauses

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M4 — Propositional Logic |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 8 |
| **Related Checkpoint(s)** | [Checkpoint Q10](../checkpoints/README.md#checkpoint-q10) |
| **Cross-Subject Bridges** | Downstream: [General Aptitude Card 11 (`general-aptitude`)](../../general-aptitude/card-11/README.md) (Contrapositive & Logical Equivalence) |

## Front Prompt
List the essential equivalences to convert any formula to **CNF**, and explain why **Horn clauses** allow linear-time inference.

## Core Card Content
**Why it works:** Resolution requires formulas in **Conjunctive Normal Form (CNF)** — an **AND of OR-clauses** of literals. General SAT is NP-complete, but restricting to **Horn clauses** (at most 1 positive literal per clause) drops inference time to **linear $O(n)$** via Forward or Backward Chaining!

1. **Biconditional:** $A \leftrightarrow B \equiv (A \to B) \land (B \to A)$
2. **Implication:** $A \to B \equiv \neg A \lor B$
3. **De Morgan:** $\neg(A \land B) \equiv \neg A \lor \neg B$, $\quad \neg(A \lor B) \equiv \neg A \land \neg B$
4. **Distribute $\lor$ over $\land$:** $A \lor (B \land C) \equiv (A \lor B) \land (A \lor C)$

- **Contrapositive:** $(P \to Q) \equiv (\neg Q \to \neg P)$ (**equivalent!**), whereas **Converse** ($Q \to P$) and **Inverse** ($\neg P \to \neg Q$) are **NOT** equivalent to $P \to Q$. *(Note: Converse $\equiv$ Inverse!)*
- **Horn vs Definite Clause:**
  - A **Definite clause** has **exactly 1 positive literal**: $(\neg P_1 \lor \neg P_2 \lor Q) \equiv (P_1 \land P_2) \to Q$. (Includes unit facts like $Q$ with 0 negative literals.)
  - A **Horn clause** has **at most 1 positive literal** (includes **goal/integrity clauses** with 0 positive literals, e.g., $\neg P_1 \lor \neg P_2 \equiv (P_1 \land P_2) \to \text{False}$).
- **Forward vs Backward Chaining:** Both are **sound and complete** for Definite/Horn KBs in **linear time $O(|KB|)$**. Forward is **data-driven**; Backward is **goal-driven**.

> **Exam Trap:** Distributing $\lor$ over $\land$ can cause **exponential blow-up** in CNF size in the worst case (unless auxiliary variables are introduced via **Tseitin transformation**).

## Deeper Explanation
1. **Standard 4-step propositional CNF conversion order:**
   - Eliminate $\leftrightarrow$, then eliminate $\to$.
   - Push $\neg$ inward using De Morgan's laws and double-negation elimination ($\neg\neg A \equiv A$).
   - Distribute $\lor$ over $\land$ repeatedly until the formula is a conjunction of disjunctions of literals.
2. **Why Horn clauses give $O(|KB|)$ inference:** Every definite clause has the form *"if all body atoms are True, then a single head atom must be True."* No clause ever forces a branching *OR-choice* like $A \lor B$ ("either $A$ or $B$ is true, I don't know which"). Therefore **Forward Chaining** simply maintains a queue of known-true atoms and decrements each rule's unsatisfied-premise count—each symbol and rule is processed at most once!
3. **Goal clauses in Horn KBs:** A Horn clause with 0 positive literals like $(\neg A \lor \neg B)$ lets you test consistency: if Forward Chaining derives both $A$ and $B$, the goal clause becomes falsified (contradiction).
4. **DNF vs CNF:** CNF is a conjunction of clauses (AND of ORs); DNF is a disjunction of terms (OR of ANDs). Every propositional sentence has both an equivalent CNF and an equivalent DNF.

## Simple Worked Example
Convert $P \to (Q \land R)$ into CNF:
1. Eliminate $\to$: $\neg P \lor (Q \land R)$.
2. Negation already on atoms only — skip De Morgan.
3. Distribute $\lor$ over $\land$: $(\neg P \lor Q) \land (\neg P \lor R)$.

Verify **Horn status** of the two resulting clauses:
- $(\neg P \lor Q)$ has **1** positive literal ($Q$) → **Definite & Horn** (rule $P \to Q$).
- $(\neg P \lor R)$ has **1** positive literal ($R$) → **Definite & Horn** (rule $P \to R$).

By contrast, $(\neg P \lor Q \lor R)$ has **2** positive literals → **NOT Horn!**

## Practice & Cross-Links
- **Checkpoints:** [Q10](../checkpoints/README.md#checkpoint-q10)
- **Related PYQs:** [Q24](../../../Pyqs/ai/q24/README.md), [Q27](../../../Pyqs/ai/q27/README.md), [Q21](../../../Pyqs/ai/q21/README.md), [Q23](../../../Pyqs/ai/q23/README.md)
- **Navigation:** [← Previous](../card-11/README.md) • [All AI Cards](../README.md) • [Next →](../card-13/README.md)
