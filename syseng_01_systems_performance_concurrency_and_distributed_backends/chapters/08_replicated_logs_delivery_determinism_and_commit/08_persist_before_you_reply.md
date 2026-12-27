## Persist Before You Reply

### Advance Organizer

**Where you are:** Chapter 8, unit 70 of 80. Your replicated log can order entries, compare them and compute a commit index. This unit makes those promises survive a crash, which the static-leader build in ch08.it09 depends on.

**Refreshers**

- **Group commit (ch07.it06):** many waiting writes share one `fsync`, and none is acknowledged until it returns.
- **Commit index (ch08.it06):** the highest log index that the leader knows a majority of replicas has stored.

**Terms used here**

- A **replica** is one server holding a copy of the log.
- **Stable storage** is storage whose contents survive power loss.
- **APPEND** is the leader's replication message. It carries `prev_index`, `prev_term`, some entries and `leader_commit`.

**Problem solved:** a replica can say "I have it" before that is durably true.

**Standing assumption:** three replicas, and one leader fixed by configuration. All entries carry term tag 1.

> [!question] Entry Prediction  
> Follower F1 does `write()` on an entry, sends "success", and then calls `fdatasync()`. Your test kills F1 with `kill -9` at random moments 1,000 times and never loses an acknowledged entry. Is this order safe? Name the event that decides it.

> [!check]- Answer & Why  
> **It is not safe.** `kill -9` is a process crash. The bytes from `write()` sit in the kernel's page cache, which outlives the process. Power loss or a kernel crash discards that cache. Your test never produced the failure that matters, so you need fault injection that drops unsynced writes.

### Concrete-to-Abstract Model

#### The buggy trace

F2 is unreachable, so L needs F1 to reach a majority.

| Time | Event | Durable copies of entry 5 |
| --- | --- | --- |
| t0 | L writes entry 5 (`balance=70`) and syncs | L |
| t1 | L sends APPEND to F1 | L |
| t2 | F1 calls `write()` only | L |
| t3 | F1 replies `success, match=5` | L |
| t4 | L counts 2 of 3, commits, tells the client "OK" | L (**L believes two**) |
| t5 | F1 loses power, then reboots without entry 5 | L |
| t6 | L's disk dies | **none** |

A three-replica system should survive one permanent disk loss after F1 has rebooted. This one cannot, because the second copy never existed on disk.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F as Follower F1
    C->>L: SET balance=70
    L->>L: write entry 5 and fdatasync
    L->>F: APPEND entry 5
    F->>F: write entry 5 to page cache
    F-->>L: success, match 5 (too early)
    L-->>C: OK
    Note over F: Power cut before fdatasync loses entry 5
    Note over L: Only one durable copy ever existed
```

#### The invariant: persist-then-send ordering

> **Before a message leaves a replica, everything that message promises is already on stable storage.**

The order is always **write → fsync → update what you claim → send**.

A newly created log file also needs its **directory** synced before the first promise (ch07.it02). A truncation of a conflicting suffix must likewise be synced before you reply.

#### Persistent vs volatile replica state

**Persistent** state must be on stable storage. **Volatile** state lives in memory and may vanish, because you can rebuild it. Ask two questions of each field:

1. Does a promise I already sent depend on it?
2. Can I reconstruct it from something that is durable, here or on another replica?

If the answers are yes and then no, it must survive.

| Field | Class | How it comes back |
| --- | --- | --- |
| Log entries (index, term tag, command) | **Must survive** | It is the source for the rest |
| Snapshot, including covered index and deduplication table | **Must survive** once the log behind it is truncated | Load it |
| Commit index | Rebuildable | Follower hears it from the leader; leader recomputes it from match indexes |
| Apply pointer, in-memory key-value map, in-memory dedup table | Rebuildable | Load snapshot, replay committed entries |
| Leader's next index per follower | Rebuildable | Start at last index + 1, backtrack as needed |
| Leader's match index per follower | Rebuildable | Start at 0, refill from replies |
| Client connections, commit waiters | Lost | Client sees an ambiguous outcome and retries with the same request identifier |

**Recovery order:**

1. Load the snapshot.
2. Scan the log, check each CRC, and truncate a torn tail.
3. `fdatasync` the log and `fsync` its directory.
4. Set commit index and apply pointer to the snapshot's covered index.
5. Only then accept messages.

Step 3 matters after a *process* crash. The scan can read entries that exist only in page cache, and you must not vouch for them until they are synced.

#### Batched replication

**Batched replication** puts many entries into one APPEND, so they share one follower `fsync`, one network round trip and one reply.

Take illustrative costs: leader sync 2 ms, round trip 1 ms, follower sync 2 ms. The followers work in parallel, and the leader needs only one of them. Run one after another, a cycle takes

$$
T = 2 + 1 + 2 = 5\text{ ms}
$$

| Entries per cycle | Capacity |
| --- | --- |
| 1 | $1 / 0.005 = 200$ entries/s |
| up to 64 | $64 / 0.005 = 12{,}800$ entries/s |

At 4,000 arrivals/s, the one-entry design builds a backlog of 3,800 entries every second. The batched design settles near $4000 \times 0.005 = 20$ entries per batch.

No artificial delay is needed: whatever arrives during one cycle forms the next batch. An entry waits 0 to 5 ms for the current cycle and then 5 ms for its own, about 7.5 ms on average. By $L = \lambda W$, that is about 30 entries in the system. These figures ignore per-entry transfer and CPU cost.

Keep both the batch size and the pending queue bounded, and reject new requests when the queue is full.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the follower

```c
void on_append(replica *r, const append_msg *m) {
    if (!has_entry(r, m->prev_index, m->prev_term)) {    // 1
        send_reply(r, false, 0);
        return;
    }
    bool changed = false;
    for (int i = 0; i < m->n; i++) {                     // 2
        const entry *e = &m->entries[i];
        if (has_entry(r, e->index, e->term)) continue;   // duplicate
        if (e->index <= r->last_index)
            log_truncate_from(r, e->index);              // conflict
        log_write(r, e);                                 // page cache only
        changed = true;
    }
    if (changed && fdatasync(r->log_fd) != 0) abort();   // 3
    uint64_t match = m->prev_index + m->n;               // 4
    r->commit_index = max_u64(r->commit_index,
                              min_u64(m->leader_commit, match));
    send_reply(r, true, match);                          // 5
    apply_up_to_commit(r);
}
```

1. **Check the previous entry**, so new entries are not attached to a different history.
2. **Write the whole batch first.** Duplicates from at-least-once delivery are skipped.
3. **Sync once per batch.** A failed sync is fatal, because you no longer know what is on disk. Skipping the sync for an all-duplicate batch is safe *only because recovery syncs the log*.
4. **Claim only what this message covered**, not any older suffix beyond it.
5. **Reply last.**

| Crash point | What is true | Outcome |
| --- | --- | --- |
| After `log_write`, before sync | Entries may vanish; no success was sent | Safe: leader resends |
| After sync, before reply | Entries survive; leader does not know | Safe: resend is deduplicated |
| After reply | Entries survive | Safe: the claim is true |

#### Faded step: the leader

A log-writer thread keeps `fdatasync` off the event loop. Marking a handler `async` would not do that: a blocking sync inside it still stalls every connection.

> [!question] Fill in A, B, C and D
>
> 
>
```c
// log-writer thread
for (;;) {
    int n = take_batch(&r->pending, batch, BATCH_MAX); // waits if empty
    for (int i = 0; i < n; i++) log_write(r, &batch[i]);
    /* A: ______ */
    /* B: publish how far followers may be sent: ______ */
    wake_event_loop(r);                   // loop pumps each follower
}

// event loop: at most one APPEND in flight per follower
void pump(follower *f) {
    if (f->in_flight) return;
    uint64_t hi = /* C: ______ */;
    if (f->next_index > hi && !timer_due(f)) return;
    send_append(f, f->next_index, hi);    // may carry zero entries
    f->in_flight = true;
}

void on_success(follower *f, uint64_t match) {
    f->in_flight = false;
    f->match_index = max_u64(f->match_index, match);
    f->next_index = f->match_index + 1;
    r->commit_index = /* D: ______ */;
    apply_and_answer(r);
    pump(f);
}
```

> [!check]- Answer & Why  
> **A:** `if (fdatasync(r->log_fd) != 0) abort();`
>
> **B:** `atomic_store_explicit(&r->synced_index, r->last_index, memory_order_release);`
>
> **C:** `min_u64(atomic_load_explicit(&r->synced_index, memory_order_acquire), f->next_index + BATCH_MAX - 1)`
>
> **D:** `max_u64(r->follower[0].match_index, r->follower[1].match_index)`
>
> **Why:** the release store pairs with the acquire load, so the loop sees fully written, synced entries. The leader never sends beyond `synced_index`. For D, a follower can never be ahead of what the leader has synced, so the larger follower match is stored on two of three replicas.
>
> The occasional empty APPEND lets an idle cluster relearn match and commit indexes. A dropped connection must reset `in_flight`, and a failure reply backs up `next_index`.

#### Misconception repair

**"Three machines hold it in memory, so `fsync` is unnecessary."**

- Three page caches in one rack can lose power together. That leaves **zero** copies of an acknowledged entry.
- Even separate power cuts erase unsynced copies while the leader goes on counting them.
- A TCP acknowledgment does not help. It says the receiving kernel got the bytes, not that the application stored them.

Some systems deliberately rely on replication without syncing every message; Apache Kafka's default flush behavior is an example. That is a **weaker durability contract**, resting on replicas not failing together. Your contract here is: *"OK" means the command is on stable storage on at least two of three replicas.*

Extra replication threads do not remove the cost either. One log has one order, and batching is what spreads the sync cost across entries.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why may a follower forget its commit index in a crash, but not one acknowledged log entry?

> [!check]- Answer & Why  
> The commit index is derived information: the leader sends it again. An acknowledged entry is a promise the leader has already counted, possibly to answer a client. Losing it makes that count false, and nothing tells the leader at the time.

> [!question] 2. Find the crash in an "optimization"  
> To save latency, a teammate has the leader send APPEND *while* its own `fdatasync` is still running. The leader still waits for that sync before counting itself. Your leader is static and the term tag is always 1. What can go wrong?

> [!check]- Answer & Why
>
> 1. The leader writes command X at index 7 and sends it.
> 2. F1 syncs X at (index 7, term 1).
> 3. The leader loses power before its own sync, so its log ends at 6.
> 4. It restarts, still leader, and gives a **new** command Y the same (index 7, term 1).
> 5. F1 sees that it already has (7, 1), skips Y, and reports `match=7`.
> 6. The leader commits and applies Y. F1 applies X.
>
> The replicas have silently diverged. In this design, the leader must sync **before sending**, so that one (index, term) pair can never name two commands. Raft does allow the overlap, but it relies on a leadership mechanism covered later.

> [!question] 3. Reclassify for a new design  
> The state machine now keeps balances in a durable file and applies commands such as `ADD 10`. The apply pointer is still only in memory. Classify it again.

> [!check]- Answer & Why  
> It **must now survive**, and it must change atomically with the balances. Otherwise, a restart replays `ADD 10` onto a file that already includes it.
>
> One option is to store balances, dedup table and applied index in one temp file, sync it, rename it atomically, and sync the directory. The other is to treat the live file as disposable and rebuild it from a snapshot plus the log. A field's class depends on **what else is durable**, not on its name.

### Retention Anchors

**Core primitives**

- **Persist-then-send:** write → sync → claim → send.
- **Persistent:** the log, and any snapshot the log now depends on.
- **Volatile:** whatever can be rebuilt from those or from other replicas.
- **Batched replication:** many entries, one sync per replica, one round trip.

**Causal edges**

- Early follower reply → phantom copy → false commit → acknowledged data can be lost.
- Static leader sends before syncing → index reused after power loss → replicas diverge.
- Longer cycle → more arrivals per cycle → larger batch, up to the bound.

**Boundary conditions**

- Passing `kill -9` tests says nothing about power loss.
- These classes assume the leader never changes.
- A durable state machine changes the class of the apply pointer.
- Batching raises capacity but does not remove the sync latency.
