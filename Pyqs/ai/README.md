# Artificial Intelligence (`ai`) — 60 Q&A Revision Bank

> **Stage 6** of the [GATE DA 2027 Master Study Index & Roadmap](../../INDEX.md) • Official Syllabus: **Section 7 (Artificial Intelligence)**
>
> **60 Worked Q&A Cards (`Q01`–`Q60`)** • **MCQ / MSQ / NAT** • **5 Parts (`Part I`–`Part V`)** • Source: [`GATE_DA_AI_Revision_Bank.pdf`](../GATE_DA_AI_Revision_Bank.pdf)

---

## How to Use This Revision Bank

Cover the collapsible `<details>` **Answer & Step-by-Step Solution** section beneath each question while tracing search trees, running alpha–beta cutoffs, doing logical derivations, or computing Bayesian Network posteriors and sampling estimates. Watch carefully for stated **tie-breaking rules**, **goal-pop vs. goal-generation** stopping conditions, **quantifier scope**, and exact **normalization steps**.

- **Pair with Flashcards:** [AI Active-Recall Flashcards (`card-01`–`card-21`)](../../Flashcards/ai/README.md)
- **Drills & Checkpoints:** [16 Worked Checkpoints (`Q1`–`Q16`)](../../Flashcards/ai/checkpoints/README.md)
- **Original PDF:** [`GATE_DA_AI_Revision_Bank.pdf`](../GATE_DA_AI_Revision_Bank.pdf)

---

## Parts Overview (`Part I`–`Part V`)

| Part | Topic Coverage (GATE DA Section 7) | Question IDs | Count |
| :---: | :--- | :---: | :---: |
| **Part I** | State Spaces, BFS, UCS, Iterative Deepening, Heuristics & A\* | `Q01`–`Q14` | 14 Qs |
| **Part II** | Minimax, Alpha–Beta Pruning ($\alpha \ge \beta$), Expectimax & Utility | `Q15`–`Q20` | 6 Qs |
| **Part III** | Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization | `Q21`–`Q34` | 14 Qs |
| **Part IV** | Bayesian Networks, d-Separation, Factors & Variable Elimination | `Q35`–`Q48` | 14 Qs |
| **Part V** | Rejection Sampling, Likelihood Weighting, ESS, Markov Blanket & Gibbs | `Q49`–`Q60` | 12 Qs |

---

## High-Yield AI Rules & Classic Exam Traps

- **UCS & A\* Search:** Always goal-test on **pop**, never on generation. Admissible $h \le h^*$ + reopening gives optimal A\*; consistent $h(u) \le c(u,v) + h(v)$ never needs reopening. $\max(h_1, h_2)$ preserves both admissibility and consistency.
- **Adversarial & Expectimax:** Alpha–beta prunes on $\alpha \ge \beta$ (exact root value; pruned nodes return bounds, not necessarily exact subtree values). Expectimax rankings are preserved only under positive affine transforms $a \cdot u + b$ ($a > 0$).
- **Logic & Unification:** $KB \models q \iff (KB \land \neg q)$ is unsatisfiable. $\neg(\forall x \, \exists y \, R) \equiv \exists x \, \forall y \, \neg R$. Skolemizing $\exists y$ inside $\forall x$ requires a function $f(x)$. The occurs check rejects $x = f(x)$.
- **Bayes Nets & Sampling:** Colliders ($A \to C \leftarrow B$) open when $C$ or any descendant is observed. $\text{Markov blanket} = \{\text{parents}, \text{children}, \text{co-parents}\}$. Likelihood weight multiplies **only evidence CPTs**; $\text{ESS} = (\sum w)^2 / \sum w^2$; $\text{SE} = \sqrt{p(1-p)/N}$.

---

## Complete Question Index (`Q01`–`Q60`)

### Part I — State Spaces, BFS, UCS, Iterative Deepening, Heuristics & A\* (`Q01`–`Q14`)

| ID | Topic | Type | Related Flashcard(s) |
| :---: | :--- | :---: | :--- |
| [Q01](./q01/README.md) | State Spaces & BFS | MCQ | [Card 01 — State-Space Search & Four Evaluation Criteria](../../Flashcards/ai/card-01/README.md) |
| [Q02](./q02/README.md) | State Spaces & BFS | NAT | [Card 01 — State-Space Search & Four Evaluation Criteria](../../Flashcards/ai/card-01/README.md) |
| [Q03](./q03/README.md) | State Spaces & BFS | MCQ | [Card 02 — Master Comparison of Uninformed Search Algorithms](../../Flashcards/ai/card-02/README.md) |
| [Q04](./q04/README.md) | State Spaces & BFS | NAT | [Card 02 — Master Comparison of Uninformed Search Algorithms](../../Flashcards/ai/card-02/README.md) |
| [Q05](./q05/README.md) | UCS & Iterative Deepening | NAT | [Card 02 — Master Comparison of Uninformed Search Algorithms](../../Flashcards/ai/card-02/README.md) |
| [Q06](./q06/README.md) | UCS & Iterative Deepening | NAT | [Card 01](../../Flashcards/ai/card-01/README.md), [Card 02](../../Flashcards/ai/card-02/README.md) |
| [Q07](./q07/README.md) | UCS & Iterative Deepening | NAT | [Card 02 — Master Comparison of Uninformed Search Algorithms](../../Flashcards/ai/card-02/README.md) |
| [Q08](./q08/README.md) | UCS & Iterative Deepening | MSQ | [Card 01](../../Flashcards/ai/card-01/README.md), [Card 02](../../Flashcards/ai/card-02/README.md) |
| [Q09](./q09/README.md) | Heuristics & A\* | NAT | [Card 06 — Heuristic Dominance, Relaxed Problems & Combining Heuristics](../../Flashcards/ai/card-06/README.md) |
| [Q10](./q10/README.md) | Heuristics & A\* | MCQ | [Card 05 — Admissibility vs Consistency (Monotonicity)](../../Flashcards/ai/card-05/README.md) |
| [Q11](./q11/README.md) | Heuristics & A\* | MSQ | [Card 05](../../Flashcards/ai/card-05/README.md), [Card 06](../../Flashcards/ai/card-06/README.md) |
| [Q12](./q12/README.md) | Heuristics & A\* | NAT | [Card 04 — Greedy Best-First Search vs A\* Search](../../Flashcards/ai/card-04/README.md) |
| [Q13](./q13/README.md) | Heuristics & A\* | NAT | [Card 05 — Admissibility vs Consistency (Monotonicity)](../../Flashcards/ai/card-05/README.md) |
| [Q14](./q14/README.md) | Heuristics & A\* | MCQ | [Card 05 — Admissibility vs Consistency (Monotonicity)](../../Flashcards/ai/card-05/README.md) |

### Part II — Minimax, Alpha–Beta Pruning ($\alpha \ge \beta$), Expectimax & Utility (`Q15`–`Q20`)

| ID | Topic | Type | Related Flashcard(s) |
| :---: | :--- | :---: | :--- |
| [Q15](./q15/README.md) | Minimax & Pruning | NAT | [Card 08 — Zero-Sum Games & Minimax Algorithm](../../Flashcards/ai/card-08/README.md) |
| [Q16](./q16/README.md) | Minimax & Pruning | NAT | [Card 09 — Alpha–Beta Pruning & Move Ordering](../../Flashcards/ai/card-09/README.md) |
| [Q17](./q17/README.md) | Minimax & Pruning | MSQ | [Card 09 — Alpha–Beta Pruning & Move Ordering](../../Flashcards/ai/card-09/README.md) |
| [Q18](./q18/README.md) | Expectimax | NAT | [Card 10 — Heuristic Evaluation, Horizon Effect & Expectiminimax](../../Flashcards/ai/card-10/README.md) |
| [Q19](./q19/README.md) | Expectimax & Utility | MCQ | [Card 10 — Heuristic Evaluation, Horizon Effect & Expectiminimax](../../Flashcards/ai/card-10/README.md) |
| [Q20](./q20/README.md) | Minimax & Pruning | NAT | [Card 09 — Alpha–Beta Pruning & Move Ordering](../../Flashcards/ai/card-09/README.md) |

### Part III — Propositional Logic, CNF, Resolution, FOL, Unification & Skolemization (`Q21`–`Q34`)

| ID | Topic | Type | Related Flashcard(s) |
| :---: | :--- | :---: | :--- |
| [Q21](./q21/README.md) | Propositional Logic | MCQ | [Card 11 — Propositional Semantics](../../Flashcards/ai/card-11/README.md) |
| [Q22](./q22/README.md) | Propositional Logic | NAT | [Card 11 — Propositional Semantics](../../Flashcards/ai/card-11/README.md) |
| [Q23](./q23/README.md) | Propositional Logic | MSQ | [Card 11](../../Flashcards/ai/card-11/README.md), [Card 13](../../Flashcards/ai/card-13/README.md) |
| [Q24](./q24/README.md) | Propositional Logic | MCQ | [Card 12 — Logical Equivalences, CNF & Horn Clauses](../../Flashcards/ai/card-12/README.md) |
| [Q25](./q25/README.md) | Propositional Logic | NAT | [Card 11 — Propositional Semantics](../../Flashcards/ai/card-11/README.md) |
| [Q26](./q26/README.md) | Propositional Logic | MCQ | [Card 13 — Propositional Inference Rules & Resolution Refutation](../../Flashcards/ai/card-13/README.md) |
| [Q27](./q27/README.md) | Propositional Logic | MSQ | [Card 11](../../Flashcards/ai/card-11/README.md), [Card 12](../../Flashcards/ai/card-12/README.md), [Card 13](../../Flashcards/ai/card-13/README.md) |
| [Q28](./q28/README.md) | Predicate Logic | MCQ | [Card 14 — FOL Quantifiers, Negation & Translation Rules](../../Flashcards/ai/card-14/README.md) |
| [Q29](./q29/README.md) | Predicate Logic | NAT | [Card 14 — FOL Quantifiers, Negation & Translation Rules](../../Flashcards/ai/card-14/README.md) |
| [Q30](./q30/README.md) | Predicate Logic | MCQ | [Card 14 — FOL Quantifiers, Negation & Translation Rules](../../Flashcards/ai/card-14/README.md) |
| [Q31](./q31/README.md) | Predicate Logic | MSQ | [Card 14 — FOL Quantifiers, Negation & Translation Rules](../../Flashcards/ai/card-14/README.md) |
| [Q32](./q32/README.md) | Predicate Logic | MCQ | [Card 15 — Unification, MGU & Occurs Check](../../Flashcards/ai/card-15/README.md) |
| [Q33](./q33/README.md) | Predicate Logic | MCQ | [Card 15 — Unification, MGU & Occurs Check](../../Flashcards/ai/card-15/README.md) |
| [Q34](./q34/README.md) | Predicate Logic | MCQ | [Card 16 — FOL to CNF Conversion, Skolemization & Resolution](../../Flashcards/ai/card-16/README.md) |

### Part IV — Bayesian Networks, d-Separation, Factors & Variable Elimination (`Q35`–`Q48`)

| ID | Topic | Type | Related Flashcard(s) |
| :---: | :--- | :---: | :--- |
| [Q35](./q35/README.md) | Bayesian Networks | NAT | [Card 17 — Bayesian Networks: Factorization & Parameter Counting](../../Flashcards/ai/card-17/README.md) |
| [Q36](./q36/README.md) | Bayesian Networks | NAT | [Card 17 — Bayesian Networks: Factorization & Parameter Counting](../../Flashcards/ai/card-17/README.md) |
| [Q37](./q37/README.md) | Bayesian Networks & d-Separation | MSQ | [Card 18 — Conditional Independence & d-Separation](../../Flashcards/ai/card-18/README.md) |
| [Q38](./q38/README.md) | Bayesian Networks & d-Separation | MCQ | [Card 18 — Conditional Independence & d-Separation](../../Flashcards/ai/card-18/README.md) |
| [Q39](./q39/README.md) | Bayesian Networks | NAT | [Card 17](../../Flashcards/ai/card-17/README.md), [Card 18](../../Flashcards/ai/card-18/README.md) |
| [Q40](./q40/README.md) | Bayesian Networks & d-Separation | MCQ | [Card 18 — Conditional Independence & d-Separation](../../Flashcards/ai/card-18/README.md) |
| [Q41](./q41/README.md) | Variable Elimination | NAT | [Card 20 — Exact Inference: Enumeration vs Variable Elimination](../../Flashcards/ai/card-20/README.md) |
| [Q42](./q42/README.md) | Variable Elimination | NAT | [Card 20 — Exact Inference: Enumeration vs Variable Elimination](../../Flashcards/ai/card-20/README.md) |
| [Q43](./q43/README.md) | Variable Elimination | NAT | [Card 20 — Exact Inference: Enumeration vs Variable Elimination](../../Flashcards/ai/card-20/README.md) |
| [Q44](./q44/README.md) | Variable Elimination | NAT | [Card 20 — Exact Inference: Enumeration vs Variable Elimination](../../Flashcards/ai/card-20/README.md) |
| [Q45](./q45/README.md) | Variable Elimination | NAT | [Card 20 — Exact Inference: Enumeration vs Variable Elimination](../../Flashcards/ai/card-20/README.md) |
| [Q46](./q46/README.md) | Variable Elimination | NAT | [Card 20 — Exact Inference: Enumeration vs Variable Elimination](../../Flashcards/ai/card-20/README.md) |
| [Q47](./q47/README.md) | Variable Elimination | NAT | [Card 20 — Exact Inference: Enumeration vs Variable Elimination](../../Flashcards/ai/card-20/README.md) |
| [Q48](./q48/README.md) | Variable Elimination | MSQ | [Card 20 — Exact Inference: Enumeration vs Variable Elimination](../../Flashcards/ai/card-20/README.md) |

### Part V — Rejection Sampling, Likelihood Weighting, ESS, Markov Blanket & Gibbs (`Q49`–`Q60`)

| ID | Topic | Type | Related Flashcard(s) |
| :---: | :--- | :---: | :--- |
| [Q49](./q49/README.md) | Rejection Sampling | NAT | [Card 21 — Approximate Inference by Sampling](../../Flashcards/ai/card-21/README.md) |
| [Q50](./q50/README.md) | Rejection Sampling | NAT | [Card 21 — Approximate Inference by Sampling](../../Flashcards/ai/card-21/README.md) |
| [Q51](./q51/README.md) | Likelihood Weighting | NAT | [Card 21 — Approximate Inference by Sampling](../../Flashcards/ai/card-21/README.md) |
| [Q52](./q52/README.md) | Likelihood Weighting | NAT | [Card 21 — Approximate Inference by Sampling](../../Flashcards/ai/card-21/README.md) |
| [Q53](./q53/README.md) | Likelihood Weighting | MSQ | [Card 21 — Approximate Inference by Sampling](../../Flashcards/ai/card-21/README.md) |
| [Q54](./q54/README.md) | Effective Sample Size | NAT | [Card 21 — Approximate Inference by Sampling](../../Flashcards/ai/card-21/README.md) |
| [Q55](./q55/README.md) | Gibbs Sampling | NAT | [Card 19](../../Flashcards/ai/card-19/README.md), [Card 21](../../Flashcards/ai/card-21/README.md) |
| [Q56](./q56/README.md) | Markov Blanket | MCQ | [Card 19 — Markov Blanket](../../Flashcards/ai/card-19/README.md) |
| [Q57](./q57/README.md) | Gibbs Sampling | MSQ | [Card 19](../../Flashcards/ai/card-19/README.md), [Card 21](../../Flashcards/ai/card-21/README.md) |
| [Q58](./q58/README.md) | Sampling Error | NAT | [Card 21 — Approximate Inference by Sampling](../../Flashcards/ai/card-21/README.md) |
| [Q59](./q59/README.md) | Sampling Error | NAT | [Card 21 — Approximate Inference by Sampling](../../Flashcards/ai/card-21/README.md) |
| [Q60](./q60/README.md) | Gibbs Sampling | MCQ | [Card 21 — Approximate Inference by Sampling](../../Flashcards/ai/card-21/README.md) |

---

## Quick Links

- [AI Active-Recall Flashcards (`Flashcards/ai/README.md`)](../../Flashcards/ai/README.md)
- [AI Original Revision Bank PDF (`GATE_DA_AI_Revision_Bank.pdf`)](../GATE_DA_AI_Revision_Bank.pdf)
- [All Revision Banks (`Pyqs/README.md`)](../README.md)
- [Master Study Index & Roadmap (`INDEX.md`)](../../INDEX.md)

*Sources: Compiled from `GATE_DA_AI_Revision_Bank.pdf` (60 original GATE-style practice questions), aligned to the official IIT Madras GATE 2027 DA Syllabus (Section 7).*
