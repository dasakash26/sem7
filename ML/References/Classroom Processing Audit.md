# ML Classroom processing audit

Reviewed 5 December 2026. The [Classroom archive](classroom%20contents.md) covers Days 1–38 and 53 other announcements. Classwork showed no assignments and the Class Drive folder was empty. The [source file index](Source%20File%20Index.csv) lists the 46 local teaching PDFs. The archive retains the Classroom link for SEC1609.

| Module | Sources reviewed | Material used in the chapter |
|---|---|---|
| 1. ML basics | Days 1–3, one PDF, lectures 01–03 | Learning settings, design, features, generalization, model selection and runtime. Added bias–variance and ensembles from the source and final papers. |
| 2. Evaluation and Bayes | Day 4, four PDFs, lectures 04–05 and the evaluation material in lecture 03 | Keep sampling and comparison methods from the syllabus, plus ML/MAP, naive Bayes, belief networks and diagnostic calculations. Combined the repeated classifier-comparison explanation. |
| 3. Neural networks | Days 5–6, eight PDFs, lectures 06–07 | Keep the neuron figure, activation table, perceptron update and gate examples. The repeated activation numerical from the finals is in Practice. |
| 4. Feedforward and graphical models | Days 7–14, eleven PDFs, two teacher chats, lectures 08–14, revision 01 | Retain the training conventions, weather transition example, HMM inference, and CRF decoding/training examples. Added a direct HMM–CRF comparison. |
| 5. Probabilistic networks | Days 15–20 and 30, five PDFs, seven teacher chats, lectures 15–20, revision 03 | Keep the step-by-step Hopfield recall, BM sampling and learning, RBM reconstruction, sigmoid network and autoencoder work. Use the chapter comparison to review their roles. |
| 6. Deep learning | Days 21–24, 29 and 38, seven PDFs, three teacher chats, lectures 21–24, revisions 02 and 04 | Keep the optimizer, regularization, CNN and recurrent calculations. Added one-hot input column selection to the RNN explanation. |
| 7. Classification and clustering | Days 25–28 and 31, ten PDFs, seven teacher chats, lectures 25–29 | Keep the Day 31 student and fruit KNN cases, the eight-point K-means case, and the Play decision tree. Added hierarchical linkage from the attached clustering slides and a recurring final-paper question. Moved the overlapping drills to Practice. |
| 8. Reinforcement learning | Days 32–37, one PDF, the completed teacher chat, lectures 30–35 | Keep bandit, Bellman, policy/value iteration, MC and TD examples. The initial RL share overlaps with the completed teacher chat. Reviewed the syllabus topics for Q-learning, REINFORCE and UCT. |

## Chapter teaching pass

Cross-checked the chapters against the teacher-share examples and the saved video summaries. Added the class scaling and spam examples, the XOR inequality proof, and the feedforward matrix conventions. Expanded HMM and CRF traceback, the RBM update, next-word prediction, and the reasoning behind the LDA, SVM, and RL steps. See the source ranges above and the [teacher chat index](Teacher%20Chat%20Index.md).

## Worked-example sources

Chapter worked examples follow the saved class examples and the 2026 CT questions. A numerical extension identifies any assumptions it adds to the CT question or class setup. The original finals and optional worked practice are in the question bank.

| Chapter | Class material used for the worked examples | 2026 CT anchors |
|---|---|---|
| 1. ML Basics | [Lecture 2](YT%20Transcript/Lecture_02_Stages_of_Machine_Learning_Introduction_to_ML_Part_2.md) · [Lecture 3](YT%20Transcript/Lecture_03_Feature_Engineering_Model_Selection_Introduction_to_ML_Part_3.md) · [Lecture 9](YT%20Transcript/Lecture_09_Feed_Forward_Neural_Network_Part_2.md) | CT1 B Q1(a) feature engineering |
| 2. Evaluation and Bayes | [Lecture 3](YT%20Transcript/Lecture_03_Feature_Engineering_Model_Selection_Introduction_to_ML_Part_3.md) · [Lecture 4](YT%20Transcript/Lecture_04_Bayesian_Learning_Part_1.md) · [Lecture 5](YT%20Transcript/Lecture_05_Bayesian_Learning_Part_2.md) | CT1 A Q1(c) study habits and CT1 B Q1(b) diagnostic probability |
| 3. Neural Networks | [Lecture 7](YT%20Transcript/Lecture_07_Perceptrons_Multi_Layer_Perceptrons_MLPs.md) | CT1 A Q2(a) AND and CT1 B Q2(a) NAND |
| 4. Feedforward and Graphical Models | [Lecture 10](YT%20Transcript/Lecture_10_Markov_Chain_and_Hidden_Markov_Model.md) · [HMM revision](YT%20Transcript/Revision_01_Markov_Chain_and_Hidden_Markov_Model.md) · [CRF class chat](Teacher%20Chats/CRF%20-%20Training%20and%20Marginals.md) | CT1 A Q2(b–c) backpropagation and HMM, CT1 B Q2(b) weather |
| 5. Probabilistic Networks | [Hopfield](Teacher%20Chats/Hopfield%20-%20Weights.md) · [BM and RBM](Teacher%20Chats/RBM%20-%20Reconstruction%20and%20Training.md) · [Lecture 18](YT%20Transcript/Lecture_18_Restricted_Boltzmann_Machines_RBM.md) · [Autoencoders](Teacher%20Chats/Autoencoders.md) · [Sigmoid](Teacher%20Chats/Sigmoid%20Networks.md) | CT2 A Q1(a–b) recall, sigmoid and autoencoders |
| 6. Deep Learning | [Training](Teacher%20Chats/Deep%20Learning%20-%20Training.md) · [Lecture 22](YT%20Transcript/Lecture_22_Regularization_Optimization_in_Deep_Neural_Networks.md) · [CNN](Teacher%20Chats/CNN%20-%20Simulation.md) · [RNN](Teacher%20Chats/RNN%20-%20Simulation.md) · [Lecture 24](YT%20Transcript/Lecture_24_Recursive_Recurrent_Nets.md) | CT2 A Q2(a–c) sequence, regularization and GD, CT2 B Q1(b) CNN |
| 7. Classification and Clustering | [Lecture 25](YT%20Transcript/Lecture_25_Linear_and_Logistic_Regression.md) · [Lecture 26](YT%20Transcript/Lecture_26_Linear_Discriminant_Analysis_LDA.md) · [Lecture 27](YT%20Transcript/Lecture_27_Support_Vector_Machine_for_Linearly_Separable_data.md) · [Lecture 28](YT%20Transcript/Lecture_28_Support_Vector_Machine_for_Non_linearly_separable_data.md) · [Lecture 29](YT%20Transcript/Lecture_29_KNN_K_Means_Clustering_Decision_Tree.md) · [K-means class chat](Teacher%20Chats/K-means%20-%20Simulation.md) | CT2 B Q2(b) K-means |
| 8. Reinforcement Learning | [Lecture 30](YT%20Transcript/Lecture_30_Reinforcement_Learning_Part_1.md) · [Lecture 31](YT%20Transcript/Lecture_31_Reinforcement_Learning_Part_2.md) · [Lecture 32](YT%20Transcript/Lecture_32_Reinforcement_Learning_Part_3.md) · [Lecture 33](YT%20Transcript/Lecture_33_Reinforcement_Learning_Part_4.md) · [Lecture 34](YT%20Transcript/Lecture_34_Reinforcement_Learning_Part_5.md) · [Lecture 35](YT%20Transcript/Lecture_35_Reinforcement_Learning_Part_6.md) · [RL class chat](Teacher%20Chats/RL%20-%20Complete%20Lessons.md) | Class examples |

[[ML/RB Teaching#RB’s 2026 class tests|2026 CT papers and questions]] · [[ML/PY Question Bank#Semester papers|Past papers and practice]]

## Checks that affect what to study

- **Bayesian networks.** Lecture 05’s saved summary equates a missing direct edge with independence. A common parent can make two nodes dependent through an indirect path. The chapter shows when conditioning on that parent makes them independent.
- **Day 31 K-means.** Both teacher-shared simulations start at $(2,3)$ and $(8,7)$. Gemini gives a different second seed. The chapter uses the teacher-chat data and the recomputed WCSS of 6.5.
- **Day 31 ID3.** The ten records give Humidity High $(3Y,2N)$ and Normal $(4Y,1N)$. Outlook still gives the highest information gain.
- **Day 33 Bellman example.** Checking both actions at both states gives Right at A and Left at B, with values $590/19$ and $550/19$. The teacher chat and Gemini summary give a different final policy.
- **Final papers.** Four distinct papers were identified by the printed year and marks. Paper filenames now follow the printed dates. The file previously named `ML_SEM_QP_2024.pdf` was the 2025 paper. The byte-identical second copy of the 2021–22 paper was removed from the exam folder. [[ML/PY Question Bank#Semester papers|Paper map]]

## Verification limits

- The 39 entries in [YT Transcript](YT%20Transcript/README.md) are Gemini summaries. They were reviewed against the available written sources and chapter coverage. A recording-wide transcript check remains open. YouTube showed captions unavailable on the Day 31 lecture. The Gemini “exam alert” claims are unverified.
- Classroom labels the separate 22-minute screen recording a demo. Sampled frames show a Meet session. Its audio was not transcribed.
- The unlabeled Drive attachment returned 404. Comments beyond those available in the archived stream were not audited.

[Teacher-chat checks](Teacher%20Chat%20Index.md) · [Study plan](../Study%20Plan.md)
