## Head-On Attacks: Teams and Slack, Stories and Snapchat, Amazon and Diapers.com

### Advance Organizer

You have learned how moats are built. This chapter asks how they break. A **head-on attack** is a rival going after the same customers for the same job. This unit covers three kinds:

| New term | Plain meaning |
| --- | --- |
| **Bundling** | Selling your product together with others for one price, so the buyer pays nothing visibly extra for it |
| **Copying backed by distribution** | Cloning a rival's offer and placing it in front of a large audience you already reach |
| **Price-war attack** | Cutting prices, often to a loss, to drain a rival or force it to sell |

Three ideas you will reuse:

- **Switching cost:** the money, time, or lost history a customer pays to leave.
- **Leaky network:** users run two rival apps side by side (*multi-homing*), so the network holds them loosely.
- **Tollgate:** whoever controls the route to the customer can charge for it or favour itself.

The next unit covers attacks that arrive from the side instead.

> [!question] Entry Prediction  
> Three companies each face a giant. Which is most likely to stay independent, and which least?
>
> - **A:** A paid work-chat app that users love. The giant adds its own chat app to office software that companies already pay for.
> - **B:** A photo-messaging app where friends talk daily. The giant copies its best feature into an app with about twice as many daily users.
> - **C:** An online diaper shop praised for fast delivery. The giant sells diapers below the shop's prices, at a loss.
>
> Write down your ranking and one reason before going on.

> [!check]- Answer & Why  
> **B (Snapchat) stayed independent. A (Slack) was sold to a larger company. C (Diapers.com) was bought by its attacker and later shut down.**
>
> Product quality does not sort these three, since all of them were liked. What sorts them better is what a customer had to give up to accept the giant's offer. Snapchat users would have had to move their friends. A diaper buyer had to give up almost nothing.

### Intuition to Formalism

#### Case pair 1: bundles

**Capped: Slack.** Slack opened to the public in 2014 and became the best-known work-chat app. In 2017 Microsoft launched Teams, included at no extra charge in many Office 365 business plans. Slack reported over 12 million daily users in late 2019. Teams reported 145 million by April 2021. The two counts may not be measured the same way, but the gap is large. Slack kept growing, then was sold to Salesforce for about $27.7 billion in a deal announced in late 2020.

Slack also complained to European competition regulators. In 2025 they accepted commitments from Microsoft, including letting customers worldwide choose suites with or without Teams from November 2025. Microsoft paid no fine. [skip to main content +2](https://www.rte.ie/news/business/2025/0912/1533101-microsoft-teams-antitrust-case)

**Held up: Spotify.** Apple put Apple Music on its own phones and later sold it inside a multi-service package. Spotify remained the largest paid music service. Listeners had saved playlists and habits there, it worked across many brands of device, and it had a free tier. Its profits were nonetheless thin or negative for years, so "held up" does not mean "untouched". [Inference]

#### Case pair 2: clones

**Slowed: Snapchat.** Snapchat introduced Stories, posts that vanish after a day. Instagram copied the format in August 2016. Snapchat's daily users went:

| 2016 quarter | Daily users | Growth on previous quarter |
| --- | --- | --- |
| Q1 | 122 million | 14% |
| Q2 | 143 million | 17% |
| Q3 (clone launches) | 153 million | 7% |
| Q4 | 158 million | 3% |

By April 2017, Instagram Stories alone had 200 million daily users, more than all of Snapchat. The clone was not the only cause: Snapchat's own software bugs added to the slowdown. [geekblog](https://geekblog.net/tech-news/when-did-instagram-introduce-stories/)[stratrix](https://www.stratrix.com/cannibalization-choice/how-instagram-stories-copied-and-crushed)

Snapchat did not die. It reported 495 million daily users in the third quarter of 2026, with $56.5 million of net profit on $1.72 billion of revenue, a margin of about 3%. Keeping users and earning well are separate tests. [sec](https://www.sec.gov/Archives/edgar/data/0001564408/000156440826000067/snap-20260930.htm)

**Held up: Facebook against Google+.** In 2011 Google, rich and already reaching huge numbers through Gmail and YouTube, launched a social network with many Facebook-like features. People signed up, but their friends' activity stayed on Facebook. Google closed the consumer version in 2019.

#### Case pair 3: price wars

**Crushed: Diapers.com.** Its owner, Quidsi, built a loyal base of new parents. Internal emails released by a US congressional panel showed Amazon planning to undercut it and match its prices whatever the cost. At the 2020 hearing, a lawmaker said the documents showed Amazon was prepared to lose $200 million on diapers in one month. Amazon bought Quidsi for $545 million in November 2010 and announced its closure in 2017, citing lack of profitability. [bloombergquint](https://www.bloombergquint.com/business/amazon-emails-show-effort-to-weaken-diapers-com-before-buying-it)[Wikipedia](https://en.wikipedia.org/wiki/Diapers.com)

**Held up: German discounters against Walmart.** Walmart, then the world's largest retailer, entered Germany in 1997 and competed on price. Aldi and Lidl already ran very lean stores with low costs. Walmart left in 2006. Its troubles also included store locations and a poor fit with local practice, so cost position is one cause among several. [Inference]

#### The picture

```mermaid
flowchart TD
    A["Giant attacks head-on"] --> B["Bundle: extra price looks like zero"]
    A --> C["Clone: product difference shrinks"]
    A --> D["Price war: your price stops covering cost"]
    B --> E{"Is your extra value plus switching cost above your price?"}
    C --> F{"Is the value in something the copy cannot carry over?"}
    D --> G{"Is your cost lower, or can you outlast the losses?"}
    E -->|Yes| H["Barrier holds for now"]
    F -->|Yes| H
    G -->|Yes| H
    E -->|No| I["Barrier breaks"]
    F -->|No| I
    G -->|No| I
```

**The rule:** a barrier survives an attack only if it rests on something the attack cannot make free, copy, or outlast.

#### Worked example: the bundle

The numbers here are illustrative. Your chat app costs $P$ = $8 per user per month. Users value it $G$ = $5 per month more than the bundled app. Leaving you costs $90 per user in retraining and lost history. Over an expected 18 months of use, that is $S$ = $5 per month.

1. **New buyer.** They already pay for the suite, so the bundled chat costs nothing extra. Yours is worth buying only if $G > P$. Here $5 < 8$, so **they take the bundle.** There is no $S$ in this test, because they have nothing of yours to lose.
2. **Existing customer.** Leaving means losing the $5 advantage *and* paying to switch. They stay if $G + S > P$. Here $10 > 8$, so **they stay.**
3. **Verdict.** Your current customers hold while new sales dry up. A company can look healthy on retention while its future shrinks.

#### Worked example: the price war

Again illustrative. A box of diapers normally sells for $40 and costs either seller $36. The attacker cuts to $34, and you match.

1. **Contribution per box:** $34 - 36 = -2$. Each sale now loses $2.
2. **Your burn:** 1,000,000 boxes a month loses $2 million a month. With $24 million in cash, you last 12 months, ignoring fixed costs, which would shorten it.
3. **Attacker's burn:** also $2 million a month, but it earns $100 million a month elsewhere. The war costs it 2% of that.
4. **Verdict.** The losses are equal in dollars and very unequal in pain. You must sell, raise money, or close.

#### Faded example: you finish it

> [!question] Same war, different costs  
> The war price is $34. Your cost per box is $30 and you sell 1,000,000 a month. The attacker's cost is $36 and it sells 5,000,000 a month. Compute each side's monthly contribution. Who is under more pressure?

> [!check]- Answer & Why  
> **You:** $(34 - 30) \times 1{,}000{,}000 = +\$4$ million a month.  
> **Attacker:** $(34 - 36) \times 5{,}000{,}000 = -\$10$ million a month.
>
> The attacker is under more pressure. You still earn money (less than the $10 million you made at $40), while it pays to keep the war going, and pays more because it sells more. It may have deep pockets, but a war it loses money on and you profit from cannot drain you.

### First-Principles Mechanism & Misconceptions

#### Why each attack works, and where it stops

**Bundling** changes the comparison. The buyer stops asking "which chat app is better?" and asks "is the better one worth paying extra for?" It bites harder when the person paying (a company's technology department) is not the person who feels the quality gap (the staff). It stops working when the gap is worth more than your price, or when the buyer does not use the bundle.

**Copying backed by distribution** removes your head start. The attacker's users need no new download and already have contacts there. It works when your value was a *feature*. It struggles when your value is a set of connections or records that the copy does not bring along. Snapchat shows both halves: Instagram could copy posting to a wide audience, but not automatically move close-friend conversations. [Inference]

**A price-war attack** turns the contest into one about endurance. It works when the product is a commodity (a box of a given diaper brand is the same from either shop), switching is nearly free, and the loss is small relative to the attacker's size. It stalls when the defender's costs are lower, or when the attacker must cut prices on a large part of its own business.

#### Refutation 1

> [!question] Predict  
> "If our product is clearly better, a free bundled rival cannot hurt us." True or false? Give the condition that would make it true.

> [!check]- Answer & Why  
> **Refute:** False as stated. Slack was widely liked, yet Teams reached far more users. "Better" is not enough, because a new buyer compares the *size* of the improvement with the *extra price*.
>
> **Repair:** Say "our product is better by more than we charge, for the person who signs the bill." For existing customers, add the switching cost: $G + S > P$.

#### Refutation 2

> [!question] Predict  
> "A rival with enough money can copy its way past any moat." What from the cases argues against this?

> [!check]- Answer & Why  
> **Refute:** Google had money, engineers and reach, and copied features. It could not copy the fact that people's friends were already active on Facebook. Walmart could cut prices, but cutting prices did not give it the discounters' lean cost structure.
>
> **Repair:** Money buys features, advertising and temporary losses. It does not directly buy other people's relationships, a customer's stored history, or a lower cost position. Ask which of these the moat actually rests on.

#### Three older beliefs these cases also break

| Belief | Counter-case | Repair |
| --- | --- | --- |
| Running the business well is a strategy | Diapers.com had praised service | Good execution did not stop buyers moving for price |
| Being first lasts | Snapchat invented the Stories format | A head start matters only if it turns into a barrier |
| Network effects protect automatically | Snapchat had a network, and users could run both apps | Check *which* activity the network locks in and how cheap multi-homing is |

### Contrasting Cases

All four are invented.

| Situation | What it is | Likely result | Why |
| --- | --- | --- | --- |
| A bank adds free bill-splitting to its app, against a paid bill-splitting app with little stored history | Bundling | Paid app breaks | Small quality gap, low switching cost |
| A large software firm adds free basic bookkeeping, against a specialist holding seven years of a shop's records and tax setup | Bundling | Specialist holds its existing base, wins fewer new shops | High $S$ protects current users only |
| A software suite launches bookkeeping as a separate $15 add-on | **Not bundling** | Ordinary head-to-head contest | The buyer still sees a price and chooses |
| A grocer with lower costs sells permanently cheaper and still profits | **Not a price-war attack** | Lasting pressure on rivals | This is a cost advantage; waiting for it to stop will not work |

The last two rows matter. A big company launching something is not automatically a bundle, and a low price is not automatically a price war.

### Exit Check

Answer each without looking back.

> [!question] 1. Mechanism recall  
> Why can a bundle stop a company's new sales while its existing customers stay?

> [!check]- Answer & Why  
> A new buyer only asks whether $G > P$. An existing customer would also have to pay the switching cost to leave, so stays when $G + S > P$. Whenever $G < P < G + S$, retention looks fine and new sales are lost.

> [!question] 2. Discrimination  
> Name the attack in each:  
> a) A phone company adds cloud storage to every plan at the same monthly price.  
> b) A delivery app with a huge user base adds a group-ordering feature identical to a startup's.  
> c) A ride company charges riders less than it pays drivers, only in the one city where a small rival operates.

> [!check]- Answer & Why  
> a) **Bundling:** the storage carries no separate price.  
> b) **Copying backed by distribution:** the power comes from the users it already reaches, more than from the copy itself.  
> c) **Price-war attack:** each ride loses money, and the losses are aimed where the rival lives. A larger company can fund them from other cities.

> [!question] 3. Novel transfer  
> A pitch says: "Our e-signature tool is better than anything else and customers love us." It charges $12 per user per month. Users value it $7 above the signing feature that their office suite now includes free. Switching would cost $60 per user, and buyers plan over 24 months. What happens, and what would have to change?

> [!check]- Answer & Why  
> $S = 60 / 24 = \$2.50$ a month.
>
> - New buyers: $7 < 12$, so they take the free feature.
> - Existing customers: $7 + 2.50 = 9.50 < 12$, so they have reason to leave too.
>
> The claim of being better is true and still does not save the company. A price below $9.50 keeps existing users, and a price below $7 can win new ones, provided that still covers costs. Otherwise it needs a larger quality gap or a segment whose needs the suite serves badly. A useful kill condition: the thesis fails if renewals fall once the free feature is good enough for most users.

> [!question] 4. Spiral link  
> Uber's network is mostly local, while Airbnb's connects travellers and hosts across cities. If a rich rival subsidises one city, which is more exposed, and what does switching cost add?

> [!check]- Answer & Why  
> **Uber-like networks are more exposed.** The attacker only needs enough drivers and riders in that one city, and both sides can easily use two apps. An Airbnb-like network is harder to rebuild city by city, because travellers arrive from everywhere. A host's accumulated reviews add a switching cost, though hosts can still list on both sites, so this slows the attacker and does not block it.

### Retention Anchors

**Primitives**

- **Bundling:** the attacked product carries no visible extra price.
- **Copying backed by distribution:** a clone plus an audience already in hand.
- **Price-war attack:** temporary losses used to drain or buy a rival.

**Causal edges**

- Bundle → new buyer compares $G$ with $P$
- Switching cost → existing customer compares $G + S$ with $P$
- Value in a feature → a distributed clone can take it
- Value in connections or records → the copy is much harder
- Commodity + free switching + small loss for the attacker → a price war can break the defender
- Lower defender cost → the price war can backfire on the attacker

**Refuted**

- "Better is enough against a bundle." It must be better by more than the price gap, after counting switching costs.
- "Money can copy past any moat." Money copies features far more easily than relationships, history or cost position.

**One question to carry forward:** what must the customer give up to accept the attacker's offer?

---

**Sources for researched facts**

- [Verdict/Yahoo: Teams commitments](https://finance.yahoo.com/news/ec-approves-microsoft-commitments-over-103710544.html) and [The Register](https://www.theregister.com/2025/09/12/eu_regulators_let_microsoft_off/)
- [TechCrunch: Snapchat's 2016 slowdown](https://techcrunch.com/2017/02/02/slowchat/) and [Snap Q3 2026 filing](https://www.sec.gov/Archives/edgar/data/0001564408/000156440826000067/snap-20260930.htm)
- [Bloomberg: Amazon and Quidsi emails](https://www.bloombergquint.com/business/amazon-emails-show-effort-to-weaken-diapers-com-before-buying-it)
