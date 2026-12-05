# Lecture 12 · Conditional Random Field (Part 2)

[Video](https://www.youtube.com/watch?v=Y3XxItmp6K0&list=PLW5Q_JcFMZa8&index=13) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** [ML Lecture 12 - Conditional Random Field (Part 2)](http://www.youtube.com/watch?v=Y3XxItmp6K0)

#### Core Concepts

- **Dynamic Programming (DP) Mechanics in CRF:** Replaces brute-force $L^n$ enumeration by constructing an $n \times L$ DP table. At each word position $t$ and candidate label $y_t$, the cell stores:

  $$\text{DP}[t][y_t] = \max_{y_{t-1}} \Big( \text{DP}[t-1][y_{t-1}] + \text{Transition}(y_{t-1} \to y_t) \Big) + \text{Emission}(x_t, y_t)$$

  Alongside each score, a **backpointer** records the optimal preceding label $y_{t-1}$. Once the final word is scored, **backtracking** from the maximum cell in the final row recovers the globally optimal label sequence.

- **Why Greedy Word-Wise Selection Fails:** Choosing the highest word-level (emission) label independently ignores transition scores; global optimality depends on the sum of both emission and transition weights across the full sequence.

- **Cross-Domain Generality:** CRF is not restricted to NLP; any sequential labelling task with state-transition constraints (such as sensor-based activity tracking) follows the identical DP formulation.

#### Worked Numericals (DP Table Simulations)

- **Simulation 1: NER (`"Riya visits Delhi"`, labels `PER`, `LOC`, `O`):**

| Word | `PER` Score (Prev) | `LOC` Score (Prev) | `O` Score (Prev) |
|----|----|----|----|
| **1. Riya** | **4** (`—`) | $-2$ (`—`) | $-1$ (`—`) |
| **2. visits** | $2$ (`PER`): $\max(4-1, -2-1, -1+1)-1$ | $2$ (`PER`): $3 - 1$ | **8** (`PER`): $(4+2)+2$ |
| **3. Delhi** | $7$ (`O`): $(8+1)-2$ | **15** (`O`): $(8+2)+5$ | $8$ (`O`): $(8+1)-1$ |

    *   **Backtracking:** Start at max `15` (`Delhi` $\to$ `LOC`) $\to$ follow backpointer to `8` (`visits` $\to$ `O`) $\to$ follow backpointer to `4` (`Riya` $\to$ `PER`). Final output: **`PER, O, LOC`**.

- **Simulation 2: POS Tagging (`"The dog runs"`, labels `D` \[Determiner\], `N` \[Noun\], `V` \[Verb\]):**

  - Position 1 (`The`): `D` $= 3$, `N` $= -1$, `V` $= -2$.

  - Position 2 (`dog`): `D` $= 0$, `N` $= 8$ (prev `D`), `V` $= 0$.

  - Position 3 (`runs`): `D` $= 5$ (prev `N`), `V` $= 10 + 3 = \mathbf{13}$ (prev `N`).

  - **Backtracking:** `13` (`V`) $\to$ `8` (`N`) $\to$ `3` (`D`) $\implies$ **`D, N, V`**.

- **Simulation 3: Non-NLP Human Activity Recognition (Smartwatch Accelerometer):**

  - States: `Standing` (low acceleration, $\sim 1.0 - 1.1$), `Walking` (medium), `Running` (high, $\sim 3.0 - 3.4$).

  - Learned transition penalties assign negative weights to abrupt jumps (`Standing` $\to$ `Running` and `Running` $\to$ `Standing`). DP backtracks from the highest terminal score (e.g., $23 \to 18 \to 16 \dots$).

- **Simulation 4: 4-Word NER Preview (`"Riya lives in Kolkata"`, $3^4 = 81$ combinations):** Traces initial `Riya` (`PER` $= 2.5$) $\to$ `lives` (`O`) $\to$ `in` (`O`) $\to$ `Kolkata` (`LOC`) using backpointers.

#### Special Notes and Instructor Suggestions

- **Explicit Exam Format:** In Class Tests and Semester Examinations, the instructor will supply the initial emission and transition weights and require students to build the **DP table and backtrack** to determine the optimal label sequence.

- **Class Test 1 Syllabus:** The first **four modules** covered up to this point form the syllabus for Class Test 1.

- **Preparation Method:** Perform dry runs on paper with fresh short sentences rather than passively reading solutions.
