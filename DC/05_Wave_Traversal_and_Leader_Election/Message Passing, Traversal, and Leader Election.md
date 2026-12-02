# 5. Message passing, traversal, and leader election

A process can only act on what it knows locally. First see how one message moves between two processes. Then see how a tree lets those messages reach everyone or gather a result, and how a ring can elect one leader.

## Message-passing executions

For $G=(V,E)$, let $n=|V|$ processes and $m=|E|$ links. A **configuration** contains each process’s local state and input buffer, plus messages in transit. Each process acts on its own state and buffer.

| Event | Effect |
|---|---|
| Delivery | Moves a message from the channel to the receiving buffer. |
| Computation | Reads local state and buffered messages, updates state, and may send messages. |

For `ELECTION(7)` from $P_1$ to $P_2$, the message goes from the channel to $P_2$’s buffer before $P_2$ processes it.

![Processes connected by communication channels](assets/process-channel-model.png)

Synchrony gives known bounds on computation and delivery. In fair asynchronous executions, correct processes keep taking steps and messages eventually arrive, with no known deadline.

## Rooted-tree communication primitives

A rooted spanning tree contains all $n$ processes, has $n-1$ edges, and gives every non-root process one parent.

### Broadcast and convergecast

In a **broadcast**, the root sends a value to its children and each non-root forwards it to its children. It uses $n-1$ messages and has causal depth equal to the tree height $h$.

![Broadcast over a rooted spanning tree](assets/broadcast-example.png)

In a **convergecast**, leaves send toward the root. An internal process waits for all children, combines their values, and sends one result to its parent. It also uses $n-1$ messages and has causal depth $h$.

![Convergecast over a rooted spanning tree](assets/convergecast-example.png)

Together, broadcast followed by convergecast is a tree wave with $2(n-1)$ messages and causal depth $2h$. Without a message-delay bound, its asynchronous wall-clock time is unbounded.

### Constructing a rooted tree

1. The root sends `EXPLORE` to every neighbour.
2. A process adopts the sender of its first `EXPLORE` as its parent, replies `PARENT`, and explores every other incident edge.
3. If a process already has a parent, it replies `ALREADY` to later explorations. Each requester classifies every explored neighbour from its reply. A leaf with no other neighbours can finish as soon as it acknowledges its parent.

Parent choices always point to earlier discoveries, so no cycle forms. Reliable delivery in a connected graph discovers every node. At most two explorations and two acknowledgements use an undirected edge, for $O(m)$ messages. A node’s own replies identify its neighbours’ roles. A separate convergecast can tell the root when the entire tree is ready.

With equal one-edge-per-round propagation, the first arrival follows a shortest-hop path and the result is a BFS tree. In an asynchronous execution, a longer path may arrive first, so the tree need not be BFS or DFS.

![Different spanning trees caused by asynchronous delivery order](assets/spanning-tree-executions.png)

## Leader-election specification

Leader election requires:

- **Validity:** the winner is an eligible member. Choosing the maximum eligible ID is an extra rule used by some algorithms, such as LCR.
- **Uniqueness/safety:** at most one winner is elected for an election epoch.
- **Agreement:** all correct processes output the same winner.
- **Termination/liveness:** every correct process eventually outputs a winner.

A deterministic algorithm cannot elect a leader in a perfectly symmetric anonymous ring: identical processes receive indistinguishable histories and make identical decisions. Unique IDs, randomness, a distinguished process, or sufficient topological asymmetry can break symmetry.

Useful ring terms:

- **oriented:** processes agree on clockwise/counter-clockwise; **non-oriented:** there is no shared direction;
- **anonymous:** processes have no unique IDs; **non-anonymous:** processes have unique IDs;
- **uniform:** the same code works for every ring size without using $n$; **non-uniform:** the algorithm may depend on $n$;
- **unidirectional/bidirectional:** messages use one/both ring directions.

Fault-free election is possible in an asynchronous network with reliable eventual delivery. In a crash-prone network with unbounded delays, a timeout alone cannot distinguish a crashed node from a slow one. This matters when an election must wait for a higher-ID process that may have failed. Protocols that recover using timeouts need additional assumptions, such as eventual bounds on delay or a failure detector.

## Ring election

### LCR on a unidirectional ring

Assumptions: reliable oriented unidirectional ring, unique comparable IDs, no crashes, and every process initially participates.

```text
send value of own id to the left

when receive an id j (from the right):
    if j > id then
        forward j to the left (this processor has lost)
    if j = id then
        elect self (this processor has won)
    if j < id then
        do nothing
```

**Correctness.** The maximum ID can never meet a larger ID, so every process forwards it and it returns to its owner. Every smaller ID meets a larger ID before completing the ring and is discarded. Hence exactly the maximum declares; the subsequent announcement gives agreement.

In increasing ID order along the sending direction, all smaller candidates stop after one hop and the maximum travels $n$ hops. That gives $2n-1$ election transmissions. The worst ordering costs $\Theta(n^2)$; notification adds $n$ messages in either case. Under this counting convention, the decreasing-ID arrangement gives

$$n+\sum_{i=0}^{n-1}(i+1)=n+\frac{n(n+1)}2$$

transmissions including the final notification. Causal distance to declaration is $O(n)$, but asynchronous elapsed time is not finitely bounded.

![Worst-case candidate traffic in LCR](assets/lcr-worst-case.png)

### Hirschberg-Sinclair on a bidirectional ring

Assumptions: reliable bidirectional ring, unique comparable IDs, no crashes, and initially unknown ring size.

In phase $k=0,1,2,\ldots$, an active candidate probes up to $2^k$ hops in both directions. Each node drops an **outgoing** probe carrying an ID smaller than its own. At the radius, the receiver turns the probe into a reply that intermediate nodes relay back to its origin. A candidate receiving both replies starts the next phase. If one of its own probes returns as an outgoing probe after circling the ring, it declares itself the maximum and announces the result.

![Exponentially expanding probes in Hirschberg-Sinclair](assets/hs-probes.png)

Survivors in phase $k$ are separated by distance at least $2^{k-1}$, so there are only $O(n/2^k)$ of them. Each generates $O(2^k)$ probe/reply traffic; therefore each phase costs $O(n)$ and the $O(\log n)$ phases cost

$$O(n\log n) \text{ messages}.$$

The matching $\Omega(n\log n)$ lower bound is for the relevant comparison-based election model on asynchronous rings of unknown size. It is not an unconditional bound for every stronger model; synchrony and non-comparison operations can change what is achievable.

## Failure-triggered election

### Failure-triggered ring protocol

The failure-triggered ring protocol starts after a coordinator is suspected. The counts below assume the live processes already form an intact oriented ring, membership stays stable during the run, and a single process initiates. Compare candidates using a total order, such as attribute followed by unique ID to break a tie.

1. The initiator marks itself as participating and sends `ELECTION` with its own candidate.
2. A receiver forwards a higher candidate. If it sees a lower candidate and has not yet participated, it replaces that candidate with its own and marks itself as participating. If already participating, it drops a lower candidate.
3. A process whose exact candidate returns becomes leader. It circulates `ELECTED`; each member records the result and forwards it until it returns to the leader. Reset participation for the completed run.

Count the election and announcement together:

- eventual leader starts: $2n$ messages (one election circulation and one announcement);
- worst initiator position: $3n-1$ messages.

With concurrent initiators, this version carries the initiator’s ID separately from the current candidate’s ID. Processes suppress lower-initiator runs. The winning run still elects the highest eligible candidate. For fairness, distinguish participation from choice: each live process lies on the same ring and its candidate is compared with the incoming one. The choice follows the same priority rule regardless of who notices the failure first. Lower-ranked processes can lose every election.

If the highest-ID process fails mid-election, no algorithm can infer that from silence alone in pure asynchrony. With eventual synchrony, another process times out, starts a new epoch/run, and the highest remaining live ID eventually wins. Missing a real failure mainly blocks liveness; false suspicion can cause repeated elections and, without epochs or quorum protection, competing coordinators. A network partition is not automatically handled safely by this ring protocol.

### Bully algorithm

Assumptions: known membership, totally ordered IDs, crash-stop failures, and eventually accurate timeouts.

1. A suspecting process sends `ELECTION` to every known higher-ID member.
2. A higher process replies `OK` and starts/continues its own election.
3. A process receiving no higher reply declares and sends `COORDINATOR` to lower IDs.
4. A process that received `OK` but no coordinator announcement eventually times out and retries.

The highest live ID eventually wins after failures and timing stabilize. When the lowest ID starts and every higher process successively competes, the number of `ELECTION` sends alone is

$$ (n-1)+(n-2)+\cdots+1=\frac{n(n-1)}2,$$

so total traffic is $O(n^2)$. If the next-highest process detects the old leader’s failure and already knows it is the highest live one, it can announce itself directly. The lecture counts one transmission time in that best case. When the lowest ID initiates and no further processes fail, the lecture’s worst-case timeline is five transmission times, including the wait for the failed leader’s reply. Repeated failures or unbounded delays can prevent that timing guarantee.

## Distributed minimum spanning tree

Assumptions: a connected undirected weighted graph, reliable communication, and distinct edge weights or deterministic tie-breaking. A minimum spanning tree (MST) connects all nodes with minimum total edge weight.

The algorithm uses a **GHS-style** fragment construction:

1. every node starts as a one-node level-0 fragment;
2. a fragment leader broadcasts a search;
3. nodes test incident edges and reject internal edges;
4. candidates convergecast so the leader obtains the fragment's minimum-weight outgoing edge (MWOE);
5. fragments merge across the MWOE and broadcast the new fragment identity;
6. repeat until the connected graph has one fragment.

![A fragment identifies its outgoing edges](assets/mwoe-outgoing-edges.png)

The cut property makes the choice safe: an MWOE crossing a fragment's cut belongs to some MST. Equal-level fragments merge into a fragment one level higher; a lower-level fragment can be absorbed by a higher-level fragment. A level-$L$ fragment contains at least $2^L$ nodes, so there are $O(\log n)$ levels.

![Two fragments merge through an MWOE](assets/mwoe-merge.png)

In this version, the endpoint with the larger UID leads the merged fragment. The construction has the following bounds.

- time: $O(n\log n)$;
- communication: $O((n+m)\log n)$.

The deck also gives $O(m+n\log n)$ in its earlier analysis, counting edge checks separately from tree communication across the levels. The direct per-level bound above counts them at each level.

After the tree exists, a unique tree leader can be chosen with max-ID convergecast plus broadcast in $2(n-1)$ messages. This final election is separate from constructing the MST.

An MST also gives a **minimum-bottleneck path** between any two vertices: its largest path-edge weight is as small as possible among all paths between those vertices. To see why, remove a largest edge on the tree path, splitting the tree into two parts. Every alternative path must cross this cut; a strictly lighter crossing edge would replace the removed edge and make a cheaper spanning tree, contradicting minimality. This does not imply the MST path has minimum total distance.

### Choosing safe edges in a small network

**Question.** A weighted triangle has $w(AB)=1$, $w(BC)=2$, $w(AC)=4$. Initially each node is a separate fragment. Identify minimum outgoing edges, construct an MST and distinguish its objective from shortest-path routing.

**Solution.** A chooses AB, B chooses AB and C chooses BC. The mutually selected AB can merge first. The resulting fragment AB has outgoing edges BC and AC, of which BC is lighter. Adding BC connects all three nodes without a cycle.

**Result.** The MST is **$\{AB,BC\}$**, with total weight **3**. It minimizes total selected-edge weight. In a general graph its routes need not minimize summed path distance, even though they satisfy the bottleneck property above.

## Consensus and system examples

Leader election picks a process. **Consensus** lets processes agree on a proposed value. One way to use consensus for election is for each contender to propose its ID and use the agreed ID as the winner.

### Paxos

A **proposer** offers a numbered proposal. **Acceptors** make promises and accept proposals. **Learners** find out which value was chosen. A proposal needs acceptances from a **quorum**, usually a majority.

**Question.** The lecture has three nodes A, B and C. A sends Prepare(1) to B and C. Both promise to honor proposal 1 and neither has an earlier acceptance. A proposes value X and both accept. Has X been chosen?

**Solution.** The prepare replies let A proceed with proposal 1. After A sends X, B and C both accept it. Two acceptances out of three form a majority.

**Result.** **X is chosen.** The learners can be told the agreed value.

![Three-node Paxos example](assets/paxos-example.png)

### Chubby and ZooKeeper

**Chubby** uses a group of replicas for a lock service. A candidate for master asks replicas for votes. Each votes for at most one leader in the election. A candidate with a majority becomes the new master and informs the others.

**ZooKeeper** maintains shared configuration and uses Zab to coordinate its servers. The lecture’s election illustration assigns increasing sequence IDs and selects the highest. If everyone watches the leader, its crash can wake all contenders. The illustrated alternative has each process monitor its next higher ID so that the successor’s failure triggers a smaller response. This is the model used by the deck’s example.

## Election comparison

| Algorithm | Topology/model | Initiators | Failure support | Election messages |
|---|---|---|---|---:|
| LCR | async unidirectional ring | all | none | $\Theta(n^2)$ worst case |
| Hirschberg-Sinclair | async bidirectional ring | all | none | $O(n\log n)$ |
| Failure-triggered ring | oriented ring + eventual detection | one or more | coordinator crash, after stabilization | $2n$ to $3n-1$ |
| Bully | known complete membership + usable timeouts | one or more | crash-stop, after stabilization | $O(n^2)$ worst case |

## Course material

- [Message-passing algorithms](sources/06_Message-Passing-Algorithms.pdf)
- [Classical leader election](sources/04_Classical-Leader-Election-Algorithms.pdf)
- [Distributed leader election and consensus](sources/05_Distributed-Leader-Election-Protocols.pdf)
- [Distributed spanning trees](sources/07_Distributed-Spanning-Tree.pdf)
