## Hunt Hidden Blocking Calls in the Loop

### Advance Organizer

**Goal.** Given a service built on an event loop, whose typical requests are fast but whose slowest ones are very slow, you will measure how long the loop stalls, find the handler and the call responsible, and prove it with evidence.

**What you already have**

- **Off-CPU time** is time a thread spends not running, for example asleep waiting for a disk, so a CPU profile cannot see it.
- **Syscall tracing** records each request your program makes to the kernel, and how long each one takes.
- **Async/await** compiles a function into a state machine that can pause only at its suspension points.

**When to use this procedure.** Use it when one thread runs an event loop, the median latency (p50) is low, the 99th percentile (p99) is high, and the CPU is not saturated.

**Where this unit stops.** It ends at a proven diagnosis. Repairs come next.

> [!question] Entry Prediction  
> A single-threaded server handles 2,000 requests per second. Most are price quotes taking 0.1 ms. Only 0.1% are orders, and each order handler makes a disk flush that takes 40 ms. The handler is declared `async`.
>
> A **disk flush** is a call that asks the kernel to push a file's buffered data to the storage device, and waits until that is done.
>
> Roughly what share of all requests gets delayed: about 0.1%, or much more?

> [!check]- Answer & Why  
> **About 8%**, which is 80 times more than the share of orders.
>
> There are 2 orders per second, and each holds the only loop thread for 40 ms. That is 80 ms of every second in which nothing else runs. A quote arriving in that window must wait, even though it never touches the disk. Declaring the handler `async` changes nothing, because the flush contains no point where the function pauses and hands control back.

### Conceptual Why + Worked Example

#### Why one call can stall everyone

An event loop runs **handlers** (the functions that respond to events) one at a time, each to completion. It can look for new work only after the current handler returns or suspends.

A **hidden blocking call** is work inside a handler that keeps the loop thread asleep or busy for a long time, while looking harmless where it is written. `log_order(o)` looks like bookkeeping. Inside, it may wait 40 ms for a disk.

Three common kinds:

| Kind | Innocent-looking code | What the thread is doing |
| --- | --- | --- |
| Disk flush or file read | `log_order(o)`, `load_template()` | Asleep, waiting for the storage device |
| Name lookup | `connect_to("risk.internal")` | Asleep, waiting for an answer over the network |
| Compute burst | `build_export(rows)` | Running on the CPU without returning |

A **name lookup** turns a hostname into a numeric network address. In C this is `getaddrinfo`. It may send a question to a DNS (Domain Name System) server, the network's address directory, and wait for the reply.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 270" role="img" aria-label="Timeline in which a 40 millisecond flush on the loop thread makes a heartbeat and four later requests wait until it ends">  
<title>One 40 ms flush delays every later arrival (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="270" fill="`#ffffff`" />  
<text x="10" y="20" font-size="14" font-weight="bold" fill="`#111111`">One 40 ms flush delays every later arrival (svg_diagram)</text>  
<text x="10" y="63" font-size="12" fill="`#111111`">Loop thread</text>  
<rect x="100" y="45" width="80" height="28" fill="`#cfe2ff`" stroke="`#1c4e80`" />  
<text x="140" y="63" font-size="11" text-anchor="middle" fill="`#111111`">quotes</text>  
<rect x="180" y="45" width="320" height="28" fill="`#ffd8a8`" stroke="`#8a3b00`" />  
<text x="340" y="63" font-size="12" text-anchor="middle" fill="`#111111`">order handler: disk flush, 40 ms</text>  
<rect x="500" y="45" width="64" height="28" fill="`#cfe2ff`" stroke="`#1c4e80`" />  
<text x="532" y="63" font-size="11" text-anchor="middle" fill="`#111111`">backlog</text>  
<text x="10" y="102" font-size="12" fill="`#111111`">Heartbeat</text>  
<circle cx="244" cy="98" r="5" fill="`#ffffff`" stroke="`#b00020`" stroke-width="2" />  
<line x1="249" y1="98" x2="500" y2="98" stroke="`#b00020`" stroke-width="2" stroke-dasharray="6 4" />  
<circle cx="500" cy="98" r="5" fill="`#b00020`" />  
<text x="508" y="102" font-size="12" fill="`#b00020`">ran 32 ms late</text>  
<text x="10" y="132" font-size="12" fill="`#111111`">Request A</text>  
<line x1="220" y1="128" x2="500" y2="128" stroke="`#444444`" stroke-width="4" />  
<text x="508" y="132" font-size="12" fill="`#111111`">waited 35 ms</text>  
<text x="10" y="156" font-size="12" fill="`#111111`">Request B</text>  
<line x1="300" y1="152" x2="500" y2="152" stroke="`#444444`" stroke-width="4" />  
<text x="508" y="156" font-size="12" fill="`#111111`">waited 25 ms</text>  
<text x="10" y="180" font-size="12" fill="`#111111`">Request C</text>  
<line x1="380" y1="176" x2="500" y2="176" stroke="`#444444`" stroke-width="4" />  
<text x="508" y="180" font-size="12" fill="`#111111`">waited 15 ms</text>  
<text x="10" y="204" font-size="12" fill="`#111111`">Request D</text>  
<line x1="460" y1="200" x2="500" y2="200" stroke="`#444444`" stroke-width="4" />  
<text x="508" y="204" font-size="12" fill="`#111111`">waited 5 ms</text>  
<line x1="100" y1="225" x2="580" y2="225" stroke="`#111111`" />  
<path d="M100 221v8M180 221v8M260 221v8M340 221v8M420 221v8M500 221v8M580 221v8" stroke="`#111111`" />  
<g font-size="11" text-anchor="middle" fill="`#111111`">  
<text x="100" y="243">0</text><text x="180" y="243">10</text><text x="260" y="243">20</text><text x="340" y="243">30</text><text x="420" y="243">40</text><text x="500" y="243">50</text><text x="580" y="243">60</text>  
</g>  
<text x="340" y="261" font-size="11" text-anchor="middle" fill="`#111111`">time (ms)</text>  
</svg>

#### Two names for what the picture shows

**Event-loop lag** is how late the loop runs something that was already due. A **heartbeat** is a timer you schedule purely to measure this: ask for a tick every 10 ms, and record how late each tick runs.

**Tail amplification** is one rare slow operation slowing many unrelated requests, so the slowest few percent (the **tail**) suffer far more often than the operation itself occurs. If stalls last $B$ seconds and requests arrive at $\lambda$ per second, about $\lambda \times B$ requests arrive during each stall. Here that is $2000 \times 0.040 = 80$.

#### Two shortcuts that do not work

**"I marked it `async`, so it no longer blocks."** In Python:

```python
async def handle_bad():
    time.sleep(0.040)           # loop thread sleeps; nothing else runs

async def handle_good():
    await asyncio.sleep(0.040)  # function suspends; loop runs other work
```

The keyword permits suspension. It does not convert the calls inside. Only an operation that actually suspends gives the thread back.

**"I use `epoll`, so file reads cannot block."** A **regular file** is an ordinary file on disk, as opposed to a socket or a pipe. Linux `epoll` refuses to watch one:

```c
int fd = open("prices.dat", O_RDONLY | O_NONBLOCK);
struct epoll_event e = { .events = EPOLLIN, .data.fd = fd };
epoll_ctl(ep, EPOLL_CTL_ADD, fd, &e);   /* fails: -1, errno = EPERM */
read(fd, buf, sizeof buf);              /* can still sleep */
```

`O_NONBLOCK` has no effect on regular files. If the data is already in the page cache, `read` returns quickly. On a miss, the thread sleeps until the device delivers it.

#### Worked example: the quote service

**Symptom.** An open-loop load test at 2,000 requests per second reports p50 = 0.3 ms and p99 = 37 ms. CPU use is about 20% of one core. The CPU profile shows nothing unusual.

**Step 1: add instruments to the loop.** This excerpt assumes `handle`, `record_lag` and `record_slow` exist. The two `record` functions only store numbers in fixed-size memory arrays.

```c
static uint64_t clock_us(clockid_t id) {
    struct timespec ts;
    clock_gettime(id, &ts);
    return (uint64_t)ts.tv_sec * 1000000u + ts.tv_nsec / 1000;
}

#define PERIOD_US 10000u   /* heartbeat every 10 ms */
#define SLOW_US    5000u   /* report handlers over 5 ms */

void run_loop(int ep) {
    struct epoll_event ev[128];
    uint64_t due = clock_us(CLOCK_MONOTONIC) + PERIOD_US;
    for (;;) {
        uint64_t now = clock_us(CLOCK_MONOTONIC);
        int wait_ms = now >= due ? 0 : (int)((due - now + 999) / 1000);
        int n = epoll_wait(ep, ev, 128, wait_ms);

        now = clock_us(CLOCK_MONOTONIC);
        if (now >= due) {                          /* heartbeat */
            record_lag(now - due);
            due = now + PERIOD_US;
        }
        for (int i = 0; i < n; i++) {
            uint64_t w0 = clock_us(CLOCK_MONOTONIC);
            uint64_t c0 = clock_us(CLOCK_THREAD_CPUTIME_ID);
            handle(&ev[i]);
            uint64_t wall = clock_us(CLOCK_MONOTONIC) - w0;
            uint64_t cpu  = clock_us(CLOCK_THREAD_CPUTIME_ID) - c0;
            if (wall > SLOW_US) record_slow(&ev[i], wall, cpu);
        }
    }
}
```

*Why two clocks?* `CLOCK_MONOTONIC` measures elapsed time and never jumps backward. `CLOCK_THREAD_CPUTIME_ID` advances only while this thread is using the CPU. The gap between them is time the thread was off the CPU.

**Step 2: read the lag.** Most ticks are under 1 ms late. About twice per second, one is 30 to 40 ms late.

*Why this matters:* it shows that the loop itself stalls. The delay is not only in the network or the load generator.

**Step 3: find the handler.** Every slow record is `handle_order`, with `wall` = 40.2 ms and `cpu` = 0.1 ms.

*Why this matters:* about 40.1 ms is off-CPU. That explains the quiet CPU profile and tells you to look for a wait.

**Step 4: find the wait.** Attach a syscall tracer with timestamps and per-call durations (`strace -f -tt -T -p <pid>`). In this simplified output, `DISK_FLUSH` is a placeholder for the real flush system call, which a later chapter covers.

```text
12:00:01.100200 read(12, "POST /order"..., 4096)     = 96  <0.000008>
12:00:01.100230 write(7, "order 8812"..., 64)        = 64  <0.000011>
12:00:01.100260 DISK_FLUSH(7)                        = 0   <0.040112>
12:00:01.140390 write(12, "HTTP/1.1 200"..., 40)     = 40  <0.000014>
12:00:01.140420 epoll_wait(4, [...], 128, 0)         = 80  <0.000006>
```

*Why each line matters:*

- The file `write` took 11 µs, because it only copied into the page cache.
- The flush took 40 ms, because it waited for the device.
- `epoll_wait` then returned 80 ready events at once. That is the backlog, matching $\lambda \times B = 80$.

**Step 5: check that the size fits.** Finding a slow call is not enough. It must be slow and frequent enough to explain the p99.

Let $r$ be stalls per second. A request waits more than $x$ if it arrives in the first $B - x$ seconds of a stall. With steady arrivals and stalls that do not overlap:

$$
\text{share delayed more than } x \approx r \times (B - x)
$$

Setting the share to 0.01 gives $2 \times (0.040 - x) = 0.01$, so $x = 0.035$ s. The p99 should be **at least about 35 ms**, since this ignores the extra time spent clearing the backlog. The observed 37 ms fits.

**Step 6: run a confirming experiment.** In a test environment only, skip the flush and rerun the same open-loop load. Lag spikes should vanish and p99 should fall below 1 ms. This is a diagnostic test, not a repair, because the flush may be there for a reason.

**Diagnosis note**

| Item | Finding |
| --- | --- |
| Symptom | p99 = 37 ms, p50 = 0.3 ms |
| Cause under test | Disk flush inside `handle_order` |
| Evidence | Lag spikes, wall/CPU gap, 40 ms syscall, backlog of 80 |
| Rival ruled out | Compute burst: the handler used only 0.1 ms of CPU |
| Confirmation | Compare lag and p99 with the flush skipped |

#### The procedure at a glance

```mermaid
flowchart TD
    A["Heartbeat shows loop-lag spikes"] --> B["Time each handler: wall and thread CPU"]
    B --> C{"One handler slow?"}
    C -->|No| D["Check for many short handlers saturating the loop"]
    C -->|Yes| E{"CPU time close to wall time?"}
    E -->|Yes| F["Compute burst: sample the stack during it"]
    E -->|No| G["Trace syscalls with durations"]
    F --> H["Check size against p99, then confirm by experiment"]
    G --> H
```

### Faded Example

A report service receives 1,000 requests per second. Three of them each second are exports. The rest take 0.1 ms.

| Evidence | Value |
| --- | --- |
| p50 / p99 | 0.3 ms / 48 ms |
| Total CPU use | About 25% of one core |
| Late heartbeats | About 3 per second, 40 to 50 ms late |
| `handle_export` | wall = 50.2 ms, cpu = 49.8 ms |
| Syscall trace during an export | `read`, then 50 ms with no syscalls, then `write` |

> [!question] Fill in the missing steps
>
> 1. Is the stall on-CPU or off-CPU? Which number decides it?
> 2. The syscall trace shows nothing slow. What tool finds the responsible function?
> 3. What share of requests arrives during a stall? What p99 floor does that predict?
> 4. Name one confirming experiment.

> [!check]- Answer & Why
>
> 1. **On-CPU.** CPU time (49.8 ms) is almost equal to wall time (50.2 ms), so the thread was computing.
> 2. **Stack sampling of the loop thread**, ideally keeping only samples taken during slow handlers. A syscall tracer sees only kernel requests, and pure computation makes none. Sampling might show a function such as `compress_block` under `handle_export`.
> 3. $3 \times 0.050 = 0.15$, so **15%** of requests. For the floor, $3 \times (0.050 - x) = 0.01$, so $x \approx$ **46.7 ms**. This fits the observed 48 ms.
> 4. Rerun the same load with export requests removed, or with compression skipped in a test build. Lag spikes and the high p99 should disappear.
>
> **Why this case fools people:** 25% CPU use sounds like plenty of spare capacity. It is an average. During each 50 ms burst, the one loop thread is fully occupied.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Stall shorter than the heartbeat period | The heartbeat may miss it entirely, or understate it | Rely on per-handler timing, or shorten the period |
| Lag is high but no handler is slow | Many short handlers are queued: this is saturation | Compare arrival rate with service rate |
| Your instrument writes reports to a file or console | The measurement becomes a blocking call | Store in memory; export outside the loop |
| Closed-loop load test | The sender waits during stalls, hiding the tail (coordinated omission) | Use open-loop load |
| Syscall tracer on a busy service | Tracing slows the service and distorts timings | Trace briefly, on a test copy |
| Wall time far above CPU time, but no slow syscall | The thread may be waiting for a CPU core, or for memory pages to be loaded | Check thread states and off-CPU stacks |
| Stalls are rare: $r \times B < 0.01$ | They do not reach p99 | Inspect p99.9 and the maximum |
| Stalls overlap or fill most of each second | The backlog cannot drain, so the formula fails | Treat it as overload |

A long stall of length $B$ measured by a heartbeat of period $P$ shows a lag between about $B - P$ and $B$. The result depends on where in the heartbeat cycle the stall begins.

Linux does offer separate asynchronous file interfaces, such as `io_uring`. They do not work by making `epoll` report readiness for regular files, and they are outside this unit.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the slow checkout  
> A single-loop service receives 1,500 requests per second with 0.1 ms of CPU work each. Checkout handlers call `connect_to("fraud.internal")`. About once every 5 seconds, one such call takes 200 ms.
>
> The slow handler record shows wall = 200.6 ms and cpu = 0.3 ms. The trace shows:
>
> 
>
```text
sendto(9, ..., {sin_port=htons(53), ...})   = 31  <0.000020>
poll([{fd=9, events=POLLIN}], 1, 5000)      = 1   <0.199800>
recvfrom(9, ...)                            = 47  <0.000009>
```
>
> Port 53 is the standard port for DNS.
>
> 1. Name the hidden blocking call and justify it from the evidence.
> 2. Your sockets are non-blocking and you use `epoll`. Why did that not help?
> 3. Estimate the p99 floor and the amplification.
> 4. Propose a confirming experiment.

> [!check]- Answer & Why
>
> 1. A **name lookup** inside `connect_to`. The thread was almost entirely off-CPU, and the wait was for a reply to a message sent to port 53.
> 2. The lookup library created **its own socket** and waited on it with its own `poll`. Your loop's `epoll_wait` never ran during that wait. A `poll` appearing in a trace does not mean your event loop is in control.
> 3. $r = 0.2$ and $B = 0.2$, so 4% of requests arrive during a stall. From $0.2 \times (0.2 - x) = 0.01$, $x = 0.15$: a floor of **150 ms**. Amplification is $\lambda \times B = 1500 \times 0.2 = 300$.
> 4. In a test run, use a numeric address so no lookup occurs, under the same open-loop load. The 200 ms lag spikes should vanish. If connecting still stalls, the lookup was not the only blocking step.

> [!question] Transfer: the quiet log line  
> A loop writes a 180-byte log line to standard output for each of 1,500 requests per second. Standard output is a **pipe**, a fixed-size in-kernel buffer, read by a separate log collector. Assume the pipe holds 65,536 bytes, is in blocking mode, and starts empty.
>
> The collector pauses for 1.5 s. What happens to the service, for about how long, and what would your instruments show?

> [!check]- Answer & Why  
> Logging produces $1500 \times 180 = 270{,}000$ bytes per second, so the pipe fills in about $65536 / 270000 \approx 0.24$ s. The next `write` that does not fit puts the loop thread to sleep until the collector reads again. The loop stalls for about $1.5 - 0.24 =$ **1.26 s**.
>
> Instruments would show one very late heartbeat of about 1.26 s, a slow handler with wall far above CPU, and a `write(1, ...)` lasting over a second.
>
> **Why it transfers:** no disk flush, name lookup or heavy computation is involved. The pipe applies backpressure by blocking its producer, and here the producer is the only thread serving every request. The line "logging is cheap" was true only while the reader kept up.

### Retention Anchors

**Decision triggers**

- Low p50, high p99 and spare CPU on an event loop: measure loop lag.
- Wall time close to CPU time: find the compute burst with stack samples.
- Wall time far above CPU time: find the wait with syscall or off-CPU evidence.

**Invariants**

- While one handler holds the loop thread, no other handler on that loop runs.
- About $\lambda \times B$ requests arrive during a stall of length $B$.
- A diagnosis is finished only when the cause explains the size of the tail **and** removing it changes the result.

**Error traps**

- `async` does not make an ordinary blocking call suspend.
- `epoll` does not make regular-file reads or writes non-blocking.
- A small average CPU figure can hide a long burst.
- A request that is slow is often a victim, not the cause.
