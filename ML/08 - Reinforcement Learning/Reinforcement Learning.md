# Chapter 8. Reinforcement Learning

[Contents](../readme.md)

[Framework and bandits](#81-from-immediate-rewards-to-sequential-decisions) · [Values and Bellman equations](#82-returns-values-and-bellman-equations) · [Learning methods](#83-dynamic-programming-monte-carlo-and-td) · [Policy search and UCT](#84-policy-search-reinforce-and-uct) · [Exercises](#exercises)

## At a glance

| Focus | Core idea | Check before solving |
|---|---|---|
| [**Framework**](#81-from-immediate-rewards-to-sequential-decisions) | An action changes reward and possibly future state. | A contextual bandit has no sequential state-control objective. |
| [**Values**](#82-returns-values-and-bellman-equations) | Return accumulates rewards; value is an expected return. | Keep the reward timing and discount convention explicit. |
| [**Learning**](#83-dynamic-programming-monte-carlo-and-td) | Methods differ in their target and model requirements. | Q-learning uses a greedy target even with exploratory behavior. |
| [**Policy and search**](#84-policy-search-reinforce-and-uct) | Optimize action selection directly or use a search tree. | State whether the policy, value estimate or visit count is updated. |

## 8.1 From immediate rewards to sequential decisions

```text
                 action a_t
          Agent -------------> Environment
            ^                       |
            |                       |
            +-----------------------+
              reward r_(t+1), state s_(t+1)
```

*Read the diagram:* Actions can affect immediate reward and future state. The agent chooses actions; the environment returns outcomes.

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

A **value function** estimates future return. A **model** predicts next states and rewards. Value-based methods learn values and derive actions from them; policy-based methods adjust the action-selection rule directly.

### Immediate decisions and bandits

| Setting | What matters | Example |
|---|---|---|
| Multi-armed bandit | Immediate expected reward of each action | Choose one ad variant. |
| Contextual bandit | Immediate reward conditioned on current context | Choose an ad using page features. |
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

## 8.2 Returns, values, and Bellman equations

An MDP specifies possible states and actions, transition/reward probabilities, and a discount factor $\gamma$. The **Markov property** says that the current state and action contain the information needed to predict the next state and reward; earlier history adds nothing once they are known.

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

Rewards 2 then 4, followed by termination, give $G_0=2+0.5(4)=4$ when $\gamma=0.5$. At the terminal time $T$, set $G_T=0$.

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

From S, Stop pays 2 and terminates. Continue pays 1 and reaches a state currently valued at 4. Let $\gamma=0.9$.

| Action | Immediate reward | Discounted continuation | Backup value |
|---|---:|---:|---:|
| Stop | 2 | 0 | 2 |
| Continue | 1 | $0.9(4)$ | 4.6 |

- **Evaluate a policy:** if it chooses Stop with probability 0.25 and Continue with 0.75, the backup is $0.25(2)+0.75(4.6)=3.95$.
- **Choose the best action:** the optimal backup is $\max(2,4.6)=4.6$.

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

MC uses the reward later observed; TD uses the current estimate of later rewards. Both are sample-based, unlike an exact expectation over a known model.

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
4. **Update:** at $\alpha=0.5$, the new estimate is $2+0.5(2.6)=3.3$.

**Terminal transition:** remove the continuation term; the target is just the final reward. The behavior policy may explore while the update targets greedy behavior, making Q-learning **off-policy**.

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

The log-policy gradient gives the direction that increases the selected action's probability; the return weights its contribution. A baseline depending on the state can reduce variance by replacing $G_t$ with $G_t-b(s_t)$, without changing the expected gradient under the usual assumptions.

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

[← Chapter 7](../07%20-%20Classification/Classification.md) · [Contents](../readme.md)
