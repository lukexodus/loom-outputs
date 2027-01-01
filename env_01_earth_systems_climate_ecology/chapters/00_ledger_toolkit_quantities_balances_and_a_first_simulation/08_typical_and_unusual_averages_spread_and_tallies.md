## Typical and Unusual: Averages, Spread, and Tallies

### Advance Organizer

**Goal.** Turn a column of readings into three numbers: what is typical, how far apart the readings are, and how often they cross a line that matters.

**What you already have.** You can do arithmetic, read a time-series graph, and use *change in stock = inflows − outflows*. From ch00.it03: a gigatonne (Gt) is a billion tonnes, and percent means part ÷ whole × 100.

**New words.**

- A **reading** is one recorded value, such as today's rainfall.
- A **threshold** is a line you choose because crossing it matters.
- **Weather** is what happens on a particular day or short stretch.
- **Climate** is the summary of weather over many years. Thirty years is the usual standard period.

**When to use this procedure.** Use it when you have many readings of the same thing and someone makes a claim from them, especially a claim based on one number.

> [!question] Entry Prediction  
> A report says, "This week averaged 10 mm of rain per day." On how many of the seven days do you predict about 10 mm fell? What would you pack for tomorrow?

> [!check]- Answer & Why  
> It could be **none of them**. Here is one week that fits the report:
>
| Day | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Rain (mm) | 0 | 0 | 0 | 56 | 0 | 14 | 0 |
>
> The total is 70 mm, and $70 \div 7 = 10$ mm per day. Yet five days were dry, one was drenching, and not one had 10 mm. **The average is not the value to expect on any particular day.** It is the total, shared out equally.

### Conceptual Why + Worked Example

#### Three numbers, three different questions

| Number | How to get it | Question it answers | What it hides |
| --- | --- | --- | --- |
| **Average** | total ÷ count of readings | If the total were shared equally, how much would each get? | How uneven the readings are |
| **Spread (range)** | highest − lowest | How far apart are the extremes? | Everything in between |
| **Tally above a threshold** | count the readings past the line | How often did it cross? | By how much it crossed |

The average works because it preserves the total:

$$
\text{total} = \text{average} \times \text{count}
$$

This has the same shape as *amount = rate × time*. It is useful for adding things up over a long stretch, and weak for saying what one day will bring.

"Spread" in this unit means the range. A tally can also count readings *below* a line. "Above 30" excludes 30 itself, while "at or above 30" includes it, so say which you mean.

#### The procedure

```mermaid
flowchart TD
    A["Line up readings: same unit, same time step"] --> B{"Steady trend or sudden shift?"}
    B -->|Yes| C["Split into periods"]
    B -->|No| D["Keep as one column"]
    C --> E["Average = total ÷ count"]
    D --> E
    E --> F["Range = highest − lowest"]
    F --> G["Tally past a stated line"]
    G --> H["Report all three, with unit and count"]
```

#### Worked example: a forest carbon-offset ledger

A **carbon offset** is a payment to a project that says it removes CO₂ from the air (or keeps it out), which the buyer then counts against their own release. One forest project advertises: *"We remove an average of 500 tonnes of CO₂ per year."*

Each year, CO₂ taken into the forest is the inflow and CO₂ released is the outflow. These are invented practice numbers, in tonnes of CO₂.

| Year | Taken in | Released | Change in stored amount |
| --- | --- | --- | --- |
| 1 | 1200 | 400 | +800 |
| 2 | 1300 | 400 | +900 |
| 3 | 1150 | 450 | +700 |
| 4 | 1250 | 400 | +850 |
| 5 (fire) | 600 | 2600 | −2000 |
| 6 | 1150 | 400 | +750 |
| 7 | 1350 | 350 | +1000 |
| 8 | 1400 | 400 | +1000 |

The last column is the change in the forest's stock, written as the CO₂ it corresponds to. A positive value means net removal. A negative value means the forest added CO₂ to the air that year.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 320" role="img" aria-label="Bar chart of yearly net CO2 change: seven years sit above the average line of plus 500 tonnes and year five falls to minus 2000 tonnes" style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">  
<text x="10" y="16" fill="currentColor" font-weight="bold">Forest ledger (svg_diagram): net CO₂ removed each year, tonnes</text>  
<g fill="`#2f855a`"><rect x="80" y="56" width="40" height="64" /><rect x="145" y="48" width="40" height="72" /><rect x="210" y="64" width="40" height="56" /><rect x="275" y="52" width="40" height="68" /><rect x="405" y="60" width="40" height="60" /><rect x="470" y="40" width="40" height="80" /><rect x="535" y="40" width="40" height="80" /></g>  
<rect x="340" y="120" width="40" height="160" fill="`#c05621`" />  
<line x1="70" y1="120" x2="590" y2="120" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="80" x2="590" y2="80" stroke="`#b7791f`" stroke-width="2" stroke-dasharray="7 5" />  
<g fill="currentColor"><text x="596" y="84">average +500</text><text x="596" y="124">zero</text></g>  
<g fill="currentColor" text-anchor="middle"><text x="100" y="35">+800</text><text x="165" y="35">+900</text><text x="230" y="35">+700</text><text x="295" y="35">+850</text><text x="360" y="295">−2000</text><text x="425" y="35">+750</text><text x="490" y="35">+1000</text><text x="555" y="35">+1000</text><text x="100" y="314">Yr 1</text><text x="165" y="314">Yr 2</text><text x="230" y="314">Yr 3</text><text x="295" y="314">Yr 4</text><text x="360" y="314">Yr 5</text><text x="425" y="314">Yr 6</text><text x="490" y="314">Yr 7</text><text x="555" y="314">Yr 8</text></g>  
</svg>

#### Working it through

**Step 1: Check the column and look for a pattern.** All eight values are yearly and in tonnes of CO₂. There is no steady rise or fall, but year 5 stands far apart. *Why:* mixed units or time steps make a total meaningless, and an odd year needs to be noticed before it gets blended in.

**Step 2: Average.** Keep the minus sign, because a loss must subtract from the total.

$$
\frac{800+900+700+850-2000+750+1000+1000}{8} = \frac{4000}{8} = +500 \text{ t CO₂ per year}
$$

**Step 3: Range.** Subtracting a negative number adds its size.

$$
1000 - (-2000) = 3000 \text{ t CO₂ per year}
$$

*Why:* a range six times the size of the average warns you that single years can look nothing like "500".

**Step 4: Tally.** The line that matters is zero, where removal turns into release. Years below zero: **1 of 8**, or 12.5%.

**Step 5: Check and report.** The average must lie between the lowest and highest readings, and +500 does. The report reads: *average +500, range 3000, one year in eight a net release.*

#### What the claim does and does not show

- The eight-year total really is $500 \times 8 = 4000$ t of net removal. That is 0.000004 Gt.
- No single year was 500. Seven years were between 700 and 1000, and one was −2000.
- **An offset does not guarantee net removal.** In year 5 this forest released more than it took in, and a later fire could release carbon stored in earlier years.
- These three numbers cannot tell you whether the forest would have absorbed the same CO₂ without the payment. That needs different evidence.

### Faded Example

Now apply the same steps to weather and climate. These are invented afternoon temperatures (°C) for ten days from the same season, in an earlier period and a later one. The chosen line is **above 34 °C**.

| Period | Ten readings | Average | Range | Days above 34 °C |
| --- | --- | --- | --- | --- |
| Earlier | 30, 31, 33, 29, 32, 35, 31, 30, 32, 27 | 31.0 | 35 − 27 = 8 | 1 of 10 (10%) |
| Later | 32, 34, 35, 31, 33, 37, 35, 29, 36, 28 | ? | ? | ? |

> [!question] Fill the missing steps
>
> 1. Later average: total = ____, so average = ____ °C.
> 2. Later range: ____ − ____ = ____ °C.
> 3. Later tally: ____ of 10, or ____%.
> 4. The percent change in the number of hot days is ____.
> 5. Someone says, "One later day was only 28 °C, so this place has not become hotter." What is wrong with that?

> [!check]- Answer & Why
>
> 1. The total is 330, so the average is **33.0 °C**, which is 2 °C higher than before.
> 2. $37 - 28 =$ **9 °C**.
> 3. The days are 35, 37, 35 and 36: **4 of 10, or 40%**. The 34 does not count, because the line is *above* 34.
> 4. $(4 - 1) \div 1 \times 100 =$ **+300%**. In shares of days, it went from 10% to 40%, a rise of 30 percentage points.
> 5. It treats one day's **weather** as the **climate**. The later period is hotter *in its summary*: higher average and more days past the line. It still contains cool days, including one below the earlier average.
>
> Ten readings per period are enough to practise the method, but far too few to establish a real change in climate.

Notice that the average rose by only 2 °C while the hot-day count went from 1 to 4. A modest shift in what is typical can come with a large change in how often a line is crossed, so check both.

### Boundary Conditions & Failure Modes

#### A trend makes one average stale

Hot days per year over five years are 10, 12, 14, 16, 18. The average is 14, but the latest year had 18, and the readings climb by 2 days per year. Here 14 describes the middle of the record, not the present. Report the trend, or summarize shorter periods.

#### A sudden shift may not reverse

In an invented lake, the big predator fish are removed. Small fish multiply and eat the tiny animals that had been eating algae, so the water turns cloudy. Later the big fish are returned. The readings show how many metres down you can see.

| Period (5 yearly readings) | Readings (m) | Average | Years above 3 m |
| --- | --- | --- | --- |
| Before removal | 4, 5, 4, 3, 4 | 4.0 | 4 of 5 |
| Fish removed | 1, 2, 1, 1, 1 | 1.2 | 0 of 5 |
| Fish returned | 2, 1, 2, 3, 2 | 2.0 | 0 of 5 |

Averaging all 15 years gives 2.4 m, which blurs three different situations. Putting the fish back did **not** bring the old readings back within this record. **Do not assume an ecosystem retraces its path when the cause is undone.** Some recover fully, some partly or slowly, and five years cannot tell you which this lake will do.

#### Unequal areas need totals

One plot of 1 hectare stores 300 t of carbon per hectare. Another of 99 hectares stores 100 t per hectare. Averaging 300 and 100 gives 200, but the real figure is:

$$
\frac{300 \times 1 + 100 \times 99}{100 \text{ ha}} = \frac{10{,}200 \text{ t}}{100 \text{ ha}} = 102 \text{ t per hectare}
$$

An impact study that averages plots without regard to their size can badly overstate or understate the total.

#### Other traps

- **One odd reading** can stretch the range enormously. Check whether it is a typing error or a real event, and do not delete it just because it is inconvenient.
- **Different record lengths** make raw tallies unfair. Compare percentages, and remember that longer records have more chances to catch extremes.
- **A missing reading is not zero.** Leave it out of both total and count, and say so. If the gaps fall in the hottest or wettest times, the summary is biased.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: a wetland offset  
> Yearly net CO₂ removal over six years, in tonnes: +60, +80, −150, +70, +100, +20. The seller says, "It removes 30 tonnes a year, so buying this guarantees 30 tonnes are removed this year." Find the average, the range and the number of net-release years. Then judge the claim.

> [!check]- Answer & Why
>
> - **Average:** $180 \div 6 = +30$ t per year.
> - **Range:** $100 - (-150) = 250$ t per year.
> - **Net-release years:** 1 of 6, about 17%.
>
> **The guarantee is false.** The 30 is an equal share of a past total, not a promise about any one year. No year in the record was exactly 30, and one was a large release. The six-year total of +180 t shows net removal *so far*. One more year like the third would cut it to 30 t.

> [!question] Transfer: a river impact assessment  
> An assessment for a planned factory discharge studies a river's present condition. Its stated safety line for fish is 5 mg of dissolved oxygen per litre of water. Ten early-morning readings (mg/L) are: 9, 8, 9, 4, 8, 9, 3, 8, 4, 8. It concludes: "The average is well above 5, so fish have enough oxygen." Do you accept this?

> [!check]- Answer & Why  
> **No.**
>
> - **Average:** $70 \div 10 = 7$ mg/L.
> - **Range:** $9 - 3 = 6$ mg/L.
> - **Mornings below 5:** 3 of 10, or 30%.
>
> The average is correct, but it does not answer the safety question. Fish need oxygen at the time they are breathing, and a 9 on one day does not top up a 3 on another. The river was already below the stated line on 30% of sampled mornings, *before* any new discharge. A sound assessment would report this, give the places and dates sampled, and ask how long each low spell lasted.

### Retention Anchors

**Decision triggers**

- You see "on average": ask for the range and a tally.
- Harm happens past a limit: count the crossings.
- You see a trend or sudden shift: summarize the periods separately.
- One day or year is offered as proof about climate: ask for the long record.

**Invariants**

- Lowest ≤ average ≤ highest.
- Total = average × count.
- A tally runs from 0 to the number of readings.

**Error traps**

- Expecting the average on a particular day.
- Dropping minus signs for losses.
- Blurring "above" with "at or above".
- Treating a past average as a promise.

**Coming next:** you will step a stock through time, which produces a column of readings you can summarize with these same three numbers.
