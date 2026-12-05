# Lecture 35 · Reinforcement Learning (Part 6)

[Video](https://www.youtube.com/watch?v=KdusztqBAkU&list=PLW5Q_JcFMZa8&index=38) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=KdusztqBAkU>

#### Core Concepts

- **Exploration vs. Exploitation**,: **Exploration** tries different actions to discover their reward distributions; **Exploitation** selects the action currently believed to be optimal. Exploration must precede exploitation.

- **Multi-Armed Bandit (MAB) & Bandit Optimality**,: A simplified, **stateless** RL setting (e.g., $K$ casino slot machines where pulling an arm does not change the environment state). The objective is to maximise cumulative expected reward (equivalently, minimise **Cumulative Regret**).

- **$\epsilon$-Greedy Strategy**: With probability $\epsilon$ (e.g., $0.10$), selects a random arm to explore; with probability $1 - \epsilon$ ($0.90$), exploits the highest-estimated-reward arm.

- **Contextual Bandits**: Extends MAB by providing **contextual information** $x_t$ before action selection (e.g., online ad recommendation using visitor age group, browsing interest, and purchase history to pick between mobile phone, laptop, or sports shoe ads,).

- **Policy Gradient Methods & REINFORCE Algorithm**,: Parameterise the policy directly as $\pi_\theta(a \mid s)$ and update $\theta$ via gradient ascent to maximise expected return $J(\theta)$. **REINFORCE** (Ronald Williams) is a Monte Carlo policy gradient algorithm that updates $\theta$ using completed episode returns $G_t$.

#### Mathematical Formulas & Worked Numericals

- **MAB Action-Value Estimate & Regret**,:

  $$Q(a) = \frac{\sum \text{Rewards from } a}{N(a)}, \qquad \text{Regret} = T \cdot (Q^* - Q_{\text{selected}})$$

- **Worked Numerical 1 (3-Slot MAB)**: Reward $= 10$ on win, $0$ on loss. Win probabilities: $A = 0.2$, $B = 0.5$, $C = 0.8$:

  - $Q(A) = 0.2(10) + 0.8(0) = \mathbf{2}$, $Q(B) = 0.5(10) = \mathbf{5}$, $Q(C) = 0.8(10) = \mathbf{8} \implies a^* = \mathbf{C}$.

  - **Regret Example:** If optimal reward is $8$, selected action yields $5$, over $10$ decisions: $\text{Regret} = 10 \times (8 - 5) = \mathbf{30}$.

- **REINFORCE Policy Gradient Update**:

  $$\theta \leftarrow \theta + \alpha \, G_t \, \nabla_\theta \log \pi_\theta(A_t \mid S_t)$$

  Initialised at $\theta = 0$ ($\pi(\text{Right}) = \pi(\text{Left}) = 0.5$); after completing an episode with positive return $G_t$ from Right, $\theta$ increases, raising $\pi(\text{Right})$ and lowering $\pi(\text{Left})$.
