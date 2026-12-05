# Lecture 29 · KNN, K-Means Clustering & Decision Tree

[Video](https://www.youtube.com/watch?v=iLvc44OJYk4&list=PLW5Q_JcFMZa8&index=31) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=iLvc44OJYk4>

#### Core Concepts

- **K-Nearest Neighbours (KNN)**: A **supervised**, distance-based classification algorithm (using Euclidean or Manhattan distance). Classified as a **Lazy Learner** because it stores the training dataset without building an explicit model upfront and performs all computation at classification time (analogous to *lazy swapping* in OS Demand Paging). Always choose an **odd $K$** to prevent majority-voting ties. Features on different scales (e.g., grams vs. cm) should be normalised/standardised before computing distances.

- **K-Means Clustering**: An **unsupervised**, partitional, centroid-based clustering algorithm (no labelled data). Partitions data into $K$ clusters by iteratively minimising **WCSS (Within-Cluster Sum of Squares)**—keeping points close to their respective centroids:

  1.  Choose $K$ and initialise $K$ centroids.

  2.  Compute Euclidean distance from every point to every centroid; assign each point to the nearest centroid.

  3.  Recompute each centroid as the mean of its assigned points.

  4.  Repeat until **convergence** (centroids stop moving / cluster assignments remain unchanged),.

- **Decision Tree**: A hierarchical tree of decision nodes and leaf nodes. Splits are selected using **Information Gain (IG)**, which measures the reduction in **Entropy** (impurity/uncertainty) after splitting on a candidate feature. Deep trees with excessive branches cause **overfitting** (memorising training data), which is mitigated via **Pruning**.

#### Mathematical Formulas & Worked Numericals

- **Entropy & Information Gain**,:

  $$H(S) = -\sum_{i} p_i \log_2(p_i), \qquad \text{IG}(S, A) = H(S) - H_{\text{weighted}}(S \mid A)$$

- **Worked Numerical 1 (KNN Fruit Classification)**: 6 labelled fruits ($F_1$–$F_3$ Apple, $F_4$–$F_6$ Orange; features: Weight, Diameter) and test point $F_7$. Compute Euclidean distances from $F_7$ to $F_1$–$F_6$, sort ascending, and take top $K = 3$: all 3 nearest neighbours are Apple $\implies$ classified as **Apple** ($K = 1, 3, 5 \to$ Apple; $K = 6 \to$ **Tie**),.

- **Worked Numerical 2 (K-Means Clustering, $K = 2$, 8 Points $P_1$–$P_8$)**,:

  - Initial centroids $C_1 = (2, 3)$, $C_2 = (7, 8)$.

  - Iteration 1 assigns $P_1$–$P_4$ to Cluster 1 and $P_5$–$P_8$ to Cluster 2; centroids shift to $C_1' = (3, 3.25)$ and $C_2' = (8.5, \dots)$,.

  - Iteration 2 recomputes distances to $C_1', C_2'$; assignments remain identical $\implies$ **Converged** (Cluster 1 WCSS $= 2.75$),.

- **Worked Numerical 3 (Decision Tree — Weather–Play Dataset)**:

  - Initial dataset ($7$ Yes, $3$ No): $H(S) = 0.881$.

  - Splitting on **Outlook**: Sunny ($2$ Yes, $2$ No) $\implies H = -\left(\frac{2}{4}\log_2\frac{2}{4} + \frac{2}{4}\log_2\frac{2}{4}\right) = \mathbf{1.0}$; Cloudy ($3$ Yes, $0$ No) $\implies H = \mathbf{0}$ (pure leaf). Compute $\text{IG}(\text{Outlook})$ vs. $\text{IG}(\text{Humidity})$ to select the root node; under Rainy, split on **Wind** (Weak $\to$ Yes).

#### Instructor Suggestions

- **Exam Alert:** **K-Means Clustering** will appear in the exam (the value of $K$ will be provided; show centroid updates and convergence). Practise **Information Gain** calculations for selecting root and child nodes.
