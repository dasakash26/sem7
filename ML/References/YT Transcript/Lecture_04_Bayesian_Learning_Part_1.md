# Lecture 04 · Bayesian Learning (Part 1)

[Video](https://www.youtube.com/watch?v=nV55Jh3Eyok&list=PLW5Q_JcFMZa8&index=4) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** [ML Lecture 4 - Bayesian Learning (Part 1)](http://www.youtube.com/watch?v=nV55Jh3Eyok)

#### Core Concepts

- **Conditional Probability & Bayes' Theorem:** Quantifies the probability of event $A$ occurring given that event $B$ has already occurred. Foundation of probabilistic reasoning in spam filtering, weather forecasting, medical diagnosis, and robotics.

- **Bayesian Learning Framework:** Aims to determine the most probable hypothesis $h$ from a hypothesis space $H$ given observed training data $D$:

  - **Prior Probability $P(h)$:** Initial belief in $h$ before observing $D$.

  - **Likelihood $P(D \mid h)$:** Probability of observing data $D$ assuming $h$ holds.

  - **Posterior Probability $P(h \mid D)$:** Updated confidence in $h$ after observing $D$.

- **Naive Bayes Classifier:** Classification technique built on Bayes' theorem under the **assumption of conditional independence among predictors**. Computationally fast, scales to large datasets, and performs strongly in multi-class text classification and sentiment analysis.

- **Zero-Frequency Problem & Smoothing:** If a categorical feature value never appears in the training set, Naive Bayes assigns it $0$ probability, collapsing the entire probability product. Resolved via **Smoothing** (specifically **Laplace Estimation**), which assigns a small non-zero probability to unseen events.

#### Mathematical Formulas and Numericals

- **Fundamental Probability Rules:**

  - **Bayes' Theorem:** $P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B)}$ and $P(h \mid D) = \frac{P(D \mid h) \cdot P(h)}{P(D)}$

  - **Product Rule:** $P(A \cap B) = P(A) P(B \mid A) = P(B) P(A \mid B)$

  - **Sum Rule:** $P(A \cup B) = P(A) + P(B) - P(A \cap B)$

- **Worked Numericals:**

  1.  **Picnic / Weather Problem:** $P(\text{Cloud} \mid \text{Rain}) = 0.50$ (50% of rainy days start cloudy), $P(\text{Cloud}) = 0.40$ (40% of days start cloudy). Evaluates $P(\text{Rain} \mid \text{Cloud}) = \frac{P(\text{Cloud} \mid \text{Rain}) \cdot P(\text{Rain})}{P(\text{Cloud})}$. Demonstrates that $P(\text{Cloud} \mid \text{Rain}) \neq P(\text{Rain} \mid \text{Cloud})$.

  2.  **Liver Disease & Alcoholism:** Independent base rates $P(\text{Liver Disease}) = 0.10$ (10%) and $P(\text{Alcoholic}) = 0.05$ (5%) are combined via Bayes' rule to compute $P(\text{Liver Disease} \mid \text{Alcoholic})$.

  3.  **Drug Testing:** Given $99\%$ sensitivity and $99\%$ specificity, computes $P(\text{Drug User} \mid \text{Positive Test})$.

  4.  **Weather–Play Dataset (14 days):** Constructs frequency and likelihood tables from raw weather records (e.g., $P(\text{Sunny}) = \frac{5}{14}$, $P(\text{Yes}) = \frac{9}{14}$, $P(\text{Sunny} \mid \text{Yes}) = \frac{3}{9}$, 4 Overcast days out of 14) to evaluate $P(\text{Yes} \mid \text{Sunny})$, $P(\text{Yes} \mid \text{Overcast})$, and $P(\text{No} \mid \text{Overcast})$.

  5.  **Multi-Attribute Tabular Examples:** Transportation mode prediction (Gender, Car Ownership, Travel Cost, Income Level $\rightarrow$ Bus/Train/Car) and Mammal vs. Non-Mammal Naive Bayes classification.

#### Special Notes and Instructor Suggestions

- **Avoid Diluted Text:** Skip verbose descriptive paragraphs in the lecture slides; focus directly on probability formulas and step-by-step table simulations.

- **Upcoming Coverage:** Hidden Markov Models (HMMs) and Logistic Regression comparisons will be covered in detail in later lectures.
