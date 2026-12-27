---
deck: Learning::syseng_01_systems_performance_concurrency_and_distributed_backends
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Virtual vs Resident] A service allocates 1 GiB but writes to only 10 MiB of this fresh region. Why might RSS rise by only about 10 MiB?
A: Pages generally become resident on first touch, not when their addresses are promised.
Extra: Virtual size alone is therefore poor evidence of RAM pressure. Page granularity and allocator behavior affect the exact rise.

---

Q: [Ch02 / Leak vs Retained Growth] An unbounded cache keeps every response reachable and never evicts. Is this a leak or retained growth?
A: Retained growth: the blocks are unfreed, reachable and accumulating.
Extra: A leak is unreachable, so it calls for a missing release path. Retention calls for a lifetime or size policy.

---

Q: [Ch02 / Retention vs Allocator Holding] After load stops, allocator in-use bytes fall sharply but RSS stays high. What is the leading explanation?
A: The allocator is holding freed memory that it has not returned to the kernel.
Extra: `free` makes memory reusable by the process. It does not promise a drop in RSS.

---

Q: [Ch02 / Overload Growth] A service receives 500 requests/s, completes 450/s and holds 16 KiB per queued request. With 240 MiB of headroom, about how long until the limit if queued requests are the only growth?
A: About 307 seconds, or roughly 5 minutes.
Extra: The backlog grows by 50 requests/s × 16 KiB = 800 KiB/s. Adding headroom only delays the failure.

---

Q: [Ch02 / OOM Evidence] A process in a cgroup v2 ends with `SIGKILL`. What cgroup evidence helps confirm that it was an OOM kill?
A: An increase in the `oom_kill` count in `memory.events`.
Extra: `SIGKILL` has other senders. Also check the kernel log and whether the pressure was at `memory.max` or machine-wide.

---

Q: [Ch02 / Snapshot Diff] Why can the largest site in one heap snapshot be the wrong suspect for continuing memory growth?
A: It may be large but stable. Growth is shown by the change in live bytes between snapshots.
Extra: A startup table can dominate every snapshot while adding nothing over time.

---

Q: [Ch02 / Live vs Cumulative Bytes] A site has requested 2 GiB in total but has only 1 MiB live. What problem does it point to: current memory footprint or allocation churn?
A: Allocation churn.
Extra: Cumulative bytes show who requests the most. Live bytes show who holds memory now.

---

Q: [Ch02 / Interval Accounting] Between snapshots, a site allocates 80 MiB and 65 MiB of its blocks are freed, including some older ones. What is its live-byte change?
A: +15 MiB.
Extra: Live change = bytes allocated in the interval − bytes of that site's blocks freed in the interval.

---

Q: [Ch02 / Profile Columns] In a `pprof` table, why must the `cum` column not be read as cumulative allocated bytes?
A: `cum` includes a function and its callees. It does not say whether the metric is live or all-time allocation.
Extra: The selected sample type, such as `inuse_space` or `alloc_space`, determines what is being counted.

---

Q: [Ch02 / Snapshot Validity] The service restarts between heap snapshot A and snapshot B. Why is B − A not a growth measurement?
A: The snapshots describe different processes with different heaps and histories.
Extra: Take both snapshots from the same running process.

---

Q: [Ch02 / Shared Allocation Helpers] A generic `copy_string` helper tops the live-byte profile. What should you inspect next?
A: Its caller chains, to find which paths request the retained bytes.
Extra: The requester may hand the block to a cache or queue, so then check who still holds it.

---

Q: [Ch02 / Allocator Overhead] On 64-bit glibc, `malloc(25)` typically uses a 48-byte chunk. What is the allocator overhead?
A: 23 bytes.
Extra: Overhead is chunk size minus requested size, caused here by the header and alignment rounding.

---

Q: [Ch02 / Fragmentation] Why can the heap grow even when its total free bytes exceed the new request?
A: The free bytes are split into gaps, and none may be large enough.
Extra: Smaller requests can still reuse those gaps, so fragmentation need not cause endless growth.

---

Q: [Ch02 / Pinned Pages] Why can freeing most objects on mixed-lifetime pages fail to make those pages returnable?
A: A few long-lived blocks pin the pages, and ordinary C allocation cannot move them.
Extra: Grouping objects by lifetime can let whole regions become free together.

---

Q: [Ch02 / Bounded Buffer Pool] Why does adding a `malloc` fallback to an exhausted fixed-capacity pool defeat its memory bound?
A: Overload can then create buffers beyond the pool's capacity.
Extra: Refusal enforces the bound, though only for pooled buffers, not contexts or queues.

---

Q: [Ch02 / Lost Pool Buffers] A fixed pool's RSS stays flat, but rejections slowly rise under the same load. Which pool bug should you suspect?
A: A code path is missing `pool_put`.
Extra: Each lost buffer reduces usable capacity without increasing the slab's size.

---

Q: [Ch02 / SoA vs AoS] A hot loop reads one 8-byte field from millions of 128-byte records. Which layout is likely better: SoA or AoS?
A: SoA.
Extra: It packs useful fields together. AoS can be better when most fields of one record are used together.

---

Q: [Ch02 / Stalls and IPC] Why can memory stalls lower IPC while raising on-CPU time?
A: The same instructions take more cycles while the CPU waits for data.
Extra: These stalls occur while the thread is scheduled, so they are not off-CPU I/O waits.

---

Q: [Ch02 / Counter Interpretation] A layout change cuts cache misses by 75%, but runtime falls only 10%. Why is this possible?
A: Misses do not translate one-for-one into runtime.
Extra: Prefetching and overlapping requests hide latency, and other work limits the total gain.

---

Q: [Ch02 / Wall-Clock Tracing] Latency is high while CPU is idle. Why use `strace -c -w` rather than only `strace -c`?
A: `-w` summarizes wall-clock syscall latency, including waiting. Plain `-c` reports kernel CPU time.
Extra: Use `-f` to follow threads and inspect individual durations when the tail matters.

---

Q: [Ch02 / Syscall Time Budget] A request makes 200 calls to one syscall with a mean duration of 5 µs. How much time per request does this represent?
A: 1 ms.
Extra: Calls per request × mean duration. Compare it with the latency gap, using an untraced baseline because tracing adds cost.

---

Q: [Ch02 / Diagnostic vs Safe Fix] Removing `fdatasync` makes requests much faster. Why is removal not automatically a valid fix?
A: It weakens the durability guarantee.
Extra: The experiment confirms a source of latency, not that the service can safely stop waiting for stable storage.

---

Q: [Ch02 / Read Exact] You need 4,096 bytes into `p`, but the first `read` returns 1,500. What address and length should the next call use?
A: Address `p + 1500` and length `2596`.
Extra: Keep looping until complete, handling EOF and errors such as `EINTR` separately.

---

Q: [Ch02 / Stream Framing] One TCP `recv` contains a complete line plus part of the next. What should happen to the extra bytes?
A: Keep them in the buffer for the next extraction.
Extra: TCP preserves byte order, not message boundaries. The buffer also needs a size limit.

---

Q: [Ch02 / Batching Prediction] You send 1,000,000 available bytes through a 64 KiB buffer. What is the minimum expected number of buffer flushes?
A: 16.
Extra: ceil(1,000,000 / 65,536) = 16. Early deadlines or partial writes can require more calls.

---

Q: [Ch02 / Batching Speedup] Syscalls account for 20% of wall time, and batching makes that portion 625× faster. About how much faster is the whole request?
A: About 1.25×.
Extra: New time = 0.8 + 0.2/625 of the original. The unchanged 80% limits the gain.

---

Q: [Ch02 / Flush Deadline] Why does a batching buffer need a time deadline as well as a size threshold?
A: At low traffic, data could otherwise wait too long for the buffer to fill.
Extra: Also flush at the end of a response so its final partial batch is sent.

---

Q: [Ch02 / Delivery vs Processing] Why does a successful `write_all` to a socket not prove that the peer processed the request?
A: It shows only that the local kernel accepted all the bytes.
Extra: You need an application reply sent after processing.

---

Q: [Ch02 / Write vs Durability] What stronger guarantee does successful `fdatasync` add after a buffered file `write` returns?
A: The written data has reached stable storage, not just the kernel's copy.
Extra: This relies on the storage stack honoring flushes. A newly created file's directory entry may also need syncing.

---

Q: [Ch02 / Page-Cache Benchmarking] Why can a second read of the same file greatly overstate device read speed?
A: It may be served from the page cache in RAM.
Extra: Verify whether the run caused device reads before attributing its speed to storage.

---

Q: [Ch02 / Memory Pressure and I/O] Why can growth in program memory make file reads slower without changing the read code or device?
A: It can leave less RAM for page cache, causing more misses.
Extra: The time appears in I/O while the cause starts in memory use, possibly in another process.

---

Q: [Ch02 / Long Syscalls] A syscall takes 20 ms. What must you determine before calling it I/O wait?
A: Whether the time was on-CPU or off-CPU, and what any sleeping stack was waiting for.
Extra: A long syscall may be doing kernel CPU work or waiting on something other than I/O, such as a lock.

---

Q: [Ch02 / Device Queueing] Reads take 10 ms from submission to completion, but device service takes 1 ms. Where is the other time likely spent?
A: Waiting in a queue.
Extra: Observed time = waiting + service, so a busy queue can raise latency without slower service.

---

Q: [Ch02 / Miss Count vs Device Latency] At the same load, device reads per request rise while time per device read stays unchanged. What should you investigate first?
A: Increased page-cache misses, including what is consuming RAM.
Extra: A changed access pattern or working set can also increase misses.

---

Q: [Ch02 / High CPU Attribution] A service has high CPU and many syscalls. What split tells you whether to focus first on application computation or kernel work?
A: User-space CPU time versus system CPU time.
Extra: Then profile the dominant side. A high syscall count alone does not show that syscalls dominate.

---

Q: [Ch02 / Multiple Causes] A fix removes its predicted syscall overhead, but most of the latency gap remains. What should you conclude?
A: The fix addressed one cause, and another cause remains.
Extra: Record what changed and continue through the evidence table instead of rejecting a successful partial fix.

---

Q: [Ch02 / Fair Comparison] Why is a drop in RSS after a fix inconclusive if the second run received less traffic?
A: Lower load alone could explain the drop.
Extra: Compare before and after at the same load and over comparable durations.
