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

**Question.** S1 is the root, with children S2 and S3. S2 has children S4 and S5, and S3 has S6. The measurements at S1 through S6 are 10, 20, 15, 30, 25, and 40. Find the aggregate and the number of synchronous rounds.

**Solution.** Round 1 sends S4 and S5 to S2, and S6 to S3. Round 2 sends the subtree totals $20+30+25=75$ and $15+40=55$ to S1.

**Result.** S1 computes $10+75+55=\mathbf{140}$ in **2 rounds**, using five messages.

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

![Animated LCR worst case. Candidate IDs travel clockwise until they reach ID 4. ID 4 returns to itself and announces the result.](assets/lcr-worst-case.gif)

*Purple packets carry candidate IDs. Green marks the leader announcement. The counter reaches 15 election hops and 20 total hops.* [Static ring diagram](assets/lcr-worst-case.png)

#### Worked example · Counting each candidate's hops

**Question.** All nodes start LCR on the clockwise ring $3\to7\to2\to8\to1\to6\to4\to5\to3$. Find the winner and count each ID's transmissions. The final 3 marks the return to the start.

**Solution.** Count the hop that delivers each ID to the first larger ID. The maximum returns to itself.

| ID | Path after leaving its source | Hops |
|---:|---|---:|
| 3 | 7 | 1 |
| 7 | 2 → 8 | 2 |
| 2 | 8 | 1 |
| 8 | 1 → 6 → 4 → 5 → 3 → 7 → 2 → 8 | 8 |
| 1 | 6 | 1 |
| 6 | 4 → 5 → 3 → 7 | 4 |
| 4 | 5 | 1 |
| 5 | 3 → 7 | 2 |

**Result.** **8 wins** after **20 election messages**. A separate winner announcement takes eight more.

### Hirschberg-Sinclair on a bidirectional ring

**Assumptions.** Reliable two-way ring, unique comparable IDs, no crashes, and initially unknown ring size.

#### Protocol

1. **Probe both ways.** Every process starts as a candidate. In phase $k$, each candidate sends its ID in both directions with radius $2^k$ hops, starting at 1.
2. **Handle outgoing probes.** Drop a lower ID. Forward a higher ID while hops remain, or turn it into a **reply** at the limit. Replies follow the reverse path without ID checks. Inactive processes still handle probes and replies.
3. **Advance or win.** Two replies let a candidate double its radius. If its own **outgoing probe** returns, it has completed a full lap. The candidate becomes leader and announces its ID.

#### Worked example · Eight-node ring

**Question.** The clockwise IDs are $8,2,5,1,7,3,6,4$. Which candidates advance at each radius, and when is a leader declared?

**Solution.** At 1 hop, **8, 7, 6, and 5** beat both neighbors. At 2 hops, larger IDs block **5 and 6**. At 4 hops, **8** blocks **7** and gets both replies.

![Animated Hirschberg-Sinclair election. Candidates probe in both directions at radii 1, 2, 4, and 8. ID 8 wins when its own outgoing probe circles back.](assets/hs-probes.gif)

*Purple packets are outgoing probes. Green packets are replies.* [Static probe-and-reply diagram](assets/hs-probes.png)

**Result.** ID **8** becomes leader in the **8-hop phase** when its own outgoing probe returns.

**Message cost.** On a ring of $n$ processes, phase-$k$ candidates are more than the previous radius $2^{k-1}$ apart, since a closer higher ID would have blocked the lower one. Thus $O(n/2^k)$ candidates send $O(2^k)$ messages each, for $O(n)$ per phase. The first phase also costs $O(n)$. Doubling the radius gives $O(\log n)$ phases and **$O(n\log n)$ messages** total. The matching lower bound applies to comparison-based election on asynchronous rings of unknown size.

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

so total traffic is $O(n^2)$. If the next-highest process detects the old leader’s failure and already knows it is the highest live one, it can announce itself directly. The announcement takes one transmission time. When the lowest ID initiates and no further processes fail, the worst-case timeline under the stated timing model is five transmission times, including the wait for the failed leader’s reply. Repeated failures or unbounded delays can prevent that timing guarantee.

### Synchronous election in a complete graph

In a fault-free complete graph, each process sends its ID to all other processes in round 1. By the end of that round, every process has the full ID set and elects the maximum locally. For five nodes this is **one round and 20 point-to-point messages**. A separate declaration round adds four messages if the problem requires the winner to send one. This model has a common round boundary and the membership needed to know when the round is complete.

## Distributed maximal independent set

A **maximal independent set (MIS)** selects nonadjacent nodes so that every unselected node has a selected neighbor. Selected nodes can act together without interfering, and every remaining node is already covered.

**Luby's randomized selection.** In each synchronous iteration, undecided nodes exchange fresh random priorities, breaking ties by node ID. A node with the smallest priority among its undecided neighbors joins the MIS, tells its neighbors, and removes itself and those neighbors from future contention. Isolated nodes join directly. Adjacent nodes cannot both win a comparison. Every excluded node has a winner beside it. The random-priority algorithm finishes in expected $O(\log n)$ iterations.

| Graph | How the selection plays out |
|---|---|
| Star | If the center wins, it alone forms the MIS. If a leaf wins before the center, the center drops out and all remaining leaves can join. |
| Ring | Each candidate compares with its two undecided neighbors. For a six-node ring, $\{1,3,5\}$ is one possible result. A selected node excludes both adjacent nodes. |
| Complete | The minimum-priority node wins the first iteration and excludes every other node. |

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

Counting edge checks separately from tree communication across the levels gives $O(m+n\log n)$. The per-level bound above counts edge checks at each level.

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

**Question.** Three nodes, A, B and C, take part in Paxos. A sends Prepare(1) to B and C. Both promise to honor proposal 1 and neither has an earlier acceptance. A proposes value X and both accept. Has X been chosen?

**Solution.** The prepare replies let A proceed with proposal 1. After A sends X, B and C both accept it. Two acceptances out of three form a majority.

**Result.** **X is chosen.** The learners can be told the agreed value.

![Three-node Paxos example](assets/paxos-example.png)

### Chubby and ZooKeeper

**Chubby** uses a group of replicas for a lock service. A candidate for master asks replicas for votes. Each votes for at most one leader in the election. A candidate with a majority becomes the new master and informs the others.

**ZooKeeper client election.** Each contender creates an ephemeral sequential entry. The lowest sequence number leads, and every other contender watches the entry immediately before its own. When the leader's session expires, ZooKeeper removes its entry. The next contender rechecks the list and becomes leader if it is now first. Watching one predecessor avoids waking every contender at once. A highest-ID convention uses the reverse comparison and watches the next higher entry. This client recipe runs on top of ZooKeeper's server coordination.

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
- [Luby's maximal independent set algorithm](https://courses.csail.mit.edu/6.852/08/papers/Luby.pdf)
- [ZooKeeper leader-election recipe](https://zookeeper.apache.org/doc/current/recipes.html#sc_leaderElection)
