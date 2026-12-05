# 2. Clocks and event ordering

A clock can answer two different questions. A physical clock estimates when an event occurred. A logical clock captures ordering constraints between events. Replicas need an ordering rule when applying the same updates in different orders could leave them in different states.

## Happened-before and concurrency

![A message creates a causal edge between local histories](assets/causal-partial-order.svg)

*Follow the arrows to decide what can causally precede what.*

Lamport's relation $\rightarrow$ is the smallest relation satisfying:

1. If $a$ and $b$ occur in the same process and $a$ occurs first, then $a\rightarrow b$.
2. If $a$ sends a message and $b$ receives it, then $a\rightarrow b$.
3. If $a\rightarrow b$ and $b\rightarrow c$, then $a\rightarrow c$.

Events are **concurrent**, written $a\parallel b$, when neither $a\rightarrow b$ nor $b\rightarrow a$.

- Happened-before is transitive and irreflexive.
- Concurrency is symmetric but not transitive.
- A causal path represents a possible flow of information.

![Causally related and concurrent events](assets/causal-vs-concurrent.png)

*Events with no directed path in either direction are concurrent.*

To identify concurrent pairs, draw each process in its time direction and each message arrow from send to delivery. Check reachability in both directions for each cross-process pair. For example, let $a_1\to a_2$, $b_1\to b_2$, and let the only message go from $a_1$ to $b_2$. The concurrent pairs are $(a_1,b_1)$, $(a_2,b_1)$, and $(a_2,b_2)$. The pair $(a_1,b_2)$ is causal because of the message arrow.

## Lamport scalar clocks

Each process $P_i$ stores an integer $L_i$.

```text
Initially: Li := 0
Before each local or send event: Li := Li + 1
Send m with timestamp Li
On receiving m with timestamp t:
    Li := max(Li, t) + 1
```

Lamport clocks satisfy

$$a\rightarrow b\implies L(a)<L(b).$$

The converse is false because concurrent events can receive different scalar timestamps. To give every event a unique timestamp, pair its scalar clock value with its process ID. Compare clock values first and IDs second. If two events have timestamp 6 at processes 1 and 2, the pairs $(6,1)$ and $(6,2)$ are unique and order process 1's event first. This tie-break orders otherwise unordered events without establishing a causal link.

### Worked example: receiving a later timestamp

**Question.** $P_2$ is at 4 when it receives a message that $P_1$ sent with timestamp 6. What timestamp should $P_2$ assign to the receive?

**Solution.** Compare the local clock with the message's timestamp. The receive must be later than both, so use $\max(4,6)+1$.

**Result.** The receive is stamped **7**.

![Lamport scalar-clock trace](assets/lamport-clock-trace.png)

*Follow the arrow from the send at time 6 to the receive on the lower timeline.*

### Worked example · Causality across three processes

**Question.** Start at zero. P1 does $a$, sends $m_1$ to P2, then does $e$. P2 receives $m_1$, does $b$, and sends $m_2$ to P3. P3 does $c$, receives $m_2$, then does $d$. Assign scalar timestamps and identify the causal relationships.

**Solution.** Each local or send event adds 1. Receiving $m_1$ stamped 2 gives P2 time 3. Receiving $m_2$ stamped 5 gives P3 time $\max(1,5)+1=6$. Combine the per-process chains with the two send-to-receive arrows. The message path from $a$ through $b$ to $d$ orders those three events. Event $c$ is concurrent with $a$, $b$, and $e$. Event $e$ follows $a$ and the send of $m_1$, and is concurrent with $b$ and $d$.

**Result.** P1's timestamps are **1, 2, 3**. P2's are **3, 4, 5**. P3's are **1, 6, 7**. Even though $L(e)=3<L(d)=7$, $e$ and $d$ are concurrent.

## Vector clocks

With $n$ processes, $P_i$ stores $V_i[1..n]$. The entry $V_i[j]$ is $P_i$'s knowledge of the progress of $P_j$.

```text
Initially: Vi := [0, ..., 0]
On each local or send event: Vi[i] := Vi[i] + 1
A send attaches a copy of Vi
On receiving a vector Vm at Pi:
    for every k: Vi[k] := max(Vi[k], Vm[k])
    Vi[i] := Vi[i] + 1
```

![Vector-clock update rules](assets/vector-clock-rules.png)

Vectors are compared componentwise:

$$V<W\iff(\forall k:V[k]\le W[k])\land(\exists j:V[j]<W[j]).$$

For event timestamps,

$$a\rightarrow b\iff V(a)<V(b).$$

Incomparable vectors represent concurrent events. This equivalence is called **strong consistency of logical timestamps**. With unit increments, $V(a)[j]$ counts the events of $P_j$ in the causal history of $a$, including $a$ itself if it occurred on $P_j$. Therefore $\sum_j V(a)[j]-1$ counts the events strictly before $a$.

### Worked example: merge what two processes know

**Question.** $P_2$ has vector $[0,1,0]$ and receives a message from $P_1$ carrying $[2,0,0]$. What is the receive event's vector?

**Solution.** Take the componentwise maximum to get $[2,1,0]$. Now increment the second component because the receive is another event at $P_2$.

**Result.** The receive is stamped **$[2,2,0]$**. It incorporates knowledge of two events at $P_1$ and counts the receive as the second event at $P_2$.

![Vector-clock execution trace](assets/vector-clock-trace.png)

*Follow the first arrow from the upper timeline to the middle one.*

In general, exact causal comparison can require a vector of length $n$. The next technique reduces what each **message** carries while keeping the full vector locally.

## Differential vector clocks and matrix time

In the worst case, exact causality represented by componentwise-ordered vectors needs $n$ components for $n$ processes. This lower bound concerns the full logical timestamp. A sender can sometimes transmit fewer components if the receiver can reconstruct it.

### Singhal-Kshemkalyani differential technique

Successive messages to the same destination often differ in only a few vector entries. A sender therefore transmits only changed pairs $(index,value)$ instead of the complete vector.

Process $P_i$ maintains:

- $LS_i[j]$: the value of $V_i[i]$ when it last sent to $P_j$;
- $LU_i[k]$: the value of $V_i[i]$ when component $V_i[k]$ was last updated; in other words, when $P_i$ last learned newer information about $P_k$.

On a send to $P_j$, first increment $V_i[i]$ and set $LU_i[i]$ to the new local time. Send pairs $(k,V_i[k])$ only for $LS_i[j]<LU_i[k]$, then set $LS_i[j]$ to the new local time. On delivery, the recipient takes the componentwise maximum for the transmitted entries and increments its own component. Record the recipient's new local time in its $LU$ entry for every component that changed, including its own.

**Question.** $P_i=P_1$ previously sent vector $[4,1,2]$ to $P_j$ and now sends at $[6,1,3]$. Which entries must travel if only changed components are transmitted and the FIFO baseline is established?

**Solution.** Components 1 and 3 changed; component 2 remains 1. FIFO delivery ensures the receiver has merged the earlier message before this differential update.

**Result.** Transmit **$(1,6)$ and $(3,3)$**. The vector and two auxiliary arrays use $O(n)$ space per process; worst-case messages still carry all $n$ components.

### Matrix time

Process $P_i$ maintains an $n\times n$ matrix $mt_i$:

- $mt_i[i,i]$ is $P_i$'s local logical clock;
- $mt_i[i,*]$ is $P_i$'s ordinary vector-clock view; its entry $mt_i[i,j]$ is the latest time of $P_j$ known directly to $P_i$; and
- $mt_i[j,k]$ means that $P_i$ believes $P_j$ knows about $P_k$ up to time $mt_i[j,k]$.

Vector time records what $P_i$ knows. Matrix time also records what $P_i$ knows that other processes know.

#### Updating the matrix

For a local or send event, $P_i$ advances its own clock (usually $d=1$):

$$
mt_i[i,i] := mt_i[i,i]+d, \qquad d>0.
$$

Every message carries the sender's matrix $mt$. On receiving it from $P_j$, $P_i$ does two things. First, it merges $P_j$'s row into its own row: what $P_j$ knew is now also known to $P_i$.

$$
mt_i[i,k] := \max(mt_i[i,k], mt[j,k]) \qquad (1\le k\le n).
$$

Second, it takes the maximum of every matrix entry, so it also learns what the sender knew about other processes' knowledge:

$$
mt_i[k,l] := \max(mt_i[k,l], mt[k,l]) \qquad (1\le k,l\le n).
$$

It then advances its diagonal entry and delivers the message.

In the example below, event $e$ occurs at $P_i$ after messages from $P_j$ and $P_k$ arrive.

![Matrix time after messages arrive from two processes](assets/matrix-time-slide-figure.jpg)

At $e$, row $i$ says that $P_i$ knows $P_k$ up to $e_k^2$ and $P_j$ up to $e_j^2$. The cross entries say more: $mt_e[j,k]=x_k^1$ means $P_i$ knows that $P_j$ has seen $P_k$ only up to $e_k^1$; similarly, $mt_e[k,j]=x_j^1$ describes what $P_k$ knows about $P_j$. Those cross entries are what a vector clock cannot store.

#### Basic property

For a fixed process $P_l$, examine column $l$. If

$$
\min_k(mt_i[k,l])\ge t,
$$

then $P_i$ knows that every process knows $P_l$ has reached time $t$. An algorithm can use this to discard information from $P_l$ with timestamp at most $t$. The cost is $O(n^2)$ space.

## Causal message delivery

Causal delivery requires that if `send(m1) -> send(m2)` and a process delivers both messages, it delivers $m_1$ before $m_2$. Concurrent messages may be delivered in either order.

### Birman-Schiper-Stephenson broadcast

For BSS, $V_i[k]$ counts causal broadcasts from $P_k$ known at $P_i$; it is not the all-events vector used in the previous section. Receiving another process's broadcast does not independently increment the receiver's own component.

### Worked example: a dependent broadcast arrives first

**Question.** $P_0$ broadcasts $m$. After delivering $m$, $P_1$ broadcasts $m^*$. At $P_2$, $m^*$ arrives before $m$. All broadcast counters begin at zero. Find the delivery order and $P_2$'s final vector.

**Solution.** Check both the sender's sequence number and the counts from other senders.

![Enforcing causal communication using vector clocks](assets/causal-communication-slide.jpg)

1. $P_0$ broadcasts $m$ with timestamp $[1,0,0]$.
2. $P_1$ receives $m$, so it knows $P_0$'s first broadcast. It then broadcasts $m^*$ with timestamp $[1,1,0]$. Therefore `send(m) -> send(m*)`.
3. Network delays allow $m^*$ to reach $P_2$ before $m$. At this point $V_2=[0,0,0]$.
4. For $m^*$, the sender condition passes because $T[1]=1=V_2[1]+1$. However, the dependency condition fails because $T[0]=1>V_2[0]=0$: the timestamp says that $m^*$ depends on a broadcast from $P_0$ that $P_2$ has not delivered.
5. $P_2$ buffers $m^*$. When $m$ arrives, it delivers $m$ and reaches $[1,0,0]$. The buffered message now satisfies both conditions, so $P_2$ delivers $m^*$ and reaches $[1,1,0]$.

**Result.** $P_2$ delivers **$m$ before $m^*$** and finishes at **$[1,1,0]$**.

Before $P_i$ broadcasts $m$, it increments $V_i[i]$ and attaches $T=V_i$. Process $P_j$, where $j\ne i$, may deliver $m$ only when:

1. $T[i]=V_j[i]+1$ - it is the next broadcast expected from $P_i$;
2. $T[k]\le V_j[k]$ for every $k\ne i$ - every other causal predecessor is already known.

Otherwise, $P_j$ buffers the message. After delivery it updates its vector componentwise and rechecks the buffer.

## Physical clocks and synchronization

Let $C_i(t)$ be process $i$'s clock reading at real time $t$.

- **Offset** (also called *skew* here): difference between two clock readings at one instant.
- **Drift rate:** difference between a clock's rate and the reference rate. A rate difference makes the offset change over time.
- **External synchronization:** $|C_i(t)-UTC(t)|\le D$.
- **Internal synchronization:** $|C_i(t)-C_j(t)|\le D$ for all $i,j$.

External synchronization within $D$ implies pairwise disagreement of at most $2D$. Internal synchronization alone gives no guarantee about UTC.

![Fast, perfect, and slow physical clocks](assets/clock-drift.png)

*A rate error accumulates, so clock offset grows between synchronizations.*

A **local clock** is maintained by one node. A **global time reference** is a shared scale, such as UTC, that nodes can only estimate with synchronization. If $A$ is 3 ms ahead of UTC and $B$ is 2 ms behind, their local clocks disagree by 5 ms. With a synchronous graph model, the common round number supplies a global logical time. In a line $A-B-C$, a broadcast from A reaches B after round 1 and C after round 2. An asynchronous graph has no common round boundary. Local logical clocks can still track the causal order of the sends and receives.

### Sources of physical time

A quartz oscillator gives a machine regular ticks, with a small rate error that accumulates as drift. Atomic clocks use a stable atomic frequency as a reference. GPS receivers compare arrival times of signals carrying satellite positions and send times. In the basic model, four signals supply equations for three position coordinates and the receiver's clock offset.

If each clock's fractional rate error is at most $\rho$, two clocks that start aligned can diverge by up to $2\rho t$ after elapsed time $t$. To hold pairwise skew below $D$ from an ideal alignment, resynchronize within $D/(2\rho)$.

In the idealized GPS range model, satellite $s$ broadcasts position $(x_s,y_s,z_s)$ and send time $t_s$. If the receiver's displayed arrival time is $t_r$ and $b$ is its clock reading minus reference time, then

$$\sqrt{(x-x_s)^2+(y-y_s)^2+(z-z_s)^2}=c(t_r-b-t_s).$$

Here $c$ is signal propagation speed and $(x,y,z)$ is the unknown receiver position. Four satellites supply four equations for three coordinates and $b$, ignoring propagation and measurement corrections.

If a build system’s editor and compiler use different clocks, an edited source file can appear older than the compiled output even though the edit happened later.

### Cristian's method

A client sends a request at local time $t_0$, receives the server's timestamp $T_s$ at $t_1$, and assumes roughly equal forward and reverse delays. With negligible server processing, it estimates the server time as

$$T_s+\frac{t_1-t_0}{2}.$$

The estimate is uncertain because the two network delays need not be equal.

![Cristian clock-synchronization exchange](assets/cristian-algorithm.png)

### Four-timestamp exchange

In a four-timestamp Cristian exchange, $t_1$ and $t_4$ are the client’s send and receive times. The server receives at $t_2$ and replies at $t_3$.

$$\delta=(t_4-t_1)-(t_3-t_2),$$

$$\theta=\frac{(t_2-t_1)+(t_3-t_4)}{2}.$$

$\delta$ removes server processing time from the observed round trip. The offset $\theta$ averages the forward and reverse estimates under the symmetry assumption.

**Question.** A four-timestamp exchange gives $(t_1,t_2,t_3,t_4)=(100,116,120,124)$ ms. Find the network round trip and server offset relative to the client under symmetric path delays.

**Solution.** Total elapsed client time is $124-100=24$ ms; server processing is $120-116=4$ ms. Subtract processing to obtain $\delta=24-4=20$ ms. The forward and reverse offset estimates give $\theta=((116-100)+(120-124))/2=(16-4)/2$.

**Result.** Network round trip is **20 ms** and the server is estimated **6 ms ahead**. Asymmetric forward/reverse delays bias the offset estimate.

### Berkeley method

A master contacts the members and estimates their offsets using a clock exchange. It averages the estimated readings and tells each member how far to adjust toward that average. Berkeley synchronization aligns the group internally.

### Network Time Protocol

NTP arranges time sources in layers called **strata**. Stratum 0 provides the reference, such as an atomic clock. Stratum 1 servers synchronize to such a reference. A client contacts a time server to estimate its offset.

### Ordering with synchronised clocks

This ordering method assumes synchronized clocks and a known upper bound $\Delta$ on delivery delay. Each sender adds its local time to the message. A receiver holds a message stamped $t$ until time $t+\Delta$, then delivers eligible messages in timestamp order. Waiting gives earlier-stamped messages their full delivery window. This reasoning requires a common time and a known delay bound.

### Clock skew and authentication

Kerberos checks that an authenticator's timestamp is close to the server clock. Clock skew can make a fresh request look stale or keep an old timestamp inside the server's acceptance window. A replay cache separately records authenticators already seen, and synchronized clocks keep the window meaningful.

### Worked example · Cristian or Berkeley

**Question.** A client sends at 10:15:20.200, receives the reply at 10:15:20.500 and reads server time 10:15:20.320 in it. Estimate the time at receipt. Which method suits hospital servers that need to agree internally and lack a consistently available central time source?

**Solution.** The round trip is $500-200=300$ ms. Assuming symmetric delays and negligible processing, add $150$ ms to the server timestamp. A longer return path makes the half-round-trip estimate too small. Berkeley can align the hospitals to a group average using an elected coordinator. They need a way to replace that coordinator if it fails.

**Result.** Set the clock to about **10:15:20.470**. Use **Berkeley** for internal agreement, and account for variable delays and coordinator replacement.

### Worked example · Ten events on two processes

**Question.** Start both clocks at zero. Process P runs $a,b,c,d,e$ and Q runs $f,g,h,i,j$. The messages are $a\to f$, $b\to h$, $c\to j$, $g\to d$, and $i\to e$. Find the scalar and vector timestamps.

**Solution.** Follow each process in order and resolve sends before their matching receives. At $d$, for instance, P's scalar is 3 and $g$ carries 3, so $d$ gets 4. Merge $(3,0)$ and $(1,2)$, then increment P's component to get $(4,2)$.

**Result.** Vector components are in the order $(P,Q)$.

| Event | Scalar | Vector | Event | Scalar | Vector |
|---|---:|---|---|---:|---|
| $a$ | 1 | $(1,0)$ | $f$ | 2 | $(1,1)$ |
| $b$ | 2 | $(2,0)$ | $g$ | 3 | $(1,2)$ |
| $c$ | 3 | $(3,0)$ | $h$ | 4 | $(2,3)$ |
| $d$ | 4 | $(4,2)$ | $i$ | 5 | $(2,4)$ |
| $e$ | 6 | $(5,4)$ | $j$ | 6 | $(3,5)$ |

### Version vectors and replica convergence

A **version vector** tracks an object's update history, with one counter per replica. A replica increments its own component when it writes. Componentwise comparison tells whether a version descends from another or whether both are concurrent. For example, $(2,1)$ supersedes $(1,1)$, and $(2,1)$ and $(1,2)$ represent concurrent updates. To reconcile them, resolve the values, merge the counters to $(2,2)$, and advance the resolver's counter for the new write.

**Eventual consistency** means replicas converge once new updates stop and communication resumes. Version vectors identify which histories to keep or reconcile. Replicas still need to exchange updates and agree on how to resolve concurrent values.

## Choosing a clock

| Property           | Physical clock                          | Lamport clock                            | Vector clock                                 |
| ------------------ | --------------------------------------- | ---------------------------------------- | -------------------------------------------- |
| Meaning            | Approximate wall time                   | Causality-consistent scalar              | Exact causality in the model                 |
| Size               | One timestamp                           | One integer                              | $n$ integers                                 |
| Detect concurrency | No                                      | No                                       | Yes                                          |
| Ordering           | Numerical order may be wrong under skew | Total order needs a process-ID tie-break | Partial order; total order needs a tie-break |
| Main use           | Deadlines, leases, logs                 | Arbitration and ordering                 | Causal delivery and dependency tracking      |

## Course material

- [Logical Clocks and Event Ordering](sources/02_Logical-Clocks-and-Event-Ordering.pdf)
- [Synchronization of Clocks](sources/03_Synchronization-of-Clocks.pdf)
- [Dynamo object versioning](https://www.amazon.science/publications/dynamo-amazons-highly-available-key-value-store)
- [Kerberos V5, RFC 4120](https://www.rfc-editor.org/rfc/rfc4120.html)
