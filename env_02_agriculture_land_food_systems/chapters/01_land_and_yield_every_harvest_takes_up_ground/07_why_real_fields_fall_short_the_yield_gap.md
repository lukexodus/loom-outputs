## Why real fields fall short: the yield gap

### Advance Organizer

You already know that **land needed = demand ÷ yield**, and that an extra harvest can come from more fields or from more per field.

This unit asks the next question: **how much more could each field give, and what is stopping it?**

This matters when food prices spike. Someone usually says, "Our farms harvest far less than they could, so hand out fertilizer and the shortage ends." **Fertilizer** means nutrients that farmers add to the soil to feed the crop. To judge that claim, you need to separate what a field *could* give from what it *does* give, and then find what is in the way.

> [!question] Entry Prediction  
> Grain prices have jumped. In one district, farmers harvest **2 tonnes per hectare (t/ha)** of maize. A nearby research station, with the same rain and much the same soil, harvests **7 t/ha**.
>
> A minister proposes giving every farm several times more fertilizer. What do you expect?
>
> - **A.** Harvests rise to about 7 t/ha.
> - **B.** Harvests rise on some farms, by varying amounts, with less gain from each extra bag.
> - **C.** Nothing changes, because farmers can't match a research station.
>
> Choose one and write down your reason.

> [!check]- Answer & Why  
> **B** is the best expectation. The difference between 2 and 7 shows that something is holding the farms back. It does not show that the something is fertilizer. It could be water at a critical time, a problem in the soil, weeds, or late planting. Where nutrients are the main shortage, fertilizer helps a lot at first and then less and less. **C** goes too far, because many limits can be eased.

### Intuition to Formalism (Concreteness Fading)

#### The concrete scene

Picture two maize fields a short walk apart. Both are **rain-fed**, meaning only rain waters them.

At the research station, the crop gets a well-suited **variety** (a bred type of the crop), is planted on time, has all the nutrients it can use, and is kept nearly free of weeds, pests and disease. It harvests 7 t/ha.

The farm next door harvests 2 t/ha. Same sky, very different harvest.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 170" role="img" aria-label="Bar showing actual yield of 2 tonnes per hectare, potential yield of 7, and the gap of 5 between them">  
<title>(svg_diagram) Yield gap for the rain-fed maize example</title>  
<rect x="0" y="0" width="540" height="170" fill="`#ffffff`" />  
<text x="480" y="30" font-size="13" text-anchor="end" fill="`#111111`">Potential yield: 7.0 t/ha</text>  
<rect x="60" y="45" width="120" height="44" fill="`#2e6b3a`" />  
<rect x="180" y="45" width="300" height="44" fill="`#fbe3b0`" stroke="`#9a6a00`" stroke-width="1.5" />  
<text x="120" y="72" font-size="13" text-anchor="middle" fill="`#ffffff`">Actual: 2.0</text>  
<text x="288" y="72" font-size="13" text-anchor="middle" fill="`#111111`">Yield gap: 5.0</text>  
<line x1="396" y1="40" x2="396" y2="112" stroke="`#111111`" stroke-width="1.5" stroke-dasharray="5 4" />  
<text x="396" y="130" font-size="12" text-anchor="middle" fill="`#111111`">Practical ceiling, about 80%: 5.6</text>  
<line x1="480" y1="40" x2="480" y2="95" stroke="`#111111`" stroke-width="2" />  
<text x="60" y="108" font-size="12" text-anchor="middle" fill="`#111111`">0</text>  
<text x="180" y="108" font-size="12" text-anchor="middle" fill="`#111111`">2</text>  
<text x="270" y="158" font-size="12" text-anchor="middle" fill="`#111111`">Yield in tonnes per hectare</text>  
</svg>

#### The general rule

- **Potential yield** is the yield a well-suited crop variety could give in a particular place with excellent management: nutrients not running short, and weeds, pests and disease controlled. Sunlight, temperature and the variety set this ceiling. For a rain-fed field, the local rainfall limits it too.
- **Actual yield** is what farmers really harvest. It is best averaged over several seasons and many farms, because one season can mislead.
- **Yield gap** is the difference between them.

$$
\text{Yield gap} = \text{Potential yield} - \text{Actual yield}
$$

Potential yield is an **estimate**, built from well-run test fields, computer models of crop growth, or the best local farms. Always ask, "Potential under what conditions?"

The key idea is this: **a gap tells you that something is limiting the crop. It does not tell you what.**

### First-Principles Mechanism & Misconceptions

#### Why a gap exists: the bottleneck

Recall that a **bottleneck** is the part that limits the output of a whole system. A crop needs several things at once. If one is badly short, adding more of the others achieves little.

Your three main suspects are:

1. **Water:** too little, especially at the wrong moment.
2. **Nutrients:** for example nitrogen (needed to build protein) or phosphorus (needed for roots and energy use).
3. **Soil condition:** for example soil that is too acidic or salty, or has a hard layer that roots struggle to get through.

Check other suspects too: weeds, pests, disease, poor seed and late planting.

<!-- tapestry-visual:start id=ch01.it07.v1 -->
![Barrel with uneven staves. Liquid reaches only the shortest stave, labeled nitrogen, leaving a gap below the full-height rim.](Attachments/ch01_it07_v1.jpg)
*The shortest stave sets the level. Raising a taller stave does not raise the water.*
<!-- tapestry-visual:end id=ch01.it07.v1 -->

In this analogy, each **stave** (upright plank) is one thing the crop needs. The liquid level is the actual yield, and the full barrel is the potential yield. The liquid stands for harvest here, not for water in the field.

**Where the analogy breaks:** barrel staves act independently, but field limits interact. Fixing one can make another pay off more, and two partial shortages can hold a crop back together.

#### Worked example: diagnosing the maize gap

All numbers here are invented for illustration.

**Step 1. Pick the matching ceiling.** The farm is rain-fed, so use the rain-fed potential of 7 t/ha. An irrigated station (one where people add water) might reach 11 t/ha, but that would mix a water difference into the comparison.

**Step 2. Measure the gap.**

$$
7 - 2 = 5 \text{ t/ha}
$$

That is $5 \div 7 \approx 71\%$ of potential.

**Step 3. Set a realistic target.** Farm averages tend to level off around 80% of potential, because the last portion is costly and needs near-perfect management. Here that is about 5.6 t/ha. Treat this as a rule of thumb.

**Step 4. Test the suspects.** Mark out small **plots** (pieces of the field) and change things in a controlled way, keeping everything else the same.

| Plot | What changed | Harvest (t/ha) | Gain over usual |
| --- | --- | --- | --- |
| A | Nothing (usual practice) | 2.0 | baseline |
| B | 40 kg/ha of nitrogen | 3.6 | +1.6 |
| C | Extra water | 2.2 | +0.2 |
| D | Lime (ground limestone, reduces acidity) | 2.1 | +0.1 |
| E | Nitrogen and extra water | 4.4 | +2.4 |

Nitrogen is the **first bottleneck**. Water alone does little. Once nitrogen is supplied, water matters more: together they add 2.4, which exceeds $1.6 + 0.2 = 1.8$. The bottleneck has started to move.

One season's test is a clue, not proof. Repeat it across farms and years.

#### Predict, refute, repair: "Just add more inputs"

An **input** is anything a farmer puts into production, such as seed, fertilizer, water or work.

> [!question] Predict  
> Nitrogen worked. A farmer now adds it in steps of 40 kg/ha, up to 160 kg/ha. Will each step add the same amount of grain? Will the field reach 7 t/ha?

> [!check]- Answer & Why  
> No to both. The gains shrink (diminishing returns), and the harvest levels off below 7 because something other than nitrogen becomes limiting. The table below shows this.

**Refute.** Grain sells for $200 per tonne. Nitrogen costs $1.50 per kg, so each 40 kg step costs $60.

| Nitrogen (kg/ha) | Yield (t/ha) | Extra grain from step | Extra revenue | Extra margin after $60 |
| --- | --- | --- | --- | --- |
| 0 | 2.0 | none | none | none |
| 40 | 3.6 | 1.6 | $320 | +$260 |
| 80 | 4.6 | 1.0 | $200 | +$140 |
| 120 | 5.1 | 0.5 | $100 | +$40 |
| 160 | 5.2 | 0.1 | $20 | −$40 |

The last step loses money. Leftover nitrogen can also wash into rivers or escape as gases, including one that warms the climate.

**Repair.** More of an input helps only while that input is limiting and the extra harvest is worth more than its cost. Among these choices, the farmer does best at 120 kg/ha, with 5.1 t/ha (about 73% of potential). This ignores spreading costs and the risk of a dry year, which could lower the best amount.

**Record yields** are a different thing again. They usually come from exceptional fields, seasons and management. They are not a target that every farm can buy its way to.

#### Why hasn't the farmer fixed it already?

Finding that nitrogen is short does not explain **why** it is short. The farmer may lack cash, credit or a road to a supplier, or may fear losing the money in a dry year. One common trap is a reinforcing loop:

```mermaid
flowchart LR
    A["Low actual yield"] --> B["Little grain to sell"]
    B --> C["Little cash at planting"]
    C --> D["Little fertilizer used"]
    D --> A
    S["Fertilizer subsidy"] -->|"eases cash limit"| D
    T["Late delivery (delay)"] -.->|"weakens benefit"| S
```

A **subsidy** (government money that lowers the price) can help break this loop. It works poorly if fertilizer arrives too late for the crop to use it well, or if nitrogen was never the bottleneck.

#### Does lower input mean lower harm?

> [!question] Predict  
> A region needs 1,000 tonnes of grain. Which system does less total harm?
>
| System | Yield (t/ha) | Harm per hectare (invented units) |
| --- | --- | --- |
| Lower-input | 2 | 6 |
| Higher-input | 5 | 10 |

> [!check]- Answer & Why  
> The higher-input system does less in this case.
>
> - Lower-input: $1000 \div 2 = 500$ ha, and $500 \times 6 = 3000$ units.
> - Higher-input: $1000 \div 5 = 200$ ha, and $200 \times 10 = 2000$ units.
>
> Lower harm **per hectare** is not automatically lower harm **per tonne** or in total. The result could reverse: at 20 units per hectare, the higher-input total would be 4,000. The 300 hectares saved help nature only if they are actually left or restored as habitat.

#### Two more shortcuts to distrust

**"Local food always has lower emissions."** Emissions here means climate-warming gases. Transport is only one source, and for many foods it is a small part of the total. A nearby farm may or may not have lower emissions per tonne once land, fertilizer and heating are counted.

**"A food crisis means farms grew too little."** Sometimes that is a major cause. But food can exist and still fail to reach people, or cost more than they can pay. During the 2007–08 price spike, restrictions on rice exports and rushed buying pushed rice prices up sharply without a comparably large fall in world rice production. Closing yield gaps takes seasons and would not by itself lift an export ban.

### Contrasting Cases

| Case | Situation | Reading | Next move |
| --- | --- | --- | --- |
| **Large gap** | Rain-fed maize: actual 2, potential 7 | Much room; something binds hard | Test water, nutrients, soil and other suspects |
| **Small gap** | Irrigated wheat: actual 8.5, potential 10 | Already at 85%; little room | Look for savings in inputs, or better varieties |
| **Non-example: change over time** | Harvest falls from 5 last year to 3 in a dry year | A drop from a baseline, not yet a gap | Estimate the potential under *this* year's rain |
| **Non-example: loss after harvest** | Rats eat 20% of stored grain | Food lost before reaching buyers, not a yield gap | Improve storage |

#### Your turn: a partly worked case

> [!question] Faded Example  
> A rain-fed wheat farm harvests **3.6 t/ha**. The rain-fed potential is **6 t/ha**. Test plots give: usual 3.6, added nitrogen 3.7, extra water 3.7, lime 4.7.
>
> 1. Gap in t/ha and as a percentage of potential: ______
> 2. Gain from the usual yield to 80% of potential: ______
> 3. Leading suspect, and one further check: ______

> [!check]- Answer & Why
>
> 1. $6 - 3.6 = 2.4$ t/ha, and $2.4 \div 6 = 40\%$.
> 2. $0.8 \times 6 = 4.8$ t/ha, so the gain is $1.2$ t/ha, about a 33% rise.
> 3. **Soil acidity**, because lime added 1.1 t/ha while the other changes added only 0.1. Check by measuring soil acidity and repeating the test on more plots and seasons. The best fix differs from the maize farm, even though both have a gap.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Define the yield gap. Then explain why adding ever more fertilizer need not close it.

> [!check]- Answer & Why  
> The yield gap is potential yield minus actual yield under matching conditions. Fertilizer helps only where its nutrients are limiting. Extra gains shrink, another factor becomes the bottleneck, and at some point the added grain is worth less than the added fertilizer.

> [!question] 2. Discrimination  
> Which of these describes a yield gap?
>
> - (a) A farm gets 3 t/ha, while well-managed test fields with the same rain get 6.
> - (b) 15% of grain spoils on the way to market.
> - (c) A cool, dry region gets 3 t/ha, while a warm irrigated region holds a record of 15.

> [!check]- Answer & Why  
> Only **(a)**. It compares actual yield with a ceiling under matching conditions. (b) is a loss after harvest. (c) compares places with different sunlight, temperature and water, and uses a record in place of a local potential.

> [!question] 3. Novel transfer  
> Food prices are high. An official says: "Our rice farms get 3 t/ha and potential is 8, so free fertilizer will more than double the harvest and end the crisis." What would you check?

> [!check]- Answer & Why
>
> - **Ceiling:** Does 8 t/ha match these farms' water supply and climate?
> - **Size of the claim:** More than doubling means over 6 t/ha. A rough practical ceiling is $0.8 \times 8 = 6.4$, so nearly every farm would have to perform extremely well.
> - **Bottleneck:** Do controlled tests show that nutrients are limiting, or is it water, soil, weeds or pests?
> - **Delivery and payoff:** Will fertilizer arrive on time, and is the extra grain worth more than its full cost, including what taxpayers pay?
> - **Crisis cause:** Are prices high because of low production, or because of trade limits, transport problems or low incomes?
>
> The gap shows possible room to grow. It does not show that this policy will deliver it.

> [!question] 4. Spiral link: delays, bottlenecks and land  
> Subsidized fertilizer arrives six weeks after planting and harvests barely change. An adviser concludes that nitrogen was never the bottleneck. Is that justified? If a later, well-run program raised yield from 3 to 4.5 t/ha, what would happen to the land needed for the same demand?

> [!check]- Answer & Why  
> The conclusion is **not justified**. The delay is a competing explanation: nitrogen may have been limiting but arrived too late to do much good. Test with timely application on comparison plots.
>
> Land needed is demand ÷ yield. The new area is $3 \div 4.5 = \frac{2}{3}$ of the old one, so it falls by one third. This does not guarantee that the freed land becomes habitat, since higher profits could encourage farmers to keep or expand it.

### Retention Anchors

**Primitives**

- **Potential yield:** the local ceiling under excellent management, with the water condition stated.
- **Actual yield:** what farmers really harvest.
- **Yield gap:** potential minus actual.

**Causal edges**

- A gap → something is limiting → test water, nutrients, soil and other suspects.
- Easing one bottleneck → another can become limiting.
- More input → shrinking gains → eventually the extra cost exceeds the extra revenue.
- Low yield → little cash → few inputs → low yield (a reinforcing loop).

**Refuted shortcuts**

- "Any farm can reach record yields with more inputs." Limits, conditions and costs differ.
- "Lower input means a smaller footprint." Compare per tonne and in total, including land.
- "Local always means lower emissions." Count more than distance.
- "Shortage always means too little was grown." Check access, trade and prices too.

**Up next:** water as a suspect, and why one crop can wilt before another under the same rain.
