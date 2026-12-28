## Follow One Order

### Advance Organizer

**Goal.** Follow one order from request to delivery, separate the time it is worked on from the time it sits, and find where most of the delay is.

**Use this when** something takes days to arrive, although the work on it seems to take only hours.

**What you already have:**

- **Work on a Path (ch00.it02):** an order travels through process steps, with a handoff each time it passes from one to the next.
- **Three Gauges of Flow (ch01.it04):** *throughput* is how many orders finish per unit of time, *work-in-progress* (WIP) is how many are inside the system, and *flow time* is how long one order spends there.
- **Counting Item-Minutes Two Ways (ch01.it05):** you can total the time items spend in a system item by item, or by counting how many are present over time.
- **Speeding Up the Wrong Station (ch02.it01):** making a step faster when it is not the bottleneck does not increase what the whole system can finish.

> [!question] Entry Prediction  
> A shop takes **40 working hours** (five 8-hour days) to deliver a custom engraved sign. Engraving one sign takes 30 minutes, and the engraving machine runs only about 2 hours a day. The owner wants to buy a machine that engraves twice as fast.
>
> 1. Will delivery time fall to about 20 hours, about 30 hours, or stay near 40?
> 2. Of the 40 hours, for how many do you think someone or something is working on the sign?

> [!check]- Answer & Why
>
> 1. **It stays near 40.** The new machine turns a 0.5-hour step into a 0.25-hour step, so it directly saves at most 0.25 hours. The engraver is idle most of the day, so it has no capacity shortage to relieve.
> 2. **About 2 hours**, as the log below shows. The other 38 are waiting. A natural first guess is that a long delivery means slow work, but here the work is a small part of the delivery.

### Conceptual Why + Worked Example

#### Why follow the order instead of the workers?

If you watch the **workers**, you see people designing, checking and packing, mostly on other orders. If you watch **one order**, you see what the customer experiences: short bursts of work separated by long stretches in trays and inboxes.

Every hour of the order's journey is spent in some state. If you account for all of those hours, any time you save has to come out of one of them. This shows the most a proposed fix could directly remove.

#### Step 1: Fix the start, the finish and the clock

We follow order 118. It starts when the order is received (hour 0) and ends when the sign is ready for pickup. The clock counts **working hours only**.

*Why:* without fixed end points and one clock, two people can measure the same order and get different answers.

#### Step 2: Follow the order

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![An order folder waits in a review tray while a designer and a finisher work on other orders and the engraving machine is idle.](Attachments/ch05_it01_v1.jpg)
*Watch the order, not the people: nobody is touching order 118.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

Keep your eye on **Order 118: sitting** in the **Review tray**. The designer and finisher can be busy with other orders, and the engraver can be idle, while this order goes nowhere. So write down when work on *this order* starts and stops at each step, and why it sat in between.

#### Step 3: Sort every stretch of time

Now one new term. **Value-adding time** is time when the order is actually being changed toward the finished thing that was asked for. The test is: *"Is the order itself becoming more finished right now?"*

That gives three bins:

- **Value-adding:** drawing the design, engraving, finishing.
- **Other hands-on:** someone handles or checks the order but does not move it closer to finished. A check can be necessary and still belong here.
- **Waiting:** nobody and nothing is working on it.

| From → to (hour) | Hours | What is happening to order 118 | Bin |
| --- | --- | --- | --- |
| 0 → 7 | 7 | In the designer's inbox behind earlier orders (the designer also covers the front counter) | Waiting |
| 7 → 8 | 1 | Design is drawn | Value-adding |
| 8 → 16 | 8 | Owner reviews drawings only every other morning | Waiting |
| 16 → 16.25 | 0.25 | Owner checks and approves the drawing | Other hands-on |
| 16.25 → 30 | 13.75 | Shop rule: approved drawings are engraved in the last two hours of the *next* day | Waiting |
| 30 → 30.5 | 0.5 | Sign is engraved | Value-adding |
| 30.5 → 39.75 | 9.25 | In the finisher's tray behind other orders | Waiting |
| 39.75 → 40 | 0.25 | Finished and packed | Value-adding |

#### Step 4: Add up and check

- Value-adding: $1 + 0.5 + 0.25 = 1.75$ hours
- Other hands-on: $0.25$ hours
- Waiting: $7 + 8 + 13.75 + 9.25 = 38$ hours

$$
1.75 + 0.25 + 38 = 40 \text{ hours}
$$

*Why check:* if the bins do not add to the flow time, you have missed a stretch or counted one twice.

#### Step 5: Compute flow efficiency

**Flow efficiency** is the share of the flow time that is value-adding. Use the same time unit on top and bottom.

$$
\text{flow efficiency} = \frac{\text{value-adding time}}{\text{flow time}} \times 100\%
$$

For order 118:

$$
\frac{1.75}{40} \times 100\% \approx 4.4\%
$$

For roughly 96% of its journey, the sign was not getting any more finished.

#### Step 6: Draw the value-stream map

A **value-stream map** is a diagram of an order's whole path, from request to delivery, showing every step, the time spent in it, and the waiting between steps. ("Value stream" means that whole path.) Fuller versions also show how information travels; the core version is enough here.

```mermaid
flowchart LR
    A([Order received, hour 0]) --> W1[/"WAIT 7 h: designer inbox"/]
    W1 --> D["Design 1 h: value-adding"]
    D --> W2[/"WAIT 8 h: review every other morning"/]
    W2 --> C["Approval 0.25 h: other hands-on"]
    C --> W3[/"WAIT 13.75 h: next-day engraving rule"/]
    W3 --> E["Engrave 0.5 h: value-adding"]
    E --> W4[/"WAIT 9.25 h: finisher tray"/]
    W4 --> F["Finish and pack 0.25 h: value-adding"]
    F --> Z([Ready, hour 40])
    classDef wait stroke-dasharray: 6 4
    class W1,W2,W3,W4 wait
```

The map shows the sequence. Drawing the same hours to scale shows their size.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 170" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Order 118: 40 working hours drawn to scale (svg_diagram)</title>  
<text x="20" y="16" fill="currentColor" font-size="13">Order 118 drawn to scale (svg_diagram)</text>  
<g fill="`#9ca3af`" fill-opacity="0.35" stroke="`#6b7280`">  
<rect x="20" y="70" width="112" height="40" />  
<rect x="148" y="70" width="128" height="40" />  
<rect x="280" y="70" width="220" height="40" />  
<rect x="508" y="70" width="148" height="40" />  
</g>  
<g fill="`#2563eb`">  
<rect x="132" y="70" width="16" height="40" />  
<rect x="500" y="70" width="8" height="40" />  
<rect x="656" y="70" width="4" height="40" />  
</g>  
<rect x="276" y="70" width="4" height="40" fill="`#d97706`" />  
<g stroke="currentColor" stroke-width="1">  
<line x1="140" y1="50" x2="140" y2="70" />  
<line x1="278" y1="50" x2="278" y2="70" />  
<line x1="504" y1="50" x2="504" y2="70" />  
<line x1="658" y1="36" x2="658" y2="70" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="76" y="94">wait 7 h</text>  
<text x="212" y="94">wait 8 h</text>  
<text x="390" y="94">wait 13.75 h</text>  
<text x="582" y="94">wait 9.25 h</text>  
<text x="140" y="46">Design 1 h</text>  
<text x="278" y="46">Check 0.25 h</text>  
<text x="504" y="46">Engrave 0.5 h</text>  
<text x="20" y="128">0</text>  
<text x="148" y="128">8</text>  
<text x="276" y="128">16</text>  
<text x="404" y="128">24</text>  
<text x="532" y="128">32</text>  
<text x="660" y="128">40</text>  
</g>  
<text x="674" y="32" fill="currentColor" text-anchor="end">Finish 0.25 h</text>  
<text x="20" y="156" fill="currentColor">Blue: value-adding. Orange: check. Grey: waiting. Scale: working hours.</text>  
</svg>

#### Step 7: Find the largest wait and ask why

The largest wait is before engraving: **13.75 of the 38 waiting hours**, or about 36%. The engraver has plenty of spare capacity, so the cause is not a slow machine. It is the next-day engraving rule, a **policy constraint**.

#### Step 8: Compare fixes on the same map

| Proposed fix | Estimated hours saved | New flow time | Flow efficiency |
| --- | --- | --- | --- |
| Engraver twice as fast | At most 0.25 | About 39.75 h | About 4.4% |
| Engrave soon after approval (wait falls from 13.75 h to about 0.75 h) | 13 | About 27 h | $1.75 / 27 \approx 6.5\%$ |

The rule change assumes the other waits stay the same. Treat that as a prediction, then follow more orders to test it.

#### Connect it to the three gauges

Suppose the shop steadily finishes 4 orders a day, which is 0.5 per working hour. By Little's Law:

$$
\text{WIP} = 0.5 \times 40 = 20 \text{ orders}
$$

The same law applied to hands-on time alone (2 hours per order) gives $0.5 \times 2 = 1$. On average, **one order is being handled and 19 are sitting**. If flow time falls to 27 hours at the same throughput, WIP falls to 13.5 orders.

### Faded Example

A bicycle repair shop uses a working-hour clock. A customer drops off a bike at hour 0 and it is ready at hour 24.

| Work | Start → end | Note |
| --- | --- | --- |
| Inspect and list faults | 3 → 3.25 | Nothing on the bike is changed |
| Phone customer for approval | 8 → 8.25 | Calls are made once a day |
| Repair | 20 → 21.5 | Parts are ordered once a day, at hours 8, 16 and so on, and arrive 4 hours later |
| Test ride | 23.75 → 24 | A check |

The first part is done for you. Inspection and the phone call are *other hands-on*. The first two waits are $3$ hours and $8 - 3.25 = 4.75$ hours.

> [!question] Complete the analysis
>
> 1. Sort the repair and the test ride into bins.
> 2. Find the last two waits.
> 3. Compute flow efficiency.
> 4. Name the largest wait and its cause.
> 5. Compare two fixes: (a) training that cuts repair time to 1 hour, with the mechanic already idle much of the day; (b) ordering parts as soon as the customer approves, with the repair starting when they arrive.

> [!check]- Answer & Why
>
> 1. Repair is **value-adding** because the bike becomes more finished. The test ride is **other hands-on** because it checks the bike without changing it.
> 2. Before repair: $20 - 8.25 = 11.75$ hours. Before the test ride: $23.75 - 21.5 = 2.25$ hours. Check: value-adding $1.5$, plus other hands-on $0.75$, plus waiting $21.75$, equals $24$.
> 3. $1.5 / 24 = 6.25\%$. Only the repair goes on top, not all the hands-on time.
> 4. The 11.75 hours before repair. Approval at 8.25 just misses the hour-8 parts order, so the order waits until hour 16, then 4 more hours for delivery.
> 5. Fix (a) directly saves at most **0.5 hours**. With fix (b), parts arrive at $8.25 + 4 = 12.25$ instead of 20, saving **7.75 hours**. If other waits stay the same, flow time becomes 16.25 hours and flow efficiency about $1.5 / 16.25 \approx 9.2\%$. Fix (b) wins because it shortens the long wait.

### Boundary Conditions & Failure Modes

#### When faster work *does* cut delay

"Speed up the work" is not always wrong. If work reaches a step faster than the step can finish it, a queue builds in front. Making that bottleneck faster raises its capacity and can remove far more waiting than the minutes saved on one order. Before judging a speed-up, ask: **is there a queue here because this step lacks capacity?**

#### When the measurement misleads

| Trap | What goes wrong | What to do |
| --- | --- | --- |
| Following only one order | Arrivals and work times vary, so that order may be unusual | Follow several and report the median and spread |
| Mixing clocks | Monday 9:00 to Friday 17:00 is 40 working hours but 104 calendar hours, giving 4.4% or about 1.7% for order 118 | Pick the clock that matches the promise to the customer, and state it |
| Equating value-adding with hands-on | Paint drying or software installing can change the order with nobody touching it | Apply the "becoming more finished?" test |
| Treating the percentage as a score | If design dragged on for 3 hours and delivery stayed at 40, the figure would rise to about 9.4% with no benefit | Judge fixes by flow time and quality too |
| Assuming every saved hour survives | The order may reach a later scheduled step early and simply wait there | Trace the change through to delivery |
| Adding overlapping work | If two pieces of work happen at once, simple addition counts the same hours twice | Use this method as taught only for steps in sequence |

#### When the fix adds delay

- **Keeping everyone busy.** If the designer produces drawings faster than the rest of the path takes them, finished orders per day do not rise. WIP and waiting do.
- **Adding stock between steps.** A pile of approved drawings before an engraver with spare capacity mostly adds waiting, and some drawings may become outdated if customers change their minds. A constraint buffer protects a bottleneck; a pile elsewhere may protect nothing.
- **Stopping at a person.** "The owner is slow" does not explain enough. Ask why the order can sit: Is review limited to certain mornings? Can anyone else approve? Does anything signal that a drawing has arrived?

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: a new laptop  
> A new employee's laptop is requested at hour 0 and handed over at hour 32 (working hours).
>
| Event | Start → end |
| --- | --- |
| IT records the request | 4 → 4.25 |
| Manager approves | 12 → 12.25 |
| Software installs, unattended | 26 → 28 |
| Technician sets up the user account | 29 → 29.5 |
| Employee signs for the laptop | 31.75 → 32 |
>
> Installs are started only twice a week. The technician has plenty of spare time.
>
> Compute flow efficiency and locate the largest wait. Which saves more: a tool that halves install time, or starting the install 1 hour after approval?

> [!check]- Answer & Why  
> **Value-adding:** install 2 hours plus account setup 0.5 hours, or 2.5 hours. The unattended install counts because the laptop is becoming ready. Recording, approving and signing do not change the laptop.
>
> **Flow efficiency:** $2.5 / 32 \approx 7.8\%$.
>
> **Largest wait:** from 12.25 to 26, or **13.75 hours**, caused by the twice-a-week rule.
>
> **Comparison:** halving the install saves at most 1 hour. Starting at 13.25 instead of 26 saves 12.75 hours. If other waits stay the same, flow time becomes 19.25 hours and flow efficiency about 13.0%. The rule change targets where the time is.

> [!question] Transfer: the paint booth  
> A furniture shop's longest wait is in front of its single paint booth. Each day 9 orders arrive at the booth, and it can paint 8, at 1 hour each in an 8-hour day. About 20 orders are now queued. A manager says, "Faster painting can't matter. Painting is a tiny part of delivery time." A process change would cut painting to 0.8 hours with the same quality.
>
> Is the manager right? What happens to the queue?

> [!check]- Answer & Why  
> **The manager is wrong in this case.** The booth is a bottleneck: demand of 9 a day exceeds capacity of 8, so the queue grows by about 1 order a day. The 20 queued orders represent about $20 / 8 = 2.5$ days, or 20 working hours, of waiting.
>
> At 0.8 hours each, capacity is $8 / 0.8 = 10$ orders a day. If arrivals stay at 9, the queue now **shrinks** by about 1 a day and takes about 20 working days to clear the extra 20. Recovery is gradual, but the eventual reduction in waiting can be far larger than the 0.2 hours saved directly.
>
> Utilization would still be $9 / 10 = 90\%$, so uneven arrivals could still create queues. Also check that the booth is not losing time to avoidable stops.
>
> The difference from the sign shop is the **cause of the wait**: there it was a scheduling rule at a mostly idle engraver; here it is too little capacity.

### Retention Anchors

**Decision triggers**

- Delivery takes days but the work takes hours: **follow one order**.
- Someone proposes faster work: **check the minutes saved directly, then ask whether the step has a capacity queue**.
- A long wait appears: **find the rule or capacity shortage that lets the order sit**.

**Invariants** (for steps in sequence, on one clock)

- Value-adding time + other hands-on time + waiting = flow time.
- Flow efficiency = value-adding time ÷ flow time.

**Error traps**

- Busy people do not mean your order is moving.
- A necessary check is not automatically value-adding, and "not value-adding" does not mean "delete it".
- The longest wait tells you where to investigate first. It does not by itself tell you the cause.
