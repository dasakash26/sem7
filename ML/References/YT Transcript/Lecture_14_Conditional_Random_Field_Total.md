# Lecture 14 · Conditional Random Field (Total)

[Video](https://www.youtube.com/watch?v=FIENyiAFWOo&list=PLW5Q_JcFMZa8&index=15) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** [ML Lecture 14 - Conditional Random Field (Total)](http://www.youtube.com/watch?v=FIENyiAFWOo)

#### Core Concepts

- **End-to-End CRF Lifecycle:** Integrates all components across Lectures 11–13: zero weight initialisation $\to$ score computation $\to$ exponentiation and $Z(x)$ $\to$ marginal probabilities $\to$ expected feature counts $\to$ gradient updates over multiple iterations until convergence.

- **Critical Conceptual Distinctions:**

  - **Weights vs. Probabilities:** Probabilities strictly lie in $[0, 1]$; weights are unconstrained real numbers (they can be negative or exceed $1$, e.g., $1.5$, $-1.76$).

  - **Observed Frequencies vs. Weights:** A word appearing 100 times as `PER` in the corpus gives an observed count of $100$, **not** a weight of $100$. Weights are strictly learned via iterative gradient optimisation.

  - **Toy Model vs. Real CRF Training:** Clean integer weights used in classroom examples ($+4, +5, -2, +2$) are rounded simplifications of real fractional learned weights (e.g., $3.8 \to 4$, $4.6 \to 5$, $-1.76 \to -2$, $2.01 \to 2$).

- **Required User Inputs for Real CRF Training:** Users never hand-pick weights; they supply only three items: (1) training sentences, (2) ground-truth label sequences, and (3) feature definitions. Both emission and transition weights are updated using the exact same gradient rule.

#### Mathematical Formulas and Worked Numericals

- **Zero-Initialisation & Marginal Probability Trace (`"Sohan Kolkata"`, labels `P`, `L`):**

  1.  **Initialisation:** All weights $w_k = 0 \implies \text{Score}(x, y) = 0$ for all 4 sequences (`PP`, `PL`, `LP`, `LL`).

  2.  **Partition Function:** $e^0 = 1$ for each sequence $\implies Z(x) = 1 + 1 + 1 + 1 = 4$.

  3.  **Initial Sequence Probabilities:** Uniform $P(y \mid x) = \frac{1}{4} = 0.25$ for each of the 4 sequences.

  4.  **Marginal Probabilities (Summing over sequences containing the target tag):**

      - $P(\text{Sohan} = P) = P(\text{PP}) + P(\text{PL}) = 0.25 + 0.25 = \mathbf{0.50}$

      - $P(\text{Sohan} = L) = P(\text{LP}) + P(\text{LL}) = 0.25 + 0.25 = \mathbf{0.50}$

      - $P(\text{Kolkata} = P) = P(\text{PP}) + P(\text{LP}) = 0.25 + 0.25 = \mathbf{0.50}$

      - $P(\text{Kolkata} = L) = P(\text{PL}) + P(\text{LL}) = 0.25 + 0.25 = \mathbf{0.50}$

  5.  **Expected Feature Count Formula:** $\text{Expected}(f_k) = \sum_{y} P(y \mid x) \cdot f_k(x, y)$ (fires as $1$ only on sequences matching the feature, e.g., `PL` and `LL` for `Kolkata = L`).

  6.  **Convergence Behaviour:** Across repeated iterations scaled by learning rate $\eta$ (e.g., $\eta = 0.1$), valid feature weights (`Sohan=P`, `Kolkata=L`, `PER`$\to$`O`, `O`$\to$`LOC`) climb to positive values (e.g., $0.85 \to 1.0 \to 1.5$), while invalid feature weights (`Sohan=L`, `Kolkata=P`, `PER`$\to$`PER`, `PER`$\to$`LOC`) drop into negative values.

#### Special Notes and Instructor Suggestions

- **Module Milestone:** Concludes the 4-lecture Conditional Random Field module.

- **Revision Strategy:** Review Lectures 11 through 14 in sequence so the link between scoring, DP tables, partition functions, and zero-initialised weight convergence is seamless.

- **Tag Set Flexibility:** Understanding BIO tagging (`B-PER`, `I-PER`, `B-ORG`, `I-ORG`, `B-LOC`, `I-LOC`, `O`) is recommended, though simplified tag sets (`PER`, `LOC`, `O`) are sufficient for hand-worked DP simulations.

Continue extracting the next batch (ML Lectures 15 to 18)?
