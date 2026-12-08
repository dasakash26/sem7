# Chapter 4, Part 2. Graphical Models

[Contents](../../readme.md)

[[#4.3 Hidden Markov models|HMM]] · [[#4.4 Markov networks, belief propagation, and entropy|Markov networks]] · [[#4.5 Linear-chain CRFs|CRF]] · [[#Exercises]]

A graphical model uses edges to show local dependencies that determine a joint or conditional distribution.

| Model            | Main question                                                    |
| ---------------- | ---------------------------------------------------------------- |
| Bayesian network | How do directed conditional relationships generate data?         |
| HMM              | Which hidden sequence could have generated these observations?   |
| Markov network   | Which neighboring assignments are compatible?                    |
| CRF              | Which output labels best fit the observed input and one another? |

## 4.3 Hidden Markov models

![Lecture figure: hidden states and their emitted observations](assets/hmm-lecture-p009.png)

The upper nodes are hidden states ($y_t$ in the notes, $z_t$ in the figure). Horizontal arrows are transitions. Downward arrows are emissions to observed nodes.

Suppose daily weather is hidden but umbrella use is observed. Rain affects umbrella use, yet an umbrella is not a perfect weather report. An **HMM** combines uncertainty about the current state with the tendency of states to persist or change.

- **Initial probabilities:** how the hidden sequence starts.
- **Transitions:** how one hidden state leads to the next.
- **Emissions:** how a hidden state generates an observation.

An HMM has hidden states $y_t$, observations $x_t$, initial state probabilities $\pi$, transitions $A$, and emissions $B$. The next state depends on the current state, and the observation at time $t$ depends on $y_t$. Thus

$$
P(x,y)=\pi_{y_1}B_{y_1}(x_1)\prod_{t=2}^n A_{y_{t-1}y_t}B_{y_t}(x_t).
$$

| Question | Method | What it computes |
| --- | --- | --- |
| How likely is the observation sequence? | Forward | Sum of joint probabilities over state paths |
| How likely is a particular state at a position? | Forward–backward | State or edge posterior marginal |
| Which complete state path is best? | Viterbi | Maximize over paths, then trace predecessors |
| How do we estimate parameters from unlabeled observations? | Baum–Welch | Use expected counts, then renormalize the probability parameters |

### Forward and backward reasoning

**Forward:** $\alpha_t(j)$ sums the joint probabilities of every prefix path ending at state $j$. Each incoming path must transition to $j$ and emit the current observation:

$$
\alpha_1(j)=\pi_jB_j(x_1),\qquad
\alpha_t(j)=B_j(x_t)\sum_i\alpha_{t-1}(i)A_{ij}.
$$

For each destination $j$, weight the previous forward values by their transition probabilities to $j$, sum them, then multiply by the emission probability. Reuse this column at the next step to avoid enumerating paths.

Sum the final forward values to obtain $P(x)$. These prefix quantities are not yet posterior state probabilities.

**Backward:** $\beta_t(i)$ gives the probability of the remaining observations given state $i$:

$$
\beta_n(i)=1,\qquad
\beta_t(i)=\sum_jA_{ij}B_j(x_{t+1})\beta_{t+1}(j).
$$

Combining both directions gives $P(y_t=i\mid x)=\alpha_t(i)\beta_t(i)/P(x)$.

**Viterbi:** replace the sum over predecessor paths with a maximum:

$$
v_1(j)=\pi_jB_j(x_1),\qquad
v_t(j)=B_j(x_t)\max_i[v_{t-1}(i)A_{ij}].
$$

Store the best predecessor and trace backward from the largest final score. This finds one best complete path, whereas forward–backward gives marginal probabilities. Dense transitions cost $O(nK^2)$ for $K$ states.

**Worked example. Inferring sleep from sound**

> **Question** #ct1-2026-set-a #revision-01 #adapted #class-like
>
> A baby monitor records sound. Define an HMM and explain why the sleep state is hidden. Then find the probability of hearing Quiet twice and the most likely sleep-state path.
>
> In state order Asleep (1), Awake (2), the initial probabilities are $(0.6,0.4)$, the transition rows are $(0.7,0.3)$ and $(0.4,0.6)$, and the probabilities of emitting Quiet ($a$) are $(0.5,0.2)$.

**Solution**

An HMM is a Markov chain of unobserved states that produce observations. Here, the sleep state determines the probabilities of the next sleep state (**transition**) and the current sound (**emission**). The monitor hears sound, and either sleep state can produce Quiet.

**First Quiet.** Multiply the initial probability by the chance of Quiet in that state. This gives $0.6\times0.5=0.30$ for Asleep and $0.4\times0.2=0.08$ for Awake.

**Second Quiet.** For each path, multiply its first-step value by the transition probability and the chance of Quiet in the destination state.

| Hidden path | Probability of that path and both Quiet sounds |
| --- | --- |
| Asleep → Asleep | $0.30\times0.7\times0.5=0.105$ |
| Awake → Asleep | $0.08\times0.4\times0.5=0.016$ |
| Asleep → Awake | $0.30\times0.3\times0.2=0.018$ |
| Awake → Awake | $0.08\times0.6\times0.2=0.0096$ |

**Result**

- **Forward sums.** Add the paths ending Asleep ($0.105+0.016=0.121$) and those ending Awake ($0.018+0.0096=0.0276$). Together they give $P(aa)=0.1486$.
- **Viterbi takes the maximum.** The largest entry is $0.105$, so the most likely path is **Asleep → Asleep**. Given two Quiet sounds, its probability is $0.105/0.1486\approx70.66\%$.

![HMM state and observation arrows with a four-edge trellis. Forward sums end at 0.121 and 0.0276. The best path is state 1 to state 1.](../../Figures/hmm-trellis.svg)

The highlighted edge is Viterbi’s best path. Each forward total adds both edges entering its final state.

### Markov chains and tagging

In this observed-state model, the states can be read directly and the transition matrix is $A$. If $\mu_t$ is a row vector of state probabilities, $\mu_{t+1}=\mu_t A$. A stationary distribution $\mu$ satisfies $\mu=\mu A$ and $\sum_i\mu_i=1$. A finite irreducible, aperiodic chain converges to its unique stationary distribution. Estimate transition rows by dividing each outgoing transition count by the total count out of that state.

### Worked weather prediction with a Markov chain

> **Question** #ct1-2026-set-b
>
> Use a Markov chain to predict day 11 from the ten weather states below. Estimate the transition probabilities and explain the effect of treating weather states as directly observable. S means Sunny, R means Rainy and C means Cloudy.
>
> **Given sequence**
>
> ~~~text
> S -> S -> S -> R -> R -> C -> C -> S -> S -> S
> ~~~

**Solution**

1. **Count adjacent transitions.** Ten days give nine transitions. Day 10 has no observed successor, so it contributes to the current state but not to the transition counts.
2. **Normalize each row.** Divide each count by the total transitions out of that state.

| From state | To S | To R | To C | Total departures | Transition probabilities (S, R, C) |
| --- | ---: | ---: | ---: | ---: | --- |
| S | 4 | 1 | 0 | 5 | $(4/5,1/5,0)$ |
| R | 0 | 1 | 1 | 2 | $(0,1/2,1/2)$ |
| C | 1 | 0 | 1 | 2 | $(1/2,0,1/2)$ |

3. **Predict from the last observed state.** Day 10 is Sunny. Use the S row, so day 11 is predicted **Sunny**, with estimated probabilities $0.8$ Sunny, $0.2$ Rainy, and $0$ Cloudy. A zero count in this short record does not establish that a transition is impossible.

**Result:** day 11 is predicted Sunny, with probabilities $(0.8,0.2,0)$.

Direct weather readings give observable transition counts. If a report is a noisy clue, use an HMM to model the true weather and the report it emits.

In an HMM part-of-speech tagger, words are observed and tags are hidden. A bigram tagger uses one previous tag. A trigram tagger can use a pair of previous tags as its state. Add start and end transitions when the model includes them. Sparse transition and emission counts often need smoothing or an unknown-word rule.

### Backward probabilities, decoding, and learning

In the same example, $\beta_1(1)=0.7(0.5)+0.3(0.2)=0.41$. Therefore $P(y_1=1\mid aa)=0.30(0.41)/0.1486\approx0.828$. This is a probability for one position. The Viterbi probability $0.105$ above is the joint probability of the best path and the observations.

For labeled sequences, estimate transitions and emissions by normalizing observed counts. With hidden labels, Baum–Welch uses forward–backward to estimate the counts, then normalizes them to update $\pi$, $A$, and $B$. This is the HMM form of EM. For long sequences, rescale messages or work in log space to avoid underflow. The forward calculation uses log-sum-exp, while Viterbi takes a maximum.

For the transition from $i$ at $t$ to $j$ at $t+1$, the expected count at that edge is

$$
\xi_t(i,j)=\frac{\alpha_t(i)A_{ij}B_j(x_{t+1})\beta_{t+1}(j)}{P(x)}.
$$

Sum this over positions and training sequences, then normalize over destinations $j$ to update the transition row. For emissions, sum state marginals where the matching symbol was observed and normalize over symbols.

## 4.4 Markov networks, belief propagation, and entropy

**Why undirected edges?** Sometimes compatibility is easier to express than a direction of generation: neighboring image pixels often share a label, for example. A **potential** assigns a positive compatibility weight to a local assignment. It need not be a normalized probability; the partition function normalizes the product over the whole graph.

A Markov network is an undirected graph. Its joint distribution can be written as $P(x)=Z^{-1}\prod_c\psi_c(x_c)$ using positive clique potentials. The neighbors of a node separate it from the rest of the graph. The partition function $Z$ sums the unnormalized weights over all configurations.

**Belief propagation** passes local summaries along edges instead of repeatedly enumerating the entire joint distribution.

1. **Combine:** multiply the local factor by incoming messages from other neighbors.
2. **Eliminate:** sum over the sender's possible values.
3. **Pass:** send the resulting function of the receiver's value.
4. **Normalize:** combine messages at a node to obtain its probability distribution.

For node potential $\phi_i$ and pair potential $\psi_{ij}$,

$$
m_{i\to j}(x_j)=\sum_{x_i}\phi_i(x_i)\psi_{ij}(x_i,x_j)
\prod_{k\in N(i)\setminus\{j\}}m_{k\to i}(x_i).
$$

On trees, this computes exact marginals; a chain uses one pass in each direction. On graphs with loops, iterated messages are approximate and need not converge. Replacing sums by maxima gives max-product; traceback recovers the best chain assignment.

### Entropy and predictive uncertainty

Entropy is high when several outcomes remain plausible and zero when one outcome is certain. Cross-entropy evaluates the probabilities a model assigns to outcomes; a confident wrong prediction incurs a large cost.

Entropy is $H(p)=-\sum_xp(x)\log p(x)$. A fair binary variable has one bit of entropy with base-2 logs, or $\ln 2$ nats with natural logs. Use the same base throughout an entropy, cross-entropy, or KL calculation. Cross-entropy $H(p,q)=-\sum_xp(x)\log q(x)$ measures the cost of predicting with $q$ when outcomes follow $p$. The identity $H(p,q)=H(p)+D_{\mathrm{KL}}(p\Vert q)$ explains why cross-entropy minimization fits the predictive distribution.

## 4.5 Linear-chain CRFs

A **conditional random field (CRF)** assigns probabilities to possible labels for a given input. A **linear-chain CRF** links neighboring output labels so it can judge a sequence as a whole. For example, the word “New” looks ordinary on its own, but in “New York” it belongs to a location name.

### How a CRF scores a sentence

![CRF: the observed input informs each label, and adjacent labels are linked](assets/crf-label-chain.svg)

*Dashed lines show where the input informs a label. Solid links score neighboring label pairs.*

- A **token score** measures how well a label fits a position. A feature could add points when a capitalized word is labeled Location. Features can also look at other words in the sentence.
- A **transition score** measures how well two consecutive labels fit together. In **BIO tagging**, **B-LOC** starts a location, **I-LOC** continues it, and **O** is outside an entity. A transition from B-LOC to I-LOC can score higher than one from O to I-LOC.

**Question** #chapter-practice

> Label “New York” using L (Location) and O (Other, outside a named entity). The token scores for New are L: 0, O: 1, and for York they are L: 2, O: 0. The L→L transition adds 2. All other transitions and start/end scores are zero. Which labeling wins?

**Solution**

| Labels for New, York | New score + transition + York score |
| --- | ---: |
| O, O | $1+0+0=1$ |
| O, L | $1+0+2=3$ |
| L, O | $0+0+0=0$ |
| L, L | $0+2+2=4$ |

**Result.** **L, L** wins. Scoring each word alone picks O, L. The bonus for L→L makes the two-word location score higher as a sequence.

### From scores to probabilities

Let $x$ be the input sentence and $y=(y_1,\ldots,y_n)$ a proposed labeling. Let $E_t(b)$ be the token score for putting label $b$ at position $t$, and $T(a,b)$ the score for following label $a$ with $b$. With zero start/end scores, the total $S(x,y)$ adds the token and transition scores. Exponentiating gives a positive weight. Dividing by $Z(x)$, the sum of the weights for **all** labelings $y'$ of the same sentence, makes the probabilities sum to 1.

$$
\begin{aligned}
S(x,y)&=\sum_t E_t(y_t)+\sum_{t\ge2}T(y_{t-1},y_t),\\
P(y\mid x)&=\frac{e^{S(x,y)}}{Z(x)},\\
Z(x)&=\sum_{y'}e^{S(x,y')}.
\end{aligned}
$$

In “New York”, $P(LL\mid x)=e^4/(e^1+e^3+e^0+e^4)\approx0.696$. Every labeling shares the same denominator, so the highest score also gives the highest probability.

### Prediction and training

- **Predict with Viterbi.** Keep the best partial labeling for each possible last label. Paths ending in the same label get the same score for any given continuation, so keeping the better prefix is enough. Trace back from the best final label.
- **Compute probabilities with the forward algorithm.** Every labeling contributes to $Z(x)$. Add their weights using the chain’s left-to-right structure. Forward–backward also gives the probability of a label or adjacent pair at a particular position.
- **Learn from labeled sentences.** Feature weights determine the scores. Raise a weight if its feature occurs more often in the correct labels than the model expects across its possible labelings. Lower the weight if the model expects the feature too often.

|                        | HMM                                          | Linear-chain CRF                                    |
| ---------------------- | -------------------------------------------- | --------------------------------------------------- |
| What it models         | Joint probability of states and observations | Probability of labels given the observed input      |
| Local terms            | Transition and emission probabilities        | Weighted input and label-transition features        |
| Where the input enters | Each emission depends on its hidden state    | A feature can inspect context in the input sequence |

Both HMMs and linear-chain CRFs can decode with Viterbi. Dense chain inference costs $O(nK^2)$ for $n$ positions and $K$ labels. Applications include entity recognition, part-of-speech tagging, and image segmentation with a grid of labels.

### Worked decoding. “Riya lives in Kolkata”

> **Question** #lecture-12
>
> For “Riya lives in Kolkata”, use P (Person), O (Other, outside a named entity), L (Location), and zero start/end scores. The token scores are below. Transition rows and columns are in P, O, L order, with rows $(-0.5,1.5,-0.5)$, $(-0.5,0.7,1.2)$ and $(-0.5,0.3,-0.5)$. Find the best full labeling and its score.
>
> | Token   | Given token scores (P, O, L) |
> | ------- | ---------------------------- |
> | Riya    | $(2.5,0.2,-0.5)$             |
> | lives   | $(-0.5,1.0,-0.5)$            |
> | in      | $(-0.6,0.8,-0.5)$            |
> | Kolkata | $(-1.0,0.1,2.8)$             |

**Solution**

Start with the token scores for “Riya”. To fill the O cell for “lives”, try extending each previous label. Read transition rows as **previous label** and columns as **current label**. The incoming scores are $2.5+1.5=4.0$ from P, $0.2+0.7=0.9$ from O, and $-0.5+0.3=-0.2$ from L. Keep P and add the token score $1.0$ to get $5.0$. Repeat for each cell.

| Token | End in P | End in O | End in L |
|---|---:|---:|---:|
| Riya | 2.5 | 0.2 | −0.5 |
| lives | 1.5 ← P | 5.0 ← P | 1.5 ← P |
| in | 3.9 ← O | 6.5 ← O | 5.7 ← O |
| Kolkata | 5.0 ← O | 7.3 ← O | 10.5 ← O |

The best prefix score ending in $b$ at position $t$ is $V_t(b)=E_t(b)+\max_a[V_{t-1}(a)+T(a,b)]$. The arrow records the best previous label $a$. For example, O gives the best route into L at “in”, scoring $5.0+1.2-0.5=5.7$. O also gives the best route into L at “Kolkata”, scoring $6.5+1.2+2.8=10.5$.

**Result:** the best labeling is **P, O, O, L**, with score **10.5**.

**Traceback starts at the best final label.** Each arrow follows a stored predecessor.

```text
Riya(P) <- lives(O) <- in(O) <- Kolkata(L)
  2.5        5.0       6.5        10.5
             Best prefix scores along the chosen path
```

### Worked training step. From scores to expected counts

> **Question** #lecture-13 #lecture-14 #adapted #class-like
>
> For “Sohan Kolkata”, use token scores $(2,0)$ and $(0,2)$ in P, L order. Start/end scores are zero; only $T(P,L)=1$ is nonzero. If the gold path is PL, calculate $Z$, the second-token L marginal, the expected P→L count and its weight update at learning rate 0.1.

**Solution**

Enumerate the four paths:

| Path | PP | PL | LP | LL |
| --- | ---: | ---: | ---: | ---: |
| Score | 2 | 5 | 0 | 2 |
| Unnormalized weight | $e^2$ | $e^5$ | $1$ | $e^2$ |

For example, PL has score $2+1+2=5$: add the first token score, the P→L transition score, and the second token score.

1. **Normalize.** $Z=2e^2+e^5+1\approx164.19$, so $P(PL\mid x)\approx0.904$.
2. **Compute the node marginal.** The “Kolkata tagged L” feature fires for PL and LL. Its expected count is $(e^5+e^2)/Z\approx0.949$.
3. **Compute the edge marginal.** P→L occurs only in PL. Its expected count is $e^5/Z\approx0.904$. If the gold path is PL, observed minus expected is $1-0.904\approx0.096$. A learning rate of $0.1$ increases this transition weight by about $0.0096$.

**Result:** $Z\approx164.19$, second-token L marginal $\approx0.949$, and P→L update $\approx+0.0096$.

**Why observed minus expected?** The observed count rewards a feature used in the correct labeling. The expected count subtracts how often the current model already uses it across plausible labelings. Their difference raises support for features the gold path needs more often than the model predicts.

Training updates the feature weights behind the scores. On longer chains, use $\psi_t(a,b)=e^{T(a,b)+E_t(b)}$ to sum prefix and suffix weights with forward and backward passes.

$$
\begin{aligned}
\alpha_1(b)&=e^{E_1(b)}, & \alpha_t(b)&=\sum_a\alpha_{t-1}(a)\psi_t(a,b),\\
\beta_n(b)&=1, & \beta_{t-1}(a)&=\sum_b\psi_t(a,b)\beta_t(b),\\
Z(x)&=\sum_b\alpha_n(b).
\end{aligned}
$$

In the two-token example, $\alpha_2(P)=e^2+1$ and $\alpha_2(L)=e^5+e^2$. To find expected feature counts, sum node marginals $\alpha_t(b)\beta_t(b)/Z$ where a token feature fires, or edge marginals $\alpha_{t-1}(a)\psi_t(a,b)\beta_t(b)/Z$ where a transition feature fires. For an L2-regularized log-likelihood, the ascent gradient is observed minus expected minus $\lambda w$.

**Count the edges before updating.** Each three-label gold sequence has two transitions. The sequences POL, POL, LOO, LOO therefore contribute eight transitions. A feature for P→O fires twice, once in each POL. Compare that observed count with the sum of its expected counts across the four sentences.

### Extensions beyond a linear chain

| Model or inference choice | Consequence |
| --- | --- |
| Maximum entropy Markov model (MEMM) | Normalizes each next-label distribution locally. This can produce label bias because states with few possible exits redistribute all their probability among those exits. |
| Linear-chain CRF | Normalizes over whole label paths. Forward–backward and Viterbi use the chain to compute exact marginals and decoding. |
| Skip-chain CRF | Adds edges between related nonadjacent positions, such as repeated capitalized names. Loops can make exact inference expensive, so loopy belief propagation is one approximation. |
| Pseudolikelihood | Fits local conditional distributions of labels given neighbors. It avoids computing the full partition function during fitting. |

Adding long-range edges changes the inference problem: chain recurrences no longer suffice when loops appear.

## Exercises

- **4B.** An HMM starts in state 1 with probability $0.6$ and state 2 with probability $0.4$. The emission probabilities for symbol $a$ are $0.5$ and $0.2$. Find $P(a)$ and explain what forward and Viterbi each compute. #chapter-practice
- **4C.** Four CRF paths PP, PL, LP, LL have scores $0,1,0,0$. Compute $Z$, the probability of PL, and the expected count for the second label being L. #chapter-practice
- **4F.** Explain the four steps of belief propagation on a tree. What is the entropy of a fair binary variable in bits? #chapter-practice
- **4G.** A CRF has paths PP, PL, LP, LL with scores $2,5,0,2$. The gold path is PL. Calculate the P→L weight update at learning rate $0.1$. #chapter-practice

## Answers

| Exercise | Answer |
| --- | --- |
| 4B | $P(a)=0.30+0.08=0.38$. Forward sums all path probabilities. Viterbi retains the best path and its predecessors. |
| 4C | $Z=e+3\approx5.7183$, $P(PL\mid x)\approx0.4754$, and $P(y_2=L\mid x)=P(PL\mid x)+P(LL\mid x)\approx0.6502$. |
| 4F | Multiply incoming messages and the local factor, sum out the sender, pass the result, and normalize the recipient’s belief. A fair binary variable has entropy 1 bit. |
| 4G | $Z\approx164.1913$, expected transition count $\approx0.90390$; update $\approx+0.00961$. |

---

[← Feedforward Networks](../Feedforward%20Networks/Feedforward%20Networks.md) · [Contents](../../readme.md) · [Chapter 5 →](../../05%20-%20Probabilistic%20Networks/Probabilistic%20Networks.md)
