# Chapter 7. Classification and Clustering

[Contents](../readme.md)

[[#7.1 Linear classification and logistic regression|Logistic regression]] · [[#7.2 Fisher LDA and Gaussian LDA|LDA]] · [[#7.3 Support vector machines|SVM]] · [[#7.4 K nearest neighbors|KNN]] · [[#7.5 K means clustering|K-means]] · [[#7.6 Decision trees|Trees]] · [[#7.7 Agglomerative hierarchical clustering|Hierarchical clustering]] · [[#Exercises]]

Examples are represented by **features**, such as study hours and attendance. In **supervised learning**, examples also have known targets $y$: classification predicts a category, whereas regression predicts a numerical quantity. **Clustering** instead groups unlabeled examples by similarity.

A linear score $w^Tx+b$ combines the features using learned weights and a bias. For example, $w=(1,0.5)$, $x=(2,3)$ and $b=-2$ give score $2+1.5-2=1.5$. Training learns weights from examples; prediction applies the learned rule to new inputs.

## 7.1 Linear classification and logistic regression

A **decision boundary** separates predicted classes. A weighted sum changes sign at $w^Tx+b=0$: this is a point in one dimension, a line in two, a plane in three and a **hyperplane** in higher dimensions. The vector $w$ points perpendicular to that boundary. Its length, or norm, is $\|w\|=\sqrt{\sum_jw_j^2}$. Data are linearly separable when some such boundary separates the classes without mistakes.

**From score to prediction**

| Model | Output | Decision rule |
|---|---|---|
| Linear classifier | $f(x)=w^Tx+b$ | Use the score's sign. |
| Logistic regression | $p=\sigma(f(x))$ | Predict class 1 at $p\ge0.5$; labels are $0/1$. |
| Linear regression | Unrestricted real-valued prediction | Fit a numeric target, commonly with squared loss. |

For $w\ne0$, signed distance from the boundary is $f(x)/\|w\|$. Logistic regression has linear log-odds and boundary $f(x)=0$ at threshold 0.5.

Logistic regression turns a score into a probability with sigmoid, $\sigma(z)=1/(1+e^{-z})$. Score 0 gives probability 0.5, so thresholding at 0.5 uses the same zero-score boundary. A **Bernoulli target** has two values, 0 and 1. The probability assigned to the observed answer is $p$ when $y=1$ and $1-p$ when $y=0$.

Multiplying these probabilities across examples gives their likelihood; training seeks a large likelihood. Taking its negative logarithm produces an additive loss and heavily penalizes confidently wrong answers.

For a Bernoulli target $y$, the likelihood of one example is $p^y(1-p)^{1-y}$. Its negative log is

$$
\ell=-y\ln p-(1-y)\ln(1-p).
$$

**Training logistic regression**

1. Calculate $p=\sigma(w^Tx+b)$ for each example.
2. For binary log loss, calculate gradients $(p-y)x$ and $p-y$.
3. Average within the batch and subtract the learning rate times each gradient; repeat.

**Why these gradients?** The log-loss derivative is $(p-y)/[p(1-p)]$. Multiplying by sigmoid's derivative $p(1-p)$ leaves $p-y$; differentiating the linear score supplies $x$ for the weights.

### Worked example Logistic learning

> **Question**
>
> Use logistic regression $p=\sigma(wx+b)$ and binary log loss. For $x=2,y=1,w=b=0$ and learning rate 0.1, calculate $p$, both gradients, the updated parameters and the new decision boundary at probability 0.5.

**Solution**

For binary log loss, the gradients are $(p-y)x$ for $w$ and $p-y$ for $b$. Subtract the learning rate times each gradient:

| Step | Calculation |
|---|---|
| Predict | $p=\sigma(0)=0.5$ |
| Weight gradient | $(0.5-1)2=-1$ |
| Bias gradient | $0.5-1=-0.5$ |
| Update | $w'=0-0.1(-1)=0.1$, $b'=0-0.1(-0.5)=0.05$ |
| Boundary | $0.1x+0.05=0$, so $x=-0.5$ |

**Result:** $(w',b')=(0.1,0.05)$; the new boundary is $x=-0.5$.

At $w=b=0$, every point has score zero. The first update produces a boundary but need not separate the full dataset. Batch training averages both parameter gradients over the current batch. A model $z=2x-7$ has boundary $x=3.5$; at $x=4.5$, $p=\sigma(2)=0.8808$. A linear regressor predicting marks might instead use $\hat m=10x+20$, giving 65 marks at 4.5 hours. The targets differ.

**Log loss**

> **Question**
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

### Thresholds, features, and model selection

A threshold $\tau$ predicts positive when $p\ge\tau$, equivalent to a score threshold $\ln[\tau/(1-\tau)]$. Raising the threshold usually trades recall for precision. With false-positive cost $C_{\mathrm{FP}}$ and false-negative cost $C_{\mathrm{FN}}$, predict positive if a calibrated $p$ exceeds $C_{\mathrm{FP}}/(C_{\mathrm{FP}}+C_{\mathrm{FN}})$.

- **Interactions and nonlinear transforms:** Adding $x_1x_2$ or $x_1^2$ lets the boundary curve in the original coordinates while staying linear in the expanded features.
- **Regularization:** Tune penalty strength using validation or cross-validation. Scale inputs where the penalty or optimizer is sensitive to their units.
- **Multiple classes:** Softmax regression estimates one probability distribution over mutually exclusive classes. One-versus-rest fits separate binary classifiers.

### Softmax regression and a complete multiclass loss check

For mutually exclusive classes, let $z_k=w_k^Tx+b_k$ be class logits. Define

$$
p_k=\frac{e^{z_k}}{\sum_je^{z_j}},\qquad
L=-\ln p_y,\qquad
\frac{\partial L}{\partial z_k}=p_k-\mathbf1[k=y].
$$

With logits $(\ln3,\ln2,0)$, probabilities are $(1/2,1/3,1/6)$. If the true class is 2, the loss is $\ln3\approx1.0986$ and the logit gradients are $(1/2,-2/3,1/6)$. Descent increases the target logit relative to its competitors. For a weight gradient, multiply the corresponding logit derivative by the input vector.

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

> **Question**
>
> Let $A=\{(1,1),(2,1),(1,2)\}$ and $B=\{(4,4),(5,4),(4,5)\}$. Find both means, within-class scatter and Fisher direction. Using equal priors and equal projected variances, find a midpoint threshold and classify $(2,3)$.

**Solution**

The means are $(4/3,4/3)$ and $(13/3,13/3)$. Each class scatter has diagonal $2/3$ and off-diagonal $-1/3$. For class A the deviations are $(-1,-1)/3$, $(2,-1)/3$, and $(-1,2)/3$. Sum their outer products to obtain $S_A$.

$$
S_A=\frac19\left[
\begin{pmatrix}1&1\\1&1\end{pmatrix}+
\begin{pmatrix}4&-2\\-2&1\end{pmatrix}+
\begin{pmatrix}1&-2\\-2&4\end{pmatrix}
\right]=
\begin{pmatrix}2/3&-1/3\\-1/3&2/3\end{pmatrix}.
$$

B is a translation of A, so $S_B=S_A$.

$$
S_W=\begin{bmatrix}4/3&-2/3\\-2/3&4/3\end{bmatrix}.
$$

Inverting $S_W$ and applying it to the mean difference gives

$$
S_W^{-1}=\begin{bmatrix}1&1/2\\1/2&1\end{bmatrix},\quad
S_W^{-1}(3,3)^T=(4.5,4.5)^T.
$$

Use the equivalent direction $(1,1)$. The projected means are $8/3$ and $26/3$. With equal priors and equal projected variances, the midpoint threshold is $17/3$. Predict B when $x_1+x_2>17/3$.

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

Many lines may separate two classes. A **support vector machine** chooses the separator with the widest clear gap to the nearest training points. This **margin** makes the decision less sensitive to small input changes. The points that determine the fitted separator are **support vectors**. Hard margin requires perfect separation; soft margin allows violations at a cost.

The SVM convention here uses labels $y_i\in\{-1,+1\}$. The score $f(x)$ determines the side of the boundary. The product $y_if(x_i)$ is the signed score relative to the true label.

Multiplying all score parameters by a positive constant leaves the class predictions unchanged. SVM fixes that arbitrary scaling by placing the margin planes at scores $+1$ and $-1$. Then $y_if(x_i)\ge1$ means example $i$ is on the correct side and beyond its margin. The objective $\frac12\|w\|^2$ is the quantity minimized; the constraints state which solutions are allowed. In soft margin, $\xi_i\ge0$ records a shortfall from the margin and $C>0$ sets its cost.

![Original SVM slide comparing candidate linear boundaries for two classes.](../Figures/slides/svm-boundary-choice-p009.png)

*Compare the candidate boundaries: maximum margin favors the separator with the largest minimum distance to the training points.*

| Model | Objective and constraints |
|---|---|
| Hard margin | Minimize $\frac12\lVert w\rVert^2$ with $y_i(w^Tx_i+b)\ge1$ |
| Soft margin | Minimize $\frac12\lVert w\rVert^2+C\sum_i\xi_i$ with $y_i(w^Tx_i+b)\ge1-\xi_i,\;\xi_i\ge0$ |

To derive the width, move a distance $d$ along the unit normal $w/\lVert w\rVert$. The score increases by $d\lVert w\rVert$. Going from $f(x)=-1$ to $f(x)=1$ requires a score change of 2, hence $d=2/\lVert w\rVert$. Maximizing that distance gives the hard-margin objective.

For soft margin, the smallest feasible slack is $\xi_i=\max(0,1-y_if(x_i))$, the hinge loss. If $y_if(x_i)=0.4$, the point is correctly classified but incurs slack $0.6$. If $y_if(x_i)=-0.4$, the point is misclassified and incurs slack $1.4$. Larger $C$ penalizes violations more strongly.

**Worked maximum-margin boundary.**

> **Question**
>
> Apples (class $-1$) lie at $(1,2),(2,1)$ and an orange (class $+1$) lies at $(4,4)$. Find the canonical hard-margin SVM weights and bias, decision boundary, margin lines and total margin width.

**Solution**

Two apples lie at $(1,2)$ and $(2,1)$, and the nearest orange is at $(4,4)$. The apple hull touches the margin on the segment joining those apples. The nearest point on that segment to the orange is $(1.5,1.5)$. The line between these two hull points has direction $(1,1)$, so write $w=(a,a)$. The margin equations are $3a+b=-1$ and $8a+b=1$. Subtracting gives $a=0.4$ and then $b=-2.2$.

**Result:** $w=(0.4,0.4)$ and $b=-2.2$. Setting $f(x)$ to $0,-1,+1$ gives the boundary $x_1+x_2=5.5$ and margin lines $x_1+x_2=3,8$. The total width is $2/\sqrt{0.32}\approx3.54$.

![The apples lie on score −1 and the orange lies on score +1. A perpendicular arrow toward increasing score spans the margin, about 3.54.](../Figures/svm-margin.svg)

The arrow spans the two margin lines along the direction of $w$. The center line lies halfway between them.

A curved pattern can become separable after adding useful features. For example, $(x_1,x_2)$ may be expanded to $\phi(x)=(x_1,x_2,x_1x_2)$, using a feature map $\phi$. Kernel methods calculate the transformed dot product directly, often avoiding a large explicit feature vector.

A kernel evaluates a feature-space inner product without explicitly constructing the feature vector. Prediction uses $f(x)=\sum_i\alpha_i y_i K(x_i,x)+b$. An RBF kernel is $K(x,z)=\exp(-\gamma\lVert x-z\rVert^2)$. Use $\gamma>0$ for the RBF kernel. Its decision boundary can be curved in the original space. Soft margin can also be used with a kernel.

![Original SVM slide showing data transformed into squared and interaction features to obtain linear separation.](../Figures/slides/svm-feature-transformation-p025.png)

*This separate example uses z₁ = x₁² and z₂ = x₁x₂. Its transformed coordinates allow a linear separator; the XOR example below uses a different map.*

### Worked example Mapped XOR

> **Question**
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

**Kernel prediction example**

> **Question**
>
> Use support points $(x_1,y_1)=(0,-1)$ and $(x_2,y_2)=(2,+1)$, coefficients $\alpha_1=\alpha_2=1$, bias 0 and RBF $\gamma=1$. Find the decision score and predicted class for $x=1.5$.

**Solution**

The query is 1.5 units from the negative support point and 0.5 from the positive support point. Their RBF similarities are $e^{-2.25}$ and $e^{-0.25}$. Multiply each similarity by the point's signed coefficient $\alpha_i y_i$, then add the bias.

**Result:** $f(1.5)=-e^{-2.25}+e^{-0.25}\approx0.67340$, so predict $+1$. Training supplies the coefficients. The sign of the score gives the class.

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

Distance compares feature vectors. For $(1,1)$ and $(0,2)$, Euclidean distance is $\sqrt{1^2+(-1)^2}=\sqrt2$; Manhattan distance is $|1|+|-1|=2$. Numeric features should be put on comparable scales, or a large-unit feature can dominate proximity.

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

> **Question**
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

> **Question**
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

The **centroid** $\mu_k$ is the mean of the points assigned to cluster $C_k$. WCSS adds each point's squared distance from its own center, measuring cluster compactness. The mean is used because it minimizes squared distances for a fixed group; for one-dimensional points 2 and 4, center 3 gives total squared distance 2, while center 2 gives 4.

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

> **Question**
>
> Cluster P1–P8: $(2,3),(3,3),(3,4),(4,3),(8,7),(9,8),(8,9),(9,9)$ using $K=2$, initial centers $(2,3)$ and $(8,7)$, and Euclidean distance. Show the assignment and mean update, verify the next assignment, and find final WCSS.

**Solution**

Use squared distances, which give the same nearest-center choices:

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

**Result:** final centers $(3,3.25)$ and $(8.5,8.25)$, clusters P1–P4 and P5–P8, WCSS $=6.5$.

### Read the elbow as a tradeoff

Suppose the best WCSS found for $K=1,2,3,4$ is $100,40,32,27$. The successive improvements are $60,8,5$, making $K=2$ a candidate elbow. Compare seeds and feature scaling before interpreting the elbow.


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

> **Question**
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

There are seven Yes and three No labels, so parent entropy is $H(0.7,0.3)=0.881291$ bits. Count labels directly from the records before calculating each weighted child entropy.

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

Start with one cluster per point. Merge the two closest clusters, recompute distances between clusters, and repeat. A **dendrogram** records the merges. Its leaves represent individual points and the height of each join is the distance at that merge. Cut the tree horizontally to obtain a partition.

| Linkage | Distance between clusters | Effect |
|---|---|---|
| Single | Smallest distance between a point in each cluster | Can join groups through a chain of nearby points |
| Complete | Largest distance between a point in each cluster | Favors groups whose members stay close across the merge |

![Dendrogram with point labels and merge heights.](../Figures/hierarchical-dendrogram.png)

A cut at height 0.75 leaves three groups. The joins at about 0.78 and 0.90 lie above the cut.

### Worked single and complete linkage

> **Question**
>
> Use Euclidean distance to build the single- and complete-linkage dendrograms for $P_1=(0.07,0.83)$, $P_2=(0.85,0.14)$, $P_3=(0.66,0.89)$, $P_4=(0.49,0.64)$ and $P_5=(0.80,0.46)$.

**Solution**

For points 3 and 4, $d_{34}=\sqrt{(0.66-0.49)^2+(0.89-0.64)^2}=0.3023$. The upper triangle contains every pairwise distance.

| Point | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|
| 1 | 1.0414 | 0.5930 | 0.4610 | 0.8184 |
| 2 | | 0.7737 | 0.6161 | 0.3239 |
| 3 | | | 0.3023 | 0.4522 |
| 4 | | | | 0.3585 |

Both methods first merge 3 with 4 and then 2 with 5. For clusters $\{3,4\}$ and $\{2,5\}$, the smallest cross-distance is $d_{45}=0.3585$ and the largest is $d_{23}=0.7737$. Single linkage therefore joins those clusters next. Under complete linkage, point 1 is only 0.5930 from $\{3,4\}$ using the largest cross-distance, so it joins that cluster first.

**Result**

Read each row from left to right. Each parenthesis gives a branch of the dendrogram and its join height.

| Linkage | Joins in order |
|---|---|
| Single | $(3,4)$ at 0.3023 → $(2,5)$ at 0.3239 → $(\{3,4\},\{2,5\})$ at 0.3585 → add 1 at 0.4610 |
| Complete | $(3,4)$ at 0.3023 → $(2,5)$ at 0.3239 → add 1 to $\{3,4\}$ at 0.5930 → join the two remaining clusters at 1.0414 |

## Exercises

- **7A.** For $z=\ln3$ and target 0, calculate the logistic probability and loss.
- **7B.** Reproduce the two scatter matrices in the Fisher example. Explain why changing the sign of $w$ reverses the threshold inequality.
- **7C.** For $f(x)=3x_1+4x_2-2$ in canonical SVM scaling, give the unit normal, both margin equations, and total width.
- **7D.** In the student KNN example, predict for a query $(6,3)$ with $K=3$. Resolve any tie at the cutoff by record name.
- **7E.** Recompute the three root gains in the Play example, then predict for (Rainy, Normal, Strong).
- **7F.** Write and verify all four mapped XOR KKT conditions.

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
