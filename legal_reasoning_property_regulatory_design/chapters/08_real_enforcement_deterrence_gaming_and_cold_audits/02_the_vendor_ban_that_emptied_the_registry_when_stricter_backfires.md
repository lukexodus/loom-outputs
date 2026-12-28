## The Vendor Ban That Emptied the Registry: When Stricter Backfires

### Advance Organizer

A rule's text sets what people are *told* to do. Their alternatives, and the enforcer's behaviour, shape what they *actually* do.

| Already established | Refresher | Added here |
| --- | --- | --- |
| Rules and standards | "Speed Limit 40" fixes the line in advance, while "Drive Reasonably" leaves it to later judgment. | A harsh bright line can push people away from it. |
| Regulatory tools | A regulator can mandate a design, price the harm, or require disclosure. | Each tool reaches only the conduct it covers and can observe. |
| Expected penalty | Deterrence compares the chance of being penalised times the penalty, $p \times F$, with the gain from violating. | "Comply or violate" is only two of the available choices. |

**Problem solved:** predicting when a tougher fine or standard raises compliance, and when it produces hiding, departure, weak enforcement, or less safety.

> [!question] Entry Prediction  
> A market district has 100 food stalls under a cheap permit rule. All are on the **registry** (the official list of permitted stalls). The council imposes costly new conditions, close to a ban, and multiplies the fine by five. The inspectors and their route stay the same.
>
> After the change, predict the direction of (a) registered stalls, (b) violations the inspectors can see, and (c) food-illness cases.

> [!check]- Answer & Why  
> All three directions depend on what vendors can do instead. In the model below, registrations fall, openly visible violations stay at zero, and illness **triples**. Vendors leave the places inspectors look. A clean inspection record then describes only those who remain visible.

### Intuition to Formalism

#### Concrete: one vendor, four choices

All figures are invented weekly amounts in pesos.

| Choice | What the vendor does | Earnings | Chance of fine per week |
| --- | --- | --- | --- |
| Comply | Registers and meets the conditions | 3,000 minus compliance cost $c$ | None |
| Violate openly | Stays on the main street without meeting them | 3,000 | 0.25 |
| Hide | Sells in a back alley without meeting them | 2,000 (fewer customers) | 0.05 |
| Leave | Sells cooked food from home by group chat, which the ordinance does not cover | 1,500 | None |

Two of these choices need names:

- **Evasion and concealment:** still doing the covered activity, breaking the rule, and dodging the penalty, for example by making the breach hard to see or prove.
- **Exit to unregulated substitutes:** switching to an activity or arrangement the rule does not reach. Exit itself breaks no rule.

#### Worked example: apply the tougher rule

**Step 1. Modest rule:** $c = 200$, fine $F = 1{,}200$.

- Comply: $3000 - 200 = 2800$
- Violate openly: $3000 - 0.25 \times 1200 = 2700$
- Hide: $2000 - 0.05 \times 1200 = 1940$
- Leave: $1500$

The vendor **complies**, because complying pays most.

**Step 2. Near-ban:** $c = 1{,}600$, $F = 6{,}000$.

- Comply: $3000 - 1600 = 1400$
- Violate openly: $3000 - 0.25 \times 6000 = 1500$
- Hide: $2000 - 0.05 \times 6000 = 1700$
- Leave: $1500$

The vendor **hides**. The fine successfully makes open violation less attractive, but it does not make compliance the best remaining choice.

**Step 3. Separate the two changes,** because "stricter" can mean a costlier standard, a bigger fine, or both.

| Best choice (payoff) | Fine 1,200 | Fine 6,000 |
| --- | --- | --- |
| **Cost 200** | Comply (2,800) | Comply (2,800) |
| **Cost 1,600** | Violate openly (2,700) | Hide (1,700) |

In this example, a bigger fine alone causes no backfire. The costly standard destroys compliance, and the bigger fine then turns open violation into concealment.

#### Representational: a district of 100 vendors

Vendors differ, so tally three groups under the near-ban.

| Group | How they differ from the vendor above | Number | Near-ban choice |
| --- | --- | --- | --- |
| Alley-capable | No difference | 50 | Hide (1,700) |
| Home cooks | Alley pays 1,500; home selling pays 2,200 | 30 | Leave (2,200) |
| Equipped stalls | Near-ban costs only 400; alley pays 1,000 | 20 | Comply (2,600) |

All 100 comply under the modest rule. Under the near-ban, only 20 stay registered.

<!-- tapestry-visual:start id=ch08.it02.v1 -->
![Two views of one market district. Under a modest permit rule, permitted stalls fill the main street along the inspector's route. Under a near-ban, few stalls remain there, while others operate in back alleys or from home windows.](Attachments/ch08_it02_v1.jpg)
*Same district, same inspector route: under the near-ban, much of the selling happens where the route does not reach. Stall counts are illustrative.*
<!-- tapestry-visual:end id=ch08.it02.v1 -->

**What the records show.** All 20 registered stalls pass inspection, so the main street looks fully compliant. Yet 50 vendors are violating, and at a 0.05 chance each they receive only $50 \times 0.05 = 2.5$ fines per week on average. Among the 70 still selling in ways the rule covers, only $20/70 \approx 29\%$ comply.

**What happens to safety.** Assume these illness cases per 100 vendors per week.

| Situation | Rate | Modest rule | Near-ban |
| --- | --- | --- | --- |
| Registered, modest conditions | 1 | 100 vendors: 1.0 case | none |
| Registered, stricter conditions | 0.5 | none | 20 vendors: 0.1 case |
| Alley, no inspection | 4 | none | 50 vendors: 2.0 cases |
| Home selling | 3 | none | 30 vendors: 0.9 case |
| **Total** |  | **1.0** | **3.0** |

The stricter standard halves risk at stalls that meet it, while total cases triple.

#### Abstract: the invariant rule

Let $B$ be open earnings, $H$ hidden earnings, $X$ substitute earnings, and $p_h$ the chance of a fine when hidden. Compliance is a best choice only if

$$
B - c \ge \max\left(B - pF,\; H - p_hF,\; X\right)
$$

**Compliance must beat the best escape, and defeating open violation is not enough.**

### First-Principles Mechanism & Misconceptions

#### Why a bigger fine can buy more hiding

Hiding lowers the chance of a fine from $p$ to $p_h$, so it saves $(p - p_h) \times F$. That saving **grows with the fine**. Here the saving is $0.20F$ and the cost of hiding is 1,000 in lost sales. Hiding beats open violation once $F > 5{,}000$.

#### Why the enforcer may hold back

**Reluctance to enforce harsh rules:** inspectors, claimants, judges, or juries apply a consequence less often when it seems out of proportion. Split the chance of a fine into two parts:

$$
p = s \times a
$$

Here $s$ is the chance of being seen, and $a$ is the chance the penalty is applied once seen.

Suppose inspectors will write only one ticket in five when the fine is 6,000, so $a = 0.2$. The expected fine for open violation is $0.25 \times 0.2 \times 6000 = 300$, the same as a 1,200 fine applied every time. The alley vendor now earns 2,700 openly, against 1,940 hiding, 1,500 leaving, and 1,400 complying. The result is **open flouting**.

A historical instance: Blackstone, writing on English criminal law in the 18th century, described juries undervaluing stolen goods to spare defendants from harsher punishment. He called it a kind of "pious perjury."

```mermaid
flowchart TD
    S["Stricter rule"] --> C["Complying costs more"]
    S --> F["Penalty is bigger"]
    F --> D["Open violation pays less"]
    D --> K["Some comply"]
    F --> H["Hiding saves more"]
    C --> H
    C --> X["Leaving the rule's reach looks better"]
    F --> R["Enforcers may hold back"]
    R --> O["Open violation persists"]
    C --> O
    H --> G["Records diverge from conduct"]
    X --> G
```

#### Misconception: "Stricter rules always raise compliance"

> [!question] Predict  
> The alley-capable vendor hides under the near-ban. The council raises the fine to 20,000, and inspectors apply it every time they catch someone. Does the vendor now comply?

> [!check]- Answer & Why  
> No. Complying still pays 1,400. Open violation pays $3000 - 5000 = -2000$, hiding pays $2000 - 1000 = 1000$, and leaving pays 1,500. The vendor **leaves**.

**Refute:** a bigger penalty only makes penalised choices worse. It cannot make compliance beat a substitute that carries no penalty. Here $c = 1{,}600$ exceeds $B - X = 1{,}500$, so **no fine of any size** makes this vendor comply.

**Repair:** ask four questions before predicting.

1. Does compliance still pay at least as much as leaving?
2. How costly is hiding, and how much does it lower the chance of a penalty?
3. Will enforcers actually apply the consequence?
4. Are the hidden or substitute activities more or less safe than before?

#### Boundary conditions

A stricter rule **can** raise compliance, when compliance remains affordable, hiding is costly or ineffective, substitutes are poor, and enforcers accept the penalty. Exit can also **improve** safety, if the substitute is safer than the original activity. The words on paper settle none of these facts.

#### Faded example: short-term room rental

> [!question] Complete the calculation  
> A new rule costs a host 1,500 per week to meet. Open listing earns 4,000, and the fine is 10,000, applied whenever a breach is caught.
>
| Choice | Given | Payoff |
| --- | --- | --- |
| Comply | Cost 1,500 | 2,500 |
| Violate openly | Chance of fine 0.20 | 2,000 |
| Hide (word of mouth) | Earns 3,000; chance 0.04 | ? |
| Leave (long-term tenant) | Earns 2,200 | ? |
>
> Find the choice. Then find the fine at which complying catches up with hiding.

> [!check]- Answer & Why  
> Hiding pays $3000 - 0.04 \times 10000 = 2600$ and leaving pays 2,200, so the host **hides**.
>
> Set $2500 = 3000 - 0.04F$, giving $F = 12{,}500$. Above that fine, complying wins. A bigger penalty can work here because complying (2,500) already beats leaving (2,200). This holds only if the larger fine does not make enforcers hold back.

### Contrasting Cases

| Case | Tough rule | Likely response | What can fall |
| --- | --- | --- | --- |
| **Lease clause** | Any unapproved occupant ends the lease and forfeits the whole deposit | Tenants hide occupants and may avoid reporting faulty wiring, since a repair visit exposes them. A court may refuse the forfeiture as a penalty, depending on the law and facts. | Landlord's knowledge and building safety |
| **Liability rule** | A bakery is strictly liable for any illness from donated bread | The bakery stops donating and discards leftovers (exit by cutting the activity). | Food reaching people who need it |
| **Land-use regulation** | Timber cutting is restricted once a protected bird nests on the land | Owners may cut trees before birds arrive, leaving the rule's reach. | Habitat |
| **Non-example: fire lane** | Higher fine for parking in a marked fire lane, with visible patrols | Drivers park elsewhere. A blocked lane is hard to hide, the alternative is itself compliance, and enforcers see the danger. | No backfire predicted |

The land case has real-world support: a 2003 study by Lueck and Michael found evidence of this preemptive cutting around red-cockaded woodpecker habitat in North Carolina.

It also shows why **property is not one indivisible right**. A use restriction limits one kind of use while the owner may keep the rights to exclude, transfer, and use the land in other ways. Those remaining rights shape the response.

**Discriminating feature:** strictness alone predicts nothing. Compare what becomes costlier with what remains available.

### Exit Check

> [!question] 1. Mechanism recall  
> Without looking back, explain how raising only the fine can cause someone to start hiding.

> [!check]- Answer & Why  
> Hiding lowers the chance of a fine, so it saves $(p - p_h) \times F$. A larger $F$ makes that saving larger. Once it exceeds what hiding costs, hiding beats open violation. It happens only if hiding also beats complying and leaving.

> [!question] 2. Discrimination  
> Classify each response.
>
> - (a) A contractor moves waste dumping to an unlit ravine at night.
> - (b) Rooftop bar owners switch to renting out event space, which the bar rule does not cover.
> - (c) An officer gives only warnings because the fine equals a month of a seller's income.
> - (d) A shop keeps blocking the sidewalk in plain view and pays each fine.

> [!check]- Answer & Why
>
> - (a) **Evasion and concealment:** the covered breach continues where it is harder to see.
> - (b) **Exit:** the owners move to an uncovered activity. Whether this defeats the rule's purpose depends on whether the harm moves with them.
> - (c) **Reluctance to enforce:** the chance of application $a$ falls.
> - (d) **Open violation:** nothing is hidden. The expected consequence is simply smaller than the gain.

> [!question] 3. Novel transfer  
> A rule on used cooking oil changes. Meeting it used to cost a diner 100 per week and now costs 900 (licensed hauler). The fine rises from 2,000 to 8,000. An open breach is fined with chance 0.30. Secretly pouring oil down the drain costs 200 in extra labour and is fined with chance 0.02. There is no substitute.
>
> Predict behaviour before and after, the effect on safety and records, and the hidden-dumping detection chance needed to restore compliance.

> [!check]- Answer & Why  
> Treat costs as negative payoffs.
>
| Choice | Before | After |
| --- | --- | --- |
| Comply | $-100$ | $-900$ |
| Violate openly | $-600$ | $-2400$ |
| Hide | $-240$ | $-360$ |
>
> The diner moves from **complying to hiding**. Oil enters drains, and fewer oil handovers are recorded even though the oil still exists. Few fines would not show that dumping is rare.
>
> To restore compliance, set $900 = 200 + 8000p_h$, giving $p_h = 0.0875$. The chance must be at least 8.75%. Lowering compliance cost to 360 or less would also work.

> [!question] 4. Spiral link: paper, action, and rule form  
> An official says: "The ban is written clearly and carries a 6,000 fine, so street vending has ended." Inspectors see a violator with chance 0.25 and ticket one in five of those seen. Evaluate the claim. Would replacing the ban with "keep food safe and passage clear" solve the problem?

> [!check]- Answer & Why  
> The claim confuses law on the books with law in action. The expected fine is $0.25 \times 0.2 \times 6000 = 300$, far below the face amount. Whether vending continues depends on gains and alternatives.
>
> A standard is not an automatic fix. It may lower compliance costs and fit different stalls better, but it is less predictable and gives inspectors more judgment. You still need the cost of meeting it, the available escapes, and how inspectors apply it.

### Retention Anchors

**Primitives**

- **Evasion and concealment:** break the rule while dodging detection or penalty.
- **Exit:** move outside the rule's reach.
- **Enforcement reluctance:** a harsh consequence is applied less often.

**Causal edges**

- Costlier compliance → escapes become more attractive.
- Bigger fine → open violation pays less and concealment saves more.
- Disproportionate consequence → possible reluctance → lower $p$.
- Hiding or exit → records can diverge from real conduct or harm.
- Riskier escapes → total safety can fall despite a safer written standard.

**Refuted**

- "Stricter always means more compliance."
- "Fewer recorded violations always means fewer violations."
- "The rule's text tells us its effect."
- "Property is a single indivisible right."

**One-line test:** *What is the best escape, will anyone enforce, and where does the harm go?*
