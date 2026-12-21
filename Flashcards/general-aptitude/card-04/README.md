# Card 04: Reading Comprehension & Narrative Sequencing (Para-Jumbles)

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Roadmap Stage** | Stage 7 — Daily Parallel Drill (15 / 100 Marks) |
| **Module** | M1 — Verbal Aptitude: Grammar, Vocabulary & Comprehension |
| **Source** | `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 3 |
| **Related Checkpoint(s)** | [Checkpoint Q3](../checkpoints/README.md#checkpoint-q3) |
| **Cross-Subject Bridges** | Reinforces strict entailment used in [Card 11 (Deductive Logic & Syllogisms)](../card-11/README.md) and [AI Logic](../../ai/README.md) |

## Front Prompt
How do you solve GATE Reading Comprehension inferences and sentence-ordering (para-jumble) questions rapidly?

## Core Card Content

**Why it works:** GATE RC passages are short (1–2 paragraphs) and strictly self-contained: the right answer must be **100% entailed by the text alone** — never by outside world knowledge!

- **RC Elimination Rules:** Immediately eliminate choices with **extreme absolutes** (*always, never, only, all, impossible*) unless the passage states them verbatim; reject choices that are too broad, out of scope, or reverse cause and effect.
- **Narrative Sequencing (4-step method):**
  1. **Find the independent opener** (introduces a topic/noun; no dangling *this, it, they, however, therefore*).
  2. **Lock mandatory pairs** via pronoun antecedents (*"the algorithm"* $\to$ *"it"*) and acronym introductions (full name before abbreviation).
  3. **Follow chronological & cause–effect links** (*First* $\to$ *However* $\to$ *Consequently* $\to$ *Finally*).
  4. **Cross-check against the 4 MCQ options** immediately after finding just 1–2 mandatory pairs!

> **Exam Trap:** "Inference" in GATE means **strictly implied** (deducible from the passage), NOT a plausible real-world speculation!

## Deeper Explanation
- **Strict entailment vs "sounds reasonable":** If a passage mentions *"some people developed gene mutations allowing dairy digestion"*, the statement *"milk is essential for humans"* might feel plausible in real life, yet it is **0% entailed** by the text — eliminate it instantly.
- **Weakening/Assumption questions:** In causal arguments (*"X happened, then Y happened, so X caused Y"*), the strongest weakener introduces a **simultaneous confounding cause** or reverses the causal direction.
- **Para-jumble speed hack:** Never waste time ranking all $4! = 24$ permutations! Usually locking **one mandatory pair** (e.g., `S–P` where `P` starts with *"Yet this simplicity…"*) eliminates 2–3 MCQ options in 5 seconds.

## Simple Worked Example
Order sentences P–S:
- **(P)** Because it stores precomputed prefix sums, each range query finishes in $O(1)$ time.
- **(Q)** However, updating a single array element requires rebuilding the prefix array in $O(n)$ time.
- **(R)** A Fenwick tree resolves this trade-off by supporting both operations in $O(\log n)$ time.
- **(S)** Prefix sums are a classic technique for answering repeated range-sum queries.

**4-step solve:**
1. Independent opener: **(S)** introduces *"Prefix sums"*.
2. Continuation link: **(P)** uses *"it"* (refers to prefix sums) and explains the benefit → mandatory pair **S–P**.
3. Contrast pivot: **(Q)** starts with *"However"* and introduces the weakness (*trade-off*) → **S–P–Q**.
4. Resolution: **(R)** refers to *"this trade-off"* → **S → P → Q → R**.

## Practice & Cross-Links
- **Checkpoints:** [Q3](../checkpoints/README.md#checkpoint-q3)
- **Related PYQs:** [Q02](../../../Pyqs/general-aptitude/q02/README.md), [Q08](../../../Pyqs/general-aptitude/q08/README.md), [Q09](../../../Pyqs/general-aptitude/q09/README.md)
- **Navigation:** [← Previous](../card-03/README.md) • [All GA Cards](../README.md) • [Next →](../card-05/README.md)
