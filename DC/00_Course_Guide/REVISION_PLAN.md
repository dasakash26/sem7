# Revision Plan

Use the [syllabus map](SYLLABUS_MAP.md) to check every named topic and the [CT question-style guide](CT_QUESTION_STYLE.md) for multipart practice, answer structure and counterexamples. Read all nine chapters, then practise traces, proofs and comparisons without notes. Use the [past-question index](PYQ_TOPIC_INDEX.md) to vary the problems across the course.

| Session | Read | Complete without notes |
|---|---|---|
| 1 | [Fundamental concepts](../01_Fundamental_Concepts/Fundamental%20Concepts.md) | Compare system models, transparency and failure assumptions; distinguish safety/liveness and message/time complexity |
| 2 | [Clocks and event ordering](../02_Clocks_and_Event_Ordering/Clocks%20and%20Event%20Ordering.md) | Assign Lamport/vector timestamps, identify causality and concurrency, trace causal delivery, and explain physical-clock synchronization |
| 3 | [Global state and snapshots](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md) | Draw cuts and frontiers; classify messages; record local/channel states; trace Chandy–Lamport and explain consistency and non-FIFO recording |
| 4 | [Termination detection](../04_Termination_Detection/Termination%20Detection.md) | State the termination predicate, account for in-transit work, and trace acknowledgements and ring detection |
| 5 | [Traversal and leader election](../05_Wave_Traversal_and_Leader_Election/Message%20Passing,%20Traversal,%20and%20Leader%20Election.md) | Trace waves, spanning trees and ring/general-network election; state assumptions, correctness and message/round costs |
| 6 | [Mutual exclusion](../06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md) | Trace Lamport, Ricart–Agrawala, Maekawa and Suzuki–Kasami; derive costs and compare safety, fairness, delay and failure behavior |
| 7 | [Deadlock detection](../07_Distributed_Deadlock_Detection/Distributed%20Deadlock%20Detection.md) | Draw AND/OR wait-for graphs, distinguish cycles/knots, trace probes and graph reduction, and explain false-deadlock risks |
| 8 | [Distributed file systems](../08_Distributed_File_Systems/Distributed%20File%20Systems.md) | Draw NFS/GFS architecture, explain caching and consistency, and trace GFS metadata, replication and writes |
| 9 | [Transactions and concurrency control](../09_Distributed_Transactions_and_Concurrency_Control/Distributed%20Transactions%20and%20Concurrency%20Control.md) | Explain local/global plans; trace 2PC/3PC failures and recovery, state 3PC assumptions; test serializability and compare locking/timestamp rules |
| 10 | Mixed practice and repair | Attempt questions across all chapters, then redo weak traces and proofs with changed inputs |

For each algorithm, write its assumptions, per-process state, message rules, correctness argument and complexity. Keep local state, channel state, update order and failure assumptions explicit in diagrams and traces.

## Practice from the added lectures

- **Deadlock:** reproduce the public/private-label trace and branched CMH probe trace in Chapter 7. Distinguish process-level steps from intersite messages, then compare single-resource, AND, OR, AND–OR, and threshold requests.
- **GFS:** draw the supplied architecture and write-flow diagrams in Chapter 8. Explain metadata recovery, chunk addressing, leases, checksums, replica placement, and why ordinary file-data writes bypass the master.
- **Atomic commit:** trace the recovery examples in Chapter 9. Count message stages, explain the READY uncertainty period, and compare 2PC blocking with 3PC's conditional progress. State the no-partition and survivor assumptions before applying a 3PC termination rule.

## YouTube lectures

| Watch | Practise |
|---|---|
| [Consistent cuts and Chandy–Lamport](https://www.youtube.com/watch?v=moSWS1Gha2g) | Start from basics, then trace the marker example. |
| [Lamport](https://www.youtube.com/watch?v=1502Ol30WCw) | Update each request queue. |
| [Ricart–Agrawala](https://www.youtube.com/watch?v=7ZSn6--8DZM) | Decide who defers a reply. |
| [Maekawa](https://www.youtube.com/watch?v=eTF9FdVws58) | Check quorum intersections and trace [how a voter gets its vote back](../06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md#resolving-partial-grants). |
| [Suzuki–Kasami](https://www.youtube.com/watch?v=9vPAtfk1ufY) | Update the request numbers and token queue. |

**Revision:** [Consistent global state from 3:05](https://www.youtube.com/watch?v=moSWS1Gha2g&t=185s) and [IIT Delhi’s mutual exclusion recap](https://www.youtube.com/watch?v=90DChePW5wI).

## Past-paper practice

- [2021 paper](../10_Past_Questions/sources/Distributed%20ComputingSemester2021.pdf): vector clocks and causal broadcast; AND/OR deadlock; Ricart–Agrawala; NFS; 2PC recovery and 2PL.
- [2024 paper](../10_Past_Questions/sources/Semester%20paper.pdf): election, snapshots and termination; mutual exclusion; deadlock; caching; serializability and atomic commit.
- [2025 paper](../10_Past_Questions/sources/Distributed%20Computing%20sem%20paper.pdf): event ordering, snapshots, mutual-exclusion proofs, deadlock traces, GFS and transaction plans.
- Use the shorter papers in the [index](PYQ_TOPIC_INDEX.md) for additional topic drills, including marker rules and probe traces.

## Readiness check

Draw an event diagram, snapshot, election trace, mutual-exclusion trace, wait-for graph, file-system architecture and commit timeline from memory. Explain why each algorithm is correct under its assumptions and what changes when channels, timing or failures differ. Finish with mixed questions across all nine chapters.
