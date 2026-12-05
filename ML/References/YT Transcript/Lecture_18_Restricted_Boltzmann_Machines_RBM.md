# Lecture 18 · Restricted Boltzmann Machines (RBM)

[Video](https://www.youtube.com/watch?v=cggSVAJNxss&list=PLW5Q_JcFMZa8&index=19) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** [ML Lecture 18 - Restricted Boltzmann Machines](http://www.youtube.com/watch?v=cggSVAJNxss)

#### Core Concepts

- **The "Restriction" (Bipartite Graph):** Eliminates all **intra-layer connections**—there are **no visible–visible** connections and **no hidden–hidden** connections. Connections exist strictly between **visible and hidden** units, dramatically simplifying probability computation.

- **Dimensionality Reduction & Feature Extraction:** The hidden layer typically contains fewer neurons than the visible layer (e.g., $4$ visible $\to 2$ hidden, or $1000 \to 100$). Hidden units automatically learn compact statistical patterns/features (e.g., vertical edges, horizontal edges, corners in images) from raw visible inputs.

- **Two-Phase RBM Workflow:**

  1.  **Positive Phase (Encoding / Forward Pass):** Feed visible input $v \to$ compute hidden activation probabilities $P(h_j = 1 \mid v) \to$ sample hidden binary states $h$ using random numbers.

  2.  **Negative Phase (Reconstruction / Backward Pass):** From hidden state $h \to$ compute visible reconstruction probabilities $P(v_i = 1 \mid h) \to$ sample reconstructed visible vector $v'$.

  3.  **Comparison & Weight Update:** Compare $v'$ against original $v$. If they mismatch, update weights using the difference between data correlation and model/reconstruction correlation until reconstruction error is minimised.

#### Mathematical Formulas and Worked Numericals

- **Conditional Activation Probabilities:**

  $$P(h_j = 1 \mid v) = \sigma\!\left(\sum_i w_{ij} v_i + b_j^{(h)}\right), \qquad P(v_i = 1 \mid h) = \sigma\!\left(\sum_j w_{ij} h_j + b_i^{(v)}\right)$$

- **Worked Numerical 1 (Minimal RBM: 2 Visible $v_1, v_2 \to 1$ Hidden $h_1$):**

  - Target pattern: $v = (1, 1)$; initial weights $w_{11} = 0.5, w_{21} = 0.5$; bias $b_h = 0$.

  - **Forward:** Input to $h_1 = 0.5(1) + 0.5(1) + 0 = 1.0 \implies P(h_1 = 1 \mid v) = \frac{1}{1 + e^{-1}} \approx \mathbf{0.731}$ ($73.1\%$). Sample $h_1 = 1$ if $r < 0.731$.

  - **Reconstruction (given $h_1 = 1$):** Input to $v_1 = 0.5(1) + 0 = 0.5 \implies P(v_1 = 1 \mid h_1) = \frac{1}{1 + e^{-0.5}} \approx \mathbf{0.622}$ ($62.2\%$). If random $r_1 = 0.4 < 0.622 \implies v_1' = 1$; if $r_1 = 0.9 > 0.622 \implies v_1' = 0$.

  - **Weight Update ($\eta = 0.1$):** If $\langle v_1 h_1 \rangle_{\text{data}} = 0.8$ and $\langle v_1 h_1 \rangle_{\text{model}} = 0.5$:

    $$\Delta w_{11} = 0.1(0.8 - 0.5) = +0.03 \implies w_{11}^{\text{new}} = 0.5 + 0.03 = \mathbf{0.53}$$

    Across iterations, $w_{11}$ climbs ($0.50 \to 0.53 \to 0.57 \to 0.62 \dots$) until reconstruction stabilises.

- **Worked Numerical 2 (4 Visible $\to 2$ Hidden RBM):**

  - Input $v = (1, 1, 0, 0)$: $h_1$ learns the first pair $(v_1, v_2)$ and activates with $P(h_1 = 1 \mid v) = \mathbf{98.2\%} \implies h = (1, 0)$.

  - Reconstruction from $h = (1, 0)$ yields $P(v_1 = 1 \mid h) = 88\%$ and $P(v_2 = 1 \mid h) = 88\%$, regenerating $(1, 1, 0, 0)$ in $\approx 880$ out of $1000$ stochastic runs. If a run mis-reconstructs $(1, 1, 1, 0)$, the excess model correlation on $v_3 h_1$ yields a negative $\Delta w_{31}$, decreasing $w_{31}$.

#### Special Notes and Instructor Suggestions

- **Implementation Note:** In Python, stochastic sampling is implemented using `random.random()` from the standard `random` module to generate uniform values in $[0, 1]$ for comparison against sigmoid probabilities.

- **Core Conceptual Check:** Always remember that RBM weights encode the **energy landscape** (minimum energy = highest probability), not literal bit storage.

Continue extracting the next batch (ML Lectures 19 to 22)?
