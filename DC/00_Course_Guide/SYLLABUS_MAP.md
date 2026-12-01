# DC syllabus coverage

Checked on 1 December 2026 against the syllabus reproduced in the supplied introduction slides. Every named syllabus topic has a teaching location below. Coverage means an explanation of the concept or protocol; it does not mean every possible variant or implementation is included. Additional lecture/PYQ topics such as differential/matrix clocks, GHS, Luby MIS, Paxos and AFS remain in the existing chapters.

| Syllabus topic | Teaching location |
|---|---|
| Models, communication and timing assumptions | [Chapter 1](../01_Fundamental_Concepts/Fundamental%20Concepts.md#communication-timing-and-failure-models) |
| Issues: partial knowledge, concurrency, failures, scaling and transparency | [Chapter 1](../01_Fundamental_Concepts/Fundamental%20Concepts.md#transparency) |
| Message, bit, round, hop and space complexity | [Chapter 1](../01_Fundamental_Concepts/Fundamental%20Concepts.md#complexity-and-correctness) |
| Correctness: invariants, safety, liveness and termination | [Chapter 1](../01_Fundamental_Concepts/Fundamental%20Concepts.md#a-correctness-argument-for-tree-broadcast) |
| Local/global clocks, absence of exact shared time and its consequences | [Chapter 2](../02_Clocks_and_Event_Ordering/Clocks%20and%20Event%20Ordering.md#physical-clocks-and-synchronization) |
| Clock synchronization: Cristian, Berkeley, four timestamps, NTP and GPS | [Chapter 2](../02_Clocks_and_Event_Ordering/Clocks%20and%20Event%20Ordering.md#physical-clocks-and-synchronization) |
| Lamport scalar clocks, causality and total ordering | [Chapter 2](../02_Clocks_and_Event_Ordering/Clocks%20and%20Event%20Ordering.md#lamport-scalar-clocks) |
| Vector clocks and exact causality/concurrency | [Chapter 2](../02_Clocks_and_Event_Ordering/Clocks%20and%20Event%20Ordering.md#vector-clocks) |
| Birman–Schiper–Stephenson causal broadcast | [Chapter 2](../02_Clocks_and_Event_Ordering/Clocks%20and%20Event%20Ordering.md#birman-schiper-stephenson-broadcast) |
| Schiper–Eggli–Sandoz point-to-point causal delivery | [Chapter 2](../02_Clocks_and_Event_Ordering/Clocks%20and%20Event%20Ordering.md#schiper-eggli-sandoz-protocol) |
| System model, local/channel states, history and messages in transit | [Chapter 3](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md#global-state) |
| FIFO recording: Chandy–Lamport rules, assumptions and correctness | [Chapter 3](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md#chandylamport-on-fifo-channels) |
| Chandy–Lamport variations: overlapping snapshots and collection | [Chapter 3](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md#extensions) |
| Non-FIFO snapshot recording: Lai–Yang | [Chapter 3](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md#extensions) |
| Snapshots with causal delivery: Acharya–Badrinath | [Chapter 3](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md#extensions) |
| Global-state monitoring and stable predicates | [Chapter 3](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md#applications-of-snapshots) |
| Necessary/sufficient consistency conditions, cuts, frontiers, C1/C2 | [Chapter 3](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md#consistent-cuts) |
| Finding consistent snapshots using vector-clock cut tests | [Chapter 3](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md#extensions) |
| Termination detection: closed-computation model and issues | [Chapter 4](../04_Termination_Detection/Termination%20Detection.md#model-and-detection-condition) |
| Snapshot-based termination, acknowledgements and ring detection | [Chapter 4](../04_Termination_Detection/Termination%20Detection.md#detecting-termination-with-a-snapshot) |
| Wave definition and use; tree broadcast/convergecast and Echo | [Chapter 5](../05_Wave_Traversal_and_Leader_Election/Message%20Passing,%20Traversal,%20and%20Leader%20Election.md#wave-and-traversal-algorithms) |
| Traversal algorithms: Tarry and comparison with waves | [Chapter 5](../05_Wave_Traversal_and_Leader_Election/Message%20Passing,%20Traversal,%20and%20Leader%20Election.md#tarrys-traversal-algorithm) |
| Election introduction, symmetry and ring models | [Chapter 5](../05_Wave_Traversal_and_Leader_Election/Message%20Passing,%20Traversal,%20and%20Leader%20Election.md#leader-election-specification) |
| Ring election: LCR, Hirschberg–Sinclair and failure-triggered variants | [Chapter 5](../05_Wave_Traversal_and_Leader_Election/Message%20Passing,%20Traversal,%20and%20Leader%20Election.md#ring-election) |
| Arbitrary-network election: flooding and existing tree | [Chapter 5](../05_Wave_Traversal_and_Leader_Election/Message%20Passing,%20Traversal,%20and%20Leader%20Election.md#election-in-arbitrary-networks) |
| Korach–Kutten–Moran transformation | [Chapter 5](../05_Wave_Traversal_and_Leader_Election/Message%20Passing,%20Traversal,%20and%20Leader%20Election.md#korach-kutten-moran-kkm-modular-traversal-to-election-transformation) |
| Permission algorithms: Lamport | [Chapter 6](../06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md#lamport-permission-algorithm) |
| Permission algorithms: Ricart–Agrawala | [Chapter 6](../06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md#ricart-agrawala) |
| Permission optimization: Roucairol–Carvalho | [Chapter 6](../06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md#roucairol-carvalho-optimization) |
| Maekawa quorum algorithm, deadlock and conflict resolution | [Chapter 6](../06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md#maekawa-quorum-algorithm) |
| Agrawal–El Abbadi tree quorums | [Chapter 6](../06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md#agrawal-el-abbadi-tree-quorum) |
| Suzuki–Kasami broadcast token algorithm | [Chapter 6](../06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md#suzuki-kasami-broadcast-token-algorithm) |
| Raymond tree-based token algorithm | [Chapter 6](../06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md#raymond-tree-based-token-algorithm) |
| Deadlock system/resource model and handling approaches | [Chapter 7](../07_Distributed_Deadlock_Detection/Distributed%20Deadlock%20Detection.md#resource-assumptions-and-deadlock-handling) |
| Single-resource, AND, OR, AND–OR, P-out-of-Q and unrestricted models | [Chapter 7](../07_Distributed_Deadlock_Detection/Distributed%20Deadlock%20Detection.md#wait-for-graphs-and-request-models) |
| Knapp's classification | [Chapter 7](../07_Distributed_Deadlock_Detection/Distributed%20Deadlock%20Detection.md#knapps-classification) |
| Mitchell–Merritt single-resource algorithm | [Chapter 7](../07_Distributed_Deadlock_Detection/Distributed%20Deadlock%20Detection.md#mitchellmerritt-for-single-resource-waits) |
| Chandy–Misra–Haas AND algorithm | [Chapter 7](../07_Distributed_Deadlock_Detection/Distributed%20Deadlock%20Detection.md#chandymisrahaas-for-the-and-model) |
| Chandy–Misra–Haas OR algorithm | [Chapter 7](../07_Distributed_Deadlock_Detection/Distributed%20Deadlock%20Detection.md#chandymisrahaas-for-the-or-model) |
| Kshemkalyani–Singhal P-out-of-Q algorithm | [Chapter 7](../07_Distributed_Deadlock_Detection/Distributed%20Deadlock%20Detection.md#kshemkalyanisinghal-for-p-out-of-q-waits) |
| NFS: architecture, file handles, lookup, state, caching and versions | [Chapter 8](../08_Distributed_File_Systems/Distributed%20File%20Systems.md#network-file-system-nfs) |
| Google File System: architecture, metadata, data paths and recovery | [Chapter 8](../08_Distributed_File_Systems/Distributed%20File%20Systems.md#google-file-system-gfs) |
| Distributed transaction management and framework | [Chapter 9](../09_Distributed_Transactions_and_Concurrency_Control/Distributed%20Transactions%20and%20Concurrency%20Control.md#transaction-management-framework-and-architecture) |
| Supporting atomicity: logging, 2PC, recovery and 3PC assumptions | [Chapter 9](../09_Distributed_Transactions_and_Concurrency_Control/Distributed%20Transactions%20and%20Concurrency%20Control.md#atomic-commit-and-logging) |
| Concurrency control for distributed transactions | [Chapter 9](../09_Distributed_Transactions_and_Concurrency_Control/Distributed%20Transactions%20and%20Concurrency%20Control.md#distributed-2pl) |
| Architectural aspects: manager roles, data placement and coordination | [Chapter 9](../09_Distributed_Transactions_and_Concurrency_Control/Distributed%20Transactions%20and%20Concurrency%20Control.md#where-coordination-is-placed) |
| Concurrency-control foundations and execution schedules | [Chapter 9](../09_Distributed_Transactions_and_Concurrency_Control/Distributed%20Transactions%20and%20Concurrency%20Control.md#schedules-and-conflicts) |
| Distributed deadlocks: dependency graphs, detection and resolution | [Chapter 7](../07_Distributed_Deadlock_Detection/Distributed%20Deadlock%20Detection.md#phantom-deadlocks-and-resolution) |
| Timestamp-based concurrency control and Thomas’s rule | [Chapter 9](../09_Distributed_Transactions_and_Concurrency_Control/Distributed%20Transactions%20and%20Concurrency%20Control.md#timestamp-ordering-concurrency-control) |
| Optimistic distributed concurrency control and validation | [Chapter 9](../09_Distributed_Transactions_and_Concurrency_Control/Distributed%20Transactions%20and%20Concurrency%20Control.md#optimistic-concurrency-control) |

## Scope and source checks

The syllabus explicitly names BSS, SES, KKM, Roucairol–Carvalho, Agrawal–El Abbadi, Raymond, Mitchell–Merritt, both CMH models and Kshemkalyani–Singhal. Their lower frequency in the available CTs is not a reason to omit them. The main chapters retain these algorithms and now include more worked reasoning for the shorter sections.

The 2022 CT2 paper prints an apparent name error for the threshold deadlock algorithm. The syllabus and matching re-test identify the intended algorithm as Kshemkalyani–Singhal; the notes use that established name.

The CT papers do not establish a future question distribution for every syllabus block. NFS/GFS and transaction/concurrency topics are retained for semester coverage. Practice in the [question-style guide](CT_QUESTION_STYLE.md) applies the observed reasoning style to those topics without presenting new questions as past-paper questions.
