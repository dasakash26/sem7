# Machine Learning Study Guide

Prepare **all eight syllabus modules**, including both parts of Module 4. The chapter notes contain the explanations, derivations, worked examples and diagrams. Use this guide to check coverage and the [study plan](Study%20Plan.md) to organize sessions.

## Syllabus coverage

| Module | Read | Be able to explain or calculate |
|---:|---|---|
| 1 | [ML Basics](01%20-%20ML%20Basics/ML%20Basics.md) | Learning settings and formal model; applications; data/features; system design; generalization; runtime |
| 2 | [Evaluation and Bayes](02%20-%20Evaluation%20and%20Bayes/Evaluation%20and%20Bayes.md) | Accuracy and uncertainty; sampling/comparison; Bayes; concept learning; ML/MAP/Bayes-optimal decisions; naive Bayes; belief networks |
| 3 | [Neural Networks](03%20-%20Neural%20Networks/Neural%20Networks.md) | Early neuron models; activations; perceptron learning; multilayer structure; logic gates and XOR |
| 4A | [Feedforward Networks](04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/Feedforward%20Networks.md) | Risk/loss; forward pass and backpropagation; initialization; optimization; validation, regularization and model selection |
| 4B | [Graphical Models](04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/Graphical%20Models.md) | HMM; Markov networks; partition functions; belief propagation; entropy; CRF features, decoding and training |
| 5 | [Probabilistic Networks](05%20-%20Probabilistic%20Networks/Probabilistic%20Networks.md) | Hopfield storage/recall; BM probabilities/learning; RBM reconstruction/CD-1; sigmoid nets; autoencoders |
| 6 | [Deep Learning](06%20-%20Deep%20Learning/Deep%20Learning.md) | Perspectives/issues; deep feedforward training; regularization/optimization; CNN; recurrent and recursive networks |
| 7 | [Classification](07%20-%20Classification/Classification.md) | Linear/logistic models; LDA; separating hyperplanes; hard/soft-margin SVM; kernels; KNN, K-means and trees |
| 8 | [Reinforcement Learning](08%20-%20Reinforcement%20Learning/Reinforcement%20Learning.md) | Framework; immediate/contextual bandits; values and MDPs; DP; MC; policy/value iteration; off-policy MC; TD(0); Q-learning; policy search/REINFORCE; UCT |

The [official syllabus map](References/Syllabus.md) defines the eight blocks. KNN, K-means and decision trees are also retained from the supplied Lecture 29 summary. The presence of a topic in a source PDF alone does not establish its exam weight.

## Core calculations

| Area | Rehearse without notes |
|---|---|
| Evaluation and Bayesian inference | Confusion matrix, confidence interval, paired comparison, posterior and smoothed naive Bayes score |
| Neural networks | Perceptron update, NAND/XOR, full forward/backward pass and parameter count |
| Graphical models | Markov transition counts, HMM forward/Viterbi/posterior, message normalization and CRF expected-count update |
| Probabilistic networks | Hopfield matrix/energy, BM partition function, RBM update and autoencoder reconstruction/gradient |
| Deep networks | One epoch of each GD variant; penalties/dropout; CNN dimensions/operations and backward gradients; RNN forward/BPTT and recursive traces |
| Classification | Logistic and softmax loss/updates, LDA scatter/projection, SVM margin and mapped XOR, KNN vote, K-means WCSS and tree information gain |
| RL | Discounted return, Bellman backups, MC/TD/Q updates, importance sampling, policy update and UCT selection |

## Derivations to understand

- **Bayes and ML/MAP:** why likelihood and prior combine, and when a common denominator can be dropped.
- **Backpropagation:** why local derivatives multiply along paths and add across branches.
- **HMM and CRF inference:** why sums aggregate paths, maxima decode paths and normalization produces probabilities.
- **Hopfield convergence:** why one asynchronous flip cannot increase energy under the stated assumptions.
- **Fisher LDA and SVM:** how the objective produces the projection or margin rule; how KKT verifies the XOR solution.
- **Bellman equations:** why a return decomposes into immediate reward and discounted continuation.

## Practice and readiness

Use each chapter's exercises, then [Practice A–H](Practice.md). All chapter questions have answer checks. A complete attempt should contain assumptions, governing equations, intermediate calculations and a final interpretation.

You are prepared for a topic when you can:

1. Explain what problem it solves and why its mechanism helps.
2. Draw its structure or trace its data flow.
3. Choose the right equation and use it with changed numbers.
4. State an important assumption or limitation.
5. Distinguish it from a closely related method.

Cover all blocks before repeatedly revising a favorite topic. Use the [teacher chats](References/Teacher%20Chat%20Index.md) or indexed PDFs for a difficult step; the chapter notes remain the main reading sequence.
