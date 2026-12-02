# 7. Distributed deadlock detection

A **deadlock** occurs when a group of processes remains blocked because each needs an action that the group cannot produce. If $P_1$ holds a lock needed by $P_2$ and $P_2$ holds a lock needed by $P_1$, neither can proceed and release its lock. The detector must infer such dependencies across sites while grants, releases, and detection messages are in flight. A correct detector needs **safety** (a reported deadlock is real) and **progress** (a persistent deadlock is eventually reported under the delivery assumptions).

## Resource assumptions and deadlock handling

In the resource model used here, resources are reusable, exclusively held, and normally have one instance each. A process is **active** when it can execute and **blocked** when it must wait for a grant. Processes communicate by messages rather than shared memory; a site's local view does not instantly reveal remote waits or releases. Individual detection algorithms need their own delivery and failure assumptions, even if the surrounding system can suffer loss or crashes.

Three approaches address different stages of the problem:

| Approach | How it works | Main limitation |
|---|---|---|
| Prevention | Break a necessary condition, for example by acquiring resources in one global order or requesting all needed resources together. | Can restrict concurrency or leave resources unused. |
| Avoidance | Grant a request only if some completion order remains possible, using maximum future resource claims. | Needs claims and sufficiently current allocation information. |
| Detection and recovery | Allow waits, detect a closed dependency, then roll back a victim. | Detection messages and lost work during rollback. |

Detection itself requires both maintaining dependency information and searching it. Resolving a detected deadlock is a separate operation.

## Wait-for graphs and request models

![An OR-wait cycle can have an escape](assets/or-cycle-escape.svg)

*Arrows point from each waiter to a process it depends on. P3 gives P1 an escape under OR waits.*

A **wait-for graph** (WFG) has one vertex per process. An edge $P_i\to P_j$ means that $P_i$ is waiting for a resource or action controlled by $P_j$. The request model determines when those outgoing edges keep a process blocked.

| Model           | When a process can resume                                           | What to look for                                                            |
| --------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Single resource | Its one outstanding request is satisfied.                           | A directed cycle.                                                           |
| AND             | Every required request is satisfied.                                | A directed cycle under the standard exclusive-resource model.               |
| OR              | Any one of its alternative requests is satisfied.                   | A closed strongly connected set of blocked processes, called a knot.        |
| AND–OR          | A Boolean combination such as $R_a\land(R_b\lor R_c)$ becomes true. | Evaluate the actual expression while reducing satisfiable waits.            |
| P-out-of-Q      | At least $P$ of its $Q$ outstanding requests are satisfied.         | Nodes that remain blocked after recursively reducing all satisfiable waits. |
| Unrestricted    | An application-specific unblocking condition becomes true.          | Use the condition itself; no single cycle test covers every case.           |

In the OR model, a cycle can have an escape. If $P_1$ waits for either $P_2$ or active $P_3$, and $P_2$ waits for $P_1$, then $P_3$ can release $P_1$. With the alternative edge removed, $\{P_1,P_2\}$ is a knot. Processes outside a knot can also remain blocked if all their alternatives ultimately depend on deadlocked processes.

A P-out-of-Q request is AND when $P=Q$ and OR when $P=1$. A single threshold over the original resources does not express every AND–OR formula: requiring $R_a$ and either $R_b$ or $R_c$ differs from simply requiring any two of the three. General reductions must preserve such groupings. The unrestricted model assumes a stable deadlock predicate: without an external intervention, the deadlock cannot disappear just because the computation continues.

### Reading a distributed wait-for graph #class

![Wait dependencies within and between four sites](assets/wait-for-graph-lecture.png)

*Arrows point from the waiting process to the process it needs; site boundaries show which dependencies require network coordination.*

**Question.** In the graph above, treat $P_{33}$ as active. Determine whether the cycle $P_{11}\to P_{21}\to P_{24}\to P_{54}\to P_{11}$ traps $P_{11}$ under AND waits and under OR waits.

**Solution.** Under AND waits, every edge on the cycle is required, so the extra dependency $P_{11}\to P_{32}$ cannot free the cycle. Under OR waits, active $P_{33}$ can satisfy $P_{32}$, which can then satisfy $P_{11}$. That releases $P_{54}$, then $P_{24}$, then $P_{21}$. The edge $P_{44}\to P_{24}$ is a further dependent, not an escape route from the cycle.

**Result.** The cycle is deadlocked under AND waits. Under OR waits it has an escape through $P_{32}\to P_{33}$ and is not a knot.

## Knapp's classification

| Detection method | What travels across the network | How it establishes deadlock |
|---|---|---|
| Path pushing | Wait paths or parts of a WFG | A site joins paths and applies a graph test. |
| Edge chasing | Short probes | Probe propagation establishes a dependency path or cycle. |
| Diffusing computation | Queries and replies | An outward search and return messages account for all alternatives. |
| Global-state detection | Local and channel snapshot records | A collector applies the graph test to a consistent view. |

In the lecture’s **diffusing computation**, a blocked process forwards its first query for a detection run along its outgoing wait edges. It waits for the replies to those queries before answering the first one. It answers repeat queries for the same run immediately. The initiator waits for replies to every query it sent. This accounts for branches in the dependency search instead of deciding from the first cycle it finds. A consistent snapshot gives a different way to test deadlock because a deadlock is stable while no process intervenes to break it.

## Mitchell–Merritt for single-resource waits

Each blocked process has at most one outgoing WFG edge. It carries a unique nondecreasing **private label** and a **public label** that other processes can read. Initialize both labels to the same unique value.

1. **Block.** When a process starts waiting, give it a fresh private and public label greater than its previous labels and the holder's public label.
2. **Transmit.** A waiter reads its holder's public label. If larger than its own public label, it copies it. Values therefore travel in the direction opposite the WFG edges.
3. **Detect.** A waiter detects when it sees its own private label at the process it waits for and its own public label still equals that private label.
4. **Activate.** Remove the wait edge when the resource becomes available or the process abandons the wait. A change of holder creates a new wait and uses the block rule again.

On a cycle, the largest label travels backwards from one waiter to the next. Its owner recognizes the label when it comes back, so only that process reports the cycle. The detector can then abort itself to break the deadlock.

### Worked public/private-label trace #class

**Question.** Initially $P_1,P_3,P_5$ have public and private labels $(1,1),(3,3),(5,5)$ respectively. A label is an ordered pair `(counter, origin ID)`, compared lexicographically to break ties. The waits are created in order $P_1\to P_3$, $P_5\to P_1$, and $P_3\to P_5$. Apply Block and Transmit and identify the detector.

**Solution.** Block chooses a counter greater than the process's old counter and the holder's public counter. Transmit copies the entire public pair; it leaves the private pair unchanged.

![Wait cycle after the three Block steps](assets/mitchell-merritt-block-cycle.png)

*Follow the Block arrows from waiter to holder. Each circle shows the public label on top and the private label below. P4 is outside the cycle.*

| Event | Process | Public label afterward | Private label afterward |
|---|---|---|---|
| Block on $P_3$ | $P_1$ | $(4,1)$ | $(4,1)$ |
| Block on $P_1$ | $P_5$ | $(6,5)$ | $(6,5)$ |
| Block on $P_5$ | $P_3$ | $(7,3)$ | $(7,3)$ |
| Read $P_3$'s public label | $P_1$ | $(7,3)$ | $(4,1)$ |
| Read $P_1$'s public label | $P_5$ | $(7,3)$ | $(6,5)$ |
| Read $P_5$'s public label | $P_3$ | $(7,3)$ | $(7,3)$ |

![The public label (7,3) moves from P3 to P1 to P5 and back to P3](assets/mitchell-merritt-label-return.png)

*The Transmit arrows show the label moving opposite the waits. Only the public labels at P1 and P5 change.*

**Result.** $P_3$ detects the cycle because its own private label returns. Equal public labels at the other nodes are not sufficient: neither equals that node's private label. The wait cycle is $P_1\to P_3\to P_5\to P_1$; label information travels in the reverse direction.

## Chandy–Misra–Haas for the AND model

**Chandy–Misra–Haas** follows wait edges in the AND model. It uses a short probe `(i, j, k)`, where $i$ starts detection, $j$ sends this probe, and $k$ receives it. The first field stays the same as the probe travels. Within one site, the controller can follow a chain of local waits directly. Across sites, it sends a probe.

1. A blocked initiator checks for a cycle within its own site. If it is already locally dependent on itself, it reports deadlock. Otherwise, send probes for outgoing intersite waits reachable along local dependencies.
2. On receiving a probe, check that the receiving process is still blocked, has not already recorded this initiator’s dependency, and has not already sent positive replies for all of the probe sender’s outstanding requests. These tests avoid following work that can already proceed and sending the same search repeatedly.
3. Record the dependency. If the probe reaches the initiator, it has returned along a chain of required waits. Otherwise follow local waits and forward probes on the next intersite edges.

A probe carries three identifiers. For one detection run, the algorithm sends at most one probe along each relevant intersite wait edge. The lecture gives a bound of $m(n-1)/2$ messages for its analysis of a deadlock involving $m$ processes over $n$ sites, with $O(n)$ detection delay in that analysis.

### Branched probe trace #class

**Question.** Assume the processes on the cycle stay blocked under AND waits. The dependencies are $P_1\to P_2$, $P_2\to P_3$, $P_2\to P_4$, $P_4\to P_5$, $P_5\to P_6$, $P_6\to P_7$, and $P_7\to P_1$. Processes $P_1,P_2$ are at site 1, $P_3,P_4,P_5$ at site 2, and $P_6,P_7$ at site 3. Start detection at $P_1$ and trace the probes.

**Solution.** A process-level trace labels every traversed edge:

```text
1 -> 2: (1,1,2)
2 -> 3: (1,2,3)    2 -> 4: (1,2,4)
4 -> 5: (1,4,5)
5 -> 6: (1,5,6)
6 -> 7: (1,6,7)
7 -> 1: (1,7,1)
```

The branch to $P_3$ does not return to the initiator. The other branch closes a required-wait cycle. With site controllers, traverse within-site paths locally: only `(1,2,3)`, `(1,2,4)`, `(1,5,6)`, and `(1,7,1)` need network messages.

**Result.** $P_1$ detects the cycle $P_1\to P_2\to P_4\to P_5\to P_6\to P_7\to P_1$. There are seven process-level probe steps but four intersite probe messages. Message counts must specify which representation is being counted.

![Lecture graph of the branched probe trace](assets/cmh-branched-trace-lecture.png)

*Follow the branch that returns to P1. The branch toward P3 does not return.*

## Detection and resolution

A detector needs **progress**, meaning it eventually reports a deadlock that persists, and **safety**, meaning it does not report a phantom deadlock. A phantom can result if one site sees an old wait and a new wait at the same time even though the two never coexisted. Each site knows only its local state, so this matters when combining information from across the network.

After confirming a deadlock, roll back one or more of the blocked processes and release their resources. This breaks dependencies so other processes can resume.

## Course material

[Distributed Deadlock lecture PDF](sources/01_Distributed_Deadlock.pdf) · [Original PowerPoint](sources/01_Distributed_Deadlock.pptx)
