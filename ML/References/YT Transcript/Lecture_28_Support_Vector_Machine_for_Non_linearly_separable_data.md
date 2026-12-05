# Lecture 28 · Support Vector Machine (for Non-linearly separable data)

[Video](https://www.youtube.com/watch?v=BFFO8dW_Dfs&list=PLW5Q_JcFMZa8&index=29) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=BFFO8dW_Dfs>

#### Core Concepts

- **Non-Linearly Separable Data**: Data arrangements (e.g., concentric circles or XOR-style diagonally opposite quadrants) where no straight line in the original input space can separate the classes.

- **Feature Space Transformation ($\phi(x)$)**,: Maps original 2D inputs $(x_1, x_2)$ into a higher-dimensional 3D space where the classes *become* linearly separable by a plane $w^T \phi(x) + b = 0$. Projecting that plane back to 2D yields a non-linear (circular/curved) decision boundary.

- **Kernel Trick & RBF Kernel**,: Avoids manually engineering $\phi(x)$ by using a **Kernel Function** $K(x, x')$ that implicitly computes similarity in a high-dimensional feature space:

  - **Radial Basis Function (RBF) Kernel:** $K(x, x') = e^{-\gamma \Vert{}x - x'\Vert{}^2}$, where $\gamma$ controls how rapidly similarity decays with Euclidean distance.

  - **Polynomial Kernel (Degree 2):** Implicitly captures quadratic and interaction terms.

- **Soft Margin Formulation**,: Introduces slack variables $\xi_i \ge 0$ ($\xi_i > 1$ indicates misclassification) with penalty parameter $C$.

- **Lagrangian Dual & KKT Conditions**,: Uses Lagrange multipliers $\alpha_i \ge 0$ and complementary slackness ($\alpha_i = 0$ for non-support vectors; $\alpha_i > 0$ exclusively for **support vectors** lying on the margin).

#### Mathematical Formulas & Worked Numericals

- **RBF Kernel & Dual Decision Function:**

  $$K(x, x') = \exp(-\gamma \Vert{}x - x'\Vert{}^2), \qquad f(x) = \sum_{i} \alpha_i y_i K(x_i, x) + b$$

  ,

- **Worked Numerical 1 (Concentric Circular Data — 3 Blue, 4 Orange)**:

  - Introduces 3rd feature $z = r^2 = x_1^2 + x_2^2$ (squared Euclidean distance from origin).

  - Blue points have small $r^2$; Orange points have large $r^2$.

  - Learned circular boundary radius $R = 1.4$ ($R^2 = 1.96$).

  - Test point $(0.8, 0.6)$: $r^2 = 0.8^2 + 0.6^2 = \mathbf{1.0} < 1.4^2 \implies$ classified as **Blue**.

- **Worked Numerical 2 (XOR / Sensor Fault Detection — Temperature $x_1$, Vibration $x_2$)**:

  - Classes: Consistent ($-1$) for $(0,0), (1,1)$; Inconsistent ($+1$) for $(0,1), (1,0)$ (diagonally opposite classes—cannot be separated in 2D),.

  - **Transformation:** Introduces interaction feature $x_3 = x_1 x_2$ (alternatively $(x_1 - x_2)^2$ also works), mapping points to 3D: $(0,0,0), (0,1,0), (1,0,0), (1,1,1)$.

  - **Hard Margin Constraints & Lagrangian**,: Minimise $\frac{1}{2}(w_1^2 + w_2^2 + w_3^2)$ subject to $y_i(w_1 x_1 + w_2 x_2 + w_3 x_3 + b) \ge 1$. Constructing the Lagrangian with $\alpha_1, \dots, \alpha_4$ and setting partial derivatives $\frac{\partial \mathcal{L}}{\partial w_1} = \frac{\partial \mathcal{L}}{\partial w_2} = \frac{\partial \mathcal{L}}{\partial w_3} = \frac{\partial \mathcal{L}}{\partial b} = 0$ solves for $w_1, w_2, w_3, b$.

  - Verifying all 4 points against the resulting 3D separating hyperplane reproduces exact ground-truth labels ($-1, +1, +1, -1$); Margin width $= \frac{2}{\sqrt{w_1^2 + w_2^2 + w_3^2}}$.

#### Instructor Suggestions

- **Exam Perspective:** Do not get intimidated by the full KKT/Lagrangian derivation at the end; focus on understanding *why* higher-dimensional feature mapping ($\phi(x)$) and kernels (RBF, Polynomial) resolve non-linearly separable data, and how to classify new test points using the learned decision function,.

**Progress Report:** Completed **Lectures 1–28** of 39.

**Next Continuation Point:** **ML Lectures 29–35** followed by **Revision Sessions 1–4**.

Continue extracting the next batch (ML Lectures 29 to 33)?
