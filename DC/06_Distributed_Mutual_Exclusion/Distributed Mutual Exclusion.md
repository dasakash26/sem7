# 6. Distributed Mutual Exclusion

A **critical section** (CS) is the part of a program that needs exclusive access to a resource. Suppose two booking servers both read that seat 12 is free and then each sells it. Put the check and update in one critical section. The first server checks and reserves the seat. When the second server enters, it sees the reservation and rejects the booking.

## Requirements and performance

```text
request section -> critical section (CS) -> release section -> remainder section
```

| Requirement | What the protocol must guarantee |
|---|---|
| Safety (mutual exclusion) | At most one process is in the critical section. |
| Progress (deadlock freedom) | If requests are pending, some requester eventually enters, assuming each holder eventually exits. |
| Starvation freedom | Each correct requester eventually enters under the stated assumptions. |
| Fairness | A stated ordering rule applies, such as ordering competing requests by logical timestamp and process ID. |

Typical uses include exclusive writes to a shared file, inventory updates, and access to a shared device. Servers on different machines coordinate by sending messages. A local semaphore can coordinate threads on one server, and each server sees only its own state and the messages that have arrived.

**System model.** Each of the $N$ sites runs one process with a unique ID. A process can be **idle**, **waiting to enter**, or **executing the critical section**. It queues local requests and issues one at a time. While waiting, it still handles protocol messages. An **idle token** is held by a process that is idle. The protocols assume reliable delivery, finite critical sections, and no crashes unless stated otherwise. Message delays may vary.

| Approach | Entry condition |
|---|---|
| Permission-based (non-token) | Exchange request and reply messages to obtain permission from every other site, or from a coordinator in a centralized design. |
| Quorum-based | Obtain votes from a selected subset. Every two quorums share a voter, and a voter grants one request at a time. |
| Token-based | Hold the unique token. |

| Metric | How to measure it |
|---|---|
| Message cost | Sends attributable to one entry and release. |
| Synchronization delay $SD$ | Gap from one exit to the next entry when another process is waiting. |
| Response time | From issuing the request to leaving the critical section. When messages are needed, timing starts at the request send. |
| Saturated throughput | Approximately $1/(SD+E)$ entries per time unit, where $E$ is mean critical-section duration. |

![Timeline from request arrival to request messages, critical section entry, and exit. Response time spans request send to exit.](assets/critical-section-response-time.png)

*Response time includes both the wait after sending the request and the critical section itself.*

Let $T$ be a one-way message delay in the timing examples. Ignore local processing. If a request starts at 0 ms, enters at 4 ms, and exits at 9 ms, its **entry wait** is 4 ms and its **response time** is 9 ms. If the next waiting site enters at 11 ms, the **synchronization delay** is 2 ms. Under sustained demand, a 5 ms critical section and a 2 ms handoff give roughly one completion every 7 ms. **Low load** means requests seldom overlap. At **high load**, another request is already waiting when the current site exits.

## Centralized and distributed permission

A **central coordinator** keeps one owner and a FIFO queue. A process sends `REQUEST`, waits for `GRANT`, and sends `RELEASE` after leaving. The coordinator then grants the next queued request. This uses three messages per remote entry and is starvation-free with reliable delivery, finite critical sections and a live coordinator. The coordinator can become a bottleneck or fail. Distributed designs spread coordination across peers or voters, with different message costs and failure dependencies.

## Asynchronous shared memory

Processes read and write shared registers at unrelated speeds. Registers can be single-writer or multiwriter, and single-reader or multireader. For a single-writer register, the usual guarantees are:

| Register | What a read can return |
|---|---|
| Safe | The last completed value if no write overlaps. With overlap, any value in the register's domain. |
| Regular | The last completed value or a value from an overlapping write. |
| Atomic | A value consistent with an order in which each operation takes effect at one instant between its start and finish. |

For a shared memory made of many locations, a **consistency model** also says how operations appear across locations. Sequential consistency requires a common order that preserves each process's program order. Causal consistency requires agreement on causally related writes and allows concurrent writes to be observed in different orders.

In a shared-memory bakery algorithm, a requester takes a numbered ticket and waits for smaller $(\text{ticket},\text{ID})$ pairs. A choosing flag makes peers wait while a ticket is being assigned. The smallest outstanding ticket can proceed once ticket selection finishes and earlier holders exit. Progress assumes processes keep taking steps and clear their tickets on exit.

## Lamport permission algorithm

Every process keeps a **local queue** of outstanding requests, including its own. It sorts by logical time first and process ID second. Queues can differ while messages are in transit. On each reliable FIFO channel, messages from the same sender arrive in sending order.

### Protocol

1. **Request the critical section.** $P_i$ advances its Lamport clock and takes the new value $t_i$ as the request time. It inserts $(t_i,i)$ into its own queue and broadcasts `REQUEST` with that same timestamp to the other $N-1$ processes. The queue entry keeps its original timestamp.
2. **Receive a request.** If $P_j$ receives $P_i$’s request with time $t_i$, it updates its clock using $L_j\gets\max(L_j,t_i)+1$ and inserts $(t_i,i)$ into its queue. It immediately sends a `REPLY` to $P_i$, even if it is waiting or in the critical section. The reply carries **$P_j$’s current send timestamp**, which is later than $t_i$.
3. **Enter the critical section.** $P_i$ checks both conditions locally.
   - Its **own request is first** in its queue.
   - It has received **a message with a later timestamp from each other process**. Compare timestamp–sender pairs using the same order as the queue. In the basic protocol, each peer’s `REPLY` satisfies this check. A qualifying later message can also satisfy it, as in the optimization below.
4. **Release the critical section.** On exit, $P_i$ removes its own request and broadcasts a timestamped `RELEASE` to all peers. Its request remains queued throughout the critical section.
5. **Receive a release.** A peer updates its clock and removes the **sender’s request** from its own queue. If this exposes the peer’s own request at the front, it can enter once the later-message condition also holds.

**Purpose of the reply.** A `REPLY` confirms that the peer queued the request. For example, if $P_2$’s clock is 7 when it receives $P_1$’s request stamped 4, its clock becomes 8 and its reply is stamped 9 after the send increment. By FIFO, any earlier request that $P_2$ sent has already reached $P_1$ by the time that reply arrives.

### Correctness

**Safety.** Suppose two sites are in the critical section together. Call their requests earlier and later according to `(timestamp, process ID)`. Before entering, the later requester received a message from the earlier site stamped higher than the later request. That site sent its own request first, so FIFO placed the earlier request in the later site's queue before that message arrived. The earlier site is still in the CS, so its request remains ahead of the later request in that queue. The later site therefore failed the queue-head test.

**Fairness.** The same argument applies to entry order. The later request can reach the head only after the earlier site has entered, exited, and sent its release. Logical timestamp order preserves happened-before, and the process ID gives a deterministic order for equal timestamps. It need not match wall-clock arrival order for concurrent requests.

### Worked trace with four sites

**Question.** $P_1$ and $P_2$ issue overlapping Lamport requests $(4,1)$ and $(7,2)$ before receiving each other’s request. $P_3$ and $P_4$ are idle. With direct reliable FIFO channels, trace the queues and find the entry order and basic message count for both executions.

![Both Lamport queues put (4,1) before (7,2). P2 can enter once it receives P1’s release.](assets/lamport-request-queues.png)

*Queue states at the two contenders. P₃ and P₄ also receive and acknowledge requests.*

**Solution.** Both entry conditions must hold; having a local queue head alone does not permit entry.

| Step | What each requester can do |
|---|---|
| Both broadcast `REQUEST`. | Initially $P_1$ sees only $(4,1)$ and $P_2$ sees only $(7,2)$. Each has its own request at the front, but both still need later messages from their peers. |
| The requests cross. | $P_2$ inserts $(4,1)$ ahead of $(7,2)$ and replies to $P_1$. $P_1$ inserts $(7,2)$ behind $(4,1)$ and replies to $P_2$. $P_3$ and $P_4$ reply to both. |
| Both receive all replies. | $P_1$ enters because $(4,1)$ is first. $P_2$ has all its replies and still waits because $(4,1)$ is first in its queue too. |
| $P_1$ exits and sends `RELEASE`. | When the release reaches $P_2$, it removes $(4,1)$. Both entry conditions now hold for $P_2$, so it enters. |

**Result.** $P_1$ enters before $P_2$. Each execution uses $3(4-1)=9$ messages in the basic protocol, so both use **18**. Finite critical sections and eventual delivery allow both requests to complete.

### Worked trace · Ties and a delayed release

**Question.** Sites S1, S2 and S3 request with pairs $(5,1)$, $(5,2)$ and $(4,3)$. Find the entry order and explain what a delayed release from S3 does.

**Solution.** Timestamp 4 puts S3 first. At timestamp 5, ID 1 precedes ID 2. Even after S3 exits, a site that has yet to receive S3's release keeps its request ahead of both later ones. That wait protects mutual exclusion. Progress resumes when the release and remaining protocol messages arrive.

**Result.** **S3 → S1 → S2**. An eventual release preserves liveness under the delivery assumptions. A permanently missing release can block progress.

### Cost

Each entry uses $N-1$ requests, $N-1$ replies, and $N-1$ releases, for **$3(N-1)$** sends. The four-site example uses nine. The final release reaches the next waiting requester in **$T$** when its other entry condition is already met.

**Omitting a reply.** If $P_2$ already sent its request $(7,2)$ before receiving $P_1$’s request $(4,1)$, the request from $P_2$ itself satisfies $P_1$’s later-message test for that peer. FIFO ensures it comes after any smaller request that $P_2$ sent. The optimized cost is **$2(N-1)$ to $3(N-1)$**.

**Limitations.** Every site participates even when only one site wants to enter. Each site can hold up to $N$ queue entries. A failed peer can prevent the later-message test from succeeding, and a missing release can leave an old request at the head of the queue.

## Ricart-Agrawala

The reply grants permission. Deferring it until exit removes the separate release broadcast.

### Protocol

Use reliable FIFO channels for the version studied here. Each process $P_i$ initializes an array `RD` with one false flag per peer. `RD[j]` becomes true when $P_i$ owes $P_j$ a deferred reply.

```mermaid
stateDiagram-v2
    direction LR
    state "Waiting for replies" as Waiting
    state "In the critical section" as InCS
    Idle --> Waiting: Send REQUEST to all peers
    Waiting --> InCS: Receive all replies
    InCS --> Idle: Exit and send deferred replies
```

*Follow one process from requesting access to releasing it.*

**Request and enter.** Advance the logical clock, use its value as the request’s timestamp, and send `REQUEST(ts,i)` to all peers. Enter after all $N-1$ replies arrive. Receiving timestamped messages advances the local clock. Each outstanding request keeps the timestamp assigned when it was sent.

**Receive a request.** If you are also waiting to enter, compare the incoming request with the request you already sent. The smaller **request timestamp** has priority. If the timestamps tie, the smaller **process ID** wins.

| Receiver's state | Action |
|---|---|
| Idle | Reply immediately. |
| Waiting for replies to its own request | If the sender has priority, reply now so the sender can go first. If the receiver has priority, save the reply until it exits the critical section. |
| In the critical section | Save the reply until exit. |

Sending a reply gives the sender **one** permission. The sender still needs a reply from every other peer before it can enter.

**Release.** Exit the CS, send replies to every peer with a true `RD` flag, and clear each flag as its reply is sent.

### Two competing requests

**Question.** $P_1$ and $P_2$ both send their requests before receiving the other's request. Their timestamps are 47 and 32 respectively. A third process, $P_3$, stays idle. Who enters first, and when can the other process enter?

**Solution.** Both processes broadcast before either receives the other's request. The solid arrows show when those requests **arrive**. When $P_2$ receives timestamp 47, its local clock advances to at least 48, while its already-issued request keeps timestamp 32. Dashed arrows show replies.

```mermaid
sequenceDiagram
    participant P1 as P₁ · 47
    participant P2 as P₂ · 32
    participant P3 as P₃ · idle

    Note over P1,P2: Both broadcast before either receives
    P1->>P2: REQUEST (47, 1) arrives
    Note over P2: Defer reply to P₁
    P2->>P1: REQUEST (32, 2) arrives
    P1-->>P2: REPLY
    P1->>P3: REQUEST (47, 1) arrives
    P3-->>P1: REPLY
    P2->>P3: REQUEST (32, 2) arrives
    P3-->>P2: REPLY

    Note over P1: 1 of 2 replies
    activate P2
    Note over P2: 2 of 2 · Enter CS
    Note over P2: Exit CS
    deactivate P2
    P2-->>P1: Deferred REPLY
    Note over P1: 2 of 2 · Enter CS
```

**Result.** $P_2$ enters first because $(32,2)<(47,1)$. $P_1$ enters after receiving both replies, including the one $P_2$ sends on exit.

### Correctness and cost

Suppose $P_1$ has the earlier request and both processes try to enter together. $P_2$ needs a reply from $P_1$. If $P_1$ received $P_2$’s request before making its own, $P_1$’s clock update would make its own request later. So $P_1$ received it while waiting or in the CS and defers the reply until it exits. This prevents overlapping entries. With reliable delivery and finite critical sections, the earliest pending request can collect every reply once any current holder exits.

Each entry costs $N-1$ requests and $N-1$ replies, for **$2(N-1)$** sends. A deferred reply can hand off access in **$T$** if the successor already has all other replies. A failed process can block all requesters that need its permission.

**Implicit replies with bounded delay.** If each link takes at most $T$, processing is negligible, and delivery is reliable, an immediate permission can be encoded as silence. A receiver that defers must send `DEFERRED` immediately and later send the actual `REPLY`. The requester waits $2T$ on its own clock, which needs no shared clock origin, then treats silent peers as granting permission. It still waits for replies from peers that deferred. With $d$ deferrals the entry uses $(N-1)+2d$ messages. This saves traffic under low contention and may send more messages under heavy contention. With loss or an unbounded delay, silence cannot safely grant permission.

## Maekawa quorum algorithm

Each process $P_i$ has a voting set $R_i$ such that:

- $P_i\in R_i$;
- $R_i\cap R_j\ne\varnothing$ for all $i\ne j$.
- balanced constructions have $|R_i|\approx\sqrt N$.

Use reliable FIFO channels between sites. Each voter grants at most one request at a time. A requester’s own vote follows the same rule as the remote votes. The grant is also called a reply or acknowledgement.

A **coterie** is a family of quorums with two properties.

- **Intersection.** Every pair shares a voter. For example, $\{1,2,3\}$ and $\{5,7,9\}$ cannot both belong because they are disjoint. Intersection protects safety.
- **Minimality.** No quorum contains another as a proper subset. For example, including $\{1,3\}$ makes $\{1,2,3\}$ redundant. Minimality saves unnecessary votes. Intersection and one active vote per voter guarantee safety.

In a **balanced quorum system**, each quorum has the same size $K$ and each voter appears in the same number $D$ of quorums. The following seven-site construction has $K=D=3$.

| Requester | Voters |
|---|---|
| 0 | 0, 1, 2 |
| 1 | 1, 3, 5 |
| 2 | 2, 4, 5 |
| 3 | 0, 3, 4 |
| 4 | 1, 4, 6 |
| 5 | 0, 5, 6 |
| 6 | 2, 3, 6 |

For example, requesters 0 and 1 share voter 1. In this construction each pair shares exactly one voter. Counting the other quorums met by the $K$ voters gives $N-1=K(D-1)$. With $K=D$, this gives $N=K(K-1)+1$ and $K\approx\sqrt N$.

### Basic protocol

1. $P_i$ submits `REQUEST(ts,i)` to all voters in $R_i$, including its own local voter.
2. A free voter grants the highest-priority request it has received, using timestamp and ID. Once it grants, the vote is locked to that request. Later requests wait in the priority queue.
3. $P_i$ enters after every voter in $R_i$ grants.
4. On exit, it sends `RELEASE` to all voters. A voter clears the grant and serves the highest-priority queued request. It becomes free if its queue is empty.

### Safety and cost

Any two request quorums intersect. Their common voter cannot grant both simultaneously, so both requesters cannot enter together.

The basic design exchanges three messages per remote voter. This is **$3(K-1)$** for a quorum of size $K$ when the requester counts itself and local operations are free, usually reported as about $3\sqrt N$. Releasing the last needed vote and granting it to the waiting successor takes about **$2T$** across two remote hops.

### Deadlock

The basic algorithm can deadlock if requesters each hold some votes and wait for the rest. In the seven-site example, suppose requesters 0, 1, and 2 hold the votes shown below.

![Requester 0 waits for voter 1 held by 1, 1 waits for voter 5 held by 2, and 2 waits for voter 2 held by 0.](assets/maekawa-vote-deadlock.png)

*The three outstanding votes form a directed wait cycle.*

| Requester | Quorum | Votes held | Waiting for |
|---|---|---|---|
| 0 | $\{0,1,2\}$ | 0, 2 | Voter 1, granted to requester 1 |
| 1 | $\{1,3,5\}$ | 1, 3 | Voter 5, granted to requester 2 |
| 2 | $\{2,4,5\}$ | 4, 5 | Voter 2, granted to requester 0 |

The wait cycle is $0\to1\to2\to0$. Each requester still needs one vote, so none can enter and release its grants. This is a **liveness failure**. The one-vote rule still protects mutual exclusion. A voter can grant a later request before it learns that an earlier request is on the way.

**Global FIFO.** One way to rule out the cycle is to require delivery in increasing timestamp order across all senders, with IDs breaking ties. A common voter sees the earlier request first, so it cannot give its vote to a later requester while the earlier one is waiting for it. Each wait edge then points toward an earlier request, and a cycle would require timestamps to decrease back to their starting value. Ordinary per-channel FIFO orders messages from each sender separately. Global FIFO is a stronger delivery assumption.

### Resolving partial grants

| Message | When it is sent | Effect |
|---|---|---|
| **FAILED** | The voter tells an incoming requester that a higher-priority request is ahead of it. | The requester has evidence that it is blocked at this voter. Its request stays queued. |
| **INQUIRE** | A new request outranks the current grant and all other waiters. The voter asks the current grantee whether it can return the vote. | The voter keeps the current grant active until it receives a `YIELD` or `RELEASE`. |
| **YIELD** | An inquired requester gives back the vote if it is still waiting and has a `FAILED` from another needed voter, or has already yielded and is waiting for a replacement vote. | The voter requeues the requester and grants the highest-priority request. The old holder must obtain a fresh grant. |

If `INQUIRE` arrives before the requester knows whether it can collect all votes, it saves the inquiry and acts when that becomes clear. A requester in the CS keeps every vote until exit. A voter can use one outstanding inquiry per active grant.

**Question.** Use the same held votes as in the preceding deadlock example. Request priority is $0,1,2$, with 0 first. Trace one valid FAILED/INQUIRE/YIELD resolution and determine whether entry follows that priority order.

**Solution.** Keep a granted vote exclusive until its current holder yields or releases it.

1. Voter 2 holds its vote for requester 0 and sends `FAILED` to requester 2. Voter 5 holds its vote for requester 2, but requester 1 is earlier, so voter 5 sends `INQUIRE` to requester 2.
2. Requester 2 has a `FAILED`, so it sends `YIELD` to voter 5. Voter 5 requeues 2 and grants to 1. Requester 1 now has votes 1, 3, and 5 and enters.
3. When requester 1 exits, voter 1 grants to requester 0. Requester 0 now has votes 0, 1, and 2 and enters.
4. When requester 0 exits, voter 2 grants to requester 2. Once 2 also receives the fresh grant from voter 5, it holds votes 2, 4, and 5 and can enter.

**Result.** The CS order is **1 → 0 → 2**, despite requester 0 having the earliest timestamp.

Maekawa orders each voter’s waiting queue. Votes that already went out depend on arrival order at different voters. Ricart–Agrawala compares each pair of contenders directly and grants access in request priority order under its clock and delivery assumptions.

The extra conflict-handling exchanges raise the usual message count from about **$3\sqrt N$** to at most about **$5\sqrt N$** in the standard analysis.

## Suzuki-Kasami broadcast token algorithm

Only the site with the token may enter. A long-delayed request can arrive after that request has already been served. If a holder sends the token in response, the token takes an unnecessary trip. The algorithm uses **per-process sequence numbers** to identify requests and track which ones still need service. A sequence number counts a process’s broadcast requests for the token. The numbers of different processes do not define a global priority order.

| State | Stored at | Meaning |
|---|---|---|
| $RN_i[j]$ | Process $P_i$ | Largest request number for $P_j$ that $P_i$ knows about. |
| $LN[j]$ | Token | Most recent request number served for $P_j$. |
| `Q` | Token | FIFO queue of known pending requesters. |

Initially, all request numbers are zero and the token queue is empty.

### Protocol

**Request and enter.** If $P_i$ holds the idle token, it can enter immediately. Otherwise, it increments $RN_i[i]$, sends `REQUEST(i, sequence)` to all $N-1$ peers, and enters when it receives the token. Each process has at most one outstanding request.

**Receive a request.** On receiving `REQUEST(j, n)`, process $P_i$ updates $RN_i[j]$ to $\max(RN_i[j],n)$. A delayed message with a smaller sequence number cannot overwrite newer information. If $P_i$ has the token, it can compare its request record with the token’s last-served record.

$$RN_i[j]=LN[j]+1$$

This equality means **$P_j$ has a pending request**. If $P_i$ holds the idle token, it sends the token to $P_j$ immediately. If $P_i$ is entering or executing its own CS, it keeps the token and checks for pending requests on exit. If $RN_i[j]\le LN[j]$, all requests for $P_j$ known to $P_i$ have already been served.

**Release.** After $P_i$ exits, it updates the token.

1. Set $LN[i]$ to $RN_i[i]$.
2. Append each $P_j$ with $RN_i[j]=LN[j]+1$ that is absent from `Q`.
3. If `Q` is nonempty, remove its head and send the token there. Otherwise keep the token idle.

### Worked token handoff

**Question.** $P_1$ is finishing its CS, with $RN_1=(2,4,1)$, an empty token queue, and token $LN=(2,3,1)$ after updating its own completed request. A delayed `REQUEST(2,3)` also arrives. Determine the next token holder and LN after that site completes its pending request.

![The token holder sees request 4 from P2 and last-served request 3, so P2 is pending. After P2 exits, the token records 4.](assets/suzuki-kasami-token-handoff.png)

*Compare the holder’s request knowledge with the token’s completed-request numbers.*

**Solution.**

1. Compare each known request number with the corresponding completed number on the token; only component 2 exceeds LN by one.
2. $P_1$ adds $P_2$ to the empty queue because $4=3+1$. A delayed `REQUEST(2,3)` leaves the known request number at 4.
3. $P_1$ removes $P_2$ from the queue and sends it the token. $P_2$ enters and then sets $LN[2]=4$ when it exits.

**Result.** $P_2$ receives the token and its completion leaves **$LN=(2,4,1)$**. The delayed older request does not change the stored maximum.

### Correctness and cost

- If requester lacks token: $N-1$ request messages plus one token transfer, at most $N$.
- If it already holds token: zero messages.
- Synchronization delay: zero for immediate local entry, or $T$ for a handoff to a known successor. A new remote request to an idle holder needs a request hop as well as a token hop.

**Safety.** There is one token, and its holder keeps it throughout the critical section. **Progress.** The broadcast reaches every site in finite time. The holder either sends the idle token or places the pending requester in `Q` when it exits. If the token is moving, a subsequent holder handles the request. Once queued, there are at most $N-1$ other requests ahead of it. Each holder finishes in finite time, so the requester eventually enters.

## Comparison

```text
Request critical section
|
+-- All peers grant permission --> Lamport / Ricart-Agrawala
+-- Intersecting voting sets ---> Maekawa
+-- Possess the unique token ---> Suzuki-Kasami
```

*The three approaches differ in what a site must obtain before it enters.*

| Algorithm | Entry condition | Messages per CS | Handoff to a waiting successor |
|---|---|---:|---|
| Lamport | Queue head and later message from every peer | $3(N-1)$ | $T$ via release |
| Ricart–Agrawala | Reply from every peer | $2(N-1)$ | $T$ via deferred reply |
| Maekawa | Vote from every quorum member | About $3\sqrt N$ basic, up to about $5\sqrt N$ with deadlock handling | $2T$ for release and regrant in the basic protocol |
| Suzuki–Kasami | Hold the unique token | 0 locally or $N$ for a remote broadcast request | $T$ for a remote handoff, 0 for local reuse |

**Token response time under load.** An uncontended request enters immediately with an idle local token, or takes one request hop and one token hop if the token is idle remotely. Add the critical-section duration to get response time. Under heavy load, a request also waits for the queued predecessors' critical sections and token handoffs. A one-hop synchronization delay can coexist with a long wait in the queue.

### Worked comparison · 100 sites

**Question.** A platform has 100 sites, frequent simultaneous requests, variable delays and occasional communication failures. Compare Lamport, Ricart–Agrawala and Maekawa. Choose one, explain its heavy-load behavior and suggest an improvement.

**Solution.** Lamport needs 297 messages and replicates the request queue at all sites. Ricart–Agrawala needs 198 messages and explicit permission from all peers. Each has a one-hop handoff. Basic Maekawa uses about 30 messages with roughly ten voters per quorum and can take two hops for a shared voter to release and regrant. Under heavy load, shared voters queue requests and can become bottlenecks. Partial grants can also deadlock. The modified protocol uses `FAILED`, `INQUIRE` and `YIELD` to resolve circular waits.

**Result.** **Modified Maekawa** is a defensible choice when reducing traffic matters most. A missing voter or link can still block a quorum. Handling such failures requires safe membership changes that prevent conflicting grants across configurations.

## Course material

[Distributed Mutual Exclusion lecture](sources/Distributed-Mutual%20Exclusion.pdf)

- [Ricart and Agrawala's original algorithm and variants](https://courses.grainger.illinois.edu/cs425/fa2023/358527.ricart-agrawala.pdf)
- [Lamport's register hierarchy](https://lamport.azurewebsites.net/pubs/interprocess.pdf)
