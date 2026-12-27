## Off-CPU Time: The Stall a CPU Profile Cannot See

### Advance Organizer

You can already capture an on-CPU flamegraph with `perf`. It answers one question: **when a thread was running, what code was it running?**

A slow request raises a different question: **where did the elapsed time go?** Elapsed time, measured as if by a clock on the wall, is called **wall-clock time**. A thread can spend most of it not running at all.

| Already known | This unit adds | Next |
| --- | --- | --- |
| Running, Runnable and Blocked threads; on-CPU flamegraphs | **Off-CPU profiling** (recording where threads stop running, and for how long) and rebuilding request time from both views | Working out how much an optimization could buy before you do it |

**Refresher:** a *Running* thread is on a core. A *Runnable* thread is ready but waiting for a core. A *Blocked* thread is asleep until something happens, such as a lock being released or a disk finishing.

### Entry Prediction

An order service has 8 worker threads on 8 cores. Its load test keeps exactly 8 requests in flight.

```c
pthread_mutex_t big = PTHREAD_MUTEX_INITIALIZER;

void handle_order(struct conn *c, int log_fd) {   /* request bytes already read */
    struct order o = parse_request(c);    /* 0.20 ms of computing          */
    pthread_mutex_lock(&big);
    update_inventory(&o);                 /* 0.05 ms of computing          */
    append_log(log_fd, &o);               /* write(): negligible here      */
    fdatasync(log_fd);                    /* 2 ms waiting for the disk     */
    pthread_mutex_unlock(&big);
    send_response(c, &o);                 /* 0.75 ms, mostly serialization */
}
```

`fdatasync` does not return until the file's data has been pushed to the storage device. The code between lock and unlock is the **critical section**: only one thread can be inside it at a time.

The on-CPU flamegraph shows `send_response` at **75%** of samples. Mean request time is **16.4 ms**.

> [!question] Entry Prediction  
> You make `send_response` three times faster (0.75 ms becomes 0.25 ms). What happens to mean request time?
>
> - **A.** It falls to about 8 ms, because you fixed most of the profile.
> - **B.** It falls by about 0.5 ms, to 15.9 ms.
> - **C.** It barely moves.
>
> Commit to a letter and one sentence of reasoning.

> [!check]- Answer & Why  
> **C.** The lock is held for 2.05 ms per request, so the service can finish at most one request per 2.05 ms, about 488 per second. Serialization happens outside the lock and does not change that limit. The time you save is spent waiting longer for the lock.
>
> **A** reads "75% of CPU samples" as "75% of request time". **B** assumes the saved computing time comes straight off the total, which would be true for a lone request with no queue at the lock.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the camera that only photographs people at work

Picture an office with a time-lapse camera. It takes a picture only of staff who are actively working. One room has a single key. The person inside is often sitting idle, waiting for a slow courier, while a long line waits outside. None of the idle people appear in any frame. The album shows busy, productive staff.

<!-- tapestry-visual:start id=ch01.it06.v1 -->
![A camera photographs busy desks while a long line waits outside one office, out of view, and the person inside the office sits idle waiting for a courier.](Attachments/ch01_it06_v1.jpg)
*The album looks productive because nobody who is waiting is ever in it.*
<!-- tapestry-visual:end id=ch01.it06.v1 -->

| In the picture | In the service |
| --- | --- |
| Camera | `perf` sampling running threads |
| Staff at busy desks | Threads computing on a core |
| The office and its one key | The critical section and `big` |
| Waiting line | Threads blocked in `pthread_mutex_lock` |
| Keyholder waiting for the courier | Lock holder blocked in `fdatasync` |

**Where the analogy breaks:** an off-CPU profiler is not a second camera taking periodic pictures. It works like a logbook that records every time someone stops working and exactly when they resume. Also, some waiting threads *do* stay busy (see Case B below), and those the camera sees.

#### Representational: one request on one thread

Assume the lock serves waiters strictly in turn. Real pthread mutexes do not guarantee this, but it keeps the arithmetic clear.

| Segment, in order | Thread state | CPU profile sees it? | ms |
| --- | --- | --- | --- |
| Parse | Running | yes | 0.20 |
| Wait for `big` | Blocked | **no** | 13.40 |
| Update inventory | Running | yes | 0.05 |
| `fdatasync` | Blocked | **no** | 2.00 |
| Respond | Running | yes | 0.75 |
| **Total** |  |  | **16.40** |

The thread computes for 1.0 ms out of 16.4 ms. The "75% serialization" is 75% of that 1.0 ms.

The 13.4 ms wait comes from the line. With 8 threads taking turns at 2.05 ms each, a full round takes 16.4 ms. A thread spends 2.05 ms of it holding the lock and 0.95 ms on work outside the lock. The rest, 13.4 ms, is waiting.

#### Worked Example: rebuild the 16.4 ms from two profiles

In real life you do not get the table above. You reconstruct it.

**Step 1. Capture both views under the same steady load.**

```bash
gcc -O2 -g -fno-omit-frame-pointer -pthread server.c -o server
PID=$(pgrep -nx server)

# View 1: where CPU time goes
sudo perf record -F 99 -g -p "$PID" -- sleep 30

# View 2: where threads sit while off the CPU
sudo offcputime-bpfcc -df -p "$PID" 30 > off.folded
./flamegraph.pl --color=io --countname=us off.folded > off.svg
```

*Why the same load:* you are going to add the two results, so they must describe the same behavior.

`offcputime-bpfcc` comes from Ubuntu's `bpfcc-tools` package. It uses **eBPF**, which runs small safety-checked programs inside the kernel. `-f` prints folded stacks, and `-d` marks where your program's frames end and the kernel's begin.

**Step 2. Turn CPU samples into seconds.** The capture holds about 1,449 samples at 99 per second:

$$
1449 / 99 \approx 14.6 \text{ CPU-seconds}
$$

*Why:* each sample stands for about 1/99 s of running. That is only 6% of the 240 core-seconds available (8 cores × 30 s).

**Step 3. Read the off-CPU stacks.** Here they are, shortened. Exact kernel and C library frame names vary by version.

```text
server;worker;handle_order;pthread_mutex_lock;-;futex_wait;schedule  196100000
server;worker;handle_order;fdatasync;-;ext4_sync_file;io_schedule     29300000
```

The number is **total microseconds blocked** with that stack, not a count of samples. A **futex** is the kernel facility that puts a thread to sleep when a pthread mutex is taken.

So the lock accounts for 196.1 s and the disk for 29.3 s. These are **thread-seconds** (one thread for one second), summed over 8 threads. That is why they can exceed the 30 s capture.

**Step 4. Divide by completed requests.** The service completed 14,634 requests.

| Part | Total | Per request |
| --- | --- | --- |
| On-CPU | 14.6 s | 1.0 ms |
| Lock wait | 196.1 s | 13.4 ms |
| Disk wait | 29.3 s | 2.0 ms |
| **Sum** | **240.0 s** | **16.4 ms** |

*Why:* this turns profile totals into the unit your users feel.

**Step 5. Reconcile.** The sum matches both the measured 16.4 ms and the 240 thread-seconds available (8 threads × 30 s). *Why:* a large gap would mean time you have not yet explained.

**Step 6. State a hypothesis and test it.** Hypothesis: `fdatasync` inside the critical section causes the line. Experiment: move it after the unlock (still before the response), rerun, and compare both profiles. You predict a much smaller lock bar.

This is an experiment, not a finished fix. Other threads could now see an inventory change before it is safely on disk. Whether throughput rises also depends on how your device handles overlapping flushes, so measure it.

#### Faded Example: your turn

A different service has 4 threads. A 20 s capture under load completes 4,000 requests, with a mean request time of 20 ms. `perf` at 99 Hz records 1,188 samples.

```text
svc;worker;handle;pthread_mutex_lock;-;futex_wait;schedule     8000000
svc;worker;handle;query_backend;read;-;tcp_recvmsg;schedule   60000000
```

> [!question] Complete the decomposition
>
> 1. CPU-seconds = 1188 / ___ = ___
> 2. Per request: on-CPU ___ ms, lock ___ ms, network ___ ms
> 3. Does the sum reconcile?
> 4. Which layer do you investigate first?

> [!check]- Answer & Why
>
> 1. 1188 / 99 = **12 CPU-seconds**.
> 2. On-CPU 12 s / 4000 = **3 ms**. Lock 8 s / 4000 = **2 ms**. Network 60 s / 4000 = **15 ms**.
> 3. 3 + 2 + 15 = **20 ms**, matching the measurement. In thread-seconds, 12 + 8 + 60 = 80 = 4 threads × 20 s.
> 4. **The network wait on the backend.** It is 75% of request time. Splitting the lock could recover only a small part for a single request. Next, check whether the backend is slow or the path to it is.
>
> The method matches the worked example, but the diagnosis differs. A visible mutex does not make the mutex your problem.

#### Abstract: the invariant

For any thread over any interval:

$$
T_{\text{wall}} = T_{\text{on-CPU}} + T_{\text{off-CPU}}
$$

When **one thread carries a request from start to finish**:

$$
T_{\text{request}} = t_{\text{CPU}} + t_{\text{lock}} + t_{\text{I/O}} + t_{\text{runnable}} + t_{\text{other waits}}
$$

This accounting is **wall-clock decomposition**: split elapsed time into named parts, then check the parts against an independently measured total.

```mermaid
flowchart TD
    W["Wall-clock time of a request"] --> H["A thread is carrying it"]
    W --> N["No thread is carrying it"]
    H --> ON["On-CPU: Running"]
    H --> OFF["Off-CPU"]
    OFF --> L["Blocked on a lock"]
    OFF --> I["Blocked on disk or network"]
    OFF --> R["Runnable, waiting for a core"]
    ON --> P["Seen by perf CPU samples"]
    L --> O["Seen by off-CPU profiler"]
    I --> O
    R --> O
    N --> X["Seen by neither profile"]
```

### First-Principles Mechanism & Misconceptions

#### Why the two tools see different things

A CPU sample interrupts a core and records the stack of **whatever is running there**. A blocked thread is on no core, so no sample can land on it. It does not appear as a small bar. It does not appear at all.

An off-CPU profiler instead hooks the **scheduler**, the part of the kernel that decides which thread runs on each core:

1. When a thread leaves a core, record the time.
2. When it gets a core again, subtract to get the duration.
3. Add that duration to the total for its stack.

The stack at resume is the stack where it stopped, because a thread that is not running cannot call or return from anything. These are **blocking stacks weighted by wait time**: bar width is the share of waiting time.

#### Misconception: "The CPU flamegraph looks healthy, so the code is not the problem"

**Predict.** No frame in your CPU profile looks unreasonable, and the CPU is 6% busy. It is tempting to blame the network, the disk or the hardware.

**Refute.** In the order service, the code holds a lock across a 2 ms disk wait. That is a code decision, and it limits an 8-core machine to about 488 requests per second. The CPU profile cannot show it.

**Repair.** A CPU flamegraph tells you only how CPU time is divided. Before clearing the code, ask what fraction of wall-clock time that CPU time represents. Here it is 1.0 of 16.4 ms.

#### Misconception: "Add more threads"

> [!question] Predict first  
> You run 16 worker threads with 16 requests in flight. What happens to throughput and mean request time?

> [!check]- Answer & Why  
> Throughput stays near **488/s**, and mean time doubles to about **32.8 ms**. Still only one thread can be inside the critical section. The extra threads lengthen the line: lock wait grows from 13.4 to 29.8 ms. In practice, extra switching and contention can make it somewhat worse.

#### Boundary conditions: read off-CPU graphs carefully

| Trap | Why it happens | What to do |
| --- | --- | --- |
| **The widest bar is the victim** | It shows who waited, not who held the lock | Find every place that holds that lock. Here the narrow 13% disk bar causes the wide 87% lock bar |
| **Idle time looks alarming** | A thread waiting in `accept()` for new work is also off-CPU | Keep stacks from inside request handling |
| **Not every off-CPU interval is Blocked** | A Runnable thread waiting for a core is off-CPU too | Check whether the cores are all busy |
| **Unfinished waits can be missing** | A duration is recorded when the thread resumes | A permanently stuck thread may not show; inspect it with a debugger |
| **Tracing has a cost** | Services can switch threads very often | Compare throughput with the tracer on and off |

If `perf` or the off-CPU tool shows broken or very short stacks, check that your program and libraries were built with frame pointers.

### Contrasting Cases

#### Three kinds of "waiting"

|  | A: sleeping mutex | B: spinning lock | C: too many compute threads |
| --- | --- | --- | --- |
| Setup | Our order service | Waiters repeat a compare-and-swap until it succeeds | 64 compute-heavy threads on 8 cores |
| Waiter is | Blocked | **Running** | Runnable |
| CPU profile | Wait is invisible | Wide CAS retry loop | Only the computing |
| Off-CPU profile | Wide lock stack | Little from the lock itself | Wide stacks wherever threads were interrupted |
| CPU use | Can be very low | High | High |

Case B limits the rule "lock waits vanish from CPU profiles". It applies to waits where the thread **sleeps**. A spinning thread is still running.

#### Time weighting versus event counting

| Stack | Times blocked | Average wait | Total wait | Share by count | Share by time |
| --- | --- | --- | --- | --- | --- |
| Statistics lock | 100,000 | 10 µs | 1 s | 99.5% | 20% |
| Log flush | 500 | 8 ms | 4 s | 0.5% | **80%** |

A graph weighted by count would send you after the statistics lock. Waiting time points to the flush.

#### Non-example: a large bar that is not a stall

At low load, 7 of 8 threads sit in `accept()` or `read()` waiting for work. The off-CPU graph is dominated by those stacks. No request is waiting on them, so they belong in no request's decomposition.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why does a thread sleeping on a mutex add nothing to a CPU flamegraph, while an off-CPU profiler can report both its stack and its wait?

> [!check]- Answer & Why  
> CPU sampling records only what is on a core, and a sleeping thread is not on one. The off-CPU profiler watches the scheduler instead. It times the gap between the thread leaving a core and returning, and charges that gap to the thread's unchanged stack.

> [!question] 2. Discrimination  
> Service P has low CPU use and a wide off-CPU stack under `pthread_mutex_lock`. Service Q has all cores busy and a wide on-CPU frame in a CAS retry loop. Are both losing time to contention? Would one tool have found both?

> [!check]- Answer & Why  
> Both are contending. P's waiters sleep, so the off-CPU profile finds them. Q's waiters burn CPU, so the CPU profile finds them. Neither tool alone reliably covers both, because what matters is what a waiter *does* while waiting.

> [!question] 3. Novel transfer  
> One thread reads requests and appends them to an in-memory list. Workers take them from the list. Clients measure 50 ms per request. Each worker's on-CPU plus off-CPU time while handling a request totals 5 ms. The network is fast. Where could the other 45 ms be, and how would you measure it?

> [!check]- Answer & Why  
> The likely place is **the list**. A request parked there is just data in memory, so no thread's stack represents its wait. Idle or busy worker stacks do not tell you how old the request is.
>
> Record a timestamp when the request is appended and another when a worker takes it. If that gap is not about 45 ms, look earlier: unread bytes in the socket's receive buffer also wait without a thread. Off-CPU profiling accounts for **thread** time, which equals request time only while a thread carries the request.

> [!question] 4. Spiral link: thread states, symptom and cause  
> (a) Which of Running, Runnable and Blocked does each profile capture?  
> (b) In the order service, name the symptom, the widest off-CPU evidence and the suspected root cause.

> [!check]- Answer & Why  
> (a) The CPU profile captures **Running**. The off-CPU profile captures time spent **Blocked** and **Runnable**.
>
> (b) Symptom: 16.4 ms requests and throughput stuck near 488/s. Widest evidence: lock waiting, 87% of off-CPU time. Suspected root cause: `fdatasync` inside the critical section. It stays a hypothesis until a before-and-after experiment confirms it.

### Retention Anchors

**Primitives**

- **CPU profile:** where running time went.
- **Off-CPU profile:** where threads were when not running, weighted by how long.
- **Wall-clock decomposition:** CPU + lock + I/O + runnable + other waits, checked against a measured total.

**Causal edges**

- Sleeping thread → on no core → no CPU sample.
- Slow operation inside a critical section → long hold → line of waiters → latency up, throughput capped.
- More threads at a saturated lock → longer line, not more completions.
- Request waiting with no thread → absent from both profiles → timestamp it.

**Refuted**

- ~~A healthy CPU flamegraph clears the code.~~
- ~~75% of CPU samples means 75% of request time.~~
- ~~The widest off-CPU bar is automatically the root cause.~~
