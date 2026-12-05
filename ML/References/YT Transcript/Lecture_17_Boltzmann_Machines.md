# Lecture 17 · Boltzmann Machines

[Video](https://www.youtube.com/watch?v=1HJwh6nQr6w&list=PLW5Q_JcFMZa8&index=18) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** [ML Lecture 17- Boltzmann Machines](http://www.youtube.com/watch?v=1HJwh6nQr6w)

#### Core Concepts

- **Structural Division:** Neurons are partitioned into **Visible Units ($v$)** (representing observed input data) and **Hidden Units ($h$)** (learning underlying latent features). In an unrestricted Boltzmann Machine, every neuron still connects symmetrically to every other neuron (no self-connections).

- **Hopfield Net vs. Boltzmann Machine (Deterministic vs. Stochastic):**

  - **Hopfield Net:** Deterministic—if the local field opposes the neuron's state, it flips immediately with certainty.

  - **Boltzmann Machine:** **Stochastic (Probabilistic)**—uses binary states $\{0, 1\}$, converts the total input $h_i$ into an activation probability via the **Sigmoid function**, and then samples a **random number** $r \in [0, 1]$ to decide whether the neuron turns ON (`1`) or OFF (`0`).

- **Why Random Sampling Is Mandatory:** Thresholding probability at $0.5$ (e.g., setting state to `1` whenever $P > 0.5$) would collapse the machine back into a deterministic model. Comparing a uniform random number $r \in [0, 1]$ against $P(x_i = 1)$ preserves true stochastic exploration.

- **Energy–Probability Inversion:** Lower energy configurations have exponentially higher probability of occurring. Training reshapes the **energy landscape** so frequent training patterns occupy the lowest-energy valleys.

- **Weights vs. Biases:** Weights ($w_{ij}$) learn pairwise **relationships/correlations** between neurons; biases ($b_i$) learn an **individual neuron's activation tendency**.

#### Mathematical Formulas and Worked Numericals

- **Configuration Energy & Boltzmann Distribution:**

  $$E(x) = -\sum_{i < j} w_{ij} x_i x_j - \sum_i b_i x_i, \qquad P(x) = \frac{e^{-E(x)/T}}{Z}, \qquad Z = \sum_{x'} e^{-E(x')/T}$$

  (Temperature $T = 1$ in standard simplified calculations; $Z$ is the partition/normalisation function.)

- **Stochastic Neuron Activation (Sigmoid):**

  $$h_i = \sum_{j \neq i} w_{ij} x_j + b_i, \qquad P(x_i = 1) = \sigma(h_i) = \frac{1}{1 + e^{-h_i}}$$

  - If $h_i = +2$: $P(x_i = 1) = \frac{1}{1 + e^{-2}} \approx \mathbf{0.88}$ ($88\%$).

  - If $h_i = -2$: $P(x_i = 1) = \frac{1}{1 + e^{2}} \approx \mathbf{0.12}$ ($12\%$).

  - **Random Number Sampling:** For $P = 0.881$, if random $r = 0.72 < 0.881 \implies x_i = 1$; if $r = 0.95 > 0.881 \implies x_i = 0$.

- **3-Neuron Energy Landscape Numerical ($2^3 = 8$ configurations, $b_i = 0$):**

  - Given learned weights $w_{12} = +2$, $w_{13} = -1$, $w_{23} = -1$:

  - Pattern $(1, 1, 0)$ yields $E = -w_{12}(1)(1) = \mathbf{-2}$ (lowest energy $\implies$ highest Boltzmann weight $e^{-(-2)} = e^2$, strongly favoured).

  - Pattern $(0, 0, 0)$ yields $E = 0 \implies e^0 = 1$.

- **Weight & Bias Update Rules (Contrastive Learning):**

  $$\Delta w_{ij} = \eta \left( \langle x_i x_j \rangle_{\text{data}} - \langle x_i x_j \rangle_{\text{model}} \right), \qquad \Delta b_i = \eta \left( \langle x_i \rangle_{\text{data}} - \langle x_i \rangle_{\text{model}} \right)$$

  - **Numerical Update ($\eta = 0.1$, training pattern `1, 1, 0`):**

    - For $w_{12}$: $\langle v_1 v_2 \rangle_{\text{data}} = 1$, $\langle v_1 v_2 \rangle_{\text{model}} = 0.25 \implies \Delta w_{12} = 0.1(1 - 0.25) = +0.075$ (weight increases from $0.1 \to 0.4 \to \dots \to 2.0$ over iterations).

    - For $w_{13}$: $\langle v_1 v_3 \rangle_{\text{data}} = 0$, $\langle v_1 v_3 \rangle_{\text{model}} = 0.25 \implies \Delta w_{13} = 0.1(0 - 0.25) = -0.025$ (weight decreases).

    - For $w_{23}$: $\langle v_2 v_3 \rangle_{\text{data}} = 0$, $\langle v_2 v_3 \rangle_{\text{model}} = 0 \implies \Delta w_{23} = 0$ (no change).

#### Special Notes and Instructor Suggestions

- **Stopping Criterion:** Halt weight-update iterations once the model's statistical correlation distribution closely resembles the training data distribution.
