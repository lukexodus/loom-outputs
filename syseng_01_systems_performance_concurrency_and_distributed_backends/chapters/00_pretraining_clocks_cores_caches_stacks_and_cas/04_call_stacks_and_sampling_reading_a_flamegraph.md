## Call Stacks and Sampling: Reading a Flamegraph

### Advance Organizer

**Where you are:** Pre-Training, unit 4. In ch00.it02 you learned that a thread is **Running** (on a core), **Runnable** (ready, waiting for a core) or **Blocked** (waiting for something such as a lock or disk). From C you know that functions call other functions and return to their callers.

**The problem this solves:** "The service is busy on CPU" does not tell you *which code* is keeping it busy. A backend may have thousands of functions, and guessing wastes days. This unit gives you a way to count where the CPU time goes and a picture for reading the counts.

**You will be able to:** draw a flamegraph by hand from a dozen snapshots and point to the code doing the most work itself.

> [!question] Entry Prediction  
> A tool takes 100 snapshots of a busy server thread, each recording which function is running and who called it.
>
> - In 3 snapshots, the chain of calls is **7 functions deep** and ends in `parse_date`.
> - In 60 snapshots, the chain is **3 functions deep** and ends in `checksum`.
>
> Which function would you speed up first? What does the depth of 7 tell you about time?

> [!check]- Answer & Why  
> Start with `checksum`. It was running in about 60 of 100 snapshots, so it accounts for roughly 60% of the CPU time observed. `parse_date` accounts for roughly 3%.
>
> Depth 7 says only that seven calls were nested at that moment. It says nothing about how long they ran. **How often** you catch code running tells you about time; **how deep** it sits does not.

---

### Concrete-to-Abstract Model

#### Grounded case: a slow order service

A C server handles each request like this:

```c
void handle_request(conn_t *c) {
    parse_request(c);   // read the request text
    check_auth(c);      // verify the caller's signature
    compress_body(c);   // shrink the reply before sending
}
```

Its 99th-percentile latency is too high, and its worker thread is Running almost all the time. Which call is responsible?

The **call stack** is the thread's current list of calls that have started but not yet returned. Each entry is a **frame**. If `worker` called `handle_request`, which called `compress_body`, the stack is:

```text
compress_body     <- top frame: executing right now
handle_request    <- waiting for compress_body to return
worker            <- bottom frame: where the thread started
```

#### Stack sample

A **stack sample** is a snapshot of one thread's whole call stack at one instant. A **profiler** is a tool that measures where a program spends its resources. A *sampling* profiler does this by taking stack samples at regular time intervals.

```mermaid
flowchart TD
    T["Worker thread"] --> Q{"Running on a core?"}
    Q -- "Yes" --> S["CPU profiler records one stack sample"]
    Q -- "No: Runnable or Blocked" --> N["CPU profiler records nothing"]
    S --> P["Collect many samples"]
    P --> M["Merge frames that share the same callers"]
    M --> F["Flamegraph: box width = number of samples"]
```

Why does counting work? If a function is on the stack for 40% of the CPU time, a snapshot taken at an arbitrary moment has about a 40% chance of catching it. So the share of samples **estimates** the share of CPU time. Twelve samples give only a rough estimate (one sample is over 8%). Real profiles use thousands.

#### The picture and its three rules

A **flamegraph** (devised by performance engineer Brendan Gregg) draws the merged samples as stacked boxes.

1. **Vertical position is call depth.** A box sits on top of its caller.
2. **Width is the share of samples** that contain that frame, reached through that same chain of callers.
3. **Left-to-right order carries no time information.** Sibling boxes are usually sorted by name.

#### Self time and total time

- **Total time** of a frame: samples where it appears **anywhere** in the stack. This is its width.
- **Self time** of a frame: samples where it is the **top** frame. This is the part of its top edge with nothing above it.

Total time includes the functions it called. Self time is its own code only.

**Invariant.** For any box:

$$
\text{total} = \text{self} + \text{sum of the totals of the boxes directly above it}
$$

Every sample has exactly one top frame, so all the self times add up to the number of samples.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: 12 samples to a flamegraph

The profiler returned these, in time order. Each line reads from the bottom frame (left) to the top frame (right).

| # | Stack sample |
| --- | --- |
| 1 | worker → handle_request → parse_request |
| 2 | worker → handle_request → compress_body → find_match |
| 3 | worker → handle_request → check_auth → verify_sig → hmac → sha_block |
| 4 | worker → handle_request → compress_body → find_match |
| 5 | worker → handle_request |
| 6 | worker → handle_request → compress_body |
| 7 | worker → handle_request → check_auth |
| 8 | worker → handle_request → compress_body → find_match |
| 9 | worker → handle_request → parse_request |
| 10 | worker → handle_request → compress_body → find_match |
| 11 | worker → handle_request → check_auth → verify_sig → hmac → sha_block |
| 12 | worker → handle_request → compress_body → find_match |

**Step 1: tally identical stacks.** *Why:* the picture depends on how many times each stack occurred, not when.

| Stack above `handle_request` | Count |
| --- | --- |
| check_auth | 1 |
| check_auth → verify_sig → hmac → sha_block | 2 |
| compress_body | 1 |
| compress_body → find_match | 5 |
| parse_request | 2 |
| (nothing) | 1 |

**Step 2: draw the shared bottom frames.** All 12 samples contain `worker` and `handle_request`, so each is 12 units wide. *Why:* samples with the same callers merge into one box.

**Step 3: place the callees, sorted by name.** `check_auth` is 1 + 2 = 3 wide, `compress_body` is 1 + 5 = 6 wide, and `parse_request` is 2 wide. That leaves 1 unit of `handle_request` uncovered. *Why:* in that sample, `handle_request` was running its own code.

**Step 4: repeat upward** until every stack is drawn.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 296" role="img" aria-label="Flamegraph of 12 stack samples (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Flamegraph of 12 stack samples (svg_diagram)</title>  
<rect x="0" y="0" width="760" height="296" fill="`#ffffff`" />  
<text x="380" y="24" text-anchor="middle" font-size="15" fill="`#111111`">12 stack samples, merged (svg_diagram)</text>  
<g stroke="`#ffffff`" stroke-width="2">  
<rect x="20" y="214" width="720" height="34" fill="`#f6b26b`" />  
<rect x="20" y="180" width="720" height="34" fill="`#f9cb9c`" />  
<rect x="20" y="146" width="180" height="34" fill="`#f4a582`" />  
<rect x="200" y="146" width="360" height="34" fill="`#fdd49e`" />  
<rect x="560" y="146" width="120" height="34" fill="`#fcbf7a`" />  
<rect x="20" y="112" width="120" height="34" fill="`#fdbb84`" />  
<rect x="200" y="112" width="300" height="34" fill="`#fc9f6b`" />  
<rect x="20" y="78" width="120" height="34" fill="`#fdd0a2`" />  
<rect x="20" y="44" width="120" height="34" fill="`#fcae91`" />  
</g>  
<g stroke="`#7f0000`" stroke-width="5">  
<line x1="22" y1="46" x2="138" y2="46" />  
<line x1="142" y1="148" x2="198" y2="148" />  
<line x1="202" y1="114" x2="498" y2="114" />  
<line x1="502" y1="148" x2="558" y2="148" />  
<line x1="562" y1="148" x2="678" y2="148" />  
<line x1="682" y1="182" x2="738" y2="182" />  
</g>  
<g text-anchor="middle" fill="`#111111`">  
<text x="380" y="236">worker · 12</text>  
<text x="380" y="202">handle_request · 12</text>  
<text x="110" y="168">check_auth · 3</text>  
<text x="380" y="168">compress_body · 6</text>  
<text x="620" y="168">parse_request · 2</text>  
<text x="80" y="134">verify_sig · 2</text>  
<text x="350" y="134">find_match · 5</text>  
<text x="80" y="100">hmac · 2</text>  
<text x="80" y="66">sha_block · 2</text>  
<text x="380" y="270">Width = number of samples. Height = call depth. Left to right is NOT time.</text>  
<text x="380" y="288" fill="`#7f0000`">Thick dark edges = self time</text>  
</g>  
</svg>

**Step 5: read off self and total.**

| Frame | Total | Self |
| --- | --- | --- |
| worker | 12 | 0 |
| handle_request | 12 | 1 |
| check_auth | 3 | 1 |
| verify_sig | 2 | 0 |
| hmac | 2 | 0 |
| sha_block | 2 | 2 |
| compress_body | 6 | 1 |
| find_match | 5 | **5** |
| parse_request | 2 | 2 |

**Check:** the self column sums to 0 + 1 + 1 + 0 + 0 + 2 + 1 + 5 + 2 = 12. In the picture, the dark edges together span the full width.

**Conclusion:** `find_match` has the most self time, 5/12 or about 42%. Making it free would remove at most about 42% of the sampled CPU time.

#### Misconception repair

**"The horizontal axis is time, running left to right."** It is not. Sample 1 caught `parse_request` first in time, yet its box is near the right. The five `find_match` samples (2, 4, 8, 10, 12) were spread across the run, yet form one box. Shuffle the 12 rows into any order and you get the same flamegraph. A wide box can be one long call or a million short ones; this picture cannot tell you which.

**"The tallest tower is the slowest code."** The tallest tower ends in `sha_block`, six frames high, but holds only 2 of 12 samples. `find_match` sits lower and holds 5. Adding a tiny wrapper function would make a tower taller while adding almost no work.

**The widest box is not automatically the answer either.** `worker` is as wide as the graph and has zero self time. It is wide because of what it calls.

#### Faded practice: a log-ingestion service

Step 1 is done for you. All 12 samples begin `worker → ingest`.

| Stack above `ingest` | Count |
| --- | --- |
| decode_record | 2 |
| decode_record → memcpy | 3 |
| store_record | 1 |
| store_record → memcpy | 2 |
| store_record → checksum | 4 |

> [!question] Your turn
>
> 1. Sketch the flamegraph. `worker` and `ingest` are each 12 wide.
> 2. Give the total and self time of `decode_record` and `store_record`.
> 3. Which single **box** on top has the most self time? Which **function** does?

> [!check]- Answer & Why  
> **Sketch,** bottom to top:
>
> - Rows 1 and 2: `worker` (12), then `ingest` (12).
> - Row 3: `decode_record` (5), `store_record` (7).
> - Row 4: `memcpy` (3) over `decode_record`; `checksum` (4) and `memcpy` (2) over `store_record`, in name order.
>
> **Totals and self:** `decode_record` has total 5 and self 2. `store_record` has total 7 and self 1. Self is what remains after subtracting the boxes above: 5 − 3 = 2, and 7 − 4 − 2 = 1.
>
> **Box versus function:** the box with the most self time is `checksum` (4). The function with the most self time is `memcpy` (3 + 2 = **5**). It appears twice because it has two different callers, so its boxes do not merge. When one function is called from many places, add up its boxes, or you can miss it.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why does a box's width estimate CPU time, even though the profiler never timed any function with a stopwatch?

> [!check]- Answer & Why  
> The profiler looks at the stack at regular intervals while the thread is Running. Code that occupies more of the CPU time is present at more of those moments, so it is counted more often. Width is that count as a share of all samples.
>
> It is an estimate, not a measurement of each call. With few samples it is rough, and brief code may not be caught at all. Absence from a profile does not prove code never ran.

> [!question] 2. Apply it to a new case  
> A payment service takes **200 ms** per request. For each request, its one handling thread is Running for **4 ms** and Blocked for **196 ms**, mostly in `fsync` (a call that waits until written data reaches the disk).
>
> Its CPU flamegraph shows `serialize` with 60% self time, in a short, wide box. A teammate says: "Remove that and requests will be 60% faster." What is the best possible new latency? Where should you look?

> [!check]- Answer & Why  
> The 60% is a share of **CPU samples**, not of request time. At best you save 0.6 × 4 ms = 2.4 ms, giving **197.6 ms**, about 1% faster. (This assumes the profile is representative of these requests.)
>
> The CPU profiler records nothing while the thread is Blocked, so the 196 ms of waiting is invisible in this picture. Look at the off-CPU time: what the thread is waiting on, starting with `fsync`.
>
> Reducing `serialize` could still save CPU capacity. It just cannot fix this latency.

---

### Retention Anchors

**Core primitives**

- **Stack sample:** one thread's chain of unfinished calls at one instant.
- **Frame width:** the share of samples containing that frame under the same callers.
- **Total time:** samples with the frame anywhere. **Self time:** samples with it on top.

**Causal edges**

- More CPU time in some code → caught in more samples → wider box.
- Wide box with little exposed top → the work is in its callees.
- Wide exposed top → that function's own code is using the CPU.
- One function with several callers → several boxes → add their self times.

**Boundary conditions**

- A CPU flamegraph leaves out Runnable and Blocked time. Some profilers sample all threads by elapsed real time instead, so check which kind you have.
- Some tools draw the graph upside down, with the bottom frame at the top.
- A **flame chart** looks similar but *does* put time on the horizontal axis. Check the axis before reading.
- If a function calls itself and appears twice in one sample, count that sample only once in the function's total.
- Box colour usually carries no meaning in the classic flamegraph. Check your tool's legend.

**Next:** ch00.it05, Lost Updates: Why `count++` Is Not One Step.
