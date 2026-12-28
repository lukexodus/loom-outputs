## Warning, Fine, Shutdown: The Enforcement Ladder

### Advance Organizer

You already have the basic deterrence test: compare the chance of being penalized times the penalty ($p \times F$) with the gain from breaking the rule.

- **ch08.it02 refresher:** a harsh vendor ban can push sellers out of sight, leaving the regulator with less control.
- **ch08.it04 refresher:** an enforcer with few inspectors has to choose where to look.

Those questions concern one penalty or one round of inspections. This unit asks **what should happen the second and third time the same firm is caught.**

*Teaching defaults: all businesses and numbers below are invented, amounts are in dollars, and the rules belong to no particular country.*

> [!question] Entry Prediction  
> Restaurants must clean their grease traps (tanks that catch cooking fat before it enters the drain).
>
> - **City A:** any violation means a two-week shutdown.
> - **City B:** first violation gets a warning, the second a fine, the third a shutdown.
>
> After a year, which city has cleaner traps? Name the one fact you would most want to know.

> [!check]- Answer & Why  
> **It depends on how often each penalty is actually imposed.** If City A really shuts down every kitchen it catches, as often as City B catches them, A's threat is very strong. If City A's inspectors hesitate to close a shop over one dirty trap, its penalty exists mostly on paper, and B may do much better.
>
> City B also has a weakness: a firm can treat the warning as one free violation.

### Intuition to Formalism

#### Concrete: three owners, one rule

Skipping the monthly cleaning saves money. An inspector catches a skipped month with probability 0.25 (1 in 4).

- **Rosa** forgets. Once told, she fixes the problem.
- **Vic** calculates. Skipping saves him $200 a month.
- **Big Grill** also calculates, but skipping saves it $600 a month.

City B's ladder has three **rungs** (steps):

1. A written warning, costing $0.
2. A $1,500 fine.
3. A two-week shutdown, costing $12,000 in lost profit.

After 12 months with no detected violation, the record **resets** to clean.

#### Representational: the ladder

```mermaid
flowchart TD
    C["Clean record"] -->|"caught once"| W["Rung 1: warning, $0"]
    W -->|"caught again"| F["Rung 2: fine, $1,500"]
    F -->|"caught again"| S["Rung 3: shutdown, $12,000 lost"]
    W -->|"12 clean months"| C
    F -->|"12 clean months"| C
    C -->|"serious or deliberate harm"| S
```

The bottom arrow of this rule (drawn from "Clean record" to Rung 3) matters: a ladder can allow skipping rungs. Dumping a tank of grease into a river on purpose need not earn a polite letter.

#### Worked example: Vic reads the ladder

**Step 1: Price the first rung.** On a clean record, the immediate penalty is $0.25 \times 0 = 0$. Skipping saves $200, so Vic skips.

**Step 2: Price the second rung.** After the warning, the expected fine for skipping a month is $0.25 \times 1{,}500 = 375$. That exceeds $200, so Vic now cleans.

**Step 3: Look past this month.** After 12 clean months his record resets, and the free rung returns.

**Step 4: Total the cycle.** With a 1-in-4 chance each month, it takes 4 months on average to be caught. Treating that average as a fixed schedule, Vic skips for 4 months, then cleans for 12.

$$
\frac{4}{4+12} = 25\%
$$

He breaks the rule a quarter of the time, saves $4 \times 200 = 800$ dollars per cycle, and pays no fine. **The lenient first rung and the reset together create the opening.** This meets the words of the ladder while defeating its purpose.

> [!question] Faded Step  
> Change one rule: the record now resets only after **36** clean months. What share of months does Vic skip? What might this cost Rosa?

> [!check]- Answer & Why  
> $4 / (4+36) = 10\%$. The free rung returns less often, so Vic gains less from it.
>
> The cost: Rosa's one honest mistake now follows her for three years. A patch aimed at Vic also lands on people who were never gaming the rule.

#### Abstract: the rule

**Escalating enforcement** (also called **responsive enforcement**) means the response depends on how the regulated party behaves: start mild, move up if violations continue or are serious, and move back down after real compliance.

[Confirmed] Ian Ayres and John Braithwaite's 1992 book *Responsive Regulation* is the standard source. Their "enforcement pyramid" runs from warning letters through civil and criminal sanctions up to license revocation (taking away permission to operate). The wide base of the pyramid shows that most cases should be handled at the mild levels. [austlii](https://www.austlii.edu.au/au/journals/MelbULawRw/2009/31.html)[law.ucalgary.ca](https://law.ucalgary.ca/sites/default/files/teams/2/2002-annotated-bibliographies.pdf)

A staged ladder deters a calculating firm when:

1. **Some reachable rung** has $p \times F$ greater than the gain.
2. The firm **believes** the enforcer will really climb to it.
3. Restarting at the bottom is **not cheap or easy**.

### First-Principles Mechanism & Misconceptions

#### Why the top rung matters even if rarely used

Look at Big Grill, which saves $600 per skipped month. At rung 2 the expected fine is only $375, so it pays the fine as a price of doing business. It stops only at rung 3, where the expected loss is $0.25 \times 12{,}000 = 3{,}000$.

Remove the shutdown and the ladder ends at a fee Big Grill is happy to pay. A warning carries weight because something heavier stands behind it.

#### Marginal deterrence

**Marginal deterrence** is the extra reason *not to do something worse* once a person is already breaking, or about to break, a rule. It depends on the penalty rising **faster than the gain** from the worse act.

A hauler can illegally dump up to 10 barrels of waste, saving $100 per barrel. The chance of being caught is 0.25.

| Barrels dumped | Saving | Expected penalty: flat $12,000 | Expected penalty: $600 per barrel |
| --- | --- | --- | --- |
| 0 | $0 | $0 | $0 |
| 1 | $100 | $3,000 | $150 |
| 10 | $1,000 | $3,000 | $1,500 |

Under the flat penalty, going from 1 barrel to 10 saves $900 more and adds **$0** of expected penalty. A hauler who has already dumped one has no legal-penalty reason to stop. Under the per-barrel fine, each extra barrel saves $100 and risks an expected $150, so stopping pays.

Notice what the flat penalty does better: it threatens the *first* barrel far more heavily. It loses the ability to discourage the second through the tenth.

[Confirmed] George Stigler set out this logic in 1970: if a thief loses a hand for stealing five dollars, he may as well steal five thousand. [nber](https://www.nber.org/chapters/c3626.pdf)

#### Legitimacy and voluntary compliance

**Legitimacy** means people regard an authority and its process as fair and entitled to be obeyed. **Voluntary compliance** is following a rule even when a penalty calculation alone would not make you.

Rosa is more likely to cooperate if the inspector explains the fault, lets her respond, treats her like the shop next door, and gives her a chance to fix it. If her first slip closes the shop, she may instead hide records, fight every finding, or stop reporting her own problems.

Legitimacy also suffers when an enforcer is too soft. If Rosa watches Vic collect warning after warning, careful cleaning starts to look foolish.

[Confirmed] Tom Tyler's research found that compliance rests partly on judgments of fair procedure, not mainly on fear of punishment or hope of reward. [Unverified] How large that effect is for businesses like these is not something the sources checked for this unit settle. Do not assume fairness can replace inspection. [everand](https://www.everand.com/book/577490708/Why-People-Obey-the-Law)

#### Misconception: "The harshest penalty for every violation gives the most deterrence"

> [!question] Predict  
> City A makes shutdown the only penalty. Because inspectors, appeal boards, and officials balk at closing shops for dirty traps, a shutdown is actually imposed for only 1 skipped month in 100. Does Vic clean?

> [!check]- Answer & Why  
> **No.** The expected loss is $0.01 \times 12{,}000 = 120$, less than his $200 saving. City B's second rung carries $0.25 \times 1{,}500 = 375$. The smaller penalty, applied often, deters him more.

**Refute.** A penalty's size on paper is only $F$. What reaches Vic is $F$ combined with the chance it is really imposed.

**Repair.** Severe penalties can deter powerfully. City A's shutdown would still stop Vic if imposed for more than $200 / 12{,}000$, about 1.7% of skipped months. The harshest penalty fails when harshness:

- lowers the chance anyone imposes it,
- leaves nothing heavier to threaten for worse conduct,
- encourages hiding or leaving the registered system, or
- makes the authority look unfair.

So "gentler is always better" is also wrong.

#### Predicted behavior

| Owner | City B ladder, 12-month reset | City A, shutdown imposed 1 time in 100 |
| --- | --- | --- |
| Rosa | Fixes the fault after the warning | May get no correction for a long time |
| Vic | Skips about 4 months in 16 | Skips every month |
| Big Grill | Skips on rungs 1 and 2, about 8 months in 20 | Skips every month |

These are predictions from a simple money model, not claims about how every owner behaves. [Confirmed] Real agencies also may not climb the ladder as designed: a study of Australia's corporate regulator found its decisions about civil penalties differed from what responsive regulation suggests. [austlii](https://www.austlii.edu.au/au/journals/MelbULawRw/2009/31.html)

### Contrasting Cases

#### Two ladders and two impostors

| Case | What happens | Ladder? | Who can exploit it? |
| --- | --- | --- | --- |
| **Food agency** | Warning, fine, shutdown | Yes | Owners who reset or restart their record |
| **Blocked right of way** | Demand letter, court stop order, heavier court penalties for ignoring the order | Yes, climbed by a private claimant | A blocker who knows each step costs the claimant time and money |
| **Instant revocation** | Every fault loses the permit | No, only one severe step | A firm that expects officials not to impose it |
| **Endless warnings** | Every fault gets another letter | No, nothing escalates | Any firm that gains from breaking the rule |

In the right-of-way case, one neighbor owns the land while another holds an easement to cross it. Ownership is not one all-or-nothing right: the owner keeps many rights but has no right to block the permitted passage. Likewise, a shutdown can halt the right to run a business in a building without taking away ownership of the building.

#### Faded example: a lease clause

A tenant saves $90 a month by skipping required air-conditioner service. Checks detect a skipped month with probability $1/3$. The lease says:

> First breach: written notice. Second breach: $120 fee. Third breach: the lease ends. Notices expire after six months without a breach.

Ending the lease would cost the tenant $3,000.

> [!question] Complete the analysis  
> Rung 1 is done for you: the expected charge is $\frac13 \times 0 = 0$, so skipping pays.
>
> 1. Does the tenant stop at rung 2?
> 2. At rung 3?
> 3. Using average detection times, how many months in a full cycle involve skipping?
> 4. "Without a breach" could be read two ways. What are they?

> [!check]- Answer & Why
>
> 1. **No.** The expected fee is $\frac13 \times 120 = 40$, less than $90.
> 2. **Yes.** The expected loss is $\frac13 \times 3{,}000 = 1{,}000$.
> 3. About 3 months to the first detection, 3 more to the second, then 6 clean months: **6 months in 12**. The tenant saves $540, pays $120, and keeps $420.
> 4. It could mean without **any** breach, or without any **detected and noticed** breach. Under the first, a hidden skip stops the notices from expiring, though the landlord must prove it. Say which one you intend.
>
> Raising the fee above $270 would make rung 2 deter in this model, because $\frac13 \times 270 = 90$. A court might still limit a fee that works as an excessive penalty.

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can a ladder with mostly mild responses still deter a firm that only counts money? Give two conditions.

> [!check]- Answer & Why  
> A heavier rung must be reachable with $p \times F$ above the firm's gain, and the firm must believe the enforcer will use it. Also, getting back to the mild rung must not be so easy that repeated violation pays. Mild steps alone do not supply the threat.

> [!question] 2. Discrimination  
> Which rule preserves marginal deterrence for speeding: (a) every speeding offense loses the license; (b) the penalty rises steeply with each band of extra speed?

> [!check]- Answer & Why  
> **(b).** A driver already speeding still faces an added cost for going faster. Under (a), the legal penalty is the same after the first unit over the limit. For (b) to work, the added expected penalty must outweigh the added benefit.

> [!question] 3. Novel transfer  
> A transport agency holds public comment on a proposed rule: a flat $2,000 fine for any overloaded truck. Carriers save $40 per extra ton per trip, can add up to 10 tons, and are caught on 1 trip in 10.
>
> Predict the load. Then propose a repair, and identify who could exploit a new "warning first, per truck" rule.

> [!check]- Answer & Why  
> The expected fine is $200. One extra ton saves $40, so it does not pay. Ten extra tons save $400, so it does. A carrier choosing by money **loads all 10 tons or none**, and here chooses 10.
>
> A fine of more than $400 per extra ton makes each ton cost more in expectation than it saves. For example, $500 gives an expected $50 against a $40 gain.
>
> A warning for each truck gives a 40-truck company up to 40 free warnings. Attach the record to the company, and watch for owners who reopen under a new name. Checking ownership adds enforcement work.

> [!question] 4. Spiral link  
> How does **Risk the Ticket or Pay the Garage** connect to the barrel table? How does **The Vendor Ban That Emptied the Registry** warn against City A?

> [!check]- Answer & Why  
> Both the parking choice and the barrel choice compare what one more step gains with what it adds in expected cost. A penalty that adds nothing for the next step gives no penalty-based reason to stop there.
>
> The vendor ban shows that harshness can change more than the price of breaking a rule. People may leave the registry or hide, so the authority sees less and can enforce less. City A risks the same pattern.

### Retention Anchors

**Primitives**

- **Escalating enforcement:** the response rises with continued or serious violation and falls after compliance.
- **Marginal deterrence:** doing something worse must cost enough extra.
- **Legitimacy:** perceived fairness can support compliance, alongside inspection and penalties.

**Causal edges**

- Believable top rung → the lower rungs carry more weight.
- Free first rung + quick reset → repeated exploitation.
- Flat maximum → no added penalty for doing more.
- Harshness that officials will not impose → lower real $p$.
- Endless leniency → cheating pays and compliant firms may lose trust.

**Refuted misconceptions**

- "The harshest penalty always deters most." Check whether it is imposed and whether worse conduct costs more.
- "A warning ladder is automatically smart." Without escalation and a sound reset rule, it can become a schedule of free violations.
- "The written penalty is the law's whole effect." Behavior depends on detection, follow-through, and how people respond.
