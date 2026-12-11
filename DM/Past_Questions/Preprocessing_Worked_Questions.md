# Preprocessing Class-Test and Semester Practice

The [preprocessing chapter](../02_Data_Preprocessing/Data_Preprocessing.md) covers the Assignment 26 methods. This file keeps the additional topics and worked questions used by the class-test and semester-paper indexes.

## Attribute types

- **Nominal.** Categories have no natural order, as with blood group. Compare values for equality or count occurrences.
- **Ordinal.** Categories have an order, such as low, medium and high. The size of the gap between categories is unspecified.

## Dimensionality reduction

Dimensionality reduction uses fewer features while preserving useful information. **Feature selection** keeps some original features. **Feature extraction** builds new features, as when PCA projects data onto a smaller set of directions. With many irrelevant coordinates, distances can become less informative and neighborhoods become sparse. Removing irrelevant features can improve both speed and the usefulness of distances.

## Boxplot of ten class-test marks

**Question.** Use a boxplot to identify outliers among the marks 12, 12, 15, 18, 20, 22, 25, 27, 28 and 35.

**Solution.** The marks are sorted. The median is $(20+22)/2=21$. Split the data into two halves of five and take the middle value of each half. This gives $Q_1=15$ and $Q_3=27$. The interquartile range is $12$, so the lower fence is $15-1.5(12)=-3$ and the upper fence is $27+1.5(12)=45$.

**Result.** All marks lie within the fences. There are **no boxplot outliers**. The five-number summary is $(12,15,21,27,35)$, so the whiskers end at 12 and 35.

## Entropy-based discretization

Equal-width and equal-frequency methods ignore the class label. Entropy-based discretization chooses a split that makes the resulting groups as class-pure as possible.

### Entropy

For a dataset $S$ with $c$ classes,

$$
H(S)=-\sum_{i=1}^{c}p_i\log_2 p_i.
$$

- $H(S)=0$ when all records belong to one class.
- Entropy increases as the class mixture becomes more even.
- For two equally represented classes, $H(S)=1$.

### Evaluating a candidate split

A threshold $v$ divides $S$ into

$$
S_1=\{x:x\le v\},\qquad S_2=\{x:x>v\}.
$$

The weighted entropy after splitting is

$$
I(S_1,S_2)=\frac{|S_1|}{|S|}H(S_1)+\frac{|S_2|}{|S|}H(S_2).
$$

The information gain is

$$
\operatorname{Gain}(v,S)=H(S)-I(S_1,S_2).
$$

Choose the split with **maximum information gain**, which is the same as choosing the minimum weighted child entropy.

The weighting is essential: a very pure child group containing only one record should not dominate the choice of split. Each child entropy is weighted by the fraction of records assigned to that child.

### Worked example

Consider

$$
(0,P),(4,P),(12,P),(16,N),(16,N),(18,P),(24,N),(26,N),(28,N).
$$

There are four positive and five negative records, so

$$
H(S)=-\frac{4}{9}\log_2\frac{4}{9}-\frac{5}{9}\log_2\frac{5}{9}
\approx 0.991.
$$

Try the split $v=14$:

$$
S_1=\{(0,P),(4,P),(12,P)\},
$$

which is pure, so $H(S_1)=0$. The second group contains one positive and five negatives:

$$
H(S_2)=-\frac{1}{6}\log_2\frac{1}{6}-\frac{5}{6}\log_2\frac{5}{6}
\approx 0.650.
$$

Therefore,

$$
I(S_1,S_2)=\frac{3}{9}(0)+\frac{6}{9}(0.650)\approx0.433,
$$

and

$$
\operatorname{Gain}(14,S)=0.991-0.433\approx0.558.
$$

Repeat this calculation for candidate midpoints between consecutive **distinct** values. Do not place identical values on opposite sides of one threshold.

### Complete Threshold Comparison and Termination

For the nine labeled values above, the candidate midpoints and gains are:

| Threshold | Left counts (P,N) | Right counts (P,N) | Weighted entropy | Information gain |
|---|---|---|---:|---:|
| 2 | (1,0) | (3,5) | 0.848386 | 0.142690 |
| 8 | (2,0) | (2,5) | 0.671316 | 0.319760 |
| 14 | (3,0) | (1,5) | 0.433348 | 0.557728 |
| 17 | (3,2) | (1,3) | 0.899985 | 0.091091 |
| 21 | (4,2) | (0,3) | 0.612197 | 0.378879 |
| 25 | (4,3) | (0,2) | 0.766289 | 0.224788 |
| 27 | (4,4) | (0,1) | 0.888889 | 0.102187 |

The best first split is 14. Recursive discretization repeats the search inside mixed intervals. Stop using a declared gain, minimum-bin-size, or statistical criterion; otherwise repeated splitting can encode noise.

Entropy-based binning uses the labels, so learn its thresholds from training data only. This same weighted-uncertainty calculation will later choose decision-tree branches.

For categorical hierarchies, domain/schema knowledge can specify street-city-state-country. Ordering attributes by their numbers of distinct values can suggest this hierarchy, but counts alone do not prove valid containment: cities can share names and postal regions need not nest cleanly in administrative regions.

## 2026 Q2(b): Bin-Mean Smoothing

**Question.** Use smoothing by bin means with a bin depth of 3 on these values.

$$
7,12,5,8,5,9,13,12,19,7,12,12,13,3,4,5,13,8,7,6,
$$

**Solution.** Sort the values first.

$$
3,4,5,5,5,6,7,7,7,8,8,9,12,12,12,12,13,13,13,19.
$$

A bin depth of 3 means three observations per bin. The final bin contains the remaining two observations.

| Bin | Original values | Mean | Smoothed bin |
|---|---|---:|---|
| $B_1$ | $3,4,5$ | $4$ | $4,4,4$ |
| $B_2$ | $5,5,6$ | $5.33$ | $5.33,5.33,5.33$ |
| $B_3$ | $7,7,7$ | $7$ | $7,7,7$ |
| $B_4$ | $8,8,9$ | $8.33$ | $8.33,8.33,8.33$ |
| $B_5$ | $12,12,12$ | $12$ | $12,12,12$ |
| $B_6$ | $12,13,13$ | $12.67$ | $12.67,12.67,12.67$ |
| $B_7$ | $13,19$ | $16$ | $16,16$ |

**Result.** The smoothed sequence, in sorted order, is

$$
4,4,4,5.33,5.33,5.33,7,7,7,8.33,8.33,8.33,
12,12,12,12.67,12.67,12.67,16,16.
$$

Where integer output is required, the rounding rule should be stated explicitly.

## 2026 Q2(c): Boxplot Outliers

**Question.** Identify potential boxplot outliers from the following data, shown in sorted order.

$$
\begin{aligned}
&0.11,0.18,0.23,0.51,1.19,1.30,1.32,1.73,2.06,2.16,2.37,\\
&2.91,4.50,4.51,4.66,14.68,14.82,27.44,39.41,41.04,49.09,60.05.
\end{aligned}
$$

**Solution.** Using the median-of-halves convention,

$$
\text{median}=\frac{2.37+2.91}{2}=2.64,
$$

$$
Q_1=1.30,\qquad Q_3=14.82.
$$

Therefore,

$$
\operatorname{IQR}=Q_3-Q_1=14.82-1.30=13.52.
$$

The fences are

$$
Q_1-1.5\operatorname{IQR}
=1.30-1.5(13.52)
=-18.98,
$$

$$
Q_3+1.5\operatorname{IQR}
=14.82+1.5(13.52)
=35.10.
$$

**Result.** The potential outliers are

$$
\boxed{39.41,\ 41.04,\ 49.09,\ 60.05}.
$$

A boxplot identifies unusual observations but does not establish that they are erroneous.
