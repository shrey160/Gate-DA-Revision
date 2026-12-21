# Machine Learning (`ml`) — Worked Checkpoints (Q1–Q16)

All **16 embedded amber Checkpoint Cards** from [`GATE_DA_ML_Flashcards.pdf`](../../GATE_DA_ML_Flashcards.pdf). Solve each problem by hand before expanding **Reveal Answer**.

Back to [All ML Flashcards](../README.md) • [ML Revision Bank (60 Qs)](../../../Pyqs/ml/README.md)

---

### Checkpoint Q1
**Topic:** Simple Linear Regression & $R^2$ (NAT) • **Source:** Page 3 • **Card:** [Card 01](../card-01/README.md)

Given 3 data points $(1, 2)$, $(2, 3)$, and $(3, 7)$, fit an OLS line $\hat{y} = w_0 + w_1 x$ and compute the coefficient of determination $R^2$.

<details><summary>Reveal Answer</summary>

- **Means:** $\bar{x} = \frac{1 + 2 + 3}{3} = 2$, $\bar{y} = \frac{2 + 3 + 7}{3} = 4$.
- **Sums:**
  $$\sum (x_i - 2)(y_i - 4) = (-1)(-2) + 0(-1) + 1(3) = 5$$
  $$\sum (x_i - 2)^2 = (-1)^2 + 0^2 + 1^2 = 2$$
- **Slope & Intercept:**
  $$w_1 = \frac{5}{2} = 2.5, \qquad w_0 = 4 - 2.5(2) = -1 \implies \hat{y} = -1 + 2.5x$$
- **Predictions:** $1.5,\; 4,\; 6.5$.
- **Residual & Total Sums of Squares:**
  $$\mathrm{SSR} = (2 - 1.5)^2 + (3 - 4)^2 + (7 - 6.5)^2 = 0.5^2 + (-1)^2 + 0.5^2 = 1.5$$
  $$\mathrm{SST} = (-2)^2 + (-1)^2 + 3^2 = 14$$
- **$R^2$:**
  $$R^2 = 1 - \frac{\mathrm{SSR}}{\mathrm{SST}} = 1 - \frac{1.5}{14} = \frac{25}{28} \approx \mathbf{0.893}$$

</details>

---

### Checkpoint Q2
**Topic:** Ridge Shrinkage (NAT) • **Source:** Page 3 • **Card:** [Card 03](../card-03/README.md)

For a centered dataset, $X^TX = \operatorname{diag}(4, 1)$ and $X^Ty = [8, 3]^T$. Compute $w_{\text{OLS}}$ and $w_{\text{ridge}}$ for $\lambda = 1$, and note which weight shrinks more.

<details><summary>Reveal Answer</summary>

- **OLS:**
  $$w_{\text{OLS}} = \operatorname{diag}(1/4, 1/1)[8, 3]^T = [2, 3]^T$$
- **Ridge ($\lambda = 1$):** $X^TX + I = \operatorname{diag}(5, 2)$, so
  $$w_{\text{ridge}} = \operatorname{diag}(1/5, 1/2)[8, 3]^T = [8/5, 3/2]^T = \mathbf{[1.6, 1.5]^T}$$
- **Shrinkage comparison:** Weight $w_2$ (the low-variance eigenvalue $= 1$ direction) shrinks by **50%** ($3 \to 1.5$), whereas $w_1$ (eigenvalue $= 4$) shrinks by only **20%** ($2 \to 1.6$).

</details>

---

### Checkpoint Q3
**Topic:** Logistic Regression & BCE Loss (NAT) • **Source:** Page 5 • **Cards:** [Card 04](../card-04/README.md), [Card 05](../card-05/README.md)

A logistic regression model has $w = [2, -1]^T$, $b = 0$. For sample $x = [1, 2]^T$ with label $y = 1$, compute $p = \sigma(w^Tx + b)$, the BCE loss (natural log), and the gradient $\nabla_w L$.

<details><summary>Reveal Answer</summary>

- **Linear score & probability:**
  $$z = 2(1) - 1(2) + 0 = 0 \implies p = \sigma(0) = \frac{1}{1 + e^0} = \frac{1}{1 + 1} = \mathbf{0.5}$$
- **Binary Cross-Entropy loss (natural log):**
  $$L = -\bigl[1\cdot \ln(0.5) + 0\cdot \ln(0.5)\bigr] = -\ln(0.5) = \ln(2) \approx \mathbf{0.693}$$
- **Gradient:**
  $$\nabla_w L = (p - y)x = (0.5 - 1)[1, 2]^T = \mathbf{[-0.5, -1]^T}$$

</details>

---

### Checkpoint Q4
**Topic:** Confusion Matrix & F1 Score (NAT) • **Source:** Page 5 • **Card:** [Card 06](../card-06/README.md)

A binary classifier produces $\mathrm{TP} = 40$, $\mathrm{FP} = 10$, $\mathrm{FN} = 20$, $\mathrm{TN} = 130$. Compute Precision, Recall, F1-score, and Accuracy.

<details><summary>Reveal Answer</summary>

- **Precision:** $\frac{\mathrm{TP}}{\mathrm{TP} + \mathrm{FP}} = \frac{40}{40 + 10} = \frac{40}{50} = \mathbf{0.80}$
- **Recall:** $\frac{\mathrm{TP}}{\mathrm{TP} + \mathrm{FN}} = \frac{40}{40 + 20} = \frac{40}{60} = \frac{2}{3} \approx \mathbf{0.667}$
- **F1-score:**
  $$\mathrm{F1} = \frac{2PR}{P + R} = \frac{2(0.8)(2/3)}{0.8 + 2/3} = \frac{8}{11} \approx \mathbf{0.727}$$
  *(Check: $\frac{2\cdot\mathrm{TP}}{2\cdot\mathrm{TP} + \mathrm{FP} + \mathrm{FN}} = \frac{80}{80 + 10 + 20} = \frac{80}{110} = \frac{8}{11}$.)*
- **Accuracy:** $\frac{\mathrm{TP} + \mathrm{TN}}{N} = \frac{40 + 130}{200} = \frac{170}{200} = \mathbf{0.85}$

</details>

---

### Checkpoint Q5
**Topic:** k-NN Classification (MCQ/NAT) • **Source:** Page 7 • **Card:** [Card 07](../card-07/README.md)

Training points — **Class A:** $(1, 0),\; (0, 2)$; **Class B:** $(-1, 1),\; (0, -1.5),\; (2, 2)$. Using Euclidean distance, predict the label of query $q = (0, 0)$ for $k = 1$ and $k = 3$.

<details><summary>Reveal Answer</summary>

Distances from $q = (0, 0)$ sorted ascending:
1. $(1, 0) \to 1.0$ (**A**)
2. $(-1, 1) \to \sqrt{2} \approx 1.414$ (**B**)
3. $(0, -1.5) \to 1.5$ (**B**)
4. $(0, 2) \to 2.0$ (**A**)
5. $(2, 2) \to 2\sqrt{2} \approx 2.83$ (**B**)

- **$k = 1$:** nearest neighbor is $(1, 0)$ $\to$ **Class A**.
- **$k = 3$:** 3 nearest neighbors vote 1 **A**, 2 **B** $\to$ **Class B**.

</details>

---

### Checkpoint Q6
**Topic:** Multinomial Naive Bayes with Laplace Smoothing (NAT) • **Source:** Page 7 • **Card:** [Card 08](../card-08/README.md)

$P(\text{Spam}) = 0.4$, $P(\text{Ham}) = 0.6$, vocab $V = 4$. Word `"free"` appears 2 times in Spam (6 total words) and 0 times in Ham (8 total words). With add-1 smoothing, find $P(\text{Spam} \mid \text{"free"})$.

<details><summary>Reveal Answer</summary>

- **Smoothed likelihoods:**
  $$P(\text{"free"} \mid \text{Spam}) = \frac{2 + 1}{6 + 4} = \frac{3}{10} = 0.3$$
  $$P(\text{"free"} \mid \text{Ham}) = \frac{0 + 1}{8 + 4} = \frac{1}{12}$$
- **Unnormalized posteriors (numerators):**
  $$\text{Spam: } 0.4 \times 0.3 = 0.12, \qquad \text{Ham: } 0.6 \times \frac{1}{12} = 0.05$$
- **Normalized posterior:**
  $$P(\text{Spam} \mid \text{"free"}) = \frac{0.12}{0.12 + 0.05} = \frac{12}{17} \approx \mathbf{0.706}$$

</details>

---

### Checkpoint Q7
**Topic:** SVM Margin & Hinge Loss (NAT) • **Source:** Page 9 • **Cards:** [Card 10](../card-10/README.md), [Card 11](../card-11/README.md)

A linear SVM has decision boundary $3x_1 + 4x_2 - 10 = 0$ (canonical margins at $\pm 1$). Find: (i) total margin width, (ii) predicted class of $(2, 2)$, and (iii) hinge loss of $(2, 1)$ with true label $y = +1$.

<details><summary>Reveal Answer</summary>

Here $w = [3, 4]^T$, so $\|w\|_2 = \sqrt{3^2 + 4^2} = 5$.

- **(i) Total margin width:** $\frac{2}{\|w\|_2} = \frac{2}{5} = \mathbf{0.4}$.
- **(ii) Predicted class of $(2, 2)$:** $f(2, 2) = 3(2) + 4(2) - 10 = 6 + 8 - 10 = +4 > 0 \to$ **Class $+1$**.
- **(iii) Hinge loss of $(2, 1)$ with $y = +1$:** $f(2, 1) = 3(2) + 4(1) - 10 = 0 \implies \max(0,\, 1 - (+1)(0)) = \mathbf{1}$.

</details>

---

### Checkpoint Q8
**Topic:** Polynomial Kernel Dimension (NAT) • **Source:** Page 9 • **Card:** [Card 12](../card-12/README.md)

For $K(x, z) = (x^T z + 1)^2$ with $x = [1, 2]^T$ and $z = [3, -1]^T$, evaluate $K(x, z)$ and state the dimension of the implicit feature space $\phi(x)$.

<details><summary>Reveal Answer</summary>

- **Kernel value:**
  $$x^T z = 1(3) + 2(-1) = 1 \implies K(x, z) = (1 + 1)^2 = \mathbf{4}$$
- **Implicit feature space:** For $d = 2$, $p = 2$,
  $$\phi(x) = \bigl[1,\; \sqrt{2}x_1,\; \sqrt{2}x_2,\; x_1^2,\; x_2^2,\; \sqrt{2}x_1 x_2\bigr]^T$$
  which has dimension $\binom{d + p}{p} = \binom{2 + 2}{2} = \mathbf{6}$.

</details>

---

### Checkpoint Q9
**Topic:** Entropy & Information Gain (NAT) • **Source:** Page 11 • **Card:** [Card 13](../card-13/README.md)

A root node has 8 samples (4 Pos, 4 Neg). Feature $A$ splits it into Left (3 Pos, 1 Neg) and Right (1 Pos, 3 Neg). Compute parent Entropy $H(S)$, parent Gini $G(S)$, and Information Gain $\mathrm{IG}(S, A)$. (Use $\log_2 3 \approx 1.585$.)

<details><summary>Reveal Answer</summary>

- **Parent Entropy:** $H(S) = -\frac{1}{2}\log_2\frac{1}{2} - \frac{1}{2}\log_2\frac{1}{2} = \mathbf{1.0\text{ bit}}$.
- **Parent Gini:** $G(S) = 1 - (0.5^2 + 0.5^2) = \mathbf{0.5}$.
- **Child Entropy:** By symmetry,
  $$H(\text{Left}) = H(\text{Right}) = -\frac{3}{4}\log_2\frac{3}{4} - \frac{1}{4}\log_2\frac{1}{4} = 2 - \frac{3}{4}\log_2 3 \approx 2 - \frac{3}{4}(1.585) \approx \mathbf{0.811\text{ bits}}$$
- **Information Gain:**
  $$\mathrm{IG}(S, A) = 1.0 - \bigl[0.5(0.811) + 0.5(0.811)\bigr] = 1.0 - 0.811 = \mathbf{0.189\text{ bits}}$$

</details>

---

### Checkpoint Q10
**Topic:** Regression Tree Variance Reduction (NAT) • **Source:** Page 11 • **Card:** [Card 14](../card-14/README.md)

A regression tree node has targets $y = [2, 4, 10, 12]$. A candidate split produces Left $= [2, 4]$ and Right $= [10, 12]$. Compute the reduction in MSE (variance).

<details><summary>Reveal Answer</summary>

- **Parent:** mean $= \frac{2+4+10+12}{4} = 7$;
  $$\mathrm{Var}(\text{parent}) = \frac{(-5)^2 + (-3)^2 + 3^2 + 5^2}{4} = \frac{25 + 9 + 9 + 25}{4} = \frac{68}{4} = 17$$
- **Left child $[2, 4]$:** mean $= 3$; $\mathrm{Var}(\text{Left}) = \frac{(-1)^2 + 1^2}{2} = 1$.
- **Right child $[10, 12]$:** mean $= 11$; $\mathrm{Var}(\text{Right}) = \frac{(-1)^2 + 1^2}{2} = 1$.
- **Weighted child variance:** $0.5(1) + 0.5(1) = 1$.
- **Variance (MSE) reduction:** $17 - 1 = \mathbf{16}$.

</details>

---

### Checkpoint Q11
**Topic:** Bias–Variance Decomposition (NAT) • **Source:** Page 12 • **Card:** [Card 16](../card-16/README.md)

With irreducible noise $\sigma^2 = 0.25$, Model A has $\mathrm{Bias} = 0.8$, $\mathrm{Var} = 0.10$ and Model B has $\mathrm{Bias} = 0.2$, $\mathrm{Var} = 0.70$. Compute expected test MSE for both and diagnose each model.

<details><summary>Reveal Answer</summary>

Using $\mathbb{E}[(y - \hat{f}(x))^2] = \mathrm{Bias}^2 + \mathrm{Var} + \sigma_\varepsilon^2$:

- **Model A:** $0.8^2 + 0.10 + 0.25 = 0.64 + 0.10 + 0.25 = \mathbf{0.99}$ (high bias $\to$ **underfitting**).
- **Model B:** $0.2^2 + 0.70 + 0.25 = 0.04 + 0.70 + 0.25 = \mathbf{0.99}$ (high variance $\to$ **overfitting**).

Identical test error can arise from opposite failure modes!

</details>

---

### Checkpoint Q12
**Topic:** Classic LOOCV Trap (NAT) • **Source:** Page 13 • **Card:** [Card 17](../card-17/README.md)

A balanced dataset has 4 points: 2 of Class A and 2 of Class B. What is the Leave-One-Out CV (LOOCV) accuracy of a majority-class classifier?

<details><summary>Reveal Answer</summary>

**0%!**

- Leaving out any **Class A** point leaves $1\text{ A}$ and $2\text{ B}$ in the training fold $\implies$ majority classifier predicts **B** (**wrong**).
- Leaving out any **Class B** point leaves $2\text{ A}$ and $1\text{ B}$ in the training fold $\implies$ majority classifier predicts **A** (**wrong**).

All 4 folds fail!

</details>

---

### Checkpoint Q13
**Topic:** MLP Parameter Counting (NAT) • **Source:** Page 15 • **Card:** [Card 18](../card-18/README.md)

A fully connected feed-forward network has 10 inputs, two hidden layers of 16 and 8 neurons, and a 3-class Softmax output layer (all with biases). Find the total number of trainable parameters.

<details><summary>Reveal Answer</summary>

Using $(n_{\text{in}} + 1) \times n_{\text{out}}$ per layer:
- **Layer 1 ($10 \to 16$):** $(10 + 1) \times 16 = 176$
- **Layer 2 ($16 \to 8$):** $(16 + 1) \times 8 = 136$
- **Output ($8 \to 3$):** $(8 + 1) \times 3 = 27$
- **Total:** $176 + 136 + 27 = \mathbf{339}$ trainable parameters.

</details>

---

### Checkpoint Q14
**Topic:** Backpropagation Step (NAT) • **Source:** Page 15 • **Card:** [Card 20](../card-20/README.md)

For a single sigmoid neuron $\hat{y} = \sigma(wx + b)$ with squared loss $L = \frac{1}{2}(\hat{y} - y)^2$, given $x = 2$, $y = 1$, $w = 0$, $b = 0$, compute $\frac{\partial L}{\partial w}$ and the updated $w_{\text{new}}$ with learning rate $\eta = 1.0$.

<details><summary>Reveal Answer</summary>

- **Forward pass:** $z = 0(2) + 0 = 0 \implies \hat{y} = \sigma(0) = 0.5$, $\sigma'(0) = 0.5(1 - 0.5) = 0.25$.
- **Backward pass (chain rule):**
  $$\frac{\partial L}{\partial w} = (\hat{y} - y)\cdot \sigma'(z)\cdot x = (0.5 - 1)(0.25)(2) = \mathbf{-0.25}$$
- **Gradient descent update:**
  $$w_{\text{new}} = w - \eta \frac{\partial L}{\partial w} = 0 - 1.0(-0.25) = \mathbf{+0.25}$$

</details>

---

### Checkpoint Q15
**Topic:** k-Means & Hierarchical Linkage (NAT) • **Source:** Page 17 • **Cards:** [Card 21](../card-21/README.md), [Card 22](../card-22/README.md)

Given 1D points $\{1, 2, 8, 10\}$: (i) Starting from k-Means centroids $c_1 = 1$, $c_2 = 2$, find the updated centroids after 1 iteration. (ii) Compute single-linkage vs complete-linkage distance between $\{1, 2\}$ and $\{8, 10\}$.

<details><summary>Reveal Answer</summary>

- **(i) k-Means update:**
  - Assignments: $1$ is closer to $c_1 = 1$; $2, 8, 10$ are closer to $c_2 = 2 \implies \{1\} \to c_1,\; \{2, 8, 10\} \to c_2$.
  - New centroids: $c_1 = \mathbf{1}$, $c_2 = \frac{2 + 8 + 10}{3} = \mathbf{\frac{20}{3} \approx 6.67}$.
- **(ii) Linkage distances between $\{1, 2\}$ and $\{8, 10\}$:**
  - **Single-linkage (MIN):** $\min |x - y| = |2 - 8| = \mathbf{6}$.
  - **Complete-linkage (MAX):** $\max |x - y| = |1 - 10| = \mathbf{9}$.

</details>

---

### Checkpoint Q16
**Topic:** PCA Variance & Reconstruction Error (NAT) • **Source:** Page 17 • **Card:** [Card 23](../card-23/README.md)

Centered data in $\mathbb{R}^3$ has sample covariance matrix $S$ with eigenvalues $\lambda_1 = 6$, $\lambda_2 = 3$, $\lambda_3 = 1$. (i) What percentage of total variance is explained by the top 2 PCs? (ii) What is the mean squared reconstruction error using the top 2 PCs?

<details><summary>Reveal Answer</summary>

- **Total variance:** $\operatorname{tr}(S) = 6 + 3 + 1 = 10$.
- **(i) Variance explained by top 2 PCs:** $\frac{6 + 3}{10} = \frac{9}{10} = \mathbf{90\%}$.
- **(ii) Mean squared reconstruction error:** exact sum of discarded eigenvalues $= \lambda_3 = \mathbf{1.0}$.

</details>
