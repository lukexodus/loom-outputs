## Replicated Commit Versus Sagas

### Advance Organizer

**Where this fits.** Your data is split across shards. Two-phase commit (2PC) can change two shards together, but it can leave participants stuck if the coordinator disappears. This unit compares two responses:

1. **Keep 2PC** and replicate every role in it.
2. **Drop the single cross-shard transaction** and run a chain of small ones, with a way to undo them. This is a *saga*.

**Three refreshers**

- **Retries without double effects:** give each request an ID, and durably record that ID together with its effect, so a repeat changes nothing.
- **Committed entries survive:** in Raft, a committed log entry is present in every later leader's log.
- **The in-doubt window:** a participant that has voted "yes" may neither commit nor abort on its own until it learns the decision.

**Words used here**

| Word | Plain meaning |
| --- | --- |
| **Atomicity** | All of the changes happen, or none do |
| **Isolation** | Other operations cannot see or act on half-done work |
| **Lock** | A mark on a record that makes conflicting operations wait |
| **Local transaction** | An all-or-nothing change inside one shard |
| **Consensus group** | The replicas of one shard or service, agreeing on one log (here with Raft) |

> [!question] Entry Prediction  
> Alice has 100 on shard A. Bob has 50 on shard B. You transfer 30.
>
> 1. Design S commits the debit, then commits the credit a moment later. An auditor reads both balances in between. What total does the auditor see?
> 2. Design R gives each shard, and the coordinator, three replicas. Name one failure that could still leave Bob's account stuck.

> [!check]- Answer & Why
>
> 1. **120.** The debit is committed and visible, but the credit has not happened.
> 2. Two examples: the coordinator's group loses two of its three replicas after Bob's shard votes yes, or a network partition cuts Bob's shard off from the coordinator. Replicas protect stored state. They do not guarantee that a participant can *reach* a decision.

---

### Intuition to Formalism (Concreteness Fading)

#### The scenario

Alice = 100 on shard A, Bob = 50 on shard B. The **invariant** (a statement that should always be true) is:

$$
I:\quad \text{Alice} + \text{Bob} = 150
$$

#### Design 1: replicated commit

**Two-phase commit over consensus groups** means that each participant, and the coordinator, is a whole consensus group instead of one machine. The 2PC messages stay the same. One rule changes:

> Where one machine did "fsync, then send", a group does "commit to the group's log on a majority, then send".

```mermaid
sequenceDiagram
    participant K as Client
    participant C as Coordinator group C
    participant A as Group A (Alice)
    participant B as Group B (Bob)
    K->>C: transfer 30 from Alice to Bob
    Note over C: commit BEGIN T to log
    C->>A: prepare debit 30
    C->>B: prepare credit 30
    Note over A: commit PREPARED T, lock Alice
    Note over B: commit PREPARED T, lock Bob
    A-->>C: yes
    B-->>C: yes
    Note over C: commit COMMIT T (the decision)
    C->>A: commit
    C->>B: commit
    Note over A: commit COMMIT T, apply, unlock
    Note over B: commit COMMIT T, apply, unlock
    C-->>K: done
```

Each "commit … to log" note means a majority of that group stores the entry. In many real systems, such as Google's Spanner (which uses a different consensus protocol, Paxos), one participant group also serves as coordinator. We keep C separate so you can see its role.

**Worked trace.** The auditor here is itself a transaction: it locks each balance it reads and holds those locks until it has read both.

| Step | New committed entry | Stored Alice, Bob | What the auditor can get |
| --- | --- | --- | --- |
| 1 | C: BEGIN T | 100, 50 | Total 150 |
| 2 | A: PREPARED T | 100, 50 | Waits on Alice's lock |
| 3 | B: PREPARED T | 100, 50 | Waits on both |
| 4 | C: COMMIT T | 100, 50 | Waits on both |
| 5 | A: COMMIT T | **70, 50** | May read Alice = 70, then **waits** on Bob |
| 6 | B: COMMIT T | 70, 80 | Total 150 |

Look at step 5. The stored values add to 120, but the auditor cannot *finish* a read that shows 120, because Bob is still locked.

Note the division of labor. 2PC supplies atomicity. **The locks, held until the decision is applied, supply isolation.** An audit that reads the two balances separately, without holding locks, gets no such protection.

The lock is also part of the PREPARED log entry. A new leader of group B rebuilds it by replaying the log.

#### Design 2: saga

A **saga** is a sequence of local transactions, each committed and visible on its own. A **compensating action** is a *new* transaction that cancels the business effect of an earlier step when a later step cannot succeed.

An **orchestrator** is the process that records which step the saga has reached and sends the next one. Its progress log must be durable, and can itself be replicated.

```mermaid
flowchart TD
    S["Start: Alice 100, Bob 50, total 150"] --> T1["T1 on shard A: debit Alice 30"]
    T1 -->|"refused: not enough money"| N["End: nothing to undo"]
    T1 -->|"committed"| X["Visible to everyone: 70, 50, total 120"]
    X --> T2["T2 on shard B: credit Bob 30"]
    T2 -->|"committed"| D["Done: 70, 80, total 150"]
    T2 -->|"B durably refuses"| C1["C1 on shard A: add 30 back to Alice"]
    C1 --> Z["Compensated: 100, 50, total 150"]
```

The box showing 120 is **exposed intermediate state**: committed data that others can read while the saga is unfinished, and in which a cross-shard invariant is false.

**Run it.** One Python program stands in for both shards. `in_flight` counts money that has left Alice but has not yet reached Bob or been refunded.

```python
def run_saga(bob_open):
    s = {"alice": 100, "bob": 50, "in_flight": 0}
    done = set()                      # request IDs already applied

    def step(request_id, changes):
        if request_id not in done:    # a retry changes nothing
            for key, delta in changes.items():
                s[key] += delta
            done.add(request_id)
        seen = s["alice"] + s["bob"]
        print(f"{request_id}  seen={seen}  with_in_flight={seen + s['in_flight']}")

    step("s7:T1", {"alice": -30, "in_flight": +30})
    step("s7:T1", {"alice": -30, "in_flight": +30})   # duplicate delivery
    if bob_open:
        step("s7:T2", {"bob": +30, "in_flight": -30})
    else:
        step("s7:C1", {"alice": +30, "in_flight": -30})
    print(s)

run_saga(bob_open=True)
run_saga(bob_open=False)
```

In both runs, `seen` drops to 120 while `with_in_flight` stays 150.

#### The abstract rule

| Design | What you may claim |
| --- | --- |
| Replicated commit | A transaction that reads with locks never observes $I$ broken by a transfer |
| Saga | Readers can observe $I$ broken. The invariant that holds after every step is $\text{Alice} + \text{Bob} + \text{in flight} = 150$ |

A finished saga has nothing in flight, so $I$ is true again. "Finished" depends on the needed shards eventually being reachable.

---

### First-Principles Mechanism & Misconceptions

#### Why replication helps: a worked term change

Group C has replicas C1, C2, C3. C1 is leader in term 3.

| Replica | Index 1 | Index 2 |
| --- | --- | --- |
| C1 | BEGIN T (term 3) | COMMIT T (term 3) |
| C2 | BEGIN T (term 3) | COMMIT T (term 3) |
| C3 | BEGIN T (term 3) | empty |

COMMIT T is on two of three replicas, so it is committed. C1 crashes before telling A or B. Both are now in doubt.

1. C2 times out and requests votes for term 4. C3 votes yes. (C3 could not have won: C2 would refuse it because C3's log is shorter.)
2. C2 appends a no-op entry in term 4. Committing it also commits the earlier COMMIT T.
3. C2 reads its log, finds T decided but unfinished, and sends "commit" to A and B.
4. If A or B already applied T, the transaction ID makes the repeat harmless.

With a single coordinator machine, A and B would wait for *that machine* to return. Here another replica takes over the same history.

> [!question] Faded Example: finish the other crash  
> This time C1 appends COMMIT T to its own log and crashes **before any follower receives it**. C2 becomes leader in term 4.
>
> 1. Could A have been told to commit?
> 2. What may C2 decide?
> 3. What happens to C1's extra entry when C1 returns?

> [!check]- Answer & Why
>
> 1. **No.** C may send the decision only after it is committed on a majority.
> 2. It sees BEGIN T with no decision. It may commit an ABORT, or ask for the votes again and commit if both say yes. Either is safe because nobody has acted on a decision.
> 3. It conflicts with the newer leader's log and gets replaced. A log entry on one replica is not yet a decision.

#### Misconception 1: "Replicating the coordinator removes every source of blocking"

> [!question] Predict  
> Groups A, B and C have three replicas each. B has committed PREPARED T. Can Bob's record stay locked with only two of the nine nodes down? With **no** nodes down?

> [!check]- Answer & Why  
> **Yes to both.** Two nodes down is enough if both are in C: no majority means no leader and no new decision. With no nodes down, a partition between B and C stops B from learning the decision.

**Refute.** Suppose B gives up waiting and aborts by itself. C may already have committed T, and A may already hold 70. Bob stays at 50, and 30 disappears permanently. So B has to wait.

| Failure after B has committed PREPARED T | Result |
| --- | --- |
| C's leader crashes, majority of C survives | New leader continues. A delay, then progress |
| One replica of B crashes | B's majority continues |
| **C loses its majority before B receives the decision** | **B holds Bob's lock until C recovers** |
| **Partition separates B from C's majority side** | **B holds Bob's lock until the network heals** |
| B loses its majority after C received its yes | C can still commit and A can finish. Bob is unavailable until B recovers |

**Repair.** Replication removes blocking caused by the loss of *one coordinator machine*. It does not remove blocking caused by losing the coordinator group's majority, or by losing the path to it. Safety holds throughout: nobody commits while another aborts. What is lost for the duration is **liveness** (eventual progress).

#### Misconception 2: "A saga gives the same isolation as a transaction"

> [!question] Predict  
> Saga s7 has debited Alice to 70. A payroll deposit adds 20. Then Bob's shard refuses the credit. The compensating code says "**set** Alice to 100". What is wrong?

> [!check]- Answer & Why  
> Alice ends at 100 but should have 120. The payroll deposit is erased: a **lost update**. The compensation restored an old snapshot without noticing that others had changed the record.

**Refute further.** Change the code to "**add** 30", and Alice correctly gets 120. Isolation is still missing. Suppose a fee job charges 5 to any account below 80, and it runs right after T1. It sees 70 and charges the fee. After compensation Alice has 95, not 100. Refunding the 30 does not retract a decision someone else made from the exposed value.

**Repair.** A saga can give you an eventual all-steps-or-compensated outcome, provided it keeps being retried and the steps can succeed. It does **not** give isolation. You must decide what every other reader and writer is allowed to do with intermediate state. For example, showing "30 pending" tells the fee job what is happening, but only helps if the fee job checks for it.

#### When each model applies, and when it breaks

|  | Replicated commit | Saga |
| --- | --- | --- |
| Fits when | Half-done state must not be observed, and every shard can prepare | Half-done state is tolerable, and each completed step can be compensated |
| Cross-shard lock | Held until the decision is applied | None held between steps |
| If B is unreachable | Alice may stay locked (for example, B's vote is in but A cannot get the decision) | After T1, Alice stays usable, but the saga stays unfinished |
| Breaks when | A participant cannot prepare, such as an outside service with no "prepare" call | An effect cannot be cancelled, or a compensation can be refused forever |

If a compensation can be refused (say Alice's account closes mid-saga), the design needs another destination for the money or a person to resolve it. "We will compensate" is not enough.

---

### Contrasting Cases

**Case 1: internal ledger transfer.** The rule is that no audit may ever show missing money. Both shards are yours. Use **replicated commit**, and accept that some outages make these records wait.

**Case 2: trip booking.** You book a flight, then a hotel, each in another company's system with no "prepare" call. Use a **saga**: if the hotel is full, cancel the flight. Travelers can briefly have a flight and no hotel. A cancellation fee may remain, so compensation need not restore the exact old world.

**Case 3: the same transfer, steps reversed.** Credit Bob first, debit Alice second.

| Order | Total mid-saga | If step 2 is refused |
| --- | --- | --- |
| Debit first | 120 (money temporarily missing) | Refund Alice. Adding money is unlikely to be refused |
| Credit first | 180 (money temporarily doubled) | Take it back from Bob, who may already have spent it |

Both orders are exposed. Debit first is safer because the undo is much less likely to fail.

**Non-example 1.** A script runs the debit and then the credit, with no durable progress record and no compensation. If it crashes between them, 30 stays missing with nothing to repair it. That is just two unrelated transactions, not a saga.

**Non-example 2.** Alice and Bob are on the same shard. One local transaction does the job, so neither design is needed.

> [!question] Faded Example: complete the saga  
> An order needs: T1, reserve one item on the stock shard. T2, debit 40 from a wallet shard. Stock starts at 5, and the rule is "items reserved equals items paid for".
>
> Fill in: (a) the compensation for T1, (b) what is exposed between T1 and T2, (c) the ID that makes each action safe to retry.

> [!check]- Answer & Why  
> (a) C1: release **that order's** reservation by adding one item back. Do not "set stock to 5", which would erase other orders.  
> (b) Stock shows 4 and no payment exists. The rule is visibly false, and another buyer may be told the item is scarcer than it will turn out to be.  
> (c) (order ID, step name), recorded in the same local transaction as the effect. Otherwise a crash between effect and record lets a retry apply it twice.

---

### Exit Check (Unassisted Production)

Write your answers before opening any key.

> [!question] 1. Mechanism recall  
> What must happen before group B sends "yes"? What must happen before group C sends "commit"?

> [!check]- Answer & Why  
> B must commit PREPARED T, including the pending write and lock, to a majority of B. C must commit COMMIT T to a majority of C. Otherwise a leader change could forget a promise or a decision that others have already relied on.

> [!question] 2. Discrimination  
> Which of these can block a prepared participant until something is repaired?  
> (a) C's leader crashes and the other two replicas are connected.  
> (b) C's leader and one follower crash.  
> (c) One replica in each of A, B and C crashes.

> [!check]- Answer & Why  
> **Only (b).** C has no majority. In (a) and (c), every group keeps a majority, so each can elect a leader and continue, assuming the network lets them communicate. Count failures *per group*, not in total.

> [!question] 3. Novel transfer: design it both ways  
> Move 5 crates from warehouse X (holds 20) to warehouse Y (holds 8). Each warehouse is on its own shard. Sketch both designs. For the saga, name the invariant that is visibly broken. For replicated commit, name an outage that still blocks.

> [!check]- Answer & Why  
> **Replicated commit:** C commits BEGIN. X and Y each commit PREPARED with their locks and vote yes. C commits COMMIT. X and Y apply 15 and 13. X votes no if it holds fewer than 5 crates.
>
> **Saga:** T1 subtracts 5 at X. T2 adds 5 at Y. If Y durably refuses, C1 adds 5 back at X. Each has a unique ID.
>
> **Broken invariant:** "X + Y = 28" reads 23 between T1 and T2. "X + Y + in transit = 28" still holds.
>
> **Blocking outage:** after a shard votes yes and before it gets the decision, C loses its majority, or a partition separates that shard from C. Its crate count stays locked.

> [!question] 4. Critique as a hostile reviewer  
> A design says: "If T2 gets no reply within the timeout, the orchestrator refunds Alice." Give a failure trace and fix it.

> [!check]- Answer & Why  
> **Trace:** T1 leaves Alice at 70. T2 is delayed in the network. The orchestrator times out and refunds, so Alice has 100. T2 then arrives and Bob has 80. Total: **180**.
>
> **Why:** silence does not show whether T2 happened or will happen.
>
> **Fix:** retry T2 with the same ID until B answers. To give up, ask B to commit "cancel s7:T2" in its log. B's log then orders the two requests. If cancel comes first, a late T2 is refused and refunding is safe. If T2 came first, B answers "already applied" and the orchestrator does not refund.

> [!question] 5. Spiral link: retries and consensus  
> (a) Why is a replicated orchestrator still not enough to prevent a double debit?  
> (b) Why can't the cross-shard decision be "whatever a majority of all nine replicas prefers"? Which consensus property suffers when a prepared participant is blocked?

> [!check]- Answer & Why  
> (a) A new orchestrator may not know whether the last step's reply was lost, so it resends. Shard A needs the request ID stored atomically with the debit to ignore the repeat.
>
> (b) A commit needs **every** participant group to have voted yes. For example, A's and C's six replicas are a majority of nine, but they cannot promise that Bob's shard is able to accept the credit. Each group uses a majority internally, while the transaction needs all groups. During blocking, **agreement** is preserved and **termination** (eventually deciding and learning the result) is delayed, possibly forever if the failure never heals.

---

### Retention Anchors

**Primitives**

- **Replicated commit:** 2PC where each role is a consensus group, and each promise or decision is committed to a log before it is sent.
- **Saga:** separate committed steps, durable progress, retry-safe IDs, and compensating actions.
- **Exposed intermediate state:** others can see a moment where the cross-shard invariant is false.

**Causal edges**

- Replicated state → a new leader can continue 2PC.
- Coordinator majority lost or unreachable → prepared participants keep their locks.
- Early local commit → no cross-shard lock → others can read and act on half-done work.
- Timeout → unknown outcome → never compensate on silence alone.

**Refuted misconceptions**

- "Compensation gives isolation." It cannot make others un-see a value or retract what they did with it.
- "A replicated coordinator never blocks." It survives the loss of a minority, not the loss of its majority or of the path to it.
