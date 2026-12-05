# Decision Trees — Teacher Simulation

[Original teacher-shared chat](https://chatgpt.com/share/6af8882c-16c0-83ee-8cf0-65f4d555b093)

Captured 5 December 2026 from the rendered shared page. Text and available equations are preserved; image descriptions and interactive output may differ. Original responses can contain errors; use the checked calculations in the main chapter.

---

## Teacher prompt

Explain the Decision tree algorithm with proper simulation and example.

## ChatGPT response

# Decision Tree Algorithm – Explanation with Complete Simulation and Example

## 1. What is a Decision Tree?

A Decision Tree is a supervised machine learning algorithm used for both:

- Classification: Predicting a categorical output (Yes/No, Pass/Fail, Spam/Not Spam).

- Regression: Predicting a continuous numerical output (salary, house price, temperature).

It works by repeatedly dividing a dataset into smaller subsets based on the values of input features.

The algorithm creates a tree-like structure in which:

- Root node: Represents the first feature selected for splitting.

- Decision nodes: Represent conditions on features.

- Branches: Represent the outcomes of those conditions.

- Leaf nodes: Represent the final predicted class or numerical value.

### Example: Should we play cricket?

Suppose we want to predict whether students will play cricket based on weather conditions.

The decision may depend on:

- Outlook (Sunny, Cloudy, Rainy)

- Temperature (Hot, Mild, Cool)

- Humidity (High, Normal)

- Wind (Strong, Weak)

A decision tree learns rules from historical data and predicts whether to play cricket.

[Image: Decision Tree 1 2 Decision Tree Outlook Sunny]


[slidetodoc.com](https://slidetodoc.com/decision-tree-1-2-decision-tree-outlook-sunny/?utm_source=chatgpt.com)

For example:

- If Outlook = Cloudy → Play = Yes.

- If Outlook = Sunny and Humidity = High → Play = No.

- If Outlook = Rainy and Wind = Weak → Play = Yes.

The important point is that we do not manually create these rules. The algorithm learns them from the training dataset.

## 2. Dataset for simulation

Let us consider the following training dataset containing 10 observations.

Our objective is to predict whether a student will play cricket.

| Student | Outlook | Humidity | Wind | Play |
| --- | --- | --- | --- | --- |
| 1 | Sunny | High | Weak | No |
| 2 | Sunny | High | Strong | No |
| 3 | Sunny | Normal | Weak | Yes |
| 4 | Sunny | Normal | Strong | Yes |
| 5 | Cloudy | High | Weak | Yes |
| 6 | Cloudy | Normal | Strong | Yes |
| 7 | Cloudy | High | Strong | Yes |
| 8 | Rainy | High | Weak | Yes |
| 9 | Rainy | Normal | Weak | Yes |
| 10 | Rainy | Normal | Strong | No |

Here:

Input features:

- Outlook

- Humidity

- Wind

Target feature:

- Play (Yes/No)

We have:

- Total observations = 10

- Play = Yes: 7

- Play = No: 3

Now, how will the decision tree algorithm decide which feature should become the root node?

This is the most important part of the algorithm.

## 3. How does a Decision Tree select the best feature?

A decision tree needs a criterion to determine which feature should be selected for splitting.

Some commonly used criteria are:

- Information Gain (ID3 algorithm)

- Gain Ratio (C4.5 algorithm)

- Gini Impurity (CART algorithm)

We will use Information Gain and Entropy for our simulation because they clearly demonstrate how the algorithm selects the best feature.

### Step 1: Calculate the Entropy of the original dataset

Entropy measures the impurity or uncertainty of a dataset.

If all observations belong to one class, entropy is zero.

If observations are equally distributed between two classes, entropy is maximum (1 bit).

The formula is:

$H(S)=-\sum_{i=1}^{n}p_i\log_2 p_i
$$
For two classes:
$$
H(S)=-p(Yes)\log_2p(Yes)
$$

$$
-p(No)\log_2p(No)
$$
From our dataset:
$$
p(Yes)=\frac{7}{10}=0.7
$$

$$
p(No)=\frac{3}{10}=0.3
$$
Therefore:
$$
H(S)=-[0.7\log_2(0.7)
$$

$$
+0.3\log_2(0.3)]
$$

$$
=-[0.7(-0.515)+0.3(-1.737)]
$$

$$
=0.8813
$$
Initial entropy = 0.8813
This means the original dataset has some uncertainty because it contains both Yes and No observations.

### Step 2: Calculate Information Gain for each feature

Information Gain measures how much uncertainty is reduced after splitting the dataset using a particular feature.

The formula is:
$$
IG(S,A)=H(S)-H(S|A)
$$
Where:

-
$$
H(S)
$$
= Entropy before splitting.

-
$$
H(S|A)
$$
= Weighted entropy after splitting using feature A.

The feature with the highest Information Gain is selected as the splitting feature.

Let's calculate it for all three features.

### A. Calculate Information Gain for Outlook

Outlook has three possible values:

- Sunny

- Cloudy

- Rainy

First: Outlook = Sunny

From the dataset:

| Play = Yes | Play = No | Total |
| --- | --- | --- |
| 2 | 2 | 4 |

Therefore:
$$
H(Sunny)=-\left[
\frac24\log_2\frac24+
\frac24\log_2\frac24
\right]
$$

$$
=1
$$
Second: Outlook = Cloudy

| Play = Yes | Play = No | Total |
| --- | --- | --- |
| 3 | 0 | 3 |
$$
H(Cloudy)=0
$$
Why?

Because all three observations belong to the Yes class. There is no uncertainty.

Third: Outlook = Rainy

| Play = Yes | Play = No | Total |
| --- | --- | --- |
| 2 | 1 | 3 |
$$
H(Rainy)=
-\left[
\frac23\log_2\frac23+
\frac13\log_2\frac13
\right]
$$

$$
=0.9183
$$
Now calculate the weighted entropy:
$$
H(S|Outlook)=
\frac4{10}(1)+
\frac3{10}(0)+
\frac3{10}(0.9183)
$$

$$
=0.4+0+0.2755
$$

$$
=0.6755
$$
Therefore:
$$
IG(Outlook)=0.8813-0.6755
$$

$$
\boxed{IG(Outlook)=0.2058}
$$
### B. Calculate Information Gain for Humidity

Humidity has two possible values:

- High

- Normal

First: Humidity = High

From the dataset:

| Play = Yes | Play = No | Total |
| --- | --- | --- |
| 2 | 2 | 4 |
$$
H(High)=1
$$
Second: Humidity = Normal

| Play = Yes | Play = No | Total |
| --- | --- | --- |
| 5 | 1 | 6 |
$$
H(Normal)=-
\left[
\frac56\log_2\frac56+
\frac16\log_2\frac16
\right]
$$

$$
=0.6500
$$
Weighted entropy:
$$
H(S|Humidity)=
\frac4{10}(1)+
\frac6{10}(0.6500)
$$

$$
=0.4+0.39
$$

$$
=0.7900
$$
Information Gain:
$$
IG(Humidity)=0.8813-0.7900
$$

$$
\boxed{IG(Humidity)=0.0913}
$$
### C. Calculate Information Gain for Wind

Wind has two possible values:

- Weak

- Strong

First: Wind = Weak

| Play = Yes | Play = No | Total |
| --- | --- | --- |
| 4 | 1 | 5 |
$$
H(Weak)=-
\left[
\frac45\log_2\frac45+
\frac15\log_2\frac15
\right]
$$

$$
=0.7219
$$
Second: Wind = Strong

| Play = Yes | Play = No | Total |
| --- | --- | --- |
| 3 | 2 | 5 |
$$
H(Strong)=-
\left[
\frac35\log_2\frac35+
\frac25\log_2\frac25
\right]
$$

$$
=0.9710
$$
Weighted entropy:
$$
H(S|Wind)=
\frac5{10}(0.7219)+
\frac5{10}(0.9710)
$$

$$
=0.8465
$$
Information Gain:
$$
IG(Wind)=0.8813-0.8465
$$

$$
\boxed{IG(Wind)=0.0348}
$$
## 4. Compare Information Gain values

We have calculated the Information Gain for all three features.

| Feature | Information Gain |
| --- | --- |
| Outlook | 0.2058 |
| Humidity | 0.0913 |
| Wind | 0.0348 |

Selected root: Outlook
Why?

Because Outlook has the highest Information Gain.

It reduces the uncertainty of the dataset more than the other two features.

Therefore, the algorithm selects Outlook as the root node.

## 5. Construct the first level of the decision tree

Our tree now looks like this:

Outlook

Root node

Sunny

Mixed classes
Continue

Cloudy

All Yes
Leaf: Yes

Rainy

Mixed classes
Continue

Notice something important:

- Cloudy contains only Yes observations. Therefore, it becomes a leaf node.

- Sunny contains both Yes and No observations. We need another split.

- Rainy also contains both Yes and No observations. We need another split.

The algorithm now recursively applies the same procedure to the remaining impure subsets.

## 6. Second level: Split the Sunny subset

Consider only the Sunny observations.

| Outlook | Humidity | Wind | Play |
| --- | --- | --- | --- |
| Sunny | High | Weak | No |
| Sunny | High | Strong | No |
| Sunny | Normal | Weak | Yes |
| Sunny | Normal | Strong | Yes |

There are:

- Yes = 2

- No = 2

Initial entropy of this subset:
$$
H(Sunny)=1
$$
Now, we evaluate the remaining features.

Humidity:

- High → No, No

- Normal → Yes, Yes

Both subsets are completely pure.
$$
H(Sunny|Humidity)=
\frac24(0)+\frac24(0)=0
$$

$$
IG(Humidity)=1-0
$$

$$
\boxed{IG(Humidity)=1}
$$
Wind:

- Weak → No, Yes

- Strong → No, Yes

Both subsets contain one Yes and one No.
$$
H(Sunny|Wind)=1
$$

$$
IG(Wind)=1-1=0
$$
Therefore, Humidity is selected.

The Sunny branch becomes:

Sunny

High

Play = No

Normal

Play = Yes

Humidity perfectly separates the Sunny observations.

## 7. Second level: Split the Rainy subset

Now consider only Rainy observations.

| Outlook | Humidity | Wind | Play |
| --- | --- | --- | --- |
| Rainy | High | Weak | Yes |
| Rainy | Normal | Weak | Yes |
| Rainy | Normal | Strong | No |

There are:

- Yes = 2

- No = 1

Initial entropy:
$$
H(Rainy)=0.9183
$$
We have one remaining feature that can be tested: Humidity and Wind.

Humidity:

- High → Yes

- Normal → Yes, No

Entropy after splitting:
$$
H(Rainy|Humidity)=
\frac13(0)+\frac23(1)
$$

$$
=0.6667
$$
Therefore:
$$
IG(Humidity)=0.9183-0.6667
$$

$$
\boxed{IG(Humidity)=0.2516}
$$
Wind:

- Weak → Yes, Yes

- Strong → No

Entropy after splitting:
$$
H(Rainy|Wind)=
\frac23(0)+\frac13(0)
$$

$$
=0
$$
Therefore:
$$
IG(Wind)=0.9183-0
$$

$$
\boxed{IG(Wind)=0.9183}$
Selected feature: Wind
Wind is selected because it produces perfectly pure subsets.

The Rainy branch becomes:

Rainy

Weak

Play = Yes

Strong

Play = No

## 8. Final Decision Tree

Now combine all the branches.

Outlook

Root

Humidity

High

No

Normal

Yes

Play

# Yes

Leaf node

Wind

Weak

Yes

Strong

No

Final learned tree. The three Outlook branches are shown separately, with their respective decision rules.

The algorithm has now learned the following rules:

| Condition | Prediction |
| --- | --- |
| Outlook = Cloudy | Yes |
| Outlook = Sunny, Humidity = High | No |
| Outlook = Sunny, Humidity = Normal | Yes |
| Outlook = Rainy, Wind = Weak | Yes |
| Outlook = Rainy, Wind = Strong | No |

All training observations are classified correctly in this example.

## 9. How does the trained Decision Tree make a prediction?

This is an important distinction: training and prediction are two different operations.

During training, the algorithm learns the tree structure.

During prediction, a new observation travels from the root node through the branches until it reaches a leaf node.

Let's simulate two new observations.

Example 1:

A student wants to play cricket under these conditions:

| Feature | Value |
| --- | --- |
| Outlook | Sunny |
| Humidity | High |
| Wind | Weak |

Prediction process:

- Start at the root node: Outlook.

- Outlook = Sunny. Follow the Sunny branch.

- The next node is Humidity.

- Humidity = High. Follow the High branch.

- Reach the leaf node: No.
Prediction: Play = No
Notice that Wind is not even examined. The learned tree does not need it for this observation.

Example 2:

| Feature | Value |
| --- | --- |
| Outlook | Rainy |
| Humidity | Normal |
| Wind | Weak |

Prediction process:

- Start at Outlook.

- Outlook = Rainy.

- Move to the Wind node.

- Wind = Weak.

- Reach the leaf node: Yes.
Prediction: Play = Yes

## 10. Python implementation

Here is how we can implement the same decision tree using Python and Scikit-learn.

python

import pandas as pd
from sklearn.tree import DecisionTreeClassifier, plot_tree
import matplotlib.pyplot as plt

# Training dataset
data = {
    'Outlook': [
        'Sunny', 'Sunny', 'Sunny', 'Sunny',
        'Cloudy', 'Cloudy', 'Cloudy',
        'Rainy', 'Rainy', 'Rainy'
    ],
    'Humidity': [
        'High', 'High', 'Normal', 'Normal',
        'High', 'Normal', 'High',
        'High', 'Normal', 'Normal'
    ],
    'Wind': [
        'Weak', 'Strong', 'Weak', 'Strong',
        'Weak', 'Strong', 'Strong',
        'Weak', 'Weak', 'Strong'
    ],
    'Play': [
        'No', 'No', 'Yes', 'Yes',
        'Yes', 'Yes', 'Yes',
        'Yes', 'Yes', 'No'
    ]
}

df = pd.DataFrame(data)

# Convert categorical features into numerical form
X = pd.get_dummies(df[['Outlook', 'Humidity', 'Wind']])
y = df['Play']

# Create Decision Tree model
model = DecisionTreeClassifier(
    criterion='entropy',
    random_state=0
)

# Train the model
model.fit(X, y)

# Display the tree
plt.figure(figsize=(14, 7))
plot_tree(
    model,
    feature_names=X.columns,
    class_names=model.classes_,
    filled=True
)
plt.show()

# Predict a new observation
new_student = pd.DataFrame([{
    'Outlook': 'Sunny',
    'Humidity': 'High',
    'Wind': 'Weak'
}])

new_student = pd.get_dummies(new_student)
new_student = new_student.reindex(
    columns=X.columns,
    fill_value=0
)

prediction = model.predict(new_student)

print("Prediction:", prediction[0])

Output:

text

Prediction: No

The Python implementation learns the decision tree from the training observations and uses the trained tree to predict the class of a new observation.

Note: Scikit-learn's implementation may choose a different but equally valid tree when there are ties in feature selection. Its internal binary splitting of categorical variables also differs from the multiway ID3 tree used in our hand calculation.

## 11. What happens if the Decision Tree becomes too large?

A decision tree can continue splitting until it perfectly classifies the training dataset.

However, this can lead to a problem called Overfitting.

For example, suppose a tree creates many branches to classify even individual training observations.

It may achieve:

- Training accuracy = 100%

- Testing accuracy = 65%

This means the model has memorized the training dataset instead of learning general patterns.

To overcome this problem, we use Pruning.

There are two main types:

- Pre-pruning: Stop the tree from growing too much during training.

- Maximum depth

- Minimum samples per split

- Minimum samples per leaf

- Post-pruning: First construct a large tree and then remove unnecessary branches.

[Image: 5.2.4 Decision Trees | AI Roads]


[airoads.org](https://airoads.org/ch05-machine-learning/ch02-supervised/03-decision-trees/?utm_source=chatgpt.com)

## 12. Complete working principle – Summary

The Decision Tree algorithm works through the following steps:

- Collect training dataset

Identify input features and target classes.

- Calculate initial impurity

Calculate entropy or Gini impurity of the entire dataset.

- Evaluate candidate features

Calculate Information Gain or another splitting criterion.

- Select the best feature

Choose the feature that produces the best split.

- Create branches

Divide the dataset according to the selected feature's values.

- Repeat recursively

Continue splitting impure subsets until a stopping condition is reached.

- Generate leaf nodes

Assign a predicted class or numerical value.

- Predict new observations

Traverse the learned tree from root to leaf.

## 13. Important exam points

| Aspect | Decision Tree |
| --- | --- |
| Learning type | Supervised learning |
| Applications | Classification and regression |
| Structure | Tree |
| Starting point | Root node |
| Final prediction | Leaf node |
| Splitting criteria | Entropy, Information Gain, Gini, Gain Ratio |
| Training approach | Recursive partitioning |
| Major problem | Overfitting |
| Solution | Pruning |

Advantages

- Easy to understand and interpret.

- Handles nonlinear decision boundaries.

- Requires relatively little preprocessing.

- Can handle both classification and regression.

- Does not require feature scaling.

Disadvantages

- Can overfit the training dataset.

- Small changes in data can produce a different tree.

- Greedy splitting does not guarantee a globally optimal tree.

- Can be biased toward certain splitting choices.

## 14. Check your understanding

Let's test whether you understand how a trained decision tree makes predictions.

Question 1. Why was Outlook selected as the root node in our simulation?

It has the highest Information Gain

It has the largest number of values

It is the first column in the dataset

Question 2. What happens when a branch contains only Yes observations?

The algorithm must split again

It becomes a leaf node with prediction Yes

It becomes the root node

Question 3. For Outlook = Rainy and Wind = Strong, what is the prediction?

Yes

No

Cannot be determined

0 of 3 answered

The most important concept to remember: A Decision Tree does not simply choose a feature randomly. It evaluates possible splits using an impurity measure, selects the best split, and recursively repeats the process until it obtains suitable leaf nodes.

If you want, I can:

- Continue Python Decision Tree example

- Explain splitting criteria alternatives

- Show prediction steps for a new test case
