# Lecture 09 · Feed Forward Neural Network (Part 2)

[Video](https://www.youtube.com/watch?v=8U8dcgCCc6A&list=PLW5Q_JcFMZa8&index=9) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** [ML Lecture 9 - Feed Forward Neural Network (Part 2)](http://www.youtube.com/watch?v=8U8dcgCCc6A)

#### Core Concepts

- **Forward Pass vs. Backward Pass:**

  - **Forward Pass:** Adds bias at each layer, multiplies by weights, applies activation, and passes outputs sequentially from input $\to$ hidden layers ($k$ nodes) $\to$ output layer.

  - **Backward Pass:** Computes output error, computes local gradients ($\delta$) starting from the last layer, and propagates updates backward layer-by-layer to the first layer.

- **Loss / Objective Functions:** Quantify prediction quality to drive weight updates:

  - **Mean Squared Error (MSE) / Sum of Squared Errors (SSE):** Squares the difference between predicted and actual values specifically to **eliminate negative error terms**.

  - **Mean Absolute Error (MAE):** Uses absolute differences.

  - **Cross-Entropy Loss:** Standard loss function for binary ($y \in \{0, 1\}$, predictions $p$ and $1-p$) and multi-class classification.

- **Training Best Practices:**

  - **Weight Initialisation:** **Never initialise weights to `0`** (zero weights nullify the significance/impact of their corresponding inputs). Initialise with small random values in the range **$[-1, +1]$**.

  - **Early Stopping:** Halt backpropagation as soon as validation/output error is minimised to avoid unnecessary computation and overfitting; retain the weight configuration yielding the best result.

- **Depth vs. Width Trade-off:**

  - A single hidden layer is theoretically a universal approximator for Boolean functions, but requires an **exponentially large number of units** (high width).

  - **Deeper networks** (more hidden layers) can represent complex non-linear functions (e.g., facial recognition, handwritten digit recognition) using **far fewer total neurons** than shallow, wide networks.

#### Mathematical Formulas and Numericals

- **Connection Count Example:** For a `5-3-3` FFNN (5 input nodes, 3 hidden nodes, 3 output nodes):

  - Input-to-hidden connections $= 5 \times 3 = 15$ weights.

  - Hidden-to-output connections $= 3 \times 3 = 9$ weights.

- **Weight Update Illustration:** If a weak weight (e.g., $w_9 = 0.01$) fails to fire a neuron, backpropagation reinforces it (e.g., updating $w_9$ from $0.01 \to 0.56$) so the weighted sum crosses the firing threshold.

#### Special Notes and Instructor Suggestions

- **Module Milestone:** Concludes Feed-Forward Neural Networks and Backpropagation; next module transitions to **Hidden Markov Models (HMM)**.

- **Exam Preparation:** Focus on understanding the loss functions (MSE, Cross-Entropy), weight initialisation rules ($[-1, +1]$, never $0$), early stopping, and the depth-vs-width trade-off rather than memorising dense derivation slides verbatim.
