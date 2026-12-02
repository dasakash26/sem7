# DC revision plan

This plan follows the supplied lecture decks. Start at the end of the course and work back. Use the linked chapter for the explanation and the **Course material** links at the end of each chapter to review the original slides.

## Part 1 — Storage and atomic commit

| Chapter | Study the lecture in this order |
|---|---|
| [9. Distributed transactions](../09_Distributed_Transactions_and_Concurrency_Control/Distributed%20Transactions%20and%20Concurrency%20Control.md) | Learn what Prepared promises. Trace 2PC, then recover a participant from READY, COMMIT or ABORT. Revisit the lock list and explain what PRECOMMIT adds in 3PC. |
| [8. Distributed file systems](../08_Distributed_File_Systems/Distributed%20File%20Systems.md) | Identify the GFS client, master and chunkservers. Trace one read and one write, then explain how replicas and checksums help after a failure. |

## Part 2 — Process coordination and resource access

| Chapter | Study the lecture in this order |
|---|---|
| [7. Distributed deadlock detection](../07_Distributed_Deadlock_Detection/Distributed%20Deadlock%20Detection.md) | Draw a wait-for graph, compare the request models, and trace Mitchell–Merritt labels and AND-model Chandy–Misra–Haas probes. |
| [6. Distributed mutual exclusion](../06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md) | Compare the entry conditions of Lamport, Ricart–Agrawala, Maekawa and Suzuki–Kasami. Trace each protocol before comparing message cost and handoff delay. |
| [5. Message passing, traversal, and leader election](../05_Wave_Traversal_and_Leader_Election/Message%20Passing%2C%20Traversal%2C%20and%20Leader%20Election.md) | Follow a message into an input buffer, then trace a broadcast and convergecast. Compare the ring and Bully elections, then review GHS and the lecture's consensus examples. |

## Part 3 — Time and global state

| Chapter | Study the lecture in this order |
|---|---|
| [4. Termination detection](../04_Termination_Detection/Termination%20Detection.md) | Use both local and channel states to decide whether work can resume. |
| [3. Global state and snapshots](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md) | Test a cut, apply the first and later marker rules, and account for an in-transit token. |
| [2. Clocks and event ordering](../02_Clocks_and_Event_Ordering/Clocks%20and%20Event%20Ordering.md) | Draw causal arrows before computing scalar or vector timestamps. Use the vector rules to decide what can be delivered. Then review clock skew, Cristian, Berkeley and NTP. |
| [1. Fundamental concepts](../01_Fundamental_Concepts/Fundamental%20Concepts.md) | Compare shared memory with message passing, identify transparency and scaling issues, and state the model and measure used in an algorithm analysis. |

For the second pass, try the [lecture practice questions](CT_QUESTION_STYLE.md) from memory, then return to the slides for the steps you missed.
