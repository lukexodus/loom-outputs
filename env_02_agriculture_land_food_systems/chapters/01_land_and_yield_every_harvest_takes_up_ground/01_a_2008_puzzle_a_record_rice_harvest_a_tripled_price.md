## A 2008 puzzle: a record rice harvest, a tripled price

*How to read the labels: sourced facts carry citations. **[Inference]** marks my own reasoning or arithmetic, and **[Unverified]** marks a figure I have not checked. Made-up teaching numbers are marked **invented**.*

### Advance Organizer

This chapter is about land and harvests, so it is tempting to assume that when food gets expensive, the fields failed. Test that assumption before asking how to grow more.

| You will learn to | Why it matters |
| --- | --- |
| Recognise a **price spike** | A sudden jump and a slow creep need different explanations |
| Separate **food grown** from **food reaching buyers** | A country can harvest plenty while a family goes short |
| Hold **competing explanations** side by side | The first believable story is not yet a tested one |

Two refreshers:

- **Percentage change** is (new − old) ÷ old, so always name the old value you compare against (the baseline).
- **Price** is money per unit, such as dollars per tonne. **Cost** is what the seller spends, and **margin** is price minus cost.

> [!question] Entry Prediction  
> The title says the world harvested a record amount of rice, and the price tripled. Can both be true? If you think so, write down one way it could happen and one fact you would check.

> [!check]- Answer & Why  
> Both are true. Many different stories could connect them, and you don't yet know which is right. Keep your written guess, because later you will state what evidence would count **against** it. A guess that no evidence could count against cannot be tested.

### Intuition to Formalism (Concreteness Fading)

#### Worked example 1: size both changes

The price here is for a common grade of Thai rice sold for export. It is milled rice, meaning the husk and bran have been removed.

- The price went from USD 335 per tonne in October 2007 to over USD 1,000 in April 2008. [webfs.oecd.org](https://webfs.oecd.org/TADWEB/agriculture/data/AMIS/Indicators/Sources/www.fao.org_docrep_013_i2107e_i2107e09.pdf)
- World milled rice production was about 428 million tonnes in 2007-08, against 420 million the year before. [ricetoday.irri.org](https://ricetoday.irri.org/?p=3145)

**Step 1, price.** $(1000 - 335) / 335 \approx 1.99$, a rise of about 199%.  
*Why:* "tripled" means the new price is about 3 times the old one, which is a rise of about 200%, not 300%.

**Step 2, harvest.** $(428 - 420) / 420 \approx 0.019$, a rise of about 1.9%.  
*Why:* "record" only says it beat every earlier year. It doesn't say by how much.

**Step 3, compare.** The harvest went **up** slightly while the price went up enormously. **[Inference]** A simple "less rice was grown worldwide" story cannot explain this.

A **price spike** is a large, fast rise above the recent normal level, often followed by a fall of at least part of the way. Both size and speed matter. This one partly reversed: by mid-December 2008 the Thai price had dropped more than 45 percent from its April-May records. [ers.usda.gov](https://ers.usda.gov/webdocs/outlooks/38489/13518_rcs09d01_1_.pdf?v=6970.5)

#### Worked example 2: a valley and a city (invented)

A valley grows rice. A nearby city grows none and buys from the valley.

|  | Normal season | This season |
| --- | --- | --- |
| Valley harvest | 100 t | 102 t (a record) |
| Sent to the city | 30 t | 10 t (valley leaders limit sales outward) |
| City traders add to their storerooms | 0 t | 4 t (waiting for a higher price) |
| **On sale to city households** | **30 t** | **6 t** |

**Step 1.** The harvest rose 2%. *Why check this first:* it shows whether the fields are the problem.

**Step 2.** Only 10 t arrived. *Why:* rice still in the valley cannot be bought in the city.

**Step 3.** Traders stored 4 t of the 10 t, leaving 6 t. *Why:* rice that exists in the city but is not offered for sale does not feed anyone yet.

**Step 4.** $(6 - 30)/30 = -0.80$. Rice on sale in the city fell by 80%, while the harvest rose by 2%.

This is the second idea: **food grown** and **food reaching buyers** are different quantities.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" role="img" aria-label="Path from harvest to buyer, showing four places where food can drop out">  
<title>(svg_diagram) Grown is not the same as reaching a buyer</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="30" y="15" width="300" height="44" rx="6" />  
<rect x="30" y="100" width="300" height="44" rx="6" />  
<rect x="30" y="185" width="300" height="44" rx="6" />  
<rect x="30" y="270" width="300" height="44" rx="6" />  
<rect x="30" y="355" width="300" height="40" rx="6" />  
<path d="M180,59 V98 M180,144 V183 M180,229 V268 M180,314 V353" marker-end="url(#arr-rice)" />  
<path d="M180,79 H385 M180,164 H385 M180,249 H385 M180,334 H385" stroke-dasharray="5 4" marker-end="url(#arr-rice)" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="14">  
<g text-anchor="middle">  
<text x="180" y="42">Grown (harvest)</text>  
<text x="180" y="127">Still usable</text>  
<text x="180" y="212">Offered for sale</text>  
<text x="180" y="297">Arrives where buyers are</text>  
<text x="180" y="380">Bought and eaten</text>  
</g>  
<text x="395" y="84">Lost: rot, pests, storm</text>  
<text x="395" y="169">Held back in storerooms</text>  
<text x="395" y="254">Blocked: rule or broken road</text>  
<text x="395" y="339">Buyer cannot afford it</text>  
</g>  
</svg>

*Each dashed arrow is a way for a household to go without even when the top box is large.*

#### The general rule

This is your mass balance (change = in − out) applied to one place over one period:

$$
R = H + I - X - L - \Delta S
$$

| Symbol | Meaning (all in tonnes, over the same period) |
| --- | --- |
| $R$ | Food reaching buyers in that place |
| $H$ | Harvested there |
| $I$ | Brought in |
| $X$ | Sent out |
| $L$ | Lost |
| $\Delta S$ | Change in stores (positive if added, negative if drawn down) |

For the city: $R = 0 + 10 - 0 - 0 - 4 = 6$ tonnes. $H$ is only one of five terms.

> [!question] Faded example (invented)  
> The valley's harvest goes from 200 t to 206 t. Sales to the city fall from 50 t to 35 t. City traders, who normally store nothing extra, add 5 t to storerooms. Find the percentage change in (a) the harvest and (b) rice on sale in the city. Then say which term of the rule changed most.

> [!check]- Answer & Why  
> (a) $(206-200)/200 = +3\%$. (b) City rice on sale is $35 - 5 = 30$ t, against 50 t before, so $(30-50)/50 = -40\%$.
>
> Rice brought in ($I$) changed most, falling by 15 t. Storage ($\Delta S$) took another 5 t. The harvest can't explain the city's shortage because it rose.

### First-Principles Mechanism & Misconceptions

#### Why a small gap can move a price a long way

Rice is a staple: a food people rely on for much of their eating. Families cannot easily skip it, so when less is offered, buyers compete for it and bid the price up.

A rising price can then feed itself:

```mermaid
flowchart TD
  T["Trigger: bad news, a sales limit, or a poor harvest"] --> G["Less on offer than buyers want now"]
  G --> P["Price rises"]
  P --> B["Buyers rush to buy early"]
  P --> H["Holders delay selling"]
  B --> G
  H --> G
  N["New harvest or restarted sales, after a delay"] -->|"eases the gap"| G
```

This is a **feedback loop**. Each buyer or seller may act sensibly for themselves, yet together they widen the gap. The **delay** matters because a new crop takes months to grow.

World trade adds another weak point. **[Unverified]** Roughly 30 million tonnes of rice crossed borders in a year then. **[Inference]** Against a 428 million tonne harvest, that is about 7%. Countries that depend on imports are buying from this thin slice. The exporters that limited sales normally supply 33-40 percent of world rice exports. A third of 7% is only about 2% of the harvest, but it is a large part of what importers can buy. **[Inference]** This is rough, since some sales continued despite the limits. [ers.usda.gov](https://ers.usda.gov/webdocs/outlooks/38489/13518_rcs09d01_1_.pdf?v=6970.5)

#### Misconception: "Food gets expensive only when harvests fail"

> [!question] Predict  
> A friend says: "If rice got that expensive, crops must have failed. The record harvest figure must be wrong." What single observation, besides the harvest figure, would you check?

> [!check]- Answer & Why  
> Check world **stores**. If the world had eaten more than it grew, stores would have fallen. In fact, USDA researchers report that global ending stocks actually increased in 2007/08. This is a second check on the harvest story, using the mass balance. [ers.usda.gov](https://ers.usda.gov/webdocs/outlooks/38489/13518_rcs09d01_1_.pdf?v=6970.5)

**Refute.** The 2007-08 case had a record harvest, rising world stores and a spiking price. One clear case is enough to break an "only when" rule.

**Repair.** A price responds to what is **offered to particular buyers at a particular time**, compared with what they are trying to buy then. A failed harvest is one way to open that gap, but not the only way.

**Where the repair stops.** Do not swap in the opposite rule, "shortages are always about distribution." Harvest failures are real causes. Distribution means getting food from where it is to the people who need it, and a particular crisis can involve both. Food can also be on the shelf and still be out of reach: a family that cannot pay is not being reached.

#### Competing explanations

**Competing explanations** are different stories that could each produce the same observation. To compare them, ask what each one says you should see that the others do not.

| Rival explanation for 2008 | If true, you should see | It would be weakened if |
| --- | --- | --- |
| World harvest failed | A lower harvest and falling stores | Harvest and stores held up |
| Stores were too thin to absorb surprises | Low stores compared with earlier years, especially where sellers are | Earlier shocks with equally low stores caused no spike |
| Exporters held rice back | Price jumps soon after sales limits, and fewer shipments | Prices jumped first, or shipments did not fall |
| Importers rushed to buy | Unusually large, early orders as prices climbed | Orders were normal in size and timing |
| Fuel and fertiliser got dearer | Higher farm and shipping costs squeezing margins, then price changes after a suitable delay | The price jump came before costs could affect rice being sold |
| The US dollar lost value | A much smaller rise when priced in other currencies | The rise was about as large in those currencies |
| Local weather damage | Big losses in places that matter to trade, **before** the price moved | Losses were small or came afterwards |
| Money traders pushed prices | Heavy new trading in rice contracts (deals for later delivery) before price rises | Such trading was tiny or did not change |

The table gives no winner. Each row needs its own evidence, and more than one could be true at once.

#### Worked test: does timing settle it?

- From January 2006 to October 2007, rice prices increased just 12 percent. [ers.usda.gov](https://ers.usda.gov/webdocs/outlooks/38489/13518_rcs09d01_1_.pdf?v=6970.5)
- Vietnam limited commercial sales in late September 2007, and India restricted most of its exports in early October. [ers.usda.gov](https://ers.usda.gov/webdocs/outlooks/38489/13518_rcs09d01_1_.pdf?v=6970.5)
- The dollar's fastest falls included September-November 2007 and February-March 2008. [ers.usda.gov](https://ers.usda.gov/webdocs/outlooks/38489/13518_rcs09d01_1_.pdf?v=6970.5)

**Step 1.** Sales limits came just as the faster rise began. *Why it matters:* a cause should not arrive after its effect.

**Step 2.** The dollar was also falling fast then. *Why it matters:* other things were changing at the same time.

**Step 3.** Timing keeps both explanations alive. To separate them, price the rice in another currency and count the shipments.

> [!question] Faded test  
> Cyclone Nargis struck Burma (Myanmar), a rice exporter, in early May 2008. The Thai price had passed $1,000 in late April. What can timing rule out, and what can it not? [ers.usda.gov](https://ers.usda.gov/webdocs/outlooks/38489/13518_rcs09d01_1_.pdf?v=6970.5)

> [!check]- Answer & Why  
> It rules out the cyclone as the cause of the rise **up to late April**, because the storm had not happened yet. It does not rule out effects on prices or on local food **after** early May. To test those, you would need the amount of rice destroyed, the exports lost and what prices did next. Always say which part of the event an explanation is meant to cover.

### Contrasting Cases

| Case | Harvest | Price | What it shows |
| --- | --- | --- | --- |
| Rice, 2007-08 | Record | About tripled in six months | A spike without a world harvest failure |
| Rice, 1997-98 | Severe El Niño weather devastated crops in much of Southeast Asia and South America | World prices rose just 10 percent, with large stores on hand | Crop damage does not guarantee a spike |
| Wheat, 2006-08 | Bad weather left world production below normal in two seasons | Rose sharply | Harvest failure **can** contribute to a spike |
| **Non-example:** rice, January 2006 to October 2007 | Not needed to judge this | Up 12% over 21 months | A rise, but not a spike [ers.usda.gov](https://ers.usda.gov/webdocs/outlooks/38489/13518_rcs09d01_1_.pdf?v=6970.5) |

An El Niño is a periodic warming of part of the Pacific Ocean that shifts rainfall patterns.

**[Inference]** Stores work as a cushion: they can fill a gap while the next crop grows. In 2007-08, world stores were rising but were still just slightly more than half the level of seven years earlier. So "were stores high?" also needs the question "compared with what?" [ers.usda.gov](https://ers.usda.gov/webdocs/outlooks/38489/13518_rcs09d01_1_.pdf?v=6970.5)

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain how a harvest can rise while the food reaching a city falls. Name at least three places where food can drop out.

> [!check]- Answer & Why  
> The city gets what is harvested there plus what is brought in, minus what is sent out, lost or added to stores. Food can be lost, held in storerooms, blocked by a rule or a broken road, or priced beyond a buyer's reach. A larger harvest raises only one term, and changes in the others can outweigh it.

> [!question] 2. Discrimination  
> A city's rice price doubles in a month. Which observation best separates "the harvest failed" from "rice is being held back"?  
> (a) Shoppers are queuing. (b) Fertiliser is dearer. (c) The measured harvest and the amount in storerooms, compared with normal. (d) The price is still rising.

> [!check]- Answer & Why  
> **(c).** A failed harvest predicts a low harvest. Holding back predicts a normal harvest with unusually large amounts sitting in someone's storerooms. Queues and a rising price fit both stories, so they can't separate them. Dearer fertiliser points to a third explanation.

> [!question] 3. New situation (invented)  
> A country's onion harvest is 4% larger than last year's. In the capital, the onion price doubled in three weeks. Three weeks ago, a main bridge from the farming region closed. Diesel is also 10% dearer. Is this a price spike? Give three competing explanations, with the evidence each needs. Do not pick a winner.

> [!check]- Answer & Why  
> It is a large, fast rise, so it counts as a spike. Whether it falls back is not yet known. Possible answers:
>
| Explanation | Evidence needed |
| --- | --- |
| The closed bridge is a chokepoint | Truck arrivals before and after; whether another route can carry the load; prices in the farming region |
| Traders are holding onions back | Amounts in storerooms compared with the usual level for this time of year |
| Transport costs rose | Cost of diesel **per kilogram of onions** carried, compared with the size of the price rise |
| Much of the crop spoiled | Losses after harvest compared with a normal year |
>
> The bridge's timing makes it worth checking first, but timing alone does not prove it. A 10% diesel rise also does not mean a 10% rise in onion cost, since diesel is only one part of that cost.

> [!question] 4. Spiral link: compared with what?  
> A headline says: "In 2008, rice prices tripled for the world's poor." FAO reports that home-market rice prices in developing countries rose by up to 90 percent, with a typical year-on-year change of about 30 percent. What went wrong in the headline? [fao](https://www.fao.org/economic/es-policybriefs/briefs-detail/en/c/50498/?no_cache=1)

> [!check]- Answer & Why  
> It moved a number from one price to another. The tripling was the **export trade price**, measured from late 2007 to April 2008. Families pay **home-market prices**, which FAO compared between the third quarter (July to September) of 2007 and of 2008. The place and the dates both differ. A 30% rise can still badly hurt a family that spends much of its income on food, but it is not a tripling.

### Retention Anchors

**Primitives**

- **Price spike:** a large, fast rise above the recent normal, often partly reversed.
- **Grown versus reaching:** $R = H + I - X - L - \Delta S$.
- **Competing explanations:** rival stories, each with evidence that could count against it.

**Causal links**

- Less offered than buyers want now → price rises.
- Rising price → early buying and delayed selling → wider gap (feedback loop).
- Large stores → more room to absorb a shock.

**Refuted**

- "Food gets expensive only when harvests fail." The 2007-08 rice spike happened alongside a record harvest.

**Still open, on purpose:** which explanations mattered most in 2008, and how much. Researchers have studied this in detail, but your task here is to say what evidence you would need before accepting an answer. Next comes a question about the harvest itself: to get more of it, do you use more field or get more from each field?

**Sources**

- [USDA Economic Research Service, RCS-09D-01 (2009)](https://ers.usda.gov/webdocs/outlooks/38489/13518_rcs09d01_1_.pdf?v=6970.5)
- [FAO Policy Brief 13 (2011)](https://www.fao.org/docrep/013/am172e/am172e00.pdf)
- [Dawe and Slayton, "The world rice market in 2007-08"](https://webfs.oecd.org/TADWEB/agriculture/data/AMIS/Indicators/Sources/www.fao.org_docrep_013_i2107e_i2107e09.pdf)
- [IRRI, Rice Today](https://ricetoday.irri.org/?p=3145)
