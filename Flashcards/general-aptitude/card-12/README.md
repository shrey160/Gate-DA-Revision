# Card 12: Analogies, Inductive Patterns & Coding–Decoding

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Roadmap Stage** | Stage 7 — Daily Parallel Drill (15 / 100 Marks) |
| **Module** | M3 — Analytical Aptitude: Deduction, Analogies, Clocks & Venn |
| **Source** | `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 7 |
| **Related Checkpoint(s)** | None directly (module checkpoints: [Q9–Q11](../checkpoints/README.md#checkpoint-q9)) |
| **Cross-Subject Bridges** | Pairs with [Card 03 (Vocabulary & Polarity)](../card-03/README.md) and [Card 07 (AP/GP Series)](../card-07/README.md) |

## Front Prompt
What systematic checklist solves verbal analogies and number/letter series quickly?

## Core Card Content

**Why it works:** Verbal analogies hinge on forming a **precise bridge sentence** linking Pair 1 (preserving exact part-of-speech and direction $A \to B$), then testing which option fits the exact same bridge.

- **Common GATE analogy bridges:**
  - Synonym / Antonym
  - Degree / Intensity (*warm : scorching*)
  - Part-to-Whole
  - Worker-to-Tool
  - Cause-to-Effect
  - Study-of (*-logy*)
  - Function / Purpose
- **Number-series hierarchy (check in order):**
  1. **1st & 2nd differences** (AP / quadratic)
  2. **Ratios / alternating $\times a \pm b$**
  3. **Squares / cubes $\pm$ offset** ($n^2 \pm 1$, $n^3 - n$)
  4. **Primes** ($2, 3, 5, 7, 11, 13, 17, 19, 23$)
  5. **Two interleaved series** (odd vs even positions)
- **Letter-position anchor (`EJOTY`):**
  $$E = 5, \quad J = 10, \quad O = 15, \quad T = 20, \quad Y = 25$$
  Opposite letter pair sums to **$27$** ($A + Z = 1 + 26 = 27$).

> **Exam Trap:** Always verify **directionality** in analogies! If Pair 1 is *Tool : Worker*, eliminate *Worker : Tool* even if the semantic relationship matches.

## Deeper Explanation
- **Tightening the bridge sentence:** Too vague: *"A book is related to a library."* Too broad to distinguish distractors! Tight bridge: *"A **book** is stored and borrowed from a **library**."* Also verify part-of-speech (`Noun : Noun`, `Verb : Adjective`, etc.).
- **Spotting interleaved series fast:** If numbers jump up and down (e.g., `2, 10, 4, 8, 6, 6, ?`), immediately inspect odd positions (`2, 4, 6`) and even positions (`10, 8, 6`) separately.
- **Coding–decoding tip:** Convert words to numbers using `EJOTY` immediately; common ciphers are constant Caesar shifts ($+k$), reverse-letter mirror ($27 - x$), or alternating $+k / -k$ shifts.

## Simple Worked Example
1. **Number series:** `2, 5, 10, 17, 26, ___`
   - Check 1st differences: $+3, +5, +7, +9$ (odd numbers increasing by $+2$ → 2nd difference is constant $+2$).
   - Next difference $= +11 \implies 26 + 11 = \mathbf{37}$.
   - Closed-form check: $n^2 + 1$ for $n = 1, 2, 3, 4, 5, 6 \implies 6^2 + 1 = \mathbf{37}$ ✓.
2. **Verbal analogy:** `Scalpel : Surgeon :: Hammer : ______`
   - Bridge sentence: *"A **Scalpel** (Tool) is primarily wielded by a **Surgeon** (Worker)."*
   - Answer: **Carpenter** (Tool : Worker — preserves exact order!).

## Practice & Cross-Links
- **Checkpoints:** Module M3 Checkpoints [Q9](../checkpoints/README.md#checkpoint-q9)–[Q11](../checkpoints/README.md#checkpoint-q11)
- **Related PYQs:** [Q01](../../../Pyqs/general-aptitude/q01/README.md), [Q28](../../../Pyqs/general-aptitude/q28/README.md), [Q30](../../../Pyqs/general-aptitude/q30/README.md)
- **Navigation:** [← Previous](../card-11/README.md) • [All GA Cards](../README.md) • [Next →](../card-13/README.md)
