# Machine Learning

[Semester README](../README.md)

**Study Notes · IT/PC/B/T/411**

[Three-day study plan](Study%20Plan.md) · [Past questions and practice](PY%20Question%20Bank.md) · [RB Teaching](RB%20Teaching.md) · [Original papers](Past%20Papers/) · [References](References/README.md)

## Chapters

| Module | Read | Be able to explain or calculate |
|---:|---|---|
| 1 | [ML Basics](01%20-%20ML%20Basics/ML%20Basics.md) | Learning settings and formal model; applications; data/features; system design; generalization; runtime |
| 2 | [Evaluation and Bayes](02%20-%20Evaluation%20and%20Bayes/Evaluation%20and%20Bayes.md) | Accuracy and uncertainty; sampling/comparison; Bayes; concept learning; ML/MAP/Bayes-optimal decisions; naive Bayes; belief networks |
| 3 | [Neural Networks](03%20-%20Neural%20Networks/Neural%20Networks.md) | Early neuron models; activations; perceptron learning; multilayer structure; logic gates and XOR |
| 4A | [Feedforward Networks](04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/Feedforward%20Networks.md) | Risk/loss; forward pass and backpropagation; initialization; optimization; validation, regularization and model selection |
| 4B | [Graphical Models](04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/Graphical%20Models.md) | HMM; Markov networks; partition functions; belief propagation; entropy; CRF features, decoding and training |
| 5 | [Probabilistic Networks](05%20-%20Probabilistic%20Networks/Probabilistic%20Networks.md) | Hopfield storage/recall; BM probabilities/learning; RBM reconstruction/CD-1; sigmoid nets; autoencoders |
| 6 | [Deep Learning](06%20-%20Deep%20Learning/Deep%20Learning.md) | Perspectives/issues; deep feedforward training; regularization/optimization; CNN; recurrent and recursive networks |
| 7 | [Classification and Clustering](07%20-%20Classification%20and%20Clustering/Classification%20and%20Clustering.md) | Linear/logistic models; LDA; separating hyperplanes; hard/soft-margin SVM; kernels; KNN, K-means, hierarchical linkage and trees |
| 8 | [Reinforcement Learning](08%20-%20Reinforcement%20Learning/Reinforcement%20Learning.md) | Framework; immediate/contextual bandits; values and MDPs; DP; MC; policy/value iteration; off-policy MC; TD(0); Q-learning; policy search/REINFORCE; UCT |

The [official syllabus map](References/Syllabus.md) defines the eight blocks. Classroom Day 31 covers KNN, K-means, and trees. Its clustering slides also explain the linkage methods used in the semester papers.

## Exam preparation

- **Recurring finals:** K-means updates, CNN architecture, and RL control or Q-learning appear in all four papers. Single- and complete-linkage dendrograms appear in the three newer papers. The 2024 and 2025 finals share every question except Q12. Use 2023 for a fresh rehearsal after practising either of those papers. [[ML/PY Question Bank#Semester papers]]
- **Derivations to reconstruct:** Bayes and MAP, backpropagation, HMM/CRF sum versus max, Hopfield energy descent, Fisher projection and SVM margins, and the Bellman backup. Start with the problem and assumptions, then show the equation and the steps that justify it.
- **Readiness check:** Explain the method from memory, draw its flow or architecture where relevant, and solve a class example with changed numbers. Use the mark value to decide how much working to show.

**Worked examples** follow the saved class material and 2026 CT questions. [[ML/References/Classroom Processing Audit#Worked-example sources|Worked-example sources]]

## Chapter sources

The [Classroom archive](References/classroom%20contents.md) maps class days to sources. The shared [SEC1609 compilation](https://drive.google.com/file/d/17nV4s48Js33bDt0soihfh6dizBUo3o4E/view?usp=classroom_web&authuser=0) covers neural networks on pp. 2–46.

### 1. Introduction to Machine Learning

- [Machine Learning Introduction](01%20-%20ML%20Basics/sources/01_Machine_Learning_Introduction.pdf)

### 2. Evaluating Hypotheses and Bayesian Learning

- [Bayesian Methods](02%20-%20Evaluation%20and%20Bayes/sources/02_Bayesian_Methods.pdf)
- [Bayesian classification, pp. 31–41](02%20-%20Evaluation%20and%20Bayes/sources/01_Bayesian_Learning.pdf#page=31)
- [Bayesian Learning Notes](02%20-%20Evaluation%20and%20Bayes/sources/04_Bayesian_Learning_Notes.pdf)
- [Bayesian Applications](02%20-%20Evaluation%20and%20Bayes/sources/03_Bayesian_Applications.pdf)

### 3. Artificial Neural Networks

- [Perceptron Learning](03%20-%20Neural%20Networks/sources/02_Perceptron_Learning.pdf)
- [Neural Network Foundations](03%20-%20Neural%20Networks/sources/01_Neural_Network_Foundations.pdf)
- [Multilayer Perceptrons](03%20-%20Neural%20Networks/sources/03_Multilayer_Perceptrons.pdf)

### 4. Feedforward Networks and Graphical Models

#### Feedforward Networks

- [Neural Networks for NLP Slides](04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/sources/09_Neural_Networks_for_NLP_Slides.pdf)
- [Multilayer Perceptrons](04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/sources/02_Multilayer_Perceptrons.pdf)
- [Neural Networks for NLP](04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/sources/10_Neural_Networks_for_NLP.pdf)
- [MLP and Backpropagation](04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/sources/05_MLP_and_Backpropagation.pdf)
- [Feedforward Networks Chapter](04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/sources/08_Feedforward_Networks_Chapter.pdf)
- [Feedforward Networks Collins](04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/sources/07_Feedforward_Networks_Collins.pdf)
- [Perceptrons and Feedforward Nets](04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/sources/03_Perceptrons_and_Feedforward_Nets.pdf)
- [Feedforward and Backpropagation](04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/sources/04_Feedforward_and_Backpropagation.pdf)
- [Chain rule notes, pp. 4–8](04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/sources/06_Backpropagation_Derivation.pdf#page=4)
- [Perceptron Learning](04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/sources/01_Perceptron_Learning.pdf)

#### Graphical Models

- [Markov Chains and HMMs](04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/sources/04_Markov_Chains_and_HMMs.pdf)
- [Conditional Random Fields](04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/sources/05_Conditional_Random_Fields.pdf)
- [HMM Inference and Learning](04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/sources/02_HMM_Inference_and_Learning.pdf)
- [HMM Algorithms](04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/sources/03_HMM_Algorithms.pdf)
- [HMM Foundations](04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/sources/01_HMM_Foundations.pdf)

### 5. Probabilistic Neural Networks

- [Srihari, autoencoders, pp. 9–29](05%20-%20Probabilistic%20Networks/sources/04_Autoencoders_Srihari.pdf#page=9)
- [Hopfield recall, energy, and storage, pp. 23–78](05%20-%20Probabilistic%20Networks/sources/01_Hopfield_Networks.pdf#page=23)
- [Hopfield and Boltzmann machines, pp. 17–81 and 97–192](05%20-%20Probabilistic%20Networks/sources/05_Hopfield_and_Boltzmann_Reference.pdf#page=17)
- [Salakhutdinov, autoencoders, pp. 4–34](05%20-%20Probabilistic%20Networks/sources/03_Autoencoders_Salakhutdinov.pdf#page=4)
- [Boltzmann sampling and RBM training, pp. 41–103](05%20-%20Probabilistic%20Networks/sources/02_Boltzmann_Machines_and_RBMs.pdf#page=41)

### 6. Modern Practical Deep Networks

- [Classroom deep-learning revision notes](06%20-%20Deep%20Learning/sources/07_Deep_Learning_Revision.pdf)
- [Deep feedforward networks, CNNs, and RNNs, pp. 4–60](06%20-%20Deep%20Learning/sources/01_Deep_Learning_Overview.pdf#page=4)
- [Regularization, pp. 5–40](06%20-%20Deep%20Learning/sources/03_Regularization_Methods.pdf#page=5)
- [Regularization and optimization, pp. 9–27](06%20-%20Deep%20Learning/sources/02_Training_and_Regularization.pdf#page=9)
- [Deep learning notes, pp. 16–30 and 40–50](06%20-%20Deep%20Learning/sources/06_Deep_Learning_Reference.pdf#page=16)
- [MIT sequence modeling, pp. 16–77](06%20-%20Deep%20Learning/sources/04_RNN_Sequence_Modeling.pdf#page=16)
- [Karpathy RNN slides, pp. 49–75](06%20-%20Deep%20Learning/sources/05_RNN_Visualization_Karpathy.pdf#page=49)
- [[ML/04 - Feedforward and Graphical Models/Feedforward Networks/Feedforward Networks#4.2 Forward pass and backpropagation|Feedforward backpropagation refresher]]

### 7. Classification and Clustering

- [Clustering overview](07%20-%20Classification%20and%20Clustering/sources/09_Clustering.pdf) · [K-means and hierarchical linkage](07%20-%20Classification%20and%20Clustering/sources/10_K_Means_and_Hierarchical_Clustering.pdf)
- [LDA tutorial, pp. 7–31](07%20-%20Classification%20and%20Clustering/sources/04_LDA_Tutorial.pdf#page=7)
- [Zisserman, SVMs, pp. 10–19 and 30–39](07%20-%20Classification%20and%20Clustering/sources/06_SVM_Linear_Margins.pdf#page=10)
- [Hoiem, regression and logits, pp. 5–27](07%20-%20Classification%20and%20Clustering/sources/01_Linear_and_Logistic_Regression.pdf#page=5)
- [Harvard CS109A, logistic regression, pp. 17–36](07%20-%20Classification%20and%20Clustering/sources/02_Logistic_Regression_Slides.pdf#page=17)
- [Unit II notes, pp. 6–10](07%20-%20Classification%20and%20Clustering/sources/08_Classification_Methods.pdf#page=6)
- [Fisher discriminants, pp. 3–13 and 21–28](07%20-%20Classification%20and%20Clustering/sources/05_Linear_Discriminant_Functions.pdf#page=3)
- [Rakotomalala, SVMs, pp. 5–33](07%20-%20Classification%20and%20Clustering/sources/07_SVM_Margins_and_Kernels.pdf#page=5)
- [Logistic regression notes, pp. 1–5](07%20-%20Classification%20and%20Clustering/sources/03_Logistic_Regression_Derivation.pdf)

### 8. Reinforcement Learning

- [Classroom RL slides](08%20-%20Reinforcement%20Learning/sources/01_Reinforcement_Learning.pdf)
- [Completed teacher chat](References/Teacher%20Chats/RL%20-%20Complete%20Lessons.md)
- [Sutton and Barto, chapters 2–6 and 13](https://msdnaa.eecs.berkeley.edu/~cs188/fa19/assets/files/SuttonBartoIPRLBook2ndEd.pdf)
- [Original UCT paper](https://sites.ualberta.ca/~szepesva/papers/ecml06.pdf)
