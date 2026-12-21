# Artificial Intelligence (`ai`) — Active-Recall Flashcards

> **Stage 6** of the [GATE DA 2027 Master Study Index & Roadmap](../../INDEX.md) • Official Syllabus: **Section 7 (Artificial Intelligence)**
>
> **21 Concept & Formula Cards** • **16 Revision Checkpoints (`Q1`–`Q16`)** • **6 Syllabus Modules (`M1`–`M6`)** • Source: [`GATE_DA_AI_Flashcards.pdf`](../GATE_DA_AI_Flashcards.pdf)

---

## Syllabus Scope & How to Use This Deck

Covers all official topics in **GATE 2027 DA Section 7 (Artificial Intelligence)**:
- Informed, uninformed, and adversarial search
- Propositional and predicate (first-order) logic
- Reasoning under uncertainty (conditional independence representation, exact inference via variable elimination, and approximate inference via sampling)

**How to use this deck:** Read each card's **Front Prompt** and recall the rules, complexities, and proof/trace steps before reading **Core Card Content**. Every concept card opens with a *Why it works* intuition block before the formal mechanics and GATE traps. After mastering the cards in a module, solve the linked amber [Checkpoint Cards](./checkpoints/README.md) with their `<details>` answers collapsed, then drill the [60-Question AI Revision Bank](../../Pyqs/ai/README.md).

> **Master First Tip (Stage 6):** Goal-test **UCS** and **A\*** on **pop** (never on generation), master **collider explaining-away** ($A \to C \leftarrow B$), and multiply **only evidence CPTs** in Likelihood Weighting.

---

## Pulls Together (Upstream & Downstream Connections)

AI is the Stage 6 synthesis layer where algorithmic, logical, and probabilistic tools converge:

| Upstream / Sibling Subject | Cards | How It Powers AI (`ai`) |
| :--- | :--- | :--- |
| **Engineering Mathematics (`maths`)** | [Card 03 (`maths`)](../maths/card-03/README.md) | Total Probability, Bayes' Theorem & Conditional Independence directly underpin **Bayesian Networks, d-Separation, VE, and Sampling** (AI Cards 17–21). |
| **DBMS & Warehousing (`dbms-warehousing`)** | [Card 06 (`dbms-warehousing`)](../dbms-warehousing/card-06/README.md) | Tuple Relational Calculus quantifiers ($\neg \exists r \, \neg \exists t$) mirror **FOL Quantifiers, Negation & Skolemization** (AI Cards 14–16). |
| **Python & DSA (`python-dsa`)** | [Deck](../python-dsa/README.md) (`card-13`, `card-17`, `card-18`) | Queues, stacks, heaps/priority queues, BFS/DFS traversals, and Dijkstra's algorithm directly power **Uninformed Search, UCS, A\*, and Minimax/Alpha–Beta trees** (AI Cards 01–09). |
| **Machine Learning (`ml`)** | [Card 08 (`ml`)](../ml/card-08/README.md) & [Card 09 (`ml`)](../ml/card-09/README.md) | Naive Bayes and LDA are special cases of probabilistic graphical reasoning alongside **Bayesian Networks** (AI Cards 17–21). |
| **General Aptitude (`general-aptitude`)** | [Card 11 (`general-aptitude`)](../general-aptitude/card-11/README.md) | Downstream payoff: **Propositional & FOL Logic** (AI Cards 11–16) sharpen formal deduction, contrapositives, and syllogisms in GA Analytical. |

---

## Syllabus Module Map (`M1`–`M6`)

| Module | GATE DA Section 7 Topic Coverage | Flashcards | Checkpoints |
| :---: | :--- | :---: | :---: |
| **M1** | **Uninformed Search:** BFS, UCS, DFS, DLS, IDDFS & Bidirectional | [Cards 01–03](#complete-card-index-cards-0121) | [Q1](./checkpoints/README.md#checkpoint-q1) – [Q2](./checkpoints/README.md#checkpoint-q2) |
| **M2** | **Informed Search:** Greedy, A\*, Admissibility, Consistency & Dominance | [Cards 04–07](#complete-card-index-cards-0121) | [Q3](./checkpoints/README.md#checkpoint-q3) – [Q5](./checkpoints/README.md#checkpoint-q5) |
| **M3** | **Adversarial Search:** Minimax, Alpha–Beta Pruning & Cutoffs | [Cards 08–10](#complete-card-index-cards-0121) | [Q6](./checkpoints/README.md#checkpoint-q6) – [Q8](./checkpoints/README.md#checkpoint-q8) |
| **M4** | **Propositional Logic:** Semantics, Equivalences, CNF & Resolution | [Cards 11–13](#complete-card-index-cards-0121) | [Q9](./checkpoints/README.md#checkpoint-q9) – [Q11](./checkpoints/README.md#checkpoint-q11) |
| **M5** | **First-Order (Predicate) Logic:** Quantifiers, Unification & Skolemization | [Cards 14–16](#complete-card-index-cards-0121) | [Q12](./checkpoints/README.md#checkpoint-q12) – [Q13](./checkpoints/README.md#checkpoint-q13) |
| **M6** | **Uncertainty:** Bayesian Networks, d-Separation, VE & Sampling | [Cards 17–21](#complete-card-index-cards-0121) | [Q14](./checkpoints/README.md#checkpoint-q14) – [Q16](./checkpoints/README.md#checkpoint-q16) |

---

## Complete Card Index (`card-01`–`card-21`)

| Card | Module | Title | Key Takeaway | Checkpoint(s) |
| :---: | :---: | :--- | :--- | :---: |
| [Card 01](./card-01/README.md) | M1 | State-Space Search & Four Evaluation Criteria | Completeness, Optimality, Time, Space; Tree vs. Graph search; pop-time goal test | [Q1](./checkpoints/README.md#checkpoint-q1), [Q2](./checkpoints/README.md#checkpoint-q2) |
| [Card 02](./card-02/README.md) | M1 | Master Comparison of Uninformed Search Algorithms | BFS, UCS, DFS, DLS, IDDFS frontier, optimality, time & space table | [Q1](./checkpoints/README.md#checkpoint-q1), [Q2](./checkpoints/README.md#checkpoint-q2) |
| [Card 03](./card-03/README.md) | M1 | Bidirectional Search | $O(b^{d/2})$ speedup, explicit goal & reversibility, UCS stopping trap | — |
| [Card 04](./card-04/README.md) | M2 | Greedy Best-First Search vs A\* Search | $f(n) = h(n)$ vs. $g(n) + h(n)$; optimality & RAM bottleneck | [Q3](./checkpoints/README.md#checkpoint-q3) |
| [Card 05](./card-05/README.md) | M2 | Admissibility vs Consistency (Monotonicity) | $0 \le h(n) \le h^*(n)$ vs. $h(n) \le c(n,a,n') + h(n')$; reopening closed nodes | [Q4](./checkpoints/README.md#checkpoint-q4) |
| [Card 06](./card-06/README.md) | M2 | Heuristic Dominance, Relaxed Problems & Combining Heuristics | $h_2 \ge h_1$, Manhattan vs. Misplaced Tiles, $\max(h_1, h_2)$ vs. $h_1 + h_2$ | [Q5](./checkpoints/README.md#checkpoint-q5) |
| [Card 07](./card-07/README.md) | M2 | Memory-Bounded Search (IDA\*) & Local Search Essentials | $f$-cost DFS cutoffs, Hill Climbing pitfalls, Simulated Annealing $e^{\Delta E / T}$ | — |
| [Card 08](./card-08/README.md) | M3 | Zero-Sum Games & Minimax Algorithm | Recursive max/min, time $O(b^m)$, linear DFS space $O(bm)$ | [Q6](./checkpoints/README.md#checkpoint-q6) |
| [Card 09](./card-09/README.md) | M3 | Alpha–Beta Pruning & Move Ordering | Prune on $\alpha \ge \beta$; $O(b^{m/2})$ optimal, $O(b^{3m/4})$ random, $O(b^m)$ worst | [Q7](./checkpoints/README.md#checkpoint-q7), [Q8](./checkpoints/README.md#checkpoint-q8) |
| [Card 10](./card-10/README.md) | M3 | Heuristic Evaluation, Horizon Effect & Expectiminimax | Quiescence search; positive affine invariance $aU + b$ ($a > 0$) | — |
| [Card 11](./card-11/README.md) | M4 | Propositional Semantics: Validity, Satisfiability & Entailment | Deduction Theorem ($KB \models \alpha \iff KB \land \neg \alpha$ unsat), Sound vs. Complete | [Q9](./checkpoints/README.md#checkpoint-q9) |
| [Card 12](./card-12/README.md) | M4 | Logical Equivalences, CNF & Horn Clauses | Implication, De Morgan, distribution; Horn/Definite clauses & $O(\|KB\|)$ chaining | [Q10](./checkpoints/README.md#checkpoint-q10) |
| [Card 13](./card-13/README.md) | M4 | Propositional Inference Rules & Resolution Refutation | Single-pair cancellation, refutation completeness, deriving $\square$ | [Q11](./checkpoints/README.md#checkpoint-q11) |
| [Card 14](./card-14/README.md) | M5 | FOL Quantifiers, Negation & Translation Rules | Quantifier De Morgan, $\forall/\to$ & $\exists/\land$ pairing, quantifier order | [Q12](./checkpoints/README.md#checkpoint-q12) |
| [Card 15](./card-15/README.md) | M5 | Unification, Most General Unifier (MGU) & Occurs Check | Standardizing apart, MGU rules, rejecting $x / f(x)$ | [Q13](./checkpoints/README.md#checkpoint-q13) |
| [Card 16](./card-16/README.md) | M5 | FOL to CNF Conversion, Skolemization & FOL Resolution | 6 CNF steps, Skolem constants vs. functions, semi-decidability | — |
| [Card 17](./card-17/README.md) | M6 | Bayesian Networks: Factorization & Parameter Counting | DAG chain factorization, $2^k$ binary CPT params, Local Markov Property | [Q14](./checkpoints/README.md#checkpoint-q14) |
| [Card 18](./card-18/README.md) | M6 | Conditional Independence & d-Separation (The 3 Triples) | Chain, Fork, and Collider (explaining away & descendant activation) | [Q15](./checkpoints/README.md#checkpoint-q15) |
| [Card 19](./card-19/README.md) | M6 | Markov Blanket | $\text{Pa}(X) \cup \text{Ch}(X) \cup \text{Co-Pa}(X)$, role in Gibbs sampling | [Q15](./checkpoints/README.md#checkpoint-q15) |
| [Card 20](./card-20/README.md) | M6 | Exact Inference: Enumeration vs Variable Elimination (VE) | Pointwise product, sum-out, pruning non-ancestors, treewidth & polytrees | [Q16](./checkpoints/README.md#checkpoint-q16) |
| [Card 21](./card-21/README.md) | M6 | Approximate Inference by Sampling (Prior, Rejection, LW & Gibbs) | Rare-evidence behavior, LW weight formula, MCMC ergodicity | [Q16](./checkpoints/README.md#checkpoint-q16) |

---

## Quick Links

- [All 16 Worked Checkpoints (`Q1`–`Q16`)](./checkpoints/README.md)
- [AI 60 Q&A Revision Bank (`q01`–`q60`)](../../Pyqs/ai/README.md)
- [Original Flashcards PDF (`GATE_DA_AI_Flashcards.pdf`)](../GATE_DA_AI_Flashcards.pdf)
- [Master Study Index & Roadmap (`INDEX.md`)](../../INDEX.md)
- [All Flashcard Decks (`Flashcards/README.md`)](../README.md)

*Sources: Official GATE 2027 DA Syllabus (IIT Madras, Section 7 — Artificial Intelligence).*
