# Chapter 5. Probabilistic Neural Networks

[Contents](../readme.md)

[[#5.1 Hopfield networks and associative recall|Hopfield]] · [[#5.2 Boltzmann machines and restricted Boltzmann machines|Boltzmann and RBM]] · [[#5.3 Sigmoid networks and autoencoders|Sigmoid and autoencoders]] · [[#Exercises]]

Hopfield networks recover stored patterns, Boltzmann machines model their probabilities, and autoencoders learn compressed representations by reconstructing inputs.

## 5.1 Hopfield networks and associative recall

A **Hopfield network** recovers a stored pattern from a partial or corrupted cue. This is **associative memory**.

| Property | Meaning |
|---|---|
| Bipolar state | Each neuron holds $+1$ or $-1$. |
| Recurrent connections | Neurons feed back to one another; the state changes repeatedly until it settles. |
| Symmetric weights | $w_{ij}=w_{ji}$; the connections encode the memories. |
| No self-connections | $w_{ii}=0$. |

**Hebbian learning.** For one stored pattern, use $w_{ij}=p_ip_j$.

| Stored signs | Weight | Relationship encouraged |
|---|---:|---|
| Equal | $+1$ | Agreement |
| Opposite | $-1$ | Disagreement |

For $(p_1,p_2,p_3)=(1,1,-1)$, this gives $w_{12}=1$ and $w_{13}=-1$. For several memories, add their pairwise contributions.

For bipolar stored patterns $p^{(\mu)}\in\{-1,+1\}^N$, the unscaled Hebbian rule and recall field are

$$
\begin{aligned}
w_{ij}&=\sum_\mu p_i^{(\mu)}p_j^{(\mu)}, && i\ne j,\\
h_i&=\sum_{j\ne i}w_{ij}s_j+b_i.
\end{aligned}
$$

The value $p_i^{(\mu)}$ is neuron $i$'s stored sign in memory $\mu$; the superscript labels a memory, not a power. Current recall states are written $s$. The **local field** $h_i$ combines the other neurons' weighted influences: a positive field favors $+1$, and a negative field favors $-1$.

**Local field.** With states $(+1,-1)$, weights $(2,1)$, and zero bias, the field is $2(+1)+1(-1)=1$. Update to its sign, $+1$.

**Recall procedure**

1. Calculate one neuron's local field using the latest states.
2. Set its state to the field's sign; retain the old state when the field is zero.
3. Repeat across neurons until no state changes.

A neuron flips only when its state opposes its field. **Weights stay fixed during recall.** The fully connected network has $N(N-1)/2$ undirected edges.

![Hopfield slide showing a stored bipolar pattern that remains stable under neuron updates.](../Figures/slides/hopfield-stable-pattern-p060.png)

*A stored pattern is stable when each local field agrees with its neuron. The slide uses y for the states denoted s here.*

### Energy and convergence

Lower energy means the current states agree more closely with the learned weights and biases.

- **Pair contribution:** $-w_{ij}s_is_j$. Positive weights favor equal states; negative weights favor opposite states.
- **Bias contribution:** $-b_is_i$. A bias favors alignment with its sign.

In matrix form, $E=-\frac12s^TWs-b^Ts$. The factor $1/2$ compensates for counting every symmetric connection twice. During one update, only terms involving neuron $i$ change. Writing its old and new states as $s_i$ and $s_i'$ gives

$$
\Delta E=-(s_i'-s_i)h_i.
$$

**Why recall settles.** A flip aligns the state with its field, so $\Delta E=-2|h_i|<0$. Recall reaches a fixed point when:

- weights are symmetric;
- updates are asynchronous and revisit every neuron;
- zero-field ties keep the old state.

**Limits.** Simultaneous updates do not have this same single-bit convergence argument. Discrete models may use binary or bipolar states; continuous Hopfield models use continuous activations.

### Worked example Pattern storage and recall

> **Question** #class
>
> Store $p=(1,1,-1,1,-1)^T$ using unscaled Hebbian weights, no self-connections and zero biases.
>
> 1. Construct $W$.
> 2. Recall from $(1,-1,-1,1,-1)$ by updating neuron 2; calculate the energy change.
> 3. Recall from $(1,-1,1,1,-1)$ by updating neurons 2 then 3.

**Solution**

For the single stored pattern $p=(1,1,-1,1,-1)^T$, the **outer product** $pp^T$ lists every product $p_ip_j$ in a matrix. Replacing the diagonal by zero removes self-connections:

$$
W=\begin{bmatrix}
0&1&-1&1&-1\\
1&0&-1&1&-1\\
-1&-1&0&-1&1\\
1&1&-1&0&-1\\
-1&-1&1&-1&0
\end{bmatrix}.
$$

**One-bit recovery.** The matrix is symmetric and has $5(5-1)/2=10$ undirected connections. With zero biases:

| Step | Calculation or result |
|---|---|
| Noisy input | $(1,-1,-1,1,-1)$ |
| Field at neuron 2 | Use row 2 of $W$: $h_2=1(1)+(-1)(-1)+1(1)+(-1)(-1)=4$. |
| Update | Neuron 2 flips from $-1$ to $+1$. |
| Energy | $\Delta E=-(1-(-1))\,4=-8$. The restored pattern has ten pair contributions of $-1$, so its energy is $-10$ and the noisy pattern’s energy was $-2$. |
| Final state | $(1,1,-1,1,-1)$; every field is $4p_i$, agreeing with its state. |

**Two-bit recovery.** Start from $(1,-1,1,1,-1)$.

1. Update neuron 2: $h_2=1-1+1+1=2$, restoring it to $+1$.
2. Using that new state, update neuron 3: $h_3=-1-1-1-1=-4$, restoring it to $-1$.

**Result:** Both inputs recover $(1,1,-1,1,-1)$ in the specified update order. The single-bit correction lowers energy by 8.

A zero-bias single-pattern network also stabilizes $-p$. Other corruptions can reach that state instead.

### Interference between stored patterns

Hebbian weights add the contributions of each stored pattern. Their dot product measures overlap, with zero for orthogonal patterns. Strong overlap can cause crosstalk and make recall settle at a spurious minimum, such as a mixture.

## 5.2 Boltzmann machines and restricted Boltzmann machines

**Boltzmann network (Boltzmann machine).** A Boltzmann network is a stochastic recurrent neural network with binary units, symmetric weights, and no self-connections. Visible units represent observed data. Hidden units can capture dependencies between visible units. A **configuration** $x$ assigns a state $0$ or $1$ to every unit. Its energy $E(x)$ depends on the weights $w_{ij}$ and biases $b_i$. Temperature $T>0$ controls how strongly the network favors low-energy configurations.

$$
\begin{aligned}
E(x)&=-\sum_{i<j}w_{ij}x_ix_j-\sum_i b_ix_i,\\
P(x)&=\frac{e^{-E(x)/T}}{Z},\qquad Z=\sum_xe^{-E(x)/T}.
\end{aligned}
$$

The partition function $Z$ sums the weights of all configurations so their probabilities add to 1. The network updates units by sampling their states. Lower temperature favors low-energy states more strongly, while higher temperature makes the updates more random.

The energy sum uses $i<j$ to count each symmetric connection once.

For energies 0 and $-2$ at $T=1$, the weights are 1 and $e^2$; the second configuration is about 7.39 times as likely.

When the other units are fixed, turning unit $i$ on changes the energy by $-h_i$, where $h_i=\sum_{j\ne i}w_{ij}x_j+b_i$. The on-state weight is therefore $e^{h_i/T}$ times the off-state weight. Normalizing those two weights gives the on probability $e^{h_i/T}/(1+e^{h_i/T})=\sigma(h_i/T)$. Sampling draws $r$ uniformly from $[0,1)$ and chooses state 1 when $r<p$. Clamping known visible bits and sampling the remaining units can complete a pattern.

**Temperature and exploration**

| Temperature | Effect |
|---|---|
| High | Conditional choices move closer to equally likely. |
| Low | Lower-energy choices become more likely. |
| Gradually decreasing | Simulated annealing explores first, then increasingly favors low energy. |

The result still depends on the cooling schedule and energy landscape.

| Model | Connections and update | Function |
|---|---|---|
| Discrete Hopfield network | Symmetric recurrent weights and deterministic asynchronous updates | Retrieval of a stable pattern from partial or noisy input |
| Full Boltzmann machine | Symmetric connections among units, with stochastic updates and optional hidden units | A distribution over patterns with hidden units that can model dependencies |
| Restricted Boltzmann machine | Visible-to-hidden connections only | Conditional independence within each layer and efficient alternating Gibbs steps |

### Worked example Configuration probabilities

> **Question** #lecture-17
>
> Three binary $0/1$ units have $w_{12}=2$, $w_{13}=w_{23}=-1$, zero biases and $T=1$. Find each configuration’s energy and probability, the partition function $Z$, and the most probable state. With $x_1=1,x_3=0$, sample unit 2 using uniform draws 0.72 and 0.95.

**Solution**

**1. Find each state's energy.** Substitute the given weights into the pair terms $-w_{ij}x_ix_j$. Each term contributes only when both units are on.

$$
E(x)=-2x_1x_2+x_1x_3+x_2x_3,\quad
P(x)=\frac{e^{-E(x)}}{Z}\quad(T=1).
$$

Read 110 as $(x_1,x_2,x_3)=(1,1,0)$. Its energy is $-2(1)(1)+(1)(0)+(1)(0)=-2$. In 011, only the last pair contributes, giving $E(011)=1$. In 111, all three contribute, giving $-2+1+1=0$.

**2. Turn energies into probabilities.** At $T=1$, each state's weight is $e^{-E(x)}$. Add the five weights of $1$, two of $e^{-1}$, and one of $e^2$ to get $Z=5+2e^{-1}+e^2\approx13.1248$. Divide each weight by $Z$. For example, $P(110)=e^2/Z\approx0.56298$.

| State | Energy | Unnormalized weight | Probability |
|---|---:|---:|---:|
| 000 | 0 | 1 | 0.07619 |
| 001 | 0 | 1 | 0.07619 |
| 010 | 0 | 1 | 0.07619 |
| 011 | 1 | $e^{-1}$ | 0.02803 |
| 100 | 0 | 1 | 0.07619 |
| 101 | 1 | $e^{-1}$ | 0.02803 |
| 110 | $-2$ | $e^2$ | 0.56298 |
| 111 | 0 | 1 | 0.07619 |

**3. Sample unit 2.** Fixing $x_1=1$ and $x_3=0$ leaves only 100 ($x_2=0$) and 110 ($x_2=1$). Normalize just their two weights. The chance of turning unit 2 on is $e^2/(1+e^2)\approx0.8808$. The same cutoff comes from the sigmoid of its input, $h_2=2(1)+(-1)(0)=2$.

A **uniform draw** is a random number between 0 and 1. Set $x_2=1$ when the draw is below $0.8808$. That interval covers 88.08% of the range, giving the required chance of turning on.

| Random draw | Sampled state |
|---|---:|
| $0.72<0.8808$ | 1 |
| $0.95>0.8808$ | 0 |

**Result:** State 110 is most probable, with probability about 0.563. With $x_1=1,x_3=0$, the two draws set unit 2 to 1 and 0, respectively.

In $P(x_i=1\mid x_{-i})$, $x_{-i}$ denotes all other units' current states. Sampling realizes the conditional probability: if $p=0.8$, the interval $r<0.8$ occupies 80% of possible uniform draws. Repeated draws therefore turn the unit on about 80% of the time.

### Learning from correlations

Training increases the probability of observed data. For binary units, $x_ix_j=1$ only when both are on; its average measures coactivation frequency. Brackets $\langle\cdot\rangle$ denote that average.

| Data coactivation compared with model | Weight adjustment |
|---|---|
| More frequent | Increase the weight. |
| Less frequent | Decrease the weight. |
| Equal | No adjustment from that pair statistic. |

This gives the **data average minus model average** rule. The learning rate $\eta$ sets the update size.

**Worked update.**

> **Question** #lecture-17 #adapted #class-like
>
> Three binary units have $w_{12}=2$, $w_{13}=w_{23}=-1$, zero biases and $T=1$. Use 110 as the only training pattern, with all three bits observed. Compute the data and model pair averages, then update all three weights at learning rate $0.1$.

**Solution**

**1. Data average.** A pair counts as $1$ only when both bits are on. The training data contain a single example, 110, so the three averages are just the products of the bits in that example.

**2. Model average.** Use the eight-state table above. For each pair, add the probabilities of the states where both bits are on. For example, units 1 and 2 are both on in 110 and 111. The third bit can be either 0 or 1.

| Pair | Data average from 110 | Model average from the table |
|---|---:|---:|
| $x_1x_2$ | $1\cdot1=1$ | $P(110)+P(111)=(e^2+1)/Z\approx0.63918$ |
| $x_1x_3$ | $1\cdot0=0$ | $P(101)+P(111)=(e^{-1}+1)/Z\approx0.10422$ |
| $x_2x_3$ | $1\cdot0=0$ | $P(011)+P(111)=(e^{-1}+1)/Z\approx0.10422$ |

**3. Update each weight at $T=1$.** Add the learning rate times the difference between the two averages.

$$
w_{ij}'=w_{ij}+\eta\left(\langle x_ix_j\rangle_{\rm data}-\langle x_ix_j\rangle_{\rm model}\right).
$$

For example, $w_{12}'=2+0.1(1-0.63918)\approx2.03608$. This weight increases because the pair is on in the training example and only about 64% of the time under the current model.

**Result:** at $\eta=0.1$, the three weights become approximately $(2.03608,-1.01042,-1.01042)$, using expectations from the old parameters.

- **Bias update:** $\Delta b_i=\eta(\langle x_i\rangle_{\rm data}-\langle x_i\rangle_{\rm model})$.
- **Hidden units:** positive-phase averages include their distribution conditioned on visible data.

### Restricted Boltzmann machines

An **RBM** has connections only between the visible and hidden layers. Once the visible values are given, each hidden unit can be sampled independently. Fix those hidden values and sample the visible units to get a reconstruction. At unit temperature, let $a$ be the visible biases, $b$ the hidden biases, and $W_{ij}$ the weight from visible unit $i$ to hidden unit $j$:

$$
P(h_j=1\mid v)=\sigma(b_j+(W^Tv)_j),\qquad
P(v_i=1\mid h)=\sigma(a_i+(Wh)_i).
$$

**Why sigmoid appears.** The RBM energy is $E(v,h)=-a^Tv-b^Th-v^TWh$. Holding one layer fixed, a unit in the other layer has two possible values, 0 and 1. If turning it on lowers energy by its weighted input plus bias $z$, the on state has $e^z$ times the Boltzmann weight of the off state at $T=1$. Its share of the two weights is $e^z/(1+e^z)=1/(1+e^{-z})=\sigma(z)$. The sigmoid gives the probability. A random draw then gives the bit.

Summing the joint probabilities over hidden states gives the visible distribution.

**Learning phases**

- **Positive phase:** data-conditioned coactivations favor training patterns.
- **Negative phase:** model coactivations offset patterns already generated too often.
- **Approximation:** contrastive divergence replaces a slow equilibrium calculation with a short chain. The restricted connections make each Gibbs step efficient.

A smaller hidden layer can give a compact representation.

The learning procedure alternates conditional samples: $v^0\to h^0\to v^1\to h^1$, from the data pair to a reconstructed pair. This is one alternating **Gibbs sampling** step. **Contrastive divergence with one step**, or CD-1, compares the original pair with the reconstructed pair. The outer product $vh^T$ contains every visible–hidden coactivation product.

![Original RBM slide showing connections only between visible and hidden layers.](../Figures/slides/rbm-connections-p089.png)

*Every connection crosses between the two layers; units within one layer are conditionally independent given the other.*

For a sampled CD-1 step, compute all states with the current parameters, then use

$$
\begin{aligned}
\Delta W&=\eta[v^0(h^0)^T-v^1(h^1)^T],\\
\Delta a&=\eta(v^0-v^1),\\
\Delta b&=\eta(h^0-h^1).
\end{aligned}
$$

These are one-sample estimates; averages over a batch or hidden probabilities can also estimate the terms. Positive-phase associations come from the data; negative-phase associations come from reconstruction. Learning changes the parameters, whereas a Gibbs reconstruction step alone samples states.

**Worked RBM sampling and weight update**

> **Question** #lecture-18
>
> An RBM at $T=1$ has visible input $v=(1,1)$, one hidden unit, weights $(0.5,0.5)$ and zero biases. Find the hidden on probability. If the hidden bit turns on, find the first reconstructed visible bit’s on probability and its sampled value for draws 0.4 and 0.9.
>
> Separately, if the data coactivation average for $w_{11}$ is $0.8$ and the model average is $0.5$, update that weight at learning rate $0.1$.

**Solution**

1. With $v=(1,1)$ fixed, $h=0$ has energy $0$. Turning $h$ on activates both connections, so $h=1$ has energy $-[0.5(1)+0.5(1)]=-1$. The two Boltzmann weights are $1$ and $e^1$. The on probability is $e^1/(1+e^1)=\sigma(1)\approx0.731$.
2. Once the hidden state is 1, the first visible input is $0.5(1)=0.5$. Its on probability is $\sigma(0.5)\approx0.622$. The draw 0.4 turns it on. The draw 0.9 leaves it off.
3. The observed coactivation is larger than the model average. Add $0.1(0.8-0.5)=0.03$ to $w_{11}=0.5$.

**Result.** The first visible bit is 1 for draw 0.4 and 0 for draw 0.9. The update from the supplied averages gives $w_{11}'=0.53$.

In sampled CD-1, the data and reconstruction products replace the two averages. An unwanted visible bit that fires with the hidden bit during reconstruction contributes to the term being subtracted. Hidden activation probabilities may also estimate the coactivations. [Hinton’s RBM training guide](https://www.cs.toronto.edu/~hinton/absps/guideTR.pdf)

## 5.3 Sigmoid networks and autoencoders

### Sigmoid networks

The smooth **sigmoid** $\sigma(z)=1/(1+e^{-z})$ maps 0 to 0.5, large positive scores toward 1, and large negative scores toward 0. Its derivative lets training trace how weights affect loss.

A sigmoid network applies $h^{(l)}=\sigma(W^{(l)}h^{(l-1)}+b^{(l)})$ layer by layer. Sigmoid is bounded, nonlinear and differentiable, with $\sigma'(z)=\sigma(z)[1-\sigma(z)]$. Its continuous output differs from a hard-threshold perceptron's state. Sampling a binary state from that output is a separate stochastic operation.

**Worked forward pass.**

> **Question** #class
>
> For $x=(1,0)$, the hidden scores are $2x_1-x_2-0.5$ and $-x_1+2x_2$. The output score is $2h_1-h_2-0.5$. Apply sigmoid at both layers; find the hidden activations and prediction.

**Solution**

$$
\begin{aligned}
z_1&=2x_1-x_2-0.5=1.5, & h_1&=0.8176,\\
z_2&=-x_1+2x_2=-1, & h_2&=0.2689,\\
\hat y&=\sigma(2h_1-h_2-0.5).
\end{aligned}
$$

**Result:** The hidden activations are about $(0.8176,0.2689)$ and the prediction is $0.7040$.

**Learning the weights**

- **Loss:** $L$ measures prediction error.
- **Gradient:** $\partial L/\partial w$ measures sensitivity to a weight change.
- **Update:** $w\leftarrow w-\eta\,\partial L/\partial w$.
- **Backpropagation:** the chain rule multiplies sensitivities along each path and adds contributions from different paths.

**Worked output-weight update.**

> **Question** #class #adapted #class-like
>
> Use two sigmoid hidden activations $h_1=\sigma(1.5)$ and $h_2=\sigma(-1)$. The output is $\hat y=\sigma(w h_1-h_2-0.5)$ with $w=2$. For target 1, loss $\frac12(\hat y-1)^2$ and learning rate $0.1$, find the gradient with respect to $w$ and update it.

**Solution**

For loss $\frac12(\hat y-1)^2$, the output-score gradient is $(\hat y-1)\hat y(1-\hat y)\approx-0.0617$. Multiply by the input $h_1\approx0.8176$ to get the gradient of its outgoing weight.

**Result:** The gradient is about $-0.0504$, so the weight increases from $2$ to $2-0.1(-0.0504)\approx2.0050$.

### Autoencoders

```text
Input x --> Encoder --> Latent code z --> Decoder --> Reconstruction
   |                                                       |
   +-------------- compare with original ------------------+
                            |
                    Reconstruction loss
```

*Read the diagram:* The reconstruction target is the original input. The reconstruction loss trains both sides of the model.

An **autoencoder** learns to reproduce its input through a code that retains useful structure.

| Component | Operation | Role |
|---|---|---|
| Encoder | $z=f_\theta(x)$ | Builds the latent representation. |
| Decoder | $\hat x=g_\phi(z)$ | Reconstructs the input. |
| Reconstruction loss | Compares $x$ and $\hat x$ | Trains both components jointly. |

**Applications:** compression, denoising and anomaly detection through unusually high reconstruction error relative to the training distribution.

**Why a bottleneck helps.** A two-value code forces a four-value input to be represented through shared structure. Compression is approximate and may lose detail.

**Training target.** The input itself supplies the target; no separate class labels are needed. MSE averages squared reconstruction errors, preventing positive and negative errors from cancelling. Binary cross-entropy is another choice for Bernoulli targets with sigmoid outputs.

**Worked reconstruction.**

> **Question** #lecture-19
>
> For input $x=(1,0,1,0)$, use sigmoid in the encoder and decoder with the parameters below. Find the latent code, reconstructed output and mean squared reconstruction error.
>
> **Given parameters**
>
> $$
> W_e=\begin{bmatrix}0.5&0.2&0.4&0.1\\0.1&0.6&0.3&0.5\end{bmatrix},\quad
> b_e=\begin{bmatrix}0.1\\0.2\end{bmatrix},\quad
> W_d=\begin{bmatrix}0.8&0.2\\0.1&0.7\\0.6&0.4\\0.2&0.9\end{bmatrix},\quad
> b_d=\begin{bmatrix}0.1\\-0.1\\0\\-0.2\end{bmatrix}.
> $$

**Solution**

1. **Encode.** Only inputs 1 and 3 are on, so the first encoder score is $0.5+0.4+0.1=1.0$ and the second is $0.1+0.3+0.2=0.6$. Applying sigmoid gives $z\approx(0.7311,0.6457)^T$.
2. **Decode:** calculate $W_dz+b_d$ and apply sigmoid to each score:

| Output | Decoder score | Activation |
|---|---|---:|
| 1 | $0.8(0.7311)+0.2(0.6457)+0.1\approx0.8140$ | $\sigma(0.8140)\approx0.6930$ |
| 2 | $0.1z_1+0.7z_2-0.1$ | $0.6047$ |
| 3 | $0.6z_1+0.4z_2$ | $0.6675$ |
| 4 | $0.2z_1+0.9z_2-0.2$ | $0.6289$ |

The decoder predicts four values from a two-value code:

![An autoencoder compresses four input values into a two-value code, then reconstructs four outputs.](../Figures/autoencoder-architecture.svg)

**Result — reconstruction loss:**

$$
\operatorname{MSE}\approx\frac{(-0.3070)^2+0.6047^2+(-0.3325)^2+0.6289^2}{4}\approx0.2415.
$$

**Reconstruction gradient using the class autoencoder.**

> **Question** #lecture-19 #adapted #class-like
>
> A sigmoid autoencoder reconstructs $x=(1,0,1,0)$ from a latent code $z=(\sigma(1),\sigma(0.6))$. Its first reconstruction is $\hat x_1=\sigma(W_{d,11}z_1+0.2z_2+0.1)$ with $W_{d,11}=0.8$. Using mean squared error over four outputs, derive $\partial L/\partial W_{d,11}$ and update the weight at learning rate $0.1$.

**Solution**

Let $\delta_i$ be the loss derivative with respect to decoder score $i$. The chain rule separates into:

| Factor | Source |
|---|---|
| $2(\hat x_i-x_i)/4$ | MSE derivative |
| $\hat x_i(1-\hat x_i)$ | Sigmoid derivative |
| $z_j$ | Input to decoder weight $W_{d,ij}$ |

Thus

$$
\delta_i=\frac24(\hat x_i-x_i)\hat x_i(1-\hat x_i),\qquad
\frac{\partial L}{\partial W_{d,ij}}=\delta_i z_j.
$$

For the first output, $\delta_1\approx-0.03266$. Multiply by $z_1\approx0.7311$ to obtain the weight gradient.

**Result:** $\partial L/\partial W_{d,11}\approx-0.02388$ and the updated weight is $0.8-0.1(-0.02388)\approx0.80239$.

**Encoder gradient:** $\delta_{e,j}=z_j(1-z_j)\sum_iW_{d,ij}\delta_i$; its weight gradients are $\delta_{e,j}x_k$. The sum combines contributions from all decoder outputs. Evaluate both sets of gradients before applying the joint update.

| Variant | How it is trained or constrained | Purpose |
|---|---|---|
| Undercomplete | Force the code to have fewer coordinates than the input. | Compress through a bottleneck. |
| Sparse | Penalize excessive latent activity, even if the code is wide. | Represent an input using relatively few active units. |
| Denoising | Corrupt the encoder input but use the clean input as the target. | Learn structure robust to the chosen corruption. |
| Contractive | Add $\lambda\|\partial f_\theta(x)/\partial x\|_F^2$ to reconstruction loss. | Discourage large code changes under small input perturbations. |

![Original denoising autoencoder slide tracing clean input through corruption, encoding and reconstruction.](../Figures/slides/denoising-autoencoder-p020.png)

*Noise changes the input supplied to the encoder, while the reconstruction target remains clean. Tied decoder weights are one possible design.*

### What the latent space preserves

With squared reconstruction error, an undercomplete linear autoencoder can learn the **PCA subspace** with different axes. Nonlinear encoders can learn curved structure. An unconstrained overcomplete network can copy its input.

| Extension | What changes |
|---|---|
| Tied weights and stacked autoencoders | A decoder can use the transpose of the encoder weights. Stacking encoders allows progressively deeper representations, which can be fine-tuned jointly. |
| Stochastic encoder or decoder | The model produces a distribution instead of a single code or reconstruction. A variational autoencoder fits a probabilistic latent model with a reconstruction term and a KL term that regularizes the latent distribution. |
| Predictive sparse decomposition | Train an encoder to predict a sparse code that can reconstruct the input. |
| Compression, retrieval, and metric learning | Use codes for low-dimensional storage or similarity search. Reconstruction preserves useful variation, but labels or a similarity objective may be needed if semantic neighbors matter. |

## 5.4 Related neural architectures

| Model | Mechanism and use |
|---|---|
| Backpropagation network (BPN) | A feedforward network trained by the gradient procedure in Chapter 4 §4.2. |
| Counterpropagation network (CPN) | A competitive Kohonen layer selects a prototype. A supervised Grossberg layer maps that winner to a target. Too few prototypes give a coarse approximation. |
| Bidirectional associative memory (BAM) | Recalls paired patterns across two layers. With $W$ mapping $X$ to $Y$, alternate $y\gets\operatorname{sign}(Wx)$ and $x\gets\operatorname{sign}(W^Ty)$ until the pair settles. |
| Adaptive resonance theory (ART) | Selects a category and checks its match against a vigilance threshold. A failed check triggers a reset and a search for another category. Higher vigilance produces finer categories. ART-1 uses binary inputs and ART-2 supports continuous inputs. |
| Self-organizing map (SOM) | Finds the closest prototype on a grid. It moves the winner and its neighbors toward the input, $w_j\gets w_j+\eta h_{bj}(x-w_j)$. Shrinking the neighborhood supports a map that preserves local relationships. |
| Learning vector quantization (LVQ) | Uses labeled prototypes for classification. Move the closest prototype toward the input for a correct label and away from it for a wrong label. |
| Cascade-correlation network | Starts with input and output units. It adds a hidden unit trained to correlate with residual errors, freezes its incoming weights, then refits the output weights. |
| Probabilistic neural network (PNN) | Uses Gaussian responses around training examples to estimate class densities. Combine the class density with its prior to choose a label. This is a specific classifier within the broader family of neural models. |
| General regression neural network (GRNN) | Predicts a Gaussian-weighted average of observed targets. Nearby training points carry more weight, and validation can select the kernel width. |

### Applications of the related architectures

BAM recalls paired patterns, such as a noisy code and its symbol. SOM and ART group similar vectors. LVQ labels prototypes. For character recognition, flatten a bitmap to a binary vector and predict its class code.

## Exercises

- **5A.** Store $(1,-1,1)$ with unscaled Hebbian weights. Starting from $(1,1,1)$, update neuron 2 and compute the energy change. #chapter-practice
- **5B.** Distinguish what gets updated during Hopfield recall, an RBM Gibbs step, and autoencoder training. #chapter-practice
- **5C.** In an RBM at $T=1$, the hidden bit is 1, its weight to the first visible bit is $0.5$, and the visible bias is zero. Explain why draws 0.4 and 0.9 give different reconstructed bits. What happens to the weight if model coactivation exceeds data coactivation? #chapter-practice #lecture-18
- **5D.** Three binary units have $w_{12}=2$, $w_{13}=w_{23}=-1$, zero biases and $T=1$. Calculate the eight state probabilities and all three weight updates for the single training pattern 110 at learning rate $0.1$. #chapter-practice #lecture-17
- **5E.** For $x=(1,0,1,0)$, use a sigmoid encoder with pre-activation scores $(1.0,0.6)$ for this input and a sigmoid decoder whose weight rows are $(0.8,0.2)$, $(0.1,0.7)$, $(0.6,0.4)$ and $(0.2,0.9)$, with biases $(0.1,-0.1,0,-0.2)$. Find the code and reconstruction MSE, then derive and update $W_{d,11}=0.8$ at learning rate $0.1$. #chapter-practice #lecture-19

## Answers

| Exercise | Answer |
|---|---|
| 5A | The field is $-2$, so the bit flips from $+1$ to $-1$. $\Delta E=-(-2)(-2)=-4$. |
| 5B | Hopfield recall changes states deterministically. An RBM Gibbs step samples states. Autoencoder training changes weights by backpropagating reconstruction error. |
| 5C | The first visible on probability is about $0.622$. The draw goes from below it to above it, so the bit changes from 1 to 0. A larger model coactivation gives a negative update. |
| 5D | $Z=13.1248$, $P(110)=0.56298$; updated weights $(2.03608,-1.01042,-1.01042)$, approximately. |
| 5E | Code $(0.73106,0.64566)$, MSE $0.24149$, gradient $-0.02388$ and updated weight $0.80239$. |

---

[← Graphical Models](../04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/Graphical%20Models.md) · [Contents](../readme.md) · [Chapter 6 →](../06%20-%20Deep%20Learning/Deep%20Learning.md)
