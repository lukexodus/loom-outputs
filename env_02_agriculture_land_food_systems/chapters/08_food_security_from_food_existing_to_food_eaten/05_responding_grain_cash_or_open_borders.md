## Responding: grain, cash or open borders

### Advance Organizer

**Where you are:** Chapter 8, unit 64 of 66. You can now test whether food exists, arrives, can be paid for and does people good. This unit is about what to *do* when one of those fails.

**What you bring:**

- **Tariffs and quotas** (taxes and limits on imports) tend to raise local food prices, which helps sellers and costs buyers.
- A **price spike** hits net food buyers hardest (households that buy more food than they sell), especially poor ones.
- Food can be grown and still not be eaten, because of **losses** or a blocked **last mile** (the final stretch to the household).

**The problem solved:** the same hunger can call for different responses, and the wrong one can be slow, wasteful or harmful to local farmers.

> [!question] Entry Prediction  
> Drought wipes out the harvest for many families in one district. Traders still bring maize into the market, but the price has jumped and those families cannot pay. A donor ships in free maize.
>
> What happens to a farmer in the next valley who *did* get a harvest and planned to sell it there?

> [!check]- Answer & Why  
> She will probably get a **lower price**. Free maize adds to the food in the district, and families who receive it need to buy less. More supply and less buying both push the price down.
>
> That helps people who buy food, but it cuts her income. If she expects low prices again, she may plant less next season.

---

### Concrete-to-Abstract Model

#### Two villages, same empty plates

- **Village A:** a flood has washed out the only road. Shop shelves are nearly bare. Handing people money creates no food, so they bid against each other for what is left.
- **Village B:** the shops are full, but the factory that paid most wages has closed. Food is there; families cannot command it (their money, work and claims no longer stretch to it).

This gives two tools:

- **In-kind food aid** means giving people the food itself, such as sacks of grain or boxes of basics.
- **Cash transfer** means giving people money to buy food where they normally would.

A trial across villages in southern Mexico compared the two. It was a regular support programme, not a disaster response. Food boxes lowered local prices by about 4%, while cash raised them only negligibly. The price effects were much larger in villages less connected to the outside economy, with less competition among local sellers. [collaborate.princeton.edu](https://collaborate.princeton.edu/en/publications/the-price-effects-of-cash-versus-in-kind-transfers/)

The World Food Programme checks whether food is available, what it costs, whether people can receive payments and whether it is safe before giving cash. [wfp](https://www.wfp.org/wfp-assistance?type=publication)

#### When the whole country is short

Helping one household does not add grain to a nation. The third tool, **public reserves and open trade**, works at that level:

- A **public reserve** is carryover stock held by the government and released in bad times.
- **Open trade** means letting food cross borders, without high import barriers or sudden export bans.

The two work as a pair: the reserve **buys time**, and trade **refills the gap**.

Suppose a failed harvest will leave a country 40,000 tonnes short in each of the 3 months before imports arrive:

$$
40{,}000 \text{ t/month} \times 3 \text{ months} = 120{,}000 \text{ t}
$$

A reserve of 150,000 t covers this, with 30,000 t to spare. A reserve of 50,000 t would run out partway through the second month.

#### The structure

```mermaid
flowchart TD
    A["Households are going hungry"] --> B{"Can traders get enough food to them?"}
    B -- "Yes" --> C{"Can households pay for it?"}
    C -- "No" --> D["Cash transfer"]
    C -- "Yes" --> E["Look at diet quality and illness"]
    B -- "No" --> F{"What is stopping it?"}
    F -- "Local route or market is broken" --> G["In-kind food aid and repair the route"]
    F -- "Whole country is short" --> H["Release public reserve"]
    H --> I["Import to fill the rest of the gap"]
```

**The rule to keep:** put the fix on the broken link, then ask where it pushes the price. Added food pushes the local price down. Added money pushes it up, unless sellers can bring in more.

A crisis can break more than one link. Then you may need more than one tool, and the mix should change as conditions change.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the drought district

The figures below are invented for practice.

- 10,000 households each need 50 kg of extra maize a month.
- The market now sells 1,000 t a month. Traders could supply up to 1,800 t at about today's cost.
- The local price is $0.40 per kg. Delivering cash costs an extra 3%.
- Imported aid costs $0.50 per kg delivered and takes 3 months.

**Step 1: Size the gap.** This tells you what any response must cover.

$$
10{,}000 \text{ households} \times 50 \text{ kg} = 500{,}000 \text{ kg} = 500 \text{ t per month}
$$

**Step 2: Test whether the market can respond.** With cash, purchases would reach $1{,}000 + 500 = 1{,}500$ t. That is below 1,800 t, so traders can keep up and the price should not rise much.

**Step 3: Compare cost and speed.**

|  | Cash | Imported grain |
| --- | --- | --- |
| Monthly cost | $500{,}000 \times 0.40 \times 1.03$ = $206,000 | $500{,}000 \times 0.50$ = $250,000 |
| Arrival | Soon, if payments work | In 3 months |

**Step 4: Trace side effects.** Cash keeps local traders and farmers in business. A small price rise could still hurt poor buyers who get no cash. Imported grain would add supply equal to half of current sales, likely pushing the price down for local farmers.

**Decision:** use cash, and keep watching the market price. If it climbs sharply, the assumption in Step 2 is failing.

#### Faded example: now the bridge is gone

A flood destroys the main bridge. The market now sells 600 t a month, and traders can bring **at most 700 t**. Households still need 500 t extra. A boat can deliver aid grain at $0.70 per kg.

**Step 1 (done for you):** with cash for everyone, people would try to buy $600 + 500 = 1{,}100$ t.

> [!question] Your turn: Steps 2 to 4  
> 2. How much of the extra 500 t can traders supply?  
> 3. What happens if everyone gets cash anyway?  
> 4. Choose a response, and say when you would change it.

> [!check]- Answer & Why  
> **2.** Traders can add $700 - 600 = 100$ t, leaving **400 t** they cannot supply.
>
> **3.** People try to buy 1,100 t where only 700 t can arrive. The price rises, and buyers without cash transfers are hit too.
>
> **4.** Send **400 t in kind** by boat: $400{,}000 \text{ kg} \times \$0.70 = \$280{,}000$. Cash can cover the other 100 t, enough for 2,000 households. Repair the bridge, and shift back towards cash once traders can restock.
>
> **Why:** the boat grain is expensive, but money cannot carry food across a broken bridge.

#### Misconception repair: "Any hunger crisis means ship in food"

The idea feels right because hungry people need food. But "people need food" does not mean "the area lacks food". A shortage on the plate need not be a failure of production. It may be a failure of income, price or transport.

Shipping food is a strong choice when local supply cannot arrive in time. Where markets work, it can be slower, and it can undercut the farmers needed for the next harvest. An IMF guidance note makes a similar split: direct food transfers are critical in acute crises but tend to be expensive and can disrupt local markets if prolonged. [imf](https://www.imf.org/en/publications/imf-how-to-notes/issues/2026/09/16/how-to-classify-and-choose-among-food-assistance-spending-modalities-practical-guidance-on-573032)

The reverse rule, "always send cash", fails in Village A for the reason you just worked through.

#### The catch with reserves and borders

Reserves cost money to fill and store, and they can run out. Government storage can also displace private storage. One study of India's rice estimated that each tonne of public stock pushed out half a tonne of private stock. [ulb.uni-bonn.de](https://bonndoc.ulb.uni-bonn.de/xmlui/handle/20.500.11811/6623)

Closing the exit door can protect one country at others' expense. India banned most non-basmati rice exports in 2007. Between mid-2007 and mid-2008, world rice prices rose 160%, but India's rose only 7.9%. Yet when several exporters restrict sales in a market where little rice is traded across borders, anxiety can turn into panic. [openknowledge.worldbank.org](https://openknowledge.worldbank.org/bitstreams/1f388ebd-c2de-548d-b26a-a595b2cf0d7f/download)[fao](https://www.fao.org/4/al180e/al180e.pdf)

So how open to be is debated. Open trade gives access to other countries' harvests but exposes a country to their prices and bans. Some modelling finds that a well-chosen mix of storage and trade policy steadies domestic prices strongly. [openknowledge.worldbank.org](https://openknowledge.worldbank.org/bitstreams/98fc27c2-4e28-56ad-9206-cb426a3d52b4/download)

| Tool | Best when | Price and farmer side effects | Fails when |
| --- | --- | --- | --- |
| In-kind aid | Food cannot otherwise arrive | Lowers local price; can cut farm income | Delivery is slow or blocked |
| Cash | Food is there but unaffordable | Can raise price; supports local sales | Sellers cannot restock |
| Reserve release | Short gap before new supply | Restrains price; farmers receive less than in a spike | Stock runs out |
| Open imports | Home supply is short, world supply reachable | Restrains price; competes with local farmers | Exporters ban sales or routes close |

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can the same food box help hungry buyers in one village yet harm the village's farmers?

> [!check]- Answer & Why  
> The box adds food and reduces how much families need to buy, so the local price tends to fall. Buyers gain from cheaper food. Farmers who sell that food, or close substitutes for it, earn less.
>
> The effect is likely to be larger where the village is cut off, because extra food cannot easily flow out and local prices depend heavily on local supply.

> [!question] 2. Apply it to a new case  
> An island imports most of its rice. Its main supplier announces an export ban. Shops are still stocked, but prices jump 25% as people buy extra sacks. The port works, the government holds 2 months of rice, and other suppliers can deliver in 6 weeks.
>
> One minister wants to request free grain. Another wants a higher import tariff to encourage local farmers. What would you do, and what side effects would you watch?

> [!check]- Answer & Why
>
> - **Release reserve rice in measured amounts, and announce the stock and the incoming supply.** This can reduce the fear that drives hoarding.
> - **Order from other suppliers now and lower import barriers.** Six weeks fits inside 2 months of stock, but the margin is only about 2 to 3 weeks, so delays matter.
> - **Give cash to the poorest net buyers if prices stay high.** Food is in the shops, so their problem is paying for it. Watch that the extra buying does not outrun supply.
> - **Do not rely on free grain yet.** The port and shops work, so nothing shows that food must be handed out directly.
> - **Do not raise the tariff now.** It would make imports dearer during a spike. Local farmers cannot produce more before their next harvest.
>
> **Side effects:** the reserve shrinks and must be rebuilt, ideally when prices are calmer. Cheaper imports may reduce what local farmers earn, which could affect what they plant.

---

### Retention Anchors

**Core primitives**

- **In-kind food aid:** give the food.
- **Cash transfer:** give the buying power.
- **Public reserves and open trade:** keep enough food available to the country as a whole.

**Causal edges**

- Added local food → downward price pressure → buyers gain, sellers lose.
- Added cash + sellers can restock → food moves with little price rise.
- Added cash + sellers cannot restock → price rises.
- Reserve release → time gained → imports or the next harvest must fill the gap.
- Export bans → less on the world market → importers pay more.

**Boundary conditions**

- Hunger alone does not tell you which tool to use.
- A market that has food today may not restock tomorrow.
- Cash needs working sellers, a way to pay and reasonable safety.
- The best response can change as roads reopen, stocks fall or prices move.
