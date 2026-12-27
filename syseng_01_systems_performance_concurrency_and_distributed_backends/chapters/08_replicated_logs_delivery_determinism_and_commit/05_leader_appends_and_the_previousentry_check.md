## Leader Appends and the Previous-Entry Check

### Advance Organizer

**Goal.** Given a leader's log and a follower's log, predict whether each append is accepted or rejected, and write the follower's handler in C.

**When this applies.** You keep copies of one command log on several machines, and new commands arrive one at a time over a network that can drop connections and lose replies.

**Prerequisites in one line each**

- **Quorum majority intersection:** any two majorities of the same group share at least one member.
- **Reactor (ch06.it04):** one thread waits for ready sockets, keeps separate state for each connection, and runs each handler to completion.
- **Deterministic state machine (ch08.it04):** the same start state and the same commands in the same order give the same end state.

The last point sets the job. If every copy holds **the same log**, every copy computes the same state.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Leader / follower** | A *replica* is one machine's copy. The **leader** is the one replica that decides what goes into the log. A **follower** stores what the leader sends and replies. |
| **Index** | An entry's position in the log: 1, 2, 3, and so on. It plays the role of the sequence number in your framed record (ch07.it04). |
| **Term** | A number naming one period of leadership. The leader stamps it on every entry it *creates*. No two leaders share a term number. |

How a leader is chosen and numbered is outside this unit. Here you are told who leads.

### Entry Prediction

This follower appends whatever arrives:

```c
/* NAIVE: trusts arrival order */
int on_append(const char *cmd) {
    store(++n, cmd);      /* next free position */
    return OK;
}
```

> [!question] Entry Prediction  
> The leader's log is: 1 `SET bal=100`, 2 `SUB bal 30`, 3 `ADD bal 5`. It sends them in order without waiting for each reply.
>
> Entry 1 is processed. The connection then resets while entry 2 is still unprocessed. The leader opens a new TCP connection and sends entry 3.
>
> What does the follower hold, what balance does it compute, and did TCP break any promise?

> [!check]- Answer & Why  
> The follower holds 1 `SET bal=100` and 2 `ADD bal 5`. It computes **105**, while the leader computes **75**.
>
> TCP broke no promise. It delivers bytes in order **within one connection**. It does not carry unprocessed messages over to a new connection, and its acknowledgment stops at the kernel (ch08.it02). The follower accepted entry 3 without asking what was supposed to come before it.

### Conceptual Why + Worked Example

#### Step 1: See the failure

```mermaid
sequenceDiagram
    participant L as Leader
    participant F as Naive follower
    L->>F: connection A, entry 1
    F-->>L: OK
    L-xF: connection A, entry 2 (reset, never processed)
    L->>F: connection B, entry 3
    Note over F: stores it at position 2
    F-->>L: OK
```

**"TCP delivers in order, so the follower's log must match" is false.** There are at least three ways to break it, and none needs TCP to reorder anything.

| Failure | What happens | Naive result |
| --- | --- | --- |
| **Gap** | An entry is never processed, but a later one arrives on a new connection | Later entries shift down |
| **Redelivery** | The reply is lost, the outcome is ambiguous, and the leader sends the entry again | Entry stored twice |
| **Leader change** | The follower holds an entry from an earlier leader that the new leader does not have | New entries are stacked on a different history |

#### Step 2: Repair it, and test the repair

**First attempt:** each request says which index comes before the new entry (`prev_index`).

- A gap is caught, because the follower's log is shorter than `prev_index`.
- A redelivery can be spotted, because the target position is already filled.
- A leader change is **missed**. Two logs can both have "an entry 3" containing different commands.

**Second attempt:** each request also carries the term of that previous entry (`prev_term`). The follower accepts only if **its own entry at `prev_index` has term `prev_term`**. This is the **previous-entry consistency check**.

#### Step 3: Why checking one entry is enough

The check reads one slot, yet it vouches for the whole history before it. The argument uses three rules.

1. No two leaders share a term number.
2. A leader only adds to the end of its log. It never rewrites or moves its own entries. So an (index, term) pair names exactly one command.
3. A follower gains entries only through the check.

Now build the logs up one entry at a time:

- An empty log trivially matches.
- A leader creates entry *i* and sends the (index, term) of entry *i−1*.
- The follower accepts only if it holds that same entry *i−1*.
- If its history up to *i−1* already matched the leader's, adding entry *i* makes it match up to *i*.

So a matching (index, term) means a matching history up to that point. The cost per append is one array read and a comparison, however long the log is.

#### Step 4: The code

```c
#include <stdbool.h>
#include <stdint.h>
#include <string.h>

#define LOG_CAP 1024
#define CMD_MAX 64

typedef struct {
    uint64_t term;               /* who created it */
    uint32_t len;
    char     cmd[CMD_MAX];
} entry_t;

typedef struct {
    entry_t  slot[LOG_CAP + 1];  /* slot[0] unused; position = index */
    uint64_t last_index;         /* 0 means empty */
} log_t;

typedef struct {
    uint64_t prev_index;         /* 0 means "nothing before this" */
    uint64_t prev_term;          /* 0 when prev_index is 0 */
    entry_t  entry;              /* belongs at prev_index + 1 */
} append_req_t;

typedef enum {
    APPEND_OK,
    APPEND_REJECT_MISSING,
    APPEND_REJECT_MISMATCH,
    APPEND_UNRESOLVED,
    APPEND_REJECT_FULL,
    APPEND_BAD_REQUEST
} append_res_t;
```

**Leader side.** Note the previous entry *before* adding the new one.

```c
bool leader_append(log_t *log, uint64_t my_term,
                   const char *cmd, uint32_t len, append_req_t *out)
{
    if (len > CMD_MAX || log->last_index >= LOG_CAP) return false;

    uint64_t prev = log->last_index;
    out->prev_index = prev;
    /* The term stored in that slot, which may differ from my_term */
    out->prev_term  = prev ? log->slot[prev].term : 0;

    entry_t *e = &log->slot[prev + 1];
    e->term = my_term;           /* stamp at creation */
    e->len  = len;
    memcpy(e->cmd, cmd, len);
    log->last_index = prev + 1;  /* only ever grows at the end */

    out->entry = *e;
    return true;
}
```

**Follower side.** The order of the tests matters.

```c
append_res_t follower_append(log_t *log, const append_req_t *r)
{
    /* 0. Never trust a length from the wire */
    if (r->entry.len > CMD_MAX) return APPEND_BAD_REQUEST;

    /* 1. Do I have anything at prev_index? (also a bounds check) */
    if (r->prev_index > log->last_index)
        return APPEND_REJECT_MISSING;

    /* 2. Is it the same entry the sender has? */
    if (r->prev_index > 0 &&
        log->slot[r->prev_index].term != r->prev_term)
        return APPEND_REJECT_MISMATCH;

    uint64_t target = r->prev_index + 1;

    /* 3. Already filled? Never append a second copy */
    if (target <= log->last_index) {
        if (log->slot[target].term == r->entry.term)
            return APPEND_OK;          /* redelivery: change nothing */
        return APPEND_UNRESOLVED;      /* different entry: change nothing */
    }

    /* 4. target is exactly the next free position */
    if (target > LOG_CAP) return APPEND_REJECT_FULL;
    log->slot[target] = r->entry;
    log->last_index = target;
    return APPEND_OK;
}
```

`APPEND_UNRESOLVED` means the previous entry matches, but the target position holds an entry with another term. Deciding that entry's fate needs a rule this unit does not cover. Refusing to touch the log is safer than replying OK while holding a different command.

```mermaid
flowchart TD
    A["Append request"] --> V{"Length valid?"}
    V -- no --> BAD["BAD REQUEST"]
    V -- yes --> B{"prev_index past my last_index?"}
    B -- yes --> R1["REJECT: missing"]
    B -- no --> C{"prev_index above 0 and term there differs?"}
    C -- yes --> R2["REJECT: mismatch"]
    C -- no --> D{"Target slot filled?"}
    D -- "yes, same term" --> K1["OK: redelivery, no change"]
    D -- "yes, other term" --> U["UNRESOLVED: no change"]
    D -- no --> E{"Log full?"}
    E -- yes --> FULL["REJECT: full"]
    E -- no --> K2["OK: append"]
```

#### Step 5: Annotated trace

Entries are written as `tN`, meaning "term N". A request is shown as `prev=(index, term)` plus the new entry's term.

**Run A: a gap, then redelivery.** The follower starts empty.

| Request | Result | Follower log after | Reason |
| --- | --- | --- | --- |
| `prev=(0,0)`, t1 `SET bal=100` | OK | [t1] | Nothing precedes index 1 |
| (entry 2 is lost) | none | [t1] | The follower never sees it |
| `prev=(2,1)`, t1 `ADD bal 5` | MISSING | [t1] | No entry 2 here |
| `prev=(1,1)`, t1 `SUB bal 30` | OK | [t1, t1] | Entry 1 matches |
| `prev=(2,1)`, t1 `ADD bal 5` | OK | [t1, t1, t1] | Same request, and now it fits |
| same request again | OK | [t1, t1, t1] | Index 3 already holds t1 |

**Run B: a leader change.** The follower holds [t1, t1, t1], where entry 3 is `SUB bal 50` from the term 1 leader. The term 2 leader never had it. Its log is [t1, t1], and it then appends two t2 entries.

| Request | Result | Reason |
| --- | --- | --- |
| `prev=(3,2)`, t2 (for index 4) | MISMATCH | Follower's entry 3 is t1, sender's is t2 |
| `prev=(2,1)`, t2 (for index 3) | UNRESOLVED | Entry 2 matches, but index 3 holds t1 |

In both rows the follower's log stays unchanged.

### Faded Example

This version stores index `i` in array position `i - 1`, which is a common source of off-by-one bugs.

> [!question] Fill in blanks A to D, then predict the trace
>
> 
>
```c
typedef struct { entry_t ent[LOG_CAP]; size_t count; } vlog_t;

append_res_t append0(vlog_t *v, const append_req_t *r)
{
    if (r->entry.len > CMD_MAX) return APPEND_BAD_REQUEST;
    if (/* A: nothing at prev_index */) return APPEND_REJECT_MISSING;
    if (r->prev_index > 0 && /* B */)   return APPEND_REJECT_MISMATCH;
    size_t pos = /* C: array position of the new entry */;
    if (pos < v->count)
        return /* D */;
    if (pos == LOG_CAP) return APPEND_REJECT_FULL;
    v->ent[pos] = r->entry;
    v->count = pos + 1;
    return APPEND_OK;
}
```
>
> The follower starts with [t1, t1, t3]. Apply these in order:
>
> 1. `prev=(3,3)`, t3
> 2. `prev=(2,1)`, t3
> 3. `prev=(5,3)`, t3
> 4. `prev=(3,1)`, t4

> [!check]- Answer & Why
>
> - **A:** `r->prev_index > v->count`. The count equals the last index, so anything larger is absent.
> - **B:** `v->ent[r->prev_index - 1].term != r->prev_term`. The `- 1` converts an index to an array position. The `prev_index > 0` guard prevents reading position -1.
> - **C:** `r->prev_index`. The new index is `prev_index + 1`, so its array position is `prev_index`.
> - **D:** `v->ent[pos].term == r->entry.term ? APPEND_OK : APPEND_UNRESOLVED`.
>
| # | Result | Log after | Why |
| --- | --- | --- | --- |
| 1 | OK | [t1, t1, t3, t3] | Entry 3 matches, so append |
| 2 | OK | unchanged | Old redelivery of entry 3. Entry 4 must **not** be removed |
| 3 | MISSING | unchanged | The log ends at 4 |
| 4 | MISMATCH | unchanged | Entry 3 is t3, not t1 |

### Boundary Conditions & Failure Modes

**Concurrency.** The check and the append form one read-modify-write. If two threads run the handler at once, both can pass the check and write the same slot. Hold one mutex across the whole handler, or call it only from the reactor thread. In the reactor, call it once a complete length-prefixed frame has been assembled.

**Crash safety.** This log lives in memory, so `APPEND_OK` currently means "I hold it while this process lives." A crash loses it. Writing it to disk does not by itself help until it is durable (`fdatasync`). The rules for ordering replication with disk writes come in a later unit.

**Broken assumptions.** The check compares terms, never command bytes. If two leaders used the same term number, one could hold `SUB 30` and the other `SUB 50` at (3, t2), and the check would call them equal.

**Trusting the sender.** The handler assumes the request comes from the current leader. It has no way to verify that.

**Other limits**

- A full log rejects the append. It never overwrites old slots. Reclaiming space needs a snapshot and safe truncation.
- A checksum and this check answer different questions. The CRC asks "are these bytes intact?" The previous-entry check asks "do they belong at this position?"
- Do not send the raw C struct over the network. Encode each field explicitly, because padding and byte order can differ between machines.
- One follower's OK reports only what that one replica holds. It is not yet a statement about the group.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: predict, then build  
> Close the code above.
>
> The follower holds [t1, t2, t2]. Predict each result and the final log:
>
> 1. `prev=(4,2)`, t4
> 2. `prev=(3,2)`, t2
> 3. `prev=(4,2)`, t4
> 4. `prev=(1,1)`, t2
> 5. `prev=(3,3)`, t5
> 6. `prev=(2,2)`, t3
>
> Then write `follower_append` from a blank file and test it against your predictions.

> [!check]- Answer & Why
>
| # | Result | Log after | Why |
| --- | --- | --- | --- |
| 1 | MISSING | [t1, t2, t2] | No entry 4 yet |
| 2 | OK | [t1, t2, t2, t2] | Entry 3 matches |
| 3 | OK | [t1, t2, t2, t2, t4] | Same as request 1, but the log has changed |
| 4 | OK | unchanged | Index 2 already holds t2 |
| 5 | MISMATCH | unchanged | Entry 3 is t2, not t3 |
| 6 | UNRESOLVED | unchanged | Entry 2 matches, but index 3 holds t2, not t3 |
>
> Append this test harness to your types and handler. Compile without `-DNDEBUG`, which would remove the calls inside `assert`.
>
> 
>
```c
#include <assert.h>

static append_req_t mk(uint64_t pi, uint64_t pt, uint64_t t) {
    append_req_t r = { .prev_index = pi, .prev_term = pt,
                       .entry = { .term = t } };
    return r;
}

int main(void) {
    static log_t f;              /* static: zeroed */
    f.slot[1].term = 1;
    f.slot[2].term = 2;
    f.slot[3].term = 2;
    f.last_index = 3;

    struct { uint64_t pi, pt, t; append_res_t want; } c[] = {
        {4, 2, 4, APPEND_REJECT_MISSING},
        {3, 2, 2, APPEND_OK},
        {4, 2, 4, APPEND_OK},
        {1, 1, 2, APPEND_OK},
        {3, 3, 5, APPEND_REJECT_MISMATCH},
        {2, 2, 3, APPEND_UNRESOLVED},
    };
    for (int i = 0; i < 6; i++) {
        append_req_t q = mk(c[i].pi, c[i].pt, c[i].t);
        assert(follower_append(&f, &q) == c[i].want);
    }
    assert(f.last_index == 5 && f.slot[5].term == 4);
    return 0;
}
```

> [!question] Transfer: review a teammate's handler  
> A job-queue service replicates "enqueue job" commands. A teammate simplifies the handler:
>
> 
>
```c
if (r->prev_index > log->last_index) return APPEND_REJECT_MISSING;
if (log->last_index > 0 &&
    log->slot[log->last_index].term != r->prev_term)
    return APPEND_REJECT_MISMATCH;
log->slot[++log->last_index] = r->entry;   /* capacity check omitted */
return APPEND_OK;
```
>
> They argue: "We use one TCP connection per follower, so this is safe." Find the smallest failing input and name the production symptom.

> [!check]- Answer & Why  
> Start with [t1]. Deliver `prev=(1,1)`, t1, which gives [t1, t1]. The reply is lost, so the leader delivers the same request again. The last term is still t1, so the handler appends a third entry: [t1, t1, t1].
>
> **Symptom:** a job is enqueued, and therefore run, twice on this replica.
>
> **Cause:** the code checks the term of the **last** entry instead of the entry **at `prev_index`**, and it ignores that the target slot may be filled. A single connection does not help, because a leader that resends after an ambiguous outcome is using at-least-once delivery.
>
> **Fix:** compare at `prev_index`, then inspect slot `prev_index + 1` before appending.

### Retention Anchors

**Decision trigger.** Before a replica stores an entry at a position, ask: "Do I hold the same entry the sender has just before it?"

**Invariant.** If two logs built by these rules have the same term at index *i*, they are identical from 1 through *i*.

**Handler order**

1. Validate the request.
2. Check that `prev_index` exists.
3. Check that its term matches.
4. Inspect the target slot.
5. Check capacity, then append.

**Error traps**

| Trap | Correction |
| --- | --- |
| "TCP keeps the logs in step" | TCP orders bytes within one connection. It does not know your log |
| Comparing only indexes | The same position can hold different commands. Compare terms too |
| Checking the last entry | Check the entry at `prev_index` |
| Appending on every passing check | A redelivery must change nothing |
| Stamping `prev_term` with the leader's own term | Read it from the previous slot |
| Replying OK when the target slot has another term | You would claim to hold an entry you do not have |
