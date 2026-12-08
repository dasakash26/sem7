# Chapter 7. Classification and Clustering

[Contents](../readme.md)

[[#7.1 Linear classification and logistic regression|Logistic regression]] · [[#7.2 Fisher LDA and Gaussian LDA|LDA]] · [[#7.3 Support vector machines|SVM]] · [[#7.4 K nearest neighbors|KNN]] · [[#7.5 K means clustering|K-means]] · [[#7.6 Decision trees|Trees]] · [[#7.7 Agglomerative hierarchical clustering|Hierarchical clustering]] · [[#Exercises]]

Classification predicts a label from **features**, such as study hours and attendance. Regression predicts a number. Clustering groups unlabeled examples by similarity.

A linear score $w^Tx+b$ combines features with learned weights and a bias. For study hours $x_1$ and attendance percentage $x_2$, the score $2x_1+0.1x_2-12$ gives $2(4)+0.1(80)-12=4$, predicting Pass at a zero cutoff.

## 7.1 Linear classification and logistic regression

### Linear regression

**Linear regression** estimates a numerical target from one or more input features. With one feature $x$, the fitted model has the form $\hat y=wx+b$, where $w$ is the slope and $b$ is the intercept.

For example, let $x$ be hours studied and $\hat y$ the predicted exam mark. The fitted line $\hat y=30+4x$ predicts $50$ marks at $x=5$. The slope represents four additional predicted marks per hour. The intercept gives the prediction at zero hours.

A common fitting criterion is **mean squared error**, the average of $(\hat y-y)^2$ over the training examples, where $y$ is the observed mark. Squaring the errors prevents positive and negative errors from cancelling and gives larger errors more weight.

### Logistic regression

**Binary logistic regression** estimates the probability of one of two classes. In the same setting, let $y=1$ denote Pass and $y=0$ denote Fail. The model first computes a linear score $z=wx+b$, then applies the **sigmoid** to obtain the probability $p$ of Pass:

$$
p=P(y=1\mid x)=\sigma(z)=\frac{1}{1+e^{-z}}.
$$

For a fitted score $z=x-4$, five hours of study give $z=1$ and $p\approx0.731$. The probability of Fail is $1-p\approx0.269$. A decision rule with a cutoff of $0.5$ assigns the label Pass.

Linear regression uses the linear expression as its numerical prediction. Logistic regression converts it to a probability before applying a decision threshold. A linear classifier can also assign a label directly from the sign of the score.

### Binary log loss

**Log loss** measures how much probability the model assigned to the observed class. It is the negative natural logarithm of that probability. As the probability assigned to the observed class decreases, the loss increases. In particular, highly confident errors incur a large penalty.

Suppose the predicted probability of Pass is $0.9$. If the student passes, the loss is $-\ln(0.9)\approx0.105$. If the student fails, the observed class has probability $0.1$, giving a loss of $-\ln(0.1)\approx2.303$.

With $p=P(y=1\mid x)$, **binary log loss**, also called **binary cross-entropy**, combines the two cases:

$$
\ell(y,p)=-y\ln p-(1-y)\ln(1-p).
$$

For $y=1$, the expression reduces to $-\ln p$. For $y=0$, it reduces to $-\ln(1-p)$. The mean loss over a fixed batch is minimized by maximizing the product of the probabilities assigned to the observed labels. The logarithm turns that product into a sum.

**Worked example. Log loss**

> **Question** #unverified
>
> For target–probability pairs $(1,0.9)$, $(0,0.2)$ and $(1,0.3)$, calculate each binary log loss and their mean. Use natural logarithms.

**Solution**

For each row, find the probability assigned to the **actual** class and take its negative natural logarithm.

| Target $y$ | Predicted $p$ of class 1 | Probability of actual class | Loss |
|---:|---:|---:|---:|
| 1 | 0.9 | $0.9$ | $-\ln(0.9)\approx0.1054$ |
| 0 | 0.2 | $1-0.2=0.8$ | $-\ln(0.8)\approx0.2231$ |
| 1 | 0.3 | $0.3$ | $-\ln(0.3)\approx1.2040$ |

**Result:** mean loss is **0.5108**. The last prediction contributes most because it assigns the lowest probability to the correct class.

**Training logistic regression**

1. Calculate $p=\sigma(w^Tx+b)$ for each example.
2. For binary log loss, calculate gradients $(p-y)x$ and $p-y$.
3. Average within the batch and subtract the learning rate times each gradient; repeat.

**Why these gradients?** The log-loss derivative is $(p-y)/[p(1-p)]$. Multiplying by sigmoid's derivative $p(1-p)$ leaves $p-y$; differentiating the linear score supplies $x$ for the weights.

### Worked example Logistic learning

> **Question** #lecture-25
>
> The training data give study hours $x=1,2,3$ for Fail ($y=0$) and $x=5,6,7$ for Pass ($y=1$). Start at $w=b=0$ with learning rate $0.1$. Use sigmoid and mean binary log loss to compute the first batch update. At a Pass probability cutoff of $0.5$, find the corresponding boundary in study hours.

**Solution**

**1. Predict Pass for each student.** Use the starting parameters for all six students. Since $w=b=0$, every score $z=wx+b$ is zero and the Pass probability is $p=\sigma(0)=0.5$.

**2. Calculate each student's gradient contributions.** For sigmoid with binary log loss, the gradient with respect to the score is $p-y$, where $y$ is the actual label. The weight $w$ multiplies $x$ in the score, so its gradient is $(p-y)x$. The bias $b$ adds directly to the score, so its gradient is $p-y$.

| Study hours $x$ | Actual label $y$ | Bias contribution $p-y$ | Weight contribution $(p-y)x$ |
|---:|---:|---:|---:|
| 1 | 0 | $0.5-0=0.5$ | $0.5(1)=0.5$ |
| 2 | 0 | $0.5$ | $0.5(2)=1$ |
| 3 | 0 | $0.5$ | $0.5(3)=1.5$ |
| 5 | 1 | $0.5-1=-0.5$ | $-0.5(5)=-2.5$ |
| 6 | 1 | $-0.5$ | $-0.5(6)=-3$ |
| 7 | 1 | $-0.5$ | $-0.5(7)=-3.5$ |
| **Sum** | | $0$ | $-6$ |

The bias contributions cancel because there are three of each label. The Pass rows have larger study-hour values, so their negative weight contributions dominate.

**3. Average and update once.** The loss is a mean over six students, so the gradients are $-6/6=-1$ for $w$ and $0/6=0$ for $b$. Subtract the learning rate times each gradient:

$$
w'=0-0.1(-1)=0.1,\qquad b'=0-0.1(0)=0.
$$

**Result.** The first update gives $w'=0.1$ and $b'=0$. At the $0.5$ probability cutoff, the new score $0.1x$ crosses zero at $x=0$ hours. All six study-hour values are positive, so the model still classifies all six students as Pass after this step.

**Decision boundary.** In logistic regression, the score $z=w^Tx+b$ equals the log-odds $\ln[p/(1-p)]$. At the 50% cutoff, $p=0.5$ corresponds to $z=0$, so the boundary is $w^Tx+b=0$. It is a point in one dimension, a line in two, and a hyperplane in higher dimensions. The vector $w$ is perpendicular to it. For $w\ne0$, the signed distance is $z/\|w\|$, with $\|w\|=\sqrt{\sum_jw_j^2}$. Data are linearly separable if a boundary classifies every training example correctly.

### Thresholds, features, and model selection

A threshold $\tau$ predicts positive when $p\ge\tau$, equivalent to a score threshold $\ln[\tau/(1-\tau)]$. Raising the threshold flags fewer cases. Recall and the false-positive rate can only stay the same or fall. Precision may rise or fall depending on which cases are removed. With false-positive cost $C_{\mathrm{FP}}$ and false-negative cost $C_{\mathrm{FN}}$, predict positive if a calibrated $p$ exceeds $C_{\mathrm{FP}}/(C_{\mathrm{FP}}+C_{\mathrm{FN}})$.

- **Interactions and nonlinear transforms:** Adding $x_1x_2$ or $x_1^2$ lets the boundary curve in the original coordinates while staying linear in the expanded features.
- **Regularization:** Tune penalty strength using validation or cross-validation. Scale inputs where the penalty or optimizer is sensitive to their units.
- **Multiple classes:** Softmax regression estimates one probability distribution over mutually exclusive classes. One-versus-rest fits separate binary classifiers.

### Softmax regression and a complete multiclass loss check

Softmax regression extends class probability estimation to several mutually exclusive classes, such as Fail, Pass, and Distinction. It computes one score $z_k=w_k^Tx+b_k$ for each class $k$. Softmax converts these scores into probabilities that sum to 1. With $y$ denoting the observed class, the loss is the negative log of its probability.

$$
p_k=\frac{e^{z_k}}{\sum_je^{z_j}},\qquad
L=-\ln p_y,\qquad
\frac{\partial L}{\partial z_k}=p_k-\mathbf1[k=y].
$$

For scores 2 and 1, softmax shares a denominator and gives $(0.7311,0.2689)$. The first probability simplifies to $\sigma(2-1)$. Independent sigmoids transform the scores separately. For class 1, cross-entropy is $-\ln(0.7311)\approx0.3133$ and logit gradients are $(-0.2689,0.2689)$. Multiply each logit gradient by the input vector to get its weight gradient.

Subtracting the same maximum logit from every $z_k$ leaves the probabilities unchanged and avoids unnecessarily large exponentials. Softmax couples the classes into one distribution. Separate sigmoid outputs suit a **multilabel** task where several labels can be true at once; those probabilities need not sum to one.

## 7.2 Fisher LDA and Gaussian LDA

```text
Same labeled feature vectors
|
+-- Logistic regression --> probability / log loss
+-- Fisher LDA -----------> between-class / within-class scatter
+-- SVM ------------------> margin / violation cost
```

*Read the diagram:* Different objectives can select different boundaries even when all separate the training data.

Two classes may overlap when viewed along one feature but separate when features are combined. **Projection** replaces a point $x$ by one number $z=w^Tx$: for $w=(1,1)$, point $(2,3)$ becomes 5. LDA chooses a direction that keeps class centers far apart while keeping each class's projected points tightly grouped.

Fisher's linear discriminant projects classes to directions with large separation between class means and small scatter within classes. Compute each class mean $\mu_k$ and scatter $S_k=\sum_{x\in k}(x-\mu_k)(x-\mu_k)^T$. With $S_W=S_A+S_B$ and $d=\mu_B-\mu_A$,

$$
J(w)=\frac{(w^Td)^2}{w^TS_Ww},\qquad w\propto S_W^{-1}d
$$

when $S_W$ is invertible. The solution is a direction. Scaling it by a positive constant scales the projected scores and the decision threshold together. The multiclass version uses generalized eigenvectors and at most $C-1$ discriminant directions for $C$ classes.

**Reading Fisher's criterion**

- **Class mean:** $\mu_k$ is the coordinatewise average.
- **Within-class scatter:** deviations from that mean measure spread. In $(x-\mu_k)(x-\mu_k)^T$, diagonal entries are squared deviations; off-diagonal entries capture joint variation.
- **Numerator of $J(w)$:** squared separation of projected means.
- **Denominator:** projected within-class scatter.

A larger ratio indicates cleaner separation.

The inverse $S_W^{-1}$ compensates for spread and dependence between features. For a diagonal scatter matrix, it divides each mean difference by the corresponding scatter. The general matrix operation also accounts for features varying together.

![Original LDA slide comparing projection along class means with Fisher projection and their resulting class overlap.](../Figures/slides/fisher-projection-p022.png)

*Fisher projection accounts for within-class scatter, reducing overlap that remains when projecting along the line between class means.*

### Fisher direction derivation

Let $d=\mu_B-\mu_A$ and use $S_{\rm between}=dd^T$ up to a positive constant. Since Fisher's ratio is unchanged by rescaling $w$, maximize $(w^Td)^2$ subject to $w^TS_Ww=1$. A Lagrange multiplier $\lambda$ incorporates that constraint into an expression that can be differentiated:

$$
\mathcal L=(w^Td)^2-\lambda(w^TS_Ww-1),\qquad
\nabla_w\mathcal L=2dd^Tw-2\lambda S_Ww=0.
$$

Thus $(w^Td)d=\lambda S_Ww$, so a nondegenerate solution has $w\propto S_W^{-1}d$ when $S_W$ is invertible. Large within-class variation reduces a direction's usefulness. For $S_W=\operatorname{diag}(100,1)$ and $d=(1,1)^T$, $w\propto(0.01,1)^T$: the noisy first coordinate receives less weight.

**Worked Fisher projection.**

> **Question** #lecture-26
>
> Let $A=\{(1,1),(2,1),(1,2)\}$ and $B=\{(4,4),(5,4),(4,5)\}$. Find both means, within-class scatter and Fisher direction. Using equal priors and equal projected variances, find a midpoint threshold and classify $(2,3)$.

**Solution**

**1. Find the class centers.** Average each coordinate separately. For A,
$\mu_A=((1+2+1)/3,(1+1+2)/3)=(4/3,4/3)$. Each B point is its matching A point plus $(3,3)$, so $\mu_B=\mu_A+(3,3)=(13/3,13/3)$.

**2. Find the scatter around each center.** For each A point, subtract $\mu_A$. If the deviation is $(d_1,d_2)^T$, its matrix has diagonal entries $d_1^2,d_2^2$ and off-diagonal entries $d_1d_2$. For example, $(2,1)-(4/3,4/3)=(2,-1)/3$. Its matrix is

$$
\frac13\begin{bmatrix}2\\-1\end{bmatrix}
\frac13\begin{bmatrix}2&-1\end{bmatrix}
=\frac19\begin{bmatrix}4&-2\\-2&1\end{bmatrix}.
$$

The $1/9$ comes from multiplying the two factors of $1/3$. Use the other deviations $(-1,-1)/3$ and $(-1,2)/3$ in the same way, then add the matrices entry by entry:

$$
S_A=\frac19\left[
\begin{pmatrix}1&1\\1&1\end{pmatrix}+
\begin{pmatrix}4&-2\\-2&1\end{pmatrix}+
\begin{pmatrix}1&-2\\-2&4\end{pmatrix}
\right]=\frac19\begin{pmatrix}6&-3\\-3&6\end{pmatrix}
=\begin{pmatrix}2/3&-1/3\\-1/3&2/3\end{pmatrix}.
$$

Class B has the same deviations around its own center. For instance, $(5,4)-(13/3,13/3)=(2,-1)/3$. Thus $S_B=S_A$, and the total within-class scatter is

$$
S_W=S_A+S_B=\begin{bmatrix}4/3&-2/3\\-2/3&4/3\end{bmatrix}.
$$

**3. Find the Fisher direction.** Multiply the mean difference $\mu_B-\mu_A=(3,3)^T$ by $S_W^{-1}$. For this $2\times2$ inverse, the determinant is $(4/3)^2-(-2/3)^2=4/3$. Swap the diagonal entries, change the signs of the off-diagonal entries, and divide by the determinant:

$$
S_W^{-1}=\begin{bmatrix}1&1/2\\1/2&1\end{bmatrix},\qquad
w=S_W^{-1}\begin{bmatrix}3\\3\end{bmatrix}
=\begin{bmatrix}3+3/2\\3/2+3\end{bmatrix}
=\begin{bmatrix}4.5\\4.5\end{bmatrix}.
$$

**4. Project and classify.** Divide $w$ by $4.5$ to use the same direction $(1,1)^T$. A point's projected score is now simply $x_1+x_2$. The means score $8/3$ and $26/3$. With equal priors and equal projected variances, use their midpoint $(8/3+26/3)/2=17/3$ as the cutoff. Class B is on the higher-score side.

**Result**

| Quantity | Result |
|---|---|
| Class A scores | $(2,3,3)$ |
| Class B scores | $(8,9,9)$ |
| New point $(2,3)$ | Score 5 → class A |

The midpoint between the projected **means** gives LDA's threshold $17/3$ under the stated assumptions. SVM instead uses the nearest projected training points at 3 and 8 for this dataset, giving midpoint 5.5. A cutoff at 6 also separates the training points without applying either rule.

![Six points shown in two dimensions and scored by x1+x2. A mean is 8/3, B mean is 26/3, and the cutoff is 17/3.](../Figures/lda-projection.svg)

Gaussian LDA models each class with a Gaussian mean, a shared covariance $\Sigma$, and prior $\pi_k$. It selects the largest score $x^T\Sigma^{-1}\mu_k-\frac12\mu_k^T\Sigma^{-1}\mu_k+\log\pi_k$. The common quadratic term cancels, producing linear boundaries. Unequal priors can shift the threshold.

### Comparison with related methods

| Method | Basis | Interpretation |
|---|---|---|
| PCA | Unlabeled feature variance | A high-variance direction may not separate classes. |
| Fisher LDA | Labels and within-class versus between-class scatter | Center points at their own class means for $S_W$. If $S_W$ is singular, consider shrinkage or reducing dimension. |
| Gaussian LDA | Class means, priors, and shared covariance | Unequal priors move the boundary. Class-specific covariances generally give a quadratic boundary. |
| Logistic regression | Conditional class probability fitted directly | Does not require Gaussian features. It assumes linear log-odds in the chosen features. |
| Least-squares discriminant | Fits numeric class codes and classifies using the fitted scores | Squared error treats deviations in class codes as numeric residuals. Scores need not be probabilities. |

For $C$ classes, define $S_{\rm between}=\sum_k n_k(\mu_k-\mu)(\mu_k-\mu)^T$. Fisher directions solve $S_{\rm between}w=\lambda S_Ww$; the largest eigenvalues select the directions. The rank is at most $C-1$.

## 7.3 Support vector machines

An **SVM** maximizes the gap (**margin**) to the nearest training points, making decisions less sensitive to small input changes. The **support vectors** determine the boundary. Hard margin requires perfect separation. Soft margin penalizes violations.

![Original SVM slide comparing candidate linear boundaries for two classes.](../Figures/slides/svm-boundary-choice-p009.png)

*The preferred boundary leaves the largest gap to the nearest training points.*

### Boundary, score and margin

An SVM assigns a score $f(x)=w^Tx+b$ to input $x$. The **decision boundary** is where the score is zero. Positive scores predict class $+1$, and negative scores predict class $-1$. The vector $w$ determines the direction in which the score increases, and $b$ shifts the boundary.

Consider a number line with a negative point at 2 and a positive point at 6. The widest gap places the boundary at 4. Use $f(x)=0.5x-2$, so the two points score $-1$ and $+1$.

~~~text
x          2           4           6
score     -1           0          +1
       left margin   boundary   right margin
~~~

Multiplying every score by the same positive number preserves the boundary and class assignments. The SVM fixes this freedom by using $f(x)=-1$ and $f(x)=+1$ for the two margin lines. The **full margin width** is the distance between these lines. In the example, that distance is 4.

For several features, $\lVert w\rVert$ is the length of $w$. Moving one unit perpendicular to the boundary in the direction of $w$ raises the score by $\lVert w\rVert$. Since the score changes by 2 between the margin lines, the width is $2/\lVert w\rVert$. The number-line example has $\lVert w\rVert=0.5$, giving width $2/0.5=4$. Minimizing $\tfrac12\lVert w\rVert^2$ therefore maximizes this width.

### Hard and soft margins

Let $x_i$ be training point $i$ and $y_i$ its true label, either $-1$ or $+1$. Multiplying its score by its true label makes a positive value mean correct classification. Requiring $y_if(x_i)\ge1$ also keeps the point on or beyond its class's margin line. For example, the negative point at 2 has $(-1)(-1)=1$ and the positive point at 6 has $(+1)(+1)=1$.

**Hard margin** requires every training point to satisfy this condition. **Soft margin** allows a shortfall $\xi_i$ and charges for it. The quantity $C>0$ controls how strongly these shortfalls are penalized.

| Model | Objective and constraints |
|---|---|
| Hard margin | Minimize $\frac12\lVert w\rVert^2$ with $y_if(x_i)\ge1$. |
| Soft margin | Minimize $\frac12\lVert w\rVert^2+C\sum_i\xi_i$ with $y_if(x_i)\ge1-\xi_i$ and $\xi_i\ge0$. |

The smallest allowed shortfall is $\xi_i=\max(0,1-y_if(x_i))$, also called **hinge loss**. In the number-line example, a positive point at $x=4.8$ scores $0.4$. It is correctly classified and falls $1-0.4=0.6$ short of the positive margin. A positive point at $x=3.2$ scores $-0.4$. It is misclassified and falls $1-(-0.4)=1.4$ short.

**Worked maximum-margin boundary.**

> **Question** #lecture-27 #adapted #class-like
>
> Apples (class $-1$) lie at $(1,2),(2,1)$ and an orange (class $+1$) lies at $(4,4)$. Find the canonical hard-margin SVM weights and bias, decision boundary, margin lines and total margin width.

**Solution**

Two apples lie at $(1,2)$ and $(2,1)$, and the nearest orange is at $(4,4)$. The apple hull touches the margin on the segment joining those apples. The nearest point on that segment to the orange is $(1.5,1.5)$. The segment from $(1.5,1.5)$ to $(4,4)$ has direction $(1,1)$ and meets the apple segment at a right angle. The separator sits halfway across this shortest gap, parallel to the apple margin. Write its normal as $w=(a,a)$. The apple margin has score $a(1+2)+b=-1$, and the orange margin has score $a(4+4)+b=1$. Subtract the equations to get $5a=2$, then substitute $a=0.4$ into the first to get $b=-2.2$.

**Result:** $w=(0.4,0.4)$ and $b=-2.2$. Setting $f(x)$ to $0,-1,+1$ gives the boundary $x_1+x_2=5.5$ and margin lines $x_1+x_2=3,8$. The total width is $2/\sqrt{0.32}\approx3.54$.

![The apples lie on score −1 and the orange lies on score +1. A perpendicular arrow toward increasing score spans the margin, about 3.54.](../Figures/svm-margin.svg)

The arrow spans the two margin lines along the direction of $w$. The center line lies halfway between them.

A feature map such as $\phi(x)=(x_1,x_2,x_1x_2)$ can make curved patterns linearly separable. A kernel computes the mapped dot product without explicitly building the feature vector.

A kernel evaluates a feature-space inner product without explicitly constructing the feature vector. Prediction uses $f(x)=\sum_i\alpha_i y_i K(x_i,x)+b$. An RBF kernel is $K(x,z)=\exp(-\gamma\lVert x-z\rVert^2)$. Use $\gamma>0$ for the RBF kernel. Its decision boundary can be curved in the original space. Soft margin can also be used with a kernel.

![Original SVM slide showing data transformed into squared and interaction features to obtain linear separation.](../Figures/slides/svm-feature-transformation-p025.png)

*This separate example uses z₁ = x₁² and z₂ = x₁x₂. Its transformed coordinates allow a linear separator; the XOR example below uses a different map.*

### Worked example Mapped XOR

> **Question** #lecture-28 #adapted #class-like
>
> The points $(0,0),(0,1),(1,0),(1,1)$ have labels $(-1,+1,+1,-1)$. Map them to $(x_1,x_2,x_1x_2)$. Derive the hard-margin constraints and solve for the minimum-norm weights, bias, dual multipliers and margin width.

**Solution**

Take $(0,0),(0,1),(1,0),(1,1)$ with labels $(-1,+1,+1,-1)$ and map to $z=(x_1,x_2,x_1x_2)$. Hard-margin feasibility gives

$$
b\le-1,\quad w_2+b\ge1,\quad w_1+b\ge1,\quad w_1+w_2+w_3+b\le-1.
$$

XOR assigns opposite-corner points to the same class. The added product is 1 only at $(1,1)$, allowing that corner's score to change independently of the other three. Each inequality above comes from substituting one labeled point into $y_if(x_i)\ge1$.

**Constrained optimization.** Introduce nonnegative Lagrange multipliers $\alpha_i$, one per constraint. The Lagrangian combines the objective with those weighted constraints.

| KKT condition | Required check |
|---|---|
| Stationarity | Lagrangian derivatives are zero. |
| Primal feasibility | Original constraints are satisfied. |
| Dual feasibility | Multipliers are nonnegative. |
| Complementary slackness | Each multiplier–constraint product is zero. |

A nonzero multiplier therefore requires a tight margin constraint.

Use the Lagrangian

$$
\begin{aligned}
\mathcal L={}&\frac12(w_1^2+w_2^2+w_3^2)\\
&+\alpha_1(1+b)+\alpha_2(1-w_2-b)\\
&+\alpha_3(1-w_1-b)+\alpha_4(1+w_1+w_2+w_3+b).
\end{aligned}
$$

Stationarity gives

$$
\begin{aligned}
w_1&=\alpha_3-\alpha_4, & w_2&=\alpha_2-\alpha_4,\\
w_3&=-\alpha_4, & \alpha_1-\alpha_2-\alpha_3+\alpha_4&=0.
\end{aligned}
$$

Setting all four constraints to equality gives the candidate $b=-1$, $w_1=w_2=2$, $w_3=-4$. The stationarity equations give $\alpha_4=4$, $\alpha_2=\alpha_3=6$, $\alpha_1=8$. The candidate satisfies the KKT conditions:

- All constraints hold with equality, and all multipliers are nonnegative.
- Stationarity holds, including $-8+6+6-4=0$, the sum $\sum_i\alpha_i y_i$.
- Complementary slackness $\alpha_i[1-y_if(z_i)]=0$ holds for every point.

These KKT conditions certify the optimum of the convex hard-margin problem.

**Result:** $f(x)=2x_1+2x_2-4x_1x_2-1$ gives scores $(-1,+1,+1,-1)$. The width is $2/\sqrt{24}\approx0.40825$ in the transformed coordinates. Feature scaling or a different kernel changes that geometry.

### Common kernels and a prediction calculation

| Kernel | Formula and interpretation |
|---|---|
| Linear | $K(x,z)=x^Tz$ |
| Polynomial | $K(x,z)=(\gamma x^Tz+r)^d$; common valid choices use integer $d\ge1$ and $\gamma,r\ge0$ |
| RBF | $K(x,z)=e^{-\gamma\|x-z\|^2}$, $\gamma>0$ |
| Sigmoid | $K(x,z)=\tanh(\gamma x^Tz+r)$; validity depends on parameters and the input domain |

**Worked nonlinear feature example**

> **Question** #lecture-28
>
> A circular boundary of radius $1.4$ centered at the origin separates Blue inside from Orange outside. Use $z=x_1^2+x_2^2$ to classify $(0.8,0.6)$.

**Solution**

The boundary becomes the cutoff $z=1.4^2=1.96$. For the query, $z=0.8^2+0.6^2=1.00$.

**Result.** $1.00<1.96$, so the point is classified Blue. The curved boundary in the original input becomes a linear cutoff in the new feature.

Soft margin permits margin violations. A nonlinear feature map or kernel permits a nonlinear boundary in the original coordinates. For concentric data, adding $z_3=x_1^2+x_2^2$ makes a circular boundary $x_1^2+x_2^2=R^2$ a plane $z_3=R^2$. Keep radius and squared-radius thresholds consistent.

### Training and interpreting SVMs

The soft-margin objective equals a squared weight penalty plus $C$ times the sum of hinge losses. For a point with $y_if(x_i)<1$, the hinge subgradient with respect to $w$ is $-y_ix_i$. For $y_if(x_i)>1$ it is zero. At equality, either endpoint or a convex combination is valid. Include the regularizer’s gradient when updating the weights.

The dual chooses multipliers with $\alpha_i\ge0$ and $\sum_i\alpha_i y_i=0$. The soft-margin case adds $\alpha_i\le C$. It uses only inner products, which the kernel replaces. For a soft-margin support vector with $0<\alpha_i<C$, solve $y_if(x_i)=1$ to recover the bias. A support vector at the upper bound can lie inside the margin.

Written explicitly, the dual maximizes $\sum_i\alpha_i-\frac12\sum_{i,j}\alpha_i\alpha_jy_iy_jK(x_i,x_j)$ under the constraints above. For a linear kernel, the fitted normal is $\sum_i\alpha_i y_ix_i$. For a nonlinear kernel, evaluate the score using the support vectors. Examples with $\alpha_i=0$ do not contribute to this score.

| Decision | How to make it |
|---|---|
| Tune $C$ and RBF $\gamma$ | Use validation after scaling. Large $\gamma$ makes similarity fall off quickly. Large $C$ makes violations more expensive. |
| Extend to several classes | Fit one-versus-rest models or one-versus-one pairwise models and combine their scores or votes. |
| Estimate probabilities | The raw margin is a score. Platt scaling fits a sigmoid to out-of-sample scores so the resulting probability can be evaluated for calibration. |
| Compare feature subsets | Tune the feature selection and SVM together. For a linear model on comparable scales, coefficients can help rank features. Evaluate the selected subset on held-out data. |

## 7.4 K nearest neighbors

K-nearest neighbors predicts a new case from similar labeled examples. Most computation happens at prediction time, so KNN is called a **lazy learner**.

1. Store the labeled training examples.
2. Calculate distances from the query and sort them.
3. Select the K nearest examples.
4. Predict their majority class.

Small $K$ is sensitive to noise. Large $K$ can blur local patterns. Choose $K$ on validation data.

Distance compares feature vectors. For the class student query $(5,3)$ and record A $(2,1)$, Euclidean distance is $\sqrt{3^2+2^2}=\sqrt{13}$ and Manhattan distance is $|3|+|2|=5$. Numeric features should be put on comparable scales, or a large-unit feature can dominate proximity.

$$
d_E(x,z)=\sqrt{\sum_j(x_j-z_j)^2},\quad d_M(x,z)=\sum_j|x_j-z_j|,
$$

$$
d_p(x,z)=\left(\sum_j|x_j-z_j|^p\right)^{1/p}\quad(p\ge1).
$$

Minkowski with $p=1$ is Manhattan and $p=2$ is Euclidean. Hamming counts mismatched categorical/binary coordinates. Odd $K$ avoids an unweighted two-class vote tie. A multiclass vote or a tie at the distance cutoff still needs a rule.

| KNN variant | How the neighbors determine the answer |
|---|---|
| Classification | Majority vote of their labels. |
| Distance-weighted classification | Give closer neighbors more voting weight; define how exact matches and ties are handled. |
| Regression | Average neighboring targets, optionally using distance weights. |


### Worked student prediction

> **Question** #teacher-chat
>
> Training records (study hours, practice tests) are A $(2,1)$ Fail, B $(3,2)$ Fail, C $(4,2)$ Fail, D $(6,4)$ Pass, E $(7,5)$ Pass, F $(8,6)$ Pass. Classify G $(5,3)$ using Euclidean KNN with $K=3$ on the given feature scales.

**Solution**

For A, $d^2=(5-2)^2+(3-1)^2=13$. Compute the remaining squared distances and rank them:

| Neighbor | $d^2$ | Distance | Label |
|---|---:|---:|---|
| C | 2 | 1.4142 | Fail |
| D | 2 | 1.4142 | Pass |
| B | 5 | 2.2361 | Fail |
| E | 8 | 2.8284 | Pass |
| A | 13 | 3.6056 | Fail |
| F | 18 | 4.2426 | Pass |

The three closest records are C, D and B. The equal distances of C and D cause no selection ambiguity because both are included.

**Result:** Fail wins by 2 votes to 1.

### Worked fruit prediction and scale choice

> **Question** #teacher-chat
>
> Apples F1, F2, F3 have (weight in grams, diameter in cm) $(150,7.0),(170,7.5),(160,7.2)$. Oranges F4, F5, F6 have $(120,6.0),(130,6.2),(140,6.5)$. Predict the label of $(155,7.1)$ with Euclidean KNN, $K=3$, using raw units. Explain the effect of those units.

**Solution**

For F1, $d^2=5^2+0.1^2=25.01$. The full ranking is:

| Neighbor | Squared distance | Distance | Label |
|---|---:|---:|---|
| F1 | 25.01 | 5.0010 | Apple |
| F3 | 25.01 | 5.0010 | Apple |
| F2 | 225.16 | 15.0053 | Apple |
| F6 | 225.36 | 15.0120 | Orange |
| F5 | 625.81 | 25.0162 | Orange |
| F4 | 1226.21 | 35.0173 | Orange |

**Result:** the three closest fruits are Apples. Raw grams dominate these distances: changing weight units alone can alter proximity. For a practical model, fit scaling on training data and apply the same transform to each query; feature weighting is part of the model choice.

## 7.5 K means clustering

K-means groups unlabeled points around centers. It alternates between assigning points and updating centers to make each cluster more compact.

1. **Initialize:** choose K centers for unlabeled data.
2. **Assign:** put each point in its nearest center's cluster using squared Euclidean distance.
3. **Update:** replace each center by its assigned points' mean.
4. **Repeat:** stop when assignments stabilize, center changes become small or the iteration limit is reached.

The **centroid** $\mu_k$ is the mean of cluster $C_k$. It minimizes the cluster’s squared distances (WCSS). For points 2 and 4, center 3 costs 2, while center 2 costs 4.

$$
\mu_k=\frac1{|C_k|}\sum_{x\in C_k}x,\qquad
J=\operatorname{WCSS}=\sum_k\sum_{x\in C_k}\|x-\mu_k\|^2.
$$

**Convergence and limitations**

- **Objective:** each standard assignment/mean-update cycle cannot increase WCSS.
- **Local solution:** another initialization may produce a better grouping.
- **Sensitivity:** K, initialization, scaling and outliers affect the result.
- **Empty cluster:** its center can be reinitialized.

| | KNN | K-means |
|---|---|---|
| Input | Labeled training examples and a query | Unlabeled points |
| Meaning of $K$ | Number of neighbors used in a prediction | Number of clusters |
| Output | Predicted label or target | Cluster assignments and centroids |

### Worked eight-point clustering

> **Question** #ct2-2026-set-b #teacher-chat #adapted
>
> Apply K-means to partition P1–P8, $(2,3),(3,3),(3,4),(4,3),(8,7),(9,8),(8,9),(9,9)$, into two clusters. Use Euclidean distance and initial centers $(2,3)$ and $(8,7)$. Show the assignments and updated means, check the next assignment, and calculate final within-cluster sum of squares (WCSS). Which type of learning is this?

**Solution**

Use squared distances, which give the same nearest-center choices because square root preserves order. For P2 at $(3,3)$, the initial distances squared are $(3-2)^2+(3-3)^2=1$ and $(3-8)^2+(3-7)^2=41$. The smaller value assigns P2 to cluster 1.

| Point | Initial $d_1^2$ | Initial $d_2^2$ | Cluster | Updated $d_1^2$ | Updated $d_2^2$ |
|---|---:|---:|---:|---:|---:|
| P1 | 0 | 52 | 1 | 1.0625 | 69.8125 |
| P2 | 1 | 41 | 1 | 0.0625 | 57.8125 |
| P3 | 2 | 34 | 1 | 0.5625 | 48.3125 |
| P4 | 4 | 32 | 1 | 1.0625 | 47.8125 |
| P5 | 52 | 0 | 2 | 39.0625 | 1.8125 |
| P6 | 74 | 2 | 2 | 58.5625 | 0.3125 |
| P7 | 72 | 4 | 2 | 58.0625 | 0.8125 |
| P8 | 85 | 5 | 2 | 69.0625 | 0.8125 |

P1–P4 enter cluster 1 and P5–P8 enter cluster 2. Their means are

$$
\mu_1=\left(\frac{2+3+3+4}{4},\frac{3+3+4+3}{4}\right)=(3,3.25),
\qquad \mu_2=(8.5,8.25).
$$

The last two columns use these updated centers. Every point stays in the same cluster, so the next mean update changes nothing. Sum the assigned squared distances: cluster 1 contributes 2.75 and cluster 2 contributes 3.75.

**Result:** final centers $(3,3.25)$ and $(8.5,8.25)$, clusters P1–P4 and P5–P8, WCSS $=6.5$. K-means is unsupervised because it forms groups from features without target labels.

### Read the elbow as a tradeoff

The elbow is where the reduction in WCSS starts to become small compared with the previous reductions. The bend is a candidate for a compact clustering with fewer groups. Compare seeds and feature scaling before interpreting the elbow.


## 7.6 Decision trees

A decision tree classifies through questions such as “attendance above 75%?” followed by “study hours above 3?”.

| Part | Function |
|---|---|
| Root | First question |
| Internal node | Further feature test |
| Leaf | Predicted class |

Training selects questions that improve class purity; prediction follows the tests from root to leaf.

**Grow a tree**

1. At the current node, compare candidate feature tests on only the records reaching it.
2. Choose a split that improves class purity, and partition those records among its children.
3. Repeat for each child until it is pure or a stopping rule is met; assign a leaf prediction.

Numeric features can use threshold tests such as $x_j\le t$; categorical features can split by category. Pruning or stopping limits prevent memorizing small groups.

**ID3 split selection.** Choose the attribute with the largest information gain.

**Why information gain works**

- **Purity:** all records at a pure node have the same class.
- **Entropy:** measures class uncertainty; a 50–50 binary mix has 1 bit, while a pure node has 0.
- **Information gain:** uncertainty before a question minus the remaining weighted uncertainty.

For a split on $A$, $p_c$ are class proportions in node $S$, and $S_v$ are the child subsets. Weight each child's entropy by its fraction of records.

$$
H(S)=-\sum_c p_c\log_2p_c,\quad
IG(S,A)=H(S)-\sum_v\frac{|S_v|}{|S|}H(S_v).
$$

Treat $0\log_2 0$ as zero. Gini impurity also measures purity. Gain ratio divides information gain by the entropy of the branch sizes to penalize splits with many outcomes.

**Controlling overfitting**

- **Pre-pruning:** limit depth, minimum leaf size or split improvement.
- **Post-pruning:** remove branches whose complexity fails to improve validation performance.


### Worked tree from categorical records

> **Question** #teacher-chat
>
> Train an ID3 classifier for Play using the ten records below. Compare the root information gains for Outlook, Humidity and Wind, complete the pure leaves, and predict for (Sunny, High, Weak).
>
> | Record | Outlook | Humidity | Wind | Play |
> |---:|---|---|---|---|
> | 1 | Sunny | High | Weak | No |
> | 2 | Sunny | High | Strong | No |
> | 3 | Sunny | Normal | Weak | Yes |
> | 4 | Sunny | Normal | Strong | Yes |
> | 5 | Cloudy | High | Weak | Yes |
> | 6 | Cloudy | Normal | Strong | Yes |
> | 7 | Cloudy | High | Strong | Yes |
> | 8 | Rainy | High | Weak | Yes |
> | 9 | Rainy | Normal | Weak | Yes |
> | 10 | Rainy | Normal | Strong | No |

**Solution**

There are seven Yes and three No labels, so parent entropy is $-0.7\log_2(0.7)-0.3\log_2(0.3)=0.881291$ bits. For each split, count the labels in each child. For example, Rainy has two Yes and one No, giving entropy $-\tfrac23\log_2(\tfrac23)-\tfrac13\log_2(\tfrac13)=0.918296$. Rainy holds 3 of the 10 records, so its contribution to the weighted entropy is $0.3(0.918296)$. Information gain subtracts the total weighted entropy from the parent entropy.

| Feature | Child counts (Yes, No) | Weighted entropy | Information gain |
|---|---|---:|---:|
| Outlook | Sunny $(2,2)$; Cloudy $(3,0)$; Rainy $(2,1)$ | $0.4(1)+0.3(0)+0.3(0.918296)=0.675489$ | 0.205802 |
| Humidity | High $(3,2)$; Normal $(4,1)$ | $0.5(0.970951)+0.5(0.721928)=0.846439$ | 0.0348516 |
| Wind | Weak $(4,1)$; Strong $(3,2)$ | $0.5(0.721928)+0.5(0.970951)=0.846439$ | 0.0348516 |

Outlook gives the largest reduction. Cloudy is already pure Yes. Within Sunny, Humidity splits two No records from two Yes records, removing all 1 bit of uncertainty. Within Rainy, Wind separates two Yes records from one No record, removing all 0.918296 bits.

```text
Outlook
├── Cloudy → Yes
├── Sunny  → Humidity
│            ├── High   → No
│            └── Normal → Yes
└── Rainy  → Wind
             ├── Weak   → Yes
             └── Strong → No
```

**Result:** the query follows Sunny→High→No. Root gains are about $(0.205802,0.034852,0.034852)$ for Outlook, Humidity and Wind.

## 7.7 Agglomerative hierarchical clustering

**Hierarchical clustering** builds a tree of nested groups. **Agglomerative** clustering works bottom-up, starting with a separate cluster for each point and merging two clusters at a time. **Divisive** clustering works top-down, starting with one cluster and splitting it. A full hierarchy can be cut at different heights to obtain different numbers of clusters.

### Linkage and the distance table

The distance metric tells you how far apart **two points** are. The linkage rule tells you how far apart **two clusters** are. For each rule, compare only pairs with one point from each cluster.

| Linkage | Cluster distance | Effect |
|---|---|---|
| Single (nearest neighbor) | Minimum cross-cluster point distance | A chain of nearby points can connect distant groups. |
| Complete (farthest neighbor) | Maximum cross-cluster point distance | Favors groups whose points remain close across the merge. |
| Group average | Mean of all cross-cluster point distances | Uses every pair to measure separation. |

1. **Start with singletons.** Compute the point distances, usually Euclidean. The matrix is symmetric, so one triangle is enough.
2. **Merge the closest clusters.** Choose the **smallest entry** in the current table for either linkage. Record the entry as the merge height.
3. **Update the table.** After merging $A$ and $B$, use their old distances to each remaining cluster $C$. For single linkage, $D(A\cup B,C)=\min(D(A,C),D(B,C))$. For complete linkage, use the maximum of those two values. Group average weights the two old averages by the sizes of $A$ and $B$. Keep all distances between untouched clusters unchanged.
4. **Repeat and draw.** Continue to one cluster for a full dendrogram. Use unrounded distances to choose merges. If distances tie, follow the stated tie rule or give a consistent one.

### Reading a dendrogram

Leaves represent the original points. The **vertical height** of a join is the distance at which the clusters merged. To obtain clusters, draw a horizontal cut and group the leaves joined below it. The left-to-right order of the leaves can change if branches are flipped.

![Dendrogram with point labels and merge heights.](../Figures/hierarchical-dendrogram.png)

*A cut at 0.75 gives three clusters: $\{2,10,5,8,9\}$, $\{1,4\}$, and $\{3,6,7\}$.*

### Worked single and complete linkage

> **Question** #final-2023 #final-2024 #final-2025
>
> Using Euclidean distance, apply agglomerative clustering to the following points with **single linkage** and **complete linkage**. Draw both dendrograms.
>
> | Point | Coordinates |
> |---|---|
> | $P_1$ | $(0.07,0.83)$ |
> | $P_2$ | $(0.85,0.14)$ |
> | $P_3$ | $(0.66,0.89)$ |
> | $P_4$ | $(0.49,0.64)$ |
> | $P_5$ | $(0.80,0.46)$ |

**Solution**

**1. Calculate the point distances.** For example, $d_{34}=\sqrt{(0.66-0.49)^2+(0.89-0.64)^2}\approx0.3023$. Apply the same calculation to each pair.

| Point | 2 | 3 | 4 | 5 |
|---:|---:|---:|---:|---:|
| 1 | 1.0414 | 0.5930 | 0.4610 | 0.8184 |
| 2 | | 0.7737 | 0.6161 | 0.3239 |
| 3 | | | **0.3023** | 0.4522 |
| 4 | | | | 0.3585 |

**2. Make the first two merges.** Both linkages first merge 3 and 4 at 0.3023. Call the new cluster $A=\{3,4\}$. Replace the old distances involving 3 or 4 with these entries.

| Distance from $A$ to | Single linkage | Complete linkage |
|---|---:|---:|
| Point 1 | $\min(0.5930,0.4610)=0.4610$ | $\max(0.5930,0.4610)=0.5930$ |
| Point 2 | $\min(0.7737,0.6161)=0.6161$ | $\max(0.7737,0.6161)=0.7737$ |
| Point 5 | $\min(0.4522,0.3585)=0.3585$ | $\max(0.4522,0.3585)=0.4522$ |

The distance between 2 and 5 stays 0.3239. It is the smallest remaining entry under both rules, so merge them into $B=\{2,5\}$.

**3. Compare the three remaining pairs.** The active clusters are $\{1\}$, $A$, and $B$. To find $D(A,B)$, apply min or max to the distances from $A$ to points 2 and 5 in the preceding table.

| Candidate pair | Single linkage | Complete linkage |
|---|---:|---:|
| $A,B$ | $\min(0.6161,0.3585)=\mathbf{0.3585}$ | $\max(0.7737,0.4522)=0.7737$ |
| $\{1\},A$ | 0.4610 | **0.5930** |
| $\{1\},B$ | $\min(1.0414,0.8184)=0.8184$ | $\max(1.0414,0.8184)=1.0414$ |

**4. Finish each hierarchy.** Single linkage joins $A$ and $B$ first, then adds 1 at $\min(0.4610,0.8184)=0.4610$. Complete linkage adds 1 to $A$ first, then joins that cluster to $B$ at $\max(0.7737,1.0414)=1.0414$.

**Result**

| Linkage | Merges and heights |
|---|---|
| Single | $3$ with $4$ at **0.3023**, $2$ with $5$ at **0.3239**, $A$ with $B$ at **0.3585**, then add $1$ at **0.4610**. |
| Complete | $3$ with $4$ at **0.3023**, $2$ with $5$ at **0.3239**, $1$ with $A$ at **0.5930**, then join the two remaining clusters at **1.0414**. |

![Single- and complete-linkage dendrograms for the five points on the same distance scale.](../Figures/linkage-worked-dendrograms.svg)

*At height 0.40, single linkage gives two clusters. Complete linkage still gives three.*


## Exercises

- **7A.** For $z=\ln3$ and target 0, calculate the logistic probability and loss. #chapter-practice
- **7B.** For $A=\{(1,1),(2,1),(1,2)\}$ and $B=\{(4,4),(5,4),(4,5)\}$, calculate both within-class scatter matrices. Explain why negating a Fisher projection direction and threshold reverses the classification inequality. #chapter-practice
- **7C.** For $f(x)=3x_1+4x_2-2$ in canonical SVM scaling, give the unit normal, both margin equations, and total width. #chapter-practice
- **7D.** Classify $(6,3)$ with Euclidean KNN and $K=3$. Records A $(2,1)$, B $(3,2)$ and C $(4,2)$ are Fail. D $(6,4)$, E $(7,5)$ and F $(8,6)$ are Pass. Resolve an equal distance at the cutoff by record name. #chapter-practice
- **7E.** Train an ID3 tree using the records listed here. Compare the root information gains for Outlook, Humidity and Wind, then predict Play for (Rainy, Normal, Strong). Each tuple gives (Humidity, Wind, Play). #chapter-practice
  - Sunny: (High, Weak, No), (High, Strong, No), (Normal, Weak, Yes), (Normal, Strong, Yes).
  - Cloudy: (High, Weak, Yes), (Normal, Strong, Yes), (High, Strong, Yes).
  - Rainy: (High, Weak, Yes), (Normal, Weak, Yes), (Normal, Strong, No).
- **7F.** For inputs $(0,0),(0,1),(1,0),(1,1)$ with labels $(-1,+1,+1,-1)$, use the feature map $(x_1,x_2,x_1x_2)$. Fit a hard-margin SVM and verify primal feasibility, dual feasibility, stationarity and complementary slackness. #chapter-practice

## Answers

| Exercise | Answer |
|---|---|
| 7A | $p=0.75$, so $L=-\ln(1-0.75)\approx1.3863$. |
| 7B | Both class scatter matrices have diagonal $2/3$ and off-diagonal $-1/3$. Negating $w$ and the threshold negates both sides of the comparison, reversing the inequality. |
| 7C | Unit normal $(3/5,4/5)$. The margins are $3x_1+4x_2-2=\pm1$. Full width $2/5$. |
| 7D | Nearest records are D, C and E with squared distances $1,5,5$. Pass wins 2–1. |
| 7E | Outlook wins with gain $0.205802$. Rainy → Strong predicts No. |
| 7F | The XOR example gives $w=(2,2,-4),b=-1$, multipliers $(8,6,6,4)$; all margins equal 1 and KKT holds. |

---

[← Chapter 6](../06%20-%20Deep%20Learning/Deep%20Learning.md) · [Contents](../readme.md) · [Chapter 8 →](../08%20-%20Reinforcement%20Learning/Reinforcement%20Learning.md)

## Sources

- [Clustering slides](sources/09_Clustering.pdf) and [K-means and linkage slides](sources/10_K_Means_and_Hierarchical_Clustering.pdf)

- [KNN teacher simulation](../References/Teacher%20Chats/KNN%20-%20Simulation.md)
- [K-means teacher simulation](../References/Teacher%20Chats/K-means%20-%20Simulation.md)
- [Decision-tree teacher simulation](../References/Teacher%20Chats/Decision%20Trees%20-%20Simulation.md)
