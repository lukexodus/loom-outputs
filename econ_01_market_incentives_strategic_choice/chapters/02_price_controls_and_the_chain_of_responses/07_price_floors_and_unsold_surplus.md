## Price Floors and Unsold Surplus

### Advance Organizer

In [ch02.it01, The Rent Cap](#), a legal **maximum** price left more people wanting flats than there were flats on offer. In [ch02.it02, Rationing Without Price](#), queues, searching and side payments then decided who got them.

This unit flips the law to a legal **minimum** price. The problem to solve: if a rule says nobody may pay less than a set amount, **who still gets to sell, and what do the other sellers do?**

> [!question] Entry Prediction  
> Food-delivery riders in a town earn $6 per delivery, and 5 deliveries happen each hour. The city orders that no delivery may pay less than $8.
>
> Will the riders, all added together, earn more, less, or is it impossible to say yet? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **Impossible to say yet.** Each completed delivery pays more, but customers may order fewer. Total earnings are price times the number **actually bought**, so you need to know how strongly customers react. If you answered "more", you assumed the number of orders stays at 5, and a law about price does not force anyone to order.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: eight customers, eight riders

Each customer wants at most one delivery per hour, and each rider can make at most one. **Willingness to pay** is the most a customer would pay. **Willingness to accept** is the least a rider would work for.

| Rank | Customer pays at most | Rider accepts at least |
| --- | --- | --- |
| 1 | $10 | $2 |
| 2 | $9 | $3 |
| 3 | $8 | $4 |
| 4 | $7 | $5 |
| 5 | $6 | $6 |
| 6 | $5 | $7 |
| 7 | $4 | $8 |
| 8 | $3 | $9 |

A **price floor** is a legal minimum price: trading below it is forbidden. It is **binding** (it actually changes something) only when set **above** the market-clearing price.

#### Worked example: a floor of $8

1. **Find the starting point.** At $6, five customers will pay and five riders will work. *Why first:* a floor can only be judged against the price it replaces.
2. **Check whether it binds.** $8 is above $6, so it binds. *Why:* the old price is now illegal.
3. **Count buyers.** Only customers valuing delivery at $8 or more remain, so there are **3**. *Why:* ranks 4 and 5 now find it too expensive.
4. **Count willing sellers.** Riders accepting $8 or less number **7**. *Why:* higher pay draws in riders who stayed home before.
5. **Find what actually trades.** Only **3** deliveries happen. *Why:* a trade needs both sides, and nobody can force a customer to order.
6. **Measure the gap.** $7 - 3 = 4$ riders want work at $8 and get none. This is **excess supply**: the amount sellers offer beyond what buyers take, also called a **surplus** or glut.
7. **Count the money.** Before: $5 \times 6 = 30$. After: $3 \times 8 = 24$. Riders as a group collect **less**.

"Surplus" here means unsold supply. It is different from *producer surplus*, which means a seller's gain above the least they would accept.

#### Representational: the same market as a picture

The table's two lists follow straight-line rules: demand is $P = 11 - Q$ and supply is $P = 1 + Q$, where $P$ is price and $Q$ is deliveries per hour.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 360" role="img" aria-label="Price floor in the delivery market (svg_diagram)" width="100%" style="max-width:520px" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Price floor in the delivery market (svg_diagram)</title>  
<line x1="60" y1="310" x2="490" y2="310" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="310" x2="60" y2="15" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="24" x2="480" y2="284" stroke="`#2563eb`" stroke-width="2.5" />  
<line x1="60" y1="284" x2="480" y2="24" stroke="`#d97706`" stroke-width="2.5" />  
<line x1="60" y1="102" x2="480" y2="102" stroke="`#dc2626`" stroke-width="2" stroke-dasharray="8 4" />  
<line x1="186" y1="102" x2="354" y2="102" stroke="`#dc2626`" stroke-width="7" />  
<line x1="186" y1="102" x2="186" y2="310" stroke="currentColor" stroke-dasharray="3 4" opacity="0.6" />  
<line x1="354" y1="102" x2="354" y2="310" stroke="currentColor" stroke-dasharray="3 4" opacity="0.6" />  
<line x1="60" y1="154" x2="270" y2="154" stroke="currentColor" stroke-dasharray="3 4" opacity="0.6" />  
<circle cx="270" cy="154" r="5" />  
<circle cx="186" cy="102" r="5" />  
<circle cx="354" cy="102" r="5" />  
<text x="270" y="90" text-anchor="middle">excess supply = 4</text>  
<text x="484" y="106">floor</text>  
<text x="420" y="270">demand</text>  
<text x="420" y="40">supply</text>  
<text x="280" y="158">old price</text>  
<text x="50" y="106" text-anchor="end">8</text>  
<text x="50" y="158" text-anchor="end">6</text>  
<text x="186" y="327" text-anchor="middle">3 bought</text>  
<text x="270" y="327" text-anchor="middle">5</text>  
<text x="354" y="327" text-anchor="middle">7 offered</text>  
<text x="275" y="350" text-anchor="middle">Deliveries per hour</text>  
<text x="18" y="165" text-anchor="middle" transform="rotate(-90 18 165)">Price (dollars)</text>  
</svg>

Read across the floor line: it hits demand first (3) and supply later (7). The thick segment between them is the glut.

#### Abstract: the invariant rule

Let $F$ be the floor, $P^*$ the market-clearing price, $Q_d(F)$ the amount buyers want at $F$, and $Q_s(F)$ the amount sellers offer at $F$.

- If $F \le P^*$: nothing changes.
- If $F > P^*$: the amount traded is $Q_d(F)$, and excess supply is $Q_s(F) - Q_d(F)$.

This assumes the floor is enforced and nobody, such as a government, steps in to buy the leftovers.

#### Faded example: your turn

A market has $Q_d = 100 - 5P$ and $Q_s = 10P - 20$. A floor of $10 is imposed.

**Step 1 (done for you).** Set the rules equal: $100 - 5P = 10P - 20$, so $P^* = 8$ and $Q = 60$. The floor of $10 binds.

> [!question] Step 2  
> Find the amount traded and the excess supply.

> [!check]- Answer & Why  
> $Q_d(10) = 50$ and $Q_s(10) = 80$. **50 units trade** and excess supply is **30**. Buyers limit the trade because no one can make them buy the other 30.

> [!question] Step 3  
> Do sellers' total receipts rise or fall? Explain using elasticity.

> [!check]- Answer & Why  
> They rise from $8 \times 60 = 480$ to $10 \times 50 = 500$. Using midpoint percent changes, quantity bought falls about 18% while price rises about 22%. The ratio is about 0.82, so demand is **inelastic** over this range: the higher price outweighs the lost sales. This is the opposite of the delivery case, so a floor has no fixed effect on total receipts.

---

### First-Principles Mechanism & Misconceptions

#### Why the glut does not clear itself

Normally, a rider left without work would offer to deliver for a little less. The price would drift down, some customers would return, and some riders would leave. The floor makes that offer illegal.

Price can no longer decide who sells, so something else must. This is **rationing the right to sell**: the rule or contest that picks which willing sellers get the limited number of buyers.

```mermaid
flowchart TD
    A["Floor set above market price"] --> B["Buyers want fewer"]
    A --> C["Sellers offer more"]
    B --> D["Excess supply"]
    C --> D
    D --> E["Price is not allowed to fall"]
    E --> F["Something else picks who sells"]
    F --> G["Waiting and searching"]
    F --> H["Favouritism or licences"]
    F --> I["Extras that attract buyers"]
    F --> J["Hidden discounts below the floor"]
    D --> K["Some sellers leave for other work"]
```

#### Who gets the three slots matters

A rider's gain is the pay minus their willingness to accept. Before the floor, the five working riders gained $4+3+2+1+0 = \$10$ in total. Now 7 riders want 3 slots at $8.

| How slots are handed out | Riders' total gain | Why |
| --- | --- | --- |
| Three lowest-cost riders get them | $15 | $6+5+4$ |
| Random draw among the 7 | $9 on average | Their average minimum is $5, so $3 \times (8-5)$ |
| Waiting contest | $6 | $15$ minus about $3 \times 3$ spent waiting |

For the waiting contest, assume every rider's time is worth the same. The fourth-cheapest rider gains $3 from a slot ($8 minus $5), so would wait up to $3 worth of time. The winners must each spend about that much to stay ahead.

The floor **can** raise riders' total gain, but only under some ways of choosing. A random draw can give a slot to the $8 rider while the $2 rider sits idle, which is **misallocation** on the selling side.

#### Competing by other means

Sellers who cannot cut the posted price look for something else to offer: faster service, extra items, free waiting time, or a secret refund to the buyer. Extra quality works as a **hidden price cut**.

|  | Price ceiling | Price floor |
| --- | --- | --- |
| Binds when set | Below market price | Above market price |
| Gap created | Shortage | Excess supply |
| Who limits trade | Sellers | Buyers |
| What is rationed | Right to buy | Right to sell |
| Who competes by other means | Buyers | Sellers |
| Hidden adjustment | Waiting, side payments, worse quality | Waiting, secret discounts, added extras |

Time widens the gap. In the **short run**, the pool of riders and customer habits change little. In the **long run**, more people buy bikes and sign up, while customers learn to cook or collect their own food. Both sides respond more, so the glut tends to grow.

#### Misconception: "A floor raises every seller's income"

> [!question] Predict  
> Assume the three cheapest riders get the slots. Name a rider who is worse off than before the floor, and a customer who is worse off too.

> [!check]- Answer & Why  
> **Refute:** the rider who accepts $5 earned $6 before, a gain of $1, and now gets nothing. The customer willing to pay $7 also used to gain $1 and now goes without.
>
> **Repair:** a floor raises the price **on trades that still happen**. It does not guarantee any particular seller a trade.
>
> This also shows why "one side's loss is the other side's gain" fails. That rider and that customer could both benefit at $6, but the law forbids the deal, and **both** lose it.

The same care applies to ceilings: a rent cap does not help every would-be tenant, only those who actually get a flat.

#### Boundary conditions

- **Floor at or below the market price:** no effect for now. It can start binding if the market price later falls.
- **Government buys the leftovers:** sellers can sell all they offer at the floor, but someone must pay for the extra goods and store or dispose of them.
- **Simple-model assumption:** there are many buyers and sellers, and none can set the price alone.

A **minimum wage** is a price floor on work, so the model flags a risk of fewer jobs or hours. The size of that effect in real labor markets is disputed. One major review by Neumark and Wascher found a wide range of estimates and no consensus, while judging that the most credible studies mostly point to job losses. A 2019 review by Dube concluded that the weight of the evidence suggests the employment effects are modest. The diagram alone cannot tell you the size. [nber](https://www.nber.org/papers/W12663)[publishing.service.gov.uk](https://assets.publishing.service.gov.uk/media/6960e4e656321405090869aa/impacts_of_minimum_wages_review_of_the_international_evidence_Arindrajit_Dube_web.pdf?)

---

### Contrasting Cases

#### Same floor, different customers

Keep the riders from before. Now it is late at night and customers have few other ways to get food. Their top five values are $20, $18, $16, $14 and $6, and the rest are below $6.

|  | Evening customers | Late-night customers |
| --- | --- | --- |
| Deliveries at $6 | 5 | 5 |
| Deliveries at $8 | 3 | 4 |
| Total rider receipts | $30 → $24 | $30 → $32 |
| Riders wanting work but idle at $8 | 4 | 3 |

Late-night demand is inelastic here, so total receipts rise. **Even then**, one delivery disappears and three willing riders get nothing.

#### A historical case: airline fares

Before 1978, US airlines could not cut fares below the minimums set by the Civil Aeronautics Board. They competed instead on food, cabin crew quality, and how often they flew. In the early 1970s, only about half of seats were filled. [Airline Deregulation Act of 1978 +2](https://www.independent.org/article/2014/10/24/airline-deregulation-act-of-1978/)

The empty seats are the unsold supply, and the meals are competition by other means. This was not a floor alone, since the Board also controlled which airlines could enter or leave. [econlib](https://www.econlib.org/?p=1464)

#### Two non-examples

| Situation | Why it is not a binding price floor |
| --- | --- |
| A $5 minimum when deliveries already pay $6 | It is legal to keep trading at $6, so nothing changes |
| An auction seller refuses bids under $50 for her own lamp | This is one seller's choice (a *reserve price*). She can lower it, and no law stops others selling lamps for less |

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a binding floor creates excess supply that does not disappear.

> [!check]- Answer & Why  
> The higher price makes buyers want less and sellers offer more. The usual repair would be for unsold sellers to accept a lower price, but the floor forbids it. Both halves matter: the two responses **create** the gap, and the legal block **keeps** it there.

> [!question] 2. Discrimination  
> Which is a binding price floor?  
> (a) A legal maximum fare set below the going fare.  
> (b) A legal minimum fare set below the going fare.  
> (c) A legal minimum haircut price set above the going price.  
> (d) A stallholder who chooses not to sell mangoes under $3.

> [!check]- Answer & Why  
> **(c).** It is a legal minimum and it rules out the current price. (a) is a ceiling, (b) does not bind, and (d) is one seller's own willingness to accept, not a rule on the market.

> [!question] 3. Novel transfer  
> A town's haircut market has $Q_d = 90 - 3P$ and $Q_s = 6P - 45$. A legal minimum of $20 is set. Find the number of haircuts, the excess supply and the change in barbers' total receipts. Then predict two ways barbers might compete.

> [!check]- Answer & Why  
> Market clearing: $90 - 3P = 6P - 45$, so $P^* = 15$ and $Q = 45$. At $20, $Q_d = 30$ and $Q_s = 75$. So **30 haircuts** happen and excess supply is **45**. Receipts fall from $675 to $600 because demand is elastic over this range (midpoint ratio about 1.4).
>
> Barbers might add a free wash or beard trim, stay open longer, spend on a nicer shop, or quietly give money back. Each makes one barber more attractive without changing the posted price. These extras cost something, so a barber's gain is smaller than $20 minus the old cost suggests.

> [!question] 4. Spiral link  
> A rent cap and a delivery-pay floor both leave people disappointed. For each, say who is disappointed, what picks the winners, and what "hidden price" can appear.

> [!check]- Answer & Why  
> **Rent cap:** would-be tenants are disappointed. Queues, landlord choice or connections pick winners, and search time or side payments raise the true price of a flat.
>
> **Pay floor:** would-be riders are disappointed. Waiting, app rankings or favouritism might pick winners, and unpaid waiting or secret kickbacks lower the true pay per delivery.
>
> The shared logic: when the posted price cannot move to sort people, the sorting happens somewhere less visible.

---

### Retention Anchors

**Primitives**

- **Price floor:** a legal minimum price, binding only above the market price.
- **Excess supply:** $Q_s(F) - Q_d(F)$, the offers that find no buyer.
- **Rationing the right to sell:** whatever picks which willing sellers get to trade.

**Causal edges**

- Binding floor → fewer bought and more offered → glut.
- Price cannot fall → sellers compete by waiting, extras or hidden discounts.
- Inelastic demand → total receipts rise; elastic demand → total receipts fall.
- Longer time → larger responses → usually a larger glut.

**Refuted**

- "A floor raises every seller's income." Sellers who keep selling get a higher posted price; others lose their sales.
- "If total receipts rise, sellers all benefit." A group total can hide individuals who get nothing.

**One-line model:** a floor protects a **price**, not a **place in the market**.
