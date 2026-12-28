## Why Prices Get Pushed Down

**[Inference] This label covers the whole unit, because parts of it are my reasoning and are not directly verified facts.** The stalls, shops and buyers with round numbers are invented for teaching. Published figures are cited, and interpretations of real cases are tagged where they appear.

### Advance Organizer

The last unit, *What Buyers and Suppliers Would Accept*, gave the **range** for a price: somewhere between the least the seller would accept and the most the buyer would pay. This unit asks what pushes the price toward one end of that range.

Check that you can use these before going on:

| You need | Meaning |
| --- | --- |
| Willingness to pay | The most a buyer would pay |
| Willingness to sell | The least a seller would accept |
| Surplus | The gap between those two, which the price splits |
| Contribution per unit | Price minus variable cost per unit |
| Profit | Contribution per unit × units sold, minus fixed cost |

The route has three steps, and each needs the one before:

1. How sales react to **your own** price.
2. How they react to **other products'** prices.
3. What happens when buyers see your product and a rival's as **the same**.

> [!question] Entry Prediction  
> Two stalls side by side sell identical phone cables at $6. Each cable costs the stall $2. Buyers can see both prices, either stall can serve everyone, and the owners do not coordinate. Stall B drops to $5.50. What happens to Stall A's sales, and where does the price end up? Write down a number.

> [!check]- Answer & Why  
> Stall A loses its buyers, because they get the same cable for less next door. A then has a reason to undercut B, and B has a reason to reply. The price slides from $6 toward the $2 cost. Step 3 shows the arithmetic and why neither owner can safely stop alone.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Your own price

Five people walk past your lemonade stand. The most each would pay for a cup is $9, $7, $6, $5 and $3. Each cup costs you $2 to make.

A person buys only if the price is no higher than their willingness to pay.

| Your price | Cups sold | Contribution per cup | Total contribution |
| --- | --- | --- | --- |
| $8 | 1 | $6 | $6 |
| $6 | 3 | $4 | **$12** |
| $4 | 4 | $2 | $8 |
| $2 | 5 | $0 | $0 |

This pattern is **demand response to price**: how the quantity buyers want changes when the price changes, while everything else stays the same. Normally a higher price means fewer units sold, because the price climbs past more people's willingness to pay.

Notice that selling the most cups earned nothing.

> [!question] Checkpoint 1  
> At $5, how many cups do you sell, and what is total contribution?

> [!check]- Answer & Why  
> Four people ($9, $7, $6, $5) will pay $5. Contribution is $(5-2)\times 4 = 12$, or $12. It ties with $6: you gain one buyer but earn $1 less on each cup.

#### Step 2: Other products' prices

We needed Step 1 first because other products work by changing how many people will buy **at your unchanged price**.

Picture a cinema.

- A home streaming service gets cheaper. Some people stay home, so the cinema sells fewer tickets. Streaming is a **substitute**: something that does enough of the same job that buyers switch to it.
- Parking beside the cinema gets cheaper. A night out now costs less in total, so the cinema sells more tickets. Parking is a **complement**: something used together with your product.

```mermaid
flowchart TD
    A["Your price rises"] --> B["It passes some buyers' willingness to pay"] --> C["Your sales fall"]
    D["A substitute gets cheaper"] --> E["Some buyers switch to it"] --> C
    F["A complement gets cheaper"] --> G["Using both together costs less"] --> H["Your sales rise"]
```

The rule, with everything else held the same:

| What moves | If it goes up, your sales | If it goes down, your sales |
| --- | --- | --- |
| Your price | fall | rise |
| A substitute's price | rise | fall |
| A complement's price | fall | rise |

> [!question] Checkpoint 2  
> You sell phone cases. New phones become much more expensive. Separately, a shop nearby cuts the price of stick-on bumpers that protect phone edges. What happens to your case sales in each event?

> [!check]- Answer & Why  
> Dearer phones: case sales likely fall, because phones are a complement and fewer new phones means fewer needing cases. Cheaper bumpers: case sales fall, because some buyers use a bumper instead. A bumper looks nothing like a case but does part of the same job.

#### Step 3: Identical goods

A **commodity** is a product that buyers treat as the same whoever sells it, so they choose on price. Each rival's product is then a near-perfect substitute for yours.

**Worked example.** There are 100 buyers a day, each wanting one cable and willing to pay up to $8. Each stall has a variable cost of $2 per cable and a fixed cost of $80 a day. Equal prices split the buyers 50/50. A cheaper stall gets all 100.

| Move | A's price | B's price | A's daily profit | B's daily profit |
| --- | --- | --- | --- | --- |
| Start | $6 | $6 | $120 | $120 |
| B cuts | $6 | $5.50 | −$80 | $270 |
| A cuts | $5 | $5.50 | $220 | −$80 |
| B cuts | $5 | $4.50 | −$80 | $170 |
| Later | $3 | $3 | −$30 | −$30 |

Why each move happens:

1. At $6, B earns $4\times50-80=120$.
2. Cutting to $5.50 gives up 50 cents per cable but doubles B's buyers: $3.5\times100-80=270$.
3. A now sells nothing and still owes its fixed cost. Undercutting B is far better.
4. The same logic repeats at each lower price.

Where does it stop? Say both charge $p$ and the smallest cut is $s$. Cutting beats staying when

$$
(p-s-2)\times100 > (p-2)\times50
$$

which rearranges to $p > 2+2s$. With 50-cent cuts, undercutting stops paying at $3. With 1-cent cuts it runs down to about $2.02. That is why we say the price is pushed **toward variable cost per unit**.

Each cut helped the stall that made it, yet both ended up losing money. Neither can raise its price alone, because it would sell nothing.

**Price ladder (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 285" width="100%" role="img" aria-label="Price ladder (svg_diagram) from 2 dollars variable cost to 8 dollars willingness to pay, showing the split of surplus at a price of 6 dollars">  
<title>Price ladder (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M80 20 V260" />  
<path d="M74 20 H150 M74 100 H150 M74 196 H150 M74 220 H150 M74 260 H150" />  
<rect x="390" y="20" width="36" height="80" stroke-dasharray="4 3" />  
<rect x="390" y="100" width="36" height="160" fill="currentColor" fill-opacity="0.2" />  
</g>  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="68" y="24" text-anchor="end">$8</text>  
<text x="68" y="104" text-anchor="end">$6</text>  
<text x="68" y="200" text-anchor="end">$3.60</text>  
<text x="68" y="224" text-anchor="end">$3</text>  
<text x="68" y="264" text-anchor="end">$2</text>  
<text x="158" y="24">most a buyer would pay</text>  
<text x="158" y="104">starting price</text>  
<text x="158" y="200">each breaks even at 50 sales</text>  
<text x="158" y="224">50-cent cuts stop paying</text>  
<text x="158" y="264">variable cost per cable</text>  
<text x="434" y="64">buyer keeps</text>  
<text x="434" y="184">seller keeps</text>  
<text x="390" y="278">split at $6</text>  
</g>  
</svg>

This links back to the last unit. Each cable creates $8 − $2 = $6 of surplus. At a price of $6 the buyer keeps $2 and the stall keeps $4. At $3 the buyer keeps $5 and the stall keeps $1, which is too little to cover its fixed cost. The value created is the same, but **who gets it** has changed.

> [!question] Faded example  
> Two identical car washes each have a variable cost of $3 per wash and a fixed cost of $90 a day. There are 60 customers daily. Both charge $9.  
> (a) What does each earn now?  
> (b) One cuts to $8. What do both earn?  
> (c) At what shared price would each just break even?

> [!check]- Answer & Why  
> (a) $(9-3)\times30-90=90$, so $90 each.  
> (b) The cutter earns $(8-3)\times60-90=210$. The other earns −$90 because it has no customers but still has its fixed cost.  
> (c) $(p-3)\times30=90$, so $p=6$. Undercutting can push well below $6, because a stall making a cut compares contribution from 60 customers with contribution from 30.

### First-Principles Mechanism & Misconceptions

#### When the slide slows or changes

The cable result depends on its assumptions.

| If this changes | Then |
| --- | --- |
| A stall can serve only 60 buyers | The other can charge more and still sell to the remaining 40 |
| Buyers cannot easily compare or switch | A higher price loses fewer of them |
| Buyers value something only one seller offers | The goods are no longer a commodity to them |
| B's variable cost is $3 and A's is $2 | Price settles just under $3; A still earns contribution on each sale |
| A seller accepts losses for a while | Price can fall **below** variable cost |

#### Misconception 1: "Substitutes are products that look like mine"

> [!question] Predict  
> You made small pocket cameras in 2010. Which is the bigger threat: a rival's better pocket camera, or a telephone?

> [!check]- Answer & Why  
> The telephone. A rival camera competes for people who still want a camera. A phone can remove the reason to buy one at all.

**Refute.** Digital camera shipments by makers in Japan's camera industry association reached about 121.5 million units in 2010. Camera shipments by its members then fell 94% from 2010 to 2023, and smartphones are widely blamed. [Inference] Phones took over the job of casual picture-taking. [imaging-resource](https://imaging-resource.com/NEWS/1297728975.html)[petapixel](https://petapixel.com/2024/08/22/the-rise-and-crash-of-the-camera-industry-in-one-chart)

**Repair.** Ask what else gets the buyer's job done, whatever it looks like.

#### Misconception 2: "Customers always choose the best product"

> [!question] Predict  
> A buyer would pay up to $10 for a premium blender priced at $9, and up to $8 for a basic one priced at $4. Which one do they buy?

> [!check]- Answer & Why  
> The basic one. The buyer keeps $10 − $9 = $1 of surplus from the premium blender and $8 − $4 = $4 from the basic one.

**Refute.** The premium blender is worth more to this buyer and still loses the sale.

**Repair.** Buyers in this model pick the largest gap between **what it is worth to them and what it costs**. The best product wins only when its extra worth exceeds its extra price.

#### Three comforting ideas to doubt

Later units treat these properly. For now, test each against what you know.

**"We run our operation better, so we are safe."** If Stall A cuts its variable cost from $2 to $1.50, it gains room to undercut. If B can make the same saving, the floor for both falls to $1.50, and buyers get the benefit.

**"We were first, so our price is safe."** Casper pioneered the mattress sold in a box. It sold shares to the public in February 2020 at $12 each and agreed in 2021 to be bought at $6.90, having posted a loss every quarter since the share sale. It had faced growing competition from other online mattress sellers. [Inference] Similar offers limited what it could charge, though heavy advertising costs also hurt. [casper sleep be acquired durational capital management ceo out +3](https://chainstoreage.com/casper-sleep-be-acquired-durational-capital-management-ceo-out)

**"We have a popular app, so a price war cannot touch us."** In 2016 Uber said it was losing more than $1 billion a year in China while fighting the local ride-hailing app Didi. Uber's chief executive said that neither company was yet making a profit there, so even the larger app was not earning money during the fight. [Entrepreneur](https://www.entrepreneur.com/article/270980)[Fortune](https://www.fortune.com/2016/08/01/uber-didi-merger/)

### Contrasting Cases

#### Case A: One seller versus many sellers of the same medicine

A generic drug is a version of a brand-name drug with the same active ingredient, sold after others are allowed to make it. A US Food and Drug Administration analysis, measuring prices charged by manufacturers, found these average price drops below the earlier brand price:

- With one generic maker, the price was 39% lower. [pharmacytimes](https://www.pharmacytimes.com/publications/issue/2020/april2020/competition-lowers-drug-prices-fda-says)
- With two it was 54% lower, and with four 79% lower. [pharmacytimes](https://www.pharmacytimes.com/publications/issue/2020/april2020/competition-lowers-drug-prices-fda-says)
- With six or more it was more than 95% lower. [pharmacytimes](https://www.pharmacytimes.com/publications/issue/2020/april2020/competition-lowers-drug-prices-fda-says)

This is a strong general pattern, not a law for every drug. Some drugs have risen in price despite having generic competitors. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC6355356)

#### Case B: Winners and squeezed sellers

| Situation | Better placed | Squeezed | What to notice |
| --- | --- | --- | --- |
| Pictures | Smartphone sellers [Inference] | Pocket camera makers | A substitute from another shelf |
| Rides in China, 2016 | Didi | Uber China | Both fought on price; one gave up |
| Cables, unequal costs | $2-cost stall | $3-cost stall | Identical goods can still leave a winner |

Uber's fight ended when it sold its China business to Didi. It received a stake in Didi as part of the deal, so it did not leave with nothing. [euronews](https://www.euronews.com/business/2016/08/01/china-ride-hailing-war-over-proves-too-costly-for-uber)

#### Case C: Two non-examples

**Same ingredient, not treated as the same.** A shop sells a famous-brand painkiller and a store-brand one with the same ingredient. If many shoppers willingly pay more for the famous name, it is not a pure commodity **to them**. What counts is how buyers see it.

**Two things moving together by chance.** Umbrellas and ice cream may sell differently in the same week because of the weather. That alone does not make them substitutes. The test is whether changing one's **price** changes the other's sales.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism  
> Explain why two sellers of identical goods undercut each other, even though both would earn more at a high price.

> [!check]- Answer & Why  
> Buyers choose on price, so a slightly cheaper seller takes their custom. A small cut costs little per unit and gains many units. The other seller faces the same incentive. High prices would suit both together, but each does better by breaking away, assuming spare capacity and no coordination.

> [!question] 2. Discrimination  
> For a bus company, label each event and give the effect on bus tickets sold: (a) bicycle rental gets cheaper; (b) entry to the beach at the end of the bus line gets dearer; (c) the bus fare rises; (d) video calling becomes free for people who rode the bus to meetings.

> [!check]- Answer & Why  
> (a) Substitute: ticket sales fall.  
> (b) Complement: ticket sales fall, since fewer people want the trip.  
> (c) Own price: ticket sales fall.  
> (d) Substitute: ticket sales fall. A video call looks nothing like a bus but can remove the need to travel.

> [!question] 3. Transfer to an unseen pitch  
> "We are the first app for drinking water refills in town, and our filling plant is the most efficient." Three stations already deliver water that households see as the same. All have spare capacity. Is the company's price protected? What would you check?

> [!check]- Answer & Why  
> Not on this evidence. If households see the water as the same, price tends toward variable cost. Being first does not stop others from competing, and efficiency helps only if rivals cannot match it. Check whether households value the app enough to pay more, whether the company's variable cost is truly lower and likely to stay so, how easily buyers switch, and which substitutes exist, such as home filters. A lower cost could leave it earning contribution while others earn little, but the pitch has not shown that.

> [!question] 4. Spiral link  
> A buyer would pay up to $20. A seller's variable cost is $8. Competition moves the price from $15 to $9. What happens to the surplus and to who gets it?

> [!check]- Answer & Why  
> Surplus stays at $20-8=12$, or $12. The buyer's share rises from $5 to $11, and the seller's falls from $7 to $1. That $1 must still help pay the fixed cost.

If question 1 is hard, redo the cable table. If question 2 is hard, return to Step 2 and ask of each event, "Do buyers use this **instead of** mine or **with** it?"

### Retention Anchors

**Primitives**

- **Demand response to price:** how quantity wanted changes as price changes, all else the same.
- **Substitute:** used instead of yours.
- **Complement:** used with yours.
- **Commodity:** seen as the same whoever sells it.

**Causal links**

- Your price up → sales down (the ordinary case).
- Substitute cheaper → your sales down.
- Complement cheaper → your sales up.
- Identical goods + easy switching + spare capacity + no coordination → undercutting toward variable cost → fixed cost may go unpaid.

**Ideas refuted**

- A substitute need not resemble your product.
- A better product can lose to a cheaper one that is good enough.
- Running well, arriving first or having a popular app does not by itself protect a price.

**Next unit:** what changes when the same buyer comes back again and again.
