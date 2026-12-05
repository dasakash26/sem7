# Chapter 1. Introduction to Machine Learning

[Contents](../readme.md)

[Learning](#11-what-a-learner-learns) · [System design](#12-design-a-learning-system) · [Generalization and runtime](#13-generalization-and-runtime) · [Exercises](#exercises)

Machine learning uses examples to learn a prediction or decision rule. For a house-price model, floor area and location are **features**; the sale price is the **target**. Training fits the rule to past sales. Inference applies it to a new house.

A learned rule **generalizes** when it works on new examples.

![Learning workflow from examples through training and validation to predictions.](../Figures/ml-learning-pipeline.svg)

## 1.1 What a learner learns

```text
Learning signal
|
+-- Known targets ---------> Supervised learning
+-- Unlabeled structure ---> Unsupervised learning
+-- Interaction rewards ---> Reinforcement learning
```

A program learns when experience $E$ improves its performance $P$ on task $T$. In spam detection, the task is labeling messages, experience is a set of labeled messages, and performance can be measured by precision and recall on unseen mail.

| Setting | Learning signal | Example |
| --- | --- | --- |
| Supervised learning | Target label or value for each training example | Classify spam or predict a house price |
| Unsupervised learning | Inputs with no target labels | Group customers or find a lower-dimensional representation |
| Reinforcement learning | Rewards from interacting with an environment | Learn a policy for navigating a robot |

Semi-supervised learning combines a small labeled set with unlabeled examples. Self-supervised learning builds targets from the inputs themselves, such as predicting a masked word. A lookup table can memorize observed cases. Inductive learning uses a rule that can also make predictions for unseen cases.

**Formal learning model**

| Component | Role |
| --- | --- |
| Hypothesis $h$ | A candidate input-to-prediction rule |
| Hypothesis space $\mathcal H$ | The rules the chosen representation can express |
| Training sample $S$ | Observed input–target pairs |
| Learning algorithm | Chooses a hypothesis using the sample |
| Generalization error | Error on new examples from the intended population |

**Representation matters.** XOR is 1 when two binary inputs differ. Its classes cannot be separated by a line in the original plane. Adding $x_1x_2$ lets a linear rule in the expanded feature space separate them.

### Batch, online, instance-based and model-based learning

The update schedule and the form of the predictor are separate choices.

| Distinction | Meaning | Example |
|---|---|---|
| Batch versus online learning | Refit a model from an accumulated dataset versus update its state incrementally as observations arrive | Periodic demand-model retraining versus adapting to a changing stream |
| Instance-based versus model-based learning | Predict by comparing stored examples versus using a fitted parameterized rule | KNN versus linear regression |

Online learning updates the model as observations arrive. Mini-batch training can also be done offline by revisiting a fixed dataset. The learning rate controls the size of each update.

Input drift changes what the model sees, such as more orders from a new region. The relationship the model learned can also change, such as rush hour shifting to a different time. Check recent prediction errors before deciding whether to retrain.

### From examples to rules

In **inductive learning**, a model extracts a rule that applies to new cases. One explicit version is the Inductive Learning Algorithm (ILA), which produces IF–THEN rules from categorical examples.

1. Group training rows by their class and mark all rows as uncovered.
2. Within one class, try conditions on one attribute at a time. Keep conditions that cover uncovered rows of that class and no rows of the other classes.
3. Choose the condition that covers the most uncovered rows. Add it as a rule and mark those rows. If no condition qualifies, try combinations of two attributes, then larger combinations.
4. Repeat for each class. Conflicting rows with identical attributes need a fallback, such as a majority label or leaving them unresolved.

If both rows with **weather = warm** are labeled Yes and no No row is warm, the rule **IF weather = warm THEN Yes** covers those two rows. If **weather = windy** occurs in both classes, try a second attribute such as location. Check the resulting rules on held-out data.

## 1.2 Design a learning system

1. **Specify the prediction.** Define the target, the unit of prediction, and the metric. For rare fraud, evaluate the minority class and choose a threshold based on the cost of missed fraud and false alarms.
2. **Collect and split the data.** Inspect missing values, label quality, duplicates, and class imbalance. Keep related records together when they could leak information across splits. Use time-ordered splits for forecasting.
3. **Prepare the inputs.** Impute, encode, scale, or select features. Fit all data-dependent transformations on training data and apply them to validation and test data. In cross-validation, repeat fitting within each training fold.
4. **Train, select, and evaluate.** Fit parameters on training data, choose hyperparameters on validation data, and report final performance on a held-out test set. After deployment, monitor errors and changes in the input distribution.

### Seven stages of machine learning

| Phase | Stage | What you do |
|---|---|---|
| Business value | 1. Problem definition | Define the target, decision and measure of success. |
| Proof of concept | 2. Data collection | Gather examples and check that they represent the target population. |
| Proof of concept | 3. Data preparation | Clean, validate and split the data. |
| Proof of concept | 4. Data visualization | Plot distributions and relationships to spot patterns and problems. |
| Proof of concept | 5. ML modelling | Fit candidate models and evaluate them with the chosen metric. |
| Proof of concept | 6. Feature engineering | Create, transform or select inputs, then refit and reassess the model. |
| Production | 7. Model deployment | Integrate the selected model and monitor data drift and errors. |

The proof of concept is iterative. Initial features are prepared before fitting. Results from a first model often motivate another round of feature engineering.

| Goal | Typical output | Example |
| --- | --- | --- |
| Classification | Class label or probability | Flag a transaction for review |
| Regression or forecasting | Numeric estimate | Forecast next week’s demand using past data |
| Clustering | Groups of similar cases | Segment customers by behavior |
| Anomaly detection | Unusualness score | Flag a transaction that departs from an account’s usual activity |
| Ranking | Ordered candidates | Rank search results using relevance signals |

### Data acquisition and representation

A sensor pipeline measures, conditions, digitizes, and logs a signal. Surveys, APIs, and transaction logs also need validation and provenance. Inspect distributions, missingness, outliers, and label balance before settling on features.

**Record matching.** “14 Park Rd.” and “14 Park Road” may identify the same address. Deterministic matching compares fields after a fixed normalization. Probabilistic linkage combines evidence from fields such as name and address, then applies a threshold to the match score. Keep records for the same entity in one split.

A representation can be a **scalar** such as temperature, a **vector** of measurements, a **matrix** with one row per case, or a **tensor** such as a height-by-width-by-channel image. Match the form to the model and preserve ordering when it matters. For example, a bag of words discards token order, while a sequence retains it.

Before modeling, check the source, consent or usage conditions, sampling coverage, labels, missingness, class balance, and duplicates. Collect additional data where the intended population is underrepresented. A large dataset still gives a biased evaluation if it misses the cases the model will face.

Use exploratory plots to decide what to clean or transform. A histogram can reveal skew or extreme values. A scatter plot can reveal a nonlinear relation or duplicate clusters. A grouped count can reveal class imbalance across sources. For a forecasting task, plot measurements over time before selecting a split or deciding whether a rolling feature is appropriate.

### Tensor order, shape and vector dimension

In array terminology, **order** is the number of axes; **shape** lists the size of each axis. A vector with four entries has shape $(4,)$ and order 1, while its vector-space dimension is 4. Calling both quantities “dimension” without specifying the meaning causes confusion.

| Data | Example shape | Order |
|---|---|---:|
| One feature vector | $(4,)$ | 1 |
| A batch of feature vectors | $(32,4)$ | 2 |
| A batch of RGB images, channels last | $(32,28,28,3)$ | 4 |
| A batch of sequences with 12 features per step | $(32,10,12)$ | 3 |

The image batch stores $32\cdot28\cdot28\cdot3=75{,}264$ scalar entries. Changing batch size changes the input shape, not the model's number of learned parameters. In array libraries, “tensor rank” sometimes means order; **matrix rank** instead measures the number of independent rows or columns.

### Feature engineering

A feature is a measurable input available when the prediction is made. The aim is to expose useful structure and control noise, computation, and complexity. Methods can overlap. A rolling average, for example, is both a created variable and a summary extracted from a sequence.

| Operation | Decision it makes | Example |
| --- | --- | --- |
| Creation | What new input can we derive from existing data? | Divide a total of ₹600 by 4 items to obtain a price of ₹150 per item. |
| Transformation | How should an existing input be represented? | Encode payment type with indicator columns for card and cash. |
| Extraction | How can we summarize several inputs in fewer values? | Replace seven daily purchase counts with their mean and standard deviation. |
| Selection | Which existing inputs should the model retain? | Keep purchase amount and quantity if validation shows that receipt ID adds no value. |
| Scaling | How can we put numeric inputs on comparable scales? | Express purchase amount and quantity in standard deviations from their respective training means. |

**Encoding and scaling.** With the column order (red, green, blue), green becomes $(0,1,0)$. Each entry answers a yes/no question, so the encoding adds no order to the colours. **Min–max scaling** uses $(x-x_{\min})/(x_{\max}-x_{\min})$. If the training temperatures run from $-10$ to $50$ °C, $20$ °C maps to $30/60=0.5$. **Standardization** uses $(x-\mu)/\sigma$, where $\mu$ and $\sigma$ are the training mean and standard deviation. Fit both transforms on training data and reuse them for new inputs.

### Why feature engineering matters

The price-per-item feature above helps the model distinguish a large order from an expensive item. When several inputs carry similar information, a smaller representation can also reduce noise and computation.

**Dimensionality reduction** uses fewer input variables while retaining useful information.

| Approach | What changes | Example |
| --- | --- | --- |
| Selection | Keep a subset of the original columns. | Remove redundant measurements. |
| Extraction | Replace inputs with derived coordinates. | PCA projects correlated measurements onto high-variance directions. |

**How PCA extracts features:** center the training features, find orthogonal directions of greatest variance, retain a chosen number, then project each example onto them. Standardize first when feature scales should be comparable. Use the same fitted transformation on new data. PCA uses no labels, so high variance need not imply good class separation.

**Interaction features.** Suppose you want to predict delivery time. An extra kilometre might add 2 minutes off-peak but 5 minutes at rush hour. A linear model with separate inputs for distance and rush hour gives distance the same effect in both cases.

Add a feature equal to distance × rush-hour flag, where the flag is 1 during rush hour and 0 otherwise. The new feature is zero off-peak and grows with distance during rush hour. This lets the model learn a different rate for each case.

**Worked example Feature engineering.**

> **Question**
>
> A checkout-time model must flag unusual purchases. Available records contain timestamps, amounts, quantities and purchase history. Three prior weekly purchase counts are 2, 4 and 6. Suggest useful features, calculate the three-week mean and identify a leakage risk.

**Solution**

1. **Create features:** hour, weekday, unit price when quantity is positive, and the count of purchases in the preceding seven days.
2. **Average the historical counts:** $(2+4+6)/3=4$.
3. **Respect the cutoff:** counts and averages must stop before checkout. A chargeback posted tomorrow would leak the outcome.

**Result:** Use only information available at checkout; the three-week mean is 4.

**Read the timeline from left to right.** The cutoff is the moment the model makes its prediction.

```text
Past 7 days           Checkout / predict       Tomorrow
[count past orders] -> [use current price] ----> [chargeback]
   available              available               too late
```

Compare the engineered features with a simple baseline on the same validation split. Keep a transformation only if it improves the relevant metric or yields a useful gain in interpretability or cost. Fit learned bins, imputers, scalers, selectors, and projections inside each training fold, then apply them to held-out data. Use the same transformations at inference. A scikit-learn pipeline, for example, can keep preprocessing and model fitting together during cross-validation.

| Transformation | How it works |
| --- | --- |
| Min–max scaling | $(x-x_{\min})/(x_{\max}-x_{\min})$ maps the training range to $[0,1]$ when the range is nonzero. |
| Standardization | $(x-\mu)/\sigma$ expresses the value in training standard deviations when $\sigma>0$. |
| Robust scaling | $(x-\operatorname{median})/\operatorname{IQR}$ uses the middle half of the training distribution to reduce the influence of extremes when the interquartile range is positive. |
| One-hot encoding | Creates a binary indicator per nominal category so that arbitrary integer codes do not imply an order. |

**Missing values:** fit a numeric median or categorical missing level on training data, fill missing entries, and reuse that rule on held-out data. Add a missingness indicator when absence itself may be informative.

## 1.3 Generalization and runtime

Underfitting can produce high training and validation error. Overfitting often appears as low training error with appreciably worse validation error. Use the training and validation curves to spot these patterns. Check optimization and the data split before diagnosing the cause.

**Why runtime grows.** A dense layer connects each input to every output, requiring roughly $d_{\rm in}d_{\rm out}$ weighted operations. Add that cost across layers.

| Computation | Approximate cost |
| --- | --- |
| One forward pass | $O(\sum_{\ell=1}^L d_{\ell-1}d_\ell)$ |
| One backward pass | Same order as forward propagation |
| Training for $E$ epochs on $n$ examples | $O(En\sum_\ell d_{\ell-1}d_\ell)$ |
| One prediction | Forward computation only |

These counts omit implementation overhead. A large training set can make learning expensive even when one prediction is cheap.

**Worked example Network size.**

> **Question**
>
> For a dense $3\to4\to2$ network, calculate the numbers of connection weights and biases. Explain why training costs more than one prediction.

**Solution**

- **Weights:** $3\cdot4+4\cdot2=20$.
- **Biases:** $4+2=6$.
- **Cost:** prediction uses one forward pass; training repeats forward and backward passes over the examples.

**Result:** 20 weights and 6 biases, for 26 trainable parameters.

### Select and compare models

Consider a model that predicts delivery time as $\hat t=wd+b$, where $d$ is the distance.

| Term | Definition | Delivery example | How it is set |
| --- | --- | --- | --- |
| **Parameter** | A value learned from training data and used to make predictions. | $w$ is the predicted time added per kilometre, and $b$ is the predicted time at zero distance. | Training fits $w$ and $b$ to past deliveries by minimizing a loss. |
| **Hyperparameter** | A setting that controls the model structure or how it trains. | The learning rate, such as $0.01$, controls the size of the updates to $w$ and $b$. | Set it before a training run. To tune it, train with several values and compare the results on validation data. |

Use a validation set or cross-validation to choose features, hyperparameters, and candidate models. Each fold trains on its training partition and scores its validation partition. Keep groups together for repeated records and keep the future out of training when forecasting. Voting or averaging combines models, but it still needs the same evaluation as any candidate.

| Task | What to inspect |
| --- | --- |
| Rare positive class | The confusion matrix, precision, recall, and F1. Compare thresholds by their cost or use ROC and precision–recall curves. |
| Numeric prediction | MAE for typical absolute error, or MSE when large errors should carry more weight. |
| Production choice | Validation score alongside latency, robustness, and interpretability. |

The test set provides a final estimate after those choices. Chapter 2 develops the confusion-matrix measures and their sampling uncertainty.

For search and recommendations, feature design can combine text similarity with context and recent behavior. Semantic retrieval compares meaning rather than relying only on exact word matches. A ranking model can use those signals to reorder results, and an experiment can measure whether that improves relevance for users.

### Fit the whole learning pipeline inside each fold

Preprocessing can learn parameters too: imputation learns a replacement, scaling learns a mean and spread, and feature selection learns which columns to keep. During cross-validation, fit these steps using only that fold's training partition, then transform its validation partition with the learned rules.

```text
Fold training data → fit imputer → fit encoder/scaler → fit selector → fit model
Fold validation data → apply those fitted steps → predict → score
```

If feature selection sees every label before the folds are created, the validation scores already contain information from their answers. A pipeline keeps the learned steps together; passing the entire pipeline to cross-validation repeats fitting correctly within each fold. After choosing settings, refit the pipeline on the available training data and evaluate once on the untouched test data.

An ordinary threshold tree generally does not require scaling. A pipeline containing a tree can still need a transform for another stage, such as a nonnegative chi-squared feature selector.

### Inductive bias and practical limits

A learner must prefer some rules over others: a linear model favors straight boundaries; a small tree favors short decision paths. This **inductive bias** makes generalization possible because finite data cannot determine an arbitrary rule everywhere.

- **Underfitting:** a high-bias model misses structure, so both training and validation errors can be high. A line fitted to curved data is a typical example.
- **Overfitting:** a high-variance model is sensitive to the training sample. A very deep tree can have low training error and high validation error because it learns noise.
- **Distribution shift:** even a good validation result may fail when future inputs differ from the evaluation population.

**Ensembles.** Combining classifiers can improve accuracy when their mistakes differ. Bagging trains models on resampled data and votes to reduce variance. Boosting builds learners in sequence to correct earlier errors. Stacking trains a model to combine predictions from the base models. Check the gain on held-out data.

## Exercises

- **1A.** Define $T$, $E$, and $P$ for medical-image classification. Give one source of leakage and show how to prevent it.
- **1B.** Find the number of weights and biases in a $5\to3\to1$ dense network. Explain why training costs more than predicting one example.
- **1C.** For checkout-time fraud detection, classify one-hot encoding of payment type, a seven-day purchase count, and retaining the five highest-ranked columns by operation. Explain how you would validate the features without leaking future data.

## Answers

| Exercise | Answer |
| --- | --- |
| 1A | Task: predict a diagnosis from an image. Experience: labeled images. Performance: held-out sensitivity, specificity, or a suitable metric. Keep all scans from the same patient in one split. |
| 1B | 18 weights and 4 biases, for 22 parameters. Training repeats forward and backward passes across examples. |
| 1C | One-hot encoding is transformation. A seven-day count creates a feature by aggregation. Keeping the highest-ranked columns is selection. Compute counts from earlier events, fit the encoder and selector on training data, and compare with the baseline on later held-out data. |

---

[Contents](../readme.md) · [Chapter 2 →](../02%20-%20Evaluation%20and%20Bayes/Evaluation%20and%20Bayes.md)
