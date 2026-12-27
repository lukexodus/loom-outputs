## Repair a Diverged Follower

### Advance Organizer

**Goal.** Given a leader's log and a follower's log that disagree, you will trace how the leader finds the last entry they share, predict exactly which follower entries are discarded, and write the follower code that makes the change survive a crash.

**Refreshers.**

- **ch08.it05:** The leader sends new entries with the index and term of the entry just before them (`prev_index`, `prev_term`). The follower rejects the request unless it holds that exact entry. Passing the check means both logs agree up to and including `prev_index`.
- **ch08.it06:** The **commit index** marks how far the log is known to be safely stored on a majority. Nodes apply entries only up to it.

**When this applies.** A follower's log can be shorter than the leader's, or hold different entries at the same positions. The second case can follow a network partition, when a cut-off leader keeps accepting writes that never reach a majority.

**Givens for this unit.** The current leader holds every committed entry. How leadership changes hands is outside this unit. Each follower has one request outstanding at a time, its log is a single file, and one thread handles its appends.

**Three new terms:**

| Term | Plain meaning |
| --- | --- |
| **Conflicting suffix** | A *suffix* is the tail of a list. This one starts at the first position where the follower's term differs from the leader's, and runs to the follower's end. |
| **Next-index backtracking** | The leader guesses where to resume sending, and steps the guess back each time the follower rejects it. |
| **Durable truncate and append** | Cutting the tail off the log file and writing replacements, so that a crash at any instant leaves a recoverable log. |

### The Concrete Failure

Node F led during term 2. A partition cut it off after entry 3, but it kept accepting writes. Node L now leads in term 3, the network has healed, and F follows L.

| Index | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| **Leader L** | t1 `a=1` | t1 `b=1` | t2 `a=2` | t3 `stock=7` | t3 `price=45` | none |
| **Follower F** | t1 `a=1` | t1 `b=1` | t2 `a=2` | t2 `stock=9` | t2 `price=40` | t2 `stock=8` |

L's commit index is 5. F's is 3.

> [!question] Entry Prediction  
> F wrote entries 4, 5 and 6 to disk, called `fdatasync`, and their checksums still pass. L's log stops at index 5. After repair, what does F's log contain? What happens to index 6?

> [!check]- Answer & Why  
> F ends with entries 1 to 3 from the shared history, followed by L's entries 4 and 5. **Index 6 is discarded too.**
>
> Entry 4 is the first disagreement (term 2 against term 3). Everything F holds after it was built on top of that different entry, so the whole tail goes, including positions where L has nothing to compare.
>
> A valid checksum and a successful sync prove that F stored those bytes faithfully. They do not prove the entries were committed. F alone held them, so they never reached a majority.

### Conceptual Why + Worked Example

#### Why walk backwards?

L does not know what F holds. It keeps two numbers for each follower, and they mean different things:

| Variable | Meaning | How it changes |
| --- | --- | --- |
| `next_index` | A **guess**: the next entry to send | Starts at leader's last index + 1. Moves down on rejection. |
| `match_index` | **Proven**: highest index known to agree | Moves up only on a success reply. |

Each request is a **probe**, a test of one position. It asks, "Do you hold the entry at `next_index - 1` with this term?" A rejection means the logs have not been shown to agree there, so L tries one position earlier.

The walk always ends. Index 0 is an imaginary entry with term 0 that every log shares.

#### The walk, step by step

```mermaid
sequenceDiagram
    participant L as Leader L
    participant F as Follower F
    L->>F: prev = index 5 term 3, entries none
    F-->>L: reject, my index 5 has term 2
    Note over L: next_index moves 6 to 5
    L->>F: prev = index 4 term 3, entries 5
    F-->>L: reject, my index 4 has term 2
    Note over L: next_index moves 5 to 4
    L->>F: prev = index 3 term 2, entries 4 and 5
    Note over F: cut 4 to 6, sync, write 4 and 5, sync
    F-->>L: success
    Note over L: match_index = 5, next_index = 6
```

| Probe | `next_index` | Previous entry tested | F holds | Result and reason |
| --- | --- | --- | --- | --- |
| 1 | 6 | (5, t3) | t2 | Reject. F changes nothing. |
| 2 | 5 | (4, t3) | t2 | Reject. Still no shared point. |
| 3 | 4 | (3, t2) | t2 | Accept. This is the last matching entry. |

After probe 3, F compares entry 4 (leader t3, own t2). They conflict, so F cuts from index 4 and appends L's entries 4 and 5.

The clients who sent `stock=9`, `price=40` and `stock=8` should never have been told "success", because those entries were never committed. Their outcome is **ambiguous** to them, and they retry with the same request identifier. If F had replied "success" after only its own disk write, that would be the split-brain bug: a write confirmed to a client and later erased.

#### The follower code

```c
/* Indexes start at 1. term_at(log, 0) returns 0.
   offset[i] is the byte position where record i starts.
   log->fd was opened with O_APPEND. */
bool handle_append(Log *log, uint64_t prev_index, uint64_t prev_term,
                   const Entry *ents, size_t n, uint64_t leader_commit)
{
    /* 1. Failed probe: change nothing. */
    if (prev_index > log->last || term_at(log, prev_index) != prev_term)
        return false;

    /* 2. Skip entries already present with the same term. */
    size_t i = 0;
    while (i < n && prev_index + 1 + i <= log->last
                 && term_at(log, prev_index + 1 + i) == ents[i].term)
        i++;

    if (i < n) {
        uint64_t at = prev_index + 1 + i;
        if (at <= log->last) {                  /* 3. real conflict */
            if (at <= log->commit) abort();     /* never cut committed data */
            if (ftruncate(log->fd, log->offset[at]) != 0) abort();
            if (fdatasync(log->fd) != 0) abort();   /* cut is durable */
            log->last = at - 1;
        }
        append_records(log, ents + i, n - i);   /* handles partial writes,
                                                   updates last and offset[] */
        if (fdatasync(log->fd) != 0) abort();   /* new tail is durable */
    }

    /* 4. Trust only what this request verified: up to prev_index + n. */
    uint64_t verified = prev_index + n;
    uint64_t c = leader_commit < verified ? leader_commit : verified;
    if (c > log->commit) log->commit = c;

    return true;    /* the success reply goes out only after the syncs */
}
```

Step 2 is the part people leave out. The `abort()` calls follow your earlier rule that a failed sync is fatal.

#### The leader code

```c
void on_append_reply(Peer *p, const Request *req, bool ok)
{
    if (req->id != p->inflight_id) return;      /* old or repeated reply */
    if (ok) {
        uint64_t m = req->prev_index + req->n;
        if (m > p->match_index) p->match_index = m;
        p->next_index = p->match_index + 1;
    } else if (p->next_index > p->match_index + 1) {
        p->next_index--;                        /* probe one step earlier */
    }
    if (!ok || p->next_index <= leader_last())
        send_from(p, p->next_index);            /* assigns a new inflight_id */
}
```

#### Why not just cut everything after `prev_index`?

It looks simpler: truncate after `prev_index`, then append whatever arrived. It gives the right answer in the walk above, and fails on a delayed message.

1. L's probe 3 (`prev=3`, entries 4 and 5) times out. L reconnects and resends. The resent copy succeeds, while the original sits unread in the old connection.
2. L appends entries 6 and 7, and F stores and acknowledges them. L records `match_index = 7`.
3. F now reads the original request. TCP delivered its bytes, but says nothing about *when* the application processes them.

| Follower rule | F's log after step 3 | Consequence |
| --- | --- | --- |
| Always cut after `prev_index` | 1 to 5 | Entries 6 and 7 are destroyed. L still counts F as holding them. |
| Cut only at a term conflict | 1 to 7 | 4 and 5 match and are skipped. Nothing changes. |

The second rule makes the handler **idempotent**: running a request again has no further effect. That is what at-least-once delivery requires.

### Faded Example

A new pair of logs, showing terms only:

| Index | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Leader** | 1 | 1 | 2 | 4 | 4 | 5 | 5 |
| **Follower** | 1 | 1 | 2 | 3 | 3 | none | none |

The leader starts with `next_index = 8`. The follower's commit index is 3.

> [!question] Faded Step 1: walk the probe  
> For each probe, give the previous entry tested as (index, term) and whether the follower accepts. Continue until the first success. Probe 1 is done for you: (7, 5), reject, because the follower has no index 7.

> [!check]- Answer & Why
>
| Probe | `next_index` | Tested | Result |
| --- | --- | --- | --- |
| 1 | 8 | (7, 5) | Reject: no entry |
| 2 | 7 | (6, 5) | Reject: no entry |
| 3 | 6 | (5, 4) | Reject: follower has term 3 |
| 4 | 5 | (4, 4) | Reject: follower has term 3 |
| 5 | 4 | (3, 2) | Accept |
>
> A missing entry and a wrong term both fail the same check. The leader reacts identically: step back one.

> [!question] Faded Step 2: apply the accepted request  
> Which entries are sent, which are discarded, and what are `match_index` and `next_index` afterwards?

> [!check]- Answer & Why  
> The leader sends entries 4 to 7. The follower finds a conflict at index 4, discards its entries 4 and 5, and appends 4 to 7. Then `match_index = 3 + 4 = 7` and `next_index = 8`.
>
> Indexes 6 and 7 are plain appends. Only 4 and 5 are discarded.

> [!question] Faded Step 3: restore the missing condition  
> What belongs in the blank, and what breaks if the loop only checks that an entry exists?
>
> 
>
```c
while (i < n && prev_index + 1 + i <= log->last
             && /* ______ */)
    i++;
```

> [!check]- Answer & Why  
> `term_at(log, prev_index + 1 + i) == ents[i].term`
>
> Without it, the follower treats any occupied slot as correct. It would keep its term 3 entries at 4 and 5, append 6 and 7 after them, and report success. The leader would then believe a false `match_index`.

### Boundary Conditions & Failure Modes

#### Two kinds of truncation

In ch07.it05 you truncated a torn tail during recovery. The file operation is the same, but the evidence differs.

|  | Torn tail | Conflicting suffix |
| --- | --- | --- |
| What is wrong | Record is incomplete or corrupt | Record is intact but belongs to a different history |
| Evidence | Local: length or CRC check fails | Remote: leader's term differs |
| When | Recovery | While handling an append |

#### Crash points during durable truncate and append

| Crash occurs | Possible log on disk | Why it is acceptable |
| --- | --- | --- |
| Before `ftruncate` | Old log | No success was sent. |
| After `ftruncate`, before the first sync | Old log or shortened log | Both are states the leader can probe. |
| During the new writes | Shortened log plus some new bytes | Recovery cuts any invalid tail. |
| After the second sync, before the reply | Repaired log | The resent request matches and is skipped. |

Keep the first `fdatasync`. POSIX does not promise that unsynced operations reach disk in the order you issued them. After a power loss you could find a new record 4 followed by old records 5 and 6, all with valid checksums: a log that no leader ever had.

One related trap: after a *process* crash, recovery may read records that exist only in the page cache. Call `fdatasync` on the recovered log before answering any request, or a skipped duplicate could be acknowledged without being durable.

If your log is split across several files and repair deletes one, sync the directory as well.

#### A leftover tail with no visible conflict

Suppose the leader's log ends at index 3, matching the follower, and the follower also holds old entries 4 and 5. A request with `prev=3` and no entries succeeds and **removes nothing**. The leader has offered no entry to conflict with them.

They are discarded later, when the leader sends a different entry 4. Until then, step 4 of the handler stops the follower from committing them, because `verified` is only 3.

#### Other limits

- **Cut at or below the commit index.** A correct system never asks for this. Stop the process and investigate. Because apply never passes commit, ordinary repair never has to undo applied state.
- **Slow backtracking.** One round trip per entry means 50,000 missing entries at 1 ms each cost about 50 seconds. A follower can include its last index in a rejection, letting the leader set `next_index` to the smaller of `next_index - 1` and `follower_last + 1`, while keeping it above `match_index`.
- **Stepping back too far.** With the correct handler this wastes bandwidth but removes nothing, because matching entries are skipped.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Terms by index. Leader: `[1, 1, 4, 4]`. Follower: `[1, 1, 2, 2, 2, 2]`, commit index 2.
>
> 1. List each probe from `next_index = 5` until success.
> 2. State which follower entries are discarded and give the final log.
> 3. The follower loses power just after the first `fdatasync`. What is on disk, and was anything committed lost?
> 4. After a full repair, a delayed request with `prev = (2, 1)` and no entries arrives. What changes?

> [!check]- Answer & Why
>
> 1. (4, 4) reject. (3, 4) reject. (2, 1) accept, with `next_index = 3`.
> 2. The first conflict is at index 3, so follower entries 3 to 6 are discarded. The final log is `[1, 1, 4, 4]`.
> 3. The disk holds `[1, 1]`. Nothing committed is lost, since the commit index was 2. The cut is durable, and the replacements have not been written yet.
> 4. Nothing changes. The probe passes, there are no entries to compare, and no conflict means no truncation. The commit index cannot move backwards either.

> [!question] Transfer: a tempting optimization  
> A teammate compares **commands** instead of terms in step 2, to avoid rewriting identical data. The leader has `INCR hits` at index 4 with term 3. The follower has `INCR hits` at index 4 with term 2. Both agree through index 3. Trace what happens when the leader sends entry 4, then entry 5.

> [!check]- Answer & Why  
> For entry 4, the follower sees the same command, skips it and reports success. The leader sets `match_index = 4`, but the follower still has term 2 there.
>
> For entry 5, the leader sends `prev = (4, 3)`. The follower rejects it. The leader will not step below `match_index + 1`, so it resends the same request indefinitely. Replication to this follower is stuck.
>
> Without that guard, it would step back, send entry 4, have it skipped again, and loop. The term records which leader's history an entry belongs to. Equal commands do not show equal histories.

### Retention Anchors

**Decision triggers**

- Probe rejected: change nothing on the follower, and move `next_index` back.
- Probe accepted: scan forward, skipping entries whose terms match.
- First term mismatch: cut from there to the end, sync, append, sync, then reply.
- No mismatch: cut nothing.

**Invariants**

- `next_index` is a guess. `match_index` is proof.
- `match_index < next_index`, and `match_index` never decreases under this leader.
- Entries at or below the commit index are never removed.
- A success reply describes data that is already durable.

**Error traps**

- "Always truncate after `prev_index`" lets a delayed request erase acknowledged entries.
- "Stored means keep" confuses a follower's disk with majority commitment.
- "The CRC passes, so the entry is right" confuses intact bytes with correct history.

**One-line model:** walk back to the last match, walk forward to the first conflict, and cut only from that conflict.
