# Chapter 8. Reinforcement Learning

[Contents](../readme.md)

[[#8.1 From immediate rewards to sequential decisions|Framework and bandits]] · [[#8.2 Returns, values, and Bellman equations|Values and Bellman equations]] · [[#8.3 Dynamic programming, Monte Carlo, and TD|Learning methods]] · [[#8.4 Policy search, REINFORCE, and UCT|Policy search and UCT]] · [[#Exercises]]

## 8.1 From immediate rewards to sequential decisions

```text
                 action a_t
          Agent -------------> Environment
            ^                       |
            |                       |
            +-----------------------+
              reward r_(t+1), state s_(t+1)
```

A robot must reach a goal while avoiding obstacles. It is not given the correct move for every position; it tries actions and receives feedback. **Reinforcement learning** learns how to act from that interaction.

| Component | Meaning | Navigation example |
|---|---|---|
| Agent | Decision maker | Robot |
| Environment | System it interacts with | Grid and movement rules |
| State | Information used to make the next decision | Current position |
| Action | Available choice | Up, down, left or right |
| Reward | Immediate feedback | Goal +10; ordinary move −1 |
| Policy | Rule or distribution for choosing actions | Move right from the start |
| Episode | One interaction sequence until termination | Start to goal or failure |
| Return | Accumulated reward, possibly discounted | Value of the whole route |

**Grid-world route.**

![Agent and environment exchanging actions, rewards and states beside a grid-world route.](../Figures/rl-interaction-grid.svg)

*An action changes what happens next. The route has three ordinary moves and a final goal move, giving an undiscounted return of 7.*

### Types of RL and what is learned

These distinctions answer different questions and can overlap.

| Distinction | Mechanism and use |
|---|---|
| Model-based / model-free | A model-based method predicts transitions and rewards to plan; a model-free method learns values or a policy directly from experience. A model can be supplied or learned. |
| Value-based / policy-based | Value-based methods estimate returns and derive action choices; policy-based methods optimize the action distribution itself. |
| Actor–critic | An actor selects actions using a learned policy; a critic estimates value and supplies a learning signal, often the TD error. This allows policy updates before a complete episode ends. |
| On-policy / off-policy | On-policy learning evaluates or improves the policy generating the data. Off-policy learning targets a policy that can differ from the behavior producing the data. |
| Tabular / deep | A table stores separate estimates for discrete states/actions; deep RL approximates a value or policy with a neural network when a table is impractical. A DQN estimates action values. |
| Online / offline | Online learning collects new interactions; offline RL learns from an existing dataset and must handle poor coverage of actions. |
| Episodic / continuing | Episodic tasks terminate; continuing tasks have no natural endpoint and need an appropriate discounted or average-reward objective. |

### Immediate decisions and bandits

| Setting | What matters | Example |
|---|---|---|
| Multi-armed bandit | Immediate expected reward of each action | Choose one ad variant. |
| Contextual bandit | Immediate reward conditioned on current context. Actions are evaluated for their immediate payoff. | Choose an ad using page features. |
| Markov decision process (MDP) | Actions affect future states and rewards | Choose a route to a goal. |

A bandit receives feedback only for the selected action. **Exploration** gathers information about uncertain actions; **exploitation** uses the action currently estimated best. A greedy action is best under current estimates and may differ from the truly best arm.

**Sample-average estimate.** After observing reward $r$ for action $a$,

$$
Q(a)\leftarrow Q(a)+\frac{r-Q(a)}{N(a)}.
$$

Here $N(a)$ includes the new observation. The update equals the old total plus the new reward, divided by the new count; it calculates the mean without storing all past rewards.

**Worked sample average.**

> **Question**
>
> Three rewards for an action averaged 4. Its fourth reward is 8. Find the updated sample-average estimate.

**Solution**

The count becomes 4, so $Q'=4+(8-4)/4=5$.

**Result:** the new estimate is 5.

| Strategy | Decision rule |
|---|---|
| Greedy | Always choose an action with the largest estimated reward. |
| $\epsilon$-greedy | Explore randomly with probability $\epsilon$; otherwise choose greedily. |
| UCB | Add an uncertainty bonus, such as $c\sqrt{\ln t/N(a)}$, to the estimated reward. Try every arm before using the formula. |

**Optimality and regret.** For stationary known reward means, the optimal arm has the largest mean. When means are unknown, exploration helps identify it. Regret compares expected accumulated reward with always selecting the true best arm. A contextual bandit learns a context-dependent reward estimate $Q(x,a)$, observing only the chosen action's outcome.

### Worked bandit means and regret

> **Question**
>
> Arms A, B and C pay 10 on success and 0 otherwise, with success probabilities 0.2, 0.5 and 0.8. Find their expected rewards and the best arm. Calculate expected regret if B is selected ten times. Five observed rewards for A are $0,10,0,0,10$; estimate its mean from these samples.

**Solution**

The expected reward is success probability times 10, giving means $2,5,8$. C is best. Choosing B sacrifices $8-5=3$ in expectation per choice, so ten choices give regret $10(3)=30$. The observed sample mean of A is $20/5=4$; finite samples need not equal its true mean 2.

**Result:** true means $(2,5,8)$; best arm C; expected regret 30; sample estimate for A 4.

For a unique greedy arm among $K$ arms, uniform exploration in $\epsilon$-greedy chooses that arm with probability $1-\epsilon+\epsilon/K$, since exploration can select it too. Non-greedy arms each have probability $\epsilon/K$.

## 8.2 Returns, values, and Bellman equations

An MDP specifies states, actions, transition and reward probabilities, and a discount factor $\gamma$. For example, a robot's position can be its state if that position and the chosen move determine the probabilities of the next position and reward. If the battery level also affects movement, include it in the state. This is the **Markov property**: the stated information and action suffice to predict the distribution of the next outcome. A deterministic policy chooses one action per state. A stochastic policy specifies the chances of each action.

### Return and discounting

Immediate reward can be misleading: a move away from the goal may help avoid an obstacle. Return evaluates the sequence rather than the next reward alone:

$$
G_t=r_{t+1}+\gamma r_{t+2}+\gamma^2r_{t+3}+\cdots
=r_{t+1}+\gamma G_{t+1}.
$$

- **$\gamma=0$:** only the immediate reward matters.
- **$0<\gamma<1$:** later rewards contribute less, and bounded infinite-horizon returns remain finite.
- **$\gamma=1$:** no discounting; an episodic return still needs suitable termination and finiteness assumptions.
- **Terminal state:** no further rewards, so its continuation value is zero.

**Worked return.**

> **Question**
>
> An episode pays rewards 2 then 4 and terminates. With $\gamma=0.5$, find $G_0$.

**Solution**

At the terminal time $T$, set $G_T=0$. Work backward: the last return is 4, then $G_0=2+0.5(4)=4$.

**Result:** $G_0=4$.

### State values and action values

| Quantity | Question | Definition |
|---|---|---|
| $V^\pi(s)$ | How much return is expected from this state under policy $\pi$? | $\mathbb E_\pi[G_t\mid s_t=s]$ |
| $Q^\pi(s,a)$ | How much is expected if this action is taken first, then $\pi$ is followed? | $\mathbb E_\pi[G_t\mid s_t=s,a_t=a]$ |

A value averages over possible future outcomes; it is not necessarily the return of one episode. For a known policy, $V^\pi(s)=\sum_a\pi(a\mid s)Q^\pi(s,a)$.

### Why Bellman equations work

Split future return into **one immediate reward plus the value of the remaining journey**. Averaging this decomposition over actions and outcomes gives the Bellman expectation backup:

$$
(L^\pi V)(s)=\sum_a\pi(a\mid s)
\sum_{s',r}p(s',r\mid s,a)[r+\gamma V(s')].
$$

Here $L^\pi$ names the backup operation; it is not a training loss. The true policy value is a fixed point, $V^\pi=L^\pi V^\pi$: applying the backup leaves it unchanged.

**Worked backup.**

> **Question**
>
> From state S, Stop pays 2 and terminates; Continue pays 1 and reaches a state currently valued at 4. Let $\gamma=0.9$. Find each action’s backup, the policy backup for probabilities (Stop 0.25, Continue 0.75), and the optimal backup.

**Solution**

| Action | Immediate reward | Discounted continuation | Backup value |
|---|---:|---:|---:|
| Stop | 2 | 0 | 2 |
| Continue | 1 | $0.9(4)$ | 4.6 |

The policy-weighted backup is $0.25(2)+0.75(4.6)=3.95$. Compare the two action values to choose an action.
**Result.** The policy backup is 3.95. The optimal backup is 4.6, from Continue.

The optimal Bellman operator therefore replaces the policy average with a maximum:

$$
(L^*V)(s)=\max_a\sum_{s',r}p(s',r\mid s,a)[r+\gamma V(s')].
$$

**Convergence.** For bounded rewards and $0\le\gamma<1$, each operator contracts the largest difference between two candidate value functions by at most $\gamma$. Repeated backups converge to a unique fixed point. One backup uses current successor estimates; it is not by itself a complete solution of the MDP.

## 8.3 Dynamic programming, Monte Carlo, and TD

**Dynamic programming** computes backups using a known transition/reward model. When that model is unavailable, experience supplies sampled transitions or episodes instead.

| Method | Target or operation | Needs model? | Wait for episode end? |
|---|---|---|---|
| Policy iteration | Evaluate the current policy, then improve it greedily | Yes | No |
| Value iteration | Repeatedly apply the optimal Bellman backup | Yes | No |
| Monte Carlo (MC) | Actual sampled return $G_t$ | No | Yes |
| TD(0) | $r+\gamma V(s')$ | No | No |
| Q-learning | $r+\gamma\max_{a'}Q(s',a')$ | No | No |

### Policy iteration versus value iteration

1. **Policy iteration:** evaluate $V^\pi$, calculate the expected return of each available first action, and choose a greedy action in every state. Repeat evaluation and improvement until the policy stabilizes.
2. **Value iteration:** repeatedly update values with a maximum over actions. Extract a greedy policy from the resulting values.

For the two-action example, a Continue successor value of 4 gives a value-iteration backup of 4.6. If that estimate falls to 1, Continue gives $1+0.9=1.9$, so Stop becomes best at 2.

### Worked policy iteration and value iteration

> **Question**
>
> A deterministic continuing MDP has transitions A–Left→A with reward 2, A–Right→B with reward 5, B–Left→A with reward 1, and B–Right→B with reward 3. Let $\gamma=0.5$. Starting with Left in both states, perform policy iteration. Also show synchronous value iteration from zero.

**Solution**

**1. Evaluate the initial policy.** Solve $V(A)=2+0.5V(A)$, giving $V(A)=4$; then $V(B)=1+0.5(4)=3$.

**2. Improve it.** In A, Left gives 4 and Right gives $5+0.5(3)=6.5$. In B, Left gives 3 and Right gives $3+0.5(3)=4.5$. Choose Right in both states.

**3. Evaluate and check again.** Now $V(B)=3+0.5V(B)=6$ and $V(A)=5+0.5(6)=8$. At these values, the action comparisons are A: Left 6 versus Right 8; B: Left 5 versus Right 6. The policy remains unchanged.

For **synchronous value iteration**, use only the preceding row for every backup:

| Sweep | $V(A)$ | $V(B)$ |
|---:|---:|---:|
| 0 | 0 | 0 |
| 1 | $\max(2,5)=5$ | $\max(1,3)=3$ |
| 2 | $\max(4.5,6.5)=6.5$ | $\max(3.5,4.5)=4.5$ |
| 3 | 7.25 | 5.25 |
| 4 | 7.625 | 5.625 |

**Result:** both methods produce Right in both states, with limiting values $(8,6)$. Policy iteration evaluates a policy before improving it; value iteration interleaves optimal backups. For a finite discounted MDP, policy improvement cannot reduce value. With exact evaluation and consistent tie handling, policy iteration reaches an optimal policy.

### Worked discounted MDP with a rewarding loop

> **Question**
>
> A–Left→A pays 2; A–Right→B pays 5; B–Left→A pays 1; B–Right→T pays 10 and terminates. All transitions are deterministic and $\gamma=0.9$. Find the optimal values and policy, allowing the agent to continue indefinitely.

**Solution**

Candidate Left in both states gives $V(A)=2+0.9V(A)=20$ and $V(B)=1+0.9(20)=19$. Verify every alternative using these same continuation values:

| State | Left backup | Right backup | Best |
|---|---:|---:|---|
| A | $2+0.9(20)=20$ | $5+0.9(19)=22.1$ | Right |
| B | $1+0.9(20)=19$ | 10 | Left |

The candidate fails at A. Instead choose Right at A and Left at B. Then $V(A)=5+0.9V(B)$ and $V(B)=1+0.9V(A)$, so $0.19V(A)=5.9$.

| State | Left backup | Right backup | Best |
|---|---:|---:|---|
| A | $2+0.9(590/19)=566/19$ | $5+0.9(550/19)=590/19$ | Right |
| B | $1+0.9(590/19)=550/19$ | 10 | Left |

**Result:** $V^*(A)=590/19\approx31.0526$, $V^*(B)=550/19\approx28.9474$; choose Right at A and Left at B. The reward-maximizing policy loops A→B→A instead of terminating. If reaching the goal is compulsory, that constraint must be part of the task formulation.

### Learning from a target

```text
Value-learning target
|
+-- DP -----------> expected backup using the model
+-- Monte Carlo --> completed sampled return
+-- TD -----------> reward + bootstrapped next value
```

*Read the diagram:* Monte Carlo does not bootstrap its target; DP and TD use different kinds of backups.

Both MC and TD prediction adjust an old estimate toward a target:

$$
V(s)\leftarrow V(s)+\alpha[\text{target}-V(s)].
$$

The term in brackets is a prediction error; learning rate $\alpha$ controls how much of it is corrected. **Bootstrapping** means that the target itself contains a current learned estimate. TD bootstraps; ordinary episodic MC uses the completed return.

**Same episode, different targets.**

> **Question**
>
> Rewards are 1 then 4, followed by termination. Let $\gamma=0.9$, $V(s)=2$, $V(s\prime)=3$ and $\alpha=0.5$. Find the first-state target and updated value using MC and TD(0).

**Solution**

| Method | Target for the first state | Updated value |
|---|---|---:|
| MC | $1+0.9(4)=4.6$ after the episode | $2+0.5(4.6-2)=3.3$ |
| TD(0) | $1+0.9(3)=3.7$ after one transition | $2+0.5(3.7-2)=2.85$ |

**Result:** MC updates the value to $3.3$ after observing the rest of the episode. TD(0) updates it to $2.85$ after one transition, using the current successor estimate.

### Monte Carlo prediction and control

After a complete episode, calculate returns backward with $G_t=r_{t+1}+\gamma G_{t+1}$. Average the returns observed for each state to estimate its value. An incremental sample mean uses $V(s)\leftarrow V(s)+[G-V(s)]/N(s)$, where $N(s)$ counts included returns after adding the new one.

- **First-visit MC:** include only the return after the first occurrence of a state in each episode.
- **Every-visit MC:** include a return after every occurrence. Visits within an episode are correlated; they are not independent episodes.
- **MC control:** estimate $Q(s,a)$ from returns following state–action visits, then improve the policy toward high-Q actions while retaining exploration. A purely greedy policy can leave useful actions untried.

**Worked repeated-state episode**

> **Question**
>
> The episode is A→B→A→C→T, with rewards $2,3,4,10$ and $\gamma=1$. With no earlier samples, calculate the first-visit and every-visit MC estimates of A.

**Solution**

The first A has return $2+3+4+10=19$; the later A has return $4+10=14$. First-visit includes only 19; every-visit averages both returns.

**Result:** first-visit $V(A)=19$; every-visit $V(A)=(19+14)/2=16.5$.

**Worked MC estimates across episodes**

> **Question**
>
> Use first-visit MC with $\gamma=1$ on: (1) A→B→C→T with rewards $(2,3,5)$; (2) A→C→T with rewards $(1,6)$; (3) B→C→T with rewards $(4,2)$. Calculate the final state estimates.

**Solution**

| Episode | Return from A | Return from B | Return from C |
|---:|---:|---:|---:|
| 1 | $2+3+5=10$ | $3+5=8$ | 5 |
| 2 | $1+6=7$ | Not visited | 6 |
| 3 | Not visited | $4+2=6$ | 2 |

Average only episodes visiting the state; a missing visit contributes no sample.

**Result:** $V(A)=17/2=8.5$, $V(B)=14/2=7$, $V(C)=13/3\approx4.3333$.

### Worked TD(0) across two episodes

> **Question**
>
> Repeat A→B→C→T twice, with rewards $(2,3,10)$, $\alpha=0.5$, $\gamma=0.9$ and all initial values zero. Update online in travel order. Find values after each episode and the true values of this deterministic chain.

**Solution**

Use the successor estimate available when each transition occurs. Later updates in an episode do not retroactively change earlier ones.

| Episode | State | TD target | Updated value |
|---:|---|---|---|
| 1 | A | $2+0.9(0)=2$ | $0+0.5(2)=1$ |
| 1 | B | $3+0.9(0)=3$ | 1.5 |
| 1 | C | $10+0=10$ | 5 |
| 2 | A | $2+0.9(1.5)=3.35$ | $1+0.5(3.35-1)=2.175$ |
| 2 | B | $3+0.9(5)=7.5$ | $1.5+0.5(7.5-1.5)=4.5$ |
| 2 | C | 10 | $5+0.5(10-5)=7.5$ |

**Result:** after episode 1, $(V(A),V(B),V(C))=(1,1.5,5)$; after episode 2, $(2.175,4.5,7.5)$. The true values are $V(C)=10$, $V(B)=3+0.9(10)=12$, $V(A)=2+0.9(12)=12.8$. Reward information travels backward through estimates over repeated episodes.

MC targets can have high variance because they include many sampled future rewards. TD can learn sooner and often has lower target variance, but inaccurate successor values introduce bootstrap error. Neither method automatically succeeds without suitable state coverage and learning-rate assumptions.

### Q-learning

Q-learning learns the value of taking an action and then behaving greedily:

$$
Q(s,a)\leftarrow Q(s,a)+\alpha\left[r+\gamma\max_{a'}Q(s',a')-Q(s,a)\right].
$$

**Q-learning loop:** choose an action (often with exploration), observe reward and next state, form the reward-plus-best-next-value target, update the selected $Q(s,a)$, and continue. The bracketed term is **target − current estimate**. Its sign decides whether that action's value rises or falls.

**Worked update**

> **Question**
>
> Given $Q(s,a)=2$, reward 1, best next-action value 4, $\gamma=0.9$ and $\alpha=0.5$, calculate the Q-learning target, error and updated value. The next state is nonterminal.

**Solution**

1. **Current estimate:** $Q(s,a)=2$.
2. **Target:** reward 1 plus $0.9$ times the best next value 4 gives 4.6.
3. **Error:** $4.6-2=2.6$.
**Result:** The target is $4.6$, the error is $2.6$, and the new estimate is $2+0.5(2.6)=3.3$.

**Terminal transition:** remove the continuation term; the target is just the final reward. The behavior policy may explore while the update targets greedy behavior, making Q-learning **off-policy**.

### SARSA versus Q-learning

**SARSA** is on-policy TD control: its target uses the next action $a'$ actually selected by the current policy, including exploration:

$$
Q(s,a)\leftarrow Q(s,a)+\alpha[r+\gamma Q(s',a')-Q(s,a)].
$$

The name records the sampled sequence **state, action, reward, next state, next action**. Q-learning instead uses the largest next-state action value. If the next state has action values 8 and 4 but exploration selects the action valued at 4, SARSA bootstraps from 4; Q-learning bootstraps from 8. Both omit continuation when the next state is terminal.

### Off-policy Monte Carlo

A behavior policy $b$ generates trajectories; a different target policy $\pi$ is evaluated. **Importance sampling** corrects for the changed action probabilities:

$$
\rho_t=\prod_{k=t}^{T-1}\frac{\pi(a_k\mid s_k)}{b(a_k\mid s_k)}.
$$

For action-probability ratios $0.8/0.4$ and $0.5/0.5$, the trajectory weight is 2. Behavior must assign positive probability to actions the target might choose; otherwise the required experience cannot be sampled.

**Worked importance-sampling estimates.**

> **Question**
>
> Two sampled returns are 4 and 2, with importance weights 2 and 1. Calculate the ordinary and weighted importance-sampling estimates.

**Solution**

| Estimate from $m$ sampled returns | Formula | Returns $(4,2)$, weights $(2,1)$ |
|---|---|---:|
| Ordinary importance sampling | $\frac1m\sum_i\rho_iG_i$ | 5 |
| Weighted importance sampling | $\sum_i\rho_iG_i/\sum_i\rho_i$ | $10/3$ |

**Result:** Both numerators are $2(4)+1(2)=10$. The ordinary estimate divides by the sample count 2 to give $5$. The weighted estimate divides by the total weight 3 to give $10/3$.

The weighted denominator must be positive. Long products can create high variance, so a few trajectories may dominate an estimate.

## 8.4 Policy search, REINFORCE, and UCT

### Direct policy search

Value methods learn how good actions are and derive a policy. **Policy search** instead adjusts parameters of the action distribution itself. A stochastic policy can preserve exploration and can represent preferences over many possible actions.

**REINFORCE procedure**

1. Sample an episode with the current policy.
2. Calculate the return $G_t$ following each action.
3. Adjust the policy toward sampled actions with better returns.

For expected discounted return from the start state, the contribution from step $t$ is

$$
\Delta\theta_t=\alpha\gamma^tG_t\nabla_\theta\log\pi_\theta(a_t\mid s_t).
$$

The log-policy gradient describes how to increase the selected action's probability. The return tells the update how strongly to move in that direction. A state-dependent baseline $b(s_t)$ lets the update use $G_t-b(s_t)$, the return above or below a reference for that state. This can reduce variance while preserving the expected gradient.

**Small policy update.**

> **Question**
>
> Action 1 has probability $p=\sigma(\theta)$ with $\theta=0$. It is sampled at step 0 and returns 4. Use REINFORCE with learning rate 0.1 and no baseline. Find the new $\theta$ and action probability.

**Solution**

1. **Initial probability:** $p=\sigma(0)=0.5$.
2. **Log-probability gradient:** $\partial\log p/\partial\theta=1-p=0.5$.
3. **Update:** $\theta'=0+0.1(4)(0.5)=0.2$.

**Result:** $p'=\sigma(0.2)\approx0.5498$; the rewarded action becomes more likely.

### UCT and tree search

**Upper Confidence bounds applied to Trees (UCT)** balances promising actions against uncertain ones during simulated search. Each child represents a possible continuation; rollouts estimate the return from exploring it.

$$
\text{score}_i=\bar G_i+c\sqrt{\frac{\ln N}{n_i}}.
$$

| Term | Function |
|---|---|
| Mean rollout return $\bar G_i$ | Exploit promising continuations. |
| Exploration bonus | Favor less-visited children. |
| Constant $c$ | Control exploration strength. |

Here $N$ counts visits to the parent and $n_i$ visits to child $i$. Try unvisited children first. A less-visited child gets a larger exploration bonus: with other terms fixed, 4 visits gives twice the bonus of 16 visits.

```text
Select a child -> Expand -> Simulate a rollout -> Back up return
      ^                                                |
      `------------ repeat with updated counts --------'
```

| UCT step | Operation |
|---|---|
| Select | Follow children with large mean-return-plus-exploration scores. |
| Expand | Add an unexplored continuation when possible. |
| Simulate | Roll out a continuation to obtain a sampled return. |
| Back up | Update visit counts and average returns along the selected path. |

UCT requires a way to simulate future states. Its backup here averages rollout returns; it is not the Q-learning maximum-target update.

### Choosing a method

| Available feedback or structure | Starting point |
|---|---|
| One decision with immediate reward | Bandit or contextual bandit |
| Known transition and reward model | Dynamic programming or model-based search |
| Completed episodes available | MC prediction or REINFORCE |
| Learn after each sampled transition | TD prediction or Q-learning |

## Exercises

- **8A.** Contrast value iteration and policy iteration. Repeat the two-action backup when the continuation state's value falls from 4 to 1.
- **8B.** Update $Q(s,a)=1$ after reward 2 with $\gamma=0.9$, best next Q-value 3 and $\alpha=0.25$. Repeat with a terminal next state.
- **8C.** Compare MC and TD targets. Explain how UCT selects a child and updates the tree.
- **8D.** For rewards $-1,-1,10$ and $\gamma=0.9$, calculate the return before the first reward.
- **8E.** Recompute the ordinary and weighted importance-sampling estimates for returns $(4,2)$ and weights $(2,1)$.
- **8F.** Reproduce the one-step REINFORCE example and explain why action 1 becomes more likely.

## Answers

| Exercise | Answer |
|---|---|
| 8A | Policy iteration alternates evaluation and improvement; value iteration uses optimal backups. Continue gives 1.9, so choose Stop at 2. |
| 8B | Nonterminal target 4.7 and updated value 1.925; terminal target 2 and updated value 1.25. |
| 8C | MC uses a completed return; TD bootstraps from the next estimate. UCT selects using mean return plus exploration bonus and backs up sampled returns. |
| 8D | $-1+0.9(-1)+0.9^2(10)=6.2$. |
| 8E | Ordinary estimate 5; weighted estimate $10/3$. |
| 8F | $\theta'=0.2$ and $p'=\sigma(0.2)\approx0.5498$. The positive return weights a gradient increasing the sampled action's log-probability. |

---

[← Chapter 7](../07%20-%20Classification%20and%20Clustering/Classification%20and%20Clustering.md) · [Contents](../readme.md)

## Sources

- [Completed teacher-shared RL lessons](../References/Teacher%20Chats/RL%20-%20Complete%20Lessons.md)
- [[ML/References/Syllabus#8. Reinforcement Learning|Syllabus map]]
