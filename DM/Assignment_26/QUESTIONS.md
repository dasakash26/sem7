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

- **Q19.** Use these methods to normalize the following group of data: 200, 300, 400, 600, 1000
  - (a) min-max normalization by setting a target range of [0, 1]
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

- **Q21.** Using the paired ages and body-fat percentages below, answer the following:
  - (a) Normalize the two attributes based on z-score normalization.
  - (b) Calculate the correlation coefficient (Pearson’s product moment coefficient). Are these two attributes positively or negatively correlated? Compute their covariance.

  | Age | Body fat % |
  |---:|---:|
  | 23 | 9.5 |
  | 23 | 26.5 |
  | 27 | 7.8 |
  | 27 | 17.8 |
  | 39 | 31.4 |
  | 41 | 25.9 |
  | 47 | 27.4 |
  | 49 | 27.2 |
  | 50 | 31.2 |
  | 52 | 34.6 |
  | 54 | 42.5 |
  | 54 | 28.8 |
  | 56 | 33.4 |
  | 57 | 30.2 |
  | 58 | 34.1 |
  | 58 | 32.9 |
  | 60 | 41.2 |
  | 61 | 35.7 |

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

- **Q24.** Using the ages in Q16,
  - (a) Plot an equal-width histogram of width 10.
  - (b) Sketch examples of each of the following sampling techniques: SRSWOR, SRSWR, cluster sampling, and stratified sampling. Use samples of size 5 and the strata “youth,” “middle-aged,” and “senior.”

  [3.11]

- **Q25.** ChiMerge discretization.
  - (a) Briefly describe how ChiMerge works.
  - (b) Take the IRIS data set, obtained from the University of California–Irvine Machine Learning Data Repository, as a data set to be discretized. Perform data discretization for each of the four numeric attributes using the ChiMerge method. (Let the stopping criteria be: maximum of six intervals). You need to write a small program to do this to avoid clumsy numerical computation. Submit your simple analysis and your test results: split-points, final intervals, and the documented source program.

  [3.12]

- **Q26.** Propose an algorithm, in pseudocode or in your favorite programming language, for the following:
  - (a) The automatic generation of a concept hierarchy for nominal data based on the number of distinct values of attributes in the given schema.
  - (b) The automatic generation of a concept hierarchy for numeric data based on the equal-width partitioning rule.

  [3.13]

## 3. Association Mining

- **Q27.** Define association analysis and correlation analysis as data mining functionalities. [4]

## 4. Classification and Prediction

- **Q28.** How does K-nearest neighbors classify a record? Work through an example and discuss its advantages and limitations. [CO4.1]
- **Q29.** How does a decision tree choose splits and predict a class? Work through an example and discuss its advantages and limitations. [CO4.2]
- **Q30.** How does Naive Bayes calculate class scores? Work through an example and discuss its advantages, assumptions, and limitations. [CO4.3]
- **Q31.** How does a Bayesian belief network represent conditional dependencies? Work through an example and discuss its advantages and limitations. [CO4.3]

## 5. Clustering and Outliers

- **Q32.** How do k-means and its variants assign objects and update groups? Work through an example and discuss their advantages and limitations. [CO5.1]
- **Q33.** How does hierarchical clustering work? Trace an example and discuss its advantages and limitations. [CO5.2]
- **Q34.** How does density-based clustering form clusters and identify noise? Trace an example and discuss its advantages and limitations. [CO5.3]

- **Q35.** Outliers are often discarded as noise. Give one example where outlier analysis is used for some applications. [7]

## 6. Application-Oriented Mining

- **Q36.** What are the stages of the text-mining process, and what does each stage produce? [CO6.1]
- **Q37.** How are attributes generated from text? How do documents become feature vectors? [CO6.2]
- **Q38.** What is stream mining? How can continuously arriving data be summarized or analyzed? [CO6.3]
- **Q39.** What is sequence data mining? How are ordered patterns represented, counted, and discovered? [CO6.4]
