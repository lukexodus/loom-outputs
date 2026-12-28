## Skier Hits Snow Cannon: Victim Care, Shared Fault, and Waivers

### Advance Organizer

**Where you are:** Chapter 6 treats accident rules as prices on harm. Earlier units asked how those prices change what the **injurer** (the one who causes harm) does.

**What you already have:**

- **Strict liability** (the flooded mine): the injurer pays for harm even after taking reasonable care.
- **Bluff clauses** (the non-refundable deposit): a contract can print a term that a court would refuse to enforce.

**The problem this unit solves:** Most accidents have two people who could have prevented them. A good analysis predicts what **both** will do, divides the money when both slipped, and checks whether a signed paper changes the answer.

> [!question] Entry Prediction  
> A snow cannon (a machine that sprays artificial snow) stands beside a ski trail. A new rule says the resort pays in full for **every** collision with it, however fast the skier was going. Compared with making the resort pay only when it was careless, will this stricter rule produce fewer serious injuries? Commit to yes or no, and name the behavior that drives your answer.

> [!check]- Answer & Why  
> **Not necessarily, and in the model below it produces more.** The resort still has a reason to pad the cannon. A skier who expects full payment for any injury gains no money by slowing down. The stricter rule raises one side's reason for care and lowers the other's.
>
> Real skiers still fear pain that money cannot undo, so the effect is likely weaker in life than in the model. Its direction is the point.

---

### Concrete-to-Abstract Model

#### The case

Nia is skiing fast near dusk. She clips an unpadded snow cannon at the trail's edge and breaks her leg badly.

<!-- tapestry-visual:start id=ch06.it04.v1 -->
![A skier heads toward a snow cannon beside a trail. Labels show padding and marker controlled by the resort, and speed and path controlled by the skier.](Attachments/ch06_it04_v1.webp)
*One collision, two sets of hands on the controls.*
<!-- tapestry-visual:end id=ch06.it04.v1 -->

The resort controls the **padding** and the **warning marker**. Nia controls her **speed** and her **line** (the path she picks). This is the first new idea:

> **Two-sided precaution:** both injurer and victim can spend effort or money to lower expected harm.

#### Put numbers on it

Treat all skiers passing this cannon as one "skier side" making one choice.

- Padding costs the resort **$600** per season.
- Slowing down costs skiers **$400** of lost fun per season (what they would pay to keep their speed).
- A serious injury costs **$100,000**.

The chance of a serious injury in a season depends on **both** choices. A 4% chance means that in 100 similar seasons, about 4 have one.

| Chance, and expected harm | Skiers go fast | Skiers slow down |
| --- | --- | --- |
| **No padding** | 4% → $4,000 | 2\% → $2,000 |
| **Padding** | 1.5% → $1,500 | 0.5\% → $500 |

Now add the cost of the precautions to the expected harm:

$$
\text{Total cost} = \text{resort's precaution} + \text{skiers' precaution} + P \times L
$$

| Who takes care | Total cost per season |
| --- | --- |
| Neither | $4,000 |
| Skiers only | $400 + $2,000 = $2,400 |
| Resort only | $600 + $1,500 = $2,100 |
| **Both** | $1,000 + $500 = **$1,500** |

Both should take care, because each precaution still saves more than it costs after the other is in place.

#### Which rule gets both to do it?

Each side asks one question: **"Given what the other side does, does my precaution save *me* more than it costs *me*?"**

Assume for now that payment fully makes up for an injury and that courts judge carelessness correctly. **Negligence** means the injurer pays only if it failed to take reasonable care (here, failed to pad).

| Rule | Resort pads? | Skiers slow? | Total cost | Why |
| --- | --- | --- | --- | --- |
| Resort never pays | No | Yes | $2,400 | Padding saves the resort nothing |
| Strict liability, skier's conduct ignored | Yes | **No** | $2,100 | Skiers are paid either way |
| Strict liability, but a careless skier gets nothing | Yes | Yes | $1,500 | Going fast forfeits payment |
| Negligence | Yes | Yes | $1,500 | Padding frees the resort from paying, so skiers hold the remaining risk |

Look at the last row. Under negligence, a careful resort pays nothing, so skiers slow down to protect themselves ($400 spent saves $1,000). Rules about victim fault matter most when **both** sides have slipped, and then they decide who gets how much money.

> **Invariant:** A rule gives someone a money reason to take care only if taking care changes what that person expects to lose.

#### When both slipped: the fault rules

This is the second new idea.

- **Contributory fault:** any carelessness by the victim means the victim gets **nothing**.
- **Comparative fault:** the victim's payment is **reduced** by the victim's share of the blame.

With damages (the money value of the harm) $D$ and victim's share $s$, the recovery $R$ is:

$$
R = D \times (1 - s)
$$

| Version | What the victim gets |
| --- | --- |
| Contributory | Nothing if $s$ is above zero |
| Pure comparative | $D \times (1-s)$, however large $s$ is |
| Modified, 50% bar | $D \times (1-s)$ if $s$ is below 50%, otherwise nothing |
| Modified, 51% bar | $D \times (1-s)$ if $s$ is 50% or less, nothing from 51% |

Across the United States, more than 30 states take a modified approach, roughly a dozen the pure one, and only a handful keep contributory negligence. The Philippines has no printed percentage cutoff: under Civil Code Article 2179, a victim whose carelessness merely added to the harm can still be paid, at an amount the court trims, while one whose own negligence was the chief cause gets nothing. [justia](https://justia.com/injury/negligence-theory/comparative-contributory-negligence-laws-50-state-survey)[projectjurisprudence](https://www.projectjurisprudence.com/2021/06/contributory-negligence-art-2179-ncc.html)

The share $s$ is a judgment made by a judge or jury (a panel of ordinary citizens). No formula produces it.

#### When the victim holds the loss anyway: assumed risk and waivers

This is the third new idea. The victim may have **accepted the risk** in one of two ways.

1. **By taking part.** Some dangers come with the activity, such as ice or other skiers.
2. **By signing.** A **waiver** (also called a release) is a contract term giving up the right to sue.

Statutes can spell out the first. In Michigan, skiers take on the sport's built-in dangers so far as these are obvious and necessary. The listed examples reach snowmaking gear, but only when it is properly marked or plainly visible. The same law tells operators to flag snowmaking hydrants on ski runs with a sign or other warning, and tells skiers to keep their speed and direction under reasonable control. That is two-sided precaution written into a statute. [caselaw.findlaw.com +3](https://caselaw.findlaw.com/court/mi-supreme-court/1451334.html)

Notice the **any-of** condition: marked **or** visible. The sentence about accepted dangers says nothing about padding.

```mermaid
flowchart TD
    A["Skier is hurt"] --> B{"Danger built into the sport under local law?"}
    B -- Yes --> S["Skier bears loss: assumed risk"]
    B -- No --> C{"Was the resort careless?"}
    C -- No --> N["Skier bears loss"]
    C -- Yes --> D{"Waiver enforceable for this kind of fault?"}
    D -- Yes --> W["Skier bears loss: waiver"]
    D -- No --> E{"Was the skier careless too?"}
    E -- No --> F["Resort pays in full"]
    E -- Yes --> G{"Which fault rule?"}
    G -- Contributory --> H["Skier gets nothing"]
    G -- Modified --> I["Reduced award, or nothing past the cutoff"]
    G -- Pure --> J["Award reduced by skier's share"]
```

This path follows a negligence claim. Run the questions **in order**: a fault split is reached only if no earlier gate has already stopped the claim.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: Nia's claim

**Facts for a made-up state:** The cannon was half buried and unmarked. Nia was skiing too fast. Her damages are $80,000. The court will not enforce her season-pass waiver for this claim. The jury puts 70% of the fault on the resort and 30% on Nia.

| Step | Reasoning | Result |
| --- | --- | --- |
| 1. Built-in risk? | This state excuses only marked or visible equipment, and this cannon was neither | Claim continues |
| 2. Resort careless? | It failed to mark a hidden hazard | Yes |
| 3. Waiver? | Stated as unenforceable here | Claim continues |
| 4. Nia careless? | Too fast for the conditions, share 30% | A fault rule applies |
| 5. Compute | $\$80{,}000 \times (1 - 0.30)$ | **$56,000** under pure or either modified rule |
| 6. Compare | Contributory fault bars any careless victim | **$0** |

**Test the edge.** Change Nia's share to exactly 50%. Pure comparative gives $40,000. The 51\% bar also gives $40,000. The **50% bar gives $0**.

One percentage point, from 49% to 50%, moves her from $40,800 to nothing under that rule. It is a bright line laid over a fuzzy judgment, so both sides have a strong reason to fight about that one point.

#### Faded step: the cliff and a settlement offer

> [!question] Your turn  
> Damages are $120,000. Nia's lawyer estimates a 60\% chance the jury sets her share at 40\%, and a 40\% chance it sets her share at 50\%. The resort offers $50,000 to settle (end the case by agreement).
>
> 1. Find her expected recovery under the **50% bar**.
> 2. Find it under the **51% bar**.
> 3. Ignoring legal fees and dislike of risk, under which rule does the offer beat going to trial?

> [!check]- Answer & Why  
> **50% bar:** $0.60 \times \$72{,}000 + 0.40 \times \$0 = \$43{,}200$
>
> **51% bar:** $0.60 \times \$72{,}000 + 0.40 \times \$60{,}000 = \$67{,}200$
>
> The $50,000 offer beats trial only under the **50% bar**.
>
> **Why:** The injury and the evidence are identical. Moving the cutoff by one point changes what Nia can expect at trial by $24,000, so it changes what she should be willing to accept. The rule shapes outcomes even in cases that never reach a judge.

#### Misconception 1: "Only the injurer's incentives matter"

Go back to the strict liability row that ignores the skier. The resort behaves well, yet the chance of serious injury is 1.5% instead of 0.5%. The missing precaution belongs to the **victim**.

This is the borrowed camera in the river again: the loss must land on someone, and where it lands changes who is careful next time. A rule that is stricter on one side does not automatically make everyone more careful.

#### Misconception 2: "A signed waiver removes all liability"

Return to your gym-waiver audit. The words "releases the resort from all liability for any injury" are only the law on paper.

| Place and rule | What happens to a waiver |
| --- | --- |
| Vermont, court decision (1995) | In *Dalury v. S-K-I*, a ski pass release covering the resort's negligence was struck down as against public policy [law.counselstack.com](https://law.counselstack.com/opinion/spencer-v-killington-ltd-vt-1997) |
| California, court decision (2007) | A release cannot excuse future gross negligence (extreme carelessness), as a general rule [cases.justia.com](https://cases.justia.com/california/supreme-court/s141643.pdf) |
| Oregon, court decision (2014) | In *Bagley v. Mt. Bachelor*, a ski area's advance release was held unconscionable (too unfair to enforce) [schwabe](https://www.schwabe.com/newsroom-publications-13621) |
| Oregon, statute (2026) | The legislature changed course: clear, voluntary releases can now cover ordinary negligence in recreation, for claims arising from April 7, 2026 [oregonlegislature](https://www.oregonlegislature.gov/bills_laws/lawsstatutes/2026orlaw0132.pdf) |

Even the Oregon statute stops well short of "all liability". A release still cannot reach gross negligence, reckless or deliberate wrongs, breaches of safety law that count as negligence, or upkeep of safety equipment the operator provides, among other exceptions. [oregonlegislature](https://www.oregonlegislature.gov/bills_laws/lawsstatutes/2026orlaw0132.pdf)

The opposite shortcut, "waivers are worthless", is also wrong. Where a court or statute allows it, a signature can end an ordinary negligence claim completely.

**Three-question audit of a waiver:**

- **Who pays?** If enforced, the skier, even when the resort was careless.
- **How is it sidestepped?** The skier argues that the fault was too serious, the wording unclear, or the claim of a kind that cannot be waived.
- **What happens in practice?** The outcome depends on place and date. An unenforceable clause may still work as a bluff on a reader who believes it.

---

### Exit Check (Production & Transfer)

> [!question] The climbing gym  
> A state has a waiver statute with the same exceptions as Oregon's, described above, and uses the **51% bar**. A gym skips the scheduled inspection of an auto-belay (a device it supplies that catches a falling climber). Sam skips his own clip check. He falls and suffers $50,000 in damages. A jury puts 75% of the fault on the gym and 25% on Sam.
>
> Sam had signed: *"Member releases the Gym from all claims of every kind, including gross negligence."*
>
> 1. Does the waiver block Sam's claim about the skipped inspection?
> 2. What does Sam recover? What would he recover under contributory fault?
> 3. A lawmaker proposes: "Gyms pay for every fall, whatever the climber did." Explain the likely effect on behavior.

> [!check]- Answer & Why  
> **1. No.** Upkeep of safety equipment the gym supplies is excluded from what a release can cover. The words about gross negligence also reach further than the statute allows. In Oregon's version, legislative staff explain that an overbroad release can be read as enforceable to the extent the measure permits, so it may still block other ordinary negligence claims.  
> [apps.oregonlegislature.gov](https://apps.oregonlegislature.gov/liz/2026R1/Downloads/MeasureAnalysisDocument/95548)  
> **2.** $\$50{,}000 \times (1 - 0.25) = \$37{,}500$. Sam's 25% is below the cutoff. Under contributory fault he recovers **$0**, because any carelessness bars him.
>
> **3.** Gyms gain a strong reason to inspect. Climbers who expect full payment lose a money reason to check their clips, although fear of injury remains. Expected harm can stay higher than under a rule that asks care of both. Gyms might also cut how much climbing they offer or raise prices, since they pay even when careful.
>
> **Why this transfers:** You ran the same sequence in a new setting: check what the signature can legally reach, split the fault, then ask what each side gains by taking care.

---

### Retention Anchors

**Core primitives**

- **Two-sided precaution:** injurer and victim can both reduce expected harm.
- **Contributory fault:** a careless victim gets nothing.
- **Comparative fault:** recovery is $D \times (1-s)$, sometimes with a cutoff.
- **Assumed risk:** the victim holds the loss for dangers built into the activity.
- **Waiver:** a signed surrender of claims, with legal limits.

**Causal edges**

- Full payment regardless of conduct → weaker victim care.
- A victim-fault defense under strict liability → a reason for victim care returns.
- Negligence with a careful injurer → the victim holds the remaining risk and has a reason for care.
- A sharp fault cutoff → large money swings from one point → harder fighting and different settlements.

**Boundary conditions**

- The model assumes money fully repairs an injury. It often does not.
- It assumes courts set and apply the care standard correctly. They can err.
- It covers care level. **Activity level** (how much snowmaking, how many ski runs) needs a separate check.
- Waiver and fault rules differ by place and change over time, so read the current statute and cases before deciding a real dispute.
