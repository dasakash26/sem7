# DC question style and practice

This guide draws on the available 2022 CT2/re-test, undated CT1, 2024 CT1/CT2, and supplied 2026 CT1 question crops, re-test and CT2. It describes recurring question forms rather than predicting a future paper. Use the [syllabus map](SYLLABUS_MAP.md) to keep preparation across all nine chapters.

## What the papers ask you to do

| Question form | Evidence in the available CTs | What a complete answer needs |
|---|---|---|
| Define and distinguish | 2024 CT1: ring terminology, consistent cut, version vectors | A precise definition, the distinguishing condition and a short example where useful |
| Decide whether a claim is true | 2024 CT1: concurrency implications and Maekawa ordering | A proof or explicit valid counterexample; identify the relevant model |
| Trace state/messages | 2026 CT1: scalar clocks, sensor convergecast and LCR; 2024 CT2: CMH | Initial state, update rule, meaningful intermediate states and the requested result |
| Explain why a rule is necessary | Undated CT1: omitted BSS condition; 2024/2026 snapshots | A concrete execution that fails without the rule, followed by how the rule prevents it |
| Modify an algorithm under changed assumptions | Undated CT1: bounded-delay Ricart–Agrawala | The changed protocol, why the new assumptions justify it, and revised cost/limitations |
| Analyse a release, delay or failure | 2024 CT2: release before probe; 2026 CT2: delayed RELEASE | What each site knows at that point; separate safety from eventual progress |
| Compare and choose in a scenario | 2026 CT2: 100-site system; 2026 CT1: synchronization choice | Costs under one counting model, a justified choice, contention behaviour and a concrete limitation/improvement |
| State assumptions, explain algorithm and show termination | 2022 CT2: threshold deadlock detector | Process state, message rules, a preserved invariant/progress argument and complexity |

The papers often split 10 marks into 2–4 mark parts, while some older questions allocate 15 marks to assumptions, algorithm and termination. Use the actual parts to control detail. A definition should be direct; a trace must show calculations; a proof must explain the invariant or contradiction. Adding unrelated history does not replace any of these.

## How to present a solution

1. **State the model.** Name the relevant timing, topology, delivery, failure and initial-state assumptions. State whether you count end-to-end messages, link transmissions or rounds.
2. **Explain the mechanism.** Describe what a process stores and which event changes it. Introduce an equation before substituting numbers.
3. **Work the requested execution.** Use a state table, numbered message sequence or labelled diagram. Keep the entire question and givens above the solution.
4. **Justify the conclusion.** Explain why entry, delivery, detection or commit is allowed. Address both safety and progress when asked.
5. **State the result.** Give the count, order, final state or decision with its assumptions. If the question leaves a protocol variant unspecified, state the variant used.

Use a calm technical tone: “the release is delayed, so the earlier request remains queued” is a causal explanation. “The algorithm is best” needs a workload and failure model. Correct overbroad wording in a question with a qualification: avoidance is costly and uncommon in many distributed settings; it is not logically impossible. A timeout is useful only under the protocol's stated assumptions.

## Practice across the syllabus

The questions below are newly written practice. They are not claimed to be teacher-worked examples or predictions. Work the question before consulting its chapter; the “answer check” identifies the reasoning that must appear.

### 1. Fundamental Concepts

**Models and failure evidence.** A server has not replied for 50 ms. Compare what this means with a known 20 ms healthy-response bound and with fully asynchronous delivery. Can a retry duplicate a withdrawal?

**Answer check:** A violated bound rules out normal healthy execution under that model; asynchronous silence remains ambiguous. Retries need durable request-ID/result association with the update.

**Transparency and trade-offs.** A file moves servers and gains replicas while its pathname stays unchanged. Identify the transparencies involved and explain why the name alone does not guarantee consistent reads.

**Answer check:** Location/migration/replication transparency hide different changes; a replica protocol still defines write ordering and visibility.

**Correctness and complexity.** Prove that rooted-tree broadcast reaches every process exactly once. Derive messages and synchronous depth, then remove reliability.

**Answer check:** Induct on depth, use the unique parent, count n−1 edges; a lost message can prevent an entire subtree from receiving.

Study location: [Chapter 1](../01_Fundamental_Concepts/Fundamental%20Concepts.md).

### 2. Clocks and Event Ordering

**Scalar and vector reasoning.** Redo the ten-event P/Q trace, then remove the message g→d and treat g and d as local events. Recompute affected timestamps. Can scalar inequality alone identify every causal pair?

**Answer check:** Recompute from dependency order rather than subtracting a fixed value. Vector comparison gives exact causality in the event model; scalar comparison does not.

**Delivery and missing metadata.** In the BSS buffering example, omit the cross-sender dependency test. Identify the first wrongly deliverable message. For SES, explain why a recipient need not wait for a predecessor addressed to somebody else.

**Answer check:** M3 can be delivered before M1 if only sender sequence is tested. SES tracks predecessors relevant to the destination.

**Synchronization and versions.** Solve Cristian with asymmetric delays; explain how the error arises. Contrast Berkeley internal agreement with UTC accuracy, then compare concurrent object versions (3,3) and (2,4).

**Answer check:** RTT alone does not reveal the two one-way delays; internal synchronization need not track UTC. Version vectors detect a conflict and need convergent reconciliation.

**Differential and matrix time.** Explain when a vector component may be omitted on a repeated send and what matrix column minima reveal.

**Answer check:** Use last-send/last-update metadata under the FIFO assumption; matrix time represents knowledge of other processes’ knowledge.

Study location: [Chapter 2](../02_Clocks_and_Event_Ordering/Clocks%20and%20Event%20Ordering.md).

### 3. Global State and Snapshots

**Membership of a snapshot.** For all four combinations of included/excluded send and receive, decide whether a message belongs to a channel or makes the cut inconsistent.

**Answer check:** Included send/excluded receive is in transit; excluded send/included receive is inconsistent; no message is counted twice.

**Marker rules and variations.** Trace the three-process FIFO example, then allow a marker to overtake an earlier message. Explain why the same recording rule fails and how Lai–Yang obtains channel state.

**Answer check:** FIFO supplies the boundary; non-FIFO recording needs colours and matching send/receive records. Do not merely assume a marker closes the correct interval.

**Monitoring and reconstruction.** Distinguish a cut from its frontier. Test frontier vectors [1,0] and [2,1] against cut counts (1,1); repair the cut. Explain overlapping run IDs and causal-token recording.

**Answer check:** The second vector requires a missing event at process 1. Extend the first prefix or shorten the dependent second prefix and recheck. Snapshot IDs separate runs; causal delivery separates post-token sends.

Study location: [Chapter 3](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md).

### 4. Termination Detection

**False termination.** Give an execution in which every sampled process is passive but work is in transit. Explain what a consistent snapshot must record.

**Answer check:** Use the passive-only tour counterexample and the conjunction of passivity and empty application channels.

**Acknowledgements and ring accounting.** Trace root→worker→worker work with a late final acknowledgement. Contrast Dijkstra–Scholten retained obligations with Safra’s balances and colours.

**Answer check:** The root cannot finish while its outstanding count is positive; Safra must account for work crossing its tour, not just sum unrelated passive observations.

Study location: [Chapter 4](../04_Termination_Detection/Termination%20Detection.md).

### 5. Message Passing, Traversal, and Leader Election

**Waves, trees and traversal.** Trace Echo on the triangle and compare it with Tarry. Remove completion replies from the tree-construction protocol: what can a node still know?

**Answer check:** Echo uses 2m messages; Tarry serializes traversal with one token. Local parent discovery is not global completion knowledge.

**Ring and general election.** Explain anonymous-ring impossibility. Redo the eight-ID LCR count after changing the ID order; compare HS probes and the single-initiator list/replacement variants.

**Answer check:** Symmetry prevents deterministic choice; count hops until a larger ID or return. Keep declaration separate from announcement and state each variant.

**Arbitrary networks and KKM.** Compare known-diameter flooding, a rooted-tree maximum and KKM with several starters. Why does a phase-promotion argument give logarithmically many KKM phases?

**Answer check:** Flooding costs 2mD; tree aggregation plus announcement costs 2(n−1). KKM promotions consume two same-phase competitors; its full bound needs the stated traversal-progress assumption.

**MST and MIS.** Choose MWOEs in the weighted triangle, then explain why an MST differs from shortest paths and why a maximal independent set need not be maximum.

**Answer check:** Use the cut property and fragment levels for GHS; an MIS contains no adjacent vertices and cannot be extended. Luby’s trace needs the random priorities.

Study location: [Chapter 5](../05_Wave_Traversal_and_Leader_Election/Message%20Passing,%20Traversal,%20and%20Leader%20Election.md).

### 6. Distributed Mutual Exclusion

**Priority and delayed messages.** Trace simultaneous Lamport requests (5,1), (5,2), (4,3). Delay one RELEASE and compare with a missing Ricart–Agrawala reply.

**Answer check:** Timestamp then ID fixes the order; blocked entry preserves safety, while eventual delivery controls progress.

**Assumptions and communication reduction.** Modify Ricart–Agrawala using the known delay bound, then contrast that optimization with retained Roucairol–Carvalho permissions.

**Answer check:** Silence needs the full request/reply deadline; retained permissions require invalidation on handback. Give costs for contention as well as the favourable case.

**Quorums under contention and failure.** Construct intersecting Maekawa sets, trace partial-grant deadlock and one resolution. Build Agrawal–El Abbadi quorums with and without the root.

**Answer check:** Intersection proves exclusion but not deadlock freedom. FAILED/INQUIRE/YIELD handles conflicts; tree-quorum failure recursively requires both subtrees.

**Token state and algorithm choice.** Trace Suzuki–Kasami RN/LN/Q and Raymond holder/queue/asked state. Compare them with permission/quorum methods for a high-load network.

**Answer check:** Distinguish global request sequence knowledge from tree routing. Report per-CS messages, handoff, queue wait and token/voter failure assumptions.

Study location: [Chapter 6](../06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md).

### 7. Distributed Deadlock Detection

**Graph conditions and classification.** Use the same cycle with AND and OR waits; add an active escape. Classify path pushing, edge chasing, diffusion and global-state methods.

**Answer check:** A required-wait cycle differs from an OR knot. Explain the dependency information carried by each class.

**Labels and probes.** Trace Mitchell–Merritt labels, then the three-node AND probes. Release a resource before initiation and explain the stale-probe checks.

**Answer check:** Only the owner of a returning private label detects in that trace; CMH checks the blocked interval and positive replies, not just the shape of an old cycle.

**OR and threshold termination.** Run the OR query/reply example with all blocked and with one active alternative. For Kshemkalyani–Singhal, change one threshold from 1-of-2 to 2-of-2.

**Answer check:** Account for every OR branch; threshold reduction depends on grants needed. Explain FLOOD/ECHO/SHORT and conservation of weight.

**Resolution races.** Two detectors find the same cycle; one aborts a victim first. Explain how the second can make a false report and how to avoid a needless second abort.

**Answer check:** Use current blocked-interval IDs and validation/coordination. Compare probe payload with WFG/path transmission without claiming a universal message-count advantage.

Study location: [Chapter 7](../07_Distributed_Deadlock_Detection/Distributed%20Deadlock%20Detection.md).

### 8. Distributed File Systems

**NFS architecture and RPCs.** Resolve an uncached multi-component pathname through NFSv3 handles. Compare ordinary LOOKUP RPCs with an NFSv4 compound that fails partway.

**Answer check:** Show the handle at each lookup; a compound reduces round trips but does not roll back successful earlier operations.

**Visibility, caching and recovery.** Two clients cache a file; one writes and closes it. Compare UNIX/session semantics, close-to-open validation, callbacks and delegation recall. What survives an acknowledged unstable write after reboot?

**Answer check:** State when the other reader refreshes. Unstable data must remain at the client until durable commit; changed verifiers trigger retransmission.

**GFS design and failure.** Trace a read and write through master, primary and secondaries; then lose the append acknowledgement. Explain chunks, metadata recovery, leases, replication and checksums.

**Answer check:** Separate metadata/control from bulk data, and per-chunk mutation order from metadata logging. Append retries can duplicate; checksums detect corruption and valid replicas supply repair data.

Study location: [Chapter 8](../08_Distributed_File_Systems/Distributed%20File%20Systems.md).

### 9. Distributed Transactions and Concurrency Control

**Framework and execution placement.** For the Person/Car/Home query, identify global planning, local execution, scheduling, recovery and commit roles. Add a cross-site update and explain why query traffic is not a commit protocol.

**Answer check:** Keep data movement, concurrency control and atomic outcome separate; explain coordinator and participant responsibilities.

**Failure and atomic outcome.** Crash a 2PC coordinator before versus after the durable COMMIT record. Compare READY and PRECOMMIT recovery and explain why a partition changes 3PC reasoning.

**Answer check:** Recover from durable state; a prepared site cannot decide from timeout alone. 3PC progress needs its stronger timing/connectivity/survivor assumptions.

**Schedules and distributed deadlock.** Construct the global graph for W1(X), R2(X), W2(Y), R1(Y). Prove 2PL sufficient and give the existing serial counterexample to necessity.

**Answer check:** The union has a cycle despite locally acyclic graphs. Use lock-point order for sufficiency; distinguish precedence graphs from wait-for graphs.

**Timestamp and optimistic rules.** Redo the timestamp-operation table and its separate Thomas case. Apply the stated OCC validation test when a concurrent committer writes a read item.

**Answer check:** Test readTS before treating a write as obsolete. OCC checks read/write intersections under serialized validation/installation; independent local validation does not ensure a global order.

Study location: [Chapter 9](../09_Distributed_Transactions_and_Concurrency_Control/Distributed%20Transactions%20and%20Concurrency%20Control.md).

## Verification and limits

All named topics on the supplied syllabus were mapped to the chapters. Newly added calculations and selected trace outcomes were rechecked; Markdown tables, math delimiters, local file/heading links, preserved class tags and diagram Git-ignore status were checked. The available papers support the question-style observations above, but they do not establish that a particular teacher authored every paper or that the next CT will use the same pattern.
