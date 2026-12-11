# Chapter 2. Data Preprocessing

Preprocessing turns incomplete, inconsistent or poorly scaled records into data you can compare and analyze. The operation depends on the problem. Missing values require a cleaning decision, while attributes measured on different scales may need normalization.

## 1. Data Quality and Cleaning

### Is the data fit for the task?

| Dimension | What to check | Example |
|---|---|---|
| Accuracy | Does the recorded value agree with reality at the precision the task needs? | Age rounded to years may suit a survey. A study of newborns may need age in days. |
| Completeness | Are the required records and fields present? | A missing postcode matters for delivery. It may have no effect on basket counts. |
| Consistency | Do equivalent records use compatible values and definitions? | Convert sales to a common currency before summing revenue across branches. |
| Timeliness | Is the value current enough for its use? | Stock counts can be valid at closing time and stale for a live order. |
| Believability | Is the source and collection procedure trustworthy? | Check whether prices came from audited receipts or a manually copied list. |

### Missing values

First check why the value is absent. A sensor that mainly fails at high temperatures can bias the results if you discard all its missing readings.

| Method | When it can help | Limitation |
|---|---|---|
| Delete incomplete rows | Few rows are affected and their omission is unlikely to bias the analysis. | Uses fewer observations and may discard a whole subgroup. |
| Recover the value or mark it as unknown | A reliable source can supply the value, or the analysis can preserve the fact that it was missing. | Manual recovery costs time. An unknown marker needs explicit handling. |
| Impute with a typical value | Use a mean or median for numeric data and a mode for categorical data. A relevant group can supply its own estimate. | Repeated replacements reduce variation. Use only group labels available when the method runs. |
| Predict from other attributes | Neighboring records or a fitted model provide evidence about the missing value. | The estimate inherits the model's assumptions and errors. |

Fit imputation statistics from the training data when building a predictive model.

### Noise and smoothing

**Noise** is unwanted variation or measurement error. To smooth by binning, **sort the values → form bins → replace the values within each bin**. **Bin depth** sets how many observations go into each full bin. A depth of 4 means groups of four after sorting. If the problem gives the **number of bins**, that is how many groups to form. When bins are already listed, smooth each given bin directly. For raw data, state how you formed the bins before smoothing.

- **Bin means.** Replace each value with the average of its bin. Extreme values can pull the average toward them.
- **Bin medians.** Use each bin's median to reduce the effect of extreme values.
- **Bin boundaries.** Replace each value with its nearer bin endpoint. Declare a tie rule.
- **Regression smoothing.** Fit a trend and use its fitted values when the data follow a useful relationship.

#### CT1 Q2(d): Smoothing cricket scores by bin means

**Question.** A cricket team scored 130, 150, 160, 165, 195, 200, 205, 210, 220, 225, 235, 245, 250, 125, 30, 133, 313, 235, 136 and 240 runs in 20 matches. Smooth the scores by bin means with a bin depth of 4.

**Solution.**

1. **Sort and group.** Read the sorted bins from top to bottom. Each full bin has four scores. Keep both occurrences of 235.
2. **Compute each mean.** Add the scores in a bin and divide by 4. Replace every score in that bin with the result.

| Bin | Sorted scores | Mean |
|---|---|---:|
| 1 | 30, 125, 130, 133 | $418/4=104.5$ |
| 2 | 136, 150, 160, 165 | $611/4=152.75$ |
| 3 | 195, 200, 205, 210 | $810/4=202.5$ |
| 4 | 220, 225, 235, 235 | $915/4=228.75$ |
| 5 | 240, 245, 250, 313 | $1048/4=262$ |

**Result.** In sorted order, the smoothed sequence contains four copies each of **104.5, 152.75, 202.5, 228.75 and 262**. The low score of 30 pulls the first mean down. The high score of 313 pulls the last mean up.

#### A partial bin in 2026 Q2(b)

The semester paper gives 20 observations at depth 3. That makes six full bins and a final bin of two. The final bin is $(13,19)$, so its mean is $(13+19)/2=16$ and it becomes **16, 16**. Divide by the two actual observations in that bin. [Full 2026 worked question](../Past_Questions/Preprocessing_Worked_Questions.md#2026-q2b-bin-mean-smoothing)

#### Extra practice: medians and boundaries on two bins from 2026 Q2(b)

**Question.** Use the first and last bins from the semester problem, $(3,4,5)$ and $(13,19)$. Smooth them by the median and nearest observed boundary. Choose the lower boundary for ties.

**Solution.** For $(3,4,5)$ the median is 4. The middle value 4 is one unit from both endpoints, so boundary smoothing moves it to 3. For $(13,19)$ the median is $(13+19)/2=16$, and both observations are already boundaries.

**Result.**

| Bin | By median | By nearest boundary |
|---|---|---|
| 3, 4, 5 | 4, 4, 4 | 3, 3, 5 |
| 13, 19 | 16, 16 | 13, 19 |

A one-observation bin stays the same under all three methods.

For regression smoothing, imagine a loading-bay sensor reads 27.7°C while direct sunlight briefly warms it. A trend fitted to shaded readings estimates 24.0°C at that time. Use the fitted value for the shaded trend and keep the original reading with its sunlight flag.

### Quartiles and boxplot outliers

The **25th percentile ($Q_1$)** marks the lower quarter of the sorted data. The **75th percentile ($Q_3$)** marks the upper three-quarters cutoff. For these boxplot problems, use the **median-of-halves** method.

1. **Sort** the original observations and count their positions from 1. Keep repeated values.
2. **Split in half.** If the number of observations is odd, set aside the middle observation. If it is even, split between the two middle observations.
3. **Find the middle of each half.** The lower half gives $Q_1$. The upper half gives $Q_3$. If a half has an even number of observations, average its two middle values.

Different percentile conventions can give different results. Use the convention specified in the question. Once you have the quartiles, test for outliers as follows.

1. **Find the spread.** The interquartile range is $IQR=Q_3-Q_1$.
2. **Find the fences.** Use $Q_1-1.5IQR$ and $Q_3+1.5IQR$.
3. **Check observations.** Values beyond either fence are potential outliers. The whiskers end at the most extreme observed values still inside the fences. Investigate flagged observations before removing them.

### Bin means and boxplot fences for ages

**Question.** The sorted ages are in the table below. Smooth them with bin depth 3 and flag potential boxplot outliers. Use the median-of-halves convention excluding the overall median.

| Consecutive triples | | |
|---|---|---|
| 13, 15, 16 | 16, 19, 20 | 20, 21, 22 |
| 22, 25, 25 | 25, 25, 30 | 33, 33, 35 |
| 35, 35, 35 | 36, 40, 45 | 46, 52, 70 |

**Solution.** Read the triples left to right, then down. Replace each value in a triple by its mean. For example, the first triple gives $(13+15+16)/3=14.67$, and the last gives $(46+52+70)/3=56$.

**Find the quartile positions using the original ages.** There are 27 ages, so the overall median is the $(27+1)/2=14$th value, which is 25. Leave that occurrence of 25 out of the two halves. Both halves have 13 values, so the middle of either half is its 7th value, with six values on each side.

| Quartile | Positions in the sorted list | Where to look | Value |
|---|---|---|---:|
| $Q_1$, 25th percentile | Lower half, 1–13 | 7th in the lower half = 7th overall | 20 |
| $Q_3$, 75th percentile | Upper half, 15–27 | 7th in the upper half = $15+6=21$st overall | 35 |

**Find the fences.** $IQR=35-20=15$. The lower fence is $20-1.5(15)=-2.5$, and the upper fence is $35+1.5(15)=57.5$.

**Result.** The smoothed bins each contain three copies of their mean, in order: $14.67,18.33,21,24,26.67,33.67,35,40.33,56$. On the original data, $70$ is the only potential outlier. The last smoothed bin shows how an extreme value can pull up its neighbors. Bin medians are an alternative if that sensitivity matters.

![Boxplot of the assignment ages. The box spans 20 to 35, the median is 25, the whiskers end at 13 and 52, and age 70 lies beyond the upper fence of 57.5.](assets/assignment-ages-boxplot.png)

*The dashed fences flag outliers. The solid whiskers end at the most extreme observations inside the fences.*

## 2. Data Integration

**Data integration** combines records from different sources into one usable view.

| Issue | Decision | Example |
|---|---|---|
| Schema matching | Identify fields that have the same meaning. | Match one system's customer ID with another system's customer number. |
| Entity matching and duplicates | Decide whether two records describe the same real-world entity. | Standardize names and check addresses before merging customer records. |
| Redundancy | Identify fields that repeat information. | Keep date of birth and derive age at the required date. |
| Value conflicts | Reconcile units, codes and differing values. | Convert pounds to kilograms and use the same date format before comparing measurements. |

Compare totals and counts after merging. A join that matches one record to several duplicates can inflate an aggregate.

For example, shipment S01 appears as 2 kg in one log and 2,000 g in another. Convert the units, match the IDs, and count this shipment once. Summing both rows would give 4 kg for the same shipment.

## 3. Normalization and Paired Measurements

### Variance and standard deviation

To measure spread, square each observation's distance from the mean. **Population variance** averages those squares over all $n$ values. **Sample variance** uses $n-1$ when estimating population variance from a sample. The **standard deviation** is the square root of variance, so it has the same units as the original data.

### Normalization methods

Let $x$ be a value, $\mu$ the mean of the reference data, and $\sigma$ its standard deviation. The calculation uses the same fitted statistics for every value.

| Method | How to apply it | Range |
|---|---|---|
| Min–max to $[0,1]$ | $(x-\min)/(\max-\min)$ | Fitted values lie in $[0,1]$. Future values outside the fitted endpoints can fall outside that interval. |
| Z-score | $(x-\mu)/\sigma$ | No fixed range. A score of $2$ means two standard deviations above the mean. |
| Mean-absolute-deviation scaling | Divide $x-\mu$ by the average of $\lvert x-\mu\rvert$ across the reference data. | No fixed range. |
| Decimal scaling | Divide by $10^j$. Choose the smallest nonnegative integer $j$ that makes the largest fitted absolute value strictly below $1$. | Fitted values lie in $(-1,1)$. |

A constant column has zero range and spread. Handle it explicitly before applying a formula that divides by either.

### Four ways to normalize the same values

**Question.** Normalize $200,300,400,600,1000$ using min–max scaling to $[0,1]$, population z-scores, mean-absolute-deviation scaling, and decimal scaling.

**Solution.** The range is $1000-200=800$ and the mean is $500$. The squared deviations total $400000$ and the absolute deviations total $1200$. Divide each total by 5.

The resulting population standard deviation is $\sqrt{80000}\approx282.843$, and the mean absolute deviation about the mean is $240$. For decimal scaling, divide by $10^4$ so the largest absolute result is strictly below 1.

**Result.**

| Method | Calculation for 200 | All five values in order |
|---|---:|---|
| Min–max | $(200-200)/800$ | 0, .125, .25, .5, 1 |
| Z-score | $(200-500)/282.843$ | −1.061, −.707, −.354, .354, 1.768 |
| Mean absolute deviation | $(200-500)/240$ | −1.250, −.833, −.417, .417, 2.083 |
| Decimal | $200/10000$ | .02, .03, .04, .06, .10 |

### Scaling the age 35

**Question.** Use the ages in the binning example above to scale $35$ by min–max to $[0,1]$, by z-score using the given standard deviation $12.94$, and by decimal scaling. Which method would you choose?

**Solution.** The endpoints are 13 and 70. The 27 ages sum to 809, giving a mean of $809/27\approx29.963$. The largest absolute value is 70, so decimal scaling divides by 100.

**Result.**

| Method | Calculation | Result |
|---|---|---:|
| Min–max | $(35-13)/(70-13)$ | 0.386 |
| Z-score | $(35-809/27)/12.94$ | 0.389 |
| Decimal | $35/100$ | 0.35 |

Choose **z-score** if the task is to express how far 35 lies above the mean. Choose **min–max** if the next step requires a fixed fitted range. The large age of 70 affects both the min–max range and the z-score statistics.

### Correlation and covariance

Keep each age paired with the body-fat measurement from the same adult. Subtract each attribute's mean, then multiply the two deviations for each adult. Pairs that move together tend to give positive products.

$$
\operatorname{cov}(x,y)=\frac{\sum_i(x_i-\bar{x})(y_i-\bar{y})}{n-1},
\qquad
r=\frac{\operatorname{cov}(x,y)}{s_xs_y}.
$$

Here $n$ counts pairs, and $s_x,s_y$ are the sample standard deviations. For population covariance, divide by $n$ and use population standard deviations for both columns. Either consistent convention gives the same Pearson $r$. Its sign gives the direction of the linear relationship, and its magnitude gives the strength. A constant column makes $r$ undefined.

### Worked example: standardizing paired measurements

**Question.** Standardize these paired ages and body-fat percentages using population standard deviations. Then find the sample covariance and Pearson correlation.

| Adult | Age | Body fat % |
|---:|---:|---:|
| 1 | 23 | 9.5 |
| 2 | 23 | 26.5 |
| 3 | 27 | 7.8 |
| 4 | 27 | 17.8 |
| 5 | 39 | 31.4 |
| 6 | 41 | 25.9 |
| 7 | 47 | 27.4 |
| 8 | 49 | 27.2 |
| 9 | 50 | 31.2 |
| 10 | 52 | 34.6 |
| 11 | 54 | 42.5 |
| 12 | 54 | 28.8 |
| 13 | 56 | 33.4 |
| 14 | 57 | 30.2 |
| 15 | 58 | 34.1 |
| 16 | 58 | 32.9 |
| 17 | 60 | 41.2 |
| 18 | 61 | 35.7 |

**Solution.** Subtract each column's own mean and divide by its own standard deviation. Age has mean $46.4444$ and standard deviation $12.8462$. Body-fat percentage has mean $28.7833$ and standard deviation $8.9937$.

For the first adult, the age score is $(23-46.4444)/12.8462=-1.825$. The body-fat score is $(9.5-28.7833)/8.9937=-2.144$. Keep the original pairing when multiplying the centered values. Those products sum to $1700.3333$.

**Result.**

| Adult | Age z-score | Body fat z-score |
|---:|---:|---:|
| 1 | −1.825 | −2.144 |
| 2 | −1.825 | −0.254 |
| 3 | −1.514 | −2.333 |
| 4 | −1.514 | −1.221 |
| 5 | −0.580 | 0.291 |
| 6 | −0.424 | −0.321 |
| 7 | 0.043 | −0.154 |
| 8 | 0.199 | −0.176 |
| 9 | 0.277 | 0.269 |
| 10 | 0.432 | 0.647 |
| 11 | 0.588 | 1.525 |
| 12 | 0.588 | 0.002 |
| 13 | 0.744 | 0.513 |
| 14 | 0.822 | 0.158 |
| 15 | 0.900 | 0.591 |
| 16 | 0.900 | 0.458 |
| 17 | 1.055 | 1.381 |
| 18 | 1.133 | 0.769 |

The sample covariance is $1700.3333/17\approx100.0196$. Using population conventions gives $1700.3333/18\approx94.4630$. Divide that population covariance by the product of the population standard deviations to get $r\approx0.8176$. In this sample the two measurements are positively correlated.

## 4. Discretization and Concept Hierarchies

**Discretization** replaces continuous values with interval labels. For example, age 23 can become “20 to under 30.” This can make patterns easier to describe and lets methods that require categories work with numeric measurements.

| Method | How it forms groups |
|---|---|
| Equal-frequency | Sort observations and aim for the same number in each bin. State how you handle remainders or ties at a boundary. |
| Equal-width | Divide the numeric range into intervals of the same width, even if some intervals contain few records. Use a consistent rule at boundaries. |
| Clustering | Group nearby values. In one dimension, single linkage can cut at the largest gaps between consecutive sorted values. |

### Comparing three bins for sales prices

**Question.** Divide $5,10,11,13,15,35,50,55,72,92,204,215$ into three groups by equal depth, equal width, and clustering.

**Solution.**

1. **Equal depth.** Put four sorted observations in each group.
2. **Equal width.** Divide the range $215-5=210$ by 3. The intervals are $[5,75)$, $[75,145)$ and $[145,215]$.
3. **Single-linkage clustering.** Cut the two largest adjacent gaps, $112$ and $20$. Two gaps have width $20$, so break the tie at the earlier gap, between 15 and 35.

**Result.**

| Method | First group | Second group | Third group |
|---|---|---|---|
| Equal depth | 5, 10, 11, 13 | 15, 35, 50, 55 | 72, 92, 204, 215 |
| Equal width | 5, 10, 11, 13, 15, 35, 50, 55, 72 | 92 | 204, 215 |
| Single linkage | 5, 10, 11, 13, 15 | 35, 50, 55, 72, 92 | 204, 215 |

### ChiMerge

ChiMerge uses the **class labels** to decide which adjacent intervals are similar enough to merge.

1. **Initialize.** Sort the distinct values of one numeric feature and start with one interval per value. Record the class counts in each interval.
2. **Score adjacent pairs.** Make a two-row table of class counts. Let $O$ be a cell's observed count and $E$ its expected count if the two intervals have the same class proportions.
3. **Merge the smallest score.** A low chi-square score means the observed proportions are close to the common proportions. Merge that pair, combine its counts and recompute the scores against its new neighbors.
4. **Stop and report.** For the assignment's Iris task, stop at six intervals or fewer. Repeat independently for each of the four numeric attributes. Put each split point between the highest value of one interval and the lowest value of the next.

$$
E=\frac{\text{row total}\times\text{column total}}{\text{table total}},
\qquad
\chi^2=\sum_{E>0}\frac{(O-E)^2}{E}.
$$

A program can use these same steps as a loop. Declare how you break equal-score ties, such as choosing the leftmost pair, so another run produces the same intervals.

#### Worked example: ChiMerge on Iris petal lengths

**Question.** The table counts Iris flowers with petal lengths from **4.5 to 4.9 cm**. Start with one interval per distinct length. Apply ChiMerge until two intervals remain and report the split point.

| Petal length (cm) | Versicolor | Virginica |
|---:|---:|---:|
| 4.5 | 7 | 1 |
| 4.6 | 3 | 0 |
| 4.7 | 5 | 0 |
| 4.8 | 2 | 2 |
| 4.9 | 2 | 3 |

**Solution.**

**1. Score each adjacent pair.** Take 4.8 and 4.9 cm. Together they have **4 Versicolor and 5 Virginica**, so their combined class shares are $4/9$ and $5/9$.

**Expected count = row size × combined class share.** The 4.8 cm row has 4 flowers, so its expected Versicolor count is $4\times(4/9)=16/9$.

**Cell score = squared difference ÷ expected count.** For that same cell, $\frac{(2-16/9)^2}{16/9}=\frac{(2/9)^2}{16/9}=\frac{1}{36}$.

| Cell | Observed $O$ | Expected $E$ | Contribution $(O-E)^2/E$ |
|---|---:|---:|---:|
| 4.8 cm, Versicolor | 2 | $4\times(4/9)=16/9$ | $1/36$ |
| 4.8 cm, Virginica | 2 | $4\times(5/9)=20/9$ | $1/45$ |
| 4.9 cm, Versicolor | 2 | $5\times(4/9)=20/9$ | $1/45$ |
| 4.9 cm, Virginica | 3 | $5\times(5/9)=25/9$ | $4/225$ |

**Pair score.** $\chi^2=1/36+1/45+1/45+4/225=0.090$. The smallest score in the next table determines the first merge.

| Initial pair (cm) | $\chi^2$ |
|---|---:|
| 4.5 and 4.6 | 0.413 |
| **4.6 and 4.7** | **0.000** |
| 4.7 and 4.8 | 3.214 |
| 4.8 and 4.9 | 0.090 |

**2. Merge 4.6 and 4.7.** Both contain only Versicolor, so their score is zero. Their merged counts are $(3+5,0)=(8,0)$. Recompute the scores against the two neighbors. With 4.5, the observed rows are now $(7,1)$ and $(8,0)$. Both rows have size 8, so the pooled counts $(15,1)$ give expected counts $(7.5,0.5)$ per row. The new score is $2(0.5^2/7.5+0.5^2/0.5)\approx1.067$. With 4.8, the new score is **4.800**. The untouched pair 4.8 and 4.9 still scores **0.090**, now the smallest available score.

**3. Merge 4.8 and 4.9.** Their counts become $(2+2,2+3)=(4,5)$. The two remaining scores are **1.067** for 4.5 with 4.6–4.7 and **6.296** for 4.6–4.7 with 4.8–4.9. Merge 4.5 with 4.6–4.7 and stop at two intervals.

**Result.** The first interval contains the observed lengths **4.5–4.7 cm** with counts $(15,1)$. The second contains **4.8–4.9 cm** with counts $(4,5)$. Put the split halfway between their nearest observed values, at **$(4.7+4.8)/2=4.75$ cm**.

This hand calculation uses one feature and a two-interval limit. The assignment program applies the same loop independently to all four features with a six-interval limit.

### Concept hierarchies

A **concept hierarchy** links fine values to broader categories. For example, City rolls up to State, then to Country.

![Nominal hierarchy with street, city, state and country levels and their distinct-value counts](assets/nominal-hierarchy-lecture.png)

*Read from street up to country. The distinct counts suggest which levels are finer. Check that each child maps to one parent.*

- **Nominal.** Count distinct values in each candidate attribute and use attributes with more distinct values as candidates for finer levels. Then verify that each child value maps to exactly one parent. If a city name occurs in two states, use a key that distinguishes those cities before building the hierarchy.
- **Numeric.** Split the whole range into equal-width intervals. Subdivide each parent interval when you need a finer level. Use consistent endpoints and keep each child interval inside one parent.

For example, a numeric range of $[0,80)$ can have parent bins of width 40 and child bins of width 20. Value 58 belongs to child $[40,60)$ and rolls up to parent $[40,80)$.

## 5. Attribute Selection and Sampling

### Attribute subset selection

**Attribute subset selection** keeps useful original variables and removes redundant or irrelevant ones. Compare candidate subsets with the same evaluation rule, such as performance on validation data.

| Search | Flow to draw |
|---|---|
| Forward | Start empty → try each possible addition → keep the best improving addition → repeat until no addition helps. |
| Backward | Start with all attributes → try each possible removal → keep the best acceptable removal → repeat until the stopping rule is met. |
| Combined | Add the best feature → check whether a previously selected feature can now be removed → repeat until the subset stops improving. |

#### Worked example: choose features by validation score

**Question.** Use forward, backward and combined selection on features A, B and C. Higher validation accuracy wins. Accept a change only if it improves the current score, and use 65% as the score for the empty set.

| Features | None | A | B | C | AB | AC | BC | ABC |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Validation accuracy | 65% | 78% | 70% | 68% | 81% | 76% | 88% | 85% |

**Solution.**

- **Forward.** Add A at 78%, add B for 81%, then add C for 85%. At each step, choose the best available single addition.
- **Backward.** Start at ABC with 85%. Dropping A gives BC at 88%. Dropping either remaining feature reduces the score.
- **Combined.** Add A, B and C in the same order as forward selection. Once C is in, recheck removals. Dropping A from ABC raises the score to 88%.

**Result.** Forward selection keeps **ABC at 85%**. Backward and combined selection keep **BC at 88%**. Forward selection misses BC because it cannot undo the initial choice of A.

### Histogram of the ages

Using the same 27 ages, draw adjacent bins of width 10. The intervals include the left endpoint and exclude the right endpoint. For example, 19 belongs in $[10,20)$, and both occurrences of 20 belong in $[20,30)$. The bar heights are **5, 9, 8, 3, 1, 0, 1**.

![Histogram of the 27 assignment ages using adjacent 10-year bins. The 60-to-under-70 bin is empty.](assets/assignment-ages-histogram.png)

*The bars touch because the intervals are adjacent. The gap at 60–70 represents a frequency of zero.*

### Sampling

Here are four possible samples of size 5 from the same 27 ages. Use record IDs so equal ages on different records stay distinguishable. The cluster example assumes that records 1–5 were collected as one group. For the stratified example, youth is under 25, middle-aged is 25–44, and senior is 45 or over.

| Method | How it selects | Example record IDs |
|---|---|---|
| Simple random without replacement | Draw from all records. Each record can appear at most once. | 1, 7, 12, 18, 27 |
| Simple random with replacement | Return each drawn record before drawing again. | 1, 7, 7, 18, 27 |
| Cluster | Randomly select a whole collection group and keep its members. | 1, 2, 3, 4, 5 |
| Stratified | Draw separately from each age stratum. | 7 from youth, 12 and 18 from middle-aged, 24 and 27 from senior |

## Sources

- [Data Preprocessing lecture](sources/02_Data_Preprocessing.pdf)
- [Assignment 26](../Assignment_26/Assignment_26.pdf)
- The age and body-fat data match Exercise 2.9 in the [bundled textbook](../References/data-mining-concepts-and-techniques-2nd-edition-impressao.pdf). The assignment cites a different exercise number.
- ChiMerge uses a subset of petal-length measurements from [Fisher’s Iris dataset, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/53/iris) (CC BY 4.0).
