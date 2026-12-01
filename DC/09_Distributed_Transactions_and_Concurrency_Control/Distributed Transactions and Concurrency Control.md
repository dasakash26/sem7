# 9. Distributed transactions and concurrency control

Suppose a transfer debits an account at site A and credits an account at site B. The sites must decide together whether the transfer takes effect. Other transactions must also see a valid sequence of balance changes. A **distributed transaction** is one logical transaction whose operations execute at multiple sites.

| ACID property | What it means for the transfer |
|---|---|
| Atomicity | Both debit and credit take effect, or both are undone. |
| Consistency | A valid initial state moves to a valid state, preserving rules such as the total balance. |
| Isolation | Concurrent operations observe effects allowed by the isolation level. Serializable isolation is equivalent to some serial order. |
| Durability | A committed transfer survives failures covered by the recovery model. |

## Transaction-management framework and architecture

The transaction manager at the originating site coordinates the logical transaction and sends operations to participating sites. A distributed query planner chooses where relational operators run. The commit coordinator collects votes and distributes the outcome. The **local transaction managers** execute operations at the participating sites. Each site's **scheduler** handles concurrent accesses and its **recovery manager** maintains a durable log. A communication layer sends operations, votes, and decisions. **Two-phase commit** (2PC) coordinates the outcome. **Two-phase locking** (2PL) constrains concurrent access.

## At a glance

| Focus | Core idea | Key distinction |
|---|---|---|
| [**Atomic commit**](#two-phase-commit) | Participants obey one durable commit/abort decision. | A prepared YES voter may block; timeout alone cannot imply abort. |
| [**3PC**](#three-phase-commit) | Spread PRECOMMIT before the final decision. | Nonblocking needs stronger timing and failure assumptions. |
| [**Serializability**](#schedules-and-conflicts) | Conflicting operations determine the precedence graph. | An acyclic conflict graph yields conflict serializability. |
| [**2PL**](#two-phase-locking) | Acquire during growth, release during shrinking. | Two-phase locking and two-phase commit solve different problems. |
| [**Timestamp rules**](#timestamp-ordering-concurrency-control) | Enforce the declared transaction timestamp order. | Check read/write timestamps and the obsolete-write convention. |

### Where coordination is placed

| Architecture | Organization | Consequence |
|---|---|---|
| Central coordinator or scheduler | One service orders a transaction's commit or conflicting operations. | Simpler coordination; availability and load depend on that service or its replicas. |
| Data-partitioned sites | Each site stores part of the data and schedules its local operations. | Cross-site transactions require a compatible global serialization and commit outcome. |
| Replicated data | Multiple sites store a logical item; a designated primary or coordinated replica protocol orders updates. | Replica consistency and failure recovery must be coordinated with transaction atomicity. |

A transaction may use a central commit coordinator while locking remains distributed. Placement of data, scheduling and commit decisions are separate architectural choices. For a transfer, the participants may tentatively update their own records under local recovery protection, then publish a compatible outcome through atomic commit.

## Global and local execution plan

**Question.** A query at site 0 asks for car and home information for every person with salary above 100000. The following relations are distributed across sites. Propose a global execution plan, distinguish the local plans and explain how data movement can be reduced.

- `Person(SSN, Name, Profession, Salary)` at site 1
- `Car(Name, Make, Year, SSN)` at site 2
- `Home(Address, Rooms, SSN)` at site 3
- Query submitted at site 0

**Solution.** Push the salary test and projections to the sites holding the data.

1. Site 0 sends selection/projection to site 1:
   `SELECT SSN,Name FROM Person WHERE Salary > 100000`.
2. Site 1 returns qualifying (SSN,Name) values.
3. Send qualifying SSNs to sites 2 and 3, preferably batched.
4. Site 2 filters car rows by the qualifying SSNs and projects the requested fields.
5. Site 3 does the same for home rows.
6. Ship reduced results to site 0, or ship the smaller relation to one join site.
7. Join on SSN and format the result. If qualifying people must appear even when they have no car or home row, use left joins from the qualifying Person rows.

The global plan chooses sites, operation placement, join order, and data movement. Each local plan chooses scans or indexes, join implementation, buffering, and local locking. Shipping only qualifying join keys to filter remote relations is the semijoin idea.

~~~text
Site 0 -> Site 1   Select salary > 100000, project SSN and name
Site 1 -> Site 0   Qualifying SSN, name
Site 0 -> Site 2   Qualifying SSNs, requested car fields
Site 0 -> Site 3   Qualifying SSNs, requested home fields
Sites 2/3 -> Site 0   Matching rows with SSN for the join
Site 0 -> caller  Joined result
~~~

**Result.** Filter/project at the data sites and exchange qualifying keys and matching rows before the final join. This plan describes read-query traffic. If a transaction also changes data, PREPARE, vote and decision messages form a separate commit protocol.

## Atomic commit and logging

Each participant must force enough information to stable log before sending a vote/decision that another site will rely on. Typical records:

- `START T`
- update before/after information as required by recovery design
- `READY/PREPARED T`
- `COMMIT T` or `ABORT T`
- `END T`

The write-ahead logging rule forces relevant log records before dirty data pages and forces the commit decision before reporting success.

## Two-phase commit

![Two-phase commit: vote first, then one durable decision](assets/two-phase-commit.svg)

*A YES voter is prepared and may have to wait for the durable decision. Two-phase commit provides atomic commit, not serializable scheduling.


### Phase 1 - prepare/vote

1. Coordinator writes `START-2PC` and sends `PREPARE(T)` to all participants.
2. Each participant checks whether it can commit.
3. If yes, it force-writes `READY(T)` and replies `YES`; it must retain locks/resources and cannot unilaterally abort.
4. If no, it writes `ABORT(T)`, undoes as necessary, and replies `NO`.

### Phase 2 - decision

- If every vote is YES, coordinator force-writes `COMMIT(T)` and sends `COMMIT` to all.
- If a participant votes NO or a vote is missing when the coordinator decides to abort, the coordinator durably records ABORT(T) before sending ABORT in this basic logging protocol.
- Participants force-write the received decision, commit/undo, release locks, and acknowledge.
- Coordinator writes `END(T)` after acknowledgements according to the implementation.

Atomicity comes from the rule that a YES voter enters a prepared state and obeys the single durable coordinator decision. Votes, decisions, and acknowledgements carry the transaction identifier so retries can be handled without applying an update twice.

### Recovery and blocking

| Failure point | Durable information | Recovery action |
|---|---|---|
| Participant fails without preparing | Participant has no `READY` record. | The coordinator can abort if it did not receive YES. The unprepared participant can undo local work. |
| Participant fails after preparing | Participant has `READY`; it may have voted YES. | Recover its prepared state and learn the decision. It cannot unilaterally abort. |
| Coordinator fails after all YES votes but before logging COMMIT | No durable commit decision exists in the basic protocol. | On recovery it can record and communicate ABORT. Prepared sites may have to wait until the coordinator recovers. |
| Coordinator fails after logging COMMIT | The durable decision is COMMIT. | Resend COMMIT until participants acknowledge. Reapplying a decision message must be safe. |
| A partition separates prepared sites from the decision | READY gives no evidence of the final decision. | Sites can remain blocked even while holding locks. |

A prepared site cannot use a timeout as its decision. It may be in an execution where the coordinator has already committed, or one where another participant voted NO. A reachable participant that knows the decision can relay it. If everyone reachable knows only that they are prepared, the uncertainty remains. A crash that preserves the stable logs can be handled by recovery and retransmission. A permanent partition or permanent loss of the only durable decision record can prevent basic 2PC from completing safely. The protocol also assumes participants follow it. Consensus-backed commit protocols can replicate decision state under additional fault assumptions. [Gray and Lamport on transaction commit](https://arxiv.org/abs/cs/0408036)

### Message cost and uncertainty

For $n$ participants and a separate coordinator, basic successful 2PC uses $n$ PREPARE requests, $n$ votes, $n$ decisions, and $n$ acknowledgements: $4n$ messages. Excluding final bookkeeping acknowledgements gives $3n$. With equal one-way delay $d$, simultaneous sends, and negligible processing/logging time, participants learn the outcome after about $3d$. The coordinator can choose COMMIT after votes arrive at about $2d$, but it must durably log the decision before announcing it. Real latency includes forced log writes and the slowest participant.

A participant's **uncertainty period** starts when it votes YES and ends when it learns the final outcome. Before YES it can refuse and abort; after YES it has promised to obey a decision that may already exist elsewhere. DONE/ACK messages let the coordinator finish cleanup and forget the transaction; they do not create the commit decision and may be batched.

### Learning a decision from other participants

A prepared participant can run a termination inquiry when its coordinator is unavailable:

| Reachable participant's durable state | Safe conclusion |
|---|---|
| COMMIT | Commit; relay the established decision. |
| ABORT | Abort; relay the established decision. |
| Not prepared and able to refuse preparation | It can vote NO/abort, ruling out a valid all-YES commit. Coordinate that refusal so a delayed PREPARE cannot later turn it into YES. |
| Every reachable participant is only READY | Remain uncertain; an unreachable site may know the decision. |

A missing reply is not the same as evidence that a participant never prepared. During recovery under strict locking, restore the locks needed to protect an in-doubt transaction before admitting conflicting new work. Logging the held lock set with READY can support this restoration. Unrelated transactions may then proceed while decision recovery continues.

### Worked recovery decision

**Question.** A coordinator and three participants use basic 2PC. All three force READY and vote YES. The coordinator force-writes COMMIT, delivers COMMIT only to $P_1$, then crashes. $P_2$ can reach $P_1$; $P_3$ is isolated from both. What may each participant do?

**Solution.** $P_1$ records and applies COMMIT. $P_2$ obtains the durable decision from $P_1$ and can commit. $P_3$ knows only its own READY state; its timeout supplies no evidence about the outcome. When contact resumes, it obtains COMMIT and applies it.

**Result.** $P_1$ and $P_2$ can commit while $P_3$ remains prepared and blocked. Atomic commit requires compatible outcomes; it does not require simultaneous completion at every site.

## Three-phase commit

Two-phase commit combines learning that everyone is ready with the final decision. **Three-phase commit (3PC)** inserts a durable **PRECOMMIT** state between voting and committing. It spreads evidence that all participants voted YES before anyone commits, enabling a replacement coordinator to finish some runs that would block in 2PC.

### Assumptions and normal execution

The nonblocking argument requires bounded communication/processing delays, suitable crash detection, no network partition, and enough operational sites to retain the required protocol state. Participants are non-Byzantine: they follow the protocol and recover using stable storage. These assumptions are stronger than those required for 2PC safety.

```text
Coordinator                       Every participant
    | ----- CAN-COMMIT / PREPARE ------> |
    | <------------ YES / NO ----------- |  READY after durable YES
    | ----------- PRECOMMIT ----------> |
    | <------------- ACK -------------- |  durably PRECOMMITTED
    | ------------- COMMIT -----------> |  COMMITTED
```

1. **Vote:** collect YES/NO as in 2PC. A NO, or a missing vote before proceeding, permits the coordinator to abort.
2. **Precommit:** after all YES votes, force PRECOMMIT and distribute it. Participants force their PRECOMMIT records before acknowledging. PRECOMMIT means all votes were YES; it is still distinct from applying the final COMMIT.
3. **Commit:** after the required precommit acknowledgements, force COMMIT and distribute the decision. Participants log it, finish local recovery actions, and release resources.

The simple all-participant version waits for every precommit acknowledgement in the failure-free run. The bounded-failure variant permits progress after enough sites hold PRECOMMIT. If at most $K$ sites may fail, $K+1$ distinct holders ensure at least one survives: the coordinator's durable copy plus $K$ participant acknowledgements is one way to reach that count. If too few participants exist, additional witnesses can retain the state. Do not confuse $K$ extra copies with $K$ total copies.

### Coordinator failure and participant recovery

Surviving sites elect one replacement coordinator and collect states under the same failure assumptions:

| Reported state | Action |
|---|---|
| A final COMMIT or ABORT is known | Propagate that established outcome. A correct execution cannot contain both. |
| No final decision, but an operational site knows PRECOMMIT | Bring READY sites into PRECOMMIT, obtain the required acknowledgements, and finish commit. |
| All operational participants remain READY, with no PRECOMMIT evidence | The termination protocol may abort only when its timing, membership, and survivor guarantees rule out an unseen commit. |

A returning site with COMMIT redoes as needed; one with ABORT undoes as needed. READY or PRECOMMIT without a final decision requires learning the current outcome and rejoining the termination protocol. A stale PRECOMMIT log from a recovered process alone must not override the outcome selected by the surviving group. Recovery is not an independent timeout-based decision.

### Worked 3PC termination

**Question.** Three participants voted YES. $P_1$ and $P_2$ recorded PRECOMMIT, $P_3$ remains READY, and the coordinator fails before sending COMMIT. Assuming the stated 3PC failure conditions hold and all three participants are reachable, how does a replacement finish?

**Solution.** It gathers states and finds PRECOMMIT evidence. It sends PRECOMMIT to $P_3$, which logs it and acknowledges. Once the required acknowledgements are present, the coordinator logs and sends COMMIT.

**Result.** All three commit through a coordinated termination protocol. If instead every valid survivor were only READY and the protocol's guarantees excluded an unseen commit, the group could abort.

### Costs and limits

For $n$ participants and a separate coordinator, the displayed successful exchange has $5n$ messages before optional final commit acknowledgements: prepare, vote, precommit, acknowledgement, commit. This is five one-way message stages rather than 2PC's three stages through decision delivery, plus extra durable logging.

| Property | 2PC | 3PC |
|---|---|---|
| Intermediate promise | READY | READY, then PRECOMMIT |
| Coordinator failure | All reachable sites may be READY and block. | Extra state can allow termination under stronger assumptions. |
| Network partition | Preserves atomicity by allowing prepared sites to block. | Basic timeout-driven nonblocking reasoning is invalid; additional protection may require blocking. |
| Main cost | Fewer stages and logs | More stages, logs, and recovery complexity |

No protocol can both preserve atomic commit and guarantee progress under arbitrary communication failure. Likewise, a recovering participant cannot always decide from its local log alone: READY is compatible with different decisions elsewhere. The extra 3PC phase improves progress only inside its failure model; it does not make an asynchronous partition disappear.

## Schedules and conflicts

Operations conflict when they are from different transactions, access the same item, and at least one is a write:

- `R1(X)` and `W2(X)` conflict.
- `W1(X)` and `R2(X)` conflict.
- `W1(X)` and `W2(X)` conflict.
- Two reads do not conflict.

An execution schedule interleaves transaction operations while preserving each transaction’s program order. A serial schedule completes one transaction before beginning the next. A schedule is conflict-serializable exactly when its precedence graph is acyclic. Add edge $T_i\to T_j$ when a conflicting operation of $T_i$ occurs before the one of $T_j$. A topological sort gives an equivalent serial order.

**Question.** For `W1(X), R2(X), W2(Y), R1(Y)`, construct the precedence graph and test conflict serializability. Let X and Y be at different sites. Is acyclicity at each local site sufficient?

**Solution.** The write/read conflict on X gives $T_1\to T_2$. The write/read conflict on Y gives $T_2\to T_1$. Each site's local graph contains only one direction, but their union contains a cycle.

**Result.** The schedule is **not conflict-serializable**. Local acyclicity alone does not establish global serializability. A precedence edge orders conflicting operations; a wait-for edge represents a current block. The graphs answer different questions.

## Two-phase locking

Every transaction has:

- **Growing phase:** acquire/upgrade locks; release none.
- **Shrinking phase:** release/downgrade locks; acquire no new lock.

Strict 2PL holds all exclusive locks until commit/abort. Rigorous 2PL holds all locks until commit/abort. These stricter forms simplify recovery and avoid cascading aborts.

### Why 2PL is sufficient for conflict serializability

Define a transaction's lock point as the instant it acquires its final lock. If $T_i$ has a conflicting operation before $T_j$, the required lock held by $T_i$ must be released before $T_j$ acquires its conflicting lock. Under 2PL, $T_i$'s lock point is before that release, while $T_j$'s lock point is after its acquisition. Thus every precedence edge follows lock-point order. A cycle would require a lock point to precede itself, impossible.

### Why 2PL is not necessary

The serial schedule

```text
T1: lock X; W1(X); unlock X; lock Y; W1(Y); unlock Y
T2: lock X; W2(X); unlock X
```

is serial/serializable because all $T_1$ operations precede $T_2$, but $T_1$ acquires `Y` after releasing `X`, violating 2PL. Therefore 2PL is sufficient, not necessary.

### Distributed 2PL

Locks are held by data-owning sites or a distributed lock manager. A transaction may wait across sites, creating distributed deadlock; detection/timeout/prevention is needed. Under distributed 2PL, acquisitions at all sites belong to one growing phase. With strict 2PL and 2PC, each prepared participant retains its exclusive locks until it learns and applies the final decision. This prevents other transactions using the same locking protocol from reading uncommitted writes. It also extends blocking when the decision is delayed.

## Timestamp-ordering concurrency control

Assign each transaction timestamp $TS(T)$. Each item $X$ maintains:

- $readTS(X)$: largest timestamp of a successful reader
- $writeTS(X)$: largest timestamp of a successful writer

Basic rules:

- `read_T(X)` is rejected/aborted if $TS(T)<writeTS(X)$; otherwise read and set $readTS(X)\gets\max(readTS(X),TS(T))$.
- `write_T(X)` is rejected/aborted if $TS(T)<readTS(X)$ or, in the basic rule, if $TS(T)<writeTS(X)$; otherwise write and update $writeTS$.

Thomas's write rule still aborts the write if $TS(T)<readTS(X)$. If that check passes but $TS(T)<writeTS(X)$, it can skip this obsolete write because a newer value is already installed.

### Applying timestamp rules

**Question.** Initially $readTS(X)=writeTS(X)=0$. In order, $T_{20}$ reads X, $T_{10}$ attempts to write X, $T_{30}$ writes X, and $T_{25}$ attempts to read X. Subscripts are transaction timestamps. Apply basic timestamp ordering. Separately, suppose $readTS(X)=10$, $writeTS(X)=30$ and $T_{20}$ attempts a write: compare basic ordering with Thomas's rule.

**Solution.** Test an operation before changing metadata. An aborted operation does not advance either timestamp.

| Operation | Test and action | $readTS(X)$ | $writeTS(X)$ |
|---|---|---:|---:|
| $R_{20}(X)$ | $20\ge0$: allow and record reader | 20 | 0 |
| $W_{10}(X)$ | $10<20$: abort older writer | 20 | 0 |
| $W_{30}(X)$ | $30\ge20$ and $30\ge0$: allow | 20 | 30 |
| $R_{25}(X)$ | $25<30$: abort reader of a too-new value | 20 | 30 |

In the separate case, $20\ge10$ passes the reader test but $20<30$ makes the write obsolete. Basic ordering aborts; Thomas's rule ignores that write and leaves the metadata unchanged.

**Result.** In the first trace, $T_{10}$ and $T_{25}$ abort. Thomas's rule changes the handling of an obsolete write only after the reader test passes; it does not allow an older write to invalidate a newer reader.

## Optimistic concurrency control

Assume conflicts are rare. A transaction has:

1. **Read/execution phase:** read database, buffer writes privately.
2. **Validation phase:** test whether committing would violate serializability with overlapping transactions.
3. **Write phase:** if valid, install writes atomically; otherwise abort/restart.

Validation commonly compares read/write sets and transaction phase times. It works well for low contention and read-heavy workloads; under high contention it wastes work through repeated aborts.

For example, if $T_1$ reads $X$ and $T_2$ commits a change to $X$ before $T_1$ validates, a validation policy that orders $T_1$ after $T_2$ must reject $T_1$'s stale read. Distributed OCC needs coordinated global validation and atomic commit. Passing local validation at every site independently is insufficient if the combined global dependency graph can cycle. [Kung and Robinson, original OCC paper](https://www.eecs.harvard.edu/~htk/publication/1981-tods-kung-robinson.pdf)

### A conservative optimistic validation rule

For a simple serial-validation scheme that reads committed database versions and buffers its writes privately, let $RS(T)$ and $WS(T)$ denote the items read and written by transaction T. Serialize validation and write installation so a transaction cannot validate against a state that changes before its buffered writes are installed. A sufficient conservative test is

$$WS(U)\cap RS(T)=\varnothing$$

for every transaction U that committed after T began its read phase and before T validates. An intersection means T may have read a value invalidated by U. The system aborts T rather than committing that stale execution. More permissive OCC protocols distinguish additional overlap cases; this simple test explains one valid approach rather than every implementation.

**Question.** T reads X and buffers a write to Y. During T's read phase, U commits a write to X. Apply the test, then reconsider if U had written only unrelated Z.

**Solution.** With $RS(T)=\{X\}$ and $WS(U)=\{X\}$, the intersection is $\{X\}$, so T fails validation and restarts. If $WS(U)=\{Z\}$, the intersection is empty; this conflict does not prevent validation. Other concurrent transactions must also pass the test.

**Result.** A conflicting update to X causes a restart; a write only to Z does not. In a distributed transaction, all sites must support one compatible validation/serialization decision and atomic outcome. Independent local checks are insufficient.

## Concurrency-control comparison

| Method | Waits? | Deadlock? | Main cost |
|---|---|---|---|
| 2PL | Yes | Possible | Lock messages, blocking, deadlock handling |
| Timestamp ordering | Usually abort rather than wait | No lock deadlock | Restarts and timestamp/version metadata |
| Optimistic | Read phase avoids lock waits | Depends on validation and commit implementation | Validation and wasted work on abort |
| Serialization graph testing | Depends | Can detect cycles directly | Maintaining distributed dependency graph |

## Agreement vs atomic commit

Consensus chooses one value despite failures under a stated fault/timing model. Atomic commit has validity tied to transaction votes: a NO must force abort, and commit requires the required YES votes. Basic 2PC relies on a single coordinator log and can block; a consensus-backed replicated coordinator can make the decision service more available, but the transaction vote constraints still apply.

### Consensus properties

Consensus requires:

- **Agreement:** no two correct processes decide different values.
- **Validity:** the decided value satisfies the proposal validity rule.
- **Termination:** every correct process eventually decides under the model's progress assumptions.

Crash-tolerant practical protocols divide time into numbered ballots/terms, use a leader/proposer, and require votes from an intersecting majority. In Paxos, the proposer first gathers promises from a quorum of acceptors. It must use the value attached to the highest-numbered accepted proposal reported by that quorum, if any. It then asks acceptors to accept the new proposal. A quorum of acceptances chooses the value. Intersecting quorums and the rule for carrying forward an accepted value preserve agreement. Multi-Paxos repeats agreement across log positions. [Lamport, Paxos Made Simple](https://systems.cs.columbia.edu/ds2-class/papers/lamport-paxos.pdf) Pure asynchronous deterministic consensus cannot guarantee termination with even one crash, so practical protocols assume timeouts/eventual synchrony for leader progress while preserving safety during arbitrary delay.

## Course material

Supplied lecture deck: [Distributed commit protocols](sources/01_Distributed_Commit_Protocols.pptx).

This chapter follows the transaction and concurrency-control blocks on [syllabus slide 41](../01_Fundamental_Concepts/sources/01_Introduction-DC.pdf#page=41). See the [past-question index](../00_Course_Guide/PYQ_TOPIC_INDEX.md) for the distributed query plan, commit recovery, and serializability questions.
