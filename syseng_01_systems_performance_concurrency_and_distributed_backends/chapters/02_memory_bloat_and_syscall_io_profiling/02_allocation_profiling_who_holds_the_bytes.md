## Allocation Profiling: Who Holds the Bytes?

### Advance Organizer

**Goal.** Capture two heap profiles from a server under load, subtract one from the other, and name the call path that retains the growth.

The **heap** is the memory your program gets from `malloc`. A **heap profile** is a report of which code paths asked for those bytes.

**What you already have**

- **Flamegraph reading (ch00.it04):** a stack is the chain of calls that led to a point, "self" belongs to one function, and "total" includes everything it called.
- **RSS growth to OOM kill (ch02.it01):** the trace shows *that* resident memory climbs until the kernel kills the process, but not *which code* is responsible.

**When to use this procedure.** Memory keeps growing under load and you need to know who asked for the bytes that are still held.

**Link to perf (ch01.it04).** An on-CPU flamegraph weights each stack by CPU samples. A heap profile weights each stack by **bytes**. You read the call chain the same way.

> [!question] Entry Prediction  
> A server receives 1,000 requests per second.
>
> - `parse_request` allocates 4 KiB on **every** request and frees it before replying.
> - `dedup_remember` allocates 512 bytes on **1 in 4** requests and keeps it, so that a retried request can get the same reply.
>
> After two minutes, which function explains the memory growth? Which would top a count of bytes ever allocated?

> [!check]- Answer & Why  
> **Growth: `dedup_remember`.** It keeps 250 × 512 B = 128,000 bytes every second, so about 14.65 MiB in 120 s.
>
> **Bytes ever allocated: `parse_request`.** It requests 120,000 × 4 KiB = 468.75 MiB in 120 s, but returns all of it.
>
> **Why:** memory held depends on what has not been freed. How often a line runs, or how much it requested in total, does not tell you that.

### Conceptual Why + Worked Example

#### Three ideas

**1. Allocation-site attribution** means charging each block of memory to the call stack that was active when it was requested. The profiler used here records every allocation and free, and treats the stack at the `malloc`, `calloc` or `realloc` call as the allocation site. A later `free` is credited back to that same site. [chromium.googlesource.com](https://chromium.googlesource.com/external/github.com/gperftools/gperftools/+/b6bf46606369c7ca801ba5300ded9f6eeb787cfd/docs/heapprofile.adoc)

**2. Live vs cumulative allocated bytes.**

| Measure | pprof flag | Counts | Question it answers |
| --- | --- | --- | --- |
| **Live** (in use) | `-inuse_space` | Allocated and not yet freed | Who holds memory now? |
| **Cumulative** | `-alloc_space` | Everything allocated, including what was later freed | Who requests the most? [chromium.googlesource.com](https://chromium.googlesource.com/external/github.com/gperftools/gperftools/+/b6bf46606369c7ca801ba5300ded9f6eeb787cfd/docs/heapprofile.adoc) |

**3. A heap snapshot diff** is a later profile minus an earlier one. Memory that was already there cancels out, so what remains is the change.

#### The buggy service

The RSS trace climbs steadily under constant load. Here is the relevant code.

```c
struct entry { uint64_t id; struct entry *next; char reply[496]; }; /* 512 B on x86-64 */

static struct entry *bucket[1024];
static pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
static char *ref_table;

static void table_init(void) {                 /* runs once at startup */
    ref_table = malloc(64u << 20);             /* 64 MiB */
    if (!ref_table) exit(1);
    memset(ref_table, 1, 64u << 20);
}

static void *dup_bytes(const void *src, size_t n) {
    void *p = malloc(n);                       /* BOTH request paths allocate here */
    if (p) memcpy(p, src, n);
    return p;
}

static void parse_request(const char wire[4096]) {
    char *body = dup_bytes(wire, 4096);        /* every request */
    if (!body) return;
    /* ... decode fields from body ... */
    free(body);                                /* returned before replying */
}

static void dedup_remember(uint64_t id, const char reply[496]) {
    struct entry tmp = { .id = id };
    memcpy(tmp.reply, reply, sizeof tmp.reply);
    struct entry *e = dup_bytes(&tmp, sizeof tmp);   /* writes only */
    if (!e) return;
    pthread_mutex_lock(&lock);
    e->next = bucket[id % 1024];
    bucket[id % 1024] = e;                     /* reachable, and never removed */
    pthread_mutex_unlock(&lock);
}

void handle_request(const struct req *r) {
    parse_request(r->wire);
    if (r->is_write) dedup_remember(r->id, r->reply);
}
```

This is **retained growth** rather than a classic leak: the program can still reach every entry, but has no rule for letting one go.

#### Step 1: Build with the profiler available

We use the heap profiler from **gperftools**, which comes with a replacement for `malloc` called **tcmalloc**. The profiler only works together with that library. [chromium.googlesource.com](https://chromium.googlesource.com/external/github.com/gperftools/gperftools/+/b6bf46606369c7ca801ba5300ded9f6eeb787cfd/docs/heapprofile.adoc)

```bash
gcc -O2 -g -fno-omit-frame-pointer server.c -o server -pthread -ltcmalloc
```

*Why:* `-g` keeps function names and line information. Frame pointers help the profiler walk the stack. `-ltcmalloc` links the recording library in.

#### Step 2: Run under steady load and take two dumps

```bash
HEAPPROFILE=/tmp/ingest HEAPPROFILESIGNAL=12 ./server &
PID=$!
# start the load generator: steady 1,000 req/s, 25% writes
sleep 60;  kill -USR2 $PID     # snapshot A
sleep 120; kill -USR2 $PID     # snapshot B
```

`HEAPPROFILE` turns profiling on and sets the filename prefix, and `HEAPPROFILESIGNAL` makes the process write a dump when it receives that signal (12 is `SIGUSR2` on x86-64 Linux). Expect `/tmp/ingest.0001.heap` and `/tmp/ingest.0002.heap`. The profiler also dumps automatically at certain allocation and memory thresholds, so list the files and confirm which two are yours. [chromium.googlesource.com](https://chromium.googlesource.com/external/github.com/gperftools/gperftools/+/b6bf46606369c7ca801ba5300ded9f6eeb787cfd/docs/heapprofile.adoc)

*Why wait 60 s:* startup work finishes first. *Why hold the load steady:* a change between snapshots should come from the program, not from a traffic change. Confirm that the completed rate matches the offered rate.

#### Step 3: Look at snapshot B alone (and see why it misleads)

The outputs below are illustrative, computed from this workload. Outer thread-start frames are trimmed, a real run will differ slightly, and pprof's "MB" here means 1,048,576 bytes.

```text
$ pprof -text -inuse_space ./server /tmp/ingest.0002.heap
      flat  flat%   sum%        cum   cum%
   64.00MB  74.4%  74.4%    64.00MB  74.4%  table_init
   21.97MB  25.5% 99.9%     21.97MB  25.5%  dup_bytes
```

`table_init` is the largest holder. But it allocated once and may be perfectly healthy. One snapshot shows **size**, not **growth**.

#### Step 4: Diff the live bytes

`-base` subtracts the first profile's memory usage from the second. [chromium.googlesource.com](https://chromium.googlesource.com/external/github.com/gperftools/gperftools/+/b6bf46606369c7ca801ba5300ded9f6eeb787cfd/docs/heapprofile.adoc)

```text
$ pprof -text -inuse_space -base=/tmp/ingest.0001.heap ./server /tmp/ingest.0002.heap
      flat  flat%   sum%        cum   cum%
   14.65MB   100%   100%    14.65MB   100%  dup_bytes
         0     0%   100%    14.65MB   100%  dedup_remember
         0     0%   100%    14.65MB   100%  handle_request
```

`table_init` cancelled out. All the growth passed through `dup_bytes`.

**Read the columns carefully.** `flat` is self: bytes requested directly by that function. `cum` is total: that function plus everything it calls.

> [!warning] Two different meanings of "cumulative"  
> The `cum` **column** is about the call tree (self plus callees). **Cumulative bytes** (`-alloc_space`) is about time (freed bytes are still counted). The diff above uses a `cum` column on **live** bytes.

#### Step 5: Name the whole call path

`dup_bytes` is a shared helper, so naming it is not a diagnosis. Ask who called it:

```text
$ pprof -traces -inuse_space -base=/tmp/ingest.0001.heap ./server /tmp/ingest.0002.heap
   14.65MB   dup_bytes
             dedup_remember
             handle_request
```

Traces read from the innermost function upward. The retaining path is **`handle_request → dedup_remember → dup_bytes → malloc`**.

#### Step 6: Compare with cumulative bytes

```text
$ pprof -text -alloc_space -base=/tmp/ingest.0001.heap ./server /tmp/ingest.0002.heap
      flat  flat%   sum%        cum   cum%
  483.40MB   100%   100%   483.40MB   100%  dup_bytes
         0     0%   100%   468.75MB  97.0%  parse_request
         0     0%   100%    14.65MB   3.0%  dedup_remember
```

```mermaid
flowchart TD
    H["handle_request"] --> P["parse_request<br/>120,000 calls in 120 s"]
    H --> R["dedup_remember<br/>30,000 calls in 120 s"]
    P -->|"allocated 468.75 MB"| D["dup_bytes, then malloc"]
    R -->|"allocated 14.65 MB"| D
    D -->|"parse copies"| F["freed each request<br/>live growth about 0"]
    D -->|"dedup entries"| K["kept in buckets<br/>live growth 14.65 MB"]
```

This refutes a tempting rule: **the most frequently called allocation site does not necessarily hold the most memory.** `parse_request` runs 4 times as often and requests 32 times as many bytes, yet contributes essentially none of the growth.

#### Step 7: Check the size of the effect, then test the cause

The diff gives a rate:

$$
\frac{14.65\ \text{MB}}{120\ \text{s}} \approx 0.122\ \text{MB/s}
$$

*Why check it:* compare this with the RSS slope over the same interval. If RSS rose at a similar rate, this path explains the symptom. If RSS rose at 2 MB/s, you have explained only a small part.

With a 2,048 MB limit and about 110 MB resident now, the time left is $(2048 - 110) / 0.122 \approx 15{,}900$ s, or about 4.4 hours.

**Confirming experiment:** change only the write share from 25% to 50%. The hypothesis predicts the live-byte slope doubles. With 0% writes, it predicts the growth stops.

**Diagnosis note:** "Live heap grows 0.122 MB/s through `handle_request → dedup_remember`. Entries are inserted and never removed. Parse allocations are high in volume but are freed."

The fix is a removal rule, for example discarding entries older than the longest period in which a client may retry. Removing them sooner would let a late retry be processed twice. After the fix, repeat both snapshots and compare.

### Faded Example

A notification server's memory climbs. You took dumps 100 s apart under steady load. A shared helper `make_buf` calls `malloc`.

| Call path | Live change (diff) | Cumulative allocated (diff) |
| --- | --- | --- |
| `on_event → decode_event → make_buf` | 0.00 MB | 390.63 MB |
| `on_connect → new_session → make_buf` | 19.53 MB | 19.53 MB |

Server metrics: 50 new connections per second. Open connections stayed at about 200 the whole time. Each session buffer is 4 KiB.

**Step 1 (done).** Compare live change, not cumulative bytes, because the problem is memory being held.

> [!question] Step 2: Name the retaining path  
> Which full path do you report? Why is "`make_buf` retains 19.53 MB" not enough?

> [!check]- Answer & Why  
> **`on_connect → new_session → make_buf → malloc`.**
>
> `make_buf` serves both paths. Its self (`flat`) figure does not say which caller's blocks survived. The caller chain does.

> [!question] Step 3: Is this growth wrong?  
> How many sessions' worth of bytes were added, and how does that compare with the open connections?

> [!check]- Answer & Why  
> $19.53 \times 1{,}048{,}576 / 4096 \approx 5{,}000$ buffers, which equals 50 connections/s × 100 s. Every session created in the interval is still held.
>
> Only about 200 connections are open, and that number did not rise. So sessions are being kept after their connections close. The diff showed the growth, and the connection count showed that it is unjustified.

> [!question] Step 4: Predict a confirming experiment  
> What would you change, and what should happen if you are right?

> [!check]- Answer & Why  
> Keep the event rate fixed and stop opening new connections. Live session bytes should stop rising. They should **not** fall, because nothing frees the old ones.
>
> You could also double the connection rate and expect double the slope. Then inspect the disconnect handler for the missing removal and `free`.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Snapshots taken during warm-up | A cache that will level off looks like endless growth | Take a third snapshot later and compare both intervals |
| Load differs between snapshots | Traffic changes look like code behavior | Hold the offered rate and request mix fixed |
| Process restarted between dumps | Subtraction compares two unrelated heaps | Take both dumps from one process |
| Memory obtained with `mmap` directly | Not profiled by default | Set `HEAP_PROFILE_MMAP`, and expect tcmalloc's own internal requests to appear too |
| Missing function names | Bytes may be charged to the wrong symbol | Build your code and libraries with debug information |
| Functions merged by the compiler | A caller may be absent from the path | Use `-fno-inline` in a diagnostic build |
| Process already OOM-killed | It gets no chance to write a last dump | Dump periodically before the limit is reached [chromium.googlesource.com](https://chromium.googlesource.com/external/github.com/gperftools/gperftools/+/b6bf46606369c7ca801ba5300ded9f6eeb787cfd/docs/heapprofile.adoc) |

Two limits matter most:

- **The site is where bytes were born.** It does not tell you who holds the pointer now or which code should free it. You find that by reading the code and testing.
- **Profile totals are not RSS.** The profile counts tracked allocation requests. If RSS climbs while live profiled bytes stay flat, this procedure has not explained the growth.

Profiling also slows the program. Use a test instance, since the documentation is wary of leaving profiler-linked binaries in production. [chromium.googlesource.com](https://chromium.googlesource.com/external/github.com/gperftools/gperftools/+/b6bf46606369c7ca801ba5300ded9f6eeb787cfd/docs/heapprofile.adoc)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Snapshots A and B are 200 s apart. All paths end in the shared helper `xalloc`.
>
| Caller of `xalloc` | Live at A | Live at B | Allocated between A and B |
| --- | --- | --- | --- |
| `load_model` | 300 MB | 300 MB | 0 MB |
| `read_frame` | 1 MB | 1 MB | 2,000 MB |
| `record_span` | 40 MB | 90 MB | 50 MB |
| `render_reply` | 2 MB | 2 MB | 600 MB |
>
> 1. Which path retains the growth?
> 2. What would the `flat` column of the live diff show?
> 3. At this rate, how long until another 1,024 MB is retained?

> [!check]- Answer & Why
>
> 1. **`record_span → xalloc → malloc`**, up 50 MB. All other live changes are zero. `load_model` is large but constant, and `read_frame` allocates heavily but frees.
> 2. **`xalloc`, 50 MB**, because it makes the actual `malloc` call. You need the `cum` column or `-traces` to reach `record_span`.
> 3. The rate is 50 / 200 = 0.25 MB/s, so 1,024 / 0.25 = 4,096 s, about **68 minutes**.
>
> The live change (50 MB) equals the bytes allocated in the interval (50 MB). The net effect is as if none of that path's new allocations were freed.

> [!question] Transfer: a queue under overload  
> `accept_job` allocates 8 KiB per job and puts it on a queue with no size limit. Worker threads free each job after processing it. Jobs arrive at 1,500 per second and finish at 1,000 per second. A 30 s live diff shows `accept_job` up by about 117 MB.
>
> Is a `free` missing? What happens to live bytes if arrivals stop?

> [!check]- Answer & Why  
> **No missing `free` is indicated.** The backlog grows by 500 jobs/s, so in 30 s it gains 15,000 × 8 KiB ≈ 117.19 MB. That accounts for the whole diff.
>
> If arrivals stop, the workers drain the queue and live profiled bytes **fall**. RSS may not fall by the same amount.
>
> The path `accept_job` names where the memory was requested. The queue is what holds it. The root cause is that arrivals exceed completions and nothing limits the backlog. Adding a `free` in `accept_job` would destroy jobs that workers still need.

### Retention Anchors

**Decision triggers**

- "Who holds memory now?" → live bytes.
- "Why is it growing?" → diff the live bytes of two snapshots.
- "Who requests the most?" → cumulative bytes.
- Top entry is a shared helper → follow the caller chain.

**Invariants**

- For one site: live change = bytes it allocated in the interval − bytes of its blocks freed in the interval.
- Subtraction is meaningful only for two snapshots of the same running process.
- The allocation path names the requester, not necessarily the holder.

**Error traps**

- Blaming the most frequently called site.
- Calling the largest entry in one snapshot the source of growth.
- Confusing the `cum` column with cumulative bytes.
- Calling every retained block a leak before checking whether the program still needs it.
