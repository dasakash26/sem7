# Lecture 23 · Convolutional Neural Networks (CNN)

[Video](https://www.youtube.com/watch?v=axHXszuq4eM&list=PLW5Q_JcFMZa8&index=24) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=axHXszuq4eM>

#### Core Concepts

- **CNN Architectural Pipeline (Computer Vision / Image Classification)**,:

  1.  **Input Image:** Represented numerically as an $N \times N$ pixel matrix (e.g., binary grayscale: `1` = bright, `0` = dark).

  2.  **Convolution Layer:** Slides small **filters (kernels)** across the image with a given **stride** (number of cells shifted per step; stride $= 1$ shifts 1 cell, stride $= 2$ shifts 2 cells,), performing element-wise multiplication and summation to generate a **Feature Map**. Multiple filters learn distinct features (e.g., vertical vs. horizontal brightness transitions,).

  3.  **ReLU (Rectified Linear Unit):** Replaces all negative feature map values with `0`: $\text{ReLU}(x) = \max(0, x)$. (Also contrasts Sigmoid and $\tanh(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}}$.)

  4.  **Pooling Layer:** Downsamples feature maps over sub-windows (e.g., $2 \times 2$) via **Max Pooling** (extracts strongest feature) or **Average Pooling** (mean of block),.

  5.  **Flattening:** Converts the 2D pooled feature map row-by-row into a **1D feature vector** to feed into standard neural network input neurons.

  6.  **Fully Connected Layer + Softmax:** Computes class logits $z_c = \sum_i w_{ci} x_i + b_c$ and converts them into class probabilities via Softmax,.

- **Filter Learning:** Filter weights are not hand-fixed in practice; they are initialised and learned iteratively via forward propagation, loss calculation, backpropagation, and gradient descent ($w_{\text{new}} = w_{\text{old}} - \eta \frac{dL}{dw}$),.

#### Mathematical Formulas & Worked Numericals

- **Vertical vs. Horizontal Edge Filters ($3 \times 3$):**

  - Vertical brightness transition (left vs. right): $\begin{bmatrix} 1 & 0 & -1 \\ 1 & 0 & -1 \\ 1 & 0 & -1 \end{bmatrix}$,.

  - Horizontal brightness transition (top vs. bottom): $\begin{bmatrix} 1 & 1 & 1 \\ 0 & 0 & 0 \\ -1 & -1 & -1 \end{bmatrix}$.

- **Worked Numerical 1 ($5 \times 5$ Image $\ast$ $3 \times 3$ Vertical Filter, Stride $= 1$)**:

  - Produces a $3 \times 3$ feature map via element-wise dot products across sliding $3 \times 3$ windows (e.g., top-middle window yields $1 + 1 + 1 = \mathbf{3}$; next window yields $\mathbf{3}$; subsequent window yields $1 - 1 + 1 - 1 = \mathbf{0}$).

  - ReLU converts any $-1$ entries to $0$; $2 \times 2$ Max Pooling reduces the $3 \times 3$ map to $2 \times 2$.

- **Worked Numerical 2 ($4 \times 4$ Feature Map $\to$ $2 \times 2$ Max Pooling)**:

  - Four non-overlapping $2 \times 2$ quadrants yield maxima $6, 5, 7, 9 \implies \begin{bmatrix} 6 & 5 \\ 7 & 9 \end{bmatrix}$.

- **Worked Numerical 3 (Softmax Classification)**:

  - Given class logits $z_{\text{Cat}} = 2.0$, $z_{\text{Dog}} = 1.0$:

    $$P(\text{Cat}) = \frac{e^2}{e^2 + e^1}, \qquad P(\text{Dog}) = \frac{e^1}{e^2 + e^1}$$

#### Instructor Suggestions

- Always apply **ReLU before Pooling**. Be prepared to demonstrate step-by-step CNN simulations (convolution with stride, ReLU, pooling, flattening, Softmax).

**Progress Report:** Completed **Lectures 1–23** of 39.

**Next Continuation Point:** **ML Lecture 24** through **ML Lecture 35**, followed by **Revision Sessions 1–4**.

Continue extracting the next batch (ML Lectures 24 to 28)?
