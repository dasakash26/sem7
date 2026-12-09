# Assignment 26 Study Plan

Start with **Q16**, the bin-mean smoothing and boxplot question. Use the [questions sheet](QUESTIONS.md) as you go. Read the linked method, close the notes, and solve the question before checking the [answer guide](../References/ASSIGNMENT_26_ANSWER_GUIDE.md).

This plan takes **8 hours of study**, excluding breaks. If you have **4 hours**, halve each block and do one representative problem per topic. Keep time for association mining and closed-book practice.

## 1. Foundations and preprocessing · 90 min

Solve Q16 first, then do Q19–Q20 on scaling and Q22 on discretization. Review KDD, missing values, sampling, and how ChiMerge chooses a pair of intervals to merge.

### Preprocessing problems and methods

- **Q14–Q15, Q17** · [Objects and attribute types](../02_Data_Preprocessing/Data_Preprocessing.md#1-begin-with-the-data-model) → [Data quality](../02_Data_Preprocessing/Data_Preprocessing.md#3-data-quality) → [Missing values](../02_Data_Preprocessing/Data_Preprocessing.md#missing-values) → [Schema and record integration](../02_Data_Preprocessing/Data_Preprocessing.md#6-data-integration)
- **Q16** · [Mean and median](../02_Data_Preprocessing/Data_Preprocessing.md#central-tendency) → [Noise and smoothing](../02_Data_Preprocessing/Data_Preprocessing.md#noise-and-smoothing) → [Quartiles and boxplot fences](../02_Data_Preprocessing/Data_Preprocessing.md#quartiles-and-boxplot-outliers) → [Worked age example](../02_Data_Preprocessing/Data_Preprocessing.md#bin-means-and-boxplot-fences-for-ages)
- **Q18–Q20** · [Standard deviation](../02_Data_Preprocessing/Data_Preprocessing.md#variance-and-standard-deviation) → [Min–max](../02_Data_Preprocessing/Data_Preprocessing.md#min-max-normalization) → [Z-score](../02_Data_Preprocessing/Data_Preprocessing.md#z-score-normalization) → [Decimal scaling](../02_Data_Preprocessing/Data_Preprocessing.md#decimal-scaling) → [All four methods, including mean absolute deviation](../02_Data_Preprocessing/Data_Preprocessing.md#four-ways-to-normalize-the-same-values)
- **Q21** · [Covariance and Pearson correlation](../02_Data_Preprocessing/Data_Preprocessing.md#correlation-and-covariance) → [Worked paired-data exercise](../02_Data_Preprocessing/Data_Preprocessing.md#worked-example-standardizing-paired-measurements)
- **Q22, Q24** · [Histograms](../02_Data_Preprocessing/Data_Preprocessing.md#choosing-a-plot) → [Equal width](../02_Data_Preprocessing/Data_Preprocessing.md#equal-width-binning) → [Equal frequency](../02_Data_Preprocessing/Data_Preprocessing.md#equal-frequency-binning) → [Clustering as grouping by distance](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#6-hierarchical-clustering) → [Worked price bins](../02_Data_Preprocessing/Data_Preprocessing.md#comparing-three-bins-for-sales-prices) → [Sampling methods](../02_Data_Preprocessing/Data_Preprocessing.md#sampling)
- **Q23, Q25–Q26** · [Attribute subset selection](../02_Data_Preprocessing/Data_Preprocessing.md#reduce-the-number-of-attributes) → [Nominal and numeric hierarchies](../02_Data_Preprocessing/Data_Preprocessing.md#concept-hierarchies) → [Procedures for selection and hierarchy generation](../02_Data_Preprocessing/Data_Preprocessing.md#feature-selection-and-hierarchy-generation) → [Chi-square tables, interval merges and stopping rule](../02_Data_Preprocessing/Data_Preprocessing.md#chimerge)

### Mining fundamentals

- **Q8–Q9** · [Data mining and its purpose](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#1-definition-and-scope) → [Knowledge discovery steps](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#2-data-mining-and-kdd-are-not-identical) → [How databases, ML and statistics support mining](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#10-data-mining-machine-learning-and-statistics)
- **Q10–Q12, Q35** · [Mining tasks](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#4-choosing-the-correct-mining-task) → [Characterization and discrimination](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#5-descriptive-and-predictive-mining) → [Compare the three task pairs](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#three-pairs-that-sound-similar) → [Business example](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#from-a-query-to-a-business-decision) → [Uses of outlier detection](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#9-outlier-detection)
- **Q13** · [Disk scans, memory, search cost and scalability](../01_Data_Mining_Foundations/Data_Mining_Foundations.md#efficiency-and-scalability)

## 2. Warehousing · 75 min

Work Q4–Q6. Draw the schemas, write the OLAP steps, and do the doctor-fee SQL. Draw the three-tier architecture from memory. [Three-tier architecture](../03_Data_Warehousing/Data_Warehousing.md#3-three-tier-warehouse-architecture)

- **Q1–Q3** · [Warehouse purpose](../03_Data_Warehousing/Data_Warehousing.md#1-data-warehouse-concepts) → [Operational and analytical workloads](../03_Data_Warehousing/Data_Warehousing.md#oltp-and-olap-compared) → [Integration approaches](../03_Data_Warehousing/Data_Warehousing.md#query-driven-and-update-driven-integration) → [ETL and refresh](../03_Data_Warehousing/Data_Warehousing.md#extraction-transformation-and-loading)
- **Q3–Q7** · [Facts, dimensions and grain](../03_Data_Warehousing/Data_Warehousing.md#5-multidimensional-data-models) → [Star, snowflake and fact constellation](../03_Data_Warehousing/Data_Warehousing.md#star-snowflake-and-fact-constellation-schemas) → [Cubes and cuboids](../03_Data_Warehousing/Data_Warehousing.md#6-data-cubes-and-cuboids) → [Sum, count and averages](../03_Data_Warehousing/Data_Warehousing.md#categories-of-cube-measures) → [Roll-up, slice and dice](../03_Data_Warehousing/Data_Warehousing.md#7-olap-operations) → [Starnet, discovery-driven and multifeature cubes, virtual warehouses](../03_Data_Warehousing/Data_Warehousing.md#reading-and-exploring-a-cube)
- **Q4–Q6** · [Doctor fees, including SQL](../03_Data_Warehousing/Data_Warehousing.md#worked-warehouse-design-doctor-fees) → [University grades and cuboid count](../03_Data_Warehousing/Data_Warehousing.md#worked-snowflake-design-university-grades) → [Bitmap indexes](../03_Data_Warehousing/Data_Warehousing.md#indexes-partitioning-and-refresh)

## 3. Association mining · 85 min

Do the 2026 Apriori and 2025 FP-growth calculations by hand. Both past papers gave association mining a 20-mark section. [Past-question index](../Past_Questions/PYQ_TOPIC_INDEX.md)

- **Q27 · Association and correlation** · [Market-basket model](../04_Association_Rule_Mining/Association_Rule_Mining.md#1-market-basket-model) → [Correlation and interestingness](../04_Association_Rule_Mining/Association_Rule_Mining.md#16-correlation-cosine-and-interestingness-properties)
- [Worked 2026 Apriori question](../04_Association_Rule_Mining/Association_Rule_Mining.md#18-worked-2026-apriori-question)
- [Worked 2025 FP-growth question](../04_Association_Rule_Mining/Association_Rule_Mining.md#17-worked-2025-fp-growth-question)

## 4. Classification · 85 min

Build a full decision tree by hand. Use your ML revision to move faster through KNN and Naive Bayes. Check belief networks and work one confusion-matrix example. [Confusion-matrix numerical](../05_Classification_and_Prediction/Classification_and_Prediction.md#worked-evaluation-example)

- **Q28 · KNN** · [Training records and target class](../05_Classification_and_Prediction/Classification_and_Prediction.md#1-the-classification-problem) → [Distance and scaling](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#2-distance-similarity-and-data-types) → [KNN mechanism](../05_Classification_and_Prediction/Classification_and_Prediction.md#2-distance-based-classification-and-knn) → [KNN numerical](../05_Classification_and_Prediction/Classification_and_Prediction.md#worked-knn-example) → [Choice of K and tradeoffs](../05_Classification_and_Prediction/Classification_and_Prediction.md#choosing-k-and-understanding-the-tradeoffs)
- **Q29 · Decision trees** · [Recursive splitting](../05_Classification_and_Prediction/Classification_and_Prediction.md#3-decision-trees-and-recursive-partitioning) → [Impurity and split criteria](../05_Classification_and_Prediction/Classification_and_Prediction.md#4-impurity-and-split-selection) → [Worked decision tree](../05_Classification_and_Prediction/Classification_and_Prediction.md#5-complete-decision-tree-example-object-table) → [Stopping and overfitting](../05_Classification_and_Prediction/Classification_and_Prediction.md#7-stopping-interpretation-and-limitations)
- **Q30–Q31 · Bayes** · [Prior, likelihood and posterior](../05_Classification_and_Prediction/Classification_and_Prediction.md#8-bayesian-classification) → [Naive Bayes assumptions](../05_Classification_and_Prediction/Classification_and_Prediction.md#naive-bayes-algorithm-and-assumption) → [Naive Bayes numerical](../05_Classification_and_Prediction/Classification_and_Prediction.md#complete-categorical-example) → [Conditional tables and network inference](../05_Classification_and_Prediction/Classification_and_Prediction.md#bayesian-belief-networks)

## 5. Clustering and outliers · 65 min

Do a k-means trace, an agglomerative merge, and a DBSCAN neighborhood check. Review how a PAM swap is evaluated. [PAM worked example](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#small-complete-pam-example)

- **Q32 · K-means and variants** · [Cluster types](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#1-clusters-and-types-of-clustering) → [Distances](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#2-distance-similarity-and-data-types) → [K-means objective and updates](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#3-k-means-clustering) → [Worked iterations](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#complete-k-means-dry-run) → [Advantages and limitations](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#initialization-k-and-limitations) → [K-means variants](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#bisecting-k-means-and-k-modes)
- **Q33 · Hierarchical** · [Hierarchical clustering](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#6-hierarchical-clustering) → [Linkage rules](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#linkage-definitions) → [Worked merges and dendrogram](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#complete-agglomerative-example) → [Divisive clustering](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#divisive-clustering-with-a-minimum-spanning-tree)
- **Q34 · Density-based** · [Density and neighborhoods](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#7-density-based-clustering-and-dbscan) → [DBSCAN procedure](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#dbscan-algorithm) → [Worked core, border and noise labels](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#complete-dbscan-dry-run) → [Parameter tradeoffs](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#choosing-eps-and-minpts)

## 6. Applications · 30 min

Write short answers on the text-mining pipeline, bag of words, stream mining, and sequential patterns.

- **Q36–Q37 · Text pipeline and feature generation** · [Text-mining pipeline](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#2-text-mining) → [Cleaning and tokenization](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#preparing-documents) → [Generating and selecting features](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#attribute-generation-and-selection) → [Bag of words](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#bag-of-words-representation) → [Weighting and similarity](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#tf-idf-and-cosine-similarity) → [Mining and evaluation](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#applying-the-earlier-algorithms)
- **Q38 · Stream mining** · [Streaming constraints, windows and drift](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#6-stream-mining)
- **Q39 · Sequence data mining** · [Ordered support, candidate generation and pruning](../07_Application_Oriented_Mining/Application_Oriented_Mining.md#5-sequential-patterns-and-association-rules)

## 7. Closed-book practice · 50 min

Choose a mixed set from the [past-question index](../Past_Questions/PYQ_TOPIC_INDEX.md). Spend 40 minutes answering and 10 minutes checking the first wrong step in each answer.
