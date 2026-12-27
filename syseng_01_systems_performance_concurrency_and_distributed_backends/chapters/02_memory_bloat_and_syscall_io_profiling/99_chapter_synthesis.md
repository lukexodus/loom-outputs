## Chapter 2 Synthesis: Memory Bloat and Syscall I/O Profiling

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    LOAD["Offered load"] --> Q{"Offered rate above completed rate?"}
    Q -->|yes| QUEUE["Queue grows and retains bytes"]
    QUEUE --> RSS["RSS grows"]
    ALLOC["Live blocks, allocator overhead, free gaps"] --> RSS
    POOL["Fixed buffer pool"] -->|"caps buffer bytes"| ALLOC
    RSS -->|"limit reached and reclaim fails"| OOM["OOM kill with SIGKILL"]
    RSS -->|"less RAM left over"| PC["Smaller page cache"]
    PC --> MISS["More page-cache misses"]
    MISS --> WAIT["Threads sleep in off-CPU I/O wait"]
    LAYOUT["Data layout"] --> LINES["CPU cache misses"]
    LINES --> STALL["Stalls and lower IPC"]
    TINY["Many tiny syscalls"] --> KERN["On-CPU kernel time"]
    BATCH["Buffering and batching"] -->|"fewer calls"| TINY
    BATCH -->|"holds extra bytes"| ALLOC
    WAIT --> SLOW["Completed rate falls"]
    STALL --> SLOW
    KERN --> SLOW
    SLOW --> Q
```

Read the loop from the bottom: a slower service can build a queue, the queue uses memory, and less free memory can make the service slower still.

### Side-by-Side Discrimination Table

| Confusable pair | Use or suspect the first when | Use or suspect the second when | Failure if confused |
| --- | --- | --- | --- |
| **Virtual** vs **resident** memory | You are asking what addresses were promised | You are asking what occupies RAM | Panic over a large virtual size that costs little RAM |
| **Leak** vs **retained growth** | Blocks are unreachable and never freed | Blocks are reachable and keep piling up | Hunting for a missing `free` when a queue or cache needs a bound |
| **Allocator holding** vs **fragmentation** | Freed memory stays with the process for reuse | Free space is badly placed for reuse or return | Treating flat, reusable memory as continuing growth |
| **Live** vs **cumulative** bytes | "Who holds memory now?" | "Who requests the most?" | Blaming a busy site that frees everything |
| **CPU cache miss** vs **page-cache miss** | On-CPU code stalls while fetching data from further away, often RAM | A thread sleeps while the device supplies file data | Changing struct layout to fix a disk wait |
| **SoA** vs **AoS** | You scan a few fields across many records | You use many fields of one record | Making the common access path touch more lines |
| **Buffer pool** vs **I/O batching buffer** | You need a hard cap on buffer memory | You need fewer syscalls | Assuming batching limits memory, or pooling reduces calls |
| **Read-exact** vs **delimiter buffering** | The byte count is known | The message ends at a marker | Splitting or merging messages |
| `strace -c` vs `strace -c -w` | You want kernel CPU time per syscall | You want elapsed time, including waits | Missing the call the request sleeps in |
| **Summary** vs **per-call durations** (`-T`) | You want counts and totals | The tail is bad and averages look mild | Hiding a few very slow calls |
| `write` vs `fdatasync` success | The kernel only needs to have the data | The data must be on stable storage | Promising durability too early, or syncing needlessly often |

### Interleaved Practice Set

> [!question] Problem 1: The memory that stayed  
> A service idles at 150 MiB RSS with a 1 GiB limit. A burst takes RSS to 900 MiB. After the load stops, the queue drains and allocator in-use bytes return to about 160 MiB, but RSS stays at 870 MiB. A teammate sees that `buf_new` tops the **cumulative** allocation profile and says, "`buf_new` leaks. Add a `free`."
>
> 1. What does the evidence rule out?
> 2. What is the likely explanation?
> 3. What would you test next?

> [!check]- Answer & Why
>
> 1. A large leak or retained backlog from the burst is ruled out, because in-use bytes fell back to near their starting level. Cumulative bytes only show who **requested** the most, not who holds memory.
> 2. The allocator is holding freed memory. Fragmentation may contribute if small surviving blocks pin pages.
> 3. Repeat the same burst several times:
>    - If RSS levels off near 900 MiB, freed space is being reused. Check that the remaining headroom (about 124 MiB at the peak) is acceptable.
>    - If the peak climbs with each burst, compare live-bytes snapshots from the same process and examine where the free space sits.
>
> Calling `malloc_trim(0)` in a test run is a useful probe. A large RSS drop shows that the allocator had free pages it could return. It does not explain why the burst needed so much memory. Bounding the queue or using a fixed buffer pool limits the peak.

> [!question] Problem 2: Two hundred tiny writes  
> A request takes 1.0 ms. It sends 200 records of 20 bytes each, with one `write` per record. Assume each call costs 3 µs without tracing. A developer adds a 4 KiB buffer and flushes it at the end of the response like this:
>
> 
>
```c
write(fd, buf, used);
used = 0;
```
>
> 1. Predict the new request time, ignoring copy cost.
> 2. What is wrong with the flush?

> [!check]- Answer & Why
>
> 1. The old syscall time is 200 × 3 µs = 600 µs. The response is 4,000 bytes, so it fits in one buffer and needs ideally one call, about 3 µs. The new time is about 1,000 − 600 + 3 = **403 µs**. That is about 2.5× faster, not 200×, because only the syscall portion shrank.
> 2. `write` may accept only part of the buffer, or fail. Setting `used = 0` then silently drops bytes. Use a write-all loop (shown here for a blocking descriptor):
>
> 
>
```c
int write_all(int fd, const char *p, size_t n) {
    size_t done = 0;
    while (done < n) {
        ssize_t w = write(fd, p + done, n - done);
        if (w < 0) {
            if (errno == EINTR) continue;
            return -1;
        }
        done += (size_t)w;
    }
    return 0;
}
```
>
> Reset `used` only after success. On failure, handle the connection as broken or partly sent.

> [!question] Problem 3: The helpful cache that hurt  
> A team adds a 6 GiB in-process result cache on a 16 GiB host. Afterward, a different endpoint that reads files slows from 2 ms to 15 ms at p99. CPU use is low, and device reads per second rise sharply at the same request load. The on-CPU flamegraph shows nothing unusual.  
> Give the causal chain and one experiment that could disprove it.

> [!check]- Answer & Why  
> **Chain:** the program holds more memory → less RAM is available for the page cache → more file reads miss → threads sleep while the device works → latency rises. Extra device load can also add queueing.
>
> The on-CPU flamegraph samples running threads, so it leaves out the sleep. Use off-CPU stacks or timed syscalls.
>
> **Experiment:** shrink or disable the new cache and replay the same load, after a comparable warm-up. If device reads and p99 do **not** recover, the hypothesis is wrong or incomplete. This is not a leak claim: the cache may be working exactly as designed and still cost too much.

> [!question] Problem 4: One field out of eight  
> A hot loop sums one 8-byte field across 1,000,000 records. Each record is 64 bytes, records are aligned to 64-byte cache lines, and the data is much larger than the cache.
>
> 1. How many lines hold the scanned data in AoS form, and how many if that field is stored in its own array?
> 2. Does this predict an 8× faster service? Does it reduce total record memory?

> [!check]- Answer & Why
>
> 1. AoS spans 64,000,000 bytes, or **1,000,000 lines**. The separate field array is 8,000,000 bytes, or **125,000 lines**, assuming it is also line-aligned.
> 2. Neither follows. Eight times fewer lines is not eight times less time, since prefetching, overlapping memory requests and other work all matter. The other seven fields still exist, so total data stays about 64 MB.
>
> Test with `perf stat` on the same machine and build settings: expect fewer cache misses and higher IPC if stalls mattered. Check instruction counts too, because a new layout can change what the compiler generates. Then confirm the service's latency under the same load.

### Novel Transfer Challenge

> [!question] The orchard gateway  
> A small gateway receives sensor readings over TCP and records them in a file. It runs with a 512 MiB memory limit and uses 112 MiB at baseline.
>
> - During a burst, **2,000 lines per second** arrive.
> - One worker does `write` then `fdatasync` for **each line**. Each `fdatasync` takes 2 ms.
> - Each waiting line sits in its own **16 KiB** buffer, although lines are about 200 bytes. The queue has no limit.
> - The receiver treats every `recv` result as exactly one line, and some stored lines are split or merged.
> - The process dies during long bursts.
>
> A teammate proposes raising the limit and deleting `fdatasync`.
>
> 1. Estimate the time until the OOM kill.
> 2. Explain the causal chain.
> 3. Design a fix that keeps durability.
> 4. State how you would verify it.

> [!check]- Answer & Why  
> **1. Time to failure**  
> The worker completes at most 1 / 0.002 s = 500 lines per second. The queue grows by 2,000 − 500 = 1,500 lines per second. That is 1,500 × 16 KiB ≈ 23.4 MiB per second. With 400 MiB of headroom, the kill comes after about **17 seconds**, ignoring other overhead.
>
> **2. Causal chain**  
> One sync per line → off-CPU wait caps the completed rate → arrivals exceed completions → the queue retains large buffers → RSS grows → OOM kill. The split lines are a **separate bug**: TCP preserves byte order, not message boundaries.
>
> **3. Fix**
>
> - **Framing:** append received bytes to a buffer, extract complete lines, keep the leftover and reject lines over a size limit.
> - **Group commit:** collect up to 100 lines or wait at most 50 ms, `write_all` the batch, then call `fdatasync` once. At 2,000 lines per second, that is about 20 syncs per second. If each still takes about 2 ms, syncing uses about 40 ms per second.
> - **Bounded memory:** use a fixed pool, for example 1,000 buffers of 16 KiB (about 15.6 MiB), with each queued line in one buffer. When none are free, stop reading from the socket so TCP flow control slows the sender. Return every buffer on every path.
> - **Honest acknowledgement:** if the protocol has acknowledgements, send them only after `fdatasync` succeeds. Handle write and sync errors as failures.
>
> Raising the limit only delays the kill while the rates stay unequal. Deleting `fdatasync` changes the durability promise. The price of batching is up to 50 ms of added waiting before the sync, and unsynced lines can still be lost in a crash.
>
> **4. Verification**  
> Replay the same burst, for longer than 17 seconds. Check that completed rate matches offered rate, queue depth and RSS level off, sync calls drop from a ceiling of 500 per second to about 20, no lines are split or merged, and the queue drains when load stops. Also measure batch sync time, because the 2 ms figure was measured with single lines.

**Next Steps**

- Redo Problems 1 and 3 from memory, writing the evidence that eliminates each rejected cause.
- Practice the habit on one of your own programs: predict a syscall count or memory level, measure it, then explain any gap.
- Carry this into Chapter 3 on lock contention, where an off-CPU stack may point to a lock instead of a device.
