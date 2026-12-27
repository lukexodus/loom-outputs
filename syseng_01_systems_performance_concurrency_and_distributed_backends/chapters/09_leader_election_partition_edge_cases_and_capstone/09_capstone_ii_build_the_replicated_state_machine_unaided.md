## Capstone II: Build the Replicated State Machine Unaided

### Advance Organizer

**Goal.** Starting from a blank file, you deliver a three-node key-value service that has bounded memory, survives crashes and elects its own leader. For every mechanism, you can name the **invariant** (a statement that must always be true) that it protects.

A **replicated state machine** is a program whose state changes only by applying commands in order, copied onto several machines. The same commands in the same order give the same state everywhere.

| Prerequisite | One-sentence refresher |
| --- | --- |
| ch04.it07: lock, shard or lock-free | Choose a concurrency design from the measured access pattern. |
| ch07.it09: crash-safe store | A record is safe on one node once it is written, checksummed and flushed with `fdatasync`, and replay can rebuild state from it. |
| ch09.it07: partition testing | A virtual clock, a random seed and a simulated lossy network let a failing run replay exactly. |
| ch09.it08: diagnose and refactor | Find the bottleneck with evidence before changing code. |

This unit joins three earlier ideas: overload defense (ch05.it09), group commit (ch07.it06) and persist-before-reply (ch08.it08).

**When this applies:** you own state that must survive crashes and agree across machines. In production, prefer a well-tested consensus implementation. Here you build one so you know what it promises.

**Defaults for this build:** C11, POSIX and pthreads; three fixed members; `PUT`, `GET` and `INCR` commands; one outstanding request per client. Changing membership, compacting the log and shipping snapshots to followers are out of scope.

> [!question] Entry Prediction  
> Each request thread does this: lock a global mutex, append to the log, `write` and `fdatasync` (4 ms), `send` to both followers, unlock, reply OK. With 8 closed-loop clients (each waits for its reply before sending again) and 8 threads, it completes about 249 writes/s.
>
> 1. You raise both clients and threads to 32. What happens to throughput and latency?
> 2. A teammate moves `fdatasync` to a background thread and replies immediately. It gets much faster. What broke?
> 3. `send` succeeded for both followers. Do they have the write?

> [!check]- Answer & Why
>
> 1. Throughput stays near 249/s, because only one thread can be in the 4.02 ms critical section: $1/0.00402 \approx 249$. By $L = \lambda W$, latency is $W = L/\lambda$, so it rises from $8/249 \approx 32$ ms to $32/249 \approx 129$ ms. More threads only lengthen the queue.
> 2. An acknowledged write may exist only in the **volatile page cache**. A power loss erases it.
> 3. Not necessarily. `send` returning means your own kernel accepted the bytes. Even a TCP acknowledgment only means the remote kernel has them. The remote process may crash before it reads, saves or applies them. Only an application reply sent after its `fdatasync` says "saved".

### Conceptual Why + Worked Example

#### Step 0: Read the wreckage first

These five traces are illustrative. Each is a failure your design must rule out.

```text
TRACE 1: mutex convoy (simplified from strace -f -tt -T)
T1      fdatasync(5) = 0                    <0.004012>   holds kv_mu
T2..T8  futex(FUTEX_WAIT, kv_mu)            waiting
T1      futex(FUTEX_WAKE)                   unlock
T2      fdatasync(5) = 0                    <0.003987>   T1, T3..T8 queue again

TRACE 2: unbounded queue (arrive 5,000/s, complete 4,000/s, 2 KiB per item)
t=0 s     queue 0         RSS 200 MiB
t=60 s    queue 60,000    RSS 317 MiB    newest item will wait 15 s
t=524 s   queue 524,000   about 1 GiB of queued items -> OOM kill

TRACE 3: two nodes both believe they lead ("split brain")
term 4    A leads, x=1 committed
          partition: {A} | {B, C}
term 5    B wins with C; client 2 writes x=2; B replies OK
          client 1 asks A for x; A answers 1 from memory        STALE

TRACE 4: missing fsync
write(wal, "PUT y=7") = ok ; reply OK ; power cut
recovery: y is absent, or half a record fails its checksum

TRACE 5: blocked leader
t=0       leader's core thread calls fdatasync itself; disk stalls 600 ms
t=0..600  no heartbeats leave A
t=200     B times out, starts term 5, wins with C
t=600     A wakes, sends term-4 messages, is rejected, steps down
```

Trace 5 is not cured by `async`/`await`. `await` lets other work run only where the called code actually suspends. A blocking `fdatasync` or a long CPU loop inside an `async` function still holds the event-loop thread.

#### Step 1: Write the end-to-end correctness contract

An **end-to-end correctness contract** is a short list of promises, stated in terms of what a client can observe. Each must hold from the client's send to the client's receipt, across threads, disk, network, crashes and overload.

| Clause | Promise | Trace it rules out |
| --- | --- | --- |
| **K1 Kept** | A write answered OK survives every later restart and leader change. | 4 |
| **K2 Fresh** | A read reflects every write answered OK before the read began. | 3 |
| **K3 Once** | A request ID changes state at most once, however often it is sent. | retries |
| **K4 Honest** | Each reply means OK, NOT DONE (this attempt had no effect) or UNKNOWN. | ambiguous timeouts |
| **K5 Bounded** | Every queue and table has a fixed limit; overload causes refusals, not growth. | 2 |

**Failure assumption:** messages may be lost, delayed, duplicated or reordered. Nodes may crash and restart. Flushed data stays on disk, and no node lies deliberately.

K1 to K4 are **safety** promises and must hold under any number of those crashes and partitions. Progress (**liveness**) needs two of the three nodes running and connected. Traces 1 and 5 are performance problems, and trace 5 also damages liveness.

#### Step 2: Choose a shape you can attack

```mermaid
flowchart LR
    C["Client I/O threads"] -->|"bounded client inbox"| CORE["Core thread: owns all consensus state"]
    P["Peer I/O threads"] -->|"bounded peer inbox, served first"| CORE
    CORE -->|"bounded WAL queue"| W["WAL thread: write then fdatasync"]
    W -->|"durable LSN, one number"| CORE
    CORE -->|"bounded per-peer buffer"| P
    CORE -->|"bounded replies"| C
```

- **One core thread owns consensus state.** Log order must be decided in one place, so more threads would only contend there. Single ownership also removes lock-order bugs between term, vote, log and commit index.
- **The core never does blocking I/O.** It hands disk work to the WAL (write-ahead log) thread.
- **The core is a function, `step(node, event)`.** A simulator can feed it events in any order, which makes fault testing possible.

| Full structure | Action | Why this is safe |
| --- | --- | --- |
| Client inbox, pending table, log | Reply NOT DONE | Nothing was appended. |
| Peer inbox, peer buffer, held messages | Drop the whole message | The protocol already tolerates loss. |
| WAL queue | Core checks space *before* appending | The core never waits on the WAL thread. |

Peer traffic has its own inbox so that a client flood cannot crowd out heartbeats.

#### Step 3: Write the spine

The code below is the safety-critical core. Framing, sockets, message constructors and small table helpers are left for you to write from earlier units. It has not been compiled as one program.

**3a. State and the gate.** An **LSN** (log sequence number) here is a record's position in *this node's* WAL. A log index can be overwritten and reused; the LSN only moves forward.

```c
#define NODES        3
#define LOG_CAP      65536   /* hard memory bound; no compaction */
#define MAX_INFLIGHT 512     /* appended but not yet committed   */
#define MAX_BATCH    64

typedef struct {
    uint64_t term, lsn;
    uint64_t client_id, client_seq;
    struct cmd cmd;                          /* fixed size */
} entry;

typedef struct {
    int id;
    uint64_t term; int voted_for;            /* persistent; -1 = no vote */
    entry log[LOG_CAP];                      /* persistent; 1-based, log[0] zeroed */
    uint64_t last_index;
    enum { FOLLOWER, CANDIDATE, LEADER } role;   /* volatile from here */
    uint64_t commit, applied;
    uint64_t next[NODES], match[NODES];
    int busy[NODES];                         /* an append awaits its reply */
    unsigned votes;                          /* bit set of yes votes */
    uint64_t next_lsn, hard_lsn, durable_lsn, hb_round;
} node_t;

/* THE GATE: a message that claims something about my disk waits for it. */
static void send_after(node_t *n, int to, uint64_t need_lsn, msg m) {
    if (need_lsn <= n->durable_lsn) net_try_send(to, &m);  /* full: drop */
    else held_push(n, to, need_lsn, m);                    /* full: drop */
}

static void on_durable(node_t *n, uint64_t lsn) {
    n->durable_lsn = lsn;
    held_release(n);   /* needs need_lsn <= lsn; discard if m.term != n->term */
    if (n->role == LEADER) advance_commit(n);
}

static void persist_hard(node_t *n) {        /* term and vote */
    n->hard_lsn = ++n->next_lsn;
    wal_push_hard(n->hard_lsn, n->term, n->voted_for);
}

static void log_append(node_t *n, entry e) {
    uint64_t i = ++n->last_index;
    e.lsn = ++n->next_lsn;
    n->log[i] = e;
    wal_push_entry(i, &e);                   /* copies; caller checked space */
}
```

The gate is persist-before-reply, turned into one function. Holding a message does not hold a thread.

**3b. Group commit and recovery.** Whatever queued during the previous `fdatasync` forms the next batch, so batches grow with load without a timer.

```c
/* WAL thread loop */
pthread_mutex_lock(&w->mu);
while (w->count == 0) pthread_cond_wait(&w->nonempty, &w->mu);
size_t len = wal_drain(w, buf, sizeof buf, &last_lsn);  /* whole records */
pthread_mutex_unlock(&w->mu);                /* no I/O under the lock */

if (write_all(w->fd, buf, len) != 0 || fdatasync(w->fd) != 0) abort();

pthread_mutex_lock(&inbox.mu);
inbox.durable_lsn = last_lsn;                /* a level, not a queued event */
pthread_cond_signal(&inbox.cv);
pthread_mutex_unlock(&inbox.mu);
```

```c
/* Recovery. Start with term 0, voted_for -1, empty log. */
while (read_valid_record(fd, &r)) {          /* length and CRC check out */
    if (r.type == HARD) { n->term = r.term; n->voted_for = r.voted_for; }
    else {                                   /* entry i replaces i and all after */
        if (r.index == 0 || r.index > n->last_index + 1 || r.index >= LOG_CAP)
            abort();
        n->log[r.index] = r.entry;
        n->log[r.index].lsn = r.lsn;
        n->last_index = r.index;
    }
    last_lsn = r.lsn;
    good_end = lseek(fd, 0, SEEK_CUR);
}
if (ftruncate(fd, good_end) != 0 || fdatasync(fd) != 0) abort();
n->next_lsn = n->hard_lsn = n->durable_lsn = last_lsn;
n->role = FOLLOWER; n->commit = n->applied = 0;
```

The final `fdatasync` matters. After a process crash, replay can read bytes that are still only in the page cache. You must not treat them as durable until flushed.

**3c. Leader write path.**

```c
static void on_put(node_t *n, const event *ev) {   /* PUT and INCR */
    if (n->role != LEADER) { reply(ev->conn, NOT_DONE_REDIRECT); return; }
    if (n->last_index - n->commit >= MAX_INFLIGHT ||
        n->last_index + 64 >= LOG_CAP ||       /* keep room for no-ops */
        wal_free() < 2 || pending_full()) {
        reply(ev->conn, NOT_DONE_BUSY); return;
    }
    /* POINT OF NO RETURN: from here the answer is OK or UNKNOWN. */
    log_append(n, make_entry(n->term, ev));
    pending_add(n->last_index, n->term, ev->conn);
    replicate_all(n, 0);                       /* replicate() for each peer */
}

static void replicate(node_t *n, int p, int force) {
    if (n->busy[p] && !force) return;          /* let entries form a batch */
    uint64_t prev = n->next[p] - 1;
    msg m = make_append(n, prev, n->log[prev].term, n->commit, n->hb_round);
    copy_entries(&m, n, prev + 1, MAX_BATCH);
    n->busy[p] = 1;
    send_after(n, p, n->hard_lsn, m);          /* may precede MY entry fsync */
}
```

The leader may send entries before its own flush finishes. This is safe only because it does not count *itself* until they are durable (3e). The heartbeat calls `replicate` with `force = 1`, which recovers from lost replies.

**3d. Follower path.**

```c
static void on_append(node_t *n, const msg *m) {   /* newer term already adopted */
    if (m->term < n->term) {
        send_after(n, m->from, n->hard_lsn, append_fail(n, m)); return;
    }
    n->role = FOLLOWER;
    reset_election_timer(n);
    if (m->prev_index > n->last_index ||
        n->log[m->prev_index].term != m->prev_term) {
        send_after(n, m->from, n->hard_lsn, append_fail(n, m)); return;
    }
    if (m->prev_index + m->count >= LOG_CAP || wal_free() < m->count) return;

    for (unsigned k = 0; k < m->count; k++) {
        uint64_t i = m->prev_index + 1 + k;
        if (i <= n->last_index && n->log[i].term == m->entries[k].term)
            continue;                          /* already have it */
        assert(i > n->commit);                 /* never cut committed history */
        n->last_index = i - 1;                 /* drop conflicting suffix */
        log_append(n, m->entries[k]);
    }
    uint64_t matched = m->prev_index + m->count;
    uint64_t c = m->commit < matched ? m->commit : matched;
    if (c > n->commit) n->commit = c;

    uint64_t need = n->log[matched].lsn > n->hard_lsn
                  ? n->log[matched].lsn : n->hard_lsn;
    send_after(n, m->from, need, append_ok(n, m, matched));
}
```

A retransmitted message writes nothing, yet its acknowledgment may still have to wait. So the gate uses the LSN of the entry being acknowledged, not "whatever I wrote just now".

**3e. Commit and apply.**

```c
static uint64_t durable_index(const node_t *n) {
    uint64_t i = n->last_index;
    while (i && n->log[i].lsn > n->durable_lsn) i--;
    return i;
}

static void advance_commit(node_t *n) {
    n->match[n->id] = durable_index(n);        /* my vote needs my disk */
    for (uint64_t i = n->last_index; i > n->commit; i--) {
        if (n->log[i].term != n->term) break;  /* current-term rule */
        int have = 0;
        for (int p = 0; p < NODES; p++) have += n->match[p] >= i;
        if (2 * have > NODES) { n->commit = i; break; }
    }
}

static void on_append_reply(node_t *n, const msg *m) {
    if (n->role != LEADER || m->term < n->term) return;
    int p = m->from;
    n->busy[p] = 0;
    record_round_echo(n, p, m->round);
    if (m->ok) {
        if (m->matched > n->match[p]) n->match[p] = m->matched; /* never back */
        n->next[p] = n->match[p] + 1;
        advance_commit(n);
    } else if (n->next[p] > n->match[p] + 1) n->next[p]--;
    if (!m->ok || n->next[p] <= n->last_index) replicate(n, p, 0);
}

static result sm_apply(const entry *e) {
    if (e->cmd.op == NOOP) return OK_EMPTY;
    client_t *c = client_slot(e->client_id);   /* fixed-size table */
    if (!c) return REFUSED_TABLE_FULL;         /* same on every node */
    if (e->client_seq <= c->last_seq) return c->last_result;
    c->last_seq = e->client_seq;
    return c->last_result = kv_execute(&e->cmd);
}

static void apply_committed(node_t *n) {
    while (n->applied < n->commit) {
        entry *e = &n->log[++n->applied];
        result r = sm_apply(e);
        pending_complete(n->applied, e->term, r);  /* term differs: UNKNOWN */
    }
}
```

Duplicate detection happens **inside apply**, because a retried request can legitimately appear twice in the log.

**3f. Election and dispatch.**

```c
static void start_election(node_t *n) {
    if (n->role == LEADER || n->last_index + 1 >= LOG_CAP) return;
    n->term++; n->voted_for = n->id;
    n->role = CANDIDATE; n->votes = 1u << n->id;
    persist_hard(n);
    for (int p = 0; p < NODES; p++)
        if (p != n->id) send_after(n, p, n->hard_lsn, request_vote(n));
    reset_election_timer(n);                   /* new random duration */
}

static void on_request_vote(node_t *n, const msg *m) {
    uint64_t lt = n->log[n->last_index].term;
    int up_to_date = m->last_term > lt ||
        (m->last_term == lt && m->last_index >= n->last_index);
    int grant = m->term == n->term && up_to_date &&
        (n->voted_for == -1 || n->voted_for == m->from);
    if (grant) {
        if (n->voted_for == -1) { n->voted_for = m->from; persist_hard(n); }
        reset_election_timer(n);
    }
    send_after(n, m->from, n->hard_lsn, vote_reply(n, grant));
}

static void on_vote_reply(node_t *n, const msg *m) {
    if (n->role != CANDIDATE || m->term != n->term || !m->granted) return;
    n->votes |= 1u << m->from;                 /* duplicates count once */
    if (2 * __builtin_popcount(n->votes) <= NODES) return;
    n->role = LEADER;
    for (int p = 0; p < NODES; p++) {
        n->next[p] = n->last_index + 1; n->match[p] = 0; n->busy[p] = 0;
        reset_round_echo(n, p);
    }
    log_append(n, noop_entry(n->term));        /* new-leader no-op */
    replicate_all(n, 1);
}

static void step(node_t *n, const event *ev) {
    if ((is_peer(ev) || ev->type == EV_ELECTION_TIMEOUT) && wal_free() < 2)
        return;                                /* dropping is safe */
    if (is_peer(ev) && ev->m.term > n->term) { /* one rule, one place */
        n->term = ev->m.term; n->voted_for = -1; n->role = FOLLOWER;
        persist_hard(n);
        pending_fail_all(UNKNOWN); reads_fail_all();
    }
    dispatch(n, ev);       /* handlers above, EV_DURABLE, EV_HEARTBEAT */
    apply_committed(n);
    serve_reads(n);        /* you complete this in the Faded Example */
}
```

The core is the only producer for the WAL queue, so free space can only grow between `wal_free()` and the push.

#### Follow one write end to end

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader core
    participant LW as Leader WAL
    participant F as Follower core
    participant FW as Follower WAL
    C->>L: INCR k with request ID
    L->>LW: queue record
    L->>F: AppendEntries
    F->>FW: queue record
    LW-->>L: durable, leader now counts itself
    Note over F: ack is held at the gate
    FW-->>F: durable
    F->>L: ack with match index
    Note over L: two of three durable, commit and apply
    L->>C: OK
```

The two flushes can overlap, so the write does not pay for them one after the other.

#### Step 4: Build in gated stages

Do not start a stage until the previous gate passes. Each gate is a test you keep running.

| Stage | Build | Gate |
| --- | --- | --- |
| 1 | Bounded inboxes, `step`, in-memory store | Flood it: memory levels off, NOT DONE appears |
| 2 | WAL and recovery (sync the new file's directory too) | Kill at every write and sync boundary, discarding unsynced bytes |
| 3 | WAL thread and gate | Stage 2 tests still pass |
| 4 | Replication with a fixed leader | Logs match despite drops and duplicates |
| 5 | Election and no-op | At most one leader per term across seeds |
| 6 | Request IDs, redirect, reads | K2 and K3 checks pass |
| 7 | Profile and optimize | All gates pass again, with before-and-after evidence |

#### Step 5: Defend the design under fault injection

A **design defense under fault injection** is an argument you can run. It has four parts:

1. **Claim:** the invariant.
2. **Guard:** the lines that enforce it.
3. **Attack:** the fault schedule that targets it.
4. **Evidence:** the checker passes with the guard and *fails when you remove it*.

The fourth part matters because a test that never fails may never have reached the danger.

| Claim | Guard to remove | Attack | Expected violation |
| --- | --- | --- | --- |
| K1 | `send_after` waiting | Power-cut a follower after its ack | OK write missing later |
| K1 | Up-to-date vote check | Isolate a node, write, heal, let it campaign | Stale node erases writes |
| One leader per term | Persisting `voted_for` | Crash a voter after it grants; offer a second candidate | Two leaders |
| K2 | Majority check for reads | Partition the old leader, write through the new one | Stale value |
| K3 | Duplicate check in apply | Lose the OK reply, then retry | `INCR` applied twice |
| K4 | Refuse only before append | Time out an appended write | "NOT DONE" write appears |
| K5 | Capacity checks | Slow disk plus 3 times capacity, open-loop | High-water mark keeps growing |

Test K3 with `INCR`. Repeating a `PUT` gives the same value and can hide the bug.

`kill -9` does **not** simulate power loss, because the page cache survives the process. Your simulated disk must discard unsynced bytes. Passing many seeds is strong evidence, not proof.

#### Step 6: Prove the speed

```bash
gcc -O2 -g -fno-omit-frame-pointer -pthread node.c -o node
perf record -F 99 -g -p $PID -- sleep 30               # on-CPU stacks
sudo offcputime-bpfcc -df -p $PID 30 > off.folded      # blocked stacks
strace -f -c -p $PID                                   # syscall counts; slows target
```

An on-CPU flame graph barely shows trace 1, because the waiting threads are not running. The off-CPU graph shows them.

| Evidence | Convoy build | Target shape |
| --- | --- | --- |
| Widest blocked stacks | Request threads on the mutex | Idle waits for new work; WAL thread in `fdatasync` |
| `fdatasync` calls per committed write on the leader | about 1 | well below 1 under load |

Illustrative estimate: at 4 ms per flush and 64 records per batch, the disk limit is $64/0.004 = 16{,}000$ records/s. Replication here allows one batch per follower at a time. If a round trip plus follower flush takes 4.5 ms, that limit is about $64/0.0045 \approx 14{,}200$/s, so it binds first. At that rate, 512 in-flight writes mean roughly $512/14{,}200 \approx 36$ ms in the system.

**"We can add optimizations later" is false unless each one is rechecked against the contract.**

| Optimization | Clause at risk | What must remain true |
| --- | --- | --- |
| Group or background flush | K1 | Claims wait for the right LSN |
| Send before local flush | K1 | Leader counts itself only when durable |
| Read from memory | K2 | Leadership confirmed and state applied |
| Expire slow requests | K4 | Only before append may you say NOT DONE |
| Several batches in flight per follower | K1 | `match` advances only on replies, with term checks |

### Faded Example: a fast read that stays fresh

The tempting code is `if (n->role == LEADER) reply(kv_get(key));`. Trace 3 shows why it fails. You could put every read through the log, which is simple and correct. The alternative below skips the disk write. Fill in the four blanks.

```c
static void on_get(node_t *n, const event *ev) {
    if (n->role != LEADER) { reply(ev->conn, NOT_DONE_REDIRECT); return; }
    if (/* (1) */) { reply(ev->conn, NOT_DONE_BUSY); return; }
    reads_push(n, (pending_read){
        .conn = ev->conn, .key = ev->key, .term = n->term,
        .read_index = /* (2) */,
        .round = ++n->hb_round });
    replicate_all(n, 1);              /* followers echo the round number */
}

static void serve_reads(node_t *n) {
    for_each_read(n, r) {
        if (r->term == n->term &&
            /* (3) */ &&
            /* (4) */)
            reply_and_remove(n, r, kv_get(r->key));
    }
}
```

> [!question] Fill blanks 1 to 4  
> For each, say which stale-read schedule it prevents.

> [!check]- Answer & Why
>
> 1. `n->log[n->commit].term != n->term || reads_full(n)`. Until its no-op commits, a new leader may not know how far commitment had reached. The second test keeps the table bounded.
> 2. `n->commit`. Every write answered OK before this read arrived is at or below this index.
> 3. `2 * (1 + peers_echoing_at_least(n, r->round)) > NODES`. A majority, counting yourself, must confirm your term *after* the read arrived. An older heartbeat reply could predate a new leader.
> 4. `n->applied >= r->read_index`. Committed is not enough; the value you return comes from applied state.
>
> A partitioned old leader never gets the echo in (3), so it cannot answer. Its client should time out and try another node, which is safe for a read.

### Boundary Conditions & Failure Modes

| Failure mode | What goes wrong | Response |
| --- | --- | --- |
| Core blocks on disk or heavy CPU work | Late heartbeats, repeated elections (trace 5) | Move the work off the core or split it into chunks |
| Core waits on a full WAL queue while WAL thread waits on a full inbox | **Circular wait**: both stop | Core never blocks; durable LSN is one overwritable number |
| `fdatasync` reports failure | The page cache may no longer reflect what is on disk | Abort; treat that disk as suspect before rejoining |
| Bad checksum followed by valid records | This is mid-log damage, not a torn tail | Stop and replace the node; the simple replay above does not detect this |
| Log reaches `LOG_CAP` | Writes are refused, and eventually elections stop | An accepted limit here; a long-running service needs compaction |
| NOT DONE on a *retry* | Says nothing about the earlier attempt | Client keeps the same ID and treats the outcome as unresolved |
| Client table fills | New client IDs are refused | Expiry, if added, must go through the log so nodes agree |
| Isolated node rejoins with a high term | A healthy leader steps down briefly | Safety holds; expect a short availability gap |
| Election timeout close to the worst stall | Needless elections | Keep it well above heartbeat interval, round trip and observed pauses |

### Exit Check (Unassisted Problem & Transfer)

> [!question] A. The capstone build  
> Close this page. From a blank file, build the three-node service over TCP with length-prefixed messages. Submit:
>
> - the K1 to K5 contract and your failure assumption;
> - code using only C, POSIX and pthreads;
> - at least 1,000 seeded fault runs (drops, duplicates, reordering, partitions, crashes that lose unsynced data) with zero violations;
> - a real three-process run that kills the leader repeatedly under open-loop load at 3 times measured capacity;
> - one before-and-after profile;
> - the defense table, with each guard shown to fail when removed.

> [!check]- Answer & Why  
> Grade it on evidence. Code that resembles the spine is not required.
>
| Check | Pass condition | Why |
| --- | --- | --- |
| Safety | No acknowledged write lost; no duplicate `INCR`; no stale read | These are what clients observe |
| Election | Never two leaders in one term; progress resumes with a majority | Separates safety from liveness |
| Overload | Memory levels off; goodput stays at or above 80% of measured capacity | 80% is this build's chosen threshold; refusals alone are not success |
| Honesty | Every appended request ends OK or UNKNOWN | A false NOT DONE invites a second order |
| Removal tests | Each removed guard produces a failure | Shows the test reaches the hazard |
>
> If a removal produces no failure, strengthen the attack schedule before concluding the guard is unnecessary.

> [!question] B. Defend the gate  
> A teammate "simplifies" the gate: the WAL thread reports the highest **log index** flushed, and a follower acknowledges once that number reaches the matched index. Give a three-node schedule that loses an acknowledged write. Name the clause and the fix.

> [!check]- Answer & Why
>
> 1. Term 1: B leads. Index 1 reaches everyone. B is then isolated and durably appends `x=1`, `x=2` at indexes 2 and 3.
> 2. Term 2: C wins with A's vote. Its no-op at index 2 reaches A and commits.
> 3. A is isolated and B reconnects. A client sends `z=9` to C, at index 3.
> 4. B replaces indexes 2 and 3. Its "flushed index" is still 3 from the old records, so it acknowledges before the new ones are flushed.
> 5. C commits `z=9` and replies OK.
> 6. B loses power and recovers its old log. C is isolated and A reconnects.
> 7. A's last term is 2 and B's is 1, so B votes for A. A becomes leader without `z=9`.
>
> **K1 is violated.** The index named a slot, not the bytes now in it. Gate on the never-reused LSN. Merely lowering the flushed index on truncation is not enough, because an older batch still being flushed could raise it again.

> [!question] C. Transfer: a stock reservation service  
> It is written with `async`/`await`. The handler checks `stock > 0` in memory, then puts the order on an unbounded queue. A worker appends it to a log, sends it to followers, calls `await flush()` (which calls `fdatasync` directly), and replies "reserved" once the socket sends succeed. After a deadline it replies "rejected", leaving the entry in the log. Any replica answers stock queries from memory.
>
> Find the defects, map each to a clause or to liveness, and redesign the write path.

> [!check]- Answer & Why
>
| Defect | Breaks | Fix |
| --- | --- | --- |
| Check stock, then append | Two orders see the last item; the invariant "stock is never negative" fails | Check and decrement inside deterministic apply |
| Unbounded queue | K5 | Bounded admission with refusal |
| Blocking flush inside `async` | Tail latency and liveness | Separate WAL thread; gate replies |
| Socket success treated as saved | K1 | Wait for durable application acknowledgments from a majority |
| "rejected" after append | K4 | Before append: NOT DONE; after: UNKNOWN |
| No request ID | K3 | Stable ID plus duplicate table in apply |
| Any replica reads memory | K2 | Confirmed leader read, or read through the log |
>
> Redesigned path: admit within bounds, append, replicate, commit on a durable majority, apply (check ID, then stock), reply. The domain changed, but the contract and the point of no return did not.

### Retention Anchors

| When you hear | Ask |
| --- | --- |
| "Add more threads" | Is there a serial section, and what does the off-CPU profile show? |
| "Add a queue" | What is its limit, and what happens when it is full? |
| "Reply earlier" | What does the reply claim about which disks? |
| "Time it out" | Has it been appended? |
| "I'm the leader, so read locally" | Who has confirmed that since this request arrived? |
| "TCP delivered it" / "It's async" | Did the application save it? Which thread can still block? |

**Five invariants to say from memory**

1. No claim leaves before the data behind it is durable.
2. A leader counts only durable copies, and commits by counting only current-term entries.
3. One durable vote per node per term, granted only to an up-to-date log.
4. State changes only through ordered, deterministic, duplicate-checked apply.
5. Every structure is bounded, and refusal happens before the point of no return.

**The closing habit:** for every mechanism, say the invariant, break it on purpose, and watch your checker catch it. A speedup is finished only when the same attacks still pass.
