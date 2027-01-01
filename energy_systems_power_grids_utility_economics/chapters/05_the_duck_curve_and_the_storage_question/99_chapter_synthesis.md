## Chapter 5 Synthesis: The Duck Curve and the Storage Question

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Sun position and weather"] --> B["Solar and wind output:<br/>variable and uncertain"]
    B --> C["Net load each hour:<br/>demand - solar - wind"]
    B --> U["Forecast error"]
    U --> R["Reserve or other late action"]

    C --> D["Low midday floor"]
    C --> E["Steep evening climb<br/>and net peak"]

    D --> F{"What is the limit?"}
    F -->|"No room in the system"| G["Oversupply curtailment"]
    F -->|"Path to the room is too small"| H["Congestion curtailment"]

    G --> I["Need for flexibility<br/>at the right place and time"]
    H --> I
    E --> I

    I --> J["Storage: convert, wait,<br/>convert back, lose some"]
    J --> K["MW: how fast"]
    J --> L["MWh: how much"]
    J --> M["Losses: how much comes back"]

    K --> N["Hour-by-hour<br/>state-of-charge check"]
    L --> N
    M --> N

    N --> O["Match to the job:<br/>seconds, hours, days, seasons"]
    O --> P["Test the claim: peak, total,<br/>losses, use pattern, ruling"]

    N -.->|"charging adds demand,<br/>discharging adds supply"| C
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask… | Use the second to ask… | What goes wrong if you swap them |
| --- | --- | --- | --- |
| **Variability** vs **uncertainty** | How much will output change? | How far off might the forecast be? | You treat a predictable sunset as a surprise, or an unexpected cloud bank as planned |
| **Demand** vs **net load** | What are customers using? | What is left after solar and wind? | You miss the midday floor and the evening climb |
| **Nameplate capacity** vs **output in that hour** | What is the most it is rated to make? | What is it making now? | You subtract noon solar from a peak after dark |
| **Oversupply** vs **congestion** curtailment | Does the whole system lack room? | Is the path to the room too small? | You build a line when there is no room, or add demand on the wrong side of a full line |
| **MW** vs **MWh** | How fast? | How much? | A store passes the peak test but runs empty early |
| **Round-trip efficiency** vs **standing loss** | What comes out for what goes in, under stated conditions? | What drains away each period while waiting? | You ignore waiting time, or count the same loss twice |
| **Daily shifting** vs **multi-day backup** | Can it move noon energy to the evening? | Can it cover a running shortage over days? | Matching the MW is mistaken for having enough MWh |
| **Cost of capacity** vs **cost per delivered MWh** | What does it cost to build the space? | What does that payment cost per MWh actually used? | A rarely used store looks as cheap as a daily one |

### Interleaved Practice Set

All places and figures below are made up for practice. In each one, decide which idea applies before you calculate.

> [!question] 1. The town that wants to double its solar  
> A town has 600 MW of solar and 200 MW of wind. Its other plants cannot go below 200 MW. It has no exports, storage or flexible demand.
>
| Hour | Demand (MW) | Solar fraction | Wind fraction |
| --- | --- | --- | --- |
| 12:00 | 650 | 0.80 | 0.30 |
| 16:00 | 740 | 0.50 | 0.20 |
| 19:00 | 900 | 0.00 | 0.25 |
>
> A councillor says, "Doubling our solar will ease the 19:00 peak."
>
> **(a)** Find the net load in each hour and any surplus.  
> **(b)** Find the net-load ramp from 16:00 to 19:00.  
> **(c)** Redo both with 1,200 MW of solar. Is the councillor right?

> [!check]- Answer & Why  
> **(a)** Net load = demand − solar − wind, in the same hour.
>
> - 12:00: 650 − 480 − 60 = **110 MW**. This is below the 200 MW floor, so **90 MW** is surplus.
> - 16:00: 740 − 300 − 40 = **400 MW**
> - 19:00: 900 − 0 − 50 = **850 MW**
>
> **(b)** (850 − 400) ÷ 3 h = **150 MW per hour**.
>
> **(c)**
>
> - 12:00: 650 − 960 − 60 = **−370 MW**, so the surplus above the floor is **570 MW**.
> - 16:00: 740 − 600 − 40 = **100 MW**
> - 19:00: still **850 MW**
> - Ramp: (850 − 100) ÷ 3 = **250 MW per hour**
>
> The councillor is wrong. Zero solar fraction times any capacity is zero. Doubling solar leaves the peak unchanged, deepens the midday floor and steepens the climb. With nowhere to put the surplus, it becomes **oversupply curtailment**.
>
> If plants actually stay at 200 MW at 16:00 and the extra solar is curtailed, their output climbs from 200 to 850 MW, or about 217 MW per hour. That is still steeper than before.

> [!question] 2. Enough energy, but the lights still flicker  
> A battery holds 100 MWh, has a 40 MW power limit and starts empty. All losses are counted while charging, with efficiency 0.8. Each step is one hour.
>
> 
>
```python
# charging
take = min(surplus, power * step, (capacity - soc) / efficiency)
soc += take * efficiency
# discharging
give = min(shortage, power * step, soc)
soc -= give
```
>
> There is a 60 MW surplus for three hours, then a 50 MW shortage for two hours.
>
> **(a)** Trace the state of charge. How much is curtailed, and how much demand is unmet?  
> **(b)** The surplus was 180 MWh and the shortage only 100 MWh. Why was there still a shortage?  
> **(c)** Raise only the power limit to 50 MW. What changes?

> [!check]- Answer & Why  
> **(a)**
>
| Hour | Taken (MWh) | Given (MWh) | soc at end (MWh) | Curtailed | Unmet |
| --- | --- | --- | --- | --- | --- |
| 1 | 40 | 0 | 32 | 20 | 0 |
| 2 | 40 | 0 | 64 | 20 | 0 |
| 3 | 40 | 0 | 96 | 20 | 0 |
| 4 | 0 | 40 | 56 | 0 | 10 |
| 5 | 0 | 40 | 16 | 0 | 10 |
>
> Curtailed: **60 MWh**. Unmet: **20 MWh**.  
> Check: 120 × 0.8 = 80 + (16 − 0) = 96. ✓
>
> **(b)** The **power limit** blocked it. The store still had 16 MWh left but could not release energy fast enough.
>
> **(c)** It takes 50, 50 and then 25 MWh, reaching 100 MWh. It then gives 50 and 50. Unmet demand falls to **zero**, but curtailment only falls to **55 MWh**, because the store now fills up. Relieving one limit exposed the next.

> [!question] 3. Where should the battery go?  
> A wind site with no local demand can produce 500 MW. Its only line to the city carries 300 MW. The city's other plants are running well above their minimum. The strong wind lasts six hours.
>
> A developer offers a battery rated 200 MW, with 400 MWh deliverable, 0.8 efficiency (losses counted on charging), starting empty.
>
> **(a)** What kind of curtailment is this?  
> **(b)** Should the battery sit at the wind site or in the city?  
> **(c)** How much wind energy is still curtailed?  
> **(d)** Later, wind output drops to 150 MW. How fast can the battery send energy to the city?

> [!check]- Answer & Why  
> **(a)** **Congestion.** The city has room, since its plants could turn down, but the path is too small.
>
> **(b)** **At the wind site.** A city battery would have to charge through a line that is already full, so it could not absorb the blocked wind.
>
> **(c)** Blocked energy is 200 MW × 6 h = 1,200 MWh. Filling the battery takes 400 ÷ 0.8 = 500 MWh, which takes 2.5 hours. That leaves **700 MWh** curtailed.
>
> **(d)** The line has 300 − 150 = 150 MW spare, so the battery can send at most **150 MW**, even though it is rated 200 MW. At that rate, 400 MWh lasts about 2.7 hours.

> [!question] 4. One battery price, two very different jobs  
> An island can build storage for $300,000 per MWh of capacity ($K$). Each year it must pay 10\% of that cost ($a$). Use $c = K \times a \div N$, where $N$ is cycles per year. This counts capital cost only.
>
> - **Job A:** supply 50 MW for 4 evening hours, 300 times a year.
> - **Job B:** supply 50 MW continuously through a 5-day calm, cloudy spell, about once a year.
>
> A planner says, "Our evening battery already delivers 50 MW, and our wind farms are in five nearby spots, so we are covered."
>
> Compare the MWh and cost per delivered MWh, then judge the claim. Treat capacity as deliverable MWh.

> [!check]- Answer & Why
>
|  | Job A | Job B |
| --- | --- | --- |
| Energy needed | 50 × 4 = **200 MWh** | 50 × 120 = **6,000 MWh** |
| Capital cost | $60 million | $1.8 billion |
| Cost per delivered MWh | $300,000 × 0.10 ÷ 300 = **$100** | $300,000 × 0.10 ÷ 1 = **$30,000** |
>
> **The claim fails.** The MW match, but Job B needs **30 times** the MWh. A full evening battery would cover 4 of the 120 hours.
>
> Nearby wind farms may not help either. If one weather system is wider than their spacing, they drop together. The planner should check same-hour records. Job B may call for much cheaper capacity or another backup source.

### Novel Transfer Challenge

> [!question] The freezer that calls itself a battery  
> A frozen-food warehouse advertises a "5 MW, 20 MWh virtual battery."
>
> - From 11:00 to 15:00, its compressors draw an **extra** 5 MW to chill the food below its usual temperature.
> - In the evening, the compressors cut back and let the food warm to its usual temperature.
> - Their normal evening draw is only **3 MW**.
> - As a simplification, treat all the extra cooling as banked at once, then waiting four one-hour periods, losing 5% per period, before a 4-hour evening peak begins.
> - Assume one MWh of surviving cooling saves one MWh of compressor electricity.
>
> **(a)** What power and energy can it really offer during the peak?  
> **(b)** What fraction of the extra 20 MWh is saved during the peak?  
> **(c)** A solar farm is being curtailed because its line to the warehouse's city is full. Does the extra noon demand rescue that solar?  
> **(d)** What plays the role of "state of charge" here, and what if clouds erase the forecast noon surplus?

> [!check]- Answer & Why  
> **(a)** The compressors cannot cut more than they normally draw, so the limit is **3 MW**, not 5 MW. The surviving cooling is $20 \times 0.95^4 \approx$ **16.3 MWh**. Over a 4-hour peak, a 3 MW cut uses at most **12 MWh**. Charging power and discharging power need not be equal.
>
> **(b)** 12 ÷ 20 = **60%** during the peak. Some cooling remains afterwards and may save more later, though it keeps leaking. Leakage during the peak also reduces what is left, but enough remains here to sustain the 3 MW cut for all four hours.
>
> **(c)** **No, not while the line stays full.** The extra demand is on the far side of the bottleneck. It could help with oversupply elsewhere, or with this farm's curtailment at times when the line has spare room.
>
> **(d)** The **extra cooling still held in the food** is the state of charge. It cannot go below the usual level in this plan, and its upper limit is set by how cold the goods may safely get. If clouds remove the surplus, pre-cooling may draw on other plants instead. The operator needs an updated forecast, a rule for reducing or cancelling the extra cooling, and another source for the evening if the store is not filled.
>
> **Ruling:** it can usefully shift demand for a few hours, but "5 MW, 20 MWh" overstates what comes back. It returns no electricity to the grid. It only avoids using some later.
