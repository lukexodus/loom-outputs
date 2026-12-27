## Triage by Layer: Utilization, Saturation, Errors

### Advance Organizer

**Where you are.** In *Four Broken Backends: A Trace Autopsy* (ch01.it01), you matched failure signatures to a layer hypothesis. This unit turns that guess into a repeatable checklist.

**What you need.** From *Threads on Cores* (ch00.it02): a thread is **running** (on a core), **runnable** (ready and waiting for a core), or **blocked** (waiting for an event such as a lock or a disk).

**The problem solved.** A service is slow, and you have a screen full of numbers. Which limit is holding it back? Answering this first tells you whether an on-CPU flamegraph is even the right next tool, because on-CPU samples do not show time spent blocked.

All traces below are illustrative, from Linux servers with 8 cores.

> [!question] Entry Prediction  
> A service is offered 3,000 requests per second but completes only 1,900. Its p99 latency keeps climbing. Total CPU use is 22%. It has 32 worker threads.
>
> Commit to one answer, with a reason:
>
> - **A.** The server has spare capacity, so the problem must be in the load generator.
> - **B.** Raising the workers from 32 to 128 will raise the completed rate.
> - **C.** Something other than total CPU is capping the service.

> [!check]- Answer & Why  
> **C.** The completed rate is below the offered rate, so something cannot keep up. The 22% figure only says that the CPUs, on average, are not that thing. It says nothing about locks, disks or the network. B might help if too few workers were the limit, but you have no evidence of that yet. The worked example finds the actual limit.

---

### Concrete-to-Abstract Model

#### The grounded case: Trace A

```text
load test (open-loop): offered 3000 req/s, completed 1900 req/s, errors 0
vmstat 1        r=2  b=0  si=0  so=0  us=17  sy=5  id=78  wa=0
mpstat -P ALL   no single core above 35% busy
free -m         11 GB of 16 GB available
iostat -xz 1    disk %util=6, aqu-sz=0.1
sar -n DEV 1    10 MB/s on a 10 Gbit/s link
top -H          32 workers: about 2 in state R, about 30 in state S
```

Reading the unfamiliar fields:

| Field | Plain meaning |
| --- | --- |
| `r` | threads running or runnable |
| `si`, `so` | memory swapped in and out. **Swapping** means using disk as overflow when RAM runs short |
| `us` + `sy` | CPU time in your code plus in the kernel |
| `aqu-sz` | average number of requests waiting at or being served by the disk |
| `R`, `S` | running or runnable; sleeping (blocked) |

Every hardware number looks calm. Yet about 30 workers are asleep while requests pile up.

#### The structure behind it

Suppose each request needs 0.9 ms of CPU time, and 0.5 ms of that happens while holding one shared mutex that protects a statistics table.

```mermaid
flowchart LR
    A["Offered load<br/>3000 req/s"] --> W["Requests waiting<br/>for a free worker"]
    W --> C["CPU: 8 cores<br/>ceiling about 8900 req/s"]
    C --> Q["Line at the lock<br/>about 30 blocked workers"]
    Q --> L["Stats mutex: 1 holder<br/>ceiling 2000 req/s"]
    L --> D["Completed<br/>1900 req/s"]
```

The mutex admits one thread at a time. One holder lasting 0.5 ms allows at most $1 / 0.0005 = 2000$ requests per second. A line of threads that must each be woken in turn behind one lock is often called a **lock convoy**.

#### The three ideas

A **resource** is anything with limited capacity that requests need. It can be hardware (cores, RAM, disk, network link) or software (a mutex, a fixed set of worker threads).

**Utilization** is how much of a resource's capacity is in use. For resources that serve work over time:

$$
U = \frac{\text{total busy time}}{c \times T}
$$

Here $c$ is the number of identical units (8 cores, or 1 mutex) and $T$ is the length of the measuring window. For memory, it is simply the used share of capacity.

**Saturation** is work that wants the resource but has to wait for it. You see it as a line: its length, or the time spent in it.

**Bottleneck resource** is the resource that currently limits the completed rate. Giving it more capacity, or asking less of it per request, would raise that rate.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![Two busy service counters, one with no queue and one with a long queue.](Attachments/ch01_it03_v1.jpg)
*Both clerks are equally busy; only the right one has work that cannot yet be served.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

In the picture, the clerk is the resource and the line is its saturation. The analogy breaks in one place: people can see a line and leave, while blocked threads stay put and may be invisible to the counter you are watching.

#### The invariant

A third check, **errors**, counts operations that failed: allocation returning `NULL`, disk errors, dropped packets, request timeouts. Check it early. It is cheap, and requests that fail quickly can make a broken service look lightly loaded.

Now let $X$ be completed requests per second and $D$ be the busy seconds one request needs from a resource. Then $U = XD/c$. Utilization cannot exceed 1, so rearranging gives:

$$
X \le \frac{c}{D}
$$

This holds for **every** resource a request must use, so the smallest $c/D$ sets the ceiling.

| Resource in Trace A | $c$ | $D$ per request | Ceiling | $U$ at 1,900 req/s |
| --- | --- | --- | --- | --- |
| CPU | 8 | 0.9 ms | about 8,900 req/s | about 21% |
| Stats mutex | 1 | 0.5 ms | 2,000 req/s | about 95% |

The 22% CPU reading and the overloaded service are both true.

#### The triage checklist

For **each** resource, ask about utilization, saturation and errors. This is known as the **USE method** (Brendan Gregg).

| Resource | Utilization | Saturation | Errors |
| --- | --- | --- | --- |
| CPU | `mpstat -P ALL 1`, per core | `vmstat 1`: `r` above core count | rare; check kernel log (`dmesg`) |
| Memory | `free -m` | sustained `si`/`so` above 0 | `malloc` returns `NULL` |
| Disk | `iostat -xz 1`: `%util` | `aqu-sz`, rising `await` (ms per request) | `dmesg` |
| Network | `sar -n DEV 1` against link speed | growing queues in `ss -tn`, resent packets | `ip -s link` |
| Lock | share of time held | threads waiting for it | lock or request timeouts |

Ignore the first line of `vmstat` output, which averages everything since boot.

Thread states connect this to ch00.it02. Many **runnable** threads waiting for cores indicate CPU saturation. Many **blocked** threads mean you must find out *what* they wait for: a lock, a disk, the network, or simply new work.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: diagnosing Trace A

| Step | Observation | Conclusion | Why this step |
| --- | --- | --- | --- |
| 1. Symptom | offered 3,000, completed 1,900 | a limit exists | Open-loop load exposes the gap |
| 2. Errors | 0 | requests are slow, not failing | Cheapest check first |
| 3. CPU | 22%, `r`=2, no hot core | not the limit | Low use and no line |
| 4. Memory | 11 GB free, no swapping | not the limit | No shortage signal |
| 5. Disk, network | 6% busy; under 1% of link | unlikely limits | Little use, no line shown |
| 6. Threads | about 30 of 32 blocked | suspect a software resource | A line exists somewhere |

**Prediction:** the stats mutex is the bottleneck.

**Measurements that could prove it wrong:**

1. **Look at where the threads are blocked.** Take several stack dumps, for example with `eu-stack -p <PID>`. If most blocked workers are in `pthread_cond_wait`, waiting for work to arrive, the prediction is wrong. If they are in `pthread_mutex_lock` on the stats mutex, it survives.
2. **Time the lock hold.** Read `clock_gettime(CLOCK_MONOTONIC, ...)` after acquiring and before releasing. If the hold is 0.05 ms, the lock's ceiling is 20,000 req/s and cannot explain 1,900.

The first check matters because a sleeping state alone cannot tell a contended lock from an idle worker. `vmstat` does not help here either: ordinary mutex waits appear in neither `r` nor `b`.

#### Faded practice: Trace B

This service appends a record to a log for each request. It calls `fdatasync()`, which returns only after the file's data has been forced onto the storage device.

```text
offered 1200 req/s, completed 400 req/s, errors 0
CPU      9% of 8 cores, r=1
memory   12 GB available, si=0 so=0
disk     %util=93, aqu-sz=1.0, w_await=2.2 ms
network  under 1% of link
stacks   64 workers: 1 inside fdatasync() while holding log_mutex,
         62 in pthread_mutex_lock(log_mutex), 1 elsewhere
```

Steps 1 to 3 are done for you: there are no errors, CPU shows no line, and memory shows no shortage.

> [!question] Complete steps 4 to 6  
> 4. The disk is 93% busy. Where is the line: at the disk or somewhere else?  
> 5. The mutex is held for 2.5 ms per request. What ceiling does that give, and what is your prediction?  
> 6. Name one measurement that could prove your prediction wrong.

> [!check]- Answer & Why  
> 4. **The line is at `log_mutex`.** An `aqu-sz` of 1.0 means the disk sees about one request at a time. The 62 other workers are waiting before they ever reach the disk.  
> 5. $1 / 0.0025 = 400$ req/s, which matches the completed rate. The limit is the **one-at-a-time flush path**: a mutex held across a slow disk flush. The disk's speed determines how long the hold lasts, and the mutex prevents any overlap.  
> 6. Time the flush calls, briefly and on a test instance, with `strace -f -T -e trace=fdatasync -p <PID>`. `-T` shows the time spent in each call, and `strace` itself slows the target. If calls typically take 0.2 ms, the flush cannot account for a 2.5 ms hold, and you must look for other work inside the lock.
>
> Deleting `fdatasync()` would raise the rate but break a promise: records already reported as saved could vanish on power loss.

#### Misconception repair

**"Low CPU utilization means the service has spare capacity." This is false.** CPU utilization describes only the CPU. Traces A and B were at their limits with 22% and 9%. The figure can also mislead about the CPU itself:

- **Averaging over time:** short bursts at 100% disappear into a one-minute average.
- **Averaging over cores:** one thread stuck at 100% of one core shows as only 12.5% of eight.
- **Container limits:** a container may be allowed only a fixed slice of CPU time per period, then paused while the machine sits mostly idle. A rising `nr_throttled` in its `cpu.stat` file reveals this.

Adding threads does not create capacity either. In Trace A, going from 32 to 128 workers leaves the mutex ceiling at 2,000 req/s. It mainly lengthens the line, and the extra waking and switching can lower throughput.

**"The busiest resource is automatically the bottleneck." This is also false.**

| Looks busy | Why it may be innocent |
| --- | --- |
| One core at 100% | A thread may be spinning in a loop that checks an empty queue |
| RAM 95% used | A cache filled at startup, with no swapping and no growth |
| SSD `%util` at 100% | Many SSDs serve requests in parallel, so "always has one in progress" is not "full" |

Look for a line, then ask: **would more of this resource raise the completed rate?**

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In two or three sentences, explain how a service can be at its throughput limit while 78% of its CPU time is idle.

> [!check]- Answer & Why  
> A request needs several resources, and the one with the smallest $c/D$ caps the completed rate. If that is a mutex ($c = 1$), only one thread can progress through that section regardless of how many cores exist. The other threads block, which leaves cores idle while requests wait.
>
> A complete answer names **the limited resource**, **the line in front of it**, and **why idle cores cannot substitute for it**.

> [!question] Apply it to a new service: Trace C  
> One receiver thread reads 64 KB messages from the network and appends them to an in-memory queue with no size limit. One consumer thread processes them. Messages arrive at 5,000 per second.
>
> 
>
```text
at t = 30 s:   completed 4000 msg/s
               CPU 16% total; one core at 100% (the consumer); r=1
               memory 4.1 GB available, falling about 64 MB/s; si=0 so=0
               disk idle; network at about 26% of link

at t = 110 s:  completed 900 msg/s
               memory almost none available; si and so very high
               disk busy; consumer mostly blocked waiting on disk
```
>
> 1. At $t = 30$, what is the bottleneck resource?
> 2. Why would looking only at $t = 110$ mislead you?
> 3. Name a measurement that could prove your answer to question 1 wrong.

> [!check]- Answer & Why
>
> 1. **The single consumer thread**, which can use at most one core. Completed rate is 4,000 while arrivals are 5,000, and the difference accumulates in the queue: $1000 \times 64\text{ KB} = 64$ MB/s, which matches the falling memory. Memory is where the line is **stored**. It is not yet what limits processing.
> 2. By then RAM is exhausted and swapping slows the consumer, so memory has become the immediate limit. **The bottleneck moved.** The original cause is still that the consumer could not keep up. More RAM would only delay the collapse.
> 3. Time the consumer's CPU work per message. You predict about 0.25 ms, since $1 / 0.00025 = 4000$. If it is 0.05 ms, the thread's ceiling would be 20,000 msg/s, so something else is stalling it. You could also log the queue length each second: if it is not growing by about 1,000 per second at $t = 30$, your account is wrong.

---

### Retention Anchors

**Core primitives**

- **Utilization:** how much of the capacity is in use.
- **Saturation:** work waiting because it cannot yet be served.
- **Errors:** operations that failed.
- **Bottleneck resource:** the one whose relief would raise the completed rate.

**Causal edges**

- Demand above capacity → a growing line → rising latency.
- Smallest $c/D$ → throughput ceiling.
- Lock held across slow work → longer $D$ → lower ceiling and idle cores.
- A queue with no size limit in front of a slow consumer → memory growth → swapping → an even slower consumer.

**Boundary conditions**

- Averages hide bursts and single hot cores.
- $X \le c/D$ is a ceiling, not a forecast. $D$ can grow under contention.
- `%util` can overstate how full a parallel device is.
- Blocked does not say *why*. Check the stacks.
- Fixing one bottleneck can expose the next.

**The habit:** *"I predict resource R is the limit. If measurement M shows result Y, I am wrong."*
