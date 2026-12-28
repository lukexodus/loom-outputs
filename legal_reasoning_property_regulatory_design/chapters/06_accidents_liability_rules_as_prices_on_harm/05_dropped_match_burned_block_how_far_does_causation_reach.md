## Dropped Match, Burned Block: How Far Does Causation Reach?

### Advance Organizer

You already have the building blocks of **negligence**, the claim that someone's carelessness hurt you (ch06.it01): a **duty** to take care, a **breach** (reasonable care was not taken), **causation** (the breach led to the loss), and real **harm**.

This unit opens up causation. One careless act can set off a chain that never obviously ends: a fire, then a closed bakery, then a postponed wedding, then a florist's lost sale. A liability rule puts a price on harm, so it needs a way to decide **which harms go on the bill**.

The method for comparing disputes is the one from ch00.it04: find the facts that mattered in one case, then ask whether the new case shares them or differs.

> [!question] Entry Prediction  
> Dana runs a shop. On a dry, windy afternoon she carelessly drops a lit match beside her stack of cardboard. Which of these losses should she pay for? Commit to a yes, no, or "arguable" for each.
>
> 1. Her neighbor Ben's shed, right next door, burns.
> 2. Wind carries embers to Carla's bakery, three doors down, which burns.
> 3. Marco burns his hands pulling a child out of the bakery.
> 4. Two nights later, a thief walks through the bakery's burned doorway and takes equipment.
> 5. The bakery cannot make a wedding cake, the wedding is postponed, and a florist loses the sale.

> [!check]- Answer & Why  
> A common common-law analysis runs: **1 yes, 2 very likely yes, 3 likely yes, 4 arguable, 5 very likely no.**
>
> All five losses trace back to the match, so "did her act lead to it?" cannot be what separates them. Something else draws the line. The rest of this unit builds that second test.

### Intuition to Formalism (Concreteness Fading)

#### The burned block

Picture each loss as the end of a string of dominoes. Every arrow below means "without the earlier event, the later one would not have happened."

```mermaid
flowchart TD
    A["Dana drops a lit match carelessly"] --> B["Cardboard catches fire"]
    B --> C["Ben's shed burns<br/>WITHIN REACH"]
    B --> D["Embers burn Carla's bakery<br/>WITHIN REACH"]
    D --> E["Marco is burned rescuing a child<br/>LIKELY WITHIN REACH"]
    D --> F["Thief takes bakery equipment<br/>ARGUABLE"]
    D --> G["Wedding cake is not made"]
    G --> H["Wedding is postponed"]
    H --> I["Florist loses a sale<br/>LIKELY OUTSIDE REACH"]
```

The arrows are all real. Only the verdicts differ.

#### Two filters

| Filter | Plain question | Name |
| --- | --- | --- |
| 1 | If Dana had been careful, would this loss still have happened? | **But-for cause** |
| 2 | Is this loss the kind of thing that made her act careless in the first place? | **Foreseeable scope**, also called **proximate cause** |

**But-for cause:** the loss would not have happened *but for* (without) the careless act. If it would have happened anyway, the claim fails.

**Foreseeable scope:** the loss must fall within the risks a reasonable person could see coming when acting. "Proximate" sounds like "nearest," but it means *close enough in law*. It is not measured in meters or minutes.

One situation makes filter 2 harder. An **intervening act** is something that happens *after* the careless act and adds to the chain: another person's choice or a natural event. Wind, a rescuer, and a thief are all intervening acts. An intervening act does not automatically cut the chain. Ask whether it was part of the foreseeable risk:

- Wind on a windy day spreading fire: expected, so the chain usually holds.
- Someone rushing to save a child: a normal human response, so the chain usually holds.
- A stranger deliberately carrying a burning board across town to light a warehouse: a free, unexpected choice, so the chain usually breaks.

#### The abstract rule

In negligence, Dana answers for a loss only if **all** of these hold:

1. She owed a duty of care and breached it.
2. The claimant suffered a real harm.
3. **But for** the breach, that harm would not have happened.
4. The harm is within the **foreseeable scope** of the breach, and no **intervening act** outside that risk has taken over.

This is the general common-law pattern. Courts in different places word it differently, and filter 4 is an open-ended standard: it buys fit at the cost of predictability.

#### Worked example: the bakery

| Step | Reasoning | Why this step matters |
| --- | --- | --- |
| Duty and breach | Dana handled fire beside fuel on a dry, windy day without reasonable care. | With no careless act, there is nothing to trace in negligence. |
| Harm | Carla's ovens and stock are destroyed. | There must be a real loss to pay for. |
| But-for | Without the match, no fire reaches the bakery. **Passes.** | Screens out losses that would have happened anyway. |
| Kind of harm | Fire spreading to nearby buildings is exactly why a match near cardboard is dangerous. **Passes.** | Ties the bill to the risk she created. |
| Intervening act | Wind carried the embers, but wind was foreseeable that day. **Chain holds.** | A foreseeable addition is part of the risk. |

**Result:** Dana is likely liable for the bakery.

**Changed fact that moves the line:** suppose the air was still, and a passer-by deliberately threw a burning box through Carla's window. The deliberate act would likely take over.

#### Faded example: the thief

Step 1 is done for you. Without the fire, the doorway would have been intact and this theft, this way, would not have happened. **But-for passes.**

> [!question] Complete steps 2 and 3  
> Step 2: What argument puts the theft *inside* the foreseeable scope, and what argument puts it outside?  
> Step 3: Name one added fact that would push it each way.

> [!check]- Answer & Why  
> **Inside:** fire commonly leaves buildings open, and unsecured property attracts theft. **Outside:** what made the match careless was the danger of burning, and the theft is a deliberate crime two nights later.
>
> **Pushes inside:** break-ins at damaged buildings are frequent on this street, and the theft happens while the fire is still being fought. **Pushes outside:** Carla had time to board up the doorway and did not, or the thief broke through an undamaged back door.
>
> The reason to argue both sides is that filter 4 is a standard. The facts move the answer, so a bare "yes" or "no" skips the real work.

### First-Principles Mechanism & Misconceptions

#### Why but-for cannot set the limit

But-for never stops. Without the person who made the match, no fire. Without the landlord who rented Dana the shop, no cardboard in that spot. But-for is good at **ruling claims out** and poor at saying **who should pay**.

#### Why scope follows foresight

A price can steer a choice only if the chooser can take it into account while choosing. Recall the comparison between the burden of a precaution, $B$, and the expected harm, $P \times L$.

Suppose walking to a metal bin costs Dana effort worth $1. The chance that a dropped match starts a damaging fire here is 2 in 100, and the foreseeable loss is $40,000.

$$
P \times L = 0.02 \times \$40{,}000 = \$800
$$

Since $1 is far less than $800, she should use the bin. Now take a freak chain with a 1 in 1,000,000 chance of a further $5,000 loss:

$$
0.000001 \times \$5{,}000 = \$0.005
$$

That is half a cent, which changes nothing about what a careful person would do. Courts rarely calculate scope this way. It is an economic explanation of why remote harms are cut off, and fairness arguments also support the limit.

#### Misconception: "a necessary step pays for everything"

> [!question] Predict  
> A company sold Dana the matches. They were ordinary, working matches. Without that sale there would have been no fire. Does the company pay for Carla's bakery? What about Dana and the florist?

> [!check]- Answer & Why  
> **Refute:** The company passes but-for, yet selling ordinary matches is not, on these facts, a breach of reasonable care. Dana *was* careless and *was* a necessary step for the florist's loss, yet that loss is very likely outside the foreseeable scope.
>
> **Repair:** A necessary step is **one** requirement. Liability also needs a breach and a harm within the risk that made the act careless.

#### Would an "everything" rule make people safer?

It is tempting to say that a stricter rule, "pay for every consequence," must produce more care. Here the $1 precaution is already clearly worthwhile against $800. Adding unforeseeable losses gives Dana no new precaution to aim at. It could instead push cautious people to do less of a useful activity, such as not opening the shop at all. [Inference]

The written rule also does not collect money by itself. A claimant must bring the claim and prove every link. Longer chains generally have more links to dispute, so reach on paper and reach in practice can differ.

#### Boundary conditions

| Situation | What changes |
| --- | --- |
| The exact path was odd, but the harm was the expected kind (fire by a strange route) | Liability can still attach. The precise sequence need not be foreseen. |
| A foreseeable injury is unusually severe because the victim was fragile | The careless person usually answers for the full injury. |
| Two careless fires merge, and either alone would have burned the house | A literal but-for test clears both. Courts generally refuse that result. |
| Carla stored fuel carelessly and made her loss worse | More than one person's fault counts, and comparative fault may split the bill. |
| Strict liability for unusually dangerous activity | No breach is needed, but causation and scope still are. A blasting firm's truck running over a foot is ordinary driving risk, not blasting risk. |

#### Contracts and property

A lease says: "Tenant pays for all damage caused by Tenant's carelessness." The word "caused" does not say how far the chain runs. A court may read in limits like these, while clearer drafting may widen or narrow them where the law allows. Check the wording and the local default rule.

Property also splits the claims. Say Ben owns the shed, Tia rents it, and Omar has a right of way past it that debris now blocks. Ownership, use, and passage are separate rights held by separate people. Trace each loss on its own.

### Contrasting Cases

#### One match, one changed fact

| Version | Changed fact | Likely result | Deciding filter |
| --- | --- | --- | --- |
| Spread | Wind carries embers to the bakery | Within reach | Both pass |
| Response | Water used to fight the fire ruins Ben's stored goods | Within reach | Foreseeable response |
| **Non-example** | Lightning had already set the bakery fully ablaze, and it was beyond saving before Dana's fire arrived | Not liable for the bakery | Fails but-for |
| Hijack | A stranger uses a burning board to torch a distant warehouse | Not liable for the warehouse | Intervening act takes over |

#### Decided cases

| Case | What happened | Holding | Lesson |
| --- | --- | --- | --- |
| *Barnett v Chelsea & Kensington Hospital* (England, 1969) | A doctor wrongly refused to see a poisoned man, who could not have been treated in time anyway. | No liability for the death | A breach without but-for cause is not enough. |
| *The Wagon Mound (No 1)* (Privy Council, 1961) | Oil leaked from a ship, later ignited, and damaged a wharf. On the evidence, the fire was not reasonably foreseeable. | No liability for the fire damage | A physical chain does not settle scope. |
| *Ryan v New York Central Railroad* (New York, 1866) | A railroad's carelessly set fire burned its shed, then spread to a house. | No liability for the house | Courts can draw a sharp line, though most have not adopted one this rigid for fire spread. |

*Ryan* shows the trade-off. "Stop at the first building" is easy to predict, but it can fit badly when the second house is an obvious risk.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, name the two causation filters. Why can't the first one set the limit alone?

> [!check]- Answer & Why  
> **But-for cause** and **foreseeable scope** (proximate cause), with intervening acts examined under scope. But-for chains run on indefinitely in both directions, so a second test must tie liability to the risk that made the act careless.

> [!question] 2. Discrimination  
> For each, say whether causation likely survives, and which filter decides.
>
> - (a) A driver speeds. Because of the speed, he is under a tree at the instant it falls, injuring his passenger.
> - (b) A pool gate is carelessly left unlatched. A child instead climbs a sound fence on the far side and falls in.
> - (c) A landlord ignores a broken front-door lock for weeks. An intruder walks in and robs a tenant.

> [!check]- Answer & Why
>
> - **(a) Likely fails on scope.** But-for passes, since a slower driver would not have been there. But speeding is careless because it reduces control and stopping ability, not because it changes which tree you are under.
> - **(b) Fails but-for.** A latched gate would have changed nothing about the child's route. The carelessness was real but did no causal work.
> - **(c) Likely survives.** The intervening act is deliberate and criminal, yet keeping intruders out is the reason for the lock. This assumes the landlord had a duty to maintain it and the intruder used that door.
>
> Compare (c) with the deliberate warehouse fire: a criminal act can break one chain and leave another intact. Ask whether it is the very risk the care was meant to guard against.

> [!question] 3. Novel transfer: an agency rule  
> A fire agency requires cardboard to be stored at least 3 meters from any heater, to prevent fires. A shop stacks it 1 meter away. Analyze two separate losses: (i) the cardboard ignites and damages the neighbor's stock; (ii) on another day, the stack topples onto a courier. Which does breaking this rule help prove, and what changed fact would move the line?

> [!check]- Answer & Why  
> **(i)** This is the risk the rule targets. If correct spacing would have prevented the fire, but-for and scope both point to liability.
>
> **(ii)** The spacing rule was about ignition, not falling objects. Even if a stack 3 meters away could not have hit the courier, that is a coincidence of position. The courier would need to show separate carelessness, such as unsafe stacking.
>
> **Changed fact:** if the rule limited stack height to prevent collapse, breaking it could directly support the courier's claim.
>
> **Enforcement:** the agency may be able to penalize the spacing breach even if nothing burns. A private negligence claim still needs harm and causation. How much a rule violation proves about breach varies by jurisdiction.

> [!question] 4. Spiral link: analogy or distinction?  
> An earlier (hypothetical) case held a landlord liable when a tenant fell on a stairway whose light the landlord had carelessly left broken. In your case, the same light is broken, but a ceiling panel drops on a visitor there. Is the earlier case controlling?

> [!check]- Answer & Why  
> **Probably distinguishable.** Both have a duty, a careless failure, and an injury on the stairs. The material difference is causal: darkness contributes to falls, while a panel drops whether the light works or not. That fails but-for, and it lies outside the risk of an unlit stair.
>
> **Changed fact:** the panel had been visibly sagging, and with light the visitor would have seen it and stepped aside. But-for could then pass, and injury from an unseen hazard is a plausible risk of darkness. A separate claim about poor ceiling upkeep should also be examined either way.

### Retention Anchors

**Primitives**

- **But-for cause:** without the breach, no harm.
- **Foreseeable scope:** the harm is the kind of risk that made the act careless.
- **Intervening act:** a later event, which breaks the chain only if it takes over from outside that risk.

**Causal edges**

- Breach → actual contribution (but-for) → harm within foreseen risk → liability.
- Foreseeable at the time of choice → can steer care.
- Changed fact → changed path or risk → possibly a moved line.

**Refuted**

- "A necessary step pays for everything." It meets one requirement only.
- "Any later person's act breaks the chain." Foreseeable responses, and sometimes crimes, do not.
- "Wider liability on paper always means more care." A precaution must have a risk to aim at, and claims must be proved.

**Next Steps**  
Next is ch06.it06, *The Broke Contractor: When Liability Fails to Bite*. Bring one habit with you: after deciding what the rule puts on the bill, ask what happens when someone tries to collect it.
