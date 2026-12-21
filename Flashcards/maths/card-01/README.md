# Card 01: Counting Principles & Combinatorics

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M1 — Counting, Probability Axioms, Conditional Prob & Bayes |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 2 |
| **Related Checkpoint(s)** | [Checkpoint Q1](../checkpoints/README.md#checkpoint-q1) |
| **Cross-Subject Bridges** | Downstream: [General Aptitude](../../general-aptitude/README.md) (Quant — permutations, combinations & counting speed drills), [Card 02](../card-02/README.md) (equally likely probability spaces) |

## Front Prompt
State the formulas for permutations, combinations (with/without repetition), stars-and-bars, and derangements.

## Core Card Content
- **No repetition:**
  $$P(n, r) = \frac{n!}{(n - r)!}, \qquad C(n, r) = \frac{n!}{r!(n - r)!}$$
- **With repetition (ordered):** $n^r$
- **Stars & Bars:**
  - Non-negative integer solutions ($x_i \ge 0$) to $x_1 + \cdots + x_k = n$:
    $$C(n + k - 1,\; k - 1)$$
  - Positive integer solutions ($x_i \ge 1$) to $x_1 + \cdots + x_k = n$:
    $$C(n - 1,\; k - 1)$$
- **Multiset permutations:**
  $$\frac{n!}{n_1!\,n_2!\cdots n_k!}$$
- **Circular arrangements:** $(n - 1)!$ (necklace / flip-equivalent: $\dfrac{(n - 1)!}{2}$).
- **Derangements (no fixed point):**
  $$D_n = n! \sum_{i=0}^{n} \frac{(-1)^i}{i!} \approx \operatorname{round}\!\left(\frac{n!}{e}\right)$$
  Values to memorize: $D_1 = 0$, $D_2 = 1$, $D_3 = 2$, $D_4 = 9$.
- **Inclusion-Exclusion:**
  $$|A \cup B \cup C| = \sum |A| - \sum |A \cap B| + |A \cap B \cap C|$$

> **Exam Trap:** "At least 1" in stars-and-bars gives $C(n - 1, k - 1)$; "non-negative" ($\ge 0$) gives $C(n + k - 1, k - 1)$.

## Deeper Explanation
Every counting problem comes down to two questions: **(1) Does order matter?** and **(2) Is repetition allowed?**
- **Permutations vs Combinations:** Ordering $r$ distinct items from $n$ gives $P(n, r)$. If order doesn't matter, each subset of size $r$ was counted $r!$ times, so divide by $r!$ to get $C(n, r)$.
- **Stars & Bars intuition:** To split $n$ identical stars among $k$ distinct bins (allowing empty bins), arrange $n$ stars and $k - 1$ dividers in a row. There are $n + k - 1$ positions; choose $k - 1$ positions for the dividers $\Rightarrow C(n + k - 1, k - 1)$. If every bin must be non-empty ($x_i \ge 1$), first place $1$ star into each bin ($n - k$ stars left), then apply the non-negative formula: $C((n - k) + k - 1, k - 1) = C(n - 1, k - 1)$.
- **Derangements intuition:** A derangement is a permutation where no element stays in its original slot. Subtracting permutations with at least one fixed point via inclusion-exclusion yields $D_n = n!\sum_{i=0}^n (-1)^i/i!$. Since $\sum_{i=0}^n (-1)^i/i!$ is the truncated Maclaurin series of $e^{-1}$, $D_n$ is the nearest integer to $n!/e$ for all $n \ge 1$.
- **Edge cases:** $D_0 = 1$ by convention; necklace formula $(n-1)!/2$ holds only for $n \ge 3$ (for $n = 1, 2$ there is only $1$ necklace). In multiset permutations, ensure $n_1 + n_2 + \cdots + n_k = n$.

## Simple Worked Example
Four distinct letters are placed into 4 addressed envelopes, one per envelope.
1. **Total arrangements:** $4! = 24$.
2. **Arrangements where NO letter lands in its right envelope (derangement $D_4$):**
   $$D_4 = 4!\left(1 - 1 + \frac{1}{2!} - \frac{1}{3!} + \frac{1}{4!}\right) = 24\left(\frac{1}{2} - \frac{1}{6} + \frac{1}{24}\right) = 12 - 4 + 1 = 9.$$
   Quick check: $4!/e \approx 24 / 2.7183 \approx 8.83 \to \operatorname{round}(8.83) = 9$.
3. **Probability of a complete mismatch:** $9/24 = 3/8 = 0.375$.

## Practice & Cross-Links
- **Checkpoints:** [Q1](../checkpoints/README.md#checkpoint-q1)
- **Related PYQs:** [P01](../../../Pyqs/maths/p01/README.md), [P02](../../../Pyqs/maths/p02/README.md), [P03](../../../Pyqs/maths/p03/README.md)
- **Navigation:** [All Maths Cards](../README.md) • [Next →](../card-02/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
