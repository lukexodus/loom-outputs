## The Coffee Counter Collapse

### Advance Organizer

It is 8:07 at a coffee counter. The line reaches the door, the barista has not paused once, and a manager mutters, "She needs to speed up." By the end of this unit you will be able to test that claim with a small table, and to say what the line will do next.

**Goal.** Write and trace a minute-by-minute rule for line length, then predict whether a line **clears**, **holds** or **grows**.

**Three new terms**

| Term | Plain meaning | Symbol | Unit at our counter |
| --- | --- | --- | --- |
| **Arrival rate** | How many customers show up in each unit of time | $a$ | customers per minute |
| **Service capacity** | The *most* customers the counter can finish in each unit of time when people are waiting | $c$ | customers per minute |
| **Queue backlog** | Customers who have arrived and are not yet finished (the "line length" here) | $Q$ | customers |

**What you already know that we will use**

- **Rates:** "seconds per drink" can be flipped into "drinks per minute".
- **Steps and demand:** each customer's order is a work item, and demand is the work asking to be done.
- **Stocks and flows:** something that piles up (a stock) changes only through what flows in and what flows out, and here the line is the stock.
- **Update rules:** the ending value of one time step becomes the starting value of the next.
- **Graphs over time:** height shows how much there is, and steepness shows how fast it is changing.

**When this procedure applies:** work shows up over time, waits if it cannot be handled yet, and leaves once handled. Customers, support tickets and parcels awaiting packing all fit.

> [!question] Entry Prediction  
> At 8:00 nobody is waiting. One barista, working flat out, finishes one customer every 30 seconds. For 10 minutes, 3 customers arrive each minute. After 8:10, only 1 arrives each minute.
>
> Commit to an answer before reading on:
>
> 1. How many people are in line at 8:10?
> 2. When is the line gone?
> 3. Is the barista working slowly?

> [!check]- Answer & Why
>
> 1. **10 people.** She can finish 2 per minute while 3 arrive, so 1 extra person is left over each minute, for 10 minutes.
> 2. **8:20, not 8:10.** The end of the rush stops the line from growing, but the 10 people are still standing there. With 1 arriving and 2 served each minute, the line loses 1 person per minute.
> 3. **No.** She finishes 2 per minute, which is her full rate, during the whole time the line is building.

### Conceptual Why + Worked Example

#### Why the method works

A line is a stock. People flow in by arriving and flow out by being served. So its length now depends on two things: how long it was a moment ago, and what flowed in and out since.

```mermaid
flowchart LR
    A["Customers arrive<br/>arrival rate a"] -->|"adds to the line"| Q["Line<br/>queue backlog Q"]
    Q -->|"leaves the line"| S["Customers served<br/>at most c per minute"]
    Q -.->|"carried into the next minute"| Q
```

#### Step 1: Put both sides in the same units

The barista is described in *seconds per customer*, but arrivals are in *customers per minute*. You can only subtract rates that share a unit.

$$
c = \frac{60 \text{ seconds per minute}}{30 \text{ seconds per customer}} = 2 \text{ customers per minute}
$$

#### Step 2: Walk through the first minutes as people

*Why: seeing actual people move makes the rule obvious before it becomes symbols.*

- **Minute 1:** nobody is waiting, 3 arrive, 2 are served. **1 remains.**
- **Minute 2:** that 1 is still there, 3 more arrive (4 to serve), 2 are served. **2 remain.**
- **Minute 3:** 2 waiting plus 3 new makes 5, and 2 are served. **3 remain.**

#### Step 3: Organize it as a table

*Why: each row starts where the previous row ended, so nobody gets lost or counted twice.* Minute 1 means 8:00 to 8:01.

| Minute | Line at start | Arrive | Served | Line at end |
| --- | --- | --- | --- | --- |
| 1 | 0 | 3 | 2 | **1** |
| 2 | 1 | 3 | 2 | **2** |
| 3 | 2 | 3 | 2 | **3** |
| … | … | 3 | 2 | +1 each minute |
| 10 | 9 | 3 | 2 | **10** |
| 11 | 10 | **1** | 2 | **9** |
| 12 | 9 | 1 | 2 | **8** |
| … | … | 1 | 2 | −1 each minute |
| 20 | 1 | 1 | 2 | **0** |
| 21 | 0 | 1 | **1** | **0** |

Look at minute 21. The barista *could* serve 2, but only 1 person is there to be served. **Capacity is what can be done. "Served" is what actually gets done.**

#### Step 4: Write the rule

*Why: one line of math now replaces the whole story and works for any counter.*

$$
Q_{\text{end}} = \max(0,\; Q_{\text{start}} + a - c)
$$

Here $\max(0, \ldots)$ means "use the result, but if it is below zero, write 0". A line cannot contain negative people. The quantity $a - c$ is the **net flow**: the change in the line each minute, as long as the zero limit does not step in.

#### Step 5: Draw it

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 300" role="img" aria-label="Line length rises from 0 at 8:00 to 10 at 8:10, then falls to 0 at 8:20 and stays there.">  
<title>Line length over time (svg_diagram)</title>  
<text x="60" y="20" font-size="14" font-weight="bold" fill="currentColor">Line length over time (svg_diagram)</text>  
<rect x="60" y="50" width="200" height="200" fill="`#e8a33d`" fill-opacity="0.18" />  
<line x1="60" y1="250" x2="510" y2="250" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="40" x2="60" y2="250" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="50" x2="260" y2="50" stroke="currentColor" stroke-opacity="0.3" stroke-dasharray="4 4" />  
<line x1="60" y1="150" x2="500" y2="150" stroke="currentColor" stroke-opacity="0.2" stroke-dasharray="4 4" />  
<polyline points="60,250 260,50 460,250 500,250" fill="none" stroke="`#2f80ed`" stroke-width="3" />  
<circle cx="260" cy="50" r="5" fill="`#2f80ed`" />  
<circle cx="460" cy="250" r="5" fill="`#2f80ed`" />  
<g font-size="12" fill="currentColor">  
<text x="50" y="254" text-anchor="end">0</text>  
<text x="50" y="154" text-anchor="end">5</text>  
<text x="50" y="54" text-anchor="end">10</text>  
<text x="60" y="268" text-anchor="middle">8:00</text>  
<text x="160" y="268" text-anchor="middle">8:05</text>  
<text x="260" y="268" text-anchor="middle">8:10</text>  
<text x="360" y="268" text-anchor="middle">8:15</text>  
<text x="460" y="268" text-anchor="middle">8:20</text>  
<text x="70" y="75">Rush: 3 arrive,</text>  
<text x="70" y="91">2 served per minute</text>  
<text x="372" y="100">After: 1 arrives,</text>  
<text x="372" y="116">2 served per minute</text>  
<text x="270" y="46">Rush ends: 10 in line</text>  
<text x="466" y="236">Line empty</text>  
<text x="285" y="290" text-anchor="middle">Clock time</text>  
<text x="18" y="150" text-anchor="middle" transform="rotate(-90 18 150)">People in line</text>  
</g>  
</svg>

The peak of the graph is at the moment the rush ends. That is when the line stops growing, and also when it is longest.

#### Step 6: Read the verdict

| Compare | What the line does |
| --- | --- |
| $a > c$ | **Grows** by $a - c$ each minute. The rule sets no upper limit while this lasts. |
| $a = c$ | **Holds** at its current length, whether that is 0 or 50. |
| $a < c$ | **Clears**: shrinks by up to $c - a$ each minute until it reaches 0. |

**About the manager's claim.** A long line shows that arrivals have exceeded what was served *at some point*. It does not, by itself, show why. A slow barista can cause a line, and so can a full-speed barista facing a rush. To tell them apart, count how many she finishes per minute *while people are waiting*, and compare that with the rate expected of her.

### Faded Example

A faster barista takes **20 seconds** per customer. At the start, **2 people** are already waiting. For 6 minutes, 5 arrive each minute. After that, 1 arrives each minute.

> [!question] Fill the gaps  
> **(A)** Service capacity: $c =$ ______ customers per minute.
>
> **(B)** Complete the table.
>
| Minute | Line at start | Arrive | Served | Line at end |
| --- | --- | --- | --- | --- |
| 1 | 2 | 5 | 3 | 4 |
| 2 | 4 | 5 | 3 | ___ |
| 6 | ___ | 5 | 3 | ___ |
| 7 | ___ | 1 | ___ | ___ |
| 13 | ___ | 1 | ___ | ___ |
>
> **(C)** Label minutes 1 to 6 and minutes 7 to 13 as *grows*, *holds* or *clears*.

> [!check]- Answer & Why  
> **(A)** $c = 60 / 20 = 3$ customers per minute. Flipping "seconds per customer" gives a rate you can compare with arrivals.
>
> **(B)**
>
| Minute | Line at start | Arrive | Served | Line at end |
| --- | --- | --- | --- | --- |
| 2 | 4 | 5 | 3 | **6** |
| 6 | **12** | 5 | 3 | **14** |
| 7 | **14** | 1 | **3** | **12** |
| 13 | **2** | 1 | **3** | **0** |
>
> The line starts at 2, not 0, and gains $5 - 3 = 2$ per minute, so after 6 minutes it is $2 + 6 \times 2 = 14$. It then loses $3 - 1 = 2$ per minute, which takes 7 minutes.
>
> In minute 7, only 1 person arrives but **3** are served, because 14 people were already waiting. "Served" is limited by everyone available, not only by new arrivals.
>
> **(C)** Minutes 1 to 6 **grow** ($5 > 3$). Minutes 7 to 13 **clear** ($1 < 3$). The 6-minute rush leaves a line that lasts 7 more minutes.

### Boundary Conditions & Failure Modes

The rule is only as good as its assumptions. Check these before trusting a prediction.

#### 1. Rates that change

If arrivals or capacity change (a shift change, a break, a second barista), use that minute's values of $a$ and $c$. Do not stretch one rate across the whole morning.

#### 2. The shortcut hits zero

"Change per minute × number of minutes" works only while the rates stay the same and the line does not run out. A line of 6 shrinking by 2 per minute for 5 minutes is **not** $6 - 10 = -4$. It reaches 0 after 3 minutes and stays there.

#### 3. People give up

If some customers walk out, that is a second outflow:

$$
Q_{\text{end}} = \max(0,\; Q_{\text{start}} + a - c - \text{number who leave unserved})
$$

A line can then level off even though the counter never caught up. A steady line may be hiding lost customers.

#### 4. People arrive in clumps

Suppose $c = 2$ and arrivals *average* 1.5 per minute. Using the average predicts no line. But watch what happens if the actual counts are 6, 0, 0, 0:

| Minute | Line at start | Arrive | Line at end |
| --- | --- | --- | --- |
| 1 | 0 | 6 | 4 |
| 2 | 4 | 0 | 2 |
| 3 | 2 | 0 | 0 |
| 4 | 0 | 0 | 0 |

When you have actual minute-by-minute counts, feed those into the table.

#### 5. Fractions of a person

A rate of 1.5 per minute can produce "0.5 people in line". Either read that as an approximation or use a longer time step, such as 2 minutes with 3 served. Convert **both** rates to the new step.

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back.

> [!question] Problem: The three-phase morning  
> A barista takes **40 seconds** per customer. Nobody is waiting at the start. Customers arrive at:
>
> - 2 per minute for the first 12 minutes,
> - then 1.5 per minute for the next 10 minutes,
> - then 1 per minute from then on.
>
> 1. Choose a time step that keeps the counts as whole people, and write the rule.
> 2. Label each phase *grows*, *holds* or *clears*, and give the line length at the end of the first two phases.
> 3. At what minute is the line first empty?
> 4. At minute 20, a supervisor says, "The line isn't moving down, so the barista is slacking." Respond.

> [!check]- Answer & Why
>
> 1. $c = 60/40 = 1.5$ per minute. A **2-minute step** gives 3 served per step, with arrivals of 4, then 3, then 2. The rule is $Q_{\text{end}} = \max(0, Q_{\text{start}} + \text{arrivals} - 3)$.
> 2. **Phase 1 grows:** +1 per step for 6 steps, ending at **6**. **Phase 2 holds:** arrivals equal capacity, so it ends at **6**. **Phase 3 clears:** −1 per step.
> 3. Six people need 6 steps, or 12 minutes, after minute 22. The line is empty at **minute 34**.
> 4. She is serving 3 every 2 minutes, which is her full capacity. The line is flat because arrivals equal that capacity. Nothing removes the 6 people left over from phase 1 until arrivals fall below capacity or capacity rises.

> [!question] Transfer: The help desk after a software update  
> A support team can close **40 tickets per day** at full effort. Normally 35 arrive per day and no tickets are left over. A software update pushes arrivals to **70 per day for 5 days**, after which they return to 35.
>
> A manager says, "The surge ends Friday, so we'll be back to normal on Monday."
>
> 1. Is the manager right? Show the numbers.
> 2. Temporary help could raise capacity to 50 per day, starting right after the surge. What changes?
> 3. What happens without help if normal arrivals settle at 40 instead of 35?

> [!check]- Answer & Why
>
> 1. **No.** The backlog grows by $70 - 40 = 30$ per day, reaching $5 \times 30 = 150$ tickets. Afterward it shrinks by only $40 - 35 = 5$ per day, so it needs $150 / 5 = 30$ working days. The end of the surge stops the growth but removes none of the 150.
> 2. It shrinks by $50 - 35 = 15$ per day and clears in $150 / 15 = 10$ working days, assuming the helpers really deliver 10 extra closes per day. Training time or mistakes would lower that.
> 3. Arrivals equal capacity, so the backlog **holds at 150**. The team can work at full effort every day and never reduce it.
>
> The structure matches the coffee counter: tickets replace customers and days replace minutes.

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| A long or growing line | Get $a$ and $c$ in the same units before judging anyone |
| "Seconds (or hours) per item" | Flip it into items per unit of time |
| "The rush is over" | Ask how big the line is now and whether $c$ exceeds $a$ |
| A line that stays flat | Check whether arrivals equal capacity, or people are giving up |

**Invariants (true in every row)**

- Line at end = line at start + arrivals − served (and − walkouts, if any).
- Served is never more than capacity, and never more than the number of people there.
- The line is never below zero.

**Common error traps**

- **"Long line, so slow staff."** Line length is a pile built up over time. Staff speed has to be checked directly.
- **"Rush over, so line gone."** The line remains until later service removes it.
- **"Arrivals equal capacity, so we're fine."** An existing line will stay exactly as long as it is.
- **Using what was served as capacity.** When few people arrive, the number served is low even if the counter could do more.
