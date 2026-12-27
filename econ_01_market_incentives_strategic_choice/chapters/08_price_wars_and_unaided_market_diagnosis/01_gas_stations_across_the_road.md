## Gas Stations Across the Road

### Advance Organizer

In **ch04.it02: Monopoly Output and Markup**, a lone seller sold less and charged more than **marginal cost**, the cost of one more unit. In **ch07.it03: The Prisoner's Dilemma in Markets**, each rival had a private reason to cut price even though both earned less when both did.

This unit follows that cut all the way down. If two sellers offer the same thing and can keep changing prices, **where does the cutting stop?**

| Market | Who sets price | What limits it |
| --- | --- | --- |
| Monopoly | one seller | buyers' willingness to pay |
| **This unit** | two sellers of identical goods | the rival's next move |

> [!question] Entry Prediction  
> Two gas stations face each other. Each pays $3.00 for every extra gallon it sells, and both now charge $4.00. Either may change its price at any time. Where do prices end up?
>
> A) Near $4.00, because neither wants a war  
> B) Around $3.50, splitting the difference  
> C) Within a few cents of $3.00  
> D) Near $3.00 only if many more stations open
>
> Pick one and write down your reason.

> [!check]- Answer & Why  
> **C**, under the conditions below. At any price comfortably above $3.00, one station can shave a penny, take every driver and earn more. That reason to cut survives until the margin is almost gone. Two sellers are enough.

### Intuition to Formalism (Concreteness Fading)

#### The road

Station A and Station B sell **identical fuel**. Drivers see both price boards, can cross the road at no cost, and buy wherever it is cheaper.

<!-- tapestry-visual:start id=ch08.it01.v1 -->
![Two matching gas stations across a road. Cars crowd the station with the slightly lower price while the other station's pumps are empty.](Attachments/ch08_it01_v1.jpg)
*Same fuel, visible prices, easy crossing: the slightly cheaper station gets the drivers.*
<!-- tapestry-visual:end id=ch08.it01.v1 -->

Together the stations face drivers who buy **1,000 gallons a day** at any price in the range we study. The rules:

- **Equal prices:** they split the drivers, 500 gallons each.
- **One cheaper:** it sells all 1,000, and either station is able to serve them all.
- **Daily profit:** (price − $3.00) × gallons sold. Rent comes later.

This setup is **price competition with identical goods**, often called *Bertrand competition* after the mathematician Joseph Bertrand.

#### The first temptation

|  | B stays at $4.00 | B charges $3.99 |
| --- | --- | --- |
| **A stays at $4.00** | A $500, B $500 | A $0, B $990 |
| **A charges $3.99** | A $990, B $0 | A $495, B $495 |

With only these two choices, cutting is better whatever the other does ($990 beats $500, and $495 beats $0). Both cut, and both end below $500. That is the prisoner's dilemma.

#### Now keep going

A **best response** is the price that earns you the most, given the rival's current price. Let the stations take turns, moving in one-cent steps.

| Move | A's price | B's price | A's profit | B's profit |
| --- | --- | --- | --- | --- |
| Start | $4.00 | $4.00 | $500 | $500 |
| A cuts | $3.99 | $4.00 | $990 | $0 |
| B cuts | $3.99 | $3.98 | $0 | $980 |
| A cuts | $3.97 | $3.98 | $970 | $0 |
| … | … | … | … | … |
| B cuts | $3.03 | $3.02 | $0 | $20 |
| A matches | $3.02 | $3.02 | $10 | $10 |

This chain of cuts is the **undercutting spiral**. At $3.02, going down to $3.01 would double A's gallons but halve its margin, so it still earns $10. No further cut pays *more*. (If A takes that equally good $3.01 instead, B matches it and the spiral stops there.)

```mermaid
flowchart TD
    A["Look at the rival's price"] --> B{"Would a one-cent undercut earn more than matching?"}
    B -- "Yes" --> C["Cut: take all the drivers"]
    C --> D["Rival now sells nothing"]
    D -- "Rival faces the same question" --> A
    B -- "No" --> E["Spiral stops within 2 cents of cost"]
```

The turn-taking is a way to *test* prices, not a claim that real stations move politely in order. A resting point is a **Nash equilibrium**: neither station can earn more by changing only its own price.

#### The general rule

Let $p$ be the shared price, $c$ the cost per gallon, $s$ the smallest price step, and $Q$ the total gallons.

- Matching earns $(p-c)\times \frac{Q}{2}$.
- Undercutting earns $(p-s-c)\times Q$.

Undercutting pays more when

$$
(p-s-c)\,Q > (p-c)\,\frac{Q}{2}
$$

Divide by $Q$, double both sides and rearrange:

$$
p - c > 2s
$$

**Invariant:** while the margin is more than two price steps, someone gains by cutting. As the step shrinks toward zero, the resting price closes in on cost. If any price at all is allowed, the only equilibrium is $p = c$. This is **price driven to marginal cost**.

### First-Principles Mechanism & Misconceptions

#### Why a penny moves so much

Total fuel buying did not change at all in our model. Each *station's* sales, however, are extremely price-sensitive, because a perfect substitute sits across the road.

Cutting from $4.00 to $3.99 is a price change of −0.25%. The cutter's gallons go from 500 to 1,000, a change of +100%. That ratio, about 400 in size, is enormous **elasticity** for one seller inside a market whose total demand does not budge.

The cutter gains a lot of volume and gives up only one cent on the gallons it already sold.

#### Refuting a tempting idea

**Predict:** "Only a market with many firms can force price down to cost." Do you agree?

> [!question] Commit first  
> What is the smallest number of sellers needed for the spiral to run, and why?

> [!check]- Answer & Why  
> **Two.** The spiral needs one rival whose customers can be captured with a tiny cut. A third or tenth station adds more would-be cutters, but the reason to cut already exists with one opponent.

**Refute:** in the table above, two stations took the margin from $1.00 to about a cent or two.

**Repair:** don't just count firms. Ask: *can a small price cut capture the rival's buyers, can the cutter serve them, and does the extra volume earn more?*

#### Boundary conditions

| If this changes | Then |
| --- | --- |
| Drivers can't see prices before pulling in | A cut attracts few or none, so price can stay above cost |
| Crossing the road is costly | A penny is too small a reason to switch |
| Fuels are not seen as the same | Some drivers stay despite a higher price |
| A station cannot serve the extra drivers | The rival keeps some customers, and the simple rule can fail |
| Costs differ | The cheaper-cost station can win while keeping a margin |

#### Second-order effects

**Who gains:** joint daily profit falls from $1,000 to $10 or $20. Drivers keep the difference. Since gallons are unchanged here, this is mainly a **transfer** from stations to drivers, not new value created. If cheaper fuel led people to buy more, total surplus would also rise.

**What about rent?** Suppose each station owes $100 a day under its current lease. At $3.02, each earns $10 toward it and loses $90. The signed rent is **sunk** for today's pricing, so selling still beats closing. When a lease comes up for renewal, rent becomes avoidable and one station may leave. The survivor can then raise price, unless a new rival can easily enter.

### Contrasting Cases

|  | Case 1: twin stations | Case 2: unequal costs | Non-example: hidden prices |
| --- | --- | --- | --- |
| Costs | $3.00 each | A $3.00, B $3.20 | $3.00 each |
| Drivers | see both prices | see both prices | must pull in to learn a price; crossing is a hassle |
| Effect of a penny cut | captures everyone | captures everyone | goes unnoticed |
| Likely resting price | $3.01 or $3.02 | A at $3.19, B at $3.20 | can remain well above $3.00 |
| Profit | tiny | A earns $190, B $0 | can be substantial |

In Case 2, A could match B at $3.20 and earn $100, but charging $3.19 earns $190. B cannot go lower without losing money. The winner's price is pinned just under the **rival's** cost.

The non-example also has two sellers and identical fuel. What is missing is the link that drives the spiral: a lower price bringing in the rival's buyers.

#### Faded example: copy shops

Two neighboring copy shops pay 2¢ per extra page and both charge 10¢. Customers buy 2,000 pages a day, split equally on ties. Prices move in 1¢ steps, and either shop can print all the pages.

**Step 1 (worked).** Matching earns 8¢ × 1,000 = $80. Charging 9¢ earns 7¢ × 2,000 = $140. Cut.

> [!question] Step 2  
> Both now charge 5¢. Does undercutting still pay? Show both profits.

> [!check]- Answer & Why  
> Matching earns 3¢ × 1,000 = $30. Charging 4¢ earns 2¢ × 2,000 = $40. **Yes**, because the doubled volume outweighs the lost cent.

> [!question] Step 3  
> Where does the spiral stop, and why there?

> [!check]- Answer & Why  
> At **3¢ or 4¢**. At 4¢, matching earns $20 and cutting to 3¢ also earns $20. The margin, 2¢, is no longer *more than* two price steps.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why is a shared price of $3.40 at the two gas stations not an equilibrium? Use numbers.

> [!check]- Answer & Why  
> Each earns $0.40 × 500 = $200. One station can charge $3.39 and earn $0.39 × 1,000 = $390. A profitable solo move exists, so $3.40 fails the **unilateral deviation test**.

> [!question] 2. Discrimination  
> Where is price most likely to be pushed near cost?  
> (a) Two side-by-side vendors selling the same bottled water with large price signs  
> (b) Two identical pharmacies in towns 40 km apart  
> (c) Ten identical food stalls that reveal prices only after you sit and order

> [!check]- Answer & Why  
> **(a)**, provided each vendor has enough bottles. A small cut is visible and switching is easy. In (b) travel protects each seller. In (c) there are many firms, but a hidden cut cannot draw buyers in.

> [!question] 3. Novel transfer: a new regulation  
> A law bans selling fuel below $3.30. Both stations cost $3.00. Predict the price, each station's profit, who gains compared with a price of $3.02, and one likely second-order effect.

> [!check]- Answer & Why  
> Both charge **$3.30**, since the **price floor** stops the spiral there. Each earns $0.30 × 500 = **$150**. Stations gain and drivers pay 28¢ more per gallon. With gallons fixed in this model, that is a transfer. Likely next: rivalry moves to free extras or faster service, or the protected margin attracts entry that thins each station's sales. If real demand fell at the higher price, there would also be deadweight loss.

> [!question] 4. Spiral link: ch07.it03  
> The first penny cut formed a prisoner's dilemma. Does "undercut" remain best at *every* rival price?

> [!check]- Answer & Why  
> **No.** A dominant strategy is best whatever the rival does. Here the best response depends on the rival's price: undercut when it is high, match when it is one cent above cost, and price higher (selling nothing) if it is below cost. The spiral is a series of best responses that ends at a Nash equilibrium.

> [!question] 5. Spiral link: ch01.it01, Four Markets That Surprise Us  
> A friend says, "With just two sellers, they must have nearly monopoly power." Explain the surprise in two sentences.

> [!check]- Answer & Why  
> Power depends on whether buyers can readily leave, as well as on the number of sellers. When identical goods, visible prices and free switching let one cent move every buyer, each of the two sellers has a strong reason to cut until price is close to cost.

### Retention Anchors

**Primitives**

- **Price competition with identical goods:** buyers go to the lower price.
- **Undercutting spiral:** each best response invites another cut.
- **Price driven to marginal cost:** with equal costs and very fine price steps, the margin nearly vanishes.

**Causal edges**

- Visible, identical, easy to switch → tiny cut captures the market → cutting pays → margin shrinks.
- Margin of two price steps or less → no strictly profitable undercut.
- Price near marginal cost + fixed rent → losses → possible exit → price may rise.

**Refuted**

- "It takes many firms to push price to cost." Two can do it under these conditions.
- "Many firms guarantee price at cost." Not if buyers cannot find or reach the cheaper one.

**Carry forward:** before predicting a price war, ask what a one-cent cut actually wins. Next, **Choosing Capacity** looks at rivals deciding how much to be able to sell.
