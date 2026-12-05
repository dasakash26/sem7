# 4. Termination detection

**Termination detection** determines whether a distributed computation has finished, even though each process can only see its own activity. A consistent snapshot lets us check whether any work remains in the system.

## Model and detection condition

An **active** process can do work and send messages. A **passive** process has no local work, but a message can activate it again. If every process is passive and an application message is still in transit, there is work left to do.

## Detecting termination with a snapshot

Take one [consistent snapshot](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md#consistent-cuts). Check both parts of it:

1. **Process states.** Every process is passive.
2. **Channel states.** No application messages are in transit.

In a closed computation with no outside work arriving, once both conditions hold, nothing can restart the computation. This makes termination a **stable property**.

### Worked example: a message can wake a passive process

**Question.** A snapshot records two passive processes. It also records an activation message from the second process to the first. The message is still in the channel. Has the computation terminated at this cut?

**Solution.** Both local states are passive, but the channel is still carrying work. When the receiver gets the message, it can become active.

**Result.** **Not terminated.** The passive processes and empty channels must be observed in the same consistent snapshot.

![Both processes are passive, but the activate message is still in the channel](assets/termination-in-transit-lecture.png)

*The message can wake P1 even though both processes are passive.*

The [token-counting example](../03_Global_State_and_Snapshots/Global%20State%20and%20Snapshots.md#token-counting-in-a-ring) illustrates the same channel-state issue. The token can be absent from every local count and still exist in a channel.

## Course material

- [Global Snapshots Part I](../03_Global_State_and_Snapshots/sources/Global-Snapshot-Part-I.pdf)
- [Global Snapshot Part II](../03_Global_State_and_Snapshots/sources/Global-Snapshot-Part-II.pdf)
