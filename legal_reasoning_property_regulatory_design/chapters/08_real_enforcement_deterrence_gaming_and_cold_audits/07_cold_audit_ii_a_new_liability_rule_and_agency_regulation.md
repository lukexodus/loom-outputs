## Cold Audit II: A New Liability Rule and Agency Regulation

### Advance Organizer

**Where you are.** This is the last unit of the curriculum. You will take a liability rule and an agency regulation you have not seen, test them against people who adapt, and give a verdict without help.

**The problem it solves.** A first audit finds a gap. It does not tell you what happens after someone tries to close it. Real rules live through that sequence: the rule, the response, the patch, the next response.

**What you already have:**

| Earlier unit | One-line refresher |
| --- | --- |
| ch01.it05 Gym Waiver | Ask who pays, how the rule is sidestepped, and what happens in practice. |
| ch06.it04 Snow Cannon | Victim care, shared fault and waivers all affect who bears a loss. |
| ch06.it05 Dropped Match | Causing harm does not make someone answer for every remote result. |
| ch06.it06 Broke Contractor | Liability has little bite on someone who cannot pay. |
| ch07.it03 Two Factories | Fees and tradable caps let cheaper cleaners do more of the cutting. |
| ch07.it05 Industry Teams | Organized interests can steer a regulator while scattered people stay silent. |
| ch08.it02 Vendor Ban | A stricter rule can drive the regulated out of view. |
| ch08.it03 One Firm, Three | People split, bunch or reshape activity around whatever the rule counts. |
| ch08.it05 Enforcement Ladder | Penalties can rise step by step with the seriousness and repetition of breach. |
| ch08.it06 Cold Audit I | Audit an unseen rule from its words and facts before judging it. |

**Two new terms:**

- **Second-round responses:** what people do *after* the first fix. The regulated adapt, the enforcer repairs, then both adapt again.
- **Redesign trade-off:** what a repair costs or newly breaks in exchange for what it fixes.

All cases below are invented. They teach a method, not the law of any particular place.

> [!question] Entry Prediction  
> A town rule says: "No owner may rent a whole home for fewer than 30 nights." The aim is to keep homes available to residents. Owners earn much more from weekend guests.
>
> Predict the owners' first move. Then decide: if the town blocks that move, is the rule now better?

> [!check]- Answer & Why  
> One likely move is to sign 30-night leases that let the guest cancel after three nights at no charge. The words say 30 nights, but the home is still used for weekends.
>
> Blocking this does not automatically make the rule better. You must know what the patch catches, what it costs to check, and what owners do next.

---

### Concrete-to-Abstract Model

#### Concrete: follow the town through two rounds

| Step | Move | What it achieves | What it opens or costs |
| --- | --- | --- | --- |
| Original rule | No whole-home rental under 30 nights | Targets weekend lodging | Counts the written term |
| Owners, round 1 | 30-night lease, free exit after 3 | Keeps weekend income | Purpose defeated |
| Town, round 1 | Count nights actually stayed | Closes the paper-lease gap | Town must now learn who stayed when |
| Owners, round 2 | Lock one storage room and rent "the rest" | Home is arguably not "whole" | New word dispute |
| Town, round 2 | Cover any stay where the owner does not sleep there | Closes the locked room | Catches a family lending its home for a week for utility money |

The last patch is **over-inclusive**: it catches conduct the purpose did not need to catch. It also requires checking where owners sleep.

Notice what happened to property. The owner did not lose "the property." The rule limits one way to **use and earn income** from it. The owner may still exclude strangers, sell it or lease it long term. Property is a set of separable rights, and a rule can cut into one while leaving others.

#### Representational: the adaptation loop

```mermaid
flowchart TD
    A["Written rule: words and strictness"] --> B["Real stakes: detection, claims, ability to pay"]
    B --> C{"Regulated party picks its best response"}
    C -->|"complies"| D["Check: is the purpose served, and at what cost?"]
    C -->|"sidesteps, hides or exits"| E["Round 1 gap"]
    E --> F["Enforcer patches, checks more, or tolerates"]
    F --> G["Round 2: regulated adapts again"]
    G --> H["Enforcer's second repair"]
    H --> I["Name new costs and new loopholes"]
    I --> J["Verdict with stated uncertainty"]
    D --> J
```

#### A picture to think with

<!-- tapestry-visual:start id=ch08.it07.v1 -->
![A hand pushes down one bulge on a waterbed and another bulge rises elsewhere, showing avoidance shifting after a rule is patched.](Attachments/ch08_it07_v1.jpg)
*A patch can move avoidance without removing the reason for it.*
<!-- tapestry-visual:end id=ch08.it07.v1 -->

The mapping: the hand is the patch, the bulge is avoidance, and the water pressure is the reason to avoid. The analogy breaks in one important way. A waterbed always keeps the same amount of water, but avoidance can truly shrink when the next route is costlier than obeying.

#### Abstract: the invariant

**Judge a repair by what happens after the best response to it, not by whether it closes yesterday's gap.**

Words decide *who and what* is covered. Strictness sets *what is at stake*. Enforcement decides *how much of that stake is real*. Change one and behaviour under the others can change.

Your routine:

1. **Risk:** Who bears the loss, and who can cheaply prevent it?
2. **Loophole:** How can the words be met while the purpose fails?
3. **Enforcement:** Who finds out, who acts, and who can pay?
4. **Two rounds:** Response, repair, response, repair.
5. **Price the repair:** What does it cost, whom does it wrongly catch, and how is it sidestepped?
6. **Verdict:** State your choice, your confidence and the fact that could change it.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the Fleet Rule (liability)

> **Rule:** "A fleet owner is liable for any injury a rider causes to a pedestrian while delivering, whether or not the owner was careless."  
> **Definition:** "Fleet owner" means the business that owns the delivery bike.

**Facts for one company with 100 riders:**

- Without extra safety steps, there are 10 injuries a year, each causing $20,000 of harm.
- Training and slower delivery targets cost $90,000 a year and cut injuries to 4.
- Only 60% of injured people bring a successful claim. A successful claim recovers the full harm.

**Step 1: risk.** The rule imposes **strict liability** (payment even without carelessness) on the company. The company can control training and delivery targets, so it is a sensible place to put risk.

**Step 2: is the safety package worth it?**

$$
\text{Harm avoided} = (10-4)\times 20{,}000 = 120{,}000
$$

Avoiding $120,000 of harm for $90,000 is worth it, a net gain of $30,000.

**Step 3: will the company buy it?** *Why this step:* the company responds to what it expects to pay, not to all the harm that occurs.

$$
\text{Company's saving} = 0.6\times 120{,}000 = 72{,}000 < 90{,}000
$$

It will not buy the package on these money incentives, although the rule looks as strict as liability can be. The claim rate needed is $p \times 120{,}000 \ge 90{,}000$, so $p \ge 0.75$.

**Step 4: round 1, the company adapts.** It sells each bike to its rider on installments. Each rider is now the "fleet owner." Suppose a rider has only $1,000 that a court could collect. That rider is **judgment-proof** for most of a $20,000 loss. The words are met and the purpose is defeated.

**Step 5: round 1, the enforcer repairs.** The law now covers "any business that assigns a delivery." *Why:* this follows the business that organizes the risk instead of the bike's paper owner.

**Step 6: round 2, the company adapts.** It relabels the app a "marketplace": orders are posted and riders choose them. It argues that it assigns nothing.

**Step 7: round 2, the enforcer repairs.** Three linked changes:

- Cover any business that **sets the price or the delivery deadline**.
- Require it to carry insurance for these injuries, with a yearly price based on its claim record.
- Run a simple claim desk. Suppose this raises successful claims to 90%.

*Why all three:* the first fixes the words, the second makes money available, and the third makes the harm show up in the price.

With insurance priced at expected claims:

|  | No safety package | Safety package |
| --- | --- | --- |
| Insurance price | $0.9\times200{,}000 = 180{,}000$ | $0.9\times80{,}000 = 72{,}000$ |
| Safety cost | 0 | 90,000 |
| Company total ($) | 180,000 | **162,000** |

The company now saves $18,000 by buying safety.

**Step 8: price the repair.**

- **Insurer's pricing matters.** A flat price that ignores claims would give no saving for safety. This is **moral hazard**: being covered weakens the reason to take care.
- **Administration costs.** The safety gain is $30,000. A claim desk that costs more than that for this fleet, including false claims, cannot be justified by this safety gain alone, though it may still be valued for compensating victims.
- **Wrongful catch.** A plain listing board that only *suggests* a deadline might be swept in.
- **New loophole.** An app lets customers "choose" price and deadline while its screen design steers the choice.
- **Exit.** Deliveries move to informal group chats with no insurance.
- **Other side of the accident.** Easier recovery may reduce some pedestrians' care. A comparative fault rule could reduce their recovery when they share blame, but adds disputes.

**Verdict.** Adopt the repair, with moderate confidence. It works on these figures only if claims reach at least 75%, insurance prices follow experience, and few deliveries go informal.

#### Faded example: the Dye Water Regulation

A statute lets a water agency make rules to protect river water. After public notice and comment, the agency adopts:

> "A workshop discharging more than 1,000 liters of dye water a day must run an approved filter. Penalty: $40,000."

Filtering costs a workshop $12,000 a year. Not filtering causes $18,000 a year of harm, spread across many downstream households. Assume the filter prevents all of it. The yearly chance of catching a violator is 20%.

**Given step, risk and purpose:** households bear a diffuse harm they are unlikely to sue over. The workshop can prevent it more cheaply than they can bear it.

> [!question] Faded Step A: deterrence  
> Does the workshop have a money reason to filter? What detection chance would be needed?

> [!check]- Answer & Why  
> $0.2\times40{,}000 = 8{,}000 < 12{,}000$, so it does not. The break-even chance is $12{,}000 / 40{,}000 = 0.3$, or 30%. Filtering is socially worthwhile ($18,000 harm against $12,000 cost), yet the private incentive is too weak.

> [!question] Faded Step B: the stricter rule  
> The penalty rises to $100,000. Officials fear closing workshops, so they impose it on only half of those caught. Compare this with keeping $40,000, always imposing it, and raising detection to 40%.

> [!check]- Answer & Why  
> Higher penalty: $0.2\times0.5\times100{,}000 = 10{,}000 < 12{,}000$. It still fails.
>
> More detection: $0.4\times40{,}000 = 16{,}000 > 12{,}000$. It deters on these figures.
>
> The penalty on paper rose a lot, but reluctance reduced its real force. More inspections also cost money, which must be compared with the harm prevented.

> [!question] Faded Step C: round 1  
> Suppose detection is now strong. Find two ways to escape the filter duty without reducing river pollution.

> [!check]- Answer & Why
>
> - **Split:** divide into connected sheds that each discharge 900 liters.
> - **Concentrate:** use less water with the same dye, so the discharge falls below 1,000 liters but carries the same pollutant.
>
> The trigger counts liters per "workshop," while the purpose concerns pollutant reaching the river.

> [!question] Faded Step D: round 2 and trade-off  
> Repair both escapes. Then predict the next response and name one new cost.

> [!check]- Answer & Why  
> One repair is a **performance standard**: a limit on grams of dye released per day, adding together connected sites under common control.
>
> Next responses include releasing heavily on unsampled days, or using relatives as paper owners. The agency could use surprise or continuous sampling and define control by who actually runs the sites.
>
> New costs are testing equipment, disputes over control and a heavier burden on small workshops. A per-gram fee is another option, but it also depends on accurate measurement.

#### Misconception repair

**"Closing the loophole improves the rule."** Not necessarily. The town's last patch closed the locked-room gap and caught a family lending its home. An improvement needs a better overall result: less harm after adaptation, weighed against compliance, checking and wrongful-catch costs.

**"Wording, strictness and enforcement can be judged separately."** The Fleet Rule had severe wording on liability, yet ownership definitions, unpaid claims and empty pockets weakened it. A rule on paper is only one part of the rule in action.

**"Stricter rules always raise compliance."** A larger penalty may go unimposed, exceed what anyone can pay, or push activity out of sight. It can raise compliance, but you have to check the route.

---

### Exit Check (Production & Transfer)

Work on paper before opening the answer. This is your cold audit.

> [!question] The Battery Rules  
> **Liability rule:** "Whoever sells a defective e-bike battery is liable for resulting fire damage, even if careful."
>
> **Agency regulation:** "No e-bike battery may be sold without a safety label from an approved test laboratory. Penalty: $50,000." Assume the agency has authority to make this rule.
>
> **Facts:**
>
> - Skipping proper testing saves an importer $30,000 a year.
> - The yearly chance of catching untested batteries is 30%.
> - Most importers are small companies with about $20,000 that can be collected. They can close and reopen under new names.
> - Importers choose and pay the laboratories.
> - An online marketplace says it only "hosts listings."
> - Some shops rent batteries by monthly subscription.
>
> The agency proposes raising the penalty to $500,000.
>
> 1. Explain causally whether this changes a small importer's testing decision.
> 2. Audit both rules for risk, loopholes and enforcement, including how they interact.
> 3. Simulate two rounds of adaptation.
> 4. Propose a repair. Name its new costs and a remaining loophole, then give a verdict with uncertainty.
> 5. **Changed fact:** every importer instead has $5 million that can be collected. Reassess the proposed increase.

> [!check]- Answer & Why  
> **1. The proposed increase**  
> The collectible penalty is capped near $20,000. Expected penalty is $0.3\times20{,}000 = 6{,}000$, below the $30,000 saved. It is the same after the increase. Even the original $50,000 is partly unreal. Liability claims draw on the same limited money, so they cannot be counted on to close the gap. This assumes no other sanction, such as one against managers personally.
>
> **2. Audit**
>
> - **Risk:** fire victims bear unpaid losses. Importers and laboratories are well placed to prevent defects, and a marketplace may be able to screen sellers cheaply.
> - **Loopholes:** renting may not count as "selling." A marketplace may claim it is not the seller. A label can be copied, or a lab can test a better sample than the batteries shipped.
> - **Enforcement:** detection is limited, firms can vanish, and labs depend on the firms they assess.
> - **Interaction:** a label permits sale under the regulation but is no defense to liability, because liability applies even to careful sellers. Both rules use "sold," so rental may escape both. Both rely on importers who may be unable to pay.
>
> **3. One strong two-round path**
>
> - *Round 1:* importers skip testing or buy easy labels, then reopen if caught. The agency covers sale, rental and supply, and audits laboratories.
> - *Round 2:* importers send good samples but ship worse units, and overseas sellers ship directly to buyers. The agency buys and tests batteries from shelves and listings, and requires marketplaces to verify a responsible local seller.
>
> **4. One defensible repair**
>
> - Cover anyone who supplies batteries by sale or rental.
> - Require a **deposit or guarantee** (money set aside in advance that firms cannot withdraw by closing).
> - Raise the penalty to at least $100,000 and secure at least that much for penalties. With 30\% detection, $0.3F \ge 30{,}000$ gives $F \ge 100{,}000$.
> - Secure separate money or insurance for fire victims.
> - Have laboratories assigned by rotation, with random product tests.
> - Make marketplaces answer for unpaid losses when they fail to verify sellers.
>
> Raising the paper penalty alone fails. Holding money without raising the $50,000 penalty also fails: $0.3\times50{,}000 = 15{,}000$.
>
> **New costs:** deposits may shut out careful small importers, raise prices and reduce competition. Testing and checks cost money. **Remaining loophole:** direct private imports or informal resale may move beyond reach. Higher prices may make those routes more attractive.
>
> **Verdict:** adopt in stages, with moderate to low confidence. Important unknowns are fire frequency and damage, the cost of checks, and how much trade would leave the covered market.
>
> **5. Changed fact**  
> The original penalty gives $0.3\times50{,}000 = 15{,}000 < 30{,}000$. The proposed one gives $0.3\times500{,}000 = 150{,}000 > 30{,}000$. The increase can now deter, *if* officials will actually impose it. Wording and laboratory gaming still need attention. The same proposal gets a different result because ability to pay changed.
>
> **Score yourself:** a strong answer (a) compares expected stakes with gain, (b) links the two rules, (c) gives two real response-and-repair rounds, and (d) states a cost, a loophole and what could change the verdict. Other repairs can earn full marks if they meet these tests.

---

### Retention Anchors

**Core primitives**

- **Three questions:** Who pays? How is it sidestepped? What happens in practice?
- **Second-round responses:** adaptation to the fix, not only to the original rule.
- **Redesign trade-off:** every repair needs its gain set against its costs and new gaps.
- **Deterrence check:** compare $p\times F$ with the gain from breaking the rule, using a penalty that will really be imposed and collected.

**Causal edges**

- Narrow definition → activity shifts outside it.
- Broader definition → fewer gaps, but possibly more innocent conduct caught.
- Low claim rate → the liable party feels only part of the harm.
- Little collectible money → larger penalties stop adding force.
- Higher compliance burden → possible exit to informal or unregulated substitutes.

**Boundary conditions**

- The $p\times F$ comparison is a simplified money test. Reputation, caution about risk and respect for law can change behaviour.
- Two rounds are a discipline for this audit, not a promise that adaptation stops there.
- Leaving a small gap is reasonable when closing it costs more than it prevents.
- A verdict depends on facts. Name the one that would reverse or weaken yours.

**The whole curriculum in one line:** read the words, follow the risk, watch people respond, and count what your repair costs.
