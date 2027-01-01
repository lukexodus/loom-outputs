## Compared with what? Percentages and fair comparisons

### Advance Organizer

**Goal.** When you hear "harvests are up 20%" or "this farm method cuts fertiliser by 25%", you will be able to say what the new figure is being compared with, and what else changed before anyone names a cause.

**Refresher.** From the last unit, a **rate** is an amount per something, such as kilograms (kg) of grain per field plot, and matching units cancel like matching numbers in a fraction.

**When to use this.** Use it whenever a claim says *more, less, up, down, saves, cuts* or *because of*.

All the farms and numbers in this unit are invented for practice unless the text says otherwise.

> [!question] Entry Prediction  
> A sack of rice costs $40. The price falls by 50%. Later it rises by 50%. What does it cost now? Write down a number and one sentence of reasoning before opening the answer.

> [!check]- Answer & Why  
> **$30, not $40.**
>
> The fall is half of $40, which is $20, leaving $20. The rise is half of the price *at that moment*, which is half of $20, or $10. The two "50%" are shares of different amounts, so they do not cancel.

### Conceptual Why + Worked Example

#### Baseline and percentage change

**Per cent** means "for every 100". So 25% is 25 out of every 100, or $0.25$.

The **baseline** is the amount you compare against. It is often the earlier value, or the usual method. **Percentage change** says how big a change is compared with that baseline:

$$
\text{percentage change} = \frac{\text{new} - \text{baseline}}{\text{baseline}} \times 100\%
$$

Why divide by the baseline? The same extra harvest can be a big deal on one farm and a small one on another.

| Farm | Baseline | New | Extra grain | Percentage change |
| --- | --- | --- | --- | --- |
| Small | 400 kg | 600 kg | 200 kg | +50% |
| Large | 4,000 kg | 4,200 kg | 200 kg | +5% |

The unit check from last time works here. You divide kg by kg, so the units cancel and the result is a pure comparison.

A percentage change can also be used as a **multiplier**. A 50% fall multiplies by $0.5$, and a 50% rise multiplies by $1.5$. One after the other gives $0.5 \times 1.5 = 0.75$, which is a 25% fall overall.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 240" width="100%" role="img" aria-label="(svg_diagram) Price starts at 40, falls 50 percent to 20, then rises 50 percent to 30, ending 10 below the start" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>(svg_diagram) A 50% fall then a 50% rise</title>  
<line x1="40" y1="200" x2="450" y2="200" stroke="currentColor" stroke-width="1" />  
<line x1="130" y1="40" x2="440" y2="40" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
<rect x="60" y="40" width="70" height="160" fill-opacity="0.35" />  
<rect x="205" y="120" width="70" height="80" fill-opacity="0.35" />  
<rect x="350" y="80" width="70" height="120" fill-opacity="0.35" />  
<text x="95" y="220" text-anchor="middle">Start: $40</text>  
<text x="240" y="220" text-anchor="middle">Then: $20</text>  
<text x="385" y="220" text-anchor="middle">End: $30</text>  
<text x="167" y="100" text-anchor="middle">50% of 40</text>  
<text x="167" y="117" text-anchor="middle">= 20 down</text>  
<text x="312" y="95" text-anchor="middle">50% of 20</text>  
<text x="312" y="112" text-anchor="middle">= 10 up</text>  
<text x="385" y="64" text-anchor="middle">still 10 short</text>  
</svg>

To get from $20 back to $40 you need a **100%** rise, because you must add the whole of the new baseline.

#### Worked example: did the new seed do it?

A farmer says: *"I switched to new seed and my harvest jumped 50%."* All plots are the same size.

|  | Last year | This year |
| --- | --- | --- |
| Plots planted | 10 | 12 |
| Total harvest | 2,000 kg | 3,000 kg |
| Fertiliser (plant food added to soil) per plot | 50 kg | 75 kg |
| Rain | poor | good |
| Seed | old | new |

**Step 1: Name the baseline and check the headline.** The baseline is last year.

$$
\frac{3000 - 2000}{2000} \times 100\% = +50\%
$$

*Why:* the arithmetic is right. That does not yet tell us the cause.

**Step 2: Switch from a total to a rate.** **Yield** means harvest per amount of land, here kg per plot. It goes from $2000 / 10 = 200$ to $3000 / 12 = 250$, which is **+25%**.

*Why:* planting more plots raises the total even if no plant does any better.

**Step 3: List the other things changing at the same time.** These are any other differences that could also move the result.

```mermaid
flowchart LR
    S["New seed"] --> Y["Harvest per plot up 25%"]
    F["Fertiliser per plot up 50%"] --> Y
    R["Better rain"] --> Y
    U["Something nobody recorded"] -.-> Y
    Y --> T["Total harvest up 50%"]
    L["Plots up 20%"] --> T
```

*Why:* the arrows show *possible* causes. The table cannot say how much each one contributed. Notice too that 20% more plots and 25% more per plot give 50%, not 45%, because $1.2 \times 1.25 = 1.5$.

**Step 4: Look for a fairer baseline.** Suppose the farmer had also kept some similar plots on *old* seed this year, with the same rain and fertiliser, and they gave 230 kg each.

$$
\frac{250 - 230}{230} \times 100\% \approx +8.7\%
$$

*Why:* both groups had this year's weather and fertiliser, so those no longer explain the gap between them. Old seed also improved, from 200 to 230 kg, so much of the rise happened without the new seed.

**Step 5: State the conclusion.** "Compared with old seed in the same season, new-seed plots gave about 8.7% more." One season and a few plots could still reflect luck or better soil, so repeating the test would make the claim stronger.

> **The trap to drop:** "The harvest rose after the new seed, so the seed caused the rise." Coming first does not make something the cause.

### Faded Example

A claim says: *"The low-input method uses 25% less fertiliser, so it is better for the environment."* **Inputs** are the things a farmer puts in, such as fertiliser, water and fuel.

A town needs the **same 6,000 kg of grain** under either method.

| Per plot | Method A (current, baseline) | Method B (low-input) |
| --- | --- | --- |
| Harvest | 300 kg | 200 kg |
| Fertiliser | 40 kg | 30 kg |

**Step 1 (done).** Fertiliser per plot changes by $(30 - 40)/40 = -25\%$. The claim is true *per plot*.

**Step 2 (done for A).** A needs $6000 / 300 = 20$ plots, and $20 \times 40 = 800$ kg of fertiliser.

> [!question] Your turn: Steps 3 to 5  
> 3. How many plots and how much fertiliser does B need?  
> 4. Using A as the baseline, what is the percentage change in land and in total fertiliser?  
> 5. Can you now say which method does less environmental harm?

> [!check]- Answer & Why  
> **Step 3:** B needs $6000 / 200 = 30$ plots, and $30 \times 30 = 900$ kg of fertiliser.
>
> **Step 4:** Land changes by $(30 - 20)/20 = +50\%$. Total fertiliser changes by $(900 - 800)/800 = +12.5\%$. Using less on each plot turned into using more overall, because the same food needed many more plots.
>
> **Step 5:** Not from these numbers alone. B uses more land and more fertiliser here, but you would also want to know what was on the extra land before (forest, grassland or unused farmland), how much fertiliser washes into rivers, how much water each method uses, and what happens to the soil over many years.
>
> **The lesson is "check", not "low-input is worse".** If B used only 20 kg per plot, its total would be 600 kg, which is 25% *less* than A, while still needing 50% more land. Lower inputs do not automatically mean a smaller or a larger total **footprint** (overall pressure on the environment).

### Boundary Conditions & Failure Modes

#### When the percentage misleads

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Baseline is zero (0 to 5 sacks) | You cannot divide by zero | Report the amounts |
| Baseline is tiny (2 to 6 sacks) | "+200%" sounds huge | Give amounts beside the percentage |
| Baseline is unusual | A bad year makes recovery look like success | Compare with typical years too |
| The figure is already a percentage | "Up 10%" becomes unclear | Say which kind of change you mean |

**Unusual baseline.** A farm usually harvests 2,000 kg, got 1,000 kg in a drought, and got 1,600 kg this year. That is **+60%** against the drought year and **−20%** against a usual year. Both are correct, and they answer different questions.

**Percentage points.** If the share of income a family spends on food rises from 40% to 50%, that is a rise of **10 percentage points** (the simple gap between two percentages). It is also a **25% increase** in the share, since $10/40 = 0.25$.

#### "Local food always means lower emissions"

**Emissions** here means greenhouse gases, which trap heat, released while food is produced and moved. Compare 1 kg of tomatoes, with emissions in kg of gas:

| Source | Growing | Transport | Total |
| --- | --- | --- | --- |
| Distant open field | 0.5 | 0.4 | 0.9 |
| Local heated greenhouse | 2.0 | 0.1 | 2.1 |

Local food cuts *transport* emissions by 75% in this example. Its *total* is about 133% higher, because heating changed along with distance. With the same growing method and the same kind of transport, a shorter trip would help. In real food systems, transport is often a small share of the total, though flying food is an important exception.

#### "A food shortage means farms did not grow enough"

It may, but check. People can also go without because food cannot reach them or they cannot afford it. In 2007–2008, international rice prices more than doubled within months although the world rice harvest had not collapsed. Limits that some countries placed on selling rice abroad were an important part of the story.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A report says: *"Our soil programme cut fertiliser use by 40%."*
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Plots planted | 8 | 6 |
| Harvest per plot | 250 kg | 200 kg |
| Fertiliser per plot | 50 kg | 40 kg |
>
> 1. Check the 40% figure.
> 2. What happened to total harvest, and to fertiliser per kg of grain?
> 3. What percentage rise from the Year 2 total harvest would restore the Year 1 total?
> 4. What would you ask before crediting the soil programme?

> [!check]- Answer & Why
>
> 1. Total fertiliser went from $8 \times 50 = 400$ kg to $6 \times 40 = 240$ kg, a change of $-160/400 = -40\%$. The figure is correct.
> 2. Total harvest went from $8 \times 250 = 2000$ kg to $6 \times 200 = 1200$ kg, also **−40%**. Fertiliser per kg of grain was $400/2000 = 0.2$ and then $240/1200 = 0.2$, a **0% change**. Less fertiliser came with equally less food.
> 3. $(2000 - 1200)/1200 \approx +66.7\%$. It is not +40%, because the baseline is now the smaller amount.
> 4. Why were fewer plots planted? How was the rain? Did seed, pests or labour change? Were there similar plots without the programme in the same season? Also, if the missing 800 kg is grown elsewhere, that uses land and fertiliser too.

> [!question] Transfer: a price spike  
> An official says: *"Grain prices have jumped. Our farmers failed."* Over the same few weeks:
>
> - The local harvest came in at 9,500 sacks, against a usual 10,000.
> - The price rose from $20 to $36 a sack.
> - A neighbouring country stopped selling grain abroad.
> - A bridge on the main supply road closed.
> - A typical family's weekly income fell from $100 to $90. It needs one sack a week.
>
> Calculate the harvest and price changes. How did the share of income needed for grain change? Is the official's explanation established?

> [!check]- Answer & Why  
> **Harvest:** $(9500 - 10000)/10000 = -5\%$, against a usual harvest.
>
> **Price:** $(36 - 20)/20 = +80\%$, against the earlier price.
>
> **Share of income:** it was $20/100 = 20\%$ and became $36/90 = 40\%$. That is **+20 percentage points**, or a **100% increase** in the share.
>
> **The explanation is not established.** The smaller harvest may well have contributed. Because people still need to eat, a small shortfall can raise prices by a larger percentage, so "5% is less than 80%" does not rule it out. But the export stop and bridge closure happened at the same time and could restrict supply, while lower income made any price harder to pay.
>
> **Useful comparisons:** What happened to prices in earlier years with a similar harvest dip? What is the price in a similar town that does not depend on the bridge? Did sellers have grain they could not move, or were holding back?

### Retention Anchors

**Four questions for any claim**

1. **Compared with what?** Name the baseline: which time, place or method.
2. **Of what?** A total, a rate per plot, or a rate per kg of food?
3. **What else changed?** List it before naming a cause.
4. **What would be a fairer comparison?** Look for cases that are alike except for the thing being tested.

| When you see | Think | Trap to avoid |
| --- | --- | --- |
| A fall, then "the same" rise | Multiply the changes, as the baseline moved | −50% and +50% do not cancel |
| "After X, harvests rose" | What else differed? | Order alone does not show cause |
| "Uses less per plot" | How many plots for the same food? | Assuming the total also falls |
| "Local, so lower emissions" | Compare growing *and* transport | Judging by distance alone |
| "Shortage, so farms failed" | Check harvest, movement and ability to pay | Assuming one cause |

**Model sentence:** "Compared with ___, this changed by ___%. At the same time, ___ also changed, so the evidence does / does not show that ___ caused it."
