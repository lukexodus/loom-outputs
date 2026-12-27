## Shrink the Critical Section Without Breaking Invariants

### Advance Organizer

**Goal.** Make a lock be held for less time without letting any thread see or create a wrong state.

**Prerequisites in one line each.**

- **Lost updates (ch00.it05):** `count++` is a read, a modify and a write, so two threads can interleave those steps and lose an increment.
- **Mutex convoy (ch03.it01):** when a lock is held for a long time, threads line up behind it and spend their time waiting off-CPU.

**When this procedure applies.** Use it when your evidence shows that threads wait on a particular lock, and the critical section contains work such as formatting, parsing, allocation or I/O.

**Three terms used throughout.**

| Term | Plain meaning |
| --- | --- |
| **Protected invariant** | A statement about shared data that must be true every time the lock is free. It may be briefly false while one thread holds the lock. |
| **Work outside the lock** | Running a step before locking or after unlocking, because no other thread can affect it or be harmed by when it happens. |
| **Prepare-then-publish** | Building a new value where only your thread can reach it (**thread-private**), then making it visible to others in one short locked step. |

### Entry Prediction

This ticket service is slow under load. Each `client_fd` is used by only one thread. `write_all` is your loop that handles partial writes.

```c
#define TOTAL 1000

typedef struct {
    pthread_mutex_t mu;
    int available;  // starts at TOTAL
    int sold;       // starts at 0
    int log_fd;     // set before threads start; opened with O_APPEND
} Inventory;

void handle_buy(Inventory *inv, int client_fd, int order_id) {
    pthread_mutex_lock(&inv->mu);

    int ok = inv->available > 0;
    if (ok) {
        inv->available--;
        inv->sold++;
    }

    char msg[128];
    int n = snprintf(msg, sizeof msg, "order=%d ok=%d left=%d\n",
                     order_id, ok, inv->available);
    write(inv->log_fd, msg, n);    // diagnostic log
    write_all(client_fd, msg, n);  // reply to this client

    pthread_mutex_unlock(&inv->mu);
}
```

> [!question] Entry Prediction  
> A teammate "shrinks the lock" like this:
>
> 
>
```c
if (inv->available > 0) {
    pthread_mutex_lock(&inv->mu);
    inv->available--;
    inv->sold++;
    pthread_mutex_unlock(&inv->mu);
}
```
>
> One ticket is left (`available = 1`, `sold = 999`) and two threads arrive together. What is the final state? Is `available + sold == TOTAL` still true?

> [!check]- Answer & Why  
> Both threads can read `available = 1` and pass the `if` before either one decrements. They then take the lock one at a time, giving `available = -1` and `sold = 1001`.
>
> The sum is still 1000, yet you sold a ticket that does not exist. The invariant has **two** parts, `available >= 0` and `available + sold == TOTAL`, and checking only one hides the bug.
>
> **Why:** the decrement is safe only because of what the check found. If the lock is released (or not yet taken) between them, that finding can be out of date. The unlocked read is also a data race.

### Conceptual Why + Worked Example

#### Why hold time matters

If every request must pass through one lock, only one request can be inside it at a time. That gives a lock-bound throughput ceiling:

$$
\text{ceiling} = \frac{1}{\text{lock hold time per request}}
$$

Suppose the slow handler has these costs. They are illustrative, not measurements.

| Step inside the lock | Time | Must it be there? |
| --- | --- | --- |
| Check and update the two counters | 1 µs | Yes |
| Format the message | 4 µs | No |
| Write the diagnostic log | 15 µs | No |
| Write the reply to the socket | 80 µs | No |

The hold time is 100 µs, so the ceiling is 10,000 requests per second. Going from 4 threads to 16 does not raise it; the extra threads join the line.

The socket write is also dangerous. If one client reads slowly and the send buffer fills, `write` can block for a very long time while every other buyer waits.

#### The procedure

1. **Write the invariant** as an equation or a sentence, before moving anything.
2. **Classify each line** inside the lock using the chart below.
3. **Copy out** any shared values that later lines need, while still holding the lock.
4. **Move** the safe lines.
5. **Predict the race.** For each line you moved, try to find a second thread's action that would now cause a wrong result. If you find one, move the line back.

```mermaid
flowchart TD
    A["Take one line from inside the lock"] --> B{"Does it read or write shared data that can change?"}
    B -- Yes --> C["Keep it inside. Copy out values needed later"]
    B -- No --> D{"Must its effect occur in the same order as the state changes?"}
    D -- Yes --> E["Keep it inside"]
    D -- No --> F["Move it outside"]
```

#### Worked refactor

**Step 1, invariant:** `available >= 0` and `available + sold == TOTAL`.

**Steps 2 to 4:**

```c
void handle_buy(Inventory *inv, int client_fd, int order_id) {
    pthread_mutex_lock(&inv->mu);
    int ok = inv->available > 0;   // the check...
    if (ok) {
        inv->available--;          // ...and the action stay together
        inv->sold++;
    }
    int left = inv->available;     // copy out while still locked
    pthread_mutex_unlock(&inv->mu);

    char msg[128];                 // private: this thread's stack
    int n = snprintf(msg, sizeof msg, "order=%d ok=%d left=%d\n",
                     order_id, ok, left);
    if (write(inv->log_fd, msg, n) != n)
        fputs("diagnostic log write failed or was short\n", stderr);
    write_all(client_fd, msg, n);  // only this thread uses client_fd
}
```

**Why each move is safe:**

- `ok`, `left`, `order_id` and `msg` are private to this thread.
- `log_fd` never changes after the threads start.
- Log lines may now appear in a different order from the sales. That is acceptable **only because** this log is for diagnosis and nothing rebuilds state from it.
- Writing `inv->available` in the `snprintf` call instead of `left` would be the wrong move: it reads changing shared data without the lock.

**Result:** the hold time falls from about 100 µs to about 1 µs. The ceiling from *this lock* rises from 10,000 to about 1,000,000 per second. Real throughput will be lower, because something else (the log, the network or the CPU) will limit it first. Confirm with a before-and-after comparison under the same load: off-CPU time blocked in `pthread_mutex_lock` should drop.

#### "It only reads, so it needs no lock"

```c
void handle_status(Inventory *inv) {
    int a = inv->available;  // no lock: "we change nothing"
    int s = inv->sold;
    printf("total=%d\n", a + s);
}
```

> [!question] Check  
> Starting from `available = 1`, `sold = 999`, can this print a total other than 1000 while `handle_buy` runs?

> [!check]- Answer & Why  
> Yes. It can print 1001:
>
| Order | Reader | Buyer (holding the lock) |
| --- | --- | --- |
| 1 | reads `a = 1` |  |
| 2 |  | sets `available = 0` |
| 3 |  | sets `sold = 1000` |
| 4 | reads `s = 1000` |  |
>
> **Why:** the buyer's lock only excludes threads that also take that lock. The reader combined an old value with a new one. In C, this unsynchronized access is also undefined behavior, so even a single-field read is not safe.
>
> **Fix:** lock, copy both fields into locals, unlock, then print.

#### Prepare-then-publish

Now consider a price list that is reloaded from a file while requests read it. The invariant is that `price[i]` and `tax[i]` always come from the **same file load**.

Holding the lock while reading and parsing the file would stall every request, say for 20 ms. Filling the live list without the lock would expose a half-loaded one.

```c
#define ITEMS 1000
typedef struct { int price[ITEMS]; int tax[ITEMS]; } PriceList;

static pthread_mutex_t mu = PTHREAD_MUTEX_INITIALIZER;
static PriceList *current;   // protected by mu; loaded before workers start

int total_for(int item) {    // caller guarantees 0 <= item < ITEMS
    pthread_mutex_lock(&mu);
    int total = current->price[item] + current->tax[item];
    pthread_mutex_unlock(&mu);
    return total;            // a copy, not a pointer into the list
}

int reload(const char *path) {
    PriceList *next = malloc(sizeof *next);       // private
    if (next == NULL) return -1;
    if (load_price_list(path, next) != 0) {       // slow, still private
        free(next);
        return -1;                                // old list stays live
    }
    pthread_mutex_lock(&mu);
    PriceList *old = current;
    current = next;                               // publish
    pthread_mutex_unlock(&mu);
    free(old);                                    // no reader can still use it
    return 0;
}
```

```mermaid
sequenceDiagram
    participant L as Reload thread
    participant S as Shared pointer
    participant Q as Request thread
    Note over L: Build new list privately with no lock
    Q->>S: Lock, read old list, unlock
    L->>S: Lock, swap pointer, unlock
    Q->>S: Lock, read new list, unlock
    Note over L: Free old list
```

**Why `free(old)` is safe:** readers use the pointer only while holding `mu`. Any reader that saw the old list finished before the swap could take the lock. Every later reader sees the new list.

**The cost:** two lists exist during a reload. For a very large list, that extra memory could cause an OOM kill.

### Faded Example

An **outbox** holds up to 64 messages waiting to be sent. Formatting takes 30 µs and currently happens inside the lock.

**Invariant:** `0 <= count <= CAP`, and every entry in `slot[0..count-1]` points to a completely written message.

```c
#define CAP 64
typedef struct { char text[256]; } Msg;
typedef struct {
    pthread_mutex_t mu;
    Msg *slot[CAP];
    int count;
} Outbox;

int outbox_add(Outbox *box, const Event *ev) {  // ev is private to the caller
    Msg *m = malloc(sizeof *m);
    if (m == NULL) return -1;
    /* BLANK 1 */
    pthread_mutex_lock(&box->mu);
    if (/* BLANK 2 */) {
        pthread_mutex_unlock(&box->mu);
        /* BLANK 3 */
        return -1;
    }
    /* BLANK 4 */
    pthread_mutex_unlock(&box->mu);
    return 0;
}
```

> [!question] Fill the four blanks  
> Use `format_event(char *out, size_t size, const Event *ev)`. For each blank, say which part of the invariant it preserves.

> [!check]- Answer & Why
>
> 1. `format_event(m->text, sizeof m->text, ev);` The message is fully written **before** anyone else can reach it.
> 2. `box->count == CAP` The capacity check stays in the same lock hold as the insert, so `count` cannot exceed `CAP`.
> 3. `free(m);` The message was never published, so this thread still owns it. Omitting this leaks memory exactly when the service is overloaded.
> 4. `box->slot[box->count] = m; box->count++;` Both updates happen under one lock hold, so no thread using the lock sees a counted but empty slot.
>
> **Trade-off:** a full outbox now wastes the formatting work. Reading `count` without the lock to avoid this is a data race. A separate locked pre-check is only a hint, so you would still need the second check before inserting.

### Boundary Conditions & Failure Modes

#### 1. The new value depends on the old value

Preparing outside the lock can recreate the lost update from ch00.it05. Two threads copy version 7, each computes a change, and the second publish overwrites the first.

Use an expected-value check: publish only if the version is unchanged, and otherwise recompute.

```c
for (;;) {
    pthread_mutex_lock(&mu);
    Stats seen = shared;              // struct copy, contains no pointers
    pthread_mutex_unlock(&mu);

    Stats next = recompute(seen);     // slow, no side effects
    next.version = seen.version + 1;

    pthread_mutex_lock(&mu);
    int unchanged = (shared.version == seen.version);
    if (unchanged) shared = next;
    pthread_mutex_unlock(&mu);
    if (unchanged) break;
}
```

This assumes every writer of `shared` increases `version`. With frequent writers, repeated retries waste CPU, and keeping the computation inside the lock may be better.

#### 2. Order is part of the invariant

Suppose a log is replayed after a crash to rebuild a price. Thread A sets the price to 10, then thread B sets it to 20. If logging happens after unlock, the log can record 20 and then 10. Memory says 20, but recovery produces 10.

Here the invariant is that **log order matches state-change order**. Moving the append outside the lock breaks it.

#### 3. A pointer escapes the lock

A function that locks, returns `current`, and unlocks lets the caller use the list after `reload` has freed it. Return copied values, as `total_for` does.

#### 4. Splitting one operation into two lock holds

Each hold may look safe alone while the combined operation is not, as in the Entry Prediction. Two acquisitions also add overhead.

#### 5. The lock is not the bottleneck

If lock wait is a small share of request time, shrinking the critical section gives little improvement (Amdahl's limit). If it was the bottleneck, expect another resource to become the next one.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: quota handler  
> Each connection `fd` is used by one thread. `limit` and `audit_fd` are set before threads start. The audit log is never replayed, and its line order does not matter. `render_reply` reads only `r` and always fits in the buffer.
>
> 
>
```c
void handle(Quota *q, int fd, const Request *r) {
    pthread_mutex_lock(&q->mu);
    char reply[4096];
    int n = render_reply(reply, sizeof reply, r);            // 40 µs
    int ok = q->used < q->limit;
    if (ok) q->used++; else q->rejected++;                   // 1 µs
    char line[128];
    int m = snprintf(line, sizeof line, "id=%d ok=%d used=%d\n",
                     r->id, ok, q->used);                    // 3 µs
    write(q->audit_fd, line, m);                             // 16 µs
    if (ok) write_all(fd, reply, n);
    else write_all(fd, "limit\n", 6);                        // 60 µs
    pthread_mutex_unlock(&q->mu);
}
```
>
> State the invariant, compute the current lock ceiling, rewrite the function, and name the race created if the check and increment are separated.

> [!check]- Answer & Why  
> **Invariant:** `0 <= used <= limit`, and each request is counted exactly once, as either accepted or rejected.
>
> **Current ceiling:** $40+1+3+16+60 = 120$ µs, so about 8,333 requests per second.
>
> 
>
```c
void handle(Quota *q, int fd, const Request *r) {
    pthread_mutex_lock(&q->mu);
    int ok = q->used < q->limit;
    if (ok) q->used++; else q->rejected++;
    int used = q->used;
    pthread_mutex_unlock(&q->mu);

    char line[128];
    int m = snprintf(line, sizeof line, "id=%d ok=%d used=%d\n",
                     r->id, ok, used);
    if (write(q->audit_fd, line, m) != m)
        fputs("audit write failed or was short\n", stderr);

    if (ok) {
        char reply[4096];
        int n = render_reply(reply, sizeof reply, r);
        write_all(fd, reply, n);
    } else {
        write_all(fd, "limit\n", 6);
    }
}
```
>
> The hold is about 1 µs, giving a lock ceiling near 1,000,000 per second, not a promise of that throughput. Rendering now runs only for accepted requests.
>
> **Race if split:** with one quota slot left, two threads both see `used < limit`, both increment, and `used` exceeds `limit`.

> [!question] Transfer: a replica's view of the leader  
> In a replicated service, a **term** is a number that increases when a new leadership period begins. The invariants are that `term` never decreases and that `leader_id` belongs to that `term`. A teammate wrote:
>
> 
>
```c
void on_heartbeat(Replica *r, const char *buf, size_t len) {
    Heartbeat hb;
    if (decode_heartbeat(buf, len, &hb) != 0) return;
    if (hb.term > r->term) {
        pthread_mutex_lock(&r->mu);
        r->term = hb.term;
        r->leader_id = hb.leader_id;
        pthread_mutex_unlock(&r->mu);
    }
}
```
>
> A status function reads `r->term` and `r->leader_id` with no lock. Starting at term 4, find both failures and fix them.

> [!check]- Answer & Why  
> **Term goes backward:** threads carrying terms 5 and 6 both see that theirs exceeds 4. The term 6 thread writes first, then the term 5 thread overwrites it.
>
> **Mismatched pair:** the status reader can read the old term, pause while an update happens, and then read the new leader. It reports a combination that never existed.
>
> 
>
```c
// decode into the private hb first, with no lock
pthread_mutex_lock(&r->mu);
if (hb.term > r->term) {
    r->term = hb.term;
    r->leader_id = hb.leader_id;
}
pthread_mutex_unlock(&r->mu);

// status reader
pthread_mutex_lock(&r->mu);
int term = r->term;
int leader = r->leader_id;
pthread_mutex_unlock(&r->mu);
// format and send using only term and leader
```
>
> **Why:** decoding touches private data, so it belongs outside. The comparison reads changing shared data and decides the write, so both belong in one hold. This is a simplified update rule, not a full consensus implementation.

### Retention Anchors

**Decision triggers**

- I/O, parsing, formatting or allocation inside a lock: check whether it can move.
- A large value being rebuilt: prepare it privately, then publish it.
- A new value computed from an old one: check that the old one is still current before publishing.

**Invariants**

- Write the invariant before moving a line.
- A check and the action relying on it share one lock hold.
- Related fields are read and written under the same lock.
- After unlock, use private copies rather than the shared fields.

**Common error traps**

- "It only reads" does not make an unlocked access safe.
- One true equation can hide another broken rule, such as `available >= 0`.
- A shorter lock hold is wrong if it permits a wrong state.
- More threads do not raise a ceiling set by hold time.

**Next Steps:** ch03.it04, Fine-Grained Locks and Deadlock. Bring the habit of writing the invariant first, because it determines what one lock must cover.
