## Memory-Hierarchy Latency Orders of Magnitude

### Advance Organizer

A `/balance` endpoint reports p50 = 0.1 ms and p99 = 9 ms. The code is the same for every request, yet the slow tail takes 90 times longer than the middle.

In ch00.it01 you learned to **measure** latency and sort samples into percentiles. This unit teaches you to **predict** it, using a rough price for each place a program can wait.

| Question | Tool |
| --- | --- |
| How long did requests take? | Percentiles (ch00.it01) |
| How long *should* a step take? | Latency ladder (this unit) |
| Which step matters most? | Count × price |

**Time units:** 1 ms (millisecond) = 1,000 µs (microseconds) = 1,000,000 ns (nanoseconds).

> [!question] Entry Prediction  
> One thread runs this handler. The 10,000 list nodes are scattered across a large amount of memory and have not been used recently. Which line takes the longest?
>
> 
>
```c
for (node *n = history; n != NULL; n = n->next)  /* A: 10,000 nodes */
    total += n->amount;
check_fraud(total);          /* B: ask another machine, same datacenter */
read_profile_from_ssd(id);   /* C: one read from the drive, not in RAM  */
write(log_fd, record, 40);   /* D: append 40 bytes, no fsync            */
```

> [!check]- Answer & Why  
> **A, at about 1 ms.** Each node costs a trip to main memory (about 100 ns), and 10,000 × 100 ns = 1 ms.
>
> B is about 0.5 ms, C about 0.05 ms, and D only a few µs.
>
> One memory access is far cheaper than one network call. But **count matters as much as price**. If you picked B, you compared single operations instead of totals.

---

### Chunked Structure & Dual Coding

#### Chunk 1: The cache line

A **core** is the part of the processor that runs your instructions. A **cache** is a small, fast memory on the processor chip that keeps copies of recently used data. **DRAM** is what people usually call RAM: large, but much slower than cache.

Data does not move between DRAM and cache one byte at a time. It moves in fixed-size blocks called **cache lines**, commonly **64 bytes**. Some processors use other sizes, such as 128 bytes on Apple's M-series. On most Intel or AMD Linux machines, `getconf LEVEL1_DCACHE_LINESIZE` prints the size.

So if you read the single byte at address 1000, the whole block covering addresses 960–1023 comes along. Finding the data in a cache is a **hit**; not finding it is a **miss**.

```mermaid
flowchart LR
    A["Core reads 1 byte<br/>at address 1000"] --> B{"Line 960-1023<br/>in L1 cache?"}
    B -- "yes (hit)" --> E["Byte delivered"]
    B -- "no (miss)" --> C{"In L2 or L3<br/>cache?"}
    C -- "yes" --> F["Whole 64-byte line<br/>copied closer to core"]
    C -- "no" --> D["Fetch from DRAM"]
    D --> F
    F --> E
```

The payoff: after that first read, bytes 960–1023 are cheap to read while the line stays in cache.

#### Chunk 2: The ladder inside one machine

Processors have several caches, named L1, L2 and L3. Lower numbers are smaller, faster and closer to the core.

| Where the data is found | Rough time | If 1 ns were 1 second |
| --- | --- | --- |
| L1 cache (each core's own) | ~1 ns | 1 second |
| L2 cache (usually per core) | ~4 ns | 4 seconds |
| L3 cache (usually shared by cores) | ~10–40 ns | 10–40 seconds |
| DRAM | ~100 ns | almost 2 minutes |

Each figure is the total wait for data found at that level. These are planning values that vary by machine.

So memory accesses do **not** all cost the same. The same line of C can take 1 ns or 100 ns, depending on where the data is when it runs.

#### Chunk 3: The ladder beyond RAM

Three waits sit far below DRAM on the ladder:

- An **SSD read** fetches a small block (say 4 KB) from a solid-state drive.
- A **datacenter round trip** is a message to a nearby machine plus its reply.
- **`fsync`** asks the operating system to push a file's changes to the storage device, and waits until the device reports them stored.

| Operation | Rough time | If 1 ns were 1 second |
| --- | --- | --- |
| SSD read | tens of µs (plan: 50 µs) | about 14 hours |
| Datacenter round trip | under 1 ms (plan: 0.5 ms) | about 6 days |
| `fsync` | tens of µs to several ms; **measure it** | hours to weeks |

The "seconds" column is only a sense of scale. It breaks down if you picture one person doing one errand at a time, because real hardware can often have several waits in progress at once.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 285" width="100%" role="img" aria-label="Latency ladder on a logarithmic time axis (svg_diagram)" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Latency ladder on a logarithmic time axis (svg_diagram)</title>  
<text x="10" y="18" font-weight="bold">Latency ladder (svg_diagram): each gridline is 10× the one before</text>  
<g stroke="currentColor" stroke-opacity="0.2">  
<line x1="150" y1="32" x2="150" y2="252" /><line x1="230" y1="32" x2="230" y2="252" /><line x1="310" y1="32" x2="310" y2="252" /><line x1="390" y1="32" x2="390" y2="252" /><line x1="470" y1="32" x2="470" y2="252" /><line x1="550" y1="32" x2="550" y2="252" /><line x1="630" y1="32" x2="630" y2="252" /><line x1="710" y1="32" x2="710" y2="252" />  
</g>  
<g text-anchor="end">  
<text x="135" y="52">L1 cache</text><text x="135" y="78">L2 cache</text><text x="135" y="104">L3 cache</text><text x="135" y="130">DRAM</text><text x="135" y="168">SSD read</text><text x="135" y="194">DC round trip</text><text x="135" y="220">fsync</text>  
</g>  
<line x1="20" y1="145" x2="740" y2="145" stroke="currentColor" stroke-dasharray="3 4" stroke-opacity="0.6" />  
<circle cx="150" cy="48" r="6" fill="`#3b82f6`" /><text x="162" y="52">~1 ns</text>  
<circle cx="198" cy="74" r="6" fill="`#3b82f6`" /><text x="210" y="78">~4 ns</text>  
<rect x="230" y="94" width="48" height="12" rx="3" fill="`#3b82f6`" /><text x="286" y="104">10–40 ns</text>  
<circle cx="310" cy="126" r="6" fill="`#3b82f6`" /><text x="322" y="130">~100 ns</text>  
<rect x="494" y="158" width="56" height="12" rx="3" fill="`#f59e0b`" /><text x="486" y="168" text-anchor="end">20–100 µs</text>  
<rect x="550" y="184" width="56" height="12" rx="3" fill="`#f59e0b`" /><text x="614" y="194">0.1–0.5 ms</text>  
<rect x="494" y="210" width="216" height="12" rx="3" fill="`#ef4444`" fill-opacity="0.35" stroke="`#ef4444`" stroke-dasharray="5 3" /><text x="486" y="220" text-anchor="end">depends on device</text>  
<g text-anchor="middle">  
<text x="150" y="270">1 ns</text><text x="230" y="270">10 ns</text><text x="310" y="270">100 ns</text><text x="390" y="270">1 µs</text><text x="470" y="270">10 µs</text><text x="550" y="270">100 µs</text><text x="630" y="270">1 ms</text><text x="710" y="270">10 ms</text>  
</g>  
</svg>

Notice that the `fsync` bar overlaps both the SSD read and the round trip. You cannot rank it without knowing the device.

#### Worked Example 1: Count the lines

```c
struct account { int id; char name[56]; int balance; };  /* 64 bytes */
struct account accounts[1000000];

for (int i = 0; i < 1000000; i++)
    total += accounts[i].balance;    /* wants 4 bytes per account */
```

1. **Find the spacing.** Neighbouring balances are 64 bytes apart, so each one is on a different line.
2. **Count lines.** That is 1,000,000 lines.
3. **Count bytes moved.** 1,000,000 × 64 = 64 MB, to use only 4 MB of balances.
4. **Change the layout.** Put balances in their own `int balances[1000000]`. Now 16 balances share a line, giving 62,500 lines: **16 times fewer**.

The trade-off: if you usually need every field of one account, keeping the fields together is the better layout.

**Do not multiply these line counts by 100 ns.** When a program walks memory in order, the processor can fetch upcoming lines early and overlap the waits. The 100 ns price fits best when the next address is unknown until the current read finishes, as in a scattered linked list.

#### Worked Example 2: Price a slow request

A trace (a timed list of steps) from one constructed `POST /transfer` request:

```text
start     end       step
0.00 ms   0.80 ms   walk 8,000 scattered, unused list nodes
0.80 ms   1.30 ms   call fraud-check service, same datacenter
1.30 ms   5.30 ms   append log record, then fsync
```

1. **Price the walk.** 8,000 × 100 ns = 0.8 ms, which matches the trace.
2. **Price the call.** One round trip is about 0.5 ms, which also matches.
3. **Price the flush.** The trace shows 4 ms. That is within the `fsync` range for this measured device.
4. **Add.** Each step waits for the one before, so the total is 0.8 + 0.5 + 4 = 5.3 ms. (Steps running at the same time would not simply add.)
5. **Rank.** `fsync` is 4 / 5.3, about **75%** of the request.
6. **Judge the fix.** Removing the list walk completely saves only about 15%. A device that flushes faster has more to offer. Deleting the `fsync` would change what a success reply promises.

The general estimate, for steps done one after another, where $n_i$ is how many times step $i$ happens and $c_i$ is its price:

$$
T \approx \sum_i n_i \times c_i
$$

#### Your turn: faded example

> [!question] Fill in the blanks  
> A `GET /feed` request does these in order:
>
| Step | Count × price | Time |
| --- | --- | --- |
| Walk scattered, unused nodes | 30,000 × 100 ns | ____ |
| SSD reads, one after another | 2 × 50 µs | ____ |
| Call to another service | 1 × 0.5 ms | 0.5 ms |
>
> What is the total, which step dominates, and what is saved if the call becomes twice as fast?

> [!check]- Answer & Why  
> The walk takes **3 ms** and the reads take **0.1 ms**, for a total of **3.6 ms**.
>
> The **list walk** dominates at about 83%, because a small price is paid 30,000 times.
>
> Halving the call saves 0.25 ms, only about 7%. Speeding up a small part of the total cannot help much.

---

### Discriminative Contrast

| Confusable pair | First | Second |
| --- | --- | --- |
| **Bytes asked for** vs **bytes moved** | You read 1 byte | A miss moves a whole line, such as 64 bytes |
| **Unit price** vs **total bill** | One DRAM miss: ~100 ns | 10,000 in a row: ~1 ms |
| **`write()` returned** vs **`fsync` returned** | Data is usually just in the OS's holding area in RAM (the **page cache**). It survives your process crashing, but can be lost on power failure | The device has reported the data stored |
| **Waiting on DRAM** vs **waiting on SSD, network or `fsync`** | Thread stays **on-CPU**, with the core stalled | With ordinary blocking calls, thread goes **off-CPU** and another can run |

The last row matters when you read measurements: high on-CPU time does not prove the core is doing useful arithmetic. It may be waiting for memory.

---

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Rebuild the ladder  
> Without scrolling up, give a rough time for L1, DRAM, an SSD read, a datacenter round trip and `fsync`.

> [!check]- Answer & Why  
> L1 ~1 ns; DRAM ~100 ns; SSD read tens of µs; round trip under 1 ms; `fsync` from µs to ms depending on the device.
>
> The gaps matter more than the digits. DRAM is about 100 times L1, and an SSD read is hundreds of times DRAM.

> [!question] 2. Every byte, or every 64th?  
> A 1 MiB (1,048,576-byte) array starts on a line boundary and is not in cache. Loop X reads every byte. Loop Y reads one byte in every 64. With 64-byte lines, how many lines does each need?

> [!check]- Answer & Why  
> **Both need 16,384 lines** (1,048,576 / 64).
>
> Y touches 64 times fewer bytes but pulls in the same blocks. X does more instructions, so the loops need not take equal time, but Y will not be 64 times cheaper in memory traffic.

> [!question] 3. Which dominates?  
> A request does these in turn: 40,000 scattered, unused pointer hops; one round trip (0.5 ms); and one `fsync` measured at 30 µs on this device.

> [!check]- Answer & Why  
> **The pointer hops:** 40,000 × 100 ns = 4 ms, out of 4.53 ms total (about 88%).
>
> "Disk is slower than memory" compares single operations. This request does 40,000 of one and only one of the other.

> [!question] 4. Explain the tail  
> Of 100 requests, 95 find their data in RAM and take 5 µs. The other 5 take 5 ms because they wait on slow storage. What are p50 and p99? A teammate then says, "The average request is in RAM, so storage does not matter." What is wrong?

> [!check]- Answer & Why  
> Sort the 100 times. The 50th is **5 µs** (p50) and the 99th is **5 ms** (p99).
>
> The typical request is fast, but 5 in every 100 are 1,000 times slower. A rare step can set the tail while leaving the median untouched. This is one possible explanation for the opening `/balance` puzzle, which you would confirm by timing the individual steps.

> [!question] 5. A suspicious speed-up  
> After removing `fsync`, a service's p99 falls from 6 ms to 0.2 ms. Is it now doing the same job faster?

> [!check]- Answer & Why  
> **No.** It now replies before the device has reported the record stored. A power failure or operating system crash can lose records that clients were told had succeeded. The latency fell because a guarantee was removed.

---

### Retention Anchors

- **~1 ns:** L1. **~100 ns:** DRAM.
- **Tens of µs:** SSD read. **Under 1 ms:** datacenter round trip.
- **`fsync`:** µs to ms, so measure your device.
- **Ask for 1 byte, move a line** (commonly 64 bytes).
- **Count × price**, then add the steps that wait in turn.
- **In order ≠ scattered:** do not charge every line of an ordered scan a full 100 ns.
- **`write()` ≠ `fsync()`:** accepted by the OS is not the same as stored on the device.
