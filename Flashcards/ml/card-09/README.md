# Card 09: Linear Discriminant Analysis (LDA) vs PCA

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M3 — k-NN, Naive Bayes & Linear Discriminant Analysis (LDA) |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 7 |
| **Related Checkpoint(s)** | — *(See [PYQs Q27–Q29](../../../Pyqs/ml/q27/README.md) for worked LDA drills)* |
| **Cross-Subject Bridges** | Upstream: [Maths — Card 03](../../maths/card-03/README.md) (Gaussian Bayes rule), [Maths — Card 13](../../maths/card-13/README.md) (Eigenvalues) • Compare with: [Card 23](../card-23/README.md) (PCA) |

## Front Prompt
Explain Fisher's LDA objective, its Gaussian generative assumption, max output dimensions, and how it differs from PCA.

## Core Card Content
**Why it works:** Whereas PCA blindly maximizes total data spread without looking at labels, LDA is **supervised**: it seeks projection directions $w$ that push class centroids as far apart as possible (large between-class scatter $S_B$) while keeping each class tightly clustered (small within-class scatter $S_W$).

$$\text{Fisher's Criterion: } \max_w J(w) = \frac{w^T S_B w}{w^T S_W w} \implies S_W^{-1} S_B w = \lambda w$$

$$\text{2-class closed form: } w \propto S_W^{-1}(\mu_1 - \mu_2) \qquad \Big| \qquad \text{Max LDA components for } C \text{ classes: } \min(d, C - 1)$$

- **Generative view:** LDA assumes each class $k$ is Gaussian $x \mid (y = k) \sim \mathcal{N}(\mu_k, \Sigma)$ with a **shared covariance matrix** $\Sigma$ across all classes. Because the quadratic $x^T \Sigma^{-1} x$ term cancels when comparing classes, the decision boundary is **linear**! (Unequal $\Sigma_k$ gives QDA, a quadratic boundary.)
- **LDA vs PCA:** PCA is unsupervised, uses total covariance $S$, yields up to $d$ orthogonal axes. LDA is supervised, uses class labels, yields at most $C - 1$ axes (since $\operatorname{rank}(S_B) \le C - 1$), and its axes need not be orthogonal.

> **Exam Trap:** For a binary classification problem ($C = 2$), LDA can project data onto at most **1 dimension** ($C - 1 = 1$), regardless of how many features $d$ you start with!

## Deeper Explanation
- **Exact Gaussian LDA discriminant function:** Taking the log-posterior $\ln[P(y = k) P(x \mid y = k)]$ and dropping terms independent of $k$ (including $-\frac{1}{2} x^T \Sigma^{-1} x$, which cancels because $\Sigma$ is shared!) yields the linear discriminant:
  $$\delta_k(x) = x^T \Sigma^{-1} \mu_k - \frac{1}{2} \mu_k^T \Sigma^{-1} \mu_k + \ln \pi_k$$
  where $\pi_k = P(y = k)$ is the class prior. Note that $\Sigma$ can be a **full dense** covariance matrix—it does *not* have to be diagonal (diagonal shared $\Sigma$ reduces to Gaussian Naive Bayes with shared variance).
- **Why $\operatorname{rank}(S_B) \le C - 1$:** Between-class scatter is $S_B = \sum_{k=1}^C n_k (\mu_k - \mu)(\mu_k - \mu)^T$, where $\mu$ is the overall centroid satisfying $\sum_{k=1}^C n_k (\mu_k - \mu) = 0$. Because the $C$ centered class-mean vectors obey one linear constraint, they span a subspace of dimension at most $C - 1$.
- **Why unequal priors shift the boundary parallel:** For two classes, $\delta_1(x) - \delta_0(x) = 0$ gives
  $$x^T \Sigma^{-1}(\mu_1 - \mu_0) - \frac{1}{2}(\mu_1 + \mu_0)^T \Sigma^{-1}(\mu_1 - \mu_0) + \ln\frac{\pi_1}{\pi_0} = 0$$
  Changing priors only modifies the intercept $\ln(\pi_1 / \pi_0)$: increasing $\pi_0$ pushes the boundary *toward* $\mu_1$ so more space belongs to class $0$.
- **When PCA hurts classification:** If the direction separating two classes has *smaller* variance than an irrelevant noise direction, PCA keeps the noise direction and discards the class separator—whereas LDA directly targets class separation!

## Simple Worked Example
Two 1D Gaussian classes have means $\mu_0 = 0$, $\mu_1 = 2$, shared variance $\sigma^2 = 1$, and unequal priors $\pi_0 = 0.8$, $\pi_1 = 0.2$. Find the LDA decision boundary $x$:
1. **Equal-prior baseline ($\pi_0 = \pi_1 = 0.5$):** Boundary sits at the midpoint $x = \frac{0 + 2}{2} = \mathbf{1}$.
2. **Discriminant difference with unequal priors:**
   $$\delta_1(x) - \delta_0(x) = x(2 - 0) - \frac{1}{2}(2^2 - 0^2) + \ln\!\left(\frac{0.2}{0.8}\right) = 2x - 2 - \ln 4 = 0$$
3. **Solve for $x$:**
   $$2x = 2 + \ln 4 = 2 + 2\ln 2 \implies x = 1 + \ln 2 \approx \mathbf{1.693}$$
   Notice the boundary shifts away from the dominant class ($\mu_0 = 0$, prior $0.8$) toward the rarer class ($\mu_1 = 2$, prior $0.2$).

## Practice & Cross-Links
- **Checkpoints:** *(No dedicated amber checkpoint; drill [Q27](../../../Pyqs/ml/q27/README.md)–[Q29](../../../Pyqs/ml/q29/README.md) directly)*
- **Related PYQs:** [Q27](../../../Pyqs/ml/q27/README.md), [Q28](../../../Pyqs/ml/q28/README.md), [Q29](../../../Pyqs/ml/q29/README.md)
- **Navigation:** [← Previous](../card-08/README.md) • [All ML Cards](../README.md) • [Next →](../card-10/README.md)
