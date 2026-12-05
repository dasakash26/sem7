# Lecture 26 · Linear Discriminant Analysis (LDA)

[Video](https://www.youtube.com/watch?v=deDZdzTCcWI&list=PLW5Q_JcFMZa8&index=27) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=deDZdzTCcWI>

#### Core Concepts

- **Central Objective of Fisher's LDA**,: Find a projection direction vector $w$ that simultaneously:

  1.  **Maximises separation between class means** (keeps class centres far apart).

  2.  **Minimises within-class variance/scatter** (keeps points within each class tightly concentrated to prevent overlap).

- **Dimensionality Reduction & Classification**: Projects 2D (or $d$-dimensional) feature vectors onto a 1D scalar score $y = w^T x$ without applying Sigmoid. For equal class priors and shared covariance, the decision threshold is the **midpoint** of the projected class means.

- **Multi-Class Extension ($C$ Classes)**: Computes individual class means $\mu_1, \dots, \mu_C$, overall mean $\mu$, total within-class scatter $S_W = \sum_c S_c$, and between-class scatter $S_B$ measuring each class mean's deviation from $\mu$.

#### Mathematical Formulas & Derivation

- **Class Mean & Within-Class Scatter Matrix**:

  $$\mu_c = \frac{1}{N_c}\sum_{x_i \in c} x_i, \qquad S_c = \sum_{x_i \in c} (x_i - \mu_c)(x_i - \mu_c)^T, \qquad S_W = S_A + S_B$$

- **Fisher's Objective Ratio & Optimal Direction Derivation**,:

  $$J(w) = \frac{w^T S_B w}{w^T S_W w} = \frac{(w^T (\mu_B - \mu_A))^2}{w^T S_W w}$$

  Setting $w^T S_W w = 1$ via a Lagrangian and differentiating with respect to $w$ yields **Fisher's LDA projection vector**:

  $$w \propto S_W^{-1}(\mu_B - \mu_A)$$

#### Worked Numerical (Complete 2-Class LDA Simulation)

- **Dataset**,: Class A: $(1,1), (2,1), (1,2)$; Class B: $(4,4), (5,4), (4,5)$.

- **Step 1 — Class Means**: $\mu_A = \begin{bmatrix} 4/3 \\ 4/3 \end{bmatrix}$, $\mu_B = \begin{bmatrix} 13/3 \\ 13/3 \end{bmatrix}$.

- **Step 2 — Deviation Vectors & Scatter Matrices**:

  - Class A deviations $d_i = x_i - \mu_A$: $\begin{bmatrix}-1/3 \\ -1/3\end{bmatrix}, \begin{bmatrix}2/3 \\ -1/3\end{bmatrix}, \begin{bmatrix}-1/3 \\ 2/3\end{bmatrix}$.

  - Summing $d_i d_i^T$ yields $S_A = S_B = \begin{bmatrix} 2/3 & -1/3 \\ -1/3 & 2/3 \end{bmatrix}$,.

  - Total within-class scatter: $S_W = S_A + S_B = \begin{bmatrix} 4/3 & -2/3 \\ -2/3 & 4/3 \end{bmatrix}$.

- **Step 3 — Projection Vector $w$**,: Computing $w = S_W^{-1}(\mu_B - \mu_A)$ yields direction proportional to $\begin{bmatrix} 1 \\ 1 \end{bmatrix} \implies$ projected score $y = x_1 + x_2$.

- **Step 4 — Projected Means & Decision Boundary**:

  - Class A projected values: $\{2, 3, 3\} \implies m_A = \frac{8}{3} \approx \mathbf{2.67}$.

  - Class B projected values: $\{8, 9, 9\} \implies m_B = \frac{26}{3} \approx \mathbf{8.67}$.

  - Decision boundary (midpoint): $\frac{2.67 + 8.67}{2} = \mathbf{5.67}$.

  - Classification rule: $x_1 + x_2 > 5.67 \to \text{Class B}$; $x_1 + x_2 < 5.67 \to \text{Class A}$.

#### Instructor Suggestions

- **Explicit Exam Alert:** A full step-by-step **LDA numerical simulation** (computing $\mu_A, \mu_B$, deviations, $S_A, S_B, S_W$, $S_W^{-1}$, $w$, projected means, and midpoint boundary) **will be asked in the exam**. The Lagrangian derivation of $w = S_W^{-1}(\mu_B - \mu_A)$ is secondary if it feels dense, but the simulation steps are mandatory.
