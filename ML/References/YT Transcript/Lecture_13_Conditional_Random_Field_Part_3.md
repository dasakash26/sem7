# Lecture 13 · Conditional Random Field (Part 3)

[Video](https://www.youtube.com/watch?v=FDjXAmJanyM&list=PLW5Q_JcFMZa8&index=14) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** [ML Lecture 13 - Conditional Random Field (Part 3)](http://www.youtube.com/watch?v=FDjXAmJanyM)

#### Core Concepts

- **Partition Function $Z(x)$:** Normalisation constant summing the exponentiated scores of all possible label sequences for input $x$. Guarantees that sequence probabilities lie in $(0, 1)$ and sum to $1$.

- **CRF Training & Weight Update Pipeline:**

  1.  Start with current **feature weights** $w$.

  2.  Compute **sequence scores** $\text{Score}(x, y)$ (emission + transition).

  3.  Exponentiate scores and sum to obtain the **Partition Function** $Z(x)$.

  4.  Compute normalised **sequence probabilities** $P(y \mid x)$.

  5.  Compute **Expected Feature Counts** under the current model and compare against **Observed Feature Counts** from ground-truth training data.

  6.  Compute the **Gradient** ($\text{Observed} - \text{Expected}$) and update weights using the learning rate $\eta$.

- **Gradient Direction Rule:**

  - If $\text{Observed} > \text{Expected}$ (positive gradient): The model under-predicts the feature $\implies$ **increase weight**.

  - If $\text{Observed} < \text{Expected}$ (negative gradient): The model over-predicts an invalid feature $\implies$ **decrease weight**.

#### Mathematical Formulas and Worked Numericals

- **Conditional Probability & Partition Function:**

  $$P(y \mid x) = \frac{e^{\text{Score}(x, y)}}{Z(x)}, \qquad Z(x) = \sum_{y'} e^{\text{Score}(x, y')}$$

- **Weight Update Equation:**

  $$w_{\text{new}} = w_{\text{old}} + \eta \cdot (\text{Observed Count} - \text{Expected Count})$$

- **Worked Numerical 1 (Gradient Weight Update — 2 Training Sentences: `"Sohan lives in Kolkata"`, `"Kolkata is beautiful"`):**

  - **Case A — Valid Feature (`Kolkata` $\to$ `B-LOC`):**

    - Observed count across both sentences $= 1 + 1 = 2$.

    - Current model predicts $P(\text{B-LOC}) = 0.7$ (Sentence 1) and $0.8$ (Sentence 2) $\implies$ Expected count $= 0.7 + 0.8 = 1.5$.

    - Gradient $= 2 - 1.5 = +0.5$. With $w_{\text{old}} = 1.0$ and $\eta = 0.1$:

      $$w_{\text{new}} = 1.0 + 0.1(0.5) = \mathbf{1.05}$$

  - **Case B — Invalid Feature (`Kolkata` $\to$ `PER`):**

    - Observed count $= 0$; Expected count $= 0.6 \implies$ Gradient $= 0 - 0.6 = -0.6 \implies$ weight is reduced.

- **Worked Numerical 2 (Partition Function — `"Sohan Kolkata"`, labels `P`, `L`, $2^2 = 4$ combinations):**

| Label Sequence | Raw Score | $e^{\text{Score}}$ | Normalised Probability $P(y \mid x) = e^{\text{Score}} / Z(x)$ |
|----|----|----|----|
| `P, P` | $1$ | $e^1 \approx 2.718$ | $\approx 0.102$ ($10.2\%$) |
| **`P, L`** | **$3$** | **$e^3 \approx 20.086$** | **$\approx 0.757$ ($75.7\%$)** |
| `L, P` | $0$ | $e^0 = 1.000$ | $\approx 0.038$ ($3.8\%$) |
| `L, L` | $1$ | $e^1 \approx 2.718$ | $\approx 0.102$ ($10.2\%$) |

    *   **Partition Function:** $Z(x) = e^1 + e^3 + e^0 + e^1 \approx \mathbf{26.522}$.
    *   **Key Observation:** Probabilities sum to $\approx 1$; no sequence reaches $100\%$ because all competing sequences retain positive exponentiated mass.

#### Special Notes and Instructor Suggestions

- **Exam Focus:** Both the **Partition Function normalisation** and the **Observed vs. Expected weight update** calculations are high-priority exam concepts.
