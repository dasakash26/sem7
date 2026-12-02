# DC lecture practice

Use these prompts to check understanding of the supplied lecture slides. When tracing a protocol, write down the starting state, show the messages or changes in order, and explain which rule allows the result.

| Chapter | Practice prompt | What to check in your answer |
|---|---|---|
| 9 | A participant finds READY after restart. Can it commit? What if a reachable participant has COMMIT? | A YES vote leaves the decision open locally. A recorded final decision can be relayed. Restore the recorded locks before letting conflicting work proceed. |
| 8 | Walk through a write with one primary and two secondaries. Who sends the bytes, and who orders the write? | The client pushes the data. The primary orders the mutation and sends the instruction to apply it. |
| 7 | Draw a wait cycle with an outgoing alternative. Compare AND and OR waits, then trace the lecture’s branched AND probe. | The alternative may free the OR wait. A valid probe returning to its AND initiator reports a cycle. |
| 6 | Compare Lamport and Ricart–Agrawala when two requests overlap. Then explain why a Maekawa voter cannot serve both contenders. | Separate an acknowledgement from permission and explain how intersecting quorums enforce mutual exclusion. |
| 5 | Compare all-start LCR with the lecture’s ring election that starts after a coordinator failure. Count the best and worst case for the latter. | Count candidate circulation and the final announcement. The failure-triggered protocol takes $2n$ in the best case and $3n-1$ in the worst case under the lecture’s assumptions. |
| 4 | All processes are passive, but a channel carries an application message. Has the computation ended? | The message can reactivate a process, so termination needs both conditions at one cut. |
| 3 | In the marker trace, why can the first marker make its incoming channel empty? What happens on a later marker? | FIFO puts earlier deliveries before that marker. For an already-recorded process, the later marker closes the log for its own channel. |
| 2 | Trace a scalar receive and a vector receive. Explain why a causally dependent broadcast can arrive early and still be delivered second. | Use max plus one for a scalar receive. Merge and increment the receiver’s vector entry for a vector receive. For broadcast, check the sender sequence and all other dependencies. |
| 1 | A client sees no reply. Give two explanations and explain why a retry can be risky. | The original request may have been lost, or it may have completed and only the reply was lost. |

The [revision plan](REVISION_PLAN.md) links to the relevant chapter and its supplied slides.
