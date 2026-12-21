## Unaided Memory Diagnosis

Answer from memory before reading on. A miss shows which earlier unit to revisit.

> [!question] Recall 1 (ch04.it01)  
> What separates a minor page fault from a major one?

> [!check]- Answer & Why  
> A **minor** fault is resolved without reading from storage, for example by giving a new zero-filled frame or mapping a page already in RAM. A **major** fault must read from storage first. The difference matters because storage is far slower than RAM.

> [!question] Recall 2 (ch04.it02)  
> Parent and child share one frame after `fork`. The child writes to it. What happens?

> [!check]- Answer & Why  
> The page is write-protected, so the write faults. The kernel copies the frame, maps the copy writable for the child, and lowers the old frame's reference count. The copy happens only on a write, which is why `fork` itself is cheap.

> [!question] Recall 3 (ch04.it04)  
> Two processes have working sets of 3 GiB and 4 GiB, and 6 GiB of RAM is available to them. What follows?

> [!check]- Answer & Why  
> Demand (7 GiB) exceeds supply (6 GiB). Each process evicts pages that it or the other needs again soon, so both spend their time waiting on refills. CPU utilization can **fall** because runnable work is replaced by blocked threads.

---

### Advance Organizer

**Unit 32/61: reading memory evidence.** You know the mechanisms: demand paging, copy-on-write (COW), eviction and thrashing. This unit solves the reverse problem: given only measurements, which mechanism is running?

**Refreshers**

- **ch01.it05, First Kernel Traces:** a trace is a timestamped record of individual kernel events.
- **ch04.it02, fork and Copy-on-Write:** parent and child share frames until one of them writes.
- **ch04.it04, Working Sets and Thrashing:** when actively used pages do not fit in RAM, paging displaces useful work.

**Words you need first**

| Term | Plain meaning |
| --- | --- |
| `/proc` | Text files that the kernel generates to report its own state |
| Virtual size (`VmSize`) | Total address ranges the process has mapped |
| Resident set size (RSS, `VmRSS`) | How much of the process is in RAM now |
| Anonymous memory | Memory with no file behind it, such as heap and stack |
| Reclaim | The kernel taking frames back so they can be reused |
| Gauge | A current level, which can rise or fall (`MemFree`) |
| Counter | A running total since boot, which only rises (`pgfault`) |

The `kB` shown in `/proc` means KiB (1024 bytes). This unit assumes 4 KiB pages.

> [!question] Entry Prediction  
> A process has a virtual size of 20 GiB and an RSS of 300 MiB. The machine shows only 2% of RAM free. Commit to one verdict and give your reason: **leak**, **memory pressure**, **both**, or **cannot tell**.

> [!check]- Answer & Why  
> **Cannot tell.** Virtual size counts mapped ranges, including pages never touched. Free RAM excludes file cache that the kernel can often take back. Neither number shows change over time or any delay suffered by a task.

---

### Concrete-to-Abstract Model

#### Case: the server with "no memory left"

```text
$ cat /proc/meminfo        (selected lines)
MemTotal:        8000000 kB
MemFree:          210000 kB
MemAvailable:    5100000 kB
Cached:          5200000 kB
SwapTotal:       2000000 kB
SwapFree:        2000000 kB
```

Only 2.6% of RAM is free. But `MemAvailable`, the kernel's estimate of what new work could get without swapping, is about 64%.

Much of the difference is the **page cache**: file data kept in RAM because unused RAM helps nobody. Not all of `Cached` can be dropped cheaply (shared memory is counted there too), so read `MemAvailable` instead of adding numbers yourself.

#### New idea 1: fault and reclaim rates

`/proc/vmstat` holds counters. One reading says how much has happened **since boot**. Two readings give a rate:

$$
\text{rate} = \frac{c_2 - c_1}{t_2 - t_1}
$$

Here are two readings, 10 seconds apart, from a slow machine Y:

| Counter | t = 0 s | t = 10 s | Rate |
| --- | --- | --- | --- |
| `pgfault` (all faults) | 88,410,000 | 88,471,000 | 6,100/s |
| `pgmajfault` (major faults) | 902,000 | 916,000 | 1,400/s |
| `pswpin` (pages read from swap) | 1,310,000 | 1,332,000 | 2,200/s |
| `pswpout` (pages written to swap) | 1,655,000 | 1,681,000 | 2,600/s |

Compare it with a healthy machine X over the same interval:

| Measure (per 10 s unless noted) | X | Y |
| --- | --- | --- |
| Δ `pgfault` | 52,000 | 61,000 |
| Δ `pgmajfault` | 20 | 14,000 |
| Δ `pswpin` / `pswpout` | 0 / 0 | 22,000 / 26,000 |
| Δ `pgsteal_kswapd` | 3,000 | 16,000 |
| Δ `pgsteal_direct` | 0 | 18,000 |
| Δ `workingset_refault_anon` | 0 | 20,000 |
| `MemAvailable` (current) | 5,100,000 kB | 150,000 kB |

- `pgsteal_kswapd` counts pages reclaimed by `kswapd`, a background kernel thread.
- `pgsteal_direct` counts pages reclaimed by a thread that was asking for memory and had to do the work itself, so it was delayed.
- A **refault** is an evicted page being needed again.

The total fault rates are similar. The major fault rates differ by a factor of 700. If each swap read took 5 ms (a slow disk), Y would add this much waiting every second, spread across its threads:

$$
1400 \times 5\text{ ms} = 7\text{ s}
$$

#### The same story in `vmstat`

`vmstat 10` prints a sample every 10 seconds. Its `si` and `so` columns are swap-in and swap-out in KiB per second.

```text
$ vmstat 10     (machine Y, columns abridged)
 r  b    swpd    free   si     so   us sy id wa
 1  0   10240  412000    0      1    6  2 91  1   <- first line: since boot
 1  9 1843200  131000 8800  10400    4  9 12 75
```

The second line agrees with the table: 2,200 pages/s × 4 KiB = 8,800 KiB/s. Nine threads are blocked (`b`), and the CPU spends 75% of its time idle waiting for I/O (`wa`).

**Trap:** the rate columns of the first line are averages since boot. They do not describe the present.

#### New idea 2: pressure stall information (PSI)

Rates count events. **PSI** measures the cost: the share of time that tasks were stalled because memory was short.

- `some`: at least one task was stalled.
- `full`: all non-idle tasks were stalled at once, so no useful work ran.

Picture a 10-second window with only two non-idle tasks (`#` = stalled):

```text
second:   0 1 2 3 4 5 6 7 8 9
task A:   # # # # # # . . . .
task B:   . . . . # # # # . .
some:     # # # # # # # # . .   -> 8 s of 10 = 80%
full:     . . . . # # . . . .   -> 2 s of 10 = 20%
```

The real file looks like this on machine Y:

```text
$ cat /proc/pressure/memory
some avg10=78.00 avg60=71.20 avg300=40.10 total=190442110
full avg10=55.00 avg60=49.80 avg300=27.30 total=121008734
```

`avg10`, `avg60` and `avg300` are running percentages weighted toward roughly the last 10, 60 and 300 seconds. `total` is a counter of stalled microseconds. On machine X, `full avg10` is 0.00.

#### Structure

```mermaid
flowchart TD
    A["Samples over a known interval"] --> B{"Refaults or swap-in high, AND PSI full high, AND sustained?"}
    B -- yes --> T["Thrashing"]
    B -- no --> C{"Anonymous memory in use, RAM plus swap, rising?"}
    C -- no --> N["Normal paging"]
    C -- yes --> D{"Follows a fork, with Shared turning into Private?"}
    D -- yes --> W["COW growth"]
    D -- no --> E{"Keeps rising under steady load over a long period?"}
    E -- yes --> L["Leak suspected"]
    E -- no --> G["Warm-up: keep watching"]
```

Patterns can coexist: a leak or COW growth can push a machine into thrashing.

#### Invariant

A memory diagnosis needs three kinds of evidence:

1. **Level:** how much is there now (`MemAvailable`, RSS)?
2. **Change:** how fast is it moving, over a known interval?
3. **Cost:** are tasks being delayed (PSI)?

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: COW growth

A server holds 2 GiB of anonymous data in RAM. It forks a child to save a snapshot to disk, while the parent keeps serving writes.

`/proc/PID/smaps_rollup` totals a process's resident memory. **Shared** means another process maps the same frame. **Private** means only this one does. **Dirty** here means the contents have been written.

| Parent and system (kB) | t = 0 s | t = 10 s | t = 20 s |
| --- | --- | --- | --- |
| `Rss` | 2,097,152 | 2,097,152 | 2,097,152 |
| `Shared_Dirty` | 2,097,152 | 1,572,864 | 1,048,576 |
| `Private_Dirty` | 0 | 524,288 | 1,048,576 |
| `MemAvailable` | 3,000,000 | 2,475,712 | 1,951,424 |

A simplified fault trace line from the same period:

```text
server-3001 [002] 901.000412: page_fault_user: address=0x7f20c0004000 error_code=0x7
```

**Step 1: read the fault.** `0x7` is binary `111`: the page was present, the access was a write, and it came from user mode. A write to a present page was refused, which fits COW. (An illegal write can look the same, but it would end in `SIGSEGV`.)

**Step 2: check the parent's level.** RSS is flat. The parent is not using more addresses.

**Step 3: check what changed inside it.** 524,288 kB moved from Shared to Private in each interval. The parent now maps new copies, while the child keeps the old frames.

**Step 4: convert to a rate.**

$$
\frac{524288 \text{ kB} / 4 \text{ kB}}{10 \text{ s}} \approx 13107 \text{ copies per second}
$$

**Step 5: cross-check the system.** `MemAvailable` falls by the same 524,288 kB per interval. The copies explain the whole drop.

**Step 6: bound it.** At t = 20 s, only 1,048,576 kB remains shared. Even if all of it is copied, about 902,848 kB stays available, assuming nothing else changes.

**Verdict:** COW growth. It is limited by the size of the shared writable data, and the sharing ends when the child finishes and exits.

#### Faded example: you finish it

A worker process runs under a **steady** request rate. It never forks. These values come from `/proc/PID/status`:

| Time | `VmSize` (kB) | `RssAnon` (kB) | `VmSwap` (kB) |
| --- | --- | --- | --- |
| 0 min | 1,200,000 | 400,000 | 0 |
| 10 min | 1,800,000 | 1,000,000 | 0 |
| 20 min | 2,400,000 | 1,600,000 | 0 |
| 30 min | 3,000,000 | 1,900,000 | 300,000 |

During the last interval, `vmstat` shows `si` near 0 and `so` averaging 500 KiB/s. PSI `full avg10` is 0.00.

> [!question] Faded Step A  
> Has growth slowed in the last interval? Compute the average growth rate over 30 minutes, then classify the behavior and say whether it is thrashing.

> [!check]- Answer & Why  
> Growth has **not** slowed. Add `RssAnon` and `VmSwap`: 400,000 → 1,000,000 → 1,600,000 → 2,200,000 kB.
>
> $$
> \frac{2200000 - 400000}{1800 \text{ s}} = 1000 \text{ kB/s}
> $$
>
> Steady growth under steady load suggests a **leak**. It is not thrashing: pages go out (`so`), almost none come back (`si`), and no stall appears. The swapped pages are evidently not being used. A still longer series, or the program's own design, would be needed to rule out a large cache that has not yet reached its limit.

#### New idea 3: the OOM-killer report

When the kernel cannot free enough memory to satisfy a request, the **out-of-memory (OOM) killer** ends a process and logs why. This happened later on the same machine (abridged; layout varies by kernel version):

```text
[52811.204] nginx invoked oom-killer: gfp_mask=..., order=0, oom_score_adj=0
[52811.206] Free swap  = 0kB
[52811.206] Total swap = 2097148kB
[52811.207] Tasks state (memory values in pages):
[52811.207] [ pid ] total_vm     rss  pgtables_bytes swapents oom_score_adj name
[52811.207] [  812]    14000    2100           98304      300             0 nginx
[52811.207] [ 1440]  2020000 1300000        14942208   520000             0 report-worker
[52811.207] [ 1502]  2400000   90000          983040     1000             0 db-server
[52811.210] Out of memory: Killed process 1440 (report-worker) total-vm:8080000kB,
            anon-rss:5199000kB, file-rss:1000kB, shmem-rss:0kB ... oom_score_adj:0
```

Read it in this order:

| Line or field | What it tells you |
| --- | --- |
| `invoked oom-killer` | Whose request could not be met |
| `order=0` | The request was for a single page |
| `Free swap = 0kB` | Swap could take nothing more |
| `rss`, `swapents` | Pages in RAM and in swap, per task |
| `oom_score_adj` | A bias on victim choice (-1000 means never pick) |
| `Killed process` | The victim |

> [!question] Faded Step B  
> Why did `nginx` appear first but `report-worker` die? Why was `db-server`, with the largest `total_vm`, spared?

> [!check]- Answer & Why  
> `nginx` only happened to make the request that could not be met. The victim is chosen mainly by memory actually held: RAM pages, swapped pages and page tables, adjusted by `oom_score_adj`. `report-worker` holds about 1.82 million pages in RAM and swap. `db-server` holds about 91,000, despite its larger virtual size.

#### Misconception repair 1: "large virtual size proves a leak"

Run this and test the claim yourself.

```c
#include <stdio.h>
#include <sys/mman.h>
#include <unistd.h>

int main(void) {
    size_t len = 1UL << 30;                       /* 1 GiB */
    char *p = mmap(NULL, len, PROT_READ | PROT_WRITE,
                   MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (p == MAP_FAILED) { perror("mmap"); return 1; }

    printf("pid %d: mapped, press Enter\n", (int)getpid());
    getchar();                                    /* sample 1 */

    for (size_t i = 0; i < len / 4; i += 4096)    /* touch 256 MiB */
        p[i] = 1;

    printf("touched, press Enter\n");
    getchar();                                    /* sample 2 */
    return 0;
}
```

Compile with `gcc -Wall -Wextra vm.c -o vm`. At each pause, run these in a second terminal:

```bash
grep -E 'VmSize|VmRSS' /proc/PID/status
ps -o min_flt,maj_flt -p PID
```

> [!question] Predict before running  
> How do `VmSize`, `VmRSS` and the fault counts differ between the two pauses?

> [!check]- Answer & Why  
> `VmSize` already includes the full 1 GiB at sample 1 and barely changes. `VmRSS` rises by about 262,144 kB at sample 2. `mmap` only records a range, and frames arrive on first touch. Minor faults rise by up to about 65,536, one per touched page. The count can be far lower if the kernel uses huge pages (much larger pages). Major faults should show little or no change.

A large virtual size shows **reserved addresses**. A leak claim needs memory that is actually used (RAM plus swap) to keep growing without being released.

#### Misconception repair 2: "little free memory proves pressure"

The first case had 2.6% free, 64% available and no swap traffic. Unused RAM being scarce is normal, and background reclaim of old cache is normal too. Look for low `MemAvailable` **together with** refaults and stall time.

**Where the models stop working**

- One reading of a counter cannot show a rate.
- One reading of a gauge cannot show growth. PSI's `avg` fields are an exception only in that the kernel has already averaged over time for you.
- Machine-wide figures can look healthy while one limited group of processes (a cgroup) is short of its own memory allowance.

---

### Exit Check (Production & Transfer)

Close the unit above and answer unaided.

> [!question] Check 1: causal explanation  
> Machine P has 100,000 minor faults/s. Machine Q has 1,000 major faults/s. Assume 1 µs per minor fault and 5 ms per major fault. Which loses more time, and why does the total fault count mislead?

> [!check]- Answer & Why  
> P: $100000 \times 1\,\mu s = 0.1$ s of fault handling per second.  
> Q: $1000 \times 5\,\text{ms} = 5$ s of waiting per second, summed over threads.
>
> Q loses 50 times more, with 100 times fewer faults. A minor fault needs no storage read, while a major fault blocks the thread until storage responds. The times are assumed values, and faster storage narrows the gap.

> [!question] Check 2: transfer  
> One 8 GiB machine, **swap disabled**, at two times:
>
| Evidence | 02:00 | 14:00 |
| --- | --- | --- |
| `MemFree` | 90,000 kB | 80,000 kB |
| `MemAvailable` | 6,100,000 kB | 90,000 kB |
| Pages reclaimed per second | 130,000 | 9,000 |
| Major faults per second | 3 | 900 |
| File refaults per second | 20 | 4,000 |
| `si` / `so` | 0 / 0 | 0 / 0 |
| PSI `full avg10` | 0.10 | 40.00 |
>
> A backup job reads a 30 GiB file at 02:00. Classify both times. Explain the zero `si` and `so` at 14:00.

> [!check]- Answer & Why  
> **02:00 is normal cache turnover.** Reclaim is heavy because the backup streams new file data through RAM, discarding old data. Plenty remains available, refaults are rare and nothing stalls.
>
> **14:00 is thrashing on file-backed pages.** Program code and mapped files are being discarded and then read again. `si` and `so` count only swap traffic. File pages return to their files (clean ones are simply dropped), so thrashing can occur with no swap at all.
>
> The lower reclaim rate at 14:00 does the greater harm because the reclaimed pages are needed again.

> [!question] Check 3: write the code  
> Using an empty editor, write `int classify(struct sample a, struct sample b, double seconds)` for this record:
>
> 
>
```c
struct sample {
    unsigned long pgmajfault;   /* counter */
    unsigned long anon_kib;     /* gauge: RAM plus swap */
    double psi_full_avg10;      /* percent */
};
```
>
> Return 2 (thrashing) if major faults exceed 100/s **and** the later PSI value exceeds 10. Otherwise return 1 if anonymous memory grew, and 0 if not. These thresholds are exercise values, not universal limits. Then state one thing your function cannot distinguish.

> [!check]- Answer & Why
>
> 
>
```c
int classify(struct sample a, struct sample b, double seconds)
{
    double major_rate = (b.pgmajfault - a.pgmajfault) / seconds;

    if (major_rate > 100.0 && b.psi_full_avg10 > 10.0)
        return 2;                 /* thrashing */
    if (b.anon_kib > a.anon_kib)
        return 1;                 /* growth */
    return 0;                     /* no problem shown */
}
```
>
> - The counter is **subtracted and divided by time** because only its change has meaning.
> - The gauge is **compared**, not subtracted. An unsigned subtraction would wrap to a huge number if memory shrank.
> - PSI is used directly because it is already a time average.
> - A result of 1 cannot distinguish a leak, COW growth or warm-up. That needs a longer series and knowledge of events such as `fork`.

---

### Retention Anchors

**Core primitives**

| Evidence | Question it answers |
| --- | --- |
| `MemAvailable`, RSS, swap used | How much is there now? |
| Two `/proc/vmstat` readings | How fast are events happening? |
| PSI `some` / `full` | How much time is being lost? |
| `smaps_rollup` Shared / Private | Are shared pages being copied? |
| OOM report | Who requested, what was held, who was killed? |

**Causal edges**

- `mmap` → larger virtual size, with no frames until touch.
- `fork`, then writes → COW faults → more physical memory, with flat RSS in the writer.
- Unreleased allocations that get touched → anonymous growth → swap fills → OOM kill.
- Needed pages evicted → refaults → stalls → less useful work (thrashing).

**Boundary conditions**

- A snapshot gives a level, never a counter's rate.
- Swap traffic without stalls can be harmless eviction of cold pages.
- Zero swap traffic does not rule out thrashing.
- A process that invokes the OOM killer need not be the cause or the victim.
