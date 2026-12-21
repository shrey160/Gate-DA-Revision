# GATE DA 2027 — Agent-Ready Revision Library

A structured, Git-tracked revision repository for **GATE 2027 Data Science & Artificial Intelligence (DA)** (IIT Madras). All **12 companion study PDFs** (6 Active-Recall Flashcard Decks + 6 Q&A Revision Banks) are preserved intact **and** expanded into **520+ individual Markdown README folders** so both humans and AI coding/study agents can jump directly to any card or question in one hop.

> **Exam Overview:** 65 Questions • 100 Marks (**15 Marks General Aptitude** + **85 Marks Core DA**)
>
> **Library Totals:** **130 Flashcards** • **94 Worked Checkpoints** • **390 PYQ/Revision Questions** • **1 Maths Master Formula Cheatsheet** • **3 Mock Tests (PDF)**

---

## Quick Navigation

- **[INDEX.md](./INDEX.md)** — Master study roadmap, 4-layer Mermaid concept-connection flowchart, unifying spines, and Top 6 cross-subject bridges.
- **[AGENTS.md](./AGENTS.md)** — Operational playbook for AI agents (query routing, subject aliases, tutoring protocol).
- **[Flashcards/README.md](./Flashcards/README.md)** — All 6 active-recall flashcard decks (130 cards + 94 checkpoints).
- **[Pyqs/README.md](./Pyqs/README.md)** — All 6 worked Q&A revision banks (390 questions + Maths cheatsheet).
- **[Pyqs/maths/cheatsheet.md](./Pyqs/maths/cheatsheet.md)** — 1-page Engineering Mathematics Master Formula Cheatsheet.
- **Companion MCP Server:** [@shrey160/Gate-DA-rev-MCP](https://github.com/shrey160/Gate-DA-rev-MCP) — Remote Supabase Edge Functions MCP server with Postgres full-text search and multi-agent session state.

---

## Study Inventory (Recommended Reading Order)

| Stage | Subject | Flashcards | PYQ Revision Bank | Original PDFs |
| :---: | :--- | :---: | :---: | :--- |
| 1 | [Engineering Mathematics](./Flashcards/maths/README.md) | 21 cards + 16 checkpoints | [126 Qs (`p`/`l`/`c`) + Cheatsheet](./Pyqs/maths/README.md) | [Flashcards](./Flashcards/GATE_DA_Maths_Flashcards.pdf) • [Bank](./Pyqs/GATE_DA_Maths_Revision_Bank.pdf) |
| 2 | [DBMS & Data Warehousing](./Flashcards/dbms-warehousing/README.md) | 24 cards + 16 checkpoints | [56 Qs (`q01–q56`)](./Pyqs/dbms-warehousing/README.md) | [Flashcards](./Flashcards/GATE_DA_DBMS_Warehousing_Flashcards.pdf) • [Bank](./Pyqs/GATE_DA_DBMS_Warehousing_Revision_Bank.pdf) |
| 3–4 | [Python & DSA](./Flashcards/python-dsa/README.md) | 22 cards + 16 checkpoints | [48 Qs (`q01–q48`)](./Pyqs/python-dsa/README.md) | [Flashcards](./Flashcards/GATE_DA_Python_DSA_Flashcards.pdf) • [Bank](./Pyqs/GATE_DA_Python_DSA_Revision_Bank.pdf) |
| 5 | [Machine Learning](./Flashcards/ml/README.md) | 24 cards + 16 checkpoints | [60 Qs (`q01–q60`)](./Pyqs/ml/README.md) | [Flashcards](./Flashcards/GATE_DA_ML_Flashcards.pdf) • [Bank](./Pyqs/GATE_DA_ML_Revision_Bank.pdf) |
| 6 | [Artificial Intelligence](./Flashcards/ai/README.md) | 21 cards + 16 checkpoints | [60 Qs (`q01–q60`)](./Pyqs/ai/README.md) | [Flashcards](./Flashcards/GATE_DA_AI_Flashcards.pdf) • [Bank](./Pyqs/GATE_DA_AI_Revision_Bank.pdf) |
| 7 | [General Aptitude](./Flashcards/general-aptitude/README.md) | 18 cards + 14 checkpoints | [40 Qs (`q01–q40`)](./Pyqs/general-aptitude/README.md) | [Flashcards](./Flashcards/GATE_DA_General_Aptitude_Flashcards.pdf) • [Bank](./Pyqs/GATE_DA_General_Aptitude_Revision_Bank.pdf) |
| — | Mock Tests (`Test/`) | — | 3 raw PDFs (untouched) | [Mock 01](./Test/GATE_DA_2027_Mock_Test_01.pdf) • [Mock 02](./Test/GATE_DA_2027_Mock_Test_02.pdf) • [Mock 03](./Test/GATE_DA_2027_Mock_Test_03.pdf) |

---

## Repository Structure

```text
Gate-DA-revision/
├── AGENTS.md                         # AI agent routing & tutoring rules
├── INDEX.md                          # Roadmap, flowchart & concept bridges
├── README.md                         # You are here
├── GATE_DA_2027_Master_Index_Roadmap.pdf
├── Gate_DA_2027_Ultima.pdf           # Combined anthology PDF
├── Flashcards/
│   ├── README.md
│   ├── GATE_DA_*_Flashcards.pdf      # Original 6 flashcard PDFs
│   └── <subject>/
│       ├── README.md                 # Module map & full card index
│       ├── card-01/README.md ...     # Detailed card note + intuition + worked example
│       └── checkpoints/README.md     # All worked checkpoints for the deck
├── Pyqs/
│   ├── README.md
│   ├── GATE_DA_*_Revision_Bank.pdf   # Original 6 revision bank PDFs
│   └── <subject>/
│       ├── README.md                 # Part map & full question index
│       ├── cheatsheet.md             # (maths only) Master Formula Cheatsheet
│       └── <id>/README.md            # Question + collapsible worked solution
└── Test/                             # Mock Tests 01–03 (kept as original PDFs)
```

---

## Studying With an AI Agent

Point your AI coding/study assistant at this workspace and ask natural questions such as:
- *"I can't understand card 13 of ML properly."* → opens `Flashcards/ml/card-13/README.md` with intuition, toy example, and linked PYQs.
- *"Explain Q28 of AI PYQs step by step."* → opens `Pyqs/ai/q28/README.md`.
- *"Help me solve L16 in Maths Linear Algebra."* → opens `Pyqs/maths/l16/README.md`.
- *"Quiz me on DBMS SQL NULL traps."* → routes via `Flashcards/dbms-warehousing/README.md` and `checkpoints/README.md`.
- *"Which Maths concepts do I need before studying PCA?"* → traces the cross-subject bridge in `INDEX.md`.

Every PYQ README wraps its answer and derivation in a collapsible `<details>` block so you can attempt questions cover-and-reveal style before checking the solution.
