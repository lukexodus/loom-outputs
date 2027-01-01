## Audit an Unseen Accident Report

### Advance Organizer

**Goal.** You will take an accident or failure report you have never seen and judge three things unaided: what the material could not withstand, whether the manufacturing choice made sense, and which safeguards were missing or hollow. Then you will judge whether the proposed fixes would prevent a repeat.

**When to use this.** Use it after an event or near miss, when someone hands you a report and a list of actions. It is not a procedure for handling a live emergency.

**What you already have**

| Earlier unit | One-line refresher |
| --- | --- |
| Which Safeguard Is Stronger? | Removing or physically controlling a hazard usually beats relying on people to remember a rule. |
| Independent or Illusory? | Two safeguards that share a sensor, power supply or person can fail together, and an untested dormant one may already be dead. |
| The Bow-Tie | Preventive barriers act before the **top event** (the moment control is lost), and mitigating barriers limit harm after it. |
| Why Ticked Boxes Do Not Stop a Blast | A completed form shows that a form was completed, not that the safeguard works. |
| Challenger and the Cold Seal | A deviation that causes no harm many times starts to be treated as safe. |
| Failure Detective | Match the physical evidence to a mechanism, and separate the final trigger from the root cause. |
| Swiss Cheese | An active error at the sharp end passes through latent holes made earlier by design and management. |

> [!question] Entry Prediction  
> *All reports in this unit are invented for practice.*
>
> **Report A.** A lifting bracket broke and a 1.8 t die (a heavy steel forming tool) fell 1 m from a press setter. Maintenance had made the bracket 8 months earlier by welding two plates of higher-strength steel into an L shape with a sharp inside corner. The original had been machined from one piece, with a rounded inside corner. The bracket made about 150 lifts a day. The broken surface shows curved "beach marks" spreading from the edge of the weld.
>
> **Proposed actions:** (1) retrain the riggers (the people who attach loads), (2) add a pre-lift checklist, (3) use an even stronger steel.
>
> Suppose all three are carried out perfectly. What happens to the next welded bracket?

> [!check]- Answer & Why  
> It will most likely crack again on a similar timescale.
>
> The beach marks point to **fatigue**: a crack that grew a little with each lift. The riggers did not design or weld the bracket, and they are unlikely to see a hairline crack under paint. A stronger steel does little for the fatigue life of an as-welded joint, because the sharp weld edge and its small flaws control the life. None of the three actions touches the reason the bracket broke.

### Conceptual Why + Worked Example

#### Why a procedure is needed

A report usually tells the story in time order and stops at the last human action. If you stop there too, the fix becomes "that person should be more careful." The procedure below makes you look sideways, at every safeguard that *should* have interrupted the story, and backwards, at why each one could not.

It rests on three new ideas.

- **Barrier-gap reconstruction:** for each safeguard, rebuild the difference between what it was *meant* to do and what it *could actually do* on the day.
- **Immediate vs. systemic causes:** an **immediate cause** is a condition or action present at the event that directly produced it or its harm. A **systemic cause** is a standing rule, decision, design or resource shortage that created or tolerated that condition.
- **Testing recommendation strength:** question each proposed action before accepting it, instead of counting how many there are.

```mermaid
flowchart TD
    A["1. Name the hazard and top event"] --> B["2. Match evidence to mechanism"]
    B --> C["3. Reconstruct each barrier gap"]
    C --> D["4. Sort immediate and systemic causes"]
    D --> E["5. Screen material, process and tolerance choices"]
    E --> F["6. Test each recommendation"]
    F -->|"A cause or gap is left open"| G["Write a stronger action"]
    G --> F
```

#### Worked example: the rest of Report A

> - Each lift puts an average stress of 80 MPa on the critical section. The peak factor (peak ÷ average) is about 1.5 for the rounded original and about 3 for the welded corner.
> - The plant works 21 days a month.
> - The original had a 5-week lead time and no spare existed. Maintenance recorded the welded part as "like-for-like," so nobody reviewed it.
> - An annual visual inspection, 3 months after fitting, was ticked "lifting gear OK."
> - A floor line marks the drop zone, but the press control panel sits inside it.

**Step 1. Hazard and top event.** The hazard is a heavy load held in the air. The top event is loss of control of that load.  
*Why first:* it fixes the middle of the bow-tie, so every barrier can be placed before or after it.

**Step 2. Evidence to mechanism.** The peak stresses are:

$$
\text{original: } 1.5 \times 80 = 120 \text{ MPa} \qquad \text{welded: } 3 \times 80 = 240 \text{ MPa}
$$

The number of lifts is $150 \times 21 \times 8 = 25{,}200$. Suppose fatigue data for a weld of this quality at this stress give roughly 20,000 to 40,000 lifts to failure. The observed life fits. Beach marks starting at the weld edge also fit, and so does a small final break area, which indicates that the average load was modest when the bracket finally snapped.

*Why:* the last lift was the **trigger**. The doubled peak stress at a welded corner is the physical **root cause**. Still needed: examination of the weld for starting flaws, and confirmation of which steel was used.

**Step 3. Barrier-gap reconstruction.** Give each barrier one status: **absent**, **defeated** (present but bypassed), **failed** (tried and did not work), **incapable** (could never have stopped this), **worked**, or **unknown**.

| Barrier | Meant to | Actually | Status |
| --- | --- | --- | --- |
| Controlled drawing (preventive) | Make replacements match the design | Part was copied by shape, without the rounded corner | Absent in practice |
| Change review (preventive) | Have a competent second person check any design change | "Like-for-like" label skipped it | Absent |
| Periodic inspection (preventive) | Find damage before fracture | Visual check through paint, once a year, on a part that lasted 8 months | Incapable |
| Drop-zone line (mitigating) | Keep people from under the load | Control panel forces them inside it | Defeated |

```mermaid
flowchart LR
    T["Threat: weld fatigue crack"] --> P1["Drawing control: absent"]
    P1 --> P2["Change review: absent"]
    P2 --> P3["Visual inspection: incapable"]
    P3 --> E(("Load falls"))
    E --> M1["Drop-zone line: defeated"]
    M1 --> C["Die lands near setter"]
```

**Step 4. Immediate vs. systemic.** Use the **new-crew test**: replace everyone with different, equally competent people. If the condition would still be there, you are looking at something systemic.

| Immediate cause | Systemic cause behind it |
| --- | --- |
| Fatigue crack at the weld reached critical size | Maintenance could decide alone that a changed part was "like-for-like" |
| Weak replacement part was in service | No spare was held for a part with a 5-week lead time |
| Crack went unnoticed | Inspection was set by the calendar and paperwork, not by how cracks grow |
| Setter was near the falling load | The layout put the control panel inside the drop zone |

*Why:* immediate causes tell you what to make safe today. Systemic causes tell you what would otherwise happen again, perhaps on a different part.

**Step 5. Screen the process choice.** Four brackets were needed.

| Route | Cost for 4 |
| --- | --- |
| Machined: $400 setup + $90 each | $760 |
| Welded: $50 setup + $150 each | $650 |

The crossover is $(400-50) \div (150-90) \approx 5.8$, so welding really is cheaper below 6 parts. But cost ranking applies only to routes that first pass the must-meet limits. The welded corner failed the fatigue requirement, so its $110 saving is irrelevant.

**Step 6. Test each recommendation.** Ask five questions.

1. **Target:** which specific gap or cause does it close?
2. **Level:** does it remove the hazard, engineer it out, or only ask people to behave differently?
3. **Tired stranger:** does it still work with a new, rushed person on shift?
4. **Independence:** can it fail for the same reason as another barrier?
5. **Proof:** how would anyone know, six months later, that it still works?

| Proposed action | Test result | Verdict |
| --- | --- | --- |
| Retrain riggers | Targets no gap: they could not see or control the weld design | Reject |
| Pre-lift checklist | Relies on seeing a tiny crack, and adds another tick box | Reject as a fix |
| Stronger steel | Leaves the sharp welded corner, and may give *less* toughness | Reject |

**Stronger is not the same as tougher.** Strength is resistance to yielding or breaking under stress. Toughness is energy absorbed before breaking, and raising strength often lowers it.

Better actions:

- Remove all welded copies now and fit the rounded, one-piece design. Check every other site and press.
- Move the control panel out of the drop zone.
- Require a drawing and independent review for **any** change to a load-bearing part, including "like-for-like" ones.
- Stock spares for long-lead lifting parts.
- Set crack inspections by a suitable test (such as magnetic particle testing, which reveals surface cracks in steel) at intervals much shorter than the time a crack needs to become critical. Verify in the field that they happen.

### Faded Example

> **Report B.** At night, a solvent tank overflowed during filling. The vapor ignited at a forklift charging point. No one was hurt.
>
> - The operator planned to stop at 80% full. The level display stayed at 62%.
> - The display and the high-level alarm both took their signal from one float (a hollow ball riding on the liquid), which had stuck.
> - A monthly checklist item, "alarm panel OK," pressed a button that lit the alarm lamp. It never moved the float.
> - Day staff twice noted a "sticky gauge" in the logbook. No repair was ordered, and the shift handover sheet had no place for it.
> - The bund (a low wall that catches spills) had its drain valve left open to let rainwater out, as was usual.
>
> **Proposed actions:** discipline and retrain the night operator, add a second signature to the filling log, remind staff to close the drain.

**Step 1 (done).** Hazard: a flammable liquid. Top event: solvent escapes the tank.

**Step 2 (done).** A stuck float explains both the frozen display and the silent alarm. Still needed: inspection of the float to find why it stuck.

> [!question] Your turn: Steps 3, 4 and 6  
> **Step 3.** Complete the statuses.
>
| Barrier | Status |
| --- | --- |
| Operator watching the level display | Failed (it showed false information) |
| High-level alarm | ? |
| Monthly alarm test | ? |
| Bund | ? |
| Separation of ignition sources from spills | ? |
>
> **Step 4.** Name at least three systemic causes.
>
> **Step 6.** Judge the three proposed actions, then write better ones.

> [!check]- Answer & Why  
> **Step 3**
>
| Barrier | Status and reason |
| --- | --- |
| High-level alarm | Failed. It shared the float with the display, so one fault removed both (a **common-cause failure**). |
| Monthly alarm test | Incapable. It proved the lamp worked, not that rising liquid would raise an alarm. |
| Bund | Defeated. An open drain turns a container into a channel. |
| Ignition separation | Absent or inadequate. Spilled solvent and vapor could reach a charger. |
>
> **Step 4.** The design gave the display and alarm one shared sensor. The test regime checked paperwork and a lamp instead of the whole safeguard. Reported defects had no route to a repair. Handover did not carry faults forward. Routine practice left the drain open (normalization of deviance). The charger was sited within reach of a spill.
>
> **Step 6.** Discipline and retraining fail: the operator relied on the instrument provided. A second signature copies the same false reading onto the page twice. A drain reminder is weak support at best.
>
> **Better:** fit a separate high-level sensor that automatically closes the fill valve. Proof-test it by making the sensor detect a high level and confirming the valve shuts. Keep the drain normally locked closed, with a controlled rainwater procedure and field checks. Move the charger away. Treat a defective safety instrument as a stop-filling condition with a tracked repair.
>
> **Why this is stronger:** the shut-off acts without anyone noticing anything, and it does not share the failed float.

### Boundary Conditions & Failure Modes

| Where the procedure breaks | What it looks like | What to do |
| --- | --- | --- |
| The report is thin | You assume an unmentioned barrier worked, or failed | Mark it **unknown** and name the record, test or interview that would settle it |
| Hindsight takes over | "The warning was obvious" | Ask what the person could see *then*, among all the other signals |
| "Systemic" becomes vague | "Poor safety culture" | Name the rule, decision or condition, and the barrier it weakened |
| Training is rejected automatically | A real knowledge gap is ignored | Keep training as support when evidence shows the gap, alongside stronger controls |
| The strong fix takes months | The hazard stays open meanwhile | Stop the task or use interim controls with an owner and end date |
| The fix brings a new hazard | A substitute solvent burns less but is more toxic | Run the audit again on the fix |

Two traps deserve extra care.

**Good injury statistics.** A plant can go years without a lost-time injury while its alarms and relief devices decay. Slips and cuts measure **personal safety**. They say little about **process safety**, the control of fires, explosions and large releases.

**Compliance.** A site can pass every checklist in Report B and still overflow the tank. A checklist helps when each item tests the barrier's real function. It cannot by itself supply a barrier that was never designed.

### Exit Check (Unassisted Problem & Transfer)

#### Unassisted problem

> [!question] Report C: full audit  
> A fitting on a compressed-air line burst. Fragments cut a technician's arm.
>
> - Air pressure was 7 bar (0.7 MPa). The fitting closed off a 25 mm diameter opening.
> - It had been 3D printed from PLA, a plastic with a glass transition near 60 °C, as a "temporary" stand-in while a $14 metal fitting was out of stock. It cost $2 and had been in place for 4 months.
> - The compressor room reaches 50 °C. The break is flat, follows one printed layer and shows small unfused gaps.
> - A weekly check, "listen for leaks," was always ticked. A pressure relief valve set at 9 bar had passed its test.
>
> **Proposed actions:** retrain the technician, reprint in carbon-fiber-filled plastic, add "inspect fitting" to the weekly checklist.
>
> Audit it with all six steps. Include the force pushing on the end of the fitting (force = pressure × area).

> [!check]- Answer & Why  
> **Hazard and top event.** Stored pressure. The top event is sudden loss of containment.
>
> **Mechanism.** Area $= \pi \times 12.5^2 \approx 491 \text{ mm}^2$, so force $= 0.7 \times 491 \approx 340$ N, about the weight of 35 kg, applied continuously. The evidence fits layers separating: printed parts are often weaker between layers, unfused gaps act as flaws, and a plastic near its glass transition creeps more readily. Still needed: the measured temperature at the fitting, the print orientation and settings, and examination for slow crack growth.
>
> **Barrier gaps.**
>
> - A rule that only pressure-rated parts go on pressure lines: absent.
> - Review and expiry date for temporary changes: absent.
> - Leak listening: incapable of giving reliable warning of a sudden burst.
> - Relief valve: not challenged. It guards against excess pressure, not a weak part at normal pressure.
> - Shield or separation from fragments: absent, or unknown if the report is incomplete.
>
> **Immediate causes:** an unrated printed part under pressure in a hot room, with a person nearby.
>
> **Systemic causes:** no approved-parts rule, no spare stock or approved substitute, and no control over temporary fixes or over what printed parts may be used for.
>
> **Process choice.** The $12 saving does not count, because the printed part was never shown to meet the pressure and temperature limits.
>
> **Recommendations.** Reject all three as fixes. Retraining leaves the approval gap. Carbon-fiber filling may raise stiffness but does not guarantee strong layer bonds or toughness. A visual check may miss internal flaws.
>
> **Better:** isolate and release the pressure, replace the part with a rated metal fitting, and remove any other printed pressure parts. Stock spares. Require review for every non-standard part on a pressure system, and keep a register of temporary changes with owners and end dates. Audit the lines themselves, not only the register.

> [!question] Follow-on proposal  
> The manager says, "Printing is cheap, so print all 20,000 dust caps we need each year." The caps carry no pressure. Printing costs $4 and 2 machine-hours per cap. A mold costs $8,000, then $0.50 per molded cap. There are 10 printers, each running 20 hours a day. Is the proposal sound?

> [!check]- Answer & Why  
> No, on these figures.
>
> Crossover $= 8{,}000 \div (4 - 0.50) \approx 2{,}286$ caps. For 20,000 caps, printing costs $80,000 and molding costs $8{,}000 + 10{,}000 =$ $18,000. Printing also needs $40{,}000 \div 200 = 200$ days of all ten printers.
>
> **3D printing does not scale like injection molding.** Molding spreads one large tooling cost over many fast cycles. More printers add capacity but leave the cost per printed cap about the same. Printing could still suit prototypes, small batches or a design that keeps changing.

#### Transfer: a tolerance case

> [!question] Report D: near miss  
> A collar press-fitted on a shaft (held only by tight contact) slid loose. A pulley moved along the shaft and struck the fixed guard, and the machine was stopped. No one was hurt.
>
> - Drawing: hole 25.000 to 25.021 mm, shaft 25.022 to 25.035 mm.
> - Measured afterwards with a micrometer (a precise gauge): hole 25.015 mm, shaft 25.012 mm.
> - A new shaft supplier started last month. Incoming inspection used calipers accurate to about ±0.02 mm and ticked "dimensions OK."
>
> **Proposed action:** retrain the assembler.
>
> What failed, which barrier worked, and what would you do?

> [!check]- Answer & Why  
> **Fit.** The drawing guarantees interference (shaft larger than hole) of $25.022 - 25.021 = 0.001$ mm to $25.035 - 25.000 = 0.035$ mm. The failed pair had a **clearance** of $25.015 - 25.012 = 0.003$ mm, so there was no press to hold the collar. The shaft was below its limit.
>
> **Gaps.** Incoming inspection was **incapable**: the shaft's whole tolerance band is $0.013$ mm, smaller than the calipers' uncertainty. The guard **worked** as a mitigating barrier. Whether assembly should have revealed a loose fit is unknown until you learn how the collar was pressed on and what force was recorded.
>
> **Systemic causes.** The supplier change was accepted without proving the new process could hold the tolerance, and the measuring tool was not matched to the requirement.
>
> **Actions.** Retraining alone is inadequate. Quarantine the new shafts and trace those already fitted. Use a gauge with suitably small uncertainty. Require measured results from the supplier showing capability and centering. Consider a shoulder or clamp that physically stops the collar moving, after checking it adds no harmful stress concentration. Keep the guard.
>
> Tightening the drawing tolerance would not help much: the existing limit was not being met or checked, and a tighter one would usually cost more.

### Retention Anchors

**Decision triggers**

| When you read | Ask |
| --- | --- |
| "Operator error" | Which barriers should have caught or contained it? |
| "Retrain," "remind," "new form" | What physical or design gap stays open? |
| "Use a stronger material" | Stronger against which mechanism, and what happens to toughness? |
| "Checked" or "OK" | Could that check actually detect this fault? |
| "Temporary" or "like-for-like" | Who reviewed it, and when does it expire? |
| "Cheaper to make" | Did it pass the must-meet limits, and at what quantity is it cheaper? |

**Invariants**

- Mechanism before blame.
- A barrier counts only if it can do its job against *this* threat on *that* day.
- A systemic cause survives a change of crew.
- Must-meet limits come before cost.
- The number of actions says nothing about their strength.

**Common error traps**

- Stopping at the last person who touched the equipment.
- Counting two safeguards that share one sensor as two.
- Calling an unmentioned barrier "working."
- Accepting a list made only of retraining, discipline and paperwork.

The next unit, the capstone, asks you to apply every lens to a single case.
