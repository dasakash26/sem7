# Lecture 25 · Linear and Logistic Regression

[Video](https://www.youtube.com/watch?v=daO099FidHc&list=PLW5Q_JcFMZa8&index=26) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=daO099FidHc>

#### Core Concepts

- **Linear Model & Linearly Separable Data**,: Computes a weighted sum $z = w^T x + b$. Data is **linearly separable** if a straight line (2D), plane (3D), or hyperplane ($>3$D) cleanly separates classes,.

- **Linear Regression vs. Logistic Regression**:

  - **Linear Regression:** Predicts a continuous numerical value (e.g., marks, house prices, stock prices) directly from $z = wx + b$.

  - **Logistic Regression:** Passes the linear score $z$ through the **Sigmoid function** to map outputs into $(0, 1)$ probabilities for binary classification (e.g., Pass/Fail, Spam/Not Spam) using threshold $0.5$ ($z = 0$ defines the decision boundary).

- **Sigmoid Asymptotic Behaviour**: Large negative $z \implies \sigma(z) \to 0$; $z = 0 \implies \sigma(0) = 0.5$; large positive $z \implies \sigma(z) \to 1$.

- **Binary Cross-Entropy (Log-Loss)**: Replaces MSE for probability-based classification; heavily penalises confident wrong predictions.

#### Mathematical Formulas & Worked Numericals

- **Decision Boundary & Sigmoid:**

  $$z = w^T x + b, \qquad P(y=1 \mid x) = \sigma(z) = \frac{1}{1 + e^{-z}}, \qquad \text{Boundary: } w^T x + b = 0 \implies x = -\frac{b}{w}$$

  ,

- **Binary Cross-Entropy (Log-Loss):**

  $$L(y, p) = -\big[y \ln(p) + (1 - y)\ln(1 - p)\big]$$

  If $y = 1$, $L = -\ln(p)$; if $y = 0$, $L = -\ln(1 - p)$.

- **Worked Numerical 1 (2-Feature Linear Classifier: Study Hours $x_1$, Attendance $x_2$)**:

  - Learned boundary: $z = 2x_1 + 0.1x_2 - 12 = 0$,.

  - Student with $x_1 = 4, x_2 = 80 \implies z = 8 + 8 - 12 = +4 \ge 0$ (**Pass**).

  - Student with $x_1 = 1, x_2 = 50 \implies z < 0$ (**Fail**).

- **Worked Numerical 2 (Logistic Regression Training & Convergence)**:

  - Data: Hours $x \in \{1, 2, 3\} \to y = 0$ (Fail); $x \in \{5, 6, 7\} \to y = 1$ (Pass).

  - Initialisation: $w = 0, b = 0 \implies p = 0.5$ for all students. Computes gradients $\frac{dL}{dw}, \frac{dL}{db}$ with $\eta = 0.1$.

  - After 500 iterations, converges to decision boundary $x = \mathbf{3.762}$ hours,: at $x = 3$, pass probability is very low; at $x = 5$, pass probability jumps to $\mathbf{87\%}$.

- **Worked Numerical 3 (Linear Regression Prediction)**: Each additional study hour adds $+10$ marks; at $x = 4.5$ hours, predicted mark $= \mathbf{65}$.

- **Worked Numerical 4 (Log-Loss Evaluation)**:

  - Student A ($y=1, p=0.90$): $L = -\ln(0.90) \approx \mathbf{0.105}$ (very small).

  - Student B ($y=0, p=0.20$): $L = -\ln(0.80) \approx \mathbf{0.223}$ (small).

  - Student C ($y=1, p=0.30$): $L = -\ln(0.30) \approx \mathbf{1.204}$ (large penalty for misclassifying a passing student).
