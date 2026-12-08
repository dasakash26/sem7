# Chapter 3. Artificial Neural Networks

[Contents](../readme.md)

[[#3.1 From a threshold neuron to an MLP|Neurons and networks]] · [[#3.2 Perceptron learning and logic gates|Learning and logic gates]] · [[#Exercises]]

## 3.1 From a threshold neuron to an MLP

A neuron combines inputs into one output. Its weights control each input’s influence, and its bias shifts the activation threshold.

**One neuron's computation**

1. **Combine:** multiply each input by its matching weight, add the products, then add the bias. The shorthand $z=w^Tx+b$ means $z=w_1x_1+\cdots+w_dx_d+b$ for $d$ inputs.
2. **Activate:** apply a step or smooth function to obtain an output.
3. **Learn:** adjust weights using a rule appropriate to the model.

![Artificial neuron combining weighted inputs before applying an activation.](../Figures/slides/artificial-neuron.png)

*Inputs contribute through their weights; the activation turns the combined score into an output.*

The **activation function** $g$ maps the weighted score to the output $a=g(z)$. It can make a binary decision, produce a bounded value, or pass positive scores through. The weights $w$ are normal to the boundary $w^Tx+b=0$ and the bias $b$ shifts it.

| Activation | Formula | Use or limitation |
| ---------- | ------------------------ | ---------------------------------------------------------------------------------------- |
| Step | $\mathbf 1[z\ge0]$ | Binary threshold decision. The classical perceptron uses a mistake-driven update |
| Sigmoid | $\sigma(z)=1/(1+e^{-z})$ | Output in $(0,1)$. Derivative $\sigma(z)(1-\sigma(z))$ can become small |
| Tanh | $\tanh(z)$ | Zero-centered output with derivative $1-\tanh^2(z)$ |
| ReLU | $\max(0,z)$ | Common hidden activation with derivative 1 for positive inputs and 0 for negative inputs |

**Why activation matters.** Two linear layers still produce a linear rule:

$$
w_2(w_1x+b_1)+b_2=(w_2w_1)x+(w_2b_1+b_2).
$$

A nonlinear activation between them changes what the composition can represent. This is why adding hidden units alone is insufficient if every layer remains linear.

An **MLP** passes activations through nonlinear hidden layers without feedback. Hidden units combine simple boundaries into complex decisions. A deep MLP has several hidden layers.

### Early models and network topologies

In the biological analogy, dendrites receive signals, the cell body integrates them, and the axon transmits the output.

A **neuron model** describes how one unit computes or learns. A **network topology** describes how units or subnetworks connect.

| Model or topology | How it works | Example |
| --- | --- | --- |
| McCulloch–Pitts unit | Applies a fixed threshold to binary inputs. | An AND unit activates only when both inputs are on. |
| Perceptron | Applies a threshold to a weighted sum and updates its weights after a classification mistake. | Learn a line that separates two classes. |
| ADALINE | Updates its weights using the squared error of the linear score before thresholding. | Adjust the score even when the predicted class is correct. |
| Single-layer feedforward network | Maps inputs directly to outputs in one learned layer. | Several output units can each score a different class. |
| Multilayer feedforward network | Passes inputs through nonlinear hidden layers to the output, with no feedback connections. | Two hidden units compute OR and NAND for XOR. |
| Recurrent neural network (RNN) | Combines the current input with the previous hidden state using the same weights at each step. | The state carries context so *good* can be interpreted differently in *not good* and *very good*. |
| Modular neural network (MNN) | Uses specialized subnetworks that exchange selected outputs. Modules can process separate inputs, combine lower-level results, or refine an earlier prediction. | Separate image and text modules contribute to a product classification. |

Rosenblatt’s perceptron made logical units trainable. ADALINE used a linear adaptive unit, and MADALINE combined several of them. Differentiable hidden layers let backpropagation train internal representations.

A binary sigmoid maps to $(0,1)$ and the bipolar sigmoid $2\sigma(z)-1$ maps to $(-1,1)$. The sign or step function gives a hard decision, while a piecewise-linear or smooth activation can preserve differences in input scores. Activations used with backpropagation need a derivative almost everywhere.

## 3.2 Perceptron learning and logic gates

```text
Input x + target y
        |
        v
Score: w dot x + b --> Threshold --> Predicted class
                                         |
                                 Compare with target
                                  /             \
                            mistake          correct
                               |                |
                        update w and b     keep w and b
```

*Read the diagram:* The score becomes a class through the declared threshold. Apply the matching label-encoding rule on a mistake.

**Learning from mistakes.** A perceptron compares the predicted class with the target. A missed positive should raise that example's score; a false positive should lower it. Multiplying the signed error by the input adjusts the weights in exactly that direction.

For $0/1$ targets, $\hat y=\mathbf 1[w^Tx+b\ge0]$ means predict 1 when the condition in brackets is true, and 0 otherwise. The learning rate $\eta$ sets how big a correction to make. Update a misclassified example by

$$
w\leftarrow w+\eta(y-\hat y)x,\qquad b\leftarrow b+\eta(y-\hat y).
$$

A false negative moves the boundary toward classifying the example positive. A false positive moves it the other way. On a finite linearly separable dataset, the classical perceptron converges after finitely many mistakes under its standard assumptions.

### Signed labels and zero-margin ties

For $y\in\{-1,+1\}$, the signed margin is $m=y(w^Tx+b)$. Negative $m$ means the sign is wrong. A common convention updates whenever $m\le0$:

$$
w\leftarrow w+\eta yx,\qquad b\leftarrow b+\eta y.
$$

This convention also updates points with zero margin so they can move away from the decision boundary.

Do not put a 0/1 label directly into $y(w^Tx+b)$: when $y=0$, the product is always zero and `margin < 0` can never detect a negative-class mistake. Convert using $y_{\pm}=2y_{01}-1$, or use the 0/1 prediction-error rule above. Perceptron loss $\max(0,-m)$ also differs from SVM hinge loss $\max(0,1-m)$.

**Worked update on a NAND example**

> **Question** #ct1-2026-set-b #adapted
>
> Train a perceptron for one step on the NAND input $(1,1)$ with target 0. Start at $w=(0,0)$ and $b=0$, use $\eta=1$, and predict 1 when the score is zero or positive. Show the update.

**Solution**

1. **Predict.** The starting score is 0, so $\hat y=1$.
2. **Find the error.** $y-\hat y=0-1=-1$.
3. **Update.** $w'=(0,0)+1(-1)(1,1)=(-1,-1)$ and $b'=0+1(-1)=-1$.

**Result.** The same row now scores $-3$ and predicts 0. Training must continue because $(0,0)$ still scores $-1$ and should predict 1.

To **implement** a gate, derive weights from its truth table. To **train** it, use the given starting values, learning rate, and row order.

### Worked AND gate

> **Question** #ct1-2026-set-a
>
> Draw and explain how a single perceptron works. Then implement AND for binary inputs $x_1,x_2$. Find weights and a bias for $z=w_1x_1+w_2x_2+b$ with output 1 for $z\ge0$ and 0 otherwise. Verify all four input pairs.

**Solution**

The inputs enter a weighted sum, the bias shifts the score, and the step function turns its sign into a binary output.

~~~text
x₁ ─w₁─┐
        ├─ weighted sum + b ─ step ─ output
x₂ ─w₂─┘
~~~

1. **Count the inputs that are on.** AND treats both inputs equally. Choose $w_1=w_2=1$ so that $x_1+x_2$ is the number of ones. The positive case has two ones. The negative cases have at most one.
2. **Place the cutoff.** Let $\theta$ be the minimum sum that fires. One must fall below it and two must reach it, so $1<\theta\le2$. Choose $\theta=1.5$. Checking $x_1+x_2\ge1.5$ is the same as checking $x_1+x_2-1.5\ge0$, so $b=-1.5$.
3. **Check every input.**

| $x_1$ | $x_2$ | Score $z=x_1+x_2-1.5$ | AND output |
|---:|---:|---:|---:|
| 0 | 0 | $0+0-1.5=-1.5$ | 0 |
| 0 | 1 | $0+1-1.5=-0.5$ | 0 |
| 1 | 0 | $1+0-1.5=-0.5$ | 0 |
| 1 | 1 | $1+1-1.5=0.5$ | 1 |

**Result.** $w=(1,1)$ and $b=-1.5$ implement AND.

### Worked NAND gate

> **Question** #ct1-2026-set-b
>
> Build a NAND gate with one perceptron. For binary inputs $x_1,x_2$, find the weights and bias in $z=w_1x_1+w_2x_2+b$. Output 1 when $z\ge0$ and 0 otherwise. Verify all four input pairs.

**Solution**

1. **Write the truth-table constraints.** The desired scores satisfy $b\ge0$, $w_2+b\ge0$, $w_1+b\ge0$ and $w_1+w_2+b<0$, in input order. The change from $(0,1)$ to $(1,1)$ adds $w_1$ and takes the score below zero, so $w_1<0$. The change from $(1,0)$ to $(1,1)$ gives $w_2<0$. Choose $w_1=w_2=-1$ for simple arithmetic.
2. **Choose the starting score.** With one input on, $b-1$ must be at least zero. With both on, $b-2$ must be below zero. Together, $1\le b<2$. Choose $b=1.5$. The score with neither input on is then $1.5$, so that case fires too.
3. **Check every input.**

| $x_1$ | $x_2$ | Score $z=1.5-x_1-x_2$ | NAND output |
|---:|---:|---:|---:|
| 0 | 0 | $1.5-0-0=1.5$ | 1 |
| 0 | 1 | $1.5-0-1=0.5$ | 1 |
| 1 | 0 | $1.5-1-0=0.5$ | 1 |
| 1 | 1 | $1.5-1-1=-0.5$ | 0 |

**Result.** $w=(-1,-1)$ and $b=1.5$ implement NAND.

### Perceptron settings for common gates

| Gate | Weights | Bias | Why it fires on the right inputs |
|---|---|---:|---|
| AND | $(1,1)$ | $-1.5$ | The sum must reach $1.5$, so both inputs must be on. |
| OR | $(1,1)$ | $-0.5$ | The sum must reach $0.5$, so either input on is enough. |
| NAND | $(-1,-1)$ | $1.5$ | Subtracting one for each active input leaves a negative score only when both are on. |
| NOT | $-1$ | $0.5$ | The score $0.5-x$ stays nonnegative only when the input is 0. |
| NOR | $(-1,-1)$ | $0.5$ | The first active input takes the score below zero. |

### XOR and XNOR through hidden units

**Why XOR needs a hidden layer.** Using the rule that a score of zero fires, input $(0,0)$ requires $b<0$. Inputs $(1,0)$ and $(0,1)$ each need to fire, so $w_1\ge-b$ and $w_2\ge-b$. But that gives $(1,1)$ a score $w_1+w_2+b\ge-b>0$. XOR needs 0 there, so a single threshold unit cannot implement it. Use OR and NAND as hidden units, then take their AND at the output.

![XOR has positive corners at (0,1) and (1,0). Both inputs feed OR and NAND, whose outputs feed AND.](../Figures/xor.svg)

The two class diagonals cross. The hidden units supply two intermediate decisions that the final AND combines.

For **XNOR**, the required output is 1 when the inputs agree. Use AND to detect two ones and NOR to detect two zeros. The final OR fires when either detector fires.

| Input | OR, NAND for XOR | XOR via AND | AND, NOR for XNOR | XNOR via OR |
|---|---|---:|---|---:|
| 00 | $(0,1)$ | 0 | $(0,1)$ | 1 |
| 01 | $(1,1)$ | 1 | $(0,0)$ | 0 |
| 10 | $(1,1)$ | 1 | $(0,0)$ | 0 |
| 11 | $(1,0)$ | 0 | $(1,0)$ | 1 |

### Several outputs and expressive power

With multiple outputs, row $j$ of $W$ computes $w_j^Tx+b_j$ and defines a separate boundary. One-hot class targets turn the problem into learning one output per class. A single layer of threshold units can combine its outputs only through an additional decision rule or layer.

A hidden threshold unit can detect one binary input pattern. OR together detectors for all positive patterns to represent any finite Boolean function, potentially with exponentially many units. A wide hidden layer with a suitable nonlinearity can approximate continuous functions on a compact domain. The approximation theorem gives no guarantee of a small or easy-to-train network.

### Learning rules in context

| Rule | How learning proceeds | Why |
|---|---|---|
| Perceptron | After a class mistake, add the signed input correction to weights and bias. | Raise a missed positive's score or lower a false positive's score. |
| Delta rule | Differentiate a score-based loss, then step opposite its gradient. | Reduce numerical prediction error, including some correctly classified cases. |
| Hebbian | Add a contribution proportional to the product of paired activations. | Encode coactivation or correlation; Chapter 5 uses bipolar products for memory. |
| Competitive | Select a winning prototype and move it toward the input, sometimes updating neighbors too. | Represent frequently occurring input patterns without target labels. |

**Perceptron versus delta rule.** The perceptron updates after a class mistake. For ADALINE, squared loss on the linear score gives $\Delta w=\eta(y-z)x$ and $\Delta b=\eta(y-z)$. Because the residual uses $z$, ADALINE can update even when the thresholded class is correct.

## Exercises

- **3A.** Start a 0/1 perceptron at $w=(0,0)$ and $b=-0.5$. Predict 1 when the score is zero or positive. Update once for $x=(1,0)$ and $y=1$ at $\eta=0.2$. Does the updated perceptron classify this input correctly? #chapter-practice
- **3B.** Draw the two-hidden-unit XOR network and verify all four rows. #chapter-practice

## Answers

| Exercise | Answer |
| --- | --- |
| 3A | $w'=(0.2,0)$ and $b'=-0.3$. The new score is $-0.1$, so the next prediction on the same input is still 0. |
| 3B | For inputs $00,01,10,11$, the OR and NAND pairs are $(0,1),(1,1),(1,1),(1,0)$. Their AND gives $0,1,1,0$. |

---

[← Chapter 2](../02%20-%20Evaluation%20and%20Bayes/Evaluation%20and%20Bayes.md) · [Contents](../readme.md) · [Chapter 4 · Feedforward Networks →](../04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/Feedforward%20Networks.md)
