# Chapter 2. Evaluating Hypotheses and Bayesian Learning

[Contents](../readme.md)

[[#2.1 Estimate performance from a sample|Evaluation]] · [[#2.2 Bayes' rule, concept learning, and optimal decisions|Bayesian decisions]] · [[#2.3 Naive Bayes and belief networks|Naive Bayes and networks]] · [[#Exercises]]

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

**Sampling uncertainty.** Test accuracy is measured on a sample, so a different sample can give a different score. Let $\hat p$ be the observed accuracy and $n$ the number of test cases. For a fixed classifier on independent, representative cases, estimate the standard error as follows.

$$
SE=\sqrt{\frac{\hat p(1-\hat p)}{n}},\qquad
\text{approximate 95% interval}=\hat p\pm1.96\,SE.
$$

- **Why sample size helps:** standard error decreases like $1/\sqrt n$.
- **Assumptions:** the binomial model needs independent cases and a fixed classifier.
- **Boundary cases:** use Wilson or exact intervals for small samples or proportions near 0 or 1.
- **Limit:** a larger sample reduces variability, not bias from an unrepresentative test set.

**Worked spam classification.**

> **Question** #lecture-03
>
> Of 50 spam emails, a classifier flags 40. Of 50 other emails, it clears 30. Find its accuracy, precision, recall and F1 with spam as the positive class.

**Solution**

The remaining 10 spam emails are misses and the other 20 normal emails are false alarms. There are $40+20=60$ flagged emails and $40+10=50$ actual spam emails. Thus precision is $40/60$ and recall is $40/50$. Accuracy counts both correct groups, $(40+30)/100$. Using the same counts, $F_1=2TP/(2TP+FP+FN)=80/110$.

**Result:** Accuracy $70\%$, precision $66.7\%$, recall $80\%$, and F1 $72.7\%$.

**Why F1 uses a harmonic mean.** It falls sharply when one component is small. This means a model with high precision and very low recall still gets a low F1.

### ROC, tied scores and the ranking interpretation of AUC

The ROC curve shows how many actual positives you catch as you allow more false alarms. Its vertical axis is recall, or true-positive rate $TPR=TP/(TP+FN)$. Its horizontal axis is false-positive rate $FPR=FP/(FP+TN)$, which equals $1-\text{specificity}$. Each threshold produces one point. The ideal point $(0,1)$ catches every positive with zero false alarms.

As the threshold falls, include tied scores together. To compute AUC from ROC points, add trapezoids using the change in FPR as their width and the average TPR as their height. The ranking interpretation is the chance that a randomly selected positive scores above a randomly selected negative, with ties counting as half a win.

### Sampling and comparison design

| Situation | Appropriate comparison |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| One fixed classifier on a representative test sample | Report the observed proportion, sample size, and uncertainty interval. With independent cases, standard error falls like $1/\sqrt n$. |
| Two fixed classifiers on the same test cases | Use paired outcomes. McNemar’s statistic uses the cases on which only one classifier was correct. For few disagreements, use an exact binomial test on those cases. |
| Two algorithms that must be trained and tuned | Train and tune both under the same split protocol, then compare scores on the same held-out data. Repeated splits or nested cross-validation can assess sensitivity to training data. Overlapping folds do not give independent scores. |

For McNemar’s test, let $b$ count test cases only A gets right and $c$ count cases only B gets right. With enough discordant cases, $(b-c)^2/(b+c)$ is approximately chi-squared with one degree of freedom under equal error rates. Use comparable tuning budgets when comparing learning algorithms.

## 2.2 Bayes' rule, concept learning, and optimal decisions

```text
For each hypothesis h:
    prior P(h) × likelihood P(D | h) → weight for h
    weight for h ÷ sum of all weights → posterior P(h | D)
```

Here $h$ is a candidate explanation and $D$ is the observed data. For example, $h$ could be “the coin is fair” and $D$ could be “three tosses all landed heads.” The likelihood $P(D\mid h)$ asks how likely those three heads are if the coin is fair. The posterior $P(h\mid D)$ asks how probable the coin is fair after seeing those heads.

The joint probability of $h$ and $D$ can be written by conditioning in either order.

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

> **Question** #ct1-2026-set-a
>
> Define conditional probability. A student studies regularly with probability $0.60$. The probability of high marks is $0.80$ for regular study and $0.30$ for irregular study. Given high marks, which habit is more likely?

**Solution**

Conditional probability is $P(A\mid B)=P(A\cap B)/P(B)$ for $P(B)>0$.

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

> **Question** #ct1-2026-set-b
>
> State the law of total probability. Let $M$ denote meningitis and $S$ a stiff neck. Given $P(S\mid M)=1/2$, $P(M)=1/5000$ and $P(S)=1/20$, find the probability of meningitis given a stiff neck.

**Solution**

The law of total probability adds the symptom probabilities from the two groups, $P(S)=P(S\mid M)P(M)+P(S\mid M^c)P(M^c)$.

The overall symptom rate is already given, so Bayes’ rule can be applied directly:

$$
P(M\mid S)=\frac{P(S\mid M)P(M)}{P(S)}
=\frac{(1/2)(1/5000)}{1/20}
=\frac{1}{500}=0.2\%.
$$

**Result:** $P(M\mid S)=0.2\%$. Under these assumptions, an expected 10,000 cases contain 500 with the symptom and 1 with both the condition and symptom.

If the overall symptom rate is unknown, sum the rates from the two branches.

**Worked example Bayes with computed evidence.**

> **Question** #lecture-05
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

Several hypotheses can support the same label. Their combined posterior weight can outweigh the prediction of the single most probable hypothesis. Bayes-optimal classification adds that support. Gibbs samples just one hypothesis per prediction.

In deterministic, noise-free concept learning, hypotheses that disagree with any training label have zero likelihood. The remaining hypotheses form the **version space** and share posterior mass equally under a uniform prior.

**Brute-force concept learning**

1. Enumerate candidate hypotheses.
2. Multiply each prior by its likelihood.
3. Normalize by the total weight.
4. Select the largest posterior, or average predictions over hypotheses.

In the class diagnostic example, ML compares $0.98$ with $0.03$ and favors the condition-present hypothesis. MAP also uses the priors. Its two weights are $0.008(0.98)=0.00784$ and $0.992(0.03)=0.02976$, so it favors the condition-absent hypothesis.

Enumerating hypotheses to compute the exact posterior can be expensive. In the Bayesian setting where the true hypothesis and the Gibbs hypothesis are independent draws from the same posterior, the expected zero–one error of Gibbs is at most twice the Bayes-optimal error.

**Likelihood and model complexity.** Independent Gaussian errors of fixed variance make maximum likelihood equivalent to minimizing squared error. Independent Bernoulli targets give binary cross-entropy as the negative log-likelihood. With ideal code lengths $-\log_2 p$, MAP minimizes $-\log_2 P(h)-\log_2 P(D\mid h)$. This illustrates minimum description length: a more complex model must explain the data well enough to justify its longer description.

## 2.3 Naive Bayes and belief networks

### How Naive Bayes classifies an example

High marks can give evidence about study habits. Naive Bayes combines several clues by weighting each candidate habit by its prior and multiplying the clue likelihoods within that habit.

**Naive Bayes** assumes features are independent given the class. This lets us estimate each likelihood separately. Correlated features can double-count evidence and make the posterior overconfident.

For a candidate class $c$ and observed feature values $x_1,\ldots,x_n$, multiply:

$$
\operatorname{score}(c)=P(c)\,P(x_1\mid c)\cdots P(x_n\mid c).
$$

Here $P(c)$ is the **prior** and $P(x_j\mid c)$ is the probability of observing feature value $x_j$ among examples of class $c$. Bayes’ rule divides each score by the same number, so the class with the largest score also has the largest posterior. To get the posteriors, divide each score by the sum of all class scores.

**Worked example. Study habits with two clues**

> **Question** #ct1-2026-set-a #adapted
>
> A student studies regularly with probability $0.60$. For regular students, the probabilities of high marks and on-time submission are $0.80$ and $0.75$. For irregular students they are $0.30$ and $0.25$. Assume the clues are independent within each group. Classify a student with high marks and on-time submission, and find the posterior of the predicted class.

**Solution**

| Study habit | Prior × high marks likelihood × on-time likelihood | Score |
|---|---|---:|
| Regular | $0.60\times0.80\times0.75$ | 0.36 |
| Irregular | $0.40\times0.30\times0.25$ | 0.03 |

**Result.** Predict regular study. Its posterior under the model is $0.36/(0.36+0.03)=12/13\approx0.923$.

### Categorical Naive Bayes by hand

**Worked example Weather and play**

> **Question** #class
>
> In 14 days, 9 were Play = Yes. Five days were Sunny, including three Play = Yes days. Use Outlook to predict Play on a Sunny day and find the posterior probability of the prediction.

**Solution**

Of the nine Yes days, three were Sunny. The other two Sunny days belong to the five No days.

| Class | Prior × Sunny likelihood | Score |
|---|---|---:|
| Yes | $(9/14)(3/9)$ | $3/14$ |
| No | $(5/14)(2/5)$ | $2/14$ |

**Result.** Predict **Yes**, with posterior $(3/14)/(5/14)=3/5$. With several categorical features, multiply one likelihood per observed feature within each class.

### Variants and smoothing

The study-habits example uses binary features, and the weather example uses a categorical feature. Different variants estimate likelihoods for different kinds of input.

| Variant | Feature model | Suitable input |
|---|---|---|
| Categorical | Frequency of each category within a class | Outlook, payment type |
| Multinomial | Token counts within a class | Word-count vectors |
| Bernoulli | Presence and absence probabilities | Binary word-presence vectors |
| Gaussian | Mean and variance per feature and class | Continuous measurements |

**Smoothing.** If a feature value never appears in a class, its estimated probability is zero and the entire class score becomes zero. Add-one smoothing adds one to each possible value’s count before normalizing. For a categorical feature, the smoothed probability of value $v$ in class $c$ is

$$
\frac{n_{vc}+\alpha}{n_c+K\alpha},
$$

where $n_{vc}$ is the count of value $v$ within class $c$, $n_c$ is the number of examples in that class, and $K$ is the number of possible values. Add-one sets $\alpha=1$. In multinomial text classification, the prior still counts documents, while the word likelihoods use token counts. Use the total class token count for $n_c$ and the vocabulary size for $K$.

The more general **$m$-estimate** is $(n_{vc}+m p_v)/(n_c+m)$. Here $p_v$ is the prior probability assigned to value $v$ and $m$ is its total weight in equivalent observations. Add-one corresponds to $p_v=1/K$ and $m=K$.

In multinomial text classification a word that occurs twice contributes twice to the score. For long documents, sum log probabilities to avoid underflow.

### Bayesian belief networks

Naive Bayes imposes one simple dependence structure. A belief network allows a richer one: arrows specify which variables directly influence each variable's conditional distribution. An arrow describes probabilistic dependence; a causal interpretation requires additional assumptions.

![Bayesian network linking storm, lightning, campfire and forest fire, with a conditional probability table.](../Figures/slides/bayesian-belief-network.png)

*Each node has a distribution conditioned on its parents. The table gives a different campfire distribution for each storm and bus-group combination.*

A **Bayesian belief network** is a directed acyclic graph with a probability distribution per node. The joint probability factors as $P(X_1,\dots,X_m)=\prod_iP(X_i\mid\operatorname{pa}(X_i))$, where $\operatorname{pa}(X_i)$ are the parents of $X_i$. A root uses its prior. For $A\to B$ and $A\to C$, the factorization is $P(A)P(B\mid A)P(C\mid A)$. Observing $B$ can change beliefs about $C$ through $A$. Given $A$, the children are conditionally independent.

A conditional probability table has one distribution per parent assignment. For a marginal, sum over other variables, as in $P(B)=\sum_a P(A=a)P(B\mid A=a)$. For a conditional, fix the observations, sum over other unknowns, and divide by the probability of the observations. Variable elimination reuses intermediate sums. Fit a known graph from counts within each parent assignment, using expected counts for hidden entries.

When the network structure is known but some variables are hidden, one option is to maximize the observed-data log-likelihood by gradient ascent. For a conditional probability entry $w_{ijk}$, the contribution of one observation to its gradient is the posterior expected count of that entry divided by $w_{ijk}$, for $w_{ijk}>0$.

Each conditional probability row must stay nonnegative and sum to 1. If the graph itself is unknown, learning its edges also requires a structure search or a separate procedure.

In the diagnostic example, $M\to S$ gives a disease prior at $M$ and symptom likelihoods at $S$. Divide $P(M)P(S\mid M)$ by the sum of both joint terms that can produce $S$.

### Learning with latent variables

**Expectation–maximization (EM)** alternates estimating hidden assignments and refitting parameters. Neither can be solved by simply counting labels because those labels are unobserved.

| Step | Operation | Gaussian-mixture interpretation |
|---|---|---|
| E | Infer expected assignments using current parameters. | Give each point a probability of belonging to each component. |
| M | Maximize expected complete-data log-likelihood. | Refit component parameters using those probabilities as weights. |

In an HMM, expected state and transition counts replace component memberships. Exact EM cannot decrease observed-data likelihood, but can converge to different local solutions from different initializations.

In a Gaussian mixture, the E-step finds each point’s membership probabilities. The M-step updates each mean using those probabilities as weights.

## Exercises

- **2A.** A classifier gets 90 out of 100 test cases right. Estimate the standard error and approximate 95% interval. State the assumptions. #chapter-practice
- **2B.** Classify “meeting meeting” with multinomial Naive Bayes and add-one smoothing. In vocabulary order (free, win, meeting), the spam counts are $(3,2,0)$ and ham counts are $(0,1,4)$. Use equal class priors. Explain how repeated tokens affect the score. #chapter-practice
- **2C.** Classify a day with Sunny outlook and Strong wind using categorical Naive Bayes. Of 9 Play = Yes days, 2 were Sunny and 3 had Strong wind. Of 5 Play = No days, 3 were Sunny and 3 had Strong wind. Compare the two class scores without smoothing. #chapter-practice

## Answers

| Exercise | Answer |
| --- | --- |
| 2A | $SE=\sqrt{0.9(0.1)/100}=0.03$. Approximate interval $[0.8412,0.9588]$ for a fixed classifier on independent, representative test cases. |
| 2B | Spam score $0.5(1/8)^2=0.0078125$. Ham score $0.5(5/8)^2=0.1953125$. Predict ham. Each occurrence contributes one likelihood factor. |
| 2C | Yes scores $(9/14)(2/9)(3/9)\approx0.0476$. No scores $(5/14)(3/5)(3/5)\approx0.1286$. Predict No. |

---

[← Chapter 1](../01%20-%20ML%20Basics/ML%20Basics.md) · [Contents](../readme.md) · [Chapter 3 →](../03%20-%20Neural%20Networks/Neural%20Networks.md)
