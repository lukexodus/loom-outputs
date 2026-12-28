## One Firm Becomes Three: Gaming Thresholds and Metrics

### Advance Organizer

**Where you are.** You know that a rule on paper differs from a rule in action, and that a violation is deterred only when the chance of being caught times the penalty ($p \times F$) is large enough compared with the gain. This unit covers a harder case: someone avoids the rule's burden **without breaking it at all**.

**Three things to carry in:**

- **"No Vehicles in the Park":** a rule's words and its purpose can come apart, leaving a loophole.
- **The delivery clause:** ask who gains from the second reading, then expect them to use it.
- **Filter, smoke cap, or label:** what a rule chooses to require or measure shapes how people respond.

**Problem solved.** Given a rule with a cut-off or a score, you will find the cheapest way around it, redesign it, and predict the next way around.

> [!question] Entry Prediction  
> A city rule says: *any business with 20 or more workers must employ a safety officer.* The officer costs $30,000 a year. Rosa's cleaning company has 27 workers. Splitting it into three companies of 9 would cost $8,000 a year in extra paperwork and insurance. Assume the city has no other rule about splitting.
>
> What will a money-minded Rosa do? If the city then doubles the fine for having no officer, what changes?

> [!check]- Answer & Why  
> She splits, saving $30{,}000 - 8{,}000 = 22{,}000$ dollars a year.
>
> **Doubling the fine changes nothing.** Each new company has 9 workers, so none owes an officer and none can be fined. A bigger penalty affects people who would otherwise *violate* the rule. Rosa has arranged not to be covered by it.

### Concrete-to-Abstract Model

#### Case 1: The cut-off

The city cares about **workers facing danger**. Its rule checks something easier: **the number of workers in one business**. Rosa can change that number while the same 27 people clean the same buildings with the same chemicals.

This is **threshold gaming**: arranging your affairs around a cut-off (the *threshold*) so the rule does not switch on. It has two common forms.

| Form | Move | Rosa's version |
| --- | --- | --- |
| **Splitting** | Cut one unit into several small ones | Three companies of 9 |
| **Bunching** | Stop growing just short of the line | Stay at 19 and turn work away |

Bunching follows from a marginal comparison. Suppose a business has 19 workers and a 20th would add $12,000 of profit a year. Hiring that person also triggers a $30,000 officer, so the business loses $18,000 by hiring. A sudden jump in cost like this is called a **cliff**. Economists have documented French firms clustering at 49 employees, just below a point where extra duties begin.

#### Case 2: The score

A landlord pays a property manager a $2,000 monthly bonus if repair requests ("tickets") are closed within 48 hours on average. The landlord wants **tenants' problems fixed fast**. The contract measures **how long a ticket stays open**. A manager can close a ticket before the leak is fixed, then open a new one.

This is **metric gaming**: raising a score without improving the thing the score stands for. **Goodhart's law**, named for the economist Charles Goodhart, is the general warning: once a measure carries rewards or penalties, it tends to stop measuring well, because people start working on the number itself.

#### Case 3: The label

A city charges a 4% tax on any **sale** of land. A buyer and owner of a $2,000,000 lot want to avoid the $80,000 tax. They sign a **99-year lease**, paid entirely up front. The "tenant" may use the land, build on it, earn income from it and pass the lease on.

This works because property is **not one indivisible thing**. It is a bundle of rights that can be handed over separately. Here nearly all the valuable rights move, while the formal ownership (*title*) stays put.

This is **regulatory arbitrage**: getting practically the same result through a form, category or place that carries lighter rules. ("Arbitrage" means profiting from a difference, here a difference between two sets of rules.)

#### The shared structure

```mermaid
flowchart TD
    A["Purpose: what the rule cares about"] --> B["Stand-in: what the rule checks<br/>(headcount, score, label)"]
    B --> C{"Which option is cheapest<br/>for the regulated party?"}
    C --> D["Comply"]
    C --> E["Game: meet the words,<br/>defeat the purpose"]
    C --> F["Evade: break the words<br/>and hide it"]
    E --> G["Counter-design:<br/>change what is checked"]
    F --> H["Enforcement:<br/>chance caught times penalty"]
    G --> B
    H --> C
```

**The invariant (what stays true across all three):** a rule acts on its stand-in, not directly on its purpose. Wherever you can change the stand-in more cheaply than you can serve the purpose, expect gaming.

Counting only expected money, a route around the rule pays when:

$$
\text{cost of route} + p \times F < \text{cost of complying}
$$

For a lawful route there is nothing to be caught for, so the $p \times F$ part is zero.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: patching Rosa's split

Use four moves: **(1)** name the purpose and the stand-in, **(2)** find the cheapest route, **(3)** propose a counter-design, **(4)** predict the next route.

**Move 1.** Purpose: protect groups of workers large enough to justify an officer. Stand-in: headcount per business. *Why start here: the gap between these two is where to search.*

**Move 2.** Splitting costs $8,000, compared with $30,000 to comply. *Why compare: a workaround matters only if it is worth using.*

**Move 3.** Patch: "Add together the workers of all businesses with the same majority owner." Rosa now counts 27 again. *Why this patch: it attacks the exact step she took.*

**Move 4.** Rosa puts two companies in her relatives' names but still runs all three crews. Paying the relatives and lawyers raises the yearly route cost to $18,000. That is still below $30,000, so she does it. *Why this route: the patch checks ownership, so she changes ownership on paper and keeps control.*

**Patch again:** "Count every worker whose schedule and tasks one person directs, whoever owns the business." Rosa's arrangement now breaks the rule, so it survives only if hidden. Suppose the fine is $60,000. The break-even chance of being caught is:

$$
18{,}000 + p \times 60{,}000 = 30{,}000 \quad\Rightarrow\quad p = 0.2
$$

| Chance of being caught | Expected cost of hiding | What a money-minded Rosa does |
| --- | --- | --- |
| 0.1 | $24,000 | Hides the arrangement |
| 0.3 | $36,000 | Complies, or looks for another route |

The better text matters only as far as someone can find out who really gives the orders. **Law is not just words on paper.**

The patch also has a cost. "Directs" is an open-ended standard: it fits more disguises but is harder to predict. It may sweep in honest businesses, such as independent shop owners whose schedules are largely set by a parent brand.

**Predict once more.** Rosa could keep 19 workers on about 57 hours a week each to cover the work of 27 people at 40 hours. At $15 an hour with overtime paid at time-and-a-half, the *extra* half-rate alone is roughly $125,000 a year. She will not do it. Test every imagined workaround against its cost. A cheaper route might be to hand whole contracts to a truly independent cleaning firm.

#### Faded example: the repair bonus

A month has 10 repairs. Eight take 24 hours each. Two take 240 hours each.

- **Move 1 (given).** Purpose: fast real repairs. Stand-in: average time a ticket is open.
- **Honest score (given).** $(8 \times 24 + 2 \times 240) / 10 = 67.2$ hours, so no bonus.

> [!question] Your turn  
> **Move 2:** The manager closes each slow job's ticket every 24 hours and opens a fresh one. What is the new average, and do tenants wait less?
>
> **Move 3:** Write a counter-design in one or two sentences.
>
> **Move 4:** Predict the next workaround.

> [!check]- Answer & Why  
> **Move 2:** Each 240-hour job becomes 10 tickets of 24 hours. There are now $8 + 20 = 28$ tickets covering 672 total hours, so the average is **24 hours**. The bonus is paid and no tenant waits one hour less. *Why it works:* the score divides by the number of tickets, which the manager controls.
>
> **Move 3 (one good answer):** "Time runs from the tenant's first report until the tenant confirms the problem is fixed. A repeat report of the same problem counts as the same ticket." *Why:* it moves the start and end points out of the manager's sole control.
>
> **Move 4 (examples):** logging phone complaints late, labeling a repeat leak a "new problem," or pressing tenants to confirm early. *Why:* each attacks a part of the new measure: the start time, the meaning of "same problem," or the confirmation.

#### Misconception repair: "Close the loophole and the gaming ends"

A patch removes **a route**. It does not remove the **reason** to look for one.

| Rule | Route that follows |
| --- | --- |
| Tax on sales | 99-year lease |
| Also tax leases over 30 years | 29-year lease with renewals promised |
| Also count promised renewals | Put the land in a company, then sell the company |

The opposite conclusion, "patching is useless," is also wrong. A route stops being used once its total expected cost is at least the cost of complying. Good design aims to make the remaining routes **expensive, difficult or harmless**, not to imagine every one of them away.

**Stricter is not automatically better.** If the required officer cost $50,000 instead of $30,000, avoiding the rule would be worth more, and routes costing between those figures would newly pay. A stricter rule can therefore produce *less* compliance.

**Different patches fix different moves.** Replacing the cliff with a gradual duty, say $1,500 of officer time for each worker above 19, makes the 20th hire worthwhile again ($12,000 gained for $1,500 spent). It does not stop splitting: Rosa would owe $8 \times 1{,}500 = 12{,}000$, still more than the $8,000 cost of splitting.

The same habit applies to pollution rules:

| Rule type | Possible route |
| --- | --- |
| Require a filter | Install it and rarely switch it on |
| Cap smoke *concentration* | Pump in clean air to dilute the same pollution |
| Require a label | Print the true warning where few will read it |

Whether the second and third routes are lawful depends on the exact wording. Read the rule before calling a move gaming or a violation.

### Exit Check (Production & Transfer)

> [!question] Part A: Explain the cause  
> A friend says, "The agency just needs one well-written amendment, and the problem is solved." In three or four sentences, explain what is wrong, and state when a patch *does* stop a particular route.

> [!check]- Answer & Why  
> A strong answer has this chain: the rule checks a stand-in, not its purpose itself. An amendment changes the stand-in, but the regulated party still gains by avoiding the burden. It will therefore compare the remaining routes with complying. A patch stops a route when that route's cost, plus the expected penalty if it is now a violation, is at least the cost of complying.
>
> *Why the last step matters:* without it you might think every patch fails. Some routes really do become not worth using.

> [!question] Part B: A new case  
> A regulation says: *a landowner who divides a parcel into 5 or more lots must build a $90,000 drainage pond.* A developer wants 8 lots. She creates 4 lots and one large leftover piece, transfers the leftover to a second company she owns, and that company divides it into 4. The extra steps cost $15,000. Neighbors downhill get the same runoff as from 8 lots.
>
> 1. Name the move and compute her saving.
> 2. Would doubling the fine for failing to build a pond help?
> 3. Draft a counter-design.
> 4. Predict the next workaround, and say what would limit it.

> [!check]- Answer & Why
>
> 1. **Threshold gaming by splitting.** She saves $90{,}000 - 15{,}000 = 75{,}000$ dollars. The rule counts lots per division by one owner, while its purpose concerns total runoff.
> 2. **Not on these facts.** Neither division creates 5 lots, so there is no violation to fine.
> 3. One option: "Count all lots created from the same original parcel within 10 years, whoever owns the pieces." This follows the land, where the runoff comes from, instead of the owner's name.
> 4. Possible routes include:
>    - **Waiting more than 10 years** for the second division. The cost of delay limits this.
>    - **Arbitrage:** building 8 homes on 4 lots, or granting long leases over portions without creating legal "lots."
>    - **Bunching:** stopping at 4 lots, so fewer homes get built.
>
> A further design could base the duty on added hard surface, such as roofs and paving, scaled gradually. *Why this is closer to the purpose:* that surface drives runoff more directly than a lot count. It could still be gamed by disputing measurements or choosing materials that pass the legal definition without draining well, and measuring it costs more.
>
> Other designs can earn full credit if they name what is checked, close the route used, and give a believable next route.

### Retention Anchors

**Core primitives**

- **Threshold gaming:** split or bunch to stay on the cheap side of a line.
- **Metric gaming (Goodhart's law):** improve the score without improving the goal.
- **Regulatory arbitrage:** same practical result, lighter-ruled form, category or place.

**Causal edges**

- Rule checks a stand-in → gap from purpose → someone who benefits searches the gap.
- Route cost below compliance cost → the route gets used.
- Patch → old route closes → remaining routes are compared again.
- Heavier compliance burden → bigger reward for avoiding it.

**Boundary conditions**

- Gaming meets the words. If it breaks the words and is hidden, it is evasion, and $p \times F$ matters.
- Not every behavior change is gaming. Cutting real pollution to get under a cap is what the rule wants.
- Not every possible route is used. Compare its cost first.
- A tighter or vaguer rule may catch honest parties or be harder to predict.

**Four-move habit:** *What is checked? What is the cheapest route? What patch blocks it? What comes next?*
