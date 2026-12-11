# Syllabus Map

Read Chapters 1–7 in order. University module numbers follow a different sequence.

## University modules

### 1. Data Warehousing

[Chapter 3](03_Data_Warehousing/Data_Warehousing.md#1-data-warehouse-concepts)

Warehouse characteristics and components; ETL; marts and metadata; dimensional models and schemas; cubes and measures; OLAP; ROLAP/MOLAP/HOLAP; design, implementation, and preliminary cube computation.

### 2. Foundations and Preprocessing

[Chapter 1 assignment notes](01_Data_Mining_Foundations/Data_Mining_Foundations.md#1-what-data-mining-does), [full Foundations lecture](01_Data_Mining_Foundations/sources/01_Data_Mining_Introduction.pdf), and [Chapter 2 assignment notes](02_Data_Preprocessing/Data_Preprocessing.md#1-data-quality-and-cleaning) and the [full Preprocessing lecture](02_Data_Preprocessing/sources/02_Data_Preprocessing.pdf)

Mining history, KDD, tasks, issues, characterization/discrimination, evolution; attribute types, statistical summaries, quality, cleaning, integration, transformation, reduction, discretization, and hierarchies.

### 3. Association Mining

[Chapter 4](04_Association_Rule_Mining/Association_Rule_Mining.md#1-market-basket-model)

Apriori, FP-growth, scalable and vertical methods; rule generation; closed/maximal patterns; multilevel and multidimensional rules; correlation, constraints, and high-dimensional patterns.

### 4. Classification and Prediction

[Chapter 5](05_Classification_and_Prediction/Classification_and_Prediction.md#1-the-classification-problem)

KNN, trees and split criteria, Bayes, rules and associative classification, backpropagation, regression, evaluation/model selection, accuracy improvement, multiclass, and semi-supervised learning.

### 5. Clustering and Outliers

[Chapter 6](06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#1-clusters-and-types-of-clustering)

Data types and distances; k-means, PAM, CLARA/CLARANS; hierarchies, BIRCH, Chameleon; DBSCAN, OPTICS, DENCLUE; STING, CLIQUE; outlier types, challenges, statistical, proximity, and high-dimensional methods.

### 6. Applications

[Chapter 7](07_Application_Oriented_Mining/Application_Oriented_Mining.md#1-a-common-framework-for-specialized-data)

Overview of text, biological, and time-series mining; sequential patterns for the past-paper short note.

Cover every module, including association mining, PAM and other clustering methods, outlier analysis, and applications. Use the [past-question index](Past_Questions/PYQ_TOPIC_INDEX.md) to find related theory and numerical practice.

## Lecture Sources

| Lecture PDF | Pages | Main location |
|---|---:|---|
| `01_Data_Mining_Introduction.pdf` | 45 | Chapter 1; quality and descriptive statistics are in Chapter 2 |
| `02_Data_Preprocessing.pdf` | 40 | Chapter 2 |
| `03_Data_Warehousing.pdf` | 46 | Chapter 3 |
| `04_Association_Rules.pdf` | 54 | Chapter 4 |
| `05_Classification.pdf` | 73 | Chapter 5 |
| `06_Clustering.pdf` | 91 | Chapter 6 |
| `07_Text_Mining.pdf` | 40 | Chapter 7 |

Original PDFs are in each chapter's `sources/` folder. The lectures do not develop every syllabus topic: selected textbook sections support warehouse implementation, association extensions, additional classifiers, advanced clustering/outliers, and applications. Each chapter records its sources and any corrected formulas or explicit assumptions. Applications are covered at overview depth.

The seven lecture PDFs contain 389 pages. The [Chapter 8 reader](07_Application_Oriented_Mining/sources/08_Stream_Time_Series_and_Sequence_Data.pdf) supports stream, time-series, sequential and biological mining. The [Assignment 26 study plan](Assignment_26/Assignment%2026%20Study%20Plan.md) links every topic, and the [answer guide](References/ASSIGNMENT_26_ANSWER_GUIDE.md) gives the prompt-by-prompt coverage, including the textbook reference used for the age/body-fat data.

Embedded text was extracted from the course PDFs. OCR supplemented 88 pages, including all pages of Assignment 26 and both past papers plus selected text-light lecture pages. Mathematical notation and OCR tables should be checked against the printed question when transcribing givens.
