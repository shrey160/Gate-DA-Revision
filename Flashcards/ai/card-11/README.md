# Card 11: Propositional Semantics: Validity, Satisfiability & Entailment

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M4 — Propositional Logic |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 8 |
| **Related Checkpoint(s)** | [Checkpoint Q9](../checkpoints/README.md#checkpoint-q9) |
| **Cross-Subject Bridges** | Downstream: [General Aptitude Card 11 (`general-aptitude`)](../../general-aptitude/card-11/README.md) (Syllogisms & Logic) |

## Front Prompt
Distinguish **Valid**, **Satisfiable**, and **Unsatisfiable** sentences, and define **Logical Entailment ($KB \models \alpha$)** via the Deduction Theorem.

## Core Card Content
**Why it works:** A **model** (world) assigns `True`/`False` to every propositional symbol ($2^n$ models for $n$ symbols). Entailment $KB \models \alpha$ means *"in every possible world where our Knowledge Base is true, $\alpha$ is forced to be true too"* ($M(KB) \subseteq M(\alpha)$).

- **Deduction Theorem:**
  $$KB \models \alpha \iff (KB \to \alpha) \text{ is Valid} \iff (KB \land \neg \alpha) \text{ is Unsatisfiable!}$$
- **Valid (Tautology):** True in **all** models (e.g., $P \lor \neg P$). Note: $\text{Valid} \implies \text{Satisfiable}$.
- **Satisfiable:** True in **at least one** model (e.g., $P \land Q$). Testing satisfiability (**SAT**) is **NP-complete**.
- **Unsatisfiable (Contradiction):** False in **all** models (e.g., $P \land \neg P$).
- **Implication truth table:** $P \to Q$ is **False ONLY when $P = \text{True}$ and $Q = \text{False}$!** If $P = \text{False}$, $P \to Q$ is vacuously **True**.

> **Exam Trap:** Distinguish **entailment** ($KB \models \alpha$, semantic truth across models) from **derivation** ($KB \vdash_i \alpha$, syntactic proof by algorithm $i$). An inference algorithm is **Sound** if $\vdash \implies \models$ (never lies) and **Complete** if $\models \implies \vdash$ (never misses a truth).

## Deeper Explanation
1. **Model-theoretic relationships between validity & satisfiability:**
   - $\phi$ is **valid** $\iff$ $\neg \phi$ is **unsatisfiable**.
   - $\phi$ is **satisfiable** $\iff$ $\neg \phi$ is **not valid**.
   - Every valid sentence is satisfiable, and every **invalid** sentence is either **contingent** (true in some models, false in others) or **unsatisfiable**.
2. **Principle of Explosion (*ex falso quodlibet*):** If $KB$ is **unsatisfiable** (contradictory), then $M(KB) = \emptyset$. Since $\emptyset \subseteq M(\alpha)$ holds vacuously for *every* formula $\alpha$, an inconsistent KB **entails every formula!**
3. **Common fallacy — Affirming the Consequent:** Knowing $P \to Q$ and $Q$ does **NOT** entail $P$! The model $(P = \text{F}, Q = \text{T})$ satisfies both $P \to Q$ and $Q$ while falsifying $P$.
4. **Truth-table checking complexity:** Model checking over $n$ propositional atoms takes $O(2^n)$ worst-case time.

## Simple Worked Example
Let $KB = \{P \lor Q,\; P \to R,\; Q \to R\}$ and query $\alpha = R$. Check $KB \models R$ by checking whether $KB \land \neg R$ is unsatisfiable:
- Set $R = \text{F}$ (to make $\neg R$ true).
- For $P \to R$ to be True with $R = \text{F}$, we **must** set $P = \text{F}$.
- For $Q \to R$ to be True with $R = \text{F}$, we **must** set $Q = \text{F}$.
- Now check $P \lor Q$: $\text{F} \lor \text{F} = \text{F}$! **Contradiction!**

Zero models satisfy $KB \land \neg R$, so **$KB \models R$**! (In fact, out of $2^3 = 8$ assignments over $P, Q, R$, only the 3 models $(T,F,T), (F,T,T), (T,T,T)$ satisfy $KB$, and in all 3 of them $R = T$.)

## Practice & Cross-Links
- **Checkpoints:** [Q9](../checkpoints/README.md#checkpoint-q9)
- **Related PYQs:** [Q21](../../../Pyqs/ai/q21/README.md), [Q22](../../../Pyqs/ai/q22/README.md), [Q23](../../../Pyqs/ai/q23/README.md), [Q25](../../../Pyqs/ai/q25/README.md), [Q27](../../../Pyqs/ai/q27/README.md)
- **Navigation:** [← Previous](../card-10/README.md) • [All AI Cards](../README.md) • [Next →](../card-12/README.md)
