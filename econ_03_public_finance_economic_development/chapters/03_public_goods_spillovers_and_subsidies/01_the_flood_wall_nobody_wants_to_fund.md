## The Flood Wall Nobody Wants to Fund

### Advance Organizer

So far you have asked who really pays a tax and what value it destroys. This chapter asks the next question: **what should public money buy, and why can't ordinary buying and selling handle it?**

Two refreshers:

- **Who buys, who sells, at what price:** in an ordinary market, the seller hands over the good only to someone who pays the price.
- **Compared to what:** the value of a project is the difference between life with it and life without it.

This unit looks at what happens when the seller **cannot** hold the good back from non-payers.

Two words that look alike:

- A **levee** is a wall or raised bank that keeps river water out. This unit also calls it a flood wall.
- A **levy** is a charge that people are legally required to pay.

---

### Entry Prediction

> [!question] Commit before reading on  
> Riverbend has 100 households behind the same stretch of river. A flood wall costs $60,000. Compared with having no wall, it is worth $1,000 to **each** household.
>
> The mayor passes a hat: "Give whatever you like."
>
> Will the hat collect (a) about $100,000, (b) about $60,000, or (c) far less than $60,000? Write down your answer and one reason.

> [!check]- Answer & Why  
> **(c)** is the likely result. The wall is worth $100,000 in total and costs only $60,000. But each household decides about **its own** payment, and that payment barely changes how protected it is. The worked example below shows why.

---

### Intuition to Formalism

#### Step 1: The concrete scene

Picture two neighbours. One put $600 in the hat and the other put in nothing. When the river rises, the wall keeps **both** houses dry. No builder can make the water flow around the wall into only the non-payer's living room.

A new family then moves in behind the wall. Their protection takes nothing away from anyone else's.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![A river on one side of a flood wall and three equally dry houses on the other: a payer, a non-payer and a newcomer.](Attachments/ch03_it01_v1.jpg)
*The wall cannot tell who paid, and one more house behind it uses up no protection.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

These are two separate properties:

| Term | Plain test | Flood wall |
| --- | --- | --- |
| **Non-excludable** | Is it impractical to stop non-payers from benefiting? | Yes. The non-payer stays dry too. |
| **Non-rival** | Does one person's use leave just as much for everyone else? | Yes. The newcomer takes nothing from you. |

A good with **both** properties is called a **public good**. "Good" here means anything people value, including a service such as protection.

#### Step 2: Worked example of one household's choice

To keep the arithmetic clean, assume the wall can be built bit by bit: 1% of the money buys 1% of the protection.

**1. Is the wall worth building?**  
Total value is $100 \times \$1{,}000 = \$100{,}000$. The cost is $60,000. Value exceeds cost by $40,000, so the town is better off with it.

**2. What is a fair-looking equal share?**  
$\$60{,}000 / 100 = \$600$. If everyone pays, each household gains $\$1{,}000 - \$600 = \$400$.

**3. What does *your* $600 change?**  
It buys $600 / 60{,}000 = 1\%$ of the wall. To you, 1% of the protection is worth $10. You would give up $600 to get $10. The other value your money creates goes to your 99 neighbours.

**4. Does it matter what the neighbours do?**

| Your gain | The other 99 all pay | The other 99 pay nothing |
| --- | --- | --- |
| **You pay $600** | $1{,}000 - 600 = \$400$ | $10 - 600 = -\$590$ |
| **You pay nothing** | $990 - 0 = \$990$ | $\$0$ |

In both columns, skipping leaves you **$590 better off**.

**5. Add up everyone's choice.**  
Every household faces the same table. If each follows its own money interest, the hat collects nothing. Each gets $0, although each could have gained $400.

This is the **free-rider problem**: when you benefit whether or not you pay, you have a reason to let others pay. If enough people reason this way, the good is underfunded or never built.

#### Step 3: Predicting a shortfall

Real people do not all give zero. Some feel a duty, and some want to be seen giving. In laboratory versions of this choice, people typically contribute part of their money at first, and contributions tend to fall as the game is repeated.

Suppose Riverbend's hat goes like this (illustrative figures):

| Households | Each gives | Total |
| --- | --- | --- |
| 15 | $600 | $9,000 |
| 25 | $200 | $5,000 |
| 60 | $0 | $0 |
| **100** |  | **$14,000** |

The shortfall is $\$60{,}000 - \$14{,}000 = \$46{,}000$. Generosity helped, but it covered less than a quarter of the cost.

#### Step 4: Your turn (faded example)

> [!question] The night watch  
> A street has 50 households. A year of night patrols costs $20,000 and protects the whole street. A full year is worth $700 to each household. Assume 1% of the money buys 1% of the patrols.
>
> 1. Is it worth doing?
> 2. What is the equal share, and what is that share's worth **to the household paying it**?
> 3. If 8 households give the full share and 10 give $100 each, what is the shortfall?

> [!check]- Answer & Why
>
> 1. Yes. $50 \times 700 = \$35{,}000$, which exceeds $20,000.
> 2. The share is $20{,}000 / 50 = \$400$. It buys 2\% of the patrols, worth $0.02 \times 700 = \$14$ to the payer. Paying $400 for $14 is why people hold back.
> 3. Collected: $8 \times 400 + 10 \times 100 = \$4{,}200$. Shortfall: **$15,800**.
>
> The trap is judging by question 1 alone. "Worth it for the street" and "worth it for me to chip in" are different comparisons.

#### Step 5: The invariant rule

Let $n$ be the number of households, $v$ the value of the whole project to each one, and $C$ its cost. With equal values and bit-by-bit building, the trap appears when:

$$
\underbrace{\frac{C}{n} < v}_{\text{worth it together}} \qquad \text{and} \qquad \underbrace{v < C}_{\text{not worth paying for on your own}}
$$

For Riverbend: $\$600 < \$1{,}000 < \$60{,}000$. Both hold.

---

### First-Principles Mechanism & Misconceptions

#### Why it happens

```mermaid
flowchart TD
    A["Non-excludable: non-payers are protected too"] --> B["Your protection barely depends on your payment"]
    B --> C["Skipping pays off for each household"]
    C --> D["Money raised falls short of cost"]
    E["Non-rival: one wall serves everyone at once"] --> F["Add all households' values for the same wall"]
    F --> G["Total value exceeds cost"]
    D --> H["Worth building, yet not funded"]
    G --> H
```

For an ordinary loaf of bread, one person eats it, so one person's value counts. For a non-rival wall, 100 households enjoy the **same** wall, so you add all 100 values. Non-excludability then stops that total from turning into payments.

#### Where the prediction weakens

- **One big beneficiary.** If a factory behind the river values the wall at $70,000, it may build the wall alone, and everyone else free-rides.
- **Small, visible groups.** When neighbours know who paid, reputation and pressure can raise contributions.
- **All-or-nothing pledges with refunds.** Suppose money is taken only if pledges reach $60,000. If your $600 might be the amount that decides it, pledging can make sense.
- **Changing technology.** Scrambling a television signal can turn a non-excludable service into an excludable one.

#### Misconception 1: "If people value something, a market will supply enough of it"

**Predict:** A builder knows the wall is worth $100,000 to the town and costs $60,000. It looks like an easy profit.

**Refute:** The builder can collect only what people choose to pay. The wall protects non-payers, so the builder has nothing to withhold.

**Repair:** A market needs value **and** a way to make payment a condition of receiving the benefit.

#### Misconception 2: "A public good is whatever government provides"

**Predict:** A government hands out free sandbags, so sandbags must be a public good.

**Refute:** A sandbag at your door cannot also sit at mine, so it is rival. It can be refused to anyone, so it is excludable. Government provision changes neither fact.

**Repair:** Classify the good by its two properties first. **Who provides it is a separate question.**

#### The lighthouse: separating the problem from the provider

A lighthouse beam is non-rival, and it is hard to hide from a passing ship that has not paid. Economists from John Stuart Mill to Paul Samuelson used lighthouses to argue for government involvement.

In 1974 Ronald Coase examined the history of England and Wales and found that private individuals had built and run a number of lighthouses. They did not row out and pass a hat:

1. The builder obtained a **patent** from the Crown, meaning an official grant of rights.
2. The patent allowed a charge on passing shipping.
3. The charge was collected **when ships reached port**, where a ship could not easily avoid it.

Later writers, including David Van Zandt and Elodie Bertrand, stressed how much this relied on state power: the Crown set up the right to charge and made payment enforceable. After an 1836 law, the remaining private lights were bought out and passed to Trinity House, a chartered body that managed lighthouses.

| What the history supports | What it does **not** show |
| --- | --- |
| A private operator can build and run a public good | That voluntary payments at sea would have funded it |
| Payment can be attached to something excludable, such as port use | That no public authority was needed |

The free-rider problem asks, **"How will beneficiaries be made to pay?"** It does not by itself answer, **"Who should build and run it?"**

One further catch comes from non-rivalry. One more ship using the light costs nothing extra. A charge that keeps a ship away therefore loses value while saving no cost.

---

### Contrasting Cases

| Case | Rival? | Excludable? | Verdict | Who might provide it |
| --- | --- | --- | --- | --- |
| Town flood wall | No | No | Public good | Town, or a contractor paid by levy |
| Unscrambled radio broadcast | No | No, in practice | Public good | Often private firms paid by advertisers |
| Free city sandbags (**non-example**) | Yes | Yes | Private good | City, though a shop could sell them |
| Public hospital bed (**non-example**) | Yes | Yes | Private good | Government or private hospital |

The radio station is useful to compare with the lighthouse. It gives the signal away and earns money from something it **can** withhold: advertising time.

Some goods have only one of the two properties. These mixed cases come in the next unit.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each explanation.

> [!question] 1. Mechanism recall  
> Explain why a household can want the wall built and still refuse to pay. Use the words "non-excludable" and "free-rider."

> [!check]- Answer & Why  
> The wall is **non-excludable**, so the household is protected even if it pays nothing. Its own payment adds little protection **to itself** compared with what it costs. It therefore has a reason to be a **free-rider** and rely on others. Wanting the wall and wanting to pay for it are separate decisions.

> [!question] 2. Discrimination  
> Classify each and give the two tests:  
> (a) a seat in a government-run university lecture hall with limited places;  
> (b) a privately paid fireworks display visible across the whole town;  
> (c) a password-protected film stream.

> [!check]- Answer & Why  
> (a) **Not a public good.** Seats are rival and entry can be refused, even though government provides them.  
> (b) **Public good.** One viewer does not reduce another's view, and stopping townspeople from looking up is impractical. A private payer does not change this.  
> (c) **Mixed case.** It is close to non-rival but excludable, so it fails one of the two tests.

> [!question] 3. Novel transfer  
> A group of 200 farmers wants research on a new planting method, to be published free for anyone to copy. It costs $400,000 and is worth $5,000 to each farmer. Assume each dollar adds progress evenly.
>
> Predict what voluntary giving will do. Then propose a remedy that does **not** require government staff to do the research.

> [!check]- Answer & Why  
> Total value is $200 \times 5{,}000 = \$1{,}000{,}000$, well above the cost. An equal share is $2,000, which buys 0.5% of the research, worth only $25 to the farmer paying. Expect free-riding and a shortfall.
>
> One remedy is a **compulsory levy** on all the farmers, with a research institute or private laboratory hired to do the work. Australia's grain growers, for example, pay a research levy. The levy deals with who pays, and the contract decides who does the work.
>
> A remedy that says only "ask farmers to be generous" may raise something, but it leaves the reason to skip in place.

> [!question] 4. Spiral link: buyers, sellers and who bears the cost  
> Riverbend requires a $600 levy per house and sends the bill to **property owners**, including landlords. Does that prove landlords bear the whole cost? If rents rise after the wall is built, does that prove the levy was passed to tenants?

> [!check]- Answer & Why  
> **No to both.** The bill shows only the **statutory** incidence, meaning who is legally required to pay. The **economic** burden depends on how rents and house prices respond, and on the outside options of landlords and tenants. With the number of houses fixed in the short run, landlords may find the levy itself hard to pass on.
>
> Rents could still rise because a flood-safe home is worth more to tenants. That is higher demand for the protected house, which is different from shifting the levy. To separate the two, compare with similar homes that got a levy without new protection, or protection without a levy.
>
> The link to buying and selling: the levy replaces the missing payment step for the wall, while the rental market can still move money between tenants and owners.

---

### Retention Anchors

**Primitives**

- **Non-excludable:** non-payers cannot practically be kept from benefiting.
- **Non-rival:** one person's use leaves just as much for others.
- **Public good:** has both properties.
- **Free-rider problem:** people benefit without paying, so voluntary funding can fall short.

**Causal edges**

- Non-excludability → weak reason to pay → shortfall
- Non-rivalry → many people's values add up for the same unit
- Shortfall + total value above cost → something worthwhile goes unfunded
- A way to make beneficiaries pay ≠ a government workforce to produce the good

**Refuted**

- ✗ "Government provides it, so it is a public good." → Apply the two tests.
- ✗ "People value it, so a market will supply enough." → Value must be able to turn into payment.
- ✗ "A private lighthouse means voluntary payment was enough." → The charge was backed by the Crown and collected at port.
