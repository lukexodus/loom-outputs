## Unaided Drill: Localize Bloat and I/O Stalls

### Advance Organizer

**Goal.** You get a slow backend with no label saying which part is broken. You decide whether the trouble starts in the CPU, memory or I/O layer, show why the other explanations fail, and fix the cause.

**Use this procedure when** a service has become slower or larger and several things look suspicious at once.

**What you already have**

- **Allocation profiling** shows which lines of code hold the bytes that are still live (allocated and not yet freed).
- **Fragmentation and buffer reuse:** a process can occupy much more RAM than its live bytes, and reusing fixed buffers limits this.
- **Cache locality:** scattered data causes more CPU cache misses, so each instruction waits longer.
- **Batching and partial transfers:** fewer, larger system calls cost less, and one `read` or `write` may move only part of what you asked for.
- **I/O waits:** time blocked on the page cache (file data the kernel keeps in RAM), a device or the network is off-CPU time.

**Spiral link.** In *Triage by Layer* (ch01.it03) you checked utilization, saturation and errors. In *Triage an Unlabeled Slow Endpoint* (ch01.it08) you turned those checks into a diagnosis. Here you add one question: **did a problem in one layer create the symptom in another?**

All traces and numbers below are constructed for teaching.

> [!question] Entry Prediction  
> A record service has slowed down. Its slowest 1% of requests now average **190 ms**. A syscall trace of one of them shows this pattern, repeated 40 times (durations in seconds):
>
> 
>
```text
pread64(7, ..., 4096, 81920000)    = 4096  <0.004610>
write(9, "GET rec=20000 ok\n", 17) = 17    <0.000002>
pread64(7, ..., 4096, 1339392)     = 4096  <0.004302>
write(9, "GET rec=327 ok\n", 15)   = 15    <0.000002>
```
>
> A teammate spots 40 tiny log writes and batches them into one. **Predict the new 190 ms figure.**

> [!check]- Answer & Why  
> About **189.9 ms**. The writes cost $40 \times 2\,\mu s = 0.08$ ms in total. Removing nearly all of that cannot move a 190 ms request in any visible way.
>
> The pattern looks wasteful, and it is easy to spot. Neither fact tells you it causes the symptom. Look at the durations: each `pread64` takes about 2,000 times longer than each `write`.

---

### Conceptual Why + Worked Example

#### Why one anomaly is not a diagnosis

A real service usually carries several oddities, and many were there while it was still fast. You need a way to compare them against the **same symptom**.

A **cross-layer evidence table** does this. It has one or more rows for each of CPU, memory and I/O. Each row holds a measurement, its healthy value, its current value and a verdict.

**Layer elimination** means rejecting a layer as the explanation only when a measurement gives a reason:

1. **Unchanged:** the row is the same as when the service was fast, so it does not explain the change.
2. **Too small:** even removing that cost entirely would not close the gap (the Amdahl limit).
3. **Failed prediction:** if this layer were the cause, you would see something that you do not see.

"I looked and it seemed fine" is not one of these reasons.

#### Where the cells come from

| Layer | Useful measurements |
| --- | --- |
| CPU | `mpstat -P ALL 1` (busy share per core); `vmstat 1`, column `r` (threads running or waiting to run); `perf record -F 99 -g` (on-CPU stacks); `perf stat` (instructions per cycle, cache misses) |
| Memory | `ps -o rss,vsz` (resident and virtual size); `free -h` (includes page cache); heap snapshot diff; `dmesg` (OOM kills) |
| I/O | `strace -f -T` or `perf trace` (call durations); `iostat -x 1` (device reads per second `r/s`, average time per read `r_await`); `/proc/PID/io`; off-CPU profiler |

#### Step 1: State the symptom with a baseline

The record service reads 40 records per request from a 2.5 GB file, builds a reply of about 11 KB and logs each read. The host has 4 GB of RAM and serves 100 requests per second.

- **Then:** p99 was 20 ms, and the slowest 1% averaged 22 ms.
- **Now**, 40 minutes after start: p99 is 180 ms, and the slowest 1% average 190 ms.
- **Also:** resident memory (RSS, the RAM the process occupies) keeps climbing.

#### Step 2: Split the slow requests' wall-clock time

Average each component over the slowest 1%. Do this instead of adding up separate p99 values, because percentiles of parts do not add to the percentile of the whole.

| Component of a slow request | Baseline | Now | Change |
| --- | --- | --- | --- |
| On-CPU (includes log writes) | 8 ms | 8 ms | 0 |
| Blocked in `pread` | 10 ms | 178 ms | **+168 ms** |
| Blocked in `send` | 2 ms | 2 ms | 0 |
| Ready to run, waiting for a core | 2 ms | 2 ms | 0 |
| **Total** | **22 ms** | **190 ms** | **+168 ms** |

The whole gap sits in `pread`.

#### Step 3: Fill the evidence table

| Layer | Measurement | Baseline → now | Verdict and reason |
| --- | --- | --- | --- |
| CPU | time per request; busy share of 4 cores; `r` | 8 → 8 ms; 30 → 30%; 1–2 → 1–2 | **Ruled out:** unchanged, not saturated |
| I/O: log | writes per request; time | 40 → 40; 0.08 → 0.08 ms | **Ruled out:** unchanged and too small |
| I/O: network | blocked in `send` | 2 → 2 ms | **Ruled out:** unchanged |
| I/O: storage | blocked in `pread` | 10 → 178 ms | **Holds the gap.** Why did it change? |
| I/O: device | `r/s`; `r_await` | 50 → 3,000; 4.4 → 4.4 ms | Many more reads reach the device; each is no slower |
| Memory | RSS; live heap bytes | 0.3 → 3.0 GB; 0.2 → 2.9 GB | **Open:** can this cause the extra reads? |

Check the Amdahl limit for the log writes. The improved fraction is $f = 0.08/190 \approx 0.0004$, so removing them gives a speedup of at most

$$
S \le \frac{1}{1-f} \approx 1.0004
$$

The device rows eliminate a tempting rival, "the disk got slow". That rival predicts a higher `r_await`, and `r_await` did not move.

#### Step 4: Follow the surviving row upstream

Blocked `pread` time is where the request hurts. That does not yet make storage the root cause.

- `/proc/PID/io` reports `rchar` (bytes the process asked to read) and `read_bytes` (bytes fetched from storage). Their ratio, a rough miss share, rose from about 1% to 76%.
- `free -h` shows the page cache fell from over 2.5 GB to about 0.6 GB. It can no longer hold the 2.5 GB file.
- A heap snapshot diff puts the 2.7 GB of growth at `remember_reply()`.

```c
/* every reply stays reachable forever */
node->reply = reply;
node->next  = history;
history     = node;
```

This is **retained growth**: the program still points to the data, so it is not a leak in the strict sense. It is not mainly fragmentation either, because live bytes grew along with RSS.

```mermaid
flowchart LR
    A["remember_reply keeps every reply"] --> B["RSS: 0.3 to 3.0 GB"]
    B --> C["Page cache shrinks"]
    C --> D["pread misses the cache"]
    D --> E["Device reads: 50 to 3000 per second"]
    E --> F["Slow requests: 22 to 190 ms"]
    G["40 log writes, also in baseline"] -. "0.08 ms" .-> F
```

The **culprit** is in the memory layer. The slow reads in the I/O layer are its **consequence**.

#### Step 5: Run a confirming experiment, then fix

Change only the suspect. Run a copy of the service that keeps at most 1,000 replies, and apply the same open-loop load (requests sent on a fixed schedule) for 40 minutes.

```c
#define KEEP 1000
static char *recent[KEEP];
static size_t next_slot;
static pthread_mutex_t recent_mu = PTHREAD_MUTEX_INITIALIZER;

/* Takes ownership of a malloc'd reply. No one else may keep the pointer. */
void remember_reply(char *reply) {
    pthread_mutex_lock(&recent_mu);
    free(recent[next_slot]);                 /* free(NULL) is safe */
    recent[next_slot] = reply;               /* reuse the oldest slot */
    next_slot = (next_slot + 1) % KEEP;      /* capacity stays fixed */
    pthread_mutex_unlock(&recent_mu);
}
```

The retained replies now total about $1{,}000 \times 11$ KB $= 11$ MB.

**Prediction:** RSS stays near 0.3 GB, `r/s` stays near 50, and slow requests average about 22 ms. If RSS stayed flat while reads still missed, the causal chain would be wrong.

**Result in this example:** RSS 0.31 GB, `r/s` 52, slow-request average 23 ms. The chain holds. The 40 log writes remain, recorded as a possible CPU saving with no meaningful latency benefit here.

**Diagnosis note:** *Slow requests went from 22 to 190 ms, with the gap in `pread`. Device time per read was unchanged; cache misses rose. Retained replies displaced the page cache. Capping them restored latency under the same load. CPU, network and log writes were unchanged.*

#### The general procedure

```mermaid
flowchart TD
    A["State symptom with baseline"] --> B["Split the slow time into parts"]
    B --> C["Fill CPU, memory and I/O rows"]
    C --> D{"Can the row explain the change, directly or through another row?"}
    D -- "No" --> E["Rule out and record the reason"]
    D -- "Yes" --> F["Ask what changed it, in any layer"]
    F --> G["Experiment: change only the suspect"]
    G -- "Prediction fails" --> C
    G -- "Prediction holds" --> H["Fix and measure every row again"]
    H -- "Gap remains" --> C
```

---

### Faded Example

A second service accepts request bodies over TCP. After a client upgrade, bodies grew from 400 bytes to 16,000 bytes. Its parser calls `read(fd, &c, 1)` for every byte.

| Measurement, slowest 1% | Baseline | Now |
| --- | --- | --- |
| Kernel CPU time in `read` (1.5 µs per call) | 0.6 ms | 24.0 ms |
| Parsing in user space | 2.4 ms | 4.0 ms |
| Waiting on the network | 5.0 ms | 5.0 ms |
| Everything else | 1.0 ms | 1.0 ms |
| **Total** | **9.0 ms** | **34.0 ms** |
| RSS | 1.2 GB | 1.2 GB |
| CPU busy share | 30% | 75%, mostly kernel time |

The first thing a colleague notices is the "huge" 1.2 GB RSS.

> [!question] Fill the missing steps
>
> 1. Give the memory verdict and its elimination reason.
> 2. What share of the 25 ms gap do the `read` calls explain?
> 3. Predict the slow-request average with a 4,096-byte read buffer.
> 4. Complete the refill step. `EINTR` means a signal interrupted the call before it moved data, so you retry.
>
> 
>
```c
typedef struct { int fd; char buf[4096]; size_t len, pos; } rbuf;

int next_byte(rbuf *r, char *c) {
    if (r->pos == r->len) {
        ssize_t n;
        /* TODO: refill; handle EINTR, close, error, short read */
    }
    *c = r->buf[r->pos++];
    return 1;
}
```

> [!check]- Answer & Why
>
> 1. **Ruled out for this symptom:** RSS is unchanged, and nothing shows it causing another row to change. Whether 1.2 GB is wasteful is a separate question.
> 2. The increase is $24.0 - 0.6 = 23.4$ ms, or $23.4/25 \approx 94\%$ of the gap.
> 3. About **10 ms** ($34 - 24$). The 16,000 bytes need as few as 4 calls, whose cost is negligible here.
> 4. Refill code:
>
> 
>
```c
do { n = read(r->fd, r->buf, sizeof r->buf); }
while (n < 0 && errno == EINTR);
if (n <= 0) return (int)n;   /* 0: peer closed; -1: error */
r->len = (size_t)n;          /* use only the bytes received */
r->pos = 0;
```
>
> Keep one `rbuf` **per connection**. A refill may also pick up the start of the next request, and a per-request buffer would discard those bytes.
>
> The high CPU reading is real, but it comes from the I/O call pattern. Many syscalls were a minor oddity in the record service and are the culprit here. The measured share of the gap decides, not the type of anomaly.

---

### Boundary Conditions & Failure Modes

| Situation | How the procedure can mislead you | What to do |
| --- | --- | --- |
| Two independent causes | One correct fix leaves part of the gap | Predict each part separately and measure every row again |
| Saturated resource | A small cost per request can create long queues, so the single-request Amdahl estimate understates the effect | Check saturation as well as time share before ruling a layer out |
| Idle threads | An off-CPU profile is dominated by threads waiting for new work | Count only waits that occur inside a request |
| Tracing overhead | `strace` can slow a busy service badly and distort timings | Trace briefly, or use `perf trace` |
| `strace -c` summary | By default it reports kernel CPU time and hides blocked time | Add `-w` to summarize wall-clock time |
| Slow growth | A measurement taken just after restart looks healthy | Record uptime and observe long enough |
| Closed-loop load | A slow server receives fewer requests and hides delay | Use the same open-loop schedule before and after |
| No saved baseline | "Unchanged" cannot be tested | Compare fast and slow periods, or an older build under equal load |

A restart that temporarily cures the record service is a clue, not confirmation. A restart changes many things at once.

---

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back. Write your table and reasons before opening an answer.

> [!question] Unassisted problem: the order service  
> After a deployment, p99 rose sharply under the same open-loop load. The first thing someone reports is a **40 GB virtual size**.
>
| Measurement, slowest 1% | Before | After |
| --- | --- | --- |
| On-CPU time | 6 ms | 46 ms |
| Waiting on a downstream service | 8 ms (1 call) | 80 ms (25 calls in sequence, 3.2 ms each) |
| Blocked on file reads | 2 ms | 2 ms |
| Other | 2 ms | 2 ms |
| **Total** | **18 ms** | **130 ms** |
| RSS / virtual size | 600 MB / 40 GB | 610 MB / 40 GB |
| Instructions per cycle | 1.8 | 0.4 |
>
> Cache misses rose sharply. Most on-CPU self time is in `find_item()`, which now walks a linked list of separately allocated nodes. It used to scan an array.
>
> 1. Give a verdict for CPU, memory and I/O.
> 2. Predict the slow-request average for each fix alone and for both.
> 3. A teammate batches the calls, sees 58 ms and says the fix failed. Respond.
> 4. Name a confirming experiment for the CPU hypothesis.

> [!check]- Answer & Why
>
> 1. **CPU: a cause** (+40 ms). Lower instructions per cycle, more cache misses and the hot list walk all point to poor spatial locality. **I/O, downstream: a second cause** (+72 ms) from sequential round trips. **File reads: ruled out**, unchanged. **Memory capacity: ruled out**: RSS is nearly flat and virtual size never changed. Virtual size counts reserved address space, not RAM in use. The CPU cache problem is about data layout, not about how much memory is used.
> 2. Batching only: $46+8+2+2 = 58$ ms. Array layout only: $6+80+2+2 = 90$ ms. Both: $6+8+2+2 = 18$ ms. This assumes the batched call returns to 8 ms and the array restores 6 ms.
> 3. The fix did exactly what it should: it removed 72 ms. The remaining 40 ms has a different cause. A fix is judged against its own prediction.
> 4. Change only the layout back to an array, replay the same load, and expect about 90 ms with instructions per cycle near 1.8. If CPU time stays near 46 ms, the layout hypothesis is wrong.

> [!question] Transfer: the job with no requests  
> A nightly file-compaction job took 10 minutes and now takes 50. It runs alone in its process, and its own RSS is unchanged.
>
| Measurement | Before | After |
| --- | --- | --- |
| On-CPU time | 4 min | 4 min |
| Blocked in `pread` | 6 min | 46 min |
| `pread` calls (4 KB each) | 1.5 million | 1.5 million |
| Calls that reach the device | 150,000 | 1,150,000 |
| Average wait per device read | 2.4 ms | 2.4 ms |
>
> Last week a new analytics process was deployed on the same host. Which layer do you investigate as the root, what rival have you ruled out, and what would confirm your answer?

> [!check]- Answer & Why  
> Investigate **host memory**. The call count is unchanged, so the job is not asking for more reads. The time per device read is unchanged, so "the device got slower" is ruled out. More calls miss the page cache: $1{,}150{,}000 \times 2.4$ ms $= 46$ min.
>
> The leading hypothesis is that the analytics process now occupies RAM, or fills the page cache with its own files, and pushes the job's data out. It is **not yet proven**. Check that process's RSS and file reads over the job's window, then rerun the job with that process stopped or moved to another host. Blocked time should return toward 6 minutes.
>
> If it does, fix by moving or limiting the neighbor, or by giving the host more RAM. If it does not, reopen the table: the job's input or access order may have changed.
>
> The trap is ruling out memory because the job's **own** RSS is flat. The page cache is shared across the host.

---

### Retention Anchors

**Decision triggers**

- Several oddities at once: build the evidence table before changing code.
- More device reads at the same time per read: investigate cache misses, including who is using RAM.
- Many syscalls: multiply count by cost and compare the result with the gap.
- High CPU: separate user-space work from kernel work caused by syscalls.

**Invariants**

- Every elimination has a recorded reason: unchanged, too small or failed prediction.
- The layer where time is spent may differ from the layer where the cause starts.
- Before-and-after comparisons use the same load.

**Error traps**

- Fixing the first anomaly and assuming the symptom is solved.
- Judging memory by virtual size, or by one process when the host shares the RAM.
- Calling a correct fix useless when a second cause remains.
