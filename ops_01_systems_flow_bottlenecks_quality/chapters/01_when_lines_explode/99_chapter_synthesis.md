## Chapter 1 Synthesis: When Lines Explode

The chapter in one chain: **work arrives, capacity limits how fast it leaves, the difference piles up, and the pile costs time.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Arrival rate"] --> U["Utilization = arrival rate ÷ capacity"]
    C["Capacity"] --> U
    U -->|"higher means less"| S["Spare capacity = capacity − arrival rate"]

    A -->|"stays above capacity"| B["Backlog grows"]
    V["Uneven arrivals and service times"] -->|"temporary overload"| B

    B --> R["Recovery time = backlog ÷ spare capacity"]
    S --> R
    S -->|"zero spare"| N["Existing backlog does not drain"]

    B --> W["WIP: items inside now"]
    C -->|"upper limit on"| T["Throughput: items finished per unit of time"]
    W --> F["Average flow time = average WIP ÷ throughput"]
    T --> F
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you swap them |
| --- | --- | --- | --- |
| **A:** Capacity **B:** Throughput | Asking what the system *could* finish | Asking what it *did* finish | A quiet hour makes staff look incapable |
| **A:** Backlog ÷ spare capacity **B:** WIP ÷ throughput | A pile is draining while new work still arrives | The system is steady and you want average time inside | You mistake the time to clear a pile for one item's typical stay |
| **A:** Utilization **B:** Spare capacity | Describing how loaded the system is, as a share | Calculating how fast a backlog drains, as a rate | "Only 5 points busier" hides a large loss of slack |
| **A:** Average overload **B:** Variability | Arrivals exceed capacity over a sustained period | Lines form even though average capacity is enough | You look only at averages and miss the bunching |
| **A:** WIP **B:** Flow time | Counting items inside at an instant or on average | Measuring how long an item stays | A count gets reported as a duration |
| **A:** Balanced flat line **B:** Flat line with walkouts | Arrivals equal service and nobody leaves early | Arrivals exceed service and people give up | Lost customers stay invisible |

### Interleaved Practice Set

Assume smooth, steady rates unless a problem says otherwise. For each one, decide which idea applies before calculating.

> [!question] 1. The smoothie stall  
> With a line waiting, a stall can make 60 drinks per hour. Orders normally arrive at 48 per hour. A 30-minute rush brings orders at 90 per hour, starting with no line.
>
> a) A coworker says, "We usually serve 48 an hour, so that's our capacity." Are they right?  
> b) How long after the rush does the line take to clear?  
> c) What if normal demand were 54 per hour instead?

> [!check]- Answer & Why  
> a) No. 48 is what gets served when 48 arrive. Capacity is 60.
>
> b) The line grows by (90 − 60) × 0.5 = **15 drinks**. Spare capacity afterward is 60 − 48 = 12 per hour, so recovery takes 15 ÷ 12 = **1.25 hours (75 minutes)**.
>
> c) Spare capacity falls to 6 per hour, so recovery takes **2.5 hours**. Utilization rises from 80% to 90%, and halving the slack doubles the recovery time.

> [!question] 2. The laptop repair shop  
> A shop is steady, with 24 laptops inside on average and 8 finished per day. The technicians are fully busy. The owner takes in extra jobs until 40 are inside, then goes back to accepting 8 per day.
>
> a) What was the average flow time before, and what is it once things settle?  
> b) "We finish one laptop every working hour, so each repair takes an hour." What is wrong with this? (The shop works 8 hours a day.)

> [!check]- Answer & Why  
> a) Before: 24 ÷ 8 = **3 days**. After: 40 ÷ 8 = **5 days**. Fully busy technicians can't raise throughput, so the extra WIP becomes extra time inside.
>
> b) One finish per hour describes the spacing between laptops leaving. An average laptop still spends 3 or 5 days inside. These are averages, so also check the age of the oldest unfinished job.

> [!question] 3. Two identical help desks  
> Each desk receives 10 visitors per hour on average and takes 5 minutes per visitor on average. At Desk A, someone arrives exactly every 6 minutes and every visit takes exactly 5 minutes. Desk B is steady over the long run but uneven, and averages 3 visitors inside.
>
> What is the average time inside at each desk? Is the worker at Desk B slower?

> [!check]- Answer & Why  
> Desk A: nobody waits, so each visitor is inside for **5 minutes**.
>
> Desk B: 3 ÷ 10 per hour = 0.3 hours, or **18 minutes**. With 5 minutes of service on average, about 13 minutes is waiting.
>
> The worker is not slower, since average service time is the same. Bunched arrivals or long visits create lines, and idle time during quiet spells cannot be saved for those moments.

> [!question] 4. Two flat lines  
> At two counters, the waiting line holds about 12 people all afternoon. Both can serve 30 per hour.
>
> - Counter X: 30 arrive per hour and nobody gives up.
> - Counter Y: 40 arrive per hour and 10 per hour give up.
>
> a) What is the average time spent in each line?  
> b) If X's capacity rose to 36 per hour, how long would its line take to clear?

> [!check]- Answer & Why  
> a) X: 12 ÷ 30 per hour = **24 minutes**.
>
> Y: people leave the line at 40 per hour (30 to service and 10 giving up), so the average across everyone who joins is 12 ÷ 40 = **18 minutes**. This is *not* necessarily the wait of those who get served. Y's shorter figure does not mean better service, because a quarter of arrivals leave without any.
>
> b) Spare capacity would be 36 − 30 = 6 per hour, so 12 ÷ 6 = **2 hours**.

### Novel Transfer Challenge

> [!question] Washing seabirds after an oil spill  
> A rescue team can wash 5 birds per hour. Birds normally arrive at 4 per hour, and there is no line. Then for 6 hours they arrive at 9 per hour, before returning to 4 per hour.
>
> Every washed bird goes straight to a drying pen for exactly 3 hours. The pen holds 16 birds. Washing continues around the clock, and no bird leaves the queue unwashed.
>
> a) How many birds are waiting when the surge ends?  
> b) With no changes, how long does it take to clear them?  
> c) A volunteer offers extra equipment that raises washing capacity to 6 per hour. How long does recovery take now?

> [!check]- Answer & Why  
> a) (9 − 5) × 6 = **24 birds**.
>
> b) Spare capacity is 5 − 4 = 1 per hour, so recovery takes **24 hours**. The pen holds 5 × 3 = 15 birds during this period, which fits.
>
> c) The tempting answer is 24 ÷ 2 = 12 hours. But washing 6 per hour would put 6 × 3 = **18 birds** in a pen that holds 16.
>
> The pen can support at most 16 ÷ 3 = 5⅓ birds per hour. That is now the limit for the whole system. Spare capacity is 5⅓ − 4 = 1⅓ per hour, so recovery takes 24 ÷ 1⅓ = **18 hours**.
>
> **Why it matters:** speeding up one step helps only until another step limits the flow. To get down to 12 hours, the pen needs at least 18 places, or drying must take no more than 2⅔ hours without harming the birds.
