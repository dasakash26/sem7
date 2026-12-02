# Visual Index

Open a visual or jump to the corresponding notes. Short flows use ASCII, lecture figures retain their source page, and custom SVGs cover relationships that benefit from a clean schematic.

## Machine Learning

| Visual | Format | Explanation |
|---|---|---|
| [Choose the learning signal](ML/01%20-%20ML%20Basics/ML%20Basics.md#11-what-a-learner-learns) | ASCII | [Chapter notes](ML/01%20-%20ML%20Basics/ML%20Basics.md) |
| [Evidence changes the hypothesis distribution](ML/02%20-%20Evaluation%20and%20Bayes/Evaluation%20and%20Bayes.md#22-bayes-rule-concept-learning-and-optimal-decisions) | ASCII | [Chapter notes](ML/02%20-%20Evaluation%20and%20Bayes/Evaluation%20and%20Bayes.md) |
| [One mistake-driven perceptron step](ML/03%20-%20Neural%20Networks/Neural%20Networks.md#32-perceptron-learning-and-logic-gates) | ASCII | [Chapter notes](ML/03%20-%20Neural%20Networks/Neural%20Networks.md) |
| [Forward values and backward sensitivities](ML/04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/Feedforward%20Networks.md#42-forward-pass-and-backpropagation) | ASCII | [Chapter notes](ML/04%20-%20Feedforward%20and%20Graphical%20Models/Feedforward%20Networks/Feedforward%20Networks.md) |
| [HMM: hidden dynamics and observed emissions](ML/04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/assets/hmm-lecture-p009.png) | Slide screenshot | [Chapter notes](ML/04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/Graphical%20Models.md) |
| [CRF: score a label path given the observed input](ML/04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/assets/crf-label-chain.svg) | SVG | [Chapter notes](ML/04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/Graphical%20Models.md) |
| [RBM: connections run only between the two layers](ML/Figures/slides/rbm-connections-p089.png) | Existing slide figure | [Chapter notes](ML/05%20-%20Probabilistic%20Networks/Probabilistic%20Networks.md) |
| [An autoencoder learns through reconstruction](ML/05%20-%20Probabilistic%20Networks/Probabilistic%20Networks.md#autoencoders) | ASCII | [Chapter notes](ML/05%20-%20Probabilistic%20Networks/Probabilistic%20Networks.md) |
| [What each optimizer remembers](ML/06%20-%20Deep%20Learning/Deep%20Learning.md#optimization-methods) | ASCII | [Chapter notes](ML/06%20-%20Deep%20Learning/Deep%20Learning.md) |
| [CNN backward pass: route, reshape and accumulate](ML/06%20-%20Deep%20Learning/Deep%20Learning.md#backpropagation-through-convolution-pooling-and-flattening) | ASCII | [Chapter notes](ML/06%20-%20Deep%20Learning/Deep%20Learning.md) |
| [Different classifiers choose boundaries differently](ML/07%20-%20Classification/Classification.md#72-fisher-lda-and-gaussian-lda) | ASCII | [Chapter notes](ML/07%20-%20Classification/Classification.md) |
| [The agent learns from an interaction loop](ML/08%20-%20Reinforcement%20Learning/Reinforcement%20Learning.md#81-from-immediate-rewards-to-sequential-decisions) | ASCII | [Chapter notes](ML/08%20-%20Reinforcement%20Learning/Reinforcement%20Learning.md) |
| [What is used as the learning target?](ML/08%20-%20Reinforcement%20Learning/Reinforcement%20Learning.md#learning-from-a-target) | ASCII | [Chapter notes](ML/08%20-%20Reinforcement%20Learning/Reinforcement%20Learning.md) |

## Data Mining

| Visual | Format | Explanation |
|---|---|---|
| [KDD: turn raw records into evaluated knowledge](DM/01_Data_Mining_Foundations/Data_Mining_Foundations.md#2-data-mining-and-kdd-are-not-identical) | ASCII | [Chapter notes](DM/01_Data_Mining_Foundations/Data_Mining_Foundations.md) |
| [Choose the operation that matches the data problem](DM/02_Data_Preprocessing/assets/preprocessing-lecture-p012.png) | Slide screenshot | [Chapter notes](DM/02_Data_Preprocessing/Data_Preprocessing.md) |
| [Star schema: one fact grain, several dimensions](DM/03_Data_Warehousing/assets/star-schema-grain.svg) | SVG | [Chapter notes](DM/03_Data_Warehousing/Data_Warehousing.md) |
| [Apriori: expand only what can still be frequent](DM/04_Association_Rule_Mining/Association_Rule_Mining.md#5-apriori-algorithm) | ASCII | [Chapter notes](DM/04_Association_Rule_Mining/Association_Rule_Mining.md) |
| [FP-growth: compress once, then mine conditional structure](DM/04_Association_Rule_Mining/assets/fp-tree-lecture-p033.png) | Slide screenshot | [Chapter notes](DM/04_Association_Rule_Mining/Association_Rule_Mining.md) |
| [A decision tree chooses a test, then repeats within each child](DM/05_Classification_and_Prediction/assets/decision-tree-lecture-p018.png) | Slide screenshot | [Chapter notes](DM/05_Classification_and_Prediction/Classification_and_Prediction.md) |
| [K-means alternates two different operations](DM/06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md#3-k-means-clustering) | ASCII | [Chapter notes](DM/06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md) |
| [DBSCAN expands through core points](DM/06_Clustering_and_Outlier_Analysis/assets/dbscan-density.svg) | SVG | [Chapter notes](DM/06_Clustering_and_Outlier_Analysis/Clustering_and_Outlier_Analysis.md) |
| [Preserve the structure that the mining task needs](DM/07_Application_Oriented_Mining/Application_Oriented_Mining.md#1-a-common-framework-for-specialized-data) | ASCII | [Chapter notes](DM/07_Application_Oriented_Mining/Application_Oriented_Mining.md) |
| [Location hierarchy and granularity](DM/03_Data_Warehousing/assets/location-hierarchy-lecture-p038.png) | Slide screenshot | [Chapter notes](DM/03_Data_Warehousing/Data_Warehousing.md) |

## Distributed Computing

| Visual | Format | Explanation |
|---|---|---|
| [Processes coordinate through a network](DC/01_Fundamental_Concepts/Fundamental%20Concepts.md#communication-timing-and-failure-models) | ASCII | [Chapter notes](DC/01_Fundamental_Concepts/Fundamental%20Concepts.md) |
| [A message creates a causal edge between local histories](DC/02_Clocks_and_Event_Ordering/assets/causal-partial-order.svg) | SVG | [Chapter notes](DC/02_Clocks_and_Event_Ordering/Clocks%20and%20Event%20Ordering.md) |
| [Which send and receive events belong to the cut?](DC/03_Global_State_and_Snapshots/assets/cut-message-cases.svg) | SVG | [Chapter notes](DC/03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md) |
| [Termination needs two global facts](DC/04_Termination_Detection/Termination%20Detection.md#detecting-termination-with-a-snapshot) | ASCII | [Chapter notes](DC/04_Termination_Detection/Termination%20Detection.md) |
| [Broadcast spreads out; convergecast gathers back](DC/05_Wave_Traversal_and_Leader_Election/assets/tree-wave.svg) | SVG | [Chapter notes](DC/05_Wave_Traversal_and_Leader_Election/Message%20Passing%2C%20Traversal%2C%20and%20Leader%20Election.md) |
| [Three ways to establish permission to enter](DC/06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md#comparison) | ASCII | [Chapter notes](DC/06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md) |
| [An OR-wait cycle can have an escape](DC/07_Distributed_Deadlock_Detection/assets/or-cycle-escape.svg) | SVG | [Chapter notes](DC/07_Distributed_Deadlock_Detection/Distributed%20Deadlock%20Detection.md) |
| [GFS separates metadata lookup from file-data transfer](DC/08_Distributed_File_Systems/assets/gfs-data-path.svg) | SVG | [Chapter notes](DC/08_Distributed_File_Systems/Distributed%20File%20Systems.md) |
| [Two-phase commit: vote first, then one durable decision](DC/09_Distributed_Transactions_and_Concurrency_Control/assets/two-phase-commit.svg) | SVG | [Chapter notes](DC/09_Distributed_Transactions_and_Concurrency_Control/Distributed%20Transactions%20and%20Concurrency%20Control.md) |


### Additional DC lecture diagrams

| Diagram | Format | Notes |
|---|---|---|
| [Wait-for graph across four sites](DC/07_Distributed_Deadlock_Detection/assets/wait-for-graph-lecture.png) | PNG | [AND/OR worked example](DC/07_Distributed_Deadlock_Detection/Distributed%20Deadlock%20Detection.md#reading-a-distributed-wait-for-graph-class) |
| [GFS architecture](DC/08_Distributed_File_Systems/assets/gfs-architecture-lecture.png) | PNG | [Architecture](DC/08_Distributed_File_Systems/Distributed%20File%20Systems.md#the-client-master-and-chunkservers) |
| [GFS write control and data flow](DC/08_Distributed_File_Systems/assets/gfs-write-flow-lecture.png) | PNG | [Write path](DC/08_Distributed_File_Systems/Distributed%20File%20Systems.md#writing-a-chunk) |
