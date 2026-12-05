# Lecture 06 · Artificial Neural Networks & Perceptrons

[Video](https://www.youtube.com/watch?v=t04vCl0TcCA&list=PLW5Q_JcFMZa8&index=6) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** [ML Lecture 6 - Artificial Neural Networks & Perceptrons](http://www.youtube.com/watch?v=t04vCl0TcCA)

#### Core Concepts

- **Biological Inspiration:** Biological neurons consist of the **soma** (cell body and nucleus), **dendrites** (input receivers), **axon** (originating at the axon hillock, insulated by a myelin sheath with Nodes of Ranvier), and **synapses** (junctions connecting one neuron's axon to another's dendrites).

- **Artificial Neuron Model:** Inputs $x_1, \dots, x_n$ are multiplied by **synaptic weights** $w_1, \dots, w_n$, summed ($\sum w_i x_i$), and passed through an **activation/threshold function**. Weights encode importance: **excitatory** (positive), **inhibitory** (negative), or **irrelevant** ($\approx 0$).

- **Network Architecture & Notation:**

  - Consists of an **Input Layer**, one or more **Hidden Layers**, and an **Output Layer** (Hidden and Output layers are the **active layers**).

  - Notation encodes node counts per layer: e.g., `3-4-4-4-1` (3 inputs, three hidden layers of 4 nodes each, 1 output), `5-2-5`, `4-6-5-3`.

- **Neural Network Topologies:**

| Topology | Structural Rule | Key Property |
|----|----|----|
| **Fully Connected (Mesh)** | Every node connects to every other node (no layers). | High fault tolerance; for $n$ nodes with bidirectional links, total connections $= \frac{n(n-1)}{2}$. |
| **Layered Network** | Nodes partitioned into layers; no connections from layer $j$ to $k$ if $j > k$. | Strictly forward progression across layers. |
| **Acyclic Network** | Subclass of layered networks; no intra-layer connections ($i = j$ / self-loops forbidden; $i < j$ only). | Cycle-free graph. |
| **Feedforward Network** | Subclass of acyclic networks; connections allowed strictly from layer $i$ to $i+1$ only. | All feedforward networks are acyclic, but not vice versa. |
| **Recurrent Network** | Includes feedback/self-loop connections. | Supports sequential/temporal memory. |
| **Modular Network** | Separate task-specific modules with sparse interconnections. | Mirrors modular software subroutines. |

- **Training, Learning, and Deep Learning:**

  - **Training vs. Learning:** *Training* is the process of adjusting weights and biases to minimise output **error** (gap between predicted and desired output); *Learning* is the internal adaptation mechanism, split into **Parameter Learning** (weight updates) and **Structure Learning** (topology changes).

  - **Hebbian Learning (Unsupervised):** *"Neurons that fire together, wire together."*

  - **Deep Learning Preview:** State-of-the-art architectures stack hundreds of hidden layers for hierarchical feature extraction (e.g., raw pixels $\to$ edges $\to$ edge combinations $\to$ facial features $\to$ identity) and use **Convolution + Max Pooling** for images.

#### Mathematical Formulas and Numericals

- **Weighted Sum:** $S = \sum_{i=1}^{n} w_i x_i$; neuron fires if $S > \text{threshold}$.

- **Fully Connected Links:** $\binom{n}{2} = \frac{n(n-1)}{2}$ bidirectional connections for $n$ nodes.

- **Perceptron Decision Example (Concert Attendance):**

  - Evaluates 5 binary criteria ($0$ = No, $1$ = Yes): Artist is good ($1$), Weather is good ($0$, e.g., weight $0.6$), Friend will come ($1$), Food served ($0$), Alcohol served ($1$).

  - Computes $\sum w_i x_i$ against a threshold (e.g., $1.5$). A **low threshold** represents high eagerness (fires easily even if few conditions hold); a **high threshold** enforces strict criteria before firing.

#### Special Notes and Instructor Suggestions

- **Module Milestone:** Introduces **Module 3** (ANN and Perceptrons). A follow-up lecture will complete Perceptrons and Multi-Layer Perceptrons (MLPs) with mathematical derivations.

- **Scope Guidance:** Do not study Deep Learning (CNNs, pooling, hundreds of layers) in depth yet—it is covered thoroughly in a later module.

To preview how the Artificial Neural Network foundations introduced in Lecture 6 scale into multi-layer architectures, loss curves, epochs, and gradient descent later in the course, see [ML Lecture 21 - Introduction to Deep Neural Networks](https://www.youtube.com/watch?v=YPHJEPAgTME).

Continue extracting the next batch (ML Lectures 7 to 10)?
