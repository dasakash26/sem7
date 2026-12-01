# 2. Clocks and event ordering

A clock can answer two different questions. A physical clock estimates when an event occurred. A logical clock captures ordering constraints between events. Replicas need an ordering rule when applying the same updates in different orders could leave them in different states.

## At a glance

| Focus | Core idea | Key distinction |
|---|---|---|
| [**Causality**](#happened-before-and-concurrency) | Local order and message edges generate a partial order. | Concurrent events have neither happened-before direction. |
| [**Lamport**](#lamport-scalar-clocks) | Causality implies increasing timestamps. | A smaller scalar timestamp does not prove causality. |
| [**Vector time**](#vector-clocks) | Componentwise comparison can capture exact causality. | Incomparable vectors indicate concurrency under the stated model. |
| [**Physical time**](#physical-clocks-and-synchronization) | Estimate real time with delay and drift uncertainty. | Clock synchronization is not the same as causal ordering. |


![Replicas applying concurrent updates in different orders](assets/replica-clock-inconsistency.png)


## Happened-before and concurrency

![A message creates a causal edge between local histories](assets/causal-partial-order.svg)

*Local arrows and send→receive arrows generate happened-before by transitivity. C and Y are concurrent in this pictured execution.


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

### Testing claims about concurrency

**Question.** Are the following implications valid for distinct events: (i) $a\parallel b$ and $b\to c$ imply $a\to c$; (ii) $a\parallel b$ and $b\parallel c$ imply $a\parallel c$?

**Solution.** Use three different processes, one for each named event. For (i), let $b$ send a message received at $c$, and leave $a$ independent of both. Then $b\to c$ but $a\parallel c$. For (ii), let $a$ send a message received at $c$, and leave $b$ independent of both. Then $a\parallel b$ and $b\parallel c$, yet $a\to c$.

**Result.** Both implications are false. Concurrency is symmetric but is not transitive, and a relation through one concurrent event does not determine another causal relation.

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

![Lamport scalar-clock trace](assets/lamport-clock-trace.png)

*In the diagram, $P_2$ is at time 4 and receives timestamp 6 from $P_1$, so it advances to $\max(4,6)+1=7$.*

### Worked Lamport trace

**Question.** Initially all clocks are zero. $P_1$ performs $a$, sends $m_1$ to $P_2$, then performs $e$. $P_2$ receives $m_1$, performs $b$, and sends $m_2$ to $P_3$. $P_3$ performs $c$ before receiving $m_2$, then performs $d$. Timestamp every event and identify causality among $a,b,c,d,e$.

**Solution.** Increment for local/send events; use $\max(\text{local},\text{received})+1$ on receipt.

| Process | Events in local order and timestamps |
|---|---|
| $P_1$ | $a:1$, send $m_1:2$, $e:3$ |
| $P_2$ | receive $m_1:3$, $b:4$, send $m_2:5$ |
| $P_3$ | $c:1$, receive $m_2:6$, $d:7$ |

Follow process order and message arrows. The path through both messages gives $a\to b\to d$; local order also gives $a\to e$ and $c\to d$. No message carries information from $e$ to the other named events.

**Result.** Causal pairs are $(a,b),(a,d),(a,e),(b,d),(c,d)$. Concurrent pairs are $(a,c),(b,c),(b,e),(c,e),(d,e)$. Equal scalar timestamps imply concurrency for distinct events; unequal scalar timestamps alone do not decide causality.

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

### Short trace

1. $P_1$ sends $m_1$ with $[1,0,0]$.
2. $P_2$ performs a local event and reaches $[0,1,0]$.
3. On receiving $m_1$, $P_2$ merges to $[1,1,0]$ and increments its own entry to get $[1,2,0]$.
4. $P_2$ sends $m_2$ with $[1,3,0]$.
5. $P_3$ independently sends $m_3$ with $[0,0,1]$.

$m_2$ and $m_3$ are concurrent because their vectors are incomparable.

![Vector-clock execution trace](assets/vector-clock-trace.png)

### Worked scalar and vector timestamps

**Question.** Start both scalar clocks at zero and both vectors at $(0,0)$, with components ordered $(P,Q)$. Process orders are $a,b,c,d,e$ at $P$ and $f,g,h,i,j$ at $Q$. Messages are $a\to f$, $b\to h$, $c\to j$, $g\to d$, $i\to e$. Find all timestamps.

![Two process histories and five message dependencies](assets/2026-retest-q1d.png)

**Solution.** A send increments its own component. A receive merges the message vector componentwise and then increments its own component. At $d$, for example, $P$ has $(3,0)$ and receives $(1,2)$, producing $(4,2)$. Its scalar value is $\max(3,3)+1=4$. At $e$, merge $(4,2)$ with $(2,4)$ and increment $P$'s component.

| Process | Event | Scalar | Vector $(P,Q)$ |
|---|---|---:|---|
| $P$ | $a$ | 1 | $(1,0)$ |
| $P$ | $b$ | 2 | $(2,0)$ |
| $P$ | $c$ | 3 | $(3,0)$ |
| $P$ | $d$ | 4 | $(4,2)$ |
| $P$ | $e$ | 6 | $(5,4)$ |
| $Q$ | $f$ | 2 | $(1,1)$ |
| $Q$ | $g$ | 3 | $(1,2)$ |
| $Q$ | $h$ | 4 | $(2,3)$ |
| $Q$ | $i$ | 5 | $(2,4)$ |
| $Q$ | $j$ | 6 | $(3,5)$ |

**Result.** $e$ and $j$ both have scalar time 6 but incomparable vectors, so they are concurrent.

### Worked concurrency diagram

**Question.** The left process orders $e_1,e_2,e_3,e_4$ and the right orders $e_5,e_6,e_7,e_8,e_9$. Messages are $e_1\to e_6$, $e_7\to e_4$, $e_3\to e_9$. List concurrent pairs. Add a send concurrent with $e_5,e_6,e_7$ and a non-send event concurrent with $e_1,e_2,e_3$.

![Read time upward and follow the three message arrows](assets/2025-sem-co1-concurrency.png)

**Solution.** Same-process pairs are ordered. For each cross-process pair, test for a directed path in either direction. The first message orders $e_1$ before $e_6,e_7,e_8,e_9$; the second orders $e_5,e_6,e_7$ before $e_4$; the third orders $e_1,e_2,e_3$ before $e_9$.

| Left event | Concurrent right events |
|---|---|
| $e_1$ | $e_5$ |
| $e_2$ | $e_5,e_6,e_7,e_8$ |
| $e_3$ | $e_5,e_6,e_7,e_8$ |
| $e_4$ | $e_8,e_9$ |

Place the new send between $e_3$ and $e_4$, with its receive after $e_9$. Place the new non-send event between $e_5$ and $e_6$. Neither placement introduces a path to or from the events with which concurrency is required.

**Result.** There are **11 concurrent pairs**. To enforce causal delivery of messages, use the broadcast counters and hold-back tests below; those counters differ from the all-event vectors used in the preceding trace.

### Comparing a set of vector timestamps

**Question.** Are $(2,1,3,4)$, $(2,2,3,3)$ and $(3,3,2,5)$ pairwise concurrent event timestamps?

**Solution.** The first two reverse order in components 2 and 4. Compared with either, the third has a larger first component but a smaller third component. Every pair is therefore incomparable.

**Result.** All three pairs are concurrent under the full event-vector model.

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

The following example shows what happens when a dependent message arrives first.

![Enforcing causal communication using vector clocks](assets/causal-communication-slide.jpg)

1. $P_0$ broadcasts $m$ with timestamp $[1,0,0]$.
2. $P_1$ receives $m$, so it knows $P_0$'s first broadcast. It then broadcasts $m^*$ with timestamp $[1,1,0]$. Therefore `send(m) -> send(m*)`.
3. Network delays allow $m^*$ to reach $P_2$ before $m$. At this point $V_2=[0,0,0]$.
4. For $m^*$, the sender condition passes because $T[1]=1=V_2[1]+1$. However, the dependency condition fails because $T[0]=1>V_2[0]=0$: the timestamp says that $m^*$ depends on a broadcast from $P_0$ that $P_2$ has not delivered.
5. $P_2$ buffers $m^*$. When $m$ arrives, it delivers $m$ and reaches $[1,0,0]$. The buffered message now satisfies both conditions, so $P_2$ delivers $m^*$ and reaches $[1,1,0]$.

Before $P_i$ broadcasts $m$, it increments $V_i[i]$ and attaches $T=V_i$. Process $P_j$, where $j\ne i$, may deliver $m$ only when:

1. $T[i]=V_j[i]+1$ - it is the next broadcast expected from $P_i$;
2. $T[k]\le V_j[k]$ for every $k\ne i$ - every other causal predecessor is already known.

Otherwise, $P_j$ buffers the message. After delivery it updates its vector componentwise and rechecks the buffer.

### Worked BSS buffering trace

**Question.** Begin at $(0,0,0)$ in component order $(P_1,P_2,P_3)$. $P_2$ broadcasts $M_1$, then $M_2$. After delivering $M_1$, $P_1$ broadcasts $M_3$, then later delivers $M_2$. $P_2$ later delivers $M_3$. At $P_3$, arrival order is $M_2,M_3,M_1$. Find every vector update, including buffered arrivals.

![Broadcast events and arrival order at three processes](assets/2021-sem-co1-bss.png)

**Solution.** Only a broadcast increments the broadcaster's component. Application delivery merges the vector; an ineligible arrival leaves the delivered-message vector unchanged.

| Process | Event | Action | Vector afterward |
|---|---|---|---|
| $P_1$ | $a$ | Deliver $M_1$ | $(0,1,0)$ |
| $P_1$ | $b$ | Broadcast $M_3$ | $(1,1,0)$ |
| $P_1$ | $c$ | Deliver $M_2$ | $(1,2,0)$ |
| $P_2$ | $d$ | Broadcast $M_1$ | $(0,1,0)$ |
| $P_2$ | $e$ | Broadcast $M_2$ | $(0,2,0)$ |
| $P_2$ | $f$ | Deliver $M_3$ | $(1,2,0)$ |
| $P_3$ | $g$ | Buffer $M_2$: first $P_2$ broadcast missing | $(0,0,0)$ |
| $P_3$ | $h$ | Buffer $M_3$: dependency $M_1$ missing | $(0,0,0)$ |
| $P_3$ | $i$ | Deliver $M_1$ | $(0,1,0)$ |

After $i$, $M_2$ and $M_3$ are both eligible and are concurrent broadcasts. If $M_2$ is delivered first, the intermediate vector is $(0,2,0)$; if $M_3$ is first, it is $(1,1,0)$.

**Result.** After draining both buffered messages, $P_3$ reaches $(1,2,0)$ in either order. Checking only the sender-sequence condition would wrongly allow $M_3$ at $h$ before its cross-sender dependency $M_1$.

### Reading a causal-broadcast diagram

**Question.** Explain the vector updates and delayed delivery in the following three-process broadcast diagram.

![Broadcast counts at send and delivery events](assets/2025-sem-co1-vector-diagram.png)

**Solution.** $P_2$ broadcasts with $(0,1,0)$. $P_3$ delivers it and broadcasts with $(0,1,1)$. That second message reaches $P_1$ first, but depends on $P_2$'s first broadcast. $P_1$ buffers it until the missing message arrives, then delivers the two in causal order. After $P_2$ delivers $P_3$'s broadcast, its next broadcast carries $(0,2,1)$.

**Result.** All three processes reach $(0,2,1)$. Vector metadata identifies the missing dependency; Lamport scalar timestamp inequality alone cannot establish it.

### Schiper-Eggli-Sandoz protocol

SES applies causal order to **point-to-point** messages. A process tracks the timestamps of earlier sends it knows about, indexed by destination, and passes that knowledge along with messages. The receiver checks the entry for itself and buffers the message if it has yet to deliver a required predecessor. Delivery updates the receiver's knowledge and may unblock buffered messages.

**Question.** $P_1$ sends $a$ to $P_3$, then $b$ to $P_2$. After delivering $b$, $P_2$ sends $c$ to $P_3$. Message $c$ arrives at $P_3$ before $a$. Explain SES delivery and whether $P_3$ must receive $b$.

**Solution.** The chain $send(a)\to send(b)\to receive(b)\to send(c)$ makes $a$ a predecessor of $c$. Dependency metadata transferred through $b$ identifies the earlier send to destination $P_3$; $P_2$ passes that knowledge with $c$.

| Event at $P_3$ | Required action |
|---|---|
| $c$ arrives, but the recorded predecessor $a$ is missing | Buffer $c$; network arrival is not application delivery. |
| $a$ arrives and is delivered | Update dependency knowledge and recheck buffered $c$. |
| $c$ becomes eligible | Deliver it after $a$. |

**Result.** $P_3$ delivers **$a$ before $c$**. It does not wait for $b$, which was addressed to $P_2$. This destination-sensitive dependency tracking lets SES handle point-to-point communication; BSS's all-recipient broadcast counters cannot be applied unchanged. [Original SES paper](https://doi.org/10.1007/3-540-51687-5_45)

A **version vector** uses one counter per replica to represent the updates included in an object version. A dominating vector identifies a version that includes the other's update history. Incomparable versions may contain concurrent updates and need an application-specific merge. Under eventual consistency, replicas converge when updates stop and all updates propagate, provided reconciliation is deterministic or otherwise convergent.

### Concurrent object versions

**Question.** Two replicas initially agree on an object's version vector $(2,3)$. While disconnected, replica A makes one update and replica B independently makes one update. Compare the new versions and explain what is needed for convergence.

**Solution.** A increments its own component to $(3,3)$; B increments its own to $(2,4)$. Neither vector dominates the other: each includes an update absent from the other. A componentwise maximum $(3,4)$ records both histories only after both updates have been incorporated; choosing that metadata alone does not merge the object contents.

**Result.** The versions are **concurrent**. Replicas must propagate both updates and apply a convergent reconciliation rule, such as a suitable deterministic merge or application conflict resolution. Version vectors detect the conflict; they do not resolve it automatically.

## Physical clocks and synchronization

Let $C_i(t)$ be process $i$'s clock reading at real time $t$.

- **Offset** (also called *skew* here): difference between two clock readings at one instant.
- **Drift rate:** difference between a clock's rate and the reference rate. A rate difference makes the offset change over time.
- **External synchronization:** $|C_i(t)-UTC(t)|\le D$.
- **Internal synchronization:** $|C_i(t)-C_j(t)|\le D$ for all $i,j$.

External synchronization within $D$ implies pairwise disagreement of at most $2D$. Internal synchronization alone gives no guarantee about UTC.

![Fast, perfect, and slow physical clocks](assets/clock-drift.png)

*A rate error accumulates, so clock offset grows between synchronizations.*

A **local clock** is maintained by one node. A **global time reference** is a shared scale, such as UTC, that nodes can only estimate with synchronization. If $A$ is 3 ms ahead of UTC and $B$ is 2 ms behind, their local clocks disagree by 5 ms. Logical clocks supply coordination when a physical reference is absent or insufficiently precise.

### Sources of physical time

A quartz oscillator gives a machine regular ticks, with a small rate error that accumulates as drift. Atomic clocks use a stable atomic frequency as a reference. GPS receivers compare arrival times of signals carrying satellite positions and send times. In the basic model, four signals supply equations for three position coordinates and the receiver's clock offset.

If each clock's fractional rate error is at most $\rho$, two clocks that start aligned can diverge by up to $2\rho t$ after elapsed time $t$. To hold pairwise skew below $D$ from an ideal alignment, resynchronize within $D/(2\rho)$.

In the idealized GPS range model, satellite $s$ broadcasts position $(x_s,y_s,z_s)$ and send time $t_s$. If the receiver's displayed arrival time is $t_r$ and $b$ is its clock reading minus reference time, then

$$\sqrt{(x-x_s)^2+(y-y_s)^2+(z-z_s)^2}=c(t_r-b-t_s).$$

Here $c$ is signal propagation speed and $(x,y,z)$ is the unknown receiver position. Four satellites supply four equations for three coordinates and $b$, ignoring propagation and measurement corrections.

Clock errors also affect more than logs: a build system may misjudge whether a source is newer than its output, while a server may incorrectly accept an expired credential. Synchronization limits these errors; it does not replace causal ordering or authentication.

### Cristian's method

A client sends a request at local time $t_0$, receives the server's timestamp $T_s$ at $t_1$, and assumes roughly equal forward and reverse delays. With negligible server processing, it estimates the server time as

$$T_s+\frac{t_1-t_0}{2}.$$

The estimate is uncertain because the two network delays need not be equal.

![Cristian clock-synchronization exchange](assets/cristian-algorithm.png)

### Worked Cristian estimate and choice of synchronization method

**Question.** A client sends at 10:15:20.200 and receives a server reply at 10:15:20.500. The server's reply timestamp is 10:15:20.320. Find the round trip and estimated time on receipt. Assume negligible processing and equal path delays. Which method suits hospital servers needing internal agreement without a permanently reliable external source?

**Solution.** Round trip is $500-200=300$ ms. Estimated return delay is $300/2=150$ ms. Add this to the server timestamp: $320+150=470$ ms. Unequal path delays bias this estimate; processing time must be removed if it is significant.

**Result.** Set the client to **10:15:20.470** at receipt, an adjustment of $-30$ ms relative to its displayed time. Berkeley can align the hospital group internally, provided a working master can be elected/replaced and enough reliable samples remain. It does not itself guarantee UTC accuracy.

### Four-timestamp exchange

The four-timestamp exchange shown with Cristian's method and used in NTP records client send $t_1$, server receive $t_2$, server send $t_3$, and client receive $t_4$:

$$\delta=(t_4-t_1)-(t_3-t_2),$$

$$\theta=\frac{(t_2-t_1)+(t_3-t_4)}{2}.$$

$\delta$ removes server processing time from the observed round trip. The offset $\theta$ averages the forward and reverse estimates under the symmetry assumption.

**Question.** A four-timestamp exchange gives $(t_1,t_2,t_3,t_4)=(100,116,120,124)$ ms. Find the network round trip and server offset relative to the client under symmetric path delays.

**Solution.** Total elapsed client time is $124-100=24$ ms; server processing is $120-116=4$ ms. Subtract processing to obtain $\delta=24-4=20$ ms. The forward and reverse offset estimates give $\theta=((116-100)+(120-124))/2=(16-4)/2$.

**Result.** Network round trip is **20 ms** and the server is estimated **6 ms ahead**. Asymmetric forward/reverse delays bias the offset estimate.

### Berkeley method

A master polls the members, estimates their offsets, removes faulty outliers, computes an average, and sends each member a relative adjustment. Berkeley synchronization aligns the group internally; it does not require UTC.

### Network Time Protocol

NTP servers are arranged in **strata**, or hierarchy levels, according to their distance from an accurate reference clock. Clients exchange timestamps, filter samples, and estimate delay and offset. They normally discipline the clock rate to correct small errors. Large offsets can require stepping the clock. [NTPv4 specification](https://www.rfc-editor.org/rfc/rfc5905.html)

### Ordering with synchronised clocks

With ideal synchronized clocks and delivery bounded by $\Delta$, buffer a message stamped $t$ until $t+\Delta$. By then all earlier-stamped messages have had time to arrive. With imperfect clocks, allow for the stated pairwise skew in the hold-back bound. With unbounded delay, this physical-time rule cannot guarantee that an earlier-stamped message has arrived. For example, a service may accept a signed request only if its timestamp is within five minutes of server time. A server clock far behind UTC can accept a replay that should have expired. Authentication establishes who supplied a timestamp, and synchronization lets the receiver apply the intended freshness window.

## Choosing a clock

| Property           | Physical clock                          | Lamport clock                            | Vector clock                                 |
| ------------------ | --------------------------------------- | ---------------------------------------- | -------------------------------------------- |
| Meaning            | Approximate wall time                   | Causality-consistent scalar              | Exact causality in the model                 |
| Size               | One timestamp                           | One integer                              | $n$ integers                                 |
| Detect concurrency | No                                      | No                                       | Yes                                          |
| Ordering           | Numerical order may be wrong under skew | Total order needs a process-ID tie-break | Partial order; total order needs a tie-break |
| Main use           | Deadlines, leases, logs                 | Arbitration and ordering                 | Causal delivery and dependency tracking      |

## Course material

- [Logical clocks, pp. 2–49](sources/02_Logical-Clocks-and-Event-Ordering.pdf#page=2)
- [Clock synchronization, pp. 2–26](sources/03_Synchronization-of-Clocks.pdf#page=2)
