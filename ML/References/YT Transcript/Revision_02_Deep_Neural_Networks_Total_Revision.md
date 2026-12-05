# Revision 02 · Deep Neural Networks (Total Revision)

[Video](https://www.youtube.com/watch?v=8pF0pO9KDwQ&list=PLW5Q_JcFMZa8&index=30) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=8pF0pO9KDwQ>

#### Core Concepts & Key Takeaways

- **Complete Module 6 Review**: Consolidates DFFNN depth (hierarchical features: edges $\to$ shapes $\to$ semantics), **Hyperparameters** (learning rate $\eta$, hidden layers, neurons per layer, batch size, epochs, optimiser choice), and **Training vs. Validation vs. Test** splits.

- **Optimisation & Batch Size Inverse Relationship**: Increasing batch size decreases the number of batches, which directly reduces the number of weight updates per epoch in SGD. BGD updates once per epoch; SGD updates once per batch; MBGD updates per mini-batch.

- **Regularisation Recap**:

  - **L1 (Lasso):** Linear penalty $\lambda \sum \vert{}w_i\vert{}$ eliminates irrelevant features.

  - **L2 (Ridge):** Quadratic penalty $\frac{\lambda}{2}\sum w_i^2$ shrinks large weights smoothly.

  - **Dropout:** Randomly deactivates a fraction of neurons (e.g., $p = 0.5$ keeps 2 of 4 active).

  - **Early Stopping:** Monitors validation loss with a **patience** counter (e.g., patience $= 2$ halts training after 2 consecutive epochs of rising validation loss).

- **CNN & RNN Recap**,: Reviews CNN pipeline (Convolution with Stride $= 1$ vs. $2$, ReLU, Max/Average Pooling, Flattening, Softmax) and RNN unfolding with **One-Hot Vectors** (length $=$ vocabulary size $N$, single `1` at the active token ID).

#### Instructor Suggestions

- **CT-2 Syllabus & Exam Focus:** Class Test 2 covers **Modules 5, 6, and 7**. Memorise the exact update formulas for **Adam** and **Momentum**, and be ready for numericals on **BGD/SGD/MBGD**, **Early Stopping**, **CNN**, and **RNN**.
