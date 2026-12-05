# Chapter 4, Part 1. Feedforward Networks

[Contents](../../readme.md)

[Risk and loss](#41-risk-prediction-and-loss) · [Backpropagation](#42-forward-pass-and-backpropagation) · [Exercises](#exercises)

## 4.1 Risk, prediction, and loss

A network fits parameters by reducing a loss calculated on its predictions. When doing a numerical, state whether the loss sums or averages examples and whether squared error includes a factor of one half.

A multilayer network must learn hidden features even though only the final target is supplied. Training first measures output error, then traces how each parameter contributed to it.

- **Prediction:** the forward pass applies the current weights.
- **Learning objective:** a loss assigns a cost to errors.
- **Backpropagation:** the chain rule computes the effect of parameter changes.
- **Optimization:** an update uses those derivatives to reduce the objective.

![Feedforward network with input, hidden and output layers.](../../Figures/slides/feedforward-layers.png)

*Signals move forward for prediction; training later propagates derivatives backward through the same connections.*

An individual example contributes loss $\ell(f_\theta(x),y)$. **Empirical risk** averages it over training data, $\hat R(\theta)=n^{-1}\sum_i\ell(f_\theta(x_i),y_i)$. **Population risk** is the expected loss on the target distribution. Training may minimize $\hat R(\theta)+\lambda\Omega(\theta)$, where $\Omega$ penalizes model complexity.

**Why average?** One example may be unrepresentative. Average observed losses to estimate the task objective; regularization discourages overfitting that sample.

| Task | Output | Typical loss |
| --- | --- | --- |
| Regression | Linear output | Squared error |
| Binary classification | Sigmoid | Binary cross-entropy |
| One of several classes | Softmax | Categorical cross-entropy |
| Multiple independent labels | One sigmoid per label | Sum or mean of binary cross-entropies |

For a single binary target, use $L=-[y\ln\hat y+(1-y)\ln(1-\hat y)]$. For a multiclass logit vector $z$, use $\hat y_k=e^{z_k}/\sum_j e^{z_j}$. In numerical calculations, subtract the largest logit before exponentiating. This preserves the probabilities.

With a one-hot target, categorical cross-entropy is $-\ln \hat y_k$ for the true class $k$. Use the loss and reduction stated in the question. Half-squared error simplifies its derivative, while mean squared error divides by the number of terms.

**Gradient descent.** If increasing a weight would increase the loss, its derivative is positive and subtracting a small multiple lowers that weight. The learning rate controls the step size.

## 4.2 Forward pass and backpropagation

```text
FORWARD:   Input --> Hidden activations --> Prediction --> Loss
                         ^                     ^           |
                         |                     |           |
BACKWARD:                +---- chain rule ------+-----------+

Accumulate parameter gradients, then apply the optimizer update.
```

*Read the diagram:* Forward propagation computes values; backward propagation carries sensitivities through the stored computation.

A **delta** is the loss derivative with respect to a neuron's pre-activation score. Backpropagation computes deltas from output to input, multiplying by local sensitivities and adding contributions from outgoing paths.

Use one column for an example. For $d$ input features, $m$ hidden units and $k$ outputs, $W_h$ has shape $m\times d$ and $W_o$ has shape $k\times m$. Each row contains the incoming weights for one receiving unit.

$$
\begin{aligned}
z_h&=W_hx+b_h, & h&=g(z_h),\\
z_o&=W_oh+b_o, & \hat y&=g_o(z_o).
\end{aligned}
$$

Here $z_h$ and $z_o$ are the scores before activation, $h$ is the hidden output, and $g$ and $g_o$ are the hidden and output activations. The output may be a single value or a vector.

**Output delta depends on the loss**

| Output and loss | Delta |
|---|---|
| Sigmoid with BCE | $\hat y-y$ |
| Softmax with categorical cross-entropy | $\hat y-y$ |
| Sigmoid with half-squared error | $(\hat y-y)\hat y(1-\hat y)$ |

For half-squared error, the chain rule multiplies the residual by the sigmoid derivative. With BCE, factors from its logarithms cancel the sigmoid factors. Softmax has a coupled Jacobian, so the elementwise sigmoid rule does not apply to an arbitrary softmax loss.

$$
\begin{aligned}
\delta_h&=(W_o^T\delta_o)\odot g'(z_h),\\
\nabla_{W_o}L&=\delta_oh^T, & \nabla_{W_h}L&=\delta_hx^T.
\end{aligned}
$$

**Read the backward equations**

| Operation | Reason |
|---|---|
| $W_o^T\delta_o$ | Add downstream error contributions, weighted by each connection's influence. |
| Multiply by $g'(z_h)$ | Account for how changing the hidden score changes its activation. |
| $\delta_oh^T$ or $\delta_hx^T$ | A connection's gradient is its receiving neuron's delta times its input. |
| Bias gradient = delta | A bias changes its score directly, with derivative 1. |

The symbol $\odot$ means entrywise multiplication. An outer product such as $\delta_oh^T$ collects every output–input gradient into the weight matrix.

The bias gradients are the corresponding deltas. Calculate all deltas using the forward-pass weights. Then subtract $\eta$ times each gradient. For a mean batch loss, average the example gradients.

**Worked example.**

> **Question**
>
> A network has input $x=1$, one sigmoid hidden unit and one sigmoid output unit. Both weights initially equal 1 and both biases are zero. For target 1 and BCE loss, calculate the forward pass, gradients, and one simultaneous update at $\eta=0.1$.

**Solution**

Use the forward-pass weights for every backward derivative:

| Step | Calculation |
| --- | --- |
| Forward | $h=\sigma(1)\approx0.7311$, $\hat y=\sigma(h)\approx0.6750$, $L=-\ln\hat y\approx0.3930$ |
| Output delta | $\delta_o=0.6750-1\approx-0.3250$ |
| Hidden delta | $\delta_h=1\cdot\delta_o h(1-h)\approx-0.0639$ |
| Weight gradients | $\delta_oh\approx-0.2376$ and $\delta_hx\approx-0.0639$ |
| Update at $\eta=0.1$ | Output and hidden weights become $1.0238$ and $1.0064$. Their biases become $0.0325$ and $0.0064$ |

**Result:** hidden/output weights are approximately $1.0064,1.0238$, and their biases are $0.0064,0.0325$.

**Two passes through one calculation.** The backward pass uses the weights from the forward pass.

```text
Forward values
x = 1 -> h = 0.7311 -> y_hat = 0.6750 -> loss = 0.3930

Backward derivatives with respect to pre-activations
hidden delta = -0.0639 <- output delta = -0.3250 <- loss
```

### The chain rule in a deeper network

For layer $\ell$, let $z^\ell=W^\ell a^{\ell-1}+b^\ell$ and $a^\ell=g_\ell(z^\ell)$. Backpropagation first computes the output derivative, then repeats the same local rule from the final hidden layer back to the first:

$$
\delta^\ell=\big((W^{\ell+1})^T\delta^{\ell+1}\big)\odot g'_\ell(z^\ell).
$$

- **Forward pass:** Store activations and pre-activations that the derivative will need.
- **Backward pass:** Multiply the upstream derivative by the local derivative. At a value used by several branches, add the contributions from those branches.
- **Parameter update:** Use $\delta^\ell(a^{\ell-1})^T$ for the weight gradient and $\delta^\ell$ for the bias gradient. Apply the update after all gradients are computed.

For a sigmoid output with half-squared error, the worked example above has $\delta_o\approx-0.0713$ because the loss derivative includes $\hat y(1-\hat y)$. With binary cross-entropy it is about $-0.3250$. The forward prediction is identical in the two cases.

### Add gradients when a value feeds two branches

Backpropagation multiplies derivatives along each path and adds contributions from paths that meet. For the graph $h=wx$, $a=2h$, $c=3h$, $s=a+c$ and $L=\frac12(s-y)^2$,

$$
\frac{\partial L}{\partial h}
=\frac{\partial L}{\partial s}
\left(\frac{\partial s}{\partial a}\frac{\partial a}{\partial h}
+\frac{\partial s}{\partial c}\frac{\partial c}{\partial h}\right)
=(s-y)(2+3).
$$

With $x=1,w=1,y=0$, the forward pass gives $h=1,s=5,L=12.5$. Then $\partial L/\partial h=25$ and $\partial L/\partial w=25x=25$. At $\eta=0.01$, $w'=0.75$ and the new loss is $\frac12(3.75)^2=7.03125$.

Compute the complete backward pass using the forward pass's parameter values before updating them. Overwriting a weight halfway through changes later derivatives to a different computation.

### Why initialization must break symmetry

If two hidden units start with identical incoming and outgoing parameters, they can receive identical gradients and continue learning the same feature. Small independently initialized weights let them specialize. Xavier and He schemes also control signal scale, reducing the tendency of activations or gradients to vanish or explode.

For independent, zero-mean weights and approximately independent inputs, a linear unit with $n_{\rm in}$ inputs has roughly

$$
\operatorname{Var}(z)\approx n_{\rm in}\operatorname{Var}(w)\operatorname{Var}(a).
$$

This motivates scaling the weight variance with layer width:

| Scheme | Common variance choice | Typical activation |
|---|---|---|
| Xavier/Glorot | $2/(n_{\rm in}+n_{\rm out})$ | Tanh-like activations |
| He, fan-in form | $2/n_{\rm in}$ | ReLU |

For $n_{\rm in}=4,n_{\rm out}=2$, these give standard deviations $\sqrt{1/3}\approx0.577$ and $\sqrt{1/2}\approx0.707$. Use the square root of the variance when a random-number generator expects a standard deviation. These are approximate signal-scale arguments, not convergence guarantees.

Identical hidden units lose the capacity to learn different features; that does **not** imply every such network is a linear function. A single nonlinear hidden feature can remain nonlinear. Zero biases can also be acceptable when independently initialized weights already break symmetry.

**Validation and regularization.** Training chooses parameters; validation chooses architecture, penalty strength and stopping time. A penalty is part of the training objective, while early stopping selects an earlier checkpoint. Test data are reserved for the final estimate.

### From one example to a batch

A layer with $d_{\mathrm{in}}$ inputs and $d_{\mathrm{out}}$ units has $d_{\mathrm{in}}d_{\mathrm{out}}$ weights and $d_{\mathrm{out}}$ biases. A fully connected $5\to3\to3$ network therefore has $15+9=24$ weights and $3+3=6$ biases.

With $B$ examples as columns of $X$, the layer computes $Z=WX+b\mathbf{1}^T$, adding the same bias to each column. Some slides put examples in rows instead. The equivalent expression is $Z_{\rm rows}=X_{\rm rows}W^T+\mathbf{1}b^T$. If the columns of $D$ are the examples' deltas, mean batch gradients are $DX^T/B$ for the weights and $D\mathbf{1}/B$ for the biases. Compute every example gradient with the same current weights.

Xavier scaling is common for tanh-like activations; He scaling suits ReLU. Chapter 6 develops optimization and regularization with worked examples.

**Worked example Chain rule.**

> **Question**
>
> For $f=(x_1+x_2)x_3-x_4$ at $(x_1,x_2,x_3,x_4)=(2,3,4,1)$, calculate the value and gradient.

**Solution**

1. **Forward:** $u=x_1+x_2=5$, $v=ux_3=20$, $f=v-x_4=19$.
2. **Backward through multiplication:** $\partial f/\partial v=1$, $\partial f/\partial u=x_3=4$, $\partial f/\partial x_3=u=5$.
3. **Backward through addition/subtraction:** $\partial u/\partial x_1=\partial u/\partial x_2=1$ and $\partial f/\partial x_4=-1$.

**Result:** $f=19$ and $\nabla f=(4,4,5,-1)$.

Automatic differentiation stores a computation graph and applies these rules in reverse. It can compute gradients for a scalar loss with respect to many parameters in one backward pass. A finite-difference check, such as $[L(w+\epsilon)-L(w-\epsilon)]/(2\epsilon)$, can catch an incorrect hand-derived gradient. Check with the same input and model state in both loss evaluations.

### Loss and training choices

| Choice | Effect |
| --- | --- |
| MSE versus MAE | Squared error emphasizes large residuals and yields the conditional mean as the ideal point prediction. Absolute error emphasizes typical size and yields a conditional median. |
| Learning rate | A small step may be slow. A large step can overshoot or diverge. Plot train and validation loss before adjusting it. |
| Saturating activations | Large positive or negative sigmoid scores give small derivatives. Many such layers can attenuate gradients. ReLU-like units and suitable initialization help. |
| Model selection | Compare depth, width, regularization, and stopping time using validation. Reserve the test set for final evaluation. |

### Feedforward models for text

An **embedding** is a learned vector for a vocabulary item. An embedding lookup selects its row from the embedding matrix. Mean pooling averages token vectors and max pooling keeps the strongest value in each coordinate. Both discard token order. Concatenating $m$ token vectors keeps their positions and gives an input of size $m d_e$ for embedding dimension $d_e$. It requires a fixed window or a padding and truncation rule.

**Worked application Next-word prediction.**

> **Question**
>
> Describe how a feedforward model can learn to predict “fish” from the context “for all the”.

**Solution**

1. Look up and concatenate the three context embeddings.
2. Run the network to obtain vocabulary logits and apply softmax.
3. Use loss $-\ln P(\text{fish}\mid\text{for all the})$.
4. Backpropagate into both network weights and embeddings. Slide the context window to create more training examples.

**Result:** The target is a vocabulary item, rather than a document class.

For text classification, pass a pooled or concatenated embedding through the same hidden layers and predict a document label instead of the next token. The softmax operates over classes in one case and over vocabulary items in the other. Padding and masking matter when batching examples of different lengths.

## Exercises

- **4A.** With one input and one sigmoid output, $x=2,w=b=0,y=1$, find the BCE loss and one update at $\eta=0.1$.
- **4D.** In the scalar worked example, replace BCE by half-squared error. Recompute the output delta and both weight gradients.
- **4E.** Find the parameters in a dense layer from 3 inputs to 2 outputs, including biases.

## Answers

| Exercise | Answer |
| --- | --- |
| 4A | $\hat y=0.5$, $L=\ln2\approx0.6931$. Gradients are $-1$ and $-0.5$, giving $w'=0.1,b'=0.05$. |
| 4D | Output delta $\approx-0.07128$; output-weight gradient $\approx-0.05211$ and hidden-weight gradient $\approx-0.01402$. |
| 4E | Six weights and two biases: eight parameters. |

---

[← Chapter 3](../../03%20-%20Neural%20Networks/Neural%20Networks.md) · [Contents](../../readme.md) · [Graphical Models →](../Graphical%20Models/Graphical%20Models.md)
