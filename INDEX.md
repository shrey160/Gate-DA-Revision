# GATE DA 2027 — Master Study Index & Concept-Connection Roadmap

> Unified navigation index for all **12 GATE DA companion PDFs**, **130 Flashcard READMEs** (+ **94 worked checkpoints**), **390 PYQ/Revision Bank READMEs**, and the **Maths Master Formula Cheatsheet**.
>
> **Exam Structure (GATE 2027 DA — IIT Madras):** 65 Questions, 100 Marks (**15 Marks General Aptitude** + **85 Marks Core DA**).
>
> For AI agents: read [AGENTS.md](./AGENTS.md) first for query routing, subject aliases, and tutoring rules.

---

## 3-Step Study Workflow

1. **CONNECT** — Trace the Topic Progression Flowchart below so you see which upstream formulas and algorithms power each downstream subject.
2. **RECALL** — Work the Flashcard Deck (`Flashcards/<subject>/card-NN/README.md`) for the active stage—master the core definitions, intuition notes, exam traps, and embedded checkpoints (`checkpoints/README.md`).
3. **DRILL** — Solve the Q&A Revision Bank (`Pyqs/<subject>/<id>/README.md`) with the `<details>` answer collapsed first, log missed traps, and advance to the next stage.

---

## Visual Study Architecture (4 Layers • Exact Order 1 → 7)

```mermaid
flowchart TD
    subgraph L1["LAYER 1 — MATHEMATICAL ENGINE"]
        M["1. Engineering Mathematics (Sections 1–3)<br/>Prob/Stats • LinAlg (SVD/Eigen) • Calc & Opt"]
    end

    subgraph L2["LAYER 2 — DATA SYSTEMS, CODE & ALGORITHMS"]
        D["2. DBMS & Warehousing (Section 5)<br/>ER, Rel. Algebra, SQL, Norm, B+ Trees, OLAP"]
        P["3. Python Programming (Section 4 — Part A)<br/>Mutability, Scoping, Slices, Recursion, Dicts"]
        DSA["4. Data Structures & Algo (Section 4 — Part B)<br/>Stacks, Heaps, Trees, Sorting, Hashing, BFS/DFS/SP"]
    end

    subgraph L3["LAYER 3 — INTELLIGENT SYSTEMS SYNTHESIS"]
        ML["5. Machine Learning (Section 6)<br/>OLS, Ridge, Logistic, LDA, NB, SVM, Trees, CV, MLP, PCA"]
        AI["6. Artificial Intelligence (Section 7)<br/>BFS/UCS/A*, Minimax, Alpha–Beta, Logic, BNs, VE, Gibbs"]
    end

    subgraph L4["LAYER 4 — EXAM EXECUTION & 15-MARK SPEED ANCHOR"]
        GA["7. General Aptitude (15 / 100 Marks — Daily Parallel Drill)<br/>Verbal • Quant • Analytical • Spatial"]
    end

    M --> D
    D --> P
    P --> DSA
    DSA --> ML
    ML --> AI
    AI --> GA

    M -. "LinAlg + Calc + Prob → ML" .-> ML
    M -. "Bayes & Prob → Bayes Nets" .-> AI
    D -. "Scaling & Data Types → ML" .-> ML
    DSA -. "BFS/DFS/Heaps → UCS & A*" .-> AI
    M -. "Counting & Prob → GA Quant" .-> GA
    AI -. "Prop/FOL Logic → GA Analyt" .-> GA
```

**Arrow Key:**
- **Solid Arrows (`1 → 7`):** Recommended study sequence—read decks and Q&A banks in this order.
- **Dashed Arrows (Concept Bridges):** High-impact dependencies where upstream tools directly reappear inside downstream exam problems.
- **Parallel Drill:** Practice 3–5 General Aptitude cards (5–10 min) daily alongside Stages 1–6.

---

## Three Core Unifying Themes

1. **Probabilistic Spine:** Maths (Bayes, Gaussians) → ML (Naive Bayes, LDA) → AI (Bayes Nets, Variable Elimination, Gibbs).
2. **Algorithmic Spine:** Python Tracing → DSA (Heaps, BFS/DFS, Dijkstra) → AI (UCS, A*, Minimax) & DBMS (B+ Trees, Hashing).
3. **Optimization & Matrix Spine:** Maths (SVD, Convexity, Gradients) → ML (OLS, Ridge, SVM, Backprop, PCA).

---

## Top 6 High-ROI Cross-Subject Bridges

| Shared Concept | Where You Learn It First | Where It Pays Off Downstream |
| :--- | :--- | :--- |
| **Eigenvalues & SVD** | [Maths — Card 13](./Flashcards/maths/card-13/README.md) & [Card 15](./Flashcards/maths/card-15/README.md) (`A = UΣVᵀ`, PSD) | [ML — Card 23](./Flashcards/ml/card-23/README.md) (PCA variance $\sigma_k^2/(n-1)$) & [Card 03](./Flashcards/ml/card-03/README.md) (Ridge invertibility $X^TX+\lambda I$) |
| **Bayes & Conditioning** | [Maths — Card 03](./Flashcards/maths/card-03/README.md) (Total Prob, Bayes, Independence) | [ML — Card 08](./Flashcards/ml/card-08/README.md) (Naive Bayes), [Card 09](./Flashcards/ml/card-09/README.md) (LDA) & [AI — Cards 17–21](./Flashcards/ai/README.md) (Bayes Nets, d-Sep, VE, Gibbs) |
| **Quantifiers & Negation** | [DBMS — Card 06](./Flashcards/dbms-warehousing/card-06/README.md) (Tuple Relational Calculus `¬∃r ¬∃t`) | [AI — Cards 14–16](./Flashcards/ai/README.md) (FOL, Skolemization, Resolution) & [GA — Card 11](./Flashcards/general-aptitude/card-11/README.md) (Syllogisms, Logic) |
| **Priority Queues & Graphs** | [Python & DSA — Cards 13, 17, 18](./Flashcards/python-dsa/README.md) (BFS, DFS, Heaps, Dijkstra) | [AI — Cards 02–09](./Flashcards/ai/README.md) (UCS, A* reopening, IDS, Minimax/Alpha–Beta trees) |
| **Scaling & Leakage** | [DBMS — Cards 16–17](./Flashcards/dbms-warehousing/card-16/README.md) (Min–Max, Z-score) | [ML — Cards 03, 07, 12, 17, 21, 23, 24](./Flashcards/ml/README.md) (kNN, Ridge, SVM, k-Means, PCA; fit scalers inside CV folds) |
| **Trees & Hash Lookups** | [DBMS — Cards 13–15](./Flashcards/dbms-warehousing/card-14/README.md) (B+ Trees) & [Python & DSA — Cards 11–15](./Flashcards/python-dsa/README.md) | [ML — Cards 13–15](./Flashcards/ml/card-13/README.md) (Decision Tree splits) & I/O vs. memory complexity questions |

---

## Master Library Lookup Table (Exact Reading Order)

| Stage | Subject (Slug) | Flashcards Deck | Checkpoints | Revision Bank (PYQs) | Original PDFs |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **1** | **Engineering Mathematics** (`maths`) — Sections 1–3 | [Flashcards/maths/](./Flashcards/maths/README.md) (21 cards) | [16 checkpoints](./Flashcards/maths/checkpoints/README.md) | [Pyqs/maths/](./Pyqs/maths/README.md) (126 Qs: `p01–p46`, `l01–l40`, `c01–c40`) + [Cheatsheet](./Pyqs/maths/cheatsheet.md) | [Flashcards PDF](./Flashcards/GATE_DA_Maths_Flashcards.pdf) • [Bank PDF](./Pyqs/GATE_DA_Maths_Revision_Bank.pdf) |
| **2** | **DBMS & Data Warehousing** (`dbms-warehousing`) — Section 5 | [Flashcards/dbms-warehousing/](./Flashcards/dbms-warehousing/README.md) (24 cards) | [16 checkpoints](./Flashcards/dbms-warehousing/checkpoints/README.md) | [Pyqs/dbms-warehousing/](./Pyqs/dbms-warehousing/README.md) (56 Qs: `q01–q56`) | [Flashcards PDF](./Flashcards/GATE_DA_DBMS_Warehousing_Flashcards.pdf) • [Bank PDF](./Pyqs/GATE_DA_DBMS_Warehousing_Revision_Bank.pdf) |
| **3–4** | **Python & Data Structures & Algo** (`python-dsa`) — Section 4 | [Flashcards/python-dsa/](./Flashcards/python-dsa/README.md) (22 cards) | [16 checkpoints](./Flashcards/python-dsa/checkpoints/README.md) | [Pyqs/python-dsa/](./Pyqs/python-dsa/README.md) (48 Qs: `q01–q48`) | [Flashcards PDF](./Flashcards/GATE_DA_Python_DSA_Flashcards.pdf) • [Bank PDF](./Pyqs/GATE_DA_Python_DSA_Revision_Bank.pdf) |
| **5** | **Machine Learning** (`ml`) — Section 6 | [Flashcards/ml/](./Flashcards/ml/README.md) (24 cards) | [16 checkpoints](./Flashcards/ml/checkpoints/README.md) | [Pyqs/ml/](./Pyqs/ml/README.md) (60 Qs: `q01–q60`) | [Flashcards PDF](./Flashcards/GATE_DA_ML_Flashcards.pdf) • [Bank PDF](./Pyqs/GATE_DA_ML_Revision_Bank.pdf) |
| **6** | **Artificial Intelligence** (`ai`) — Section 7 | [Flashcards/ai/](./Flashcards/ai/README.md) (21 cards) | [16 checkpoints](./Flashcards/ai/checkpoints/README.md) | [Pyqs/ai/](./Pyqs/ai/README.md) (60 Qs: `q01–q60`) | [Flashcards PDF](./Flashcards/GATE_DA_AI_Flashcards.pdf) • [Bank PDF](./Pyqs/GATE_DA_AI_Revision_Bank.pdf) |
| **7** | **General Aptitude** (`general-aptitude`) — 15/100 Marks | [Flashcards/general-aptitude/](./Flashcards/general-aptitude/README.md) (18 cards) | [14 checkpoints](./Flashcards/general-aptitude/checkpoints/README.md) | [Pyqs/general-aptitude/](./Pyqs/general-aptitude/README.md) (40 Qs: `q01–q40`, incl. GATE DA 2024–25 PYQs) | [Flashcards PDF](./Flashcards/GATE_DA_General_Aptitude_Flashcards.pdf) • [Bank PDF](./Pyqs/GATE_DA_General_Aptitude_Revision_Bank.pdf) |
| **—** | **Mock Tests** | — | — | Untouched raw PDFs in `Test/` | [Mock 01](./Test/GATE_DA_2027_Mock_Test_01.pdf) • [Mock 02](./Test/GATE_DA_2027_Mock_Test_02.pdf) • [Mock 03](./Test/GATE_DA_2027_Mock_Test_03.pdf) |

---

## Stage-by-Stage Quick Tips ("Master First")

1. **Maths (`maths`):** Keep [Pyqs/maths/cheatsheet.md](./Pyqs/maths/cheatsheet.md) open as a desk reference throughout ML and AI.
2. **DBMS (`dbms-warehousing`):** Distinguish `WHERE` vs. `ON` vs. `HAVING`, binary lossless check $(R_1 \cap R_2) \to R_1 \text{ or } R_2$, and B+ tree order inequalities.
3. **Python (`python-dsa`, Part A):** Trace code by drawing object references rather than guessing—GATE tests exact CPython semantics.
4. **DSA (`python-dsa`, Part B):** Memorize worst/average complexities and hand-trace priority-queue pops and BFS/DFS visit orders cleanly.
5. **Machine Learning (`ml`):** Watch loss scaling (summed vs. averaged), scaling sensitivity (Ridge, kNN, SVM, k-Means, PCA vs. scale-invariant Trees), and fold-isolated preprocessing.
6. **Artificial Intelligence (`ai`):** Goal-test UCS/A* on **pop**, master collider explaining-away, and multiply **only evidence CPTs** in Likelihood Weighting.
7. **General Aptitude (`general-aptitude`):** Run 3–5 GA cards daily alongside Stages 1–6 to lock in 13–15 fast marks in under 20 minutes on exam day.

---

*Source Roadmap: [GATE_DA_2027_Master_Index_Roadmap.pdf](./GATE_DA_2027_Master_Index_Roadmap.pdf) • Aligned to official IIT Madras GATE 2027 DA & GA Syllabi.*
