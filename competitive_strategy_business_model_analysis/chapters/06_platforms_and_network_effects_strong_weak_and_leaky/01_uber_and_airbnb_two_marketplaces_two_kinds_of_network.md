## Uber and Airbnb: Two Marketplaces, Two Kinds of Network

### Advance Organizer

You have tested moats built from cost, scale and switching costs. This chapter takes on the claim heard in many startup pitches: *"We have network effects, so nobody can catch us."*

Uber and Airbnb both connect strangers through an app, yet a challenger faces a very different job against each. By the end, you should be able to predict **how many separate battles a challenger must win, and how big the smallest one is**.

Three ideas you will reuse:

- **Benefit-and-barrier test:** a moat needs a benefit (customers will pay more, or your costs are lower) *and* a barrier that stops rivals getting the same benefit.
- **Business model:** ask who pays whom, and whether a firm resells goods or connects other people.
- **Walmart and Kmart:** Walmart's edge came from dense stores in a region, not from sheer size.

> [!question] Entry Prediction  
> Two challengers have the same budget. **A** launches a ride app in one city against Uber. **B** launches a home-rental site with homes in one city against Airbnb.
>
> Which will find it easier to become useful to its first customers? Write down your choice and one reason.

> [!check]- Answer & Why  
> **A, usually.** A's riders and drivers are both in the same city, so it can recruit them together. B can sign up hosts in one city, but the guests live all over the world, and each may visit that city rarely. B must reach people in many places to fill homes in one.
>
> The company's *total* size is not the point. What matters is **where the users who need each other are**.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete

You live in Boston and open a ride app. A new driver signs up in Chicago. Your wait time does not change. A new driver signs up two streets away, and your ride may arrive sooner.

Now you plan a holiday in Lisbon. A new host lists a flat there. Your choices improve, even though you live far away. That host also gains when travelers in Boston, Tokyo or Berlin join.

Two terms describe what you just saw:

- A **platform** is a business that lets distinct groups find and deal with each other, such as riders and drivers, or guests and hosts. Walmart mainly buys goods and resells them. Uber and Airbnb mainly arrange deals between other people.
- A **network effect** exists when a service becomes more valuable to a user *because relevant other users join it*. It raises willingness to pay through the people you can reach.

#### Step 2: A picture

On the ride-hailing map, each city is close to its own island, where nearby drivers are what count. On the home-rental map, routes run between cities.

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![Two maps of the same cities. In the ride-hailing map each city is an isolated island and a challenger has entered just one. In the home-rental map travel routes link travelers in each city to homes in many other cities.](Attachments/ch06_it01_v1.jpg)
*Left: many mostly separate networks. Right: one widely connected network.*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

The island picture is a simplification. A frequent flyer does value finding the same ride app after landing, so the islands have a few bridges.

| Question | Ride-hailing | Home rental |
| --- | --- | --- |
| Who makes it better for you? | Drivers near you | Homes where you are going |
| Where can those people be? | Mostly your city | Often far from where you live |
| Network type | **Local** | **Global** |

#### Step 3: The rule

- A **local network** is one where users mainly benefit from other users nearby. It behaves like many small networks.
- A **global network** is one where valuable connections regularly cross cities and countries. It behaves more like one large network.

To classify a business:

1. Pick one typical user.
2. Ask whose joining makes the service better for *that person*.
3. Ask whether those people stay inside one place or are spread across places.
4. Find the smallest group a challenger could serve well on its own. That is its **smallest battle**.

The money needed for that first battle can be roughly sketched as:

$$
E = n \times u \times c
$$

Here $E$ is the entry outlay, $n$ is the number of places that must be covered *at once*, $u$ is the users to recruit in each place, and $c$ is the customer acquisition cost per recruited user.

---

### Worked Example: Same Total, Different First Bite

*All numbers here are invented.* A market spans 20 cities. In each, a challenger needs 500 suppliers (drivers or hosts), and recruiting each costs $400. To keep it simple, we count supplier recruiting only.

| Step | Calculation or judgment | Why this step |
| --- | --- | --- |
| 1. Cost to cover one city | $500 \times 400 = \$200{,}000$ | This is the building block for both cases. |
| 2. Local case | $n = 1$, so $E = \$200{,}000$ | Riders in that city do not need drivers elsewhere. |
| 3. Global case | Assume travelers ignore a new site unless it covers all 20 cities, so $n = 20$ and $E = \$4{,}000{,}000$ | Users' trips cross cities, so thin coverage leaves the site of little use. |
| 4. Compare | The global first bite is **20 times** larger | All 20 local cities also total $4 million, but they can be taken one at a time. |
| 5. Judge the incumbent | The local leader is exposed city by city | Its drivers in 19 other cities do little to shorten waits in the city under attack. |

**The trap:** "20 battles" sounds safer for the incumbent than "one battle." It often is not. A challenger can choose one small battle, win it, and decide later about the rest.

> [!question] Faded Example  
> A market spans 8 regions. A new marketplace needs 150 suppliers per region at $120 each, so one region costs $18,000.
>
> Business X is in-home dog walking. Business Y rents holiday cabins to guests who travel among all 8 regions, and assume they will only use a site that covers all 8.
>
> For each: (1) whose joining helps a typical user, (2) what is $n$, (3) what is $E$, and (4) which leader faces the cheaper attack?

> [!check]- Answer & Why  
> **Dog walking:** owners benefit from walkers near their home. It is local, $n = 1$, and $E = \$18{,}000$.
>
> **Cabins:** guests benefit from cabins in regions they travel to. Connections cross regions, $n = 8$ under the stated assumption, and $E = 8 \times 18{,}000 = \$144{,}000$.
>
> The dog-walking leader faces the cheaper first attack. The cabin answer depends on the coverage assumption. If many guests only take weekend drives within one region, that region could be attacked alone.

---

### First-Principles Mechanism & Misconceptions

#### Why geography changes the barrier

A network effect supplies the **benefit**. The **barrier** is the difficulty of gathering enough *relevant* users to offer a similar benefit. So the barrier depends on the group a user actually draws value from, not on the headline user count.

```mermaid
flowchart TD
    A["Whose joining helps this user?"] --> B{"Are they mostly in one place?"}
    B -->|"Yes: local"| C["Many small networks"]
    C --> D["Challenger can enter one place"]
    D --> E["Price pressure, place by place"]
    B -->|"No: global"| F["One widely linked network"]
    F --> G["Challenger needs broad coverage"]
    G --> H["Larger outlay before it is useful"]
```

#### Misconception 1: "Network effects are automatically defensible"

> [!question] Predict  
> Uber has a real network effect in Boston: more nearby drivers mean shorter waits. Does that alone stop a much smaller company from entering Boston?

> [!check]- Answer & Why  
> **No.** The smaller company only has to build a network in Boston, and trying a second app costs a rider little.

**Refute.** Researchers describe Uber's network as local clusters with some links between them, since riders mostly care about drivers in their own city. They note that Fasten entered Boston in 2015 on a far smaller budget, and Juno and Via competed with Uber and Lyft in New York. Being established first did not keep challengers out. [dash.harvard.edu](https://dash.harvard.edu/server/api/core/bitstreams/9f99d54b-6dc0-40e3-8327-7721eaeb8cfb/content)

Entering is not the same as surviving. Juno later shut down. A local network lowers the cost of *attempting* an attack; it does not guarantee the attacker wins.

**Repair.** A network effect is a possible benefit. Test the barrier separately, one network at a time. Good day-to-day running, such as a smoother app, is not that barrier if rivals can copy it.

#### What the profit figures can and cannot show

| 2025, full year | Uber | Airbnb |
| --- | --- | --- |
| Revenue | $52.0 billion | $12.2 billion |
| Operating profit | $5.6 billion | $2.5 billion |
| Operating profit margin | about 10.7% | about 20.8% |

*Operating profit* is profit from running the business, before items such as interest and taxes. Sources: Uber's 2025 results release and a summary of Airbnb's 2025 annual report. Margins are calculated from those figures. [barchart](https://www.barchart.com/story/news/16272/uber-announces-results-for-fourth-quarter-and-full-year-2025)[tradingview](https://www.tradingview.com/news/tradingview:c03a1a2a8e50a:0-airbnb-inc-sec-10-k-report/)

The gap **fits** the idea that Airbnb's network is harder to attack, but it **does not prove it**. Uber also runs delivery and freight businesses, the two firms record revenue differently, and one year cannot show durability. Note too that Uber earns billions: **local does not mean "no moat."**

#### Misconception 2: "Every new user anywhere helps everyone"

> [!question] Predict  
> Airbnb has a global network. A new host lists a flat in Lisbon. Does this help a traveler who will only ever visit Osaka?

> [!check]- Answer & Why  
> **Not through better choice.** The flat is useless for an Osaka trip.
>
> **Refute:** even in a global network, value travels only along connections people use.  
> **Repair:** "Global" means those connections often cross places. It does not mean every user matters to every other user.

#### Boundary conditions

- **Local and global are ends of a range.** Airport riders link ride-hailing cities a little. Weekend guests can make parts of home rental fairly regional.
- **A local network can still be well protected** if something else blocks entry, such as high fixed costs per city, a regulatory barrier or real switching costs.
- **A global network can still be attacked** where a group of users is mostly self-contained.

---

### Contrasting Cases

| Case | What another user does for you | Network shape | What a challenger faces |
| --- | --- | --- | --- |
| **Uber** | Nearby drivers can shorten your wait | Mostly local | Can attack city by city |
| **Airbnb** | Distant hosts add choices for your trips | Largely global | Needs wider reach |
| **Homejoy** (home cleaning, shut in 2015) | Nearby cleaners add choices | Local | A network effect did not ensure survival |
| **Walmart** (non-example) | Nearby shoppers help support dense, low-cost operations | Not a network effect in this sense | Must overcome a local cost advantage |
| **Casper** (non-example) | Another mattress buyer does not improve your mattress | No meaningful network effect | Selling online is a channel, not a network |

**Airbnb against Homejoy:** both connected households with strangers, but Homejoy's useful connections stayed within a city. Its troubles also included keeping customers and a legal fight over how workers were classified, so network shape is only part of that story.

**Walmart against Uber:** both show why local concentration matters. Walmart's density mainly lowers **cost per unit**. Uber's nearby drivers directly raise the **value of the service** to a rider.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can a local network be easier to attack, even though beating its leader everywhere takes many separate fights?

> [!check]- Answer & Why  
> The challenger does not have to fight everywhere at once. Users in one city draw value mainly from that city, so it can gather a useful network there with a limited outlay. The leader's users elsewhere add little protection.

> [!question] 2. Discrimination  
> Classify each as a local network, a global network, or no network effect:  
> (a) an app matching drivers with privately owned parking spaces;  
> (b) a marketplace where game makers anywhere buy custom music from composers anywhere;  
> (c) a meal-kit company with millions of subscribers that cooks and ships its own products.

> [!check]- Answer & Why  
> **(a) Local.** A space is useful only near where you want to park.  
> **(b) Global.** The work can be delivered across any distance, so distant composers add relevant choice. Language or taste could still split it into smaller groups.  
> **(c) No network effect on these facts.** More subscribers may lower costs through scale, but another subscriber does not directly make your meal more valuable.

> [!question] 3. Novel transfer  
> A pitch says: "Our plumber marketplace has 400,000 users in 60 cities. Our network effects make us unbeatable." Homeowners hire only local plumbers. A rival needs 300 plumbers in the largest city, at $250 each to recruit. Judge the claim. What evidence could change your judgment?

> [!check]- Answer & Why  
> **"Unbeatable" is not supported.** The network is local. The rival's main battle is one city, and supplier recruiting costs about $300 \times 250 = \$75{,}000$. The 400,000 total overstates the protection in that city.
>
> This sum is not the full cost of entry: homeowners must be acquired too. Your judgment could strengthen if the leader showed high switching costs, a legal limit on rivals, or an entry outlay far above what local profits could repay. Retention evidence would help show whether users actually stay.

> [!question] 4. Spiral link  
> Your Walmart and Kmart lesson was that total size can mislead. How does that lesson carry over to network effects, and where does the comparison stop?

> [!check]- Answer & Why  
> **Carries over:** measure strength in the market where the advantage operates. National store counts or worldwide user totals can hide a weak local position.
>
> **Stops:** Walmart's density is mainly a cost advantage. A network effect is a value advantage that comes from other users joining. A firm could have one, both or neither, so test each separately.

---

### Retention Anchors

**Primitives**

- **Platform:** lets distinct groups find and deal with each other.
- **Network effect:** relevant other users make the service more valuable to you.
- **Local or global network:** whether useful connections mostly stay in one place or regularly cross places.

**Causal edges**

- Users need others nearby → many small networks → a challenger can enter one at a time.
- Users connect across places → broader coverage is needed → the first battle is usually larger.
- Network effect → possible benefit. Whether it is a moat still depends on the barrier.

**Refuted misconceptions**

- ~~Network effects are automatically defensible.~~ Test how costly the smallest useful network is to rebuild.
- ~~Every new user anywhere helps everyone.~~ Only relevant connections add value.
- ~~More total users means more protection in every market.~~ Count the users who matter to the customer being fought over.

**One question to carry:** *Who does this user need, and where are those people?*
