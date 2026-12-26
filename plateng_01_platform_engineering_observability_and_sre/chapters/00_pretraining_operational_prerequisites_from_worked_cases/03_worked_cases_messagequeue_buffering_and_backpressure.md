## Worked Cases: Message-Queue Buffering and Backpressure

### Advance Organizer

This is the third pre-training unit. It covers a structure you will meet throughout platform engineering: work that **arrives** in one place and gets **done** in another, with a waiting line between them.

It solves a specific problem. The part of a system that receives work and the part that finishes it rarely move at the same speed. A waiting line absorbs the difference, but only up to a point, and this unit is about finding that point.

**Refreshers**

- From ch00.it01: p50, p95 and p99 are positions in a sorted list of measurements, and the slow tail can be bad while the mean looks fine.
- From basic programming: you will use a loop, a list and a few conditionals.

By the end, you can write a simulation of a waiting line and predict its length, waiting time, overflow, and effect on whoever is adding work.

> [!question] Entry Prediction  
> A photo site receives **5 uploads every second**. One worker makes thumbnails (small preview images) at **3 per second**. Each upload joins a line, first come, first served, and the line has no size limit. The line starts empty.
>
> After 60 seconds: **about how many uploads are waiting**, and **about how long** will an upload that arrives right then wait for its thumbnail? Write down two numbers.

> [!check]- Answer & Why  
> **About 120 waiting, and about 40 seconds of waiting.** (The exact simulation below gives 123 and 41.)
>
> Each second, 5 join and 3 leave, so the line grows by 2. Over 60 seconds that is about $2 \times 60 = 120$. A new upload stands behind all of them, and they leave at 3 per second, so $120 / 3 = 40$ seconds.
>
> If you guessed "under a second, because the worker takes a third of a second per photo", you counted the **work** time and left out the **waiting** time.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete failure trace

Users report that thumbnails "take forever". Here is what the service recorded:

```text
second   uploads_in/s   thumbnails_out/s   jobs_waiting   wait_for_newest_job
     1        5              0                  5               2 s
     2        5              3                  7               3 s
    10        5              3                 23               8 s
    60        5              3                123              41 s
   300        5              3                603             201 s
```

Nothing in the first two rate columns changes after second 2. Nothing has broken, and the worker is busy and finishing jobs at its normal speed. Yet the wait has passed three minutes and is still climbing.

#### Step 2: Name the parts

- A **producer** is the part that creates work. Here it is the web server that receives uploads.
- A **message** (or **job**) is one piece of work, such as "make a thumbnail for photo 8812".
- A **queue** is the waiting line that holds messages. Ours is **first in, first out** (FIFO): the oldest message leaves first.
- A **consumer** is the part that takes messages from the queue and does the work. Here it is the worker.
- **Depth** is the number of messages in the queue right now.

```mermaid
flowchart LR
  P["Producer<br/>web server<br/>arrival rate A"] -->|"add job at back"| Q["Queue<br/>first in, first out<br/>holds up to K jobs"]
  Q -->|"take job from front"| C["Consumer<br/>thumbnail worker<br/>service rate S"]
  Q -.->|"when full: wait or refused"| P
```

Two speeds control everything:

- The **arrival rate** $A$ is how many messages the producer offers per unit of time.
- The **service rate** $S$ is how many messages the consumer **can** finish per unit of time. If the queue is nearly empty, it finishes fewer only because there is less to do.

#### Step 3: Slice time into ticks

A **tick** is one fixed step of simulated time (here, 1 second). This unit uses one rule for the order of events inside a tick:

1. The consumer takes up to $S$ messages from the front.
2. The new arrivals then join at the back.

Other orderings are valid and shift some numbers by one tick, so always state yours.

| Tick | Depth at start | Served | Arrivals | Depth at end |
| --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 5 | 5 |
| 2 | 5 | 3 | 5 | 7 |
| 3 | 7 | 3 | 5 | 9 |
| 4 | 9 | 3 | 5 | 11 |

#### Step 4: The abstract rule

A real queue has a limit, whether you chose it or not. A **bounded queue** has a stated maximum depth, its **capacity** $K$. When it is full, something has to give.

$$
\text{served} = \min(S,\ \text{depth}_{\text{start}})
$$

$$
\text{admitted} = \min(A,\ K - (\text{depth}_{\text{start}} - \text{served}))
$$

$$
\text{depth}_{\text{end}} = \text{depth}_{\text{start}} - \text{served} + \text{admitted}
$$

Here $\min$ means "the smaller of the two". The $A - \text{admitted}$ messages that did not fit are the **overflow**.

**Waiting time.** If a message joins at position $p$ (counting from the front, starting at 1), and the consumer stays busy, then:

$$
\text{wait} = \lceil p / S \rceil \text{ ticks}
$$

The brackets $\lceil\ \rceil$ mean "round up". Position 7 with $S = 3$ waits 3 ticks: two full rounds of 3, then the third round.

#### Step 5: Worked example in code (capacity 20)

```python
def simulate(ticks, arrive, serve, capacity):
    queue = []      # arrival tick of each waiting job; index 0 is the front
    waits = []      # waiting time of each finished job
    refused = 0
    for t in range(1, ticks + 1):
        # 1. consumer takes from the front
        for _ in range(min(serve, len(queue))):
            born = queue.pop(0)
            waits.append(t - born)
        # 2. producer offers new jobs at the back
        for _ in range(arrive):
            if len(queue) < capacity:
                queue.append(t)
            else:
                refused += 1
        print(t, len(queue), refused)   # tick, depth, total refused
    return waits

simulate(12, arrive=5, serve=3, capacity=20)
```

The last five lines it prints are:

```text
8 19 0
9 20 1
10 20 3
11 20 5
12 20 7
```

Why each step happens:

1. **Ticks 2 to 8:** depth rises by $5 - 3 = 2$ per tick, because that is the difference between what enters and what leaves.
2. **Tick 9:** after serving, 16 are waiting. Only 4 of the 5 arrivals fit, so 1 is refused.
3. **Tick 10 onward:** serving frees exactly 3 places, so 3 are admitted and 2 are refused, every tick. The system has settled into a repeating pattern.
4. **Waiting:** in that pattern, new jobs join at positions 18, 19 and 20, so they wait 6 or 7 seconds. The wait has stopped growing.

#### Step 6: Faded example (your turn)

> [!question] Faded Step 1: finish the table  
> Now $A = 4$, $S = 3$, $K = 6$, starting empty.
>
| Tick | Depth at start | Served | Admitted | Refused | Depth at end |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 4 | 0 | 4 |
| 2 | 4 | 3 | 4 | 0 | 5 |
| 3 | ? | ? | ? | ? | ? |
| 4 | ? | ? | ? | ? | ? |
| 5 | ? | ? | ? | ? | ? |
>
> Then state how long a job admitted at tick 5 waits.

> [!check]- Answer & Why
>
| Tick | Depth at start | Served | Admitted | Refused | Depth at end |
| --- | --- | --- | --- | --- | --- |
| 3 | 5 | 3 | 4 | 0 | 6 |
| 4 | 6 | 3 | 3 | 1 | 6 |
| 5 | 6 | 3 | 3 | 1 | 6 |
>
> From tick 4 the queue refuses $A - S = 1$ job per tick. Jobs admitted at tick 5 join at positions 4, 5 and 6, and $\lceil p/3 \rceil = 2$ for all three, so each waits **2 ticks**.

### First-Principles Mechanism & Misconceptions

#### Why the queue grows

Depth has one way in (arrivals) and one way out (the consumer). Depth is therefore the running total of the difference. While the queue is not full and the consumer has work:

$$
\text{change in depth per tick} = A - S
$$

**Capacity $K$ does not appear in that formula.** It only decides where the growth stops.

| Condition | What happens to depth | What an existing backlog (pile of unfinished jobs) does |
| --- | --- | --- |
| $A < S$ | Stays low; brief bursts pile up | Drains at $S - A$ per tick |
| $A = S$ | Stays wherever it is | Never drains |
| $A > S$, sustained | Grows by $A - S$ per tick | Grows until the limit |

#### Misconception: "A bigger queue fixes a consumer that is too slow"

> [!question] Predict  
> Refusals started at tick 9, so the team raises $K$ from 20 to 200. Traffic stays at $A = 5$, $S = 3$ for 10 minutes (600 ticks). What happens to refusals and to waiting time?

> [!check]- Answer & Why  
> **Refute.** Run the same simulation with a different capacity:
>
| Capacity | First refusal | Refused per tick afterwards | Wait once full | Total refused in 600 ticks |
| --- | --- | --- | --- | --- |
| 20 | tick 9 | 2 | 6 to 7 s | 1183 |
| 200 | tick 99 | 2 | 66 to 67 s | 1003 |
>
> The bigger queue saved $1183 - 1003 = 180$ jobs, which is exactly the extra space ($200 - 20$). It saved them **once**. Those 180 jobs were not finished any sooner; they are sitting in the line. In exchange, the wait grew about tenfold.
>
> **Why.** Space lets you store work. Only the consumer finishes work.
>
> **Repair.**
>
> - For sustained overload, **raise $S$** (a faster or an additional consumer) or **lower $A$** (accept less work).
> - With a second worker, $S = 6$. A backlog of 200 then drains at $6 - 5 = 1$ per tick, taking 200 ticks.
> - Choose $K$ from the longest wait you can accept: roughly $K \le S \times \text{max wait}$. With $S = 3$ and a 10-second limit, $K = 30$.

#### Backpressure: what a full queue does to the producer

**Backpressure** is a signal from a full queue that slows or stops the producer. It takes two common forms:

- **Block:** the producer is made to wait until there is space.
- **Refuse:** the producer is told "full" immediately, and must handle a job that was not accepted.

Blocking has a boundary condition that matters. Ask whether the producer is **able to slow down**.

- A batch import reading 10,000 records from a file can slow down. It simply reads the next record later, and settles to the consumer's speed. It takes about $10000 / 3 \approx 3334$ seconds, whether $K$ is 20 or 200.
- A web server cannot make users stop uploading. If it is blocked, jobs pile up **inside the producer**, outside the queue.

> [!question] Faded Step 2: make the producer block  
> Complete the two blanked lines' logic. `outside` holds jobs the producer has received but cannot yet put in the queue.
>
> 
>
```python
def simulate_blocking(ticks, arrive, serve, capacity):
    queue, outside, waits = [], [], []
    for t in range(1, ticks + 1):
        for _ in range(min(serve, len(queue))):
            waits.append(t - queue.pop(0))
        outside += [t] * arrive        # uploads keep arriving
        while ______:                  # blank 1
            queue.append(______)       # blank 2
        print(t, len(queue), len(outside))
    return waits
```
>
> Then predict: with $A = 5$, $S = 3$, $K = 20$, how large is `outside` at tick 60?

> [!check]- Answer & Why  
> Blank 1: `outside and len(queue) < capacity`. Blank 2: `outside.pop(0)`.
>
> `pop(0)` moves the **oldest** held job first and keeps its original arrival tick, so its wait includes the time spent outside.
>
> At tick 60, `outside` holds **103** jobs and the queue holds 20. The total is $103 + 20 = 123$, the same as the unlimited queue in the trace. Blocking did not remove the backlog. It moved it, so watching queue depth alone would hide most of it.

### Contrasting Cases

|  | Case A: short burst | Case B: sustained overload | Case C: backlog with no spare speed |
| --- | --- | --- | --- |
| Traffic | $A = 2$, then 8 for 10 s, then 2 | $A = 5$ forever | A backlog of 40, then $A = 4$ |
| Consumer | $S = 4$ | $S = 3$ | $S = 4$ |
| Result | Depth peaks at 44, back to 2 after 21 s | Depth grows until full | Depth stays at 40 |
| Does a bigger queue help? | **Yes**, if it was too small to hold the burst | **No** | **No** |
| What it needs | $K \ge 44$, and users who accept up to 11 s | More service rate or fewer arrivals | Spare service rate ($S > A$) |

Case A is what queues are good at: absorbing a **temporary** excess that the consumer can repay later.

Now compare what happens at the limit, including one **non-example**:

| Design when demand exceeds capacity | Does the producer get a signal? | Backpressure? | Cost |
| --- | --- | --- | --- |
| Block the producer | Yes, it is made to wait | Yes | The producer slows, or piles up jobs itself |
| Refuse the new job | Yes, "full" | Yes | Some work is not accepted |
| **Non-example:** silently discard the job | No | **No** | Work vanishes and the producer believes it succeeded |
| **Non-example:** no capacity limit | No | **No** | Waiting grows for as long as the overload lasts |

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> In two sentences, explain why raising $K$ cannot fix $A > S$. What does raising $K$ change?

> [!check]- Answer & Why  
> Depth grows by $A - S$ per tick, and $K$ is not part of that difference, so any finite queue eventually fills. A larger $K$ delays the first refusal and allows a longer wait, saving only as many jobs as the extra space.

> [!question] 2. Discrimination  
> Which of these is solved by a bigger queue?  
> (a) Receipts arrive at 50/s for one minute each noon, otherwise 5/s. The sender handles 20/s, and receipts may be hours late.  
> (b) Sensor readings arrive at 30/s all day. The recorder handles 25/s.

> [!check]- Answer & Why  
> **Only (a).** The excess is temporary: about $(50 - 20) \times 60 = 1800$ jobs pile up and drain at $20 - 5 = 15$ per second, in about two minutes. The queue must hold a little over 1800.
>
> In (b) the excess never ends. The backlog grows by 5 per second, which is 18,000 in an hour.

> [!question] 3. Novel transfer  
> A clinic app produces 12 text-message reminders per second for 5 minutes. The sending gateway handles 8 per second. The queue holds 100 and refuses when full. Using this unit's tick order, find: the total refused, the wait once full, and what changes with $K = 1000$.

> [!check]- Answer & Why
>
> - Offered: $12 \times 300 = 3600$.
> - Served: nothing in tick 1, then 8 in each of 299 ticks, so $8 \times 299 = 2392$.
> - Still queued at the end: 100.
> - **Refused:** $3600 - 2392 - 100 = 1108$.
> - **Wait once full:** $\lceil 100/8 \rceil = 13$ s.
>
> With $K = 1000$: refused is $3600 - 2392 - 1000 = 208$, but the wait once full becomes $1000/8 = 125$ s. Whether that is better depends on how late a reminder can be and still be useful.
>
> The check used here: **offered = served + still waiting + refused**. Every job must be in exactly one of those places.

> [!question] 4. Spiral link: tails and error budgets  
> **(a)** Of 100 jobs, 90 waited 1 s. The other 10 arrived in one burst and waited 2, 3, 4, …, 11 s. Find the mean, p50, p95 and p99, taking the p-th percentile as position $p$ in this sorted list of 100.
>
> **(b)** The thumbnail service ($A = 5$, $S = 3$, queue full) has a target that 99% of uploads are accepted, over 30 days. What is the burn rate, and how long would a full budget last if this continued at steady traffic?

> [!check]- Answer & Why  
> **(a)** The burst waits sum to 65, so the mean is $(90 + 65)/100 = 1.55$ s. p50 is **1 s**, p95 is **6 s** (position 95 is the fifth burst job) and p99 is **10 s**. A short pile-up barely moves the mean and shows clearly in the tail.
>
> **(b)** It refuses 2 of every 5, a bad ratio of 40% against 1% allowed, so the burn rate is $40\% / 1\% = 40$. The budget lasts $30 / 40 = 0.75$ days, or **18 hours**.
>
> Note the trap: with $K = 200$, the first 98 seconds have **no refusals**, so an acceptance target looks perfect while waits are already about a minute. A queued service needs a target on waiting time as well as on acceptance.

### Retention Anchors

**Primitives**

- Producer adds work; queue holds it; consumer finishes it.
- $A$ is the arrival rate, $S$ the service rate, $K$ the capacity.
- Wait at position $p$ is $\lceil p/S \rceil$ ticks.

**Causal edges**

- $A > S$ → depth grows by $A - S$ per tick → waiting grows → queue fills.
- Full bounded queue → producer blocks or is refused → backpressure.
- Blocked producer that cannot slow its input → backlog moves upstream.
- $S > A$ → backlog drains at $S - A$ per tick.
- Larger $K$ → later refusals **and** longer possible waits.

**Refuted**

- ~~A bigger queue fixes a slow consumer.~~ It stores the shortfall; it does not finish it.
- ~~Low queue depth after adding blocking means the backlog is gone.~~ Check the producer side too.
