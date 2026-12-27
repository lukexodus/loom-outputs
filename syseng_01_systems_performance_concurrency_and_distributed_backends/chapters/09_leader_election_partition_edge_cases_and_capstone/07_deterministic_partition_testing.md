## Deterministic Partition Testing

### Advance Organizer

**Goal.** Replay any failing schedule from its seed, and determine which invariant broke first.

**What you bring** (one-line refreshers):

- **Crash injection (ch07.it08):** you prove recovery by killing the process at chosen points, discarding unsynced writes, and checking what survived.
- **Up-to-date log restriction (ch09.it04):** a node refuses to vote for a candidate whose log is older than its own, comparing last term first and then last index.
- **Old-term commit trap (ch09.it05):** an entry from an earlier term can sit on a majority and still be overwritten, so a leader may count replicas only for entries of its current term.
- **Stale reads (ch09.it06):** a cut-off leader may not know it has been replaced, so it must confirm leadership with a majority before serving a read.

**Three new ideas**

| Idea | Plain meaning |
| --- | --- |
| Simulated lossy network | An array of in-flight messages that your test program can drop, delay, duplicate or block |
| Virtual clock and random seed | Time is a variable you advance, and every "random" choice follows from one starting number, the *seed* |
| Safety invariant checker | Code that tests, after every event, facts that must **always** be true |

A **schedule** is the exact order of everything that happens: deliveries, drops, timer firings, crashes. **Deterministic** means that the same program with the same seed produces the same schedule every time.

**When to use this procedure:** whenever correctness depends on the order of events across machines. Your load harness (ch01.it02) reproduces a stall by controlling the load. This procedure reproduces a safety bug by controlling the order.

> [!question] Entry Prediction  
> Your five-replica key-value store has the old-term commit bug. You run all five on localhost under your load harness for six hours and see zero errors. What have you learned about the bug? What would have to happen to expose it?

> [!check]- Answer & Why  
> **Almost nothing.** Exposing it needs a particular chain: a partly replicated entry, a leader crash, a second leader that appends and crashes, the first leader returning, and then the second winning again.
>
> A healthy localhost cluster typically elects one leader at startup and keeps it. Messages are rarely lost or badly delayed, so the chain never begins. Killing processes by hand can start it, but you cannot choose which message arrives before which, and you cannot repeat a lucky hit.

---

### Conceptual Why + Worked Example

#### Start from the failure you cannot debug

```text
[localhost run, hour 3]
client: PUT x=5  -> OK
client: GET x    -> 3        # the OK'd write is gone
replica logs: thousands of interleaved lines, clocks differ, rerun passes
```

This is the *symptom*. The *root cause* happened earlier, on some other replica, in an order you did not record. Three things control that order, so the test must own all three:

| Real system | Simulator replacement |
| --- | --- |
| Sockets | A packet array in memory |
| Clocks and timers | A `now` variable that jumps to the next due event |
| Random timeouts and failures | One seeded pseudorandom generator (a function whose output sequence is fixed by its seed) |

All replicas run inside **one process on one thread**, so the operating system's thread scheduler has no say.

```mermaid
flowchart TD
    SEED["Seed"] --> RNG["Seeded random generator"]
    RNG --> PICK{"Choose next event"}
    RNG --> NET["Simulated network: drop, delay, duplicate"]
    CLOCK["Virtual clock"] --> PICK
    PICK -->|"fault or client request"| ACT["Cut, heal, crash, restart, write, read"]
    PICK -->|"earliest packet"| DEL["Deliver unless link cut or node down"]
    PICK -->|"earliest timer"| TIM["Election or heartbeat timer"]
    ACT --> NODE["Your replica code"]
    DEL --> NODE
    TIM --> NODE
    NODE -->|"send"| NET
    NET --> PICK
    NODE --> CHK{"All invariants hold?"}
    CHK -->|"yes"| PICK
    CHK -->|"no"| STOP["Stop and print seed, step, invariant"]
```

#### Step 1: Seeded randomness and a lossy network

```c
static uint64_t rng_next(uint64_t *s) {          /* SplitMix64: same everywhere */
    uint64_t z = (*s += 0x9E3779B97F4A7C15ULL);
    z = (z ^ (z >> 30)) * 0xBF58476D1CE4E5B9ULL;
    z = (z ^ (z >> 27)) * 0x94D049BB133111EBULL;
    return z ^ (z >> 31);
}
static uint32_t rng_below(Sim *s, uint32_t n) { return rng_next(&s->rng) % n; }

/* Replica code calls this where it used to call write(). */
static void sim_send(Sim *s, int from, int to, Msg m) {
    if (rng_below(s, 100) < 10) return;                  /* lost */
    int copies = rng_below(s, 100) < 5 ? 2 : 1;          /* duplicated */
    for (int i = 0; i < copies; i++) {
        assert(s->qlen < QCAP);
        s->q[s->qlen++] = (Packet){
            .due = s->now + 1 + rng_below(s, 20),        /* random delay reorders */
            .seq = s->next_seq++,                        /* breaks ties */
            .from = from, .to = to, .body = m };
    }
}
```

Why each line matters:

- **Your own generator** replaces `rand()`, whose sequence can differ between C libraries.
- **`sim_send` returns without any delivery promise.** A successful TCP `write()` is similar: the kernel accepted the bytes, which says nothing about the peer processing them.
- **Duplicates and reordering** model retries and old messages arriving after a reconnect.

#### Step 2: One event at a time on a virtual clock

```c
static void sim_step(Sim *s) {
    s->step++;
    if (rng_below(s, 100) < 5) { chaos(s); return; }  /* cut/heal/crash/restart/client */

    int p = earliest_packet(s);     /* smallest (due, seq), or -1 */
    int n = earliest_timer(s);      /* smallest (deadline, id) among up nodes, or -1 */
    if (p >= 0 && (n < 0 || s->q[p].due <= s->node[n].deadline)) {
        Packet k = take_packet(s, p);
        s->now = k.due;                                /* time jumps; nobody sleeps */
        if (!s->cut[k.from][k.to] && s->node[k.to].up)
            node_on_msg(s, k.to, &k.body);
    } else if (n >= 0) {
        s->now = s->node[n].deadline;
        node_on_timer(s, n);                           /* must set a later deadline */
    }
}
```

- **A partition is a table.** `cut[a][b] = true` blocks messages from `a` to `b`. You can cut one direction only.
- **The cut is tested at delivery,** so a partition also kills packets already in flight.
- **No sleeping.** A 300 ms election timeout costs one assignment.
- **Replica code reads `s->now`,** never the real clock.

For crashes, give each node two copies of its persistent state. `log`, `term` and `voted_for` are memory. `disk`, `disk_len`, `disk_term` and `disk_vote` survive. Your replica's sync call copies memory to disk, and restart copies disk back to memory. Anything unsynced vanishes, as in ch07.it08.

#### Step 3: The safety invariant checker

An **invariant** is a statement that must hold after every event. The checker also keeps its own notebook of what was ever committed. The replicas never read it, so a buggy replica cannot rewrite that history.

| Invariant | Statement |
| --- | --- |
| Election safety | At most one leader **per term** |
| Committed entry stability | Once index $k$ is committed, no node ever commits something else at $k$ |
| Leader completeness | A leader holds every entry committed in an earlier term |

Two leaders at the same moment in *different* terms is legal: one is stale and cannot reach a majority. Flagging it would be a false alarm.

```c
static void fail(const char *name) { if (!chk.first) chk.first = name; }

static void record_commit(uint32_t k, Entry e, uint32_t in_term) {
    Ghost *g = &chk.committed[k];                 /* the checker's notebook */
    if (!g->set) *g = (Ghost){ .set = true, .term = e.term,
                               .cmd = e.cmd, .commit_term = in_term };
    else if (g->term != e.term || g->cmd != e.cmd) fail("COMMITTED_ENTRY_CHANGED");
}

static const char *check(const Sim *s) {
    for (int i = 0; i < N; i++) {
        const Node *n = &s->node[i];
        if (!n->up) continue;
        if (n->commit > n->log_len) { fail("COMMIT_PAST_LOG"); continue; }
        for (uint32_t k = 1; k <= n->commit; k++)
            record_commit(k, n->log[k], n->term);
        if (n->role != LEADER) continue;
        assert(n->term < MAXTERM);
        int *w = &chk.leader_of_term[n->term];    /* initialised to -1 */
        if (*w != -1 && *w != i) fail("ELECTION_SAFETY");
        *w = i;
        for (uint32_t k = 1; k < LOGCAP; k++) {
            const Ghost *g = &chk.committed[k];
            if (g->set && g->commit_term < n->term &&
                (n->log_len < k || n->log[k].term != g->term))
                fail("LEADER_COMPLETENESS");
        }
    }
    return chk.first;
}
```

Call your existing log matching check here too. The driver loops `sim_step` then `check`, and stops at the **first** non-null result, printing `seed`, `step` and the name.

#### Step 4: Run, replay, explain

```sh
for seed in $(seq 1 10000); do ./sim $seed || break; done
./sim 7341 --trace > a.txt
./sim 7341 --trace > b.txt
cmp a.txt b.txt        # any difference means the simulator is not deterministic
```

Suppose seed 7341 fails. (The number and the condensed trace are illustrative. Your code will fail on different seeds.) Each log below lists the **term of each entry**, in index order.

| # | Event | S1 | S2 | S3 | S4 | S5 | Checker |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | Start | 1 | 1 | 1 | 1 | 1 | pass |
| 1 | S1 leads term 2, appends `x`; only S2 receives it | 1,2 | 1,2 | 1 | 1 | 1 | pass |
| 2 | S1 crashes; S5 wins term 3, appends `y`, crashes | 1,2 | 1,2 | 1 | 1 | 1,3 | pass |
| 3 | S1 restarts, wins term 4, copies `x` to S3 | 1,2 | 1,2 | 1,2 | 1 | 1,3 | pass |
| 4 | S1 sets `commit=2`, answers OK | 1,2 | 1,2 | 1,2 | 1 | 1,3 | pass |
| 5 | S1 crashes; S5 restarts, wins term 5 with S2, S3, S4 | 1,2 | 1,2 | 1,2 | 1 | 1,3 | **LEADER_COMPLETENESS** |

Read it in this order:

1. **First broken invariant:** leader completeness at event 5. S5 leads without the committed `x`. No overwrite has happened yet.
2. **Walk backwards:** why could S5 win? Its last term, 3, beats term 2. So why was `x` considered committed?
3. **Root cause:** event 4. S1, in term 4, counted replicas of a term-2 entry.
4. **Confirming experiment:** require `log[k].term == term` before advancing commit, then rerun these events as a hand-written script.

The first violation is where the damage became **detectable**. The root cause can be earlier.

#### Step 5: Move detection closer to the cause

Add an invariant: no node lacking a committed entry may be able to collect a majority of votes.

```c
static bool holds(const Node *n, uint32_t k, uint32_t term) {
    return n->disk_len >= k && n->disk[k].term == term;
}
static uint32_t last_term(const Node *n) {
    return n->disk_len ? n->disk[n->disk_len].term : 0;
}
static bool would_vote(const Node *v, const Node *c) {   /* log rule only */
    return last_term(c) > last_term(v) ||
          (last_term(c) == last_term(v) && c->disk_len >= v->disk_len);
}
/* inside check(), for every recorded index k with entry g: */
for (int c = 0; c < N; c++) {
    if (holds(&s->node[c], k, g->term)) continue;
    int votes = 0;
    for (int v = 0; v < N; v++) votes += would_vote(&s->node[v], &s->node[c]);
    if (votes >= N/2 + 1) fail("COMMIT_OVERWRITABLE");
}
```

With this added, seed 7341 stops at **event 4**, the faulty decision itself. "First broken invariant" always means first among the invariants **you wrote**.

---

### Faded Example

A different bug: the leader answers OK as soon as it appends and syncs locally. Complete the hook that runs at the moment of every OK.

> [!question] Fill blanks ① to ④
>
> 
>
```c
static void on_client_ack(const Sim *s, int leader, uint32_t k) {
    Entry e = s->node[leader].log[k];
    int holders = 0;
    for (int i = 0; i < N; i++)
        if (s->node[i].disk_len >= ____ /* ① */ &&
            s->node[i].disk[k].term == ____ /* ② */)
            holders++;
    if (holders < ____ /* ③ */) fail("ACK_WITHOUT_MAJORITY");
    ____; /* ④ remember this entry so later leaders are held to it */
}
```

> [!check]- Answer & Why  
> ① `k`: the node must have that index on disk.
>
> ② `e.term`: the same index can hold a different entry from another term.
>
> ③ `N/2 + 1`: a majority. Use `disk`, because an in-memory copy dies in a crash.
>
> ④ `record_commit(k, e, s->node[leader].term)`: an OK is a promise that the entry is committed, so completeness and stability checks must cover it.
>
> A majority of holders is **necessary but not sufficient** (the old-term trap), which is why step ④ and the other checks remain.

> [!question] Apply it
>
> 1. Cut `{S1,S2}` from `{S3,S4,S5}`. S1 leads term 1.
> 2. A client writes `x` to S1. S1 appends, syncs and answers OK.
> 3. S3 wins term 2.
> 4. A client writes `y` to S3, which commits it.
> 5. The network heals and S1 replaces `x` with `y`.
>
> Which event trips the checker with the hook? What happens without the hook?

> [!check]- Answer & Why  
> **With the hook:** event 2, `ACK_WITHOUT_MAJORITY`, since only S1 holds `x`.
>
> **Without it: nothing ever fires.** S1 never advanced `commit` for `x`, so the notebook has no record of it. Replacing an uncommitted entry is legal Raft. The client's acknowledged write disappears and the run "passes". A checker must observe **what clients were told**, not only replica state.

---

### Boundary Conditions & Failure Modes

#### Replay silently stops being exact

| Leak | Repair |
| --- | --- |
| `time()`, `clock_gettime()` in replica logic | Read `s->now` |
| Real threads, sockets or disk calls | Replace them with simulator calls |
| Iteration order depending on pointer addresses | Order by node id or index |
| Uninitialised memory | Zero all state at start |
| Two random draws in one argument list | Draw into separate variables; C does not fix argument evaluation order |

Trace printing must never draw from the generator.

#### A seed is tied to the exact code

After a fix, the replicas may send different messages, so the same seed consumes random numbers differently and produces another schedule. **Seed 7341 passing after your change does not show that the fix works.** Save the failing events as an explicit script: who receives what, who crashes, in which order. Keep that as the regression test.

#### A green run can be empty

"No violations" means only this: the schedules you sampled broke none of the invariants you wrote. It is evidence, not proof.

> [!question] Judge this report  
> 50,000 seeds: 61,204 partitions started, 312,000 writes acknowledged, **0** leaders elected during a partition, **0** follower log truncations, **0** violations. Is the protocol safe?

> [!check]- Answer & Why  
> **Unknown.** The dangerous paths never ran. With no election during a partition and no truncation, logs never diverged. Partitions probably heal before an election timeout expires, or they never isolate the leader.
>
> Make some partitions outlast the timeout and target the current leader. Then **plant a known bug**, such as removing the current-term check, and confirm that the suite catches it. If it cannot find a bug you put there, its silence means little.

#### Safety checks do not test progress

A cluster that never elects a leader passes every safety invariant. At the end of each run, stop the chaos, heal all links, restart all nodes, and require a new write to commit within a generous virtual-time limit. This is a **liveness** check: something good eventually happens.

#### What the simulator cannot see

- **Data races** in your multithreaded server: keep the race-detector stress test.
- **Torn records, checksum handling, real `fsync` behavior:** keep the ch07.it08 recovery tests.
- **Latency and throughput:** virtual time says nothing about speed, so keep the load harness.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Three nodes. S1 leads term 1 and index 1 is committed everywhere. The checker has election safety, committed entry stability, leader completeness, and the acknowledgment hook.
>
| # | Event |
| --- | --- |
| 1 | Link S1→S3 is cut. A client writes `x`; S1 appends, syncs, sends |
| 2 | S2 appends `x` in memory and replies success without syncing |
| 3 | S1 receives the reply, commits index 2, answers OK |
| 4 | S2 crashes and restarts |
| 5 | S1 is cut off from both peers |
| 6 | S3's election timer fires; S2 votes for it; S3 leads term 2 |
>
> (a) Which invariant breaks first, and where? (b) What changes if the hook counts `log_len` and `log` instead of the disk copies? (c) Give the root cause and the fix.

> [!check]- Answer & Why  
> **(a)** `ACK_WITHOUT_MAJORITY` at event 3. Only S1 has `x` on disk: one holder, and two are needed.
>
> **(b)** At event 3 the hook sees two in-memory holders and passes. The first violation becomes `LEADER_COMPLETENESS` at event 6, because S3 leads without `x`. The weaker check detected the same bug later and further from its cause.
>
> **(c)** Event 2 breaks persist-then-send ordering. S2 must sync **before** it replies. The crash at event 4 only revealed the broken promise.

> [!question] Transfer: a job dispatcher without Raft  
> A primary appends each job to its write-ahead log, calls `fsync`, `write()`s the job to a backup over TCP, and answers the client OK when `write()` returns. The backup takes over when it stops hearing from the primary.
>
> State the invariant, the schedule that breaks it, what your simulated send must model, and the repair. What problem remains after the repair?

> [!check]- Answer & Why  
> **Invariant:** every job answered OK is in the durable log of any node that later serves as primary.
>
> **Schedule:** the primary answers OK, the packet to the backup is dropped or still in flight, the primary crashes, and the backup takes over.
>
> **Send model:** sending and delivery are separate events. The send "succeeds" even if delivery never happens. A simulator that delivers inside the send call can never find this bug.
>
> **Repair:** the backup appends, syncs, then returns an application acknowledgment; the primary answers OK only after receiving it.
>
> **Remaining problem:** the backup cannot tell an unreachable primary from a crashed one, so both may serve. Add the invariant "no two nodes accept writes in the same term", with a term and a majority vote, which requires a third voter. Under partition, a side without a majority must refuse writes: the CAP trade-off.

---

### Retention Anchors

**Decision triggers**

- "It fails once in a while across nodes" → bring time, network and randomness under one seed.
- "All seeds pass" → inspect the event counters, then plant a bug.
- "Replay differs" → find the input that bypasses the simulator.
- "I fixed it and the seed passes" → rerun the scripted schedule.

**Invariants**

- One leader per term.
- A committed index never changes.
- Later leaders hold all committed entries.
- Every OK has a durable majority behind it.
- A read reflects every write acknowledged before the read began. To check it, note the highest acknowledged index when the read arrives, and require the serving node to have applied at least that far when it answers.

**Error traps**

- Treating localhost uptime as partition testing.
- Treating a passing suite as proof.
- Fixing the event where the checker fired without walking back to the faulty decision.
- Letting replicas and checker share bookkeeping.
- Flagging two leaders from different terms as a violation.
