# Machine Learning Practice

Try the questions before opening the answer checks. Use the [chapter contents](readme.md) to review anything you miss.

## A · ML basics and Bayes

1. Explain the ML pipeline from raw data to final evaluation. Give one example of leakage and how to prevent it.
2. Derive the MAP decision from Bayes’ rule and explain when it agrees with maximum likelihood.
3. For two equally likely classes, vocab size 2, and word counts $(3,1)$ and $(1,3)$ for “offer” and “meeting”, use Laplace smoothing to classify “offer offer meeting”.
4. A fixed classifier gets 90 of 100 independent representative test cases right. Find its estimated standard error and approximate 95% accuracy interval.
5. For $P(A)=0.3$, $P(B\mid A)=0.8$ and $P(B\mid A^c)=0.1$, calculate $P(B)$ and $P(A\mid B)$.

## B · ANN and backpropagation

1. Give perceptron parameters for AND and OR. Explain why XOR needs a nonlinear network.
2. For $x=1$, two scalar weights initially 1, zero biases, sigmoid hidden and output activations, target 1 and BCE, compute the forward pass, both weight gradients, and both updated weights at $\eta=0.1$.
3. Explain how momentum and early stopping affect training. State which split selects the checkpoint.
4. A perceptron starts at $w=(0,0),b=-0.5$. Update for $x=(1,0),y=1$ at $\eta=0.2$. Does one update already correct that example?
5. Three training losses are 0.1, 0.4 and 0.9. Find empirical risk and explain why it can differ from population risk.

## C · HMM

1. Draw a two-state HMM and define $\pi,A,B$. State the two conditional independence assumptions.
2. With $\pi=(0.6,0.4)$, transition rows $(0.7,0.3),(0.4,0.6)$ and emission probabilities for symbol $a$ of $(0.5,0.2)$, compute $P(a,a)$ by the forward algorithm.
3. Explain what Viterbi, forward–backward, and Baum–Welch each return or estimate.
4. For the two-state example, compute $P(y_1=1\mid a,a)$ using a backward value.

## D · CRF

1. Write the linear-chain CRF score, probability, and partition function. Give one token feature and one transition feature.
2. For the sequences PP, PL, LP, LL with total scores $0,1,0,0$, compute $Z$, the best sequence, its probability, and the marginal probability that the second label is L.
3. If PL is the gold sequence, calculate the unregularized gradient for the P→L transition weight. Explain how to obtain the expected count for longer sequences.
4. For paths PP, PL, LP and LL with scores 2, 5, 0 and 2, calculate the partition function and the P→L weight update for gold path PL at learning rate 0.1.
5. In a binary pairwise graph, let $\phi_A=(1,1)$, $\phi_B=(2,1)$ and $\psi_{AB}=\begin{bmatrix}3&1\\1&3\end{bmatrix}$. Find the A→B message and B marginal.

## E · Hopfield, RBM, and autoencoders

1. Store $(1,-1,1)$ with unscaled Hebbian weights. Starting from $(1,1,1)$, update neuron 2 and calculate the energy change.
2. Compare Hopfield recall, an RBM Gibbs step, and an autoencoder training step. Name what gets updated in each.
3. For binary BM weights $w_{12}=2,w_{13}=-1,w_{23}=-1$, zero biases and $T=1$, enumerate the partition function and calculate $P(110)$.
4. Reconstruct the chapter autoencoder example, then compute its MSE and one decoder-weight gradient.

## F · Training, CNNs, and RNNs

1. Given 130 examples and batch size 32, find the updates per epoch when the partial batch is kept. Training loss falls for five epochs and validation loss is $(0.7,0.6,0.5,0.52,0.57)$. Which checkpoint would you restore?
2. For a $28\times28\times1$ input, eight $3\times3$ filters, stride 1, no padding, and one bias per filter, find the output shape and parameter count. Explain how changing the previous hidden state affects an RNN with the same current input.
3. For $(1,2),(2,4),(3,6)$, $\hat y=wx$, $w_0=0$ and $\eta=0.1$, calculate one epoch of BGD, SGD and mini-batch GD with batch sizes 2 then 1. Use mean half-squared losses.
4. For $h_t=\tanh(x_t+0.8h_{t-1})$, $h_0=0$ and output $\sigma(2h_t)$, compare “good” alone ($x=0.3$) with “not good” ($x=-1$ then 0.3).

## G · Logistic regression, LDA, and SVM

1. For $z=\ln 3$, compute the logistic probability and log loss when $y=0$.
2. State Fisher’s criterion and explain what happens to a threshold when you rescale its projection direction by a positive constant.
3. For $f(x)=3x_1+4x_2-2$ in canonical SVM scaling, give the unit normal, both margin equations, and the total width.
4. Class A points are $(0,0),(0,2),(2,0)$ and B points are $(5,5),(6,5),(5,6)$. Predict $(1,1)$ with KNN, K=3. Run K-means on the same unlabeled data from centers $(0,0),(5,5)$ and calculate final WCSS.
5. Ten records have 7 Yes and 3 No labels. Split A creates groups $(4Y,0N),(3Y,3N)$; split B creates $(5Y,0N),(2Y,3N)$. Compare information gains.
6. Derive the mapped XOR SVM parameters and verify KKT.

## H · Reinforcement learning

1. Contrast a contextual bandit and an MDP. Give an example where the choice affects future states.
2. Update $Q(s,a)=1$ after reward 2 with $\gamma=0.9$, $\max_{a'}Q(s',a')=3$, and $\alpha=0.25$. Explain how the target would change if the next state were terminal.
3. For rewards 1 then 4 with termination, $\gamma=0.9$, $V(s)=2$, $V(s')=3$ and $\alpha=0.5$, compare the first-state MC and TD(0) updates.
4. For returns $(4,2)$ and importance weights $(2,1)$, compute ordinary and weighted importance-sampling estimates.
5. A sigmoid policy has $\theta=0$ and chooses action 1 at step 0. Its return is 4. Perform one REINFORCE contribution at learning rate 0.1.
6. Two UCT children have equal mean return. One has four visits and the other sixteen. Compare their exploration bonuses for the same parent count and constant.

## Answers

### A ML basics and Bayes

1. Define target and metric, split data, fit preprocessing and model on training data, select with validation and evaluate on the test set. Fitting transforms before the split can leak information.
2. With uniform priors, MAP and ML have the same maximizers.
3. Scores are $0.5(4/6)^2(2/6)=0.0741$ and $0.5(2/6)^2(4/6)=0.0370$; choose class 1.
4. Standard error 0.03; approximate interval $[0.8412,0.9588]$.
5. $P(B)=0.31$ and $P(A\mid B)=0.24/0.31\approx0.7742$.

### B ANN and backpropagation

1. AND: weights $(1,1)$ and bias $-1.5$. OR: weights $(1,1)$ and bias $-0.5$. XOR uses OR/NAND hidden outputs followed by AND.
2. Hidden output 0.7311; prediction 0.6750; weight gradients approximately $-0.2376,-0.0639$; updated output/hidden weights $1.0238,1.0064$.
3. Momentum accumulates an update direction; early stopping selects the best validation checkpoint.
4. New weights $(0.2,0)$, bias $-0.3$ and score $-0.1$: still class 0, so not yet corrected.
5. Empirical risk $1.4/3\approx0.4667$. It averages observed losses rather than the whole target distribution.

### C HMM

1. Hidden states form the transition chain and each emits an observation. The next state depends only on the current state; an observation depends only on its current hidden state.
2. $\alpha_1=(0.3,0.08)$, $\alpha_2=(0.121,0.0276)$ and $P(a,a)=0.1486$.
3. Viterbi returns the best full path; forward–backward gives marginals; Baum–Welch estimates parameters with expected counts.
4. $\beta_1(1)=0.41$, so $P(y_1=1\mid a,a)=0.123/0.1486\approx0.8277$.

### D CRF and messages

1. Add token/transition feature scores, exponentiate and normalize over paths. Capitalization with a person label is a token feature; P→L is a transition feature.
2. $Z=e+3\approx5.7183$. Best path PL has probability 0.4754; second-label L marginal is $(e+1)/(e+3)\approx0.6502$.
3. Gradient $1-e/(e+3)\approx0.5246$. Longer-chain expected transition counts sum edge marginals.
4. $Z=2e^2+e^5+1\approx164.1913$; expected P→L count 0.9039 and update $+0.00961$.
5. A→B message $(4,4)$; unnormalized B belief $(8,4)$ and marginal $(2/3,1/3)$.

### E Probabilistic networks

1. Neuron 2 has field $-2$ and flips to $-1$; energy change $-4$.
2. Recall changes Hopfield states; Gibbs sampling changes sampled states; autoencoder training changes parameters using reconstruction gradients.
3. $Z=5+2e^{-1}+e^2\approx13.1248$ and $P(110)\approx0.5630$.
4. Code $(0.7311,0.6457)$, reconstruction approximately $(0.6930,0.6047,0.6675,0.6289)$, MSE 0.24149; decoder gradient $\partial L/\partial W_{d,11}\approx-0.02388$.

### F Deep networks

1. Five updates; restore epoch 3.
2. Output $26\times26\times8$; 80 parameters. The recurrent term $W_hh_{t-1}$ allows identical current inputs to produce different states.
3. Final weights: BGD 0.93333, SGD 1.892, mini-batch 1.85.
4. Final positive probabilities approximately 0.6417 and 0.3544.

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

[Worked CRF calculations](04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/Graphical%20Models.md#45-linear-chain-crfs)
