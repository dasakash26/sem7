# Lecture 03 · Feature Engineering & Model Selection (Introduction to ML - Part 3)

[Video](https://www.youtube.com/watch?v=Q6G9Qdg_cu0&list=PLW5Q_JcFMZa8&index=3) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** [ML Lecture 3 - Feature Engineering & Model Selection](http://www.youtube.com/watch?v=Q6G9Qdg_cu0)

#### Core Concepts

- **One-Hot Encoding:** Transforms categorical variables into binary indicator vectors (`1` indicates presence; `0` indicates absence). Example: a `Color` attribute with values `{Red, Green, Blue}` expands into three binary features (`Color_Red`, `Color_Green`, `Color_Blue`).

- **Numerical Data Representations:**

| Representation | Dimensionality | Definition & Example |
|----|----|----|
| **Scalar** | 0D | Single numerical value with magnitude only, no direction (e.g., temperature $22^\circ\text{C}$ or $37^\circ\text{C}$, time, work, energy). |
| **Vector** | 1D | Ordered list (row or column) of numbers with magnitude and direction (e.g., $a\hat{i} + b\hat{j} + c\hat{k}$ represented as $[a, b, c]$, or a 7-day forecast temperature sequence). |
| **Matrix** | 2D | Rectangular $m \times n$ grid of rows and columns. |
| **Tensor** | 3D or higher | Multi-dimensional array of numbers (e.g., a 3D tensor visualised as a cube; a matrix is a 2D special case). |

- **Model Selection Pipeline:**

  1.  **Problem Formulation:** Define the prediction task (classification, regression, clustering).

  2.  **Candidate Model Selection:** Shortlist models ranging from simple (Decision Trees, Linear Regression) to complex (Random Forests, SVMs, Deep Neural Networks).

  3.  **Train-Test Split & Cross-Validation:** Partition data into training and validation/test sets; **$k$-Fold Cross-Validation** splits data into multiple groups to evaluate generalisation reliably.

  4.  **Hyperparameter Tuning:** Configure pre-training parameters—**learning rate**, **regularisation strength**, **number of hidden layers**, and **epochs**—using **Grid Search**, **Random Search**, or **Bayesian Optimisation**.

  5.  **Selection Criteria:** Balance problem complexity, data quality (including outlier handling), **scalability**, **regularisation** ($L_1$, $L_2$ penalty terms), and **Ensemble Methods** (**Bagging**, **Boosting**, **Stacking**).

- **Model Fitting Diagnostics:**

  - **Overfitting:** Model aligns too closely to training data and fails to generalise on unseen test data.

  - **Underfitting:** Model fails to capture the underlying data structure.

  - **Right Fit:** Both training error and test error are minimised.

- **Confusion Matrix & Evaluation Metrics:**

  - **True Positive (TP):** Positive instance correctly predicted as positive.

  - **False Positive (FP):** Negative instance falsely tagged as positive.

  - **False Negative (FN):** Positive instance falsely tagged as negative.

  - **True Negative (TN):** Negative instance correctly predicted as negative.

  - **Metric Intuition:** **Precision** measures *purity* (critical in spam filtering, where misclassifying a legitimate email as spam is unacceptable). **Recall** measures *coverage* (critical in ICU triage, where missing a critical patient—an FN—is fatal, whereas an FP only adds financial cost). Additional domain metrics mentioned: **FPR (False Positive Rate)**, **MRR (Mean Reciprocal Rank)**, and **BLEU**.

#### Mathematical Formulas and Numericals

- **Core Metric Formulas:**

  $$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}, \quad \text{Precision} = \frac{TP}{TP + FP}, \quad \text{Recall} = \frac{TP}{TP + FN}$$

  $$\text{F1-Score} = \frac{2 \times \text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}} \quad (\text{Harmonic Mean})$$

- **Spam Classification Numerical:** Given 100 emails (50 actual Spam, 50 actual Not Spam), if the classifier correctly detects 40 spam ($TP = 40$), misses 10 spam ($FN = 10$), correctly clears 30 non-spam ($TN = 30$), and flags 20 non-spam as spam ($FP = 20$), Precision evaluates purity over the $40 + 20 = 60$ emails marked spam, while Recall evaluates coverage over the $40 + 10 = 50$ actual spam emails.

#### Special Notes and Instructor Suggestions

- **Module Milestone:** Concludes **Module 1** (covered in 3 lectures).

- **Study Priority:** Master **Precision**, **Recall**, and **F1-Score** thoroughly before tackling FPR or advanced metrics; revisit the instructor's NLP lecture recordings if additional intuition on Precision vs. Recall is needed.

- **Deferred Topics:** Bayesian Networks, Ensemble Methods, $L_1$/$L_2$ regularisation, and detailed Overfitting/Underfitting analysis are covered in later dedicated modules.
