## The local tomato: when food miles matter and when they do not

### Advance Organizer

**Where you are:** Chapter 5 is about counting the whole system behind a farming claim. Here you test a popular one: "buy local to cut emissions."

**What you already have:** In "Drawing the box: from fertilizer plant to fork", you put every life-cycle stage inside one system boundary and added them in CO2-equivalent (warming gases expressed as the amount of CO2 with the same warming effect).

**Problem solved:** Given a nearby and a distant supply of the same food, you can say which has lower emissions and which stage decides it. **Food miles** means the distance food travels to reach you.

> [!question] Entry Prediction  
> It is winter. Your town market can get tomatoes from a fuel-heated greenhouse 50 km away, or from an open field 3,000 km away by chilled truck. Which causes fewer emissions per kilogram? Name the one stage you think decides it.

> [!check]- Answer & Why  
> Usually **the distant field**, by truck. Keeping a greenhouse warm in winter burns a lot of energy, while the sunny field gets its warmth free. The long drive adds emissions, but typically fewer than the heating does. This can change with the heat source or the way the food travels.

### Concrete-to-Abstract Model

#### Concrete: two routes to one market

Follow one kilogram along each route in the picture. At the greenhouse, fuel is burned before the tomato ever moves. In the distant field, sunlight does the heating, but a chilled truck must then burn fuel for far longer.

<!-- tapestry-visual:start id=ch05.it03.v1 -->
![Upper route: a winter greenhouse warmed by a fuel boiler, followed by a short truck trip to market. Lower route: a sunny open field far away, followed by a long chilled truck journey to the same market.](Attachments/ch05_it03_v1.webp)
*Same tomato, two routes: count the energy at every step, not only the length of the road.*
<!-- tapestry-visual:end id=ch05.it03.v1 -->

#### The new tool: emissions per tonne-kilometre

A **tonne-kilometre** is one tonne of goods moved one kilometre. Each way of moving goods has its own emissions rate per tonne-kilometre:

| Transport mode | kg CO2e per tonne-km, unchilled | Chilled |
| --- | --- | --- |
| Ship | 0.01 | 0.02 |
| Rail | 0.05 | 0.06 |
| Road | 0.2 | 0.2 to 0.66 |
| Air | 1.13 | 1.13 |

These are published freight emission factors compiled by Our World in Data. Per tonne-kilometre, air emits about 50 times as much as sea. So "how far?" is only half the question. The other half is "how did it travel?" [ourworldindata](https://ourworldindata.org/food-transport-by-mode)

#### Representational: add the stages

```mermaid
flowchart LR
    G["Growing<br/>depends on place and method"] --> P["Packing and storage"]
    P --> T["Transport<br/>distance × mode rate"]
    T --> E["Total per kg of food<br/>at the market"]
```

#### Abstract: the rule that stays true

$$
E = G + P + \frac{d \times f}{1000}
$$

- $E$: total kg CO2e per kg of food
- $G$: growing emissions per kg
- $P$: packing and storage emissions per kg
- $d$: distance in km
- $f$: transport rate in kg CO2e per tonne-km

Unit check: $d \times f$ gives kg CO2e per tonne of food. Dividing by 1,000 kg per tonne gives kg CO2e per kg.

**The invariant:** the nearby supply is lower only if whatever it loses in growing and packing is smaller than what it saves in transport.

**Production-stage differences between places** are the gaps in $G + P$. Heating is a large one. Others include yield, energy for pumping irrigation water, nitrogen use and any land newly cleared.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the winter tomato

The figures below are rounded teaching values, in kg CO2e per kg. For scale, one UK summary puts the average at about 2.9 for heated-greenhouse tomatoes and 0.5 for unheated ones. [ukcric](https://www.ukcric.com/media/qo1h3dxf/littlebookoflowcarboneatinginthecity.pdf)

| Stage | Near, heated (50 km) | Far, open field (3,000 km) |
| --- | --- | --- |
| Heating | 2.6 | 0 |
| Other growing | 0.3 | 0.3 |
| Packing and storage | 0.1 | 0.1 |
| Chilled road, $f = 0.2$ | 0.01 | 0.6 |
| **Total** | **3.01** | **1.0** |

1. **Fix the comparison.** Use the same food, season, unit (1 kg) and end point (the market). Otherwise the totals answer different questions.
2. **List the growing stages.** Heating appears on one side only, so it is a likely deciding stage.
3. **Compute transport.** Near: $50 \times 0.2 / 1000 = 0.01$. Far: $3000 \times 0.2 / 1000 = 0.6$.
4. **Add and explain.** The far supply is lower because it avoids 2.6 of heating at a cost of 0.59 in extra transport.
5. **Stress-test the uncertain number.** At the high chilled-road rate of 0.66, the far total becomes $0.4 + 1.98 = 2.38$. It is still lower, but by much less.

#### Air freight flips it

Put the same distant tomatoes on a plane: $3000 \times 1.13 / 1000 = 3.39$. The far total becomes $0.4 + 3.39 = 3.79$, so the heated greenhouse now wins.

You can also find the **break-even distance**, where the two totals are equal:

$$
0.4 + \frac{d \times 1.13}{1000} = 3.01 \quad\Rightarrow\quad d \approx 2{,}310 \text{ km}
$$

By air, any distance beyond about 2,300 km favors this greenhouse. By chilled road at 0.2, the break-even is about 13,000 km.

Air carries only about 0.16% of food miles, but it matters a great deal for the foods that use it. These tend to be highly perishable ones that would spoil on a slower ship. [archive.ourworldindata.org](https://archive.ourworldindata.org/20261211-155537/food-transport-by-mode.html)[archive.ourworldindata.org](https://archive.ourworldindata.org/20261102-112946/food-transport-by-mode.html)

#### A real study to check the logic

A study of tomatoes sold in Vienna compared a heated glasshouse 6 km away with unheated plastic greenhouses in Spain, 2,683 km away. These are its stage figures, grouped and rounded: [d-nb](https://d-nb.info/1196957614/34)

| Stage (kg CO2e per kg) | Austrian, heated | Spanish, unheated |
| --- | --- | --- |
| Heating | 0.85 | 0 |
| Other growing | 0.45 | 0.29 |
| Packing and storage | 0.07 | 0.07 |
| Transport | 0.01 | 0.39 |
| **Sum of rows** | **about 1.38** | **about 0.75** |

Transport was more than half of the Spanish total, yet Spain still came out lower. The paper's printed totals do not exactly match these sums (Spain appears as both 0.68 and 0.76), but the ranking is the same either way.

#### Your turn: the summer tomato

> [!question] Faded step  
> It is now summer. A local **open field** 40 km away and the distant open field 3,000 km away both have growing plus packing emissions of 0.4 kg CO2e per kg. Both use chilled road at $f = 0.2$. Compute both totals, say which is lower, and name the deciding stage.

> [!check]- Answer & Why  
> Local: $0.4 + 40 \times 0.2 / 1000 = 0.408$.  
> Distant: $0.4 + 3000 \times 0.2 / 1000 = 1.0$.
>
> **Local is lower**, by about 0.59 kg per kg. Growing and packing are equal, so they cancel and **transport decides**. The distant total is about 2.5 times the local one.

#### Repairing two misconceptions

| Claim | Why it fails | Better version |
| --- | --- | --- |
| "Local food always reduces emissions." | A small transport saving can be swamped by heating. | Local tends to win when growing and packing are similar or better nearby. |
| "Transport never matters." | It decided the summer case, and air reversed the winter case. | Transport matters most when distance is long, the mode is emissions-heavy, or growing emissions are low. |

A related point from "Who can reach what": lower emissions do not mean a more secure supply. A long route may pass through chokepoints, and a nearby grower can provide a redundant route. Judge that as a separate metric.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A friend says, "50 km has to beat 3,000 km. It is 60 times closer." Explain in two or three sentences why this reasoning can fail.

> [!check]- Answer & Why  
> Distance affects only the transport stage. The total also includes growing and packing, which can differ greatly between places, as when one needs heating. Being 60 times closer makes transport 60 times smaller only if the mode and its rate are the same, and it does not shrink the other stages at all.

> [!question] 2. New case: asparagus  
> A shop can buy asparagus from a local open field 30 km away (growing plus packing 0.6 kg CO2e per kg; chilled road, $f = 0.2$) or from a field 8,000 km away (growing plus packing 0.5), flown in ($f = 1.13$). Which is lower and why? Then suppose the distant crop could survive a chilled ship ($f = 0.02$) over the same distance. What changes?

> [!check]- Answer & Why  
> **By air:** local is $0.6 + 0.006 = 0.606$. Distant is $0.5 + 9.04 = 9.54$. Local is far lower because flying costs vastly more than the 0.1 the distant field saves in growing and packing.
>
> **By ship:** distant is $0.5 + 0.16 = 0.66$. Local is still slightly lower, but the gap is only about 0.05. A modest error in either growing figure could reverse it, so call these two **about equal** on emissions. The food and distance are unchanged; the mode changed the conclusion.

### Retention Anchors

**Core primitives**

- **Tonne-kilometre:** one tonne moved one kilometre.
- **Total per kg:** $E = G + P + d \times f / 1000$.
- **Mode rates, lowest to highest:** ship, rail, road, air.

**Causal edges**

- Winter heating with fuel → higher growing emissions → a distant unheated supply can win.
- Air freight → high transport emissions → a distant supply can lose badly.
- Similar growing and packing → transport decides → nearer tends to win, for the same mode.

**Boundary conditions**

- The heat source matters. The Vienna study estimated that available technologies could roughly halve heated-glasshouse emissions. [d-nb](https://d-nb.info/1196957614/34)
- Season matters: the same local farm can win in summer and lose in winter.
- The shopper's own trip and home waste sit outside this market-gate boundary. Add them if the claim covers them.
- CO2e is one metric. It does not tell you whether a field is drawing down an aquifer or whether a supply route is reliable.
