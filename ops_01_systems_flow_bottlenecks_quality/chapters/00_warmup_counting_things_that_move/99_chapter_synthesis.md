## Chapter 0 Synthesis: Warm-Up: Counting Things That Move

The chapter in one sentence: **follow the work, measure how fast it moves, track what piles up, and check how uneven it is.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Path of work: item, steps, handoffs"] -->|"shows where items can wait"| S["Stock: the pile at one moment"]
    D["Demand: what was asked for"] -->|"arrives over time"| I["Inflow"]
    R["Rates: items per unit of time"] -->|"measure"| I
    R -->|"set what could leave"| O["Actual outflow"]
    I -->|"adds to"| S
    S -->|"with inflow, caps"| O
    O -->|"removes from"| S
    S -->|"tracked step by step"| U["Update rule: End = Start + In - Out"]
    U -->|"rows become points"| G["Graph: height is the pile, slope is net flow"]
    V["Typical, spread, how often"] -->|"describe uneven arrivals"| I
    V -->|"reveal pile-ups that averages hide"| S
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if mixed up |
| --- | --- | --- | --- |
| **Time per item** vs **rate** | You ask how long one item takes | You ask how many items per period | "4 minutes per order" becomes "4 orders per minute" |
| **Demand** vs **finished work** | You count what was asked for | You count what was completed | Unfinished work disappears from view |
| **Step** vs **handoff** | Something is done to the item | The item changes holder | Every action gets counted as a handoff |
| **Stock** vs **flow** | You count what is there now | You count what moves per period | A count gets subtracted from a rate |
| **Could leave** vs **did leave** | You state the limit | You update the pile | Unused time gets counted as finished work |
| **Graph height** vs **slope** | You ask how big the pile is | You ask whether it is growing | A high but falling pile looks like it is getting worse |
| **Average** vs **median** | You need to rebuild a total | You want the middle case | A few large values distort your idea of "typical" |
| **Average** vs **range** | You want the equal share | You want the gap between extremes | "Fine on average" hides busy periods |
| **Percentage** vs **expected count** | You describe how often, out of 100 | You plan for a number of tries | An expected count gets treated as a promise |

### Interleaved Practice Set

Decide which idea each question needs before you calculate.

> [!question] 1. The repair stall  
> One repairer takes 15 minutes per phone. At 9:00, 1 phone is waiting. New phones arrive as follows: 2 from 9 to 10, 7 from 10 to 11, and 5 from 11 to 12. A phone can be worked on in the same hour it arrives.
>
> How many phones are unfinished at noon? With no new arrivals, how long would it take to clear them?

> [!check]- Answer & Why  
> The pace is 60 ÷ 15 = **4 phones per hour**.
>
| Hour | Start | In | Out | End |
| --- | --- | --- | --- | --- |
| 9–10 | 1 | 2 | 3 | 0 |
| 10–11 | 0 | 7 | 4 | 3 |
| 11–12 | 3 | 5 | 4 | 4 |
>
> **4 phones** are unfinished, needing 4 × 15 = **60 minutes**.
>
> The shortcut 1 + 14 − 12 = 3 is wrong. In the first hour there were only 3 phones to repair, and the spare capacity could not be saved for later.

> [!question] 2. The laundry shop  
> An attendant tags each bag (2 minutes per bag) and passes it to an operator. The operator washes and then dries it (treat this as a steady 4 bags per hour). A folder then takes it and folds it (5 minutes per bag). Bags arrive at 5 per hour.
>
> a) From the attendant to the end of folding, how many steps and handoffs are there?  
> b) Where does a pile grow, and by how much over 8 hours?  
> c) The owner offers to train the folder to take 3 minutes per bag. Will more bags get finished?

> [!check]- Answer & Why  
> a) **4 steps** (tag, wash, dry, fold) and **2 handoffs** (attendant to operator, operator to folder). Washing to drying is a new step with the same holder.
>
> b) Tagging can do 30 per hour, so bags pass quickly to washing, which does only 4. The pile before washing grows by 5 − 4 = 1 bag per hour, or **8 bags** in 8 hours.
>
> c) **No.** Folding already handles 12 per hour but receives at most 4. Raising it to 20 per hour leaves the flow into folding unchanged.

> [!question] 3. The car wash  
> The wash takes 2 minutes per car, one car at a time. No cars are there at the start. Arrivals in five 10-minute blocks are 6, 9, 7, 5 and 2.
>
> When is the pile of unfinished cars biggest? Is it biggest when arrivals are highest? What does the graph do in the fourth block?

> [!check]- Answer & Why  
> The wash can finish 5 cars per 10 minutes.
>
| Block | In | Out | Unfinished at end |
| --- | --- | --- | --- |
| 1 | 6 | 5 | 1 |
| 2 | 9 | 5 | 5 |
| 3 | 7 | 5 | 7 |
| 4 | 5 | 5 | 7 |
| 5 | 2 | 5 | 4 |
>
> The pile peaks at **7 cars**, at the end of blocks 3 and 4. Arrivals peaked earlier, in block 2. The pile kept growing in block 3 because arrivals, although falling, still beat departures.
>
> In block 4 the line is **flat**. The wash is busy, with 5 cars in and 5 out.

> [!question] 4. Two pharmacy counters  
> Each counter can serve 10 customers per hour. Each starts with nobody waiting. Arrivals over six hours are:
>
> - Counter A: 8, 9, 8, 7, 9, 7
> - Counter B: 3, 4, 14, 15, 7, 5
>
> Compare the average, median and range. Which counter builds a line, and how large does it get?

> [!check]- Answer & Why
>
| Measure | A | B |
| --- | --- | --- |
| Average | 48 ÷ 6 = 8 | 48 ÷ 6 = 8 |
| Median | 8 | (5 + 7) ÷ 2 = 6 |
| Range | 2 | 12 |
>
> With six values, the median is halfway between the third and fourth in sorted order.
>
> A never exceeds 10, so no line carries over. B's line at the end of each hour is 0, 0, 4, **9**, 6, 1. Arrivals exceeded the limit in 2 of 6 hours (about 33%), but people were still waiting after 4 of the hours (about 67%). A pile can outlast the rush that caused it.

### Novel Transfer Challenge

> [!question] The bike-share station  
> A station has **10 docks** and starts with **5 bikes**. In each half hour, assume all returns happen first and then all pickups. A rider who finds every dock full rides elsewhere. A rider who finds no bike walks away.
>
| Half hour | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Riders wanting to return | 1 | 2 | 8 | 6 | 1 | 0 |
| Riders wanting a bike | 4 | 5 | 1 | 0 | 6 | 6 |
>
> The manager says: "We average 3 returns and under 4 pickups per half hour. With 5 bikes and 10 docks, we're fine."
>
> a) How many riders are turned away, and why?  
> b) In what percentage of half hours is someone turned away?  
> c) Would 4 extra docks help only the riders returning bikes?

> [!check]- Answer & Why  
> There are now **two limits**: the station cannot hold fewer than 0 bikes or more than 10. Use only actual returns and actual pickups.
>
| Half hour | Start | Actual in | Actual out | End | Turned away |
| --- | --- | --- | --- | --- | --- |
| 1 | 5 | 1 | 4 | 2 | none |
| 2 | 2 | 2 | 4 | 0 | 1 wanting a bike |
| 3 | 0 | 8 | 1 | 7 | none |
| 4 | 7 | 3 | 0 | 10 | 3 returning |
| 5 | 10 | 0 | 6 | 4 | 1 returning |
| 6 | 4 | 0 | 4 | 0 | 2 wanting a bike |
>
> a) **7 riders**: 3 found no bike and 4 found no dock. Check the table: 5 + 14 − 19 = 0.
>
> b) 4 of 6 half hours, about **67%**. This is one short record, so it may not show the long-run frequency.
>
> c) **No.** With 14 docks, the station keeps the bikes it would have refused. The half hours end at 2, 0, 7, 13, 8 and 2 bikes, and only **1 rider** (in half hour 2) is turned away. Refusing returns early had caused a bike shortage later.
>
> The manager's averages were correct but left out the timing, the spread and both limits.

**Before moving on,** try saying this from memory: *name the item and its path, match the units, apply the limits row by row, then ask how uneven the arrivals are.*
