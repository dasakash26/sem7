# Chapter 6. Modern Practical Deep Networks

[Contents](../readme.md)

[[#6.1 Architecture and training|Architecture]] · [[#6.2 Batch size, loss curves, and regularization|Training]] · [[#6.3 Convolutional networks|CNN]] · [[#6.4 Recurrent and recursive networks|RNN]] · [[#Exercises]]

## 6.1 Architecture and training

A neural network learns to predict from inputs, such as a class from pixels or sentiment from words.

A deep network uses multiple hidden layers to learn representations in stages.

**One layer, in three operations**

Here $l$ is the layer number, $h^{(l-1)}$ is what the preceding layer passes in, and $h^{(0)}$ is the input. Layer $l$ has weights $W^{(l)}$ and bias $b^{(l)}$.

$$
h^{(l)}=\phi\bigl(W^{(l)}h^{(l-1)}+b^{(l)}\bigr).
$$

1. **Mix:** multiply the previous layer's outputs by learned weights.
2. **Shift:** add biases.
3. **Transform:** apply activation $\phi$ to produce this layer's outputs.

**Why nonlinearity?** Without it, stacked affine layers collapse into one affine transformation. Nonlinear depth can represent complex patterns more efficiently; depth alone does not guarantee quality.

**Training cycle**

```text
Input → Forward pass → Prediction → Loss against target
             ↑                         │
       Updated weights ← Optimizer ← Backpropagation
```

**Backpropagation** finds how each parameter affects the loss; the **optimizer** uses those gradients to update parameters. **Inference** predicts with fixed learned parameters.

Larger datasets, parallel hardware and better optimization made deep models practical.

### Perspectives and practical issues

| Perspective | Main point |
|---|---|
| Representation learning | Learn features jointly: edges → shapes → objects. |
| Optimization | Minimize a loss using backpropagation and an optimizer. |
| Computation | Data, parameter count and batch size determine time and memory costs. |
| Applications | Vision, speech and language; pretrained features can transfer to new tasks. |

**Challenges:** overfitting, insufficient or biased data, unstable gradients, cost and interpretability.

| Split | Purpose | Example from 10,000 records |
|---|---|---:|
| Training | Fit parameters | 7,000 |
| Validation | Select settings and checkpoints | 1,500 |
| Test | Evaluate the selected model | 1,500 |

### Capacity, initialization, and normalization

| Choice | Why it matters |
|---|---|
| Xavier / He initialization | Scale weights to limit shrinking or growing signals and gradients. Xavier suits tanh-like layers; He suits ReLU-like layers. |
| Hyperparameter search | Grid search tests fixed combinations; random search samples them. Choose using validation data. |

**Batch normalization in operation**

Batch normalization subtracts the mini-batch mean, divides by the standard deviation with a stabilizer, then applies a **learned scale and shift**. Inference usually uses accumulated statistics. CNNs typically compute statistics per channel across batch and spatial positions.

For batch values $x_1,\ldots,x_m$,

$$
\mu_B=\frac1m\sum_ix_i,\quad v_B=\frac1m\sum_i(x_i-\mu_B)^2,\quad
\hat x_i=\frac{x_i-\mu_B}{\sqrt{v_B+\epsilon}},\quad y_i=\gamma\hat x_i+\beta.
$$

The final output can have a different mean and variance because the layer learns a scale and shift. With one fixed input at inference, use the accumulated training statistics. Normalization does not force a Gaussian distribution.

## 6.2 Batch size, loss curves, and regularization

### Batch, epoch, and update

An **update** changes weights once; a **batch** supplies its examples; an **epoch** visits the whole training set once.

| Method | Examples per update | When weights change | Updates per epoch |
|---|---|---|---|
| Batch GD (BGD) | All $N$ examples | After averaging all gradients | 1 |
| Stochastic GD (SGD) | One example | After each example | $N$ |
| Mini-batch GD | A group of size $B$ | After averaging that group's gradients | $\lceil N/B\rceil$, keeping the last partial group |

**Why mini-batches?** Averaging reduces single-example gradient noise and supports parallel computation. Full BGD requires more work before each update. In practice, “SGD” often also means mini-batch training.

**Counting updates:** $1000=15(64)+40$. Batch size 64 gives 15 full groups and one group of 40: **16 updates per epoch**.

### Why gradient descent works

The **gradient** is the loss's slope with respect to a parameter:

| Gradient sign | Local effect of increasing $w$ | Descent step |
|---|---|---|
| Positive | Loss rises | Decrease $w$. |
| Negative | Loss falls | Increase $w$. |
| Zero | No first-order change | This gradient gives no movement. It need not be a minimum. |

Move opposite the gradient:

$$
w_{\rm new}=w-\eta g.
$$

The **learning rate** $\eta$ controls step size: too large can overshoot; too small learns slowly. It is a chosen hyperparameter.

**Gradient derivation**

Use prediction $\hat y=wx$ and half squared-error loss:

$$
\ell=\frac12(\hat y-y)^2=\frac12(wx-y)^2.
$$

The chain rule follows the path **weight → prediction → loss**:

$$
\underbrace{\frac{\partial\ell}{\partial w}}_{\text{gradient}}
=\underbrace{\frac{\partial\ell}{\partial\hat y}}_{\hat y-y}
\underbrace{\frac{\partial\hat y}{\partial w}}_{x}
=(\hat y-y)x.
$$

- **Why $x$?** A change $\Delta w$ changes the prediction by $x\Delta w$; $x$ measures sensitivity to the weight.
- **Why $1/2$?** It cancels the 2 from differentiating the square. It changes the gradient's scale, not the loss minimizer.
- **Which weights?** Within a batch, calculate all gradients at the same current weights; update only after averaging them.

### Match the batch, loss and gradient convention

For a batch $B$ of size $m$, prediction $\hat y_i=w^Tx_i+b$, and **mean half-squared loss**,

$$
L_B=\frac1{2m}\sum_{i\in B}(\hat y_i-y_i)^2,\qquad
\nabla_wL_B=\frac1m\sum_{i\in B}(\hat y_i-y_i)x_i,\qquad
\frac{\partial L_B}{\partial b}=\frac1m\sum_{i\in B}(\hat y_i-y_i).
$$

Removing the half doubles both derivatives. Replacing the mean with a sum multiplies both by $m$. Averaging the bias derivative while summing the weight derivative gives the two parameter groups different effective step sizes.

A shuffled epoch visits each record once. With 10 records and batch size 4, keeping the remainder gives batches $4,4,2$. Average the final loss over 2 records. Fresh random batches need not visit every record in an epoch.

### Worked example One training epoch

> **Question** #lecture-22
>
> Use data $(1,2),(2,4),(3,6)$ in that order, prediction $\hat y=wx$, no bias, $w_0=0$, learning rate 0.1 and per-example loss $\frac12(wx-y)^2$. Find the weight after one epoch using batch gradient descent, SGD, and mini-batches of sizes 2 then 1. Average gradients within each batch.

**Solution**

**1. BGD — hold $w=0$ fixed for all three examples**

| Example | Prediction $wx$ | Gradient $(wx-y)x$ |
|---|---:|---:|
| $(1,2)$ | 0 | $(0-2)1=-2$ |
| $(2,4)$ | 0 | $(0-4)2=-8$ |
| $(3,6)$ | 0 | $(0-6)3=-18$ |

Average, then update once:

$$
\bar g=\frac{-2-8-18}{3}=-\frac{28}{3},\qquad
w'=0-0.1\left(-\frac{28}{3}\right)=0.93333.
$$

**2. SGD — update after each example**

Use the newest weight to calculate the next gradient:

| Sample | Current weight | Gradient | New weight |
|---|---:|---:|---:|
| $(1,2)$ | 0 | $-2$ | 0.2 |
| $(2,4)$ | 0.2 | $(0.4-4)2=-7.2$ | 0.92 |
| $(3,6)$ | 0.92 | $(2.76-6)3=-9.72$ | 1.892 |

**3. Mini-batch — update after each group**

1. First two examples at $w=0$: mean gradient $(-2-8)/2=-5$, giving $w=0.5$.
2. Last one-example batch: gradient $(1.5-6)3=-13.5$, giving $w=1.85$.

**Result**

| Method | Weight after this epoch | Updates |
|---|---:|---:|
| BGD | 0.93333 | 1 |
| SGD | 1.892 | 3 |
| Mini-batch | 1.85 | 2 |

**Interpretation:** each method follows a different update path; the largest first-epoch weight does not imply the best optimizer.

### Optimization methods

```text
Current gradient
|
+-- SGD -------> use the current gradient
+-- Momentum --> remember signed direction
+-- RMSProp ---> remember squared-gradient scale
|
+-- Adam ------> combine direction and scale, with bias correction
```

*Read the diagram:* These branches compare what optimizers retain; they are alternatives, not steps executed one after another.

Optimizers improve on plain gradient descent using **direction memory**, **parameterwise step scaling**, or both.

| Optimizer | Main idea and purpose |
|---|---|
| Momentum | Retain past direction to reduce zigzagging; consistent gradients reinforce, opposing components can cancel. |
| Nesterov | Calculate the gradient at a momentum look-ahead point, allowing an earlier correction. |
| AdaGrad | Accumulate squared gradients to scale each parameter's step; its growing denominator can eventually make steps too small. |
| RMSProp | Use a moving average of squared gradients so old contributions fade, addressing AdaGrad's growing denominator. |
| Adam | Combine averaged gradients (direction) and squared gradients (scale), correcting their initial bias. |

**How a moving average remembers**

$$
\text{new average}=\beta(\text{old average})+(1-\beta)(\text{current value}).
$$

The **decay rate $\beta$** controls memory: $\beta=0.9$ means 90% old average + 10% current value. Repeated multiplication by $\beta$ fades older contributions. Larger $\beta$ means longer memory and slower response.

**Momentum and Nesterov**

Let $g_t=\nabla L(w_{t-1})$. One momentum convention is

$$
u_t=\beta u_{t-1}+g_t,\qquad w_t=w_{t-1}-\eta u_t.
$$

For **Nesterov**, evaluate the gradient where retained momentum would move the weights:

$$
u_t=\beta u_{t-1}+\nabla L(w_{t-1}-\eta\beta u_{t-1}),\qquad
w_t=w_{t-1}-\eta u_t.
$$

A moving-average momentum convention includes $(1-\beta)$ on the gradient term; keep conventions consistent.

**AdaGrad and RMSProp**

| Method | Squared-gradient memory $s_t$ | Consequence |
|---|---|---|
| AdaGrad | $s_t=s_{t-1}+g_t^2$ | The denominator never decreases, so effective step sizes can become very small. |
| RMSProp | $s_t=\beta s_{t-1}+(1-\beta)g_t^2$ | Old contributions fade; the denominator can rise or fall. |

Both use a parameterwise update of the form

$$
w_t=w_{t-1}-\eta\frac{g_t}{\sqrt{s_t}+\epsilon}.
$$

**Why divide?** Large historical squared gradients reduce the step relative to the current gradient. Squaring prevents sign cancellation; $\epsilon>0$ prevents division by zero.

**Adam — average direction divided by average scale**

Starting from $m_0=v_0=0$,

$$
\begin{aligned}
m_t&=\beta_1m_{t-1}+(1-\beta_1)g_t,\\
v_t&=\beta_2v_{t-1}+(1-\beta_2)g_t^2.
\end{aligned}
$$

Here $m_t$ remembers signed gradients; $v_t$ remembers their squared magnitudes.

**Why bias correction?** Zero initialization makes early averages too small. Correct by dividing out that effect:

$$
\hat m_t=\frac{m_t}{1-\beta_1^t},\qquad
\hat v_t=\frac{v_t}{1-\beta_2^t},\qquad
w_t=w_{t-1}-\eta\frac{\hat m_t}{\sqrt{\hat v_t}+\epsilon}.
$$

All products, squares and divisions above act separately on each parameter.

### Why a gradient can vanish through depth or time

Backpropagation multiplies local derivatives and weight matrices along a path. For eight scalar sigmoid stages with intervening weights equal to 1, each sigmoid derivative is at most $1/4$, so the activation-chain factor is at most

$$
(1/4)^8=1/65536\approx1.526\times10^{-5}.
$$

This is an illustrative bound for the stated path, not a bound for arbitrary network weights. Large weight products can instead amplify gradients. Repeated multiplication also occurs through the time steps of an unrolled RNN, even when it has only one recurrent layer.

ReLU has slope 1 for positive inputs, so repeated activations do not shrink gradients there. Inactive units have slope 0. Saturating units can shrink gradients even in shallow networks. Initialization and activation choice affect flow. Clipping limits exploding gradients.

**Optimization difficulties**

| Difficulty | Meaning | Useful response |
|---|---|---|
| Nonconvex loss | Different directions and starting points can lead to different solutions. | Choose initialization and learning-rate schedules carefully. |
| Saddle point | Some directions rise while others fall; the gradient may be small. | A small gradient alone does not prove a minimum. |
| Exploding gradients | Gradient magnitudes grow excessively. | Gradient clipping bounds their norm. |
| Vanishing gradients | Earlier layers or time steps receive very small gradients. | Suitable initialization, activations, shortcuts or gated recurrence can help. |

### Regularization and generalization

**Generalization:** performance on unseen data. **Overfitting:** fitting training-specific details that fail to generalize. **Regularization** reduces overfitting through constraints, penalties or changes to training.

| Training loss | Validation loss | Interpretation |
|---|---|---|
| High | High | Underfitting or unsuccessful optimization. |
| Falling | Falling | Both fit and validation performance are improving. |
| Falling | Rising | Warning of overfitting; consider the best earlier checkpoint. |

![Original slide comparing a linear, quadratic and highly oscillatory polynomial fit to the same data.](../Figures/slides/model-complexity-p005.png)

*A more flexible fit can lower training error while introducing sharp oscillations; held-out data are needed to assess generalization.*

**Weight penalties: fit the data without unnecessarily large weights**

$$
L_{\rm total}=L_{\rm data}+\text{penalty}.
$$

Weight penalties favor smaller-weight fits, discouraging excessive sensitivity to inputs.

| Method | Penalty or rule | Effect and reason |
|---|---|---|
| L1 | $\lambda\sum_i\lvert w_i\rvert$ | Can make weights exactly zero: a **sparse** solution uses fewer nonzero weights. |
| L2 | $\frac\lambda2\sum_iw_i^2$ | Large weights cost quadratically more; usually shrinks weights toward zero. |
| Elastic net | Combine L1 and L2 penalties. | Combines sparsity pressure with squared-weight shrinkage. |
| Max-norm | Cap a weight vector's norm. | Enforces a hard size limit rather than adding a loss penalty. |
| Early stopping | Restore the best validation checkpoint. | Avoids continuing after validation performance deteriorates. |
| Dropout | Randomly zero some activations during training. | Reduces reliance on particular activations occurring together. |
| Data augmentation | Create label-preserving input variations. | Teaches robustness to transformations the task should tolerate. |

- **Strength $\lambda$:** larger values impose a stronger penalty; too much can underfit. Choose using validation.
- **Why L2 shrinks weights:** its derivative adds $\lambda w$ to the gradient. Plain gradient descent gives $w'=(1-\eta\lambda)w-\eta\nabla L_{\rm data}$, showing the shrinkage term for an appropriately small step.
- **Formula conventions:** some materials use $\lambda/(2N)$ instead of $\lambda/2$. The factor $1/N$ can be absorbed into $\lambda$; use the stated definition when calculating a penalty. Biases are often excluded from weight penalties.

### Why L1 can give an exact zero

Consider one coefficient with data loss $\tfrac12(w-a)^2$. Adding an L2 penalty $\tfrac\lambda2w^2$ gives optimum $w^*=a/(1+\lambda)$: a nonzero $a$ stays nonzero for finite $\lambda$.

With L1 penalty $\lambda|w|$, the optimum is

$$
w^*=\operatorname{sign}(a)\max(|a|-\lambda,0).
$$

When $|a|\le\lambda$, the L1 optimum is exactly zero because the interval of possible penalty slopes at zero can balance the data-loss slope. This explains exact sparsity. Ordinary fixed-step subgradient descent can oscillate around zero, so exact zeros are not guaranteed merely by writing down a gradient update.

**Penalty calculation.**

> **Question** #ct2-2026-set-a #class #adapted
>
> Briefly discuss regularization techniques for deep neural networks.
>
> For a numerical comparison, use $w=(2,-1,0.5)$ and $\lambda=0.1$. Calculate the L1 penalty $\lambda\sum_i|w_i|$ and the L2 penalty $\frac{\lambda}{2}\sum_iw_i^2$.

**Solution**

Regularization improves generalization by limiting how much the model can fit training-specific details. **L1** penalizes absolute weights and can set some to zero. **L2** penalizes squared weights and shrinks them toward zero. **Dropout** randomly disables activations during training. **Early stopping** restores the best validation checkpoint. **Data augmentation** trains on label-preserving variations of the input.

| Penalty | Calculation | Result |
|---|---|---:|
| L1 | $0.1(2+1+0.5)$ | 0.35 |
| L2 | $(0.1/2)(2^2+(-1)^2+0.5^2)$ | 0.2625 |

**Result:** Add $0.35$ to the data loss for L1 or $0.2625$ for L2.

### Dropout

**Dropout** randomly zeros activations during training, reducing reliance on particular paths. Weights remain stored; dropped paths can return on later passes.

![Original dropout slide showing a base network and multiple subnetworks created by dropping units.](../Figures/slides/dropout-subnetworks-p026.png)

*Different masks select different subnetworks during training, all sharing the original learned parameters.*

**Inverted dropout.**  A mask value of 0 drops an activation; 1 keeps it. With drop probability $p$, each mask entry is 1 with probability $1-p$:

$$
\tilde a=\frac{m\odot a}{1-p}.
$$

**Why scale?** Keeping an activation with probability $1-p$ and dividing by $1-p$ preserves its expectation: $(1-p)a_i/(1-p)=a_i$.

**Training versus prediction:** use random masks and scaling during training; use all activations without extra scaling at inference. This is the inverted-dropout convention.

**Worked dropout mask.**

> **Question** #teacher-chat
>
> A layer has activations $a=(0.8,0.6,0.9,0.4)$, output weights $(1,2,1,-1)$ and bias $0.1$. Apply inverted dropout with mask $(1,0,1,0)$ and drop probability $0.5$. Find the new activations and compare the output score with the original.

**Solution**

1. **Mask:** $(1,0,1,0)\odot(0.8,0.6,0.9,0.4)=(0.8,0,0.9,0)$.
2. **Scale:** divide retained activations by $0.5$, giving $(1.6,0,1.8,0)$.
3. **Compare the output scores.** The original score is $0.8+2(0.6)+0.9-0.4+0.1=2.6$. With this mask, it is $1.6+1.8+0.1=3.5$.

**Result.** This mask raises the score from $2.6$ to $3.5$. A different mask can lower it.

### Early stopping

**Procedure:** evaluate on validation data, save the best checkpoint, and stop after a chosen number of checks without improvement (**patience**). Restore that best checkpoint. The test set does not select it.

**Worked checkpoint selection.**

> **Question** #class
>
> The validation losses by epoch are $(0.85,0.60,0.42,0.32,0.35,0.41,0.50)$. With validation every epoch and patience 2, when should training stop and which checkpoint should be restored?

**Solution**

| Epoch | Validation loss | Consecutive checks without improvement |
|---:|---:|---:|
| 1 | 0.85 | 0 |
| 2 | 0.60 | 0 |
| 3 | 0.42 | 0 |
| 4 | **0.32 — best** | 0 |
| 5 | 0.35 | 1 |
| 6 | 0.41 | 2 → stop |

**Result.** Stop after epoch 6 and restore epoch 4. The seventh loss is part of the supplied sequence, but training has already stopped under this rule.

**Other ways to improve generalization**

- **Augmentation:** use crops, shifts, flips or color changes only when they preserve the task's label. A horizontal flip may suit object recognition; some transformations change a digit's identity.
- **Transfer learning:** start from pretrained features, replace the output head for the new task, then fine-tune selected layers.
- **Multitask learning:** related tasks can share representations, giving each task additional training constraints.

## 6.3 Convolutional networks

A **CNN** detects local image patterns using small learned **filters** (kernels), reused across positions. A grayscale image has one **channel**; RGB has three. Stacked layers combine local features into larger patterns.

![CNN architecture: image, convolutional feature maps, pooling, flattening and a fully connected classifier.](../Figures/slides/cnn-architecture.png)

*Image → feature maps → pooling → flattening → classifier. ReLU usually follows convolution but is omitted in this figure.*

| Stage | What it does | Why it is used |
|---|---|---|
| Convolution | Slides a learned filter over local patches. | Detects the same feature at different positions using shared weights. |
| ReLU | Replaces negative responses by zero. | Adds nonlinearity so stacked layers can learn complex patterns. |
| Pooling | Summarizes a local region, often with its maximum. | Usually reduces spatial size and sensitivity to small shifts. |
| Flatten | Lists all remaining map entries as one vector. | Connects spatial features to a dense classifier; it does not discard entries. |
| Dense + softmax | Combines features into class scores, then probabilities. | Produces a class prediction. |

**What is learned?** Filter and dense-layer weights are learned; ReLU, pooling and flattening have no learned weights in this pipeline. Global average pooling can replace flattening by averaging each feature map.

**How one convolution output is calculated**

1. Place the filter over a local input patch.
2. Multiply matching entries and sum them across spatial positions and input channels.
3. Add the filter's bias, then slide to the next position.

The responses form a **feature map**. Each filter spans all input channels and produces one map; a large positive response indicates alignment with its learned pattern.

| Setting | Meaning | Effect |
|---|---|---|
| Stride | Number of positions moved per slide. | Larger strides sample fewer positions. |
| Padding | Values, often zeros, added around the border. | Controls output size and lets filters reach border regions. |
| Filter size | Spatial size of the patch being examined. | Sets the local region used by one output. |

![A local image patch is multiplied entry by entry by a filter and summed to form one output value.](../Figures/slides/cnn-local-filter.png)

*The illustrated patch gives $1+3+5+6+7+9=31$. Sliding the same filter across the image fills the output map.*

### Activation: transform each response

An **activation function** transforms a neuron's score. In a CNN, ReLU is usually applied separately to every feature-map entry. It changes values, **not the map's shape**.

Nonlinear activations keep stacked convolutional or dense layers from collapsing into one affine transformation.

| Activation | Rule | Effect and typical use |
|---|---|---|
| ReLU | $f(z)=\max(0,z)$ | Keep positive responses, zero negative ones; common in CNN hidden layers. |
| Leaky ReLU | $f(z)=\max(\alpha z,z)$, $0<\alpha<1$ | Keep a small negative-side slope so negative inputs can still pass a gradient. |
| Sigmoid | $f(z)=1/(1+e^{-z})$ | Output in $(0,1)$; useful for binary probabilities or for scoring multiple labels separately. |
| Tanh | $f(z)=\tanh(z)$ | Output in $(-1,1)$; used in recurrent hidden states. |
| Softmax | $p_k=e^{z_k}/\sum_j e^{z_j}$ | Transform a whole vector of class scores into probabilities summing to 1. |

**ReLU example — apply the rule entry by entry**

$$
\begin{bmatrix}-2&3\\1&-4\end{bmatrix}
\xrightarrow{\rm ReLU}
\begin{bmatrix}0&3\\1&0\end{bmatrix}.
$$

Leaky ReLU with $\alpha=0.1$ would replace $-2,-4$ by $-0.2,-0.4$. Sigmoid and tanh flatten at extreme scores (**saturation**), producing small gradients. ReLU has zero gradient on its negative side; a unit that stays there may stop learning.

### Pooling: summarize a window

**Pooling** replaces each local window by one summary value. Slide the window across **each channel separately**; standard pooling does not mix channels or learn filter weights.

1. Choose a window size, such as $2\times2$.
2. Take its maximum, mean or another summary.
3. Move by the chosen stride and repeat.

| Type | Operation | What it retains |
|---|---|---|
| Max pooling | Largest value in each window. | Strongest local response. |
| Average pooling | Mean of each window. | Average response across the region. |
| Min pooling | Smallest value in each window; less common in CNNs. | Weakest local response. |
| Global average pooling | Average the entire spatial map of each channel. | One value per channel; can replace flattening before classification. |
| Global max pooling | Maximum over each channel's whole map. | Its strongest response anywhere. |

**Why pool?** Reduce spatial size and later computation, while making responses less sensitive to small shifts. Pooling loses precise locations and detail; it does not guarantee translation invariance. Flattening, by comparison, only rearranges entries and discards none.

**Why this output-size rule?** Count the valid starting positions of the filter:

| Part | Reason |
|---|---|
| $H+2P$ | Padding adds $P$ positions on each side. |
| $H+2P-K_h$ | Travel available after the filter fits once. |
| Divide by stride $S$, round down | Count complete moves. |
| Add 1 | Include the first position before any move. |

**Output dimensions and parameter count**

For input height $H$, filter height $K_h$, padding $P$ per side and stride $S$, with unit dilation:

$$
H_{\rm out}=\left\lfloor\frac{H+2P-K_h}{S}\right\rfloor+1.
$$

Width follows the same rule. Each filter has $K_hK_wC_{\rm in}$ weights and one bias, so the layer learns $(K_hK_wC_{\rm in}+1)C_{\rm out}$ parameters.

| Stage | Example shape or count |
|---|---|
| Input | $32\times32\times3$ |
| Convolution | 16 filters, $3\times3$, stride 1, padding 1 → $32\times32\times16$ |
| Pooling | $2\times2$ window, stride 2 → $16\times16\times16$ |
| Flattening | 4,096 values |
| Learned convolution parameters | $(3\cdot3\cdot3+1)16=448$ |

### Worked example From image to class

> **Question** #ct2-2026-set-b #teacher-chat #adapted #class-like
>
> Explain how a CNN works step by step using the given image $I$ and filter $K$. Compute the convolution and ReLU maps with stride 1, zero bias and no padding. Apply $2\times2$ max and average pooling with stride 1. Flatten the max pool row by row and predict the class using dense weights $w_A=(0.5,0,0.5,0)$ and $w_B=(0,0,0.5,0.5)$, zero dense biases and softmax.
>
> **Given image and filter**
>
> $$
> I=\begin{bmatrix}1&1&1&0&0\\1&1&1&0&0\\1&1&1&0&0\\0&0&0&1&1\\0&0&0&1&1\end{bmatrix},\quad
> K=\begin{bmatrix}1&0&-1\\1&0&-1\\1&0&-1\end{bmatrix}.
> $$

**Solution**

**1. Convolve, then apply ReLU.** The first patch gives $(1-1)+(1-1)+(1-1)=0$. The next patch gives $(1-0)+(1-0)+(1-0)=3$. Continuing gives

$$
F=\begin{bmatrix}0&3&3\\0&1&1\\0&-1&-1\end{bmatrix}
\xrightarrow{\rm ReLU}
A=\begin{bmatrix}0&3&3\\0&1&1\\0&0&0\end{bmatrix}.
$$

**2. Pool and flatten.** Use a $2\times2$ window, stride 1 and no padding. The first window is $\begin{bmatrix}0&3\\0&1\end{bmatrix}$:

- **Max:** $\max(0,3,0,1)=3$.
- **Average:** $(0+3+0+1)/4=1$.

Move one position at a time to fill each pooled map:

| Operation | Output |
|---|---|
| Max pooling | $\begin{bmatrix}3&3\\1&1\end{bmatrix}$ |
| Average pooling | $\begin{bmatrix}1&2\\0.25&0.5\end{bmatrix}$ |
| Row-major flattening of max pool | $q=(3,3,1,1)$ |

The $3\times3$ ReLU map has two valid window starts per axis at stride 1: positions 0 and 1. At stride 2 there is only the start at 0 on each axis, giving a single maximum of 3. The given dense layer expects four inputs, so it applies to the stride-1 result. Flattening lists those four values in order, keeping the positions aligned with the dense weights.

A dense layer produces class scores (**logits**). Softmax normalizes them into probabilities:

$$
P(k)=\frac{e^{z_k}}{\sum_j e^{z_j}}.
$$

The largest logit gives the largest probability and the predicted class.

**3. Dense layer and prediction.** Dot each weight vector with $q=(3,3,1,1)$. Class A reads pooled entries 1 and 3, so $z_A=0.5(3)+0.5(1)=2$. Class B reads entries 3 and 4, so $z_B=0.5(1)+0.5(1)=1$. Softmax uses both logits in the denominator, giving $P(A)=e^2/(e^2+e^1)$.

| Class | Weights | Logit | Softmax probability |
|---|---|---:|---:|
| A | $(0.5,0,0.5,0)$ | 2 | 0.7311 |
| B | $(0,0,0.5,0.5)$ | 1 | 0.2689 |

**Result:** the prediction is **A**. The convolution filter detects a brightness transition; reversing its sign reverses the response.

### CNN design choices

The sliding operation is technically cross-correlation. Pooling or strided convolution reduces spatial resolution.

| Architecture | Design |
|---|---|
| LeNet and AlexNet | LeNet illustrates convolution, subsampling, and a classifier for digits. AlexNet scales the pattern to larger images and uses ReLU and dropout. |
| VGG | Repeats small $3\times3$ kernels to build a larger receptive field through depth. |
| Inception or GoogLeNet | Runs parallel operations at different spatial scales. $1\times1$ convolutions can reduce channel cost. |
| ResNet | Learns a residual $F(x)$ and adds a shortcut, $y=x+F(x)$, when dimensions match. Use a projection if the shortcut needs a different shape. |

Resize and normalize images before passing them to the network. Use augmentation on training images and compare accuracy, parameter count, and inference cost during model selection.

### Backpropagation through convolution, pooling and flattening

```text
Loss gradient
     |
     v
Undo flatten --> Pool backward --> Convolution backward
restore shape    route/distribute   sum shared-weight contributions
```

*Read the diagram:* Reverse the forward operations. Pooling has no learned weights but still transmits gradients.

Convolution reuses each kernel weight across positions, so add the gradient contributions from every window that used it. An input pixel may appear in several windows too. Its gradient adds the contributions from each of those uses.

| Operation | Backward rule |
|---|---|
| Flatten | Reshape the upstream gradient to the original feature-map shape |
| Max pool with a unique maximum | Send the upstream gradient to the selected maximum; other entries receive zero |
| Average pool over $m$ entries | Send $1/m$ of the upstream gradient to each entry |
| Overlapping windows | Add contributions at entries used by more than one window |

Max-pool ties need a declared subgradient convention. Pooling can transmit gradients despite having no trainable weights. A ReLU between operations adds its own derivative mask.

## 6.4 Recurrent and recursive networks

An **RNN** combines each input with a running summary, its **hidden state**. This makes predictions depend on order and context: “good” can differ from “not good”.

![MIT slide showing an RNN unrolled over successive inputs with shared recurrent and input weights.](../Figures/slides/rnn-unfolding-p027.png)

*The slide labels hidden states $s$, input weights $W$ and recurrent weights $U$; these correspond to $h$, $W_x$ and $W_h$ in the equations here.*

**One time step: combine the new input with the running context**

$$
h_t=\tanh\bigl(\underbrace{W_xx_t}_{\text{current input}}+
\underbrace{W_hh_{t-1}}_{\text{previous context}}+b_h\bigr).
$$

| Part | Role |
|---|---|
| $x_t$ | Current input, such as a word represented numerically. |
| $h_{t-1}$ | Summary carried from earlier inputs. |
| $W_x$ and $W_h$ | Learned rules for combining new input and old context. The same rules are reused at every step. |
| $\tanh$ | A nonlinear activation that keeps each hidden-state value between $-1$ and $1$. |

**Prediction:** an output layer maps $h_t$ to scores or probabilities, e.g. $\operatorname{softmax}(W_yh_t+b_y)$. Below, use the scalar output $\sigma(2h_t)$, where $\sigma(z)=1/(1+e^{-z})$.

**Unrolling** draws the same cell at successive time steps; weights remain shared.

**BPTT** backpropagates through the unrolled graph, adding gradient contributions from every use of each shared weight:

```text
x1          x2          x3
| W_x       | W_x       | W_x
v           v           v
h1 --W_h--> h2 --W_h--> h3    forward states

h1 <------- h2 <------- h3    backward gradients
```

Each use of a shared weight in the unrolled graph contributes to its gradient. For a two-step recurrence $h_t=wx_t+uh_{t-1}$ with loss only at step 2, changing $w$ affects $h_2$ directly through $wx_2$ and indirectly through $h_1$. Add both contributions before applying the update.

**Why long sequences are difficult**

| During backward propagation | Consequence |
|---|---|
| Repeated derivatives have small magnitudes | Gradients can vanish; distant inputs receive weak learning signals. |
| Repeated derivatives amplify magnitudes | Gradients can explode; updates become unstable. |
| Clip large gradient norms | Limits exploding gradients; it does not solve vanishing gradients. |
| Truncate BPTT | Backpropagates through a limited time window to reduce cost; earlier state may still be carried forward. |

### Worked example Context changes the prediction

> **Question** #lecture-24 #teacher-chat
>
> Use $h_t=\tanh(x_t+0.8h_{t-1})$ and output $\sigma(2h_t)$, starting at $h_0=0$. Encode “not” as $-1$ and “good” as 0.3. Find the output for “not good” and compare it with “good” alone.

**Solution**

1. **Process “not”:** $h_1=\tanh(-1)=-0.76159$.
2. **Process “good” with context:** $h_2=\tanh(0.3+0.8(-0.76159))=-0.29978$.
3. **Predict:** $\sigma(2h_2)=0.35445$.

**Result:** “good” alone gives $\sigma(2\tanh(0.3))=0.64167$. The previous state changes the prediction. These inputs and weights are chosen to illustrate context dependence.

**Sequence modeling**

- **Next-word prediction:** learned scores $z=W_yh_t+b_y$ pass through softmax over the vocabulary. Context can make a completion after “a cup of” more likely; it is not a hard-coded allowed-word list.
- **Input representation:** one-hot vectors identify vocabulary entries but do not themselves encode meaning.
- **Depth versus time:** unrolled time steps reuse weights; stacked recurrent layers are a separate design choice.
- **Bidirectional context:** both directions are available for a known sequence. Causal generation cannot use unavailable future tokens.

![A CNN encodes an image and an RNN generates the caption one word at a time.](../Figures/slides/rnn-caption-generation.png)

*The CNN supplies image features. The RNN carries context forward to predict “straw”, then “hat”, then END; each generated word becomes the next input during generation.*

### Recursive composition

| Recurrent network | Recursive network |
|---|---|
| Combines previous state with the next input. | Combines child representations into a parent. |
| Follows sequence order. | Follows a tree, such as a sentence parse tree. |
| Shares a rule across time steps. | Shares a rule across tree nodes. |

```text
       h_root
       /    \
     h_P    h_3
    /   \
  h_L   h_R
```

### Sequence outputs and gated recurrence

| Output pattern | Example |
|---|---|
| One input to a sequence | Image captioning |
| A sequence to one output | Sentiment classification |
| One output per input step | Token tagging |
| Input and output sequences of different lengths | Translation with an encoder and decoder |

Next-token training compares vocabulary probabilities with the observed next token. During generation, the chosen token becomes the next input.

For a one-hot token vector $x_t=e_j$, entry $j$ is 1 and the rest are zero. Multiplying by $W_x$ selects column $j$. For example, in vocabulary order (Riya, drinks, tea, coffee, water), tea selects column 3. If that column is $(0.8,0.2)^T$, its input contribution is exactly $(0.8,0.2)^T$. Add $W_hh_{t-1}$ and the bias before applying the hidden activation.

**Worked next-word prediction.**

> **Question** #lecture-24 #adapted #class-like
>
> After reading “Riya drinks a cup of”, a toy RNN gives scores $(2.0,1.4,0.5)$ for tea, coffee and water. Find their probabilities and the most likely next word.

**Solution**

The final hidden state represents the preceding words. The output layer turns that state into the given scores. Softmax divides each exponential by the same total. For tea, this is $e^2/(e^2+e^{1.4}+e^{0.5})\approx0.5644$.

**Result:** Tea $0.5644$, coffee $0.3097$, and water $0.1259$. Tea has the largest probability. This toy vocabulary has three outputs. A language model with a larger vocabulary includes a score for each of its output tokens.

An **LSTM** adds a cell-memory path $c_t$ with learned **gates** controlling retention, writing and output. A gate near 0 blocks information; near 1 passes it.

At time $t$, the current input $x_t$ and previous hidden state $h_{t-1}$ feed all three gates and the candidate memory. Each has its own weights and bias. A sigmoid gives each gate a value between 0 and 1. A tanh gives the candidate memory its signed value.

~~~text
Old cell memory ── × forget gate ──┐
                                   ├─ add ──→ New cell memory
Candidate memory ── × input gate ──┘                   │
                                                      tanh
                                                       │
                                              × output gate
                                                       │
                                                       ▼
                                                New hidden state
~~~

The new cell memory carries forward to the next step. The hidden state also goes to the next step and can be read by the output layer. In the equations, $\odot$ multiplies corresponding coordinates.

$$
c_t=f_t\odot c_{t-1}+i_t\odot\tilde c_t,\qquad
h_t=o_t\odot\tanh(c_t).
$$

| Component | Role |
|---|---|
| LSTM forget gate $f_t$ | **Keep:** choose how much previous memory remains. |
| LSTM input gate $i_t$ and candidate $\tilde c_t$ | **Write:** select how much proposed new information is added. |
| LSTM output gate $o_t$ | **Expose:** control which memory information becomes the hidden output. |
| GRU | Uses reset and update gates with a single recurrent state. |
| Truncated BPTT | Limits how far gradients are propagated through a long sequence, even if state is carried forward. |
| Recursive network | Uses the same composition rule across tree nodes, such as combining child phrases into a parent phrase. |

The additive cell path can preserve memory and gradients across steps when the forget gate stays near 1.

**Character-level modeling** predicts one character at a time. An $n$-gram sees a fixed window. An RNN can learn to retain earlier context. Measure held-out next-character loss. Cell-activation plots can suggest sensitivity to quotes or brackets.

### Related representation and generative models

| Topic | Core idea |
|---|---|
| PCA, manifolds, and metric learning | PCA projects onto high-variance axes. Isomap approximates distances along a neighborhood graph, and methods such as LLE preserve local relationships. Metric learning trains a distance or representation to reflect useful similarity. |
| Spatial transformer | Predicts a spatial transform inside a model and resamples a feature map so the network can learn alignment. |
| Generative versus discriminative | A discriminative model predicts labels from inputs. A generative model describes how inputs are distributed and may generate new samples. |
| Generative adversarial network (GAN) | The generator transforms latent noise into samples. The discriminator learns to distinguish generated from real samples. Conditioning can guide generation, while mode collapse occurs when the generator covers too few types of samples. |
| Autoencoder and GAN hybrids | A reconstruction objective links a code to a specific input. An adversarial objective can encourage more realistic outputs or regularize latent codes. |
| Other examples | ImageNet supplies labeled images for benchmarking and pretraining. Word2Vec learns distributional word vectors. WaveNet generates audio with causal convolutions. CNNs can also predict keypoint locations, such as joints. |

More RNN time steps increase computation. Parameter count stays fixed because the same weights are reused.

## Exercises

- **6A.** For 130 examples and batch size 32, find updates per epoch when the partial batch is kept. For validation losses $0.70,0.60,0.50,0.52,0.57$, select a checkpoint. #chapter-practice
- **6B.** For a $28\times28\times1$ input and eight $3\times3$ filters with stride 1, no padding, and one bias per filter, find the output shape and parameter count. #chapter-practice
- **6C.** Explain how two identical current inputs can produce different RNN outputs, and how a tree-structured recursive model differs. #chapter-practice
- **6D.** With data $(1,2),(2,4),(3,6)$ in that order, train $\hat y=wx$ for one epoch from $w_0=0$ at learning rate $0.1$ with loss $\frac12(wx-y)^2$. Compare batch gradient descent, SGD, and mini-batches of sizes 2 then 1. Average each batch’s gradients and show each intermediate gradient. #chapter-practice
- **6E.** Use a $5\times5$ image with rows $(11100,11100,11100,00011,00011)$, where each digit is a pixel, and a $3\times3$ filter with every row $(1,0,-1)$. Convolve with stride 1, zero bias and no padding, then apply ReLU and $2\times2$ max pooling at stride 1. Flatten row by row and apply a zero-bias dense layer with weights $(0.5,0,0.5,0)$ for A and $(0,0,0.5,0.5)$ for B, followed by softmax. Repeat the pooling at stride 2. #chapter-practice
- **6F.** Draw the flow from two child phrases to a parent, then from that parent and a third child to the root. Explain how this differs from unrolling an RNN. #chapter-practice

## Answers

| Exercise | Answer |
|---|---|
| 6A | Four full batches use $4(32)=128$ examples, and the remaining two form a fifth batch. Restore epoch 3, which has the lowest validation loss. |
| 6B | The output is $26\times26\times8$. There are $(3\cdot3+1)\cdot8=80$ parameters. |
| 6C | $W_hh_{t-1}$ contributes to the new hidden state. A recursive network combines children of a tree node instead of advancing through one time index. |
| 6D | Final weights: BGD $0.93333$, SGD $1.892$, mini-batch $1.85$. |
| 6E | Stride-1 max pool has rows $(3,3),(1,1)$; flattened $(3,3,1,1)$; softmax $(0.73106,0.26894)$. Stride-2 max pool is a single value 3. |
| 6F | Combine the two sibling vectors first, then reuse the same composition rule at the root. A recurrent chain combines the previous state and the current input in time order. |

---

[← Chapter 5](../05%20-%20Probabilistic%20Networks/Probabilistic%20Networks.md) · [Contents](../readme.md) · [Chapter 7 →](../07%20-%20Classification%20and%20Clustering/Classification%20and%20Clustering.md)
