## Same LCOE, Different Worth

### Advance Organizer

| You already have | What it tells you |
| --- | --- |
| Net load (ch05.it02) | Demand minus solar and wind output, which is what everything else must cover |
| LCOE, the levelized cost of electricity (ch06.it02) | All of a plant's lifetime costs expressed as one cost per MWh it produces |
| Prices by hour and place (ch06.it04) | The last, most expensive unit needed sets the price, so price changes by hour and location |
| **This unit** | **What a plant's MWh earns, and whether the plant shows up when it matters** |

LCOE answers "what does a MWh cost to make?" It does not ask **when** that MWh arrives. The U.S. Energy Information Administration (EIA) warns that comparing LCOE alone across technologies misses differences in the value they provide to the grid. [eia](https://www.eia.gov/todayinenergy/detail.php?id=35552)

> [!question] Entry Prediction  
> A solar field and a gas plant both have an LCOE of $60/MWh. The simple average wholesale price (what generators are paid on the grid) is $62.50/MWh. Does the solar field make money? Commit to yes, no, or "cannot tell", with a reason.

> [!check]- Answer & Why  
> **Cannot tell.** The average price treats every hour equally, but a solar field does not produce equally in every hour. You need the prices *in the hours it generates*. In the worked example below it earns only $37/MWh and loses money.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: an evening blackout

In August 2020, during a severe heat wave, California's grid operator ordered rotating outages (controlled shedding, not a collapse). Both came after demand had already peaked, at the peak of net load, in the early evening. [waterboards.ca.gov](https://www.waterboards.ca.gov/water_issues/programs/ocean/cwa316/saccwis/docs/20210805_presentation.pdf)

The official review found three major factors: extreme weather, planning processes, and market practices. Solar did not single-handedly cause the outages. The lesson for this unit is narrower: supply that is plentiful at 2 pm may be missing at 8 pm. [cpuc.ca.gov](https://webproda.cpuc.ca.gov/news-and-updates/all-news/caiso-cpuc-cec-issue-final-report-on-causes-of-august-2020-rotating-outages)

#### Concrete: two identical price tags

<!-- tapestry-visual:start id=ch06.it05.v1 -->
![Left, a solar field at sunny midday surrounded by other solar fields. Right, a dispatchable power plant running on a dark winter evening beside a brightly lit town. Both carry identical cost tags.](Attachments/ch06_it05_v1.webp)
*Identical cost tags, different usefulness: timing decides what a MWh is worth.*
<!-- tapestry-visual:end id=ch06.it05.v1 -->

In the **Sunny midday** panel, one more MWh arrives when **Supply already plentiful**. In the **Dark peak evening** panel, one more MWh arrives when **Supply running tight**. The **Same cost per MWh** tag says nothing about this difference.

#### Representational: what each plant earns

All numbers from here on are **invented for illustration**. Four sample hours stand for a typical day that repeats all year. The gas plant costs $40/MWh to run, so it runs only when the price is higher than that.

| Sample hour | Price ($/MWh) | Solar output (MWh) | Gas output (MWh) |
| --- | --- | --- | --- |
| Morning | 60 | 40 | 100 |
| Midday | 20 | 100 | 0 |
| Afternoon | 50 | 60 | 100 |
| Evening | 120 | 0 | 100 |

**Worked Example 1: capture price**

| Step | Solar | Gas | Why this step |
| --- | --- | --- | --- |
| 1. Multiply price by output, each hour | 2,400 + 2,000 + 3,000 + 0 | 6,000 + 0 + 5,000 + 12,000 | Money is earned hour by hour at that hour's price |
| 2. Add revenue | $7,400 | $23,000 | Total earned from selling energy |
| 3. Add energy | 200 MWh | 300 MWh | Needed to get back to a per-MWh figure |
| 4. Divide | **$37.00/MWh** | **$76.67/MWh** | Average price actually received |
| 5. Subtract LCOE ($60) | **−$23.00/MWh** | **+$16.67/MWh** | Earnings compared with full cost |

The result of step 4 is the **capture price**: the average price a plant actually receives, weighted by how much it produces in each hour. Researchers often call it *market value*.

#### Abstract rule

$$
\text{capture price}=\frac{\sum_h p_h\,q_h}{\sum_h q_h}
$$

Here $p_h$ is the price in hour $h$, $q_h$ is the plant's output in that hour, and $\sum$ means "add up over all hours".

- Output concentrated in expensive hours puts capture price **above** the simple average.
- Output concentrated in cheap hours puts it **below**.

### First-Principles Mechanism & Misconceptions

#### Will the plant be there in the tight hours?

The **tight hours** are those when spare supply is thinnest, often the hours of highest net load. **Capacity value** is a plant's contribution to reliably meeting demand. A simple first estimate is: [nrel](https://www.nrel.gov/docs/fy15osti/63038.pdf)

$$
\text{capacity value share}=\frac{\text{average MW delivered in tight hours}}{\text{nameplate MW}}
$$

Grid planners use more detailed probability-based methods. This average is a teaching shortcut.

**Worked Example 2.** Both plants have a 100 MW nameplate, and there are four tight evening hours.

|  | Output in the four tight hours (MW) | Average | Capacity value |
| --- | --- | --- | --- |
| Solar | 15, 5, 0, 0 | 5 MW | 5% |
| Gas | 100, 100, 100, 80 (partial breakdown) | 95 MW | 95% |

- **Why use only these hours?** Surplus output at noon cannot cover a shortfall at 8 pm unless something stores it.
- **Why is gas below 100%?** Dispatchable means you can ask for output. Breakdowns or lost fuel supply can still stop delivery.
- **How is this different from capacity factor?** Capacity factor averages over *all* hours. A solar field might have a 25% capacity factor and, here, only a 5% capacity value.

#### "But we can just store it, like fuel"

Electricity is not kept in a tank. It must first be converted into another form, such as chemical energy in a battery, and both power and energy are limited.

Take a 100 MW battery, full at the start of a four-hour tight window, ignoring losses:

| Duration | Stored energy | Average over 4 hours | Capacity value estimate |
| --- | --- | --- | --- |
| 2 hours | 200 MWh | 50 MW | 50% |
| 4 hours | 400 MWh | 100 MW | 100% |

If it starts half full, or the tight period lasts for days, these figures drop sharply.

#### Why more of the same lowers its own worth

Solar fields in one region tend to produce at the same time. Each new one adds near-zero-running-cost supply to the same hours. That pushes expensive units off the dispatch stack, so the price in those hours falls.

**Value self-cannibalization** is this effect: building more of a technology lowers what that same technology earns per MWh.

```mermaid
flowchart LR
    A["Solar capacity"] -->|"minus: more midday supply"| B["Midday price"]
    B -->|"plus: solar sells then"| C["Solar capture price"]
    C -->|"plus: earnings attract builders"| D["Incentive to build solar"]
    D -->|"plus: after a delay"| A
```

This is a **balancing loop**. Support paid outside the hourly market can keep construction going even as capture price falls.

The same solar field (LCOE fixed at $60) in four possible grids:

| Solar on the grid | Prices: morning, midday, afternoon, evening ($) | Simple average | Solar capture price | Capture minus LCOE |
| --- | --- | --- | --- | --- |
| Very little | 60, 90, 90, 70 | 77.50 | 84.00 | +24.00 |
| Some | 60, 55, 70, 100 | 71.25 | 60.50 | +0.50 |
| Lots | 60, 20, 50, 120 | 62.50 | 37.00 | −23.00 |
| Very much | 55, 0, 30, 120 | 51.25 | 20.00 | −40.00 |

Real data have shown this pattern. Lion Hirth reported that in Germany, solar's value fell from 133% of the average price to 98% as solar's share rose from zero to 4.7%. [core](https://core.ac.uk/download/85206003.pdf)

Capacity value can erode too. The National Renewable Energy Laboratory notes that added solar shifts the time of greatest need to the evening, so solar's capacity value can fall considerably. [nrel](https://www.nrel.gov/docs/fy15osti/63038.pdf)

**Boundary conditions**

- The fall is not a fixed law of size. Flexible resources matter: one modelling study finds solar's revenue decline would be stronger without storage. [arxiv](https://arxiv.org/pdf/2012.15371)
- Researchers disagree about how much is inherent. Brown and Reichenberg argue the decline depends strongly on the policy used to expand renewables. [arxiv](https://arxiv.org/pdf/2002.05209)
- Whether a regulated utility is rewarded for choosing the better-value plant is a separate question that this unit does not settle.

#### Predict → Refute → Repair

> [!question] Misconception test  
> "Plant X has the lower LCOE, so it is the cheaper choice for the grid and the better investment." Predict whether this follows, and name what could break it.

> [!check]- Answer & Why  
> **It does not follow.**
>
> - **Refute:** In the example, solar and gas both cost $60/MWh, yet they earn $37 and $76.67, and offer 5 MW against 95 MW of dependable supply.
> - **Repair:** LCOE is the cost side only. Next to it, put the capture price (what the energy earns) and the capacity value (what demand it can dependably cover). Even these three are not a complete accounting of system cost.
> - **The second error inside it:** a MWh at midday and a MWh in a tight evening hour are the same *amount of energy*, but they are not worth the same.

### Contrasting Cases

| Case | What changes | Capture price | Capacity value | Verdict |
| --- | --- | --- | --- | --- |
| **A.** Little solar, demand peaks on sunny afternoons | Output matches expensive, tight hours | Can exceed average | Can be substantial | Timing helps solar |
| **B.** Heavy solar, net load peaks after sunset | Output crowds into cheap hours | Well below average | Low for solar alone | Timing hurts solar |
| **Non-example:** cheaper gas lowers prices in *all* hours | Fuel cost, with no new solar | Falls | May be unchanged | **Not** self-cannibalization |

In the non-example, capture price falls, but solar's own expansion did not cause it. To diagnose self-cannibalization, look for prices falling **especially in the hours where that technology produces, as more of it is built**.

**Faded Example: finish the ranking.** A wind farm also has a $60 LCOE and faces the "Lots" prices.

|  | Morning | Midday | Afternoon | Evening |
| --- | --- | --- | --- | --- |
| Price ($/MWh) | 60 | 20 | 50 | 120 |
| Wind output (MWh) | 80 | 30 | 40 | 50 |

Its tight-hour output, from a 100 MW nameplate, is 40, 30, 20 and 30 MW.

> [!question] Your turn  
> Find the capture price and capacity value. Then rank solar, wind and gas on each measure.

> [!check]- Answer & Why  
> Revenue is 4,800 + 600 + 2,000 + 6,000 = $13,400. Energy is 200 MWh. **Capture price = $67/MWh**, which is $7 above LCOE.  
> Average tight-hour output is (40 + 30 + 20 + 30) / 4 = 30 MW, so **capacity value = 30%**.  
> On both measures: **gas, then wind, then solar**. The reason is timing and availability, since LCOE is tied. This ranking belongs to these numbers, not to the technologies everywhere. The two measures can also disagree, so report both.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why adding solar hurts solar's capture price more than it hurts the simple average price.

> [!check]- Answer & Why  
> New solar adds supply in the same hours that existing solar sells, so prices fall in those hours. Capture price weights each hour by solar output, giving the depressed hours heavy weight. The simple average gives every hour equal weight, so it dilutes the fall.

> [!question] 2. Discrimination  
> Name the measure in each statement: (a) "Over the year it made 22% of its maximum possible energy." (b) "It averaged $41 per MWh sold." (c) "In the tightest hours we can count on 12 of its 100 MW."

> [!check]- Answer & Why  
> (a) **Capacity factor**: energy over all hours compared with the maximum. (b) **Capture price**: money received per MWh. (c) **Capacity value**: dependable power when supply is tight. The first counts quantity, the second money, the third timing under stress.

> [!question] 3. Novel transfer  
> An island utility proposes: "Our 20 MW solar farm has an LCOE of $55. The old diesel plant's is $90. So the solar farm can replace the 20 MW diesel plant." The island's tight hour is 7 pm, after dark. There is no storage. Evaluate the claim.

> [!check]- Answer & Why  
> **The replacement claim fails.** Solar's output at 7 pm after dark is zero, so its capacity value there is about 0%. Retiring the diesel plant would remove up to 20 MW of supply exactly when needed.  
> The solar farm may still be worth building, because each midday MWh can avoid burning diesel. To judge that, you need midday prices or avoided fuel cost, and whether output would be curtailed. "Saves fuel" and "replaces capacity" are different claims.

> [!question] 4. Spiral link: net load and curtailment
>
| Hour | Demand (MW) | Solar (MW) |
| --- | --- | --- |
| 12:00 | 900 | 500 |
| 15:00 | 1,050 | 450 |
| 19:00 | 980 | 10 |
>
> Which hour is tightest by net load? If some noon solar is switched off, what do those MWh earn, and does a bigger solar fleet help at 19:00?

> [!check]- Answer & Why  
> Net load is 400, 600 and **970 MW**. **19:00** is tightest, although demand itself peaks at 15:00.  
> Curtailed MWh are not delivered, so they earn no energy sales in the hourly market. Contract or policy payments could differ. More solar adds little at 19:00, when each installed block is producing almost nothing.  
> This is the noon switch-off from the duck curve at scale: California's operator reported about 2.7 million MWh of wind and solar curtailed from January through May 2025, mostly for local reasons such as congestion. [caiso](https://www.caiso.com/documents/wind-solar-real-time-dispatch-curtailment-report-may-31-2025.pdf)

### Retention Anchors

**Primitives**

- **LCOE:** what a MWh costs to produce.
- **Capture price:** what the plant's average MWh sells for, weighted by its output.
- **Capacity value:** how much demand it can dependably cover in the tight hours.

**Causal edges**

- More same-time output → lower price in those hours → lower capture price for that technology.
- More solar → net load peak moves toward evening → less dependable contribution from added solar.
- Longer storage duration → more of a long tight window covered, provided the storage is charged.

**Refuted**

- "Equal LCOE means equal worth." Earnings and dependability can differ widely.
- "Every MWh is worth the same." Hour and place set its price.
- "Electricity can be stored like fuel." Storage converts it, with limited power, energy and duration.

**The test:** for any two plants with equal LCOE, ask *what does each earn per MWh, and how many MW can each be counted on for when supply is tight?*

**Sources**

- [EIA: cost and value of power plants](https://www.eia.gov/todayinenergy/detail.php?id=35552)
- [NREL: capacity value fact sheet](https://Www.Nrel.gov/docs/fy15osti/63038.pdf)
- [Hirth: The Market Value of Solar Power](https://core.ac.uk/download/85206003.pdf)
- [California agencies: August 2020 outage findings](https://www.caiso.com/documents/caiso-cpuc-cec-issue-final-report-on-causes-of-august-2020-rotating-outages.pdf)
- [California Water Boards presentation: outage timing](https://www.waterboards.ca.gov/water_issues/programs/ocean/cwa316/saccwis/docs/20210805_presentation.pdf)
- [CAISO: curtailment report, May 31, 2025](https://www.caiso.com/documents/wind-solar-real-time-dispatch-curtailment-report-may-31-2025.pdf)
- [Brown and Reichenberg: market value and policy](https://arxiv.org/pdf/2002.05209)
- [Study of renewables and storage economics](https://arxiv.org/pdf/2012.15371)
