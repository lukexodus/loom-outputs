## Why Ticked Boxes Do Not Stop a Blast

### Advance Organizer

You have built the parts of this picture already:

- **Texas City:** good injury numbers can sit on top of a deadly process.
- **Independence and dormant failures:** safeguards can share one weakness, or fail silently while waiting to be needed.
- **Bow-tie:** preventive barriers stand before the top event (the moment control is lost), and mitigating barriers stand after it.

This unit answers the next question: **how would you know, today, whether those barriers still work?**

You will use three ideas:

| New idea | Plain meaning |
| --- | --- |
| **Compliance vs. barrier health** | "Did we meet the listed requirement?" is different from "Would this safeguard work right now?" |
| **Leading indicators** | Measurements that can worsen *before* anyone is harmed |
| **Field verification of critical barriers** | Going to the equipment and checking that the most important safeguards actually perform |

An **audit** is a planned check that compares what a site does against a list of requirements.

> [!question] Entry Prediction  
> A chemical plant passes its audit with every item ticked. Which conclusion is justified?
>
> - **A.** Its safeguards will work if needed.
> - **B.** The listed requirements appeared to be met, judged by whatever evidence the auditor examined.
> - **C.** A major accident is now unlikely.
>
> Commit to one, and say what evidence would change your mind.

> [!check]- Answer & Why  
> **B.** An audit result can be no stronger than its questions and its evidence. If the auditor read signed forms, you have learned about the forms. A and C might be true, but the ticks alone do not show it. Evidence that safeguards performed when tested would move you toward A.

### Intuition to Formalism

#### Concrete: one plant, two views

A reactor makes a product through a reaction that releases heat. If it gets too hot, the reaction can run away. Three protections are listed:

1. A **warning lamp** tells the operator the temperature is high.
2. An **interlock** (an automatic cut-off) closes the feed valve if the temperature keeps rising.
3. A **relief valve** opens if the pressure gets too high.

The audit binder is perfect. The control panel is not. The warning lamp flickered at night, so someone taped over it. The interlock kept stopping production, so someone fitted a **jumper wire**: a short wire that connects two terminals so the control system receives a "healthy" signal whatever the sensor says. This is one form of **bypass**, meaning a safeguard has been deliberately switched out.

<!-- tapestry-visual:start id=ch08.it04.v1 -->
![On the left, an audit binder with every box ticked. On the right, a control panel with a taped-over warning lamp and a jumper wire joining two terminals to bypass an interlock.](Attachments/ch08_it04_v1.webp)
*Same plant, same day: the binder records requirements, while the panel shows whether protection can act.*
<!-- tapestry-visual:end id=ch08.it04.v1 -->

Look at **every box ticked** on the left. None of those ticks needs to be a lie:

| Binder item | Tick | What is true at the panel |
| --- | --- | --- |
| Warning lamp fitted? | ✔ Yes | Fitted, but **warning lamp taped** |
| Interlock installed? | ✔ Yes | Installed, but **interlock bypassed** by the **jumper wire** |
| Interlock test signed this year? | ✔ Yes | Signed; the jumper was fitted afterwards |
| Operators trained? | ✔ Yes | Trained to respond to a lamp they cannot see |

#### Representational: what each check can see

```mermaid
flowchart TD
  C["Change in the plant: jumper fitted, lamp taped, part seized"] --> S["Actual state of the barrier"]
  R["Signed forms and records"] --> A["Desk audit result"]
  S -->|"seen only by looking or testing"| F["Field verification result"]
  F --> L["Leading indicators"]
  S --> O["Outcome when the hazard calls on the barrier"]
```

The outcome depends on the **actual state** of the barrier. No arrow runs from that state to the desk audit. A jumper can be fitted without a single form changing.

#### Abstract: the rule

> **A tick is evidence only about the question that was asked, using the evidence that was examined, at the time it was examined.**

So ask of any tick which of these it answers:

| Level | Question | Typical evidence | What it leaves open |
| --- | --- | --- | --- |
| 1. Exists | Is it there? | Drawing, asset list, a glance | Whether it was ever tested |
| 2. Activity done | Was the task carried out? | Signature, work order | What the task found |
| 3. Works | Did it perform as required? | Observed test with a recorded result | Whether it has failed or been changed since |

**Compliance** means meeting a stated requirement. **Barrier health** means the barrier can do its job when called on. A requirement *can* demand level 3 evidence, and then compliance tells you much more. The trouble starts when level 1 or 2 evidence is read as if it were level 3.

### First-Principles Mechanism & Misconceptions

#### Why barriers decay unnoticed

A pump that runs all day announces its own failure: something stops. A **dormant** safeguard does nothing on a normal day, so a working one and a dead one look the same. Its failure stays hidden until a test or a real emergency.

If an interlock is proof-tested (deliberately checked to see that it acts) once a year, and a fault is equally likely to appear at any time, a fault sits hidden for about six months on average. A bypass fitted the day after a test can survive until the next one.

#### Why dead barriers matter: a quick calculation

These numbers are invented to show the logic. Suppose the binder's design assumes each of the three protections fails on 1 demand in 10, and they fail independently. All three fail together on:

$$
\frac{1}{10}\times\frac{1}{10}\times\frac{1}{10}=\frac{1}{1000}\text{ of demands}
$$

Now tape the lamp and jumper the interlock. Assume the operator has no other prompt, so both fail on every demand:

$$
1\times 1\times\frac{1}{10}=\frac{1}{10}\text{ of demands}
$$

The chance of getting through every layer is **100 times larger**, and the binder has not changed. If the layers also share a cause of failure, simple multiplication makes things look safer than they are.

#### Misconception: "Compliance checklists prevent catastrophic accidents"

**Predict.** A fuel tank has a level gauge and a separate high-level switch that should stop filling if the gauge lets the level rise too far. Both are fitted. Is overflow well guarded against?

**Refute.** At the Buncefield fuel depot in England in December 2005, a petrol tank overflowed, a vapour cloud formed and exploded, and more than 40 people were injured. The tank gauge had stuck. It had done so 14 times in the previous few months. The independent high-level switch was installed but could not work: a padlock needed to hold its test lever in the working position had not been fitted. A box asking "Is a high-level switch fitted?" could have been ticked truthfully.

**Repair.** A checklist does not physically stop fuel, cool a reactor or vent pressure. Barriers do. A checklist can *support* a barrier by prompting someone to check it, and its value depends on what that check actually examines.

#### What checklists do well

Do not swing to "checklists are useless." They are good at:

- stopping known steps being forgotten under time pressure or at shift handover;
- making a minimum standard the same across people and sites;
- catching visible gaps, such as a missing guard or a closed escape route;
- leaving a record of who checked what, and when.

**Boundary:** a checklist is weak against hidden faults, against hazards nobody listed, and against changes made after the check.

#### Early signals: leading indicators

A **lagging indicator** counts harm or loss of control after it happens, such as injuries, fires or leaks. A **leading indicator** tracks the condition of the protection while there is still time to act.

| Leading indicator | What decay it can reveal |
| --- | --- |
| Share of proof tests passed **as found** | Safeguards dead between tests |
| Number of active bypasses, and age of the oldest | "Temporary" disabling that has stayed |
| Critical inspections overdue | Flaws growing unexamined |
| Repeat faults on one instrument | A barrier that is becoming unreliable |
| Temporary modifications past their end date | Change escaping management of change |

**As found** means the result recorded *before* anyone cleans, adjusts or repairs the item. If a technician frees a stuck valve and then records "pass," the most useful warning has been erased.

Read indicators with care. A sudden rise in reported bypasses may mean more bypasses, or better reporting. Go and find out which.

#### Field verification of critical barriers

A **critical barrier** is one whose failure would leave little protection against a catastrophic outcome. There are too many items in a plant to test all of them deeply every week, so effort goes to these first.

1. **Pick** them from the bow-tie.
2. **State what "works" means** in measurable terms: "closes the feed valve within 10 seconds of the temperature reaching 120 °C."
3. **Test safely.** Simulate the high-temperature signal; do not overheat the reactor. Use a permit, provide cover while the barrier is being tested, and confirm it is restored afterwards.
4. **Record the result as found.**
5. **Look for bypasses and shared causes**, then assign each defect an owner and a date.

#### Worked example

**Situation.** A site has 30 critical safeguards. Its report says 29 of 30 scheduled tests were signed off on time.

**Step 1: Read what the number measures.**

$$
\frac{29}{30}\approx 97\%
$$

*Why:* this is the share of tasks signed off (level 2). It does not say how many safeguards worked.

**Step 2: Verify a sample in the field.** A team tests 10 of the 30. Seven pass as found, two fail to act, and one has a jumper fitted.

*Why:* only a physical check can reveal a seized part or a bypass.

**Step 3: Compute the health figure.**

$$
\frac{3}{10}=30\%\text{ of the sample could not do its job}
$$

*Why:* a bypassed safeguard counts as failed, however healthy its hardware is. Thirty percent of 30 suggests about 9 across the site, but a sample of 10 gives only a rough estimate.

**Step 4: Act on the gap.** Restore the three, providing interim protection until they work. Test the other 20 promptly. Ask what the three have in common.

*Why:* a shared maintenance method or nuisance-trip problem could disable others too.

**Step 5: Change what is reported.** Add the as-found pass rate and the active bypass count beside the completion rate.

*Why:* completion still matters, because an untested barrier is an unknown. It just cannot stand in for health.

#### Faded example: your turn

> [!question] Complete the check  
> A site's diesel fire pump is a mitigating barrier. The binder says: "Fire pump installed ✔. Weekly engine start signed ✔."
>
> 1. **Given:** these ticks show existence and an activity.
> 2. **You supply:** what does "works" mean for this pump?
> 3. **You supply:** what field test would show it?
> 4. **You supply:** one leading indicator.

> [!check]- Answer & Why  
> 2. It starts when required and delivers enough water at enough pressure, for as long as the fire plan requires. *Why:* the barrier's job is delivering water, and starting is only part of that.  
> 3. A flow test through a test line, measuring flow and pressure and comparing them with the requirement. Also check that the valves to the fire main are open afterwards. *Why:* a pump whose engine starts can still deliver too little because of a blocked inlet, a worn pump or a closed valve.  
> 4. Share of flow tests meeting the requirement as found. *Why:* it can fall while there have been no fires at all.

### Contrasting Cases

| Case | The tick | What the evidence shows | Verdict |
| --- | --- | --- | --- |
| **A. Drain valve before start-up** | "Drain closed ✔" after the operator walks to it and checks its position just before use | A visible state, seen at the time it matters | Checklist fits the job, provided the look is real and the valve position can be read |
| **B. Gas detector** | "Fitted, calibrated this year ✔" | Painters have since covered the sensor in plastic | Record was true; barrier is now dead |
| **C. Welded crane arm** | "Weld inspected ✔" by eye | Eye inspection reliably finds cracks of 10 mm; the critical crack size is 8 mm | Task done, but it cannot reliably catch the crack in time |
| **Non-example** | "400 days without a lost-time injury ✔" | Counts harm to workers that did not happen | Lagging personal-safety figure, **not** a leading indicator of barrier health |

Case C connects to *Finding Flaws Before They Find You*. Suppose an ultrasonic method (sound waves sent into the metal) reliably finds 2 mm cracks. That leaves room between detectable (2 mm) and critical (8 mm). If growth across that range takes 12 months, inspecting every 6 months or less gives two chances to find it. An "inspected" tick needs a capable **method** and a suitable **interval** behind it.

Cases A and B show that the difference is not paper versus no paper. It is whether the evidence still describes the barrier's ability to act when needed.

### Exit Check

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences how a plant can pass an audit while a critical safeguard is dead.

> [!check]- Answer & Why  
> The audit may examine existence and records, while protection depends on the equipment's present condition. A dormant safeguard shows no symptom on normal days, so a fault or bypass can appear without changing any form. Only a look or test capable of detecting that fault will reveal it.

> [!question] 2. Discrimination  
> Which of these tells you most directly about barrier health?
>
> - **A.** 100% of relief valve test work orders closed
> - **B.** 6 of 40 relief valves failed to open at their required pressure, as found
> - **C.** Zero releases last year

> [!check]- Answer & Why  
> **B.** It records whether the barrier could perform, and $6/40 = 15\%$ could not at the required pressure. A measures task completion. C is a lagging result: there may have been no release simply because no demand arose or another layer held.

> [!question] 3. Novel transfer  
> A wood-processing plant handles fine dust that can explode. It has a spark detector that triggers a water spray in the duct, and an explosion vent (a panel designed to burst and release pressure outdoors). Its audit is fully ticked: both "installed," monthly forms signed. A visit finds the detector switched to "isolate" after false alarms, and pallets stacked against the vent.
>
> Classify each barrier as preventive or mitigating (take the top event to be dust igniting inside the equipment). Then give a field check and a leading indicator for each.

> [!check]- Answer & Why  
> **Spark detector and spray:** preventive with respect to ignition, since they aim to put out a spark before it reaches the dust. Check by triggering the detector with its test source under controlled conditions and confirming water flows. Indicators: hours or number of isolations, and share of tests passed as found. Also fix the cause of the false alarms, or the switch is likely to be turned off again.
>
> **Explosion vent:** mitigating, since it limits damage after ignition. Check that the panel is the specified one, is free to open, and discharges into a clear, restricted area. You verify this by inspection, because bursting it would destroy it. Indicator: number of obstructed or damaged vents found per inspection round.
>
> Both "installed" ticks were true. Neither showed that the barrier could do its job that day.

> [!question] 4. Spiral link  
> A report says: "Weld inspections 100% complete. Best injury rate in ten years." Why might neither statement show that a catastrophic failure is unlikely?

> [!check]- Answer & Why  
> "Complete" does not say whether the method could find a flaw smaller than the critical size, whether the right locations were examined, whether the interval allowed for crack growth, or whether findings were fixed. The injury rate is lagging and mainly reflects personal safety. As at Texas City, it can look excellent while process barriers are failing.

### Retention Anchors

**Primitives**

- **Compliance:** a stated requirement was met.
- **Barrier health:** the safeguard can do its job when called on.
- **Leading indicator:** a measurement of protection that can worsen before harm occurs.
- **Field verification:** looking at or testing critical barriers and recording what is found.

**Causal edges**

- Dormant safeguard → no everyday symptom → fault stays hidden until tested or demanded.
- Bypass or decay → barrier state changes → paperwork may stay the same.
- Dead layers → more demands get through → catastrophe becomes more likely.
- As-found testing → visible weakness → chance to repair before a real demand.

**Refuted misconception**

- "Compliance checklists prevent catastrophic accidents." Working barriers prevent or limit them. Checklists help when their questions and evidence reach the barrier's real ability to act.

**One question to carry:** *What did someone actually see this safeguard do, and when?*
