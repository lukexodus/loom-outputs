## Bread from air: fertilizer and its energy bill

### Advance Organizer

**Where you are:** Chapter 3 of 9, *Nitrogen: The Shortest Stave*.

**What you already have:**

- **Margin** is what remains when you subtract cost from revenue (the money from sales).
- A crop gets **nitrogen**, a building block of protein, from decaying organic matter, from bacteria on legume roots (beans, clover) and from added fertilizer.

**The problem this unit solves:** a headline says gas prices have jumped. Why should a wheat farmer care, and how much money is at stake per hectare?

> [!question] Entry Prediction  
> The price of natural gas (the fuel piped to stoves and power stations) **doubles**. Commit to an answer for each:
>
> 1. Does the cost of *making* nitrogen fertilizer stay about the same, rise by less than double, or more than double?
> 2. Could a farmer's margin fall by a *bigger* percentage than the fertilizer price rose?

> [!check]- Answer & Why
>
> 1. **It rises a lot, but by less than double.** Gas is most of the production cost, not all of it. If gas is 80% of the cost and only gas doubles, total cost rises 80%.
> 2. **Yes, it can.** Margin is often a thin leftover. A modest extra cost can remove a large share of that leftover.

---

### Concrete-to-Abstract Model

#### The concrete case: what is in the sack?

A farmer opens a sack of **urea**, a common white, grainy nitrogen fertilizer. By weight it is 46% nitrogen. That nitrogen came **from the air**.

Air is about 78% nitrogen, but it travels as pairs of atoms gripping each other very tightly. Most plants cannot pull them apart. Legume bacteria can, and the plant pays them in sugar. A factory can too, and it pays in fuel.

The factory's first product is **ammonia**: one nitrogen atom joined to three hydrogen atoms. The method is called **Haber-Bosch**. Nitrogen and hydrogen are forced together at about 400–500 °C and 150–300 times normal air pressure, over an iron-based material that speeds the reaction. Urea is then made from ammonia.

#### Where fossil fuel enters, twice

Air supplies the nitrogen, but the hydrogen has to come from somewhere. Usually the source is natural gas reacted with steam.

1. **As feedstock** (raw material that goes into the product): gas helps supply the hydrogen.
2. **As heat and power:** fuel is burned to drive the reactions and build the pressure.

```mermaid
flowchart LR
    A["Air"] -->|"nitrogen"| R["Haber-Bosch reactor<br/>high heat, high pressure"]
    G["Natural gas"] -->|"raw material"| H["Hydrogen plant"]
    S["Steam"] --> H
    G -->|"burned for heat and power"| H
    G -->|"burned for heat and power"| R
    H -->|"hydrogen"| R
    H --> C["Carbon leaves as carbon dioxide"]
    R --> N["Ammonia"]
    N --> U["Urea and other nitrogen fertilizers"]
    C -.->|"some reused"| U
```

Across the world's ammonia industry, about 40% of the energy goes in as raw material and the remainder mainly becomes heat. Natural gas is the source for a little over 70% of output, and coal for most of the rest. The sector accounts for roughly 2% of the world's final energy use. [iea +2](https://www.iea.org/reports/ammonia-technology-roadmap/executive-summary)

#### The invariant: energy price travels into fertilizer cost

Gas is measured here in **MMBtu** (million British thermal units), a unit for an amount of gas by the energy in it. A round teaching figure is **36 MMBtu of gas per tonne of ammonia**, counting both uses.

$$
\text{gas cost per tonne of ammonia} = 36 \times \text{gas price per MMBtu}
$$

Ammonia is about 82% nitrogen, so one tonne holds about 820 kg of nitrogen. A **change** in gas price therefore gives:

$$
\text{extra cost per kg of nitrogen} = \frac{36 \times \text{rise in gas price}}{820}
$$

Unit check: (MMBtu per tonne) × ($ per MMBtu) ÷ (kg per tonne) = $ per kg.

Because gas is such a large part of the bill, often estimated at 72–85% of ammonia production cost, this link is strong. The exact share shifts with the plant and with prices. [scribd](https://www.scribd.com/document/426855785/natural-gas-prices-pdf)

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: Europe, 2021 to 2022

One large European fertilizer maker, Yara, reported that its average gas cost went from $11.70 per MMBtu in 2021 to $31.80 in 2022. The gas prices are real. **All other numbers below are teaching assumptions.** [argusmedia](https://www.argusmedia.com/ja/news-and-insights/latest-market-news/2417820-yara-s-european-ammonia-output-at-65pc-capacity)

**Step 1. Cost of making a tonne of ammonia.** Assume other costs stay at $100, so that only gas changes.

|  | 2021 | 2022 |
| --- | --- | --- |
| Gas: 36 × price | $421 | $1,145 |
| Other costs | $100 | $100 |
| **Total per tonne** | **$521** | **$1,245** |
| **Per kg of nitrogen** (÷ 820) | **$0.64** | **$1.52** |

*Why:* separating gas from other costs shows which part moved. Gas rose 172%, and total cost rose 139%.

**Step 2. Price at the farm.** Assume the farmer paid $1.10 per kg of nitrogen before, and that the whole $0.88 rise is passed on. The new price is $1.98, a rise of 80%.

*Why:* the farm price also covers transport, the dealer and others. Those did not move here, so the percentage rise is smaller at the farm.

**Step 3. Margin per hectare.** The farm uses 150 kg of nitrogen, harvests 8 t and sells at $200 per tonne.

| Per hectare | Before | After |
| --- | --- | --- |
| Revenue: 8 × $200 | $1,600 | $1,600 |
| Nitrogen: 150 × price | $165 | $297 |
| All other costs | $1,200 | $1,200 |
| **Margin** | **$235** | **$103** |

*Why:* holding yield, crop price and fertilizer amount fixed isolates the effect of gas.

**Result:** nitrogen price up 80%, margin down 56%.

**Step 4. Check what else moved.** If the crop price also rose to $230, revenue would be $1,840 and margin $343, *higher* than before. A fertilizer spike alone does not tell you that farmers are losing money.

#### Faded example: you finish it

> [!question] Your turn  
> Gas rises from $5 to $15 per MMBtu. A farm uses 150 kg of nitrogen per hectare, harvests 6 t and sells at $220 per tonne. Nitrogen cost $0.90 per kg before. Other costs are $1,000 per hectare. Assume full pass-on and nothing else changes.
>
> **Done for you:** the extra production cost is $36 \times 10 = 360$ dollars per tonne of ammonia, or $360 \div 820 \approx 0.44$ dollars per kg of nitrogen.
>
> **You find:** (a) the new nitrogen price, (b) margin before and after, (c) the percentage change in margin.

> [!check]- Answer & Why  
> **(a)** $0.90 + $0.44 = **$1.34 per kg**. Add the rise to the old price, because the other parts of the price did not change.
>
> **(b)** Revenue is 6 × $220 = $1,320.  
> Before: $1,320 − $1,000 − (150 × $0.90 = $135) = **$185**.  
> After: $1,320 − $1,000 − (150 × $1.34 = $201) = **$119**.
>
> **(c)** (119 − 185) ÷ 185 ≈ **−36%**. The baseline is the old margin, not the old revenue or fertilizer bill.

#### Misconception repair: "Nitrogen fertilizer is mined from the ground"

**Why it sounds right:** two other major fertilizer nutrients, phosphorus and potassium, mostly *are* mined. Natural gas also comes from underground. And before factory ammonia spread in the 20th century, farmers did buy mined nitrate from Chile.

**What is true now:** the nitrogen in synthetic fertilizer comes from air. The gas pumped from underground supplies hydrogen and energy, **not nitrogen**.

**Why it matters:** if you picture a nitrogen mine, you will watch for mines running out. The better warning signs are the price and supply of gas (or coal), the ammonia plants, and the routes that carry their products.

#### Where the price link bends

```mermaid
flowchart TD
    G["Gas price jumps"] --> P["Cost of making ammonia rises"]
    P -->|"buyers will pay it"| F["Fertilizer price rises"]
    P -->|"cost above selling price"| X["Plant cuts output"]
    X -->|"less supply"| F
    T["Shipping route blocked"] -->|"less supply"| F
    F --> K["Farm cost per hectare rises"]
    K --> M["Margin squeezed"]
    C["Crop price rises"] --> M2["Margin relieved"]
    M2 --> M
```

- **Plants may stop instead of passing costs on.** If imports are cheaper, a local plant cannot charge enough. In 2022, an industry group reported that more than 70% of Europe's production capacity had been cut back. [agriland](https://www.agriland.ie/?p=853931)
- **Timing matters.** A farmer who bought and stored fertilizer before the jump feels it later.
- **Gas is not the only cause.** In 2026, conflict disrupted the Strait of Hormuz, a shipping chokepoint. Urea went from about $400 a tonne to above $850 in April, then dropped to $453 by June. Lost shipments and dearer gas can act together, so do not credit the whole rise to one of them. [wto](https://www.wto.org/english/blogs_e/data_blog_e/blog_dta_10jul26_451_e.htm)

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the chain  
> A friend says, "Gas is for heating. It has nothing to do with bread." Reply in two or three sentences.

> [!check]- Answer & Why  
> A good answer has these links: nitrogen fertilizer is made by joining nitrogen from **air** with hydrogen, usually obtained from **gas and steam**. Fuel also provides the heat and pressure. So dearer gas raises the cost of fertilizer, and therefore the cost of growing wheat.
>
> It should not claim that bread rises by the same percentage as gas. Gas cost is diluted by all the other costs between the gas field and the loaf.

> [!question] 2. A new crisis and a subsidy  
> Gas rises from $3 to $11 per MMBtu. A rice farmer uses 100 kg of nitrogen per hectare and had a margin of $80. The government offers to pay half of the extra fertilizer cost. Assume full pass-on and nothing else changes. Find the margin with and without the subsidy. Does the subsidy reduce the gas needed?

> [!check]- Answer & Why  
> Extra cost per kg: $36 \times 8 \div 820 \approx 0.35$ dollars. Per hectare: 100 × $0.35 = $35.
>
> - **Without subsidy:** $80 − $35 = **$45**, a fall of about 44%.
> - **With subsidy:** $80 − $17.50 = **$62.50**.
>
> **The subsidy does not reduce the gas needed per tonne of ammonia.** It moves half of the farmer's extra bill to whoever funds the government. It protects margin, and may keep fertilizer use higher than it would otherwise be.

> [!question] 3. Test a claim  
> "Our farm gets its nitrogen from clover instead of factory fertilizer. So gas prices cannot touch us, and our food must have a smaller total footprint." The clover takes up land and is not eaten. Which parts of the claim hold?

> [!check]- Answer & Why  
> **Partly holds:** the farm avoids the direct gas cost inside factory nitrogen. It may still feel gas or energy prices through fuel, electricity or bought goods, so "cannot touch us" is too strong.
>
> **Not shown:** "smaller total footprint." If land under clover means less food per hectare overall, meeting the same demand may need more land elsewhere, with habitat and stored carbon given up. Compare impact for the **same amount of food**. The answer could go either way, depending on yields and what the land would otherwise do.

---

### Retention Anchors

**Core primitives**

- **Haber-Bosch:** nitrogen from air + hydrogen → ammonia, using high heat and pressure.
- **Fossil fuel does two jobs:** hydrogen source (feedstock) and heat and power.
- **Rule of thumb:** extra $ per kg nitrogen ≈ 36 × rise in gas price ($ per MMBtu) ÷ 820, if the rise is fully passed on.

**Causal edges**

- Gas price ↑ → ammonia cost ↑ → fertilizer price ↑ → farm cost ↑ → margin ↓
- Gas price ↑ → some plants cut output → supply ↓ → fertilizer price ↑
- Margin is a leftover, so its percentage fall can exceed the percentage rise in fertilizer price.

**Boundary conditions**

- The size of the effect depends on pass-on, stored purchases, imports, the fuel the plant uses and crop prices.
- A fertilizer spike can also come from blocked trade routes.
- A local ammonia plant is not automatically protected: it still needs fuel at some price.
- A fertilizer price spike is not, by itself, proof of a food shortage. Check harvests, and whether food is reaching people at prices they can pay.

**Next:** *Each extra sack adds less* asks what those sacks of nitrogen actually buy in harvest.
