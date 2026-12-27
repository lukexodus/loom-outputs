## Table of Contents: SysEng 01 — Systems Performance, Concurrency and Distributed Backends

### Pre-Training: Clocks, Cores, Caches, Stacks and CAS

- Latency, Throughput and Percentiles by Hand
- Threads on Cores: Running, Runnable, Blocked
- Memory-Hierarchy Latency Orders of Magnitude
- Call Stacks and Sampling: Reading a Flamegraph
- Lost Updates: Why count++ Is Not One Step
- Atomic Compare-and-Swap and the Retry Loop

### From Broken Traces to CPU Profiles

- Four Broken Backends: A Trace Autopsy
- Write a Load Harness That Reproduces the Stall
- Triage by Layer: Utilization, Saturation, Errors
- Capture an On-CPU Flamegraph with perf
- Isolate the Hot Path and Confirm It
- Off-CPU Time: The Stall a CPU Profile Cannot See
- Derive the Speedup Ceiling Before You Optimize
- Unaided Drill: Triage an Unlabeled Slow Endpoint

### Memory Bloat and Syscall I/O Profiling

- Read an RSS Growth Trace to an OOM Kill
- Allocation Profiling: Who Holds the Bytes?
- Fragmentation and Buffer Reuse
- Cache Locality and Counting Misses
- Syscall Tracing: What the Service Asks the Kernel
- Batching, Buffering and Partial Transfers
- I/O Waits: Page Cache, Device and Network
- Unaided Drill: Localize Bloat and I/O Stalls

### Lock Contention: Convoys, Critical Sections and Shards

- Trace a Mutex Convoy Stall
- Why More Threads Can Mean Less Throughput
- Shrink the Critical Section Without Breaking Invariants
- Fine-Grained Locks and Deadlock
- Sharding: One Hot Lock into Many
- False Sharing: Different Variables, Same Cache Line
- Unaided Refactor: Dissolve a Convoy

### Atomics, Memory Ordering and Lock-Free State

- The Hot Counter: Atomic and Striped Updates
- Publication Bugs: Writes Seen Out of Order
- Acquire and Release: A Safe Handoff
- Build a Single-Producer Single-Consumer Ring Buffer
- CAS on Pointers: A Lock-Free Stack
- The ABA Problem and Safe Reclamation
- Unaided Build: Lock, Shard or Lock-Free?

### Queues, Little's Law and Backpressure

- Autopsy of an Unbounded-Channel OOM
- Derive Little's Law by Counting
- The Latency Cliff Near Saturation
- Build a Bounded Blocking Queue
- Full Queue: Block, Reject or Drop
- Backpressure End to End
- Deadlines, Retries and Retry Storms
- Close the Loop: Adaptive Concurrency Limits
- Unaided Overload Defense: Survive a 3x Spike

### Schedulers: Thread Pools, Reactors and Async Tail Latency

- Trace a Stalled Event Loop
- Thread Pools and Sizing from First Principles
- Non-Blocking Sockets and epoll Readiness
- Write a Reactor with Per-Connection State
- Async/Await Is a State Machine in Disguise
- Hunt Hidden Blocking Calls in the Loop
- Offload Pools and Cooperative Yielding
- Unaided Refactor: Rescue a Reactor's p99

### Crash Safety: Write-Ahead Logging and Recovery

- Autopsy of a Missing-fsync Corruption
- The Durability Path: fsync and Directory Entries
- The Write-Ahead Rule
- Frame a Log Record: Length, Checksum, Sequence
- Recovery: Torn Tails, Truncation and Replay
- Group Commit: Share the Cost of fsync
- Snapshots and Log Compaction
- Crash Injection: Prove Recovery by Breaking It
- Unaided Build: A Crash-Safe Key-Value Store

### Replicated Logs: Delivery, Determinism and Commit

- Autopsy of a Split-Brain Stale Write
- Delivered Is Not Processed: TCP Stops at the Kernel
- Safe Retries with Request Identifiers
- Deterministic State Machines
- Leader Appends and the Previous-Entry Check
- Commit Index: From Quorum Theory to Code
- Repair a Diverged Follower
- Persist Before You Reply
- Unaided Build: Static-Leader Replicated Store

### Leader Election, Partition Edge Cases and Capstone

- Replay the Split Brain with Terms as Fences
- Heartbeats and Randomized Election Timeouts
- One Durable Vote per Term
- The Up-to-Date Log Restriction
- The Old-Term Commit Trap
- Stale Reads and Client Redirection
- Deterministic Partition Testing
- Capstone I: Diagnose and Refactor an Unseen Backend
- Capstone II: Build the Replicated State Machine Unaided
