## Commoditize Your Complement: Why Give Android Away?

### Advance Organizer

In the last unit, IBM sold the PC, but Microsoft and Intel held the **control points** (the parts others could not easily do without or replace), so much of the profit went to them. An earlier unit showed why prices get pushed down: when rivals can copy an offer, competition eats the margin and customers get the gain.

This unit puts those two ideas together. A firm can **push down prices on purpose**, in the layer next to its own.

**The puzzle:** why would a company spend money building something and then charge nothing for it?

Three terms first:

- **Operating system:** the base software that makes a phone run.
- **Handset maker:** a company that builds and sells the phone itself.
- **Open source:** software whose code is published for others to use and change without a licence fee.

> [!question] Entry Prediction  
> Google bought Android in 2005 and later released its core code as open source. Before reading on, commit to two answers:
>
> 1. Who gains from a free phone operating system?
> 2. What happens to a typical handset maker's profit margin?

> [!check]- Answer & Why  
> Buyers gain through cheaper phones, and Google gains because more phones mean more people using services it earns from. Many handset makers get **squeezed**. Free software lowers their costs, but it also makes their phones more alike. If you predicted that makers win because they save money, keep that reasoning in mind. The worked example tests it.

---

### Intuition to Formalism

#### Start concrete: one wallet, two products

A player will pay at most $500 for a games console plus games.

| Console price | Most she has left for games |
| --- | --- |
| $300 | $200 |
| $200 | $300 |

She cares about the **total**. Money the console maker does not take is money a game seller might take. Cheaper consoles also bring in players who could not afford the total before.

A **complementor** is a firm whose product makes yours more valuable to customers. The console maker and the game studio are complementors. They both want many players, but each would like the *other* to be cheap.

#### Worked example: the free phone system

These numbers are **invented** to show the logic. They are not Google's accounts.

Search Co earns a contribution of $20 a year from each phone, through ads shown beside search results. To keep it simple, we look at one year and ignore phone makers' fixed costs.

**Step 1: Before.** Each maker writes its own software, so phones differ. A phone sells for $250 and costs $200 to make and equip. 100 million are sold.

**Step 2: The giveaway.** Search Co offers a free shared operating system. Maintaining it costs Search Co $0.2 billion a year.

**Step 3: Makers adopt it.** It saves each one $10 per phone. A maker that holds out may also offer fewer apps than its rivals, because app writers go where the users are.

**Step 4: Phones become alike.** Buyers can now swap one brand for another more easily. Rivalry pushes the price to $200, while cost falls only to $190.

**Step 5: More people buy.** At the lower price, sales rise to 150 million.

**Step 6: Add it up.**

|  | Before | After |
| --- | --- | --- |
| Margin per phone | $50 | $10 |
| Phones sold | 100m | 150m |
| Phone makers' contribution | $5.0bn | $1.5bn |
| Search Co, after upkeep cost | $2.0bn | $2.8bn |
| Total for these firms | $7.0bn | $4.3bn |
| Search Co's share of that total | 29% | 65% |

The total for firms **fell**, yet Search Co gained $0.8 billion. The 100 million people who would have bought anyway saved $5 billion ($50 each), and 50 million new people got phones. A firm using this move does not need the whole profit pool to grow. It needs **its own slice** to grow.

#### Faded example: your turn

> [!question] Free store software  
> PayCo earns $1 of contribution on each online order it processes. Shops need store software to take orders. VendorCo sells that software to 100,000 shops at $300 a year, and there are 10 million orders. Assume an extra shop costs VendorCo almost nothing to serve.
>
> PayCo releases free basic store software that costs it $3 million a year. Half the shops switch. VendorCo cuts its price to $200 to keep the rest. New small brands launch, and orders reach 16 million.
>
> 1. How much does PayCo's contribution change?
> 2. How much does VendorCo's change?
> 3. Are the shops clear winners?

> [!check]- Answer & Why
>
> 1. **PayCo:** before, $10m. After, $16m − $3m = $13m. It gains **$3m**.
> 2. **VendorCo:** before, 100,000 × $300 = $30m. After, 50,000 × $200 = $10m. It loses **$20m**.
> 3. **Not necessarily.** Shops save $20m in fees, but cheaper storefronts also lower the barrier to launch. More rival brands can push prices down or raise the cost of winning customers through ads.
>
> **Why it matters:** PayCo wiped out $20m of someone else's contribution to gain $3m. That can still be a good deal *for PayCo*.

#### The abstract rule

```mermaid
flowchart TD
    A[Your firm makes a neighboring layer free or cheap] --> B[Offers in that layer become easier to swap]
    B --> C[Rivalry cuts margins there]
    A --> D[Total price to the customer falls]
    C --> D
    D --> E[More customers buy the whole package]
    E --> F{Is your own layer hard to copy?}
    F -->|Yes| G[Your layer captures more profit]
    F -->|No| H[Rivals compete your gain away]
```

- A **complement strategy** is deliberately making a complement cheap, free, or plentiful so that you can capture more in your own layer.
- **Profit migration** is profit moving from one layer to another as their bargaining positions change.

The giveaway pays when:

$$
m \times \Delta Q + P > C
$$

Here $m$ is your contribution per extra unit, $\Delta Q$ is the number of extra units, $P$ is the profit you protect from being taken by someone else, and $C$ is the cost of the giveaway. Count each gain only once.

For Search Co, expansion alone is enough: $20 × 50m = $1.0bn, which exceeds the $0.2bn cost.

---

### First-Principles Mechanism & Misconceptions

#### Why it works

A customer needs several layers working together, and the firms in those layers split what the customer pays. A layer with many similar suppliers has little added value per supplier: if one vanishes, another fills in. A layer that stays hard to replace is in a stronger position to claim the money.

There is also a **defensive** motive. If another company controls the phone's software, it can decide which search engine is the **default** (the one used unless the owner changes it), or charge for that spot. Defaults are valuable: a US court found that Google paid $26.3 billion for them, across its partners, in 2021.

#### Free code is not the same as giving up control

Android's core code is open, but Google's popular apps, including the Play Store, are licensed separately, with conditions. The EU case centred on such conditions, including that makers wanting the Play Store preinstall Google Search and Chrome. The free layer spreads the system, and the licensed apps act as the control point.

That control can be challenged:

- On 2 July 2026, the EU's top court upheld a fine of €4.125bn over restrictions Google placed on device makers and mobile operators. [linklaters](https://www.linklaters.com/ar-ae/insights/blogs/linkingcompetition/2026/july/google-android-the-end-of-the-road)
- After settling with Epic Games, Google set out lower Play Store fees and more billing options, starting in the European Economic Area, the UK and the US by June 30, 2026. [helpnetsecurity](https://www.helpnetsecurity.com/2026/03/05/google-play-store-changes-android-app-distribution/)

#### Boundary conditions

The strategy can fail if:

1. Your own layer is easy to copy.
2. The neighboring layer cannot be made easy to swap, perhaps because a supplier has a strong brand or a cornered resource.
3. Partners refuse to adopt what you give away.
4. Demand barely rises and there is little profit to protect.
5. Courts, regulators, or rivals weaken your control point.

#### Misconception 1: "Giving it away means it earns nothing"

> [!question] Predict  
> A friend says, "Google charges no licence fee for Android's code, so Android makes it no money." What is missing?

> [!check]- Answer & Why  
> **Refute:** the earnings show up in another layer, such as search ads on Android phones and fees on Play Store sales.  
> **Repair:** do not ask only "What is this product's price?" Ask "What does it help the firm sell or protect?"

#### Misconception 2: "A partner is never a strategic threat"

> [!question] Predict  
> A handset maker says, "Google supplies our software free and brings us apps. It is our partner, so it cannot hurt us." Do you agree?

> [!check]- Answer & Why  
> **Refute:** Google can help the maker sell phones *and* weaken what makes that maker's phones different. The maker also comes to depend on terms Google sets.  
> **Repair:** complementors cooperate to enlarge sales and compete over the split. Ask, "Would my partner gain if my layer became cheap and interchangeable?"

---

### Contrasting Cases

#### Pair 1: Google and HTC

HTC built the first Android phone sold, in 2008. Its phone business later shrank badly, and in 2017 Google paid $1.1 billion to take on part of HTC's smartphone team. HTC's decline had several causes, including strong rivals, so free software is not the whole story.

The case still tests three tempting beliefs:

- **"Being first protects you."** HTC's head start did not turn into a lasting advantage.
- **"Making a good product well is a strategy."** Skill that rivals can match is operational effectiveness, not lasting strategic difference.
- **"Network effects protect everyone on the platform."** More Android users attract more apps, but rival Android phones can run those apps too. The effect does little to keep a buyer with HTC.

Samsung shows the limit: an Android maker with large scale, a known brand, and its own key components could still earn well. The squeeze hits the most interchangeable firms hardest.

#### Pair 2: IBM and Sun

Around 2001, IBM committed about $1 billion to **Linux**, a free operating system. A cheaper software layer could support sales of IBM's hardware and services.

Sun Microsystems relied heavily on selling servers (computers that serve other computers) tied to its own system. Linux on cheaper machines gave customers a substitute. Sun weakened and was bought by Oracle in 2010. The dot-com bust also hurt it.

#### Side by side, with a small-brand case and a non-example

| Case | What got cheap | Who stood to gain | Who was exposed |
| --- | --- | --- | --- |
| Android | Phone operating system | Google, buyers | Look-alike handset makers |
| Linux | Server operating system | IBM, buyers | Sun |
| Free ad-design tools from ad sellers such as Meta or Google [Inference] | Making ads | Ad sellers | Basic ad-production services, brands whose only edge was making ads |
| **Non-example:** a streaming app's free first month | Its *own* product, briefly | Trial users | No complement layer is being commoditized |

For small online brands, a tool that every rival receives can raise everyone's skill without giving any one brand an advantage.

---

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why making a complement cheap can raise your profit.

> [!check]- Answer & Why  
> It lowers the total price of using both products, so more customers may buy. It can also make suppliers in the other layer easier to replace, weakening their claim on the money. You benefit only if your own layer stays hard to copy and the gain or protection exceeds the cost.

> [!question] 2. Discrimination  
> Which is the clearest complement strategy?  
> A. A console maker gives studios free game-building tools.  
> B. A console maker cuts its console price for the holidays.  
> C. A studio releases a free demo of its own game.

> [!check]- Answer & Why  
> **A.** Cheaper tools help make games more plentiful, which makes the console more useful. B is a discount on the firm's own product. C is a sample of the firm's own product.

> [!question] 3. Novel transfer  
> ChargeCo holds the only city permits for motorbike battery-swap stations and earns $60 a year per bike. It publishes a free bike design that any factory can build, at a cost to itself of $1 million a year. The design adds 40,000 bikes on the road. MotorMaker, which sells its own bikes at a healthy margin, calls ChargeCo its best partner.
>
> Who gains, who is exposed, and what could break the model?

> [!check]- Answer & Why  
> **ChargeCo gains** 40,000 × $60 = $2.4m, or **$1.4m** after the design cost. Riders may get cheaper bikes. **MotorMaker is exposed** because other factories can now offer similar ones.
>
> The permits are the control point. The model could break if the city licenses more operators, home charging becomes a good substitute, or bike makers successfully move riders to a rival battery design. The last is hard: makers need stations, and riders need bikes, which is a cold-start problem.

> [!question] 4. Spiral link  
> How is Android's case like the IBM PC story, and how is it different? Where does part of the lost margin go?

> [!check]- Answer & Why  
> **Alike:** device makers became easier to swap, while firms holding a control point gained bargaining power. **Different:** IBM did not set out to hand the profit to Microsoft and Intel, whereas the Android move cheapens the neighboring layer deliberately. Part of the lost margin passes through to buyers as lower prices, and part of the added sales benefits the protected layer.

---

### Retention Anchors

**Primitives**

- **Complementor:** a firm whose product makes yours more valuable.
- **Complement strategy:** deliberately cheapening the neighboring layer.
- **Profit migration:** profit moving between layers as bargaining positions change.

**Causal edges**

- Cheaper complement → cheaper total package → more demand.
- Easier-to-swap suppliers → less added value per supplier → thinner margins.
- More demand + a hard-to-copy layer → more profit captured there.
- A weakened control point → the advantage can erode.

**Refuted beliefs**

- Free does not mean unprofitable.
- A partner can also be a threat.
- Going first, operating well, or joining a large network does not by itself give a firm a moat.

Sources:

- [Linklaters: Google Android, the ECJ judgment](https://www.linklaters.com/ar-ae/insights/blogs/linkingcompetition/2026/july/google-android-the-end-of-the-road)
- [Help Net Security: Play Store changes after the Epic settlement](https://www.helpnetsecurity.com/2026/03/05/google-play-store-changes-android-app-distribution/)
