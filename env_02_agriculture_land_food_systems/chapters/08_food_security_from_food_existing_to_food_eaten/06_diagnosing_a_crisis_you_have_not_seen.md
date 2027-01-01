## Diagnosing a crisis you have not seen

### Advance Organizer

**Goal.** You receive a raw file of harvest, price, trade and household data about a place you have never studied. By the end of this unit you can say, without help, why people there are eating less and what evidence would show you were wrong.

**What you bring.**

- From the 2010 and 2022 episodes: drought, war and costly fertilizer can each push up food prices, and how far prices move depends on stocks and on how governments and buyers react.
- From the unit on responding: sending grain, sending cash and keeping borders open solve different problems, so the response depends on the diagnosis.

**When to use this procedure.** Use it whenever someone is eating less, or may soon, and a ready-made explanation is already circulating.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Diagnosis across production, price, access and logistics** | Testing four possible sources of trouble. Was enough food produced or supplied? What does it cost? Can households obtain it? Can it physically reach them? |
| **Disconfirming evidence** | An observation that, if you found it, would show your explanation is wrong |
| **Early warning signal** | A measurable change that appears *before* people go hungry, leaving time to act |

The four layers feed the four food security tests. Production and logistics mostly decide **availability**. Price and household income mostly decide **access**. You still check **utilisation** (diet quality and health) and **stability** (whether it lasts) before finishing.

> [!question] Entry Prediction  
> News reports show cracked, dry fields. The national harvest is down 10%. In one region the price of the staple grain (the main everyday food) has doubled and families are skipping meals. An analyst concludes: "Drought caused the hunger. Send grain."
>
> Where could this reasoning fail? Write down at least two ways.

> [!check]- Answer & Why
>
> - **Size.** A 10% smaller harvest may be covered by stored grain or imports, so it may be too small to explain a doubled price.
> - **Place.** A national figure cannot show why *one region* is affected. Grain may exist elsewhere and not be moving.
> - **Access.** Drought can destroy farm jobs. Families may go hungry because they have no money, even with grain in the market.
>
> The drought may well be real and important. Seeing it first does not show that it is the **root cause** (the underlying reason without which the symptom would be much smaller or absent).

### Conceptual Why + Worked Example

#### Why the first visible shock misleads

The first thing you hear about is usually the thing that is easy to photograph or announce: a flood, a war, an export ban. The 2008 puzzle showed the danger. The world had a record rice harvest, yet the traded price roughly tripled. Export restrictions and panic buying mattered, and a search that stopped at "bad harvest" would have found nothing.

A proposed cause has to pass three tests:

1. **Timing:** did it start before the symptom?
2. **Size:** is it large enough to produce a symptom this big?
3. **Trail:** did it leave the marks you would expect along the way (in stocks, prices, wages or transport)?

#### The five steps

```mermaid
flowchart TD
    A["1. Pin the symptom: who eats less, where, compared with when"] --> B["2. Write one explanation per layer"]
    B --> P["Production: was enough supplied?"]
    B --> R["Price: what does it cost, and where?"]
    B --> C["Access: what can households command?"]
    B --> L["Logistics: can food reach them?"]
    P --> D["3. Size each against a baseline"]
    R --> D
    C --> D
    L --> D
    D --> E["4. Look for evidence that would prove it wrong"]
    E -->|"an explanation fails"| B
    E -->|"it survives"| F["5. State diagnosis, what would overturn it, signals to watch"]
```

Writing all four explanations **before** studying the data stops the first headline from deciding which numbers you look at.

#### Worked example: the Karsa dossier (invented data)

**Headline:** "Drought brings hunger to the North."

| National grain (thousand tonnes) | Normal year | This year |
| --- | --- | --- |
| Opening stock | 200 | 300 |
| Harvest, North | 450 | 300 |
| Harvest, South | 1,050 | 1,050 |
| Imports | 100 | 100 |
| Use during the year | 1,600 | 1,600 planned |

| Households and markets | Normal, same month | This year |
| --- | --- | --- |
| Grain price, South (crowns/kg) | 0.40 | 0.48 |
| Grain price, North (crowns/kg) | 0.40 | 0.80 |
| North day labourer's wage (crowns/day) | 4.00 | 2.80 |
| Cost to truck grain South to North (crowns/kg) | 0.05 | 0.05 by the usual road |

**Field note:** the only road bridge to the North closed to heavy trucks after structural damage. Most stored grain is in the South.

**Step 1: Pin the symptom.** Northern labouring households are eating two meals a day instead of three, compared with the same season in a normal year. *Why:* "a food crisis in Karsa" is too vague to test. A named group and a baseline can be tested.

**Step 2: One explanation per layer.**

- Production: the drought left too little grain.
- Price: grain became too expensive.
- Access: households lost the income to buy it.
- Logistics: grain cannot get to the North.

**Step 3a: Size production.** The North's harvest fell from 450 to 300, which is 33% down. The national harvest fell from 1,500 to 1,350, which is 10% down. Now use the mass balance for total supply:

$$
\text{normal: } 200 + 1500 + 100 = 1800
$$

$$
\text{this year: } 300 + 1350 + 100 = 1750
$$

Supply is only 2.8% lower. *Why this matters:* the larger opening stock absorbed most of the lost harvest. The year-end stock would be 150 instead of 200, so the stocks-to-use ratio falls from 12.5% to 9.4%. The buffer is thinner, but the country has not run out.

**Step 3b: Size price and logistics.** The price rose 20% in the South and 100% in the North. The gap between them is $0.80 - 0.48 = 0.32$ crowns per kg, over six times the normal trucking cost. *Why this matters:* a trader could buy in the South, truck north and earn about 0.27 per kg. When such a gain sits unclaimed, something is usually blocking movement. The closed bridge fits.

**Step 3c: Size access.** Ask how much grain one day's work buys.

| Situation | Calculation | kg per day's work |
| --- | --- | --- |
| Normal | 4.00 ÷ 0.40 | 10.0 |
| This year | 2.80 ÷ 0.80 | 3.5 |
| What if the road were open (price 0.48 + 0.05) | 2.80 ÷ 0.53 | about 5.3 |

*Why the third row:* it separates two causes. With an open road, a day's work would still buy 47% less than normal, because wages fell and the national price rose. The blockage pushes the loss to 65%. Opening the road would help a lot and would not be enough.

**Step 4: Try to break it.** Each of these observations would damage the diagnosis:

| If we found... | Then... |
| --- | --- |
| Heavy trucks crossing freely, or a good alternative route in use | Logistics is wrong. Check for hoarding or bad price data. |
| Southern stores much emptier than reported | Availability is a bigger cause than it looked. |
| Northern wages actually unchanged | The access loss comes from price alone. |
| The 0.80 price comes from one remote market only | The problem is narrower than "the North". |

Suppose truck counts confirm the closure, inspectors confirm the stocks, and several markets show the same price. The explanation survives.

**Step 5: State it.**

- **Diagnosis:** an access crisis in the North. The drought cut local harvests and farm wages, and the bridge closure stopped southern grain from limiting the price rise. National shortage is ruled out as the main cause.
- **Would overturn it:** empty southern stores, or grain moving north freely while the price gap persists.
- **Early warning signals:** poor rain during the crop's sensitive growth stage, falling day wages, a widening North–South price gap, and families selling animals or tools to buy food.

### Faded Example

The Pellan dossier (invented data). Steps 1 and 2 are done; you finish the rest.

**Headline:** "Port strike starves the capital." Pellan imports most of its wheat.

| Measure | Value |
| --- | --- |
| Normal daily wheat use, nearly all imported | 3,000 tonnes |
| Wheat in storage when the strike began | 270,000 tonnes |
| Port strike | April 1–10 |
| World wheat price (crowns/tonne) | last April 250, January 320, March 400 |
| Flour price (crowns/kg) | last April 0.50, February 0.56, March 0.66, this April 0.70 |
| Daily wage (crowns) | 10.00, unchanged |
| Flour price gap, port city to inland | unchanged |

**Step 1 (done):** poorer urban households are buying less bread than a year ago.

**Step 2 (done):** production/supply: the strike caused a shortage. Price: imported wheat got dearer. Access: incomes fell. Logistics: flour cannot move inland.

> [!question] Your turn: Steps 3 to 5  
> a. How many days of use did storage cover, compared with the length of the strike?  
> b. How much did the flour price rise from last April? How many kg does a day's wage buy now compared with then?  
> c. Which explanations pass timing, size and trail?  
> d. Name one observation that would overturn your diagnosis.  
> e. Name one early warning signal that was available.

> [!check]- Answer & Why  
> **a.** $270{,}000 ÷ 3{,}000 = 90$ days, against a 10-day strike. At most 30,000 tonnes of arrivals were delayed, about 11% of storage. The strike fails the **size** test.
>
> **b.** Flour rose from 0.50 to 0.70, up 40%. A day's wage bought $10 ÷ 0.50 = 20$ kg and now buys $10 ÷ 0.70 ≈ 14.3$ kg, about 29% less.
>
> **c.** The imported price explanation passes. World wheat rose 60% before the strike, and flour had already climbed from 0.50 to 0.66 in March. That is 0.16 of the total 0.20 rise, so the strike also fails the **timing** test as the starting cause. It might explain part of the last 0.04, but these data cannot separate that from the world price still feeding through. Wages did not fall; access fell because prices rose. The unchanged inland gap counts against a transport blockage.
>
> **d.** Examples: storage was far smaller than reported, or the grain was stuck behind the strike and could not reach mills.
>
> **e.** The world wheat price was already sharply up by January, while flour could still be bought near the old price.

### Boundary Conditions & Failure Modes

| Where it breaks | What goes wrong | What to do |
| --- | --- | --- |
| Missing or unreliable data | A stock figure is a guess, or is politically convenient | Name the missing number and show how a high or low value would change the diagnosis |
| National averages | A normal total hides a starving district or group | Split by region and by net food buyers and sellers |
| Several real causes | You force a single root cause | List main and contributing causes, sized separately where possible |
| Feedback loops | The starting cause is no longer what keeps the crisis going (price rise, hoarding, further rise) | Ask separately what started it and what sustains it |
| Calories look fine | Diets worsen or illness stops the body using food | Check utilisation: diet variety, clean water, disease |
| Fast-moving emergency | Waiting for complete data costs lives | Collect first the one fact that best separates the leading explanations |

Two opposite errors need guarding against. "Hunger means the harvest failed" overlooks price, income and transport. "Hunger is always about distribution" overlooks real shortfalls. The first visible shock may also turn out to be the true root cause. The procedure **tests** it rather than rejecting it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Ibara (invented data)  
> **Headline:** "Floods wipe out Ibara's harvest."
>
| Measure | Normal | This year |
| --- | --- | --- |
| Area planted (ha) | 200,000 | 200,000 |
| Harvest (tonnes) | 800,000 | 640,000 |
| Opening stock (tonnes) | 100,000 | 40,000 |
| Imports (tonnes) | 50,000 | 50,000 |
| Annual use (tonnes) | 850,000 | 850,000 needed |
| Grain price, all regions (crowns/kg) | 0.60 | 1.02 |
| Daily wage (crowns) | 6.00 | 6.00 |
>
> Other facts: a flood at harvest destroyed the whole crop on 10,000 ha. Rainfall elsewhere was normal and no unusual pests were reported. At planting, the fertilizer price was double its usual level and fertilizer sales fell 35%. Transport is running normally, and price gaps between regions are unchanged.
>
> Diagnose the crisis. Size the flood's role, say what would overturn your diagnosis, and name one early warning signal.

> [!check]- Answer & Why  
> **Flood size:** at most $10{,}000 × 4.0 = 40{,}000$ tonnes (normal yield is 4.0 t/ha). The harvest is 160,000 tonnes short, so the flood explains no more than a quarter.
>
> **Rest of the land:** $640{,}000 ÷ 190{,}000 ≈ 3.37$ t/ha, about 16% below normal on fields the flood never destroyed.
>
> **Supply:** normal $100 + 800 + 50 = 950$ thousand tonnes; this year $40 + 640 + 50 = 730$, about 23% less and 120 thousand short of need.
>
> **Access:** a day's wage falls from 10 kg to about 5.9 kg.
>
> **Diagnosis:** a real supply shortfall, mainly consistent with lower fertilizer use after the price doubled, made worse by thin stocks, with the flood as a secondary cause. It reaches households through price. A transport blockage is not supported.
>
> **Would overturn the fertilizer explanation:** farms that applied their usual amount showing the same 16% drop. Then look for disease, heat or another field problem.
>
> **Early warning:** fertilizer price and sales at planting, months before harvest. Low opening stock was another.

> [!question] Problem 2 (transfer): Dhurra (invented data)  
> Herding families in Dhurra eat mostly grain that they buy by selling goats. The grain harvest is normal, markets are full and grain stays at 0.50 crowns/kg. After a reported animal disease, the main foreign buyer banned Dhurra's goats. The price of a goat fell from 60 to 24 crowns. Families are eating less.
>
> Which layer is failing? Is the ban, the first visible shock, the root cause? What would overturn your answer?

> [!check]- Answer & Why  
> **Layer:** access. One goat used to buy $60 ÷ 0.50 = 120$ kg of grain and now buys $24 ÷ 0.50 = 48$ kg, a 60% fall. Production, grain price and transport show no problem. What a household can command has collapsed because the thing it **sells** lost value.
>
> **The ban:** on this evidence it is the leading root cause. It passes **size** and **trail** (goat prices fell, grain did not move). Confirm **timing**: the goat price should have fallen after the ban, not well before it.
>
> **Would overturn it:** goat prices already collapsing before the ban, or a similar fall among comparable herders who sell to buyers with no ban. Either would point to another cause, such as poor grazing forcing many families to sell weak animals.
>
> **Why this case matters:** full markets do not show that people can eat, and testing the obvious explanation sometimes confirms it.

### Retention Anchors

**Decision triggers**

- A headline names a cause: write one explanation for each of the four layers before accepting it.
- A harvest figure appears: add stocks and imports before calling it a shortage.
- Prices differ between places by much more than transport cost: look for a blockage.
- Markets are full but people are hungry: compare what they earn or sell with what food costs.

**Invariants (always true in this procedure)**

- Every "higher" or "lower" needs a baseline.
- A cause must fit on timing, size and trail.
- A diagnosis is unfinished until it says what would overturn it.

**Error traps**

| Trap | Correction |
| --- | --- |
| The first visible shock is the root cause | It is the first **suspect** |
| A national total describes every household | Check regions and groups |
| More supporting examples prove the explanation | Search for the observation that would break it |
| Finding one cause ends the search | Size what that cause leaves unexplained |
