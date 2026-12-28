## Owning the Customer: Aggregators and Their Suppliers

### Advance Organizer

In the last unit you studied **gatekeepers**: firms that control the path to customers and charge for passage. This unit looks at a gatekeeper that gets its power by becoming the place where customers start. The problem to solve is this: **when hotels, studios or publishers deal with such a firm, who gets squeezed, and what can win value back?**

You will build on three earlier ideas:

- **Tollgates (ch07.it03):** app stores, retail shelves and paid search can charge sellers because sellers need their customers.
- **Shapes of network value (ch06.it02):** a cross-side network effect means more users on one side make the service more valuable to the other side.
- **Music streaming (ch02.it05):** how much each player keeps depends on who the others cannot do without.

Four plain terms come first:

- An **intermediary** sits between the maker and the customer.
- A **supplier** here is whoever makes the thing being offered: a hotel, a studio, a publisher.
- A **commission** is the cut the intermediary takes from each sale.
- **Referral traffic** means visitors that another website or app sends to you.

---

> [!question] Entry Prediction  
> A hotel owns the building, the beds and the staff. A booking website owns none of them, but 80% of the hotel's guests arrive through it. The site raises its commission from 18% to 22%. What will the hotel most likely do?
>
> (a) Leave the site, because the hotel is what guests actually want.  
> (b) Stay and absorb the cost.  
> (c) Negotiate the rate back down, because the site needs hotels.
>
> Commit to one answer and one reason.

> [!check]- Answer & Why  
> **(b), if the hotel is one of many similar hotels.** The site does need hotels, but it does not need *this* hotel. The worked example below shows how lopsided that is. Answer (a) would become realistic if guests searched for this hotel by name and booked it wherever it was.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two hotels, one website

The numbers below are invented to keep the arithmetic clean. Both hotels sell 1,000 room nights a month at $100. Each night has a $30 variable cost, and each hotel has $45,000 of monthly fixed cost.

- **Harbor Inn** is independent. The booking site brings 80% of its nights. A direct booking costs it $3 to handle.
- **Chain Inn** belongs to a large chain. The site brings only 30%. A direct booking costs $9, because the hotel pays for member rewards and chain marketing.

**Step 1: find the starting profit.** Subtract every cost from the $100,000 of revenue.

| Monthly | Harbor Inn | Chain Inn |
| --- | --- | --- |
| Revenue | $100,000 | $100,000 |
| Variable cost | $30,000 | $30,000 |
| Site commission at 18% | $14,400 | $5,400 |
| Direct booking cost | $600 | $6,300 |
| Fixed cost | $45,000 | $45,000 |
| **Profit** | **$10,000** | **$13,300** |

Direct demand is **not free**. Chain Inn spends more on its direct bookings than on the site's commission. It still comes out ahead.

**Step 2: raise the commission to 22%.** The extra 4 points apply only to nights the site brings.

- Harbor Inn pays $800 \times 100 \times 0.04 = \$3{,}200$ more. Profit falls to $6,800, a **32% drop**.
- Chain Inn pays $300 \times 100 \times 0.04 = \$1{,}200$ more. Profit falls to $12,100, about a **9% drop**.

**Step 3: ask why Harbor Inn does not leave.** Suppose that after leaving, it wins back only a quarter of the site's 800 nights. It now sells 400 nights, each contributing $100 - 30 - 3 = \$67$.

$$
400 \times 67 - 45{,}000 = -\$18{,}200
$$

Staying at 22% earns $6,800. Leaving loses $18,200.

**Step 4: ask what the site loses if Harbor Inn leaves.** Suppose it moves 95% of those guests to other hotels. It loses 5% of the $14,400 it was collecting, which is **$720**.

Measured from the starting point, the split costs the hotel $28,200 a month and the site $720. **The side that loses far less by walking away sets the terms.**

#### Representational: the loop behind the squeeze

```mermaid
flowchart TD
    A["Travelers start their search at the site"] --> B["Hotels list to reach those travelers"]
    B --> C["Site offers more choice"]
    C --> A
    B --> D["Each hotel is one option among many"]
    D --> E["One hotel leaving barely hurts the site"]
    E --> F["Site can take a bigger share"]
    G["Hotel builds its own direct demand"] -->|"reduces dependence"| F
```

The top three boxes are a **cross-side network effect**: travelers attract hotels, and hotels attract travelers. The lower boxes show what that loop does to any single hotel.

#### Abstract: three concepts and one rule

**1. Ownership of demand.** A firm owns demand when customers come to it first and would keep coming if any one supplier disappeared. Test it by removing each side in turn. If Harbor Inn vanishes, do guests stay with the site? If the site vanishes, can guests still find Harbor Inn?

**2. Aggregator.** An intermediary that owns demand and gathers many suppliers behind one front door. It is usually digital, so serving one more customer or listing one more supplier costs very little. The analyst Ben Thompson popularized this idea as "Aggregation Theory."

**3. Supplier counter-integration.** A supplier takes over part of the intermediary's job so that customers come to it directly. Examples include its own app, loyalty program, subscription or streaming service.

The rule:

> **A supplier is squeezed when the intermediary owns demand AND the supplier is easy to replace.** Both conditions matter.

|  | Supplier is easy to replace | Supplier is hard to replace |
| --- | --- | --- |
| **Intermediary owns demand** | **Squeeze** (Harbor Inn) | **Tug-of-war** (major music labels and streaming services) |
| **Intermediary does not own demand** | Intermediary is one channel among several | **Supplier keeps the upper hand** |

---

### First-Principles Mechanism & Misconceptions

#### Why the value moves

Recall **added value**: what disappears from the total if one player leaves. It puts a ceiling on what that player can capture.

- One hotel among hundreds adds little, because guests simply book another. Its ceiling is low.
- The site adds a lot *to that hotel*, because it supplies guests the hotel cannot easily reach.
- Each hotel decides alone. Even if all hotels together are essential, each one separately is not.

An aggregator can use this position in three ways you already know. It can raise commission. It can run an **auction for customer access**, where suppliers bid for higher placement. It can offer a **private label**, meaning its own supply, as Netflix does with its original shows.

#### When the squeeze weakens

- **Suppliers are few or must-have.** Removing one would send customers elsewhere.
- **Customers know the supplier by name** and buy often enough to form a direct habit.
- **Disintermediation is easy.** After the first match, buyer and seller deal directly.
- **Customers or suppliers multi-home.** They use several front doors, so no single one is essential.
- **Rules limit the gatekeeper.** In the European Economic Area, Booking.com has had to comply since November 2024 with a law that lets hotels offer different prices and conditions on other channels, including their own websites. [adstars](https://www.adstars.agency/insights/booking-com-dma-price-parity-direct-booking-hotels)

That last lever allows a cheaper direct price. It does not by itself make travelers start their search at the hotel.

#### Misconception: "Whoever makes the product controls the value"

> [!question] Predict  
> A small newsroom writes every article it publishes. A search engine writes none of them but sends most of the readers. Who controls the money?

> [!check]- Answer & Why  
> **Mostly the search engine.** Making the content creates value. Controlling the reader's starting point decides where much of that value goes.

**Refute.** Chartbeat, a web traffic measurement firm, reports that Google Search referrals to publishers in its network fell 40.2% from July 2025 to July 2026. Chartbeat's data covers its own network, and the decline is widely linked to AI summaries that answer questions on the results page. How much of the fall those summaries caused is less certain. Either way, publishers still wrote the articles, and the firm holding the front door could change how many readers came through. [markgrid](https://markgrid.ai/resources/google-ai-search-publisher-traffic-drop-40-percent)

**Repair.** Ask two questions instead of "who makes it?"

1. Where does the customer start?
2. Who can be swapped out without the customer caring?

#### Three related traps

- **"Run it better and you will be fine."** Harbor Inn could clean rooms faster and cut costs. That is **operational effectiveness**. Rival hotels can imitate it, and the site can still raise its cut.
- **"Get there first."** Being the first hotel listed, or the first publisher to master search rankings, helps for a while. The head start lasts only if it turns into something such as a direct habit or a switching cost.
- **"A network effect makes the aggregator untouchable."** If hotels and travelers both multi-home, a rival site can reach the same two groups. Run your network defensibility scorecard rather than assuming.

#### Winning value back

| Counter-integration move | It works when | It fails when |
| --- | --- | --- |
| Own website or app | Customers already seek you by name | You must buy every visit with ads |
| Loyalty program | Customers buy repeatedly | Purchases are rare or one-off |
| Subscription | Your offer is distinct and used often | A free substitute is good enough |
| Shared front door with other suppliers | Together you cover what customers want | Members quarrel or too few join |

A shared front door must also stay within competition law, which forbids rivals from fixing prices together.

For a single sale that would happen either way, let $p$ be the price, $c$ the commission rate and $d$ the cost of getting that sale directly. Going direct pays only if:

$$
d < c \times p
$$

At $100 and 18\%, a direct booking must cost less than $18. If ads cost $25 per direct booking, "cutting out the middleman" loses money on that sale. It might still pay if the guest returns often without more ads, which is a customer lifetime value question.

#### Faded example: two recipe publishers

These numbers are also invented. Each publisher gets 2,000,000 visits a month, earns $0.02 per visit from ads and has $30,000 of fixed cost. So each starts with $40,000 of revenue and $10,000 of profit.

- **SearchBites** gets 90% of visits from search.
- **HomeTable** gets 40% from search. The rest come directly.

Search visits now fall by 40%.

**Worked for you, SearchBites:** search visits drop from 1,800,000 to 1,080,000. Adding 200,000 direct visits gives 1,280,000. Revenue is $25,600, so it now **loses $4,400**.

> [!question] Your step  
> Find HomeTable's new profit. Then explain whether its direct audience made it safe.

> [!check]- Answer & Why  
> Search visits drop from 800,000 to 480,000. Adding 1,200,000 direct visits gives 1,680,000. Revenue is $33,600 and profit is **$3,600**.
>
> It survived but was **not safe**: profit fell 64%. Owning more of your demand reduces the damage in proportion to how much you no longer rent. It does not make the rented part safe.

---

### Contrasting Cases

#### Case pair 1: hotels

Marriott, a large chain, reported about 309 million loyalty members at the end of September 2026. In 2025, members booked 68% of its room nights worldwide. Read that carefully: a member who books through Expedia still counts, so it is not the share booked directly. [NEWS Marriott International Reports Third Quarter 2026 Results • +2](https://fortune.com/company-assets/729/quartr/earnings-release-8-k-636f0205494f550dc37fc7cb29051711-2026-11-02-12-01-08.pdf)

An independent hotel has no program spanning thousands of properties. A European hotel trade body, HOTREC, reported in 2026 that the share of overnight stays booked through online intermediaries rose from 22.2% in 2013 to 32.3% in 2025, with Booking Holdings handling 68.8% of online travel agency bookings. That is one very large intermediary facing many separate hotels. [keybid](https://keybid.eu/blog/insights/dependenta-ota-digital-markets-act-rezervari-directe)

#### Case pair 2: publishers

The New York Times sells subscriptions directly to readers. In the third quarter of 2026 it added about 420,000 net digital-only subscribers, reaching 13.76 million subscribers in total. [sec](https://www.sec.gov/Archives/edgar/data/0000071691/000007169126000039/pressrelease9302026.htm)

Smaller publishers that depend on search look very different. Chartbeat data showed small publishers losing about 60% of search referrals over two years, against 22% for large ones. These are traffic figures, not profit figures. The contrast still fits the model: a reader who types your name is harder to take away than one who typed a question. [for.you.com](https://for.you.com/posts/google-ai-overviews-cut-publisher-search-traffic-40-in-a-20ce4622)

#### Case pair 3: film studios

Two large studios made different choices.

- **Disney counter-integrated.** It launched Disney+ in 2019. It had franchises that families sought by name, yet its streaming business still lost billions of dollars before turning a profit in 2024.
- **Sony largely stayed a supplier for general film streaming.** In January 2026 it agreed a deal that gives Netflix the first streaming window for Sony's films worldwide after cinema and home release, phased in over time. The deal was reported at more than $7 billion. [dailyovation](https://dailyovation.com/2026/10/01/ravi-ahuja-sony-pictures-strategy-financial-times/)[Deadline](https://deadline.com/2026/01/netflix-sony-pictures-deal-pay-1-1236684173/)

Neither choice is automatically right. Disney paid heavily to own demand. Sony gets paid without building a global general service, but depends on buyers continuing to want its films. Its leverage is strongest while several services would bid for them.

#### Case 4: a brand that pushed too far

Nike stopped selling directly to Amazon in 2019 and pushed customers toward its own stores and apps. In 2025 it announced a return. A famous brand can own a lot of demand and still lose sales by being absent where many shoppers start.

#### Non-example: busy but not an aggregator

A software firm runs the "Reserve" button on thousands of hotels' own websites. It handles huge numbers of bookings and serves many suppliers. But guests came for the hotel and may never notice the software. **High volume is not ownership of demand.** The firm may still earn money through switching costs, which is a different source of power.

| Case | Who owns demand? | Supplier replaceable? | Forecast |
| --- | --- | --- | --- |
| Independent hotel and booking site | Site | Yes | Squeeze |
| Large chain and booking site | Shared | Less so | Milder squeeze |
| Search-dependent publisher | Search engine | Usually | Severe exposure |
| Subscription publisher | Largely the publisher | Less so | Better protected |
| Booking software behind a hotel site | Hotel | Not the key issue | Not aggregation |

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Hotels as a group are essential to a booking site. Why can a single hotel still be squeezed?

> [!check]- Answer & Why  
> Each hotel bargains alone, and its own added value is tiny because the site can send guests elsewhere. The hotel loses much more from leaving than the site does. Saying only "the site is big" is incomplete: the supplier must also be replaceable.

> [!question] 2. Discrimination  
> Which firm is best placed to squeeze its suppliers?  
> (a) A card processor handling 40% of restaurant payments.  
> (b) A delivery app where diners open the app and then choose among 300 similar restaurants.  
> (c) A music service with millions of listeners that depends on three large labels.

> [!check]- Answer & Why  
> **(b).** The app owns the starting point and restaurants are replaceable. In (a), diners did not choose a restaurant because of the processor, so it does not own demand, although it may have other power. In (c), the service owns demand but cannot do without its concentrated suppliers, which makes it a tug-of-war.

> [!question] 3. Novel transfer  
> A pitch reads: "TutorLink matches parents with math tutors. We take 20% of every weekly lesson. Once we own the parents, tutors will have no choice." Judge the claim and name a move that could break the model.

> [!check]- Answer & Why  
> **The claim is weak for repeat lessons.** TutorLink may own demand for the first match. After a few weeks, though, the parent knows and trusts a particular tutor, who is no longer easy to replace. Both can deal directly and save the 20%. That is disintermediation.
>
> A tutor could offer a lower direct rate after the trial period, if the contract and local law allow it. TutorLink would need ongoing reasons to stay, such as scheduling, payment protection or replacement tutors, or a fee concentrated on the first match. A strong answer separates **first-time demand** from **repeat demand**.

> [!question] 4. Spiral link: streaming and network value  
> A booking site and a music streaming service both have large audiences and many items on offer. Why is it misleading to predict the same squeeze from audience size alone? What would weaken either firm's network effect?

> [!check]- Answer & Why  
> Audience size describes only one side. You also need supplier concentration and added value. A large catalogue can contain millions of songs while the rights sit with a few labels, so the number of items overstates how replaceable suppliers are.
>
> The network effect weakens when users or suppliers multi-home, when extra supply stops adding much (saturation) or when the two sides can connect without the intermediary.

---

### Retention Anchors

**Primitives**

- **Ownership of demand:** where customers start, and whether they stay if one supplier disappears.
- **Aggregator:** owns demand and gathers many suppliers at low extra cost.
- **Supplier counter-integration:** the supplier builds its own path to the customer.

**Causal edges**

- Customers start at one place → suppliers must list there.
- Many replaceable suppliers → each one has little added value.
- Lopsided cost of walking away → the stronger side takes a larger share.
- Direct habit or must-have supply → less dependence.
- Direct channel cost above commission saved → counter-integration can destroy profit.

**Refuted**

- "The maker controls the value." Control depends on demand and replaceability.
- "Better operations will protect us." They do not remove dependence.
- "Being first is enough." A head start must become something durable.
- "Network effects guarantee defense." Multi-homing and direct connection can weaken them.

**Next:** you will use these tools to redraw who earns the profit after an industry shakeup.
