# Card 14: Venn Diagrams, Overlap Bounds & Truth-Teller Puzzles

| Field | Value |
| :--- | :--- |
| **Subject** | General Aptitude (`general-aptitude`) |
| **Roadmap Stage** | Stage 7 — Daily Parallel Drill (15 / 100 Marks) |
| **Module** | M3 — Analytical Aptitude: Deduction, Analogies, Clocks & Venn |
| **Source** | `GATE_DA_General_Aptitude_Flashcards.pdf`, Page 8 |
| **Related Checkpoint(s)** | [Checkpoint Q10](../checkpoints/README.md#checkpoint-q10) |
| **Cross-Subject Bridges** | Reinforces inclusion–exclusion in [Maths Card 03](../../maths/card-03/README.md) and consistency checking in [AI Logic](../../ai/README.md) |

## Front Prompt
State the 2-set/3-set Venn equations, min/max overlap bounds, and how to solve Knight/Knave puzzles.

## Core Card Content

**Why it works:** When exact intersection isn't given, sliding two sets **maximally apart** gives the minimum overlap, and **nesting** the smaller set inside the larger gives the maximum overlap!

$$|A \cup B| = |A| + |B| - |A \cap B| \qquad \Big|\qquad \max(0,\, |A| + |B| - |U|) \le |A \cap B| \le \min(|A|, |B|)$$

- **3-set "exactly one / two / three":** Let $S_1 = |A| + |B| + |C|$. Then:
  $$S_1 = (\text{only } 1) + 2(\text{only } 2) + 3(\text{all } 3)$$
  $$|A \cup B \cup C| = (\text{only } 1) + (\text{only } 2) + (\text{all } 3)$$
- **Knight (always true) / Knave (always false) puzzles:** Assume Person $A$ is a Knight and check for contradiction across all statements; if contradiction arises, $A$ must be a Knave! Note: **nobody can ever say *"I am a Knave"*** (paradox for both!).

> **Exam Trap:** In Venn questions, carefully separate **"$A$ and $B$"** ($|A \cap B|$, includes $A \cap B \cap C$) from **"only $A$ and $B$"** ($|A \cap B| - |A \cap B \cap C|$).

## Deeper Explanation
- **Eliminating `"only 1"` in 3-set problems:** Subtracting the two equations instantly yields:
  $$S_1 - |A \cup B \cup C| = (\text{only } 2) + 2(\text{all } 3)$$
  This one-line shortcut solves almost every GATE 3-set Venn NAT question in seconds!
- **Why `"I am a Knave"` is impossible:** A Knight would be lying (contradiction), and a Knave would be telling the truth (contradiction). Any speaker uttering it immediately exposes an inconsistent premise (or isn't a pure Knight/Knave).
- **Double-check `"at least one"` vs `"total universe"`:** If $k$ elements belong to *neither* set, $|A \cup B| = |U| - k$ — don't plug $|U|$ blindly into inclusion–exclusion!

## Simple Worked Example
1. **Overlap bounds:** In a batch of $|U| = 50$ students, $32$ study ML and $28$ study DL. Find min and max who study **both**:
   - Minimum: $\max(0,\; 32 + 28 - 50) = \mathbf{10}$.
   - Maximum: $\min(32, 28) = \mathbf{28}$ (every DL student also studies ML).
2. **Knight/Knave puzzle:** Person $A$ points at $B$ and says: *"Both of us are Knaves."*
   - Assume $A$ is a Knight (true statement): then $A$ would be a Knave — **contradiction!**
   - Therefore **$A$ is a Knave**, so the statement is **false** $\implies$ *not both* are Knaves $\implies$ **$B$ is a Knight**.

## Practice & Cross-Links
- **Checkpoints:** [Q10](../checkpoints/README.md#checkpoint-q10)
- **Related PYQs:** [Q25](../../../Pyqs/general-aptitude/q25/README.md), [Q27](../../../Pyqs/general-aptitude/q27/README.md), [Q30](../../../Pyqs/general-aptitude/q30/README.md)
- **Navigation:** [← Previous](../card-13/README.md) • [All GA Cards](../README.md) • [Next →](../card-15/README.md)
