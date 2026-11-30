# Chapter 4, Part 2. Graphical Models

[Contents](../../readme.md)

[HMM](#43-hidden-markov-models) · [Markov networks](#44-markov-networks-belief-propagation-and-entropy) · [CRF](#45-linear-chain-crfs) · [Exercises](#exercises)

A graphical model represents dependencies between variables. Its edges tell us which local relationships combine into a joint or conditional distribution.

| Model | Main question |
| --- | --- |
| Bayesian network | How do directed conditional relationships generate data? |
| HMM | Which hidden sequence could have generated these observations? |
| Markov network | Which neighboring assignments are compatible? |
| CRF | Which output labels best fit the observed input and one another? |

## At a glance

| Focus | Core idea | Check before solving |
|---|---|---|
| [**HMM**](#43-hidden-markov-models) | Hidden states generate the observed sequence. | Forward sums paths; Viterbi selects a best path. |
| [**Markov networks**](#44-markov-networks-belief-propagation-and-entropy) | Local factors combine into a normalized distribution. | A potential is not automatically a probability. |
| [**CRF**](#45-linear-chain-crfs) | Score label sequences conditional on the observed input. | Normalize across candidate label paths, not across input sequences. |

## 4.3 Hidden Markov models

![Lecture figure: hidden states and their emitted observations](assets/hmm-lecture-p009.png)

*Read the diagram:* The top z-chain contains hidden states; lower x-nodes are observations. Horizontal arrows are transitions and vertical arrows are emissions. [Source slide: PDF page 9](sources/01_HMM_Foundations.pdf#page=9).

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

**Evaluate one column:** for each destination state $j$, multiply every previous forward value by its transition probability to $j$, add those incoming contributions, then multiply by $j$'s emission probability. Reuse the resulting column at the next time step; this avoids enumerating exponentially many complete paths.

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

**Worked example HMM inference.**

> **Question**
>
> A two-state HMM has $\pi=(0.6,0.4)$, transition rows $(0.7,0.3)$ and $(0.4,0.6)$, and emission probabilities $B_1(a)=0.5$, $B_2(a)=0.2$. For observations aa, calculate the sequence probability and best hidden path.

**Solution**

Apply the forward recurrence:

- $\alpha_1=(0.30,0.08)$.
- $\alpha_2(1)=0.5(0.30\cdot0.7+0.08\cdot0.4)=0.121$.
- $\alpha_2(2)=0.2(0.30\cdot0.3+0.08\cdot0.6)=0.0276$.
**Result:** $P(aa)=0.1486$. Viterbi selects $1\to1$, with joint probability $0.105$.

![HMM state and observation arrows with a four-edge trellis. Forward sums end at 0.121 and 0.0276. The best path is state 1 to state 1.](../../Figures/hmm-trellis.svg)

The trellis shows both possible states at each time step. The highlighted edge belongs to the best path. Each final forward value includes **both** incoming paths.

### Markov chains and tagging

A Markov chain has observable states and transition matrix $A$. If $\mu_t$ is a row vector of state probabilities, $\mu_{t+1}=\mu_t A$. A stationary distribution $\mu$ satisfies $\mu=\mu A$ and $\sum_i\mu_i=1$. A finite irreducible, aperiodic chain converges to its unique stationary distribution. Estimate transition rows by dividing each outgoing transition count by the total count out of that state.

### Worked weather prediction with a Markov chain

> **Question**
>
> Ten observed weather states are listed below: S = Sunny, R = Rainy, C = Cloudy. Estimate their transition probabilities and predict day 11 from day 10.

**Given sequence**

~~~text
S -> S -> S -> R -> R -> C -> C -> S -> S -> S
~~~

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

This calculation assumes the reports directly reveal the weather. The transition counts are observable, so prediction only needs the current state and its transition row. If the reports are noisy clues about the true weather, treating those reports as exact states can distort the transition estimates. An HMM separates the true state from the observed report and models the uncertainty through emission probabilities.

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

**Worked message.**

> **Question**
>
> For binary A and B, let $\phi_A=(1,1)$, $\phi_B=(2,1)$ and $\psi_{AB}=\begin{bmatrix}3&1\\1&3\end{bmatrix}$. Calculate the A→B message and B marginal.

**Solution**

Equal states are favored by the compatibility table:

- **A to B:** sum each column to obtain $m_{A\to B}=(4,4)$.
- **B's unnormalized belief:** $(2,1)\odot(4,4)=(8,4)$.
- **Normalize:** divide $(8,4)$ by 12.

**Result:** $m_{A\to B}=(4,4)$ and $P(B)=(2/3,1/3)$.

### Entropy and predictive uncertainty

Entropy is high when several outcomes remain plausible and zero when one outcome is certain. Cross-entropy evaluates the probabilities a model assigns to outcomes; a confident wrong prediction incurs a large cost.

Entropy is $H(p)=-\sum_xp(x)\log p(x)$. A fair binary variable has one bit of entropy with base-2 logs, or $\ln 2$ nats with natural logs. Use the same base throughout an entropy, cross-entropy, or KL calculation. Cross-entropy $H(p,q)=-\sum_xp(x)\log q(x)$ measures the cost of predicting with $q$ when outcomes follow $p$. The identity $H(p,q)=H(p)+D_{\mathrm{KL}}(p\Vert q)$ explains why cross-entropy minimization fits the predictive distribution.

## 4.5 Linear-chain CRFs

![CRF: score a label path given the observed input](assets/crf-label-chain.svg)

*Read the diagram:* Solid links couple neighboring labels. Dashed links indicate features of the conditioned input; they are not generative emission arrows.

An independent word classifier may give locally plausible tags that form a poor sequence. A **conditional random field** combines clues from the input with preferences between neighboring labels. For “Riya lives in Kolkata”, capitalization supports person/location labels and neighboring tags help determine a coherent sequence.

```text
y1 -------- y2 -------- y3 -------- y4   output-label dependencies
|           |           |           |
Riya        lives       in         Kolkata
         observed sentence x
```

This drawing shows local attachments; CRF features may also inspect neighboring words or the full observed sentence.

A linear-chain CRF models $P(y\mid x)$ directly. A token feature can fire when the word is *Kolkata* and its tag is **B-LOC**. A transition feature can fire when **O** is followed by **B-LOC**. In BIO tagging, B begins an entity, I continues it, and O is outside an entity. Each feature has a learned weight, and the total score sums the weights of features that fire.

**Score versus probability.** Feature weights first produce an unrestricted sequence score. Exponentiating makes it positive; dividing by $Z(x)$ converts the weights of all candidate label paths into probabilities. Here $E_t$ is a token score, not a physical energy. Higher CRF scores mean higher probabilities.

With token scores $E_t(b)$ and adjacent-label scores $T(a,b)$, and zero start/end scores,

$$
\begin{aligned}
S(x,y)&=\sum_t E_t(y_t)+\sum_{t\ge2}T(y_{t-1},y_t),\\
P(y\mid x)&=\frac{e^{S(x,y)}}{Z(x)},\\
Z(x)&=\sum_{y'}e^{S(x,y')}.
\end{aligned}
$$

| Model | Distribution | Observation features |
| --- | --- | --- |
| HMM | Joint $P(x,y)$ | Emission probabilities model how each hidden state generates an observation. |
| Linear-chain CRF | Conditional $P(y\mid x)$ | Label scores can use overlapping clues such as capitalization, suffixes, and surrounding words. |

Both can decode with Viterbi. An HMM scores transitions and emissions with probabilities. A CRF uses feature scores and normalizes over label sequences for the given input. Dense linear-chain inference costs $O(nK^2)$ for $n$ positions and $K$ labels.

These dependencies are useful when nearby output labels should be consistent. In named-entity recognition they label spans such as people and locations. In part-of-speech tagging they use words and nearby tags as clues. Grid CRFs can also link neighboring pixels or regions for image segmentation. The next example shows how token and transition scores work together in named-entity recognition.

**CRF workflow**

| Stage | How it works |
|---|---|
| Score | Add token and transition scores for each candidate labeling. |
| Decode | Viterbi keeps the best prefix for each ending label, then traces predecessors. |
| Normalize | A forward sum over exponentiated scores computes $Z(x)$ when probabilities are needed. |
| Learn | Raise feature weights used more often in gold labels than the current model expects; lower overpredicted features. |

Decoding needs the highest score; training needs model expectations. Therefore a Viterbi maximum cannot replace the forward sum when calculating $Z(x)$.

### Worked decoding. “Riya lives in Kolkata”

> **Question**
>
> For “Riya lives in Kolkata”, use labels P, O, L and zero start/end scores. The token scores are below; transition rows in P, O, L order are $(-0.5,1.5,-0.5)$, $(-0.5,0.7,1.2)$ and $(-0.5,0.3,-0.5)$. Find the best full labeling and its score.

| Token | Given token scores (P, O, L) |
|---|---|
| Riya | $(2.5,0.2,-0.5)$ |
| lives | $(-0.5,1.0,-0.5)$ |
| in | $(-0.6,0.8,-0.5)$ |
| Kolkata | $(-1.0,0.1,2.8)$ |

**Solution**

Calculate the best prefix score for each possible final label:

| Token | Token scores | Best prefix scores |
| --- | --- | --- |
| Riya | $(2.5,0.2,-0.5)$ | $(2.5,0.2,-0.5)$ |
| lives | $(-0.5,1.0,-0.5)$ | $(1.5,5.0,1.5)$ |
| in | $(-0.6,0.8,-0.5)$ | $(3.9,6.5,5.7)$ |
| Kolkata | $(-1.0,0.1,2.8)$ | $(5.0,7.3,10.5)$ |

Initialize $V_1=E_1$. For each next token, compute $V_t(b)=E_t(b)+\max_a[V_{t-1}(a)+T(a,b)]$. At “in”, the L entry is $5.0+1.2-0.5=5.7$, from the preceding O. For the final L entry, the best predecessor is O, giving $6.5+1.2+2.8=10.5$. Following the stored predecessors gives **P, O, O, L**. Since $Z(x)$ is shared by all labelings of this sentence, decoding can maximize the score directly.

**Result:** the best labeling is **P, O, O, L**, with score **10.5**.

**Traceback starts at the best final label.** Each arrow follows a stored predecessor.

```text
Riya(P) <- lives(O) <- in(O) <- Kolkata(L)
  2.5        5.0       6.5        10.5
             Best prefix scores along the chosen path
```

### Worked training step. From scores to expected counts

> **Question**
>
> For “Sohan Kolkata”, use token scores $(2,0)$ and $(0,2)$ in P, L order. Start/end scores are zero; only $T(P,L)=1$ is nonzero. If the gold path is PL, calculate $Z$, the second-token L marginal, the expected P→L count and its weight update at learning rate 0.1.

**Solution**

Enumerate the four paths:

| Path | PP | PL | LP | LL |
| --- | ---: | ---: | ---: | ---: |
| Score | 2 | 5 | 0 | 2 |
| Unnormalized weight | $e^2$ | $e^5$ | $1$ | $e^2$ |

1. **Normalize.** $Z=2e^2+e^5+1\approx164.19$, so $P(PL\mid x)\approx0.904$.
2. **Compute the node marginal.** The “Kolkata tagged L” feature fires for PL and LL. Its expected count is $(e^5+e^2)/Z\approx0.949$.
3. **Compute the edge marginal.** P→L occurs only in PL. Its expected count is $e^5/Z\approx0.904$. If the gold path is PL, observed minus expected is $1-0.904\approx0.096$. A learning rate of $0.1$ increases this transition weight by about $0.0096$.

**Result:** $Z\approx164.19$, second-token L marginal $\approx0.949$, and P→L update $\approx+0.0096$.

**Why observed minus expected?** The observed count rewards a feature used in the correct labeling. The expected count subtracts how often the current model already uses it across plausible labelings. Their difference raises support for features the gold path needs more often than the model predicts.

These token and transition scores describe a model at one moment. Training sets the scores by updating feature weights. For longer chains, let $\psi_t(a,b)=e^{T(a,b)+E_t(b)}$. The forward pass sums prefix weights and the backward pass sums suffix weights.

$$
\begin{aligned}
\alpha_1(b)&=e^{E_1(b)}, & \alpha_t(b)&=\sum_a\alpha_{t-1}(a)\psi_t(a,b),\\
\beta_n(b)&=1, & \beta_{t-1}(a)&=\sum_b\psi_t(a,b)\beta_t(b),\\
Z(x)&=\sum_b\alpha_n(b).
\end{aligned}
$$

In the two-token example, $\alpha_2(P)=e^2+1$ and $\alpha_2(L)=e^5+e^2$. To find expected feature counts, sum node marginals $\alpha_t(b)\beta_t(b)/Z$ where a token feature fires, or edge marginals $\alpha_{t-1}(a)\psi_t(a,b)\beta_t(b)/Z$ where a transition feature fires. For an L2-regularized log-likelihood, the ascent gradient is observed minus expected minus $\lambda w$.

**Count the edges before updating.** For the gold sequences POL, POL, LOO, LOO, each of P→O, O→L, L→O, and O→O occurs twice. The total is eight edges.

### Extensions beyond a linear chain

| Model or inference choice | Consequence |
| --- | --- |
| Maximum entropy Markov model (MEMM) | Normalizes each next-label distribution locally. This can produce label bias because states with few possible exits redistribute all their probability among those exits. |
| Linear-chain CRF | Normalizes over whole label paths. Forward–backward and Viterbi use the chain to compute exact marginals and decoding. |
| Skip-chain CRF | Adds edges between related nonadjacent positions, such as repeated capitalized names. Loops can make exact inference expensive, so loopy belief propagation is one approximation. |
| Pseudolikelihood | Fits local conditional distributions of labels given neighbors. It avoids computing the full partition function during fitting. |

Adding long-range edges changes the inference problem: chain recurrences no longer suffice when loops appear.

## Exercises

- **4B.** For the HMM example, compute $P(a)$ and explain the difference between forward and Viterbi.
- **4C.** Four CRF paths PP, PL, LP, LL have scores $0,1,0,0$. Compute $Z$, the probability of PL, and the expected count for the second label being L.
- **4F.** Recompute the two-node belief-propagation example and the entropy of a fair binary variable in bits.
- **4G.** In the two-token CRF example with gold path PL, calculate the P→L update at learning rate 0.1.

## Answers

| Exercise | Answer |
| --- | --- |
| 4B | $P(a)=0.30+0.08=0.38$. Forward sums all path probabilities. Viterbi retains the best path and its predecessors. |
| 4C | $Z=e+3\approx5.7183$, $P(PL\mid x)\approx0.4754$, and $P(y_2=L\mid x)=P(PL\mid x)+P(LL\mid x)\approx0.6502$. |
| 4F | Message $(4,4)$; normalized belief $(2/3,1/3)$; fair binary entropy 1 bit. |
| 4G | $Z\approx164.1913$, expected transition count $\approx0.90390$; update $\approx+0.00961$. |

---

[← Feedforward Networks](../Feedforward%20Networks/Feedforward%20Networks.md) · [Contents](../../readme.md) · [Chapter 5 →](../../05%20-%20Probabilistic%20Networks/Probabilistic%20Networks.md)
