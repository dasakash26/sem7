# DC revision plan

## Three hours · blocks in five-minute increments

Start at Chapter 1 and work forward. **Try each task from memory first**, then use the last few minutes of the block to check what you missed. Keep moving when the timer ends. The [PYQ index](PYQ_TOPIC_INDEX.md) links the original questions.

| Elapsed time | Topic | Recall task |
|---|---|---|
| **0:00–0:05** · 5 min | [1. Fundamentals](../01_Fundamental_Concepts/Fundamental%20Concepts.md) | Give examples of access, location, replication and failure transparency. Define synchronous and asynchronous models. |
| **0:05–0:15** · 10 min | [2. Physical clocks](../02_Clocks_and_Event_Ordering/Clocks%20and%20Event%20Ordering.md#physical-clocks-and-synchronization) | Solve CT1 Q1 on Cristian's method. Explain the effect of asymmetric delay and when Berkeley fits. |
| **0:15–0:30** · 15 min | [2. Logical clocks](../02_Clocks_and_Event_Ordering/Clocks%20and%20Event%20Ordering.md) | Redo the re-test scalar/vector trace and identify a concurrent pair. State both BSS delivery checks and what incomparable version vectors mean. |
| **0:30–0:45** · 15 min | [3. Snapshots](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md) | Do CT2 Q1. Trace first and later marker arrivals, identify an in-transit message, and test a consistent cut. |
| **0:45–0:50** · 5 min | [4. Termination](../04_Termination_Detection/Termination%20Detection.md) | Explain why passive processes alone are insufficient. Give one example of an in-transit message restarting work. |
| **0:50–1:05** · 15 min | [5. Convergecast and LCR](../05_Wave_Traversal_and_Leader_Election/Message%20Passing%2C%20Traversal%2C%20and%20Leader%20Election.md) | Solve the sensor convergecast and eight-ID LCR questions. Count election hops and the winner announcement separately. |
| **1:05–1:15** · 10 min | [5. Other elections and MIS](../05_Wave_Traversal_and_Leader_Election/Message%20Passing%2C%20Traversal%2C%20and%20Leader%20Election.md) | Recall HS probe rules, what triggers a new election in the ring and Bully protocols, and how ZooKeeper replaces a leader. Run one Luby MIS round if time remains. |
| **1:15–1:20** · 5 min | Break | Step away before starting mutual exclusion. |
| **1:20–1:35** · 15 min | [6. Lamport and Ricart–Agrawala](../06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md) | Do CT2 Q2. Sort tied requests and trace a delayed release. Rebuild both message counts and identify the message that lets the next process enter. |
| **1:35–1:50** · 15 min | [6. Maekawa and Suzuki–Kasami](../06_Distributed_Mutual_Exclusion/Distributed%20Mutual%20Exclusion.md) | Finish the 100-site comparison from CT2 Q3. Draw Maekawa's wait cycle and two-hop handoff. Trace one token handoff with RN, LN and Q. |
| **1:50–2:05** · 15 min | [7. Deadlock detection](../07_Distributed_Deadlock_Detection/Distributed%20Deadlock%20Detection.md) | Draw an AND/OR example and explain a knot. Trace a CMH probe and a release during detection. Recall the Mitchell–Merritt return rule and how FLOOD, ECHO and weight return work. |
| **2:05–2:25** · 20 min | [8. Distributed file systems](../08_Distributed_File_Systems/Distributed%20File%20Systems.md) | Draw the GFS read and write paths. Identify who sends bytes and who orders writes. Recall persistent metadata, rack replication, checksums and NFS cache validation. |
| **2:25–2:40** · 15 min | [9. Two-phase commit](../09_Distributed_Transactions_and_Concurrency_Control/Distributed%20Transactions%20and%20Concurrency%20Control.md) | Draw both phases. Recover a participant with only `READY`. Explain when it can block, why it restores locks and how a network partition affects the decision. |
| **2:40–2:50** · 10 min | [9. Query plans, serializability and 3PC](../09_Distributed_Transactions_and_Concurrency_Control/Distributed%20Transactions%20and%20Concurrency%20Control.md) | Sketch the four-site query plan and test one conflict graph. State what a surviving `PRECOMMIT` record lets the replacement coordinator do. |
| **2:50–3:00** · 10 min | Closed-notes recall | Take 5 min to reconstruct two topics you struggled with. Use the remaining 5 min to check the steps you missed. |

If a task runs long, finish the smallest complete trace you can and move to the next block. Keep the final recall block.
