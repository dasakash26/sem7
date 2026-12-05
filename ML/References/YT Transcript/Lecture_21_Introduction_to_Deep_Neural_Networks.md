# Lecture 21 · Introduction to Deep Neural Networks

[Video](https://www.youtube.com/watch?v=YPHJEPAgTME&list=PLW5Q_JcFMZa8&index=22) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=YPHJEPAgTME>

#### Core Concepts

- **Deep Feed-Forward Neural Networks (DFFNN / DNN)**: Feed-forward networks with **multiple hidden layers** (dozens to hundreds, vs. 1–2 in traditional FFNNs) and strictly forward data flow (no loops/feedback; adding feedback yields Recurrent Neural Networks).

- **Hierarchical Feature Representation**,:

  - **Initial layers:** Extract simple low-level features (edges, corners).

  - **Middle layers:** Combine simple features into shapes/motifs.

  - **Deeper layers:** Capture high-level semantic content (faces, objects, speech patterns).

- **Perspectives of Deep Learning**: Neural Network (hierarchical depth), Representation Learning (automatic feature discovery without manual rules), Optimisation (minimising loss via backpropagation/gradients), and **Transfer Learning** (fine-tuning pre-trained models on related tasks, e.g., healthy vs. diseased plant leaves).

- **Key Issues / Challenges**: Requirement for massive labelled datasets, data bias, high computational/GPU/electricity costs, long training times, and **Overfitting**.

- **Training vs. Validation vs. Testing Split**:

| Dataset Split | Phase | Weights Updated? | Purpose |
|----|----|----|----|
| **Training Set** (e.g., 7,000 / 10,000) | Model Development | **Yes** | Backpropagate loss to update weights and biases. |
| **Validation Set** (e.g., 1,500 / 10,000) | Model Development | **No** | Evaluate generalisation during development; detect overfitting. |
| **Test Set** (e.g., 1,500 / 10,000) | Post-Finalisation | **No** | Final unbiased evaluation on completely unseen data. |

- **Overfitting Signal**,: Occurs when **training loss continues to decrease** while **validation loss starts increasing**.

- **Epochs and Batch Size**:

  - **Epoch:** One complete forward/backward pass over the entire training dataset.

  - **Batch Size:** Number of training samples processed per group. Increasing batch size decreases the number of batches (e.g., 100 samples with batch size 20 $= 5$ batches; batch size 50 $= 2$ batches).

#### Instructor Suggestions

- Never confuse **Validation** with **Testing**: validation is part of the iterative development loop (even though weights are not updated during the validation pass itself), whereas testing occurs strictly after model finalisation,.
