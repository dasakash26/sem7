# Machine Learning Cheat Sheet

[1 Basics](#1-ml-basics) · [2 Bayes and evaluation](#2-evaluation-and-bayes) · [3 Neurons](#3-neural-networks) · [4 Backpropagation and graphs](#4-feedforward-and-graphical-models) · [5 Probabilistic networks](#5-probabilistic-networks) · [6 Deep learning](#6-deep-learning) · [7 Classification and clustering](#7-classification-and-clustering) · [8 Reinforcement learning](#8-reinforcement-learning)

[Full chapter notes](readme.md) · [Past questions and worked practice](PY%20Question%20Bank.md)

## 1. ML Basics

| Topic | What to remember |
|---|---|
| **Learning task** | $T$ is the task, $E$ is experience, and $P$ is a performance measure. A learner improves at $T$, measured by $P$, with more $E$. |
| **Three settings** | Supervised learns from targets (spam labels, house prices). Unsupervised finds structure (customer clusters). Reinforcement learning learns actions from rewards. |
| **How models learn** | Batch learning fits stored data, while online learning updates with incoming data. Instance-based methods compare examples, while model-based methods fit parameters. |
| **Data and features** | A scalar has one value. A vector has one axis, and an image can use a height × width × channel tensor. One-hot encode categories. Scale numbers when units affect distance or training. |
| **Dimensionality reduction** | Selection keeps existing features. Extraction creates new ones. PCA projects onto directions of high variance. |
| **Generalization** | Train to fit parameters, validate to choose settings, and test once for final performance. Fit scaling, imputation, and feature selection inside each training fold to avoid leakage. |
| **Runtime** | A dense layer from $d$ inputs to $k$ outputs has $dk$ weights and $k$ biases. Forward cost grows with connections, while training also repeats gradient calculations over examples and epochs. |

**Workflow** · Define the task and metric → collect and split data → prepare features → train → validate → test → deploy and monitor. Use group-aware splits for related records and chronological splits for forecasts.

## 2. Evaluation and Bayes

In a confusion matrix, TP and TN are correct positive and negative predictions. FP and FN are false positives and false negatives.

| Need | Formula or rule |
|---|---|
| **Confusion matrix** | Fix the positive class first. Precision $=TP/(TP+FP)$, recall $=TP/(TP+FN)$, specificity $=TN/(TN+FP)$, accuracy $=(TP+TN)/n$. |
| **F1 and ROC** | $F_1=2PR/(P+R)$ for precision $P$ and recall $R$. ROC plots recall against $FP/(FP+TN)$ as the threshold varies. AUC measures how often a positive outranks a negative, giving ties half credit. |
| **Accuracy uncertainty** | For a fixed model on independent, representative test cases, $SE=\sqrt{\hat p(1-\hat p)/n}$. Approximate 95% interval $\hat p\pm1.96SE$. Compare models on the same cases or splits. |
| **Bayes’ rule** | $P(H\mid D)=P(D\mid H)P(H)/P(D)$. Find evidence by summing $P(D\mid H)P(H)$ over the hypotheses that cover all possibilities. |
| **Bayesian decisions** | ML maximizes likelihood. MAP maximizes posterior. Bayes-optimal prediction weights each hypothesis’s prediction by its posterior. With noise-free concept learning, the version space contains every hypothesis consistent with the data. |
| **Naive Bayes** | Score each class by prior × product of feature likelihoods. Assumes conditional independence given the class. Add-one smoothing uses $(\text{count}+1)/(\text{total}+K)$ for $K$ possible values. |
| **Belief networks and EM** | A belief network factors the joint distribution as a product of node probabilities given parents. Sum over unobserved variables. In EM, estimate hidden assignments or counts, then refit parameters using those expectations. |

## 3. Neural Networks

- **Neuron.** Compute $z=w^Tx+b$, then activation $a=g(z)$. The bias shifts the threshold. A layer collects many neurons, and an MLP passes activations through one or more hidden layers.
- **Early models.** McCulloch–Pitts uses a fixed threshold. A perceptron learns from class mistakes. ADALINE trains on the error of its linear score using squared loss.
- **Activations.** Step makes a hard decision. Sigmoid maps to $(0,1)$ with derivative $\sigma(z)[1-\sigma(z)]$. Tanh maps to $(-1,1)$. ReLU returns $\max(0,z)$.
- **Perceptron update.** With labels $0/1$, set $w\leftarrow w+\eta(y-\hat y)x$ and $b\leftarrow b+\eta(y-\hat y)$. With labels $\pm1$, add $\eta yx$ and $\eta y$ on a mistake, following the question’s convention for ties.
- **Logic gates.** Use the truth table to choose scores above or below the threshold. With output 1 at $z\ge0$, AND uses $w=(1,1)$ and $b=-1.5$. XOR is not linearly separable, so combine hidden gates, for example $\operatorname{AND}(\operatorname{OR},\operatorname{NAND})$.

## 4. Feedforward and Graphical Models

### Forward pass and backpropagation

**Forward** · $z=Wa+b$ → activation → prediction → loss. **Backward** · apply the chain rule and add contributions from branches. A unit’s **delta** is $\partial L/\partial z$, the effect of its pre-activation score on the loss.

- **Loss.** Squared error fits numerical targets. Binary cross-entropy fits a sigmoid probability. Softmax with cross-entropy fits one of several classes. Log loss is $-\ln(\text{probability assigned to the true class})$.
- **Gradients.** For sigmoid with binary cross-entropy or softmax with cross-entropy, output delta is $\hat y-y$. Weight gradient is delta × incoming activation. Bias gradient is delta. For a hidden layer, propagate deltas back through the next layer’s weights, then multiply by the local activation derivative.
- **Training.** Empirical risk averages training losses. Update $\theta\leftarrow\theta-\eta\nabla L$ after computing all gradients with the old weights. Average for a mean batch loss. Initialize weights differently so hidden units can learn different features. Xavier suits tanh and He suits ReLU.
- **Text input.** A feedforward text model uses a fixed representation such as pooled embeddings or a concatenated window. Pooling loses order, while concatenation preserves position.

### Markov chains, HMMs and CRFs

| Model | Representation and calculation |
|---|---|
| **Markov chain** | Current state determines the distribution of the next state. Estimate each transition by its count divided by the outgoing total. Predict from a known last state using its transition row. |
| **HMM** | Hidden states follow a Markov chain and emit observed symbols. The model uses initial probabilities $\pi$, transitions $A$, and emissions $B$. A complete path’s joint probability multiplies its start, transition, and emission probabilities. |
| **Linear-chain CRF** | Given input $x$, score each label sequence $y$ by adding token and adjacent-label scores. $P(y\mid x)=e^{S(x,y)}/Z(x)$, where $Z(x)$ sums exponentiated scores over all label sequences. Learn weights from observed minus expected feature counts. |
| **Markov network** | Undirected graph with nonnegative clique potentials. Multiply the potentials and divide by the partition function, the sum of these products over all assignments. |

- **HMM forward.** Start at $\alpha_1(j)=\pi_jB_j(o_1)$. Extend with $\alpha_t(j)=B_j(o_t)\sum_i\alpha_{t-1}(i)A_{ij}$. Sum the final row for the observation probability.
- **Viterbi.** Keep the best predecessor for each ending state or label. Use **max** in place of **sum**, record the winners, and trace back from the best final entry. Forward–backward gives marginals for individual states or edges. Baum–Welch uses HMM expected counts for training.
- **Belief propagation.** To send a message, multiply the local factors and incoming messages except the receiver’s, then sum out the sender’s variable. Exact on trees, approximate on graphs with loops.
- **Entropy.** $H(p)=-\sum_xp(x)\log p(x)$ measures uncertainty. Base 2 gives bits. Cross-entropy uses $-\sum_xp(x)\log q(x)$ to evaluate predicted distribution $q$.

## 5. Probabilistic Networks

| Model | What it does | How it learns or updates |
|---|---|---|
| **Hopfield** | Recalls a stored bipolar pattern from a noisy cue. | Store patterns with $w_{ij}=\sum_p x_i^{(p)}x_j^{(p)}$ for $i\ne j$, with $w_{ii}=0$. Recall by updating one unit at a time from the sign of its local field. With symmetric weights, asynchronous recall never raises the energy. |
| **Boltzmann machine** | Learns probabilities of binary configurations. | Sample an individual unit using its conditional on-probability. Change each weight by learning rate × **data coactivation minus model coactivation**. |
| **Restricted BM** | Uses visible–hidden connections only. | Given one layer, units in the other layer can be sampled independently. CD-1 samples visible data → hidden → visible reconstruction → hidden, then contrasts data and reconstruction coactivations. |
| **Autoencoder** | Encodes input $x$ into a latent code $z$ and reconstructs it as $\hat x$. | Use the input as the target. Train the encoder and decoder by backpropagating reconstruction loss. A bottleneck or other constraint encourages useful representations. |

**Boltzmann calculation.** For binary bits, $E(x)=-\sum_{i<j}w_{ij}x_ix_j-\sum_i b_ix_i$. Convert each energy to $e^{-E(x)/T}$ and divide by their sum. For one bit with the others fixed, normalize its two on/off weights. This gives $\sigma(\text{local field}/T)$. Turn the bit on if a uniform draw is below that probability.

**Other architectures.** Sigmoid networks apply sigmoid after each layer’s weighted sum, and BPNs train feedforward networks by backpropagation. BAM recalls paired patterns. SOM organizes nearby prototypes, LVQ labels prototypes, and ART uses a vigilance threshold to accept a category. Counterpropagation maps a winning prototype to a target. Cascade-correlation adds hidden units to fit remaining errors. PNN estimates class densities, while GRNN averages nearby targets with Gaussian weights.

## 6. Deep Learning

| Topic | What to remember |
|---|---|
| **Depth and training** | Stacked nonlinear layers learn successive representations. One update uses one batch, while an epoch visits the training set once. Batch GD uses all training examples per update, SGD uses one, and mini-batch GD uses a subset. |
| **Optimizers** | Momentum smooths updates. Nesterov evaluates the gradient after a look-ahead step. AdaGrad accumulates squared gradients. RMSProp uses a moving average of squared gradients. Adam uses moving averages of gradients and squared gradients. |
| **Generalization** | L1 adds absolute weights and can give exact zeros. L2 adds squared weights. Dropout randomly masks activations during training, early stopping restores the best validation checkpoint, and augmentation adds label-preserving examples. |
| **Gradient flow** | Repeated small derivatives cause vanishing gradients. Repeated large ones can cause explosion. Initialization, ReLU, and residual connections help training. Batch normalization controls activation scale. Clipping limits exploding gradients. |

**CNN** · Image → convolution → ReLU → pooling → classifier. Convolution slides a shared filter and sums elementwise products. ReLU zeros negative responses. Max pooling keeps the largest value in each window, and average pooling takes its mean. Flatten row by row when passing a feature map to a dense layer. For each spatial axis, output size is $\lfloor(N+2P-K)/S\rfloor+1$ for input size $N$, padding $P$, kernel size $K$, and stride $S$. With bias, parameters are $(K_hK_wC_{\mathrm{in}}+1)C_{\mathrm{out}}$.

**CNN designs.** LeNet classifies digits. AlexNet uses ReLU and dropout. VGG stacks small filters. Inception uses parallel scales. ResNet adds a shortcut, $x+F(x)$.

**RNN** · Update $h_t=g(W_xx_t+W_hh_{t-1}+b)$ so the same input can give different outputs in different contexts. Train by backpropagation through time. LSTM and GRU use gates to regulate retained information. A recursive network instead combines child representations along a tree.

## 7. Classification and Clustering

| Method | What to know or calculate |
|---|---|
| **Linear, logistic, softmax** | Linear regression predicts a number from $w^Tx+b$. Logistic regression applies sigmoid to estimate a binary probability. Softmax normalizes exponentiated scores across classes. For logistic regression, the per-example log-loss gradients are $(p-y)x$ for weights and $p-y$ for bias. |
| **Fisher and Gaussian LDA** | Compute class means, sum centered outer products within classes to obtain $S_W$, then use $w\propto S_W^{-1}(\mu_2-\mu_1)$. Project with $w^Tx$ and use the midpoint of projected means under equal priors and projected variances. Gaussian LDA assumes shared covariance. |
| **SVM** | Score $f(x)=w^Tx+b$. Boundary at $0$, margins at $\pm1$, full width $2/\lVert w\rVert$. Hard margin minimizes $\tfrac12\lVert w\rVert^2$ with $y_if(x_i)\ge1$. Soft margin adds $C$ times hinge losses, $\max(0,1-y_if(x_i))$. Kernels use feature-space dot products. |
| **KNN** | Scale features when needed. Find the $K$ closest labeled records and vote. Resolve ties by the stated rule. |
| **K-means** | Assign to the nearest centroid, update each centroid to its cluster mean, and repeat. WCSS is the sum of squared distances to assigned centers. Show seeds, assignments, and updated means at each pass. |
| **Hierarchical clustering** | Start with one cluster per point. Merge the closest pair and recompute distances. Single linkage uses the minimum pair distance, complete uses the maximum, and average uses the mean. Merge distances give dendrogram heights. |
| **Decision trees** | ID3 chooses the split with highest information gain, parent entropy minus the weighted child entropies. Repeat within children. To classify a query, follow its tests to a leaf. |

**SVM solution outline.** Introduce multipliers $\alpha_i\ge0$, solve the dual with $\sum_i\alpha_i y_i=0$, recover $w=\sum_i\alpha_i y_ix_i$ in the linear case, and use a margin support vector to find $b$. KKT checks feasibility, stationarity, and complementary slackness.

## 8. Reinforcement Learning

An **MDP** specifies states, actions, transition and reward distributions, and a discount $\gamma$. A policy chooses actions. The return is $G_t=r_{t+1}+\gamma r_{t+2}+\gamma^2r_{t+3}+\cdots$. $V(s)$ values a state and $Q(s,a)$ values a state–action pair. A terminal state has zero continuation value.

| Method | Main idea or target |
|---|---|
| **Bandit and contextual bandit** | Choose an arm for immediate reward. A contextual bandit also sees features before choosing. Explore to learn, exploit to use the best current estimate. Expected regret sums the gap from the best arm. |
| **Bellman backup** | Expected immediate reward plus discounted next-state value. Under a fixed policy, average over its actions. For optimal values, maximize over actions. |
| **Policy vs. value iteration** | Policy iteration alternates evaluation and greedy improvement. Value iteration repeatedly applies the optimal backup, then reads off the greedy policy. Both use a known model. |
| **Monte Carlo** | Use the complete observed return $G_t$. First-visit counts the first occurrence of a state per episode, while every-visit counts all occurrences. |
| **TD(0)** | Update toward $r+\gamma V(s')$. Can learn before an episode ends. |
| **SARSA** | Update $Q(s,a)$ toward $r+\gamma Q(s',a')$, where $a'$ is the action actually taken. On-policy. |
| **Q-learning** | Update $Q(s,a)$ toward $r+\gamma\max_{a'}Q(s',a')$. Off-policy. |
| **Off-policy MC** | Weight returns by the product of target-policy / behavior-policy action probabilities. Ordinary averaging divides by sample count, while weighted averaging divides by total weight. The behavior policy must cover target actions. |
| **REINFORCE** | Adjust a policy directly using $\Delta\theta=\alpha G_t\nabla_\theta\log\pi_\theta(a_t\mid s_t)$, optionally replacing $G_t$ with return minus a baseline. |
| **UCT** | Select a child by mean return plus an exploration bonus $c\sqrt{\ln N/n}$ for parent visits $N$ and child visits $n$. Expand, simulate, and back up the return. |

**One update rule.** TD methods use **old estimate + learning rate × (target − old estimate)**. Set the continuation term to zero on a terminal transition.
