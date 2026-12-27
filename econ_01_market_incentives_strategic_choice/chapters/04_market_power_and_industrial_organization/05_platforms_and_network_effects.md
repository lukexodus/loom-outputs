## Platforms and Network Effects

### Advance Organizer

In the last unit, rivals stayed out because something blocked them, such as a large fixed cost. This unit adds a barrier that **the users themselves create**.

It applies to **platforms**, which are businesses that connect people who want to reach each other, such as a food delivery app or a weekend craft market. You will learn to answer two questions:

1. Why would a business charge some users nothing, even though serving them costs money?
2. Why can an early leader stay ahead of a better newcomer?

Next comes the question of what rules might do about market power.

> [!question] Entry Prediction  
> A delivery app has **no rival** in town. Serving each diner costs it $2 a month.
>
> Can charging diners $0 ever earn the app *more* than charging them $5? Commit to yes or no, with one sentence of reasoning.

> [!check]- Answer & Why  
> **Yes, it can, though not always.** Diners are also something the app offers to restaurants. More diners can make restaurants more willing to join and pay. The loss on diners is worth taking only if the gain from restaurants is larger.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two groups, one app

An invented app, PlateRun, connects diners with restaurants.

- Diners join for the choice of restaurants.
- Restaurants join to reach diners.

Each group cares how many of the *other* group show up.

A **network effect** exists when one more user changes how valuable the product is to other users. It can work in two directions:

- **Same-side:** users affect others like themselves. One more friend on a chat app gives you one more person to message.
- **Cross-side:** users affect the other group. One more diner makes the app more useful to restaurants.

Network effects can also be negative. One more restaurant may take orders away from the restaurants already there.

A **two-sided market** is one where a platform serves two distinct groups, sets terms for each, and each group's participation affects what the platform is worth to the other.

#### Worked example: should diners pay?

PlateRun compares two plans. The figures are monthly and show where numbers settle after both groups react. The restaurant fee stays at $100. Serving a restaurant costs $10.

|  | Plan A | Plan B |
| --- | --- | --- |
| Diner fee | $5 | $0 |
| Diners | 1,000 | 5,000 |
| Restaurants | 40 | 200 |

**Step 1. Find the profit on each side.** Use (fee − cost per user) × users. The two groups are separate sources of money, so count each one.

| Side | Plan A | Plan B |
| --- | --- | --- |
| Diners | (5 − 2) × 1,000 = $3,000 | (0 − 2) × 5,000 = −$10,000 |
| Restaurants | (100 − 10) × 40 = $3,600 | (100 − 10) × 200 = $18,000 |
| **Total** | **$6,600** | **$8,000** |

**Step 2. Compare totals, not sides.** The diner side alone looks terrible in Plan B. The business as a whole earns $1,400 more.

**Step 3. Trace why.** The diner side gives up $13,000 (from +$3,000 to −$10,000). The restaurant side gains $14,400. The gain is bigger.

Fixed costs are left out because they are the same in both plans, so they do not change which plan wins.

This is a **cross-side subsidy**: charging one side below what it costs to serve them, because their presence raises what the platform can earn from the other side.

#### Representational: the loop and the test

```mermaid
flowchart LR
    F["Diner fee cut from 5 to 0"] --> D["More diners"]
    D -->|"app worth more to restaurants"| R["More restaurants"]
    R -->|"app worth more to diners"| D
    R --> G["Gain on restaurant side"]
    F --> L["Loss on diner side"]
    G --> T{"Gain bigger than loss?"}
    L --> T
    T -->|"Yes"| Y["Subsidy pays"]
    T -->|"No"| N["Subsidy loses money"]
```

The first-order effect is more diners. The second-order effect is more restaurants, which then attracts still more diners.

#### Faded example: you finish the test

A craft market connects shoppers and stall sellers. Serving a shopper costs $1 (cleaning, security). Serving a stall costs $20. The stall fee stays at $50.

|  | Paid entry | Free entry |
| --- | --- | --- |
| Entry fee | $3 | $0 |
| Shoppers | 400 | 1,000 |
| Stalls | 20 | 50 |

> [!question] Complete the steps  
> Find total profit under each option. Should entry be free?

> [!check]- Answer & Why  
> **Paid entry:** (3 − 1) × 400 + (50 − 20) × 20 = 800 + 600 = **$1,400**.
>
> **Free entry:** (0 − 1) × 1,000 + (50 − 20) × 50 = −1,000 + 1,500 = **$500**.
>
> **Keep charging.** Free entry brings more shoppers and more stalls, but the shopper side gives up $1,800 while the stall side gains only $900. A cross-side effect makes a subsidy *possible*. It does not make it *profitable*.

#### Abstract invariant

$$
\text{Subsidize side A if: extra profit from side B} > \text{profit given up on side A}
$$

The side that gets the low price tends to be the one that:

- **is price sensitive** (elastic demand), so a lower fee brings many more of them; and
- **is highly valued by the other side**, so each arrival raises what the platform can earn there.

Weigh both together, along with the cost of serving each group.

### First-Principles Mechanism & Misconceptions

#### The causal "why": a margin with two parts

The platform keeps adding diners while the benefit of doing so covers the cost. The benefit of an extra diner has two parts:

1. what that diner pays, plus
2. what the platform earns because that diner attracts restaurants.

In PlateRun, the 4,000 extra diners brought 160 extra restaurants. At $90 margin each, that is $14,400, or **$3.60 per extra diner**. Each costs $2 to serve, so each adds $1.60 even while paying nothing.

The fee cut also gives up $5 on each of the 1,000 diners who would have paid. This is the familiar price cut on earlier units:

$$
4{,}000 \times 1.60 - 1{,}000 \times 5 = 1{,}400
$$

#### Misconception: "below cost means foolish, or out to destroy rivals"

> [!question] Predict  
> A friend says: "PlateRun loses $2 on every diner. Either the managers can't add, or they're trying to kill the competition." Using Plans A and B, what do you say?

> [!check]- Answer & Why  
> **Refute:** PlateRun has no rival in this example, yet Plan B still earns $1,400 more. Neither foolishness nor a rival is needed to explain the price.
>
> **Repair:** Judge a platform's prices **across both sides together**. A loss on one side can be the cost of creating what the other side pays for.
>
> **Boundary:** This does not show that every low price is harmless. A price can be a bad bet, as in the craft market. A firm can also price low to push rivals out. "Below cost" alone cannot tell you which case you are looking at.

One second-order effect to watch: "free" for diners may not mean free overall. Restaurants may raise menu prices to recover part of their fee, so diners can pay indirectly. How much depends on the market.

#### Why an early leader can stay ahead

A **switching cost** is what you must give up or spend to move to a rival: saved history, earned ratings, setup time, or learning a new system.

**Worked example.** A chat app is worth $0.50 a month to you for each friend on it. All 20 friends use OldChat, and each friend uses only one app. NewChat has a nicer design, worth an extra $3 a month to you. Moving costs you the equivalent of $2 a month in lost history and setup.

| Situation | Value of NewChat after switching cost | Value of OldChat | You choose |
| --- | --- | --- | --- |
| You move alone | 0 + 3 − 2 = $1 | 20 × 0.50 = $10 | Stay |
| All 20 friends move too | 10 + 3 − 2 = $11 | $0 | Move |

Moving together would leave you better off ($11 instead of $10). Yet nobody wants to go first. If everyone faces your numbers, the whole group can stay on the app with the weaker design.

This is a possible **market failure**: competition does not necessarily move people to the better product.

> [!question] Faded step: how many must go first?  
> Let $n$ be the number of friends already on NewChat, with $20 - n$ still on OldChat. Above what value of $n$ do you switch?

> [!check]- Answer & Why  
> Set the two values equal:
>
> $$
> 0.5n + 3 - 2 = 0.5(20 - n)
> $$
>
> This gives $n + 1 = 10$, so $n = 9$. At 9 you are indifferent, and with **10 or more** you switch.
>
> Every friend who moves raises NewChat's value *and* lowers OldChat's. That is why movement, once large enough, can speed up.

```mermaid
flowchart TD
    A["Early lead in users"] --> B["Leader worth more to each user"]
    B --> C["New users pick the leader"]
    C --> A
    B --> E["Leaving alone costs more"]
    S["Switching cost"] --> E
    E --> H["Current users stay"]
    H --> A
```

#### When the lead is fragile

A lead is not permanent. It tends to weaken when:

- users can cheaply use two apps at once, so trying a newcomer means giving up little;
- switching costs are low, for example if ratings and history can be moved;
- the network effect is local, so a newcomer only needs to win one town or club;
- crowding turns extra users into a nuisance;
- different groups want quite different features.

### Contrasting Cases

| Case | Who affects whose value? | Diagnosis |
| --- | --- | --- |
| Chat app gains users | Users help other users | Same-side network effect |
| Delivery app gains diners | Diners help restaurants | Cross-side effect in a two-sided market |
| **Non-example:** a rice cooker becomes a bestseller | Your cooker works no better because others own one | Popularity, not a network effect |
| **Non-example:** a factory's average cost falls as output rises | Fixed cost is spread over more units | A cost advantage, not extra value from other users |
| **Non-example:** a grocer sells eggs below cost so shoppers buy other items | The same shopper pays elsewhere | Below-cost pricing, not a cross-side subsidy |

**Link to "Same Product, Different Prices".** There, a seller charged groups different prices for the same thing, mainly using differences in elasticity. A platform also uses elasticity, but it has an extra reason: one group's price changes how much the *other group* wants to join.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain, without the tables, why a platform may charge one side nothing and still gain.

> [!check]- Answer & Why  
> A free price draws more users on that side. Their presence makes the platform more valuable to the other side, which joins in greater numbers or pays more. It pays off only if that extra profit exceeds what is given up on the free side. Naming the feedback without comparing gain and loss is an incomplete answer.

> [!question] 2. Discrimination  
> Classify each as a switching cost, a sunk cost, or neither:  
> (a) a seller would lose 300 good ratings by moving to another marketplace;  
> (b) a non-refundable joining fee already paid, which has no effect on what you can get or must pay from now on;  
> (c) the monthly fee you would stop paying if you left.

> [!check]- Answer & Why  
> (a) **Switching cost.** Moving causes a future loss, so it should affect the decision.
>
> (b) **Sunk cost.** It is gone whether you stay or leave, so it should not affect the decision.
>
> (c) **Neither.** It is money you *save* by leaving. It counts in the comparison but is not a cost of moving.

> [!question] 3. Novel transfer: a regulation  
> A city requires delivery apps to charge diners at least the $2 a month it costs to serve them. A supporter says, "This only affects diners, and only by $2." Starting from Plan B, trace the likely effects.

> [!check]- Answer & Why
>
| Link in the chain | Likely effect |
| --- | --- |
| First-order | The diner fee rises from $0 to $2, so some diners leave. |
| Cross-side | The app is worth less to restaurants, so some leave or will pay less. |
| Feedback | Less restaurant choice drives away more diners. |
| Platform response | It may change the restaurant fee or its service. |
>
> The supporter looked at one side only. The size of each effect depends on how strongly each group responds. These facts alone do not tell you whether people are better or worse off overall. Restaurant fees, menu prices and rival apps could all change.

> [!question] 4. Novel transfer: a challenger  
> A new second-hand marketplace can sign up either 2,000 people scattered across a country or 2,000 students on one campus who trade with each other in person. Which is the stronger start, and why?

> [!check]- Answer & Why  
> **The campus.** What matters is how many *useful* trading partners each user finds, not the total sign-ups. A dense local group gives buyers and sellers more matches, which can start the feedback loop. Scattered users may find nobody nearby. This assumes campus users are willing to try it; high switching costs could still hold them back.

> [!question] 5. Spiral link: externalities  
> In "The Generator Next Door", some effects on others were left out of the decision maker's private choice. How does joining a platform resemble this, and what can the platform's subsidy do about it?

> [!check]- Answer & Why  
> A diner who joins creates an **external benefit** for restaurants but decides using only private benefit and cost. So too few diners may join at a price equal to cost. By collecting money from restaurants and lowering the diner fee, the platform takes some of that benefit into account, much like a corrective subsidy.
>
> It need not reach the most efficient result. The platform counts what it can *earn*, which can differ from the full benefit to everyone, and it may use market power to charge a high markup on the paying side.

### Retention Anchors

**Primitives**

- **Network effect:** another user changes the product's value to others.
- **Two-sided market:** a platform serves two groups whose participation affects each other.
- **Cross-side subsidy:** price one side below cost to earn more through the other.
- **Switching cost:** what moving to a rival makes you give up or spend.

**Causal edges**

- Lower fee on A → more A users → more value to B → more B users or higher willingness to pay.
- Subsidy pays only if gain on B > profit given up on A.
- Early lead + network effect + switching cost → users hesitate to leave alone.

**Refuted misconceptions**

- "Below cost is always irrational or aimed at rivals." It can raise total profit with no rival at all.
- "Free always pays on a platform." The craft market lost profit by going free.
- "The better product always wins." Users may stay because nobody wants to move first.
