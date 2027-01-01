## Each extra sack adds less

### Advance Organizer

In March 2026, the Department of Agriculture reported urea at about ₱1,600 to ₱1,889 per 50-kg bag ([PNA](https://www.pna.gov.ph/articles/1270845)). By 19–23 October, the Fertilizer and Pesticide Authority's national weighted average for prilled urea was ₱2,268.67 ([FPA price sheet](https://fpa.da.gov.ph/wp-content/uploads/2026/10/WFP-WK43-2026.sgd_.pdf)). One figure is a range and the other an average, so read the size of the rise loosely. Should a rice farmer now buy fewer sacks? [pna](https://www.pna.gov.ph/articles/1270845)[fpa.da.gov.ph](https://fpa.da.gov.ph/wp-content/uploads/2026/10/WFP-WK43-2026.sgd_.pdf)

**Goal:** build a step table, find where one more sack stops paying for itself, and show how that point moves with prices.

**Refreshers**

- **Curves with less and less extra:** adding more of one input can raise output while each addition raises it by less.
- **Price, cost and margin:** revenue is price × amount sold, and what remains after costs is the margin.
- **Limiting factor:** the input in shortest supply holds the crop back, and once it is supplied, another can become the limit.

**Words used here**

- **Palay:** rice still in its husk.
- **Farmgate price:** what the farmer gets at the first sale, after marketing costs.
- **Urea:** a common nitrogen fertilizer. Its label, 46-0-0, means 46% nitrogen, so a 50-kg sack holds $50 \times 0.46 = 23$ kg of nitrogen.

**When this applies:** you are deciding how much of one input to use, and you have harvest figures at several amounts with other conditions held about the same.

> [!question] Entry Prediction  
> On one hectare, the sixth sack of urea still adds 90 kg of palay. A sack costs ₱2,270 and palay sells for ₱21.90 per kg. A neighbor says, "More rice is more money, so buy it." Do you agree?

> [!check]- Answer & Why  
> No. The extra rice is worth $90 \times 21.90 = ₱1{,}971$, but the sack costs ₱2,270. The farmer harvests more and ends up ₱299 poorer. The neighbor counted the rice and left out the sack.

### Conceptual Why + Worked Example

#### The field

Picture one hectare of irrigated rice, grown several ways with the same seed, water and weather. Only the number of sacks changes. **These harvest figures are invented for teaching and are not a fertilizer recommendation.**

A **yield response curve** shows how harvest changes as one input increases while the others stay the same.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 520" role="img" aria-label="Yield response curve and extra harvest per sack with a break-even line" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Harvest and extra harvest per sack (svg_diagram)</title>  
<text x="20" y="16" font-weight="bold">Total harvest, kg per hectare (axis starts at 3,000)</text>  
<line x1="60" y1="220" x2="620" y2="220" stroke="currentColor" />  
<line x1="60" y1="30" x2="60" y2="220" stroke="currentColor" />  
<text x="54" y="186" text-anchor="end">3,500</text>  
<text x="54" y="110" text-anchor="end">4,500</text>  
<text x="54" y="34" text-anchor="end">5,500</text>  
<polyline points="80,182 145,144 210,111 275,85 340,65 405,52 470,45 535,43 600,45" fill="none" stroke="currentColor" stroke-width="2.5" />  
<circle cx="80" cy="182" r="4" /><circle cx="145" cy="144" r="4" /><circle cx="210" cy="111" r="4" /><circle cx="275" cy="85" r="4" /><circle cx="340" cy="65" r="4" /><circle cx="470" cy="45" r="4" /><circle cx="600" cy="45" r="4" />  
<circle cx="405" cy="52" r="7" fill="`#2e7d32`" />  
<circle cx="535" cy="43" r="7" fill="`#c62828`" />  
<text x="405" y="80" text-anchor="middle">5 sacks: most money</text>  
<text x="535" y="30" text-anchor="middle">7 sacks: most rice</text>  
<text x="20" y="262" font-weight="bold">Extra harvest from each added sack, kg</text>  
<line x1="60" y1="450" x2="625" y2="450" stroke="currentColor" />  
<g fill="`#2e7d32`"><rect x="127" y="280" width="36" height="170" /><rect x="192" y="304" width="36" height="146" /><rect x="257" y="331" width="36" height="119" /><rect x="322" y="362" width="36" height="88" /><rect x="387" y="392" width="36" height="58" /></g>  
<g fill="`#c62828`"><rect x="452" y="419" width="36" height="31" /><rect x="517" y="440" width="36" height="10" /><rect x="582" y="450" width="36" height="10" /></g>  
<g text-anchor="middle"><text x="145" y="275">500</text><text x="210" y="299">430</text><text x="275" y="326">350</text><text x="340" y="357">260</text><text x="405" y="387">170</text><text x="470" y="412">90</text><text x="535" y="434">30</text><text x="600" y="475">−30</text></g>  
<line x1="60" y1="415" x2="625" y2="415" stroke="currentColor" stroke-width="1.5" stroke-dasharray="7 5" />  
<text x="625" y="405" text-anchor="end">break-even: 104 kg</text>  
<g text-anchor="middle"><text x="80" y="497">0</text><text x="145" y="497">1</text><text x="210" y="497">2</text><text x="275" y="497">3</text><text x="340" y="497">4</text><text x="405" y="497">5</text><text x="470" y="497">6</text><text x="535" y="497">7</text><text x="600" y="497">8</text></g>  
<text x="340" y="516" text-anchor="middle">Sacks of urea per hectare</text>  
</svg>

The top line rises, flattens and then dips. The bars show the same thing one sack at a time.

#### Why the method works

Moving down one row changes two money amounts: you gain extra rice, and you pay for one more sack. The sack is worth buying when

$$
\text{extra kg} \times \text{price per kg} > \text{price per sack}
$$

Divide both sides by the price per kg:

$$
\text{extra kg} > \frac{\text{price per sack}}{\text{price per kg}}
$$

The right side is the **break-even harvest**: the extra rice needed just to repay one sack. This compares the **value of the extra harvest with the cost of the extra input**. The units check out, since (₱ per sack) ÷ (₱ per kg) = kg per sack.

#### Worked steps

Prices are the FPA October average, rounded to ₱2,270 per sack, and the PSA national average for dry palay in November 2026, ₱21.90 per kg ([GMA News, reporting PSA](https://www.gmanetwork.com/news/topstories/nation/1012599/palay-farmgate-price-rises-29-4-to-p21-90-kg-in-nov-2026-psa/story/)). [gmanetwork](https://www.gmanetwork.com/news/topstories/nation/1012599/palay-farmgate-price-rises-29-4-to-p21-90-kg-in-nov-2026-psa/story/)

1. **List harvest at each number of sacks**, so every row differs from the next by one sack.
2. **Subtract neighboring rows**, which isolates what that one sack did.
3. **Find the break-even:** $2{,}270 \div 21.90 \approx 104$ kg.
4. **Keep adding sacks while the extra harvest is above 104 kg.**
5. **Check with totals:** rice money minus sack money.

| Sacks | Harvest (kg) | Extra (kg) | Rice money (₱) | Sack money (₱) | Left after sacks (₱) |
| --- | --- | --- | --- | --- | --- |
| 0 | 3,500 | — | 76,650 | 0 | 76,650 |
| 1 | 4,000 | 500 | 87,600 | 2,270 | 85,330 |
| 2 | 4,430 | 430 | 97,017 | 4,540 | 92,477 |
| 3 | 4,780 | 350 | 104,682 | 6,810 | 97,872 |
| 4 | 5,040 | 260 | 110,376 | 9,080 | 101,296 |
| **5** | **5,210** | **170** | **114,099** | **11,350** | **102,749** |
| 6 | 5,300 | 90 | 116,070 | 13,620 | 102,450 |
| 7 | 5,330 | 30 | 116,727 | 15,890 | 100,837 |
| 8 | 5,300 | −30 | 116,070 | 18,160 | 97,910 |

The **most profitable rate** is 5 sacks. The highest harvest is at 7 sacks. Going from 5 to 7 adds 120 kg of rice worth ₱2,628, costs ₱4,540 in sacks, and loses ₱1,912.

So "the best rate is the one with the highest yield" is wrong whenever a sack costs something and the extra harvest shrinks toward zero. Extension guidance for maize makes the same distinction: the best-paying nitrogen rate is where the last unit's extra crop is worth what that unit costs ([SDSU Extension](https://extension.sdstate.edu/economics-nitrogen-management-corn-production)), and it sits below the rate for maximum yield ([NC State Extension](https://content.ces.ncsu.edu/publication/how-rising-fertilizer-prices-affect-optimum-nitrogen-rates)). [extension.sdstate.edu](https://extension.sdstate.edu/economics-nitrogen-management-corn-production)[ces.ncsu.edu](https://content.ces.ncsu.edu/publication/how-rising-fertilizer-prices-affect-optimum-nitrogen-rates)

#### How prices move the answer

Prices move the dashed line. They do not change how this field responds.

| Case | Sack (₱) | Palay (₱/kg) | Break-even (kg) | Best sacks | Harvest (kg) |
| --- | --- | --- | --- | --- | --- |
| Worked example | 2,270 | 21.90 | 104 | 5 | 5,210 |
| Cheaper sack (assumed) | 1,650 | 21.90 | 75 | 6 | 5,300 |
| Costly sack (assumed), rice at its November 2025 price | 3,000 | 16.92 | 177 | 4 | 5,040 |
| Both prices doubled | 4,540 | 43.80 | 104 | 5 | 5,210 |
| Free sack | 0 | 21.90 | 0 | 7 | 5,330 [gmanetwork](https://www.gmanetwork.com/news/topstories/nation/1012599/palay-farmgate-price-rises-29-4-to-p21-90-kg-in-nov-2026-psa/story/) |

The **ratio** of the two prices sets the rate. A dearer sack can leave the decision unchanged if palay has risen in the same proportion. Only when the sack is free does "most rice" become the right target.

```mermaid
flowchart LR
    E["Energy price rises"] --> S["Sack price rises"]
    S -->|raises| B["Break-even harvest<br/>sack price ÷ rice price"]
    R["Rice price rises"] -->|lowers| B
    F["Field, water, weather"] --> C["Yield response curve"]
    B --> D["Most profitable rate"]
    C --> D
```

### Faded Example

A wet-season field responds less (invented figures). Use ₱2,270 per sack and ₱21.90 per kg.

| Sacks | Harvest (kg) | Extra (kg) |
| --- | --- | --- |
| 0 | 3,200 | — |
| 1 | 3,610 | 410 |
| 2 | 3,940 | 330 |
| 3 | 4,180 | 240 |
| 4 | 4,320 | ___ |
| 5 | 4,380 | ___ |
| 6 | 4,360 | ___ |

> [!question] Fill the gaps
>
> 1. Complete the three missing extras.
> 2. What is the break-even harvest?
> 3. Which rate pays best, and which gives the most rice?
> 4. The sack rises to ₱3,300 and palay stays the same. What changes?

> [!check]- Answer & Why
>
> 1. **140, 60 and −20 kg.** Each is a row minus the row above it.
> 2. **About 104 kg.** The prices are unchanged from the worked example, so the break-even is too.
> 3. **4 sacks pays best; 5 gives the most rice.** The fourth sack's 140 kg clears 104. The fifth's 60 kg is worth only ₱1,314, so buying it loses ₱956.
> 4. The break-even becomes $3{,}300 \div 21.90 \approx 151$ kg. The fourth sack's 140 kg no longer clears it, so the best rate falls to **3 sacks**. The field did not change; the bar each sack must clear did.

### Boundary Conditions & Failure Modes

| When it breaks | Why | What to do |
| --- | --- | --- |
| This season differs from the trial | Nitrogen response varies widely with field, soil and season ([Nafziger and colleagues](https://www.sciencesocieties.org/print/pdf/node/2691)) | Use results from several similar fields and seasons, and treat the answer as a range |
| Water or potassium runs short | The limit shifts, so extra nitrogen adds less | Use a curve measured under those conditions |
| Extras do not shrink steadily | A weak step may be followed by a strong one | Compare "money left" on **every** row instead of stopping early |
| Other costs rise with harvest | A harvest share or hauling fee lowers what each kg earns you | Use the price you keep. With an assumed 10% share, break-even is $2{,}270 \div 19.71 \approx 115$ kg |
| Money is borrowed or scarce | Interest raises the true sack cost, and a farmer may be unable to buy 5 | Add the interest to the sack price |
| Farmers get different prices | The National Food Authority raised its palay buying price to ₱30 a kilo, with a per-farmer limit ([ASTIG.PH](https://astig.ph/dry-palay-farmgate-price-november-2026-psa/)) | Use the price the **extra** rice will actually fetch [sciencesocieties](https://www.sciencesocieties.org/print/pdf/node/2691)[astig](https://astig.ph/dry-palay-farmgate-price-november-2026-psa/) |

The method also answers only the farmer's money question. Costs that fall on other people are missing from both prices.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: a maize field  
> All figures are invented. A sack costs ₱2,400 and maize sells for ₱16 per kg.
>
| Sacks | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Harvest (kg/ha) | 2,800 | 3,500 | 4,080 | 4,530 | 4,850 | 5,010 | 5,050 |
>
> 1. Find the most profitable rate and the highest-yield rate.
> 2. A subsidy pays half of each sack. An official says, "This will raise harvests." Test that claim for this farmer.

> [!check]- Answer & Why
>
> 1. The extras are 700, 580, 450, 320, 160 and 40 kg. The break-even is $2{,}400 \div 16 = 150$ kg. **5 sacks pays best**, though only by a little, since 160 barely clears 150. **6 sacks gives the most maize.**
> 2. The farmer now pays ₱1,200, so the break-even is 75 kg. The sixth sack adds only 40 kg, so the rate **stays at 5** and the harvest does not change. The farmer gains $5 \times 1{,}200 = ₱6{,}000$ in support.
>
> The claim could hold for a farmer who could afford only 2 sacks before. To judge it, you need to know how many sacks farmers use now and where they sit on their curves.

> [!question] Transfer: "Fewer sacks is greener"  
> A campaign wants rice farms to cut from 5 sacks to 2, saying this lowers farming's environmental harm. Use the worked-example curve and a fixed demand of 521 tonnes of palay. Assume any extra land responds the same way. What does the claim leave out?

> [!check]- Answer & Why
>
| Sacks per ha | Yield (t/ha) | Land needed (ha) | Total sacks |
| --- | --- | --- | --- |
| 2 | 4.43 | about 118 | about 235 |
| 5 | 5.21 | 100 | 500 |
| 7 | 5.33 | about 98 | about 684 |
>
> Cutting to 2 sacks reduces total fertilizer by about 53%, but needs about 18 more hectares. The claim counts the input and leaves out the **land**. The net result depends on what that land was before, what habitat and stored carbon would be lost, and whether production moves elsewhere. It is not automatically greener.
>
> The opposite slogan fails too. Going from 5 to 7 sacks saves only about 2 hectares while using about 184 more sacks.
>
> [Inference] If the added land is poorer than the existing land, the 2-sack case would need more than 18 extra hectares.

### Retention Anchors

**Decision triggers**

- "This input raises yield" → ask, "By how much per added unit, and what is that worth?"
- "Fertilizer prices jumped" → ask what happened to the crop price too.
- "This subsidy will raise output" → find where farmers are on the curve now.
- "Lower input is greener" → hold food demand fixed and count the land.

**Invariants**

- Break-even extra harvest = price per sack ÷ price per kg.
- With shrinking extras, add sacks while the extra harvest is above break-even.
- If both prices change by the same percentage, this break-even stays put.

**Error traps**

- Choosing the highest yield as the best rate.
- Comparing **total** harvest value with the price of **one** sack.
- Treating one season's curve as a law for every field.
- Confusing the farmer's best-paying rate with the best choice for everyone.

**Next:** the field's nitrogen ledger follows where the nitrogen in those sacks goes.
