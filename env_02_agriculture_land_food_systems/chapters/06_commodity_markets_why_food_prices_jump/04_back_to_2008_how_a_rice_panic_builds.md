## Back to 2008: how a rice panic builds

### Advance Organizer

**Where you are:** Chapter 6, on why food prices jump. You have seen that when buyers can't easily cut back, and no new crop arrives until the next harvest, a small shortfall can move the price a lot.

**The open problem:** In Chapter 1 you met a puzzle. In 2007–08 the world grew a record amount of rice, yet the price roughly tripled. This unit solves it.

**Tools you already have:**

- **Supply networks:** growing food and getting it to a buyer are separate things.
- **Loops and delays:** an effect can circle back and strengthen its own cause, faster than the system can respond.
- **Price as rationing:** when there isn't enough on offer, the price rises until some buyers go without.

> [!question] Entry Prediction  
> A country that sells a lot of rice abroad has a good harvest. World prices start rising, so its government **stops rice exports** (sales to other countries). What happens next, and why?
>
> - A. World prices calm down, because the rice still exists.
> - B. Nothing much changes, because one country is only one seller.
> - C. World prices rise further, and other countries start behaving defensively too.
>
> Commit to one answer and one reason.

> [!check]- Answer & Why  
> **C.** The rice still exists, but it is no longer **for sale to foreigners**. Buyers abroad now compete for a smaller amount. Other sellers see the rising price and worry about supplies at home, and buying countries worry about running out.
>
> A confuses rice that exists with rice that is offered. B can be true in a large market with many sellers, but the world rice market is unusually small.

---

### Concrete-to-Abstract Model

#### The case

An **importer** buys from abroad, and an **exporter** sells abroad. In 2008 the Philippines was the world's largest rice importer. [ers.usda.gov](https://www.ers.usda.gov/amber-waves/2010/december/price-spikes-in-global-rice-markets-benefit-u-s-growers-at-least-in-the-short-term)

- Late in 2007, Vietnam and India, then the second- and third-largest exporters, partly banned or restricted new sales. [ageconsearch.umn.edu](https://ageconsearch.umn.edu/record/124031/files/RicePrices.pdf)
- In March 2008 both reimposed their bans, and Egypt and Cambodia announced temporary ones. [ageconsearch.umn.edu](https://ageconsearch.umn.edu/record/124031/files/RicePrices.pdf)
- The Philippines then tried to buy large amounts to secure supplies and hold down food prices. [ageconsearch.umn.edu](https://ageconsearch.umn.edu/record/124031/files/RicePrices.pdf)
- By late April a key world reference price, for Thai rice, had passed $1,000 per ton, triple its level a year earlier. [ageconsearch.umn.edu](https://ageconsearch.umn.edu/record/124031/files/RicePrices.pdf)

Each exporting government had an understandable reason: keeping rice affordable for its own people. [ageconsearch.umn.edu](https://ageconsearch.umn.edu/record/124031/files/RicePrices.pdf)

#### Three new ideas

**1. Export restriction:** a government limit on selling a product abroad. It can be a total ban, a cap on the quantity, or a tax or rule that makes exporting harder.

**2. Panic buying and hoarding:** *panic buying* is a sudden rush to buy out of fear. *Hoarding* is holding much more than you currently need because you expect it to become scarcer or dearer. Households, traders and governments can all do both.

A small household action adds up. If 1 million households each buy one extra 25 kg sack:

$$
1{,}000{,}000 \times 25\ \text{kg} = 25{,}000{,}000\ \text{kg} = 25{,}000\ \text{tonnes}
$$

That rice has not been eaten or destroyed. It has moved into cupboards, where nobody else can buy it.

**3. Import dependence on a thin world market:**

- A **thin market** is one where only a small share of production is traded. For rice it was about 6–7%, compared with 20% for wheat. [ers.usda.gov](https://www.ers.usda.gov/amber-waves/2010/december/price-spikes-in-global-rice-markets-benefit-u-s-growers-at-least-in-the-short-term)
- **Import dependence** means a country relies on purchases from abroad for a meaningful part of what it eats.

Put the two together and you have a bottleneck. A country may need only part of its food from outside, but it must get that part through a narrow channel.

#### See the narrow channel

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img" font-family="sans-serif" font-size="13">  
<title>Thin world rice market (svg_diagram)</title>  
<text x="20" y="22" fill="currentColor" font-weight="bold">Whole world harvest (svg_diagram)</text>  
<rect x="20" y="34" width="558" height="40" fill="`#6b7280`" />  
<rect x="578" y="34" width="42" height="40" fill="`#d97706`" />  
<text x="299" y="59" fill="`#ffffff`" text-anchor="middle">Used in the country that grew it: about 93%</text>  
<text x="620" y="22" fill="currentColor" text-anchor="end">Traded: about 7%</text>  
<line x1="578" y1="74" x2="20" y2="140" stroke="`#d97706`" stroke-width="1.5" stroke-dasharray="5 4" />  
<line x1="620" y1="74" x2="620" y2="140" stroke="`#d97706`" stroke-width="1.5" stroke-dasharray="5 4" />  
<rect x="20" y="140" width="240" height="40" fill="`#b91c1c`" />  
<rect x="260" y="140" width="360" height="40" fill="`#15803d`" />  
<text x="140" y="165" fill="`#ffffff`" text-anchor="middle">Held back: about 40%</text>  
<text x="440" y="165" fill="`#ffffff`" text-anchor="middle">Still offered: about 60%</text>  
<text x="320" y="208" fill="currentColor" text-anchor="middle">Lower bar = the traded slice, magnified</text>  
</svg>

The lower bar reflects a USDA estimate: by April 2008, restrictions were keeping about 40 percent of available export supplies off the market. [ers.usda.gov](https://www.ers.usda.gov/amber-waves/2010/december/price-spikes-in-global-rice-markets-benefit-u-s-growers-at-least-in-the-short-term)

#### The loop

```mermaid
flowchart TD
    A[Fear of shortage and higher prices] --> B[Exporters restrict sales]
    A --> C[Importers and households buy extra]
    B --> D[Less rice offered for sale]
    C --> E[More rice being sought]
    D --> F[Price rises]
    E --> F
    F -->|confirms the fear| A
    G[Credible promise of new supply] -.->|weakens| A
```

Follow it once round. Fear leads to restrictions and extra buying. Less is offered while more is sought, so the price rises. The higher price looks like proof that the fear was right, so the next government or family acts too.

The **delay** matters. A ban or a rumour works within days, while a new harvest takes months.

**The general pattern:** when a market is thin, actions that protect each buyer or country separately can make the shortage on that market worse for everyone who relies on it.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: how much rice was "missing"?

We use rounded figures. The 2007 harvest was estimated at a record 435 million tonnes of milled rice (rice with the husk and bran removed). The 20% rise in orders below is **invented** to show the mechanism. [fao](https://www.fao.org/4/ai466e/ai466e05.htm)

**Step 1. Find the normal traded amount.** This is the channel importers rely on.

$$
435 \times 0.07 \approx 30\ \text{million tonnes}
$$

**Step 2. Find what restrictions hold back.** Apply 40% to the traded slice, not to the harvest. (Treating the 40% as a share of normal trade is a simplification.)

$$
30 \times 0.40 = 12\ \text{million tonnes}
$$

**Step 3. Find what is still offered.**

$$
30 - 12 = 18\ \text{million tonnes}
$$

**Step 4. Add panic buying.** Suppose importers try to buy 20% more than usual.

$$
30 \times 1.20 = 36\ \text{million tonnes}
$$

**Step 5. Compare sought with offered.** Before the panic the ratio was $30 \div 30 = 1$. Now it is:

$$
36 \div 18 = 2
$$

**Step 6. Compare the held-back rice with the harvest.**

$$
12 \div 435 \approx 0.028 = 2.8\%
$$

**Why this matters:** buyers are now seeking twice what is offered, although **no rice has been destroyed**. An amount under 3% of the harvest, held at home, removed 40% of the export supply. The price has to ration what is left. This arithmetic shows the direction and size of the squeeze, but it does not by itself predict the price.

#### Faded example: you finish it

An imaginary grain has a harvest of 200 million tonnes, and 10% is traded. Exporters ban a quarter of normal export sales.

- Traded amount: $200 \times 0.10 = 20$ million tonnes
- Held back: $20 \times 0.25 = 5$ million tonnes

> [!question] Your steps  
> Importers now try to buy 20% more than usual.
>
> 1. How much is offered, and how much is sought?
> 2. What is the ratio of sought to offered?
> 3. What share of the harvest was held back?
> 4. In one sentence, why do answers 2 and 3 not contradict each other?

> [!check]- Answer & Why
>
> 1. Offered: $20 - 5 = 15$ million tonnes. Sought: $20 \times 1.2 = 24$ million tonnes.
> 2. $24 \div 15 = 1.6$. Buyers seek 60% more than is offered.
> 3. $5 \div 200 = 2.5\%$.
> 4. The shortage is measured against the **small traded slice**, while the 2.5% is measured against the **whole harvest**. The denominator (what you divide by) changes the picture.

#### Misconception repair: "The price tripled, so world production must have collapsed"

It did not. According to the USDA, global production in 2007–08 was the largest on record, and world stocks at the end of that season actually rose. [ageconsearch.umn.edu](https://ageconsearch.umn.edu/record/124031/files/RicePrices.pdf)

A price tells you about the balance between what buyers are seeking and what sellers are offering **in that market, at that time**. It is not a measurement of the harvest. The same applies to the idea that food shortages are mainly failures to grow enough. Here, the trouble was food failing to **reach buyers**. Other shortages can start in the fields, so check the evidence each time.

#### Verdict on the opening puzzle

**Record harvest and tripled price are compatible.**

- **Well supported:** the USDA judged export restrictions the most important factor, with large import purchases pushing prices higher still. [ageconsearch.umn.edu](https://ageconsearch.umn.edu/record/124031/files/RicePrices.pdf)
- **Also contributing:** wider pressures mattered, including very high prices for other crops such as wheat and maize. Bans and panic are not the whole story. [ageconsearch.umn.edu](https://ageconsearch.umn.edu/record/124031/files/RicePrices.pdf)
- **A competing view:** some stressed that world consumption had been outgrowing production for years. [Inference] That could help explain a gradual earlier rise, but it explains a sudden tripling poorly, given that the harvest was a record and stocks rose. [international.vlex.com](https://international.vlex.com/vid/united-nations-must-manage-food-reserve-60377490)
- **Not settled here:** the exact share of the increase due to each cause.

#### How the loop broke

Japan held a large stock of imported rice that it did not need. In May 2008 the United States agreed that Japan could sell it on, and economist Peter Timmer reports that the announcement was enough to start the price falling. Timmer had campaigned for this plan, so weigh his account with that in mind. The logic fits the model: if people believe more supply is available, they have less reason to rush. [NPR](https://www.npr.org/transcripts/141771712)

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A friend says: "Rice tripled in 2008, so the farms must have failed." Reply in 3–5 sentences, including the loop and why a thin market matters.

> [!check]- Answer & Why  
> **Model answer:** The 2007–08 harvest was a record, so failed farms can't be the explanation. Only a small share of rice is traded between countries, so restrictions by a few exporters removed a large part of what foreign buyers could get. Importers and others then bought extra out of fear. That pushed the price up, which deepened the fear and encouraged more of the same behaviour.
>
> **Why this works:** it gives evidence against the friend's claim **and** a replacement cause. A good answer closes the loop, with price feeding back into fear. "Bans raised prices" is only a one-way arrow.

> [!question] 2. Transfer to a new crisis  
> All figures here are invented. A headline says: **"Lentil price doubles: world crop has collapsed!"** You find that:
>
> - The world harvest is 2% **larger** than last year.
> - Only 8% of lentils are traded.
> - The biggest exporter has just required permits that are rarely granted.
> - One government says it will buy a year's imports immediately.
> - Country P imports 60% of its lentils. Country Q imports 3%.
>
> (a) Judge the headline. (b) Trace what is likely happening. (c) Which country is more exposed? (d) Suggest one action that could calm the market, and one thing you would still check.

> [!check]- Answer & Why  
> **(a)** "Collapsed" is contradicted by a 2% larger harvest. The price report may still be accurate; it is the stated cause that fails.
>
> **(b)** The permits act as an export restriction, shrinking what is offered. The rushed government order raises what is sought. In a thin market both can move the price sharply and set off further bans or hoarding.
>
> **(c)** Country P, because far more of its food must come through the narrow channel. Q is less directly exposed, though its home price could still rise if local traders start hoarding.
>
> **(d)** Reasonable actions include a credible release of stocks for sale, an exporter committing to keep sales open, or the buying government spreading its purchases out. Check stocks, what other exporters can offer, and whether the harvest is reaching ports. A large harvest alone doesn't show that the lentils are available.

---

### Retention Anchors

**Core primitives**

- **Export restriction:** keeps goods at home and shrinks the world offer.
- **Panic buying and hoarding:** pull purchases forward and move supplies out of others' reach.
- **Import dependence on a thin market:** food you need must come through a narrow channel.

**Causal edges**

- Fear → restrictions and extra buying → less offered, more sought → higher price → more fear.
- A credible promise of supply → less fear → weaker loop.

**Boundary conditions**

- A price spike alone doesn't tell you whether the harvest fell.
- A record harvest doesn't guarantee that buyers can get the food.
- A ban may lower prices at home for a time while raising them abroad, and it denies home farmers the higher export price.
- A thin market makes a panic easier, not inevitable.

**Checklist for the next crisis:** production → stocks → share traded → who is restricting → who is rushing to buy → who depends on imports.

**Next:** the episodes of 2010 and 2022, where you can test which parts of this pattern recur.
