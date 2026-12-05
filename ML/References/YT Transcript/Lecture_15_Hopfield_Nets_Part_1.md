# Lecture 15 · Hopfield Nets (Part 1)

[Video](https://www.youtube.com/watch?v=FIIgKdIR4ow&list=PLW5Q_JcFMZa8&index=16) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** [ML Lecture 15 - Hopfield Nets (Part 1)](http://www.youtube.com/watch?v=FIIgKdIR4ow)

#### Core Concepts

- **Architecture (Complete Graph / Mesh Topology):** Unlike Feed-Forward Neural Networks (where Layer $i$ connects strictly to Layer $i+1$), a Hopfield Network is a **fully connected, recurrent, symmetric network**. Every neuron connects directly to every other neuron, with **no self-connections** ($w_{ii} = 0$).

- **Symmetry & Edge Count:** Connections are bidirectional with symmetric weights ($w_{ij} = w_{ji}$, forming a symmetric weight matrix $W = W^T$). For $n$ neurons, there are $n(n-1)$ directed connections or $\frac{n(n-1)}{2}$ undirected bidirectional edges.

- **Bipolar Neuron States:** Each neuron acts as a perceptron taking binary bipolar states $s_i \in \{+1, -1\}$.

- **Deterministic State Update (Local Field Rule):** At any step, neuron $i$ computes its **local field** $h_i$ (the weighted sum of outputs from all other neurons $j \neq i$).

  - **No Flip:** If the sign of $h_i$ matches neuron $i$'s current state $s_i$ (i.e., $s_i \cdot h_i > 0$), the neuron does not change state.

  - **Flip:** If the sign of $h_i$ opposes $s_i$ (i.e., $s_i \cdot h_i < 0$), the neuron flips its state to match the field.

- **Asynchronous Updating & Energy Convergence:** When multiple neurons are corrupted by noise, updates are performed **asynchronously** (one neuron at a time, never simultaneously). The network stops flipping when it reaches a **minimum energy state** (stable state / attractor), which corresponds to a stored pattern.

#### Mathematical Formulas and Worked Numericals

- **Local Field & Update Rule:**

  $$h_i = \sum_{j \neq i} w_{ij} s_j + b_i, \qquad s_i^{\text{new}} = \begin{cases} +1 & \text{if } h_i > 0 \\ -1 & \text{if } h_i \le 0 \end{cases}$$

  Flip condition: $s_i \cdot \left(\sum_{j \neq i} w_{ij} s_j + b_i\right) < 0$.

- **Worked Numerical 1 (Single-Neuron Flip):** Neuron $N_1$ has current state $s_1 = -1$. Given states of neighbours $N_2, N_3, N_4$ ($+1, +1, -1$) and their weights, the summed contribution yields $h_1 = +5 > 0$. Because $h_1$ opposes $s_1 = -1$, $N_1$ flips to $s_1^{\text{new}} = +1$.

- **Worked Numerical 2 (Noise Recovery on $N_2$):** When $N_2$ is corrupted from $+1$ to $-1$, summing contributions from $N_1, N_3, N_4, N_5$ yields $h_2 = +4 > 0$, forcing $N_2$ to flip back to $+1$ and restoring the pattern.

#### Special Notes and Instructor Suggestions

- **No Explicit Memory Storage:** Patterns are **not** stored in individual neurons or memory chips; they are encoded implicitly across the network's weight matrix as low-energy stable states.
