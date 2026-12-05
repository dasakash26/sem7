# Lecture 27 · Support Vector Machine (for Linearly Separable data)

[Video](https://www.youtube.com/watch?v=TQmBVXhkaZs&list=PLW5Q_JcFMZa8&index=28) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=TQmBVXhkaZs>

#### Core Concepts

- **Maximum Margin Hyperplane**: Among infinitely many separating hyperplanes for linearly separable data, SVM selects the unique hyperplane that **maximises the margin** (perpendicular distance between the closest points of opposite classes), making the classifier maximally robust against input perturbations.

- **Support Vectors & Margin Boundaries**,:

  - **Positive Hyperplane:** $w^T x + b = +1$.

  - **Negative Hyperplane:** $w^T x + b = -1$.

  - **Decision Boundary:** $w^T x + b = 0$ (midway between the two parallel margin hyperplanes).

  - **Support Vectors:** The critical boundary data points lying *exact* on $w^T x + b = \pm 1$; interior points satisfy $y_i(w^T x_i + b) > 1$ and do not affect the boundary.

- **Hard Margin vs. Soft Margin Preview**: **Hard Margin SVM** permits zero misclassifications (every point must satisfy $y_i(w^T x_i + b) \ge 1$). **Soft Margin SVM** introduces a slack variable $\xi_i$ to allow controlled misclassifications when a wider margin is preferable.

#### Mathematical Formulas & Worked Numericals

- **Hard Margin Optimisation Problem**,:

  $$\text{Margin Width} = \frac{2}{\Vert{}w\Vert{}} \implies \min_{w, b} \frac{1}{2}\Vert{}w\Vert{}^2 \quad \text{subject to} \quad y_i(w^T x_i + b) \ge 1 \;\; \forall i$$

- **Worked Numerical 1 (1D Study Hours)**,: Fail ($-1$): $x \in \{1, 2\}$; Pass ($+1$): $x \in \{4, 5\}$. Closest points are $2$ and $4 \implies$ midpoint decision boundary $x = 3$ ($x - 3 = 0$), margin width $= 4 - 2 = \mathbf{2}$.

- **Worked Numerical 2 (2D Apple vs. Orange Classification)**:

  - Apples ($y = -1$): $(1,1), (2,1), (1,2)$. Oranges ($y = +1$): $(4,4), (5,4), (4,5)$.

  - **Support Vectors:** Closest Apples to Oranges are $(2,1), (1,2)$ (lying on $x_1 + x_2 = 3$); closest Orange to Apples is $(4,4)$ (lying on $x_1 + x_2 = 8$),.

  - **Solving for $w_1, w_2, b$**: Plugging the 3 support vectors into $w_1 x_1 + w_2 x_2 + b = y_i$:

    1.  $2w_1 + w_2 + b = -1$

    2.  $w_1 + 2w_2 + b = -1$

    3.  $4w_1 + 4w_2 + b = +1$ Solving yields $w_1 = \mathbf{0.4}, w_2 = \mathbf{0.4}, b = \mathbf{-2.2}$.

  - **Decision Boundary:** $0.4x_1 + 0.4x_2 - 2.2 = 0 \iff x_1 + x_2 = \mathbf{5.5}$ (exact midpoint of $3$ and $8$).

  - **Margin Width:** $\Vert{}w\Vert{} = \sqrt{0.4^2 + 0.4^2} = 0.4\sqrt{2} \implies \text{Margin} = \frac{2}{0.4\sqrt{2}} = \frac{5}{\sqrt{2}} \approx \mathbf{3.54}$.

- **Worked Numerical 3 (6 Students — Math vs. Programming Marks)**: Identifies 4 support vectors lying exact on $\pm 1$ margins ($(2,1), (1,2)$ on $-1$; $(4,3), (3,4)$ on $+1$) while interior points $(1,2)$ / $(4,5)$ lie strictly inside their regions.

#### Instructor Suggestions

- When solving 2D SVM numericals, **sketch a quick graph** of the points first to visually identify the closest opposing points (support vectors), then solve the resulting linear system for $w_1, w_2, b$.
