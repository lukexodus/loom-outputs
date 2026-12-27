## Regulating Market Power

### Advance Organizer

**Where you are:** Chapter 4, Market Power and Industrial Organization. You have seen how a seller with market power sets price. This unit asks what happens when a public authority tries to change that choice.

**What you need from earlier units:**

- **The rent cap:** a cap below the market-clearing price on rental flats creates a shortage, so something other than price decides who gets a flat.
- **Monopoly output and markup:** a single seller produces up to where **marginal revenue** (extra money from one more sale) no longer covers **marginal cost** (extra cost of that sale), then charges what buyers will pay for that quantity.
- **Why rivals do or don't show up:** profit attracts new sellers unless a barrier to entry keeps them out.

**The problem:** a town can cap a monopolist's price, pay it its costs plus a margin, or act against the way it keeps rivals out. Each rule changes what the firm gains by selling more and by spending less.

A **regulator** here means the public body that sets rules for a firm.

> [!question] Entry Prediction  
> The only ferry to an island charges $14 and carries 4 riders a day. The town makes it illegal to charge more than $10. Will the ferry carry **fewer, the same, or more** riders? Will some riders be turned away? Commit to an answer and a reason.

> [!check]- Answer & Why  
> With the costs shown below, it carries **more** (6 instead of 4), and nobody willing to pay $10 is turned away. The cap removes the firm's reason to hold back sales to keep its price high.

### Concrete-to-Abstract Model

#### The ferry without a rule

Eight people might ride once a day. **Willingness to pay** is the most each would pay. The marginal cost column is the extra cost of carrying that additional rider.

| Riders carried | That rider's willingness to pay | Marginal cost | Total revenue at one price | Marginal revenue |
| --- | --- | --- | --- | --- |
| 1 | $20 | $3 | $20 | $20 |
| 2 | $18 | $4 | $36 | $16 |
| 3 | $16 | $5 | $48 | $12 |
| 4 | $14 | $6 | $56 | $8 |
| 5 | $12 | $8 | $60 | $4 |
| 6 | $10 | $9 | $60 | $0 |
| 7 | $8 | $11 | $56 | −$4 |
| 8 | $6 | $13 | $48 | −$8 |

The firm stops at **4 riders and $14**. A fifth rider would add only $4 of revenue but $8 of cost, because winning that rider means cutting the price for the first four.

Riders 5 and 6 value the trip at more than it costs to carry them, yet they stay home. That lost gain is the monopoly's **deadweight loss**.

#### Concept 1: Price cap on a monopoly

A **price cap on a monopoly** is a legal maximum on what the only seller may charge.

With a $10 cap, six people are willing to buy at $10. The firm cannot charge the first few riders more than that anyway, so reaching rider 6 requires no new price cut. Marginal revenue becomes:

| Rider | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Marginal revenue under cap | $10 | $10 | $10 | $10 | $10 | $10 | −$4 |
| Marginal cost | $3 | $4 | $5 | $6 | $8 | $9 | $11 |

The firm now carries **6 riders**.

The picture below is a smoothed version of the table, so its no-cap quantity is about 3.8 where the table has 4. The thick flat segment is the new marginal revenue.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 260" width="100%" role="img">  
<title>Price cap on a monopoly (svg_diagram)</title>  
<line x1="50" y1="220" x2="385" y2="220" stroke="currentColor" />  
<line x1="50" y1="220" x2="50" y2="10" stroke="currentColor" />  
<line x1="50" y1="22" x2="370" y2="202" stroke="currentColor" stroke-width="2" />  
<line x1="50" y1="22" x2="226" y2="220" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 4" />  
<line x1="50" y1="193" x2="370" y2="103" stroke="currentColor" stroke-width="2" />  
<line x1="50" y1="130" x2="242" y2="130" stroke="`#d9480f`" stroke-width="4" />  
<line x1="242" y1="130" x2="242" y2="238" stroke="`#d9480f`" stroke-width="2" stroke-dasharray="3 3" />  
<line x1="171.6" y1="90.4" x2="171.6" y2="220" stroke="currentColor" stroke-dasharray="2 3" />  
<circle cx="171.6" cy="90.4" r="4" fill="currentColor" />  
<circle cx="242" cy="130" r="4" fill="`#d9480f`" />  
<g fill="currentColor" font-size="12">  
<text x="8" y="16">Price</text>  
<text x="348" y="236">Riders</text>  
<text x="330" y="175">Demand</text>  
<text x="372" y="103">MC</text>  
<text x="188" y="212">old MR</text>  
<text x="252" y="127">cap = 10</text>  
<text x="180" y="84">no cap</text>  
<text x="139" y="236">no cap</text>  
<text x="247" y="250">capped</text>  
</g>  
</svg>

#### How low can the cap go?

| Cap | Riders who want a trip | Riders carried | Shortage |
| --- | --- | --- | --- |
| None (charges $14) | 4 | 4 | 0 |
| $12 | 5 | 5 | 0 |
| $10 | 6 | **6** | 0 |
| $8 | 7 | 5 | 2 |
| $6 | 8 | 4 | 4 |
| $5 | 8 | 3 | 5 |

Output first rises, then falls.

```mermaid
flowchart TD
    A["Where is the cap?"] --> B["14 or higher: at or above monopoly price"]
    A --> C["9 up to below 14: buyers still cover marginal cost"]
    A --> D["6 up to below 9"]
    A --> E["Below 6: under marginal cost at old output"]
    B --> B1["Cap does nothing"]
    C --> C1["Price falls, output rises, no shortage"]
    D --> D1["Shortage, but output not below no-cap level"]
    E --> E1["Shortage and output below no-cap level"]
```

**Invariant:** to predict a firm's response, ask what one more sale now brings it, then compare that with what the sale costs.

**Boundary:** this assumes the firm stays open. With large fixed costs, as in a **natural monopoly** (one firm can serve the market more cheaply than two), a low cap can leave revenue below total cost and eventually drive the firm out.

#### Concept 2: Cost-plus regulation

**Cost-plus regulation** sets the price so that the firm recovers its recorded costs plus an allowed margin.

Take a water company with daily costs of $1,000 and a 10\% margin. Assume customers buy the same amount throughout. Managers could cut costs by $200, but doing so takes effort and disruption worth $50 to them, which they cannot bill.

| Rule | Revenue before → after | Gain before | Gain after | Change from saving |
| --- | --- | --- | --- | --- |
| Cost-plus, 10% | $1,100 → $880 | $100 | $80 − $50 = $30 | **−$70** |
| Cap holds revenue at $1,100 | $1,100 → $1,100 | $100 | $300 − $50 = $250 | **+$150** |

Under cost-plus, the saving goes to customers and also shrinks the firm's margin. Under a fixed cap, the firm keeps each dollar saved.

**The second-order effect:** caps are reviewed. If the regulator lowers the cap to match each newly achieved cost, the firm keeps a saving only until that review. Frequent resets make a cap behave more like cost-plus.

A fixed cap also rewards cuts that damage **quality**. Fewer safety checks save money, and the buyer pays through a worse service at the same posted price.

#### Concept 3: Antitrust remedy

An **antitrust remedy** is a fix ordered after a firm is found to have broken competition law. Being the only seller is not by itself proof of that.

Suppose our ferry stays alone because it pays the only dock to refuse all other boats, and a court rules this illegal.

| Remedy type | Ferry example | Intended change | Possible failure |
| --- | --- | --- | --- |
| Conduct: change behavior | End the exclusive dock deal | Let another boat enter | No rival arrives because other barriers remain |
| Structural: change ownership or divide the firm | Sell some boats and dock rights to a separate company | Create a second seller | Duplicated costs, or both sellers still keep prices high |

If rivals really compete, a firm that cuts cost can lower its price, win riders and earn more. Opening a door does not guarantee that anyone walks through it.

A split can also backfire. If each ferry company needs $60 a day in fixed costs, one company carrying 6 riders bears $10 per rider. Two companies carrying 3 each bear $20 per rider.

### Worked → Faded Practice + Misconception Repair

#### Worked example: who wins from the $10 cap?

1. **Find output.** Six riders want a trip, and each of the first six brings $10, which covers marginal cost. Output is 6.
2. **Find rider gains** (consumer surplus: willingness to pay minus price). $10+8+6+4+2+0=30$.
3. **Find seller gains** (producer surplus: price minus marginal cost, before fixed costs). $60-35=25$.
4. **Compare with no cap,** because a level alone does not show who gained.

| Ledger | No cap | $10 cap | Change |
| --- | --- | --- | --- |
| Rider gains | $12 | $30 | +$18 |
| Seller gains | $38 | $25 | −$13 |
| Total surplus | $50 | $55 | **+$5** |

Of the riders' $18 gain, $16 is a transfer from the seller on the original four trips. The two new trips create $5 of new gains: $2 to riders and $3 to the seller. Trade is not zero-sum.

#### Faded example: lower the cap to $8

> [!question] Complete the steps
>
> 1. How many people want a trip?
> 2. How many will the firm carry?
> 3. What is the shortage?
> 4. Find total surplus if riders 1–5 get the seats. Then find it if riders 3–7 get them.

> [!check]- Answer & Why
>
> 1. **7** people have willingness to pay of at least $8.
> 2. **5.** The fifth costs $8, which $8 just covers. The sixth costs $9.
> 3. $7-5=$ **2 riders**.
> 4. Total cost is $26. Riders 1–5 value the trips at $80, so total surplus is $80-26=$ **$54**. Riders 3–7 value them at $60, so it is $60-26=$ **$34**.
>
> The second case is **misallocation**: seats go to people who value them less while others who value them more miss out. It leaves less total surplus than having no cap ($50). Any waiting in line would reduce gains further.

#### Faded example: does saving pay?

> [!question] Compare two rules  
> A firm has costs of $500. It can save $100 with unbillable effort worth $30. Find its change in gain under (a) cost-plus with a 20\% margin and (b) a cap holding revenue at $600. Quantity is unchanged.

> [!check]- Answer & Why  
> **(a) −$50.** The margin falls from $100 to $80, and effort takes another $30.
>
> **(b) +$70.** Revenue stays at $600, so the firm keeps the $100 saving and pays $30 in effort.
>
> The difference comes from who keeps the saved dollar.

#### Misconception repair

**"Every price ceiling creates a shortage."** A ceiling above the current price does nothing. On a monopoly, a ceiling somewhat below the current price can raise output without a shortage. In a competitive market, a ceiling below the market-clearing price reduces what sellers offer while raising what buyers want.

**"A lower cap helps all the buyers it targets."** At $8, some get a cheaper trip, but two who want one get none.

**"Cost-plus gives the firm a reason to save, since costs matter to it."** Its price covers those costs. A percentage margin can even reward waste: an extra $100 of approved cost at 20\% adds $20 of gain, if quantity is unchanged. A regulator may reject spending it can identify as wasteful, but it has a harder time spotting savings the firm never tried to find. A fixed-dollar margin removes the reward for inflating cost but still gives little reason to save.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can a price cap raise a monopolist's output, when a rent cap in a competitive market causes a shortage?

> [!check]- Answer & Why  
> The monopolist was holding output below what buyers and costs would support, to avoid cutting the price on other sales. A moderate cap removes that penalty up to the quantity demanded at the cap.
>
> Sellers in the competitive rental market were not holding back for that reason. A lower rent just makes fewer units worth offering while more people want them.

> [!question] 2. New cap problem  
> A town's only cooking-gas seller faces six buyers, one tank each. Their willingness to pay is $50, 45, 40, 35, 30 and 25. Marginal costs of tanks 1–6 are $10, 12, 15, 18, 22 and 28. Without a rule it sells 4 tanks at $35. Predict output and shortage under a $30 cap and a $16 cap.

> [!check]- Answer & Why  
> **$30 cap:** 5 tanks and no shortage. Five buyers want one, and $30 covers the fifth tank's $22 cost. A sixth sale would require a price of $25, below its $28 cost.
>
> **$16 cap:** 3 tanks and a shortage of 3. All six want one, but the fourth costs $18. Output falls below the no-cap level.

> [!question] 3. New cost rule  
> A trash hauler's price each year is set at last year's cost plus 8%. Route software would cut its annual cost permanently. What must be true for adoption to pay?

> [!check]- Answer & Why  
> In the first year, the price still reflects the old cost, so the firm keeps the saving. Afterward, the price falls and the firm's 8% margin is smaller than before.
>
> Ignoring any preference for money now over later, the first-year saving must exceed the effort cost **plus** all the later margin it expects to lose. The longer it expects to operate under this rule, the weaker the case for adopting.

> [!question] 4. New competition problem  
> A food delivery app is found to have illegally banned restaurants from listing on rival apps. Choose a remedy and name one second-order risk.

> [!check]- Answer & Why  
> A fitting first remedy is a **conduct remedy** that ends the ban. Restaurants can join rivals, which gives rivals a way to attract diners (a **two-sided market**, where each side values the presence of the other). It targets the barrier without necessarily splitting the network.
>
> One risk is that the app replaces the ban with loyalty rewards that have much the same effect. Another is that switching costs still keep restaurants and diners in place. Other remedies can be defended if they address the actual barrier.

### Retention Anchors

**Core primitives**

| Rule | What it changes | Reason to cut cost | Main failure mode |
| --- | --- | --- | --- |
| Price cap | Highest price allowed | Strong while the cap stays fixed | Shortage, exit or lower quality |
| Cost-plus | Links price to recorded cost | Weak or negative | Waste is rewarded or goes undetected |
| Antitrust remedy | Removes or repairs a source of illegal market power | Depends on real competition | Entry fails, costs duplicate or network value falls |

**Causal edges**

- Moderate cap → no price cut needed on earlier sales up to the capped demand → more output.
- Cap too low → extra sales stop covering extra cost → shortage.
- Price follows cost → savings pass to customers → less reason to seek them.
- Barrier removed → rivals *may* enter → pressure to cut price and cost.

**Boundary conditions**

- "Higher output" requires market power and a suitably placed cap.
- A cap's saving incentive weakens when resets follow the firm's own cost closely.
- More sellers are not automatically better when fixed costs or network effects are large.

**Next Steps:** ch05.it01, *Why Hire One More Worker?*, applies the question "what does one more bring, and what does it cost?" to hiring.
