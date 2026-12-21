# Card 13: Propositional Inference Rules & Resolution Refutation

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M4 — Propositional Logic |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 9 |
| **Related Checkpoint(s)** | [Checkpoint Q11](../checkpoints/README.md#checkpoint-q11) |
| **Cross-Subject Bridges** | Downstream: [General Aptitude Card 11 (`general-aptitude`)](../../general-aptitude/card-11/README.md) (Deductive Reasoning) |

## Front Prompt
State **Modus Ponens**, **Modus Tollens**, and the **Resolution rule**, and explain why **Resolution Refutation** is complete.

## Core Card Content
**Why it works:** If $(A \lor L)$ and $(B \lor \neg L)$ are both true, then regardless of whether literal $L$ is True or False, at least one of $A$ or $B$ must be true! **Resolution refutation** proves $KB \models \alpha$ by assuming $\neg \alpha$ and deriving the **empty clause $\square$ (`False`)**, proving $KB \land \neg \alpha$ is unsatisfiable.

- **Resolution Rule:**
  From $(l_1 \lor \dots \lor l_k)$ and $(m_1 \lor \dots \lor m_n)$ with $l_i = \neg m_j$, infer:
  $$(l_1 \lor \dots \lor l_{i-1} \lor l_{i+1} \lor \dots \lor l_k \lor m_1 \lor \dots \lor m_{j-1} \lor m_{j+1} \lor \dots \lor m_n)$$
  *(i.e., merge both clauses, remove **one** complementary pair $l_i, m_j$, and drop duplicate literals — factoring).*
- **Modus Ponens:** $P,\; (P \to Q) \vdash Q$.
- **Modus Tollens:** $\neg Q,\; (P \to Q) \vdash \neg P$.
- **Unit Resolution:** Resolving with a single-literal (unit) clause.
- **Refutation algorithm:** Convert $KB \land \neg \alpha$ to CNF $\to$ repeatedly resolve pairs containing **exactly one** pair of complementary literals $\to$ if empty clause $\square$ appears, return `True` (entailed); if no new clauses can be derived, return `False`.
- **Completeness:** Resolution alone is **refutation-complete** (and **sound**) for **all of Propositional Logic**!

> **Exam Trap:** **NEVER cancel two pairs of complementary literals in one resolution step!** Resolving $(A \lor B)$ and $(\neg A \lor \neg B)$ yields $(B \lor \neg B)$ or $(A \lor \neg A)$ (tautologies) — **NOT** the empty clause $\square$! (Both clauses are satisfied by $A = T, B = F$!)

## Deeper Explanation
1. **Why "refutation-complete" ≠ "derives every tautology directly":** Resolution cannot derive every valid formula directly (e.g., it can't invent $P \lor \neg P$ from an empty KB), **but** whenever a set of clauses is unsatisfiable, Resolution is guaranteed to derive $\square$. Combined with the Deduction Theorem ($KB \models \alpha \iff KB \land \neg \alpha$ is unsat), this gives a complete entailment decision procedure!
2. **Factoring (removing duplicates):** After resolving $(P \lor Q)$ with $(\neg P \lor Q)$, you obtain $(Q \lor Q)$, which simplifies to the single literal $Q$. Always deduplicate literals in every resolvent.
3. **Dropping tautologies:** A clause containing both $X$ and $\neg X$ (like $B \lor \neg B$) is always True and can never help derive $\square$, so discard tautological resolvents immediately.
4. **Decidability & termination:** Because a finite propositional KB has only finitely many symbols $n$, there are only finitely many distinct non-duplicate clauses possible. Thus Propositional Resolution **always terminates** (unlike FOL Resolution — see [Card 16](../card-16/README.md)).

## Simple Worked Example
Prove $KB \models (Q \lor R)$ where $KB = \{P \lor Q,\; \neg P \lor R\}$:
- **Negate the query:** $\neg(Q \lor R) \equiv \neg Q \land \neg R$, giving unit clauses **$\{\neg Q\}$** and **$\{\neg R\}$**.
- **Clause set:**
  1. $P \lor Q$
  2. $\neg P \lor R$
  3. $\neg Q$
  4. $\neg R$
- **Resolution steps:**
  - Resolve (1) and (2) on $P$ → **(5) $Q \lor R$**
  - Resolve (5) and (3) on $Q$ → **(6) $R$**
  - Resolve (6) and (4) on $R$ → **(7) $\square$ (Empty clause!)**

**Conclusion:** $KB \land \neg(Q \lor R)$ is unsatisfiable, so **$KB \models (Q \lor R)$**!

## Practice & Cross-Links
- **Checkpoints:** [Q11](../checkpoints/README.md#checkpoint-q11)
- **Related PYQs:** [Q26](../../../Pyqs/ai/q26/README.md), [Q27](../../../Pyqs/ai/q27/README.md), [Q23](../../../Pyqs/ai/q23/README.md)
- **Navigation:** [← Previous](../card-12/README.md) • [All AI Cards](../README.md) • [Next →](../card-14/README.md)
