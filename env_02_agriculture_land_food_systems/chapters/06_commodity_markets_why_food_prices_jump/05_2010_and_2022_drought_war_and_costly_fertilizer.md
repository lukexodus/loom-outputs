## 2010 and 2022: drought, war and costly fertilizer

### Advance Organizer

**Where this sits:** Chapter 6 explains why food prices jump. Here you take one jump apart and ask which link broke.

**What you bring:**

- **Fertilizer and energy (ch03.it03):** making nitrogen fertilizer uses fossil fuel as raw material and heat, so costly gas can mean costly fertilizer.
- **Planting ahead (ch06.it03):** farmers commit months before harvest, using the price they *expect*.
- **Panic (ch06.it04):** export restrictions and hoarding can feed on each other and push a price up further.
- **Supply networks (ch00.it07):** food moves along links, and a chokepoint without a spare route can strand it.

**New terms**

- **Harvest failure in a major exporter:** a large crop loss in a country that normally sells much grain abroad.
- **Blocked shipping route:** grain exists, but its usual path to buyers is closed.
- **Input-price transmission to the next harvest:** an **input** is something the farmer uses up to grow a crop, such as fertilizer. A higher input price can change what farmers apply, and so change a *later* harvest.

This unit follows **wheat**, so that both episodes can be compared on the same crop.

> [!question] Entry Prediction  
> Three countries normally sell the same amount of wheat abroad.
>
> - A: drought shrinks the crop.
> - B: the crop is normal, but warships close the ports.
> - C: the crop is in, ports are open, and fertilizer doubles in price.
>
> Which countries can ship less wheat *this season*? In which could supply recover within weeks?

> [!check]- Answer & Why  
> **A and B** can ship less now. C's current crop is already grown, so any harvest effect comes later. (Its price could still react early if buyers expect trouble.)
>
> **B** could recover within weeks, because the grain exists and only needs a way out. A must wait for another harvest or draw on stored grain.

### Concrete-to-Abstract Model

#### A grounded case

An exporter normally harvests 300 thousand tonnes of wheat, uses 100 at home and ships 200. Its stored amount stays level. These numbers are invented.

| What happens | Harvest | Shipped | Added to storage | What went wrong |
| --- | --- | --- | --- | --- |
| Normal year | 300 | 200 | 0 | Nothing |
| Drought | 200 | 100 | 0 | Grain was never grown |
| Ports blocked, only 50 get out | 300 | 50 | 150 | Grain cannot move |
| Government bans exports | 300 | 0 | 200 | Grain may not be sold abroad |
| Less fertilizer used, next year | 285 | 185 | 0 | A later crop is smaller |

The first two kinds of loss look alike to a foreign buyer, since less wheat arrives. On the ground they are very different.

<!-- tapestry-visual:start id=ch06.it05.v1 -->
![Split picture: on the left a parched, thin wheat field; on the right full silos and loaded ships unable to leave a closed harbour.](Attachments/ch06_it05_v1.jpg)
*Both scenes leave buyers short. Only the right-hand one has grain waiting to move.*
<!-- tapestry-visual:end id=ch06.it05.v1 -->

**Never grown** (left) calls for another harvest or stored grain. **Grown but stuck** (right) calls for an open route, or a **redundant route** (a backup path such as rail).

#### The structure

```mermaid
flowchart LR
    D["Drought in a major exporter"] --> H["Smaller harvest now"]
    R["Shipping route blocked"] --> W["Less wheat reaches world buyers"]
    P["Export restriction"] --> W
    H --> W
    G["Energy price rises"] --> F["Fertilizer price rises"]
    F -->|"if farmers apply less"| N["Smaller later harvest"]
    N --> W
    W --> X["Price rises until buyers cut back"]
    X -.->|"fear at home"| P
    X -.->|"fear of running out"| B["Panic buying"]
    B --> X
```

#### The invariant

Over any season, the mass balance for an exporter is:

$$
\text{shipped} = \text{harvest} + \text{stock at start} - \text{home use} - \text{stock at end}
$$

A drought cuts **harvest**. A blockade or ban traps grain, so it piles up in **stock at end** or gets used at home. Costly fertilizer can cut a **later harvest**.

**A price jump tells you buyers are competing harder for grain. It does not tell you which link failed.**

#### How input-price transmission works

These numbers are invented. Wheat sells for $200 per tonne.

| Nitrogen step (kg per hectare) | Extra wheat from this step (t/ha) | Value at $200/t |
| --- | --- | --- |
| 0 → 50 | 2.0 | $400 |
| 50 → 100 | 1.0 | $200 |
| 100 → 150 | 0.4 | $80 |

1. **Nitrogen at $1/kg:** each 50 kg step costs $50. All three steps pay, so the farmer applies 150.
2. **Nitrogen at $2/kg:** each step costs $100. The last step returns only $80, so the farmer stops at 100. With a starting yield of 2.0, yield falls from 5.4 to 5.0 t/ha, about 7% less.
3. **Wheat also rises to $300/t:** the last step is now worth $120, which beats $100. The farmer stays at 150, and yield does not fall.

The lesson: **a fertilizer price spike does not by itself prove a smaller harvest.** Check the crop price, what farmers actually applied and what they then harvested.

### Worked -> Faded Practice + Misconception Repair

#### Four tests for ranking causes

| Test | Question to ask |
| --- | --- |
| Timing | Did the cause act before the price moved? |
| Size | How much grain did it affect? |
| Response | Did the price move when the cause started or eased? |
| Baseline | What was the price already doing? |

#### Worked example: 2010

**Evidence**

- Drought in western Russia began in June 2010 and then intensified quickly. [digitalcommons.unl.edu](https://digitalcommons.unl.edu/poliscifacpub/116)
- By September, the US Department of Agriculture put Russia's wheat crop at 42.5 million tonnes, against 61.7 million the year before. [bakingbusiness](https://www.bakingbusiness.com/articles/44386-u-s-2011-wheat-carryover-down-5-from-august)
- Russia announced an export ban in early August. It was later stretched to the end of June 2011. [climate-diplomacy](https://climate-diplomacy.org/conflicts/droughts-and-grain-export-ban-russia-overview-case)
- August forecasts had world wheat output down about 5%, with end-of-season stocks of about 175 million tonnes, compared with about 125 million in 2007-08. [bakingbusiness](https://www.bakingbusiness.com/articles/42176-supply-shocks-and-trade-upheaval-roil-wheat-markets)

**Step 1: Size the harvest channel.**

$$
\frac{42.5-61.7}{61.7}\times 100 \approx -31\%
$$

*Why:* a percentage against a baseline shows this was a severe loss for one large seller.

**Step 2: Check the world cushion.**  
A 5% world shortfall with sizeable stocks is serious, but it is not the world running out. *Why:* a local disaster and a global one need different explanations.

**Step 3: Test the policy channel.**  
Wheat contract prices for buyers such as Egypt jumped right after the ban was announced. *Why:* this passes the timing and response tests. The ban turned Russia's crop loss into a sharper loss for foreign buyers. [ssec.wisc.edu](https://www.ssec.wisc.edu/~jasono/papers/hunt_wace_2021.pdf)

**Step 4: Avoid counting grain twice.**  
Forecast Russian exports fell from 18.5 million tonnes to 3 million. That drop reflects drought *and* ban together. *Why:* the drought alone would have cut exports by some unknown amount, so the two effects cannot simply be added. [bakingbusiness](https://www.bakingbusiness.com/articles/42176-supply-shocks-and-trade-upheaval-roil-wheat-markets)

**Step 5: Check the other channels.**  
There was no major blockade, and no fertilizer shock that explains the failed crop.

**Graded verdict** [Inference]:

1. **Harvest failure**, the trigger.
2. **Export policy**, a strong amplifier.
3. **Transport and input price**, little evidence that either drove this jump.

#### Faded example: 2022

Russia invaded Ukraine in February 2022. The evidence cards:

- **Card A (baseline):** before the war, food prices were already at 10-year highs. [rappler](https://www.rappler.com/business/united-nations-fao-food-price-index-march-2022/)
- **Card B (route):** Ukraine's grain exports fell from over 6 million tonnes a month to 1.5–2 million. A deal signed on 22 July allowed exports from three Black Sea ports, and wheat prices fell 15% that month, largely on the news. [Al Jazeera](https://www.aljazeera.com/economy/2022/6/18/explainer-how-did-russia-ukraine-war-trigger-a-food-crisis)[search.oecd.org](https://search.oecd.org/agriculture/ministerial/documents/The%20Impacts%20and%20Policy%20Implications%20of%20Russias%20Aggression%20against%20Ukraine%20on%20Agricultural%20Markets.pdf)
- **Card C (harvest):** Ukraine's 2022 wheat crop was far smaller, but Russia's was very large and the world total held up at about a record.
- **Card D (policy):** India banned wheat exports in May, and world wheat prices rose on the announcement. [ec.europa.eu](https://knowledge4policy.ec.europa.eu/publication/june-2022-food-price-monitoring-analysis-fpma-bulletin_en)
- **Card E (input):** natural gas and fertilizer prices had risen sharply from mid-2021. World fertilizer use then slipped from 200 million tonnes to 192 million in 2022-23. [fas.usda.gov](https://www.fas.usda.gov/sites/default/files/2022-04/22%2004%2006%20Food%20Prices%20and%20Food%20Security_1.pdf)[ifpri](https://www.ifpri.org/?p=146036)

Done for you:

| Channel | Verdict for the early-2022 wheat jump | Reason |
| --- | --- | --- |
| Blocked route | Strong | Passes timing, size and response tests |
| Harvest failure | Weak at world level | World crop held up (Card C) |

> [!question] Your step  
> Grade the **policy** and **input** channels, then rank all four. Also say why the July price fall does not prove the port deal caused *all* of it.

> [!check]- Answer & Why  
> **Policy: moderate.** The price rose on India's announcement, so timing and response fit. It came in May, after the first surge, so it cannot have started the jump.
>
> **Input: weak for the early-2022 jump, real as a cost pressure.** Fertilizer rose before the war, but world use fell only about 4% (8 ÷ 200). That is a modest cut, and it does not show a matching fall in harvest. Farmers also faced high crop prices, which made fertilizer still worth buying for many.
>
> **Ranking** [Inference]: blocked route, then policy, then input and world harvest failure as smaller contributors. The order of the last two is uncertain.
>
> **July:** other things changed at the same time. Northern harvests were arriving and Russia expected a very large crop. The deal is a good explanation for part of the fall, not proof of all of it.
>
> **Baseline:** prices were already rising, so the war should not be given credit for the whole climb.

#### Misconception repair: "All food price spikes have the same cause"

|  | 2010 | 2022 |
| --- | --- | --- |
| Starting trigger of the sharp jump | Drought | War closing ports |
| Was the main exporter's grain grown? | Much of it was not | Large stocks existed but were stuck |
| Role of export limits | Strong amplifier | Added pressure |
| Role of fertilizer | Minor | Background cost; harvest effect limited or uncertain |

Both years show rising prices, but the repairs differ. Reopening a port cannot refill a drought-hit field, and rain cannot unblock a port.

A related error is to assume that every food shortage is a growing failure. Grain can exist while people cannot get it or afford it. The reverse shortcut is also wrong: 2010 began with a real crop loss. **Check both production and access.**

#### Two tempting fixes to audit

- **"Use less fertilizer and the footprint falls."** Not automatically. If yield drops and demand stays the same, extra land may be farmed elsewhere. Count total footprint, including that displaced production.
- **"Grow everything locally."** This can shorten shipping links, but it ties supply to local weather. It also does not guarantee lower emissions, because differences in how food is produced can outweigh distance.

#### A boundary condition: who actually gets hurt

A mild effect on the world total can hide severe local harm. The fertilizer shock hit small farmers hardest, especially in Africa. Buyers who depend on imports and cannot cut back much also suffer more from the same price rise. [ifpri](https://www.ifpri.org/blog/whos-afraid-high-fertilizer-prices/)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A blockade and a drought each remove 10 million tonnes from the world market. Why might prices ease much sooner after the blockade ends than after the rain returns?

> [!check]- Answer & Why  
> Blockaded grain may already be sitting in storage, so reopening the route releases it. This assumes it has not spoiled and the port still works. Rain creates no grain until another crop grows and is harvested. Stored grain elsewhere can soften either shortage.

> [!question] 2. A new crisis (invented)  
> World rice prices jump 40% in May. The facts:
>
> - The largest exporter's last harvest was normal.
> - In April it capped rice exports, and buyers began stockpiling.
> - A shipping strait used by a few small sellers closed for one week in March, and ships took another route.
> - Fertilizer prices doubled in May. Most of the current crop was already fertilized.
>
> Rank the four channels for the May jump. Name one piece of missing evidence that could change your answer.

> [!check]- Answer & Why
>
> 1. **Policy, with panic buying:** it comes just before the jump and involves the largest seller.
> 2. **Blocked route:** it was short, affected little trade and had a backup.
> 3. **Input price:** it comes too late to have shrunk the current crop. Watch it for the *next* harvest.
> 4. **Harvest failure:** the evidence points against it.
>
> The bottom two both have little support for May, so their order matters less than the reason for each.
>
> **Useful missing evidence:** how much the cap actually cut shipments, what the price was doing before April, stock levels, or whether another large exporter's crop failed.

### Retention Anchors

**Core primitives**

- **Harvest channel:** grain is not grown.
- **Transport channel:** grain cannot move.
- **Policy channel:** grain may not be sold abroad.
- **Input channel:** costly supplies may shrink a later crop.

**Causal edges**

- Drought → smaller harvest → less to ship.
- Closed route → stranded stock → less reaching buyers.
- High price or fear → export limits and hoarding → higher price.
- Costly fertilizer → *possibly* less applied → *possibly* smaller later harvest.

**Boundary conditions**

- Channels can act together, so their effects may overlap.
- Stocks and redundant routes can soften a shock.
- A high crop price can offset a high fertilizer price in the farmer's decision.
- Rank by timing, size, response and baseline. A news headline is not enough.

**Next Steps:** ch06.it06, *Food, feed or fuel: energy policy bids for grain*.
