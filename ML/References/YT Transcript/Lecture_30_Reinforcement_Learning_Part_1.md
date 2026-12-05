# Lecture 30 · Reinforcement Learning (Part 1)

[Video](https://www.youtube.com/watch?v=Ii9TLN_MfxE&list=PLW5Q_JcFMZa8&index=33) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=Ii9TLN_MfxE>

#### Core Concepts

- **RL Framework & Core Terminology (Module 8)**,:

  - **Agent** (decision maker) interacts with an **Environment** (world) in a **State** $s$, takes an **Action** $a$, receives a **Reward / Penalty** $r$, and transitions to a new state $s'$.

  - **Policy ($\pi$):** Strategy mapping states to actions ($\pi(a \mid s)$),.

  - **Episode:** One complete attempt from initial state to a **Terminal State** (Goal or Obstacle).

  - **Return:** Total accumulated discounted reward.

- **Discount Factor ($\gamma \in [0, 1]$)**: Controls importance of future rewards. $\gamma = 0$ is purely myopic (immediate reward only); $\gamma \to 1$ (e.g., $0.9$) values long-term future rewards heavily.

- **Taxonomy of RL Approaches**: Model-Based vs. Model-Free; **Value-Based** (learns $V(s)$ or $Q(s, a)$, e.g., Q-Learning, Deep Q-Networks \[DQN\] for large state spaces); **Policy-Based** (learns $\pi$ directly); **Actor-Critic** (combines both).

#### Mathematical Formulas & Worked Numericals

- **Q-Learning Update Equation**:

  $$Q(s, a) \leftarrow Q(s, a) + \alpha \Big[ r + \gamma \max_{a'} Q(s', a') - Q(s, a) \Big]$$

  Greedy policy from Q-table: $\pi(s) = \arg\max_a Q(s, a)$.

- **Worked Numerical 1 ($3 \times 3$ Gridworld Paths)**: Start $(0,0)$; actions Up/Down/Left/Right. Rewards: ordinary move $= -1$, Goal $= +10$, Obstacle $= -10$.

  - Path 1 (Right, Right, Obstacle): $(-1) + (-1) + (-10) = \mathbf{-12}$.

  - Path 2 (Right, Down, Down, Goal): $(-1) + (-1) + (-1) + 10 = \mathbf{+7}$.

- **Worked Numerical 2 (Single Q-Table Update)**:

  - Given $Q_{\text{old}}(S_1, \text{Right}) = 0$, $\alpha = 0.5$, $\gamma = 0.9$, $r = -1$, and $\max_{a'} Q(S_2, a') = 8$:

    $$Q_{\text{new}}(S_1, \text{Right}) = 0 + 0.5\big[-1 + 0.9(8) - 0\big] = 0.5(6.2) = \mathbf{3.1}$$

    *Key Insight:* Even though immediate reward $r = -1$ is negative, the action receives a positive Q-value ($3.1$) because it leads to a high-value future state.

#### Instructor Suggestions

- Memorise the **Q-Learning update equation** and the **Bellman equation**; they form the foundation for all subsequent RL lectures,.
