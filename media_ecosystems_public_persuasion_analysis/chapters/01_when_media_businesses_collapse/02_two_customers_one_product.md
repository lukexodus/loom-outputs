## Two Customers, One Product

### Advance Organizer

**Where this fits.** In *The Paper That Lost Its Classifieds*, money from classified ads helped pay for reporting (a cross-subsidy bundle) until unbundling pulled the two apart. This unit looks underneath that collapse at who was paying, and for what.

**The problem it solves.** When an outlet or platform is in a controversy, people often ask only, "What does the audience want?" That can miss the group supplying most of the money.

**Terms you need first:**

- A **market** is any arrangement where parties trade something.
- An **advertiser** pays to put a message in front of people.
- **Inventory** is the stock of goods a business has available to sell.
- To **subsidize** someone is to cover some or all of the cost of what they get.

> [!question] Entry Prediction  
> A town has two papers. One costs $1 a copy. The other is free and carries shop ads. Which has a paying customer it must keep satisfied?
>
> (a) Only the $1 paper (b) Only the free paper (c) Both
>
> Commit to an answer and a one-sentence reason.

> [!check]- Answer & Why  
> **(c) Both.** The $1 paper has readers who can stop buying (and perhaps advertisers too). The free paper has shops that can stop paying. A price of zero for *readers* does not mean nobody pays.

---

### Intuition to Formalism

#### Concrete: a free weekly

*The Corner Sheet* is an invented free paper.

- Readers pick up 10,000 copies a week (assume one reader per copy).
- Making and delivering the paper costs $6,000 a week.
- 20 shops each pay $350 a week for ad space.
- Readers pay nothing.

**Worked Example: trace the market**

**Step 1. List the groups the paper serves:** readers and shops.  
*Why:* you cannot find the customer if you only count the people who read.

**Step 2. Follow the money.** Readers pay $0. Shops pay $20 \times \$350 = \$7{,}000$.

$$
\text{Profit} = \$7{,}000 - \$6{,}000 = \$1{,}000
$$

*Why:* money shows whose departure would cut revenue directly.

**Step 3. Name what each group gets.** Readers get news. Shops get a chance to be noticed by readers.  
*Why:* shops are not paying for paper and ink. Blank pages that nobody picked up would be worth nothing to them.

**Step 4. Name what is being sold.** The paper gathers readers' attention and sells shops a share of it.  
*Why:* this is **attention as inventory**. The ad spaces are the units on the shelf, and readers' attention gives them value. This week's unsold space cannot be saved and sold after the week is over. A shop buys a chance to be noticed, with no guarantee that anyone acts on the ad.

**Step 5. Name who subsidizes whom.** Shops subsidize readers.  
*Why:* serving readers costs $6,000, readers cover none of it, and shop money covers all of it. Readers are the **subsidized side**.

#### Representational: the two sides

```mermaid
flowchart LR
    R["Readers<br/>SUBSIDIZED SIDE"]
    O["The Corner Sheet<br/>outlet"]
    S["Shops as advertisers<br/>PAYING SIDE"]
    O -->|"news at $0"| R
    R -->|"attention"| O
    S -->|"$7,000 per week"| O
    O -->|"access to readers' attention"| S
```

|  | Readers | Shops |
| --- | --- | --- |
| Get | News | A chance to be noticed |
| Give | Attention | Money |
| Weekly payment | $0 | $7,000 |
| Might leave if | The news gets dull or ads crowd it out | Readers shrink or the price seems too high |

#### Abstract: the invariant rule

A **two-sided market** is one where a business serves two distinct groups, and at least one group values the service because the other is there.

The **subsidized side** is the group charged less than it costs to serve, with money from the other side covering the gap.

For any outlet, ask:

1. Who are the two sides?
2. What does each get and give?
3. Who subsidizes whom?

---

### First-Principles Mechanism & Misconceptions

#### Why charge one side nothing?

The price to one side changes what the other side will pay. Suppose *The Corner Sheet* starts charging readers $1.

> [!question] Faded Example: complete the last two steps
>
> 1. Pickups fall from 10,000 to 3,000.
> 2. Reader money is $3{,}000 \times \$1 = \$3{,}000$.
> 3. With fewer readers, shops now pay $2,100 in total.
> 4. Cost falls to $4,500 because fewer copies are made.
>
> **You do:** find the new profit. Then explain whether charging readers helped.

> [!check]- Answer & Why  
> Revenue is $\$3{,}000 + \$2{,}100 = \$5{,}100$. Profit is $\$5{,}100 - \$4{,}500 = \$600$, which is $400 less than before.
>
> Charging readers created new revenue, but it removed readers, which shrank what could be sold to shops. The shops' payments fell by $4,900.
>
> This does not show that free is always better. If few readers had left, charging might have raised profit.

#### The loops that tie the sides together

```mermaid
flowchart TD
    A["More readers"] -->|"more attention to sell"| B["More shop money"]
    B -->|"pays for better news"| A
    B -->|"often means more ad space"| C["More ad clutter"]
    C -->|"pushes readers away"| A
```

The loop between readers and shop money is **reinforcing**. It can drive growth, and it can also drive collapse, since fewer readers bring less money, weaker news, and still fewer readers. The path through ad clutter is **balancing**: selling more space can eventually reduce the attention that made the space valuable.

#### Misconception: "A free service has no paying customer it must satisfy"

> [!question] Predict  
> A video app is free to viewers. Large advertisers object to the videos their ads appear beside. If viewers keep watching, does the app have any reason to change its rules?

> [!check]- Answer & Why  
> **Yes.** Viewers supply attention, but advertisers supply money, and they can withdraw it while every viewer stays.

**Refute with a real case.** In 2017, news reporting showed that major brands' ads were appearing beside extremist videos on YouTube. Many advertisers paused spending. YouTube responded by tightening its rules on which videos could earn ad money and giving advertisers more control over placement. Viewers were still watching for free.

**Repair.** "Free" tells you *your* price. It does not tell you who pays. Ask who supplies the money and what they need in return.

**Limits of the rule:**

- An advertiser does not automatically control every decision. Its leverage tends to be greater when it supplies a large share of revenue and is hard to replace.
- Users still matter. If they leave, there is less attention to sell.
- "You are the product" is only a rough slogan. What advertisers usually buy is access to your attention, and the service still has to win it.
- Some platforms have more than two sides, such as viewers, advertisers, and video creators.

---

### Contrasting Cases

| Case | Who gets the service? | Who pays? | Two-sided? | Who is subsidized? |
| --- | --- | --- | --- | --- |
| Free web search with ads | Searchers and advertisers | Advertisers | Yes | Searchers |
| $1 paper costing $3 per copy to serve, with ads | Readers and advertisers | Both | Yes | Readers, partly |
| Wikipedia (**non-example**) | Readers | Mainly donors, many of them readers | No | Not a two-sided subsidy |
| Bakery (**non-example**) | Bread buyers | Bread buyers | No | Nobody |

The $1 paper shows that the subsidized side **can still pay something**. Here advertisers would need to cover the remaining $2 per copy for the paper to avoid a loss.

Wikipedia shows that **free does not always mean two-sided**. Donations support the service, but donors are not buying access to other readers' attention. There is still a funder to consider.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a business might charge its audience nothing even though serving them costs money.

> [!check]- Answer & Why  
> A zero price helps gather a larger audience. Their attention is valuable to advertisers, whose payments can cover the cost of serving them. The audience is the subsidized side. This works only if advertiser money, plus any other revenue, is enough to cover costs over time.

> [!question] 2. Discrimination  
> Which is a two-sided market?
>
> (a) A volunteer's free birdwatching newsletter, paid for from her own pocket  
> (b) A free podcast app that sells ad slots to companies  
> (c) A shop that sells headphones to listeners

> [!check]- Answer & Why  
> **(b).** Listeners and advertisers are distinct groups, and advertisers value the app because listeners are there. In (a), the volunteer funds the readers, but no second group is buying access to them. In (c), there is an ordinary sale between the shop and its buyers.

> [!question] 3. Novel transfer  
> A fitness app has 200,000 users who pay nothing. Sportswear brands pay it $90,000 a month, and it costs $70,000 a month to run. One brand, paying $30,000, threatens to leave because its ads appear beside posts promoting unsafe workouts.
>
> Name the two sides and the subsidized side. Find monthly profit before and after the brand leaves, assuming nothing else changes. What tension must the app manage?

> [!check]- Answer & Why  
> The sides are users and brands, and brands subsidize users.
>
> Before: $\$90{,}000 - \$70{,}000 = \$20{,}000$ profit.  
> After: $\$60{,}000 - \$70{,}000 = -\$10{,}000$, a loss.
>
> One brand supplies a third of revenue, so its complaint carries weight even though users pay nothing. The app must keep brands willing to pay without changing the service in ways that drive away too many users. Removing unsafe posts might serve both sides, but the facts given do not show how users would respond.

> [!question] 4. Spiral link: Who's Who in a Media Story  
> A TV station makes a news clip. You watch it in a free, ad-funded video app. Identify the outlet, platform, audience, and the app's funder. Then say who subsidizes whom in the app's market.

> [!check]- Answer & Why
>
> - **Outlet (maker):** the TV station.
> - **Platform (carrier):** the video app.
> - **Audience:** you and other viewers.
> - **App's funder:** advertisers.
>
> Advertisers subsidize viewers' use of the app. The station has its own sources of money, so analyze its market separately. The platform's paying customer is not necessarily the clip maker's paying customer.

---

### Retention Anchors

**Primitives**

- **Two-sided market:** one business, two distinct groups, with at least one drawn by the other's presence.
- **Attention as inventory:** gathered attention gives the business something to sell access to.
- **Subsidized side:** pays less than its cost to serve, while the other side covers the gap.

**Causal edges**

- Lower audience price → often more audience → more attention to sell.
- Less audience → less advertiser money → possibly weaker service → less audience.
- Too many ads → audience leaves → ad space loses value.

**Refuted misconception**

- "Free means no paying customer to satisfy." Someone funds the service, and in an ad-funded market advertisers can leave even when users stay.

**Carry this question:** *Who are the two sides, and who subsidizes whom?* If you find only one side, say so and name the funder.
