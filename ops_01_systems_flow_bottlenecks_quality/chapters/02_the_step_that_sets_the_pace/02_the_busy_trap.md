## The Busy Trap

### Advance Organizer

This chapter is about the step that sets the pace of a whole process. You already have three ideas to build on:

- **Speeding Up the Wrong Station:** adding speed anywhere except the **bottleneck** (the step with the lowest capacity) does not raise what the whole system can produce.
- **Why Nearly-Full Systems Stop Recovering:** a backlog drains only as fast as the **spare capacity** (capacity not taken up by new work) allows.
- **Counting Item-Minutes Two Ways:** adding up time item by item or moment by moment gives the same total, which is why WIP = throughput × flow time.

This unit asks what happens when a step that is *not* the bottleneck works as hard as it can. It adds three ideas: **local utilization**, **overproduction**, and **pacing release to the bottleneck**.

### Entry Prediction

A workshop makes bags in three steps. Each step is a **station**: one place where one kind of work is done.

| Station | Time per bag | Capacity |
| --- | --- | --- |
| Cut | 3 min | 20 bags/hour |
| Sew | 5 min | 12 bags/hour |
| Pack | 2 min | 30 bags/hour |

Customers have ordered far more bags than the shop can make. The owner sees the cutter sitting idle at times and says: "Start a new bag the moment you're free. Stay busy all shift."

> [!question] Entry Prediction  
> Over an 8-hour shift, compare the busy cutter with a cutter who starts only 12 bags per hour.
>
> 1. How many more bags does the busy cutter help the shop finish?
> 2. How many bags are still unfinished on the floor at the end of each shift?

> [!check]- Answer & Why
>
> 1. **None.** Both shifts finish 95 bags, each at the same minute.
> 2. **About 65** with the busy cutter, against **1** with the paced cutter.
>
> Every bag must pass through Sew. Cutting faster changes how soon a bag *arrives* at Sew, not how soon Sew can *take* it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: follow five bags

Assume every task takes exactly the time shown, bags move between stations instantly, and the floor starts empty. To **release** a bag means to start it at the first station. **Floor time** is the time from release until the bag is packed.

| Bag | Busy: released | Busy: sewing starts | Busy: packed | Busy: floor time | Paced: released | Paced: packed | Paced: floor time |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 3 | 10 | 10 | 0 | 10 | 10 |
| 2 | 3 | 8 | 15 | 12 | 5 | 15 | 10 |
| 3 | 6 | 13 | 20 | 14 | 10 | 20 | 10 |
| 4 | 9 | 18 | 25 | 16 | 15 | 25 | 10 |
| 5 | 12 | 23 | 30 | 18 | 20 | 30 | 10 |

*All times are in minutes.*

Compare the two "packed" columns: they are identical. The busy policy only releases each bag earlier, so it waits longer. Each new bag spends 2 more minutes on the floor than the one before.

#### Representational: watch the pile

```mermaid
flowchart LR
    O["Orders not yet started"] -->|release| C["Cut: 20 per hour"]
    C --> P[("Waiting pile")]
    P --> S["Sew: 12 per hour (bottleneck)"]
    S --> K["Pack: 30 per hour"]
    K --> F["Finished bags"]
```

| End of hour | Busy: cut | Busy: waiting to be sewn | Busy: finished | Paced: cut | Paced: waiting | Paced: finished |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 20 | 8 | 11 | 12 | 0 | 11 |
| 2 | 40 | 16 | 23 | 24 | 0 | 23 |
| 4 | 80 | 32 | 47 | 48 | 0 | 47 |
| 8 | 160 | 64 | 95 | 96 | 0 | 95 |

The pile grows by $20 - 12 = 8$ bags every hour. The same two floors, side by side:

<!-- tapestry-visual:start id=ch02.it02.v1 -->
![Two identical workshop layouts. One has a heap of cut pieces before sewing and the other has none, while both send out the same number of finished bags.](Attachments/ch02_it02_v1.jpg)
*Extra cutting changes the pile, not the number of bags leaving.*
<!-- tapestry-visual:end id=ch02.it02.v1 -->

#### Apply Little's Law

Suppose that at hour 8 the owner slows the cutter to 12 per hour but leaves the pile in place. The floor now holds about 66 bags (64 waiting, plus about 2 being worked on) and still finishes 12 per hour.

$$
\text{flow time} = \frac{\text{WIP}}{\text{throughput}} = \frac{66 \text{ bags}}{12 \text{ bags/hour}} = 5.5 \text{ hours}
$$

On the paced floor, the average number of bags in hand is about 2: Cut is busy 60% of the time, Sew 100%, and Pack 40%, so $0.6 + 1 + 0.4 = 2$.

$$
\text{flow time} = \frac{2}{12} \text{ hour} = 10 \text{ minutes}
$$

The output is the same. The floor time is **33 times longer** with the pile.

#### Abstract: the rule

**Local utilization** is one station's utilization viewed on its own: the share of its capacity that it uses. The busy cutter scores 100% and the paced cutter $12/20 = 60\%$. The score says nothing about how many finished bags leave.

**Overproduction** is making items sooner, or in greater number, than the next step or the customer can use them. The busy cutter overproduces by 8 bags per hour.

**Pacing release to the bottleneck** means starting new work only as fast as the bottleneck can finish it. Here that is one bag every $60/12 = 5$ minutes.

For a single line with steady times, where every item visits every station and orders are plentiful, let $r$ be the release rate and $C_b$ the bottleneck capacity. The first station must be able to work at rate $r$.

$$
\text{long-run output rate} = \min(r,\ C_b)
$$

$$
\text{growth of waiting work per hour} = \max(0,\ r - C_b)
$$

Here $\min$ means "the smaller of" and $\max$ means "the larger of."

### First-Principles Mechanism & Misconceptions

#### Why the extra work goes nowhere

The pile is a **stock**. Each time step:

$$
\text{new pile} = \text{old pile} + \text{inflow from Cut} - \text{outflow to Sew}
$$

The cutter controls the inflow. The sewer's capacity caps the outflow. Raising the inflow above that cap leaves the outflow unchanged, so the difference stays in the pile.

#### Misconception 1: "Keeping every station busy maximizes output"

> [!question] Predict  
> The cutter goes from 60% to 100% local utilization. By how much does the shop's hourly output rise?

> [!check]- Answer & Why  
> **Refute:** by zero. Output stays at 12 bags per hour.
>
> **Repair:** the line's capacity is the bottleneck's capacity. A high score at Cut measures activity at Cut, and here the added activity only builds the pile.

#### Misconception 2: "Any idle time is waste to remove"

Under pacing, the cutter is idle 40% of the time, or 3.2 hours per shift.

> [!question] Predict  
> Should the owner fill those 3.2 hours with more cutting?

> [!check]- Answer & Why  
> **Refute:** that creates the 64-bag pile and no extra finished bags.
>
> **Repair:** some idle time follows directly from unequal capacities. The cutter can spend it on useful tasks that do not push more bags into the line, such as maintenance or training.
>
> Sew is different. If it waits for work, finished output is lost, because idle capacity cannot be saved for later.

#### Misconception 3: "A bigger pile is always safer"

Some waiting work can keep the sewer going through a short cutter stoppage. A pile that grows all day has costs too.

> [!question] Predict  
> At minute 240, the cutting pattern slips and every strap cut from then on is too short. The fault is noticed only at packing, and cutting continues until then. How many bad bags get cut under each policy?

> [!check]- Answer & Why  
> **Paced: 2.** The first bad bag is packed 10 minutes later, at minute 250.
>
> **Busy: 56.** The first bad bag joins the pile and is not packed until minute 410. The cutter keeps producing bad pieces for those 170 minutes.
>
> **Repair:** a pile can cover one risk (an interrupted supply) while enlarging another (more defective work made before anyone sees it).

#### Where the rule stops

- **Customers do not get these bags sooner.** Both policies pack each bag at the same minute. With more orders than capacity, pacing moves waiting from the floor to the list of unstarted orders. It shortens *floor* time, not necessarily the time from order to delivery.
- **Unstarted work stays easy to change.** If an order is cancelled before release, no fabric has been cut for it.
- **Stopping growth is not draining.** Releasing exactly 12 per hour holds an existing pile steady. To shrink it, release must drop below 12 for a while.
- **Real times vary.** With uneven arrivals or task times, a strict 5-minute release can leave the sewer waiting at some moments and build a queue at others. The trace shows the logic under steady times; it does not say how much waiting work a variable line should carry.

### Contrasting Cases

#### Same shop, three release rates

| Release per hour | Output per hour | What happens | Verdict |
| --- | --- | --- | --- |
| 20 | 12 | Pile grows by 8 per hour | Too fast: overproduction |
| 12 | 12 | No growth | Paced to the bottleneck |
| 10 | 10 | Sewer idle one sixth of the time | Too slow: output lost |

#### A different setting, same structure

An office scans 50 forms per hour, and the next desk verifies 30 per hour. Scanning flat out for 6 hours leaves $(50 - 30) \times 6 = 120$ forms waiting. A form joining the back of that line waits about $120/30 = 4$ hours.

**Non-example:** the verifier working at 100% is *not* overproducing just because the local utilization is high. Overproduction depends on whether output exceeds what can be used next, not on how busy the worker looks.

#### Worked example: a testing lab

A lab draws up to 30 samples per hour, analyzes 18 per hour, and writes up 40 per hour. Times are steady and patients are plentiful. The draw desk runs flat out for 4 hours.

1. **Find the bottleneck.** The analyzer, at 18 per hour, has the lowest capacity. It caps the lab's output.
2. **Find the growth.** $30 - 18 = 12$ samples per hour join the pile, because inflow exceeds outflow.
3. **Find the pile.** $12 \times 4 = 48$ samples.
4. **Estimate the delay.** If that pile persists while the analyzer finishes 18 per hour, Little's Law gives $48/18 \approx 2.67$ hours of waiting, or about 2 hours 40 minutes.
5. **Set the pace.** Draw 18 per hour, or one every $60/18$ minutes (3 minutes 20 seconds). This matches inflow to what can leave.
6. **Read local utilization correctly.** The draw desk is at $18/30 = 60\%$. That is expected, not a fault to fix.

#### Faded example: your turn

A kitchen preps 40 meals per hour, bakes 25 per hour, and boxes 60 per hour. Prep runs flat out for a 3-hour rush, with plenty of orders and steady times.

> [!question] Fill in the blanks
>
> 1. The bottleneck is ____.
> 2. Unbaked meals after 3 hours: ____.
> 3. Approximate wait if that pile persists: ____.
> 4. Paced release: one meal every ____ minutes.
> 5. Prep's local utilization under pacing: ____.

> [!check]- Answer & Why
>
> 1. **The oven**, which has the lowest capacity.
> 2. $(40 - 25) \times 3 =$ **45 meals**. Inflow exceeds outflow by 15 per hour.
> 3. $45/25 =$ **1.8 hours** (1 hour 48 minutes). This is Little's Law applied to the waiting pile.
> 4. $60/25 =$ **2.4 minutes**, matching the oven.
> 5. $25/40 =$ **62.5%**. The unused share comes from the difference in capacities.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Why does running an upstream station flat out add delay but no output? Use the words *inflow*, *outflow*, and *Little's Law*.

> [!check]- Answer & Why  
> The bottleneck caps outflow from the waiting pile. Extra inflow cannot leave, so the pile and WIP grow. By Little's Law, more WIP at the same throughput means longer flow time.

> [!question] 2. Discrimination  
> Station X (capacity 50/hour) feeds Y (35/hour), which feeds Z (80/hour). X makes 48 per hour, Y makes 35, and Z makes 35. Which station is overproducing?

> [!check]- Answer & Why  
> **X only.** It adds $48 - 35 = 13$ items per hour to the pile before Y. Y is fully used as the bottleneck. Z is at about 44% because it handles only what arrives.

> [!question] 3. Novel transfer  
> Developers can finish 9 changes per week, and a reviewer can check 6. A manager wants developers at 100%. Starting with an empty review queue, what happens over 4 weeks, and what would you do instead?

> [!check]- Answer & Why  
> The queue grows by 3 per week to **12 changes**. About 24 get reviewed, the same as under a paced policy with steady work. A change joining the back of the queue waits about $12/6 = 2$ weeks.
>
> Start new changes at about 6 per week, roughly 67% of development capacity for this work. Use the rest on tasks that add nothing to the review queue, or on help that truly raises review capacity.

> [!question] 4. Spiral link: recovery  
> The bag shop has 64 bags waiting. Sew can do 12 per hour. How long does the pile take to clear if Cut releases 12 per hour? What if it releases 8?

> [!check]- Answer & Why  
> At 12 per hour there is **no spare capacity**, so the pile never clears under steady conditions. At 8 per hour, spare capacity is 4 per hour, so it clears in $64/4 =$ **16 hours**. Preventing a pile is much easier than working one off.

> [!question] 5. Spiral link: item-minutes  
> Track only bags 1 to 3 from the five-bag table, from minute 0 to 20. Check Little's Law for both policies.

> [!check]- Answer & Why  
> **Busy:** item-minutes are $10 + 12 + 14 = 36$. Average WIP is $36/20 = 1.8$. Throughput is $3/20 = 0.15$ bags per minute, and average flow time is 12 minutes. $0.15 \times 12 = 1.8$.
>
> **Paced:** item-minutes are $30$. Average WIP is $1.5$, and $0.15 \times 10 = 1.5$.
>
> The same three bags finish in the same window. The busy policy simply holds them longer.

### Retention Anchors

**Primitives**

- **Local utilization:** how much of its own capacity one station uses.
- **Overproduction:** making more, or sooner, than can be used next.
- **Pacing:** releasing work at the rate the bottleneck can finish it.

**Cause and effect**

- Release above bottleneck capacity → pile grows → WIP rises.
- Higher WIP at the same throughput → longer flow time.
- Longer wait before a fault can be seen → more defective work made.
- Release below bottleneck capacity → bottleneck waits → output falls.

**Refuted**

- "Every station busy means maximum output." The bottleneck caps output.
- "All idle time is waste." Some is the expected result of unequal capacities.
- "A bigger pile is always safer." It also adds delay and defect exposure.

**Next:** finding the bottleneck when the evidence is messy and nobody hands you the capacities.
