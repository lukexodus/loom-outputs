## Latency, Throughput and Percentiles by Hand

### Advance Organizer

**Where you are.** This is the first unit of systems performance. Before you can fix a slow **backend** (the server program that answers requests), you need numbers that say how slow it is, and for whom.

**What you need.** You can rearrange a single equation: if $X = N/T$, then $N = X \times T$.

**Problem solved.** A server log is a long list of times. By the end of this unit you can turn it into three kinds of numbers by hand:

| Number | Question it answers |
| --- | --- |
| **Latency** | How long did *one* request take? |
| **Throughput** | How many requests got finished per second? |
| **Percentile** | How slow was it for the slower users? |

> [!question] Entry Prediction  
> A server answers 100 requests. Normally each takes 10 ms (milliseconds, thousandths of a second). Today 98 still take 10 ms, but 2 take 1000 ms.
>
> Line up all 100 waiting times from shortest to longest. Call the 50th in line **p50** and the 99th in line **p99**.
>
> Compared with a normal day, predict what happens to p50, to p99 and to the average.

> [!check]- Answer & Why
>
> - **p50 stays at 10 ms.** Position 50 is deep inside the block of 98 fast requests.
> - **p99 jumps from 10 ms to 1000 ms.** The 2 slow requests occupy positions 99 and 100.
> - **The average rises from 10 ms to 29.8 ms**, because $(98 \times 10 + 2 \times 1000)/100 = 29.8$.
>
> A percentile reads **one position** in the line. The average blends **every value** together, so it lands on a number that no request experienced.

### Concrete-to-Abstract Model

#### A slow server you can read

Each request to this server locks a mutex, updates a shared table, unlocks and replies. Some requests also write an audit record to disk.

```c
pthread_mutex_lock(&table_lock);
update_table(req);
if (req->needs_audit)
    write_audit_log(req);   /* bug: slow disk write while holding the lock */
pthread_mutex_unlock(&table_lock);
send_reply(req);
```

The server notes the time when it receives a request (**start**) and when it has sent the reply (**end**). In C you would read these with `clock_gettime(CLOCK_MONOTONIC, ...)`, a clock that is never reset backward when someone changes the date.

Request r4 needs an audit record. It holds the lock during the slow write, so r5 and r6 have to wait for it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 300" width="100%" role="img" aria-label="Request timeline (svg_diagram): ten requests from 0 to 100 ms. r4, r5 and r6 are long bars that overlap while r4 holds the mutex.">  
<title>Request timeline (svg_diagram)</title>  
<rect x="228" y="24" width="224" height="228" fill="`#c8553d`" opacity="0.12" />  
<text x="340" y="16" text-anchor="middle" font-size="12" fill="currentColor">r4 holds the mutex (30–70 ms)</text>  
<g font-size="12" fill="currentColor">  
<text x="20" y="41">r1</text><text x="20" y="63">r2</text><text x="20" y="85">r3</text><text x="20" y="107">r4</text><text x="20" y="129">r5</text><text x="20" y="151">r6</text><text x="20" y="173">r7</text><text x="20" y="195">r8</text><text x="20" y="217">r9</text><text x="20" y="239">r10</text>  
</g>  
<g fill="`#4a7fb5`">  
<rect x="60" y="30" width="22.4" height="14" /><rect x="116" y="52" width="28" height="14" /><rect x="172" y="74" width="16.8" height="14" /><rect x="496.8" y="162" width="22.4" height="14" /><rect x="530.4" y="184" width="28" height="14" /><rect x="564" y="206" width="22.4" height="14" /><rect x="597.6" y="228" width="22.4" height="14" />  
</g>  
<g fill="`#c8553d`">  
<rect x="228" y="96" width="224" height="14" /><rect x="256" y="118" width="212.8" height="14" /><rect x="312" y="140" width="173.6" height="14" />  
</g>  
<g font-size="11" fill="currentColor">  
<text x="88" y="41">4 ms</text><text x="150" y="63">5 ms</text><text x="195" y="85">3 ms</text><text x="458" y="107">40 ms</text><text x="475" y="129">38 ms</text><text x="492" y="151">31 ms</text><text x="525" y="173">4 ms</text><text x="564" y="195">5 ms</text><text x="592" y="217">4 ms</text><text x="626" y="239">4 ms</text>  
</g>  
<path d="M60 254H620M60 254v5M172 254v5M284 254v5M396 254v5M508 254v5M620 254v5" stroke="currentColor" fill="none" />  
<g font-size="11" text-anchor="middle" fill="currentColor">  
<text x="60" y="273">0</text><text x="172" y="273">20</text><text x="284" y="273">40</text><text x="396" y="273">60</text><text x="508" y="273">80</text><text x="620" y="273">100</text><text x="340" y="292">time (ms)</text>  
</g>  
</svg>

Each bar's **length** is one request's latency. The **number of bars finished** in a stretch of time gives throughput.

#### From picture to procedure

```mermaid
flowchart LR
    L["Request log: start and end"] --> D["Latency = end - start"]
    D --> S["Sort, smallest first"]
    S --> R["Find rank k"]
    R --> P["Read p50 and p99"]
    L --> N["Count completed requests N"]
    L --> T["Choose time window T"]
    N --> X["Throughput = N / T"]
    T --> X
```

#### The rules that always hold

**Latency** is the time between two chosen stamps for one request:

$$
\text{latency} = \text{end} - \text{start}
$$

**Throughput** is completed requests divided by the length of the time window you watched:

$$
\text{throughput} = \frac{N}{T}
$$

**Percentile.** The p-th percentile (written p50, p99 and so on) is a value that at least p% of the samples are less than or equal to. A **sample** is one measured value, here one latency. To find it by hand, sort the $n$ samples and take the one at position (**rank**) $k$, counting from 1:

$$
k = \left\lceil \frac{p \times n}{100} \right\rceil
$$

The brackets $\lceil\ \rceil$ mean "round up to a whole number". This is called the **nearest-rank** method. Some tools instead estimate a value between two neighbouring samples, so their answers can differ slightly from yours.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the ten requests above

**Step 1: subtract, one request at a time.** *Why:* each user feels their own wait, so latency must be computed per request before anything is combined.

| Request | r1 | r2 | r3 | r4 | r5 | r6 | r7 | r8 | r9 | r10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Start (ms) | 0 | 10 | 20 | 30 | 35 | 45 | 78 | 84 | 90 | 96 |
| End (ms) | 4 | 15 | 23 | 70 | 73 | 76 | 82 | 89 | 94 | 100 |
| **Latency (ms)** | 4 | 5 | 3 | 40 | 38 | 31 | 4 | 5 | 4 | 4 |

**Step 2: sort.** *Why:* a percentile is a position in order of size. The log is in order of arrival, which says nothing about size.

$$
3,\ 4,\ 4,\ 4,\ 4,\ 5,\ 5,\ 31,\ 38,\ 40
$$

**Step 3: find the ranks.** *Why:* the rank converts "50% of requests" into a place in this particular list.

- p50: $k = \lceil 50 \times 10 / 100 \rceil = 5$. The 5th value is **4 ms**.
- p99: $k = \lceil 99 \times 10 / 100 \rceil = \lceil 9.9 \rceil = 10$. The 10th value is **40 ms**.

**Step 4: throughput.** *Why the window matters:* "10 requests" is not a rate until you say over how long. From the first start to the last end is 100 ms, or 0.1 s.

$$
\text{throughput} = 10 / 0.1 = 100 \text{ requests per second}
$$

**Step 5: compare with the average.** The latencies add to 138 ms, so the average is **13.8 ms**.

#### How many slow requests does it take to move p99?

With only 10 samples, p99 is simply the slowest one. This is true under nearest-rank whenever $n < 100$. Now take 100 requests, where fast means 4 ms and slow means 40 ms:

| Slow requests out of 100 | Average | p50 (rank 50) | p99 (rank 99) |
| --- | --- | --- | --- |
| 0 | 4.00 ms | 4 ms | 4 ms |
| 1 | 4.36 ms | 4 ms | 4 ms |
| 2 | 4.72 ms | 4 ms | **40 ms** |

The second slow request reaches position 99, and p99 becomes ten times larger. The rule:

- **p99 lands on a slow request once more than 1% of requests are slow.**
- **p50 does so only once more than 50% are slow.**

This is why a few slow requests move p99 far more than p50. The slow end of the sorted list is often called the **tail**.

Notice the limit too: a single slow request in 100 is invisible to p99. Report the maximum if you need to see it.

#### Faded practice: your turn

> [!question] Finish the analysis  
> A second log, with the first three latencies done for you:
>
| Request | A | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Start (ms) | 0 | 50 | 100 | 150 | 160 | 300 | 350 | 394 |
| End (ms) | 6 | 57 | 105 | 230 | 233 | 306 | 358 | 400 |
| Latency (ms) | 6 | 7 | 5 | ? | ? | ? | ? | ? |
>
> 1. Fill in the five missing latencies.
> 2. Sort all eight.
> 3. p50 has rank $\lceil 50 \times 8/100 \rceil = 4$. Read it, then find p99.
> 4. Compute throughput over the window from 0 to 400 ms.

> [!check]- Answer & Why
>
> 1. D = 80, E = 73, F = 6, G = 8, H = 6.
> 2. Sorted: 5, 6, 6, 6, 7, 8, 73, 80.
> 3. p50 is the 4th value, **6 ms**. For p99, $k = \lceil 7.92 \rceil = 8$, so p99 is **80 ms**.
> 4. $8 / 0.4\ \text{s} =$ **20 requests per second**. Dividing 8 by 400 gives requests per *millisecond*, so convert the units first.
>
> **Why not 6.5 ms for p50?** You may have learned to average the two middle values (6 and 7). Nearest-rank always returns a latency that really occurred. Either convention is usable if you state it and stick to it.

#### Misconception 1: "The average tells me what an unlucky user experiences"

In the ten-request log the average is 13.8 ms. No request took anywhere near that: seven took 3 to 5 ms and three took 31 to 40 ms. A user stuck behind the audit write waited 38 ms, nearly three times the average.

**Repair:** use p50 for the middle request, p99 for the slow end, and the maximum for the worst one observed. p99 is *not* the worst case.

#### Misconception 2: "Higher throughput automatically means lower latency"

Compare two servers. Server B collects requests and processes them together as a group, called a **batch**.

|  | Server A: one at a time | Server B: batched |
| --- | --- | --- |
| What happens | 4 requests run back to back, 5 ms each | 10 requests arrive at 0 ms and all finish at 20 ms |
| Latency of each | 5 ms | 20 ms |
| Window | 20 ms | 20 ms |
| Throughput | 200 per second | **500 per second** |

B finishes 2.5 times as many requests per second, yet each user waits 4 times as long.

The reverse blind spot also exists. Suppose you fix the bug so r4, r5 and r6 each take 4 ms. The last reply still goes out at 100 ms, so throughput stays at 100 per second, while p99 falls from 40 ms to 5 ms.

**Repair:** latency and throughput answer different questions. Measure both.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate reports: "After my change, throughput rose from 800 to 1200 requests per second and average latency is only 12 ms, so every user is better off."
>
> Explain why neither number supports "every user", and say what you would compute instead.

> [!check]- Answer & Why
>
> - **Throughput** counts completions per second. It can rise while individual waits grow, as when requests are held to form batches.
> - **Average latency** mixes fast and slow requests, so a small group with very long waits can hide behind many fast ones.
> - **Compute instead:** p50, p99 and the maximum from the raw latencies, before and after the change, using the same kind of workload and the same pair of timestamps.
>
> Even a better p99 would not prove that *every* user improved, because it says nothing about the slowest 1%.

> [!question] 2. Apply it to a new case  
> A file-upload service completes 200 requests in a 4 s window. Of these, 196 took 8 ms and 4 took 500 ms.
>
> 1. Find throughput, p50, p99 and the average.
> 2. A fix leaves only 2 slow requests. What is p99 now, and is the problem gone?
> 3. At the same throughput, how many requests would finish in 60 s?

> [!check]- Answer & Why
>
> 1. Throughput is $200/4 = 50$ per second. p50 is rank 100, so **8 ms**. p99 is rank 198. Positions 197 to 200 hold the slow requests, so p99 is **500 ms**. The average is $(196 \times 8 + 4 \times 500)/200 = 17.84$ ms.
> 2. Positions 199 and 200 are now the slow ones, so rank 198 reads **8 ms**. The problem is **not** gone: two users still wait 500 ms. They are exactly 1% of requests, which p99 cannot see. The maximum still shows them.
> 3. Rearranging $X = N/T$ gives $N = X \times T = 50 \times 60 =$ **3000 requests**.

### Retention Anchors

**Core primitives**

| Term | By hand |
| --- | --- |
| Latency | end − start, for each request |
| Throughput | completed requests ÷ window length |
| Percentile | sort, then take rank $\lceil p \times n / 100 \rceil$ |

**Causal edges**

- A slow action while holding a lock → requests behind it wait → their latencies grow.
- More than 1% of requests slow → p99 moves. p50 stays put until about half are affected, apart from small shifts.
- Grouping requests into batches can → raise throughput *and* raise latency.

**Boundary conditions**

- With fewer than 100 samples, nearest-rank p99 is just the maximum.
- Latency depends on where you put the two stamps. Server-side stamps leave out network travel and any waiting before the server recorded "start".
- Do not average the p99 values of two servers to get an overall p99. A percentile is a position in one sorted list, so pool the raw samples and sort again.
- These numbers show *that* requests were slow. They do not by themselves show *why*. The next unit starts on that by looking at what threads do while requests are in progress.
