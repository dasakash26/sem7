# Lecture 32 · Reinforcement Learning (Part 3)

[Video](https://www.youtube.com/watch?v=NKoQB1_dels&list=PLW5Q_JcFMZa8&index=35) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=NKoQB1_dels>

#### Core Concepts

- **Dynamic Programming (DP) in RL**,: **Model-based** planning—assumes full prior knowledge of transition probabilities $P(s' \mid s, a)$ and rewards $R(s, a, s')$, solving subproblems via Bellman equations without trial-and-error exploration.

- **Policy Evaluation**,: Computes $V^\pi(s)$ for a fixed policy $\pi$ using the **Bellman Expectation Equation**, either by solving simultaneous linear equations or **iteratively** from $V_0 = 0$.

- **Policy Improvement**: Computes $Q^\pi(s, a)$ for all actions in each state and updates the policy greedily: $\pi'(s) = \arg\max_a Q^\pi(s, a)$.

- **Policy Iteration & LPI Convergence**,: Alternates **Policy Evaluation** and **Policy Improvement** ($\pi_0 \to V^{\pi_0} \to \pi_1 \to V^{\pi_1} \to \dots$). Guaranteed to converge in finite MDPs when $\pi_{k+1} = \pi_k$ (no further value improvement possible).

- **Value Iteration**: Directly applies the **Bellman Optimality Equation** iteratively ($V_{k+1}(s) = \max_a [R + \gamma V_k(s')]$) until values converge.

#### Worked Numericals

- **Worked Numerical 1 (Backward DP — 3 States $S_1, S_2, G$)**: $S_1 \xrightarrow{-1} S_2 \xrightarrow{+10} G$, $\gamma = 0.9$, $V(G) = 0$.

  - $V(S_2) = 10 + 0.9(0) = \mathbf{10}$; $V(S_1) = -1 + 0.9(10) = \mathbf{8}$.

- **Worked Numerical 2 (Complete Policy Iteration & Value Iteration)**,:

  - States $A, B$; actions Left ($L$), Right ($R$); $\gamma = 0.5$. Transitions: $A \xrightarrow{L} A (+2)$, $A \xrightarrow{R} B (+5)$, $B \xrightarrow{L} A (+1)$, $B \xrightarrow{R} B (+3)$.

  - **Init $\pi_0 = (L, L)$:**

    - $V^{\pi_0}(A) = 2 + 0.5 V^{\pi_0}(A) \implies V^{\pi_0}(A) = \mathbf{4}$; $V^{\pi_0}(B) = 1 + 0.5(4) = \mathbf{3}$.

    - Improvement: $Q(A, R) = 5 + 0.5(3) = 6.5 > 4 \implies \pi_1(A) = R$; similarly $\pi_1(B) = R$,.

  - **Iteration 1 $\pi_1 = (R, R)$:**

    - $V^{\pi_1}(B) = 3 + 0.5 V^{\pi_1}(B) \implies V^{\pi_1}(B) = \mathbf{6}$; $V^{\pi_1}(A) = 5 + 0.5(6) = \mathbf{8}$.

    - Improvement: $Q(A, L) = 2 + 0.5(8) = 6 < Q(A, R) = 8$; $Q(B, L) = 1 + 0.5(8) = 5 < Q(B, R) = 6 \implies \pi_2 = (R, R) = \pi_1$.

  - **Converged Optimal Values:** $V^*(A) = \mathbf{8}, V^*(B) = \mathbf{6}$ (Value Iteration from $V_0 = (0, 0)$ converges to the exact same $(8, 6)$).
