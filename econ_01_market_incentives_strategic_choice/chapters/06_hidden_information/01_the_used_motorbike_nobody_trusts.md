## The Used Motorbike Nobody Trusts

### Advance Organizer

So far, markets have traded goods that both sides could judge. A price moved, buyers and sellers chose how much to trade, and mutually useful deals happened.

This unit asks what changes when **the seller knows how good the item is and the buyer does not**. The problem appears with used vehicles, second-hand phones and job applicants.

Three tools you already have will do the work:

- **Chance-weighted average:** multiply each possible value by its chance, then add the results.
- **Gains from trade:** a sale helps both sides when the buyer values the item above the seller's minimum.
- **Market-clearing price:** this is the price where the amount buyers want matches the amount sellers offer.

> [!question] Entry Prediction  
> A lot has four used motorbikes, one in each condition. They look identical to buyers. Each owner knows their own engine.
>
| Condition | Owner's minimum price | Worth to a buyer who knew |
| --- | --- | --- |
| Excellent | $900 | $1,080 |
| Good | $700 | $840 |
| Fair | $500 | $600 |
| Poor | $300 | $360 |
>
> Every bike is worth more to a buyer than to its owner. There are many buyers. **Which bikes sell, and at about what price?** Write down your guess before going on.

> [!check]- Answer & Why  
> Only the Poor bike sells, at $360. All four sales *could* benefit both sides, but buyers cannot offer a different price for a bike they cannot identify. A single average offer is too low for the best owner, who leaves. That lowers the average, and the process repeats.

### Intuition to Formalism (Concreteness Fading)

#### The concrete scene

You are a buyer. The four bikes have the same paint, age and mileage. One has an excellent engine and one has a poor engine (slang for a badly flawed item is a **lemon**). You cannot tell which is which.

The owners can. When one side of a deal knows something important that the other side cannot see, this is **asymmetric information**.

Assume three things:

- Each bike is equally likely to be the one you get, a chance of 1 in 4.
- Buyers will pay up to the average value, without demanding extra for the risk.
- Buyers compete, so the offer gets bid up to that average.

In the picture below, compare what the **buyer sees** with what the **seller knows**. As the **offer drops**, the **best owner leaves**, until **only the worst remains**.

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![Four rounds of a motorbike lot. Buyers see identical bikes while sellers see engines of differing condition. The best remaining bike is wheeled away after each round until only the broken one is left.](Attachments/ch06_it01_v1.jpg)
*Same bikes, two views: each lower offer drives away the best bike still for sale.*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

#### Worked example: round by round

**Round 1.** All four bikes are offered. What is a mystery bike worth on average?

$$
\frac{1080 + 840 + 600 + 360}{4} = 720
$$

Buyers offer $720. The Excellent owner wants at least $900, so **that bike leaves**. *Why it matters:* buyers can no longer get an Excellent bike, so $720 is now too much to pay.

**Round 2.** Three bikes remain.

$$
\frac{840 + 600 + 360}{3} = 600
$$

Buyers offer $600. The Good owner wants $700 and **leaves**. *Why:* this owner accepted $720, but the departure of the Excellent bike pulled the offer below their minimum.

**Round 3.** Two bikes remain.

$$
\frac{600 + 360}{2} = 480
$$

The Fair owner wants $500 and **leaves**.

**Round 4.** Only the Poor bike remains, worth $360 to a buyer. Its owner wants $300, so it sells. Nobody else can leave, and the process stops.

#### The representational view

| Round | Bikes offered at the start | Offer (average value) | Who then leaves |
| --- | --- | --- | --- |
| 1 | Excellent, Good, Fair, Poor | $720 | Excellent |
| 2 | Good, Fair, Poor | $600 | Good |
| 3 | Fair, Poor | $480 | Fair |
| 4 | Poor | $360 | Nobody |

```mermaid
flowchart TD
    A["Buyers cannot tell bikes apart"] --> B["One offer covers every bike"]
    B --> C["Offer equals average value of bikes still for sale"]
    C --> D{"Is any owner's minimum above the offer?"}
    D -->|Yes| E["That owner withdraws a better bike"]
    E --> F["Average condition of the rest falls"]
    F --> C
    D -->|No| G["Resting point: nobody else leaves"]
```

Two names describe what you watched:

- **Adverse selection:** the terms on offer attract a mix tilted toward the worse items. Here, a low price keeps the lemon and drives away the good bikes.
- **Market unraveling:** adverse selection feeding on itself. Better items leave, the average falls, the offer falls, and more items leave.

The rounds are a thinking tool. Real buyers may reason this far ahead and offer a low price from the start.

#### Faded example: you finish it

> [!question] Buyers now value the bikes more  
> Owners' minimums stay at $900, $700, $500 and $300. Buyer values rise to $1,215, $945, $675 and $405.
>
> Round 1 is done for you: the average is $810, so the Excellent bike leaves.
>
> **Carry on until nobody else leaves. What is the final price, and which bikes sell?**

> [!check]- Answer & Why  
> **Round 2:** $(945 + 675 + 405)/3 = 675$. The Good owner wants $700 and leaves.
>
> **Round 3:** $(675 + 405)/2 = 540$. The Fair owner wants $500 and **stays**. The Poor owner stays too.
>
> **Result:** Fair and Poor sell at $540. Unraveling can stop partway. It stops as soon as the average value of the remaining bikes is high enough to keep all of their owners.

#### The abstract rule

For each kind of item, let $s$ be the seller's minimum and $v$ the buyer's value. At price $p$, only owners with $s \le p$ offer their items. Call the average $v$ of those items $V(p)$. Then:

$$
p_{\text{next}} = V(p_{\text{now}})
$$

The market rests at a price $p^*$ where:

$$
p^* = V(p^*)
$$

In words: **the price must match the average value of exactly the items that this price brings to market.**

### First-Principles Mechanism & Misconceptions

#### The causal core

In an ordinary market, a lower price changes **how many** units sellers offer. Here it also changes **which** units they offer.

Each departing owner imposes a cost on those who stay: the average falls, so the offer for the remaining bikes falls. The departing owner has no reason to take that into account.

#### When does it happen?

All of these need to hold for the process above:

1. Items differ in a way that matters to buyers.
2. Sellers know the difference and buyers cannot see it, so one price covers all.
3. Owners of better items have higher minimums.
4. At some stage, the average buyer value falls below an owner's minimum.

The **mix** also matters. If the lot held five Excellent bikes and one of each other kind, the average value would be exactly $900. All eight owners would accept.

Unraveling can even empty a market. George Akerlof's 1970 paper *The Market for "Lemons"* gave an example where quality runs smoothly down to worthless and no price produces any trade.

#### Misconception 1: "Pay the average and everyone keeps trading"

> [!question] Predict  
> A buyer says, "The average bike is worth $720 to me. I will always offer $720, so I will come out even." What goes wrong?

> [!check]- Answer & Why  
> **Refute:** $720 is the average over all four bikes, but the Excellent owner will not sell at that price. Only Good, Fair and Poor are offered, with an average value of $600. The buyer loses $120 on average.
>
> **Repair:** average over the bikes that are *actually offered at your price*, not every bike that exists.

#### Misconception 2: "Competition will fix it"

> [!question] Predict  
> A rival buyer tries to win back good bikes by outbidding everyone. Will competition restore the market?

> [!check]- Answer & Why  
> **Refute:** check what the rival gets at each higher offer.
>
| Offer | Bikes attracted | Average value | Rival's average result |
| --- | --- | --- | --- |
| $500 | Fair, Poor | $480 | loses $20 |
| $700 | Good, Fair, Poor | $600 | loses $100 |
| $900 | All four | $720 | loses $180 |
>
> **Repair:** competition pushes buyers to pay what items are worth to them on average. It does not let them see the engine. With these numbers, every offer high enough to attract a better bike loses money.

### Contrasting Cases

The owners' minimums are the same in every motorbike case.

| Case | Who knows the condition? | Buyer values (best to worst) | Outcome |
| --- | --- | --- | --- |
| **A. Small gains, hidden** | Sellers only | $1,080 / $840 / $600 / $360 | Unravels: 1 bike sells at $360 |
| **B. Large gains, hidden** | Sellers only | $1,440 / $1,120 / $800 / $480 | All 4 sell at $960 |
| **C. Everyone can see** | Both sides | Same as A | All 4 sell, each at its own price |
| **D. Nobody can see** *(non-example)* | Neither side | Same as A | All 4 sell at $720 |

**A against B:** information is hidden in both. In B, the average of $960 exceeds even the best owner's $900, so nobody leaves. **Hidden information makes unraveling possible, not certain.**

**A against C:** once buyers can see, each bike gets its own price and every useful trade can happen.

**A against D:** in D, owners face the same mystery as buyers. A random bike is worth an average of $600 to its owner, so $720 is acceptable to all. **Shared uncertainty is not asymmetric information.**

**Another non-example:** the price of identical, inspectable sacks of rice falls, and farmers sell fewer. The quantity changes, but the quality of each sack does not. That is ordinary movement along a supply curve.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain in your own words why one owner leaving can cause another to leave.

> [!check]- Answer & Why  
> The first to leave owns one of the better items. Without it, the average value of what remains is lower, so buyers offer less. The lower offer may fall below the next owner's minimum. The key link is that **price affects quality, and quality affects price**.

> [!question] 2. Discrimination  
> Which situation shows adverse selection?
>
> 1. A storm destroys crops and vegetable prices rise.
> 2. A shop pays one price for any used phone without testing the battery, and mostly gets weak batteries.
> 3. Two people trade a sealed box, and neither knows what is inside.

> [!check]- Answer & Why  
> **Only 2.** Owners know their battery life and the shop does not. The single price is most attractive to owners of weak phones. Situation 1 is a fall in supply. Situation 3 has uncertainty, but neither side knows more than the other.

> [!question] 3. Transfer: hiring  
> Firms compete for freelancers but cannot judge skill before hiring. There are equal numbers of three kinds.
>
| Skill | Value of an hour's work to a firm | Freelancer's minimum wage |
| --- | --- | --- |
| High | $30 | $24 |
| Middle | $22 | $16 |
| Low | $14 | $10 |
>
> Where does the wage come to rest? One firm then cuts its offer to $15 to save money. What happens to that firm?

> [!check]- Answer & Why  
> The average of all three is $22, so High leaves. The average of Middle and Low is $18, which keeps both. **The wage rests at $18.**
>
> At $15, Middle leaves, because their minimum is $16. The firm attracts only Low, worth $14, and **loses $1 per hour**. The pay cut changed who applied, not just what the firm paid.

> [!question] 4. Transfer: a price cap  
> Start with Case B, where all four bikes sell at $960. A law now caps the price at $650 to help buyers. Find the new outcome. Are buyers better off on average?

> [!check]- Answer & Why  
> Excellent ($900) and Good ($700) leave. Fair and Poor average $640 to buyers, so **both sell at $640**, even below the cap.
>
> Buyers paid the average value before and still do, so their average gain is zero both times. Half the trades have disappeared, and two would-be purchases of better bikes can no longer happen. The first-order goal was a lower price. The second-order effect was lower quality.

> [!question] 5. Spiral link: gains from trade and market price  
> In Case A, how much in gains from trade is lost compared with Case C? Why doesn't raising the price from $360 to $500 recover some of it?

> [!check]- Answer & Why  
> In Case C, the gains are $180 + 140 + 100 + 60 = 480$ dollars. In Case A, only the Poor bike trades, for a gain of $60. **The lost $420 is deadweight loss**: value that nobody receives.
>
> At $500, the Fair owner would return, but the average value of Fair and Poor is only $480. Buyers would overpay by $20 on average. A higher price does attract more bikes, but here it does not raise their average value enough to justify itself.

### Retention Anchors

**Primitives**

- **Asymmetric information:** one side knows something important that the other cannot see.
- **Adverse selection:** the terms offered attract a worse-than-average mix.
- **Market unraveling:** better items leave in successive waves as the average and the price fall.

**Causal edges**

- Hidden quality → one offer for different items
- One average offer → best owners may leave
- Best owners leave → average value falls → offer falls
- Useful trades disappear → deadweight loss

**Refuted beliefs**

- "Buyers can pay the all-item average." Average only over what that price attracts.
- "Competition fixes it." Competing bids do not reveal hidden quality.
- "Hidden information always destroys a market." Large enough gains or a good enough mix can keep everyone trading.
- "A price cap must help buyers." It can drive away the better items.

**One test to carry forward:** *At this price, who actually shows up, and what are they worth on average?*
