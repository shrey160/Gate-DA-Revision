# Card 06: Classification & Regression Evaluation Metrics

| Field | Value |
| :--- | :--- |
| **Subject** | Machine Learning (`ml`) |
| **Roadmap Stage** | Stage 5 (Section 6) |
| **Module** | M2 — Logistic Regression & Classification / Regression Metrics |
| **Source** | `GATE_DA_ML_Flashcards.pdf`, Page 5 |
| **Related Checkpoint(s)** | [Checkpoint Q4](../checkpoints/README.md#checkpoint-q4) |
| **Cross-Subject Bridges** | Upstream: [Maths — Card 03](../../maths/card-03/README.md) (Conditional Probability for Precision/Recall) • Connects to: [Card 04](../card-04/README.md) (Thresholds) |

## Front Prompt
Define Precision, Recall, F1, ROC-AUC, and explain when Accuracy misleads.

## Core Card Content
**Why it works:** On imbalanced datasets (e.g., 99% healthy, 1% disease), a trivial classifier predicting "healthy" gets 99% accuracy while missing every sick patient. Precision measures how trustworthy positive alarms are; Recall measures how many real positives we caught.

$$\text{Precision} = \frac{\mathrm{TP}}{\mathrm{TP} + \mathrm{FP}} \quad \Big| \quad \text{Recall (TPR)} = \frac{\mathrm{TP}}{\mathrm{TP} + \mathrm{FN}} \quad \Big| \quad \mathrm{F1} = \frac{2PR}{P + R} = \frac{2\,\mathrm{TP}}{2\,\mathrm{TP} + \mathrm{FP} + \mathrm{FN}}$$

$$\mathrm{FPR} = \frac{\mathrm{FP}}{\mathrm{FP} + \mathrm{TN}} = 1 - \text{Specificity} \quad \Big| \quad \mathrm{MAE} = \frac{1}{n}\sum |y_i - \hat{y}_i| \quad \Big| \quad \mathrm{RMSE} = \sqrt{\frac{1}{n}\sum (y_i - \hat{y}_i)^2}$$

- **ROC Curve:** Plots TPR (Recall) on y-axis vs FPR on x-axis as the decision threshold varies from 1 down to 0.
- **AUC meaning:** Probability that the classifier ranks a randomly chosen positive example strictly higher than a randomly chosen negative example. Random guess $= 0.5$; perfect $= 1.0$; $\mathrm{AUC} < 0.5$ means flipping predictions improves it!
- **MAE vs RMSE:** RMSE squares errors so it penalizes outliers far more heavily than MAE; $\mathrm{MAE} \le \mathrm{RMSE} \le \sqrt{n}\cdot \mathrm{MAE}$.

> **Exam Trap:** F1 is the **harmonic mean** (never arithmetic mean) of Precision and Recall, so F1 is low if either $P$ or $R$ is low. Raising the classification threshold generally increases Precision and lowers Recall.

## Deeper Explanation
- **Notice what F1 ignores:** $\mathrm{F1} = \frac{2\mathrm{TP}}{2\mathrm{TP} + \mathrm{FP} + \mathrm{FN}}$ does **not** depend on $\mathrm{TN}$! That makes F1 great when true negatives dominate (fraud, rare disease).
- **Exact inequality between means:** For positive $P, R$, the harmonic mean satisfies $\mathrm{F1} \le \sqrt{PR} \le \frac{P + R}{2}$, with equality only when $P = R$. Also $\min(P, R) \le \mathrm{F1} \le \max(P, R)$.
- **ROC-AUC invariance:** Because ROC-AUC depends only on the *ranking* of scores, strictly increasing transformations of scores (e.g., applying sigmoid or doubling all logits) leave AUC unchanged. However, on extreme class imbalance, ROC-AUC can still look overly optimistic because a huge $\mathrm{TN}$ keeps $\mathrm{FPR} = \frac{\mathrm{FP}}{\mathrm{FP} + \mathrm{TN}}$ small even when $\mathrm{FP}$ is large.
- **MAE vs RMSE optimality:** Minimizing MSE/RMSE predicts the conditional **mean**, while minimizing MAE predicts the conditional **median**. By Cauchy–Schwarz, $\mathrm{MAE} \le \mathrm{RMSE} \le \sqrt{n}\,\mathrm{MAE}$, with equality on the left iff all $|y_i - \hat{y}_i|$ are equal.
- **Regression vs. Classification framing:** Numeric class codes like `0, 1, 2` for species denote *classification*, not regression—their differences carry no ordered metric meaning.

## Simple Worked Example
Given confusion matrix $\mathrm{TP} = 12$, $\mathrm{FP} = 3$, $\mathrm{FN} = 5$, $\mathrm{TN} = 80$ (total $100$):
- **Precision:** $\frac{12}{12 + 3} = \frac{12}{15} = \mathbf{0.80}$
- **Recall (TPR):** $\frac{12}{12 + 5} = \frac{12}{17} \approx \mathbf{0.706}$
- **F1:** $\frac{2(12)}{2(12) + 3 + 5} = \frac{24}{32} = \mathbf{0.75}$ (notice harmonic mean $0.75 <$ arithmetic mean $\frac{0.80 + 0.706}{2} = 0.753$!)
- **FPR:** $\frac{3}{3 + 80} = \frac{3}{83} \approx \mathbf{0.036}$ (Specificity $= \frac{80}{83} \approx 0.964$).
- **Accuracy:** $\frac{12 + 80}{100} = 0.92$ (high mainly because $\mathrm{TN} = 80$ dominates!).

## Practice & Cross-Links
- **Checkpoints:** [Q4](../checkpoints/README.md#checkpoint-q4)
- **Related PYQs:** [Q01](../../../Pyqs/ml/q01/README.md), [Q02](../../../Pyqs/ml/q02/README.md), [Q03](../../../Pyqs/ml/q03/README.md), [Q18](../../../Pyqs/ml/q18/README.md)
- **Navigation:** [← Previous](../card-05/README.md) • [All ML Cards](../README.md) • [Next →](../card-07/README.md)
