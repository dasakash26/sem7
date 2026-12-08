# ML Final · Three-Day Study Plan

Plan for about **5 hours of study per day**, plus breaks. Use [RB Teaching](RB%20Teaching.md) to review what ma’am taught and practise the class numericals. Use the [chapter guide](readme.md) for full explanations and the [PY Question Bank](PY%20Question%20Bank.md) for past-paper practice. Check the first wrong step in each answer before moving on.

## Day 1 · Foundations and neural networks

| Time | Cover | Closed-book check |
|---:|---|---|
| 40 min | **Module 1.** Learning types, stages, feature engineering, dimensionality reduction, ensembles and bias–variance. | Compare two learning types and outline the [[ML/PY Question Bank#Shared design question: fake bloggers\|fake-blogger pipeline]]. |
| 60 min | **Module 2.** Evaluation and sampling, Bayes/MAP, naive Bayes and belief networks. | Compute a posterior and a confusion-matrix metric. |
| 45 min | **Module 3.** Neuron models, activations, perceptron updates and logic gates. | Solve the [[ML/PY Question Bank#Output of one neuron\|three-activation question]], then implement NAND or explain why XOR needs a hidden layer. |
| 85 min | **Module 4.** Feedforward/backpropagation, Markov chains, HMMs, CRFs, belief propagation and entropy. | Do one backprop update, one weather forecast and one short HMM or CRF traceback. |
| 60 min | **Module 5.** Hopfield recall, BM versus RBM, sigmoid networks and autoencoders. | Trace a Hopfield flip, explain the two RBM training phases, and draw the encoder and decoder. |
| 20 min | **Recall.** | Rework the two steps you found hardest, without looking at the solutions. |

## Day 2 · Deep learning, clustering and RL

| Time | Cover | Closed-book check |
|---:|---|---|
| 70 min | **Module 6.** CNN, RNN and LSTM, optimizers and regularization. | Draw a CNN, trace convolution → ReLU → pooling → flattening → dense scores → softmax, and explain how the previous state changes an RNN output. |
| 70 min | **Module 7.** KNN, K-means, hierarchical linkage and decision trees. | Run the [[ML/PY Question Bank#Three-cluster K-means\|two K-means passes]], trace both linkage methods, and compute an information gain. |
| 60 min | **Module 7.** Logistic regression, Fisher LDA and SVM. | Compute log loss, project a point using the Fisher direction, and derive the margin width from the canonical planes. |
| 80 min | **Module 8.** Bandits, MDPs, Bellman backups, policy/value iteration, MC, TD and Q-learning. Review REINFORCE, off-policy MC and UCT. | Solve a Bellman backup and Q update. Compare MC and TD targets, then explain Q-learning convergence in a short written answer. |
| 20 min | **Recall.** | Write the K-means steps, CNN pipeline and Q-learning update from memory. Mark anything that still needs repair. |

## Day 3 · Timed final and corrections

| Time | Task | What to finish |
|---:|---|---|
| 180 min | Sit the [2025 final](Past%20Papers/Finals/2025_Final.pdf). If you’ve already practised 2024 or 2025, sit the [2023 final](Past%20Papers/Finals/2023_Final.pdf). | Write full answers under the paper’s time limit. Leave a few minutes to check calculations, labels and plots. |
| 75 min | Check the paper using the [[ML/PY Question Bank#Chapters\|question bank’s review links]] and chapter solutions. | Identify the first wrong step in each missed answer, then redo the question on a blank page. |
| 30 min | Revisit one weak numerical method and one weak theory answer. | Solve a fresh numerical with changed inputs and write the theory answer with a diagram or short comparison. |
| 15 min | Final recall. | Review only the mistakes and assumptions that still trip you up. |

If Day 3 is short, sit **50 marks in 90 minutes** across several modules and keep the correction block.
