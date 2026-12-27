## The Winners-and-Losers Ledger

### Advance Organizer

In [ch01.it07] you learned to score gains. **Consumer surplus** is what a buyer was willing to pay minus what they paid. **Producer surplus** is what a seller received minus the least they would have accepted. **Total surplus** is the two added together.

You also have three tools from this chapter:

- [ch02.it05]: whether a price rise raises total revenue depends on how strongly buyers cut back (elasticity).
- [ch02.it06]: sellers usually respond more when given more time.
- [ch02.it07]: a binding price floor (a legal minimum that actually bites) leaves unsold surplus.

The problem left to solve is bookkeeping. When a price rule changes who pays what, **which amounts moved to someone else, and which simply vanished?**

> [!question] Entry Prediction  
> Six people each want one room. Six landlords each have one room. Figures are monthly rent in dollars.
>
| Position | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Renter's maximum (A to F) | 1000 | 900 | 800 | 700 | 600 | 500 |
| Landlord's minimum (L1 to L6) | 300 | 400 | 500 | 600 | 700 | 800 |
>
> The market rent is 650, and four rooms are rented. A law now caps rent at 450, and unwilling landlords withdraw their rooms. Landlords as a group lose 600. Do renters as a group gain **more than, exactly, or less than** 600? Commit before opening.

> [!check]- Answer & Why  
> **Less.** At best, renters gain 200. Only L1 and L2 still offer rooms. The two renters who get them save money, but two others who used to have rooms now have none. Part of what landlords lost reached renters, and part reached nobody.

### Concrete-to-Abstract Model

#### The grounded case

Before the cap, A through D rent from L1 through L4 at 650.

| Group | Surplus calculation | Total |
| --- | --- | --- |
| Renters | 350 + 250 + 150 + 50 | 800 |
| Landlords | 350 + 250 + 150 + 50 | 800 |
| **Both** |  | **1600** |

After the cap, suppose the two rooms go to A and B, the renters willing to pay most.

| Group | Surplus calculation | Total |
| --- | --- | --- |
| Renters | (1000 − 450) + (900 − 450) | 1000 |
| Landlords | (450 − 300) + (450 − 400) | 200 |
| **Both** |  | **1200** |

Total surplus fell by 400. To see where everything went, split the changes into two kinds.

- A **transfer** is value that moves from one person to another. A and B each pay 200 less, and L1 and L2 each receive 200 less. The 400 that moved still exists.
- **Destroyed value** is a gain that used to exist and now goes to nobody. C and L3 no longer trade (a gain of 300 gone). D and L4 no longer trade (100 gone).

Economists call the fall in total surplus **deadweight loss**: value the market could have created but now does not. Many textbooks reserve the term for the missing trades and list other waste separately. In this course it covers all destroyed value.

#### The picture

**Rent cap ledger (svg_diagram), amounts in dollars per month**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 360" width="100%" role="img" aria-label="Step supply and demand for six rooms. A cap at 450 moves 400 from landlords to renters and destroys 400 from two lost trades." font-family="sans-serif" font-size="12">  
<rect x="60" y="185" width="140" height="60" fill="`#3b82f6`" opacity="0.3" />  
<rect x="200" y="140" width="70" height="90" fill="`#ef4444`" opacity="0.3" />  
<rect x="270" y="170" width="70" height="30" fill="`#ef4444`" opacity="0.3" />  
<path d="M60,30 V320 H500" fill="none" stroke="currentColor" />  
<path d="M60,80 H130 V110 H200 V140 H270 V170 H340 V200 H410 V230 H480" fill="none" stroke="`#3b82f6`" stroke-width="2.5" />  
<path d="M60,290 H130 V260 H200 V230 H270 V200 H340 V170 H410 V140 H480" fill="none" stroke="`#f59e0b`" stroke-width="2.5" />  
<path d="M60,185 H340" stroke="currentColor" stroke-dasharray="5 4" />  
<path d="M60,245 H480" stroke="`#ef4444`" stroke-width="2" />  
<g fill="currentColor">  
<text x="54" y="189" text-anchor="end">650</text>  
<text x="54" y="249" text-anchor="end">450</text>  
<text x="486" y="249">Cap</text>  
<text x="135" y="76">Demand: renter maximum</text>  
<text x="480" y="132" text-anchor="end">Supply: landlord minimum</text>  
<text x="130" y="219" text-anchor="middle">Moved: 400</text>  
<text x="235" y="165" text-anchor="middle">Lost 300</text>  
<text x="305" y="182" text-anchor="middle">100</text>  
<text x="200" y="338" text-anchor="middle">2</text>  
<text x="340" y="338" text-anchor="middle">4</text>  
<text x="480" y="338" text-anchor="middle">6</text>  
<text x="280" y="355" text-anchor="middle">Rooms</text>  
<text x="60" y="22" text-anchor="middle">Rent</text>  
</g>  
</svg>

The blue rectangle changes owner. The red areas disappear.

#### The invariant

$$
\text{Change in total surplus} = \text{Change for renters} + \text{Change for landlords}
$$

$$
-400 = (+200) + (-600)
$$

Each transfer appears once as a plus and once as a minus, so **transfers cancel in the total**. Whatever remains is value created or destroyed.

#### The response-chain ledger

A **response-chain ledger** is a six-line record that follows a rule from its first effect to its final score.

```mermaid
flowchart TD
    A["1. Direct effect: does the rule bite? Who is short?"] --> B["2. Rationing: who gets the scarce thing?"]
    B --> C["3. Responses: what do people now do?"]
    C --> D["4. Time path: what changes later?"]
    D --> E["5. Transfers: who pays whom?"]
    D --> F["6. Destroyed value: what does nobody get?"]
```

### Worked → Faded Practice + Misconception Repair

#### Worked example: the full rent-cap ledger

**1. Direct effect.** The cap of 450 is below the market rent of 650, so it bites. Six renters want rooms. In the long run, two are offered. The shortage is 4.  
*Why first:* a cap above 650 would change nothing, and the rest of the ledger would be empty.

**2. Rationing method.** Price can no longer decide who gets a room, so something else must: a queue, a lottery, personal connections or landlord screening.  
*Why it matters:* nothing guarantees A and B win. If E and F get the rooms, total surplus is only (600 − 300) + (500 − 400) = 400.

**3. Behavioral responses.** Renters search and queue. Some offer side payments. Landlords may cut upkeep, or move rooms to uses the cap does not cover.  
*Why:* people who still value a room above 450 look for other ways to compete for it.

**4. Time path.** Suppose the landlord minimums above apply once owners have time to sell or convert. In the first month an empty room earns nothing, so all four stay rented.

|  | First month | Later |
| --- | --- | --- |
| Rooms rented | 4 | 2 |
| Moved from landlords to renters | 800 | 400 |
| Lost from missing trades | 0 | 400 |

*Why:* supply responds more with time. This table assumes rooms go to those who value them most.

**5. Transfers (later).** L1 and L2 transfer 400 to the renters who get their rooms.

**6. Destroyed value (later).** At least 400. Add 800 if E and F hold the rooms instead of A and B, which is called **misallocation**. Add the value of time spent queuing, because nobody receives those lost hours.

A side payment differs from a queue. A 200 "key fee" handed to a landlord is a transfer. Waiting time worth 200 is destroyed.

#### Misconception repair

**"Price controls only move money around, so one side's loss is the other's equal gain."**

Here landlords lose 600 while renters gain 200. The 400 gap is not hidden in anyone's pocket. It is the value of two trades that no longer happen. From [ch01.it04], both sides gain from a voluntary trade, so blocking one costs both.

**"A cap helps the renters it is aimed at."** It helps A and B. C and D had rooms and now have none. A group can gain overall while many of its members lose.

A ledger does not settle whether a policy is fair. Surplus counts willingness to pay, which depends partly on income. Someone may accept destroyed value to protect particular tenants. The ledger shows what that choice costs and who bears it.

#### Faded practice: ice after a storm

The weekly market for bags of ice follows these linear rules, where $P$ is dollars per bag and $Q$ is bags.

- Demand: $P = 20 - Q$
- Supply: $P = 4 + Q$

The city caps the price at $9. Assume the available bags go to those who value them most.

**Given:** Setting $20 - Q = 4 + Q$ gives $Q = 8$ and $P = 12$. At $9, sellers offer $9 - 4 = 5$ bags and buyers want $20 - 9 = 11$. The shortage is 6 bags. A line forms.

> [!question] Your step  
> Calculate (a) the transfer, (b) the value destroyed by missing trades, and (c) state what the waiting line adds.

> [!check]- Answer & Why  
> **(a)** The transfer is $(12 - 9) \times 5 = 15$ dollars. Only the 5 bags still sold carry the lower price from seller to buyer.
>
> **(b)** At 5 bags, demand's price is $20 - 5 = 15$ and supply's price is $9$. The lost triangle has height $15 - 9 = 6$ and width $8 - 5 = 3$, so its area is $\tfrac{1}{2} \times 6 \times 3 = 9$ dollars.
>
> **(c)** The value of the time spent in line is also destroyed. The seller does not receive it. The size of this loss cannot be calculated without knowing how long people wait and what that time is worth to them.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A customer pays $3 extra to a delivery courier. Another spends time worth $3 waiting for a delivery. Why does only one count as destroyed value, assuming the same delivery happens either way?

> [!check]- Answer & Why  
> The extra fee leaves the customer and arrives with the courier. One loses 3, the other gains 3, and total surplus is unchanged. The waiting costs the customer 3 and gives nobody anything, so total surplus falls by 3.

> [!question] 2. Write a new ledger  
> An app-based delivery market has many customers and couriers. Each wants to buy or make at most one delivery per hour.
>
| Position | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Customer's maximum fee | 16 | 14 | 12 | 10 | 6 |
| Courier's minimum fee | 2 | 4 | 6 | 8 | 10 |
>
> The market fee is $9, with 4 deliveries. A rule sets a minimum fee of $11, all paid to the courier. The three couriers with the lowest minimums get the orders, but each must wait online for time worth $3 to get one.
>
> Write all six ledger lines. Are couriers as a group better off?

> [!check]- Answer & Why
>
> 1. **Direct effect:** the floor bites. Customers want 3 deliveries and 5 couriers offer, so 2 couriers are surplus.
> 2. **Rationing:** the right to make a delivery goes to those who wait for orders. Here they are the three with the lowest minimums.
> 3. **Responses:** couriers stay online longer to compete for orders. One customer stops ordering.
> 4. **Time path:** a fee of 11 may attract more couriers over time, lengthening waits. The size of that response is not given.
> 5. **Transfers:** customers pay couriers $(11 - 9) \times 3 = 6$ more.
> 6. **Destroyed value:** the fourth trade is lost, worth $10 - 8 = 2$. Waiting destroys $3 \times 3 = 9$. The total is 11.
>
> **Couriers are worse off.** Before, their surplus was $7 + 5 + 3 + 1 = 16$. After, it is $(11-2) + (11-4) + (11-6) - 9 = 12$. The higher fee looks like a gain, but waiting and the lost delivery more than use it up. This result depends on the numbers. With little or no waiting, couriers as a group would gain.
>
> **Check:** customer surplus falls from 16 to 9. The combined change is $(-7) + (-4) = -11$, which matches line 6.

### Retention Anchors

**Core primitives**

- **Transfer:** one person's loss is another's equal gain.
- **Destroyed value:** someone loses a gain that nobody else receives.
- **Deadweight loss:** the fall in total surplus.
- **Response-chain ledger:** direct effect, rationing, responses, time path, transfers, destroyed value.

**Causal edges**

- Binding cap → shortage → another rationing method → waiting, side payments or lower quality.
- More time → larger supply response → often fewer trades and a larger loss.
- Binding floor → excess supply → competition to be chosen → possible waste that eats the gain.

**Boundary conditions**

- A non-binding cap or floor leaves the market price and quantity unchanged in this model.
- The smallest-loss case requires the scarce units to reach those who gain most from them.
- These scores assume a competitive market where each trade affects only its buyer and seller. The next unit, *The Generator Next Door*, asks what changes when a neighbor also has to live with the noise.
