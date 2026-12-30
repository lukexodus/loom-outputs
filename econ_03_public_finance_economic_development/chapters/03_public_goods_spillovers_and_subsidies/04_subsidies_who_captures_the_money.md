## Subsidies: Who Captures the Money?

### Advance Organizer

The last unit showed why a government might **subsidise** something with an external benefit. A **subsidy** is government money that makes a deal cheaper for the buyer or more rewarding for the seller. This unit asks the next question: **who ends up richer because of it?** To **capture** a subsidy means to end up with that gain, whoever's name is on the payment.

We need the tax split first, because a subsidy is the same machinery run backwards.

| What you already have | One-line refresher |
| --- | --- |
| Burden split (ch01.it04) | The side that responds less to price (the less **elastic** side) bears more of a tax. |
| Time and asset prices (ch01.it05) | Responses usually grow over time, and expected future gains or losses show up in an asset's price today. |
| Who the law names (ch01.it01) | The law can pick one payer while the market shifts the burden to another. |

> [!question] Entry Prediction  
> A town has exactly 10 flats, and no more can be built this year. All are rented at $1,000 a month. The government now gives **every** would-be renter a $200 monthly **voucher**, a coupon that can only be spent on rent.
>
> What rent will landlords end up asking? (A) $800, (B) $1,000, (C) $1,200. Say why before opening.

> [!check]- Answer & Why  
> **(C) $1,200**, in this deliberately simple town.
>
> At a $1,000 rent, a renter now pays only $800 from their own pocket. More than 10 households want a flat at that price, but there are still only 10 flats. Landlords can raise the rent until the out-of-pocket cost is back to $1,000, where just 10 households want one.
>
> The renter is named on the voucher, but the landlord captures all $200.

### Concrete-to-Abstract Model

#### The street where nothing gets built

Picture that town. Every **voucher holder** can bid more than before. They are bidding for the **same few flats**. The **posted rent** (the rent the landlord asks) goes up, and there is **no new building** to soak up the extra money.

<!-- tapestry-visual:start id=ch03.it04.v1 -->
![Renters holding identical vouchers queue outside a small block of flats while the landlord puts up a higher rent card next to an empty lot with no construction.](Attachments/ch03_it04_v1.webp)
*More money chases the same doors, so the rent sign moves and the building count does not.*
<!-- tapestry-visual:end id=ch03.it04.v1 -->

That is the extreme case. Real markets usually allow **some** response: a spare room gets rented out, or a builder adds a floor. So we need a rule that splits the money.

#### The subsidy wedge

With a tax, the buyer pays more than the seller receives. A per-unit subsidy $s$ reverses this: **the seller receives more than the buyer pays.**

$$
P_s - P_b = s
$$

Here $P_b$ is the buyer's net price (after the subsidy), and $P_s$ is the seller's total receipt per unit. This gap is the **subsidy wedge**. It is a tax wedge with the sign flipped: $t = -s$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 340" role="img" width="100%" font-family="sans-serif" font-size="13">  
<title>Subsidy wedge with steep supply (svg_diagram)</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<path d="M100 20 V300 H530" />  
<path d="M250 280 L380 20" stroke-width="2.5" />  
<path d="M140 100 L500 280" stroke-width="2.5" />  
<path d="M100 100 H340 M100 180 H300 M100 200 H340 M300 180 V300 M340 200 V300" stroke-dasharray="4 4" opacity="0.6" />  
<path d="M340 100 V200" stroke-width="6" />  
</g>  
<g fill="currentColor">  
<text x="12" y="16">Price (rent)</text>  
<text x="440" y="320">Quantity (flats)</text>  
<text x="386" y="30">Supply (steep)</text>  
<text x="462" y="262">Demand</text>  
<text x="12" y="104">Ps: seller gets</text>  
<text x="12" y="178">P*: old price</text>  
<text x="12" y="208">Pb: buyer pays</text>  
<text x="352" y="142">Sellers' gain: Ps − P*</text>  
<text x="352" y="194">Buyers' gain: P* − Pb</text>  
<text x="287" y="316">Q0</text>  
<text x="333" y="316">Q1</text>  
</g>  
</svg>

Read the thick bar. It is the whole subsidy. The old price $P^*$ cuts it into two pieces: the part sellers gain and the part buyers gain.

#### Subsidy incidence: flip the sign, solve again

**Subsidy incidence** is how the subsidy's value is actually divided between the two sides. Call the demand and supply elasticities $\varepsilon_d$ and $\varepsilon_s$, both written as positive numbers.

The buyer's price changes by $\Delta P_b$. The seller's price changes by $\Delta P_b + s$, because of the wedge. The market still has to clear, so the percentage change in quantity demanded equals the percentage change in quantity supplied:

$$
-\varepsilon_d \frac{\Delta P_b}{P^*} = \varepsilon_s \frac{\Delta P_b + s}{P^*}
$$

Solving for $\Delta P_b$ gives the split:

$$
\text{Buyers' share} = \frac{\varepsilon_s}{\varepsilon_s+\varepsilon_d} \qquad \text{Sellers' share} = \frac{\varepsilon_d}{\varepsilon_s+\varepsilon_d}
$$

These are the same fractions as for a tax. This version assumes a small change in a **competitive market** (many buyers and sellers, none able to set the price alone).

|  | Tax | Subsidy |
| --- | --- | --- |
| Wedge | Buyer pays above seller receipt | Seller receives above buyer payment |
| Quantity traded | Falls or stays put | Rises or stays put |
| Less elastic side | **Bears** more | **Collects** more |

> [!question] Checkpoint: the two extremes  
> What share do buyers get if supply is completely fixed ($\varepsilon_s = 0$)? What if supply can expand without limit at the same price ($\varepsilon_s$ enormous)? Assume demand has some response to price.

> [!check]- Answer & Why  
> **Fixed supply: 0%.** The fraction is $0/(0+\varepsilon_d)$. No extra units can appear, so buyers' extra money only bids up the price. This is the 10-flat town.
>
> **Unlimited supply: close to 100%.** $\varepsilon_d$ becomes tiny next to $\varepsilon_s$, so the fraction approaches 1. Sellers add units without needing a higher price.

#### Subsidy capitalisation: the gain moves into the asset

Suppose a subsidy lets a landowner charge $90 more rent **every year, forever**, with certainty. The interest rate is 5%.

What is that extra income worth today? A bank deposit of $1,800 at 5\% also pays $90 a year forever. So:

$$
\text{Value today} = \frac{\text{yearly gain}}{\text{interest rate}} = \frac{90}{0.05} = 1{,}800
$$

The land's price rises by about $1,800. This is **subsidy capitalisation**: a stream of future subsidy gains gets built into the price of the asset that earns them.

```mermaid
flowchart TD
    A["Subsidy tied to using land"] --> B["Renters of land bid more"]
    B --> C["Yearly land rent rises"]
    C --> D["Land sale price rises now"]
    D --> E["Owner at announcement gains"]
    D --> F["Later buyer pays for the subsidy up front"]
    F --> G["If subsidy is removed, later buyer takes the loss"]
```

A later buyer collects the higher rent but has already paid for it in the purchase price. If the subsidy might end, or supply might catch up, buyers will pay less than the full $1,800.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a rent subsidy, short run and long run

The numbers are made up. Rent is $1,000. A subsidy of $200 per flat per month goes to renters. In the short run, $\varepsilon_s = 0.2$ and $\varepsilon_d = 0.8$.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find the less elastic side | Supply (0.2 < 0.8) | It predicts that landlords get most. |
| 2. Renters' share | $0.2/(0.2+0.8) = 20\%$, or $40 | The *other* side's elasticity goes on top. |
| 3. Landlords' share | $80\%$, or $160 | The two shares must add to $200. |
| 4. New prices | $P_b = 960$, $P_s = 1{,}160$ | Subtract from and add to the old rent. |
| 5. Check the wedge | $1{,}160 - 960 = 200$ | Confirms the sign is right. |
| 6. Check the market clears | Demand: $0.8 \times 4\% = 3.2\%$. Supply: $0.2 \times 16\% = 3.2\%$ | Both sides choose the same new quantity. |

**Long run:** builders have had time, and $\varepsilon_s = 3.2$. Renters now get $3.2/(3.2+0.8) = 80\%$. They pay $840, and landlords receive $1,040. The voucher is identical, but the split has reversed because supply can now respond.

#### Your turn: a farm payment

A government pays **tenant farmers** $100 a year for each hectare they farm. The market rent for land is $400. Land barely expands: $\varepsilon_s = 0.1$. Farmers' demand for rented land has $\varepsilon_d = 0.9$.

Step 1 is done: **the buyer of land use is the tenant, and the seller is the landowner.**

> [!question] Finish steps 2 to 4  
> 2. How much of the $100 does each side capture?  
> 3. What rent does the landowner now receive, and what does the tenant pay after the subsidy?  
> 4. If the gain lasts forever and the interest rate is 5%, how much does a hectare's price rise?

> [!check]- Answer & Why  
> 2. Tenant: $0.1/(0.1+0.9) = 10\%$, or **$10**. Landowner: **$90**. Land supply is the side that can hardly respond.  
> 3. Rent received: **$490**. Tenant's net rent: $490 - 100 =$ **$390**. The tenant gets the cheque, then hands most of it on through higher rent.  
> 4. $90/0.05 =$ **$1,800**. Only the captured $90 is capitalised into the land, not the full $100.

**Reality check on farms.** A model prediction still needs testing. Standard theory says landowners should get essentially all of a US farm subsidy, but Barrett Kirwan's study found that tenant farmers kept about 75 percent, with about 25 percent going to landowners. He also found that landowners captured more where local rental markets were more competitive. So check whether the competitive assumption fits before trusting the formula's exact number. [econpapers.repec.org](https://econpapers.repec.org/RePEc:ags:umdrwp:42714)[econpapers.repec.org](https://econpapers.repec.org/RePEc:ucp:jpolec:v:117:y:2009:i:1:p:138-164)

#### Misconception 1: "Whoever is named gets the full value"

The name on the payment does not settle the split. In the simple competitive model, paying the renter or paying the landlord gives the same $P_b$ and $P_s$. The evidence shows both why this matters and where the simple model needs care:

- **Housing vouchers.** One study of US metro areas found that making vouchers more generous mainly raised landlords' rents, with little gain in housing quality. [aeaweb](https://www.aeaweb.org/doi/10.1257/pol.20150176)
- **Vouchers and everyone else's rent** is disputed. Susin's 2002 study found a large transfer from unsubsidised low-income renters to landlords, while Eriksen and Ross later found no significant overall effect on market rents. [atlantafed](https://www.atlantafed.org/-/media/documents/news/conferences/2013/resilience-rebuilding/13resiliencerebuildingpaperRoss.pdf)[cbpp](https://cbpp.org/research/housing/vouchers-can-help-families-afford-homes-with-little-impact-on-market-rents)
- **Wage subsidies.** Jesse Rothstein's simulation of the US Earned Income Tax Credit, a payment to low-paid workers, estimated that each dollar spent raises workers' after-tax incomes by only 73 cents, as employers gain through lower wages. This is a model result under his chosen assumptions, not a direct measurement. [nber](https://www.nber.org/papers/w14966)
- **A case that breaks the simple prediction.** Sweden cut a tax that employers paid on young workers, which works like a subsidy for hiring them. Researchers found no rise in young workers' pay relative to slightly older workers, and youth employment up 2–3 percentage points. Firms with many young staff raised pay for all their workers. Here, who legally received the break appears to have mattered. [aeaweb](https://www.aeaweb.org/doi/10.1257/aer.20171937)

#### Misconception 2: "A $200 subsidy makes the price $200 cheaper"

In the worked example, renters' cost fell by only **$40** in the short run, even though the government paid $200 per subsidised flat. The posted rent rose by $160.

A buyer's price falls by the full subsidy only in limiting cases, such as supply that expands without limit at the same price. Also watch who is **not** subsidised: if only some renters get vouchers and rents rise, the others pay the higher rent with no help.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using the formula, explain why the side with fewer good alternatives **collects** more of a subsidy and also **bears** more of a tax.

> [!check]- Answer & Why  
> That side does not change its quantity much when the price moves. With a subsidy, the other side wants to trade more and must offer this side a better price to get it, so the gain flows to the slow responder. With a tax, the other side can pull back, while the slow responder stays in the market and absorbs the worse price. It is the same weak outside option in both cases.

> [!question] 2. Transfer: a wage subsidy  
> The wage is $10 an hour. The government pays eligible low-paid **workers** an extra $2 per hour. Workers' supply elasticity is 0.2 and employers' demand elasticity is 0.6. Assume a competitive market where all workers are eligible.
>
> (a) Find the new posted wage and the workers' take-home pay.  
> (b) Now suppose some workers in the same market are **not** eligible. What happens to them if the posted wage falls?

> [!check]- Answer & Why  
> (a) Here workers are the **sellers**. Their share is $\varepsilon_d/(\varepsilon_s+\varepsilon_d) = 0.6/0.8 = 75\%$, or $1.50. Employers get $0.50. The posted wage falls to **$9.50**, and take-home pay is $9.50 + 2 =$ **$11.50**. The common mistake is to give the "buyer" formula to whoever receives the cheque.
>
> (b) They earn the lower posted wage and get no subsidy, so they are **worse off**. With only some workers eligible, the size of the wage fall would differ from (a), so do not reuse the $0.50 without recalculating.

> [!question] 3. Transfer: removing a payment  
> Mara buys farmland after a yearly per-hectare payment is already well established. She paid a price that included its expected value. The government unexpectedly abolishes it. Is Mara a winner from the original subsidy, and who is likely to have gained?

> [!check]- Answer & Why  
> Mara is not a clear winner: she paid up front for the income she expected. The owner when the payment was introduced (or first expected) got the jump in land value. When abolition lowers the rent the land can earn, the price falls and **Mara bears the loss**. This assumes the payment had been capitalised. To check, look for land prices and rents moving when the policy changed.

### Retention Anchors

**Core primitives**

- **Subsidy wedge:** $P_s - P_b = s$, a tax wedge with the sign flipped.
- **Subsidy incidence:** buyers' share is $\varepsilon_s/(\varepsilon_s+\varepsilon_d)$, and sellers get the rest.
- **Subsidy capitalisation:** expected future captured gains are built into today's asset price.

**Causal edges**

- Less elastic side → larger share of the subsidy.
- More time for supply to respond → usually a larger buyer share.
- Lasting gain tied to a scarce asset → higher asset price → the owner at the time gains.

**Boundary conditions**

- The formula is for small changes in competitive markets.
- Partial eligibility can leave unsubsidised people paying more or earning less.
- Price-setting power, pay norms and slow contract changes can move the real split away from the prediction.

**Four questions for any scheme:** Who can least easily walk away? Over what time span? Is there a scarce asset for the gain to settle into? What price data would prove the call wrong?
