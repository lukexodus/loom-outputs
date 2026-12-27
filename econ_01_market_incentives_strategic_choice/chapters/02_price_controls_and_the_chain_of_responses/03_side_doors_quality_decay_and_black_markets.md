## Side Doors: Quality Decay and Black Markets

### Advance Organizer

**Where this fits:** price cap → shortage → rationing without price → **owners and tenants change the deal itself** → next, how strongly buyers respond.

**Problem it solves:** a rent law can fix the number written on the lease. It does not automatically fix what the tenant gets, what else she pays, or whether the flat stays for rent.

**Refreshers**

- **Deciding at the margin:** take one more action only if its extra benefit covers its extra cost.
- **Rationing without price:** when a cap creates a shortage, queues, search and personal connections help decide who gets a unit.

**Three side doors**

| New idea | Plain meaning | Housing example |
| --- | --- | --- |
| Quality as a hidden price | You pay the same money for less | Repairs are skipped |
| Side payments and black markets | Extra payment outside the legal price, or trade on forbidden terms | **Key money:** a fee demanded just to get the keys |
| Exit to uncontrolled uses | The owner moves the property somewhere the rule does not reach | A flat becomes a **condo** (a unit sold to someone who owns it) |

The link back to *Four Markets That Surprise Us* is a habit: look past the headline rule to what people do next.

> [!question] Entry Prediction  
> Market rent is $1,000. A city caps it at $700. Maya gets a capped flat. Over her stay, what is the most likely result?
>
> - A. She gets the same flat and pays $300 less, with nothing else changing.
> - B. She pays $700 on paper, but may bear other costs in money, quality or time.
> - C. The owner simply ignores the law and charges $1,000.

> [!check]- Answer & Why  
> **B.** The cap creates a gap between the legal rent and what renters are willing to pay for the few flats available. That gap gives people a reason to adjust whatever the law does not control or cannot enforce. A can happen for a particular tenant with a well-protected lease, but it is not guaranteed. C is only one possible route, and it carries legal risk.

### Intuition to Formalism

#### 1. Concrete: one flat, three changes

Maya's lease says $700. Then:

1. The broken heater stays broken.
2. A friend looking next door is asked for $3,600 in key money.
3. The building across the street stops renting and sells its flats.

None of these changes the legal rent. All of them change the housing market.

#### 2. Representational: find the room for hidden charges

Let $P$ be monthly rent and $Q$ the number of flats.

- Demand (renters ranked by willingness to pay): $P = 1600 - Q$
- Supply (flats ranked by marginal cost, including what else the owner could do with them): $P = 400 + Q$

| Step | Calculation | Why this step |
| --- | --- | --- |
| Market-clearing point | $1600 - Q = 400 + Q$, so $Q = 600$, $P = 1000$ | Gives the no-cap benchmark |
| Flats offered at $700 | $700 = 400 + Q$, so $Q = 300$ | Owners decide how many to offer |
| Flats wanted at $700 | $700 = 1600 - Q$, so $Q = 900$ | Shows a shortage of 600 |
| Value to the 300th renter | $1600 - 300 = 1300$ | Only 300 flats exist at the cap |
| Room for hidden charges | $1300 - 700 = 600$ per month | That renter would bear up to this much more |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 370" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Rent cap and the room for hidden charges (svg_diagram)</title>  
<text x="270" y="18" text-anchor="middle" fill="currentColor" font-weight="bold">Room for hidden charges (svg_diagram)</text>  
<path d="M60 35 V320 H500" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="40" x2="480" y2="215" stroke="`#3b82f6`" stroke-width="2.5" />  
<line x1="60" y1="250" x2="480" y2="75" stroke="`#10b981`" stroke-width="2.5" />  
<line x1="60" y1="197.5" x2="480" y2="197.5" stroke="`#ef4444`" stroke-width="2.5" />  
<line x1="186" y1="92.5" x2="186" y2="197.5" stroke="`#f59e0b`" stroke-width="5" />  
<path d="M186 92.5 H60 M186 197.5 V320 M312 145 V320 M438 197.5 V320 M312 145 H60" fill="none" stroke="currentColor" stroke-dasharray="4 4" opacity="0.45" />  
<circle cx="186" cy="92.5" r="4" fill="`#f59e0b`" />  
<circle cx="312" cy="145" r="4" fill="currentColor" />  
<g fill="currentColor">  
<text x="52" y="96" text-anchor="end">1300</text>  
<text x="52" y="149" text-anchor="end">1000</text>  
<text x="52" y="202" text-anchor="end">700</text>  
<text x="52" y="254" text-anchor="end">400</text>  
<text x="186" y="336" text-anchor="middle">300</text>  
<text x="312" y="336" text-anchor="middle">600</text>  
<text x="438" y="336" text-anchor="middle">900</text>  
<text x="290" y="358" text-anchor="middle">Number of flats</text>  
<text x="8" y="30">Monthly rent</text>  
<text x="486" y="219">Demand</text>  
<text x="486" y="78">Supply</text>  
<text x="486" y="201">Cap</text>  
<text x="196" y="90">Hidden-charge room: 600</text>  
<text x="312" y="215" text-anchor="middle">Shortage: 300 to 900</text>  
</g>  
</svg>

The orange bar is **room**, not a guaranteed charge. It is what *could* be squeezed out if only 300 flats are available.

#### 3. Abstract: the invariant rule

$$
\text{Full price} = \text{legal rent} + \text{side payments} + \text{value of lost quality} + \text{search and waiting costs}
$$

Measure every term per month, against the same original-quality flat.

**Exit works differently.** It is not another fee on Maya's flat. It reduces how many flats are available to renters.

### First-Principles Mechanism & Misconceptions

#### Door 1: Quality as a hidden price

**Worked example.** A repair costs the owner $100 a month. A tenant values it at $120 a month.

| Question at the margin | No cap | Binding cap with a queue |
| --- | --- | --- |
| Extra rent the repair can bring | Up to $120 | $0 |
| Extra cost | $100 | $100 |
| Owner's choice on these numbers | Repair | Skip |

**Why:** under the cap, the owner cannot charge for the improvement, and the flat fills without it.

If the repair is skipped, Maya pays $700 and also loses $120 of value. Her full price for original-quality housing is **$820**, before any other costs. No extra money reaches the owner; the owner gains by spending $100 less.

#### Door 2: Side payments and black markets

**Worked example.** Maya is also asked for $3,600 in key money. She expects to stay 24 months, and searching cost her $480. Ignore interest.

| Component | Monthly amount | Why |
| --- | --- | --- |
| Legal rent | $700 | Written on the lease |
| Lost repair | $120 | Value she no longer receives |
| Key money | $150 | $3,600 ÷ 24 |
| Search cost | $20 | $480 ÷ 24 |
| **Full price** | **$990** | Far above the $700 label |

**Would the owner risk asking?** Suppose key money is illegal, the chance of being caught is 10%, and the fine is $10,000. The chance-weighted fine is $0.10 \times 10{,}000 = \$1{,}000$, which is less than the $3,600 gained. On money alone, the owner asks. At a 50\% chance, the expected fine is $5,000, so the owner does not.

A **black market** is trade on terms the law forbids. Not every side door is one: a permitted fee or a lawful sale is not black-market trade.

#### Door 3: Exit to uncontrolled uses

**Worked example.** Selling the flat as a condo is worth $750 a month to the owner, after conversion costs. Full upkeep costs $150 a month; upkeep without the repair costs $50. Assume enforcement is weak enough to ignore.

| Owner's option | Monthly gain after upkeep |
| --- | --- |
| Rent at market rate, before the cap | $1000 - 150 = \$850$ |
| Capped rent, full repairs | $700 - 150 = \$550$ |
| Capped rent, skip repair | $700 - 50 = \$650$ |
| Capped rent, skip repair, take key money | $700 + 150 - 50 = \$800$ |
| Convert and sell | **$750** |

Before the cap, renting beats selling. After it, the owner sells **unless both side doors** keep renting worthwhile.

This gives a second-order effect: enforcing the key-money ban alone leaves $650 from renting, so this owner converts. Closing one door can push an owner through another.

On the graph, this is a **movement along** the supply curve. The lower legal price makes the other use the better choice for some flats.

#### The causal map

```mermaid
flowchart TD
    A["Binding rent cap"] --> B["Shortage"]
    A --> C["Legal rent earns owner less"]
    B --> D["Renters compete for scarce flats"]
    D --> E["Skip repairs: flat still fills"]
    D --> F["Demand key money or extra fees"]
    C --> G["Convert or redeploy the property"]
    E --> H["Full price rises above legal rent"]
    F --> H
    G --> I["Fewer flats for rent"]
    I --> B
```

#### Faded example

> [!question] Complete the chain  
> A flat's market rent was $1,300 and is now capped at $900. Full upkeep costs $200 a month. Skipping a repair lowers upkeep to $120; the tenant valued that repair at $110. Key money is $4,800 over a 24-month stay. An uncapped use earns the owner $1,050 a month after costs. Ignore search costs and penalties.
>
> 1. What is the tenant's full price if she accepts the neglect and key money?
> 2. What does the owner gain from that deal?
> 3. Which use does the owner choose?

> [!check]- Answer & Why
>
> 1. $900 + 200 + 110 = \$1{,}210$. The $200 is monthly key money; the $110 is lost quality.
> 2. $900 + 200 - 120 = \$980$. The tenant's lost $110 is not money received by the owner.
> 3. **Exit**, because $1,050 exceeds $980. A side door being available does not mean it is the owner's best option.

#### Misconception: "The legal price is the full price"

**Predict.** Two tenants each have a $700 lease. Must their housing cost the same?

**Refute.** No. One has working heat and paid no extra fee. The other has no heat and paid key money. The same legal rent hides different full prices.

**Repair.** Ask four questions: *What must I pay? What do I receive? What did getting it cost me? Is it still offered at all?*

A second error is "a cap helps every intended renter." It can help a renter who holds a protected flat while hurting one who cannot find a flat.

#### Boundary conditions

- **Non-binding cap:** if the cap is $1,200 and market rent is $1,000, it creates none of these cap-driven pressures.
- **Enforcement:** inspections and fines can make neglect or side payments too costly, but need detection to work.
- **Remaining reasons to repair:** an owner may still fix a leak that would damage the building.
- **Rule design:** allowing rent increases for verified improvements restores some reward for making them.
- **Magnitude:** the logic shows which responses become attractive, not how large each will be in a particular city.

#### What real cases show

- A study of San Francisco's 1994 expansion found large benefits to covered tenants. It also found that affected landlords cut rental housing supply by 15%, raising rents city-wide by 5.1%. [nber](https://www.nber.org/papers/w24181)
- In San Francisco, payments also ran in the other direction: many landlords paid tenants to leave, with an average buyout above $30,000. [gsb.stanford.edu](https://www.gsb.stanford.edu/index%2ephp/insights/rent-controls-winners-losers)
- Research on Massachusetts found that rent control worsened rental quality, mainly in smaller items of physical damage. Quality decay is therefore real in that evidence, but should not be read as every controlled building falling apart. [bvbvf1.bib-bvb.de](https://bvbvf1.bib-bvb.de/vufind/PrimoRecord/cdi_proquest_miscellaneous_36462060)

### Contrasting Cases

| Case | What changes | Diagnosis |
| --- | --- | --- |
| Capped taxi fare; rider must add a compulsory cash "tip" to get a ride | More money outside the fare | Side payment; black market if forbidden |
| Capped plain bread; loaf gets smaller at the same price | Less product per dollar | Quality or quantity used as a hidden price |
| Capped plain bread; baker switches flour into uncapped pastries | Product leaves the controlled category | Exit to an uncontrolled use |
| **Non-example:** rent cap of $1,200 with market rent of $1,000; a careless owner ignores paint | Quality is poor, but the cap does not bind | Not evidence of cap-driven decay |

The test is not simply "something got worse." Ask whether a **binding rule** made that change attractive or possible.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why might an owner skip a repair under a binding cap even though tenants value it above its cost?

> [!check]- Answer & Why  
> The owner decides using the extra benefit **to the owner**. If the cap blocks a rent increase and the flat fills anyway, the tenant's value no longer becomes extra rent. The repair still costs money, so the owner may skip it.

> [!question] 2. Discrimination  
> Classify each response to a rent cap: (a) a compulsory overpriced furniture rental, (b) turning flats into offices not covered by the rule, (c) ending free cleaning of shared halls.

> [!check]- Answer & Why  
> (a) **Side payment:** the extra charge is bundled under another name. Whether it is illegal depends on the rule. (b) **Exit:** the space leaves controlled rental use. (c) **Quality as a hidden price:** tenants receive less for the same rent.

> [!question] 3. Calculate the room  
> Demand is $P = 2000 - 2Q$, supply is $P = 200 + Q$, and the cap is $500. Find the shortage and the maximum hidden-charge room for the marginal renter at the available quantity.

> [!check]- Answer & Why  
> Flats supplied: $500 = 200 + Q$, so $Q = 300$. Flats demanded: $500 = 2000 - 2Q$, so $Q = 750$. The shortage is **450**.
>
> The 300th renter values a flat at $2000 - 2(300) = 1400$. The room is $1400 - 500 = \$900$. Use supply to find how many flats exist, then demand to find what the last available flat is worth.

> [!question] 4. Novel transfer: delivery platforms  
> A city caps the commission a delivery app charges restaurants at 15%, down from 30%, and the cap binds. Predict one response through each side door.

> [!check]- Answer & Why  
> Possible responses:
>
> - **Lower quality:** slower restaurant support or less prominent listings for the same commission.
> - **Side payment:** a new compulsory "marketing" or "processing" fee.
> - **Exit:** the app stops serving costly areas or shifts effort to services the cap does not cover.
>
> These are predictions to check, not certainties. Each depends on what the law covers, what it enforces and what earns the app more.

> [!question] 5. Spiral link: deciding at the margin  
> An owner says, "I spent $500,000 on this building, so I must keep renting it." Renting now gains $650 a month; conversion is worth $750 a month after all future conversion costs. What should guide the choice?

> [!check]- Answer & Why  
> Compare the future gains: $750 versus $650, which favours conversion. The $500,000 already spent is a **sunk cost** if neither choice gets it back. The $750 sale option is also the opportunity cost of continuing to rent.

### Retention Anchors

**Primitives**

- **Legal price:** what the rule limits.
- **Full price:** money, lost quality and access costs together.
- **Exit:** the item is no longer offered in the controlled use.

**Causal edges**

- Binding cap → shortage → less need to please the next renter → possible quality decay.
- Scarce flats + willingness to pay above the cap → possible side payments.
- Controlled use earns less than another use → possible exit → fewer rental flats.
- Enforcement changes which response pays.

**Refuted**

- "$700 on the lease means housing costs $700."
- "Everyone the cap aims to help gets the lower price."
- "Banning one workaround ends the response."
