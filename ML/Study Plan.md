# Machine Learning Study Plan

**All eight modules · 16 study sessions · roughly 2–3 hours per session.** Adjust session lengths to your starting knowledge. Use the [study guide](Study%20Guide.md) for coverage and the [practice set](Practice.md) for closed-book checks.

## Study method

For each model, identify its purpose, follow the worked example, explain the governing equation and solve a similar calculation without notes. Use diagrams to trace information flow. Compare your solution only after finishing; redo the first incorrect step and everything that depends on it.

## Learning sessions

| Session | Read | Complete |
|---:|---|---|
| 1 | [Module 1](01%20-%20ML%20Basics/ML%20Basics.md) | Design an ML pipeline, prevent leakage, distinguish parameters/hyperparameters and calculate runtime; 1A–1C |
| 2 | [Module 2 evaluation](02%20-%20Evaluation%20and%20Bayes/Evaluation%20and%20Bayes.md#21-estimate-performance-from-a-sample) | Confusion matrix, F1, uncertainty interval and paired comparison; 2A |
| 3 | [Module 2 Bayesian learning](02%20-%20Evaluation%20and%20Bayes/Evaluation%20and%20Bayes.md#22-bayes-rule-concept-learning-and-optimal-decisions) | Bayes, ML/MAP, concept learning, naive Bayes, belief-network inference and EM; 2B–2C |
| 4 | [Module 3](03%20-%20Neural%20Networks/Neural%20Networks.md) | Neuron/activation calculations, perceptron updates, logic gates and XOR; 3A–3B |
| 5 | [Module 4 feedforward](04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/Feedforward%20Networks.md) | Risk/loss, complete forward/backward/update calculation, initialization and validation; 4A, 4D–4E |
| 6 | [Module 4 HMM](04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/Graphical%20Models.md#43-hidden-markov-models) | Markov transitions, forward/backward, Viterbi, state posterior and learning; 4B |
| 7 | [Module 4 Markov networks and CRF](04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/Graphical%20Models.md#44-markov-networks-belief-propagation-and-entropy) | Partition functions, messages, entropy, CRF decoding and observed-minus-expected updates; 4C, 4F–4G |
| 8 | [Module 5 Hopfield and BM](05%20-%20Probabilistic%20Networks/Probabilistic%20Networks.md#51-hopfield-networks-and-associative-recall) | Store/recall patterns, prove energy decrease, normalize BM probabilities and update weights; 5A, 5D |
| 9 | [Module 5 RBM and autoencoders](05%20-%20Probabilistic%20Networks/Probabilistic%20Networks.md#restricted-boltzmann-machines) | Reconstruction, CD-1, sigmoid forward pass and autoencoder gradients; 5B–5C, 5E |
| 10 | [Module 6 training](06%20-%20Deep%20Learning/Deep%20Learning.md#62-batch-size-loss-curves-and-regularization) | GD variants, momentum/Adam, regularization, dropout and early stopping; 6A, 6D |
| 11 | [Module 6 CNN and sequence models](06%20-%20Deep%20Learning/Deep%20Learning.md#63-convolutional-networks) | CNN operations/shapes, RNN state trace, BPTT and recursive composition; 6B–6C, 6E–6F |
| 12 | [Module 7 linear models and LDA](07%20-%20Classification/Classification.md#71-linear-classification-and-logistic-regression) | Logistic learning/log loss and Fisher scatter/projection derivation; 7A–7B |
| 13 | [Module 7 SVM and clustering](07%20-%20Classification/Classification.md#73-support-vector-machines) | Margin, soft margin, kernels/XOR/KKT, KNN, K-means and decision trees; 7C–7F |
| 14 | [Module 8](08%20-%20Reinforcement%20Learning/Reinforcement%20Learning.md) | Bandits, MDP, returns/Bellman, DP, MC/TD, Q-learning, importance sampling, REINFORCE and UCT; 8A–8F |

Session 14 is broad: split it into two sessions if RL is new. Likewise, use additional time for HMM/CRF and SVM derivations if you cannot reproduce their calculations independently.

## Final rehearsal

| Session | Activity | Finish |
|---:|---|---|
| 15 | Mixed closed-book practice | Select questions from every section A–H of the practice set. Include derivations and numericals. |
| 16 | Repair and recall | Redo weak questions, redraw model structures, and explain every key update rule without reading it. |

For each mistake, record the first incorrect step: concept, convention, equation choice or arithmetic. Rehearse again with a changed input so the correction is transferable.

## Final checklist

- [ ] Every syllabus block has been read and practised.
- [ ] Main models can be defined and compared without notes.
- [ ] Worked calculations can be reproduced with new numbers.
- [ ] HMM/CRF, LDA/SVM and Bellman/update derivations can be explained step by step.
- [ ] Training/inference, probability/score, marginal/path and reward/return distinctions are clear.
- [ ] Runtime, assumptions, convergence conditions and model limitations can be stated.

[Study guide](Study%20Guide.md) · [Chapter contents](readme.md)
