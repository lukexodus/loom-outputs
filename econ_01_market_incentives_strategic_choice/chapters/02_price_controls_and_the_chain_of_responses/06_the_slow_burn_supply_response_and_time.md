## The Slow Burn: Supply Response and Time

### Advance Organizer

So far in this chapter, a rent cap set below the market rent has created a **shortage**: more people want flats than there are flats offered. Owners and renters then found side doors, such as worse upkeep, secret payments and moving flats to uncapped uses. You have also measured how strongly **buyers** respond to price.

This unit asks the matching question about **sellers**, and adds a clock: *how strongly do sellers respond, and how long does that response take?*

It solves a common diagnostic problem. A policy can pass its first-year review and still be doing large damage that hasn't shown up yet.

**Two refreshers:**

- **Side doors:** when the posted price is capped, the real deal can still change through quality, side payments or leaving the capped market.
- **Elasticity of demand:** it is the percent change in quantity demanded divided by the percent change in price, usually read as a positive size.

> [!question] Entry Prediction  
> A district has 1,000 rental flats at $1,000 a month. The city caps rent at $800, including for new buildings. One year later there are 990 rental flats.
>
> Where will the number be in year ten if the cap stays and nothing else changes?  
> **A.** About 990, because owners have shown how they respond.  
> **B.** Back to 1,000, because the market adjusts and recovers.  
> **C.** Well below 990, because some responses take years.
>
> Commit to one, and name the reason.

> [!check]- Answer & Why  
> **C.** In year one, most flats already exist, many tenants have leases and some new buildings are half finished. Few decisions can change yet. As time passes, more of them can. **A** treats the first response as the whole response. **B** fails because the cap still holds the rent down, so the reason to leave the rental market never goes away.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one street, two dates

Picture one street in that district. The numbers in this unit are invented to show the logic; they are not data.

In **year 1**, the street looks almost the same as before. The flats are occupied, the paint is fine and a crane is finishing a building that was started before the cap.

By **year 10**, some paint is peeling. One rental block has been converted and its flats sold to people who live in them. Another is now offices. A lot where a new apartment building was planned is still empty.

<!-- tapestry-visual:start id=ch02.it06.v1 -->
![Side-by-side view of one street. In year one the rental buildings are well kept and construction is finishing. In year ten one building has peeling paint, one has become owner-occupied homes, one has become offices, and a planned building lot is still empty.](Attachments/ch02_it06_v1.jpg)
*Same street, same cap (covering new buildings too): the rental stock shrinks one decision at a time.*
<!-- tapestry-visual:end id=ch02.it06.v1 -->

#### Representational: count the flats

The number of rental flats that exist at a given moment is called the **stock**. It changes only through what flows in (new flats) and what flows out (flats converted, sold to owner-occupiers or worn out).

**Stock adjustment** is the gradual movement of that total, through these yearly flows, toward a new level.

$$
\text{stock at year end} = \text{stock last year} + \text{added} - \text{lost}
$$

Before the cap, 20 flats were added and 20 were lost each year, so the stock stayed at 1,000. At the capped rent, assume renters want 1,100 flats and that this number holds steady.

| Year | Added | Lost | Rental flats | Shortage at $800 |
| --- | --- | --- | --- | --- |
| 1 | 20 (already underway) | 30 | 990 | 110 |
| 2 | 10 (last old projects) | 40 | 960 | 140 |
| 3 | 5 | 25 | 940 | 160 |
| 5 | 5 | 25 | 900 | 200 |
| 10 | 5 | 25 | 800 | 300 |

From year 3 onward, each year adds 5 and loses 25.

```mermaid
graph LR
    CAP["Binding rent cap"] -->|"cuts, after a delay"| IN["Flats added per year"]
    CAP -->|"raises, as leases end"| OUT["Flats converted, sold or worn out"]
    IN -->|"adds to"| STOCK["Stock of rental flats"]
    OUT -->|"subtracts from"| STOCK
    STOCK -->|"smaller stock, bigger gap"| SHORT["Shortage"]
```

#### Worked example: measuring the sellers' response

**Price elasticity of supply** measures how strongly the quantity sellers offer responds to price:

$$
E_s = \frac{\%\ \text{change in quantity supplied}}{\%\ \text{change in price}}
$$

We use the midpoint base, which divides each change by the average of the old and new values.

**Step 1: the price change.** It is the same in every year, because the cap doesn't move.

$$
\frac{800-1000}{900} = -22.2\%
$$

**Step 2: the year 1 quantity change.**

$$
\frac{990-1000}{995} = -1.0\%
$$

**Step 3: divide.** $E_s = 1.0 / 22.2 \approx 0.05$. The two minus signs cancel. Supply is very **inelastic**: a large price cut has barely moved the quantity.

**Step 4: repeat for year 10.**

$$
\frac{800-1000}{900} = -22.2\%, \qquad E_s = \frac{22.2}{22.2} = 1.0
$$

The same price cut now produces a response about twenty times as large. A value above 1 is elastic and below 1 is inelastic. At exactly 1, quantity and price change by the same percentage.

> [!question] Faded example: year 5  
> The stock is 900 flats. The rent change is still $-22.2\%$. Find the midpoint percent change in quantity, then $E_s$. Is supply elastic or inelastic?

> [!check]- Answer & Why  
> Quantity change: $(900-1000)/950 = -10.5\%$. So $E_s = 10.5/22.2 \approx 0.47$, which is **inelastic**. It sits between 0.05 and 1.0 because only part of the adjustment has had time to happen.

#### Abstract: the same start, two supply curves

The **short run** is a period too brief for some important things to change, such as the number of buildings. The **long run** is long enough for them to change. Neither is a fixed number of months; it depends on the market.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 670 400" role="img" style="max-width:100%;height:auto;font-family:sans-serif" font-size="13">  
<title>Short-run and long-run rental supply under a rent cap (svg_diagram)</title>  
<line x1="80" y1="340" x2="600" y2="340" stroke="currentColor" />  
<line x1="80" y1="340" x2="80" y2="35" stroke="currentColor" />  
<line x1="340" y1="40" x2="600" y2="340" stroke="`#e06c3c`" stroke-width="2.5" />  
<line x1="385.5" y1="340" x2="411.5" y2="40" stroke="`#3b82f6`" stroke-width="2.5" />  
<line x1="80" y1="302.5" x2="535" y2="40" stroke="`#10a37f`" stroke-width="2.5" />  
<line x1="80" y1="265" x2="600" y2="265" stroke="`#9b5de5`" stroke-width="2" stroke-dasharray="7 5" />  
<circle cx="405" cy="115" r="4" fill="currentColor" />  
<circle cx="145" cy="265" r="4" fill="currentColor" />  
<circle cx="392" cy="265" r="4" fill="currentColor" />  
<circle cx="535" cy="265" r="4" fill="currentColor" />  
<path d="M392 283v12M392 289H535M535 283v12" fill="none" stroke="currentColor" />  
<path d="M145 314v12M145 320H535M535 314v12" fill="none" stroke="currentColor" />  
<g fill="currentColor">  
<text x="402" y="28" text-anchor="end">Supply, short run (year 1)</text>  
<text x="541" y="38">Supply, year 10</text>  
<text x="588" y="312">Demand</text>  
<text x="604" y="269">Cap</text>  
<text x="416" y="112">Start</text>  
<text x="463" y="305" text-anchor="middle">Year 1 shortage: 110</text>  
<text x="270" y="336" text-anchor="middle">Year 10 shortage: 300</text>  
<text x="72" y="119" text-anchor="end">1,000</text>  
<text x="72" y="269" text-anchor="end">800</text>  
<text x="145" y="358" text-anchor="middle">800</text>  
<text x="275" y="358" text-anchor="middle">900</text>  
<text x="405" y="358" text-anchor="middle">1,000</text>  
<text x="535" y="358" text-anchor="middle">1,100</text>  
<text x="340" y="388" text-anchor="middle">Number of rental flats (axis does not start at zero)</text>  
<text x="10" y="22">Monthly rent</text>  
</g>  
</svg>

The short-run curve is steep: rent changes a lot, quantity hardly at all. The long-run curve is flatter: given time, the same rent change moves quantity much more.

**Invariant rule:** *When sellers have more time, more of their choices can change, so supply usually becomes more elastic. A binding cap's shortage can therefore grow while the cap itself stays the same.*

### First-Principles Mechanism & Misconceptions

#### Why exits arrive slowly

Take one owner. Upkeep costs $300 a month per flat. Renting the space as an office would earn $600 a month after costs.

|  | Market rent | Capped rent |
| --- | --- | --- |
| Rent | $1,000 | $800 |
| Left after upkeep | $700 | $500 |
| Office alternative | $600 | $600 |
| Better choice each month | Keep renting | Office, by $100 |

Converting costs $6,000 once. At $100 extra a month, it takes 60 months to earn that back (ignoring interest). The owner converts only if the cap is expected to last longer than that, and may also have to wait for the tenant to leave.

Another owner with a $3,000 conversion cost breaks even in 30 months and moves sooner. **Owners face different costs and lease dates, so they leave one at a time.**

#### Why different margins move at different speeds

- **Upkeep** can be cut quickly, but the damage builds up slowly.
- **Conversion or sale** waits for leases to end and needs a one-time payment to make sense.
- **New construction** responds when builders decide on *future* projects. Projects already underway usually get finished, because money already spent is sunk.

A builder who hasn't started yet has sunk nothing. The full construction cost counts, and a capped rent may no longer cover it.

#### Boundary conditions

- A cap **above** the market rent is non-binding, so this chain doesn't start.
- If new buildings are **exempt**, the construction channel is much weaker. Conversion and upkeep can still respond.
- If conversion is banned, or almost no building was possible anyway, long-run supply stays less elastic.
- A change in expected rents can affect **plans and permits** before the stock visibly moves.

#### Refutation: "The first year shows the effect"

> [!question] Predict  
> An official says: "Rental flats fell only 1%. We have tested the cap, and its effect on supply is small." What is wrong with this inference?

> [!check]- Answer & Why  
> **Refute:** the 1% is the response of the choices that could change within a year. In our model the fall reaches 20% by year 10 under the same cap.
>
> **Repair:** ask what is still locked in: leases, unfinished projects, conversions not yet paid back. Then watch the **flows** (permits, conversions, units lost), which can signal trouble while the total still looks normal.

#### Who is helped?

A second tempting claim is "a rent cap helps renters." A renter who keeps a capped flat pays $200 less each month, which is a real gain, though poorer upkeep can reduce it. A newcomer in year 10 faces 800 flats instead of 1,000 and may get none. Always ask **which renter, and when**.

### Contrasting Cases

#### Varied examples and a non-example

|  | Capped rental flats | Delivery riders after a pay cut | Non-example: cap of $1,200 when rent is $1,000 |
| --- | --- | --- | --- |
| Is the price limit or cut binding? | Yes | Yes | No |
| Can sellers leave quickly? | Mostly no | Often yes, if they use their own bicycle and have other work | No reason to |
| Short-run supply | Usually inelastic | Can be fairly elastic | Unchanged by the cap |
| What time adds | Conversions and missing buildings | New riders stop joining; others find other jobs | Nothing, unless the market rent rises above $1,200 |

The riders show that "short run" does not automatically mean "almost no response". Ask what is actually locked in.

#### What real cities show

**San Francisco.** The 1994 expansion limited rent increases during a tenancy, but not between tenants. Diamond, McQuade and Qian found that affected landlords cut the rental housing they supplied by 15%, which raised rents across the city by 5.1%, partly by selling to owner-occupants and redeveloping. Covered tenants also gained: the policy made them about 20 percent less likely to move and reduced displacement. Both results belong in the diagnosis. [what does economic evidence tell us about the effects of rent control +3](https://www.brookings.edu/articles/what-does-economic-evidence-tell-us-about-the-effects-of-rent-control/)

**Cambridge and the Boston area.** Here new buildings were exempt. Sims found that rent control had little effect on new construction, but pushed units out of renting and cut rents substantially, with some decline in quality. This matches the exemption boundary above. [brookings](https://www.brookings.edu/research/what-does-economic-evidence-tell-us-about-the-effects-of-rent-control/)[bvbvf1.bib-bvb.de](https://bvbvf1.bib-bvb.de/vufind/PrimoRecord/cdi_proquest_miscellaneous_36462060)

**St. Paul, Minnesota.** Voters passed a cap in 2021 that covered new buildings, and construction fell sharply soon after. The city later exempted new construction. How much of the fall the cap caused is less certain, since building costs and interest rates were also high. A before-and-after change alone does not prove the cause. [therealdeal](https://therealdeal.com/national/2025/05/14/st-paul-further-weakens-landmark-rent-control-law)[Axios](https://www.axios.com/local/twin-cities/2024/12/12/st-paul-rent-control-delay-melvin-carter)

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> The cap never changed, yet $E_s$ rose from 0.05 to 1.0. Explain why, using the words *stock* and *flows*.

> [!check]- Answer & Why  
> The **stock** of flats already exists and can't change all at once. It moves through yearly **flows** of additions and losses. Early on, leases and unfinished projects keep those flows close to normal. Later, more owners can convert and fewer new flats arrive. The yearly gaps accumulate, so the same price cut shows a larger total response.

> [!question] 2. Discrimination  
> Which one is a long-run **supply response to the cap**?  
> **A.** Owners sell flats to owner-occupiers as leases end.  
> **B.** A new train line makes more people want to live in the district.  
> **C.** Steel becomes costlier and construction falls in a city with no cap.  
> **D.** A renter pays a secret fee to get a capped flat.

> [!check]- Answer & Why  
> **A.** The capped rent changes what owners choose to supply, and the change waits on lease dates. **B** shifts demand. **C** shifts supply, since something other than the rent changed what builders will offer, and there is no cap. **D** is a side payment that raises the real price of getting a flat; it adds no flats and removes none.

> [!question] 3. Novel transfer: platform drivers  
> A city caps ride-hail fares, cutting the typical fare from $12 to $10. There are 600 drivers, many with cars leased for a year. After one month there are 588 drivers; after one year, 450. Assume nothing else changed.  
> Compute both supply elasticities with midpoint bases, and explain the difference.

> [!check]- Answer & Why  
> Price change: $(10-12)/11 = -18.2\%$.  
> One month: $(588-600)/594 = -2.0\%$, so $E_s \approx 0.11$ (inelastic).  
> One year: $(450-600)/525 = -28.6\%$, so $E_s \approx 1.57$ (elastic).
>
> A driver still owing lease payments can't avoid them by quitting, so keeps driving if fares cover the *avoidable* costs, such as fuel and the value of their time. When the lease ends, renewing is a fresh choice and the lease cost counts again. Some drivers don't renew, and some would-be drivers never sign.

> [!question] 4. Spiral link: flats and buyers over time  
> In year 10 there are 800 flats. Suppose cheap rent has also led more people to move out of shared homes, so renters now want 1,200 flats instead of 1,100. What is the shortage? What does this say about demand elasticity, and how might flats now be allocated?

> [!check]- Answer & Why  
> The shortage is $1200 - 800 = 400$, up from 300. Buyers have also responded more strongly with time, so demand is **more elastic** in the long run here. The gap widens from both sides. Since rent can't rise to sort who gets a flat, expect waiting lists, long searches, personal connections or side payments. Some flats may stay with people who value them less than someone left waiting.

### Retention Anchors

**Primitives**

- **Price elasticity of supply:** percent change in quantity supplied ÷ percent change in price.
- **Short run / long run:** defined by what can still be changed, not by a fixed calendar length.
- **Stock adjustment:** a total moves gradually as yearly additions and losses pile up.

**Causal edges**

- Binding cap → renting and building pay less → conversions rise and new projects fall → the stock shrinks → the shortage grows.
- More time → more choices can change → supply usually becomes more elastic.
- Leases, sunk building costs and one-time conversion costs → delayed response.

**Refuted**

- "The first-year effect is the full effect." The slowest decisions may not have changed yet.
- "A rent cap helps all renters." Those who keep capped flats can gain while later searchers lose access.
