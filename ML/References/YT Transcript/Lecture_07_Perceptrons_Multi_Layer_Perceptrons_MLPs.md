# Lecture 07 · Perceptrons & Multi-Layer Perceptrons (MLPs)

[Video](https://www.youtube.com/watch?v=iYIJjw3HOVA&list=PLW5Q_JcFMZa8&index=7) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** [ML Lecture 7 - Perceptrons+ Multi-layer perceptrons (MLPs)](http://www.youtube.com/watch?v=iYIJjw3HOVA)

#### Core Concepts

- **Perceptron Mechanics:** Combines $n$ weighted inputs ($\sum w_i x_i$) with a **bias** term $b$, expressed in vector form as $w^T x + b$. Weights represent the relative importance of each input.

- **Multi-Layer Perceptron (MLP) Connectivity:** Strictly feed-forward: Layer $i$ connects exclusively to Layer $i+1$ (no layer skipping). The output of Hidden Layer 1 serves as the input to Hidden Layer 2, and so on, with each neuron carrying its own bias ($b^{(1)}, b^{(2)}, \dots$) and weight matrix ($W^{(1)}, W^{(2)}, \dots$).

- **Activation / Firing Rule:**

  - Standard convention: Neuron fires ($1$) if $w^T x + b \ge 0$; does not fire ($0$) if $w^T x + b < 0$.

  - Alternative convention (used in the first reference slide): Fires ($1$) if $w^T x + b > 0$; outputs $0$ if $w^T x + b \le 0$.

- **Linear Separability Limitation (XOR & XNOR):** A single-layer perceptron cannot realise **XOR** or **XNOR** because their truth-table constraints yield contradictory linear inequalities. Both require a **Multi-Layer Perceptron** decomposing the function into basic gates.

#### Mathematical Formulas and Worked Numericals (Boolean Gate Realisation)

- **Systematic Method to Choose $w_1, w_2, b$:** Assign symmetric weights ($w_1 = w_2 = w$), write the linear inequalities from the truth table for each input row, solve for the valid bias interval, and pick the midpoint.

| Gate | Chosen Weights & Bias | Net Function | Resulting Bias Constraint / Notes |
|----|----|----|----|
| **AND** | $w_1=1, w_2=1, b=-1$ (strict $>0$) or $b=-1.5$ ($\ge 0$) | $x_1 + x_2 - 1$ or $x_1 + x_2 - 1.5$ | From $0+b < 0$, $1+b < 0$, $2+b \ge 0 \implies -2 \le b < -1$ (midpoint $-1.5$). |
| **OR** | $w_1=2, w_2=2, b=-1$ (via weight update) or $w_1=1, w_2=1, b=-0.5$ | $2x_1 + 2x_2 - 1$ or $x_1 + x_2 - 0.5$ | From $b < 0$ and $1+b \ge 0 \implies -1 \le b < 0$ (midpoint $-0.5$). Avoids weight updates if initialised properly. |
| **NOT** | $w_1=-1, b=1$ (or $b=0.5$) | $-x_1 + 1$ or $-x_1 + 0.5$ | Unary gate; negative weight inverts input. |
| **NOR** | $w_1=-1, w_2=-1, b=1$ (or $b=0.5$) | $-x_1 - x_2 + 1$ or $-x_1 - x_2 + 0.5$ | Complement of OR; requires negative weights so increasing inputs suppresses firing. |
| **NAND** | $w_1=-1, w_2=-1, b=1.5$ (or $w_1=w_2=-2, b=3$) | $-x_1 - x_2 + 1.5$ | From $2(-1)+b < 0$ and $-1+b \ge 0 \implies 1 \le b < 2$ (midpoint $1.5$). Weights do not have to be $-1$, just negative with a matching bias. |

- **Proof that XOR Fails on a Single Perceptron:**

  - Row $(0,0) \to 0 \implies b < 0$

  - Row $(1,0) \to 1 \implies w_1 + b \ge 0 \implies w_1 \ge -b$

  - Row $(0,1) \to 1 \implies w_2 + b \ge 0 \implies w_2 \ge -b$

  - Adding the middle two: $w_1 + w_2 \ge -2b \implies w_1 + w_2 + b \ge -b > 0$ (since $b < 0$).

  - However, Row $(1,1) \to 0$ requires $w_1 + w_2 + b < 0$ — **Contradiction**.

- **MLP Decomposition of XOR and XNOR (using De Morgan's Laws):**

  - **XOR:** $A\bar{B} + \bar{A}B = (A + B) \cdot (\overline{AB}) \implies \text{AND}(\text{OR}(x_1, x_2), \text{NAND}(x_1, x_2))$.

  - **XNOR:** $AB + \bar{A}\bar{B} = (AB) + (\overline{A+B}) \implies \text{OR}(\text{AND}(x_1, x_2), \text{NOR}(x_1, x_2))$.

#### Special Notes and Instructor Suggestions

- **Module Milestone:** Concludes **Module 3** (Perceptrons and MLPs); lab assignments on perceptrons follow.

- **Homework Exercise:** Attempt to realise a **NAND gate** manually on paper using positive weights ($w_1 = w_2 = +1$) to observe the exact contradiction and understand why negative weights are mathematically mandatory.
