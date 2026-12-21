# Card 02: Probability Axioms, Independence vs Mutual Exclusivity

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M1 — Counting, Probability Axioms, Conditional Prob & Bayes |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 2 |
| **Related Checkpoint(s)** | [Checkpoint Q1](../checkpoints/README.md#checkpoint-q1) |
| **Cross-Subject Bridges** | Downstream: [AI — Bayes Nets & d-Separation](../../ai/README.md) (conditional independence), [ML — Card 08 (Naive Bayes)](../../ml/card-08/README.md) (conditional independence of features given class) |

## Front Prompt
Contrast mutually exclusive and independent events, and state conditional probability rules.

## Core Card Content
- **Axioms:**
  $$P(A) \ge 0, \qquad P(S) = 1, \qquad P(A \cup B) = P(A) + P(B) - P(A \cap B)$$
- **Mutually exclusive (disjoint):**
  $$A \cap B = \emptyset \implies P(A \cap B) = 0$$
- **Independent:**
  $$P(A \cap B) = P(A)P(B) \quad \big(\text{equivalently } P(A \mid B) = P(A) \text{ when } P(B) > 0\big)$$
  For 3 events, **mutual independence** requires **pairwise independence** *and* $P(A \cap B \cap C) = P(A)P(B)P(C)$.
- **Conditional & Chain Rule:**
  $$P(A \mid B) = \frac{P(A \cap B)}{P(B)}, \qquad P(A \cap B \cap C) = P(A)\,P(B \mid A)\,P(C \mid A \cap B)$$

> **Exam Trap:** Two events with $P(A) > 0$, $P(B) > 0$ can **never** be both mutually exclusive and independent!

## Deeper Explanation
People routinely confuse mutual exclusivity with independence because both sound like "separate events"—in reality, they are almost opposites:
- **Mutual exclusivity is extreme dependence:** If $A$ occurs, $B$ is guaranteed *not* to occur ($P(B \mid A) = 0 \neq P(B)$ whenever $P(B) > 0$). Their Venn-diagram circles do not overlap at all.
- **Independence is informational irrelevance:** Learning that $B$ occurred does not change your belief about $A$ ($P(A \mid B) = P(A)$). That forces overlap: $P(A \cap B) = P(A)P(B) > 0$.
- **Why mutual exclusivity + positive probability forbids independence:** If both held, we'd need $0 = P(A \cap B) = P(A)P(B) > 0$, a contradiction. *(Edge case: if $P(A) = 0$ or $P(B) = 0$, the event is independent of every other event and has $P(A \cap B) = 0$.)*
- **Pairwise vs Mutual Independence:** Three events can be pairwise independent yet fail mutual independence! Classic counterexample: toss two fair coins; let $A =$ first coin H, $B =$ second coin H, $C =$ both coins match. Then $P(A)=P(B)=P(C)=1/2$, all pairwise intersections have probability $1/4$, yet $P(A \cap B \cap C) = 1/4 \neq (1/2)^3 = 1/8$.
- **Also useful:** If $A$ and $B$ are independent, then $(A, B^c)$, $(A^c, B)$, and $(A^c, B^c)$ are all independent too.

## Simple Worked Example
Suppose a fair 6-sided die is rolled once. Define $A = \{2, 4, 6\}$ (even), $B = \{1, 2, 3, 4\}$ (at most 4), and $C = \{5\}$.
1. **Check $A$ and $C$:** $A \cap C = \emptyset \Rightarrow P(A \cap C) = 0$. They are **mutually exclusive**. Are they independent? $P(A)P(C) = \frac{1}{2} \cdot \frac{1}{6} = \frac{1}{12} \neq 0$, so **NO**.
2. **Check $A$ and $B$:** $P(A) = \frac{3}{6} = \frac{1}{2}$, $P(B) = \frac{4}{6} = \frac{2}{3}$, and $A \cap B = \{2, 4\} \Rightarrow P(A \cap B) = \frac{2}{6} = \frac{1}{3}$. Since $P(A)P(B) = \frac{1}{2}\cdot\frac{2}{3} = \frac{1}{3} = P(A \cap B)$, $A$ and $B$ are **independent** (and clearly not disjoint).
3. **Conditional check:** $P(A \mid B) = \dfrac{1/3}{2/3} = \dfrac{1}{2} = P(A)$.

## Practice & Cross-Links
- **Checkpoints:** [Q1](../checkpoints/README.md#checkpoint-q1)
- **Related PYQs:** [P04](../../../Pyqs/maths/p04/README.md), [P05](../../../Pyqs/maths/p05/README.md), [P06](../../../Pyqs/maths/p06/README.md), [P08](../../../Pyqs/maths/p08/README.md)
- **Navigation:** [← Previous](../card-01/README.md) • [All Maths Cards](../README.md) • [Next →](../card-03/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
