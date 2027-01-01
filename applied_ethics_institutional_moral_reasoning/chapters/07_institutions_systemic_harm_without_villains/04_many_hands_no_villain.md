## Many Hands, No Villain

### Advance Organizer

You can already map a case (who decides, what they can do, who is affected) and spot a **principal–agent problem**, where someone acting for another has different information or incentives.

This unit handles a harder situation. Someone is badly hurt, you examine each person involved, and every choice looks reasonable. The usual search for the wrongdoer comes up empty, yet the harm is real and may happen again.

| Where you have been | This unit | What it lets you do |
| --- | --- | --- |
| Judging one person's choice | Judging a harm built from many choices | Separate cause, blame and repair |
| Why one person stays quiet | Why responsibility is hard to place even when people do their jobs | Stop "no villain" from ending the discussion |

### Entry Prediction

> [!question] Entry Prediction  
> Mr. Okafor, 81 and living alone, is **discharged** (sent home from hospital) on a Friday evening. He has been given a new blood thinner. His old one is still in his kitchen cupboard. He takes both, and on Sunday he is rushed back with internal bleeding.
>
> - The **bed manager** had asked wards to free beds by evening, because sick people were waiting on trolleys in the emergency department.
> - The **doctor** signed him out as medically stable, which he was.
> - The **pharmacist** handed over the new pills with the required leaflet.
> - The **nurse** asked, "Do you have support at home?" He said, "My daughter visits." This was true: she visits on Wednesdays.
> - A **finance lead** had earlier ended weekend home visits to pay for more daytime ward nurses.
> - The **discharge software** showed "complete" once every box was ticked.
>
> Before reading on, write down: (1) Who is to blame? (2) Does anyone have to fix anything?

> [!check]- Answer & Why  
> A defensible starting answer is this: on these facts, no one is clearly to blame (the nurse's question is debatable), but several people and the hospital itself do have to fix things.
>
> If you picked one culprit, check whether that person knew what you know. You see the whole story, and each of them saw one slice. If you answered "nobody has to fix it," notice that the next patient like Mr. Okafor faces the same setup next Friday.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The picture

```mermaid
flowchart LR
    B["Bed manager: evening target"] --> G1["Friday evening discharge"]
    D["Doctor: medically stable"] --> G1
    P["Pharmacist: pills and leaflet"] --> G2["Pill change not understood"]
    N["Nurse: ticks support at home"] --> G3["No alert that he is alone"]
    S["Software: all boxes ticked"] --> G3
    F["Finance: weekend visits ended"] --> G4["No one checks before Monday"]
    G1 --> G4
    G2 --> H["Both pills taken: bleeding"]
    G3 --> H
    G4 --> H
```

No arrow says "decide to harm Mr. Okafor." The harm comes from how the pieces fit together.

This is the **problem of many hands**: when many people contribute to an outcome, it becomes hard to say who is responsible for it. The political philosopher Dennis Thompson used this name in discussing public officials.

The harm here is also **structural**. A **structural harm** is one produced by the ordinary working of roles, rules and incentives, with many people acting in accepted ways and no one aiming at the result.

#### Step 2: Count it

One case looks like bad luck, so count many. These figures are invented for illustration.

- Out of 1,000 Friday-evening discharges, 200 patients go home to an empty house.
- 1 in 10 of those misunderstand a medicine change: $200 \div 10 = 20$.
- Without a weekend visit, half of those are seriously harmed: $20 \div 2 = 10$.
- If a visit would catch 8 of those 10, only $10 - 8 = 2$ would be harmed.

So the arrangement produces about 8 extra injured people per 1,000 discharges. A nurse who handles 100 such discharges might see only one of the 10 harms, which would look like a one-off. **A harm can be unpredictable for each person and predictable for the system.**

#### Step 3: Worked example

**Map the case first.** The affected people include Mr. Okafor, his daughter, future patients who live alone, and the patients waiting in the emergency department. That last group explains why the evening target is not foolish. Holding all 200 lone patients from Friday to Monday would use $200 \times 3 = 600$ extra bed-nights.

Now ask three **separate** questions.

**Question A: Who caused it?** Change one link, keep the rest fixed, and see whether the risk changes. This is controlled case variation.

| Change | Does the risk fall? | So it is a cause? |
| --- | --- | --- |
| Weekend visit exists | Yes, from 10 to 2 per 1,000 | Yes |
| Nurse asks "Who will be there *tonight*?" | Yes, if the answer triggers help | Yes |
| Patient explains the pill change back in his own words | Yes, the confusion can be caught | Yes, the missing step mattered |
| Doctor, with the same information, is kinder | No | Kindness was not the issue |

The reasoning: causing is about making a difference to what happens. It says nothing yet about fault. Several people can each be a cause.

**Question B: Who is blameworthy?** A working test asks all three of these:

1. Did they know, or should they reasonably have known, the risk?
2. Did they have a realistic alternative at an acceptable cost?
3. Did they lack a good enough reason for what they did?

The doctor did not know he would be alone, so fails test 1. The finance lead bought real safety with the money, and no one had counted harms by day of discharge. The nurse could have asked a sharper question, but the form asked only the vague one. Reasonable people can disagree about her share.

The reasoning: blame is a judgment about a person's conduct *given their position at the time*. Hindsight does not count.

**Question C: Who must now repair it?** This is **forward-looking responsibility**: a duty to act so that things are put right and do not recur, which you can have without having done wrong. Its partner, **backward-looking responsibility**, means answering for what already happened, including blame.

The philosopher Iris Marion Young argued that people who take part in the processes producing structural injustice share a forward-looking responsibility to change them. Useful guides to who owes more are contribution, power to change things, benefit from the arrangement, and ability to act with others.

| Who | Why they owe something | A concrete repair |
| --- | --- | --- |
| Hospital as an institution | Runs the whole arrangement | Explain and apologise to him, fund his aftercare |
| Finance lead | Power over resources | Price a weekend phone call or visit for lone patients |
| Bed manager | Benefits from fast discharge | Exempt high-risk patients from the evening target |
| Nurse | Sees patients up close | Ask who will be there tonight |
| Software team | Shapes what "complete" means | Keep the case open until home support is named |
| Pharmacist | Controls the medicine handover | Have patients explain changes back and say what to do with old pills |

#### Step 4: The invariant rule

> **Trace the harm to the decisions and gaps that produced it. Then answer cause, blame and repair separately, because the three lists of names need not match.**

| Question | Looks | Depends mainly on |
| --- | --- | --- |
| Who caused it? | Backward | Whether changing their act changes the outcome or its chance |
| Who is blameworthy? | Backward | Knowledge, alternatives, justification |
| Who must repair it? | Forward | Connection, power, benefit, ability to act together |

#### Faded example

> [!question] Your turn: the attendance flag  
> A school buys software that flags students "at risk of dropping out," mainly from lateness records. The maker built it from past school data. The head adopts it to get help to students early. Teachers enter lateness as the rules require. A counsellor, short of time, moves flagged students into a catch-up class that skips advanced subjects. Students with long bus rides are flagged far more often and lose access to those subjects.
>
> Given: **cause** includes the choice of lateness as a proxy, the recording, and the class placement.
>
> Fill in: (1) Is the teacher blameworthy? (2) Name two holders of forward-looking responsibility and why. (3) What is the value trade-off?

> [!check]- Answer & Why
>
> 1. Probably not, if the teacher recorded accurately and had no way to know the records fed a placement that harmed students. A teacher who knew and could raise it cheaply would be in a different position.
> 2. The head (power to change how flags are used) and the software maker (shaped what counts as "risk"). The counsellor also qualifies, having contributed directly. None of this requires first proving fault.
> 3. Early help for struggling students against fair access to opportunity. Lateness is a **proxy measure** partly tracking bus distance, and student records are now being used to steer placement, which raises a question of **function creep**.

### First-Principles Mechanism & Misconceptions

#### Why many hands produce this

| Feature | How it hides the harm |
| --- | --- |
| Divided roles | Each person owns a task, and no one owns the whole patient |
| Divided information | The risk appears only when facts held by different people are combined |
| Local rules and incentives | Meeting your own target can push risk onto the next person |
| Spread-out results | Each worker sees too few cases to notice a pattern |

The problem of many hands differs from **diffusion of responsibility**, which you met when asking why decent colleagues stay quiet. Diffusion is about a person who sees something and feels less bound to act because others are there. Many hands can arise even when everyone is attentive and no one sees anything wrong.

#### Misconception 1: "Every serious harm has a villain"

> [!question] Predict  
> Fill every role with the most caring person you know, with the same information, time, rules and targets. Does Mr. Okafor's harm become impossible?

> [!check]- Answer & Why  
> **Refute:** No. A caring doctor still does not know the daughter comes only on Wednesdays. A caring nurse still has no weekend visit to book. Care might prompt a better question, but it does not supply missing information or services by itself.
>
> **Repair:** Ask "What arrangement made this likely?" as well as "Who did wrong?" Some harms do have villains. "Structural" is a finding you reach by tracing, never a starting assumption.

#### Misconception 2: "If nobody is to blame, nobody has to fix it"

> [!question] Predict  
> A storm, which no one caused, drops a branch across the entrance to your clinic. Do you have any duty to deal with it?

> [!check]- Answer & Why  
> **Refute:** Yes. You run the entrance, you can act, and people will be hurt if you do not. Duty to act does not wait for guilt. The hospital's case is stronger still, since it helped produce the risk.
>
> **Repair:** "I am not to blame" answers only Question B. Question C is still open. Once someone takes on a repair duty, or clearly has one and knows the risk, ignoring it *can* make them blameworthy later.

#### Three more shortcuts to refuse

> [!question] Predict: true or false?  
> (a) "Our staff all mean well, so our system is safe."  
> (b) "One strict rule would settle this: no Friday-evening discharge for anyone living alone."  
> (c) "If two people disagree about the finance lead, one of them has the facts wrong."

> [!check]- Answer & Why  
> **(a) False.** Every person in the chain could have meant well. Intentions describe what people aim at. Outcomes also depend on information, incentives and gaps.
>
> **(b) False.** The rule protects lone patients but uses beds that emergency patients need, and may override a patient's wish to go home (**autonomy** against protection). A rule can be a good choice, but someone must still justify the trade-off it makes.
>
> **(c) False.** **Stipulation test:** let both agree on every number. One may still hold that more daytime nurses, helping many patients, justified the cut. The other may hold that people who depend entirely on follow-up get priority. That is a **value disagreement**.

#### When "the system did it" is not enough

Many hands do not erase individual blame when someone knew of the risk and had a reasonable way to reduce it, ignored a clear warning, hid information, or built the arrangement to profit while keeping their own role out of sight.

Suppose the finance lead had received a report showing the Friday harms and filed it unread. Question B now has a much stronger answer for her, while the rest of the chain stays as before. Watch for **motivated reasoning**: "it's the system" is tempting to anyone who would prefer not to look at their own part.

#### What the moral frameworks see

| Framework | Question it presses here | What it may miss here |
| --- | --- | --- |
| Consequentialism | Which arrangement leaves the fewest harmed overall? | May load repair on whoever can do most, however demanding or unfair |
| Deontology | Was anyone's right or a duty owed to him neglected? | Each listed duty can be met while he is still failed |
| Virtue ethics | Did people notice what a wise professional would notice? | Good character alone does not create a weekend service |
| Care ethics | Who was looking after this dependent person as a whole? | Waiting strangers may get less weight than the patient in view |
| Contractualism | Could a lone patient reasonably reject this discharge arrangement? | Waiting patients have reasons too, so the balance stays disputed |

### Contrasting Cases

| Case | What happens | Diagnosis | Deciding feature |
| --- | --- | --- | --- |
| **Falling water table** | 300 farms each pump within their permits, and wells are expected to run dry in 30 years | Structural harm with many hands, across generations | Each withdrawal is allowed, but the total is destructive |
| **Delivery deadlines** | Dispatch software sets tight times, managers reward speed, couriers speed, injuries rise | Structural harm, possibly with some blame | Incentives push many reasonable people toward risk |
| **Forged inspection** (non-example) | A manager fakes a lift safety record to earn a bonus, and others file it in good faith | Individual wrongdoing carried by many hands | One person knowingly chose the deception |
| **Lightning strike** (non-example) | Lightning injures a hiker under a clear forecast | Bad luck | No arrangement of roles or incentives made it likely |

The water case adds **future stakeholders**, who cannot object and did not cause anything. It is also a **collective action problem**: one farm that pumps less bears the cost and barely changes the result. Forward-looking responsibility therefore points toward acting together, for example by agreeing on a shared pumping limit.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory: why can a serious harm occur when each decision is defensible? What three questions must you keep apart?

> [!check]- Answer & Why  
> Roles, information, incentives and results are split among many people. Each choice makes sense from its own position, while the combination creates a risk no one sees or owns. Keep apart **who caused it**, **who is blameworthy** and **who must repair it**. They rely on different evidence, so their answers can differ.

> [!question] 2. Discrimination  
> Classify each: (a) Five staff each see a broken bed rail and assume someone else reported it. (b) A supervisor deletes the report about the rail to keep a safety award. (c) Separate teams each save a little on maintenance within their budgets, and over years rails begin to fail.

> [!check]- Answer & Why
>
> - **(a) Diffusion of responsibility.** People noticed and held back because others were there.
> - **(b) Individual wrongdoing.** A knowing act with a self-serving aim.
> - **(c) Structural harm with many hands.** Allowed local choices add up to a danger.
>
> One real case could contain all three, so test each link.

> [!question] 3. Novel transfer  
> A hospital with too few intensive care beds uses software for **triage** (deciding who gets scarce care first). It ranks patients by predicted chance of survival. A committee adopted it to save the most lives and to stop favouritism. Patients from a poor district, where clinics have been underfunded for years, arrive with more untreated illness. They score lower: 40 in 100 get a bed, against 60 in 100 from elsewhere. Every nurse enters data correctly.
>
> Diagnose it: trace the contributors, separate cause, blame and repair, and name the competing values and one institutional tension.

> [!check]- Answer & Why  
> **Trace:** past clinic funding, worse health on arrival, the survival score, the committee's adoption and accurate data entry.
>
> **Cause:** all can contribute. The score did not create the illness, but it turns earlier disadvantage into lower access to beds.
>
> **Blame:** not shown for nurses. For the committee it depends on whether it knew or should have checked the district gap, and what alternatives it had. A 40 versus 60 gap is a reason to investigate, and does not by itself prove the score wrong.
>
> **Repair:** the committee and hospital can measure the gap and reconsider the rule. Health funders have the power to improve district clinics. Neither duty waits for a finding of guilt.
>
> **Values:** a **maximizing rule** (most lives) against **priority to the worst off** and **equal chance**. More facts about the score can inform this choice but cannot settle which value should win.
>
> **Institutional tension:** if the hospital is judged mainly on survival rates, it has an incentive to keep ranking this way. Funding for clinics and care in the hospital may also sit with different bodies, so each can treat the gap as the other's problem.

> [!question] 4. Spiral link  
> Return to Mr. Okafor. (a) Name an affected group that was not in the room when he was discharged. (b) The nurse now says, "I wondered about his old pills, but assumed pharmacy had it covered." How does this change your diagnosis?

> [!check]- Answer & Why  
> (a) Emergency patients waiting for a bed, or future patients who live alone. Both are affected by any new discharge rule, so leaving them out distorts the trade-off.
>
> (b) Now diffusion of responsibility is present. She had a specific concern and a cheap option: ask the pharmacist. Her blameworthiness rises, depending on how clear the worry was and what pressure she was under. The wider structure still needs repair, so her share does not cancel anyone else's.

### Retention Anchors

**Primitives**

- **Problem of many hands:** many contributors make responsibility hard to place.
- **Structural harm:** ordinary roles, rules and incentives combine to hurt people whom no one aimed to hurt.
- **Forward-looking responsibility:** a duty to repair and prevent that does not require guilt.

**Causal edges**

- Split roles and information → no one sees the whole risk.
- Local targets → risk is pushed to someone else's step.
- Rare harm per worker → the pattern stays hidden until someone counts.
- Knowledge of the pattern → carrying on unchanged becomes a choice that needs justification.

**Refuted**

- "There must be a villain." Trace before deciding.
- "No blame means no duty." Blame and repair are different questions.
- "We meant well." Good intentions do not close gaps.
- "A rule will settle it." A rule also makes a trade-off.
- "Disagreement means a factual error." People can share the facts and weigh them differently.
