## Two-Phase Commit and the In-Doubt Window

### Advance Organizer

**Where you are.** You can split data into partitions (shards) on different machines. This unit handles one operation that must change **two partitions at once**.

**Refreshers**

- **Logs, replay, atomicity (ch00.it05):** a node records changes in a durable log, and after a crash it applies only the transactions that have a commit record.
- **Lost update (ch00.it06):** two interleaved read-then-write operations can silently erase one another's result.
- **Consensus (ch06.it01):** nodes must agree on one valid value (safety) and eventually decide (termination).
- **Key ranges versus hashes (ch08.it01):** the partitioning rule decides which shard owns each key, so two related keys can live on different machines.

**The problem.** Shard A owns keys `a–m`, and shard B owns keys `n–z`. You want to move 100 from `alice` (on A, balance 150) to `zed` (on B, balance 50).

Suppose the client sends "subtract 100" to A and then "add 100" to B. If the client crashes between those two messages, 100 disappears. If B refuses, perhaps because its disk is full, A has already subtracted. We need **all-or-nothing**: both changes happen, or neither does.

> [!question] Entry Prediction  
> A referee process asks both shards, "Can you do your half?" Both answer **yes**. Then the referee goes silent. B waits 30 seconds and cannot reach anyone.
>
> What may B safely do?
>
> 1. Cancel its half and move on.
> 2. Apply its half, since everyone probably agreed.
> 3. Keep waiting.
>
> Choose one, and write down the reason.

> [!check]- Answer & Why  
> **3, keep waiting.** The referee may have decided "go" and already told A, in which case cancelling at B splits the transfer. The referee may also have decided "cancel", in which case applying at B splits it the other way. B's silence-filled view looks the same in both cases, so neither action is safe. The rest of this unit makes that argument precise.

---

### Concrete-to-Abstract Model

#### Three new ideas

**1. Coordinator and participants.** The **coordinator** is the referee: one process that collects answers and announces one outcome. The **participants** are the shards that hold the data being changed, here A and B. The two possible outcomes are **commit** (make the change) and **abort** (discard it).

**2. A prepare vote is a durable promise.** Before B answers yes, it writes the pending change and a `PREPARED` record to its log and calls fsync. It also keeps a **lock** on `zed`, which is a marker that makes other transactions wait before touching that key. A yes vote means:

> "I can still commit this after a crash, and I will not abort it on my own."

**3. In-doubt (blocked) state.** A participant that has voted yes but has not learned the outcome is **in doubt**. If it has no way to learn the outcome, it is **blocked**: it waits and keeps its locks.

The full protocol is called **two-phase commit (2PC)**. Phase 1 collects votes. Phase 2 announces the decision.

#### The successful run

`ACK` means "acknowledgement: I received it and have recorded it." The message numbers are reused in every trace below.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as Shard A (alice)
    participant B as Shard B (zed)
    Note over C: log BEGIN T with members A and B
    C->>A: 1. PREPARE T
    Note over A: fsync new value 50 and PREPARED, lock alice
    C->>B: 2. PREPARE T
    Note over B: fsync new value 150 and PREPARED, lock zed
    A-->>C: 3. YES
    B-->>C: 4. YES
    Note over C: fsync COMMIT T. The decision now exists
    C->>A: 5. COMMIT T
    Note over A: log COMMIT, apply, unlock
    C->>B: 6. COMMIT T
    Note over B: log COMMIT, apply, unlock
    A-->>C: 7. ACK
    B-->>C: 8. ACK
```

The transaction is decided at **one instant**: when the coordinator's `COMMIT` record becomes durable. Before that instant it can still abort. After that instant it must commit, even if no participant has heard yet, and it may already tell the client "done".

The coordinator resends the decision until every participant sends an ACK. Receiving `COMMIT T` twice is harmless because the participant applies it only once (an idempotent operation).

#### The participant's states

```mermaid
stateDiagram-v2
    [*] --> WORKING
    WORKING --> ABORTED: votes NO or gives up waiting
    WORKING --> PREPARED: fsyncs PREPARED then sends YES
    PREPARED --> COMMITTED: learns COMMIT
    PREPARED --> ABORTED: learns ABORT
    note right of PREPARED: In doubt. A timeout alone never moves it out
```

`WORKING` means "has not voted". A participant in this state has promised nothing, so it may abort whenever it likes.

#### Recovery after a restart

| Who | What its log shows | What it must do |
| --- | --- | --- |
| Participant | No `PREPARED`, no outcome | Abort |
| Participant | `PREPARED`, no outcome | Lock the keys again and find out the outcome |
| Participant | `COMMIT` or `ABORT` | Apply or discard accordingly |
| Coordinator | `BEGIN` only | Log `ABORT` and send it |
| Coordinator | `COMMIT` or `ABORT` | Resend that decision |

The second row is new compared with ordinary replay. A `PREPARED` transaction is neither applied nor thrown away.

#### The invariants

An invariant is a statement that must hold in every reachable state. For one transaction and any participants $i$ and $j$:

$$
\text{committed}_i \Rightarrow \text{every participant voted yes}
$$

$$
\neg(\text{committed}_i \wedge \text{aborted}_j)
$$

In words: nobody commits without unanimous consent, and no two participants end with opposite outcomes. These are **safety** properties. 2PC keeps them by sometimes giving up **liveness**, meaning some participant may not finish for as long as a failure lasts.

This also connects to **Two Generals (ch01.it06)**. 2PC does not promise that both shards act by a deadline over a lossy network. It promises that they never reach opposite outcomes. If failures are repaired and retries eventually get through, everyone learns the decision.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example: the coordinator dies right after message 5

Assume the coordinator stays down for now.

| Step | What happens | Why |
| --- | --- | --- |
| 1 | A receives `COMMIT`, applies `alice = 50`, and unlocks | The coordinator's commit record was durable before it sent this |
| 2 | B times out, still `PREPARED` | Message 6 was never sent |
| 3 | B does **not** abort | A may have committed, and in this run it has |
| 4 | B asks A, "What happened to T?" | A participant can pass on a decision it has received |
| 5 | A answers "committed", so B applies `zed = 150` | A could only have learned that from a durable decision |

If B cannot reach A, then B stays blocked until it can reach A or the coordinator.

#### Worked Example: a crash after every message

In each row the coordinator crashes immediately after the event and stays down. Each receiver finishes its log write before anything else happens. All votes are yes.

| Coordinator crashes after | A | B | What A and B may decide | Coordinator's choice on recovery |
| --- | --- | --- | --- | --- |
| `BEGIN`, nothing sent | working | working | Each may abort | Abort |
| 1: PREPARE to A | prepared | working | B may abort. A aborts if it learns that from B, otherwise blocks | Abort |
| 2: PREPARE to B | prepared | prepared | **Both block** | Abort |
| 3: YES from A | prepared | prepared | **Both block** | Abort |
| 4: YES from B, decision not yet logged | prepared | prepared | **Both block** | **Abort** |
| `COMMIT` fsynced, nothing sent | prepared | prepared | **Both block** | **Commit** |
| 5: COMMIT to A | committed | prepared | B commits if it reaches A, otherwise blocks | Commit |
| 6: COMMIT to B | committed | committed | Both finished | Commit (resend is harmless) |
| 7 or 8: an ACK | committed | committed | Both finished | Commit (resend until both ACKs) |

Compare the two rows with bold recovery choices. **A and B see exactly the same thing in both**, yet the correct outcomes are opposite. These are indistinguishable executions, and they are why the block is unavoidable under these rules.

#### The decision rule as code

```python
def may_decide(my_state, reachable_peer_states):
    if my_state in ("committed", "aborted"):
        return my_state
    if my_state == "working":            # I have not voted
        return "abort"
    # From here on, my_state == "prepared"
    if "committed" in reachable_peer_states:
        return "commit"
    if "aborted" in reachable_peer_states:
        return "abort"
    if "working" in reachable_peer_states:
        return "abort"                   # peer must fsync ABORT first
    return "block"
```

The `"working"` case is safe because the coordinator cannot have logged `COMMIT` without that peer's yes. Once the peer durably records `ABORT`, it can never give one.

#### Faded Practice: the participant crashes

> [!question] Fill in the blanks  
> B fsyncs `PREPARED`, sends YES, and crashes. The coordinator logs `COMMIT`. A commits. Message 6 is lost because B is down. B then restarts.
>
> 1. B's log contains `______` and no outcome.
> 2. Ordinary replay would discard a transaction with no commit record. B must instead `______`.
> 3. Before serving requests for `zed`, B must `______`.
> 4. The coordinator is now down, but A is reachable. B should `______`.
> 5. In a different run, B crashed **before** fsyncing `PREPARED`. On restart it may `______`.

> [!check]- Answer & Why
>
> 1. **`PREPARED`** (with the pending value 150). This is the evidence of its promise.
> 2. **Keep it pending.** The missing commit record reflects what B has heard, not what was decided. Here the decision was commit, so discarding would lose zed's 100.
> 3. **Lock `zed` again.** Locks held in memory vanished with the process, but the obligation did not.
> 4. **Ask A, learn "committed", and apply 150.** This is the same reasoning as the first worked example.
> 5. **Abort.** It cannot have sent YES, because the rule is persist first and reply second.

#### Misconception 1: "I voted yes, but after a timeout I may abort"

**Why it is tempting:** a timeout often means "give up and clean up".

**Counterexample trace:**

1. A and B vote yes.
2. The coordinator logs `COMMIT`, and A applies `alice = 50`.
3. The message to B is delayed.
4. B times out and aborts, so `zed` stays at 50.

The total was 200 and is now 100. A committed while B aborted, which breaks the second invariant. A longer timeout only makes this less frequent, because a message can be delayed longer than any timeout you pick in an asynchronous network.

**Releasing only the lock is also unsafe.** B's pending value is `zed = 150`. If B unlocks, another transaction can read 50, add 20, and write 70. A late `COMMIT` then writes 150, and the deposit of 20 is lost. The correct balance was 170.

**Repair:** a timeout is a reason to **ask**, not permission to **decide**. It permits an abort only for a node that has not yet promised: a participant before its yes vote, or the coordinator before it logs a decision.

#### Misconception 2: "2PC survives a coordinator crash the way consensus survives a leader crash"

| Question | Consensus (Raft) | Two-phase commit |
| --- | --- | --- |
| Who holds the data? | Replicas of the same log | Partitions holding different data |
| What is needed to proceed? | A majority | Every yes vote to commit, plus a way to learn the decision |
| Where is a decision stored when it first counts? | On a majority | In the coordinator's log |
| Leader or coordinator crashes | A new leader is elected by a majority | Prepared participants may be stuck |

In Raft, any new electing majority overlaps the majority that stored a committed entry, and the election rules ensure the new leader has it. This needs a majority alive and enough timing stability to elect a leader.

In the basic 2PC described here, there may be **no overlap at all**. The only copy of the decision can be on the crashed coordinator's disk. Every participant can be healthy and connected and still be unable to finish.

A majority vote among participants does not help. A shard that lacks the funds cannot be outvoted by shards that have them.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using the words "because the protocol says so", explain why the coordinator may abort after timing out on a missing vote, but a participant that voted yes may not abort after timing out on a missing decision.

> [!check]- Answer & Why  
> The coordinator is the only one that creates the decision. If it has not yet logged `COMMIT`, then no node anywhere can have committed, so choosing abort contradicts nothing.
>
> A yes-voter does not create the decision. The coordinator may already have logged `COMMIT`, and another participant may have applied it. The voter cannot distinguish that run from one where nothing was decided, so aborting on its own risks opposite outcomes.
>
> A complete answer mentions **who can already have acted** and **what the waiting node is unable to observe**.

> [!question] 2. Apply it to a new system  
> An order updates three partitions: warehouse (W), payments (P), and loyalty points (L). The coordinator is down. W and P are prepared. What may W and P do in each case?
>
> - (a) L reports that it has committed.
> - (b) L reports that it never received `PREPARE`.
> - (c) L is unreachable.
> - (d) L reports that it is prepared.

> [!check]- Answer & Why
>
> - **(a) Commit.** L could only have committed after the coordinator logged `COMMIT`.
> - **(b) Abort, after L durably records `ABORT`.** The coordinator cannot have had all three yes votes, and the record ensures it never will.
> - **(c) Block.** L might have committed, aborted, or not voted. W and P cannot tell which.
> - **(d) Block.** All three are reachable and healthy, but the coordinator's log may hold either nothing or `COMMIT`.

> [!question] 3. Answer a hostile reviewer  
> The reviewer says: "In case (d), every participant is prepared, so none has committed. Aborting all three is therefore safe. Your design blocks for no reason." Refute this with a trace.

> [!check]- Answer & Why  
> The reviewer is right that no participant has committed, but wrong that no decision exists.
>
> 1. W, P, and L all vote yes.
> 2. The coordinator fsyncs `COMMIT` and tells the customer "order confirmed".
> 3. It crashes before sending any decision.
> 4. All three participants abort, following the reviewer's rule.
> 5. The coordinator recovers, reads `COMMIT`, and sends it.
>
> The customer holds a confirmation for an order that was discarded, and the protocol's durable decision contradicts every participant. You could instead make the coordinator abandon its own log, but that is a different protocol, and it would need its own safe way to establish which decision wins. Under 2PC as specified, blocking is the price of safety here.

---

### Retention Anchors

**Core primitives**

- **Coordinator:** creates the one decision.
- **Participant:** holds data and votes.
- **Yes vote:** a durable promise, written before it is sent.
- **In doubt:** voted yes, outcome unknown.

**Causal edges**

- Persist `PREPARED`, then send YES → the promise survives a crash.
- All yes votes, then a durable `COMMIT` record → the transaction is decided.
- Yes vote with no decision heard → no right to abort, so locks stay held.
- A peer that committed, aborted, or has not voted → the in-doubt node can finish.
- Every reachable peer only prepared, coordinator gone → blocked.

**Boundary conditions**

- **What this unit assumes:** crash-recovery faults, delayed or lost messages, durable logs that survive, and no Byzantine nodes.
- **Progress:** it requires failed nodes to recover and messages to get through eventually.
- **If the coordinator's log is destroyed:** all-prepared participants cannot safely finish by these rules. An operator who forces an outcome is taking a risk that the protocol does not cover.
- **If a node lies:** a coordinator sending `COMMIT` to A and `ABORT` to B defeats this protocol.
- **Scope:** 2PC supplies all-or-nothing outcomes. Isolation from other transactions comes from locking or another concurrency mechanism. A transaction confined to one partition can use that partition's local commit instead.
