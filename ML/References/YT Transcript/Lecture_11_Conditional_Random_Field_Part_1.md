# Lecture 11 · Conditional Random Field (Part 1)

[Video](https://www.youtube.com/watch?v=MoE8vREf084&list=PLW5Q_JcFMZa8&index=11) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** [ML Lecture 11 - Conditional Random Field (Part 1)](http://www.youtube.com/watch?v=MoE8vREf084)

#### Core Concepts

- **Definition and Purpose:** A Conditional Random Field is a probabilistic discriminative model for **sequence labelling** (predominantly applied to Named Entity Recognition \[NER\] and Part-of-Speech \[POS\] tagging). Given an input observation sequence $x = (x_1, x_2, \dots, x_n)$, CRF predicts the globally optimal output label sequence $y = (y_1, y_2, \dots, y_n)$ by modelling $P(y \mid x)$.

- **Contextual Dependency vs. Independent Classification:** Classifying words in isolation fails on ambiguous entities (e.g., `"Washington"` alone could be a Person, Location, or Organisation; context such as `"President Washington visited France"` vs. `"Washington is the capital of USA"` resolves it). CRF evaluates the entire sentence context and neighbouring labels jointly.

- **BIO Tagging Scheme:** Resolves multi-word entities (e.g., `"New York"` $\to$ `B-LOC`, `I-LOC` instead of misclassifying `"York"` independently). Tags are structured as **B** (Beginning of entity), **I** (Inside entity), and **O** (Outside / Other—covering verbs, prepositions, etc.). Example: `"Rohini works at Google in Kolkata"` $\to$ `B-PER, O, O, B-ORG, O, B-LOC`.

- **Feature Functions (Heart of CRF):** Binary (or real-valued) indicators examining input observations and labels, divided into two classes:

  1.  **Observation / Word-Level Features $f(x_i, y_i)$:** Evaluate word identity (e.g., `word = Kolkata` and `label = LOC`), orthography (capitalisation), and surrounding context (e.g., previous word is `"in"` and current label is `LOC`).

  2.  **Label Transition Features $f(y_{i-1}, y_i)$:** Capture dependencies between consecutive labels (e.g., `PER` $\to$ `O` or `O` $\to$ `LOC` are favourable; `PER` $\to$ `PER` is unlikely).

- **Combinatorial Explosion & Dynamic Programming:** For $L$ labels and a sentence of length $n$, exhaustive scoring requires $L^n$ evaluations (e.g., $3^3 = 27$, $3^{10} = 59{,}049$, $3^{20} \approx 3.48 \times 10^9$). **Dynamic Programming (Viterbi algorithm)** finds the highest-scoring sequence efficiently without enumerating all combinations.

#### Mathematical Formulas and Worked Numericals

- **Total Sequence Score:**

  $$\text{Score}(x, y) = \sum_{i} \sum_{k} w_k \, f_k(y_{i-1}, y_i, x, i)$$

  Positive weights ($w_k > 0$) increase sequence likelihood; negative weights ($w_k < 0$) penalise it.

- **Worked Numerical 1 (Single-Word Context Scoring — `"I live in Kolkata"`):**

  - Tagging `"Kolkata"` as `LOC`: $+5$ (word=Kolkata, `LOC`) $+ 1$ (capitalised, `LOC`) $+ 3$ (previous word=`"in"`, `LOC`) $= \mathbf{+9}$.

  - Tagging `"Kolkata"` as `PER`: $\mathbf{-2}$. Higher score selects `LOC`.

- **Worked Numerical 2 (2-Word Sequence — `"John walks"`, labels `PER`, `O`):** Evaluates $2^2 = 4$ combinations (`PER-PER`, `PER-O`, `O-O`, `O-PER`); `PER-O` attains the maximum score.

- **Worked Numerical 3 (Full Sequence Scoring — `"Riya visits Delhi"`, labels `PER`, `LOC`, `O`):**

  - **Word-Level Weights:** `Riya` (`PER`: $+4$, `LOC`: $-2$, `O`: $-1$); `visits` (`O`: $+2$, `PER`: $-1$, `LOC`: $-1$); `Delhi` (`LOC`: $+5$, `PER`: $-2$, `O`: $-1$).

  - **Transition Weights:** `PER`$\to$`O` ($+2$), `O`$\to$`LOC` ($+2$), `LOC`$\to$`O` ($+2$), `O`$\to$`O` ($+1$), `PER`$\to$`PER` ($-1$), `PER`$\to$`LOC` ($-1$).

  - **Candidate Comparison:**

    - `PER, O, LOC`: $4 + 2\text{ (PER}\to\text{O)} + 2 + 2\text{ (O}\to\text{LOC)} + 5 = \mathbf{15}$ (optimal).

    - `O, O, LOC`: $-1 + 1 + 2 + 2 + 5 = \mathbf{9}$ (discarded).

    - `PER, O, O`: $4 + 2 + 2 + 1 + (-1) = \mathbf{8}$ (discarded).

    - `PER, PER, LOC`: $4 + (-1) + (-1) + (-1) + 5 = \mathbf{6}$ (discarded).

#### Special Notes and Instructor Suggestions

- **Learning Strategy:** Do not begin with dense probabilistic PDFs; master the step-by-step scoring simulation first so the mathematical equations make structural sense.
