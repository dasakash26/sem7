# ML Question Bank

Past questions are grouped by topic. The source column links to the original paper and gives the question number. When the same question has different marks across papers, each source shows its own mark value.

### Chapters

1. [[#1. ML Basics|ML Basics]]
2. [[#2. Evaluation and Bayes|Evaluation and Bayes]]
3. [[#3. Neural Networks|Neural Networks]]
4. [[#4. Feedforward and Graphical Models|Feedforward and Graphical Models]]
5. [[#5. Probabilistic Networks|Probabilistic Networks]]
6. [[#6. Deep Learning|Deep Learning]]
7. [[#7. Classification and Clustering|Classification and Clustering]]
8. [[#8. Reinforcement Learning|Reinforcement Learning]]

[[#Semester papers]] · [[#Class tests]] · [[#Extra practice answers]]

## 1. ML Basics

[Chapter notes](01%20-%20ML%20Basics/ML%20Basics.md)

### Learning settings and applications

| Question                                                                       | Marks | Source                                                                                  | Review                                                                            |
| ------------------------------------------------------------------------------ | ----: | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| State and briefly describe the types of machine learning algorithms.           |     6 | [2025 Final Q1][final-2025] · [2024 Final Q1][final-2024] · [2023 Final Q1][final-2023] #final-2025 #final-2024 #final-2023 | [[ML/01 - ML Basics/ML Basics#1.1 What a learner learns\|Learning types]]    |
| State the types of machine learning algorithms.                                |     2 | [2021–22 Final Q1][final-2021-22] #final-2021-22                                                       | [[ML/01 - ML Basics/ML Basics#1.1 What a learner learns\|Learning types]]    |
| Explain supervised and unsupervised learning, give examples, and compare them. |     6 | [2026 CT1 A Q1(a)][ct1-2026-a] #ct1-2026-set-a                                                          | [[ML/01 - ML Basics/ML Basics#1.1 What a learner learns\|Learning settings]] |
| Define machine learning and describe applications in three domains.            |     4 | [2022 CT1 Q3][ct1-2022] · [2024 CT1 Q3][ct1-2024] #ct1-2022 #ct1-2024                                       | [[ML/01 - ML Basics/ML Basics#1.1 What a learner learns\|Learning types]]    |
| Describe ML applications in three domains.                                     |     3 | [Undated CT1 Q3][ct1-undated] #ct1-undated                                                           | [[ML/01 - ML Basics/ML Basics#1.1 What a learner learns\|Learning types]]    |

### Learning workflow and system design

| Question | Marks | Source | Review |
|---|---:|---|---|
| Design a multilingual fake-blogger classifier. Justify features (2), explain extraction and storage (2), choose an algorithm and draw the workflow (4), and choose evaluation metrics (2). | 10 | [2023 Final Q9][final-2023] · [2021–22 Final Q7][final-2021-22] #final-2023 #final-2021-22 | [[#Shared design question: fake bloggers\|Full givens]] |
| Briefly explain the stages of machine learning. | 4 | [2026 CT1 A Q1(b)][ct1-2026-a] #ct1-2026-set-a | [[ML/01 - ML Basics/ML Basics#Seven stages of machine learning\|Seven stages]] |

#### Shared design question: fake bloggers

Sources #final-2021-22 #final-2023

A blogger is labelled fake when at least 10% of their posts are fake. Posts may be multilingual or mix languages. You have identifiers for about 1,000 bloggers and are told that at least 20% post fake blogs. Propose and justify features, explain extraction and storage, choose a model and draw its workflow, and specify evaluation metrics.

**Solution**

1. **Features.** Use character n-grams to retain clues in mixed-language text, and use claim-to-source similarity and source credibility as evidence about the claim. Treat language as context for preprocessing and evaluation.
2. **Extraction and storage.** Preserve the original post, detect its language or languages, and tokenize it. Build sparse n-gram features and attach the source features in one row per post, keyed by post ID and blogger ID. Fit text preprocessing on training data.
3. **Model and workflow.** Label a sample of training posts as fake or genuine. Train a supervised classifier such as logistic regression. Predict on each blogger’s posts, then divide the number predicted fake by the total number of posts. Flag the blogger when that fraction reaches $0.10$.

   Posts → post features → fake/genuine predictions → fraction per blogger → blogger label

4. **Evaluation.** Split by blogger so all posts by one author stay in the same split. Use independently labelled held-out bloggers. Report precision, recall and F1 for the fake-blogger class. Compare across languages to see where the classifier misses cases or raises false alarms.

**Result.** A blogger with 2 predicted fake posts out of 20 reaches the $10\%$ cutoff. The supplied $20\%$ figure describes the pool of bloggers and does not supply labels for individual bloggers.

**Extra practice**

| ID | Question |
|---|---|
| A1 | Explain the ML pipeline from raw data to final evaluation. Give one example of leakage and how to prevent it. #question-bank-practice |

### Feature engineering and dimensionality reduction

| Question | Marks | Source | Review |
|---|---:|---|---|
| Justify the need for dimensionality reduction in ML. | 3 | [2025 Final Q4][final-2025] · [2024 Final Q4][final-2024] #final-2025 #final-2024 | [[ML/01 - ML Basics/ML Basics#Why feature engineering matters\|Dimensionality reduction]] |
| Justify dimensionality reduction. | 2, 3 | [2021–22 Final Q5][final-2021-22] (2) · [2023 Final Q5][final-2023] (3) #final-2021-22 #final-2023 | [[ML/01 - ML Basics/ML Basics#Why feature engineering matters\|Dimensionality reduction]] |
| Explain why feature engineering matters with an example, and define dimensionality reduction. | 5 | [2026 CT1 B Q1(a)][ct1-2026-b] #ct1-2026-set-b | [[ML/01 - ML Basics/ML Basics#Why feature engineering matters]] |

### Generalization and ensembles

| Question | Marks | Source | Review |
|---|---:|---|---|
| Compare overfitting and underfitting using bias and variance. Give examples. | 6 | [2025 Final Q5][final-2025] · [2024 Final Q5][final-2024] #final-2025 #final-2024 | [[ML/01 - ML Basics/ML Basics#Inductive bias and practical limits\|Generalization and ensembles]] |
| Explain how an ensemble improves classification accuracy. | 2, 3 | [2021–22 Final Q4][final-2021-22] (2) · [2023 Final Q4][final-2023] (3) #final-2021-22 #final-2023 | [[ML/01 - ML Basics/ML Basics#Inductive bias and practical limits\|Generalization and ensembles]] |
| Explain overfitting and underfitting. | 4 | [2022 CT1 Q4][ct1-2022] · [2024 CT1 Q4][ct1-2024] #ct1-2022 #ct1-2024 | [[ML/01 - ML Basics/ML Basics#Inductive bias and practical limits\|Generalization and ensembles]] |
| Describe any two ensemble-learning techniques. | 4 | [2022 CT1 Q5][ct1-2022] · [2024 CT1 Q5][ct1-2024] · [Undated CT1 Q4][ct1-undated] #ct1-2022 #ct1-2024 #ct1-undated | [[ML/01 - ML Basics/ML Basics#Inductive bias and practical limits\|Generalization and ensembles]] |

## 2. Evaluation and Bayes

[Chapter notes](02%20-%20Evaluation%20and%20Bayes/Evaluation%20and%20Bayes.md)

### Evaluation metrics and sampling

| Question | Marks | Source | Review |
|---|---:|---|---|
| Define precision, recall, F-score and accuracy. | 4 | [2022 CT1 Q2][ct1-2022] · [2024 CT1 Q2][ct1-2024] #ct1-2022 #ct1-2024 | [[ML/02 - Evaluation and Bayes/Evaluation and Bayes#2.1 Estimate performance from a sample\|Classification metrics]] |
| Define sensitivity, specificity, precision and accuracy. | 4 | [Undated CT1 Q2][ct1-undated] #ct1-undated | [[ML/02 - Evaluation and Bayes/Evaluation and Bayes#2.1 Estimate performance from a sample\|Classification metrics]] |

**Extra practice**

| ID | Question |
|---|---|
| A4 | A fixed classifier gets 90 of 100 independent representative test cases right. Find its estimated standard error and approximate 95% accuracy interval. #question-bank-practice |

#### Extra practice ROC with tied scores

> **Question** #question-bank-practice
>
> Positive examples have scores $0.9,0.6$ and negatives have scores $0.6,0.1$. Predict positive when score $\ge t$. Trace the ROC and find its area.

**Solution**

Move equal-score examples together as the threshold falls.

| Threshold $t$ | TP | FP | TPR | FPR |
|---|---:|---:|---:|---:|
| Above $0.9$ | 0 | 0 | 0 | 0 |
| $0.9$ | 1 | 0 | $1/2$ | 0 |
| $0.6$ | 2 | 1 | 1 | $1/2$ |
| $0.1$ | 2 | 2 | 1 | 1 |

At threshold $0.9$ you catch one positive and flag no negatives. Lowering the threshold to $0.6$ admits both tied examples, so you catch the second positive and also flag one negative. The ROC points $(FPR,TPR)$ are $(0,0)$, $(0,0.5)$, $(0.5,1)$ and $(1,1)$. The first segment is vertical and contributes zero area. For each remaining segment, multiply its horizontal width by its average height.

$$
AUC=\frac12\frac{0.5+1}{2}+\frac12\frac{1+1}{2}=0.875.
$$

**Result.** AUC is 0.875. The ranking check gives three wins and one tie out of four positive–negative pairs. A win counts as 1 and a tie as $1/2$, giving $(3+1/2)/4=0.875$.

### Bayes, MAP and naive Bayes

| Question | Marks | Source | Review |
|---|---:|---|---|
| State conditional probability. With regular study probability 0.60 and high-mark probabilities 0.80 for regular and 0.30 for irregular study, which habit is more likely after observing high marks? | 5 | [2026 CT1 A Q1(c)][ct1-2026-a] #ct1-2026-set-a | [[ML/02 - Evaluation and Bayes/Evaluation and Bayes#2.2 Bayes' rule, concept learning, and optimal decisions\|Conditional probability and Bayes]] · [[ML/02 - Evaluation and Bayes/Evaluation and Bayes#Worked study habits problem\|Worked study-habits problem]] |
| State total probability. Given $P(S\mid M)=1/2$, $P(M)=1/5000$, and $P(S)=1/20$, find the probability of meningitis $M$ given a stiff neck $S$. | 5 | [2026 CT1 B Q1(b)][ct1-2026-b] #ct1-2026-set-b | [[ML/02 - Evaluation and Bayes/Evaluation and Bayes#Total probability and a diagnostic test]] |

**Extra practice**

| ID | Question |
|---|---|
| A2 | Derive the MAP decision from Bayes’ rule and explain when it agrees with maximum likelihood. #question-bank-practice |
| A3 | For two equally likely classes, vocab size 2, and word counts $(3,1)$ and $(1,3)$ for “offer” and “meeting”, use Laplace smoothing to classify “offer offer meeting”. #question-bank-practice |
| A5 | For $P(A)=0.3$, $P(B\mid A)=0.8$ and $P(B\mid A^c)=0.1$, calculate $P(B)$ and $P(A\mid B)$. #question-bank-practice |

## 3. Neural Networks

[Chapter notes](03%20-%20Neural%20Networks/Neural%20Networks.md)

### Neural networks and activation functions

| Question | Marks | Source | Review |
|---|---:|---|---|
| Explain an artificial neural network with a diagram. | 9 | [2025 Final Q8][final-2025] · [2024 Final Q8][final-2024] #final-2025 #final-2024 | [[ML/03 - Neural Networks/Neural Networks#3.1 From a threshold neuron to an MLP\|Neuron and activations]] |
| Compute the given neuron's output using sigmoid, tanh and ReLU with bias $0.5$. Inputs $(3.5,2.9,1.2)$, weights $(0.89,-2.07,3.5)$. | 6 | [2025 Final Q9][final-2025] · [2024 Final Q9][final-2024] #final-2025 #final-2024 | [[#Output of one neuron\|Worked output]] |
| Explain an ANN with a diagram (5) and explain three activation functions (5). | 10 | [2023 Final Q8][final-2023] #final-2023 | [[ML/03 - Neural Networks/Neural Networks#3.1 From a threshold neuron to an MLP\|Neuron and activations]] |
| Discuss neural network topologies and explain what activation functions do. | 5 | [2026 CT1 B Q1(c)][ct1-2026-b] #ct1-2026-set-b | [[ML/03 - Neural Networks/Neural Networks#3.1 From a threshold neuron to an MLP\|Activations]] · [[ML/03 - Neural Networks/Neural Networks#Early models and network topologies\|Topologies]] |
| Compute the binary-sigmoid output for inputs $(0.8,0.6,0.4)$, weights $(0.2,0.1,-0.3)$ and bias $0.35$. | 4 | [2022 CT2 Q1][ct2-2022] · [2024 CT2 Q1][ct2-2024] #ct2-2022 #ct2-2024 | [[#Three-input sigmoid neuron\|Worked sigmoid output]] |
| Explain any two activation functions with equations. | 4 | [2022 CT2 Q2][ct2-2022] #ct2-2022 | [[ML/03 - Neural Networks/Neural Networks#3.1 From a threshold neuron to an MLP\|Neuron and activations]] |
| Explain any three activation functions with equations. | 6 | [2024 CT2 Q2][ct2-2024] #ct2-2024 | [[ML/03 - Neural Networks/Neural Networks#3.1 From a threshold neuron to an MLP\|Neuron and activations]] |

#### Output of one neuron

> **Question** #final-2024 #final-2025
>
> A neuron uses inputs $(3.5,2.9,1.2)$, weights $(0.89,-2.07,3.5)$, and bias $0.5$. Compute its outputs for sigmoid, tanh, and ReLU.

**Solution**

First calculate one common input score. Multiply each input by its matching weight, then add the bias.

$$
z=3.5(0.89)+2.9(-2.07)+1.2(3.5)+0.5=3.115-6.003+4.2+0.5=1.812.
$$

| Activation | Substitute the score |
|---|---:|
| Sigmoid | $1/(1+e^{-1.812})\approx0.8596$ |
| Tanh | $(e^{1.812}-e^{-1.812})/(e^{1.812}+e^{-1.812})\approx0.9480$ |
| ReLU | $\max(0,1.812)=1.812$ |

**Result.** Sigmoid $\approx0.8596$, tanh $\approx0.9480$, and ReLU $=1.812$.

#### Three-input sigmoid neuron

> **Question** #ct2-2022 #ct2-2024
>
> For inputs $(0.8,0.6,0.4)$, weights $(0.2,0.1,-0.3)$ and bias $0.35$, find the output of a binary-sigmoid neuron.

**Solution**

The weighted score is $0.2(0.8)+0.1(0.6)-0.3(0.4)+0.35=0.45$. Apply $\sigma(z)=1/(1+e^{-z})$.

**Result:** The output is $\sigma(0.45)\approx0.6106$.

### Perceptron and logic gates

| Question | Marks | Source | Review |
|---|---:|---|---|
| Explain and draw a single perceptron. Use it to implement AND. | 7 | [2026 CT1 A Q2(a)][ct1-2026-a] #ct1-2026-set-a | [[ML/03 - Neural Networks/Neural Networks#3.2 Perceptron learning and logic gates\|Perceptron and learning diagram]] · [[ML/03 - Neural Networks/Neural Networks#Worked AND gate]] |
| Implement NAND using a perceptron. | 4 | [2026 CT1 B Q2(a)][ct1-2026-b] #ct1-2026-set-b | [[ML/03 - Neural Networks/Neural Networks#Worked NAND gate]] |
| Explain why one perceptron cannot implement XOR and how to overcome the limitation. | 5 | [Undated CT1 Q6][ct1-undated] #ct1-undated | [[ML/03 - Neural Networks/Neural Networks#3.2 Perceptron learning and logic gates\|Perceptron and XOR]] |

**Extra practice**

| ID | Question |
|---|---|
| B1 | Give perceptron parameters for AND and OR. Explain why one perceptron on the original inputs cannot implement XOR, and show a hidden-layer construction. #question-bank-practice |
| B4 | A perceptron starts at $w=(0,0),b=-0.5$. Update for $x=(1,0),y=1$ at $\eta=0.2$. Does one update already correct that example? #question-bank-practice |

## 4. Feedforward and Graphical Models

[Chapter notes](04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/Feedforward%20Networks.md)

### Feedforward networks and backpropagation

| Question | Marks | Source | Review |
|---|---:|---|---|
| Define a feedforward neural network and explain the purpose of backpropagation. | 4 | [2026 CT1 A Q2(b)][ct1-2026-a] #ct1-2026-set-a | [[ML/04 - Feedforward and Graphical Models/Feedforward Networks/Feedforward Networks#4.2 Forward pass and backpropagation\|Forward pass and backpropagation]] |
| Explain backpropagation for a multilayer perceptron with mathematical notation. | 5 | [2022 CT1 Q7][ct1-2022] · [2024 CT1 Q7][ct1-2024] · [Undated CT1 Q7][ct1-undated] #ct1-2022 #ct1-2024 #ct1-undated | [[ML/04 - Feedforward and Graphical Models/Feedforward Networks/Feedforward Networks#4.2 Forward pass and backpropagation\|Backpropagation]] |

**Extra practice**

| ID | Question |
|---|---|
| B2 | For $x=1$, two scalar weights initially 1, zero biases, sigmoid hidden and output activations, target 1 and BCE, compute the forward pass, both weight gradients, and both updated weights at $\eta=0.1$. #question-bank-practice |
| B5 | Three training losses are 0.1, 0.4 and 0.9. Find empirical risk and explain why it can differ from population risk. #question-bank-practice |

### Markov chains and HMMs

| Question | Marks | Source | Review |
|---|---:|---|---|
| Define an HMM and explain, with an example, why the state is hidden. | 4 | [2026 CT1 A Q2(c)][ct1-2026-a] #ct1-2026-set-a | [[ML/04 - Feedforward and Graphical Models/Graphical Models/Graphical Models#4.3 Hidden Markov models\|HMM and the tagging example]] |
| For S,S,S,R,R,C,C,S,S,S, predict day 11 with a Markov chain. Explain what changes if the true state is assumed observable. | 8 | [2026 CT1 B Q2(b)][ct1-2026-b] #ct1-2026-set-b | [[ML/04 - Feedforward and Graphical Models/Graphical Models/Graphical Models#Worked weather prediction with a Markov chain\|Worked weather prediction]] |

**Extra practice**

| ID | Question |
|---|---|
| C1 | Draw a two-state HMM and define $\pi,A,B$. State the two conditional independence assumptions. #question-bank-practice |
| C2 | With $\pi=(0.6,0.4)$, transition rows $(0.7,0.3),(0.4,0.6)$ and emission probabilities for symbol $a$ of $(0.5,0.2)$, compute $P(a,a)$ by the forward algorithm. #question-bank-practice |
| C3 | Explain what Viterbi, forward–backward, and Baum–Welch each return or estimate. #question-bank-practice |
| C4 | A two-state HMM has $\pi=(0.6,0.4)$, transition rows $(0.7,0.3),(0.4,0.6)$ and probabilities $(0.5,0.2)$ of emitting $a$. For observations $a,a$, find $P(y_1=1\mid a,a)$ using a backward value. #question-bank-practice |

### CRFs and belief propagation

| Question | Marks | Source | Review |
|---|---:|---|---|
| Give CRF applications and compare a CRF with an HMM. | 3 | [2026 CT1 B Q2(c)][ct1-2026-b] #ct1-2026-set-b | [[ML/04 - Feedforward and Graphical Models/Graphical Models/Graphical Models#4.5 Linear-chain CRFs\|Linear-chain CRFs]] |

**Extra practice**

| ID | Question |
|---|---|
| D1 | Write the linear-chain CRF score, probability, and partition function. Give one token feature and one transition feature. #question-bank-practice |
| D2 | For the sequences PP, PL, LP, LL with total scores $0,1,0,0$, compute $Z$, the best sequence, its probability, and the marginal probability that the second label is L. #question-bank-practice |
| D3 | Paths PP, PL, LP, LL have scores $0,1,0,0$ and the gold path is PL. Calculate the unregularized gradient for the P→L transition weight. Explain how to obtain the expected count for longer sequences. #question-bank-practice |
| D4 | For paths PP, PL, LP and LL with scores 2, 5, 0 and 2, calculate the partition function and the P→L weight update for gold path PL at learning rate 0.1. #question-bank-practice |
| D5 | In a binary pairwise graph, let $\phi_A=(1,1)$, $\phi_B=(2,1)$ and $\psi_{AB}=\begin{bmatrix}3&1\\1&3\end{bmatrix}$. Find the A→B message and B marginal. #question-bank-practice |

## 5. Probabilistic Networks

[Chapter notes](05%20-%20Probabilistic%20Networks/Probabilistic%20Networks.md)

### Hopfield, Boltzmann machines and RBMs

| Question | Marks | Source | Review |
|---|---:|---|---|
| Explain a restricted Boltzmann machine. | 3 | [2023 Final Q14][final-2023] #final-2023 | [[ML/05 - Probabilistic Networks/Probabilistic Networks#Restricted Boltzmann machines\|Restricted Boltzmann machine]] |
| Define a restricted Boltzmann machine. | 2 | [2021–22 Final Q12][final-2021-22] #final-2021-22 | [[ML/05 - Probabilistic Networks/Probabilistic Networks#Restricted Boltzmann machines\|Restricted Boltzmann machine]] |
| Explain Hopfield recall with a simulation and contrast it with a Boltzmann machine. | 8 | [2026 CT2 A Q1(a)][ct2-2026-a] #ct2-2026-set-a | [[ML/05 - Probabilistic Networks/Probabilistic Networks#5.1 Hopfield networks and associative recall\|Hopfield mechanism and simulation]] · [[ML/05 - Probabilistic Networks/Probabilistic Networks#5.2 Boltzmann machines and restricted Boltzmann machines\|Hopfield, BM and RBM comparison]] |
| Compare BM and RBM. Explain softmax with an example and contrast it with sigmoid. | 7 | [2026 CT2 B Q1(a)][ct2-2026-b] #ct2-2026-set-b | [[ML/05 - Probabilistic Networks/Probabilistic Networks#5.2 Boltzmann machines and restricted Boltzmann machines\|BM and RBM]] · [[ML/07 - Classification and Clustering/Classification and Clustering#Softmax regression and a complete multiclass loss check\|Softmax calculation and sigmoid comparison]] |

**Extra practice**

| ID | Question |
|---|---|
| E1 | Store $(1,-1,1)$ with unscaled Hebbian weights. Starting from $(1,1,1)$, update neuron 2 and calculate the energy change. #question-bank-practice |
| E2 | Compare Hopfield recall, an RBM Gibbs step, and an autoencoder training step. Name what gets updated in each. #question-bank-practice |
| E3 | For binary BM weights $w_{12}=2,w_{13}=-1,w_{23}=-1$, zero biases and $T=1$, enumerate the partition function and calculate $P(110)$. #question-bank-practice |

### Sigmoid networks and autoencoders

| Question | Marks | Source | Review |
|---|---:|---|---|
| Explain the architecture of an autoencoder. | 5 | [2025 Final Q12][final-2025] #final-2025 | [[ML/05 - Probabilistic Networks/Probabilistic Networks#Autoencoders\|Autoencoder]] |
| Explain an autoencoder. | 3 | [2023 Final Q13][final-2023] #final-2023 | [[ML/05 - Probabilistic Networks/Probabilistic Networks#Autoencoders\|Autoencoder]] |
| Define an autoencoder. | 2 | [2021–22 Final Q11][final-2021-22] #final-2021-22 | [[ML/05 - Probabilistic Networks/Probabilistic Networks#Autoencoders\|Autoencoder]] |
| Explain the purpose of sigmoid and illustrate the encoding and decoding phases of an autoencoder. | 7 | [2026 CT2 A Q1(b)][ct2-2026-a] #ct2-2026-set-a | [[ML/05 - Probabilistic Networks/Probabilistic Networks#Sigmoid networks\|Sigmoid]] · [[ML/05 - Probabilistic Networks/Probabilistic Networks#Autoencoders\|Encoding and decoding with a worked reconstruction]] |

**Extra practice**

| ID | Question |
|---|---|
| E4 | For $x=(1,0,1,0)$, use a sigmoid encoder with pre-activation scores $(1.0,0.6)$ for this input and a sigmoid decoder whose weight rows are $(0.8,0.2)$, $(0.1,0.7)$, $(0.6,0.4)$ and $(0.2,0.9)$, with biases $(0.1,-0.1,0,-0.2)$. Find the code and reconstruction MSE, then derive and update $W_{d,11}=0.8$ at learning rate $0.1$. #question-bank-practice |

## 6. Deep Learning

[Chapter notes](06%20-%20Deep%20Learning/Deep%20Learning.md)

### Deep learning, optimization and regularization

| Question | Marks | Source | Review |
|---|---:|---|---|
| Differentiate batch gradient descent and stochastic gradient descent. | 3 | [2023 Final Q10][final-2023] #final-2023 | [[ML/06 - Deep Learning/Deep Learning#Batch, epoch, and update\|Batch and SGD]] |
| Give two advantages and two disadvantages of deep learning. | 2, 4, 5 | [2021–22 Final Q8][final-2021-22] (2) · [2022 CT2 Q5][ct2-2022] (4) · [2024 CT2 Q3][ct2-2024] (5) #final-2021-22 #ct2-2022 #ct2-2024 | [[ML/06 - Deep Learning/Deep Learning#Perspectives and practical issues\|Deep learning perspectives]] |
| Briefly discuss regularization techniques for deep networks. | 6 | [2026 CT2 A Q2(b)][ct2-2026-a] #ct2-2026-set-a | [[ML/06 - Deep Learning/Deep Learning#Regularization and generalization\|Penalties, dropout and early stopping]] |
| Differentiate batch and stochastic gradient descent. | 3 | [2026 CT2 A Q2(c)][ct2-2026-a] #ct2-2026-set-a | [[ML/06 - Deep Learning/Deep Learning#Batch, epoch, and update\|Updates per batch and epoch]] |
| Explain what makes a network deep and briefly discuss its optimization methods. | 7 | [2026 CT2 B Q2(a)][ct2-2026-b] #ct2-2026-set-b | [[ML/06 - Deep Learning/Deep Learning#6.1 Architecture and training\|Depth and learned representations]] · [[ML/06 - Deep Learning/Deep Learning#Optimization methods\|Optimizers]] |

**Extra practice**

| ID | Question |
|---|---|
| B3 | Explain how momentum and early stopping affect training. State which split selects the checkpoint. #question-bank-practice |
| F1 | Given 130 examples and batch size 32, find the updates per epoch when the partial batch is kept. Training loss falls for five epochs and validation loss is $(0.7,0.6,0.5,0.52,0.57)$. Which checkpoint would you restore? #question-bank-practice |
| F3 | For $(1,2),(2,4),(3,6)$, $\hat y=wx$, $w_0=0$ and $\eta=0.1$, calculate one epoch of BGD, SGD and mini-batch GD with batch sizes 2 then 1. Use mean half-squared losses. #question-bank-practice |

### Convolutional neural networks

| Question | Marks | Source | Review |
|---|---:|---|---|
| Draw and explain a CNN architecture. | 7, 8, 10 | [2023 Final Q11][final-2023] (7) · [2021–22 Final Q9][final-2021-22] (8) · [2025 Final Q10][final-2025] (10) · [2024 Final Q10][final-2024] (10) #final-2023 #final-2021-22 #final-2025 #final-2024 | [[ML/06 - Deep Learning/Deep Learning#6.3 Convolutional networks\|CNN architecture]] |
| Explain a CNN step by step with a suitable example. | 8 | [2026 CT2 B Q1(b)][ct2-2026-b] #ct2-2026-set-b | [[ML/06 - Deep Learning/Deep Learning#6.3 Convolutional networks\|CNN architecture]] · [[ML/06 - Deep Learning/Deep Learning#Worked example From image to class\|Worked image-to-class calculation]] |
| Give two benefits of convolutional layers over fully connected layers for visual tasks. | 4 | [2022 CT2 Q4][ct2-2022] #ct2-2022 | [[ML/06 - Deep Learning/Deep Learning#6.3 Convolutional networks\|CNN architecture]] |
| Define a CNN and explain its layers with a diagram. | 7 | [2022 CT2 Q6][ct2-2022] #ct2-2022 | [[ML/06 - Deep Learning/Deep Learning#6.3 Convolutional networks\|CNN architecture]] |
| Define a CNN and explain the layers of a 2D CNN with a diagram. | 10 | [2024 CT2 Q4][ct2-2024] #ct2-2024 | [[ML/06 - Deep Learning/Deep Learning#6.3 Convolutional networks\|CNN architecture]] |

**Extra practice**

| ID | Question |
|---|---|
| F2 | For a $28\times28\times1$ input, eight $3\times3$ filters, stride 1, no padding, and one bias per filter, find the output shape and parameter count. Explain how changing the previous hidden state affects an RNN with the same current input. #question-bank-practice |

### RNNs and LSTMs

| Question | Marks | Source | Review |
|---|---:|---|---|
| Compare a feedforward network with a recurrent network. | 5 | [2025 Final Q11][final-2025] · [2024 Final Q11][final-2024] #final-2025 #final-2024 | [[ML/06 - Deep Learning/Deep Learning#6.4 Recurrent and recursive networks\|RNN and state]] |
| Explain the architecture of an LSTM. | 5 | [2024 Final Q12][final-2024] #final-2024 | [[ML/06 - Deep Learning/Deep Learning#Sequence outputs and gated recurrence\|LSTM gates]] |
| Differentiate feedforward and recurrent neural networks. | 4 | [2023 Final Q12][final-2023] · [2021–22 Final Q10][final-2021-22] #final-2023 #final-2021-22 | [[ML/06 - Deep Learning/Deep Learning#6.4 Recurrent and recursive networks\|RNN and state]] |
| Explain difficulties when training RNNs. | 2 | [2021–22 Final Q13][final-2021-22] #final-2021-22 | [[ML/06 - Deep Learning/Deep Learning#Why a gradient can vanish through depth or time\|Gradient through time]] |
| Explain how RNNs help with sequence modelling. | 6 | [2026 CT2 A Q2(a)][ct2-2026-a] #ct2-2026-set-a | [[ML/06 - Deep Learning/Deep Learning#6.4 Recurrent and recursive networks\|Recurrence and how context changes the prediction]] |

**Extra practice**

| ID | Question |
|---|---|
| F4 | For $h_t=\tanh(x_t+0.8h_{t-1})$, $h_0=0$ and output $\sigma(2h_t)$, compare “good” alone ($x=0.3$) with “not good” ($x=-1$ then 0.3). #question-bank-practice |

## 7. Classification and Clustering

[Chapter notes](07%20-%20Classification%20and%20Clustering/Classification%20and%20Clustering.md)

### Linear models and Fisher LDA

| Question | Marks | Source | Review |
|---|---:|---|---|
| Differentiate classification and regression. | 4, 5 | [2023 Final Q2][final-2023] (4) · [2025 Final Q2][final-2025] (5) · [2024 Final Q2][final-2024] (5) #final-2023 #final-2025 #final-2024 | [[ML/07 - Classification and Clustering/Classification and Clustering#7.1 Linear classification and logistic regression\|Classification and regression]] |
| Explain when to use regression. | 2 | [2021–22 Final Q2][final-2021-22] #final-2021-22 | [[ML/07 - Classification and Clustering/Classification and Clustering#7.1 Linear classification and logistic regression\|Classification and regression]] |
| Distinguish classification and regression with an example. | 3 | [2022 CT1 Q1][ct1-2022] · [2024 CT1 Q1][ct1-2024] · [Undated CT1 Q1][ct1-undated] #ct1-2022 #ct1-2024 #ct1-undated | [[ML/07 - Classification and Clustering/Classification and Clustering#7.1 Linear classification and logistic regression\|Classification and regression]] |

**Extra practice**

| ID | Question |
|---|---|
| G1 | For $z=\ln 3$, compute the logistic probability and log loss when $y=0$. #question-bank-practice |
| G2 | State Fisher’s criterion and explain what happens to a threshold when you rescale its projection direction by a positive constant. #question-bank-practice |

### Support vector machines

| Question | Marks | Source | Review |
|---|---:|---|---|
| Formulate the SVM optimization problem and outline how to solve it. | 6 | [2022 CT1 Q6][ct1-2022] · [2024 CT1 Q6][ct1-2024] #ct1-2022 #ct1-2024 | [[ML/07 - Classification and Clustering/Classification and Clustering#7.3 Support vector machines\|Support vector machines]] |
| Formulate the SVM problem and outline how to solve it. | 6 | [Undated CT1 Q5][ct1-undated] #ct1-undated | [[ML/07 - Classification and Clustering/Classification and Clustering#7.3 Support vector machines\|Support vector machines]] |
| Explain the significance of the optimal separating hyperplane in SVM. | 2 | [2022 CT2 Q3][ct2-2022] #ct2-2022 | [[ML/07 - Classification and Clustering/Classification and Clustering#7.3 Support vector machines\|Support vector machines]] |

**Extra practice**

| ID | Question |
|---|---|
| G3 | For $f(x)=3x_1+4x_2-2$ in canonical SVM scaling, give the unit normal, both margin equations, and the total width. #question-bank-practice |
| G6 | Derive the mapped XOR SVM parameters and verify KKT. #question-bank-practice |

### K-nearest neighbors

| Question | Marks | Source | Review |
|---|---:|---|---|
| Give one suitable application each for KNN and SVM. | 2 | [2021–22 Final Q3][final-2021-22] #final-2021-22 | [[ML/07 - Classification and Clustering/Classification and Clustering#7.4 K nearest neighbors\|KNN]] · [[ML/07 - Classification and Clustering/Classification and Clustering#7.3 Support vector machines\|Support vector machines]] |

**Extra practice**

| ID | Question |
|---|---|
| G4 | Class A points are $(0,0),(0,2),(2,0)$ and B points are $(5,5),(6,5),(5,6)$. Predict $(1,1)$ with KNN, K=3. Run K-means on the same unlabeled data from centers $(0,0),(5,5)$ and calculate final WCSS. #question-bank-practice |

#### KNN vote and tie

> **Question** #question-bank-practice
>
> Class A contains $(0,0),(0,2),(2,0)$; class B contains $(5,5),(6,5),(5,6)$. For query $q=(1,1)$, calculate Euclidean distances and predict with K=3. What happens with K=6?

**Solution**

Rank the points by squared distance:

| Point | Label | Squared Euclidean distance to q |
|---|---|---:|
| $(0,0)$ | A | 2 |
| $(0,2)$ | A | 2 |
| $(2,0)$ | A | 2 |
| $(5,5)$ | B | 32 |
| $(6,5)$ | B | 41 |
| $(5,6)$ | B | 41 |

**Result:** taking square roots does not change distance order. At K=3 all neighbors vote A. At K=6 the vote ties 3–3, so another rule is required.

### K-means

| Question | Marks | Source | Review |
|---|---:|---|---|
| Differentiate KNN and K-means. | 4, 5 | [2023 Final Q3][final-2023] (4) · [2025 Final Q3][final-2025] (5) · [2024 Final Q3][final-2024] (5) #final-2023 #final-2025 #final-2024 | [[ML/07 - Classification and Clustering/Classification and Clustering#7.5 K means clustering\|KNN and K-means]] |
| Run two K-means passes on the eight given points with seeds $A_1,A_4,A_7$. Report each pass's clusters (5) and centers (5). Plot the second-pass clusters and centers on a $10\times10$ grid (5). | 15 | [2025 Final Q6][final-2025] · [2024 Final Q6][final-2024] #final-2025 #final-2024 | [[#Three-cluster K-means\|Dataset and worked passes]] |
| Run two K-means passes on the eight given points using $A_1,A_4,A_7$ as seeds. Show memberships (3), centers (3) and the post-pass-two grid (4). | 10 | [2023 Final Q6][final-2023] · [2021–22 Final Q6][final-2021-22] #final-2023 #final-2021-22 | [[#Three-cluster K-means\|Dataset and worked passes]] |
| Cluster $(2,3),(3,3),(3,4),(4,3),(8,7),(9,8),(8,9),(9,9)$ with $K=2$. State the type of learning. | 8 | [2026 CT2 B Q2(b)][ct2-2026-b] #ct2-2026-set-b | [[ML/07 - Classification and Clustering/Classification and Clustering#Worked eight-point clustering]]. The paper supplies no seeds. State your choice before assigning points. This solution uses $(2,3)$ and $(8,7)$. K-means is unsupervised. |

#### Three-cluster K-means

> **Question** #final-2021-22 #final-2023 #final-2024 #final-2025
>
> Cluster $A_1=(2,10)$, $A_2=(2,5)$, $A_3=(8,4)$, $A_4=(5,8)$, $A_5=(7,5)$, $A_6=(6,4)$, $A_7=(1,2)$, and $A_8=(4,9)$. Start with centers $A_1,A_4,A_7$. Run two assignment/mean-update passes. Plot the second-pass groups and centers on a $10\times10$ grid.

**Solution**

Assign using squared Euclidean distance. In pass 1, $A_8$ has squared distances $5,2,58$, so it joins cluster 2. The pass 1 mean for cluster 2 is $((8+5+7+6+4)/5,(4+8+5+4+9)/5)=(6,6)$.

| Pass | Cluster 1 | Cluster 2 | Cluster 3 |
|---:|---|---|---|
| 1 | $A_1$ → $(2,10)$ | $A_3,A_4,A_5,A_6,A_8$ → $(6,6)$ | $A_2,A_7$ → $(1.5,3.5)$ |
| 2 | $A_1,A_8$ → $(3,9.5)$ | $A_3,A_4,A_5,A_6$ → $(6.5,5.25)$ | $A_2,A_7$ → $(1.5,3.5)$ |

Use the pass 1 centers for every comparison in pass 2. The table shows the squared distances used in both passes, in cluster order.

| Point | Pass 1 squared distances | Pass 2 squared distances | Assignment change |
|---|---|---|---|
| $A_1$ | $(0,13,65)$ | $(0,32,42.5)$ | 1 → 1 |
| $A_2$ | $(25,18,10)$ | $(25,17,2.5)$ | 3 → 3 |
| $A_3$ | $(72,25,53)$ | $(72,8,42.5)$ | 2 → 2 |
| $A_4$ | $(13,0,52)$ | $(13,5,32.5)$ | 2 → 2 |
| $A_5$ | $(50,13,45)$ | $(50,2,32.5)$ | 2 → 2 |
| $A_6$ | $(52,17,29)$ | $(52,4,20.5)$ | 2 → 2 |
| $A_7$ | $(65,52,0)$ | $(65,41,2.5)$ | 3 → 3 |
| $A_8$ | $(5,2,58)$ | $(5,13,36.5)$ | 2 → 1 |

Only $A_8$ moves. The new cluster 1 mean is $((2+4)/2,(10+9)/2)=(3,9.5)$. Removing $A_8$ from cluster 2 gives $((8+5+7+6)/4,(4+8+5+4)/4)=(6.5,5.25)$. Cluster 3 keeps its two members and its mean.

**Result.** The three centroids after pass 2 are $(3,9.5)$, $(6.5,5.25)$, and $(1.5,3.5)$. The point labels in the plot mark the original data. Crosses mark the new centroids.

![Coordinates from 0 to 10 on both axes showing all eight K-means points and the three centroids after the second update.](Figures/kmeans-three-clusters-two-passes.svg)

#### Two-cluster WCSS

> **Question** #question-bank-practice
>
> Cluster $(0,0),(0,2),(2,0),(5,5),(6,5),(5,6)$ with K-means, starting at $\mu_1=(0,0)$ and $\mu_2=(5,5)$. Show two assignment/update passes, check stability and calculate final WCSS.

**Solution**

Calculate squared distances to each center:

| Point | To initial center 1 | To initial center 2 | Cluster |
|---|---:|---:|---|
| $(0,0)$ | 0 | 50 | 1 |
| $(0,2)$ | 4 | 34 | 1 |
| $(2,0)$ | 4 | 34 | 1 |
| $(5,5)$ | 50 | 0 | 2 |
| $(6,5)$ | 61 | 1 | 2 |
| $(5,6)$ | 61 | 1 | 2 |

Update to $\mu_1=(2/3,2/3)$ and $\mu_2=(16/3,16/3)$. In the next assignment pass:

| Point | To updated center 1 | To updated center 2 | Cluster |
|---|---:|---:|---|
| $(0,0)$ | $8/9$ | $512/9$ | 1 |
| $(0,2)$ | $20/9$ | $356/9$ | 1 |
| $(2,0)$ | $20/9$ | $356/9$ | 1 |
| $(5,5)$ | $338/9$ | $2/9$ | 2 |
| $(6,5)$ | $425/9$ | $5/9$ | 2 |
| $(5,6)$ | $425/9$ | $5/9$ | 2 |

**Result:** assignments are unchanged, so the next mean update leaves both centers unchanged. Final WCSS is $(8+20+20)/9+(2+5+5)/9=20/3\approx6.6667$. Initial WCSS was $4+4+1+1=10$. WCSS uses squared distances.

![Two K-means clusters with data assignments and final centroids.](Figures/kmeans-centroids.svg)

### Hierarchical clustering

| Question | Marks | Source | Review |
|---|---:|---|---|
| Apply agglomerative clustering with Euclidean distance to the five given points using single and complete linkage. Draw both dendrograms (6+4). | 10 | [2025 Final Q7][final-2025] · [2024 Final Q7][final-2024] #final-2025 #final-2024 | [[#Worked single and complete linkage\|Five points and both solutions]] |
| On the five given points, use Euclidean distance to find agglomerative clusters under single and complete linkage. Draw both dendrograms (6+4). | 10 | [2023 Final Q7][final-2023] #final-2023 | [[#Worked single and complete linkage\|Five points and both solutions]] |

#### Worked single and complete linkage

> **Question** #final-2023 #final-2024 #final-2025
>
> Use Euclidean distance to build the single- and complete-linkage dendrograms for $P_1=(0.07,0.83)$, $P_2=(0.85,0.14)$, $P_3=(0.66,0.89)$, $P_4=(0.49,0.64)$ and $P_5=(0.80,0.46)$.

**Solution**

For points 3 and 4, $d_{34}=\sqrt{(0.66-0.49)^2+(0.89-0.64)^2}=0.3023$. The upper triangle contains every pairwise distance.

| Point | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|
| 1 | 1.0414 | 0.5930 | 0.4610 | 0.8184 |
| 2 | | 0.7737 | 0.6161 | 0.3239 |
| 3 | | | 0.3023 | 0.4522 |
| 4 | | | | 0.3585 |

Both methods first merge 3 with 4 because $d_{34}$ is the smallest distance. After that merge, the closest possible attachment to $\{3,4\}$ under single linkage is point 5 at $0.3585$. Complete linkage can only give an equal or larger distance to a cluster. Since $d_{25}=0.3239$ is smaller, both methods next merge 2 with 5. For clusters $\{3,4\}$ and $\{2,5\}$, the smallest cross-distance is $d_{45}=0.3585$ and the largest is $d_{23}=0.7737$. Single linkage therefore joins those clusters next. Under complete linkage, point 1 is only 0.5930 from $\{3,4\}$ using the largest cross-distance, so it joins that cluster first.

**Result**

Read each row from left to right. Each parenthesis gives a branch of the dendrogram and its join height.

| Linkage | Joins in order |
|---|---|
| Single | $(3,4)$ at 0.3023 → $(2,5)$ at 0.3239 → $(\{3,4\},\{2,5\})$ at 0.3585 → add 1 at 0.4610 |
| Complete | $(3,4)$ at 0.3023 → $(2,5)$ at 0.3239 → add 1 to $\{3,4\}$ at 0.5930 → join the two remaining clusters at 1.0414 |

![Both linkage dendrograms on the same distance scale, with labelled leaves P1 through P5.](Figures/linkage-worked-dendrograms.svg)

### Decision trees

**Extra practice**

| ID | Question |
|---|---|
| G5 | Ten records have 7 Yes and 3 No labels. Split A creates groups $(4Y,0N),(3Y,3N)$; split B creates $(5Y,0N),(2Y,3N)$. Compare information gains. #question-bank-practice |

#### Tree split criteria

> **Question** #question-bank-practice
>
> Ten records have seven Yes and three No labels. Split A gives children $(4Y,0N)$ and $(3Y,3N)$; split B gives $(5Y,0N)$ and $(2Y,3N)$. Calculate parent entropy, weighted child entropies and information gains. Which split should ID3 choose? Also compare the splits by Gini reduction and gain ratio. If C separates the mixed child into pure leaves with C=1 for Yes and C=0 for No, draw the tree and classify a record in that child with C=0.

**Solution**

Ten examples have seven Yes and three No labels, so $H(S)=-0.7\log_2 0.7-0.3\log_2 0.3=0.88129$ bits.

| Candidate | Child label counts | Weighted child entropy | Information gain |
|---|---|---:|---:|
| A | $(4Y,0N)$ and $(3Y,3N)$ | $(4/10)0+(6/10)1=0.6$ | 0.28129 |
| B | $(5Y,0N)$ and $(2Y,3N)$ | $(5/10)0+(5/10)0.97095=0.48548$ | 0.39582 |

Other split criteria are

$$
\operatorname{Gini}(S)=1-\sum_c p_c^2,\quad
\operatorname{SplitInfo}(A)=-\sum_v\frac{|S_v|}{|S|}\log_2\frac{|S_v|}{|S|},
$$

$$
\operatorname{GainRatio}(A)=\frac{IG(S,A)}{\operatorname{SplitInfo}(A)}
$$

Gain ratio requires nonzero split information. For the worked example, parent Gini is $1-0.7^2-0.3^2=0.42$.

| Criterion | Split A | Split B |
|---|---:|---:|
| Weighted child Gini | 0.30 | 0.24 |
| Gini reduction | 0.12 | 0.18 |
| Split information | 0.97095 | 1 |
| Gain ratio | 0.28971 | 0.39582 |

Information gain can favor attributes with many outcomes; gain ratio adjusts by split information. Actual algorithms may apply further selection rules.

**Result.** B wins by all three criteria. Its pure branch predicts Yes. The mixed branch splits on C.

![Feature B selects a pure Yes branch or a mixed branch split by C.](Figures/decision-tree-splits.svg)

An example taking the second B branch with C=0 is classified No. Further splits are chosen using only records reaching the current node.

## 8. Reinforcement Learning

[Chapter notes](08%20-%20Reinforcement%20Learning/Reinforcement%20Learning.md)

### RL framework and types

| Question | Marks | Source | Review |
|---|---:|---|---|
| Explain the types of reinforcement learning. | 4, 5 | [2023 Final Q16][final-2023] (4) · [2025 Final Q14][final-2025] (5) · [2024 Final Q14][final-2024] (5) #final-2023 #final-2025 #final-2024 | [[ML/08 - Reinforcement Learning/Reinforcement Learning#Types of RL and what is learned\|RL types]] |
| Contrast supervised learning and reinforcement learning. | 3 | [2021–22 Final Q15][final-2021-22] #final-2021-22 | [[ML/01 - ML Basics/ML Basics#1.1 What a learner learns\|Learning types]] · [[ML/08 - Reinforcement Learning/Reinforcement Learning#Types of RL and what is learned\|RL types]] |
| State the types of reinforcement learning. | 2 | [2021–22 Final Q16][final-2021-22] #final-2021-22 | [[ML/08 - Reinforcement Learning/Reinforcement Learning#Types of RL and what is learned\|RL types]] |
| Compare supervised learning with RL. Illustrate with an example. | 5 | [2022 CT2 Q7][ct2-2022] · [2024 CT2 Q5][ct2-2024] #ct2-2022 #ct2-2024 | [[ML/01 - ML Basics/ML Basics#1.1 What a learner learns\|Learning types]] · [[ML/08 - Reinforcement Learning/Reinforcement Learning#Types of RL and what is learned\|RL types]] |

### Bandits and Markov decision processes

| Question | Marks | Source | Review |
|---|---:|---|---|
| Define an MDP. | 2 | [2023 Final Q17][final-2023] · [2021–22 Final Q17][final-2021-22] #final-2023 #final-2021-22 | [[ML/08 - Reinforcement Learning/Reinforcement Learning#8.2 Returns, values, and Bellman equations\|MDP and values]] |

**Extra practice**

| ID | Question |
|---|---|
| H1 | Contrast a contextual bandit and an MDP. Give an example where the choice affects future states. #question-bank-practice |

### Control, TD and Q-learning

| Question | Marks | Source | Review |
|---|---:|---|---|
| Explain RL control learning, control policies, Q-learning and convergence. Give an application. | 10 | [2025 Final Q13][final-2025] · [2024 Final Q13][final-2024] · [2023 Final Q15][final-2023] · [2021–22 Final Q14][final-2021-22] #final-2025 #final-2024 #final-2023 #final-2021-22 | [[ML/08 - Reinforcement Learning/Reinforcement Learning#Q-learning]] |

**Extra practice**

| ID | Question |
|---|---|
| H2 | Update $Q(s,a)=1$ after reward 2 with $\gamma=0.9$, $\max_{a'}Q(s',a')=3$, and $\alpha=0.25$. Explain how the target would change if the next state were terminal. #question-bank-practice |
| H3 | For rewards 1 then 4 with termination, $\gamma=0.9$, $V(s)=2$, $V(s')=3$ and $\alpha=0.5$, compare the first-state MC and TD(0) updates. #question-bank-practice |

### Monte Carlo and importance sampling

| Question | Marks | Source | Review |
|---|---:|---|---|
| Explain how Monte Carlo methods work in RL. | 3, 4 | [2021–22 Final Q18][final-2021-22] (3) · [2023 Final Q18][final-2023] (4) #final-2021-22 #final-2023 | [[ML/08 - Reinforcement Learning/Reinforcement Learning#Monte Carlo prediction and control]] |

**Extra practice**

| ID | Question |
|---|---|
| H4 | For returns $(4,2)$ and importance weights $(2,1)$, compute ordinary and weighted importance-sampling estimates. #question-bank-practice |

### Policy gradients and tree search

**Extra practice**

| ID | Question |
|---|---|
| H5 | A sigmoid policy has $\theta=0$ and chooses action 1 at step 0. Its return is 4. Perform one REINFORCE contribution at learning rate 0.1. #question-bank-practice |
| H6 | Two UCT children have equal mean return. One has four visits and the other sixteen. Compare their exploration bonuses for the same parent count and constant. #question-bank-practice |

## Original papers

### Semester papers

| Paper | Total marks | Time |
|---|---:|---|
| [2025 Final][final-2025] | 100 | 3 hours |
| [2024 Final][final-2024] | 100 | 3 hours |
| [2023 Final][final-2023] | 100 | 3 hours |
| [2021–22 Final][final-2021-22] | 70 | 3 hours |

### Class tests

| Paper | Total marks | Time |
|---|---:|---|
| [2026 CT1 A][ct1-2026-a] | 30 | 1 hour |
| [2026 CT1 B][ct1-2026-b] | 30 | 1 hour |
| [2026 CT2 A][ct2-2026-a] | 30 | 1 hour |
| [2026 CT2 B][ct2-2026-b] | 30 | 1 hour |
| [2022 CT1][ct1-2022] | 30 | 1 hour |
| [2024 CT1][ct1-2024] | 30 | 1 hour |
| [Undated CT1][ct1-undated] | 30 | 1 hour |
| [2022 CT2][ct2-2022] | 30 | 1 hour |
| [2024 CT2][ct2-2024] | 30 | 1 hour |

## Extra practice answers

### A ML basics and Bayes

1. Define target and metric, split data, fit preprocessing and model on training data, select with validation and evaluate on the test set. Fitting transforms before the split can leak information.
2. With uniform priors, MAP and ML have the same maximizers.
3. Scores are $0.5(4/6)^2(2/6)=0.0741$ and $0.5(2/6)^2(4/6)=0.0370$; choose class 1.
4. Standard error 0.03; approximate interval $[0.8412,0.9588]$.
5. $P(B)=0.31$ and $P(A\mid B)=0.24/0.31\approx0.7742$.

### B ANN and backpropagation

1. Equal unit weights count the ones. AND needs a cutoff between 1 and 2, giving bias $-1.5$. OR needs a cutoff between 0 and 1, giving bias $-0.5$. XOR puts its positive pairs in opposite corners, so a line cannot separate them. Combine OR and NAND with AND. [[ML/03 - Neural Networks/Neural Networks#XOR and XNOR through hidden units|Derivation and truth tables]]
2. Hidden output 0.7311; prediction 0.6750; weight gradients approximately $-0.2376,-0.0639$; updated output/hidden weights $1.0238,1.0064$.
3. Momentum accumulates an update direction; early stopping selects the best validation checkpoint.
4. New weights $(0.2,0)$, bias $-0.3$ and score $-0.1$: still class 0, so not yet corrected.
5. Empirical risk $1.4/3\approx0.4667$. It averages observed losses rather than the whole target distribution.

### C HMM

1. Draw $y_1\to y_2$ with $y_1\to x_1$ and $y_2\to x_2$. $\pi$ gives the starting-state probabilities, $A_{ij}$ gives $P(y_{t+1}=j\mid y_t=i)$, and $B_i(x)$ gives the observation probability in state $i$. The next state depends on the current state, and each observation depends on its corresponding hidden state.
2. $\alpha_1=(0.3,0.08)$, $\alpha_2=(0.121,0.0276)$ and $P(a,a)=0.1486$.
3. Viterbi returns the best full path; forward–backward gives marginals; Baum–Welch estimates parameters with expected counts.
4. $\beta_1(1)=0.41$, so $P(y_1=1\mid a,a)=0.123/0.1486\approx0.8277$.

### D CRF and messages

1. The score is $S(x,y)=\sum_tE_t(y_t)+\sum_{t\ge2}T(y_{t-1},y_t)$. The partition function $Z(x)=\sum_{y'}e^{S(x,y')}$ sums the weights of all paths. Divide to get $P(y\mid x)=e^{S(x,y)}/Z(x)$. A token feature can fire for a capitalized word tagged P. A transition feature can fire on P→L.
2. $Z=e+3\approx5.7183$. Best path PL has probability 0.4754; second-label L marginal is $(e+1)/(e+3)\approx0.6502$.
3. Gradient $1-e/(e+3)\approx0.5246$. Longer-chain expected transition counts sum edge marginals.
4. $Z=2e^2+e^5+1\approx164.1913$; expected P→L count 0.9039 and update $+0.00961$.
5. A→B message $(4,4)$; unnormalized B belief $(8,4)$ and marginal $(2/3,1/3)$.

### E Probabilistic networks

1. Neuron 2 has field $-2$ and flips to $-1$; energy change $-4$.
2. Recall changes Hopfield states; Gibbs sampling changes sampled states; autoencoder training changes parameters using reconstruction gradients.
3. States 000, 001, 010, 100 and 111 each have energy 0. States 011 and 101 have energy 1. State 110 has energy $-2$. Thus $Z=5+2e^{-1}+e^2\approx13.1248$ and $P(110)=e^2/Z\approx0.5630$.
4. Code $(0.7311,0.6457)$, reconstruction approximately $(0.6930,0.6047,0.6675,0.6289)$, MSE 0.24149; decoder gradient $\partial L/\partial W_{d,11}\approx-0.02388$.

### F Deep networks

1. Five updates; restore epoch 3.
2. Output $26\times26\times8$; 80 parameters. The recurrent term $W_hh_{t-1}$ allows identical current inputs to produce different states.
3. Final weights: BGD 0.93333, SGD 1.892, mini-batch 1.85.
4. “Good” alone gives $h=\tanh(0.3)\approx0.2913$ and $0.6417$ after the sigmoid. “Not” first gives $h_1=\tanh(-1)\approx-0.7616$, so “good” next gives $h_2=\tanh(0.3+0.8h_1)\approx-0.2998$ and probability $0.3544$.

### G Classification and clustering

1. Probability 0.75; loss $-\ln0.25\approx1.3863$.
2. Fisher maximizes between-class separation relative to within-class scatter. A positive scaling of the direction requires the same scaling of the threshold.
3. Unit normal $(3/5,4/5)$, margin planes $3x_1+4x_2-2=\pm1$, width $2/5$.
4. KNN predicts A; centroids $(2/3,2/3),(16/3,16/3)$; WCSS $20/3$.
5. Information gains approximately 0.28129 and 0.39582 bits; choose B.
6. $w=(2,2,-4)$, $b=-1$ and multipliers $(8,6,6,4)$ for point order $00,01,10,11$. Margins, stationarity and complementary slackness hold.

### H Reinforcement learning

1. A contextual bandit chooses for immediate reward; an MDP action can change the future state, as in robot navigation.
2. Nonterminal target 4.7, new Q 1.925. Terminal target 2, new Q 1.25.
3. MC target 4.6 gives 3.3; TD target 3.7 gives 2.85.
4. Ordinary estimate 5; weighted estimate $10/3$.
5. $\Delta\theta=0.1(4)(0.5)=0.2$; new action-1 probability 0.5498.
6. Four visits gives twice the exploration bonus of sixteen visits.

For a short session, choose two calculations from different units. Check your work, then redo both from memory.

[[ML/04 - Feedforward and Graphical Models/Graphical Models/Graphical Models#4.5 Linear-chain CRFs|Worked CRF calculations]]

[final-2025]: Past%20Papers/Finals/2025_Final.pdf
[final-2024]: Past%20Papers/Finals/2024_Final.pdf
[final-2023]: Past%20Papers/Finals/2023_Final.pdf
[final-2021-22]: Past%20Papers/Finals/2021-22_Final.pdf
[ct1-2026-a]: Past%20Papers/Class%20Tests/CT1/2026_CT1_Set_A.png
[ct1-2026-b]: Past%20Papers/Class%20Tests/CT1/2026_CT1_Set_B.png
[ct2-2026-a]: Past%20Papers/Class%20Tests/CT2/2026_CT2_Set_A.png
[ct2-2026-b]: Past%20Papers/Class%20Tests/CT2/2026_CT2_Set_B.png
[ct1-2022]: Past%20Papers/Class%20Tests/CT1/2022_CT1.pdf
[ct1-2024]: Past%20Papers/Class%20Tests/CT1/2024_CT1.pdf
[ct1-undated]: Past%20Papers/Class%20Tests/CT1/CT1_Undated.pdf
[ct2-2022]: Past%20Papers/Class%20Tests/CT2/2022_CT2.pdf
[ct2-2024]: Past%20Papers/Class%20Tests/CT2/2024_CT2.pdf
