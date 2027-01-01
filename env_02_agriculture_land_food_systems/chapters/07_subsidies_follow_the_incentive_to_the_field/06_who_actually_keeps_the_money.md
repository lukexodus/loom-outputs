## Who actually keeps the money?

### Advance Organizer

So far in this chapter you have followed subsidies into the field. A **subsidy** is government support that makes something cheaper to buy or more rewarding to sell. This unit follows the **money** to find who is richer once everyone has adjusted.

Three short refreshers:

- **Fertilizer in Malawi and the North China Plain:** cheaper fertilizer adds much more food where fields get little of it than where they are already over-supplied.
- **Quotas and tariffs:** limiting imports can raise the home price, so growers gain and food buyers pay.
- **Payments and insurance:** money can reach farmers even when it is not tied to how much they grow.

Four groups matter here:

- the **tenant**, who farms land owned by someone else
- the **landowner**, who charges the tenant **rent** for using it
- the **supplier**, who sells seed, fertilizer or equipment
- the **consumer**, who buys the food

> [!question] Entry Prediction  
> A government starts paying $100 per hectare every year to whoever grows a crop. Amina rents one hectare. More families want to rent fields than there are fields. A few years later, who is most likely to be $100 a year better off: Amina, her landowner or food buyers? Commit to one and give a reason.

> [!check]- Answer & Why  
> **Most likely the landowner.** The payment makes every field more rewarding to farm, so families competing for fields can offer more rent. The government pays Amina, but her rent can rise until the gain has passed to the owner. This depends on conditions you will test below.

### Intuition to Formalism (Concreteness Fading)

#### Worked example 1: the payment that turns into rent

The numbers are invented to show the mechanism. Amina grows 3 tonnes on her hectare and sells at $200 per tonne.

| Per hectare, per year | Before | Just after payment starts | After rents adjust |
| --- | --- | --- | --- |
| Crop revenue | $600 | $600 | $600 |
| Government payment | $0 | $100 | $100 |
| Costs other than rent | $350 | $350 | $350 |
| Rent | $200 | $200 | **$300** |
| Amina keeps | $50 | **$150** | $50 |

1. **At first Amina gains.** Her rent was agreed before the payment existed.
2. **Other families notice.** Suppose they are willing to farm this field if they can keep $50 for their work.
3. **They bid.** With the payment, a field leaves $350 before rent, so a rival can offer up to $300.
4. **The supply of fields does not grow.** The extra demand cannot be met with new land, so it raises the price of existing land.
5. **Amina must match the bid or leave.** The $100 is now the landowner's.

This is **absorption into land rents**: a benefit tied to farming land gets built into the price of using that land. It takes time, because leases are renegotiated only now and then. It can also raise the **sale price** of land, so a new farmer pays up front for the expected payments.

#### Worked example 2: the voucher that raises the shelf price

Fertilizer costs $40 a bag. The government gives farmers a voucher (a coupon) worth $20 a bag. The village has one dealer with limited stock, and the dealer raises the price to $52. The dealer's own cost per bag is unchanged.

| Per bag | Before | After |
| --- | --- | --- |
| Shop price | $40 | $52 |
| Voucher | $0 | $20 |
| Farmer pays | $40 | $32 |

- The farmer gains $40 - 32 = 8$ dollars.
- The dealer gains $52 - 40 = 12$ dollars.
- Together that is the $20 voucher. The farmer got 40% and the dealer 60%.

The voucher raises what farmers can pay. With no rival shop and no extra stock, the dealer can charge more without losing all the buyers. This is **capture by input suppliers**: sellers of seed, fertilizer or machinery keep part of the subsidy through a higher price.

#### The picture

```mermaid
flowchart TD
    G["Government pays for support"] --> F["Grower: tenant or owner-farmer"]
    F -->|"higher rent"| L["Landowner"]
    F -->|"higher input price"| S["Input supplier"]
    F -->|"extra harvest lowers crop price"| C["Food consumer"]
    F -->|"whatever is not passed on"| K["Grower keeps"]
```

Each arrow leaving the grower is a **price** that may move. If it does not move, nothing travels along that arrow.

#### The rule

**Incidence** means who really gains (or, for a tax, who really loses) after prices and behaviour adjust. It can differ completely from who receives the payment.

For a per-unit subsidy, on units that would have been bought anyway, with the seller's costs unchanged:

$$
\text{subsidy per unit} = \text{buyer's saving per unit} + \text{seller's price rise per unit}
$$

For a yearly payment per hectare that rents respond to:

$$
\text{landowner's share} = \frac{\text{rise in rent per hectare}}{\text{payment per hectare}}
$$

"Rise in rent" means the rise **caused by the payment**. Rents also change for other reasons, such as a better crop price, so you need a comparison: similar land without the payment.

#### Faded example: follow the whole chain

A voucher worth $10 a bag is given to whoever farms a field. The shop price rises from $30 to $34. The farmer uses 2 bags per hectare before and after.

> [!question] Step 1  
> Per bag, how much does the farmer gain, and how much does the supplier gain?

> [!check]- Answer & Why  
> The farmer now pays $34 - 10 = 24$ dollars instead of 30, a gain of **$6**. The supplier gains $34 - 30 =$ **$4**. They add to the $10 voucher.

> [!question] Step 2  
> Rent then rises by $9 per hectare because of the voucher. Per hectare, who ends up with the government's money?

> [!check]- Answer & Why  
> The government pays $2 \times 10 = 20$ dollars. The supplier gets $2 \times 4 = $ **$8**. The tenant first saves $2 \times 6 = 12$ dollars, then loses $9 to rent, keeping **$3**. The landowner gets **$9**. Check: $8 + 3 + 9 = 20$. The tenant holds the voucher but ends with only 15% of it.

### First-Principles Mechanism & Misconceptions

#### Why the money moves

A subsidy makes someone willing to pay more for something: a field, a bag or a season's water. What happens next depends on two questions.

1. **Can more of that thing appear?** If supply can expand easily, extra demand mostly brings more of it. If supply is stuck, extra demand mostly raises its price.
2. **Who has other options?** Many renters chasing few fields favours owners. Many shops with full warehouses chasing the same farmers favours farmers.

The gain tends to drift toward whoever controls what is **hard to get more of** and **hard to replace**.

| Price to watch | It moves more when | It moves less when | Who gains if it moves |
| --- | --- | --- | --- |
| Rent rises | Fields are scarce, many renters compete, payment is expected to last | Few renters, spare land, short-lived payment | Landowner |
| Input price rises | Few sellers, stock cannot expand in time | Many competing sellers, plentiful stock | Supplier |
| Crop price falls | Support adds much output to a market cut off from outside supply, and buyers cannot cut back or add much | Output barely changes, or the price is set in a large world market | Consumer |

The third row runs in the opposite direction: consumers gain when a price **falls**. A larger harvest must also actually reach them. A blocked road or an export sale can mean local buyers see little change.

One more limit: the shares need not add up to everything the government spends. A very cheap input can lead farmers to buy extra units that are worth less to them than those units cost to supply. Part of the spending is then used up without making anyone equally better off.

#### Predict, refute, repair

> [!question] Predict  
> "This payment goes straight into tenants' bank accounts, so tenants are the ones who benefit." What single observation over the next few years would most seriously challenge this claim?

> [!check]- Answer & Why  
> Rents on supported land **rising compared with similar unsupported land**, by close to the payment. The bank record shows only where the money arrived first. It says nothing about what the tenant then had to pay to keep the field.

**The misconception:** whoever receives a subsidy is the one who benefits.

**The refutation:** in the examples above, the recipient kept $0 of a $100 payment, and later $3 of a $20 voucher.

**The repair:** start with the recipient, then check every price connecting that person to someone else.

Do not swing to the opposite error and assume landowners always take everything. Standard theory predicts that, but measurements often find less. In one US study, tenants kept about 75% of the subsidy and landowners about 25%. A later study using field-by-field records put the landowners' share at 10 to 25 cents per dollar. The published version of the first study found that landowners captured more where the rental market was more competitive. These are US results, not a fixed share for every country. [econpapers.repec.org +2](https://econpapers.repec.org/RePEc:ags:umdrwp:42714)

### Contrasting Cases

#### Case A: money paid to a company, gain reaching farmers

In India, farmers buy urea (a common nitrogen fertilizer) at a government-set price, ₹242 per 45 kg bag before taxes and a coating charge, as of March 2026. The government pays the manufacturer the gap between the cost of supplying it and what the manufacturer gets from the sale. [pib](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2244743)[rsdebate](https://rsdebate.nic.in/bitstream/123456789/758632/1/PQ_267_11032025_U1299_p213_p214.pdf)

The company receives the payment, but the price limit is designed to pass the saving to the buyer. This works only as far as bags are available and really sold at that price. A dealer who overcharges, or diverts bags to other users, captures part of the gain.

#### Case B: money aimed at farmers, gain partly reaching suppliers

Research summarised in a review of African fertilizer programmes suggests that when subsidies are open to all farmers, much of the benefit goes to better-off households and to suppliers who keep part of the saving. This is a finding about particular settings. Competition and programme design can change it. [link.springer.com](https://link.springer.com/chapter/10.1007/978-3-030-42148-9_5)

#### Non-example: a benefit rivals cannot bid for

Suppose a yearly payment belongs to Amina personally, whichever field she farms or even if she farms none. A rival who takes her field does not get it, so the payment does not raise what rivals can offer. Her landowner has much less route to capture it through competition. A landowner who knows about it and has unusual power over her could still demand more.

|  | Rival gets the same benefit by taking the field? | Pressure on rent |
| --- | --- | --- |
| Payment to any grower of the field | Yes | Strong if fields are scarce |
| Payment tied to Amina herself | No | Weak |

An **owner-farmer** is a different boundary case. Grower and landowner are the same person, so higher land value stays with them. The next person to buy or rent that land may pay for it.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> In four links or fewer, explain how a per-hectare payment to tenants can end up with landowners.

> [!check]- Answer & Why  
> Payment makes each field more rewarding → renters can offer more for it → fields cannot easily be added → competition raises rent. The tenant still receives the payment but hands the gain on as rent.

> [!question] 2. Discrimination  
> Two districts get the same fertilizer voucher. District P has one dealer and late, limited deliveries. District Q has many competing dealers with full warehouses. Where are farmers likely to keep more of it? What would you measure?

> [!check]- Answer & Why  
> **District Q.** A dealer who raises the price there loses customers to rivals who have bags to sell. Compare the change in shop price with that in a similar district without vouchers, allowing for transport and import costs. A price rise alone does not prove capture, because the dealers' own costs may have risen.

> [!question] 3. Novel transfer  
> A government pays half the cost of greenhouses. Only two approved firms may build them. Greenhouses stay on the field, tenants compete for scarce plots near a city, and the vegetables are sold mainly in that city. Who could gain, and through which price?

> [!check]- Answer & Why
>
> - **Builders** gain if they raise the price of a greenhouse, since there are only two.
> - **Landowners** gain if plots with subsidised greenhouses, or plots eligible for them, command higher rent.
> - **Consumers** gain if output rises enough to lower city vegetable prices.
> - **Tenants** keep what remains of their savings and extra earnings after paying higher rent, allowing for any fall in the price of their vegetables.
>
> The setup identifies possible routes, not their sizes. You would need building prices, rents and vegetable prices, each against a sensible comparison.

> [!question] 4. Spiral link: free pumping power in Punjab  
> A tenant rents a field with an electric pump connection that gets free power. Connections are hard to obtain. Who might gain from the free power, and why might the water table still be treated carelessly?

> [!check]- Answer & Why  
> The **landowner** may capture part of the gain by charging more for a connected field, because the connection is scarce and comes with the land. The tenant gains only to the extent that extra crop earnings and saved fuel or power costs exceed the extra rent. This is a prediction from the mechanism, not a measured Punjab share.
>
> Free power makes one more hour of pumping cost the user very little. A tenant with a short lease also has little reason to save water for later years. The falling water table can burden neighbours with shallow wells, future farmers and the owner's later land value.

### Retention Anchors

**Primitives**

- **Incidence:** who really gains after adjustment.
- **Absorption into land rents:** a land-linked benefit becomes a higher price for using land.
- **Capture by input suppliers:** sellers keep part of a subsidy through higher prices.

**Causal edges**

- Payment follows the field + scarce fields + competing renters → higher rent → landowner gains.
- Voucher + few sellers or stuck supply → higher input price → supplier gains.
- Much more output + a market cut off from outside supply → lower food price → consumer gains.

**Refuted misconception**

- "The recipient is the beneficiary." The payment shows where money **arrives**. Rents, input prices and crop prices help show where the gain **ends up**.

**Four-second check:** *Who got it? Which price moved? Compared with what?*
