## Reading a Graph Without Fooling Yourself

### Advance Organizer

**Where you are:** Chapter 0 builds the tools for reading an economy. This unit moves from single headline numbers to **pictures of numbers over time**.

**Refresher (ch00.it01):** A percent change is $(\text{new} - \text{old}) \div \text{old}$, while a percentage-point change is one percentage minus another.

**Problem solved:** A headline says "inflation is falling." Many readers hear "prices are falling." A chart can show why that is wrong, but only if you read what its axes measure.

| Tool | Question it answers |
| --- | --- |
| Axes and slope | What is measured, and how fast is it moving? |
| Level versus rate of change | Is the *thing* falling, or only its *speed*? |
| Other-things-equal reasoning | What must stay fixed before I say "A caused B"? |

A **time series** is one quantity recorded at successive dates, usually drawn with time running left to right.

> [!question] Entry Prediction  
> **Inflation** is the percent change in a price index over a period. In the United States, it was about 8.0% in 2022 and 4.1% in 2023, so a chart of inflation slopes **downward** between those years.
>
> What happened to the general level of prices in 2023?  
> (a) It fell. (b) It stayed the same. (c) It kept rising.
>
> Commit to one answer and give a reason.

> [!check]- Answer & Why  
> **(c) It kept rising.** An inflation rate of 4.1% means prices were about 4.1% higher than the year before. The falling line says the *rise got smaller*. Prices would have fallen only if inflation had been below 0%.

### Concrete-to-Abstract Model

#### Grounded case: a currency peg breaks

A **central bank** is the public institution that manages a country's money. An **exchange rate** is the price of one country's money in another's. A **peg** is a central bank's promise to hold that rate at, or very near, a chosen value.

Thailand held its currency, the baht, at about 25 per US dollar. On 2 July 1997 it gave up the peg.

| Month | Baht per US dollar (rounded, approximate) |
| --- | --- |
| June 1997 | 25 |
| September 1997 | 36 |
| December 1997 | 45 |
| January 1998 | 54 |
| March 1998 | 41 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" role="img" style="max-width:100%;height:auto;font-family:sans-serif" fill="currentColor">  
<title>Thai baht per US dollar, June 1997 to March 1998 (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="15">Baht needed to buy 1 US dollar (svg_diagram)</text>  
<g stroke="currentColor" opacity="0.2"><line x1="70" y1="200" x2="600" y2="200" /><line x1="70" y1="120" x2="600" y2="120" /><line x1="70" y1="40" x2="600" y2="40" /></g>  
<line x1="70" y1="40" x2="70" y2="280" stroke="currentColor" />  
<line x1="70" y1="280" x2="600" y2="280" stroke="currentColor" />  
<g font-size="12" text-anchor="end"><text x="62" y="284">0</text><text x="62" y="204">20</text><text x="62" y="124">40</text><text x="62" y="44">60</text></g>  
<g font-size="12" text-anchor="middle"><text x="70" y="298">Jun 97</text><text x="247" y="298">Sep 97</text><text x="423" y="298">Dec 97</text><text x="482" y="298">Jan 98</text><text x="600" y="298">Mar 98</text></g>  
<polyline points="70,180 247,136 423,100 482,64 600,116" fill="none" stroke="currentColor" stroke-width="3" />  
<g><circle cx="70" cy="180" r="4" /><circle cx="247" cy="136" r="4" /><circle cx="423" cy="100" r="4" /><circle cx="482" cy="64" r="4" /><circle cx="600" cy="116" r="4" /></g>  
<g font-size="13" text-anchor="middle"><text x="86" y="170">25</text><text x="247" y="124">36</text><text x="418" y="88">45</text><text x="482" y="52">54</text><text x="600" y="104">41</text></g>  
<text x="335" y="328" text-anchor="middle" font-size="12">Horizontal spacing matches months elapsed. Higher = weaker baht.</text>  
</svg>

**Read the axes before the line.**

- The **horizontal axis** is time. Equal distances should mean equal lengths of time.
- The **vertical axis** is the measured quantity, with its **unit**: here, baht per dollar.
- Direction depends on the unit. This line going **up** means the baht is getting **weaker**, because each dollar costs more baht.
- Check where the vertical axis **starts**. An axis that begins well above zero can make a small change look dramatic.

**Slope** is how steep the line is:

$$
\text{slope} = \frac{\text{change in vertical value}}{\text{change in time}}
$$

| Segment | Calculation | Slope (baht per dollar, per month) | Meaning |
| --- | --- | --- | --- |
| Jun to Sep | $(36-25) \div 3$ | about $+3.7$ | weakening |
| Sep to Dec | $(45-36) \div 3$ | $+3.0$ | weakening, more slowly |
| Dec to Jan | $(54-45) \div 1$ | $+9.0$ | weakening fastest |
| Jan to Mar | $(41-54) \div 2$ | $-6.5$ | partly recovering |

The line falls after January, yet 41 is still far above 25. A falling line does not mean "back to where we started."

#### Same episode, two pictures: level and rate

A **level** is how high something is at a date. A **rate of change** is how fast the level is moving, here in percent per year.

The chart below uses the US Consumer Price Index for all urban consumers (annual averages from the Bureau of Labor Statistics), rebased so that 2020 = 100.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 460" role="img" style="max-width:100%;height:auto;font-family:sans-serif" fill="currentColor">  
<title>US price level and inflation rate, 2020 to 2024 (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="14">LEVEL: price index, 2020 = 100 (axis starts at 90) (svg_diagram)</text>  
<line x1="60" y1="40" x2="60" y2="200" stroke="currentColor" />  
<line x1="60" y1="200" x2="610" y2="200" stroke="currentColor" />  
<g font-size="12" text-anchor="end"><text x="52" y="204">90</text><text x="52" y="164">100</text><text x="52" y="124">110</text><text x="52" y="84">120</text><text x="52" y="44">130</text></g>  
<polyline points="90,160 215,141 340,108 465,89 590,75" fill="none" stroke="currentColor" stroke-width="3" />  
<g font-size="12" text-anchor="middle"><text x="96" y="150">100.00</text><text x="215" y="129">104.70</text><text x="340" y="96">113.08</text><text x="465" y="77">117.73</text><text x="590" y="63">121.20</text><text x="90" y="216">2020</text><text x="215" y="216">2021</text><text x="340" y="216">2022</text><text x="465" y="216">2023</text><text x="590" y="216">2024</text></g>  
<text x="320" y="248" text-anchor="middle" font-size="14">RATE: inflation, % change from previous year</text>  
<line x1="60" y1="270" x2="60" y2="430" stroke="currentColor" />  
<line x1="60" y1="430" x2="610" y2="430" stroke="currentColor" />  
<g font-size="12" text-anchor="end"><text x="52" y="434">0%</text><text x="52" y="354">5%</text><text x="52" y="274">10%</text></g>  
<polyline points="215,355 340,302 465,364 590,384" fill="none" stroke="currentColor" stroke-width="3" />  
<g font-size="12" text-anchor="middle"><text x="215" y="343">4.7%</text><text x="340" y="290">8.0%</text><text x="465" y="352">4.1%</text><text x="590" y="372">2.9%</text><text x="90" y="448">2020</text><text x="215" y="448">2021</text><text x="340" y="448">2022</text><text x="465" y="448">2023</text><text x="590" y="448">2024</text></g>  
<g stroke="currentColor" stroke-dasharray="4 4" opacity="0.4"><line x1="340" y1="112" x2="340" y2="200" /><line x1="465" y1="93" x2="465" y2="200" /><line x1="340" y1="306" x2="340" y2="430" /><line x1="465" y1="368" x2="465" y2="430" /></g>  
</svg>

Between the dashed lines, the **top line rises** while the **bottom line falls**. Both are correct.

**Invariant:**

| Inflation rate is... | The price level is... |
| --- | --- |
| Positive and getting larger | rising by a bigger percentage each period |
| Positive and getting smaller (**disinflation**) | still rising, by a smaller percentage |
| Zero | flat |
| Negative (**deflation**) | falling |

The **sign** of the rate (above or below zero) tells you the direction of the level. The **slope** of the rate line tells you only whether the change is speeding up or slowing down.

#### Holding other things equal

Two lines can move together for several reasons. **Other-things-equal reasoning** (in Latin, *ceteris paribus*) asks: *if only A had changed, and everything else relevant had stayed the same, what would B have done?*

```mermaid
flowchart TD
    O["Observed: A and B move together"]
    O --> E1["A causes B"]
    O --> E2["B causes A: arrow runs backwards"]
    O --> E3["A third factor C moves both"]
    O --> E4["No link: both just trend over time"]
    E1 --> T["Name what must be held fixed"]
    E2 --> T
    E3 --> T
    E4 --> T
    T --> Q{"Is there a comparison that differs mainly in A?"}
    Q -->|Yes| S["Stronger causal claim, with stated assumptions"]
    Q -->|No| W["Say 'moved together', not 'caused'"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: from level to rate to sketch

| Year | Price index | Change in index points | Inflation |
| --- | --- | --- | --- |
| 2020 | 100.00 | n/a | n/a |
| 2021 | 104.70 | $+4.70$ | 4.7% |
| 2022 | 113.08 | $+8.38$ | 8.0% |
| 2023 | 117.73 | $+4.65$ | 4.1% |
| 2024 | 121.20 | ? | ? |

**Step 1: Name the axes.** Time goes across and the index goes up. *Why:* without units, a slope has no meaning.

**Step 2: Find the slope of the level.** From 2022 to 2023 it is $117.73 - 113.08 = 4.65$ index points per year. *Why:* this is how far the line climbs in one year.

**Step 3: Turn the slope into a percent rate.**

$$
\frac{4.65}{113.08} \approx 4.1\%
$$

*Why:* inflation compares the climb with where the level **started** that year.

**Step 4: Say it in two parts.** "In 2023 the price level **rose**, and it rose **more slowly** than in 2022." *Why:* one part reports the level's direction, the other the rate's.

**To sketch any time series:** label both axes with units, choose even time spacing, mark the vertical starting value, plot the points, then join them.

> [!question] Faded Step  
> Complete the 2024 row. Then state what happened to the level and to the rate.

> [!check]- Answer & Why  
> Change in points: $121.20 - 117.73 = 3.47$. Inflation: $3.47 \div 117.73 \approx 2.9\%$.
>
> The **level rose** because the rate is above zero. The **rate fell** from 4.1% to 2.9%, so the rise was proportionally smaller. Dividing by 100 instead of 117.73 would give 3.47%, which measures the change against 2020 rather than against the year before.

#### Misconception repair 1: "The inflation line fell, so prices fell"

The 2023 row refutes this: inflation fell from 8.0% to 4.1%, while the index **rose** from 113.08 to 117.73. Lower inflation does not undo earlier price rises. To undo them, the rate would have to go **negative**.

A related trap: a level growing at a **constant** percent rate gets steeper over time, because of compound growth. A flat rate line therefore does not mean a flat level.

#### Worked Example 2: did the tariff do it?

A **tariff** is a tax on imported goods. These numbers are invented: a country puts a tariff on washing machines, and over the next year their price index goes from 100 to 112.

1. **Resist the first answer.** "The tariff raised prices 12%" assumes nothing else changed. *Why:* materials, shipping or the exchange rate may also have moved.
2. **Find a comparison.** Refrigerators use similar materials and import routes but got no new tariff. Their index went from 100 to 104.
3. **State the assumption.** Without the tariff, washer prices would have risen about as much as refrigerator prices.
4. **Estimate.** $12\% - 4\% = 8$ percentage points is the part attributed to the tariff, **if** the assumption holds.

The comparison must be untouched by the suspected cause. Clothes dryers would be a poor choice, because they are often bought in matching pairs with washers. Research on the 2018 US washer tariffs found that dryer prices rose too.

#### Faded Practice: separate two causes

Invented numbers: a litre of imported fuel costs 1.00 US dollar, and 1 dollar costs 20 pesos. A year later the fuel costs 1.10 dollars, and 1 dollar costs 24 pesos. Sellers pass on the full cost, with no taxes or subsidies (government payments that lower a price).

- **Before:** $1.00 \times 20 = 20$ pesos
- **After:** $1.10 \times 24 = 26.40$ pesos, a rise of 32%
- **Hold the exchange rate fixed at 20:** $1.10 \times 20 = 22$ pesos, a rise of 10%

> [!question] Faded Step  
> Hold the dollar price of fuel fixed instead. How large is the rise from the exchange rate alone? Why do the two separate effects not add to 32%?

> [!check]- Answer & Why  
> $1.00 \times 24 = 24$ pesos, a rise of **20%**.
>
> The separate effects add to 30%, not 32%, because the changes compound: $1.10 \times 1.20 = 1.32$. The extra 2 percentage points arise because the higher dollar price is also converted at the weaker exchange rate. Holding one thing fixed shows what each change does **by itself**.

#### Misconception repair 2: "The lines move together, so one causes the other"

A country's price index and a child's height may both rise every year for ten years. Neither causes the other: both simply increase with time. Matching lines are a **reason to investigate**, not a finished explanation. The baht chart, likewise, shows *when* and *how far* the rate moved, but does not by itself show *why*.

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> A friend says, "Inflation dropped from 8% to 4%, so my groceries should be cheaper than last year." Explain what is wrong, using the words **level** and **rate**. Also say what inflation can and cannot tell you about groceries alone.

> [!check]- Answer & Why  
> The 4% is a **rate**: the general price **level** is still about 4% higher than a year earlier. A drop from 8% to 4% means the level is climbing more slowly, not coming down.
>
> A general price index also averages many items. Groceries could rise faster or slower than the average, or even fall. To judge groceries you need a grocery price index.

> [!question] Transfer: an invented inflation shock  
> The country of Vetria imposes a broad import tariff at the start of 2031.
>
| Year | Price index |
| --- | --- |
| 2030 | 200.0 |
| 2031 | 240.0 |
| 2032 | 264.0 |
| 2033 | 277.2 |
>
> A minister says, "Inflation has fallen every year since 2031. So prices are coming down, and our tariff is what is bringing them down."
>
> 1. Calculate inflation for 2031 to 2033.
> 2. Describe a sketch of the level line and of the rate line.
> 3. Judge both claims, and say what you would need to hold fixed or compare.

> [!check]- Answer & Why  
> **1. Rates:** $40 \div 200 = 20\%$, then $24 \div 240 = 10\%$, then $13.2 \div 264 = 5\%$.
>
> **2. Sketch:** The level line **rises** throughout, with smaller climbs each year (40, 24, 13.2 points). The rate line **falls** from 20% to 10% to 5% and stays above zero.
>
> **3a. "Prices are coming down":** False. All three rates are positive, so the level rose every year.
>
> **3b. "The tariff is bringing them down":** Not supported. Inflation was lower in 2032 than in 2031, but timing alone does not show why. A one-time tariff might raise the level once and then stop adding to inflation, so the rate could fall **as the initial jump passes**. Changes in the exchange rate, import costs or central bank actions could also matter.
>
> You would want Vetria's inflation **before** 2031, and a comparison with a similar economy, or similar goods, not affected by the tariff but facing the same outside conditions.

### Retention Anchors

**Core primitives**

- **Axes:** what is measured, in what unit, over what time, starting where.
- **Slope:** change in the vertical value per unit of time.
- **Level:** how high. **Rate of change:** how fast it is moving.
- **Other things equal:** what would happen if only the suspected cause changed.

**Causal edges and reasoning links**

- Positive inflation → price level rises.
- Falling but positive inflation → price level rises by a smaller percentage.
- Moving together → investigate direction, third factors and shared trends before claiming cause.

**Boundary conditions**

- "Up" is good or bad only once you know the unit.
- A comparison helps only if the suspected cause leaves it untouched.
- An other-things-equal estimate is only as good as its stated assumptions.

**Next Steps:** In **ch00.it04, How a Price Forms**, you will use two lines on one graph to study how a price is set, with "other things equal" deciding what each line holds fixed.
