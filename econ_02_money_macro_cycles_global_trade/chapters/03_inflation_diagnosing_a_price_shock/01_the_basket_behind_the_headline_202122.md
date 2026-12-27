## The Basket Behind the Headline (2021–22)

### Advance Organizer

In June 2022, US consumer prices were 9.1 percent higher than a year earlier, the biggest such rise since late 1981. That single number summarizes a huge number of prices that moved very differently. [mn](https://mn.gov/deed/newscenter/publications/review/july-2022/consumer-price-index.jsp)

**Goal.** You will build a small price index, turn it into an inflation rate, and explain why two official measures of inflation can disagree.

**Refresher (What Money Buys).** A price index rescales a cost so that the base period equals 100, which makes later costs easy to compare with it.

**Use this procedure when** someone reports "inflation was X%" and you need to know what rose, by how much, and how much each part matters.

> [!question] Entry Prediction  
> A household buys the same four things every month. (All figures in this basket are invented for practice.)
>
| Item | Cost last year | Cost this year | Price change |
| --- | --- | --- | --- |
| Bread | $100 | $110 | +10% |
| Gasoline | $100 | $130 | +30% |
| Rent | $600 | $630 | +5% |
| Phone plans | $200 | $196 | −2% |
>
> How much more expensive did this household's month become? Commit to a number before opening the answer.

> [!check]- Answer & Why  
> **6.6%.** The month cost $1,000 and now costs $1,066.
>
> A tempting shortcut is to average the four price changes: $(10+30+5-2)/4 = 10.75\%$. That treats gasoline as being as important as rent, although the household spends six times as much on rent.

### Conceptual Why + Worked Example

#### Three terms

- The **consumer price index (CPI)** tracks the cost of a representative set of goods and services that households buy. That set is called the **basket**.
- The **inflation rate** is the percent change in a price index over a stated period, often 12 months.
- A group's **weight** is its share of the basket's total cost in the starting period.

The key move is to **hold quantities fixed**: the same loaves, gallons and months of rent in both years. Then any change in the total cost comes from prices, not from buying more or less.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![A shopping basket with a large apartment model for rent, medium phones, and small bread and gasoline can, each tagged with last year's and this year's cost. A dashed line around rent and phones marks the core basket, with bread and gasoline set aside.](Attachments/ch03_it01_v1.jpg)
*Bigger objects take a bigger share of the budget. All items give headline inflation; the items inside the dashed line give core inflation.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

In the picture, **Rent $600 → $630** takes up most of the basket, so even a modest rise there matters a lot. (Rent cannot literally sit in a shopping basket. "Basket" means everything the household pays for, services included.)

#### Worked example: from basket to index to inflation

**Step 1. Add up each year's cost.** *Why: the household pays the total, not an average price tag.*

$$
\text{Last year} = 100+100+600+200 = \$1{,}000
$$

$$
\text{This year} = 110+130+630+196 = \$1{,}066
$$

**Step 2. Build the index, with last year as the base.** *Why: this turns dollars into a scale on which the starting point is 100.*

$$
\text{CPI this year} = \frac{1{,}066}{1{,}000}\times 100 = 106.6
$$

**Step 3. Take the percent change.** *Why: inflation is the change in the index relative to where it started.*

$$
\text{Inflation} = \frac{106.6-100}{100} = 6.6\%
$$

#### The same answer, taken apart

**Step 4. Multiply each weight by that item's price change.** The result is the item's **contribution**, measured in percentage points of total inflation.

| Item | Weight | Price change | Contribution (points) |
| --- | --- | --- | --- |
| Bread | 0.10 | +10% | +1.0 |
| Gasoline | 0.10 | +30% | +3.0 |
| Rent | 0.60 | +5% | +3.0 |
| Phone plans | 0.20 | −2% | −0.4 |
| **All items** | **1.00** |  | **+6.6** |

*Why this works:* each item's extra dollars, divided by the old total, can be split into two factors.

$$
\frac{\text{item's extra dollars}}{\text{old total}} = \underbrace{\frac{\text{item's old cost}}{\text{old total}}}_{\text{weight}} \times \underbrace{\frac{\text{item's extra dollars}}{\text{item's old cost}}}_{\text{price change}}
$$

Notice two things. Prices did **not** all rise equally, and one fell, yet there was still inflation. Also, gasoline and rent contributed the same amount for different reasons: a large price jump on a small share, and a small jump on a large share.

#### Headline versus core

- **Headline inflation** uses the whole basket. Here it is 6.6%.
- **Core inflation** leaves out food and energy, whose prices often swing sharply. It helps you see whether price rises extend beyond those two groups.

**Step 5. Remove bread and gasoline, then recompute on what remains.**

$$
\text{Core} = \frac{(630+196)-(600+200)}{600+200} = \frac{26}{800} = 3.25\%
$$

Using contributions gives the same result: $(3.0-0.4)/0.80 = 3.25\%$. *Why divide by 0.80:* rent and phones are only 80% of the original basket, so their weights must be rescaled to add to 100%.

```mermaid
flowchart TD
    A["Fixed basket: same quantities in both periods"] --> B["Weight: each group's share of starting cost"]
    A --> C["Price change of each group"]
    B --> D["Contribution = weight × price change"]
    C --> D
    D --> E["Add all groups: headline inflation"]
    D --> F["Keep all groups except food and energy"]
    F --> G["Add, then divide by remaining weight: core inflation"]
```

### Faded Example

Now use real US figures. For the 12 months to June 2022, food prices rose 10.4% and the index without food and energy rose 5.9%, while energy rose 41.6%. [mn](https://mn.gov/deed/newscenter/publications/review/july-2022/consumer-price-index.jsp)[bls](https://www.bls.gov/beta/nextgen/cpi/consumer-price-index-2023-09-13.htm)

For weights, use the December 2021 values from the Bureau of Labor Statistics (BLS), which publishes the US CPI and calls these shares "relative importance": food 13.4% and everything except food and energy 79.3%, with energy at 7.3%. [bls](https://www.bls.gov/opub/ted/2022/consumer-prices-up-7-5-percent-over-year-ended-january-2022.htm)[files.hawaii.gov](https://files.hawaii.gov/dbedt/economic/databook/2022-individual/14/140722.pdf)

> [!question] Fill the missing steps
>
| Group | Weight | Price change | Contribution (points) |
| --- | --- | --- | --- |
| Food | 0.134 | 10.4% | $0.134 \times 10.4 = 1.39$ |
| Energy | 0.073 | 41.6% | **(a)** |
| All else (core) | 0.793 | 5.9% | **(b)** |
>
> **(c)** What is headline inflation?  
> **(d)** Food and energy make up what share of the basket, and what share of the inflation?

> [!check]- Answer & Why  
> **(a)** $0.073 \times 41.6 = 3.04$ points.
>
> **(b)** $0.793 \times 5.9 = 4.68$ points.
>
> **(c)** $1.39 + 3.04 + 4.68 = 9.11\%$, which matches the published 9.1%.
>
> **(d)** They are $13.4 + 7.3 = 20.7\%$ of the basket but supplied $(1.39+3.04)/9.11 \approx 49\%$ of the inflation. Their prices rose much faster than the rest, so headline (9.1%) sat far above core (5.9%).
>
> Core at 5.9% was still high, so the price rises were not confined to food and energy.
>
> This is a close reconstruction rather than the official method, which combines many detailed price series and updates each group's share as prices move.

### Falling inflation is not falling prices

A year later, in the 12 months to June 2023, headline inflation was 3.0% and core was 4.8%, with energy down 16.7% and food up 5.7%. Headline had moved from well above core to well below it. [bls](https://www.bls.gov/news.release/archives/cpi_07122023.htm)

Did the basket get cheaper overall? Compare the **level** of the index with its **rate of change**, as in Reading a Graph Without Fooling Yourself.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 440" role="img" aria-label="Two charts: the US price index level rises while the 12-month inflation rate rises and then falls" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>US CPI level versus inflation rate, June 2021 to June 2023 (svg_diagram)</title>  
<text x="20" y="18" fill="currentColor" font-weight="bold">LEVEL: CPI index (axis starts at 260, not zero) (svg_diagram)</text>  
<g stroke="#888" stroke-opacity="0.35"><line x1="60" y1="180" x2="620" y2="180" /><line x1="60" y1="120" x2="620" y2="120" /><line x1="60" y1="60" x2="620" y2="60" /><line x1="60" y1="400" x2="620" y2="400" /><line x1="60" y1="325" x2="620" y2="325" /><line x1="60" y1="250" x2="620" y2="250" /></g>  
<g fill="currentColor" text-anchor="end"><text x="52" y="184">260</text><text x="52" y="124">280</text><text x="52" y="64">300</text><text x="52" y="404">0%</text><text x="52" y="329">5%</text><text x="52" y="254">10%</text></g>  
<polyline points="90,145 215,124 340,71 465,70 590,45" fill="none" stroke="`#2f7ed8`" stroke-width="3" />  
<g fill="`#2f7ed8`"><circle cx="90" cy="145" r="4" /><circle cx="215" cy="124" r="4" /><circle cx="340" cy="71" r="4" /><circle cx="465" cy="70" r="4" /><circle cx="590" cy="45" r="4" /></g>  
<g fill="currentColor" text-anchor="middle"><text x="90" y="165">271.7</text><text x="215" y="144">278.8</text><text x="340" y="93">296.3</text><text x="465" y="92">296.8</text><text x="590" y="35">305.1</text></g>  
<text x="20" y="225" fill="currentColor" font-weight="bold">RATE: inflation over the previous 12 months</text>  
<polyline points="90,319 215,295 340,264 465,303 590,355" fill="none" stroke="`#d9702b`" stroke-width="3" />  
<g fill="`#d9702b`"><circle cx="90" cy="319" r="4" /><circle cx="215" cy="295" r="4" /><circle cx="340" cy="264" r="4" /><circle cx="465" cy="303" r="4" /><circle cx="590" cy="355" r="4" /></g>  
<g fill="currentColor" text-anchor="middle"><text x="90" y="309">5.4%</text><text x="215" y="285">7.0%</text><text x="340" y="254">9.1%</text><text x="465" y="293">6.5%</text><text x="590" y="345">3.0%</text></g>  
<g fill="currentColor" text-anchor="middle"><text x="90" y="425">Jun 2021</text><text x="215" y="425">Dec 2021</text><text x="340" y="425">Jun 2022</text><text x="465" y="425">Dec 2022</text><text x="590" y="425">Jun 2023</text></g>  
</svg>

The chart shows every sixth month only. The index was 296.311 in June 2022 and 305.109 in June 2023. The rate fell by 6.1 percentage points while the level **rose** 3.0%. Falling but positive inflation means prices are still rising, only more slowly. A falling price level requires an inflation rate **below zero**. [bls](https://www.bls.gov/news.release/archives/cpi_07132022.pdf)[bls](https://www.bls.gov/news.release/archives/cpi_07122023.pdf)

### Boundary Conditions & Failure Modes

| Where it can break | What goes wrong | What to do |
| --- | --- | --- |
| Households switch what they buy | A fixed basket misses the savings from switching to cheaper substitutes, so it can overstate the added cost of living | Treat a fixed-basket figure as the cost of the *old* shopping pattern |
| Your spending differs from the average | A long-distance driver gives gasoline more weight than the national basket does | Recompute with that household's weights |
| Weights come from the wrong date | Shares drift as prices move, so contributions come out wrong | Use shares from the start of the comparison period |
| Core is read as "true inflation" | Households still pay for food and energy, and their price rises can last | Report headline and core together |
| Definitions differ | Statistical agencies do not all exclude the same items from core | Check what was removed before comparing countries |

The weights problem is large enough to see. Applying December 2022 weights (food 0.135, energy 0.069, core 0.795) to the June 2023 changes gives about 3.4%, not the published 3.0%. [Inference] The main reason is that energy took a larger share of spending in June 2022, the start of that comparison, than in December 2022, so its price fall counted for more.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: build it yourself  
> A basket's costs are below (invented figures).
>
| Group | Year 0 | Year 1 | Year 2 |
| --- | --- | --- | --- |
| Food | $300 | $324 |  |
| Energy | $100 | $90 |  |
| Everything else | $600 | $636 |  |
| **Total** | **$1,000** | **$1,050** | **$1,071** |
>
> 1. Find the CPI for Years 1 and 2, with Year 0 = 100.
> 2. Find headline and core inflation for Year 1. Why do they differ?
> 3. Find headline inflation for Year 2. Did prices fall?

> [!check]- Answer & Why
>
> 1. CPI is **105.0** in Year 1 and **107.1** in Year 2, because each total is divided by the Year 0 total of $1,000.
> 2. Headline is **5.0%**. Core is $(636-600)/600 = $ **6.0%**. Core is *higher* because energy got 10% cheaper, pulling the all-items figure down. Food rose 8%, but its +2.4 points and energy's −1.0 point together add 1.4 points on 40% of the basket, or 3.5% for that pair, which is below core's 6%.
> 3. $(107.1-105.0)/105.0 = $ **2.0%**. Prices did not fall: the index rose again, just more slowly. Dividing by 105, not 100, measures the change from the start of Year 2.

> [!question] Transfer: check a minister's claim  
> In the country of Veloria, headline inflation was 8% last year and 3% this year. Core inflation was 6% this year. Food and energy were 25% of the basket at the start of this year. A minister says, "Prices are coming down, and price pressure has gone."
>
> 1. What happened to food and energy prices, as a group, this year?
> 2. If the index was 100 two years ago, what is it now?
> 3. Evaluate both halves of the claim.

> [!check]- Answer & Why
>
> 1. Let $x$ be the food-and-energy price change. Headline is the weighted sum:
>
>    $$
>    3 = 0.25x + 0.75(6) \;\Rightarrow\; 0.25x = -1.5 \;\Rightarrow\; x = -6\%
>    $$
> 2. $100 \times 1.08 \times 1.03 = 111.24$. The second year's 3% applies to the already higher level.
> 3. **"Prices are coming down" is wrong** for the basket as a whole: it got 3% more expensive. It is true of food and energy as a group. **"Price pressure has gone" is not supported:** the rest of the basket still rose 6%. The low headline figure depends on a fall in food and energy, which may not repeat. If they simply stopped falling (0% change) while the rest kept rising 6%, and with unchanged weights, headline would be $0.75 \times 6 = 4.5\%$.

### Retention Anchors

**Decision triggers**

- You see "inflation was X%": ask *over what period, and headline or core?*
- You see several price changes: **weight them** before adding.
- You see headline and core apart: look at food and energy, both their price changes and their weights.

**Invariants**

- Index = (cost of fixed basket now ÷ base cost) × 100.
- Inflation = percent change in the index.
- Headline = sum of all (weight × price change).
- Core = the same sum without food and energy, divided by the remaining weight.

**Common error traps**

- Averaging price changes without weights.
- "Inflation fell, so prices fell."
- "Inflation is 6%, so everything rose 6%."
- Assuming core is always below headline.

This procedure tells you **what** moved and by how much. It does not yet tell you **why** prices rose, which is where the next unit begins, with the 1960s boom.
