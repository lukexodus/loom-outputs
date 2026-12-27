## Unaided Build: Static-Leader Replicated Store

### Advance Organizer

**Goal.** Starting from a blank file, build three copies of a key-value store that end up identical after followers crash and connections drop.

| Term | Meaning in this unit |
| --- | --- |
| Replica | One process holding its own log file and its own key-value state |
| Static leader | The one replica named leader on the command line. It never changes while you test |
| Converge | After faults stop, all replicas hold the same log and the same state |
| Invariant | A statement that must be true every time you check it |

**What you already have**

- **Crash-safe store (ch07.it09):** checksummed log records, a torn (half-written) tail cut off on recovery, and `fdatasync` before acknowledging.
- **Safe retries (ch08.it03):** a request identifier plus a deduplication table makes a repeated command take effect once.
- **Diverged follower repair (ch08.it07):** the previous-entry check and next-index backtracking find where two logs agree.
- **Persist before reply (ch08.it08):** a replica makes data durable before any message that claims to hold it.

**Use this procedure when** several machines must apply the same commands in the same order, one fixed node decides that order, and any follower may vanish and return.

**Defaults for this build:** C on Linux, three processes on one machine, the full log kept (no snapshots), and each client has at most one request outstanding.

> [!question] Entry Prediction  
> All three replicas hold entries 1 and 2. Follower F2 is killed. Entries 3 and 4 then commit on the leader and F1.
>
| Index | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Command | `ADD x 5` | `ADD x 1` | `SET x 100` | `ADD x 1` | `ADD x 2` |
>
> F2 restarts. The leader sends it the newest entry, number 5. F2's code appends whatever arrives and applies it. What value of `x` does F2 report, and what error appears?

> [!check]- Answer & Why  
> F2 reports `x = 8` (5 + 1 + 2). The leader reports `x = 103`. **No error appears.**
>
> F2 put the leader's entry 5 into its own position 3. Every checksum passes, because each record is intact. The records are simply in an incomplete history.
>
> "Resume from the newest entry" is wrong because an entry's meaning depends on every entry before it.

### Conceptual Why + Worked Example

#### Step 1: Decide what survives a crash

| State | Kept where | After restart |
| --- | --- | --- |
| Log entries (tag and command, at an index) | Disk | Reloaded |
| Commit index | Memory | 0, then learned again |
| Apply pointer, key-value state, dedup table | Memory | Empty, then rebuilt by applying |
| Leader's next and match index per follower | Memory | Reset on each connection |

This differs from your single-node store in one important way. There, recovery applied every valid record. Here, a valid record on a follower may never have committed. **On restart, load the log but apply nothing** until the leader says how far commit has reached.

The **tag** on each entry is compared only for equality in this build. It tells apart two different entries that sit at the same index.

#### Step 2: Recover the log

```c
#define MAX_CMD     64
#define MAX_BATCH   64
#define MAX_PENDING 1024
#define must(x) do { if (!(x)) { perror(#x); abort(); } } while (0)

typedef struct {
    uint64_t tag;
    uint32_t len;
    char     cmd[MAX_CMD];     /* "c7 12 ADD x 1": client, request no., op */
} Entry;

typedef struct {
    int      fd;               /* log file, opened with O_APPEND */
    Entry   *log;              /* calloc'd; slot 0 is an empty placeholder, tag 0 */
    off_t   *offset;           /* file position where each entry starts */
    uint64_t last, commit, applied;
    /* plus key-value state and dedup table */
} Replica;

void recover(Replica *r) {
    Entry e; uint64_t index; off_t end = 0, next_end;
    /* read_record returns 0 on a short record or bad CRC */
    while (read_record(r->fd, end, &next_end, &index, &e) &&
           index == r->last + 1) {
        r->offset[index] = end;
        r->log[++r->last] = e;
        end = next_end;
    }
    must(ftruncate(r->fd, end) == 0);   /* drop the torn tail */
    must(fdatasync(r->fd) == 0);        /* see below */
    r->commit = r->applied = 0;         /* apply nothing yet */
    state_clear(r);
}
```

**Why sync during recovery?** A process can be killed after `write` but before `fdatasync`. On restart the records are readable from the page cache, yet a power cut could still erase them. Without this sync, the replica might later acknowledge entries that are not durable.

As before, `fsync` the directory when you first create the log file.

#### Step 3: Handle a batch on the follower

The leader sends `(prev_index, prev_tag, leader_commit, n, entries)`. The follower answers `(ok, index)`. Your frame decoder must reject out-of-range `n`, lengths and indexes before this code runs.

```c
typedef struct {
    uint64_t prev_index, prev_tag, leader_commit;
    uint32_t n;
    Entry    entries[MAX_BATCH];
} Append;
typedef struct { int ok; uint64_t index; } Reply;

static void log_truncate_from(Replica *r, uint64_t i) {
    must(ftruncate(r->fd, r->offset[i]) == 0);
    must(fdatasync(r->fd) == 0);   /* cut is durable BEFORE writing over it */
    r->last = i - 1;
}

Reply on_append(Replica *r, const Append *m) {
    /* A. Previous-entry check: do we agree just before this batch? */
    if (m->prev_index > r->last ||
        r->log[m->prev_index].tag != m->prev_tag) {
        uint64_t hint = m->prev_index > r->last ? r->last
                                                : m->prev_index - 1;
        return (Reply){ .ok = 0, .index = hint };
    }
    /* B. Skip what we already hold. Cut only at a real conflict. */
    int dirty = 0;
    for (uint32_t i = 0; i < m->n; i++) {
        uint64_t idx = m->prev_index + 1 + i;
        if (idx <= r->last) {
            if (r->log[idx].tag == m->entries[i].tag) continue;
            must(idx > r->commit);          /* never cut committed data */
            log_truncate_from(r, idx);
        }
        log_append(r, &m->entries[i]);      /* full write, sets offset, last++ */
        dirty = 1;
    }
    /* C. Durable before the reply exists. */
    if (dirty) log_sync(r);                 /* fdatasync; failure is fatal */

    /* D. Commit only the prefix that THIS message verified. */
    uint64_t verified = m->prev_index + m->n;
    uint64_t c = m->leader_commit < verified ? m->leader_commit : verified;
    if (c > r->commit) r->commit = c;
    apply_up_to(r, r->commit);              /* in order, with dedup */
    return (Reply){ .ok = 1, .index = verified };
}
```

| Line of defense | Failure it prevents |
| --- | --- |
| A: previous-entry check | Gaps, and new entries attached to a different history |
| B: cut only on tag mismatch | A repeated or shorter batch deleting good entries |
| B: sync after cutting | A power cut leaving old records behind new ones |
| C: sync, then reply | Acknowledged entries that vanish |
| D: `min(leader_commit, verified)` | Applying a stale tail the leader has not checked |

#### Step 4: The log matching invariant check

> **Log matching:** if two logs hold an entry with the same index and tag, they hold the same command there, and they are identical at every earlier index.

**Why it holds.** The leader creates only one entry for a given index and tag, and never rewrites its own log. Empty logs agree. A follower extends its log only after agreeing on the previous entry, so agreement grows one verified batch at a time. Cutting a tail leaves the earlier part unchanged.

Line A *enforces* this while running. You also need an independent checker that *tests* it from the three files:

```c
/* a and b are loaded read-only: the checker must not repair anything */
int log_matching_ok(const Replica *a, const Replica *b) {
    uint64_t h = a->last < b->last ? a->last : b->last;
    while (h > 0 && a->log[h].tag != b->log[h].tag) h--;   /* highest shared */
    for (uint64_t i = 1; i <= h; i++)
        if (a->log[i].tag != b->log[i].tag ||
            a->log[i].len != b->log[i].len ||
            memcmp(a->log[i].cmd, b->log[i].cmd, a->log[i].len) != 0)
            return 0;
    return 1;
}
```

Passing this check does **not** prove convergence. A follower holding only entries 1 and 2 passes. Convergence also needs equal log lengths, identical entries and identical state.

#### Step 5: Follower restart catch-up

**Catch-up** means finding the last entry both sides agree on, then sending everything after it.

Take the leader from your prediction, with entries 3 to 5 tagged `t2`. F2 has an extra problem: its index 3 holds a stale `ADD x 7` tagged `t1`. This is the kind of leftover write you examined in the split-brain autopsy (ch08.it01). You can seed it into F2's file for testing.

On connecting, the leader guesses optimistically that F2 has everything (`next = 6`). On each rejection it sets `next = min(next - 1, hint + 1)`.

```mermaid
sequenceDiagram
    participant L as Leader (last 5, commit 5)
    participant F as F2 (restarted, commit 0)
    Note over F: holds 1/t1, 2/t1, 3/t1 (stale)
    L->>F: prev=5/t2, 0 entries
    F-->>L: reject, hint=3
    Note over L: next = min(5, 4) = 4
    L->>F: prev=3/t2, entries 4 and 5
    F-->>L: reject, hint=2
    Note over L: next = min(3, 3) = 3
    L->>F: prev=2/t1, entries 3, 4, 5
    Note over F: cut at 3, sync, append 3 to 5, sync
    F-->>L: ok, index=5
    Note over F: commit = min(5, 5), apply 1 to 5, x = 103
```

The hint skips over missing entries in one step. The tag check then walks back through conflicting ones.

Note why "resume after **my own** last entry" also fails. F2 would ask for entry 4, keep the stale `ADD x 7`, never see `SET x 100`, and report `x = 16`.

### Faded Example

Now complete the leader. It keeps **one batch in flight per follower**, meaning it waits for a reply before sending the next.

```c
typedef struct { int fd; uint64_t next, match; int inflight; } Peer;

void send_next(Replica *r, Peer *p) {
    if (p->fd < 0 || p->inflight) return;
    Append m = { .prev_index    = p->next - 1,
                 .prev_tag      = r->log[p->next - 1].tag,
                 .leader_commit = r->commit };
    while (m.n < MAX_BATCH && p->next + m.n <= r->last) {
        m.entries[m.n] = r->log[p->next + m.n];
        m.n++;
    }
    queue_frame(p, &m);          /* length-prefixed, bounded output buffer */
    p->inflight = 1;
}

void on_connect(Replica *r, Peer *p) {
    reset_buffers(p);            /* discard half-sent and half-read frames */
    p->next     = ___A___;
    p->match    = ___B___;
    p->inflight = ___C___;
    send_next(r, p);
}

void on_reply(Replica *r, Peer *p, Peer peer[2], Reply rep) {
    p->inflight = 0;
    if (rep.ok) {
        p->match = ___D___;
        p->next  = p->match + 1;
        advance_commit(r, peer);
    } else {
        p->next = ___E___;
    }
    if (!rep.ok || p->next <= r->last) send_next(r, p);
}

void advance_commit(Replica *r, Peer peer[2]) {
    uint64_t a = r->last;        /* only called once r->last is synced */
    uint64_t b = peer[0].match, c = peer[1].match;
    uint64_t m = ___F___;
    if (m > r->commit) {
        r->commit = m;
        apply_up_to(r, m);
        answer_waiting_clients(r);
    }
}

/* One pass of the event loop: all client requests that are ready */
void on_client_batch(Replica *r, Peer peer[2], Request *q, int count) {
    for (int i = 0; i < count; i++) {
        if (r->last - r->commit >= MAX_PENDING) reply_busy(&q[i]);
        else append_and_remember_waiter(r, &q[i]);
    }
    log_sync(r);                 /* one sync covers the whole batch */
    send_next(r, &peer[0]);
    send_next(r, &peer[1]);
}
```

Also call `send_next` on a short timer, for example every 100 ms. With nothing new to send, this delivers an empty batch that carries the latest commit index.

> [!question] Fill blanks A to F  
> For each one, name the bug that a wrong value would cause.

> [!check]- Answer & Why
>
| Blank | Value | Why |
| --- | --- | --- |
| A | `r->last + 1` | An optimistic guess. The previous-entry check corrects it. Using 1 is also correct but resends the whole log |
| B | `0` | Nothing is confirmed on this connection. The follower's disk may have been replaced |
| C | `0` | A reply lost with the old connection will never arrive. Leaving 1 stalls this follower forever |
| D | `rep.index` | Only the follower's reply shows what it holds durably. `r->last` may include entries never delivered |
| E | `min(p->next - 1, rep.index + 1)` (use your `min_u64`) | Always moves back at least one, and jumps further when the follower is short |
| F | `max(min(a,b), min(max(a,b), c))` | The middle value of three: the highest index held by at least two replicas, a majority |
>
> **On D and TCP:** a successful socket write means your own kernel accepted the bytes. A TCP acknowledgment means the other kernel received them. Neither means the follower processed or saved them. Only the application reply does.

### Boundary Conditions & Failure Modes

| Situation | What happens | What you do |
| --- | --- | --- |
| Both followers down | Commit stops | Reply `BUSY` at the pending limit. Unanswered requests have an unknown outcome, so clients retry with the same identifier |
| Connection stays open but nothing arrives | `inflight` stays 1 | Set a reply deadline, then close and reconnect |
| Follower accepts a new leader connection | Old buffered frames may still exist | Close the old connection and discard its buffers |
| Retry arrives while the first copy is uncommitted | Command is logged twice | Deduplicate at apply time, in log order |
| `fdatasync` on the event loop | All connections wait for the disk | Batch per loop pass and measure the lag. A non-blocking style of code does not make this call non-blocking |
| Long conflicting tail | One round trip per conflicting entry | Acceptable here |
| Leader trims its log behind a snapshot | A far-behind follower cannot catch up from entries | Keep the full log. Snapshot transfer is outside this build |
| Leader's disk is lost | It may reuse indexes, and log matching breaks | This design cannot recover safely. Do not restart it as leader with an empty log |

> [!question] The longer follower  
> The leader's log ends at index 3, all committed. F2 matches through 3 but also holds stale entries 4, 5 and 6. No new writes arrive. After reconnecting:
>
> 1. Does F2 cut the tail?
> 2. Does it apply the tail?
> 3. What removes it?

> [!check]- Answer & Why
>
> 1. No. The leader sends `prev=3` with no entries. The check passes and there is nothing to conflict with.
> 2. No. `verified = 3`, so F2's commit cannot pass 3. The tail is harmless while unapplied.
> 3. The next write. The leader's entry 4 has a different tag, so F2 cuts from 4 and appends.
>
> So a convergence test must **send one final write after healing** before comparing logs.
>
> Replacing `verified` with `r->last` in line D is a hidden bug. A small catch-up batch could verify only through 3 while the leader's commit is higher, and F2 would apply stale entries. Test with `MAX_BATCH` set to 1 to stress this path.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted build  
> Close this page. From a blank file, write `replica` and `logcheck`.
>
> **Build in this order, testing each stage before the next:**
>
> 1. Log, recovery and `logcheck`.
> 2. Deterministic apply with dedup, plus a printable state summary (applied index and values).
> 3. Follower handler, tested with hand-made messages and no sockets, including the same batch twice.
> 4. Leader bookkeeping, tested the same way.
> 5. Framing and event loop.
> 6. Fault script, using named kill points as in your crash-injection work (ch07.it08).
>
> **Workload:** every request is `ADD n 1` with a unique identifier. The client records each identifier that got `OK`.
>
| Test | Fault to inject |
| --- | --- |
| T1 | `kill -9` F2 under load. Restart it after 1,000 more commits |
| T2 | Kill F2 after `write`, before `fdatasync`. Repeat, also erasing the unsynced bytes to imitate power loss |
| T3 | Kill F2 after `fdatasync`, before replying |
| T4 | Cut the connection mid-frame, and again just before a reply |
| T5 | Seed F2 with a stale, conflicting tail |
| T6 | Stop both followers, keep writing, then restart them |
| T7 | `kill -9` the leader under load and restart it |
>
> **Pass, after every test:** heal, send one final write, wait until all three have applied it, then show:
>
> - `log_matching_ok` holds for all three pairs.
> - The three logs are identical.
> - The three state summaries are identical.
> - Every `OK` identifier is in every log.
> - `n` equals the number of distinct identifiers in the log.
>
> Before running, write down which line of your code each test is meant to exercise.

> [!check]- Answer & Why
>
| Test | What it should prove |
| --- | --- |
| T1 | Catch-up from the last agreeing entry, not from the newest |
| T2 | No reply depends on unsynced data, and recovery syncs what it loads |
| T3 | Entries already held are skipped, not duplicated or cut |
| T4 | Connection state is fully reset |
| T5 | Conflicts are cut durably and never applied |
| T6 | Nothing is acknowledged without a majority, and pending work stays bounded |
| T7 | The leader rebuilds commit from replies, and retries apply once |
>
> **If a test fails, start here:**
>
| Failure signature | Likely cause |
| --- | --- |
| Follower stays behind forever after a cut | `inflight` or a buffer was not reset |
| Same index and tag, different command | Leader reused an index, or a decoding bug |
| Logs identical, state differs | Apply is nondeterministic, or state and dedup table were not rebuilt together |
| `OK` identifier missing | Replied or counted before syncing, or `match` set from something other than a reply |
| Follower log shrinks on a repeated batch | It cuts without checking tags |
| Log file has a block of zeros after a cut | Log not opened with `O_APPEND`, so the write position stayed past the new end |
>
> A passing run shows that these faults, at these moments, did not break your code. It does not prove that no other timing can.

> [!question] Transfer: the search indexer  
> A search indexer reads a database's ordered change log and updates its own index.
>
> 1. After a restart it subscribes at "latest". What breaks?
> 2. You change it to save position 5000. The database is then restored from a backup ending at position 4800, and takes new writes up to 5200. The indexer resumes at 5001. What breaks, and what check would catch it?

> [!check]- Answer & Why
>
> 1. Every change made while it was down is skipped. Later updates may apply to records the index never received, often with no error.
> 2. Position 5001 now belongs to a different history. The indexer keeps changes the database no longer has (4801 to 5000) and misses the new ones (4801 to 5000 after the restore). A position alone does not identify an entry.
>
> Save the position **and** an identifier of that record that differs between histories, updated atomically with the index. Verify both before resuming. This is the previous-entry check.
>
> The indexer also differs from your follower. It may already have applied changes that were later lost, and it cannot undo them by cutting a log. It likely needs a rebuild. Your follower avoids this by applying only committed entries.

### Retention Anchors

**Decision triggers**

- A follower restarts or reconnects: find the last agreeing `(index, tag)`. Never start from "newest".
- About to send a reply or count a copy: ask what is durable at this moment.
- A connection dies: reset everything that belonged to it.

**Invariants**

- Same index and tag means identical logs up to that index.
- Follower commit never passes what the current message verified.
- Applied ≤ commit ≤ last, on every replica.
- A committed entry is never cut.

**Common traps**

- Applying the whole log at follower startup.
- Truncating after `prev_index` without comparing tags.
- Treating a successful socket write as a saved entry.
- Testing convergence without a final write.
- Trusting a checker that shares the repair step with the code it checks.
