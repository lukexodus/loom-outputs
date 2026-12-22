## Serving Fresh Reads

### Advance Organizer

In the last few units you made **writes** safe: an entry that Raft reports as committed survives leader changes. This unit asks the matching question about **reads**: when a client asks "what is `x`?", how does a server know its answer is not out of date?

Three refreshers:

- **Linearizability** means the system behaves like one copy, so a read that *starts after* a write has *finished* must see that write, or a newer one.
- **Leases and pauses:** a lease is permission that expires after a set time, and a paused process can wake up without noticing that time has passed.
- **Committed entries survive:** every leader of a later term already has each committed entry in its log, though it may not yet *know* that the entry is committed.

Two terms used throughout: the **commit index** is the highest log position a server knows to be committed, and **applying** an entry means executing its command on the server's in-memory state.

**Scope:** Raft with a fixed set of servers, where servers may crash and restart and messages may be lost or delayed. No server lies (no Byzantine faults).

### Entry Prediction

> [!question] Commit before you read on  
> Servers A, B and C store `x = 1`, and A is leader in term 2.
>
> 1. The network cuts A off from B and C. Clients can still reach all three.
> 2. B wins an election in term 3.
> 3. Client 1 writes `x = 2` through B and receives **OK**.
> 4. *After that*, Client 2 asks A for `x`. A has heard nothing about term 3.
>
> What does A answer if it reads its own memory? Is that answer allowed?

> [!check]- Answer & Why  
> A answers `1`, and linearizability forbids it. The write of `2` finished before the read began, so the read must not return the older value. A is not broken or lying. It is following its local knowledge, which is out of date. Nothing forces a Raft leader to stop believing it is leader until it hears of a higher term.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete failure

```mermaid
sequenceDiagram
    participant C1 as Client 1
    participant C2 as Client 2
    participant A as A (leader, term 2)
    participant B as B
    participant C as C
    Note over A,C: x = 1 is committed and applied on all three
    Note over A,B: Network partition cuts A off from B and C
    B->>C: RequestVote (term 3)
    C-->>B: vote granted
    C1->>B: write x = 2
    B->>C: replicate x = 2
    C-->>B: stored
    B-->>C1: OK
    C2->>A: read x
    A-->>C2: x = 1 (stale)
```

Compare what A does for a write with what it does for a read:

| A receives | Who else must agree? | Result while cut off |
| --- | --- | --- |
| Write `x = 9` | A majority must store it | Never commits. **Safe** |
| Read `x` (from memory) | Nobody | Returns `1`. **Stale** |

A write passes through other servers, which can reject an old term. That check works like the fencing token from earlier. A read from memory passes through **nobody**, so nobody gets a chance to reject it.

#### Step 2: The two questions a leader must answer

Before serving a read, a leader must settle two separate things:

1. **Am I still the newest leader?** (The trace above fails here.)
2. **Does my applied state include every write that already finished?**

Question 2 can fail even for a perfectly legitimate new leader.

#### Step 3: Worked example of question 2, and the no-op entry

A is leader in term 2. Follow index 2 closely.

| Moment | What happens | B's commit index | B's `x` |
| --- | --- | --- | --- |
| 1 | All servers have applied index 1: `x = 1` | 1 | 1 |
| 2 | A sends index 2, `x = 2`. B and C store it | 1 | 1 |
| 3 | A commits index 2 and tells the client **OK** | 1 | 1 |
| 4 | A crashes before telling anyone the new commit index | 1 | 1 |
| 5 | B wins term 3 | **1** | **1** |

At moment 5, B *has* `x = 2` in its log but does not know it is committed. If B answered a read now, it would return `1` after a client was told that `2` was saved.

B cannot simply count copies of index 2. The current-term commit rule says a leader may commit by counting copies only for entries of **its own term**. If no client sends a write, B could stay in this state indefinitely.

**The fix is a no-op entry at the start of a term.** A *no-op* ("no operation") is a log entry that changes nothing.

| Moment | What happens | B's commit index | B's `x` |
| --- | --- | --- | --- |
| 6 | B appends index 3, a term-3 no-op, and replicates it | 1 | 1 |
| 7 | A majority stores index 3, so B commits it | **3** | 1 |
| 8 | B applies indexes 2 and 3 | 3 | **2** |

Committing index 3 also commits everything before it. A new leader must not serve reads from its state until this has happened.

#### Step 4: Three ways to answer question 1

**Way 1: Logged read.** Treat the read like a write. Append `read x` to the log, commit it, and when applying it, return the value of `x` at that position.

A cut-off A cannot commit the entry, so the client gets a timeout instead of a stale value. The cost is a log entry, a durable disk write (fsync) on a majority, and a network round trip.

**Way 2: ReadIndex leadership confirmation.** Skip the log entry, but ask a majority "am I still your leader?" before answering.

A leader's replication message is called **AppendEntries**. Sent with no entries, it serves as a heartbeat.

```python
def read_index_read(key):
    wait_until(committed_an_entry_of_my_term)   # the no-op
    read_index = commit_index                   # "I must be at least this fresh"
    if not majority_confirms_new_heartbeat():   # sent AFTER the read arrived
        return "not confirmed, retry"
    wait_until(last_applied >= read_index)
    return state[key]
```

Worked trace on a healthy leader B:

| Step | B does | Why |
| --- | --- | --- |
| 1 | Checks that its no-op is committed | Settles question 2 |
| 2 | Records `read_index = 3` | Covers every write finished before this read arrived |
| 3 | Sends heartbeats, and C acknowledges in term 3 | B plus C is 2 of 3, which settles question 1 |
| 4 | Waits until it has applied index 3 | Knowing an entry is committed is different from having executed it |
| 5 | Returns `x = 2` | Fresh |

Run cut-off A through the same code: step 3 never collects a majority, so A returns no value.

#### Step 5: Faded example

> [!question] Fill in the blanks  
> A leader in a **5-server** cluster has committed its no-op. Its commit index is 7 and it has applied through index 5. A read arrives.
>
> 1. `read_index` = ___
> 2. It needs heartbeat acknowledgements from at least ___ *other* servers.
> 3. After they arrive, before answering it must ___.

> [!check]- Answer & Why
>
> 1. **7**, the commit index. Using 5 could miss writes at 6 or 7 whose clients already received OK.
> 2. **2**. The leader plus two others is 3 of 5, a majority.
> 3. **Apply through index 7.** Its memory currently reflects only index 5.

#### Step 6: Way 3, the lease-based read

ReadIndex pays one network round trip per read (several waiting reads can share one). A **lease-based read** removes it: after a successful heartbeat round, the leader assumes for a short window that nobody else can have become leader, and answers without asking again.

For that assumption to be true, a follower that acknowledges a heartbeat must **promise not to vote for anyone else for at least $E$**, the minimum election timeout. This promise is an *extra rule*. The basic RequestVote rules do not include it.

How long may the window be? Suppose every clock runs at most a fraction $\delta$ too fast or too slow.

- The follower's promise of $E$ on its clock lasts at least $E/(1+\delta)$ real seconds (fast clock).
- The leader's window of $D$ on its clock lasts at most $D/(1-\delta)$ real seconds (slow clock).

The leader's window must end first:

$$
D \le E \cdot \frac{1-\delta}{1+\delta}
$$

The window starts when the heartbeat was **sent**, not when the acknowledgements returned. A follower may have started its promise almost immediately after the send.

**Worked example.** $E = 1000$ ms and $\delta = 0.01$, so $D \le 1000 \times 0.99 / 1.01 \approx 980$ ms.

| Time (ms) | Event | May A answer from memory? |
| --- | --- | --- |
| 0 | A sends heartbeats, and B and C later acknowledge | Window is 0 to 980 |
| 10 | Partition cuts A off | Yes |
| 900 | Read arrives at A | **Yes.** No new leader can exist yet, so `1` is still current |
| About 1000 or later | B or C may now start an election | No, the window ended at 980 |
| 1500 | Read arrives at A | **No.** Refuse, or try ReadIndex |

> [!question] Your turn  
> $E = 500$ ms, $\delta = 0.02$. A heartbeat round is sent at time 10,000 ms on the leader's clock, and a majority acknowledges at 10,040. When does the lease expire? May a read arriving at 10,510 use it?

> [!check]- Answer & Why  
> $D \le 500 \times 0.98 / 1.02 \approx 480$ ms. The lease expires at **10,480** (counted from the send at 10,000, not from 10,040). The read at 10,510 **may not** use it. Counting from the acknowledgements would wrongly stretch the window to 10,520 and allow this read.

#### Step 7: The abstract rule

> **Fresh-read invariant:** a read's answer must reflect every write that finished before the read began.

| Method | How it knows it is still leader | Extra assumption beyond Raft's write safety | Cost per read |
| --- | --- | --- | --- |
| Logged read | Commits the read itself | None about timing | Log entry, majority fsync, round trip |
| ReadIndex | Fresh majority heartbeat | None about timing. Needs the no-op | Round trip, no log write |
| Lease read | An unexpired time window | Bounded clock drift, vote promise, pauses counted. Needs the no-op | No messages |

"No timing assumption" refers to **safety**. All three still need messages to get through in reasonable time to make progress (liveness).

### First-Principles Mechanism & Misconceptions

#### Why ReadIndex is safe

Let this leader have term $T$. Suppose a write $W$ finished before read $R$ arrived. There are two cases.

- **$W$ committed in term $T$ or earlier.** If this leader committed it, its commit index already covers it. If an earlier leader did, this leader has the entry in its log, and the committed no-op sits after it. Either way, `read_index` includes $W$.
- **$W$ committed in a later term $U > T$.** A majority moved to term $U$ before $W$ finished, so before the new heartbeats were sent. Any majority answering those heartbeats shares a server with that one. The shared server has a term of at least $U$ and rejects, so confirmation cannot succeed.

The second case is why the heartbeats must be sent **after** the read arrives. Older acknowledgements prove only that you *were* leader.

#### Misconception 1: "Reading from the leader is always linearizable"

> [!question] Predict  
> A teammate says: "Only the leader serves our reads, and Raft elects at most one leader per term. So reads are linearizable." Find the gap.

> [!check]- Answer & Why  
> **Refute:** "At most one leader *per term*" allows two servers that both *believe* they are leader, in **different** terms. That is A (term 2) and B (term 3) in the opening trace. A new leader can also lack knowledge of the latest commit index (the Step 3 trace).
>
> **Repair:** A read is linearizable when the leader (1) has committed an entry of its own term, (2) establishes that it has not been replaced, by a log commit, a fresh majority heartbeat, or a valid lease, and (3) has applied far enough.

#### Misconception 2: "A lease works because the clocks show the same time"

No server compares its timestamp with another's. Each one measures a **duration** on its own clock. What matters is that clocks tick at nearly the same **rate**.

Use a **monotonic clock**, which only moves forward. A wall clock can be stepped backward by an NTP correction, making an expired lease look valid again.

#### Boundary conditions: where the lease model breaks

- **Drift exceeds $\delta$.** The leader's window can outlast the followers' promises.
- **No vote promise.** C loses its link to A only. A still reaches B and renews its lease. C times out, B votes for C, and C commits `x = 2` while A's lease is still running. A then serves `1`.
- **A restarted follower forgets its promise.** "I recently heard from A" lives in memory. After a restart, a follower must wait at least $E$ before voting.
- **The clock does not count a pause.** Depending on the platform, a monotonic clock may stand still while a machine is suspended. Linux's `CLOCK_MONOTONIC`, for example, excludes system suspend. The leader wakes up and believes its lease is still valid.

### Contrasting Cases

#### The same partition, different designs

A is cut off and B has already completed `x = 2`.

| Design at A | A's response | Linearizable? |
| --- | --- | --- |
| Read memory directly | `1` | **No** |
| Logged read | Times out | Yes (no stale answer, but unavailable on A's side) |
| ReadIndex | Cannot confirm | Yes (same trade) |
| Correct lease, now expired | Refuses | Yes |
| Lease timed by a wall clock that was stepped back | May return `1` | **No** |

The refusals are the forced choice from CAP: during a partition, A gives up answering in order to stay linearizable.

#### Looks like ReadIndex, but is not

| Version | When were the acknowledged heartbeats sent? | Verdict |
| --- | --- | --- |
| ReadIndex | After the read arrived | Safe |
| **Non-example:** "I had a majority 3 seconds ago" | Before the read arrived, with no promised window | Unsafe. With $E = 1$ s, a new leader may already have written |

#### Two pauses with different outcomes

| Order of events at a lease-holding leader | Outcome |
| --- | --- |
| Read arrives, **pause**, lease check on a clock that counted the pause | Check fails. Safe |
| Read arrives, lease check passes, **pause**, reply sent late | Still linearizable |

The second case is surprising. The value was current at the moment of the check, which lies between the request and the reply. A write completed during the pause *overlaps* the read, so the read may be ordered before it.

This differs from the lock-holder case, where a paused process later *changes* a shared resource. The check must happen **after** the read arrives, though. A cached `lease_ok = True` flag set earlier gives no such guarantee.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> A newly elected leader has every committed entry in its log. Why can its state still be stale, and what repairs this?

> [!check]- Answer & Why  
> It may not know how far the log is committed, because the old leader can crash after replying to a client but before sharing the new commit index. It may not commit old-term entries by counting copies. It appends a **no-op in its own term**. Committing that entry indirectly commits everything before it, and the leader then applies those entries.

> [!question] 2. Discrimination  
> Which of these are linearizable? Assume each leader has committed its no-op.
>
> - (a) Record the commit index, get a majority heartbeat sent afterward, answer immediately even though applying lags behind.
> - (b) Get the majority heartbeat, wait for apply, answer. The heartbeat was sent 50 ms before the read arrived, and there are no leases.
> - (c) Append the read to the log, but answer as soon as it is appended, before it commits.

> [!check]- Answer & Why  
> **None.**
>
> - (a) The state may lack a finished write that is below the read index.
> - (b) A new leader could have completed a write between the heartbeat and the read's arrival. A short gap makes this unlikely, not impossible.
> - (c) Appending involves only this server. A cut-off leader can append forever. The majority commit is what proves leadership.

> [!question] 3. Novel transfer  
> To reduce the leader's work, you want a **follower** to answer reads from its own memory. Design a linearizable version using ReadIndex, and say what happens if the follower is cut off from the leader.

> [!check]- Answer & Why
>
> 1. The follower receives the read and asks the leader for a read index.
> 2. The leader checks its no-op, records its commit index, confirms leadership with a fresh majority heartbeat, and returns that index.
> 3. The follower waits until it has applied through that index, then answers.
>
> It is safe because the index covers every write finished before the request, and the follower's state is at least that fresh. A cut-off follower gets no index and must not answer. The leader still handles a confirmation, but the follower does the work of executing the read.

> [!question] 4. Hostile reviewer (spiral: leases, fencing, linearizability)  
> A reviewer says: "Your lease reads are unsafe because leases never work under process pauses. Add fencing tokens to the reads." Defend or revise your design.

> [!check]- Answer & Why  
> **Partly concede, with precision.** A lease read is safe only under stated assumptions: clock rates within $\delta$, a monotonic clock that counts pauses, followers that honor the vote promise (including after restart), a lease check made after the read arrives, a committed no-op, and applied state up to the commit index.
>
> A pause after a correct check does not violate linearizability. A pause the clock fails to count does.
>
> A fencing token does not help here, because a token works when a resource **checks it** during the operation. A memory read contacts no such resource. Asking a majority to check the term is, in effect, ReadIndex. If the platform cannot guarantee the clock assumptions, use ReadIndex and accept the round trip.

### Retention Anchors

**Primitives**

- **No-op at term start:** tells a new leader how far the log is committed.
- **ReadIndex:** record commit index, confirm with a fresh majority, apply up to it, answer.
- **Lease read:** trust a time window instead of sending messages.

**Causal edges**

- Read served from memory → no other server checks the term → a deposed leader can return stale data.
- Heartbeat sent after the read + majority overlap → a newer leader that already finished a write is detected.
- Vote promise + bounded drift + window counted from send → no new leader during the lease.

**Refuted**

- "The leader's reads are automatically linearizable."
- "Leases need synchronized wall clocks."
- "A recent heartbeat majority is as good as a new one."
