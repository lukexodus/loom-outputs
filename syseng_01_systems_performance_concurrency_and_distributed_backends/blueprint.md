# Course Blueprint: SysEng 01 — Systems Performance, Concurrency and Distributed Backends

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen high-throughput backend service exhibiting lock contention, memory bloat, and partial-failure bugs, profile and isolate the bottleneck across CPU, memory, and I/O layers, refactor the concurrency model (bounded queues, backpressure, lock-free/sharded state), and implement a crash-safe write-ahead-logged replicated state machine unaided, without distributed frameworks.
- **Assumed Prerequisites:** C basics (pointers, structs, malloc/free, compile and run), POSIX basics (file descriptors, read/write, TCP sockets), pthread basics (create/join, mutex lock/unlock), Quorum majority intersection (reading level), CAP trade-off under partition (reading level), Rearranging a single equation
- **Detected Pre-Training Gaps:** Latency, throughput and percentiles without statistics formalism, Thread scheduling states and on-CPU vs off-CPU time, Memory-hierarchy latency orders of magnitude and cache lines, Call-stack sampling and flamegraph reading, Data races from non-atomic read-modify-write, Atomic compare-and-swap semantics

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Distributed Systems | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)
Domain [Systems Thinking | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Latency, Throughput and Percentiles by Hand"]
    ch00_it02["ch00.it02: Threads on Cores: Running, Runnable, Blocked"]
    ch00_it03["ch00.it03: Memory-Hierarchy Latency Orders of Magnitude"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Call Stacks and Sampling: Reading a Flamegraph"]
    ch00_it02 --> ch00_it04
    ch00_it05["ch00.it05: Lost Updates: Why count++ Is Not One Step"]
    ch00_it02 --> ch00_it05
    ch00_it06["ch00.it06: Atomic Compare-and-Swap and the Retry Loop"]
    ch00_it05 --> ch00_it06
    ch01_it01["ch01.it01: Four Broken Backends: A Trace Autopsy"]
    ch00_it01 --> ch01_it01
    ch00_it02 --> ch01_it01
    ch01_it02["ch01.it02: Write a Load Harness That Reproduces the Stall"]
    ch00_it01 --> ch01_it02
    ch01_it03["ch01.it03: Triage by Layer: Utilization, Saturation, Errors"]
    ch00_it02 --> ch01_it03
    ch01_it01 --> ch01_it03
    ch01_it04["ch01.it04: Capture an On-CPU Flamegraph with perf"]
    ch00_it04 --> ch01_it04
    ch01_it02 --> ch01_it04
    ch01_it05["ch01.it05: Isolate the Hot Path and Confirm It"]
    ch01_it03 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Off-CPU Time: The Stall a CPU Profile Cannot See"]
    ch00_it02 --> ch01_it06
    ch01_it04 --> ch01_it06
    ch01_it07["ch01.it07: Derive the Speedup Ceiling Before You Optimize"]
    ch01_it05 --> ch01_it07
    ch01_it08["ch01.it08: Unaided Drill: Triage an Unlabeled Slow Endpoint"]
    ch01_it03 --> ch01_it08
    ch01_it05 --> ch01_it08
    ch01_it06 --> ch01_it08
    ch01_it07 --> ch01_it08
    ch02_it01["ch02.it01: Read an RSS Growth Trace to an OOM Kill"]
    ch01_it03 --> ch02_it01
    ch02_it02["ch02.it02: Allocation Profiling: Who Holds the Bytes?"]
    ch00_it04 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Fragmentation and Buffer Reuse"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Cache Locality and Counting Misses"]
    ch00_it03 --> ch02_it04
    ch01_it04 --> ch02_it04
    ch02_it05["ch02.it05: Syscall Tracing: What the Service Asks the Kernel"]
    ch01_it03 --> ch02_it05
    ch02_it06["ch02.it06: Batching, Buffering and Partial Transfers"]
    ch02_it05 --> ch02_it06
    ch02_it07["ch02.it07: I/O Waits: Page Cache, Device and Network"]
    ch00_it03 --> ch02_it07
    ch01_it06 --> ch02_it07
    ch02_it05 --> ch02_it07
    ch02_it08["ch02.it08: Unaided Drill: Localize Bloat and I/O Stalls"]
    ch02_it02 --> ch02_it08
    ch02_it03 --> ch02_it08
    ch02_it04 --> ch02_it08
    ch02_it06 --> ch02_it08
    ch02_it07 --> ch02_it08
    ch03_it01["ch03.it01: Trace a Mutex Convoy Stall"]
    ch00_it02 --> ch03_it01
    ch01_it06 --> ch03_it01
    ch03_it02["ch03.it02: Why More Threads Can Mean Less Throughput"]
    ch01_it02 --> ch03_it02
    ch01_it07 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Shrink the Critical Section Without Breaking Invariants"]
    ch00_it05 --> ch03_it03
    ch03_it01 --> ch03_it03
    ch03_it04["ch03.it04: Fine-Grained Locks and Deadlock"]
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: Sharding: One Hot Lock into Many"]
    ch03_it02 --> ch03_it05
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: False Sharing: Different Variables, Same Cache Line"]
    ch00_it03 --> ch03_it06
    ch02_it04 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: Unaided Refactor: Dissolve a Convoy"]
    ch03_it02 --> ch03_it07
    ch03_it05 --> ch03_it07
    ch03_it06 --> ch03_it07
    ch04_it01["ch04.it01: The Hot Counter: Atomic and Striped Updates"]
    ch00_it06 --> ch04_it01
    ch03_it06 --> ch04_it01
    ch04_it02["ch04.it02: Publication Bugs: Writes Seen Out of Order"]
    ch00_it05 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Acquire and Release: A Safe Handoff"]
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Build a Single-Producer Single-Consumer Ring Buffer"]
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: CAS on Pointers: A Lock-Free Stack"]
    ch00_it06 --> ch04_it05
    ch04_it03 --> ch04_it05
    ch04_it06["ch04.it06: The ABA Problem and Safe Reclamation"]
    ch04_it05 --> ch04_it06
    ch04_it07["ch04.it07: Unaided Build: Lock, Shard or Lock-Free?"]
    ch03_it05 --> ch04_it07
    ch04_it01 --> ch04_it07
    ch04_it04 --> ch04_it07
    ch04_it06 --> ch04_it07
    ch05_it01["ch05.it01: Autopsy of an Unbounded-Channel OOM"]
    ch00_it01 --> ch05_it01
    ch02_it01 --> ch05_it01
    ch05_it02["ch05.it02: Derive Little's Law by Counting"]
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: The Latency Cliff Near Saturation"]
    ch01_it02 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Build a Bounded Blocking Queue"]
    ch03_it03 --> ch05_it04
    ch05_it01 --> ch05_it04
    ch05_it05["ch05.it05: Full Queue: Block, Reject or Drop"]
    ch05_it02 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: Backpressure End to End"]
    ch02_it06 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch05_it07["ch05.it07: Deadlines, Retries and Retry Storms"]
    ch05_it03 --> ch05_it07
    ch05_it05 --> ch05_it07
    ch05_it08["ch05.it08: Close the Loop: Adaptive Concurrency Limits"]
    ch05_it02 --> ch05_it08
    ch05_it03 --> ch05_it08
    ch05_it05 --> ch05_it08
    ch05_it09["ch05.it09: Unaided Overload Defense: Survive a 3x Spike"]
    ch01_it02 --> ch05_it09
    ch05_it06 --> ch05_it09
    ch05_it07 --> ch05_it09
    ch05_it08 --> ch05_it09
    ch06_it01["ch06.it01: Trace a Stalled Event Loop"]
    ch00_it02 --> ch06_it01
    ch05_it02 --> ch06_it01
    ch06_it02["ch06.it02: Thread Pools and Sizing from First Principles"]
    ch03_it02 --> ch06_it02
    ch05_it02 --> ch06_it02
    ch05_it04 --> ch06_it02
    ch06_it03["ch06.it03: Non-Blocking Sockets and epoll Readiness"]
    ch02_it06 --> ch06_it03
    ch06_it01 --> ch06_it03
    ch06_it04["ch06.it04: Write a Reactor with Per-Connection State"]
    ch05_it06 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Async/Await Is a State Machine in Disguise"]
    ch06_it04 --> ch06_it05
    ch06_it06["ch06.it06: Hunt Hidden Blocking Calls in the Loop"]
    ch01_it06 --> ch06_it06
    ch02_it05 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch06_it07["ch06.it07: Offload Pools and Cooperative Yielding"]
    ch06_it02 --> ch06_it07
    ch06_it06 --> ch06_it07
    ch06_it08["ch06.it08: Unaided Refactor: Rescue a Reactor's p99"]
    ch01_it08 --> ch06_it08
    ch06_it02 --> ch06_it08
    ch06_it07 --> ch06_it08
    ch07_it01["ch07.it01: Autopsy of a Missing-fsync Corruption"]
    ch01_it01 --> ch07_it01
    ch02_it07 --> ch07_it01
    ch07_it02["ch07.it02: The Durability Path: fsync and Directory Entries"]
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: The Write-Ahead Rule"]
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Frame a Log Record: Length, Checksum, Sequence"]
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Recovery: Torn Tails, Truncation and Replay"]
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Group Commit: Share the Cost of fsync"]
    ch05_it02 --> ch07_it06
    ch05_it04 --> ch07_it06
    ch06_it07 --> ch07_it06
    ch07_it03 --> ch07_it06
    ch07_it07["ch07.it07: Snapshots and Log Compaction"]
    ch07_it02 --> ch07_it07
    ch07_it05 --> ch07_it07
    ch07_it08["ch07.it08: Crash Injection: Prove Recovery by Breaking It"]
    ch07_it05 --> ch07_it08
    ch07_it07 --> ch07_it08
    ch07_it09["ch07.it09: Unaided Build: A Crash-Safe Key-Value Store"]
    ch06_it04 --> ch07_it09
    ch07_it06 --> ch07_it09
    ch07_it08 --> ch07_it09
    ch08_it01["ch08.it01: Autopsy of a Split-Brain Stale Write"]
    ch01_it01 --> ch08_it01
    ch07_it09 --> ch08_it01
    ch08_it02["ch08.it02: Delivered Is Not Processed: TCP Stops at the Kernel"]
    ch05_it07 --> ch08_it02
    ch07_it03 --> ch08_it02
    ch08_it03["ch08.it03: Safe Retries with Request Identifiers"]
    ch07_it05 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Deterministic State Machines"]
    ch07_it05 --> ch08_it04
    ch08_it05["ch08.it05: Leader Appends and the Previous-Entry Check"]
    ch06_it04 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Commit Index: From Quorum Theory to Code"]
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: Repair a Diverged Follower"]
    ch08_it05 --> ch08_it07
    ch08_it06 --> ch08_it07
    ch08_it08["ch08.it08: Persist Before You Reply"]
    ch07_it06 --> ch08_it08
    ch08_it06 --> ch08_it08
    ch08_it09["ch08.it09: Unaided Build: Static-Leader Replicated Store"]
    ch07_it09 --> ch08_it09
    ch08_it03 --> ch08_it09
    ch08_it07 --> ch08_it09
    ch08_it08 --> ch08_it09
    ch09_it01["ch09.it01: Replay the Split Brain with Terms as Fences"]
    ch08_it01 --> ch09_it01
    ch08_it09 --> ch09_it01
    ch09_it02["ch09.it02: Heartbeats and Randomized Election Timeouts"]
    ch06_it04 --> ch09_it02
    ch09_it01 --> ch09_it02
    ch09_it03["ch09.it03: One Durable Vote per Term"]
    ch08_it08 --> ch09_it03
    ch09_it02 --> ch09_it03
    ch09_it04["ch09.it04: The Up-to-Date Log Restriction"]
    ch08_it07 --> ch09_it04
    ch09_it03 --> ch09_it04
    ch09_it05["ch09.it05: The Old-Term Commit Trap"]
    ch08_it06 --> ch09_it05
    ch09_it04 --> ch09_it05
    ch09_it06["ch09.it06: Stale Reads and Client Redirection"]
    ch08_it03 --> ch09_it06
    ch09_it02 --> ch09_it06
    ch09_it07["ch09.it07: Deterministic Partition Testing"]
    ch07_it08 --> ch09_it07
    ch09_it04 --> ch09_it07
    ch09_it05 --> ch09_it07
    ch09_it06 --> ch09_it07
    ch09_it08["ch09.it08: Capstone I: Diagnose and Refactor an Unseen Backend"]
    ch01_it08 --> ch09_it08
    ch02_it08 --> ch09_it08
    ch03_it07 --> ch09_it08
    ch05_it09 --> ch09_it08
    ch06_it08 --> ch09_it08
    ch09_it09["ch09.it09: Capstone II: Build the Replicated State Machine Unaided"]
    ch04_it07 --> ch09_it09
    ch07_it09 --> ch09_it09
    ch09_it07 --> ch09_it09
    ch09_it08 --> ch09_it09
```

## Chapter 0: Pre-Training: Clocks, Cores, Caches, Stacks and CAS *(Pre-Training)*

Install the minimum vocabulary for measuring time, locating threads and bytes, and updating shared data safely.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Latency, Throughput and Percentiles by Hand | `mixed` | latency, throughput, percentile by sorting samples | Rearranging a single equation | Average latency describes what an unlucky user experiences; Higher throughput automatically means lower latency | - |
| `ch00.it02` | Threads on Cores: Running, Runnable, Blocked | `conceptual` | thread states, context switch, on-CPU vs off-CPU time | pthread basics (create/join, mutex lock/unlock) | A thread blocked on a lock or read keeps consuming CPU; N threads means N things execute at once, whatever the core count | - |
| `ch00.it03` | Memory-Hierarchy Latency Orders of Magnitude | `factual` | cache line, cache and DRAM latency ladder, storage and network latency ladder | C basics (pointers, structs, malloc/free, compile and run), ch00.it01 | Every memory access costs about the same; Reading one byte moves only one byte from DRAM | - |
| `ch00.it04` | Call Stacks and Sampling: Reading a Flamegraph | `mixed` | stack sample, frame width as share of samples, self vs total time | C basics (pointers, structs, malloc/free, compile and run), ch00.it02 | The horizontal axis is time running left to right; The tallest tower is the slowest code | - |
| `ch00.it05` | Lost Updates: Why count++ Is Not One Step | `conceptual` | read-modify-write, thread interleaving, data race | pthread basics (create/join, mutex lock/unlock), ch00.it02 | One line of C executes indivisibly; Declaring a variable volatile makes it thread-safe | - |
| `ch00.it06` | Atomic Compare-and-Swap and the Retry Loop | `procedural` | atomic compare-and-swap, expected-value check, CAS retry loop | ch00.it05 | A failed CAS blocks until it can succeed; A successful CAS protects the lines that follow, like a lock | - |

## Chapter 1: From Broken Traces to CPU Profiles

Reproduce the symptom under controlled load, then let samples and counters, not intuition, pick the layer and the line.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Four Broken Backends: A Trace Autopsy | `conceptual` | symptom vs root cause, failure signature, layer hypothesis | ch00.it01, ch00.it02 | The line where the symptom appears is where the cause lives; Every slow service has a CPU problem | - |
| `ch01.it02` | Write a Load Harness That Reproduces the Stall | `procedural` | open-loop vs closed-loop load, offered vs completed rate, coordinated omission | ch00.it01, POSIX basics (file descriptors, read/write, TCP sockets), pthread basics (create/join, mutex lock/unlock) | Sending the next request when the last one returns measures real user latency; One short run is a trustworthy baseline | - |
| `ch01.it03` | Triage by Layer: Utilization, Saturation, Errors | `mixed` | utilization, saturation, bottleneck resource | ch00.it02, ch01.it01 | Low CPU utilization means the service has spare capacity; The busiest resource is automatically the bottleneck | - |
| `ch01.it04` | Capture an On-CPU Flamegraph with perf | `procedural` | sampling frequency, stack unwinding with frame pointers, folded stacks | ch00.it04, ch01.it02 | A sampling profiler records every function call; Profiling an idle service reveals the production bottleneck | - |
| `ch01.it05` | Isolate the Hot Path and Confirm It | `procedural` | hot-path hypothesis, confirming experiment, before-and-after profile comparison | ch01.it03, ch01.it04 | A narrower frame after a change proves users got faster | - |
| `ch01.it06` | Off-CPU Time: The Stall a CPU Profile Cannot See | `conceptual` | off-CPU profiling, blocking stacks weighted by wait time, wall-clock decomposition | ch00.it02, ch01.it04 | A healthy-looking CPU flamegraph means the code is not the problem | `metaphor_illustration`: A time-lapse camera that photographs only staff who are actively working, so the long line waiting outside one office never appears in any frame. |
| `ch01.it07` | Derive the Speedup Ceiling Before You Optimize | `mixed` | improved fraction, unchanged remainder, Amdahl speedup limit | Rearranging a single equation, ch01.it05 | Making a hot function 10x faster makes the request 10x faster | - |
| `ch01.it08` | Unaided Drill: Triage an Unlabeled Slow Endpoint | `procedural` | evidence-first diagnosis note, rival-hypothesis elimination | ch01.it03, ch01.it05, ch01.it06, ch01.it07 | The first suspicious frame is sufficient proof | - |

## Chapter 2: Memory Bloat and Syscall I/O Profiling

Bytes that linger and calls that cross into the kernel both leave footprints you can attribute to a line of code.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Read an RSS Growth Trace to an OOM Kill | `conceptual` | virtual vs resident memory, leak vs retained growth, OOM kill | C basics (pointers, structs, malloc/free, compile and run), ch01.it03 | Memory growth always means a missing free(); free() immediately returns memory to the operating system | - |
| `ch02.it02` | Allocation Profiling: Who Holds the Bytes? | `procedural` | allocation-site attribution, live vs cumulative allocated bytes, heap snapshot diff | ch00.it04, ch02.it01 | The most frequently called allocation site holds the most memory | - |
| `ch02.it03` | Fragmentation and Buffer Reuse | `mixed` | fragmentation, allocator overhead, fixed-capacity buffer pool | ch02.it02 | Process footprint equals the sum of requested sizes; Adding a buffer pool automatically bounds memory | `annotated_object`: A heap as a physical strip of pages where a few small long-lived blocks pin otherwise empty pages, with gaps and wasted bytes labeled. |
| `ch02.it04` | Cache Locality and Counting Misses | `mixed` | spatial locality, data layout, cache-miss and instructions-per-cycle counters | ch00.it03, ch01.it04 | Equal operation counts mean equal running time; 100% CPU means the core is doing useful work | `comparison`: Array-of-structs beside struct-of-arrays, highlighting which bytes of each fetched cache line the loop actually uses. |
| `ch02.it05` | Syscall Tracing: What the Service Asks the Kernel | `procedural` | user-kernel transition cost, syscall count vs duration, syscall tracing | POSIX basics (file descriptors, read/write, TCP sockets), ch01.it03 | A system call costs the same as a function call; Tracing observes a service without slowing it | - |
| `ch02.it06` | Batching, Buffering and Partial Transfers | `procedural` | user-space buffering, batched writes, partial read and write handling | C basics (pointers, structs, malloc/free, compile and run), ch02.it05 | One send() on TCP arrives as exactly one recv(); write() always transfers every byte requested | - |
| `ch02.it07` | I/O Waits: Page Cache, Device and Network | `conceptual` | page-cache hit vs miss, device queueing, I/O wait as off-CPU time | ch00.it03, ch01.it06, ch02.it05 | A fast repeated read proves the disk is fast; write() latency shows how long the disk takes | - |
| `ch02.it08` | Unaided Drill: Localize Bloat and I/O Stalls | `procedural` | cross-layer evidence table, layer elimination | ch02.it02, ch02.it03, ch02.it04, ch02.it06, ch02.it07 | Fixing the first anomaly found resolves the whole symptom | - |

## Chapter 3: Lock Contention: Convoys, Critical Sections and Shards

A lock turns parallel workers into a single-file line, so its hold time, not the thread count, caps throughput.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Trace a Mutex Convoy Stall | `conceptual` | critical section, lock wait time, convoy formation | pthread basics (create/join, mutex lock/unlock), ch00.it02, ch01.it06 | Threads waiting on a mutex still make progress in parallel; A convoy disappears the instant the slow holder unlocks | `metaphor_illustration`: A one-lane bridge where a stalled truck backs up cars that must each restart their engines before crossing, mapping restart delay to thread wake-up cost. |
| `ch03.it02` | Why More Threads Can Mean Less Throughput | `mixed` | lock-bound throughput ceiling, contention overhead, thread-count sweep | ch01.it02, ch01.it07, ch03.it01 | Adding threads or workers increases throughput under contention; Idle cores mean more threads will help, even behind one lock | - |
| `ch03.it03` | Shrink the Critical Section Without Breaking Invariants | `procedural` | protected invariant, work outside the lock, prepare-then-publish | ch00.it05, ch03.it01 | Code that only reads shared data never needs the lock | - |
| `ch03.it04` | Fine-Grained Locks and Deadlock | `mixed` | lock granularity, circular wait, global lock order | ch03.it03 | Finer-grained locks are strictly better; A deadlock never seen in testing cannot happen | - |
| `ch03.it05` | Sharding: One Hot Lock into Many | `procedural` | hash table with buckets, per-shard lock, hot-key skew | ch03.it02, ch03.it04 | N shards always give N times the throughput | - |
| `ch03.it06` | False Sharing: Different Variables, Same Cache Line | `mixed` | cache-line ownership transfer, false sharing, padding and alignment | ch00.it03, ch02.it04, ch03.it05 | Threads touching different variables cannot slow each other down | `annotated_object`: One 64-byte line as a tray holding two labeled counters, shuttled between two cores' private caches, beside the padded two-tray version. |
| `ch03.it07` | Unaided Refactor: Dissolve a Convoy | `procedural` | before-and-after contention evidence, race-detector stress test | ch03.it02, ch03.it05, ch03.it06 | A passing stress run proves there is no data race; Higher throughput proves the refactor is correct | - |

## Chapter 4: Atomics, Memory Ordering and Lock-Free State

Without a lock, every guarantee must come from atomic operations and explicitly requested ordering.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | The Hot Counter: Atomic and Striped Updates | `procedural` | atomic fetch-add, per-thread striping, aggregate on read | ch00.it06, ch03.it06 | Atomic operations are contention-free because there is no lock | - |
| `ch04.it02` | Publication Bugs: Writes Seen Out of Order | `conceptual` | compiler and CPU reordering, unsafe publication, happens-before | ch00.it05, ch04.it01 | Other threads observe writes in source-code order; If it works on an x86 laptop, the ordering is correct | - |
| `ch04.it03` | Acquire and Release: A Safe Handoff | `mixed` | release store, acquire load, synchronizes-with pairing | ch04.it02 | A relaxed atomic flag also protects the data it guards | `metaphor_illustration`: A crate packed then sealed (release) and a receiver who checks the seal before opening (acquire), beside an unsealed crate opened half-packed. |
| `ch04.it04` | Build a Single-Producer Single-Consumer Ring Buffer | `procedural` | circular index arithmetic, full vs empty convention, single-owner indices | ch04.it03 | head equal to tail can mean full or empty with no added convention; The same code stays correct with two producers | `annotated_object`: A ring of numbered slots with producer-owned tail, consumer-owned head, the occupied arc and the reserved slot that separates full from empty. |
| `ch04.it05` | CAS on Pointers: A Lock-Free Stack | `procedural` | pointer CAS, lock-free progress, retry under contention | ch00.it06, ch04.it03 | Lock-free means no thread ever retries or waits; Lock-free code is always faster than a mutex | - |
| `ch04.it06` | The ABA Problem and Safe Reclamation | `conceptual` | ABA interleaving, version-tagged pointer, deferred reclamation | ch04.it05 | A successful CAS proves nothing changed since the read; Freeing a node right after popping it is safe | - |
| `ch04.it07` | Unaided Build: Lock, Shard or Lock-Free? | `procedural` | access-pattern analysis, measured design choice, conservation invariant test | ch03.it05, ch04.it01, ch04.it04, ch04.it06 | Lock-free is the default best choice for a hot path | - |

## Chapter 5: Queues, Little's Law and Backpressure

Under sustained overload an unbounded queue only postpones failure, so a healthy system slows or refuses work at a chosen boundary.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Autopsy of an Unbounded-Channel OOM | `conceptual` | arrival rate vs service rate, backlog as an accumulating stock, memory per queued item | ch00.it01, ch02.it01 | A larger queue fixes overload; The backlog drains even while arrivals keep exceeding service | - |
| `ch05.it02` | Derive Little's Law by Counting | `mixed` | average items in system, average time in system, L = λ × W | Rearranging a single equation, ch05.it01 | Latency and in-flight request count are unrelated; Little's Law holds only for one special arrival pattern | - |
| `ch05.it03` | The Latency Cliff Near Saturation | `conceptual` | arrival burstiness, queueing-delay cliff, capacity headroom | ch01.it02, ch05.it02 | Latency stays flat until load reaches 100% of capacity | - |
| `ch05.it04` | Build a Bounded Blocking Queue | `procedural` | condition-variable wait and signal, predicate re-check loop, capacity bound | pthread basics (create/join, mutex lock/unlock), ch03.it03, ch05.it01 | Checking the condition once before waiting is enough; A signal sent with no waiter is remembered | - |
| `ch05.it05` | Full Queue: Block, Reject or Drop | `mixed` | producer blocking, fail-fast rejection, drop policy | ch05.it02, ch05.it04 | Rejecting a request means the system has failed; Blocking the producer is always harmless | `comparison`: Three views of one full loading dock: trucks waiting on the road, trucks turned away at the gate, and the oldest crate discarded to admit a new one. |
| `ch05.it06` | Backpressure End to End | `conceptual` | pressure propagation, TCP flow-control window, unbounded weak link | POSIX basics (file descriptors, read/write, TCP sockets), ch02.it06, ch05.it05 | Bounding one queue bounds the whole pipeline's memory; TCP flow control protects a server that eagerly reads everything into memory | `metaphor_illustration`: Linked water tanks where a narrowed final outlet raises levels back toward the source, and one lidless oversized tank silently absorbs until it overflows. |
| `ch05.it07` | Deadlines, Retries and Retry Storms | `mixed` | goodput, deadline expiry of queued work, retry amplification loop, jittered backoff with retry budget | ch05.it03, ch05.it05 | A client timeout cancels the work on the server; Retrying immediately improves availability during overload | - |
| `ch05.it08` | Close the Loop: Adaptive Concurrency Limits | `procedural` | balancing feedback loop, queue-delay signal and target, additive increase, multiplicative decrease | ch05.it02, ch05.it03, ch05.it05 | A limit tuned once stays right when service time changes; Reacting harder to every sample makes the loop more stable | - |
| `ch05.it09` | Unaided Overload Defense: Survive a 3x Spike | `procedural` | graceful degradation, overload acceptance test | ch01.it02, ch05.it06, ch05.it07, ch05.it08 | A service that survives a spike will always recover on its own afterward | - |

## Chapter 6: Schedulers: Thread Pools, Reactors and Async Tail Latency

Every execution model is a policy for who waits where, and blocking in the wrong place stalls everyone behind it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Trace a Stalled Event Loop | `conceptual` | event loop, run-to-completion handlers, head-of-line blocking | ch00.it02, ch05.it02 | A single-threaded event loop executes many requests simultaneously | `metaphor_illustration`: One waiter who serves many tables smoothly while only taking orders, but freezes the room when stopping to grind coffee. |
| `ch06.it02` | Thread Pools and Sizing from First Principles | `mixed` | bounded worker pool, CPU-bound vs I/O-bound work, pool-size estimate | ch03.it02, ch05.it02, ch05.it04 | One thread per connection scales indefinitely; One pool size is correct for every workload | - |
| `ch06.it03` | Non-Blocking Sockets and epoll Readiness | `procedural` | non-blocking descriptor and EAGAIN, readiness notification, interest registration | POSIX basics (file descriptors, read/write, TCP sockets), ch02.it06, ch06.it01 | epoll performs the read for the program; A readiness event means a complete message has arrived | - |
| `ch06.it04` | Write a Reactor with Per-Connection State | `procedural` | per-connection state machine, length-prefixed message framing, bounded output buffer | ch05.it06, ch06.it03 | TCP preserves message boundaries; A non-blocking write sends everything or nothing | - |
| `ch06.it05` | Async/Await Is a State Machine in Disguise | `conceptual` | suspension point, saved continuation state, cooperative scheduling | ch06.it04 | async/await eliminates blocking CPU and I/O tail latency; await moves the following work to another thread | - |
| `ch06.it06` | Hunt Hidden Blocking Calls in the Loop | `procedural` | event-loop lag, hidden blocking call, tail amplification | ch01.it06, ch02.it05, ch06.it05 | Marking a function async makes its blocking calls non-blocking; epoll makes regular-file I/O non-blocking | - |
| `ch06.it07` | Offload Pools and Cooperative Yielding | `procedural` | blocking offload pool, completion wake-up of the loop, chunked computation | ch06.it02, ch06.it06 | Offloading removes the bottleneck even with an unbounded pool queue | - |
| `ch06.it08` | Unaided Refactor: Rescue a Reactor's p99 | `procedural` | tail-latency budget, scheduling-model justification | ch01.it08, ch06.it02, ch06.it07 | Improving mean latency also fixes p99 | - |

## Chapter 7: Crash Safety: Write-Ahead Logging and Recovery

Only bytes forced to stable storage, in a verifiable order, can be trusted after a crash.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Autopsy of a Missing-fsync Corruption | `conceptual` | process crash vs power loss, volatile page cache, acknowledged but lost write | ch01.it01, ch02.it07 | A successful write() means the data is on disk | - |
| `ch07.it02` | The Durability Path: fsync and Directory Entries | `mixed` | fsync and fdatasync, directory fsync, fsync failure treated as fatal | POSIX basics (file descriptors, read/write, TCP sockets), ch07.it01 | close() or fflush() guarantees durability; A failed fsync can simply be retried until it succeeds | `annotated_object`: A cross-section of process buffer, page cache, device cache and stable media, showing how far fflush, write and fsync push a record and what a power cut erases. |
| `ch07.it03` | The Write-Ahead Rule | `conceptual` | write-ahead invariant, redo record, acknowledge after durable | ch07.it02 | Updating state and then logging it is equivalent because both happen | - |
| `ch07.it04` | Frame a Log Record: Length, Checksum, Sequence | `procedural` | on-disk record encoding, CRC checksum, log sequence number | C basics (pointers, structs, malloc/free, compile and run), ch07.it03 | A record is either entirely written or not written at all; Dumping a C struct's raw bytes is a safe on-disk format | - |
| `ch07.it05` | Recovery: Torn Tails, Truncation and Replay | `procedural` | torn tail, truncation of an invalid tail, idempotent replay | ch07.it04 | Recovery should skip a bad record and keep applying later ones; Recovery runs only once, so replay need not be repeatable | - |
| `ch07.it06` | Group Commit: Share the Cost of fsync | `procedural` | batched fsync, commit waiters, durability latency vs throughput | ch05.it02, ch05.it04, ch06.it07, ch07.it03 | Batching fsyncs weakens durability even when acknowledgments wait for the batch | - |
| `ch07.it07` | Snapshots and Log Compaction | `procedural` | snapshot covered index, temp file then atomic rename, safe log truncation | ch07.it02, ch07.it05 | Overwriting the old snapshot in place is safe if done quickly; rename() alone makes the new snapshot durable | - |
| `ch07.it08` | Crash Injection: Prove Recovery by Breaking It | `procedural` | kill points, simulated loss of unsynced writes, durability invariant check | ch07.it05, ch07.it07 | Testing with kill -9 covers power-loss behavior | - |
| `ch07.it09` | Unaided Build: A Crash-Safe Key-Value Store | `procedural` | durability contract, recovery acceptance test | ch06.it04, ch07.it06, ch07.it08 | A clean happy-path restart shows the store is crash-safe | - |

## Chapter 8: Replicated Logs: Delivery, Determinism and Commit

Replicas agree only when they apply the same durably committed commands in the same order, with each retried request taking effect once.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Autopsy of a Split-Brain Stale Write | `conceptual` | partial failure and partition, unreachable vs crashed, divergent acknowledged writes | CAP trade-off under partition (reading level), ch01.it01, ch07.it09 | A node that stops answering has crashed; A cut-off primary knows it has been replaced | `concept_diagram`: Five replicas split by a severed link into two-node and three-node sides, each with its own clients and a node claiming leadership. |
| `ch08.it02` | Delivered Is Not Processed: TCP Stops at the Kernel | `conceptual` | transport acknowledgment, application acknowledgment, ambiguous outcome | POSIX basics (file descriptors, read/write, TCP sockets), ch05.it07, ch07.it03 | TCP guarantees a message is processed even if the receiver crashes; A timeout means the request did not happen | `metaphor_illustration`: A letter stamped as delivered into a mailbox while the house loses power before anyone opens it. |
| `ch08.it03` | Safe Retries with Request Identifiers | `mixed` | at-least-once delivery, request identifier, durable deduplication table | ch07.it05, ch08.it02 | The network can deliver every request exactly once; Deduplication state can live only in memory | - |
| `ch08.it04` | Deterministic State Machines | `conceptual` | command log, deterministic apply, sources of nondeterminism | ch07.it05 | Replicas may read their own clocks inside apply | - |
| `ch08.it05` | Leader Appends and the Previous-Entry Check | `procedural` | leader and follower roles, index and term tag per entry, previous-entry consistency check | Quorum majority intersection (reading level), ch06.it04, ch08.it04 | In-order TCP delivery alone keeps follower logs identical to the leader's | - |
| `ch08.it06` | Commit Index: From Quorum Theory to Code | `procedural` | per-follower match index, commit index, apply pointer | Quorum majority intersection (reading level), ch08.it05 | An entry is committed once the leader writes it; The leader must wait for every follower before committing | - |
| `ch08.it07` | Repair a Diverged Follower | `procedural` | conflicting suffix, next-index backtracking, durable truncate and append | ch08.it05, ch08.it06 | A follower should truncate everything after the previous index on every append; Any entry a follower has stored must be kept | - |
| `ch08.it08` | Persist Before You Reply | `mixed` | persist-then-send ordering, persistent vs volatile replica state, batched replication | ch07.it06, ch08.it06 | With copies in three machines' memory, fsync is unnecessary | - |
| `ch08.it09` | Unaided Build: Static-Leader Replicated Store | `procedural` | log matching invariant check, follower restart catch-up | ch07.it09, ch08.it03, ch08.it07, ch08.it08 | A restarted follower can simply resume from the newest entry | - |

## Chapter 9: Leader Election, Partition Edge Cases and Capstone

Safety under partition comes from terms, persisted votes and overlapping majorities, while timeouts govern only how soon progress resumes.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | Replay the Split Brain with Terms as Fences | `mixed` | monotonic term, step down on a higher term, stale-message rejection | ch08.it01, ch08.it09 | Wall-clock timestamps can reliably decide which leader is newer | `metaphor_illustration`: A door guard who remembers the newest badge generation seen and turns away a manager holding an older badge that the manager still believes is valid. |
| `ch09.it02` | Heartbeats and Randomized Election Timeouts | `mixed` | heartbeat and candidate state, randomized timeout, safety vs liveness | ch06.it04, ch09.it01 | A missed heartbeat proves the leader crashed; Safety depends on choosing the right timeout value | - |
| `ch09.it03` | One Durable Vote per Term | `procedural` | vote grant rule, persisted voted-for field, majority election | Quorum majority intersection (reading level), ch08.it08, ch09.it02 | Votes can stay in memory because elections are rare | - |
| `ch09.it04` | The Up-to-Date Log Restriction | `mixed` | last-term then last-index comparison, leader completeness, vote refusal | ch08.it07, ch09.it03 | The longest log is always the most up to date | - |
| `ch09.it05` | The Old-Term Commit Trap | `conceptual` | overwritable majority-stored entry, current-term commit rule, new-leader no-op entry | ch08.it06, ch09.it04 | Once a majority stores any entry it can never be overwritten | - |
| `ch09.it06` | Stale Reads and Client Redirection | `mixed` | linearizable read, majority confirmation of leadership, redirect and retry | ch08.it03, ch09.it02 | A read served by a node that believes it is leader is always fresh | - |
| `ch09.it07` | Deterministic Partition Testing | `procedural` | simulated lossy network, virtual clock and random seed, safety invariant checker | ch07.it08, ch09.it04, ch09.it05, ch09.it06 | Running a localhost cluster for a while tests partition safety; A suite with no failures proves the protocol safe | - |
| `ch09.it08` | Capstone I: Diagnose and Refactor an Unseen Backend | `procedural` | multi-fault triage, impact-ordered fixes | ch01.it08, ch02.it08, ch03.it07, ch05.it09, ch06.it08 | Changing several things at once is the fastest way to fix a service | - |
| `ch09.it09` | Capstone II: Build the Replicated State Machine Unaided | `procedural` | end-to-end correctness contract, design defense under fault injection | ch04.it07, ch07.it09, ch09.it07, ch09.it08 | Performance optimizations can be added later without revisiting crash and partition safety | - |
