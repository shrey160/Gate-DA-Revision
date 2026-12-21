# Card 21: Approximate Inference by Sampling (Prior, Rejection, LW & Gibbs)

| Field | Value |
| :--- | :--- |
| **Subject** | Artificial Intelligence (`ai`) |
| **Roadmap Stage** | Stage 6 (Section 7) |
| **Module** | M6 — Reasoning Under Uncertainty |
| **Source** | `GATE_DA_AI_Flashcards.pdf`, Page 14 |
| **Related Checkpoint(s)** | [Checkpoint Q16](../checkpoints/README.md#checkpoint-q16) |
| **Cross-Subject Bridges** | Upstream: [Maths Card 03 (`maths`)](../../maths/card-03/README.md) (Conditional Probability & Sampling) |

## Front Prompt
Compare **Prior Sampling**, **Rejection Sampling**, **Likelihood Weighting**, and **Gibbs Sampling** on handling **rare evidence** and **consistency**.

## Core Card Content
**Why it works:** When exact inference is intractable (high treewidth), **Monte Carlo methods** generate random samples from the BN and estimate probabilities by counting. As sample count $N \to \infty$, all four methods are **consistent** (converge to exact probabilities)!

- **Prior (Direct) Sampling:** Sample each node in **topological order** from $P(X_i \mid \text{Pa}(X_i))$. Great for unconditional queries $P(Q)$.
- **Rejection Sampling:** Run Prior Sampling, **discard** every sample disagreeing with evidence $e$, and count $Q$ among survivors. **Fatal flaw:** If $P(e)$ is small (rare evidence or many evidence variables), almost all samples are rejected!
- **Likelihood Weighting (LW):** **Never rejects!** Fixes evidence variables to their observed values, samples only non-evidence variables in topological order, and assigns each sample weight:
  $$w = \prod_{E \in e} P(E = e \mid \text{Pa}(E))$$
  **Weakness:** Evidence at downstream leaves doesn't guide upstream sampling, so most samples can get tiny weights!
- **Gibbs Sampling (MCMC):** Fixes evidence $e$, randomly initializes non-evidence variables, then repeatedly resamples **one non-evidence variable $X_i$ at a time** from **$P(X_i \mid \text{MB}(X_i))$**! Uses both upstream and downstream evidence (handles rare leaf evidence far better than LW!).

> **Exam Trap:** In **Likelihood Weighting**, the sample weight multiplies $P(E \mid \text{Pa}(E))$ **ONLY for evidence variables**, **never** for non-evidence variables! Also, **Gibbs Sampling** requires a **connected Markov chain** (positive CPT probabilities) to guarantee ergodicity.

## Deeper Explanation
Key quantitative diagnostics tested in GATE (see `q50`, `q54`, `q58`–`q60` in the revision bank):
1. **Rejection Sampling expected survivors:** Among $N$ independent ancestral samples, expected accepted count is $N \cdot P(e)$. Estimate $P(q \mid e)$ by dividing count of $(q \land e)$ by **accepted count** (dividing by $N$ estimates $P(q \land e)$ instead!).
2. **Effective Sample Size (ESS) in Likelihood Weighting:** Severe weight degeneracy wastes most samples. Measure how many "effective" equal-weight samples you actually have:
   $$\text{ESS} = \frac{\left(\sum w_i\right)^2}{\sum w_i^2}$$
   If all weights are equal, $\text{ESS} = N$; if one sample holds almost all weight, $\text{ESS} \approx 1$.
3. **Standard Error (SE) of independent Bernoulli proportion:**
   $$\text{SE} = \sqrt{\frac{p(1 - p)}{N}}$$
   Since $\text{SE} \propto 1/\sqrt{N}$, **halving SE requires $4\times$ as many samples!**
4. **Gibbs Sampling pitfalls:**
   - **Autocorrelation:** Consecutive MCMC draws are *not* independent (unlike Prior/Rejection/LW).
   - **Deterministic zero-probability walls break ergodicity:** If $P(X=0, Y=0) = 0.5$ and $P(X=1, Y=1) = 0.5$ (zeros elsewhere), single-site Gibbs starting at $(0, 0)$ is trapped at $(0, 0)$ forever (reducible Markov chain)!

## Simple Worked Example
**1. Likelihood Weighting** on $A \to B$, $A \to C$ with evidence $b = T, c = T$, CPTs $P(a) = 0.2$, $P(b \mid a) = 0.8$, $P(c \mid a) = 0.6$:
- Draw samples $a = T$ (using $P(A) = 0.2$ — do **NOT** multiply $P(a)$ into $w$!).
- Weight = $P(b \mid a) \cdot P(c \mid a) = 0.8 \times 0.6 = \mathbf{0.48}$.

**2. Normalized LW estimate** from 4 samples with query indicators $(1, 0, 1, 0)$ and weights $(0.2, 0.1, 0.6, 0.1)$:
$$\hat{P}(Q = T \mid e) = \frac{0.2 + 0.6}{0.2 + 0.1 + 0.6 + 0.1} = \frac{0.8}{1.0} = \mathbf{0.8}$$

**3. Effective Sample Size (ESS)** for weights $(1, 1, 2)$:
$$\text{ESS} = \frac{(1 + 1 + 2)^2}{1^2 + 1^2 + 2^2} = \frac{16}{6} = \frac{8}{3} \approx \mathbf{2.667}$$

## Practice & Cross-Links
- **Checkpoints:** [Q16](../checkpoints/README.md#checkpoint-q16)
- **Related PYQs:** [Q49](../../../Pyqs/ai/q49/README.md), [Q52](../../../Pyqs/ai/q52/README.md), [Q54](../../../Pyqs/ai/q54/README.md), [Q57](../../../Pyqs/ai/q57/README.md), [Q60](../../../Pyqs/ai/q60/README.md)
- **Navigation:** [← Previous](../card-20/README.md) • [All AI Cards](../README.md)
