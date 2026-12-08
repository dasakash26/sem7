# Chapter 4, Part 1. Feedforward Networks

[Contents](../../readme.md)

[[#4.1 Risk, prediction, and loss|Risk and loss]] · [[#4.2 Forward pass and backpropagation|Backpropagation]] · [[#Exercises]]

## 4.1 Risk, prediction, and loss

Training reduces prediction loss. In calculations, check whether the loss sums or averages examples and whether squared error includes a factor of one half.

Backpropagation tells hidden units how their parameters affect the loss even though only the output has a target.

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
| Multiple labels can be true | One sigmoid per label | Sum or mean of binary cross-entropies |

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

For half-squared error, $\partial L/\partial\hat y=\hat y-y$, then the sigmoid contributes $\hat y(1-\hat y)$. For BCE, differentiating the two log terms first gives $(\hat y-y)/[\hat y(1-\hat y)]$. Multiplying by the sigmoid derivative cancels the denominator. In softmax, changing one score affects all class probabilities, so its derivative depends on the whole output vector.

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

> **Question** #ct1-2026-set-a #adapted
>
> Define a feedforward neural network. What is the purpose of backpropagation?
>
> For input $x=1$, use one sigmoid hidden unit and one sigmoid output unit. Both weights start at 1 and both biases at 0. For target 1 and binary cross-entropy loss, calculate the forward pass, gradients, and one simultaneous update at $\eta=0.1$.

**Solution**

A feedforward network passes values from inputs through successive layers to outputs without feedback loops. Backpropagation uses the chain rule to find how each parameter affects the loss, giving the gradients an optimizer uses.

Use the forward-pass weights for every backward derivative:

| Step | Calculation |
| --- | --- |
| Forward | $h=\sigma(1)\approx0.7311$, $\hat y=\sigma(h)\approx0.6750$, $L=-\ln\hat y\approx0.3930$ |
| Output delta | $\delta_o=0.6750-1\approx-0.3250$ |
| Hidden delta | $\delta_h=1\cdot\delta_o h(1-h)\approx-0.0639$ |
| Output weight and bias gradients | $\delta_o h=(-0.3250)(0.7311)\approx-0.2376$ and $\delta_o\approx-0.3250$ |
| Hidden weight and bias gradients | $\delta_h x=(-0.0639)(1)\approx-0.0639$ and $\delta_h\approx-0.0639$ |
| Update output parameters | $w_o\gets1-0.1(-0.2376)\approx1.0238$, $b_o\gets0-0.1(-0.3250)=0.0325$ |
| Update hidden parameters | $w_h\gets1-0.1(-0.0639)\approx1.0064$, $b_h\gets0-0.1(-0.0639)\approx0.0064$ |

**Result:** hidden/output weights are approximately $1.0064,1.0238$, and their biases are $0.0064,0.0325$.

**Two passes through one calculation**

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

### Why initialization must break symmetry

If two hidden units start with identical incoming and outgoing parameters, they can receive identical gradients and continue learning the same feature. Small independently initialized weights let them specialize. Xavier and He schemes also control signal scale, reducing the tendency of activations or gradients to vanish or explode.

For independent, zero-mean weights, independent of approximately centered inputs, a linear unit with $n_{\rm in}$ inputs of comparable variance has roughly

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

Store $B$ examples as columns of $X$. The layer computes $Z=WX+b\mathbf{1}^T$, adding the same bias to each column. With examples as rows, use $Z_{\rm rows}=X_{\rm rows}W^T+\mathbf{1}b^T$. For delta columns $D$, mean batch gradients are $DX^T/B$ for weights and $D\mathbf{1}/B$ for biases.

Automatic differentiation stores the computation graph and computes all parameter gradients of a scalar loss in one backward pass. Check a hand-derived gradient with $[L(w+\epsilon)-L(w-\epsilon)]/(2\epsilon)$, holding the input and other model state fixed.

### Loss and training choices

| Choice | Effect |
| --- | --- |
| MSE versus MAE | Squared error emphasizes large residuals and yields the conditional mean as the ideal point prediction. Absolute error emphasizes typical size and yields a conditional median. |
| Learning rate | A small step may be slow. A large step can overshoot or diverge. Plot train and validation loss before adjusting it. |
| Saturating activations | Large positive or negative sigmoid scores give small derivatives. Many such layers can attenuate gradients. ReLU-like units and suitable initialization help. |
| Model selection | Compare depth, width, regularization, and stopping time using validation. Reserve the test set for final evaluation. |

### Feedforward models for text

An **embedding lookup** selects a token’s learned vector. Mean pooling averages vectors. Max pooling keeps each coordinate’s largest value. Both lose token order. Concatenating $m$ vectors of dimension $d_e$ preserves position and gives size $m d_e$. Use a fixed window or pad and truncate.

For next-word prediction, concatenate the embeddings from a fixed context, score vocabulary items, and apply cross-entropy for the actual next word. Backpropagation can update the embeddings as well as the network weights.

The output softmax covers document classes for text classification and vocabulary items for next-token prediction. Pad and mask variable-length examples when batching.

## Exercises

- **4A.** With one input and one sigmoid output, $x=2,w=b=0,y=1$, find the BCE loss and one update at $\eta=0.1$. #chapter-practice
- **4D.** Use $x=1$, target $y=1$, one sigmoid hidden unit and one sigmoid output unit, both weights 1 and both biases 0. With half-squared error $\tfrac12(\hat y-y)^2$, calculate the output delta and both weight gradients. #chapter-practice
- **4E.** Find the parameters in a dense layer from 3 inputs to 2 outputs, including biases. #chapter-practice

## Answers

| Exercise | Answer |
| --- | --- |
| 4A | $\hat y=0.5$, $L=\ln2\approx0.6931$. Gradients are $-1$ and $-0.5$, giving $w'=0.1,b'=0.05$. |
| 4D | Output delta $\approx-0.07128$; output-weight gradient $\approx-0.05211$ and hidden-weight gradient $\approx-0.01402$. |
| 4E | Six weights and two biases: eight parameters. |

---

[← Chapter 3](../../03%20-%20Neural%20Networks/Neural%20Networks.md) · [Contents](../../readme.md) · [Graphical Models →](../Graphical%20Models/Graphical%20Models.md)
