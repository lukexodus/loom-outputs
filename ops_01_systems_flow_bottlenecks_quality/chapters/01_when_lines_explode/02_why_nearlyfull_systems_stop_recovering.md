## Why Nearly-Full Systems Stop Recovering

### Advance Organizer

You are in **Chapter 1, When Lines Explode**. The Coffee Counter Collapse showed that a line is a pile that grows when people arrive faster than they can be served.

This unit asks a harder question. Suppose the counter *can* serve faster than people arrive, but something dumps extra people into the line. **How long until things are back to normal?**

This matters for any pile of unfinished work, such as support tickets, lab samples, repair jobs or project tasks.

Two earlier ideas help here:

- A single typical value does not describe every moment (Typical, Spread and How Often).
- One equation can be rearranged to find whichever quantity is unknown.

> [!question] Entry Prediction  
> Two coffee counters can each serve **2 customers per minute**. On an ordinary day, Counter A is **70% busy** and Counter B is **95% busy**. A tour bus drops **12 extra customers** at each.
>
> How much longer will B take than A to clear those extra people?
>
> (a) About the same (b) About 1.4 times as long (c) About 2 times as long (d) About 6 times as long
>
> Write down your choice and your reason before reading on.

> [!check]- Answer & Why  
> **(d), 6 times as long:** 120 minutes against 20 minutes.
>
> It is tempting to compare 95 with 70 and answer (b). But the line shrinks only by using the capacity **left over** after ordinary customers are served. That leftover is 30% at A and 5% at B, and 30 is six times 5.

### Intuition to Formalism (Concreteness Fading)

#### Start with a road

Picture two one-lane roads. On each, one driver taps the brakes for a moment.

On the **road with gaps**, the car behind has room to slow a little and recover. The disturbance dies out.

On the **packed road**, there is no room. Each driver must brake, often harder than the one ahead. A stop-and-go jam spreads backward and can last long after the original driver has gone. Past a certain level of crowding, a fuller road lets *fewer* cars pass per minute.

<!-- tapestry-visual:start id=ch01.it02.v1 -->
![Top road: widely spaced cars, one braking, with the gap behind absorbing the slowdown. Bottom road: tightly packed cars, one braking, with brake lights spreading backward through the queue behind it.](Attachments/ch01_it02_v1.jpg)
*The same brake tap fades where there is room and lingers where there is none.*
<!-- tapestry-visual:end id=ch01.it02.v1 -->

**How the picture maps to work:** the brake tap is a brief surprise, such as the tour bus. The gaps are your unused ability to absorb it. The lasting jam is a backlog that will not go away.

**Where the analogy breaks:** on a road, crowding itself slows everyone down, so the road's ability to move cars drops. At our coffee counter, we assume the barista still serves 2 per minute however long the line gets. Also, a road gap is a *distance*, while the counter's room to absorb is a *rate*.

#### Now count it at the counter

To keep the counting clean, assume until told otherwise that:

- ordinary customers arrive at a perfectly even pace,
- nobody gives up and leaves, and
- the barista's capacity stays at 2 per minute.

Half-customers in a calculation are just averages from this smooth-flow model.

Three new terms:

- **Utilization** is the share of your capacity that ordinary demand uses over the long run. "70% busy" means 1.4 arrivals per minute against a capacity of 2.
- **Spare capacity** is the part of capacity that ordinary arrivals do not use. Here it is 2 − 1.4 = 0.6 customers per minute.
- **Recovery time** is how long it takes to clear the extra backlog after a disturbance.

The extra backlog right after the bus is 12 at both counters.

| Minutes after the bus | A: 70% busy (1.4 arrive per min) | B: 95% busy (1.9 arrive per min) |
| --- | --- | --- |
| 0 | 12 | 12 |
| 5 | 9 | 11.5 |
| 10 | 6 | 11 |
| 15 | 3 | 10.5 |
| 20 | **0** | 10 |
| 60 | 0 | 6 |
| 100 | 0 | 2 |
| 120 | 0 | **0** |

Both baristas are flat out while a line exists. "70% busy" and "95% busy" describe their *ordinary* long-run load, not these recovery minutes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" font-family="sans-serif" font-size="14">  
<title>Extra backlog draining after the same bus at 70% and 95% busy (svg_diagram)</title>  
<line x1="70" y1="300" x2="620" y2="300" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="300" x2="70" y2="40" stroke="currentColor" stroke-width="1.5" />  
<g fill="currentColor" text-anchor="middle">  
<text x="70" y="320">0</text>  
<text x="160" y="320">20</text>  
<text x="250" y="320">40</text>  
<text x="340" y="320">60</text>  
<text x="430" y="320">80</text>  
<text x="520" y="320">100</text>  
<text x="610" y="320">120</text>  
<text x="55" y="305">0</text>  
<text x="55" y="225">4</text>  
<text x="55" y="145">8</text>  
<text x="55" y="65">12</text>  
<text x="340" y="348">Minutes after the bus</text>  
<text x="24" y="180" transform="rotate(-90 24 180)">Extra people backed up</text>  
<text x="345" y="28">Same bus, different drain speed (svg_diagram)</text>  
</g>  
<polyline points="70,60 160,300 610,300" fill="none" stroke="`#2b8cbe`" stroke-width="4" />  
<line x1="70" y1="60" x2="610" y2="300" stroke="`#e6550d`" stroke-width="4" stroke-dasharray="10 6" />  
<text x="175" y="280" fill="currentColor">70% busy (solid): clear at minute 20</text>  
<text x="330" y="150" fill="currentColor">95% busy (dashed): clear at minute 120</text>  
</svg>

The **height** of each line is the backlog (a level). Its **steepness** is how fast the backlog drains (a rate), and that rate equals the spare capacity.

#### The invariant rule

Read the table as an update rule. Each minute, the backlog falls by (capacity − arrivals), and it can never drop below zero. So after $t$ minutes, until it hits zero:

$$
\text{backlog left} = \text{starting backlog} - (\text{capacity} - \text{arrival rate}) \times t
$$

Set the backlog left to 0 and solve for $t$:

$$
\boxed{\text{Recovery time} = \frac{\text{backlog}}{\text{capacity} - \text{arrival rate}}}
$$

The other two definitions are:

$$
\text{Utilization} = \frac{\text{arrival rate}}{\text{capacity}} \qquad \text{Spare capacity} = \text{capacity} - \text{arrival rate}
$$

#### Worked example: Counter B

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find ordinary arrivals | $0.95 \times 2 = 1.9$ per min | These people keep coming during recovery. |
| 2. Find spare capacity | $2 - 1.9 = 0.1$ per min | Only this part can shrink the old line. |
| 3. Divide the backlog by it | $12 \div 0.1 = 120$ min | 12 people must leave at a net 0.1 per minute. |
| 4. Check the units | people ÷ (people/min) = min | A time question needs a time answer. |

#### Faded example: your turn

> [!question] The bike shop  
> A repair shop can fix **10 bikes per day**. Normally **8 per day** arrive. A storm adds **12 extra bikes** at once.
>
> 1. Utilization is $8 \div 10 = 80\%$.
> 2. Spare capacity is ______.
> 3. Recovery time is ______.
> 4. If ordinary arrivals were 9.5 per day, recovery time would be ______.

> [!check]- Answer & Why  
> 2. $10 - 8 = 2$ bikes per day. The 8 ordinary bikes use up the rest.  
> 3. $12 \div 2 = 6$ days.  
> 4. Spare capacity is $10 - 9.5 = 0.5$, so recovery takes $12 \div 0.5 = 24$ days.
>
> Arrivals rose by less than 20%, but recovery took **4 times** as long, because spare capacity fell to a quarter of what it was.

### First-Principles Mechanism & Misconceptions

#### Why newcomers matter

At Counter B, the barista serves 2 people in a minute. During that minute, 1.9 more join. The line is shorter by only 0.1. Nearly all the effort goes into **not falling further behind**.

This is the stock-and-flow idea from What Piles Up: the backlog is the water in a tub, arrivals are the tap, and service is the drain. The water level falls only as fast as the drain *exceeds* the tap.

```mermaid
flowchart LR
    A["Arrival rate rises"] --> U["Utilization rises"]
    U --> S["Spare capacity shrinks"]
    S --> D["Backlog drains more slowly"]
    B["Bigger disturbance"] --> Q["Bigger backlog"]
    D --> R["Longer recovery time"]
    Q --> R
    R --> N["More chance the next surprise arrives before recovery"]
```

#### Misconception 1: "100% busy is the ideal"

> [!question] Predict  
> Counter C's ordinary arrivals are exactly 2 per minute, matching capacity. No one is ever waiting and the barista never pauses. The bus drops 12 people. What happens to the line over the next day?

> [!check]- Answer & Why  
> **It stays 12 people longer than before, for as long as these rates hold.** Spare capacity is $2 - 2 = 0$, so nothing drains the extra backlog. A second bus would make it 24.
>
> **Why the belief is tempting:** a barista who never pauses looks like money well spent.
>
> **Repair:** the unused share of capacity is what clears up after surprises. At 100%, every disturbance leaves a permanent mark. Spare capacity does cost money, so the right amount depends on how costly slow recovery is. No single percentage is right for every system.

#### Misconception 2: "90% to 95% is only a little worse"

> [!question] Predict  
> With the same 12-person bus, recovery takes 60 minutes at 90% busy. What does it take at 95%: about 63, 75 or 120 minutes?

> [!check]- Answer & Why  
> **120 minutes.** Busyness rose by 5 points, but spare capacity was **cut in half**, from 0.2 to 0.1 per minute. Half the drain speed means twice the time.
>
> **Repair:** near full load, watch what is *left over*, not how busy you are.

Here is the same 12-person bus across a range of loads (capacity 2 per minute):

| Utilization | Spare capacity (per min) | Recovery time |
| --- | --- | --- |
| 50% | 1.0 | 12 min |
| 70% | 0.6 | 20 min |
| 80% | 0.4 | 30 min |
| 90% | 0.2 | 60 min |
| 95% | 0.1 | 120 min |
| 99% | 0.02 | 600 min |
| 100% | 0 | never |

#### Why recovery can stop altogether

Now let a bus of 12 arrive **every hour**.

- **Counter A** clears each bus in 20 minutes and is back to normal before the next one.
- **Counter B** removes only 6 extra people per hour. Just after each bus, its extra backlog is 12, then 18, then 24, then 30.

The buses add an average of 0.2 arrivals per minute. That fits inside A's spare 0.6 but not inside B's spare 0.1. Counting the buses, B's true demand is 2.1 per minute, which is more than it can serve. A system that looked "95% busy" between surprises was overloaded once they were included.

#### Turning the equation around

To find the highest ordinary arrival rate that still meets a recovery target, rearrange:

$$
\text{arrival rate} = \text{capacity} - \frac{\text{backlog}}{\text{target time}}
$$

To clear the 12-person bus within 30 minutes: $2 - 12 \div 30 = 1.6$ per minute, which is 80% utilization.

#### Where the rule stops working

- **Arrivals at or above capacity:** there is no recovery time. Do not report a negative answer or divide by zero.
- **People leave the line:** it may shrink faster than predicted, but some demand was lost rather than served.
- **Capacity changes:** if a long line slows the server, as crowding does on a road, recovery takes longer than calculated.
- **Uneven arrivals:** real customers do not arrive like a metronome. The next unit examines what that changes.

### Contrasting Cases

| Case | Numbers | Result | What to notice |
| --- | --- | --- | --- |
| Help desk, 90% busy | Capacity 40/day, arrivals 36, backlog 20 | $20 \div 4 = 5$ days | The baseline |
| Help desk, 95% busy | Capacity 40/day, arrivals 38, backlog 20 | $20 \div 2 = 10$ days | Half the spare, double the time |
| Small warehouse, 95% busy | Capacity 100/hour, arrivals 95, backlog 200 | $200 \div 5 = 40$ hours | Spare is 5 orders per hour |
| Large warehouse, 95% busy | Capacity 1,000/hour, arrivals 950, backlog 200 | $200 \div 50 = 4$ hours | Same percentage, 10 times the spare |
| **Non-example:** overloaded desk | Capacity 40/day, arrivals 44 | No recovery; grows 4/day | This is collapse, not slow recovery |

The warehouses show that **utilization alone does not give recovery time**. You also need the backlog and the spare capacity in real units.

**A rush that lasts is different from a bus.** Suppose 1 extra customer per minute arrives for 20 minutes, starting with no line:

| Ordinary load | Backlog built during the rush | Recovery after the rush |
| --- | --- | --- |
| 70% | $(2.4 - 2) \times 20 = 8$ | $8 \div 0.6 \approx 13$ min |
| 95% | $(2.9 - 2) \times 20 = 18$ | $18 \div 0.1 = 180$ min |

The busier counter is hit twice: it **builds a bigger backlog** and then **drains it more slowly**.

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Why do we divide the backlog by (capacity − arrival rate), and not by capacity?

> [!check]- Answer & Why  
> New work keeps arriving while the old backlog is being cleared. Part of capacity only offsets those newcomers, so only the remainder reduces the backlog. Dividing by capacity alone would be right only if arrivals stopped completely.

> [!question] 2. Discrimination  
> Each team has 10 extra tasks. Team X can do 5 per day and is 80% busy. Team Y can do 50 per day and is 90% busy. Which recovers first?

> [!check]- Answer & Why  
> **Team Y**, even though it is busier.
>
> - X: arrivals are 4 per day, spare capacity is 1, so recovery takes 10 days.
> - Y: arrivals are 45 per day, spare capacity is 5, so recovery takes 2 days.
>
> Convert percentages into spare units per day before comparing systems of different sizes.

> [!question] 3. Novel transfer  
> A testing lab can process 120 samples per day, and 108 normally arrive. A freezer fault leaves 96 extra samples waiting. A manager says, "We're only 90% busy, so we'll catch up quickly."
>
> How long will it take? What capacity would clear the backlog in 4 days?

> [!check]- Answer & Why  
> Spare capacity is $120 - 108 = 12$ per day, so recovery takes $96 \div 12 = 8$ days.
>
> For 4 days, spare capacity must be $96 \div 4 = 24$ per day, so capacity must be $108 + 24 = 132$.
>
> A **10% increase in capacity halves recovery time**, because it doubles spare capacity. Reducing ordinary arrivals to 96 per day for those 4 days would do the same.

> [!question] 4. Spiral link: stocks and flows  
> A backlog graph falls steadily from 30 jobs to 18 jobs over 3 hours. Meanwhile, 16 new jobs arrive each hour. Find the capacity, the ordinary utilization and the remaining recovery time. Assume 16 per hour is the ordinary arrival rate and the server stays busy while jobs wait.

> [!check]- Answer & Why
>
> - The stock falls by $12 \div 3 = 4$ jobs per hour. This is the net flow.
> - Outflow is inflow plus that drop: $16 + 4 = 20$ jobs per hour, which is the capacity.
> - Ordinary utilization is $16 \div 20 = 80\%$.
> - Remaining recovery time is $18 \div 4 = 4.5$ hours.
>
> The graph's height tells you how much is waiting. Its steepness tells you the spare capacity in action.

### Retention Anchors

**Primitives**

- **Utilization** = arrival rate ÷ capacity, over ordinary long-run conditions.
- **Spare capacity** = capacity − arrival rate.
- **Recovery time** = backlog ÷ spare capacity, valid when spare capacity is above zero and both rates stay steady.

**Causal edges**

- Higher arrivals with fixed capacity → less spare capacity → slower drain → longer recovery.
- Halve the spare capacity → double the recovery time for the same backlog.
- Repeated surprises that exceed spare capacity → backlog that keeps climbing.

**Refuted misconceptions**

- ~~100% busy is ideal.~~ At 100%, extra backlog never drains.
- ~~90% to 95% is a small step.~~ It halves spare capacity and doubles recovery time.

**One question to carry into any operation:** "After a surprise, how much capacity is actually left to clean it up?"
