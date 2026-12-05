# Lecture 08 · Feed Forward Neural Network (Part 1)

[Video](https://www.youtube.com/watch?v=7QIKBMnPXS4&list=PLW5Q_JcFMZa8&index=8) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** [ML Lecture 8 - Feed Forward Neural Network (Part 1)](http://www.youtube.com/watch?v=7QIKBMnPXS4)

#### Core Concepts

- **Feed-Forward Neural Network (FFNN):** Equivalent to an MLP where signal propagation is strictly forward (Layer $i \to i+1$, no backward or recurrent connections during inference).

- **Architecture Design:** Input layer nodes correspond to extracted features (e.g., shape, colour, brightness, contrast for images). Hidden layer count and neuron counts are determined empirically through hyperparameter tuning and trial-and-error over multiple **epochs** to minimise prediction error.

- **Differentiable Activation Functions & Task-Specific Output Layers:**

| Task | Output Layer Structure | Activation Function |
|----|----|----|
| **Regression** | 1 output node | None / Identity function |
| **Binary Classification** | 1 output node | Logistic (Sigmoid) function: $\sigma(z) = \frac{1}{1 + e^{-w^T x}}$ |
| **Multi-Label Classification** | Multiple output nodes | Independent Logistic (Sigmoid) functions |
| **Multi-Class Classification** | Multiple output nodes | **Softmax** function (normalises weighted sums across classes) |

- **Matrix Representation & Batch Processing:**

  - Network weights between an $n$-node layer and an $m$-node layer are stored in memory as an $n \times m$ weight matrix $W$ (element $w_{ij}$ connects input $i$ to output $j$).

  - **Incoming connections** to output node $j$ correspond to **column $j$** of $W$; **outgoing connections** from input node $i$ correspond to **row $i$** of $W$.

  - For a batch of $N$ input vectors ($N \times n$ matrix $X$), forward propagation computes $Z = XW$ (producing an $N \times m$ matrix), followed by element-wise activation $g(Z)$.

- **Backpropagation Intuition:** Triggered when output error (difference between desired outcome and generated outcome) is non-zero. Propagates error backward from the output layer to the input layer, updating only the weights contributing to the error (using **Stochastic Gradient Descent \[SGD\]** and **Sum of Squared Errors**). Stops once error converges to zero.

#### Mathematical Formulas and Numericals

- **Sigmoid Activation:** $g(z) = \frac{1}{1 + e^{-w \cdot x}}$

- **Matrix Dimensions:** Input batch $X_{N \times n} \times W_{n \times m} = Z_{N \times m}$.

- **Weight Matrix Labelling:** Input-to-hidden weights denoted $V$; hidden-to-output weights denoted $W$; hidden activation $g$, output activation $f$.

#### Special Notes and Instructor Suggestions

- **Conceptual First, Math Second:** Grasp the core purpose of backpropagation (targeted error propagation to update weights) before memorising long partial-derivative chains.

- **Independent Coding Practice:** Avoid relying on generative AI tools to write basic programs from scratch; practice writing code independently to retain fundamentals.
