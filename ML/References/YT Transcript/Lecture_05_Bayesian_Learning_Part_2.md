# Lecture 05 · Bayesian Learning (Part 2)

[Video](https://www.youtube.com/watch?v=UhctVeLMMWs&list=PLW5Q_JcFMZa8&index=5) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** [ML Lecture 5 - Bayesian Learning (Part 2)](http://www.youtube.com/watch?v=UhctVeLMMWs)

#### Core Concepts

- **MAP vs. ML Hypothesis Selection:**

  - **Maximum A Posteriori (MAP):** Selects the hypothesis $h \in H$ that maximises posterior probability $P(h \mid D)$. The evidence denominator $P(D)$ is dropped because it is constant across all hypotheses.

  - **Maximum Likelihood (ML):** Simplifies MAP by assuming uniform priors $P(h)$, maximising only the likelihood $P(D \mid h)$.

- **Gibbs Algorithm:** The Bayes Optimal Classifier is computationally expensive because it calculates posteriors for every hypothesis and combines all predictions. The **Gibbs Algorithm** reduces cost by randomly sampling a single hypothesis $h \in H$ according to the posterior distribution and using it to classify the next instance.

- **Bayesian Belief Networks (BBN):** Probabilistic graphical models representing conditional dependencies via two components:

  1.  **Directed Acyclic Graph (DAG):** Nodes represent discrete or continuous random variables; directed arcs represent causal/conditional influence ($A \to B$ denotes $A$ is the parent of $B$). Cycles are prohibited; absence of a direct link indicates independence.

  2.  **Conditional Probability Tables (CPTs):** Quantify the conditional probabilities at each node.

- **Text Classification & Bag of Words (BoW):** Classifies document $d$ into class $c \in C$ using $P(c \mid d) = \frac{P(d \mid c) P(c)}{P(d)}$. Hand-coded rules (e.g., flagging `"you have been selected"` as spam) are expensive to maintain and error-prone (can misfile legitimate job offers). Naive Bayes uses **Bag of Words**, which represents documents as unordered word-frequency counts, discarding word sequence.

- **Expectation-Maximisation (EM) Algorithm:** Iterative optimisation method for datasets with missing values or hidden (latent) variables:

  1.  Initialise starting parameters.

  2.  **E-Step (Expectation):** Estimate missing/latent data values using observed data and current parameters.

  3.  **M-Step (Maximisation):** Update model parameters using the completed dataset from the E-step.

  4.  Repeat E- and M-steps until **convergence**.

  - **Properties & Uses:** Converges to **local optima** only; requires both forward and backward probabilities. Used for missing-data imputation, unsupervised clustering, latent variable discovery, and estimating **HMM** parameters (e.g., Part-of-Speech tagging).

#### Mathematical Formulas and Numericals

- **MAP and ML Equations:**

  $$h_{\text{MAP}} = \arg\max_{h \in H} P(D \mid h) P(h), \qquad h_{\text{ML}} = \arg\max_{h \in H} P(D \mid h)$$

- **Cancer Diagnosis Lab Test Numerical (Key Worked Example):**

  - **Priors:** $P(\text{cancer}) = 0.008$ ($0.8\%$), $P(\neg\text{cancer}) = 1 - 0.008 = 0.992$.

  - **Imperfect Test Rates:** $P(\oplus \mid \text{cancer}) = 0.98$, $P(\ominus \mid \text{cancer}) = 0.02$; $P(\ominus \mid \neg\text{cancer}) = 0.97$, $P(\oplus \mid \neg\text{cancer}) = 0.03$.

  - **MAP Computation for a Positive Test ($\oplus$):**

    - $P(\oplus \mid \text{cancer}) P(\text{cancer}) = 0.98 \times 0.008 = 0.00784$

    - $P(\oplus \mid \neg\text{cancer}) P(\neg\text{cancer}) = 0.03 \times 0.992 = 0.02976$

  - **Decision:** Because $0.02976 > 0.00784$, $h_{\text{MAP}} = \neg\text{cancer}$.

  - **Normalised Exact Posteriors:** Dividing by $(0.00784 + 0.02976 = 0.0376)$ yields $P(\text{cancer} \mid \oplus) \approx 0.2085$ and $P(\neg\text{cancer} \mid \oplus) \approx 0.7915$.

#### Special Notes and Instructor Suggestions

- **Module Milestone:** Concludes **Module 2** (Bayesian Learning).

- **Exam Priority:** The **Cancer Lab Test MAP numerical** is explicitly highlighted as the most important worked example in this module.

- **Study Material Advice:** Multiple reference documents cover identical MAP/BBN formulas; pick one clean source rather than reading duplicates.
