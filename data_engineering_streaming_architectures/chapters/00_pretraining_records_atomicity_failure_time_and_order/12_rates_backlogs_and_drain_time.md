## Rates, Backlogs, and Drain Time

### Advance Organizer

**Goal.** Given how fast records arrive and how fast they can be processed, you will work out how many are left waiting and how long it takes to clear them.

**Prerequisite refresher.** You can rearrange one equation, so from $600 = 200 \times t$ you get $t = 600 / 200 = 3$.

**Use this when** work arrives over time and something finishes it at a limited speed, such as rows waiting to be processed after a traffic spike (a stretch of unusually fast arrivals).

Three ideas carry the whole unit:

| Term | Plain meaning | Symbol | Unit |
| --- | --- | --- | --- |
| **Arrival rate** | How many records come in each second | $a$ | records/s |
| **Processing rate** | The most records the system can finish each second | $p$ | records/s |
| **Backlog** | Records that have arrived but are not finished | $B$ | records |

The processing rate is also called **capacity**. All numbers in this unit are made-up teaching values, and the results follow from arithmetic alone.

> [!question] Entry Prediction  
> A worker (a program that processes records) can finish 500 records per second. Normally 400 arrive per second. A spike raises arrivals to 900 per second for 60 seconds, then they return to 400.
>
> Nothing is waiting before the spike. How long **after the spike ends** is the backlog gone: immediately, 60 seconds, or something else? Write down a number before opening the answer.

> [!check]- Answer & Why  
> **240 seconds**, which is four times as long as the spike.
>
> During the spike, work piles up at 400 records per second. Afterward, the worker gains on the pile at only 100 records per second, because most of its capacity still goes to new arrivals. The worked example shows each step.

### Conceptual Why + Worked Example

#### The one idea underneath

Every record that arrived is either finished or still waiting. So the backlog changes only through the difference between what comes in and what gets finished.

```mermaid
flowchart LR
    A["New records arrive<br/>(a per second)"] --> B["Backlog<br/>(B records waiting)"]
    B --> P["Worker finishes<br/>(at most p per second)"]
    P --> D["Done"]
```

While there is enough work to keep the worker fully busy:

$$
B_{\text{end}} = B_{\text{start}} + (a - p) \times t
$$

- If $a > p$, the backlog **grows** by $a - p$ each second.
- If $a < p$, the backlog **shrinks** by $p - a$ each second, until it reaches zero.
- If $a = p$, the backlog **stays the same size**.

The difference $p - a$, when positive, is the **spare capacity**: the part of the worker's speed not used up by new arrivals. Only this part can reduce old work. That gives:

$$
\text{drain time} = \frac{B}{p - a}
$$

The units confirm it: records divided by records per second gives seconds.

#### Worked example

**Given:** $p = 500$. Normal $a = 400$. Spike $a = 900$ for 60 s. Starting backlog is 0.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Before the spike | $400 < 500$, so $B = 0$ | The worker finishes 400 per second because only 400 are there to finish |
| 2. Growth during spike | $900 - 500 = 400$ records/s | The worker is fully busy, and the excess has to wait |
| 3. Backlog at spike end | $0 + 400 \times 60 = 24{,}000$ | Growth rate times duration |
| 4. Spare capacity afterward | $500 - 400 = 100$ records/s | New arrivals still take 400 of the 500 |
| 5. Drain time | $24{,}000 / 100 = 240$ s | Only spare capacity removes old work |
| 6. Total time from spike start | $60 + 240 = 300$ s | Add the growth period to the drain period |

**Independent check.** Count everything over the 300 seconds.

- Arrived: $900 \times 60 + 400 \times 240 = 54{,}000 + 96{,}000 = 150{,}000$
- Finished: $500 \times 300 = 150{,}000$

The two totals match, so nothing is left waiting.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 300" width="100%" role="img">  
<title>Backlog over time: fast rise, slow drain (svg_diagram)</title>  
<line x1="80" y1="250" x2="570" y2="250" stroke="currentColor" stroke-width="1" />  
<line x1="80" y1="250" x2="80" y2="30" stroke="currentColor" stroke-width="1" />  
<line x1="176" y1="50" x2="176" y2="250" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
<line x1="80" y1="50" x2="176" y2="50" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" />  
<polyline points="80,250 176,50 560,250" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="72" y="54" text-anchor="end">24,000</text>  
<text x="72" y="254" text-anchor="end">0</text>  
<text x="80" y="268" text-anchor="middle">0 s</text>  
<text x="176" y="268" text-anchor="middle">60 s</text>  
<text x="560" y="268" text-anchor="middle">300 s</text>  
<text x="86" y="120">+400/s</text>  
<text x="186" y="44">spike ends: backlog is at its peak</text>  
<text x="380" y="140">draining at 100/s</text>  
<text x="80" y="20">backlog (records)</text>  
<text x="325" y="290" text-anchor="middle">time since spike began</text>  
</g>  
</svg>

> **Misconception: "The backlog disappears when the spike ends."**  
> The end of the spike is when the backlog is **largest**. Ending the spike only stops the growth. Clearing the pile takes spare capacity and time.

#### Run it yourself

This loop moves forward one second at a time. `min(x, y)` picks the smaller number, and `range(1, 361)` counts from 1 to 360.

```python
capacity = 500
backlog = 0

for second in range(1, 361):
    arrivals = 900 if second <= 60 else 400
    available = backlog + arrivals          # old work plus new work
    finished = min(capacity, available)     # cannot finish more than exists
    backlog = available - finished
    if second in (1, 60, 180, 299, 300, 301):
        print(second, backlog)
```

Save it as `drain.py` and run `python3 drain.py`. The expected output is:

```plaintext
1 400
60 24000
180 12000
299 100
300 0
301 0
```

#### Seeing it in a database

Suppose a PostgreSQL table `jobs` holds one row per record, with `status` set to `'pending'` until the work is finished and `'done'` afterward. The backlog is a count:

```sql
SELECT count(*) FROM jobs WHERE status = 'pending';
```

Two counts taken at different times give the **net** drain rate. If you read 24,000 and then 23,000 ten seconds later, the backlog is falling at $1{,}000 / 10 = 100$ records/s. At that pace, $23{,}000 / 100 = 230$ s remain.

### Faded Example

A worker finishes 250 records per second. Normal arrivals are 200 per second. A spike of 550 per second lasts **2 minutes**, starting with no backlog.

> [!question] Fill in the missing steps
>
> 1. Spike length in seconds: $2 \times 60 = 120$ s *(done for you)*
> 2. Growth rate during the spike: ______
> 3. Backlog when the spike ends: ______
> 4. Spare capacity after the spike: ______
> 5. Drain time: ______
> 6. Time from spike start until clear: ______
> 7. Check that total arrivals equal total finished: ______

> [!check]- Answer & Why  
> 2. $550 - 250 = 300$ records/s. Arrivals minus capacity is what piles up.  
> 3. $300 \times 120 = 36{,}000$ records. The time must be in seconds because the rate is per second.  
> 4. $250 - 200 = 50$ records/s. Subtract the **normal** arrival rate, because the spike is over.  
> 5. $36{,}000 / 50 = 720$ s, or 12 minutes.  
> 6. $120 + 720 = 840$ s, or 14 minutes.  
> 7. Arrived: $550 \times 120 + 200 \times 720 = 210{,}000$. Finished: $250 \times 840 = 210{,}000$.
>
> A 2-minute spike caused 12 more minutes of catching up. The small spare capacity is the reason.

### Boundary Conditions & Failure Modes

#### Capacity equal to the average is not enough

> **Misconception: "If I process at the average arrival rate, I will keep up."**

Set $p = 400$. Arrivals are 200 per second for 100 seconds, then 600 per second for 100 seconds. The average is exactly 400.

| Period | What happens | Backlog at end |
| --- | --- | --- |
| Quiet, $a = 200$ | Only 200/s can be finished, so half the capacity sits idle | 0 |
| Busy, $a = 600$ | $(600 - 400) \times 100$ piles up | 20,000 |

**Unused capacity cannot be saved for later.** Also, once a backlog exists, $a = p$ leaves zero spare capacity. The backlog then never shrinks for as long as that continues. You cannot divide by zero to get a drain time.

#### Averages hide bursts

A **burst** is a very short rush. Set $p = 500$ and let arrivals in four seconds be 900, 900, 0, 0. The average is 450, which is below capacity.

| Second | Arrivals | Finished | Backlog |
| --- | --- | --- | --- |
| 1 | 900 | 500 | 400 |
| 2 | 900 | 500 | 800 |
| 3 | 0 | 500 | 300 |
| 4 | 0 | 300 | 0 |

Arithmetic on the average predicts no waiting at all, yet 800 records were waiting at one point. A line of waiting records (a queue) can form even when the averages show spare capacity.

#### Other ways the formula breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Rates change over time | One formula cannot cover different rates | Split the timeline into periods and carry $B$ forward |
| The formula gives $B < 0$ | The backlog cleared before the period ended | Set $B = 0$, since work that has not arrived cannot be done early |
| The worker crashes | Capacity drops to 0 | Use $p = 0$ for the outage |
| Timed-out requests are retried | Retries add arrivals, including possible duplicates | Include them in $a$ |
| Some records take much longer | "Records per second" is no longer steady | Treat the estimate as rough and measure again |

### Exit Check (Unassisted Problem & Transfer)

Solve these without looking back.

> [!question] Unassisted problem  
> A worker finishes 400 records per second, and records arrive at 300 per second. The worker crashes and stays down for 5 minutes while records keep arriving. It then restarts at its usual speed.
>
> 1. How large is the backlog at restart?
> 2. How long after the crash began is it fully cleared?
> 3. What processing rate would clear it within 5 minutes of restarting?
> 4. What happens if it restarts at only 300 per second?

> [!check]- Answer & Why
>
> 1. $300 \times 300 = 90{,}000$ records. During the outage $p = 0$, so every arrival waits.
> 2. Spare capacity is $400 - 300 = 100$ records/s, so draining takes $90{,}000 / 100 = 900$ s. Adding the 300 s outage gives **1,200 s, or 20 minutes**.
> 3. Rearrange $B / (p - a) = t$ to get $p = a + B/t = 300 + 90{,}000 / 300 = 600$ records/s. You must cover new arrivals **and** remove old work.
> 4. It never clears. Spare capacity is zero, so the backlog stays at 90,000 while these rates hold.

> [!question] Transfer: a new setting  
> A ferry terminal counter serves 45 people per minute. A bus drops off 200 people at once every 5 minutes, and nobody else arrives. A report says: "Arrivals average 40 per minute, below the 45 we can serve, so no line forms."
>
> Is the report right? Find the longest line and when it clears. Then say what happens if buses come every 4 minutes.

> [!check]- Answer & Why  
> **The report is wrong.** The average is correct ($200 / 5 = 40$), but each bus creates a line of up to **200 people**.
>
> Between buses nobody arrives, so all 45 per minute goes to draining: $200 / 45 \approx 4.4$ minutes. The line clears shortly before the next bus. It does not grow from bus to bus, but it exists most of the time.
>
> With a bus every 4 minutes, the counter serves $45 \times 4 = 180$ of each 200. The line left over grows by **20 people per bus**, because the average arrival rate (50 per minute) now exceeds capacity.

### Retention Anchors

**Decision triggers**

| When you hear | Ask |
| --- | --- |
| "The spike is over" | How large is the backlog, and what is the spare capacity now? |
| "We can handle the average" | How much spare capacity is there, and how bursty are arrivals? |
| "When will we catch up?" | What is $B$, and what is $p - a$? |

**Invariant** (always true when no records are lost or added some other way): backlog = starting backlog + arrived − finished.

**Procedure:** split time into periods, find $a - p$ for each, carry the backlog forward, never go below zero, and compute drain time as $B / (p - a)$.

**Error traps**

- Dividing the backlog by $p$ instead of $p - a$.
- Using the spike's arrival rate for the period after the spike.
- Mixing minutes with records per second.
- Assuming idle time earlier can pay for a rush later.
