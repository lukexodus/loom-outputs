## Tollgates: App Stores, Retail Shelves, and Paid Search

### Advance Organizer

**Where you are.** This chapter asks where profit settles among layers, complements and channel owners. This unit looks at the party standing between a seller and its buyers.

**What you bring.**

- From *IBM versus Microsoft and Intel*: profit gathered at control points, the parts that others could not easily swap out.
- From *mattresses and razors*: skipping the store did not make customers free, because brands had to rent access through ads, often at rising cost.
- From *airlines*: many hands can take a share before profit reaches the company doing the visible work. A channel owner is one more possible leak.

**The problem solved.** A pitch says, "Our product is better and we sell online, so we keep the margin." You will learn to estimate how much of that margin the channel owner can take.

> [!question] Entry Prediction  
> Two subscription apps have the same quality, price and costs. People already know App A and would pay on its website if asked. People find App B only by browsing an app store. The store raises its commission (its percentage cut of each sale) from 30% to 40%.
>
> Which app is more likely to stop selling through the store's payment system, assuming it is allowed to? Name the one fact you relied on.

> [!check]- Answer & Why  
> **App A** is more likely to leave. Quality and costs are identical, so neither explains the difference. What differs is **how many buyers would still arrive by another route**. App B may dislike the fee just as much, but leaving could cost it most of its customers. You will put numbers on this below.

### Concrete-to-Abstract Model

#### Start with pairs

| Setting | Better placed | More exposed | What differs |
| --- | --- | --- | --- |
| App store | Netflix, which stopped offering iPhone sign-up payments to new members in 2018 | A new app found by browsing the store (illustrative) | Whether buyers will go to the seller directly |
| Online travel | Airbnb | Expedia | How much traffic must be bought |
| Store shelf | A soda that shoppers would change stores to get (illustrative) | A look-alike soda beside the store's own cola (illustrative) | Whether the store loses shoppers by dropping it |
| Direct-to-consumer | A razor brand whose buyer reorders directly | A mattress brand whose buyer may not return for years | How often access must be bought again |

The travel pair has public numbers. In 2025, sales and marketing spending was about 50% of revenue at Expedia, 30% at Booking and 21% at Airbnb. Airbnb says 90% of its business arrives directly, while Expedia reports about two thirds of bookings coming through direct channels. [hospitality](https://www.hospitality.today/article/otas-push-marketing-spend-past-20-billion-in-2025)[phocuswire](https://www.phocuswire.com/ota-marketing-spend-q2-2025)

Read this with care. Marketing covers much more than search ads, and Expedia's figure includes spending on its business-partner arm. The gap fits the model but does not prove it. [phocuswire](https://www.phocuswire.com/news/finance/ota-marketing-spend-2025)

Casper, the mattress seller from your direct-to-consumer case, shows the exposed side. It listed its shares publicly in 2020 and, after continued losses, was taken private about two years later at a much lower price. High costs of winning each customer were one important pressure.

#### Name the thing

A **gatekeeper** is whoever controls a route that sellers use to reach buyers and can set the price of passing through. That price is the **toll**: a commission, an ad bid, a shelf fee or a lower price paid to the supplier.

<!-- tapestry-visual:start id=ch07.it03.v1 -->
![Left: many similar carts queue at one bridge to a market town while the toll keeper raises the fee. Right: a second bridge splits the carts and the fee is lowered.](Attachments/ch07_it03_v1.webp)
*A crowded single route lets the toll rise; a second route that works limits it.*
<!-- tapestry-visual:end id=ch07.it03.v1 -->

**How the picture maps.** The town is your buyers, the bridge is the channel, the queue is rival sellers, and the second bridge is another route such as your own website or a rival retailer.

**Where the picture breaks.**

- Real gatekeepers often create value too, by bringing buyers, trust and payment handling.
- Tolls may be set by bidding instead of by a keeper choosing a number.
- A retailer can also open its own stall inside the town.

Those last two need names:

- An **auction for customer access** is a sale of attention or position to competing bidders, as when sellers bid to appear at the top of search results.
- A **private label** is a product sold under the retailer's own brand, such as a supermarket's own cereal. It competes for the same shelf as your brand. In the US, store brands reached 21.3% of dollar sales in 2025, up from 19.1% in 2021, according to their trade association. [theshelbyreport](https://theshelbyreport.com/2026/01/20/u-s-private-label-sales-hit-record-282-8b-in-2025/)

#### The structure

```mermaid
flowchart LR
    M["Seller's gain per sale through the gate"] -->|raises| C["Highest toll the seller will accept"]
    R["Other routes buyers will really use"] -->|lowers| C
    Q["Close rivals wanting through"] -->|pushes up| T["Toll actually paid"]
    P["Gatekeeper's private label"] -->|pushes up| T
    C -->|caps| T
    T -->|shrinks| K["Seller's margin"]
```

#### The invariant

**A gatekeeper cannot keep charging more than the seller would lose by walking away.** This is the capture ceiling applied to a channel.

$$
\text{Toll ceiling} = M - r \times A
$$

- $M$: contribution per sale through the gate, **before** the toll
- $A$: contribution per sale through the best other route
- $r$: the share of buyers who would still buy from you by that route (0 means none, 1 means all)

If there is no usable other route, $r = 0$, and the gatekeeper could in principle take all of $M$.

The ceiling is only the maximum. Where the actual toll lands below it depends on how easily the gatekeeper can replace **you**.

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: the two apps

The numbers are illustrative. A 30% rate matches Apple's US standard, though small developers and subscriptions past their first year pay 15%. [futigo](https://futigo.io/insights/google-play-vs-app-store-fees-2026)

Each app charges $10 a month, with $1 of variable cost. On its own website, payment handling costs $0.40.

**Step 1: find $M$,** because this is the most there is to fight over.  
$M = 10 - 1 = \$9$

**Step 2: find $A$,** because leaving only helps if the other route earns money.  
$A = 10 - 1 - 0.40 = \$8.60$

**Step 3: estimate $r$,** because a richer route is useless if buyers do not follow. Suppose $r = 0.9$ for App A and $r = 0.4$ for App B.

**Step 4: compute each ceiling.**

- App A: $9 - 0.9 \times 8.60 = \$1.26$, or 12.6% of the price
- App B: $9 - 0.4 \times 8.60 = \$5.56$, or 55.6% of the price

**Step 5: compare with the toll.** A 30% toll is $3. App A does better leaving. App B does better staying, even at 40\% ($4). Same quality and same costs give different power to say no.

#### Worked example 2: why crowding raises an auction toll

Sellers bid for one top search slot for "running socks." Assume a simplified auction: the highest bidder wins and pays about what the second-highest bid.

Each seller will bid up to what a click is worth to it: the **share of clickers who buy** times the **contribution per sale**.

| Situation | Value of a click | Price per click | Winner keeps |
| --- | --- | --- | --- |
| A and B are look-alikes | $1.00 each (5\% × $20) | about $1.00 | $0 |
| Better seller C joins | C: $1.60 (8\% × $20) | about $1.00 | $0.60 |
| D arrives and matches C | C and D: $1.60 | about $1.60 | $0 |

**Why.** A winner keeps only its lead over the next-best bidder, which is its added value. More bidders make a close runner-up more likely. Closeness matters more than headcount: a thousand weak rivals can leave a strong seller with a margin, while one equal rival can erase it.

Real search-ad auctions also weigh how relevant and clickable an ad is. Quality can therefore lower what you pay, but it does not make access free.

#### Faded example: the shelf

A grocer carries two cereals. Each brand earns $2.00 per box before any shelf fee or price cut ($M$). Each would also earn $2.00 selling through other stores ($A$).

- **Famous brand:** 80% of its buyers would get it elsewhere. Ceiling $= 2.00 - 0.8 \times 2.00 = \$0.40$.
- **Unknown brand:** only 20% would.

> [!question] Your turn
>
> 1. Calculate the unknown brand's toll ceiling.
> 2. The grocer launches a private label similar to the unknown brand. Does the ceiling change? Does the toll actually charged change?

> [!check]- Answer & Why
>
> 1. $2.00 - 0.2 \times 2.00 = \$1.60$. The grocer could take up to 80% of the brand's contribution per box.
> 2. Holding $r$ fixed, the **ceiling stays $1.60**, because it depends on the brand's alternatives. The **actual toll is likely to move toward $1.60**, because the grocer now loses less by dropping the brand. If the private label also reduces how many shoppers want the brand, its sales fall as well.
>
> The common error is to mix up the two sides: your other routes set the maximum, while the gatekeeper's other options affect how close it can get.

#### Misconception repair

**"The internet removes intermediaries."** It removes some and creates others. A brand can cut out a shop and then depend on a search page, a marketplace or an app store. Cutting out one middleman is disintermediation; it does not guarantee a free path to the buyer.

**"A better product always escapes the toll."** A percentage commission takes its cut from good and bad products alike. In an auction, quality protects only your lead over the runner-up. Quality helps you escape when it becomes something that changes behavior, such as buyers asking for you by name, returning directly or following you elsewhere.

| Tempting shortcut | Why it fails |
| --- | --- |
| "We run operations better, so we will keep outbidding." | Once rivals copy the improvement, their bids rise too, and the gain can pass to the gatekeeper. Operational effectiveness alone is not strategy. |
| "We got to the keyword or shelf first." | Ad slots are auctioned again and again, and retailers review shelves. Being first keeps nothing unless it builds repeat demand or switching costs. |
| "The gatekeeper has network effects, so its toll is safe." | Cheap multi-homing or a newly opened route can weaken it. Test the routes instead of assuming. |

#### A real second bridge, with a catch

App store rules have been changing. These are the positions as of late 2026.

- **US:** since April 2025, apps can link to outside payment with no Apple commission. This may not last: an appeals court ruled in December 2025 that Apple can charge something, and the Supreme Court has agreed to review part of the dispute. [blog.funnelfox.com](https://blog.funnelfox.com/apple-app-store-fees-2026-eu-dma/)[futigo](https://futigo.io/insights/google-play-vs-app-store-fees-2026)
- **EU:** since October 2026, Apple charges 26% on its in-app payments and 15% on purchases completed through a link to the web, with 15% in-app for most developers. [apple](https://www.apple.com/newsroom/2026/08/apple-announces-changes-for-apps-in-the-european-union/)

In the EU, then, the link is a second bridge **where the same keeper still collects**. For a developer already paying 15% in the app, the headline rate may offer little or no saving. Count a route as independent only after checking who can charge on it.

### Exit Check (Production & Transfer)

> [!question] Judge an unseen pitch  
> "We sell calming chews for dogs, bought monthly, through one large online marketplace. Our recipe is better. We will be first to buy ads for 'calming dog chews,' so the marketplace cannot squeeze us."
>
> Per sale, contribution before marketplace tolls is $18. On the company's own website it would be $16. Today about 15% of buyers would follow the company there. The marketplace has just launched its own-brand chew.
>
> 1. Calculate the toll ceiling.
> 2. Explain who is likely to capture the value, and why the pitch's claims do not settle it.
> 3. Propose one counter-move, say what evidence would show it works, and recalculate if the share following rises to 60%.

> [!check]- Answer & Why  
> **1. Ceiling:** $18 - 0.15 \times 16 = \$15.60$, or about 87% of the contribution per sale.
>
> **2. Likely capture:** the marketplace is in a strong position to take much of the value.
>
> - Buyers have little habit of coming directly, so leaving would lose most sales.
> - A better recipe helps only as far as shoppers can tell, care and cannot get the same from a rival.
> - Being first to bid gives no lasting hold, since rivals can outbid later.
> - The own-brand chew gives the marketplace a substitute it controls, which can push the actual toll toward the ceiling or draw shoppers away.
>
> "Cannot squeeze us" is therefore unsupported. The ceiling is not a forecast that the fee will be $15.60; it shows how much room exists.
>
> **3. Counter-move:** build direct repeat buying, for example with a reorder plan on the company's site that owners value. Check marketplace rules first, because they may restrict steering buyers elsewhere.
>
> **Evidence:** a growing share of buyers reorders directly and stays for several months, without depending on a fresh ad each time or on discounts that wipe out the gain.
>
> **At 60%:** $18 - 0.6 \times 16 = \$8.40$. The room for the toll falls by $7.20 per sale. That improves bargaining power, but it does not prove a moat. The company must still pass the benefit-and-barrier test: why can't the marketplace brand or another seller win the same loyalty?

### Retention Anchors

**Core primitives**

- **Gatekeeper:** controls a route to buyers and can price passage.
- **Auction for customer access:** rivals' bids set the price of being seen.
- **Private label:** the retailer's own brand competes with its suppliers.

**Causal edges**

- More usable independent routes → lower toll ceiling.
- Closer rivals → higher auction price → less left for the winner.
- Easier replacement of a seller → actual toll can move closer to the ceiling.
- Buyers who seek you out and return directly → more power to refuse.

**Boundary conditions**

- A route counts only if buyers will use it and it earns money.
- A second route controlled by the same gatekeeper may carry its own toll.
- A toll is not automatically unfair or wasteful; the channel may bring sales you could not get alone.
- Quality matters most when rivals cannot match it and buyers act on it.
- $M - rA$ is a one-period simplification. For subscriptions or repeat purchases, compare customer lifetime value and acquisition cost on each route.

**One question to carry forward:** *If this channel shut you out tomorrow, how many buyers would still find you, and how much would the channel miss you?*
