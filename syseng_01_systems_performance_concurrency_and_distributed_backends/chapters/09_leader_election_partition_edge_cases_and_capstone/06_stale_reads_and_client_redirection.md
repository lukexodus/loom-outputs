## Stale Reads and Client Redirection

### Advance Organizer

**Where you are.** Your capstone store can elect a leader and commit writes through a majority. This unit completes its **read path**, meaning everything that happens between a client's `GET` and the reply.

**What you bring:**

- **Safe retries (ch08.it03):** a client reuses one request identifier on every retry, so a write is applied at most once.
- **Elections (ch09.it02):** a follower that hears no heartbeat ("I am still leader") for a randomized time starts an election in a higher **term** (the number of a leadership period).

**The problem.** In *Autopsy of a Split-Brain Stale Write*, two nodes both acted as leader. Majority commit stops the old one from committing writes. A read served from memory never goes through commit, so it skips that protection.

Call a leader **deposed** once a newer leader has been elected, whether or not the old one knows.

> [!question] Entry Prediction  
> Nodes A, B and C hold `seat12 = free`, and A leads term 4. The network splits so A cannot exchange messages with B or C. B becomes leader of term 5, commits `seat12 = Ana`, and tells the writer `OK`.
>
> *After that*, another client that can still reach A sends `GET seat12`. A's code is `if (role == LEADER) reply(lookup(key));`. What comes back, and why?

> [!check]- Answer & Why  
> A replies `free`, which is old data. A's `role` changes only when A processes a message or a local rule that changes it. In our design, silence does not demote a leader, and the partition blocks the message that would tell A about term 5. The `if` tests what A remembers, not what the cluster has done since.

### Concrete-to-Abstract Model

#### The failing trace

The split cuts the links between nodes. Each client can still reach one side.

```mermaid
sequenceDiagram
    participant W as Writer
    participant B as Node B
    participant C as Node C
    participant A as Node A
    participant R as Reader
    Note over B,A: Term 4, A leads, seat12 is free everywhere
    Note over C,A: Partition cuts A off from B and C
    A--xB: heartbeat lost
    A--xC: heartbeat lost
    Note over B: election timeout fires
    B->>C: request vote for term 5
    C->>B: vote granted
    Note over B,C: B leads term 5 and commits its no-op
    W->>B: PUT seat12 Ana
    B->>C: replicate
    C->>B: stored
    B->>W: OK
    R->>A: GET seat12
    Note over A: role is still LEADER, term 4
    A->>R: free (STALE)
```

#### Naming the promise that broke

A **linearizable read** behaves as if it happened at one instant between the moment the client sent it and the moment the reply arrived. The practical consequence:

> If a write was acknowledged **before** your read began, your read must reflect that write (or a later one).

The writer received `OK` before the reader asked, so `free` breaks the promise. If the write and read had overlapped in time, either the old or new value would have been allowed.

#### The missing step

**Majority confirmation of leadership** means that before answering, the leader asks the followers, *now*, whether they still accept its term. It sends a **probe** (a heartbeat carrying a round number), and followers echo that number with their own term. The leader proceeds only if a majority of the cluster, counting itself, replies in its term.

```mermaid
flowchart TD
    G["GET arrives"] --> L{"Am I leader?"}
    L -- no --> N["Reply NOT_LEADER with hint"]
    L -- yes --> T{"Committed an entry of my own term?"}
    T -- no --> X["Reply RETRY_LATER"]
    T -- yes --> S["Save read_index = commit index"]
    S --> P["Send a NEW probe round"]
    P --> M{"Majority confirms this round or later?"}
    M -- "higher term seen" --> N
    M -- "deadline passes" --> X
    M -- yes --> Q{"Applied up to read_index?"}
    Q -- "not yet" --> Q
    Q -- yes --> V["Reply with value"]
```

The own-term check covers a different stale case. A newly elected leader may hold committed entries without yet knowing they are committed. Committing its no-op settles that.

#### Why a majority settles it

Say the read arrives at time $t_0$.

1. For our answer to be stale, a newer leader must have committed a write that was acknowledged before $t_0$.
2. To do that, it must have won votes from a majority before $t_0$.
3. Our probe is sent after $t_0$, and any majority that answers it shares at least one node with that voting majority.
4. That shared node already has the higher term, so it would refuse to confirm us.

So a successful confirmation rules out step 1.

**Invariant:** serve read $r$ only when both conditions hold, where $N$ is the cluster size and $a_p$ is the highest round follower $p$ has confirmed in this term:

$$
1 + \big|\{p : a_p \ge r.\text{round}\}\big| > \frac{N}{2} \qquad\text{and}\qquad \text{last\_applied} \ge r.\text{read\_index}
$$

### Worked → Faded Practice + Misconception Repair

#### Worked example: the server

This runs on a single event loop, so handlers never block and need no locks. A read that must wait is parked in a fixed-size table. Helper functions are not shown, and keys are assumed to be shorter than 64 bytes.

```c
#define NPEERS 2                 /* 3-node cluster */
#define MAX_PENDING 1024

typedef struct {
    bool     active;
    int      fd;
    char     key[64];
    uint64_t term;               /* leadership term at arrival    */
    uint64_t read_index;         /* commit index at arrival       */
    uint64_t round;              /* probe sent after arrival      */
    uint64_t deadline_ms;
} pending_read_t;

void on_get(node_t *n, int fd, const char *key) {
    if (n->role != LEADER) {                              /* (0) */
        reply_not_leader(fd, n->leader_hint);
        return;
    }
    if (log_term_at(n, n->commit_index) != n->term) {     /* (1) */
        reply_retry_later(fd);
        return;
    }
    pending_read_t *r = pending_alloc(n);                 /* bounded */
    if (!r) { reply_retry_later(fd); return; }

    r->active = true;
    r->fd = fd;
    snprintf(r->key, sizeof r->key, "%s", key);
    r->term = n->term;
    r->read_index = n->commit_index;                      /* (2) */
    r->round = ++n->probe_round;                          /* (3) */
    r->deadline_ms = now_ms() + READ_DEADLINE_MS;
    send_heartbeats(n, n->term, r->round);                /* queued */
}

static bool round_confirmed(const node_t *n, uint64_t round) {
    int yes = 1;                          /* the leader itself */
    for (int p = 0; p < NPEERS; p++)
        if (n->acked_round[p] >= round) yes++;
    return yes > (NPEERS + 1) / 2;        /* strict majority */
}

void try_serve_reads(node_t *n) {         /* also call after applying */
    if (n->role != LEADER) return;
    for (int i = 0; i < MAX_PENDING; i++) {
        pending_read_t *r = &n->pending[i];
        if (!r->active || r->term != n->term) continue;
        if (!round_confirmed(n, r->round))    continue;   /* (4) */
        if (n->last_applied < r->read_index)  continue;   /* (5) */
        reply_value(r->fd, kv_get(&n->kv, r->key));
        r->active = false;
    }
}

void on_heartbeat_reply(node_t *n, int p, uint64_t term, uint64_t round) {
    if (term > n->term) {                 /* I have been replaced */
        step_down(n, term);               /* persists the new term */
        fail_pending_reads(n);            /* each gets NOT_LEADER */
        return;
    }
    if (term < n->term || n->role != LEADER) return;      /* old msg */
    if (round > n->acked_round[p]) n->acked_round[p] = round;
    try_serve_reads(n);
}
```

Why each piece is there:

- **(1)** ensures the commit index covers everything earlier leaders committed.
- **(2)** fixes the minimum state this read must see.
- **(3)** creates a round number that no earlier reply can satisfy.
- **(4)** rejects a deposed leader.
- **(5)** prevents answering from a key-value table that lags behind the commit index.

Three lifecycle rules complete it. Every path that steps down must fail the pending reads. A timer must expire reads past `deadline_ms`. A closed connection must remove its reads, because the operating system reuses descriptor numbers.

On the follower side, a probe from an older term gets a reply carrying the follower's **higher** term. A probe from the current term gets that term and round echoed back.

#### Run the bad trace through the fix

| Check on deposed A | What happens |
| --- | --- |
| (0) role | `LEADER`, passes |
| (1) own-term entry committed | Yes, from term 4, so it also passes |
| (2), (3) | `read_index = 7`, `round = 42` |
| (4) majority | B and C last confirmed round 41, so the count is 1 of 3 |
| Partition persists | Deadline expires, `RETRY_LATER`, no value sent |
| Partition heals first | A term 5 reply arrives, A steps down, `NOT_LEADER` |

On healthy leader B, one follower reply makes 2 of 3 and the read completes.

#### Faded step 1: apply both gates

> [!question] Which reads can be served?  
> A 5-node leader has `acked_round = {F1:12, F2:9, F3:10, F4:7}` and `last_applied = 30`. All reads belong to the current term.
>
| Read | round | read_index |
| --- | --- | --- |
| R1 | 9 | 30 |
| R2 | 10 | 31 |
| R3 | 11 | 31 |
>
> For each read, count the confirmations, then check the apply pointer.

> [!check]- Answer & Why
>
> - **R1: serve.** F1, F2, F3 and the leader make 4 of 5, and $30 \ge 30$.
> - **R2: wait.** F1, F3 and the leader make 3 of 5, so leadership is confirmed. The table has applied only through 30, and this read needs 31.
> - **R3: wait.** F1 and the leader make 2 of 5, which is not a majority.
>
> Leadership and applied state are separate conditions. Passing one says nothing about the other.

#### Misconception repair: "I am the leader, so my data is fresh"

`role == LEADER` records that this node **won an election at some earlier point**. It is not evidence about the present. These shortcuts keep the same flaw:

| Tempting fix | Why it still fails |
| --- | --- |
| Check `role` again just before replying | It rereads the same outdated memory. |
| Send heartbeats more often | The window for a stale read may shrink, but nothing closes it. |
| `write()` of the heartbeat succeeded | The kernel accepted the bytes. The follower may never process them. |
| A majority replied to an earlier round | Those replies may predate a newer leader's write. |

Some systems instead trust a timer for a limited period (called a *lease*). Its safety depends on assumptions about clocks and process pauses, so your capstone should use the probe.

The probe also has a price:

| Read design | Fresh? | Cost per read |
| --- | --- | --- |
| Answer from memory | No | No replication cost |
| Put the `GET` through the log | Yes | Replication and durable log writes |
| Probe a majority, then answer | Yes | A network round trip, shareable among reads |

#### Redirect and retry: the client's half

**Redirect and retry** means a node that cannot serve a request says so, and the client tries again elsewhere. Four rules make this safe:

1. **A hint is only a guess.** `leader_hint` may be empty or outdated.
2. **The client needs its own timeout.** A cut-off deposed leader may not know whom to redirect you to.
3. **Retries are bounded.** Use a deadline, an attempt limit and jittered backoff (randomly varied, growing pauses), so two nodes pointing at each other cannot cause a tight loop.
4. **A write keeps its identifier.** A timeout leaves the outcome unknown. Repeating a read changes no data, but a repeated write needs deduplication.

#### Faded step 2: finish the client

> [!question] Fill in the four blanks
>
> 
>
```c
req.id = new_request_id();
for (int i = 0; i < MAX_ATTEMPTS && now_ms() < deadline; i++) {
    int rc = send_and_wait(target, &req, &rep, ATTEMPT_MS);
    if (rc == 0 && rep.status == DONE) return SUCCESS;
    if (rc == 0 && rep.status == NOT_LEADER && rep.leader_hint >= 0)
        target = ______;                 /* A */
    else
        target = ______;                 /* B */
    ______;                              /* C */
}
return ______;                           /* D: this was a write */
```

> [!check]- Answer & Why
>
> - **A:** `rep.leader_hint`. It is the cheapest next guess, and the target verifies its own leadership anyway.
> - **B:** `(target + 1) % NNODES`. After a timeout or a missing hint, staying on one node could trap you on the cut-off side.
> - **C:** `sleep_jittered_backoff(i, deadline)`. This spreads out retries during an election and respects the deadline.
> - **D:** `UNKNOWN`, not `FAILED`. An earlier attempt may have committed even though its reply was lost.
>
> `req.id` is assigned **outside** the loop. Creating a new one per attempt would let one intended write apply twice.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says, "Majority commit already prevents split-brain, so reads are safe too." Explain what is wrong, and why a probe sent after the read arrives fixes it.

> [!check]- Answer & Why  
> Majority commit protects operations that **go through commit**. A read from memory contacts nobody, so a deposed leader can answer it alone.
>
> The probe adds a current majority check. Any newer leader that completed a write before the read arrived was elected by a majority that overlaps the confirming one. The shared node has the higher term and refuses. Without the overlap there is no such witness, and with replies from before the read, the witness may not yet have voted.

> [!question] 2. Transfer: review an optimization  
> To send fewer heartbeats, a teammate changes `r->round = ++n->probe_round` so that a new read joins round 41, **already in flight**, and sends nothing. Is this safe? If not, give a failing sequence and a safe way to share rounds.

> [!check]- Answer & Why  
> **Unsafe.**
>
> 1. A sends round 41. B and C reply "term 4", but the replies are delayed.
> 2. A partition starts, B wins term 5, and a write is acknowledged.
> 3. A read now arrives at A and joins round 41.
> 4. The delayed replies arrive, A counts a majority, and it returns the old value.
>
> Those replies describe the cluster **before** the read began.
>
> **Safe batching:** tag all newly arrived reads with `probe_round + 1`. Once per event-loop pass, if any are waiting for that unsent round, increment `probe_round` and send one heartbeat set. Every read then precedes its probe. This shares network cost in the same way batched `fsync` shares disk-flush cost.

### Retention Anchors

**Core primitives**

- **Linearizable read:** reflects every write acknowledged before the read began.
- **Majority confirmation:** a probe sent after the read arrives, answered in the leader's term by a majority.
- **Redirect and retry:** hint, rotate, back off, stop at a deadline, and keep the write's identifier.

**Causal edges**

- Partition → old leader misses the new term → a role-only check returns old data.
- New election needs a majority → it overlaps the confirming majority → a deposed leader cannot pass.
- Lost reply → unknown outcome → retry with the same identifier.

**Boundary conditions**

- A new leader must commit an entry of its own term before serving reads.
- Confirmation alone is not enough: wait until `last_applied >= read_index`.
- A minority-side leader may delay or reject reads. That is the CAP choice of consistency over availability.
- A value can change after the reply is sent. Linearizable does not mean the client holds a permanently current value, so "read then book" still needs one atomic expected-value write.
