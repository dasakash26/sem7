# Lecture 02 · Stages of Machine Learning (Introduction to ML - Part 2)

[Video](https://www.youtube.com/watch?v=ETu3dLPsonk&list=PLW5Q_JcFMZa8&index=2) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**Source:** `[http://www.youtube.com/watch?v=ETu3dLPsonk](http://www.youtube.com/watch?v=ETu3dLPsonk)`

#### Core Concepts

- **Seven Stages of Machine Learning (Grouped into Three Macro-Phases):** A universal project workflow independent of industry or domain.

| Macro-Phase | Stage | Core Function & Technical Details |
|----|----|----|
| **1. Business Value** | **1. Problem Definition** | Define the objective, analyse the underlying problem statement, and determine how data can be leveraged to drive measurable results. |
| **2. Proof of Concept (POC)** | **2. Data Collection** | Identify required datasets, determine acquisition sources, and establish efficient storage and access mechanisms matched to the problem. |
|  | **3. Data Preparation** | The most labour-intensive stage; centres on **data pre-processing** (filtering, validation, cleansing, formatting, aggregation, and reconciliation) to structure raw inputs for modelling. |
|  | **4. Data Visualisation** | Performs Exploratory Data Analysis (EDA) on large datasets using graphical tools (**bar charts**, **histograms**, **line graphs**, **pie charts**) to rapidly detect distributions, trends (e.g., linear vs. parabolic decay), and attribute correlations. |
|  | **5. ML Modelling** | Applies mathematical, computer science, and domain knowledge to train supervised or unsupervised algorithms (classification, regression, clustering). Directly determines future prediction accuracy. |
|  | **6. Feature Engineering** | Identified as the **heart of ML**. Selects, extracts, and transforms raw data into optimal measurable attributes (features/variables). |
| **3. Production** | **7. Model Deployment** | Integrates the trained model into automated production environments. Requires pre-deployment verification of **robustness** (fault tolerance), **compatibility**, and **scalability** (performance on large data volumes), followed by continuous **iteration**, monitoring, and pressure-testing. |

- **Data Acquisition (DAQ) Systems:** The process of collecting, compiling, and storing data from physical or digital sources to train and test ML models.

  - **Measured Physical Parameters:** Temperature (thermistors, thermocouples), pressure (barometers), voltage, current, strain/tension (strain gauges), shock/vibration, rotational speed (RPM), and weight.

  - **DAQ Pipeline Components:**

    1.  **Sensors:** Convert physical signals into electrical signals.

    2.  **Signal Conditioners:** Perform amplification, filtering, and isolation.

    3.  **Analog-to-Digital Converter (ADC):** Digitises conditioned electrical signals.

    4.  **Data Logger:** Acts as the central controller managing incoming data, acquisition control, and storage.

    5.  **Data Processing Unit:** Handles sampling, buffering, and data transfer.

    6.  **Data Storage:** Persists processed digital data for analysis.

  - **Key DAQ Objectives:** Long-term trend detection, accurate measurement, faster problem resolution, and **reduction of data redundancy**.

- **Feature Engineering Breakdown:** Features can be **numerical**, **categorical**, or **text-based**. The discipline comprises five sub-processes:

  - **Feature Creation:** Generating new attributes from domain rules or data-driven patterns.

  - **Feature Transformation:** Modifying features into model-compatible formats via **Normalisation**, **Scaling**, and **Encoding**.

  - **Feature Extraction:** Deriving compact, informative features from existing ones via **Dimensionality Reduction** (e.g., Principal Component Analysis \[PCA\], which projects data into a lower-dimensional space while preserving critical information), **Feature Combination**, and **Feature Aggregation** (mean, sum, count). Reduces **overfitting**.

  - **Feature Selection:** Choosing the optimal subset of relevant features to maximise model performance.

  - **Feature Scaling:** Adjusting feature magnitudes to a uniform scale.

#### Numericals and Quantitative Illustrations

- **Project Time Allocation:** Data Preparation (pre-processing) is noted as consuming up to **90%** of total ML project time.

- **Normalisation Range:** Mapping scattered raw values (e.g., temperatures ranging from $-10^\circ\text{C}$ to $50^\circ\text{C}$, or raw measurements from $10$ to $1000$) into a bounded **$[0, 1]$** interval to simplify computation and plotting.

- **Standardisation / Scaling Target:** Transforming feature distributions so they share a uniform scale with a **Standard Deviation of $1$**.

- **One-Hot Encoding:** Converting categorical variables into a binary vector (tensor) where exactly **one bit is set to `1`** (indicating the active category) and **all remaining bits are `0`**.

#### Special Notes and Instructor Suggestions

- **Exam Writing Warning:** Informal real-life analogies used during the lecture (such as judging a book by its cover or checking garment fabric/appliance specifications) are strictly for mental retention—**do not** include these analogies in written examination answers.

- **Distinguishing Core vs. Diluted Content:** When studying from lengthy PDFs, isolate high-value technical keywords (e.g., *pre-processing*, *robustness*, *scalability*, *one-hot encoding*) and skip repetitive, diluted descriptive paragraphs.

- **Deferred Deep-Dives:** **Principal Component Analysis (PCA)**, **Overfitting**, and **Word Embeddings** are flagged for dedicated, full-length explanations in later lectures.

Would you like me to extract Lectures 3 and 4 next?
