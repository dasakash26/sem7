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

## Checks that affect what to study

- **Day 31 K-means.** Both teacher-shared simulations start at $(2,3)$ and $(8,7)$. Gemini gives a different second seed. The chapter uses the teacher-chat data and the recomputed WCSS of 6.5.
- **Day 31 ID3.** The ten records give Humidity High $(3Y,2N)$ and Normal $(4Y,1N)$. Outlook still gives the highest information gain.
- **Day 33 Bellman example.** Checking both actions at both states gives Right at A and Left at B, with values $590/19$ and $550/19$. The teacher chat and Gemini summary give a different final policy.
- **Final papers.** Four distinct papers were identified by the printed year and marks. Paper filenames now follow the printed dates. The file previously named `ML_SEM_QP_2024.pdf` was the 2025 paper. The byte-identical second copy of the 2021–22 paper was removed from the exam folder. [Paper map](../PY%20Question%20Bank.md#semester-papers)

## Verification limits

- The 39 entries in [YT Transcript](YT%20Transcript/README.md) are Gemini summaries. They were reviewed against the available written sources and chapter coverage. A recording-wide transcript check remains open. YouTube showed captions unavailable on the Day 31 lecture. The Gemini “exam alert” claims are unverified.
- Classroom labels the separate 22-minute screen recording a demo. Sampled frames show a Meet session. Its audio was not transcribed.
- The unlabeled Drive attachment returned 404. Comments beyond those available in the archived stream were not audited.

[Teacher-chat checks](Teacher%20Chat%20Index.md) · [Study plan](../Study%20Plan.md)
