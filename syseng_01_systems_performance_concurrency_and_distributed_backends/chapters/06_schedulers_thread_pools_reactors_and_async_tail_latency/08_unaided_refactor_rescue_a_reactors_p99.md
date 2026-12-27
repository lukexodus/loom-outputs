## Unaided Refactor: Rescue a Reactor's p99

### Advance Organizer

**Goal.** You are given an asynchronous service you have never seen. Find what is stalling it, decide what stays on the event loop, and show that p99 meets a stated limit under open-loop load.

**Prerequisite refreshers**

- **Triage (ch01.it08):** name the symptom, form a layer hypothesis, and confirm it with an experiment before changing code.
- **Pool sizing (ch06.it02):** the average number of busy workers is $L = \lambda W$ (arrival rate × time each job holds a worker), and you add headroom above that.
- **Offload and yielding (ch06.it07):** long or blocking work leaves the loop through a bounded pool, or is cut into chunks.

**When this applies.** One thread runs an event loop, some requests are slow at the tail (the slowest 1%), and you can measure each route (request type) separately.

| Step | You produce |
| --- | --- |
| 1. Budget | A pass/fail line per route |
| 2. Measure | Per-route p99 under open-loop load |
| 3. Account | Time each handler holds the loop |
| 4. Justify | Where each handler runs, and why |
| 5. Bound | Pool sizes, limits, rejection behavior |
| 6. Verify | Same load again, then a spike |

### Entry Prediction

This service runs on a 4-core machine. One thread does all of this:

```c
for (;;) {
    int n = epoll_wait(ep, ev, MAXEV, -1);
    for (int i = 0; i < n; i++) dispatch(ev[i].data.ptr);   /* one at a time */
}

static void handle_lookup(conn *c)  { hash_get_and_format(c); queue_reply(c); }

static void handle_history(conn *c) {
    pread(history_fd, c->buf, 65536, offset_for(c));  /* usually misses page cache */
    format_history(c);
    queue_reply(c);
}

static void handle_invoice(conn *c) { render_invoice(c); queue_reply(c); }
```

| Route | Offered rate | Time per request |
| --- | --- | --- |
| lookup | 970/s | 0.1 ms CPU |
| history | 20/s | 20 ms blocked in `pread`, then 0.1 ms CPU |
| invoice | 10/s | 6 ms CPU |

An on-CPU flamegraph of the loop shows `handle_lookup` at about 61% of samples, `render_invoice` at 38%, and history at about 1%.

> [!question] Predict before reading on  
> A teammate proposes two changes: add a cache so half of history requests skip the disk, and make lookup twice as fast. The mean latency of all requests falls from 10.8 ms to 3.7 ms. The requirement is **lookup p99 ≤ 5 ms**. Does it now pass?

> [!check]- Answer & Why  
> **No.** In the model of this service, lookup p99 falls from about 71 ms to about 34 ms, still almost 7 times over the limit.
>
> The mean improved because most requests now wait less often. p99 is set by the unlucky 1% that arrive while the loop is stuck. A history miss still holds the loop for 20 ms, and there are still 10 misses every second. **A better mean does not imply a passing p99.**
>
> The flamegraph also misleads here. It samples only running code, so the 20 ms spent *blocked* in `pread` is absent.

### Conceptual Why + Worked Example

#### Step 1: Write the tail-latency budget

A **tail-latency budget** is a written limit on a high percentile, for one route, at a stated load. It is also a quantity you *spend*: a request's own work, plus waiting behind others, plus any handoff between threads must fit inside it.

| Route | p99 limit | Offered load | Rejected requests |
| --- | --- | --- | --- |
| lookup | 5 ms | 970/s | at most 0.1% |
| history | 40 ms | 20/s | at most 0.1% |
| invoice | 30 ms | 10/s | at most 0.1% |

*Why per route:* history is 2% of traffic, so an all-requests p99 can fall inside the history group and say nothing about lookup.

*Why include rejections:* otherwise you could "pass" by refusing the slow requests.

#### Step 2: Measure with open-loop load

Reuse your harness from ch01.it02. It sends on a schedule, whether or not earlier replies have returned.

```c
double due = start;
while (due < end) {
    sleep_until(due);
    send_request(pick_route(), due);   /* remember when it was DUE */
    due += random_gap(1.0 / rate);     /* random gaps, mean 1/rate */
}
/* latency = reply_time - due, recorded per route */
```

*Why time from `due`:* a harness that waits for replies, or times from the actual send, hides stalls (coordinated omission).

The numbers in this unit come from a small queue simulation of each service, with random arrivals and fixed work times. They are not measurements of real hardware.

Baseline p99: **lookup 70.7 ms, history 92.2 ms, invoice 77.8 ms**. All three fail.

#### Step 3: Account for loop time

Combine the on-CPU profile with an off-CPU profile (blocking stacks weighted by wait time).

| Handler | On-CPU per second | Off-CPU per second | Loop held per call |
| --- | --- | --- | --- |
| lookup | 970 × 0.1 = 97 ms | 0 | 0.1 ms |
| history | 20 × 0.1 = 2 ms | 20 × 20 = **400 ms** | 20.1 ms |
| invoice | 10 × 6 = 60 ms | 0 | 6 ms |

The loop is held about 56% of the time. It is not saturated, yet every route fails.

Now screen each long handler against the lookup budget. A lookup needs 0.1 ms for itself, so it can afford to wait about $w = 4.9$ ms.

One history call holds the loop for 20.1 ms. A lookup arriving in the **first 15.2 ms** of that window waits more than 4.9 ms. At 20 calls per second, those bad moments add up to 304 ms of each second, so about 30% of lookups are too late.

In general, with $\lambda_i$ long calls per second, each holding the loop for $B_i > w$:

$$
\text{share of requests waiting longer than } w \;\ge\; \sum_i \lambda_i (B_i - w)
$$

p99 allows at most 1%.

| Blocker | Calculation | Share too late |
| --- | --- | --- |
| history | 20/s × 0.0152 s | 30.4% |
| invoice | 10/s × 0.0011 s | **1.1%** |

Invoice alone breaks the budget, despite being 1% of traffic.

This assumes arrivals at random times. It is a floor, because it ignores blockers queuing behind each other. **Above 1% means fail. Below 1% does not prove a pass.**

(svg_diagram) Loop occupancy before and after the refactor. Ticks are lookup arrivals.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 270" role="img" aria-label="Before: lookups wait behind long history and invoice blocks on the loop. After: those blocks run on separate worker threads and the loop has only short slices." style="width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Loop occupancy before and after (svg_diagram)</title>  
<text x="10" y="18" fill="currentColor" font-weight="bold">Before</text>  
<g stroke="currentColor" stroke-width="1.5"><path d="M135 30v12M165 30v12M195 30v12M225 30v12M255 30v12M285 30v12M315 30v12M345 30v12M375 30v12M405 30v12M435 30v12M465 30v12M495 30v12M525 30v12M555 30v12M585 30v12M615 30v12M645 30v12" /></g>  
<text x="10" y="66" fill="currentColor">loop</text>  
<line x1="120" y1="62" x2="690" y2="62" stroke="currentColor" opacity="0.3" />  
<rect x="160" y="48" width="300" height="28" fill="`#b45309`" />  
<text x="310" y="67" fill="`#ffffff`" text-anchor="middle">history: 20 ms blocked</text>  
<rect x="462" y="48" width="90" height="28" fill="`#6d28d9`" />  
<text x="507" y="67" fill="`#ffffff`" text-anchor="middle">invoice 6</text>  
<path d="M160 84v6H552v-6" fill="none" stroke="currentColor" />  
<text x="356" y="106" fill="currentColor" text-anchor="middle">every lookup arriving here waits</text>  
<text x="10" y="138" fill="currentColor" font-weight="bold">After</text>  
<text x="10" y="166" fill="currentColor">loop</text>  
<line x1="120" y1="162" x2="690" y2="162" stroke="currentColor" opacity="0.3" />  
<g fill="`#0f766e`"><path d="M135 150h3v24h-3zM165 150h3v24h-3zM195 150h3v24h-3zM225 150h3v24h-3zM255 150h3v24h-3zM285 150h3v24h-3zM315 150h3v24h-3zM345 150h3v24h-3zM375 150h3v24h-3zM405 150h3v24h-3zM435 150h3v24h-3zM465 150h3v24h-3zM495 150h3v24h-3zM525 150h3v24h-3zM555 150h3v24h-3zM585 150h3v24h-3zM615 150h3v24h-3zM645 150h3v24h-3z" /></g>  
<text x="10" y="206" fill="currentColor">I/O worker</text>  
<rect x="160" y="188" width="300" height="28" fill="`#b45309`" />  
<text x="310" y="207" fill="`#ffffff`" text-anchor="middle">history: 20 ms blocked</text>  
<text x="10" y="246" fill="currentColor">CPU worker</text>  
<rect x="462" y="228" width="90" height="28" fill="`#6d28d9`" />  
<text x="507" y="247" fill="`#ffffff`" text-anchor="middle">invoice 6</text>  
</svg>

#### Step 4: Give a scheduling-model justification

A **scheduling-model justification** is a short argument for where each piece of work runs. It names the evidence, the arithmetic, and what would make you change your mind.

```mermaid
flowchart TD
    A["Handler or piece of a handler"] --> B{"Can it wait on something?"}
    B -- "Yes, and a non-blocking form works" --> C["Stay on loop as a state machine"]
    B -- "Yes, only a blocking call works" --> D["Bounded I/O offload pool"]
    B -- "No, pure CPU" --> E{"Hold time fits the budget check?"}
    E -- "Yes" --> F["Stay on loop"]
    E -- "No, spare core exists" --> G["Bounded CPU pool"]
    E -- "No, no spare core" --> H["Chunk and yield"]
```

| Work | Placement | Why | Revisit if |
| --- | --- | --- | --- |
| lookup | loop | 0.1 ms; handoff would add cost for no gain | its hold time grows |
| history `pread` | I/O pool | Linux regular-file reads still block with `O_NONBLOCK`, and `epoll` rejects regular files | a truly asynchronous read path replaces it |
| invoice | CPU pool | 6 ms fails the check at 1.1%; 3 cores are spare | no core is spare, then chunk |

Why keep a reactor at all? It lets one thread hold many mostly idle connections without a stack per connection. If the service had only a few dozen connections, a thread pool would be a reasonable rival design.

#### Step 5: Bound everything you moved

**Workers.** History keeps $20 \times 0.02 = 0.4$ workers busy on average; use 4 to absorb bursts. Invoice keeps $10 \times 0.006 = 0.06$ busy; use 1.

**Waiting room.** For jobs of roughly fixed length:

$$
\text{waiting slots} = \text{workers} \times \left\lfloor \frac{\text{limit} - \text{job time}}{\text{job time}} \right\rfloor
$$

The brackets mean "round down". History gets $4 \times \lfloor 20/20 \rfloor = 4$. Invoice gets $1 \times \lfloor 24/6 \rfloor = 4$. If job times vary, use a slow-end value.

```mermaid
flowchart LR
    S["Sockets"] --> L["Event loop, owns all connections"]
    L -- "copy of job, bounded" --> Q["Job queue"]
    Q --> W["Worker threads"]
    W --> R["Done queue"]
    W -- "1 byte" --> P["Wake pipe"]
    P --> L
    R --> L
    L -- "limit reached" --> X["Fast busy reply"]
```

```c
/* Loop thread */
static void handle_history(conn *c) {
    if (history_inflight == 8) { reply_busy(c); return; }  /* 4 running + 4 waiting */
    job *j = job_copy_inputs(c);       /* copies data and c->id, never the pointer */
    history_inflight++;                /* only the loop touches this: no lock */
    bq_push(&history_q, j);            /* capacity 8, so it never blocks here */
    c->state = WAITING_JOB;
}

/* Worker thread */
for (;;) {
    job *j = bq_pop(&history_q);       /* condition wait with predicate loop */
    read_and_format(j);                /* only this thread stalls */
    done_push(&history_done, j);       /* very short critical section */
    wake_loop();                       /* write 1 byte, after the push */
}

/* Loop thread, when the wake pipe is readable */
drain_pipe(wake_fd);                   /* read until EAGAIN, BEFORE popping */
while ((j = done_try_pop(&history_done))) {
    history_inflight--;
    conn *c = conn_lookup(j->conn_id); /* NULL if the client has gone */
    if (c) queue_reply_bytes(c, j->out, j->out_len);
    job_free(j);
}
```

Invoice follows the same pattern with its own queue and a limit of 5 (1 running + 4 waiting). Separate pools stop slow disk reads from delaying invoices.

#### Step 6: Verify, then spike

| Version | Mean, all | lookup p99 | history p99 | invoice p99 |
| --- | --- | --- | --- | --- |
| Baseline | 10.8 | 70.7 ✗ | 92.2 ✗ | 77.8 ✗ |
| Teammate's cache and faster lookup | 3.7 | 33.5 ✗ | 49.8 ✗ | 39.2 ✗ |
| Offload history only | 0.80 | **5.42 ✗** | 26.0 | 11.4 |
| Offload both | 0.58 | 0.22 | 20.3 | 11.2 |
| Both, 3× load |  | 0.33 | 26.6 | 14.2 |

All values are in ms. No requests were rejected in the last two rows.

> [!question] Why is row three worth stopping on?  
> The mean improved about 13 times. Why is the work not done?

> [!check]- Answer & Why  
> Lookup p99 is 5.42 ms against a 5 ms limit, because invoice still holds the loop. The screening estimate predicted this at 1.1%. A large improvement and a pass are different things.

For the overload test from ch05.it09, raise load until limits trigger. Check that busy replies are fast, queues and memory stay bounded, goodput holds, and latency recovers when the spike ends.

### Faded Example

A new service on 4 cores:

| Route | Rate | Work | p99 limit |
| --- | --- | --- | --- |
| session | 1,900/s | 0.05 ms CPU | 2 ms |
| login | 4/s | 40 ms CPU (password hash) | 150 ms |
| avatar | 50/s | 8 ms blocking file read | 30 ms |

Baseline session p99 is about 100 ms. Fill the blanks.

| Item | login | avatar |
| --- | --- | --- |
| Loop held per second | 160 ms | ___ |
| Share of sessions too late | ___ | ___ |
| Placement | ___ | ___ |
| Workers | 2 | 4 |
| Waiting slots | ___ | ___ |

> [!question] Complete the table  
> Also answer: would fixing only the largest blocker pass?

> [!check]- Answer & Why  
> Use $w = 2 - 0.05 = 1.95$ ms.
>
| Item | login | avatar |
| --- | --- | --- |
| Loop held per second | 160 ms | 400 ms |
| Share too late | 4 × 0.03805 = **15%** | 50 × 0.00605 = **30%** |
| Placement | CPU pool | I/O pool |
| Workers | 2 (0.16 busy on average) | 4 (0.4 busy on average) |
| Waiting slots | 2 × ⌊110/40⌋ = **4** | 4 × ⌊22/8⌋ = **8** |
>
> **Fixing only one fails.** Avatar alone leaves session p99 near 50 ms, and login alone leaves it near 22 ms. Each blocker independently exceeds the 1% allowance. With both moved, the model gives session 0.10 ms, login 40 ms and avatar 8 ms.
>
> Two login workers need two spare cores. The extra worker makes rejection from a short burst of logins much less likely.

### Boundary Conditions & Failure Modes

| What goes wrong | Why | Response |
| --- | --- | --- |
| Crash after a client disconnects | A worker or completion used a freed `conn *` | Pass copies and a never-reused connection ID |
| A finished job sits unanswered | Loop emptied the done queue before draining the pipe, so a wake was lost | Drain the pipe first, then the queue |
| Intermittent wrong data | Workers touch loop-owned state | Keep single ownership; return results as messages |
| Offload does not help CPU work | No spare core, so workers compete with the loop | Chunk; size each chunk from $w$ |
| Every handler is short, p99 still fails | The loop as a whole is near saturation | Reduce work, or run several loops with divided connections |
| Jobs finish after the client gave up | Queue has no deadline | Drop expired jobs before starting them |
| p99 changes a lot between runs | Too few samples in the slow 1% | Run longer, especially for rare routes |

**`async` is a label, not a relocation.** In languages with `async`/`await`, putting a blocking read or a long CPU loop inside an `async` function leaves it on the loop thread. Only a real suspension point or an explicit handoff releases the loop.

**More threads are not automatically more throughput.** If workers spend their time queued on one lock, adding workers adds waiting. Measure with a thread-count sweep.

### Exit Check (Unassisted Problem & Transfer)

Work on paper before opening either answer.

> [!question] Unassisted problem: search service, 4 cores
>
| Route | Rate | Work | p99 limit |
| --- | --- | --- | --- |
| suggest | 1,500/s | 0.2 ms CPU | 3 ms |
| export | 5/s | 12 ms CPU, then a 2 MB reply, sometimes to a slow client | 100 ms |
| enrich | 30/s | calls another service over TCP with a blocking `read`, waits 15 ms | 50 ms |
>
> All run on the loop. Give the screening estimate, a justification for each placement, the bounds, and your pass test.

> [!check]- Answer & Why  
> **Screening** ($w = 2.8$ ms): enrich 30 × 0.0122 = 37%; export 5 × 0.0092 = 4.6%. Both exceed 1%. The loop is also held 300 + 60 + 450 = 810 ms per second, which is 81%.
>
> **Placements**
>
> - **suggest:** stays on the loop.
> - **enrich:** stays on the loop, rewritten with a non-blocking socket, readiness events and a per-connection state machine. A thread pool is unnecessary because the wait is on a socket. Handle partial reads and writes.
> - **export:** one CPU worker (0.06 busy on average).
>
> **Bounds**
>
> - enrich: cap calls in flight (average is $30 \times 0.015 = 0.45$, so 16 is generous) and give each a deadline.
> - export: 1 × ⌊88/12⌋ = 7 waiting slots.
> - replies: a bounded output buffer per connection. Stop producing or close the connection when a slow client fills it, or memory grows with every slow reader.
>
> **Pass test:** open-loop at the stated rates, latency from due time, p99 per route, rejections at most 0.1%, then a spike. The model gives about 0.6, 22 and 16 ms. Fixing only enrich leaves suggest near 11 ms, a fail.

> [!question] Transfer: a stall with no slow handler  
> A gateway loop handles 2,000 requests/s at 0.08 ms CPU each. The limit is p99 ≤ 2 ms. Its handler takes `cfg_lock` to read the routing table. Every 2 s, a background thread takes the same lock and holds it for 30 ms while parsing a new config file. The loop's on-CPU flamegraph shows only routing. Diagnose, estimate and fix.

> [!check]- Answer & Why  
> **Diagnosis:** `pthread_mutex_lock` is a hidden blocking call on the loop. An off-CPU profile shows the loop waiting in it, and the stalls match the reload times.
>
> **Estimate:** 0.5 holds/s × (30 − 1.92) ms ≈ 14 ms per second, or **1.4% > 1%**. The model gives p99 near 13 ms.
>
> **Fix:** prepare then publish. Parse into a new table with no lock held, publish the pointer with a release store, and read it with an acquire load. Send the old pointer to the loop through the wake pipe and let the loop free it between handlers. This is safe here if the loop is the only reader and keeps no reference across handlers. The model gives p99 0.18 ms.
>
> **Why not offload routing?** A worker would still wait on the same lock, and every request would pay for a handoff. The problem is work inside the critical section, not the location of routing.

### Retention Anchors

**Decision triggers**

- p99 bad while CPU has headroom → look off-CPU on the loop.
- A rare route with a long hold → run the screening estimate.
- Waiting on a socket → non-blocking on the loop.
- Unavoidably blocking call → bounded offload pool.
- Long CPU work → CPU pool if a core is spare, otherwise chunks.

**Invariants**

- The loop owns connections; workers own job copies.
- Everything that waits has a limit.
- Latency is timed from when the request was due.
- A budget names route, percentile, load and allowed rejections.

**Error traps**

- "The mean dropped, so the tail is fixed."
- "It is only 1% of traffic, so it cannot matter."
- "The flamegraph shows nothing blocking." An on-CPU profile cannot.
- "It is `async`, so it does not block."
- "A screening estimate below 1% proves a pass." Only the load test can show that.
