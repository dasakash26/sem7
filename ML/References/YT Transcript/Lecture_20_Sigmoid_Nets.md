# Lecture 20 · Sigmoid Nets

[Video](https://www.youtube.com/watch?v=Mu5BmisX5Mw&list=PLW5Q_JcFMZa8&index=21) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=Mu5BmisX5Mw>

#### Core Concepts

- **Definition**: Not a standalone architecture like Hopfield Nets or Autoencoders, but any neural network whose neurons apply the **Sigmoid activation function** to weighted inputs (used in Boltzmann Machines, RBMs, and Autoencoders—*not* in Hopfield Networks, which compare raw local fields directly,).

- **Soft Activation vs. Hard Binary Outputs**,: Traditional perceptrons output hard binary step values $\{0, 1\}$. Sigmoid nets produce **soft, continuous probability activations** strictly bounded in $(0, 1)$.

- **Three Core Properties of Sigmoid**:

  1.  **Bounded Output:** Maps any finite real input into $(0, 1)$.

  2.  **Non-Linearity:** Enables multi-layer networks to learn non-linear input–output relationships.

  3.  **Differentiability:** Enables gradient computation and **backpropagation** for weight/bias updates.

- **Deterministic Thresholding vs. Stochastic Sampling**: Thresholding output at $0.5$ yields deterministic class prediction (Class 1 if $>0.5$). In stochastic models (BM/RBM), a uniform random number $r \in [0, 1]$ is compared against the sigmoid probability; e.g., for $P = 0.7039$, running 1,000 times activates the neuron $\approx 703$ times and leaves it off $\approx 297$ times.

#### Mathematical Formulas & Worked Numericals

- **Weighted Sum & Sigmoid Activation:**

  $$z = w^T x + b = \sum_{i} w_i x_i + b, \qquad \sigma(z) = \frac{1}{1 + e^{-z}}$$

- **Worked Numerical (2-Input $\to$ 2-Hidden $\to$ 1-Output Sigmoid Net)**:

  - Input $x = [1, 0]$; weights $w_{11}, w_{21}$ and bias $b_1$ yield $z_{h_1} = 1.5 \implies h_1 = \sigma(1.5)$.

  - Hidden neuron 2 receives $z_{h_2} = -1 \implies h_2 = \sigma(-1)$.

  - Output neuron computes weighted sum of $(h_1, h_2)$ plus bias and applies sigmoid $\implies \hat{y} = \mathbf{0.7039}$,.

#### Instructor Suggestions

- **Module Milestone:** Concludes **Module 5** (Hopfield Networks, Boltzmann Machines, RBMs, Autoencoders, Sigmoid Nets).
