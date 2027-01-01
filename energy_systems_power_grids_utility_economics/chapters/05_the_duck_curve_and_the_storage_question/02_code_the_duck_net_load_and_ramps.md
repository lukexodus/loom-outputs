## Code the Duck: Net Load and Ramps

### Advance Organizer

Picture the duck-curve chart where you switched solar off at noon. Demand stayed the same, but the load left for other power plants jumped. That leftover is **net load**:

$$
\text{net load} = \text{demand} - \text{solar} - \text{wind}
$$

**Goal.** You will write a short program that finds three things as solar capacity grows:

| Quantity | Question it answers |
| --- | --- |
| Midday floor | How low must the other plants be able to go? |
| Evening peak | How much output must they still supply? |
| Steepest climb | How fast must they be able to raise output? |

**What you need from before**

- **Lists, loops and conditions:** a list holds one value per hour, a `for` loop visits each hour, and an `if` acts only when its test is true.
- **Variable and uncertain sun and wind:** their output changes partly on a predictable daily pattern and partly through forecast error. This program models a given day's pattern and no forecast error.

**When to use this procedure:** whenever a proposal, plan or claim says that adding solar or wind changes what the rest of the grid has to do.

> [!question] Entry Prediction  
> A grid's solar capacity rises from 10 GW to 30 GW. Its evening demand peak is at 18:00, after the sun has stopped producing there. Predict what happens to (a) the lowest net load of the day, (b) the highest net load, and (c) the steepest one-hour climb.

> [!check]- Answer & Why  
> (a) The floor falls a lot, because solar subtracts most at midday.  
> (b) The peak does **not move**, because $30 \times 0 = 0$ at 18:00.  
> (c) The climb gets steeper, because it starts from a lower point and must reach the same peak.
>
> The tempting wrong step is to treat "more solar" as lowering the whole curve. It lowers each hour only by what solar produces *in that hour*.

### Conceptual Why: Three New Ideas

**1. Ramp rate** is how fast a power level changes:

$$
\text{ramp rate} = \frac{\text{later net load} - \text{earlier net load}}{\text{time between them}}
$$

Its unit is GW per hour. A positive value means other plants must raise output, and a negative value means they must lower it. If they cannot raise it fast enough, the shortfall is drawn from the spinning machines and frequency falls.

**2. Minimum stable plant output** is the lowest level at which a running plant can keep operating steadily. A plant cannot always be turned down smoothly to zero. Suppose the plants that must stay on total 20 GW of nameplate capacity and none can go below 40% of it. Their combined minimum is $20 \times 0.40 = 8$ GW.

Switching one off instead is not free of consequences: restarting takes time, and it may be needed at 18:00.

**3. Net load as solar capacity grows.** Each hour's solar output is modeled as:

$$
\text{solar output} = \text{nameplate capacity} \times \text{fraction available that hour}
$$

The list of fractions is the daily **shape**. Raising capacity stretches the shape upward, but an hour with a fraction of zero stays at zero.

### Worked Example

The data below describe an invented grid on one day. Each list has 24 values in GW or as fractions, starting at 00:00.

```mermaid
flowchart TD
    A[Choose a solar capacity] --> B[Reset floor, peak, steepest]
    B --> C[Take the next hour]
    C --> D[net = demand - solar - wind]
    D --> E[Update floor and peak]
    E --> F[Change = net - previous hour]
    F --> G[Keep the largest rise]
    G --> H{More hours?}
    H -- yes --> C
    H -- no --> I[Print results]
    I --> J{More capacities?}
    J -- yes --> A
```

```python
demand = [22,21,20,20,21,23,27,28,29,29,29,29,29,29,29,30,31,33,37,35,33,30,27,24]
solar_shape = [0,0,0,0,0,0,0.05,0.2,0.4,0.6,0.7,0.8,0.8,0.8,0.7,0.55,0.35,0.15,0,0,0,0,0,0]
wind = [4,4,4,4,4,4,3,3,2,2,2,2,2,2,2,3,3,3,3,4,4,4,4,4]

for solar_cap in [0, 10, 20, 30]:      # outer loop: one full day per capacity
    floor = 999                        # start absurdly high so hour 0 replaces it
    peak = 0                           # start low so any real value replaces it
    steepest = 0                       # largest rise found so far
    previous = 0                       # will hold last hour's net load
    for hour in range(24):             # hour = 0, 1, ... 23
        # [hour] picks that hour's entry from a list
        net = demand[hour] - solar_cap * solar_shape[hour] - wind[hour]
        if net < floor:                # new lowest value?
            floor = net
            floor_hour = hour
        if net > peak:                 # new highest value?
            peak = net
            peak_hour = hour
        if hour > 0:                   # hour 0 has no earlier hour here
            change = net - previous    # over 1 hour, so this is GW per hour
            if change > steepest:
                steepest = change
                steep_hour = hour      # the hour where the climb ends
        previous = net                 # save for the next pass
    # round(x, 1) shows one decimal place
    print(solar_cap, "GW solar: floor", round(floor, 1), "GW at", floor_hour,
          "| peak", round(peak, 1), "GW at", peak_hour,
          "| steepest", round(steepest, 1), "GW/h into", steep_hour)
```

**Printed result**

```plaintext
0 GW solar: floor 16 GW at 2 | peak 34 GW at 18 | steepest 5.0 GW/h into 6
10 GW solar: floor 16 GW at 2 | peak 34 GW at 18 | steepest 5.5 GW/h into 18
20 GW solar: floor 11.0 GW at 11 | peak 34 GW at 18 | steepest 7.0 GW/h into 18
30 GW solar: floor 3.0 GW at 11 | peak 34 GW at 18 | steepest 8.5 GW/h into 18
```

### Reading the Result

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" width="100%" role="img" aria-label="Net load over 24 hours at 0, 20 and 30 GW of solar (svg_diagram)">  
<title>Net load at 0, 20 and 30 GW of solar (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="340" fill="`#ffffff`" />  
<g stroke="`#dddddd`" stroke-width="1">  
<line x1="60" y1="230" x2="612" y2="230" /><line x1="60" y1="160" x2="612" y2="160" /><line x1="60" y1="90" x2="612" y2="90" /><line x1="60" y1="20" x2="612" y2="20" />  
</g>  
<g stroke="`#333333`" stroke-width="1.5">  
<line x1="60" y1="300" x2="612" y2="300" /><line x1="60" y1="20" x2="60" y2="300" />  
</g>  
<line x1="60" y1="244" x2="612" y2="244" stroke="`#b00020`" stroke-width="1.5" stroke-dasharray="3 4" />  
<polyline fill="none" stroke="`#777777`" stroke-width="2.5" points="60,174 84,181 108,188 132,188 156,181 180,167 204,132 228,125 252,111 276,111 300,111 324,111 348,111 372,111 396,111 420,111 444,104 468,90 492,62 516,83 540,97 564,118 588,139 612,160" />  
<polyline fill="none" stroke="`#1f5fbf`" stroke-width="2.5" stroke-dasharray="8 4" points="60,174 84,181 108,188 132,188 156,181 180,167 204,139 228,153 252,167 276,195 300,209 324,223 348,223 372,223 396,209 420,188 444,153 468,111 492,62 516,83 540,97 564,118 588,139 612,160" />  
<polyline fill="none" stroke="`#d35400`" stroke-width="3" points="60,174 84,181 108,188 132,188 156,181 180,167 204,142 228,167 252,195 276,237 300,258 324,279 348,279 372,279 396,258 420,226 444,178 468,122 492,62 516,83 540,97 564,118 588,139 612,160" />  
<g font-family="sans-serif" font-size="12" fill="`#222222`">  
<text x="52" y="304" text-anchor="end">0</text><text x="52" y="234" text-anchor="end">10</text><text x="52" y="164" text-anchor="end">20</text><text x="52" y="94" text-anchor="end">30</text><text x="52" y="24" text-anchor="end">40</text>  
<text x="60" y="318" text-anchor="middle">00:00</text><text x="204" y="318" text-anchor="middle">06:00</text><text x="348" y="318" text-anchor="middle">12:00</text><text x="492" y="318" text-anchor="middle">18:00</text><text x="612" y="318" text-anchor="middle">23:00</text>  
<text x="14" y="160" transform="rotate(-90 14 160)" text-anchor="middle">Net load (GW)</text>  
<text x="66" y="238" fill="`#b00020`">plant minimum, 8 GW</text>  
<text x="348" y="295" text-anchor="middle" fill="`#a04000`">floor 3 GW</text>  
<text x="492" y="48" text-anchor="middle">all three: 34 GW at 18:00</text>  
<text x="70" y="36" fill="`#555555`">solid gray: 0 GW solar</text>  
<text x="70" y="54" fill="`#1f5fbf`">dashed blue: 20 GW solar</text>  
<text x="70" y="72" fill="`#a04000`">solid orange: 30 GW solar</text>  
</g>  
</svg>

**The floor moves from night to midday.** At 10 GW the lowest value is still at 02:00. By 20 GW it has moved to 11:00.

**The evening peak is pinned.** At 18:00, demand is 37 GW, wind is 3 GW and solar is zero, so net load is 34 GW at every solar capacity.

**The climb steepens.** With no solar, the steepest hour is the morning rise. With solar, it becomes 17:00 to 18:00. At 30 GW the four-hour climb from 14:00 runs from 6 GW to 34 GW, an average of 7 GW per hour. Without solar the same four hours average 1.75 GW per hour.

**The floor breaks the plant minimum.** At 30 GW, net load is below 8 GW from 10:00 through 14:00. Treating each value as lasting one hour, the gaps add up to:

$$
2 + 5 + 5 + 5 + 2 = 19 \text{ GWh}
$$

This is an area between two lines, the same "energy is area under power" rule applied to a gap. Something has to give in those hours: the plants, the solar output or the balance. Nothing in this program carries the surplus to 18:00, so each hour must balance on its own.

### Faded Example

Fill in the four blanks. Then predict the floor, the peak and the steepest climb. The six entries run from 14:00 to 19:00.

> [!question] Complete the program
>
> 
>
```python
demand      = [25, 26, 28, 32, 34, 33]
solar_shape = [0.7, 0.5, 0.3, 0.1, 0.0, 0.0]
wind        = [1, 1, 1, 2, 2, 3]
solar_cap = 20
floor = 999
peak = 0
steepest = 0
for i in range(6):
    net = ____________            # blank 1
    if ____________:              # blank 2
        floor = net
    if net > peak:
        peak = net
    if i > 0:
        change = ____________     # blank 3
        if change > steepest:
            steepest = change
    ____________                  # blank 4
print(floor, peak, steepest)
```

> [!check]- Answer & Why
>
> 1. `demand[i] - solar_cap * solar_shape[i] - wind[i]`: capacity is scaled by that hour's fraction before subtracting.
> 2. `net < floor`: replace the stored floor only when this hour is lower.
> 3. `net - previous`: a ramp compares neighboring hours of **net load**, not of demand.
> 4. `previous = net`: without this line, the next pass has no earlier value to compare with.
>
> Net load is 10, 15, 21, 28, 32, 30 GW. The floor is **10 GW**, the peak is **32 GW** and the steepest climb is **7 GW per hour** (16:00 to 17:00). The demand peak was 34 GW. The 2 GW difference at 18:00 is all wind, because solar contributes nothing then.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Demand peaks while the sun is up | "Solar never lowers the peak" would be false | Recompute: solar lowers that peak until the highest net load shifts to a dark hour |
| Clouds or wind lulls within an hour | Hourly values hide faster ramps | Use shorter time steps and divide by the step length |
| One shape reused for all new solar | Assumes new sites behave like old ones | Use separate shapes for sites with different weather or orientation |
| Solar capacity very large | Net load can turn negative | Start `peak` and `floor` from the first hour's value in general use, and flag negative hours |
| A single day studied | Misses cloudy days and other seasons | Run many days and keep the worst cases |
| Climb crosses midnight | This loop never compares 23:00 with the next 00:00 | Join consecutive days into one list |
| One fixed plant minimum | The minimum depends on which plants are kept on | State which plants are running |

A steep climb is a problem only relative to what the running plants can do. If they can raise output by 6 GW per hour, the 8.5 GW hour leaves them short even when their total capacity exceeds 34 GW.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: write and run the procedure  
> The eight entries run from 12:00 to 19:00.
>
> - Demand (GW): 20, 20, 21, 22, 24, 28, 31, 30
> - Solar shape: 0.8, 0.75, 0.65, 0.5, 0.3, 0.1, 0, 0
> - Wind: 2 GW every hour
> - Combined plant minimum: 7 GW
>
> Compare 8 GW and 16 GW of solar. Report the floor, the peak, the steepest climb and any energy below the plant minimum.

> [!check]- Answer & Why
>
|  | 8 GW solar | 16 GW solar |
| --- | --- | --- |
| Net load (GW) | 11.6, 12, 13.8, 16, 19.6, 25.2, 29, 28 | 5.2, 6, 8.6, 12, 17.2, 24.4, 29, 28 |
| Floor | 11.6 GW | 5.2 GW |
| Peak | 29 GW | 29 GW |
| Steepest climb | 5.6 GW/h, into 17:00 | 7.2 GW/h, into 17:00 |
| Below 7 GW | none | $1.8 + 1.0 = 2.8$ GWh |
>
> Doubling solar lowers the floor by 6.4 GW and lowers the peak by nothing, because the peak is at 18:00 when the shape is zero.

> [!question] Transfer: judge a proposal  
> An island utility writes: "Our new 400 MW solar farm produces 80% of nameplate at noon, so it removes 320 MW of load. We can therefore retire a 300 MW oil plant."
>
> Noon demand is 700 MW. The evening peak is 900 MW at 19:00, after dark. There is no wind. Dispatchable capacity is 1,100 MW. Plants that must stay on have a combined minimum of 450 MW, and the oil plant is not one of them. Evaluate the claim.

> [!check]- Answer & Why  
> **The retirement does not follow.**
>
> - **Noon:** net load is $700 - 320 = 380$ MW, which is 70 MW below the 450 MW minimum. Not all of the 320 MW can be absorbed while those plants stay on.
> - **19:00:** net load is still 900 MW, because solar output is zero.
> - **After retirement:** $1{,}100 - 300 = 800$ MW of dispatchable capacity remains, which is **100 MW short** before counting any reserve for losing the largest unit.
> - **Ramp:** net load must climb from 380 MW at noon to 900 MW at 19:00, a rise of 520 MW. You need hourly data to find the steepest hour.
>
> The error is carrying a noon number over to the evening. The solar farm may still save oil during the day, but that is a different claim from replacing capacity at the peak.

### Retention Anchors

**Decision triggers**

- A claim quotes solar's noon output: ask what it produces **at the hour of the net peak**.
- A plan adds solar: compute the floor, the peak and the steepest climb, not only the annual energy.

**Invariants**

- Net load is computed hour by hour: demand minus solar minus wind in that same hour.
- Zero solar fraction times any capacity is zero.
- A ramp is a difference in power divided by a time, such as GW per hour.
- Compare the floor with the plant minimum, the peak with available capacity, and the climb with how fast plants can respond.

**Error traps**

- "Solar lowers the evening peak as much as it lowers midday load." It does not when the peak falls after dark.
- Subtracting nameplate capacity instead of capacity times that hour's fraction.
- Treating a midday surplus as available in the evening when nothing in the system moves it there.
- Judging a solar plan by one average price per MWh, which says nothing about the floor or ramp other plants must cover.
