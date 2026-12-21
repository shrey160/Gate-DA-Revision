# Card 03: Law of Total Probability & Bayes' Theorem

| Field | Value |
| :--- | :--- |
| **Subject** | Engineering Mathematics (`maths`) |
| **Roadmap Stage** | Stage 1 (Sections 1–3) |
| **Module** | M1 — Counting, Probability Axioms, Conditional Prob & Bayes |
| **Source** | `GATE_DA_Maths_Flashcards.pdf`, Page 2 |
| **Related Checkpoint(s)** | [Checkpoint Q2](../checkpoints/README.md#checkpoint-q2) |
| **Cross-Subject Bridges** | Downstream: [ML — Card 08 (Naive Bayes)](../../ml/card-08/README.md), [ML — Card 09 (LDA)](../../ml/card-09/README.md), [AI — Cards 17–21 (Bayes Nets, d-Sep, VE, Gibbs)](../../ai/README.md) |

## Front Prompt
Write the Law of Total Probability and Bayes' Theorem for a partition $\{A_1, \dots, A_n\}$ of $S$.

## Core Card Content
- **Law of Total Probability:**
  $$P(B) = \sum_{i=1}^{n} P(B \mid A_i)\,P(A_i)$$
- **Bayes' Theorem:**
  $$P(A_k \mid B) = \frac{P(B \mid A_k)\,P(A_k)}{\sum_{i=1}^{n} P(B \mid A_i)\,P(A_i)}$$
- **Posterior $\propto$ Likelihood $\times$ Prior:** Always distinguish $P(+ \mid \text{Disease})$ (**sensitivity**) from $P(\text{Disease} \mid +)$ (**positive predictive value**).
- **Odds form:**
  $$\frac{P(A \mid B)}{P(A^c \mid B)} = \frac{P(B \mid A)}{P(B \mid A^c)} \cdot \frac{P(A)}{P(A^c)}$$

> **Exam Trap:** Base-rate fallacy — a 99%-accurate test on a rare (1%) disease still produces mostly false positives!

## Deeper Explanation
- **Partition requirement:** $\{A_1, \dots, A_n\}$ must be **mutually exclusive** ($A_i \cap A_j = \emptyset$ for $i \neq j$) and **collectively exhaustive** ($\bigcup_{i=1}^n A_i = S$). This breaks any event $B$ into non-overlapping slices $B \cap A_i$.
- **Geometric / tree view:** Bayes' theorem simply computes the *fraction* of the total probability mass of $B$ that came from branch $A_k$: $\text{branch } k \div (\text{sum of all branches leading to } B)$.
- **Why the base-rate fallacy happens:** Even if false positive rate $P(+ \mid D^c)$ is tiny, when $P(D^c) = 0.99$ is huge compared to $P(D) = 0.01$, the sheer number of healthy people generates more false positives than the tiny sick population generates true positives.
- **Odds form power:** The multiplier $P(B \mid A)/P(B \mid A^c)$ is the **likelihood ratio** (Bayes factor). You never need to compute the normalizing denominator $P(B)$ when comparing two hypotheses directly! (This exact trick powers Naive Bayes and logistic regression log-odds.)
- **Watch wording carefully:** **Specificity** is $P(- \mid D^c)$, so the false positive rate is $P(+ \mid D^c) = 1 - \text{specificity}$.

## Simple Worked Example
Two urns are chosen at random with equal probability ($P(U_1) = P(U_2) = 0.5$):
- Urn 1 has $3$ red and $1$ blue ball ($P(R \mid U_1) = 3/4$).
- Urn 2 has $1$ red and $3$ blue balls ($P(R \mid U_2) = 1/4$).

A ball is drawn and turns out to be **red**. Find $P(U_1 \mid R)$.
1. **Total probability of red:**
   $$P(R) = (0.5)\left(\frac{3}{4}\right) + (0.5)\left(\frac{1}{4}\right) = \frac{3}{8} + \frac{1}{8} = \frac{1}{2}.$$
2. **Bayes' Theorem:**
   $$P(U_1 \mid R) = \frac{(0.5)(3/4)}{1/2} = \frac{3/8}{4/8} = \frac{3}{4} = 0.75.$$
3. **Odds check:** Prior odds $= 1:1$; likelihood ratio $= (3/4)/(1/4) = 3:1$; posterior odds $= 3:1 \Rightarrow P(U_1 \mid R) = 3/(3+1) = 0.75$.

## Practice & Cross-Links
- **Checkpoints:** [Q2](../checkpoints/README.md#checkpoint-q2)
- **Related PYQs:** [P07](../../../Pyqs/maths/p07/README.md), [P08](../../../Pyqs/maths/p08/README.md), [P09](../../../Pyqs/maths/p09/README.md)
- **Navigation:** [← Previous](../card-02/README.md) • [All Maths Cards](../README.md) • [Next →](../card-04/README.md) • [Cheatsheet](../../../Pyqs/maths/cheatsheet.md)
