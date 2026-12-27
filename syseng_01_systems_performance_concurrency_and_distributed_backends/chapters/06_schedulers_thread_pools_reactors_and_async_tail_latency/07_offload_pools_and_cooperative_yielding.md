## Offload Pools and Cooperative Yielding

### Advance Organizer

**Goal.** Get slow work off the event loop, bring the results back safely, and predict **where requests will wait afterwards**.

**What you already have**

- **ch06.it02:** A thread pool's size follows from how many jobs are busy on average and what limits each job (cores, or waiting on something external).
- **ch06.it06:** A single blocking call inside a handler stalls every connection that the loop serves.

**When this applies.** You have found a handler that holds the loop for too long. There are two cases.

| What holds the loop | Example | Tool |
| --- | --- | --- |
| A call that sleeps and has no non-blocking form you can use | a legacy client library, a hostname lookup | **Blocking offload pool** |
| A long computation you wrote yourself | scanning a million records | **Chunked computation**, or the pool |

**Three new terms**

- A **blocking offload pool** is a set of worker threads whose only job is to run work that the loop must not run itself.
- A **completion wake-up** is a signal that rouses the sleeping loop when a worker has a result ready.
- **Chunked computation** means doing a long job in short slices and returning to the loop between slices.

#### The slow trace

One loop thread serves cheap `GET` requests (0.1 ms each) and occasional `REPORT` requests, which call `legacy_report()` and sleep for 20 ms.

```text
time(ms)  loop thread
   0.0    conn 7  GET     -> reply
   0.1    conn 9  REPORT  -> legacy_report()   (off-CPU, asleep)
  20.1    legacy_report returns -> reply to conn 9
  20.1    conn 3  GET     -> reply    (arrived at 0.4, waited 19.7 ms)
```

Conn 3 needed 0.1 ms of work and waited almost 20 ms. This is head-of-line blocking.

> [!question] Entry Prediction  
> A teammate moves `legacy_report()` into a 4-thread pool with an **unbounded** queue and says the bottleneck is gone. Each report still takes 20 ms. Each queued job holds 64 KiB. Reports then arrive at 300 per second for 60 seconds.
>
> Predict (a) event-loop lag, (b) queued memory after 60 s, and (c) how long a report arriving at second 60 waits.

> [!check]- Answer & Why  
> Capacity is $4 / 0.020 = 200$ reports per second, so the backlog grows by $300 - 200 = 100$ jobs per second.
>
> - **(a)** Loop lag stays low, because the loop only hands jobs over.
> - **(b)** $6000$ jobs $\times 64$ KiB $\approx 375$ MiB, and still growing if the spike continues.
> - **(c)** $6000 / 200 = 30$ seconds.
>
> **Why:** offloading protects the *loop*. It does not raise capacity beyond what the pool can complete. The waiting moved from the loop into the pool queue, where a loop-lag graph cannot see it. If clients give up after 2 s, reports arriving after about second 4 are computed for nobody.

### Conceptual Why + Worked Example

**Service:** 2,000 requests/s. 95% are `GET` (0.1 ms of loop CPU). 5% are `REPORT` (20 ms asleep inside `legacy_report()`, which we assume is safe to call from several threads).

#### Step 1: Show that the loop is the bottleneck

Loop time needed per second of traffic:

$$
1900 \times 0.1\text{ ms} + 100 \times 20\text{ ms} = 190 + 2000 = 2190\text{ ms}
$$

The loop has only 1000 ms per second. It is saturated, and 5% of requests cause over 90% of the demand. After offloading, the loop needs about $2000 \times 0.1 = 200$ ms per second.

#### Step 2: Size the pool and bound it

| Quantity | Reasoning | Value |
| --- | --- | --- |
| Average busy workers | $L = \lambda W = 100 \times 0.020$ | 2 |
| Workers, with headroom | run at about 50% utilization | 4 |
| Pool capacity | $4 / 0.020$ | 200 jobs/s |
| Queue allowance | accept at most about 80 ms of queueing: $200 \times 0.080$ | 16 jobs |
| Limit on jobs **in flight** | 4 running + 16 queued | 20 |

**In flight** means submitted by the loop but not yet handled back by the loop. Limiting this one number bounds the work queue *and* the result queue, so neither can overflow.

#### Step 3: See the whole path

```mermaid
flowchart LR
  C["Clients"] --> RX["Kernel receive buffers"]
  RX --> L["Loop thread: parse and dispatch"]
  L -->|"GET"| OUT["Bounded output buffer"]
  L -->|"REPORT, below limit"| Q["Work queue"]
  L -->|"REPORT, at limit"| REJ["Busy reply"]
  REJ --> OUT
  Q --> W["4 workers: blocking call"]
  W -->|"1. push result"| D["Result queue"]
  W -->|"2. signal"| E["eventfd"]
  E -->|"wakes"| L
  D -->|"3. loop drains"| L
  OUT --> C
```

The return path needs a wake-up because the loop sleeps in `epoll_wait` (Linux's readiness-notification call). Pushing a result into a queue in memory does not wake it.

We use an **eventfd**: a Linux file descriptor that holds a counter. A `write` adds to the counter. A `read` returns the total and resets it to zero. The descriptor is readable while the counter is above zero, so the loop can watch it like a socket. (A pipe can do the same job on other POSIX systems.)

#### Step 4: Write the handoff

The ring is the circular-index queue you know, here protected by a mutex. The lock-free single-producer single-consumer ring from ch04.it04 cannot be dropped in as the result queue, because **four** workers produce into it. That breaks its single-owner index rule. One such ring per worker would be a valid alternative.

```c
#define NWORKERS      4
#define QUEUE_CAP     16
#define MAX_IN_FLIGHT (NWORKERS + QUEUE_CAP)

typedef struct {
    uint32_t slot, gen;       /* which connection, and which "life" of that slot */
    char input[256];          /* private copy: workers never read conn buffers */
    char output[1024];
    int  status;
} job_t;

typedef struct { job_t *item[MAX_IN_FLIGHT]; int head, count; } ring_t;

static void ring_push(ring_t *r, job_t *j) {
    r->item[(r->head + r->count++) % MAX_IN_FLIGHT] = j;
}
static job_t *ring_pop(ring_t *r) {          /* caller checks count > 0 */
    job_t *j = r->item[r->head];
    r->head = (r->head + 1) % MAX_IN_FLIGHT;
    r->count--;
    return j;
}

static pthread_mutex_t mu = PTHREAD_MUTEX_INITIALIZER;
static pthread_cond_t  work_ready = PTHREAD_COND_INITIALIZER;
static ring_t todo, done;
static int done_fd;     /* eventfd(0, EFD_NONBLOCK | EFD_CLOEXEC), watched for EPOLLIN */
static int in_flight;   /* touched by the LOOP THREAD ONLY, so no lock or atomic */

/* Loop thread. Returns false instead of waiting. */
static bool submit(job_t *j) {
    if (in_flight == MAX_IN_FLIGHT) return false;
    pthread_mutex_lock(&mu);
    ring_push(&todo, j);
    pthread_cond_signal(&work_ready);
    pthread_mutex_unlock(&mu);
    in_flight++;
    return true;
}

static void *worker(void *arg) {
    (void)arg;
    for (;;) {
        pthread_mutex_lock(&mu);
        while (todo.count == 0) pthread_cond_wait(&work_ready, &mu);
        job_t *j = ring_pop(&todo);
        pthread_mutex_unlock(&mu);

        /* slow call runs with NO lock held */
        j->status = legacy_report(j->input, j->output, sizeof j->output);

        pthread_mutex_lock(&mu);
        ring_push(&done, j);                    /* first: publish the result */
        pthread_mutex_unlock(&mu);

        uint64_t one = 1;                       /* then: wake the loop */
        if (write(done_fd, &one, sizeof one) != sizeof one) abort();
    }
    return NULL;
}
```

**Why `submit` refuses.** In ch05.it05, a full queue could block, reject or drop. Here the producer is the loop, so **blocking the producer blocks every connection**. The caller must send a busy reply (or stop reading from that connection) instead.

#### Step 5: Handle completions

```c
static void on_done_fd_readable(void) {
    uint64_t n;
    if (read(done_fd, &n, sizeof n) < 0 && errno != EAGAIN)
        abort();                                /* A: clear the signal first */

    for (;;) {                                  /* B: then drain everything */
        pthread_mutex_lock(&mu);
        job_t *j = done.count ? ring_pop(&done) : NULL;
        pthread_mutex_unlock(&mu);
        if (!j) break;

        in_flight--;
        conn_t *c = &conns[j->slot];
        if (c->gen == j->gen)                   /* C: same connection life? */
            conn_queue_response(c, j);          /* only the loop touches sockets */
        free(j);
    }
}
```

| Line | Why it must be so | Bug if done otherwise |
| --- | --- | --- |
| A | A result pushed after the `read` leaves the counter above zero, so the loop wakes again | Draining first can consume the signal for a result you never saw. It is stranded until another job finishes |
| B | Several writes can merge into one readable event | Taking one job per wake-up leaves results behind |
| C | The client may disconnect and the slot may be reused. `conn_close` increments `gen` | A raw pointer could send one client's report to another, or touch freed memory |

Line C is the same idea as the version-tagged pointer you used against ABA.

#### Step 6: Predict the new queueing, then confirm it

At 300 reports/s, about 200/s complete and about 100/s get a busy reply. At most 20 jobs exist, and admitted jobs queue for about 80 ms at most (assuming 20 ms service time holds).

Confirm with an open-loop load test and measure **both**:

1. Event-loop lag, which should fall from tens of milliseconds to well under 1 ms.
2. **Pool queue wait** (timestamp at submit, compare at dequeue), plus the rejection count.

Measuring only the first repeats the teammate's mistake.

#### Worked example: chunked computation

A `STATS` request sums 1,000,000 records at about 40 ns each, so it holds the loop for 40 ms. Only the loop modifies these records. Sending the scan to a worker would require a lock or a copy, so we slice it and keep it on the loop.

```c
#define CHUNK 25000          /* about 1 ms here; measure on your hardware */

typedef struct stats_task {
    uint32_t slot, gen;
    size_t   next;           /* saved continuation: where to resume */
    uint64_t sum;
    struct stats_task *link;
} stats_task_t;

static bool stats_step(stats_task_t *t) {      /* true when finished */
    size_t end = t->next + CHUNK;
    if (end > nrecords) end = nrecords;
    for (size_t i = t->next; i < end; i++) t->sum += records[i].bytes;
    t->next = end;
    return end == nrecords;
}

for (;;) {                                      /* the event loop */
    int timeout = runq_empty() ? -1 : 0;        /* don't sleep on pending work */
    int n = epoll_wait(ep, ev, MAXEV, timeout);
    for (int i = 0; i < n; i++) dispatch(&ev[i]);

    stats_task_t *t = runq_pop();               /* ONE chunk per turn; may be NULL */
    if (!t) continue;
    if (conns[t->slot].gen != t->gen) free(t);  /* client left: stop working */
    else if (stats_step(t)) { reply_stats(t); free(t); }
    else runq_push(t);                          /* go to the back of the line */
}
```

**Why it works.** Returning to `epoll_wait` between slices lets waiting sockets get served. A new event now waits behind about 1 ms of scanning instead of 40 ms. This is **cooperative yielding**: nothing interrupts your code, so you must hand control back yourself.

**Where the queue went.** It is now the loop's run queue. With 8 scans active, each gets one turn in 8, so each takes at least $8 \times 40 = 320$ ms. Cap the number of active scans and reject beyond the cap.

**What it does not do.** Each scan still costs 40 ms of loop CPU. At 30 scans/s that is 1200 ms per second, and the loop is saturated however small the chunks are.

### Faded Example

A single-loop log forwarder receives 4,000 requests/s. 1% of them need `getaddrinfo()` (a hostname lookup that blocks), averaging 50 ms. A lookup should queue for at most about 100 ms. Complete the design.

```c
#define NWORKERS   /* (A) */
#define QUEUE_CAP  /* (B) */

/* loop thread, when a request needs a lookup */
if (!submit(j)) {
    /* (C) what happens to the job and the client? */
}

/* worker, after the lookup */
j->status = getaddrinfo(j->host, j->port, &hints, &j->result);
/* (D) two actions, in order */

/* loop thread, when done_fd is readable */
/* (E) what must happen before draining? */
while ((j = pop_done()) != NULL) {       /* pop_done locks internally */
    in_flight--;
    /* (F) use the result safely, then clean up */
}
```

> [!question] Fill in (A) to (F), with one reason for each.

> [!check]- Answer & Why  
> **(A)** Lookups arrive at $40$/s, so average busy workers is $40 \times 0.050 = 2$. Choose **4**, giving 50% utilization and a capacity of 80/s.
>
> **(B)** $80 \times 0.100 = $ **8**, for an in-flight limit of 12.
>
> **(C)** Free the job, then queue a busy reply. Waiting for space would stall all 4,000 requests/s for the sake of 1% of them.
>
> 
>
```c
free(j); conn_queue_busy(c);
```
>
> **(D)** Publish, then signal. A signal sent first can wake the loop before the result is in the queue, and nothing wakes it again.
>
> 
>
```c
push_done(j);                 /* locks internally */
uint64_t one = 1;
if (write(done_fd, &one, sizeof one) != sizeof one) abort();
```
>
> **(E)** `read(done_fd, ...)` to reset the counter. Reading after draining can erase the signal for an undrained result.
>
> **(F)** Check the generation before replying. Free the lookup result **whether or not** the client is still there.
>
> 
>
```c
if (conns[j->slot].gen == j->gen) use_result(&conns[j->slot], j);
if (j->status == 0) freeaddrinfo(j->result);
free(j);
```
>
> `in_flight--` also runs for departed clients. Otherwise each disconnect permanently uses up one of the 12 places.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Response |
| --- | --- | --- |
| CPU-bound jobs, more workers than free cores | Workers take turns on the same cores, so capacity does not rise and context switches add cost | Size by available cores |
| Jobs share a lock | A lock held 5 ms per job caps throughput at 200 jobs/s with 4 workers or 400 | Shorten or shard the critical section |
| Very small jobs (a few microseconds) | Handoff (lock, thread wake-up, signal) costs more than the work | Run inline |
| One slow dependency shares the pool | Its stuck calls occupy every worker, and unrelated jobs wait | Separate bounded pools, and time limits on calls |
| Client disconnects mid-job | The running call is not cancelled and still occupies a worker | Discard the stale result. Optionally skip jobs not yet started |
| Several requests on one connection | Later jobs can finish first, so replies go out of order | Pause reading until the reply is queued, or order replies by sequence number |
| Data changes between chunks | The result mixes old and new values | Accept it explicitly, or scan a snapshot |
| A blocking call inside a chunk | Slicing your loop cannot split someone else's call | Offload it |

**The `async`/`await` trap.** In languages with these keywords, marking a function `async` does not move its work to another thread. A blocking call or long computation inside it still holds the loop. Control returns to the loop only when execution actually suspends.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> An 8-core host runs one loop thread. Health checks cost 0.05 ms. Thumbnail requests arrive at 300/s and each needs 16 ms of pure CPU on private input. The current design uses 64 workers and an unbounded queue. Memory climbs during spikes.
>
> Redesign it: choose the worker count, bound thumbnail queueing to about 80 ms, and predict behaviour at 600 thumbnails/s.

> [!check]- Answer & Why  
> **Demand:** $300 \times 0.016 = 4.8$ cores busy on average.
>
> **Workers:** leave one core for the loop and use **7**. Capacity is $7 / 0.016 \approx 437$ jobs/s, about 69% utilization at normal load. 64 workers cannot create more cores.
>
> **Bound:** $437 \times 0.080 \approx 35$ queued, so limit in-flight jobs to about **42**. `submit` rejects at the limit without blocking.
>
> **At 600/s:** about 437/s complete and about 163/s are rejected. Queueing stays near 80 ms and job memory stays bounded. Health checks remain quick if the loop actually gets its core. This assumes nothing else competes for the CPUs and the jobs share no lock.
>
> **Why chunking is the wrong fix:** 4.8 cores of demand cannot fit on one loop thread.

> [!question] Transfer: a novel symptom  
> After an offload refactor, p99 is 25 ms under heavy load but close to 1 s at night, when traffic is nearly zero. Workers finish each job in 20 ms. The loop calls `epoll_wait` with a 1000 ms timeout and drains the result queue after every return. What is wrong, and why does load hide it?

> [!check]- Answer & Why  
> The **completion wake-up is missing** or not registered with `epoll`. Workers push results, but nothing rouses the loop. It notices them only when some other event or the timeout ends the wait.
>
> Under heavy load, sockets become ready constantly, so the loop drains the result queue often by accident. At night it can sleep for almost the full second.
>
> **Fix:** register an eventfd for read readiness, write to it after publishing each result, and read it before draining. Shortening the timeout only reduces the delay while adding pointless wake-ups.

### Retention Anchors

**Decision triggers**

| You see | Reach for |
| --- | --- |
| A blocking call you cannot make non-blocking | Bounded offload pool |
| Your own long loop over loop-owned data, with modest total demand | Chunking |
| CPU demand near or above one core | Pool on spare cores, or reduce the work |
| Low loop lag but slow requests | Inspect the pool queue wait |
| Slower when idle than when busy | Check the completion wake-up |

**Invariants**

1. The loop never waits for the pool.
2. Jobs in flight have a fixed upper limit.
3. Workers own their job data, and only the loop touches connections.
4. Publish the result, then signal. Clear the signal, then drain everything.
5. Check the connection generation before using a result.

**The sentence to remember:** offloading **moves** the queue. Your job is to say where it went, how long it can get, and what happens when it is full.
