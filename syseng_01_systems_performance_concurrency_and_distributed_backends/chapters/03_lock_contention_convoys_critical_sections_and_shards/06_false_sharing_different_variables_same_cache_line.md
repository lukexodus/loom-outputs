## False Sharing: Different Variables, Same Cache Line

### Advance Organizer

**Position.** You have split one hot lock into many (ch03.it05). This unit covers a way that split, or any multithreaded layout, can still fail to scale: threads that share **no variable** slow each other down through the hardware.

**Prerequisite refreshers**

- **ch00.it03, latency ladder:** a hit in a core's nearest cache costs about 1 ns, while data from main memory (DRAM) costs on the order of 100 ns.
- **ch02.it04, counting misses:** caches move data in whole *lines*, so you count lines touched, not variables touched.
- **ch03.it05, sharding:** giving each shard its own lock lets threads working on different shards avoid waiting for each other.

**Problem solved.** A profile shows threads busy on-CPU with no significant lock wait, yet adding a thread adds little throughput or removes some.

**Assumed platform:** Linux, x86-64, glibc, 64-byte cache lines.

> [!question] Entry Prediction  
> A proxy has two threads and one global struct. Thread A increments only `requests_in` 500 million times. Thread B increments only `responses_out` 500 million times. The two fields are adjacent, there are no locks, and each thread runs on its own physical core.
>
> 1. Compared with A running alone, does the two-thread run take about the same time, or several times longer?
> 2. What changes if the two fields are placed 64 bytes apart?
>
> Commit to an answer and a cause before opening.

> [!check]- Answer & Why
>
> 1. **Typically several times longer.** The variables differ, but they sit in the same 64-byte line. The hardware grants permission to write per *line*, not per variable, so the two cores keep taking the line from each other.
> 2. **Time returns to about that of one thread.** Each core can then keep write permission on its own line. Both threads do the same source-level work as before; only the addresses changed.

### Concrete-to-Abstract Model

#### 1. Concrete: the slow program

```c
/* fs.c */
#include <pthread.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>

#define N 500000000ULL

struct stats {
    volatile uint64_t requests_in;    /* written only by thread A */
    volatile uint64_t responses_out;  /* written only by thread B */
};

static _Alignas(64) struct stats s;   /* struct starts on a line boundary */

static void *rx(void *arg) {
    (void)arg;
    for (uint64_t i = 0; i < N; i++) s.requests_in++;
    return NULL;
}

static void *tx(void *arg) {
    (void)arg;
    for (uint64_t i = 0; i < N; i++) s.responses_out++;
    return NULL;
}

int main(void) {
    pthread_t a, b;
    pthread_create(&a, NULL, rx, NULL);
    pthread_create(&b, NULL, tx, NULL);
    pthread_join(a, NULL);
    pthread_join(b, NULL);
    printf("offsets: %zu %zu\n",
           offsetof(struct stats, requests_in),
           offsetof(struct stats, responses_out));
    printf("counts: %llu %llu\n",
           (unsigned long long)s.requests_in,
           (unsigned long long)s.responses_out);
    return 0;
}
```

`volatile` forces a real load and store on every iteration, so the compiler cannot collapse the loop into one addition. It is a measurement device here, **not** a thread-safety tool. The program has no data race: each counter has one writer, and `main` reads only after both joins.

**Illustrative trace** (representative magnitudes, not a measurement of a specific machine):

| Run | Wall time | Instructions | Instructions per cycle |
| --- | --- | --- | --- |
| A alone | 1.0 s | I | 2.0 |
| A + B, fields adjacent | 4.1 s | 2I | 0.5 |
| A + B, fields 64 B apart | 1.0 s | 2I | 2.0 |

The adjacent run executes the expected number of instructions but spends far more cycles on them. The cores are **stalled**, not doing extra work.

#### 2. Representational: what the hardware does

Four terms:

- **Private cache:** cache belonging to one core (usually its L1 and L2).
- **Cache coherence:** the hardware rules that keep private caches from disagreeing about a memory location.
- **Invalidate:** mark a cached copy as unusable.
- **Ownership:** a core's temporary right to write a line.

The central rule: **to write any byte of a line, a core must first hold the only valid copy of the whole line.** Moving that right from one core to another is a **cache-line ownership transfer**: the other copy is invalidated, and the current data travels to the new writer.

```mermaid
sequenceDiagram
    participant A as Core 0 writes requests_in
    participant H as Coherence hardware
    participant B as Core 1 writes responses_out
    Note over A: owns line X
    A->>A: write bytes 0 to 7, cache hit
    B->>H: request to write bytes 8 to 15 of line X
    H->>A: give up line X
    A->>B: all 64 bytes of line X, copy on Core 0 invalidated
    Note over B: owns line X
    B->>B: write bytes 8 to 15, cache hit
    A->>H: request to write bytes 0 to 7 again
    H->>B: give up line X
    B->>A: all 64 bytes of line X, copy on Core 1 invalidated
    Note over A: owns line X again
```

Picture the line as a **tray** holding two labelled counters. A core needs the whole tray on its own desk to change either one. With one tray, it shuttles between desks. With two trays, each stays put.

<!-- tapestry-visual:start id=ch03.it06.v1 -->
![On the left, one tray holding two counters shuttles between two cores. On the right, each core keeps a separate tray holding one counter.](Attachments/ch03_it06_v1.jpg)
*One shared line must travel to whichever core writes next. Two lines let each core keep its own.*
<!-- tapestry-visual:end id=ch03.it06.v1 -->

**Where the tray analogy breaks:** hardware copies lines and invalidates old copies rather than moving a physical object. Several cores may hold read-only copies at once. Exclusivity is needed only for writing.

#### 3. Abstract: the invariant

> **Coherence acts on lines, not variables.** At any instant, a line has at most one core allowed to write it.

**False sharing** is when threads on different cores use *different* bytes of one line, at least one of them writes, and the line is therefore transferred although no data is logically shared.

For a line-aligned struct, the line number of a field is $\lfloor \text{offset}/64 \rfloor$. Offsets 0 and 8 both give line 0.

| Same line? | Same bytes? | Any writer? | Different cores? | Outcome |
| --- | --- | --- | --- | --- |
| Yes | No | Yes | Yes | **False sharing:** separate the lines |
| Yes | Yes | Yes | Yes | **True sharing:** padding cannot help, change the design |
| Yes | No | No | Yes | No bouncing: both keep read copies |
| Yes | No | Yes | No | No transfer between cores: one private cache |
| No | No | Either | Either | No contention on a line |

**Cost estimate.** For one thread, with $M$ transfers each costing $t_{\text{xfer}}$:

$$
T_{\text{shared}} \approx T_{\text{alone}} + M \cdot t_{\text{xfer}}
$$

A transfer typically costs tens of nanoseconds, more between separate processor packages, and varies by CPU. Assuming 60 ns, rearrange using the trace: $M \approx (4.1 - 1.0)/(60 \times 10^{-9}) \approx 5.2 \times 10^{7}$. That is about one transfer per 10 increments. A core can often complete several writes before losing the line, so **you pay per transfer, not per write**.

#### 4. The repair: padding and alignment

- **Padding:** unused bytes that push data farther apart.
- **Alignment:** requiring an object to start at an address that is a multiple of some number, here 64.

```c
struct stats {
    _Alignas(64) volatile uint64_t requests_in;
    _Alignas(64) volatile uint64_t responses_out;
};
_Static_assert(offsetof(struct stats, responses_out) == 64, "fields share a line");
_Static_assert(sizeof(struct stats) == 128, "unexpected layout");
```

The compiler inserts the padding. Alignment also makes the struct's size a multiple of 64, so neighbouring objects cannot move into its last line.

**The price is memory.** Growing one million 16-byte records to 64 bytes each takes them from 16 MB to 64 MB. Padding also works against the locality from ch02.it04. The combined rule:

- **Pack** together data that one thread uses together.
- **Separate** data that different cores frequently write.

### Worked → Faded Practice + Misconception Repair

#### Worked example: diagnose the proxy

| Step | Action | Why this step |
| --- | --- | --- |
| 1. Reproduce | Time A alone, B alone, then both | Proves the slowdown depends on running together |
| 2. Remove placement noise | Pin threads to two different physical cores | Two logical CPUs on one core (hyperthreads) share caches and compete for execution units |
| 3. Eliminate locks | Check source and off-CPU profile | No mutex and no blocking rules out a convoy |
| 4. Read counters | Compare instructions and instructions per cycle | Same work with many more cycles indicates stalls |
| 5. Inspect layout | `offsetof` gives 0 and 8 | Both are in line 0, and the writers differ |
| 6. Change one thing | Apply `_Alignas(64)` to both fields | Tests the layout hypothesis alone |
| 7. Confirm | Repeat steps 1 and 4 | If time and IPC do not recover, reject the hypothesis |

```bash
gcc -O2 -pthread fs.c -o fs
lscpu -e                     # pick two CPUs with different CORE values
perf stat -e task-clock,cycles,instructions taskset -c 0,2 ./fs   # adjust 0,2
perf c2c record -- ./fs && perf c2c report                        # optional
```

`perf c2c` ("cache to cache") points to contended lines. Look for **HITM** events: a load found the line modified in another core's cache. It needs hardware sampling support that virtual machines often lack. Do not rely on the generic `cache-misses` count alone, since a transfer between nearby cores may not appear there.

#### Faded practice: the sharded table that barely scales

```c
#define NSHARD 16
static pthread_mutex_t shard_mu[NSHARD];    /* 40 bytes each here */
static uint64_t        shard_hits[NSHARD];  /* shard_hits[i] guarded by shard_mu[i] */
```

> [!question] Complete the diagnosis and repair  
> Assume both arrays start on a line boundary.
>
> - **Given:** `shard_mu[0]` occupies bytes 0–39 of its array, and `shard_mu[1]` occupies bytes 40–79.
> - **Step 1:** Which locks touch bytes 64–127?
> - **Step 2:** Which counters share a line with `shard_hits[3]`?
> - **Step 3:** Write a layout in which no two shards share a line.

> [!check]- Answer & Why  
> **Step 1:** `shard_mu[1]` (ends at 79), `shard_mu[2]` (80–119) and `shard_mu[3]` (starts at 120). Locking a mutex *writes* it, so threads on "independent" shards still transfer this line.
>
> **Step 2:** `shard_hits[0]` through `shard_hits[7]`: eight 8-byte counters fill one line.
>
> **Step 3:**
>
> 
>
```c
struct shard {
    _Alignas(64) pthread_mutex_t mu;
    uint64_t hits;                 /* deliberately beside its lock */
};
_Static_assert(sizeof(struct shard) == 64, "one shard per line");
static struct shard shards[NSHARD];  /* call pthread_mutex_init on each mu */
```
>
> **Why:** the lock and its counter are used together by whichever thread holds the lock, so packing them helps. Different shards are written independently, so separating them helps. Padding does not fix hot-key skew: if most requests hit one shard, those threads are truly sharing its lock and counter.

#### Misconception repair

> **Claim:** "Threads touching different variables cannot slow each other down."

- **Why it seems true:** in C the variables are independent, no lock connects them, and the results are correct.
- **Why it is false:** correctness is defined on your variables, but write permission is granted on 64-byte lines.
- **Disproof:** run `fs.c` with adjacent fields, then with aligned fields. The logic is identical and the timing differs.

Two related errors:

- **"More threads will recover the throughput."** More writers on the same line mean more competition for ownership. Total throughput can fall below that of a single thread.
- **"A mutex per variable fixes it."** Locks protect correctness. They do not change which line a variable occupies, and adjacent mutexes can themselves falsely share.

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> Without using the words "false sharing", explain the chain from "two threads write two different counters" to "throughput drops", and why alignment breaks the chain.

> [!check]- Answer & Why  
> Both counters fall within one line. A core must hold the only valid copy of that line to write it. Each write request from the other core invalidates the current owner's copy and moves the data. The next write by the former owner must wait to get it back. These stalls add cycles without adding completed work. Alignment places the counters on different lines, so neither core's write invalidates the other's line.
>
> A complete answer names **line granularity, exclusive write permission, and repeated transfer**.

> [!question] 2. New layout
>
> 
>
```c
static struct {
    uint32_t timeout_ms;     /* set at startup, read by all 8 workers per request */
    uint32_t max_body;       /* same */
    uint64_t requests_done;  /* written by worker 0 on every request */
    uint64_t errors;         /* written by worker 0 */
    uint64_t ticks;          /* written very often by a timer thread */
} g;
```
>
> (a) Which threads suffer, including any that never write? (b) Regroup the fields. (c) A separate `total` is updated by all 8 workers under one mutex. Will padding `total` fix its scaling?

> [!check]- Answer & Why  
> **(a)** All of them can. The 32 bytes can occupy one line. Workers that only read the configuration lose their cached copy whenever worker 0 or the timer writes, so **readers are victims too**.
>
> **(b)** Use three line-aligned groups: `{timeout_ms, max_body}`, `{requests_done, errors}` and `{ticks}`. Put `_Alignas(64)` on the first field of each group. Group by writer and write frequency. Padding every field would waste memory for no benefit within a group.
>
> **(c)** No. All workers write the *same bytes*, which is true sharing, and the mutex serializes the updates. Padding may isolate `total` from unrelated neighbours, but it cannot remove that serialization.

> [!question] 3. The padding that was not enough
>
> 
>
```c
struct slot { pthread_mutex_t mu; uint64_t hits; char pad[16]; };  /* sizeof == 64 */
struct slot *slots = malloc(16 * sizeof *slots);
```
>
> Suppose `malloc` returns an address 32 bytes past a line boundary. Can slots 0 and 1 still falsely share? Repair it.

> [!check]- Answer & Why  
> **Yes.** Count from the boundary before the array. Slot 0 starts at 32, so its `hits` occupies bytes 72–79. Slot 1's mutex starts at 96. Both are in bytes 64–127, the same line.
>
> **Repair:** allocate with a matching alignment and check for failure.
>
> 
>
```c
struct slot *slots = aligned_alloc(64, 16 * sizeof *slots);
if (!slots) { perror("aligned_alloc"); exit(1); }
```
>
> **Why:** a correct element *size* sets the spacing, but the starting *address* decides where line boundaries fall inside each element.

### Retention Anchors

**Core primitives**

- **Cache-line ownership transfer:** write permission and data move between cores, a whole line at a time.
- **False sharing:** different bytes, same line, different cores, at least one writer.
- **Padding and alignment:** padding controls distance, and alignment controls where boundaries fall.

**Causal edges**

- Independent writes to one line → repeated transfers → core stalls → more cycles per instruction → poor scaling.
- Line separation → fewer transfers, at the cost of more memory and less packing.

**Boundary conditions**

- Read-only data sharing a line does not bounce.
- Threads on the same physical core do not transfer lines between private caches, though they compete in other ways.
- True sharing needs a design change, not padding.
- Line size is hardware-specific: Apple silicon uses 128 bytes, and some x86 prefetching of adjacent lines can make 128-byte separation worthwhile. Check `/sys/devices/system/cpu/cpu0/cache/index0/coherency_line_size`, then measure.

**Spiral links**

- **ch00.it03:** add "line owned by another core" to the latency ladder. It is far costlier than a nearest-cache hit.
- **ch02.it04:** locality favours packing for one thread. Concurrent writers require you to ask *who* writes each line.
- **Next, ch03.it07:** when you split a lock to dissolve a convoy, inspect the memory layout of the pieces.
