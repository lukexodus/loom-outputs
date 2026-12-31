## A Ten-Minute Fire: Nokia and Ericsson

### Advance Organizer

In *From Sand to Showroom* you saw a supply chain as firms linked in **tiers** (your direct suppliers are tier 1, their suppliers are tier 2), with goods, money and information moving between them. In *Six Days in the Suez* a ship blocked a canal for six days, and the delays spread well beyond those six days.

This unit moves the shock from a waterway to a factory. It answers one question: **when a supplier suddenly stops delivering, which buyers stop too, and for how long?**

> [!question] Entry Prediction  
> A fire at a chip factory is put out in about ten minutes. The supplier tells two phone makers to expect a delay of roughly one week.
>
> 1. Will the factory's output be disrupted for about a day, about a week, or months?
> 2. Will the two phone makers lose about the same amount?

> [!check]- Answer & Why  
> In the real case, output was disrupted for **months**, and the two buyers had very **different** outcomes. The length of a fire tells you little about how long it takes to make good products again. A buyer's loss depends on the shock and also on what that buyer does, and already holds, when it arrives.

### Intuition to Formalism (Concreteness Fading)

#### The concrete case

In March 2000, lightning led to a small fire at a Philips chip plant in Albuquerque, New Mexico. It was out within minutes. Two large customers were the Finnish phone maker **Nokia** and the Swedish phone maker **Ericsson**.

Chips are built many at a time on thin round slices of silicon called **wafers**. This happens in **clean rooms**, which are kept almost free of dust because a tiny particle can ruin a chip. The fire destroyed wafers in progress, and smoke and water contaminated the clean rooms.

According to the best-known accounts (Almar Latour, *The Wall Street Journal*, January 2001; Yossi Sheffi, *The Resilient Enterprise*, 2005):

- **Nokia** spotted trouble within days, treated it as serious and checked on the parts daily. It bought what it could from other suppliers, pressed Philips to use its other factories, and changed some designs so the parts could be made elsewhere. It largely kept producing.
- **Ericsson** got the news too, but it looked like a minor delay, and senior managers did not grasp the problem for weeks. By then spare capacity elsewhere was hard to find, and Ericsson depended on this plant for key chips. Its lost sales were widely estimated at about $400 million.

The fire was one of several causes of Ericsson's phone troubles that year.

#### Three ideas that explain the gap

**Single sourcing** means buying a particular part from only one supplier. If that supplier stops, no second stream of parts is already flowing.

**Days of cover** measures your buffer (the stock you hold in reserve) in time:

$$
\text{days of cover} = \frac{\text{stock on hand}}{\text{daily use}}
$$

A storeroom with 40,000 chips, used at 4,000 a day, holds $40{,}000 \div 4{,}000 = 10$ days of cover.

**Detection and response lag** is the time between the disruption and the arrival of replacement parts. It has two pieces:

- **Detection lag:** from the event until the people who can act know it is serious. Receiving an email does not end this lag if nobody acts on it.
- **Response lag:** from that moment until replacement parts actually reach your factory.

Picture the storeroom as a water tank.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![A water tank with its main inlet closed, draining into a factory, while a second inlet is being connected and a person watches the level gauge.](Attachments/ch01_it03_v1.webp)
*The factory runs while water remains. The race is between the tank emptying and the second pipe opening.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

In the picture, water is stock, the drain is daily use, and each inlet is a supplier. **Where the analogy breaks:** water is all alike, but parts are not. Each part has its own "tank", and one empty tank can stop the whole product.

#### Worked example: same shock, same stock

These numbers are **illustrative**, not Nokia's or Ericsson's actual figures. Two buyers each hold 40,000 chips and use 4,000 a day. Their only deliveries stop on day 0, and the supplier will be out for 60 days. All days are factory working days.

|  | Buyer A | Buyer B |
| --- | --- | --- |
| Detection lag | 3 days | 21 days |
| Response lag | 6 days | 30 days |

**Step 1: find days of cover.** Both have $40{,}000 \div 4{,}000 = 10$ days. *Why:* this is how long each can survive with no new parts.

**Step 2: find when parts arrive again.** A: $3 + 6 = 9$. B: $21 + 30 = 51$. *Why:* response cannot start until detection ends, so the two add. Both are earlier than day 60, so each buyer's alternative arrives before the old supplier recovers.

**Step 3: compare with cover.** A needs 9 days and has 10, so it never stops. B needs 51 and has 10.

**Step 4: count stopped days.** B stands idle for $51 - 10 = 41$ days. *Why:* only the part of the wait that stock cannot cover hurts.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 260" role="img" aria-label="Timeline of two buyers facing the same shock (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Same shock, same stock, different lag (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="260" fill="`#ffffff`" />  
<text x="10" y="22" font-size="14" font-weight="bold" fill="#222">Same shock, same stock, different lag (svg_diagram)</text>  
<text x="10" y="56" font-size="13" font-weight="bold" fill="#222">Buyer A</text>  
<text x="10" y="74" font-size="12" fill="#222">Stock cover</text>  
<text x="10" y="94" font-size="12" fill="#222">Notice + respond</text>  
<rect x="130" y="62" width="90" height="15" fill="`#4c78a8`" />  
<rect x="130" y="82" width="27" height="15" fill="`#f2a93b`" />  
<rect x="157" y="82" width="54" height="15" fill="`#8e6bbf`" />  
<text x="228" y="94" font-size="12" fill="#222">parts arrive day 9: no stop</text>  
<text x="10" y="122" font-size="13" font-weight="bold" fill="#222">Buyer B</text>  
<text x="10" y="140" font-size="12" fill="#222">Stock cover</text>  
<text x="10" y="160" font-size="12" fill="#222">Notice + respond</text>  
<text x="10" y="180" font-size="12" fill="#222">Line stopped</text>  
<rect x="130" y="128" width="90" height="15" fill="`#4c78a8`" />  
<rect x="130" y="148" width="189" height="15" fill="`#f2a93b`" />  
<rect x="319" y="148" width="270" height="15" fill="`#8e6bbf`" />  
<rect x="220" y="168" width="369" height="15" fill="`#d9534f`" />  
<text x="360" y="180" font-size="12" fill="`#ffffff`">41 idle days (day 10 to day 51)</text>  
<line x1="130" y1="200" x2="670" y2="200" stroke="#222" />  
<g stroke="#222"><line x1="130" y1="196" x2="130" y2="204" /><line x1="220" y1="196" x2="220" y2="204" /><line x1="310" y1="196" x2="310" y2="204" /><line x1="400" y1="196" x2="400" y2="204" /><line x1="490" y1="196" x2="490" y2="204" /><line x1="580" y1="196" x2="580" y2="204" /><line x1="670" y1="196" x2="670" y2="204" /></g>  
<g font-size="11" fill="#222" text-anchor="middle"><text x="130" y="217">0</text><text x="220" y="217">10</text><text x="310" y="217">20</text><text x="400" y="217">30</text><text x="490" y="217">40</text><text x="580" y="217">50</text><text x="670" y="217">day 60</text></g>  
<rect x="130" y="232" width="12" height="12" fill="`#4c78a8`" /><text x="147" y="243" font-size="12" fill="#222">stock</text>  
<rect x="210" y="232" width="12" height="12" fill="`#f2a93b`" /><text x="227" y="243" font-size="12" fill="#222">detection lag</text>  
<rect x="340" y="232" width="12" height="12" fill="`#8e6bbf`" /><text x="357" y="243" font-size="12" fill="#222">response lag</text>  
<rect x="470" y="232" width="12" height="12" fill="`#d9534f`" /><text x="487" y="243" font-size="12" fill="#222">idle</text>  
</svg>

#### Faded example: you finish it

> [!question] Buyer C  
> Buyer C holds 18,000 chips and uses 1,500 a day. Detection takes 5 days and response takes 14. The supplier is out for 60 days.
>
> 1. Days of cover = ____
> 2. Day replacement parts arrive = ____
> 3. Days stopped = ____
> 4. Could faster detection **alone** have prevented the stop?

> [!check]- Answer & Why
>
> 1. $18{,}000 \div 1{,}500 = 12$ days.
> 2. $5 + 14 = 19$, which is before the supplier recovers on day 60.
> 3. $19 - 12 = 7$ days.
> 4. **No.** Even with zero detection lag, response takes 14 days against 12 days of cover, leaving 2 idle days. C also needs a faster response or more stock.

#### The general rule

Let $C$ be days of cover, $D$ detection lag, $R$ response lag and $O$ the days the usual supplier's deliveries are cut off.

Parts start arriving again at whichever comes first: your alternative ($D + R$) or the old supplier's recovery ($O$). Then:

$$
\text{days stopped} = (\text{the smaller of } O \text{ and } D+R) - C
$$

If the result is zero or negative, the line does not stop.

This simple version assumes deliveries stop completely, nothing is already on the way, and the replacement covers all of daily use.

### First-Principles Mechanism & Misconceptions

#### Why ten minutes became months

The fire is the **trigger**. The disruption lasts as long as it takes to get good parts flowing again.

```mermaid
flowchart TD
    A["Small fire, out in minutes"] --> B["Smoke and water contaminate clean rooms"]
    A --> C["Wafers in progress are ruined"]
    B --> D["Clean and re-test rooms and equipment"]
    C --> E["Restart wafers from the beginning"]
    D --> E
    E --> F["Wait out the lead time: weeks per batch"]
    F --> G["Supplier output stays short for months"]
    G --> H{"Buyer: does stock outlast the wait for parts?"}
    H -- "Yes" --> I["Line keeps running"]
    H -- "No" --> J["Line stops"]
```

Recovery happens in sequence. The rooms must be fit to use before good wafers can be made, and each new wafer then needs its full **lead time** (the wait from starting an order to receiving it).

#### Misconception 1: "A small fire means a short disruption"

- **Predict:** ten minutes of flames should cost a few days.
- **Refute:** the plant's recovery took months, although the supplier's early estimate was about a week.
- **Repair:** ask what was damaged and how long it takes to **restore good output**. Treat a supplier's first estimate as uncertain, and check it again and again.

#### Misconception 2: "The same shock means the same loss"

- **Predict:** Nokia and Ericsson lost the same supplier, so they should suffer alike.
- **Refute:** their outcomes differed sharply.
- **Repair:** the shock sets $O$. Each buyer's stock, attention and alternatives shape $C$, $D$ and $R$. Alternatives can also run out, so a late buyer may find that an early one has already taken the spare capacity.

#### Three tempting shortcuts

**"The lowest unit price is the cheapest choice."** Suppose you buy 1,000,000 chips a year. One supplier charges $4.00 each. Splitting the order between two costs $4.10 each plus $50,000 a year to keep the second one approved. A severe fire happens once in 20 years and would cost $6 million with one supplier or $1 million with two.

| Average cost per year | One supplier | Two suppliers |
| --- | --- | --- |
| Purchases and upkeep | $4,000,000 | $4,150,000 |
| Expected loss | $6,000,000 ÷ 20 = $300,000 | $1,000,000 ÷ 20 = $50,000 |
| **Total** | **$4,300,000** | **$4,200,000** |

Here the higher price is cheaper overall. At once in 100 years, the totals become $4,060,000 and $4,160,000, so one supplier is cheaper on average. The answer depends on the numbers, including whether the firm could survive the severe year at all.

**"Two suppliers remove the danger."** If both of your tier-1 suppliers buy from the same tier-2 plant, one fire there can stop both. That plant is a **chokepoint**, a narrow point that much of the flow must pass through.

**"Bringing production home removes the danger."** Moving production back to your own country is called *reshoring*. The Albuquerque plant would have counted as home production for a US buyer, and it still burned. A shorter distance may cut $R$, but one plant at home is still one plant.

### Contrasting Cases

| Case | What happened | Stops? | What it teaches |
| --- | --- | --- | --- |
| Fast buyer (Nokia pattern) | Notices early, secures other supply | Largely avoided | Attention and options can offset a dependence |
| Slow buyer (Ericsson pattern) | Recognizes the problem late, few options | Yes, seriously | Lag can turn a supplier's problem into yours |
| Well-stocked slow buyer *(illustrative)* | 60 days of cover, $D = 21$, $R = 30$ | No: $51 < 60$ | A large buffer can hide a slow response |
| **Non-example:** ten-minute fire in the plant's office wing | Production and deliveries continue, so $O = 0$ | No | A fire matters only if it interrupts supply |

The third buyer survived this shock, but its habits are still slow. A response 10 days longer would push $D+R$ to 61. With a 60-day outage, it would then stand idle only if stock ran out first: the smaller of 60 and 61 is 60, and $60 - 60 = 0$. It is exactly at the edge, so a slightly longer outage and response would stop it.

### Exit Check (Unassisted Production)

Answer each before opening its block.

> [!question] 1. Mechanism recall  
> Without looking back, explain why a fire that lasted minutes could cut a chip plant's output for months. Give at least three causal links.

> [!check]- Answer & Why  
> A strong answer links: smoke and water contaminated the clean rooms; wafers in progress were lost; rooms and equipment had to be restored; new wafers then had to go through the full production lead time. The key idea is that flame duration and **recovery duration** are different quantities.

> [!question] 2. Discrimination  
> A supplier is out for 90 days. Both firms use 1,000 parts a day.
>
> - Firm P holds 30,000 parts, notices on day 2 and needs 35 more days to get replacements.
> - Firm Q holds 8,000 parts, notices on day 1 and needs 5 more days.
>
> Which firm stops, and for how long?

> [!check]- Answer & Why  
> **P stops for 7 days:** cover is 30 days, but $D+R = 37$. **Q does not stop:** cover is 8 days and $D+R = 6$. P holds almost four times as much stock and still fails, because a buffer only means something when compared with the wait it has to cover.

> [!question] 3. Novel transfer: a reshoring proposal  
> A drinks bottler uses 20,000 bottle caps a day and holds 240,000. Its one cap supplier is overseas. A manager proposes switching to one domestic supplier, saying this "removes the risk."
>
> Assume a fire at the domestic plant would cut supply for 40 days, detection would take 2 days and finding another source would take 25. A stopped day costs $50,000, and such a fire happens once in 25 years. Caps cost $0.02 each, and tied-up money could earn 10% a year.
>
> Judge the claim. Is it worth holding enough extra stock to ride out this fire?

> [!check]- Answer & Why  
> **The claim fails.** Cover is $240{,}000 \div 20{,}000 = 12$ days and $D+R = 27$, so the line stops for 15 days. The new supplier is still a single source.
>
> **Expected loss:** $15 \times 50{,}000 = 750{,}000$ dollars per fire, or $30,000 a year on average.
>
> **Extra stock:** $15 \times 20{,}000 = 300{,}000$ caps, worth $6,000. The opportunity cost of that money is $600 a year.
>
> On these figures the extra stock is clearly worthwhile. Storage and spoilage costs are not given and should be checked. The stock protects against this 15-day gap, not against every longer one.

> [!question] 4. Spiral link: the canal and the flows  
> A rerouted ship means you receive no parts for 12 days. You hold 10 days of cover.
>
> 1. If you do nothing, how long do you stop?
> 2. If you learn of the delay on day 1 and an air shipment takes 4 more days, what changes?
> 3. Which of the three flows (goods, money, information) most directly controls detection lag?

> [!check]- Answer & Why
>
> 1. $12 - 10 = 2$ days.
> 2. Parts arrive on day $1 + 4 = 5$, before stock runs out, so there is no stop (assuming the air shipment covers your use until the ship arrives). Air freight costs more, so compare that cost with the cost of 2 idle days.
> 3. **Information.** Goods can be delayed for days before the right person knows. As in the Suez case, the effect on your factory can arrive well after the event itself.

### Retention Anchors

**Primitives**

- **Single sourcing:** one supplier for a part.
- **Days of cover:** stock ÷ daily use.
- **Detection lag:** event until decision makers know it is serious.
- **Response lag:** that moment until replacement parts arrive.

**Causal edges**

- Damage → recovery work and production lead time → long supply gap.
- Wait for parts longer than cover → idle line.
- Late detection → later response, and possibly fewer alternatives left.

**Refuted**

- Small fire ≠ short disruption.
- Same shock ≠ same loss.
- Lowest price ≠ necessarily lowest overall cost.
- Two suppliers ≠ safety if they share a chokepoint.
- Reshoring ≠ automatically lower risk.
