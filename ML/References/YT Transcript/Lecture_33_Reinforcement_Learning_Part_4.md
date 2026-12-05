# Lecture 33 · Reinforcement Learning (Part 4)

[Video](https://www.youtube.com/watch?v=zocKraDAr5E&list=PLW5Q_JcFMZa8&index=36) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=zocKraDAr5E>

#### Core Concepts

- **Monte Carlo (MC) Methods**,: **Model-free** RL—requires **no prior knowledge** of transition probabilities $P$ or reward models $R$. Learns value estimates strictly by sampling complete **episodes** and averaging observed returns.

- **First-Visit MC vs. Every-Visit MC**:

  - **First-Visit MC:** Averages returns only from the *first* occurrence of state $s$ within each episode (ignores later revisits in the same episode).

  - **Every-Visit MC:** Averages returns from *every* occurrence of state $s$ within each episode.

- **$\epsilon$-Greedy Policy (Monte Carlo Control)**: Balances exploitation and exploration—selects the highest-estimated-Q greedy action with probability $1 - \epsilon$, and a random exploratory action with probability $\epsilon$.

#### Mathematical Formulas & Worked Numericals

- **Recursive Return & MC Value Estimate**,:

  $$G_t = R_{t+1} + \gamma G_{t+1}, \qquad V(s) = \frac{1}{N(s)} \sum_{i=1}^{N(s)} G_i(s)$$

  (Compute $G_t$ **backward** from the terminal state; $N(s)$ is the number of episodes/visits in which state $s$ actually occurred, *not* total episodes.)

- **Worked Numerical 1 (Backward Return Calculation, $\gamma = 0.9$)**:

  - Episode $A \xrightarrow{+2} B \xrightarrow{+3} C \xrightarrow{+5} T$:

    - $G(C) = \mathbf{5}$

    - $G(B) = 3 + 0.9(5) = \mathbf{7.5}$

    - $G(A) = 2 + 0.9(7.5) = \mathbf{8.75}$.

- **Worked Numerical 2 (Multi-Episode First-Visit MC, $\gamma = 1$)**:

  - Episode 1 ($A \xrightarrow{+2} B \xrightarrow{+3} C \xrightarrow{+5} T$): $G(C) = 5, G(B) = 8, G(A) = 10$.

  - Episode 2 ($A \xrightarrow{+1} C \xrightarrow{+6} T$, skips $B$): $G(C) = 6, G(A) = 7$.

  - **Averages:** $V(A) = \frac{10 + 7}{2} = \mathbf{8.5}$, $V(C) = \frac{5 + 6}{2} = \mathbf{5.5}$, $V(B) = \frac{8}{1} = \mathbf{8.0}$ (denominator is $1$ because $B$ was absent in Episode 2),.

- **Worked Numerical 3 (MC Action-Value $Q(s, a)$ Estimation)**: Across 6 episodes from state $A$, 3 Left actions average $Q(A, \text{Left}) = \mathbf{10}$, while 3 Right actions average $Q(A, \text{Right}) = \mathbf{16} \implies$ improved policy selects **Right**.

#### Instructor Suggestions

- **Common Exam Pitfall:** When averaging MC returns across multiple episodes, **never** blindly divide by the total number of episodes; divide strictly by the count of episodes/visits in which that specific state was actually visited.

**Progress Report:** Completed **Lectures 1–33** of 39.

**Next Continuation Point:** **ML Lectures 34–35** and **Revision Sessions 1–4** (final 6 videos).

Continue extracting the final batch (ML Lectures 34–35 and Revision Sessions 1–4)?
