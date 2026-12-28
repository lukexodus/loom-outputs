## Added Value: What Vanishes If You Walk Away

### Advance Organizer

**Goal.** By the end, you can work out the most that any one player (a firm, a supplier, an app) can expect to keep from a deal.

**What you already have.** The value stick from the last unit: *total value created* is the customer's willingness to pay (the most they would pay) minus the supplier's willingness to sell (the least they would accept). Customers, firms and suppliers then split it.

**When to use this.** Use it when someone argues that a company will earn well because it is "essential," "popular," "first" or "huge."

> [!question] Entry Prediction  
> On a hot beach, 100 thirsty people would each pay up to $5 for a bottle of water. A bottle costs any stall $1. Three stalls each have enough stock for all 100 people, and buyers find them equally handy. Stall A opened first and currently sells 70 bottles.
>
> What is the most Stall A can expect to keep above its costs: about $400, about $280, or close to nothing? Decide before opening the answer.

> [!check]- Answer & Why  
> **Close to nothing.** Water matters enormously and Stall A is the favorite, but if A vanished, stalls B and C would serve all 100 people. Nothing of value would be lost. If A raises its price, B or C can offer the same bottle for less.
>
> $280 is the trap of reading current sales (70 bottles × $4) as something A is able to hold on to.

### Conceptual Why + Worked Example

#### Start with the contrasts

Each pair below sits inside one industry, so "that industry is simply good or bad" cannot explain the gap.

| Arena | Stronger position | Weaker position | Question that separates them |
| --- | --- | --- | --- |
| Established industry: PCs, 1990s | Microsoft, with very high margins on its software | Most PC assemblers, with thin margins | If this one firm vanished, could buyers get nearly the same thing elsewhere? |
| Platform: video games, late 1980s | Nintendo, which limited how many games outside makers could release | A typical outside game maker, working on Nintendo's terms | Which was easier to replace, the console that had the players or one game maker? |
| Direct-to-consumer (DTC, a brand selling straight to shoppers): mattresses | Tempur Sealy, an established maker that was profitable around 2020 | Casper, a well-known online brand that kept reporting losses and was bought out after about two years as a public company | How much would shoppers lose by buying a look-alike instead? |

[Inference] Reading these gaps through replaceability is an interpretation. Other causes, such as spending and management choices, also played a part.

The same lens fits last unit's cola story. A bottler does necessary work, but another capable bottler could in principle do it, while shoppers cannot get *that* cola without its owner. [Inference] Long-term contracts make an actual swap much harder than this simple picture suggests.

#### The idea

Ask what would be lost if one player walked away **and everyone else made the best new deals they could**.

$$
\text{Added value of X} = \text{Total value with X} - \text{Total value without X}
$$

**Added value** is that difference. It sets the **capture ceiling**: the most X can expect to keep above its own willingness to sell.

**Why is it a ceiling?** Suppose everyone together creates $100, and the others could create $70 without X. X's added value is $30. If X demands $40, the others get only $60. They would do better by leaving X out and sharing $70.

An **interchangeable player** is one whose added value is zero or close to it, because someone else can step in on similar terms.

#### The procedure

```mermaid
flowchart TD
    A["1. List who takes part, and who could step in"] --> B["2. Find total value with everyone"]
    B --> C["3. Remove player X, let the others make their best new deals"]
    C --> D["4. Subtract to get X's added value"]
    D --> E{"Close to zero?"}
    E -->|Yes| F["Interchangeable: expect X to keep little"]
    E -->|No| G["X has a ceiling: now ask how much it can really get, and for how long"]
```

#### Worked example: an online sunglasses brand

A DTC brand sells 1,000 pairs a year.

- Shoppers would pay up to **$60** for its design.
- A look-alike is worth **$55** to them.
- Factory A makes the brand's glasses and would accept as little as **$20** a pair. This is its cost.
- Factory B could make all 1,000 pairs instead, but its cost is **$21**.
- Look-alike sellers compete freely and can offer their pairs at cost, $20.

**Step 1: Total with everyone.** $1{,}000 \times (60 - 20) =$ **$40,000**.  
*Why:* value is what shoppers would pay minus what it takes to supply them. The price only decides who gets which slice.

**Step 2: Remove Factory A.** The brand moves to B: $1{,}000 \times (60 - 21) =$ **$39,000**.  
*Why:* the world without A is not a world without glasses. Everyone takes the next best option.

**Step 3: Factory A's added value.** $40{,}000 - 39{,}000 =$ **$1,000**, or $1 a pair.  
*Why it matters:* A makes *every single pair*, yet it cannot expect more than about $21 a pair. Above that, B is the better deal.

**Step 4: Remove the brand instead.** Shoppers buy the look-alike: $1{,}000 \times (55 - 20) =$ **$35,000**.

**Step 5: The brand's added value.** $40{,}000 - 35{,}000 =$ **$5,000**, or $5 a pair.  
*Why it matters:* the brand can charge at most $25. At $25, shoppers gain $60 - 25 = 35$, exactly what the look-alike at $20 gives them.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 190" role="img" aria-label="Total value with everyone is 40,000 dollars, without Factory A 39,000, without the brand 35,000. The gaps are the added values.">  
<title>Added value as the gap between bars (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="190" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#1a1a1a`">  
<text x="10" y="20" font-weight="bold">Total value in dollars (svg_diagram)</text>  
<text x="10" y="56">With everyone</text>  
<rect x="160" y="40" width="400" height="24" fill="`#2f6fb0`" />  
<text x="568" y="57">40,000</text>  
<text x="10" y="101">Without Factory A</text>  
<rect x="160" y="85" width="390" height="24" fill="`#8fb6da`" />  
<rect x="550" y="85" width="10" height="24" fill="`#e8871e`" />  
<text x="568" y="102">gap 1,000</text>  
<text x="10" y="146">Without the brand</text>  
<rect x="160" y="130" width="350" height="24" fill="`#8fb6da`" />  
<rect x="510" y="130" width="50" height="24" fill="`#e8871e`" />  
<text x="568" y="147">gap 5,000</text>  
<text x="160" y="178">Orange gap = added value = capture ceiling</text>  
</g>  
</svg>

**The business verdict.** Say the brand pays $8,000 a year in fixed costs for the ads and design that keep it popular. Its ceiling above factory costs is $5,000, so the best it can expect is a loss of $3,000. A product can sell well and still have too little added value to pay its bills.

### Faded Example

Now a platform. A town places 500 meal orders a week through two delivery apps.

- Dash handles 400 orders and Zip handles 100.
- Diners would pay up to $30 an order. Food costs $12 and the courier's willingness to sell is $6. Assume the apps have no cost per order.
- Both apps list the same restaurants and use the same couriers. Zip can absorb every order.
- Dash's 400 users would value an order at $29 on Zip. Zip's 100 users stay as they are.
- Dash charges $3 an order.

**Step 1 (done).** The players are diners, restaurants, couriers, Dash and Zip.

**Step 2 (done).** Total with everyone: $500 \times (30 - 12 - 6) =$ $6,000 a week.

> [!question] Your turn: Steps 3 to 5  
> 3. What is total value without Dash?  
> 4. What is Dash's added value, in total and per order it handles?  
> 5. Can Dash's $3 charge last? Dash says, "We're the biggest, so our lead protects itself." Is that right?

> [!check]- Answer & Why  
> **Step 3.** The 400 moved orders now create $29 - 18 = 11$ each, and the other 100 still create 12:
>
> $$
> 400 \times 11 + 100 \times 12 = 5{,}600
> $$
>
> **Step 4.** $6{,}000 - 5{,}600 = 400$. Dash's ceiling is $400 a week, or $1 per order it handles.
>
> **Step 5.** Dash collects $400 \times 3 = 1{,}200$, three times its ceiling. Diners and restaurants can do better through Zip, so expect the charge to fall or orders to leave.
>
> **Why size did not save it.** A *network effect* means a service gets more useful to each user as more people join. Here, restaurants and couriers are on both apps, so Zip offers almost the same network. A network protects a firm to the extent that users lose something real by leaving it. If many good restaurants were only on Dash, the world without Dash would be worse and its added value higher.

### Boundary Conditions & Failure Modes

**1. The replacement lacks room.** Suppose Factory B could make only 600 pairs and no other factory existed. Without A, total value is $600 \times 39 = 23{,}400$, so A's added value jumps from $1,000 to $16,600. Looking similar is not enough to be interchangeable. The replacement must be able to do the work.

**2. Moving has a cost.** If switching takes money, time or relearning, subtract that from the world without X. This raises X's added value.

**3. A ceiling is not a forecast.** A player may get far less than its added value. Where it lands depends on its structural bargaining position: who can walk away, and to what.

**4. Ceilings need not add up.** If only one owner has the design and only one factory can make it, removing either destroys all $40,000. Each has a ceiling of $40,000, but they cannot both receive it.

**5. Players can combine.** One of many factories may add almost nothing. If all of them act as a single seller, removing that seller can destroy a great deal.

**6. The answer has a date.** Imitation, the "copy machine" from Chapter 1, makes the next best option better and shrinks added value. A moat needs a benefit that raises added value *and* a barrier that stops others from matching it.

#### Tempting shortcuts

| Claim | What to check instead |
| --- | --- |
| "It's essential, like water." | Is *this seller* essential, or only the kind of thing it sells? |
| "It's hugely popular." | How much worse off are buyers with the next best option? |
| "It runs better than anyone." | Does a real gap exist, and can rivals copy the practices? Operational effectiveness that others match adds no lasting value. |
| "It got there first." | What stops a later firm from offering the same thing? |
| "It has a network effect." | Can users join a second network too, or move cheaply? |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: clinic software  
> Your firm sells scheduling software to 200 clinics. Judge one year at a time.
>
> - Each clinic values your software at $900 and a rival's at $850.
> - It costs either firm $300 to serve a clinic. The rival would offer its software at that cost.
> - Moving to the rival costs a clinic $150 in staff time.
> - Your fixed cost is $25,000.
>
> (a) Find your added value and the highest yearly price per clinic it supports.  
> (b) The rival builds a free import tool that cuts the moving cost to zero. What happens to your added value and your profit?

> [!check]- Answer & Why  
> **(a)** With you: $200 \times (900 - 300) = 120{,}000$. Without you: $200 \times (850 - 300 - 150) = 80{,}000$.
>
> Added value is **$40,000**, or $200 per clinic, so the price ceiling is $300 + 200 =$ **$500**. The best profit after fixed cost is $15,000.
>
> **(b)** Without you: $200 \times (850 - 300) = 110{,}000$. Added value falls to **$10,000**, or $50 per clinic, and the price ceiling to **$350**. The best result is now a **$15,000 loss**.
>
> **Why:** your product did not get any worse. The world without you got better. A counter-move can break a model purely by making you easier to replace.

> [!question] Problem 2: judge a pitch  
> "We launched the first refill subscription for household cleaner. We hold 60% of that market, and every home needs cleaner. Our margins are safe."
>
> Supermarket chains have just announced their own refills, made in the same factories. Judge the claim. What evidence would change your judgment?

> [!check]- Answer & Why  
> **The pitch has not shown a moat.** "First," "60%" and "every home needs it" do not say what households would lose if this firm vanished.
>
> [Inference] If supermarket refills clean as well and are as easy to get, the firm's added value is small and its high margins are unlikely to last.
>
> **Evidence that would change this:** households would pay clearly more for its formula or service, or would face a real cost to move, *and* something stops the chains from matching that. Test it by watching how many customers stay once a cheaper supermarket refill is on the shelf.

### Retention Anchors

- **Trigger:** when you hear "essential," "popular," "first," "biggest" or "best run," ask, "What vanishes if this player walks away?"
- **Invariant:** added value = total with the player − total without it.
- **Invariant:** it is the most the player can expect to keep, not a promise that it will.
- **Trap:** removing the player but forgetting to let everyone else rearrange.
- **Trap:** treating revenue, sales volume or market share as added value.
- **Trap:** calling a player interchangeable without checking that replacements have enough room and what moving costs.
- **Next:** airlines carry people who badly need to travel, yet struggle to keep profit. Bring this test with you.
