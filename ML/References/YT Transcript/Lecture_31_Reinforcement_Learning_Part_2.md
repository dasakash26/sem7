# Lecture 31 · Reinforcement Learning (Part 2)

[Video](https://www.youtube.com/watch?v=MLYp_iK3-M4&list=PLW5Q_JcFMZa8&index=34) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

#### Core Concepts

- **Markov Decision Process (MDP) 5-Tuple**: Defined by $(S, A, P, R, \gamma)$:

  - $S$: State space; $A$: Action space (available actions may depend on current state).

  - $P(s' \mid s, a)$: Transition probability distribution (sums to $1$ over all next states $s'$; e.g., moving Right from $A$ reaches $B$ with $P = 0.8$ and stays in $A$ with $P = 0.2$).

  - $R(s, a, s')$: Immediate reward function.

  - $\gamma \in [0, 1]$: Discount factor.

- **Markov Property**,: The next state depends **only on the current state and current action**, independent of the prior path/history: $P(S_{t+1} \mid S_t, A_t, S_{t-1}, \dots) = P(S_{t+1} \mid S_t, A_t)$.

- **Deterministic vs. Stochastic Policy**: Deterministic policy $\pi(s) = a$ always selects a fixed action in state $s$; stochastic policy $\pi(a \mid s)$ assigns probabilities over actions.

#### Mathematical Formulas & Worked Numericals

- **Discounted Return**:

  $$G_t = R_{t+1} + \gamma R_{t+2} + \gamma^2 R_{t+3} + \dots$$

- **Bellman Optimality Equation**:

  $$V^*(s) = \max_{a} \sum_{s'} P(s' \mid s, a)\big[ R(s, a, s') + \gamma V^*(s') \big]$$

- **Worked Numerical (Bellman Optimality on 2-State MDP $A, B$ + Terminal $T$)**,:

  - $\gamma = 0.9$, $V(T) = 0$. Transitions: $A \xrightarrow{\text{Left}} A$ ($r = +2$); $A \xrightarrow{\text{Right}} B$ ($r = +5$); $B \xrightarrow{\text{Left}} A$ ($r = +1$); $B \xrightarrow{\text{Right}} T$ ($r = +10$).

  - **Evaluating Left vs. Right:** If $B$ chooses Right ($V(B) = 10$), then $Q(A, \text{Right}) = 5 + 0.9(10) = 14$. However, staying in $A$ via Left satisfies:

    $$V(A) = 2 + 0.9 V(A) \implies 0.1 V(A) = 2 \implies V^*(A) = \mathbf{20}$$

  - Re-evaluating $B$: $Q(B, \text{Left}) = 1 + 0.9(20) = \mathbf{19} > Q(B, \text{Right}) = 10 \implies V^*(B) = \mathbf{19}$.

  - **Optimal Policy:** $\pi^*(A) = \mathbf{\text{Left}}$, $\pi^*(B) = \mathbf{\text{Left}}$. Demonstrates that lower immediate reward ($+2$ vs. $+5$) can yield superior long-term discounted return.
