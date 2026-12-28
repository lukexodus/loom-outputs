## What Buyers and Suppliers Would Accept: Value Before Price

### Advance Organizer

In [ch00.it01] you counted money that moved: **revenue** (price × units sold), **profit** (revenue minus all costs), **margin** (profit ÷ revenue) and **market share** (your slice of all sales).

This unit asks what sits behind those numbers. Before anyone picks a price, how much is there to share, and who can get some of it? You will use this to read any company story, because a company cannot keep money from a trade that leaves nothing to share.

> [!question] Entry Prediction  
> Mia has a spare calculator. She will not part with it for less than $8. Ben would pay up to $20 for it. He buys it for $12.
>
> Write down two answers before opening. How many dollars of **gain** did this sale create? Who got it?

> [!check]- Answer & Why  
> The sale created **$12 of gain**: $20 − $8.
>
> - Mia gets $12 − $8 = **$4**, because she received $4 more than the least she would have taken.
> - Ben gets $20 − $12 = **$8**, because he paid $8 less than the most he would have paid.
>
> If you answered "$12, to Mia", the total matches only by coincidence. $12 is the price. At a price of $15 the gain would still be $12, split $7 to Mia and $5 to Ben.

---

### Intuition to Formalism (Concreteness Fading)

#### Two electronics chains, one question

**Circuit City.** In 2007 this US retailer laid off about 3,400 store workers and set out to replace them with lower-paid new hires. A news report that December said the less experienced staff apparently led to weaker sales of accessories, warranties and installation services. The company entered bankruptcy in 2008 and was closing down by January 2009. [Circuit City to fire more than 3,400 workers +2](https://www.nbcnews.com/news/amp/wbna17837882)

**Best Buy.** Its problem was shoppers who tried products in the store, then bought them cheaper online. One response was to give brands such as Samsung their own corners inside its stores. There the brands typically paid for the fixtures and often helped pay the staff. By 2019, comparable store sales had risen for five years. [Best Buy's blueprint for surviving as a big-box retailer in the Amazon age +2](https://digiday.com/retail/best-buys-blueprint-surviving-big-box-retailer-amazon-age/)

Neither result had a single cause. Circuit City also faced larger rivals and falling sales, and Best Buy changed several things at once. Still, ask of each move: **did the shopper get more or less? Did it become easier or harder to satisfy the people supplying the work and the goods?**

To answer precisely, you need three terms.

#### The three terms

- **Willingness to pay (WTP):** the highest price a customer is willing to pay for something. One cent more and they walk away. [online.hbs.edu](https://online.hbs.edu/blog/post/willingness-to-pay-vs-willingness-to-sell)
- **Willingness to sell (WTS):** the lowest amount a seller will accept. For a worker, it is the lowest pay they will accept for a particular kind of work. For a supplier, it is the lowest price at which they will provide the goods. [hbswk.hbs.edu](https://hbswk.hbs.edu/item/a-simple-question-that-can-guide-companies-to-epic-success)
- **Surplus from a trade:** the gain compared with walking away.

$$
\text{Buyer's surplus} = \text{WTP} - \text{Price}
$$

$$
\text{Seller's surplus} = \text{Price} - \text{WTS}
$$

#### Worked Example 1: two people (made-up numbers)

A customer would pay up to $50 to fix a cracked phone screen. A repairer will not do the job for less than $20, counting parts and time. The stall charges $35.

| Step | Work | Why |
| --- | --- | --- |
| 1. Mark the buyer's limit | WTP = $50 | Above this, the customer keeps the cracked screen |
| 2. Mark the seller's limit | WTS = $20 | Below this, the repairer is better off refusing |
| 3. Is there room? | $20 is below $50 | Some price can suit both |
| 4. Does this price fit? | $35 is between them | Both say yes, so the trade happens |
| 5. Split the gain | Buyer $15, repairer $15 | $50 − $35 and $35 − $20 |
| 6. Check the total | $30 = $50 − $20 | The price drops out of the total |

```mermaid
flowchart TD
    A["Buyer's maximum: WTP"] --> C{"Is WTS below WTP?"}
    B["Seller's minimum: WTS"] --> C
    C -- "No" --> D["No price suits both: no trade"]
    C -- "Yes" --> E{"Where is the price?"}
    E -- "Above WTP" --> F["Buyer walks away"]
    E -- "Below WTS" --> G["Seller walks away"]
    E -- "Between them" --> H["Trade can happen: neither side loses"]
```

#### Worked Example 2: a shop in the middle (made-up numbers)

A shopper would pay up to $600 for a TV. The shop charges $500. It pays the supplier $400 per TV. The supplier would have accepted as little as $350.

There are now two trades, shop to shopper and supplier to shop, so there are three gains.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" width="100%" role="img" aria-label="Vertical ladder from supplier minimum 350 to buyer maximum 600, split into supplier gain 50, shop share 100 and buyer gain 100">  
 <title>One TV sale split into three gains (svg_diagram)</title>  
 <rect x="270" y="20" width="80" height="112" fill="`#3b82f6`" fill-opacity="0.35" stroke="currentColor" />  
 <rect x="270" y="132" width="80" height="112" fill="`#f59e0b`" fill-opacity="0.35" stroke="currentColor" />  
 <rect x="270" y="244" width="80" height="56" fill="`#10b981`" fill-opacity="0.35" stroke="currentColor" />  
 <g fill="currentColor" font-family="sans-serif" font-size="15">  
 <g text-anchor="end">  
 <text x="258" y="25">Buyer's maximum (WTP): 600</text>  
 <text x="258" y="137">Price: 500</text>  
 <text x="258" y="249">Shop pays supplier: 400</text>  
 <text x="258" y="305">Supplier's minimum (WTS): 350</text>  
 </g>  
 <text x="362" y="81">Buyer gains 100</text>  
 <text x="362" y="193">Shop keeps 100</text>  
 <text x="362" y="277">Supplier gains 50</text>  
 <text x="535" y="165">Total 250</text>  
 <text x="320" y="336" text-anchor="middle">One TV sale, in dollars (svg_diagram)</text>  
 </g>  
 <path d="M510 20 H522 V300 H510" fill="none" stroke="currentColor" stroke-width="1.5" />  
</svg>

This picture is widely taught as the *value stick*, with customers' WTP at one end and the WTS of employees and suppliers at the other. [cmswire](https://www.cmswire.com/leadership/better-simpler-strategy-a-blueprint-for-creating-business-value)

The shop's $100 is its **contribution per unit** on this TV (price minus variable cost). It is not yet profit, because rent and other fixed costs still have to be paid.

#### Faded Example: your turn

> [!question] Fill in the gaps  
> A household would pay up to $30 for a home cleaning. A cleaner would do it for no less than $18. An app arranges the job, charges the household $28 and pays the cleaner $20.
>
> 1. Household's surplus = ?
> 2. App's share = ?
> 3. Cleaner's surplus = ?
> 4. Total = ?

> [!check]- Answer & Why
>
> 1. $30 − $28 = **$2**
> 2. $28 − $20 = **$8**
> 3. $20 − $18 = **$2**
> 4. $30 − $18 = **$12**, which equals 2 + 8 + 2.
>
> The app takes most of the gain. Keep these numbers: they return below.

#### The abstract rule

For one trade with a company in the middle:

$$
\underbrace{(\text{WTP} - \text{Price})}_{\text{buyer}} + \underbrace{(\text{Price} - \text{Cost})}_{\text{company}} + \underbrace{(\text{Cost} - \text{WTS})}_{\text{supplier or worker}} = \text{WTP} - \text{WTS}
$$

Here **Cost** is what the company pays the supplier or worker for this one unit. Price and Cost cancel out. So, for a trade that still happens:

- **Changing a price or a wage moves gain** from one party to another.
- **Changing WTP or WTS changes how much gain exists.**

---

### First-Principles Mechanism & Misconceptions

#### Why this works

Each party can say no. A buyer agrees only if the thing is worth at least the price to them. A seller agrees only if the price is at least what they need. So a free, informed trade happens only where both conditions overlap.

WTP and WTS come from each person's situation: what they need, what else they could do, and how pleasant or risky the deal is. A safer, friendlier job can lower a worker's WTS. A more useful product can raise a buyer's WTP.

#### Where the rule has limits

- **At the exact limit**, a person is indifferent: saying yes or no is equally good.
- **Limits are personal.** The same TV has a different WTP for different shoppers, or for one shopper on a different day.
- **People can be wrong.** A buyer expecting a great TV may regret the purchase.
- **Outsiders are not counted.** A noisy workshop may harm neighbors who are not part of the trade.
- **Limits are usually hidden.** Seeing a sale at $500 tells you only that WTP was at least $500 and the seller's WTS was at most $500.

#### Misconception 1: "Price and value are the same thing"

> [!question] Predict  
> A stall sells an umbrella for $5 on a sunny day and again for $5 in a sudden storm. Did each sale create the same gain?

> [!check]- Refute & Repair  
> **Not necessarily.** A buyer caught in rain may have a much higher WTP, say $15 against $6 on a sunny day. If the seller's WTS is $3, total surplus is $12 in the storm and $3 in the sun, at the same price.
>
> **Repair:** price is where the gain is *cut*. Value created is the *distance* from WTS to WTP.

#### Misconception 2: "A sale creates value only for the seller"

> [!question] Predict  
> In Worked Example 2, the shop collects $500 and the shopper is $500 poorer. Did only the shop and supplier gain?

> [!check]- Refute & Repair  
> **No.** The shopper gave up $500 and received something worth up to $600 to them, a gain of $100. If the sale left them worse off than keeping the money, an informed buyer would not choose it.
>
> **Repair:** look at what each side gets **and** gives up, not only at where the cash goes.

#### A related trap: "Paying less means WTS went down"

Paying less changes the wage. It does not change what anyone is willing to accept. A worker whose limit is above the new pay leaves or is never hired.

**[Inference]** Circuit City can be read this way. It paid less and got less experienced staff, so a store visit was probably worth less to some shoppers. The saving on wages may have come with a fall in WTP. The sources do not measure WTP itself.

**[Inference]** Best Buy's brand corners may have raised shoppers' WTP through better displays and help. They were also a trade of their own: Samsung paid for space, gaining a way to show products without the overhead of opening its own stores. [globalnews](https://globalnews.ca/news/455339/best-buy-stores-to-feature-samsung-kiosks/)

---

### Contrasting Cases

#### Two apps that connect strangers

**Homejoy** matched households with cleaners. It ceased operations in July 2015, citing trouble staying profitable and lawsuits over how its workers were classified. A former employee also said that its best workers moved to working directly for clients. **[Unverified]** How much that last point contributed is not established. [Wikipedia](https://en.wikipedia.org/wiki/Homejoy)

It shows a real risk. Use the faded example. After the first visit, the two have met. If they deal directly at $24, the household gains $6 and the cleaner gains $6, compared with $2 each through the app.

So the app keeps them only if it keeps adding **more value than the $8 it takes**, for example through payment protection or a replacement cleaner. That added value shows up as higher WTP or lower WTS.

**Airbnb** matches guests with places to stay. In 2025 it reported $12.2 billion in revenue and $2.5 billion in net income (profit), a margin of about 21%. **[Inference]** A traveler often visits new places, so the job of finding and trusting a stranger comes back again and again. A weekly cleaner is found once. Airbnb's profit alone does not prove this explanation. [s26.q4cdn.com](https://s26.q4cdn.com/656283129/files/doc_financials/2025/q4/Airbnb_Q4-2025-Shareholder-Letter-Final.pdf)

#### Side by side

| Case | Where the gain comes from | What to check |
| --- | --- | --- |
| Weekly cleaning through an app | Large at the first match; the app's part may shrink later | Does the app still add more than it takes? |
| Stay in a new city through an app | Finding and trust may be needed each trip | Could a repeat guest go direct? |
| **Non-example:** a painter wants at least $300 for a mural; a café would pay at most $200 | None: no trade | No price fixes this unless WTP rises or WTS falls |
| **Non-example of new value:** the TV shop cuts its price from $500 to $470 | No new gain on a sale that would happen anyway | $30 simply moves from shop to shopper |

---

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening each block.

> [!question] 1. Mechanism recall  
> Why does the price not appear in the total surplus from a trade that happens?

> [!check]- Answer & Why  
> Every dollar added to the price is one dollar more for the seller and one dollar less for the buyer. In (WTP − Price) + (Price − WTS), the two Price terms cancel. Price still matters for **who gets what**, and for **whether the trade happens** if it moves outside the two limits.

> [!question] 2. Discrimination  
> For each change to a TV sale, say whether it mainly **re-splits** the gain or **changes its size**.
>
> - (a) The shop negotiates a lower payment to the supplier, still above the supplier's WTS.
> - (b) Better shift schedules make staff willing to accept less for the same work.
> - (c) The shop adds free setup worth $40 to the buyer. The installer would need at least $10 to do it.

> [!check]- Answer & Why
>
> - (a) **Re-splits.** Money moves from supplier to shop. No limit changed.
> - (b) **Changes size.** WTS fell, so the distance to WTP grew. This holds even if wages stay the same.
> - (c) **Changes size, by $30.** The buyer's WTP rises by $40, but someone must do the work, which uses up $10 of it. Counting only the $40 would ignore the other side.

> [!question] 3. Novel transfer  
> A company sells roasted coffee straight to customers online. A customer would pay up to $18 a bag. The company charges $15. It pays a farmer $6 per bag, and the farmer would accept no less than $5. Ignore roasting and shipping.
>
> - (a) Find all three gains and the total.
> - (b) The company offers only $4. What happens?
> - (c) A multi-year order makes the farmer's income steadier, so the farmer's WTS falls to $4. What changes?

> [!check]- Answer & Why
>
> - (a) Customer $18 − $15 = **$3**. Company $15 − $6 = **$9**. Farmer $6 − $5 = **$1**. Total $18 − $5 = **$13**.
> - (b) $4 is below the farmer's WTS of $5, so the **farmer refuses**. A lower offer did not create savings; it ended the trade.
> - (c) Total becomes $18 − $4 = **$14**. Now a $4 payment is acceptable, but the farmer would gain nothing compared with walking away. At $5, both farmer and company could be better off than under a $4 limit payment or the old WTS.

> [!question] 4. Spiral link to [ch00.it01]  
> Using Worked Example 2, the shop sells 200 TVs a month and has $15,000 of fixed costs. Every sale has the same limits and prices. Find the shop's profit, profit margin and break-even quantity. Then find the buyers' total surplus.

> [!check]- Answer & Why
>
> - Profit = 200 × $100 − $15,000 = **$5,000**
> - Margin = $5,000 ÷ (200 × $500) = **5%**
> - Break-even = $15,000 ÷ $100 = **150 TVs**
> - Buyers' surplus = 200 × $100 = **$20,000**
>
> Buyers gain four times the shop's profit here. A company can take part in a lot of value creation and still keep only a thin slice.

---

### Retention Anchors

**Primitives**

- **WTP:** the most a buyer will pay.
- **WTS:** the least a supplier or worker will accept.
- **Surplus:** the gain over walking away. Total = WTP − WTS.

**Causal edges**

- WTS below WTP → room for a trade.
- Price between the limits → neither side loses.
- Price or wage changes, trade continuing → the split changes.
- WTP up or WTS down → the total grows.
- A middle company takes more than it adds → the two sides have a reason to go direct.

**Refuted**

- ✗ Price equals value.
- ✗ Only the seller gains from a sale.
- ✗ Paying less is the same as lowering WTS.

**Next:** why prices get pushed down.

**Sources:** [HBS Online on WTP and WTS](https://online.hbs.edu/blog/post/willingness-to-pay-vs-willingness-to-sell) · [HBS Working Knowledge](https://hbswk.hbs.edu/item/a-simple-question-that-can-guide-companies-to-epic-success) · [Circuit City layoffs](https://www.nbcnews.com/news/amp/wbna17837882) · [Circuit City closure](https://www.tampabay.com/archive/2009/01/17/circuit-city-calling-it-quits/) · [Best Buy brand shops](https://www.startribune.com/some-of-best-buy-s-samsung-mini-shops-are-closing-others-expanding/388998631) · [Homejoy](https://en.wikipedia.org/wiki/Homejoy) (secondary source) · [Airbnb 2025 shareholder letter](https://s26.q4cdn.com/656283129/files/doc_financials/2025/q4/Airbnb_Q4-2025-Shareholder-Letter-Final.pdf)
