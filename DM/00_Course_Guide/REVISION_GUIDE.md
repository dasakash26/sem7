# Revision Guide

Cover all seven chapters. For each topic, recall the definition, explain the mechanism, reproduce a worked example, and solve a changed question without notes. Use the [syllabus map](SYLLABUS_MAP.md) to check breadth and the [past-question index](PYQ_TOPIC_INDEX.md) to select practice.

## Reading and practice sequence

| Chapter | Theory to recall | Practice to complete |
|---|---|---|
| [1. Foundations](../01_Data_Mining_Foundations/Data_Mining_Foundations.md) | KDD stages, mining tasks, characterization/discrimination, issues and evolution | Map an application to its task and explain the complete mining pipeline |
| [2. Preprocessing](../02_Data_Preprocessing/Data_Preprocessing.md) | Attribute types, data quality, cleaning, integration, transformation, reduction and discretization | Statistics, scaling, binning, entropy splits and boxplot/outlier calculations |
| [3. Warehousing](../03_Data_Warehousing/Data_Warehousing.md) | Architecture, ETL, metadata, schemas, cubes, measures, OLAP and implementation | Draw architecture and schemas; trace OLAP operations and explain cube computation |
| [4. Association mining](../04_Association_Rule_Mining/Association_Rule_Mining.md) | Apriori, FP-growth, vertical methods, closed/maximal patterns, rule extensions and constraints | Support/confidence/lift, candidate pruning, FP-tree construction and rule generation |
| [5. Classification](../05_Classification_and_Prediction/Classification_and_Prediction.md) | Trees, KNN, Bayes, rules, neural learning, regression, ensembles and evaluation | Split criteria, complete tree construction, KNN votes, Bayes scores, confusion metrics and ROC/AUC |
| [6. Clustering and outliers](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md) | Distances, partitioning, hierarchical, density/grid methods and outlier detection | K-means iterations/SSE, PAM swaps, hierarchy merges, DBSCAN neighborhoods and outlier scores |
| [7. Applications](../07_Application_Oriented_Mining/Application_Oriented_Mining.md) | Text, biological and time-series mining; sequential patterns | Explain the data representation, suitable method, output and difficulty for each application |

## Ten-hour revision pass

Use this after reading the chapters; give unfamiliar topics a separate learning session. Breaks are included. The allocation is a revision aid, not a prediction of question weights.

| Elapsed time | Focus |
|---|---|
| 00:00–00:35 | Foundations and mining tasks |
| 00:35–01:40 | Preprocessing theory and numericals |
| 01:40–01:50 | Break |
| 01:50–02:55 | Warehouse diagrams, comparisons and OLAP |
| 02:55–04:10 | Association algorithms and rule calculations |
| 04:10–04:20 | Break |
| 04:20–05:50 | Classification algorithms, tree/KNN/Bayes calculations and metrics |
| 05:50–06:10 | Meal |
| 06:10–07:40 | Clustering, PAM, density methods and outliers |
| 07:40–07:50 | Break |
| 07:50–08:25 | Applications and sequential patterns |
| 08:25–10:00 | Mixed closed-book questions, checking and corrections |

## Videos and worked practice

Watch only where needed. Videos introduce topics; the notes supply remaining slide details.

### Warehouse Theory — [Chapter 3](../03_Data_Warehousing/Data_Warehousing.md)

| English video                                                                      | Complete from notes                                                                           |
| ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| [Warehouse overview — IBM Technology](https://www.youtube.com/watch?v=k4tK2ttdSDg) | §§1–4: characteristics, OLTP/OLAP, three tiers, managers, ETL, marts, metadata                |
| [Star vs snowflake — codebasics](https://www.youtube.com/watch?v=hQvCOBv_-LE)      | §§5–6: also constellation, facts/dimensions, grain, hierarchies, cubes and measure categories |
| [OLAP operations — SmartSlides](https://www.youtube.com/watch?v=GmQmuphvKus)       | §§7–8, 10: operations, ROLAP/MOLAP/HOLAP, tool requirements, benefits and difficulties        |

Prepare each theory answer as **definition → labeled diagram/comparison → explanation → example**. Draw three-tier architecture and all three schemas from memory. Include §9 on implementation and cube computation.

### Classification — [Chapter 5](../05_Classification_and_Prediction/Classification_and_Prediction.md)

| English video — StatQuest | Complete from notes |
|---|---|
| [Entropy](https://www.youtube.com/watch?v=YtebGVx-Fxw), if rusty; [Decision trees](https://www.youtube.com/watch?v=_L39rN6gz7Y) | §§1, 3–7: Hunt, all split criteria, both worked trees, stopping |
| [KNN](https://www.youtube.com/watch?v=HVXime0nQeI) | §2: distances, K choice, scaling, voting and ties |
| [Confusion matrix](https://www.youtube.com/watch?v=Kdsp6soqA7o) | §§13–14: accuracy, precision, recall, specificity, FPR, F1, weighted accuracy and evaluation methods |
| [ROC/AUC](https://www.youtube.com/watch?v=4jRBRDbJemM) | §15: threshold counts, tied scores, curve and area |

**Tree video uses Gini:** also calculate entropy, information gain, gain ratio and majority error. **F1/accuracy come from a confusion matrix; ROC plots TPR against FPR across thresholds.**

Keep §§8–12 in the review: Bayes, rules/associative classification, backpropagation, regression, ensembles, multiclass and semi-supervised learning. Prioritize the detailed methods actually taught; do not silently exclude them because the videos omit them.

### Clustering and Outliers — [Chapter 6](../06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md)

| English video | Complete from notes |
|---|---|
| [K-means — StatQuest](https://www.youtube.com/watch?v=4b5d3muPQmA) | §§1–4: types, distances, assignments, updates, SSE, initialization, limitations and variants |

Practise:

- Small dry run, then the **books numerical**, showing every assignment and center update until stable.
- Repeat a small dataset with different initial centers; compare the result and SSE.
- Change/add a point and recompute assignments and means; follow the specified distance and update rule.
- Read **bisecting k-means and k-modes**. Compare both variants and practise changed numerical conditions.
- For comparisons: cluster types, distances, k-means limitations, and basic hierarchical/density-method comparisons (§§1–3, 6–7, 10). Work through hierarchical clustering and DBSCAN examples as well, showing merge distances, neighborhoods, core points and noise decisions.

Complete PAM medoid-swap practice and the ice-cream numerical; compare its objective and update rule with k-means. The books question uses a declared Manhattan-assignment/mean-update convention; standard k-means uses squared Euclidean error.

## Mixed practice and readiness

Select questions across every chapter. Include a warehouse diagram, a preprocessing calculation, an association-mining trace, a classification problem, a clustering/outlier problem and an application explanation. Rotate methods on the next attempt rather than repeating only familiar examples.

For numerical answers, state conventions and parameters, show intermediate steps, and interpret the result. For theory, use **definition → labeled diagram or comparison → mechanism → example → limitation**.

Before finishing, check that you can distinguish support from confidence, classification from clustering, means from medoids, noise from outliers, and OLTP from OLAP. Record the first incorrect step in each failed question and redo it with changed inputs.
