## Who Pays, Who Provides, Who Waits?

### Advance Organizer

You can already diagnose why a market for health care or insurance misbehaves. This unit turns that skill on whole national systems, so that a proposal like "switch to one national insurer" becomes a set of separate, testable choices.

Two refreshers:

- **Premium death spiral:** when insurance is voluntary and priced at the average, healthier people leave, the price rises, and more people leave.
- **Which market assumptions survive:** a normal market needs buyers who understand the product, can compare and can walk away, and health care often breaks several of these at once.

You will ask four questions of any system:

| Question | Plain meaning |
| --- | --- |
| **Who pays?** (funding, also called financing) | Where does the money come from? |
| **Who buys?** (purchasing) | Who holds the money and pays clinics and hospitals, and how? |
| **Who provides?** (provision) | Who owns and runs the clinics and hospitals? |
| **Who waits, or goes without?** (rationing) | How is limited care shared out? |

> [!question] Entry Prediction  
> A country guarantees every resident coverage for hospital care (this is called **universal coverage**). Which must be true?
>
> A. The government owns the hospitals.  
> B. Nobody there is ever refused or delayed care.  
> C. Neither has to be true.
>
> Commit to an answer and one reason.

> [!check]- Answer & Why  
> **C.** Coverage says who is guaranteed payment for care. It does not say who owns the building, so A does not follow. It also does not create extra surgeons or beds, so B does not follow. If you chose A or B, watch for the point where "paid for" gets separated from "owned" and from "available now."

### Intuition to Formalism (Concreteness Fading)

#### Concrete: three towns, one shortage

Each town has one surgical team that can do **100 knee operations a year**. Each year **150 people** want one.

- **Town Price** charges a fee high enough that only 100 people buy. The other 50 go without.
- **Town Queue** charges nothing and treats people in order of arrival. The other 50 wait.
- **Town Rule** charges nothing but operates only if pain and disability pass a written threshold. In this town 100 people pass. The other 50 are offered exercise therapy instead.

All three towns have the same shortage. They differ in **how it is decided** who gets the operation.

#### The queue is a stock

The waiting list is a **stock**, filled by new patients and drained by operations. If nobody leaves for other reasons:

| End of year | Arrivals so far | Operations so far | Still waiting |
| --- | --- | --- | --- |
| 1 | 150 | 100 | 50 |
| 2 | 300 | 200 | 100 |
| 3 | 450 | 300 | 150 |

Someone joining at the end of year 2 has 100 people ahead of them, so waits about one year. The wait keeps lengthening as long as arrivals exceed operations.

#### Representational: follow the money, then the patient

```mermaid
flowchart LR
    P["People"] -->|"Funding: tax, social insurance, private"| B["Purchaser: one or many, with a payment method"]
    B -->|"Pays"| V["Provider: public or private"]
    P -.->|"Out-of-pocket payment"| V
    V --> G{"Rationing: price, queue, rule"}
    G -->|"Passes"| C["Care now"]
    G -->|"Does not pass"| N["Later care or no care"]
```

#### Abstract: the invariant

> Funding, purchasing and provision can be **mixed in different ways**. Whatever the mix, when people want more care than can be supplied, **price, queue or rule** decides who gets it, usually in combination.

#### Choice 1: Who pays?

- **Tax financing:** general government revenue pays.
- **Social insurance:** compulsory contributions, usually a share of wages, go into funds set aside for health.
- **Private financing:** voluntary insurance premiums, plus money patients pay directly ("out of pocket").

| Funding | Predicted strength | Predicted pressure point |
| --- | --- | --- |
| Tax | Very wide risk pool, with no opting out of paying | Health competes with schools and roads in the government budget |
| Social insurance | Compulsory, with money earmarked for health | Unemployment or an ageing population shrinks the wage base; non-workers need another arrangement |
| Private | Choice; those who pay can often get care sooner | Sick or poorer people priced out; adverse selection and risk selection |

For any funding stream, ask two things: **Can you opt out?** And **what sets your payment:** income, health risk or a flat price? Real systems do not always fit one label. A law can require everyone to buy private insurance, for example.

#### Choice 2: Who provides?

**Public provision** means government owns and runs the facility. **Private provision** means someone else does, either non-profit or for-profit. This is a separate dial from funding:

|  | Public provider | Private provider |
| --- | --- | --- |
| **Tax or social insurance money** | Government hospital paid from taxes | Independent doctor billing a public insurer |
| **Private money** | Patient paying a fee at a government hospital | Patient paying a private clinic |

Public ownership gives government direct control over where capacity goes, but expansion depends on public budgets and management. Private providers may add capacity quickly where it pays well, and may neglect patients or places where it does not.

#### Choice 3: Who buys, and how?

The **purchaser** chooses a payment method you already know: fee-for-service, capitation, salary, global budget, bundled payment or pay-for-performance. Each carries its incentive whether the provider is public or private.

The purchaser may also be one or many. **Single-purchaser bargaining power** is the leverage a buyer gains when a seller has nowhere else to sell.

**Worked example.** A drug costs $20 per course to make. There are 100,000 patients, and a buyer offers $60.

|  | Ten insurers, 10,000 patients each | One national purchaser |
| --- | --- | --- |
| Sales lost if the maker refuses this buyer | 10% of patients | 100% of patients |
| Profit given up at $60 | $10{,}000 \times 40 = \$400{,}000$ | $100{,}000 \times 40 = \$4{,}000{,}000$ |
| Can the maker afford to hold out for more? | Often yes, since nine buyers remain | Much harder, since no buyer remains |

The buyers' side changes too. A small insurer that refuses a popular drug may lose members to a rival. A national purchaser's members have fewer places to go.

This leverage has **limits**. It weakens if the drug has no substitute and the public demands it. An offer below $20 drives the seller away. And a believable "no" means some patients may not get that drug.

Many insurers can also **bargain together**. In Germany, the sickness funds' federal association works with doctors' and hospital bodies on fee schedules. [commonwealthfund](https://www.commonwealthfund.org/taxonomy/term/7)

#### Choice 4: Who waits, or goes without?

**Rationing** means any method of sharing out limited care.

| Tool | What you see | Where to look for harm |
| --- | --- | --- |
| **Price** | Fees, deductibles, copayments, unaffordable premiums | People who never book, or who skip doses |
| **Queue** | Waiting lists, long booking delays | Conditions that worsen while waiting |
| **Rule** | Coverage lists, eligibility thresholds, required referrals or approvals | People who would benefit but fall just outside the rule |

#### Worked example: take a proposal apart

*"Taxes will pay. One national agency will pay private clinics per visit. Patients will pay nothing at the clinic."*

1. **Funding is tax.** People cannot opt out of paying, so a voluntary-insurance death spiral has no way to start.
2. **Provision is private.** Universal payment is being combined with private ownership.
3. **Purchasing is single-buyer, fee-for-service.** The agency can push down the price per visit. Clinics still earn more by delivering more visits.
4. **Price rationing is removed at the clinic.** People will seek more visits, both high-value and low-value. If clinic hours are limited, queues or rules must take over.

Now test the claim "bargaining will cut spending." Suppose the price falls from $50 to $40, while visits rise from 1,000,000 to 1,300,000:

$$
\$50 \times 1{,}000{,}000 = \$50 \text{ million} \qquad \$40 \times 1{,}300{,}000 = \$52 \text{ million}
$$

The price fell 20%, yet spending **rose 4%**. Bargaining acts on price; it does not by itself control volume.

#### Faded example: you finish it

*"One national fund, financed by wage contributions, replaces voluntary private insurance. Hospitals stay privately owned. Each gets a fixed yearly budget. Patients pay nothing."*

> [!question] Complete the analysis  
> Funding is social insurance and provision is private. Now state (a) the purchasing arrangement, (b) the likeliest rationing tool, and (c) one strength and one pressure point.

> [!check]- Answer & Why  
> **(a)** A single purchaser using global budgets.  
> **(b)** Queue, probably with some rules. Price is gone, and a hospital with a fixed budget gains no extra money from treating one more patient.  
> **(c)** A strength is firm control of total hospital spending, because the total is set in advance. A pressure point is waiting lists if budgets lag behind need, or pressure on hospitals to avoid costly patients. Private ownership alone does not prevent queues, because the payment method limits the reward for doing more.

### First-Principles Mechanism & Misconceptions

#### Why something always rations

Staff hours, beds and money are limited. Lowering the price at the clinic raises the amount of care people seek. Adding capacity helps and can shorten queues a great deal, but shorter waits may then draw in more patients. This is a balancing loop.

Rationing is **not automatically harmful**. Refusing a scan that cannot help differs greatly from delaying an operation that can.

Why not let price do all the work, as in a shop? It can work reasonably for cheap, predictable items you understand, such as a familiar pain reliever. It works badly when need is urgent, the seller knows far more than the buyer, or one provider dominates. Adding insurance helps with large bills, but brings third-party payment, moral hazard and adverse selection.

#### Misconception 1: "Universal coverage requires government-run hospitals"

> [!question] Predict  
> Germany covers essentially its whole population. Do you expect government to run both the insurance and all the hospitals?

> [!check]- Answer & Why  
> **No.** Its statutory (legally required) insurance runs through nongovernmental funds called sickness funds, financed by compulsory wage contributions shared by employers and workers. Some people instead hold private insurance, where premiums depend on age and health risk rather than income. Hospitals include both public and private ones. [www.commonwealthfund.org +2](https://www.commonwealthfund.org/countries/germany/)

**Refute:** Canada is another counterexample, with a public single payer and mostly private delivery. [health.ucdavis.edu](https://health.ucdavis.edu/media-resources/chpr/documents/pdfs/Comparing-Health-Systems-Across-North-America-041223.pdf)

**Repair:** Universal coverage depends on rules and money that leave nobody out. Ownership is a different choice.

#### Misconception 2: "Only market-based systems ration care"

> [!question] Predict  
> England's National Health Service (NHS) is mainly tax-funded and mostly free when used. Does it ration?

> [!check]- Answer & Why  
> **Yes, visibly by queue.** At the end of October 2026 there were 7.4 million cases waiting to start treatment. These are cases, not people, since one person can have more than one. 65.8% had waited up to 18 weeks, against a standard of 92%. [england](https://www.england.nhs.uk/statistics/wp-content/uploads/sites/2/2026/12/Oct26-RTT-SPN-Publication-PDF-397K-OxlPCI.pdf)

**Refute:** A zero price removes one rationing tool and leaves the others. Rules appear too. In Germany, a national joint committee helps turn legal criteria into the package of covered benefits. [wikipedia](https://wikipedia.com/wiki/German_health_care)

**Repair:** Ask "**Which tool rations, and who bears it?**"

Price rationing can be harder to see, because someone who never books appears on no waiting list. In a May 2026 US survey, 28% of adults reported skipping or postponing needed care in the past year because of cost, and 62% of uninsured adults did. These are self-reports and measure something different from the NHS count, so do not compare the percentages directly. [kff](https://www.kff.org/health-costs/americans-challenges-with-health-care-costs/)

### Contrasting Cases

These are simplified sketches of each system's main route.

| System | Who pays | Who buys | Who provides | Rationing to watch | Pressure point |
| --- | --- | --- | --- | --- | --- |
| **England** | Mainly tax | Public health service | Mostly public hospitals; general practices mostly private | Queue and rule | Waiting times |
| **Canada** (doctor and hospital care) | Mainly tax | One public plan per province or territory | Largely private doctors; many non-profit hospitals | Queue and rule | Access delays; many other services sit outside the core plan |
| **Germany** | Mostly social insurance | Many sickness funds, often bargaining jointly | Public and private | Rule, some price | Cost growth against a wage-based income |
| **United States** | A mix of all three | Many private and public buyers | Mostly private, some public (such as veterans' hospitals) | Price and rule | Affordability and gaps in coverage |

Canada shows the limit of single-purchaser power. Provinces have leverage over doctors, but they must negotiate changes to payment rather than impose them. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/3142339/)

**Non-example.** A government builds a new hospital and charges every patient the full fee. This is public **provision**, but it is neither tax financing of care nor universal coverage. A patient who cannot pay is still rationed by price. (Taxes may have paid for the building, but not for the patient's treatment.)

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can a single purchaser often get a lower price? Name one condition that weakens this.

> [!check]- Answer & Why  
> Refusing its offer means losing the whole market, so the seller has much less ability to hold out. The leverage weakens when the purchaser cannot believably say no, for example to an essential drug with no substitute. A price below what the seller will accept also ends supply.

> [!question] 2. Discrimination  
> Label each as funding, purchasing, provision or rationing.  
> (a) A city takes over a private hospital.  
> (b) An insurer switches clinics from per-visit fees to capitation.  
> (c) A wage contribution replaces a general tax.  
> (d) A scan is covered only after six weeks of back pain without warning signs.

> [!check]- Answer & Why  
> **(a) Provision:** ownership changes. **(b) Purchasing:** the method of paying providers changes. **(c) Funding:** the source of money changes. **(d) Rationing by rule:** a written condition decides access. This may well filter out low-value scans. None of these changes automatically implies the others.

> [!question] 3. Novel transfer  
> A clinic network receives 440 referrals a month, treats 400, and has 1,200 people waiting. A proposal raises treatment to 480 a month.  
> How long until the list clears if referrals stay the same? What could upset that estimate?

> [!check]- Answer & Why  
> The list now grows by $440 - 400 = 40$ a month. With the proposal it shrinks by $480 - 440 = 40$ a month, so clearing it takes $1{,}200 \div 40 = 30$ months.  
> Shorter waits may encourage more referrals. If referrals rise to 480, the list stops shrinking. Staff shortages could also stop capacity reaching 480. The estimate depends on a constant inflow, which you should not assume without evidence.

> [!question] 4. Spiral link  
> A country replaces compulsory wage contributions with **voluntary** private insurance, sold to everyone at one average price. Public hospitals stay public. What do you predict, and what could counter it?

> [!check]- Answer & Why  
> Healthier people are likelier to leave because the price exceeds their expected cost. The remaining pool is sicker, the premium rises, and more people leave: a premium death spiral. Public hospital ownership does nothing to stop it, because the fault is in **funding**. Countermeasures include a mandate and subsidies. With competing insurers, risk adjustment (moving money toward insurers with sicker members) also reduces the reward for avoiding them.

### Retention Anchors

**Primitives**

- Four questions: who pays, who buys, who provides, who waits or goes without.
- Funding: tax, social insurance, private.
- Provision: public or private.
- Rationing: price, queue, rule.

**Causal edges**

- Voluntary cover at an average price → healthier people leave → premiums rise.
- One purchaser → seller has fewer alternatives → stronger downward pressure on price.
- Lower price per service → lower total spending **only if volume does not rise enough to offset it**.
- Less price rationing with fixed capacity → more reliance on queues or rules.
- Arrivals above treatment capacity → waiting list grows.

**Refuted misconceptions**

- "Universal coverage needs government hospitals." Coverage and ownership are separate choices.
- "Only markets ration." Every system uses some mix of price, queue and rule.
- "Health care is an ordinary shop." Urgency, unequal information and insurance change how buyers and sellers behave.
