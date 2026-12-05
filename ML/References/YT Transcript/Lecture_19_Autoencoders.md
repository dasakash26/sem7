# Lecture 19 · Autoencoders

[Video](https://www.youtube.com/watch?v=qIZmgWZdv_4&list=PLW5Q_JcFMZa8&index=20) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=qIZmgWZdv_4>

#### Core Concepts

- **Architecture & Two-Phase Mechanism**: An unsupervised / self-supervised neural network (no annotated labels required) structurally analogous to an RBM, operating in two phases:

  1.  **Encoder Phase**: Compresses high-dimensional input data $x$ into a lower-dimensional **latent representation** (bottleneck) $z = f_\theta(x)$. Must preserve essential statistical features (e.g., eye/nose/mouth positions in a face, or stroke patterns in digits) rather than copying pixels,.

  2.  **Decoder Phase**: Reconstructs the original input from the latent bottleneck: $\hat{x} = g_\phi(z)$.

- **Automatic Feature Extraction & Dimensionality Reduction**: Because the bottleneck has far fewer neurons than the input (e.g., $784 \text{ pixels} \to 128 \to 32$,, or $784 \to 20$), the network is forced to learn compact latent combinations of input features.

- **Training & Stopping Criterion**,: Computes reconstruction error between $x$ and $\hat{x}$ using **Mean Squared Error (MSE)**, backpropagates the error to update encoder/decoder weights, and stops when MSE is minimised.

- **Anomaly Detection Application**: Normal data produces low reconstruction error; anomalous inputs deviate from learned patterns and yield high reconstruction error.

#### Mathematical Formulas & Worked Numericals

- **Encoder & Decoder Mappings:** $z = f_\theta(x)$, $\hat{x} = g_\phi(z)$; objective $\hat{x} \approx x$.

- **Mean Squared Error (MSE) Loss:** $\text{MSE} = \frac{1}{n}\sum_{i=1}^{n}(x_i - \hat{x}_i)^2$.

- **Worked Numerical 1 (4D $\to$ 2D $\to$ 4D Compression & MSE Convergence)**,:

  - Input $x = [1, 0, 1, 1] \to$ Encoder compresses to 2D latent vector $[0.8, 0.2] \to$ Decoder outputs $\hat{x} = [0.9, 0.1, 0.8, 0.95]$.

  - $\text{MSE} = \frac{1}{4}\big[(1-0.9)^2 + (0-0.1)^2 + (1-0.8)^2 + (1-0.95)^2\big]$.

  - After iterative weight updates, $\hat{x}$ improves to $[0.98, 0.02, 0.97, 0.03]$ (for target $[1, 0, 1, 0]$), shrinking MSE substantially.

- **Worked Numerical 2 (Exact Sigmoid Latent Calculation)**:

  - For 4D input $x = [1, 0, 1, 0]$ mapped to 2 latent neurons $z_1, z_2$ via weight matrix $W$ and biases $b_1, b_2$:

  - $h_1 = \sum_{j=1}^4 w_{1j}x_j + b_1 = 1.0 \implies z_1 = \sigma(1.0) = \frac{1}{1+e^{-1}} = \mathbf{0.731}$.

  - $h_2 = \sum_{j=1}^4 w_{2j}x_j + b_2 = 0.6 \implies z_2 = \sigma(0.6) = \mathbf{0.646}$.

  - Latent vector $z = [0.731, 0.646]$.

  - Initial decoded output $\hat{x}$ (e.g., $[0.693, 0.605, \dots]$) has large MSE; backpropagation updates weights until $\hat{x}$ converges toward $[0.98, 0.02, \dots]$,.

#### Instructor Suggestions

- Remember that autoencoders do not "memorise" raw data in storage; all compressed knowledge resides in the learned weight matrices.
