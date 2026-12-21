# Card 01: Simple Linear Regression (OLS)

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M1 — Simple Linear, Multiple Linear & Ridge Regression |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 2 |
| **Related Checkpoint(s)** | [Checkpoint Q1](../checkpoints/README.md#checkpoint-q1) |
| **Cross-Subject Bridges** | Upstream: [Maths — Card 03](../../maths/card-03/README.md) (Covariance & Variance) • Next in Module: [Card 02](../card-02/README.md) |

## Front Prompt
How does Ordinary Least Squares (OLS) fit a line, what is its closed-form solution, and what does $R^2$ measure?

## Core Card Content
**Why it works:** OLS finds the unique line $\hat{y} = w_0 + w_1 x$ that minimizes the sum of squared vertical errors (residuals) between observed and predicted targets. Squaring penalizes large errors heavily and makes the objective smooth and strictly convex, guaranteeing one global minimum.

$$w_1 = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sum (x_i - \bar{x})^2} = \frac{\operatorname{Cov}(x, y)}{\operatorname{Var}(x)} = r \cdot \frac{s_y}{s_x} \qquad \Big| \qquad w_0 = \bar{y} - w_1 \bar{x}$$

$$R^2 = 1 - \frac{\mathrm{SSR}}{\mathrm{SST}} = \frac{\mathrm{SSE}}{\mathrm{SST}} = r^2 \qquad \text{(for simple linear regression with intercept)}$$

- **Guaranteed anchor point:** Whenever an intercept $w_0$ is included, the fitted line always passes through the centroid $(\bar{x}, \bar{y})$, and residuals sum to zero ($\sum e_i = 0$).
- **Variance decomposition:** $\mathrm{SST} = \sum (y_i - \bar{y})^2$ (total), $\mathrm{SSR} = \sum (y_i - \hat{y}_i)^2$ (unexplained residual), $\mathrm{SSE} = \sum (\hat{y}_i - \bar{y})^2$ (explained). With an intercept, $\mathrm{SST} = \mathrm{SSE} + \mathrm{SSR}$.

> **Exam Trap:** Adding any new feature (even pure random noise) never decreases $R^2$ on training data; use Adjusted $R^2 = 1 - \frac{(1 - R^2)(n - 1)}{n - p - 1}$ to penalize useless features. Also, $R^2$ can be negative on a test set or if the intercept is omitted!

## Deeper Explanation
- **Vertical errors vs. perpendicular errors:** OLS minimizes *vertical* squared distances $(y_i - \hat{y}_i)^2$, which is asymmetric between $x$ and $y$. Regressing $y$ on $x$ gives slope $r \frac{s_y}{s_x}$, whereas regressing $x$ on $y$ gives $r \frac{s_x}{s_y}$. Their product is $r^2 \le 1$, so the two fitted lines coincide only when $|r| = 1$ (perfect collinearity).
- **Why $\sum e_i = 0$:** Taking $\frac{\partial}{\partial w_0} \sum (y_i - w_0 - w_1 x_i)^2 = -2 \sum (y_i - \hat{y}_i) = 0$ directly forces the sum of residuals to zero. Dividing by $n$ gives $\bar{y} = w_0 + w_1 \bar{x}$, guaranteeing the line passes through $(\bar{x}, \bar{y})$.
- **Terminology warning (SSR vs. SSE):** Different textbooks swap the labels **SSR** and **SSE**. In this deck (and many ML texts), $\mathrm{SSR} = \sum (y_i - \hat{y}_i)^2$ is the *residual* sum of squares and $\mathrm{SSE} = \sum (\hat{y}_i - \bar{y})^2$ is the *explained* sum of squares. Always double-check a GATE question's wording ("residual sum of squares" vs. "explained sum of squares") rather than relying on the acronym alone.
- **Why $R^2$ can be negative:** $R^2 = 1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2}$ compares your model against the constant baseline $\bar{y}$. On a held-out test set—or when no intercept is fitted—your model's squared error can exceed $\mathrm{SST}$, pushing $R^2 < 0$.
- **Unbiased noise variance:** Estimating $\sigma^2$ from residuals in simple linear regression divides by $n - 2$ (two fitted parameters: $w_0, w_1$), not $n$.

## Simple Worked Example
Fit $\hat{y} = w_0 + w_1 x$ to $(1, 1)$, $(2, 3)$, $(3, 3)$ and compute $R^2$:
1. **Means:** $\bar{x} = \frac{1 + 2 + 3}{3} = 2$, $\bar{y} = \frac{1 + 3 + 3}{3} = \frac{7}{3}$.
2. **Centered products & squares:**
   - $x_i - \bar{x}$: $(-1, 0, 1) \implies S_{xx} = (-1)^2 + 0^2 + 1^2 = 2$.
   - $y_i - \bar{y}$: $(-4/3, 2/3, 2/3) \implies S_{xy} = (-1)(-4/3) + 0(2/3) + 1(2/3) = 2$.
3. **Coefficients:** $w_1 = \frac{S_{xy}}{S_{xx}} = \frac{2}{2} = 1$, $w_0 = \frac{7}{3} - 1(2) = \frac{1}{3}$. Line: $\hat{y} = \frac{1}{3} + x$.
4. **Predictions & residuals:** $\hat{y} = (\frac{4}{3}, \frac{7}{3}, \frac{10}{3})$, so $e = (-\frac{1}{3}, \frac{2}{3}, -\frac{1}{3})$. Check: $\sum e_i = 0$.
5. **$R^2$:** $\mathrm{SSR} = \frac{1 + 4 + 1}{9} = \frac{2}{3}$, $\mathrm{SST} = \frac{16 + 4 + 4}{9} = \frac{8}{3}$. Hence
   $$R^2 = 1 - \frac{2/3}{8/3} = 1 - \frac{1}{4} = \mathbf{0.75}$$

## Practice & Cross-Links
- **Checkpoints:** [Q1](../checkpoints/README.md#checkpoint-q1)
- **Related PYQs:** [Q05](../../../Pyqs/ml/q05/README.md), [Q06](../../../Pyqs/ml/q06/README.md), [Q07](../../../Pyqs/ml/q07/README.md), [Q08](../../../Pyqs/ml/q08/README.md)
- **Navigation:** [All ML Cards](../README.md) • [Next →](../card-02/README.md)
