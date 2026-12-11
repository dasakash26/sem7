# Assignment 26 Study Plan

Read one row at a time, then try the questions beside it. Give **Assignment 26 and both class tests equal priority**. The links open the relevant notes and the matching group in the question sheet.

## 1. Data Warehousing

| Read this concept | Then try |
|---|---|
| [Warehouses and operational databases](../03_Data_Warehousing/Data_Warehousing.md#1-data-warehouse-concepts) · [OLTP versus OLAP](../03_Data_Warehousing/Data_Warehousing.md#oltp-and-olap-compared) | [Q1](QUESTIONS.md#1-data-warehousing) |
| [OLAP concurrency and recovery](../03_Data_Warehousing/Data_Warehousing.md#concurrency-and-recovery-in-olap) | [CT2 Q1(b)](QUESTIONS.md#ct2-q1--warehousing) |
| [Query-driven versus update-driven integration](../03_Data_Warehousing/Data_Warehousing.md#query-driven-and-update-driven-integration) | [Q2](QUESTIONS.md#1-data-warehousing) |
| [ETL: cleaning and transformation](../03_Data_Warehousing/Data_Warehousing.md#extraction-transformation-and-loading) · [Warehouse refresh](../03_Data_Warehousing/Data_Warehousing.md#indexes-partitioning-and-refresh) | [Q3(b)](QUESTIONS.md#1-data-warehousing) |
| [Facts, dimensions and grain](../03_Data_Warehousing/Data_Warehousing.md#5-multidimensional-data-models) · [Star, snowflake and fact constellation](../03_Data_Warehousing/Data_Warehousing.md#star-snowflake-and-fact-constellation-schemas) | [Q3(a)](QUESTIONS.md#1-data-warehousing), [Q4(a)](QUESTIONS.md#1-data-warehousing), [Q4(b)](QUESTIONS.md#1-data-warehousing), [Q5(a)](QUESTIONS.md#1-data-warehousing), [Q6(a)](QUESTIONS.md#1-data-warehousing), [Q7](QUESTIONS.md#1-data-warehousing), [CT2 Q1(a)](QUESTIONS.md#ct2-q1--warehousing) |
| [Starnet, discovery-driven cubes, multifeature cubes and virtual warehouses](../03_Data_Warehousing/Data_Warehousing.md#reading-and-exploring-a-cube) | [Q3(a)](QUESTIONS.md#1-data-warehousing), [Q3(c)](QUESTIONS.md#1-data-warehousing) |
| [Cubes and cuboids](../03_Data_Warehousing/Data_Warehousing.md#6-data-cubes-and-cuboids) · [Aggregating counts, sums and averages](../03_Data_Warehousing/Data_Warehousing.md#categories-of-cube-measures) · [Roll-up, slice and dice](../03_Data_Warehousing/Data_Warehousing.md#7-olap-operations) | [Q4(c)](QUESTIONS.md#1-data-warehousing), [Q5(b)](QUESTIONS.md#1-data-warehousing), [Q5(c)](QUESTIONS.md#1-data-warehousing), [Q6(b)](QUESTIONS.md#1-data-warehousing) |
| [Doctor-fee SQL: filter, group and sum](../03_Data_Warehousing/Data_Warehousing.md#worked-warehouse-design-doctor-fees) | [Q4(d)](QUESTIONS.md#1-data-warehousing) |
| [Bitmap indexing](../03_Data_Warehousing/Data_Warehousing.md#indexes-partitioning-and-refresh) | [Q6(c)](QUESTIONS.md#1-data-warehousing) |
| [Worked three-dimensional data cube](../03_Data_Warehousing/Data_Warehousing.md#a-three-dimensional-sales-cube) | [CT2 Q1(a)](QUESTIONS.md#ct2-q1--warehousing) |

## 2. Foundations and Preprocessing

### Mining fundamentals

| Read this concept | Then try |
|---|---|
| [Data mining and its purpose](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#1-what-data-mining-does) · [Links to databases, statistics and ML](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#how-other-fields-contribute) | [Q8](QUESTIONS.md#mining-fundamentals) |
| [Data-rich systems](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#4-from-a-query-to-a-business-decision) · [Data mining versus ML](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#how-other-fields-contribute) | [CT1 Q1(a)](QUESTIONS.md#ct1-q1--foundations-and-boxplots), [CT1 Q1(b)](QUESTIONS.md#ct1-q1--foundations-and-boxplots) |
| [Knowledge discovery and its stages](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#2-knowledge-discovery-in-databases) | [Q9](QUESTIONS.md#mining-fundamentals) |
| [Mining tasks and when to use them](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#3-mining-tasks-and-how-they-differ) | [Q10](QUESTIONS.md#mining-fundamentals), [Q11](QUESTIONS.md#mining-fundamentals) |
| [Characterization and discrimination](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#3-mining-tasks-and-how-they-differ) · [Task comparisons](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#compare-the-three-pairs) | [Q10](QUESTIONS.md#mining-fundamentals), [Q12](QUESTIONS.md#mining-fundamentals) |
| [Business example: querying, statistics and mining](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#4-from-a-query-to-a-business-decision) | [Q11](QUESTIONS.md#mining-fundamentals) |
| [Mining at scale: disk scans, memory and search cost](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#5-mining-at-scale) | [Q13](QUESTIONS.md#mining-fundamentals) |

### Preprocessing

| Read this concept | Then try |
|---|---|
| [Binning and smoothing](../02_Data_Preprocessing/Data_Preprocessing.md#noise-and-smoothing) · [Worked age example](../02_Data_Preprocessing/Data_Preprocessing.md#bin-means-and-boxplot-fences-for-ages) | [Q16(a)](QUESTIONS.md#data-quality-and-cleaning), [Q16(c)](QUESTIONS.md#data-quality-and-cleaning) |
| [Worked cricket-score smoothing](../02_Data_Preprocessing/Data_Preprocessing.md#ct1-q2d-smoothing-cricket-scores-by-bin-means) | [CT1 Q2(d)](QUESTIONS.md#ct1-q2--preprocessing) |
| [Quartiles, IQR and outliers](../02_Data_Preprocessing/Data_Preprocessing.md#quartiles-and-boxplot-outliers) | [Q16(b)](QUESTIONS.md#data-quality-and-cleaning) |
| [Worked boxplot of class marks](../Past_Questions/Preprocessing_Worked_Questions.md#boxplot-of-ten-class-test-marks) | [CT1 Q1(c)](QUESTIONS.md#ct1-q1--foundations-and-boxplots) |
| [Min–max, z-score, mean absolute deviation and decimal scaling](../02_Data_Preprocessing/Data_Preprocessing.md#four-ways-to-normalize-the-same-values) · [Standard deviation](../02_Data_Preprocessing/Data_Preprocessing.md#variance-and-standard-deviation) | [Q18](QUESTIONS.md#scaling-and-correlation), [Q19](QUESTIONS.md#scaling-and-correlation), [Q20](QUESTIONS.md#scaling-and-correlation), [Q21(a)](QUESTIONS.md#scaling-and-correlation) |
| [Pearson correlation and covariance](../02_Data_Preprocessing/Data_Preprocessing.md#correlation-and-covariance) · [Worked paired-data exercise](../02_Data_Preprocessing/Data_Preprocessing.md#worked-example-standardizing-paired-measurements) | [Q21(b)](QUESTIONS.md#scaling-and-correlation) |
| [Equal-frequency bins](../02_Data_Preprocessing/Data_Preprocessing.md#4-discretization-and-concept-hierarchies) | [Q22(a)](QUESTIONS.md#discretization-and-data-reduction) |
| [Equal-width bins and histogram intervals](../02_Data_Preprocessing/Data_Preprocessing.md#4-discretization-and-concept-hierarchies) | [Q22(b)](QUESTIONS.md#discretization-and-data-reduction), [Q24(a)](QUESTIONS.md#discretization-and-data-reduction) |
| [Binning by clustering: worked price example](../02_Data_Preprocessing/Data_Preprocessing.md#comparing-three-bins-for-sales-prices) | [Q22(c)](QUESTIONS.md#discretization-and-data-reduction) |
| [Data quality and fitness for use](../02_Data_Preprocessing/Data_Preprocessing.md#is-the-data-fit-for-the-task) | [Q14](QUESTIONS.md#data-quality-and-cleaning) |
| [Missing values and imputation](../02_Data_Preprocessing/Data_Preprocessing.md#missing-values) | [Q15](QUESTIONS.md#data-quality-and-cleaning) |
| [Schema matching, entity matching and redundancy](../02_Data_Preprocessing/Data_Preprocessing.md#2-data-integration) | [Q17](QUESTIONS.md#data-quality-and-cleaning), [CT1 Q2(c)](QUESTIONS.md#ct1-q2--preprocessing) |
| [Forward, backward and combined feature selection](../02_Data_Preprocessing/Data_Preprocessing.md#attribute-subset-selection) | [Q23](QUESTIONS.md#discretization-and-data-reduction) |
| [Dimensionality reduction](../Past_Questions/Preprocessing_Worked_Questions.md#dimensionality-reduction) | [CT1 Q2(a)](QUESTIONS.md#ct1-q2--preprocessing) |
| [Purpose of discretization](../02_Data_Preprocessing/Data_Preprocessing.md#4-discretization-and-concept-hierarchies) | [CT1 Q2(b)](QUESTIONS.md#ct1-q2--preprocessing) |
| [Drawing and reading a histogram](../02_Data_Preprocessing/Data_Preprocessing.md#histogram-of-the-ages) | [Q24(a)](QUESTIONS.md#discretization-and-data-reduction) |
| [Sampling with and without replacement, cluster sampling and stratified sampling](../02_Data_Preprocessing/Data_Preprocessing.md#sampling) | [Q24(b)](QUESTIONS.md#discretization-and-data-reduction) |
| [ChiMerge: chi-square tables, interval merges and stopping rule](../02_Data_Preprocessing/Data_Preprocessing.md#chimerge) | [Q25](QUESTIONS.md#discretization-and-data-reduction) |
| [Concept hierarchies](../02_Data_Preprocessing/Data_Preprocessing.md#concept-hierarchies) · [Nominal and numeric hierarchy procedures](../02_Data_Preprocessing/Data_Preprocessing.md#concept-hierarchies) | [Q26](QUESTIONS.md#discretization-and-data-reduction) |

The PDF references Exercise 2.4 for Q21 and does not include the data table. The linked worked example uses the matching age and body-fat exercise from the bundled textbook, where it is numbered 2.9.

## 3. Association Mining

| Read this concept | Then try |
|---|---|
| [Association analysis and market baskets](../04_Association_Rule_Mining/Association_Rule_Mining.md#1-market-basket-model) · [Correlation in mining](../04_Association_Rule_Mining/Association_Rule_Mining.md#14-limitation-of-confidence) | [Q27](QUESTIONS.md#3-association-mining) |
| [Worked support and confidence](../04_Association_Rule_Mining/Association_Rule_Mining.md#support-and-confidence-for-milk-and-bread) | [CT1 Q3(a)](QUESTIONS.md#ct1-q3--association-mining) |
| [Worked FP-growth trace](../04_Association_Rule_Mining/Association_Rule_Mining.md#fp-growth-on-five-symptom-transactions) | [CT1 Q3(b)](QUESTIONS.md#ct1-q3--association-mining) |

## 4. Classification and Prediction

| Read this concept | Then try |
|---|---|
| [KNN: distance, voting and choice of K](../05_Classification_and_Prediction/Classification_and_Prediction.md#2-distance-based-classification-and-knn) · [Worked KNN](../05_Classification_and_Prediction/Classification_and_Prediction.md#worked-knn-example) | [Q28](QUESTIONS.md#4-classification-and-prediction), [CT2 Q3](QUESTIONS.md#ct2-q3--k-nearest-neighbors) |
| [KNN when neighbors tie](../05_Classification_and_Prediction/Classification_and_Prediction.md#knn-when-several-points-tie) | [CT2 Q3](QUESTIONS.md#ct2-q3--k-nearest-neighbors) |
| [Recursive tree splits](../05_Classification_and_Prediction/Classification_and_Prediction.md#3-decision-trees-and-recursive-partitioning) · [Impurity and split selection](../05_Classification_and_Prediction/Classification_and_Prediction.md#4-impurity-and-split-selection) · [Trace the class example](../05_Classification_and_Prediction/Classification_and_Prediction.md#tracing-the-refund-example) | [Q29](QUESTIONS.md#4-classification-and-prediction) |
| [Bayes: priors, likelihoods and posteriors](../05_Classification_and_Prediction/Classification_and_Prediction.md#8-bayesian-classification) · [Naive Bayes assumptions](../05_Classification_and_Prediction/Classification_and_Prediction.md#naive-bayes-algorithm-and-assumption) · [Worked Naive Bayes](../05_Classification_and_Prediction/Classification_and_Prediction.md#complete-categorical-example) | [Q30](QUESTIONS.md#4-classification-and-prediction) |
| [Belief networks: conditional tables and inference](../05_Classification_and_Prediction/Classification_and_Prediction.md#bayesian-belief-networks) | [Q31](QUESTIONS.md#4-classification-and-prediction) |
| [Confusion-matrix metrics](../05_Classification_and_Prediction/Classification_and_Prediction.md#accuracy-precision-recall-and-f1) | [CT2 Q2](QUESTIONS.md#ct2-q2--classification-metrics) |

## 5. Clustering and Outliers

| Read this concept                                                                                                                                                                                                                                                                                                                                                                                                  | Then try                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------- |
| [K-means: assignment, updates and tradeoffs](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#3-k-means-clustering) · [Worked iterations](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#complete-k-means-dry-run) · [K-means variants](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#bisecting-k-means-and-k-modes)                  | [Q32](QUESTIONS.md#5-clustering-and-outliers) |
| [Hierarchical clustering](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#6-hierarchical-clustering) · [Linkage rules](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#linkage-definitions) · [Worked merges and dendrogram](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#complete-agglomerative-example)                            | [Q33](QUESTIONS.md#5-clustering-and-outliers) |
| [DBSCAN: dense neighborhoods](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#7-density-based-clustering-and-dbscan) · [Worked core, border and noise labels](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#complete-dbscan-dry-run) · [Parameter tradeoffs](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#choosing-eps-and-minpts) | [Q34](QUESTIONS.md#5-clustering-and-outliers) |
| [Outlier detection and applications](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#9-outlier-detection)                                                                                                                                                                                                                                                                                 | [Q35](QUESTIONS.md#5-clustering-and-outliers) |
| [K-medoids: assign, calculate cost and update](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#k-medoids-on-six-points) | [CT2 Q4](QUESTIONS.md#ct2-q4--k-medoids) |

## 6. Application-Oriented Mining

| Read this concept | Then try |
|---|---|
| [Text-mining process](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#2-text-mining) · [Cleaning and tokenization](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#preparing-documents) · [Mining and evaluation](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#applying-the-earlier-algorithms) | [Q36](QUESTIONS.md#6-application-oriented-mining) |
| [Generating and selecting attributes](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#attribute-generation-and-selection) · [Bag of words](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#bag-of-words-representation) · [TF-IDF weighting](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#tf-idf-and-cosine-similarity) | [Q37](QUESTIONS.md#6-application-oriented-mining) |
| [Stream mining: streaming constraints and windows](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#6-stream-mining) | [Q38](QUESTIONS.md#6-application-oriented-mining) |
| [Sequence mining: ordered patterns and support](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#5-sequential-patterns-and-association-rules) | [Q39](QUESTIONS.md#6-application-oriented-mining) |
