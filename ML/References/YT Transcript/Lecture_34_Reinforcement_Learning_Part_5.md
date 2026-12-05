# Lecture 34 · Reinforcement Learning (Part 5)

[Video](https://www.youtube.com/watch?v=GInneuharzs&list=PLW5Q_JcFMZa8&index=37) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=GInneuharzs>

#### Core Concepts

- **Temporal Difference (TD) Learning**: A **model-free**, **online** reinforcement learning method that updates state-value estimates **immediately after each transition** rather than waiting for an episode to terminate,.

- **Why TD Combines Monte Carlo (MC) and Dynamic Programming (DP)**,:

  - **From MC:** Learns directly from sampled episodes/experiences without needing transition probabilities $P(s' \mid s, a)$ (model-free).

  - **From DP:** Uses **Bootstrapping**—updates the current state's estimate $V(S_t)$ using the existing estimated value of the next state $V(S_{t+1})$.

- **TD(0) Components**,:

  - **TD Target:** $R_{t+1} + \gamma V(S_{t+1})$.

  - **TD Error ($\delta_t$):** Difference between the TD Target and the current estimate $V(S_t)$.

- **Action-Value TD Algorithms**,: Extending TD updates to $Q(S_t, A_t)$ yields **SARSA** and **Q-Learning**.

#### Mathematical Formulas & Worked Numericals

- **TD(0) Update Rule**,:

  $$\delta_t = \underbrace{R_{t+1} + \gamma V(S_{t+1})}_{\text{TD Target}} - V(S_t), \qquad V(S_t) \leftarrow V(S_t) + \alpha \, \delta_t$$

- **Worked Numerical 1 (2-Episode TD(0) Trace — States $A, B, C, T$)**:

  - Transitions & rewards: $A \xrightarrow{+2} B \xrightarrow{+3} C \xrightarrow{+10} T$; $\alpha = 0.5$, $\gamma = 0.9$; initial $V(A) = V(B) = V(C) = V(T) = 0$.

  - **Episode 1:**

    - $A \to B$: Target $= 2 + 0.9(0) = 2$; $\delta = 2 - 0 = 2 \implies V(A) = 0 + 0.5(2) = \mathbf{1.0}$.

    - $B \to C$: Target $= 3 + 0.9(0) = 3$; $\delta = 3 \implies V(B) = 0 + 0.5(3) = \mathbf{1.5}$.

    - $C \to T$: Target $= 10 + 0.9(0) = 10$; $\delta = 10 \implies V(C) = 0 + 0.5(10) = \mathbf{5.0}$.

  - **Episode 2 (Same Path, Using Updated Values):**

    - $A \to B$: Target $= 2 + 0.9(1.5) = 3.35$; $\delta = 3.35 - 1.0 = 2.35 \implies V(A) = 1.0 + 0.5(2.35) = \mathbf{2.175}$ (transcript states $2.75$).

    - $B \to C$: Target $= 3 + 0.9(5.0) = 7.5$; $\delta = 7.5 - 1.5 = 6.0 \implies V(B) = 1.5 + 0.5(6.0) = \mathbf{4.5}$.

    - $C \to T$: Target $= 10 + 0.9(0) = 10$; $\delta = 10 - 5.0 = 5.0 \implies V(C) = 5.0 + 0.5(5.0) = \mathbf{7.5}$.

- **Worked Numerical 2 (Single-Step TD Error)**: Given $V(A) = 4$, $V(B) = 6$, $r = 3$, $\gamma = 0.9$, $\alpha = 0.2$: Target $= 3 + 0.9(6) = 8.4$; $\delta = 8.4 - 4 = 4.4 \implies V_{\text{new}}(A) = 4 + 0.2(4.4) = \mathbf{4.88}$.
