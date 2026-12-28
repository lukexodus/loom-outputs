## Same Average, Longer Line

### Advance Organizer

At the coffee counter (*The Coffee Counter Collapse*), a line built up when orders came in faster than they could be made. In *Why Nearly-Full Systems Stop Recovering*, you saw that a system with little spare capacity takes a long time to clear a backlog.

This unit tackles a puzzle those ideas leave open: **why does a line appear when, on average, there is enough capacity?**

The answer lies in **spread**, meaning how far individual values differ from one another. An average hides it. Two days can share an average and feel completely different to the people in line.

> [!question] Entry Prediction  
> A coffee counter can make **3 drinks per minute**. Two rushes each bring **12 orders in 6 minutes**.
>
| Minute | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Rush A arrivals | 2 | 2 | 2 | 2 | 2 | 2 |
| Rush B arrivals | 0 | 0 | 5 | 6 | 1 | 0 |
>
> Before reading on, write down the longest leftover line you expect in each rush.

> [!check]- Answer & Why  
> Rush A never has a leftover order. Rush B reaches **5 waiting** at the end of minute 4. Both average 2 orders per minute, but Rush B packs 11 orders into two minutes, when only 6 can be made. The 6 drinks' worth of capacity unused in minutes 1 and 2 does not help.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Run Rush B minute by minute

Each minute, add the new orders to any already waiting, then make up to 3. In this simple model, an order can be made in the same minute it arrives, and we count only what is left at the end of the minute.

| Minute | Waiting at start | Arrivals | Made | Left over | Unused capacity |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 0 | 0 | 3 |
| 2 | 0 | 0 | 0 | 0 | 3 |
| 3 | 0 | 5 | 3 | 2 | 0 |
| 4 | 2 | 6 | 3 | 5 | 0 |
| 5 | 5 | 1 | 3 | 3 | 0 |
| 6 | 3 | 0 | 3 | 0 | 0 |

Why each stage happens:

- **Minutes 1–2:** Nobody is there, so nothing can be made. Six drinks' worth of capacity goes unused.
- **Minutes 3–4:** Arrivals exceed 3, so the extra orders carry into the next minute.
- **Minutes 5–6:** Arrivals drop, and the counter works off the line.

Rush A makes 2 drinks every minute, leaves nothing over, and has 1 unused each minute. So **both rushes make 12 drinks, waste 6 drinks' worth of capacity, and run at 12 ÷ 18 ≈ 67% utilization** (the share of capacity used). Only the timing differs.

#### Step 2: See the shape

```mermaid
xychart-beta
    title "Orders left over at end of each minute"
    x-axis "Minute" [1, 2, 3, 4, 5, 6]
    y-axis "Orders waiting" 0 --> 6
    line [0, 0, 0, 0, 0, 0]
    line [0, 0, 2, 5, 3, 0]
```

The flat line along zero is Rush A. The hill is Rush B.

This is **arrival variability**: the number of items arriving differs from one stretch of time to the next, or the gaps between arrivals are uneven. In Rush A the range of arrivals per minute is 0. In Rush B it is 6 (from 0 to 6).

#### Step 3: A second source of unevenness (worked example)

Now make arrivals perfectly even: one customer every 3 minutes, with one barista. Drinks take **2 minutes on average**.

If every drink takes exactly 2 minutes, each one is finished 1 minute before the next customer arrives, and nobody waits.

Now keep the same average but use drink times of 1, 1, 4, 4, 1, 1 minutes. For each customer:

- **Start** = the later of "customer arrives" and "barista finishes the previous drink"
- **Finish** = start + drink time
- **Wait** = start − arrival

| Customer | Arrives (min) | Starts | Takes | Finishes | Waits | Why |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 1 | 1 | 0 | Barista is free |
| 2 | 3 | 3 | 1 | 4 | 0 | Barista is free |
| 3 | 6 | 6 | 4 | 10 | 0 | Free now, but this drink is slow |
| 4 | 9 | 10 | 4 | 14 | 1 | The slow drink ran 1 minute past the arrival |
| 5 | 12 | 14 | 1 | 15 | 2 | Two slow drinks in a row stack their delays |
| 6 | 15 | 15 | 1 | 16 | 0 | Quick drinks let the barista catch up |

This is **service-time variability**: the time needed per item differs from item to item. Arrivals were perfectly regular, yet people waited.

#### Step 4: Your turn (faded example)

> [!question] Finish the table  
> Customers arrive every **4 minutes**. Drink times are 2, 6, 5, 1, 1 minutes (average 3). Fill in rows 3–5, then find the average wait.
>
| Customer | Arrives | Starts | Takes | Finishes | Waits |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 2 | 2 | 0 |
| 2 | 4 | 4 | 6 | 10 | 0 |
| 3 | 8 | ? | 5 | ? | ? |
| 4 | 12 | ? | 1 | ? | ? |
| 5 | 16 | ? | 1 | ? | ? |

> [!check]- Answer & Why
>
| Customer | Starts | Finishes | Waits |
| --- | --- | --- | --- |
| 3 | 10 | 15 | 2 |
| 4 | 15 | 16 | 3 |
| 5 | 16 | 17 | 0 |
>
> The average wait is (0 + 0 + 2 + 3 + 0) ÷ 5 = **1 minute**. Customer 4 needs only 1 minute of work but waits longest, because of the slow drinks ahead. A person's wait depends on what is **in front of them**.

#### Step 5: The rule underneath

For counts per time step, let $B_t$ be the backlog at the start of step $t$, $A_t$ the arrivals during it, and $C$ the service capacity per step:

$$
B_{t+1} = \max(0,\; B_t + A_t - C)
$$

The $\max(0, \dots)$ means "never below zero". A line can be empty, but it cannot be negative.

### First-Principles Mechanism & Misconceptions

#### Why busy and quiet spells do not cancel

The zero limit treats the two directions differently:

- **A busy minute** with more work than capacity passes the excess forward. It is remembered.
- **A quiet minute** with no line waiting lets the unused capacity vanish. It is forgotten.

This is the third idea: **idle capacity cannot be saved for later**. *Idle capacity* is capacity that goes unused because there is nothing to work on.

A chairlift is a useful picture.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![A chairlift with empty chairs moving uphill and a line of skiers waiting at the bottom for the next single chair.](Attachments/ch01_it03_v1.jpg)
*Seats that left empty cannot come back for the crowd that arrives later.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

Each **empty chair gone** up the hill is like an idle minute. The **late-arriving crowd** can use only the **chair loading now** and those after it. The picture breaks in one place: chairs come at fixed spacing, while real service times often vary.

#### Misconception 1: "Average demand is below capacity, so no line can form"

> [!question] Predict  
> Capacity is 3 per minute and average arrivals are 2 per minute. Can you promise a customer there will never be a line?

> [!check]- Answer & Why  
> **Refute:** No. Rush B had exactly these averages and reached 5 waiting.
>
> **Repair:** An average below capacity means the counter *can keep up over the whole period*. It says nothing about each moment inside that period. Check the spread too.

#### Misconception 2: "A quiet spell banks capacity for the next rush"

> [!question] Predict  
> Capacity is 3 per minute. Compare two 2-minute stretches: **0 then 6** arrivals, and **6 then 0** arrivals. How many are left waiting at the end of each?

> [!check]- Answer & Why  
> **Quiet first:** 3 are left. The idle minute is lost, then 6 arrive and only 3 can be made.
>
> **Rush first:** 0 are left. Three orders carry over, and the quiet minute is used to make them.
>
> **Repair:** A quiet minute helps only if work is **already waiting**. It can clear an old line but cannot prepay a future one.

#### Boundary conditions

- **Unevenness does not guarantee a line.** Arrivals of 1, 3, 1, 3 against a capacity of 3 never leave anything over.
- **Making items ahead can help.** A barista can brew a pot during a quiet spell. That uses capacity *now* to build a stock. It works only if the item keeps and someone later wants it.
- **Adding help during the rush is different from banking.** A second barista at the peak raises capacity at the moment it is needed.

### Contrasting Cases

| Case | Arrivals | Time per item | Line? | What it shows |
| --- | --- | --- | --- | --- |
| **Clinic** | One booked patient every 15 min, all on time | 5 to 30 min, average 12 | Yes, after long visits | Spread comes from **service times** |
| **Help desk** | Few tickets all morning, then 30 at once after a system restart | About 5 min each | Yes, after the restart | Spread comes from **arrivals** |
| **Gentle ripple** (non-example) | 1, 3, 1, 3 per min | Capacity steady at 3 per min | No | Spread that never exceeds capacity leaves nothing over |
| **Steady overload** (non-example) | Exactly 4 per min | Capacity steady at 3 per min | Yes, grows by 1 each min | Variability is **not** the cause; demand exceeds capacity |

To diagnose a new case, ask these questions in order:

```mermaid
flowchart TD
    S["A line keeps appearing"] --> Q1{"Average arrival rate above capacity?"}
    Q1 -->|Yes| O["Overload: add capacity or reduce demand"]
    Q1 -->|No| Q2{"Arrivals bunched in time?"}
    Q1 -->|No| Q3{"Time per item very uneven?"}
    Q2 -->|Yes| F1["Spread arrivals out, or add help at peaks"]
    Q3 -->|Yes| F2["Shorten or standardize the slow items"]
```

Check **both** of the last two questions, since a system can have both sources at once.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a quiet hour and a busy hour with the same total work do not simply cancel out.

> [!check]- Answer & Why  
> Excess work in a busy period carries forward as backlog. Unused capacity in a quiet period with nothing waiting disappears, because the backlog cannot go below zero. If the quiet hour comes first, its capacity is not there to offset the later rush.

> [!question] 2. Discrimination  
> Name the main source of spread in each.
>
> (a) A barber takes bookings every 40 minutes. A trim takes 15 minutes and a restyle takes 70.
>
> (b) A canteen serves every meal in about 30 seconds. Classes all end at 12:00.

> [!check]- Answer & Why  
> (a) **Service times.** Arrivals are evenly booked, but the work per customer differs widely.
>
> (b) **Arrivals.** Service is nearly uniform, but customers come in a clump.

> [!question] 3. Novel transfer  
> A print shop can finish **4 jobs per hour**. Jobs arriving over six hours are 1, 8, 1, 7, 0, 1. The manager says, "We average 3, so delays can't be coming from our workload." Find the leftover jobs each hour, judge the claim, and suggest a fix.

> [!check]- Answer & Why  
> Leftover jobs by hour: **0, 4, 1, 4, 0, 0**.
>
> The claim is wrong. The average is 18 ÷ 6 = 3, but hours 2 and 4 bring about twice what the shop can finish. The idle capacity in hour 1 cannot cover them.
>
> A fix that matches the cause is to **spread arrivals out**, for example with agreed drop-off times, or to **add help during peak hours** if peaks can be predicted. Extra staff during hour 1 would do nothing.

> [!question] 4. Spiral link: the coffee counter and recovery time  
> After a rush, 9 orders are waiting. The counter makes 3 per minute, and new orders now arrive steadily at 2 per minute. How long until the line clears? What if they arrive at 2.5 per minute?

> [!check]- Answer & Why  
> Recovery time = backlog ÷ spare capacity.
>
> At 2 per minute: 9 ÷ (3 − 2) = **9 minutes**. At 2.5 per minute: 9 ÷ (3 − 2.5) = **18 minutes**.
>
> Spread can *create* a backlog, and spare capacity determines how fast it *drains*. A nearly full system therefore suffers longer from each clump.

### Retention Anchors

**Primitives**

- **Arrival variability:** work shows up unevenly over time.
- **Service-time variability:** items need unequal amounts of time.
- **Idle capacity cannot be saved for later:** unused time with nothing waiting is gone.

**Causal edges**

- Bunched arrivals → moments above capacity → backlog
- Unusually long service → later arrivals wait → delays can stack
- Quiet spell with a line → line drains
- Quiet spell without a line → capacity is lost
- Less spare capacity → slower recovery

**Refuted misconceptions**

- ~~"Average below capacity means no line."~~ Timing and spread matter.
- ~~"A quiet spell builds up credit."~~ There is no credit, only work waiting now.

**One question to carry forward:** *The average looks fine, so where is the unevenness: in when work arrives, or in how long it takes?*
