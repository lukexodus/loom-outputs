## Backpressure End to End

### Advance Organizer

In this chapter you have seen a backlog grow when arrivals outrun service, used $L = \lambda W$ (items inside = arrival rate × time inside), and bounded a single queue. A real backend is a **chain** of holding places. This unit asks whether a slow stage at the end can make the sender at the front stop, and what breaks that.

Three refreshers:

- **Sockets:** `read` and `write` on a TCP file descriptor move bytes between your program and buffers held by the operating system kernel.
- **Batching and partial transfers (ch02.it06):** one call may move fewer bytes than you asked for, so you loop, and handling items in batches spreads a fixed cost over many of them.
- **Full queue (ch05.it05):** a full bounded queue must block the producer, reject the item with an answer, or drop it.

Where this sits: one bounded queue → **a bounded pipeline** → what senders do when they will not wait (next unit).

> [!question] Entry Prediction  
> A client streams 4 KiB records over TCP at 25,000 per second. In the server, a **reader** thread puts them in queue `q1`, a **parser** thread moves them to queue `q2`, and a **writer** thread appends them to a log file. Both queues are bounded and block when full. The disk slows so the writer manages only 5,000 per second.
>
> 1. What happens to the client within a few seconds?
> 2. Would your answer change if only `q1` had no limit?

> [!check]- Answer & Why
>
> 1. The client's `write()` starts blocking, and on average it advances at 5,000 records per second. Each full holding place makes the one before it wait, all the way back to the client.
> 2. Yes. The client keeps sending at 25,000 per second and server memory grows. `q1` accepts everything, so nothing upstream of it ever learns that the disk is slow.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: tanks in a row

Picture water tanks in a line. The source tap fills the first, and each drains into the next. Each inlet has a **float valve**, which shuts when its tank is full. Narrow the final outlet. The last tank fills and shuts its inlet, then the one before it fills, and so on until the source tap is shut.

Now replace one middle tank with a huge tank that has no lid and no float valve. It takes water as fast as it arrives. The tanks before it stay low, the source stays fully open, and nothing looks wrong until it overflows.

<!-- tapestry-visual:start id=ch05.it06.v1 -->
![Two rows of linked tanks. In the top row every tank is full and every inlet valve is closed, so the source tap stops behind a narrow outlet. In the bottom row an oversized lidless tank is overflowing while the tank before it stays nearly empty and the source tap runs fully.](Attachments/ch05_it06_v1.jpg)
*Top: the slowdown reaches the source. Bottom: one unlimited tank absorbs it and the source never learns.*
<!-- tapestry-visual:end id=ch05.it06.v1 -->

**The mapping:** a tank is a place where data waits, its size is a capacity, the float valve is "make the sender wait", the narrow outlet is the slow disk, and overflow is the out-of-memory (OOM) kill.

**Where the analogy breaks:** water moves smoothly, but data moves in records and chunks, so real queues fill and drain in spurts. The "valve" between two machines is a number sent in a network message, not physical contact. And an OOM kill does not spill the excess: it kills the whole process, and everything in all its queues is lost.

#### Representational: the same event with numbers

Assume these sizes. The two kernel buffer sizes are illustrative, since real ones vary and adjust themselves.

| Holding place (slow end first) | Capacity | Records |
| --- | --- | --- |
| `q2`, parser → writer | 8 MiB | 2,048 |
| `q1`, reader → parser | 16 MiB | 4,096 |
| Server's kernel **receive buffer** | 4 MiB | about 1,024 |
| Client's kernel **send buffer** | 4 MiB | about 1,024 |

The surplus is $25{,}000 - 5{,}000 = 20{,}000$ records per second. Treat the rates as perfectly steady:

| Time after slowdown | What is filling | Who now has to wait |
| --- | --- | --- |
| 0 to 0.10 s | `q2` | parser, inside its push to `q2` |
| 0.10 to 0.31 s | `q1` | reader, inside its push to `q1` |
| 0.31 to 0.36 s | server receive buffer | client's kernel stops transmitting |
| 0.36 to 0.41 s | client send buffer | client's `write()` |
| afterwards | nothing grows | client moves only as space frees up |

```mermaid
flowchart LR
    C["Client thread"] -->|write| SB["Client send buffer"]
    SB -->|network| RB["Server receive buffer"]
    RB -->|read| R["Reader"]
    R -->|push| Q1["q1 bounded"]
    Q1 --> P["Parser"]
    P -->|push| Q2["q2 bounded"]
    Q2 --> W["Writer"]
    W -->|write + fsync| D["Slow disk"]
    D -.->|1 writer is slow| W
    Q2 -.->|2 full, parser waits| P
    Q1 -.->|3 full, reader waits| R
    RB -.->|4 window reaches 0| SB
    SB -.->|5 full, write blocks| C
```

Solid arrows carry data forward. Dotted arrows show the waiting moving backward. (`fsync` is the call that forces a file's written data onto the storage device.)

#### Abstract: the rule

**Pressure propagation** is this backward travel of a slowdown: a stage that cannot hand off its output stops taking input, which fills the holding place before it.

> **Chain rule.** A slowdown reaches the source only if *every* holding place between them (1) has a finite capacity that fits in memory and (2) when full, makes its upstream wait, or sends back a refusal that the upstream obeys.

A holding place that violates (1) is the **unbounded weak link**: it can keep accepting until memory runs out.

While the chain holds, with arrival rate $\lambda$, drain rate $\mu$ and total capacity $N$ records:

$$
t_{\text{stall}} \approx \frac{N}{\lambda - \mu} = \frac{8{,}192}{20{,}000} \approx 0.41\ \text{s}
$$

$$
W_{\text{full}} \approx \frac{N}{\mu} = \frac{8{,}192}{5{,}000} \approx 1.6\ \text{s}
$$

The second line is Little's Law. A record entering a full chain waits about 1.6 s before reaching disk. **Bounds cap memory, and their sizes also set the delay under stall.** Bigger buffers only postpone the stall and lengthen that delay. Both figures are estimates that ignore records held in threads' hands.

### First-Principles Mechanism & Misconceptions

#### The TCP flow-control window

The client and server share no mutex or condition variable. So how can a full `q1` on one machine stop a thread on another?

The **TCP flow-control window** (or receive window) is the number of further bytes the receiver says it has room for. The receiver's kernel puts this number in the messages it sends back, including its acknowledgements (ACKs). The sender's kernel may not send data beyond it.

The causal chain:

1. The server program stops calling `read()`.
2. Arriving bytes stay in the server's receive buffer.
3. Free space shrinks, so the advertised window shrinks to zero.
4. The client's kernel stops sending data. It sends occasional tiny probes to discover when room opens.
5. The client program keeps calling `write()`, which copies into the client's send buffer until that is full.
6. `write()` on an ordinary blocking socket now **blocks**: the client thread goes off-CPU.

When the server reads again, space opens, the window is advertised again, and the steps undo themselves.

Note what the window measures: **free space in a kernel buffer**. It says nothing about whether your program processed, saved or even looked at the bytes it already read. (TCP has a separate limit that protects the network. This one protects the receiver's buffer.)

#### Worked example: building a chain that holds

The queue is the condition-variable pattern you know, stored as a circular array:

```c
struct bq {
    void **slot;
    size_t cap, head, count;
    pthread_mutex_t mu;
    pthread_cond_t not_full, not_empty;
};

static void bq_push(struct bq *q, void *item) {
    pthread_mutex_lock(&q->mu);
    while (q->count == q->cap)            /* full: the caller waits */
        pthread_cond_wait(&q->not_full, &q->mu);
    q->slot[(q->head + q->count) % q->cap] = item;
    q->count++;
    pthread_cond_signal(&q->not_empty);
    pthread_mutex_unlock(&q->mu);
}

static void *reader(void *arg) {
    int fd = *(int *)arg;
    for (;;) {
        char *rec = malloc(REC);          /* REC = 4096; one record in hand */
        if (!rec || read_full(fd, rec, REC) < 0) { free(rec); break; }
        bq_push(&q1, rec);                /* stuck here means no more read() */
    }
    return NULL;
}
```

`read_full` loops until all `REC` bytes arrive. The pop side mirrors the push and signals `not_full`.

Why each step matters:

1. **`while`, not `if`:** a woken thread must recheck that there is still room.
2. **Push before the next read:** the reader can hold only one record outside `q1`. A full `q1` therefore stops `read()`, which closes the window.
3. **Parser:** pop from `q1`, then push to `q2`. It holds one record, so a full `q2` stops it from popping `q1`.
4. **Writer:** pop up to 256 records, write each with a partial-write loop, then `fsync` once for the batch. Those 256 are memory outside any queue, so count them.

#### What a run shows

This pipeline was run on a 2-core Linux sandbox, with client and server in one process talking over loopback (the machine's internal network path). A 200 ms sleep per writer batch imitated a slow disk, limiting it to about 5 MiB/s.

| Elapsed | Client has sent | Process resident memory |
| --- | --- | --- |
| 1 s | 31 MiB | 26 MiB |
| 2 s | 37 MiB | 26 MiB |
| 3 s | 41 MiB | 26 MiB |
| 4 s | 47 MiB | 26 MiB |

After the buffers filled, the client advanced at roughly the writer's rate and memory stayed flat.

In a second run, `q1` got 4 million slots (16 GiB of records, effectively unlimited). After **1 second** the client had sent 1,122 MiB, resident memory was 1,122 MiB, and the test stopped itself. Your numbers will differ, but the shapes should not.

#### Misconception 1: "I bounded the queue, so memory is bounded"

> [!question] Predict  
> The autopsy blamed the queue in front of the disk, so you cap `q2` at 2,048 and leave `q1` as a growable linked list. Using the rates above, what is memory doing 30 seconds into the stall?

> [!check]- Answer & Why  
> **Refute:** it is still climbing. The parser now blocks on `q2`, so `q1` grows at 20,000 records per second. After 30 s that is about 600,000 records, roughly 2.3 GiB.
>
> **Repair:** bounding `q2` only moved the growth one hop upstream. Walk the whole path and give every holding place a limit. A bound protects what it holds, not the pipeline.

Weak links often do not look like queues:

| Hiding place | Why it has no limit |
| --- | --- |
| Growable array or list of "pending" work | grows with every append |
| A new thread for each record | every waiting thread holds a record and a stack |
| Fixed buffer per connection, unlimited connections | total = per-connection size × any number |
| Queue of replies for a client that reads slowly | the pressure problem in the reverse direction |
| Queue limited by item count, items of any size | the byte total has no limit |
| List inside the *client* ahead of its `write()` thread | `write()` blocks, but the producer keeps appending |

#### Misconception 2: "TCP has flow control, so my server is protected"

> [!question] Predict  
> A server's reader does this: `for (;;) { rec = next_record(fd); list_append(&pending, rec); }`. A separate thread drains `pending` to the slow disk. Will TCP slow the client down?

> [!check]- Answer & Why  
> **Refute:** no. The reader empties the receive buffer as fast as data lands, so the window stays open. `pending` grows by about 80 MB/s, and 4 GiB of free memory lasts under a minute.
>
> **Repair:** replace the list with a bounded blocking queue. When the reader cannot push, it stops reading, and only then does TCP have anything to report.

TCP carries pressure across the network **only as far as your program lets it**: an eager reader converts a limited kernel buffer into unlimited process memory.

#### Finding the break

Look at each holding place while the slowdown is happening. `ss -tmn` shows `Recv-Q` (bytes received but not yet read by the program) and `Send-Q` (bytes not yet acknowledged by the other side). An off-CPU profile shows where each thread waits, and a depth counter on each queue shows the rest.

| Evidence | Chain holds | Broken at `q1` (no limit) |
| --- | --- | --- |
| `q2` depth | full | full |
| `q1` depth | full, steady | **rising** |
| Server `Recv-Q` | high | near 0 |
| Reader waits in | `bq_push` | `read()`, as if healthy |
| Client | blocked in `write()` | full speed |
| Resident memory | flat | climbing |

**Reading rule:** walk upstream from the slow stage. Full and steady is expected. The place that keeps **growing** is the weak link, and everything before it looks falsely healthy.

#### Boundary conditions

- **A source that cannot pause.** Sensors, or new users arriving independently (open-loop load), do not slow because your socket is full. The backlog moves to their side. If it cannot live there, you must reject or drop on purpose.
- **The page cache is a holding place too.** Without `fsync`, `write()` usually returns once data is copied into kernel memory. The writer looks fast until the kernel starts throttling it, and the data may be lost on power failure.
- **An ACK is not "processed".** Bytes acknowledged by the server's kernel may still be in `Recv-Q` or `q1` when the process crashes. Backpressure controls pace, not delivery. To tell the client a record is safe, send a reply *after* `fsync` succeeds.
- **Waiting can form a circle.** If a client writes everything before reading any replies, and the server blocks writing replies, both can block forever. This is circular wait across two machines.

### Contrasting Cases

| Design under the same slow disk | Memory | Does the source slow? | Verdict |
| --- | --- | --- | --- |
| **A.** Every queue bounded and blocking | capped | yes, by waiting | example of backpressure |
| **B.** Reader rejects with a "busy" reply when `q1` is full | capped, if reply buffering is also capped | only if the client obeys the reply | example only with a cooperating sender |
| **C.** `q2` drops new records when full | capped | no | **not** backpressure: overload is shed, records are lost |
| **D.** Reader appends to an unlimited list | grows | no | **not** backpressure: unbounded weak link |

C and D both leave the sender at full speed, but fail differently. C loses selected records and survives, which may suit disposable metrics and is wrong for a log of client writes. D loses everything held in memory when it is killed.

#### Faded example: a memory budget

The general ceiling adds every place a record can be:

$$
M_{\max} = \sum (\text{queue capacity} + \text{records in hand}) \times \text{max record size} + \text{kernel buffers}
$$

A server has 300 connections, each with its own reader thread holding one 64 KiB message and a 1 MiB kernel receive buffer. Readers push to a shared queue of 500 messages. Four compressor threads hold one message each and push to a queue of 100. A writer holds a batch of 32. Assume compression does not change the size.

*Given step:* the first queue is $500 \times 64\ \text{KiB} = 31.25$ MiB.

> [!question] Your steps
>
> 1. Find the process's ceiling for message memory.
> 2. Find the additional kernel receive memory.
> 3. If the writer drains 500 messages per second, estimate the wait when everything is full.

> [!check]- Answer & Why
>
> 1. Messages: $500 + 4 + 100 + 32 + 300 = 936$. At 64 KiB each that is **58.5 MiB**. The readers' 300 messages in hand are easy to miss.
> 2. $300 \times 1$ MiB = up to about **300 MiB**. It does not appear in the process's resident memory, but it does use the machine's memory.
> 3. The kernel buffers hold about $300 \times 16 = 4{,}800$ messages. Total $\approx 5{,}736$, and $5{,}736 / 500 \approx$ **11.5 s**.
>
> Most of the memory and delay sits outside your queues. The levers are fewer connections or smaller socket buffers. On Linux, `SO_RCVBUF` sets a fixed receive buffer size (the kernel doubles the value you pass), and it should be set before the connection is established.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, write the chain of cause and effect from "`fsync` becomes slow" to "the client thread is off-CPU".

> [!check]- Answer & Why  
> `fsync` slows → writer pops less often → `q2` fills → parser blocks on push → `q1` fills → reader blocks on push → reader stops calling `read()` → receive buffer fills → window reaches zero → client's kernel stops sending → send buffer fills → `write()` blocks.
>
> The key link is "reader stops calling `read()`". Without it, nothing crosses the network.

> [!question] 2. Discrimination  
> During a stall: `q2` is at 2,000/2,000, `q1` is at 3/4,096, server `Recv-Q` is near 0, the client runs at full speed, and memory climbs. Both queues are declared bounded. Where is the break?

> [!check]- Answer & Why  
> Between `q1` and `q2`, inside the **parser**. It keeps draining `q1` while `q2` is full, so it must be storing records somewhere, such as an "overflow" list. A nearly empty `q1` upstream of a full `q2` is the clue. Confirm with allocation-site attribution or a heap snapshot diff.

> [!question] 3. Novel transfer  
> A replicated log has a leader and two followers. The leader commits an entry once a majority has stored it, and keeps a send queue for each follower. One follower's disk becomes very slow. The queues are unlimited. What fails? Would making that follower's queue block the leader's main thread be a good repair? Design a better one.

> [!check]- Answer & Why  
> The leader and the healthy follower form a majority, so commits continue and the service looks fine. The slow follower's queue on the leader grows until the leader is OOM-killed. It is an unbounded weak link hidden behind healthy throughput.
>
> Blocking the main thread caps memory but ties every commit to the slowest follower, throwing away the benefit of needing only a majority.
>
> Better: bound each follower's queue. When it is full, stop queueing for that follower and remember the last position handled. When it catches up, read the missing entries back from the leader's own log and resume. The log on disk holds the backlog, not memory. You still need to watch how far behind the follower is, and disk space.

> [!question] 4. Spiral link: batching and the OOM autopsy  
> One `fsync` takes 10 ms and dominates the writer's time. Records arrive at 25,000 per second. (a) Compare batch limits of 32 and 256. (b) In an earlier OOM autopsy, what would tell you whether the TCP window had ever constrained the client?

> [!check]- Answer & Why  
> (a) A limit of 32 gives at most 3,200 records per second, so the pipeline stalls. A limit of 256 gives at most 25,600, so it can keep up, but with only about 2% headroom: any burst or slow `fsync` will fill queues. Batching raises $\mu$. Backpressure limits the damage when $\mu$ is still too small. You need both.
>
> (b) Look for a high server `Recv-Q`, a high client `Send-Q`, and the client blocked in `write()`. If memory grew while `Recv-Q` stayed near zero, the program was reading eagerly and the window was not holding the client back.

### Retention Anchors

**Primitives**

- **Pressure propagation:** a stage that cannot hand off stops taking input, moving the slowdown upstream.
- **TCP flow-control window:** the receiver's advertised free buffer space. It limits the sender.
- **Unbounded weak link:** any holding place that can keep accepting until memory runs out.

**Causal edges**

- Slow drain → full queue → blocked producer → no `read()` → window closes → `write()` blocks.
- More capacity → later stall and longer wait, with no gain in drain rate.
- One unlimited hop → upstream looks healthy → growth → OOM kill.

**Refuted**

- "One bounded queue bounds the pipeline." It moves growth to the next unlimited place.
- "TCP flow control protects my server." Not if the program reads everything into memory.
- "Acknowledged means processed." It means the receiving kernel has the bytes.

**One-line test for any design:** *point to each place a record can wait, then state its limit and what happens when it is full.*
