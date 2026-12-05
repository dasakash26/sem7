# Lecture 01 · Introduction to Machine Learning (Part 1): Types of Learning

[Video](https://www.youtube.com/watch?v=Eej9ftP_nRI&list=PLW5Q_JcFMZa8&index=1) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** `[http://www.youtube.com/watch?v=Eej9ftP_nRI](http://www.youtube.com/watch?v=Eej9ftP_nRI)`

#### Core Concepts

- **Definition of Machine Learning:** A subfield of Artificial Intelligence where systems learn from data without explicit, hardcoded programming. Unlike **rule-based systems** that rely on static, pre-synthesised rules, ML algorithms operate across three sequential phases:

  1.  **Analyse Data:** Ingest the raw input dataset (images, text, numerical records).

  2.  **Identify Patterns:** Extract recurring structural features from the input data.

  3.  **Make Predictions:** Apply learned patterns to unseen test data to generate outputs.

- **Iterative Learning and Evaluation:** Initial predictions on unseen test data are prone to error. Models improve through repeated training iterations and feedback. Prediction effectiveness is formally quantified using evaluation metrics—specifically **Accuracy**, **Precision**, **Recall**, and **F1-Score** (introduced as upcoming topics).

#### Machine Learning Paradigms

| Paradigm | Input Data Type | Core Mechanism | Primary Tasks / Examples |
|----|----|----|----|
| **Supervised Learning** | Labelled data (input paired with ground-truth annotations/captions) | Builds a learned mathematical mapping function from input features to desired output labels; applies it to unseen test data. | Classification (discrete outputs, e.g., spam vs. non-spam, image tagging) and Regression (continuous outputs). |
| **Unsupervised Learning** | Unlabelled data (no predefined categories or output values) | Discovers inherent structures, commonalities, and correlations directly from raw inputs without naming the output classes. | Clustering (grouping similar data points), Association Rule Mining, Dimensionality Reduction (removing redundant features). |
| **Semi-Supervised Learning** | Small pool of labelled data combined with a large pool of unlabelled data | Combines supervised and unsupervised approaches to maintain training efficiency when labelled data is scarce or costly. | Partially annotated classification tasks. |
| **Self-Supervised Learning (SSL)** | Unlabelled data | Pre-trains the model on unlabelled data and automatically generates data labels over subsequent iterations, converting unsupervised problems into supervised ones. | Used when high-quality labelled datasets are difficult to obtain. |
| **Reinforcement Learning (RL)** | Raw environment state (no labelled dataset) | An intelligent **agent** interacts with a dynamic **environment** via an iterative **action-reward feedback loop** (taking actions, observing state representations and rewards) to learn an optimal policy that maximises a cumulative **reward function**. | Autonomous exploration and sequential decision-making where explicit programming is impractical. |

#### Numericals and Mathematical Formulations

- None covered in this introductory session. Mathematical formulations for evaluation metrics (Precision, Recall, F1-Score) and individual algorithms are deferred to later lectures.

#### Special Notes and Instructor Suggestions

- **Resource Discipline:** Avoid gathering excessive online study materials, as sorting through large volumes of uncurated resources leads to confusion and wasted time. Focus on concise, standard references rather than attempting to memorise 90+ page slide decks.

- **Syllabus Scope:** Supervised, Unsupervised, and Semi-Supervised learning form the core of Module 1. Reinforcement Learning is covered as a dedicated full module later in the course. **Rote Learning** is explicitly noted as **excluded from the syllabus**.

- **Conceptual Retention:** Focus on understanding the mechanics of labelled vs. unlabelled learning rather than rote memorisation of definitions.
