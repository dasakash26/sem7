# 9. Distributed transactions and concurrency control

When one transaction changes data at several sites, every site must follow the same decision. Start with [the problem](#the-atomic-commit-problem) → [2PC](#two-phase-commit) → [failure and recovery](#two-phase-commit-recovery) → [3PC](#three-phase-commit).

## The atomic commit problem

Suppose a bank transfer subtracts money at site A and adds it at site B. The debit and credit are two parts of one **transaction**. To **commit** means to keep those changes. To **abort** means to discard or undo them.

The goal is **atomic commit**. Both sites must eventually commit, or both must abort. They can learn the decision at different times. The hard case is when a site crashes or the network stops carrying messages while they are deciding. A site that hears nothing cannot tell whether the other site crashed, is slow, or already received a decision.

A **resource** is something a transaction uses, such as data or messages. A **resource manager** controls that resource. If a transaction uses resources managed at several sites, each manager must be able to finish its part after a failure.

## Two-phase commit

### Who takes part?

Call the transaction `T`. The place where it starts is its **home site**, written `home(T)`. The **coordinator** at the home site runs the commit protocol. A **participant** is a resource manager that `T` used. In the transfer, the account managers at A and B are participants. The coordinator starts 2PC after the transaction has finished its local operations.

This protocol assumes **fail-stop** failures. A failed site stops working rather than sending incorrect protocol messages. When it recovers, it can read the records it saved to **stable storage**, such as a log on disk that survives the crash.

### What does ready mean?

An **after-image** is the value left by an update. If a credit changes a balance from ₹200 to ₹300, the after-image is ₹300. A participant is **ready** once it can finish its part after a restart. In this recovery model, all of the transaction’s after-images at that participant must reach stable storage.

Suppose the coordinator commits while B has ₹300 only in memory. A keeps its debit, but B crashes and loses its new balance. When B returns, it may know the decision and still be unable to restore the credit. That is why the coordinator needs every participant to be ready before it can commit.

### Phase 1 — Ask and vote

1. The coordinator writes `PREPARE T` in its log and **forces** it, meaning it waits for the record to reach stable storage. It then sends **Request-to-Prepare** to all participants.
2. A participant that can commit writes `READY T`, forces its log records for `T` to stable storage, then replies **Prepared**. This is its YES vote.
3. A participant that cannot commit records `NO T` and replies **No**. A participant can also delay its vote. The coordinator needs all YES votes to commit and can choose to abort if it stops waiting for a missing one.

Voting Prepared is a promise to follow the final decision. From this point, the participant must preserve its work so it can carry out either outcome.

### Phase 2 — Record and send the decision

1. If everyone voted Prepared, the coordinator chooses **COMMIT**. If anyone votes No, it chooses **ABORT**.
2. The coordinator forces that decision to its log **before** sending it. Once the record is stable, the decision cannot change. If the coordinator restarts, it can read and send the same decision again.
3. Each participant carries out the decision locally and replies **Done**.

![The coordinator and participants exchange four messages in the commit case](assets/two-phase-commit-message-flow.png)

*Read top to bottom. The stack on the right represents all participants. In the abort case, a No vote leads to Abort in place of Commit.*

**Message cost.** In a failure-free run, three message stages deliver the decision: request, vote, and decision. Done is a fourth stage used for bookkeeping. The coordinator can batch Done messages for cleanup, and they do not delay delivery of the decision.

### Why a prepared site can get stuck

Before voting Prepared, a participant can refuse and abort its work. After it votes Prepared, it enters the **uncertainty period**, which ends when it learns the decision.

Suppose B has voted Prepared and hears nothing. A might have voted No, in which case the decision is ABORT. Or A might already have received COMMIT. B's local `READY` record looks the same in both cases. If it guessed, it could do the opposite of A. It has to wait or find a site that knows the outcome.

## Two-phase commit recovery

### A participant restarts

The participant reads its log. **Redo** means applying committed changes again if needed. **Undo** means reversing tentative changes that will not be kept.

| What the log contains | What the participant does |
|---|---|
| `COMMIT T` | Redo the updates as needed. |
| `ABORT T` | Undo the updates as needed. |
| `READY T` and no final decision | Ask the coordinator for the outcome, then redo or undo as directed. |
| No commit-control record for `T` | It did not vote Prepared. Undo its tentative work. |

### The coordinator becomes unreachable

A participant that is waiting can ask other participating sites what they recorded.

| What a reachable site knows | What follows |
|---|---|
| It has `COMMIT T` | The transaction must commit. Spread the established decision. |
| It has `ABORT T` | The transaction must abort. Spread the established decision. |
| It never prepared and can refuse to prepare | The coordinator could not have obtained all YES votes. That site can refuse, so the transaction can abort. |
| Every reachable site reports only `READY T` | The sites still cannot tell which decision was made. They may have to wait for the coordinator to recover. |

The last case is the **blocking problem**. A site can be running normally and still be unable to finish the transaction.

### The network splits

A **network partition** divides the sites into groups that cannot communicate with one another. If the coordinator and all participants are in the same group, 2PC can run normally. Otherwise:

- Participants that cannot reach the coordinator use the coordinator-failure rules above. If they find only READY records, they may still have to wait.
- The coordinator treats unreachable participants as failed for communication purposes and follows the ordinary protocol. It can decide to abort while still missing a required vote. If it has already recorded a decision, it must keep that decision.

### Recovery and locks

A transaction is **in doubt** at a recovering site if the log contains `READY T` but neither a COMMIT nor an ABORT record. The site must contact other sites to find out what happened. In the meantime, another transaction must not read or overwrite data that still needs protection.

The recovery method saves `READY T, L`, where `L` lists the locks held for `T` when the record was written. The method allows the site to omit read locks from that list. The recovering site reacquires the recorded locks before accepting new work. Work on other data can then proceed while the site learns and applies the final decision for `T`.

### What commit protocols cannot guarantee

- **Freedom from blocking under every communication failure.** A communication failure can make a participant wait in any atomic commit protocol.
- **Independent recovery in every case.** Independent recovery would let a restarted site decide from its local information alone. A site with only a READY record may need information from another site, so a commit protocol cannot always guarantee this.

## Three-phase commit

### Why add PRECOMMIT?

In 2PC, a participant that voted Prepared knows only that **it** is ready. **Three-phase commit (3PC)** adds **PRECOMMIT** after the coordinator learns that **everyone** is ready. Participants save this information before acknowledging it. The final COMMIT follows that extra exchange.

If the coordinator fails, its replacement can inspect the survivors' logs. Finding a PRECOMMIT record at an eligible survivor tells it to continue the commit path. If all eligible survivors are still uncertain, the replacement can abort under the failure assumptions below when it can rule out an earlier commit.

### The three phases

| Phase | Coordinator | Participants |
|---|---|---|
| **1. Vote** | Sends Request-to-Prepare as in 2PC. Aborts if a participant votes No or if it times out before obtaining all Prepared votes. | Save their work and vote Prepared, or reply No. |
| **2. Precommit** | After all Prepared votes, forces `PRECOMMIT T` and sends PRECOMMIT. If the preliminary decision is abort, records and sends ABORT instead. | Record the message. On PRECOMMIT they now know all sites voted YES and acknowledge it. On ABORT they undo their work. |
| **3. Commit** | When the required acknowledgements arrive, forces `COMMIT T` and sends COMMIT. | Finish their local work using that decision. |

```text
Coordinator                     Participants
    ───── Request-to-Prepare ────────▶
    ◀────────── Prepared ─────────────
    ─────────── PRECOMMIT ───────────▶
    ◀──────── Acknowledge ────────────
    ──────────── COMMIT ─────────────▶
```

### When missing acknowledgements can be tolerated

The bounded-failure version of 3PC assumes no network partition, at most $K$ site failures, and at least $K+1$ operational sites. Here $K$ is the number of failures the system is designed to tolerate. Before sending COMMIT, the coordinator holds a durable PRECOMMIT record and has received $K$ acknowledgements from other sites that also recorded it. These $K+1$ records are on distinct sites. Additional witnesses can hold the record if there are too few participants.

If $n$ is the total site count and $K+1>n/2$, a majority knows the preliminary decision. If the failure bound is exceeded, the protocol may block. A timeout alone does not justify skipping acknowledgements outside the failure assumptions.

### A participant restarts

| What the log contains | Recovery action |
|---|---|
| `COMMIT T` | Redo as needed. |
| `ABORT T` | Undo as needed. |
| `READY T` or `PRECOMMIT T`, with no final decision | Ask the coordinator for the current outcome or stage. Apply COMMIT or ABORT if settled. If the protocol is still in PRECOMMIT, resume there, recording or acknowledging it as required. |
| No `READY T` and no final decision | Undo the local changes and record ABORT. |

### The coordinator fails

A participant that voted Prepared and times out waiting for PRECOMMIT or COMMIT uses the **termination protocol**. The active sites choose a replacement coordinator. It asks each site for its status from the log: committed, aborted, precommitted, ready, or not ready. A site that failed and just recovered does not use an old PRECOMMIT record as evidence when reporting its status in this election.

The replacement applies the following rules in order:

1. **A final decision is known.** If a site reports COMMIT, finish commit. If a site reports ABORT, finish abort.
2. **No final decision, but an eligible survivor reports PRECOMMIT.** Send PRECOMMIT to sites that are still uncertain and resume from that phase.
3. **The live sites are all uncertain.** Abort if enough sites have reported under the failure model to rule out a prior COMMIT. If the required survivors cannot be reached, the reasoning for abort no longer holds.

3PC reduces some blocking caused by coordinator crashes, at the cost of another exchange, more log records, and more involved recovery. Its progress guarantee depends on the communication and failure assumptions.

## Global and local execution plans

The **global plan** decides where filters, joins and other operations run and which intermediate data crosses the network. A **local plan** decides how one site performs its assigned work, for example using an index lookup, a scan, or a hash join.

**Question.** Site 0 receives a query. Site 1 stores Person, site 2 stores Car, and site 3 stores Home. Find car and home address information for each person earning more than $100,000. All three relations contain SSN.

**Solution.**

1. **Filter at site 1.** Site 0 sends the salary condition to site 1. Site 1 scans or uses a salary index, projects the eligible SSNs, and returns them to site 0.
2. **Fetch matching details.** Site 0 sends the eligible SSNs to sites 2 and 3. Each filters its own relation by SSN, projects the requested details, and returns the matched rows with their join keys. These two requests can run in parallel.
3. **Join at site 0.** Site 0 joins the returned rows on SSN and outputs the result. It can build a hash table on one side or use another local join strategy.

```text
Site 0 ── salary filter ─→ Site 1 ── eligible SSNs ─→ Site 0
Site 0 ── eligible SSNs ─→ Site 2 ── car rows ───────→ Site 0
Site 0 ── eligible SSNs ─→ Site 3 ── home rows ──────→ Site 0
Site 0 joins car and home rows on SSN
```

**Result.** Filter and project at the data sites, then join at site 0. Counting each request and each reply as one message gives **six logical messages** for this plan.

## Serializability and concurrency control

A schedule is **serializable** if the interleaved execution has the effect of some order in which the transactions run one at a time. For conflict serializability, draw one node per transaction and an edge $T_i\to T_j$ when $T_i$ does an operation before $T_j$ on the same item and at least one operation writes it. An acyclic graph has a topological order that gives an equivalent serial order. The graph for a distributed transaction includes conflicts across all sites.

**Example.** If both transactions read the original value of X and then both write a new value, $r_1(X)$ before $w_2(X)$ gives $T_1\to T_2$, while $r_2(X)$ before $w_1(X)$ gives $T_2\to T_1$. The cycle exposes the risk of a lost update.

| Method | How it enforces a serial order |
|---|---|
| Two-phase locking | Acquire locks in a growing phase. Once a transaction releases its first lock, it acquires no more. Conflicting operations wait. Strict 2PL keeps exclusive locks until commit or abort. |
| Timestamp ordering | Process conflicting operations in transaction timestamp order. Abort and retry an operation's transaction if it would violate that order under the basic protocol. |
| Optimistic validation | Let transactions work on tentative results, then check for conflicts at validation before publishing writes. Restart a failed validation. |

**Connection to atomic commit.** Concurrency control orders transactions that overlap. Atomic commit gives all participants in one transaction the same final decision. A participant that votes Prepared in 2PC keeps the locks its recovery protocol needs until it can apply that decision.

**Connection to consensus.** Consensus chooses one proposed value despite failures under its model. An atomic commit decision additionally requires every participant's willingness to commit. Paxos agreement is described in the [leader election and consensus chapter](../05_Wave_Traversal_and_Leader_Election/Message%20Passing%2C%20Traversal%2C%20and%20Leader%20Election.md#paxos).

## Course material

[Distributed Commit Protocols lecture PDF](sources/01_Distributed_Commit_Protocols.pdf) · [Original PowerPoint](sources/01_Distributed_Commit_Protocols.pptx)
