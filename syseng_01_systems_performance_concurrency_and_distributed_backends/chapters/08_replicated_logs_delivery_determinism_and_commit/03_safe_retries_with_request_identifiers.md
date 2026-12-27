## Safe Retries with Request Identifiers

### Advance Organizer

**Where you are.** This is Chapter 8, on replicated logs. Before adding more copies of a server, one server has to handle repeated requests correctly, including across a crash.

**Two refreshers:**

- **Recovery (ch07.it05):** after a crash, scan the write-ahead log (WAL), stop at the first invalid record, cut off that torn tail, and replay the valid records.
- **Delivered is not processed (ch08.it02):** a TCP acknowledgment only says the other kernel received the bytes. Only an application reply, sent after the work is durable, tells the client it happened.

**The problem.** When that reply never arrives, the client doesn't know whether its command ran. This unit makes it safe to ask again.

> [!question] Entry Prediction  
> Account A holds 1000. A client sends "add 500 to A". The server logs the redo record `A = 1500`, calls `fsync`, updates memory, and **crashes before replying**. It restarts and replays the log. The client times out and sends "add 500 to A" again.
>
> What is A's final balance: 1000, 1500, or 2000? Name the step that decides it.

> [!check]- Answer & Why  
> **2000.** Replay correctly restores `A = 1500`. Replay is *idempotent* here (doing it twice leaves the same result as doing it once), because the record says "set A to 1500".
>
> The retry is different. The server has no way to tell it apart from a new command, so it computes 1500 + 500 and logs a **new** record, `A = 2000`. The deciding step is the handling of the retry, not recovery.

### Concrete-to-Abstract Model

#### The failing trace

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant W as WAL on disk
    C->>S: add 500 to A
    S->>W: record A = 1500, then fsync
    Note over S: crash before reply
    Note over S: restart and replay, A = 1500
    Note over C: timeout, outcome unknown
    C->>S: add 500 to A (retry)
    S->>W: record A = 2000, then fsync
    S-->>C: OK, A = 2000
```

Every component did what it was told. The log is intact and recovery is correct, yet the client's one intention changed the balance twice.

#### Three new ideas

**At-least-once delivery** is the rule "resend until you get an application reply". The receiver may therefore see the same request more than once. The guarantee holds only while the sender keeps trying. If its retry budget runs out, the outcome is still ambiguous: the command may or may not have run.

A **request identifier** is a label the client creates **once per intended command** and reuses on every retry. A common form is the pair (client ID, sequence number), where each client ID is unique and is kept across client restarts.

A **durable deduplication table** maps each request identifier to the reply that command produced, and survives a server restart. "Deduplication" means recognizing a repeat and not doing the work again.

#### The structure

```mermaid
flowchart TD
    A["Request arrives with ID r"] --> B{"Is r in the table?"}
    B -->|"yes"| C["Return the saved reply, change nothing"]
    B -->|"no"| D["Build one record: ID r, new state, reply"]
    D --> E["Append and fsync"]
    E --> F["Update state and table in memory"]
    F --> G["Send reply"]
```

#### The invariant

For every request identifier $r$:

1. The state change for $r$ and the table entry for $r$ are **both durable or neither is**.
2. A success reply for $r$ is sent **only after both are durable**.

The simplest way to get rule 1 is to put both in **one WAL record** under one CRC (checksum). A torn record is discarded whole, so you can never recover half of it.

### Worked -> Faded Practice + Misconception Repair

#### Worked example, part 1: the client

```c
/* Built ONCE, before the first send */
struct request req = { .client = my_id, .seq = next_seq++,
                       .account = A, .amount = 500 };

for (int attempt = 0; attempt < MAX_ATTEMPTS; attempt++) {
    if (send_and_await_reply(&req, TIMEOUT_MS)) return DONE;
    sleep_backoff_with_jitter(attempt);
}
return UNKNOWN;   /* not FAILED: the server may have done it */
```

- `next_seq++` sits **outside** the loop. Inside it, every retry would look like a new command.
- The ID is not a hash of the contents. Two real payments of 500 are two commands and need two IDs.
- If the client itself can crash and resume this command, it must save `req` durably before the first send.

#### Worked example, part 2: the server

This version favors clarity over speed. Bounds and overflow checks are omitted, and the struct stands for a record you would encode field by field.

```c
typedef struct {            /* one record = one command */
    uint64_t lsn;           /* log sequence number */
    uint64_t client, seq;   /* request identifier */
    uint32_t account;
    int64_t  amount;        /* what was asked */
    int64_t  new_balance;   /* used by replay, and is the reply */
    uint32_t crc;           /* covers all fields above */
} record;

int handle_add(uint64_t client, uint64_t seq, uint32_t acct,
               int64_t amount, int64_t *reply) {
    pthread_mutex_lock(&lock);

    entry *e = dedup_find(client, seq);                  /* 1 */
    if (e) {
        int same = e->account == acct && e->amount == amount;
        if (same) *reply = e->reply;
        pthread_mutex_unlock(&lock);
        return same ? OK : ERR_ID_REUSED;
    }

    record r = { .lsn = next_lsn++, .client = client, .seq = seq,
                 .account = acct, .amount = amount,
                 .new_balance = balance[acct] + amount };/* 2 */
    r.crc = record_crc(&r);

    if (!write_all(wal_fd, &r, sizeof r) ||
        fdatasync(wal_fd) != 0)                          /* 3 */
        abort();

    balance[acct] = r.new_balance;                       /* 4 */
    dedup_insert(&r);
    *reply = r.new_balance;
    pthread_mutex_unlock(&lock);
    return OK;                        /* caller now sends the reply */
}
```

| Step | Why it is there |
| --- | --- |
| 1. Look up, under the lock | Two copies arriving together must not both miss. That would be a read-modify-write race. |
| 1. Compare the contents | The same ID with a different amount is a client bug. Reject it rather than answer the wrong question. |
| 2. One record | ID and new balance survive or vanish together. |
| 3. Sync, or die | The write-ahead invariant. A failed sync is fatal. |
| 4. Update memory after sync | Any entry a later request can find is already durable. |

#### Check the kill points

A *kill point* is a place where you deliberately stop the process to test recovery.

| Crash happens | What recovery finds | Effect of the retry |
| --- | --- | --- |
| Before the write | Neither balance change nor ID | Runs once |
| After write, before sync, record lost | Neither | Runs once |
| After write, before sync, record survives | Both | Saved reply returned |
| After sync, before reply | Both | Saved reply returned |
| Reply sent but lost in the network | Both | Saved reply returned |

In every row the balance changes exactly once, **provided the client keeps retrying with the same ID**.

#### Faded step 1: recovery

> [!question] Fill both blanks
>
> 
>
```c
load_snapshot(&covered);      /* restores saved state up to LSN covered */
next_lsn = covered + 1;
while (read_valid_record(wal_fd, &r)) {   /* stops at a torn tail */
    if (r.lsn <= covered) continue;
    balance[r.account] = r.new_balance;
    /* BLANK 1 */
    next_lsn = r.lsn + 1;
}
truncate_invalid_tail(wal_fd);
/* BLANK 2: before accepting any connection */
```

> [!check]- Answer & Why  
> **Blank 1:** `dedup_insert(&r);`  
> Replay must rebuild the table along with the balances. Otherwise the first retry after a restart misses and runs again.
>
> **Blank 2:** `if (fdatasync(wal_fd) != 0) abort();`  
> After a process crash, a record you just read may still exist only in the page cache (the kernel's in-memory copy of the file). A retry would find its ID and get a success reply. A power loss could then erase an acknowledged command. Sync first, then serve.

#### Faded step 2: batched fsync

Holding the lock across `fdatasync` caps throughput. At 5 ms per sync, the limit is $1/0.005 = 200$ commands per second, however many threads you add. Batched `fsync` moves the wait outside the lock, which opens a window you must close.

> [!question] Complete the design
>
> 
>
```c
pthread_mutex_lock(&lock);
entry *e = dedup_find(client, seq);
if (e) {                              /* contents check omitted here */
    int64_t saved = e->reply;
    uint64_t lsn  = e->lsn;
    pthread_mutex_unlock(&lock);
    /* BLANK A */
    *reply = saved;
    return OK;
}
/* build record r, then: */
log_append(&r);                       /* written, not yet synced */
balance[acct] = r.new_balance;
pthread_mutex_unlock(&lock);
wait_durable(r.lsn);
*reply = r.new_balance;
return OK;
```
>
> What goes in blank A? Where must `dedup_insert(&r)` go: before the unlock, or after `wait_durable`?

> [!check]- Answer & Why  
> **Insert before the unlock.** If you insert after the wait, a duplicate arriving during the wait misses the table and executes a second time.
>
> **Blank A:** `wait_durable(lsn);`  
> The entry can now exist before it is durable. Replying to the duplicate at once would acknowledge work that a crash could still erase.
>
> The same rule covers reads: a reply that shows the new balance must also wait for the LSN that produced it.

#### Misconception repair

**"A good enough network delivers each request exactly once."** From the client's side, these four cases look identical: no reply.

| What really happened | Did the command run? |
| --- | --- |
| Request was lost | No |
| Server crashed before logging it | No |
| Server crashed after logging it | Yes |
| Reply was lost | Yes |

The client must either resend, risking a duplicate, or stop, risking that nothing happened. TCP removes duplicate segments **within one connection**. A retry on a new connection is just new bytes to TCP. What you can build is at-least-once delivery **plus** deduplication, so that repeated arrivals change state once.

**"The table can live in memory."** Memory-only deduplication passes every test that doesn't restart the server. Then this happens:

| Event | Balance | Table in memory |
| --- | --- | --- |
| Request (7, 1): add 500 | 1500 | holds (7, 1) |
| Crash and replay of balances only | 1500 | **empty** |
| Retry of (7, 1) | **2000** | holds (7, 1) |

Restarts are exactly when clients time out and retry, so the table disappears when it is most needed. Writing the ID as a **second, separate record** is also unsafe: a crash between the two records leaves the balance changed and the ID unknown.

#### Retries still cost capacity

Deadlines, retry storms and retry budgets (ch05.it07) still apply. Request identifiers stop retries from corrupting **state**. They don't stop retries from consuming CPU, queue slots and connections. Keep jittered backoff, retry budgets and bounded queues.

#### How big does the table get?

Keeping every ID forever is retained growth. At 1,000 commands per second, one day holds $1000 \times 86400 = 86.4$ million entries. At an assumed 100 bytes each, that is about 8.6 GB.

Two ways to bound it:

- **Latest per client:** if each client has only one command outstanding at a time, store its last sequence number and reply. An equal number gets the saved reply, a higher one executes, and a lower one is rejected as stale.
- **Expiry window:** keep entries longer than any client may keep retrying. A retry arriving after expiry would run again, so this limit must be part of the client contract.

### Exit Check (Production & Transfer)

> [!question] Exit 1: Explain the cause  
> A teammate says: "Our redo records are idempotent, so client retries are already safe." Explain why this is wrong and what must be added.

> [!check]- Answer & Why  
> Idempotent replay protects against applying **the same record** twice. A retry does not replay a record. It enters as a new request, computes from the already updated state, and creates a **different record**.
>
> The server must recognize the repeated **intention**. That needs a client-chosen request identifier, reused on retries, and a table of identifiers and replies made durable together with the state change. Duplicates must also wait until the original is durable before receiving its reply.

> [!question] Exit 2: Transfer to a new failure  
> A service issues permit numbers. Each WAL record holds the request ID and the issued number. The deduplication table is rebuilt during log replay. Periodically, the service saves a snapshot containing `next_number` and the covered LSN, using a temp file and atomic rename, then truncates the covered log. Crash tests without snapshots all pass.
>
> A request receives permit 4107, but the reply is lost. A snapshot and truncation occur, then the server restarts, then the client retries. What happens? Give the fix and a test that catches the bug.

> [!check]- Answer & Why  
> **What happens:** the record carrying that request ID was truncated, and the snapshot never stored the ID. The lookup misses, so the server issues a second permit. Permit 4107 stays allocated to a request whose client never learned the number.
>
> **Fix:** the snapshot must contain the deduplication table as well as `next_number`, both as of the same covered LSN and published by the same atomic rename. Truncate only after the snapshot and its directory entry are durable. Expiry of table entries follows your retention rule, not your truncation schedule.
>
> **Test:** send request $r$, discard the reply, force a snapshot and truncation, kill the server, restart, and resend $r$. Assert that the reply is 4107 and `next_number` has not advanced again.
>
> **Why the earlier tests missed it:** without truncation, replay could always rebuild the whole table.

### Retention Anchors

**Core primitives**

- **At-least-once delivery:** resend until an application reply arrives, so duplicates are expected.
- **Request identifier:** one per intended command, the same on every retry.
- **Durable deduplication table:** identifier to saved reply, restored after restart.

**Causal edges**

- Lost reply → ambiguous outcome → retry → possible duplicate.
- ID and state change in one record → both survive or neither → the retry is safe.
- Entry visible before sync → the duplicate must wait for that LSN.
- Log truncation → the table must be in the snapshot.

**Boundary conditions**

- A client that gives up still has an unknown outcome.
- A retry after its entry has expired can run again.
- The log record protects only state it covers. An external effect, such as sending a text message, is not made safe by your table. The receiving service needs its own way to recognize the ID.
- This example saves only successful commands. If you also return rejections such as "insufficient funds", record them the same way, so one ID always gets one answer.
