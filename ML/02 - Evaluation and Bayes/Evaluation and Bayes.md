# Chapter 2. Evaluating Hypotheses and Bayesian Learning

[Contents](../readme.md)

[Evaluation](#21-estimate-performance-from-a-sample) · [Bayesian decisions](#22-bayes-rule-concept-learning-and-optimal-decisions) · [Naive Bayes and networks](#23-naive-bayes-and-belief-networks) · [Exercises](#exercises)

This chapter answers two questions: **how reliable is a learned model's measured performance**, and **how should evidence change a prediction**? The first uses sampling and evaluation; the second uses Bayesian reasoning.

## 2.1 Estimate performance from a sample

A **confusion matrix** shows whether errors come from flagging negatives or missing positives. Declare the positive class first. If fraud is 1% of cases, predicting “not fraud” every time reaches 99% accuracy with zero fraud recall.

Let $TP$, $TN$, $FP$, and $FN$ denote true positives, true negatives, false positives, and false negatives. Let $n$ be their total. In the F1 formula, $P$ is precision and $R$ is recall.

| Metric | Formula | Question it answers |
| --- | --- | --- |
| Accuracy | $(TP+TN)/n$ | What fraction of predictions are correct? |
| Precision | $TP/(TP+FP)$ | Of the predicted positives, how many are positive? |
| Recall (sensitivity) | $TP/(TP+FN)$ | Of the actual positives, how many were found? |
| Specificity | $TN/(TN+FP)$ | Of the actual negatives, how many were correctly cleared? |
| F1 | $2PR/(P+R)$ | How well do precision and recall balance? |

**Sampling uncertainty.** Test accuracy is measured on a sample, so a different sample can give a different score. For a fixed classifier on independent, representative cases:

$$
SE=\sqrt{\frac{\hat p(1-\hat p)}{n}},\qquad
\text{approximate 95% interval}=\hat p\pm1.96\,SE.
$$

- **Why sample size helps:** standard error decreases like $1/\sqrt n$.
- **Assumptions:** the binomial model needs independent cases and a fixed classifier.
- **Boundary cases:** use Wilson or exact intervals for small samples or proportions near 0 or 1.
- **Limit:** a larger sample reduces variability, not bias from an unrepresentative test set.

**Worked example Classifier evaluation.**

> **Question**
>
> A classifier has $TP=30,TN=50,FP=10,FN=10$. Calculate accuracy, precision, recall, F1, the accuracy standard error and an approximate 95% accuracy interval. Assume independent representative test cases.

**Solution**

| Quantity | Calculation |
|---|---|
| Accuracy | $(30+50)/100=0.80$ |
| Precision | $30/(30+10)=0.75$ |
| Recall | $30/(30+10)=0.75$ |
| F1 | $2(0.75)(0.75)/(0.75+0.75)=0.75$ |
| Standard error | $\sqrt{0.8(0.2)/100}=0.04$ |
| Approximate interval | $0.80\pm1.96(0.04)$ |

**Result:** Accuracy 80%; precision, recall and F1 75%; approximate accuracy interval $[0.7216,0.8784]$.

| Actual class | Predicted positive | Predicted negative |
| --- | ---: | ---: |
| Positive | TP = 30 | FN = 10 |
| Negative | FP = 10 | TN = 50 |

Read **down the predicted-positive column** to calculate precision, $30/(30+10)$. Read **across the actual-positive row** to calculate recall, $30/(30+10)$.

**Worked spam classification.**

> **Question**
>
> Of 50 spam emails, a classifier flags 40. Of 50 other emails, it clears 30. Find its accuracy, precision, recall and F1 with spam as the positive class.

**Solution**

The remaining 10 spam emails are misses and the other 20 normal emails are false alarms. There are $40+20=60$ flagged emails and $40+10=50$ actual spam emails. Thus precision is $40/60$ and recall is $40/50$. Accuracy counts both correct groups, $(40+30)/100$. Using the same counts, $F_1=2TP/(2TP+FP+FN)=80/110$.

**Result:** Accuracy $70\%$, precision $66.7\%$, recall $80\%$, and F1 $72.7\%$.

**Arithmetic mean and F1.** The confusion matrix above gives equal precision and recall, so both means are 75%. These separate examples show what happens when the scores differ.

| Precision | Recall | Arithmetic mean | Harmonic mean (F1) |
| ---: | ---: | ---: | ---: |
| 100% | 25% | 62.5% | 40% |
| 62.5% | 62.5% | 62.5% | 62.5% |

Both pairs have the same arithmetic mean. F1 is lower for the first pair because the model finds only one in four actual positives.

### ROC, tied scores and the ranking interpretation of AUC

For a declared positive class, $TPR=TP/(TP+FN)$ and $FPR=FP/(FP+TN)$. Vary a score threshold to trace ROC; one threshold produces one operating point.

> **Question**
>
> Positive examples have scores $0.9,0.6$ and negatives have scores $0.6,0.1$. Predict positive when score $\ge t$. Trace the ROC and find its area.

**Solution**

Move equal-score examples together as the threshold falls.

| Threshold $t$ | TP | FP | TPR | FPR |
|---|---:|---:|---:|---:|
| Above $0.9$ | 0 | 0 | 0 | 0 |
| $0.9$ | 1 | 0 | $1/2$ | 0 |
| $0.6$ | 2 | 1 | 1 | $1/2$ |
| $0.1$ | 2 | 2 | 1 | 1 |

The ROC coordinates are $(FPR,TPR)$. Trapezoidal area is

$$
AUC=\frac12\frac{0.5+1}{2}+\frac12\frac{1+1}{2}=0.875.
$$

**Result.** AUC is 0.875. The ranking check gives three wins and one tie out of four positive–negative pairs. AUC measures ranking across thresholds.

### Sampling and comparison design

| Situation | Appropriate comparison |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| One fixed classifier on a representative test sample | Report the observed proportion, sample size, and uncertainty interval. With independent cases, standard error falls like $1/\sqrt n$. |
| Two fixed classifiers on the same test cases | Use paired outcomes. McNemar’s statistic uses the cases on which only one classifier was correct. For few disagreements, use an exact binomial test on those cases. |
| Two algorithms that must be trained and tuned | Train and tune both under the same split protocol, then compare scores on the same held-out data. Repeated splits or nested cross-validation can assess sensitivity to training data. Overlapping folds do not give independent scores. |

For McNemar’s test, let $b$ count test cases only A gets right and $c$ count cases only B gets right. With enough discordant cases, $(b-c)^2/(b+c)$ is approximately chi-squared with one degree of freedom under equal error rates. For $b=18,c=6$, the statistic is 6. Use comparable tuning budgets when comparing learning algorithms.

## 2.2 Bayes' rule, concept learning, and optimal decisions

```text
Prior P(h) ---+                       +--> Posterior P(h | D)
              |                       |
              +--> Multiply --> Normalize
              |                across hypotheses
Likelihood ---+
P(D | h)
```

*Read the diagram:* Weight each hypothesis by prior times likelihood, then divide by the total weight.

**Bayesian updating.** Begin with a prior belief about a hypothesis, check how well it explains the observations, then normalize to obtain a posterior. The same joint probability can be written two ways:

$$
P(h,D)=P(D\mid h)P(h)=P(h\mid D)P(D).
$$

Dividing by $P(D)$ gives Bayes' rule. The evidence is common to all candidate hypotheses, so it can be omitted when only ranking them.

$$
\begin{aligned}
P(h\mid D)&=\frac{P(D\mid h)P(h)}{P(D)},\\
h_{\rm MAP}&=\arg\max_h P(D\mid h)P(h),\\
h_{\rm ML}&=\arg\max_h P(D\mid h).
\end{aligned}
$$

For events $A$ and $B$, $P(A\mid B)=P(A,B)/P(B)$ when $P(B)>0$. Conditional independence means $P(A,B\mid C)=P(A\mid C)P(B\mid C)$.

| Term | Definition | Example |
| --- | --- | --- |
| Prior $P(h)$ | Probability assigned to a hypothesis before observing the data $D$. | The prevalence of a condition before a test result is known. |
| Likelihood $P(D\mid h)$ | Probability of observing the data under a specified hypothesis. | The probability of a positive result given that the condition is present. |
| Evidence $P(D)$ | Overall probability of the observed data, summed over the possible hypotheses. | The probability of a positive test across the entire population. |
| Posterior $P(h\mid D)$ | Updated probability of a hypothesis after observing the data. | The probability of the condition given a positive result. |

### Worked study habits problem

> **Question**
>
> A student studies regularly with probability $0.60$. The probability of high marks is $0.80$ for regular study and $0.30$ for irregular study. Given high marks, which study habit is more likely?

**Solution**

Let $H$ denote high marks and $R$ regular study. The two ways to obtain high marks have joint probabilities $0.60(0.80)=0.48$ and $0.40(0.30)=0.12$. Their sum is $P(H)=0.60$. Restrict attention to that group and normalize:

$$
P(R\mid H)=\frac{0.48}{0.60}=0.80,\qquad
P(R^c\mid H)=\frac{0.12}{0.60}=0.20.
$$

**Result:** Regular study is more likely, with posterior probability 80% versus 20%.

### Total probability and a diagnostic test

If $B_1,\ldots,B_k$ are mutually exclusive and together cover all possibilities, the **law of total probability** states

$$
P(A)=\sum_{i=1}^k P(A\mid B_i)P(B_i),
$$

where the conditioning events have positive probability. For a condition $M$ and a symptom $S$, split the population into those with and without the condition: $P(S)=P(S\mid M)P(M)+P(S\mid M^c)P(M^c)$.

**Worked example Bayes with known evidence.**

> **Question**
>
> In this probability exercise, $P(S\mid M)=1/2$, $P(M)=1/5000$ and $P(S)=1/20$, where M is meningitis and S is a stiff neck. Find $P(M\mid S)$.

**Solution**

The overall symptom rate is already given, so Bayes’ rule can be applied directly:

$$
P(M\mid S)=\frac{P(S\mid M)P(M)}{P(S)}
=\frac{(1/2)(1/5000)}{1/20}
=\frac{1}{500}=0.2\%.
$$

**Result:** $P(M\mid S)=0.2\%$. Under these assumptions, an expected 10,000 cases contain 500 with the symptom and 1 with both the condition and symptom.

The same split applies when the overall symptom rate is unknown. Then compute it from the two branches, as in the next example.

**Worked example Bayes with computed evidence.**

> **Question**
>
> A probability model has prevalence 0.008, sensitivity 0.98 and false-positive rate 0.03. Find the probability of the condition given a positive result.

**Solution**

Use an expected population of 100,000:

1. **Condition present:** $100000(0.008)=800$; positive results $800(0.98)=784$.
2. **Condition absent:** 99,200; positive results $99200(0.03)=2976$.
3. **Normalize positive results:** $784/(784+2976)\approx0.2085$.

**Result:** The posterior is about 20.9%. With equal costs for the two types of error, the more probable hypothesis is absence of the condition. A decision with different error costs may use a different threshold.

**Follow both positive branches.** Of the 3,760 positive results, 784 come from people with the condition.

```text
100,000 people
|-- Condition present: 800
|   |-- Test positive: 784
|   `-- Test negative: 16
`-- Condition absent: 99,200
    |-- Test positive: 2,976
    `-- Test negative: 96,224
```

### Comparing Bayesian decisions

| Method | Definition | What it chooses |
| --- | --- | --- |
| Maximum likelihood (ML) | Maximizes $P(D\mid h)$. | The hypothesis under which the observed data are most likely. |
| Maximum a posteriori (MAP) | Maximizes $P(h\mid D)$. | The hypothesis with the highest posterior probability. With uniform priors, MAP and ML give the same maximizers. |
| Bayes-optimal classification | Under zero–one loss, maximizes $\sum_h P(c\mid x,h)P(h\mid D)$ over classes $c$. | The class with the highest posterior predictive probability. |
| Gibbs classification | Samples one hypothesis from the posterior and uses its prediction. | A class from the sampled hypothesis. |

For example, three hypotheses have posterior probabilities $0.4,0.3,0.3$ and predict positive, negative, and negative. The MAP hypothesis predicts positive. Bayes-optimal classification predicts negative with probability mass $0.6$. Gibbs classification predicts negative with probability $0.6$ over repeated draws.

In deterministic, noise-free concept learning, hypotheses that disagree with any training label have zero likelihood. The remaining hypotheses form the **version space** and share posterior mass equally under a uniform prior.

**Brute-force concept learning**

1. Enumerate candidate hypotheses.
2. Multiply each prior by its likelihood.
3. Normalize by the total weight.
4. Select the largest posterior, or average predictions over hypotheses.

For priors $(0.6,0.4)$ and likelihoods $(0.2,0.5)$, weights are $(0.12,0.20)$ and posteriors are $(0.375,0.625)$. In deterministic noise-free concept learning, a hypothesis consistent with all observed labels has likelihood 1; a contradiction gives likelihood 0. New examples can eliminate hypotheses from the version space.

Enumerating hypotheses to compute the exact posterior can be expensive. In the Bayesian setting where the true hypothesis and the Gibbs hypothesis are independent draws from the same posterior, the expected zero–one error of Gibbs is at most twice the Bayes-optimal error.

**Likelihood and model complexity.** Independent Gaussian errors of fixed variance make maximum likelihood equivalent to minimizing squared error. Independent Bernoulli targets give binary cross-entropy as the negative log-likelihood. With ideal code lengths $-\log_2 p$, MAP minimizes $-\log_2 P(h)-\log_2 P(D\mid h)$. This illustrates minimum description length: a more complex model must explain the data well enough to justify its longer description.

## 2.3 Naive Bayes and belief networks

**Why the naive assumption helps.** Estimating a probability for every possible combination of features may require enormous data. Naive Bayes instead estimates each feature's distribution within each class. Multiplying those terms is justified by conditional independence given the class; it is an approximation when features remain dependent.

For each candidate class $c$, compute the score $P(c)\prod_j P(x_j\mid c)$. For a categorical feature with $K$ possible values, add-one smoothing gives $(\text{count}+1)/(\text{class count}+K)$. For multinomial text classification, class priors count **documents** and word likelihoods count **tokens**.

**Naive Bayes: fit, score, choose**

1. **Fit:** estimate class priors and each feature's distribution within each class.
2. **Score:** multiply the prior by the feature likelihoods, or add their logs to avoid underflow.
3. **Choose:** take the largest score. Divide scores by their sum only when a posterior probability is required.

| Variant | Feature model | Suitable input |
|---|---|---|
| Categorical | Frequency of each category within a class | Outlook, payment type |
| Multinomial | Token counts within a class | Word-count vectors |
| Bernoulli | Presence and absence probabilities | Binary word-presence vectors |
| Gaussian | Mean and variance per feature and class | Continuous measurements |

**Why smooth counts?** An unseen category otherwise contributes a zero factor, wiping out the whole class score. Pseudocounts avoid that; their denominator must match the chosen feature model.

**Worked example Text classification.**

> **Question**
>
> The vocabulary is free, win, meeting. Spam token counts are $(3,2,0)$; ham counts are $(0,1,4)$. The class document priors are equal. Classify “free win” with add-one smoothing and calculate the normalized spam posterior.

**Solution**

Each class has five tokens and three vocabulary entries, so every smoothed denominator is $5+3=8$.

| Class | Score for “free win” | Result |
| --- | ---: | --- |
| Spam | $0.5(4/8)(3/8)=0.09375$ | Larger score |
| Ham | $0.5(1/8)(2/8)=0.015625$ | Smaller score |

**Result:** predict spam, with normalized posterior $6/7$. For longer documents, sum log probabilities. A word that occurs twice contributes twice in the multinomial model.

### Categorical Naive Bayes by hand

**Worked example Categorical Naive Bayes.**

> **Question**
>
> There are 9 Yes and 5 No training days. Using the frequency table below, classify a new day with Sunny outlook, Cool temperature, High humidity and Strong wind, without smoothing. Find its normalized No posterior.

| Evidence | Given Yes | Given No |
| --- | ---: | ---: |
| Class prior | $9/14$ | $5/14$ |
| Sunny outlook | $2/9$ | $3/5$ |
| Cool temperature | $3/9$ | $1/5$ |
| High humidity | $3/9$ | $4/5$ |
| Strong wind | $3/9$ | $3/5$ |

**Solution**

| Class | Prior times conditional probabilities |
|---|---|
| Yes | $(9/14)(2/9)(3/9)(3/9)(3/9)\approx0.0053$ |
| No | $(5/14)(3/5)(1/5)(4/5)(3/5)\approx0.0206$ |

1. Count each feature value within each class. For example, 3 of the 9 Yes days have Strong wind.
2. Multiply the prior by the four conditional probabilities in each column.
3. Normalize the No score by the sum of both scores.

**Result:** choose **No**, with posterior about $0.795$ under this model.

Without smoothing, a single unseen feature value can zero out an entire score. With add-$\alpha$ smoothing, use $(n_{vc}+\alpha)/(n_c+K\alpha)$ for a categorical feature with $K$ possible values. For text, replace $n_c$ with the number of training tokens in the class and $K$ with the vocabulary size.

A more general **$m$-estimate** is $(n_{vc}+m p_v)/(n_c+m)$, where $p_v$ is the prior probability of value $v$ and $m$ is the weight of that prior in equivalent observations. Add-one smoothing uses $p_v=1/K$ and $m=K$.

The bag-of-words model is efficient for sparse text. Correlated features can effectively count the same evidence twice, and its probabilities may be poorly calibrated.

### Bayesian belief networks

Naive Bayes imposes one simple dependence structure. A belief network allows a richer one: arrows specify which variables directly influence each variable's conditional distribution. An arrow describes probabilistic dependence; a causal interpretation requires additional assumptions.

![Bayesian network linking storm, lightning, campfire and forest fire, with a conditional probability table.](../Figures/slides/bayesian-belief-network.png)

*Each node has a distribution conditioned on its parents. The table gives a different campfire distribution for each storm and bus-group combination.*

A **Bayesian belief network** is a directed acyclic graph in which $P(X_1,\dots,X_m)=\prod_iP(X_i\mid\operatorname{pa}(X_i))$. If $A\to B$ and $A\to C$, then $P(A,B,C)=P(A)P(B\mid A)P(C\mid A)$. Knowing $A$ makes $B$ and $C$ conditionally independent in this graph.

A node’s conditional probability table gives one distribution for each assignment of its parents. To infer a marginal, clamp any evidence and sum the joint product over unobserved variables. For example, $P(B)=\sum_a P(A=a)P(B\mid A=a)$. Variable elimination organizes these sums to avoid repeated work. With fully observed training data and a fixed graph, estimate each table from counts within each parent configuration. With missing or hidden variables, expected counts can replace observed counts.

When the network structure is known but some variables are hidden, one option is to maximize the observed-data log-likelihood by gradient ascent. For a conditional probability entry $w_{ijk}$, the contribution of one observation to its gradient is the posterior expected count of that entry divided by $w_{ijk}$, for $w_{ijk}>0$.

Each conditional probability row must stay nonnegative and sum to 1. If the graph itself is unknown, learning its edges also requires a structure search or a separate procedure.

**Worked example Belief-network inference.**

> **Question**
>
> Given $P(A=1)=0.3$, $P(B=1\mid A=1)=0.8$ and $P(B=1\mid A=0)=0.1$, calculate $P(B=1)$ and then $P(A=1\mid B=1)$.

**Solution**

$$
P(B=1)=0.3(0.8)+0.7(0.1)=0.31.
$$

**Result:** $P(B=1)=0.31$ and $P(A=1\mid B=1)=0.24/0.31\approx0.7742$. Inference combines the alternatives for the unknown parent; it does not simply copy a conditional-table entry.

### Learning with latent variables

**Expectation–maximization (EM)** alternates estimating hidden assignments and refitting parameters. Neither can be solved by simply counting labels because those labels are unobserved.

| Step | Operation | Gaussian-mixture interpretation |
|---|---|---|
| E | Infer expected assignments using current parameters. | Give each point a probability of belonging to each component. |
| M | Maximize expected complete-data log-likelihood. | Refit component parameters using those probabilities as weights. |

In an HMM, expected state and transition counts replace component memberships. Exact EM cannot decrease observed-data likelihood, but can converge to different local solutions from different initializations.

**Worked example EM mean updates.**

> **Question**
>
> Two Gaussian components have equal prior weights and the same known variance, but unknown means. Explain how one EM iteration assigns points and updates the means.

**Solution**

1. **E-step:** normalize each component’s weighted density to obtain responsibility $r_{ik}$ for point $x_i$.
2. **M-step:** update each mean using $\mu_k=\sum_i r_{ik}x_i/\sum_i r_{ik}$.
3. **Repeat:** continue until improvement is small.

**Result:** Each point contributes to both means in proportion to its responsibility.

## Exercises

- **2A.** A classifier gets 90 out of 100 test cases right. Estimate the standard error and approximate 95% interval. State the assumptions.
- **2B.** Classify “meeting meeting” using the same vocabulary and counts. Explain how repeated tokens affect the score.
- **2C.** In the PlayTennis example, suppose only Sunny outlook and Strong wind are observed. Compare the Yes and No scores using just these two features.

## Answers

| Exercise | Answer |
| --- | --- |
| 2A | $SE=\sqrt{0.9(0.1)/100}=0.03$. Approximate interval $[0.8412,0.9588]$ for a fixed classifier on independent, representative test cases. |
| 2B | Spam score $0.5(1/8)^2=0.0078125$. Ham score $0.5(5/8)^2=0.1953125$. Predict ham. Each occurrence contributes one likelihood factor. |
| 2C | Yes scores $(9/14)(2/9)(3/9)\approx0.0476$. No scores $(5/14)(3/5)(3/5)\approx0.1286$. Predict No. |

---

[← Chapter 1](../01%20-%20ML%20Basics/ML%20Basics.md) · [Contents](../readme.md) · [Chapter 3 →](../03%20-%20Neural%20Networks/Neural%20Networks.md)
