# Assignment 26 Questions

## 1. Data Warehousing

- **Q1.** How is a data warehouse different from a database? How are they similar? [3]

- **Q2.** State why, for the integration of multiple heterogeneous information sources, many companies in industry prefer the update-driven approach (which constructs and uses data warehouses), rather than the query-driven approach (which applies wrappers and integrators). Describe situations where the query-driven approach is preferable to the update-driven approach. [—]

- **Q3.** Briefly compare the following concepts. You may use an example to explain your point(s).
  - (a) Snowflake schema, fact constellation, starnet query model
  - (b) Data cleaning, data transformation, refresh
  - (c) Discovery-driven cube, multifeature cube, virtual warehouse

  [4.2]

- **Q4.** Suppose that a data warehouse consists of the three dimensions time, doctor, and patient, and the two measures count and charge, where charge is the fee that a doctor charges a patient for a visit.
  - (a) Enumerate three classes of schemas that are popularly used for modeling data warehouses.
  - (b) Draw a schema diagram for the above data warehouse using one of the schema classes listed in (a).
  - (c) Starting with the base cuboid [day,doctor,patient], what specific OLAP operations should be performed in order to list the total fee collected by each doctor in 2010?
  - (d) To obtain the same list, write an SQL query assuming the data are stored in a relational database with the schema fee (day, month, year, doctor, hospital, patient, count, charge).

  [4.3]

- **Q5.** Suppose that a data warehouse for Big University consists of the four dimensions student, course, semester, and instructor, and two measures count and avg grade. At the lowest conceptual level (e.g., for a given student, course, semester, and instructor combination), the avg grade measure stores the actual course grade of the student. At higher conceptual levels, avg grade stores the average grade for the given combination.
  - (a) Draw a snowflake schema diagram for the data warehouse.
  - (b) Starting with the base cuboid [student,course,semester,instructor], what specific OLAP operations (e.g., roll-up from semester to year) should you perform in order to list the average grade of CS courses for each Big University student.
  - (c) If each dimension has five levels (including all), such as “student < major < status < university < all”, how many cuboids will this cube contain (including the base and apex cuboids)?

  [4.4]

- **Q6.** Suppose that a data warehouse consists of the four dimensions date, spectator, location, and game, and the two measures count and charge, where charge is the fare that a spectator pays when watching a game on a given date. Spectators may be students, adults, or seniors, with each category having its own charge rate.
  - (a) Draw a star schema diagram for the data warehouse.
  - (b) Starting with the base cuboid [date,spectator,location,game], what specific OLAP operations should you perform in order to list the total charge paid by student spectators at GM Place in 2010?
  - (c) Bitmap indexing is useful in data warehousing. Taking this cube as an example, briefly discuss advantages and problems of using a bitmap index structure.

  [4.5]

- **Q7.** A data warehouse can be modeled by either a star schema or a snowflake schema. Briefly describe the similarities and the differences of the two models, and then analyze their advantages and disadvantages with regard to one another. Give your opinion of which might be more empirically useful and state the reasons behind your answer. [4.6]

## 2. Foundations and Preprocessing

### Mining fundamentals

- **Q8.** What is data mining? How does it draw on databases, statistics, machine learning, and pattern recognition? Explain whether it is a simple application of those technologies. [1]

- **Q9.** Describe the steps involved in data mining when viewed as a process of knowledge discovery. [2]

- **Q10.** Define each of the following data mining functionalities: characterization, discrimination, classification, regression, clustering, outlier analysis. [4]

- **Q11.** Present an example where data mining is crucial to the success of a business. What data mining functionalities does this business need (e.g., think of the kinds of patterns that could be mined)? Can such patterns be generated alternatively by data query processing or simple statistical analysis? [5]

- **Q12.** Explain the difference and similarity between discrimination and classification, between characterization and clustering, and between classification and regression. [6]

- **Q13.** What are the major challenges of mining a huge amount of data (e.g., billions of tuples) in comparison with mining a small amount of data (e.g., data set of a few hundred tuple)? [8]

### Data quality and cleaning

- **Q14.** Data quality can be assessed in terms of several issues, including accuracy, completeness, and consistency. For each of the above three issues, discuss how data quality assessment can depend on the intended use of the data, giving examples. Propose two other dimensions of data quality. [9]

- **Q15.** In real-world data, tuples with missing values for some attributes are a common occurrence. Describe various methods for handling this problem. [3.2]

- **Q16.** Use the following sorted ages: 13, 15, 16, 16, 19, 20, 20, 21, 22, 22, 25, 25, 25, 25, 30, 33, 33, 35, 35, 35, 35, 36, 40, 45, 46, 52, 70.
  - (a) Use smoothing by bin means to smooth these data, using a bin depth of 3. Illustrate your steps. Comment on the effect of this technique for the given data.
  - (b) How might you determine outliers in the data?
  - (c) What other methods are there for data smoothing?

  [3.3]

- **Q17.** Discuss issues to consider during data integration. [3.4]

### Scaling and correlation

- **Q18.** What are the value ranges of the following normalization methods?
  - (a) min-max normalization
  - (b) z-score normalization
  - (c) z-score normalization using the mean absolute deviation instead of standard deviation
  - (d) normalization by decimal scaling

  [3.5]

- **Q19.** Normalize the values 200, 300, 400, 600, and 1000 by each of these methods.
  - (a) min–max normalization to [0, 1]
  - (b) z-score normalization
  - (c) z-score normalization using the mean absolute deviation instead of standard deviation
  - (d) normalization by decimal scaling

  [3.6]

- **Q20.** Using the ages in Q16, answer the following:
  - (a) Use min-max normalization to transform the value 35 for age onto the range [0.0,1.0].
  - (b) Use z-score normalization to transform the value 35 for age, where the standard deviation of age is 12.94 years.
  - (c) Use normalization by decimal scaling to transform the value 35 for age.
  - (d) Comment on which method you would prefer to use for the given data, giving reasons as to why.

  [3.7]

- **Q21.** Use the age and body-fat data referenced as Exercise 2.4 in the assignment.
  - (a) Standardize both attributes using z-scores.
  - (b) Compute Pearson’s correlation coefficient and covariance. Are the attributes positively or negatively correlated?

  [—]

### Discretization and data reduction

- **Q22.** Suppose a group of 12 sales price records has been sorted as follows: 5, 10, 11, 13, 15, 35, 50, 55, 72, 92, 204, 215. Partition them into three bins by each of the following methods:
  - (a) equal-frequency (equal-depth) partitioning
  - (b) equal-width partitioning
  - (c) clustering

  [3.9]

- **Q23.** Use a flowchart to summarize the following procedures for attribute subset selection:
  - (a) stepwise forward selection
  - (b) stepwise backward elimination
  - (c) a combination of forward selection and backward elimination

  [3.10]

- **Q24.** Use the ages in Q16.
  - (a) Plot an equal-width histogram of width 10.
  - (b) Sketch examples of each of the following sampling techniques: SRSWOR, SRSWR, cluster sampling, and stratified sampling. Use samples of size 5 and the strata “youth,” “middle-aged,” and “senior.”

  [3.11]

- **Q25.** ChiMerge discretization.
  - (a) Briefly describe how ChiMerge works.
  - (b) Write a small program to apply ChiMerge to each of the four numeric attributes in the UCI Iris dataset. Stop at a maximum of six intervals per attribute. Report the split points and final intervals, with your analysis, test results, and documented code.

  [3.12]

- **Q26.** Propose an algorithm, in pseudocode or in your favorite programming language, for the following:
  - (a) The automatic generation of a concept hierarchy for nominal data based on the number of distinct values of attributes in the given schema.
  - (b) The automatic generation of a concept hierarchy for numeric data based on the equal-width partitioning rule.

  [3.13]

## 3. Association Mining

- **Q27.** Define association analysis and correlation analysis as data mining functionalities. [4]

## 4. Classification and Prediction

### Assignment topics

For each method, cover the algorithm, advantages, limitations, and practice problems.

- **Q28.** K-nearest neighbors. [CO4.1]
- **Q29.** Decision-tree methods. [CO4.2]
- **Q30.** Naive Bayes. [CO4.3]
- **Q31.** Bayesian belief networks. [CO4.3]

## 5. Clustering and Outliers

### Assignment topics

For each method, cover the algorithm, advantages, limitations, and practice problems.

- **Q32.** K-means and its variants. [CO5.1]
- **Q33.** Hierarchical clustering. [CO5.2]
- **Q34.** Density-based clustering. [CO5.3]

### Outlier analysis

- **Q35.** Outliers are often discarded as noise. Give one example where outlier analysis is used for some applications. [7]

## 6. Application-Oriented Mining

### Assignment topics

- **Q36.** Text-mining process. [CO6.1]
- **Q37.** Attribute generation in text mining. [CO6.2]
- **Q38.** Stream mining. [CO6.3]
- **Q39.** Sequence data mining. [CO6.4]

## Class Test 1

[Original scan](../Past_Questions/sources/Class_Tests/01_Class_Test_1.png)

### CT1 Q1 · Foundations and boxplots

- **(a)** When is a system described as data-rich but information-poor?
- **(b)** State the difference between data mining and machine learning.
- **(c)** The marks of ten students are 12, 12, 15, 18, 20, 22, 25, 27, 28 and 35. Identify any outliers using the boxplot method.

### CT1 Q2 · Preprocessing

- **(a)** What is dimensionality reduction?
- **(b)** Why is discretization used in data mining?
- **(c)** Explain data integration with suitable examples.
- **(d)** A cricket team scored 130, 150, 160, 165, 195, 200, 205, 210, 220, 225, 235, 245, 250, 125, 30, 133, 313, 235, 136 and 240 runs in 20 matches. Smooth the scores using bin means with a bin depth of 4.

### CT1 Q3 · Association mining

- **(a)** Of 50 transactions, 40 contain milk, 30 contain bread, and 20 contain both. Find the support and confidence of Milk → Bread.
- **(b)** Use FP-growth with minimum support count 3 to find all frequent itemsets.

  | Transaction | Items |
  |---|---|
  | T1 | Cold, sore throat |
  | T2 | Cold, fever |
  | T3 | Cold, fever, running nose |
  | T4 | Difficulty breathing, fever |
  | T5 | Fever, cold, difficulty breathing |

## Class Test 2

[Original scan](../Past_Questions/sources/Class_Tests/02_Class_Test_2.png)

### CT2 Q1 · Warehousing

- **(a)** What are star and snowflake schemas? Explain a three-dimensional data cube with an example.
- **(b)** Why are concurrency control and recovery mechanisms not required for OLAP?

### CT2 Q2 · Classification metrics

A classifier gives TP = 40, TN = 30, FP = 10 and FN = 20. Calculate accuracy, precision, recall and F1.

### CT2 Q3 · K-nearest neighbors

Classify the point (4, 4) using K = 3 and the following training data.

| Point | X | Y | Class |
|---|---:|---:|---|
| A | 2 | 4 | Yes |
| B | 4 | 6 | Yes |
| C | 4 | 2 | No |
| D | 6 | 4 | No |
| E | 5 | 5 | Yes |

### CT2 Q4 · K-medoids

Given the points 2, 4, 6, 8, 10 and 12, apply k-medoids with K = 2 and initial medoids 2 and 10. Assign each point to its nearest medoid, calculate the total cost, and select new medoids.
