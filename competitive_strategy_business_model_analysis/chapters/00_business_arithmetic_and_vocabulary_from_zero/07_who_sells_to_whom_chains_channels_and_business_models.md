## Who Sells to Whom: Chains, Channels, and Business Models

### Advance Organizer

**Where you are:** This is the last unit of Chapter 0. Next, you will compare real companies that played the same game and ended up in very different places.

**What you bring:**

- **From "One Stall, One Day":** revenue is the money from sales, profit is what remains after costs, and profit margin is profit divided by revenue.
- **From "What Buyers and Suppliers Would Accept":** a trade works when the price sits between the least the seller would accept (willingness to sell) and the most the buyer would pay (willingness to pay).

**The problem this unit solves:** A company pitch says "we sell coffee" or "we're a food app." That does not tell you who pays the company, what route the product takes, or who else gets paid along the way. You need those answers before you can judge anything else about it.

> [!question] Entry Prediction  
> Two fictional coffee companies each sell a similar bag to you for $16. **Harbor Roast** sells through a supermarket. **Nimbus Beans** sells from its own website and posts the bag to you, with no supermarket.
>
> 1. Which company earns more **profit** per bag?
> 2. Of your $16 at the supermarket, does Harbor Roast keep more than half?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why  
> In the example below, **Harbor Roast earns $1.50 a bag and Nimbus loses $0.50**. Harbor also keeps less than half of the $16, even before paying its own costs.
>
> Why: removing the supermarket removes its cut, but the jobs it did (getting the bag to you and getting you to notice it) still have to be done and paid for. These numbers are invented, so this result is not a law. Direct selling can win when those jobs are cheap enough.

---

### Concrete-to-Abstract Model

#### Step 1: Follow one bag (concrete)

All figures are per bag and invented for teaching. An **importer** is a business that buys beans abroad and brings them into the country. A **roaster** cooks the raw beans and packs them.

| Handoff | Price paid |
| --- | --- |
| Importer buys raw beans from the farmer | $2 |
| Harbor Roast (the roaster) buys them from the importer | $3 |
| Supermarket buys the packed bag from Harbor | $10 |
| You buy the bag from the supermarket | $16 |

#### Step 2: Picture the chain (representational)

This ordered series of steps, from raw input to the **end user** (the person who finally uses the product), is a **value chain**. Each company in it is a **link**.

The diagram shows Harbor's route and Nimbus's route. Arrows show where the product goes. The money travels the opposite way.

```mermaid
flowchart LR
    F["Farmer<br/>keeps $2"] -->|"$2"| I["Importer<br/>keeps $1"]
    I -->|"$3"| H["Harbor Roast<br/>keeps $7"]
    H -->|"$10"| S["Supermarket<br/>keeps $6"]
    S -->|"$16"| Y["You<br/>(end user)"]
    I -->|"$3"| N["Nimbus Beans<br/>keeps $13"]
    N -->|"$16 direct"| Y
```

"Keeps" means money received minus money paid to other links. It is **not yet profit**, because each link still has its own costs. (To keep things simple, we start at the farmer and ignore what the farmer buys.)

On Harbor's route, the amounts kept add back to your price:

$$
\$2 + \$1 + \$7 + \$6 = \$16
$$

#### Step 3: Every arrow is a trade

Each handoff is a trade of the kind you already know. Suppose Harbor would accept no less than $8.50 for a bag, which covers its costs, and the supermarket would pay no more than $11. The $10 price sits between them. Harbor gains $1.50 of surplus and the supermarket gains $1. A value chain is **a string of these trades**.

#### Step 4: The route to the user

A **distribution channel** is the route by which a product or service gets from its maker to the end user.

| Channel | Route | Who owns the goods just before you buy? | Who usually sets your price? |
| --- | --- | --- | --- |
| **Direct** (often "direct-to-consumer" or DTC) | Maker → you | Maker | Maker |
| **Retail** | Maker → store → you | Store | Store |
| **Marketplace** | Seller → you, matched on another company's site or space | Seller | Usually the seller |

A retailer and a marketplace can look alike on a screen. The test is **ownership**: a retailer buys the goods and resells them, while a marketplace brings buyer and seller together without owning the goods.

#### Step 5: How money comes in

A **revenue model** is how a company gets paid: who pays, for what, and when.

| Revenue model | Who pays | For what | When |
| --- | --- | --- | --- |
| **Sale** | Buyer | An item or a one-off service | Each purchase |
| **Subscription** | Subscriber | Ongoing access or repeat delivery | Every period until cancelled |
| **Commission** (a "cut") | Usually the seller, sometimes the buyer | Arranging a trade | Each time a trade happens |
| **Advertising** | Advertiser | A chance to reach the users | Per view, click, or period |

Channel and revenue model are **separate choices**. A subscription can be sold directly or through a marketplace. With advertising, the person **using** the product may not be the one **paying**.

#### Step 6: The whole picture (abstract)

A **business model** is the full account of how a company operates and gets paid. Restate any company using this sentence:

> **[Company]** gets **[offer]** to **[end user]** through **[channel]**. It does **[its steps]** and buys **[inputs or services]** from **[others]**. **[Payer]** pays it by **[revenue model]**, and its main costs are **[costs]**.

The rule that stays true from case to case:

$$
\text{kept} = \text{money received} - \text{money paid to other links}
$$

$$
\text{profit} = \text{kept} - \text{own costs}
$$

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the coffee pair

**Step A. Restate each company.** Do this first so you know which payments exist.

- **Harbor:** gets roasted coffee to home drinkers through **retail**. It roasts and packs. The supermarket pays it by **sale**.
- **Nimbus:** gets roasted coffee to home drinkers **direct**. It roasts, packs, posts, and finds its own customers. The drinker pays it by **sale**.

**Step B. Find what each receives and keeps.** Use the price paid **to that company**. Harbor receives $10, not the $16 on the shelf.

**Step C. Subtract its own costs.** This includes every job it now does itself.

| Per bag | Harbor Roast | Nimbus Beans |
| --- | --- | --- |
| Money received | $10.00 | $16.00 |
| Paid to importer | $3.00 | $3.00 |
| **Kept** | **$7.00** | **$13.00** |
| Roasting and packaging | $4.00 | $4.00 |
| Delivery (Nimbus: postage and card fees) | $0.50 | $5.00 |
| Advertising and promotion | $1.00 | $4.50 |
| **Profit** | **$1.50** | **−$0.50** |
| **Profit margin** | $1.50 / $10 = **15%** | −$0.50 / $16 ≈ **−3%** |

**Step D. Explain the cause.** Nimbus keeps $6 more than Harbor but spends $8 more on its own costs. Harbor sends bags to stores in bulk, and shoppers are already walking past the shelf. Nimbus posts bags one at a time and pays to be noticed.

#### Misconception 1: "The brand you see keeps most of the money"

**Why it is tempting:** Harbor's name is the big thing on the bag, so the $16 feels like Harbor's.

**What actually happens:** Harbor receives $10, keeps $7 after paying for beans, and ends with **$1.50** of profit. The supermarket, whose name is not on the bag, keeps $6 before its own costs such as rent and staff.

**Repair:** Never read the money from the logo. Trace each handoff. Also remember that keeping more dollars does not guarantee more profit, as Nimbus shows.

#### Misconception 2: "A business model is just the product being sold"

Suppose Nimbus keeps the same beans and the same $16 price but switches to a monthly subscription.

Nimbus spends $18 in advertising to win each customer. A one-off buyer purchases 4 bags on average, so that is $4.50 a bag. **Assume** subscribers stay for 12 bags:

$$
\frac{\$18}{12 \text{ bags}} = \$1.50 \text{ per bag}
$$

$$
\$13 - \$4 - \$5 - \$1.50 = \$2.50 \text{ profit per bag}
$$

The product did not change, but the business model and the profit did. The subscription label alone did not cause this. The gain depends on customers **actually staying longer**, which means lower churn and more bags over each customer's lifetime.

The reverse also happens: rooms, rides, and meals are very different products, yet all can be sold through a commission marketplace.

#### Faded practice: a delivery order

A diner pays $30 through a delivery app: $24 for the meal plus a $6 delivery fee.

- The app takes a 25% commission on the meal price from the restaurant.
- The restaurant pays $8 for ingredients and $9 for kitchen staff and rent.
- The app pays the courier (the delivery rider) $7 and has $3 of other costs.

**The restaurant side is done for you:**

The restaurant sells meals through a **marketplace** and earns by **sale**. Its revenue is $24. It pays the app $6, so $18 reaches it. After $8 of ingredients it keeps $10. After $9 of its own costs, profit is **$1**, a margin of about **4%**.

> [!question] Your turn: complete the app side
>
> 1. Which revenue model or models does the app use, and who pays each?
> 2. What is the app's revenue, profit, and margin?
> 3. Check that the amounts kept by all four links add to $30.

> [!check]- Answer & Why
>
> 1. **Commission**, paid by the restaurant ($6), and a **sale** of a delivery service, paid by the diner ($6).
> 2. Revenue is $6 + $6 = **$12**. The $30 is not all the app's revenue, because most of the meal money belongs to the restaurant's sale. Profit is $12 − $7 − $3 = **$2**, and margin is $2 / $12 ≈ **17%**.
> 3. Ingredient supplier $8, restaurant $10, courier $7, app $12 − $7 = $5. Total: **$30**.
>
> The restaurant cooks the food the diner came for, yet earns half as much profit on this order as the app.

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A friend says: "Nimbus cut out the supermarket, so it must make $6 more per bag than Harbor." Explain in two or three sentences what is wrong with this.

> [!check]- Answer & Why  
> The $6 the supermarket keeps is not pure profit waiting to be collected. It pays for jobs such as holding stock, handling sales, and putting the bag in front of shoppers. Without the store, Nimbus must do or buy those jobs itself, and here its extra costs ($8) are larger than the extra money it keeps ($6).
>
> A strong answer says that **removing a link does not remove its job**, then compares costs as well as prices.

> [!question] Apply it to a new pitch  
> "**FretPal** is the future of guitar lessons!" FretPal is a free practice app, downloaded from a phone's app store. Guitar shops pay to show adverts to free users. Users can pay $10 a month to remove adverts and unlock lessons. The app store keeps 20\% of that payment. Freelance teachers, who record the lessons, get $1 per subscriber per month.
>
> In a month there are 1,000 users, of whom 50 subscribe. Shops pay $0.40 for each of the 950 free users. FretPal has $600 of fixed costs.
>
> 1. Restate FretPal's business model, including its chain, channel, and who pays by which revenue model.
> 2. Find the money reaching FretPal (after the store's cut), its profit, and its margin on that money.
> 3. What happens to profit if the store's cut rises to 30%?
> 4. Why is "guitar lessons" not a description of the business model?

> [!check]- Answer & Why  
> **1. Restatement:** Teachers record lessons → FretPal builds and packages them in an app → the app store distributes it → learners use it. The channel is a **marketplace** (the app store). Subscribers pay by **subscription**, guitar shops pay by **advertising**, and the store takes a **commission** from the subscription money.
>
> **2. Profit:**
>
> - Subscriptions: 50 × $10 = $500, minus the 20% cut ($100) = $400.
> - Advertising: 950 × $0.40 = $380.
> - Money reaching FretPal: $780.
> - Profit: $780 − $50 (teachers) − $600 (fixed) = **$130**.
> - Margin: $130 / $780 ≈ **17%**.
>
> **3. At 30%:** The cut becomes $150, so profit falls to **$80**. That is about 38% less, even though FretPal's product and users did not change. A change in another link's terms can move your profit sharply.
>
> **4. Why:** "Guitar lessons" names only part of the offer. It leaves out that almost half the money reaching FretPal ($380 of $780) comes from **shops**, not learners, and that subscriptions pass through a store that takes a cut.

---

### Retention Anchors

**Core primitives**

| Term | Question it answers |
| --- | --- |
| **Value chain** | What steps turn raw inputs into something in the user's hands, and who does each? |
| **Distribution channel** | By what route does it reach the user: direct, retail, or marketplace? |
| **Revenue model** | Who pays, for what, and when: sale, subscription, commission, or advertising? |
| **Business model** | How do offer, user, chain position, channel, payments, and costs fit together? |

**Causal edges**

- Price received − payments to other links = money kept.
- Money kept − own costs = profit.
- Removing a link → its jobs move to someone else → that someone bears the cost.
- Same product + different channel or revenue model → possibly very different profit.

**Boundary conditions**

- Real chains often branch, with many suppliers feeding one link.
- One company can do several steps, use several channels, and combine revenue models.
- Per-unit profit can change with quantity, because fixed costs are spread over more or fewer units.
- These examples show how to trace money. They do not show that retail beats direct, or that subscriptions beat sales. Run the numbers for each case.
