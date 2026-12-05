# Lecture 22 · Regularization & Optimization in Deep Neural Networks

[Video](https://www.youtube.com/watch?v=nwP7_u0vy8s&list=PLW5Q_JcFMZa8&index=23) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=nwP7_u0vy8s>

#### Core Concepts

- **Optimisation Algorithms**: Adjust weights/biases to minimise the loss function $L(w)$ using the gradient $\frac{dL}{dw}$ (rate of change of loss with respect to weight).

  - **Batch Gradient Descent (BGD / Vanilla GD)**: Computes gradients across all training examples, averages them, and updates weights **once per epoch**.

  - **Stochastic Gradient Descent (SGD)**: Updates weights **immediately after each example/batch**, using the newly updated weight for the next step (for $k$ batches, performs $k$ updates per epoch).

  - **Mini-Batch Gradient Descent (MBGD)**: Divides data into small mini-batches (even uneven ones, e.g., $2 + 1$), averages gradients per mini-batch, and updates after each mini-batch.

  - **Momentum & Adam Optimiser**: Maintain exponentially weighted moving averages of past gradients (using retention factor $\beta$) to accelerate convergence. Adam tracks both first moment ($m_t$, mean) and second moment ($v_t$, uncentred variance) with numerical stability constant $\epsilon$.

- **Regularisation Techniques (Preventing Overfitting)**,:

  - **General Form:** $L_{\text{reg}}(w) = L(w) + \lambda R(w)$, where $\lambda$ is regularisation strength ($\lambda = 0$ disables penalty; overly large $\lambda$ causes **underfitting**).

  - **L1 Regularisation (Lasso)**: $R(w) = \sum_i \vert{}w_i\vert{}$. Linear penalty that drives unimportant weights to **exact zero**, producing **sparse models**.

  - **L2 Regularisation (Ridge)**: $R(w) = \frac{1}{2}\sum_i w_i^2$. Penalises large weights and shrinks them smoothly toward zero without typically forcing exact zeros.

  - **Dropout**: Randomly deactivates a subset of neurons during training (mask changes across epochs) to prevent co-adaptation.

  - **Early Stopping**: Halts training using a **patience** threshold when validation loss stops improving.

  - **Data Augmentation**: Expands training data via label-preserving transformations (small rotations, horizontal flips, cropping, resizing).

#### Mathematical Formulas & Worked Numericals

- **Gradient Descent Update Rule:** $w_{\text{new}} = w_{\text{old}} - \eta \frac{dL}{dw}$. (The $\frac{1}{2}$ factor in $L = \frac{1}{2}(\hat{y} - y)^2$ exists solely to cancel the $2$ upon differentiation.)

- **Momentum & Adam Equations**:

  - Momentum: $w_{\text{new}} = w_{\text{old}} - \eta v_t$.

  - Adam: $m_t = \beta_1 m_{t-1} + (1 - \beta_1) g_t$, $v_t = \beta_2 v_{t-1} + (1 - \beta_2) g_t^2$, $w_{\text{new}} = w_{\text{old}} - \eta \frac{m_t}{\sqrt{v_t} + \epsilon}$.

- **Worked Numerical 1 (Single-Variable GD)**:

  - $L(w) = \frac{1}{2}(w - 4)^2 \implies \frac{dL}{dw} = w - 4$. Given $w_0 = 0, \eta = 0.5$:

  - Iter 1: $g = -4 \implies w_1 = 0 - 0.5(-4) = \mathbf{2}$.

  - Iter 2: $g = 2 - 4 = -2 \implies w_2 = 2 - 0.5(-2) = \mathbf{3}$.

  - Iter 3: $w_3 = \mathbf{3.5}$, converging toward $4$.

- **Worked Numerical 2 (BGD vs. SGD vs. MBGD on $\hat{y} = wx$)**:

  - Dataset: $(1, 2), (2, 4), (3, 6)$; $L = \frac{1}{2}(wx - y)^2 \implies \frac{dL}{dw} = (wx - y)x$; $w_0 = 0, \eta = 0.1$.

  - **BGD:** $g_1 = -2, g_2 = -8, g_3 = -18 \implies g_{\text{avg}} = -\frac{28}{3} \implies$ single update per epoch.

  - **SGD:** Updates after each sample (e.g., $w_1 = 0 - 0.1(-2) = 0.2$, then uses $w = 0.2$ for sample $(2, 4)$, etc.).

  - **MBGD (Batch 1: $(1,2),(2,4)$; Batch 2: $(3,6)$):** Batch 1 avg gradient $= \frac{-2 + (-8)}{2} = -5 \implies w_1 = 0 - 0.1(-5) = \mathbf{0.5}$. Batch 2 uses $w = 0.5$ to update to $w_2 = \mathbf{1.85}$ (transcript states $1.885$).

- **Worked Numerical 3 (L1 Penalty)**: For weights $w = [2, -1, 0.5]$ and $\lambda = 0.1$: $R_{L1}(w) = \vert{}2\vert{} + \vert{}-1\vert{} + \vert{}0.5\vert{} = 3.5 \implies \lambda R_{L1}(w) = 0.35$.

#### Instructor Suggestions

- **Exam Alert:** Numerical comparisons of **BGD, SGD, and MBGD** on small datasets will appear in the semester examination. Memorise the Momentum and Adam update equations by writing them out on paper.
