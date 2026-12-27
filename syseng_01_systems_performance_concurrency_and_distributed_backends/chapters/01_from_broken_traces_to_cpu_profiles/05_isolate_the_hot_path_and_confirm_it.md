## Isolate the Hot Path and Confirm It

### Advance Organizer

**Goal.** Take a wide frame in a flamegraph, turn it into a claim that could be proven wrong, make one change, and check whether the program moved the way you said it would.

**What you already have**

- **ch00.it04, reading a flamegraph:** a frame's width is its share of the stack samples, not a number of seconds.
- **ch01.it02, the load harness:** an open-loop harness sends requests on a fixed schedule, even when the server is slow, and records p99 (the latency that 99% of requests stay at or below).
- **ch01.it03, triage by layer:** for each resource, check how busy it is, whether work is queueing for it, and whether it is failing.
- **ch01.it04, capturing with `perf`:** `perf` samples the stacks of running threads, and you fold those stacks into a flamegraph.

**When to use this procedure.** Use it when you have a reproducible slow load and a CPU profile with a frame that looks expensive, and you are tempted to start rewriting it.

**One new word first.** The **hot path** is the chain of function calls that runs for most requests and uses a large part of some limited resource.

> [!question] Entry Prediction  
> A teammate says: "`find_session` was 67% of the flamegraph. After my change it is 33%. Lookups are twice as fast, so users are twice as happy."
>
> Name two different things that could make this conclusion false.

> [!check]- Answer & Why
>
> 1. **Something else got more expensive.** The width is `find_session samples ÷ all samples`. If the bottom of that fraction grows, the width shrinks, even when `find_session` costs exactly what it did before.
> 2. **The saved CPU time was not what users were waiting for.** A request can be slow while its thread is off the CPU, for example asleep or blocked on a disk. Making CPU work cheaper then barely changes p99.
>
> Also, 67% → 33% is not "twice as fast" even if only `find_session` changed. You will work out why below.

---

### Conceptual Why + Worked Example

#### Why a wide frame is only a lead

A wide frame tells you **where the CPU was** while it was running your program. It does not tell you why the function is expensive, or whether users would notice if it were cheaper.

So you write a **hot-path hypothesis**: a claim naming the frame, the cause, and the measurements that should move if the cause is right. The claim must be **falsifiable**, meaning you can say in advance which result would prove it wrong.

| Slot | Question it answers |
| --- | --- |
| Load | Under what traffic? |
| Frame | Which function is expensive? |
| Mechanism | Why is it expensive? |
| Change | What one thing will I alter? |
| Predictions | What happens to CPU per request, completed rate and p99? |

"`find_session` is slow" fills one slot. Nothing could prove it wrong.

#### Why you change one thing

A **confirming experiment** is a run designed to test the claim. You change one thing and hold the rest fixed: machine, data, compiler flags, offered rate, run length and `perf` settings. If you change two things and p99 improves, you cannot say which one did it.

"Confirming" does not mean "guaranteed to agree". The experiment has to be able to say no.

#### The loop

```mermaid
flowchart TD
    A[Wide frame in CPU profile] --> B[Write claim and predicted numbers]
    B --> C[Change exactly one thing]
    C --> D[Rerun same load and same perf command]
    D --> E{Did CPU per request move as predicted?}
    E -- No --> F[Mechanism or change is wrong]
    E -- Yes --> G{Did p99 move as predicted?}
    G -- No --> H[CPU claim holds but latency claim fails]
    G -- Yes --> I[Claim survives this test]
    F --> B
    H --> B
```

#### Worked example: the session service

Eight worker threads on an 8-core machine look up session IDs in a table of one million entries. The numbers in this example are **constructed so you can check the arithmetic**. They are not a captured run, and yours will differ.

```c
#define NSESS 1000000
typedef struct { uint64_t id; uint32_t user; } Session;
static Session table[NSESS];               /* filled before workers start */
static pthread_mutex_t table_mu = PTHREAD_MUTEX_INITIALIZER;

__attribute__((noinline))                  /* keeps the frame visible at -O2 */
static int find_session(uint64_t id, uint32_t *user) {
    for (int i = 0; i < NSESS; i++)        /* checks entries one by one */
        if (table[i].id == id) { *user = table[i].user; return 1; }
    return 0;
}

static void handle(int fd) {
    char req[64], rsp[4096];
    ssize_t n = read(fd, req, sizeof req - 1);  /* simplified: one read = one request */
    if (n <= 0) return;
    req[n] = '\0';
    uint64_t id = strtoull(req, NULL, 10);
    uint32_t user = 0;

    pthread_mutex_lock(&table_mu);
    int ok = find_session(id, &user);
    pthread_mutex_unlock(&table_mu);

    int len = render_reply(rsp, sizeof rsp, ok, user);  /* outside the lock */
    write(fd, rsp, (size_t)len);                /* simplified: ignores short writes */
}
```

**Step 1: Reproduce the symptom.**

```text
offered 2000/s   completed 2000/s   p99 7.2 ms   CPU busy: about 1.2 of 8 cores
```

*Why first:* without a repeatable bad number, you have nothing to compare against later.

**Step 2: Capture the "before" profile** while the harness is running.

```bash
gcc -O2 -g -fno-omit-frame-pointer -pthread server.c -o server
perf record -F 99 -g -p "$(pidof server)" -o before.data -- sleep 30
perf script -i before.data | ./stackcollapse-perf.pl > before.folded
awk '{t+=$NF} /;find_session/ {h+=$NF} END {print h+0, t}' before.folded
```

```text
2376 3564
```

The `awk` line adds up the sample count at the end of every folded stack (`t`), and separately the stacks that pass through `find_session` (`h`). The frame is $2376 / 3564 = 67\%$ wide.

**Step 3: Convert samples into CPU time per request.** At 99 samples per second of running time:

$$
\text{CPU per request} = \frac{\text{samples} / 99}{\text{requests completed during the capture}}
$$

The capture saw $2000 \times 30 = 60{,}000$ requests.

- `find_session`: $2376 / 99 = 24$ s of CPU, so **400 µs** per request.
- Everything else (mostly `render_reply`): $1188 / 99 = 12$ s, so **200 µs** per request.

*Why:* a width can change because of other code. CPU time per request for one frame is far less easily fooled.

**Step 4: Find the mechanism, then write the claim.**

The scan checks half a million entries on average, and it runs while holding the mutex. Only one thread can scan at a time, so the lock is a resource with its own limit:

- Capacity: $1 / 0.0004\text{ s} = 2500$ lookups per second.
- Utilization: $2000 \times 0.0004 = 0.8$, or 80% busy.

The CPUs are only 15% busy, yet the lock is close to full. It is the likely bottleneck resource. Threads waiting for it are off-CPU, so they do not appear in this profile. You see the lock **holder's** work.

> **Claim:** At 2,000 requests/s, `find_session` costs 400 µs per request because it scans the table. That long scan under one lock makes requests queue. Replacing the scan with a hash index, and changing nothing else, will cut the cost and the queue.

**Step 5: Write the predictions before editing any code.**

| Measurement | Before | Predicted after | Claim is wrong if |
| --- | --- | --- | --- |
| `find_session` CPU/request | 400 µs | under 5 µs | it stays near 400 µs |
| Other CPU/request | 200 µs | about 200 µs | it moves a lot |
| `find_session` width | 67% | about 1–2% | it stays wide |
| Completed rate | 2000/s | 2000/s | it falls |
| p99 | 7.2 ms | under 1.5 ms | it stays near 7 ms |

The completed rate should **not** rise. The server was already completing everything offered, and it cannot complete requests nobody sent.

**Step 6: Make the one change.** A hash index computes a starting position from the ID, so a lookup checks a few slots instead of the whole table. If a slot is taken by another ID, try the next one.

```c
#define SLOTS (1u << 21)                 /* about 2.1 million, under half full */
static uint32_t slot[SLOTS];             /* 0 = empty, else table index + 1 */

static uint32_t hash_id(uint64_t id) {   /* multiply, keep the top 21 bits */
    return (uint32_t)((id * 11400714819323198485ull) >> 43);
}

static void build_index(void) {          /* call once, BEFORE starting workers */
    for (uint32_t i = 0; i < NSESS; i++) {
        uint32_t h = hash_id(table[i].id);
        while (slot[h] != 0) h = (h + 1) & (SLOTS - 1);   /* wraps around */
        slot[h] = i + 1;
    }
}

__attribute__((noinline))
static int find_session(uint64_t id, uint32_t *user) {
    for (uint32_t h = hash_id(id); slot[h] != 0; h = (h + 1) & (SLOTS - 1)) {
        const Session *s = &table[slot[h] - 1];
        if (s->id == id) { *user = s->user; return 1; }
    }
    return 0;                            /* reached an empty slot: not present */
}
```

*Why the lock stays:* removing it now would be a second change. *Why the name stays:* you can compare the same frame in both profiles.

**Step 7: Make the before-and-after profile comparison.** This means putting two captures, taken under the same conditions, side by side and comparing **CPU per request** for each frame, then checking completed rate and p99 from the harness.

| Measurement | Before | After | Prediction held? |
| --- | --- | --- | --- |
| `find_session` samples | 2376 | 12 |  |
| Other samples | 1188 | 1190 |  |
| `find_session` CPU/request | 400 µs | 2 µs | Yes |
| Other CPU/request | 200 µs | 200 µs | Yes |
| `find_session` width | 67% | 1% | Yes |
| Completed rate | 2000/s | 2000/s | Yes |
| p99, range of 3 runs | 6.8–7.5 ms | 0.6–0.7 ms | Yes |

**Verdict:** the claim survives. Notice that `render_reply` and the rest went from 33% to 99% wide with **no change in cost**. A flamegraph always stretches its total to full width.

The picture below is drawn in sample counts, so the total length can change. The third bar is a separate case: someone adds heavy logging and leaves the linear scan alone.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 200" role="img" font-family="sans-serif" font-size="13">  
<title>Frame share versus sample count (svg_diagram)</title>  
<rect x="0" y="0" width="760" height="200" fill="`#ffffff`" />  
<text x="10" y="20" fill="`#111111`" font-weight="bold">Bar length = total samples (svg_diagram)</text>  
<text x="10" y="56" fill="`#111111`">Before: 3564</text>  
<rect x="180" y="38" width="186.7" height="28" fill="`#a63d17`" />  
<rect x="366.7" y="38" width="93.3" height="28" fill="`#2f5575`" />  
<text x="190" y="57" fill="`#ffffff`">find 2376 (67%)</text>  
<text x="373" y="57" fill="`#ffffff`">rest 33%</text>  
<text x="10" y="106" fill="`#111111`">Hash index: 1202</text>  
<rect x="180" y="88" width="1.5" height="28" fill="`#a63d17`" />  
<rect x="181.5" y="88" width="93.5" height="28" fill="`#2f5575`" />  
<text x="188" y="107" fill="`#ffffff`">rest 99%</text>  
<text x="285" y="107" fill="`#111111`">find 12 (1%): real reduction</text>  
<text x="10" y="156" fill="`#111111`">Logging added: 7128</text>  
<rect x="180" y="138" width="186.7" height="28" fill="`#a63d17`" />  
<rect x="366.7" y="138" width="373.3" height="28" fill="`#2f5575`" />  
<text x="190" y="157" fill="`#ffffff`">find 2376 (33%)</text>  
<text x="376" y="157" fill="`#ffffff`">rest plus new logging (67%)</text>  
<text x="180" y="188" fill="`#111111`">Third bar: narrower frame, same find cost, more work overall.</text>  
</svg>

**The trap in one line:** a narrower frame does not prove the function got cheaper, and a cheaper function does not prove users got faster. Check CPU per request for the first and p99 under the same load for the second.

---

### Faded Example

A different service builds a comma-separated list of 2,000 IDs per request. There is no lock.

```c
/* ids[] holds n = 2000 integers */
char out[65536];
out[0] = '\0';
for (int i = 0; i < n; i++) {
    char item[32];
    snprintf(item, sizeof item, "%d,", ids[i]);
    strcat(out, item);      /* first walks all of out to find its end */
}
```

Load is 1,000 requests/s, captured for 30 s at 99 Hz. The harness reports p99 = 1.1 ms.

| Where the samples are | Samples | Width |
| --- | --- | --- |
| `strcat` (exact symbol name varies by system) | 891 | 75% |
| `snprintf` and everything else | 297 | 25% |

> [!question] Step A: State the claim  
> Calculate CPU per request for each row. Then complete: "`strcat` is expensive because ___."

> [!check]- Answer & Why  
> The window has 30,000 requests. `strcat`: $891/99 = 9$ s, so **300 µs** per request. The rest: $297/99 = 3$ s, so **100 µs**.
>
> "`strcat` is expensive because every call rereads all the text already written to find the end, so the total reading grows with the square of the item count."
>
> Most of the self time (samples where this function itself was running) is in `strcat`. The thing to change is its caller.

> [!question] Step B: Test the mechanism before fixing it  
> Your one change is to raise `n` from 2,000 to 4,000. If your mechanism is right, what will each row cost per request, and how wide will `strcat` be?

> [!check]- Answer & Why  
> `strcat` should cost about **4×** as much, 1200 µs: there are twice as many calls, each walking a string about twice as long on average. The rest should cost about **2×**, 200 µs. Width: $1200/1400 \approx 86\%$.
>
> If `strcat` only doubled, your "grows with the square" explanation would be wrong. The real cost will not be exactly 4×, so treat a result clearly above 2× and near 4× as support.

> [!question] Step C: Write the fix  
> Set `n` back to 2,000. Rewrite the loop so that it never searches for the end of `out`. Write the code yourself before opening the answer.

> [!check]- Answer & Why
>
> 
>
```c
size_t len = 0;
out[0] = '\0';
for (int i = 0; i < n; i++) {
    int w = snprintf(out + len, sizeof out - len, "%d,", ids[i]);
    if (w < 0 || (size_t)w >= sizeof out - len) break;  /* did not fit */
    len += (size_t)w;
}
```
>
> `len` remembers where the text ends, so each item is written directly there. The bounds check matters: `snprintf` returns the length it **wanted** to write. Adding that blindly could push `len` past the buffer. Real code should report the truncation rather than send a partial list silently.

> [!question] Step D: Predict, then judge  
> Predict the new sample counts for both rows. Then judge this result: `strcat` 0, everything else 301, p99 = 0.8 ms. Why is the p99 gain so much smaller than in the session service, although a similar amount of CPU was removed (300 µs here, 398 µs there)?

> [!check]- Answer & Why  
> Predict about **0** `strcat` samples and about **297** for the rest. The rest becomes 100% wide while costing the same. The result matches.
>
> p99 fell by about 0.3 ms, roughly the work removed. In the session service that work sat under one lock that was 80% busy, so shortening it also shortened the **queue** behind it. Here there is no shared lock and the CPUs are lightly used, so little waiting existed to remove.

---

### Boundary Conditions & Failure Modes

| When this happens | Why the procedure misleads | What to do |
| --- | --- | --- |
| p99 is high while threads are mostly off-CPU | A CPU profile samples running threads only | Do not expect a CPU fix to explain the tail; the next unit covers this |
| The harness is closed-loop | A slow server receives fewer requests, and coordinated omission hides delays | Use the open-loop harness |
| Offered load exceeds capacity | A fix raises the completed rate, so other frames gain samples | Compare CPU **per completed request** |
| A frame has very few samples | Counts vary from run to run | As a rough guide, expect about $\pm\sqrt{N}$; 12 versus 15 means nothing |
| p99 varies between identical runs | One lucky run looks like a win | Run each side at least three times and compare ranges |
| The compiler inlines the function, or stacks are broken | The frame vanishes or moves without getting cheaper | Keep the same build flags, including frame pointers |
| The function is cheap per call but called very often | Rewriting its body may miss the cause | Look at the caller and ask why it calls so often |
| The "fix" also changes behaviour | Less work may mean wrong or missing answers | Check the replies and error count, not only speed |

**Adding threads is not automatically a fix.** In the session service, going from 8 to 16 workers leaves the lock at about 2,500 lookups per second, because still only one scan runs at a time. More threads only add waiters and possibly context switches.

**A stronger check when results are doubtful:** undo the change and rerun. If the old numbers return, your change is much more likely to be the cause than some drift in the machine.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Unassisted problem  
> A service checks a login token on each request. Load is 1,000 requests/s, open-loop, fully completed. Each capture is 30 s at 99 Hz. Your teammate added a cache of recent token checks and predicted **p99 under 1 ms**.
>
| Frame | Before samples | After samples |
| --- | --- | --- |
| `sha256_update` | 1782 | 178 |
| `encode_reply` | 594 | 594 |
| `read` and kernel work | 297 | 297 |
| `cache_lookup` | 0 | 30 |
| **p99** | 2.9 ms | 2.7 ms |
>
> 1. Give CPU per request, before and after, for `sha256_update` and for the whole request.
> 2. Did `encode_reply` get slower? Its width changed.
> 3. Which parts of the teammate's claim held?
> 4. Write the command that prints the `sha256_update` samples and the total from `after.folded`.

> [!check]- Answer & Why
>
> 1. There are 30,000 requests in each window. `sha256_update` went from $1782/99 = 18$ s, or **600 µs**, to about **60 µs** per request. The whole request went from 2673 samples (**900 µs**) to 1099 samples (**370 µs**).
> 2. **No.** It has 594 samples both times, so 200 µs per request both times. Its width rose from 22% to 54% only because the total shrank.
> 3. The CPU part held: hashing cost fell by about 90%. The latency prediction **failed**: p99 barely moved. A request now averages 0.37 ms of CPU against a 2.7 ms tail, and this profile cannot say where the slowest requests are waiting. Do not report "users are faster" on the strength of the narrow frame.
> 4. `awk '{t+=$NF} /;sha256_update/ {h+=$NF} END {print h+0, t}' after.folded`
>
> **Also check correctness:** a token cache can keep accepting a revoked or expired token. The cache needs a rule for when entries stop being trusted.

> [!question] Transfer: a service that could not keep up  
> A write service is offered 3,000 requests/s. You change only its checksum routine. Captures are 30 s at 99 Hz.
>
|  | Before | After |
| --- | --- | --- |
| Completed rate | 2000/s | 3000/s |
| `checksum` samples | 1188 | 891 |
| `serialize` samples | 1188 | 1782 |
>
> A reviewer says: "Total samples went up and `serialize` went from 50% to 67%. You caused a regression."
>
> Is the reviewer right? Then write the claim you should have recorded before the change, including one result that would have proven it wrong. Assume your change was meant to halve checksum work.

> [!check]- Answer & Why  
> **The reviewer is wrong.** Divide by completed requests: 60,000 before and 90,000 after.
>
| CPU per request | Before | After |
| --- | --- | --- |
| `checksum` | 200 µs | 100 µs |
| `serialize` | 200 µs | 200 µs |
| Total | 400 µs | 300 µs |
>
> `serialize` costs the same per request. It collected more samples because the service now finishes more requests.
>
> **A good claim:** "At 3,000 offered requests/s, the service completes only 2,000/s. `checksum` costs 200 µs of CPU per request because of how it computes the value. Changing only that routine will bring it near 100 µs, leave `serialize` near 200 µs, raise the completed rate and lower p99. It is wrong if `checksum` cost per request stays near 200 µs or the completed rate stays near 2,000/s."
>
> Before the change, requests arrived faster than they finished, so the backlog and p99 would keep growing with a longer run. Compare p99 only with equal run lengths, and check that the new checksum values are still correct.

---

### Retention Anchors

**Decision triggers**

- "That frame is wide" → write the claim before opening the editor.
- "The frame got narrower" → convert to CPU per completed request.
- "CPU got cheaper" → check p99 under the same open-loop load.
- "p99 did not move" → say the latency claim failed, even if the CPU claim held.

**Invariants**

- Width is a share of samples.
- One experiment has one change.
- Predictions are written before the result is seen.
- Before and after use the same load, build, data, duration and sampling rate.

**Error traps**

- Treating 67% → 33% as "twice as fast". Halving only that function gives $200/400 = 50\%$ in the session service.
- Reading a newly wide frame as a regression when only the total shrank.
- Expecting more worker threads to speed up work that passes through one lock.
- Calling a claim confirmed because one number improved while another prediction failed.
