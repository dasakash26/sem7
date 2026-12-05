# K-means — Teacher Simulation

[Original teacher-shared chat](https://chatgpt.com/share/6af8881d-f098-83e8-9476-696ef64b656f)

Captured 5 December 2026 from the rendered shared page. Text and available equations are preserved; image descriptions and interactive output may differ. Original responses can contain errors; use the checked calculations in the main chapter.

---

## Teacher prompt

Explain the K-means clustering algorithm with proper simulation and example.

## ChatGPT response

# K-Means Clustering Algorithm — Step-by-Step Explanation with Simulation

## 1. What is K-Means Clustering?

K-Means is an unsupervised machine learning algorithm used to divide a dataset into K different groups (clusters) based on similarity.

The main objective is to group similar data points together while keeping dissimilar data points in different clusters.

For example, suppose a shopping mall has information about customers:

- Annual income

- Amount of money spent annually

The mall wants to divide its customers into three groups:

- Low-income, low-spending customers.

- Medium-income, medium-spending customers.

- High-income, high-spending customers.

However, the dataset does not contain any predefined customer categories.

K-Means can automatically discover these groups.

[Image: All About K-means Clustering. ML Quickies #22 | by Prathik C | Medium]


[medium.com](https://medium.com/%40prathik.codes/all-about-k-means-clustering-0cca8602f654?utm_source=chatgpt.com)

### Why is it called K-Means?

The name has two parts:

- K: The number of clusters that we want to create.

- Means: The mean (average) of the data points belonging to a cluster is used to calculate its centroid.

For example, if K = 3, the algorithm tries to divide the dataset into three clusters and calculates three centroids.

## 2. Basic terminology

Before understanding the algorithm, let's understand three important concepts.

A. Data point

An individual observation in a dataset.

For example:

$P_1=(2,3)
$$
Here, 2 and 3 represent two features.

B. Cluster

A collection of data points that are similar to one another.

C. Centroid

The center of a cluster, calculated by taking the mean of all the data points belonging to that cluster.

Suppose a cluster contains:
$$
P_1=(2,3), \quad P_2=(4,5), \quad P_3=(6,4)
$$
Its centroid is:
$$
C_x=\frac{2+4+6}{3}=4
$$

$$
C_y=\frac{3+5+4}{3}=4
$$
Therefore:
$$
\boxed{C=(4,4)}
$$
The centroid represents the average location of the cluster.

## 3. Working principle of K-Means

K-Means works through an iterative process.

[Image: The Math and Code Behind K-Means Clustering | TDS Archive]


[medium.com](https://medium.com/data-science/the-math-and-code-behind-k-means-clustering-795582423666?utm_source=chatgpt.com)

The algorithm performs the following steps:

- Select the number of clusters, K.

- Randomly initialize K centroids.

- Calculate the distance between each data point and every centroid.

- Assign each data point to its nearest centroid.

- Recalculate the centroids using the mean of the assigned data points.

- Repeat the distance calculation and centroid update.

- Stop when the centroids or cluster assignments no longer change significantly.

Let's understand every step through a numerical simulation.

# 4. Complete numerical simulation of K-Means

Suppose we have eight data points representing customers based on two features:

- X = Annual income (in arbitrary units)

- Y = Annual spending score

Our objective is to divide these eight customers into two clusters.

Therefore:
$$
\boxed{K=2}
$$
### Step 1: Consider the dataset

| Customer | X | Y |
| --- | --- | --- |
| P1 | 2 | 3 |
| P2 | 3 | 3 |
| P3 | 3 | 4 |
| P4 | 4 | 3 |
| P5 | 8 | 7 |
| P6 | 9 | 8 |
| P7 | 8 | 9 |
| P8 | 9 | 9 |

We can observe that some points are located near (2, 3), while others are located near (9, 9).

However, the algorithm does not know these groups beforehand.

### Step 2: Initialize the centroids

Since K = 2, we need two initial centroids.

For simplicity, let's randomly select two existing data points:
$$
C_1=(2,3)
$$

$$
C_2=(8,7)
$$
These are our initial centroids.

[Image: K-means Clustering: Complete Guide with Algorithm, Implementation & Best Practices - Interactive | Michael Brenndoerfer | Michael Brenndoerfer]


[mbrenndoerfer.com](https://mbrenndoerfer.com/writing/kmeans-clustering-complete-guide?utm_source=chatgpt.com)

Important: These centroids are just starting positions. They will change as the algorithm proceeds.

### Step 3: Calculate the distance

Now, we calculate the distance between every data point and both centroids.

K-Means generally uses Euclidean distance.

The Euclidean distance between two points is:
$$
d(P,C)=\sqrt{(x_P-x_C)^2+(y_P-y_C)^2}
$$
For example, consider P2 = (3, 3).

Distance from P2 to C1:
$$
d(P_2,C_1)
=\sqrt{(3-2)^2+(3-3)^2}
$$

$$
=\sqrt{1+0}=1
$$
Distance from P2 to C2:
$$
d(P_2,C_2)
=\sqrt{(3-8)^2+(3-7)^2}
$$

$$
=\sqrt{25+16}=\sqrt{41}
$$

$$
=6.403
$$
Since 1 is smaller than 6.403, P2 belongs to Cluster 1.

We repeat this calculation for all eight points.

### Step 4: Assign data points to clusters

ITERATION 1 — DISTANCE CALCULATIONS

| Point | Distance to C1 | Distance to C2 | Assignment |
| --- | --- | --- | --- |
| P1 (2,3) | 0.000 | 7.211 | C1 |
| P2 (3,3) | 1.000 | 6.403 | C1 |
| P3 (3,4) | 1.414 | 5.657 | C1 |
| P4 (4,3) | 2.000 | 5.831 | C1 |
| P5 (8,7) | 7.211 | 0.000 | C2 |
| P6 (9,8) | 8.602 | 1.414 | C2 |
| P7 (8,9) | 8.485 | 2.000 | C2 |
| P8 (9,9) | 9.220 | 2.236 | C2 |

Therefore, the clusters become:
$$
Cluster_1=\{P_1,P_2,P_3,P_4\}
$$

$$
Cluster_2=\{P_5,P_6,P_7,P_8\}
$$
Notice that we have assigned every data point to the nearest centroid.

### Step 5: Recalculate the centroids

Now that we have assigned the data points to their respective clusters, we must calculate new centroids.

Remember, a centroid is the mean of all the data points belonging to a cluster.

For Cluster 1:
$$
C_1=\{(2,3),(3,3),(3,4),(4,3)\}
$$
New X-coordinate:
$$
C_{1x}=\frac{2+3+3+4}{4}=3
$$
New Y-coordinate:
$$
C_{1y}=\frac{3+3+4+3}{4}=3.25
$$
Therefore:
$$
\boxed{C_1=(3,3.25)}
$$
For Cluster 2:
$$
C_2=\{(8,7),(9,8),(8,9),(9,9)\}
$$
New X-coordinate:
$$
C_{2x}=\frac{8+9+8+9}{4}=8.5
$$
New Y-coordinate:
$$
C_{2y}=\frac{7+8+9+9}{4}=8.25
$$
Therefore:
$$
\boxed{C_2=(8.5,8.25)}
$$
Notice something important:

The initial centroids were:
$$
C_1=(2,3),\quad C_2=(8,7)
$$
After recalculation, they become:
$$
C_1=(3,3.25),\quad C_2=(8.5,8.25)
$$
The centroids have moved!

This happens because the algorithm calculates the actual mean position of all the points assigned to each cluster.

[Image: Lecture 14: K-Means Clustering — CPSC 330 Applied Machine Learning 2023W1]


[ubc-cs.github.io](https://ubc-cs.github.io/cpsc330-2023W1/lectures/14_K-Means.html?utm_source=chatgpt.com)

### Step 6: Repeat the distance calculation

Now we use the newly calculated centroids:
$$
C_1=(3,3.25)
$$

$$
C_2=(8.5,8.25)
$$
Again, we calculate the distance of every point from both centroids.

For example, consider P4 = (4,3).

Distance from the new C1:
$$
d(P_4,C_1)
=\sqrt{(4-3)^2+(3-3.25)^2}
$$

$$
=\sqrt{1+0.0625}
$$

$$
=1.031
$$
Distance from the new C2:
$$
d(P_4,C_2)
=\sqrt{(4-8.5)^2+(3-8.25)^2}
$$

$$
=\sqrt{20.25+27.5625}
$$

$$
=6.915
$$
Therefore, P4 still belongs to Cluster 1.

We repeat this process for all the points.

The result is:

| Cluster 1 | Cluster 2 |
| --- | --- |
| P1 (2,3) | P5 (8,7) |
| P2 (3,3) | P6 (9,8) |
| P3 (3,4) | P7 (8,9) |
| P4 (4,3) | P8 (9,9) |

All the assignments remain unchanged.

### Step 7: Check convergence

Now we calculate the centroids again.

Because the cluster assignments have not changed, the new centroids will also remain:
$$
C_1=(3,3.25)
$$

$$
C_2=(8.5,8.25)
$$
Therefore, the algorithm has converged.
K-Means completed
The final result is:

[Image: K-means Clustering: Complete Guide with Algorithm, Implementation & Best Practices - Interactive | Michael Brenndoerfer | Michael Brenndoerfer]


[mbrenndoerfer.com](https://mbrenndoerfer.com/writing/kmeans-clustering-complete-guide?utm_source=chatgpt.com)

- Cluster 1 contains P1, P2, P3 and P4.

- Cluster 2 contains P5, P6, P7 and P8.

The algorithm stops because no further changes are taking place.

# 5. What exactly is K-Means trying to optimize?

So far, we have understood the algorithm operationally. Now let's understand its mathematical objective.

K-Means tries to minimize the Within-Cluster Sum of Squares (WCSS).

It is also called the inertia of the clustering.

The objective function is:
$$
\boxed{
J=\sum_{k=1}^{K}\sum_{x_i\in C_k}
\|x_i-\mu_k\|^2
}
$$
Where:

-
$$
K
$$
= Number of clusters.

-
$$
C_k
$$
= Set of data points belonging to cluster k.

-
$$
x_i
$$
= Individual data point.

-
$$
\mu_k
$$
= Centroid of cluster k.

-
$$
\|x_i-\mu_k\|^2
$$
= Squared Euclidean distance between a point and its centroid.

In simple terms:

K-Means tries to keep the data points as close as possible to their respective centroids.

Let's calculate the objective function for our example.

For Cluster 1, whose centroid is (3, 3.25):

| Point | Squared distance |
| --- | --- |
| P1 (2,3) | 1.0625 |
| P2 (3,3) | 0.0625 |
| P3 (3,4) | 0.5625 |
| P4 (4,3) | 1.0625 |
| Total | 2.75 |

For Cluster 2, whose centroid is (8.5, 8.25):

| Point | Squared distance |
| --- | --- |
| P5 (8,7) | 1.8125 |
| P6 (9,8) | 0.3125 |
| P7 (8,9) | 0.8125 |
| P8 (9,9) | 0.8125 |
| Total | 3.75 |

Therefore:
$$
J=2.75+3.75
$$

$$
\boxed{J=6.5}
$$
This is the final WCSS for our clustering.

The algorithm attempts to minimize this value through repeated assignment and centroid-update operations.

# 6. Pseudocode of the K-Means algorithm

The complete algorithm can be represented as follows:

python

# K-Means Clustering

1. Select the number of clusters K.

2. Initialize K random centroids.

3. Repeat:

       For each data point:
           Calculate its distance from all centroids.
           Assign it to the nearest centroid.

       For each cluster:
           Calculate the mean of its assigned points.
           Update its centroid.

4. Until convergence.

5. Return the final clusters and centroids.

# 7. How do we determine the value of K?

This is an important question.

In practice, we generally don't know how many clusters exist in a dataset.

One popular approach is the Elbow Method.

The procedure is:

- Run K-Means with K = 1.

- Calculate WCSS.

- Repeat with K = 2, 3, 4, 5, etc.

- Plot K against WCSS.

- Identify the point where the reduction in WCSS starts becoming relatively small.

[Image: Weather Typing and Synoptic Climatology – CEVE 543 - Fall 2025]


[ceve543.github.io](https://ceve543.github.io/lectures/2025-10-27/index.html?utm_source=chatgpt.com)

The elbow point provides a reasonable choice for K.

Why?

Because increasing K generally decreases WCSS, but adding too many clusters makes the grouping unnecessarily complicated.

# 8. Advantages and limitations

| Advantages | Limitations |
| --- | --- |
| Simple to implement | K must be specified beforehand |
| Computationally efficient | Sensitive to initial centroids |
| Works well with numerical datasets | Sensitive to outliers |
| Easy to understand | Can converge to a local optimum |
| Suitable for relatively large datasets | Performs poorly with irregularly shaped clusters |

Important practical consideration: K-Means uses distance calculations. Therefore, features should generally be standardized when they have substantially different scales.

For example, if one feature is annual income (10,000–100,000) and another is age (18–70), income can dominate the distance calculation unless appropriate scaling is applied.

# 9. Applications of K-Means

[Image: Shopping Mall Customer Segmentation Data | Kaggle]



Customer segmentation

Group customers based on purchasing behavior.

[Image: Color Quantization using K-Means — scikit-learn 0.15-git documentation]



Image compression

Group similar pixel colors.

[Image: Batch Analysis (Document Triage) — LexPredict ContraxSuite  documentation]



Document clustering

Group similar documents.

[Image: 特征工程 -- Feature Engineering！（Kaggle学习教程）-CSDN博客]



Geographical clustering

Group nearby geographical locations.

# 10. Test your understanding

Let's check whether you have understood the algorithm.

1. What does K represent in K-Means?

Number of features

Number of clusters

Number of iterations

Number of data points

2. Why do we recalculate the centroid?

To increase the number of clusters

To calculate the mean of assigned data points

To remove all outliers

To normalize the dataset

3. When does K-Means generally stop?

When K becomes zero

When all points become identical

When cluster assignments or centroids stop changing

After exactly two iterations

The most important concept to remember: K-Means repeatedly performs two fundamental operations:

- Assignment step: Assign each data point to its nearest centroid.

- Update step: Recalculate each centroid using the mean of its assigned data points.

These two operations continue until convergence. This is the fundamental working principle of K-Means clustering.

## Teacher prompt

Show the simulation of this algo with a clear suitable example.

## ChatGPT response

# K-Means Clustering: Complete Numerical Simulation

Let's take a small dataset and execute the K-Means algorithm manually, iteration by iteration.

I will show:

- How initial centroids are selected.

- How distances are calculated.

- How data points are assigned to clusters.

- How new centroids are calculated.

- How the algorithm repeats these operations.

- How we determine that the algorithm has converged.

## 1. Problem statement

Suppose a shopping mall wants to divide eight customers into two groups based on two features:

- X-axis: Annual income (in arbitrary units).

- Y-axis: Annual spending score.

We have the following dataset.

| Customer | Income (X) | Spending (Y) |
| --- | --- | --- |
| P1 | 2 | 3 |
| P2 | 3 | 3 |
| P3 | 3 | 4 |
| P4 | 4 | 3 |
| P5 | 8 | 7 |
| P6 | 9 | 8 |
| P7 | 8 | 9 |
| P8 | 9 | 9 |

Our objective is to divide these eight customers into two clusters.

Therefore:
$$
\boxed{K=2}
$$
This means that we need two centroids, one for each cluster.

## 2. Step 1: Initialize the centroids

For our simulation, let's randomly select two existing data points as initial centroids.

Suppose we select:
$$
C_1=P_1=(2,3)
$$

$$
C_2=P_5=(8,7)
$$
These are our initial centroid positions.

Initial positions of the data points

C1
Initial centroid 1

C2
Initial centroid 2

P
Data points

Now we have initialized the algorithm.

But how does K-Means decide which customer belongs to which cluster?

It uses distance calculation.

## 3. Step 2: Calculate Euclidean distances

The Euclidean distance formula is:
$$
d(P,C)=\sqrt{(x_1-x_2)^2+(y_1-y_2)^2}
$$
We calculate the distance of every data point from both centroids.

Let's take P2 = (3,3).

Distance between P2 and C1:
$$
d(P_2,C_1)=
\sqrt{(3-2)^2+(3-3)^2}
$$

$$
=\sqrt{1+0}=\boxed{1}
$$
Distance between P2 and C2:
$$
d(P_2,C_2)=
\sqrt{(3-8)^2+(3-7)^2}
$$

$$
=\sqrt{25+16}
$$

$$
=\boxed{6.403}
$$
Now compare:
$$
1<6.403
$$
Therefore, P2 belongs to Cluster 1.

Let's calculate the distances for all eight points.

ITERATION 1 — DISTANCE TABLE

| Point | Distance to C1 (2,3) | Distance to C2 (8,7) | Nearest centroid |
| --- | --- | --- | --- |
| P1 (2,3) | 0.000 | 7.211 | C1 |
| P2 (3,3) | 1.000 | 6.403 | C1 |
| P3 (3,4) | 1.414 | 5.657 | C1 |
| P4 (4,3) | 2.000 | 5.831 | C1 |
| P5 (8,7) | 7.211 | 0.000 | C2 |
| P6 (9,8) | 8.602 | 1.414 | C2 |
| P7 (8,9) | 8.485 | 2.000 | C2 |
| P8 (9,9) | 9.220 | 2.236 | C2 |

How do we assign a point?

We simply compare the two distances:

- If distance to C1 is smaller, assign the point to Cluster 1.

- If distance to C2 is smaller, assign the point to Cluster 2.

Consequently, we obtain:
$$
Cluster_1=\{P1,P2,P3,P4\}
$$

$$
Cluster_2=\{P5,P6,P7,P8\}
$$
Assignment completed — Iteration 1

## 4. Step 3: Recalculate the centroids

Now comes the second important operation of K-Means.

We have assigned the data points to their respective clusters. We must now calculate the new centroid of each cluster.

Remember:

A centroid is the mean of all the data points belonging to that cluster.

### Calculation of new centroid C1

Cluster 1 contains:
$$
(2,3),(3,3),(3,4),(4,3)
$$
We calculate the mean of the X-coordinates:
$$
C_{1x}=\frac{2+3+3+4}{4}
=\frac{12}{4}=3
$$
We calculate the mean of the Y-coordinates:
$$
C_{1y}=\frac{3+3+4+3}{4}
=\frac{13}{4}=3.25
$$
Therefore:
$$
\boxed{C_1=(3,3.25)}
$$
### Calculation of new centroid C2

Cluster 2 contains:
$$
(8,7),(9,8),(8,9),(9,9)
$$
Mean of X-coordinates:
$$
C_{2x}=\frac{8+9+8+9}{4}
=\frac{34}{4}=8.5
$$
Mean of Y-coordinates:
$$
C_{2y}=\frac{7+8+9+9}{4}
=\frac{33}{4}=8.25
$$
Therefore:
$$
\boxed{C_2=(8.5,8.25)}
$$
### Observe how the centroids have moved

| Centroid | Initial position | New position |
| --- | --- | --- |
| C1 | (2, 3) | (3, 3.25) |
| C2 | (8, 7) | (8.5, 8.25) |

This movement is important.

The initial centroid was just a randomly selected starting point. After calculating the mean of the assigned data points, we get a more representative center for each cluster.

Centroid movement after Iteration 1
Hollow circles = old centroids; solid circles = updated centroids. Arrows show their movement.

## 5. Step 4: Start Iteration 2

Now we repeat the process.

But there is one important difference:

We no longer use the initial centroids (2,3) and (8,7).

We use the newly calculated centroids:
$$
C_1=(3,3.25)
$$

$$
C_2=(8.5,8.25)
$$
Now calculate the distances again.

Let's take P4 = (4,3).

Distance from P4 to C1:
$$
d(P_4,C_1)=
\sqrt{(4-3)^2+(3-3.25)^2}
$$

$$
=\sqrt{1+0.0625}
$$

$$
=\boxed{1.031}
$$
Distance from P4 to C2:
$$
d(P_4,C_2)=
\sqrt{(4-8.5)^2+(3-8.25)^2}
$$

$$
=\sqrt{20.25+27.5625}
$$

$$
=\boxed{6.914}
$$
Therefore, P4 remains in Cluster 1.

Let's perform the same operation for all eight points.

### Iteration 2: Distance calculation table

| Point | Distance to C1 | Distance to C2 | Assignment |
| --- | --- | --- | --- |
| P1 (2,3) | 1.031 | 8.132 | C1 |
| P2 (3,3) | 0.250 | 7.632 | C1 |
| P3 (3,4) | 0.750 | 6.727 | C1 |
| P4 (4,3) | 1.031 | 6.915 | C1 |
| P5 (8,7) | 6.021 | 1.601 | C2 |
| P6 (9,8) | 7.632 | 0.791 | C2 |
| P7 (8,9) | 7.632 | 1.601 | C2 |
| P8 (9,9) | 8.132 | 1.061 | C2 |

All eight points remain in their original clusters.

Therefore:
$$
Cluster_1=\{P1,P2,P3,P4\}
$$

$$
Cluster_2=\{P5,P6,P7,P8\}
$$
## 6. Step 5: Recalculate centroids again

Since the cluster assignments have not changed, let's calculate the centroids again.

For Cluster 1:
$$
C_1=\left(
\frac{2+3+3+4}{4},
\frac{3+3+4+3}{4}
\right)
$$

$$
\boxed{C_1=(3,3.25)}
$$
For Cluster 2:
$$
C_2=\left(
\frac{8+9+8+9}{4},
\frac{7+8+9+9}{4}
\right)
$$

$$
\boxed{C_2=(8.5,8.25)}$

Compare the centroids:

| Centroid | Previous | Current |
| --- | --- | --- |
| C1 | (3, 3.25) | (3, 3.25) |
| C2 | (8.5, 8.25) | (8.5, 8.25) |

There is no movement in either centroid.
Convergence achieved
This means the algorithm has reached its stopping condition.

## 7. Final clustering result

Final clusters

# Cluster 1

## (3, 3.25)

Final centroid

P1, P2, P3, P4

# Cluster 2

## (8.5, 8.25)

Final centroid

P5, P6, P7, P8

Final centroid locations and cluster membership after convergence.

## 8. Summary of the complete simulation

| Operation | Iteration 1 | Iteration 2 |
| --- | --- | --- |
| Centroid C1 at start | (2,3) | (3,3.25) |
| Centroid C2 at start | (8,7) | (8.5,8.25) |
| Cluster 1 | P1–P4 | P1–P4 |
| Cluster 2 | P5–P8 | P5–P8 |
| Updated centroids | (3,3.25), (8.5,8.25) | Unchanged |
| Status | Continue | Stop |

The entire process can be understood through this simple cycle:

1. Initialize K centroids

2. Calculate distances

3. Assign points to nearest centroids

4. Recalculate centroid means

5. Have centroids converged?

NO
Repeat steps 2–5

YES
Return final clusters

## 9. One important observation

Notice that in our example, the cluster assignments did not change during Iteration 2.

However, in other datasets, some points may move from one cluster to another after the centroids are updated. In that case, K-Means must continue for additional iterations.

Also, convergence does not necessarily mean that we have found the globally optimal clustering. The result can depend on the initial centroid selection.

Correction to the Iteration 2 distance table: The accurate distances (rounded to three decimal places), using the updated centroids, are:

| Point | Distance to C1 | Distance to C2 |
| --- | --- | --- |
| P1 | 1.031 | 8.355 |
| P2 | 0.250 | 7.603 |
| P3 | 0.750 | 6.951 |
| P4 | 1.031 | 6.915 |
| P5 | 6.250 | 1.346 |
| P6 | 7.653 | 0.559 |
| P7 | 7.620 | 0.901 |
| P8 | 8.310 | 0.901 |

The assignments and final centroids remain exactly the same.

Next, a useful exercise would be to work through a dataset where some points actually change clusters between iterations, so you can see why repeating the assignment and update steps is necessary.

If you want, I can:

- Continue with next iteration in the detailed simulation

- Explain practical considerations and common challenges

- Extend with visualized iteration results in a summary table
