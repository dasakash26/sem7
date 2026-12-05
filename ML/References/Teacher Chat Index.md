# Teacher-shared ChatGPT chats

Use the chapter notes for worked calculations. These local copies preserve the teacher’s prompts and the original ChatGPT responses. Where the original arithmetic differs, use the result in the chapter. Each copy links to its shared page. The capture preserves visible text and available math, while images and interactive simulations may require opening the original.

## Unit 4 · CRF

| Chat | Use it to practice |
|---|---|
| [CRF decoding and training](Teacher%20Chats/CRF%20-%20Training%20and%20Marginals.md) | Viterbi on “Riya lives in Kolkata”, partition function, transition marginals and observed-minus-expected updates |

[Worked CRF calculations](../04%20-%20Feedforward%20and%20Graphical%20Models/Graphical%20Models/Graphical%20Models.md#45-linear-chain-crfs)

## Unit 5 · Probabilistic networks

| Chat | Use it to practice |
|---|---|
| [Hopfield recall and weight derivation](Teacher%20Chats/Hopfield%20-%20Weights.md) | Store a pattern and recover a flipped bit |
| [Boltzmann simulation](Teacher%20Chats/Boltzmann%20-%20Simulation.md) · [BM sampling and RBM training](Teacher%20Chats/RBM%20-%20Reconstruction%20and%20Training.md) | Compare deterministic flips with stochastic sampling, then compute an RBM weight update |
| [Autoencoder](Teacher%20Chats/Autoencoders.md) · [Sigmoid net](Teacher%20Chats/Sigmoid%20Networks.md) | Calculate a latent vector, reconstruction, and gradient step |

[Chapter 5](../05%20-%20Probabilistic%20Networks/Probabilistic%20Networks.md)

## Unit 6 · Deep networks

| Chat | Use it to practice |
|---|---|
| [Deep learning and training](Teacher%20Chats/Deep%20Learning%20-%20Training.md) | Compare train/validation/test loss, batch updates, early stopping, dropout, L1 and L2 |
| [CNN simulation](Teacher%20Chats/CNN%20-%20Simulation.md) | Compute convolution, pooling and flattening by hand |
| [RNN simulation](Teacher%20Chats/RNN%20-%20Simulation.md) | Show how the previous state changes a prediction |

[Chapter 6](../06%20-%20Deep%20Learning/Deep%20Learning.md)

## Unit 7 · Classification

| Chat | Use it to practice |
|---|---|
| [Linear models and logistic regression](Teacher%20Chats/Logistic%20Regression.md) | Explain the learned boundary and calculate log loss |
| [LDA and separating hyperplanes](Teacher%20Chats/LDA%20-%20Projection.md) | Build scatter matrices, project points, and set a threshold |
| [SVM formulation](Teacher%20Chats/SVM%20-%20Margin.md) · [Nonlinear SVM](Teacher%20Chats/SVM%20-%20Kernels.md) | Derive margin width, find support vectors, and solve a mapped XOR example |

[Chapter 7](../07%20-%20Classification%20and%20Clustering/Classification%20and%20Clustering.md)


## Later classification classes

| Chat | Use it to practice |
|---|---|
| [KNN](Teacher%20Chats/KNN%20-%20Simulation.md) | Student and fruit predictions, distance ranking and scaling |
| [K-means](Teacher%20Chats/K-means%20-%20Simulation.md) | Eight-point assignments, centroid updates and WCSS |
| [Decision trees](Teacher%20Chats/Decision%20Trees%20-%20Simulation.md) | Categorical counts, information gain and complete ID3 tree |

[Worked calculations](../07%20-%20Classification%20and%20Clustering/Classification%20and%20Clustering.md#74-k-nearest-neighbors)

## Unit 8 · Reinforcement learning

| Chat | Use it to practice |
|---|---|
| [Completed RL lessons](Teacher%20Chats/RL%20-%20Complete%20Lessons.md) | Bandits, MDPs, policy/value iteration, MC prediction/control, first/every visit, TD and SARSA |

The completed chat extends the [earlier RL share](https://chatgpt.com/share/6af9d316-7070-83ee-9c48-d226c2c4b082); the local completed transcript retains the overlapping lessons.

[Checked RL chapter](../08%20-%20Reinforcement%20Learning/Reinforcement%20Learning.md)

### Corrections found during the December Classroom check

- **RL rewarding-loop MDP:** the original final policy/value comparison is inconsistent. With its stated transitions and discount 0.9, the optimal policy is Right at A and Left at B, with values 590/19 and 550/19. The chapter solves and verifies both Bellman maxima.
- **Decision-tree Humidity counts:** the ten displayed records give High (3 Yes, 2 No) and Normal (4 Yes, 1 No). Humidity gain is 0.0348516 bits; Outlook remains the best root.
- **K-means distance tables:** some original distances disagree with the displayed points and centers. The chapter recomputes both complete squared-distance tables; the final centers remain (3, 3.25) and (8.5, 8.25).

The local transcripts preserve source responses; corrections belong in the checked chapter calculations.
