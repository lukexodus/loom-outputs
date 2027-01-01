## Food, feed or fuel: energy policy bids for grain

### Advance Organizer

**Where you are.** You are studying why food prices jump. So far the causes have been bad harvests, blocked routes, export restrictions and panic buying. This unit adds a buyer that arrives by law: **the fuel tank**.

**What you need from before.**

- *The leak in the middle:* when crops are fed to animals, only part of their food energy and protein comes back as meat, milk or eggs.
- *Small shortfall, big jump:* when buyers can't easily cut back and the harvest is already fixed, price has to rise a lot to ration what is left.

**Problem solved.** Someone says, "Making fuel from crops won't touch the food supply." You will be able to test that with arithmetic.

> [!question] Entry Prediction  
> A government orders fuel sellers to use ethanol (an alcohol fuel) made from 100 million tonnes of grain each year. A minister says, "We have surplus grain and idle land, so food won't be affected."
>
> Commit to answers: (1) What happens to the grain price? (2) Is all 100 million tonnes lost to people and animals? (3) A few years later, where does the replacement come from?

> [!check]- Answer & Why
>
> 1. **It rises**, unless something else changes, because a new buyer competes for the same harvest.
> 2. **No.** Part of each tonne comes back as animal feed. The loss is still large.
> 3. **A mix:** people and animals consume less, farmers get more from each hectare, and more land is planted, possibly in another country. The sizes of these shares decide who pays.

### Concrete-to-Abstract Model

#### A case from 2026

Indonesia, the largest palm oil producer, moved in 2026 to require diesel fuel sold in the country to contain 50 per cent palm-based biodiesel. **Biodiesel** is a diesel substitute made from vegetable oil. [eastasiaforum](https://eastasiaforum.org/2026/10/07/indonesia-secures-its-fuel-supply-at-the-cost-of-its-food-and-forests/)

The UN's Food and Agriculture Organization (FAO) reported that in July 2026 its vegetable oil price index, an average of world oil prices, reached its highest level since June 2022. For palm oil it pointed to firm demand from Indonesia's biodiesel sector and higher crude oil prices. Two causes moved together, so the price rise cannot all be assigned to the rule. [fao](https://www.fao.org/newsroom/detail/fao-food-price-index-edges-up-amid-weather--energy-and-geopolitical-concerns/en)

#### Three new ideas

**1. Biofuel blending mandate:** a law requiring fuel sellers to mix a set share or amount of crop-based fuel into petrol or diesel. In the United States, the rule keeps 15 billion gallons of conventional biofuels, including corn ethanol for both 2026 and 2027 (a gallon is about 3.8 litres). [rfdtv](https://www.rfdtv.com/epa-finalizes-long-awaited-set-2-renewable-fuel-standards-promising-boost-for-biofuels-and-farm-economy?p=13)

**2. Demand that barely responds to price:** the amount bought stays nearly the same even when the price climbs. A mandate creates this kind of demand. Fuel sellers must comply whether grain is cheap or dear, so other buyers have to do more of the cutting back.

**3. Food-energy price link:** crop prices and oil prices pull on each other. When oil is dear, crop fuel is worth more, so fuel makers can pay more for crops. Dear energy also raises fertilizer cost, which you met earlier.

#### What happens to a tonne of grain

In a maize (corn) ethanol plant, yeast turns the starch into alcohol and carbon dioxide. Much of the protein, fibre and fat is left over as **distillers grains**, which animals can eat.

<!-- tapestry-visual:start id=ch06.it06.v1 -->
![Maize enters an ethanol plant and splits into fuel, carbon dioxide and a smaller pile of animal feed that goes back to cattle.](Attachments/ch06_it06_v1.jpg)
*Only the feed portion, roughly 0.3 tonne per tonne of maize, returns to the food system.*
<!-- tapestry-visual:end id=ch06.it06.v1 -->

Roughly a third of the weight comes back. This unit uses **0.3 tonne of feed per tonne of maize**, and assumes that it replaces 0.3 tonne of grain. That is a simplification, since distillers grains are richer in protein and poorer in starch than maize.

#### The structure

```mermaid
flowchart TD
    M["Blending mandate"] --> F["Grain bought for fuel"]
    O["Oil price rises"] -->|"fuel makers can pay more"| F
    O -->|"dearer fertilizer"| C["Next harvest costs more"]
    F --> G["Net gap for food and feed"]
    F --> B["Feed by-product"]
    B -->|"shrinks gap"| G
    G --> P["Grain price rises"]
    C --> P
    P --> R["People and animals get less"]
    P -->|"after a delay"| Y["Higher yields"]
    P -->|"after a delay"| A["More hectares, here or abroad"]
    Y --> N["Possible extra water use and nitrogen loss"]
    A --> H["Habitat and stored carbon given up"]
```

The rule that must always balance is a mass balance:

$$
\text{fuel grain} - \text{feed returned} = \text{reduced use} + \text{stock drawdown} + \text{extra harvest}
$$

"Reduced use" means less eaten by people or fed to animals. "Stock drawdown" means using up stored grain, which can only be done while it lasts.

#### How oil reaches grain

The most a fuel plant can pay for a tonne of maize without losing money is its revenue minus its running cost. Take these made-up figures: 400 litres of ethanol per tonne, 0.3 tonne of feed sold at $150 per tonne, and $80 running cost.

| Ethanol price per litre | Fuel revenue | + Feed revenue | − Running cost | Most it can pay for maize |
| --- | --- | --- | --- | --- |
| $0.50 | $200 | $45 | $80 | **$165 per tonne** |
| $0.70 | $280 | $45 | $80 | **$245 per tonne** |

Ethanol competes with petrol, so dearer oil tends to lift the ethanol price. Suppose maize costs $190:

- At $0.50, plants would lose money. The **mandate forces** the purchase, and the extra cost falls on fuel sellers and drivers.
- At $0.70, plants **want** to buy anyway. The mandate then changes little, and oil is doing the pulling.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the 100-million-tonne mandate

**Starting point (baseline).** The harvest is 1,000 million tonnes (Mt) at 4 tonnes per hectare, all going to food and feed. Stocks are already low. In this made-up market, food and feed buyers cut use by 1% for every 5% rise in price.

**Step 1: find the net gap.** *Why: counting the gross 100 Mt ignores the feed that returns.*

$$
100 - (0.3 \times 100) = 70 \text{ Mt}
$$

**Step 2: first year.** *Why separate it: the crop is already planted, so supply can't respond.* With no spare stocks, all 70 Mt comes out of use.

$$
\frac{70}{1000} = 7\% \text{ less use} \quad\Rightarrow\quad 7 \times 5 = 35\% \text{ higher price}
$$

**Step 3: later years.** *Why: a high expected price changes planting and input choices.* Assume farmers add 40 Mt, half through higher yields and half through more land.

| Where the 70 Mt comes from | Amount |
| --- | --- |
| Higher yields on existing land | 20 Mt |
| Newly planted land | 20 Mt |
| Reduced food and feed use | 30 Mt |
| **Total** | **70 Mt** |

**Step 4: turn this into land and price.**

- New land is $20 \div 4 = 5$ million hectares, assuming it yields as well as old land. Poorer land would require more hectares.
- Reduced use is $30 \div 1000 = 3\%$, so the price stays about $3 \times 5 = 15\%$ above the baseline.

**Step 5: read the result.** *Why: a small land figure can hide a cost paid elsewhere.* Only 5 million hectares are new, but people and animals still go without 30 Mt a year. The harvest grew, yet some households can afford less food. That is a problem of **access**, not a failed harvest.

**What a lean year adds.** If a later drought removes some grain, the 100 Mt fuel requirement does not shrink. Food and feed buyers absorb the whole loss, so the price jumps further than it would if fuel makers could also cut back.

#### Your turn: faded example

> [!question] Complete the missing steps  
> The harvest is 500 Mt at 5 t/ha, with low stocks. A mandate takes 40 Mt of maize. Buyers cut use by 1% for every **4%** price rise.
>
> - Step 1, given: feed returned is $0.3 \times 40 = 12$ Mt.
> - Step 2: find the net gap and the first-year price rise.
> - Step 3, given: later, farmers add 18 Mt, with 8 Mt from yield and 10 Mt from new land.
> - Step 4: find the new hectares, the remaining cut in use, and the later price rise.

> [!check]- Answer & Why
>
> - **Net gap:** $40 - 12 = 28$ Mt, because only the feed portion returns.
> - **First year:** $28 / 500 = 5.6\%$ less use, so the price rises $5.6 \times 4 = 22.4\%$. The harvest can't yet respond.
> - **New land:** $10 / 5 = 2$ million hectares. The 8 Mt from higher yields needs no new area, though it may need more water or fertilizer.
> - **Remaining cut:** $28 - 18 = 10$ Mt, which is 2% of 500.
> - **Later price:** $2 \times 4 = 8\%$ above baseline. Extra supply eases the price but does not erase the rise.

#### Misconception repair: "Biofuel crops use only spare land and surplus grain"

**Why it sounds right:** a country may really have grain left over and fields not being planted.

**Why it fails:**

- **"Surplus" grain usually has a destination.** It may be exported to countries that rely on it, or held in stock as a buffer against the next bad harvest.
- **"Spare" land is not empty.** It may store carbon or shelter wildlife, and ploughing it gives those up.
- **Price carries the effect elsewhere.** Even if one plant's maize comes from old fields, higher prices can push other crops, and their displaced production, onto new land.

**Evidence and its limits.** About a third of all corn grown in the United States has been going to ethanol (a 2022 estimate). A 2022 study estimated that the US mandate increased corn prices by 30% and the prices of other crops by 20%, and expanded total cropland by 2.1 Mha (2.4%) (Mha means million hectares). Other researchers dispute it, arguing that a flawed corn price analysis and other limits inflate its land-use results. The direction of the pressure follows from the mechanism; its size is still argued over. [biology.wisc.edu](https://turnerlab.biology.wisc.edu/wp-content/uploads/sites/1192/2023/09/Environmental-outcomes-of-the-US-Renewable-Fuel-Standard.pdf)

**When a claim like this can be partly true.** Fuel made from genuine waste, such as used cooking oil with no other use, competes far less with food. Check what the waste was doing before. Crop leftovers taken from a field, for example, may have been protecting the soil from erosion.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A mandate is unchanged for two years. In year two, oil prices soar and maize prices climb. Would suspending the mandate certainly bring maize prices down? Explain.

> [!check]- Answer & Why  
> **Not certainly.** If dear oil lets fuel plants pay more than the market price of maize, they will keep buying without being ordered to. The mandate matters most when it forces more purchases than fuel makers would choose.
>
> A real dispute shows this. In the 2012 US drought, the environmental regulator refused to waive the rule, judging that a waiver would have little or no impact that season. A later study argued instead that relaxing the mandate could have countered the drought's effect on price. Stored compliance credits (from blending extra in earlier years), plant economics and timing all affect the answer.

> [!question] 2. Apply it to a new claim  
> A country will make ethanol from 6 Mt of wheat a year. Each tonne returns 0.3 tonne of feed. It exports 8 Mt of wheat a year. The minister says, "We are only using surplus, so nobody loses food and no new land is needed."
>
> Evaluate the claim. Then estimate the new land if half the net gap is eventually grown abroad on land yielding 3 t/ha.

> [!check]- Answer & Why
>
> - **Net removal:** $6 - (0.3 \times 6) = 4.2$ Mt. This assumes the feed replaces an equal weight of grain.
> - **"Surplus":** those exports were someone's supply. Unless others fill the gap at once, the world price rises and buyers who depend on imports get less.
> - **New land:** half of 4.2 is 2.1 Mt, and $2.1 / 3 = 0.7$ million hectares.
> - **Verdict:** "only surplus" does not show that food is unaffected, and "no new land" is unsupported.
> - **Missing evidence:** stock levels, how much other growers raise yield or area, which land they use, and whether oil prices would make the plants run without the rule.

### Retention Anchors

**Core ideas**

- **Blending mandate:** a legal requirement to put crop-based fuel into transport fuel.
- **Demand that barely responds to price:** the purchase continues even when the crop gets expensive.
- **Food-energy price link:** oil affects crops through fuel demand and through fertilizer cost.

**Causal chain**

- Fuel grain minus returned feed gives the net gap.
- The gap raises price. Price then leads to less use, higher yields, more land, or a mix.
- Dearer oil raises what fuel plants can pay for crops.

**Boundary conditions**

- A mandate bites hardest when fuel makers would otherwise buy less.
- Low stocks and a fixed harvest make the price jump larger.
- By-products reduce the loss but don't cancel it. Count only feed that actually returns.
- Little new land at home does not mean little effect: check eaters and land abroad.
