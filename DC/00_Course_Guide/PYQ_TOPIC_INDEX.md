# Past-question index

The chapter notes explain the concepts tested in the supplied papers below. This index maps the papers to their topics. The [revision plan](REVISION_PLAN.md) gives the study order.

| Topic across papers | Where it is explained |
|---|---|
| Clock calculations, causal traces, version vectors, physical-clock security | [Clocks and event ordering](../02_Clocks_and_Event_Ordering/Clocks%20and%20Event%20Ordering.md) |
| Snapshot recording, consistent cuts, and detecting termination | [Global state and snapshots](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md) · [Termination detection](../04_Termination_Detection/Termination%20Detection.md) |
| Convergecast, LCR, complete-graph election, ZooKeeper and Luby MIS | [Message passing and election](../05_Wave_Traversal_and_Leader_Election/Message%20Passing%2C%20Traversal%2C%20and%20Leader%20Election.md) |
| Shared-memory models, centralized and distributed permission, and the 100-site comparison | [Distributed mutual exclusion](../06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md) |
| CMH probes, release races, and generalized deadlock detection | [Distributed deadlock detection](../07_Distributed_Deadlock_Detection/Distributed%20Deadlock%20Detection.md) |
| GFS, file naming, and cache consistency | [Distributed file systems](../08_Distributed_File_Systems/Distributed%20File%20Systems.md) |
| Distributed query plans, serializability, and atomic commit | [Distributed transactions and concurrency control](../09_Distributed_Transactions_and_Concurrency_Control/Distributed%20Transactions%20and%20Concurrency%20Control.md) |

## 2022 topic practice - 30 marks

[Original scan](../10_Past_Questions/sources/DC%20CT%202%202022.pdf)

| Q | Marks | Topic |
|---|---:|---|
| 1 | 15 | Kshemkalyani-Singhal assumptions, algorithm, and termination |
| 2 | 15 | Types of asynchronous shared memory, mutual exclusion, progress |

## 2022 additional practice - 30-mark variants

[Original scan](../10_Past_Questions/sources/DC%20CT%20Re-Test%202022.pdf)

| Variant | Question | Marks | Topic |
|---|---|---:|---|
| A | Complete graph of five nodes: synchronous leader election and rounds | 22 | Leader election |
| A | Global and local clock for a graph | 8 | Clocks |
| B | Kshemkalyani algorithm on four degree-2 nodes; analysis | 23 | Generalized deadlock |
| B | Applications of mutual exclusion | 7 | Mutual exclusion |

## 2023 paper

[Original scan](../10_Past_Questions/sources/DC%20SEM%202022.pdf)

| CO | Marks | Topic |
|---|---:|---|
| CO1 option A | 23 | Complete-graph election and rounds |
| CO2 option A | 19 | Global/local clock and Chandy-Lamport snapshot |
| CO2 option B | 16 | Local/global timing, asynchrony, snapshot application |
| CO1 option B | 26 | Ring election with correctness and Luby MIS |
| CO3 | 21 | Applications/progress/performance of mutual exclusion |
| CO3 option | 21 | Asynchronous shared memory and mutual exclusion |
| CO4 | 22 | Kshemkalyani(-Singhal) deadlock algorithm |
| Final section | 15 | DFS and mutual-exclusion MCQs |

## Undated topic practice - 30 marks

[Original scan](../10_Past_Questions/sources/Distributed%20Computing%20CT1.pdf)

| Q | Marks | Topic |
|---|---:|---|
| 1 | 10 | Why omitting the second BSS delivery condition breaks causal broadcast |
| 2 | 10 | Chandy-Lamport definition, assumptions, and recording channel state |
| 3 | 10 | Ricart-Agrawala message-complexity optimization in a synchronous system |

## 2024 topic practice A - 30 marks

[Original scan](../10_Past_Questions/sources/DC_CT1_2024.pdf)

| Q | Marks | Topic |
|---|---:|---|
| 1(a) | 3 | Logic of sequential and concurrent event relations |
| 1(b) | 2 | Can exact causality use clocks smaller than $N$? |
| 1(c) | 3 | Version vectors and eventual consistency |
| 1(d) | 2 | Vector clocks for causal communication |
| 2(a-b) | 5 | Maekawa order and a deadlock example |
| 2(c) | 2 | Token mutual-exclusion response time under low/high load |
| 2(d) | 3 | Consistent cut and importance |
| 3(a) | 2 | Distributed vs parallel computing |
| 3(b) | 3 | Uniform/non-uniform, anonymous/non-anonymous, oriented/non-oriented rings |
| 3(c) | 3 | Ring election best/worst cases and message complexity |
| 3(d) | 2 | ZooKeeper leader-election failure handling |

## 2024 topic practice B - 30 marks

[Original scan](../10_Past_Questions/sources/DC_CT2_2024.pdf)

| Q | Marks | Topic |
|---|---:|---|
| 1 | 10 | Snapshot message classification, algorithm, consistent cut |
| 2(a) | 3 | Cycle necessary but insufficient with multiple-resource/OR behavior |
| 2(b) | 2 | Why distributed deadlock avoidance is uncommon |
| 2(c) | 3 | False deadlock caused by resolution in AND model |
| 2(d) | 2 | Probe-based vs WFG-based detection |
| 3 | 10 | CMH probe trace, release race, correctness/no false positive |

## 2024 paper - 100 marks

[Original scan](../10_Past_Questions/sources/Semester%20paper.pdf)

| CO | Marks | Topic |
|---|---:|---|
| CO1 | 12+3+5 | MIS on star/ring/complete graphs; clocks; ring-election messages |
| CO2 | 10+10 | Local/global state and snapshot-based termination |
| CO3 | 7+8 | Centralized vs distributed mutual exclusion and implementation |
| CO3 option | 8+7 | Types of mutual-exclusion algorithms and clock ordering |
| CO4 | 5+5+5 | WFG, AND/OR, and edge-chasing |
| CO4 option | 7+8 | Cycle/knot and CMH performance |
| CO5 | 8+7 | Cache consistency and file-modification notification |
| CO5 option | 10+5 | Cache placement/traffic reduction and file replication |
| CO6 | 8+7 | Serializable concurrency control and atomic commit |
| CO6 option | 7+8 | Atomic-commit challenges and consensus agreement |

## 2025 paper - 100 marks

[Original scan](../10_Past_Questions/sources/Distributed%20Computing%20sem%20paper.pdf)

| CO | Marks | Topic |
|---|---:|---|
| CO1 option 1 | 20 | Transparencies, logical timestamps, ring token counting, vector-clock diagram |
| CO1 option 2 | 20 | Happened-before/concurrency diagram, causal communication, sync vs async, physical-clock security |
| CO2 set | 20 | Snapshot channels/issues/frontier; election failure; consistent cut; marker rules; ring algorithm |
| CO3 | 20 | Mutual-exclusion metrics, Lamport proof/trace/limitations, Suzuki-Kasami correctness |
| CO4 | 10 | Knot and probe-based deadlock pseudocode, or CMH trace and cycle proof |
| CO5 | 15 | GFS design, scale/faults, metadata, replication, chunk size, write path |
| CO6 | 15 | Global/local transaction plan and 2PC failures/limits |

## 2026 additional papers from the supplied notes

The supplied folder contains full scans for the re-test and CT2, and question crops for CT1. The paper links below let you read the questions directly.

| Paper | Questions | Where to study |
|---|---|---|
| CT1 2026 ([Q1](../10_Past_Questions/sources/2026-ct1-q1.png), [Q2](../10_Past_Questions/sources/2026-ct1-q2.png)) | Q1 Cristian/Berkeley; Q2 Lamport/concurrency | [Clocks and event ordering](../02_Clocks_and_Event_Ordering/Clocks%20and%20Event%20Ordering.md) |
| CT1 2026 ([Q3](../05_Wave_Traversal_and_Leader_Election/assets/2026-ct1-q3.png), [Q4](../05_Wave_Traversal_and_Leader_Election/assets/2026-ct1-q4.png)) | Q3 sensor convergecast; Q4 eight-ID LCR trace | [Message passing and election](../05_Wave_Traversal_and_Leader_Election/Message%20Passing,%20Traversal,%20and%20Leader%20Election.md) |
| [CT1 re-test 2026](../10_Past_Questions/sources/DC_CT1_Retest_2026.png) | Q1 concurrency, scalar/physical clocks and ten-event scalar/vector trace | [Clocks and event ordering](../02_Clocks_and_Event_Ordering/Clocks%20and%20Event%20Ordering.md) |
| CT1 re-test 2026 | Q2 election liveness, ring terminology, best/worst counts and ZooKeeper failure handling | [Message passing and election](../05_Wave_Traversal_and_Leader_Election/Message%20Passing,%20Traversal,%20and%20Leader%20Election.md) |
| [CT2 2026](../10_Past_Questions/sources/DC_CT2_2026.png) | Q1 message selection and consistent snapshot | [Global state and snapshots](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md) |
| CT2 2026 | Q2 equal request timestamps/delayed release; Q3 algorithm selection for 100 sites | [Distributed mutual exclusion](../06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md) |
