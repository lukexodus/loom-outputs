## Switching Costs: Why Unhappy Customers Stay

### Advance Organizer

This chapter is about barriers on the **demand side**, meaning things in the customer's situation that keep rivals out. In ch05.it01 you saw that Friendster and AltaVista arrived early and were still overtaken. This unit covers one thing that can make a head start stick: **leaving is expensive for the customer.**

From ch00.it05: a customer is a stream of payments over time, so anything that lengthens the stream changes what the customer is worth.

By the end, you should be able to add up what it costs a customer to leave and estimate how large a price rise they will put up with.

> [!question] Entry Prediction  
> A small clinic pays $3,600 a year for the software that runs its front desk. A household gets a weekly meal-kit box by subscription. Both sellers raise prices 25%. In each case an equally good rival still charges the old price.
>
> Which seller keeps more of its customers, and what is your reason? Commit before reading on.

> [!check]- Answer & Why  
> The clinic software seller is very likely to keep more. Both bill on a repeating basis, so billing cannot explain the difference. The difference is what you must **redo** in order to leave. The household orders a different box next week. The clinic must move patient records, retrain staff and rebuild billing. You will calculate below that a clinic like this could rationally accept a rise of about 42%.

### Intuition to Formalism

#### Start with contrasting pairs

| Pair | Leaving was hard | Leaving was easy |
| --- | --- | --- |
| Subscriptions | **Intuit QuickBooks** (accounting software). A business's books, bank links and staff routines live inside it. Intuit has raised list prices more than once and still keeps a large small-business following. | **Blue Apron** (meal kits sold straight to households). Cancelling lost the customer very little. The company struggled to keep subscribers and was sold in 2023 for about $103 million, after being valued near $1.9 billion when it first sold shares to the public in 2017. |
| Established firms | **Core business software.** German grocer Lidl reportedly spent about €500 million over seven years trying to move to a new SAP-based system, then gave up in 2018 and kept its old one. | **US long-distance phone service in the 1990s.** Changing carrier took little effort, and rivals mailed households checks to switch. Winning and re-winning the same callers ate into margins. |

The Lidl story shows how large the bill for replacing a core system can be. It does not by itself show that any vendor overcharged. Each company above also had other things going on, so treat "easy exit hurt Blue Apron" as one cause among several `[Inference]`.

#### Concrete: the clinic's front desk

Picture the clinic. Its software is old, and the receptionist grumbles about it daily. But **patient records** sit inside it. **Staff habits** are built around its screens. **Billing** is set up to match it, and **appointment reminders** go out from it automatically. Each of these is a tie that must be cut and rebuilt. Beside the desk lies a phone with a meditation app that can be removed with one tap.

<!-- tapestry-visual:start id=ch05.it02.v1 -->
![A clinic's old computer is cabled to patient records, staff habits, billing and reminders, while a nearby phone app is removed with a single tap.](Attachments/ch05_it02_v1.jpg)
*Every cable is a cost of leaving. The phone app has none.*
<!-- tapestry-visual:end id=ch05.it02.v1 -->

The cables stand for ties that cost something to rebuild. The picture is limited in one way: a real cable can be unplugged in seconds, while staff habits can take weeks to rebuild.

#### Representational: the leaving ledger

A **switching cost** is everything a customer must spend or give up in order to move to another seller, *on top of* the new seller's price. It usually comes in four parts. Here is the clinic's ledger.

| Part | What it means here | Calculation | Cost |
| --- | --- | --- | --- |
| Money | Setup fee for the new system | flat fee | $500 |
| Time | Manager choosing, setting up, checking | 40 hours × $50 | $2,000 |
| Data | Converting and cleaning patient records | quoted job | $1,500 |
| Retraining | Staff slowed while learning | 5 people × 16 hours × $25 | $2,000 |
| **Total** |  |  | **$6,000** |

#### Abstract: how much rise will they take?

The customer compares two paths over the number of years they plan ahead.

| Symbol | Meaning |
| --- | --- |
| $p$ | Current seller's yearly price |
| $r$ | Rival's yearly price |
| $d$ | Extra yearly value of the current product over the rival (negative if the rival is better) |
| $S$ | One-time switching cost |
| $n$ | Years the customer looks ahead |

Staying makes sense while its cost, after allowing for any extra value, is no more than the cost of moving:

$$
n \times (p - d) \le n \times r + S
$$

Divide by $n$ and rearrange:

$$
p_{max} = r + d + \frac{S}{n}
$$

**The rule:** a seller can charge an existing customer up to the rival's price, plus its quality edge, plus the switching cost spread over the years the customer is counting.

This assumes a one-time switching cost, steady prices after the change, and that money later counts the same as money now. Real customers only roughly follow it, so read the result as an estimate.

#### Worked example: the clinic

The clinic pays $3,600, the rival charges $3,600, the two are equally good, and the manager looks 4 years ahead.

1. **Total the ledger:** $S = 6000$. *Why:* all four parts are real costs, including the ones that never appear on an invoice.
2. **Spread it over the horizon:** $6000 / 4 = 1500$ per year. *Why:* the bill is paid once, while any savings arrive year by year.
3. **Find the ceiling:** $3600 + 0 + 1500 = 5100$. *Why:* above this, moving is cheaper.
4. **Express it as a rise:** $1500 / 3600 \approx 42\%$.
5. **Check:** staying at $5,100 for 4 years costs $20,400. Moving costs $6,000 + 4 × $3,600 = $20,400. They match.

Now change one thing at a time:

| Change | Price ceiling | Tolerated rise |
| --- | --- | --- |
| Clinic looks only 2 years ahead | $6,600 | about 83% |
| Clinic looks 6 years ahead | $4,600 | about 28% |
| Rival is worth $600 a year more | $4,500 | 25% |
| Rival pays $3,000 of the moving bill | $4,350 | about 21% |

A shorter horizon raises the ceiling because there are fewer years in which to earn back the cost of moving.

#### Faded example: your turn

> [!question] Complete the bakery  
> A bakery pays $1,200 a year for its checkout system. An equally good rival charges $960. Moving means a $300 card reader, 10 owner hours at $30, $150 to move the product list, and 3 staff each spending 5 hours learning at $20. The owner looks 3 years ahead. What is the largest rise the current seller can expect to get away with?

> [!check]- Answer & Why  
> $S = 300 + 300 + 150 + 300 = 1050$. Spread over 3 years, that is 350 a year. The ceiling is $960 + 0 + 350 = 1310$, so the rise is $110 / 1200 \approx 9\%$.
>
> The room is small because the rival is **already cheaper**. Part of the switching cost is used up just holding the current price. The tolerated rise is measured from today's price, while the ceiling is built from the rival's.

### First-Principles Mechanism & Misconceptions

#### Why it works

The cost of leaving falls on the person who leaves. A rival offering an equal product at an equal price therefore offers a *worse deal* to someone already set up elsewhere. That gap is room for the current seller to raise its price.

Two more terms describe this:

- **Lock-in** is the state where a customer stays with a seller they would *not* choose if starting fresh, because moving costs more than it gains.
- **Installed-base pricing power** is the ability to charge customers who are already set up (the "installed base") more than you could charge someone choosing for the first time.

```mermaid
flowchart TD
  A["Use builds up records, habits, settings"] --> B["Switching cost rises"]
  G["Rival pays or removes part of the cost"] -->|shrinks it| B
  B --> C["Room to charge above the rival"]
  C --> D["Price rise on installed customers"]
  D -->|within the room| E["Customer stays, possibly unhappy"]
  D -->|beyond the room| F["Customer leaves"]
  C --> H["Each new customer becomes worth winning"]
  H --> I["Sellers offer discounts and free setup"]
  I -->|may give away the gain| J["Return falls toward cost of capital"]
```

#### Boundary conditions: when is it a moat?

Apply the benefit-and-barrier test. The benefit is the higher price. The barrier is that a rival must overcome $S$ to take the customer. Several things weaken it:

- **New customers are not locked in yet.** If sellers fight hard to sign them up, the later extra profit can be handed over in advance as discounts.
- **Exit windows open.** When hardware must be replaced anyway, or a business is reorganizing, much of the moving cost will be paid regardless. $S$ shrinks.
- **One price may apply to everyone.** A rise that existing customers swallow can drive new ones away, so the installed base slowly runs down.

#### Counter-moves that can break it

| Rival's move | Which cost it attacks |
| --- | --- |
| Pays the exit fee or setup fee | Money |
| Does the migration for the customer | Time, data |
| Copies the familiar layout and shortcuts | Retraining |
| Times its sales push to replacement dates | All four |

A rival will pay such costs when the customer's lifetime value exceeds what it spends to win them, including this subsidy. Rules that force data to be transferable, or let you keep your phone number, also lower $S$.

#### Misconception 1: "A subscription creates a switching cost"

> [!question] Predict  
> A founder says: "We bill monthly and renew automatically, so our customers are locked in." What would you check?

> [!check]- Answer & Why  
> **Refute:** billing describes *how* money is collected. Blue Apron billed on a repeating basis, yet leaving cost the household almost nothing. Automatic renewal may delay a cancellation through forgetfulness, but that can end the moment the price rise gets noticed.
>
> **Repair:** ask, "What would the customer have to pay, redo, lose or relearn?" Fill in the four-part ledger. A one-time purchase can have a large $S$, and a subscription can have none.

#### Misconception 2: "Customers who stay are satisfied"

> [!question] Predict  
> A software firm keeps 95% of its customers each year. Does that show they like the product?

> [!check]- Answer & Why  
> **Refute:** the clinic stays at $5,000 while wishing it were elsewhere, because moving would cost more. Staying shows that leaving is currently the worse option. That can come from quality, from switching cost, or from having no alternative.
>
> **Repair:** separate the two by asking whether **new** customers, who have no switching cost yet, still choose the firm. Healthy retention with collapsing new sales suggests the firm is living off its installed base.

Two related traps are worth naming. Excellent service can keep people, but if rivals can imitate it, it is operational effectiveness and creates no switching cost. Being first matters here only if early customers build up costs of leaving, which is what turns a head start into a lasting one.

### Contrasting Cases

| Case | Switching cost? | Why | What it predicts |
| --- | --- | --- | --- |
| Ten years of family photos in a service with clumsy export | Yes: data and time | Moving risks losing something irreplaceable | Tolerates modest yearly rises |
| Coffee machine that takes only its maker's capsules | Yes, but small: money | Leaving means buying another machine | A $100 machine over 2 years supports only about $50 a year |
| Phone plan with an early-exit fee | Yes, but it expires | The fee vanishes when the contract ends | Power drops sharply at renewal |
| **Non-example:** monthly video streaming | Very little | Cancel in a few taps and join another | Price rises are tested directly against how much viewers value the shows |
| **Non-example:** a flour supplier the baker loves | Little or none | A rival's flour works in the same ovens | Loyalty lasts only while the offer stays good |

### Exit Check

Answer from memory before opening anything.

> [!question] 1. Mechanism recall  
> Why can a seller with a switching cost charge more than an equally good rival? Name the four parts of the cost.

> [!check]- Answer & Why  
> The leaver must pay a one-time cost on top of the rival's price, so matching the price is not enough to win them. The seller can charge up to about $r + d + S/n$. The parts are money, time, data and retraining.

> [!question] 2. Discrimination  
> Which has the stronger switching cost: (a) a free notes app holding six years of notes with no export, or (b) a paid monthly news subscription with one-click cancel?

> [!check]- Answer & Why  
> (a). It charges nothing and has no subscription, yet leaving means retyping or losing years of notes. (b) repeats its billing but leaves the reader with almost nothing to rebuild.

> [!question] 3. Novel transfer  
> A pitch reads: "Schools never leave us, proof they love our product, so we will raise fees 40%." The fee is $5,000 a year. An equally good rival charges $4,500. Moving costs a school $9,000, and schools plan 5 years ahead. Judge the plan, then find the ceiling if the rival covers $4,000 of the moving cost.

> [!check]- Answer & Why  
> The ceiling is $4500 + 9000/5 = 6300$, a rise of 26%. A 40% rise means $7,000. Over 5 years, staying costs $35,000 and moving costs $9,000 + $22,500 = $31,500, so schools should leave.
>
> With the subsidy, $S = 5000$ and the ceiling is $4500 + 1000 = 5500$, only a 10% rise. The claim of love is also unproven, since past staying may reflect the moving cost. One rival offer can remove much of the moat.

> [!question] 4. Spiral link: the customer as a stream  
> Each customer yields $400 of margin a year. Switching costs cut yearly churn from 25% to 10%. What happens to lifetime value, ignoring the timing of money? Why might the firm not keep all the gain?

> [!check]- Answer & Why  
> Average lifetime goes from $1/0.25 = 4$ years to $1/0.10 = 10$ years, so lifetime value goes from $1,600 to $4,000. Rivals chasing those $4,000 customers may offer bigger discounts, raising acquisition cost and competing away part of the extra $2,400.

> [!question] 5. Spiral link: added value  
> The clinic's software and the rival's are equally good. What is the vendor's added value before the clinic signs, compared with after it is set up?

> [!check]- Answer & Why  
> Before signing, it is about zero: if the vendor walked away, the clinic would use the rival and lose nothing. After setup, the vendor's disappearance would force a $6,000 move, so about $6,000 of value would vanish with it. That raises the vendor's capture ceiling, which equals the $1,500 a year over 4 years found earlier.

### Retention Anchors

**Primitives**

- **Switching cost:** money, time, data and retraining needed to leave.
- **Lock-in:** staying with a seller you would not pick fresh.
- **Installed-base pricing power:** room to charge existing customers more.
- **Price ceiling:** $r + d + S/n$.

**Causal edges**

- Deeper use → higher $S$ → more room to raise price.
- Longer customer horizon → smaller $S/n$ → less room.
- Rival absorbs moving costs → $S$ falls → moat weakens.
- Valuable locked-in customers → fiercer fight for new ones → some profit given back.

**Refuted**

- A subscription does not by itself make leaving costly.
- Staying does not prove satisfaction.
