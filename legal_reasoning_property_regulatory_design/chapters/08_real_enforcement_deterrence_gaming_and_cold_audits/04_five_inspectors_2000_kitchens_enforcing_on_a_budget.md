## Five Inspectors, 2,000 Kitchens: Enforcing on a Budget

### Advance Organizer

In *A Tannery, a River, and No Lawsuit* you saw why a public rule may be needed when injured people will not or cannot sue. In *Dumping Waste at Night* you derived the test for whether a rule bites. A money-minded actor complies when the expected penalty is at least as big as the gain from breaking the rule:

$$
p \times F \ge G
$$

Here $p$ is the chance of being caught, $F$ is the fine and $G$ is the gain from violating.

This unit asks where $p$ comes from. Inspectors cost money, so someone has to decide who gets looked at, and who else can do the looking. The people being watched will also try to work out that decision.

> [!question] Entry Prediction  
> A city has five food inspectors. Each can make 120 visits a year, for **600 visits** across **2,000 kitchens**.
>
> - 400 kitchens serve raw seafood or reheat food in bulk. Each saves $2,000 a year by skipping safety steps.
> - 1,600 kitchens mostly serve coffee and packaged food. Each saves $500 a year by cutting corners.
> - The fine for a violation is $5,000.
>
> **Plan A** gives every kitchen the same chance of a visit. **Plan B** visits some kinds of kitchen more than others. Which plan leaves fewer violations, and by how much? Write down a guess before reading on.

> [!check]- Answer & Why  
> Plan A leaves **400** kitchens violating. A well-chosen Plan B can leave **none**, with the same inspectors and the same fine. Plan A looks fair, but it puts more pressure than needed on the coffee counters and too little on the seafood kitchens. The worked example shows why.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete case (worked example)

The city, kitchens and numbers are invented. Assume that kitchens care only about money, that one year has at most one visit per kitchen, and that a visit catches any violation present.

**Plan A, spread evenly.**

1. Each kitchen's chance of a visit is $600 / 2000 = 0.30$. *Why: this is a frequency. 30 kitchens in every 100 get visited.*
2. The expected fine is $0.30 \times 5000 = \$1{,}500$. *Why: chance × size.*
3. Seafood kitchens gain $2,000, more than $1,500, so they **violate**.
4. Coffee counters gain $500, less than $1,500, so they **comply**, with $1,000 of pressure to spare.

**Find the minimum pressure each group needs.**

5. Rearrange $p \times F = G$ to get $p = G / F$. *Why: this is the lowest visit chance that stops the violation paying.*
6. Seafood kitchens need $2000/5000 = 0.40$, which is $0.40 \times 400 = 160$ visits.
7. Coffee counters need $500/5000 = 0.10$, which is $0.10 \times 1600 = 160$ visits.

Only 320 visits are needed to meet both minimums. The city has 600.

**Plan B, spread by need.**

| Group | Kitchens | Visits | Chance $p$ | Expected fine | Gain | Result |
| --- | --- | --- | --- | --- | --- | --- |
| Seafood and bulk | 400 | 200 | 0.50 | $2,500 | $2,000 | Comply |
| Coffee and packaged | 1,600 | 400 | 0.25 | $1,250 | $500 | Comply |

Suppose each violating seafood kitchen also causes $3,000 of illness a year on average. Plan A then allows $400 \times 3000 = \$1.2$ million of harm that Plan B prevents in this model.

#### Step 2: Name the idea

**Risk-based targeting** means giving more checking to places where a check prevents more expected harm.

Three questions feed it:

| Question | Seafood kitchen | Coffee counter |
| --- | --- | --- |
| How likely is a violation without checking? | High | Lower |
| How big is the harm if it happens? | Serious illness | Usually minor |
| Would one more visit change behavior? | Yes, if it lifts $p$ past $G/F$ | Little, once already past it |

The abstract rule is a marginal comparison: **send the next visit where it prevents the most expected harm.** That is not always the place with the most violations. A violator who will not change, and whom a visit cannot stop, may be a poor use of that visit.

#### Step 3: The kitchens guess the formula

Suppose the city's rule is "a kitchen is high-risk if its permit lists raw seafood." Some owners delete the words from the permit and keep serving raw fish to regulars.

Their visit chance drops from 0.50 to 0.25. The expected fine drops to $1,250, which is below their $2,000 gain. **Violating pays again.** If low-risk kitchens got no visits at all, $p$ would be 0, and no fine of any size would matter.

```mermaid
flowchart TD
    A["Agency scores kitchens"] --> B["Owners learn or guess the score"]
    B --> C{"Cheapest way to lower the score?"}
    C -->|"Become safer"| D["Harm falls"]
    C -->|"Change the paperwork"| E["Score falls, harm stays"]
    E --> F["Targeted visits miss them"]
    G["Random unannounced visits"] --> H["Catch hidden violators"]
    E --> H
    H --> I["Agency repairs the score"]
    I --> A
```

The repair is to hold back some visits and assign them **by lottery, without warning**. These are often called *cold audits*: checks that nothing in the kitchen's file could predict. They do two jobs:

- They keep $p$ above zero for every kitchen, however good its paperwork looks.
- They test the formula. If an agency only looks where its score points, it only finds violations there, and the score seems to confirm itself.

> [!question] Faded Example: complete the last steps  
> Another city has 3 inspectors making 100 visits each. There are 300 high-risk kitchens (gain $1,600) and 900 low-risk kitchens (gain $200). The fine is $4,000.
>
> 1. Even spread: $p = 300/1200 = 0.25$, so the expected fine is $1,000.
> 2. High-risk kitchens violate, and low-risk kitchens comply.
> 3. Minimum chance for high-risk: $1600/4000 = 0.40$, which is 120 visits.
> 4. **Your turn:** find the minimum visits for low-risk kitchens.
> 5. **Your turn:** the city gives 150 visits to high-risk kitchens. Where can the rest go, and does everyone comply?
> 6. **Your turn:** why should the low-risk visits be picked by lottery?

> [!check]- Answer & Why  
> 4. $200/4000 = 0.05$, and $0.05 \times 900 = 45$ visits.  
> 5. The other 150 go to low-risk kitchens. High-risk: $p = 0.50$, expected fine $2,000, above $1,600. Low-risk: $p = 150/900 \approx 0.17$, expected fine about $667, above $200. Everyone complies in the model.  
> 6. A lottery leaves no kitchen able to know it is safe from a visit. A fixed pattern, such as "the oldest permits first," would let some kitchens work out that their own chance is zero.

---

### First-Principles Mechanism & Misconceptions

#### Why targeting works, and when it does not

Deterrence depends on the chance each actor *believes it faces*, not on the city-wide average. Moving a visit from a kitchen that would comply anyway to one that is near its tipping point changes behavior at no extra cost.

Targeting loses its advantage in these cases:

- **The kitchens are alike.** With the same gain, harm and visibility, an even lottery is a sensible choice.
- **The signals are bad or easy to fake.** Past violations can be erased by reopening under a new company name.
- **A statute requires equal coverage**, such as a yearly visit to every licensed kitchen. The agency cannot trade that duty away.

So "spread evenly" is sometimes right. "Always spread evenly" is wrong.

#### Who else can raise the chance of detection?

An inspector sees one kitchen on one day. Other people see different things.

<!-- tapestry-visual:start id=ch08.it04.v1 -->
![A restaurant cutaway showing an inspector at the door, a worker by the fridge, an ill diner at home and a neighbor at a blocked alley gate.](Attachments/ch08_it04_v1.webp)
*Each observer sees a different slice of what the kitchen does.*
<!-- tapestry-visual:end id=ch08.it04.v1 -->

#### Self-reporting

**Self-reporting** means violators disclose their own breach, usually in exchange for a lighter penalty.

A seafood kitchen's fridge fails overnight. Hiding it costs, on average, $0.50 \times 5000 = \$2{,}500$. Suppose a reported and fixed breach costs a reduced fine $R = \$2{,}200$.

- Reporting is cheaper than hiding ($2,200 < $2,500), so the owner reports.
- Planning to violate and then report still does not pay ($2,200 cost > $2,000 gain).

The reduced fine sits slightly below $p \times F$. If it were set at $100, kitchens could violate on purpose, confess and profit. Self-reports also spare inspector visits and can stop harm sooner.

A real version exists. Under the US Environmental Protection Agency's Audit Policy, a firm meeting all nine conditions can have the severity-based part of its penalty removed entirely, though the agency may still recover what the firm saved by breaking the rule. Disclosure must be in writing within 21 days of discovery. [epa](https://www.epa.gov/sites/default/files/2021-03/documents/auditpolicyprogramspotlight.pdf)[19january2017snapshot.epa.gov](https://19january2017snapshot.epa.gov/compliance/epas-audit-policy_.html)

Watch the trigger word "discovery." An owner may avoid checking the fridge log so that nothing is ever "discovered." A careful rule says whose knowledge counts and what checks must be done.

#### Whistleblowers

A **whistleblower** is an insider or close observer who reports someone else's violation. A worker can see dates relabelled at midnight, which a daytime visit would miss.

The worker is making a choice too. Say a reward is $1,000 and the report has a 0.8 chance of being upheld, giving an expected $800. Losing the job would cost $4,000, with a 0.5 chance.

- The expected loss is $0.5 \times 4000 = \$2{,}000$, so the worker stays silent.
- Protection that cuts the chance of job loss to 0.1 makes the expected loss $400, so reporting pays.

Money is not the only reason people report, but a system should not rely on workers accepting large losses. It must also screen out mistaken or spiteful reports, which use up inspector time.

The US False Claims Act, which covers fraud against the government, lets a private person sue on the government's behalf. A successful one typically receives 15% to 30% of the recovery. [justice](https://www.justice.gov/opa/pr/false-claims-act-settlements-and-judgments-exceed-68b-fiscal-year-2025)

#### Private enforcement

**Private enforcement** means a private person or group brings the claim that makes the rule bite, instead of waiting for a public agency.

The kitchen's grease bins block a shared alley. The neighbor holds an easement, a limited right to pass over the kitchen's land. She can ask a court to order the bins moved.

This also shows that **property is not one indivisible right**. The kitchen owner may hold the rights to use the land and earn from it, while the neighbor holds a right to cross one strip. Each right can have its own enforcer.

Now compare a diner who lost $300 to a stomach illness. Proving which meal caused it is hard. With a 0.2 chance of winning, the expected recovery is $60, far less than the cost of suing. The claim is never brought.

Private enforcement tends to work when harm is concentrated, visible and provable. It can also overshoot: a claimant paid per violation may sue over harmless paperwork slips that an inspector would let pass.

#### Misconception check

> [!question] Predict  
> Owners with altered permits are still violating. A council member says, "Raise the fine from $5,000 to $50,000. A stricter rule always raises compliance." Do you agree?

> [!check]- Answer & Why  
> **Refute:** A higher fine *can* help if $p$ is above zero and owners can pay. It does not *always* help.
>
> - If $p = 0$, then $0 \times 50{,}000 = 0$.
> - A stall with only $3,000 cannot lose $50,000. It is judgment-proof beyond what it has.
> - Inspectors may hesitate to record a breach that would destroy a family business.
> - Owners have more reason to hide evidence or move to unregistered selling.
>
> **Repair:** Ask what penalty will actually be *found, imposed and collected*. The fine printed in the regulation is law on the books. What owners expect to pay is law in action.

---

### Contrasting Cases

| Case | Who detects? | What raises detection | How it gets gamed |
| --- | --- | --- | --- |
| More visits to kitchens with past breaches | Agency | Risk-based targeting | Reopen under a new name |
| Owner reports a failed freezer before any visit | The violator | Self-reporting | Report small breaches to distract from big ones |
| Former chef reports relabelled dates | Insider | Whistleblower | Gag clauses, fewer witnesses, retaliation |
| Neighbor sues over her blocked right of way | Right holder | Private enforcement | Move bins only when she is watching |

**Non-examples that look similar:**

- Visiting the kitchens nearest the office is *uneven*, but it is not risk-based. Convenience does not measure harm.
- Admitting a breach after the inspector has found it is not self-reporting in this sense. It saves no detection effort.
- Phoning the agency about rats is a tip that feeds **public** enforcement. The caller brings no claim of their own.

**A contract clause to read closely.** A kitchen's employment contract says: "Staff shall not discuss kitchen practices with outside parties, including customers and the press."

Is a health inspector an "outside party"? In ordinary meaning, probably yes, and "including" does not limit the list to the two examples. A worker could argue that the examples point to publicity, not regulators, and that unclear wording should be read against the employer who drafted it. A stronger protection, where the law provides it, is a mandatory rule that no contract can remove the right to report. Check the local law. Even an unenforceable clause may still silence a worker who does not know that.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why an agency that targets "high-risk" places should still check some places at random.

> [!check]- Answer & Why  
> A predictable formula lets some actors learn that their visit chance is near zero, by being or appearing low-risk. Their expected penalty then falls below their gain. Random visits keep $p$ above zero for everyone. They also show whether violations are turning up where the formula says they should not.

> [!question] 2. Discrimination  
> Label each: (a) extra unannounced visits to raw-fish kitchens, (b) a chef emails the agency about an employer's mislabelled food, (c) a tenant sues a kitchen whose smoke makes her flat unusable, (d) a bakery reports its own oven-vent breach before any visit.

> [!check]- Answer & Why  
> (a) Risk-based targeting. "Unannounced" does not make it random, because the *choice* of kitchens follows risk.  
> (b) Whistleblower: an insider reports someone else.  
> (c) Private enforcement: the harmed person brings the claim, here likely for nuisance (unreasonable interference with her use of her home).  
> (d) Self-reporting: the violator discloses its own breach.

> [!question] 3. Novel transfer  
> A housing agency has 300 inspections a year for 1,000 rental buildings. It inspects **only after a tenant complains**. The fine is $6,000. The 200 old buildings have more dangerous faults, and their landlords save $2,700 by not repairing. The other 800 landlords save $1,200. Some new leases say: "Tenant shall report all defects to the Landlord only."
>
> Who bears the risk, how will landlords adapt, and how would you assign the 300 visits?

> [!check]- Answer & Why  
> **Risk:** Tenants bear the injury risk, especially those who fear losing their home or do not know they may complain.
>
> **Adaptation:** A building with no complaints gets $p = 0$. Landlords can lower their "score" by discouraging complaints instead of repairing. The lease clause does this. It may be overridden by a mandatory housing or reporting rule, but it can still deter tenants who believe it.
>
> **Allocation:** The minimum chance is $2700/6000 = 0.45$ for old buildings (90 visits) and $1200/6000 = 0.20$ for others (160 visits). One workable plan:
>
> - 100 visits to old buildings, so $p = 0.50$ and the expected fine is $3,000, above $2,700.
> - 200 lottery visits to the others, so $p = 0.25$ and the expected fine is $1,500, above $1,200.
>
> Choose the old buildings by lottery within that group. Building age is much harder to fake than silence. An even spread would give $p = 0.30$, an expected fine of $1,800, and would fail for all the old buildings. Complaints are still useful tips, but they should not be the only way in. If complaint visits are added, they use up some of the 300, so the numbers must be rechecked.

> [!question] 4. Spiral link: paper, practice and capture  
> The city proposes a rule for its inspection system and invites public comment. A restaurant association asks for three things: publish the scoring formula, give one week's notice of every visit, and end random visits as "wasteful." No diners comment. The food safety rule itself would not change by one word. How do you assess each request?

> [!check]- Answer & Why  
> **Publishing the formula** can be reasonable. It aids predictability and fairness. If the cheapest way to improve a score is to become safer, publication helps. If the score rests on paperwork, it shows owners what to fake.
>
> **A week's notice** lets kitchens be clean on visit day and unsafe otherwise. The chance of catching temporary violations falls sharply.
>
> **Ending random visits** lets some kitchens drive their visit chance toward zero.
>
> **Law on paper vs law in action:** The same safety rule can produce very different kitchens, depending on how it is enforced.
>
> **Capture risk:** Organized firms gain a lot each and show up. Diners lose a little each and stay silent. The comments are not proof of capture, and industry may know real facts. The agency should test each claim with evidence, such as what random visits have found, and give reasons that a court could review.

---

### Retention Anchors

**Primitives**

- **Risk-based targeting:** put the next check where it prevents the most expected harm.
- **Cold audit:** an unannounced check chosen by lottery.
- **Self-reporting:** the violator discloses, usually for a lighter penalty.
- **Whistleblower:** an insider or close observer reports someone else.
- **Private enforcement:** a private claimant makes the rule bite.

**Causal edges**

- Visit chance × fine below the gain → violating pays.
- Predictable formula → actors change the signal, the behavior, or both.
- Random floor → no one can safely assume $p = 0$, and the formula gets tested.
- Reduced fine slightly below $p \times F$ → reporting pays without rewarding planned violations.
- Retaliation risk larger than the reporter's gain → silence.
- Small or unprovable harm → no private lawsuit.

**Refuted misconceptions**

- "Even inspections are always best." Equal chances can leave the riskiest actors undeterred.
- "Stricter rules always raise compliance." A fine that is never imposed or collected does little.
- "The text is the law's whole effect." Behavior depends on who detects, who acts and what it costs.
- "Property is one indivisible right." Different people can hold and enforce different rights in the same land.
