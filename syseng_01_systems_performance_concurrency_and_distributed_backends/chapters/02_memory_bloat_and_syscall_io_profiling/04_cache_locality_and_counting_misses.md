## Cache Locality and Counting Misses

### Advance Organizer

**Where you are.** You have profiled where memory is allocated and retained. This unit asks a different question: once data is in memory, how expensive is it to *read*?

**Refreshers.**

- **Latency ladder:** reading from the nearest cache takes about a nanosecond, while reading from DRAM (main memory) takes on the order of 100 nanoseconds.
- **On-CPU flamegraph:** `perf` samples running stacks, and a wider frame means more samples landed in that function or its callees.

**The problem.** A backend has a `/stats` endpoint that adds up `bytes_out` across 4 million sessions. It is slow, its thread shows 100% CPU, and the flamegraph has one wide frame, `sum_bytes`. The function is a single loop with one addition per session, so there seems to be nothing to remove.

The flamegraph tells you **where** the CPU time goes. This unit gives you tools to find out **why**.

> [!question] Entry Prediction  
> Two programs each add up the same 4,000,000 eight-byte numbers.
>
> - **Program A** reads each number from inside a 64-byte session record.
> - **Program B** reads them from a plain array that holds only those numbers.
>
> Both execute about the same number of instructions. Which is true?
>
> 1. They take about the same time, because the work is equal.
> 2. A is slightly slower, perhaps by a few percent.
> 3. A can be several times slower, while both show 100% CPU.
>
> Choose one and write down your reason.

> [!check]- Answer & Why  
> **3.** The processor does not fetch single numbers from DRAM. It fetches whole cache lines, assumed here to be 64 bytes. A must move about eight times as many lines as B to obtain the same numbers. While the core waits for them, the operating system still counts the thread as running.
>
> If you chose 1, you counted additions but not data movement. The exact slowdown depends on the machine.

### Concrete-to-Abstract Model

#### The grounded case

Here is the service's record. `_Static_assert` makes compilation fail if the size is not what we claim.

```c
struct session {            /* one record */
    uint64_t id;            /* bytes 0-7   */
    uint64_t bytes_out;     /* bytes 8-15: the only field the loop reads */
    char     user_agent[48];/* bytes 16-63 */
};
_Static_assert(sizeof(struct session) == 64, "one record per line");
```

**Data layout** means how you arrange values in memory: which ones sit next to each other. There are two basic arrangements here.

| Layout | C shape | What sits beside `bytes_out[i]` |
| --- | --- | --- |
| **Array of structs (AoS)** | `struct session s[N];` | Session `i`'s ID and user agent |
| **Struct of arrays (SoA)** | `uint64_t bytes_out[N];` plus other arrays | `bytes_out[i+1]`, `bytes_out[i+2]`, and so on |

#### Look at the bytes

In the picture, each long bar is one fetched line. Compare how much of each bar the loop reads.

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![Top: four cache lines, each with one of eight slots highlighted as used. Bottom: four cache lines with all eight slots highlighted.](Attachments/ch02_it04_v1.jpg)
*Four fetched lines yield 4 useful values in the array-of-structs layout and 32 in the struct-of-arrays layout.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

**Spatial locality** is the habit of using data that sits close to data you have just used. A loop with good spatial locality reads one value, then finds its next several values already in the cache because they arrived in the same line.

A second effect helps too. The **hardware prefetcher** is circuitry that notices a steady address pattern and fetches upcoming lines early. It can hide some waiting, but it cannot make unused bytes free: they still travel from DRAM and take up cache space.

#### The counting rule

For a front-to-back scan that reads one field per record:

$$
\text{lines fetched} \approx \frac{N \times \min(S, L)}{L}
$$

- $N$ is the number of records.
- $S$ is the record size in bytes, the distance from one record's field to the next.
- $L$ is the line size.

This assumes that the data is not already cached, the array starts on a line boundary, and the field does not cross two lines.

| Layout | $S$ | Lines per pass | Data moved per pass | Share used |
| --- | --- | --- | --- | --- |
| AoS | 64 | 4,000,000 | 256 MB | 8/64 = 12.5% |
| SoA | 8 | 500,000 | 32 MB | 100% |

#### How waiting becomes CPU time

A **cycle** is one tick of the processor's clock. A **stall** is time in which the core cannot make progress on an instruction because it is waiting, here for data.

```mermaid
flowchart TD
    A["Data layout + access order"] --> B["Useful bytes per fetched line"]
    B --> C["Number of lines to move"]
    C --> D["Core waits for data (stalls)"]
    D --> E["More cycles for the same instructions"]
    E --> F["Longer on-CPU time"]
    M["Cache-miss counters"] -. observe .-> C
    I["Instructions and cycles counters"] -. observe .-> E
```

#### Two counter readings

Processors have **hardware performance counters**, small built-in tallies of events. `perf stat` reads them for a whole program run.

- A **cache miss** is a request for a line that a particular cache level does not have, so it must come from farther away. **L1** is the smallest, fastest cache. The **last-level cache (LLC)** is the large one checked before DRAM.
- **Instructions per cycle (IPC)** is completed instructions divided by cycles. For similar instruction mixes on the same machine, lower IPC means more time spent not completing work.

**Invariant to carry:** a scan pays for the lines it moves, not only for the values it asks for.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the slow `/stats` loop

**Step 1. State what the profile proves.** `sum_bytes` is wide on the on-CPU flamegraph.  
*Why:* this isolates the hot path. It does not say whether those cycles are spent calculating or waiting.

**Step 2. State a hypothesis that could fail.** "The loop is slow because it uses only 8 of every 64 bytes fetched. Packing `bytes_out` together will cut misses and cycles while instructions stay about equal."  
*Why:* each part of that sentence can be measured.

**Step 3. Build a confirming experiment.** One program runs either layout.

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define N 4000000
#define PASSES 100

struct session { uint64_t id, bytes_out; char user_agent[48]; };
_Static_assert(sizeof(struct session) == 64, "one record per line");

__attribute__((noinline))
static uint64_t sum_aos(const struct session *s) {
    uint64_t t = 0;
    for (size_t i = 0; i < N; i++) t += s[i].bytes_out;
    return t;
}

__attribute__((noinline))
static uint64_t sum_soa(const uint64_t *b) {
    uint64_t t = 0;
    for (size_t i = 0; i < N; i++) t += b[i];
    return t;
}

int main(int argc, char **argv) {
    if (argc != 2) return 1;
    int soa = strcmp(argv[1], "soa") == 0;
    struct session *s = NULL;
    uint64_t *b = NULL;

    if (soa) {   /* aligned_alloc(64, ...) starts the array on a line boundary */
        b = aligned_alloc(64, N * sizeof *b);
        if (!b) return 1;
        for (size_t i = 0; i < N; i++) b[i] = i;
    } else {
        s = aligned_alloc(64, N * sizeof *s);
        if (!s) return 1;
        for (size_t i = 0; i < N; i++) s[i].bytes_out = i;
    }

    uint64_t total = 0;
    for (int p = 0; p < PASSES; p++) {
        total += soa ? sum_soa(b) : sum_aos(s);
        /* stops the compiler from reusing the previous pass's sum */
        __asm__ volatile("" : : : "memory");
    }
    printf("%llu\n", (unsigned long long)total);
    free(s);
    free(b);
    return 0;
}
```

*Why these choices:* 100 passes make the loop outweigh the setup. Both modes must print the same total, which checks that they did the same job.

**Step 4. Measure.**

```bash
gcc -O2 -g -fno-omit-frame-pointer -fno-tree-vectorize layout.c -o layout

EVENTS=cycles:u,instructions:u,L1-dcache-loads:u,L1-dcache-load-misses:u
perf stat -r 5 -e $EVENTS ./layout aos
perf stat -r 5 -e $EVENTS ./layout soa
```

- `-r 5` repeats the run five times and reports the average and variation.
- `:u` counts your program's own code, not the operating system's.
- `-fno-tree-vectorize` stops GCC from handling several values with one instruction, which keeps the instruction counts comparable. Packed data also makes that optimization easier, but it is a separate benefit.

**Step 5. Read the result.** These numbers are **illustrative**, chosen to show the expected shape. They are not a measurement.

| Counter | AoS | SoA | Meaning |
| --- | --- | --- | --- |
| instructions | 1.6 billion | 1.6 billion | Equal work requested |
| L1-dcache-loads | 400 million | 400 million | Equal values read |
| L1-dcache-load-misses | 400 million | 50 million | About 8× fewer lines |
| cycles | 7.2 billion | 0.9 billion | Far less waiting |
| IPC | 0.22 | 1.8 | Core completes work more steadily |

`[Inference]` Your miss ratio should be roughly 8 to 1, but what each event counts varies by processor. The cycle ratio need not match it.

A generic `cache-misses` event, often tied to the last-level cache, may be much lower than your line count because prefetched lines arrive before the loop asks. Virtual machines may also report events as `<not supported>`.

**Step 6. Decide.** Equal instructions reject "one version does more work." Fewer misses and cycles support the layout hypothesis. If misses and cycles had stayed similar, you would reject it and keep investigating.

**Step 7. Predict the service-level gain.** Suppose the scan is 60% of the request's total time and becomes 8× faster. By Amdahl's limit:

$$
\text{speedup} = \frac{1}{0.4 + 0.6/8} \approx 2.1
$$

Apply the change, then compare before-and-after profiles and latency percentiles under the same load.

#### Faded practice: the rate limiter

A cleanup loop sums `tokens` over 4,000,000 clients.

```c
struct client {
    uint32_t id;
    uint32_t tokens;      /* only field read */
    uint64_t last_seen;
    char     label[16];
};                        /* 32 bytes */
```

**Given:** the flamegraph shows the loop is hot. **Given:** the candidate fix is a separate `uint32_t tokens[N]` array.

> [!question] Complete the diagnosis  
> Using 64-byte lines:
>
> 1. What share of each line is useful before and after?
> 2. How many lines does one pass cover before and after?
> 3. Which counters should fall, and which should stay about equal?

> [!check]- Answer & Why
>
> 1. **Before:** a line holds two records, so it has $2 \times 4 = 8$ useful bytes, or 12.5%. **After:** it holds 16 token values, or 100%.
> 2. **Before:** $4{,}000{,}000 \times 32 / 64 = 2{,}000{,}000$ lines. **After:** $4{,}000{,}000 \times 4 / 64 = 250{,}000$ lines.
> 3. L1 load misses and cycles should fall, and IPC should rise. Instructions and loads should stay about equal if the compiler generates comparable loops.
>
> The packed array is 16 MB. On a processor with a large enough LLC, later passes may find it there and avoid DRAM. L1 misses can still occur because 16 MB is far larger than a typical L1.

#### Misconception repair 1: "Equal operation counts mean equal running time"

An operation count leaves out where each operand is. The two loops can execute nearly identical instructions while one moves eight times more data.

Layout is only half of it: **access order** matters too. Visit a large packed array in random order and you lose most spatial locality, even though the values are still neighbors in memory. The next value you ask for is usually in a different line.

#### Misconception repair 2: "100% CPU means the core is doing useful work"

CPU percentage says the thread occupied a core. It includes cycles stalled on memory. Your flamegraph samples include them too, so a wide frame may be mostly waiting.

This is still **on-CPU** time. The thread has not gone to sleep or been switched out, so an off-CPU profile will not reveal these stalls.

High IPC does not prove usefulness either. A loop that keeps checking an unchanged flag can complete many instructions and accomplish nothing. IPC is a clue to interpret alongside the code and the miss counts.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A teammate says: "`sum_bytes` is at 100% CPU, so only a faster addition or a faster processor can help." Give a causal correction and name the measurements that would test it.

> [!check]- Answer & Why  
> CPU occupancy includes memory stalls. In the AoS layout, each line supplies only one needed value, so the loop moves many unused bytes and may spend many cycles waiting.
>
> Test by changing only the layout and comparing instructions, cycles, IPC, and L1 load misses. Similar instructions with fewer misses and cycles support the explanation. Unchanged misses and cycles count against it.

> [!question] Apply it to a new service  
> A job server stores 2,000,000 records of 128 bytes each, aligned to line boundaries.
>
> - A **reaper** scans every record's 8-byte `deadline`.
> - A **dispatcher** looks up one random job and reads the whole record.
>
> You move `deadline` into its own array and keep the other fields in a record still padded to 128 bytes. Predict the effect on both paths. What would you measure before accepting the change?

> [!check]- Answer & Why  
> **Reaper:** before, it needs one of each record's two lines, or 2,000,000 lines. After, it needs $2{,}000{,}000 \times 8 / 64 = 250{,}000$ lines. Expect about 8× fewer line fetches, though prefetching and cache contents affect the measured ratio.
>
> **Dispatcher:** before, a whole record occupies two lines. After, it can need three: two for the record and one for the deadline. Separating fields hurts locality for code that uses them together.
>
> **Decision:** measure both paths, including counters, cycles, throughput, and latency percentiles under a realistic mix. Accept the change only if the reaper's gain matters more than the dispatcher's added cost. Padding is itself a choice to revisit, since it occupies cache space without holding useful data.

### Retention Anchors

**Core primitives**

- **Spatial locality:** nearby data gets used soon.
- **Data layout:** the arrangement that decides which values share a line.
- **Cache-miss counters:** evidence about requests a cache could not satisfy.
- **IPC:** instructions divided by cycles.

**Causal edges**

- More useful bytes per line → fewer lines to move → often fewer stalls.
- More stalls → more cycles for the same instructions → lower IPC and longer on-CPU time.
- Flamegraph finds the hot path → a layout hypothesis predicts counter changes → `perf stat` tests it → before-and-after profiles check the service.

**Boundary conditions**

- SoA helps scans that use a few fields across many records. AoS can be better when you use many fields of one record.
- Data that already fits in a fast cache may show a much smaller difference.
- Line size is often 64 bytes but not always. Check your machine.
- Miss count does not convert directly into time: prefetching and overlapping memory requests can hide part of the latency.
- Counter definitions differ across processors. Compare runs on the same machine with the same build settings.
