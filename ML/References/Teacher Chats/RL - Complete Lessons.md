# Reinforcement Learning — Complete Teacher Chat

[Original teacher-shared chat](https://chatgpt.com/share/6b09884b-fd60-83e8-a883-841e885cd0da)

Captured 5 December 2026 from the rendered shared page. Text and available equations are preserved; image descriptions and interactive output may differ. Original responses can contain errors; use the checked calculations in the main chapter.

---

## Teacher prompt

Explain reinforcement learning step by step.

## ChatGPT response

# Reinforcement Learning (RL) – Step-by-Step Explanation

Reinforcement Learning (RL) is a branch of Machine Learning in which an intelligent agent learns how to make decisions by interacting with an environment and receiving rewards or penalties for its actions.

Unlike supervised learning, where we provide the model with input data and correct output labels, in reinforcement learning, we do not directly tell the agent which action is correct.

Instead, the agent:

- Observes the environment.

- Takes an action.

- Receives a reward or penalty.

- Observes the new state of the environment.

- Learns from its experience.

- Gradually improves its decision-making strategy.

Let's understand the complete working principle through a practical simulation.

## 1. Basic components of Reinforcement Learning

There are five important components.

[Image: Reinforcement learning for AI engineers: How RL works, core trade-offs, and when not to use it | by Dave Davies | May, 2026 | Medium]


[medium.com](https://medium.com/%40online-inference/reinforcement-learning-for-ai-engineers-how-rl-works-core-trade-offs-and-when-not-to-use-it-b85cc601283f?utm_source=chatgpt.com)

| Component | Meaning |
| --- | --- |
| Agent | The learner or decision-maker |
| Environment | The world in which the agent operates |
| State (S) | Current situation of the environment |
| Action (A) | Decision taken by the agent |
| Reward (R) | Feedback received after taking an action |

Example: Training a robot to reach a destination

Suppose we have a robot inside a room. Its objective is to reach a particular destination.

- Agent: Robot

- Environment: Room

- State: Robot's current position

- Action: Move left, right, forward, or backward

- Reward: Positive reward for reaching the destination; negative reward for hitting an obstacle.

Initially, the robot does not know which path is correct. It learns through repeated interactions.

## 2. How does Reinforcement Learning work?

Let's consider a simple grid-world simulation.

Suppose the robot is placed in a 3 × 3 grid.

## Robot navigation environment

# 🤖

Start

# →

Cell 2

# →

Cell 3

# ↑

Cell 4

# 🚫

Obstacle

# →

Cell 6

# ↑

Cell 7

# ↑

Cell 8

# 🏆

Goal

🤖 Starting position🏆 Destination
Illustrative grid: the robot must avoid the obstacle and reach the goal.

Assume the following reward system:

| Situation | Reward |
| --- | --- |
| Reaching destination | +10 |
| Hitting obstacle | -10 |
| Every ordinary move | -1 |

Why do we assign -1 for every ordinary move?

Because we want the robot to reach the destination using the shortest possible path rather than wandering unnecessarily.

### Step 1: Agent observes the current state

Initially, the robot is at the starting position.

We represent this state as:

$S_0=(0,0)
$$
The agent can choose one of the available actions:
$$
A=\{\text{Up, Down, Left, Right}\}
$$
### Step 2: Agent selects an action

Suppose the robot selects:
$$
A_0=\text{Right}
$$
It moves one cell to the right.

### Step 3: Environment provides a reward

Suppose moving right is a valid move.

The environment gives:
$$
R_0=-1
$$
The robot has spent one move but has not yet reached its destination.

### Step 4: Environment changes its state

The robot's new position becomes:
$$
S_1=(0,1)
$$
The environment communicates this new state to the agent.

Therefore, one complete interaction is:
$$
S_0 \xrightarrow{A_0} S_1
$$
with reward
$$
R_0=-1
$$
.

### Step 5: Agent takes another action

Suppose the robot again chooses Right.

It reaches:
$$
S_2=(0,2)
$$
It receives another reward:
$$
R_1=-1
$$
It continues taking actions until it reaches the goal or hits an obstacle.

### Step 6: Agent learns from experience

Suppose the robot initially takes this path:
$$
\text{Start}\rightarrow
\text{Right}\rightarrow
\text{Right}\rightarrow
\text{Obstacle}
$$
Its total reward is:
$$
R=-1-1-10=-12
$$
This is an unsuccessful path.

Now suppose it discovers another path:
$$
\text{Start}\rightarrow
\text{Right}\rightarrow
\text{Down}\rightarrow
\text{Down}\rightarrow
\text{Goal}
$$
Its total reward is:
$$
R=-1-1-1+10=7
$$
This path produces a much higher reward.

By repeating this process, the robot gradually learns to prefer better actions.

Important: The agent is not simply memorizing a particular path. It is learning which actions are beneficial in different states.

## 3. How does the agent actually learn? (Q-Learning)

So far, we have understood how the agent interacts with the environment.

But an important question remains:

How does the agent remember which action is good and which action is bad?

One popular reinforcement learning algorithm that solves this problem is called Q-Learning.

Q-Learning maintains a table called the Q-Table.

Each entry represents the expected future reward for taking a particular action in a particular state.

For example, suppose the robot has three possible states and four possible actions.

| State | Up | Down | Left | Right |
| --- | --- | --- | --- | --- |
| S1 | 0 | 0 | 0 | 0 |
| S2 | 0 | 0 | 0 | 0 |
| S3 | 0 | 0 | 0 | 0 |

Initially, all Q-values are zero because the agent has not learned anything.

Let's understand how these values get updated.

### Step 1: Agent chooses an action

Suppose the agent is in state S1.

It chooses the action Right.
$$
S_1\xrightarrow{Right}S_2
$$
The environment provides a reward of -1.

### Step 2: Agent calculates the Q-value

The Q-Learning update equation is:
$$
\boxed{
Q(s,a)\leftarrow Q(s,a)+
\alpha\left[
r+\gamma\max_{a'}Q(s',a')
-Q(s,a)
\right]
}
$$
Let's understand each term.

| Symbol | Meaning |
| --- | --- |
|
$$
Q(s,a)
$$
| Existing Q-value |
|
$$
\alpha
$$
| Learning rate |
|
$$
r
$$
| Immediate reward |
|
$$
\gamma
$$
| Discount factor |
|
$$
s'
$$
| New state |
|
$$
\max Q(s',a')
$$
| Highest Q-value among possible actions in the new state |

The equation updates the agent's existing knowledge using the reward and the estimated future reward.

### Step 3: Perform a numerical simulation

Suppose:

- Existing Q-value = 0

- Learning rate
$$
\alpha=0.5
$$
- Discount factor
$$
\gamma=0.9
$$
- Immediate reward
$$
r=-1
$$
- Maximum Q-value in the next state = 8

Substituting these values:
$$
Q(s,a)=0+0.5[-1+0.9(8)-0]
$$

$$
=0.5[-1+7.2]
$$

$$
=0.5(6.2)
$$

$$
\boxed{Q(s,a)=3.1}
$$
Therefore, the Q-value for taking Right from S1 changes from 0 to 3.1.

What does this mean?

It means the agent has learned that taking Right from S1 can lead to a reasonably good future outcome.

Notice that although the immediate reward was negative (-1), the action received a positive Q-value because it leads to a promising future state.

This is one of the most important ideas in reinforcement learning: an action can be beneficial even if its immediate reward is negative.

### Step 4: Repeat the learning process

The agent continues interacting with the environment and updating its Q-values.

For illustration, suppose after many episodes, it learns the following:

| State | Up | Down | Left | Right |
| --- | --- | --- | --- | --- |
| S1 | 1 | 3 | -2 | 8 |
| S2 | -1 | 9 | 2 | 4 |
| S3 | 0 | 10 | -3 | 5 |

The highest Q-value in each state indicates the preferred action.

For example:

- In S1, choose Right (Q = 8).

- In S2, choose Down (Q = 9).

- In S3, choose Down (Q = 10).

Thus, the agent can use its learned Q-Table to make decisions.

These are illustrative Q-values, not values obtained by training the earlier grid.

## 4. What is a Policy in Reinforcement Learning?

A policy is the strategy that determines which action the agent should take in a given state.

It is usually represented by:
$$
\pi(a|s)
$$
This represents the probability of selecting action
$$
a$ when the agent is in state $s
$$
.

For a Q-Learning agent, a simple policy is:
$$
\boxed{\pi(s)=\arg\max_a Q(s,a)}
$$
In other words, select the action having the highest Q-value.

For example:

Suppose the agent is in state S1.

| Action | Q-value |
| --- | --- |
| Up | 2 |
| Down | 5 |
| Left | 1 |
| Right | 9 |

The policy selects:
$$
\pi(S1)=Right
$$
because Right has the highest Q-value.

### Exploration versus exploitation

There is another important issue.

If the agent always selects the action with the highest Q-value, how will it discover whether another action might be better?

This is addressed using two concepts:

- Exploration: Trying new actions to discover potentially better rewards.

- Exploitation: Choosing the best-known action based on existing knowledge.

A popular method is called the epsilon-greedy strategy.

For example, suppose:
$$
\epsilon=0.2
$$
Then:

- 20% probability: Select a random action (exploration).

- 80% probability: Select the best-known action (exploitation).

As learning progresses, epsilon can gradually decrease so that the agent relies more on what it has learned.

## 5. What is the role of the discount factor?

The discount factor determines how much importance the agent gives to future rewards.

It is represented by:
$$
0\leq\gamma\leq1
$$
Consider two situations:

| Discount factor | Behaviour |
| --- | --- |
|
$$
\gamma=0
$$
| Considers only immediate rewards |
|
$$
\gamma=0.9
$$
| Gives considerable importance to future rewards |
|
$$
\gamma\approx1
$$
| Gives very high importance to future rewards |

For example, suppose the agent can:

- Take an action that gives +5 immediately.

- Take another action that gives -1 immediately but eventually leads to +20.

With a sufficiently high discount factor, the agent may prefer the second action.

This is why reinforcement learning is useful for long-term decision-making.

## 6. What is an Episode in Reinforcement Learning?

An episode is one complete learning attempt, starting from an initial state and ending when a terminal state is reached.

For our robot:
$$
\text{Start}\rightarrow S_1\rightarrow S_2
\rightarrow S_3\rightarrow\text{Goal}
$$
This entire journey is one episode.

The agent may require hundreds or thousands of episodes to learn a good strategy.

| Term | Meaning |
| --- | --- |
| Episode | One complete attempt |
| Step | One action and resulting transition |
| Terminal state | State where the episode ends |
| Return | Total accumulated discounted reward |

The agent learns by repeating episodes and improving its policy.

## 7. Different types of Reinforcement Learning

There are several approaches to reinforcement learning.

[Image: Q-learning : An RL Algorithm. Reinforcement Learning (RL) is an area… | by Rashmi S | Medium]



1. Q-Learning

Learns action values using a Q-Table. It is a model-free reinforcement learning algorithm.

[Image: Deep Q-Network (DQN) Explained | AI Tutorial | Next Electronics]



2. Deep Q-Network (DQN)

Uses a neural network to estimate Q-values instead of maintaining a simple table. Useful for large state spaces.

[Image: Optimization Algorithms]



3. Actor-Critic

Combines an Actor, which selects actions, and a Critic, which evaluates those actions.

## 8. Reinforcement Learning versus Supervised Learning

| Supervised Learning | Reinforcement Learning |
| --- | --- |
| Learns from labelled data | Learns from interaction |
| Correct output is provided | Reward or penalty is provided |
| Predicts output | Learns to make decisions |
| Usually minimizes prediction error | Maximizes cumulative reward |
| Example: Spam detection | Example: Robot navigation |

## 9. Complete Reinforcement Learning workflow

[Image: Beyond Predictions: The World of Reinforcement Learning]


[linkedin.com](https://www.linkedin.com/pulse/beyond-predictions-world-reinforcement-learning-jatinder-verma-m0crc?utm_source=chatgpt.com)

The complete process can be summarized as follows:

- Initialize the agent and its learning parameters.

- Observe the current state.

- Select an action using its policy.

- Execute the action in the environment.

- Receive a reward.

- Observe the next state.

- Update the Q-value or other learning parameters.

- Repeat until the episode terminates.

- Start another episode and continue learning.

- Eventually obtain an improved policy.

The mathematical objective is to maximize expected cumulative discounted reward:
$$
\boxed{
G_t=\sum_{k=0}^{\infty}\gamma^kR_{t+k+1}
}
$$
Here, the agent tries to learn a policy that maximizes the expected value of
$$
G_t
$$
.

## 10. Check your understanding

RL knowledge test
1/4 answered

1. What provides feedback to an agent in reinforcement learning?

Correct output labels

Reward or penalty

Training images

A fixed answer key

2. What does the Q-Table store?

Only the current state

Only the immediate reward

Estimated action values for different states

The training dataset

3. Why does an agent explore?

To avoid learning

To discover potentially better actions

To eliminate rewards

To stop interacting

4. What does gamma represent?

Learning rate

Exploration probability

Discount factor

Number of episodes

My recommendation for the next step: Study a complete numerical simulation of Q-Learning, including initialization of the Q-Table, several episodes, numerical updates, and how the final optimal path is learned. That will make the algorithm much easier to understand and reproduce in an examination.

## Teacher prompt

Explain all its possible types with suitable example and explanation

## ChatGPT response

# Types of Reinforcement Learning – Detailed Explanation with Examples

Reinforcement Learning (RL) has several types and approaches. They differ in how the agent learns, how it selects actions, how it evaluates actions, and how it uses information about the environment.

To understand the different types properly, we should classify them into different categories rather than treating every algorithm as a separate type.

There are four major approaches to learning in RL:

- Model-Based Reinforcement Learning

- Model-Free Reinforcement Learning

- Value-Based Reinforcement Learning

- Policy-Based Reinforcement Learning

A fifth important approach is:

5. Actor-Critic Reinforcement Learning

We will also discuss important subdivisions such as On-Policy, Off-Policy, and Deep Reinforcement Learning.

# 1. Model-Based Reinforcement Learning

In Model-Based Reinforcement Learning, the agent uses or learns a model of the environment to predict what will happen if it takes a particular action.

In other words, the agent tries to understand the environment's behaviour before deciding what action to take.

A model generally consists of two things:

- Transition model: Predicts the next state after taking an action.

- Reward model: Predicts the reward associated with that transition.

Mathematically:
$$
P(s'|s,a)
$$
represents the probability of reaching the next state
$$
s'$, given the current state $s$ and action $a
$$
.

And:
$$
R(s,a,s')
$$
represents the expected reward for that transition.

### Example: Robot navigation

Suppose a robot is placed in a room containing three possible routes.

[Image: Foundations of Markov Decision Processes and Reinforcement Learning]


[linkedin.com](https://www.linkedin.com/pulse/foundations-markov-decision-processes-reinforcement-neven-dujmovic-jr0df?utm_source=chatgpt.com)

The robot wants to reach a destination.

Assume it has learned the following information about its environment:

| Action | Predicted result | Reward |
| --- | --- | --- |
| Move Right | Reach destination in 3 steps | +10 |
| Move Left | Hit obstacle | -10 |
| Move Forward | Reach destination in 5 steps | +10 |

The robot can use this model to predict the consequences of different actions.

It compares the possible outcomes and selects the action that offers the best expected long-term reward.

### How does it work?

- Agent observes the environment.

- Agent develops or uses a model of the environment.

- Agent predicts the consequences of possible actions.

- Agent evaluates the predicted rewards.

- Agent selects an appropriate action.

- Agent observes the actual outcome.

- Agent improves its model if its prediction was incorrect.

Important: Model-Based RL does not necessarily mean the agent knows the environment beforehand. It can learn the model through experience.

### Applications

- Robot navigation

- Autonomous vehicles

- Industrial process control

- Planning and decision-making

# 2. Model-Free Reinforcement Learning

In Model-Free Reinforcement Learning, the agent does not explicitly learn or maintain a model that predicts the environment's transition probabilities and rewards.

Instead, it learns directly from experience.

It follows this cycle:
$$
\text{Action}\rightarrow\text{Reward}
\rightarrow\text{Learning}
$$
### Example: Robot learning through trial and error

Suppose a robot has to reach a destination.

Initially, it does not know which direction is correct.

It tries different actions:

| Attempt | Action | Outcome | Reward |
| --- | --- | --- | --- |
| 1 | Right | Hits obstacle | -10 |
| 2 | Left | Moves safely | -1 |
| 3 | Forward | Moves safely | -1 |
| 4 | Forward | Reaches destination | +10 |

By repeating these attempts, it gradually learns which actions are beneficial.

Unlike Model-Based RL, it does not need to predict the complete environment dynamics.

### Two major categories of Model-Free RL

Model-Free RL is commonly divided into:

- Value-Based Learning

- Policy-Based Learning

Let's understand both.

# 3. Value-Based Reinforcement Learning

In Value-Based Reinforcement Learning, the agent learns the value of taking different actions in different states.

The agent estimates:

How beneficial will a particular action be if I take it in my current state?

This estimated benefit is represented by a value function.

There are two important value functions.

### A. State-Value Function

It is represented by:
$$
V(s)
$$
It estimates the expected cumulative future reward when the agent starts from state
$$
s
$$
and follows a particular policy.

For example:

Suppose a robot is at position S1.

It has two possible future routes:

- Route A: Expected cumulative reward = 8

- Route B: Expected cumulative reward = 3

The state-value function evaluates how good it is to be in S1, assuming the agent follows its policy.

### B. Action-Value Function

It is represented by:
$$
Q(s,a)
$$
It estimates the expected cumulative future reward obtained by taking action
$$
a$ in state $s
$$
, and then following a policy.

For example:

Suppose the robot is in state S1.

| Action | Q-value |
| --- | --- |
| Up | 2 |
| Down | 5 |
| Left | 1 |
| Right | 9 |

The agent chooses Right because:
$$
\max_a Q(S1,a)=9
$$
Therefore:
$$
\pi(S1)=Right
$$
Here,
$$
\pi
$$
represents the policy.

### Important algorithms in Value-Based RL

[Image: Q-Learning Explained: Making Decisions in Uncertain Environments]



1. Q-Learning

Learns action values using a Q-Table and updates them using the Bellman-based Q-Learning equation.

It is an off-policy algorithm.

[Image: SARSA: The Reinforcement Learning Algorithm That Learns From Its Own Decisions | by Gulishaagrawal | May, 2026 | Medium]



2. SARSA

Learns action values using the actual next action selected by the current policy.

SARSA is an on-policy algorithm.

[Image: Deep Q-Network (DQN) Explained | AI Tutorial | Next Electronics]



3. Deep Q-Network (DQN)

Uses a deep neural network to approximate Q-values instead of storing every state-action value in a table.

Let's understand the difference between Q-Learning and SARSA.

### Q-Learning versus SARSA

Suppose the robot is currently at state S1.

It takes action Right and reaches S2.

From S2, two actions are possible:

- Up: Q-value = 8

- Down: Q-value = 4

However, because the agent is exploring, it actually selects Down.

In Q-Learning:

It updates using the maximum Q-value of the next state.
$$
Q(S1,Right)
$$
uses:
$$
\max(8,4)=8
$$
In SARSA:

It updates using the Q-value of the action actually selected, Down.
$$
Q(S1,Right)
$$
uses:
$$
Q(S2,Down)=4
$$
This is the fundamental difference.

Q-Learning learns using the best estimated next action, whereas SARSA learns using the action actually selected by its current policy.

# 4. Policy-Based Reinforcement Learning

In Value-Based RL, the agent learns the values of different actions and then selects the action with the highest value.

But in Policy-Based RL, the agent directly learns a policy for selecting actions.

A policy determines which action should be taken in a given state.

Mathematically:
$$
\pi(a|s)
$$
It represents the probability of selecting action
$$
a$ when the agent is in state $s
$$
.

### Example: Robot navigation

Suppose a robot is at position S1.

It has four possible actions:

- Up

- Down

- Left

- Right

Initially, the agent might have the following policy:

| Action | Probability |
| --- | --- |
| Up | 0.25 |
| Down | 0.25 |
| Left | 0.25 |
| Right | 0.25 |

The agent initially selects all four actions with equal probability.

After several learning episodes, suppose it discovers that moving Right generally produces better results.

It modifies its policy:

| Action | New probability |
| --- | --- |
| Up | 0.10 |
| Down | 0.10 |
| Left | 0.10 |
| Right | 0.70 |

Now, the agent is more likely to select Right.

The policy has been improved through experience.

### How does Policy-Based RL work?

- Initialize a policy.

- Observe the current state.

- Select an action according to the policy.

- Execute the action.

- Receive a reward.

- Evaluate how good the selected action was.

- Adjust the policy parameters to increase the probability of beneficial actions.

- Repeat the process.

### Important algorithm: REINFORCE

REINFORCE is a policy-gradient algorithm.

It uses the rewards obtained from complete episodes to improve the policy.

Suppose an agent plays a game.

- If a particular sequence of actions leads to winning, the policy increases the probability of those beneficial actions.

- If a sequence leads to poor rewards, the policy reduces the probability of those actions.

A simplified policy-gradient update is:
$$
\theta\leftarrow\theta+
\alpha G_t\nabla_\theta\log\pi_\theta(a_t|s_t)
$$
Where:

-
$$
\theta
$$
= Policy parameters

-
$$
\alpha
$$
= Learning rate

-
$$
G_t
$$
= Return (cumulative future reward)

-
$$
\nabla_\theta
$$
= Gradient with respect to policy parameters

The policy is represented by a parameterized function, often a neural network.

### Applications

- Robotic arm movement

- Game playing

- Autonomous driving

- Continuous control systems

Important distinction: Value-Based RL learns how good an action is. Policy-Based RL learns how to select an action directly.

# 5. Actor-Critic Reinforcement Learning

Actor-Critic combines the ideas of Value-Based RL and Policy-Based RL.

It has two important components:

[Image: Deep Reinforcement Learning: A Chronological Overview and Methods]


[mdpi.com](https://www.mdpi.com/2673-2688/6/3/46?utm_source=chatgpt.com)

A. Actor

The Actor is responsible for selecting actions.

It learns a policy:
$$
\pi(a|s)
$$
B. Critic

The Critic evaluates how good the selected action or resulting state is.

It can learn a state-value function:
$$
V(s)
$$
### Example: Robot navigation

Suppose a robot is learning to reach a destination.

The Actor selects an action:
$$
A_t=Right
$$
The robot moves right and receives a reward.

Now the Critic evaluates the outcome.

Suppose the Critic determines that the selected action was better than expected.

It provides a positive learning signal to the Actor.

The Actor then adjusts its policy to make beneficial actions more likely.

### How does Actor-Critic work?

- The Actor observes the current state.

- The Actor selects an action.

- The environment executes the action.

- The environment returns a reward and next state.

- The Critic evaluates the result.

- The Critic calculates an evaluation signal, often called the TD error.

- The Actor uses this signal to improve its policy.

- The process repeats.

One common TD error is:
$$
\delta_t=
r_t+\gamma V(s_{t+1})-V(s_t)
$$
Here:

-
$$
r_t
$$
= Immediate reward

-
$$
V(s_t)
$$
= Estimated value of the current state

-
$$
V(s_{t+1})
$$
= Estimated value of the next state

-
$$
\gamma
$$
= Discount factor

If
$$
\delta_t
$$
is positive, the outcome was better than expected. If it is negative, the outcome was worse than expected.

### Important Actor-Critic algorithms

| Algorithm | Description |
| --- | --- |
| A2C | Advantage Actor-Critic |
| A3C | Asynchronous Advantage Actor-Critic |
| PPO | Proximal Policy Optimization |
| DDPG | Deep Deterministic Policy Gradient |
| SAC | Soft Actor-Critic |
| TD3 | Twin Delayed Deep Deterministic Policy Gradient |

These algorithms have different mechanisms for improving the Actor and Critic.

### Applications

- Robotic control

- Autonomous vehicles

- Continuous action problems

- Complex game environments

# 6. On-Policy Reinforcement Learning

On-Policy RL means the agent learns about the same policy that it uses to select its actions.

In simple words:

The agent learns from the actions it actually takes using its current policy.

### Example

Suppose a robot follows a policy that selects actions as follows:

| Action | Probability |
| --- | --- |
| Right | 70% |
| Left | 20% |
| Up | 10% |

The robot selects Right and reaches a new state.

During learning, it uses the action it actually selected and the resulting experience to improve its current policy.

SARSA is a well-known example of On-Policy learning.

### Characteristics

- Learns using its current behaviour policy.

- Exploration is included in the learning process.

- Its updates account for the actions actually selected.

# 7. Off-Policy Reinforcement Learning

In Off-Policy RL, the agent learns about a target policy using experience generated by a potentially different behaviour policy.

In simple words:

The policy used to collect experience can be different from the policy being learned.

### Example

Suppose a robot is exploring a room.

It follows an exploratory behaviour policy that sometimes chooses random actions.

However, it wants to learn an optimal policy that always chooses the action with the highest expected Q-value.

The robot can use the exploratory experience to learn this target policy.

Q-Learning is a classic example of Off-Policy learning.

### Characteristics

- Behaviour policy and target policy can differ.

- Can learn from exploratory experience.

- Can reuse experience from previous interactions.

### On-Policy versus Off-Policy

| On-Policy | Off-Policy |
| --- | --- |
| Learns about its current behaviour policy | Can learn a different target policy |
| Uses actions selected by its current policy | Can learn from another behaviour policy |
| Example: SARSA | Example: Q-Learning |
| Learning and acting policies are linked | Learning and acting policies can differ |

# 8. Deep Reinforcement Learning (DRL)

Deep Reinforcement Learning combines:

- Reinforcement Learning

- Deep Neural Networks

Why do we need Deep RL?

Consider a robot that has only 9 possible positions.

We can easily maintain a Q-Table.

But imagine a robot with a camera that receives images of size 224 × 224 pixels.

The number of possible visual observations is enormous.

Maintaining a separate Q-value for every possible state becomes impractical.

Deep Reinforcement Learning solves this problem by using neural networks to approximate value functions or policies.

[Image: Deep Q-Networks: Bridging Neural Networks and Reinforcement Learning | by Nishant Gupta | Medium]


[aignishant.medium.com](https://aignishant.medium.com/deep-q-networks-bridging-neural-networks-and-reinforcement-learning-18ab59b14c35?utm_source=chatgpt.com)

### Example: Teaching an AI to play a video game

Suppose an AI agent is playing a video game.

It receives the game screen as an image.

The neural network processes the image and estimates the Q-values for possible actions.

For example:

| Action | Predicted Q-value |
| --- | --- |
| Move Left | 2.5 |
| Move Right | 8.7 |
| Jump | 5.2 |
| Stay | 1.3 |

The agent selects Move Right because it has the highest Q-value.

After receiving the reward, the neural network adjusts its weights to improve future predictions.

### Important Deep RL algorithms

- DQN – Deep Q-Network

- Double DQN

- Dueling DQN

- PPO

- A3C

- DDPG

- SAC

- TD3

Important: Deep RL is not a completely separate learning objective. It uses deep neural networks as function approximators within value-based, policy-based, or actor-critic approaches.

# 9. Other important classifications of Reinforcement Learning

Apart from the major approaches, RL can also be classified according to how the agent learns from experience and how the environment operates.

### A. Monte Carlo Reinforcement Learning

Monte Carlo methods learn from the total reward obtained after completing an episode.

The agent waits until an episode finishes and then calculates the actual return.

Example: Chess game

Suppose an agent plays a chess game.

- It makes 20 moves.

- It wins the game.

- It receives a final reward of +100.

The agent uses the rewards from the completed game to evaluate the actions and states it encountered.

The return is:
$$
G_t=R_{t+1}+\gamma R_{t+2}+\cdots
$$
Unlike ordinary one-step TD learning, Monte Carlo methods use complete returns rather than bootstrapping from an estimated next-state value.

### B. Temporal Difference (TD) Learning

TD learning updates its estimates using the immediate reward and the estimated value of the next state.

It does not need to wait until the episode finishes.

Its basic update is:
$$
V(s)\leftarrow V(s)+
\alpha[r+\gamma V(s')-V(s)]
$$
Example:

A robot moves from S1 to S2.

- Immediate reward = -1

- Current estimated value of S1 = 2

- Estimated value of S2 = 8

- Learning rate = 0.5

- Discount factor = 0.9

Then:
$$
V(S1)=2+0.5[-1+0.9(8)-2]
$$

$$
=2+0.5(4.2)
$$

$$
\boxed{V(S1)=4.1}
$$
The agent improves its estimate immediately after the transition.

Q-Learning and SARSA are both TD-based algorithms.

### Monte Carlo versus TD Learning

| Monte Carlo | TD Learning |
| --- | --- |
| Learns from completed episodes | Learns after individual transitions |
| Uses actual episode returns | Uses estimated future values |
| Does not bootstrap | Uses bootstrapping |
| Example: MC prediction | Examples: SARSA, Q-Learning |

### C. Offline Reinforcement Learning

In Offline RL, the agent learns from a previously collected dataset without continuously interacting with the environment during training.

Example: Autonomous vehicle

Suppose a company has collected thousands of driving records containing:

- Vehicle speed

- Road conditions

- Steering actions

- Braking actions

- Rewards or safety outcomes

An RL agent can learn a driving policy from this existing dataset.

It does not need to drive a real car repeatedly during training.

This is particularly useful when real-world experimentation is expensive or dangerous.

### D. Multi-Agent Reinforcement Learning (MARL)

In Multi-Agent RL, multiple agents interact with the same environment.

They may cooperate, compete, or do both.

[Image: Pawan Kumar | Home]


[misterpawan.github.io](https://misterpawan.github.io/?utm_source=chatgpt.com)

Example: Multiple robots working in a warehouse

Suppose five robots are responsible for transporting packages.

Each robot is an agent.

Their objectives are:

- Collect packages.

- Avoid collisions.

- Coordinate their movements.

- Deliver packages efficiently.

Each agent learns its own actions while considering the behaviour of the other agents.

Applications include multi-robot systems, traffic management, and strategy games.

### E. Episodic versus Continuing Reinforcement Learning

This classification depends on whether the interaction has a natural ending.

| Episodic RL | Continuing RL |
| --- | --- |
| Interaction is divided into episodes | Interaction continues indefinitely |
| Has a terminal state | May not have a terminal state |
| Example: Chess game | Example: Continuous traffic signal control |
| Return can be calculated per episode | Often uses discounted or average reward |

# 10. Complete classification of Reinforcement Learning

Let's bring all the concepts together.

REINFORCEMENT LEARNING

Learning through interaction and rewards

By environment model

Model-Based RL

Model-Free RL

By learning approach

Value-Based

Policy-Based

Actor-Critic

By policy relationship

On-Policy

Off-Policy

By learning architecture

Tabular RL

Deep RL

Other important methods and settings

Monte CarloTemporal DifferenceOffline RLMulti-Agent RLEpisodic RLContinuing RL

These are overlapping classifications, not mutually exclusive branches. For example, Q-Learning is model-free, value-based, off-policy, and can be implemented using either a table or a neural network.

# 11. Comparison of important RL algorithms

This table is particularly useful for examination preparation.

| Algorithm | Main approach | Important feature |
| --- | --- | --- |
| Q-Learning | Value-Based | Learns optimal action values |
| SARSA | Value-Based | Learns using actual selected actions |
| DQN | Deep Value-Based | Neural network estimates Q-values |
| REINFORCE | Policy-Based | Directly optimizes policy |
| A2C | Actor-Critic | Actor selects, Critic evaluates |
| A3C | Actor-Critic | Uses asynchronous learners |
| PPO | Policy optimization / Actor-Critic | Restricts policy updates |
| DDPG | Actor-Critic | Handles continuous actions |
| SAC | Actor-Critic | Uses entropy-regularized learning |
| TD3 | Actor-Critic | Uses twin critics to reduce overestimation |
| Dyna-Q | Model-Based + Model-Free | Combines real experience with planning |
| Monte Carlo | Value or policy estimation | Learns using complete returns |

# 12. When should we use which type?

| Problem | Suitable approach |
| --- | --- |
| Small grid-world navigation | Q-Learning |
| Learning while following an exploratory policy | SARSA |
| Playing games using image inputs | DQN |
| Directly learning an action-selection strategy | Policy Gradient |
| Robotic arm with continuous movements | SAC or TD3 |
| Learning from a known or learned environment model | Model-Based RL |
| Multiple robots cooperating | Multi-Agent RL |
| Learning from previously collected data | Offline RL |

## 13. Important questions to test your understanding

Reinforcement Learning quiz
0/5 answered

1. Which algorithm is an example of Off-Policy learning?

SARSA

Q-Learning

REINFORCE

Monte Carlo only

2. Which approach directly learns the action-selection policy?

Value-Based RL

Policy-Based RL

Monte Carlo prediction

Tabular storage

3. Which component selects actions in Actor-Critic?

Critic

Actor

Environment

Reward function

4. Which algorithm uses a neural network to approximate Q-values?

SARSA table

DQN

Basic Monte Carlo

Tabular Q-Learning

5. Which learning method waits until an episode finishes before calculating the complete return?

TD Learning

Monte Carlo

DQN

SARSA

My suggestion for your next stage of study: Study the three algorithms Q-Learning, SARSA, and DQN through complete numerical simulations. In particular, understanding how Q-Learning and SARSA update their Q-Tables, and how DQN replaces the table with a neural network, will give you a strong foundation for understanding the other RL algorithms.

If you would like, I can prepare a step-by-step numerical comparison of these three algorithms, including every intermediate calculation and table update.

Would you like a fresh RL practice exercise tomorrow as well?

🧠

Send an RL practice exercise tomorrow

Tap to set up

## Teacher prompt

Introduction to Immediate RL, Bandit Optimalities, Value function based methods Policy Gradient Methods: Policy Search, REINFORCE, Contextual Bandits, Full RL Introduction Returns, Value  Functions and MDPs . -- explain each and every topic one by one

## ChatGPT response

# Reinforcement Learning – Complete Explanation of All Topics

Your syllabus covers the mathematical foundations of Reinforcement Learning, the different ways an agent learns an optimal strategy, and the algorithms used to achieve that objective.

We will study every topic in the order you have provided, using:

- Clear theoretical explanations.

- Mathematical formulations and derivations.

- Step-by-step numerical simulations.

- Practical examples.

- Comparisons between related concepts.

First, one small terminology clarification: I interpret "Immediate RL" in your syllabus as "Introduction to RL". If your course material actually uses "Immediate RL" as a separate term, you can share that page and I will address it accordingly.

## Syllabus roadmap

## Reinforcement Learning syllabus

- Introduction to Reinforcement Learning

Agent, environment, states, actions, rewards, and learning process.

- Bandit Optimalities

Multi-armed bandits, optimal actions, exploration, exploitation, and regret.

- Value Function-Based Methods

State values, action values, Bellman equations, and value-based learning.

- Policy Gradient Methods

Direct policy optimization and gradient-based learning.

- Policy Search

Searching for the best policy and optimizing policy parameters.

- REINFORCE

Monte Carlo policy-gradient algorithm with numerical simulation.

- Contextual Bandits

Making decisions using contextual information.

- Full Reinforcement Learning

Sequential decision-making, state transitions, and long-term rewards.

- Returns

Immediate rewards, cumulative returns, and discounted returns.

- Value Functions

State-value function, action-value function, and their relationship.

- Markov Decision Processes (MDPs)

Mathematical framework for modelling RL problems.

# 1. Introduction to Reinforcement Learning

## 1.1 What is Reinforcement Learning?

Reinforcement Learning is a machine learning approach in which an agent learns to make decisions by interacting with an environment and receiving rewards or penalties.

The objective is to learn a strategy that maximizes the cumulative reward over time.

Unlike supervised learning, we do not provide the agent with the correct answer for every input.

Instead, the agent learns through experience.

Example: Teaching a robot to navigate a room

[Image: Skillsyard]


[skillsyard.com](https://skillsyard.com/category/data_science_and_analytics/advance_program_in_machine_learning?utm_source=chatgpt.com)

Suppose a robot is placed inside a room.

Its objective is to reach a destination.

Initially, the robot does not know which direction it should move.

It tries different actions:

- Move left.

- Move right.

- Move forward.

- Move backward.

The environment provides feedback:

| Robot's action | Result | Reward |
| --- | --- | --- |
| Move right | Moves closer to destination | +5 |
| Move left | Hits an obstacle | -10 |
| Move forward | Moves away from destination | -2 |
| Reach destination | Completes task | +20 |

By repeatedly interacting with the environment, the robot learns which actions produce better outcomes.

## 1.2 Components of Reinforcement Learning

There are five fundamental components.

| Component | Explanation |
| --- | --- |
| Agent | The decision-making learner |
| Environment | The world in which the agent operates |
| State | Current situation of the environment |
| Action | Decision taken by the agent |
| Reward | Feedback received after an action |

The interaction can be represented as:

Agent
Selects an action

Environment
Executes action and changes state

New state

Reward

Information flows back from the environment to the agent.

The learning process repeats until the agent develops a good decision-making strategy.

## 1.3 What is a Policy?

A policy is the strategy used by an agent to decide which action to take in a given state.

It is represented by:
$$
\pi(a|s)
$$
It describes the probability of selecting action
$$
a$ in state $s
$$
.

For example, suppose a robot is at position S1.

| Action | Probability |
| --- | --- |
| Left | 0.10 |
| Right | 0.60 |
| Up | 0.20 |
| Down | 0.10 |

The policy indicates that the robot is most likely to select Right.

The objective of RL is to improve this policy so that the agent obtains higher cumulative rewards.

## 1.4 Exploration and Exploitation

These are two fundamental concepts.

Exploration: The agent tries different actions to discover which actions are beneficial.

Exploitation: The agent chooses the action that it currently believes is the best.

For example, suppose an agent is learning to play a game.

- It has discovered that moving right usually produces a reward of +10.

- It has never tried moving left.

If it always moves right, it exploits its current knowledge.

If it sometimes tries left, it explores to discover whether left could be better.

A good RL algorithm must balance exploration and exploitation.

# 2. Bandit Optimalities

This is an important topic because the Multi-Armed Bandit problem provides a simplified mathematical foundation for understanding reinforcement learning.

## 2.1 What is a Multi-Armed Bandit problem?

Imagine a person standing in front of three slot machines in a casino.

Each machine has a different probability of providing a reward.

The person does not know which machine gives the highest expected reward.

The objective is to identify and repeatedly select the machine that provides the maximum expected reward.

[Image: Multi-Armed Bandits: The Simplest Reinforcement Learning Setup]


[linkedin.com](https://www.linkedin.com/pulse/multi-armed-bandits-simplest-reinforcement-learning-setup-alex-yudin-hdrrc?utm_source=chatgpt.com)

Each slot machine represents an action.

Suppose we have three machines:

| Machine | Probability of winning | Reward if successful |
| --- | --- | --- |
| A | 0.2 | 10 |
| B | 0.5 | 10 |
| C | 0.8 | 10 |

The expected reward of an action is:
$$
Q(a)=\mathbb{E}[R|a]
$$
For machine A:
$$
Q(A)=0.2(10)+0.8(0)=2
$$
For machine B:
$$
Q(B)=0.5(10)+0.5(0)=5
$$
For machine C:
$$
Q(C)=0.8(10)+0.2(0)=8
$$
Therefore:
$$
Q(C)>Q(B)>Q(A)
$$
The optimal action is:
$$
\boxed{a^*=C}
$$
The agent should ideally select machine C.

## 2.2 What is an Optimal Action?

An optimal action is the action that provides the maximum expected reward.

It is represented as:
$$
a^*=\arg\max_a Q(a)
$$
In our example:
$$
a^*=\arg\max\{2,5,8\}
$$
Therefore:
$$
\boxed{a^*=C}
$$
However, the agent initially does not know these expected rewards.

It has to estimate them by trying the machines.

## 2.3 How does the agent estimate action values?

Suppose the agent selects machine A five times.

Its observed rewards are:
$$
0,10,0,0,10
$$
The estimated average reward is:
$$
Q(A)=\frac{0+10+0+0+10}{5}
$$

$$
\boxed{Q(A)=4}
$$
The agent uses the observed rewards to estimate the expected reward of machine A.

In general:
$$
Q_n(a)=\frac{\text{Sum of rewards from action }a}
{\text{Number of times action }a\text{ was selected}}
$$
This is called the sample-average method.

## 2.4 What is Bandit Optimality?

Bandit optimality refers to selecting actions in a way that maximizes the expected cumulative reward over repeated decisions.

There is an important complication.

If the agent only chooses the machine that currently appears best, it might never discover a better machine.

This leads to the exploration-exploitation problem.

### Epsilon-Greedy strategy

Suppose:
$$
\epsilon=0.1
$$
Then:

- 10% probability: Select a random machine.

- 90% probability: Select the machine with the highest estimated reward.

This helps the agent explore alternatives while exploiting its current knowledge.

## 2.5 What is Regret?

Regret measures the loss incurred because the agent did not always select the optimal action.

Suppose:

- Optimal expected reward = 8

- Agent's selected expected reward = 5

- Number of decisions = 10

Expected regret is:
$$
Regret=10(8-5)
$$

$$
\boxed{Regret=30}
$$
The objective of a good bandit algorithm is to minimize cumulative regret.

Important distinction: In a standard multi-armed bandit, there is no changing state that the agent must control. It repeatedly chooses among actions and receives rewards. This makes it simpler than full RL.

# 3. Value Function-Based Methods

Now we move from the simple Bandit problem to more advanced Reinforcement Learning.

In Bandit problems, the agent selects an action and receives a reward. There is no sequence of states that the agent must navigate.

But in full RL, an action can change the current state and influence future rewards.

Therefore, the agent needs to evaluate not only the immediate reward but also the future benefits of an action.

This is where Value Function-Based Methods become important.

## 3.1 What is a Value Function?

A value function estimates how beneficial a state or action is in terms of expected future rewards.

There are two major types:

- State-Value Function.

- Action-Value Function.

### A. State-Value Function

The State-Value Function estimates the expected cumulative reward when the agent starts from a particular state and follows a given policy.

It is represented by:
$$
V^\pi(s)=\mathbb{E}_\pi[G_t|S_t=s]
$$
Here:

-
$$
V^\pi(s)$: Value of state $s$ under policy $\pi
$$
.

-
$$
G_t
$$
: Cumulative future reward.

-
$$
\mathbb{E}_\pi$: Expected value when following policy $\pi
$$
.

Example:

Suppose a robot is in one of three locations.

| State | Expected future reward |
| --- | --- |
| S1 | 5 |
| S2 | 10 |
| S3 | 20 |

The state-value function tells us that S3 is the most beneficial state under the policy being considered.

Notice that it does not tell us which action to take. It only evaluates the state.

### B. Action-Value Function

The Action-Value Function estimates the expected cumulative reward when the agent takes a particular action in a particular state and then follows a policy.

It is represented by:
$$
Q^\pi(s,a)=\mathbb{E}_\pi[G_t|S_t=s,A_t=a]
$$
Example:

Suppose a robot is in state S1.

It has three possible actions.

| State | Action | Expected future reward |
| --- | --- | --- |
| S1 | Left | 5 |
| S1 | Right | 15 |
| S1 | Forward | 10 |

The action-value function evaluates each state-action combination.

The best action is:
$$
a^*=\arg\max_a Q^\pi(S1,a)
$$

$$
\boxed{a^*=Right}
$$
## 3.2 Bellman Equation

The Bellman equation is one of the most important mathematical foundations of Reinforcement Learning.

It expresses the value of the current state in terms of:

- Immediate reward.

- Discounted value of the next state.

For a given policy:
$$
V^\pi(s)=
\mathbb{E}_\pi[
R_{t+1}+\gamma V^\pi(S_{t+1})
|S_t=s]
$$
Let's understand this with a numerical example.

Suppose:

- Immediate reward = 5

- Discount factor = 0.9

- Value of next state = 10

Then:
$$
V(s)=5+0.9(10)
$$

$$
\boxed{V(s)=14}
$$
Therefore, the current state has an estimated value of 14.

Why?

Because the agent receives 5 immediately and expects a discounted future reward of 9.

## 3.3 Bellman Optimality Equation

The Bellman optimality equation determines the maximum achievable value from a state when the agent follows an optimal policy.
$$
V^*(s)=
\max_a
\mathbb{E}\left[
R_{t+1}+\gamma V^*(S_{t+1})
\right]
$$
It means:

For every possible action, calculate the immediate reward plus the discounted future value, and select the action with the maximum result.

For action values:
$$
Q^*(s,a)=
\mathbb{E}\left[
R_{t+1}+
\gamma\max_{a'}Q^*(S_{t+1},a')
\right]
$$
This is the mathematical foundation of Q-Learning.

## 3.4 Important Value-Based Algorithms

| Algorithm | Function |
| --- | --- |
| Q-Learning | Learns optimal action values |
| SARSA | Learns action values using the current policy |
| DQN | Uses a neural network to estimate Q-values |
| Monte Carlo Prediction | Estimates values using complete episode returns |
| TD Learning | Updates estimates using the next-state value |

When do we use Value-Based RL?

It is particularly useful when:

- The action space is relatively small and discrete.

- We want to compare the expected benefits of different actions.

- The agent can learn a useful value function.

# 4. Policy Gradient Methods

So far, we have studied Value-Based RL, where the agent learns the value of different actions.

Now let's consider another approach.

Instead of learning the value of each action and then selecting the best action, what if we directly learn the policy?

This is the fundamental idea behind Policy Gradient Methods.

## 4.1 What is a Policy Gradient Method?

A Policy Gradient Method directly optimizes the policy of an agent using gradient-based optimization.

The policy is usually represented by a parameterized function:
$$
\pi_\theta(a|s)
$$
Here:

-
$$
\pi
$$
= Policy.

-
$$
\theta
$$
= Parameters of the policy.

-
$$
s
$$
= Current state.

-
$$
a
$$
= Selected action.

The objective is to find the parameters
$$
\theta
$$
that maximize expected cumulative reward.

We define an objective function:
$$
J(\theta)=\mathbb{E}_{\pi_\theta}[G_t]
$$
Our objective is:
$$
\boxed{\max_\theta J(\theta)}
$$
We use gradient ascent to improve the policy:
$$
\theta\leftarrow
\theta+\alpha\nabla_\theta J(\theta)
$$
Notice that this uses gradient ASCENT, not gradient descent, because we want to maximize the reward.

## 4.2 Numerical example: Learning a policy

Suppose a robot has two possible actions:

- Left

- Right

Initially, its policy is:
$$
P(Left)=0.5
$$

$$
P(Right)=0.5
$$
Suppose the robot receives the following average rewards:

| Action | Average reward |
| --- | --- |
| Left | 2 |
| Right | 8 |

The agent discovers that Right is more beneficial.

It adjusts its policy:
$$
P(Left)=0.2
$$

$$
P(Right)=0.8
$$
Now the robot is more likely to select Right.

After further learning, the policy might become:
$$
P(Left)=0.05
$$

$$
P(Right)=0.95
$$
Thus, the agent learns a better policy directly.

These probabilities are illustrative; actual policy-gradient updates are calculated using gradients of the policy parameters.

## 4.3 How does the gradient help?

Suppose the policy is controlled by a parameter
$$
\theta
$$
.

The gradient tells us how changing
$$
\theta
$$
affects the expected reward.

- Positive gradient: Increasing the parameter can improve the objective.

- Negative gradient: Decreasing the parameter can improve the objective.

- Zero gradient: The local objective is stationary with respect to that parameter.

The agent updates the policy parameters in the direction that increases expected reward.

## 4.4 Advantages of Policy Gradient Methods

- They directly learn the action-selection strategy.

- They can naturally handle stochastic policies.

- They can work with continuous action spaces.

- They can learn complex policies using neural networks.

## 4.5 Limitations

- Gradient estimates can have high variance.

- Training may be unstable.

- They can require many interactions with the environment.

- They may converge to a local optimum rather than a global optimum.

# 5. Policy Search

Policy Search is the process of searching for the best possible policy by optimizing its parameters.

It is closely related to Policy Gradient Methods, but the two terms are not identical.

- Policy Search is the broader family of methods for finding a good policy.

- Policy Gradient is a particular family that uses gradients to improve the policy.

## 5.1 What is the objective of Policy Search?

Suppose a robot has a policy controlled by three parameters:
$$
\theta=(\theta_1,\theta_2,\theta_3)
$$
These parameters determine how the robot behaves.

For example:

-
$$
\theta_1
$$
: Preference for moving left.

-
$$
\theta_2
$$
: Preference for moving right.

-
$$
\theta_3
$$
: Preference for moving forward.

Different parameter values produce different policies.

Our objective is to find:
$$
\theta^*=\arg\max_\theta J(\theta)
$$
where
$$
J(\theta)
$$
is the expected cumulative reward.

## 5.2 How does Policy Search work?

[Image: Deep Reinforcement Learning: A Chronological Overview and Methods | MDPI]


[mdpi.com](https://www.mdpi.com/2673-2688/6/3/46?utm_source=chatgpt.com)

The process is:

- Initialize policy parameters.

- Generate a policy using those parameters.

- Allow the agent to interact with the environment.

- Calculate the rewards obtained.

- Evaluate the performance of the policy.

- Modify the policy parameters.

- Repeat until a satisfactory policy is obtained.

## 5.3 Numerical example of Policy Search

Suppose we are training a robot to move forward.

Its behaviour is controlled by a parameter
$$
\theta
$$
, which represents the amount of forward movement.

Suppose we test three policies:

| Policy parameter | Performance reward |
| --- | --- |
|
$$
\theta=1
$$
| 10 |
|
$$
\theta=2
$$
| 25 |
|
$$
\theta=3
$$
| 40 |

The agent discovers that
$$
\theta=3
$$
performs better than the other two tested settings.

It may continue testing nearby parameter values.

Suppose:

| Policy parameter | Performance reward |
| --- | --- |
| 3 | 40 |
| 4 | 55 |
| 5 | 48 |

Now the best tested parameter is:
$$
\boxed{\theta^*=4}
$$
This illustrates policy search.

In a real problem, the reward is usually noisy, and the parameters may be updated using gradient methods or other optimization methods.

## 5.4 Types of Policy Search

A. Gradient-Based Policy Search

Uses gradients to update policy parameters.

Example: REINFORCE, PPO.

B. Gradient-Free Policy Search

Does not require calculating gradients.

It searches for better parameters using methods such as:

- Random search.

- Evolution Strategies.

- Genetic Algorithms.

- Cross-Entropy Method.

For example, an Evolution Strategy generates several candidate policies, evaluates their performance, and uses the better candidates to generate improved policies.

### Policy Search versus Value-Based Learning

| Policy Search | Value-Based Learning |
| --- | --- |
| Directly optimizes policy | Learns a value function |
| Searches for policy parameters | Estimates state/action values |
| Can naturally handle continuous actions | Basic Q-Table methods are better suited to discrete actions |
| Example: REINFORCE | Example: Q-Learning |

# 6. REINFORCE Algorithm

REINFORCE is one of the fundamental Policy Gradient algorithms.

It is a Monte Carlo policy-gradient algorithm.

It learns an optimal policy by using the rewards obtained from completed episodes.

The name REINFORCE is commonly used for the algorithm introduced by Ronald Williams.

## 6.1 Basic idea

Suppose an AI agent is learning to play a game.

It performs a sequence of actions:
$$
A_1,A_2,A_3,A_4
$$
After completing the game, it receives a total return.

If the sequence produces a high return, the algorithm increases the probability of selecting the beneficial actions.

If it produces a low return, it adjusts the policy accordingly.

## 6.2 Mathematical formulation

The policy-gradient update for REINFORCE is:
$$
\boxed{
\theta\leftarrow\theta+
\alpha G_t
\nabla_\theta\log\pi_\theta(A_t|S_t)
}
$$
Where:

| Symbol | Meaning |
| --- | --- |
|
$$
\theta
$$
| Policy parameters |
|
$$
\alpha
$$
| Learning rate |
|
$$
G_t$ | Return from time $t
$$
|
|
$$
S_t
$$
| Current state |
|
$$
A_t
$$
| Selected action |
|
$$
\nabla_\theta
$$
| Gradient with respect to policy parameters |

The equation updates the policy in the direction that makes actions associated with higher returns more likely.

## 6.3 Numerical simulation of REINFORCE

Consider a simple agent that has two possible actions:

- Left

- Right

Suppose its policy is controlled by a parameter
$$
\theta
$$
, using a sigmoid function:
$$
P(Right)=\sigma(\theta)
$$

$$
P(Left)=1-\sigma(\theta)
$$
Initially:
$$
\theta=0
$$
Since:
$$
\sigma(0)=0.5
$$
We have:
$$
P(Right)=0.5
$$

$$
P(Left)=0.5
$$
Suppose the agent selects Right and completes an episode with return:
$$
G_t=10
$$
For this policy:
$$
\nabla_\theta\log P(Right)=1-P(Right)
$$
Therefore:
$$
=1-0.5=0.5
$$
Suppose learning rate:
$$
\alpha=0.1
$$
The parameter update is:
$$
\theta_{new}
=0+0.1(10)(0.5)
$$

$$
\boxed{\theta_{new}=0.5}
$$
Now calculate the new probability:
$$
P(Right)=\sigma(0.5)
$$

$$
\boxed{P(Right)\approx0.6225}
$$
The probability of selecting Right increases from 50% to approximately 62.25%.

This demonstrates how REINFORCE increases the probability of an action that produced a positive return.

## 6.4 Complete REINFORCE workflow

[Image: Mastering the Game of Go with Deep Neural Networks and Tree Search - FeynmanWiki]


[feynmanwiki.com](https://www.feynmanwiki.com/library/mastering-the-game-of-go-with-deep-neural-networks-lpi2?utm_source=chatgpt.com)

- Initialize policy parameters.

- Start an episode.

- Select actions using the current policy.

- Continue until the episode terminates.

- Calculate the return for each time step.

- Calculate the policy gradient.

- Update the policy parameters.

- Repeat with another episode.

## 6.5 Advantages and limitations

| Advantages | Limitations |
| --- | --- |
| Conceptually simple | High variance in gradient estimates |
| Direct policy optimization | Usually waits for complete episodes |
| Works with stochastic policies | Can require many episodes |
| Supports continuous action distributions | Learning can be unstable |

Important: REINFORCE is an On-Policy algorithm because it learns from trajectories generated by the policy being optimized.

# 7. Contextual Bandits

We have already studied the Multi-Armed Bandit problem.

In a normal Multi-Armed Bandit problem, the agent selects an action based on its estimated reward.

But what if the agent receives additional information about the current situation before selecting an action?

This leads to Contextual Bandits.

## 7.1 What is a Contextual Bandit?

A Contextual Bandit is an extension of the Multi-Armed Bandit problem in which the agent receives contextual information before selecting an action.

The agent:

- Observes the context.

- Selects an action based on that context.

- Receives a reward.

- Updates its decision-making strategy.

The context is represented by:
$$
x_t
$$
The selected action is:
$$
a_t
$$
The reward is:
$$
r_t
$$
The agent learns a policy:
$$
\pi(a|x)
$$
The important difference is that the action selection now depends on the context.

## 7.2 Practical example: Online advertisement recommendation

Suppose an online shopping website wants to display advertisements to visitors.

It has three advertisements:

- Advertisement A: Mobile phones.

- Advertisement B: Laptops.

- Advertisement C: Sports shoes.

The website receives information about a visitor.

For example:

| Contextual information | Value |
| --- | --- |
| Age group | 20–30 |
| Browsing interest | Electronics |
| Previous purchases | Mobile accessories |

This information represents the context.

The website must decide which advertisement to display.

[Image: How Digitec Galaxus trains and serves millions of personalized newsletters per week with TFX — The TensorFlow Blog]


[blog.tensorflow.org](https://blog.tensorflow.org/2021/08/how-digitec-galaxus-trains-and-serves-millions-of-personalized-newsletters-per-week-with-TFX.html?utm_source=chatgpt.com)

Suppose the estimated rewards are:

| Advertisement | Estimated click reward |
| --- | --- |
| A: Mobile phones | 0.8 |
| B: Laptops | 0.6 |
| C: Sports shoes | 0.2 |

The agent selects advertisement A.

The visitor clicks the advertisement and the website receives a reward of +1.

The agent updates its estimates based on this result.

Now suppose another visitor arrives with different context:

| Contextual information | Value |
| --- | --- |
| Age group | 30–40 |
| Browsing interest | Sports |
| Previous purchases | Sports equipment |

The estimated rewards may be:

| Advertisement | Estimated click reward |
| --- | --- |
| A: Mobile phones | 0.2 |
| B: Laptops | 0.3 |
| C: Sports shoes | 0.9 |

Now the agent selects advertisement C.

Thus, different contexts produce different decisions.

## 7.3 How is Contextual Bandit different from Multi-Armed Bandit?

| Multi-Armed Bandit | Contextual Bandit |
| --- | --- |
| Selects actions based on estimated action rewards | Selects actions based on context and estimated rewards |
| No explicit contextual information | Context is provided before action selection |
| One general action preference may be learned | Action preferences can vary with context |
| Example: Selecting a slot machine | Example: Personalized advertisements |

## 7.4 How is Contextual Bandit different from Full RL?

This is a very important distinction.

In a Contextual Bandit, the agent receives a context, chooses an action, and receives a reward.

The action does not generally affect the next context in a way that the agent must optimize.

In Full RL, actions influence future states, and the agent must consider long-term consequences.

For example:

- Contextual Bandit: Which advertisement should we show this visitor?

- Full RL: Which sequence of actions should a robot take to reach its destination?

## 7.5 Applications of Contextual Bandits

- Personalized advertisements.

- News recommendation.

- Product recommendation.

- Medical treatment selection under a contextual decision model.

- Personalized content delivery.

# 8. Full Reinforcement Learning

Now we reach the most important transition in your syllabus.

So far, we have studied:

- Multi-Armed Bandits.

- Contextual Bandits.

- Value-Based Methods.

- Policy-Based Methods.

But Bandit problems are simplified decision-making problems.

In Full Reinforcement Learning, the agent makes a sequence of decisions, and each decision can influence future states and rewards.

## 8.1 What is Full RL?

Full Reinforcement Learning is a sequential decision-making framework in which the agent interacts with an environment over time.

The action selected at one time step can change the environment's state and influence future rewards.

The interaction is:
$$
S_t\rightarrow A_t\rightarrow R_{t+1},S_{t+1}
$$
Where:

-
$$
S_t
$$
= Current state.

-
$$
A_t
$$
= Selected action.

-
$$
R_{t+1}
$$
= Reward received.

-
$$
S_{t+1}
$$
= Next state.

## 8.2 Example: Robot navigating through a maze

Suppose a robot is placed in a maze.

Its objective is to reach a destination.

[Image: Towards a Theory of Generalization in Reinforcement Learning: guest lecture by Sham Kakade – Windows On Theory]


[windowsontheory.org](https://windowsontheory.org/2021/04/24/towards-a-theory-of-generalization-in-reinforcement-learning-guest-lecture-by-sham-kakade/?utm_source=chatgpt.com)

The robot has four possible actions:
$$
A=\{Up,Down,Left,Right\}
$$
Suppose it starts from state S1.

### First decision

The robot selects Right.

The environment changes its state:
$$
S_1\xrightarrow{Right}S_2
$$
The robot receives a reward of -1.

### Second decision

Now the robot is in S2.

It selects Down.
$$
S_2\xrightarrow{Down}S_3
$$
It again receives -1.

### Third decision

It selects Right.
$$
S_3\xrightarrow{Right}S_4
$$
It receives -1.

### Fourth decision

It reaches the destination.

It receives +10.

The complete sequence is:

| Time | Current state | Action | Reward | Next state |
| --- | --- | --- | --- | --- |
| 0 | S1 | Right | -1 | S2 |
| 1 | S2 | Down | -1 | S3 |
| 2 | S3 | Right | -1 | S4 |
| 3 | S4 | Reach goal | +10 | Terminal |

Notice that the first action determines the state in which the second action is performed.

Similarly, the second action determines the state in which the third action is performed.

This is sequential decision-making.

## 8.3 Why is Full RL more complex than Bandit problems?

Consider the following comparison.

| Bandit problem | Full RL |
| --- | --- |
| Selects an action and receives reward | Selects an action and reaches a new state |
| No sequential state-transition planning | State transitions are central |
| Focuses on immediate action reward and cumulative regret | Optimizes long-term cumulative reward |
| No action-dependent future state in the standard formulation | Actions influence future states |
| Example: Selecting an advertisement | Example: Robot navigation |

## 8.4 Main objective of Full RL

The agent tries to maximize the expected cumulative discounted reward.

We call this the Return:
$$
G_t=R_{t+1}+\gamma R_{t+2}
+\gamma^2R_{t+3}+\cdots
$$
The parameter
$$
\gamma
$$
is the discount factor.

We will study this in detail in the next section.

# 9. Returns in Reinforcement Learning

Returns are one of the most fundamental concepts in RL.

The agent does not simply try to maximize the reward received immediately after an action.

It tries to maximize the total reward it can obtain in the future.

## 9.1 What is a Reward?

A reward is the immediate numerical feedback received by an agent after performing an action.

For example:

| Situation | Reward |
| --- | --- |
| Moving closer to destination | +5 |
| Hitting an obstacle | -10 |
| Reaching destination | +20 |

Reward is represented by:
$$
R_{t+1}
$$
It tells the agent how good or bad the immediate outcome was.

## 9.2 What is Return?

Return is the total accumulated future reward starting from a particular time step.

It is represented by:
$$
G_t
$$
There are two important ways of calculating returns.

### A. Undiscounted Return

In an undiscounted setting, all future rewards are added without applying a discount factor.
$$
G_t=R_{t+1}+R_{t+2}+R_{t+3}+\cdots
$$
Numerical simulation

Suppose a robot receives:

| Time step | Reward |
| --- | --- |
| 1 | +5 |
| 2 | -2 |
| 3 | +10 |
| 4 | +20 |

The total return is:
$$
G_0=5-2+10+20
$$

$$
\boxed{G_0=33}
$$
### B. Discounted Return

In discounted return, future rewards are multiplied by powers of the discount factor.

The formula is:
$$
G_t=\sum_{k=0}^{\infty}\gamma^kR_{t+k+1}
$$
Here:
$$
0\leq\gamma\leq1
$$
Let's calculate an example.

Suppose:

- First reward = +5

- Second reward = -2

- Third reward = +10

- Fourth reward = +20

- Discount factor = 0.9

Then:
$$
G_0=5+0.9(-2)+0.9^2(10)+0.9^3(20)
$$

$$
=5-1.8+8.1+14.58
$$

$$
\boxed{G_0=25.88}
$$
Notice that the discounted return (25.88) is smaller than the undiscounted return (33).

This happens because future rewards receive progressively less weight.

## 9.3 Why do we use a Discount Factor?

The discount factor determines how much importance the agent gives to future rewards.

Consider:
$$
G_0=R_1+\gamma R_2+\gamma^2R_3
$$
If:
$$
\gamma=0
$$
Then:
$$
G_0=R_1
$$
The agent considers only the immediate reward.

If:
$$
\gamma=0.9
$$
It considers future rewards, but gives them progressively lower weights.

If:
$$
\gamma=1
$$
It gives equal weight to all future rewards, assuming the return is finite or otherwise properly defined.

## 9.4 Immediate Reward versus Return

This difference is extremely important.

| Immediate Reward | Return |
| --- | --- |
| Reward received after one transition | Accumulated future rewards |
| Represented by
$$
R_{t+1}$ | Represented by $G_t
$$
|
| Describes immediate outcome | Describes long-term outcome |
| Does not itself account for later rewards | Includes future rewards, optionally discounted |

Example:

Suppose an agent has two choices.

- Action A gives +10 immediately but leads to a poor future state.

- Action B gives -2 immediately but leads to a state where it can earn +30.

A sufficiently high discount factor may make Action B better.

This is why RL optimizes returns rather than simply choosing the largest immediate reward.

## 9.5 Recursive relationship between Returns

An important mathematical relationship is:
$$
\boxed{G_t=R_{t+1}+\gamma G_{t+1}}
$$
This means:

Current return = Immediate reward + Discounted future return.

This recursive relationship is the foundation of the Bellman equations.

# 10. Value Functions in Reinforcement Learning

Now that we understand Returns, we can understand Value Functions more deeply.

The distinction is:

- Return tells us the actual accumulated rewards along a trajectory.

- Value Function tells us the expected return from a state or state-action pair under a particular policy.

In other words, a value function estimates how beneficial a particular situation is.

There are two major value functions.

## 10.1 State-Value Function
$$
V^\pi(s)
$$
The State-Value Function estimates the expected return when an agent starts from state
$$
s$ and follows policy $\pi
$$
.

Mathematically:
$$
\boxed{V^\pi(s)=\mathbb{E}_\pi[G_t|S_t=s]}
$$
### Numerical example

Suppose a robot can be in three states.

- S1: Near the starting point.

- S2: Near the destination.

- S3: At the destination.

Suppose the agent follows a fixed policy and obtains the following returns from repeated trials:

| State | Observed returns | Average return |
| --- | --- | --- |
| S1 | 5, 7, 6 | 6 |
| S2 | 10, 12, 8 | 10 |
| S3 | 20, 20, 20 | 20 |

The estimated state values are:
$$
V^\pi(S1)=\frac{5+7+6}{3}=6
$$

$$
V^\pi(S2)=\frac{10+12+8}{3}=10
$$

$$
V^\pi(S3)=20
$$
Therefore:

| State | State value |
| --- | --- |
| S1 | 6 |
| S2 | 10 |
| S3 | 20 |

The agent estimates that S3 is the most beneficial state.

These numbers are illustrative sample estimates.

## 10.2 Action-Value Function
$$
Q^\pi(s,a)
$$
The Action-Value Function estimates the expected return when the agent:

- Starts in state
$$
s
$$
.

- Takes action
$$
a
$$
.

- Follows policy
$$
\pi
$$
afterward.

Mathematically:
$$
\boxed{Q^\pi(s,a)=
\mathbb{E}_\pi[G_t|S_t=s,A_t=a]}
$$
### Numerical example

Suppose a robot is in state S1.

It has three possible actions.

| Action | Observed returns | Average return |
| --- | --- | --- |
| Left | 2, 4, 3 | 3 |
| Right | 8, 10, 12 | 10 |
| Forward | 5, 6, 7 | 6 |

Then:
$$
Q^\pi(S1,Left)=3
$$

$$
Q^\pi(S1,Right)=10
$$

$$
Q^\pi(S1,Forward)=6
$$
The best action is:
$$
\boxed{a^*=Right}
$$
## 10.3 Relationship between State Value and Action Value

This is an important examination question.

The state-value function can be calculated using the action-value function.
$$
\boxed{
V^\pi(s)=\sum_a\pi(a|s)Q^\pi(s,a)
}
$$
It means that the value of a state is the weighted average of the values of all possible actions, where the weights are the probabilities of selecting those actions under policy
$$
\pi
$$
.

### Numerical simulation

Suppose the agent has two possible actions.

| Action | Policy probability | Q-value |
| --- | --- | --- |
| Left | 0.4 | 5 |
| Right | 0.6 | 10 |

Then:
$$
V^\pi(s)=0.4(5)+0.6(10)
$$

$$
=2+6
$$

$$
\boxed{V^\pi(s)=8}
$$
Thus, the state-value function is 8.

## 10.4 Optimal Value Functions

So far, we have discussed value functions under a particular policy.

But what if we want the best possible policy?

Then we use optimal value functions.

Optimal State-Value Function:
$$
V^*(s)=\max_\pi V^\pi(s)
$$
It represents the maximum expected return achievable from state
$$
s
$$
.

Optimal Action-Value Function:
$$
Q^*(s,a)=\max_\pi Q^\pi(s,a)
$$
It represents the maximum expected return achievable after taking action
$$
a$ in state $s
$$
, followed by an optimal policy.

The optimal policy can be obtained from:
$$
\boxed{\pi^*(s)=\arg\max_a Q^*(s,a)}
$$
## 10.5 Comparison of Value Functions

| Feature | State-Value
$$
V^\pi(s)$ | Action-Value $Q^\pi(s,a)
$$
|
| --- | --- | --- |
| Evaluates | A state | A state-action pair |
| Considers | Following a policy from the state | Taking a particular action, then following a policy |
| Depends on | State and policy | State, action and policy |
| Main purpose | Evaluate states | Evaluate actions |
| Used in | Value estimation, Actor-Critic | Q-Learning, SARSA |

# 11. Markov Decision Processes (MDPs)

This is the final and one of the most important topics in your syllabus.

Almost all classical Reinforcement Learning problems can be formulated mathematically as Markov Decision Processes.

## 11.1 What is an MDP?

A Markov Decision Process is a mathematical framework used to represent sequential decision-making problems in which:

- The agent is in a particular state.

- It selects an action.

- The environment transitions to another state.

- The agent receives a reward.

An MDP satisfies the Markov property.

Let's understand this carefully.

## 11.2 What is the Markov Property?

The Markov property states that the future state depends on the current state and current action, rather than requiring the complete history of previous states and actions.

Mathematically:
$$
\boxed{
P(S_{t+1}|S_t,A_t,S_{t-1},A_{t-1},\ldots)
=
P(S_{t+1}|S_t,A_t)
}
$$
In simpler words:

If we know the current state and the action being taken, the previous history does not provide additional information about the next-state distribution.

### Example: Robot navigation

Suppose a robot is currently at position S2.

It can move either Left or Right.

To determine the probability of its next position, we need:

- Its current position.

- Its selected action.

We do not need to know every position it visited before arriving at S2, provided S2 contains all the information necessary to describe the environment for predicting the next state.

That is the Markov property.

Important: The Markov property does not mean that the next state is always predictable with certainty. It can be probabilistic.

## 11.3 Five components of an MDP

An MDP is commonly represented by the tuple:
$$
\boxed{(S,A,P,R,\gamma)}
$$
Let's understand each component.

| Component | Meaning |
| --- | --- |
| S | Set of possible states |
| A | Set of possible actions |
| P | State transition probability |
| R | Reward function |
|
$$
\gamma
$$
| Discount factor |

### A. State Space (S)

The state space contains all possible states of the environment.

Example:
$$
S=\{S1,S2,S3,S4\}
$$
These may represent four different positions of a robot.

### B. Action Space (A)

The action space contains all actions that the agent can perform.

Example:
$$
A=\{Left,Right,Up,Down\}
$$
### C. Transition Probability (P)

Transition probability describes the probability of moving from one state to another after taking an action.

It is represented by:
$$
P(s'|s,a)
$$
### Numerical example

Suppose the robot is in state S1 and selects Right.

Due to uncertainty in its movement, there are two possible outcomes:

| Next state | Probability |
| --- | --- |
| S2 | 0.8 |
| S3 | 0.2 |

Therefore:
$$
P(S2|S1,Right)=0.8
$$

$$
P(S3|S1,Right)=0.2
$$
The total probability is:
$$
0.8+0.2=1
$$
This means the transition model describes the possible next states and their probabilities.

### D. Reward Function (R)

The reward function specifies the immediate reward associated with a transition.

For example:
$$
R(S1,Right,S2)=5
$$
This means the agent receives a reward of +5 when it moves from S1 to S2 by selecting Right.

### E. Discount Factor (
$$
\gamma
$$
)

The discount factor determines the importance assigned to future rewards.
$$
0\leq\gamma\leq1
$$
A larger discount factor places greater importance on future rewards.

## 11.4 Complete MDP numerical simulation

Let's combine all five components in a single example.

Suppose a robot has three states:
$$
S=\{S1,S2,G\}
$$
Where G is the goal state.

Available actions:
$$
A=\{Left,Right\}
$$
Suppose the transition model is:

| Current state | Action | Next state | Probability |
| --- | --- | --- | --- |
| S1 | Right | S2 | 0.8 |
| S1 | Right | G | 0.2 |
| S2 | Right | G | 1.0 |
| S2 | Left | S1 | 1.0 |

Suppose the reward function is:

| Transition | Reward |
| --- | --- |
| S1 → S2 | -1 |
| S1 → G | +10 |
| S2 → G | +10 |
| S2 → S1 | -1 |

And:
$$
\gamma=0.9
$$
[Image: mdp-example]


[nexus.omscs.org](https://nexus.omscs.org/blog/single-agent-reinforcement-learning-basic-concepts-and-terminologies?utm_source=chatgpt.com)

### Step 1: Robot starts in S1

It selects Right.

There are two possible outcomes:

- 80% probability of reaching S2.

- 20% probability of reaching G directly.

### Step 2: Calculate expected immediate reward
$$
R(S1,Right)
=0.8(-1)+0.2(10)
$$

$$
=-0.8+2
$$

$$
\boxed{R(S1,Right)=1.2}
$$
### Step 3: Calculate expected future value

Suppose:
$$
V(S2)=10
$$

$$
V(G)=0
$$
We assign zero to the terminal state's future value because the episode ends upon reaching the goal.

Then:
$$
V(S1,Right)
=0.8[-1+0.9(10)]
+0.2[10+0.9(0)]
$$

$$
=0.8(8)+0.2(10)
$$

$$
=6.4+2
$$

$$
\boxed{V(S1,Right)=8.4}
$$
This tells us the expected return from selecting Right in S1, given the assumed values of the next states.

Notice that the expected immediate reward was only 1.2, but the expected total discounted return is 8.4.

This demonstrates why future rewards are important in RL.

## 11.5 Bellman Equation for an MDP

The Bellman equation can be expressed using the MDP transition and reward functions.

For a fixed policy:
$$
\boxed{
V^\pi(s)=
\sum_a\pi(a|s)
\sum_{s'}P(s'|s,a)
\left[
R(s,a,s')+\gamma V^\pi(s')
\right]
}
$$
Let's understand its meaning.

- Consider all possible actions.

- Consider the probability of selecting each action under the policy.

- Consider all possible next states.

- Calculate the immediate reward.

- Add the discounted value of the next state.

- Calculate the expected value.

This equation provides the mathematical foundation for evaluating a policy in an MDP.

## 11.6 Types of MDPs

MDPs can also be classified according to their environment and time structure.

| Type | Explanation |
| --- | --- |
| Deterministic MDP | Each state-action pair has a predictable next state |
| Stochastic MDP | A state-action pair can lead to multiple next states probabilistically |
| Finite-horizon MDP | Decision-making occurs over a fixed number of time steps |
| Infinite-horizon MDP | Decision-making has no fixed terminal time |
| Episodic MDP | Interaction ends in a terminal state |
| Continuing MDP | Interaction continues without a natural terminal state |

For example, a robot moving perfectly on a controlled grid may be modelled as a deterministic MDP, whereas a robot moving on a slippery surface may require a stochastic MDP.

# 12. Complete comparison of all topics

This is a useful revision table for your examination.

| Topic | Central idea | Example |
| --- | --- | --- |
| Introduction to RL | Learning through interaction and rewards | Robot navigation |
| Bandit Optimalities | Selecting the best action to maximize rewards | Slot machines |
| Value-Based Methods | Learning state/action values | Q-Learning |
| Policy Gradient Methods | Directly optimizing policy parameters | Policy gradient |
| Policy Search | Searching for an optimal policy | Robot control |
| REINFORCE | Monte Carlo policy-gradient learning | Game-playing agent |
| Contextual Bandits | Selecting actions based on context | Advertisements |
| Full RL | Sequential decisions with state transitions | Maze navigation |
| Returns | Accumulated future rewards | Discounted reward calculation |
| Value Functions | Expected return from states/actions |
$$
V(s)$, $Q(s,a)
$$
|
| MDPs | Mathematical model of sequential decisions | Stochastic robot environment |

# 13. How all these topics are connected

The following is the conceptual relationship you should remember:

Reinforcement Learning
Agent learns through interaction

Bandit Problems
Simple action selection

Full RL
Sequential decisions

Mathematical Foundation

MDPs, Rewards, Returns and Value Functions

Value-Based
Q-Learning, SARSA, DQN

Policy-Based
Policy Search, REINFORCE

Improved Decision-Making Policy
Maximize expected cumulative reward

Contextual Bandits bridge ordinary bandits and full RL. Actor-Critic combines value estimation and policy optimization.

## 14. Suggested order for studying these topics

Although you provided a particular syllabus order, I recommend understanding the mathematical concepts in the following order:

- Introduction to RL.

- Multi-Armed Bandits and Bandit Optimality.

- Contextual Bandits.

- Markov Decision Processes.

- Returns and Discount Factors.

- State-Value and Action-Value Functions.

- Bellman Equations.

- Value-Based Methods.

- Policy Search.

- Policy Gradient Methods.

- REINFORCE.

This order helps establish the mathematical foundations before studying the algorithms.

One particularly important recommendation: Do not study Q-Learning, Policy Gradients, and REINFORCE as isolated algorithms. First understand the relationship between MDPs, returns, value functions, and policies. Once those concepts are clear, the algorithms become much easier to derive and understand.

For the next study session, I can teach you the complete numerical derivation of an MDP, including its transition-probability matrix, reward matrix, Bellman equations, state-value calculations, and optimal policy. That would be an excellent foundation for the remaining RL algorithms.

Would you also like a new numerical RL practice problem each day?

📘

Send a daily RL numerical practice problem

Tap to set up

## Teacher prompt

Dynamic Programming and Monte carlo methods: Lpi Convergence, Value Iteration, Policy Iteration, Dynamic  Programming

## ChatGPT response

# Dynamic Programming and Monte Carlo Methods in Reinforcement Learning

These topics are important because they explain how an RL agent calculates value functions, evaluates policies, improves policies, and eventually finds an optimal policy.

We will cover the topics in your syllabus:

- Dynamic Programming (DP)

- Policy Evaluation

- Policy Improvement

- Policy Iteration

- Value Iteration

- Policy Iteration Convergence (LPI Convergence)

- Monte Carlo Methods

- Dynamic Programming versus Monte Carlo Methods

First, let's understand why these methods are needed.

# 1. Why do we need Dynamic Programming in RL?

Recall that the objective of Reinforcement Learning is to find an optimal policy that maximizes the expected cumulative reward.

Suppose a robot is placed inside a maze.

[Image: Towards a Theory of Generalization in Reinforcement Learning: guest lecture by Sham Kakade – Windows On Theory]


[windowsontheory.org](https://windowsontheory.org/2021/04/24/towards-a-theory-of-generalization-in-reinforcement-learning-guest-lecture-by-sham-kakade/?utm_source=chatgpt.com)

The robot has several possible actions:
$$
A=\{Up,Down,Left,Right\}
$$
It must learn which actions will help it reach the destination while maximizing its total reward.

For this purpose, we need to calculate:

- How valuable each state is.

- How valuable each action is.

- Which action should be selected in each state.

- Which policy produces the maximum expected reward.

Dynamic Programming provides mathematical techniques to solve these problems when the environment's model is known.

## 1.1 What is Dynamic Programming?

Dynamic Programming is an algorithmic technique that solves a complex problem by breaking it into smaller, interconnected subproblems.

In Reinforcement Learning, DP uses:

- State transition probabilities.

- Reward functions.

- Bellman equations.

The objective is to calculate optimal value functions and policies.

Important requirement: Classical Dynamic Programming assumes that the environment's model is known.

That means we know:
$$
P(s'|s,a)
$$
and
$$
R(s,a,s')
$$
where:

-
$$
P(s'|s,a)
$$
represents transition probabilities.

-
$$
R(s,a,s')
$$
represents rewards.

The agent can use this information to calculate the expected future rewards without having to discover the transition model through trial and error.

## 1.2 How does Dynamic Programming work?

Suppose a robot has three states:
$$
S=\{S1,S2,G\}
$$
Where G is the destination.

Assume:

- Moving from S1 to S2 gives reward -1.

- Moving from S2 to G gives reward +10.

- G is a terminal state.

## Simple state-transition environment

S1
Start

S2
Intermediate

G
Goal

Reward: -1Reward: +10

Suppose the discount factor is:
$$
\gamma=0.9
$$
We know that:
$$
V(G)=0
$$
because G is terminal.

Now calculate the value of S2:
$$
V(S2)=10+0.9(0)
$$

$$
\boxed{V(S2)=10}
$$
Next, calculate the value of S1:
$$
V(S1)=-1+0.9(10)
$$

$$
\boxed{V(S1)=8}
$$
Thus, by calculating the value of a simpler state first, we can calculate the value of the preceding state.

This is the basic intuition behind Dynamic Programming.

# 2. Policy Evaluation

Before understanding Policy Iteration and Value Iteration, we must understand Policy Evaluation.

## 2.1 What is Policy Evaluation?

Policy Evaluation is the process of calculating the value function of a given policy.

Suppose an agent follows a fixed policy:
$$
\pi
$$
We want to determine how much expected cumulative reward the agent will obtain by following this policy from each state.

We calculate:
$$
\boxed{V^\pi(s)}
$$
This is called the state-value function under policy
$$
\pi
$$
.

## 2.2 Bellman Expectation Equation

Policy Evaluation uses the Bellman Expectation Equation:
$$
\boxed{
V^\pi(s)=
\sum_a\pi(a|s)
\sum_{s'}P(s'|s,a)
\left[
R(s,a,s')+\gamma V^\pi(s')
\right]
}
$$
Let's understand the equation.

- Consider the probability of selecting each action under policy
$$
\pi
$$
.

- Consider the probability of reaching each possible next state.

- Calculate the immediate reward.

- Add the discounted value of the next state.

- Calculate the expected value.

## 2.3 Numerical simulation of Policy Evaluation

Consider a robot that can move between two states, A and B.

Assume the robot follows a fixed policy.

The environment behaves as follows:

| Current state | Action | Next state | Reward |
| --- | --- | --- | --- |
| A | Right | B | +5 |
| B | Left | A | +2 |

Assume:
$$
\gamma=0.9
$$
The Bellman equations are:
$$
V^\pi(A)=5+0.9V^\pi(B)
$$

$$
V^\pi(B)=2+0.9V^\pi(A)
$$
We need to calculate the state values.

Step 1: Substitute the second equation into the first.
$$
V^\pi(A)=5+0.9[2+0.9V^\pi(A)]
$$

$$
=5+1.8+0.81V^\pi(A)
$$

$$
V^\pi(A)-0.81V^\pi(A)=6.8
$$

$$
0.19V^\pi(A)=6.8
$$

$$
\boxed{V^\pi(A)=35.7895}
$$
Step 2: Calculate the value of B.
$$
V^\pi(B)=2+0.9(35.7895)
$$

$$
\boxed{V^\pi(B)=34.2105}
$$
Policy evaluated
We have successfully calculated the values of both states under the given policy.

Notice that the values are relatively high because the agent repeatedly moves between A and B and continues receiving rewards.

This is a continuing task with a discount factor less than one.

## 2.4 Iterative Policy Evaluation

In practice, we can calculate state values iteratively instead of solving simultaneous equations.

The update equation is:
$$
V_{k+1}(s)=
\sum_a\pi(a|s)\sum_{s'}P(s'|s,a)
[R(s,a,s')+\gamma V_k(s')]
$$
Suppose initially:
$$
V_0(A)=0,\quad V_0(B)=0
$$
First iteration:
$$
V_1(A)=5+0.9(0)=5
$$

$$
V_1(B)=2+0.9(0)=2
$$
Second iteration:
$$
V_2(A)=5+0.9(2)=6.8
$$

$$
V_2(B)=2+0.9(5)=6.5
$$
Third iteration:
$$
V_3(A)=5+0.9(6.5)=10.85
$$

$$
V_3(B)=2+0.9(6.8)=8.12
$$
Let's observe the progression.

| Iteration | V(A) | V(B) |
| --- | --- | --- |
| 0 | 0 | 0 |
| 1 | 5.00 | 2.00 |
| 2 | 6.80 | 6.50 |
| 3 | 10.85 | 8.12 |
| 4 | 12.31 | 11.77 |
| 5 | 15.59 | 13.08 |

The values gradually approach:
$$
V^\pi(A)=35.7895
$$

$$
V^\pi(B)=34.2105
$$
This process is called Iterative Policy Evaluation.

# 3. Policy Improvement

After evaluating a policy, the next question is:

Can we improve the current policy by selecting better actions?

This is the purpose of Policy Improvement.

## 3.1 What is Policy Improvement?

Policy Improvement is the process of modifying an existing policy to obtain a better policy.

Suppose an agent is following a policy:
$$
\pi
$$
We evaluate this policy and calculate:
$$
V^\pi(s)
$$
Now we examine all possible actions in each state and identify whether another action can produce a higher expected reward.

We use the action-value calculation:
$$
Q^\pi(s,a)=
\sum_{s'}P(s'|s,a)
[R(s,a,s')+\gamma V^\pi(s')]
$$
The improved policy is:
$$
\boxed{
\pi'(s)=\arg\max_a Q^\pi(s,a)
}
$$
In simple words, choose the action that provides the highest expected reward, considering both immediate and future rewards.

## 3.2 Numerical simulation

Suppose a robot is currently in state A.

It has three possible actions:

- Left

- Right

- Forward

After evaluating its current policy, we have the following information:

| Action | Immediate reward | Next-state value |
| --- | --- | --- |
| Left | 2 | 5 |
| Right | 4 | 10 |
| Forward | 6 | 3 |

Assume:
$$
\gamma=0.9
$$
For simplicity, assume each action leads deterministically to its listed next state.

Calculate the expected action values.

For Left:
$$
Q(A,Left)=2+0.9(5)
$$

$$
=6.5
$$
For Right:
$$
Q(A,Right)=4+0.9(10)
$$

$$
=13
$$
For Forward:
$$
Q(A,Forward)=6+0.9(3)
$$

$$
=8.7
$$
Therefore:

| Action | Q-value |
| --- | --- |
| Left | 6.5 |
| Right | 13 |
| Forward | 8.7 |

The optimal action among these choices is Right.

The policy is therefore improved to:
$$
\boxed{\pi'(A)=Right}
$$
Notice something important.

Forward gives the highest immediate reward (+6), but Right provides the highest expected total reward (13).

This is why policy improvement considers future state values rather than only immediate rewards.

## 3.3 Policy Improvement Theorem

The Policy Improvement Theorem states that if a new policy chooses actions that are at least as good as the actions selected by the previous policy, according to the previous policy's action-value function, then the new policy is at least as good as the previous policy.

Mathematically:
$$
Q^\pi(s,\pi'(s))\geq V^\pi(s)
$$
implies:
$$
\boxed{V^{\pi'}(s)\geq V^\pi(s)}
$$
This means that the improved policy cannot perform worse than the previous policy, under the standard MDP assumptions.

# 4. Policy Iteration

Now we combine the two operations we have just studied:

- Policy Evaluation.

- Policy Improvement.

This combination is called Policy Iteration.

## 4.1 What is Policy Iteration?

Policy Iteration is a Dynamic Programming algorithm used to find an optimal policy by repeatedly evaluating and improving policies.

The algorithm starts with an arbitrary policy and gradually improves it until it becomes optimal.

The basic idea is:
$$
\boxed{
\text{Policy Evaluation}
\rightarrow
\text{Policy Improvement}
\rightarrow
\text{Repeat}
}
$$
[Image: 【强化学习教程——01_强化学习基石】第03章_动态规划与策略迭代 - 技术栈]


[jishuzhan.net](https://jishuzhan.net/article/2022827120410558466?utm_source=chatgpt.com)

## 4.2 Step-by-step working of Policy Iteration

Step 1: Initialize a policy

Suppose a robot can move Left or Right.

Initially, assume:
$$
\pi_0(A)=Left
$$

$$
\pi_0(B)=Left
$$
The initial policy is arbitrary.

Step 2: Evaluate the current policy

Calculate:
$$
V^{\pi_0}(A),\quad V^{\pi_0}(B)
$$
using the Bellman expectation equation.

Step 3: Improve the policy

Calculate the Q-value of every available action.

Choose the action with the highest Q-value.

This produces a new policy:
$$
\pi_1
$$
Step 4: Evaluate the improved policy

Calculate:
$$
V^{\pi_1}(A),\quad V^{\pi_1}(B)
$$
Step 5: Improve the policy again

Check whether another action provides a higher expected return.

If so, update the policy again.

Step 6: Check convergence

If the policy no longer changes after improvement, the algorithm has converged to an optimal policy (assuming exact policy evaluation and a finite discounted MDP).

## 4.3 Complete numerical simulation of Policy Iteration

Consider the following simple environment.

There are two states:
$$
S=\{A,B\}
$$
There are two possible actions:
$$
A=\{Left,Right\}
$$
The environment has the following transition and reward structure:

| Current state | Action | Next state | Reward |
| --- | --- | --- | --- |
| A | Left | A | +2 |
| A | Right | B | +5 |
| B | Left | A | +1 |
| B | Right | B | +3 |

Assume:
$$
\gamma=0.5
$$
Initially, choose the policy:
$$
\pi_0(A)=Left
$$

$$
\pi_0(B)=Left
$$
### Iteration 1: Policy Evaluation

Under the initial policy:

- At A, the robot chooses Left and remains at A.

- At B, the robot chooses Left and moves to A.

Therefore:
$$
V^{\pi_0}(A)=2+0.5V^{\pi_0}(A)
$$
Rearranging:
$$
0.5V^{\pi_0}(A)=2
$$

$$
\boxed{V^{\pi_0}(A)=4}
$$
For state B:
$$
V^{\pi_0}(B)=1+0.5V^{\pi_0}(A)
$$

$$
=1+0.5(4)
$$

$$
\boxed{V^{\pi_0}(B)=3}
$$
So the first policy has the following values:

| State | Value |
| --- | --- |
| A | 4 |
| B | 3 |

### Iteration 1: Policy Improvement

Now calculate the action values at A.

For Left:
$$
Q(A,Left)=2+0.5(4)=4
$$
For Right:
$$
Q(A,Right)=5+0.5(3)=6.5
$$
Therefore, choose Right.

Now calculate the action values at B.

For Left:
$$
Q(B,Left)=1+0.5(4)=3
$$
For Right:
$$
Q(B,Right)=3+0.5(3)=4.5
$$
Therefore, choose Right.

The improved policy becomes:
$$
\boxed{
\pi_1(A)=Right,\quad
\pi_1(B)=Right
}
$$
### Iteration 2: Policy Evaluation

Under the new policy, the robot always chooses Right.

Therefore:
$$
V^{\pi_1}(A)=5+0.5V^{\pi_1}(B)
$$

$$
V^{\pi_1}(B)=3+0.5V^{\pi_1}(B)
$$
First, solve the second equation:
$$
V^{\pi_1}(B)-0.5V^{\pi_1}(B)=3
$$

$$
0.5V^{\pi_1}(B)=3
$$

$$
\boxed{V^{\pi_1}(B)=6}
$$
Now:
$$
V^{\pi_1}(A)=5+0.5(6)
$$

$$
\boxed{V^{\pi_1}(A)=8}
$$
### Iteration 2: Policy Improvement

Check whether any action is better.

At A:
$$
Q(A,Left)=2+0.5(8)=6
$$

$$
Q(A,Right)=5+0.5(6)=8
$$
Right is still better.

At B:
$$
Q(B,Left)=1+0.5(8)=5
$$

$$
Q(B,Right)=3+0.5(6)=6
$$
Right is still better.

Therefore, the policy remains unchanged.
Optimal policy reached
$$
\boxed{
\pi^*(A)=Right,\quad \pi^*(B)=Right
}
$$
The corresponding optimal state values are:
$$
\boxed{V^*(A)=8,\quad V^*(B)=6}
$$
## 4.4 Summary of Policy Iteration

| Iteration | Policy at A | Policy at B | V(A) | V(B) |
| --- | --- | --- | --- | --- |
| Initial | Left | Left | 4 | 3 |
| 1 | Right | Right | 8 | 6 |
| 2 | Right | Right | 8 | 6 |

Notice that the second iteration confirms that no further policy improvement is possible.

This is the essence of Policy Iteration.

# 5. Value Iteration

Now let's understand another important Dynamic Programming algorithm.

Policy Iteration repeatedly performs two separate operations:

- Policy Evaluation.

- Policy Improvement.

But what if we combine these operations into one update equation?

This leads to Value Iteration.

## 5.1 What is Value Iteration?

Value Iteration is a Dynamic Programming algorithm that directly calculates the optimal value function by repeatedly applying the Bellman Optimality Equation.

Instead of completely evaluating a policy first and then improving it, Value Iteration updates state values using the best possible action at every iteration.

Its update equation is:
$$
\boxed{
V_{k+1}(s)=
\max_a\sum_{s'}P(s'|s,a)
\left[
R(s,a,s')+\gamma V_k(s')
\right]
}
$$
The important difference is the presence of:
$$
\max_a
$$
This means that at each iteration, the algorithm considers the best available action.

## 5.2 How does Value Iteration work?

- Initialize all state values, usually to zero.

- For each state, examine all possible actions.

- Calculate the expected reward for each action using the previous state values.

- Select the maximum expected value.

- Update the state value.

- Repeat until the values converge.

- Extract the optimal policy from the final values.

[Image: PPT - CS 188: Artificial Intelligence PowerPoint Presentation, free download - ID:5985275]


[slideserve.com](https://www.slideserve.com/jelani-norman/cs-188-artificial-intelligence?utm_source=chatgpt.com)

## 5.3 Numerical simulation of Value Iteration

Let's use the same environment.

| Current state | Action | Next state | Reward |
| --- | --- | --- | --- |
| A | Left | A | +2 |
| A | Right | B | +5 |
| B | Left | A | +1 |
| B | Right | B | +3 |

Assume:
$$
\gamma=0.5
$$
Initially:
$$
V_0(A)=0
$$

$$
V_0(B)=0
$$
### Iteration 1

For state A:

Left:
$$
2+0.5(0)=2
$$
Right:
$$
5+0.5(0)=5
$$
Select the maximum:
$$
V_1(A)=\max(2,5)=5
$$
For state B:

Left:
$$
1+0.5(0)=1
$$
Right:
$$
3+0.5(0)=3
$$
Therefore:
$$
V_1(B)=\max(1,3)=3
$$
The first iteration produces:

| State | Value |
| --- | --- |
| A | 5 |
| B | 3 |

### Iteration 2

Use the previous values:
$$
V_1(A)=5,\quad V_1(B)=3
$$
For A:

Left:
$$
2+0.5(5)=4.5
$$
Right:
$$
5+0.5(3)=6.5
$$
Therefore:
$$
V_2(A)=6.5
$$
For B:

Left:
$$
1+0.5(5)=3.5
$$
Right:
$$
3+0.5(3)=4.5
$$
Therefore:
$$
V_2(B)=4.5
$$
The second iteration produces:

| State | Value |
| --- | --- |
| A | 6.5 |
| B | 4.5 |

### Iteration 3

For A:
$$
V_3(A)=\max[2+0.5(6.5),5+0.5(4.5)]
$$

$$
=\max[5.25,7.25]
$$

$$
\boxed{V_3(A)=7.25}
$$
For B:
$$
V_3(B)=\max[1+0.5(6.5),3+0.5(4.5)]
$$

$$
=\max[4.25,5.25]
$$

$$
\boxed{V_3(B)=5.25}
$$
### Iteration 4

For A:
$$
V_4(A)=\max[2+0.5(7.25),5+0.5(5.25)]
$$

$$
=\max[5.625,7.625]
$$

$$
\boxed{V_4(A)=7.625}
$$
For B:
$$
V_4(B)=\max[1+0.5(7.25),3+0.5(5.25)]
$$

$$
=\max[4.625,5.625]
$$

$$
\boxed{V_4(B)=5.625}
$$
### Complete iteration table

| Iteration | V(A) | V(B) |
| --- | --- | --- |
| 0 | 0 | 0 |
| 1 | 5 | 3 |
| 2 | 6.5 | 4.5 |
| 3 | 7.25 | 5.25 |
| 4 | 7.625 | 5.625 |
| 5 | 7.8125 | 5.8125 |
| 6 | 7.90625 | 5.90625 |
| Convergence | 8 | 6 |

Converged optimal values
$$
\boxed{V^*(A)=8,\quad V^*(B)=6}
$$
The optimal policy is obtained by choosing the action that maximizes the Bellman expression.
$$
\boxed{
\pi^*(A)=Right,\quad\pi^*(B)=Right
}
$$
Notice that Value Iteration and Policy Iteration produced the same optimal result, but followed different computational procedures.

# 6. Policy Iteration Convergence (LPI Convergence)

Your syllabus mentions "LPI Convergence". I will interpret this as convergence of Policy Iteration (PI), which is closely related to the policy-improvement process.

## 6.1 What is convergence?

Convergence means that repeated updates eventually reach a stable result.

In Policy Iteration, convergence means that the policy can no longer be improved.

Suppose the algorithm generates policies:
$$
\pi_0,\pi_1,\pi_2,\ldots
$$
Each new policy is obtained by improving the previous policy.
$$
\pi_0\rightarrow\pi_1\rightarrow\pi_2
\rightarrow\cdots\rightarrow\pi^*
$$
When the policy stops changing, we have reached a policy that is optimal under the standard finite-MDP assumptions.

## 6.2 Why does Policy Iteration converge?

There are three important reasons.

Reason 1: Every improvement produces a policy that is at least as good as the previous policy.

According to the Policy Improvement Theorem:
$$
V^{\pi_{k+1}}(s)\geq V^{\pi_k}(s)
$$
Therefore, the expected state values cannot decrease as a result of exact policy improvement.

Reason 2: The number of deterministic policies is finite.

Suppose an MDP has:

- 3 states.

- 2 possible actions per state.

The total number of deterministic policies is:
$$
2^3=8
$$
Therefore, there are only eight possible deterministic policies.

Reason 3: Policy Improvement eventually reaches a stable policy.

Since each improvement produces a policy that is at least as good, the process eventually reaches a policy for which no better action can be selected.

That policy is optimal.

## 6.3 How do we identify convergence?

A common stopping condition is:
$$
\boxed{\pi_{k+1}=\pi_k}
$$
This means that the improved policy is identical to the previous policy.

For example:

| Iteration | Policy | Result |
| --- | --- | --- |
| 0 | Left, Left | Initial |
| 1 | Right, Right | Improved |
| 2 | Right, Right | Unchanged |

Since the policy does not change in iteration 2, the algorithm terminates.

## 6.4 Policy Iteration versus Value Iteration

| Policy Iteration | Value Iteration |
| --- | --- |
| Evaluates a policy and then improves it | Directly updates optimal state values |
| Uses Bellman Expectation Equation during evaluation | Uses Bellman Optimality Equation |
| Policy evaluation can require many updates | Combines evaluation and improvement in each update |
| Stops when the policy becomes stable | Stops when value changes become sufficiently small |
| May use more computation per policy improvement | Often uses simpler updates per iteration |

Important: Both algorithms converge to optimal values and policies for a finite discounted MDP under their standard exact-update assumptions.

# 7. Monte Carlo Methods in Reinforcement Learning

Now let's study the second major part of your syllabus.

So far, we have studied Dynamic Programming.

Remember that DP requires a known environment model:
$$
P(s'|s,a)
$$
and:
$$
R(s,a,s')
$$
But what if we do not know the transition probabilities and reward model?

For example, suppose an agent is playing a game, and we cannot mathematically describe all the game's transition probabilities.

Can the agent still learn?

Yes. We can use Monte Carlo Methods.

## 7.1 What is the Monte Carlo Method?

Monte Carlo Methods are learning techniques that estimate expected values using actual samples or experiences.

In Reinforcement Learning, the agent interacts with the environment, completes episodes, observes the rewards, and calculates returns.

It then uses these returns to estimate the value functions.

The key idea is:

Instead of calculating expected future rewards using a known mathematical model, the agent estimates them using observed experience.

[Image: Reinforcement Learning: Monte Carlo Method | by Renu Khandelwal | Medium]


[arshren.medium.com](https://arshren.medium.com/reinforcement-learning-monte-carlo-method-3cb099704621?utm_source=chatgpt.com)

## 7.2 Example: Learning to play a game

Suppose an agent plays a game.

It completes three episodes.

The final returns are:

| Episode | Total return |
| --- | --- |
| 1 | 10 |
| 2 | 20 |
| 3 | 30 |

The agent estimates the expected return as:
$$
V(s)=\frac{10+20+30}{3}
$$

$$
\boxed{V(s)=20}
$$
Therefore, the estimated value of the starting state is 20.

As the agent completes more episodes, the estimate can become more accurate.

## 7.3 Monte Carlo Policy Evaluation

Monte Carlo Policy Evaluation estimates the state-value function of a fixed policy using observed returns.

Suppose an agent follows policy
$$
\pi
$$
.

We want to estimate:
$$
V^\pi(s)=\mathbb{E}_\pi[G_t|S_t=s]
$$
The agent:

- Follows the policy.

- Completes an episode.

- Calculates the return from each visited state.

- Updates the estimated state value.

- Repeats the process.

### Numerical simulation

Suppose state A is visited in four different episodes.

The observed returns from A are:
$$
10,\ 20,\ 15,\ 25
$$
The estimated state value is:
$$
V(A)=\frac{10+20+15+25}{4}
$$

$$
\boxed{V(A)=17.5}
$$
This is the Monte Carlo estimate of the value of state A.

Notice that we did not need to know the transition probabilities of the environment.

We only needed the actual returns observed during episodes.

# 8. Types of Monte Carlo Methods

Two important types are:

- First-Visit Monte Carlo.

- Every-Visit Monte Carlo.

## 8.1 First-Visit Monte Carlo

In First-Visit Monte Carlo, we use only the return obtained after the first occurrence of a particular state in an episode.

Suppose an episode contains the following sequence:
$$
A\rightarrow B\rightarrow A\rightarrow C\rightarrow G
$$
Notice that state A occurs twice.

In First-Visit Monte Carlo, we calculate the return from the first occurrence of A only.

We ignore the second occurrence of A for that episode's First-Visit estimate.

### Numerical example

Suppose the episode provides these rewards:

| Transition | Reward |
| --- | --- |
| First A → B | +2 |
| B → A | +3 |
| Second A → C | +4 |
| C → G | +10 |

Assume:
$$
\gamma=1
$$
The return from the first occurrence of A is:
$$
G(A)=2+3+4+10
$$

$$
\boxed{G(A)=19}
$$
The return from the second occurrence of A is:
$$
G(A)=4+10=14
$$
First-Visit Monte Carlo uses 19 for this episode's estimate of A.

## 8.2 Every-Visit Monte Carlo

In Every-Visit Monte Carlo, we use the return from every occurrence of a state.

Using the same episode:
$$
A\rightarrow B\rightarrow A\rightarrow C\rightarrow G
$$
The two returns for A are:

- First occurrence: 19.

- Second occurrence: 14.

Therefore, the average return is:
$$
V(A)=\frac{19+14}{2}
$$

$$
\boxed{V(A)=16.5}
$$
Both occurrences contribute to the estimate.

## 8.3 First-Visit versus Every-Visit Monte Carlo

| First-Visit MC | Every-Visit MC |
| --- | --- |
| Uses first occurrence of a state in an episode | Uses every occurrence |
| One return per state per episode | Multiple returns possible per episode |
| Ignores later occurrences in the same episode | Includes later occurrences |
| Estimates state values using first visits | Estimates state values using all visits |

Both methods can provide consistent value estimates under suitable assumptions and sufficient sampling.

# 9. Monte Carlo Control

So far, we have used Monte Carlo methods to estimate the value of a fixed policy.

But can we use Monte Carlo methods to find an optimal policy?

Yes. This is called Monte Carlo Control.

Its objective is to find:
$$
\pi^*
$$
the optimal policy.

The algorithm follows the general process:

- Start with an initial policy.

- Generate episodes using that policy.

- Calculate returns.

- Estimate action values
$$
Q(s,a)
$$
.

- Improve the policy by selecting better actions.

- Repeat until the policy becomes sufficiently good.

The key difference is that Monte Carlo Control estimates action values using sampled episodes, rather than using a known transition model.

## 9.1 Numerical example

Suppose a robot in state A has two possible actions:

- Left.

- Right.

After several episodes, the agent obtains:

| Action | Observed returns | Average return |
| --- | --- | --- |
| Left | 2, 4, 6 | 4 |
| Right | 8, 10, 12 | 10 |

Therefore:
$$
Q(A,Left)=4
$$

$$
Q(A,Right)=10
$$
The agent improves its policy:
$$
\boxed{\pi(A)=Right}
$$
By continuing to collect experience and update the action-value estimates, it can improve its policy.

## 9.2 Exploration in Monte Carlo Control

There is an important problem.

Suppose the agent always chooses the action with the highest estimated value.

Then it may never explore other actions.

To address this, Monte Carlo Control can use:

- Epsilon-greedy policies.

- Exploring starts, where episodes can begin from different state-action pairs.

Exploration helps the agent gather sufficient information about alternative actions.

# 10. Dynamic Programming versus Monte Carlo Methods

This is a very important comparison for examinations.

Both methods are used to estimate value functions and find good policies, but they use different approaches.

| Feature | Dynamic Programming | Monte Carlo |
| --- | --- | --- |
| Environment model | Requires known model | Does not require known model |
| Learning approach | Bellman equations | Actual sampled returns |
| Experience | Uses transition and reward model | Uses completed episodes |
| Value calculation | Expected values using transition probabilities | Average of observed returns |
| Bootstrapping | Yes | No |
| Episode completion | Not necessarily required | Generally required |
| Policy Evaluation | Bellman Expectation Equation | Sampled returns |
| Policy Improvement | Uses model and action values | Uses estimated action values |
| Examples | Policy Iteration, Value Iteration | First-Visit MC, Every-Visit MC |

## 10.1 What is Bootstrapping?

Bootstrapping means updating an estimate using another estimated value.

For example, in TD or DP:
$$
V(s)\leftarrow r+\gamma V(s')
$$
Here, we use the estimated value of the next state to update the current state value.

In Monte Carlo:
$$
V(s)=\text{Average of observed returns}
$$
We use actual returns from completed episodes rather than estimated next-state values.

Therefore:

- DP uses bootstrapping.

- Monte Carlo does not use bootstrapping.

## 10.2 Dynamic Programming versus Monte Carlo: A practical example

Suppose a robot starts from state A and eventually reaches the destination.

It receives the following rewards:
$$
+5,\ +10,\ +20
$$
Assume:
$$
\gamma=0.9
$$
Using Monte Carlo:

The return is calculated after the episode:
$$
G_0=5+0.9(10)+0.9^2(20)
$$

$$
=5+9+16.2
$$

$$
\boxed{G_0=30.2}
$$
The agent uses this actual observed return to update its estimate.

Using Dynamic Programming:

Suppose the environment model is known and the transitions are deterministic.

We know:
$$
V(C)=20
$$
Then:
$$
V(B)=10+0.9(20)=28
$$
Finally:
$$
V(A)=5+0.9(28)
$$

$$
\boxed{V(A)=30.2}
$$
Both methods can obtain the same result in this deterministic example.

However, their methods of obtaining it are different.

# 11. Policy Iteration versus Value Iteration versus Monte Carlo

Let's put the three approaches together.

| Feature | Policy Iteration | Value Iteration | Monte Carlo |
| --- | --- | --- | --- |
| Requires environment model | Yes | Yes | No |
| Main objective | Find optimal policy | Find optimal value function and policy | Estimate values and improve policy |
| Uses Bellman equation | Expectation equation and improvement | Optimality equation | No Bellman update required |
| Complete episodes needed | No | No | Generally yes |
| Uses sampled experience | No, in classical DP | No, in classical DP | Yes |
| Bootstrapping | Yes | Yes | No |

# 12. Important mathematical formulas for examination

These are the formulas I recommend keeping together in your notes.

1. Bellman Expectation Equation
$$
V^\pi(s)=
\sum_a\pi(a|s)\sum_{s'}P(s'|s,a)
[R+\gamma V^\pi(s')]
$$
2. Policy Improvement
$$
\pi'(s)=\arg\max_a Q^\pi(s,a)
$$
3. Policy Iteration
$$
\text{Evaluation}\rightarrow
\text{Improvement}\rightarrow\text{Repeat}
$$
4. Value Iteration
$$
V_{k+1}(s)=
\max_a\sum_{s'}P(s'|s,a)
[R+\gamma V_k(s')]
$$
5. Policy Iteration convergence
$$
\pi_{k+1}=\pi_k
$$
6. Monte Carlo State-Value Estimation
$$
V(s)=\frac{1}{N(s)}
\sum_{i=1}^{N(s)}G_i(s)
$$
7. Monte Carlo Return
$$
G_t=\sum_{k=0}^{T-t-1}
\gamma^kR_{t+k+1}
$$
# 13. Test your understanding

Try these five questions to check whether you have understood the concepts.

RL practice test
0/5 answered

1. What is the primary requirement of classical Dynamic Programming in RL?

A completed episode

A known environment model

A neural network

A labelled dataset

2. Which two operations are repeatedly performed in Policy Iteration?

Exploration and exploitation

Policy evaluation and policy improvement

Gradient descent and backpropagation

Sampling and classification

3. What is the main difference between Value Iteration and Policy Iteration?

Value Iteration uses no rewards

Value Iteration combines optimal action selection with value updates

Policy Iteration uses no Bellman equations

They are identical

4. Which method estimates values using complete episode returns?

Value Iteration

Policy Evaluation using DP

Monte Carlo

Bellman optimality update

5. Which method uses bootstrapping?

Monte Carlo

Dynamic Programming

First-Visit Monte Carlo

Every-Visit Monte Carlo

## 14. What should you study next?

I recommend the following progression:

- Dynamic Programming: Solve a larger grid-world problem using both Policy Iteration and Value Iteration.

- Monte Carlo: Perform a complete First-Visit and Every-Visit simulation.

- Temporal Difference Learning: Understand TD(0), SARSA, and Q-Learning.

- Function Approximation: Understand how neural networks estimate value functions.

One small clarification: I interpreted "LPI Convergence" as Policy Iteration convergence. If LPI is a separate abbreviation in your lecture notes, share the relevant syllabus page so I can explain the exact topic.

Would you like a daily numerical RL exercise covering these algorithms?

🧮

Send a daily RL numerical exercise

Tap to set up

## Teacher prompt

Discuss the MDP for RL.

## ChatGPT response

# Markov Decision Process (MDP) in Reinforcement Learning

A Markov Decision Process (MDP) is the mathematical framework used to describe how an agent makes decisions in an environment when the outcomes of its actions are uncertain and rewards are received over time.

In Reinforcement Learning (RL), an MDP provides the foundation for understanding:

- How an agent interacts with an environment.

- How actions change the current state.

- How rewards are generated.

- How an agent learns an optimal policy.

- How to maximize the total long-term reward.

Let's understand it step by step with a numerical simulation.

## 1. What is an MDP?

Suppose we have a robot moving inside a maze.

[Image: Towards a Theory of Generalization in Reinforcement Learning: guest lecture by Sham Kakade – Windows On Theory]


[windowsontheory.org](https://windowsontheory.org/2021/04/24/towards-a-theory-of-generalization-in-reinforcement-learning-guest-lecture-by-sham-kakade/?utm_source=chatgpt.com)

The robot must reach a destination.

At every step:

- The robot observes its current position.

- It selects an action, such as moving left, right, up, or down.

- The environment changes the robot's position.

- The robot receives a reward or penalty.

- The process repeats until it reaches the destination or another terminal condition.

This sequential decision-making problem can be represented using an MDP.

The interaction is:

Agent (Robot)

Selects an action

Environment (Maze)

Changes the state and provides a reward

Agent and environment continuously exchange actions, states, and rewards.

## 2. Mathematical representation of an MDP

An MDP is generally represented by the following five components:
$$
\boxed{MDP=(S,A,P,R,\gamma)}
$$
Let's understand each component.

| Component | Meaning |
| --- | --- |
|
$$
S
$$
| Set of all possible states |
|
$$
A
$$
| Set of all possible actions |
|
$$
P
$$
| State transition probability |
|
$$
R
$$
| Reward function |
|
$$
\gamma
$$
| Discount factor |

### A. State space (S)

A state represents the current situation of the agent.

For example, suppose a robot moves between three locations:

- A: Starting position

- B: Intermediate position

- C: Destination

Then:
$$
S=\{A,B,C\}
$$
The robot's current location determines its state.

### B. Action space (A)

An action represents a decision the agent can take in a particular state.

For example:
$$
A=\{\text{Left},\text{Right}\}
$$
At state A, the robot might choose to move left or right.

The available actions can depend on the current state.

### C. Transition probability (P)

This is one of the most important components of an MDP.

The transition probability describes the probability of reaching a particular next state after performing an action in the current state.

It is represented as:
$$
P(s'|s,a)
$$
Where:

-
$$
s
$$
: Current state

-
$$
a
$$
: Selected action

-
$$
s'
$$
: Next state

In other words:
$$
P(s'|s,a)
=
P(S_{t+1}=s'|S_t=s,A_t=a)
$$
Example:

Suppose the robot is at state A and chooses the action Right.

Because of uncertainty in the environment:

- It reaches B with probability 0.8.

- It remains at A with probability 0.2.

Therefore:
$$
P(B|A,\text{Right})=0.8
$$

$$
P(A|A,\text{Right})=0.2
$$
The total probability must be 1:
$$
0.8+0.2=1
$$
This means the robot does not necessarily reach its intended destination every time it performs an action.

### D. Reward function (R)

The reward function determines the immediate reward received after taking an action and transitioning to a next state.

It can be represented as:
$$
R(s,a,s')
$$
For example:

| Transition | Reward |
| --- | --- |
| A → B | +5 |
| A → A | -1 |
| B → C | +10 |
| B → A | -2 |

A positive reward encourages desirable behavior, whereas a negative reward discourages undesirable behavior.

### E. Discount factor (
$$
\gamma
$$
)

The discount factor determines how much importance the agent gives to future rewards compared with immediate rewards.
$$
0\leq\gamma\leq1
$$
For example:

If:
$$
\gamma=0.9
$$
Then a reward received one step later is multiplied by 0.9, a reward two steps later is multiplied by
$$
0.9^2
$$
, and so on.

The discounted return is:
$$
G_t=R_{t+1}+\gamma R_{t+2}
+\gamma^2R_{t+3}+\cdots
$$
A higher discount factor gives more importance to future rewards.

## 3. Understanding the Markov property

The word Markov in Markov Decision Process refers to the Markov property.

It states that:

The future state depends on the current state and current action, not on the complete history of previous states and actions.

Mathematically:
$$
\boxed{
P(S_{t+1}|S_t,A_t,S_{t-1},A_{t-1},\ldots)
=
P(S_{t+1}|S_t,A_t)
}
$$
Let's understand this with an example.

Suppose a robot has travelled through the following sequence:
$$
A\rightarrow B\rightarrow C
$$
It is currently at C.

Suppose it can move to D or E.

According to the Markov property, if the current state C contains all the information necessary to predict the next transition, the probability of reaching D or E depends only on:

- Current state C.

- Current action.

It does not depend on whether the robot reached C through A or through some other route.

Important: The Markov property does not mean that history can never matter. If the current state omits relevant historical information, we may need to augment the state to make the process Markov.

## 4. Complete numerical simulation of an MDP

Now let's simulate a small MDP and calculate which action the agent should select.

Consider a robot operating in an environment with two non-terminal states:

- A: Starting location

- B: Intermediate location

There is also a terminal state:

- T: Goal reached

The robot has two actions:
$$
A=\{\text{Left},\text{Right}\}
$$
Suppose the transition and reward rules are:

| Current state | Action | Next state | Probability | Reward |
| --- | --- | --- | --- | --- |
| A | Left | A | 1.0 | +2 |
| A | Right | B | 1.0 | +5 |
| B | Left | A | 1.0 | +1 |
| B | Right | T | 1.0 | +10 |

Let:
$$
\gamma=0.9
$$
[Image: Bellman Equations and Dynamic Programming]


[dailydoseofds.com](https://www.dailydoseofds.com/rl-course-part-3/?utm_source=chatgpt.com)

We want to determine which action is optimal at A and B.

For this, we use the Bellman optimality equation.

### Step 1: Define the state-value function

The optimal state-value function is:
$$
V^*(s)=\max_\pi V^\pi(s)
$$
It represents the maximum expected discounted return achievable from state
$$
s
$$
.

The Bellman optimality equation is:
$$
\boxed{
V^*(s)=
\max_a\sum_{s'}P(s'|s,a)
[R(s,a,s')+\gamma V^*(s')]
}
$$
This equation tells us:

For each available action, calculate the expected immediate reward plus discounted future value, and select the action with the highest result.

### Step 2: Calculate the value of state A

At A, there are two possible actions.

Action 1: Left

The robot remains at A and receives reward +2.

Therefore:
$$
Q(A,\text{Left})=2+0.9V(A)
$$
Action 2: Right

The robot moves to B and receives reward +5.

Therefore:
$$
Q(A,\text{Right})=5+0.9V(B)
$$
Hence:
$$
V(A)=\max
\begin{cases}
2+0.9V(A)\\
5+0.9V(B)
\end{cases}
$$
### Step 3: Calculate the value of state B

At B, there are again two actions.

Action 1: Left

The robot moves to A and receives reward +1.
$$
Q(B,\text{Left})=1+0.9V(A)
$$
Action 2: Right

The robot reaches terminal state T and receives reward +10.

Assuming:
$$
V(T)=0
$$
We get:
$$
Q(B,\text{Right})=10+0.9(0)=10
$$
Therefore:
$$
V(B)=\max
\begin{cases}
1+0.9V(A)\\
10
\end{cases}
$$
### Step 4: Determine the optimal values

Consider the following candidate actions:

At B, choosing Right gives value 10.

If the optimal action at B is Right:
$$
V(B)=10
$$
Now calculate the two actions at A:
$$
Q(A,\text{Left})=2+0.9V(A)
$$

$$
Q(A,\text{Right})=5+0.9(10)
$$

$$
Q(A,\text{Right})=14
$$
If A chooses Right:
$$
V(A)=14
$$
Check whether the chosen actions are actually optimal.

At A:
$$
Q(A,\text{Left})=2+0.9(14)=14.6
$$

$$
Q(A,\text{Right})=14
$$
Therefore, Left is actually better!

So:
$$
V(A)=14.6
$$
Now check B again:
$$
Q(B,\text{Left})=1+0.9(14.6)
$$

$$
=14.14
$$

$$
Q(B,\text{Right})=10
$$
Thus, Left is also better at B.

Our optimal choices are therefore:
$$
\boxed{\pi^*(A)=\text{Left}}
$$

$$
\boxed{\pi^*(B)=\text{Left}}
$$
Let's verify the resulting values by solving the equations:
$$
V(A)=2+0.9V(A)
$$

$$
0.1V(A)=2
$$

$$
\boxed{V(A)=20}
$$
And:
$$
V(B)=1+0.9(20)
$$

$$
\boxed{V(B)=19}
$$
The final comparison is:

| State | Left value | Right value | Optimal action |
| --- | --- | --- | --- |
| A | 20 | 14 | Left |
| B | 19 | 10 | Left |

Optimal policy
$$
\boxed{\pi^*=(\text{Left},\text{Left})}
$$
What did we learn?

Even though moving Right from A gives an immediate reward of +5, moving Left gives a better long-term return because the robot can continue collecting rewards by remaining at A.

This illustrates why RL considers future rewards rather than simply choosing the action with the highest immediate reward.

## 5. Relationship between MDP and policy

An MDP describes the environment and its decision-making structure. A policy describes how the agent chooses actions within that environment.

A policy is represented as:
$$
\pi(a|s)
$$
It specifies the probability of choosing action
$$
a$ when the agent is in state $s
$$
.

There are two major types.

1. Deterministic policy

The policy always chooses the same action for a particular state.

For example:
$$
\pi(A)=\text{Left}
$$

$$
\pi(B)=\text{Right}
$$
2. Stochastic policy

The policy assigns probabilities to different actions.

For example:
$$
\pi(\text{Left}|A)=0.7
$$

$$
\pi(\text{Right}|A)=0.3
$$
The agent chooses Left 70% of the time and Right 30% of the time when it is in state A.

The objective of RL is to learn an optimal policy:
$$
\boxed{\pi^*=\arg\max_\pi V^\pi(s)}
$$
More precisely, this means finding a policy that maximizes expected return from the relevant states.

## 6. How MDP is related to different RL algorithms

MDP is the mathematical foundation on which many RL algorithms are built.

| RL algorithm | How it uses an MDP |
| --- | --- |
| Dynamic Programming | Uses the known transition and reward model |
| Monte Carlo | Learns from complete episodes |
| SARSA | Learns action values using the next action actually selected |
| Q-Learning | Learns optimal action values using the maximum next-state action value |
| Policy Gradient | Optimizes a parameterized policy |
| Actor-Critic | Combines policy learning with value estimation |

An important distinction:

- In a model-based approach, the agent knows or learns the transition and reward model.

- In a model-free approach, the agent learns from interaction without requiring the transition probabilities to be given in advance.

## 7. MDP versus Multi-Armed Bandit

You have also studied bandit problems, so it is useful to understand their difference.

| Multi-Armed Bandit | Markov Decision Process |
| --- | --- |
| Usually no meaningful state transitions | Has states and state transitions |
| Selects an action and receives a reward | Selects an action, changes state, and receives a reward |
| Reward generally depends on the selected arm/context | Reward may depend on current state, action, and next state |
| No long-term state-transition planning | Requires consideration of long-term consequences |
| Focuses on exploration and exploitation | Focuses on sequential decision-making and long-term return |

A contextual bandit includes context information, but unlike a full MDP, an action generally does not determine a sequence of future states that the agent must plan through.

## 8. Important MDP formulas for examination

| Concept | Formula |
| --- | --- |
| MDP representation |
$$
(S,A,P,R,\gamma)
$$
|
| Transition probability |
$$
P(s'\|s,a)
$$
|
| Markov property |
$$
P(S_{t+1}\|S_t,A_t,\text{history})=P(S_{t+1}\|S_t,A_t)
$$
|
| Discounted return |
$$
G_t=R_{t+1}+\gamma G_{t+1}
$$
|
| State-value function |
$$
V^\pi(s)=\mathbb{E}_\pi[G_t\mid S_t=s]
$$
|
| Action-value function |
$$
Q^\pi(s,a)=\mathbb{E}_\pi[G_t\mid S_t=s,A_t=a]
$$
|
| Bellman optimality equation |
$$
V^*(s)=\max_a\sum_{s'}P(s'\|s,a)[R+\gamma V^*(s')]
$$
|
| Optimal policy |
$$
\pi^*=\arg\max_\pi V^\pi
$$
|

## 9. Test your understanding

MDP concept quiz
1/4 answered

1. What does P(s'|s,a) represent?

Probability of selecting an action

Probability of reaching the next state given the current state and action

Expected future reward

Discount factor

2. Which property says that the next state depends only on the current state and action?

Convergence property

Greedy property

Markov property

Exploration property

3. What is the purpose of the discount factor γ?

To determine the number of states

To reduce the importance of future rewards relative to immediate rewards

To select the action randomly

To calculate transition probabilities

4. What is the main objective of an RL agent operating in an MDP?

Maximize immediate reward only

Minimize the number of states

Learn a policy that maximizes expected cumulative return

Always choose a random action

The central idea to remember: An MDP describes the states, actions, transition probabilities, and rewards of a sequential decision-making problem. Reinforcement Learning algorithms use this framework to learn a policy that maximizes long-term expected rewards.

## Teacher prompt

Discuss the Monte-Carlo method of Reinforcement Learning  step by step.

## ChatGPT response

# Monte Carlo (MC) Method in Reinforcement Learning

The Monte Carlo method is a model-free Reinforcement Learning technique that learns the value of states or actions by observing actual experiences (episodes) and calculating the rewards obtained from those experiences.

Unlike Dynamic Programming, Monte Carlo methods do not require the transition probabilities or the reward model of the environment to be known in advance.

Instead, the agent:

- Interacts with the environment.

- Generates an episode.

- Observes the rewards obtained during that episode.

- Calculates the actual return.

- Uses the return to estimate the value of states or actions.

- Improves its policy based on these estimates.

The fundamental idea is:

Instead of calculating the expected future reward using a mathematical model of the environment, Monte Carlo estimates it by averaging the returns observed from actual sampled experiences.

# 1. Why do we need Monte Carlo methods?

Suppose an agent is learning how to play a game.

It is currently at state
$$
S
$$
. It performs some actions, moves through different states, and finally reaches the terminal state.

For example:

[Image: 5.3. Model-Free Learning | Introduction to Artificial Intelligence]



[Image: 强化学习基础：grid-world中的路径优化-CSDN博客]



[Image: Value Functions and Policies]



The agent experiences:
$$
S_1\rightarrow S_2\rightarrow S_3\rightarrow S_4
$$
At each transition, it receives a reward.

Suppose the rewards are:
$$
+2,\quad +3,\quad +5
$$
The agent can calculate the total return obtained from the episode.

If the discount factor is
$$
\gamma=0.9
$$
, the return from the first state is:
$$
G_1=2+0.9(3)+0.9^2(5)
$$

$$
G_1=2+2.7+4.05
$$

$$
\boxed{G_1=8.75}
$$
If this episode started at state
$$
S_1$, then the agent has obtained a return of 8.75 from $S_1
$$
.

The agent can use this observation as an estimate of how valuable
$$
S_1
$$
is.

However, a single episode may not accurately represent the expected return. Therefore, the agent must experience multiple episodes and average the returns.

This is the basic working principle of Monte Carlo learning.

# 2. What is an episode in Monte Carlo learning?

An episode is a complete sequence of interactions from an initial state until a terminal state is reached.

For example, in a maze:

- Start at the initial position.

- Move through different locations.

- Receive rewards or penalties.

- Finally reach the goal.

An episode might be:
$$
S_0\rightarrow S_1\rightarrow S_2\rightarrow S_3\rightarrow T
$$
Where
$$
T
$$
is the terminal state.

Monte Carlo methods generally use completed episodes to calculate returns.

## Episode completion

Start → State 1 → State 2 → State 3 → Terminal

Rewards collected:

+2

+3

+5

Once the episode terminates, the agent calculates the returns from the states it visited.

This is an important characteristic of Monte Carlo methods.

In standard episodic MC, the agent waits until the episode is completed before calculating the actual return for the states visited.

# 3. Return calculation in Monte Carlo

The return is the total discounted reward obtained after a particular time step.

It is represented by:
$$
\boxed{G_t=R_{t+1}+\gamma R_{t+2}+\gamma^2R_{t+3}+\cdots}
$$
Alternatively, recursively:
$$
\boxed{G_t=R_{t+1}+\gamma G_{t+1}}
$$
Where:

-
$$
G_t$ = Return from time $t
$$
-
$$
R_{t+1}
$$
= Reward received after the current time step

-
$$
\gamma
$$
= Discount factor

Let us consider a completed episode.

| Time | State | Reward received after action |
| --- | --- | --- |
|
$$
t=0
$$
| A | +2 |
|
$$
t=1
$$
| B | +3 |
|
$$
t=2
$$
| C | +5 |
|
$$
t=3
$$
| Terminal | — |

Assume:
$$
\gamma=0.9
$$
### Return from state C

At C, the agent receives +5.
$$
G_2=5
$$
### Return from state B

At B, it receives +3, followed by the reward +5.
$$
G_1=3+0.9(5)
$$

$$
\boxed{G_1=7.5}
$$
### Return from state A

At A, it receives +2.
$$
G_0=2+0.9(7.5)
$$

$$
G_0=2+6.75
$$

$$
\boxed{G_0=8.75}
$$
Therefore, the returns from the states in this episode are:

| State | Return |
| --- | --- |
| A | 8.75 |
| B | 7.50 |
| C | 5.00 |

These values are used by Monte Carlo to estimate state values.

# 4. Monte Carlo estimation of the State-Value Function

Recall that the state-value function is:
$$
V^\pi(s)=\mathbb{E}_\pi[G_t|S_t=s]
$$
It represents the expected return obtained when the agent starts in state
$$
s$ and follows policy $\pi
$$
.

Monte Carlo estimates this expectation using the average of observed returns.
$$
\boxed{
V(s)=\frac{1}{N(s)}
\sum_{i=1}^{N(s)}G_i(s)
}
$$
Where:

-
$$
N(s)$ = Number of observed visits/returns used for state $s
$$
-
$$
G_i(s)$ = Return observed from state $s$ in the $i
$$
-th sample

Instead of knowing the true expected return, the agent estimates it from experience.

# 5. Complete Monte Carlo simulation — step by step

Now let's perform a complete numerical simulation.

Suppose an agent is learning about three states:
$$
S=\{A,B,C\}
$$
The agent repeatedly explores the environment and generates episodes.

Assume for simplicity that:
$$
\gamma=1
$$
Therefore, we are considering undiscounted returns.

We will use First-Visit Monte Carlo.

## Step 1: Episode 1

The agent generates the following episode:
$$
A\rightarrow B\rightarrow C\rightarrow T
$$
Rewards:
$$
+2,\quad +3,\quad +5
$$
The episode terminates.

Now calculate the returns backward.

## Episode 1

A

Reward +2

B

Reward +3

C

Reward +5

T

Since
$$
\gamma=1
$$
:

From C:
$$
G(C)=5
$$
From B:
$$
G(B)=3+5=8
$$
From A:
$$
G(A)=2+3+5=10
$$
Thus:

| State | Return |
| --- | --- |
| A | 10 |
| B | 8 |
| C | 5 |

Since this is the first episode, each state has been observed once.

Therefore:
$$
V(A)=10
$$

$$
V(B)=8
$$

$$
V(C)=5
$$
These are the current estimates.

## Step 2: Episode 2

The agent now generates another episode:
$$
A\rightarrow C\rightarrow T
$$
Rewards:
$$
+1,\quad +6
$$
The return from C is:
$$
G(C)=6
$$
The return from A is:
$$
G(A)=1+6=7
$$
Now we have two observed returns for state A.

The first episode gave:
$$
G_1(A)=10
$$
The second episode gave:
$$
G_2(A)=7
$$
The Monte Carlo estimate is:
$$
V(A)=\frac{10+7}{2}
$$

$$
\boxed{V(A)=8.5}
$$
For C, the two observed returns are:
$$
G_1(C)=5
$$

$$
G_2(C)=6
$$
Therefore:
$$
V(C)=\frac{5+6}{2}
$$

$$
\boxed{V(C)=5.5}
$$
State B has been observed only once, so:
$$
V(B)=8
$$
### Updated value estimates

| State | Episode 1 return | Episode 2 return | Estimated value |
| --- | --- | --- | --- |
| A | 10 | 7 | 8.5 |
| B | 8 | — | 8 |
| C | 5 | 6 | 5.5 |

Notice that the value of A has changed from 10 to 8.5 after observing another episode.

This is how MC estimates values from repeated experiences.

## Step 3: Episode 3

Suppose the third episode is:
$$
B\rightarrow C\rightarrow T
$$
Rewards:
$$
+4,\quad +2
$$
Returns:
$$
G(C)=2
$$

$$
G(B)=4+2=6
$$
Now state B has two observed returns:
$$
G_1(B)=8
$$

$$
G_2(B)=6
$$
Therefore:
$$
V(B)=\frac{8+6}{2}
$$

$$
\boxed{V(B)=7}
$$
For state C, we have three observed returns:
$$
5,\quad6,\quad2
$$
Therefore:
$$
V(C)=\frac{5+6+2}{3}
$$

$$
\boxed{V(C)=4.333}
$$
### Updated estimates after Episode 3

| State | Returns collected | Value estimate |
| --- | --- | --- |
| A | 10, 7 | 8.5 |
| B | 8, 6 | 7 |
| C | 5, 6, 2 | 4.333 |

The agent has gradually estimated the values of states using sampled returns rather than knowing the environment mathematically.

# 6. First-Visit Monte Carlo vs Every-Visit Monte Carlo

There are two important methods of Monte Carlo state-value estimation.

## A. First-Visit Monte Carlo

In First-Visit MC, we consider only the first occurrence of a state in each episode.

If a state occurs multiple times in one episode, we calculate the return corresponding to its first occurrence and use that return for estimation.

### Example

Suppose an episode is:
$$
A\rightarrow B\rightarrow A\rightarrow C\rightarrow T
$$
Rewards:
$$
2,\quad3,\quad4,\quad10
$$
Let:
$$
\gamma=1
$$
[Image: Reinforcement Learning 5. Monte Carlo Methods | PDF]


[slideshare.net](https://www.slideshare.net/slideshow/reinforcement-learning-an-introduction-chapter-5/109749308?utm_source=chatgpt.com)

State A appears twice.

#### First occurrence of A

The return is:
$$
G(A_1)=2+3+4+10
$$

$$
\boxed{G(A_1)=19}
$$
#### Second occurrence of A

The return is:
$$
G(A_2)=4+10
$$

$$
\boxed{G(A_2)=14}
$$
First-Visit MC uses only:
$$
\boxed{19}
$$
for state A from this episode.

The return 14 is ignored for state A in this episode because A was already visited.

## B. Every-Visit Monte Carlo

Every-Visit MC considers every occurrence of a state in an episode.

In the same episode, state A has two returns:
$$
19,\quad14
$$
Therefore, the estimate becomes:
$$
V(A)=\frac{19+14}{2}
$$

$$
\boxed{V(A)=16.5}
$$
## Difference between First-Visit and Every-Visit MC

| First-Visit MC | Every-Visit MC |
| --- | --- |
| Uses first occurrence of A only | Uses both occurrences of A |
| Return = 19 | Returns = 19 and 14 |
| Estimate = 19 | Estimate = 16.5 |

Both methods can be used to estimate state-value functions. Under the standard assumptions of MC sampling, their estimates converge toward the relevant value function with sufficient samples.

# 7. Monte Carlo estimation of the Action-Value Function
$$
Q(s,a)
$$
So far, we have estimated the value of a state using:
$$
V(s)=\text{Average of returns observed from state }s
$$
But suppose the agent is in state A and can perform two actions:

- Left

- Right

Which action is better?

To answer this, we need to estimate the action-value function,
$$
Q(s,a)
$$
.
$$
\boxed{Q^\pi(s,a)=\mathbb{E}_\pi[G_t|S_t=s,A_t=a]}
$$
It represents the expected return obtained by:

- Starting from state
$$
s
$$
.

- Selecting action
$$
a
$$
.

- Following policy
$$
\pi
$$
for subsequent actions.

Monte Carlo can estimate
$$
Q(s,a)
$$
by averaging the returns obtained after selecting that particular state-action pair.
$$
\boxed{
Q(s,a)=\frac{1}{N(s,a)}
\sum_{i=1}^{N(s,a)}G_i(s,a)
}
$$
Where
$$
N(s,a)
$$
represents the number of observed samples for that state-action pair.

## Numerical simulation

Suppose the agent is in state A and has two actions.
$$
A=\{\text{Left},\text{Right}\}
$$
After generating several episodes, suppose it observes:

| Episode | State | Action | Return |
| --- | --- | --- | --- |
| 1 | A | Left | 10 |
| 2 | A | Left | 8 |
| 3 | A | Left | 12 |
| 4 | A | Right | 20 |
| 5 | A | Right | 16 |
| 6 | A | Right | 18 |

### Calculate
$$
Q(A,\text{Left})
$$
The observed returns for Left are:
$$
10,\quad8,\quad12
$$
Therefore:
$$
Q(A,\text{Left})=\frac{10+8+12}{3}
$$

$$
\boxed{Q(A,\text{Left})=10}
$$
### Calculate
$$
Q(A,\text{Right})
$$
The observed returns for Right are:
$$
20,\quad16,\quad18
$$
Therefore:
$$
Q(A,\text{Right})=\frac{20+16+18}{3}
$$

$$
\boxed{Q(A,\text{Right})=18}
$$
### Compare the actions

| Action | Estimated Q-value |
| --- | --- |
| Left | 10 |
| Right | 18 |

Since:
$$
Q(A,\text{Right})>Q(A,\text{Left})
$$
the agent prefers Right.
$$
\boxed{\pi(A)=\text{Right}}
$$
This is how Monte Carlo can learn which action is better without being provided with the transition probabilities or reward model in advance.

# 8. How Monte Carlo improves the policy

Monte Carlo can be used not only to estimate values but also to improve the agent's policy.

This process is called Monte Carlo Control.

The main idea is:

Step 1: Generate an episode
Follow the current policy and interact with the environment.

Step 2: Calculate returns
Calculate the return for every visited state-action pair.

Step 3: Estimate Q-values
Average returns to estimate the action-value function.

Step 4: Improve the policy
Select actions with higher estimated values.

Step 5: Repeat
Generate new episodes using the improved policy.

The policy improvement step is generally:
$$
\boxed{\pi(s)=\arg\max_a Q(s,a)}
$$
That means the agent chooses the action with the highest estimated action-value.

However, if the agent always selects the action with the highest Q-value, it might stop exploring other actions too early. This can prevent it from discovering better actions.

Therefore, MC control often uses an
$$
\epsilon
$$
-greedy policy.

### Epsilon-greedy policy

- With probability
$$
1-\epsilon
$$
, select the action with the highest estimated Q-value.

- With probability
$$
\epsilon
$$
, select a random action to explore.

For example, if:
$$
\epsilon=0.1
$$
Then:

- 90% of the time, choose the current best action.

- 10% of the time, explore other actions.

This balances exploitation and exploration.

# 9. Monte Carlo Control — complete algorithm

Exam-oriented algorithm / pseudocode

### Input

- State space
$$
S
$$
- Action space
$$
A
$$
- Discount factor
$$
\gamma
$$
- Exploration parameter
$$
\epsilon
$$
### Initialization

For every state-action pair:
$$
Q(s,a)=0
$$

$$
Returns(s,a)=\{\}
$$
### Algorithm

python

Initialize Q(s,a) = 0 for all states and actions
Initialize Returns(s,a) = empty list

Repeat for each episode:

    Generate an episode using an epsilon-greedy policy:
        S0, A0, R1, S1, A1, R2, ..., ST

    G = 0

    Process the episode backward:

        For each time step t = T-1, T-2, ..., 0:

            G = R(t+1) + gamma * G

            If (St, At) is the first occurrence
               in the episode:

                Append G to Returns(St, At)

                Q(St, At) = average(Returns(St, At))

    Improve the policy using Q:
        Choose actions with higher Q-values
        while retaining epsilon exploration

The backward calculation of return is particularly useful because the agent can efficiently calculate the return recursively.
$$
G\leftarrow R_{t+1}+\gamma G
$$
It starts from the final reward and progressively calculates the return for earlier time steps.

# 10. Why Monte Carlo is called a model-free method

Consider an environment where the agent is in state A.

Suppose it performs Right and reaches B.

The agent does not necessarily know beforehand:
$$
P(B|A,\text{Right})
$$
It also may not know the complete reward function:
$$
R(A,\text{Right},B)
$$
Instead, it directly observes what happens:
$$
A\xrightarrow{\text{Right}}B
$$
and receives a reward.

After multiple experiences, it learns from the returns.

Dynamic Programming

Model available

Uses known transition probabilities and rewards to calculate expected values.

Monte Carlo

Model not required

Uses observed episodes and actual returns to estimate values.

Monte Carlo is therefore useful when the model of the environment is unknown but the agent can interact with it or obtain sample episodes.

# 11. Monte Carlo vs Dynamic Programming

Since you have already studied Dynamic Programming, this comparison is particularly important.

| Feature | Dynamic Programming (DP) | Monte Carlo (MC) |
| --- | --- | --- |
| Environment model | Requires transition and reward model | Does not require model |
| Learning method | Bellman equation updates | Averaging observed returns |
| Data requirement | Model-based calculation | Actual episodes or sampled experiences |
| Value estimation | Uses expected outcomes | Uses sampled outcomes |
| Bootstrapping | Yes, in standard DP updates | No |
| Episode completion | Not necessarily required | Usually requires complete episodes for standard MC |
| Main limitation | Model may be unavailable or large | Can be inefficient with long episodes and high return variance |
| Main advantage | Efficient when the model is known | Learns from real experience without knowing the model |

## What does bootstrapping mean here?

In Dynamic Programming, a value can be calculated using another estimated value.

For example:
$$
V(s)=R+\gamma V(s')
$$
The value of state
$$
s$ is calculated using the current estimate of $V(s')
$$
.

This is called bootstrapping.

Monte Carlo does not use an estimated future value to calculate its target. It waits for the actual rewards from the episode and calculates the return:
$$
G_t=R_{t+1}+\gamma R_{t+2}+\cdots
$$
Thus, it uses actual sampled outcomes rather than bootstrapping from another estimated value.

# 12. Advantages and limitations of Monte Carlo

### Advantages

- It is model-free.

- It can learn from actual experiences.

- It does not require transition probabilities to be explicitly known.

- It is conceptually simple.

- It can be applied to episodic problems such as games and simulations.

- It can estimate state values and action values.

- It does not bootstrap, so its learning target is an actual sampled return.

### Limitations

- It generally needs completed episodes before updating returns.

- Returns can have high variance.

- Learning may require a large number of episodes.

- Long episodes can make learning slower.

- State-action pairs must be sufficiently explored.

- It can be less convenient in continuous or non-terminating environments without additional techniques.

# 13. Monte Carlo method — flow of operation

[Image: Basics Of Reinforcement Learning — Bellman Equations, Model-Free Learning, and Monte Carlo Methods | by Rohan Roy | Medium]



[Image: Monte Carlo Methods. This is part 5 of the RL tutorial… | by Sagi Shaier | TDS Archive | Medium]



[Image: CS188-Artificial Intelligence Midterm Review & Cheatsheet · Simonxie's Workshop]

8



The complete flow can be summarized as:

## Monte Carlo learning cycle

Initialize value estimates / Q-values

Generate a complete episode

Calculate returns from each visited state

Average returns and update value estimates

Improve policy using estimated Q-values

Repeat until the policy/value estimates converge

# 14. Important formulas for examination

| Formula | Purpose |
| --- | --- |
|
$$
G_t=\sum_{k=0}^{T-t-1}\gamma^kR_{t+k+1}
$$
| Calculate discounted return |
|
$$
V^\pi(s)=\mathbb{E}_\pi[G_t\mid S_t=s]
$$
| State-value function |
|
$$
Q^\pi(s,a)=\mathbb{E}_\pi[G_t\mid S_t=s,A_t=a]
$$
| Action-value function |
|
$$
V(s)=\frac{1}{N(s)}\sum_iG_i(s)
$$
| MC estimate of state value |
|
$$
Q(s,a)=\frac{1}{N(s,a)}\sum_iG_i(s,a)
$$
| MC estimate of action value |
|
$$
\pi(s)=\arg\max_aQ(s,a)
$$
| Greedy policy improvement |

## 15. Final understanding

The central idea of Monte Carlo Reinforcement Learning is that the agent learns from actual sampled episodes rather than from a known mathematical model of the environment.

For example, if an agent visits state A several times and experiences returns:
$$
10,\quad7,\quad12,\quad9,\quad11
$$
then it estimates:
$$
V(A)=\frac{10+7+12+9+11}{5}
$$

$$
\boxed{V(A)=9.8}
$$
As more episodes are generated, the agent gets more samples, and its estimate of the expected return can become more accurate.

Similarly, it estimates
$$
Q(s,a)
$$
for different actions, compares their values, and improves its policy.

Thus, Monte Carlo follows this fundamental learning principle:
$$
\boxed{
\text{Experience}
\rightarrow
\text{Returns}
\rightarrow
\text{Value estimation}
\rightarrow
\text{Policy improvement}
}
$$
The key distinction to remember for your RL syllabus is: Dynamic Programming learns through a model and Bellman updates; Monte Carlo learns through complete sampled episodes and averaging actual returns.

If you study this next, the most useful topic would be Temporal Difference (TD) Learning, which bridges Monte Carlo and Dynamic Programming. It will make the differences among MC, TD(0), SARSA, and Q-Learning much easier to understand.

## Teacher prompt

Explain the Temporal Difference learning of RL step by step.

## ChatGPT response

# Temporal Difference (TD) Learning in Reinforcement Learning — Step-by-Step

Temporal Difference (TD) learning is a fundamental Reinforcement Learning method used to learn the value of states or actions through interaction with an environment.

It combines ideas from Dynamic Programming (DP) and Monte Carlo (MC) methods.

- Like Monte Carlo, TD learns from experience obtained by interacting with the environment.

- Like Dynamic Programming, TD updates its estimates using the estimated value of the next state (bootstrapping).

The most important idea behind TD learning is:

An agent does not need to wait until an entire episode is completed to learn. It can update its value estimate immediately after every transition by using the reward received and the estimated value of the next state.

We will understand this from the fundamentals, derive the equations, and perform a complete numerical simulation.

# 1. Why do we need Temporal Difference learning?

Let's recall the two methods you have already studied.

## Dynamic Programming

DP calculates state values using the Bellman equation.
$$
V(s)=\sum_{s'}P(s'|s,a)
\left[R+\gamma V(s')\right]
$$
It requires the transition probabilities and reward model of the environment.

For example, it may know beforehand that:
$$
P(B|A,\text{Right})=0.8
$$
and
$$
P(A|A,\text{Right})=0.2
$$
It uses this knowledge to calculate the expected value of the next state.

## Monte Carlo learning

MC does not need to know the transition probabilities.

Instead, the agent interacts with the environment and observes an episode:
$$
A\rightarrow B\rightarrow C\rightarrow T
$$
It calculates the actual return:
$$
G_t=R_{t+1}+\gamma R_{t+2}
+\gamma^2R_{t+3}+\cdots
$$
Then it uses that return to estimate the value of the state.

However, standard MC typically waits until the episode is completed before calculating the return.

## Temporal Difference learning

TD learning addresses this limitation.

Suppose an agent is in state A, performs an action, moves to B, and receives a reward of +5.

It does not need to wait until the episode terminates.

It can immediately update the value of A using:

- The immediate reward of +5.

- The current estimated value of B.

Therefore, TD learning uses the following idea:

Current state A

Current estimate:
$$
V(A)
$$
Take action and observe

Reward = +5

Reach next state B

Current estimate:
$$
V(B)
$$
Update
$$
V(A)
$$
immediately

Use reward + discounted
$$
V(B)
$$
This is the key principle of Temporal Difference learning.

# 2. The Temporal Difference learning equation

The fundamental TD(0) update rule for estimating the state-value function is:
$$
\boxed{
V(S_t)\leftarrow V(S_t)+\alpha
\left[R_{t+1}+\gamma V(S_{t+1})-V(S_t)\right]
}
$$
Let's understand each term.

| Symbol | Meaning |
| --- | --- |
|
$$
S_t
$$
| Current state |
|
$$
S_{t+1}
$$
| Next state |
|
$$
V(S_t)
$$
| Current estimate of the current state's value |
|
$$
V(S_{t+1})
$$
| Current estimate of the next state's value |
|
$$
R_{t+1}
$$
| Reward received after the transition |
|
$$
\gamma
$$
| Discount factor |
|
$$
\alpha
$$
| Learning rate |
|
$$
R_{t+1}+\gamma V(S_{t+1})
$$
| TD target |

Let's examine the equation more carefully.

## Step 1: Calculate the TD target
$$
\boxed{
\text{TD Target}=R_{t+1}+\gamma V(S_{t+1})
}
$$
The TD target is an improved estimate of the value of the current state, based on the reward observed and the value estimated for the next state.

## Step 2: Calculate the TD error
$$
\boxed{
\delta_t=R_{t+1}+\gamma V(S_{t+1})-V(S_t)
}
$$
The TD error measures the difference between:

- The new target estimate.

- The old estimate of the current state's value.

If the TD error is positive, the current value estimate is too low relative to the target.

If the TD error is negative, the current value estimate is too high relative to the target.

## Step 3: Update the value
$$
\boxed{
V(S_t)\leftarrow V(S_t)+\alpha\delta_t
}
$$
The agent moves its existing estimate toward the TD target.

The learning rate
$$
\alpha
$$
controls how much of the TD error is used to change the value estimate.

# 3. Complete numerical simulation of TD(0)

Let's consider a simple environment.

An agent travels through three states:
$$
A\rightarrow B\rightarrow C\rightarrow T
$$
Where:

- A = Initial state

- B = Intermediate state

- C = Near-goal state

- T = Terminal state

The rewards are:

| Transition | Reward |
| --- | --- |
| A → B | +2 |
| B → C | +3 |
| C → T | +10 |

Assume:
$$
\alpha=0.5
$$

$$
\gamma=0.9
$$
Initially, the agent knows nothing about the value of the states.

So we initialize:
$$
V(A)=0
$$

$$
V(B)=0
$$

$$
V(C)=0
$$

$$
V(T)=0
$$
## Initial value estimates

A

# 0

B

# 0

C

# 0

T

# 0

Now the agent completes one episode.

## Step 1: Agent moves from A to B

The agent is at:
$$
S_t=A
$$
It takes an action and reaches:
$$
S_{t+1}=B
$$
The observed reward is:
$$
R_{t+1}=2
$$
The current estimates are:
$$
V(A)=0
$$

$$
V(B)=0
$$
### 1. Calculate the TD target
$$
\text{Target}=R+\gamma V(B)
$$

$$
=2+0.9(0)
$$

$$
\boxed{\text{Target}=2}
$$
### 2. Calculate the TD error
$$
\delta=2+0.9(0)-0
$$

$$
\boxed{\delta=2}
$$
### 3. Update the value of A
$$
V(A)\leftarrow V(A)+\alpha\delta
$$

$$
V(A)=0+0.5(2)
$$

$$
\boxed{V(A)=1}
$$
Value of A
Updated

Before

# 0

After

# 1

Notice that A's value changed immediately after the agent moved to B.

The agent did not need to reach the terminal state.

## Step 2: Agent moves from B to C

Now the agent is at B.
$$
S_t=B
$$
It moves to C:
$$
S_{t+1}=C
$$
The reward is:
$$
R_{t+1}=3
$$
Currently:
$$
V(B)=0
$$

$$
V(C)=0
$$
### Calculate the TD target
$$
\text{Target}=3+0.9(0)
$$

$$
\boxed{\text{Target}=3}
$$
### Calculate the TD error
$$
\delta=3+0.9(0)-0
$$

$$
\boxed{\delta=3}
$$
### Update B
$$
V(B)=0+0.5(3)
$$

$$
\boxed{V(B)=1.5}
$$
## Step 3: Agent moves from C to terminal state T

The agent is at C.

It moves to T and receives:
$$
R_{t+1}=10
$$
The terminal state has:
$$
V(T)=0
$$
### Calculate the TD target
$$
\text{Target}=10+0.9(0)
$$

$$
\boxed{\text{Target}=10}
$$
### Calculate the TD error
$$
\delta=10+0.9(0)-0
$$

$$
\boxed{\delta=10}
$$
### Update C
$$
V(C)=0+0.5(10)
$$

$$
\boxed{V(C)=5}
$$
The episode is now complete.

# 4. What happens during the second episode? (Important)

In the first episode, the agent updated its estimates to:
$$
V(A)=1,\quad V(B)=1.5,\quad V(C)=5
$$
These values are still not accurate because the agent has experienced only one episode.

Now suppose it generates another episode with the same transitions and rewards:
$$
A\xrightarrow{+2}B\xrightarrow{+3}C\xrightarrow{+10}T
$$
The difference is that the agent now has some knowledge of the next states.

We will use the new estimates to update the current states.

## Step 1: Update state A

The agent transitions from A to B and receives reward +2.

The current estimates are:
$$
V(A)=1,\quad V(B)=1.5
$$
The TD target becomes:
$$
\text{Target}=2+0.9(1.5)
$$

$$
=2+1.35
$$

$$
\boxed{\text{Target}=3.35}
$$
The TD error is:
$$
\delta=3.35-1
$$

$$
\boxed{\delta=2.35}
$$
Update A:
$$
V(A)=1+0.5(2.35)
$$

$$
=1+1.175
$$

$$
\boxed{V(A)=2.175}
$$
Notice what has happened.

During Episode 1, A was updated using an estimated value of B equal to 0.

During Episode 2, A was updated using an estimated value of B equal to 1.5.

Therefore, the reward received from the future state B now contributes to improving the estimate of A.

## Step 2: Update state B

The agent moves from B to C and receives +3.

The current estimates are:
$$
V(B)=1.5
$$

$$
V(C)=5
$$
The TD target:
$$
\text{Target}=3+0.9(5)
$$

$$
=3+4.5
$$

$$
\boxed{\text{Target}=7.5}
$$
The TD error:
$$
\delta=7.5-1.5
$$

$$
\boxed{\delta=6}
$$
Update B:
$$
V(B)=1.5+0.5(6)
$$

$$
=1.5+3
$$

$$
\boxed{V(B)=4.5}
$$
## Step 3: Update state C

The agent transitions from C to terminal state T and receives +10.
$$
V(C)=5
$$

$$
V(T)=0
$$
The TD target:
$$
\text{Target}=10+0.9(0)=10
$$
The TD error:
$$
\delta=10-5=5
$$
Update C:
$$
V(C)=5+0.5(5)
$$

$$
=5+2.5
$$

$$
\boxed{V(C)=7.5}
$$
## 4.1 Comparison of Episode 1 and Episode 2

## Value estimation progress

Chart

|  | After Episode 1 | After Episode 2 |
| --- | --- | --- |
| A | 1 | 2.2 |
| B | 1.5 | 4.5 |
| C | 5 | 7.5 |

| State | After Episode 1 | After Episode 2 |
| --- | --- | --- |
| A | 1 | 2.175 |
| B | 1.5 | 4.5 |
| C | 5 | 7.5 |

The values have gradually increased because the agent is using more information about future rewards.

But are these the true values of the states?

Not yet.

The agent needs to generate more episodes and continue learning.

# 5. How TD learning propagates reward backward

This is one of the most important concepts in TD learning.

Suppose the terminal reward is +10 at C.

Initially:
$$
V(C)=0
$$
After the first episode:
$$
V(C)=5
$$
After the second episode:
$$
V(C)=7.5
$$
As C's estimated value increases, B can use this information during its update.

Then, as B's value increases, A can use B's value during its update.

Thus, reward information propagates backward through the state sequence.

[Image: Sample-based Learning Methods - 02. Week 2. Temporal Difference Learning Methods for Prediction | Bluesplatter]



[Image: Temporal Difference Learning]



[Image: DeepMind x UCL | Introduction To Reinforcement Learning (2015) | encode.rs]

6



The propagation process can be understood as:
$$
\boxed{T\rightarrow C\rightarrow B\rightarrow A}
$$
The actual agent travels forward:
$$
A\rightarrow B\rightarrow C\rightarrow T
$$
But learning about the long-term value of the states gradually propagates backward through successive updates.

This is why TD learning can learn the value of states that are far away from the reward.

# 6. What values should eventually be learned?

Let's determine the actual expected values for our example.

The environment is deterministic, and the agent always follows:
$$
A\rightarrow B\rightarrow C\rightarrow T
$$
We have:

- Reward from A to B = 2

- Reward from B to C = 3

- Reward from C to T = 10

- Discount factor
$$
\gamma=0.9
$$
At state C:
$$
V(C)=10
$$
At state B:
$$
V(B)=3+0.9V(C)
$$

$$
=3+0.9(10)
$$

$$
\boxed{V(B)=12}
$$
At state A:
$$
V(A)=2+0.9V(B)
$$

$$
=2+0.9(12)
$$

$$
\boxed{V(A)=12.8}
$$
Therefore, the true values for this deterministic chain are:

| State | True value |
| --- | --- |
| A | 12.8 |
| B | 12 |
| C | 10 |
| T | 0 |

## Actual value vs learned value after Episode 2

Chart

|  | TD estimate after 2 episodes | True value |
| --- | --- | --- |
| A | 2.2 | 12.8 |
| B | 4.5 | 12 |
| C | 7.5 | 10 |

The TD estimates are still below the actual values because only two episodes have been experienced and the learning rate is 0.5.

As more experience is collected, the estimates can approach the true values.

This is the learning process:
$$
\underbrace{V(s)}_{\text{Current estimate}}
\quad\longrightarrow\quad
\underbrace{R+\gamma V(s')}_{\text{New target}}
$$
The agent gradually adjusts its estimate toward the target.

# 7. TD learning algorithm — TD(0)

TD(0) is the simplest Temporal Difference learning algorithm for estimating the state-value function.

The notation TD(0) indicates that it uses a one-step update.

It updates the value using the immediate reward and the estimated value of the next state, rather than using the entire episode's return.

## Algorithm

Step 1: Initialize the value function.
$$
V(s)=0
$$
for all states, except terminal states, whose values are typically zero.

Step 2: Observe the current state
$$
S_t
$$
.

Step 3: Select an action according to policy
$$
\pi
$$
.

Step 4: Execute the action and observe:

- Next state
$$
S_{t+1}
$$
- Reward
$$
R_{t+1}
$$
Step 5: Calculate TD error.
$$
\delta_t=R_{t+1}+\gamma V(S_{t+1})-V(S_t)
$$
Step 6: Update value.
$$
V(S_t)\leftarrow V(S_t)+\alpha\delta_t
$$
Step 7: Set the current state to the next state and repeat until termination.

Step 8: Generate more episodes and continue updating the values.

python

Initialize V(s) = 0 for every state
Choose alpha and gamma

Repeat for each episode:

    Initialize state S

    Repeat until S is terminal:

        Select action A according to policy

        Execute A

        Observe reward R and next state S_next

        TD_error = R + gamma * V(S_next) - V(S)

        V(S) = V(S) + alpha * TD_error

        S = S_next

Notice that the update happens after every transition. This is the defining characteristic of TD(0).

# 8. Why is TD learning called a combination of DP and MC?

This is a very important examination question.

TD learning combines characteristics of both methods.

## Dynamic Programming
$$
R+\gamma V(S')
$$
Uses estimated future value of the next state (bootstrapping).

## Monte Carlo

Learns from sampled experience

The agent interacts with the environment and observes actual rewards and state transitions.

## Temporal Difference

Combines both ideas

Uses sampled experience like MC and bootstraps using the estimated value of the next state like DP.

| Feature | DP | MC | TD |
| --- | --- | --- | --- |
| Requires environment model | Yes | No | No |
| Learns from interaction | Not necessarily | Yes | Yes |
| Waits for episode completion | No | Usually yes | No |
| Uses actual sampled reward | Model reward | Yes | Yes |
| Bootstrapping | Yes | No | Yes |
| Update timing | Model-based updates | After episode | Every step |

The most important distinction is:
$$
\boxed{\text{MC uses actual return }G_t}
$$

$$
\boxed{\text{TD uses }R_{t+1}+\gamma V(S_{t+1})}
$$
# 9. TD learning for Action-Value
$$
Q(s,a)
$$
So far, we have studied TD learning of the state-value function
$$
V(s)
$$
.

But in many reinforcement learning algorithms, the agent needs to learn the action-value function:
$$
Q(s,a)
$$
This helps it determine which action is preferable in each state.

One important TD algorithm that uses action values is SARSA.

Its update equation is:
$$
\boxed{
Q(S_t,A_t)\leftarrow Q(S_t,A_t)+
\alpha\left[
R_{t+1}+\gamma Q(S_{t+1},A_{t+1})
-Q(S_t,A_t)
\right]
}
$$
This is an on-policy TD control algorithm.

Another important algorithm is Q-Learning, which uses:
$$
\boxed{
Q(S_t,A_t)\leftarrow Q(S_t,A_t)+
\alpha\left[
R_{t+1}+\gamma\max_a Q(S_{t+1},a)
-Q(S_t,A_t)
\right]
}
$$
The difference is:

- SARSA uses the value of the next action actually selected by the policy.

- Q-Learning uses the maximum estimated action value in the next state.

Both are TD-based learning algorithms, but they are used for learning action values and improving the policy, not just estimating the state-value function.

# 10. Advantages of Temporal Difference learning

### 1. Model-free learning

The agent does not need to know transition probabilities in advance.

### 2. Online learning

It updates its value after each transition.

It does not need to wait for the complete episode.

### 3. Bootstrapping

It can use the estimated value of the next state to update the current state.

### 4. More suitable for continuing tasks

TD methods can be applied to continuing environments that do not naturally have terminal states, provided the learning formulation and convergence assumptions are appropriate.

### 5. Incremental learning

It can learn continuously as the agent interacts with the environment.

# 11. Limitations of TD learning

- The value estimates may initially be inaccurate.

- It depends on the learning rate
$$
\alpha
$$
.

- The learning rate must be selected appropriately.

- Poor exploration may prevent the agent from discovering useful states or actions.

- Bootstrapping can propagate errors from inaccurate estimates of the next state.

- In stochastic environments, the TD error can fluctuate considerably.

# 12. Monte Carlo vs Temporal Difference — final comparison

| Parameter | Monte Carlo | Temporal Difference |
| --- | --- | --- |
| Learning target | Complete return
$$
G_t$ | One-step target $R_{t+1}+\gamma V(S_{t+1})
$$
|
| Update | After episode | After every step |
| Model required | No | No |
| Bootstrapping | No | Yes |
| Episode completion | Usually required | Not required |
| Learning | Return averaging | Incremental target correction |
| Variance | Often higher | Often lower |
| Bias | Return target is unbiased for the value under the sampling policy, with sufficient sampling | One-step target depends on current value estimate; may be biased before convergence |
| Example | First-Visit MC, Every-Visit MC | TD(0), SARSA, Q-Learning |

## 13. The entire TD learning process in one example

## What the agent actually does

1. Start in state A
Current estimate V(A) = 0

2. Take an action
Move from A to B, receive reward +2

3. Calculate TD target
2 + 0.9 × V(B)

4. Calculate TD error
TD Target − Current V(A)

5. Update V(A)
V(A) ← V(A) + α × TD Error

6. Move to B and repeat
Continue updating values from observed transitions

The agent continuously adjusts its value estimates based on the difference between its current prediction and the new TD target.

## 14. Important formulas to remember for your exam

## TD(0) formula sheet

TD target
$$
R_{t+1}+\gamma V(S_{t+1})
$$
TD error
$$
\delta_t=R_{t+1}+\gamma V(S_{t+1})-V(S_t)
$$
TD update
$$
V(S_t)\leftarrow V(S_t)+\alpha\delta_t
$$
Expanded TD update
$$
V(S_t)\leftarrow V(S_t)+\alpha
[R_{t+1}+\gamma V(S_{t+1})-V(S_t)]
$$
# 15. Final conceptual understanding

Imagine that the agent predicts:

"If I am in state A, I expect to obtain a return of 4."

It performs an action, moves to B, receives a reward of 3, and currently estimates:
$$
V(B)=6
$$
With:
$$
\gamma=0.9
$$
the new TD target is:
$$
3+0.9(6)=8.4
$$
The old prediction was 4, whereas the new target is 8.4.

The TD error is:
$$
\delta=8.4-4=4.4
$$
If the learning rate is:
$$
\alpha=0.2
$$
then:
$$
V(A)=4+0.2(4.4)
$$

$$
V(A)=4+0.88
$$

$$
\boxed{V(A)=4.88}
$$
The agent has increased its estimate of A from 4 to 4.88 based on the new experience.

This is the essence of Temporal Difference learning.
$$
\boxed{
\text{Prediction}
\rightarrow
\text{Experience}
\rightarrow
\text{TD Error}
\rightarrow
\text{Correction}
}$

The most important point: TD learning does not wait for the final outcome of an episode. It learns by correcting its current prediction using the observed reward and its estimate of the next state's value.

Next, the natural progression is to study SARSA and Q-Learning in detail with complete numerical simulations, since these are the most important TD-based algorithms for learning optimal actions in RL.

If you want, I can:

- Simulate third episode updates

- Explain SARSA vs Q-Learning differences

- Derive TD learning convergence intuition
