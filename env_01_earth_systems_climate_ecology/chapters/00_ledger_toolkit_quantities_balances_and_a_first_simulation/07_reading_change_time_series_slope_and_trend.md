## Reading Change: Time Series, Slope, and Trend

### Advance Organizer

**Goal:** From a graph alone, say how fast a quantity changed over any stretch of time, and keep *how high* the line is separate from *how steeply* it climbs or falls.

**What you need:** From Rates and Units That Cancel, a **rate** is an amount per time, and units cancel, so (tonnes per year) × years = tonnes.

**When to use this:** Use it whenever a claim rests on something measured again and again over time, such as CO₂ in the air, the size of an animal herd, the area of a wetland or the carbon stored in a forest.

A **time-series graph** puts time along the bottom (the horizontal axis) and a measured quantity up the side (the vertical axis). Each dot is one reading, taken at one time. The lines joining the dots help your eye, but they are a guess about what happened between readings.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Time series of an elk herd rising from 8 thousand to a peak of 18 thousand at year 6, then falling to 9 thousand at year 12" font-family="sans-serif" font-size="13">  
<rect width="640" height="360" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" fill="`#222222`" font-size="15">Elk herd in an invented valley (svg_diagram)</text>  
<path d="M80 40H600M80 105H600M80 170H600M80 235H600" stroke="`#dddddd`" fill="none" />  
<path d="M80 40V300H600" stroke="`#222222`" fill="none" />  
<g fill="`#222222`" text-anchor="end">  
<text x="72" y="304">0</text><text x="72" y="239">5</text><text x="72" y="174">10</text><text x="72" y="109">15</text><text x="72" y="44">20</text>  
</g>  
<g fill="`#222222`" text-anchor="middle">  
<text x="80" y="320">0</text><text x="167" y="320">2</text><text x="253" y="320">4</text><text x="340" y="320">6</text><text x="427" y="320">8</text><text x="513" y="320">10</text><text x="600" y="320">12</text>  
<text x="340" y="346">Years since the study began</text>  
<text x="24" y="170" transform="rotate(-90 24 170)">Elk (thousands)</text>  
</g>  
<polyline points="80,196 167,157 253,92 340,66 427,79 513,157 600,183" fill="none" stroke="`#1f5fa8`" stroke-width="3" />  
<g fill="`#1f5fa8`">  
<circle cx="80" cy="196" r="5" /><circle cx="167" cy="157" r="5" /><circle cx="253" cy="92" r="5" /><circle cx="340" cy="66" r="5" /><circle cx="427" cy="79" r="5" /><circle cx="513" cy="157" r="5" /><circle cx="600" cy="183" r="5" />  
</g>  
<g fill="`#222222`" text-anchor="middle">  
<text x="96" y="214">8</text><text x="167" y="142">11</text><text x="244" y="80">16</text><text x="340" y="54">18</text><text x="440" y="70">17</text><text x="530" y="152">11</text><text x="592" y="170">9</text>  
</g>  
</svg>

> [!question] Entry Prediction  
> Wolves, long absent, returned to this valley in year 5. When was the elk herd **changing fastest**?
>
> - A. At year 6, where the line is highest
> - B. Between years 2 and 4
> - C. Between years 8 and 10

> [!check]- Answer & Why  
> **C.** The herd lost 6,000 elk in 2 years, or 3,000 elk per year.
>
> - **B** is the fastest *rise*, 2,500 elk per year, but it is slower than the fall in C.
> - **A** confuses the biggest herd with the biggest change. Near year 6 the line is high but fairly flat: it gains 2,000 in the two years before and loses only 1,000 in the two years after.
>
> The graph shows that the fast fall came after the wolves returned. It does not by itself show that wolves caused it. Hunting or a hard winter could produce a similar shape.

### Conceptual Why + Worked Example

#### Why dividing change by time works

The **slope** between two points on a time-series graph is the change in height divided by the time that passed:

$$
\text{slope} = \frac{\text{end value} - \text{start value}}{\text{end time} - \text{start time}}
$$

This is also called the **average rate of change**. Here it means one specific thing: *the single steady rate that would take you from the start value to the end value in the same time*.

When the vertical axis shows a **stock**, slope connects directly to your balance sheet. Change in stock = inflows − outflows, so:

$$
\text{slope} = \frac{\text{inflows} - \text{outflows}}{\text{time passed}}
$$

Here "inflows" and "outflows" mean the total amounts that entered and left during that time.

- **Height** tells you how much is there.
- **Slope** tells you how fast the balance is growing or shrinking.
- A **positive** slope means more came in than went out. A **negative** slope means more went out. A **zero** slope means the two matched over that stretch.

A bank balance works the same way. A large balance can be shrinking, and a small one can be growing quickly.

```mermaid
flowchart TD
    A["1. Read the axes: quantity, units, time unit"] --> B["2. Pick a start time and an end time"]
    B --> C["3. Read both heights"]
    C --> D["4. Change = end value minus start value, keep the sign"]
    D --> E["5. Divide by the time passed"]
    E --> F["6. State units and direction"]
    F --> G["7. For a long-run claim, test several long stretches"]
```

#### Worked example 1: CO₂ in the air

CO₂ is measured in **ppm** (parts per million): out of every million molecules of air, how many are CO₂. These are rounded yearly values from the long-running station at Mauna Loa, Hawaii.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="CO2 rising from 317 ppm in 1960 to 414 ppm in 2020, with a shallow slope triangle for 1960 to 1980 and a taller one for 2000 to 2020" font-family="sans-serif" font-size="13">  
<rect width="640" height="360" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" fill="`#222222`" font-size="15">CO₂ at Mauna Loa: same run, different rise (svg_diagram)</text>  
<path d="M80 40V300H600" stroke="`#222222`" fill="none" />  
<g fill="`#222222`" text-anchor="end">  
<text x="72" y="304">300</text><text x="72" y="217">340</text><text x="72" y="131">380</text><text x="72" y="44">420</text>  
</g>  
<g fill="`#222222`" text-anchor="middle">  
<text x="80" y="320">1960</text><text x="253" y="320">1980</text><text x="427" y="320">2000</text><text x="600" y="320">2020</text>  
<text x="340" y="346">Year</text>  
<text x="24" y="170" transform="rotate(-90 24 170)">CO₂ (ppm), axis starts at 300</text>  
</g>  
<path d="M80 263H253V216M427 148H600V53" fill="none" stroke="`#b35900`" stroke-width="2" stroke-dasharray="6 4" />  
<polyline points="80,263 253,216 427,148 600,53" fill="none" stroke="`#1f5fa8`" stroke-width="3" />  
<g fill="`#1f5fa8`">  
<circle cx="80" cy="263" r="5" /><circle cx="253" cy="216" r="5" /><circle cx="427" cy="148" r="5" /><circle cx="600" cy="53" r="5" />  
</g>  
<g fill="`#222222`" text-anchor="middle">  
<text x="92" y="250">317</text><text x="245" y="204">339</text><text x="418" y="136">370</text><text x="586" y="45">414</text>  
</g>  
<g fill="`#b35900`">  
<text x="135" y="281">run 20 yr</text><text x="260" y="244">rise 22 ppm</text><text x="482" y="166">run 20 yr</text><text x="592" y="118" text-anchor="end">rise 44 ppm</text>  
</g>  
</svg>

**Question:** Compare how fast CO₂ rose in 1960–1980 with how fast it rose in 2000–2020.

| Step | 1960–1980 | 2000–2020 | Why this step |
| --- | --- | --- | --- |
| Read the heights | 317 → 339 ppm | 370 → 414 ppm | Change needs both ends |
| Change | +22 ppm | +44 ppm | The sign gives the direction |
| Time passed | 20 yr | 20 yr | A rate is "per time" |
| Slope | +1.1 ppm/yr | +2.2 ppm/yr | Allows a fair comparison |

**Check with amount = rate × time:** 1.1 ppm/yr × 20 yr = 22 ppm. ✓

**Read the result:** The later level is higher, and the later rise is also **twice as fast**. These are two separate facts. From 1980 to 2020 the height grew by about 22% (339 to 414), while the slope of the last 20 years was double that of the first 20.

**Balance-sheet meaning:** CO₂ in the air is a stock. A positive slope says that more CO₂ entered the air than left it. A steeper slope says that the gap between entering and leaving grew.

#### Worked example 2: Finding a trend

A **trend** is the overall direction a quantity moves over a long stretch of time, looking past short-lived ups and downs.

This matters for two words that are often mixed up. **Weather** is the conditions over hours or days. **Climate** is the long-run pattern of weather, usually judged over about 30 years. One cold day, or even one cool year, is not a change of climate.

A town (invented data) records one temperature figure per year, shown here every fifth year:

| Year | 1990 | 1995 | 2000 | 2005 | 2010 | 2015 | 2020 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| °C | 14.0 | 14.4 | 14.1 | 14.6 | 14.5 | 15.0 | 14.7 |

**Claim to test:** "It got cooler after 2015, so the long warming is over."

| Stretch | Slope | What it tells you |
| --- | --- | --- |
| 2015–2020 | (14.7 − 15.0) ÷ 5 = **−0.06 °C/yr** | A short fall |
| 1990–2020 | (14.7 − 14.0) ÷ 30 = **+0.023 °C/yr** | A long rise |
| 1990–2015 | (15.0 − 14.0) ÷ 25 = **+0.040 °C/yr** | A long rise |
| 1995–2020 | (14.7 − 14.4) ÷ 25 = **+0.012 °C/yr** | A long rise |

**Reasoning:** Short stretches flip between rising and falling (look at 1995–2000 too). The long stretches tested all rise, even when the start or end is moved. So the upward trend is supported, and one five-year dip does not cancel it.

**Limit:** The *size* of the slope changes a lot with the chosen endpoints (0.012 to 0.040). This quick test supports the direction much better than any one exact rate.

### Faded Example

A study for a proposed road says: "With 600 hectares remaining, the wetland is still large, so there is no sign its loss is getting worse."

| Year | 2000 | 2010 | 2020 | 2025 |
| --- | --- | --- | --- | --- |
| Wetland area (ha) | 900 | 860 | 740 | 600 |

> [!question] Fill the gaps
>
> 1. **2000–2010 (done for you):** change = 860 − 900 = −40 ha; time = 10 yr; slope = **−4 ha/yr**.
> 2. **2010–2020:** change = −120 ha; time = ____; slope = ____.
> 3. **2020–2025:** change = ____; time = ____; slope = ____.
> 4. Does the study's statement hold? Why?

> [!check]- Answer & Why  
> 2. Time = 10 yr, so the slope is **−12 ha/yr**.  
> 3. Change = 600 − 740 = −140 ha, time = 5 yr, so the slope is **−28 ha/yr**.  
> 4. **No.** The loss rate went from 4 to 12 to 28 hectares per year, so the latest rate is 7 times the first.
>
> **Why the trap works:** The study judged the *height* (600 ha left) and made a claim about the *slope*. Also, −120 ha and −140 ha look similar, but the second loss happened in half the time. Always divide before comparing.

### Boundary Conditions & Failure Modes

| Where it breaks | What goes wrong | What to do |
| --- | --- | --- |
| **Only the endpoints are used** | The elk herd went from 8,000 to 9,000 over 12 years, about +83 per year, yet it rose to 18,000 and fell back in between | Check shorter stretches inside the long one |
| **Gaps between readings** | A sudden crash and recovery could hide between two dots | Ask how often readings were taken |
| **Stretched or squashed axes** | The same data can look steep or flat | Calculate the slope from the numbers |
| **Repeating yearly cycle** | Monthly CO₂ zigzags as plants take it up and release it with the seasons | Compare the same month across years, such as May with May |
| **Vertical axis shows a rate** | A flat line of CO₂ *released per year* can look like "no change in the air" | Read the axis label first (see below) |

**Stock graph or rate graph?** Suppose a graph shows a region releasing 50 million tonnes of CO₂ every year, as a flat line. The slope is zero, which means the *release rate* is not changing. CO₂ is still being added every year. On a rate graph, height is the flow, and slope is how quickly that flow is changing.

**A trend is not a promise.** It describes the stretch you measured. It can bend or jump later.

Ecosystems also need not retrace their path when a pressure is removed. In some shallow lakes, added fertilizer turns clear water murky. Cutting the fertilizer back to its earlier amount may leave the lake murky, and much deeper cuts may be needed before it clears. Running the old line backwards would give the wrong forecast.

### Exit Check (Unassisted Problem & Transfer)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Reservoir water rising from 40 to a peak of 95 million cubic metres at month 6, then falling to 55 at month 10" font-family="sans-serif" font-size="13">  
<rect width="640" height="360" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" fill="`#222222`" font-size="15">Water stored in a reservoir (svg_diagram)</text>  
<path d="M80 40H600M80 105H600M80 170H600M80 235H600" stroke="`#dddddd`" fill="none" />  
<path d="M80 40V300H600" stroke="`#222222`" fill="none" />  
<g fill="`#222222`" text-anchor="end">  
<text x="72" y="304">0</text><text x="72" y="239">25</text><text x="72" y="174">50</text><text x="72" y="109">75</text><text x="72" y="44">100</text>  
</g>  
<g fill="`#222222`" text-anchor="middle">  
<text x="80" y="320">0</text><text x="184" y="320">2</text><text x="288" y="320">4</text><text x="392" y="320">6</text><text x="496" y="320">8</text><text x="600" y="320">10</text>  
<text x="340" y="346">Month</text>  
<text x="24" y="170" transform="rotate(-90 24 170)">Water (million m³)</text>  
</g>  
<polyline points="80,196 184,118 288,66 392,53 496,131 600,157" fill="none" stroke="`#1f5fa8`" stroke-width="3" />  
<g fill="`#1f5fa8`">  
<circle cx="80" cy="196" r="5" /><circle cx="184" cy="118" r="5" /><circle cx="288" cy="66" r="5" /><circle cx="392" cy="53" r="5" /><circle cx="496" cy="131" r="5" /><circle cx="600" cy="157" r="5" />  
</g>  
<g fill="`#222222`" text-anchor="middle">  
<text x="96" y="214">40</text><text x="174" y="106">70</text><text x="282" y="54">90</text><text x="392" y="42">95</text><text x="512" y="126">65</text><text x="592" y="144">55</text>  
</g>  
</svg>

> [!question] Problem 1 (unassisted)
>
> 1. Find the slope from month 6 to month 8, with units.
> 2. During which two-month stretch or stretches did the water change fastest?
> 3. Was it changing fastest at month 6, when the reservoir was fullest?
> 4. What happened to the balance of inflow and outflow around month 6?

> [!check]- Answer & Why
>
> 1. (65 − 95) million m³ ÷ 2 months = **−15 million m³ per month**. The minus sign means the stock is shrinking.
> 2. **Months 0–2 (+15) and months 6–8 (−15) tie.** "How fast" is the size of the slope. The sign only says which way.
> 3. **No.** The line is highest there, but the stretches that meet at the peak have slopes of +2.5 and −15. The +2.5 just before it is the gentlest of all. The readings do not give the rate at the exact instant of month 6.
> 4. Before the peak, inflow exceeded outflow. After it, outflow exceeded inflow. Where a smooth rise turns into a fall, the two are equal for a moment. With readings only every two months, the true peak could be slightly before or after month 6.

> [!question] Problem 2 (transfer: a carbon-offset claim)  
> A company pays for a forest as a **carbon offset**, meaning a payment meant to make up for its own CO₂ releases. It says: "This forest holds a huge amount of carbon, so it removes 5,000 tonnes of carbon from the air every year."
>
| Year of project | 0 | 2 | 4 | 6 | 8 |
| --- | --- | --- | --- | --- | --- |
| Carbon stored (tonnes) | 198,000 | 200,000 | 201,000 | 201,000 | 186,000 |
>
> A fire occurred between years 6 and 8. Is the claim supported? What would the records still fail to show, even if the stored carbon had risen by 5,000 tonnes every year?

> [!check]- Answer & Why  
> **Not supported.** The slopes, in tonnes of carbon per year, are:
>
| Stretch | 0–2 | 2–4 | 4–6 | 6–8 |
| --- | --- | --- | --- | --- |
| Slope | +1,000 | +500 | 0 | −7,500 |
>
> No stretch reaches +5,000. From year 0 to year 8 the net change is −12,000 tonnes, or **−1,500 tonnes per year**: the forest holds less than when the project began.
>
> **Why:** A large stock shows that much carbon is *held*. Net removal needs a *rising* stock. By conservation of mass, the lost carbon went somewhere, and after a fire much of it goes into the air.
>
> **What a rising line would still not show:** whether the payment made any difference. The forest might have grown the same way without it. That needs a fair comparison with what would otherwise have happened. An offset purchase does not guarantee net removal.

### Retention Anchors

**Decision triggers**

- "It's at a record high, so it's rising faster than ever" → separate height from slope, then calculate the slope.
- "It dropped recently, so the trend is over" → test several long stretches.
- "The forest stores a lot, so it removes a lot" → ask whether the stock is rising.

**Invariants**

- Slope = change ÷ time passed, always with units and a sign.
- On a stock graph, slope is inflows minus outflows, per unit of time.
- At a smooth peak or smooth low point, the slope is zero for that moment.

**Common error traps**

- Reading the highest point as the fastest change.
- Comparing raw changes across stretches of different length.
- Treating a flat rate graph as a flat stock.
- Treating one cool year as a change in climate.
- Extending a past line into the future, or backwards to "recovery", without a reason.
