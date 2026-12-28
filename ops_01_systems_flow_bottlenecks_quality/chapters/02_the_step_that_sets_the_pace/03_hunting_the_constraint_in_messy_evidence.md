## Hunting the Constraint in Messy Evidence

### Advance Organizer

**Goal:** find what is limiting a system's output, say what kind of limit it is, and name the evidence that would prove you wrong.

**Refresher (The Busy Trap):** keeping a non-bottleneck step busy only builds piles of unfinished work, because the bottleneck still sets how much gets finished.

**Use this procedure when** work is late or piling up, or someone proposes buying equipment or hiring and you need to know whether it will help.

A **constraint** here means whatever currently limits how much the whole system finishes. A bottleneck step is one kind of constraint, but not the only kind.

> [!question] Entry Prediction  
> A tray labelled "awaiting manager sign-off" holds 40 forms. About 20 forms arrive per day, each takes the manager 3 minutes to sign, and the working day is 480 minutes. A colleague says, "The manager is the bottleneck. Appoint a second signer."
>
> Do you agree? What else could produce that pile?

> [!check]- Answer & Why  
> Signing 20 forms needs $20 \times 3 = 60$ minutes, only one eighth of the day. The manager has plenty of time, so look for a **rule or habit** that controls *when* signing happens. For example, if the manager signs every second afternoon, the tray reaches 40 just before each session.
>
> A second signer who follows the same schedule changes little. A large pile shows where work **waits**, but not yet **why** it waits.

### Conceptual Why + Worked Example

#### The measuring stick

Start with a print shop. Orders pile up, the printing press is loud and always seems to be running, and the owner wants a second press. Before spending anything, compare what each step is **asked** to do with what it **can** do.

That comparison is the **load-to-capacity ratio**:

$$
\text{load-to-capacity ratio}=\frac{\text{minutes of work demanded per day}}{\text{minutes available per day}}
$$

- **Below 1:** the step can keep up on average.
- **Near 1:** queues form easily, because arrivals and service times vary.
- **Above 1:** the step cannot keep up, so unfinished work grows somewhere.

This differs from **utilization**, the fraction of time a step is actually busy. Utilization cannot exceed 100%. The load ratio can, because demand can ask for more time than exists.

#### The procedure

```mermaid
flowchart TD
    A["1. Map every step, handoff and rule"] --> B["2. Compute each step's load ratio from customer demand and work mix"]
    B --> C["3. Count queues and idle time more than once"]
    C --> D{"4. What fits the evidence?"}
    D -->|"Ratio near or above 1, pile waiting there"| E["Capacity bottleneck"]
    D -->|"Pile waits although people have time"| F["Policy constraint"]
    D -->|"All ratios well below 1, no lasting piles"| G["Demand constraint"]
    E --> H["5. State what would disprove your call"]
    F --> H
    G --> H
    H --> I["Recheck after any change in mix, demand, capacity or rules"]
    I --> B
```

#### Worked example: the print shop

The shop has three steps, each with one worker and 480 minutes a day. Customers order **30 logo shirts and 10 photo shirts** daily. This blend of order types is the **work mix**.

**Steps 1 and 2: map the flow and compute loads.** The flow is Design → Press → Pack.

| Step | Minutes per logo order | Minutes per photo order | Daily load | Ratio |
| --- | --- | --- | --- | --- |
| Design | 4 | 42 | $30(4)+10(42)=540$ | $540/480=1.13$ |
| Press | 12 | 6 | $30(12)+10(6)=420$ | $420/480=0.88$ |
| Pack | 6 | 6 | $30(6)+10(6)=240$ | $240/480=0.50$ |

*Why multiply by the mix?* Counting "40 orders" hides that one photo order costs Design more than ten times as much as one logo order.

**Step 3: check queues and idle time.**

| Observation | Monday | Next Monday |
| --- | --- | --- |
| Orders waiting for Design | 8 | 30 |
| Orders waiting for Press | 5 | 4 |

The press operator also has nearly two idle hours a day.

*Why it fits:* Design can finish only $40 \times 480/540 \approx 35.6$ orders a day at this mix. The pile therefore grows by about 4.4 a day, or 22 over five days. The press receives less than full demand, so it is busy only about 78% of the time.

**Step 4: name it.** Design is a **capacity bottleneck**. A second press would add capacity where time is already spare.

**Step 5: try to disprove it.** Drop this call if, under normal demand, the Design queue stops growing, the Press queue grows instead, or the designer turns out to be waiting much of the day for customer replies. The last finding would point to an approval step or rule.

#### The bottleneck moves

The owner buys a design tool that cuts photo design from 42 to 24 minutes. Recompute **every** step.

| Situation | Design | Press | Pack | What limits output |
| --- | --- | --- | --- | --- |
| Before the tool | **1.13** | 0.88 | 0.50 | Design |
| Tool, same orders | 0.75 | **0.88** | 0.50 | Demand |
| Tool, holiday mix of 40 logo and 10 photo | 0.83 | **1.13** | 0.63 | Press |

In the middle row, every step can keep up. This is a **demand constraint**: the shop finishes about as much as customers order. Press has the highest ratio, so it is next in line, but it does not yet limit daily output.

In the last row, more logo orders make Press the bottleneck. This is a **shifting bottleneck**: the limit moves when capacity, demand or work mix changes.

One trap: while the old Design backlog drains, extra orders rush downstream and Press may show a temporary pile. Judge the new pattern over time, not from the first busy afternoon.

#### A constraint need not be a person or machine

A **policy constraint** is a rule, schedule or approval practice that holds output below what the people and equipment could otherwise do. Examples include "approve only on Fridays" or "start a batch only when 50 orders have arrived."

Some rules only make items wait longer without reducing how many finish per week. Check both **throughput** (items finished per unit time) and **flow time** (time from start to finish). You will test a rule that damages both.

### Faded Example

A repair garage receives 12 jobs a day. The path is Check-in → Quote approval → Repair.

- One clerk has 480 minutes a day and spends 15 minutes per job.
- The manager needs 5 minutes per quote. A rule allows approvals **only from 4:30 to 5:00 pm**.
- Two mechanics have 960 minutes a day between them. Each repair takes 60 minutes.

| Step | Load | Time available | Ratio |
| --- | --- | --- | --- |
| Check-in | 180 min | 480 min | 0.38 |
| Quote approval | ____ | ____ | ____ |
| Repair | ____ | 960 min | ____ |

> [!question] Faded Step 1: Complete the table  
> Fill in the blanks. Which time should count as "available" for approval?

> [!check]- Answer & Why
>
> - Approval: load $12 \times 5=60$ minutes, available 30 minutes, ratio **2.0**.
> - Repair: load $12 \times 60=720$ minutes, ratio **0.75**.
>
> Count only the time the rule **permits**. Using the whole day gives $60/480=0.13$, which hides the problem. The manager is not slow. The approval window is too small.

> [!question] Faded Step 2: Predict the evidence  
> Starting with no backlog, how many quotes wait after 5 days? How busy are the mechanics? Name the constraint type and one finding that would disprove it.

> [!check]- Answer & Why  
> Only $30/5=6$ quotes are approved daily, so 6 are left over each day, giving **30 after 5 days**. Mechanics receive $6 \times 60=360$ minutes of work, so they are busy $360/960=38\%$ of the time.
>
> This is a **policy constraint**. It would be disproved if approved jobs piled up before Repair while mechanics stayed fully occupied, or if the window regularly ended with time spare and no quotes waiting.
>
> A bigger quote tray would not help. With the same throughput, holding more work in progress means longer average flow time (Little's Law: $\text{WIP}=\text{throughput}\times\text{flow time}$).

> [!question] Faded Step 3: Change the rule and recheck  
> The window becomes 90 minutes. What limits daily output now? What happens to the 30-job backlog?

> [!check]- Answer & Why  
> Approval falls to $60/90=0.67$. Repair is highest at 0.75 but still below 1, so **demand** now limits routine daily output.
>
> The backlog does not vanish at once. Mechanics have $960-720=240$ spare minutes, enough for 4 extra jobs a day. Clearing 30 jobs takes about $30/4=7.5$ days. During that recovery, mechanics will be fully busy and a queue may appear before Repair. That temporary queue comes from old work, not from higher customer demand.

### Boundary Conditions & Failure Modes

| What can mislead you | What to do |
| --- | --- |
| **One queue snapshot.** A short burst can create a pile anywhere. | Count at the same times across several days. |
| **Daily averages.** A day's ratio may be 0.6 while the lunch hour is 1.5. | Compute ratios for the busy period separately. |
| **A shared worker.** One person covers two steps. | Add both loads before dividing by that person's time. |
| **Returned work.** Defective items pass through a step again. | Include every repeat visit in its load. |
| **Downstream idle time.** An upstream limit starves later steps. | Compute their load from customer demand as well as observed arrivals. |
| **Limited waiting space.** A full shelf stops the earlier step, so the visible pile stays small. | Look for blocked workers and waiting further upstream. |
| **Hidden demand.** Customers give up when waits are long. | Record refused and abandoned requests before blaming weak demand. |

Also watch for a step that is 100% busy making items nobody has ordered. That is **overproduction**, and its busyness does not show that it limits output.

If two steps have similar ratios near 1, say the evidence is inconclusive. Queues may alternate between them, and improving one alone may gain little.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: The cake shop  
> A shop has one baker, one decorator and one packer, each with 480 minutes a day.
>
| Minutes per cake | Bake | Decorate | Box |
| --- | --- | --- | --- |
| Simple | 20 | 15 | 5 |
| Elaborate | 30 | 90 | 10 |
>
> 1. December demand is 8 simple and 5 elaborate cakes a day. Find the constraint.
> 2. January demand is 8 simple and 2 elaborate. The owner tells the baker to make extra sponge layers "so the oven stays busy." Diagnose and respond.
> 3. Name evidence that would disprove your January diagnosis.

> [!check]- Answer & Why
>
| Month | Bake | Decorate | Box |
| --- | --- | --- | --- |
| December | $310/480=0.65$ | $570/480=1.19$ | $90/480=0.19$ |
| January | $220/480=0.46$ | $300/480=0.63$ | $60/480=0.13$ |
>
> 1. **Decorating** is the capacity bottleneck, so unfinished elaborate and simple orders should accumulate there.
> 2. **Demand** is the constraint in January. Extra sponges add stock and possible waste without adding customer orders.
> 3. Evidence against it includes a queue that keeps growing under normal January orders, many customers turned away, or finished cakes held because of an approval or pickup rule.

> [!question] Transfer: The software team  
> A team receives 8 change requests a week. Weekly capacities are: coding 12, review 10, testing 9. A rule permits one release each Thursday containing **at most 5 changes**.
>
> Testers look busiest, so someone proposes hiring another tester.
>
> 1. Find and classify the constraint.
> 2. Starting empty, how large is the pre-release queue after 4 weeks?
> 3. What observation would disprove your diagnosis?
> 4. The limit rises to 10 changes. What limits output at a demand of 8? At a demand of 10?

> [!check]- Answer & Why
>
> 1. The ratios are coding $8/12=0.67$, review $8/10=0.80$, testing $8/9=0.89$ and release $8/5=1.60$. The release limit is a **policy constraint**. Another tester would not raise releases above 5.
> 2. The queue grows by $8-5=3$ each week, reaching **12**. With oldest changes released first, the next change tested has 12 ahead of it and ships in the third release after that.
> 3. The diagnosis would be wrong if tested changes did not pile up, or if releases regularly had empty places while demand stayed at 8 and work waited before testing.
> 4. At demand 8, **demand** limits output. Testing is next in line at 0.89, close enough to 1 that temporary queues are likely. At demand 10, testing reaches $10/9=1.11$ and **becomes the bottleneck**. Review and release both reach 1.00, so watch them too.

### Retention Anchors

**Decision triggers**

- A pile appears: ask what the work is waiting **for**, including permission or a scheduled time.
- Someone proposes more capacity: compute the load ratios first.
- Capacity, demand, mix or rules change: diagnose again.

**Invariants**

- Load comes from demand **and** work mix.
- A ratio above 1 cannot be sustained without unfinished or lost work.
- A constraint can be a step, a rule or demand.
- A diagnosis should state what evidence would overturn it.

**Common traps**

- "The busiest step is the constraint." It may be overproducing or clearing old work.
- "The largest pile proves a slow worker." A rule may be holding the work.
- "We already found the bottleneck." That finding describes the conditions when you measured.

**One-line recall:** *Map it, load it, watch it, name it, try to disprove it.*
