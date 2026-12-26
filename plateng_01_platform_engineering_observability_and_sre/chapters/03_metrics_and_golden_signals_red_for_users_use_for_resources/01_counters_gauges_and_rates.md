## Counters, Gauges and Rates

### Advance Organizer

In Chapter 2 you turned printed sentences into **structured events**: key-value records with stable field names that you can filter and group, usually one per request.

This chapter turns to **metrics**. A metric is a named number that a running service keeps in its memory and updates as it works. A separate program, the **collector**, reads that number on a schedule, for example every 15 seconds, and stores each reading with the time it was taken.

The problem this solves is answering "how fast are things happening, and how much is there right now?" from a few numbers. The catch is that a raw reading is easy to misread. This unit teaches you to read two kinds of number and to know what each one cannot tell you.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. Service A reports `errors_total = 9000`. Service B reports `errors_total = 40`. Which one is failing faster right now?
> 2. A collector reads a process's memory every 15 seconds and sees 200 MB, 200 MB, 200 MB, 200 MB. The limit is 512 MB. Could the process have been killed for running out of memory during that minute?

> [!check]- Answer & Why
>
> 1. **You cannot tell from one reading each.** `errors_total` is a running total. Suppose that 60 seconds later A still says 9000 and B says 340. A had no new errors. B is failing at 300 / 60 = 5 errors per second.
> 2. **Yes.** The collector saw four instants. The memory could have shot up, triggered the kill, and settled back to 200 MB after a restart, all between two of them.

### Intuition to Formalism

#### Concrete: two kinds of number

A car has an **odometer** (total distance driven) and a **fuel gauge** (fuel in the tank right now). The odometer only climbs. The fuel level rises and falls.

Here are both kinds inside a checkout service:

```python
metrics = {"requests_total": 0, "errors_total": 0, "requests_in_progress": 0}

def handle(request):
    metrics["requests_in_progress"] += 1      # goes up...
    try:
        process(request)
    except Exception:
        metrics["errors_total"] += 1          # only ever goes up
        raise
    finally:
        metrics["requests_total"] += 1        # only ever goes up
        metrics["requests_in_progress"] -= 1  # ...and back down
```

- A **counter** is a running total that only increases while the process is alive. `requests_total` and `errors_total` are counters.
- A **gauge** is a current amount that can go up or down. `requests_in_progress` is a gauge.

One place where the odometer picture **breaks**: a car keeps its mileage when you switch it off. A counter like this one lives in process memory, so a restart sets it back to zero.

#### Representational: what each one keeps

|  | Counter | Gauge |
| --- | --- | --- |
| Question it answers | How many have happened since the process started? | How much is there right now? |
| Movement during normal running | Up only | Up and down |
| After a restart | Starts again from 0 | Shows whatever is true in the new process |
| Activity between two readings | Included in the total | Not recorded |

#### Worked Example 1: a failure starting, seen in raw readings

The collector reads the checkout service every 15 seconds:

| Time | `requests_total` | `errors_total` | `memory_mb` | `requests_in_progress` |
| --- | --- | --- | --- | --- |
| 10:00:00 | 12,000 | 30 | 210 | 4 |
| 10:00:15 | 12,600 | 33 | 215 | 5 |
| 10:00:30 | 13,200 | 36 | 212 | 3 |
| 10:00:45 | 13,950 | 186 | 340 | 60 |
| 10:01:00 | 14,850 | 636 | 335 | 75 |

**Step 1: subtract neighbouring counter readings.** *Why:* the difference is how many things happened between those two times. The totals themselves mostly reflect how long the process has been running.

**Step 2: divide by the seconds that passed.** *Why:* this gives a speed per second, which you can compare across intervals of different lengths. This speed is the **rate**.

| Interval ending | Requests per second | Errors per second |
| --- | --- | --- |
| 10:00:15 | 600 / 15 = **40** | 3 / 15 = **0.2** |
| 10:00:30 | 600 / 15 = **40** | 3 / 15 = **0.2** |
| 10:00:45 | 750 / 15 = **50** | 150 / 15 = **10** |
| 10:01:00 | 900 / 15 = **60** | 450 / 15 = **30** |

**Step 3: connect to the error budget.** *Why:* "30 errors per second" means little until you compare it with what your target allows. Take a success target of 99%, which allows 1% to fail.

- At 10:00:15, the success ratio is (600 − 3) / 600 = 99.5%. The burn rate is 0.5% / 1% = **0.5**.
- At 10:01:00, the success ratio is (900 − 450) / 900 = 50%. The burn rate is 50% / 1% = **50**.

**Step 4: read the gauges as snapshots.** At 10:00:45 and 10:01:00, far more requests were in progress and memory was higher *at those two instants*.

**Step 5: state only what is supported.** Traffic and failures rose together. Client retries are one mechanism hypothesis. These numbers cannot confirm it. If events showed that the extra requests were all first attempts from new users, that would disconfirm it.

#### Worked Example 2: the same subtraction across a restart

Later, the process runs out of memory, is killed, and is restarted:

| Time | `requests_total` |
| --- | --- |
| 10:02:00 | 21,000 |
| 10:02:15 | 21,600 |
| 10:02:30 | 450 |
| 10:02:45 | 1,050 |

1. **10:02:00 to 10:02:15:** (21,600 − 21,000) / 15 = **40 per second**.
2. **10:02:15 to 10:02:30:** plain subtraction gives (450 − 21,600) / 15 = **−1,410 per second**. A negative number of requests is impossible. *Why it happened:* the counter restarted at zero.
3. **Repair:** the new process counted 450 requests from zero, so **at least** 450 happened in this interval. The rate is at least 450 / 15 = **30 per second**.
4. **Why "at least":** requests handled after the 10:02:15 reading but before the kill were counted only in the old process's memory, which is gone.
5. **10:02:30 to 10:02:45:** (1,050 − 450) / 15 = **40 per second**. Normal subtraction works again.

#### Abstract: the invariant rule

For two readings $c_1$ at time $t_1$ and $c_2$ at time $t_2$ of **one counter in one process**:

$$
\text{rate} = \frac{c_2 - c_1}{t_2 - t_1}
$$

If the process restarted between them:

$$
\text{rate} \ge \frac{c_2}{t_2 - t_1}
$$

```mermaid
flowchart TD
  A["Two readings of one counter"] --> B{"Restart in between?<br/>(value fell or start time changed)"}
  B -- "No" --> C["increase = c2 - c1"]
  B -- "Yes" --> D["increase is at least c2"]
  C --> E["Divide by t2 - t1"]
  D --> E
  E --> F["Result: average speed over the interval"]
```

### First-Principles Mechanism & Misconceptions

#### Why the two behave differently

A counter **accumulates**. Each request adds 1, and nothing subtracts it. A burst that starts and ends between two readings is still inside the second total.

A gauge is **overwritten**. When memory goes from 200 to 500 and back to 200, the current value keeps no trace of the 500.

#### Boundary conditions

- **A rate is an average.** An increase of 600 over 15 seconds gives 40 per second. It could have been 40 every second, or all 600 in one second and nothing for 14. The counter keeps the total and loses the timing inside the interval.
- **A restart can hide.** If the new process counts past the old value before the next reading, the value never appears to fall. Plain subtraction then **understates** what happened. Services therefore often report their process start time as a gauge. If it changed, treat the counter as restarted.
- **A restart affects the whole process.** If one in-memory counter shows a restart, all of that process's in-memory counters restarted, including any that still went up.

#### Misconception 1: "The counter's value is the current requests per second"

**Predict:** Service A shows `requests_total = 5,000,000`. Service B shows `2,000`. Which is busier?

**Refute:** read both again 60 seconds later.

| Service | First reading | 60 s later | Requests per second |
| --- | --- | --- | --- |
| A | 5,000,000 | 5,000,000 | **0** |
| B | 2,000 | 8,000 | **100** |

A has a huge total and is receiving nothing.

**Repair:** a counter's value answers "how many since the process started?" Speed comes only from **change divided by time**, so you need two readings.

#### Misconception 2: "A gauge read every 15 seconds shows every spike"

**Predict:** in the picture below, what memory values does the collector record?

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-label="Memory spikes to the limit and the process restarts between two readings, while all five readings show 200 MB">  
<title>Gauge sampling blind spot (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<text x="320" y="20" font-size="14" text-anchor="middle" fill="`#111111`">Gauge sampling blind spot (svg_diagram)</text>  
<rect x="330" y="50" width="135" height="200" fill="`#fdecc8`" />  
<line x1="60" y1="250" x2="610" y2="250" stroke="`#333333`" stroke-width="1.5" />  
<line x1="60" y1="40" x2="60" y2="250" stroke="`#333333`" stroke-width="1.5" />  
<line x1="60" y1="62" x2="610" y2="62" stroke="`#c0392b`" stroke-width="1.5" stroke-dasharray="6 4" />  
<text x="66" y="56" font-size="12" fill="`#c0392b`">memory limit 512 MB</text>  
<polyline points="60,177 348,177 393,62 393,235 447,177 600,177" fill="none" stroke="`#1f5fa8`" stroke-width="2.5" />  
<circle cx="60" cy="177" r="6" fill="`#111111`" />  
<circle cx="195" cy="177" r="6" fill="`#111111`" />  
<circle cx="330" cy="177" r="6" fill="`#111111`" />  
<circle cx="465" cy="177" r="6" fill="`#111111`" />  
<circle cx="600" cy="177" r="6" fill="`#111111`" />  
<text x="400" y="80" font-size="12" fill="`#111111`">killed here</text>  
<text x="397" y="270" font-size="12" text-anchor="middle" fill="`#111111`">between readings</text>  
<text x="128" y="165" font-size="12" text-anchor="middle" fill="`#111111`">readings: 200 MB</text>  
<text x="540" y="215" font-size="12" text-anchor="middle" fill="`#1f5fa8`">actual memory</text>  
<text x="60" y="270" font-size="12" text-anchor="middle" fill="`#111111`">0 s</text>  
<text x="195" y="270" font-size="12" text-anchor="middle" fill="`#111111`">15 s</text>  
<text x="330" y="270" font-size="12" text-anchor="middle" fill="`#111111`">30 s</text>  
<text x="465" y="290" font-size="12" text-anchor="middle" fill="`#111111`">45 s</text>  
<text x="600" y="270" font-size="12" text-anchor="middle" fill="`#111111`">60 s</text>  
</svg>

**Refute:** every reading is 200 MB. The climb to the limit, the kill and the restart all fit between the readings at 30 s and 45 s.

**Repair:** a gauge tells you values **at the instants it was read**, and nothing about the gaps. Your options are:

- **Read more often.** This shrinks the gap but does not remove it, and it produces more data to store.
- **Have the process keep a peak value**, the highest amount seen so far. This catches short spikes it manages to measure, but the peak is lost if the process dies before the next reading.
- **Count the consequence outside the process.** Whatever restarts the service can keep a restart counter, which survives the service's death.

The same blind spot applies to health probes: a failure shorter than the probe period can fall between two probes.

#### Faded Example A: one step is yours

A collector missed one reading, so these two are **30 seconds** apart.

| Time | `requests_total` | `errors_total` |
| --- | --- | --- |
| 10:05:00 | 30,000 | 200 |
| 10:05:30 | 31,800 | 290 |

The increases are 1,800 requests and 90 errors.

> [!question] Complete it  
> Find requests per second, errors per second, and the burn rate against a 99% success target.

> [!check]- Answer & Why
>
> - 1,800 / 30 = **60 requests per second**
> - 90 / 30 = **3 errors per second**
> - Success ratio = 1,710 / 1,800 = 95%, so the burn rate is 5% / 1% = **5**
>
> *Why 30:* divide by the time that actually passed. Using the usual 15 would double both rates. The burn rate would look unchanged, because the time cancels in a ratio, so it would not warn you of the mistake.

#### Faded Example B: most steps are yours

| Seconds | `requests_total` | `errors_total` |
| --- | --- | --- |
| 0 | 8,000 | 80 |
| 30 | 9,500 | 95 |
| 60 | 600 | 120 |
| 90 | 2,100 | 135 |

> [!question] Complete it  
> Find both rates for all three intervals. Look carefully at the middle one.

> [!check]- Answer & Why
>
| Interval | Requests per second | Errors per second |
| --- | --- | --- |
| 0 to 30 | 1,500 / 30 = 50 | 15 / 30 = 0.5 |
| 30 to 60 | at least 600 / 30 = 20 | at least 120 / 30 = **4** |
| 60 to 90 | 1,500 / 30 = 50 | 15 / 30 = 0.5 |
>
> *Why 120 and not 25:* `requests_total` fell, so the process restarted. That restarted `errors_total` too, even though its value rose from 95 to 120. The new process produced all 120 errors. Plain subtraction would hide most of them. In the new process, 120 of 600 requests failed (20%), which is a burn rate of 20 against a 99% target.

### Contrasting Cases

| Case | Kind | Why | What subtracting two readings gives |
| --- | --- | --- | --- |
| `jobs_completed_total` | Counter | A finished job stays finished | Jobs completed in between |
| `cache_misses_total` | Counter | Each miss adds 1 and is never removed | Misses in between |
| `memory_mb` | Gauge | Memory is allocated and freed | Net change only |
| `open_connections` | Gauge | Connections open and close | Net change only |
| **Non-example:** "requests in the last second" | Gauge, **not** a counter | It counts requests, but it goes down when traffic drops | Not the number of requests in between |

The last row matters. If the collector reads "requests in the last second" every 15 seconds, it sees 1 second and misses the other 14. A running total lets the reader work out the increase over any span between two readings.

The test is **not** whether the name sounds like counting. Ask: *can this go down while the process is running normally?* If yes, it is a gauge. If it is a running total that only rises until a restart, it is a counter.

`open_connections` reading 50 and then 50 again has a net change of zero. A thousand connections could have opened and closed in between.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A 3-second burst of traffic falls between two readings. Explain why a counter still includes it but a gauge of requests in progress may show nothing.

> [!check]- Answer & Why  
> The counter is a running total: each request in the burst added 1 and nothing removed it, so the next reading contains them all. The gauge holds only the present amount. It rose during the burst and fell again before anyone read it. The counter still cannot show that the requests arrived within 3 seconds.

> [!question] 2. Discrimination  
> Classify each as counter or gauge: (a) bytes written since the process started, (b) worker threads busy now, (c) payment timeouts since start, (d) age in seconds of the newest cache entry.

> [!check]- Answer & Why
>
> - (a) **Counter:** written bytes are only added to the total.
> - (b) **Gauge:** threads become busy and then free.
> - (c) **Counter:** a timeout that happened stays counted.
> - (d) **Gauge:** it grows with time but drops when a newer entry arrives, which is normal operation.

> [!question] 3. Novel transfer  
> An image service accepts jobs into an in-memory queue, and a consumer processes them.
>
| Seconds | `jobs_accepted_total` | `jobs_processed_total` |
| --- | --- | --- |
| 0 | 4,000 | 3,900 |
| 60 | 10,000 | 8,700 |
| 120 | 1,200 | 900 |
>
> Describe what happened in each interval. State what you know exactly, what is only a lower bound, and what you would check next.

> [!check]- Answer & Why  
> **0 to 60:** jobs arrived at 6,000 / 60 = 100 per second and were processed at 4,800 / 60 = 80 per second. Arrivals exceeded service, so unfinished jobs grew from 100 to 1,300, or 20 more each second on average.
>
> **60 to 120:** both counters fell, so the process restarted. The rates are **at least** 20 accepted and 15 processed per second. Since the restart, exactly 300 more jobs had been accepted than processed at the moment of the reading, because both counters began at zero together.
>
> **Check next:** the restart reason, since a growing in-memory queue could have pushed the process over its memory limit (a hypothesis, not yet shown). Memory readings and the external restart counter would help test it. Also check whether jobs waiting at the time of the restart were lost, which would be a silent failure. A bounded queue with backpressure would limit this growth.

> [!question] 4. Spiral link  
> `errors_total` is rising at 30 per second. A teammate asks, "Which users are affected?" Can the counter answer? What from Chapter 2 can? If you keep every error event and sample successes, which event counts can you compare directly with the counters?

> [!check]- Answer & Why  
> The counter cannot answer, because it is one total with no record of who caused each increment. Canonical request events can: filter on the error outcome and group by the user ID field.
>
> The number of **error** events over a time window should be close to the increase in `errors_total`, since every error is kept (window edges and lost logs can cause differences). The number of stored **success** events will be far below the true count because successes are sampled, so it cannot be compared directly with `requests_total`.

### Retention Anchors

**Primitives**

- **Counter:** a running total that only rises while the process lives, and returns to zero on restart.
- **Gauge:** a current amount that rises and falls.
- **Rate:** increase between two counter readings divided by the seconds between them.

**Causal edges**

- Counter accumulates → activity between readings stays in the total → its timing inside the interval is lost.
- Gauge is overwritten → a spike between readings leaves no trace in them.
- Process restarts → in-memory counters return to zero → the increase since the last reading is only a lower bound.

**Refuted misconceptions**

- ✗ "The counter's value is the current requests per second." ✓ You need two readings: change divided by time.
- ✗ "A 15-second gauge shows every spike." ✓ It shows only the instants it was read.
- ✗ "If a counter's value went up, it did not restart." ✓ A new process can count past the old value, so check the start time or other counters.
