## Syscall Tracing: What the Service Asks the Kernel

### Advance Organizer

**Goal.** Given a slow backend service, record what it asks the operating system to do, summarize that record by **count** and **time** per request type, and predict whether the problem is *too many calls* or *calls that are individually slow*.

**Refreshers.**

- `read`, `write` and socket functions act on file descriptors, and each one asks the operating system to do something.
- Triage by layer (utilization, saturation, errors) tells you *where to suspect* a problem. This unit gives you a tool to inspect one boundary closely.

**When to use this.** Use it when a CPU profile shows much time inside the kernel, or when requests are slow but the CPU is mostly idle.

Here is a slice of what one slow service was doing while serving a single request:

```text
read(4, "GET user=81...", 64)        = 64          <0.000005>
access("flags/0", F_OK)              = -1 ENOENT   <0.000004>
access("flags/1", F_OK)              = 0           <0.000004>
access("flags/2", F_OK)              = -1 ENOENT   <0.000004>
  ... 29 more access() lines ...
write(4, "OK 00000a02\n", 12)        = 12          <0.000010>
```

Each line shows a call, its arguments, its result, and in `<...>` the seconds it took. `access` asks whether a file exists, and `ENOENT` means it does not.

> [!question] Entry Prediction  
> A teammate says: "Those 32 `access` checks are just 32 function calls, so they cost a few dozen nanoseconds. And if you doubt it, attach `strace` to production for an hour. It only watches."
>
> Predict what is wrong with each claim. Roughly how many times more expensive than a function call is a call into the kernel? What happens to the service while it is watched?

> [!check]- Answer & Why  
> **Claim 1 is wrong.** Even a trivial kernel call typically costs tens to hundreds of times more than a plain function call, because the processor must cross a protection boundary. `access` also has to look up a file path, so it often costs around a microsecond or more.
>
> **Claim 2 is wrong.** `strace` pauses the calling thread on entry to and exit from every traced call. A service that makes many calls can run many times slower while traced, which can cause timeouts in production.

---

### Conceptual Why + Worked Example

#### Why a syscall is not a function call

The **kernel** is the core of the operating system. It alone may touch devices, files and network hardware. Your code runs in **user mode**, a restricted processor mode. To get anything from the kernel, it makes a **system call** (**syscall**): a controlled jump into **kernel mode**.

A function call jumps to another address in your own program. A syscall must also switch processor mode, save your state, check your arguments, do the work and switch back. This fixed price is the **user-kernel transition cost**.

A syscall is *not* automatically a context switch. The same thread can enter the kernel and return. A context switch happens if the call must wait, so the thread becomes **Blocked** and another thread gets the core.

You can measure the difference yourself:

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <time.h>
#include <unistd.h>
#include <sys/syscall.h>

static __attribute__((noinline)) long plain(long x) {
    __asm__ volatile("");          /* stop the compiler deleting the call */
    return x + 1;
}
static double now_ns(void) {
    struct timespec t;
    clock_gettime(CLOCK_MONOTONIC, &t);
    return t.tv_sec * 1e9 + t.tv_nsec;
}
int main(void) {
    const long N = 1000000;
    volatile long sink = 0;
    double a = now_ns();
    for (long i = 0; i < N; i++) sink = plain(i);
    double b = now_ns();
    for (long i = 0; i < N; i++) sink = syscall(SYS_getpid); /* forces a real syscall */
    double c = now_ns();
    printf("function %.1f ns, syscall %.1f ns\n", (b - a) / N, (c - b) / N);
}
```

Compile with `cc -O2 cost.c -o cost`, then run `./cost` and `strace -o /dev/null ./cost`.

| Run | Function call | `getpid` syscall |
| --- | --- | --- |
| Untraced | about 1 ns | about 100 ns |
| Under `strace` | about 1 ns | about 20,000 ns |

These figures are illustrative orders of magnitude. They vary with the processor, the kernel version and its security protections.

#### Why tracing slows the service

**Syscall tracing** means recording each syscall a program makes. The classic tool, `strace`, uses a kernel debugging facility called `ptrace`.

```mermaid
sequenceDiagram
    participant S as Service thread
    participant K as Kernel
    participant T as strace
    Note over S,K: Untraced call
    S->>K: enter syscall
    K-->>S: return result
    Note over S,T: Traced call
    S->>K: enter syscall
    K->>T: thread paused at entry
    T->>K: record it and resume
    Note over K: kernel does the real work
    K->>T: thread paused at exit
    T->>K: record it and resume
    K-->>S: return result
```

Each pause takes the thread off its core until the tracer has been scheduled, has looked, and has resumed it. One cheap call becomes several expensive handoffs. The cost is paid **per call**, so chatty services suffer most.

#### The two numbers that matter

**Syscall count vs duration** is the central distinction:

- A **chatty** service makes many calls per request, each short.
- A service with **slow calls** makes few calls, but each takes a long time.

For each syscall type $s$, take its total calls $N_s$, its mean duration $\bar d_s$, and the number of requests $R$ completed **during the same window**:

$$
n_s = \frac{N_s}{R} \qquad T_{\text{syscalls per request}} = \sum_s n_s\,\bar d_s
$$

Here $n_s$ is calls per request. The sum applies to calls made *while working on a request*, not calls where an idle thread waits for work.

#### Worked example: the flag checker

**The service.** One worker thread reads fixed 64-byte requests from a persistent connection. The target is 20,000 requests/s. Untraced, it completes only 12,500/s, so each request occupies the worker for about $80\ \mu s$. The code is:

```c
static uint32_t flag_mask(void) {
    char path[32];
    uint32_t mask = 0;
    for (int i = 0; i < 32; i++) {
        snprintf(path, sizeof path, "flags/%d", i);
        if (access(path, F_OK) == 0) mask |= 1u << i;   /* one syscall each */
    }
    return mask;
}
```

**Step 1: Record the untraced baseline.** We have it: 12,500/s completed.  
*Why:* once you attach a tracer, you can no longer observe normal speed.

**Step 2: Trace a short window under the same offered load.**

```bash
sudo timeout -s INT 10 strace -f -c -w -p <PID> -o summary.txt
```

| Flag | Meaning | Why you need it |
| --- | --- | --- |
| `-f` | Follow all threads | Otherwise you can miss the workers |
| `-c` | Print a summary table | Counts and totals per syscall |
| `-w` | Time by the wall clock | Without it, `-c` reports kernel CPU time and hides sleeping |
| `-p` | Attach to a running process | No restart needed |

**Step 3: Count the requests completed in that window.** The load generator reports 10,000. That is 1,000/s, or **12.5 times slower** than untraced.

```text
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- --------
 89.51    1.280000           4    320000    290000 access
  6.99    0.100000          10     10000           write
  3.50    0.050000           5     10000           read
------ ----------- ----------- --------- --------- --------
100.00    1.430000           4    340000    290000 total
```

(On some processor types, `access` appears as `faccessat`.)

**Step 4: Convert to per-request values.**

| Syscall | Calls per request | Mean | Time per request |
| --- | --- | --- | --- |
| `access` | 32 | $4\ \mu s$ | $128\ \mu s$ |
| `write` | 1 | $10\ \mu s$ | $10\ \mu s$ |
| `read` | 1 | $5\ \mu s$ | $5\ \mu s$ |

*Why:* raw totals depend on how long you traced. Calls per request describe the code.

**Step 5: Check the durations against reality.** The table adds up to $143\ \mu s$, but an untraced request takes only $80\ \mu s$ in total. The traced durations are therefore **inflated**. Trust the counts per request. Treat short durations as rough upper estimates.

**Step 6: State the hypothesis.** The service is **chatty**: 32 of its 34 calls per request are `access`. The errors are expected here, since 29 of the 32 flag files do not exist. An error count is a clue to read, not automatically a fault.

**Step 7: Predict, then confirm.** An untraced CPU flamegraph shows `access` and the kernel frames under it in 60% of samples. This worker rarely waits, so that share approximates its request time. Amdahl's limit for removing it is $1/(1-0.6) = 2.5$, predicting $80/2.5 = 32\ \mu s$.

**Experiment:** load the flags once at startup into a variable. (This changes behavior: flag edits now need a reload.)

| Measure | Before | After |
| --- | --- | --- |
| Syscalls per request | 34 | 2 |
| Worker time per request | $80\ \mu s$ | $33\ \mu s$ |
| Completed at 20,000/s offered | 12,500/s | 20,000/s |

The result matches the prediction, so the hypothesis survives.

---

### Faded Example

**The service.** One worker handles orders. For each, it reads the request, appends an audit line, calls `fdatasync`, and replies. `fdatasync(fd)` asks the kernel not to return until the file's data has reached stable storage.

Offered load is 500/s. Untraced it completes about 246/s. In a 10-second traced window it completes **2,400** requests.

```text
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ---------
 98.77    9.600000        4000      2400           fdatasync
  0.99    0.096000          20      4800           write
  0.25    0.024000          10      2400           read
------ ----------- ----------- --------- --------- ---------
100.00    9.720000        1012      9600           total
```

> [!question] Fill the missing steps
>
> 1. Calls per request: `fdatasync` = ____, `write` = ____, `read` = ____.
> 2. Total syscall time per request = ____ ms.
> 3. Verdict (chatty or slow calls), with the reason: ____.
> 4. Approximate maximum rate for one worker: ____.
> 5. Why did tracing barely slow this service? ____
> 6. A confirming experiment and its predicted result: ____

> [!check]- Answer & Why
>
> 1. **1, 2, 1.** Divide each count by 2,400. The two writes are the audit line and the reply.
> 2. **4.05 ms**, from $9.72\ s / 2400$. Of this, `fdatasync` supplies 4 ms.
> 3. **Slow calls.** There are only 4 calls per request, and one of them takes milliseconds, which is storage-scale latency.
> 4. **About 247/s**, from $1/4.05\ ms$. This matches the observed 240 to 246/s, so the worker is saturated even though it spends most of its time Blocked.
> 5. The tracer's price is paid per call. A few tens of microseconds on each of 4 calls is small beside 4 ms.
> 6. In a **test copy**, remove `fdatasync` and predict that worker time falls from about 4 ms to well under 0.1 ms. This is a diagnosis, **not a fix**: removing it gives up the guarantee that acknowledged audit lines survive a power failure.
>
> A CPU profile would show little here, because a Blocked thread is not sampled on-CPU. An off-CPU profile would point to the same call.

---

### Boundary Conditions & Failure Modes

```mermaid
flowchart TD
    A["Trace summary plus completed requests"] --> B["Set aside idle waiting for new work"]
    B --> C{"Is request-path syscall time a large share of request time?"}
    C -->|No| D["Look in user code with a CPU profile"]
    C -->|Yes| E{"What makes the top row large?"}
    E -->|"Many calls per request"| F["Chatty: ask the kernel less often"]
    E -->|"Long time per call"| G["Slow calls: ask why this operation waits"]
    F --> H["Confirm with before and after"]
    G --> H
```

Both kinds of problem can exist at once. Rank rows by time per request.

| Failure mode | What goes wrong | What to do |
| --- | --- | --- |
| `-c` without `-w` | A sleeping `fdatasync` looks nearly free | Use `-w` for elapsed time |
| Idle waits counted as cost | `epoll_wait` (waiting for connection activity) or `futex` (a thread sleeping until woken) tops the table | Ask whether a request was waiting on that call |
| Totals exceed the window | Times from all threads are added together | Compare per request, not with the window length |
| Mean hides the tail | 99 calls of 2 ms and 1 of 202 ms average 4 ms | Use `-tt -T`, sort the durations, read percentiles |
| Work never enters the kernel | Hot loops, cache misses and uncontended mutex locks produce no lines | Use CPU profiles and hardware counters |
| Some "kernel" functions stay in user mode | `clock_gettime` is often served by the **vDSO**, a small kernel-provided library in your process, so no line appears | Do not infer "never called" from the trace |
| Tracer changes behavior | Timeouts, lower load per thread, altered timing | Trace briefly, preferably a test copy or one instance with traffic drained as needed |

For busy services, `sudo perf trace -s -p <PID> -- sleep 10` usually costs less than `strace`. Tracers built on eBPF (small checked programs run inside the kernel) can cost less still. **Lower overhead is not zero overhead**, so compare completed rate with and without the tool. Attaching also requires permission, which containers often withhold.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A gateway has one event thread that sits in `epoll_wait` and 8 workers that sleep in `futex` when there is no work. For each request, a worker contacts a backend and replies to the client. Untraced median latency is 2.4 ms. A 10-second `strace -f -c -w` window completes 5,000 requests:
>
| Syscall | Seconds | Calls |
| --- | --- | --- |
| `futex` | 30.00 | 10,000 |
| `connect` | 10.00 | 5,000 |
| `epoll_wait` | 9.00 | 5,000 |
| `recvfrom` | 1.00 | 5,000 |
| `fcntl` | 0.60 | 200,000 |
| `sendto` | 0.10 | 5,000 |
| `write` | 0.05 | 5,000 |
| `close` | 0.05 | 5,000 |
>
> (`connect` opens a TCP connection. `fcntl` reads or changes settings on a file descriptor.)
>
> 1. Why can the seconds total far more than 10?
> 2. Which rows do you set aside, and why?
> 3. A colleague says "`fcntl` has 40 times more calls than anything on the request path, so fix it first." Evaluate this.
> 4. Name the main problem type, one confirming experiment and your prediction.

> [!check]- Answer & Why
>
> 1. `-f` adds time across all 9 threads, so the total can approach 90 thread-seconds.
> 2. Set aside `futex` and `epoll_wait`. The problem states that these are where threads wait for work. `recvfrom` stays, because a request is waiting for the backend's answer.
> 3. Per request:
>
| Syscall | Calls | Time |
| --- | --- | --- |
| `connect` | 1 | $2000\ \mu s$ |
| `recvfrom` | 1 | $200\ \mu s$ |
| `fcntl` | 40 | $120\ \mu s$ |
| `sendto` + `write` + `close` | 3 | $40\ \mu s$ |
>
> The total is $2360\ \mu s$. Removing every `fcntl` saves at most $120/2360 \approx 5\%$. The 40 calls are wasteful, but they are not the main cost.
>
> 4. **A slow individual call.** `connect` is about 85% of request-path syscall time, on a network latency scale. Experiment: have each worker open one backend connection and reuse it. Predict that `connect` calls per request fall to nearly zero and latency drops from 2.4 ms to roughly 0.4 ms. Verify both, untraced for latency.

> [!question] Transfer: the summary looks harmless  
> A service uses an **event loop**: a single thread waits for activity, then handles ready connections one after another. Its handlers are written in an `async` style. A timer in the same loop calls `fdatasync` on a checkpoint file 10 times per second.
>
> Open-loop load is 1,000 requests/s. In a 10-second window, `strace -c -w` shows 100 `fdatasync` calls totaling 0.4 s, only 4% of the window. Yet p99 latency is about 100 ms. With `-T`, 99 calls took 2 ms and one took 202 ms.
>
> Should you dismiss `fdatasync`? Explain using counts, durations and thread states.

> [!check]- Answer & Why  
> **No.** The mean is $(99 \times 2 + 202)/100 = 4$ ms, which hides one very slow call.
>
> While that call runs, the only loop thread is Blocked. Writing the handler as `async` does not change what a blocking syscall does to its thread. About 202 requests arrive during the stall and wait between 0 and 202 ms.
>
> The window holds 10,000 requests, so the slowest 1% is 100 requests. About 100 of the stalled requests waited more than 100 ms, which puts p99 near 100 ms (assuming the backlog clears quickly afterward).
>
> Confirm it by matching the `-tt` timestamp of the slow call with the slow requests, then move the call off the loop thread in a test copy and compare p99. An open-loop generator matters: a closed-loop one would stop sending during the stall and hide most of this delay (coordinated omission).

---

### Retention Anchors

**Decision triggers**

- Kernel frames are wide in a flamegraph: count syscalls per request.
- Latency is high but CPU is idle: time syscalls by the wall clock.
- The summary looks mild but the tail is bad: inspect individual durations.

**Invariants**

- A syscall costs far more than a function call.
- Time per request from one syscall = calls per request × mean duration.
- Tracing has a per-call price. Keep an untraced baseline.
- Counts per request are usually sturdier under tracing than durations.

**Error traps**

- Using `-c` without `-w` to judge waiting time.
- Ranking by raw call count, or by `% time` with idle waits included.
- Treating a confirming experiment, such as deleting `fdatasync`, as a safe fix.
- Concluding "nothing is wrong" because work that never enters the kernel left no trace.

**Next:** once a trace shows chattiness on data transfers, the following unit covers how to move more data per kernel visit and do it correctly.
