# Lecture 24 · Recursive & Recurrent Nets

[Video](https://www.youtube.com/watch?v=gW2wA3iq3gc&list=PLW5Q_JcFMZa8&index=25) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=gW2wA3iq3gc>

#### Core Concepts

- **Recurrent Neural Network (RNN) Architecture**: Unfolds over time steps $t-1, t, t+1, \dots$ via a **feedback connection** on the hidden layer. Unlike feed-forward networks, the hidden state and output at time $t$ depend on both the **present input** $x_t$ and the **previous hidden state** $h_{t-1}$. All unrolled cells share the same learned weights.

- **Sequence Modelling & Order Sensitivity**,: Bag-of-Words ignores word order (e.g., *"The cat killed the mouse"* vs. *"The mouse killed the cat"*, or *"The food is good, not bad"* vs. *"The food is bad, not good"*). RNNs carry context forward through $h_t$, making them essential for sequence prediction and sentiment analysis.

- **Retention Weight Intuition**,: $W_x$ weights the current input (typically $1.0$ so current information is fully used), while $W_h$ acts as a **retention ratio** (strictly $< 1$, e.g., $0.8$) controlling how much past hidden state is retained versus forgotten to prevent information overflow.

- **Bidirectional RNNs**: Standard left-to-right RNNs cannot use future context; bidirectional RNNs process sequences both left-to-right and right-to-left to infer masked/missing words using both preceding and following context.

- **Vocabulary Scoring & Softmax**: For next-word prediction (e.g., *"Riya drinks a cup of \_\_\_"*), the RNN scores **every token** in the vocabulary and applies Softmax. Valid beverages receive high probabilities (`tea` $43\%$, `coffee` $26\%$, `water`, `milk`, `juice`), while implausible tokens (`book`, `computer`, `pen`) receive negative logits and near-zero probability,.

- **Backpropagation Through Time (BPTT)**: Unrolls the network across time steps, computes loss, and propagates gradients backward through time to update shared weights.

#### Mathematical Formulas & Worked Numericals

- **Hidden State & Output Equations**,:

  $$h_t = \tanh(W_x x_t + W_h h_{t-1} + b_h), \qquad \tanh(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}}$$

  $$y_t = g(W_y h_t + b_y)$$

  where $g(\cdot)$ is Sigmoid (binary classification) or Softmax (multi-class). Initial hidden state $h_0 = 0$.

- **Worked Numerical (Sentiment Analysis: `"good"` vs. `"not good"`)**:

  - Word encodings: `"not"` $\to x = -1$, `"good"` $\to x = +1$ (or $+0.3$); $W_x = 1.0$, $W_h = 0.8$, $h_0 = 0$,.

  - **Case 1 (`"good"` alone):** $h_1 = \tanh(W_x x_1 + W_h \cdot 0 + b_h) \implies$ Sigmoid output $P = 0.64 > 0.5$ (**Positive sentiment**).

  - **Case 2 (`"not good"`):** Step 1 (`"not"`, $x_1 = -1$) produces a negative $h_1$. Step 2 (`"good"`) combines positive $x_2$ with negative $W_h h_1$, pulling $h_2$ negative and dropping the final Sigmoid probability below the $0.5$ threshold (**Negative sentiment**).

#### Instructor Suggestions

- **Module Milestone:** Concludes the Deep Learning module.

- Memorise the two core RNN equations ($h_t$ via $\tanh$ and $y_t$ via Sigmoid/Softmax); numerical simulations directly plug given weights and inputs into these two equations,.
