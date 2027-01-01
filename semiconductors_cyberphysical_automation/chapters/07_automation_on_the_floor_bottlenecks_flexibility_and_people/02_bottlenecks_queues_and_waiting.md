## Bottlenecks, queues and waiting

### Advance Organizer

**Where this sits.** This chapter is about automation on the factory floor. This unit asks what a faster machine does to the whole line.

**What you already have:**

- **Percentages that compound:** successive changes multiply, so two 20% gains give $1.2 \times 1.2 = 1.44$, or 44%.
- **The scanner as a factory bottleneck:** the machine that prints chip patterns can limit a whole chip factory (a "fab"), depending on its wafer passes per hour and its uptime.
- **The factory that took robots out:** automation can be reversed when it cannot cope with variable tasks and exceptions.

**The problem this solves.** A pitch says, "Our robot makes this step twice as fast." You need to know whether the factory will ship more, and whether each item will get through sooner. Those are two separate questions.

> [!question] Entry Prediction  
> A chip packaging line has three steps in a row. The most each can handle is:
>
> **Prepare: 100 units/hour → Bond: 60 units/hour → Test: 80 units/hour**
>
> A vendor doubles the speed of Prepare. The planner then feeds in enough new units to keep the faster machine busy.
>
> 1. Does finished output per hour rise, fall or stay the same?
> 2. Does the time each unit spends in the line rise, fall or stay the same?

> [!check]- Answer & Why  
> **Output stays at 60 per hour. Time in the line rises, and keeps rising.**
>
> Every finished unit must pass through Bond, which handles only 60 per hour. Keeping the new Prepare machine busy means feeding 200 per hour, so $200 - 60 = 140$ units pile up every hour. A newly arriving unit has an ever longer line ahead of it.

### Concrete-to-Abstract Model

#### Count a queue

Picture a queue where one item enters every 2 minutes and each item stays 10 minutes. Items leave in the order they arrived.

Follow item number 10:

| Minute | What happens | Items that entered behind item 10 |
| --- | --- | --- |
| 20 | Item 10 enters | 0 |
| 22 | Item 11 enters | 1 |
| 24 | Item 12 enters | 2 |
| 26 | Item 13 enters | 3 |
| 28 | Item 14 enters | 4 |
| 30 | Item 10 leaves as item 15 enters | 5 |

When item 10 leaves, everything that was ahead of it has already gone. Everything still inside arrived **after** it: items 11 to 15.

So the number inside equals the number that arrived during one item's stay:

$$
\text{items inside} = \text{arrivals per minute} \times \text{minutes each stays} = \tfrac{1}{2} \times 10 = 5
$$

#### Name the three quantities

- **Line throughput** ($R$): the rate at which finished units leave the line, such as 60 per hour.
- **Work in progress** ($I$, often "WIP"): the number of units started but not finished, whether being worked on or waiting. The letter $I$ stands for inventory.
- **Time inside** ($T$): how long a unit takes from entry to exit. Fabs call this *cycle time*.

The count you just did is **Little's law**:

$$
I = R \times T \qquad\text{so}\qquad T = \frac{I}{R}
$$

The units check out: units = (units per hour) × hours.

It applies to **long-run averages** when the line is **steady**, meaning units leave about as fast as they enter. The first-in, first-out order made the counting easy, but the law for averages does not require it.

#### What sets the throughput

```mermaid
flowchart LR
    S["Release<br/>planner chooses the rate"] --> Q1
    subgraph LINE["Everything inside this box is work in progress"]
        direction LR
        Q1(["Queue"]) --> A["Prepare<br/>top rate 100/h"]
        A --> Q2(["Queue<br/>grows if more than 60/h arrive"])
        Q2 --> B["Bond<br/>top rate 60/h<br/>BOTTLENECK"]
        B --> Q3(["Queue"])
        Q3 --> C["Test<br/>top rate 80/h"]
    end
    C --> D["Finished units<br/>line throughput"]
```

The **top rate** of a step is the most it can process per hour. The bottleneck is the step with the lowest top rate.

**The invariant (the rule that holds throughout):** line throughput is the **smallest** of the release rate and all the step top rates. Here it can never exceed 60 per hour, however fast Prepare and Test become.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: three upgrades to the same line

The numbers are illustrative. Assume nothing is scrapped and work arrives smoothly.

**Starting point.** The planner releases 60 units per hour, and 300 units are inside.

1. **Find throughput.** The smallest of 60 (release), 100, 60 and 80 is **60 per hour**.
2. **Find time inside.** $T = 300 / 60 =$ **5 hours**. Most of this is waiting.

**Case A: Prepare rises to 150/h, release stays at 60/h.**

1. **Check the bottleneck.** Bond is still 60, so throughput is still 60.
2. **Check the queues.** No extra units enter, so about 300 remain inside.
3. **Result.** Time stays about 5 hours. The work at Prepare itself finishes slightly sooner, but the waiting elsewhere dominates.

**Case B: Prepare rises to 150/h, and release rises to 150/h to keep it busy.**

1. **Find throughput.** Bond still limits it to 60.
2. **Find the pile-up.** $150 - 60 = 90$ extra units accumulate each hour.
3. **After 10 hours.** WIP is $300 + 90 \times 10 = 1200$.
4. **Time for a unit entering now.** It must wait for those ahead to leave at 60 per hour: about $1200 / 60 =$ **20 hours**.

The line is no longer steady, so step 4 is a direct count of the queue ahead, not a long-run average from Little's law.

**Case C: Bond rises from 60/h to 90/h. The planner releases faster but holds WIP at 300.**

1. **Find the new bottleneck.** The top rates are 100, 90 and 80, so Test now limits the line.
2. **Find throughput.** Release at 80 per hour, giving **80 per hour** of output.
3. **Find time inside.** $T = 300 / 80 =$ **3.75 hours**.
4. **Compare.** Bond improved 50%, but output rose only 33%. Time fell 25%. With WIP fixed, rate and time must offset: $\tfrac{4}{3} \times \tfrac{3}{4} = 1$.

#### Your turn

> [!question] Faded practice  
> A line runs **Dice** (cut wafers into chips) → **Attach** → **Inspect**, with top rates of 40, 30 and 50 units per hour. Release is 30 per hour, and 120 units are inside.
>
> Attach is upgraded to 60 per hour. The planner raises release as far as is useful and holds WIP at 120.
>
> - Step 1 (done for you): old time inside $= 120 / 30 = 4$ hours.
> - Step 2: Which step is the new bottleneck?
> - Step 3: What is the new throughput, and the percent gain?
> - Step 4: What is the new time inside?
> - Step 5: What if the same money had doubled Inspect's speed instead?

> [!check]- Answer & Why
>
> - **Step 2:** Dice, because 40 is now the smallest top rate.
> - **Step 3:** 40 per hour, a gain of $10/30 = 33\%$. Attach doubled, but its gain is capped where the next limit begins.
> - **Step 4:** $120 / 40 = 3$ hours, since the same WIP now drains faster.
> - **Step 5:** Throughput stays 30 per hour because Attach still limits the line. With release and WIP unchanged, time stays about 4 hours.

#### Repair two tempting beliefs

**"Speeding up any station speeds up the line."** It does not. In Case A, a 50% faster Prepare added no output. A faster bottleneck helps only until another limit takes over (Case C). Speeding up another step may still be worthwhile for cost or quality, but that is a different claim.

**"Keeping every machine busy maximizes output."** It does not. In the starting line, Prepare needs to work at only 60 of its 100 units per hour. Running it flat out adds 40 waiting units every hour and no finished ones.

Even matching release exactly to the bottleneck is risky on a real floor. Task times vary, and queues can grow very long as the release rate approaches the bottleneck's top rate. Planners may accept slightly less output in exchange for much less waiting.

#### Back to the scanner

In a fab, a wafer returns to the scanners many times, once for each printing pass. Suppose:

- there are 10 scanners, each making 200 wafer passes per hour while running;
- uptime is 90%;
- each wafer needs 60 passes.

If the scanners are the bottleneck, the fab's top output is:

$$
R = \frac{10 \times 200 \times 0.90}{60} = 30 \text{ wafers per hour} = 720 \text{ per day}
$$

With 43,200 wafers inside, $T = 43{,}200 / 720 = 60$ days.

Draw the boundary around the **whole fab**, and all the loops stay inside it. Little's law needs only the total inside, the exit rate and the average time.

The scanners also show why bottleneck time matters. If they are already running flat out, an extra lost hour cannot be made up, so 30 wafers of output are lost. A step with spare speed can often catch up.

### Exit Check (Production & Transfer)

> [!question] Part 1: Explain the cause  
> Without quoting the formula first, explain to a colleague why the number of items in a steady queue equals the exit rate times the time each item stays.

> [!check]- Answer & Why  
> Tag one item as it enters, and assume first in, first out. When it leaves, all the items that were ahead of it are gone. Those still inside are exactly the ones that arrived during its stay. Their number is the arrival rate times the stay. In a steady line, the arrival rate equals the exit rate.
>
> A good explanation includes both **why only later arrivals remain** and **why the line must be steady**.

> [!question] Part 2: Judge a new pitch  
> A company assembles AI chip packages. Each needs a set of processor chips, memory and a packaging slot. Monthly limits are:
>
> - processor chip sets: 50,000
> - memory sets: 45,000
> - packaging: 30,000
>
> It now orders and ships 30,000 packages per month, with 45,000 packages in progress.
>
> - **Pitch X:** "Double the processor chip supply and shipments will soar."
> - **Pitch Y:** "Raise packaging to 50,000 per month."
>
> Evaluate both. For Pitch Y, assume demand is ample and WIP stays at 45,000. Give the output and time inside before and after.

> [!check]- Answer & Why  
> **Now:** packaging is the bottleneck, and $T = 45{,}000 / 30{,}000 = 1.5$ months.
>
> **Pitch X:** shipments stay at 30,000 because processor chips are not the scarce input. Ordering the extra chips would only build up stock.
>
> **Pitch Y:** memory becomes the limit, so output rises to 45,000, not 50,000. That is a 50% gain from a 67% increase in packaging's top rate. Time inside becomes $45{,}000 / 45{,}000 = 1$ month.
>
> **What to check before believing it:** whether memory supply can really reach 45,000, whether customers will buy that many, and whether the new packaging line yields as many good units as the old one.

### Retention Anchors

**Core ideas**

- **Line throughput:** finished units per unit of time.
- **Work in progress:** units started but not finished.
- **Little's law:** $I = R \times T$.

**Cause and effect**

- Faster bottleneck, with enough supply and demand → more output, up to the next limit.
- Faster non-bottleneck → no extra output.
- Releasing faster than the bottleneck can handle → growing WIP and longer waits.
- Same throughput with less WIP → shorter time inside.

**Boundary conditions**

- Use long-run averages from a steady line.
- Measure $I$, $R$ and $T$ for the same boundary and the same kind of unit.
- If units are scrapped partway, entry and exit rates differ, so account for the scrapped units separately.
- Little's law links the three quantities. By itself, it does not tell you which one a change will move. Find the bottleneck and the release rule first.
