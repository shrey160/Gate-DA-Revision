# AGENTS.md — AI Agent Navigation & Tutoring Playbook

This repository is an **agent-ready GATE 2027 Data Science & Artificial Intelligence (DA)** revision library. Every flashcard and PYQ/revision-bank question has its own dedicated folder and `README.md` with verbatim source content, deeper explanations, worked examples, and cross-subject links.

---

## 1. Repository Architecture & Path Schema

```text
Gate-DA-revision/
├── AGENTS.md                         # This file: routing rules & tutoring protocol
├── INDEX.md                          # Master roadmap, Mermaid flowchart & cross-subject bridges
├── README.md                         # Human/GitHub project overview
├── GATE_DA_2027_Master_Index_Roadmap.pdf
├── Gate_DA_2027_Ultima.pdf           # Combined anthology (do not parse unless explicitly asked)
├── Flashcards/
│   ├── README.md                     # Deck index (Stage 1 → 7)
│   ├── GATE_DA_*_Flashcards.pdf      # Original 6 flashcard PDFs (read-only)
│   └── <subject>/
│       ├── README.md                 # Module map, card table & cross-subject links
│       ├── card-<NN>/README.md       # Zero-padded 2-digit ID (card-01 .. card-24)
│       └── checkpoints/README.md     # All embedded checkpoints (Q1–Q16 / Q1–Q14)
├── Pyqs/
│   ├── README.md                     # Revision bank index (ID conventions & counts)
│   ├── GATE_DA_*_Revision_Bank.pdf   # Original 6 revision bank PDFs (read-only)
│   └── <subject>/
│       ├── README.md                 # Part/module map & full question index
│       ├── cheatsheet.md             # (maths only) Master Formula Cheatsheet
│       └── <id>/README.md            # Lowercase ID (q01..q60; maths: p01..p46, l01..l40, c01..c40)
└── Test/                             # 3 Mock Test PDFs (untouched / read-only)
```

---

## 2. Subject Alias Map

Resolve user phrasing to the canonical `<subject>` directory slug:

| Canonical Slug | Common User Aliases | Stage | Flashcards | PYQs |
| :--- | :--- | :---: | :--- | :--- |
| `maths` | Mathematics, Math, Maths, Engineering Math, Probability, Statistics, Prob/Stats, Linear Algebra, LinAlg, Calculus, Optimization | 1 | `card-01`–`card-21` + 16 checkpoints | `p01`–`p46` (Prob/Stats), `l01`–`l40` (LinAlg), `c01`–`c40` (Calc), + `cheatsheet.md` |
| `dbms-warehousing` | DBMS, Databases, SQL, Relational Algebra, TRC, Normalization, B+ Trees, Data Warehousing, DW, Warehousing, OLAP | 2 | `card-01`–`card-24` + 16 checkpoints | `q01`–`q56` |
| `python-dsa` | Python, DSA, Data Structures, Algorithms, Algo, Sorting, Graphs, Heaps, Trees, Hashing, Complexity | 3–4 | `card-01`–`card-22` + 16 checkpoints | `q01`–`q48` |
| `ml` | ML, Machine Learning, Regression, Ridge, Logistic, kNN, Naive Bayes, LDA, SVM, Decision Trees, Bias-Variance, CV, MLP, Neural Networks, Clustering, PCA | 5 | `card-01`–`card-24` + 16 checkpoints | `q01`–`q60` |
| `ai` | AI, Artificial Intelligence, Search, BFS, UCS, A*, IDA*, Minimax, Alpha-Beta, Expectimax, Logic, FOL, CNF, Resolution, Unification, Bayesian Networks, BN, d-Separation, VE, Sampling, Gibbs | 6 | `card-01`–`card-21` + 16 checkpoints | `q01`–`q60` |
| `general-aptitude` | GA, General Aptitude, Aptitude, Verbal, Quant, Quantitative, Analytical, Spatial, Syllogisms, Cubes | 7 | `card-01`–`card-18` + 14 checkpoints | `q01`–`q40` |

---

## 3. Deterministic Query Routing Playbook

Always jump directly to the target `README.md` in 1–2 file reads instead of scanning PDFs:

| User Query Pattern | First File to Read | Follow-Up Context (if needed) |
| :--- | :--- | :--- |
| *"I can't understand card 13 of ML properly"* | `Flashcards/ml/card-13/README.md` | Linked checkpoint in `Flashcards/ml/checkpoints/README.md` and linked PYQs (`Pyqs/ml/q34/README.md`, etc.) |
| *"Explain Q28 of AI PYQs"* | `Pyqs/ai/q28/README.md` | Linked Flashcard(s) in `Flashcards/ai/card-NN/README.md` |
| *"Help with L16 in Maths"* / *"Maths P07"* / *"Calculus C28"* | `Pyqs/maths/l16/README.md` (`p07`, `c28`) | `Pyqs/maths/cheatsheet.md` and linked `Flashcards/maths/card-NN/README.md` |
| *"Quiz me on DBMS checkpoint 5"* | `Flashcards/dbms-warehousing/checkpoints/README.md` (`#checkpoint-q5`) | Corresponding concept card linked from that checkpoint |
| *"What connects to PCA?"* / *"Show me the roadmap"* | `INDEX.md` (Cross-Subject Bridges & Mermaid flowchart) | Upstream `Flashcards/maths/card-15/README.md` (SVD) & downstream `Flashcards/ml/card-23/README.md` (PCA) |
| *"List all Python/DSA cards"* | `Flashcards/python-dsa/README.md` | Individual `card-NN/README.md` files |
| *"Give me the Maths formula sheet"* | `Pyqs/maths/cheatsheet.md` | Individual Maths cards for derivations |
| *"Where are the mock tests?"* | `Test/` (3 PDFs: Mock Test 01, 02, 03) | Inform the user; `Test/` is intentionally kept as raw PDFs |

**Routing Rules:**
1. Zero-pad flashcard numbers to 2 digits (`card 5` → `card-05`).
2. Zero-pad PYQ numbers to 2 digits (`Q3` → `q03`, `P7` → `p07`, `L5` → `l05`, `C9` → `c09`).
3. If the user asks about a topic name without a card/question number (e.g., *"Explain d-separation"*), read the relevant subject's `Flashcards/<subject>/README.md` table first to locate the exact card number(s), then read those `card-NN/README.md` files.
4. For multi-concept confusion, check `INDEX.md` **Top 6 High-ROI Cross-Subject Bridges** to surface the upstream foundation card (e.g., Maths Linear Algebra / Probability / DBMS Scaling / DSA Graphs).

---

## 4. Tutoring Protocol for Agents

When answering a learner's question about a card or PYQ:
1. **Read the target `README.md` first** so your explanation stays faithful to GATE DA 2027 syllabus conventions and terminology (e.g., `log₂` in Entropy, `n - 1` vs `n` variance/covariance denominators, 0-based indexing & edge-count tree height in Python/DSA, `α ≥ β` pruning in AI).
2. **Pinpoint the confusion**: Ask/address whether the gap is the *intuition*, the *formula/derivation*, an *edge case / Exam Trap*, or *arithmetic*.
3. **Walk through the card's `Simple Worked Example`** step by step—or construct a smaller second toy example if the user is still stuck.
4. **Pull upstream prerequisites** when helpful (e.g., link to `Flashcards/maths/card-15/README.md` when tutoring SVD-based PCA or Ridge).
5. **Reinforce with active recall**: For flashcards, offer 1–2 linked PYQs from `Pyqs/<subject>/` and **do not spoil the `<details>` answer** until the user attempts it. For PYQs, guide them toward the key concept before revealing the final answer if they asked for a hint.

---

## 5. Maintenance Rules

- **Do NOT modify, rename, move, or delete** any of the 17 original PDFs or anything inside `Test/`.
- **Do NOT parse `Gate_DA_2027_Ultima.pdf`** during normal queries—it is a combined duplicate of the 12 individual PDFs plus the roadmap.
- When adding new notes, examples, or corrections, keep the folder-README convention and update the parent `README.md` and `INDEX.md` if IDs or counts change.
- Keep all cross-links **relative** (e.g., `../../../Pyqs/ml/q34/README.md`) so the repository stays portable on GitHub and locally.

---

## 6. Session Context & Future External MCP Server

When the local (gitignored) session context files are present in this workspace:

- **Files:** `context.md` (learner preferences & MCP reference), `context/state.md` (live session snapshot), and `context/logs.md` (history).
- **Session Start:** Read `context.md` and `context/state.md`, then update `context/state.md` to reflect the active focus and timestamp.
- **Session End:** Update `context/state.md` with new progress, weak areas, and next steps (**hard limit: 100 lines** — compress or prune mastered items instead of exceeding 100 lines), and **append** a dated summary entry to `context/logs.md` (**strictly append-only** — never edit or delete prior entries).
- **Privacy:** `context/` and `context.md` are listed in `.gitignore` so personal progress and private MCP deployment config stay out of the public repository. If those files do not exist in a fresh clone, skip them cleanly without creating errors.
- **External MCP Server Integration:** The companion MCP server repo [@shrey160/Gate-DA-rev-MCP](https://github.com/shrey160/Gate-DA-rev-MCP) consumes this repository's deterministic read-only paths (`INDEX.md`, `Flashcards/<subject>/card-NN/README.md`, `Flashcards/<subject>/checkpoints/README.md`, `Pyqs/<subject>/<id>/README.md`, and `Pyqs/maths/cheatsheet.md`) and pairs them with its own Postgres-backed `study_state` (≤ 100 lines) and `study_logs` (append-only) contract.
