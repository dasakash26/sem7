# Revision 01 · Markov Chain and Hidden Markov Model

[Video](https://www.youtube.com/watch?v=vVONL8huDuw&list=PLW5Q_JcFMZa8&index=12) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=vVONL8huDuw>

#### Core Concepts & Key Takeaways

- **Consolidated HMM Review**,: Reaffirms the core components—Hidden States, Observations, **Transition Probabilities** (state-to-state changes, e.g., Sunny $\to$ Rainy, or Noun $\to$ Verb in POS tagging), and **Emission Probabilities** (state-to-output mapping, e.g., tagging a specific word with its POS tag).

- **Markov Property ("Do Not Go Too Much Into History")**,: Historical data (e.g., 10 days of weather) is used strictly to build the **Transition Probability Matrix** via pair counting and row normalisation (outgoing probabilities from every state must sum to $1$,). Once built, predicting Day 11 relies solely on Day 10 ($P(q_3 \mid q_1, q_2) = P(q_3 \mid q_2)$).

- **Additional State-Transition Example**: Baby sleep monitoring with states `Asleep` / `Awake` and observations `Quiet` / `Noise`, verifying row-wise outgoing probability sums $= 1$.

#### Instructor Suggestions

- **Exam Strategy:** Always learn HMM via **pair-counting simulations** first before studying joint-distribution chain-rule equations. Everything uploaded to the classroom is sufficient—do not scatter focus across external materials.
