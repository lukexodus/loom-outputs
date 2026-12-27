## Full Queue: Block, Reject or Drop

### Advance Organizer

**Where you are:** Chapter 5 of 10, unit 41 of 80. You can build a queue with a fixed capacity and predict how waiting grows. This unit decides what happens at the moment that capacity is used up.

**Refreshers:**

- **Little's Law (ch05.it02):** in a stable system, average items inside equals arrival rate times average time inside, $L = \lambda W$.
- **Bounded blocking queue (ch05.it04):** a mutex and condition variables keep the item count between zero and a fixed capacity.

**Terms used here:**

| Term | Meaning |
| --- | --- |
| **Producer** | The thread that puts an item into the queue |
| **Consumer** | The thread that takes items out and processes them |
| **Caller** | Whoever is waiting on the producer, such as a client that sent a request |
| **Service time** $s$ | How long the consumer spends on one item |
| **Drain rate** $\mu$ | Items completed per second while the consumers stay busy |
| **FIFO** | First in, first out |

**The problem:** a capacity bound protects memory, but it does not say what to do with item number $K+1$. That choice decides who pays during overload.

> [!question] Entry Prediction  
> A queue holds $K = 100$ requests. One consumer needs 10 ms per request. Requests arrive at 150 per second for 60 seconds, each on its own thread, and each thread calls a blocking `put`.
>
> A timer starts when `put` **succeeds** and stops when the consumer takes the item. What does this timer report, and how long does a request arriving at second 60 actually wait? Commit to two numbers.

> [!check]- Answer & Why  
> **The timer reports about 1 second. The newest caller waits about 30 seconds.**
>
> Inside the queue, at most 100 items × 10 ms = 1 s of work can be ahead of you. Outside it, the backlog keeps growing: 9,000 requests arrived, about 6,000 completed, so about 3,000 are still waiting. Most of them are threads stuck inside `put`, where the timer has not started.
>
> At 10 ms each, 3,000 requests take 30 s to clear. This assumes threads get in roughly in arrival order. POSIX condition variables do not promise that order, so some threads can wait even longer.

### Concrete-to-Abstract Model

#### One full loading dock, three rules

Picture a loading dock with a **full shelf: the bounded queue**. The **worker is the consumer**, and each arriving truck brings one crate. The worker's speed is the same in all three scenes.

<!-- tapestry-visual:start id=ch05.it05.v1 -->
![Three views of a loading dock with a full shelf. In the first, trucks queue on the road. In the second, a truck is turned away at the gate with its crate. In the third, the oldest crate is thrown into a bin so a new crate can be added.](Attachments/ch05_it05_v1.jpg)
*Same full shelf, same worker: block costs the arrival time, reject costs it an accepted request, drop-oldest costs stored data.*
<!-- tapestry-visual:end id=ch05.it05.v1 -->

- **Block: truck waits outside.** Nothing is lost, but the driver cannot do anything else.
- **Reject: turned away at gate.** The driver keeps the crate and knows immediately that it was not accepted.
- **Drop: oldest crate discarded.** The new arrival gets in, and whoever needed the old crate loses it.

**Where the picture misleads:** a waiting truck is visible and harmless while parked. A blocked thread may be holding a lock, and it does not show up in the queue's item count. A discarded crate is also obvious on a real dock, while a dropped item in software is invisible unless you count it.

#### The three policies in code

`q_push_locked` and `q_pop_locked` are the ring-buffer operations from your bounded queue. Shutdown handling is omitted.

```c
/* Producer blocking: wait until there is space. */
void q_put_block(queue_t *q, item_t x) {
    pthread_mutex_lock(&q->mu);
    while (q->count == q->cap)
        pthread_cond_wait(&q->not_full, &q->mu);   /* producer pays in time */
    q_push_locked(q, x);
    pthread_cond_signal(&q->not_empty);
    pthread_mutex_unlock(&q->mu);
}

/* Fail-fast rejection: never wait for space. */
bool q_try_put(queue_t *q, item_t x) {
    pthread_mutex_lock(&q->mu);
    bool ok = q->count < q->cap;
    if (ok) { q_push_locked(q, x); pthread_cond_signal(&q->not_empty); }
    else q->rejected++;
    pthread_mutex_unlock(&q->mu);
    return ok;                      /* false: caller still owns x */
}

/* Drop policy (drop-oldest): evict, then admit. */
bool q_put_drop_oldest(queue_t *q, item_t x, item_t *victim) {
    pthread_mutex_lock(&q->mu);
    bool full = q->count == q->cap;
    if (full) { *victim = q_pop_locked(q); q->dropped++; }
    q_push_locked(q, x);
    pthread_cond_signal(&q->not_empty);
    pthread_mutex_unlock(&q->mu);
    return full;                    /* true: free *victim outside the lock */
}
```

- **Producer blocking** means `put` does not return until space exists.
- **Fail-fast rejection** means `put` returns "full" without waiting for space. It still takes the mutex briefly.
- A **drop policy** is a rule for which item to discard. *Drop-newest* discards the arrival. *Drop-oldest* evicts the item that has waited longest.

If items are pointers to `malloc`'d memory, every rejected or evicted item needs an owner who frees it. Otherwise your overload path leaks.

#### Who pays

| Policy | Who pays | Price | Safe only when |
| --- | --- | --- | --- |
| Block | Producer, and anyone waiting on it | Time | The producer can safely stop |
| Reject | The new caller | A request not accepted | The caller receives and handles the answer |
| Drop-newest | Owner of the arriving data | Information | That data may be lost |
| Drop-oldest | Owner of the oldest data | Information | Old data may be lost |

Drop-newest and rejection can look identical inside the queue. The difference is whether the caller is **told**. For a remote caller, that means an explicit reply such as HTTP 503 ("service unavailable"). A successful socket `write` on the client side does not show that your server accepted or processed anything.

#### Where the waiting happens

```mermaid
flowchart LR
    A["Item arrives"] --> B{"Space in queue?"}
    B -- "yes" --> Q["Queue wait<br/>limited by capacity"]
    B -- "no, block" --> W["Entry wait outside<br/>not limited by capacity"]
    W --> B
    B -- "no, reject" --> R["Caller told: full"]
    B -- "no, drop newest" --> N["Arriving item discarded"]
    B -- "no, drop oldest" --> O["Oldest item discarded,<br/>new item admitted"]
    O --> Q
    Q --> S["Service"]
```

The invariant is $0 \le \text{count} \le K$. Every offered item must also be accounted for:

$$
\text{offered} = \text{completed} + \text{rejected} + \text{dropped} + \text{still pending}
$$

"Still pending" includes blocked producers, queued items and items in service. This is your conservation invariant test.

#### Turning capacity into a delay bound

With one FIFO consumer and a service time of at most $s$, an admitted item has at most $K-1$ queued items ahead of it, plus the rest of the one in service:

$$
W_{\text{queue}} \le K \cdot s
$$

With $c$ consumers that run independently, the bound is $\lceil K/c \rceil \cdot s$. So for a queue-delay bound $B$, choose at most $K = c \cdot \lfloor B/s \rfloor$.

**Little's Law gives a cross-check.** When the queue stays full, $L_q = K$. The rate *entering* the queue equals the drain rate $\mu$, not the offered rate. Therefore:

$$
W_q = \frac{K}{\mu}
$$

For $K = 100$ and $\mu = 500$ per second, $W_q = 0.2$ s.

This bound covers **queue wait only**. It excludes entry wait and service time. It also holds only while the assumed $s$ holds: if the consumer slows, the delay grows with it.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the order service that froze

**Symptom.** An order service has 32 handler threads. Each updates a table under `orders_mu`, then records an audit entry in a queue with $K = 50$. A consumer writes entries to disk. During a disk slowdown, even read-only order lookups freeze.

```c
pthread_mutex_lock(&orders_mu);
apply_order(&req);
q_put_block(&audit_q, rec);          /* may sleep while holding orders_mu */
pthread_mutex_unlock(&orders_mu);
```

**Step 1: read the off-CPU evidence.** Idle waits for new requests are excluded.

```plaintext
handler;handle_request;pthread_mutex_lock                   96.9%
handler;handle_order;q_put_block;pthread_cond_wait           3.1%
audit_consumer;write_record;fsync                (consumer: in disk wait)
```

*Why:* the wide mutex frame is the symptom. The narrow frame is one thread out of 32, and it is the lock holder.

**Step 2: rebuild the causal chain.**

```plaintext
disk write slows: 2 ms -> 50 ms per record
audit_q reaches 50/50
H1 holds orders_mu, sleeps in pthread_cond_wait
H2..H32 sleep on orders_mu, including read-only lookups
```

*Why:* `pthread_cond_wait` releases the mutex passed to it (`q->mu`). It does **not** release `orders_mu`.

**Step 3: classify the data.** Here, audit entries are required records, so dropping is ruled out.

**Step 4: state the bound.** Entries may wait at most 100 ms in the queue at the planned worst-case service time of 2 ms. So $K = 100 / 2 = 50$. The existing capacity was fine, and the policy was the bug.

**Step 5: choose who pays.** Reject before changing any state.

```c
pthread_mutex_lock(&orders_mu);
if (!order_is_valid(&req)) {
    pthread_mutex_unlock(&orders_mu);
    reply(conn, 400);
    return;
}
if (!q_try_put(&audit_q, rec)) {     /* no wait for space */
    pthread_mutex_unlock(&orders_mu);
    reply(conn, 503);                /* nothing was changed */
    return;
}
apply_order(&req);                   /* cannot fail after validation */
pthread_mutex_unlock(&orders_mu);
reply(conn, 200);
```

*Why this order:* applying first and then failing to enqueue would leave an order with no audit entry. Enqueuing under `orders_mu` also keeps audit entries in update order.

**Step 6: verify and state limits.** Under the same slowdown, `q_put_block` should vanish from the profile, the `rejected` counter should rise, and lookups should keep running. During the slowdown the 100 ms bound is **not** met, since 50 × 50 ms = 2.5 s. An in-memory queue is also not crash-safe: a `200` here does not mean the audit entry reached disk.

#### Faded practice: the live temperature display

A sensor thread produces 1,000 readings per second. Each reading is the sensor's **complete current temperature**. A consumer updates a display and needs 5 ms per reading.

- **Step 1 (done for you):** drain rate is $1/0.005 = 200$ per second, so the queue will fill.
- **Step 2 (done for you):** a newer reading fully replaces an older one.

> [!question] Complete steps 3 to 5  
> 3. Which policy do you choose, and who pays?  
> 4. A displayed reading may wait at most 20 ms in the queue. What is the largest $K$?  
> 5. About how many readings per second are discarded?

> [!check]- Answer & Why  
> **3. Drop-oldest.** Superseded readings pay. Losing them costs little because newer readings replace them. Drop-newest would keep stale values and discard fresh ones. Blocking would delay the sensor thread, so later readings would be taken or sent late.
>
> **4. $K = 4$,** because 4 × 5 ms = 20 ms. Eviction only removes items ahead of a reading, so it cannot lengthen that reading's wait.
>
> **5. About 800 per second** (1,000 offered − 200 completed). Count them: a sudden change in that rate is useful evidence.

#### Misconception 1: "Rejecting a request means the system has failed"

Take 4 consumers at 8 ms each (500 per second), 750 arrivals per second for 60 seconds, and 20 KB of memory per queued request.

| After 60 s | Accept everything, no bound | Reject when 100 are queued |
| --- | --- | --- |
| Completed | about 30,000 | about 30,000 |
| Rejected | 0 | about 15,000 |
| Backlog | about 15,000 (≈300 MB) | at most 100 (≈2 MB) queued |
| Newest item's queue wait | about 30 s | at most 0.2 s |

Both designs complete the same amount of work, because the drain rate sets that. Accepting everything only promises work that cannot be done on time, and it risks an OOM kill that loses the whole backlog.

Rejection is a **request-level** failure that keeps the service inside its bounds. It can still signal a problem: sustained rejection means you lack capacity headroom, and rejection at normal load means something is broken. More producer threads will not fix either one. If a lock limits the drain rate, more consumer threads will not fix it either.

#### Misconception 2: "Blocking the producer is always harmless"

Blocking loses no items, but it still costs time and can stop progress. You have seen it spread a stall through a lock and hide a long line outside the queue. It can also stop a service permanently.

> [!question] Find the permanent stall  
> One consumer drains `jobs`. While handling some jobs, it calls `q_put_block(&jobs, follow_up)` on the **same** queue. What happens if the queue is full at that moment?

> [!check]- Answer & Why  
> **The queue never moves again.** The consumer sleeps until `not_full` is signaled. That signal follows a removal, and the only thread that removes items is the sleeping consumer. It is waiting for itself, a one-thread circular wait. A larger $K$ only postpones the event.

Blocking is a good choice when the producer can simply slow down: for example, a file importer that holds no locks, has no other duty, is not the consumer, and runs as a small fixed number of threads.

### Exit Check (Production & Transfer)

> [!question] Exit 1: explain the cause  
> A teammate says, "Our queue is bounded and `put` blocks, so request latency is now bounded." Explain what is bounded, what is not, and what you would measure.

> [!check]- Answer & Why  
> **Bounded:** the number of queued items, and therefore queue wait, provided the service time holds.
>
> **Not bounded by the queue:** entry wait. Excess requests wait in blocked producers, and under sustained open-loop arrivals that line keeps growing, along with the memory those threads hold.
>
> **Measure:** start the timer when the request arrives, *before* `put`, and stop at completion. Also record time spent inside `put`. A load generator that waits for each reply before sending the next would hide the problem through coordinated omission.

> [!question] Exit 2: design three queues  
> Each case has its own queue. Choose a policy and say who pays.
>
> - **A.** Interactive report requests. 2 consumers, at most 25 ms each, queue-delay bound 300 ms, 120 arrivals per second. Also give $K$ and the rejected or dropped rate.
> - **B.** A nightly importer thread reading rows from a file and handing them to a database writer thread. Every row must be written.
> - **C.** Progress messages of the form "job is now 63% complete" sent to a slow screen.
>
> Then say what changes if C's messages instead read "3 more rows finished."

> [!check]- Answer & Why  
> **A: reject.** $K = 2 \times \lfloor 300/25 \rfloor = 24$. The drain rate is 80 per second, so about 40 requests per second (one third) are rejected. Little's Law agrees: 24 / 80 = 0.3 s. The waiting user gets a quick, explicit answer. This assumes the request is safe to decline.
>
> **B: block.** The file can wait, and no row may be lost. The importer pays by running at the writer's pace. This assumes it holds no lock while waiting. A finite $K$ still caps memory.
>
> **C: drop-oldest, with $K = 1$.** Only the latest percentage matters. Intermediate screen updates pay. The queue wait is at most one display service time.
>
> **If C sends "3 more rows finished":** each message is now an increment, so discarding one makes the total permanently wrong. Either send cumulative totals, which keeps drop-oldest safe, or choose a policy that does not discard accepted increments.

### Retention Anchors

**Core primitives**

- **Producer blocking:** the producer pays in time.
- **Fail-fast rejection:** the new caller pays and is told.
- **Drop policy:** the owner of the discarded data pays.

**Causal edges**

- Arrivals above drain rate → queue fills → the full-queue policy decides where the excess goes.
- Smaller $K$ → shorter maximum queue wait → earlier blocking, rejection or dropping.
- Blocking while holding a lock → one full queue stalls unrelated work.

**Choosing, as a rule of thumb**

1. May this data be discarded or replaced? If yes, drop, and pick oldest or newest deliberately.
2. If not, can the producer safely wait? If yes, block.
3. Otherwise, reject before changing any state.
4. State $B$, derive $K$, and count every rejection and drop.

**Boundary conditions**

- $K \cdot s$ (or $\lceil K/c \rceil \cdot s$) limits queue wait only, under FIFO and a known maximum $s$.
- A full-queue policy does not raise the drain rate.
- Acceptance into a memory queue is neither completion nor crash safety.
