# Chapter 3. Artificial Neural Networks

[Contents](../readme.md)

[Neurons and networks](#31-from-a-threshold-neuron-to-an-mlp) · [Learning and logic gates](#32-perceptron-learning-and-logic-gates) · [Exercises](#exercises)

## At a glance

| Focus | Core idea | Check before solving |
|---|---|---|
| [**Neuron and MLP**](#31-from-a-threshold-neuron-to-an-mlp) | Weighted sum → bias → activation. | Stacked affine layers remain affine without nonlinear activations. |
| [**Perceptron**](#32-perceptron-learning-and-logic-gates) | A mistake moves the separating boundary. | Match 0/1 versus signed targets and the zero-score tie rule. |
| [**Practice**](#exercises) | Trace scores, predictions and updates by hand. | A single perceptron cannot separate XOR in its original coordinates. |

## 3.1 From a threshold neuron to an MLP

A neuron turns several input signals into one output. Its weights determine which signals matter; the bias shifts when it activates. A network combines many such units so simple decisions can build more complex ones.

**One neuron's computation**

1. **Combine:** compute the weighted score $z=w^Tx+b$.
2. **Activate:** apply a step or smooth function to obtain an output.
3. **Learn:** adjust weights using a rule appropriate to the model.

![Artificial neuron combining weighted inputs before applying an activation.](../Figures/slides/artificial-neuron.png)

*Inputs contribute through their weights; the activation turns the combined score into an output.*

A McCulloch–Pitts neuron uses a threshold on binary inputs. A perceptron adds a learning rule for its weights. A modern unit computes a weighted sum $z=w^Tx+b$ and an activation $a=g(z)$. The **activation function** $g$ determines how the score becomes an output. It can make a binary decision, produce a bounded value, or pass positive scores through. The vector $w$ is normal to the decision boundary $w^Tx+b=0$, and $b$ shifts that boundary.

| Activation | Formula | Use or limitation |
| ---------- | ------------------------ | ---------------------------------------------------------------------------------------- |
| Step | $\mathbf 1[z\ge0]$ | Binary threshold decision. The classical perceptron uses a mistake-driven update |
| Sigmoid | $\sigma(z)=1/(1+e^{-z})$ | Output in $(0,1)$. Derivative $\sigma(z)(1-\sigma(z))$ can become small |
| Tanh | $\tanh(z)$ | Zero-centered output with derivative $1-\tanh^2(z)$ |
| ReLU | $\max(0,z)$ | Common hidden activation with derivative 1 for positive inputs and 0 for negative inputs |

**Worked neuron.**

> **Question**
>
> Given $x=(2,3)$, $w=(0.4,0.3)$ and $b=-0.5$, find the score and outputs for a step activation and a sigmoid activation. How do weights and bias affect the boundary?

**Solution**

1. **Score:** $z=0.4(2)+0.3(3)-0.5=1.2$.
2. **Step output:** 1 because $z\ge0$.
3. **Sigmoid output:** $\sigma(1.2)\approx0.769$.
4. **Boundary:** for $w_2\ne0$, $x_2=-(w_1/w_2)x_1-b/w_2$; weights set its slope and bias its intercept.

**Result:** The same score produces a hard class 1 or a smooth activation of about 0.769.

**Why activation matters.** Two linear layers still produce a linear rule:

$$
w_2(w_1x+b_1)+b_2=(w_2w_1)x+(w_2b_1+b_2).
$$

A nonlinear activation between them changes what the composition can represent. This is why adding hidden units alone is insufficient if every layer remains linear.

An **MLP** passes outputs through nonlinear hidden layers without recurrent feedback. Hidden units combine simple boundaries into complex decisions; a deep MLP has multiple hidden layers. Chapter 4 develops training.

### Early models and network topologies

The biological analogy supplies a vocabulary: dendrites receive signals, the cell body integrates them, and the axon transmits an output. An artificial unit summarizes this with inputs, weights, a bias, and an activation.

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

The early progression was from fixed logical units to Rosenblatt’s trainable perceptron and then to linear adaptive units. MADALINE combined several ADALINE units. Differentiable hidden layers and backpropagation made it practical to learn the internal representations of an MLP.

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

For $0/1$ targets, predict $\hat y=\mathbf 1[w^Tx+b\ge0]$ and update a misclassified example by

$$
w\leftarrow w+\eta(y-\hat y)x,\qquad b\leftarrow b+\eta(y-\hat y).
$$

A false negative moves the boundary toward classifying the example positive. A false positive moves it the other way. On a finite linearly separable dataset, the classical perceptron converges after finitely many mistakes under its standard assumptions.

### Signed labels and zero-margin ties

For $y\in\{-1,+1\}$, the signed margin is $m=y(w^Tx+b)$. Negative $m$ means the sign is wrong. A common convention updates whenever $m\le0$:

$$
w\leftarrow w+\eta yx,\qquad b\leftarrow b+\eta y.
$$

This convention deliberately updates boundary points too. For $x=(2,1)$, $w=(0,0)$, $b=0$, $y=-1$ and $\eta=0.1$, it gives $w'=(-0.2,-0.1)$ and $b'=-0.1$. The new score is $-0.6$, so the new signed margin is $0.6$.

Do not put a 0/1 label directly into $y(w^Tx+b)$: when $y=0$, the product is always zero and `margin < 0` can never detect a negative-class mistake. Convert using $y_{\pm}=2y_{01}-1$, or use the 0/1 prediction-error rule above. Perceptron loss $\max(0,-m)$ also differs from SVM hinge loss $\max(0,1-m)$.

**Worked perceptron update.**

> **Question**
>
> Given $x=(1,1)$, $w=(0.1,-0.2)$, $b=-0.2$, target $y=1$ and learning rate $\eta=0.1$, perform one perceptron update.

**Solution**

1. **Predict:** $z=0.1-0.2-0.2=-0.3$, so $\hat y=0$.
2. **Error:** $y-\hat y=1$.
3. **Weights:** $w'=w+0.1(1)x=(0.2,-0.1)$.
4. **Bias:** $b'=-0.2+0.1=-0.1$.

**Result:** $w'=(0.2,-0.1)$ and $b'=-0.1$.

| Gate | Weights | Bias |
| --- | --- | ---: |
| AND | $(1,1)$ | $-1.5$ |
| OR | $(1,1)$ | $-0.5$ |
| NAND | $(-1,-1)$ | $1.5$ |
| NOT | $-1$ | $0.5$ |

For AND, the threshold on the weighted sum before adding the bias must accept 2 and reject 0 and 1. With unit weights, choosing $b=-1.5$ does exactly that. For OR, use a threshold between 0 and 1. This method derives the parameters from the truth table and works for other linearly separable gates.

### Worked NAND gate

> **Question**
>
> Construct a single perceptron for NAND and verify its four binary input cases, using output 1 when its score is nonnegative.

**Solution**

Choose $w_1=w_2=-1$, $b=1.5$, giving $z=1.5-x_1-x_2$.

| $x_1$ | $x_2$ | Score $z$ | NAND output |
| ---: | ---: | ---: | ---: |
| 0 | 0 | 1.5 | 1 |
| 0 | 1 | 0.5 | 1 |
| 1 | 0 | 0.5 | 1 |
| 1 | 1 | −0.5 | 0 |

**Result:** only $(1,1)$ produces output 0, so the truth table is NAND. NAND can also serve as one of the hidden units in a network for XOR.

**XOR.** The two positive corners and the two negative corners each lie on crossing diagonals. One line cannot separate the classes. Use OR and NAND as two hidden units, then take their AND at the output. On input $(1,1)$ the hidden outputs are $(1,0)$, so the output is 0.

![XOR has positive corners at (0,1) and (1,0). Both inputs feed OR and NAND, whose outputs feed AND.](../Figures/xor.svg)

The two class diagonals cross. The hidden units supply two intermediate decisions that the final AND combines.

**XOR through hidden decisions**

| Input | OR hidden unit | NAND hidden unit | Final AND |
| --- | ---: | ---: | ---: |
| 00 | 0 | 1 | 0 |
| 01 | 1 | 1 | 1 |
| 10 | 1 | 1 | 1 |
| 11 | 1 | 0 | 0 |

Each hidden unit supplies one useful intermediate decision. The final unit combines them into a rule no single threshold neuron can express.

### Several outputs and expressive power

With multiple outputs, row $j$ of $W$ computes $w_j^Tx+b_j$ and defines a separate boundary. One-hot class targets turn the problem into learning one output per class. A single layer of threshold units can combine its outputs only through an additional decision rule or layer.

For binary inputs, a hidden threshold unit can detect one exact input pattern. An output OR can combine detectors for all positive patterns, so a network can represent any finite Boolean function. This construction may use exponentially many detectors. For continuous inputs, a sufficiently wide hidden layer with a suitable nonlinearity can approximate continuous functions on a compact domain. The approximation result does not guarantee a small network or successful training.

### Learning rules in context

| Rule | How learning proceeds | Why |
|---|---|---|
| Perceptron | After a class mistake, add the signed input correction to weights and bias. | Raise a missed positive's score or lower a false positive's score. |
| Delta rule | Differentiate a score-based loss, then step opposite its gradient. | Reduce numerical prediction error, including some correctly classified cases. |
| Hebbian | Add a contribution proportional to the product of paired activations. | Encode coactivation or correlation; Chapter 5 uses bipolar products for memory. |
| Competitive | Select a winning prototype and move it toward the input, sometimes updating neighbors too. | Represent frequently occurring input patterns without target labels. |

**Perceptron versus delta rule.** The perceptron updates after a class mistake. For ADALINE, squared loss on the linear score gives $\Delta w=\eta(y-z)x$ and $\Delta b=\eta(y-z)$. Because the residual uses $z$, ADALINE can update even when the thresholded class is correct.

## Exercises

- **3A.** Starting with $w=(0,0)$ and $b=-0.5$, update once for $x=(1,0),y=1,\eta=0.2$. Is the same example classified correctly immediately?
- **3B.** Draw the two-hidden-unit XOR network and verify all four rows.

## Answers

| Exercise | Answer |
| --- | --- |
| 3A | $w'=(0.2,0)$ and $b'=-0.3$. The new score is $-0.1$, so the next prediction on the same input is still 0. |
| 3B | For inputs $00,01,10,11$, the OR and NAND pairs are $(0,1),(1,1),(1,1),(1,0)$. Their AND gives $0,1,1,0$. |

---

[← Chapter 2](../02%20-%20Evaluation%20and%20Bayes/Evaluation%20and%20Bayes.md) · [Contents](../readme.md) · [Chapter 4 · Feedforward Networks →](../04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/Feedforward%20Networks.md)
