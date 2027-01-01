## Chapter 8 Synthesis: Judging Barriers: From Checklists to Real Protection

This chapter asks one thing in many forms: **will this protection actually work, against this threat, on the day it is needed?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    H["Hazard: something that can cause harm"]
    ISD["Shrink it: eliminate, substitute, minimize, moderate, simplify"]
    T["Threats: damage, error, change"]
    PB["Preventive barriers"]
    TE["Top event: control is lost"]
    MB["Mitigating barriers"]
    C["Consequences"]
    SC["Shared cause: sensor, supply, people, maintenance, place, load"]
    DF["Dormant fault: broken with no symptom"]
    PT["Proof test and field verification"]
    CL["Ticked checklist"]
    ND["Drift: survived departures become normal"]
    SW["Stop-work: safety must be shown"]
    V["Verdict: confidence, gaps, next evidence, interim action"]

    ISD -->|"reduces or removes"| H
    H --> T
    T --> PB
    PB -->|"fail or missing"| TE
    TE --> MB
    MB -->|"fail or missing"| C
    SC -.->|"can defeat several"| PB
    SC -.-> MB
    DF -.->|"hides in"| PB
    DF -.-> MB
    PT -->|"reveals"| DF
    CL -.->|"is not by itself"| PT
    ND -.->|"erodes"| PB
    ND -.-> MB
    SW -->|"interrupts"| ND
    C -.->|"investigate"| V
    TE -.->|"investigate"| V
```

**Read it as a story.** First try to shrink the hazard. For what remains, block the paths to loss of control and limit what follows. Then ask what could quietly disable those blocks.

### Side-by-Side Discrimination Table

| Confusable pair | First means | Second means | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **Elimination / substitution** vs **engineering control** | Remove or swap the hazard | Keep the hazard and guard against it | You assume a guard leaves nothing to go wrong |
| **Passive** vs **active** | Works by being there (a bund wall) | Must sense and move (an automatic shutoff valve) | You forget that the sensor, power and moving part can fail |
| **Active** vs **procedural** | A device responds | A person must notice, decide and act | You rely on someone having time and a clear signal |
| **Preventive** vs **mitigating** | Stops the chosen top event | Limits harm after it | You count an alarm or sprinkler as stopping the release |
| **Redundant** vs **independent** | There is more than one | One failing does not come with the other failing | You multiply failure chances that share a cause |
| **Visual check** vs **proof test** | Looks for visible problems | Makes the safeguard do its whole job | A stuck valve passes because it looks fine |
| **Compliance** vs **barrier health** | A stated requirement was met | The safeguard can act when called on | A full checklist is read as full protection |
| **Strength** vs **toughness** vs **fatigue life** | Resists yielding or breaking under load | Resists cracking suddenly (**fatigue life** is how long it survives repeated load) | A "stronger grade" cracks just as soon, or more suddenly |
| **Molding cost** vs **printing cost** | Tooling is spread over many parts | Each part carries a largely fixed cost | You expect printing to keep getting cheaper with volume |

### Interleaved Practice Set

> [!question] Problem 1: Two switches, one pipe  
> A tank has two identical high-level switches, either of which can stop the filling pump. Both sense the liquid through **one shared pipe**. Each switch is proof tested once a year and fails dormantly at about 0.1 per year. The shared pipe has an average chance of being blocked of 0.005. A weekly checklist says "switches present, no damage: OK."
>
> 1. Estimate each switch's average chance of being dead.
> 2. A manager multiplies the two and reports the result. What is wrong?
> 3. What does the weekly tick show?

> [!check]- Answer & Why
>
> 1. $\lambda T/2 = 0.1 \times 1 / 2 = 0.05$, or about 5%.
> 2. The product is $0.05 \times 0.05 = 0.0025$. But the blocked pipe alone defeats both switches with a chance of 0.005. The real figure cannot be below that **floor**, so it is at least twice the reported value. Give one switch a separate connection, ideally with a different sensing method.
> 3. It shows the switches were there and looked undamaged. It does not show that they sense a high level or stop the pump. A proof test must include the pipe, the switch, the wiring and the pump stop, followed by restoration.
>
> **Why it matters:** testing more often shortens the hidden time, but only for faults the test can actually find.

> [!question] Problem 2: Sorting the solvent shop  
> The top event is **"flammable solvent escapes its container."** Classify each item as preventive, mitigating, a change to the hazard, or not a barrier:  
> (a) a self-closing safety can, (b) grounding to control static sparks, (c) sprinklers, (d) switching to a water-based cleaner, (e) a safety poster.
>
> Then say which change you would investigate first.

> [!check]- Answer & Why
>
> - **(a) Preventive.** It helps keep the liquid contained.
> - **(b) Mitigating.** It may prevent a *fire*, but the escape has already happened.
> - **(c) Mitigating.** They limit fire damage.
> - **(d) Changes the hazard.** This is substitution.
> - **(e) Not a barrier.** A poster cannot itself stop or limit the event.
>
> Investigate **(d)** first, because it can remove the flammable material from the task. Confirm that the new cleaner does the job and check what new hazards it brings. Keep the existing safeguards until the change is verified.

> [!question] Problem 3: The "better" bracket  
> A welded lifting bracket cracked at the edge of a weld after many lifts. The proposed fix is a "temporary, like-for-like" printed bracket in a stronger steel. Printing costs $900 per part. Casting costs $60,000 for tooling plus $150 per part. The site needs 20 brackets.
>
> Which is cheaper, and should you choose on that basis?

> [!check]- Answer & Why  
> **Cost at 20 parts:** printing is $20 \times 900 = \$18{,}000$. Casting is $60{,}000 + 20 \times 150 = \$63{,}000$. The costs break even at $60{,}000 / 750 = 80$ parts.
>
> **Do not choose on cost yet.** Screen both options against the must-meet limits first.
>
> - The likely mechanism is fatigue at the weld, which still needs confirming. Higher strength alone may not improve it.
> - A new material and process is **not** like-for-like. It needs a change review.
> - A printed part may have rough surfaces or internal flaws that matter under repeated load.
> - "Temporary" needs an expiry date and a named reviewer.
>
> Meanwhile, take the cracked design out of lifting service and check the other brackets with a method able to find these cracks.

> [!question] Problem 4: "It always does that"  
> A cooling-water pump seal has leaked slightly for months with no damage. Tonight the plant will run it hotter than ever before. A technician objects. The supervisor replies, "Show me it will fail." After a later failure, the report says "operator error: retrain."
>
> What went wrong before and after the failure?

> [!check]- Answer & Why  
> **Before:** this is drift. A departure survived for months was treated as normal, and the burden of proof was reversed. The question should have been, "What shows the seal is safe at this temperature?" With no such evidence, work should stop or stay within conditions that have been shown to be safe.
>
> **After:** "retrain" leaves the seal, the temperature limit and the decision rule unchanged. A new crew could meet the same trap. Actions should address the seal mechanism, set a clear limit for running with a leak, require review for new operating conditions and protect stop-work authority.

### Novel Transfer Challenge

> [!question] The battery-swap depot  
> A depot charges e-trike battery packs on closely spaced open racks. One charging controller, on one power supply, both **cuts off charging** and **sounds the heat alarm**. Staff tick "alarm panel light on" each shift. Swollen packs are sometimes recharged because "they've been fine before."
>
> A rider drops a pack, returns it, and it is put on charge. Later it catches fire and spreads to its neighbors. The draft report says: "Rider mishandled pack. Remind riders. Add a checkbox."
>
> The proposed technical fix is to "switch to a safer battery chemistry."
>
> Judge the report and the fix. Name the top event, the barrier weaknesses, your actions and a one-sentence verdict.

> [!check]- Answer & Why  
> **Top event:** a pack goes into thermal runaway (uncontrolled self-heating). The drop is a plausible threat, not yet a proven cause.
>
> **Barrier weaknesses**
>
> - No stated inspection or quarantine stopped a dropped pack from being charged.
> - Charging cut-off and alarm share a controller and supply, so one fault could defeat both.
> - A panel light does not show that the sensor detects heat, the alarm sounds or charging stops.
> - Close, open racks let one pack's fire reach others.
> - Recharging swollen packs is normalization of deviance.
>
> **The chemistry change:** some chemistries, such as lithium iron phosphate, are generally less prone to thermal runaway and release less heat. This moderates the hazard but does **not** eliminate it. It also requires a change review, including compatible chargers and controls.
>
> **Actions, strongest first where practical**
>
> 1. Keep fewer charged packs in one place.
> 2. Evaluate a less hazardous chemistry.
> 3. Separate packs with tested fire-resistant compartments or spacing, with safe venting.
> 4. Make heat detection independent of charge control, and proof test both fully.
> 5. Quarantine dropped or swollen packs away from people and combustibles, and do not recharge them.
>
> Procedures and rider reporting still help, but they should not be the only protection.
>
> **Verdict:** *"I judge the report inadequate (confidence: high) because it leaves the shared failure and fire-spread paths open; I do not yet know what started the runaway; examining the pack remains, charging records and tested controller functions would help settle it; meanwhile, quarantine suspect packs, reduce and separate stored packs, and do not rely on unverified cut-off or alarm functions."*
>
> **Why this transfers:** you did not need to be a battery expert to ask what must go right, what is shared and what someone has actually seen work.
