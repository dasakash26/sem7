# Assignment 26 Answer Guide

This answer guide uses the labels printed in the [original assignment](../Assignment_26/Assignment_26.pdf). The [questions-only sheet](../Assignment_26/QUESTIONS.md) is numbered in syllabus order. Each row gives the answer route or a result to check. The [semester-paper index](../Past_Questions/PYQ_TOPIC_INDEX.md) links the actual exam questions, including topics that the assignment does not list separately.

## Foundations and data quality

- **1. What is mining?.** Databases support access, statistics quantifies evidence, and ML and pattern recognition supply methods. Mining combines these with a search for useful patterns at scale. [Definition](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#1-definition-and-scope)

- **2. Knowledge discovery.** Select relevant records, clean and integrate, transform, mine, evaluate, and present the useful patterns. Explain how evaluation can send you back to an earlier step. [KDD](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#2-data-mining-and-kdd-are-not-identical)

- **3. Warehouse and database.** Both manage data and answer queries. Compare an operational database's current transactions with the warehouse's integrated historical analysis, write pattern, workload, and level of detail. [Warehouse concepts](../03_Data_Warehousing/Data_Warehousing.md#1-data-warehouse-concepts)

- **4–6. Mining tasks, business use, and comparisons.** Name the input and output of each task. Use the retailer to distinguish known facts from patterns discovered by searching or learning. Compare discrimination with classification, characterization with clustering, and classification with regression. [Mining tasks](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#4-choosing-the-correct-mining-task) · [Business example](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#from-a-query-to-a-business-decision)

- **7. Valuable outliers.** A sudden surge in transactions from an account can signal fraud. Score how unusual it is compared with its normal behavior, then verify the flagged records. [Outlier detection](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#9-outlier-detection)

- **8. Mining billions of records.** Discuss disk reads and repeated scans, memory, candidate growth, and communication in parallel processing. Explain one response such as pruning, partitioning, or sampling and its tradeoff. [Scalability](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#efficiency-and-scalability)

- **9. Fit-for-use quality.** Age rounded to years can be accurate enough for a survey but poor for a neonatal study. Missing postcode matters for delivery and may be irrelevant to basket counts. Consistent currencies matter when totaling revenue. Two more dimensions are timeliness and believability. [Data quality](../02_Data_Preprocessing/Data_Preprocessing.md#3-data-quality)

## Preprocessing

- **3.2 Missing values.** Compare deletion, global defaults, class-conditional estimates, and predictive imputation. Explain bias and fit imputation values on training data when building a model. [Missing values](../02_Data_Preprocessing/Data_Preprocessing.md#missing-values)

- **3.3 Smoothing and outliers.** Form nine bins of depth 3 and replace entries by their bin mean. The last mean is 56. The boxplot flags age 70 on the original data. Alternatives include bin medians and bin boundaries. [Worked solution](../02_Data_Preprocessing/Data_Preprocessing.md#bin-means-and-boxplot-fences-for-ages)

- **3.4 Integration.** Resolve entity identity, schema and unit conflicts, duplication, and redundant attributes. [Data integration](../02_Data_Preprocessing/Data_Preprocessing.md#6-data-integration)

- **3.5–3.6 Scaling ranges and numbers.** Explain the range guarantee for fitted min–max and decimal scaling and the lack of a universal bound for centered scaling. Compute all four transformations on 200, 300, 400, 600, 1000. [Worked solution](../02_Data_Preprocessing/Data_Preprocessing.md#four-ways-to-normalize-the-same-values)

- **3.7 Scaling age 35.** Min–max gives $22/57\approx0.386$. Z-score gives $(35-809/27)/12.94\approx0.389$. Decimal scaling gives $35/100=0.35$. Prefer min–max for a fixed fitted interval and z-scores for units of standard deviation. The extreme age affects both min–max and z-scores.

- **Age and body fat, between 3.7 and 3.9.** The assignment cross-reference is incomplete. Using the matching 18 pairs in the bundled textbook, Chapter 2 exercise 2.9, population z-scores use $(\mu,\sigma)=(46.444,12.846)$ for age and $(28.783,8.994)$ for fat percentage. The first pair transforms to $(-1.825,-2.144)$. Apply the same two formulas row by row. Pearson $r\approx0.8176$ is positive. Covariance is $100.0196$ with divisor 17 or $94.4630$ with divisor 18. [Worked pairwise normalization](../02_Data_Preprocessing/Data_Preprocessing.md#worked-example-standardizing-paired-measurements)

- **3.9 Price bins.** Compare four observations per bin, three intervals of width 70, and single-linkage groups. [Worked solution](../02_Data_Preprocessing/Data_Preprocessing.md#comparing-three-bins-for-sales-prices)

- **3.10 Attribute subsets.** Draw the start, candidate changes, scoring, keep/reject decision, and stop. [Forward, backward and combined search](../02_Data_Preprocessing/Data_Preprocessing.md#feature-selection-and-hierarchy-generation)

- **3.11 Histogram and sampling.** Use left-closed bins starting at 10 with width 10. Counts through the 70s are **5, 9, 8, 3, 1, 0, 1**. For a five-record sample, with-replacement draws may repeat a record ID, and without-replacement draws cannot. Stratified sampling draws from each age stratum, for example 1 youth, 2 middle-aged and 2 seniors. Cluster sampling selects whole groups, such as a five-record clinic block. State your stratum boundaries and use IDs because equal ages can occur on different records. [Sampling](../02_Data_Preprocessing/Data_Preprocessing.md#sampling)

- **3.12 ChiMerge.** Sort unique values, compute adjacent-pair class-count statistics, merge the least dissimilar adjacent pair, and stop at the declared limit. For Iris repeat independently for the four features with a maximum of six intervals. [Method and stopping rule](../02_Data_Preprocessing/Data_Preprocessing.md#chimerge)

- **3.13 Concept hierarchies.** Propose nominal levels from distinct counts and validate parent mappings. For numeric levels, recursively split ranges into equal-width child intervals. [Algorithms](../02_Data_Preprocessing/Data_Preprocessing.md#feature-selection-and-hierarchy-generation)

## Data warehousing

- **Integration before 4.2.** Update-driven integration pays reconciliation cost at refresh and serves repeated analysis from a shared history. Query-driven integration requests data at query time, which can suit occasional, highly current queries against a few autonomous sources. [Comparison](../03_Data_Warehousing/Data_Warehousing.md#query-driven-and-update-driven-integration)

- **4.2 Schemas, ETL, and cubes.** Compare a normalized dimension in snowflake with shared dimensions across fact tables in a constellation. A starnet shows dimension navigation. Distinguish cleaning, transformation and refresh, and give an example of discovery-driven, multifeature and virtual warehouse use. [Cube terms](../03_Data_Warehousing/Data_Warehousing.md#reading-and-exploring-a-cube)

- **4.3 Doctor fees.** Declare the fact grain, draw the star, then roll up patient, select year 2010 and group fees by doctor. [Schema, OLAP and SQL](../03_Data_Warehousing/Data_Warehousing.md#worked-warehouse-design-doctor-fees)

- **4.4 University grades.** Put grade facts at student–course–semester–instructor grain. Normalize the course-to-department and student-to-major or university hierarchies in dimension tables. Select CS courses, roll up course, semester and instructor, and keep student. Sum grade totals and counts before dividing so a small subgroup is not weighted like a large one. Independent level choices give $5^4=625$ cuboids. [Worked snowflake](../03_Data_Warehousing/Data_Warehousing.md#worked-snowflake-design-university-grades)

- **4.5 Stadium charges.** Draw a sales fact with date, spectator, location and game dimensions. Select student, GM Place and 2010, then sum charges over games and remaining detail. If charge is a rate per spectator, sum count times charge. Bitmaps for student, place and year support fast AND intersection. High-cardinality columns can require many bitmaps, and frequent updates are costly. [Schema and OLAP](../03_Data_Warehousing/Data_Warehousing.md#7-olap-operations) · [Bitmap indexing](../03_Data_Warehousing/Data_Warehousing.md#indexes-partitioning-and-refresh)

- **4.6 Star versus snowflake.** Both use a central fact table and dimensions. Star simplifies joins and is often easier for frequent reports. Snowflake reduces dimension redundancy and can simplify maintaining complex hierarchies at the cost of more joins. [Schemas](../03_Data_Warehousing/Data_Warehousing.md#star-snowflake-and-fact-constellation-schemas)

## Algorithms and applications

- **CO4 KNN.** Choose a distance, calculate and rank neighbors, declare ties and vote. Explain how scaling and the choice of K affect the result. [Worked KNN](../05_Classification_and_Prediction/Classification_and_Prediction.md#worked-knn-example)

- **CO4 Decision trees.** Calculate parent impurity and weighted child impurities. Repeat on impure branches and trace the test row. Explain overfitting and pruning. [Worked tree](../05_Classification_and_Prediction/Classification_and_Prediction.md#5-complete-decision-tree-example-object-table)

- **CO4 Naive Bayes and belief networks.** Obtain priors and conditional likelihoods from class counts. Compare scores. For a network, read the conditional table for each node's parents and sum unobserved states. Discuss the independence assumption and its parameter savings. [Worked Naive Bayes](../05_Classification_and_Prediction/Classification_and_Prediction.md#complete-categorical-example) · [Belief networks](../05_Classification_and_Prediction/Classification_and_Prediction.md#bayesian-belief-networks)

- **CO5 K-means and variants.** Show each assignment and update. Compare bisecting k-means and k-modes where relevant. Explain the effects of seeds, scale, outliers and cluster shape. [Dry run](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#complete-k-means-dry-run) · [Variants](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#bisecting-k-means-and-k-modes)

- **CO5 Hierarchical clustering.** Declare linkage, report the merge pair and height at each step, then show the cut. Compare agglomeration and divisive clustering. [Worked hierarchy](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#complete-agglomerative-example)

- **CO5 Density clustering.** Explain core, border, and noise labels with a neighborhood trace. Explain how DBSCAN handles non-globular shapes and why different cluster densities can be difficult. [DBSCAN dry run](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#complete-dbscan-dry-run)

- **CO6 Text process.** Explain preprocessing, feature generation, feature selection, mining, and evaluation. [Pipeline](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#2-text-mining)

- **CO6 Attribute generation.** Build a vocabulary, encode a document and explain when TF-IDF changes the weights. Distinguish generating columns from selecting them. [Representation](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#attribute-generation-and-selection)

- **CO6 Stream mining.** Define bounded state and show what arrives, expires, and changes in a sliding summary. Explain drift. [Worked window](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#6-stream-mining)

- **CO6 Sequence mining.** Count each containing sequence once, preserve event order, and show how an infrequent subsequence prunes candidates. [Worked sequence](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#5-sequential-patterns-and-association-rules)

## Where the papers overlap

- **Both years:** Warehouse architecture and OLAP, data preparation, decision trees, and clustering. The papers ask you to show intermediate steps.
- **2026:** Bin-mean smoothing and outliers are close to Assignment 3.3. ETL, the decision tree, density-based clustering and bag of words also overlap.
- **2025:** KDD, mining functionalities, missing values, schema comparisons, KNN, text and sequential patterns all overlap.
- **Association rules:** The assignment has no standalone association-mining block. Both papers allocate a section to it, including FP-growth in 2025 and Apriori in 2026. [Past-question index](../Past_Questions/PYQ_TOPIC_INDEX.md)


## Variations for a second attempt

| Based on | Change to try | Check |
|---|---|---|
| Assignment 3.3 | Use bin medians and compare the last bin with bin-mean smoothing. | The last bin becomes three copies of 52, instead of three copies of 56. |
| Assignment 4.4 | Replace the department filter with a semester filter. Give one output per course. | Keep course detail, constrain semester, and aggregate over students and instructors. Recompute each average from sum and count. |
| Assignment CO5 | Repeat the ten-point DBSCAN example with MinPts set to 5 and all distances unchanged. | No point has five neighbors, so every point is noise under the same self-counting convention. |
