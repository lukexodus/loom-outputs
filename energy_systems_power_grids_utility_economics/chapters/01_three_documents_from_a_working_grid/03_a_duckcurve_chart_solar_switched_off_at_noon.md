## A Duck-Curve Chart: Solar Switched Off at Noon

### Advance Organizer

**Where you are:** Chapter 1 has you reading documents from a working grid. This one is a daily chart from California.

**What you bring:**

- **ch00.it04:** On a power-versus-time graph, energy is the area under the line, which you can estimate by adding hourly rectangles.
- **ch01.it01:** Electricity travels from generation, through transmission and distribution, to the load.

**The problem this unit solves:** On a bright spring day, working solar farms can be turned down at noon. A few hours later, other power sources must increase their output very quickly. One chart explains both.

**One fact to hold first:** The wires themselves keep almost no stock of electricity. At every instant, the power put in must match the power taken out, including any lost along the way or used to charge batteries. A large mismatch can set off protective disconnections.

> [!question] Entry Prediction  
> It is noon on a mild, sunny spring day. Several solar farms are producing much less than the sunlight allows.
>
> 1. What is the most likely reason?
> 2. If 10% more panels are built, will the useful solar energy at noon rise by 10%?

> [!check]- Answer & Why
>
> 1. A likely reason is that there is **no room for the power**. Demand is modest, other sources are still running, and solar output is near its daily high, so some solar is turned down on purpose.
> 2. **No.** If there is already too much at noon, extra panels add mostly unused power at that hour. They can still help at other hours.

### Concrete-to-Abstract Model

#### The concrete day

The weather is mild, so homes need little heating or air conditioning. People still use lights, refrigerators and computers. The sun rises, solar output climbs, peaks around midday, and disappears in the evening while people are still using power.

The chart below uses **rounded teaching numbers**, not measurements from a particular date.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" width="100%" role="img" aria-label="Demand and net load over a spring day (svg_diagram)">  
<title>Spring day: demand and net load (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" fill="none">  
<path d="M60 30V300H610" />  
<path d="M60 210H610M60 120H610M60 30H610" opacity="0.15" />  
<path d="M60 255H610" stroke-dasharray="2 4" opacity="0.6" />  
</g>  
<polygon points="289,255 381,255 381,264 358,282 335,282 312,273 289,264" fill="`#d9730d`" opacity="0.35" />  
<polyline points="60,111 129,129 198,111 243,93 289,102 335,102 381,93 427,84 450,75 473,57 495,48 541,66 610,102" fill="none" stroke="`#3b82c4`" stroke-width="3" />  
<polyline points="60,138 129,156 198,138 243,192 289,255 335,255 381,255 427,201 450,147 473,102 495,75 541,93 610,129" fill="none" stroke="`#d9730d`" stroke-width="3" />  
<polyline points="289,264 312,273 335,282 358,282 381,264" fill="none" stroke="`#d9730d`" stroke-width="2" stroke-dasharray="5 3" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="52" y="304" text-anchor="end">0</text><text x="52" y="214" text-anchor="end">10</text><text x="52" y="124" text-anchor="end">20</text><text x="52" y="34" text-anchor="end">30</text>  
<text x="14" y="18">GW</text>  
<text x="60" y="318" text-anchor="middle">00:00</text><text x="198" y="318" text-anchor="middle">06:00</text><text x="335" y="318" text-anchor="middle">12:00</text><text x="473" y="318" text-anchor="middle">18:00</text><text x="610" y="318" text-anchor="middle">24:00</text>  
<text x="335" y="243" text-anchor="middle">belly</text>  
<text x="335" y="296" text-anchor="middle">curtailed</text>  
<text x="434" y="150" text-anchor="end">neck (ramp)</text>  
<text x="504" y="68">head</text>  
<text x="606" y="250" text-anchor="end">floor 5 GW</text>  
<text x="100" y="20" fill="`#3b82c4`">━ demand</text><text x="200" y="20" fill="`#d9730d`">━ net load</text><text x="300" y="20" fill="`#d9730d`">┅ if nothing were curtailed</text>  
</g>  
</svg>

| Time | Demand (GW) | Wind (GW) | Solar available (GW) | Solar curtailed (GW) | Net load (GW) |
| --- | --- | --- | --- | --- | --- |
| 03:00 | 19 | 3 | 0 | 0 | 16 |
| 08:00 | 23 | 2 | 9 | 0 | 12 |
| 12:00 | 22 | 2 | 18 | 3 | 5 |
| 16:00 | 24 | 2 | 11 | 0 | 11 |
| 19:00 | 28 | 3 | 0 | 0 | 25 |

The orange line's shape, with its low belly and raised neck, gives the **duck curve** its name.

#### Three new ideas

**1. Demand versus net load.** *Demand* is the power customers are drawing. *Net load* is what remains for all other sources after wind and solar have contributed:

$$
\text{net load} = \text{demand} - \text{wind used} - \text{solar used}
$$

**2. Curtailment** is deliberately producing less than the equipment could produce right now:

$$
\text{curtailment} = \text{solar available} - \text{solar used}
$$

**3. Evening ramp** is the steep climb in net load as the sun sets. It is measured in GW **per hour**: how quickly the other supply must increase.

#### Why not turn everything else off?

Some power stations cannot shut down at noon and restart in time for sunset, and some are needed to keep the grid stable. So they stay on at a low level. In this unit that minimum is called the **floor**, set at 5 GW. Real floors vary, and we first assume no batteries and no sales to neighbouring areas.

```mermaid
flowchart TD
    D["Demand"] --> R["Room for solar = demand - wind - floor"]
    W["Wind"] --> R
    F["Floor: other plants kept on"] --> R
    R --> Q{"Solar available more than room?"}
    Q -->|Yes| C["Use what fits and curtail the rest"]
    Q -->|No| U["Use all the solar"]
    C --> N["Net load = demand - wind used - solar used"]
    U --> N
    N --> E["Sunset: solar falls and net load climbs"]
```

**The invariant:** supply and use must match at each moment. When the other sources cannot go lower and there is nowhere else to send power, something else must give. In this model, that is solar.

#### How large is this in real life?

California curtailed about 3,766 GWh of wind and solar during 2025, with solar making up 92%. [plotly](https://plotly.com/blog/duck-curve-guide/)

Our chart shows only one cause, a surplus across the whole system. Crowded local power lines are another. In the 2024 accounting, local curtailment made up 92% of the total, far more than the system-wide kind. A statewide chart alone cannot tell you where a line was full. [cali-energy](https://cali-energy.com/blog/california-solar-curtailment-duck-curve)

### Worked -> Faded Practice + Misconception Repair

#### Worked example A: energy discarded at midday

Each row represents one full hour. Wind is 2 GW and the floor is 5 GW.

**Step 1: Find the room for solar at 12:00.** The floor and wind already cover part of demand.

$$
22 - 2 - 5 = 15\ \text{GW}
$$

**Step 2: Compare with what is available.** The panels could give 18 GW, but only 15 GW fits, so 3 GW is curtailed.

**Step 3: Repeat for every hour.** Demand and sunlight change, so each hour needs its own comparison.

| Hour starting | Demand | Room | Solar available | Curtailed |
| --- | --- | --- | --- | --- |
| 10:00 | 22 | 15 | 16 | 1 |
| 11:00 | 22 | 15 | 17 | 2 |
| 12:00 | 22 | 15 | 18 | 3 |
| 13:00 | 22 | 15 | 18 | 3 |
| 14:00 | 23 | 16 | 17 | 1 |

**Step 4: Add the hourly rectangles.** Each GW lasting one hour is 1 GWh.

$$
1+2+3+3+1 = 10\ \text{GWh}
$$

**Step 5: Compare with the total available.** A share is easier to judge than a bare total.

$$
\frac{10}{86} \approx 11.6\%
$$

The same procedure as a loop:

```python
demand = [22, 22, 22, 22, 23]
solar = [16, 17, 18, 18, 17]
curtailed = 0
for i in range(5):
    room = demand[i] - 2 - 5   # subtract wind and floor
    if solar[i] > room:
        curtailed = curtailed + (solar[i] - room)
print(curtailed, "GWh")        # 10 GWh
```

#### Worked example B: the evening ramp

**Step 1: Find the change in net load** from 16:00 to 19:00, because this is the steep part.

$$
25 - 11 = 14\ \text{GW}
$$

**Step 2: Divide by the time**, because speed of change is what strains the other sources.

$$
\frac{14}{3} \approx 4.7\ \text{GW per hour}
$$

**Step 3: Find the causes.** Solar fell by 11 GW, demand rose by 4 GW, and wind rose by 1 GW, which offsets part of the climb: $11 + 4 - 1 = 14$. Most of this ramp comes from **solar leaving**.

#### Your turn: a quiet spring Sunday

> [!question] Faded step  
> Wind is 3 GW and the floor is 5 GW.
>
| Hour starting | Demand (GW) | Solar available (GW) |
| --- | --- | --- |
| 11:00 | 20 | 16 |
| 12:00 | 20 | 18 |
| 13:00 | 21 | 17 |
>
> 1. Find the curtailed energy and its share of the available solar energy.
> 2. Net load is 14 GW at 17:00 and 24 GW at 19:00. Find the ramp.

> [!check]- Answer & Why
>
> 1. Room is $20-3-5=12$, then 12, then 13 GW. Curtailment is $4+6+4=14$ GWh. Available energy is $16+18+17=51$ GWh, so the share is $14/51 \approx 27\%$. It is higher than in the worked example because demand is lower and wind is higher, leaving less room.
> 2. $(24-14)/2 = 5$ GW per hour. Divide by 2 because the climb takes two hours.

#### Misconception 1: "Curtailed solar means the panels are faulty"

**This is false.** Curtailed panels *could* produce more, but are instructed or set not to. A fault removes the ability to produce. Curtailment leaves that ability unused.

A useful clue is timing. Widespread curtailment on mild, sunny middays matches a lack of room. To tell the two apart at a particular farm, check its instruction and equipment records. A low output reading alone cannot settle it.

#### Misconception 2: "Each added panel delivers as much useful energy as the last"

**This is false once the room fills up.** Build 10% more panels in the worked example:

- From 10:00 to 15:00, they could produce another 8.6 GWh. All five hours are already full, so **all 8.6 GWh is curtailed**.
- At 16:00, the extra 1.1 GW fits and is useful.
- At 19:00, there is no sun, so they add nothing.
- The 16:00 net load drops to 9.9 GW, so the ramp **steepens** to $(25-9.9)/3 \approx 5.0$ GW per hour.

The new panels may cost as much as the old ones while delivering less useful energy. A cost per MWh that assumes every MWh is used therefore misses part of the picture, including what it takes to handle the ramp.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using the phrase "duck curve," explain to a friend why net load dips at noon, why some solar is discarded, and why net load climbs steeply at sunset.

> [!check]- Answer & Why  
> A good answer links these causes:
>
> - **Dip:** high solar output leaves less demand for other sources to meet.
> - **Discard:** other sources reach their floor, and any batteries, outside buyers and power lines cannot take the rest.
> - **Climb:** solar output falls while demand stays high or rises, so other supply must replace it within a few hours.
>
> "People use less at noon" is not enough. In our chart, demand changes far less than net load does.

> [!question] 2. Test a storage claim  
> A proposal says: "Our 6 GWh battery ends curtailment on the worked-example day. Power can be saved like fuel in a tank."
>
> The battery starts empty and can charge or discharge at no more than 2 GW. Assume it returns all it takes in (real batteries return somewhat less). Is the claim right? If the battery supplies 2 GW at 19:00, what ramp is left for the other sources from 16:00?

> [!check]- Answer & Why  
> **The claim is wrong.** Hourly curtailment is 1, 2, 3, 3, 1 GW. The battery takes 1, 2 and 2 GWh in the first three hours, then 1 GWh before it is full.
>
> It saves 6 GWh, leaving **4 GWh curtailed**. At 12:00 its 2 GW charging limit is too small, and later its 6 GWh capacity is used up. You must check both **power** (how fast) and **energy** (how much).
>
> At 19:00 the other sources supply $25-2=23$ GW. Their ramp is $(23-11)/3 = 4$ GW per hour, down from 4.7.
>
> Electricity is not simply left in a tank. It needs a device that takes it in and gives it back, with limits and losses.

### Retention Anchors

**Core primitives**

- **Net load** = demand − wind used − solar used.
- **Curtailment** = what could be produced − what is used.
- **Evening ramp** = rise in net load ÷ hours taken.

**Causal edges**

- Strong midday solar → lower net load → floor reached → curtailment.
- Sunset → solar falls → net load climbs → other supply must increase quickly.
- More panels → possibly more curtailment at noon and a steeper evening ramp.
- Batteries → move some surplus to later, within their GW and GWh limits.

**Boundary conditions**

- Extra panels remain fully useful in hours that still have room.
- Curtailment can come from crowded local lines even when the whole system has no surplus.
- Some charts already subtract rooftop solar from demand, so check what "demand" includes.
- The 5 GW floor and the chart values are teaching assumptions, not fixed properties of a grid.
